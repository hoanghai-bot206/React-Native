# BÀI TẬP 03 – STUDENT APP

1. Thông tin bài tập

Tên ứng dụng: StudentApp

Môn học: React Native

Bài tập: BT03 – Quản lý sinh viên

Framework: React Native (Expo)

Thư viện cơ sở dữ liệu: expo-sqlite

Ngôn ngữ: JavaScript

2. Link ứng dụng Expo

Tên bài nộp: StudentApp

Expo Snack: https://snack.expo.dev/@hoanghai0501/studentapp

3. Các chức năng đã thực hiện

3.1. Quản lý lớp học

Thêm lớp học mới.

Chỉnh sửa tên lớp học.

Xóa lớp học.

Hiển thị danh sách lớp học.

3.2. Quản lý sinh viên

Thêm sinh viên mới.

Chỉnh sửa thông tin sinh viên.

Xóa sinh viên.

Hiển thị danh sách sinh viên.

Quản lý mã sinh viên, họ tên, email, số điện thoại và điểm.

3.3. Tìm kiếm và sắp xếp

Tìm kiếm sinh viên theo mã.

Tìm kiếm sinh viên theo họ tên.

Lọc sinh viên theo lớp học.

Sắp xếp theo họ tên.

Sắp xếp theo điểm.

3.4. Thống kê

Hiển thị số lượng sinh viên của từng lớp.

Tính điểm trung bình của từng lớp.

3.5. Lưu trữ dữ liệu

Sử dụng SQLite để lưu dữ liệu.

Tạo hai bảng classes và students.

Thiết lập quan hệ một–nhiều giữa lớp học và sinh viên.

Sử dụng truy vấn SQL có tham số.

Dữ liệu được lưu trong cơ sở dữ liệu để sử dụng lại khi mở ứng dụng.

4. Các thành phần giao diện

4.1. Giao diện chính

Màn hình chính của ứng dụng StudentApp gồm các chức năng Sinh viên, Lớp học và Thống kê.

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/64e8f31a-63b0-4f9f-aa1b-ec2d7c40e69e" />

4.2. Giao diện quản lý sinh viên

Hiển thị danh sách sinh viên và các thao tác thêm, sửa, xóa.

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/a1026cf7-b09b-47d8-a7ea-37880b7d0dff" />

4.3. Giao diện thêm sinh viên

Biểu mẫu nhập mã sinh viên, họ tên, lớp học, email, số điện thoại và điểm.

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/90cdef70-9ca9-49f4-81b5-0f97dee47fd7" />

4.4. Giao diện tìm kiếm và lọc sinh viên

Cho phép tìm kiếm theo mã, họ tên và lọc theo lớp học.

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/adb1b855-ecee-4591-9183-7445107ddff8" />

4.5. Giao diện quản lý lớp học

Hiển thị danh sách lớp và các chức năng thêm, sửa, xóa lớp học.

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/c9779114-2db4-4bc7-b892-3b108a7fe298" />

4.6. Giao diện thống kê

Hiển thị số lượng sinh viên và điểm trung bình của từng lớp.

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/1e95add0-8fd7-4d19-81f6-64f81985e7fa" />

5. Kiểm thử ứng dụng

Các nội dung cần kiểm tra:

Thêm ít nhất 3 lớp học.
Thêm ít nhất 20 sinh viên.
Sửa thông tin lớp học và sinh viên.
Xóa lớp học và sinh viên.
Kiểm tra không cho phép trùng mã sinh viên.
Tìm kiếm sinh viên theo mã và họ tên.
Lọc sinh viên theo lớp học.
Sắp xếp theo họ tên và điểm.
Kiểm tra số lượng sinh viên và điểm trung bình.
Đóng và mở lại ứng dụng để kiểm tra dữ liệu SQLite.

