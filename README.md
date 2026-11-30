# Seminar Machine Learning - Chapter 5: Feature Engineering

Báo cáo chuyên đề Seminar môn Học Máy (Machine Learning).

- **Chủ đề:** Chapter 5: Feature Engineering
- **Tài liệu tham khảo chính:** *Designing Machine Learning Systems: An Iterative Process for Production-Ready Applications* - Chip Huyen (O'Reilly Media, 2022)
- **Thời lượng thuyết trình:** 20 - 25 phút (Bắt đầu từ tuần 8)

---

## 📂 Cấu trúc Repository

```text
├── .vscode/
│   └── settings.json                        # Cấu hình tự động mở file Markdown ở dạng Preview
├── docs/
│   ├── SLIDE_CONTENT.md                     # Nội dung chi tiết từng slide
│   ├── SPEAKER_SCRIPT.md                    # Lời thoại thuyết trình đầy đủ
│   └── VIDEO_SCRIPT.md                      # Kịch bản quay video rút gọn
├── Feature_Engineering_Essentials.pptx      # Slide thuyết trình chính thức (PowerPoint)
├── Feature_Engineering_Essentials.mp4       # Video quay thuyết trình seminar (Git LFS)
├── SEMINAR_NOTE_CHAPTER_5.md                # Bản ghi chú chi tiết lý thuyết, dàn ý slide và references
├── .gitignore                               # Bộ lọc file không cần thiết khi commit
└── README.md                                # Giới thiệu tổng quan dự án
```

---

## 🎯 Nội dung trọng tâm báo cáo

1. **Learned Features vs. Engineered Features:** So sánh đặc trưng tự học và thiết kế thủ công, ngữ cảnh áp dụng thực tế.
2. **Common Feature Engineering Operations:**
   - Xử lý dữ liệu khuyết thiếu (Missing values: MCAR, MAR, MNAR, Imputation).
   - Chuẩn hóa phạm vi (Scaling: Min-Max, Standardization).
   - Rời rạc hóa (Discretization / Binning).
   - Mã hóa biến phân loại (Categorical Encoding: One-Hot, Ordinal, Target, Hashing Trick).
   - Tổ hợp đặc trưng (Feature Crossing) & Nhúng vị trí (Positional Embeddings).
3. **Data Leakage (Rò rỉ dữ liệu):**
   - Các nguyên nhân thường gặp trong thực tế (Split sau transform, time leakage, group leakage, target proxy).
   - Cách phát hiện và các biện pháp phòng chống (Pipeline, Temporal split, GroupKFold).
4. **Engineering Good Features:**
   - Đánh giá độ quan trọng (Feature Importance: SHAP, Permutation).
   - Khả năng tổng quát hóa (Feature Generalization) và ổn định trong Production.

---

## 📖 Chi tiết kế hoạch & Dàn ý Slide

Xem chi tiết toàn bộ lý thuyết, dàn ý 17 slides tinh gọn và danh mục tài liệu/video tham khảo tại:  
👉 [SEMINAR_NOTE_CHAPTER_5.md](SEMINAR_NOTE_CHAPTER_5.md)

Xem nội dung chi tiết từng slide, lời thoại và sản phẩm nộp bài tại:
- **Slide thuyết trình (PowerPoint):** [Feature_Engineering_Essentials.pptx](Feature_Engineering_Essentials.pptx)
- **Video thuyết trình:** [Feature_Engineering_Essentials.mp4](Feature_Engineering_Essentials.mp4)
- **Nội dung Slide:** [docs/SLIDE_CONTENT.md](docs/SLIDE_CONTENT.md)
- **Lời thoại Thuyết trình (đầy đủ):** [docs/SPEAKER_SCRIPT.md](docs/SPEAKER_SCRIPT.md)
- **Kịch bản Quay Video (rút gọn):** [docs/VIDEO_SCRIPT.md](docs/VIDEO_SCRIPT.md)
