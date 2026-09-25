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
| `/vis scan [world\|stop]` | Starts a surface scan or stops all scans | same |

| Permission | Default | Grants |
|---|---|---|
| `vistructum.staff` | op | Chat alerts, list, detail, review |
| `vistructum.admin` | op | `vistructum.staff` and `/vis scan` |

Staff get a chat message with **[Open]** and **[TP]** buttons for every new finding. The review menu needs the resource pack, which the plugin offers to staff on join.