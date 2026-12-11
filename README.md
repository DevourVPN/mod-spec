# Devour Mod Manifest

English · [Русский](README.ru.md)

A Devour mod is a public GitHub repository with a `devour-mod.json` file at the
root of its default branch. The manifest maps tool names to operations provided
by Devour. In v1, a mod can provide an MCP server or add tools to the active
MCP server mod. Desktop mods can provide a panel rendered by Devour using the
[v4 panel contract](PANEL.md).

The [manifest schema](contracts/devour-mod.schema.json) uses JSON Schema Draft
2020-12. The sections below describe the additional limits enforced by Devour.
[JSON Schema specification](https://json-schema.org/draft/2020-12)

## Installation and updates

1. Put the manifest at the root of the default branch of a public repository.
2. Open **Settings → Mods**, enter `https://github.com/owner/repo`, and select
   **Install or update mod**. The URL may include a `.git` suffix and a trailing slash.
3. Enter the same repository URL to update the mod. Select **Remove** next to
   the mod's name to uninstall it.

Devour lowercases the owner and repository names and uses `owner/repo` as the
installation ID. It requests `GET /repos/{owner}/{repo}/contents/devour-mod.json`
from `api.github.com` over HTTPS with TLS verification. The expected response
is HTTP 200 with a GitHub Contents API object containing `type: "file"`,
`path: "devour-mod.json"`, and `encoding: "base64"`. The decoded byte count
must match `size`, and the Git blob SHA-1 must match `sha`. Devour stores
that SHA as the installed manifest's revision.
[GitHub Contents API](https://docs.github.com/en/rest/repos/contents#get-repository-content)

The UTF-8 manifest may be up to 8 KiB. The GitHub response must be smaller than
16 KiB, and the request has a 15-second timeout. Each user may have up to 32
installed mods. If a download, validation, or write fails, Devour keeps the
previous installation. A successful reinstall replaces the manifest for that
repository, including when its author has restored an older version. Users
start updates themselves.

## Manifest fields

| Field | Type | Rule |
|---|---|---|
| `schema` | Integer | The manifest format version. Devour supports `1`. An incompatible format change requires a new version. |
| `name` | String | Display name in Settings. It must contain 1–80 Unicode characters, including at least one non-whitespace character. Devour rejects Unicode control and format characters in categories `Cc` and `Cf`. |
| `version` | String | The mod version in `major.minor.patch` form. Each component contains one to nine ASCII digits. |
| `provides` | Optional string | The value `mcp` declares an MCP server mod. Omit the field for a package that adds tools to the active MCP server mod. |
| `tools` | Object | One to eight mappings from a tool name to a Devour operation. Each name starts with a lowercase ASCII letter and contains up to 32 lowercase ASCII letters, digits, or underscores. |

Devour rejects unknown fields, format versions, and operations. Each value in
`tools` identifies an operation implemented by the installed version of Devour.
The client supplies the tool's description, input schema, and MCP annotations.
All v1 tools accept an empty argument object `{}`.

## v1 operations

| Operation | Data or effect |
|---|---|
| `status` | VPN state, profile readiness, current entry point, protocol, and profile source. |
| `catalog` | Entry and exit points offered by the subscription, saved server group names, and exit-list status. |
| `exit_check` | Exit-list source, whether a dedicated list request is in progress, profile region, total entries in the list, number of unlocked exits reachable through an available entry point, current exit, and whether selection is available. |
| `open_catalog` | Opens the **Servers** tab in the current window and returns `{"opened":true}`. |
| `route_smoke` | Compares the current entry and selected exit against the client's catalog. Each check returns `pass`, `fail`, or `not_applicable`. |

The `source` field in `exit_check` uses `operator` for the main API, `entry` for a
response from the current entry server, `cache` for a saved list, `profile` for
the region from the profile, and `saved_keys` for a connection through a
user-managed server.

MCP tool names follow `mod_<repo-hash>_<name>`. The repository hash is the first
16 lowercase hexadecimal characters of the SHA-256 digest of the UTF-8
`owner/repo` string. Use `tools/list` to get the exact name to call. Tool names
stay stable while the repository ID and manifest key stay the same.

## Examples

- The [Devour Agent (MCP) mod](examples/mcp-server/devour-mod.json) declares
  `"provides": "mcp"` and four tools.
- The [route-check tool pack](examples/tool-pack/devour-mod.json) adds
  `route_smoke`.

To create your own mod, open [Use this template](https://github.com/DevourVPN/mod-template/generate).
To install an example, copy its manifest to the root of your public repository.

## Connect an agent

Install the MCP mod by repository URL and enable it on its card under
**Settings → Mods**. Devour allows one active MCP server mod at a time.
Switching the active mod replaces its tools, and installed tool packs add
their tools alongside them. Disabling or uninstalling the active mod stops
tool access on the next request, including requests from connected clients.

Keep Devour open. Configure your MCP client to run `devour-cli` with the
`mcp` argument. On Windows, you can use the full path to the installed
`devour-cli.exe`. On macOS, use the executable inside Devour.app with
`--mcp`.

```json
{
  "mcpServers": {
    "devour": {
      "command": "devour-cli",
      "args": ["mcp"]
    }
  }
}
```

Devour supports MCP 2025-11-25 and 2025-06-18 over stdio. Access to the running
app is limited to the local user and, on Windows, to the current session.
The `initialize` request checks for an enabled MCP mod. If Devour is closed
or the mod is disabled, the client receives JSON-RPC error `-32001`.
After installing a tool pack, call `tools/list` again or reconnect the MCP
client to refresh its tool list.
[MCP stdio transport](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) · [MCP tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)
