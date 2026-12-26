# FieldSync V1 audit evidence

The captures come from the Playwright scenario against a production Next.js build, Fastify, and Docker PostgreSQL 17.12. Alex, Blair, and Casey are synthetic fixture accounts. Alex and Blair signed in through separate Chromium browser contexts with independent cookies and storage. The outage uses Chromium's offline mode. Quota and database faults were injected in the test environment. Eviction was modeled by deleting IndexedDB from an isolated browser context.

| Evidence | What it shows |
| --- | --- |
| [Live checklist](demo/01-live-checklist.png) | An assigned task propagated between two signed-in browsers. |
| [Offline queue after reload](demo/02-offline-queue-after-reload.png) | The cached checklist and two queued edits survived a disconnected reload. |
| [Conflict after reconnect](demo/03-conflict-after-reconnect.png) | Both task versions were visible and an independent edit synchronized. |
| [Viewer rejection](demo/04-viewer-rejection.json) | An authenticated viewer's write received HTTP 403. |
| [Persisted state after restart](demo/05-persisted-after-restart.png) | A fresh session recovered checklist and activity after restarting the gateway and PostgreSQL. |
| [Conflict on a clean browser profile](demo/06-server-conflict-on-clean-profile.png) | The original proposal was recovered from PostgreSQL and resolved on the clean profile. |
| [Pending work after a dropped acknowledgement](demo/07-pending-after-interrupted-ack.png) | The outbox still held the operation after both services restarted. The subsequent retry produced one task and one activity entry. |
| [Quota error with the draft still visible](demo/08-quota-error-preserves-form.png) | An aborted outbox write surfaced an error and kept the form available for retry. |
| [Revoked workspace](demo/09-revoked-workspace-hidden.png) | Reconnect cleared the denied checklist from view. |
| [Checkpoint failure](demo/10-checkpoint-failure-retains-receipt.png) | A cache quota fault retained the outbox entry after PostgreSQL accepted the write. A later retry completed the checkpoint. |

The browser test also exercises both conflict decisions, multi-tab draft preservation, stale session recovery, corrupt record isolation, revalidation of an unconfirmed cached receipt, and IndexedDB deletion. The [API integration tests](../tests/api.test.ts) include an injected database receipt failure and session revocation while a write is waiting on a database lock. [Browser test](../tests/field.spec.ts) · [Run locally](../README.md#verify-and-demonstrate)

## Quick reviewer check: retry after a lost acknowledgement

1. Open [the browser scenario, lines 145–173](https://github.com/naraya07pedro-spec/fieldsync/blob/5a3e685e2c9af4fd8cb2bc5cc8c9b228f0251ac1/tests/field.spec.ts#L145-L173). It interrupts the first response after a task is created, restarts the gateway and database, and opens the app again.
2. Compare the [pending outbox capture](demo/07-pending-after-interrupted-ack.png) with the test's assertions after retry: the task appears once and the matching creation appears once in the activity log. The capture shows the retry waiting, not the outcome by itself.
3. See [the CI run for the same commit](https://github.com/naraya07pedro-spec/fieldsync/actions/runs/45025085206). This is a test on synthetic accounts, not a production reliability measurement.

## Quick reviewer check: a successful write with a failed local checkpoint

1. Open [the snapshot quota scenario, lines 267–288](https://github.com/naraya07pedro-spec/fieldsync/blob/e6b1cbccefa52091fca31af7d8df786a266edf36/tests/field.spec.ts#L267-L288). Alice queues a task offline; the test then injects a failure specifically into the `snapshots` IndexedDB store before reconnecting.
2. Bob sees the task, proving the server accepted the mutation even though Alice sees **Storage unavailable** and still has one unsynced entry. The [checkpoint capture](demo/10-checkpoint-failure-retains-receipt.png) shows the intermediate failure state, not successful checkpointing.
3. After reload removes the injected fault, the assertions require zero unsynced entries, one task, and one corresponding activity entry. [Current tested baseline CI](https://github.com/naraya07pedro-spec/fieldsync/actions/runs/50502011688) passed this synthetic Chromium scenario. This is a storage-fault recovery example, not a guarantee against permanent device or browser storage loss.

## Quick reviewer check: session expiry and workspace revocation

1. Read [the reauthentication scenario, lines 291–307](https://github.com/naraya07pedro-spec/fieldsync/blob/0c1c8c55b34ead75c41a68945fd76f1bb2f4da44/tests/field.spec.ts#L291-L307). Bob queues an edit offline, his test session expires, and reconnect shows **Sign in**. Alice still cannot see the edit. After Bob signs in again as the same actor, Alice sees the edit and Bob's queue reaches zero unsynced items.
2. Read [the authorization scenario, lines 309–336](https://github.com/naraya07pedro-spec/fieldsync/blob/0c1c8c55b34ead75c41a68945fd76f1bb2f4da44/tests/field.spec.ts#L309-L336). A signed-in viewer can read but has no Add task button. A direct mutation receives [HTTP 403](demo/04-viewer-rejection.json). After the fixture removes that viewer's membership while disconnected, reconnect shows **Access denied** and removes the previously visible task. [The capture](demo/09-revoked-workspace-hidden.png) shows that rejected view.
3. [CI for the pinned revision](https://github.com/naraya07pedro-spec/fieldsync/actions/runs/51826628643) passed the browser and integration suites. These scenarios test synthetic identities and injected expiry/revocation. They do not claim remote revocation can take effect while a browser is offline, nor that local data is inaccessible to the device owner; see the [residual risks](threat-model.md#residual-risk).

## Quick reviewer check: offline conflict survives reconnection and a clean profile

1. Read [the offline edit scenario, lines 73–89](https://github.com/naraya07pedro-spec/fieldsync/blob/3670adb1fd0567eedda8eeb7b73fc0150c41b066/tests/field.spec.ts#L73-L89). Blair edits a task and creates an independent task while offline; after reload the test still expects two unsynced entries and the edited name. [Offline queue capture](demo/02-offline-queue-after-reload.png).
2. [Reconnect and conflict, lines 91–123](https://github.com/naraya07pedro-spec/fieldsync/blob/3670adb1fd0567eedda8eeb7b73fc0150c41b066/tests/field.spec.ts#L91-L123): Alex edits that same task concurrently. Both versions appear on Blair's device while the unrelated task reaches Alex. After reload and sign-in through a clean browser context, the proposed and server versions still appear. Choosing **Use my edit** removes the conflict, leaves zero unsynced entries, and propagates the chosen name to Alex. See [reconnect conflict](demo/03-conflict-after-reconnect.png), [clean-profile conflict](demo/06-server-conflict-on-clean-profile.png), and the assertions after resolution.
3. [Keep-server scenario, lines 125–143](https://github.com/naraya07pedro-spec/fieldsync/blob/3670adb1fd0567eedda8eeb7b73fc0150c41b066/tests/field.spec.ts#L125-L143) checks that a live server update does not overwrite an open draft and that **Keep server version** explicitly clears the queued conflict. [CI for the pinned revision](https://github.com/naraya07pedro-spec/fieldsync/actions/runs/51894625302) passed the integration and Chromium browser tests. These are synthetic browser-context tests, not evidence of cross-device production uptime or automatic merge of all conflict types.

## Local verification

Node 22.23.5, Chromium 156.0.8078.79, and Docker PostgreSQL 17.12.

| Command | Result |
| --- | --- |
| `npm ci` | Passed with the locked dependencies. |
| `npm run db:migrate` | Passed against the existing database. Repeated successfully. |
| `npm run check` | Passed. |
| `npm run test:integration` | 12 reported passed, including 11 subtests. 0 failed or skipped. |
| `npm audit --audit-level=high` | 0 known vulnerabilities reported. |
| `npm run build` | Passed. |
| `FIELDSYNC_RESTART_DATABASE=1 npm run test:browser` | 1 scenario with 12 steps passed. 0 failed or skipped. |
