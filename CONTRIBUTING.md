# How to contribute

Found a bug or want to suggest a feature? Open an [issue](https://github.com/dsapab/hugo-theme-hello-friend-xt/issues).

To send a change:

1. Branch from `dev` and open the [pull request](https://github.com/dsapab/hugo-theme-hello-friend-xt/pulls) against `dev`. It gets squashed into one commit. `main` only receives changes from `dev`.
2. For a new feature, add an example to `exampleSite/`.
3. Run `make check` in `exampleSite/`, and look at visual changes in a browser. [Testing](docs/testing.md) explains both.
4. Add a line to [CHANGELOG.md](CHANGELOG.md) if the change affects people who use the theme.

The maintainer's release steps are in [AGENTS.md](AGENTS.md#workflow).

You only need Hugo and `make`. Please don't add Node, Sass or a package manager.
