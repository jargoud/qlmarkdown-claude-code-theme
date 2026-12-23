# Thème Claude Code pour QLMarkdown

**Français** | [English](README.en.md)

Feuille de style pour [QLMarkdown](https://github.com/sbarex/QLMarkdown) qui donne aux aperçus Markdown de macOS (Coup d'œil / Quick Look) un rendu proche de celui de l'app desktop Claude Code, en mode clair et en mode sombre.

Projet non officiel, sans lien avec Anthropic ni avec l'auteur de QLMarkdown.

## Prérequis

- macOS 12 ou plus récent
- [Homebrew](https://brew.sh)

Testé avec QLMarkdown 1.5.7 sur macOS 15.

## Installation

### 1. Installer QLMarkdown

```bash
brew install --cask qlmarkdown
open -a QLMarkdown
```

Ce premier lancement enregistre l'extension et crée le dossier des thèmes. Si macOS bloque l'app, autorisez-la dans **Réglages Système > Confidentialité et sécurité**.

Quittez ensuite QLMarkdown avant de continuer.

### 2. Installer le thème

Depuis le dossier de ce dépôt :

```bash
QLM="$HOME/Library/Group Containers/group.org.sbarex.qlmarkdown/Library"
cp claude-code.css "$QLM/Application Support/styles/"
defaults write "$QLM/Preferences/group.org.sbarex.qlmarkdown" customCSS -string claude-code.css
defaults write "$QLM/Preferences/group.org.sbarex.qlmarkdown" customCSSOverride -bool false
killall Finder
```

Vous pouvez aussi passer par l'app : importez `claude-code.css` depuis le menu **Theme**, gardez l'option **Extend default**, puis enregistrez avec **Save settings**. Le thème complète celui par défaut : il ne fonctionne pas seul (**Override default**).

### 3. Masquer le bloc « Developed by… » (facultatif)

QLMarkdown ajoute ses crédits à la fin de chaque aperçu. Pour les masquer, décochez **Show about info** dans l'app, ou lancez :

```bash
defaults write "$HOME/Library/Group Containers/group.org.sbarex.qlmarkdown/Library/Preferences/group.org.sbarex.qlmarkdown" about -bool false
```

### 4. Vérifier

Sélectionnez `exemple.md` dans le Finder et appuyez sur Espace.

Si l'aperçu affiche du texte brut, vérifiez que l'extension QLMarkdown est activée dans les extensions Coup d'œil des Réglages Système.

## Mise à jour

Copiez la nouvelle version de `claude-code.css` au même endroit, puis relancez le Finder (`killall Finder`).

## Personnalisation

- **Largeur de la colonne et de la fenêtre :** `--content-max-width`, en `px` uniquement.
- **Taille du texte :** `font-size` et `line-height` de la règle `article`. Le réglage de taille de QLMarkdown n'a presque pas d'effet avec ce thème.
- **Couleurs :** variables au début du fichier, pour le mode clair puis pour le mode sombre.

## Limites

- La police est celle du système (San Francisco), pas celle de Claude.
- La coloration du code est moins fine que dans Claude Code.
- Les `[ ]` dans un tableau restent du texte : le Markdown ne reconnaît les cases à cocher que dans les listes.
- L'icône miniature des fichiers affiche toujours le texte brut.

## Désinstallation

```bash
QLM="$HOME/Library/Group Containers/group.org.sbarex.qlmarkdown/Library"
defaults delete "$QLM/Preferences/group.org.sbarex.qlmarkdown" customCSS
rm "$QLM/Application Support/styles/claude-code.css"
killall Finder
```

Pour retirer aussi l'app :

```bash
brew uninstall --cask qlmarkdown
```
