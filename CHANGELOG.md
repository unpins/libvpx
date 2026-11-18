# Changelog

## [Unreleased]

### Changed

- The single binary is now `libvpx`, not `vpx`, so it matches the package
  name: `unpin install libvpx` installs it, and the release assets are named
  `libvpx-*`. The `vpxenc` and `vpxdec` commands are unchanged.

## [1.16.0-2] - 2026-09-26

### Fixed

- The README showed `unpin libvpx vpxenc …`, which does not work — the program
  name goes in `--unpin-program=`. Corrected, and the installed-command form is
  now shown alongside it.

## [1.16.0-1] - 2026-06-06

First release: `vpxenc` and `vpxdec` in one binary, for Linux, macOS and
Windows.
