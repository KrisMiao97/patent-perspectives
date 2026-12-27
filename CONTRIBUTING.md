# 参与改进

可通过[Issues](https://github.com/KrisMiao97/patent-perspectives/issues)提交问题，或通过Pull Request提出修改。

反馈时说明技能版本、Python版本、操作系统、最小复现步骤、预期与实际行为。优先提供合成材料；删除密钥、签名链接、企业私有资料和个人路径。

研究方法改动应保留同件来源、版本、独立复核及未知状态边界。不要用测试通过替代专利原文判断，也不要把具体企业事实写死在通用代码中。

提交前在仓库根目录运行：

```bash
python -B -m unittest discover -s patent-perspectives/tests
python patent-perspectives/scripts/check_package.py
python examples/synthetic-optics/generate_demo.py --output work/contribution-demo
```

页面改动还需在浏览器检查角色切换、原文入口、键盘、窄屏和移动目录。请保留第三方材料的原始来源与许可。

依照[《KrisMiao 自用免费与受限分发许可协议 v1.0》](LICENSE)，自愿提交 Pull Request、补丁或明确用于合并入库的代码时，您声明并保证有权提交，保留贡献内容的版权，并授予 KrisMiao 永久、全球、非独占、免费且不可撤销的许可，可在本协议和独立商业授权下使用、复制、修改、分发和再许可该贡献。普通 Issue 提问、缺陷反馈或未明确用于合并入库的附件不自动适用此条款。
