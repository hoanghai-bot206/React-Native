BÀI TẬP 09 – REACT NATIVE FLASHCARD APP

1. Thông tin bài tập

Tên ứng dụng: FlashCardApp

Môn học: React Native

Bài tập: Bt09

Chủ đề: Xây dựng ứng dụng học từ vựng bằng Flashcard.

Công nghệ: React Native, Expo, Animated API.

2. Link ứng dụng Expo

Tên ứng dụng: FlashCardApp

Link Expo: https://snack.expo.dev/@hoanghai0501/flashcardapp

3. Giới thiệu ứng dụng

FlashCardApp là ứng dụng học từ vựng tiếng Anh thông qua phương pháp Flashcard.

Ứng dụng cho phép người dùng:

Chọn bộ từ vựng muốn học.

Xem từ tiếng Anh và nghĩa tiếng Việt.

Nhấn vào Flashcard để lật thẻ bằng hiệu ứng động.

Chuyển đổi giữa các thẻ bằng nút Tiếp theo và Quay lại.

Theo dõi tiến độ học tập.

Đánh dấu từ đã nhớ hoặc cần ôn tập.

Xem kết quả sau khi hoàn thành bộ từ vựng.

4. Các component được sử dụng

4.1. DeckCard

Hiển thị danh sách bộ từ vựng.

Hiển thị tên, mô tả và số lượng từ.

Cho phép chọn bộ từ vựng.

4.2. Flashcard

Hiển thị từ tiếng Anh.

Hiển thị nghĩa tiếng Việt.

Sử dụng Animated API để tạo hiệu ứng lật thẻ 3D.

Sử dụng Animated.Value, Animated.timing và interpolate.

4.3. ProgressBar

Hiển thị tiến độ học tập.

Cập nhật số lượng thẻ đã học.

Sử dụng Animated.timing để tạo hiệu ứng thanh tiến độ.

4.4. StudyControls

Nút Đã nhớ.

Nút Cần ôn tập.

Nút Tiếp theo.

Nút Quay lại.

4.5. ResultSummary

Hiển thị thông báo hoàn thành.

Thống kê số từ đã nhớ.

Thống kê số từ cần ôn tập.

Sử dụng Animated.spring để tạo hiệu ứng xuất hiện.


5. Hình ảnh giao diện ứng dụng

5.1. Màn hình chọn bộ từ vựng

<img width="295" height="656" alt="image" src="https://github.com/user-attachments/assets/997466bb-3cc3-42d9-aef4-4ae326f9385e" />


5.2. Màn hình Flashcard

<img width="313" height="654" alt="image" src="https://github.com/user-attachments/assets/76f7e842-e7eb-4051-aae7-686e270b5b30" />


5.3. Màn hình sau khi lật thẻ

<img width="312" height="644" alt="image" src="https://github.com/user-attachments/assets/4387faf0-039f-4280-b933-b7b91679234d" />


5.4. Màn hình tiến độ học tập

<img width="305" height="162" alt="image" src="https://github.com/user-attachments/assets/ec7c4cd7-884a-4ecc-a917-d7add1e26814" />


5.5. Màn hình kết quả hoàn thành

<img width="318" height="642" alt="image" src="https://github.com/user-attachments/assets/fd849360-967b-423c-b261-42f8f0446295" />

