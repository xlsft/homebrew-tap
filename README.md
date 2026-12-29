# xlsft Homebrew tap

Homebrew casks for xlsft tools, for macOS and Linux.

```sh
brew install xlsft/tap/<tool>
```

| Tool | |
|---|---|
| [ymcp](https://github.com/xlsft/ymcp) | YouTrack MCP server: `brew install xlsft/tap/ymcp` |
| [zinc](https://github.com/xlsft/zinc) | Manage browser versions, audit pages and capture screenshots on macOS. `brew install --cask xlsft/tap/zinc` |

To update Zinc on macOS, run `brew update` and `brew upgrade --cask xlsft/tap/zinc`. Check the installed version with `zinc --version`. See the [Zinc quick start](https://github.com/xlsft/zinc#quick-start) for examples.

Casks are generated from each tool’s release data. For Zinc, run `.github/scripts/homebrew-cask.sh vX.Y.Z` in [xlsft/zinc](https://github.com/xlsft/zinc) and update `Casks/zinc.rb` with its output.
To add a tool, point its `homebrew_casks` at this repository.
