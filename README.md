# herdr-tabs-quick-close

A [Herdr](https://herdr.dev) mod: the shipped tab bar, except that the x on a
space's last tab closes the space right away instead of asking "Close space?".

Mind that this is a safety net removed on purpose: one click ends every
terminal in that space, agents included.

## Install

Ask your agent to add `mods/tabs-quick-close` from this repo, or by hand:

```sh
cp -r mods/tabs-quick-close ~/.config/herdr-app/mods/
herdr-app do layout.clone '{"name":"main","as":"my-main"}'
```

Then in `~/.config/herdr-app/layouts/my-main.json` change the `tabs` block's
`"mod": "tabs"` to `"mod": "tabs-quick-close"`. The window follows within a
second. `ctrl-shift-l` switches layouts if you want Herdr's own back.

The keyboard shortcut (`cmd-w` / `ctrl-shift-w`) still asks. To skip it
there too, bind it with arguments in `keys.json`:

```json
"cmd-w": { "command": "tab.close", "args": { "confirmed": true } }
```

[RECIPE.md](RECIPE.md) is the brief an agent can rebuild it from.
