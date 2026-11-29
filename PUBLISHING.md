# Publishing PocketDex MCP

The repo is ready for two distribution channels. PyPI is the blocker for both:
once the package is on PyPI, the official MCP registry entry can point at it.

## 1. PyPI (one-time setup, then automated)

The workflow is already in `.github/workflows/publish.yml`. It uses
[PyPI trusted publishing](https://docs.pypi.org/trusted-publishers/), so no API
token or repository secret is needed.

One-time setup:

1. Sign in at <https://pypi.org>.
2. Open <https://pypi.org/manage/account/publishing/>.
3. Add a **pending trusted publisher** with exactly these values:

   | Field | Value |
   |---|---|
   | PyPI project name | `pocketdex-mcp` |
   | Owner | `sujalkumar1029-gif` |
   | Repository name | `pocketdex-mcp` |
   | Workflow name | `publish.yml` |
   | Environment name | `pypi` |

4. Run the workflow once:

   ```bash
   gh workflow run publish.yml --repo sujalkumar1029-gif/pocketdex-mcp
   gh run watch --repo sujalkumar1029-gif/pocketdex-mcp
   ```

After that, every published GitHub release also publishes to PyPI.

Verify:

```bash
uvx pocketdex-mcp --help
```

Then update the README install section to lead with `uvx pocketdex-mcp`.

## 2. Official MCP registry

The package is on PyPI and `server.json` is already in the repo. Keep the
`description` under 100 characters, and bump both `version` fields together on
each release:

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "io.github.sujalkumar1029-gif/pocketdex-mcp",
  "title": "PocketDex",
  "description": "Dependency-free local code index over MCP: FTS5 search, ranked snippets, per-project DBs.",
  "repository": {
    "url": "https://github.com/sujalkumar1029-gif/pocketdex-mcp",
    "source": "github"
  },
  "version": "0.2.3",
  "packages": [
    {
      "registryType": "pypi",
      "identifier": "pocketdex-mcp",
      "version": "0.2.3",
      "transport": {
        "type": "stdio"
      },
      "runtimeHint": "uvx"
    }
  ]
}
```

Install the publisher and publish:

```bash
# macOS/Linux, adjust the version if needed
curl -sL "https://github.com/modelcontextprotocol/registry/releases/latest/download/mcp-publisher_linux_amd64.tar.gz" | tar xz
./mcp-publisher login github
./mcp-publisher publish
```

`login github` opens a device-code flow. The namespace
`io.github.sujalkumar1029-gif` is verified by that GitHub login.

## 3. Other directories

These are worth submitting after PyPI is live:

- [Smithery](https://smithery.ai) — `npx @smithery/cli mcp publish`
- [PulseMCP](https://www.pulsemcp.com/submit)
- [mcp.so](https://mcp.so/submit)
- [Glama](https://glama.ai/mcp/servers) — already listed
- [M8ven](https://m8ven.ai) — already claimed, badge in README
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers/pull/18334) — PR open

## Current status

- [x] GitHub repo public, MIT, tests on Python 3.10–3.13
- [x] Glama listing + README badge
- [x] M8ven claimed + README badge
- [x] awesome-mcp-servers PR open, mergeable
- [x] PyPI trusted publisher configured
- [x] PyPI package published (0.2.3 includes the `mcp-name` marker for registry verification)
- [x] Official MCP registry entry (`io.github.sujalkumar1029-gif/pocketdex-mcp@0.2.3`, active)
- [ ] Smithery / PulseMCP / mcp.so
