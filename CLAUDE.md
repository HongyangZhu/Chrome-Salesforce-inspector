# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
npm install

# Development builds (generates addon/manifest.json from manifest-template.json)
npm run chrome-dev-build
npm run firefox-dev-build

# Release builds (creates zip in project root)
npm run chrome-release-build
npm run firefox-release-build

# Lint
npm run eslint
```

**Loading the extension for development:**
- Chrome: Load unpacked from the `addon/` directory
- Firefox: Load temporary add-on from `addon/manifest.json`

**Running tests:**
1. Deploy test metadata to a Developer Edition org: `sfdx force:mdapi:deploy --deploydir test/org -w 1000 -u <alias>`
2. Open `chrome-extension://<ID>/test-framework.html?host=<yourorg>.my.salesforce.com` in the browser
3. Errors appear in the browser console; success shows "Salesforce Inspector unit test finished successfully"

## Architecture

This is a Chrome/Firefox browser extension (Manifest V2) that injects a UI overlay into Salesforce pages. There is **no bundler** — source files are ES modules loaded directly by the browser.

### Core modules

- **`addon/inspector.js`** — Foundation. Exports `sfConn` (session management + REST/Bulk API wrapper) and `apiVersion`. All other modules import from here.
- **`addon/data-load.js`** — Shared utilities imported by multiple tools: `Enumerable` (lazy iterator, inspired by C# LINQ) and `DescribeInfo` (caches Salesforce object/field metadata from the describe APIs).

### Extension entry points

- **`addon/background.js`** — Service worker / background page. Reads Salesforce session cookies and responds to `getSession` messages from content scripts.
- **`addon/button.js`** — Content script injected into Salesforce pages. Renders the floating inspector button and manages the popup iframe lifecycle.
- **`addon/popup.js`** — React app shown in the popup. Displays links to the various tools.

### Tool pages (each is a standalone HTML+JS page)

| Page | File |
|------|------|
| Data Export (SOQL) | `data-export.js` |
| Data Import (CSV upsert) | `data-import.js` |
| Field Inspector | `inspect.js` |
| API Explorer | `explore-api.js` |
| Org Limits | `limits.js` |
| Metadata Retrieve | `metadata-retrieve.js` |
| Setup Links | `setup-links.js` |

Each tool follows the same pattern: a React app that calls `sfConn.rest()` against Salesforce APIs and renders results.

### UI pattern

All tool UIs are written with **React without JSX** (using `React.createElement` directly). React and ReactDOM are bundled as plain files in `addon/` — `react.js` for dev, `react.min.js` for release builds (swapped by `release-build.js`).

### Build system

The build scripts in `scripts/` do three things:
1. Copy `manifest-template.json` → `addon/manifest.json`, patching `externally_connectable` for Chrome (split mode) vs. Firefox (spanning mode).
2. For release: swap dev React for minified React, zip the `addon/` directory.

`addon/manifest.json` is git-ignored and must be generated via a dev or release build before the extension can be loaded.

### API access

`sfConn.rest()` supports both the standard REST API (`Authorization: Bearer`) and the Bulk API (`X-SFDC-Session`), controlled by the `api` option. Session is retrieved from cookies via `background.js` using the `getSession` message.
