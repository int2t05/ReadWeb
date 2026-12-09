# ReadWeb

[English](README.md) | 简体中文

[![Verify](https://github.com/int2t05/ReadWeb/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/int2t05/ReadWeb/actions/workflows/verify.yml)
[![Latest release](https://img.shields.io/github/v/release/int2t05/ReadWeb?display_name=tag)](https://github.com/int2t05/ReadWeb/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

面向普通网页与在线 Markdown 文档的轻量级 Android 阅读器。普通网页保留原始布局；在线 Markdown 由内置 `markdown-it` 阅读器统一排版渲染。

**当前版本：1.0.0**。已签名并混淆压缩的发布版 APK 可在 API 36 模拟器上构建并启动，对应 Git Tag 会附带 SHA-256 校验和发布。

## 特性

- **多标签 WebView 浏览**：最多保留 10 个标签页，同时将常驻 WebView 数量限制为 2 个以控制内存占用。
- **在线 Markdown 沉浸阅读**：自动识别 `.md` / `.markdown` 链接（也支持手动为无后缀 URL 切换 Markdown 渲染）。
- **本地书签与阅读辅助**：本地保存最多 100 条书签，左侧工具栏提供 Markdown 大纲跳转、持久字号调节与阅读进度显示。
- **离线内置渲染器**：内置打包 `markdown-it` 与样式，不依赖运行时 CDN；限制 2 MiB UTF-8 文本、禁用原始 HTML 并拦截不安全链接协议。

## 构建与测试

环境要求：JDK 17、Android SDK Platform 36 & Build Tools 36.0.0（仅修改内置渲染器时需要 Node.js 20+）。

```powershell
# Windows
.\gradlew.bat testDebugUnitTest lintDebug assembleDebug
```

```sh
# macOS / Linux
./gradlew testDebugUnitTest lintDebug assembleDebug
```

## 文档与许可

- [文档索引](docs/README.md) · [更新日志](CHANGELOG.md) · [安全策略](SECURITY.md)
- 源码采用 [MIT License](LICENSE) 开源；内置第三方组件许可见 [THIRD-PARTY-NOTICES.txt](app/src/main/assets/THIRD-PARTY-NOTICES.txt)。
