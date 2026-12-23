# Claude Code theme for QLMarkdown

[Français](README.md) | **English**

A stylesheet for [QLMarkdown](https://github.com/sbarex/QLMarkdown) that makes macOS Quick Look previews of Markdown files look close to the Claude Code desktop app, in both light and dark mode.

Unofficial project, not affiliated with Anthropic or with the author of QLMarkdown.

## Requirements

- macOS 12 or later
- [Homebrew](https://brew.sh)

Tested with QLMarkdown 1.5.7 on macOS 15.

## Installation

### 1. Install QLMarkdown

```bash
brew install --cask qlmarkdown
open -a QLMarkdown
```

This first launch registers the extension and creates the themes folder. If macOS blocks the app, allow it in **System Settings > Privacy & Security**.

Then quit QLMarkdown before you continue.

### 2. Install the theme

From this repository's folder:

```bash
QLM="$HOME/Library/Group Containers/group.org.sbarex.qlmarkdown/Library"
cp claude-code.css "$QLM/Application Support/styles/"
defaults write "$QLM/Preferences/group.org.sbarex.qlmarkdown" customCSS -string claude-code.css
defaults write "$QLM/Preferences/group.org.sbarex.qlmarkdown" customCSSOverride -bool false
killall Finder
```

You can also use the app: import `claude-code.css` from the **Theme** menu, keep the **Extend default** option, then click **Save settings**. The theme builds on the default one: it does not work on its own (**Override default**).

### 3. Hide the "Developed by…" block (optional)

QLMarkdown adds its credits at the end of every preview. To hide them, uncheck **Show about info** in the app, or run:

```bash
defaults write "$HOME/Library/Group Containers/group.org.sbarex.qlmarkdown/Library/Preferences/group.org.sbarex.qlmarkdown" about -bool false
```

### 4. Check the result

Select `exemple.md` in the Finder and press Space.

If the preview shows plain text, check that the QLMarkdown extension is enabled under the Quick Look extensions in System Settings.

## Updating

Copy the new version of `claude-code.css` to the same place, then relaunch the Finder (`killall Finder`).

## Customization

- **Column and window width:** `--content-max-width`, in `px` only.
- **Text size:** `font-size` and `line-height` in the `article` rule. QLMarkdown's own font size setting has almost no effect with this theme.
- **Colors:** variables at the top of the file, first for light mode, then for dark mode.

## Limitations

- The font is the system one (San Francisco), not Claude's.
- Syntax highlighting is less detailed than in Claude Code.
- `[ ]` inside a table stays plain text: Markdown only recognizes checkboxes in lists.
- File thumbnails still show the raw text.

## Uninstalling

```bash
QLM="$HOME/Library/Group Containers/group.org.sbarex.qlmarkdown/Library"
defaults delete "$QLM/Preferences/group.org.sbarex.qlmarkdown" customCSS
rm "$QLM/Application Support/styles/claude-code.css"
killall Finder
```

To remove the app as well:

```bash
brew uninstall --cask qlmarkdown
```
