
# BÀI TẬP 05 - DEVICE STATE APP

## 1. Thông tin bài tập

- Môn học: React Native
- Bài tập: Bt05
- Tên ứng dụng: DeviceStateApp
- Công nghệ: React Native, Expo
- Thư viện: @react-native-community/netinfo

## 2. Link ứng dụng Expo

https://snack.expo.dev/@hoanghai0501/devicestateapp

## 3. Các chức năng

- Hiển thị trạng thái hoạt động ứng dụng.
- Theo dõi Foreground và Background.
- Hiển thị trạng thái kết nối mạng.
- Hiển thị loại kết nối Wi-Fi, Cellular, Ethernet.
- Màu xanh khi có kết nối mạng.
- Màu đỏ khi mất kết nối mạng.
- Ghi nhận thời gian chuyển Background.
- Ghi nhận thời gian quay lại Foreground.
- Hiển thị lịch sử 5 sự kiện gần nhất.
- Tự động cập nhật thông tin.
- Hủy Listener khi Component unmount.

## 4. Các Component

### StatusCard
Hiển thị trạng thái ứng dụng và trạng thái mạng.

### EventHistory
Hiển thị lịch sử 5 sự kiện gần nhất.

## 5. Các dòng code quan trọng

### Theo dõi trạng thái ứng dụng

AppState.addEventListener('change', callback);

### Theo dõi mạng

NetInfo.addEventListener(callback);

### Lấy trạng thái mạng ban đầu

NetInfo.fetch();

### Hủy Listener

appStateSubscription.remove();
unsubscribeNetInfo();

### Giới hạn 5 sự kiện

[event, ...previousEvents].slice(0, 5);

## 6. Hình ảnh giao diện

### 6.1. Giao diện chính
<img width="305" height="700" alt="image" src="https://github.com/user-attachments/assets/4eb46817-00cf-406d-bfa7-868651841c4a" />

### 6.2. Trạng thái có kết nối mạng
<img width="268" height="94" alt="image" src="https://github.com/user-attachments/assets/06d843a3-1eb5-4898-be58-6034df2433ad" />

### 6.3. Trạng thái mất kết nối mạng
<img width="405" height="149" alt="image" src="https://github.com/user-attachments/assets/5a864ceb-f5ef-42f1-a057-7e6ababdf3ad" />

### 6.4. Trạng thái Foreground
<img width="406" height="151" alt="image" src="https://github.com/user-attachments/assets/c7999ee3-cf82-4aa0-915b-1d6120afdff7" />

### 6.5. Lịch sử sự kiện
<img width="419" height="365" alt="image" src="https://github.com/user-attachments/assets/7c28da4d-c036-4084-ac77-c945333716d8" />
