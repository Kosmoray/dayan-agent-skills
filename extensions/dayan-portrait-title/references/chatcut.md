# ChatCut 放置、检查与安装

## 安装入口

把含 `SKILL.md` 的 `dayan-portrait-title` 目录导入 ChatCut 工作流技能界面，或放进使用 Agent Skills 的宿主技能目录。用 Codex 或 Claude Code 控制 ChatCut 时，宿主需要已连接本机 ChatCut Desktop。标题资产可单独在项目中使用，即使宿主尚未加载本 Skill。

## 操作契约

- 以 1080×1920 画布为起点。按实际构图调整 `topPx` 和 `titlePx`，默认值适合单人固定近景、上方有余量的镜头。大字用一句短判断，超过约五个全宽字符先缩字号或重新断句，再抽帧。
- 从 [参数示例](../examples/portrait-title.json) 取 `width`、`height`、`duration`、`properties`，把 [标题源](../assets/portrait-title.html) 放到 ChatCut 项目工作区后导入 HTML Motion Graphic。`duration` 是微秒，图层的 `startFrame` 与 `durationFrames` 用实际时间线帧率换算。默认 3.9 秒在 30 fps 时为 117 帧。
- 确认真人原画面轨 ID，从本机 Library 查看 Mask 能力，再给**标题图层**绑定 `mask.nodes:[{kind:"portrait",invert:true,capability:{trackId:<真人原画面轨ID>}}]`。这样文字只出现在人物轮廓外。图层绑定使用当前项目真实 ID，素材、轨道、字幕均在原项目副本或新试验时间线放置。
- 试听时先听原口播。需要落点时选有授权的轻音效，对齐词级时间点，随后看人声、整片响度与真峰。保持项目自有字幕风格与平台安全区，不因加片头而移动字幕出安全区。

## 验收

至少看标题进场、完整停留、有遮挡的一帧、退出和正文首帧。可临时切一次蒙版做对照，交片前复验启用状态。确认更换后的标题和字幕能读清，发丝边缘稳定，字幕没有被遮住，画面与音轨时长一致。人物前移导致字被吃掉时，提高或缩小标题，仍不清楚则移到普通标题条。无可用 Portrait 能力时可以用同一模板的普通叠字位置，明确交付采用的层级。

## 来源与权利

- HTML、样例、文档和流程说明由大衍千机制作，见 [MIT 许可证](../LICENSE)。模板源仅使用 HTML、CSS、JavaScript 与 ChatCut 渲染生命周期。
- [Agent Skills 规范](https://agentskills.io/specification)与 [ChatCut 官方 Agent 插件](https://chatcut.io/plugin)是目录与宿主接口参考。ChatCut 原生蒙版运行时依赖用户已有产品环境。
- 字体只按名称调用。Noto Sans SC、Noto Serif SC 的上游许可和字体下载见 [Noto CJK](https://github.com/notofonts/noto-cjk)。系统替代字体服从宿主授权。本包资产只有文本和源码，人物视频、声音和字体文件由使用者按来源授权提供。
