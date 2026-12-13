# opencode-git

Arch Linux package for [OpenCode](https://github.com/anomalyco/opencode),
built from the upstream `dev` branch.

## Install

    paru -S opencode-git

Prebuilt binary (x86_64):

    paru -S opencode-git-bin

## Update

    paru -Syu --devel

## Notes

- Conflicts with `opencode`; provides `opencode`.
- `opencode-git-bin` conflicts with `opencode-git` and `opencode`.
- The source package builds the CLI with Bun (`packages/cli`) for a single
  target (`linux-x64-baseline` on x86_64, `linux-arm64` on aarch64) and
  embeds a fresh models.dev catalog snapshot downloaded at build time.
- The build uses `--skip-web-ui`: the headless CLI build does not embed the
  Rune desktop web bundle.
- The `-bin` package is x86_64 only; the source package also supports aarch64.

AUR: https://aur.archlinux.org/packages/opencode-git
AUR bin: https://aur.archlinux.org/packages/opencode-git-bin

License: MIT (upstream)

## CI

- autoupdate checks the upstream `dev` branch, updates pkgver, validates
  package metadata with namcap and makepkg --printsrcinfo, then pushes to AUR.
- build-test builds the package in a clean Arch container weekly, after each
  update (dispatched by autoupdate), and on demand.
- publish-bin publishes the built package as a GitHub release and pushes the
  `opencode-git-bin` AUR package.
