# IFJ Community Work Checklist

## A. Repository and CI
- [x] Standalone Worker configuration uses `ifj-community`.
- [x] Standalone entry point and assets are configured.
- [x] D1 is excluded from standalone deployment.
- [ ] Align Worker-name test assertion with Wrangler configuration.
- [ ] Pass local unit tests and syntax checks.
- [ ] Push changes to `main`.
- [ ] Confirm GitHub Actions passes, including Wrangler dry-run.

## B. Deployment
- [ ] Verify Cloudflare is connected to this exact repository.
- [ ] Deploy to staging and verify the Worker URL.
- [ ] Smoke-test pages, routes, and APIs.

## C. Data and security
- [ ] Verify Supabase migrations, RLS, grants, and secrets.
- [ ] Review CSP and HSTS.
- [ ] Audit API validation, rate limits, privacy, retention, and logs.
- [ ] Keep complaint intake disabled until its security design is approved.

## D. Product acceptance
- [ ] Verify Intelligence Workbench limitations and integrations.
- [ ] Verify OSINT Recon scope and safe behavior.
- [ ] Verify Organisasi local-first behavior and sync limitations.
- [ ] Verify Kotak Alat links and integrations.
- [ ] Define and implement UrusWarga beyond Coming Soon.
- [ ] Run browser and Android acceptance tests.

## E. Release
- [ ] Record verified deployment and test evidence.
- [ ] Review remaining risks before production release.
- [ ] Evaluate IFJ Core integration separately; do not modify Core in this work.
