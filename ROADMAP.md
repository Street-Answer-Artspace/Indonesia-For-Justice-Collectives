# IFJ Community — Roadmap

## Project objective
Deliver the standalone IFJ Community application as a public Cloudflare Worker, isolated from the legacy D1 prototype.

## Current baseline
- Worker name: `ifj-community`
- Entry point: `src/community/standalone-worker.mjs`
- Static assets: `./public`, binding `ASSETS`
- Worker-first routing: all paths
- Production variables: `APP_ENV=production`, `APP_NAME=IFJ Community`
- Standalone deployment does not require D1.
- Complaint intake and tracking remain intentionally disabled.
- Public Community data access uses the isolated Supabase adapter when configured.

## Completed
- Standalone Worker entry point and friendly route handling.
- Static asset integration and canonical route handling.
- Baseline security response headers.
- Public data adapter with bounded read-only operations.
- Tests covering routing, data access, security baseline, and disabled complaint intake.
- Wrangler dry-run validation workflow added to CI.
- Worker name aligned with `ifj-community`.

## Remaining work

### Priority 1 — Release verification
- Keep unit tests and syntax checks green.
- Verify GitHub Actions after each release-related push.
- Verify Cloudflare build/deployment and public routes.
- Run live smoke tests for pages, assets, and API behavior.

### Priority 2 — Security and data readiness
- Review API input validation and output boundaries.
- Verify Supabase schema, RLS policies, and grants against deployed configuration.
- Configure production secrets only when the Supabase integration is ready.
- Review CSP and HSTS before enabling stricter production policies.
- Keep complaint intake disabled until a separate security review approves activation.

### Priority 3 — Product completion
- Clearly document which features are local-only, demo-only, or externally integrated.
- Intelligence Workbench currently uses local/rule-based processing, not a live AI API.
- OSINT Recon performs local file hashing and provides external search links; it is not a network scanner.
- Organisasi is local-first and does not provide cross-device synchronization.
- Kotak Alat is a curated directory, not an integrated service layer.
- UrusWarga remains Coming Soon.

## Release rule
Do not mark a deployment, integration, or security control as complete until it has been verified in its actual target environment.
