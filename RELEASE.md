## v2.5.0 · 2026-12-28

[纸沐工具箱](https://filenubo.pages.dev/zh/) · [Open Filenubo](https://filenubo.pages.dev/en/)

- 文档转换聚合为统一转换台：上传或粘贴一次，再自由选择 Word、PDF、Markdown、HTML、纯文本、Excel 或 JSON 输出。输入支持 `.md`、`.txt`、`.docx`、`.html` 和 `.pdf`。
- 首页 18 个转换快捷入口合并为一个统一入口，旧格式直链继续可用；原有 20 项工具保持不变。
- PDF 输入只提取文字层（无 OCR）；PDF 输出为 A4 图片型页面，没有可选中文字层。Service Worker 缓存更新至 `v2-6`，自动刷新旧缓存。
- Unified document converter: upload or paste once, then choose Word, PDF, Markdown, HTML, TXT, Excel or JSON. Inputs include `.md`, `.txt`, `.docx`, `.html` and `.pdf`.
- One homepage entry replaces the old conversion shortcuts while legacy direct links keep working. All 20 utilities remain.
- PDF input is text-layer only (no OCR); PDF output is image-based A4 without selectable text. Service Worker cache is `v2-6`.

### 验证范围 / Verification

| 检查 / Check | 结果 / Result |
| --- | --- |
| TypeScript · Release build | PASS |
| Vitest | 32/32 |
| Chromium · Main site | 45/45 |
| Chromium · Docs | 12/12 |
| Public HTTP checks | 54/54 |
| Sitemap URLs | 85/85 |
| Public Chrome unified conversion | PASS · DOCX 14,762 B · PDF 34,607 B · 1 page A4 |

构建与本地浏览器回归在 `ai-server` 上执行。公网站点每页恰好 1 个 Cloudflare Analytics Beacon，广告、Google Analytics 与 GTM 保持关闭；统一转换页移动端 390px 无横向溢出、无 CSP 违规。PWA Playwright 套件本轮未重跑。

Build and local browser regressions ran on `ai-server`. Each public page serves exactly one Cloudflare Analytics beacon; ads, Google Analytics and GTM remain off. The unified converter has no horizontal overflow at 390px and no CSP violations. The PWA Playwright suite was not rerun for this release.
