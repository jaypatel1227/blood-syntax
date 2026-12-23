# Blood – Syntax Highlighting

An unofficial syntax extension for the [Blood programming language](https://github.com/anomalyco/blood), maintained by [Jay Patel](https://github.com/jaypatel1227).

[Download blood.vsix](https://github.com/jaypatel1227/blood-vscode/releases/latest/download/blood.vsix) · [Releases and checksums](https://github.com/jaypatel1227/blood-vscode/releases) · [Report a highlighting issue](https://github.com/jaypatel1227/blood-vscode/issues)

## Install

Download the VSIX, open the Command Palette in VS Code and run **Extensions: Install from VSIX…**. Select `blood.vsix`, then open a `.blood` file. The language indicator should say **Blood**.

You can also run this command from your download directory.

```sh
code --install-extension ./blood.vsix
```

In Cursor, substitute `cursor` for `code`.

**Switching from Blood (Community)?** The extension ID changed from `jaypatel1227.blood` to `jaypatel1227.blood-syntax`. Disable or uninstall the earlier extension so only one grammar handles `.blood` files.

## What it highlights

- Functions and generic calls, types, ownership modes, effects, contracts and concurrency keywords
- Attributes, documentation comments, raw identifiers and numeric literals
- Strings with nested `${...}` expressions, raw strings, byte strings and block strings

The extension also handles bracket matching, auto-closing pairs, indentation and line comments. It runs offline using the editor’s TextMate engine. It requires no compiler and does not start a language server.

## Build from source

The grammar generator and VSIX packager are written in Blood. With Blood 0.0.19 installed, run these commands from the repository root.

```sh
blood pkg fetch
blood test
blood run
```

The result is `blood.vsix`. Edit [src/grammar.blood](src/grammar.blood) for highlighting or [src/icon.blood](src/icon.blood) for the pixel artwork. Run `blood run -- --refresh` and `blood test`, then commit the regenerated grammar, extension icon and favicons alongside their source.

## License and attribution

MIT. Based on the [Blood project’s editor support](https://github.com/anomalyco/blood/tree/307d22fcd5b29a97592d49357478a454c1c32f23/editors/textmate). The original [license](LICENSE) is included.
