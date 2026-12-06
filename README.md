# mcp-sqlite

A SQLite MCP server using Streamable HTTP at `/mcp`.

## Run with Docker Compose

```bash
mkdir -p data
cp /path/to/your.db data/db.sqlite  # optional; an empty database is created if missing
docker compose up -d --build
docker compose logs -f
```

Tagged releases (`v*`) are published to GitHub Container Registry as
`ghcr.io/poaudet/mcp-sqlite`, with both the release tag and `latest` tags.
To use the published image instead of building locally, pull it with:

```bash
docker pull ghcr.io/poaudet/mcp-sqlite:latest
```

The server listens on `http://localhost:8000/mcp`. Configure an MCP client with:

```json
{
  "mcpServers": {
    "sqlite": {
      "url": "http://localhost:8000/mcp",
      "transport": "http"
    }
  }
}
```

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `DB_PATH` | `/data/db.sqlite` | SQLite database file |
| `READ_ONLY` | `false` | Set to `true`, `1`, or `yes` to block writes |
| `DATABASES_FILE` | _(unset)_ | Path to a JSON file mapping aliases to database files (see below) |
| `MAX_ROWS` | `200` | Default maximum rows returned by `read_query` (capped at 1000) |

## Multiple databases

Set `DATABASES_FILE` to a JSON file, e.g. `/data/databases.json`:

```json
{ "sales": "/data/sales.db", "users": "/data/users.db" }
```

(`[{"alias": "sales", "path": "/data/sales.db"}]` is also accepted.) Every tool
takes an optional `database` alias argument, and `list_databases` shows the
aliases. The first entry is the default. The file is re-read on every call, so
you can add or change databases without restarting the server. When
`DATABASES_FILE` is unset, `DB_PATH` is used.

`list_tables`, `describe_table`, and `read_query` inspect the database.
`write_query` runs INSERT, UPDATE, DELETE, or DDL statements, and `create_table`
creates a table. `read_query` accepts SELECT/WITH queries only and enforces
read-only access. When `READ_ONLY` is enabled, SQLite query-only mode is also
enabled and the write tools are blocked.

The Docker image installs `mcp>=1.9.0,<2.0.0`, which supports
`transport="streamable-http"`.
