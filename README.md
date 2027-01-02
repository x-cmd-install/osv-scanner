# osv-scanner

[中文版本](./README.cn.md)

Vulnerability scanner written in Go which uses the data provided by https://osv.dev

[![x-cmd/install — osv-scanner Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/osv-scanner.svg)](https://x-cmd.com/install/osv-scanner)

## Install

```sh
x install osv-scanner
```

## Code insight

Total: **500,744** lines of code across **596** files in the top 5 languages.

| Language | Code | Comments | Blanks | Files |
|----------|-----:|---------:|-------:|------:|
| Yaml | 392,295 | 74 | 8 | 228 |
| Go | 36,622 | 2,946 | 4,748 | 220 |
| Json | 34,246 | 0 | 1 | 108 |
| CHeader | 10,975 | 1,955 | 407 | 13 |
| C | 10,553 | 3,817 | 1,680 | 27 |

## OpenSSF Scorecard

Overall score: **8.6 / 10**

Lowest-scoring checks:

- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected
- **Branch-Protection** (4/10) — branch protection is not maximal on development and all release branches
- **Fuzzing** (0/10) — project is not fuzzed

## Source

- **Upstream**: <https://github.com/google/osv-scanner>
- **Homepage**: <https://google.github.io/osv-scanner/>
- **License**: Apache-2.0

## Release

- **Latest**: `v2.8.1` (2026-12-22)
- **Last commit**: 2027-01-01
- **Assets in release**: 8

## Popularity

- **Stars**: 12,718 · **Forks**: 983 · **Open issues**: 647 · **Contributors**: 142

## Totals (cumulative)

- **Releases**: 59 · **Merged PRs**: 2250 · **Open PRs**: 23 · **Closed issues**: 547 · **Open issues**: 100 · **Commits**: 2226

## Recent activity

| Window | Since | Releases | Merged PRs | Open PRs | Closed issues | Open issues | Commits |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-12-03 | 2 | 41 | 14 | 9 | 15 | 49 |
| last60d | 2026-11-03 | 3 | 107 | 18 | 38 | 28 | 114 |
| 90d | 2026-10-04 | 4 | 158 | 21 | 53 | 31 | 163 |
| last180d | 2026-07-06 | 7 | 267 | 22 | 86 | 38 | 276 |
| 360d | 2026-01-07 | 13 | 568 | 23 | 133 | 43 | 574 |
| last720d | 2025-01-12 | 28 | 1254 | 23 | 267 | 59 | 1258 |

## Release assets

| Asset | Size | Target |
|-------|-----:|--------|
| [multiple.intoto.jsonl](https://github.com/google/osv-scanner/releases/download/v2.8.1/multiple.intoto.jsonl) | 22.7 KiB | `other` |
| [osv-scanner_darwin_amd64](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_darwin_amd64) | 61.3 MiB | `native/darwin/x64` |
| [osv-scanner_darwin_arm64](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_darwin_arm64) | 57.6 MiB | `native/darwin/arm64` |
| [osv-scanner_linux_amd64](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_linux_amd64) | 60.0 MiB | `native/linux/x64` |
| [osv-scanner_linux_arm64](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_linux_arm64) | 55.9 MiB | `native/linux/arm64` |
| [osv-scanner_SHA256SUMS](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_SHA256SUMS) | 554 B | `other` |
| [osv-scanner_windows_amd64.exe](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_windows_amd64.exe) | 61.2 MiB | `native/win/x64` |
| [osv-scanner_windows_arm64.exe](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_windows_arm64.exe) | 56.4 MiB | `native/win/arm64` |

## Improve this data

Install metadata for osv-scanner lives in the [x-cmd/install](https://github.com/x-cmd/install) index — a curated YAML package list that x-cmd consumes at install time. If `osv-scanner` is missing, out of date, or installs incorrectly, please open an issue or PR there:

- **Open an issue**: <https://github.com/x-cmd/install/issues/new>
- **Edit the package entry**: <https://github.com/x-cmd/install/edit/main/osv-scanner.yml> (or whichever path the index uses)

The data on this page (card / loc / scorecard / release) is auto-collected by [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) and is regenerated daily. Improvements to *install behaviour* (which version gets installed, platform-specific quirks, dependencies) belong upstream in the index.

_Snapshot: `data/card/270102.yml` · 2027-01-02T05:40:37Z._
