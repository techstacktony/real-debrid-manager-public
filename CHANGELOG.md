# Changelog

All notable changes are documented in this file.

## v1.4.0

- Added MyJDownloader integration: send unrestricted Real-Debrid links directly to JDownloader.
- Added a dedicated full Settings page for Real-Debrid and JDownloader setup.
- Improved popup/settings UX and general UI polish.
- Updated extension metadata and internal reliability (including integration tests).

## v1.3.0

### Highlights

- Added bulk Copy Links for selected torrents in Torrent Manager.
- You can now select many/all torrents and copy all available unrestricted links in one action.
- Improved toolbar action state/feedback while links are being prepared.

### Security & Maintenance

- Resolved npm audit findings (0 vulnerabilities after update).
- Upgraded tooling dependencies, including WXT 0.20.26 and related lockfile refresh.
- Applied compatibility updates required by the WXT upgrade.

### Under the Hood

- Added Chrome typing support in TypeScript config.
- Updated extension icon asset handling for current WXT behavior.
- Minor typecheck cleanup in TorrentManager.
