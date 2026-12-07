
# BÀI TẬP 06 - OFFLINE NOTE APP

## 1. Thông tin bài tập

- Môn học: React Native
- Bài tập: Bt06
- Tên ứng dụng: OfflineNoteApp
- Công nghệ: React Native, Expo
- Lưu trữ: AsyncStorage

## 2. Link ứng dụng Expo

https://snack.expo.dev/@hoanghai0501/offlinenoteapp

## 3. Các chức năng

- Thêm ghi chú.
- Sửa ghi chú.
- Xóa ghi chú.
- Tìm kiếm ghi chú.
- Phân loại ghi chú.
- Đánh dấu ghi chú quan trọng.
- Tự động lưu bản nháp khi chuyển Background.
- Khôi phục bản nháp khi mở lại ứng dụng.
- Sao chép nội dung bằng Clipboard.
- Dán nội dung từ Clipboard.
- Vuốt trái để xóa ghi chú.
- Vuốt phải để đánh dấu quan trọng.
- Xác nhận trước khi xóa.
- Lưu dữ liệu lâu dài bằng AsyncStorage.
- Hỗ trợ sử dụng ngoại tuyến.

## 4. Các API sử dụng

### AsyncStorage
Lưu và đọc danh sách ghi chú, bản nháp.

### AppState
Theo dõi trạng thái Foreground và Background.

### Clipboard
Sao chép và dán nội dung ghi chú.

### Keyboard
Ẩn bàn phím khi cần thiết.

### PanResponder
Xử lý thao tác vuốt ghi chú.

### Alert
Hiển thị thông báo và xác nhận xóa.

## 5. Các Component

### NoteItem
Hiển thị từng ghi chú và xử lý thao tác vuốt.

### App
Quản lý danh sách, tìm kiếm, phân loại,
lưu trữ và chỉnh sửa ghi chú.

## 6. Các dòng code quan trọng

### Lưu ghi chú

AsyncStorage.setItem(
  NOTES_KEY,
  JSON.stringify(newNotes)
);

### Đọc ghi chú

AsyncStorage.getItem(NOTES_KEY);

### Lưu bản nháp

AsyncStorage.setItem(
  DRAFT_KEY,
  JSON.stringify(draftRef.current)
);

### Theo dõi trạng thái ứng dụng

AppState.addEventListener('change', callback);

### Sao chép Clipboard

Clipboard.setStringAsync(content);

### Dán Clipboard

Clipboard.getStringAsync();

### Ẩn bàn phím

Keyboard.dismiss();

### Xử lý thao tác vuốt

PanResponder.create({...});

## 7. Hình ảnh giao diện

### 7.1. Giao diện chính
<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/2238bd00-71fd-4da0-8ffa-022bcc7402a6" />

### 7.2. Giao diện thêm ghi chú
<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/e58a5e8c-ed1a-4836-8d8b-3033902fea55" />

### 7.3. Giao diện chỉnh sửa ghi chú
<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/ff68c889-cd8b-414a-bef9-95cd5a2055e6" />

### 7.4. Giao diện ghi chú quan trọng
<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/4a153950-0c99-437c-8163-9c5dcf5b8486" />

### 7.5. Hộp thoại xác nhận xóa
<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/cf1a7e42-673f-4859-91a6-c7611a99f6a2" />
