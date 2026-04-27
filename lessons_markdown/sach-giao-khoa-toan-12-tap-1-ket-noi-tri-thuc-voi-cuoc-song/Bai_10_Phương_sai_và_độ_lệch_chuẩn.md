# Bai 10 Phương sai và độ lệch chuẩn

================================================================================

## Giải

- a) Cỡ mẫu là $n = 3 + 12 + 15 + 8 = 38$. Gọi $x_1, \dots, x_{38}$ là thời gian chờ khám bệnh của 38 bệnh nhân này và giả sử rằng dãy số liệu gốc này đã được sắp xếp theo thứ tự tăng dẫn. Tứ phân vị thứ nhất của mẫu số liệu gốc là $x_{10}$ nên nhóm chứa tức phân vị thứ nhất là nhóm $[5; 10)$ và ta có:
$$
Q_1 = 5 + \left[ \frac{\frac{38}{4} - 3}{12} \right] \cdot 5 \approx 7,71.
$$

Tứ phân vị thứ ba của mẫu số liệu gốc là $x_{29}$ nên nhóm chứa tức phân vị thứ ba là nhóm $[10; 15)$ và ta có:
$$
Q_3 = 10 + \left[ \frac{\frac{3 \cdot 38}{4} - 15}{15} \right] \cdot 5 = 14,5.
$$

Vậy khoảng tức phân vị của mẫu số liệu ghép nhóm là: $\Delta_Q = Q_3 - Q_1 \approx 14,5 - 7,71 = 6,79$.
- b) Do $\Delta_Q = 6,79 < 9,23$ nên thời gian chờ của bệnh nhân tại phòng khám Y phân tán hơn thời gian chờ của bệnh nhân tại phòng khám X.
Luyên tập 2. Một người ghi lại thời gian đàm thoại của một số cuộc gọi cho kết quả như bảng sau:
<table><thead><tr><td>Thời gian t (phút)</td><td>Số cuộc gọi</td></tr></thead><tbody><tr><td>0 ≤ t < 1</td><td>8</td></tr><tr><td>1 ≤ t < 2</td><td>17</td></tr><tr><td>2 ≤ t < 3</td><td>25</td></tr><tr><td>3 ≤ t < 4</td><td>20</td></tr><tr><td>4 ≤ t < 5</td><td>10</td></tr></tbody></table>
Tính khoảng tức phân vị của mẫu số liệu ghép nhóm trên.
Vận dụng. Hãy giải bài toán trong tình huống mở đâu bằng cách sử dụng khoảng biến thiên và khoảng tức phân vị của mẫu số liệu ghép nhóm.
## BÀI TẬP

- 3.1. Thống kê số thẻ vàng của mỗi câu lạc bộ trong giải ngoại hạng Anh giải 2021 – 2022 cho kết quả như sau:
101 79 79 78 75 73 68 67 67 63 63 61 60 59 57 55 55 50 47 42.
(Theo premierleague.com)
---
*78*

- a) Hãy ghép nhóm dãy số liệu trên thành các nhóm có độ dài bằng nhau với nhóm đâu tiên là [40; 50).
- b) Tính khoảng biến thiên, khoảng tức phân vị của mẫu số liệu gốc và mẫu số liệu ghép nhóm thu được ở câu a. Giá trị nào là giá trị chính xác? Giá trị nào là giá trị xấp xỉ?
## 3.2. Thu nhập theo tháng (đơn vị: triệu đồng) của người lao động ở hai nhà máy như sau:

<table><thead><tr><th>Thu nhập</th><th>[5; 8)</th><th>[8; 11)</th><th>[11; 14)</th><th>[14; 17)</th><th>[17; 20)</th></tr></thead><tbody><tr><td>Số người của nhà máy A</td><td>20</td><td>35</td><td>45</td><td>35</td><td>20</td></tr><tr><td>Số người của nhà máy B</td><td>17</td><td>23</td><td>30</td><td>23</td><td>17</td></tr></tbody></table>
Tính mức thu nhập trung bình của người lao động ở hai nhà máy trên. Dựa vào khoảng tức phân vị, hãy xác định xem mức thu nhập của người lao động ở nhà máy nào biến động nhiều hơn.
## 3.3. Bảng sau đây cho biết chiều cao của các học sinh lớp 12A và 12B.

<table><thead><tr><th>Chiều cao (cm)</th><th>[145; 150)</th><th>[150; 155)</th><th>[155; 160)</th><th>[160; 165)</th><th>[165; 170)</th><th>[170; 175)</th></tr></thead><tbody><tr><td>Số học sinh của lớp 12A</td><td>1</td><td>0</td><td>15</td><td>12</td><td>10</td><td>5</td></tr><tr><td>Số học sinh của lớp 12B</td><td>0</td><td>0</td><td>17</td><td>10</td><td>9</td><td>6</td></tr></tbody></table>
- a) Tìm khoảng biến thiên, khoảng tức phân vị cho các mẫu số liệu ghép nhóm về chiều cao của học sinh lớp 12A, 12B.
- b) Để so sánh độ phân tán về chiều cao của học sinh hai lớp này ta nên dùng khoảng biến thiên hay khoảng tức phân vị? Vì sao?
---
*79*

Bài 10
PHƯƠNG SAI VÀ ĐỘ LỆCH CHUẤN
## THUẬT NGỮ

- Phương sai
- Độ lệch chuẩn
## KIẾN THỨC, KĨ NĂNG

- Tính phương sai, độ lệch chuẩn của mẫu số liệu ghép nhóm.
- Hiểu ý nghĩa, vai trò của phương sai, độ lệch chuẩn trong việc đo mức độ phân tán.
Để xác định độ ổn định của một máy đo độ ẩm không khí, người ta dùng máy này để đo 20 lần. Nếu độ lệch chuẩn của mẫu số liệu đo lớn hơn 0,15 thì người ta sẽ đưa máy đo đi sửa chữa. Trong một lần lấy mẫu, kĩ thuật viên có được mẫu số liệu ghép nhóm sau:
<table><tr><td>Độ ẩm (%)</td><td>[52; 52,1)</td><td>[52,1; 52,2)</td><td>[52,2; 52,3)</td><td>[52,3; 52,4)</td><td>[52,4; 52,5)</td></tr><tr><td>Tần số</td><td>1</td><td>5</td><td>8</td><td>4</td><td>2</td></tr></table>
Liệu có cần đưa máy đo này đi sửa chữa hay không?
## 1. PHƯƠNG SAI VÀ ĐỘ LỆCH CHUẤN

»**HĐ1.** Trở lại bài toán trong tình huống mở đầu. Gọi $x_1, \dots, x_{20}$ là các kết quả đo (mẫu số liệu gốc).
a) Có thể tính được chính xác phương sai và độ lệch chuẩn của mẫu số liệu gốc hay không?
b) Thảo luận và đề xuất ước lượng cho phương sai và độ lệch chuẩn của mẫu số liệu gốc.
Xét mẫu số liệu ghép nhóm cho bởi Bảng 3.1.
- Phương sai của mẫu số liệu ghép nhóm, kí hiệu là $s^2$, là một số được tính theo công thức sau:
$$
s^2 = \frac{m_1(x_1 - \bar{x})^2 + \dots + m_k(x_k - \bar{x})^2}{n};
$$

trong đó, $n = m_1 + \dots + m_k$; $x_i = \frac{a_i + a_{i+1}}{2}$ với $i = 1, 2, \dots, k$ là giá trị đại diện cho nhóm
$[a_i; a_{i+1}]$ và $\bar{x} = \frac{m_1x_1 + \dots + m_kx_k}{n}$ là số trung bình của mẫu số liệu ghép nhóm.
- Độ lệch chuẩn của mẫu số liệu ghép nhóm, kí hiệu là $s$, là căn bậc hai số học của phương sai của mẫu số liệu ghép nhóm, tức là $s = \sqrt{s^2}$.
Nhận xét. Ta có thể tính phương sai theo công thức: $s^2 = \frac{1}{n}(m_1 \cdot x_1^2 + \dots + m_k \cdot x_k^2) - (\bar{x})^2$.
Độ lệch chuẩn có cùng đơn vị với đơn vị của mẫu số liệu.
---
*80*

**Ý nghĩa.** Phương sai, độ lệch chuẩn của mẫu số liệu ghép nhóm là các xấp xỉ cho phương sai, độ lệch chuẩn của mẫu số liệu gốc. chúng được dùng để đo mức độ phân tán của mẫu số liệu ghép nhóm xung quanh số trung bình của mẫu số liệu đó. Phương sai, độ lệch chuẩn càng lớn thì mẫu số liệu càng phân tán.
**Chú ý.** Người ta còn sử dụng các đại lượng sau để đo mức độ phân tán của mẫu số liệu ghép nhóm:
$$
\hat{s}^2 = \frac{m_1(x_1 - \bar{x})^2 + \dots + m_k(x_k - \bar{x})^2}{n-1}, \quad \hat{s} = \sqrt{\hat{s}^2}.
$$

>> **Ví dụ 1.** Người ta theo dõi sự thay đổi cân nặng, được tính bằng hiệu cân nặng trước và sau ba tháng áp dụng chế độ ăn kiêng của một số người cho kết quả như sau:
<table><tr><td>Thay đổi cân nặng (kg)</td><td>[-1; 0)</td><td>[0; 1)</td><td>[1; 2)</td><td>[2; 3)</td><td>[3; 4)</td></tr><tr><td>Số người nam</td><td>2</td><td>3</td><td>5</td><td>3</td><td>2</td></tr><tr><td>Số người nữ</td><td>2</td><td>7</td><td>12</td><td>7</td><td>2</td></tr></table>
Tính số trung bình, phương sai, độ lệch chuẩn và nhận xét về sự thay đổi cân nặng của người nam, người nữ sau ba tháng áp dụng chế độ ăn kiêng.
## Giải

Chọn giá trị đại diện cho các nhóm số liệu, ta có:
<table><tr><td>Giá trị đại diện</td><td>-0,5</td><td>0,5</td><td>1,5</td><td>2,5</td><td>3,5</td></tr><tr><td>Số người nam</td><td>2</td><td>3</td><td>5</td><td>3</td><td>2</td></tr><tr><td>Số người nữ</td><td>2</td><td>7</td><td>12</td><td>7</td><td>2</td></tr></table>
Tổng số người nam là: $n_1 = 2 + 3 + 5 + 3 + 2 = 15$.
Tổng số người nữ là: $n_2 = 2 + 7 + 12 + 7 + 2 = 30$.
Thay đổi cân nặng trung bình của người nam là:
$$
\bar{x}_1 = \frac{1}{15} [2 \cdot (-0,5) + 3 \cdot 0,5 + 5 \cdot 1,5 + 3 \cdot 2,5 + 2 \cdot 3,5] = 1,5 (\text{kg}).
$$

Thay đổi cân nặng trung bình của người nữ là:
$$
\bar{x}_2 = \frac{1}{30} [2 \cdot (-0,5) + 7 \cdot 0,5 + 12 \cdot 1,5 + 7 \cdot 2,5 + 2 \cdot 3,5] = 1,5 (\text{kg}).
$$

Phương sai và độ lệch chuẩn của mẫu số liệu về thay đổi cân nặng của người nam là:
$$
s_1^2 = \frac{1}{15} [2 \cdot (-0,5)^2 + 3 \cdot 0,5^2 + 5 \cdot 1,5^2 + 3 \cdot 2,5^2 + 2 \cdot 3,5^2] - 1,5^2 \approx 1,21^2; s_1 \approx 1,21.
$$

Phương sai và độ lệch chuẩn của mẫu số liệu về thay đổi cân nặng của người nữ là:
$$
s_2^2 = \frac{1}{30} [2 \cdot (-0,5)^2 + 7 \cdot 0,5^2 + 12 \cdot 1,5^2 + 7 \cdot 2,5^2 + 2 \cdot 3,5^2] - 1,5^2 \approx 2,06^2; s_2 \approx 2,06.
$$

Như vậy, sau ba tháng áp dụng chế độ ăn kiêng này, về trung bình sự thay đổi cân nặng của nam và nữ là như nhau. Tuy nhiên, sự biến động về thay đổi cân nặng của nữ nhiều hơn so với của nam.
---
*81*

Luyên tập 1. Một vận động viên luyện tập chạy cự li 100 m đã ghi lại kết quả luyện tập như sau:
<table><tr><td>Thời gian (giây)</td><td>[10,2; 10,4)</td><td>[10,4; 10,6)</td><td>[10,6; 10,8)</td><td>[10,8; 11)</td></tr><tr><td>Số vận động viên</td><td>3</td><td>7</td><td>8</td><td>2</td></tr></table>
Tìm phương sai và độ lệch chuẩn của mẫu số liệu ghép nhóm này. Phương sai và độ lệch chuẩn cho biết điều gì?
Vận dụng. Hãy tính độ lệch chuẩn của mẫu số liệu ghép nhóm cho bài toán trong tình huống mở đâu và cho biết có cần đưa máy đi sửa chữa hay không.
## 2. SỬ DỤNG PHƯƠNG SAI, ĐỘ LỆCH CHUẢN ĐO ĐỘ RỦI RO

Trong tài chính, người ta có nhiều cách để đo độ rủi ro của một phương án đâu tư. Một trong các cách đó là sử dụng độ lệch chuẩn của lợi nhuận thu được theo phương án đâu tư. độ lệch chuẩn càng lớn thì phương án đâu tư càng rủi ro.
Ví dụ 2. Anh An đâu tư số tiền bằng nhau vào hai lĩnh vực kinh doanh A, B. Anh An thống kê số tiền thu được mỗi tháng trong vòng 60 tháng theo mỗi lĩnh vực cho kết quả như sau:
<table><tr><td>Số tiền (triệu đồng)</td><td>[5; 10)</td><td>[10; 15)</td><td>[15; 20)</td><td>[20; 25)</td><td>[25; 30)</td></tr><tr><td>Số tháng đâu tư vào lĩnh vực A</td><td>5</td><td>10</td><td>30</td><td>10</td><td>5</td></tr><tr><td>Số tháng đâu tư vào lĩnh vực B</td><td>20</td><td>5</td><td>10</td><td>5</td><td>20</td></tr></table>
So sánh giá trị trung bình và độ lệch chuẩn của số tiền thu được mỗi tháng khi đâu tư vào mỗi lĩnh vực A, B. Đầu tư vào lĩnh vực nào “rủi ro” hơn?
###

Chọn giá trị đại diện cho các nhóm số liệu ta có:
<table><tr><td>Giá trị đại diện</td><td>7,5</td><td>12,5</td><td>17,5</td><td>22,5</td><td>27,5</td></tr><tr><td>Số tháng đâu tư vào lĩnh vực A</td><td>5</td><td>10</td><td>30</td><td>10</td><td>5</td></tr><tr><td>Số tháng đâu tư vào lĩnh vực B</td><td>20</td><td>5</td><td>10</td><td>5</td><td>20</td></tr></table>
Số tiền trung bình thu được khi đâu tư vào các lĩnh vực A, B tương ứng là:
$$
\bar{x}_A = \frac{1}{60}(5 \cdot 7,5 + \dots + 5 \cdot 27,5) = 17,5 \text{ (triệu đồng)};
$$

$$
\bar{x}_B = \frac{1}{60}(20 \cdot 7,5 + \dots + 20 \cdot 27,5) = 17,5 \text{ (triệu đồng)}.
$$

Như vậy, về trung bình đâu tư vào các lĩnh vực A, B số tiền thu được hàng tháng như nhau.
Độ lệch chuẩn của số tiền thu được hàng tháng khi đâu tư vào các lĩnh vực A, B tương ứng là:
$$
s_A = \sqrt{\frac{1}{60}(5 \cdot 7,5^2 + \dots + 5 \cdot 27,5^2) - (17,5)^2} = 5;
$$

$$
s_B = \sqrt{\frac{1}{60}(20 \cdot 7,5^2 + \dots + 20 \cdot 27,5^2) - (17,5)^2} \approx 8,42.
$$

---
*82*

Như vậy, độ lệch chuẩn của mẫu số liệu về số tiền thu được hàng tháng khi đâu tư vào lĩnh vực B cao hơn khi đâu tư vào lĩnh vực A. Người ta nói rằng, đâu tư vào lĩnh vực B là "rủi ro" hơn.
Ví dụ sau cho thấy không phải lúc nào ta cũng có thể dùng độ lệch chuẩn của lợi nhuận thu được để so sánh độ rủi ro của các phương án đâu tư.
Ví dụ 3. Thống kê lợi nhuận hàng tháng (đơn vị: triệu đồng) trong 20 tháng của hai nhà đâu tư được cho như sau:
<table><tr><td>Lợi nhuận</td><td>[10; 20)</td><td>[20; 30)</td><td>[30; 40)</td><td>[40; 50)</td><td>[50; 60)</td></tr><tr><td>Số tháng</td><td>2</td><td>4</td><td>8</td><td>4</td><td>2</td></tr></table>
> *Bảng 3.2. Lợi nhuận theo tháng của nhà đâu tư nhỏ*

<table><tr><td>Lợi nhuận</td><td>[510; 520)</td><td>[520; 530)</td><td>[530; 540)</td><td>[540; 550)</td><td>[550; 560)</td></tr><tr><td>Số tháng</td><td>4</td><td>3</td><td>6</td><td>3</td><td>4</td></tr></table>
> *Bảng 3.3. Lợi nhuận theo tháng của nhà đâu tư lớn*

Tính độ lệch chuẩn của hai mẫu số liệu ghép nhóm trên. Có nên dựa vào độ lệch chuẩn để so sánh độ rủi ro của hai nhà đâu tư này không?
## Giải

Chọn điểm đại diện cho các nhóm số liệu ta tính được các số đặc trưng như sau:
Lợi nhuận trung bình một tháng của các nhà đâu tư tương ứng là:
$$
\bar{x}_A = \frac{1}{20}(2 \cdot 15 + \dots + 2 \cdot 55) = 35 \text{ (triệu đồng); } \bar{x}_B = \frac{1}{20}(4 \cdot 515 + \dots + 4 \cdot 555) = 535 \text{ (triệu đồng).}
$$

Độ lệch chuẩn của lợi nhuận hàng tháng của hai nhà đâu tư tương ứng là:
$$
s_A = \sqrt{\frac{1}{20}(2 \cdot 15^2 + \dots + 2 \cdot 55^2) - (35)^2} \approx 10,95;
$$

$$
s_B = \sqrt{\frac{1}{20}(4 \cdot 515^2 + \dots + 4 \cdot 555^2) - (535)^2} \approx 13,78.
$$

Độ lệch chuẩn cho lợi nhuận hàng tháng của nhà đâu tư lớn cao hơn của nhà đâu tư nhỏ. Lợi nhuận trung bình của hai nhà đâu tư khác nhau rất nhiều, do đó ta không nên dùng độ lệch chuẩn để so sánh mức độ rủi ro của hai nhà đâu tư này.
Nhận xét. Ta không nên dùng phương sai hay độ lệch chuẩn để so sánh độ rủi ro của hai phương án đâu tư khi lợi nhuận trung bình của hai phương án đâu tư này khác nhau rất nhiều.
## Em có biết?

Để so sánh độ phân tán của hai mẫu số liệu khi đơn vị đo trên hai mẫu số liệu khác nhau hoặc giá trị trung bình của hai mẫu số liệu này khác nhau rất nhiều người ta dùng hệ số biến thiên CV (Coefficient of Variation). Hệ số biến thiên được tính theo công thức:
$$
CV = \frac{s}{\bar{x}},
$$

trong đó s là độ lệch chuẩn và $\bar{x}$ là số trung bình của mẫu số liệu.
---
*83*

## BÀI TẬP

- 3.4. Kiểm tra khối lượng của 30 bao xi măng (đơn vị: kg) được chọn ngẫu nhiên trước khi xuất xưởng cho kết quả như sau:
49,5 51,1 50,8 50,2 48,7 49,6 51,3 51,4 50,1 50,5 48,9 49,3 50,7 48,8 49,8 48,8 51,2 50,4 50,0 51,2 51,4 48,7 51,2 50,6 50,9 49,2 50,7 51,1 48,6 49,6.
- a) Thay dấu "?" bằng số thích hợp để hoàn thiện mẫu số liệu ghép nhóm sau.
<table><tr><td>Nhóm số liệu</td><td>[48,5; 49)</td><td>[49; 49,5)</td><td>[49,5; 50)</td><td>[50; 50,5)</td><td>[50,5; 51)</td><td>[51; 51,5)</td></tr><tr><td>Số bao xi măng</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td></tr></table>
- b) Tính phương sai và độ lệch chuẩn của mẫu số liệu gốc và mẫu số liệu ghép nhóm. Giá trị nào là giá trị chính xác? Giá trị nào là giá trị xấp xỉ?
- 3.5. Tuổi thọ của một số linh kiện điện tử (đơn vị: năm) được sản xuất bởi hai phân xưởng được cho như sau:
<table><tr><td>Tuổi thọ (năm)</td><td>[1,5; 2)</td><td>[2; 2,5)</td><td>[2,5; 3)</td><td>[3; 3,5)</td><td>[3,5; 4)</td></tr><tr><td>Số linh kiện của phân xưởng 1</td><td>4</td><td>9</td><td>13</td><td>8</td><td>6</td></tr><tr><td>Số linh kiện của phân xưởng 2</td><td>2</td><td>8</td><td>20</td><td>7</td><td>3</td></tr></table>
Tính phương sai và độ lệch chuẩn của mỗi mẫu số liệu ghép nhóm và nhận xét về độ phân tán của tuổi thọ các linh kiện điện tử được sản xuất bởi mỗi phân xưởng.
- 3.6. Một nhóm 20 học sinh dùng một thiết bị đo đường kính của một nhân tế bảo cho kết quả như sau:
<table><tr><td>Kết quả đo (µm)</td><td>[4,5; 5)</td><td>[5; 5,5)</td><td>[5,5; 6)</td><td>[6; 6,5)</td></tr><tr><td>Số học sinh</td><td>3</td><td>8</td><td>7</td><td>2</td></tr></table>
- a) Tính số trung bình và độ lệch chuẩn của mẫu số liệu ghép nhóm trên.
- b) Số trung bình và độ lệch chuẩn cho biết thông tin gì?
- 3.7. Thời gian chạy tập luyện cự li 100 m của hai vận động viên được cho trong bảng sau:
<table><tr><td>Thời gian (giây)</td><td>[10; 10,3)</td><td>[10,3; 10,6)</td><td>[10,6; 10,9)</td><td>[10,9; 11,2)</td></tr><tr><td>Số lần chạy của A</td><td>2</td><td>10</td><td>5</td><td>3</td></tr><tr><td>Số lần chạy của B</td><td>3</td><td>7</td><td>9</td><td>6</td></tr></table>
Dựa trên độ lệch chuẩn của các mẫu số liệu ghép nhóm, hãy cho biết vận động viên nào có thành tích luyện tập ổn định hơn.
- 3.8. Có nên dùng phương sai (hoặc độ lệch chuẩn) để so sánh độ phân tán của hai mẫu số liệu ghép nhóm trong mỗi trường hợp sau không? Tại sao?
- a) Các mẫu số liệu ghép nhóm về điểm thi tốt nghiệp môn Toán của học sinh hai trường trung học phổ thông có chất lượng tương đương.
- b) Các mẫu số liệu ghép nhóm về doanh thu của 100 cửa hàng bán lẻ và doanh thu của 100 siêu thị.
---
*84*

BÀI TẬP CUỐI CHƯƠNG III
## A - TRẮC NGHIỆM

Sử dụng dữ kiện sau để trả lời câu hỏi trong các bài tập từ 3.9 đến 3.13.
Một vường thú ghi lại tuổi thọ (đơn vị: năm) của 20 con hổ và thu được kết quả như sau:
<table><tr><td>Tuổi thọ</td><td>[14; 15)</td><td>[15; 16)</td><td>[16; 17)</td><td>[17; 18)</td><td>[18; 19)</td></tr><tr><td>Số con hổ</td><td>1</td><td>3</td><td>8</td><td>6</td><td>2</td></tr></table>
- 3.9. Khoảng biến thiên của mẫu số liệu ghép nhóm này là
- A. 3.
- B. 4.
- C. 5.
- D. 6.
- 3.10. Nhóm chứa tức phân vị thứ nhất là
- A. [14; 15).
- B. [15; 16).
- C. [16; 17).
- D. [17; 18).
- 3.11. Nhóm chứa tức phân vị thứ ba là
- A. [15; 16).
- B. [16; 17).
- C. [17; 18).
- D. [18; 19).
- 3.12. Số đặc trưng nào không sử dụng thông tin của nhóm số liệu đâu tiên và nhóm số liệu cuối cùng?
- A. Khoảng biến thiên.
- B. Khoảng tức phân vị.
- C. Phương sai.
- D. Độ lệch chuẩn.
- 3.13. Nếu thay tất cả các tần số trong mẫu số liệu ghép nhóm trên bằng 4 thì số đặc trưng nào sau đây không thay đổi?
- A. Khoảng biến thiên.
- B. Khoảng tức phân vị.
- C. Phương sai.
- D. Độ lệch chuẩn.
---
*85*

## B - TỰ LUẬN

- 3.14. Để đánh giá chất lượng một loại pin điện thoại mới, người ta ghi lại thời gian nghe nhạc liên tục của điện thoại được sạc đầy pin cho đến khi hết pin cho kết quả như sau:
<table><tr><td>Thời gian (giờ)</td><td>[5; 5,5)</td><td>[5,5; 6)</td><td>[6; 6,5)</td><td>[6,5; 7)</td><td>[7; 7,5)</td></tr><tr><td>Số chiếc điện thoại (tần số)</td><td>2</td><td>8</td><td>15</td><td>10</td><td>5</td></tr></table>
Tính khoảng biến thiên, khoảng tử phân vị và độ lệch chuẩn của mẫu số liệu ghép nhóm trên.
- 3.15. Người ta ghi lại tiền lãi (đơn vị: triệu đồng) của một số nhà đâu tư (với số tiền đâu tư như nhau), khi đâu tư vào hai lĩnh vực A, B cho kết quả như sau:
<table><tr><td>Tiền lãi</td><td>[5; 10)</td><td>[10; 15)</td><td>[15; 20)</td><td>[20; 25)</td><td>[25; 30)</td></tr><tr><td>Số nhà đâu tư vào lĩnh vực A</td><td>2</td><td>5</td><td>8</td><td>6</td><td>4</td></tr><tr><td>Số nhà đâu tư vào lĩnh vực B</td><td>8</td><td>4</td><td>2</td><td>5</td><td>6</td></tr></table>
- a) Về trung bình, đâu tư vào lĩnh vực nào lại tiền lãi cao hơn?
- b) Tính độ lệch chuẩn cho các mẫu số liệu về tiền lãi của các nhà đâu tư ở hai lĩnh vực này và giải thích ý nghĩa của các số thu được.
- 3.16. Thành tích môn nhây cao của các vận động viên tại một giải điền kinh dành cho học sinh trung học phổ thông như sau:
<table><tr><td>Mức xà (cm)</td><td>[170; 172)</td><td>[172; 174)</td><td>[174; 176)</td><td>[176; 180)</td></tr><tr><td>Số vận động viên</td><td>3</td><td>10</td><td>6</td><td>1</td></tr></table>
- a) Tính các số đặc trưng đo mức độ phân tán của mẫu số liệu ghép nhóm trên.
- b) Độ phân tán của mẫu số liệu cho biết điều gì?
- 3.17. Trong bài thực hành đo hiệu điện thế của mạch điện, An và Bình đã dùng hai vôn kế khác nhau để đo, mỗi bạn tiến hành đo 10 lần cho kết quả như sau:
<table><tr><td>Hiệu điện thế đo được (Vôn)</td><td>[3,85; 3,90)</td><td>[3,90; 3,95)</td><td>[3,95; 4,00)</td><td>[4,00; 4,05)</td></tr><tr><td>Số lần An đo</td><td>1</td><td>6</td><td>2</td><td>1</td></tr><tr><td>Số lần Bình đo</td><td>1</td><td>3</td><td>4</td><td>2</td></tr></table>
Tính độ lệch chuẩn của các mẫu số liệu ghép nhóm cho kết quả đo của An và Bình. Từ đó kết luận xem vôn kế của bạn nào cho kết quả đo ổn định hơn.
---
*86*

HOẠT ĐỘNG THỰC HÀNH TRẢI NGHIỆM
## KHẢO SÁT VÀ VỀ ĐỒ THỊ HÀM SỐ VỚI PHẦN MỀM GEOGEBRA

## MỤC TIÊU

Sử dụng phần mềm GeoGebra để khảo sát và vẽ đồ thị hàm số, đặc biệt đối với những hàm số phức tap.
Khởi động phần mềm GeoGebra, chọn Complex Adaptive System (CAS) để thực hiện tính toán đạo hàm, tìm cực trị, tìm giá trị lớn nhất (GTLN), giá trị nhỏ nhất (GTNN) của hàm số và tìm các đường tiệm cận của đồ thị hàm số; chọn Graphics 2 để vẽ đồ thị của hàm số.
## 1. TÍNH ĐẠO HÀM CỦA HÀM SỐ

## a) Tính đạo hàm của hàm số trên một khoảng

Để tính đạo hàm của hàm số trên một khoảng, ta dùng lệch Derivative (<hàm số>), kết quả sẽ được intelecti ngay bên dưới.
$$
\begin{array}{l} 1 \quad \text{Derivative}(x^5 - 4x^3 + 2x - 3) \\ \rightarrow \quad 5x^4 - 12x^2 + 2 \end{array}
$$

## b) Tính đạo hàm của hàm số tại một điểm

Trước tiên, ta dùng lệch Derivative (<hàm số>) để tính đạo hàm của hàm số trên tập xác định của hàm số đó.
Nhấn nút ở đâu lệch, lúc này tên của hàm số được phần mềm đặt tự động. Sau đó, để tính đạo hàm của hàm số tại một điểm xác định, ta thay giá trị của biến vào hàm đạo hàm của hàm số đó, kết quả sẽ được intelecti ngay bên dưới.
$$
\begin{array}{l} 1 \quad f(x) := \text{Derivative}(x^5 - 4x^3 + 2x - 3) \\ \rightarrow \quad f(x) := 5x^4 - 12x^2 + 2 \\ 2 \quad f(2) \\ \rightarrow \quad 34 \end{array}
$$

---
*87*

### c) Tính đạo hàm cấp cao của hàm số

Để tính đạo hàm cấp $n$ của hàm số trên một khoảng xác định, ta dùng lệnh Derivative (<hàm số>, <số cấp>), kết quả sẽ được hiện thị ngay bên dưới.
$$
\begin{array}{l} 1 \quad \text{Derivative}(x^5 - 4x^3 + 2x - 3, 3) \\ \quad \rightarrow \quad 60x^2 - 24 \end{array}
$$

Cho hàm số $y = f(x)$ có đạo hàm cấp $n-1$, kí hiệu là $f^{(n-1)}(x)$ ($n \in \mathbb{N}$, $n > 1$). Nếu $f^{(n-1)}(x)$ có đạo hàm thì đạo hàm của nó được gọi là đạo hàm cấp $n$ của $f(x)$, kí hiệu là $f^{(n)}(x)$.
$$
f^{(n)}(x) = (f^{(n-1)}(x))'
$$

## 2. TÌM CỰC TRỊ, GIÁ TRỊ LỚN NHẤT, GIÁ TRỊ NHỎ NHẤT (NẾU CÓ) CỦA HÀM SỐ

### a) Tìm cực trị của hàm số

Để tìm cực trị của hàm số, ta dùng lệnh Extremum (<hàm số>), kết quả sẽ được hiện thị ngay bên dưới, dưới dạng toạ độ các điểm cực trị của đồ thị hàm số.
$$
\begin{array}{l} 1 \quad \text{Extremum}(2x^3 + 3x^2 - 36x - 10) \\ \quad \rightarrow \quad \{(-3, 71), (2, -54)\} \end{array}
$$

Ngoài ra ta có thể dùng lệnh Extremum (<hàm số>, <giá trị của a>, <giá trị của b>) để tìm cực trị của hàm số đã cho trên đoạn $[a; b]$.
$$
\begin{array}{l} 1 \quad \text{Extremum}(x^4 + 2x^2 - 3, -5, 7) \\ \quad \rightarrow \quad (0, -3) \end{array}
$$

$$
\begin{array}{l} 1 \quad \text{Extremum}(x^4 + 2x^2 - 3, -5, 0) \\ \quad \rightarrow \quad (?, ?) \end{array}
$$

Kết quả bên có nghĩa: hàm số đã cho không có cực trị nào trên khoảng $(-5; 0)$.
**Chú ý.** Ta có thể quan sát hình để có hình ảnh trực quan bằng cách chọn View $\rightarrow$ Graphics 2.
Để xác định cực trị là cực đại hay cực tiểu, ta có thể dùng đồ thị hàm số để kết luận điểm cực trị là điểm cực đại hay điểm cực tiểu.
### b) Tìm giá trị lớn nhất, giá trị nhỏ nhất (nếu có) của hàm số (trên khoảng, đoạn, tập xác định)

Để tìm giá trị lớn nhất của hàm số trên một đoạn $[a; b]$ cho trước, ta dùng lệnh Max (<hàm số>, <a>, <b>); kết quả trả về sẽ là toạ độ của một điểm, tung độ của điểm đó chính là giá trị lớn nhất cần tìm.
$$
\begin{array}{l} 1 \quad \text{Max}(x^4 - 3x^2 + 2, 0, 3) \\ \quad \rightarrow \quad (3, 56) \end{array}
$$

Kết quả bên có nghĩa: Hàm số đã cho có giá trị lớn nhất trên đoạn $[0; 3]$ là 56, đạt tại $x = 3$.
---
*88*

Tương tự, để tìm giá trị nhỏ nhất của hàm số trên một đoạn $[a; b]$ cho trước, ta dùng lệch Min ($<\text{hàm số}>$, $<a>$, $<b>$); kết quả trả về sẽ là toạ độ của một điểm, tung độ của điểm đó chính là giá trị nhỏ nhất cần tìm.
$$
\begin{array}{c} \text{1} \\ \bullet \\ \text{Min}(x^4 - 3x^2 + 2, 0, 3) \\ \rightarrow \left(\frac{\sqrt{6}}{2}, \frac{-1}{4}\right) \end{array}
$$

### 3. TÌM CÁC ĐƯỜNG TIỆM CẬN CỦA ĐỒ THỊ HÀM SỐ

Để tìm các đường tiệm cận của đồ thị hàm số đã cho, ta dùng lệch Asymptote ($<\text{hàm số}>$); kết quả sẽ được intelecti ngay bên dưới.
$$
\begin{array}{c} \text{1} \\ \bullet \\ \text{Asymptote}\left(\frac{x^2 - 4x + 5}{x - 3}\right) \\ \rightarrow \{y = x - 1, x = 3\} \end{array}
$$

Kết quả bên có nghĩa: Hàm số đã cho có 2 đường tiệm cận là tiệm cận xiên $y = x - 1$ và tiệm cận đứng $x = 3$.
$$
\begin{array}{c} \text{1} \\ \bullet \\ \text{Asymptote}\left((x - 2) \cdot \frac{x^2}{x - 2}\right) \\ \rightarrow \{\} \end{array}
$$

Kết quả bên có nghĩa: Hàm số đã cho không có đường tiệm cận.
### 4. VỀ ĐỒ THỊ HÀM SỐ

Khởi động GeoGebra và chọn View $\rightarrow$ Graphics 2 để vẽ đồ thị của hàm số. Khi đó, màn hình intelecti sẵn hệ trục toạ độ dạng dưới ô vuông.
#### a) Vẽ đồ thị của hàm đa thức (không cần vẽ tiệm cận)

Nhập hàm số vào ô lệch, màn hình sẽ intelecti đồ thị của hàm số cần vẽ (H.T.1).
> *Hình T.1*

---
*89*

## b) Vẽ đồ thị của hàm phân thức

- Bước 1. Vẽ tiêm cận của đồ thị hàm phân thức bằng cách sử dụng câu lệnh đã được giới thiệu trong Mục 3.
- Bước 2. Vẽ đồ thị hàm phân thức bằng cách nhập hàm số vào ô lệnh (H.T.2).
> *Hình T.2*

- Vẽ đồ thị của các hàm số khác
- Bước 1. Vẽ tiêm cận của đồ thị hàm số (nếu có) bằng cách sử dụng câu lệnh đã được giới thiệu ở Mục 3.
- Bước 2. Vẽ đồ thị của hàm số bằng cách nhập hàm số vào ô lệnh (H.T.3).
> *Hình T.3*

---
*90*

Chú ý. Nếu muốn sử dụng giao diện tiếng Việt, sau khi khởi động GeoGebra, chọn Options → Language → Vietnamese/Tiếng Việt. Khi đó, thay vì cú pháp lệnh tiếng Anh như trình bày ở trên, ta dùng cú pháp lệnh tiếng Việt tương ứng như trong bảng sau:
<table><thead><tr><td>Lệnh</td><td>Cú pháp lệnh tiếng Anh</td><td>Cú pháp lệnh tiếng Việt</td></tr></thead><tbody><tr><td>Tính đạo hàm cấp 1 của hàm số</td><td>Derivative (&lt;hàm số&gt;)</td><td>DaoHam (&lt;hàm số&gt;)</td></tr><tr><td>Tính đạo hàm cấp cao của hàm số</td><td>Derivative (&lt;hàm số&gt;, &lt;số cấp&gt;)</td><td>DaoHam (&lt;hàm số&gt;, &lt;số cấp&gt;)</td></tr><tr><td>Tìm cực trị của hàm số</td><td>Extremum (&lt;hàm số&gt;)</td><td>CucTri (&lt;hàm số&gt;)</td></tr><tr><td>Tìm cực trị của hàm số trên đoạn [a; b]</td><td>Extremum (&lt;hàm số&gt;, &lt;giá trị của a&gt;, &lt;giá trị của b&gt;)</td><td>CucTri (&lt;hàm số&gt;, &lt;giá trị của a&gt;, &lt;giá trị của b&gt;)</td></tr><tr><td>Tìm giá trị lớn nhất của hàm số trên đoạn [a; b]</td><td>Max (&lt;hàm số&gt;, &lt;a&gt;, &lt;b&gt;)</td><td>GTLN (&lt;hàm số&gt;, &lt;a&gt;, &lt;b&gt;)</td></tr><tr><td>Tìm giá trị nhỏ nhất của hàm số trên đoạn [a; b]</td><td>Min (&lt;hàm số&gt;, &lt;a&gt;, &lt;b&gt;)</td><td>GTNN (&lt;hàm số&gt;, &lt;a&gt;, &lt;b&gt;)</td></tr><tr><td>Tìm đường tiệm cận của đồ thị hàm số</td><td>Asymptote (&lt;hàm số&gt;)</td><td>TiemCan (&lt;hàm số&gt;)</td></tr></tbody></table>
## THỰC HÀNH

Sử dụng phần mềm GeoGebra thực hiện các yêu cầu sau:
- 1. Cho các hàm số đa thức sau:
(1) $y = 3x^2 + \sqrt{3}x + 1$;

(2) $y = x^3 - 6x^2 + 9$;

(3) $y = x^4 - 4x^2 + 3$.

- a) Tìm đạo hàm cấp một và đạo hàm cấp hai của các hàm số trên.
- b) Tìm tất cả các điểm cực trị của các hàm số trên.
- c) Vẽ đồ thị của các hàm số trên.
- 2. Cho các hàm số phân thức hữu tỉ sau:
(1) $y = \frac{x}{x + \sqrt{2}}$;

(2) $y = \frac{2x - 1}{x + 1}$;

(3) $y = \frac{x^2 - 2x - 8}{x - 1}$;

(4) $y = 5x + 1 + \frac{3}{2x - 3}$.

- a) Tìm đạo hàm cấp một của các hàm số trên.
- b) Tìm các đường tiệm cận của đồ thị các hàm số trên.
- c) Vẽ đồ thị của các hàm số trên.
- 3. Tìm giá trị lớn nhất và giá trị nhỏ nhất của các hàm số sau:
a) $y = x^3 - 3x^2 - 9x + 35$ trên đoạn $[-4; 4]$;

b) $y = -3x^4 + 4x^2 + \sqrt{2}$ trên đoạn $[-1; 1]$;

c) $y = x + \frac{\sqrt{5}}{x}$ trên đoạn $[1; 10]$;

d) $y = \sin 2x - x$ trên đoạn $[-\frac{\pi}{2}; \frac{\pi}{2}]$.

---
*91*

VỀ VECTƠ TỔNG CỦA BA VECTƠ TRONG KHÔNG GIAN BĂNG PHẦN MỀM GEOGEBRA
## MỤC TIÊU

Sử dụng phần mềm GeoGebra, vẽ vecto tổng của ba vecto cho trước.
Hoạt động: Lấy bốn điểm A, B, C, D trong không gian ba chiều và vẽ vecto $\vec{u} = \overline{AB} + \overline{AC} + \overline{AD}$.
Hướng dẫn thực hiện:
Bước 1. Mở phần mềm GeoGebra, vào mục Phối cảnh\Vẽ đồ họa 3D (H.T.4).
Bấm chuột trái, chọn “Hiển thị hệ trục toạ độ” để tắt phần Hiển thị hệ trục toạ độ (H.T.5).
> *Hình T.4*

> *Hình T.5*

Bước 2. Chọn công cụ “Điểm mới” để vẽ các điểm A, B, C, D trên mặt phẳng màu xám (H.T.6).
Chú ý. Ta có thể di chuyển các điểm bằng cách kích chuột phải vào điểm để hiện ra các mũi tên di chuyển 4 chiều và 2 chiều, sau đó di chuyển điểm theo hướng tương ứng với chiều�e ten.
> *Hình T.6*

Bước 3. Sử dụng công cụ vẽ vecto qua 2 điểm (H.T.7) để vẽ ba vecto $\overline{AB}$, $\overline{AC}$, $\overline{AD}$.
Bước 4. Sử dụng công cụ “Đường song song” (H.T.8) để vẽ các đường thẳng song song với các vecto $\overline{AB}$, $\overline{AC}$.
> *Hình T.8*

> *Hình T.7*

---
*92*

Xác định giao điểm $E$ của hai đường thẳng đó bằng công cụ “Giao điểm của 2 đối tượng”. Vẽ vecto $\overline{AE}$.
Theo nguyên tắc hình bình hành, ta có: $\overline{AE} = \overline{AB} + \overline{AC}$.
> *Hình T.9*

Bước 5. Sử dụng công cụ vẽ đường thẳng song song để vẽ các đường thẳng song song với các vecto $\overline{AD}$, $\overline{AE}$ và xác định giao điểm $F$ của hai đường thẳng đó.
> *Hình T.10*

Bước 6. Vẽ vecto $\overline{AF}$.
Theo nguyên tắc hình bình hành, ta có: $\overline{AF} = \overline{AE} + \overline{AD} = \overline{AB} + \overline{AC} + \overline{AD}$.
Vậy $\overline{AF}$ chính là vecto $\vec{u}$ cần dụng.
> *Hình T.11*

---
*93*

## # ĐỘ DÀI GANG TAY (GANG TAY CỦA BẠN DÀI BAO NHIÊU?)

## MỤC TIÊU

Thực hiện thu thập và phân tích dữ liệu để so sánh độ dài gang tay của hai nhóm học sinh nam và học sinh nữ trong lớp học.
Độ dài gang tay là một số đo của cơ thể. Các nhà sản xuất găng tay căn cứ vào đó để sản xuất các sản phẩm với kích thước khác nhau dùng trong y tế, thể thao, lao động,... Liệu chiều dài gang tay của nam giới có khác biệt so với nữ giới? Phân bố của chiều dài gang tay như thế nào?
Trong bài này, chúng ta sẽ thực hiện một phân tích nhỏ trong phạm vi lớp học để so sánh chiều dài gang tay của các bạn nam và các bạn nữ. Ta sẽ thu thập dữ liệu trên hai nhóm và so sánh thông qua tính toán những số đo thống kê mô tả đã học.
## 1. THU THẬP DỮ LIỆU

Chuẩn bị:
- Thước kẻ có vạch chia centimét;
- Bút, giấy.
Thực hiện:
- a) Cách đo độ dài gang tay như sau:
- Đặt thước trên bàn;
- Đưa ngón tay cái và ngón tay út của bàn tay phải lên phía trên thước;
- Đặt ngón cái tại điểm đánh dấu 0 cm;
- Dăn ngón út tối đa và xác định vị trí của đâu ngón út trên thước.
- b) Thu thập dữ liệu theo mẫu phiếu sau:
### Khảo sát về độ dài gang tay

Giới tính của bạn
- ○ Nu
- ○ Nam
Độ dài gang tay (đơn vị: cm) của bạn thuộc phạm vi nào sau đây?
- ○ [16; 17)
- ○ [17; 18)
- ○ [18; 19)
- ○ [19; 20)
- ○ [20; 21)
- ○ [21; 22)
- ○ [22; 23)
- ○ [23; 24)
Phiếu khảo sát có thể tạo trên Google biểu mẫu (Google form).
---
*94*

»» HĐ1. Lưu dữ liệu thu được vào bảng theo mẫu sau:
<table><thead><tr><td>Chiều dài gang tay (cm)</td><td>Nữ</td><td>Nam</td></tr></thead><tbody><tr><td>[16; 17)</td><td></td><td></td></tr><tr><td>[17; 18)</td><td></td><td></td></tr><tr><td>[18; 19)</td><td>\</td><td></td></tr><tr><td>[19; 20)</td><td>\</td><td></td></tr><tr><td>[20; 21)</td><td></td><td>\</td></tr><tr><td>[21; 22)</td><td></td><td></td></tr><tr><td>[22; 23)</td><td></td><td>\</td></tr><tr><td>[23; 24)</td><td></td><td></td></tr></tbody></table>
> *Bảng T.1. Kết quả đo gang tay của hai nhóm học sinh nữ và nam*

## 2. TÓM TẮT VÀ PHÂN TÍCH DỮ LIỆU

»» HĐ2. Lập bảng tần số ghép nhóm cho dữ liệu thu được trên từng nhóm theo mẫu sau đây và minh họa bằng biểu đồ tần số.
<table><thead><tr><td>Chiều dài gang tay (cm)</td><td>[16; 17)</td><td>[17; 18)</td><td>[18; 19)</td><td>[19; 20)</td><td>[20; 21)</td><td>[21; 22)</td><td>[22; 23)</td><td>[23; 24)</td></tr></thead><tbody><tr><td>Số học sinh nam</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td></tr><tr><td>Số học sinh nữ</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td></tr></tbody></table>
»» HĐ3. Sử dụng bảng tần số thu được ở HĐ2, em hãy:
- a) Tính độ dài gang tay trung bình của các học sinh nữ, học sinh nam trong lớp và so sánh.
- b) Tính phương sai, độ lệch chuẩn và từ đó tính hệ số biến thiên của độ dài gang tay của hai nhóm học sinh và so sánh.
»» HĐ4. Bảng tần số sau đây là dữ liệu thu được trên một lớp học. Hãy thực hiện HĐ3 cho mẫu số liệu này.
<table><thead><tr><td>Chiều dài gang tay (cm)</td><td>Số học sinh nữ</td><td>Số học sinh nam</td></tr></thead><tbody><tr><td>[16; 17)</td><td>3</td><td>0</td></tr><tr><td>[17; 18)</td><td>6</td><td>0</td></tr><tr><td>[18; 19)</td><td>17</td><td>1</td></tr><tr><td>[19; 20)</td><td>14</td><td>4</td></tr><tr><td>[20; 21)</td><td>2</td><td>8</td></tr><tr><td>[21; 22)</td><td>1</td><td>6</td></tr><tr><td>[22; 23)</td><td>0</td><td>3</td></tr><tr><td>[23; 24)</td><td>0</td><td>2</td></tr></tbody></table>
> *Bảng T.2*

---
*95*

## HĐ5. Góc công nghệ thông tin

Việc tính số trung bình, phương sai, độ lệch chuẩn của mẫu số liệu được cho trong bảng tần số ghép nhóm có thể thực hiện trên phần mềm bảng tính Excel. Sau đây là minh hoạ việc tính trên mẫu số liệu thu được của học sinh nữ trong bảng cho trong HĐ4.
Bước 1. Nhập các đâu mút trái, các đâu mút phải, tần số của các nhóm tương ứng vào các cột. Sau đó xác định điểm đại diện của từng nhóm (H.T.12).
> *Hình T.12*

Bước 2. Nhân tần số với điểm đại diện của từng nhóm và tính tổng bằng cách dùng hàm SUM (H.T.13).
> *Hình T.13*

---
*96*

Bước 3. Tính tổng các tần số và thực hiện tính số trung bình. Kết quả thu được số trung bình bằng 18,71 (H.T.14).
> *Hình T.14*

Bước 4. Để tính phương sai, độ lệch chuẩn, ta lần lượt lấy các điểm đại diện trừ đi số trung bình và bình phương kết quả (H.T.15).
> *Hình T.15*

---
*97*

Bước 5. Lần lượt lấy tần số nhân với các bình phương vừa tạo ra ở Bước 4, rồi lấy tổng các kết quả thu được (H.T.16).
> *Hình T.16*

Bước 6. Tính phương sai, độ lệch chuẩn (H.T.17).
> *Hình T.17*

Kết quả thu được, phương sai của mẫu số liệu là 1,10 và độ lệch chuẩn là 1,05.
## Em có biết?

Vào những năm 1990, Christopher Donison và David Steinbuhler đã lần đâu tiên giới thiệu loại bàn phím piano 7/8 và 15/16 giúp những người có độ dài gang tay nhỏ có trải nghiệm chơi đàn piano tốt hơn. Hai loại bàn phím này có độ dài mỗi quăng tám là 5,5 và 6,0 (inches) tương ứng (nhỏ hơn so với 6,5 inches của những chiếc đàn phổ biến lúc đó) và chúng được kí hiệu là DS5.5 và DS6.0. Ngoài ra họ còn giới thiệu bàn phím DS5.1 dành cho trẻ em. Việc này đã tạo ra tiêu chuẩn mới cho việc sản xuất bàn phím piano hiện đại.
(Theo dsstandardfoundation.org)
---
*98*

## BẢNG GIẢI THÍCH THUẬT NGỮ

<table><thead><tr><td>Thuật ngữ</td><td>Giải thích</td></tr></thead><tbody><tr><td>Cực trị của hàm số</td><td>Giá trị cực đại hoặc giá trị cực tiểu của hàm số</td></tr><tr><td>Điểm cực trị của đồ thị hàm số</td><td>Điểm $(x_0; f(x_0))$, trong đó $x_0$ là điểm cực trị của hàm số $f(x)$</td></tr><tr><td>Điểm cực trị của hàm số</td><td>Điểm cực trị của hàm số là giá trị của biến số mà tại đó hàm số đạt cực trị</td></tr><tr><td>Giá trị lớn nhất của hàm số</td><td>Số $M$ được gọi là giá trị lớn nhất của hàm số $y = f(x)$ trên tập $D$ nếu $f(x) \le M$ với mọi $x \in D$ và tồn tại $x_0 \in D$ sao cho $f(x_0) = M$</td></tr><tr><td>Giá trị nhỏ nhất của hàm số</td><td>Số $m$ được gọi là giá trị nhỏ nhất của hàm số $y = f(x)$ trên tập $D$ nếu $f(x) \ge m$ với mọi $x \in D$ và tồn tại $x_0 \in D$ sao cho $f(x_0) = m$</td></tr><tr><td>Góc giữa hai vecto trong không gian</td><td>Góc $\widehat{AOB}$, trong đó $\overline{OA}$ và $\overline{OB}$ là hai vecto chung gốc và lần lượt bằng hai vecto khác $\vec{O}$ đã cho</td></tr><tr><td>Hệ toạ độ trong không gian</td><td>Hệ gồm ba trục vuông góc với nhau từng đối một với ba vecto đơn vị trên ba trục</td></tr><tr><td>Khảo sát hàm số</td><td>Việc tìm tập xác định, xét chiều biến thiên, tìm cực trị, tìm các giới hạn đặc biệt của hàm số đó và thể hiện các kết quả này trong bảng biến thiên</td></tr><tr><td>Khoảng biến thiên của mẫu số liệu ghép nhóm</td><td>Hiệu số giữa giá trị lớn nhất có thể và giá trị nhỏ nhất có thể của các giá trị trong mẫu số liệu</td></tr><tr><td>Quy tắc hình</td><td>Tổng của ba vecto là ba cạnh cùng xuất phát từ một định của hình bằng vecto đường chéo của hình xuất phát từ định đó</td></tr><tr><td>Tiệm cận đứng</td><td>Đường thẳng $x = x_0$ gọi là tiệm cận đứng của đồ thị hàm số $y = f(x)$ nếu một trong các điều kiện sau được thoả mãn:<br>$\lim_{x \to x_0^+} f(x) = +\infty$; $\lim_{x \to x_0^-} f(x) = -\infty$; $\lim_{x \to x_0^+} f(x) = -\infty$; $\lim_{x \to x_0^-} f(x) = +\infty$</td></tr><tr><td>Tiệm cận ngang</td><td>Đường thẳng $y = y_0$ gọi là tiệm cận ngang của đồ thị hàm số $y = f(x)$ nếu $\lim_{x \to +\infty} f(x) = y_0$ hoặc $\lim_{x \to -\infty} f(x) = y_0$</td></tr><tr><td>Tiệm cận xiên</td><td>Đường thẳng $y = ax + b (a \neq 0)$ gọi là tiệm cận xiên của đồ thị hàm số $y = f(x)$ nếu<br>$\lim_{x \to +\infty} [f(x) - (ax + b)] = 0$ hoặc $\lim_{x \to -\infty} [f(x) - (ax + b)] = 0$</td></tr><tr><td>Vecto đơn vị (của trục)</td><td>Vecto có hướng trùng với hướng của trục và có độ dài bằng 1</td></tr></tbody></table>
---
*100*

Nhà xuất bản Giáo dục Việt Nam xin trân trọng cảmony các tác giả có tác phẩm, tư liệu được sử dụng, trích dẫn trong cuốn sách này.
## Chịu trách nhiệm xuất bản:

Tổng Giám đốc HOÀNG LÊ BÁCH
## Chịu trách nhiệm nội dung:

Tổng biên tập PHẠM VĨNH THÁI
Biên tập nội dung: HOÀNG THỊ THANH – LƯU THẾ SƠN
Biên tập mĩ thuật: NGUYỄN BÍCH LA
Thiết kế sách: NGUYỄN BÁ HOÀN
Trình bày bìa: NGUYỄN BÍCH LA
Minh hoạ: BÙI VIỆT DUY
Sửa bản in: VỮ THỊ THANH TÂM – TẠ THỊ HƯỜNG
Chế bản: CTCP MĨ THUẬT VÀ TRUYỀN THÔNG
Bản quyền © (2024) thuộc Nhà xuất bản Giáo dục Việt Nam.
Xuất bản phẩm đã đăng kí quyền tác giả. Tất cả các phần của nội dung cuốn sách này đều không được sao chép, lưu trữ, chuyển thể dưới bất kì hình thức nào khi chưa có sự cho phép bằng văn bản của Nhà xuất bản Giáo dục Việt Nam.
## TOÁN 12 – TẬP MỘT

Mã số: ...
In ... bản, (QĐ ...) khô 19 x 26,5 cm.
Đơn vị in: ...
Cơ sở in: ...
Số ĐKXB: .../CXBIPH/.../GD.
Số QĐXB: .../QĐ - GD - HN ngày ... tháng ... năm ...
In xong và nộp lưu chiếu tháng ... năm 20...
Mã số ISBN: Tập một: 978-604-0-...
Tập hai: 978-604-0-...
HUÂN CHƯƠNG HỒ CHÍ MINH
## BỘ SÁCH GIÁO KHOA LỚP 12 – KẾT NỐI TRI THỨC VỚI CUỘC SỐNG

- 1. Ngữ văn 12, tập một
- 2. Ngữ văn 12, tập hai
- 3. Chuyên đề học tập Ngữ văn 12
- 4. Toán 12, tập một
- 5. Toán 12, tập hai
- 6. Chuyên đề học tập Toán 12
- 7. Lịch sử 12
- 8. Chuyên đề học tập Lịch sử 12
- 9. Diịa lí 12
- 10. Chuyên đề học tập Diịa lí 12
- 11. Giáo dục Kinh tế và Pháp luật 12
- 12. Chuyên đề học tập Giáo dục Kinh tế và Pháp luật 12
- 13. Vật lí 12
- 14. Chuyên đề học tập Vật lí 12
- 15. Hoá học 12
- 16. Chuyên đề học tập Hoá học 12
- 17. Sinh học 12
- 18. Chuyên đề học tập Sinh học 12
- 19. Công nghệ 12 – Công nghệ Điện – Điện tử
- 20. Chuyên đề học tập Công nghệ 12 – Công nghệ Điện – Điện tử
- 21. Công nghệ 12 – Làm nghiệp – Thuỷ sản
- 22. Chuyên đề học tập Công nghệ 12 – Làm nghiệp – Thuỷ sản
- 23. Tin học 12 – Định hướng Tin học ứng dụng
- 24. Chuyên đề học tập Tin học 12 – Định hướng Tin học ứng dụng
- 25. Tin học 12 – Định hướng Khoa học máy tính
- 26. Chuyên đề học tập Tin học 12 – Định hướng Khoa học máy tính
- 27. Mĩthuật 12 – Thiết kế mĩthuật đa phương tiện
- 28. Mĩthuật 12 – thiết kế đồ hoạ
- 29. Mĩthuật 12 – thiết kế thời trang
- 30. Mĩthuật 12 – thiết kế mĩthuật sân khấu, điện ảnh
- 31. Mĩthuật 12 – Lí luận và lịch sử mĩthuật
- 32. Mĩthuật 12 – Điều khác
- 33. Mĩthuật 12 – Kiến trúc
- 34. Mĩthuật 12 – Hội hoạ
- 35. Mĩthuật 12 – Đồ hoạ (tranh in)
- 36. Mĩthuật 12 – thiết kế công nghiệp
- 37. Chuyên đề học tập Mĩthuật 12
- 38. Ăm 12
- 39. Chuyên đề học tập Ăm 12
- 40. Hoạt động trải nghiệm, hướng nghiệp 12
- 41. Giáo dục thể chất 12 – Bóng chuyển
- 42. Giáo dục thể chất 12 – Bóng đá
- 43. Giáo dục thể chất 12 – Cấu lông
- 44. Giáo dục thể chất 12 – Bóng rổ
- 45. Giáo dục quốc phòng và an ninh 12
- 46. Tiếng Anh 12 – Global Success – Sách học sinh
## Các đơn vị đâu mối phát hành

- **Miền Bắc:** CTCP Đầu tư và Phát triển Giáo dục Hà Nội CTCP Sách và thiết bị Giáo dục Miền Bắc
- **Miền Trung:** CTCP Đầu tư và Phát triển Giáo dục Đà Nẵng CTCP Sách và thiết bị Giáo dục Miền Trung
- **Miền Nam:** CTCP Đầu tư và Phát triển Giáo dục Phương Nam CTCP Sách và thiết bị Giáo dục Miền Nam CTCP Sách và thiết bị Giáo dục Cửu Long
- **Sách điện tử:** http://hanhtrangso.nxbgd.vn
+
