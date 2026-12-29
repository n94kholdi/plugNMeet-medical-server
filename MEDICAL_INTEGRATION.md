# Medical plugNmeet deployment

Pinned source:

- `mynaparrot/plugNmeet` `v2.5.7` (`f84dd8b0144c64543ed0735daf19b6b6ec10c9a8`)
- `mynaparrot/plugNmeet-client` `v2.5.6` (`3f56d49936eebe2a49605878000cdb480c028f96`)

The server and customized official React client are sibling repositories. The server serves the customized production
build directly; there is no mock call UI and no separate medical page beside the room.

## Build and run

```bash
cd ../plugNMeet-medical-client
corepack pnpm install --frozen-lockfile
pnpm lint
pnpm test
pnpm run build

cd ../plugNMeet-medical-server
docker compose -f docker-compose.medical.yaml up -d
curl http://localhost:9080/healthCheck
```

The local compose profile deliberately uses `http://localhost:9080` because ports 8000 and 8080 are occupied in the
development host. For production, copy `config_sample.yaml`, replace every sample secret, use public HTTPS/WSS origins,
set the real LiveKit node IP/TURN configuration, and update `deploy/medical-client-config.js`. Keep the mount of the
customized client's `dist` directory; enabling `auto_client_download` would replace it with an official unmodified build.

The compose file uses the upstream `mynaparrot/plugnmeet-server:v2.5.7` image. Building the same tag from source is also
supported, but on the verification host the upstream development Dockerfile's `go mod download` received HTTP 403 from
`proxy.golang.org`; using the release image avoids that external proxy dependency and keeps the server version pinned.

## Medical service configuration

The `medical` service requires its existing provider and Sinava settings plus:

```dotenv
API_KEYS=plugnmeet:replace-with-medical-api-key
API_TOKEN_SECRET=replace-with-random-token-signing-secret
API_STREAM_TOKEN_SECONDS=900
MEDICAL_MEETING_TOKEN_SECONDS=14400
MEDICAL_PUBLIC_URL=https://medical.example.com
PLUGNMEET_URL=https://meet.example.com
PLUGNMEET_CLIENT_URL=https://meet.example.com
PLUGNMEET_API_KEY=replace-with-plugnmeet-api-key
PLUGNMEET_API_SECRET=replace-with-plugnmeet-api-secret
INTERNAL_UI=0
```

Install the existing medical API dependencies and start it on the origin named by `MEDICAL_PUBLIC_URL`; for the local
profile used here that is:

```bash
cd ../medical
.venv/bin/python -m uvicorn server.main:app --host 127.0.0.1 --port 8001
```

Set the environment above in the process supervisor/container rather than committing a dotenv file. The local client
origin must be allowed by the medical CORS configuration; production must use HTTPS for both origins so microphone
permissions, secure WebSockets and iOS Safari work normally.

Create the consultation through `POST /v1/consultations`, then call
`POST /v1/consultations/{id}/meeting-links` with the medical API key. The response has separate, short-lived doctor and
patient URLs. The doctor is a plugNmeet admin. Each URL carries a signed medical browser credential bound to the
consultation and both fixed participant identities; only the doctor credential opens the dual-channel stream or returns
transcript text.

## Extension parity

The legacy extension remains unchanged. Its Chrome-only target-tab selection, offscreen document, extension install,
tab capture, external handover and badge are intentionally absent from the integrated client. They are replaced by the
signed room link and direct LiveKit microphone publications.

The extension's server URL/access-token inputs are also absent because the signed link supplies the consultation origin
and a short-lived credential. Doctor email is supplied by the trusted meeting-link issuer instead of Chrome profile
discovery. The extension's chunk-duration and optional auto-final controls do not map to the public consultation
contract: server chunking remains centrally configured and a final pass is always run for the canonical medical
transcript. Provider/model overrides, thinking level, live preview, rolling processing and sound-alike checking remain
available before recording starts.

The in-room doctor panel retains the applicable provider and per-step model controls, live preview, rolling processing,
sound-alike option, disclosure and consent gates, Start/Stop, Doctor/Patient meters, reconnect/interruption state, live
segments, rolling progress, final cleaned transcript, copy, report link and Sinava state. The same side panel becomes a
mobile bottom drawer through the upstream responsive `SidePanel`. Patients see transcription state but not transcript
text, settings or controls.

Audio source `0` is the moderator's local LiveKit microphone publication; source `1` is the optional remote microphone
publication whose identity is the signed patient identity (silent when the doctor records alone; attached when the
patient joins or unmutes later). The recorder sends the existing prefixed 16 kHz PCM protocol to
`/v1/consultations/{id}/stream`, retains ten minutes per source for resume, finalizes on doctor Stop or room disconnect,
and uses the canonical callback/report/Sinava pipeline. plugNmeet captions and artifacts are not read.

## Verification record (2026-12-28)

Verified on this host:

- the official server `2.5.7`, MariaDB, Redis, NATS and LiveKit started as the real upstream stack;
- `GET http://localhost:9080/healthCheck` returned `200 Healthy` and the server log reported version `2.5.7`;
- the join origin served the customized official client, its injected runtime config and
  `/assets/js/medical-dual-worklet.js` (all HTTP 200);
- the customized client passed its 472 upstream tests, lint/type checks and production build;
- the medical bridge created consultation `20261228-154053` against the running upstream `/auth/room/create` and
  `/auth/room/getJoinToken` APIs and returned different doctor/admin and patient tokens bound to fixed identities;
- the focused medical/API/Sinava regression suite passed 142 tests, including role privacy, identity binding and
  doctor-only pre-recording settings.

Not claimed as verified here: a two-person media exchange, physical microphone provenance, or the desktop Chrome,
iOS Safari and Android Chrome matrix. This execution environment has no attachable browsers, microphones, iOS device
or Android device. Those checks must be run with the two generated links on real devices; mocks are not being counted as
media proof. For each device pair, confirm both video tiles, each meter independently, live role-tagged text, Stop and
reconnect/finalization, the final two-role transcript, authenticated transcript retrieval, and the configured Sinava
Request 1/3/2 sequence. Record browser/OS versions and retain the consultation id plus server/medical logs.

The only source-build blocker encountered was an HTTP 403 from `proxy.golang.org` during the upstream development
Dockerfile's `go mod download`. The exact-version upstream release image was available and was used successfully, so it
did not block running or extending the pinned application.
