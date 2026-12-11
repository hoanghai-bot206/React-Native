BÀI TẬP 02 – NOTEBOOK APP
1. Thông tin bài tập

Tên ứng dụng: NotebookApp

Môn học: React Native

Bài tập: Bài 02 – Quản lý ghi chú

Framework: React Native (Expo)

Thư viện lưu trữ: expo-file-system

2. Link ứng dụng Expo

Expo: https://snack.expo.dev/@hoanghai0501/notebookapp

3. Các chức năng đã thực hiện

Thêm ghi chú mới.

Chỉnh sửa thông tin ghi chú.

Xóa ghi chú.

Tìm kiếm ghi chú theo mã, tiêu đề, nội dung và danh mục.

Hiển thị danh sách ghi chú bằng FlatList.

Quản lý thông tin gồm mã, tiêu đề, nội dung, danh mục và ngày cập nhật.

Lưu danh sách ghi chú vào tệp notes.json.

Đọc dữ liệu từ tệp khi khởi động ứng dụng.

Sao lưu dữ liệu vào tệp notes-backup.json.

Khôi phục dữ liệu từ tệp sao lưu.

Hiển thị số lượng ghi chú theo từng danh mục.

Kiểm tra trường hợp tệp không tồn tại.

Xử lý dữ liệu JSON không hợp lệ.

Tạo 10 ghi chú để kiểm thử chức năng sao lưu và khôi phục.

4. Các thành phần giao diện
4.1. Giao diện chính – Danh sách ghi chú

<img width="332" height="533" alt="image" src="https://github.com/user-attachments/assets/433265f2-20d8-4b0f-b531-3aaf22a5ed03" />

4.2. Giao diện thêm ghi chú

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/036fd0d1-df0e-451d-bae7-f0d5383b4476" />

4.3. Giao diện chỉnh sửa ghi chú

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/9a70eadd-1eb8-4fb0-b0e3-bd572b3bef4f" />

4.4. Giao diện xóa ghi chú

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/907d15b8-ad1b-4df3-8f7c-0cd29510da10" />

4.5. Giao diện tìm kiếm ghi chú

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/0a862e82-f5ef-4025-aafb-315e580f1a6f" />

4.6. Giao diện sao lưu dữ liệu

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/ef8e2c46-416d-4888-a0a9-0d14bcbd3bbd" />

4.7. Giao diện khôi phục dữ liệu

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/382fb444-e0b0-41d7-a1bc-fd458cae90c6" />

5. Kiểm thử ứng dụng

Tạo 10 ghi chú để kiểm tra chức năng quản lý dữ liệu.

Thực hiện sao lưu toàn bộ 10 ghi chú.

Xóa toàn bộ dữ liệu ghi chú hiện tại.

Thực hiện khôi phục dữ liệu từ tệp notes-backup.json.

Kiểm tra danh sách sau khi khôi phục.

Kết quả mong đợi: Khôi phục đầy đủ 10 ghi chú và thống kê danh mục chính xác.

5.1. Kết quả sau khi tạo 10 ghi chú

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/f9d44a67-9fe0-4cb3-a24e-a0c22b3ef189" />

5.2. Kết quả sau khi khôi phục dữ liệu

<img width="871" height="1884" alt="image" src="https://github.com/user-attachments/assets/3b344bad-8676-428d-9f5f-f7e6c6fc6180" />
