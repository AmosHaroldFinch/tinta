# Tinta（个人精简版）

Windows 原生 Markdown 阅读与编辑工具。

## 核心功能

- 打开、阅读 Markdown 文件。
- 编辑 Markdown 文件并实时预览。
- 保存文件及处理未保存修改。
- 支持简体中文界面。

## 使用

- 将 Markdown 文件拖入窗口打开。
- 使用 Ctrl+O 打开文件。
- 使用 Ctrl+S 保存编辑内容。
- 使用窗口内的阅读/编辑切换功能。

## 本地构建

构建环境：Windows、Visual Studio 2022（C++ 桌面开发工具）及 CMake 3.22 或更高版本。

```powershell
cmake -S . -B build -A x64
cmake --build build --config Release --target tinta
```

生成文件：`build\\Release\\tinta.exe`。

## 许可

本项目沿用原仓库的 MIT License。
