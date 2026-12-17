# MainPath Homebrew tap has moved

The formula and its release automation are now maintained in the
[MainPath CLI repository](https://github.com/MainPath-AI/mainpath-cli#installation).
Switch an existing tap to the new repository and keep the installed CLI:

```sh
brew tap --custom-remote mainpath-ai/tap https://github.com/MainPath-AI/mainpath-cli.git
brew trust --formula mainpath-ai/tap/mainpath
brew update
brew upgrade mainpath
```

For a new installation, use the same `brew tap` command and then run
`brew install mainpath-ai/tap/mainpath`.
