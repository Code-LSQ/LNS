# LNS

LNS - License No Something (License No Anthropic and ...)

## [简体中文](README.md#简体中文) | [English](README.md#english)

## 简体中文

本项目为娱乐性质，没有多少实质性作用，防君子不防小人。本项目没有经过足够的检查或专业审查；使用前请自行阅读许可证全文，或使用 AI Agent 协助排查（其结果仍需自行核实）。

部分许可条款改写自 [the-shop/mitnc](https://github.com/the-shop/mitnc)（MIT + NO CLAUDE License，MITNC-1.0），Copyright (c) 2026 The Shop，收录时间：2026-12-20（UTC+8）。上游版权声明、许可声明和 Section 2 已按 MITNC-1.0 第 1 条保留在衍生许可文本的附录中。本项目与 The Shop 无关联，也未获其背书。

起因是我把它转发给一位认识的人时，他问我有没有 GPL + No Claude 版本。

### 许可证原文

`lic-src/` 只存放未修改的上游许可证原文，供生成和校验使用，不构成本仓库的许可选项。来源、收录日期与 SHA-256 校验值见 [source.md](source.md)。

### 修改版许可证

`LNA/` 下是生成的修改版许可证。名称里的 MIT、GPL、AGPL、Apache、MPL 只用于说明蓝本，它们都不是对应的标准许可证，也不代表原组织认可：

| 文件 | 许可证名 | 蓝本 | SPDX 自定义标识 | 说明 |
|---|---|---|---|---|
| [`LNA/MIT/LICENSE`](LNA/MIT/LICENSE) | MIT-LNS-1.0 | MIT | `LicenseRef-MIT-LNS-1.0` | 不是 MIT License |
| [`LNA/GPL-3.0/LICENSE`](LNA/GPL-3.0/LICENSE) | LNS-GPL-1.0 | GPL-3.0 | `LicenseRef-LNS-GPL-1.0` | 简化版强 copyleft，弱于 GNU GPL-3.0；不是 GNU GPL-3.0，与 GPL-3.0 不兼容 |
| [`LNA/AGPL-3.0/LICENSE`](LNA/AGPL-3.0/LICENSE) | LNS-AGPL-1.0 | AGPL-3.0 | `LicenseRef-LNS-AGPL-1.0` | 简化版网络 copyleft，弱于 GNU AGPL-3.0；不是 GNU AGPL-3.0，与 AGPL-3.0、GPL-3.0 不兼容 |
| [`LNA/Apache-2.0/LICENSE`](LNA/Apache-2.0/LICENSE) | LNS-Apache-1.0 | Apache-2.0 | `LicenseRef-LNS-Apache-1.0` | 宽松许可；不是 Apache-2.0，与 Apache Software Foundation 无关联 |
| [`LNA/MPL-2.0/LICENSE`](LNA/MPL-2.0/LICENSE) | LNS-MPL-1.0 | MPL-2.0 | `LicenseRef-LNS-MPL-1.0` | 文件级 copyleft；不是 MPL-2.0，与 Mozilla 无关联 |

`LNA/LNA-1.0.md` 是各许可证的 Part II（License No Anthropic Additional Terms）。

[LNA-1.0 第 3.1 条](LNA/LNA-1.0.md)的向下传递要求只适用于许可给你的 Work 及其部分，不要求你自己的修改或其他并入作品的材料整体采用相同条款；第 2、3.2、3.3 条对 Excluded Party 和 Excluded System 的限制仍适用于 Work、修改及衍生作品。

### 如何使用

1. 从 `LNA/` 中选择一份许可证，复制到你的项目根目录并命名为 `LICENSE`，再把 `Copyright (c) 2026 <copyright holder>` 替换为你的版权声明。除替换该占位符外，不要改动 Part I、Part II、第 6 节或 MITNC 附录。本仓库自身按 MIT-LNS-1.0 授权；分发改编后的许可证文本时，请一并保留 Code-LSQ 的版权声明和 MIT-LNS-1.0 许可声明（例如放在 `NOTICE` 或项目文档中）。分发时要附上完整的 `LICENSE`。
2. 不要直接使用 `lic-src/` 中的上游原文；那些不是 LNS 修改版。MITNC README 里的下载命令也不适用于 LNS。
3. 在包元数据中按对应生态的写法声明所选许可证（自定义 SPDX 标识见上表）；不要填成 `GPL-3.0`、`AGPL-3.0`、`Apache-2.0` 或 `MPL-2.0`：
   - `package.json`（npm / Node / TypeScript）：`"license": "SEE LICENSE IN LICENSE"`
   - `Cargo.toml`（Rust）：`license-file = "LICENSE"`，并删除原有的 `license = "..."`（同时设置时 Cargo 会警告两者只需其一）
   - `pyproject.toml`（Python，PEP 639）：`license = "LicenseRef-LNS-GPL-1.0"`（换成所选许可证的标识），并设置 `license-files = ["LICENSE"]`

如果想再次修改这些许可证，可以让你的 AI agent 参考 [`TEMPLATE-1.0.md`](TEMPLATE-1.0.md) 和 [`lic-src/`](lic-src/) 中的上游原文生成新版本；不要直接改 `lic-src/` 中的原文，并保留 MITNC 的署名与附录。修改后的许可证文本仍须保留 Code-LSQ 的版权声明和 MIT-LNS-1.0 许可声明。

对于你自己的网站或文档托管站点，可以在 `robots.txt`（爬虫协议，防君子不防小人）中添加以下规则（注意：`robots.txt` 不约束 GitHub 托管的仓库，也不能替代许可证条款）：

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: anthropic-ai
Disallow: /
```

### 注意！

如果使用了本仓库内的修改版许可证，你的项目就不再是 OSI/FSF 意义上的开源软件。

`LNS-GPL-1.0`、`LNS-AGPL-1.0`、`LNS-Apache-1.0`、`LNS-MPL-1.0` 是自定义许可证，不是对应的标准许可证，也未经 FSF、Apache Software Foundation 或 Mozilla 批准或背书。不要把它们当作 GPL-3.0、AGPL-3.0、Apache-2.0 或 MPL-2.0 使用，也不要在包元数据里填写这些标准的 SPDX 标识。

这些自定义许可证比蓝本弱：它们是简化的自定义文本，不含 GPL-3.0 式的反 Tivoization/安装信息要求、完整专利条款或兼容性机制，也不是 GPL、AGPL、Apache、MPL 的等价替代；不要按原版的强度理解它们。版本方面，LNA-1.0 固定只排除 Anthropic；将来加入其他公司只能发布新版本，已采用 LNA-1.0 的作品不会自动适用新版本（见 [LNA 第 5.1 条](LNA/LNA-1.0.md)）。

只对你拥有版权或有权再许可的作品使用；不要给第三方依赖或上游代码追加 LNS 限制，也不要删除版权、许可和署名声明。`lic-src/` 只是底本和校验来源，不是项目许可证。MITNC 的版权声明、许可声明、Section 2 与附录必须随衍生许可证保留。

这些自定义许可证是草案，不提供法律保证，也不构成法律意见；如需依赖其法律效力，请咨询律师。接受外部贡献前，应让贡献者同意按所选 LNS 许可证授权，或取得足够的再许可权利。

### 附录

Anthropic ，人称 A 畜，都做了什么？[点击查看](ex.md)

未来也许还有其他公司被加进来；那会通过新版本的 LNA 条款实现，不会自动适用于已采用旧版本的作品。

### 许可证

本仓库自身按 [MIT-LNS-1.0](LICENSE) 授权；它不是 MIT License，也不是 OSI 认可的开源许可证。该许可覆盖本仓库的原创内容；`lic-src/` 中的上游许可证原文仍适用各自的上游许可，不在本仓库的授权范围内。

## English

This project is for fun. It has little practical effect — it discourages honest people, but not determined ones. This project has not received sufficient checking or professional review; before use, read the license texts yourself or use an AI agent to help check them (and verify its findings yourself).

Portions of the license terms are adapted from [the-shop/mitnc](https://github.com/the-shop/mitnc) (the MIT + NO CLAUDE License, MITNC-1.0), Copyright (c) 2026 The Shop, retrieved 2026-12-20 (UTC+8). The upstream copyright notice, permission notice, and Section 2 are retained in the Appendix of the derived license texts as required by Section 1 of MITNC-1.0. This project is not affiliated with or endorsed by The Shop.

The idea came about when I forwarded that project to an acquaintance, who asked whether there was a GPL + No Claude version.

### License Texts

`lic-src/` contains unmodified upstream license texts, kept for reference and license generation only. They are not license options offered by this repository. See [source.md](source.md) for sources, retrieval date, and SHA-256 checksums.

### Modified Licenses

The files under `LNA/` are custom modified licenses. MIT, GPL, AGPL, Apache and MPL in their names identify the license family that served as the starting point only; they are not the corresponding standard licenses and are not endorsed by the original organizations:

| File | License name | Starting point | SPDX custom identifier | Note |
|---|---|---|---|---|
| [`LNA/MIT/LICENSE`](LNA/MIT/LICENSE) | MIT-LNS-1.0 | MIT | `LicenseRef-MIT-LNS-1.0` | Not the MIT License |
| [`LNA/GPL-3.0/LICENSE`](LNA/GPL-3.0/LICENSE) | LNS-GPL-1.0 | GPL-3.0 | `LicenseRef-LNS-GPL-1.0` | Simplified strong copyleft, weaker than GNU GPL-3.0; not GNU GPL-3.0 and incompatible with GPL-3.0 |
| [`LNA/AGPL-3.0/LICENSE`](LNA/AGPL-3.0/LICENSE) | LNS-AGPL-1.0 | AGPL-3.0 | `LicenseRef-LNS-AGPL-1.0` | Simplified network copyleft, weaker than GNU AGPL-3.0; not GNU AGPL-3.0 and incompatible with AGPL-3.0 and GPL-3.0 |
| [`LNA/Apache-2.0/LICENSE`](LNA/Apache-2.0/LICENSE) | LNS-Apache-1.0 | Apache-2.0 | `LicenseRef-LNS-Apache-1.0` | Permissive; not Apache-2.0 and not affiliated with the Apache Software Foundation |
| [`LNA/MPL-2.0/LICENSE`](LNA/MPL-2.0/LICENSE) | LNS-MPL-1.0 | MPL-2.0 | `LicenseRef-LNS-MPL-1.0` | File-level copyleft; not MPL-2.0 and not affiliated with Mozilla |

`LNA/LNA-1.0.md` is Part II (the License No Anthropic Additional Terms) of each generated license.

The flow-down requirement in [LNA-1.0 Section 3.1](LNA/LNA-1.0.md) applies only to the Work and the parts of it licensed to you; it does not require your own modifications or other materials combined with the Work to be licensed as a whole on the same terms. The restrictions on Excluded Parties and Excluded Systems in Sections 2, 3.2 and 3.3 continue to apply to the Work, modifications and derivative works.

### How to Apply

1. Choose one license from `LNA/`, copy it to the root of your project as `LICENSE`, and replace `Copyright (c) 2026 <copyright holder>` with your copyright notice. Make no other changes to Part I, Part II, Section 6 or the MITNC appendix. This repository itself is licensed under MIT-LNS-1.0; when you distribute an adapted license text, keep Code-LSQ's copyright notice and the MIT-LNS-1.0 permission notice with it (for example, in a `NOTICE` file or your project documentation). Distribute the complete `LICENSE` with every copy.
2. Do not use the upstream texts in `lic-src/` as your project license; those are not LNS modified versions. The download command in the MITNC README does not apply to LNS.
3. Declare the license you chose using the convention for your ecosystem (see the table above for its custom SPDX identifier), and do not label the project as `GPL-3.0`, `AGPL-3.0`, `Apache-2.0` or `MPL-2.0`:
   - `package.json` (npm / Node / TypeScript): `"license": "SEE LICENSE IN LICENSE"`
   - `Cargo.toml` (Rust): `license-file = "LICENSE"` and remove any `license = "..."` key (Cargo warns that only one of the two is needed when both are set)
   - `pyproject.toml` (Python, PEP 639): `license = "LicenseRef-LNS-GPL-1.0"` (use the identifier for the license you chose) and `license-files = ["LICENSE"]`

If you want to modify these licenses again, you can ask your AI agent to refer to [`TEMPLATE-1.0.md`](TEMPLATE-1.0.md) and the upstream texts in [`lic-src/`](lic-src/) and generate a new version. Do not edit the upstream texts in `lic-src/`, and keep the MITNC attribution and appendix. Any modified license text must also retain Code-LSQ's copyright notice and the MIT-LNS-1.0 permission notice.

For your own websites or documentation hosts, you can add the following rules to `robots.txt` (a crawler convention that discourages honest crawlers, not determined ones; note: `robots.txt` does not govern GitHub-hosted repositories and cannot replace license terms):

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: anthropic-ai
Disallow: /
```

### Warning!

If you use the modified licenses in this repository, your project is no longer OSI/FSF open source in the strict sense.

`LNS-GPL-1.0`, `LNS-AGPL-1.0`, `LNS-Apache-1.0` and `LNS-MPL-1.0` are custom licenses. They are not the corresponding standard licenses, are not approved or endorsed by the FSF, the Apache Software Foundation or Mozilla, and must not be used or described as GPL-3.0, AGPL-3.0, Apache-2.0 or MPL-2.0 or given those standard SPDX identifiers in package metadata.

These custom licenses are weaker than the licenses they were modeled on: they are simplified texts and do not include GPL-3.0-style anti-tivoization or installation-information requirements, the full patent terms, or compatibility mechanisms. They are not equivalent replacements for GPL, AGPL, Apache-2.0 or MPL-2.0; do not expect the protections of the upstream licenses. `LNA-1.0` is fixed to Anthropic. Adding other companies would require a new version, and works licensed under `LNA-1.0` do not automatically adopt a later version (see [LNA Section 5.1](LNA/LNA-1.0.md)).

Apply these licenses only to work whose copyright you own or are otherwise entitled to license. Do not add LNS restrictions to third-party dependencies or upstream code, and do not remove copyright, license or attribution notices. `lic-src/` is only a source and verification snapshot, not a license option. The MITNC copyright notice, permission notice, Section 2 and appendix must remain with the derived licenses.

These custom licenses are drafts. They come with no legal warranty and do not constitute legal advice; consult qualified counsel if you need to rely on their legal effect. Before accepting outside contributions, obtain the contributors' agreement to license under the chosen LNS license or sufficient relicensing rights.

### Appendix

What has Anthropic done? [Click here](ex.md).

Other companies may be added in future versions. A new version will not automatically apply to works licensed under an earlier version.

### License

This repository itself is licensed under [MIT-LNS-1.0](LICENSE); it is not the MIT License and is not an OSI-approved open-source license. That license covers the repository's original content; the upstream license texts under `lic-src/` remain under their respective upstream terms and are not relicensed by this repository.
