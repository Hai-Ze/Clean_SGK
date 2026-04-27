# Bai 17 Phương trình mặt cầu

================================================================================

### 3. CÔNG THỨC TÍNH GÓC GIỮA HAI MẠT PHỂNG

#### H03. Tim mối quan hệ của góc giữa hai mặt phẳng và góc giữa hai vecto pháp tuyến

Trong không gian $Oxyz$, cho hai mặt phẳng ($P$), ($Q$) tương ứng có các vecto pháp tuyến là $\vec{n} = (A; B; C)$, $\vec{n}' = (A'; B'; C')$. Lấy các đường thẳng $\Delta$, $\Delta'$ tương ứng có vecto chỉ phương $\vec{n}$, $\vec{n}'$. (H.5.36)
- a) Góc giữa hai mặt phẳng ($P$) và ($Q$) và góc giữa hai đường thẳng $\Delta$ và $\Delta'$ có mối quan hệ gì?
- b) Tính côsin của góc giữa hai mặt phẳng ($P$) và ($Q$).
> *Hình 5.36*

Trong không gian $Oxyz$, cho hai mặt phẳng ($P$), ($Q$) tương ứng có các vecto pháp tuyến là $\vec{n} = (A; B; C)$, $\vec{n}' = (A'; B'; C')$. Khi đó, góc giữa ($P$) và ($Q$), kí hiệu là $((P), (Q))$, được tính theo công thức:
$$
\cos((P), (Q)) = |\cos(\vec{n}, \vec{n}')| = \frac{|AA' + BB' + CC'|}{\sqrt{A^2 + B^2 + C^2} \cdot \sqrt{A'^2 + B'^2 + C'^2}}
$$

#### Ví dụ 3. Trong không gian $Oxyz$, tính góc giữa hai mặt phẳng ($P$) : $x + 2y + 2z - 1 = 0$ và ($Q$) : $x + y - z + 1 = 0$.

Giải
Các mặt phẳng ($P$), ($Q$) tương ứng có các vecto pháp tuyến là $\vec{n} = (1; 2; 2)$, $\vec{n}' = (1; 1; -1)$.
$$
\text{Ta có: } \cos((P), (Q)) = \frac{|1 \cdot 1 + 2 \cdot 1 + 2 \cdot (-1)|}{\sqrt{1^2 + 2^2 + 2^2} \cdot \sqrt{1^2 + 1^2 + (-1)^2}} = \frac{\sqrt{3}}{9}.
$$

Do đó $((P), (Q)) \approx 78,9^\circ$.
#### Lpolation tập 3. Trong không gian $Oxyz$, tính góc giữa hai mặt phẳng ($P$) : $x - \sqrt{2}y + z - 2 = 0$ và ($Oxz$) : $y = 0$.

#### Ví dụ 4. Trong không gian $Oxyz$, cho $A(0; 0; 4)$, $B(0; -3; 0)$, $C(0; 3; 0)$, $D(3; 0; 0)$. Tính góc giữa hai mặt phẳng ($ABD$) và ($ACD$).

Giải (H.5.37)
Mặt phẳng ($ABD$) có catch vecto chỉ phương là $\overline{BD} = (3; 3; 0)$ và $\overline{AD} = (3; 0; -4)$.
Suy ra ($ABD$) có vecto pháp tuyến $[\overline{BD}, \overline{AD}] = (-12; 12; -9)$.
Do đó $\vec{n} = (-4; 4; -3)$ cũng là vecto pháp tuyến của ($ABD$).
Mặt phẳng ($ACD$) có catch vecto chỉ phương là $\overline{AC} = (0; 3; -4)$ và $\overline{AD} = (3; 0; -4)$. Suy ra ($ACD$) có vecto pháp tuyến là $[\overline{AC}, \overline{AD}] = (-12; -12; -9)$. Do đó $\vec{m} = (4; 4; 3)$ cũng là vecto pháp tuyến của ($ACD$).
> *Hình 5.37*

---
*52*

Gọi $\varphi$ là góc giữa hai mặt phẳng (ABD) và (ACD). Khi đó:
$$
\cos \varphi = |\cos(\vec{n}, \vec{m})| = \frac{|-4 \cdot 4 + 4 \cdot 4 + (-3) \cdot 3|}{\sqrt{(-4)^2 + 4^2 + (-3)^2} \cdot \sqrt{4^2 + 4^2 + 3^2}} = \frac{9}{41}
$$

Vậy $\varphi \approx 77,3^\circ$.
Vận dụng. Hãy trả lời câu hỏi đã được nêu ra trong tình huống mở đầu.
## BÀI TẬP

5.20. Trong không gian Oxyz, tính góc giữa hai đường thẳng:
$$
\Delta_1: \begin{cases} x = 1 + 2t \\ y = 1 - t \\ z = 2 + 3t \end{cases} \text{ và } \Delta_2: \frac{x-2}{-1} = \frac{x+1}{1} = \frac{z-2}{2}.
$$

5.21. Trong không gian Oxyz, tính góc giữa trục Oz và mặt phẳng (P) : $x + 2y - z - 1 = 0$.
5.22. Tính góc giữa đường thẳng $\Delta$: $\frac{x+1}{-1} = \frac{y-3}{2} = \frac{z+2}{3}$ và mặt phẳng (P) : $x+y+z+3=0$.
5.23. Kim tự tháp Kheops ở Ai Cập có dạng hình chóp S.ABCD, có đáy là hình vuông với cạnh dài 230 m, các cạnh bên bằng nhau và dài 219 m (theo britannica.com) (H.5.38). Tính góc giữa hai mặt phẳng (SAB) và (SBC).
5.24. (H.5.39) Trong một bể hình lập phương cạnh 1 m có chứa một ít nước. Người ta đặt đáy bể nghiêng so với mặt phẳng nằm ngang. Biết rằng, lúc đó mặt nước có dạng hình bình hành ABCD và khoảng cách từ các điểm A, B, C đến đáy bể tương ứng là 40 cm, 44 cm, 48 cm.
> *Hình 5.38. Kim tự tháp Kheops*

- a) Khoảng cách từ điểm D đến đáy bể bằng bao nhiêu centimét? (Tính gần đúng, lấy giá trị nguyên.)
- b) Đáy bể nghiêng so với mặt phẳng nằm ngang một góc bao nhiêu độ?
> *Hình 5.39*

---
*53*

Bài 17
PHƯƠNG TRÌNH MẠT CẦU
## THUẬT NGỮ

- Phương trình mặt cầu
- Tâm và bán kính của mặt cầu
## KIẾN THỨC, KĨ NĂNG

- NHận biết phương trình mặt cầu.
- Xác định tâm và bán kính mặt cầu khi biết phương trình.
- Lập phương trình mặt cầu khi biết tâm và bán kính.
- Vận dụng kiến thức về phương trình mặt cầu để giải quyết một số bài toán liên quan đến thực tiễn.
Bằng ứng dụng Google Maps, thực hiện phép đo khoảng cách trên bề mặt Trái Đất từ vị trí 10°N, 15°E đến vị trí 80°N, 70°E ta sẽ được khoảng cách 8271,74 km (H.5.40). Cơ sở toán học cho việc thiết lập phần mềm tính công thức khoảng cách trên bề mặt Trái Đất là gì?
## 1. PHƯƠNG TRÌNH MẠT CẦU

Mặt cầu tâm I/ bán kính R (R > 0) là tập các điểm trong không gian cách I một khoảng bằng R.
Một điểm M được gọi là nằm trong mặt cầu tâm I/ bán kính R nếu $IM < R$ và được gọi là nằm ngoài mặt cầu đó nếu $IM > R$. Mỗi đường thẳng đi qua tâm mặt cầu đều cắt mặt cầu tại hai điểm phân biệt, đoạn thẳng nối hai điểm đó được gọi là một đường kính của mặt cầu. Mỗi đường kính của mặt cầu đều có trung điểm là tâm mặt cầu và có độ dài bằng hai lần bán kính mặt cầu.
> *Hình 5.40. Do khoảng cách trên bề mặt Trái Đất bằng Google Maps*

## H01. Tim phương trình mặt cầu biết tâm và bán kính

Trong không gian Oxyz, cho mặt cầu (S) tâm I(a; b; c) bán kính R (H.5.41). Khi đó, một điểm M(x; y; z) thuộc mặt cầu (S) khi và chỉ khi toạ độ của nó thoả mãn điều kiện gì?
Trong không gian Oxyz, mặt cầu (S) tâm I(a; b; c) bán kính R có phương trình
$$
(x - a)^2 + (y - b)^2 + (z - c)^2 = R^2.
$$

> *Hình 5.41*

---
*54*

## Chú ý

-úp điểm $M(x; y; z)$ nằm trong mặt cầu (S) nếu
$$
(x-a)^2 + (y-b)^2 + (z-c)^2 < R^2.
$$

-úp điểm $M(x; y; z)$ nằm ngoài mặt cầu (S) nếu
$$
(x-a)^2 + (y-b)^2 + (z-c)^2 > R^2.
$$

Ví dụ 1. Trong không gian Oxyz, cho mặt cầu (S) có phương trình $(x-1)^2 + (y+3)^2 + z^2 = 5$.
a) Xác định tâm và bán kính của (S).
b) Hỏi gốc toạ độ O(0; 0; 0) nằm trong, nằm ngoài hay thuộc mặt cầu (S)?
## Giải

- a) Ta viết lại phương trình của mặt cầu (S) dưới dạng: $(x-1)^2 + [y-(-3)]^2 + (z-0)^2 = (\sqrt{5})^2$. Vậy mặt cầu (S) có tâm $I(1; -3; 0)$ và bán kính $R = \sqrt{5}$.
- b) Ta có $OI^2 = (0-1)^2 + (0+3)^2 + (0-0)^2 = 10 > 5 = R^2$. Do đó, gốc toạ độ O(0; 0; 0) nằm ngoài mặt cầu (S).
Luyên tập 1. Trong không gian Oxyz, cho mặt cầu (S) có phương trình
$$
(x+2)^2 + y^2 + \left(z+\frac{1}{2}\right)^2 = \frac{9}{4}.
$$

a) Xác định tâm và bán kính của (S).
b) Hỏi điểm $M(2; 0; 1)$ nằm trong, nằm ngoài hay thuộc mặt cầu (S)?
Ví dụ 2. Trong không gian Oxyz, viết phương trình mặt cầu (S) trong các trường hợp sau:
a) Tâm $I(\frac{3}{2}; 0; -3)$, bán kính $R = \frac{9}{4}$.
b) Đường kính AB, với $A(1; 2; 1)$ và $B(3; 1; 5)$.
## Giải

a) Mặt cầu (S) có tâm $I(\frac{3}{2}; 0; -3)$ và có bán kính $R = \frac{9}{4}$ nên có phương trình:
$$
\left(x-\frac{3}{2}\right)^2 + (y-0)^2 + (z+3)^2 = \left(\frac{9}{4}\right)^2 \text{ hay } (S): \left(x-\frac{3}{2}\right)^2 + y^2 + (z+3)^2 = \frac{81}{16}.
$$

b) Đoạn thẳng AB có trung điểm là $J(2; \frac{3}{2}; 3)$.
$$
\text{Mặt cầu (S) có tâm } J \text{ và bán kính } R = \frac{1}{2}AB = \frac{1}{2}\sqrt{(3-1)^2 + (1-2)^2 + (5-1)^2} = \frac{\sqrt{21}}{2}.
$$

$$
\text{Do đó } (S): (x-2)^2 + \left(y-\frac{3}{2}\right)^2 + (z-3)^2 = \frac{21}{4}.
$$

Luyên tập 2. Trong không gian Oxyz, viết phương trình mặt cầu (S) trong các trường hợp sau:
a) Tâm là gốc toạ độ, bán kính $R = 1$.
b) Đường kính AB, với $A(1; -1; 2)$, $B(2; -3; -1)$.
---
*55*

Ví dụ 3. Trong không gian Oxyz, cho (S) là tập hợp các điểm $M(x; y; z)$ có toạ độ thoả mãn phương trình:
$$
x^2 + y^2 + z^2 - 2x + 4y - 6z - 2 = 0.
$$

Chứng minh rằng (S) là một mặt cầu. Xác định tâm và tính bán kính của mặt cầu đó.
Giải
Ta viết lại phương trình đã cho dưới dạng:
$$
(S): (x^2 - 2x + 1) + (y^2 + 4y + 4) + (z^2 - 6z + 9) = 16
$$

hay
$$
(S): (x - 1)^2 + (y + 2)^2 + (z - 3)^2 = 4^2.
$$

Vậy (S) là mặt cầu có tâm $I(1; -2; 3)$ và bán kính $R = 4$.
Lpolation 3. Trong không gian Oxyz, cho (S) là tập hợp các điểm $M(x; y; z)$ có toạ độ thoả mãn phương trình:
$$
(S): x^2 + y^2 + z^2 - 4x + 6y - 12 = 0.
$$

Chứng minh rằng (S) là một mặt cầu. Xác định tâm và tính bán kính của mặt cầu đó.
Nhận xét. Với $a, b, c, d$ là các hằng số, phương trình $x^2 + y^2 + z^2 - 2ax - 2by - 2cz + d = 0$ có thể viết lại thành $(x - a)^2 + (y - b)^2 + (z - c)^2 = a^2 + b^2 + c^2 - d$ và là phương trình của một mặt cầu (S) khi và chỉ khi $a^2 + b^2 + c^2 - d > 0$. Khi đó, (S) có tâm $I(a; b; c)$ và bán kính $R = \sqrt{a^2 + b^2 + c^2 - d}$.
Ví dụ 4. Trong không gian Oxyz, phương trình nào trong các phương trình sau là phương trình của một mặt cầu? Xác định tâm và tính bán kính của mặt cầu đó.
$$
a) x^2 + y^2 + z^2 - 2x + 3y - 8z + 100 = 0.
$$

$$
b) x^2 + y^2 + z^2 - 4x + 5y - 2z - \frac{3}{4} = 0.
$$

$$
c) x^2 + y^2 + z^2 - 2xy + 6y - 9z + 10 = 0.
$$

Giải
- a) Phương trình đã cho tương ứng với $a = 1, b = -\frac{3}{2}, c = 4, d = 100$. Trong trường hợp này, $a^2 + b^2 + c^2 - d = 1 + \frac{9}{4} + 16 - 100 < 0$. Do đó phương trình đã cho không phải là phương trình của một mặt cầu.
- b) Phương trình đã cho tương ứng với $a = 2, b = -\frac{5}{2}, c = 1, d = -\frac{3}{4}$. Trong trường hợp này, $a^2 + b^2 + c^2 - d = 4 + \frac{25}{4} + 1 + \frac{3}{4} = 12 > 0$. Do đó phương trình đã cho là phương trình của mặt cầu có tâm $I(2; -\frac{5}{2}; 1)$ và bán kính $R = \sqrt{12} = 2\sqrt{3}$.
- c) Phương trình đã cho không phải là phương trình của một mặt cầu vì xuất hiện $-2xy$ trong phương trình.
Lpolation 4. Trong không gian Oxyz, cho mặt cầu (S) có phương trình:
$$
x^2 + y^2 + z^2 + 4x - 5y + 6z + \frac{25}{4} = 0.
$$

Xác định tâm, tính bán kính của (S).
---
*56*

## 2. MỘT SỐ ỨNG DỤNG CỦA PHƯƠNG TRÌNH MẠT CẦU TRONG THỰC TIỂN

Trong mô hình toán học, bề mặt Trái Đất là mặt cầu với bán kính 6371 km (theo: science.nasa.gov/earth/facts/). Mỗi kinh tuyến là một nữa đường tròn có đường kính là trục của Trái Đất (đoạn thẳng nối cực Bắc N và cực Nam S). Kinh tuyến gốc là kinh tuyến đi qua Đài Thiên văn Greenwich ở London. Miets phẳng chứa kinh tuyến gốc chia Trái Đất làm hai nữa là bán cầu Đông và bán cầu Tây, nước ta nằm ở bán cầu Đông. Kinh độ của một điểm P trên bề mặt Trái Đất là số đo của góc nhị diện có hai mặt tương ứng chứa kinh tuyến gốc và kinh tuyến đi qua P (cạnh của góc nhị diện này là đường thẳng chứa trục Trái Đất). Kinh độ nhận giá trị trong đoạn từ 0° đến 180°. Vĩ độ của điểm P là số đo của góc giữa mặt phẳng chứa đường xích đạo và đường thẳng đi qua P và tâm O của Trái Đất. Vĩ độ nhận giá trị trong đoạn từ 0° đến 90°. Mỗi điểm trên bề mặt Trái Đất thuộc một trong hai bán cầu Bắc hoặc Nam và thuộc một trong hai bán cầu Đông hoặc Tây. Vì vậy, đi kèm với vĩ độ, còn có chữ E hoặc W nếu vị trí đó tương ứng thuộc bán cầu Đông hay bán cầu Tây và có chữ N, S nếu vị trí đó tương ứng ở bán cầu Bắc hay bán cầu Nam (Hình 5.42). Chẳng hạn, hồ Hoàn Kiểm (Hà Nội) ở vị trí: 21°01'51"N, 105°51'09"E (theo: maps.google.com). Vị trí trên mặt đất hoàn toàn xác định khi biết vĩ độ và kinh độ (bao gồm cả các kí hiệu N, S, E, W).
> *Hình 5.42*

Trong bài học này, ta xét Trái Đất trong không gian Oxyz, với O là tâm Trái Đất, tia Ox chứa giao điểm của kinh tuyến gốc và xích đạo, tia Oz chứa điểm cực Bắc N, tia Oy giao xích đạo tại điểm thuộc bán cầu Đông, 1 đơn vị dài trong không gian Oxyz tương ứng với 6 371 km trên thực tế. Như vậy, trong không gian Oxyz, bề mặt Trái Đất có phương trình: $x^2 + y^2 + z^2 = 1$.
Nếu biết vĩ độ và kinh độ của một vị trí trên mặt đất thì toạ độ của nó trong không gian cũng dễ dàng được xác định và ngược lại. Chẳng hạn, vị trí P có vĩ độ, kinh độ tương ứng là $\alpha^\circ N, \beta^\circ E$ ($0 < \alpha < 90, 0 < \beta < 180$) có toạ độ $P(\cos \alpha^\circ \cos \beta^\circ; \cos \alpha^\circ \sin \beta^\circ; \sin \alpha^\circ)$ (H.5.43), vị trí Q có vĩ độ, kinh độ tương ứng là $\alpha^\circ N, \beta^\circ W$ ($0 < \alpha < 90, 0 < \beta < 180$) thì có toạ độ $Q(\cos \alpha^\circ \cos \beta^\circ; -\cos \alpha^\circ \sin \beta^\circ; \sin \alpha^\circ)$ (H.5.44).
> *Hình 5.43*

> *Hình 5.44*

---
*57*

Ứng dụng Google Maps cho phép xác định khoảng cách giữa hai vị trí trên bề mặt Trái Đất khi biết vĩ độ và kinh độ của chúng. Khoảng cách giữa hai vị trí $P$ và $Q$ trên bề mặt Trái Đất là độ dài cung nhỏ $PQ$ của đường tròn có tâm $O$ và đi qua hai điểm $P, Q$. Cung tròn nói trên là đường đi ngắn nhất trên bề mặt Trái Đất từ $P$ đến $Q$. Trong ví dụ sau đây, ta sẽ tính khoảng cách giữa hai vị trí đã được nêu ra trong mở đâu bài học.
Quy ước: Trong phần này, kết quả phép tính được làm tròn đến chữ số thập phân thứ tư sau dấu phấy.
- >> **Ví dụ 5.** Biết rằng nếu vị trí $M$ có vĩ độ và kinh độ tương ứng là $\alpha^{\circ}N, \beta^{\circ}E$ ($0 < \alpha < 90, 0 < \beta < 90$) thì có toạ độ $M(\cos \alpha^{\circ} \cos \beta^{\circ}; \cos \alpha^{\circ} \sin \beta^{\circ}; \sin \alpha^{\circ})$. Tính khoảng cách trên mặt đất từ vị trí $P: 10^{\circ}N, 15^{\circ}E$ đến vị trí $Q: 80^{\circ}N, 70^{\circ}E$.
## Giải

Ta có
$$
P(\cos 10^{\circ} \cos 15^{\circ}; \cos 10^{\circ} \sin 15^{\circ}; \sin 10^{\circ}), Q(\cos 80^{\circ} \cos 70^{\circ}; \cos 80^{\circ} \sin 70^{\circ}; \sin 80^{\circ}).
$$

Suy ra
$$
\overrightarrow{OP} = (\cos 10^{\circ} \cos 15^{\circ}; \cos 10^{\circ} \sin 15^{\circ}; \sin 10^{\circ}), \overrightarrow{OQ} = (\cos 80^{\circ} \cos 70^{\circ}; \cos 80^{\circ} \sin 70^{\circ}; \sin 80^{\circ}).
$$

Do đó
$$
\begin{aligned} \overrightarrow{OP} \cdot \overrightarrow{OQ} &= \cos 10^{\circ} \cos 15^{\circ} \cos 80^{\circ} \cos 70^{\circ} + \cos 10^{\circ} \sin 15^{\circ} \cos 80^{\circ} \sin 70^{\circ} + \sin 10^{\circ} \sin 80^{\circ} \\ &\approx 0,2691. \end{aligned}
$$

Vì $P, Q$ thuộc mặt đất nên $|\overrightarrow{OP}| = |\overrightarrow{OQ}| = 1$.
$$
\text{Do đó } \cos \widehat{POQ} = \frac{\overrightarrow{OP} \cdot \overrightarrow{OQ}}{|\overrightarrow{OP}| \cdot |\overrightarrow{OQ}|} \approx 0,2691. \text{ Suy ra } \widehat{POQ} \approx 74,3893^{\circ}.
$$

Mặt khác, đường tròn tâm $O$, đi qua $P, Q$ có bán kính 1 và chu vi là $2\pi \approx 6,2832$, nên cung nhỏ $\widehat{PQ}$ của đường tròn đó có độ dài xấp xỉ bằng $\frac{74,3893}{360} \cdot 6,2832 \approx 1,2983$.
Do 1 đơn vị dài trong không gian $Oxyz$ tương ứng với 6 371 km trên thực tế, nên khoảng cách trên mặt đất giữa hai vị trí $P, Q$ xấp xỉ bằng $1,2983 \cdot 6371 = 8271,4693$ (km).
- >> **Lpolation tập 5.** Tính khoảng cách trên mặt đất từ vị trí $A$ là giao giữa kinh tuyến gốc với xích đạo đến vị trí $B: 45^{\circ}N, 30^{\circ}E$.
- >> **Trải nghiệm.** Trên Google Maps, thực hiện phép đo khoảng cách từ vị trí $0^{\circ}N, 0^{\circ}E$ đến vị trí $45^{\circ}N, 30^{\circ}E$ và so sánh với kết quả tính được ở Lpolation tập 5.
---
*58*

## BÀI TẬP

- 5.25. Trong không gian Oxyz, cho mặt cầu (S) có phương trình $\left(x - \frac{1}{2}\right)^2 + (y + 1)^2 + z^2 = 9$. Xác định tâm và bán kính của (S).
- 5.26. Trong không gian Oxyz, viết phương trình của mặt cầu (S) có tâm $I(-2; 0; 5)$ và bán kính $R = 2$.
- 5.27. Trong không gian Oxyz, viết phương trình của mặt cầu (S) có tâm $I(0; 3; -1)$ và có bán kính bằng khoảng cách từ $I$ đến mặt phẳng (P) : $3x + 2y - z = 0$.
- 5.28. Trong không gian Oxyz, cho mặt cầu (S) : $x^2 + y^2 + z^2 + 2x - 2y + 8z - 18 = 0$. Xác định tâm, tính bán kính của (S).
- 5.29. Trong không gian Oxyz, phương trình nào trong các phương trình sau là phương trình mặt cầu? Xác định tâm và tính bán kính của mặt cầu đó.
a) $x^2 + y^2 + z^2 - 2x - 5z + 30 = 0$;

b) $x^2 + y^2 + z^2 - 4x + 2y - 2z = 0$;

c) $x^3 + y^3 + z^3 - 2x + 6y - 9z - 10 = 0$;

d) $x^2 + y^2 + z^2 + 5 = 0$.

- 5.30. Trong không gian Oxyz, một thiết bị phát sóng đặt tại vị trí $A(2; 0; 0)$. Vùng phủ sóng của thiết bị có bán kính bằng 1. Hỏi vị trí $M(2; 1; 1)$ có thuộc vùng phủ sóng của thiết bị nói trên hay không?
## Em có biết?

Hệ thống định vị toàn cầu GPS (Global Positioning System) được vận hành bởi chính phủ Hoa Kỳ, bất kì ai có thiết bị thu GPS đều có thể truy cập để sử dụng miễn phí.
GPS hoạt động bằng cách truyền tín hiệu từ mạng dưới các vệ tinh quay quanh Trái Đất đến thiết bị thu GPS trên mặt đất. Bộ thu GPS sử dụng tín hiệu nhận được để xác định khoảng cách từ thiết bị đó đến các vệ tinh. Khoảng cách được xác định thông qua thời gian truyền tin và vận tốc tín hiệu. Vận tốc tín hiệu bằng vận tốc ánh sáng, do đó, vấn đề quan trọng nhất còn lại là xác định được chính xác thời gian truyền tín hiệu. Mỗi vệ tinh GPS có một đồng hồ nguyên tử (loại đồng hồ đo thời gian chính xác nhất hiện nay) được sử dụng để đo thời gian cần thiết để tín hiệu GPS truyền từ vệ tinh đến máy thu. Bộ thu GPS cũng có đồng hồ đo thời gian. Việc đồng bộ hoá đồng hồ giữa nơi phát và nơi thu có ảnh hướng tới tính chính xác của phép đo.
Các vệ tinh GPS bay theo các quỹ đạo xác định, quanh Trái Đất, hai vòng mỗi ngày và ở độ cao khoảng 20 200 km so với mặt đất. Do vậy, tại mỗi thời điểm, người ta luôn biết được vị trí của mỗi vệ tinh.
Tính đến năm 2023, có 31 vệ tinh trong hệ thống GPS và có hơn 20 vệ tinh trong số đó đang hoạt động. Nhìn chung, để xác định vị trí của thiết bị trên mặt đất, cần tới thông tin khoảng cách từ thiết bị đó đến 3 vệ tinh. tại những thời điểm mà các vệ tinh ở vị trí đặc biệt thì số vệ tinh cần thiết có thể ít hơn hoặc nhiều hơn 3. Tuy vậy, càng đo được nhiều khoảng cách đến các vệ tinh, vị trí của thiết bị thu càng được xác định chính xác. Quỹ đạo của các vệ tinh được sắp xếp sao cho tại mỗi thời điểm, mỗi vị trí trên mặt đất đều có thể nhìn thấy ít nhất 4 vệ tinh trong số các vệ tinh đang hoạt động (và vì vậy, thiết bị có thể nhận được tín hiệu từ các vệ tinh đó).
(Theo: nist.gov và globalgpssystems.com)
---
*59*

Toán học cho phép thiết lập công thức xác định vị trí của thiết bị theo vị trí của các vệ tinh và khoảng cách tương ứng, nhờ đó có thể lập trình tính toán xác định vị trí của thiết bị. Ta hãy xét một trường hợp cụ thể sau đây:
Trong không gian Oxyz, giả sử tại một thời điểm, một thiết bị GPS xác định được khoảng cách từ nó tới ba vệ tinh A, B, C tương ứng là $\sqrt{5}$, $\sqrt{2}$, 2. Tại thời điểm đó, các vệ tinh trên ở vị trí có toạ độ là A(2;0;0), B(0;2;0), C$\left(0;\frac{11}{4};\frac{\sqrt{7}}{4}\right)$. Từ thông tin trên, ta hoàn toàn có thể xác định toạ độ cũng như vĩ độ và kinh độ của vị trí thiết bị GPS.
- Giả sử tại thời điểm đã cho, thiết bị GPS ở vị trí $P(x; y; z)$.
Do thiết bị thuộc mặt đất và $PA = \sqrt{5}$ nên
$$
x^2 + y^2 + z^2 = 1 \quad (1) \text{ và } (x-2)^2 + y^2 + z^2 = 5 \quad (2).
$$

Trừ vế theo vế của (1) và (2), ta được $4x - 4 = -4$. Vậy $x = 0$.
$$
\text{Do } PB = \sqrt{2} \text{ nên } x^2 + (y-2)^2 + z^2 = 2 \quad (3).
$$

Trừ vế theo vế của (1) và (3), ta được $4y - 4 = -1$. Vậy $y = \frac{3}{4}$.
Thay $x = 0, y = \frac{3}{4}$ vào phương trình (1), ta được $0^2 + \frac{9}{16} + z^2 = 1$.
Suy ra $z = \frac{\sqrt{7}}{4}$ hoặc $z = -\frac{\sqrt{7}}{4}$. Kiểm tra điều kiện $PC = 2$, ta thấy chỉ có điểm $P\left(0;\frac{3}{4};\frac{\sqrt{7}}{4}\right)$ thoả mãn.
- Vị trí P của GPS có tung độ dương nên thuộc bán cầu Đông và có cao độ dương nên thuộc bán cầu Bắc. Gọi vĩ độ, kinh độ của P tương ứng là $\alpha^\circ N, \beta^\circ E$ ($0 < \alpha < 90, 0 < \beta < 180$). Khi đó $P(\cos \alpha^\circ \cos \beta^\circ; \cos \alpha^\circ \sin \beta^\circ; \sin \alpha^\circ)$.
Mặt khác, ta có $P\left(0;\frac{3}{4};\frac{\sqrt{7}}{4}\right)$ nên $\sin \alpha^\circ = \frac{\sqrt{7}}{4}$. Do đó $\alpha \approx 41,4096$.
Ta có $\cos \alpha^\circ \neq 0$ và $\cos \alpha^\circ \cos \beta^\circ = 0$ nên $\cos \beta^\circ = 0$.
Vậy $\beta = 90$ và do đó vị trí của GPS (xấp xỉ) là $41,4096^\circ N, 90^\circ E$.
---
*60*

BÀI TẬP CUỐI CHƯƠNG V
## A - TRẮC NGHIỆM

- 5.31. Trong không gian Oxyz, cho mặt phẳng (P) : $x - 2y - 3z + 1 = 0$. Một vecto pháp tuyến của mặt phẳng (P) có toạ độ là
- A. (1; 2; 3).
- B. (1; -2; 3).
- C. (1; 2; -3).
- D. (1; -2; -3).
- 5.32. Trong không gian Oxyz, phương trình mặt phẳng (P) đi qua điểm $I(1; -1; 2)$ và nhận vecto $\vec{n} = (2; 1; -1)$ làm một vecto pháp tuyến là
- A. $x - y + 2z + 1 = 0$.
- B. $x - y + 2z - 6 = 0$.
- C. $2x + y - z - 1 = 0$.
- D. $2x + y - z + 1 = 0$.
- 5.33. Trong không gian Oxyz, cho đường thẳng $d$: $\frac{x-1}{2} = \frac{y+2}{1} = \frac{z-3}{-2}$. Một vecto chỉ phương của đường thẳng $d$ có toạ độ là
- A. (1; -2; 3).
- B. (2; 1; -2).
- C. (2; 1; 2).
- D. (1; 2; 3).
- 5.34. Trong không gian Oxyz, cho đường thẳng $d$: $\begin{cases} x = 1 + 2t \\ y = -2 + t \\ z = 3 - t. \end{cases}$ Một vecto chỉ phương của đường thẳng $d$ có toạ độ là
- A. (1; -2; 3).
- B. (2; 0; 0).
- C. (2; 1; -1).
- D. (2; 1; 1).
- 5.35. Trong không gian Oxyz, phương trình đường thẳng $d$ đi qua $I(2; -1; 1)$ và nhận vecto $\vec{u} = (1; 2; -3)$ làm một vecto chỉ phương là
- A. $\frac{x-1}{2} = \frac{y-2}{-1} = \frac{z+3}{1}$.
- B. $\frac{x-2}{1} = \frac{y-1}{2} = \frac{z-1}{-3}$.
- C. $\frac{x-2}{1} = \frac{y+1}{2} = \frac{z-1}{-3}$.
- D. $\frac{x-1}{2} = \frac{y-2}{1} = \frac{z+3}{1}$.
- 5.36. Trong không gian Oxyz, cho hai điểm $A(-1; 0; -1)$, $B(2; 1; 1)$. Phương trình đường thẳng $AB$ là
- A. $\begin{cases} x = 1 + 3t \\ y = t \\ z = 1 + 2t. \end{cases}$
- B. $\begin{cases} x = -1 + t \\ y = t \\ z = -1 + 2t. \end{cases}$
- C. $\begin{cases} x = 2 + t \\ y = 1 + t \\ z = 1 + 2t. \end{cases}$
- D. $\begin{cases} x = -1 + 3t \\ y = t \\ z = -1 + 2t. \end{cases}$
- 5.37. Trong không gian Oxyz, phương trình đường thẳng $d$ đi qua $I(2; 1; -3)$ và vuông góc với mặt phẳng (P) : $x - 2y + z - 3 = 0$ là
- A. $\frac{x-2}{1} = \frac{y-1}{-2} = \frac{z+3}{1}$.
- B. $\frac{x-2}{1} = \frac{y-1}{2} = \frac{z-3}{1}$.
- C. $\frac{x-2}{1} = \frac{y-1}{-2} = \frac{z-3}{1}$.
- D. $\frac{x-2}{1} = \frac{y-1}{2} = \frac{z+3}{1}$.
---
*61*

