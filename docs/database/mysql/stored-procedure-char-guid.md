---
title: MySQL trả GUID dạng VARCHAR
description: Ghi lại lỗi C# parse GUID khi stored procedure trả biến CHAR(36) dưới dạng VARCHAR(36).
tags: [mysql, stored-procedure, guid, csharp]
category: database
order: 12
updated: 2026-12-30
---

# GUID từ Stored Procedure

> Trong một trường hợp thực tế, biến `CHAR(36)` được trả trực tiếp từ procedure nhưng C# nhận kiểu `VARCHAR(36)`, khiến đoạn parse GUID lỗi.

## Triệu chứng

- Procedure khai báo biến GUID là `CHAR(36)`.
- `SELECT` trực tiếp biến đó: metadata kiểu trả về được C# đọc thành `VARCHAR(36)`.
- Code C# parse giá trị này thành `Guid` bị lỗi.

Đây là hành vi quan sát được với procedure và connector trong trường hợp này; cần xác nhận lại nếu đổi phiên bản MySQL hoặc connector.

## Cách xử lý hiện tại

Tạo function trả về `CHAR(36)` rồi gọi function trong câu `SELECT` thay vì trả biến trực tiếp:

```sql
DROP FUNCTION IF EXISTS GetSafeGuid;

DELIMITER //
CREATE FUNCTION GetSafeGuid (v_Guid CHAR(36))
RETURNS CHAR(36)
DETERMINISTIC
BEGIN
  RETURN IFNULL(v_Guid, '00000000-0000-0000-0000-000000000000');
END//
DELIMITER ;
```

Trong stored procedure:

```sql
SELECT GetSafeGuid(v_Guid) AS Guid;
```

## Lưu ý

- Function thay `NULL` bằng GUID rỗng (`Guid.Empty`); chỉ dùng cách này nếu đó là giá trị mặc định mong muốn, vì nó làm mất khác biệt giữa `NULL` và GUID rỗng.
- Kiểm tra kiểu dữ liệu thực tế mà connector trả về sau khi thay đổi hoặc nâng cấp MySQL/connector.
