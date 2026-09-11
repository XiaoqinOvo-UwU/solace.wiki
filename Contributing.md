# 贡献指南

## 分支与 PR

- 主干 `main` **受保护**：不能直接 push，必须走 PR。
- 每个功能 / 修复开一条分支：`feature/xxx`、`fix/xxx`。
- 流程：

```bash
git checkout -b feature/xxx
# ... 改代码 ...
git add -A && git commit -m "feat: ..."
git push origin feature/xxx
# 网页开 PR → 等 main 上 review approve → 合并
```

## 提交信息

- 简洁说清"做了什么"，建议前缀：`feat:` / `fix:` / `docs:` / `chore:` / `refactor:`。
- 关联任务用 `Closes #<issue>`，PR 合并后会自动关闭该 issue。

## 代码规范

- 详见仓库根目录 **[AGENTS.md](https://github.com/XiaoqinOvo-UwU/solace/blob/main/AGENTS.md)**。
- QML：8px 网格、可复用组件、**禁 emoji 图标**、深色主题 token、`Qt.rgba()` 用 `X/255` 小数。
- C++：Qt 6 风格、服务分层、别在 UI 线程做重活。

## ⚠️ 提交身份

提交务必使用**你 GitHub 账号的 noreply 邮箱**：

```
<你的数字ID>+<你的用户名>@users.noreply.github.com
```

用错邮箱（旧用户名 / 系统默认 `用户@机器名`）会导致**贡献图不亮**。
