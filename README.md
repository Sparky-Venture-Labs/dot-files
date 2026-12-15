# dot-files

Our Mac setup for Apple Silicon: the shell config, the Homebrew packages we put on every machine, a git config
template, and the macOS defaults we change first.

Read through it before you run anything. It's set up the way we like it, and `macos/defaults.sh` changes system
settings.

## What's here

| File | What it does |
|---|---|
| `.zshrc` | Homebrew on the PATH, history settings, aliases (navigation, git, Finder, launchd logs, Homebrew, network) and a prompt that shows the git branch |
| `Brewfile` | CLI tools (fswatch, jq, gh, nmap, mtr and friends), Node, Python, SwiftLint, and a few apps: VS Code, iTerm2, GitHub Desktop, UTM |
| `git/.gitconfig` | Git defaults and short aliases. The name and email are placeholders, so fill in your own |
| `macos/defaults.sh` | Finder, Dock, screenshot, keyboard, trackpad, Safari and Activity Monitor tweaks through `defaults write` |

## New Mac setup

1. Install Homebrew:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
2. Install everything in the Brewfile:
   ```bash
   brew bundle --file=Brewfile
   ```
3. Apply the macOS defaults. This restarts Finder, the Dock and SystemUIServer:
   ```bash
   bash macos/defaults.sh
   ```
4. Link the dotfiles:
   ```bash
   ln -s "$(pwd)/.zshrc" ~/.zshrc
   ln -s "$(pwd)/git/.gitconfig" ~/.gitconfig
   ```

## Notes

- Assumes Homebrew at `/opt/homebrew`, where it installs on Apple Silicon.
- `defaults.sh` saves screenshots to the Desktop on purpose: the screenshot organizer in
  [mac-automations](https://github.com/Sparky-Venture-Labs/mac-automations) files them from there, and two aliases in
  `.zshrc` tail that repo's logs.
- `.gitconfig` points `excludesfile` at `~/.gitignore_global`, which isn't in this repo. Make your own or drop the
  line.
- `brew bundle` is built into current Homebrew, so the `tap "homebrew/bundle"` line at the top of the Brewfile isn't
  needed anymore. If it errors, delete it.

## License

MIT. See [LICENSE](LICENSE).

## Work and docs

- **Open work:** the [issue list](https://github.com/Sparky-Venture-Labs/dot-files/issues) and the [Dev Tooling board](https://github.com/orgs/Sparky-Venture-Labs/projects/9). Every open issue is on the board.
- **Docs:** The docs are this README.
- **Rules for anyone changing this repo:** [ENGINEERING.md](ENGINEERING.md), including how to keep GitHub in sync.
