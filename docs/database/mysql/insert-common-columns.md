---
title: Insert chung cột MySQL
description: Sinh câu lệnh INSERT SELECT giữa hai bảng MySQL bằng các cột có cùng tên.
tags: [mysql, sql, insert, information-schema]
category: database
order: 13
updated: 2026-12-30
---

# Sinh INSERT cho bảng gần giống

Khi cần chép một dòng từ bảng nguồn sang bảng đích có cấu trúc gần giống, có thể dùng `information_schema` để sinh câu `INSERT ... SELECT` với các cột trùng tên.

## Sinh câu lệnh

```sql
SET @db_name = 'ten_database';

SELECT CONCAT(
    'INSERT INTO `user_trash` (',
    GROUP_CONCAT(CONCAT('`', c.COLUMN_NAME, '`') ORDER BY c.ORDINAL_POSITION SEPARATOR ', '),
    ')\nSELECT ',
    GROUP_CONCAT(CONCAT('`', c.COLUMN_NAME, '`') ORDER BY c.ORDINAL_POSITION SEPARATOR ', '),
    '\nFROM `user`\nWHERE `id` = <gia_tri_id>;'
) AS generated_sql
FROM information_schema.COLUMNS c
INNER JOIN information_schema.COLUMNS t
    ON c.TABLE_SCHEMA = t.TABLE_SCHEMA
   AND c.COLUMN_NAME = t.COLUMN_NAME
WHERE c.TABLE_SCHEMA = @db_name
  AND c.TABLE_NAME = 'user'
  AND t.TABLE_NAME = 'user_trash';
```

## Cách dùng

1. Thay `ten_database` bằng tên database thực tế.
2. Chạy truy vấn để sinh câu lệnh trong `generated_sql`.
3. Thay `<gia_tri_id>` bằng ID cần chép.
4. Kiểm tra danh sách cột và câu SQL đã sinh, rồi mới chạy `INSERT`.

## Lưu ý

- Truy vấn chỉ ghép cột **trùng tên**, không xác nhận kiểu dữ liệu hoặc ý nghĩa của hai cột tương thích.
- Kiểm tra các cột bắt buộc, cột generated và giá trị auto-increment ở bảng đích trước khi chạy.
- Nếu danh sách cột dài, kết quả `GROUP_CONCAT` có thể bị cắt theo `group_concat_max_len`; kiểm tra SQL được sinh ra nếu thấy thiếu cột.
