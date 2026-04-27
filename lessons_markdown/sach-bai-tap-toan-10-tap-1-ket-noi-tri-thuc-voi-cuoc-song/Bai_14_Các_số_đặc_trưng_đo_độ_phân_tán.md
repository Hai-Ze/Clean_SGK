# Bai 14 Các số đặc trưng đo độ phân tán

================================================================================

- 5.9. Tổng số ca mắc Covid-19 tính đến ngày 26-8-2021 tại Thành phố Hồ Chí Minh và một số tỉnh lân cận được thống kê như sau:
190 174 81 182 19 728 19 048 8 155 6 103 5 807 4 544 3 760 3 297 2 541 2 000 1 934 1 602 1 195.
(Theo Bộ Y tế)
- a) Tính số trung bình và trung vị cho dãy số liệu trên.
- b) Giải thích tại sao số trung bình và trung vị lại khác nhau nhiều?
- 5.10. Lan thống kê số anh,, em ruột của các bạn trong lớp thu được bảng số liệu sau:
<table><tr><td>Số anh,, em ruột</td><td>0</td><td>1</td><td>2</td><td>3</td></tr><tr><td>Số bạn</td><td>4</td><td>25</td><td>5</td><td>1</td></tr></table>
Xác định mốt cho mẫu số liệu trên và giải thích ý nghĩa.
- 5.11. Thống kê GDP năm 2020 (đơn vị: tỉ đô la Mỹ) của 10 nước tại khu vực Đông Nam Á được kết quả như sau:
<table><tr><td>Brunei</td><td>Campuchia</td><td>Indonesia</td><td>Lào</td><td>Malaysia</td></tr><tr><td>12,02</td><td>25,95</td><td>1 059,64</td><td>19,08</td><td>338,28</td></tr><tr><td>Myanmar</td><td>Philippines</td><td>Singapore</td><td>Thái Lan</td><td>Việt Nam</td></tr><tr><td>81,26</td><td>362,24</td><td>339,98</td><td>501,89</td><td>340,82</td></tr></table>
(Theo statista.com)
- a) Tìm các cho dãy số liệu trên.
- b) Giải thích ý nghĩa của các này. Việt Nam có thuộc nhóm 25% quốc gia có GDP năm 2020 cao nhất trong khu vực Đông Nam Á không?
- 5.12. Diện tích của các tỉnh đồng bằng Cửu Long năm 2022 (đơn vị: nghìn km²) là:
1,44 3,54 2,67 2,39 4,49 5,29 3,31 1,62 2,36 3,38 1,53 6,35 2,51.
- a) Tính số trung bình, trung vị cho dãy số liệu trên.
- b) Giải thích ý nghĩa của mỗi số thu được ở câu a.
---
*77*

BÀI 14
## # CÁC SỐ ĐẠC TRƯNG ĐO ĐỘ PHÂN TÁN

## A - Kiến thức cần nhớ

- Các số đặc trưng đo độ phân tán là các số cho ta biết thông tin về sự biến động mẫu số liệu. Các số này càng lớn thì số liệu biến động càng nhiều hay càng phân tán.
- Khoảng biến thiên, kí hiệu là $R$, là hiệu số giữa giá trị lớn nhất và giá trị nhỏ nhất trong mẫu số liệu.
- Khoảng tử phân vị, kí hiệu là $\Delta_Q$, là hiệu số tử phân vị thứ ba và tử phân vị thứ nhất tức là: $\Delta_Q = Q_3 - Q_1$. Khoảng tử phân vị đo độ phân tán của 50% số liệu ở giữa của dãy số liệu đã được sắp xếp.
- Với dãy số liệu $x_1, x_2, \dots, x_n$, nếu gọi số trung bình là $\bar{x}$ thì phương sai là giá trị $$s^2 = \frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2.$$
- Căn bậc hai của phương sai, $s = \sqrt{s^2}$, được gọi là độ lệch chuẩn.
- Trong mẫu số liệu có khi gặp những giá trị quá lớn hoặc quá nhỏ so với đa số các giá trị khác, chúng được gọi là các giá trị bất thường. Để xác định giá trị bất thường ta sử dụng quy tắc sau: các giá trị lớn hơn $Q_3 + 1,5 \cdot \Delta_Q$ hoặc bé hơn $Q_1 - 1,5 \cdot \Delta_Q$, trong đó $\Delta_Q$ là khoảng tử phân vị, được xem là giá trị bất thường.
## B - Ví dụ

Ví dụ 1. Nhiệt độ trung bình (đơn vị: °C) các tháng trong năm tại Hà Nội và Thành phố Hồ Chí Minh được cho trong bảng sau:
<table><tr><td>Tháng</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>Hà Nội</td><td>16,4</td><td>17,0</td><td>20,2</td><td>23,7</td><td>27,3</td><td>28,8</td><td>28,9</td><td>28,2</td><td>27,2</td><td>24,6</td><td>21,4</td><td>18,2</td></tr><tr><td>Thành phố Hồ Chí Minh</td><td>25,8</td><td>26,7</td><td>27,9</td><td>28,9</td><td>28,3</td><td>27,5</td><td>27,1</td><td>27,1</td><td>26,8</td><td>26,7</td><td>26,4</td><td>25,7</td></tr></table>
(Theo weatherspark.com)
---
*78*

- a) Tính khoảng biến thiên, khoảng tức phân vị và độ lệch chuẩn cho mỗi dãy số liệu trên.
- b) Có nhận xét gì về sự biến động của nhiệt độ trung bình các tháng trong năm tại hai thành phố này?
## Giải

- a) Với dãy số liệu về nhiệt độ trung bình các tháng tại Hà Nội:
Giá trị nhỏ nhất là 16,4.
Giá trị lớn nhất là 28,9.
Khoảng biến thiên là: $R = 28,9 - 16,4 = 12,5$.
Dãy số liệu sắp xếp theo thứ tự không giảm:
16,4 17,0 18,2 20,2 21,4 23,7 24,6 27,2 27,3 28,2 28,8 28,9.
Trung vị là $Q_2 = (23,7 + 24,6) : 2 = 24,15$.
Nửa dữ liệu bên trái $Q_2$ là:
16,4 17,0 18,2 20,2 21,4 23,7.
Do đó, $Q_1 = (18,2 + 20,2) : 2 = 19,2$.
Nửa dữ liệu bên phải $Q_2$ là:
24,6 27,2 27,3 28,2 28,8 28,9.
Do đó, $Q_3 = (27,3 + 28,2) : 2 = 27,75$.
Khoảng tức phân vị cho mẫu số liệu là: $\Delta_Q = Q_3 - Q_1 = 27,75 - 19,2 = 8,55$.
Số trung bình của mẫu số liệu là: $\bar{x} = \frac{16,4 + 17,0 + \dots + 18,2}{12} \approx 23,49$.
Độ lệch chuẩn:
$$
s_1 = \sqrt{\frac{(16,4 - 23,49)^2 + \dots + (18,2 - 23,49)^2}{12}} \approx 4,52.
$$

Làm tương tự với dãy số liệu về nhiệt độ trung bình cho các tháng tại Thành phố Hồ Chí Minh ta có:
Khoảng biến thiên: $R = 3,2$.
Khoảng tức phân vị là: $\Delta_Q = 27,7 - 26,55 = 1,15$.
Độ lệch chuẩn $s_2 = 0,91$.
- b) Khoảng biến thiên, khoảng tức phân vị, độ lệch chuẩn của dãy số liệu về nhiệt độ trung bình các tháng tại Thành phố Hồ Chí Minh đều nhỏ hơn các số đặc trưng này tại Hà Nội nên taonce định rằng nhiệt độ trung bình các tháng ở Thành phố Hồ Chí Minh ít biến động hơn.
---
*79*

Ví dụ 2. Điều thi môn Toán của các bạn trong lớp được cho trong bảng sau:
<table><tr><td>Điểm</td><td>0</td><td>5</td><td>6</td><td>7</td><td>10</td></tr><tr><td>Tần số</td><td>1</td><td>10</td><td>20</td><td>10</td><td>1</td></tr></table>
Tìm khoảng biến thiên của mẫu số liệu trên. Có nên dùng đại lượng này để đo độ phân tán của mẫu số liệu trên không?
Giải
Điểm thi thấp nhất là 0, cao nhất là 10. Do đó, khoảng biến thiên là $10 - 0 = 10$.
Hầu hết các bạn trong lớp có điểm 5, 6, 7 vì vậy dùng khoảng biến thiên để đo độ phân tán của dãy số liệu này sẽ không hợp lí.
## C - Bios

5.13. Cho hai biểu đồ chấm điểm biểu diễn hai mẫu số liệu A, B như sau:
A
B
trong đó, mỗi chấm biểu diễn một giá trị trong mẫu số liệu.
Không tính, hãy cho biết:
- a) độ lệch chuẩn của mẫu số liệu nào lớn hơn.
- b) Khoảng biến thiên của hai mẫu số liệu có như nhau không.
5.14. Cho hai dãy số liệu sau:
A: 4 5 7 9 10;
B: 9 10 12 14 15.
Không tính, hãy cho biết:
- a) Khoảng biến thiên của hai dãy có như nhau không.
- b) độ lệch chuẩn của hai dãy có như nhau không.
5.15. Điều số của hai vận động viên bắn cung trong 10 lần bắn thử để chuẩn bị cho Olympic Tokyo 2020 được ghi lại như sau:
Vận động viên A: 10 9 8 10 9 9 9 10 9 8;
Vận động viên B: 5 10 10 10 10 7 9 10 10 10.
- a) Tìm khoảng biến thiên và độ lệch chuẩn của mỗi dãy số liệu trên.
- b) Vận động viên nào có thành tích bắn thử ổn định hơn?
---
*80*

- 5.16. Trong các dãy số liệu sau, dãy nào có độ lệch chuẩn lớn nhất?
- (a) 98 99 100 101 102.
- (b) 2 4 6 8 10.
- (c) 2 10.
- 5.17. Mẫu số liệu sau là chiều cao (đơn vị: cm) của các bạn trong tổ của Lan:
165 168 157 162 165 165 179 148 170 167.
- a) Tính khoảng tức phân vị của mẫu số liệu trên.
- b) Khoảng tức phân vị có bị ảnh hưởng bởi chiều cao của bạn cao nhất, bạn thấp nhất không?
- 5.18. Bình dùng đồng hồ đo thời gian để một vật rơi tự do (đơn vị: giây) từ vị trí A đến vị trí B trong 10 lần cho kết quả như sau:
0,398 0,399 0,408 0,410 0,406 0,405 0,402 0,401 0,290 0,402.
Bình nghĩ là giá trị 0,290 ở lần đo thứ 9 không chính xác. Hãy kiểm tra nghi ngờ của Bình.
## BÀI TẬP CUỐI CHƯƠNG V

## A – Trắc nghiệm

- 5.19. Số quy tròn của số gần đúng $167,23 \pm 0,07$ là A. 167,23. B. 167,2. C. 167,3. D. 167.
- 5.20. Biết độ ẩm không khí tại Hà Nội là $51\% \pm 2\%$. Khi đó A. Sai số tuyệt đối $\delta = 2\%$. B. Sai số tuyệt đối $\delta = 1\%$. C. độ chính xác $d = 2\%$. D. độ chính xác $d = 1\%$.
- 5.21. Một học sinh thực hành đo chiều cao của một toà tháp cho kết quả là 200 m. Biết chiều cao thực của toà tháp là 201 m, sai số tương đối là A. 0,5%. B. 1%. C. 2%. D. 4%.
- 5.22. Điều thi học kì môn Toán của một nhóm bạn như sau:
8 9 7 10 7 5 7 8.
Mốt của mẫu số liệu trên là
- A. 5. B. 7. C. 8. D. 9.
---
*81*

- 5.23. Trung vị của mẫu số liệu trong Barb 5.22 là
- A. 6.
- B. 7.
- C. 7,5.
- D. 8.
- 5.24. Bổ sung thêm số 9 vào mẫu số liệu trong Barb 5.22 thì trung vị của mẫu số liệu mới là
- A. 6.
- B. 7.
- C. 7,5.
- D. 8.
- 5.25. Cho mẫu số liệu sau:
156
158
160
162
164.
Nếu bổ sung hai giá trị 154, 167 vào mẫu số liệu này thì so với mẫu số liệu ban đầu:
- A. Trung vị và số trung bình đều không thay đổi.
- B. Trung vị thay đổi, số trung bình không thay đổi.
- C. Trung vị không thay đổi, số trung bình thay đổi.
- D. Trung vị và số trung bình đều thay đổi.
- 5.26. Cho mẫu số liệu sau:
156
158
160
162
164.
Tứ phân vị thứ nhất của mẫu số liệu trên là
- A. 156.
- B. 157.
- C. 158.
- D. 159.
- 5.27. Mẫu số liệu trong Barb 5.26 có khoảng biến thiên là
- A. 2.
- B. 4.
- C. 6.
- D. 8.
- 5.28. Mẫu số liệu mà tất cả các số trong mẫu này bằng nhau có phương sai là
- A. -1.
- B. 0.
- C. 1.
- D. 2.
- 5.29. Số giá trị trong mẫu số liệu nhỏ hơn tứ phân vị dưới $Q_1$ chiếm khoảng
- A. 25% số giá trị của dãy.
- B. 50% số giá trị của dãy.
- C. 75% số giá trị của dãy.
- D. 100% số giá trị của dãy.
---
*82*

- 5.30. Khoảng tức phân vị $\Delta_Q$ là
- A. $Q_2 - Q_1$.
- B. $Q_3 - Q_1$.
- C. $Q_3 - Q_2$.
- D. $(Q_1 + Q_3) : 2$.
## B – Tự luận

- 5.31. Một nhân viên kiểm tra định kind một cột đo xăng dầu, kết quả đo (trong một thời gian nhất định) là 50 lít. Đồng hồ của cột đo xăng dầu báo là 50,3 lít. Theo quy định, sai số lớn nhất đối với kiểm tra định kind là 0,5% (Theo Văn bản Kĩ thuật đo lường Việt Nam, ĐLVN 10 : 2017). Giá trị trên đồng hồ của cột đo xăng dầu có nằm trong giới hạn cho phép không?
- 5.32. Điều tổng kết học kind các môn học của An được cho như sau:
<table><tr><td>Toán</td><td>Vật lí</td><td>Hoá học</td><td>Ngữ văn</td><td>Lịch sử</td><td>Địa lí</td><td>Tin học</td><td>Tiếng Anh</td></tr><tr><td>7,6</td><td>8,5</td><td>7,4</td><td>7,2</td><td>8,6</td><td>8,3</td><td>8,0</td><td>9,2</td></tr></table>
a) Biết rằng điểm môn Toán và môn Ngữ văn tính hệ số 2, các môn khác tính hệ số 1. Điều trung bình học kind của An là bao nhiêu?
b) Thực hiện làm tròn điểm trung bình tính được ở câu a đến hàng phần mười.
- 5.33. Z-score là chỉ số được tổ chức y tế thế giới WHO sử dụng để đánh giá tình trạng dinh dưỡng của người thông qua các thông số chiều cao, cân nặng và độ tuổi.
$$
Z = \frac{H - \bar{h}}{s}
$$

trong đó $\bar{h}$ là chiều cao trung bình của lứa tuổi, $s$ là độ lệch chuẩn, $H$ là chiều cao người đang xét. Nếu $Z < -3$ thì người đó suy dinh dưỡng thể thấp còi, mức độ nặng; Nếu $-3 \le Z < -2$ thì người đó suy dinh dưỡng thể thấp còi, mức độ vừa. Hỏi một người 17 tuổi, cao 155 cm có bị suy dinh dưỡng thể thấp còi không? Nếu bị thì ở mức độ nào? Biết rằng chiều cao trung bình của nam 17 tuổi là 175,16 cm và độ lệch chuẩn là 7,64 cm (Theo WHO).
- 5.34. Thời gian chờ của 10 bệnh nhân (đơn vị: phút) tại một phòng khám được ghi lại như sau:
5 17 22 9 8 11 2 16 55 5.
a) Tính số trung bình, trung vị và mốt của dãy số liệu trên.
b) Nên dùng đại lượng nào để biểu diễn thời gian chờ của bệnh nhân tại phòng khám này?
---
*83*

- 5.35. Một học sinh dùng một dụng cụ đo đường kính $d$ của một viên bi (đơn vị: mm) thu được kết quả sau:
<table><tr><td>Lần đo</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>$d$</td><td>6,50</td><td>6,51</td><td>6,50</td><td>6,52</td><td>6,49</td><td>6,50</td><td>6,78</td><td>6,49</td></tr></table>
a) Bạn Minh cho rằng kết quả đo ở lần 7 không chính xác. Hãy kiểm tra khẳng định này của Minh.
b) Tìm giá trị xấp xỉ cho đường kính của viên bi.
- 5.36. Thu nhập theo tháng (đơn vị: triệu đồng) của các công nhân trong một công ty nhỏ được cho như sau:
5,5 6,0 8,0 7,0 7,5 8,0 7,0 9,5 12,0 10,0 4,5 11,0 13,0 9,5 8,5 4,0.
a) Tính thu nhập trung bình theo tháng của công nhân công ty này.
b) Trong đại dịch Covid-19 công ty có chính sách hỗ trợ 25% công nhân có thu nhập thấp nhất. Số nào trong các phân vị giúp xác định các công nhân trong diện được hỗ trợ? Tính giá trị phân vị đó.
KẾT NỐI TRI THỨC VỚI CUỘC SỐNG
---
*84*

LỜI GIẢI - HƯỚNG DẪN - ĐÁP SỐ
## CHƯƠNG I - MỆNH ĐỀ VÀ TẬP HỢP

### Bài 1 MỆNH ĐỀ

- 1.1. a) Sai. b) Sai. c) Đúng.
- 1.2. a) 106 không phải là hợp số. b) Tổng số đo ba góc trong một tam giác không bằng $180^\circ$.
- 1.3. Mệnh đề $P \Rightarrow Q$: “Nếu tứ giác $ABCD$ là hình bình hành thì tứ giác $ABCD$ có $AB \parallel CD$ và $AB = CD$”. Mệnh đề đào $Q \Rightarrow P$: “Nếu tứ giác $ABCD$ có $AB \parallel CD$ và $AB = CD$ thì tứ giác $ABCD$ là hình bình hành”.
- 1.4. a) Hai góc bằng nhau là điều kiện cần để hai góc đó đối định. b) Số tự nhiên chia hết cho 3 là điều kiện cần để tổng các chữ số của nó chia hết cho 3.
- 1.5. a) Sai. b) Đúng.
- 1.6. a) Mệnh đề $P \Leftrightarrow Q$: “$x^2 + y^2 = 0$ khi và chỉ khi $x = 0$ và $y = 0$”. Giả sử ta có $x^2 + y^2 = 0$. Vì $x^2 \ge 0$, $y^2 \ge 0$ nên $x^2 + y^2 \ge 0$ với mọi số thực $x, y$. Do vậy từ $x^2 + y^2 = 0$ ta suy ra $x^2 = 0$, $y^2 = 0$. Do đó $x = 0$ và $y = 0$. Vậy mệnh đề $P \Rightarrow Q$ đúng. Ngược lại, nếu có $x = 0$ và $y = 0$, nhiên nhiên ta suy ra $x^2 + y^2 = 0$. vậy mệnh đề $Q \Rightarrow P$ đúng. Vậy mệnh đề $P \Leftrightarrow Q$ đúng.
- b) Mệnh đề $P \Leftrightarrow Q$: “$x^2 > 0$ khi và chỉ khi $x > 0$”. Giả sử $x^2 > 0$. Vì $x^2 \ge 0$ với mọi số thực $x$, nên từ $x^2 > 0$ ta suy ra $x^2 \ne 0$ hay $x \ne 0$. Điều này không suy ra $x > 0$. Do đó, mệnh đề $P \Rightarrow Q$ sai. Vậy mệnh đề $P \Leftrightarrow Q$ sai.
---
*85*

- 1.7. Mệnh đề có thể phát biểu dưới dạng: “Có một số thực $x$ thoả mãn $x^4 < x^2$”.
Mệnh đề này đúng vì tồn tại $x = \frac{1}{2} \in \mathbb{R}$ thoả mãn $\frac{1}{16} = x^4 < x^2 = \frac{1}{4}$.
Mệnh đề phủ định của $P$ là: “$\forall x \in \mathbb{R}, x^4 \ge x^2$”.
- 1.8. Mệnh đề phủ định của mệnh đề $P$ là:
“Có một số tự nhiên có chữ số tận cùng bằng 0 không chia hết cho 10”.
## Bài 2

## TẬP HỢP VÀ CÁC PHÉP TOÁN TRÊN TẬP HỢP

- 1.9. a) Đ; b) Đ; c) S; d) S.
- 1.10. a) $A = \{1; 4; 5; 8\}; B = \{2; 4; 7; 8; 9\}$.
b) $A \cup B = \{1; 2; 4; 5; 7; 8; 9\}$. Từ đó suy ra $n(A \cup B) = 7$.
c) $A \setminus B = \{1; 5\}$.
d) $B \setminus A = \{2; 7; 9\}$.
- 1.11. $A = \{4n | n \in \mathbb{N}, 0 \le n \le 4\}; B = \{(-3)^n | n \in \mathbb{N}, 1 \le n \le 4\}; C = \{M | MA = MB\}$.
- 1.12. $B = \emptyset$.
- 1.13. a) Đúng; b) Sai; c) Đúng.
- 1.14. a) $\emptyset$ b) $(-2; 1)$ c) $(-2; 3]$ d) $(-3; 2)$
- 1.15. a) Có 36 người hoặc thích chơi thể thao, hoặc thích câu cá.
b) Có 3 người thích cả câu cá và chơi thể thao.
c) Có 12 người chỉ thích câu cá, không thích chơi thể thao.
## BÀI TẬP CUỐI CHƯƠNG I

## A - Trắc nghiệm

<table><tr><td>1.16. D</td><td>1.19. A</td><td>1.22. C</td><td>1.25. B</td><td>1.28. A</td><td>1.31. A</td></tr><tr><td>1.17. B</td><td>1.20. C</td><td>1.23. B</td><td>1.26. C</td><td>1.29. C</td><td>1.32. B</td></tr><tr><td>1.18. D</td><td>1.21. B</td><td>1.24. A</td><td>1.27. B</td><td>1.30. B</td><td></td></tr></table>
---
*86*

## B – Tự luận

- 1.33. a) Có thể viếtoornghon dò vi dò: “$\forall n \in \mathbb{N}$, nếu $n$ có tận cùng là 0 thì $n$ chia hết cho 10”. Mệnh đề này là mệnh đề đúng vì với bất cứ số tự nhiên nào có tận cùng bằng 0, số đó đều chia hết cho 10.
b) Có thể viết mệnh đề dưới dạng: “$\forall x \in \mathbb{R}, x^2 > 0$”. Mệnh đề này sai vì với $x = 0$ thì $x^2 = 0$.
c) Mệnh đề đúng.
- 1.34. a) Mệnh đề đúng;
b) Mệnh đề đúng.
- 1.35. a) Đ;
b) Đ;
c) Đ;
d) S.
$$
1.36. A = \left\{ -\frac{1}{2}; \frac{1}{2}; 1 \right\};
$$

$$
B = \{2; 3\}.
$$

- 1.37. a) $A = [-4; 4]$;
$$
B = (-3; 8];
$$

b) $A \cap B = (-3; 4]$;

$$
A \setminus B = [-4; -3];
$$

$$
B \setminus A = (4; 8].
$$

- 1.38. $3 < a < 5$.
- 1.39. a) S;
b) S;
c) Đ.
- 1.40. Ta có: $20 + 18 - 4 = 34$ học sinh hoặc thích môn Toán hoặc thích môn Ngữ văn. Do đó có $40 - 34 = 6$ học sinh không thích môn nào trong hai môn Toán và Ngữ văn.
- 1.41. Sử dụng biểu đồ Ven để biểu diễn các tập hợp.
a) Gọi $x$ là số cửa hàng bán cả quần áo và giày.
$$
\text{Ta có: } (26 - x) + x + (16 - x) = 34 \Rightarrow x = 8.
$$

Vậy số cửa hàng bán cả quần áo và giày là 8 cửa hàng.
b) Số cửa hàng chỉ bán một trong hai loại quần áo hoặc giày là
$$
18 + 8 = 26 \text{ (cửa hàng).}
$$

c) Số cửa hàng không bán cả hai loại hàng hoá trên là
$$
46 - 8 - 26 = 12 \text{ (cửa hàng).}
$$

---
*87*

CHƯƠNG II – BẤT PHƯƠNG TRÌNH VÀ HỆ BẤT PHƯƠNG TRÌNH BẬC NHẤT HAI ẤN
## Bài 3 BẤT PHƯƠNG TRÌNH BẬC NHẤT HAI ẤN

- 2.1. a) Miền nghiệm là half mặt phẳng bờ $d: -3x + y = 4$ chứa gốc toạ độ và bỏ đi đường thẳng $d$.
- b) Miền nghiệm của bất phương trình $-3x + y \le 4$ là half mặt phẳng bờ $d: -3x + y = 4$ chứa gốc toạ độ.
- Miền nghiệm của bất phương trình $-3x + y \ge 4$ là half mặt phẳng bờ $d: -3x + y = 4$ không chứa gốc toạ độ.
- 2.2. Xét bất phương trình $2x + 3y + 3 \le 5x + 2y + 3$.
- Chuyển về ta được $3x - y \ge 0$. Miền nghiệm của bất phương trình là half mặt phẳng bờ $d: 3x - y = 0$ chứa điểm $(1; 0)$.
- 2.3. Đường thẳng $d$ đi qua hai điểm $(0; -2)$ và $(4; 0)$ có phương trình $x - 2y = 4$. Vì miền nghiệm chứa gốc toạ độ nên bất phương trình cần tìm là $x - 2y \le 4$.
- 2.4. a) Miền nghiệm của bất phương trình là half mặt phẳng bờ $d: x + 2y = -4$ chứa gốc toạ độ.
- b) Các điểm $(x; y)$ cần tìm là $(-1; -1)$, $(-2; -1)$.
- 2.5. a) Theo đề bài, ta có:
$$
140x + 180y \le 170(x + y).
$$

- Bằng cách chuyển về ta được bất phương trình bậc nhất hai ẩn $30x - 10y \ge 0$ hay $3x - y \ge 0$.
- b) Biểu diễn miền nghiệm của bất phương trình bậc nhất hai ẩn $3x - y \ge 0$.
- Bước 1. Vẽ đường thẳng $d: 3x - y = 0$ trên mặt phẳng toạ độ.
- Bước 2. Lấy điểm $M(1; 0)$ không thuộc $d$ và điểm $M$ thoả mãn $3 \cdot 1 - 0 = 3 > 0$.
- Do đó, miền nghiệm của bất phương trình là half mặt phẳng bờ $d$ chứa điểm $M(1; 0)$.
---
*88*

## Bài 4 HỆ BẤT PHƯƠNG TRÌNH BẬC NHẤT HAI ẦN

- 2.6. a) Miền nghiệm là miền tam giác $ABC$ với $A(-1; 5)$, $B(-1; 0)$ và $C(4; 0)$.
- b) Miền nghiệm là miền không bị gạch như hình dưới đây.
- c) Miền nghiệm là miền hình chữ nhật $ABCD$ với $A(3; 3)$, $B(3; -2)$, $C(-1; -2)$ và $D(-1; 3)$.
- 2.7. Miền nghiệm của hệ bất phương trình đã cho là miền tam giác $AOB$ với $A(6; 0)$, $B(0; 6)$ và $O(0; 0)$.
Tính giá trị của $F$ tại các định của tam giác: $F(0; 0) = 0$, $F(6; 0) = 12$ và $F(0; 6) = 18$. So sánh các giá trị đó ta được giá trị lớn nhất cần tìm là $F(0; 6) = 18$ và giá trị nhỏ nhất cần tìm là $F(0; 0) = 0$.
- 2.8. Miền nghiệm của hệ bất phương trình bậc nhất hai ẩn là hình vuông $ABCD$ với $A(5; 0)$, $B(0,5; -4,5)$, $C(-4; 0)$ và $D(0,5; 4,5)$.
---
*89*

Tính giá trị của $F$ tại các định của tứ giác: $F(5; 0) = 20$, $F(0,5; -4,5) = \frac{31}{2}$, $F(-4; 0) = -16$ và $F(0,5; 4,5) = -\frac{23}{2}$. So sánh các giá trị đó ta được giá trị lớn nhất cần tìm là $F(5; 0) = 20$ và giá trị nhỏ nhất cần tìm là $F(-4; 0) = -16$.
2.9. Gọi $x$ và $y$ lần lượt là số lít nước loại $A$ và $B$ cần pha chế. Khi đó, theo đề bài
$$
\text{ta có hệ bất phương trình } \begin{cases} x \ge 0 \\ y \ge 0 \\ x + y \le 9 \\ 45x + 15y \le 315 \\ 0,5x + 2y \le 12. \end{cases}
$$

Số điểm thưởng đội chơi nhận được là $F(x; y) = 60x + 80y$ (điểm). Ta cần tìm giá trị lớn nhất của $F(x; y)$ với $(x; y)$ thoả mãn hệ trên.
Miền nghiệm của hệ là $OABCD$ với $A(0; 6)$, $B(4; 5)$, $C(6; 3)$, $D(7; 0)$ và $O(0; 0)$.
---
*90*

Tính giá trị của $F$ tại các định của ngũ giác: $F(0; 6) = 480$, $F(4; 5) = 640$, $F(6; 3) = 600$, $F(7; 0) = 420$ và $F(0; 0) = 0$. So sánh các giá trị đó ta được giá trị lớn nhất cần tìm là $F(4; 5) = 640$. vậy cần pha chế 4 lít nước loại A và 5 lít nước loại B để số điểm thưởng nhận được là lớn nhất.
## BÀI TẬP CUỐI CHƯƠNG II

## A - Trắc nghiệm

<table><tr><td>2.10. C</td><td>2.13. D</td><td>2.16. C</td><td>2.19. D</td><td>2.22. A</td></tr><tr><td>2.11. B</td><td>2.14. A</td><td>2.17. B</td><td>2.20. C</td><td>2.23. B</td></tr><tr><td>2.12. C</td><td>2.15. D</td><td>2.18. B</td><td>2.21. B</td><td>2.24. A</td></tr></table>
2.24. Gọi $x$ và $y$ tương ứng là số bao loại $X$ và loại $Y$. Khi đó, theo đề bài ta có hệ
$$
\text{bất phương trình } \begin{cases} x \ge 0 \\ y \ge 0 \\ 2x + y \ge 12 \\ 2x + 9y \ge 36 \\ 2x + 3y \ge 24. \end{cases}
$$

Miền nghiệm của hệ là miền có các định là $A(0; 12)$, $B(3; 6)$, $C(9; 2)$, $D(18; 0)$ (miền không bị gạch).
Chi phí để mua hai loại thức ăn là $F(x; y) = 250x + 200y$ (nghìn đồng).
Thay giá trị tại các định ta có $F(0; 12) = 2400$, $F(3; 6) = 1950$, $F(9; 2) = 2650$, $F(18; 0) = 4500$. Do đó, giá trị nhỏ nhất là $F(3; 6) = 1950$. vậy chi phí nhỏ nhất để mua hai loại thức ăn là 1,95 triệu đồng.
---
*91*

## B – Tự luận

- 2.25. a) Miền nghiệm là half mặt phẳng bờ $d: x + y = -4$ chứa gốc toạ độ.
- b) Miền nghiệm là half mặt phẳng bờ $d: 2x - y = 5$ chứa gốc toạ độ.
- c) Miền nghiệm là half mặt phẳng bờ $d: x + 2y = 0$ chứa điểm $A(-1; 0)$, không kể đường thẳng $d$.
- d) Miền nghiệm là half mặt phẳng bờ $d: -x + 2y = 0$ chứa điểm $A(-1; 0)$, không kể đường thẳng $d$.
- 2.26. a) Miền nghiệm là miền tam giác $ABC$ bỏ đi hai cạnh $AB, AC$, với $A(4; 0)$ và $B(10; 6)$ và $C(10; 0)$.
- b) Miền nghiệm là miền hình thang $ABCD$ với $A(-2; 0)$, $B(2; 0)$, $C(1; 1)$ và $D(-1; 1)$.
- c) Hệ vô nghiệm.
- 2.27. Miền nghiệm của hệ bất phương trình đã cho là hình thang $ABCD$ với $A(-5; -1)$, $B(5; -1)$, $C(3; 1)$ và $D(-3; 1)$. Tính giá trị của $F$ tại các điểm ta được:
$$
F(-5; -1) = -13, F(5; -1) = 7, F(3; 1) = 9, F(-3; 1) = -3.
$$

Vậy giá trị lớn nhất là $F(3; 1) = 9$ và giá trị nhỏ nhất là $F(-5; -1) = -13$.
- 2.28. Gọi $x$ và $y$ lần lượt là số tấn sản phẩm loại $A$ và loại $B$ mà phân xưởng sản
xuất được. Khi đó, theo đề bài ta có hệ bất phương trình $$ \begin{cases} x \ge 0 \\ y \ge 0 \\ 3x + y \le 6 \\ x + y \le 4. \end{cases} $$
Số tiền lãi phân xưởng thu được là $F(x; y) = 2x + 1,6y$ (triệu đồng). Ta cần tìm giá trị lớn nhất của $F(x; y)$ với $(x; y)$ thoả mãn hệ trên.
Miền nghiệm của hệ là miền giác $OABC$ với $O(0; 0)$, $A(0; 4)$, $B(1; 3)$ và $C(2; 0)$.
---
*92*

Tính giá trị của $F$ tại các định ta được $F(0; 4) = \frac{32}{5}$, $F(1; 3) = \frac{34}{5}$, $F(2; 0) = 4$, $F(0; 0) = 0$. Khi đó giá trị lớn nhất cần tìm là $F(1; 3) = \frac{34}{5}$. vậy số tiền lãi lớn nhất mà phân xưởng có thể thu được là 6,8 triệu đồng.
2.29. a) Gọi $x$ và $y$ lần lượt là số cốc đồ uống I và II thoả mãn điều kiện đề bài.
Khi đó ta có $x \ge 0$ và $y \ge 0$. hơn nữa, để người ăn kiêng được cung cấp đủ lượng calo và vitamin thì $60x + 60y \ge 300$, $12x + 6y \ge 36$ và $10x + 30y \ge 90$.
Từ đó, ta có hệ bất phương trình bậc nhất hai ẩn:
$$
\begin{cases} x \ge 0 \\ y \ge 0 \\ 60x + 60y \ge 300 \text{ hay } 12x + 6y \ge 36 \\ 10x + 30y \ge 90 \end{cases} \quad \begin{cases} x \ge 0 \\ y \ge 0 \\ x + y \ge 5 \\ 2x + y \ge 6 \\ x + 3y \ge 9 \end{cases}
$$

Miền nghiệm là miền không bị gạch với các định $A(0; 6)$, $B(1; 4)$, $C(3; 2)$, $D(9; 0)$ như hình dưới đây.
b) Chi phí cho hai loại đồ uống là $F(x; y) = 12x + 15y$ (nghìn đồng).
c) Ta tính giá trị của $F$ tại các định: $F(0; 6) = 90$, $F(1; 4) = 72$, $F(3; 2) = 66$, $F(9; 0) = 108$. Do đó $F$ nhỏ nhất tại $(x; y) = (3; 2)$.
Vậy người đó cần uống 3 cốc đồ uống I và 2 cốc đồ uống II để đạt được các mục tiêu đề ra.
---
*93*

CHƯƠNG III – HỆ THỨC LƯỢNG TRONG TAM GIÁC
## Bài 5

## GIÁ TRỊ LƯỢNG GIÁC CỦA MỘT GÓC TỪ 0° ĐẾN 180°

## 3.1. Đáp số:

a) $A = 0$.

b) $B = 0$.

c) Do $5^\circ = 90^\circ - 85^\circ$, $25^\circ = 90^\circ - 65^\circ$, nên theo Tính chất 4-a), ta có $\cos 5^\circ = \sin 85^\circ$, $\cos 25^\circ = \sin 65^\circ$.

Từ đó, theo tính chất 4-c), ta được
$$
C = (\sin^2 85^\circ + \cos^2 85^\circ) + (\sin^2 65^\circ + \cos^2 65^\circ) + \cos^2 45^\circ = 1 + 1 + \frac{1}{2} = \frac{5}{2}.
$$

d) Do $73^\circ + 107^\circ = 75^\circ + 105^\circ = 180^\circ$ nên theo hệ thức cơ bản, ta có:
$$
\frac{12}{1 + \tan^2 73^\circ} + 12 \sin^2 107^\circ = 12(\cos^2 73^\circ + \sin^2 73^\circ) = 12. \quad (1)
$$

$$
\tan 75^\circ \cdot \cot 105^\circ = \tan 75^\circ \cdot (-\cot 75^\circ) = -1. \quad (2)
$$

Do $40^\circ + 50^\circ = 90^\circ$ nên theo hệ thức cơ bản, ta có
$$
\tan 40^\circ \cdot \tan 50^\circ = \tan 40^\circ \cdot \cot 40^\circ = 1. \quad (3)
$$

$$
\text{Từ (1), (2) và (3) suy ra } D = 12 - 4 \cdot (-1) - 2 \cdot 1 \cdot \frac{1}{2} = 15.
$$

e) Do $148^\circ + 32^\circ = 108^\circ + 72^\circ = 180^\circ$ và $72^\circ + 18^\circ = 90^\circ$ nên
$$
\begin{aligned} E &= 4 \tan 32^\circ \cdot (-\cot 32^\circ) \cdot \cos 60^\circ + 5(-\cot 72^\circ)^2 \cdot \cos^2 18^\circ + 5 \cos^2 18^\circ \\ &= 4 \cdot (-1) \cdot \frac{1}{2} + 5 \cdot 1 = 3. \end{aligned}
$$

## 3.2. HD. Sử dụng hệ thức cơ bản, chú ý do $90^\circ < \alpha < 180^\circ$ nên

$$
\cos \alpha = -\sqrt{1 - \sin^2 \alpha} = -\frac{\sqrt{7}}{4}. \text{ Đáp số: } F = \frac{23}{16}.
$$

---
*94*

3.3. HD. Sử dụng hệ thức cơ bản, chú ý do $\tan \alpha > 0$ nên $\alpha$ là góc nhọn.
Đáp số: a) $G = \sqrt{5}$; b) $H = 5$.
3.4. Do $\tan \alpha = \sqrt{2} > 0$ nên $\alpha$ là góc nhọn và $\cos \alpha > 0$. Chia cả tử và mẫu của $K$ cho $\cos^3 \alpha \neq 0$, ta được
$$
\begin{aligned} K &= \frac{\tan^3 \alpha + \tan \alpha + 2\tan^2 \alpha - 4}{\tan \alpha \cdot (1 + \tan^2 \alpha) - (1 + \tan^2 \alpha)} \\ &= \frac{2\sqrt{2} + \sqrt{2} + 4 - 4}{\sqrt{2} \cdot 3 - 3} \\ &= \frac{3\sqrt{2}}{3(\sqrt{2} - 1)} = \sqrt{2}(\sqrt{2} + 1). \end{aligned}
$$

3.5. a) HD. Sử dụng hằng đẳng thức $(a + b)^2 = a^2 + b^2 + 2ab$ và hệ thức cơ bản.
b) HD. Sử dụng hằng đẳng thức $(a + b)^3 = a^3 + b^3 + 3ab(a + b)$ và hệ thức cơ bản.
c) Sử dụng hệ thức cơ bản $\sin^2 \alpha + \cos^2 \alpha = 1$, ta được
$$
\begin{aligned} & \sqrt{\sin^4 \alpha + 6\cos^2 \alpha + 3} + \sqrt{\cos^4 \alpha + 4\sin^2 \alpha} \\ &= \sqrt{(1 - \cos^2 \alpha)^2 + 6\cos^2 \alpha + 3} + \sqrt{(1 - \sin^2 \alpha)^2 + 4\sin^2 \alpha} \\ &= \sqrt{4 + 4\cos^2 \alpha + \cos^4 \alpha} + \sqrt{1 + 2\sin^2 \alpha + \sin^4 \alpha} \\ &= (2 + \cos^2 \alpha) + (1 + \sin^2 \alpha) = 4. \end{aligned}
$$

3.6. a) Ngày 10/10 là ngày thứ 283 của năm không nhuận. Do đó, góc nghiêng của mặt Trời vào ngày này tại vĩ độ $\phi = 20^\circ$ bằng
$$
\begin{aligned} \alpha &= 90^\circ - 20^\circ - \left| \cos \left( \left( \frac{2(283 + 10)}{365} - 1 \right) \cdot 180^\circ \right) \right| \cdot 23,5^\circ \\ &= 70^\circ - \left| \cos \frac{221}{365} \cdot 180^\circ \right| \cdot 23,5^\circ \approx 62,35^\circ. \end{aligned}
$$

b) Chú ý. Vĩ độ của nơi có góc nghiêng mặt Trời $\alpha$ vào ngày thứ $N$ trong năm bằng
$$
\phi = 90^\circ - \alpha - \left| \cos \left( \frac{2(N + 10)}{365} - 1 \right) \cdot 180^\circ \right| \cdot 23,5^\circ.
$$

---
*95*

Bài 6
HỆ THỨC LƯỢNG TRONG TAM GIÁC
3.7. a) Áp dụng định lí sin, tính được $b = 6\sqrt{2}(\sqrt{3} + 1)$, $a = 12\sqrt{2}$.
b) Đáp số: $R = 12$.
c) Đáp số: $S = \frac{1}{2}bc \sin A = 36(\sqrt{3} + 1)$.
d) Đáp số: $h_a = 3\sqrt{2}(\sqrt{3} + 1)$, $h_b = 6\sqrt{2}$, $h_c = 6(\sqrt{3} + 1)$.
3.8. a) Đáp số: $\cos A = -\frac{5}{9}$.
b) Có thể tính diện tích theo công thức Heron hoặc công thức $S = \frac{1}{2}bc \sin A$.
Đáp số: $S = 10\sqrt{14}$.
c) Đáp số: $h_c = \frac{4\sqrt{14}}{3}$.
d) Sử dụng công thức $S = p \cdot r$. Đáp số: $r = \frac{\sqrt{14}}{2}$.
3.9. a) Theo định lí côsin, $c^2 = a^2 + b^2 - 2ab \cos C = 16 + 25 - 2 \cdot 4 \cdot 5 \cdot \frac{1}{2} = 21$.
Suy ra $c = \sqrt{21}$.
Áp dụng định lí sin, ta được $\sin A = \frac{a}{c} \cdot \sin C = \frac{4}{\sqrt{21}} \cdot \frac{\sqrt{3}}{2} = \frac{2}{\sqrt{7}}$.
Suy ra $\hat{A} \approx 49^\circ 6' 24''$.
Cũng vậy, tính được $\sin B = \frac{b}{c} \cdot \sin C = \frac{5}{\sqrt{21}} \cdot \frac{\sqrt{3}}{2} = \frac{5}{2\sqrt{7}}$.
Suy ra $\hat{B} \approx 70^\circ 53' 36''$.
b) Đáp số: $S = 5\sqrt{3}$.
c) Áp dụng công thức tính độ dài đường trung tuyến (Ví dụ 3).
Đáp số: $m_a = \sqrt{19}$.
3.10. a) Từ giả thiết suy ra $\widehat{ABC} = (90^\circ - 24^\circ) + (90^\circ - 36^\circ) = 120^\circ$ (H.3.7).
Áp dụng định lí côsin cho tam giác $ABC$ ta được
---
*96*

$$
\begin{aligned} AC^2 &= AB^2 + BC^2 - 2 \cdot AB \cdot BC \cdot \cos \widehat{ABC} \\ &= 2500 + 16900 - 2 \cdot 50 \cdot 130 \cdot \left(-\frac{1}{2}\right) = 25900. \end{aligned}
$$

Suy ra $AC = 10\sqrt{259} \approx 161$ (km).
> *Hình 3.7*

b) Áp dụng định lí sin cho tam giác $ABC$ ta được $\sin \widehat{CAB} = \frac{BC}{AC} \cdot \sin \widehat{ABC} \approx 0,6993$.
Suy ra $\widehat{CAB} \approx 44^\circ$ và do đó $AC$ chếnh về hướng Tây một góc $44^\circ - 24^\circ = 20^\circ$ so với phương bắc.
Vậy hướng từ $A$ tới $C$ là $N20^\circ W$.
3.11. Coi điểm xuất phát là $A$, điểm tàu chuyển hướng là $B$ và đích đến là $C$ (H.3.8). Theo giả thiết
$$
\widehat{ABC} = 180^\circ - (10^\circ + 20^\circ) = 150^\circ.
$$

> *Hình 3.8*

---
*97*

Do tàu chạy từ $A$ tới $B$ với vận tốc 20 km/h trong 30 phút, nên
$$
AB = 20 \cdot \frac{30}{60} = 10 \text{ (km)}.
$$

Do tàu chạy từ $B$ đến $C$ với vận tốc 20 km/h trong 36 phút, nên
$$
BC = 20 \cdot \frac{36}{60} = 12 \text{ (km)}.
$$

Áp dụng định lí côsin cho tam giác $ABC$ ta được
$$
AC^2 = AB^2 + BC^2 - 2 \cdot AB \cdot BC \cdot \cos \widehat{ABC} = 10^2 + 12^2 - 2 \cdot 10 \cdot 12 \cdot \left(-\frac{\sqrt{3}}{2}\right) \approx 452.
$$

$$
\text{Suy ra } AC \approx \sqrt{452} \approx 21 \text{ (km).}
$$

3.12. Áp dụng định lí sin cho tam giác $ABC$ (H.3.9).
Đáp số: Chiều cao của cây là $h \approx 20,23$ (m).
> *Hình 3.9*

3.13. a) Từ định lí côsin và công thức tính diện tích của tam giác, suy ra
$$
\cot A = \frac{\cos A}{\sin A} = \frac{b^2 + c^2 - a^2}{2bc \sin A} = \frac{b^2 + c^2 - a^2}{4S}.
$$

$$
\text{Tương tự cũng có } \cot B = \frac{c^2 + a^2 - b^2}{4S}, \cot C = \frac{a^2 + b^2 - c^2}{4S}.
$$

$$
\text{Từ đó } \cot A + \cot B + \cot C = \frac{a^2 + b^2 + c^2}{4S}.
$$

b) HD. Áp dụng công thức tính độ dài đường trung tuyến.
3.14. a) Gọi $M, N$ theo thứ tự là trung điểm của các cạnh $BC, CA$; gọi $G$ là trọng tâm của tam giác $ABC$ (H.3.10). Khi đó $AG = \frac{2}{3}AM, BG = \frac{2}{3}BN$. Từ đó, theo định lí Pythagore ta có
$$
\begin{aligned} c^2 &= AB^2 = AG^2 + BG^2 = \frac{4}{9}\left(\frac{b^2 + c^2}{2} - \frac{a^2}{4}\right) + \frac{4}{9}\left(\frac{c^2 + a^2}{2} - \frac{b^2}{4}\right) \\ &= \frac{4}{9}\left(c^2 + \frac{a^2 + b^2}{4}\right). \end{aligned}
$$

$$
\text{Suy ra } 5c^2 = a^2 + b^2.
$$

---
*98*

b) Do $a^2 + b^2 = 5c^2$ nên $\cot C = \frac{a^2 + b^2 - c^2}{4S} = \frac{c^2}{S}$. Mà
$$
2(\cot A + \cot B) = 2\left(\frac{b^2 + c^2 - a^2}{4S} + \frac{c^2 + a^2 - b^2}{4S}\right) = \frac{c^2}{S}.
$$

Suy ra $\cot C = 2(\cot A + \cot B)$.
> *Hình 3.10*

3.15. HD. Áp dụng định lí sin, ta có $a : b : c = 1 : 2 : \sqrt{3}$.
Đáp số: $\hat{A} = 30^\circ, \hat{B} = 90^\circ, \hat{C} = 60^\circ$.
3.16. Từ định lí sin và công thức tính diện tích, suy ra diện tích của tam giác bằng
$$
S = \frac{abc}{4R} = \frac{(2R\sin A)(2R\sin B)(2R\sin C)}{4R} = 2R^2 \sin A \sin B \sin C.
$$

Từ đó, do $S = 2R^2 \sin A \sin B$, suy ra $\sin C = 1$ và do đó $\hat{C} = 90^\circ$.
Suy ra điều phải chứng minh.
## BÀI TẬP CUỐI CHƯƠNG III

## A - Trắc nghiệm

<table><tr><td>3.17. A</td><td>3.23. B</td><td>3.29. A</td><td>3.35. A</td></tr><tr><td>3.18. C</td><td>3.24. A</td><td>3.30. A</td><td>3.36. C</td></tr><tr><td>3.19. A</td><td>3.25. B</td><td>3.31. B</td><td>3.37. B</td></tr><tr><td>3.20. B</td><td>3.26. D</td><td>3.32. B</td><td></td></tr><tr><td>3.21. A</td><td>3.27. A</td><td>3.33. A</td><td></td></tr><tr><td>3.22. D</td><td>3.28. C</td><td>3.34. C</td><td></td></tr></table>
## B - Tự luận

3.38. a) $\cos \alpha = -\frac{2\sqrt{2}}{3}, \tan \alpha = -\frac{1}{2\sqrt{2}}, \cot \alpha = -2\sqrt{2}$.
b) $A = \frac{2\sqrt{2}-1}{3}; B = -3$.
---
*99*

3.39. Do $\sin 15^\circ = \frac{\sqrt{6} - \sqrt{2}}{4}$, suy ra $\cos 15^\circ = \sqrt{1 - \sin^2 15^\circ} = \frac{\sqrt{6} + \sqrt{2}}{4}$.
$$
\text{Do đó } \tan 15^\circ = \frac{\sin 15^\circ}{\cos 15^\circ} = 2 - \sqrt{3}.
$$

$$
\text{a) } \sin 75^\circ = \sin(90^\circ - 15^\circ) = \cos 15^\circ = \frac{\sqrt{6} + \sqrt{2}}{4}.
$$

$$
\begin{aligned} \cos 105^\circ &= \cos(180^\circ - 75^\circ) = -\cos 75^\circ = -\cos(90^\circ - 15^\circ) \\ &= -\sin 15^\circ = -\frac{\sqrt{6} - \sqrt{2}}{4} = \frac{\sqrt{2} - \sqrt{6}}{4}. \end{aligned}
$$

$$
\tan 165^\circ = \tan(180^\circ - 15^\circ) = -\tan 15^\circ = -2 + \sqrt{3}.
$$

$$
\text{b) Đáp số: } A = -1.
$$

3.40. Đáp số: $\widehat{CAB} = 90^\circ$, $\widehat{BCA} = 30^\circ$ và $CA = \sqrt{3}$.
3.41. a) HD. Áp dụng định lí côsin.
$$
\text{Đáp số: } b = \sqrt{7}, \hat{A} \approx 41^\circ, \hat{C} \approx 19^\circ.
$$

$$
\text{b) Đáp số: } S = \frac{\sqrt{3}}{2}.
$$

$$
\text{c) } h_b = \frac{2S}{b} = \frac{\sqrt{21}}{7}.
$$

3.42. a) HD. Áp dụng định lí côsin.
$$
\text{Đáp số: } \hat{C} = 120^\circ, \hat{A} \approx 22^\circ, \hat{B} \approx 38^\circ.
$$

b) Áp dụng định lí sin, ta được bán kính đường tròn ngoại tiếp của tam giác là
$$
R = \frac{c}{2\sin C} = \frac{7}{\sqrt{3}}.
$$

Do $a = 3, b = 5$ và $\hat{C} = 120^\circ$ nên diện tích của tam giác là
$$
S = \frac{1}{2}ab\sin C = \frac{15\sqrt{3}}{4}.
$$

Từ đó, bán kính đường tròn nội tiếp của tam giác là
$$
r = \frac{2S}{a + b + c} = \frac{\sqrt{3}}{2}.
$$

3.43. Đáp số: $a = \sqrt{3}, h_a = \frac{\sqrt{3} - 1}{2}$.
---
*100*

3.44. a) HD. Áp dụng định lí côsin.
Đáp số: $b = 7, \hat{C} \approx 38^\circ, \hat{A} \approx 82^\circ$.
b) Đáp số: $h_b = \frac{20\sqrt{3}}{7}$.

c) Đáp số: $m_a = \sqrt{21}$.

3.45. a) Đáp số: $\hat{A} = 135^\circ, a = 2\sqrt{2}, b = \sqrt{6} - \sqrt{2}$.
b) Đáp số: $S = \sqrt{3} - 1, R = 2$.

c) Do $CD$ là phân giác của $\widehat{BCA}$ nên $\widehat{BCD} = \widehat{DCA} = 15^\circ = \widehat{CBD}$. Suy ra tam giác $DBC$ cân tại $D$. Từ đó, nếu gọi $I$ là trung điểm của $BC$ thì $IC = IB = \sqrt{2}$ và $DI \perp BC$ (H.3.11).
> *Hình 3.11*

Từ đó $CD = \frac{CI}{\cos \angle ICD} = 2(\sqrt{3} - 1)$.

3.46. a) Do ban đâu tàu chạy theo hướng đông từ $A$ tới $B$, rồi chuyển sang $E30^\circ S$ chạy tới $C$, nên $\widehat{ABC} = 180^\circ - 30^\circ = 150^\circ$ (H.3.12).
> *Hình 3.12*

Áp dụng định lí côsin ta được $AC^2 = AB^2 + BC^2 - 2 \cdot AB \cdot BC \cdot \cos \widehat{ABC} \approx 1144,6$ và do đó $AC \approx 34$ km.
b) Áp dụng định lí sin cho tam giác $ABC$ ta được
$$
\sin \widehat{CAB} = \frac{\sin \widehat{ABC}}{AC} \cdot BC \approx 0,2941.
$$

Suy ra $\widehat{CAB} \approx 17^\circ$. vậy từ $A$ tới $C$ là hướng $E17^\circ S$.
---
*101*

3.47. Coi người quan sát từ điểm A cách gốc cây B một khoảng bằng 30 m, nhìn ngọn cây C dưới góc 45° (H.3.13).
> *Hình 3.13*

Do sùờn đồi có độ dốc 12%, nên sùờn đồi tạo với phương nằm ngang một góc $\widehat{BAH} \approx 7^\circ$.
Từ đó $\widehat{BAC} = \widehat{HAC} - \widehat{HAB} \approx 38^\circ$ và $\widehat{BCA} = 45^\circ$.
Áp dụng định lí sin cho tam giác $ABC$, ta được
$$
BC = \frac{AB}{\sin \widehat{BCA}} \cdot \sin \widehat{BAC} \approx 26(\text{m}).
$$

---
*102*

CHƯƠNG IV - VECTƠ
## Bài 7 CÁC KHÁI NIỆM MỞ ĐẦU

- 4.1. Do $M$ là trung điểm của $BC$ và $G$ là trọng tâm của tam giác, nên $A, G, M$ thẳng hàng theo thứ tự đó và $AG = \frac{2}{3}AM$ (H.4.17).
Suy ra hai vecto $\overrightarrow{GA}, \overrightarrow{GM}$ contragradially và $|\overrightarrow{GA}| = 2|\overrightarrow{GM}|$. Do đó $|\overrightarrow{AM}| = 3|\overrightarrow{GM}|$.
Từ đó, các khẳng định $a, c, d$ là các khẳng định đúng; khẳng định $b$ là khẳng định sai.
> *Hình 4.17*

- 4.2. Có, đó là vecto $\vec{0}$.
- 4.3. Với hai vecto khác vecto $\vec{0}$, cùng phương thì hoặc chúng cùng hướng, hoặc chúng contragradially. Từ đó, nếu $\vec{a}$ contragradially với $\vec{b}$ và $\vec{a}$ contragradially với $\vec{c}$ thì hai vecto $\vec{b}$ và $\vec{c}$ cùng hướng.
- 4.4. Do $ABCDEF$ là lục giác đều tâm $O$ (H.4.18), nên:
- Các gặp cạnh đối diện $AB$ và $ED$, $BC$ và $EF$, $CD$ và $FA$ song song và bằng nhau;
- Ba đường chéo chính $AD, BE, CF$ đồng quy tại trung điểm của mỗi đường;
- Mối đường chéo chính song song với một gặp cạnh có đâu mút không thuộc đường chéo ấy.
Suy ra:
a) Các vecto khác $\vec{0}$, cùng phương với $\overrightarrow{OA}$ là: $\overrightarrow{OA}, \overrightarrow{AO}, \overrightarrow{OD}, \overrightarrow{DO}, \overrightarrow{BC}, \overrightarrow{CB}, \overrightarrow{EF}, \overrightarrow{FE}, \overrightarrow{AD}, \overrightarrow{DA}$.
b) Các vecto bằng vecto $\overrightarrow{AB}$ là: $\overrightarrow{AB}, \overrightarrow{FO}, \overrightarrow{OC}, \overrightarrow{ED}$.
> *Hình 4.18*

- 4.5. a) Do $AA'$ là đường kính của $(O)$, nên $\widehat{ABA'} = \widehat{ACA'} = 90^\circ$ (H.4.19).
Suy ra $A'C \perp AC$ (1)
và $A'B \perp AB$. (2)
---
*103*

Do $H$ là trực tâm của tam giác $ABC$ nên
$$
BH \perp AC \quad (3)
$$

$$
\text{và } CH \perp AB. \quad (4)
$$

Từ (1), (2), (3) và (4) suy ra tứ giác $BHCA'$ là hình bình hành.
$$
\text{Do đó } \overrightarrow{BH} = \overrightarrow{A'C}.
$$

b) Do $AA'$ là đường kính của $(O)$, nên $O$ là trung điểm của $AA'$ (H.4.20). (5)
Do $BHCA'$ là hình bình hành, nên trung điểm $M$ của $BC$ cũng là trung điểm của $HA'$. (6)
Từ (5) và (6) suy ra $OM$ là đường trung bình của tam giác $AHA'$.
$$
\text{Do đó } OM \parallel AH \text{ và } OM = \frac{1}{2} AH.
$$

Suy ra hai vecto $\overrightarrow{AH}$ và $\overrightarrow{OM}$ cùng hướng và $|\overrightarrow{AH}| = 2|\overrightarrow{OM}|$.
> *Hình 4.19*

> *Hình 4.20*

- 4.6. Ta sử dụng vecto $\vec{v}$: $|\vec{v}| = 20$ để biểu thị cho vận tốc của tàu, vecto $\overrightarrow{AB}$ để biểu thị cho quăng đường và hướng chuyển động của tàu từ $A$ tới $B$ (H.4.21). Do tàu chuyển động đều từ $A$, với vận tốc 20 km/h, trong 2 giờ tới $B$, nên $AB = |\overrightarrow{AB}| = 2|\vec{v}| = 40$ (km).
Vậy $A$ cách $B$ 40 km.
> *Hình 4.21*

Do $B$ ở về hướng $N20^\circ E$ so với $A$, nên $A$ ở về hướng $S20^\circ W$ so với $B$.
---
*104*

Bài 8
TỔNG VÀ HIỆU CỦA HAI VECTƠ
- 4.7. Từ một điểm O bất kí, ta vẽ $\overrightarrow{OA} = \vec{a}$ rồi vẽ $\overrightarrow{AB} = \vec{b}$. Khi đó $\overrightarrow{OB} = \vec{a} + \vec{b}$ (H.4.22).
Vì $\vec{a}, \vec{b}$ không cùng phương nên O, A, B không thẳng hàng. Khi đó, trong tam giác OAB, ta có $OA - AB < OB < OA + AB$ hay là $|\vec{a}| - |\vec{b}| < |\vec{a} + \vec{b}| < |\vec{a}| + |\vec{b}|$.
> *Hình 4.22*

- 4.8. (H.4.23) a) HD. Chứng minh hai tam giác BOM và DON bằng nhau.
b) Do O là trung điểm của BD và MN nên BMDN là một hình bình hành.
$$
\text{Suy ra } \overrightarrow{BM} + \overrightarrow{DN} = \vec{0}. \quad (1)
$$

Do G là trọng tâm tam giác BCD
$$
\text{nên } \overrightarrow{GB} + \overrightarrow{GC} + \overrightarrow{GD} = \vec{0}. \quad (2)
$$

> *Hình 4.23*

Theo quy tắc ba điểm, ta có $\overrightarrow{GM} = \overrightarrow{GB} + \overrightarrow{BM}$ và $\overrightarrow{GN} = \overrightarrow{GD} + \overrightarrow{DN}$. Từ đó và (1), (2) suy ra
$$
\begin{aligned} \overrightarrow{GC} + \overrightarrow{GM} + \overrightarrow{GN} &= \overrightarrow{GC} + (\overrightarrow{GB} + \overrightarrow{BM}) + (\overrightarrow{GD} + \overrightarrow{DN}) \\ &= (\overrightarrow{GB} + \overrightarrow{GC} + \overrightarrow{GD}) + (\overrightarrow{BM} + \overrightarrow{DN}) = \vec{0}. \end{aligned}
$$

Suy ra G là trọng tâm tam giác MNC.
- 4.9. a) Theo tính chất kết hợp của phép cộng vecto, ta có
$$
\begin{aligned} \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{DA} &= (\overrightarrow{AB} + \overrightarrow{BC}) + \overrightarrow{CD} + \overrightarrow{DA} \\ &= \overrightarrow{AC} + \overrightarrow{CD} + \overrightarrow{DA} = (\overrightarrow{AC} + \overrightarrow{CD}) + \overrightarrow{DA} \\ &= \overrightarrow{AD} + \overrightarrow{DA} = \overrightarrow{AA} = \vec{0}. \end{aligned}
$$

b) Do $\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{DA} = \vec{0}$ nên $(\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{DA}) + \overrightarrow{AD} = \overrightarrow{AD}$.
Do tính kết hợp của phép cộng, ta được $\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \overrightarrow{AD}$. (1)
$$
\text{Từ đó } (\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD}) + \overrightarrow{CB} = \overrightarrow{AD} + \overrightarrow{CB}.
$$

Do tính kết hợp, giao hoán của phép cộng vecto, tính chất của vecto $\vec{0}$, nên
$$
\overrightarrow{AD} + \overrightarrow{CB} = \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{CB} = \overrightarrow{AB} + \overrightarrow{CD} + (\overrightarrow{BC} + \overrightarrow{CB}) = \overrightarrow{AB} + \overrightarrow{CD}.
$$

- 4.10. a) Do D là trung điểm của BC, E là trung điểm của CA, F là trung điểm của AB nên $\overrightarrow{AF} = \overrightarrow{FB}$, $\overrightarrow{BD} = \overrightarrow{DC}$, $\overrightarrow{CE} = \overrightarrow{DF}$.
---
*105*

Do $\overline{CE} = \overline{DF}$ nên tứ giác $CEFD$ là hình bình hành.
$$
\text{Từ đó } -\overline{BD} + \overline{CE} = \overline{CD} + \overline{CE} = \overline{CF}.
$$

$$
\text{Suy ra } \overline{AF} - \overline{BD} + \overline{CE} = \overline{FB} + \overline{CF} = \overline{CF} + \overline{FB} = \overline{CB}.
$$

b) Giả sử tìm được điểm $M$ thoả mãn $\overline{AF} - \overline{BD} + \overline{CE} = \overline{MA}$. Khi đó, theo kết quả câu a, ta được $\overline{CB} = \overline{MA}$. Suy ra tứ giác $ABCM$ là hình bình hành. Và do đó điểm $M$ cần tìm đối xứng với $B$ qua $E$.
c) Do $ABCM$ là một hình bình hành, nên $\overline{MC} = \overline{AB}$.
- 4.11. Ta sử dụng các vecto $\overline{AB}$, $\overline{AC}$, $\overline{AD}$ lần lượt biểu thị cho các lực $\overline{F_1}$, $\overline{F_2}$, $\overline{F_3}$ và vecto $\overline{AE}$ biểu thị cho hợp lực $\overline{F}$ của $\overline{F_1}$, $\overline{F_2}$ (H.4.24). Khi đó, do $\widehat{BAC} = 90^\circ$, nên tứ giác $ABEC$ là hình chữ nhật. Từ đó, do $AB = 30$ (N), $AC = 40$ (N), suy ra
$$
|\overline{F}| = AE = \sqrt{30^2 + 40^2} = 50 \text{ (N).}
$$

Do vật ở vị trí cân bằng, nên hai lực $\overline{F}$ và $\overline{F_3}$ có cùng cường độ và ngược hướng, tức là các vecto $\overline{AE}$ và $\overline{AD}$ là các vecto có cùng độ dài và ngược hướng. Byi vậy, cường độ của lực $\overline{F_3}$ bằng $|\overline{F_3}| = |\overline{F}| = AE = 50$ (N).
> *Hình 4.24*

- 4.12. Ta sử dụng các vecto $\overline{AB}$, $\overline{AC}$, $\overline{AD}$ lần lượt biểu thị cho các lực $\overline{F_1}$, $\overline{F_2}$, $\overline{F_3}$ và vecto $\overline{AE}$ để biểu thị cho hợp lực $\overline{F}$ của hai lực $\overline{F_1}$, $\overline{F_2}$ (H.4.25). Khi đó, tứ giác $BACE$ là một hình bình hành. Từ đó, do $AB = AC = 2\sqrt{3}$ và $\widehat{BAC} = 60^\circ$ nên $BACE$ là một hình thoi và tam giác $ABC$ là một tam giác đều.
$$
\text{Do đó } AE = 2 \cdot \frac{AB\sqrt{3}}{2} = 6.
$$

> *Hình 4.25*

---
*106*

Do $A$ ở vị trí cân bằng nên hai lực $\overrightarrow{F}$ và $\overrightarrow{F_3}$ có cùng cường độ và ngược hướng, tức là các vecto $\overrightarrow{AD}$ và $\overrightarrow{AE}$ đối nhau. Byi vậy, cường độ của lực $\overrightarrow{F_3}$ bằng $|\overrightarrow{F_3}| = |\overrightarrow{F}| = AE = 6$ (N).
## Bài 9 TÍCH CỦA MỘT VECTƠ VỚI MỘT SỐ

- 4.13. Do $D, E$ theo thứ tự là trung điểm của $BC, CA$ (H.4.26), nên
$$
\overrightarrow{DE} = -\frac{1}{2}\overrightarrow{AB} \quad (1)
$$

$$
\overrightarrow{BC} = 2\overrightarrow{BD} = 2\overrightarrow{DC}. \quad (2)
$$

Theo quy tắc ba điểm, ta có:
$$
\overrightarrow{AB} = \overrightarrow{AD} + \overrightarrow{DE} + \overrightarrow{EB} \quad (3)
$$

$$
\overrightarrow{BC} = 2\overrightarrow{BD} = 2\overrightarrow{AD} - 2\overrightarrow{AB} \quad (4)
$$

$$
\overrightarrow{CA} = \overrightarrow{DA} - \overrightarrow{DC} = -\overrightarrow{AD} - \frac{1}{2}\overrightarrow{BC}. \quad (5)
$$

$$
\text{Từ (1) và (3) suy ra } \overrightarrow{AB} = \overrightarrow{AD} - \frac{1}{2}\overrightarrow{AB} - \overrightarrow{BE} \Rightarrow \overrightarrow{AB} = \frac{2}{3}\overrightarrow{AD} - \frac{2}{3}\overrightarrow{BE}.
$$

$$
\text{Từ (3) và (4) suy ra } \overrightarrow{BC} = 2\overrightarrow{AD} - 2\left(\frac{2}{3}\overrightarrow{AD} - \frac{2}{3}\overrightarrow{BE}\right) = \frac{2}{3}\overrightarrow{AD} + \frac{4}{3}\overrightarrow{BE}.
$$

$$
\text{Từ (4) và (5) suy ra } \overrightarrow{CA} = -\overrightarrow{AD} - \left(\frac{1}{3}\overrightarrow{AD} + \frac{2}{3}\overrightarrow{BE}\right) = -\frac{4}{3}\overrightarrow{AD} - \frac{2}{3}\overrightarrow{BE}.
$$

> *Hình 4.26*

- 4.14. a) Theo quy tắc hình bình hành, $\overrightarrow{OA} + \overrightarrow{OB} = \overrightarrow{OC}$ với $C$ là định thứ tư của hình bình hành $OACB$ dụng trên hai cạnh $OA, OB$ (H.4.27a).
Do tam giác $OAB$ vuông cân tại $O$, nên $OACB$ là hình vuông. Khi đó
$$
|\overrightarrow{OC}| = OC = \sqrt{OA^2 + OB^2} = a\sqrt{2}.
$$

b) Theo quy tắc ba điểm, $\overrightarrow{OA} - \overrightarrow{OB} = \overrightarrow{BA}$.
Từ đó, do tam giác $OAB$ vuông cân tại $O$, nên
$$
|\overrightarrow{BA}| = AB = a\sqrt{2}.
$$

> *Hình 4.27a*

---
*107*

c) Lấy điểm $D$ đối xứng với $O$ qua $B$ (H.4.27b). Khi đó $\overline{OD} = 2\overline{OB}$. Theo quy tắc hình bình hành, ta có $\overline{OA} + 2\overline{OB} = \overline{OA} + \overline{OD} = \overline{OE}$ với $E$ là đỉnh thứ tư của hình bình hành $OAED$ dựng trên hai cạnh $OA$, $OD$. Do tam giác $OAB$ vuông cân tại $O$ nên $OAED$ là hình chữ nhật, với $OA = a$, $OD = 2a$.
$$
\text{Suy ra } |\overline{OE}| = OE = \sqrt{OA^2 + OD^2} = a\sqrt{5}.
$$

> *Hình 4.27b*

d) Lấy $F$ đối xứng $B$ qua $D$ và lấy $G$ đối xứng với $O$ qua $A$ (H.4.28). Khi đó $\overline{OG} = 2\overline{OA}$, $\overline{OF} = 3\overline{OB}$. Suy ra
$$
2\overline{OA} - 3\overline{OB} = \overline{OG} - \overline{OF} = \overline{FG}. \quad (1)
$$

Do cách dựng các điểm $F, G$, tam giác $OFG$ vuông tại $O$, $\overline{OG} = 2\overline{OA} = 2a$, $\overline{OF} = 3\overline{OB} = 3a$.
Từ đó và (1) suy ra
$$
\begin{aligned} |2\overline{OA} - 3\overline{OB}| &= |\overline{FG}| = FG \\ &= \sqrt{OF^2 + OG^2} = a\sqrt{13}. \end{aligned}
$$

> *Hình 4.28*

4.15. a) Do $H$ là trực tâm của tam giác $ABC$, nên $\overline{BH} \perp \overline{CA}$, $\overline{CH} \perp \overline{AB}$. (1)
Kẻ đường kính $AA'$ của đường tròn ngoại tiếp ($O$). Khi đó $O$ là trung điểm của $AA'$ (H.4.29). Hot nữa $\overline{A'CA} = 90^\circ = \overline{A'BA}$, do đó $\overline{A'C} \perp \overline{CA}$, $\overline{A'B} \perp \overline{AB}$. Từ đó và (1) suy ra $\overline{A'C} \parallel \overline{BH}$, $\overline{A'B} \parallel \overline{CH}$ và do đó tứ giác $\overline{BHCA'}$ là hình bình hành. Mà $M$ là trung điểm của $BC$, suy ra $M$ cũng là trung điểm của $HA'$.
Trong tam giác $AHA'$ có $O$ là trung điểm của $AA'$, $M$ là trung điểm của $A'H$, suy ra $\overline{OM}$ là đường trung bình. Từ đó $\overline{AH} \parallel \overline{OM}$ và $\overline{AH} = 2\overline{OM}$. Suy ra $\overline{AH} = 2\overline{OM}$.
b) Do $M$ là trung điểm của $BC$ nên
$$
\overline{OB} + \overline{OC} = 2\overline{OM} = \overline{AH}.
$$

$$
\text{Suy ra } \overline{OA} + \overline{OB} + \overline{OC} = \overline{OA} + \overline{AH} = \overline{OH}. \quad (1)
$$

> *Hình 4.29*

---
*108*

c) Gọi G là trọng tâm $\triangle ABC$ nên ta có $\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} = 3\overrightarrow{OG}$. Từ đó và (1) suy ra $\overrightarrow{OH} = 3\overrightarrow{OG}$. By vậy hai vecto $\overrightarrow{OH}$ và $\overrightarrow{OG}$ cùng phương hay $O, G, H$ cùng thuộc một đường thẳng.
4.16. Do $I$ là trung điểm của $MN$ nên ta có $\overrightarrow{IM} + \overrightarrow{IN} = \vec{0}$. (1)
Do $M$ là trung điểm của $AB$ nên $\overrightarrow{IA} + \overrightarrow{IB} = 2\overrightarrow{IM}$. (2)
Do $N$ là trung điểm của $CD$ nên $\overrightarrow{IC} + \overrightarrow{ID} = 2\overrightarrow{IN}$. (3)
Từ (2), (3), theo quy tắc ba điểm, ta có
$$
\begin{aligned} \overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} + \overrightarrow{OD} &= (\overrightarrow{OI} + \overrightarrow{IA}) + (\overrightarrow{OI} + \overrightarrow{IB}) + (\overrightarrow{OI} + \overrightarrow{IC}) + (\overrightarrow{OI} + \overrightarrow{ID}) \\ &= 4\overrightarrow{OI} + (\overrightarrow{IA} + \overrightarrow{IB}) + (\overrightarrow{IC} + \overrightarrow{ID}) \\ &= 4\overrightarrow{OI} + 2\overrightarrow{IM} + 2\overrightarrow{IN}. \end{aligned}
$$

Từ đó và (1) suy ra $\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} + \overrightarrow{OD} = 4\overrightarrow{OI}$.
4.17. Do $M$ là trung điểm của $AB$, $N$ là trung điểm của $BC$ nên $MN$ là đường trung bình của tam giác $ABC$ (H.4.30).
Do đó $\overrightarrow{MN} = \frac{1}{2}\overrightarrow{AC}$. (1)
Tương tự cũng có $\overrightarrow{PQ} = \frac{1}{2}\overrightarrow{CE}$. (2)
và $\overrightarrow{RS} = \frac{1}{2}\overrightarrow{EA}$. (3)
> *Hình 4.30*

Theo quy tắc ba điểm và tính chất kết hợp của phép cộng vecto, ta có $\overrightarrow{AC} + \overrightarrow{CE} + \overrightarrow{EA} = \overrightarrow{AE} + \overrightarrow{EA} = \vec{0}$.
Từ đó và từ (1), (2), (3), suy ra $\overrightarrow{MN} + \overrightarrow{PQ} + \overrightarrow{RS} = \frac{1}{2}(\overrightarrow{AC} + \overrightarrow{CE} + \overrightarrow{EA}) = \vec{0}$.
Do đó, theo kết quả của Ví dụ 3 thì hai tam giác $MPR$ và $NQS$ có cùng trọng tâm.
4.18. Đường thẳng đi qua $M$ và song song với $BC$ cắt $AB, AC$ tại $L, I$; đường thẳng đi qua $M$ song song với $CA$ cắt $BC, AB$ tại $H, K$; đường thẳng đi qua $M$ song song với $AB$ cắt $CA, BC$ tại $J, G$ (H.4.31).
Do tam giác $ABC$ đều và $MG \parallel AB, MH \parallel AC$ nên tam giác $MGH$ cũng là một tam giác đều. Từ đó, do $MD \perp GH$ nên $D$ là trung điểm của $GH$.
> *Hình 4.31*

---
*109*

Lấy điểm $L$ thuộc đoạn $IJ$ sao cho $LI = 2LJ$. Khi đó, theo kết quả Ví dụ 2, ta được $\overline{LI} + 2\overline{LJ} = \vec{0}$. Suy ra $\overline{KI} + 2\overline{KJ} = 3\overline{KL}$. Từ đó và (1) suy ra $\overline{KA} + 2\overline{KB} + 3\overline{KC} = \vec{0} \Leftrightarrow 2(\overline{KI} + 2\overline{KJ}) = \vec{0} \Leftrightarrow 6\overline{KL} = \vec{0}$, điều này tương đương với $K \equiv L$.
b) Với mỗi điểm $M$ ta có $\overline{MB} - \overline{MC} = \overline{CB}$. (2)
Theo kết quả phần a), $\overline{MA} + 2\overline{MB} + 3\overline{MC} = 6\overline{ML}$. (3)
Từ (2) và (3) suy ra
$$
|\overline{MA} + 2\overline{MB} + 3\overline{MC}| = |\overline{MB} - \overline{MC}| \Leftrightarrow 6|\overline{ML}| = |\overline{CB}| \Leftrightarrow LM = \frac{BC}{6}.
$$

Từ đó suy ra tập hợp tất cả các điểm $M$ cần tìm là đường tròn tâm $L$, bán kính bằng $\frac{BC}{6}$.
4.21. Lực đẩy Archimedes $\overrightarrow{F_A}$ và trọng lực $\overrightarrow{P}$ đều tác động lên vật theo phương thẳng đứng, hai lực này ngược hướng. Do ở trạng thái cân bằng vật nổi (chìm một nữa), nên hai lực này có cường độ bằng nhau.
Gọi $d, d'$ tương ứng là trọng lượng riêng của vật và trọng lượng riêng của chất lỏng; gọi $V$ là thể tích của vật. Khi đó trọng lượng của vật bằng $P = |\overrightarrow{P}| = dV$. (1)
Lực đẩy Archimedes tác động lên vật có cường độ bằng $F_A = |\overrightarrow{F_A}| = d' \cdot \frac{V}{2}$. (2)
Từ (1) và (2), để ý rằng $P = F_A$, suy ra $\frac{d}{d'} = 2$.
##�Bài 10 VECTO TRONG MẠT PHỂNG TOẠ ĐỘ

4.22. Do $M$ là trung điểm của $BC$, $N$ là trung điểm của $CA$, $P$ là trung điểm của $AB$, nên $MN, NP, PM$ là các đường trung bình của tam giác $ABC$ và do đó $MN \parallel AB, NP \parallel BC, PM \parallel CA$ (H.4.33).
Do $MN \parallel AB$ và $MP \parallel AC$ nên thứ giác $APMN$ là hình bình hành, và do đó $\overline{OA} = \overline{ON} + \overline{OP} - \overline{OM}$.
Từ đó suy ra $\overline{OA} = (3; 5)$, do đó $A$ có toạ độ là $(3; 5)$. Bằng lập luận tương tự, tìm được $B(1; 1)$ và $C(7; -1)$.
> *Hình 4.33*

---
*111*

4.23. a) Đáp số: $AB = \sqrt{26}$, $BC = \sqrt{52}$, $CA = \sqrt{26}$. Tam giác $ABC$ vuông cân tại $A$.
b) HD. Hình vuông $ABDC$ là một hình bình hành.
Đáp số: $D(6; 5)$.
4.24. a) Đáp số: $P(3; 0)$.
b) Đáp số: $Q(0; 11)$.
c) Giả sử tìm được điểm $R$ thoả mãn yêu cầu. Do $\overrightarrow{RM} + 2\overrightarrow{RN} = \vec{0}$ nên
$$
\overrightarrow{OM} + 2\overrightarrow{ON} = (1+2)\overrightarrow{OR} \text{ hay } \overrightarrow{OR} = \frac{1}{3}\overrightarrow{OM} + \frac{2}{3}\overrightarrow{ON}
$$

và do đó $R$ có toạ độ $\left(2; \frac{11}{3}\right)$.
Do $\overrightarrow{PQ} = (-3; 11)$, $\overrightarrow{PR} = \left(-1; \frac{11}{3}\right)$. Do $\frac{-1}{-3} = \frac{11}{11}$ nên hai vecto $\overrightarrow{PQ}$ và $\overrightarrow{PR}$ cùng phương và do đó $P, Q, R$ thẳng hàng.
4.25. a) Đáp số: $P(0; 5)$.
b) Đáp số: $Q(-2; 7)$.
c) Đáp số: $R(-3; -2)$.
4.26. a) Đáp số: $E(0; 4)$.
b) Đáp số: $F(7; 0)$.
c) Do $C(1; 6)$, $D(11; 2)$, nên $CD = \sqrt{(11-1)^2 + (2-6)^2} = \sqrt{116} = 2\sqrt{29}$.
Gọi $I$ là trung điểm $CD$, thế thì $I(6; 4)$ và với mỗi điểm $M$ đều có $\overrightarrow{MC} + \overrightarrow{MD} = 2\overrightarrow{MI}$.
$$
\text{Suy ra } |\overrightarrow{MC} + \overrightarrow{MD}| = CD \Leftrightarrow 2|\overrightarrow{MI}| = 2\sqrt{29} \Leftrightarrow IM = \sqrt{29}.
$$

Vậy tập hợp các điểm $M$ cần tìm là đường tròn tâm $I$ bán kính $\frac{CD}{2} = \sqrt{29}$.
4.27. a) HD. Chứng minh các vecto $\overrightarrow{AB}$ và $\overrightarrow{AC}$ không cùng phương. Trọng tâm của tam giác là $G\left(2; \frac{5}{3}\right)$.
b) HD. Gọi $I$ là tâm đường tròn ngoại tiếp và $H$ là trực tâm của tam giác $ABC$.
Thế thì $IA = IB = IC$ và $\overrightarrow{IH} = 3\overrightarrow{IG}$.
Đáp số: $I\left(\frac{15}{4}; \frac{5}{4}\right)$, $H\left(-\frac{3}{2}; \frac{5}{2}\right)$.
---
*112*

- 4.28. Chọn hệ toạ độ Oxy sao cho $A(0; 0)$, $B(200; 0)$, $C(200; 180)$, $D(0; 180)$. Gọi vị trí các cột điện được trồng là $C_1, C_2, C_3, C_4$ (H.4.34).
Do $C_1$ thuộc cạnh $AB$ và $AC_1 = 20$ nên $C_1(20; 0)$, do $C_4$ thuộc cạnh $CD$ và $C_4C = 30$ nên $C_4(170; 180)$.
Suy ra $\overrightarrow{C_1C_4} = (150; 180)$. (1)
Do bốn cột điện $C_1, C_2, C_3, C_4$ được trồng liên tiếp, cách đều trên một đường thẳng, nên $\overrightarrow{C_1C_2} = \frac{1}{3}\overrightarrow{C_1C_4}$ và
$$
\overrightarrow{C_1C_3} = \frac{2}{3}\overrightarrow{C_1C_4}.
$$

Gọi toạ độ của $C_2$ đối với hệ trục đang xét là $(x; y)$. Khi đó $\overrightarrow{C_1C_2} = (x - 20; y)$.
> *Hình 4.34*

Từ đó và (1), do $\overrightarrow{C_1C_2} = \frac{1}{3}\overrightarrow{C_1C_4}$ nên $$ \begin{cases} x - 20 = \frac{150}{3} = 50 \\ y = \frac{180}{3} = 60. \end{cases} $$
Suy ra $x = 70, y = 60$, tức là $C_2(70; 60)$.
Khi đó $d(C_2; AB) = d(C_2; Ox) = 60$ (m) và $d(C_2; AD) = d(C_2; Oy) = 70$ (m).
Hoàn toàn tương tự, cũng được $d(C_3; AB) = 120$ (m), $d(C_3; AD) = 120$ (m).
##�Bài 11 TÍCH VÔ HƯỚNG CỦA HAI VECTƠ

- 4.29. a) Do tam giác $ABC$ là tam giác đều với độ dài các
cạnh bằng 1, $M$ là trung điểm $BC$, nên $MA = \frac{\sqrt{3}}{2}$, $(\overrightarrow{MA; BA}) = 30^\circ$, $(\overrightarrow{MA; AC}) = 120^\circ$ (H.4.35).
Suy ra $\overrightarrow{MA} \cdot \overrightarrow{BA} = |\overrightarrow{MA}| \cdot |\overrightarrow{BA}| \cdot \cos(\overrightarrow{MA}; \overrightarrow{BA}) = \frac{3}{2}$, $\overrightarrow{MA} \cdot \overrightarrow{AC} = |\overrightarrow{MA}| \cdot |\overrightarrow{AC}| \cdot \cos(\overrightarrow{MA}; \overrightarrow{AC}) = -\frac{\sqrt{3}}{4}$.
> *Hình 4.35*

---
*113*

Từ đó tìm được $x = 0, y = 3$. trực tâm của tam giác $ABC$ là điểm $H(0; 3)$.
c) HD. Sử dụng kết quả của bài tập 4.15.
Đáp số: $I(\frac{1}{2}, \frac{3}{2})$.
- 4.38. Do lực $\vec{F}$ không đổi, tác động lên chất điểm trong suốt quá trình chuyển động của chất điểm, nên công sinh bởi lực $\vec{F}$ khi chất điểm chuyển động theo đường gấp khúc từ $M$ tới $N$ rồi từ $N$ tới $P$ bằng $A_1 = \vec{F} \cdot \overline{MN} + \vec{F} \cdot \overline{NP}$ (1) và công sinh bởi lực $\vec{F}$ khi chất điểm chuyển động thẳng từ $M$ tới $P$ bằng
$$
A_2 = \vec{F} \cdot \overline{MP}. \qquad (2)
$$

Từ (1), (2), để ý rằng $\overline{MP} = \overline{MN} + \overline{NP}$, suy ra $A_1 = A_2$.
## BÀI TẬP CUỐI CHƯƠNG IV

## A - Trắc nghiệm

<table><tr><td>4.39. A</td><td>4.43. A</td><td>4.47. B</td><td>4.51. C</td><td>4.55. C</td></tr><tr><td>4.40. C</td><td>4.44. B</td><td>4.48. A</td><td>4.52. B</td><td>4.56. A</td></tr><tr><td>4.41. B</td><td>4.45. C</td><td>4.49. B</td><td>4.53. D</td><td>4.57. B</td></tr><tr><td>4.42. D</td><td>4.46. D</td><td>4.50. C</td><td>4.54. B</td><td>4.58. A</td></tr></table>
## B - Tự luận

- 4.59. (H.4.41) a) Những vecto bằng vecto $\overline{AB} : \overline{AB}, \overline{NM}, \overline{DC}$;
Những vecto cùng hướng với vecto $\overline{AB} : \overline{AB}, \overline{NM}, \overline{NO}, \overline{OM}, \overline{DC}$.
b) Do $ABCD$ là hình bình hành nên $O$ là trung điểm chung của $AC$ và $BD$. Do $M$ là trung điểm của $BC$ nên $I$ là trọng tâm của tam giác $ABC$, do $N$ là trung điểm của $DA$ nên $J$ là trọng tâm của tam giác $CDA$.
> *Hình 4.41*

Theo quy tắc ba điểm ta có $\overline{BA} + \overline{BC} = \overline{BD}$. (1)
Do $I$ là trọng tâm của tam giác $ABC$ nên $\overline{BA} + \overline{BC} = \overline{BA} + \overline{BB} + \overline{BC} = 3\overline{BI}$.
Từ đó và (1) suy ra $\overline{BD} = 3\overline{BI}$. (2)
---
*118*

Do Q thuộc đoạn $BN$ sao cho $BQ = xQN$ nên $\overline{QB} = -x\overline{QN}$. Suy ra
$$
(1+x)\overline{AQ} = \overline{AB} + x\overline{AN} = \overline{AB} + x(\overline{AD} + \overline{DN}) = \left(1+\frac{x}{2}\right)\overline{AB} + x\overline{AD}
$$

$$
\text{hay } \overline{AQ} = \frac{(2+x)}{2(1+x)}\vec{u} + \frac{x}{1+x}\vec{v}. \quad (2)
$$

b) Từ (1) và (2) suy ra $A, P, Q$ thẳng hàng khi và chỉ khi
$$
\frac{2+x}{2(1+x)} : \frac{1}{3} = \frac{x}{1+x} : \frac{1}{3} \\ \Leftrightarrow \frac{2+x}{2(1+x)} = \frac{x}{1+x} \Leftrightarrow x = 2.
$$

Vậy với $x = 2$ thì $A, P, Q$ thẳng hàng.
> *Hình 4.43*

**4.63. HD.** Sử dụng kết quả Ví dụ 3, Bài 9, ta được $3\overline{GG'} = 2\overline{BA}$.
**4.64.** (H.4.44) a) Do $E$ là trung điểm của $AB$, $F$ là trung điểm của $CD$ nên $\overline{AE} = \overline{EB}$, $\overline{FC} = \overline{DF}$.
Do $K$ là trung điểm của $AF$, $L$ là trung điểm của $CE$, $M$ là trung điểm của $BF$, $N$ là trung điểm của $DE$, nên theo kết quả của bài tập 4.12, Toán 10, Tập một, ta có
$$
2\overline{KL} = \overline{AE} + \overline{FC} = \overline{EB} + \overline{DF} = 2\overline{NM}
$$

Suy ra $\overline{KL} = \overline{NM}$ và do đó $KLMN$ là một hình bình hành.
b) Do $KLMN$ là hình bình hành và $I$ là giao điểm của $KM, LN$ nên $I$ là trung điểm chung của $KM, LN$.
> *Hình 4.44*

Suy ra $2\overline{EI} = \overline{EN} + \overline{EL} = \frac{1}{2}\overline{ED} + \frac{1}{2}\overline{EC} = \overline{EF}$. Do đó $E, I, F$ thẳng hàng, hơn nữa $I$ là trung điểm của $EF$.
**4.65.** a) Do $M$ là trung điểm của $AB$ nên $\overline{BM} = \frac{1}{2}\overline{BA} = -\frac{1}{2}\overline{AB}$ (H.4.45). (1)
Gọi $E$ là hình chiếu vuông góc của $C$ trên $AD$. Khi đó tử giác $ABCE$ là một hình chữ nhật.
$$
\text{Suy ra } EA = CB = 1 = \frac{1}{3}DA \text{ và do đó } \overline{CB} = \overline{EA} = \frac{1}{3}\overline{DA} = -\frac{1}{3}\overline{AD}. \quad (2)
$$

---
*120*

- 4.69. (H.4.47) a) Xét điểm $D(d; 0) \in Ox$. Ta có $\overline{BD} = (d - 5; -3)$, $\overline{CD} = (d + 2; -9)$. Từ đó $B, C, D$ thẳng hàng khi và chỉ khi hai vecto $\overline{BD}, \overline{CD}$ cùng phương, tức là $(d - 5) : (-3) = (d + 2) : (-9)$. Từ đó tìm được $d = \frac{17}{2}$. Vì $D(\frac{17}{2}; 0)$ là điểm cần tìm.
- b) Từ giả thiết suy ra $A$ và $B$ nằm về hai phía của trục hoành. Byi vậy, với mỗi điểm $E \in Ox$ ta có $EA + EB \ge AB$, đẳng thức xảy ra khi và chỉ khi $E$ là giao điểm của $AB$ với $Ox$. Bằng lập luận như ở phần a), tìm được $E(\frac{11}{4}; 0)$.
> *Hình 4.47*

- c) Giả sử tìm được điểm $F$ thoả mãn yêu cầu bài toán. Gọi $G$ là trọng tâm của tam giác $ABC$. Khi đó $G(\frac{5}{3}; \frac{11}{3})$. (1)
Do $\overline{FA} + \overline{FB} + \overline{FC} = 3\overline{FG}$ nên $|\overline{FA} + \overline{FB} + \overline{FC}|$ nhỏ nhất khi và chỉ khi $\overline{FG}$ có độ dài nhỏ nhất. Điều này xảy ra khi và chỉ khi $F$ là hình chiếu vuông góc của $G$ trên $Oy$. Từ đó và (1) suy ra $F(0; \frac{11}{3})$.
- 4.70. Trọng lực của ô tô có độ lớn bằng $|\vec{P}| = 2500 \times 10 = 25\,000$ (N).
Trọng lực $\vec{P}$ của ô tô hợp với hướng chuyển dời $\overline{MN}$ một góc $\alpha = 90^\circ + 15^\circ = 105^\circ$.
Trọng lực $\vec{P}$ được phân tích thành hai thành phần $\vec{P}_1$ và $\vec{P}_2$: $\vec{P} = \vec{P}_1 + \vec{P}_2$,
---
*123*

trong đó $\overline{P_1}$ có phương vuông góc với mặt dốc, $\overline{P_2}$ có phương song song với mặt dốc (H.4.48).
> *Hình 4.48*

Ta nhận thấy rằng, $\overline{P_1}$ không có tác dụng đối với chuyển dời $\overline{MN}$ của xe, còn $\overline{P_2}$ hướng với $\overline{MN}$. Do đó, công của trọng lực tác động lên xe bằng
$$
\begin{aligned} A &= \overline{P} \cdot \overline{MN} = |\overline{P}| \cdot |\overline{MN}| \cdot \cos(\overline{P}; \overline{MN}) \\ &= 25\,000 \cdot 50 \cdot \cos 105^\circ \approx -323\,524 \text{ (J).} \end{aligned}
$$

Nhận xét. cũng có thể tính công $A$ nhờ định lí chiếu (xem mục nhận xét sau Ví dụ 2, bài 11) như sau:
$$
\begin{aligned} A &= \overline{P} \cdot \overline{MN} = \overline{P_2} \cdot \overline{MN} = |\overline{P_2}| \cdot |\overline{MN}| \cdot \cos 180^\circ \\ &= -(|\overline{P}| \cdot \sin 15^\circ) \cdot 50 \approx -323\,524 \text{ (J).} \end{aligned}
$$

---
*124*

CHƯƠNG V - CÁC SỐ ĐẠC TRƯNG CỦA MẪU SỐ LIỆU KHÔNG GHÉP NHÓM
##�Bài 12 SỐ GẦN ĐÚNG VÀ SAI SỐ

- 5.1. a) Cả hai số đều là số gần đúng.
- b) $18,3\pi$ là số đúng; $57,462$ là số gần đúng.
- 5.2. Vì độ chia nhỏ nhất của thước là $1 \text{ cm}$ nên độ chính xác $d = 0,5 \text{ cm}$.
Sai số tuyệt đối $\delta \le d = 0,5 \text{ cm}$ và sai số tương đối $\delta \le \frac{d}{a} = \frac{0,5}{163} \approx 0,31\%$.
- 5.3. a) $e$ là số đúng; $2,71828$ là số gần đúng.
- b) Từ giả thiết ta có: $|e - 2,71828| < 0,00008 = d$.
Do đó, sai số tương đối $\delta < \frac{0,00008}{2,71828} \approx 0,0029\%$.
- 5.4. HD. Sử dụng chức năng bấm căn bậc 2 và bấm số $\pi$.
- 5.5. a) $23\,200$; b) $18,06$.
- 5.6. a) $120 \text{ V}$; b) $10 \text{ m/s}^2$.
##Bài 13 CÁC SỐ ĐẠC TRƯNG ĐO XU THẾ TRUNG TÂM

- 5.7. $\bar{x} \approx 5,72$.
- 5.8. 91%.
- 5.9. a) Số trung bình:
$$
\bar{x} = \frac{190\,174 + \dots + 1\,195}{15} \approx 23\,404,67.
$$

Sắp xếp dãy số liệu theo thứ tự không giảm:
1 195 1 602 1 934 2 000 2 541 3 297 3 760 4 544 5 807 6 103 8 155 19 048 19 728 81 182 190 174.
Vì $n = 15$ nên vị trí chính giữa là vị trí số 8. Do đó, trung vị là $4\,544$.
b) Số trung bình lớn hơn trung vị nhiều là do trong dãy số có một giá trị rất lớn là $190\,174$. Trung vị không bị ảnh hưởng bởi giá trị “bất thường” này.
---
*125*

Nhà xuất bản Giáo dục Việt Nam xin trân trọng cảm ơn các tác giả có tác phẩm, tư liệu được sử dụng, trích dẫn trong cuốn sách này.
## Chịu trách nhiệm xuất bản:

Chủ tịch Hội đồng Thành viên NGUYỄN ĐỨC THÁI Tổng Giám đốc HOÀNG LÊ BÁCH
## Chịu trách nhiệm nội dung:

Tổng biên tập PHẠM VĨNH THÁI
Biên tập nội dung: HOÀNG VIỆT – NGUYỄN TRỌNG THIỆP
Thiết kế sách: HOÀNG ANH TUẤN
Trình bày bìa: NGUYỄN BÍCH LA
Sửa bản in: PHAN THỊ THANH BÌNH – PHẠM THỊ TÌNH
Chế bản: CTCP DỊCH VỤ XUẤT BẢN GIÁO DỤC HÀ NỘI
## Bản quyền thuộc Nhà xuất bản Giáo dục Việt Nam.

Tất cả các phần của nội dung cuốn sách này đều không được sao chép, lưu trữ, chuyển thể dưới bất kì hình thức nào khi chưa có sự cho phép bằng văn bản của Nhà xuất bản Giáo dục Việt Nam.
## BÀI TẬP TOÁN 10 - Tập một

Mã số: G1BHXT001H22
In ........... bản (QĐ ............), khô 17 x 24cm.
Đơn vị in ........................ địa chỉ ........................
Cơ sở in ........................ địa chỉ ........................
Số ĐKXB: 520-2022/CXBIPH/29-280/GD
Số QĐXB: ............ /QĐ-GD ngày ... tháng ... năm 2022
In xong và nộp lưu chiếu tháng ....... năm 2022
Mã số ISBN: Tập một: 978-604-0-31718-6
Tập hai: 978-604-0-31719-3
HUÂN CHƯƠNG HỐ CHÍ MINH
## BỘ SÁCH BÀI TẬP LỚP 10 – KẾT NỐI TRI THỨC VỚI CUỘC SỐNG

- 1.ài tập Ngữ văn 10, tập một
- 2.ài tập Ngữ văn 10, tập hai
- 3.ài tập Toán 10, tập một
- 4.ài tập Toán 10, tập hai
- 5.ài tập Lịch sử 10
- 6.ài tập Địa lí 10
- 7.ài tập Giáo dục Kinh tế và Pháp luật 10
- 8.ài tập Vật lí 10
- 9.ài tập Hoá học 10
- 10.ài tập Sinh học 10
- 11.ài tập Tin học 10
- 12.ài tập Hoạt động trải nghiệm, hướng nghiệp 10
- 13.ài tập Giáo dục quốc phòng và an ninh 10
- 14.Tiếng Anh 10 – Global Success – Sách bài tập
## Các đơn vị đâu mối phát hành

- **Miền Bắc:** CTCP Đầu tư và Phát triển Giáo dục Hà Nội CTCP Sách và
- **Miền Trung:** CTCP Đầu tư và Phát triển Giáo dục Đà Nẵng CTCP Sách và
- **Miền Nam:** CTCP Đầu tư và Phát triển Giáo dục Phương Nam CTCP Sách và
- **Cửu Long:** CTCP Sách và Cửu Long
Sách điện tử: http://hanhtrangso.nxbgd.vn
Kích hoạt để mở học liệu điện tử: Cào lớp nhũ trên tem để nhận mã số. Truy cập http://hanhtrangso.nxbgd.vn và nhập mã số tại biểu tượng chìa khoá.
+
ISBN 978-604-0-31718-6
9 786040 317186
Giá: 18.000 đ
