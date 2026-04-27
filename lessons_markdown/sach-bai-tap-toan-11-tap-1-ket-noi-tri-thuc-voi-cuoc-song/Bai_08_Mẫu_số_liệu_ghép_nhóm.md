# Bai 08 Mẫu số liệu ghép nhóm

================================================================================

d) Bác Hưng đạt được mục tiêu bơi ít nhất 60 phút mỗi ngày vào ngày thứ bao nhiêu của chương trình?
e) Tính tổng thời gian bác Hưng bơi sau 30 ngày đâu của chương trình.
2.47. Dãy các số chính phương sau đây không phải là cấp số cộng
1, 4, 9, 16, 25, 36, 49, 64, 81, ...
Tuy nhiên, chúng ta có thể lập một cấp số cộng liên quan bằng cách tìm hiệu của các số hạng liên tiếp của dãy số này.
a) Viết tám số hạng đâu của cấp số cộng liên quan được mô tả ở trên. Tìm công thức của số hạng thứ $n$ của cấp số cộng này.
b) Mô tả bằng cách nào để chúng ta có thể lập được một cấp số cộng từ dãy các số lập phương sau đây:
1, 8, 27, 64, 125, 216, 343, 512, 729, ...
c) Viết bảy số hạng đâu của cấp số cộng ở trong phần b) và tìm số hạng thứ $n$ của nó.
2.48. Chứng minh rằng nếu ba số theo thứ tự vừa lập thành một cấp số cộng vừa lập thành một cấp số nhân thì ba số ấy bằng nhau.
2.49. Anh Nam là một cầu thủ bóng đá chuyên nghiệp. Anh vừa kí hợp đồng 5 năm với một câu lạc bộ với mức lương năm khởi điểm là 300 triệu đồng. Chủ tịch câu lạc bộ đưa ra cho anh Nam ba phương án về lương như sau:
- Phương án 1: Mối năm ngoài mức lương cố định như trên, sẽ được thưởng thêm 50 triệu đồng.
- Phương án 2: Mối năm lương sẽ tăng thêm 10% so với lương năm trước đó, bắt đâu kể từ năm thứ hai.
- Phương án 3: Mối năm lương sẽ tăng thêm 30 triệu so với lương năm trước đó, bắt đâu kể từ năm thứ hai.
Em hãy tính giúp anh Nam xem với phương án lương nào thì tổng lương sau 5 năm của anh Nam là lớn nhất?
2.50. Một dãy số $(u_n)$ được gọi là một cấp số nhân cộng nếu nó cho bởi hệ thức truy hồi
$$
u_1 = a, u_{n+1} = qu_n + d.
$$

Nếu $q = 1$ ta có cấp số cộng với công sai $d$, còn nếu $d = 0$ ta có cấp số nhân với công bội $q$.
a) Giả sử $q \neq 1$. Dự đoán công thức số hạng tổng quát $u_n$.
b) Thiết lập công thức tính tổng $S_n$ của $n$ số hạng đâu của cấp số nhân cộng $(u_n)$.
---
*43*

CHƯƠNG III CÁC SỐ ĐẠC TRƯNG ĐO XU THẾ TRUNG TÂM CỦA MẪU SỐ LIỆU GHÉP NHÓM
## BÀI 8 MẪU SỐ LIỆU GHÉP NHÓM

## A. KIẾN THỨC CẦN NHỚ

- 1. Khi ta không thể thu thập được số liệu chính xác hoặc do yêu cầu của bài toán ta phải biểu diễn mẫu số liệu dưới dạng ghép nhóm để thuận lợi cho việc tổ chức, đọc và phân tích số liệu. Mẫu số liệu ghép nhóm là mẫu số liệu cho dưới dạng bảng tần số của các nhóm số liệu (Bảng 1). Mối nhóm số liệu là tập hợp gồm các giá trị của số liệu được ghép nhóm theo một tiêu chí xác định. Nhóm số liệu thường được cho dưới dạng $[a; b)$, trong đó $a$ là đâu mút trái, $b$ là đâu mút phải.
<table><tr><td>Nhóm</td><td>$[a_1; a_2)$</td><td>...</td><td>$[a_i; a_{i+1})$</td><td>...</td><td>$[a_k; a_{k+1})$</td></tr><tr><td>Tần số</td><td>$m_1$</td><td>...</td><td>$m_i$</td><td>...</td><td>$m_k$</td></tr></table>
> *Bảng 1. Mẫu số liệu ghép nhóm*

- 2. Để chuyển mẫu số liệu không ghép nhóm sang mẫu số liệu ghép nhóm ta thực hiện theo các bước sau:
Bước 1: Chia miền giá trị của mẫu số liệu thành một số nhóm theo tiêu chí cho trước.
Bước 2: Đemp số giá trị của mẫu số liệu thuộc mỗi nhóm (tần số) và lập bảng thống kê cho mẫu số liệu ghép nhóm.
Trong các bài tập, ta không nên chia thành quá nhiều hoặc quá ít nhóm. Các nhóm không giao nhau và nên có độ dài bằng nhau, tổng độ dài các nhóm lớn hơn khoảng biến thiên.
## B. VÍ DỤ

Ví dụ 1. 100 người thực hiện bài trắc nghiệm để đo chỉ số IQ, kết quả thu được như sau:
---
*44*

<table><tr><td>Chỉ số IQ</td><td>Dưới 70</td><td>[70; 85)</td><td>[85; 115)</td><td>[115; 130)</td><td>[130; 145)</td><td>Từ 145 trở lên</td></tr><tr><td>Số người</td><td>2</td><td>15</td><td>45</td><td>20</td><td>15</td><td>3</td></tr></table>
a) Nêu các nhóm số liệu và tần số tương ứng.
b) Người có chỉ số IQ từ 85 đến dưới 115 là ở mức trung bình. Xác định tỉ lệ người có IQ cao hơn mức trung bình.
###

a) Các nhóm số liệu gồm Dưới 70; [70; 85); [85; 115); [115; 130); [130; 145); Từ 145 trở lên với tần số tương ứng là 2, 15, 45, 20, 15, 3.
b) Số người có chỉ số IQ cao hơn mức trung bình là 20 + 15 + 3 = 38. Vậy tỉ lệ người có chỉ số IQ cao hơn mức trung bình là 38/100 = 38%.
- Ví dụ 2. Theo Tổ chức Y tế Thế giới (WHO), thiếu là tình trạng giảm lượng huyết sắc tố (Hb) dẫn tới sự thiếu cung cấp oxygen cho các mô trong cơ thể. Đối với nam giới trên 15 tuổi, chỉ số Hb (đơn vị tính là g/l) lớn hơn hoặc bằng 130 được xem là không bị thiếu , từ 110 đến dưới 130 là thiếu mức nhẹ, từ 80 đến dưới 110 là thiếu mức vừa, dưới 80 là mức nặng. Cho chỉ số Hb của một số học sinh nam lớp 12 cho kết quả như sau:
132, 135, 137, 131, 129, 125, 140, 147, 138, 137, 128, 112, 127, 129, 125, 98, 139, 138, 139, 141, 140, 105, 136, 133, 137, 138, 108, 133, 136, 141, 144, 134, 136, 137, 142.
Ghép nhóm cho mẫu số liệu này theo mức độ thiếu .
###

Có 25 học sinh có chỉ số Hb từ 130 trở lên (không bị thiếu ), 7 học sinh có chỉ số Hb từ 110 đến dưới 130 (th mức nhẹ), 3 học sinh có chỉ số Hb từ 80 đến dưới 110 (th mức trung bình). Ta có mẫu số liệu ghép nhóm:
<table><tr><td>Chỉ số Hb (g/l)</td><td>Từ 130 trở lên</td><td>[110; 130)</td><td>[80; 110)</td></tr><tr><td>Số học sinh</td><td>25</td><td>7</td><td>3</td></tr></table>
## C. BÀI TẬP

- 3.1. Từ 1/7/2019, dựa trên thu nhập bình quân đâu người (kí hiệu là GNIPC, tính theo đô la Mĩ), Ngân hàng Thế giới xác định một nền kinh tế ở mức thu nhập thấp nếu GNIPC nhỏ hơn 1 026, ở mức thu nhập dưới trung bình nếu GNIPC từ 1 026 đến dưới 3 996, ở mức thu nhập trên trung bình nếu GNIPC từ 3 996 đến dưới 12 376 và ở mức thu nhập cao nếu GNIPC từ 12 376 trở lên
---
*45*

