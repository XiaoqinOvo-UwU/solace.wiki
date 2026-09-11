# 架构

## 目录结构

- `src/Core/` — `AppCore`：应用核心、单实例守卫、通知音
- `src/Services/` — 业务服务（见下）
- `qml/` — 界面：`Main.qml`、`Pages/`、`Components/`
- `resources/` — 图标与 `resources.qrc`
- `installer/` — Inno Setup 打包脚本

## 主要服务

| 服务 | 职责 |
|---|---|
| `AiService` | 大模型对话、系统提示词、记忆、日报与建议、世界书注入 |
| `ContactService` | 多联系人、结构化角色卡（人设 / 场景 / 示例对话 / 开场白） |
| `Memory*` | 分层记忆（事实 / 事件 / 摘要）、重要度打分、冲突消解 |
| `ConfigService` | 配置与 API Key（DPAPI 加密存储） |
| `NetworkService` / `ProxyService` | 网络请求与代理探测 |
| `UpdateService` | 自动更新：检查 / 下载 / SHA256 校验 / 静默安装 |
| `ProactiveScore` / `DoNotDisturbManager` | 主动聊天决策与免打扰 |
| `SystemService` / `AppAnalyzer` / `ActivityMemory` | 桌面活动统计（使用时长、活跃应用等） |

## 数据流（简）

```
用户输入
  → AiService 组装上下文（角色卡 + 记忆检索 + 桌面状态 + 世界书）
  → 调用模型
  → 回复揭示到界面，同时写回记忆 / 更新关系状态
```
