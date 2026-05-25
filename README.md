# Real-Debrid Manager (Public Tracker)

Public home for Real-Debrid Manager users: documentation, release notes, and issue tracking.

The source code is maintained in a private repository. This public repo exists so users can:
- Read product documentation
- Report bugs
- Request features
- Follow release notes and roadmap updates

## What This Extension Does

Real-Debrid Manager is a browser extension that helps you manage Real-Debrid torrents and links faster.

### Highlights
- Bulk copy unrestricted links from selected torrents
- Add magnet links from context menu, selected text, or clipboard
- Choose exact files before starting downloads
- Copy/open links per-file or in bulk
- Monitor torrent status in real time
- View account snapshot (premium status, points, remaining days)
- Optional MyJDownloader integration to send unrestricted links directly to JDownloader

## Install

- Chrome Web Store: `TODO-add-link`
- Firefox Add-ons (AMO): `TODO-add-link`

## Quick Setup

1. Install the extension from your browser store.
2. Open extension settings.
3. Add your Real-Debrid API key from:
   - https://real-debrid.com/apitoken
4. (Optional) Configure MyJDownloader integration.

## Privacy & Security

- API keys and settings are stored locally in browser extension storage.
- The extension communicates with:
  - `https://api.real-debrid.com/*`
  - `https://api.jdownloader.org/*` (only when JDownloader integration is enabled/configured)

## Support

- Bug reports: use [Bug Report](../../issues/new?template=bug_report.yml)
- Feature requests: use [Feature Request](../../issues/new?template=feature_request.yml)
- Questions/help: use [Question](../../issues/new?template=question.yml)

## Release Notes

Latest: **v1.4.0**

### v1.4.0
- Added MyJDownloader integration: send unrestricted Real-Debrid links directly to JDownloader.
- Added a dedicated full Settings page for Real-Debrid and JDownloader setup.
- Improved popup/settings UX and general UI polish.
- Updated extension metadata and internal reliability (including integration tests).

## Known Limitations

- Requires an active Real-Debrid account.
- Some site-specific pages may block clipboard or context-menu behavior.
- Firefox and Chromium implementations may differ slightly due to platform APIs.

## Project Status

Actively maintained.

If you open an issue, please include:
- Browser and version
- Extension version
- Steps to reproduce
- Any error message shown in the extension
