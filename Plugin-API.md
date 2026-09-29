# Plugin API

`vistructum-api` is the only dependency your plugin needs. The core jar contains the API classes, so declare the dependency as `provided` and depend on the core plugin.

## Setup

The API is not published to a Maven repository yet. Install it locally from the `v1.0.3` tag:

```bash
git checkout v1.0.3
mvn -pl vistructum-api -am install
```

```xml
<dependency>
    <groupId>de.kylekreuter.vistructum</groupId>
    <artifactId>vistructum-api</artifactId>
    <version>1.0.3</version>
    <scope>provided</scope>
</dependency>
```

```yaml
depend: [vistructum]
```

## Entry point

`Vistructum.get()` returns the service and throws `IllegalStateException` when the core plugin is not enabled. The service has five parts: `findings()`, `scans()`, `players()`, `web()`, and `status()`.

```java
Vistructum.get().findings()
        .find(FindingQuery.open().world("world").limit(10))
        .thenAccept(page -> page.items().forEach(finding -> staff.sendMessage("#" + finding.id())));
```

## Threading

- Every `CompletableFuture` from the API completes on the main thread. Callbacks can call Bukkit directly.
- Never call `join()` or `get()` on the main thread. The future completes in a later tick, so the server blocks forever.
- When the core plugin is disabled, a future completes on the thread that finishes it.

## Findings

| Method | Result |
|---|---|
| `get(id)` | `Optional<Finding>` |
| `find(FindingQuery)` | `Page<Finding>`, newest first |
| `count(FindingQuery)` | `Long`, the number of matches across all pages. `limit` and `before` are ignored. |
| `review(id, verdict, reviewer)` | `Optional<Finding>` with the reviewed finding, empty for an unknown ID. Fires `FindingReviewedEvent`. |
| `preview(id)` | `Optional<Preview>`, a grayscale raster |
| `previewPng(id)` | `Optional<byte[]>`, a PNG with 4×4 pixels per raster cell |
| `thumbnail(id)` | `Optional<Thumbnail>`, the colour image rendered from the world, empty until one is stored |
| `storeThumbnail(id, thumbnail)` | `Boolean`, `false` for an unknown ID. Replaces an earlier thumbnail. |
| `withoutThumbnail(afterId, limit)` | `List<Finding>` without thumbnail, ascending by ID |
| `scene(id)` | `Optional<FindingScene>`, the raster the detection model saw: palette, blocks, heights, luminance, and detection window |
| `heatmap(id)` | `Optional<Heatmap>` of the cells the model relied on. The first call computes and stores it off the main thread, which takes seconds of processor time. |
| `hasTerrain(id)`, `terrain(id)` | `Optional<FindingTerrain>`, the blocks around a full scan finding as the scan read them |
| `hasEvidence(id)`, `evidence(id)` | `Optional<Evidence>`: the blocks before the build, every `BlockEvent`, and one `Recording` of `MotionFrame`s per nearby player |
| `precision()` | `List<SourcePrecision>`, confirmed findings and false alarms per `Source` |
| `stats(from, to)` | `FindingStats`: counts per day and per reviewer, open findings, and the oldest open finding |
| `activity(before, limit)` | `List<Activity>`, reviews and evidence link changes, newest first. `before` is the cursor, `limit` 1 to 500. |
| `exportTraining()` | `TrainingExport` with the directory and sample counts. Writes all reviewed findings off the main thread. |

A `Finding` holds its ID, `Source` (`MASK` for live detection, `FULLSCAN` for the fullscan), world, `BlockBox`, score, players, model version, creation time, and an optional `Review`.

`FindingQuery` is an immutable record with builder-style methods: `all()`, `open()`, `world`, `source`, `player(uuid)`, `state` (`ANY`, `OPEN`, `REVIEWED`, `CONFIRMED`, `FALSE_ALARM`), `since`, `before(id)`, `limit` (1 to 500, default 20), and `offset`. Paging uses the ID as cursor: `Page.next()` repeats the query with `before(last id)`, so new findings never shift pages. `offset` skips matches after the cursor and serves numbered pages. `player` matches findings the player took part in.

## Scans

| Method | Result |
|---|---|
| `request(world)` | `Optional<ScanJob>` with the queued job, empty if a scan of that world is active, failed future for an unknown world |
| `active()` | `List<ScanJob>` of running and queued jobs |
| `cancelAll()` | `List<ScanJob>` of the cancelled jobs. Fires `ScanFinishedEvent` for each. |

## Players

| Method | Result |
|---|---|
| `face(uuid)` | `PlayerFace` with the account name, if known, and 8×8 RGB pixels in the form `0xRRGGBB`, row by row from the top-left corner. The pixel list is empty without a skin. |
| `skin(uuid)` | `Optional<PlayerSkin>` with the account name, the skin as PNG, and whether the model is slim. Empty without a skin. |

The core fetches faces and skins from the Minecraft account services and stores them in SQLite. It reuses a face with a skin for 24 hours and a result without a skin for one hour. When the services are unreachable, the future completes with the outdated stored face, or with an empty face that isn't stored. For offline-mode UUIDs, the core looks up the skin by the name the server knows.

## Web access

`web()` returns `WebAccess`, which handles sign-in and public evidence links. The UI plugin uses it for the web app. The core stores only SHA-256 hashes of login and session tokens.

| Method | Result |
|---|---|
| `issueLogin(uuid, name)` | `String`, a one-time login token, valid for 5 minutes |
| `redeemLogin(token)` | `Optional<IssuedSession>` with the session token and a `WebSession` of 12 hours. Empty for an unknown, used, or expired token. |
| `session(token)` | `Optional<WebSession>`, empty for an unknown or expired session |
| `endSession(token)` | `Void`. Ends the session; an unknown token is ignored. |
| `share(findingId, actor)` | `Optional<String>` with the share token. Empty if the finding is unknown, or if the link is inactive and the finding is not confirmed or has no evidence. |
| `unshare(findingId, actor)` | `Boolean`, `true` if an active link was deactivated |
| `sharedFinding(token)` | `Optional<Long>`, the finding ID of an active share token |
| `shared(findingId)` | `Optional<EvidenceShare>` with the token and the activation time of an active link |

A finding has exactly one share token for good. Activating a link again brings back the same token, and a later change of the verdict doesn't deactivate it. `share` and `unshare` add an `Activity` entry with the actor. The API doesn't check permissions; the caller decides who may share.

## Status

`status()` returns `VistructumStatus`: tracked block changes, open findings, active scans, `InferenceStatus` (mode `LOCAL` or `REMOTE`, availability, loaded model versions, last error), and whether evidence recording is on.

## Events

All events are synchronous and fire on the main thread.

| Event | When | Access |
|---|---|---|
| `FindingCreateEvent` | Before a finding is stored. `Cancellable`. | `getCandidate()` |
| `FindingCreatedEvent` | After a finding is stored | `getFinding()` |
| `FindingReviewedEvent` | After a verdict | `getFinding()` |
| `ScanStartedEvent` | After tile planning | `getJob()` |
| `ScanProgressEvent` | After each tile | `getJob()` |
| `ScanFinishedEvent` | On `DONE`, `CANCELLED`, or `FAILED` | `getJob()` |

Cancelling `FindingCreateEvent` drops the candidate for good. The core logs the cancellation.

```java
@EventHandler
public void onCreate(FindingCreateEvent event) {
    if (event.getCandidate().world().equals("creative")) {
        event.setCancelled(true);
    }
}
```

The Javadoc of `vistructum-api` is the full reference.
