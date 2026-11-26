# GitHub Tracker

A macOS menu-bar app and dashboard for the GitHub pull requests, reviews, mentions and issues you need to act on. It is built with [Legend Spark](https://legend.so/spark/) on [Expo](https://expo.dev) and [react-native-macos](https://github.com/microsoft/react-native-macos).

## Download

Get the signed, notarized app from the [latest release](https://github.com/kadikraman/github-tracker/releases/latest). The app checks for updates itself through [Sparkle](https://sparkle-project.org) and installs new releases from GitHub Releases. Settings has a **Check for updates** button.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dark.webp" />
  <img src="docs/screenshot-light.webp" width="1000" alt="GitHub Tracker's main window, with sample pull requests and issues in each section" />
</picture>

## Features

Each section is backed by a GitHub search query:

| Section | Query |
| --- | --- |
| **Review requested** | open PRs where your review is requested (including team requests) |
| **My open PRs** | open PRs you authored |
| **Reviewed by me, not merged** | open PRs you reviewed that someone else authored |
| **Mentioned** | open PRs and issues that mention you (excluding your own) |
| **Issues on my repos** | open issues on repositories you own |

- **Review state.** PRs are grouped by state, such as needs your review, changes requested, approved and draft.
- **Filter chips.** The toolbar chips narrow the window to one group or section.
- **Menu bar popover.** A menu bar item opens a compact view with counts and the same groups. Closing the main window hides it, and the menu bar item keeps running.
- **Hide items.** Hide a row (eye icon) when it needs no action. Hidden items collapse into a per-section list, can be unhidden, and stay hidden after a restart.
- **Copy all.** Each group header copies the group's links, one per line.
- **Auto-refresh.** Data refreshes every 60 seconds, when the app regains focus, and on demand. Cached items show first on launch and while offline.
- **Theme.** Light, dark or follow-system, set in Settings. The choice also drives the native window chrome.

Every row opens the PR or issue in your browser.

## GitHub token

On first launch the app asks for a **GitHub Personal Access Token**:

1. Create a **classic** token at github.com → Settings → Developer settings → Tokens (classic) with the `repo` scope.
2. If you need results from SSO-protected organizations, open the token's **Configure SSO** menu and authorize it for each org. Otherwise those items silently do not appear in search results.
3. Paste it into the app's Settings screen and select Save. The app validates it against `GET /user` before storing it.

The token is stored in the **macOS Keychain** through Spark's secure storage and is never written to disk in plaintext. Only non-secrets (theme choice, hidden item IDs, an item cache) live in `~/Library/Application Support/dev.kadi.github-tracker`. A token saved by version 1.x is not read by 2.0 and later: enter it once again.

The app only reads data: it sends `GET` requests and one read-only GraphQL query to `api.github.com` over HTTPS. A classic `repo`-scope token still grants write access, so revoke it in GitHub settings if you suspect exposure.

## Build from source

Prerequisites: [bun](https://bun.sh), Node 24.19 or later, Xcode (with the macOS SDK), CocoaPods, macOS 14+ on Apple Silicon.

```sh
bun install
npx --no-install spark build --dev   # once, and after native config changes
bun run macos                        # Spark dev session: Metro + the dev build
```

To try a standalone release build locally, run `bun run build`, then `npx --no-install spark open`. `bun run package` signs the app with your Developer ID, notarizes it and writes the archive to `dist/`. The first run asks for the signing certificate and a notarytool profile. Releases are built by `.github/workflows/release.yml` when a `v*` tag is pushed.

## Project layout

```
App.tsx                     Providers (query client, theme, token, hidden) + screen switcher
index.ts                    Entry point: registers the main and popover roots, starts the menu bar item
desktop.config.json         Spark app config: identity, window, entitlements, updates feed
spark-packages/             Spark's vendored release packages (committed)
src/
  api/
    github.ts               GitHub client: search queries per section, review-state lookup, error types, token validation
    types.ts                Shared API types (TrackedItem, search response)
  components/
    Panel.tsx               One section panel: group headers, rows, Show all, Copy all
    ItemRow.tsx             A single PR/issue row + the hidden-row variant
    icons.tsx               Hand-drawn View/Text-based icons (no SVG dependency)
  hooks/
    useTrackedItems.ts      react-query wrapper: polling, focus refetch, caching per section
    useToken.tsx            Token context, backed by Spark secure storage
    useHidden.tsx           Hidden-items context, persisted to settings.json
    useTheme.tsx            Light/dark/system theme context; syncs native window appearance
  lib/
    menuBar.ts              Menu bar item and popover window
    updateStatus.ts         Sparkle update status via @legendapp/spark/updates
  screens/
    TrackerScreen.tsx       Toolbar with filter chips, section panels
    SettingsScreen.tsx      Token entry/validation, theme, updates
    MenuBarApp.tsx          Popover content
  storage/
    dataDirectory.ts        ~/Library/Application Support/dev.kadi.github-tracker
    settings.ts             settings.json read/write (non-secrets only)
    itemsCache.ts           Per-section item cache for fast cold starts
    tokenStore.ts           Secure-storage token load/save
```

## License

[MIT](LICENSE)
