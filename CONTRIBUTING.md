# 贡献与维护

欢迎提交可复现的缺陷、文档修正和对 Skill 工作流程的改进。此仓库同时包含 Codex Skill、静态案例网站、原创概念演示和第三方参考图集；开始前请先阅读 `LICENSE-SCOPE.md` 与 `THIRD_PARTY_NOTICES.md`。

## 修改建议

- 修改 `SKILL.md` 时，保持“先理解内容与约束，再选参考、定方向、制作并验收”的流程；明确输入前提、输出和能力边界。
- 更新风格配方或参考索引时，说明实际查看的内容和核验范围。静态截图只能支持可见布局判断，不能证明今天的网页或交互状态。
- 修改原创网页/PPT案例时，保留案例的原创演示属性；不要写成客户项目、真实门店、商业成效或未验证的用户数据。
- 新增截图、品牌、字体、摄影、演示素材或数据前，先核实来源、许可、署名和再分发权；未知权利的内容不要上传。未经确认，不上传《高级官网图鉴200》原始PPTX、PDF或高清截图。
- 不移除现有来源标注、第三方材料边界或限制说明；如材料的核验范围变化，先更新相应记录。

## 本地检查

脚本只依赖 Python 3 标准库。查询一个参考编号：

```bash
python3 scripts/inspect_reference.py --id 56
```

运行回归测试：

```bash
python3 -m unittest discover -s tests -v
```

在仓库根目录预览 HTML 案例网站：

```bash
python3 -m http.server 8000
```

打开 <http://127.0.0.1:8000/> 或某个 `examples/web/` 案例，并检查桌面与窄屏、导航、文字溢出和资源加载。退出预览时按 `Ctrl+C`。没有查看实际画面时，不要声称完成视觉验收。

如果有合法授权的原始图鉴，可按 `SKILL.md` 显式传入 `--source-root` 和 `--output-dir` 做可选图片提取。原始大文件保留在受限或授权存储中，不加入公开仓库。

## 发布与反馈

GitHub Pages 使用固定的 `/premium-web-ppt/` 地址；不要更名仓库、删除根 `index.html` 或更改 Pages 来源。提交后检查仓库文件和线上页面。问题反馈请通过 [GitHub Issues](https://github.com/michalflowers245-alt/premium-web-ppt/issues)，附复现步骤、参考编号和环境信息；请不要上传无授权素材或原始资料库。
