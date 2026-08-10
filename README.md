# aa-bigco-demo

## Setup

Dependencies are installed from JFrog Artifactory only (public PyPI is disabled). Configure auth via `UV_INDEX_JFROG_USERNAME` / `UV_INDEX_JFROG_PASSWORD` or `~/.netrc` for `fsaiartifact.jfrog.io`.

### Xray blocking (not network timeout)

The PyPI repositories behind **fsai-private-py-AUS-virtual** (and their caches) are now in **Xray Indexed Resources** with automatic indexing. New packages pulled via `uv add` / `uv sync` / `pip install` through JFrog should be indexed and scanned automatically, so "unindexed" timeouts should be rare.

**Retry:** If `uv sync` or `uv add` fails or hangs (e.g. timeout on an unindexed package), **retry after a short delay**. New packages are indexed on first request; a retry may succeed once the artifact is indexed.

**Admin warning:** Ensure packages are not vulnerable. If vulnerable packages are allowed through, that can lead to Xray scanning being stopped for the repo. Prefer pinning to versions that are scanned and have no (or accepted) issues.

Failures that look like "operation timed out" when fetching a wheel are often **JFrog Xray blocking** the download:

- **Unscanned artifacts**: If the artifact is not yet indexed in Xray, "Block unscanned artifacts" can block the download; the client may see a timeout instead of a clear error ([JFrog doc](https://jfrog.com/help/r/xray-how-to-prevent-pypi-client-or-other-clients-timeout-when-block-unscanned-artifacts-is-enabled)).
- **Vulnerable artifacts**: If the artifact was scanned and has violations (e.g. High severity), Xray blocks the download (403).

To verify a specific artifact (e.g. virtualenv) use the JFrog CLI:

```bash
# Find the artifact and its sha256
jf rt search "fsai-private-py-AUS-cache/**/virtualenv-<version>.whl"

# Check Xray: scanned and issues, or "not indexed/cached"
jf xr curl -s -XPOST "/api/v1/summary/artifact" -H "Content-Type: application/json" -d '{"checksums":["<sha256>"]}'
```

If a version is blocked or unscanned, pin a version that is scanned and allowed by your policy, or ask your JFrog/Xray admin to scan the repo or adjust block-unscanned behavior.

**If you still hit timeouts on a specific package:** The cache is in Xray Indexed Resources, so new artifacts should be indexed after first request. If a package still fails (unindexed or vulnerable), pin to a version that is indexed and has no issues (see `jf` commands below), or use the local-wheel workaround only when necessary — avoid vendoring unscanned wheels long-term so Xray can enforce policy.

#### What you can do as non-admin (Options 1 & 2)

**Option 1: `jf scan` / `jf audit` (local, self-service)**
These bypass server-side indexing: they run the Xray indexer locally and scan against Xray’s vulnerability DB. You need a scoped access token with Xray permissions (not just Artifactory).

```bash
# Scan a specific wheel (e.g. after downloading it from public PyPI)
jf scan /path/to/watchdog-6.0.0-cp311-cp311-macosx_10_9_universal2.whl

# Or audit your project’s Python dependency tree
jf audit --python
```

Docs: [LaunchPad – how to run jf scan / jf audit locally](https://futuresecureai.atlassian.net/wiki/spaces/LaunchPad/pages/1144914071).

**Option 2: `POST /api/v1/scanArtifact` (when repo is indexed)**
Requires “Manage Components” permission (not full admin), but **only works for artifacts in repos that are already in Xray’s Indexed Resources**. The PyPI cache is now indexed, so this may succeed for existing artifacts.

```bash
jf xr curl -s -XPOST "/api/v1/scanArtifact" -H "Content-Type: application/json" \
  -d '{"checksums":["6eb11feb5a0d452ee41f824e271ca311a09e250441c262ca2fd7ebcf2461a06c"]}'
```

**Indexing status:** The PyPI cache repo has been added to Xray Indexed Resources (one-time admin change). New packages are indexed and scanned automatically. If you need to request changes or access: FPS board <https://futuresecureai.atlassian.net/jira/software/c/projects/FPS/boards/25>; Confluence: [indexing + policy + watch](https://futuresecureai.atlassian.net/wiki/spaces/DT/pages/1030520835), [access request process](https://futuresecureai.atlassian.net/wiki/spaces/DS/pages/694943772).

#### Removing the `local_wheels` workaround

If you used the workaround (watchdog wheel in `local_wheels/`) while the cache wasn’t indexed, you can switch back to JFrog-only now that the repo is in Xray Indexed Resources:

1. **If you added the path dependency** (e.g. `uv add ./local_wheels/watchdog-....whl`), remove that line from `pyproject.toml` so watchdog is no longer a path dependency.
2. **Delete the folder:**
   `rm -rf local_wheels`
3. **Re-resolve and sync from JFrog:**
   `uv lock && uv sync`

If `uv sync` still times out on watchdog (or another package), that artifact may not be indexed yet; retry after a short delay or confirm with your admin. Avoid adding unscanned wheels back into `local_wheels` so Xray can enforce policy.

#### Fallback: local wheel (only if a package still won’t download from JFrog)

If a specific package still fails (unindexed or blocked) and you need to unblock temporarily, you can satisfy it from a **local wheel** downloaded from public PyPI (e.g. into `local_wheels/`), then `uv add ./local_wheels/<package>-<version>-....whl`. Prefer fixing indexing/vulnerability so you don’t rely on this long-term. `local_wheels/` is in `.gitignore` so wheels are not committed.

**Fail fast:** Timeouts are usually Xray blocks, not slow networks. Use a short HTTP timeout so blocked fetches fail quickly. uv retries 3× per request; with a 5s timeout that’s ~15s max per package (default 30s timeout × 3 ≈ 90s):

```bash
export UV_HTTP_TIMEOUT=5   # use 'export', not 'set' (zsh/mac)
uv sync
```

If you see "Failed to extract archive" with "current value: 1s", the env var wasn’t set (e.g. you used `set` instead of `export`). Run `export UV_HTTP_TIMEOUT=5` then retry.

### Pre-commit (install via Homebrew)

Pre-commit is not in `pyproject.toml` because its dependency `virtualenv` is blocked by Xray (403) or unscanned (timeout) in JFrog. Install pre-commit via Homebrew so you don't pull it from the private index:

```bash
brew install pre-commit
uv sync
```

Then run `pre-commit install` in the repo as usual.
