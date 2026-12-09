# Changelog

## 0.1.0 (2026-12-09)


### Features

* --json and --check validate answers before they are printed or cached; cut-off answers are never cache hits ([#4](https://github.com/drumandbytes/prinia/issues/4)) ([76f9470](https://github.com/drumandbytes/prinia/commit/76f9470d3b67ff53b368118c4b0019591de315a8))
* -x, --cmd widget, init, templates, --each, max_input, safer config; fixes from audit ([#6](https://github.com/drumandbytes/prinia/issues/6)) ([c5c127d](https://github.com/drumandbytes/prinia/commit/c5c127de71288b344d732b292f0b6f3b5bf0fde1))
* rebuild as prinia, a provider-agnostic command-line filter ([#2](https://github.com/drumandbytes/prinia/issues/2)) ([8853bc4](https://github.com/drumandbytes/prinia/commit/8853bc4a6f255a37da24e839305742fc81f18d15))
* say how to start a local server when it cannot be reached ([#5](https://github.com/drumandbytes/prinia/issues/5)) ([d7a4891](https://github.com/drumandbytes/prinia/commit/d7a4891d313d8a9d5aefff9dea8f925395b4db66))


### Bug Fixes

* raise sqlite busy timeout to 30s so parallel first calls don't fail on slow runners ([94398fe](https://github.com/drumandbytes/prinia/commit/94398fe000df2cc53825c2d6a49457bbf28f2603))
