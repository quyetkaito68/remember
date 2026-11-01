---
title: localStorage Cache
description: "Cơ chế lưu trữ, vị trí dữ liệu, giới hạn, bảo mật và cách dùng localStorage làm cache an toàn"
tags: [cache, localstorage, browser, frontend, web-storage]
category: developer
updated: 2026-10-24
order: 2
---

# localStorage Cache

`localStorage` là kho key-value đồng bộ theo **origin** (`scheme + host + port`), thường dùng giữ tùy chọn nhỏ của người dùng qua các lần mở trang. Đây không phải cache HTTP và không phù hợp cho dữ liệu lớn, bí mật hoặc cần đồng bộ mạnh.

## Dữ liệu thực sự nằm ở đâu?

Web Storage API chỉ cam kết cách ứng dụng đọc/ghi; tiêu chuẩn không quy định browser phải lưu xuống RAM hay file cụ thể nào.

```text
JavaScript gọi localStorage
        │ API đồng bộ
        ▼
Browser quản lý storage theo origin
        ├── dữ liệu có thể được persist trên disk
        ├── browser có thể giữ/index một phần trong RAM
        └── OS có thể cache file trong RAM
```

- Trong các browser desktop phổ biến, dữ liệu thường được persist trong profile browser trên disk để còn sau khi đóng browser. Định dạng/file cụ thể là chi tiết triển khai, có thể thay đổi theo browser/version.
- Khi chạy, browser có thể cache dữ liệu hoặc index trong RAM; ứng dụng không điều khiển được trang nào sẽ ở RAM hay khi nào ghi vật lý xuống disk.
- Vì vậy, không thể khẳng định value luôn “ở RAM” hoặc luôn “đọc thẳng từ disk”. Từ góc nhìn JavaScript, thao tác là đồng bộ và có thể chặn main thread.
- Dữ liệu có thể bị xóa bởi người dùng, chế độ riêng tư, chính sách browser, quota hoặc thao tác dọn profile. **Không coi localStorage là nguồn dữ liệu bền vững duy nhất.**

## Phạm vi và giới hạn

| Thuộc tính | Hành vi |
|------------|---------|
| Phạm vi | Tách theo origin; `http://` và `https://` là hai origin khác nhau |
| Chia sẻ | Các tab cùng origin thường thấy cùng storage; không chia sẻ với subdomain khác |
| Vòng đời | Tồn tại qua lần đóng/mở browser thông thường; xóa theo user/browser policy |
| Kiểu dữ liệu | Key và value là string; object cần serialize, thường bằng JSON |
| Đồng bộ | API đồng bộ; đọc/ghi lớn hoặc nhiều lần có thể làm khựng giao diện |
| Dung lượng | Thường cỡ vài MiB cho Web Storage theo origin; giới hạn thực tế tùy browser và chế độ sử dụng |
| Expiration | Không có TTL tích hợp; ứng dụng tự lưu timestamp và tự xóa |
| Đồng bộ tab | Tab khác có thể nhận `storage` event; tab thực hiện ghi không nhận event của chính nó |

Một con số thường gặp là khoảng 5 MiB cho `localStorage` mỗi origin, nhưng không nên xem đây là quota bảo đảm trên mọi browser. Ghi vượt quota thường ném `QuotaExceededError`; storage có thể không khả dụng hoặc bị giới hạn trong một số môi trường.

## Khi nào dùng / không dùng

| Dùng được | Tránh dùng |
|-----------|------------|
| Theme, ngôn ngữ, tùy chọn giao diện nhỏ | Access token, refresh token, session ID hoặc dữ liệu bí mật |
| Cache response nhỏ, ít thay đổi và có thể tải lại | Dữ liệu lớn, blob, hàng đợi ghi nhiều |
| Dữ liệu không nhạy cảm, stale ngắn hạn chấp nhận được | Dữ liệu tài chính/quyền truy cập cần nhất quán tức thì |

**Bảo mật:** mọi JavaScript chạy cùng origin có thể đọc storage. Nếu có XSS, kẻ tấn công có thể đọc hoặc sửa value. Không đặt credential vào `localStorage`; ưu tiên cookie `HttpOnly`, `Secure`, `SameSite` cho session theo mô hình xác thực phù hợp.

## Mẫu cache có TTL và version

Ví dụ cache danh sách sản phẩm công khai trong 5 phút. `status` phân biệt cache miss với cache hit có giá trị `null`; lỗi parse, hết hạn và quota được xử lý rõ ràng.

```js
const CACHE_KEY = 'app:products:v1'
const TTL_MS = 5 * 60 * 1000

function readProductsCache() {
  let storage
  try {
    storage = window.localStorage
    const raw = storage.getItem(CACHE_KEY)
    if (raw === null) return { status: 'miss' }

    const entry = JSON.parse(raw)
    if (
      entry === null ||
      typeof entry !== 'object' ||
      typeof entry.savedAt !== 'number' ||
      !('value' in entry)
    ) {
      storage.removeItem(CACHE_KEY)
      return { status: 'invalid' }
    }

    if (Date.now() - entry.savedAt > TTL_MS) {
      storage.removeItem(CACHE_KEY)
      return { status: 'expired' }
    }

    return { status: 'hit', value: entry.value }
  } catch (error) {
    if (error instanceof SyntaxError) {
      try {
        storage?.removeItem(CACHE_KEY)
      } catch (removeError) {
        console.warn('Could not remove invalid cache entry', removeError)
      }
      return { status: 'invalid' }
    }
    console.warn('Could not read localStorage cache', error)
    return { status: 'unavailable' }
  }
}

function writeProductsCache(value) {
  try {
    window.localStorage.setItem(
      CACHE_KEY,
      JSON.stringify({ savedAt: Date.now(), value })
    )
    return true
  } catch (error) {
    if (error instanceof DOMException && error.name === 'QuotaExceededError') {
      console.warn('localStorage quota exceeded; skip caching products')
      return false
    }
    console.warn('Could not write localStorage cache', error)
    return false
  }
}

async function getProducts() {
  const cached = readProductsCache()
  if (cached.status === 'hit') return cached.value

  const response = await fetch('/api/products')
  if (!response.ok) throw new Error(`Products request failed: ${response.status}`)
  const products = await response.json()
  writeProductsCache(products)
  return products
}
```

Trong ứng dụng thật, validate shape của `entry.value` trước khi dùng. Cache chỉ là best-effort: khi storage bị khóa/đầy, API vẫn hoạt động bằng cách tải từ server.

## Lỗi kinh điển

| Lỗi | Vì sao xảy ra | Bài học |
|------|---------------|---------|
| Giao diện khựng khi mở trang | Đọc/ghi đồng bộ, JSON lớn hoặc nhiều lần trong luồng render | Giữ value nhỏ; không serialize dữ liệu lớn trong main thread; chuyển sang IndexedDB khi cần |
| JSON cache cũ làm ứng dụng crash sau deploy | Schema trong cache đổi nhưng code mới vẫn parse như schema mới | Thêm version vào key/payload; validate, xóa entry cũ và fallback fetch |
| `QuotaExceededError` ở một nhóm người dùng | Cache phình, quota thấp hoặc browser policy khác | Bắt lỗi ghi; cache miss phải chạy được; xóa entry có thể tái tạo |
| Hai tab ghi đè dữ liệu nhau | Cùng key nhưng không có transaction/compare-and-swap | Không dùng localStorage làm cơ chế đồng bộ hoặc khóa; chỉ dùng `storage` event để thông báo thay đổi |
| Token bị lấy qua XSS | LocalStorage truy cập được từ JavaScript cùng origin | Không lưu credential có quyền; phòng XSS và dùng cookie HttpOnly khi phù hợp |
| Dữ liệu tưởng “đã lưu vĩnh viễn” bị mất | Người dùng xóa site data, browser dọn storage hoặc private mode | Nguồn chính ở server; coi storage là cache/tùy chọn có thể tái tạo |

### Tình huống production thường gặp

| Sản phẩm | Lỗi thiết kế | Cách giảm rủi ro |
|----------|--------------|------------------|
| E-commerce/cart | Giá hoặc tồn kho cache còn cũ khi checkout | Chỉ dùng cache để render nhanh; server xác nhận giá/tồn kho khi đặt hàng |
| SaaS nhiều tài khoản/tenant | Đổi account nhưng UI đọc cache của account trước | Key có namespace user/tenant; xóa cache khi logout/switch; server vẫn kiểm tra quyền |
| SPA deploy liên tục | Payload cache từ bản app cũ không tương thích bundle mới | Version hóa schema/key; validate và fallback tải lại |
| PWA/offline | Dùng localStorage cho draft lớn hoặc nhiều thao tác | Chuyển dữ liệu lớn/offline sang IndexedDB; hiển thị rõ trạng thái lưu và phục hồi |

Đây là các mẫu sự cố lặp lại trong ứng dụng web, không phải khẳng định về một incident cụ thể của công ty nào. Điểm chung: cache chỉ tối ưu hiển thị/đọc; server mới là nguồn quyết định cho dữ liệu nghiệp vụ và quyền truy cập.

## Debug checklist

- DevTools → **Application/Storage → Local Storage**: kiểm tra key, value và origin.
- Ghi thử value nhỏ; bắt riêng `QuotaExceededError`.
- Kiểm tra cùng trang ở `http`/`https`, subdomain khác, tab mới và private mode.
- Xóa storage rồi tải lại: ứng dụng phải phục hồi từ server mà không crash.
- Mở hai tab cùng origin để kiểm tra `storage` event và xung đột ghi.
- Kiểm tra payload sau deploy mới; thử cache schema cũ và xác nhận migration/fallback.

**Quy tắc nhớ:** `localStorage` là kho string đồng bộ, theo origin, thường persist qua browser restart nhưng quota nhỏ và không đáng tin như database. Chỉ lưu dữ liệu nhỏ, không nhạy cảm, có thể tái tạo; version hóa key, đặt TTL ở ứng dụng và luôn chạy được khi cache miss.

## Tham khảo

- [MDN: `Window.localStorage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [MDN: Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
- [MDN: Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
- [OWASP: HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html)

Xem [Tổng Quan Cache](./cache-overview.md) để đặt localStorage cạnh các tầng cache khác.
