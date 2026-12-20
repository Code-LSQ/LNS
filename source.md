# 许可证原文来源 / License Text Sources

`lic-src/` 下的文件均为未修改的上游许可证原文，仅用于校验和生成 LNS 系列许可证，不构成本仓库的许可选项。

The files under `lic-src/` are unmodified upstream license texts. They are kept for verification and for generating the LNS licenses only; they are not license options offered by this repository.

收录日期 / Retrieved: 2026-12-20 (UTC+8)

| 目录 / Directory | 上游 / Upstream | 纯文本来源 / Plain-text source | 大小（字节）/ Size (bytes) | SHA-256 |
|---|---|---|---:|---|
| [`MIT`](lic-src/MIT/LICENSE) | SPDX License List Data · [MIT.txt](https://github.com/spdx/license-list-data/blob/main/text/MIT.txt) | <https://raw.githubusercontent.com/spdx/license-list-data/main/text/MIT.txt> | 1078 | `b05785f9f18e6716bab63424b11454513b9943a222595b70411009202fc592b5` |
| [`Apache-2.0`](lic-src/Apache-2.0/LICENSE) | Apache Software Foundation · Apache License 2.0 | <https://www.apache.org/licenses/LICENSE-2.0.txt> | 11358 | `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30` |
| [`MPL-2.0`](lic-src/MPL-2.0/LICENSE) | Mozilla · Mozilla Public License 2.0 | <https://www.mozilla.org/media/MPL/2.0/index.txt> | 16726 | `3f3d9e0024b1921b067d6f7f88deb4a60cbe7a78e76c64e3f1d7fc3b779b9d04` |
| [`GPL-3.0`](lic-src/GPL-3.0/LICENSE) | GNU Project · GNU General Public License v3.0 | <https://www.gnu.org/licenses/gpl-3.0.txt> | 35149 | `3972dc9744f6499f0f9b2dbf76696f2ae7ad8af9b23dde66d6af86c9dfb36986` |
| [`AGPL-3.0`](lic-src/AGPL-3.0/LICENSE) | GNU Project · GNU Affero General Public License v3.0 | <https://www.gnu.org/licenses/agpl-3.0.txt> | 34523 | `0d96a4ff68ad6d4b6f1f30f713b18d5184912ba8dd389f86aa7710db079abcb0` |
| [`MITNC-1.0`](lic-src/MITNC-1.0/LICENSE.txt) | The Shop · [MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc) | <https://raw.githubusercontent.com/the-shop/mitnc/main/LICENSE> | 5168 | `2090f6c6012b88de074e5c60de0a0fcd54bccae4b6250be747ebe0e90c9dfb71` |

## 说明 / Notes

### 简体中文

- 原文保持原样（UTF-8 无 BOM、LF 换行），未做任何改动。
- MIT 原文采用 SPDX 的纯文本版本，保留 `<year>` 与 `<copyright holders>` 占位符。
- `GPL-3.0` 与 `AGPL-3.0` 目录是 GNU 官方发布的 v3.0 纯文本；`-only` 与 `-or-later` 共用同一份正文，具体选哪个由许可证声明决定。
- `MITNC-1.0` 是 [the-shop/mitnc](https://github.com/the-shop/mitnc) 的许可证原文，Copyright (c) 2026 The Shop。`TEMPLATE-1.0.md`、`LNA-1.0.md` 及衍生许可证中的 License No Anthropic Additional Terms 有部分内容改写自该文本；按 MITNC-1.0 第 1 条，版权声明、许可声明、Section 2 及其全文附录已随文保留。
- 本文件记录的是收录时的快照。若上游之后更新文本，以上表的 SHA-256 为准。
- 校验时计算 `lic-src/<目录>/LICENSE` 的 SHA-256，与上表一致即说明文件未被改动。

### English

- The texts are kept verbatim (UTF-8 without BOM, LF line endings) and have not been modified.
- The MIT text is the SPDX plain-text version; the `<year>` and `<copyright holders>` placeholders are kept as-is.
- The `GPL-3.0` and `AGPL-3.0` directories contain the official GNU v3.0 texts. The `-only` and `-or-later` variants share the same license text; which one applies is determined by the license notice.
- `MITNC-1.0` is the upstream license text from [the-shop/mitnc](https://github.com/the-shop/mitnc), Copyright (c) 2026 The Shop. Portions of the License No Anthropic Additional Terms in `TEMPLATE-1.0.md`, `LNA-1.0.md` and the derived licenses are adapted from it. Its copyright notice, permission notice, Section 2 and full-text appendix are retained as required by MITNC-1.0 Section 1.
- This file records a snapshot taken at the retrieval date. If upstream updates its text later, the SHA-256 values in the table above are authoritative.
- To verify, compute the SHA-256 of `lic-src/<directory>/LICENSE`; a match with the table above means the file is unchanged.

## 校验 / Verify (PowerShell)

```powershell
Get-ChildItem lic-src -Directory | ForEach-Object {
    $file = Join-Path $_.FullName 'LICENSE'
    '{0}  {1}' -f (Get-FileHash -Algorithm SHA256 -LiteralPath $file).Hash.ToLower(), $_.Name
}
```
