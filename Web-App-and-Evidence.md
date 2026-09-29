# Web App and Evidence

Version 1.0.3 adds two optional features. Both are off by default and independent of each other. Restart the server after you change them.

| Feature | Plugin | Switch | What it does |
|---|---|---|---|
| Web app | `vistructum-ui` | `web.enabled` | Review in the browser: finding list, detail view with 2D layers, 3D terrain, and replay, player pages, statistics, activity log, and status |
| Evidence recording | `vistructum` | `recording.enabled` | Secures a replay of the build when the live check creates a finding |

The web app works without evidence recording. It then shows findings, layers, terrain, and statistics, but no replays. Evidence recording works without the web app, but only the web app can play the replays back.

## Turn on the web app

1. In `plugins/vistructum-ui/config.yml`, set:

   ```yaml
   web:
     enabled: true
     bind-address: "0.0.0.0"
     public-url: "https://review.example.org"
   ```

   - `public-url` is the address staff open in the browser, without the `/review` path. Sign-in links and public evidence links start with it.
   - When `public-url` starts with `https`, session cookies get the `Secure` flag.
   - The web app runs on `pack.bind-port` (default 8765), the same port as the resource pack. `bind-address` applies to both.
   - `127.0.0.1` accepts only local connections, for example behind a reverse proxy.
2. Restart the server. The log shows `the web app is served on … and linked as …/review/`.
3. In game, run `/vis web` and click the link.

### Block textures

Without further setup, the 3D views draw simple generated textures. To show the Minecraft block and item textures, set:

```yaml
web:
  textures:
    download: true
```

The plugin then downloads the client jar of the running version from Mojang, checks its SHA-1, and caches the textures and models in `plugins/vistructum-ui/assets/`. Setting this key to `true` means you accept the [Minecraft EULA](https://aka.ms/MinecraftEULA). Vistructum itself never ships Mojang assets.

### Reverse proxy

To serve the web app over HTTPS, bind the plugin to `127.0.0.1` and let a reverse proxy forward `/review` unchanged to port 8765. Set `web.public-url` to the external address without `/review`. Every path of the web app, its API (`/review/api/`), and public links (`/review/e/<token>`) are below `/review`.

## Turn off the web app

Set `web.enabled: false` and restart. Afterwards:

- The web app, its API, and the sign-in links are gone.
- `/vis web` and `/vis evidence` answer with the `web.disabled` message.
- The detail menu in game has no **Evidence** button.
- Port 8765 stays open on all interfaces for the resource pack. `web.bind-address` no longer applies.

Stored data, including public links, stays in the database and works again when you turn the web app back on.

## Sign-in and sessions

- `/vis web` and `/vis evidence <id>` send a one-time link. It works once and expires after 5 minutes.
- Only holders of `vistructum.staff` can request a link.
- Redeeming the link starts a session of 12 hours. The session cookie `vistructum_session` is `HttpOnly`, `SameSite=Strict`, and limited to `/review`.
- Every request that changes data needs the CSRF header `X-Vistructum-Csrf`. The web app sends it on its own.
- The database stores only SHA-256 hashes of login and session tokens.
- Signing out in the web app ends the session. Retention deletes expired logins and sessions every hour.

## Turn on evidence recording

In `plugins/vistructum/config.yml`, set:

```yaml
recording:
  enabled: true
  radius: 32
  lead-seconds: 30
  margin: 4
```

While recording is on, the core samples the position, pose, and held item of every online player each tick. It keeps the samples for `tracking.ttl-minutes` plus `lead-seconds`, which is 10.5 minutes by default. When the live check creates a finding, the core secures a replay:

- the blocks inside the finding box plus `margin` blocks, as they were before the build
- every block change of the build, with player and time
- the movement of every player within `radius` blocks, starting `lead-seconds` before the first change

Full scan findings never get a replay, because they have no recent block changes. The web app shows their terrain in 3D instead.

## Turn off evidence recording

Set `recording.enabled: false` and restart. Afterwards:

- The core stops recording movement and secures no new evidence.
- The live check keeps tracking block changes, because detection needs them.
- New findings have no replay, and you can't share them.
- Evidence secured earlier stays until retention deletes its finding.
- Movement samples recorded before you turned recording off stay in `motion_chunks` until you turn it on again. The core prunes them only while recording runs.

## Public evidence links

Holders of `vistructum.evidence.share` can share the replay of a **confirmed** finding with evidence:

- in the web app, in the **Public evidence link** panel of the finding
- in game or in the console with `/vis evidence <id> share`

The link has the form `<public-url>/review/e/<token>` and needs no sign-in. The page shows the replay, the date, and the verdict. It shows no world name and no absolute coordinates. The replay data contains the names and skins of the recorded players.

`/vis evidence <id> unshare` or the **Public evidence link** panel deactivates the link. Activating it again restores the same URL. Changing the verdict later doesn't deactivate the link. Every activation and deactivation appears in the activity log with the acting player.

A public link stops working when:

- the web app is turned off
- the link is deactivated
- retention deletes the finding

## Stored data

| Table | Content | Removed |
|---|---|---|
| `motion_chunks` | Recorded player movement, compressed | after `tracking.ttl-minutes` plus `lead-seconds`, while recording runs |
| `finding_evidence`, `finding_changes`, `finding_recordings` | Secured blocks, block changes, and movement of a finding | with the finding |
| `finding_terrain` | Blocks around a full scan finding | with the finding |
| `finding_heatmaps` | Heatmap, computed on first request | with the finding |
| `player_skins` | Skins for the replay avatars | when no finding references the player any more |
| `web_logins`, `web_sessions` | Hashes of login and session tokens | after expiry |
| `evidence_shares`, `share_events` | Public links and their history | with the finding |

See [[Configuration]] for the retention keys.

## Known limitations

- A session stays valid for its 12 hours even if the player loses `vistructum.staff` in the meantime.
- For offline players, the share permission check falls back to operator status.
- The web app sends no `Content-Security-Policy` or `Strict-Transport-Security` headers. Set them in the reverse proxy.
