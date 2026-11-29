# CodeRabbit Plus contributor instructions

## Repository map

- `main.go` implements the local PR and commit review CLI. `main_test.go` covers argument handling and the isolated review flow.
- `hosted_*.go` and `github_app.go` implement the hosted GitHub App service, job queue, runner, and review status. `hosted_test.go` covers the hosted flow.
- `plugins/coderabbit-plus/skills/coderabbit-plus/` contains the bundled review skill. `.agents/plugins/marketplace.json` registers the plugin.
- `Dockerfile`, `service-config.example.json`, and `deploy/` support the hosted Linux runner. See `deploy/README.md` for deployment details.

## Working locally

- Use Go 1.26 or newer and format changed Go files with `gofmt`.
- Run `go test ./...` and `go vet ./...` for Go changes. Run `go build -o coderabbit-plus.exe .` on Windows when validating the executable. The test suite uses fakes for external services and runs locally.
- Preserve the CLI output contract. Successful reviews go to stdout, and progress and diagnostics go to stderr.
- Keep reviews pinned to immutable commits in disposable worktrees. Preserve cleanup of temporary refs and worktrees on success, failure, and cancellation.

### Commit and push each change

- Before wrapping up any change, offer a concrete way to get it into the remote's version history. When the user authorizes it, commit and push the work and verify that the remote has the commit. If any work is still uncommitted or unpushed, say exactly what remains local and why.
- For a small change, such as updating the GPT model presets, offer to commit and push directly to `main`.
- For a larger change, offer to commit and push to a new branch. Push subsequent authorized iterations to that branch. Once the changes have been through iteration, offer to open a pull request.
- Check the working tree and the branch's unpushed commits before publishing. Keep pre-existing work out of the current change unless the user explicitly confirms which files or commits to include. Flag any unrelated local work so the user can decide what to do with it.

## Context7

Use Context7 MCP for current documentation when the user asks about a library, framework, SDK, API, CLI tool, or cloud service. This includes syntax, configuration, migration, library-specific debugging, setup, and CLI usage. Prefer Context7 over web search for library documentation. Skip Context7 for refactoring, writing scripts from scratch, debugging business logic, code review, and general programming concepts.

1. Start with `resolve-library-id` using the library name and the user's question. If the user supplies an exact `/org/project` ID, use it directly.
2. Choose the best match by name, relevance, snippet count, source reputation, and benchmark score. Try another name or query if needed. Use a version-specific ID when the question names a version.
3. Call `query-docs` with the selected ID and the full question. If the results are insufficient, retry with `researchMode: true`.
4. Base the answer on the retrieved documentation.

## Network and GitHub access

- Request network permission before running commands that contact external services, query remote APIs, download packages or artifacts, or access remote Git repositories. Request only the access needed and briefly explain what the command will contact. Run the command directly after approval, even if it can sometimes succeed from a cache.
- Use the authenticated `gh` CLI for GitHub operations. Do not use the GitHub integration or prompt to connect it.
