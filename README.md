# Classic child-site theme

MIT-licensed presentation code for [Shooters Hub child sites](https://github.com/FortneyManufacturingLLC/shooters-hub-child-sites). Version 0.1.0, manifest protocol 1.

A neutral parent theme. Child themes extend its tokens/layout and add their own CSS.

## Use

Clone the framework and theme repositories beside one another. Run its build with one `--theme` argument per parent/child, in inheritance order. The framework README provides the complete commands and hosting setup. Pin reviewed commits for releases.

## Customize safely

Fork this theme or create a child manifest whose `parent` is this theme ID. Presentation tokens/layout may change; community scope, providers, credentials and permissions cannot be overridden by themes. Keep licensed deployment artwork under `/assets/` and bind its paths through site configuration. See ASSETS.md.

## Current scope

This is presentation, not the Hub backend, auth service or MatchOps. Canonical Hub entity-page integration is still planned. Do not add independent scoring or account engines to a theme.

## Licensing

MIT-licensed; see [`LICENSE`](LICENSE). Deployment artwork is handled separately; see [`ASSETS.md`](ASSETS.md).

These licensing choices are guided by Fortney Manufacturing LLC's [Open Source, Community Stewardship & Intellectual Property Policy](https://github.com/FortneyManufacturingLLC/governance#readme), which explains how we choose licenses, handle contributions, and offer alternative commercial licensing.
