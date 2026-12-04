# Smoke Test

## What This Verifies

This CI workflow `Vote App Container Smoke Test` validates that proposed changes to the `vote` service build into a production Docker image and serve HTTP traffic:

1. Builds the default/final target of `./vote/Dockerfile` using `./vote` as the build context.
2. Starts a detached container exposing container port `80` to host port `3000`.
3. Runs `GET /` with a bounded 30-second timeout and asserts an `HTTP 200` response.
4. Captures container logs for troubleshooting if startup fails, then removes the test container.

---

## Baseline & Tool Versions

- **Baseline Commit:** `63e9150ca17af4ed05880d4245e486481f73fcb4`
- **Final Commit:** `41b8d0ecba972ba342a7efc6c991380d1426faa2`
- **CI Runner:** GitHub-hosted `ubuntu-24.04`
- **Container Engine / Tools:** Docker Engine & `curl` (installed on `ubuntu-24.04`; versions are logged in the "Record environment and commit metadata" CI step)

---

## How to Rerun It

- **In GitHub Actions:** Push a new commit to the pull request branch, or open the failed/completed check run in the **Actions** tab and click **Re-run all jobs**.
- **Locally:**

  ```bash
  docker build -t vote-smoke-local -f ./vote/Dockerfile ./vote
  docker run -d --name vote-local -p 3000:80 vote-smoke-local
  curl -i http://localhost:3000/
  docker rm -f vote-local
  ```

---

## Known Limitation

This smoke test runs the `vote` container in isolation without Redis or the downstream worker/database stack. While `GET /` succeeds without Redis, submitting a vote (`POST /`) or verifying end-to-end persistence is not covered by this check.

---
