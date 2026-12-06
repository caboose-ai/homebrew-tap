# Caboose AI Homebrew Tap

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

There is no automation. After tagging `vX.Y.Z` in the source repo:

1. In `Formula/<name>.rb`, point `url` at
   `https://github.com/caboose-ai/<name>/archive/refs/tags/vX.Y.Z.tar.gz`.
2. Set `sha256` to the output of `curl -fsSL <url> | sha256sum`.
3. Check it:

   ```bash
   brew install --build-from-source caboose-ai/tap/<name>
   brew test caboose-ai/tap/<name>
   brew audit --strict caboose-ai/tap/<name>
   ```

## License

MIT, see [LICENSE](LICENSE).
