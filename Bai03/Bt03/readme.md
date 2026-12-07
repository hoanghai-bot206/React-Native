
# BÀI TẬP 03 - SCREEN APP

## 1. Thông tin bài tập
- Môn học: React Native
- Bài tập: Bt03
- Tên ứng dụng: ScreenApp
- Công nghệ: React Native, Expo
- Component: ProductCard

## 2. Link ứng dụng Expo
https://snack.expo.dev/@hoanghai0501/-screenapp

## 3. Các chức năng

- Hiển thị chiều rộng màn hình.
- Hiển thị chiều cao màn hình.
- Xác định chế độ ngang hoặc dọc.
- Hiển thị danh sách 6 sản phẩm.
- Màn hình hẹp hiển thị 1 cột.
- Màn hình rộng hiển thị 2 hoặc 3 cột.
- Tự động cập nhật khi thay đổi kích thước.
- Tách ProductCard thành component riêng.

## 4. Công nghệ sử dụng

- React Native
- Expo
- useWindowDimensions
- FlatList
- StyleSheet

## 5. Các đoạn code quan trọng

### Lấy kích thước màn hình

const { width, height } = useWindowDimensions();

### Xác định chiều màn hình

const isLandscape = width > height;

### Xác định số cột

if (width >= 900) {
  columns = 3;
} else if (width >= 550) {
  columns = 2;
} else {
  columns = 1;
}

### Hiển thị danh sách

FlatList với thuộc tính numColumns={columns}.

### Component sản phẩm

ProductCard.js

## 6. Hình ảnh giao diện

### 6.1. Giao diện màn hình dọc
<img width="327" height="714" alt="image" src="https://github.com/user-attachments/assets/5dea4480-f9d8-4d4b-8cdd-a81170976e01" />

### 6.2. Giao diện màn hình ngang
<img width="1884" height="871" alt="image" src="https://github.com/user-attachments/assets/1dff18c4-2409-4578-bacf-dabe12414b07" />


### 6.5. Component ProductCard
![ProductCard](./screenshots/product-card.png)
