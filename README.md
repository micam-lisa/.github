# .github

Organisation-level GitHub configuration for `micam-lisa`:

- `profile/README.md` — org landing page
- `ISSUE_TEMPLATE/` — bug reports (with HAL-probe checklist) and feature-port proposals (feature-matrix references)
- `PULL_REQUEST_TEMPLATE.md` — verification + honesty checklist
- `.github/workflows/build-android.yml` — reusable Android build workflow (`workflow_call`) for repos that build standalone

Per-repo CI that needs the composite layout lives in
`camera-ui/.github/workflows/build.yml` (checks out sibling repos).
