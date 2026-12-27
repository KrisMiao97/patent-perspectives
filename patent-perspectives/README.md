# 专利棱镜｜可安装技能

企业项目的三类报告使用[已确认的角色模板](references/project-reports.md)，涵盖近期评审、中长期储备和证据填写。可直接打开[离线网页范本](references/report-templates/打开网页.html)。

当前版本为 `2026.12.27-license1`。阅读版和全景版都可以用同一份研究底稿生成项目评审与储备章节。

将本文件夹整体放入宿主的技能目录，确保[SKILL.md](SKILL.md)位于文件夹第一层。向支持技能的AI助手提出需求，例如：

```text
使用 $patent-perspectives 研究【公司】的【技术方向】。
先核验主体和资料，再确认范围；逐件完整理解并独立复核，
围绕具体问题比较真实方案，将有证据的答案写入三视角报告。
```

核心脚本需Python3.10+标准库。真实研究另需能调用工具、阅读原文的AI宿主和已授权的专利数据来源；安装技能不会自动授予账号或数据权限。

```bash
python scripts/patent_perspectives.py --version
python scripts/patent_perspectives.py --help
```

资料与数据库放在本技能目录之外。技术申请采用[整篇阅读与独立复核](references/whole-patent-research.md)，并按[问题与比较契约](references/research-workflow.md)形成研究发现。

完整介绍、标准库合成演示、截图、更新记录及发行下载见 [GitHub 仓库](https://github.com/KrisMiao97/patent-perspectives)。本技能按[《KrisMiao 自用免费与受限分发许可协议 v1.0》](LICENSE)分发，以中文条款为准。允许免费内部自用，也可按协议免费原样镜像完整、未修改的官方副本，镜像者不得商业变现、参与广告分成或借此引流。转卖、对外托管或代跑、收费提供工具功能，以及超出正常上游协作范围的公开分发修改版或衍生版，均须事先取得书面授权。历史上随 MIT 许可发布的副本继续适用原许可，本次变更不追溯撤销历史授权。询价不构成授权，商业权利以签署的书面协议为准。[联系 KrisMiao 获取商业授权](https://krismiao.com) · [原创及第三方资料边界](ORIGINALITY.md)

无接口时可用[按材料研究](references/material-research.md)；输出先读[设计规范](DESIGN.md)与[模板契约](references/reader-template.md)。
