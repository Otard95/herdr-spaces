# herdr-spaces

A sidebar mod for [Herdr](https://github.com/herdrdev/herdr-app). It replaces the shipped `spaces` list.

- Each space shows its tabs, and the program or agent in each tab.
- Worktree spaces go under the space of their main checkout. If no space is open in the main checkout, they go under a row named after the repository.
- A narrow sidebar shows only the space icons. Ctrl+H into it shows the full list until you leave.
- The sidebar shows the branch, and the commits ahead of and behind the remote, where they are not usual.

## Install

1. Clone the mod into the mods folder with its submodule. The folder name must not be `spaces`, because Herdr replaces its own mods on every start.

   ```sh
   git clone --recursive https://github.com/Otard95/herdr-spaces ~/.config/herdr-app/mods/custom-spaces
   ```

2. In your layout, set the content of the spaces block to `{ "mod": "custom-spaces" }`.

## Keys in the list

| Key | Action |
| --- | --- |
| `j`, `k` | Move down, up |
| `l` | Unfold a space, or open the space or tab |
| `h` | Fold a space, or go to its parent |
| `Enter` | Open the space or tab |
| `x` | Close the tab or space. Herdr asks first for a space. |
| `Esc`, `Ctrl+L` | Leave the list |

## Commands for keys.json

The mod also takes these commands. Bind them in `keys.json` as `"custom-spaces.<command>"`.

| Command | Action |
| --- | --- |
| `space-1` … `space-9` | Show that space, if it exists |
| `tab-1` … `tab-9` | Show that tab, if it exists |
| `attention` | Go to the agent that needs you, else one that finished and you did not see |
| `last-space` | Show the space you were on before |
| `compact` | Make the sidebar narrow, or full width again |

For example:

```json
"alt-1": "custom-spaces.space-1",
"ctrl-shift-a": "custom-spaces.attention"
```

The `space-N` and `tab-N` commands do nothing when no space or tab has that number. Herdr's own `space.select` and `tab.select` show an error in that case.

## Library

The mod uses [herdr-shared-mod-lib](https://github.com/Otard95/herdr-shared-mod-lib) as a submodule at `lib/`.
