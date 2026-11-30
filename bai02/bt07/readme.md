BÀI TẬP 07 – BOOKING APP

1. Thông tin bài tập

Tên ứng dụng: BookingApp

Môn học: Lập trình ứng dụng di động React Native

Bài thực hành: Bt07

Công nghệ: React Native, Expo, React Navigation
2. Link ứng dụng Expo

https://snack.expo.dev/@hoanghai0501/bookingapp

4. Mô tả ứng dụng

BookingApp là ứng dụng đặt lịch dịch vụ giả lập, cho phép người dùng lựa chọn dịch vụ, xem thông tin chi tiết, chọn ngày giờ và xác nhận lịch hẹn.

Các chức năng chính

Hiển thị banner và danh sách dịch vụ.

Xem chi tiết dịch vụ.

Chọn ngày đặt lịch.

Chọn khung giờ.

Nhập tên khách hàng.

Xác nhận thông tin đặt lịch.

Quay lại để chỉnh sửa lịch hẹn.

5. Các màn hình của ứng dụng

5.1. HomeScreen

Hiển thị banner quảng cáo.

Hiển thị danh sách dịch vụ.

Mỗi dịch vụ có tên, hình ảnh, thời lượng và giá.

Hình ảnh giao diện:

<img width="316" height="470" alt="image" src="https://github.com/user-attachments/assets/6b03006b-1e7d-41d6-a460-a7b52e6fe5f8" />


5.2. ServiceDetailScreen

Hiển thị hình ảnh dịch vụ.

Hiển thị tên, mô tả, thời lượng và giá.
Có nút Đặt lịch ngay.

Hình ảnh giao diện:


<img width="313" height="565" alt="image" src="https://github.com/user-attachments/assets/f1ee882f-32f0-4ab0-a4dd-2e5d52db096f" />


5.3. BookingScreen

Nhập tên khách hàng bằng TextInput.

Chọn ngày bằng DateSelector.

Chọn giờ bằng TimeSlot.

Nhấn Xác nhận để chuyển sang màn hình tiếp theo.

Hình ảnh giao diện:


<img width="316" height="593" alt="image" src="https://github.com/user-attachments/assets/f3e0d13e-ae2a-4a9e-a665-bf94089cbf64" />


5.4. ConfirmationScreen

Hiển thị thông báo đặt lịch thành công.

Hiển thị thông tin dịch vụ.

Hiển thị tên khách hàng, ngày và giờ.

Cho phép quay lại chỉnh sửa hoặc về trang chủ.

Hình ảnh giao diện:

<img width="312" height="554" alt="image" src="https://github.com/user-attachments/assets/0e9b4a8b-95ba-483d-88ef-ea69390f08b4" />


6. Các component được sử dụng
7. 
ServiceCard

Hiển thị thông tin từng dịch vụ.

Sử dụng props để nhận dữ liệu dịch vụ.

Sử dụng Pressable để xử lý sự kiện nhấn.

DateSelector

Hiển thị danh sách ngày.

Cho phép chọn ngày đặt lịch.

Sử dụng useState để lưu trạng thái.

TimeSlot

Hiển thị các khung giờ.

Cho phép lựa chọn giờ phù hợp.

BookingSummary

Tổng hợp thông tin đặt lịch.

Hiển thị dịch vụ, khách hàng, ngày, giờ và giá tiền.

9. Kỹ thuật sử dụng

React Native và Expo.

Stack Navigation.

Truyền tham số giữa các màn hình bằng route.params.

useState quản lý trạng thái.

TextInput nhập dữ liệu.

Pressable xử lý sự kiện.

Props truyền dữ liệu giữa các component.
