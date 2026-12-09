# llkanban

[![Noctalia plugin store](https://img.shields.io/badge/Noctalia-plugin%20store-a9aefe)](https://noctalia.dev/plugins/community/llkanban)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

[**Kanban**](llkanban/README.md) is a [Noctalia](https://noctalia.dev) plugin: a
kanban board in the bar with workspaces, custom columns, subtasks and markdown
details.

**Available in the
[Noctalia plugin store](https://noctalia.dev/plugins/community/llkanban)**, from
the [community plugins](https://github.com/noctalia-dev/community-plugins/tree/main/llkanban).

[![Kanban board](llkanban/thumbnail.webp)](https://noctalia.dev/plugins/community/llkanban)

## Install

Open **Settings → Plugins → Plugin Store** in Noctalia, search for **Kanban** and
install it. Or from a terminal:

```sh
noctalia msg plugins update community
noctalia msg plugins enable sebastianll28/llkanban
```

Then add the **Kanban** widget to a bar from Noctalia's widget picker.

If you like it, give it a thumbs-up in the Plugin Store.

## Development

This repository is where the plugin is developed, so it can be ahead of the
store. To try the latest changes, add it as a plugin source instead:

```sh
noctalia msg plugins source add llkanban git https://github.com/SebastianLl28/llkanban
```

Please report bugs in the
[issues](https://github.com/SebastianLl28/llkanban/issues).

## Layout

| Path | Contents |
| --- | --- |
| `catalog.toml` | Index Noctalia reads to list the plugin without cloning |
| `llkanban/` | The plugin: manifest, Luau entries, translations and its own README |

## License

[MIT](LICENSE)
