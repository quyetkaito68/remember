---
title: CDN Cache
description: "Cache ở CDN/Cloudflare: cache key, TTL, purge, cache riêng tư và cách debug"
tags: [cache, cdn, cloudflare, http, edge]
category: developer
updated: 2026-10-24
order: 6
---

# CDN Cache

CDN cache lưu response tại các edge location để giảm latency và tải origin. Đây là **shared cache** giữa các request/người dùng phù hợp với cache key; cấu hình sai có thể trả nhầm nội dung hoặc làm dữ liệu cũ lan rộng.

## Request flow

```text
Client → Edge cache
           ├── HIT  → trả response tại edge
           └── MISS → Origin → lưu theo policy → trả client
```

Không phải mọi response đều tự được cache. Quyết định phụ thuộc cấu hình CDN, method/status, header, cache key và rule cho URL; cấu hình Cloudflare có thể ghi đè hoặc thay đổi policy mặc định.

## Cache key và TTL

Cache key thường bắt đầu từ host + path và có thể gồm query string hoặc các chiều khác theo cấu hình. Chỉ bỏ query/header khỏi key khi chắc chắn chúng không làm thay đổi response.

| Nội dung | Hướng dùng |
|----------|------------|
| Asset tĩnh có fingerprint | Cache lâu; URL mới khi nội dung đổi |
| HTML công khai | TTL phù hợp và quy trình purge/version rõ |
| API công khai ổn định | Chỉ cache sau khi xác định key, auth và biến thể |
| Response theo user/cookie | Không cache shared mặc định; cần policy tách biệt có chủ đích |

`stale-while-revalidate` có thể phục vụ bản cũ trong khi refresh; đây là trade-off độ mới so với latency. Purge giúp xóa cache nhưng không thay thế thiết kế URL/versioning và có thể mất thời gian lan truyền.

## Lỗi phổ biến

| Triệu chứng | Nguyên nhân | Xử lý |
|------------|-------------|-------|
| Nội dung cũ sau publish | TTL dài, purge thiếu URL/zone, hoặc asset dùng URL không version | Fingerprint asset; kiểm tra trạng thái purge và headers tại edge |
| Rò dữ liệu giữa users | Cache key không phân biệt auth/cookie/tenant | Bypass shared cache cho response riêng tư hoặc thiết kế key/authorization đầy đủ |
| Cache hit thấp | Query string biến thiên, cookie/header làm bypass, URL không ổn định | Kiểm tra cache analytics/key; chuẩn hóa URL có chủ đích |
| Cache không purge được như kỳ vọng | Purge sai zone/key hoặc nhiều tầng cache | Theo dõi edge → origin và browser; purge đúng scope, dùng versioned URL |
| Origin bị quá tải sau purge | Purge quá rộng gây cold cache đồng loạt | Purge theo URL/tag, làm nóng cache có giới hạn, bảo vệ origin trước tải đột biến |

## Debug checklist

1. Xem response headers tại client: `Age`, `Cache-Control`, vendor cache status như `CF-Cache-Status`.
2. So sánh response từ edge và origin; dùng request ID/log để xác định tầng tạo response.
3. Kiểm tra key gồm host/path/query và các biến thể thật sự có ảnh hưởng nội dung.
4. Kiểm tra auth/cookie và rule bypass; không dùng response riêng tư để thử cache công khai.
5. Sau publish, kiểm tra cả URL cũ lẫn URL mới và xác nhận purge/versioning.

Xem [Browser HTTP Cache](./browser-http-cache.md) để biết vì sao purge CDN không nhất thiết xóa bản đã lưu trong browser.
