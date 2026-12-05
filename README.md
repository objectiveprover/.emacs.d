# The Minimalist Emacs

My personal Emacs configuration, built for clarity and simplicity. It runs in
the terminal only, lives in one `init.el`, and uses no package manager: every
third-party package is copied into this repository and loaded from there.

<img width="2035" height="1749" alt="image" src="https://github.com/user-attachments/assets/4c15a59c-3e8a-4480-b94f-bb154af5b97a" />

## Highlights

- **Terminal only.**
- **No package manager.** `package.el` is off. Packages are vendored in
  `site-lisp/` and built with ./bootstrap.sh
- **A quiet theme.** Code is mostly black on white. Structure shows through
  bold and italics rather than color, comments are magenta and parentheses are
  dimmed. Colors come from the Flexoki palette and are used only through named
  tokens (`Minimalist/fg`, `Minimalist/accent`, …), so restyling means changing
  one token.
- **A custom mode line** showing the save state as a colored dot, the
  project-relative path, "line N of M", the major mode, the Git branch and
  Flymake error/warning counts.

## Requirements

- **Emacs 31** or newer.
- A terminal using a **Nerd Font**, for the icons in the mode line and the Git
  signs in the margin.

## External tools

| Tool        | Installs                                       |
|-------------|------------------------------------------------|
| `aspell`    | Aspell and its English dictionary              |
| `compiler`  | Git and a C compiler, for tree-sitter grammars |
| `clipboard` | xclip and wl-clipboard, for pasting (Linux)    |

## Key bindings

`M-x describe-personal-keybindings` lists every binding this config adds.

## Managing packages

Packages live in `site-lisp/`, one directory per package, and are part of this
repository: free to edit, and only changed when I change them.

```sh
emacs --batch -l site-lisp/site-lisp.el -f Minimalist/site-lisp-build
```

This generates autoloads, byte-compiles every package and builds the Info
manuals (`C-h i`) of the packages that have one. Building the manuals needs
`makeinfo` and `install-info`, from the `texinfo` package; on macOS, install
Homebrew's, since the system versions are too old.

In `init.el`, `use-package` is used for packages in `site-lisp/` and
`use-feature` for libraries built into Emacs, so it's always clear where a
package comes from.

## Layout

```
early-init.el            Settings needed before the first frame
init.el                  The whole configuration
site-lisp/               Vendored third-party packages
site-lisp/site-lisp.el   Loads and builds them
snippets/                YASnippet snippets, by major mode
personal-dictionary.pws  Words the spell checker should accept
```

## Support & Advice

The only way to get support for all my projects is by [becoming a member on Patreon](https://patreon.com/getsupport).

I don't recommend using this Emacs config as is, it will keep changing unpredictably.
I recommend taking fragments for your own config instead.

## License

My configuration (`init.el`, `early-init.el`, `bootstrap.sh`,
`site-lisp/site-lisp.el` and `snippets/`) is released under the BSD license in
[LICENSE](LICENSE).

The third-party packages vendored in `site-lisp/` are **not** covered by that
license. Each keeps its own license, found in its directory (`LICENSE`,
`COPYING`) or in the headers of its source files.
