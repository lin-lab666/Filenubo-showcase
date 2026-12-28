# 更新日志 / Changelog

## v2.5.0 · 2026-12-28

[纸沐工具箱](https://filenubo.pages.dev/zh/) · [Open Filenubo](https://filenubo.pages.dev/en/)

- 文档转换聚合为统一转换台：上传或粘贴一次，再自选 Word、PDF、Markdown、HTML、纯文本、Excel 或 JSON 输出。输入支持 MD、TXT、DOCX、HTML 和 PDF。
- 首页保留一个统一文档转换入口，旧直链继续可用；PDF 输入只提取文字层（无 OCR），PDF 输出为 A4 图片型页面。
- Unified document converter: upload or paste once, then choose Word, PDF, Markdown, HTML, TXT, Excel or JSON output. Legacy direct links remain available. PDF input is text-layer only (no OCR); PDF output is image-based A4.

### 验证范围 / Verification

| 检查 / Check | 结果 / Result |
| --- | --- |
| TypeScript · Release build | PASS |
| Vitest | 32/32 |
| Chromium · Main site | 45/45 |
| Chromium · Docs | 12/12 |
| Public HTTP checks | 54/54 |
| Sitemap URLs | 85/85 |
| Public Chrome unified conversion | PASS |

## v2.4.0 · 2026-12-26

[纸沐工具箱](https://filenubo.pages.dev/zh/) · [Open Filenubo](https://filenubo.pages.dev/en/)

- Markdown 转 Word 与 Markdown 转 PDF 现在同时接受 `.md`、`.txt` 和 `.docx`。Word 文件在浏览器本地解析，表格、标题和段落进入预览后再按要求导出。
- Word/PDF 转换页新增“粘贴文字”入口。直接粘贴普通文字或 Markdown 即可生成预览并导出 `.docx` 或 PDF；普通换行会保留，需要保留 Word 复杂表格和版式时请选择 `.docx`。
- 文案与限制已同步中英文界面；文件全程在浏览器本地处理，不上传。
- Markdown to Word and Markdown to PDF accept `.md`, `.txt` and `.docx` files. Word content is parsed locally and previewed before export.
- Word and PDF conversion pages add **Paste text** for plain text or Markdown with preserved plain-text line breaks. Choose `.docx` when complex Word tables or layout must be retained.
- Both Chinese and English interfaces state the limits and keep all file processing local.

### 验证范围 / Verification

| 检查 / Check | 结果 / Result |
| --- | --- |
| TypeScript · Release build | PASS |
| Vitest | 32/32 |
| Chromium · Main site | 45/45 |
| Chromium · Docs | 11/11 |
| Public HTTP checks | 54/54 |
| Sitemap URLs | 85/85 |
| Public Chrome conversion smoke | PASS |

## v2.3.0 · 2026-12-15

[纸沐工具箱](https://filenubo.pages.dev/zh/) · [Open Filenubo](https://filenubo.pages.dev/en/)

- 文件搬移支持自选磁盘。确认后写入并校验目标文件，再自动移除源文件。原件可能不会进入回收站，请先备份。
- 18 个文档转换入口提供独立预览和按格式下载。PDF 转 Word 只提取文字层，Word 转 PDF 输出图片型页面。
- Choose a destination across drives or on the same drive. The mover verifies the destination before removing the original. Back up first because removal can bypass the recycle bin.
- Preview and download results across 18 conversion routes. PDF to Word extracts text without OCR. Word to PDF produces image pages.

### 验证范围 / Verification

| 检查 / Check | 结果 / Result |
| --- | --- |
| TypeScript · Release build | PASS |
| Vitest | 32/32 |
| Chromium · Main site | 45/45 |
| Chromium · Docs | 10/10 |
| Public HTTP checks | 54/54 |
| Sitemap URLs | 85/85 |

公网中英文迁移测试使用浏览器隔离存储与模拟选择器。另用模拟文件句柄在 Windows 实际跨盘读写 1,200,000 字节合成数据。原生授权弹窗和手机真机未验证。

Live Chinese and English move tests used isolated browser storage and simulated pickers. A separate Windows check moved 1,200,000 synthetic bytes across real volumes with simulated handles. Native permission dialogs and physical phones were not tested.
