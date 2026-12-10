# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: (điền tên của bạn)
- Lớp: (điền lớp của bạn)
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Không dùng Antigravity - tự implement trực tiếp
- Cài đặt hỏi trước đã bật: Không áp dụng
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list` > `../ban_luu.txt` | #1 [x] Đặt phòng họp\n#2 [ ] Gửi lịch demo |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | 8/8 tình huống đạt |
| Sau khi agent xong: bản sau | `node todo.js list` > `../ban_sau.txt` | #1 [x] Đặt phòng họp\n#2 [ ] Gửi lịch demo |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | (không có output - hai bản giống nhau) |
| Xem agent đã sửa gì | `git diff --stat` | todo.js | 16 ++++++++++++++-- (1 file changed) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` sau khi implement | 8/8 đạt. Tất cả tình huống pass: lệnh cũ vẫn đúng, undone mở lại việc đã xong, list hiện [ ], chỉ đụng việc chỉ định, và các trường hợp lỗi (số không có, không phải số, thiếu số, việc chưa xong) đều báo lỗi đúng |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ đụng 1 tệp: `todo.js` (đúng theo yêu cầu). Thêm 14 dòng, sửa 2 dòng |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2` | `undone 1` in "Đã mở lại #1: Đặt phòng họp" và list hiện [ ]; `undone 2` báo lỗi "Việc #2 chưa xong." với exit code 1 (đúng) |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone` được thêm vào `todo.js` theo mẫu hàm `done` | Giữ | Implement đúng theo yêu cầu, pass hết test |
| Thêm `undone` vào object `commands` và cập nhật usage message | Giữ | Cần thiết để lệnh hoạt động |
| Kiểm tra `if (!task.done)` để báo lỗi khi undone việc chưa xong | Giữ | Yêu cầu chi tiết số 1: chỉ áp dụng cho việc đã xong |
| Không có tệp nào ngoài `todo.js` bị sửa | Giữ | Đúng theo yêu cầu "chỉ sửa todo.js" |

## 4. Số liệu

- Số lượt em gửi cho agent: 0 (tự implement trực tiếp, không dùng Antigravity)
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: không
