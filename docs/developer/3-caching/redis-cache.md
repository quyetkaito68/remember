---
title: Redis Cache
description: "Dùng Redis làm distributed cache: key, TTL, invalidation, eviction và vận hành khi Redis lỗi"
tags: [cache, redis, backend, distributed]
category: developer
updated: 2026-10-24
order: 8
---

# Redis Cache

Redis là datastore in-memory qua mạng, thường dùng làm cache chung cho nhiều backend instance. Nó loại bỏ sự phân mảnh cache theo process nhưng thêm latency, vận hành và một dependency có thể lỗi.

## Cache-aside

```text
API instance → Redis
                 ├── hit  → trả value
                 └── miss → Database → SET value + TTL → trả value
```

- Namespace key, ví dụ `product:{id}:v2`; thêm tenant/locale nếu chúng làm đổi kết quả.
- Đặt TTL cho cache data có thể tái tạo; không để key cache không giới hạn.
- Sau khi cập nhật DB, thường xóa key liên quan (write-through/invalidation strategy cần nhất quán với luồng ghi).
- Value nên có schema/version để deploy mới không parse nhầm dữ liệu cũ.

```js
async function getProduct(id) {
  const key = `product:${id}:v1`
  const cached = await redis.get(key)
  if (cached !== null) return JSON.parse(cached)

  const product = await repository.getProduct(id)
  if (product !== null) {
    await redis.set(key, JSON.stringify(product), { EX: 300 })
  }
  return product
}
```

Ví dụ rút gọn: cần xử lý lỗi JSON, timeout và Redis unavailable theo client/runtime thực tế. Không để lỗi cache âm thầm biến thành dữ liệu hợp lệ; log/metric lỗi và fallback DB chỉ khi DB chịu được tải.

## TTL, eviction và failure mode

| Sự cố | Tác động | Thiết kế |
|-------|----------|----------|
| Redis timeout/unavailable | Request chậm hoặc lỗi | Timeout ngắn, circuit breaker và fallback có giới hạn |
| Nhiều key hết hạn cùng lúc | Cache stampede, DB quá tải | TTL jitter, single-flight/lock có timeout, stale serving có kiểm soát |
| Memory đầy | Redis evict key hoặc từ chối ghi tùy policy | Chọn `maxmemory`/eviction policy; theo dõi memory và evicted keys |
| Invalidation thiếu | Trả dữ liệu stale | Quy ước key, invalidate sau commit DB, TTL làm giới hạn cuối |
| Key collision/nhầm tenant | Trả nhầm dữ liệu | Key gồm đầy đủ namespace và phân vùng tenant |
| Cache bị dùng như database chính | Mất dữ liệu khi flush/eviction | Chỉ cache dữ liệu tái tạo được; dữ liệu bền cần persistence/DB phù hợp |

## Vận hành và debug

- Theo dõi latency, hit/miss, error, connected clients, memory, evicted keys và command rate.
- Chọn TTL theo độ mới dữ liệu; jitter TTL để phân tán expiration.
- Đặt timeout/retry có giới hạn; retry vô hạn có thể khuếch đại sự cố.
- Xem `INFO`, `MEMORY USAGE <key>` và `TTL <key>` khi debug; bảo vệ quyền truy cập Redis, không phơi Redis trực tiếp ra Internet.
- Nếu cache miss tăng mạnh, tìm deploy/purge/expiry và kiểm tra tải DB trước khi flush cache thêm lần nữa.

## Checklist

- [ ] Key có namespace/version và đủ chiều tenant/locale?
- [ ] Mọi entry có TTL/eviction policy phù hợp?
- [ ] Đã chọn behavior khi Redis lỗi: fallback, stale response hay fail?
- [ ] Fallback có giới hạn để không làm sập DB?
- [ ] Có đo hit ratio, latency, memory, eviction và timeout?
- [ ] Cache không chứa bí mật hoặc dữ liệu tenant có thể bị đọc chéo?

Xem [Backend Memory Cache](./backend-memory-cache.md) để so sánh shared cache với cache trong một process.
