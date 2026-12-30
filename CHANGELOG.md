# Changelog

## 1.2.0

- Stricter checks: options that are not an object, and a threshold for `isLowContrast` that is neither a number nor an options object, now reject with a `TypeError`. Before, `isLowContrast(image, '0.5')` ignored the threshold and used 0.3, so faded images could pass. Leaving options out, or passing `null`, still uses the defaults.
- README: the combined pipeline example imported functions that `blur-score` and `exposure-score` do not have. It now uses `isBlurry` and `getExposureInfo`.
- README: corrected the score in the sample result, the install command, the speed table, the claim of no runtime dependencies and the claim that nearly black photos are handled. They can pass, and this is now listed under Limitations.
- Set the package homepage to https://contrast-score.vijaymisal.tech.

## 1.1.5

- Update sharp to 0.35.6.
- README follows the package standard: default badge style, then License and Support as the last sections.

## 1.1.4

- Set the npm `author` field to Vijay Misal (https://github.com/vjymisal0).

## 1.1.1

- Fixed TypeScript types for CommonJS consumers: `require` now resolves `dist/index.d.cts` instead of the ESM declarations ("masquerading as ESM" under `node16`/`nodenext`).
- Exposed `./package.json` in the exports map.

## 1.1.0

- Upgraded Sharp to 0.35.5.
- Raised the minimum supported Node.js version to 20.9 (Node 18 is end-of-life).
- Upgraded dev tooling (Vitest 5, TypeScript 5.9, tsup 8.5) and resolved all audit advisories.
- CI now tests on Node 22 and 24 and smoke-tests the packed package on Node 20.

## 1.0.3

- Upgraded Sharp to include current security fixes.

## 1.0.2

- Expanded API documentation and documented limitations.

## 1.0.0

- Documented package metadata and release baseline.
