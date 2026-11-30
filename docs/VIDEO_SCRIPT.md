# Kịch bản Quay Video Thuyết trình Seminar (Bản đọc tự nhiên)
**Chủ đề:** Chapter 5: Feature Engineering (*Designing Machine Learning Systems* – Chip Huyen)  
**Phong cách:** Văn nói liền mạch, tự nhiên, chuẩn mực học thuật (danh xưng: **em – thầy**)  
**Thời lượng dự kiến:** ~11 – 12 phút  

> **Lưu ý khi quay:** Ẩn hoặc bỏ qua **Slide 15 (Tổng kết)** và **Slide 16 (Tài liệu tham khảo)**. Sau khi nói xong Slide 14, chuyển thẳng sang Slide cảm ơn và kết thúc video.

---

## Slide 1: Giới thiệu đề tài *(~20 giây)*
> Dạ em chào thầy. Hôm nay em xin trình bày bài seminar về Chương 5, chủ đề **Feature Engineering**, dựa trên cuốn *Designing Machine Learning Systems* của tác giả Chip Huyen.
>
> Trong một hệ thống học máy, đây là bước chuyển dữ liệu thô thành đầu vào có ý nghĩa, và cũng là phần ảnh hưởng trực tiếp đến độ chính xác cũng như sự ổn định của mô hình khi vận hành thực tế.

*(Chuyển Slide 2)*

---

## Slide 2: Nội dung chính *(~20 giây)*
> Bài trình bày của em hôm nay gồm năm phần chính.
>
> Đầu tiên là bản chất và vai trò của Feature Engineering. Thứ hai là so sánh giữa đặc trưng tự học và đặc trưng do con người thiết kế. Thứ ba là sáu kỹ thuật xử lý đặc trưng thường gặp nhất. Thứ tư là vấn đề rò rỉ dữ liệu, tức Data Leakage, cùng cách phòng tránh. Và cuối cùng là cách đánh giá để nhận biết một đặc trưng tốt.

*(Chuyển Slide 3)*

---

## Slide 3: Đặt vấn đề – Tầm quan trọng của Feature Engineering *(~50 giây)*
> Nói ngắn gọn, **Feature Engineering** là quá trình biến đổi dữ liệu thô thành các đặc trưng phù hợp để mô hình học quy luật hiệu quả hơn.
>
> Bước này quan trọng vì một nguyên lý rất cơ bản, đó là đầu vào là rác thì đầu ra cũng là rác. Điều này đến từ hai lý do. Thứ nhất, mô hình học máy chỉ tính toán được trên dữ liệu dạng số, trong khi dữ liệu thực tế lại lẫn rất nhiều văn bản, ngày giờ, ô trống hoặc các cột có thang đo chênh lệch nhau. Thứ hai, mô hình không tự hiểu bối cảnh nghiệp vụ nếu ta không diễn giải trước.
>
> Nhìn vào ví dụ trên slide với bài toán dự đoán thời gian chuyến xe công nghệ, nếu chỉ đưa vào tọa độ thô và mốc 17 giờ 45 thì mô hình sẽ rất khó học. Nhưng khi ta tính sẵn khoảng cách 8,5 km, kèm thêm cờ giờ cao điểm bằng 1 và cờ trời mưa bằng 1, mô hình sẽ nắm bắt quy luật nhanh và dự đoán chính xác hơn nhiều.

*(Chuyển Slide 4)*

---

## Slide 4: Learned Features vs. Engineered Features *(~1 phút)*
> Một câu hỏi thường gặp là hiện nay Deep Learning đã tự học được đặc trưng rồi, vậy việc thiết kế đặc trưng thủ công có còn cần thiết nữa không? Câu trả lời là vẫn rất cần, vì mỗi cách làm phù hợp với một loại dữ liệu khác nhau.
>
> Như bảng so sánh trên slide, **Learned Features** do mạng nơ-ron tự trích xuất rất hiệu quả trên dữ liệu phi cấu trúc như ảnh, âm thanh hay văn bản. Tuy nhiên, cách này cần lượng dữ liệu lớn, tốn GPU và kết quả dạng hộp đen nên khó giải thích.
>
> Ngược lại, **Engineered Features** do con người thiết kế từ hiểu biết nghiệp vụ lại rất phù hợp với dữ liệu dạng bảng trong tài chính, ngân hàng hay bán lẻ, vì nó nhẹ, cần ít dữ liệu hơn và giải thích được rõ ràng.
>
> Trong thực tế, các hệ thống lớn thường kết hợp cả hai. Chẳng hạn như YouTube, hệ thống vừa dùng vector nhúng tự học để hiểu nội dung video, vừa dùng các đặc trưng thủ công như số lượt click gần đây để sắp xếp thứ tự video hiển thị trên trang chủ.

*(Chuyển Slide 5)*

---

## Slide 5: Tổng quan các kỹ thuật xử lý đặc trưng *(~20 giây)*
> Sang phần tiếp theo, Chương 5 đúc kết sáu nhóm kỹ thuật xử lý đặc trưng cơ bản nhất, gồm xử lý dữ liệu khuyết thiếu, chuẩn hóa thang đo, rời rạc hóa, mã hóa biến phân loại, tổ hợp đặc trưng và nhúng vị trí. Em xin đi lần lượt vào từng kỹ thuật.

*(Chuyển Slide 6)*

---

## Slide 6: Xử lý dữ liệu khuyết thiếu *(~1 phút)*
> Đầu tiên là xử lý dữ liệu khuyết thiếu. Khi thấy bảng dữ liệu có các ô trống, ta không nên vội xóa dòng hay điền ngay giá trị trung bình, mà cần xem dữ liệu bị thiếu theo cơ chế nào.
>
> Có ba cơ chế chính. Thứ nhất là **MCAR**, tức thiếu ngẫu nhiên hoàn toàn do lỗi kỹ thuật, ví dụ rớt mạng làm mất vài dòng log. Thứ hai là **MAR**, nghĩa là việc thiếu dữ liệu phụ thuộc vào một biến khác đã biết, chẳng hạn phụ nữ thường ít khai báo cân nặng hơn nam giới. Và thứ ba là **MNAR**, tức dữ liệu bị thiếu do chính giá trị của cột đó, ví dụ người có thu nhập rất cao thường từ chối khai báo mức lương.
>
> Với trường hợp MNAR, nếu xóa dòng thì sẽ mất luôn nhóm đối tượng đặc biệt này, còn nếu chỉ điền giá trị trung bình thì lại làm sai lệch dữ liệu. Vì vậy, ngoài việc điền bằng Median hoặc mô hình như KNN, một cách rất hiệu quả là tạo thêm cột cờ **Missing Indicator**, chẳng hạn `income_is_missing` bằng 1, để giữ lại chính hành vi không khai báo như một tín hiệu cho mô hình.

*(Chuyển Slide 7)*

---

## Slide 7: Chuẩn hóa phạm vi dữ liệu (Scaling) *(~1 phút)*
> Kỹ thuật thứ hai là chuẩn hóa thang đo, hay **Scaling**, nhằm đưa các biến số về cùng một khoảng giá trị hợp lý. Ví dụ trong cùng một bảng, cột tuổi chỉ từ 18 đến 60, trong khi cột thu nhập lại lên tới hàng chục triệu.
>
> Với các thuật toán dựa trên khoảng cách như KNN, SVM hay tối ưu bằng Gradient Descent như mạng nơ-ron, bước chuẩn hóa là bắt buộc để biến có giá trị lớn không lấn át biến nhỏ và giúp mô hình hội tụ nhanh hơn. Còn với các mô hình dạng cây như Random Forest hay XGBoost thì không cần bước này, vì cây chỉ chia nhánh theo thứ tự lớn nhỏ.
>
> Thường thì ta dùng ba cách chuẩn hóa chính. Cách đầu tiên là **Min-Max Scaling** giúp đưa dữ liệu về đoạn 0 đến 1, nhưng khá nhạy với ngoại lai. Cách thứ hai là **Standardization**, tức Z-score, đưa dữ liệu về trung bình 0 và độ lệch chuẩn 1 nên ổn định hơn. Còn với dữ liệu lệch đuôi dài như doanh thu hay lượt xem, ta dùng **Log Transformation** để nén khoảng cách lại.
>
> Có một nguyên tắc bắt buộc ở đây là chỉ `fit` bộ chuẩn hóa trên tập Train, rồi lấy đúng tham số đó để `transform` sang tập Test.

*(Chuyển Slide 8)*

---

## Slide 8: Rời rạc hóa & Mã hóa biến phân loại *(~1 phút 15 giây)*
> Thứ ba là **rời rạc hóa**, hay **Binning**, tức chia một biến liên tục thành các khoảng nhỏ. Cách này giúp các mô hình tuyến tính học được quan hệ phi tuyến và giảm bớt ảnh hưởng của nhiễu hay ngoại lai.
>
> Kế tiếp là **mã hóa biến phân loại** để đổi dữ liệu dạng chữ sang số. Nếu biến có thứ tự tự nhiên như Thấp, Trung bình, Cao, ta dùng **Ordinal Encoding** gán các số 0, 1, 2. Nếu biến không có thứ tự và số lượng danh mục ít, ta dùng **One-Hot Encoding** tạo các cột nhị phân 0 và 1; nhưng cách này sẽ làm số chiều tăng vọt nếu có hàng nghìn danh mục.
>
> Khi số lượng danh mục quá lớn, ta thường chọn một trong hai cách. Với **Target Encoding**, ta thay mỗi danh mục bằng giá trị trung bình của nhãn mục tiêu. Cách này gọn, nhưng để tránh quá khớp thì cần kết hợp thêm kỹ thuật làm mượt (smoothing) và phải tính trong Cross-Validation. Còn nếu chọn **Hashing Trick**, ta sẽ dùng hàm băm để nén danh mục vào một vector có kích thước cố định. Cách này vừa tiết kiệm bộ nhớ, vừa xử lý được các danh mục mới phát sinh lúc vận hành, dù phải chấp nhận khả năng xảy ra va chạm băm.

*(Chuyển Slide 9)*

---

## Slide 9: Feature Crossing & Positional Embeddings *(~45 giây)*
> Hai kỹ thuật tiếp theo dùng để biểu diễn các mối quan hệ phức tạp hơn.
>
> Trước hết là **Feature Crossing**, tức ghép hai hoặc nhiều biến thành một đặc trưng mới, ví dụ kết hợp loại xe với khung giờ. Cách làm này giúp mô hình tuyến tính nắm bắt được tương tác giữa các thuộc tính. Tuy nhiên cần tránh ghép các cột có quá nhiều danh mục vì sẽ làm số chiều bùng nổ.
>
> Còn **Positional Embeddings** dùng cho dữ liệu dạng chuỗi như văn bản hoặc chuỗi hành vi người dùng. Vì các kiến trúc như Transformer xử lý các phần tử song song nên tự nó không phân biệt được thứ tự trước sau. Do đó, ta cộng thêm một vector mã hóa vị trí vào đầu vào để mô hình nhận biết được thứ tự trong chuỗi.

*(Chuyển Slide 10)*

---

## Slide 10: Data Leakage – Khái niệm & Tác hại *(~50 giây)*
> Em xin chuyển sang phần tư về **Data Leakage**, tức rò rỉ dữ liệu — một trong những lỗi nghiêm trọng nhất khi triển khai hệ thống học máy.
>
> Rò rỉ dữ liệu xảy ra khi thông tin từ tập kiểm thử hoặc từ tương lai vô tình lọt vào quá trình huấn luyện, trong khi lúc dự đoán thật thì mô hình không hề có thông tin đó. Hậu quả là điểm đánh giá lúc thử nghiệm rất cao, có thể lên tới 98 hay 99%, nhưng khi đưa vào vận hành thực tế thì mô hình sai lệch nghiêm trọng.
>
> Như ví dụ trong y tế trên slide, giả sử ta muốn dự đoán bệnh nhân có chuyển nặng hay không ngay lúc mới vào viện. Nếu dữ liệu huấn luyện có cột mã khoa điều trị hoặc ngày nhập viện, mô hình sẽ học rất chính xác trên tập kiểm thử. Nhưng thực tế, bệnh nhân phải khám xong mới được phân khoa điều trị; tại thời điểm vừa đến tiếp nhận, thông tin này chưa hề tồn tại.

*(Chuyển Slide 11)*

---

## Slide 11: 5 Nguyên nhân gây Data Leakage phổ biến *(~1 phút)*
> Vậy rò rỉ dữ liệu thường xuất phát từ đâu? Trên slide là năm nguyên nhân hay gặp nhất.
>
> Thứ nhất là tiền xử lý trước khi chia tập, ví dụ như chuẩn hóa hay điền khuyết trên toàn bộ bảng dữ liệu rồi mới chia Train và Test. Thứ hai là rò rỉ theo thời gian, xảy ra khi ta dùng chia ngẫu nhiên cho dữ liệu chuỗi thời gian, khiến mô hình lấy dữ liệu tương lai để dự đoán quá khứ.
>
> Thứ ba là rò rỉ theo nhóm, khi dữ liệu của cùng một đối tượng, chẳng hạn nhiều ảnh X-quang của cùng một bệnh nhân, lại nằm ở cả tập Train lẫn tập Test. Thứ tư là dữ liệu trùng lặp không được lọc sạch từ đầu khiến cùng một bản ghi xuất hiện ở cả hai tập. Và thứ năm là sự xuất hiện của biến đại diện cho nhãn, gọi là **Target Proxy** — tức cột đặc trưng chỉ sinh ra sau khi sự kiện mục tiêu đã xảy ra, như cột số tiền được duyệt trong bài toán dự đoán hồ sơ có được duyệt vay hay không.

*(Chuyển Slide 12)*

---

## Slide 12: Phòng chống & Phát hiện Data Leakage *(~1 phút)*
> Để phòng chống Data Leakage, nguyên tắc quan trọng nhất là luôn chia tập Train và Test trước khi chạm vào dữ liệu. Ta cũng nên đóng gói toàn bộ bước tiền xử lý và mô hình vào `Pipeline` của Scikit-learn để đảm bảo mọi phép tính thống kê chỉ `fit` trên tập Train trong từng vòng Cross-Validation.
>
> Ngoài ra, ta cần chia tập đúng theo bản chất dữ liệu. Với dữ liệu thời gian thì dùng **Temporal Split**, với dữ liệu theo nhóm đối tượng thì dùng **GroupKFold**, và luôn kiểm tra lại xem tại thời điểm dự đoán thật thì các đặc trưng này đã tồn tại hay chưa.
>
> Còn để phát hiện sớm, nếu thấy điểm đánh giá cao bất thường so với thực tế bài toán, hoặc có một đặc trưng đơn lẻ chiếm độ quan trọng vượt trội hẳn so với các biến còn lại, ta cần rà soát lại nguồn gốc của đặc trưng đó ngay.

*(Chuyển Slide 13)*

---

## Slide 13: Đánh giá đặc trưng – Feature Importance *(~1 phút)*
> Em xin sang phần cuối về cách đánh giá một đặc trưng tốt. Không phải cứ thêm nhiều đặc trưng thì mô hình sẽ tốt hơn, vì các biến thừa vừa làm mô hình nặng và chậm, vừa dễ gây quá khớp. Do đó ta cần đo **Feature Importance** để chọn lọc lại.
>
> Trên slide là ba phương pháp phổ biến nhất. Nhanh nhất là **Built-in Tree Importance** dùng cho mô hình cây, nhưng nhược điểm là dễ thiên vị những cột có nhiều giá trị phân biệt. Khách quan hơn thì ta có **Permutation Importance**, hoạt động bằng cách xáo trộn ngẫu nhiên từng cột trên tập Validation rồi đo xem hiệu năng giảm bao nhiêu, và cách này áp dụng được cho mọi loại mô hình. Cuối cùng là **SHAP**, dựa trên lý thuyết trò chơi, giúp đo chính xác đóng góp của từng đặc trưng không chỉ trên toàn tập dữ liệu mà còn cho từng mẫu dự đoán riêng lẻ.

*(Chuyển Slide 14)*

---

## Slide 14: Tính tổng quát hóa (Feature Generalization) *(~50 giây)*
> Bên cạnh độ quan trọng trên dữ liệu hiện có, một đặc trưng tốt cần giữ được hiệu quả ổn định khi gặp dữ liệu mới trong tương lai. Điều này được đánh giá qua hai tiêu chí.
>
> Thứ nhất là **Feature Coverage**, tức tỷ lệ mẫu có giá trị cho đặc trưng đó. Ta nên tránh những đặc trưng quá thưa, chỉ xuất hiện ở dưới 1% mẫu dữ liệu vì mô hình rất dễ ghi nhớ quá mức. Thứ hai là **Distribution Stability**, nghĩa là phân phối của đặc trưng không nên biến động quá nhanh theo thời gian để hạn chế tình trạng Data Drift.
>
> Tóm lại, ta luôn cần cân bằng giữa việc mô tả chi tiết cho bài toán hiện tại và giữ cho đặc trưng ổn định lâu dài.

*(Bỏ qua Slide 15 và Slide 16 — chuyển thẳng sang Slide cảm ơn)*

---

## Kết thúc *(~10 giây)*
> Dạ trên đây là phần trình bày của em về Chương 5: Feature Engineering. Em cảm ơn thầy đã theo dõi ạ.
