# PimpMyShell

Design a Zsh prompt in your browser, preview it against real-world Git scenarios, then copy the generated installer into iTerm2.

[Try PimpMyShell](https://pimpmyshell.com) · [Report a bug or suggest a feature](https://github.com/lukeaikman/pimpmyshell/issues)

## Make it yours

1. Choose a preset and one of its five starting palettes. Try Tokyo Night for a two-line prompt or Daylight for an inline prompt.
2. Click a prompt element to edit its colour, symbol and position. Drag elements into order or use the arrow controls. Try moving the clock to the right and showing the hostname only over SSH.
3. Switch between clean, modified, conflicted and detached Git states to see when indicators appear. The preview uses sample data. Your repository stays on your machine.
4. Select **Get install script**, review the script and paste it into iTerm2. Open a new tab and type `prompt-help` for a legend tailored to your design.

The Light and Dark controls change the editor's appearance. They leave your chosen terminal colours alone. Your draft and appearance preference are saved in the current browser.

## What the installer changes

The generated script runs in Zsh. It checks the proposed configuration for syntax errors and backs up an existing `.zshrc` before replacing it. Subsequent installations update the managed prompt section. The installer stops if your configuration is a symbolic link.

* **Scope** defaults to iTerm2. Choose **All Zsh** for other interactive Zsh sessions. To see the prompt on a remote server, install it there too.
* **Git status** uses local data. Ahead and behind counts reflect the last known upstream state. Run `git fetch` to refresh it.
* **Fonts and colours** stay under your terminal's control. For Powerline separators, select a compatible Nerd Font in your terminal profile.
* **Shell integration** sets `PROMPT` and `RPROMPT` and disables prompt substitution and bang expansion in prompts. If another theme manages these settings, check for conflicts.

To uninstall, open **Get install script**, choose **Remove PimpMyShell**, review and run the removal script, then open a new tab.

## Run locally

The whole application lives in [index.html](index.html). Open it directly in a browser or serve it locally with Python 3.

```sh
git clone https://github.com/lukeaikman/pimpmyshell.git
cd pimpmyshell
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost on port 8000](http://127.0.0.1:8000). The app needs no package installation, build step, backend or API keys. To deploy it to a static host, upload a folder containing `index.html` at its root.

## Contributing

**Contributions are welcome. Pull requests will be reviewed monthly.** Small fixes, new palettes, accessibility improvements and better shell support are all useful. For a larger change, consider opening an issue first so we can discuss the approach.

1. Fork the repository and create a branch for your change.
2. Keep the app usable as a single static file. Explain any new shell commands or external dependencies.
3. Open a pull request against `main`. Describe the problem, what you changed and how you tested it. Include screenshots of both modes for visual changes.

### Before opening a pull request

* Switch between Light and Dark and check that the design, preview state and undo history survive.
* Try a narrow screen, a long branch name and a prompt outside Git.
* If you change the generator, test installation, a second installation and removal against a temporary configuration. Check that unrelated settings survive and that custom labels stay literal.

To test a downloaded installer without changing your usual Zsh configuration, run these commands from the folder containing the reviewed script.

```sh
test_dir=$(mktemp -d)
printf '%s\\n' '# Keep this line' > "$test_dir/.zshrc"
ZDOTDIR="$test_dir" zsh pimpmyshell.zsh
ZDOTDIR="$test_dir" zsh pimpmyshell.zsh
ZDOTDIR="$test_dir" zsh -n "$test_dir/.zshrc"
cat "$test_dir/.zshrc"
```

After downloading the removal script, run `ZDOTDIR="$test_dir" zsh remove-pimpmyshell.zsh` in the same session. Only the original comment should remain in the test configuration.
