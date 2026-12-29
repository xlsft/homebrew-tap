# xlsft Homebrew tap

Homebrew casks for xlsft tools, for macOS and Linux.

```sh
brew install xlsft/tap/<tool>
```

| Tool | |
|---|---|
| [ymcp](https://github.com/xlsft/ymcp) | YouTrack MCP server: `brew install xlsft/tap/ymcp` |
| [zinc](https://github.com/xlsft/zinc) | Browser version manager for macOS. `brew install --cask xlsft/tap/zinc` |

Casks are generated from each tool’s release data. For Zinc, run `.github/scripts/homebrew-cask.sh vX.Y.Z` in [xlsft/zinc](https://github.com/xlsft/zinc) and update `Casks/zinc.rb` with its output.
To add a tool, point its `homebrew_casks` at this repository.
