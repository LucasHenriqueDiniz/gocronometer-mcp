# gocronometer-mcp

<img src=".github/assets/banner.png" alt="A drawing of how it works: an AI assistant talks to the MCP server on your machine, which reads and writes in the Cronometer diary" width="100%" />

Lets Claude, Codex or any other MCP client work with your [Cronometer](https://cronometer.com) diary. Ask "can I eat this today?", "how much protein is missing?" or "add 200 g of rice to lunch", and it looks at the diary, answers, and writes if you allow it.

It runs on your machine and talks only to Cronometer. **It starts without permission to write**, and even with it every change has to be confirmed.

## Setting it up

You need [Go](https://go.dev/dl/) and a Cronometer account.

```bash
git clone https://github.com/LucasHenriqueDiniz/gocronometer-mcp
cd gocronometer-mcp
go build -o bin/gocronometer-mcp ./cmd/gocronometer-mcp      # on Windows, end the name with .exe
cp .env.example .env                                         # then put your login in it
```

Add it to your client. In Claude Desktop, that is `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "cronometer": {
      "command": "/path/to/gocronometer-mcp/bin/gocronometer-mcp",
      "env": { "CRONOMETER_ENV_FILE": "/path/to/gocronometer-mcp/.env" }
    }
  }
}
```

Restart the client and ask it to call `ping`.

<details>
<summary>Or give this text to an assistant and let it do the work</summary>

```text
Please set up the Cronometer MCP locally on my machine.

Repository:
https://github.com/LucasHenriqueDiniz/gocronometer-mcp

Goal:
Install and configure this MCP so I can ask an AI assistant to analyze my
Cronometer diary, check macros, search foods, add foods, remove servings, and
answer questions like "can I eat this today?".

Steps to perform:
1. Clone the repository to a sensible local folder.
2. Confirm Go is installed. If Go is missing, tell me exactly what I need to
   install before continuing.
3. Build the MCP executable from the repository root:
   go build -o bin/gocronometer-mcp.exe ./cmd/gocronometer-mcp
4. Create a .env file by copying .env.example.
5. Ask me to fill these values in .env, but never print, log, commit, or invent
   my credentials:
   CRONOMETER_USERNAME
   CRONOMETER_PASSWORD
   CRONOMETER_TIMEZONE
   CRONOMETER_ENABLE_WRITE
6. Configure my MCP client to run the built executable over stdio.
7. Set CRONOMETER_ENV_FILE to the absolute path of the local .env file.
8. For Claude Desktop, edit claude_desktop_config.json and add a server named
   cronometer.
9. For Codex, edit ~/.codex/config.toml and add a cronometer MCP server entry.
10. After I fill .env, restart the MCP client and test the server with ping.
11. If ping succeeds, run a read-only macro_summary or analyze_day test.
12. If CRONOMETER_ENABLE_WRITE=true, remind me that write tools still require
    confirm=true and dry_run=false on each call.

Security rules:
- Keep .env private.
- Do not commit .env, HAR files, bin/, or executable files.
- Do not expose this stdio MCP directly to the public internet.

When setup is complete, tell me:
- The repository folder path.
- The executable path.
- The config file you edited.
- Whether ping passed.
- One example prompt I can use to test food analysis.
- Recommended next steps: restart the MCP client after .env changes, keep write
  mode disabled until I am ready, and test with read-only analysis first.
```

</details>

## What it can do

| tool | description |
|------|-------------|
| `ping` | Checks that the MCP server is running and reports whether credentials/write configuration are present. |
| `export_servings` | Exports serving records for a date range. |
| `macro_summary` | Summarizes calories, protein, carbs, fat, fiber, sugar, sodium, and food count for one day. |
| `analyze_day` | Returns daily totals, group totals, and top foods by energy. |
| `search_foods` | Searches Cronometer foods and returns `food_id` / `measure_id` values. |
| `get_day_info` | Loads diary day info and returns `serving_id` values for removal. |
| `can_i_eat` | Compares a planned food against current day macros and optional targets. |
| `add_food_to_diary` | Dry-runs or writes a food diary entry using Cronometer's GWT updateDiary call. |
| `remove_serving` | Removes a diary entry by `serving_id`. |
| `add_weight` | Adds a weight biometric. The captured payload verifies kilograms. |

To let it write, set `CRONOMETER_ENABLE_WRITE=true` in the `.env`. [docs/configuration.md](docs/configuration.md) has every setting and a test by hand.

## Before you use it

Cronometer has no public API. This uses the same address as its website, so it can stop when the site changes. It is for one person and their own data, not for a product: for that, Cronometer has a business plan.

## Credits

The client that talks to Cronometer is [gocronometer](https://github.com/jrmycanady/gocronometer), by jrmycanady. I added the MCP server, the food search and the writing. The client also works alone, in a Go program: [docs/go-client.md](docs/go-client.md).

## License

[GPL-2.0](LICENSE.md), the same as the original.
