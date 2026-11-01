---
title: IndexedDB Cache
description: "Lưu cache phía browser với IndexedDB: transaction, quota, version schema và xử lý lỗi"
tags: [cache, indexeddb, browser, frontend, offline]
category: developer
updated: 2026-10-24
order: 4
---

# IndexedDB Cache

IndexedDB là database key-value bất đồng bộ trong browser, phù hợp dữ liệu có cấu trúc, payload lớn hơn Web Storage và use case offline. Đây là API lưu trữ; không phải browser HTTP cache.

## Bản chất

```text
Origin
└── IndexedDB database
    ├── object stores
    ├── indexes
    └── transactions
```

- Dữ liệu được quản lý theo origin; browser thường persist xuống profile storage nhưng vị trí/định dạng vật lý là chi tiết triển khai.
- API bất đồng bộ, hỗ trợ transaction; có thể lưu object, structured-clone data và `Blob`.
- Mỗi origin chịu quota theo browser, thiết bị và áp lực dung lượng. Storage có thể bị eviction; yêu cầu persistent storage không bảo đảm được chấp thuận.
- Database cần version schema; nâng version kích hoạt `onupgradeneeded`, có thể bị chặn nếu tab khác còn connection cũ.

## Đọc/ghi cơ bản

```js
const DB_NAME = 'app-cache'
const STORE = 'responses'

function openCacheDb() {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(DB_NAME, 1)

    request.onupgradeneeded = () => {
      const db = request.result
      if (!db.objectStoreNames.contains(STORE)) {
        db.createObjectStore(STORE, { keyPath: 'key' })
      }
    }
    request.onsuccess = () => resolve(request.result)
    request.onerror = () => reject(request.error)
    request.onblocked = () => console.warn('IndexedDB upgrade is blocked by another tab')
  })
}

async function putCache(key, value, ttlMs) {
  const db = await openCacheDb()
  try {
    await new Promise((resolve, reject) => {
      const tx = db.transaction(STORE, 'readwrite')
      tx.objectStore(STORE).put({
        key,
        value,
        expiresAt: Date.now() + ttlMs,
      })
      tx.oncomplete = resolve
      tx.onerror = () => reject(tx.error)
      tx.onabort = () => reject(tx.error ?? new Error('IndexedDB transaction aborted'))
    })
  } finally {
    db.close()
  }
}
```

Đọc cũng cần kiểm tra `expiresAt` và xóa entry hết hạn. Đóng connection khi phù hợp để không chặn upgrade; production nên dùng wrapper/thư viện đã được kiểm chứng nếu có nhiều store, transaction hoặc migration phức tạp.

## Lỗi và trade-off

| Triệu chứng | Nguyên nhân | Cách xử lý |
|------------|-------------|------------|
| Upgrade bị treo | Tab cũ chưa đóng connection | Lắng nghe `versionchange`, đóng database và thông báo reload |
| Cache mất | Browser eviction, người dùng xóa site data, quota | Cache miss phải tải lại nguồn; không dùng làm bản lưu duy nhất |
| Ghi transaction không thành công | Quota, transaction abort hoặc lỗi schema | Bắt lỗi transaction; dọn cache tái tạo rồi thử theo chính sách |
| Migration lỗi trên một phiên bản client | Các tab/client đang chạy nhiều schema | Migration tăng version tuần tự, giữ backward compatibility khi có nhiều tab |
| Dữ liệu trả về sai định dạng | Không validate record cũ | Kiểm tra schema version và shape trước khi dùng |

## Checklist

- [ ] Có schema/version và đường migration?
- [ ] Có xử lý `versionchange`, `blocked`, abort và quota?
- [ ] Có TTL/cleanup để giới hạn dữ liệu cache?
- [ ] Cache miss hoặc bị eviction có fallback an toàn?
- [ ] Có thể dùng thư viện wrapper để tránh tự quản lý request/transaction quá phức tạp?

Xem [localStorage](./localstorage-cache.md) nếu chỉ cần lưu vài chuỗi nhỏ, không cần query/transaction.
