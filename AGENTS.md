# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal Go HTTP server project.

### Services

| Service | Command | Port | Notes |
|---|---|---|---|
| Go HTTP server | `go run main.go` | 8080 | Override with `PORT` env var |

### Common commands

- **Build:** `go build -o test-cursor-go .`
- **Test:** `go test -v ./...`
- **Lint/Vet:** `go vet ./...`
- **Run dev server:** `go run main.go` (listens on `:8080` by default)

### Notes

- Go 1.22+ is available in the environment. No additional system dependencies needed.
- The server uses only the standard library; there are no third-party dependencies to install.
