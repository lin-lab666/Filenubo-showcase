# Filenubo / 纸沐工具箱

**Private, in-browser file tools. Your files never leave your device.**

[Live site](https://filenubo.pages.dev) · [中文](#中文) · [English](#english)

![Filenubo home](assets/home-zh-desktop.png)

---

## 中文

### 它是什么

Filenubo 是一组完全在浏览器本地运行的文件工具：PDF 压缩、证件照换底色、Markdown 文档工作室。所有处理都在你的设备上完成，文件不上传服务器。

### 核心功能

- **PDF 压缩**：在浏览器内重采样与重编码，压缩前后可直接对比体积与清晰度。
- **证件照换底色**：本地抠图换背景，支持常见证件照底色，可离线使用。
- **Markdown 文档工作室**：Markdown 编辑、预览、导出 Word / PDF，支持公式与表格。
- **PWA**：可安装到桌面，断网后仍可打开已缓存工具。
- **中英双语**：完整 `/zh/` 与 `/en/` 两套页面。

### 隐私设计

- 文件处理不经过任何后端接口。
- 页面配置了严格 CSP，仅允许必要的同源与 Cloudflare 分析资源。
- 不要求注册，不收集文件内容。

### 技术架构

```text
Astro 静态站点（88 个 HTML 页面，双语）
        │
        ├── React 交互组件（PDF / 图像 / 文档工作室）
        ├── Web Worker（重计算不阻塞主线程）
        ├── 浏览器本地 API（Canvas / File / Blob / IndexedDB）
        └── PWA Service Worker（离线缓存）
        ▼
Cloudflare Pages 静态托管
```

### 真实验收数据

| 项目 | 结果 |
| --- | --- |
| 单元测试 | 32 / 32 通过 |
| 浏览器端到端测试 | 43 / 43 通过 |
| PWA 测试 | 1 / 1 通过 |
| 公开路由检查 | 54 条路由通过 |
| Sitemap | 85 条 URL 通过 |
| 结构化数据 | 54 / 54 页通过 |
| Lighthouse 中文首页（移动） | 96 / 100 / 100 / 100 |
| Lighthouse 英文首页（移动） | 95 / 100 / 100 / 100 |
| Lighthouse PDF 压缩（移动） | 100 / 100 / 100 / 100 |

Lighthouse 为本地 Chrome 移动仿真，不是真实设备或公网测量。

### 说明

本站为独立个人项目。工具结果取决于源文件与浏览器实现，重要文件请保留原始副本。

---

## English

### What it is

Filenubo is a set of file tools that run entirely in your browser: PDF compression, ID-photo background replacement, and a Markdown document studio. Nothing is uploaded to a server.

### Features

- **PDF compression** — resample and re-encode locally, with a before/after size and quality comparison.
- **ID photo background** — replace the background on-device; works offline.
- **Markdown studio** — edit, preview, and export to Word or PDF, including formulas and tables.
- **PWA** — installable and usable offline for cached tools.
- **Bilingual** — complete Chinese and English page sets.

### Privacy

- No backend receives your files.
- Strict CSP limits scripts to same-origin and the Cloudflare analytics beacon.
- No account required; file contents are not collected.

### Architecture

```text
Astro static site (88 HTML pages, bilingual)
        │
        ├── React components (PDF / image / document studio)
        ├── Web Workers (heavy work off the main thread)
        ├── Browser APIs (Canvas / File / Blob / IndexedDB)
        └── PWA service worker (offline cache)
        ▼
Cloudflare Pages static hosting
```

### Acceptance

| Item | Result |
| --- | --- |
| Unit tests | 32 / 32 passing |
| Browser end-to-end tests | 43 / 43 passing |
| PWA test | 1 / 1 passing |
| Public routes | 54 routes verified |
| Sitemap | 85 URLs verified |
| Structured data | 54 / 54 pages |
| Lighthouse zh home (mobile) | 96 / 100 / 100 / 100 |
| Lighthouse en home (mobile) | 95 / 100 / 100 / 100 |
| Lighthouse PDF compression (mobile) | 100 / 100 / 100 / 100 |

Lighthouse runs used local Chrome mobile emulation, not a real device or public-network measurement.

### Links

- Live: https://filenubo.pages.dev
- Chinese: https://filenubo.pages.dev/zh/
- Markdown studio: https://filenubo.pages.dev/zh/markdown-studio/
- PDF compression: https://filenubo.pages.dev/zh/tools/compress-pdf/

---

Independent personal project. Results depend on the source file and browser implementation; keep the original copy of important files.
