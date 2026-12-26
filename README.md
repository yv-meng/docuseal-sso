# DocuSeal Sign Hub (docuseal-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for DocuSeal.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream DocuSeal
  `/up` endpoint (default `http://127.0.0.1:3000`).
- **Webhook bridge**: `POST /v2/proxy/docuseal-sso/api/webhook` normalizes DocuSeal event payloads
  (`type`/`action` or `event` strings; `submission`/`submitter`/`template`/`user`/`data` blocks):
  - submissions: `submission-created`/`submission-updated`/`submission-completed` (low),
    `submission-expired`/`submission-archived`/`submission-event` (medium), `submission-declined`/`submission-error` (high)
  - submitters: `submitter-created`/`submitter-updated`/`submitter-sent`/`submitter-opened`/`submitter-completed` (low),
    `submitter-archived`/`submitter-event` (medium), `submitter-declined`/`submitter-error` (high)
  - templates: `template-created`/`template-updated` (low), `template-archived`/`template-event` (medium), `template-error` (high)
  - users / teams / auth: `user-*`, `team-*`, `api-key-*`, `login-failed` (high), `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=docuseal-sso --name="DocuSeal Sign Hub" \
  --adapter=docuseal --upstream=http://127.0.0.1:3000 \
  --repo=https://github.com/yv-meng/docuseal-sso --version=1.0.0
python3 test_deb_local.py docuseal-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/docuseal-sso.sock` | TOS platform proxy |
| `/usr/local/docuseal-sso/data`, `logs` | config + audit logs |
| system user/group `docuseal-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
