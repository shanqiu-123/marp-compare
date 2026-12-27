# marp-compare

项目④：**Marp vs slide-renderer 双链路对比实验**。同一份 4 页内容（敦煌稿：封面/要点页/KPI 页/结语页）分别用 Marp（Markdown→HTML/PPTX/PNG）和 slide-renderer（JSON→飞书 Slides XML）产出，实测耗时、可控性、spec 还原度与交付物形态。

配套项目：[slide-renderer](https://github.com/shanqiu-123/slide-renderer)、[ppt-doctor-mcp](https://github.com/shanqiu-123/ppt-doctor-mcp)、[slide-contact-sheet](https://github.com/shanqiu-123/slide-contact-sheet)、[marp-to-renderer](https://github.com/shanqiu-123/marp-to-renderer)。

## 实测数据（2026-12-27，Windows 11 / Node v22.23.2 / Python 3.12.10）

| 步骤 | Marp 路线 | 渲染器路线 |
|---|---|---|
| 写入 4 页 | content.md 单文件（621B） | 4 个 JSON（共 732B） |
| 生成耗时 | PNG 11.3~14.9s；PPTX 24.3s；npx 首跑 +68.9s（下载 CLI） | XML 渲染 0.9s（确定性输出） |
| 上线耗时 | —（离线产物即终态） | +create 3.8s + add-slide×4 8.7s ≈ 12.5s |
| 交付物 | HTML / PNG / PPTX（离线） | 飞书在线 Slides（可在线协作、可继续手改） |

## 可控性对比（核心差异）

| 维度 | Marp | slide-renderer |
|---|---|---|
| 色板/字号 | CSS 主题可精确还原 spec 色板与字号 ✅ | SPEC 常量，天然一致 ✅ |
| 组件坐标 | **无法绝对定位**，版式随 Markdown 内容流走 | 逐组件命中坐标（kicker(80,64)/title(80,104)/KPI(680,240)/进度点(800,66)）✅ |
| 进度点等自定义组件 | 需手写 HTML/CSS 塞进 md，侵入性强 | 契约字段直接支持 |
| 封面层级 | 实测 kicker 落在标题下方（层级倒置），需额外 CSS 矫正 | kicker 恒在标题上方 |
| 设计语言一致性 | 每个主题 CSS 各自为政，跨稿漂移 | 全稿共用一套常量，零漂移 |

## Marp 踩坑记录

1. **front-matter 吞页**：md 以裸 `---` 开头且未规范闭合时，首个 `---` 到下一个 `---` 之间的内容被当作 YAML 元数据，封面页整页消失。必须写规范 front matter（`marp: true`）。
2. **`--images png` 的输出名带偏**：`--output xxx.html` 会让逐页导出变成 `.001.html` 而非 PNG；逐页图片导出不要带 `--output`。
3. **`--pptx-editable` 依赖 LibreOffice**：未装 soffice 直接报错退出（code 5）；标准 `--pptx` 是图片型 PPTX，不可编辑文本。

## 结论：什么场景用哪条

- **同 spec 的全屏叙事页面 → 渲染器**：需要坐标级一致性、进度点/KPI 等组件、在线协作交付时，Marp 做不到。
- **快速起稿 / 离线交付 / Git 原生协作 → Marp**：一个 md 文件管整稿、diff 友好、11 秒出全套 PNG/PPTX，适合内容优先、版式从简的汇报和分享。
- **两者不互斥**：Marp 适合当“草稿机”快速过内容，定稿后把同 spec 页面交给渲染器精排上线。

## 后记（项目⑤）

本项目发现的渲染器路线 KPI 溢出问题（真机截图不露馅、lint 才能抓住）已在 slide-renderer v0.5 修复
（KPI 宽度自适应、右缘对齐 880）；本仓库 renderer/*.xml 已用修复版重渲染，在线稿重建为 v2：
https://my.feishu.cn/slides/BcECs9eNRlBhBMdHVOTcuuWinfd 。
“Marp 草稿 → 渲染器 JSON”的人工转换步骤也已被 [marp-to-renderer](https://github.com/shanqiu-123/marp-to-renderer) 自动化。

## 目录

- `marp/`：content.md + theme.css + 导出的 PNG/PPTX
- `renderer/`：4 个 JSON + 渲染 XML + 真机截图
- 在线稿：v1 https://my.feishu.cn/slides/CZkPslfAZlnJHddWul2ciWy7n4f / v2（修复版）https://my.feishu.cn/slides/BcECs9eNRlBhBMdHVOTcuuWinfd

## License

MIT
