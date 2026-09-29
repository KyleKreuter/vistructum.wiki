# Commands and Permissions

The `vistructum-ui` plugin registers `/vis` (alias `/vistructum`).

| Command | Player | Console |
|---|---|---|
| `/vis`, `/vis review [count]` | Opens the review list | Lists open findings as text |
| `/vis show <id>` | Opens the finding | Prints the finding |
| `/vis status` | Inference mode, loaded models, tracked changes, open findings, running scans | same |
| `/vis tp <id>` | Teleports to the finding | not available |
| `/vis confirm <id>` | Marks the finding as confirmed | same |
| `/vis falsealarm <id>` | Marks the finding as a false alarm | same |
| `/vis stats` | Shows the precision per source: confirmed findings divided by all reviewed findings | same |
| `/vis scan [world\|stop]` | Starts a fullscan or stops all scans | same |
| `/vis export` | Exports all reviewed findings as training data to `plugins/vistructum/exports/` | same |
| `/vis web` | Sends a one-time sign-in link to the web app, valid for 5 minutes | not available |
| `/vis evidence <id>` | Sends a sign-in link that opens the replay of the finding | not available |
| `/vis evidence <id> share` | Activates the public evidence link of a confirmed finding with evidence | same |
| `/vis evidence <id> unshare` | Deactivates the public evidence link | same |

`/vis web` and `/vis evidence` answer with the `web.disabled` message while `web.enabled` is `false`.

| Permission | Default | Grants |
|---|---|---|
| `vistructum.staff` | op | Chat alerts, list, detail view, reviews, `/vis stats`, and sign-in to the web app |
| `vistructum.admin` | op | `vistructum.staff`, `/vis scan`, and `/vis export` |
| `vistructum.evidence.share` | op | Activates and deactivates public evidence links, in game and in the web app. Not included in `vistructum.admin`. |

`vistructum.evidence.share` is separate on purpose: a public link publishes the replay, including player names and skins. Grant it only to staff who decide about publication.

Staff get a chat message with **[Open]** and **[TP]** buttons for every new finding. The review menu needs the resource pack, which the plugin offers to staff on join. While the web app is on, the detail menu also has an **Evidence** button that sends the sign-in link of `/vis evidence <id>`.

## Training export

`/vis export` writes one `<kind>.jsonl` file per model kind with the model input scene, the detection window, and the verdict of each reviewed finding. Retention deletes false alarms after `retention.reviewed-days` and confirmed findings after `retention.confirmed-days`, so export them before. Convert a file into a training split with `python ml/train/findings.py mask.jsonl --out <data-dir>`; run it with `ml` and `ml/train` on `PYTHONPATH`.
