# .github

Shared GitHub Actions workflows.

- `.github/workflows/docker-build.yml`: native multi-arch (amd64 + arm64) image build, pushed to GHCR. Usage in the file header.
- `actions/determine-version`: release version from the pushed `v*` tag, else latest release + 1 patch. `uses: janthoXO/.github/actions/determine-version@main`, output `version`.
