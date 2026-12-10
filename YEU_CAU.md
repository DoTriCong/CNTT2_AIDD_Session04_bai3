# Yêu cầu: lệnh undone

Thêm lệnh `undone` vào app Todo dòng lệnh.

## Cách gọi

```text
node todo.js undone <số>
```

## Việc cần làm

- Đánh dấu việc đã xong trở lại thành chưa xong
- In ra: `Đã mở lại #<số>: <tên việc>`

## Yêu cầu chi tiết

1. **Chỉ áp dụng cho việc đã xong**: Nếu việc chưa xong (done = false), lệnh phải báo lỗi, không thay đổi dữ liệu
2. **Số việc phải hợp lệ**: 
   - Phải là một số nguyên dương
   - Phải tồn tại trong danh sách việc
   - Nếu không hợp lệ: in một dòng lý do, mã thoát 1, giữ nguyên dữ liệu
3. **Chỉ đụng việc được chỉ định**: Các việc khác giữ nguyên trạng thái
4. **Sau khi undone**: Lệnh `list` phải hiển thị `[ ]` thay vì `[x]` cho việc đó
5. **Giữ nguyên các lệnh cũ**: Các lệnh `add`, `list`, `done` vẫn hoạt động đúng như trước

## Chỉ sửa tệp

Chỉ được sửa tệp `todo.js`. Không thêm tệp mới, không sửa tệp khác.
