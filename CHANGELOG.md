# Changelog

Each version's section becomes its GitHub release notes (see `.github/workflows/release.yml`).

## 1.3.1

Now available for **Firefox**, including **Firefox for Android forks such as Iceraven**, alongside Chrome, Edge, Brave and other Chromium browsers.

**Downloads**
- **Chrome / Edge / Brave:** `freedium-extension.zip`. Unzip it to a folder you'll keep, then in `chrome://extensions` turn on **Developer mode** and click **Load unpacked**.
- **Firefox / Iceraven:** `freedium-extension-firefox.xpi`. On a computer, load it from `about:debugging` → This Firefox → **Load Temporary Add-on…**. On Iceraven, set `xpinstall.signatures.required` to `false` in `about:config`, then use **Install add-on from file** (Settings, after tapping the logo in About five times).

See the README for details.

**What's new since 1.0.0**
- **Fallback to other bypass sites.** Opens the page through archive.today first, then the Wayback Machine, the Google Translate proxy, and finally asks archive.today to save a fresh copy. Sites that can't be reached or return an error page are skipped automatically.
- **Press again to try the next site.** The toolbar button (or Alt+Shift+F) on a bypass page switches the same article to the next site.
- **Floating button** on economist.com (and any sites you add) and on bypass pages, so on Android you don't need the menu. It can be dragged, keeps its size on zoomed-out desktop pages, and comes back if the page rebuilds itself.
- **Settings page** to reorder, switch off, edit or add sites, choose where the floating button appears, and grant site access the browser didn't give on install.
- Freedium, its mirror and Scribe (Medium only) are still in the list but switched off by default.
- Right-click menus (desktop) to open a page or link with a specific site.
