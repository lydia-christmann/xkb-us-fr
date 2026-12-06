# xkb-us-fr

Disposition clavier **US QWERTY international (AltGr)** adaptée au français, pour Linux (XKB : Wayland/Hyprland, X11).

Elle reprend `us(altgr-intl)` (les touches `'` et `"` restent normales, pratique pour coder) et ne change que trois touches :

| Touches | Caractère | Remplace (`altgr-intl`) |
|---|---|---|
| AltGr + A / AltGr + Maj + A | à / À | á / Á |
| AltGr + C / AltGr + Maj + C | ç / Ç | © / ¢ |
| AltGr + , / AltGr + Maj + , | © / ¢ | ç / Ç |

Raccourcis hérités utiles : AltGr + B = `·` (point médian), AltGr + E = `é`, AltGr + K = `œ`, AltGr + 5 = `€`, AltGr + ` puis voyelle = accent grave, AltGr + 6 puis voyelle = accent circonflexe.

## Installation

libxkbcommon lit `~/.config/xkb`, donc aucun droit administrateur n'est nécessaire :

```sh
git clone https://github.com/lydia-christmann/xkb-us-fr.git ~/.config/xkb
```

Puis choisir la disposition `us-fr`.

**Hyprland (config Lua)** :

```lua
hl.config({ input = { kb_layout = "us-fr" } })
```

**Hyprland (hyprland.conf)** :

```ini
input {
    kb_layout = us-fr
}
```

## Après une modification

Hyprland garde la disposition en cache : `hyprctl reload` ne suffit pas. Il faut changer de disposition puis revenir, par exemple :

```sh
hyprctl eval 'hl.config({input={kb_layout="us"}})'
hyprctl eval 'hl.config({input={kb_layout="us-fr"}})'
```

Vérifier la disposition compilée :

```sh
xkbcli compile-keymap --layout us-fr | grep -E 'key <(AC01|AB03|AB08)>'
```
