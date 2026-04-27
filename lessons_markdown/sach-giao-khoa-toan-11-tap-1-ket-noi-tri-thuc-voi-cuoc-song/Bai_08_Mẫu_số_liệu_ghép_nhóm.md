# Bai 08 Mẫu số liệu ghép nhóm

================================================================================

## B - TỰ LUẬN

- 2.27. Từ 0 giờ đến 12 giờ trưa, chuông của mộtchi đồng hồ quả lắc sẽ đánh bao nhiêu tiếng, biết rằng nó chỉ đánh chuông báo giờ và số tiếng chuông bằng số giờ?
- 2.28. Tế bảo E. Coli trong điều kiện nuôi cấy thích hợp cứ 20 phút lại phân đối một lần. Hỏi sau 24 giờ, tế bảo ban đâu sẽ phân chia thành bao nhiêu tế bảo?
- 2.29. Chứng minh rằng:
- a) Trong một cấp số cộng ($u_n$), mỗi số hạng (trừ số hạng đâu và số hạng cuối, nếu có) đều là trung bình cộng của hai số hạng đứng kề với nó, nghĩa là
$$
u_k = \frac{u_{k-1} + u_{k+1}}{2} \quad \text{với } k \ge 2.
$$

- b) Trong một cấp số nhân, bình phương của mỗi số hạng (trừ số hạng đâu và số hạng cuối, nếu có) đều là tích của hai số hạng đứng kề với nó, nghĩa là
$$
u_k^2 = u_{k-1} \cdot u_{k+1} \quad \text{với } k \ge 2.
$$

- 2.30. Tìm ba số, biết theo thứ tự đó chúng lập thành cấp số cộng và có tổng bằng 21, và nếu lần lượt cộng thêm các số 2; 3; 9 vào ba số đó thì được ba số lập thành một cấp số nhân.
- 2.31. mặt sàn tầng một (tng trệt) của một ngồi nhà cao hơn mặt sân 0,5 m. Cầu thang đi từ tầng một lên tầng hai gồm 25 bậc, mỗi bậc cao 16 cm.
- a) Viết công thức để tìm độ cao của bậc cầu thang thứ $n$ so với mặt sân.
- b) Tính độ cao của sàn tầng hai so với mặt sân.
- 2.32. Một hình vuông màu vàng có cạnh 1 đơn vị dài được chia thành chín hình vuông nhỏ hơn và hình vuông ở chính giữa được tô màu xanh như Hình 2.1. Mỗi hình vuông màu vàng nhỏ hơn lại được chia thành chín hình vuông con, và mỗi hình vuông con ở chính giữa lại được tô màu xanh. Nếu quá trình này được tiếp tục lặp lại năm lần, thì tổng diện tích các hình vuông được tô màu xanh bao nhiêu?
> *Hình 2.1*

---
*57*

## CHƯƠNG III

### CÁC SỐ ĐẠC TRƯNG ĐO XU THẾ TRUNG TÂM CỦA MẪU SỐ LIỆU GHÉP NHÓM

Ở lớp 10 ta đã được làm quen với các số đặc trưng của mẫu số liệu không ghép nhóm. Trong nhiều trường hợp, ta chỉ có số liệu dưới dạng ghép nhóm. Chương này giới thiệu về mẫu số liệu ghép nhóm và cách tính các số đặc trưng đo xu thế trung tâm cho mẫu số liệu này.
## cul 8

### MẪU SỐ LIỆU GHÉP NHÓM

## THUẬT NGỮ

Mẫu số liệu ghép nhóm
## KIẾN THỨC, KĨ NĂNG

- Đọc và giải thích mẫu số liệu ghép nhóm.
- Ghép nhóm mẫu số liệu.
Trong kì thi tốt nghiệp Trung học phổ thông năm 2021 đợt 1 có 344 752 thí sinh dự thi cả ba môn Toán, Vật lí, Hoá học (theo: vietnamnet.vn, ngày 26/07/2021). Giả sử điểm thi của các thí sinh này được cho trong bảng số liệu sau:
<table><thead><tr><td>STT</td><td>Điểm Toán</td><td>Điểm Vật lí</td><td>Điểm Hoá học</td><td>Tổng điểm</td></tr></thead><tbody><tr><td>1</td><td>8,00</td><td>7,25</td><td>7,75</td><td>23,00</td></tr><tr><td>2</td><td>6,00</td><td>7,75</td><td>6,50</td><td>20,25</td></tr><tr><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><td>344 752</td><td>4,50</td><td>5,75</td><td>6,25</td><td>16,50</td></tr></tbody></table>
Các trường đại học, cao đẳng tuyển sinh theo tổ hợp A00 quan tâm đến tổng điểm ba môn của các thí sinh này. Biểu diễn dãy số liệu về tổng điểm ba môn của các thí sinh này thế nào để các trường thấy đượcttức tranh tổng thể về kết quả thi?
---
*58*

## # 1. GIỚI THIỆU VỀ MẪU SỐ LIỆU GHÉP NHÓM

## HĐ1. Xét dữ liệu cho trong tình huống mở đầu.
- a) Mẫu số liệu về tổng điểm, kí hiệu là (T), có bao nhiêu giá trị?
- b) Nếu lập bảng tần số cho mẫu số liệu (T) thì có dễ hình dung đượcttức tranh tổng thể về kết quả thi không? Vì sao?
- c) Mẫu số liệu (T) được mô tả dưới dạng bảng thống kê sau:
<table><tr><td>Tổng điểm</td><td>&lt; 6</td><td>[6; 7)</td><td>[7; 8)</td><td>...</td><td>[28; 29)</td><td>[29; 30]</td></tr><tr><td>Số thí sinh</td><td>23</td><td>69</td><td>192</td><td>...</td><td>216</td><td>12</td></tr></table>
Hãy đọc và giải thích số liệu được biểu diễn trong bảng thống kê.
Mẫu số liệu ghép nhóm là mẫu số liệu cho dưới dạng bảng tần số của các nhóm số liệu. Eoí nhóm số liệu là tập hợp gồm các giá trị của số liệu được ghép nhóm theo một tiêu chí xác định. Nhóm số liệu thường được cho dưới dạng [a; b), trong đó a là đâu mút trái, b là đâu mút phải.
### NHận xét

- Mẫu số liệu ghép nhóm được dùng khi ta không thể thu thập được số liệu chính xác hoặc do yêu cầu của bài toán mà ta phải biểu diễn mẫu số liệu dưới dạng ghép nhóm để thuận lợi cho việc tổ chức, đọc và phân tích số liệu.
- Trong một số trường hợp, nhóm số liệu cuối cùng có thể lấy đâu mút bên phải.
## Ví dụ 1. Mẫu số liệu sau cho biết phân bố theo độ tuổi của dân số Việt Nam năm 2019.
<table><tr><td>Độ tuổi</td><td>Dưới 15</td><td>Từ 15 đến dưới 65 tuổi</td><td>Từ 65 tuổi trở lên</td></tr><tr><td>Số người</td><td>23 371 882</td><td>65 420 451</td><td>7 416 651</td></tr></table>
(Theo: Báo cáo số liệu tổng điều tra dân số năm 2019)
- a) Mẫu số liệu đã cho là mẫu số liệu ghép nhóm hay không?
- b) Nêu các nhóm và tần số tương ứng. Dân số Việt Nam năm 2019 là bao nhiêu?
###

- a) Mẫu số liệu đã cho là mẫu số liệu ghép nhóm.
- b) Có ba nhóm là: Dưới 15 tuổi, Từ 15 đến dưới 65 tuổi, Từ 65 tuổi trở lên. Có 23 371 882 người dưới 15 tuổi; 65 420 451 người từ 15 đến dưới 65 tuổi và 7 416 651 người từ 65 tuổi trở lên.
Dân số Việt Nam năm 2019 là 23 371 882 + 65 420 451 + 7 416 651 = 96 208 984 người.
## L induy tập 1. Cho mẫu số liệu ghép nhóm về thời gian (phút) đi từ nhà đến nơi làm việc của các nhân viên một công ty như sau:
<table><tr><td>Thời gian</td><td>[15; 20)</td><td>[20; 25)</td><td>[25; 30)</td><td>[30; 35)</td><td>[35; 40)</td><td>[40; 45)</td><td>[45; 50)</td></tr><tr><td>Số nhân viên</td><td>6</td><td>14</td><td>25</td><td>37</td><td>21</td><td>13</td><td>9</td></tr></table>
Đọc và giải thích mẫu số liệu này.
---
*59*

## 2. GHÉP NHÓM MẪU SỐ LIỆU

- » **HĐ2.** Chỉ số BMI (đo bằng w/h², trong đó w là cân nặng đơn vị là kilôgam, h là chiều cao đơn vị là mét) của các học sinh trong một tổ được cho như sau:
19,2 21,1 16,8 23,5 20,6 25,2 18,7 19,1.
Một người có chỉ số BMI nhỏ hơn 18,5 được xem là thiếu cân; từ 18,5 đến dưới 23 là có cân nặng lí tưởng so với chiều cao; từ 23 trở lên là thua cân. Hãy lập mẫu số liệu ghép nhóm cho mẫu số liệu trên để biểu diễn tình trạng cân nặng so với chiều cao của các học sinh trong tổ.
Để chuyển mẫu số liệu không ghép nhóm sang mẫu số liệu ghép nhóm, ta làm như sau:
Bước 1. Chia miền giá trị của mẫu số liệu thành một số nhóm theo tiêu chí cho trước.
Bước 2. Đ số giá trị của mẫu số liệu thuộc mỗi nhóm (tần số) và lập bảng thống kê cho mẫu số liệu ghép nhóm.
- độ dài của nhóm [a; b) là b - a.
- Không nên chia thành quá nhiều nhóm hoặc quá ít nhóm. Các nhóm không giao nhau, các nhóm nên có độ dài như nhau và tổng độ dài các nhóm lớn hơn khoảng biến thiên.
- » **Ví dụ 2.** Bảng thống kê sau cho biết thời gian chạy (phút) của 30 vận động viên (VĐV) trong một giải chạy Marathon.
<table><tr><td>Thời gian</td><td>129</td><td>130</td><td>133</td><td>134</td><td>135</td><td>136</td><td>138</td><td>141</td><td>142</td><td>143</td><td>144</td><td>145</td></tr><tr><td>Số VĐV</td><td>1</td><td>2</td><td>1</td><td>1</td><td>1</td><td>2</td><td>3</td><td>3</td><td>4</td><td>5</td><td>2</td><td>5</td></tr></table>
Hãy chuyển mẫu số liệu trên sang mẫu số liệu ghép nhóm gồm sáu nhóm có độ dài bằng nhau và bằng 3.
###

Giá trị nhỏ nhất là 129, giá trị lớn nhất là 145 nên khoảng biến thiên là 145 - 129 = 16. Tổng độ dài của sáu nhóm là 18. Để cho đối xứng, ta chọn đâu mút trái của nhóm đâu tiên là 27,5 và đâu mút phải của nhóm cuối cùng là 145,5 ta được các nhóm là [127,5; 130,5), [130,5; 133,5), ..., [142,5; 145,5). Đ số giá trị thuộc mỗi nhóm, ta có mẫu số liệu ghép nhóm như sau:
<table><tr><td>Thời gian</td><td>[127,5; 130,5)</td><td>[130,5; 133,5)</td><td>[133,5; 136,5)</td><td>[136,5; 139,5)</td><td>[139,5; 142,5)</td><td>[142,5; 145,5)</td></tr><tr><td>Số VĐV</td><td>3</td><td>1</td><td>4</td><td>3</td><td>7</td><td>12</td></tr></table>
- » **Lpolation tập 2.** Cân nặng (kg) của 35 người trưởng thành tại một khu dân cư được cho như sau:
43 51 47 62 48 40 50 62 53 56 40 48 56 53 50 42 55 52 48 46 45 54 52 50 47 44 54 55 60 63 58 55 60 58 53.
Chuyển mẫu số liệu trên thành dạng ghép nhóm, các nhóm có độ dài bằng nhau, trong đó có nhóm [40; 45).
---
*60*

