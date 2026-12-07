
# BÀI TẬP 02 - CLIPBOARD APP

## 1. Thông tin bài tập
- Môn học: React Native
- Bài tập: Bt02
- Tên ứng dụng: ClipboardApp
- Công nghệ: React Native, Expo
- Thư viện: expo-clipboard

## 2. Link ứng dụng Expo

https://snack.expo.dev/@hoanghai0501/clipboardapp

## 3. Các chức năng ứng dụng

- Nhập nội dung văn bản.
- Sao chép văn bản vào Clipboard.
- Dán nội dung từ Clipboard.
- Xóa nội dung văn bản.
- Hiển thị nội dung được dán.
- Tự động ẩn bàn phím sau khi sao chép.
- Đếm số ký tự đang nhập.
- Kiểm tra trường hợp chưa nhập nội dung.

## 4. Các thành phần sử dụng

- View
- Text
- TextInput
- TouchableOpacity
- ScrollView
- SafeAreaView
- Alert

## 5. Các dòng code quan trọng

### Sao chép
Clipboard.setStringAsync(text);

### Dán
Clipboard.getStringAsync();

### Xóa
setText('');
setPastedText('');

### Ẩn bàn phím
Keyboard.dismiss();

### Đếm ký tự
text.length;

## 6. Hình ảnh giao diện

### 6.1. Giao diện chính
<img width="312" height="693" alt="image" src="https://github.com/user-attachments/assets/e012c32d-c504-49ae-9608-85d242775f1d" />

### 6.2. Giao diện nhập văn bản
<img width="308" height="690" alt="image" src="https://github.com/user-attachments/assets/4c0c7a62-d1af-4b59-b65b-3a5db9c4e56e" />

### 6.3. Giao diện sao chép và dán
<img width="312" height="678" alt="image" src="https://github.com/user-attachments/assets/fe871c09-7fa8-468f-9bcf-d0e80037a9d5" />

### 6.4. Thông báo khi chưa nhập nội dung
<img width="312" height="705" alt="image" src="https://github.com/user-attachments/assets/2b0c8455-30c3-4b63-a368-b3b7704420a0" />

