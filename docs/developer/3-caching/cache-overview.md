---
title: Tổng Quan Cache
description: "Tổng quan cache trên browser, CDN và backend; cách chọn nơi lưu, chiến lược cập nhật và lỗi thường gặp"
tags: [cache, browser, cdn, redis, backend]
category: developer
updated: 2026-10-24
order: 1
---

# Tổng Quan Cache

Cache giữ bản sao dữ liệu ở nơi đọc nhanh hơn để giảm độ trễ và tải lên hệ thống gốc. Đổi lại, ứng dụng phải chấp nhận dữ liệu có thể cũ và tự quản lý thời điểm hết hạn.

<mark>Cache là bản sao để tăng tốc, không phải nguồn dữ liệu chính.</mark>

## “Origin” có hai nghĩa

Từ **origin** trong tài liệu này tùy ngữ cảnh có thể chỉ một trong hai khái niệm:

| Ngữ cảnh | Nghĩa | Ví dụ |
|----------|-------|-------|
| Browser/Web Storage | **Web origin**: bộ ba `scheme + host + port`; dùng để phân vùng `localStorage`, `sessionStorage` và `IndexedDB` | `https://app.example.com` |
| CDN/backend | **Origin server**: máy chủ nguồn CDN gọi đến khi cache miss; thường là backend hoặc web server | CDN → `api.example.com` |

Web origin không chỉ là tên miền:

```text
https://app.example.com       ≠ http://app.example.com
https://app.example.com       ≠ https://admin.example.com
https://app.example.com       ≠ https://app.example.com:8443
https://app.example.com/a     = https://app.example.com/b  (cùng origin)
```

Khác scheme, hostname hoặc port thì là web origin khác; khác path thì vẫn cùng origin. Vì vậy `localStorage` của `app.example.com` không tự chia sẻ với `admin.example.com`, dù hai host cùng domain gốc.

<span class="text-info">Web origin quyết định vùng lưu trữ của browser; origin server là máy chủ CDN gọi đến khi cache miss.</span>

## Cache nằm ở đâu?

```text
Browser
├── Web Storage / IndexedDB   → dữ liệu do ứng dụng quản lý
└── HTTP memory/disk cache    → response HTTP theo cache header
          │
          ▼
CDN / Cloudflare edge cache   → response dùng chung gần người dùng
          │ cache miss
          ▼
Backend
├── Service memory            → chỉ trong một process/instance
├── Redis                     → cache dùng chung giữa nhiều instance
└── Database / origin server  → nguồn dữ liệu chính
```

Trong sơ đồ, `origin server` là máy chủ nguồn của CDN; database là nguồn dữ liệu chính của ứng dụng. Cache ở mỗi tầng giải quyết mục đích và có phạm vi khác nhau. Một response có thể được cache ở nhiều tầng; cần xác định rõ tầng nào được phép lưu dữ liệu nào.

## Các loại cache

| Loại | Phạm vi / vòng đời | Phù hợp | Trade-off chính |
|------|--------------------|---------|-----------------|
| `localStorage` | Theo origin, tồn tại qua lần đóng/mở browser cho đến khi bị xóa | Tùy chọn UI, dữ liệu nhỏ không nhạy cảm | Đồng bộ, giới hạn dung lượng, dữ liệu lưu dạng chuỗi; không dùng cho secret |
| `sessionStorage` | Theo origin và tab; thường mất khi tab đóng | Trạng thái tạm theo phiên/tab | Không chia sẻ giữa các tab; không phải kho lưu bí mật |
| `IndexedDB` | Theo origin, lưu dữ liệu có cấu trúc bất đồng bộ và dung lượng lớn hơn Web Storage | Offline, dữ liệu dạng object/blob, cache ứng dụng phía client | Cần quản lý schema/version, quota và dọn dữ liệu |
| Browser HTTP cache (memory/disk) | Do browser quản lý; memory thường ngắn hạn, disk có thể tồn tại lâu hơn | File tĩnh và HTTP response cho phép cache | Hành vi phụ thuộc header, browser và điều kiện request; không đồng nghĩa với IndexedDB |
| CDN / Cloudflare | Cache ở edge, có thể phục vụ nhiều người dùng | Asset tĩnh, response công khai, nội dung ít thay đổi | Cần cache key, TTL và purge đúng; tránh cache nhầm nội dung riêng tư |
| Service memory | Một process backend | Dữ liệu nhỏ, đọc nhiều, cần tốc độ cao | Mất khi restart; mỗi instance có bản cache riêng; không chia sẻ giữa các instance |
| Redis (distributed cache) | Dịch vụ dùng chung cho nhiều instance | Cache backend cần chia sẻ, TTL, counter hoặc dữ liệu tạm | Thêm network hop và vận hành; Redis cũng có thể lỗi hoặc bị eviction |

Chi tiết theo từng loại:

- [localStorage](./localstorage-cache.md)
- [sessionStorage](./sessionstorage-cache.md)
- [IndexedDB](./indexeddb-cache.md)
- [Browser HTTP Cache](./browser-http-cache.md)
- [CDN Cache](./cdn-cache.md)
- [Backend Memory Cache](./backend-memory-cache.md)
- [Redis Cache](./redis-cache.md)

> `memory`, `disk` và `IndexedDB` không phải ba tên gọi cho cùng một cơ chế: memory/disk thường nói về HTTP cache của browser; IndexedDB là kho dữ liệu mà ứng dụng thao tác trực tiếp.

## Luồng cache-aside

Backend thường dùng cache-aside: ứng dụng tự đọc cache, truy vấn nguồn gốc khi miss, rồi ghi kết quả vào cache.

```text
Read:
Ứng dụng → Cache
            ├── hit  → trả dữ liệu
            └── miss → Database → ghi cache → trả dữ liệu

Write:
Ứng dụng → Database cập nhật → xóa hoặc cập nhật cache
```

- **TTL** giới hạn tuổi tối đa của entry; chọn theo mức chấp nhận dữ liệu cũ, không theo cảm tính.
- Sau khi cập nhật nguồn chính, thường xóa cache liên quan để lần đọc sau nạp dữ liệu mới.
- Chỉ cache dữ liệu có thể tái tạo từ nguồn chính; cache không nên là bản lưu duy nhất.

<span class="text-warning">Nếu không thể chấp nhận dữ liệu cũ, không dựa vào cache làm căn cứ cho quyết định nghiệp vụ.</span>

## Chọn nhanh

| Nhu cầu | Lựa chọn thường dùng |
|---------|----------------------|
| Tùy chọn giao diện cần giữ trên thiết bị | `localStorage` |
| Trạng thái tạm theo tab | `sessionStorage` |
| Dữ liệu client có cấu trúc hoặc cần offline | `IndexedDB` |
| Cache response HTTP/file tĩnh trên browser | HTTP cache headers |
| Phân phối nội dung công khai toàn cầu | CDN / Cloudflare |
| Tăng tốc trong một backend instance | Service memory |
| Chia sẻ cache giữa nhiều backend instance | Redis |

<span class="text-critical">Không đưa token, thông tin cá nhân hoặc response theo người dùng vào cache dùng chung nếu cache key và chính sách phân quyền không bảo đảm tách biệt.</span>

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân hay gặp | Kiểm tra |
|------------|---------------------|----------|
| Người dùng thấy dữ liệu cũ | TTL dài, chưa invalidate, hoặc CDN/browser còn bản cũ | Kiểm tra cache header, TTL, cache key và quy trình purge |
| Chạy nhiều instance nhưng kết quả cache khác nhau | Cache chỉ nằm trong memory từng process | Chuyển sang cache dùng chung hoặc chấp nhận cache cục bộ có thời hạn |
| Database quá tải sau khi cache hết hạn | Nhiều request cùng miss và cùng truy vấn nguồn (`cache stampede`) | Dùng request coalescing/lock có giới hạn, TTL lệch nhau hoặc làm nóng cache |
| Người dùng nhận nhầm dữ liệu người khác | Cache key thiếu user/tenant hoặc CDN cache response riêng tư | Không cache công khai response riêng tư; rà soát cache key và `Cache-Control` |
| Storage trình duyệt hết dung lượng | Lưu quá nhiều hoặc không có chính sách dọn | Theo dõi quota, xóa entry cũ và chỉ lưu dữ liệu cần thiết |

## Checklist thiết kế

- [ ] Nguồn dữ liệu chính là gì? Cache có thể xóa và tạo lại được không?
- [ ] Ai dùng chung entry: một tab, một browser, một process, toàn hệ thống hay mọi người dùng?
- [ ] TTL bao lâu là chấp nhận được? Điều gì xảy ra khi entry hết hạn?
- [ ] Khi dữ liệu gốc thay đổi, xóa cache hay cập nhật cache?
- [ ] Cache key có phân biệt tenant, user, locale và tham số ảnh hưởng kết quả không?
- [ ] Cache lỗi thì fallback ra sao, và có làm quá tải nguồn dữ liệu không?
- [ ] Có giới hạn dung lượng, eviction và metric hit/miss/error không?

**Ghi nhớ:** <mark>cache tăng tốc bằng cách giữ bản sao, không thay thế nguồn dữ liệu chính.</mark> Chọn cache theo phạm vi chia sẻ và vòng đời; thiết kế invalidation, TTL và quyền riêng tư ngay từ đầu.
