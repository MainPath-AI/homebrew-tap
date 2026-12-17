# MainPath Homebrew tap

Install the MainPath developer CLI on Apple Silicon or Intel Macs.

```sh
brew install mainpath-ai/tap/mainpath
mainpath --version
mainpath login
mainpath agent install
```

To use the short formula name, add and trust the formula once.

```sh
brew tap mainpath-ai/tap
brew trust --formula mainpath-ai/tap/mainpath
brew install mainpath
```

Update with `brew upgrade mainpath`. The `mp` and `ap` commands are aliases for
existing scripts. The agent installer uses Homebrew's stable executable path.

The formula workflow reads [stable MainPath releases](https://github.com/MainPath-AI/mainpath-cli/releases).
It verifies the downloaded binaries for Apple Silicon and Intel, installs the
candidate on an Intel Mac, and publishes successful updates to this tap.
