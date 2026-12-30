---
title: Authentication
description: "Bản chất, luồng xác thực danh tính và cách chọn session, token, OAuth/OIDC"
tags: [authentication, security, identity]
category: developer
updated: 2026-11-14
order: 1
---

# Authentication — xác thực danh tính

> **Authentication (AuthN)** trả lời: “Bạn là ai?” Tài liệu này tóm tắt luồng xác thực, session/token và các giao thức thường gặp.

---

## Bản chất

- **Danh tính (identity):** tài khoản hoặc principal mà hệ thống nhận diện, thường có một ID ổn định.
- **Bằng chứng (credential):** thứ chứng minh người dùng kiểm soát danh tính đó: mật khẩu, passkey, mã OTP, chứng thư…
- **Xác thực:** kiểm tra bằng chứng, sau đó tạo hoặc tiếp tục một trạng thái đăng nhập.

<mark>Đăng nhập thành công chỉ xác nhận danh tính; không tự động cấp quyền truy cập mọi tài nguyên.</mark> Quyền truy cập thuộc [Authorization](../authorization/).

## Luồng cơ bản

```text
Người dùng ── credential ──▶ Ứng dụng / Identity Provider
                                  │
                                  ├─ kiểm tra credential
                                  ├─ áp dụng MFA / chính sách đăng nhập
                                  └─ tạo session hoặc phát token
                                             │
                                             ▼
                                     Request tiếp theo
```

### Các bước

1. Người dùng gửi credential qua kênh bảo vệ bằng TLS.
2. Máy chủ xác minh credential; với mật khẩu, so sánh hash đã lưu bằng password-hashing function.
3. Nếu cần, hoàn tất MFA và các kiểm tra rủi ro.
4. Máy chủ tạo trạng thái đăng nhập: session hoặc token.
5. Mỗi request sau đó chứng minh trạng thái này; máy chủ xác thực nó trước khi xử lý.

Mật khẩu không nên được lưu dạng rõ hoặc mã hóa có thể giải ngược. Dùng thuật toán chuyên dụng như Argon2id, bcrypt hoặc scrypt với salt; giới hạn thử đăng nhập và hỗ trợ khôi phục tài khoản an toàn.

## Session và token

| | Session phía máy chủ | Token tự chứa, ví dụ JWT |
|---|---|---|
| Trạng thái | Máy chủ lưu session; trình duyệt giữ session ID | Client giữ token; máy chủ kiểm tra chữ ký và claims |
| Thu hồi | Có thể vô hiệu hóa session ở máy chủ | Khó thu hồi tức thời nếu không có denylist hoặc trạng thái bổ sung |
| Phù hợp | Ứng dụng web cùng hệ thống backend | API, nhiều dịch vụ hoặc các trường hợp cần xác minh độc lập |
| Lưu ý | Cookie cần `HttpOnly`, `Secure`, `SameSite`; xử lý CSRF phù hợp | Token bearer bị lộ có thể bị dùng lại; giữ hạn ngắn, kiểm tra `iss`, `aud`, `exp` |

**JWT là định dạng token, không phải giao thức đăng nhập.** Không đặt bí mật trong claims: phần payload thường chỉ được mã hóa dạng Base64URL, không được mã hóa bí mật.

## OAuth 2.0 và OpenID Connect

- **OAuth 2.0** là khung **ủy quyền** để client xin quyền truy cập có giới hạn tới tài nguyên thay mặt người dùng hoặc chính client. OAuth không tự định nghĩa cách đăng nhập hay danh tính người dùng.
- **OpenID Connect (OIDC)** bổ sung lớp **xác thực** trên OAuth 2.0: client nhận ID Token và có thể lấy thông tin người dùng.
- Khi cần đăng nhập bằng nhà cung cấp danh tính, dùng OIDC thay vì coi một access token OAuth bất kỳ là bằng chứng danh tính.
- Với ứng dụng người dùng, ưu tiên Authorization Code Flow + PKCE; kiểm tra `state`, `nonce`, issuer và audience theo đúng vai trò của từng token.

## MFA và passkey

- MFA yêu cầu các yếu tố khác loại, ví dụ thứ người dùng biết + thứ họ sở hữu.
- Passkey/WebAuthn dùng cặp khóa gắn với website, giảm rủi ro lừa lấy mật khẩu và tái sử dụng mật khẩu.
- Mã SMS tiện nhưng yếu hơn ứng dụng xác thực hoặc khóa bảo mật; cần cân nhắc rủi ro đổi SIM và quy trình khôi phục.
- MFA không thay thế phân quyền, kiểm soát session hay bảo vệ tài khoản khôi phục.

## Checklist

- [ ] Truyền credential qua TLS; không ghi mật khẩu, token hoặc mã MFA vào log.
- [ ] Lưu mật khẩu bằng password-hashing function có salt; hỗ trợ đổi và khôi phục an toàn.
- [ ] Bảo vệ session cookie; xoay session sau đăng nhập hoặc thay đổi đặc quyền.
- [ ] Có thời hạn, thu hồi và quy trình đăng xuất phù hợp; làm rõ đăng xuất cục bộ hay toàn bộ thiết bị.
- [ ] Kiểm tra token theo đúng loại, chữ ký, issuer, audience và thời hạn; không tin dữ liệu do client tự khai.
- [ ] Có giới hạn thử đăng nhập và MFA cho các thao tác nhạy cảm.

## Ghi nhớ

**AuthN xác nhận danh tính và thiết lập trạng thái đăng nhập.** Session và token là cách mang trạng thái đó giữa các request, không phải bản thân quy trình xác thực. OAuth 2.0 là ủy quyền; OIDC mới bổ sung xác thực danh tính.
