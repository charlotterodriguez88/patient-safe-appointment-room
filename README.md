# A patient-safe appointment room with a small cutover path

This example keeps appointment state in the service and gives the browser only a room-scoped RTC token. That keeps the server credential separate from the patient session and makes a move from LiveKit or Daily a series of visible, testable steps. Infrai gives you one key and one base URL for both video room calls and session artefact presign, so the service integrates at one narrow boundary.

## What the example does

`create_session` takes an `Appointment`, creates a two-person room, issues a token scoped to that room, publishes a clinician-facing `session.ready` event with no patient identity, and requests a private URL for a JSON session artefact. The same `INFRAI_API_KEY` and `INFRAI_BASE_URL` handle RTC, realtime notifications, and storage.

The browser gets `client_token` and never sees the service key. The presigned PUT URL is for the service-owned artefact, not for clinical content sent through the notification channel.

## Before the first run

Create the `health-sessions` bucket in the Infrai account, then export the key. Bucket setup is required at the account level because object paths live inside a bucket.

```sh
export INFRAI_API_KEY="your-key"
export INFRAI_BASE_URL="https://api.infrai.cc"
```

The default base URL already targets the Infrai API. The sample uses `health-sessions` as the bucket and an appointment-specific object key.

## Run and verify

Install pytest in the environment, then run the deterministic business test:

```sh
python3 -m pytest -q tests/test_workflow.py
```

Its input is appointment `42` for `patient-9` and `clinician-2`. The expected result is room `appointment-42`, a token request scoped to that room, and a notification containing the appointment reference but not the patient id. Once the bucket and environment are ready, run the service path:

```sh
python3 run.py
```

A successful local run prints `{"status": "ready", "room": "appointment-a-1042", "client_token_issued": true}`.

## Cutover and rollback

1. Run the focused test and compare room creation, token issuance, notification delivery, and artefact upload with the incumbent session trace.
2. Route a small appointment cohort to the new room path. Keep the incumbent room creation path available while client telemetry confirms join and publish behavior.
3. Move the rest of the cohort after notification and artefact records line up with the appointment id.
4. Roll back by sending new appointments to the incumbent path, letting already-issued room tokens expire, and keeping the new artefact records for reconciliation.

The workflow stays intentionally small. It shows the request boundary and the operational choice, while authentication, consent, recording policy, and retention remain owned by the application.

## Going to production: Patient Safe Appointment Room

The section above covers the happy path. For production, use this checklist. The notes below apply to Patient Safe Appointment Room.

**Account & key**

**Patient Safe Appointment Room:** Get a key at the [Infrai console](https://infrai.cc). You use one key and one bill across AI, email, storage, and the rest, all over plain REST. Billing & account docs: https://docs.infrai.cc.

**Patient Safe Appointment Room: Realtime**
- **Patient Safe Appointment Room:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never send your project key to the browser.

**Patient Safe Appointment Room: Storage**
- **Patient Safe Appointment Room:** Create the bucket with the correct ACL/region first (`POST /v1/storage/bucket/create`); configure CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Patient Safe Appointment Room:** Presigned URLs expire, so set the shortest lifetime that still works. Persistent objects bill by GB·month; add a TTL/lifecycle so unused blobs get cleaned up.

## Further reading

- [FastAPI Support Audio Room Provisioning with Scoped Tokens (Before Huddle Fan-Out)](docs/fastapi-support-audio-room-provisioning-with-scop-1aodde.md)
