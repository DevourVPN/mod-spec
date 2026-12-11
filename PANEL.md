# Embedded desktop panels in Devour v4

English · [Русский](PANEL.ru.md)

Use the [desktop manifest schema](contracts/devour-companion-mod.schema.json)
and set `schema` to `4`. For each architecture you support, publish a single
executable asset of at most 100 MiB in GitHub Releases. Its tag is `v` followed
by the manifest version. The manifest lists its name and SHA-256. Include the
runtime programs, default profiles and other required assets in that package.
Installation uses the repository URL in **Settings → Mods**.

When a user opens the panel, Devour verifies the asset again and starts it
with `--devour-panel-v1` as the current ordinary user. Devour owns the panel
layout, controls and navigation. The mod owns its state and behavior. It
keeps running when a user returns to the list. On stdin EOF the worker should
stop its subprocesses and exit. Devour closes stdin on quit, removal or a
successful replacement. Where a system permission is needed, expose it as a
user-triggered action with the operating system's authorization mechanism.

## Standard input and output

Send UTF-8 JSON objects, one per line terminated with `LF`, up to 64 KiB per
line. Write diagnostic messages to stderr. Start with one `panel` object.
Its `rows` are ordered and each has a unique ASCII `id`, a `kind` and a
plain-text `label`. Supported kinds are `text`, `input`, `multiline`, `select`
and `action`.

```json
{"type":"panel","title":"Local tools","rows":[{"id":"status","kind":"text","label":"Status"},{"id":"refresh","kind":"action","label":"Refresh"}]}
```

Send a `state` object after the descriptor and whenever the panel's state
changes. Its `rows` map is keyed by descriptor ID. Each entry can contain a
string `value` and booleans `enabled` and `visible`, both defaulting to `true`.
For `select`, `options` is an array of objects with string `value` and `label`.
Provide a complete snapshot when updating state.

```json
{"type":"state","rows":{"status":{"value":"Ready"},"refresh":{"enabled":true}}}
```

Devour sends `event` objects with `id` and `value`. Actions receive `null`.
Edits and selections receive the string submitted or chosen by the user.
Single-line values are limited to 4,096 UTF-16 code units and multiline values
to 16,383. The frame limit applies to both.

```json
{"type":"event","id":"refresh","value":null}
```

Validate received events in the worker and send the resulting state. Legacy v3
companion records can be updated by entering their existing repository URL.
