# Building

## Maven

The repository is a Maven multi-module project. Java 21 is required.

```bash
mvn package
```

| Module | Output |
|---|---|
| `vistructum-api` | public API, bundled into the core jar |
| `vistructum-inference` | model inference shared by core and sidecar |
| `vistructum-core` | `vistructum-core/target/vistructum-<version>.jar` |
| `vistructum-ui` | `vistructum-ui/target/vistructum-ui-<version>.jar` |
| `vistructum-sidecar` | `vistructum-sidecar/target/vistructum-sidecar.jar` |

Copy the core jar and the UI jar into `plugins/`. Paper downloads SQLite JDBC and ONNX Runtime on first start through the `libraries` entry in `plugin.yml`.

## Docker

```bash
docker compose build
docker compose up -d server
```

`docker-compose.yml` defines two services:

- `server`: Paper 1.21.4 (`itzg/minecraft-server`) with both plugins, ViaVersion, and ViaBackwards. Port 25565 for players, 8765 for the resource pack.
- `sidecar`: the optional inference server on port 8000. Start it only when you use `inference.mode: remote`.

Volumes:

| Volume | Mount | Content |
|---|---|---|
| `vistructum-state` | `/data/plugins/vistructum` | SQLite database, downloaded models |
| `vistructum-ui-config` | `/data/plugins/vistructum-ui` | `config.yml`, `messages.yml` |
| `sidecar-models` | `/models` | models the sidecar downloaded |

Images contain no secrets. Configure them with environment variables and mounted volumes.

## Python (`ml/`)

`ml/` holds model training and the Python reference implementation. The plugins do not need Python at runtime.

```bash
cd ml
pip install -r requirements-dev.txt
pip install --extra-index-url https://download.pytorch.org/whl/cpu -r train/requirements.txt
pip install --no-deps -e .
PYTHONPATH=$PWD:$PWD/train python -m pytest -q tests train/tests
```
