
# BÀI TẬP 04 - PROFILE APP

## 1. Thông tin bài tập

- Môn học: React Native
- Bài tập: Bt04
- Tên ứng dụng: ProfileApp
- Công nghệ: React Native, Expo
- Thư viện: AsyncStorage

## 2. Link ứng dụng Expo

https://snack.expo.dev/@hoanghai0501/profileapp

## 3. Chức năng ứng dụng

- Nhập mã sinh viên.
- Nhập họ tên.
- Nhập lớp.
- Nhập email.
- Nhập sở thích.
- Kiểm tra dữ liệu bắt buộc.
- Kiểm tra định dạng email.
- Lưu thông tin bằng AsyncStorage.
- Tự động đọc dữ liệu khi mở lại ứng dụng.
- Cập nhật hồ sơ sinh viên.
- Xóa hồ sơ có hộp thoại xác nhận.

## 4. Các Component

### ProfileInput
Component nhập thông tin sinh viên.

### ProfileCard
Component hiển thị hồ sơ đã lưu.

## 5. Các dòng code quan trọng

### Lưu dữ liệu

AsyncStorage.setItem(
  STORAGE_KEY,
  JSON.stringify(newProfile)
);

### Đọc dữ liệu

AsyncStorage.getItem(STORAGE_KEY);

### Cập nhật dữ liệu

AsyncStorage.setItem(
  STORAGE_KEY,
  JSON.stringify(newProfile)
);

### Xóa dữ liệu

AsyncStorage.removeItem(STORAGE_KEY);

### Tự động đọc dữ liệu

useEffect(() => {
  loadProfile();
}, []);

## 6. Hình ảnh giao diện

### 6.1. Giao diện nhập hồ sơ
<img width="317" height="662" alt="image" src="https://github.com/user-attachments/assets/b23c9446-96d6-48f0-8912-7e57b0cf20ef" />

### 6.2. Giao diện lưu hồ sơ thành công
<img width="318" height="718" alt="image" src="https://github.com/user-attachments/assets/5ff6f9f1-8ff7-4887-825e-e3ff4e30872e" />

### 6.3. Giao diện hiển thị hồ sơ
<img width="325" height="211" alt="image" src="https://github.com/user-attachments/assets/d3024b7c-516e-465e-a2ab-9b843d1972dd" />

### 6.4. Giao diện cập nhật hồ sơ
<img width="306" height="729" alt="image" src="https://github.com/user-attachments/assets/4793f4cc-31c5-4be8-a10a-79b44383c3d9" />

### 6.5. Hộp thoại xác nhận xóa
<img width="321" height="716" alt="image" src="https://github.com/user-attachments/assets/a205573b-c35b-4592-be29-6267bc23f56c" />
