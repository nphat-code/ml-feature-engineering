# Kịch bản Quay Video Thuyết trình Seminar (Dễ hiểu & Dễ đọc)
**Chủ đề:** Chapter 5: Feature Engineering (*Designing Machine Learning Systems* – Chip Huyen)  
**Phong cách:** Giải thích rõ bản chất, câu ngắn tách theo nhịp thở, chuẩn mực học thuật (danh xưng: **em – thầy**)  
**Thời lượng dự kiến:** ~11 – 12 phút  

> **Lưu ý khi quay:** Mỗi đoạn ngắn tương ứng một nhịp thở để dễ đọc khi nhìn màn hình. Ẩn hoặc bỏ qua **Slide 15 (Tổng kết)** và **Slide 16 (Tài liệu tham khảo)**, nói xong Slide 14 chuyển thẳng sang Slide cảm ơn.

---

## Slide 1: Giới thiệu đề tài *(~20 giây)*
> Dạ em chào thầy.
> Hôm nay em xin trình bày bài seminar về Chương 5, chủ đề **Feature Engineering**, theo cuốn *Designing Machine Learning Systems* của tác giả Chip Huyen.
>
> Trong một hệ thống học máy, đây là bước biến dữ liệu thô thành đầu vào có ý nghĩa.
> Nó ảnh hưởng trực tiếp đến độ chính xác và sự ổn định của mô hình khi chạy thực tế.

*(Chuyển Slide 2)*

---

## Slide 2: Nội dung chính *(~20 giây)*
> Bài trình bày của em gồm năm phần chính.
>
> Đầu tiên là bản chất và vai trò của Feature Engineering.
> Thứ hai là so sánh giữa đặc trưng tự học và đặc trưng do con người thiết kế.
> Thứ ba là sáu kỹ thuật xử lý đặc trưng phổ biến nhất.
> Thứ tư là vấn đề rò rỉ dữ liệu, tức Data Leakage, và cách phòng tránh.
> Cuối cùng là cách đánh giá để nhận biết một đặc trưng tốt.

*(Chuyển Slide 3)*

---

## Slide 3: Đặt vấn đề – Tầm quan trọng của Feature Engineering *(~50 giây)*
> Nói đơn giản, **Feature Engineering** là việc biến đổi dữ liệu thô thành các đặc trưng rõ nghĩa để mô hình dễ học quy luật hơn.
>
> Bước này rất quan trọng vì một nguyên lý cơ bản: đầu vào kém thì đầu ra cũng không thể tốt.
> Có hai lý do chính cho việc này.
> Thứ nhất, mô hình chỉ tính toán được trên dữ liệu dạng số, trong khi dữ liệu thực tế chứa nhiều chữ, ngày giờ, ô trống và các cột lệch thang đo.
> Thứ hai, mô hình không tự hiểu bối cảnh nghiệp vụ nếu ta không diễn giải trước.
>
> Nhìn vào ví dụ trên slide về dự đoán thời gian chuyến xe công nghệ.
> Nếu chỉ đưa vào tọa độ thô và mốc 17 giờ 45, mô hình sẽ rất khó học.
> Nhưng khi ta tính sẵn khoảng cách 8,5 km, kèm cờ giờ cao điểm và cờ trời mưa, mô hình sẽ nắm bắt quy luật nhanh và dự đoán chính xác hơn nhiều.

*(Chuyển Slide 4)*

---

## Slide 4: Learned Features vs. Engineered Features *(~1 phút)*
> Một câu hỏi hay được đặt ra là khi Deep Learning đã tự học được đặc trưng, ta có còn cần thiết kế đặc trưng thủ công nữa không?
> Câu trả lời là vẫn rất cần, vì mỗi cách phù hợp với một loại dữ liệu khác nhau.
>
> Với **Learned Features**, mạng nơ-ron tự trích xuất đặc trưng nên rất phù hợp cho dữ liệu phi cấu trúc như ảnh, âm thanh hay văn bản.
> Tuy nhiên, cách này đòi hỏi rất nhiều dữ liệu, tốn tài nguyên tính toán và khó giải thích bên trong mô hình học gì.
>
> Ngược lại, **Engineered Features** do con người thiết kế từ hiểu biết nghiệp vụ lại rất hiệu quả với dữ liệu dạng bảng trong tài chính, ngân hàng hay bán lẻ.
> Cách này nhẹ, cần ít dữ liệu hơn và dễ giải thích kết quả.
>
> Trong thực tế, nhiều hệ thống kết hợp cả hai hướng.
> Ví dụ như YouTube vừa dùng vector nhúng tự học để hiểu nội dung video, vừa dùng các đặc trưng thủ công như số lượt click gần đây để sắp xếp video hiển thị trên trang chủ.

*(Chuyển Slide 5)*

---

## Slide 5: Tổng quan các kỹ thuật xử lý đặc trưng *(~20 giây)*
> Sang phần tiếp theo, Chương 5 tóm gọn sáu kỹ thuật xử lý đặc trưng cơ bản nhất.
> Đó là xử lý dữ liệu khuyết thiếu, chuẩn hóa thang đo, rời rạc hóa, mã hóa biến phân loại, tổ hợp đặc trưng và nhúng vị trí.
> Em xin đi lần lượt vào từng kỹ thuật.

*(Chuyển Slide 6)*

---

## Slide 6: Xử lý dữ liệu khuyết thiếu *(~1 phút)*
> Kỹ thuật đầu tiên là xử lý dữ liệu khuyết thiếu.
> Khi bảng dữ liệu có các ô trống, ta không nên vội xóa dòng hay điền ngay giá trị trung bình, mà cần xem vì sao dữ liệu bị thiếu.
>
> Có ba cơ chế chính.
> Thứ nhất là **MCAR**, tức thiếu ngẫu nhiên hoàn toàn do lỗi khách quan, ví dụ rớt mạng làm mất vài dòng ghi nhận.
> Thứ hai là **MAR**, nghĩa là việc thiếu dữ liệu liên quan đến một cột khác đã biết, chẳng hạn phụ nữ thường ít khai báo cân nặng hơn nam giới.
> Thứ ba là **MNAR**, tức dữ liệu bị thiếu do chính giá trị của cột đó, ví dụ người có thu nhập rất cao thường ngại khai báo mức lương.
>
> Với trường hợp MNAR, nếu xóa dòng thì ta mất luôn nhóm đối tượng đặc biệt này.
> Còn nếu chỉ điền giá trị trung bình thì lại làm sai lệch thông tin.
> Vì vậy, ngoài việc điền bằng trung vị hoặc mô hình KNN, ta nên tạo thêm cột cờ **Missing Indicator**, ví dụ `income_is_missing` bằng 1.
> Cách này biến chính hành vi không khai báo thành một tín hiệu hữu ích cho mô hình.

*(Chuyển Slide 7)*

---

## Slide 7: Chuẩn hóa phạm vi dữ liệu (Scaling) *(~1 phút)*
> Kỹ thuật thứ hai là chuẩn hóa thang đo, gọi là **Scaling**, để đưa các cột số về cùng một khoảng giá trị hợp lý.
> Ví dụ trong cùng một bảng, cột tuổi chỉ từ 18 đến 60, trong khi cột thu nhập lại lên tới hàng chục triệu.
>
> Với các thuật toán tính khoảng cách như KNN, SVM, hoặc tối ưu bằng Gradient Descent như mạng nơ-ron, bước chuẩn hóa là bắt buộc.
> Nó giúp biến có số lớn không lấn át biến số nhỏ, đồng thời giúp mô hình hội tụ nhanh hơn.
> Ngược lại, các mô hình dạng cây như Random Forest hay XGBoost không cần chuẩn hóa, vì cây chỉ chia nhánh dựa trên thứ tự lớn nhỏ.
>
> Thường thì ta dùng ba cách chính.
> **Min-Max Scaling** ép dữ liệu về đoạn 0 đến 1, nhưng dễ bị ảnh hưởng nếu có giá trị ngoại lai quá lớn.
> **Standardization**, hay Z-score, đưa dữ liệu về trung bình 0 và độ lệch chuẩn 1 nên ổn định hơn.
> Còn **Log Transformation** giúp thu hẹp khoảng cách cho các dữ liệu chênh lệch quá mạnh như doanh thu hay lượt xem.
>
> Có một nguyên tắc bắt buộc là chỉ học tham số chuẩn hóa trên tập Train, rồi dùng đúng tham số đó để biến đổi tập Test.

*(Chuyển Slide 8)*

---

## Slide 8: Rời rạc hóa & Mã hóa biến phân loại *(~1 phút 15 giây)*
> Kỹ thuật thứ ba là **rời rạc hóa**, hay **Binning**, tức chia một biến số liên tục thành từng khoảng nhỏ.
> Cách này giúp mô hình tuyến tính học được các quy luật cong phức tạp hơn và giảm ảnh hưởng của nhiễu.
>
> Kế tiếp là **mã hóa biến phân loại** để chuyển dữ liệu dạng chữ sang số.
> Nếu cột chữ có thứ tự rõ ràng như Thấp, Trung bình, Cao, ta dùng **Ordinal Encoding** để gán số 0, 1, 2.
> Nếu không có thứ tự và số lượng danh mục ít, ta dùng **One-Hot Encoding** để tách thành các cột 0 và 1.
> Tuy nhiên, cách này sẽ tạo ra quá nhiều cột nếu có hàng nghìn danh mục.
>
> Khi cột có quá nhiều danh mục, ta chọn một trong hai cách sau.
> Cách thứ nhất là **Target Encoding**, tức thay tên từng danh mục bằng tỷ lệ kết quả trung bình của nhóm đó, ví dụ thay tên quận bằng tỷ lệ khách rời bỏ ở quận ấy.
> Vì những danh mục xuất hiện quá ít rất dễ làm mô hình ghi nhớ máy móc, ta cần kết hợp làm mượt số liệu và chỉ tính trong kiểm thử chéo.
>
> Cách thứ hai là **Hashing Trick**, dùng hàm băm để gom toàn bộ danh mục vào một kích thước cố định.
> Cách này tiết kiệm bộ nhớ và xử lý được cả danh mục mới phát sinh sau này, dù đôi khi hai danh mục khác nhau có thể bị gom trùng vào cùng một vị trí.

*(Chuyển Slide 9)*

---

## Slide 9: Feature Crossing & Positional Embeddings *(~45 giây)*
> Hai kỹ thuật tiếp theo giúp mô hình nắm bắt các mối quan hệ phức tạp hơn.
>
> Trước hết là **Feature Crossing**, tức ghép hai hoặc nhiều cột lại thành một đặc trưng mới, ví dụ ghép loại xe với khung giờ.
> Cách này giúp mô hình tuyến tính hiểu được sự kết hợp giữa các yếu tố với nhau.
> Tuy nhiên, cần tránh ghép các cột có quá nhiều danh mục vì số lượng tổ hợp sẽ tăng lên rất nhanh.
>
> Còn **Positional Embeddings** dùng cho dữ liệu dạng chuỗi như văn bản hoặc lịch sử hành vi người dùng.
> Các mô hình như Transformer xử lý các phần tử cùng lúc nên tự nó không biết từ nào đứng trước, từ nào đứng sau.
> Vì vậy, ta cộng thêm một vector mã hóa vị trí vào đầu vào để mô hình nhận biết được thứ tự trong chuỗi.

*(Chuyển Slide 10)*

---

## Slide 10: Data Leakage – Khái niệm & Tác hại *(~50 giây)*
> Em xin chuyển sang phần tư về **Data Leakage**, hay rò rỉ dữ liệu.
> Đây là một trong những lỗi nghiêm trọng nhất khi xây dựng hệ thống học máy.
>
> Rò rỉ dữ liệu xảy ra khi thông tin từ tập kiểm thử hoặc từ tương lai vô tình lọt vào lúc huấn luyện, trong khi lúc dự đoán thật thì mô hình không hề có thông tin đó.
> Hậu quả là điểm số lúc thử nghiệm rất cao, có thể lên tới 98 hay 99%.
> Nhưng khi đưa vào sử dụng thực tế, mô hình lại dự đoán sai lệch nghiêm trọng.
>
> Như ví dụ trong y tế trên slide, giả sử ta muốn dự đoán bệnh nhân có chuyển nặng hay không ngay lúc mới vào viện.
> Nếu dữ liệu huấn luyện lại có cột mã khoa điều trị hoặc ngày nhập viện, mô hình sẽ đạt độ chính xác rất cao lúc kiểm thử.
> Nhưng thực tế, bệnh nhân phải khám xong mới được phân khoa.
> Tại thời điểm vừa đến quầy tiếp nhận, thông tin này chưa hề tồn tại.

*(Chuyển Slide 11)*

---

## Slide 11: 5 Nguyên nhân gây Data Leakage phổ biến *(~1 phút)*
> Trên slide là năm nguyên nhân gây rò rỉ dữ liệu phổ biến nhất.
>
> Thứ nhất là tiền xử lý trước khi chia tập, ví dụ tính giá trị trung bình hay chuẩn hóa trên toàn bộ bảng dữ liệu rồi mới chia Train và Test.
> Thứ hai là rò rỉ theo thời gian, khi ta chia ngẫu nhiên cho dữ liệu chuỗi thời gian, khiến mô hình dùng dữ liệu tương lai để dự đoán quá khứ.
>
> Thứ ba là rò rỉ theo nhóm, xảy ra khi dữ liệu của cùng một đối tượng, chẳng hạn nhiều ảnh X-quang của cùng một bệnh nhân, nằm ở cả Train lẫn Test.
> Thứ tư là dữ liệu trùng lặp không được lọc sạch từ đầu, làm cùng một bản ghi xuất hiện ở cả hai tập.
> Và thứ năm là biến đại diện cho nhãn, gọi là **Target Proxy**.
> Đây là cột chỉ sinh ra sau khi sự kiện mục tiêu đã xảy ra, như cột số tiền được duyệt trong bài toán dự đoán hồ sơ có được duyệt vay hay không.

*(Chuyển Slide 12)*

---

## Slide 12: Phòng chống & Phát hiện Data Leakage *(~1 phút)*
> Để phòng tránh Data Leakage, nguyên tắc đầu tiên là luôn chia tập Train và Test trước khi xử lý dữ liệu.
> Ta nên đóng gói các bước biến đổi và mô hình trong `Pipeline` của Scikit-learn, để đảm bảo mọi phép tính thống kê chỉ học trên tập Train trong từng vòng kiểm thử chéo.
>
> Ngoài ra, cần chọn cách chia tập đúng với bản chất dữ liệu.
> Với dữ liệu thời gian thì dùng **Temporal Split**, tức chia theo mốc thời gian.
> Với dữ liệu có nhóm đối tượng thì dùng **GroupKFold**, để cùng một người chỉ nằm trọn trong một tập.
> Và ta luôn phải kiểm tra xem tại thời điểm dự đoán thật thì các cột đầu vào đã có sẵn hay chưa.
>
> Để phát hiện sớm khi đã lỡ xảy ra rò rỉ, ta cần cảnh giác nếu thấy độ chính xác cao bất thường so với thực tế bài toán.
> Hoặc khi thấy một cột đơn lẻ chiếm độ quan trọng vượt trội hẳn phần còn lại, ta phải kiểm tra lại nguồn gốc của cột đó ngay.

*(Chuyển Slide 13)*

---

## Slide 13: Đánh giá đặc trưng – Feature Importance *(~1 phút)*
> Em xin sang phần cuối về cách đánh giá một đặc trưng tốt.
> Thêm nhiều đặc trưng không đồng nghĩa mô hình sẽ tốt hơn, vì các cột thừa vừa làm mô hình nặng và chậm, vừa dễ gây quá khớp.
> Do đó, ta cần đo **Feature Importance** để giữ lại những cột thực sự có ích.
>
> Trên slide là ba cách đo phổ biến.
> Nhanh nhất là **Built-in Tree Importance** có sẵn trong mô hình cây, nhưng nó dễ thiên vị các cột có nhiều giá trị phân biệt.
>
> Công bằng hơn là **Permutation Importance**.
> Ta xáo trộn ngẫu nhiên một cột trên tập kiểm định rồi xem hiệu năng mô hình giảm đi bao nhiêu.
> Nếu hiệu năng tụt mạnh, nghĩa là cột đó rất quan trọng; và cách này dùng được cho mọi loại mô hình.
>
> Cuối cùng là **SHAP**, dựa trên lý thuyết trò chơi.
> Nó giúp đo chính xác từng đặc trưng đóng góp bao nhiêu cho cả toàn bộ tập dữ liệu, lẫn cho từng mẫu dự đoán riêng lẻ.

*(Chuyển Slide 14)*

---

## Slide 14: Tính tổng quát hóa (Feature Generalization) *(~50 giây)*
> Ngoài độ quan trọng trên dữ liệu hiện có, một đặc trưng tốt cần giữ được hiệu quả ổn định khi gặp dữ liệu mới trong tương lai.
> Điều này thể hiện qua hai tiêu chí.
>
> Thứ nhất là **Feature Coverage**, tức tỷ lệ mẫu có giá trị cho đặc trưng đó.
> Ta nên tránh những đặc trưng quá hiếm, chỉ xuất hiện ở dưới 1% mẫu dữ liệu, vì mô hình rất dễ ghi nhớ máy móc theo các trường hợp cá biệt này.
>
> Thứ hai là **Distribution Stability**, nghĩa là phân phối của đặc trưng không nên thay đổi quá nhanh theo thời gian để hạn chế tình trạng Data Drift.
>
> Tóm lại, ta luôn cần cân bằng giữa việc mô tả chi tiết cho dữ liệu hiện tại và giữ cho đặc trưng bền vững lâu dài.

*(Bỏ qua Slide 15 và Slide 16 — chuyển thẳng sang Slide cảm ơn)*

---

## Kết thúc *(~10 giây)*
> Dạ trên đây là phần trình bày của em về Chương 5: Feature Engineering.
> Em cảm ơn thầy đã theo dõi ạ.
