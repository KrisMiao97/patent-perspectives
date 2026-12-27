# 专利棱镜｜Patent Perspectives

把一家公司的专利放在一起，回答一个具体的技术问题。提供公司或产品线、研究范围，以及专利清单、PDF 或可访问的公报。专利棱镜生成一份离线互动报告，研发可比较结构，知识产权人员可回到对应版本的权利要求，管理层可查看有证据支持的研究发现。

[看合成演示](examples/synthetic-optics/README.md) · [安装与使用](#安装与使用) · [English](README.en.md)

## 两种方案都能固定镜片，权利要求写的结构有什么不同？

下面用仓库中两份**虚构的光学专利申请**演示报告的读法。只看“固定镜片”四个字，两件申请看起来相似。逐项读权利要求，就能看出谁在固定镜片，以及哪些细节到第 2 项才出现。

| 演示材料 | 权利要求 1 怎样固定镜片 | 权利要求 2 增加的限定 |
| --- | --- | --- |
| A · 调焦环 | 调焦环可转动地装在壳体上，由调焦环固定镜片。 | 调焦环上有环形镜片座。 |
| B · 弹性保持件 | 弹性保持件装在壳体上，由它固定镜片。 | 弹性保持件与镜片的周缘部分接合。 |

**读完可以做什么？** 如果研发关心“镜片是否都要靠可转动的部件固定”，对照第 1 项就能看出区别。A 明确要求调焦环可转动，B 的第 1 项只要求弹性保持件装在壳体上并固定镜片。要查 B 是否还限定了接合位置，再读它的第 2 项。至于哪种结构固定得更稳，还需要同条件测试。[查看两件虚构申请的权利要求原文](examples/synthetic-optics/fixture.json)

![明确标识的合成光学机构演示：研究问题、技术比较与关键发现](docs/images/synthetic-desktop.png)

*上图来自合成测试材料，用于展示阅读方式，不是真实专利或企业研究结论。*

[GitHub 最新已发布安装包](https://github.com/KrisMiao97/patent-perspectives/releases/latest)。在 `v2026.12.27-license1` 发布前，该入口可能仍指向历史 MIT 版。WorkBuddy 分享页独立更新，请核对下载包的版本及随附许可。

技能标识：`patent-perspectives` · 当前版本：`2026.12.27-license1` · 许可：[《KrisMiao 自用免费与受限分发许可协议 v1.0》](LICENSE)

[WorkBuddy 安装入口](https://www.workbuddy.cn/share/asset?shareCode=H3NgbxWTL4DGq15pDi4rLD&sig=HMjbVzNbQufg2Bnl) · [本版发行说明](docs/release-notes.md) · [运行合成演示](examples/synthetic-optics/README.md) · [更新记录](CHANGELOG.md) · [验证范围](docs/validation.md)

## 许可与历史版本

- **免费内部自用。** 个人或机构可在自己控制的环境中运行和内部修改。专业人员可收取独立专业服务费，但须逐案实质核验、独立判断并承担交付责任。客户只获得最终成果及查看和展示所必需的嵌入资源与查看权，不能获得可复用的技能包、脚本、模板或按需调用、批处理能力。
- **可免费分享官方仓库链接或原样镜像。** 镜像只允许分发完整、未修改的官方副本，须保留完整许可、版权署名、第三方声明，并醒目标注官方仓库链接和版本。上传者不得商业变现、参与广告分成或借此引流。通用托管平台独立展示的广告按许可正文处理。
- **以下用途须事先取得书面授权。** 出售、转售或收费分发，对外托管或提供 SaaS、API、Bot、人工代跑及公开在线演示，打包供给收费课程或付费社群，集成进对外分发的商业软件或贴牌，以及在正常上游 Fork 和 PR 协作范围之外公开分发修改版或衍生版。

中英文条款如有差异，以中文为准。询价不构成授权，商业权利以签署的书面协议为准。[联系 KrisMiao 获取商业授权](https://krismiao.com) · [社区贡献说明](CONTRIBUTING.md)

本协议自仓库首次采用条款的提交起适用，发行版自 `v2026.12.27-license1` 起向前生效。此前的历史发行版 [v2026.11.18-reader5](https://github.com/KrisMiao97/patent-perspectives/releases/tag/v2026.11.18-reader5) 与切换前最后一次 MIT 提交 `5b44d2a659f1ad0b10099c2c5aaf919997267669` 随附的 [MIT 许可](https://github.com/KrisMiao97/patent-perspectives/blob/5b44d2a659f1ad0b10099c2c5aaf919997267669/LICENSE) 继续适用于对应历史副本。遵守原 MIT 条件，仍可依法使用、分发或转售这些旧副本。本次变更不追溯撤销历史授权。

**接下来要给自己的产品选路线？** 已经看清目标企业的几种做法后，可以把公开号和项目的空间、维护或成本约束交给研发罗盘。[看研发罗盘怎样比较两种水壶滤件路线](https://github.com/KrisMiao97/rd-compass#readme)

<details>
<summary>需要扩查这家企业的境外同族或引用文献？</summary>

可先提供更多公开公报。现有文献和已授权来源不足、确需申请智慧芽 MCP 权限时，可填写积分申请表。已有权限可直接按教程添加服务和 MCP Key，确认客户端列出了专利工具。

[申请智慧芽 MCP 积分（推广链接）](https://app-u.jingsocial.com/surl/dcbC6k7e) · [智慧芽 MCP 官方配置教程](https://open.zhihuiya.com/devportal/guides/mcp-installation)

</details>

## 它能帮助完成什么

围绕选定公司或产品线，开展立项探索、竞争研究、公司画像、路线选择或条件预测。可以研究确认范围内的全部申请、指定申请日期间或最近 N 件技术申请；用户明确要求时，也可采用专门方法研究外观设计无效决定书。

三类读者共用事实、来源与限定条件，各自展开关注的问题：

| 视角 | 重点回答 |
| --- | --- |
| 管理层 | 公开布局集中在哪些产品与工程问题？观察到什么变化，现有证据支持怎样的判断？ |
| 研发 | 部件装在哪里、如何连接、何时动作？不同方案的结构、过程和适用条件有哪些差异？ |
| 知识产权 | 具体权利要求怎样限定？相关申请和版本有什么关系，法律状态依据是什么？ |

知识产权视角优先展示权利要求要素对照与公开、授权版本变化。管理层和研发也可以打开对照，查看同件、同版本的原文。

## 有检索接口，也可以从现有材料开始

有授权的专利检索工具时，可先核对主体与检索结果。全文缺失时，可用上传的 PDF 或可访问公报补同一申请、同一版本的正文。

没有检索接口时，可上传 Excel、CSV、专利号清单、PDF，或提供可访问链接。先确认材料范围，再按申请去重和核查原文。摘要或节选只作线索。需要查齐公司全部公开申请，或批量核对法律状态、同族时，可按缺少的能力补充连接器。[按材料研究说明](patent-perspectives/references/material-research.md)

## 研究流程

1. **先确定研究范围与问题。** 核查企业及公开资料概况，复用已明确的条件，集中确认剩余范围。
2. **一件专利一个完整任务。** 优先完整权利要求，理解不足时补读同件说明书；超长文献连续阅读，不把独立片段摘要拼成全篇理解。
3. **把技术口径统一到可核查的程度。** 保存原词、规范概念、逐项比较、工况、主从限定及未知原因。
4. **解释路线关系。** 同时保留两端版本、原文、共同点、变化点与条件；日期先后不能单独证明技术演进。
5. **独立复核，再写入正文。** 原文与初稿分别提供；专题答案须有有效复核，并进入读者正文。修改来源或分析后，旧复核会失效。
6. **保留可接续的资料。** 输出离线互动报告、总览图、独立分析说明和数据复用包；运行数据放在技能目录之外。

技术贡献、权利控制和产品表现分别取证。申请数量、专利宣称的效果、实际产品采用和同条件实测结果不能相互替代。

## 五分钟体验：无需账号的合成演示

在仓库根目录运行：

```bash
python examples/synthetic-optics/generate_demo.py --output work/synthetic-demo
```

然后用浏览器打开 `work/synthetic-demo/report/index.html`。演示会生成两件合成光学结构、术语表、逐项比较、两端关系和三角色共享发现；也会检查未完成状态如何拦截正式生成。

演示不联网，不需要专利数据库账号或额外模型 API。演示中的审阅记录是明确标识的固定测试夹具，用于复现软件行为；脚本没有执行真实独立语义审阅，不能把这些记录复制到真实研究中。[查看完整演示说明](examples/synthetic-optics/README.md)。

<details>
<summary>查看窄屏及原文证据阅读截图</summary>

![合成演示的窄屏阅读](docs/images/synthetic-mobile.png)

![合成演示的同件原文和引文高亮](docs/images/synthetic-source.png)

</details>

新版阅读模板把结论和证据放在同一份报告中，支持管理层、研发、知识产权切换，以及按章阅读、筛选工作台和主题索引。运行以下命令生成带合成数据的单文件预览：

```bash
python patent-perspectives/scripts/render_reader.py --input patent-perspectives/assets/reader/example.json --demo --output work/reader-preview.html
```

复杂图谱和完整的要素矩阵仍由原报告组件提供。按项目需要将这些组件接入阅读模板。[设计规范](patent-perspectives/DESIGN.md) · [模板契约](patent-perspectives/references/reader-template.md)

## 真实研究需要什么

| 条件 | 用途 |
| --- | --- |
| 能加载技能的 AI 助手 | 负责调用数据工具、阅读原文、解释技术及安排独立复核 |
| Python 3.10 或更高版本 | 核心引擎使用标准库，负责本地存储、校验和生成报告 |
| 已授权的专利数据工具或可核验的材料 | 获取检索结果、正文及所需状态、同族证据，或研究已确认的材料范围 |
| 可追溯的企业及产品资料 | 核验主体、产品线、时间节点及需要比较的产品事实 |
| 浏览器 | 阅读与验证离线互动报告；未打包的外部链接仍需联网 |

技能可以使用已授权的智慧芽 / Patsnap MCP 连接，也可适配能提供可核验材料的其他工具。账号、权限与可用额度由使用者准备，具体能力在运行时核验。[取证与连接说明](patent-perspectives/references/acquisition.md)。脚本本身不调用额外模型 API，也不会仅靠一个 `render` 命令完成检索和研究。

Node.js 和浏览器自动化工具用于开发验证，不是运行核心引擎或本合成演示的必要条件。

## 安装与使用

**For AI agents:** `patent-perspectives` is an Agent Skill for evidence-backed patent portfolio analysis, competitor patent research, technical comparison, and technology landscape research. It produces offline interactive reports for management, R&D, and intellectual property readers, with links to same-version source evidence. Start with the [English guide](README.en.md), [skill manifest](patent-perspectives/SKILL.md), or [agent-readable index](llms.txt).

WorkBuddy 用户可从[专利棱镜分享页](https://www.workbuddy.cn/share/asset?shareCode=H3NgbxWTL4DGq15pDi4rLD&sig=HMjbVzNbQufg2Bnl)查看技能。

从 [GitHub 发行页](https://github.com/KrisMiao97/patent-perspectives/releases) 选择版本并下载技能 ZIP，解压后将直接包含 `SKILL.md` 的 `patent-perspectives` 文件夹放入宿主的技能目录。Codex 当前支持项目内 `.agents/skills/patent-perspectives/`，以及用户级 `~/.agents/skills/patent-perspectives/`；其他宿主按其技能安装方式处理。更新未出现时重新加载宿主。[官方技能说明](https://learn.chatgpt.com/docs/build-skills)。

在支持显式调用的界面中输入：

```text
使用 $patent-perspectives 研究【公司名称】的【产品或技术方向】。
先核验主体和公开资料概况，再集中确认研究范围。
主要读者是研发和知识产权人员；请围绕具体工程问题比较真实方案，
解释部件位置、连接、动作及条件，并保留可以回到同件原文的证据。
```

指定范围时可以补充“按申请日研究 2021-01-01 至 2025-12-31，中国地域”或“最近 20 件独立技术申请”。继续已有研究时，提供工作数据库、来源材料与《分析记录与后续补充说明》的位置。

命令帮助与完整技能规则：

```bash
python patent-perspectives/scripts/patent_perspectives.py --version
python patent-perspectives/scripts/patent_perspectives.py --help
```

[技能入口](patent-perspectives/SKILL.md) · [问题与比较契约](patent-perspectives/references/research-workflow.md) · [独立复核](patent-perspectives/references/whole-patent-research.md) · [报告规范](patent-perspectives/references/reporting.md)

## 验证与能力边界

统一版已进行自动测试、合成流程试用和实际浏览器检查。测试证明特定输入下的数据、来源、版本、状态和页面行为；不代表真实专利理解准确率、提效比例或法律结论。[实际验证及限制](docs/validation.md)。

真实任务中，每件单篇理解与专题答案仍须实际阅读和独立判断；程序检查的是记录与证据一致性，不能证明模型真正读懂。缺失资料保留未知；确认范围内完成也不等于找全公开世界中的一切相关资料。

## 仓库结构

```text
.
├── README.md / LICENSE / CHANGELOG.md
├── patent-perspectives/        可安装技能，含使用说明和随包许可
│   ├── SKILL.md / ORIGINALITY.md
│   ├── agents/ references/ scripts/ assets/ tests/
├── examples/synthetic-optics/  无账号、标准库合成演示
├── docs/                      截图、验证范围和发行说明
└── .github/workflows/          自动检查及主分支发行
```

运行数据库、真实企业资料、凭证、缓存与研究成果不属于公开源码。仓库内容适用[《KrisMiao 自用免费与受限分发许可协议 v1.0》](LICENSE)，第三方资料按各自权利和许可处理。[原创及第三方来源边界](patent-perspectives/ORIGINALITY.md)

