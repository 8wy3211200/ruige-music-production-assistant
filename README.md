# 瑞哥编曲混音助教

一个面向编曲、混音、录音、修音和音乐审美转译的开源 Skill。它会先帮你找到真正的制作问题，再给出可以在 DAW 里执行和验证的动作。

## 安装

需要 Node.js 18 或更高版本。运行一条命令，即可同时安装到 Codex、Claude Code 和 WorkBuddy：

```bash
npx --yes github:8wy3211200/ruige-music-production-assistant
```

安装器只维护一份 Skill 真源，并自动桥接到三个 Agent。安装后重启对应 Agent，可使用 `/rg`、`/瑞哥` 或直接提出编曲混音问题。

只安装到指定 Agent：

```bash
npx --yes github:8wy3211200/ruige-music-production-assistant --agent codex
npx --yes github:8wy3211200/ruige-music-production-assistant --agent claude-code
npx --yes github:8wy3211200/ruige-music-production-assistant --agent workbuddy
```

更新：

```bash
npx --yes github:8wy3211200/ruige-music-production-assistant update
```

`ruige-skill` 发布到 npm 后，同一安装器也可直接通过 `npx ruige-skill` 运行。

## 边界

该 Skill 可以解释逻辑、转译感觉、设计验证动作，但不会用文字冒充真实听审。

## 许可证

[MIT](LICENSE)
