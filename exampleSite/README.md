# Example site

Demo site for previewing and testing changes to Hello Friend XT. The posts are about Leonhard Euler, in English and partly in Italian. Requires Hugo v0.158.0 or later.

The [Testing section of the main README](../README.md#testing) explains what is tested and which post covers each feature.

## Running locally

From inside `exampleSite/`:

```bash
make serve   # live-reload preview
make check   # two strict builds, normal and all options (fail on any warning)
make build   # minified build into public/
make clean   # remove public/ and resources/
```

Without `make`, run Hugo directly:

```bash
hugo server --themesDir ../..
```

## Files

- `config.toml`: the demo's configuration.
- `config.all-options.toml`: options the demo leaves off, such as comments and analytics. `make check` layers it on top of `config.toml`. Its IDs are fake.
- `static/img/` and `static/audio/`: drawings and tones made for this site.

Posts cite their sources at the end. Keep that up when you add one, and only include claims you have checked.

For the full list of theme configuration options, see [docs/config.md](../docs/config.md).
