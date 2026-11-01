# Templates — Viết Markdown Chuẩn Cho REMEMBER

Bộ template này giúp **human** và **AI agent** viết markdown đồng nhất cấu trúc, đúng frontmatter, đúng quy ước của project.

## Cách dùng

1. Copy template phù hợp vào thư mục `docs/<category>/`
2. Đổi tên file `.template.md` → `<tên-bài>.md`
3. Điền nội dung theo hướng dẫn trong `<!-- AI: … -->`
4. Xoá các comment hướng dẫn sau khi hoàn thành

## Danh sách template

| Template | Dùng cho | Ví dụ trong project |
|----------|----------|---------------------|
| `tutorial-guide.template.md` | Hướng dẫn từng bước | Git guide, Windows maintenance, Network basics |
| `topic-overview.template.md` | Tổng quan chủ đề, kiến trúc | AI Coding Ecosystem Handbook |
| `technical-reference.template.md` | Vấn đề kỹ thuật, chẩn đoán, fix lỗi | MySQL collation, error troubleshooting |
| `script-documentation.template.md` | Script, công cụ, file config | Backup/restore database, clean-temp, organize-file |

## Quy tắc chung

### Frontmatter — tất cả file markdown

```yaml
---
title: Tiêu đề                  # BẮT BUỘC — NGẮN GỌN, tối đa 5 từ
description: Mô tả 1-2 câu       # BẮT BUỘC — SEO & search
tags: [tag1, tag2]                  # BẮT BUỘC — YAML array, lowercase
category: 'tên-thư-mục'            # KHUYẾN NGHỊ — tên folder chứa file
updated: YYYY-MM-DD                # BẮT BUỘC — ngày viết/sửa
order: 1                           # TÙY CHỌN — vị trí sidebar (mặc định 999)
---
```

> **QUY TẮC `title`:** tối đa **5 từ** (hiển thị trực tiếp ở sidebar & nav). `generate-toc.js` sẽ cảnh báo khi title dài hơn 5 từ. Dùng tiêu đề ngắn, đủ ý; đưa chi tiết vào `description`.

### Nội dung

- Viết tiếng Việt **có dấu**
- Code block **luôn** có language identifier: ` ```bash`, ` ```sql`, ` ```powershell`
- Heading hierarchy: `#` → `##` → `###` (không nhảy cấp, không skip)
- Dùng `---` giữa các section lớn
- Dùng `<!-- comment -->` để chứa hướng dẫn cho AI agent (xoá khi hoàn thành)
- ASCII diagram dùng ```text
- Table format: `| header | header |` + `|--------|--------|`
- Làm nổi bật có chọn lọc: `**bold**` cho ý chính, `<mark>...</mark>` cho kết luận; có thể dùng `<span class="text-critical">...</span>`, `text-warning`, `text-success`, `text-info` khi màu semantic thực sự giúp phân loại
- Không dùng inline style hoặc tô màu đoạn dài; nội dung phải vẫn rõ nghĩa khi không có màu

### Đặt tên file

- `kebab-case.md` (viết thường, gạch ngang)
- Dùng tiếng Anh hoặc tiếng Việt không dấu
- Ví dụ: `collation-charset.md`, `xu-ly-collation-mix.md`, `github-page.md`
