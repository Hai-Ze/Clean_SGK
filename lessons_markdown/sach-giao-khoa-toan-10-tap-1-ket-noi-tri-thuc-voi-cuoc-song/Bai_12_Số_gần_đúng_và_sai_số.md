# Bai 12 Số gần đúng và sai số

================================================================================

- 4.34. Cho hình bình hành $ABCD$. Chứng minh rằng với mọi điểm $M$, ta có:
$$
\overline{MA} + \overline{MC} = \overline{MB} + \overline{MD}.
$$

- 4.35. Trong mặt phẳng toạ độ $Oxy$, cho $A(2;1), B(-2;5)$ và $C(-5;2)$.
- a) Tìm toạ độ của các vecto $\overline{BA}$ và $\overline{BC}$.
- b) Chứng minh rằng $A, B, C$ là ba đỉnh của một tam giác vuông. Tính diện tích và chu vi của tam giác đó.
- c) Tìm toạ độ trọng tâm $G$ của tam giác $ABC$.
- d) Tìm toạ độ của điểm $D$ sao cho tứ giác $BCAD$ là một hình bình hành.
- 4.36. Trong mặt phẳng toạ độ $Oxy$, cho $A(1;2), B(3;4), C(-1;-2)$ và $D(6;5)$.
- a) Tìm toạ độ của các vecto $\overline{AB}$ và $\overline{CD}$.
- b) Hãy giải thích tại sao các vecto $\overline{AB}$ và $\overline{CD}$ cùng phương.
- c) Giả sử $E$ là điểm có toạ độ $(a;1)$. Tìm $a$ để các vecto $\overline{AC}$ và $\overline{BE}$ cùng phương.
- d) Với $a$ tìm được, hãy biểu thị vecto $\overline{AE}$ theo các vecto $\overline{AB}$ và $\overline{AC}$.
- 4.37. Cho vecto $\vec{a} \neq \vec{0}$. Chứng minh rằng $\frac{1}{|\vec{a}|} \vec{a}$ (hay còn được viết là $\frac{\vec{a}}{|\vec{a}|}$) là một vecto đơn vị, cùng hướng với vecto $\vec{a}$.
- 4.38. Cho ba vecto $\vec{a}, \vec{b}, \vec{u}$ với $|\vec{a}| = |\vec{b}| = 1$ và $\vec{a} \perp \vec{b}$. Xét một hệ trục $Oxy$ với các vecto đơn vị $\vec{i} = \vec{a}, \vec{j} = \vec{b}$. Chứng minh rằng:
- a) Vecto $\vec{u}$ có toạ độ là $(\vec{u} \cdot \vec{a}, \vec{u} \cdot \vec{b})$.
- b) $\vec{u} = (\vec{u} \cdot \vec{a})\vec{a} + (\vec{u} \cdot \vec{b})\vec{b}$.
- 4.39. Trên sport, một ca nô chuyển động thẳng đều theo hướng S15°E với vận tốc có độ lớn bằng 20 km/h. Tính vận tốc riêng của ca nô, biết rằng, nước trên sport ch về hướng đông với vận tốc có độ lớn bằng 3 km/h.
---
*72*

## CHƯƠNG V CÁC SỐ ĐẠC TRƯNG CỦA MẪU SỐ LIỆU KHÔNG GHÉP NHÓM

"Thống kê là cơ sở của khoa học". Karl Pearson (nhà thống kê người Anh, 1857 – 1936)
###Basketball

### SỐ GẦN ĐÚNG VÀ SAI SỐ

#### THUẬT NGỮ

- Số gần đúng
- Sai số tuyệt đối
- Độ chính xác
- Sai số tương đối
- Số quy tròn
#### KIẾN THỨC, KĨ NĂNG

- Hiểu khái niệm số gần đúng, sai số tuyệt đối.
- Xác định số gần đúng của một số với độ chính xác cho trước.
- Xác định sai số tương đối của số gần đúng.
- Xác định số quy tròn của số gần đúng với độ chính xác cho trước.
- Biết sử dụng máy tính cầm tay để tính toán với các số gần đúng.
Đỉnh Everest được mệnh danh là “nóc nhà của thế giới”, bởi đây là đỉnh núi cao nhất trên Trái Đất so với mực nước biển. Có rất nhiều con số khác nhau đã từng được công bố về chiều cao của đỉnh Everest:
8 848 m; 8 848,13 m; 8 844,43 m; 8 850 m;...
Vì sao lại có nhiều kết quả khác nhau như vậy và đâu là con số chính xác? Chúng ta sẽ cùng tìm câu trả lời trong bài học này, sau khi tìm hiểu về số gần đúng và sai số.
> *Đỉnh Everest*

---
*73*

## 1. SỐ GẦN ĐÚNG

- »**HĐ1.** Ngày 8-12-2020, Trung Quốc và Nepal ra thông cáo chung grand định chiều cao mới đo được của đỉnh cao nhất thế giới Everest là 8 848,86 m.
(Theo Tuoitre.vn)
Trong các số được đưa ra ở tình huống mở đầu, số nào gần nhất với số được công bố ở trên?
- »**HĐ2.** Trang và Hoà thực hiện đo thể tích một cốc nước bằng hai ống đong có vạch chia được kết quả như Hình 5.1. Hãy cho biết số đo thể tích trên mỗi ống.
Trong nhiều trường hợp, ta không biết hoặc khó biết số đúng (kí hiệu là $\bar{a}$) mà chỉ tìm được giá trị khác xấp xỉ nó. Giá trị này được gọi là số gần đúng, kí hiệu là $a$.
> *Hình 5.1*

Chẳng hạn, các số đo khác nhau về chiều cao của đỉnh Everest trong tình huống mở đâu đều là các số gần đúng.
Hãy lấy một ví dụ khác về số gần đúng.
- »**Ví dụ 1.** Gọi $d$ là độ dài đường chéo của hình vuông cạnh bằng 1. Trong hai số $\sqrt{2}$ và 1,41, số nào là số đúng, số nào là số gần đúng của $d$?
**Giải**
Hình vuông có cạnh bằng 1 có độ dài của đường chéo là $d = 1 \cdot \sqrt{2} = \sqrt{2}$. vậy $\sqrt{2}$ là số đúng; 1,41 là số gần đúng của $d$.
- »**L induy tập 1.** Gọi $P$ là chu vi của đường tròn bán kính 1 cm. Hãy tìm một giá trị gần đúng của $P$.
**Chú ý.** Ta có thể sử dụng máy tính cầm tay để tìm giá trị gần đúng của các biểu thức chứa các số vô tỉ như $\pi, \sqrt{a}, \sqrt[3]{a}, \dots$. Chẳng hạn, dùng máy tính cầm tay để tính $2^{9} \cdot \sqrt{3}$, bấm các phím như sau:
Kết quả nhận được có ba chữ số thập phân sau dấu phấy là 886,810.
## 2. SAI SỐ TUYỆT ĐỐI VÀ SAI SỐ TƯƠNG ĐỐI

### a. Sai số tuyệt đối

- »**HĐ3.** Trong HĐ2, Hoà dùng kính lúp để quan sát mực nước trên ống đo thứ hai được hình ảnh như Hình 5.2. Kí hiệu $\bar{a}$ ($\text{cm}^3$) là số đo thể tích của nước.
Quan sát hình vẽ để so sánh $|13 - \bar{a}|$ và $|13,1 - \bar{a}|$ rồi cho biết trong hai số đo thể tích $13 \text{ cm}^3$ và $13,1 \text{ cm}^3$, số đo nào gần với thể tích của cốc nước hơn.
> *Hình 5.2*

---
*74*

Giá trị $|a - \bar{a}|$ phản ánh mức độ sai lệch giữa số đúng $\bar{a}$ và số gần đúng $a$, được gọi là **sai số tuyệt đối** của số gần đúng $a$, kí hiệu là $\Delta_a$, tức là:
$$
\Delta_a = |a - \bar{a}|
$$

## Chú ý

- * Trên thực tế, nhiều khi ta không biết $\bar{a}$ nên cũng không biết $\Delta_a$. Tuy nhiên, ta có thể đánh giá được $\Delta_a$ không vượt quá một số dương $d$ nào đó.
Chẳng hạn, trong HĐ3, ta thấy $|13,1 - \bar{a}| < |13,1 - 13| = 0,1 \text{ (cm}^3\text{)}$.
Vậy với $a = 13,1 \text{ (cm}^3\text{)}$, sai số tuyệt đối của $a$ không vượt quá $0,1 \text{ cm}^3$.
- * Nếu $\Delta_a \le d$ thì $a - d \le \bar{a} \le a + d$, khi đó ta viết $\bar{a} = a \pm d$ và hiểu là số đúng $\bar{a}$ nằm trong đoạn $[a - d; a + d]$. Do $d$ càng nhỏ thì $a$ càng gần $\bar{a}$ nên $d$ được gọi là **độ chính xác của số gần đúng**.
**Ví dụ 2.** Một công ty sử dụng dây chuyền A để đóngsigma vào bao với khối lượng mong muốn là 5 kg. Trên bao bì ghi thông tin khối lượng là $5 \pm 0,2$ kg. Gọi $\bar{a}$ là khối lượng thực của một baosigma do dây chuyền A đóng gối.
- a) Xác định số đúng, số gần đúng và độ chính xác.
- b) Giá trị của $\bar{a}$ nằm trong đoạn nào?
##

- a) Khối lượng thực của baosigma $\bar{a}$ là số đúng. Tuy không biết $\bar{a}$ nhưng ta xem khối lượng baosigma là 5 kg nên 5 là số gần đúng cho $\bar{a}$. Độ chính xác là $d = 0,2$ (kg).
- b) Giá trị của $\bar{a}$ nằm trong đoạn $[5 - 0,2; 5 + 0,2]$ hay $[4,8; 5,2]$.
**Lpolation tập 2.** Một phép đo đường kính nhân tế bảo cho kết quả là $5 \pm 0,3 \text{ µm}$. Đường kính thực của nhân tế bảo thuộc đoạn nào?
**Chú ý.** Trong các phép đo, độ chính xác $d$ của số gần đúng bằng một half đơn vị của thước đo. Chẳng hạn, một thước đo có chia vạch đến xentimét thì mọi giá trị đo nằm giữa 6,5 cm và 7,5 cm đều được coi là 7 cm. Vì vậy, thước đo có thang đo càng nhỏ thì cho giá trị đo càng chính xác.
## b. Sai số tương đối

**HĐ4.** Công ty (trong Ví dụ 2) cũng sử dụng dây chuyền B để đóngsigma với khối lượng chính xác là 20 kg. Trên bao bì ghi thông tin khối lượng là $20 \pm 0,5$ kg.
Khẳng định “Dây chuyền A tốt hơn dây chuyền B” là đúng hay sai?
Mặc dù độ chính xác của khối lượng baosigma đóng bằng dây chuyền A nhỏ hơn nhưng do baosigma đóng bằng dây chuyền B nặng hơn nhiều nên ta không dựa vào sai số tuyệt đối mà dựa vào **sai số tương đối** để so sánh.
---
*75*

Sai số tương đối của số gần đúng $a$, kí hiệu là $\delta_a$, là tỉ số giữa sai số tuyệt đối và $|a|$, tức là $\delta_a = \frac{\Delta_a}{|a|}$.
**Nhận xét.** Nếu $\bar{a} = a \pm d$ thì $\Delta_a \le d$, do đó $\delta_a \le \frac{d}{|a|}$. Nếu $\frac{d}{|a|}$ càng nhỏ thì chất lượng của phép đo hay tính toán càng cao. Người ta thường viết sai số tương đối dưới dạng phần trăm.
>> **Ví dụ 3.** Trong một cuộc điều tra dân số, người ta viết dân số của một tỉnh là:
$$
3\,574\,625 \text{ người} \pm 50\,000 \text{ người.}
$$

Hãy đánh giá sai số tương đối của số gần đúng này.
**Giải**
Ta có $a = 3\,574\,625$ người và $d = 50\,000$ người, do đó sai số tương đối là:
$$
\delta_a \le \frac{d}{|a|} = \frac{50\,000}{3\,574\,625} \approx 1,4\%.
$$

>> **Luyên tập 3.** Đánh giá sai số tương đối của khối lượng bao gao được đóng gói theo hai dây chuyển A, B ở Ví dụ 2 và HĐ4. Dựa trên tiêu chí này, dây chuyển nào tốt hơn?
### 3. QUY TRÒN SỐ GẦN ĐÚNG

Trong thực tế đo đạc và tính toán, nhiều khi ta chỉ cần biết giá trị gần đúng của một đại lượng với độ chính xác nào đó (kể cả khi biết được giá trị đúng của nó). Khi đó, để chonear, các số thường được làm tròn (còn gọi là quy tròn).
Số thu được sau khi thực hiện làm tròn số được gọi là số quy tròn. Số quy tròn là một số gần đúng của số ban đầu.
>> **Ví dụ 4**
a) Làm tròn số 2 395,3 đến hàng chục, số 18,693 đến hàng phần trăm và số đúng $d \in [5,5;6,5)$ đến hàng đơn vị. Đánh giá sai số tuyệt đối của phép làm tròn số đúng $d$.
b) Cho số gần đúng $a = 2,53$ với độ chính xác $d = 0,01$. Số đúng $\bar{a}$ thuộc đoạn nào? Nếu làm tròn số $a$ thì nên làm tròn đến hàng nào? Vì sao?
**Giải**
a) Số quy tròn của số 2 395,3 đến hàng chục là 2 360; số quy tròn của số 18,693 đến hàng phần trăm là 18,69. Every số đúng $d \in [5,5;6,5)$ khi làm tròn đến hàng đơn vị đều thu được số quy tròn là 6 và sai số tuyệt đối $|d - 6| \le 0,5$.
b) Số đúng $\bar{a}$ thuộc đoạn $[2,53\ 0,01; 2,53 + 0,01]$ hay $[2,52; 2,54]$. Khi làm tròn số gần đúng $a$ ta nên làm tròn đến hàng phần chục do chữ số hàng phần trăm của $a$ là chữ số không chắc chắn đúng.
- Đối với chữ số hàng làm tròn:
- Giữ nguyên nếu chữ số ngay bên phải nó nhỏ hơn 5;
- Tăng 1 đơn vị nếu chữ số ngay bên phải nó lớn hơn hoặc bằng 5.
- Đối với chữ số sau hàng làm tròn:
- Bỏ đi nếu ở phần thập phân;
- Thay bởi các chữ số 0 nếu ở phần số nguyên.
---
*76*

