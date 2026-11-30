# Kịch bản Quay Video Thuyết trình Seminar (Bản rút gọn)
**Chủ đề:** Chapter 5: Feature Engineering (*Designing Machine Learning Systems* – Chip Huyen)  
**Đối tượng nộp:** Giảng viên (danh xưng: **em – thầy**)  
**Thời lượng dự kiến:** ~11 – 13 phút (tốc độ đọc ~130 – 150 từ/phút)

> **Lưu ý khi quay:** Bỏ qua **Slide 15 (Tổng kết)** và **Slide 16 (Tài liệu tham khảo)**. Sau khi nói xong Slide 14, chuyển thẳng sang Slide cuối (Cảm ơn) hoặc dừng ghi hình sau câu kết.

---

## Bảng phân bổ thời lượng

| Phần | Slides | Thời lượng dự kiến |
| :--- | :---: | :---: |
| Mở đầu & Đặt vấn đề | Slide 1 – 3 | ~1.5 phút |
| Phần 1: Learned Features vs. Engineered Features | Slide 4 | ~1.0 phút |
| Phần 2: Các kỹ thuật Feature Engineering cốt lõi | Slide 5 – 9 | ~4.5 phút |
| Phần 3: Data Leakage (Rò rỉ dữ liệu) | Slide 10 – 12 | ~3.0 phút |
| Phần 4: Engineering Good Features | Slide 13 – 14 | ~2.0 phút |
| Kết thúc | Slide cuối | ~0.2 phút |
| **Tổng cộng** | **14 slides nội dung** | **~12 phút** |

---

## Slide 1: Giới thiệu đề tài *(~20 giây)*
> Em chào thầy. Hôm nay em xin trình bày bài seminar về chủ đề **Feature Engineering**, dựa trên Chương 5 trong cuốn *Designing Machine Learning Systems* của tác giả Chip Huyen. Đây là bước chuyển đổi dữ liệu thô thành đầu vào có ý nghĩa cho mô hình học máy, ảnh hưởng trực tiếp đến độ chính xác và tính ổn định khi vận hành thực tế.

*(Chuyển Slide 2)*

---

## Slide 2: Nội dung chính *(~20 giây)*
> Bài trình bày của em gồm năm phần chính: thứ nhất là bản chất và vai trò của Feature Engineering; thứ hai là so sánh giữa đặc trưng tự học và đặc trưng thủ công; thứ ba là sáu kỹ thuật xử lý đặc trưng cốt lõi; thứ tư là vấn đề rò rỉ dữ liệu (Data Leakage) và cách phòng tránh; cuối cùng là tiêu chí đánh giá một đặc trưng tốt.

*(Chuyển Slide 3)*

---

## Slide 3: Đặt vấn đề – Tầm quan trọng của Feature Engineering *(~50 giây)*
> Trước hết, **Feature Engineering** là quá trình biến đổi dữ liệu thô thành các đặc trưng phù hợp để mô hình học quy luật hiệu quả.
>
> Bước này rất quan trọng theo nguyên lý: đầu vào là rác thì đầu ra cũng là rác. Lý do thứ nhất là mô hình học máy chỉ tính toán trên dữ liệu dạng số, trong khi dữ liệu thực tế chứa nhiều văn bản, thời gian, giá trị thiếu hoặc thang đo chênh lệch. Lý do thứ hai là mô hình không tự hiểu bối cảnh nghiệp vụ nếu không được diễn giải trước.
>
> Ví dụ trong bài toán dự đoán thời gian di chuyển của xe công nghệ, thay vì chỉ đưa vào tọa độ thô và mốc giờ `'17:45'`, việc tính sẵn `khoảng cách = 8.5 km`, gắn cờ `giờ cao điểm = 1` và `trời mưa = 1` giúp mô hình nắm bắt quy luật nhanh và dự đoán chính xác hơn.

*(Chuyển Slide 4)*

---

## Slide 4: Learned Features vs. Engineered Features *(~1 phút)*
> Một câu hỏi thường đặt ra là khi Deep Learning đã có thể tự học đặc trưng, việc thiết kế đặc trưng thủ công có còn cần thiết không? Câu trả lời là có, vì mỗi hướng phù hợp với một loại dữ liệu khác nhau.
>
> **Learned Features** do mạng nơ-ron tự trích xuất, phù hợp với dữ liệu phi cấu trúc như ảnh, video hay văn bản, nhưng đòi hỏi nhiều dữ liệu, chi phí tính toán cao và khó giải thích. Ngược lại, **Engineered Features** do con người thiết kế dựa trên kiến thức nghiệp vụ vẫn rất hiệu quả với dữ liệu dạng bảng trong tài chính, ngân hàng hay bán lẻ, nhờ chi phí nhẹ và dễ giải thích.
>
> Trong thực tế, nhiều hệ thống kết hợp cả hai cách này. Chẳng hạn, YouTube vừa dùng vector nhúng tự học để biểu diễn nội dung video, vừa dùng các đặc trưng thủ công như lịch sử tương tác gần đây để xếp hạng gợi ý.

*(Chuyển Slide 5)*

---

## Slide 5: Tổng quan các kỹ thuật xử lý đặc trưng *(~20 giây)*
> Tiếp theo, em xin trình bày sáu nhóm kỹ thuật Feature Engineering cơ bản trong Chương 5: xử lý dữ liệu khuyết thiếu, chuẩn hóa thang đo, rời rạc hóa, mã hóa biến phân loại, tổ hợp đặc trưng và nhúng vị trí.

*(Chuyển Slide 6)*

---

## Slide 6: Xử lý dữ liệu khuyết thiếu *(~1 phút)*
> Kỹ thuật đầu tiên là xử lý dữ liệu khuyết thiếu. Trước khi xóa dòng hay điền giá trị thay thế, cần xác định cơ chế gây thiếu dữ liệu:
> - **MCAR**: thiếu ngẫu nhiên hoàn toàn, ví dụ mất log do lỗi mạng.
> - **MAR**: thiếu phụ thuộc vào một biến khác đã biết, chẳng hạn tỷ lệ không khai báo cân nặng khác nhau theo giới tính.
> - **MNAR**: thiếu phụ thuộc vào chính giá trị của cột đó, ví dụ người có thu nhập cao thường từ chối khai báo lương.
>
> Với trường hợp MNAR, xóa dòng sẽ làm mất nhóm đối tượng quan trọng, còn điền giá trị trung bình sẽ làm sai lệch thông tin. Giải pháp phù hợp là kết hợp điền bằng Median hoặc KNN với việc tạo thêm cột cờ **Missing Indicator** như `income_is_missing = 1`, giúp mô hình tận dụng chính trạng thái khuyết thiếu làm tín hiệu dự đoán.

*(Chuyển Slide 7)*

---

## Slide 7: Chuẩn hóa phạm vi dữ liệu (Scaling) *(~1 phút)*
> Kỹ thuật thứ hai là chuẩn hóa thang đo (**Scaling**) nhằm đưa các biến số về cùng khoảng giá trị hợp lý, ví dụ khi cột `Tuổi` chỉ vài chục nhưng cột `Thu nhập` lên tới hàng chục triệu.
>
> Bước này bắt buộc với các thuật toán dựa trên khoảng cách như KNN, SVM hoặc tối ưu bằng Gradient Descent như mạng nơ-ron, giúp tránh bị chi phối bởi biến có giá trị lớn và hội tụ nhanh hơn. Ngược lại, các mô hình dạng cây như Random Forest hay XGBoost không cần chuẩn hóa vì chỉ phân nhánh theo thứ tự lớn nhỏ.
>
> Ba phương pháp phổ biến là **Min-Max Scaling** đưa về `[0, 1]` nhưng nhạy với ngoại lai; **Standardization (Z-score)** ổn định hơn với trung bình 0, độ lệch chuẩn 1; và **Log Transformation** cho dữ liệu lệch đuôi dài như doanh thu. Nguyên tắc bắt buộc là chỉ `fit` bộ chuẩn hóa trên tập Train rồi áp dụng tham số đó cho tập Test.

*(Chuyển Slide 8)*

---

## Slide 8: Rời rạc hóa & Mã hóa biến phân loại *(~1 phút 15 giây)*
> Kỹ thuật thứ ba là **rời rạc hóa (Binning)**, chia biến liên tục thành các khoảng để giúp mô hình tuyến tính học quan hệ phi tuyến và giảm ảnh hưởng của ngoại lai.
>
> Với biến dạng chữ, ta cần **mã hóa biến phân loại (Encoding)**. Nếu biến có thứ tự tự nhiên như *Thấp, Trung bình, Cao*, dùng **Ordinal Encoding**. Nếu không có thứ tự và ít danh mục, dùng **One-Hot Encoding**; nhưng cách này sẽ gây bùng nổ số chiều khi có quá nhiều danh mục.
>
> Với biến có số lượng danh mục lớn, có hai hướng phổ biến:
> - **Target Encoding** thay danh mục bằng trung bình nhãn mục tiêu, nhưng cần kết hợp làm mượt (smoothing) và tính trong Cross-Validation để tránh quá khớp.
> - **Hashing Trick** dùng hàm băm nén danh mục vào vector kích thước cố định, tiết kiệm bộ nhớ và xử lý được danh mục mới lúc vận hành, đổi lại có thể xảy ra va chạm băm.

*(Chuyển Slide 9)*

---

## Slide 9: Feature Crossing & Positional Embeddings *(~45 giây)*
> Tiếp theo là hai kỹ thuật tạo đặc trưng nâng cao hơn. **Feature Crossing** ghép hai hay nhiều biến thành một đặc trưng mới, ví dụ `Loại xe` kết hợp với `Khung giờ`, giúp mô hình tuyến tính nắm bắt tương tác giữa các thuộc tính. Tuy nhiên cần tránh ghép các cột có quá nhiều danh mục để không làm tăng đột biến số chiều.
>
> **Positional Embeddings** dùng cho dữ liệu chuỗi như văn bản hoặc lịch sử hành vi. Vì các kiến trúc như Transformer xử lý các phần tử song song, việc cộng thêm vector mã hóa vị trí giúp mô hình phân biệt được thứ tự trước sau trong chuỗi.

*(Chuyển Slide 10)*

---

## Slide 10: Data Leakage – Khái niệm & Tác hại *(~50 giây)*
> Em xin chuyển sang phần ba về **Data Leakage** (rò rỉ dữ liệu) — một trong những lỗi nghiêm trọng nhất khi xây dựng hệ thống học máy.
>
> Data Leakage xảy ra khi thông tin từ tương lai hoặc từ chính nhãn mục tiêu vô tình lọt vào dữ liệu huấn luyện, trong khi lúc triển khai thực tế mô hình không có thông tin đó. Hậu quả là mô hình đạt kết quả rất cao khi đánh giá offline, nhưng suy giảm nghiêm trọng khi đưa vào vận hành.
>
> Ví dụ trong bài toán dự đoán bệnh nhân có chuyển nặng hay không ngay lúc mới vào viện: nếu dữ liệu huấn luyện chứa cột `Mã_khoa_điều_trị`, mô hình sẽ học rất chính xác trên tập kiểm thử. Nhưng thực tế tại thời điểm tiếp nhận ban đầu, bệnh nhân chưa được phân khoa, nên đặc trưng này không tồn tại khi dự đoán thật.

*(Chuyển Slide 11)*

---

## Slide 11: 5 Nguyên nhân gây Data Leakage phổ biến *(~1 phút)*
> Có năm nguyên nhân phổ biến gây ra rò rỉ dữ liệu:
> 1. **Tiền xử lý trước khi chia tập**: tính min, max hoặc mean trên toàn bộ dữ liệu trước khi chia Train/Test.
> 2. **Rò rỉ theo thời gian**: dùng chia ngẫu nhiên cho dữ liệu chuỗi thời gian, khiến dữ liệu tương lai dự đoán quá khứ.
> 3. **Rò rỉ theo nhóm**: dữ liệu của cùng một thực thể, như nhiều ảnh X-quang của cùng một bệnh nhân, nằm ở cả Train và Test.
> 4. **Dữ liệu trùng lặp**: bản ghi giống nhau chưa được loại bỏ nên xuất hiện ở cả hai tập.
> 5. **Biến đại diện cho nhãn (Target Proxy)**: đặc trưng chỉ xuất hiện sau khi kết quả đã xảy ra, như cột `số_tiền_được_duyệt` khi dự đoán hồ sơ có được duyệt vay hay không.

*(Chuyển Slide 12)*

---

## Slide 12: Phòng chống & Phát hiện Data Leakage *(~1 phút)*
> Để phòng chống Data Leakage, nguyên tắc quan trọng nhất là luôn chia tập Train và Test trước khi tiền xử lý, đồng thời đóng gói các bước như imputation và scaling trong `Pipeline` để đảm bảo chỉ `fit` trên tập Train trong từng vòng Cross-Validation. Với dữ liệu thời gian cần dùng **Temporal Split**, với dữ liệu phân nhóm dùng **GroupKFold**, và luôn kiểm tra xem đặc trưng có sẵn tại thời điểm dự đoán thực tế hay không.
>
> Để phát hiện sớm, cần kiểm tra lại quy trình ngay khi thấy độ chính xác cao bất thường so với thực tế bài toán, hoặc khi có một đặc trưng đơn lẻ chiếm độ quan trọng vượt trội bất thường.

*(Chuyển Slide 13)*

---

## Slide 13: Đánh giá đặc trưng – Feature Importance *(~1 phút)*
> Sang phần cuối về đánh giá đặc trưng tốt. Việc thêm quá nhiều đặc trưng không đồng nghĩa mô hình sẽ tốt hơn, vì các biến thừa gây chậm và dễ quá khớp. Ta cần đánh giá **Feature Importance** để chọn lọc.
>
> Có ba cách phổ biến: **Built-in Tree Importance** tính nhanh trên mô hình cây nhưng dễ thiên lệch về cột có nhiều giá trị phân biệt. **Permutation Importance** khách quan hơn bằng cách xáo trộn ngẫu nhiên từng cột trên tập Validation rồi đo mức giảm hiệu năng, và áp dụng được cho mọi mô hình. Cuối cùng, **SHAP** dựa trên lý thuyết trò chơi giúp giải thích đóng góp của từng đặc trưng ở cả mức toàn cục lẫn từng dự đoán riêng lẻ.

*(Chuyển Slide 14)*

---

## Slide 14: Tính tổng quát hóa (Feature Generalization) *(~50 giây)*
> Bên cạnh độ quan trọng trên dữ liệu hiện tại, một đặc trưng tốt cần có khả năng tổng quát hóa trên dữ liệu mới, thể hiện qua hai tiêu chí:
> - **Feature Coverage**: tỷ lệ mẫu có giá trị cho đặc trưng đó; nên tránh các đặc trưng quá thưa chỉ xuất hiện ở rất ít trường hợp vì dễ gây quá khớp.
> - **Distribution Stability**: phân phối của đặc trưng cần ổn định theo thời gian để hạn chế tình trạng Data Drift khi vận hành lâu dài.

*(Bỏ qua Slide 15 và Slide 16 — chuyển thẳng sang Slide cuối)*

---

## Kết thúc *(~10 giây)*
> Trên đây là phần trình bày của em về Chương 5: Feature Engineering. Em cảm ơn thầy đã theo dõi.

