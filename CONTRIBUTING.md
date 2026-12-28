# Contributing

Bug reports, ideas and pull requests are welcome. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Setup

You need the .NET 9 SDK. Node.js is needed for the UI preview.

```sh
dotnet build -c Release
node harness/server.js   # preview with fake data at http://localhost:8099/#/dashboard
```

## Layout

- `*.cs`: the plugin (middleware, playback collection, API)
- `web/core.js` and `web/pages/`: the shell and the pages
- `web/css/`: styles, one file per component. Folders load in numbered order, and phone rules sit at the bottom of the component they change.

## Pull requests

- Keep each pull request to one change.
- Check the pages you touched at desktop and phone width.
- Add screenshots for visual changes.

## Releasing (maintainers)

Push a four-part version tag on `main`. The first line of the tagged commit message becomes the changelog.

```sh
git tag v0.5.0.0
git push origin v0.5.0.0
```

GitHub Actions builds the plugin, publishes the release and adds the version to `manifest.json`.

## License

Contributions are licensed under [Apache 2.0](LICENSE).
