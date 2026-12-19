# osv-scanner

[中文版本](./README.cn.md)

Vulnerability scanner written in Go which uses the data provided by https://osv.dev

[![x-cmd/install — osv-scanner Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/osv-scanner.svg)](https://x-cmd.com/install/osv-scanner)

## Install

```sh
x install osv-scanner
```

## Code insight

Total: **494,330** lines of code across **586** files in the top 5 languages.

| Language | Code | Comments | Blanks | Files |
|----------|-----:|---------:|-------:|------:|
| Yaml | 388,633 | 74 | 8 | 224 |
| Go | 36,330 | 2,750 | 4,696 | 219 |
| Json | 31,786 | 0 | 1 | 103 |
| CHeader | 10,975 | 1,955 | 407 | 13 |
| C | 10,553 | 3,817 | 1,680 | 27 |

## OpenSSF Scorecard

Overall score: **8.6 / 10**

Lowest-scoring checks:

- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected
- **Fuzzing** (0/10) — project is not fuzzed
- **Branch-Protection** (4/10) — branch protection is not maximal on development and all release branches

## Source

- **Upstream**: <https://github.com/google/osv-scanner>
- **Homepage**: <https://google.github.io/osv-scanner/>
- **License**: Apache-2.0

## Release

- **Latest**: `v2.8.0` (2026-12-17)
- **Last commit**: 2026-12-19
- **Assets in release**: 8

## Popularity

- **Stars**: 11,827 · **Forks**: 910 · **Open issues**: 634 · **Contributors**: 141

## Totals (cumulative)

- **Releases**: 58 · **Merged PRs**: 2229 · **Open PRs**: 18 · **Closed issues**: 540 · **Open issues**: 94 · **Commits**: 2205

## Recent activity

| Window | Since | Releases | Merged PRs | Open PRs | Closed issues | Open issues | Commits |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-19 | 1 | 42 | 7 | 12 | 7 | 52 |
| last60d | 2026-10-20 | 2 | 117 | 14 | 46 | 23 | 122 |
| 90d | 2026-09-20 | 3 | 153 | 15 | 53 | 25 | 163 |
| last180d | 2026-06-22 | 6 | 251 | 17 | 85 | 31 | 256 |
| 360d | 2025-12-24 | 12 | 556 | 18 | 128 | 36 | 558 |
| last720d | 2024-12-29 | 27 | 1244 | 18 | 265 | 52 | 1246 |

## Release assets

| Asset | Size | Target |
|-------|-----:|--------|
| [multiple.intoto.jsonl](https://github.com/google/osv-scanner/releases/download/v2.8.0/multiple.intoto.jsonl) | 22.7 KiB | `other` |
| [osv-scanner_darwin_amd64](https://github.com/google/osv-scanner/releases/download/v2.8.0/osv-scanner_darwin_amd64) | 61.0 MiB | `native/darwin/x64` |
| [osv-scanner_darwin_arm64](https://github.com/google/osv-scanner/releases/download/v2.8.0/osv-scanner_darwin_arm64) | 57.3 MiB | `native/darwin/arm64` |
| [osv-scanner_linux_amd64](https://github.com/google/osv-scanner/releases/download/v2.8.0/osv-scanner_linux_amd64) | 59.8 MiB | `native/linux/x64` |
| [osv-scanner_linux_arm64](https://github.com/google/osv-scanner/releases/download/v2.8.0/osv-scanner_linux_arm64) | 55.8 MiB | `native/linux/arm64` |
| [osv-scanner_SHA256SUMS](https://github.com/google/osv-scanner/releases/download/v2.8.0/osv-scanner_SHA256SUMS) | 554 B | `other` |
| [osv-scanner_windows_amd64.exe](https://github.com/google/osv-scanner/releases/download/v2.8.0/osv-scanner_windows_amd64.exe) | 61.0 MiB | `native/win/x64` |
| [osv-scanner_windows_arm64.exe](https://github.com/google/osv-scanner/releases/download/v2.8.0/osv-scanner_windows_arm64.exe) | 56.2 MiB | `native/win/arm64` |

## Distribution status

Reported by **37** distros on [repology.org](https://repology.org/project/osv-scanner). **3** are ✅ on the latest upstream release, **33** are ⚠️ on an older version.

| Distro | Version | Status |
|--------|---------|--------|
| Arch | `2.7.1` | ⚠️ outdated |
| Homebrew | `2.8.0` | ✅ latest |
| Nix unstable | `2.7.0` | ⚠️ outdated |
| Void | `2.7.1` | ⚠️ outdated |
| Alpine edge | `2.7.0` | ⚠️ outdated |
| openSUSE Tumbleweed | `2.7.1` | ⚠️ outdated |

## Improve this data

Install metadata for osv-scanner lives in the [x-cmd/install](https://github.com/x-cmd/install) index — a curated YAML package list that x-cmd consumes at install time. If `osv-scanner` is missing, out of date, or installs incorrectly, please open an issue or PR there:

- **Open an issue**: <https://github.com/x-cmd/install/issues/new>
- **Edit the package entry**: <https://github.com/x-cmd/install/edit/main/osv-scanner.yml> (or whichever path the index uses)

The data on this page (card / loc / scorecard / release) is auto-collected by [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) and is regenerated daily. Improvements to *install behaviour* (which version gets installed, platform-specific quirks, dependencies) belong upstream in the index.

_Snapshot: `data/card/261219.yml` · 2026-12-19T04:43:16Z._
