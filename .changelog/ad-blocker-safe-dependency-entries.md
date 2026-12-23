### Fixed

- Emit the subpath entries of self-hosted dependencies as `<subpath>.entry.js` / `<subpath>.entry.d.ts`, so ad blocker filter lists no longer block a file because of its name (e.g. `TrackEvent.js` and EasyPrivacy's `/trackEvent.js` rule), which broke every script importing the barrel. The import map and `_headers` follow; only hard-coded `/static/deps/<specifier>/<subpath>.js` URLs need an update
