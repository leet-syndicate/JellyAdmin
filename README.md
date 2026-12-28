# JellyAdmin

A monochrome restyle of the Jellyfin admin dashboard.

![Jellyfin 10.11 and 12.4](https://img.shields.io/badge/Jellyfin-10.11.x%20%7C%2012.4.0-00a4dc)
![.NET 9](https://img.shields.io/badge/.NET-9-512bd4)
[![Latest release](https://img.shields.io/github/v/release/leet-syndicate/JellyAdmin?color=555555)](https://github.com/leet-syndicate/JellyAdmin/releases/latest)

> [!CAUTION]
> Only Jellyfin 10.11.x and 12.4.0 are supported.

## What you get

- A new sidebar, top bar and settings search (Ctrl+K or Cmd+K)
- An analytics page: plays, watch time, bandwidth, transcodes, failed streams, CSV export
- A layout that works on phones
- Plugin install, versions, enable/disable and uninstall on one page

Analytics records its own playback data, so history starts when you install the plugin.

## Install

1. In Jellyfin, go to Dashboard > Plugins > Repositories and add:

   ```
   https://raw.githubusercontent.com/leet-syndicate/JellyAdmin/main/manifest.json
   ```

2. Install Jelly Admin Theme from Catalog > General.
3. Restart Jellyfin.

To get the stock dashboard back, turn the theme off under Dashboard > Plugins > Jelly Admin Theme and reload the page.

## Development

Build with the .NET 9 SDK:

```sh
dotnet build -c Release
```

Preview the UI with fake data and no server (needs Node.js):

```sh
node harness/server.js
```

Then open http://localhost:8099/#/dashboard.

## License

[Apache 2.0](LICENSE). See [Contributing](CONTRIBUTING.md) if you want to help.
