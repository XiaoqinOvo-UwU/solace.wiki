# 发布流程（维护者）

1. **升版本号**：`CMakeLists.txt` 的 `project(Solace VERSION ...)` 与 `installer/setup.iss` 的 `MyAppVersion`。
2. **更新 `CHANGELOG.md`**（首页「更新公告」卡读取最上面那条）。
3. 重新编译 → `windeployqt` 部署到 `dist` → `ISCC installer/setup.iss` 生成 `installer/setup.exe`。
4. **打 zip**：`solace-x.y.z-setup.zip`（内含 `setup.exe`）；生成 `SHA256SUMS.txt`：
   ```
   <sha256>  solace-x.y.z-setup.zip
   ```
5. 提交 + 打 tag `vX.Y.Z` + push。
6. 建 **GitHub Release**，上传两个附件：**zip** 和 **SHA256SUMS.txt**，正文用发布说明。

## 更新源与回退（v4.6.3+）

- **检测**：`api.github.com/.../releases/latest` → 失败时依次回退到 `gh-proxy.com` / `ghproxy.net` 代理的**同一 API**。（外国节点直连 GitHub API 常见 **403 限流**。）
- **下载**：官方直链 + 5 个镜像**一起测速**，选**最快**源下载；失败按候选顺序重试。
- **校验值**：优先用 release JSON 的 digest；否则取 `SHA256SUMS.txt`，raw 源失败也走镜像回退。
- **实测（🇯🇵 日本节点，v4.6.3）**：官方 API **403** → 镜像 **200 / tag=v4.6.3**；下载官方 5.28、镜像 6.36 MB/s；SHA-256 一致 → 检测 / 下载 / 校验**均正常**。

## 更新器约定（重要）

- 更新器从 `releases/latest` 取 **`.zip` 资产**，校验 SHA256：优先用 GitHub 返回的 digest，回退到 `SHA256SUMS.txt` 里**资产文件名对应**的那一行。
- 安装包内的 exe 命名为通用 **`setup.exe`**，这样**改名前的旧客户端**也能识别并升级。
- 数据目录保持 `%APPDATA%\XiaoQin\XiaoQinTools` 不变，避免老用户丢配置 / 记忆。
