# Configuration

What the server reads, how to let it write in the diary, and how to test it by hand.

The read and analysis tools use the existing export methods and require
Cronometer credentials in the process environment:

```powershell
$env:CRONOMETER_USERNAME = "you@example.com"
$env:CRONOMETER_PASSWORD = "your-password"
$env:CRONOMETER_TIMEZONE = "America/Sao_Paulo"
go run ./cmd/gocronometer-mcp
```

The server also loads `.env` from the current working directory by default. Set
`CRONOMETER_ENV_FILE` to use a different file.

On Windows, you can also build a standalone executable:

```powershell
go build -o bin\gocronometer-mcp.exe ./cmd/gocronometer-mcp
```

`add_food_to_diary` defaults to `dry_run=true`. To allow writes, set:

```powershell
$env:CRONOMETER_ENABLE_WRITE = "true"
```

Each write call still requires `confirm=true` and `dry_run=false`. The native
write path supports decimal amounts and optional `time` in `HH:MM` format.
Use `search_foods` first when you need exact `food_id` and `measure_id` values.
For beverages, pass `selected_tab="BEVERAGES"` and `category_id=4`.

`add_weight` also requires `CRONOMETER_ENABLE_WRITE=true`, `confirm=true`, and
`dry_run=false`. The captured HAR verifies `kg`; other units need another
capture before they should be trusted.

Diary notes are not implemented yet. The HAR labeled as adding a note captured
an `addBiometric` request, not a note text write.

If you want to override the native GWT write path, provide a separate adapter
command that reads the JSON payload from stdin and performs the Cronometer write:

```powershell
$env:CRONOMETER_ADD_FOOD_COMMAND = "C:\path\to\your\cronometer-add-food-adapter.exe"
```

## Claude Desktop Example

Add a server entry that runs this command from the repository directory:

```json
{
  "mcpServers": {
    "cronometer": {
      "command": "C:\\path\\to\\gocronometer-mcp\\bin\\gocronometer-mcp.exe",
      "args": [],
      "env": {
        "CRONOMETER_USERNAME": "you@example.com",
        "CRONOMETER_PASSWORD": "your-password",
        "CRONOMETER_TIMEZONE": "America/Sao_Paulo"
      }
    }
  }
}
```

## Manual Smoke Test

Once Go is installed and available in `PATH`, this JSON-RPC input should return
an MCP initialization response, a tool list, and a `ping` result:

```powershell
@'
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"manual","version":"0"}}}
{"jsonrpc":"2.0","method":"notifications/initialized","params":{}}
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}
'@ | go run ./cmd/gocronometer-mcp
```
