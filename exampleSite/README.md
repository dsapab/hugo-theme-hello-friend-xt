# Example site

Minimal demo site for previewing and testing changes to Hello Friend XT. Requires Hugo v0.158.0 or later.

## Running locally

From inside `exampleSite/`:

```bash
make serve   # live-reload preview
make check   # strict build (fails on any warning)
make build   # minified build into public/
make clean   # remove public/ and resources/
```

Without `make`, run Hugo directly:

```bash
hugo server --themesDir ../..
```

For the full list of theme configuration options, see [docs/config.md](../docs/config.md).
