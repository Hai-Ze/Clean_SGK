# Bai 13 Các số đặc trưng đo xu thế trung tâm

================================================================================

## Nhận xét

- Khi thay số đúng bởi số quy tròn đến một hàng nào đó thì sai số tuyệt đối của số quy tròn không vượt quá nữa đơn vị của hàng làm tròn.
- Cho số gần đúng $a$ với độ chính xác $d$. Khi được yêu cầu làm tròn số $a$ mà không nói rõ làm tròn đến hàng nào thì ta làm tròn số $a$ đến hàng thấp nhất mà $d$ nhỏ hơn 1 đơn vị của hàng đó.
**Ví dụ 5.** Cho số gần đúng $a = 581\,268$ với độ chính xác $d = 200$. Hãy viết số quy tròn của số $a$.
###

Vì độ chính xác đến hàng trăm ($d = 200$) nên ta làm tròn $a$ đến hàng nghìn theo quy tắc làm tròn ở trên. Số quy tròn của $a$ là $581\,000$.
**L induy tập 4.** Hãy viết số quy tròn của số gần đúng trong những trường hợp sau:
a) $11\,251\,900 \pm 300$;

b) $18,2857 \pm 0,01$.

**Vận dụng.** Các nhà vật lí sử dụng hai phương pháp khác nhau để đo tuổi của vũ trụ (đơn vị tỉ năm) lần lượt cho hai kết quả là: $13,807 \pm 0,026$ và $13,799 \pm 0,021$.
Hãy đánh giá sai số tương đối của mỗi phương pháp. Căn cứ trên tiêu chí này, phương pháp nào cho kết quả chính xác hơn?
## BÀI TẬP

5.1. Trong các số sau, những số nào là số gần đúng?
- a) Cân một túio cho kết quả là 10,2 kg.
- b) Bán kính Trái Đất là 6 371 km.
- c) Trái Đất quay một vòng quanh Mặt Trời mất 365 ngày.
5.2. Giải thích kết quả “Đo độ cao của một ngọn núi cho kết quả là $1\,235 \pm 5$ m” và thực hiện làm tròn số gần đúng.
5.3. Sử dụng máy tính cầm tay tìm số gần đúng cho $\sqrt[3]{7}$ với độ chính xác 0,0005.
5.4. Các nhà vật lí sử dụng ba phương pháp đo hằng số Hubble lần lượt cho kết quả như sau:
$67,31 \pm 0,96$;

$67,90 \pm 0,55$;

$67,74 \pm 0,46$.

Phương pháp nào chính xác nhất tính theo sai số tương đối?
5.5. An và Bình cùng tính chu vi của hình tròn bán kính 2 cm với hai kết quả như sau:
Kết quả của An: $S_1 = 2\pi R \approx 2 \cdot 3,14 \cdot 2 = 12,56$ cm;

Kết quả của Bình: $S_2 = 2\pi R \approx 2 \cdot 3,1 \cdot 2 = 12,4$ cm.

Hỏi:
- a) Hai giá trị tính được có phải là các số gần đúng không?
- b) Giá trị nào chính xác hơn?
5.6. Làm tròn số $8\,316,4$ đến hàng chục và $9,754$ đến hàng phần trăm rồi tính sai số tuyệt đối của số quy tròn.
---
*77*

Bài 13
CÁC SỐ ĐẠC TRƯNG ĐO XU THẾ TRUNG TÂM
## THUẬT NGỮ

- Số trung bình
- Trung vị
- Tứ phân vị
- Mốt
## KIẾN THỨC, KĨ NĂNG

- Lựa chọn và tính các số đặc trưng đo xu thế trung tâm của một mẫu số liệu: số trung bình, trung vị, tứ phân vị, mốt.
- Giải thích ý nghĩa, vai trò của các số đặc trưng trong mẫu số liệu thực tiễn.
- Rút ra kết luận từ ý nghĩa của các số đặc trưng đo xu thế trung tâm.
Hai phương pháp học tiếng Anh khác nhau được áp dụng cho hai lớp A và B có trình độ tiếng Anh tương đương nhau. Sau hai tháng, điểm khảo sát tiếng Anh (thang điểm 10) của hai lớp được cho như hình bên.
> *Lớp A*

> *Lớp B*

Quan sát hai mẫu số liệu trên, có thể đánh giá được phương pháp học tập nào hiệu quả hơn không? Để làm được điều đó, người ta thường tính toán các số đặc trưng cho mỗi mẫu số liệu rồi so sánh.
Bài học này sẽ giới thiệu về các số đặc trưng đo xu thế trung tâm, tức là các số cho ta biết thông tin về vị trí trung tâm của mẫu số liệu và được dùng làm đại diện cho mẫu số liệu.
## 1. SỐ TRUNG BÌNH VÀ TRUNG VỊ

### a. Số trung bình

Từ mẫu số liệu về điểm số của hai lớp A, B trên, em hãy:
HĐ1. Tính trung bình cộng điểm khảo sát tiếng Anh của mỗi lớp A và B.
HĐ2. Dựa trên điểm trung bình, hãy cho biết phương pháp học tập nào hiệu quả hơn.
Số trung bình (số trung bình cộng) của mẫu số liệu $x_1, x_2, \dots, x_n$, kí hiệu là $\bar{x}$, được tính bằng công thức:
$$
\bar{x} = \frac{x_1 + x_2 + \dots + x_n}{n}
$$

Chú ý. Trong trường hợp mẫu số liệu cho dưới dạng bảng tần số thì số trung bình được tính theo công thức:
$$
\bar{x} = \frac{m_1x_1 + m_2x_2 + \dots + m_kx_k}{n}
$$

trong đó $m_k$ là tần số của giá trị $x_k$ và $n = m_1 + m_2 + \dots + m_k$.
Ví dụ 1. Thống kê số cuốn sách mỗi bạn trong lớp đã đọc trong năm 2021, An thu được kết quả như bảng bên. Hỏi trong năm 2021, trung bình mỗi bạn trong lớp đọc bao nhiêu cuốn sách?
<table><tr><td>Số cuốn sách</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>Số bạn</td><td>3</td><td>5</td><td>15</td><td>10</td><td>7</td></tr></table>
---
*78*

## Giải

Số bạn trong lớp là $n = 3 + 5 + 15 + 10 + 7 = 40$ ( bạn).
Trong năm 2021, trung bình mỗi bạn trong lớp đọc số cuốn sách là:
$$
\frac{3 \cdot 1 + 5 \cdot 2 + 15 \cdot 3 + 10 \cdot 4 + 7 \cdot 5}{40} = 3,325 \text{ (cuốn).}
$$

Ý nghĩa. Số trung bình là giá trị trung bình cộng của các số trong mẫu số liệu, nó cho biết vị trí trung tâm của mẫu số liệu và có thể dùng để đại diện cho mẫu số liệu.
Luyên tập 1. Bảng sau cho biết thời gian chạy cự li 100 m của các bạn trong lớp (đơn vị giây):
<table><tr><td>Thời gian</td><td>12</td><td>13</td><td>14</td><td>15</td><td>16</td></tr><tr><td>Số bạn</td><td>5</td><td>7</td><td>10</td><td>8</td><td>6</td></tr></table>
Hãy tính thời gian chạy trung bình cự li 100 m của các bạn trong lớp.
## b. Trung vị

HĐ3. Một công ty nhỏ gồm 1 giám đốc và 5 nhân viên, thu nhập mỗi tháng của giám đốc là 20 triệu đồng, của nhân viên là 4 triệu đồng.
a) Tính thu nhập trung bình của các thành viên trong công ty.
b) Thu nhập trung bình có phản ánh đúng thu nhập của nhân viên công ty không?
Trong trường hợp mẫu số liệu có giá trị bất thường (rất lớn hoặc rất bé so với đa số các giá trị khác), người ta không dùng số trung bình để đo xu thế trung tâm mà dùng trung vị.
Để tìm trung vị của một mẫu số liệu, ta thực hiện như sau:
- Sắp xếp các giá trị trong mẫu số liệu theo thứ tự không giảm.
- Nếu số giá trị của mẫu số liệu là số lẻ thì giá trị chính giữa của mẫu là trung vị. Nếu là số chẫn thì trung vị là trung bình cộng của hai giá trị chính giữa của mẫu.
Ví dụ 2. Hãy tìm trung vị cho mẫu số liệu về lương của giám đốc và nhân viên công ty được cho trong HĐ3.
## Giải

Để tìm trung vị của mẫu số liệu trên, ta làm như sau:
- Sắp xếp số liệu theo thứ tự không giảm:
$$
4 \quad 4 \quad 4 \quad 4 \quad 4 \quad 20.
$$

Hai giá trị chính giữa
- Dãy trên có hai giá trị chính giữa cùng bằng 4. vậy trung vị của mẫu số liệu cũng bằng 4.
Trong mẫu số liệu được sắp xếp trên, số phần tử ở bên trái trung vị và số phần tử ở bên phải trung vị bằng nhau và bằng 3. Lương của giám đốc cao hơn hần số trung bình, đây chính là giá trị bất thường. Nếu ta thay lương của giám đốc là 30; 40; 50;... (triệu đồng) thì trung vị vẫn không thay đổi trong khi số trung bình sẽ thay đổi.
Ý nghĩa. Trung vị là giá trị chia đổi mẫu số liệu, nghĩa là trong mẫu số liệu được sắp xếp theo thứ tự không giảm thì giá trị trung vị ở vị trí chính giữa. Trung vị không bị ảnh hưởng bởi giá trị bất thường trong khi số trung bình bị ảnh hưởng bởi giá trị bất thường.
Luyên tập 2. Chiều dài (đơn vị feet) của 7 con cá voi trưởng thành được cho như sau:
48 53 51 31 53 112 52.
Tìm số trung bình và trung vị của mẫu số liệu trên. Trong hai số đó, số nào phù hợp hơn để đại diện cho chiều dài của 7 con cá voi trưởng thành này?
---
*79*

## 2. TỨ PHÂN VỊ

H04. Điều (thang điểm 100) của 12 thí sinh cao điểm nhất trong một cuộc thi như sau:
58 74 92 81 97 88 75 69 87 69 75 77.
Ban tổ chức muốn trao các giải Nhất, Nhì, Ba, Tour cho các thí sinh này, mỗi giải trao cho 25% số thí sinh (3 thí sinh).
Em hãy giúp ban tổ chức xác định các ngưỡng điểm để phân loại thí sinh.
Để tìm các tử phân vị của mẫu số liệu có $n$ giá trị, ta làm như sau:
- * Sắp xếp mẫu số liệu theo thứ tự không giảm.
- * Tìm trung vị. Giá trị này là $Q_2$.
- * Tìm trung vị của half số liệu bên trái $Q_2$ (không bao gồm $Q_2$ nếu $n$ lẻ). Giá trị này là $Q_1$.
- * Tìm trung vị của half số liệu bên phải $Q_2$ (không bao gồm $Q_2$ nếu $n$ lẻ). Giá trị này là $Q_3$.
$Q_1, Q_2, Q_3$ được gọi là các tử phân vị của mẫu số liệu.
> *Hình 5.3b*

Chú ý. $Q_1$ được gọi là tử phân vị thứ nhất hay tử phân vị dưới, $Q_3$ được gọi là tử phân vị thứ ba hay tử phân vị trên.
Ý nghĩa. Các điểm $Q_1, Q_2, Q_3$ chia mẫu số liệu đã sắp xếp theo thứ tự từ nhỏ đến lớn thành bốn phần, mỗi phần đều chứa 25% giá trị (H.5.3a).
> *Hình 5.3a. Các tử phân vị*

Ví dụ 3. Hàm lượng Natri (đơn vị miligram, 1 mg = 0,001 g) trong 100 g một số loại ngữ cốc được cho như sau:
0 340 70 140 200 180 210 150 100 130 140 180 190 160 290 50 220 180 200 210.
Hãy tìm các tử phân vị. Các tử phân vị này cho ta thông tin gì?
Giải
- * Sắp xếp các giá trị này theo thứ tự không giảm:
0 50 70 100 130 140 140 150 160 180 180 180 190 200 200 210 210 220 290 340. Hai giá trị chính giữa
- * Vì $n = 20$ là số chẫn nên $Q_2$ là trung bình cộng của hai giá trị chính giữa:
$$
Q_2 = (180 + 180) : 2 = 180.
$$

- * Ta tìm $Q_1$ là trung vị của half số liệu bên trái $Q_2$:
0 50 70 100 130 140 140 150 160 180
và tìm được $Q_1 = (130 + 140) : 2 = 135$.
---
*80*

- Ta tìm $Q_3$ là trung vị của half số liệu bên phải $Q_2$:
180 180 190 200 200 210 210 220 290 340
và tìm được $Q_3 = (200 + 210) : 2 = 205$.
> *Hình 5.4. Hình ảnh về sự phân bố của mẫu số liệu*

Các tức phân vị cho ta hình ảnh phân bố của mẫu số liệu. Khoảng cách từ $Q_1$ đến $Q_2$ là 45 trong khi khoảng cách từ $Q_2$ đến $Q_3$ là 25. Điều này cho thấy mẫu số liệu tập trung với mật độ cao ở bên phải của $Q_2$ và mật độ thấp ở bên trái của $Q_2$ (H.5.4).
- L induy tập 3. Bảng sau đây cho biết số lần học tiếng Anh trên Internet trong một tuần của một số học sinh lớp 10:
<table><tr><td>Số lần</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>Số học sinh</td><td>2</td><td>4</td><td>6</td><td>12</td><td>8</td><td>3</td></tr></table>
Hãy tìm các tức phân vị cho mẫu số liệu này.
## 3. MỐT

- H 0 5. Một cửa hàng giày thể thao đã thống kê cỡ giày của một số khách hàng nam được chọn ngẫu nhiên cho kết quả như sau:
38 39 39 38 40 41 39 39 38 39 39 39 40 39 39.
- a) Tính cỡ giày trung bình. Số trung bình này có ý nghĩa gì với cửa hàng không?
- b) Cửa hàng nên nhập cỡ giày nào với số lượng nhiều nhất?
Mốt của mẫu số liệu là giá trị xuất hiện với tần số lớn nhất.
Ý nghĩa. Có thể dùng mốt để đo xu thế trung tâm của mẫu số liệu khi mẫu số liệu có nhiều giá trị trùng nhau.
- Ví dụ 4. Thời gian truy cập Internet (đơn vị giờ) trong một ngày của một số học sinh lớp 10 được cho như sau:
0 0 1 1 1 3 4 4 5 6.
Tìm mốt cho mẫu số liệu này.
## Giải

Vì số học sinh truy cập Internet 1 giờ mỗi ngày là lớn nhất (có 3 học sinh) nên mốt là 1.
## Nhận xét

- Mốt có thể không là duy nhất. Chẳng hạn, với mẫu số liệu
8 7 10 9 7 5 7 8 8
các số 7; 8 đều xuất hiện với số lần lớn nhất (3 lần) nên mẫu số liệu này có hai mốt là 7 và 8.
- Khi các giá trị trong mẫu số liệu xuất hiện với tần số như nhau thì mẫu số liệu không có mốt.
---
*81*

