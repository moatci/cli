# moatci

Open a terminal inside a GitHub Actions job while it runs on [MoatCI](https://moatci.com).

```sh
moatci ssh https://github.com/acme/web/actions/runs/1234567890
```

> [!NOTE]
> There is no release yet. The commands below work from the first release on.

## Install

macOS and Linux, with Homebrew:

```sh
brew install moatci/tap/moatci
```

macOS and Linux, without Homebrew:

```sh
curl -fsSL https://moatci.com/install.sh | sh
```

The script checks the signature of the release, then puts `moatci` in `~/.local/bin`. Set `MOATCI_INSTALL_DIR` for another folder, or
`MOATCI_VERSION` for a version other than the latest.

You can also take a file from [Releases](https://github.com/moatci/cli/releases). `moatci` uses the `ssh` that is already on your computer.
Windows isn't supported yet.

## Check a download

A published release can't be changed. With [GitHub's command line tool](https://cli.github.com) you can check that a file is the one we published:

```sh
gh release verify-asset <version> <file> --repo moatci/cli
```

## Help

[Open an issue](https://github.com/moatci/cli/issues), or write to support@moatci.com. Issues are public: leave out tokens, and logs that you would not
publish. Send security problems to the address only.

This repository holds the releases, not the source code. [LICENSE.md](LICENSE.md) says what you may do with them.
