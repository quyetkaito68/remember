---
title: Cache Loại Cụ Thể
description: "Cơ chế, vòng đời, giới hạn và cách vận hành của một loại cache"
tags: [cache, tag-khac]
category: developer
updated: YYYY-MM-DD
order: 1
---

# {{TÊN CACHE}}

> {{Một câu: cache này lưu gì, ở đâu, dùng khi nào.}}

## Bản chất và vị trí

```text
Ứng dụng → Cache → Nguồn dữ liệu chính
```

- **Phạm vi:** …
- **Vòng đời:** …
- **Nơi lưu vật lý:** phân biệt API contract với chi tiết triển khai của runtime/browser.
- **Cache miss / lỗi cache:** …

## Luồng đọc/ghi

```text
Read: …
Write / invalidate: …
```

## Giới hạn và trade-off

| Thuộc tính | Hành vi / giới hạn | Hệ quả |
|------------|--------------------|--------|
| Dung lượng | … | … |
| Tốc độ / I/O | … | … |
| Chia sẻ / đồng bộ | … | … |
| Persistence | … | … |

## Ví dụ

```js
// Ví dụ tối thiểu, gồm đường đọc và xử lý cache miss
```

## Lỗi và cách chẩn đoán

| Triệu chứng | Nguyên nhân | Kiểm tra / xử lý |
|-------------|-------------|-------------------|
| … | … | … |

## Checklist áp dụng

- [ ] Dữ liệu có thể tái tạo từ nguồn chính?
- [ ] Cache key có chứa đủ các chiều ảnh hưởng kết quả?
- [ ] TTL và invalidation có phù hợp mức chấp nhận dữ liệu cũ?
- [ ] Đã xử lý quota/lỗi cache và fallback chưa?
- [ ] Có nguy cơ lộ dữ liệu hoặc XSS không?

## Bài học

- …

Xem [Tổng Quan Cache](./cache-overview.md) để so sánh với các tầng cache khác.
