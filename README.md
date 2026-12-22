# Homebrew tap for 9Router

Install [9Router](https://www.npmjs.com/package/9router) 0.6.3 with Homebrew.

```sh
brew tap GeethanKE/tap && brew install ninerouter
9router --version
```

If Homebrew asks for trust, run `brew trust --formula geethanke/tap/ninerouter` and retry the install. You can also install by full name with `brew install geethanke/tap/ninerouter`.

The formula is named `ninerouter`. It installs the `9router` command and depends on Node.js.

If you already installed 9Router globally with npm, both packages may try to provide the same command. To keep the npm command in place, use `brew install --skip-link ninerouter` and run `"$(brew --prefix ninerouter)/bin/9router" --version`.

## Remove

```sh
brew uninstall ninerouter
brew untap GeethanKE/tap
```
