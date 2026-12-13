# Caboose AI Homebrew Tap

<!-- badges:start -->
[![license](https://img.shields.io/github/license/caboose-ai/homebrew-tap)](https://github.com/caboose-ai/homebrew-tap/blob/main/LICENSE)
<!-- badges:end -->

Homebrew formulae for Caboose AI command-line tools, for macOS and Linux.

```bash
brew tap caboose-ai/tap
brew install wow-mcp
```

| Formula | What | Source |
| --- | --- | --- |
| `wow-mcp` | MCP server for a local World of Warcraft install: addons, WTF config and SavedVariables | [caboose-ai/wow-mcp](https://github.com/caboose-ai/wow-mcp) |

Formulae build from the tagged source tarball, so Go is installed as a build
dependency. `brew info wow-mcp` shows the caveats with the `claude mcp add`
line to register it.

## Updating a formula

There is no automation. After tagging `vX.Y.Z` in the source repo, work in the
tap checkout (`cd "$(brew --repository caboose-ai/tap)"`), because `brew` builds
the formula from there. If you edit in another clone instead, push first and run
`brew update` before step 3.

1. In `Formula/<name>.rb`, point `url` at
   `https://github.com/caboose-ai/<name>/archive/refs/tags/vX.Y.Z.tar.gz`.
2. Set `sha256` from the tarball saved to a file, so a failed download stops
   instead of hashing nothing:

   ```bash
   curl -fsSLo /tmp/<name>.tar.gz <url> && shasum -a 256 /tmp/<name>.tar.gz
   ```

   A hash starting `e3b0c442` is the hash of an empty file, so the download
   failed.
3. Check it:

   ```bash
   brew reinstall --build-from-source caboose-ai/tap/<name>
   brew test caboose-ai/tap/<name>
   brew audit --strict caboose-ai/tap/<name>
   ```

4. Commit and push the formula change.

## License

MIT, see [LICENSE](LICENSE).
