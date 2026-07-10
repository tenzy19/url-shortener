# URL Shortener

A simple, production-style URL shortener REST API written in Go. Built as a learning project to practice idiomatic Go project structure, structured logging, configuration management, HTTP routing, and unit/integration testing.

## Features

- **Create short links** — `POST /url` accepts a long URL (and an optional custom alias) and returns a short alias.
- **Redirect by alias** — `GET /{alias}` looks up the original URL and redirects the client to it.
- **Request validation** — incoming payloads are validated (e.g. `url` must be a well-formed URL) using [go-playground/validator](https://github.com/go-playground/validator).
- **Basic Auth** — the URL-creation endpoint is protected with HTTP Basic Auth.
- **Structured logging** — built on the standard library's `log/slog`, with a custom pretty-printed handler for local development and JSON output for dev/prod environments.
- **SQLite storage** — persists shortened URLs using [mattn/go-sqlite3](https://github.com/mattn/go-sqlite3).
- **Config via YAML + env vars** — configuration is loaded with [cleanenv](https://github.com/ilyakaznacheev/cleanenv) from a YAML file, with support for environment variable overrides (e.g. secrets).
- **Tested** — unit tests with mocked dependencies ([testify](https://github.com/stretchr/testify) + [mockery](https://github.com/vektra/mockery)) and end-to-end HTTP tests.

## Tech Stack

| Purpose            | Library                                                              |
|---------------------|-----------------------------------------------------------------------|
| HTTP router          | [go-chi/chi](https://github.com/go-chi/chi)                          |
| JSON rendering        | [go-chi/render](https://github.com/go-chi/render)                    |
| Validation             | [go-playground/validator](https://github.com/go-playground/validator) |
| Config management        | [ilyakaznacheev/cleanenv](https://github.com/ilyakaznacheev/cleanenv) |
| Logging                | `log/slog` (standard library)                                        |
| Database               | SQLite ([mattn/go-sqlite3](https://github.com/mattn/go-sqlite3))     |
| Testing                | [stretchr/testify](https://github.com/stretchr/testify), [vektra/mockery](https://github.com/vektra/mockery) |

## Project Structure

```
├── cmd/
│   └── url-shortener/       # application entry point (main.go)
├── config/
│   └── local.yaml           # local environment config
├── internal/
│   ├── config/               # config struct & loader
│   ├── http-server/
│   │   ├── handlers/
│   │   │   ├── url/save/     # POST /url handler
│   │   │   └── redirect/     # GET /{alias} handler
│   │   └── middleware/logger/ # request logging middleware
│   ├── lib/
│   │   ├── api/               # HTTP client helper (e.g. for tests)
│   │   ├── api/response/       # unified API response format
│   │   ├── logger/             # slog helpers (pretty handler, discard handler)
│   │   └── random/             # random alias generator
│   └── storage/
│       ├── storage.go          # storage-level errors
│       └── sqlite/             # SQLite implementation
├── storage/                   # SQLite database file (local dev)
└── tests/                     # end-to-end HTTP tests
```

## Getting Started

### Prerequisites

- Go 1.25+
- SQLite (bundled via `mattn/go-sqlite3`, requires CGO enabled)

### Installation

```bash
git clone https://github.com/<your-username>/url-shortener.git
cd url-shortener
go mod download
```

### Configuration

The app reads its configuration from a YAML file, whose path is provided via the `CONFIG_PATH` environment variable.

```bash
export CONFIG_PATH=./config/local.yaml   # Linux/macOS
$env:CONFIG_PATH="./config/local.yaml"   # Windows PowerShell
```

Example `config/local.yaml`:

```yaml
env: "local" # local, dev, prod
storage_path: "./storage/storage.db"
http_server:
  address: "localhost:8082"
  timeout: 4s
  idle_timeout: 60s
  user: "myuser"
  password: "mypass"
```

> ⚠️ Don't commit real credentials. Use `HTTP_SERVER_PASSWORD` as an environment variable override, or keep a `config/local.yaml.example` with placeholder values and `.gitignore` the real file.

### Running the app

```bash
go run ./cmd/url-shortener
```

Or build and run the binary:

```bash
go build -o url-shortener ./cmd/url-shortener
./url-shortener
```

## API Reference

### Create a short URL

```
POST /url
Authorization: Basic <base64(user:password)>
Content-Type: application/json

{
  "url": "https://example.com",
  "alias": "custom-alias"   // optional
}
```

**Response**

```json
{
  "status": "OK",
  "alias": "custom-alias"
}
```

### Redirect to the original URL

```
GET /{alias}
```

Responds with an HTTP `302 Found` redirect to the original URL, or a JSON error if the alias doesn't exist.

## Running Tests

```bash
go test ./...
```

Generate mocks (if interfaces change):

```bash
go generate ./...
```

## License

This project is available under the [MIT License](LICENSE).