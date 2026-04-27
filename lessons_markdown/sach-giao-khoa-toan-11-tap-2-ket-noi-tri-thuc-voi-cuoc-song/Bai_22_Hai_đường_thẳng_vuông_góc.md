# Bai 22 Hai đường thẳng vuông góc

================================================================================

## B - TỰ LUẬN

- 6.35. Cho $0 < a \neq 1$. Tính giá trị của biểu thức $B = \log_a \left( \frac{a^2 \cdot \sqrt[3]{a} \cdot \sqrt[5]{a^4}}{\sqrt[4]{a}} \right) + a^{2\log_a \frac{\sqrt{105}}{30}}$.
- 6.36.
a) $3^{1-2x} = 4^x$;

b) $\log_3(x+1) + \log_3(x+4) = 2$.

- 6.37.
a) $y = \sqrt{4^x - 2^{x+1}}$;

b) $y = \ln(1 - \ln x)$.

- 6.38. Lạm phát là sự tăng mức giá chung một cách liên tục của hàng hoá và dịch vụ theo thời gian, tức là sự mất giá trị của một loại tiền tệ nào đó. Chẳng hạn, nếu lạm phát là 5% một năm thì sức mua của 1 triệu đồng sau một năm chỉ còn là 950 nghìn đồng (vì đã giảm mất 5% của 1 triệu đồng, tức là 50 000 đồng). Nói chung, nếu tỉ lệ lạm phát trung bình là $r\%$ một năm thì tổng số tiền $P$ ban đầu, sau $n$ năm số tiền đó chỉ còn giá trị là
$$
A = P \cdot \left(1 - \frac{r}{100}\right)^n.
$$

- a) Nếu tỉ lệ lạm phát là 8% một năm thì sức mua của 100 triệu đồng sau hai năm sẽ còn lại bao nhiêu?
- b) Nếu sức mua của 100 triệu đồng sau hai năm chỉ còn là 90 triệu đồng thì tỉ lệ lạm phát trung bình của hai năm đó là bao nhiêu?
- c) Nếu tỉ lệ lạm phát là 5% một năm thì sau bao nhiêu năm sức mua của số tiền ban đâu chỉ còn lại một half?
- 6.39. Giả sử quá trình nuôi cấy vi�uẩn tuân theo quy luật tăng trưởng tự do. Khi đó, nếu gọi $N_0$ là số lượng vi�uẩn ban đâu và $N(t)$ là số lượng vijuẩn sau $t$ giờ thì ta có:
$$
N(t) = N_0 e^{rt},
$$

trong đó $r$ là tỉ lệ tăng trưởng vijuẩn mỗi giờ.
Giả sử ban đâu có 500 con vijuẩn và sau 1 giờ tăng lên 800 con. Hỏi:
- a) Sau 5 giờ thì số lượng vijuẩn là khoảng bao nhiêu con?
- b) Sau bao lâu thì số lượng vijuẩn ban đâu sẽ tăng lên gấp?
- 6.40. Vào năm 1938, nhà vật lí Frank Benford đã đưa ra một phương pháp để xác định xem một bộ số đã được chọn ngẫu nhiên hay đã được chọn theo cách thủ công. Nếu bộ số này không được chọn ngẫu nhiên thì công thức Benford sau sẽ được dùng ước tính xác suất $P$ để chữ số $d$ là chữ số đâu tiên của bộ số đó: $P = \log \frac{d+1}{d}$. (Theo F. Benford, The Law of Anomalous Numbers, Proc. Am. Philos. Soc. 78 (1938), 551 – 572).
Chẳng hạn, xác suất để chữ số đâu tiên là 9 bằng khoảng 4,6% (thay $d = 9$ trong công thức Benford để tính $P$).
- a) Viết công thức tìm chữ số $d$ nếu cho trước xác suất $P$.
- b) Tìm chữ số có xác suất bằng 9,7% được chọn.
- c) Tính xác suất để chữ số đâu tiên là 1.
---
*26*

## CHƯƠNG VII QUAN HỆ VUÔNG GÓC TRONG KHÔNG GIAN

Chương này, ta sẽ tìm hiểu về quan hệ vuông góc, góc, khoảng cách và thể tích trong Hình học không gian.
### cul 22 HAI ĐƯỜNG THẢNG VUÔNG GÓC

## THUẬT NGỮ

- Góc giữa hai đường thẳng
- Hai đường thẳng vuông góc
## KIẾN THỨC, KĨ NĂNG

- NHận biết góc giữa hai đường thẳng.
- NHận biết hai đường thẳng vuông góc.
- Chứng minh hai đường thẳng vuông góc trong một số tình huống đơn giản.
- Vận dụng kiến thức về quan hệ vuông góc giữa hai đường thẳng để mô tả một số hình ảnh thực tế.
Đối với các nút giao thông cùng mức hay khác mức, để có thể dễ dàng bố trí các nhánh rẻ và để người tham gia giao thông có góc nhìn đảm bảo an toàn, khi thiết kế người ta đều cố hold để các tuyến đường tạo với nhau một góc đủ lớn và tốt nhất là góc vuông. Đối với nút giao thông cùng mức, tức là các đường giao nhau, thì góc giữa chúng là góc giữa hai đường thẳng mà ta đã biết. còn đối với nút giao khác mức, tức là các đường chéo nhau, thì góc giữa chúng được hiểu như thế nào? bài học này sẽ đề cập tới đối tượng toán học tương ứng.
> *Hình 7.1. Nút giao (khác mức) Trạm 2, Thủ Đức, Thành phố Hồ Chí Minh (Ảnh: vnexpress.net)*

---
*27*

## # 1. GÓC GIỮA HAI ĐƯỜNG THỂNG

H01. Trong không gian, cho hai đường thẳng chéo nhau $m$ và $n$. Từ hai điểm phân biệt $O, O'$ tuỳ ý lần lượt kẻ các catch đường thẳng $a, b$ và $a', b'$ tương ứng song song với $m, n$ (H.7.2).
- a) Mối catch đường thẳng $a, a'$ và $b, b'$ có cùng thuộc một mặt phẳng hay không?
- b) Lấy các điểm $A, B$ (khác $O$) tương ứng thuộc $a, b$. Đường thẳng qua $A$ song song với $OO'$ cắt $a'$ tại $A'$, đường thẳng qua $B$ song song với $OO'$ cắt $b'$ tại $B'$. thích vì sao $OAA'O', OBB'O', ABB'A'$ là các hình bình hành.
> *Hình 7.2*

- c) So sánh góc giữa hai đường thẳng $a, b$ và góc giữa hai đường thẳng $a', b'$.
(Gọi ý: Áp dụng định lí côsin cho các tam giác $OAB, O'A'B'$).
Góc giữa hai đường thẳng $m$ và $n$ trong không gian, kí hiệu $(m, n)$, là góc giữa hai đường thẳng $a$ và $b$ cùng đi qua một điểm và tương ứng song song với $m$ và $n$.
## Chú ý

- Để xác định góc giữa hai đường thẳng chéo nhau $a$ và $b$, ta có thể lấy một điểm $O$ thuộc đường thẳng $a$ và qua đó kẻ đường thẳng $b'$ song song với $b$. Khi đó $(a, b) = (a, b')$.
- Với hai đường thẳng $a, b$ bất kí: $0° \le (a, b) \le 90°$.
Nếu $a$ song song hoặc trùng với $a'$ và $b$ song song hoặc trùng với $b'$ thì $(a, b)$ và $(a', b')$ có mối quan hệ gì?
Ví dụ 1. Cho hình $ABCD.A'B'C'D'$ có các mặt là các hình vuông. Tính các góc $(AA', CD), (A'C', BD), (AC, DC')$.
Giải. (H.7.3)
Vì $CD // AB$ nên $(AA', CD) = (AA', AB) = 90°$. Tứ giác $ACC'A'$ có các catch cạnh đối bằng nhau nên nó là một hình bình hành. Do đó, $A'C' // AC$. Vì vậy $(A'C', BD) = (AC, BD) = 90°$.
Tương tự, $DC' // AB'$. Vì vậy $(AC, DC') = (AC, AB')$. Tam giác $AB'C$ có ba cạnh bằng nhau (vì là các đường chéo của các hình vuông có độ dài cạnh bằng nhau) nên nó là một tam giác đều. Từ đó, $(AC, DC') = (AC, AB') = 60°$.
> *Hình 7.3*

---
*28*

Vận dụng. Kim tự tháp Cheops là kim tự tháp lớn nhất trong các kim tự tháp ở Ai Cập, được xây dựng vào thế kỉ thứ 26 trước Công nguyên và là một trong bảy kì quan của thế giới cổ đại. Kim tự tháp có dạng hình chóp với đáy là hình vuông có cạnh dài khoảng 230 m, các cạnh bên bằng nhau và dài khoảng 219 m (kích thước hiện nay). (Theo britannica.com).
Tính (gần đúng) góc tạo bởi cạnh bên SC và cạnh đáy AB của kim tự tháp (H.7.4).
> *Hình 7.4*

## 2. HAI ĐƯỜNG THẢNG VUÔNG GÓC

HĐ2. Đối với haieanh cäh cua trong Hinh 7.5, tính góc giữa hai đường mép cua BC và MN.
Hai đường thẳng a, b được gọi là vuông góc với nhau, kí hiệu $a \perp b$, nếu góc giữa chúng bằng $90^\circ$.
Nếu đường thẳng a vuông góc với đường thẳng b thì a có vuông góc với các đường thẳng song song với b hay không?
> *Hình 7.5*

Ví dụ 2. Cho hình ABCD.A'B'C'D' (H.7.6).
- a) Xác định vị trí tương đối của hai đường thẳng AC và B'D'.
- b) Chứng minh rằng AC và B'D' vuông góc với nhau khi và chỉ khi ABCD là một hình thoi.
Giải
- a) Hai đường thẳng AC và B'D' lần lượt thuộc hai mặt phẳng song song (ABCD) và (A'B'C'D') nên chúng không có điểm chung, tức là chúng không thể trùng nhau hoặc cắt nhau.
> *Hình 7.6*

Tứ giác BDD'B' có hai cạnh đối BB' và DD' song song và bằng nhau nên nó là một hình bình hành. Do đó B'D' song song với BD. Mietskhác, BD không song song với AC nên B'D' không song song với AC.
Từ những điều trên suy ra AC và B'D' chéo nhau.
---
*29*

