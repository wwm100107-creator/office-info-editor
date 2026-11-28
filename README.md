# UyOffice Info — Browser-Based OOXML Metadata Editor

[![License: MIT](https://img.shields.io/badge/License-MIT-2563eb?style=flat-square)](LICENSE)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://office-info-editor.vercel.app)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-f7df1e?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Vite](https://img.shields.io/badge/Vite-8.x-646cff?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Last Commit](https://img.shields.io/github/last-commit/wwm100107-creator/office-info-editor?style=flat-square&color=0f766e)](https://github.com/wwm100107-creator/office-info-editor/commits/main)

> **English Summary:** **UyOffice Info** is a privacy-first, 100% client-side web application for inspecting and editing Microsoft Office **File > Info** metadata and custom OOXML properties across `.docx`, `.pptx`, and `.xlsx` files (including macro and template variants). Built with Vite and JSZip, it rewrites only targeted XML properties directly in the browser without uploading files to any server, while supporting batch editing across multiple documents, one-click personal metadata scrubbing, and ZIP export. Try the live app at [office-info-editor.vercel.app](https://office-info-editor.vercel.app).

---

# UyOffice Info

Công cụ web của **Uy** giúp sửa thông tin **File → Info** của file Word, PowerPoint, Excel (`.docx`, `.pptx`, `.xlsx`, kèm `.docm`, `.dotx`, `.pptm`, `.ppsx`, `.xlsm`...).

**File được xử lý 100% trên trình duyệt**, không tải lên server nào.

## Sửa được những gì

| Nhóm | Thông tin |
|---|---|
| Thuộc tính | Tiêu đề, Chủ đề, Thẻ (Tags), Thể loại, Trạng thái, Chú thích, Công ty, Hyperlink base, Mẫu (Template) |
| Người liên quan | Tác giả, Người sửa cuối, Quản lý |
| Ngày tháng | Ngày tạo, Sửa lần cuối, In lần cuối, Tổng thời gian chỉnh sửa |
| Thống kê | Số trang/slide/từ/ký tự/dòng/đoạn... |
| Nâng cao | Số lần sửa (Revision), Ứng dụng, Phiên bản, Ngôn ngữ... |
| Tùy chỉnh | Thêm / sửa / xóa Custom properties (văn bản, số, ngày, có/không) |

Ngoài ra còn có:

- Mở nhiều file cùng lúc, nút **Áp dụng cho tất cả file**, tải tất cả về dưới dạng `.zip`
- Nút **Xóa thông tin cá nhân**: xóa Tác giả, Người sửa cuối, Công ty, Quản lý, Ngày in

Tool chỉ ghi lại những trường bạn đã sửa, nội dung tài liệu được giữ nguyên.

> Lưu ý: nếu sau đó bạn mở file bằng Office rồi **lưu lại**, Office sẽ tự cập nhật *Sửa lần cuối*, *Người sửa cuối*, số trang/từ...

## Chạy trên máy

```bash
npm install
npm run dev
```

Build: `npm run build` (output nằm trong `dist/`). Dự án dùng Vite + [JSZip](https://stuk.github.io/jszip/).
