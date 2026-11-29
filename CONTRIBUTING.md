# Contributing

Thanks for your interest in the Price Ratio Chart plugin.

## Development setup

You need Node.js 18 or later.

```bash
npm install
npm run dev     # builds and watches for changes
npm run build   # type-checks, then builds the production main.js
```

To try your build, copy `main.js`, `manifest.json`, and `styles.css` into a
test vault at `.obsidian/plugins/price-ratio-chart/` and enable the plugin
under Settings → Community plugins.

## Ground rules

- The chart math in `src/math.ts` (regression windows, standard deviation
  bands, Wilder RSI, z-score) is verified against known-good values. If you
  change it, say what you checked it against in your pull request.
- The plugin's only network use is fetching prices from Yahoo Finance via
  Obsidian's `requestUrl`. Do not add other network calls, telemetry, or
  analytics.
- Settings must work on every supported Obsidian version: the settings tab
  declares its settings with the declarative API for Obsidian 1.13+ and keeps
  a classic `display()` fallback for older versions. Any new setting needs
  both, with the same key and the same default.
- Keep the code type-safe. The community review scans for unsafe `any`
  handling, and the build runs the TypeScript checker with no emit.

## Releases

Releases are cut from tags. Pushing a tag that matches the version in
`manifest.json` runs the release workflow, which builds the plugin, attaches
build provenance attestations to the release assets, and drafts a GitHub
release with `main.js`, `manifest.json`, and `styles.css` attached. Review
the draft and publish it.

Before tagging:

1. Bump `version` in `manifest.json` and `package.json` to the same value.
2. Add the new version to `versions.json` with the minimum app version.
3. Confirm `npm run build` passes clean.
