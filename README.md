# <img src="assets/logo.svg" width="36" alt=""> 纸沐工具箱 · Filenubo

[打开中文版](https://filenubo.pages.dev/zh/) · [English](README.en.md) · [版本日志](CHANGELOG.md)

在浏览器中转换文档、整理 PDF 和处理图片。无需注册，免费使用，输出不加水印。文件内容留在本机。网站使用 Cloudflare Web Analytics 统计访问与性能，详见[隐私政策](https://filenubo.pages.dev/zh/privacy/)。

![首页和文档转换入口](assets/home-zh-desktop.png)

## 从任务开始

| 要做的事 | 操作与限制 |
| --- | --- |
| [文档转换](https://filenubo.pages.dev/zh/markdown-studio/?mode=convert) | 上传 MD、TXT、DOCX、HTML 或 PDF，或粘贴文字，再自选 Word、PDF、Markdown、HTML、TXT、Excel、JSON 输出。 |
| [迁移文件](https://filenubo.pages.dev/zh/#file-move) | 在桌面 Chrome 或 Edge 展开“文件搬移”，选择一个文件，授权其直接所在目录，再选目标文件夹。支持同盘和跨盘。 |
| [PDF 转 Word](https://filenubo.pages.dev/zh/markdown-studio/?mode=pdf-to-docx) | 选择有文字层的 PDF，检查预览，点击“生成并下载”。无 OCR，不能复原图片、复杂表格和多栏布局。 |
| [Word 转 PDF](https://filenubo.pages.dev/zh/markdown-studio/?mode=docx-to-pdf) | 选择 DOCX，调整页边距，导出 A4 图片型 PDF。文字无法选中，请保留原稿。 |
| [粘贴文字转 Word / PDF](https://filenubo.pages.dev/zh/markdown-studio/?mode=md-to-docx) | 直接粘贴普通文字或 Markdown，也可以选择 `.docx` 作为来源，检查预览后导出 Word 或 PDF。普通换行会保留；复杂 Word 表格和版式请上传 `.docx`。 |
| [文档工坊](https://filenubo.pages.dev/zh/markdown-studio/) | 编辑 Markdown，预览公式、流程图和思维导图。导出 Word、HTML、JSON 或 Excel 表格。草稿仅保存在当前浏览器，请定期备份。 |
| [压缩 PDF](https://filenubo.pages.dev/zh/tools/compress-pdf/) | 先尝试结构优化。图像型压缩可能失去文字层。检查体积与清晰度后再使用。 |
| [处理报名照片](https://filenubo.pages.dev/zh/tools/id-photo-bg/) | 使用颜色匹配换底，修正边缘，再调整尺寸、目标体积或 A4 拼版。复杂背景可能处理不完整。 |

**迁移前请备份重要文件。** 确认后，工具在目标文件夹内创建独立子目录，分块写入并逐字节验证，再永久移除原件，可能绕过回收站。仅迁移文件内容，无法保证保留权限和附加元数据。过程中请勿修改文件、拔出设备或关闭页面。出错后检查两处目录。不要迁移程序、系统文件或正在同步的文件。

![文件搬移操作区](assets/file-move.png)
![PDF 转 Word 的预览和下载](assets/pdf-word.png)
![粘贴文字转 Word](assets/paste-word.png)

## 技术与验证

Astro 静态页面部署在 Cloudflare Pages。React 与 TypeScript 提供交互，Web Worker 执行部分耗时任务。PDF.js 读取 PDF，pdf-lib 生成文件。文档工坊使用 CodeMirror、KaTeX、Mermaid 和 Markmap。文件搬移使用浏览器授权的 File System Access API。

首页提供 20 项常用工具、1 个统一文档转换入口和文件搬移；旧的格式直链继续可用。可通过[操作指南](https://filenubo.pages.dev/zh/guides/)了解更多。此处展示产品与使用方法，应用源码保持私有。

[本版测试与已知限制](CHANGELOG.md) · [English](README.en.md)
