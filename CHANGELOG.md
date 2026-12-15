# 更新日志 / Changelog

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
