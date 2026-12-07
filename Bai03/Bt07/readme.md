
# BÀI TẬP 07 - GPS APP

## 1. Thông tin bài tập

- Môn học: React Native
- Bài tập: Bt07
- Tên ứng dụng: GPSApp
- Công nghệ: React Native, Expo
- Thư viện: expo-location

## 2. Link ứng dụng Expo

https://snack.expo.dev/@hoanghai0501/gpsapp

## 3. Các chức năng

- Yêu cầu quyền truy cập vị trí.
- Hiển thị vĩ độ và kinh độ.
- Hiển thị độ chính xác GPS.
- Hiển thị thời gian ghi nhận vị trí.
- Bắt đầu hành trình.
- Kết thúc hành trình.
- Theo dõi vị trí GPS liên tục khi ứng dụng hoạt động.
- Tính tổng quãng đường di chuyển.
- Lưu lịch sử hành trình bằng AsyncStorage.
- Sao chép thông tin hành trình bằng Clipboard.
- Xử lý trường hợp từ chối quyền GPS.
- Theo dõi trạng thái ứng dụng bằng AppState.
- Hủy GPS Listener khi Component unmount.

## 4. Các API sử dụng

### expo-location
Yêu cầu quyền vị trí và theo dõi tọa độ GPS.

### AsyncStorage
Lưu và đọc lịch sử hành trình.

### AppState
Theo dõi trạng thái Foreground và Background.

### Clipboard
Sao chép thông tin hành trình.

### Alert
Thông báo và xác nhận kết thúc hành trình.

## 5. Các Component

### LocationCard
Hiển thị vĩ độ, kinh độ, độ chính xác
và thời gian ghi nhận vị trí.

### JourneyHistory
Hiển thị danh sách lịch sử hành trình
và chức năng sao chép thông tin.

### App
Quản lý GPS, quyền truy cập vị trí,
tính khoảng cách và lưu dữ liệu.

## 6. Các dòng code quan trọng

### Yêu cầu quyền GPS

Location.requestForegroundPermissionsAsync();

### Lấy vị trí hiện tại

Location.getCurrentPositionAsync();

### Theo dõi vị trí

Location.watchPositionAsync();

### Tính khoảng cách

calculateDistance(point1, point2);

### Lưu lịch sử

AsyncStorage.setItem(
  STORAGE_KEY,
  JSON.stringify(updatedJourneys)
);

### Đọc lịch sử

AsyncStorage.getItem(STORAGE_KEY);

### Theo dõi trạng thái ứng dụng

AppState.addEventListener('change', callback);

### Sao chép hành trình

Clipboard.setStringAsync(text);

### Hủy GPS Listener

watchRef.current.remove();

## 7. Hình ảnh giao diện

### 7.1. Giao diện chính
<img width="332" height="636" alt="image" src="https://github.com/user-attachments/assets/9352edbe-8c00-4280-831e-9473f7535edf" />

### 7.2. Giao diện vị trí hiện tại
<img width="411" height="314" alt="image" src="https://github.com/user-attachments/assets/e22030bc-7c85-4a79-a035-f1b40fdcae06" />

### 7.3. Giao diện theo dõi quãng đường
<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/dd962081-f8bb-44ae-b380-c32b7fa6a199" />

### 7.5. Hộp thoại kết thúc hành trình
<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/093efcb5-c334-4944-bca9-3a2133b2d20a" />

### 7.6. Giao diện lịch sử hành trình
<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/aa43dc4d-2d99-47c4-b330-b7470e6ce865" />

### 7.7. Thông báo từ chối quyền GPS
<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/dca51a6e-d1b3-4a56-ac0c-8785b78ff293" />

### 7.8. Giao diện sao chép thông tin
<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/91d3ef6a-544a-4e53-a5e8-af822170bd5d" />
