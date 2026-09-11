# 构建与运行

## 依赖

- **Qt 6**：Core, Gui, Quick, Qml, Widgets, Network, Svg, QuickControls2, Concurrent
- **CMake** ≥ 3.21、**Ninja**
- C++17 编译器（Windows 推荐 **MSYS2 / MinGW-w64**）
- 打包：**Inno Setup 6**

## 编译

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="<你的 Qt 路径>"
cmake --build build
```

产物：`build/Solace.exe`

## 打包（可选）

```powershell
windeployqt --release --qmldir qml --dir dist build/Solace.exe
# 再用 Inno Setup 编译 installer/setup.iss 生成安装包
```

> QML 通过 qrc 资源嵌入 exe；新增 QML 文件记得登记到 `resources/resources.qrc`，新增组件还要加到 `qml/Components/qmldir`。
