# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."
Nguồn: chín quyết định đã chốt trong nhật ký hỏi đáp (14 lượt).

## User story
Là người giữ quỹ của nhóm (chị Linh), mình muốn chạy một lệnh in ra những người đang trong nhóm chưa nộp đủ quỹ của một tháng, kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, trên dữ liệu thật hiện có (`data/ledger.json`, `data/members.json`). Mỗi tiêu chí: lệnh → các dòng in ra đúng từng chữ, theo thứ tự → mã thoát. Mức quỹ là `MONTHLY_DUES` = 100.000 đ.

1. Dạng in (dòng đầu đếm số người, rồi mỗi người một dòng; thứ tự và tên như trong danh sách thành viên; tiền in bằng `vnd`): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. In cả người nộp thiếu, kèm số còn thiếu so với mức quỹ (Hà nộp 50.000 đ, Nam chưa nộp đồng nào): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
3. Nộp nhiều lần thì cộng dồn, tên so bằng `samePerson` (Bình ghi `bình ` 50.000 đ ngày 03/11 và `Bình` 50.000 đ ngày 20/11, đủ 100.000 đ nên không có tên): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
4. Khoản chi (số âm) không trừ vào phần đã nộp (Linh nộp 150.000 đ, chi 120.000 đ trong tháng 11, vẫn tính đã nộp 150.000 đ nên không có tên): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
5. Chỉ tính người đang trong nhóm lúc chạy lệnh (An có `"active": false`, tháng 11 không nộp nhưng không có tên): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` `- Nam: còn thiếu 100.000 đ` `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
6. Ai đang trong nhóm cũng nộp đủ: `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
7. Tháng chưa có khoản nộp (số dương) nào trong sổ: `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
8. Tháng sai dạng (số tháng ngoài 01 đến 12), báo lỗi như lệnh total: `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
9. Tháng sai dạng (gõ kiểu MM/YYYY), báo lỗi như lệnh total: `node src/app.js unpaid 11/2026` → `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
10. Thiếu tháng, báo cách dùng như lệnh total (đổi total thành unpaid): `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
11. Lệnh chỉ đọc, sổ quỹ không đổi: sau khi chạy các lệnh ở tiêu chí 1 đến 10, `git status --short data/` → không in dòng nào → mã thoát 0.
12. Phần cũ không đổi: `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`; `node src/app.js total 2026-10` → `Tháng 10/2026: thu 500.000 đ, chi 80.000 đ (6 khoản)`; `npm test` → không test nào hỏng; cả ba lệnh mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc (chị Linh tự nhắn; lệnh chỉ in ra màn hình).
- Ghi hay sửa sổ quỹ: lệnh không ghi gì vào `data/`.
- Chuyển tiền nộp dư sang tháng sau (ví dụ Linh nộp dư 50.000 đ tháng 11 không được tính cho tháng 12).
- Tính theo ngày vào, ngày rời nhóm: chỉ xét `active` lúc chạy lệnh.
- Giao diện web.
- Thêm phần người chưa nộp vào lệnh `total`.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES`, `entriesOfMonth` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; agent không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
