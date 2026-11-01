---
title: sessionStorage Cache
description: "Phạm vi theo tab, vòng đời và cách dùng sessionStorage cho trạng thái tạm phía browser"
tags: [cache, sessionstorage, browser, frontend]
category: developer
updated: 2026-10-24
order: 3
---

# sessionStorage Cache

`sessionStorage` là Web Storage đồng bộ theo origin và **top-level browsing context** (thường là tab). Dùng cho trạng thái nhỏ cần sống trong phiên tab, không phải cache HTTP hay kho bí mật.

## Bản chất và vòng đời

```text
Tab A: origin X → sessionStorage riêng
Tab B: origin X → sessionStorage riêng
```

- Mở tab riêng thường tạo storage riêng; tab được mở bằng thao tác duplicate/opener có thể khởi đầu với bản sao storage theo hành vi browser.
- Dữ liệu thường mất khi tab/window đóng; khôi phục session sau crash có thể khác nhau theo browser.
- Storage API là đồng bộ, key/value là string; quota và rủi ro XSS tương tự `localStorage`.
- Không chia sẻ trạng thái giữa tab như cách nhiều người dễ kỳ vọng.

## Dùng phù hợp

- Tạm giữ bước wizard, filter hoặc state navigation theo tab.
- Lưu dữ liệu không nhạy cảm và có thể khôi phục nếu tab đóng.
- Không dùng cho login secret, dữ liệu lớn, hoặc trạng thái phải đồng bộ giữa nhiều tab.

```js
const KEY = 'checkout:draft:v1'

function saveDraft(draft) {
  try {
    sessionStorage.setItem(KEY, JSON.stringify(draft))
  } catch (error) {
    console.warn('Could not save tab draft', error)
  }
}

function loadDraft() {
  const raw = sessionStorage.getItem(KEY)
  if (raw === null) return null

  try {
    return JSON.parse(raw)
  } catch (error) {
    if (error instanceof SyntaxError) {
      sessionStorage.removeItem(KEY)
      return null
    }
    throw error
  }
}
```

Trong code production, bắt lỗi khi truy cập `sessionStorage`/ghi quota và validate schema trước khi dùng. Không coi `null` ở ví dụ này là kết quả nghiệp vụ; dùng kiểu kết quả riêng nếu cần phân biệt miss với payload null.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
|------------|-------------|------------|
| Tab mới không có dữ liệu | Storage theo tab, không phải toàn browser | Dùng server state, BroadcastChannel hoặc storage phù hợp nếu cần chia sẻ |
| Draft biến mất | Tab đóng hoặc session kết thúc | Lưu draft bền hơn ở IndexedDB/server nếu mất dữ liệu không chấp nhận được |
| Giao diện chậm | Truy cập đồng bộ hoặc payload lớn | Giữ dữ liệu nhỏ; dùng IndexedDB cho thao tác nặng |
| Dữ liệu bị sửa/đọc bởi script độc hại | XSS có thể truy cập storage | Không lưu secret; giảm bề mặt XSS |

## Checklist

- [ ] Trạng thái có đúng là chỉ thuộc một tab không?
- [ ] Đóng tab có thể mất dữ liệu được không?
- [ ] Có fallback nếu storage không khả dụng hoặc đầy?
- [ ] Payload có nhỏ, không nhạy cảm và được validate không?

Xem [localStorage](./localstorage-cache.md) để biết thêm về quota, serialization và rủi ro bảo mật của Web Storage.
