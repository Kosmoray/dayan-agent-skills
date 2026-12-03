# 人物后景标题 · Portrait Title for ChatCut

让短标题从人物身后出现，把脸和字幕留给口播。标题的内容、颜色、位置和进出场都可编辑。适合上方有空间、主体轮廓稳定的竖屏单人口播。

Put an editable title behind the speaker in a vertical video. Requires ChatCut Desktop with HTML Motion Graphics and Portrait track masking. The mask runs in ChatCut.

![合成底片的标题进场、字幕叠放和标题退出](examples/synthetic-frames.jpg)

三张图来自合成底片的实际导出。用自己的授权素材，在面部、发丝和手势附近复查原生蒙版。

1. 解压 [独立技能包](https://github.com/Kosmoray/dayan-agent-skills/releases/download/portrait-title-v1.0.0/dayan-portrait-title.zip)。把整个 `dayan-portrait-title` 目录放入宿主的技能目录。Codex 项目级入口为 `.agents/skills/`，Claude Code 项目级入口为 `.claude/skills/`。
2. 把 [HTML 标题](assets/portrait-title.html) 导入 ChatCut 独立图形轨，用 [示例参数](examples/portrait-title.json) 试一次。只想手工剪辑时可直接导入 HTML。
3. 按 [操作与验收](references/chatcut.md) 对标题轨启用反向 Portrait 蒙版，然后看标题进场、发丝遮挡和退出。标题被吃掉时，先移高或缩小。

[MIT](LICENSE) · [技能入口](SKILL.md) · [素材与许可记录](SANITIZATION.md) · [提交复现反馈](https://github.com/Kosmoray/dayan-agent-skills/issues)
