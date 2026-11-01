---
title: Backend Memory Cache
description: "Cache trong RAM của process backend: latency, giới hạn instance, eviction và cache stampede"
tags: [cache, backend, memory, in-process]
category: developer
updated: 2026-10-24
order: 7
---

# Backend Memory Cache

In-process cache lưu value trong memory của một process backend. Đọc nhanh, không cần network hop, nhưng mỗi instance có bản riêng và cache mất khi process restart.

## Phạm vi

```text
Load balancer
├── Instance A → cache A (RAM riêng)
├── Instance B → cache B (RAM riêng)
└── Instance C → cache C (RAM riêng)
```

Phù hợp dữ liệu nhỏ, đọc nhiều, chấp nhận khác nhau ngắn hạn giữa instances. Không dùng khi cần chia sẻ trạng thái/cache nhất quán giữa nhiều instance hoặc persist qua restart.

## Thiết kế tối thiểu

- Đặt TTL, giới hạn số entry/byte và chính sách eviction (ví dụ LRU).
- Cache key phải bao gồm mọi tham số ảnh hưởng kết quả.
- Cache miss/error phải fallback nguồn chính; không để cache thành nguồn duy nhất.
- Tránh giữ object có thể bị mutate ở nơi khác; dùng immutable value/copy phù hợp.
- Đo hit/miss, eviction, size, load latency và lỗi.

```js
const cache = new Map()
const TTL_MS = 30_000

async function getProduct(id) {
  const key = `product:${id}`
  const cached = cache.get(key)
  if (cached && cached.expiresAt > Date.now()) return cached.value

  if (cached) cache.delete(key)
  const product = await repository.getProduct(id)
  if (product) cache.set(key, { value: product, expiresAt: Date.now() + TTL_MS })
  return product
}
```

`Map` ví dụ không có giới hạn dung lượng hoặc single-flight; production cần cache library có eviction/metrics hoặc bổ sung các cơ chế này. Nếu nhiều request cùng miss, chúng có thể cùng gọi repository.

## Lỗi kinh điển

| Triệu chứng | Nguyên nhân | Bài học |
|------------|-------------|---------|
| Instance trả kết quả khác nhau | Mỗi process có cache riêng | Dùng Redis/shared cache hoặc chấp nhận eventual consistency có giới hạn |
| RAM tăng liên tục | Không có max entries/TTL/eviction | Giới hạn dung lượng theo byte/entry và theo dõi heap |
| Database bị dồn request sau deploy/expiry | Cache lạnh hoặc stampede | Single-flight, TTL jitter và bảo vệ nguồn |
| Dữ liệu cũ dù đã cập nhật DB | Không invalidate instance khác | Event invalidation có độ tin cậy hoặc shared cache; TTL chỉ giới hạn thời gian stale |
| Cache object bị sửa ngoài ý muốn | Cùng reference được trả cho nhiều caller | Dùng immutable data hoặc copy ở ranh giới API |

## Checklist

- [ ] Một instance hay nhiều instance? Có chấp nhận cache khác nhau không?
- [ ] Có TTL, max size và eviction không?
- [ ] Có chống stampede khi miss đồng thời không?
- [ ] DB update có invalidate cache ở đâu?
- [ ] Restart/cache loss có làm hệ thống quá tải không?

Xem [Redis Cache](./redis-cache.md) nếu dữ liệu cache cần chia sẻ giữa nhiều process.
