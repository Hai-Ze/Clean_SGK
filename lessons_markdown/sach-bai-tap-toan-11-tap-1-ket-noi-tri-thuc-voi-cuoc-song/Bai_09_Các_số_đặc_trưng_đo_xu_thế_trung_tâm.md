# Bai 09 Các số đặc trưng đo xu thế trung tâm

================================================================================

(Theo Ngân hàng Thế giới). Thu nhập bình quân đâu người của một số nền kinh tế thuộc khu vực châu Á Thái Bình Dương năm 2021 được cho như sau: 102 450, 70 700, 67 580, 55 290, 47 490, 45 440, 44 570, 28 730, 19 170, 18 530, 16 520, 13 790, 12 904, 11 090, 11 040, 10 440, 9 450, 8 150, 7 220, 6 960, 5 800, 4 430, 4 340, 4 280, 4 230, 2 100.
(Theo statistica.com)
a) Ghép nhóm mẫu số liệu trên theo mức thu nhập của nền kinh tế.
b) GNIPC của Việt Nam năm 2021 là 11 040. Nền kinh tế Việt Nam được xếp ở mức nào?
- 3.2. Thống kê chỉ số chất lượng không khí (AQI) tại một địa điểm vào các ngày trong tháng 6/2022 được cho trong bảng sau:
<table><tr><td>Chỉ số AQI</td><td>[0; 50)</td><td>[50; 100)</td><td>[100; 150)</td><td>[150; 200)</td><td>Trên 200</td></tr><tr><td>Số ngày</td><td>5</td><td>11</td><td>7</td><td>4</td><td>3</td></tr></table>
a) Đọc và giải thích mẫu số liệu ghép nhóm.
b) Chất lượng không khí được xem là tốt nếu AQI nhỏ hơn 50, là trung bình nếu AQI từ 50 đến dưới 100. Trong tháng 6/2022 tại địa điểm này có bao nhiêu ngày chất lượng không khí dưới mức trung bình?
- 3.3. Trẻ sơ sinh được xem là nhẹ cân nếu cân nặng khi sinh dưới 2 kg, là thua cân nếu cân nặng khi sinh trên 4 kg, là có cân nặng trung bình nếu cân nặng khi sinh từ 2 kg đến 4 kg. Thống kê cân nặng (tính theo kg) của 15 trẻ sơ sinh tại một bệnh viện cho kết quả như sau:
3,4 2,7 1,9 3,5 3,3 2,8 4,2 2,6 2,8 3,0 3,7 3,9 4,1 2,7 2,5.
a) Tìm số trẻ nhẹ cân, thua cân, có cân nặng trung bình trong 15 trẻ sơ sinh trên.
b) Xây dựng mẫu số liệu ghép nhóm cho mẫu số liệu trên.
- 3.4. Thời gian hoàn thành bài kiểm tra Toán 45 phút của các bạn trong lớp được cho như sau:
<table><tr><td>Thời gian (phút)</td><td>[25; 30)</td><td>[30; 35)</td><td>[35; 40)</td><td>[40; 45]</td></tr><tr><td>Số học sinh</td><td>2</td><td>7</td><td>10</td><td>25</td></tr></table>
a) Nêu các nhóm số liệu và tần số tương ứng.
b) Có bao nhiêu học sinh hoàn thành bài kiểm tra trước khi hết giờ trên 5 phút?
---
*46*

BÀI 9
## CÁC SỐ ĐẠC TRƯNG ĐO XU THẾ TRUNG TÂM

## A. KIẾN THỨC CẦN NHỚ

- 1. Ở lớp 10, chúng ta đã biết cách tính các số đặc trưng của mẫu số liệu không ghép nhóm (còn gọi là mẫu số liệu gốc) $x_1, x_2, \dots, x_n$. Tuy nhiên, trong nhiều trường hợp ta không có mẫu số liệu gốc mà chỉ có mẫu số liệu ghép nhóm dạng
<table><tr><td>Nhóm</td><td>[a<sub>1</sub>; a<sub>2</sub>)</td><td>...</td><td>[a<sub>j</sub>; a<sub>j+1</sub>)</td><td>...</td><td>[a<sub>k</sub>; a<sub>k+1</sub>)</td></tr><tr><td>Tần số</td><td>m<sub>1</sub></td><td>...</td><td>m<sub>j</sub></td><td>...</td><td>m<sub>k</sub></td></tr></table>
Khi đó, các số đặc trưng của mẫu số liệu ghép nhóm xấp xỉ cho các số đặc trưng của mẫu số liệu gốc. Các số đặc trưng đo xu thế trung tâm của mẫu số liệu ghép nhóm gồm số trung bình, trung vị, tức phân vị và mốt.
- 2. Số trung bình của mẫu số liệu ghép nhóm là
$$
\bar{x} = \frac{m_1x_1 + \dots + m_kx_k}{n}
$$

trong đó, $n = m_1 + \dots + m_k$ là tổng số quan sát (còn gọi là cỡ mẫu) và $x_j = \frac{a_j + a_{j+1}}{2}$ gọi là giá trị đại diện của nhóm $[a_j; a_{j+1})$. Số trung bình của mẫu số liệu ghép nhóm xấp xỉ cho số trung bình của mẫu số liệu gốc, nó cho biết vị trí trung tâm của mẫu số liệu và có thể dùng để đại diện cho mẫu số liệu.
- 3. Để tính trung vị $M_e$ của mẫu số liệu ghép nhóm ta làm như sau:
Bước 1. Xác định nhóm chứa trung vị. Giả sử đó là nhóm thứ $j$: $[a_j; a_{j+1})$.
Bước 2. Trung vị là
$$
M_e = a_j + \frac{\frac{n}{2} - (m_1 + \dots + m_{j-1})}{m_j} \cdot (a_{j+1} - a_j),
$$

trong đó $n$ là cỡ mẫu. Với $j = 1$ ta quy ước $m_1 + \dots + m_{j-1} = 0$. Trung vị chính là tức phân vị thứ hai $Q_2$. Trung vị của mẫu số liệu ghép nhóm xấp xỉ cho trung vị của mẫu số liệu gốc, nó chia mẫu số liệu thành hai phần, mỗi phần chứa 50% giá trị.
- 4. Để tính tức phân vị thứ nhất $Q_1$ của mẫu số liệu ghép nhóm trước hết ta xác định nhóm chứa $Q_1$, giả sử đó là nhóm thứ $p$: $[a_p; a_{p+1})$. Khi đó,
---
*47*

$$
Q_1 = a_p + \frac{\frac{n}{4} - (m_1 + \dots + m_{p-1})}{m_p} \cdot (a_{p+1} - a_p),
$$

trong đó $n$ là cỡ mẫu, với $p = 1$ ta quy ước $m_1 + \dots + m_{p-1} = 0$.
Để tính tức phân vị thứ ba $Q_3$ của mẫu số liệu ghép nhóm trước hết ta xác định nhóm chứa $Q_3$. Giả sử đó là nhóm thứ $p$: $[a_p; a_{p+1})$. Khi đó,
$$
Q_3 = a_p + \frac{\frac{3n}{4} - (m_1 + \dots + m_{p-1})}{m_p} \cdot (a_{p+1} - a_p),
$$

trong đó $n$ là cỡ mẫu, với $p = 1$ ta quy ước $m_1 + \dots + m_{p-1} = 0$.
Để xác định nhóm chứa tức phân vị thứ $r$ ($r = 1, 2, 3$) ta có thể dựa vào tính chất có khoảng $\frac{nr}{4}$ số giá trị nhỏ hơn tức phân vị đó.
Các tức phân vị $Q_1, Q_2, Q_3$ của mẫu số liệu ghép nhóm xấp xỉ cho các tức phân vị của mẫu số liệu gốc, chúng chia mẫu số liệu thành 4 phần, mỗi phần chứa 25% giá trị.
- 5. Để tìm mốt của mẫu số liệu ghép nhóm, ta thực hiện theo các bước sau:
Bước 1. Xác định nhóm có tần số lớn nhất (gọi là nhóm mốt), giả sử là nhóm $j$: $[a_j; a_{j+1})$.
Bước 2. Mốt được xác định là
$$
M_0 = a_j + \frac{(m_j - m_{j-1})}{(m_j - m_{j-1}) + (m_j - m_{j+1})} \cdot h,
$$

trong đó $h$ là độ rộng của nhóm và ta quy ước $m_0 = m_{k+1} = 0$.
Mốt của mẫu số liệu ghép nhóm xấp xỉ cho mốt của mẫu số liệu gốc, nó được dùng để đo xu thế trung tâm của mẫu số liệu.
- Lưu ý. Người ta chỉ định nghĩa mốt cho mẫu ghép nhóm có độ dài các nhóm bằng nhau. Một mẫu có thể không có mốt hoặc có nhiều hơn 1 mốt. Khi tần số của các nhóm bằng nhau thì mẫu số liệu ghép nhóm không có mốt.
- 6. Đối với dữ liệu rời rạc, người ta thường cho các nhóm dưới dạng $k_1 - k_2$ trong đó $k_1, k_2 \in \mathbb{N}$. Nhóm $k_1 - k_2$ được hiểu là nhóm gồm các giá trị $k_1, k_1 + 1, \dots, k_2$. Khi đó, ta cần hiệu chỉnh mẫu dữ liệu ghép nhóm trước khi thực hiện tính toán các số đặc trưng bằng cách hiệu chỉnh nhóm $k_1 - k_2$ thành nhóm $[k_1 - 0,5; k_2 + 0,5)$.
---
*48*

## B. VÍ DỤ

- Ví dụ 1. độ bão hoà oxygen trong máu (còn được gọi là chỉ số $SpO_2$) biểu thị cho tỉ lệ hemoglobin có oxygen trên tổng lượng hemoglobin trong máu. Chỉ số $SpO_2$ (đơn vị đo là %) từ 97 - 99 là oxygen trong máu tốt, 94 - 96 là oxygen trong máu trung bình, 90 - 93 là oxygen trong máu thấp, dưới 90 là trường hợp cấp cứu trên lâm sàng (Theo: Vinmec.com). Cho chỉ số $SpO_2$ ở một số bệnh nhân Covid-19 người ta thu được kết quả sau:
<table><tr><td>SpO<sub>2</sub> (%)</td><td>90 - 93</td><td>94 - 96</td><td>97 - 99</td></tr><tr><td>Số bệnh nhân</td><td>12</td><td>31</td><td>7</td></tr></table>
- a) Cho biết các nhóm số liệu và tần số tương ứng.
- b) Tính số trung bình, trung vị và giải thích ý nghĩa của các giá trị thu được.
###

- a) Có 3 nhóm số liệu gồm 90 - 93, 94 - 96, 97 - 99 với tần số tương ứng là 12, 31, 7.
- b) Trước hết, ta hiệu chỉnh các nhóm số liệu và thu được bảng thống kê sau:
<table><tr><td>SpO<sub>2</sub> (%)</td><td>[89,5; 93,5)</td><td>[93,5; 96,5)</td><td>[96,5; 99,5)</td></tr><tr><td>Số bệnh nhân</td><td>12</td><td>31</td><td>7</td></tr></table>
Các giá trị đại diện cho các nhóm số liệu tương ứng là
$$
(89,5 + 93,5)/2 = 91,5; (93,5 + 96,5)/2 = 95 \text{ và } (96,5 + 99,5)/2 = 98.
$$

Cỡ mẫu $n = 12 + 31 + 7 = 50$. Do đó, số trung bình là
$$
\bar{x} = \frac{1}{50}(12.91,5 + 31.95 + 7.98) = 94,58.
$$

Do có $n/2 = 25$ giá trị nhỏ hơn trung vị nên trung vị thuộc nhóm [93,5; 96,5).
Ta có, $a_p = 93,5$; $a_{p+1} = 96,5$; $m_1 + ... + m_{p-1} = 12$, $m_p = 31$. Do đó, trung vị là
$$
M_e = 93,5 + \frac{25 - 12}{31} \cdot 3 \approx 94,76.
$$

Như vậy, chỉ số $SpO_2$ trung bình của 50 bệnh nhân là 94,58; có 25 bệnh nhân có chỉ số $SpO_2$ nhỏ hơn 94,76 và 25 bệnh nhân có chỉ số $SpO_2$ lớn hơn 94,76.
Nhận xét. Nếu chỉ tính số trung bình của mẫu số liệu ghép nhóm thì ta không
cần hiệu chỉnh nhóm rời rạc $k_1 - k_2$, chọn giá trị đại diện là $\frac{k_1 + k_2}{2}$.
- Ví dụ 2. Mức thưởng tết (triệu đồng) mà các công nhân một nhà máy nhận được như sau:
<table><tr><td>Mức thưởng</td><td>[5; 10)</td><td>[10; 15)</td><td>[15; 20)</td><td>[20; 25]</td></tr><tr><td>Số công nhân</td><td>13</td><td>35</td><td>47</td><td>25</td></tr></table>
Tìm mốt của mẫu số liệu ghép nhóm. Cho biết ý nghĩa của giá trị thu được.
---
*49*

## Giải

Cỡ mẫu: $n = 13 + 35 + 47 + 25 = 120$. Số công nhân có mức thưởng tết từ 15 đến dưới 20 triệu đồng là nhiều nhất nên nhóm chứa mốt là nhóm [15; 20).
Ta có, $a_j = 15$; $m_j = 47$; $m_{j-1} = 35$; $m_{j+1} = 25$; $h = 5$. Do đó, mốt của mẫu số liệu là
$$
M_0 = 15 + \frac{(47 - 35)}{(47 - 35) + (47 - 25)} \cdot 5 \approx 16,76.
$$

Ý nghĩa. Số công nhân nhận được mức thưởng tết khoảng 16,76 triệu đồng là cao nhất.
## C. BÀI TẬP

Quăng đường (km) các cầu thủ (không tính thủ môn) chạy trong một trận bóng đá tại giải ngoại hạng Anh được cho trong bảng thống kê sau:
<table><tr><td>Quăng đường</td><td>[2; 4)</td><td>[4; 6)</td><td>[6; 8)</td><td>[8; 10)</td><td>[10; 12)</td></tr><tr><td>Số cầu thủ</td><td>2</td><td>5</td><td>6</td><td>9</td><td>3</td></tr></table>
- 3.5. Tính quăng đường trung bình một cầu thủ chạy trong trận đấu này.
- 3.6. Tìm trung vị của mẫu số liệu và giải thích ý nghĩa của giá trị thu được.
- 3.7. Tìm a sao cho có 25% số cầu thủ tham gia trận đấu chạy ít nhất $a$ (km).
- 3.8. Tính mốt của mẫu số liệu và giải thích ý nghĩa của giá trị thu được.
Thống kê số lần đi học muộn trong học kì của các bạn trong lớp, Nam thu được kết quả sau:
<table><tr><td>Số lần đi muộn</td><td>0 - 2</td><td>3 - 5</td><td>6 - 8</td><td>9 - 11</td><td>12 - 14</td></tr><tr><td>Số học sinh</td><td>23</td><td>8</td><td>5</td><td>3</td><td>1</td></tr></table>
- 3.9. Trung bình mỗi học sinh trong lớp đi muộn bao nhiêu buổi trong học kì?
- 3.10. Tính các tử phân vị của mẫu số liệu ghép nhóm và cho biết ý nghĩa của các kết quả thu được.
## BÀI TẬP CUỐI CHƯƠNG III

## A. TRẮC NGHIỆM

- 3.11. Nhóm số liệu rời rạc $k_1 - k_2$ với $k_1, k_2 \in \mathbb{N}$, $k_1 < k_2$ là nhóm gồm các giá trị
- A. $k_1$ và $k_2$.
- B. $k_1 + 1, \dots, k_2$.
- C. $k_1, \dots, k_2 + 1$.
- D. $k_1, k_1 + 1, \dots, k_2$.
---
*50*

- 3.12. Giá trị đại diện của nhóm $[a_i; a_{i+1})$ là
- A. $a_i$.
- B. $a_{i+1}$.
- C. $\frac{a_{i+1} - a_i}{2}$.
- D. $\frac{a_{i+1} + a_i}{2}$.
- 3.13. Số a thoả mãn có 25% giá trị trong mẫu số liệu nhỏ hơn a và 75% giá trị trong mẫu số liệu lớn hơn a là
- A. số trung bình.
- B. trung vị.
- C. tức phân vị thứ nhất.
- D. tức phân vị thứ ba.
- 3.14. Số a thoả mãn có 75% giá trị trong mẫu số liệu nhỏ hơn a và 25% giá trị trong mẫu số liệu lớn hơn a là
- A. số trung bình.
- B. trung vị.
- C. tức phân vị thứ nhất.
- D. tức phân vị thứ ba.
- 3.15. Mẫu số liệu ghép nhóm với tần số các nhóm bằng nhau có số mốt là
- A. 0.
- B. 1.
- C. 2.
- D. 3.
Cho mẫu số liệu ghép nhóm về tuổi thọ (đơn vị tính là năm) của một loại bóng deck mới như sau.
<table><tr><td>Tuổi thọ</td><td>[2; 3,5)</td><td>[3,5; 5)</td><td>[5; 6,5)</td><td>[6,5; 8)</td></tr><tr><td>Số bóng deck</td><td>8</td><td>22</td><td>35</td><td>15</td></tr></table>
- 3.16. Số trung bình của mẫu số liệu là
- A. 5,0.
- B. 5,32.
- C. 5,75.
- D. 6,5.
- 3.17. Nhóm chứa trung vị của mẫu số liệu là
- A. [2; 3,5).
- B. [3,5; 5).
- C. [5; 6,5).
- D. [6,5; 8).
- 3.18. Nhóm chứa tức phân vị thứ nhất của mẫu số liệu là
- A. [2; 3,5).
- B. [3,5; 5).
- C. [5; 6,5).
- D. [6,5; 8).
- 3.19. Nhóm chứa tức phân vị thứ ba của mẫu số liệu là
- A. [2; 3,5).
- B. [3,5; 5).
- C. [5; 6,5).
- D. [6,5; 8).
- 3.20. Nhóm chứa mốt của mẫu số liệu là
- A. [2; 3,5).
- B. [3,5; 5).
- C. [5; 6,5).
- D. [6,5; 8).
- 3.21. Số mốt của mẫu số liệu ghép nhóm này là
- A. 0.
- B. 1.
- C. 2.
- D. 3.
## B. TỰ LUẬN

- 3.22. Nồng độ cồn trong hơi thở (đơn vị tính là miligam/1 lít khí thở) của 20 lái xe ô tô vi phạm được cho như sau:
0,09 0,18 0,47 1,20 0,28 0,45 0,72 0,15 0,75 0,36 0,21 0,15 0,23 0,30 0,41 0,13 0,05 0,38 0,42 0,79.
---
*51*

