# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt và đã commit. Mỗi bước có ô đánh dấu (`- [ ]`). Làm xong một task thì dừng, báo Nam đọc diff; Nam tự commit (AGENTS.md: agent không tự commit). Chưa sang task sau khi Nam chưa duyệt.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in những người đang trong nhóm chưa nộp đủ quỹ của một tháng, kèm số còn thiếu, để chị Linh nhắn nhắc.

**Architecture:** Thêm `src/dues.js` (phần tính toán, theo AGENTS.md: lệnh mới tính trong tệp riêng ở `src/`). `src/app.js` chỉ đọc đối số, gọi hàm, in và đặt mã thoát. Dữ liệu `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm), test bằng `node:test` qua `npm test`.

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`).
- Tháng, tiền, tên: gọi `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn, không viết hàm mới cho các việc này; mức quỹ lấy `MONTHLY_DUES`, khoản của tháng lấy bằng `entriesOfMonth` (`src/ledger.js`).
- `src/app.js` không tính toán; lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/`, kể cả khi chạy thử; không cài thêm gói npm.
- `npm test` phải qua hết sau mỗi task.
- Agent không tự commit: xong mỗi task thì dừng để Nam đọc diff, Nam commit.
- Chạy mọi lệnh khi đứng trong `group-fund`.

---

### Task 1: Tính số còn thiếu của từng người trong `src/dues.js`

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`); `samePerson` (`src/people.js`).
- Produces: `owingMembers(entries, members, month) -> Array<{ name, missing }>` trong `src/dues.js` (`month` do `parseMonth` trả về).

- [ ] **Step 1: Viết test trước** trong `test/dues.test.js`, trên sổ thật (`loadEntries()`, `loadMembers()`):
  - tháng `2026-11` → `[{ name: 'Nam', missing: 100000 }, { name: 'Hà', missing: 50000 }]` (Bình cộng dồn `bình ` + `Bình`; khoản chi của Linh không trừ; An `active: false` bị bỏ);
  - tháng `2026-10` → `[]`.

- [ ] **Step 2: Viết `owingMembers`**: chỉ lấy thành viên `active: true`, theo thứ tự trong `data/members.json`; phần đã nộp = tổng các khoản số dương của tháng (`entriesOfMonth`) có tên khớp theo `samePerson`; ai nộp dưới `MONTHLY_DUES` thì trả `{ name (như trong members.json), missing: MONTHLY_DUES - đã nộp }`.

- [ ] **Step 3: Kiểm**

Run: `npm test`
Expected: mã thoát 0, không test nào hỏng (6 test cũ và các test mới cho owingMembers đều pass).

Run: `git status --short data/`
Expected (mã thoát 0): không in dòng nào.

- [ ] **Step 4: Dừng, báo Nam đọc diff** (Nam tự commit).

### Task 2: Nối lệnh `unpaid` cho tháng có người còn thiếu và tháng mọi người nộp đủ

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `owingMembers` (Task 1); `monthLabel` (`src/month.js`); `vnd` (`src/format.js`); `MONTHLY_DUES`.
- Produces: `unpaidLines(entries, members, month) -> string[]` trong `src/dues.js`; nhánh `unpaid` trong `src/app.js` (tháng đúng dạng) in từng dòng bằng `console.log`, mã thoát 0.

- [ ] **Step 1: Viết `unpaidLines`**: có người còn thiếu thì dòng đầu `Tháng <MM/YYYY>: <số người> người chưa nộp đủ (mức 100.000 đ)`, rồi mỗi người `- <tên>: còn thiếu <vnd(missing)>`; không ai thiếu thì một dòng `Tháng <MM/YYYY>: mọi người đã nộp đủ.`. Thêm test cho hai dạng này vào `test/dues.test.js`.

- [ ] **Step 2: Sửa `src/app.js`**: lệnh `unpaid` đọc tháng bằng `parseMonth`, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng, trả 0. Chưa xử lý thiếu tháng, sai dạng (Task 4).

- [ ] **Step 3: Kiểm**

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0):
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `npm test`
Expected: mã thoát 0, không test nào hỏng.

- [ ] **Step 4: Dừng, báo Nam đọc diff** (Nam tự commit).

### Task 3: Tháng chưa có khoản nộp nào trong sổ

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `monthLabel`.
- Produces: `unpaidLines` trả đúng một dòng `Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.` khi tháng không có khoản số dương nào (khoản chi không tính là khoản nộp).

- [ ] **Step 1: Viết test** cho tháng `2026-12` (sổ thật chưa có khoản nào) rồi sửa `unpaidLines`: kiểm trường hợp này trước khi tính người còn thiếu.

- [ ] **Step 2: Kiểm**

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0):
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `npm test`
Expected: mã thoát 0, không test nào hỏng.

- [ ] **Step 3: Dừng, báo Nam đọc diff** (Nam tự commit).

### Task 4: Báo lỗi khi thiếu tháng hoặc tháng sai dạng

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (trả `null` khi sai dạng).
- Produces: nhánh `unpaid` in lỗi bằng `console.error` đúng câu của lệnh `total` (câu cách dùng đổi `total` thành `unpaid`), mã thoát 1.

- [ ] **Step 1: Sửa `src/app.js`**: thiếu tháng thì in `Cách dùng: node src/app.js unpaid <YYYY-MM>`; `parseMonth` trả `null` thì in `Tháng không hợp lệ: <chữ đã gõ> (cần dạng YYYY-MM, ví dụ 2026-11)`; cả hai trả 1.

- [ ] **Step 2: Kiểm**

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js unpaid 11/2026`
Expected (mã thoát 1): `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `npm test`
Expected: mã thoát 0, không test nào hỏng.

- [ ] **Step 3: Dừng, báo Nam đọc diff** (Nam tự commit).

### Task 5: Kiểm phần cũ không đổi và sổ quỹ không bị ghi

**Files:**
- Không tạo, không sửa tệp nào (chỉ chạy lệnh).

**Interfaces:**
- Consumes: lệnh `total`, `npm test`, `data/`.
- Produces: không có mã mới; bằng chứng cho tiêu chí 11, 12 của spec.

- [ ] **Step 1: Kiểm lệnh `total` in như trước**

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `node src/app.js total 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: thu 500.000 đ, chi 80.000 đ (6 khoản)`

- [ ] **Step 2: Kiểm test và sổ quỹ**

Run: `npm test`
Expected: mã thoát 0, không test nào hỏng.

Run: `git status --short data/`
Expected (mã thoát 0): không in dòng nào.

- [ ] **Step 3: Dừng, báo Nam đọc diff và kết quả các lệnh trên** (Nam tự commit).
