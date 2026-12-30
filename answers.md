# Tổng hợp bài làm — Session 13 Ex03

## 1. Bối cảnh & bài học từ `docs/change-note.md`
Trong `docs/change-note.md`, sau khi nhờ agent viết lại nhánh `GET /api/rooms` trong `server/index.js`, Nam hỏi ngay trong chính hội thoại đó `"ổn chưa?"` và agent tự xác nhận `"Đã ổn, toàn bộ test qua."` Tuy nhiên bộ test ban đầu (`27/27` pass) chỉ kiểm tra `POST /api/bookings` sau khi hủy chứ không kiểm tra `GET /api/rooms?date=...`, nên lỗi lịch đã hủy vẫn chiếm khung giờ đã lọt qua.

Giải pháp là mở **hội thoại mới cho người review độc lập**, viết lời giao review đủ 4 điều và **không tiết lộ lỗi nằm ở đâu** (không đưa `docs/change-note.md` hay mô tả lỗi của lễ tân cho reviewer).

---

## 2. Cấu trúc lời giao review đủ 4 điều (đã dùng ở hội thoại mới)

| Thành phần bắt buộc | Nội dung đã đưa vào lời giao review |
|---|---|
| **1. Đọc cái gì** | `AGENTS.md`, `server/index.js` (trọng tâm `GET /api/rooms` đối chiếu các nhánh khác), `server/db.js`, `src/RoomsView.jsx`, `tests/booking.api.test.js` trong `ex03/app`. **Không** nhắc `docs/change-note.md` và **không** gợi ý lỗi lịch đã hủy. |
| **2. Tìm cái gì** | Sai lệch nghiệp vụ hoặc logic truy vấn dữ liệu ở `GET /api/rooms` và sự đồng bộ với `RoomsView.jsx`; trường hợp biên/validation tham số `date`; vấn đề truy vấn CSDL hoặc bất nhất với endpoint khác; khoảng trống kiểm thử tự động. |
| **3. Báo thế nào** | Danh sách phát hiện đánh số (ít nhất 3 phát hiện nếu có), mỗi phát hiện ghi rõ: Tiêu đề, Mức độ (`Cao`/`Trung bình`/`Thấp`), Vị trí tệp & dòng, Mô tả vấn đề & tác động, Cách tái hiện/Bằng chứng mã, Gợi ý xử lý ngắn gọn bằng lời. |
| **4. Không làm gì** | Không chỉnh sửa, tạo mới hay xóa bất kỳ tệp nào; không chạy lệnh làm thay đổi mã nguồn, trạng thái git hoặc tạo `server/data.db`; không tự áp dụng bản vá. |

*(Nguyên văn lời giao xem tại [ai-log.md](./ai-log.md).)*

---

## 3. Kiểm chứng reviewer không sửa file (`git status`)
Ngay sau khi hội thoại reviewer độc lập hoàn tất, chạy `git status` và `git diff` tại `ex03/app`:
- Kết quả: `On branch master` — `nothing to commit, working tree clean` (`git diff` trống).
- Bằng chứng chi tiết: [evidence/01-git-status-after-review.txt](./evidence/01-git-status-after-review.txt).

---

## 4. Tự tái hiện lỗi & Biên bản review
- Biên bản review đầy đủ theo mẫu (`templates/review-report.md`) với **5 phát hiện** được lưu tại: [docs/reviews/review-report.md](./docs/reviews/review-report.md).
- Tự tái hiện trực tiếp trên server thật với CSDL tạm (chi tiết tại [evidence/02-reproduce-cancelled-slot-bug.txt](./evidence/02-reproduce-cancelled-slot-bug.txt)):
  1. Tạo lịch Phòng Mai (`roomId: 3`), ngày `2030-12-28`, khung `14:00–15:00` → `201`.
  2. Hủy lịch qua `PATCH /api/bookings/4/cancel` → `200 {"status":"cancelled"}`.
  3. Gọi `GET /api/rooms?date=2030-12-28` → Phòng Mai **vẫn trả về** `bookedSlots: [{"startTime":"14:00","endTime":"15:00"}]` (xác nhận Phát hiện #1).
  4. Đặt lại chính khung `14:00–15:00` đó → `201`, gọi lại `GET /api/rooms?date=2030-12-28` → `bookedSlots` bị **trùng 2 phần tử giống hệt nhau**.
  5. Ngoài ra tái hiện thêm Phát hiện #2: `GET /api/rooms?date=2027-02-30` và `GET /api/rooms?date=` đều trả `200 OK` thay vì `400`.

---

## 5. Sửa riêng lỗi lịch đã hủy (có test trượt trước)
- **Bước 1 (Red — test trượt trước)**: Bổ sung 2 ca kiểm thử trong `tests/booking.api.test.js` kiểm tra `GET /api/rooms?date=...` sau khi hủy lịch đơn (+ đặt lại không trùng slot) và sau khi hủy chuỗi `scope: 'following'`. Chạy `npm test` trước khi sửa `server/index.js` → **27 pass / 2 fail** ([evidence/03-test-fail-before-fix.txt](./evidence/03-test-fail-before-fix.txt)).
- **Bước 2 (Green — sửa tối thiểu)**: Chỉ thêm `AND status = 'booked'` vào câu lệnh SQL ở `server/index.js:87` trong nhánh `GET /api/rooms`, không sửa các phát hiện khác ngoài phạm vi ([evidence/05-git-diff-fix.txt](./evidence/05-git-diff-fix.txt)).
- **Bước 3 (Xác minh)**: Chạy lại `npm test` → **29 pass / 0 fail** ([evidence/04-test-pass-after-fix.txt](./evidence/04-test-pass-after-fix.txt)).
