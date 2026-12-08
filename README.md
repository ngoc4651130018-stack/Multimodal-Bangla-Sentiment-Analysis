# Ứng dụng Học máy trong Phân tích Cảm xúc Đa phương thức Tiếng Bangla

- **Sinh viên thực hiện:** Võ Tấn Ngọc — MSSV: 4651130018 (Lớp Sư phạm Tin học K46)
- **Giảng viên hướng dẫn:** TS. Lê Quang Hùng — Khoa Sư phạm, Trường Đại học Quy Nhơn
- **Kiến trúc mô hình:** TF-IDF (500d) + MFCC (40d) -> Early Fusion (540d) -> Logistic Regression
- **Kết quả thực nghiệm:** Đạt **90,59% Accuracy & Macro F1** trên tập kiểm thử độc lập (giảm 44,4% sai số so với Text-only).

## Cấu trúc kho lưu trữ
- `mohinhphantichcamxucdaphuongthuc.ipynb`: Mã nguồn huấn luyện mô hình, đánh giá thực nghiệm và giao diện kiểm thử.
- `multimodal_lr_model.pkl`, `tfidf_vectorizer.pkl`, `audio_scaler.pkl`: Các tệp trọng số mô hình và bộ trích xuất đặc trưng đã huấn luyện.
- `Text_folder.xlsx`: Dữ liệu văn bản tiếng Bangla đã gán nhãn cảm xúc.
- `hinh_4_5_so_sanh.png`, `hinh_4_6_confusion_matrix.png`: Biểu đồ so sánh hiệu năng và ma trận nhầm lẫn của mô hình.

## Dữ liệu thực nghiệm đầy đủ
Toàn bộ bộ dữ liệu gốc gồm **3.992 mẫu âm thanh (`Voice_folder`) và văn bản (`Text_folder.xlsx`)** được lưu trữ công khai tại Google Drive:
- **Link tải dữ liệu đầy đủ:** [Truy cập Google Drive tại đây](https://drive.google.com/drive/folders/1zAdbBuLBn5qxZzgdsokuJcKovEZl6NA0?usp=drive_link))

