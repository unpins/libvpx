# libvpx

The [libvpx](https://www.webmproject.org/code/) VP8/VP9 codec command-line programs, as a single self-contained binary built natively for Linux, macOS, and Windows.

[![CI](https://github.com/unpins/libvpx/actions/workflows/libvpx.yml/badge.svg)](https://github.com/unpins/libvpx/actions)
![Linux](https://img.shields.io/badge/Linux-✓-success?logo=linux&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-✓-success?logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-✓-success?logo=windows&logoColor=white)

Part of the [unpins](https://unpins.org) catalog; install it with [`unpin`](https://github.com/unpins/unpin): `unpin install libvpx`.

Encode and decode VP8/VP9 video.

## Usage

Run a program with [unpin](https://github.com/unpins/unpin):

```bash
unpin libvpx --unpin-program=vpxenc --codec=vp9 -o out.webm in.y4m
unpin libvpx --unpin-program=vpxdec -o out.y4m in.webm
```

Or install them and call each by name, which is usually what you want:

```bash
unpin install libvpx
vpxenc --codec=vp9 -o out.webm in.y4m
```

`unpin install libvpx` creates the `vpxenc` and `vpxdec` commands.

## Programs

| program | what it does |
|---|---|
| `vpxenc` | encode Y4M/raw video to VP8 or VP9, in a WebM or IVF container |
| `vpxdec` | decode VP8/VP9 back to Y4M or raw frames |

Neither takes `--version`; both list their options with `--help`.

## Build locally

```bash
nix build github:unpins/libvpx
./result/bin/libvpx --unpin-program=vpxenc --help
```

The first invocation will offer to add the [unpins.cachix.org](https://unpins.cachix.org) substituter so most pulls come pre-built.

## Manual download

The [Releases](https://github.com/unpins/libvpx/releases) page has standalone binaries for manual download.

## Build notes

- **Single multicall binary** — `vpxenc` + `vpxdec` are folded into one `libvpx`; installing recreates both tool names. WebM in/out and libyuv scaling are included.
- **No man pages** — libvpx ships none upstream; both programs print their options with `--help`.
- **VP9 at 10 and 12 bits** only in the 64-bit binaries; the 32-bit ones
  (Linux i686 and armv7l) encode and decode 8-bit VP9 only, as in nixpkgs.
- **Decoder size limit:** frames larger than 5120x3200 are rejected, as in
  nixpkgs.
- **Windows:** built with mingw-w64.
