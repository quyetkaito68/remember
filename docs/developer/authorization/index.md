---
title: Authorization
description: "Bản chất phân quyền, mô hình kiểm soát truy cập và checklist thực thi"
tags: [authorization, security, access-control]
category: developer
updated: 2026-11-14
order: 1
---

# Authorization — phân quyền truy cập

> **Authorization (AuthZ)** trả lời: “Danh tính này được phép làm gì trên tài nguyên nào, trong điều kiện nào?”

---

## Bản chất

Một quyết định truy cập thường phụ thuộc vào:

| Thành phần | Ví dụ |
|---|---|
| **Subject** — chủ thể | Người dùng, service account |
| **Action** — hành động | Đọc, tạo, sửa, xóa, phê duyệt |
| **Resource** — tài nguyên | Hồ sơ, đơn hàng, tệp |
| **Context** — ngữ cảnh | Chủ sở hữu, tenant, trạng thái, thời gian, thiết bị |
| **Policy** — chính sách | Quy tắc quyết định cho phép hay từ chối |

<mark>Đăng nhập trả lời “ai”; phân quyền đánh giá từng hành động trên từng tài nguyên.</mark> Không nên suy ra “đã đăng nhập” đồng nghĩa với “được phép”.

## Luồng quyết định

```text
Request + danh tính đã xác thực
              │
              ▼
     Policy Enforcement Point (PEP)
              │ hỏi
              ▼
     Policy Decision Point (PDP)
       ├─ policy / role / attribute
       ├─ resource / owner / tenant
       └─ context
              │
       Permit hoặc Deny
              │
              ▼
       Thực thi hoặc từ chối
```

- **PEP** chặn request và thực thi kết quả tại API, service hoặc gateway.
- **PDP** đánh giá chính sách và trả quyết định.
- Hệ thống nhỏ có thể gộp hai vai trò; ranh giới logic vẫn hữu ích để kiểm tra mọi đường truy cập.

## Các mô hình phổ biến

| Mô hình | Quy tắc chính | Dùng khi | Hạn chế |
|---|---|---|---|
| **RBAC** | Quyền gắn với role; người dùng nhận role | Quyền tương đối ổn định theo chức năng, ví dụ `editor` | Role dễ phình to; khó biểu diễn quyền theo từng bản ghi |
| **ABAC** | Quyết định theo thuộc tính subject, resource, action, context | Quy tắc phụ thuộc tenant, trạng thái, vùng hoặc thời điểm | Policy phức tạp, cần quản trị và quan sát tốt |
| **ACL** | Mỗi resource có danh sách principal và quyền | Quyền chia sẻ riêng trên từng tài nguyên | Khó quản lý khi số lượng resource và quan hệ lớn |
| **ReBAC** | Quyền suy ra từ quan hệ giữa principal và resource | Chia sẻ, nhóm, tổ chức, quan hệ “thành viên/chủ sở hữu” | Cần mô hình và truy vấn quan hệ rõ ràng |

Thực tế thường kết hợp: **RBAC** cho quyền chức năng chung, cộng với kiểm tra **owner/tenant/relationship** ở cấp tài nguyên.

## Quy trình kiểm tra cho mỗi request

1. Xác thực request và lấy principal từ nguồn tin cậy; không lấy `userId` hay role từ body để làm bằng chứng.
2. Xác định action và tải resource từ máy chủ.
3. Kiểm tra quyền chức năng, rồi kiểm tra quyền trên chính resource đó (owner, tenant, quan hệ, trạng thái).
4. Mặc định từ chối nếu thiếu policy, thiếu dữ liệu cần thiết hoặc không xác định được quyền.
5. Chỉ thực hiện thao tác sau khi quyết định cho phép; ghi log quyết định đủ để audit nhưng không lộ dữ liệu nhạy cảm.

```text
Có danh tính hợp lệ?
  ├─ Không → 401 Unauthorized
  └─ Có → Có quyền với action + resource + context?
            ├─ Không → 403 Forbidden (hoặc 404 theo chính sách che giấu resource)
            └─ Có → Thực thi
```

**401** thường có nghĩa là thiếu hoặc không hợp lệ thông tin xác thực; **403** thường có nghĩa là đã xác thực nhưng không được phép. Một số hệ thống dùng **404** để không tiết lộ resource có tồn tại hay không.

## Lỗi thiết kế hay gặp

- Chỉ kiểm tra role ở giao diện; API vẫn phải kiểm tra quyền ở phía máy chủ.
- Kiểm tra quyền ở route nhưng quên kiểm tra quyền trên đối tượng cụ thể — thường dẫn đến truy cập chéo bản ghi/tenant.
- Dùng ID do client gửi để truy cập tài nguyên mà không xác minh quan hệ sở hữu hoặc phạm vi tenant.
- Chỉ ẩn nút trên UI và xem đó là phân quyền.
- Quyền mặc định mở, hoặc cho qua khi policy service gặp lỗi.
- Cache kết quả quyền quá lâu, khiến thay đổi role hoặc thu hồi quyền không có hiệu lực kịp thời.

## Checklist

- [ ] Mặc định **deny**; chỉ cấp quyền tối thiểu cần thiết (least privilege).
- [ ] Kiểm tra ở backend tại mọi điểm vào và mọi hành động nhạy cảm.
- [ ] Kiểm tra cả quyền chức năng lẫn quyền trên resource/tenant cụ thể.
- [ ] Kiểm tra quyền ở các đường dẫn thay thế: API, job nền, export, bulk action và thao tác quản trị.
- [ ] Tách role khỏi dữ liệu client; cập nhật/thu hồi quyền có hiệu lực theo yêu cầu.
- [ ] Có test cho allow, deny, sai tenant, không phải owner, resource không tồn tại và principal không hợp lệ.
- [ ] Log đủ principal, action, resource ID và kết quả để audit; tránh ghi dữ liệu nhạy cảm.

## Ghi nhớ

**AuthZ là quyết định theo từng hành động và tài nguyên, không phải một lần kiểm tra lúc đăng nhập.** Kiểm tra ở server, mặc định từ chối, và luôn xác minh phạm vi resource cùng tenant.
