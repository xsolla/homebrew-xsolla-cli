# Contributing to the Xsolla CLI Homebrew tap

This repository holds one thing: `Formula/xsolla.rb`, the formula `brew install xsolla` reads.

## The formula is generated

Do not edit `Formula/xsolla.rb` by hand. Every Xsolla CLI release opens a pull request here that rewrites it (version, download URLs on `cdn.xsolla.net`, checksums). A maintainer reviews and merges that pull request; until it is merged the new version is not installable with `brew`.

A hand edit is overwritten by the next release. If the formula itself needs to change (description, caveats, install steps, test), the change belongs in the release configuration of the CLI, not here.

Rules the checks enforce:

- the formula lives at `Formula/xsolla.rb` — Homebrew ignores a formula at the repository root once `Formula/` exists;
- no other `.rb` file anywhere in the repository;
- the formula passes `brew style`.

## Code of Conduct

This project adheres to the [Xsolla Code of Conduct](https://github.com/xsolla/.github/blob/main/CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

## Other changes

Fixes to the README or repository files are welcome as pull requests. Keep the README in step with the released CLI: commands and flags it shows must exist in the version the formula installs.

## Questions

For install, formula or `brew` problems, open a [GitHub Issue](https://github.com/xsolla/homebrew-xsolla-cli/issues).
For Xsolla product and integration questions, see the [Xsolla developer portal](https://developers.xsolla.com).
