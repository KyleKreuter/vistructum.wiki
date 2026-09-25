# Plugin API

`vistructum-api` is the only dependency your plugin needs. The core jar contains the API classes, so declare the dependency as `provided` and depend on the core plugin.

## Setup

The API is not published to a Maven repository yet. Install it locally from a checkout:

```bash
mvn -pl vistructum-api -am install
```

```xml
<dependency>
    <groupId>de.kylekreuter.vistructum</groupId>
    <artifactId>vistructum-api</artifactId>
    <version>0.1.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

```yaml
depend: [vistructum]
```

## Entry point

`Vistructum.get()` returns the service and throws `IllegalStateException` when the core plugin is not enabled. The service has three parts: `findings()`, `scans()`, and `status()`.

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

A `Finding` holds its ID, `Source` (`MASK` for live detection, `FULLSCAN` for surface scans), world, `BlockBox`, score, players, model version, creation time, and an optional `Review`.

`FindingQuery` is an immutable record with builder-style methods: `all()`, `open()`, `world`, `source`, `state` (`ANY`, `OPEN`, `REVIEWED`), `since`, `before(id)`, and `limit` (1 to 500, default 20). Paging uses the ID as cursor: `Page.next()` repeats the query with `before(last id)`, so new findings never shift pages.

## Scans

| Method | Result |
|---|---|
| `request(world)` | `Optional<ScanJob>` with the queued job, empty if a scan of that world is active, failed future for an unknown world |
| `active()` | `List<ScanJob>` of running and queued jobs |
| `cancelAll()` | `List<ScanJob>` of the cancelled jobs. Fires `ScanFinishedEvent` for each. |

## Status

`status()` returns `VistructumStatus`: tracked block changes, open findings, active scans, and `InferenceStatus` (mode `LOCAL` or `REMOTE`, availability, loaded model versions, last error).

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
