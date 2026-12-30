# osv-scanner

[English version](./README.md)

Vulnerability scanner written in Go which uses the data provided by https://osv.dev

[![x-cmd/install — osv-scanner Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/osv-scanner.svg?lang=zh)](https://x-cmd.com/install/osv-scanner)

## 安装

```sh
x install osv-scanner
```

## 代码洞察

合计: **500,744** 行代码（覆盖前 5 种语言、共 **596** 个文件）。

| 语言 | 代码 | 注释 | 空行 | 文件数 |
|------|-----:|-----:|-----:|------:|
| Yaml | 392,295 | 74 | 8 | 228 |
| Go | 36,622 | 2,946 | 4,748 | 220 |
| Json | 34,246 | 0 | 1 | 108 |
| CHeader | 10,975 | 1,955 | 407 | 13 |
| C | 10,553 | 3,817 | 1,680 | 27 |

## OpenSSF Scorecard 评分

总评分: **8.6 / 10**

评分最低的几项:

- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected
- **Fuzzing** (0/10) — project is not fuzzed
- **Branch-Protection** (4/10) — branch protection is not maximal on development and all release branches

## 源代码

- **上游仓库**: <https://github.com/google/osv-scanner>
- **官网**: <https://google.github.io/osv-scanner/>
- **许可证**: Apache-2.0

## 发布

- **最新版本**: `v2.8.1` (2026-12-22)
- **最近提交**: 2026-12-30
- **Release 含资产**: 8 个

## 流行度

- **Star**: 11,906 · **Fork**: 932 · **开放 issue**: 644 · **贡献者**: 142

## 累计统计

- **发布数**: 59 · **已合并 PR**: 2248 · **开放 PR**: 21 · **已关闭 issue**: 547 · **开放 issue**: 97 · **提交数**: 2224

## 最近活动

| 时间窗口 | 起始 | 发布 | 已合并 PR | 开放 PR | 已关闭 issue | 开放 issue | 提交 |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-30 | 2 | 42 | 12 | 10 | 12 | 47 |
| last60d | 2026-10-31 | 3 | 113 | 17 | 44 | 25 | 112 |
| 90d | 2026-10-01 | 4 | 158 | 19 | 53 | 28 | 161 |
| last180d | 2026-07-03 | 7 | 268 | 20 | 87 | 35 | 274 |
| 360d | 2026-01-04 | 13 | 569 | 21 | 133 | 40 | 572 |
| last720d | 2025-01-09 | 28 | 1254 | 21 | 268 | 56 | 1258 |

## Release 资产

| 资产 | 大小 | 目标平台 |
|------|-----:|----------|
| [multiple.intoto.jsonl](https://github.com/google/osv-scanner/releases/download/v2.8.1/multiple.intoto.jsonl) | 22.7 KiB | `other` |
| [osv-scanner_darwin_amd64](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_darwin_amd64) | 61.3 MiB | `native/darwin/x64` |
| [osv-scanner_darwin_arm64](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_darwin_arm64) | 57.6 MiB | `native/darwin/arm64` |
| [osv-scanner_linux_amd64](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_linux_amd64) | 60.0 MiB | `native/linux/x64` |
| [osv-scanner_linux_arm64](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_linux_arm64) | 55.9 MiB | `native/linux/arm64` |
| [osv-scanner_SHA256SUMS](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_SHA256SUMS) | 554 B | `other` |
| [osv-scanner_windows_amd64.exe](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_windows_amd64.exe) | 61.2 MiB | `native/win/x64` |
| [osv-scanner_windows_arm64.exe](https://github.com/google/osv-scanner/releases/download/v2.8.1/osv-scanner_windows_arm64.exe) | 56.4 MiB | `native/win/arm64` |

## 改进这些数据

osv-scanner 的安装元数据由 [x-cmd/install](https://github.com/x-cmd/install) 索引维护——这是一份由 x-cmd 在安装时读取的精选 YAML 包列表。如果 `osv-scanner` 缺失、过期，或安装行为有问题，欢迎在该 repo 提 issue 或 PR：

- **提交 issue**: <https://github.com/x-cmd/install/issues/new>
- **编辑包条目**: <https://github.com/x-cmd/install/edit/main/osv-scanner.yml>（或索引实际使用的路径）

本页面的数据（card / loc / scorecard / release）由 [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) 自动采集，每日重新生成。**安装行为**（版本选择、平台差异、依赖处理）的改进应提交到上游索引。

_数据快照: `data/card/261230.yml` · 2026-12-30T05:49:01Z._
