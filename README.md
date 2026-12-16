# Substack Video Downloader

A Chromium Manifest V3 extension (`v1.0.5`) that saves Substack videos locally as MP4 files directly in your browser.

## Install

- **Chrome, Edge, Brave, Opera, Vivaldi:** [Chrome Web Store](https://chromewebstore.google.com/detail/dbbfiamojanlinpkmmpbjfjmhmlcaddk)
- **Firefox:** [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/substack-downloader/)
- **Manual install:** `substack-downloader-v1.0.5.zip` from [GitHub Releases](https://github.com/GanjaFarmer/substack-downloader/releases) — see *Loading Unpacked Locally*.

## How Substack Media Is Captured

Substack posts and publications serve embedded video and audio streams over HLS and progressive media endpoints. The extension detects playable media on the active Substack page, lists available quality options, and downloads the chosen stream locally inside your browser.

### What It Does

- **Quality selector:** pick from available video resolutions or audio streams detected on the post.
- **Local muxing:** HLS playlists and media segments are assembled locally in your browser into an MP4 file—nothing is uploaded to external servers.
- **Progress tracking:** live download status inside the toolbar popup and desktop completion notifications.
- **Authenticated posts:** works with Substack publications and paid posts you already have access to in your browser session.

## Repository Layout

```text
.
├── extension/                     # Unpacked MV3 extension (load this folder directly)
│   ├── manifest.json              # v1.0.5
│   ├── background-enhanced.js     # Service worker and download handling
│   ├── popup.html                 # Toolbar popup and account activation
│   └── icons/
├── scripts/package-extension.mjs  # Manifest validator and ZIP release packager
├── CHANGELOG.md
└── LICENSE
```

## Loading Unpacked Locally

1. Download `substack-downloader-v1.0.5.zip` from [GitHub Releases](https://github.com/GanjaFarmer/substack-downloader/releases), or build it from this checkout:
   ```bash
   node scripts/package-extension.mjs
   ```
2. Extract the archive to a local folder (or point your browser directly at `extension/`).
3. Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked**, and select the folder.
4. Open Substack, sign in if required, and use the toolbar popup to download videos you have access to.

## Permissions

- **Host permissions:** `https://api.github.com/*`, `https://auth.serp.co/*`, `https://substack.com/*`, `https://*.substack.com/*`, `https://substackcdn.com/*`, `https://*.substackcdn.com/*`, `https://stream.mux.com/*`, `https://*.mux.com/*`
- `downloads`
- `activeTab`
- `storage`
- `notifications`
- `contextMenus`
- `tabs`
- `scripting`
- `offscreen`
- `webRequest`
- `declarativeNetRequest`

## Links

- Product page: https://apps.serp.co/substack-downloader
- Support: https://serp.store/support
- Privacy policy: https://apps.serp.co/privacy
