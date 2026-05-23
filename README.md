# Anime Checklist（追番清单）

个人动漫追番管理工具 —— 搜索、记录、管理你看过的每一部番剧。

## 功能

- **发现番剧** — 通过 Bangumi API 实时搜索动漫，支持中文名/日文名检索
- **动漫已观** — 本地记录已看番剧，支持年份排序和 A-Z 拼音排序
- **观看日期** — 精确到年月日的观看时间记录
- **数据备份** — JSON 格式导入/导出，数据完全存储于本地浏览器

## 技术栈

纯静态 Web 应用（HTML/CSS/JS），使用：
- [Bangumi API](https://bangumi.github.io/api/) — 番剧数据源
- [pinyin-pro](https://github.com/zh-lx/pinyin-pro) — 中文拼音排序
- PWA（manifest.json）— 可安装到桌面

## 使用方式

直接打开 `index.html`，或部署到任意静态服务器。

Android 版本见 `android-project/`，使用 WebView 封装为 APK。
