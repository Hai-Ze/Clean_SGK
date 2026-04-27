# Bai 04 Vận dụng đạo hàm để giải quyết một số bài toán tối ưu

================================================================================

Cũng từ kết quả: $L_m \cap S \neq \emptyset$ nếu và chỉ nếu $m \le -\frac{1}{2}$ suy ra $G(x; y)$ không có giá trị nhỏ nhất trên miền $S$. Thực tế, $G(x; y)$ có thể nhỏ tuỳ ý khi $x$ đủ lớn còn $y = 0$.
L crucy tập 3. Giải bài toán quy hoạch tuyến tính sau:
$$
F(x; y) = x + 2y \rightarrow \min
$$

với các ràng buộc
$$
\begin{cases} x \ge 0, y \ge 0 \\ x + y \ge 1 \\ 2x + 4y \ge 3. \end{cases}
$$

Vận dụng. Một chủ trang trại cần sử dụng phân bón để chăm sóc cho một loại dotu tương. Loại dotu tương này cần ít nhất 18 đơn vị đạm và ít nhất 6 đơn vị phosphate. Ông chủ trang trại có thể sử dụng hai loại phân bón X và Y. Giá cả, hàm lượng đạm và hàm lượng phosphate có trong một tạ phân X và một tạ phân Y được cho bởi bảng sau:
<table><thead><tr><td>Phân bón</td><td>Số đơn vị đạm</td><td>Số đơn vị phosphate</td><td>Giá (triệu đồng)</td></tr></thead><tbody><tr><td>X</td><td>3</td><td>2</td><td>1,7</td></tr><tr><td>Y</td><td>6</td><td>1</td><td>1,2</td></tr></tbody></table>
Hãy cho biết cần phải mua bao nhiêu tạ phân loại X, bao nhiêu tạ phân loại Y để chi phí là thấp nhất mà vẫn đảm bảo chế độ dinh dưỡng cho loại dotu tương trên?
## BÀI TẬP

- 2.1. Một trung tâm tổ chức sự kiện có một phòng tổ chức Events với hai loại bàn ăn: bàn hình chữ nhật ngồi 6 người với giá thuê 200 nghìn đồng và bàn tròn ngồi 10 người với giá thuê 300 nghìn đồng. Anh Nam muốn thuê phòng để tổ chức đạm events với 250 khách mời. Căn phòng chỉ chứa được tối đa 35 bàn các loại và chỉ có 15 bàn hình chữ nhật. Hỏi anh Nam phải thuê mỗi loại bàn bao nhiêu để giảm thiếu tối đa chi phí mà vẫn đáp ứng được các yêu cầu trên?
- 2.2. Một cơ sở sản xuất hai loại sữa chua X và Y. Nguyên liệu chính để sản xuất hai loại sữa chua này là dâu tây, sữa và đường. Để sản xuất một đơn vị sữa chua X và một đơn vị sữa chua Y cần lượng nguyên liệu như trong bảng:
<table><thead><tr><td>Nguyên liệu</td><td>Sữa chua X</td><td>Sữa chua Y</td></tr></thead><tbody><tr><td>Dâu tây</td><td>2 kg</td><td>3 kg</td></tr><tr><td>Sữa</td><td>2 kg</td><td>1 kg</td></tr><tr><td>Đường</td><td>0 kg</td><td>1 kg</td></tr></tbody></table>
Nguồn nguyên liệu dự trữ dâu tây, sữa và đường lần lượt là 1,2 tấn; 0,8 tấn và 0,3 tấn. Giá bán mỗi đơn vị sữa chua X và Y lần lượt là 800 nghìn đồng và 1,2 triệu đồng. Cơ sở sản xuất cần sản xuất bao nhiêu đơn vị sữa chua X và Y để lợi nhuận thu được là lớn nhất?
---
*32*

- 2.3. Một nhà máy hoá chất sản xuất hai hợp chất X và Y. Khi sản xuất một đơn vị hợp chất X sẽ có 2 dm³ khí CO (carbon monoxide) và 6 dm³ khí SO₂ (sulfur dioxide) phát tán ra môi trường. Khi sản xuất một đơn vị hợp chất Y sẽ có 4 dm³ khí CO và 3 dm³ khí SO₂ phát tán ra môi trường. Các yêu cầu về khí thải chỉ cho phép nhà máy phát thải ra môi trường mỗi tuần không quá 3 000 dm³ khí CO và không quá 5 400 dm³ khí SO₂. Nhà máy có thể bán hết tất cả các đơn vị hợp chất X và Y sản xuất ra với giá 36 000 đồng một đơn vị hợp chất X và 24 000 đồng một đơn vị hợp chất Y. Xác định số đơn vị hợp chất X và Y mỗi loại cần sản xuất trong một tuần để thu được lợi nhuận cao nhất mà vẫn đảm bảo các yêu cầu về khí thải môi trường.
- 2.4. Chế độ ăn của một người yêu cầu mỗi ngày tối thiểu 400 đơn vị vitamin, 500 đơn vị khoáng chất và 1 400 đơn vị calo. Có hai loại thức ăn $F_1$ và $F_2$; mỗi đơn vị $F_1$ giá 1 200 đồng và mỗi đơn vị $F_2$ giá 720 đồng. Mỗi đơn vị thức ăn $F_1$ chứa 2 đơn vị vitamin, 1 đơn vị khoáng chất và 4 đơn vị calo. Mỗi đơn vị thức ăn $F_2$ chứa 1 đơn vị vitamin, 2 đơn vị khoáng chất và 4 đơn vị calo. Tìm chế ăn hỗn hợp $F_1$ và $F_2$ sao cho chi phí là ít nhất mà vẫn đảm bảo các yêu cầu về dinh dưỡng.
- 2.5. Một hăng bán gà rán nghiên cứu thấy rằng để làm ra món gà rán có chất lượng tốt nhất thì thức ăn cho gà cần được bổ sung thêm 4 loại vitamin V1, V2, V3 và V4. Tổng lượng vitamin tối thiểu phải bổ sung cho mỗi 100g thức ăn cho gà là: V1 cần 50 đơn vị, V2 cần 100 đơn vị, V3 cần 60 đơn vị và V4 cần 180 đơn vị. Có hai loại thức ăn S1 và S2 cung cấp 4 loại vitamin này. Loại S1 có giá 720 đồng một gam và mỗi gam S1 có chứa 5 đơn vị V1, 25 đơn vị V2, 10 đơn vị V3 và 35 đơn vị V4. Loại S2 có giá 960 đồng một gam và mỗi gam S2 có chứa 25 đơn vị V1, 10 đơn vị V2, 10 đơn vị V3 và 20 đơn vị V4. Hỏi cần phải thêm vào 100 gam thức ăn cho gà mỗi loại S1 và S2 bao nhiêu gam để chi phí là thấp nhất mà vẫn đảm bảo dinh dưỡng cho gà?
KẾT NỐI TRI THỨC VỚI CUỘC SỐNG
---
*33*

## Bài 4 VẬN DỤNG ĐẠO HÀM ĐỂ GIẢI QUYẾT MỘT SỐ BÀI TOÁN TỐI ƯU

## THUẬT NGỮ

- Bass toán tối ưu
- Bass toán kinh tế
- Hàm cầu, chi phí, doanh thu, lợi nhuận
## KIỂN THỨC, KĨ NĂNG

- Vận dụng các kiến thức về đạo hàm để giải quyết một số bài toán tối ưu xuất hiện trong thực tiễn.
- Vận dụng các kiến thức về đạo hàm để giải quyết một số bài toán tối ưu trong kinh tế.
Vào năm 1658, nhà toán học người Pháp Pierre de Fermat đã đưa ra một nguyên lí cơ bản của quang hình học mà hiện nay gọi là nguyên lí Fermat (theo britannica.com). Từ nguyên lí này có thể rút ra được các định luật cơ bản khác của quang hình học như định luật phản xạ, định luật khúc xạ ánh sáng,...
Nguyên lí Fermat và ứng dụng của nó trong Vật lí là một ví dụ điển hình mô tả rõ tầm quan trọng của bài toán tối ưu trong khoa học, kĩ thuật. Trong thực tiễn cuộc sống, cũng có rất nhiều tình huống xuất hiện các bài toán tối ưu. Ví dụ như: một doanh nhân muốn giảm thiếu chi phí và tối đa hoá lợi nhuận kinh doanh; một du khách muốn giảm thiếu thời gian di chuyển,... Trong bài này, chúng ta sẽ vận dụng các kiến thức về đạo hàm của hàm số để giải một số bài toán tối ưu trong thực tiễn, đặc biệt là các bài toán tối ưu trong kinh tế.
## 1. VẬN DỤNG ĐẠO HÀM ĐỂ GIẢI QUYẾT MỘT SỐ BÀI TOÁN TỐI ƯU TRONG THỰC TIỂN

Khi tiến hành kế hoạch sản xuất, điềukiển các hệ thống, thiết kế kĩ thuật,... nếu biết dựa trên các nguyên tắc cực trị sẽ tiếtniêm được vật tư, tiền vốn, tài nguyên, sức lao động, thời gian và tăng được hiệu quả giải quyết các vấn đề đặt ra.
Cơ sở lí thuyết và các phương pháp thực hành để giải quyết những vấn đề nêu trên nằm trong lí thuyết các bài toán tối ưu. Một trong những phương pháp đơn giản thường dùng để giải các bài toán tối ưu là vận dụng kiến thức về đạo hàm để tìm cực trị của các hàm mục tiêu.
---
*34*

## Ví dụ 1. Xét bài toán ở HĐ1. Hãy trả lời các câu hỏi sau:

- a) Để có thể về nhà trong thời gian ngắn nhất, người đánh cá nên chèo truyền đến điểm Q cách điểm P về phía bắc bao xa?
- b) Nếu chi� truyền được gắn thêm động cơ và chạy với vận tốc 5 km/h thì anh ấy có thể lựa chọn quăng đường đi ngắn nhất như thế nào?
## Giải

Kí hiệu $S_1$ là quăng đường người đánh cá chèo truyền, $v_1$ là vận tốc chèo truyền. Kí hiệu $S_2$ là quăng đường người đánh cá đi bộ dọc bờ biển và $v_2$ là vận tốc đi bộ.
- a) Vì điểm Q ở phía bắc điểm P với $PQ = x$ (km), $x \in [0; 6]$, nên $S_2 = BQ = 6 - x$ (km).
Do tam giác $APQ$ vuông tại P nên $S_1 = AQ = \sqrt{AP^2 + PQ^2} = \sqrt{2^2 + x^2} = \sqrt{4 + x^2}$.
Từ HĐ1, ta có $v_1 = 3$ km/h, $v_2 = 5$ km/h. Khi đó, thời gian người đánh cá chèo truyền từ A đến Q là $t_1 = \frac{S_1}{v_1} = \frac{\sqrt{4 + x^2}}{3}$ (giờ). Thời gian anh ấy đi bộ từ Q về B là $t_2 = \frac{S_2}{v_2} = \frac{6 - x}{5}$ (giờ).
Vậy nếu anh ấy chèo truyền đến Q rồi đi bộ về nhà thì hết $T(x) = \frac{\sqrt{4 + x^2}}{3} + \frac{6 - x}{5}$ (giờ).
Tổng thời gian để chèo truyền và đi bộ về nhà của người đánh cá là
$$
T(x) = \frac{\sqrt{4 + x^2}}{3} + \frac{6 - x}{5}, \quad 0 \le x \le 6.
$$

Miền khảo sát của hàm số $T(x)$ là $[0; 6]$. Chú ý rằng, nếu $x = 0$ thì Q trùng với P, nếu $x = 6$ thì Q trùng với B.
Đạo hàm của hàm $T(x)$ là
$$
T'(x) = \frac{x}{3\sqrt{4 + x^2}} - \frac{1}{5}.
$$

Ta có: $T'(x) = 0 \Leftrightarrow \frac{x}{3\sqrt{4 + x^2}} = \frac{1}{5}$ hay $3\sqrt{4 + x^2} = 5x$. Từ giả thiết $x \ge 0$ ta suy ra $9(4 + x^2) = 25x^2$, hay $16x^2 = 36$. Vì $x = \frac{3}{2}$.
Vận dụng phương pháp tìm giá trị lớn nhất, giá trị nhỏ nhất của hàm số trên một đoạn, ta có:
$$
T(0) = \frac{28}{15}, T(6) = \frac{\sqrt{40}}{3}, T\left(\frac{3}{2}\right) = \frac{5}{6} + \frac{9}{10} = \frac{26}{15}.
$$

Vì giá trị $T\left(\frac{3}{2}\right)$ là giá trị nhỏ nhất trong ba giá trị trên, nên giá trị nhỏ nhất của $T(x)$ đạt được khi $x = \frac{3}{2}$.
Vậy để có thể về nhà trong thời gian ngắn nhất, anh ấy nên chèo truyền đến điểm Q cách P về phía bắc 1,5 km.
- b) Khi $v_1 = v_2 = 5$ (km/h) thì $T(x) = \frac{\sqrt{4 + x^2}}{5} + \frac{6 - x}{5}$, $x \in [0; 6]$.
---
*36*

Khi đó
$$
T'(x) = \frac{x}{5\sqrt{4+x^2}} - \frac{1}{5} = \frac{1}{5}\left(\frac{x}{\sqrt{4+x^2}} - 1\right) < 0, \forall x \in [0; 6].
$$

Hàm số $T(x)$ nghịch biến trên đoạn $[0; 6]$ nên giá trị nhỏ nhất của $T(x)$ đạt được khi $x = 6$, tức là khi $Q$ trùng $B$. vậy nếu chiếc truyền được gắn thêm động cơ và chạy với vận tốc 5 km/h thì anh ấy có thể lựa chọn quăng đường đi ngắn nhất là $AB$, tức là đi truyền thẳng từ $A$ về $B$.
L indun tập 1. Một vật được ném từ mặt đất lên trời xiên góc $\alpha$ so với phương nằm ngang với vận tốc ban đâu $v_0 = 9$ m/s (H.2.10). Khi đó quỹ đạo chuyển động của vật tuân theo phương
trình $y = \frac{-g}{2v_0^2\cos^2\alpha}x^2 + x\tan\alpha$, ở đó $x$ (mét) là khoảng cách vật bay được theo phương ngang từ điểm ném, $y$ (mét) là độ cao so với mặt đất của vật trong quá trình bay, $g$ là gia tốc trọng trường (theo Vật lí đại cương, Nhà xuất bản Giáo dục Việt Nam, 2016).
- a) Tính độ cao nhất của vật trên quỹ đạo và xác định thời điểm mà vật đạt được độ cao đó (giả sử gia tốc trọng trường là $g = 9,8$ m/s²).
- b) Xác định góc ném $\alpha$ để tầm ném xa của vật đạt giá trị lớn nhất.
> *Hình 2.10*

Ví dụ 2. (Định luật phản xạ ánh sáng)
Xét sự phản xạ ánh sáng trên một gương phẳng: Tia sáng đi từ điểm $A$ đến điểm $P$ trên gương phẳng, sau đó bị phản xạ đến điểm $B$ (H.2.11). Theo nguyên lí Fermat, tia sáng di chuyển sao cho đường truyền $APB$ là ngắn nhất. Chứng minh rằng khi đó góc tới $i$ bằng góc phản xạ $i'$.
## Giải

Theo nguyên lí Fermat, khi đường truyền $APB$ ngắn nhất thì mặt phẳng ($APB$) vuông góc với mặt phẳng gương.
Mặt phẳng qua $A, B$ và vuông góc với gương phẳng, cắt gương phẳng theo đường thẳng $d$. Gọi hình chiếu của $A, B$ xuống gương phẳng lần lượt là $A', B'$. Đặt $AA' = a, BB' = b$ và $A'B' = c$ không đổi.
Giả sử điểm $P$ tuỳ ý trên $d$, nằm trong đoạn $A'B'$ sao cho $A'P = x, 0 \le x \le c$.
Kí hiệu chiếu dài đường gấp khúc $APB$ là $L(x)$. Từ hình vẽ ta có
$$
L(x) = AP + PB = \sqrt{a^2 + x^2} + \sqrt{b^2 + (c-x)^2}, \quad 0 \le x \le c.
$$

Theo nguyên lí Fermat, ánh sáng tuân theo nguyên tắc đường đi ngắn nhất. vậy điểm $P$ thuộc đường thẳng $d$ sao cho chiều dài đường gấp khúc $APB$ (tức là $L(x)$) ngắn nhất. Lấy đạo hàm của hàm số $L(x)$ ta có
$$
L'(x) = \frac{x}{\sqrt{a^2 + x^2}} - \frac{c-x}{\sqrt{b^2 + (c-x)^2}}, \quad 0 \le x \le c.
$$

> *Hình 2.11*

---
*37*

Xét phương trình $L'(x) = 0$, ta có $\frac{x}{\sqrt{a^2 + x^2}} = \frac{c-x}{\sqrt{b^2 + (c-x)^2}}$.
Với $0 < x < c$ ta được phương trình $\frac{\sqrt{a^2 + x^2}}{x} = \frac{\sqrt{b^2 + (c-x)^2}}{c-x}$ hay $\sqrt{\left(\frac{a}{x}\right)^2} + 1 = \sqrt{\left(\frac{b}{c-x}\right)^2} + 1$.
Từ đó suy ra $\frac{a}{x} = \frac{b}{c-x}$ hay $x_0 = \frac{ac}{a+b}$.
Vận dụng phương pháp tìm giá trị lớn nhất, giá trị nhỏ nhất của hàm số $L(x)$ trên đoạn $[0; c]$, ta tính các giá trị:
$$
L(0) = a + \sqrt{b^2 + c^2}, \quad L(c) = b + \sqrt{a^2 + c^2}, \quad L(x_0) = \sqrt{(a+b)^2 + c^2}.
$$

Dễ thấy rằng $L(x_0)$ là giá trị nhỏ nhất trong các giá trị: $L(0)$, $L(c)$, $L(x_0)$.
Vậy $L(x)$ đạt giá trị nhỏ nhất tại $x_0 = \frac{ac}{a+b}$ thoả mãn $\frac{a}{x_0} = \frac{b}{c-x_0}$ hay $\cot i = \cot i'$, tức là $i = i'$.
Từ đó suy ra, khi đường gấp khúc APB ngắn nhất thì góc tới bằng góc phản xạ.
## Định luật phản xạ ánh sáng

- Tia phản xạ nằm trong cùng mặt phẳng với tia tới và đường pháp tuyến của gương tại điểm tới.
- Góc phản xạ bằng góc tới: $i' = i$.
## Lpolation tập 2. (Định luật khúc xạ ánh sáng)

Gọi $v_{kk}$ là vận tốc ánh sáng trong không khí và $v_n$ là vận tốc ánh sáng trong nước. Theo nguyên lí Fermat, một tia sáng di chuyển từ một điểm A trong không khí đến một điểm B trong nước theo đường gấp khúc APB sao cho tổng thời gian di chuyển là nhỏ nhất (H.2.13). Vận dụng đạo hàm tìm cực trị của hàm số $T(x)$ (tổng thời gian tia sáng đi từ A đến B theo đường gấp khúc APB) để chứng tỏ rằng khi $T(x)$ nhỏ nhất thì góc tới $i$ và góc khúc xạ $r$ thoả mãn
$$
\text{phương trình } \frac{\sin i}{\sin r} = \frac{v_{kk}}{v_n}.
$$

Phương trình này được gọi là Định luật Snell.
---
*38*

## 2. VẬN DỤNG ĐẠO HÀM ĐỀ GIẢI QUYẾT MỘT SỐ BÀI TOÁN TỐI ƯU TRONG KINH TẾ

Trong phần này, chúng ta sẽ thảo luận về một số ứng dụng của đạo hàm trong kinh tế học. Đầu tiên, chúng ta giới thiệu một số hàm số trong kinh tế học.
### NHẬN XÉT

## * **Hàm chi phí**

Nếu $C(x)$ là tổng chi phí mà công ty (doanh nghiệp) phải trả để sản xuất $x$ đơn vị hàng hoá thì $C(x)$ được gọi là **hàm chi phí**.
## * **Hàm cầu**

Gọi $p(x)$ là giá bán mỗi đơn vị hàng hoá khi giao dịch $x$ đơn vị hàng hoá. Khi đó $p(x)$ được gọi là **hàm cầu** (hay **hàm giá**) và hàm số này được kí vọng là hàm giảm theo biến $x$.
> *Hình 2.14*

## * **Hàm doanh thu**

Nếu $x$ đơn vị hàng hoá được bán với giá mỗi đơn vị $p(x)$, thì **hàm doanh thu**, kí hiệu là $R(x)$, được tính bởi công thức
$$
R(x) = x \cdot p(x).
$$

## * **Hàm lợi nhuận**

Nếu $x$ đơn vị hàng hoá được bán với giá mỗi đơn vị là $p(x)$, thì **hàm lợi nhuận**, kí hiệu là $P(x)$, được tính bởi công thức
$$
P(x) = R(x) - C(x) = xp(x) - C(x).
$$

> *Hình 2.15*

>> **Ví dụ 3.** Một cửa hàng đồ điện dân dụng đã bán được 200 máy sấy tóc mỗi tháng với giá mỗi máy là 150 nghìn đồng. Một cuộc khảo sát thị trường chỉ ra rằng, đối với mỗi khoản giảm giá 5 nghìn đồng cho người mua, số lượng máy sấy tóc bán ra sẽ tăng thêm 20 chiếc mỗi tháng.
- a) Tìm hàm cầu và hàm doanh thu.
- b) Cửa hàng nên giảm giá bao nhiêu để có doanh thu lớn nhất?
### Giải

Gọi $x$ là số lượng máy sấy tóc bán ra trong một tháng với giá là $p(x)$ (nghìn đồng), $x \ge 200$.
- a) Ta đã biết $p(200) = 150$. Vì mỗi khoản giảm giá 5 nghìn đồng cho người mua, số lượng máy sấy tóc bán ra sẽ tăng thêm 20 chiếc mỗi tháng, nên cho mỗi một chiếc máy sấy tóc bán thêm được thì giá phải giảm là $\frac{1}{20} \cdot 5$. Khi đó số lượng máy sấy tóc bán ra $x$ ($x \ge 200$), tăng thêm so với 200 chiếc là $x - 200$ (nghìn đồng).
---
*39*

Do vậy hàm cầu: $p(x) = 150 - \frac{1}{20} \cdot 5(x - 200) = 200 - \frac{1}{4}x$.
Hàm doanh thu: $R(x) = x \cdot p(x) = 200x - \frac{1}{4}x^2$.
b) Để tối đa hoá doanh thu, thì ta phải tìm giá trị lớn nhất của hàm $R(x)$ với $x \ge 200$.
Ta có $R'(x) = 200 - \frac{1}{2}x$; $R'(x) = 0$ khi $x = 400$. Sử dụng quy tắc xét dấu đạo hàm bậc nhất của hàm số, ta thấy $R(400) = 40\,000$ là giá trị lớn nhất của hàm doanh thu, đạt được khi $x = 400$. Khi đó giá của một chiếc máy sấy tóc là $p(400) = 100$ nghìn đồng. Tức là một chiếc máy sấy tóc giảm giá 50 nghìn đồng. vậy để tối đa hoá doanh thu, cửa hàng nên giảm giá 50 nghìn đồng.
» Ví dụ 4. Nhânepp Ngày Quốc tế phụ nữ 8 – 3, câu lạc bộ mĩ thuật của An muốn tổ chức kinh doanh thiệp chúc mùng ngày 8 – 3 để gây quỹ sinh hoạt cho câu lạc bộ. Mỗi tấm thiệp mua về với giá 8 nghìn đồng. Các bạn trong câu lạc bộ sẽ sáng tác thêm nội dung của thiệp (về thêm hình ảnh người, hoa cỏ, lời chúc...) và sau đó bán lại. Với mức giá bán 20 nghìn đồng cho 1 tấm thiệp, câu lạc bộ có thể bán được 500 chiếc. Cứ với mỗi 1 nghìn đồng giảm giá, số lượng hàng bán ra tăng thêm 50 chiếc. vậy câu lạc bộ nên để giá bán như thế nào để gây được nhiều quỹ sinh hoạt nhất?
## Giải

Gọi $x$ (nghìn đồng) là số tiền giảm giá cho mỗi tấm thiệp, $0 \le x \le 20$.
Số lượng tấm thiệp bán ra là: $500 + 50x$ (chiếc).
Hàm chi phí cho $500 + 50x$ tấm thiệp là $(500 + 50x) \cdot 8$ (nghìn đồng).
Hàm doanh thu cho $500 + 50x$ tấm thiệp là
$$
(500 + 50x) \cdot (20 - x) \text{ (nghìn đồng).}
$$

Khi đó lợi nhuận thu được là
$$
\begin{aligned} P(x) &= (20 - x)(500 + 50x) - 8 \cdot (500 + 50x) \\ &= (12 - x)(500 + 50x) = 6\,000 + 100x - 50x^2 \text{ (nghìn đồng).} \end{aligned}
$$

Để tối đa hoá lợi nhuận, thì ta phải tìm giá trị lớn nhất của hàm $P(x)$ với $0 \le x \le 20$.
Ta có $P'(x) = 100 - 100x = 0$ khi $x = 1$. Khi đó $P(1) = 6\,050$ (nghìn đồng) là giá trị lớn nhất của hàm lợi nhuận, đạt được khi $x = 1$. Tức là mỗi tấm thiệp nên giảm giá 1 nghìn đồng. vậy giá bán mới nên là 19 nghìn đồng thì câu lạc bộ sẽ gây được nhiều quỹ sinh hoạt nhất.
» Lpolation tập 3. Một doanh nghiệp tư nhân A chuyên kinh doanh xe gắn máy các loại. Hevi nay, doanh nghiệp đang tập trung chiến lược kinh doanh một loại xe máy với chi phí mua vào là 27 triệu đồng/chiếc và giá bán ra là 31 triệu đồng/chiếc. Với giá bán này thì số lượng xe bán ra mỗi năm là 600 chiếc. Nh�m tiêu punh dòng xe đang ăn khách này, doanh nghiệp dự định giảm giá bán. Ước tính rằng cứ giảm 1 triệu đồng/chiếc thì số lượng xe bán ra trong một năm tăng thêm 200 chiếc. vậy doanh nghiệp phải định giá bán mới là bao nhiêu để thu được lợi nhuận cao nhất?
---
*40*

## NHẬN XÉT

Chi phí biên là tốc độ thay đổi của hàm chi phí $C(x)$ đối với $x$, tức là đạo hàm $C'(x)$.
Đạo hàm $R'(x)$ của hàm doanh thu $R(x)$ được gọi là hàm doanh thu biên và là tốc độ thay đổi của doanh thu đối với số lượng đơn vị sản phẩm bán ra.
Hàm lợi nhuận biên là đạo hàm $P'(x)$ của hàm lợi nhuận.
>> **Ví dụ 5.** Nếu $C(x)$ là chi phí sản xuất $x$ đơn vị hàng hoá, thì chi phí trung bình cho mỗi đơn vị hàng hoá là $c(x) = \frac{C(x)}{x}$.
Biết rằng hàm chi phí cho bởi công thức
$$
C(x) = 3\,400 + 6x + 0,02x^2 \text{ (nghìn đồng).}
$$

- a) Hãy tìm chi phí, chi phí trung bình và chi phí biên ở mức sản xuất 500, 1 000, 2 000 đơn vị hàng hoá.
- b) Xác định mức sản xuất để chi phí trung bình là nhỏ nhất.
> *Hình 2.16*

## GIẢI

- a) Chi phí biên là
$$
C'(x) = 6 + 0,04x.
$$

Chi phí trung bình là
$$
c(x) = \frac{C(x)}{x} = \frac{3\,400}{x} + 6 + 0,02x.
$$

Khi đó ta có
<table><thead><tr><td>x</td><td>Chi phí C(x)</td><td>Chi phí biên C'(x)</td><td>Chi phí trung bình c(x) = C(x)/x</td></tr></thead><tbody><tr><td>500</td><td>11 400</td><td>26</td><td>22,8</td></tr><tr><td>1 000</td><td>29 400</td><td>46</td><td>29,4</td></tr><tr><td>2 000</td><td>95 400</td><td>86</td><td>47,7</td></tr></tbody></table>
---
*41*

b) Ta cần tìm $x$ để $c(x)$ nhỏ nhất. Ta có:
$$
c'(x) = \frac{-3400}{x^2} + 0,02; c'(x) = 0 \Leftrightarrow x^2 = \frac{3400}{0,02} = 170000 \Leftrightarrow x = 100\sqrt{17}.
$$

Khi đó $c(x)$ đạt giá trị nhỏ nhất tại $x = 100\sqrt{17} \approx 412,3$. Ta có $c(412) < c(413)$.
Do số đơn vị hàng hoá $x$ phải là số nguyên dương nên chi phí trung bình $c(x)$ là nhỏ nhất khi mức sản xuất là $x = 412$ đơn vị hàng hoá.
Luyện tập 4. Biết rằng $C(x) = 16\,000 + 500x - 1,64x^2 + 0,004x^3$ là hàm chi phí và $p(x) = 1\,700 - 7x$ là hàm cầu của $x$ đơn vị hàng hoá. Hãy tìm mức sản xuất để lợi nhuận là lớn nhất.
## BÀI TẬP

- 2.6. Một cửa sổ có dạng phía dưới là hình chữ nhật, phía trên là half hình tròn có đường kính bằng chiều rộng của hình chữ nhật (H.2.17). Biết độ dài mép ngoài của cửa sổ, phần sát tường (kể cả phần half đường tròn phía trên) là 10 m. Hãy tính các kích thước của hình chữ nhật để cửa sổ có diện tích lớn nhất (kết quả làm tròn đến chữ số thập phân thứ hai).
> *Hình 2.17*

- 2.7. Người ta muốn kéo một đường dây điện từ nhà máy điện đặt tại điểm $A$ đến một hòn đảo nhỏ $C$. Biết rằng nhà máy điện nằm sát bờ biển, bờ biển được coi là thẳng, khoảng cách $CB$ từ hòn đảo $C$ đến bờ biển là 1 km, khoảng cách giữa hai điểm $A$ và $B$ là 4 km. Mỗi kilômét dây điện nếu đặt ngầm dưới nước sẽ mất 5 000 USD, còn nếu đặt ngầm
---
*42*

dưới đất sẽ mất 3 000 USD. Người ta dự định kéo dây điện ngầm dưới đất từ điểm A đến một điểm S trên bờ biển, nằm giữa A và B, sau đó chạy ngầm dưới nước từ điểm S đến hòn đảo C (H. 2.18). Tìm vị trí của điểm S sao cho chi phí kéo đường dây điện là nhỏ nhất.
> *Hình 2.18*

- 2.8. Một xe khách tuyến có sức chứa tối đa là 60 hành khách. Nếu chuyển xe chở $x$ hành khách thì giá cho mỗi hành khách là $50\,000\left(3 - \frac{x}{40}\right)^2$ (đồng). Xe có doanh thu cao nhất khi chở bao nhiêu hành khách, và doanh thu đó bằng bao nhiêu?
- 2.9. Một công ty dự kiến chi 1 tỉ đồng sản xuất các thùng sơn hình trụ với dung tích $5\ l$. Giá sản xuất mặt xung quanh là $100$ nghìn đồng/$m^2$, giá sản xuất mặt đáy là $120$ nghìn đồng/$m^2$. Hỏi công ty có thể sản xuất được tối đa bao nhiêu thùng sơn? (Giả sử chi phí cho các mối nối không đáng kể)
- 2.10. Giả sử $C(x) = 18\,000 + 500x - 1,6x^2 + 0,004x^3$ (nghìn đồng) là hàm chi phí và $p(x) = 1\,500 - 3x$ (nghìn đồng) là hàm cầu của $x$ đơn vị một loại hàng hoá nào đó.
- a) Tìm công thức của hàm lợi nhuận $P(x)$, biết rằng hàm lợi nhuận bằng hiệu của hàm doanh thu và hàm chi phí.
- b) Tìm mức sản xuất $x$ để lợi nhuận thu được là lớn nhất.
---
*43*

