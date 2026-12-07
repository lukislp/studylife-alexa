# StudyAtrium Alexa

(formerly StudyLife)

[![CI](https://github.com/lukislp/studylife-alexa/actions/workflows/ci.yml/badge.svg)](https://github.com/lukislp/studylife-alexa/actions/workflows/ci.yml) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/lukislp/studylife-alexa/badge)](https://scorecard.dev/viewer/?uri=github.com/lukislp/studylife-alexa) [![CodeQL](https://github.com/lukislp/studylife-alexa/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/lukislp/studylife-alexa/security/code-scanning)
[![Release](https://img.shields.io/github/v/release/lukislp/studylife-alexa)](https://github.com/lukislp/studylife-alexa/releases)
[![License: AGPL-3.0](https://img.shields.io/github/license/lukislp/studylife-alexa)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB)](https://www.python.org/)

Alexa Skill backend for [StudyAtrium](https://github.com/lukislp/studylife): voice control for
the focus timer and study sessions, account-linked to your own StudyAtrium instance.

> [!NOTE]
> **The published skill runs on [voice-bridge](https://github.com/lukislp/voice-bridge), not on this repo.**
> The StudyAtrium skill in the Alexa Skills Store ([amazon.de](https://www.amazon.de/dp/B0HV4F63ZV)) is served by
> voice-bridge, a stateless Go service on AWS Lambda that the publisher runs for every StudyAtrium server.
> This repo stays public as the self-hosted Python variant: a FastAPI backend with its own OAuth 2.0 server,
> for running a private skill against your own instance.

## Status

- `LaunchRequest` - welcome message
- `TestIntent` - confirms the connection is working, no account needed
- `CoursesIntent` - "wie viele Kurse habe ich"
- `TimerStatusIntent` - "läuft mein Fokus-Timer" (read-only - `TimerState` has no
  publicly-grantable start/stop scope, only `Get`)
- `StudyTimeIntent` - "wie lange habe ich {heute/diese Woche/letzte Woche/diesen
  Monat/letzten Monat} gelernt" (custom `TimePeriod` slot, 5 rolling windows - see
  `period_for_time_period` in `strings.py`)
- `RecentSessionsIntent` - "zeig meine letzten Lernsessions"
- `NextSessionIntent` - "wann ist meine nächste Lernsession" (`/api/sessions`, unlike
  `RecentSessionsIntent`/`StudyTimeIntent` which use `/api/sessions/history` - the only
  endpoint that returns future/scheduled sessions at all)
- `CourseGoalsIntent` - "was sind meine Lernziele"
- `StudyProgramsIntent` - "zeig meine Studiengänge"
- `ProgramProgressIntent` - "wie ist mein Fortschritt im Studiengang {ProgramName}" -
  for a custom program, `StudyPrograms.Get` only returns per-group ECTS quotas, not
  actual progress, so this derives completed ECTS itself from `Courses` + `CourseGoals`
  (see `_program_progress`); for the built-in program (no DB row, no int id to call
  `StudyPrograms.Get` with at all) this instead reads `Metrics.GetSummary`'s
  `Ects.{Earned,Total}` with `program=0`, which resolves the built-in program
  unconditionally server-side
- `SearchNotesIntent` - "suche Notizen zu {SearchQuery}"
- `NotesOverviewIntent` - "wie viele Notizen habe ich insgesamt"
- `CreateNoteIntent` - "erstelle eine Notiz {NoteContent}"
- `AMAZON.HelpIntent` / `AMAZON.FallbackIntent` / `AMAZON.CancelIntent` /
  `AMAZON.StopIntent` - built-ins

Every StudyAtrium-backed intent shares the same account-linking resolution
(`_resolve_api_key`/`_link_account_response` in `handlers.py`) - falls back to a
`LinkAccountCard` prompt if the account isn't linked yet or the link expired.

Deliberately not exposed via voice: deleting/editing notes, sessions, or course
goals - too easy to target the wrong item without a visual confirmation step. Would
need a real confirmation-dialog design first, not just wiring up the existing
`Delete`/`Update` scopes.

## Languages

Supports `de-DE` (default/fallback for any unrecognized locale) and `en-US`. All
handler logic (API calls, ECTS math, session-window filtering, fuzzy program-name
matching) is shared and language-independent; every user-facing string lives in
`strings.py`'s `DeStrings`/`EnStrings` classes, looked up per-request via
`get_strings(get_locale(handler_input))`. Adding another language means adding one
new `_Strings` subclass and a matching interaction model in the Alexa Developer
Console's locale tab for that language - no handler changes needed. Each locale needs
its own interaction model configured in the console (Build tab -> Add a new locale);
this repo doesn't track the interaction model JSON itself, since it only ever lives in
the console.

## Development

```bash
uv sync
cp .env.example .env   # fill in ALEXA_SKILL_ID from the Alexa Developer Console
uv run uvicorn studylife_alexa.main:app --reload
uv run pytest
uv run ruff check .
uv run ruff format --check .
```

## Account linking

Any intent that calls StudyAtrium on the user's behalf (`CoursesIntent` and onward) needs
account linking - a small OAuth 2.0 Authorization Code Grant server
(`oauth_provider.py`) wraps StudyAtrium's own generic connect flow
(identity-contract-v1 SS2, the same one [studylife-cli](https://github.com/lukislp/studylife-cli)
uses), rather than exposing StudyAtrium's login to Alexa directly.

**Multi-tenant**: this server is not wired to one fixed StudyAtrium instance. Every user
names their own self-hosted instance during linking - `/authorize` shows a small form
asking for it (pinging `/api/system/version` first to catch a typo'd/unreachable URL
before ever redirecting there) - and that URL travels alongside their API key through
the whole flow (see `oauth_store.py`'s module docstring). Two different people (or two
accounts on the *same* shared instance - the instance URL is just routing, not
identity) can link independently without stepping on each other.

The five-minute authorization codes are stored only as SHA-256 hashes (`token_hash.py`),
so a copy of the database holds no code that could be redeemed. Codes written in
plaintext by an older release are hashed in place on startup. During an overlapping
rollout, a code an old instance issues after that step cannot be redeemed; the user
simply starts the link again.

Setting this server up (once, by whoever deploys it) still needs:

1. Register this skill as an ordinary add-on on **your own**
   [studylife-developers](https://github.com/lukislp/studylife-developers) instance
   (each user who wants to link an account does this on THEIR OWN instance, not the
   deployer's): **Client ID**: `studylife-alexa`, **Allowed redirect URIs**:
   `https://<your-public-url>/oauth/studylife/callback`. Scopes, matching the intents
   in [Status](#status) above: Read the course catalog, Read live timer state, Read
   session history, Read course goals, Read study programs, Read metrics summary,
   Search notes, Create notes.
2. Generate a client ID/secret pair for Alexa itself and a token encryption key:
   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(32))"  # x2, for ALEXA_CLIENT_ID/SECRET
   python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
   ```
3. In the Alexa Developer Console's **Account Linking** page:
   - Authorization URI: `https://<your-public-url>/authorize`
   - Access Token URI: `https://<your-public-url>/token`
   - Client ID / Secret: the values generated above
   - Client Authentication Scheme: HTTP Basic (or Credentials in request body - both are
     accepted, see `oauth_provider.py`'s `_extract_client_credentials`)
   - Scope: `studylife` (any non-empty value works - this server doesn't currently
     differentiate scopes)
   - Copy **all three redirect URLs** Alexa now shows (one per regional companion app -
     see `config.py`'s own comment on `alexa_redirect_uris`) into `ALEXA_REDIRECT_URIS`,
     comma-separated
4. Set `ALEXA_PUBLIC_URL`, `ALEXA_CLIENT_ID`, `ALEXA_CLIENT_SECRET`, `ALEXA_REDIRECT_URIS`,
   and `ALEXA_TOKEN_ENCRYPTION_KEY` (see `.env.example`).
5. In the Alexa app (or the console's Test tab), linking the account opens
   `/authorize`, which asks for the user's own StudyAtrium instance URL, then redirects to
   THAT instance's own login/consent page - approve it, and StudyAtrium redirects back
   through this server to Alexa.

`/authorize` is public and contacts the instance URL a visitor types in, so that URL is
restricted: it must be a plain `https://` address, and every address its host resolves to
must be publicly routable (loopback, private, link-local and similar ranges are refused;
redirects are not followed, the request times out after 5 s and the response is capped at
4 KB). Optionally set `ALEXA_ALLOWED_INSTANCE_HOSTS` to a comma-separated list of
hostnames to accept only those instances (unset = any public https host, so self-hosting
works without configuration).

## Account deletion (purge endpoint)

When a StudyAtrium account is deleted, the server calls every add-on that holds data for that
person. For this add-on:

```
POST /internal/users/{user_id}/purge
X-StudyLife-Shared-Secret: <STUDYLIFE_PURGE_SECRET>
{"key_hashes": ["<sha256 hex of an API key issued to this add-on>", ...], "instance_url": "https://studyatrium.example"}
```

Every authorization code, access token and refresh token is stored with the StudyAtrium user id
(`studylife_user_id`; from the assertion exchange for new links) next to the encrypted API key
and the instance URL. A row is deleted when its decrypted key hashes (SHA-256) to a listed
digest, **or** when its user id equals the one in the path and its instance (compared as an
origin) equals `instance_url`: the second rule reaches a link whose key was revoked before the
account was deleted, when `key_hashes` is empty. Without `instance_url` (an older server) only
key hashes match, since a user id means a different person on another instance. One transaction,
idempotent, `204` also when nothing matched. `key_hashes` may be empty, holds at most 50
lowercase hex digests (`422` otherwise); unknown fields are ignored; a wrong or missing secret
is `401`. Only counts are logged, never keys or hashes. The StudyAtrium server sends
`instance_url` when its `Fido2:Origins` pins the public origin.

**Existing rows.** The column is added in place on start. A row from before it has no user id
until its refresh token is next used: the renewal asks the instance (`GET /api/auth/whoami`)
whose key it is and records the id on the new tokens. If that call answers `401` the key is
revoked or the account is gone, so all rows of the key are deleted and the renewal is refused;
an outage or any other answer changes nothing. The skill-request path does the same on a `401`
(and asks the user to link again). What remains: a legacy link that is never renewed again and
whose key was revoked earlier has no user id and no listed hash, so an account deletion cannot
find it; the hourly retention sweep removes it at its expiry, at most 90 days after its last
renewal.

| Variable | Purpose |
|---|---|
| `STUDYLIFE_PURGE_SECRET` | Shared secret for the route. Unset or empty = the route answers `503` (off, never open). Same value as the server's `AddonPurge:Alexa:SharedSecret`. |

The route is not on the public Tailscale Funnel; a NetworkPolicy
(`k8s/04-network-policies.yaml`) lets only the StudyAtrium server pods reach it. A StudyAtrium
instance outside this cluster needs its own network path to this service's port to use it.

An hourly background sweep additionally deletes expired authorization codes, access tokens and
refresh tokens and stale pending authorizations, so no expired credential lingers (see
[PRIVACY.md](PRIVACY.md#data-retention)).

### TLS

The purge call carries the shared secret and the SHA-256 hashes of the user's API keys, so it should not cross the network in plain text. With both files set, [`tls.py`](src/studylife_alexa/tls.py) starts a second `uvicorn.Server` in the same process that serves the same app over HTTPS on `STUDYLIFE_ALEXA_TLS_PORT` (default `8443`), TLS 1.2 minimum. Only one file set, an unloadable certificate or a port that cannot be bound stops the start, so the service never runs without the TLS listener it was asked for. uvicorn does not reload certificates itself; `tls.py` checks the files periodically and loads a renewed pair into the running listener, so new handshakes use it without a restart. Port `8000` stays plain HTTP for the kubelet probes.

| Variable | Default | Meaning |
| --- | --- | --- |
| `STUDYLIFE_ALEXA_TLS_CERT_FILE` | *(unset)* | PEM certificate chain. Set together with the key file, or not at all. |
| `STUDYLIFE_ALEXA_TLS_KEY_FILE` | *(unset)* | PEM private key. |
| `STUDYLIFE_ALEXA_TLS_PORT` | `8443` | Port of the HTTPS listener. |
| `STUDYLIFE_ALEXA_TLS_RELOAD_INTERVAL_SECONDS` | `300` | How often the files are checked for a renewed certificate. |

Unset (the default), the add-on only serves plain HTTP, which a single-host Docker Compose setup on a private network keeps working with: StudyAtrium then reaches it over `http://` and logs a warning at startup. To encrypt the hop:

1. Issue a certificate whose subject alternative names include the host name StudyAtrium uses in `AddonPurge__Alexa__BaseUrl` (for example the Compose service name `studylife-alexa`), signed by a CA of your own. In k3s this is the cert-manager `Certificate` in [`k8s/06-tls-certificate.yaml`](k8s/06-tls-certificate.yaml), issued by StudyAtrium's internal CA.
2. Mount the certificate and key into the container and set the two `STUDYLIFE_ALEXA_TLS_*_FILE` variables.
3. Give StudyAtrium the CA certificate (`AddonTls__CaCertificatePath`) and switch the URL to `AddonPurge__Alexa__BaseUrl=https://studylife-alexa:8443`. StudyAtrium validates the chain and the host name; there is no setting that turns the validation off. Once every add-on serves TLS, `AddonTls__RequireHttps=true` makes StudyAtrium refuse any `http://` add-on URL.

Rollout in k3s, in this order: (1) merge and release this repository (Certificate, port and TLS variables through Flux; the listener starts with the release image); (2) apply the updated `k8s/04-network-policies.yaml` by hand (it only adds `8443` and is not Flux-managed); (3) StudyAtrium's switch of `AddonPurge__Alexa__BaseUrl` to `https://studylife-alexa.studylife-alexa.svc.cluster.local:8443` and the removal of `AddonPurge__Alexa__AllowPlainHttp` (StudyAtrium repository). Purges that fail in between stay in StudyAtrium's outbox and are retried, never dropped.
## Deployment

Self-hosted (K3s + Tailscale Funnel), same pattern as
[studylife-mcp](https://github.com/lukislp/studylife-mcp)'s HTTP transport. Set
`ALEXA_VERIFY_REQUESTS=true` (the default) in any deployed environment - it's only ever
disabled for local testing with a hand-crafted, unsigned request body.

## Metrics

`GET /metrics` exposes Prometheus text-format metrics on the same port as everything
else (8000) - unauthenticated, same as
[studylife-mcp](https://github.com/lukislp/studylife-mcp)'s and
[studylife-ai](https://github.com/lukislp/studylife-ai)'s own `/metrics`. Process/platform
collectors (memory, GC, uptime) come for free from `prometheus_client`'s default registry;
this service adds five of its own:

| Metric | Type | Labels | Shows |
|---|---|---|---|
| `studylife_alexa_request_duration_seconds` | Histogram | `route`, `method` | HTTP latency per route |
| `studylife_alexa_requests_total` | Counter | `route`, `method`, `status_class` | HTTP request volume and status (`2xx`/`3xx`/`4xx`/`5xx`) |
| `studylife_alexa_upstream_requests_total` | Counter | `target`, `outcome` | Outbound-call volume to StudyAtrium, by outcome (`ok`/`http_error`/`failed`/`timeout`) |
| `studylife_alexa_upstream_request_duration_seconds` | Histogram | `target` | Outbound-call latency to StudyAtrium |
| `studylife_alexa_intents_total` | Counter | `intent`, `outcome` | Alexa intent/request volume and outcome (`ok`/`error`) |

`route` is always the matched route's own path template (never a raw path, so a 404 probe
can't inject unbounded label values) - unmatched paths are labeled `"unmatched"`. `target`
is always `"studylife-api"` today - every outbound call this service makes goes to
whatever StudyAtrium instance the caller linked their account against - kept as a label for
consistency with the sibling repos' own upstream metrics. `intent` is the bounded
intent/request name (e.g. `CoursesIntent`, `LaunchRequest`), never user utterance text or
slot values.

Scraped by the existing self-hosted Prometheus in the `homelab-infra` repo
(`monitoring/01-prometheus.yaml`), as part of the same telemetry rollout already covering
studylife-mcp and studylife-ai.

## Privacy & Terms

[PRIVACY.md](PRIVACY.md) / [TERMS.md](TERMS.md) - the URLs the Alexa Developer Console's
Distribution tab wants (link directly to the GitHub blob, e.g.
`https://github.com/lukislp/studylife-alexa/blob/main/PRIVACY.md` - no separate hosting
needed, same pattern as [studylife-capture](https://github.com/lukislp/studylife-capture)'s
own `PRIVACY.md`).

The account-linking pages load no third-party resources: the DM Sans and DM Mono fonts are
vendored as woff2 files under `src/studylife_alexa/static/fonts/` (SIL Open Font License 1.1,
license texts alongside) and served by this app at `/static/fonts/`. Outside this server the
skill only talks to the user's own StudyAtrium instance and, via the Alexa platform, Amazon -
see [PRIVACY.md](PRIVACY.md#where-data-goes). The publisher is named in the imprint at
<https://lktec.org/impressum>.

## License

AGPL-3.0
