# Homebrew tap for apphound

[apphound](https://github.com/michelsalib/apphound) finds how a program was installed, where it lives,
which version it is, and how to update it.

```sh
brew install michelsalib/apphound/apphound
```

This installs the standalone binary from the GitHub release (macOS and Linux, arm64 and x64), with bash
and fish completion. For zsh completion, add `eval "$(apphound completion zsh)"` to `~/.zshrc`, after
`compinit`. Update with `brew upgrade apphound`.

`Formula/apphound.rb` is generated for each release by `scripts/packages.ts` in the apphound repository,
from the release's `SHA256SUMS`.
