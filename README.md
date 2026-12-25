# DSH Plugin Index（DeepSeek Harness 个人插件索引源）

统一维护的 DeepSeek Harness 自定义插件市场索引源，方便通过一个索引地址一键安装、更新与管理后续扩展插件。

## 索引源地址

```text
https://jolin1314joker.github.io/dsh-plugin-index/index.json
```

## 收录插件一览

| 插件名 | 显示名称 | 当前版本 | 简介 | GitHub 仓库 |
| :--- | :--- | :--- | :--- | :--- |
| `dsh-niubash` | DSH Niubash（极速原生 Bash） | `0.3.2` | 开箱即用的 Windows 原生 Bash 插件：随包内置 Niubash v1.5.8、`rg`、`fd`、`jq`，保留 Git Bash 备选，统一 POSIX 路径方言。 | https://github.com/jolin1314joker/dsh-niubash |
| `dsh-re-skills` | DSH Reverse Skills（逆向技能与知识库） | `0.1.2` | IG5 协同前置逆向分诊技能（`re-triage`）、双层实战速查卡与 29 份案例库，随包内置 Detect It Easy、wx-dbg/wx-unicorn、EfiGuard/调试器插件与 Frida 脚本，零侵入 IG5。 | https://github.com/jolin1314joker/dsh-re-skills |

## 在 DeepSeek Harness 中一键安装

1. 打开 DeepSeek Harness，进入 **「插件」** → 点击「实验性插件」旁的 **「更多」** → 启用 **「自定义插件市场」**。
2. 进入 **「发现 → 添加索引源」**，填入上方索引地址：
   ```text
   https://jolin1314joker.github.io/dsh-plugin-index/index.json
   ```
3. 刷新后即可看到本索引源收录的所有插件，选择需要的插件核对仓库来源后点击安装。
4. 安装完成后**完全重启 DSH**，插件会自动完成本地初始化。

## 维护说明（添加 / 更新 / 归档插件）

所有插件索引条目均维护在 [`docs/index.json`](./docs/index.json) 中（通过 GitHub Pages 从 `main` 分支 `/docs` 目录发布）：

- **新增插件**：在 `plugins` 数组中追加一条新记录，包含 `name`、`title`、`description`、`author`、`homepage`、`repository.url`、`icon` 与 `versions`（`source.type: "git"`，精确指向发布 commit SHA）。
- **更新版本**：在对应插件的 `versions` 数组**头部**插入新版本对象（保留旧版本以便追溯）。
- **归档 / 下架插件**：从 `plugins` 数组中移除对应条目（或保留仓库地址并在本文表中标注已归档），提交并推送至 `main` 后 GitHub Pages 会自动更新。

## 许可协议

本索引仓库采用 [MIT License](./LICENSE)；各收录插件及其随包组件遵循各自仓库内的许可协议。
