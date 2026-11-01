---
title: Browser HTTP Cache
description: "Cách browser cache HTTP response trên memory hoặc disk qua Cache-Control, validator và cache key"
tags: [cache, browser, http, cache-control, etag]
category: developer
updated: 2026-10-24
order: 5
---

# Browser HTTP Cache

Browser HTTP cache là cache response do trình duyệt quản lý theo HTTP semantics. Ứng dụng điều khiển chính sách qua response/request headers; không tự quản lý key/value như `localStorage`.

## Memory hay disk?

Browser có thể giữ response trong RAM, lưu trong profile trên disk hoặc bỏ cache; lựa chọn phụ thuộc browser, loại response, dung lượng và chính sách. HTTP không đảm bảo entry nằm ở vị trí vật lý cụ thể hay còn tồn tại sau restart.

```text
Request → browser cache
           ├── fresh → trả response đã cache
           ├── stale + validator → hỏi server (304 nếu chưa đổi)
           └── miss/expired → fetch response mới
```

## Header cốt lõi

| Header | Ý nghĩa |
|--------|---------|
| `Cache-Control: max-age=...` | Response fresh trong khoảng thời gian chỉ định |
| `Cache-Control: no-cache` | Có thể lưu nhưng phải revalidate trước khi dùng lại |
| `Cache-Control: no-store` | Không lưu response theo policy HTTP cache |
| `ETag` / `If-None-Match` | Validator theo entity; cho phép server trả `304 Not Modified` |
| `Last-Modified` / `If-Modified-Since` | Validator theo thời gian sửa đổi |
| `Vary` | Thêm request header được nêu vào chiều phân biệt cache |

`private` cho biết response không được shared cache lưu; `public` cho phép shared cache lưu khi các điều kiện khác cho phép. Không dùng `no-cache` với ý nghĩa “không lưu”; semantics đúng là cần kiểm tra lại trước khi tái sử dụng.

## Cấu hình thường gặp

```http
# Asset có filename fingerprint/hash
Cache-Control: public, max-age=31536000, immutable

# HTML thay đổi thường xuyên: cho lưu nhưng phải kiểm tra lại
Cache-Control: no-cache

# Response nhạy cảm
Cache-Control: no-store
```

Hash trong tên asset cho phép cache lâu: bản deploy mới có URL mới. HTML thường cần revalidate để nhận manifest/asset version mới.

## Lỗi kinh điển

| Triệu chứng | Nguyên nhân | Bài học |
|------------|-------------|---------|
| Sau deploy vẫn thấy JS/CSS cũ | HTML hoặc asset URL cache quá lâu, thiếu fingerprint | Version hóa asset và đặt policy riêng cho HTML/asset |
| User A nhận response của User B | Response riêng tư bị shared cache lưu hoặc cache key sai | Dùng `private`/`no-store` phù hợp; không cache shared response theo auth nếu chưa thiết kế an toàn |
| Server luôn nhận request dù nội dung không đổi | Không có validator hoặc `no-cache` buộc revalidation | Dùng ETag/Last-Modified; `304` giảm payload nhưng vẫn có round-trip |
| Biến thể ngôn ngữ/encoding bị dùng nhầm | Thiếu `Vary` hoặc cache key không chứa chiều biến thể | Chỉ vary theo header thực sự ảnh hưởng nội dung; tránh cache key bùng nổ |

## Debug checklist

- DevTools → Network: kiểm tra `Status`, `Size`, `from memory cache`/`from disk cache`, request/response headers.
- Thử reload thường và hard reload; hành vi DevTools có thể thay đổi cache.
- Kiểm tra response có `Cache-Control`, `ETag`, `Last-Modified`, `Vary` đúng không.
- Xác nhận HTML và asset có chiến lược version hóa khác nhau.
- Không suy ra hành vi production chỉ từ chế độ Disable cache trong DevTools.

Xem [CDN Cache](./cdn-cache.md) để phân biệt private browser cache với shared cache ở edge.
