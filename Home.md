# Vistructum

Vistructum detects swastikas that players build from blocks on Paper servers and reports them as **findings** for staff review. It never kicks, bans, or rolls back on its own.

The project ships two plugins:

| Plugin | Jar | Purpose |
|---|---|---|
| `vistructum` | `vistructum-<version>.jar` | Core: detection, evidence recording, storage, public API. No commands. |
| `vistructum-ui` | `vistructum-ui-<version>.jar` | `/vis` command, review menu, staff chat alerts, web app. Uses only the public API. |

An optional **sidecar** (`vistructum-sidecar.jar`) runs model inference on a separate machine.

Since version 1.0.3, staff can also review findings in a browser. The optional **web app** shows the finding list, statistics, a 3D view of the terrain, and a replay of how a finding was built. Optional **evidence recording** secures that replay when the live check creates a finding. A confirmed finding with evidence can be shared through a public link. Both features are off by default.

## Requirements

- Paper 1.21.4, Java 21
- Clients on any 1.21.x version through ViaVersion and ViaBackwards on the server

## Pages

- [[Building]]: build the jars and Docker images
- [[Configuration]]: core, UI, and sidecar settings
- [[Commands and Permissions]]: `/vis` and its permissions
- [[Web App and Evidence]]: turn the web app, evidence recording, and public links on and off
- [[Plugin API]]: use Vistructum from your own plugin
- [[Contributing]]: rules and checks for pull requests
