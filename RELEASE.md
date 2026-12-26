## v2.4.0 · 2026-12-26

[纸沐工具箱](https://filenubo.pages.dev/zh/) · [Open Filenubo](https://filenubo.pages.dev/en/)

- Markdown 转 Word 与 Markdown 转 PDF 现在同时接受 `.md`、`.txt` 和 `.docx`。Word 文件在浏览器本地解析，表格、标题和段落进入预览后再导出。
- Word/PDF 转换页新增“粘贴文字”入口。直接粘贴普通文字或 Markdown 即可在本地生成预览，并导出 `.docx` 或 PDF；普通文字的换行会保留。
- 需要保留 Word 的复杂表格、图片和版式时请选择 `.docx` 文件。PDF 导出仍为 A4 图片型页面，没有可选中文字层。
- Markdown to Word and Markdown to PDF accept `.md`, `.txt` and `.docx` files. Word content is parsed locally and previewed before export.
- Word and PDF conversion pages add **Paste text** for plain text or Markdown with preserved plain-text line breaks. Choose `.docx` when complex Word tables or layout must be retained.
- PDF exports remain image-based A4 pages without a selectable text layer.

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

公网转换烟测实际生成 9,911 字节 DOCX 和 15,881 字节、1 页 A4 PDF；移动端无横向溢出。PWA 套件存在基线版本断言 `v2-4` 与当前 `v2-5` 不一致，该单项未通过且本轮未修改 PWA 或放宽断言。

The public conversion smoke generated a 9,911-byte DOCX and a 15,881-byte one-page A4 PDF with no mobile overflow. One pre-existing PWA test still expects `v2-4` while the baseline Service Worker is `v2-5`; it remains failed and no PWA code or assertion was changed in this release.
