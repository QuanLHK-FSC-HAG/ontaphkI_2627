# Ôn tập cuối HK1 - Tổ KHTN

Học liệu tương tác ôn tập cuối học kỳ 1 của Tổ Khoa học tự nhiên, Trường TH, THCS & THPT FPT Hậu Giang.

## Nội dung

- 22 môn thuộc khối 6, 7, 8, 10, 11, kèm PDF đề cương và đáp án gốc trong thư mục `assets/`.
- Mỗi môn gồm: **Học nhanh**, **Luyện câu hỏi**, **Xem đáp án** và **Làm bộ đề** ngẫu nhiên, hiện số câu từng phần, thời gian và tổng điểm.
- Làm bộ đề có đồng hồ đếm ngược, hết giờ tự nộp; phần tự luận học sinh đối chiếu đáp án mẫu rồi tự nhập điểm từng câu để cộng tổng.
- Trước khi làm bài có cảnh báo giám sát: rời màn hình từ 3 giây được ghi nhận 1 lượt vi phạm, bong bóng nổi đếm số lượt trong lúc làm bài và kết quả cuối hiển thị số lượt vi phạm.
- Công thức Toán, Hóa học và Vật lí hiển thị bằng KaTeX đóng gói sẵn trong `assets/katex/`; hình vẽ gốc từ PDF nằm trong `assets/fig/`, biểu đồ và bảng số liệu dựng đúng theo từng câu.

## Chạy và triển khai

Trang tĩnh thuần (HTML/CSS/JavaScript), không cần build, không cần máy chủ dữ liệu.

- Mở trực tiếp `index.html`, hoặc phục vụ thư mục này bằng bất kỳ máy chủ tĩnh nào.
- **Vercel:** import repo này, giữ nguyên cài đặt mặc định (không có lệnh build, thư mục gốc là thư mục xuất bản).
- **GitHub Pages:** bật Pages từ nhánh chính, thư mục gốc (`/`); file `.nojekyll` đã có sẵn.

## Cấu trúc

```
index.html   Trang chính (toàn bộ giao diện, dữ liệu câu hỏi và logic làm bài)
assets/      44 PDF đề cương và đáp án của 22 môn
assets/fig/  27 hình vẽ gốc trích từ PDF, gắn đúng câu hỏi/đáp án
assets/katex/ KaTeX (CSS, JS và font) hiển thị công thức, chạy ngoại tuyến
.nojekyll    Phục vụ GitHub Pages
```

Designed by QuanLHK with AI
