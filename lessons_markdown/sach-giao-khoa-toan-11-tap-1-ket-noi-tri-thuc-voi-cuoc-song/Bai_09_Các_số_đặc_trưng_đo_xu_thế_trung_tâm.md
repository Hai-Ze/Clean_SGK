# Bai 09 Các số đặc trưng đo xu thế trung tâm

================================================================================

Vận dụng. Một công ty may quần áo đồng phục học sinh cho biết cỡ áo theo chiều cao của học sinh được tính như sau:
<table><tr><td>Chiều cao (cm)</td><td>[150;160)</td><td>[160; 167)</td><td>[167; 170)</td><td>[170; 175)</td><td>[175; 180)</td></tr><tr><td>Cỡ áo</td><td>S</td><td>M</td><td>L</td><td>XL</td><td>XXL</td></tr></table>
Công ty muốn ước lượng tỉ lệ các cỡ áo khi may cho học sinh lớp 11 đã đo chiều cao của 36 học sinh nam khối 11 của một trường và thu được mẫu số liệu sau (đơn vị là centimét):
160 161 161 162 162 162 163 163 163 164 164 164 164 165 165 165 165 165 166 166 166 166 167 167 168 168 168 168 169 169 170 171 171 172 172 174.
- a) Lập bảng tần số ghép nhóm của mẫu số liệu với các nhóm đã cho ở bảng trên.
- b) Công ty may 500 áo đồng phục cho học sinh lớp 11 thì nên may số lượng áo theo mỗi cỡ là bao nhiêu chiếc?
## BÀI TẬP

- 3.1. Trong các mẫu số liệu sau, mẫu nào là mẫu số liệu ghép nhóm? Đọc và giải thích mẫu số liệu ghép nhóm đó.
- a) Số tiền mà sinh viên chi cho thanh toán cước điện thoại trong tháng.
<table><tr><td>Số tiền (nghìn đồng)</td><td>[0; 50)</td><td>[50; 100)</td><td>[100; 150)</td><td>[150; 200)</td><td>[200; 250)</td></tr><tr><td>Số sinh viên</td><td>5</td><td>12</td><td>23</td><td>17</td><td>3</td></tr></table>
- b) Thống kê nhiệt độ tại một địa điểm trong 40 ngày, ta có bảng số liệu sau:
<table><tr><td>Nhiệt độ (°C)</td><td>[19; 22)</td><td>[22; 25)</td><td>[25; 28)</td><td>[28; 31)</td></tr><tr><td>Số ngày</td><td>7</td><td>15</td><td>12</td><td>6</td></tr></table>
- 3.2. Số sản phẩm một công nhân làm được trong một ngày được cho như sau:
18 25 39 12 54 27 46 25 19 8 36 22 20 19 17 44 5 18 23 28 25 34 46 27 16.
Hãy chuyển mẫu số liệu sang dạng ghép nhóm với sáu nhóm có độ dài bằng nhau.
- 3.3. Thời gian ra sân (giờ) của một số cựu cầu thủ ở giải ngoại hạng Anh qua các thời kì được cho như sau:
653 632 609 572 565 535 516 514 508 505 504 504 503 499 496 492.
(Theo: https://www.premierleague.com/)
Hãy chuyển mẫu số liệu trên sang dạng ghép nhóm với bảy nhóm có độ dài bằng nhau.
---
*61*

Bài 9
CÁC SỐ ĐẠC TRƯNG ĐO XU THẾ TRUNG TÂM
## THUẬT NGỮ

- Số trung bình
- Trung vị
- Tứ phân vị
- Mốt
## KIẾN THỨC, KĨ NĂNG

- Tính các số đặc trưng đo xu thế trung tâm của mẫu số liệu ghép nhóm.
- Hiểu ý nghĩa, vai trò của các số đặc trưng của mẫu số liệu thực tế.
Một cửa hàng đã ghi lại số tiền bán xăng cho 35 khách hàng đi xe máy. Mẫu số liệu gốc có dạng: $x_1, x_2, \dots, x_{35}$ trong đó $x_i$ là số tiền bán xăng cho khách hàng thứ $i$. Vì một lí do nào đó, cửa hàng chỉ có mẫu số liệu ghép nhóm dạng sau:
<table><tr><td>Số tiền (nghìn đồng)</td><td>[0; 30)</td><td>[30; 60)</td><td>[60; 90)</td><td>[90; 120)</td></tr><tr><td>Số khách hàng</td><td>3</td><td>15</td><td>10</td><td>7</td></tr></table>
> *Bảng 3.1. Số tiền khách hàng mua xăng*

Dựa trên mẫu số liệu ghép nhóm này, làm thế nào để ước lượng các số đặc trưng đo xu thế trung tâm (số trung bình, trung vị, tứ phân vị, mốt) cho mẫu số liệu gốc?
Chúng ta cùng tìm hiểu vấn đề này!
## 1. SỐ TRUNG BÌNH CỦA MẪU SỐ LIỆU GHÉP NHÓM

H01. Khảo sát thời gian tự học của các học sinh trong lớp theo mẫu bên.
- a) Hãy lập bảng thống kê cho mẫu số liệu ghép nhóm thủ được.
- b) Có thể tính chính xác thời gian tự học trung bình của các học sinh trong lớp không?
- c) Có cách nào tính gần đúng thời gian tự học trung bình của các học sinh trong lớp dựa trên mẫu số liệu ghép nhóm này không?
Cho mẫu số liệu ghép nhóm
<table><tr><td>Nhóm</td><td>[a<sub>1</sub>; a<sub>2</sub>)</td><td>...</td><td>[a<sub>i</sub>; a<sub>i+1</sub>)</td><td>...</td><td>[a<sub>k</sub>; a<sub>k+1</sub>)</td></tr><tr><td>Tần số</td><td>m<sub>1</sub></td><td>...</td><td>m<sub>i</sub></td><td>...</td><td>m<sub>k</sub></td></tr></table>
> *Bảng 3.2*

Mối ngày em tự học trong bao nhiêu giờ?
- A. Dưới 1,5 giờ.
- B. Từ 1,5 giờ đến dưới 3 giờ.
- C. Từ 3 giờ đến dưới 4,5 giờ.
- D. Từ 4,5 giờ trở lên.
Số trung bình của mẫu số liệu ghép nhóm kí hiệu là $\bar{x}$.
$$
\bar{x} = \frac{m_1 x_1 + \dots + m_k x_k}{n}
$$

trong đó, $n = m_1 + \dots + m_k$ là cỡ mẫu và $x_i = \frac{a_i + a_{i+1}}{2}$ (với $i = 1, \dots, k$) là giá trị đại diện của nhóm $[a_i; a_{i+1})$.
---
*62*

Chú ý. Đối với số liệu rời rạc, người ta thường cho các nhóm dưới dạng $k_1 - k_2$, trong đó $k_1, k_2 \in \mathbb{N}$. Nhóm $k_1 - k_2$ được hiểu là nhóm gồm các giá trị $k_1, k_1 + 1, \dots, k_2$. Khi đó, ta cần hiệu chỉnh mẫu dữ liệu ghép nhóm để đưa về dạng Bảng 3.2 trước khi thực hiện tính toán các số đặc trưng bằng cách hiệu chỉnh nhóm $k_1 - k_2$ với $k_1, k_2 \in \mathbb{N}$ thành nhóm $[k_1 - 0,5; k_2 + 0,5)$. Chẳng hạn, với dữ liệu ghép nhóm điểm thi môn Toán trong Bảng 3.3 sau khi hiệu chỉnh ta được Bảng 3.4.
<table><tr><td>Điểm thi</td><td>1-4</td><td>5-7</td><td>8-10</td></tr><tr><td>Số học sinh</td><td>5</td><td>20</td><td>10</td></tr></table>
> *Bảng 3.3*

<table><tr><td>Điểm thi</td><td>[0,5; 4,5)</td><td>[4,5; 7,5)</td><td>[7,5; 10]</td></tr><tr><td>Số học sinh</td><td>5</td><td>20</td><td>10</td></tr></table>
> *Bảng 3.4*

Ví dụ 1. Tìm cân nặng trung bình của học sinh lớp 11D cho trong Bảng 3.5.
<table><tr><td>Cân nặng</td><td>[40,5; 45,5)</td><td>[45,5; 50,5)</td><td>[50,5; 55,5)</td><td>[55,5; 60,5)</td><td>[60,5; 65,5)</td><td>[65,5; 70,5)</td></tr><tr><td>Số học sinh</td><td>10</td><td>7</td><td>16</td><td>4</td><td>2</td><td>3</td></tr></table>
> *Bảng 3.5. Cân nặng của học sinh lớp 11D*

## Giải

Trong mỗi khoảng cân nặng, giá trị đại diện là trung bình cộng của giá trị hai đâu mút nên ta có bảng sau:
<table><tr><td>Cân nặng (kg)</td><td>43</td><td>48</td><td>53</td><td>58</td><td>63</td><td>68</td></tr><tr><td>Số học sinh</td><td>10</td><td>7</td><td>16</td><td>4</td><td>2</td><td>3</td></tr></table>
Tổng số học sinh là $n = 42$. Cân nặng trung bình của học sinh lớp 11D là
$$
\bar{x} = \frac{10 \cdot 43 + 7 \cdot 48 + 16 \cdot 53 + 4 \cdot 58 + 2 \cdot 63 + 3 \cdot 68}{42} \approx 51,81(\text{kg}).
$$

Lpolation tập 1. Tìm hiểu thời gian xem ti vi trong tuần trước (đơn vị: giờ) của một số học sinh thu được kết quả sau:
<table><tr><td>Thời gian (giờ)</td><td>[0; 5)</td><td>[5; 10)</td><td>[10; 15)</td><td>[15; 20)</td><td>[20; 25)</td></tr><tr><td>Số học sinh</td><td>8</td><td>16</td><td>4</td><td>2</td><td>2</td></tr></table>
Tính thời gian xem ti vi trung bình trong tuần trước của các bạn học sinh này.
Ý nghĩa. Số trung bình của mẫu số liệu ghép nhóm xấp xỉ cho số trung bình của mẫu số liệu gốc, nó cho biết vị trí trung tâm của mẫu số liệu và có thể dùng để đại diện cho mẫu số liệu.
## 2. TRUNG VỊ CỦA MẪU SỐ LIỆU GHÉP NHÓM

H02. Cho mẫu số liệu ghép nhóm về chiều cao của 21 cây na giống.
<table><tr><td>Chiều cao (cm)</td><td>[0; 5)</td><td>[5; 10)</td><td>[10; 15)</td><td>[15; 20)</td></tr><tr><td>Số cây</td><td>3</td><td>8</td><td>7</td><td>3</td></tr></table>
Gọi $x_1, x_2, \dots, x_{21}$ là chiều cao của các cây giống, đã được sắp xếp theo thứ tự tăng dẫn. Khi đó, $x_1, \dots, x_3$ thuộc $[0; 5)$, $x_4, \dots, x_{11}$ thuộc $[5; 10)$, ... Hỏi trung vị thuộc nhóm nào?
---
*63*

Cho mẫu số liệu ghép nhóm như trong Bảng 3.2.
Để tính trung vị của mẫu số liệu ghép nhóm, ta làm như sau:
Bước 1. Xác định nhóm chứa trung vị. Giả sử đó là nhóm thứ $p$: $[a_p; a_{p+1})$.
Bước 2. Trung vị là $M_e = a_p + \frac{\frac{n}{2} - (m_1 + \dots + m_{p-1})}{m_p} \cdot (a_{p+1} - a_p)$,
trong đó $n$ là cỡ mẫu, $m_p$ là tần số nhóm $p$. Với $p = 1$, ta quy ước $m_1 + \dots + m_{p-1} = 0$.
### Ví dụ 2. Thời gian (phút) truy cập Internet mỗi buổi tối của một số học sinh được cho trong bảng sau:
<table><tr><td>Thời gian (phút)</td><td>[9,5; 12,5)</td><td>[12,5; 15,5)</td><td>[15,5; 18,5)</td><td>[18,5; 21,5)</td><td>[21,5; 24,5)</td></tr><tr><td>Số học sinh</td><td>3</td><td>12</td><td>15</td><td>24</td><td>2</td></tr></table>
Tính trung vị của mẫu số liệu ghép nhóm này.
**Giải**
Cỡ mẫu là $n = 3 + 12 + 15 + 24 + 2 = 56$.
Gọi $x_1, \dots, x_{56}$ là thời gian vào Internet của 56 học sinh và giả sử dãy này đã được sắp xếp theo thứ tự tăng dần. Khi đó, trung vị là $\frac{x_{28} + x_{29}}{2}$. Do 2 giá trị $x_{28}, x_{29}$ thuộc nhóm $[15,5; 18,5)$ nên nhóm này chứa trung vị. Do đó, $p = 3$; $a_3 = 15,5$; $m_3 = 15$; $m_1 + m_2 = 3 + 12 = 15$; $a_4 - a_3 = 3$ và ta có
$$
M_e = 15,5 + \frac{\frac{56}{2} - 15}{15} \cdot 3 = 18,1.
$$

### L indun tập 2. Ghi lại tốc độ bóng trong 200 lần giao bóng của một vận động viên môn quần vọt cho kết quả như bảng bên. Tính trung vị của mẫu số liệu ghép nhóm này.
Ý nghĩa. Trung vị của mẫu số liệu ghép nhóm xấp xỉ cho trung vị của mẫu số liệu gốc, nó chia mẫu số liệu thành hai phần, mỗi phần chứa 50% giá trị.
<table><thead><tr><td>Tốc độ v (km/h)</td><td>Số lần</td></tr></thead><tbody><tr><td>150 ≤ v < 155</td><td>18</td></tr><tr><td>155 ≤ v < 160</td><td>28</td></tr><tr><td>160 ≤ v < 165</td><td>35</td></tr><tr><td>165 ≤ v < 170</td><td>43</td></tr><tr><td>170 ≤ v < 175</td><td>41</td></tr><tr><td>175 ≤ v < 180</td><td>35</td></tr></tbody></table>
## 3. TỨ PHÂN VỊ CỦA MẪU SỐ LIỆU GHÉP NHÓM

### HĐ3. Với mẫu số liệu ghép nhóm cho trong HĐ2, hãy cho biết tức phân vị thứ nhất $Q_1$ và tức phân vị thứ ba $Q_3$ thuộc nhóm nào.
Cho mẫu số liệu ghép nhóm như Bảng 3.2.
Với tức phân vị $Q_1, Q_2, Q_3$ lần lượt có 25%, 50%, 75% số giá trị nhỏ hơn $Q_1, Q_2, Q_3$.
---
*64*

Để tính **tứ phân vị thứ nhất** $Q_1$ của mẫu số liệu ghép nhóm, trước hết ta xác định nhóm chứa $Q_1$, giả sử đó là nhóm thứ $p$: $[a_p; a_{p+1})$. Khi đó,
$$
Q_1 = a_p + \frac{\frac{n}{4} - (m_1 + \dots + m_{p-1})}{m_p} \cdot (a_{p+1} - a_p),
$$

trong đó, $n$ là cỡ mẫu, $m_p$ là tần số nhóm $p$, với $p = 1$ ta quy ước $m_1 + \dots + m_{p-1} = 0$.
Để tính **tứ phân vị thứ ba** $Q_3$ của mẫu số liệu ghép nhóm, trước hết ta xác định nhóm chứa $Q_3$. Giả sử đó là nhóm thứ $p$: $[a_p; a_{p+1})$. Khi đó,
$$
Q_3 = a_p + \frac{\frac{3n}{4} - (m_1 + \dots + m_{p-1})}{m_p} \cdot (a_{p+1} - a_p),
$$

trong đó, $n$ là cỡ mẫu, $m_p$ là tần số nhóm $p$, với $p = 1$ ta quy ước $m_1 + \dots + m_{p-1} = 0$.
Tứ phân vị thứ hai $Q_2$ chính là trung vị $M_e$.
### Ví dụ 3. Tìm tứ phân vị thứ nhất $Q_1$ và tứ phân vị thứ ba $Q_3$ của mẫu số liệu ghép nhóm cho trong Ví dụ 2.
**Giải**
Cỡ mẫu là $n = 56$.
Tứ phân vị thứ nhất $Q_1$ là $\frac{x_{14} + x_{15}}{2}$. Do $x_{14}, x_{15}$ đều thuộc nhóm $[12,5; 15,5)$ nên nhóm này chứa $Q_1$. Do đó, $p = 2$; $a_2 = 12,5$; $m_2 = 12$; $m_1 = 3$, $a_3 - a_2 = 3$ và ta có
$$
Q_1 = 12,5 + \frac{\frac{56}{4} - 3}{12} \cdot 3 = 15,25.
$$

Với tứ phân vị thứ ba $Q_3$ là $\frac{x_{42} + x_{43}}{2}$. Do $x_{42}, x_{43}$ đều thuộc nhóm $[18,5; 21,5)$ nên nhóm này chứa $Q_3$. Do đó, $p = 4$; $a_4 = 18,5$; $m_4 = 24$; $m_1 + m_2 + m_3 = 3 + 12 + 15 = 30$; $a_5 - a_4 = 3$ và ta có
$$
Q_3 = 18,5 + \frac{\frac{3 \cdot 56}{4} - 30}{24} \cdot 3 = 20.
$$

**Nhận xét.** Ta cũng có thể xác định nhóm chứa tứ phân vị thứ $r$ nhờ tính chất: có khoảng $\left(\frac{r \cdot n}{4}\right)$ giá trị nhỏ hơn tứ phân vị này.
### Lpolation tập 3. Tìm tứ phân vị thứ nhất và tứ phân vị thứ ba cho mẫu số liệu ghép nhóm ở Lpolation tập 2.
**Ý nghĩa.** Các tứ phân vị của mẫu số liệu ghép nhóm xấp xỉ cho các tứ phân vị của mẫu số liệu gốc, chúng chia mẫu số liệu thành 4 phần, mỗi phần chứa 25% giá trị.
---
*65*

## 4. MỐT CỦA MẪU SỐ LIỆU GHÉP NHÓM

» **HĐ4.** Với số liệu cho trong L induy tập 1:
- a) Có thể tìm được giá trị chính xác cho mốt của mẫu số liệu gốc về thời gian xem ti vi của học sinh không?
- b) Mốt thuộc nhóm nào là hợp lí nhất? Nên lấy số nào trong nhóm để ước lượng cho mốt?
Cho mẫu số liệu ghép nhóm như trong Bảng 3.2.
Để tìm mốt của mẫu số liệu ghép nhóm, ta thực hiện theo các bước sau:
Bước 1. Xác định nhóm có tần số lớn nhất (gọi là nhóm chứa mốt), giả sử là nhóm $j: [a_j, a_{j+1})$.
Bước 2. Mốt được xác định là: $M_0 = a_j + \frac{m_j - m_{j-1}}{(m_j - m_{j-1}) + (m_j - m_{j+1})} \cdot h$
trong đó $m_j$ là tần số của nhóm $j$ (quy ước $m_0 = m_{k+1} = 0$) và $h$ là độ dài của nhóm.
Lưu ý. Người ta chỉ định nghĩa mốt cho mẫu ghép nhóm có độ dài các nhóm bằng nhau. Một mẫu có thể không có mốt hoặc có nhiều hơn một mốt.
Khi tần số của các nhóm số liệu bằng nhau thì mẫu số liệu ghép nhóm không có mốt.
» **Ví dụ 4.** Bảng số liệu ghép nhóm sau cho biết chiều cao (cm) của 50 học sinh lớp 11A.
<table><tr><td>Khoảng chiều cao (cm)</td><td>[145; 150)</td><td>[150; 155)</td><td>[155; 160)</td><td>[160; 165)</td><td>[165; 170)</td></tr><tr><td>Số học sinh</td><td>7</td><td>14</td><td>10</td><td>10</td><td>9</td></tr></table>
Tính mốt của mẫu số liệu ghép nhóm này. Có thể kết luận gì từ giá trị tính được?
Giải
Tần số lớn nhất là 14 nên nhóm chứa mốt là nhóm [150; 155). Ta có, $j = 2$, $a_2 = 150$, $m_2 = 14$, $m_1 = 7$, $m_3 = 10$, $h = 5$. Do đó
$$
M_0 = 150 + \frac{14 - 7}{(14 - 7) + (14 - 10)} \cdot 5 \approx 153,18.
$$

Số học sinh có chiều cao khoảng 153,18 cm là nhiều nhất.
» **L induy tập 3.** Thời gian (phút) để học sinh hoàn thành một câu hỏi thi được cho như sau:
<table><tr><td>Thời gian (phút)</td><td>[0,5; 10,5)</td><td>[10,5; 20,5)</td><td>[20,5; 30,5)</td><td>[30,5; 40,5)</td><td>[40,5; 50,5)</td></tr><tr><td>Số học sinh</td><td>2</td><td>10</td><td>6</td><td>4</td><td>3</td></tr></table>
Tìm mốt của mẫu số liệu ghép nhóm này.
Ý nghĩa. Mốt của mẫu số liệu ghép nhóm xấp xỉ cho mốt của mẫu số liệu gốc, nó được dùng để đo xu thế trung tâm của mẫu số liệu.
» **Vận dụng.** Hãy tính các số đặc trưng cho mẫu số liệu trong Bảng 3.1 và giải thích ý nghĩa của các giá trị thu được.
---
*66*

## BÀI TẬP

- 3.4. Quăng đường (km) từ nhà đến nơi làm việc của 40 công nhân một nhà máy được ghi lại như sau:
5 3 10 20 25 11 13 7 12 31 19 10 12 17 18 11 32 17 16 2 7 9 7 8 3 5 12 15 18 3 12 14 2 9 6 15 15 7 6 12.
- a) Ghép nhóm dãy số liệu trên thành các khoảng có độ rộng bằng nhau, khoảng đâu tiên là [0; 5). Tìm giá trị đại diện cho mỗi nhóm.
- b) Tính số trung bình của mẫu số liệu không ghép nhóm và mẫu số liệu ghép nhóm. Giá trị nào chính xác hơn?
- c) Xác định nhóm chứa mốt của mẫu số liệu ghép nhóm thu được.
- 3.5. Tuổi thọ (năm) của 50 bình ắc quy ô tô được cho như sau:
<table><tr><td>Tuổi thọ (năm)</td><td>[2; 2,5)</td><td>[2,5; 3)</td><td>[3; 3,5)</td><td>[3,5; 4)</td><td>[4; 4,5)</td><td>[4,5; 5)</td></tr><tr><td>Tần số</td><td>4</td><td>9</td><td>14</td><td>11</td><td>7</td><td>5</td></tr></table>
- a) Xác định mốt và giải thích ý nghĩa.
- b) Tính tuổi thọ trung bình của 50 bình ắc quy ô tô này.
- 3.6. Điều thi môn Toán (thang điểm 100, điểm được làm tròn đến 1) của 60 thí sinh được cho trong bảng sau:
<table><tr><td>Điểm</td><td>0 - 9</td><td>10 - 19</td><td>20 - 29</td><td>30 - 39</td><td>40 - 49</td></tr><tr><td>Số thí sinh</td><td>1</td><td>2</td><td>4</td><td>6</td><td>15</td></tr><tr><td>Điểm</td><td>50 - 59</td><td>60 - 69</td><td>70 - 79</td><td>80 - 89</td><td>90 - 99</td></tr><tr><td>Số thí sinh</td><td>12</td><td>10</td><td>6</td><td>3</td><td>1</td></tr></table>
- a) Hiệu chỉnh để thu được mẫu số liệu ghép nhóm dạng Bảng 3.2.
- b) Tìm các tử phân vị và giải thích ý nghĩa của chúng.
- 3.7. Phỏng vấn một số học sinh khối 11 về thời gian (giờ) ngủ của một buổi tối, thu được bảng số liệu ở bên.
- a) So sánh thời gian ngủ trung bình của các bạn học sinh nam và nữ.
- b) Hãy cho biết 75% học sinh khối 11 ngủ ít nhất bao nhiêu giờ?
<table><thead><tr><td>Thời gian</td><td>Số học sinh nam</td><td>Số học sinh nữ</td></tr></thead><tbody><tr><td>[4; 5)</td><td>6</td><td>4</td></tr><tr><td>[5; 6)</td><td>10</td><td>8</td></tr><tr><td>[6; 7)</td><td>13</td><td>10</td></tr><tr><td>[7; 8)</td><td>9</td><td>11</td></tr><tr><td>[8; 9)</td><td>7</td><td>8</td></tr></tbody></table>
---
*67*

Em có biết?
Ta có thể sử dụng phần mềm Geogebra để tính các tức phân vị của mẫu số liệu ghép nhóm dạng Bảng 3.2 theo các bước sau đây:
Bước 1. Lập bảng tần số tích luỹ dạng sau:
<table><tr><td>Nhóm</td><td>&lt; a<sub>1</sub></td><td>[a<sub>1</sub>; a<sub>2</sub>)</td><td>...</td><td>[a<sub>i</sub>; a<sub>i+1</sub>)</td><td>...</td><td>[a<sub>k</sub>; a<sub>k+1</sub>)</td></tr><tr><td>Tần số tích luỹ</td><td>0</td><td>c<sub>1</sub></td><td>...</td><td>c<sub>i</sub></td><td>...</td><td>c<sub>k</sub></td></tr></table>
trong đó $c_i = m_1 + ... + m_{i-1}$ là tần số tích luỹ.
Bước 2. Vẽ đồ thị tần số tích luỹ bằng cách nối các điểm liên tiếp $M_1(a_1; 0)$, $M_2(a_2; c_1)$, ..., $M_{k+1}(a_{k+1}; c_k)$.
Bước 3. Qua điểm $A_1(0; \frac{n}{4})$ vẽ tia song song với Ox, cắt đồ thị tần số tích luỹ tại $B_1(Q_1; \frac{n}{4})$, với $n$ là cỡ mẫu, $Q_1$ chính là tức phân vị thứ nhất.
Qua điểm $A_2(0; \frac{n}{2})$ vẽ tia song song với Ox, cắt đồ thị tần số tích luỹ tại $B_2(Q_2; \frac{n}{2})$. $Q_2$ chính là tức phân vị thứ hai.
Qua điểm $A_3(0; \frac{3n}{4})$ vẽ tia song song với Ox, cắt đồ thị tần số tích luỹ tại $B_3(Q_3; \frac{3n}{4})$. $Q_3$ chính là tức phân vị thứ ba.
Chẳng hạn, với mẫu số liệu ghép nhóm cho trong Ví dụ 2 ta có bảng tần số tích luỹ:
<table><tr><td>Nhóm</td><td>&lt; 9,5</td><td>[9,5; 12,5)</td><td>[12,5; 15,5)</td><td>[15,5; 18,5)</td><td>[18,5; 21,5)</td><td>[21,5; 24,5)</td></tr><tr><td>Tần số tích luỹ</td><td>0</td><td>3</td><td>15</td><td>30</td><td>54</td><td>56</td></tr></table>
Sử dụng phần mềm Geogebra ta có Hình 3.1.
> *Hình 3.1*

Từ hình vẽ ta có $Q_1 = 15,25$; $Q_2 = 18,1$; $Q_3 = 20$.
---
*68*

