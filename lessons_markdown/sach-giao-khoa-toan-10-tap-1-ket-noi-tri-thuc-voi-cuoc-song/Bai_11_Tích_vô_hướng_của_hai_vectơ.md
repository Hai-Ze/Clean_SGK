# Bai 11 Tích vô hướng của hai vectơ

================================================================================

## BÀI TẬP

- 4.16. Trong mặt phẳng toạ độ Oxy, cho các điểm $M(1; 3)$, $N(4; 2)$.
- a) Tính độ dài của các đoạn thẳng $OM$, $ON$, $MN$.
- b) Chứng minh rằng tam giác $OMN$ vuông cân.
- 4.17. Trong mặt phẳng toạ độ Oxy, cho các vecto $\vec{a} = 3\vec{i} - 2\vec{j}$, $\vec{b} = (4; -1)$ và các điểm $M(-3; 6)$, $N(3; -3)$.
- a) Tìm mối liên hệ giữa các vecto $\overline{MN}$ và $2\vec{a} - \vec{b}$.
- b) Các điểm $O$, $M$, $N$ có thẳng hàng hay không?
- c) Tìm điểm $P(x; y)$ để $OMNP$ là một hình bình hành.
- 4.18. Trong mặt phẳng toạ độ Oxy, cho các điểm $A(1; 3)$, $B(2; 4)$, $C(-3; 2)$.
- a) Hãy giải thích vì sao các điểm $A$, $B$, $C$ không thẳng hàng.
- b) Tìm toạ độ trung điểm $M$ của đoạn thẳng $AB$.
- c) Tìm toạ độ trọng tâm $G$ của tam giác $ABC$.
- d) Tìm điểm $D(x; y)$ để $O(0; 0)$ là trọng tâm của tam giác $ABD$.
- 4.19. Hypotenuse của một tàu thuỷ được thể hiện trên một mặt phẳng toạ độ như sau: Tàu khởi hành từ vị trí $A(1; 2)$ chuyển động thẳng đều với vận tốc (tính theo giờ) được biểu thị bởi vecto $\vec{v} = (3; 4)$. Xác định vị trí của tàu (trên mặt phẳng toạ độ) tại thời điểm sau khi khởi hành 1,5 giờ.
- 4.20. Trong Hình 4.38, quân mã đang ở vị trí có toạ độ $(1; 2)$. Hỏi sau một nước đi, quân mã có thể đến những vị trí nào?
> *Hình 4.38*

Ben có thể tìm hiểu để biết quy tắc đi của quân mã.
---
*65*

## 2. TÍCH VÔ HƯỚNG CỦA HAI VECTƠ

> *Hình 4.42*

Trong Vật lí, nếu lực $\vec{F}$ không đổi tác động vào một vật và điểm đặt của lực chuyển động thẳng từ $M$ tới $N$, thì công $A$ của lực $\vec{F}$ được tính theo công thức:
$$
A = |\vec{F}| \cdot |\overline{MN}| \cdot \cos(\vec{F}, \overline{MN}),
$$

trong đó $|\vec{F}|$ là độ lớn của lực $\vec{F}$ (theo đơn vị Newton);
$|\overline{MN}|$ là độ dài của vecto $MN$ (theo đơn vị mét);
$(\vec{F}, \overline{MN})$ là góc giữa hai vecto $\vec{F}$ và $\overline{MN}$.
Toán học gọi giá trị $A$ (không kể đơn vị đo) trong biểu thức nói trên là tích vô hướng của hai vecto $\vec{F}$ và $\overline{MN}$.
Tích vô hướng của hai vecto $\vec{u}$ và $\vec{v}$ là một số, kí hiệu là $\vec{u} \cdot \vec{v}$, được xác định bởi công thức sau:
$$
\vec{u} \cdot \vec{v} = |\vec{u}| \cdot |\vec{v}| \cdot \cos(\vec{u}, \vec{v}).
$$

Khi nào thì tích vô hướng của hai vecto $\vec{u}, \vec{v}$ là một số dương? Là một số âm?
### Chú ý

$$
\bullet \vec{u} \perp \vec{v} \Leftrightarrow \vec{u} \cdot \vec{v} = 0.
$$

- $\vec{u} \cdot \vec{u}$ còn được viết là $\vec{u}^2$ và được gọi là **bình phương vô hướng** của vecto $\vec{u}$. Ta có $\vec{u}^2 = |\vec{u}| \cdot |\vec{u}| \cdot \cos 0^\circ = |\vec{u}|^2$.
Bình phương vô hướng của một vecto bằng bình phương độ dài của vecto đó.
Khi nào thì $(\vec{u} \cdot \vec{v})^2 = \vec{u}^2 \cdot \vec{v}^2$?
### Ví dụ 2. Cho hình vuông $ABCD$ có cạnh bằng $a$.
Tính các tích vô hướng sau: $\overline{AB} \cdot \overline{AD}$, $\overline{AB} \cdot \overline{AC}$, $\overline{AB} \cdot \overline{BD}$.
Giải. Vì $(\overline{AB}, \overline{AD}) = 90^\circ$ nên $\overline{AB} \cdot \overline{AD} = 0$.
Hình vuông có cạnh bằng $a$ nên có đường chéo bằng $a\sqrt{2}$.
Mặt khác, $(\overline{AB}, \overline{AC}) = 45^\circ$, $(\overline{AB}, \overline{BD}) = 135^\circ$, do đó
$$
\overline{AB} \cdot \overline{AC} = AB \cdot AC \cdot \cos 45^\circ = a \cdot a\sqrt{2} \cdot \frac{\sqrt{2}}{2} = a^2;
$$

$$
\overline{AB} \cdot \overline{BD} = AB \cdot BD \cdot \cos 135^\circ = a \cdot a\sqrt{2} \cdot \left(-\frac{\sqrt{2}}{2}\right) = -a^2.
$$

> *Hình 4.43*

### Lpolation tập 2. Cho tam giác $ABC$ có
$$
BC = a, CA = b, AB = c.
$$

Hãy tính $\overline{AB} \cdot \overline{AC}$ theo $a, b, c$.
Hãy nhớ lại Định lí côsin.
---
*67*

### 3. BIỂU THỨC TOẠ ĐỘ VÀ TÍNH CHẤT CỦA TÍCH VÔ HƯỚNG

- H02. Cho hai vecto cùng phương $\vec{u} = (x; y)$ và $\vec{v} = (kx; ky)$. Hãy kiểm tra công thức $\vec{u} \cdot \vec{v} = k(x^2 + y^2)$ theo từng trường hợp sau:
- a) $\vec{u} = \vec{0}$;
- b) $\vec{u} \neq \vec{0}$ và $k \ge 0$;
- c) $\vec{u} \neq \vec{0}$ và $k < 0$.
- H03. Trong mặt phẳng toạ độ Oxy, cho hai vecto không cùng phương $\vec{u} = (x; y)$ và $\vec{v} = (x'; y')$.
- a) Xác định toạ độ của các điểm A và B sao cho $\overrightarrow{OA} = \vec{u}$, $\overrightarrow{OB} = \vec{v}$.
- b) Tính $AB^2, OA^2, OB^2$ theo toạ độ của A và B.
- c) Tính $\overrightarrow{OA} \cdot \overrightarrow{OB}$ theo toạ độ của A, B.
Để ý rằng, theo Định lí côsin, ta có:
$$
\overrightarrow{OA} \cdot \overrightarrow{OB} = \frac{OA^2 + OB^2 - AB^2}{2}
$$

Tích vô hướng của hai vecto $\vec{u} = (x; y)$ và $\vec{v} = (x'; y')$ được tính theo công thức:
$$
\vec{u} \cdot \vec{v} = xx' + yy'.
$$

#### NHận xét

- Hai vecto $\vec{u}$ và $\vec{v}$ vuông góc với nhau khi và chỉ khi $xx' + yy' = 0$.
- Bình phương vô hướng của $\vec{u}(x; y)$ là $\vec{u}^2 = x^2 + y^2$.
- Nếu $\vec{u} \neq \vec{0}$ và $\vec{v} \neq \vec{0}$ thì $\cos(\vec{u}, \vec{v}) = \frac{\vec{u} \cdot \vec{v}}{|\vec{u}| \cdot |\vec{v}|} = \frac{xx' + yy'}{\sqrt{x^2 + y^2} \cdot \sqrt{x'^2 + y'^2}}$.
- Ví dụ 3. Trong mặt phẳng toạ độ Oxy, tính tích vô hướng của các.cập vecto sau:
- a) $\vec{u} = (2; -3)$ và $\vec{v} = (5; 3)$;
- b) Hai vecto đơn vị $\vec{i}$ và $\vec{j}$ tương ứng của các trục Ox, Oy.
####

- a) Ta có: $\vec{u} \cdot \vec{v} = 2 \cdot 5 + (-3) \cdot 3 = 10 - 9 = 1$.
- b) Vì $\vec{i} = (1; 0)$ và $\vec{j} = (0; 1)$ nên $\vec{i} \cdot \vec{j} = 1 \cdot 0 + 0 \cdot 1 = 0$.
- Lpolation tập 3. Tính tích vô hướng và góc giữa hai vecto $\vec{u} = (0; -5)$, $\vec{v} = (\sqrt{3}; 1)$.
- H04. Cho ba vecto $\vec{u} = (x_1; y_1)$, $\vec{v} = (x_2; y_2)$, $\vec{w} = (x_3; y_3)$.
- a) Tính $\vec{u} \cdot (\vec{v} + \vec{w}), \vec{u} \cdot \vec{v} + \vec{u} \cdot \vec{w}$ theo toạ độ của các vecto $\vec{u}, \vec{v}, \vec{w}$.
- b) So sánh $\vec{u} \cdot (\vec{v} + \vec{w})$ và $\vec{u} \cdot \vec{v} + \vec{u} \cdot \vec{w}$.
- c) So sánh $\vec{u} \cdot \vec{v}$ và $\vec{v} \cdot \vec{u}$.
---
*68*

## Tính chất của tích vô hướng

Với ba vecto $\vec{u}, \vec{v}, \vec{w}$ bất kì và mọi số thực $k$, ta có:
$$
\bullet \vec{u} \cdot \vec{v} = \vec{v} \cdot \vec{u} \quad (\text{tính chất giao hoán});
$$

$$
\bullet \vec{u} \cdot (\vec{v} + \vec{w}) = \vec{u} \cdot \vec{v} + \vec{u} \cdot \vec{w} \quad (\text{tính chất phân phối đối với phép cộng});
$$

$$
\bullet (k\vec{u}) \cdot \vec{v} = k(\vec{u} \cdot \vec{v}) = \vec{u} \cdot (k\vec{v}).
$$

**Chú ý.** Từ các tính chất trên, ta có thể chứng minh được:
$$
\vec{u} \cdot (\vec{v} - \vec{w}) = \vec{u} \cdot \vec{v} - \vec{u} \cdot \vec{w} \quad (\text{tính chất phân phối đối với phép trừ});
$$

$$
(\vec{u} + \vec{v})^2 = \vec{u}^2 + 2\vec{u} \cdot \vec{v} + \vec{v}^2; \quad (\vec{u} - \vec{v})^2 = \vec{u}^2 - 2\vec{u} \cdot \vec{v} + \vec{v}^2;
$$

$$
(\vec{u} + \vec{v}) \cdot (\vec{u} - \vec{v}) = \vec{u}^2 - \vec{v}^2.
$$

## Ví dụ 4. (Ứng dụng của vecto trong bài toán hình học)

Cho điểm $M$ thay đổi trên đường tròn tâm $O$ ngoại tiếp tam giác đều $ABC$ cho trước. Chứng minh rằng $MA^2 + MB^2 + MC^2$ không đổi.
###

**Cách 1 (Dùng toạ độ).** Xét hệ trục toạ độ có gốc với tâm $O$ của đường tròn ngoại tiếp tam giác $ABC$. Gọi toạ độ của các điểm là $A(x_A; y_A)$, $B(x_B; y_B)$, $C(x_C; y_C)$, $M(x; y)$. Vì tam giác $ABC$ đều nên tâm đường tròn ngoại tiếp $O(0; 0)$ đồng thời là trọng tâm của tam giác. Do đó $x_A + x_B + x_C = 0$ và $y_A + y_B + y_C = 0$.
$$
\text{Vì } OM^2 = OA^2 = R^2 \text{ nên } x^2 + y^2 = x_A^2 + y_A^2 = R^2.
$$

$$
\text{Vậy } MA^2 = (x - x_A)^2 + (y - y_A)^2 = (x^2 + y^2) + (x_A^2 + y_A^2) - 2xx_A - 2yy_A = 2R^2 - 2xx_A - 2yy_A.
$$

$$
\text{Tương tự } MB^2 = 2R^2 - 2xx_B - 2yy_B \text{ và } MC^2 = 2R^2 - 2xx_C - 2yy_C.
$$

$$
\text{Do đó } MA^2 + MB^2 + MC^2 = 6R^2 - 2x(x_A + x_B + x_C) - 2y(y_A + y_B + y_C) = 6R^2 \text{ (không đổi).}
$$

## **Cách 2 (Dùng tích vô hướng).** (H.4.44)

Vì tam giác $ABC$ đều nên tâm $O$ của đường tròn ngoại tiếp đồng thời là trọng tâm của tam giác. vậy $\vec{OA} + \vec{OB} + \vec{OC} = \vec{0}$.
Giả sử ($O$) có bán kính $R$. Ta có:
$$
\begin{aligned} MA^2 + MB^2 + MC^2 &= \vec{MA}^2 + \vec{MB}^2 + \vec{MC}^2 \\ &= (\vec{MO} + \vec{OA})^2 + (\vec{MO} + \vec{OB})^2 + (\vec{MO} + \vec{OC})^2 \\ &= 3\vec{MO}^2 + 2\vec{MO} \cdot \vec{OA} + 2\vec{MO} \cdot \vec{OB} + 2\vec{MO} \cdot \vec{OC} + \vec{OA}^2 + \vec{OB}^2 + \vec{OC}^2 \\ &= 3MO^2 + 2\vec{MO} \cdot (\vec{OA} + \vec{OB} + \vec{OC}) + 3R^2 = 3R^2 + 2\vec{MO} \cdot \vec{0} + 3R^2 = 6R^2. \end{aligned}
$$

Vậy $MA^2 + MB^2 + MC^2$ không đổi khi $M$ thay đổi trên ($O$).
> *Hình 4.44*

---
*69*

Luyên tập 4. Cho tam giác ABC với $A(-1; 2)$, $B(8; -1)$, $C(8; 8)$. Gọi $H$ là trực tâm của tam giác.
- a) Chứng minh rằng $\overline{AH} \cdot \overline{BC} = \vec{0}$ và $\overline{BH} \cdot \overline{CA} = \vec{0}$.
- b) Tìm toạ độ của $H$.
- c) Giải tam giác ABC.
> *Hình 4.45*

Vận dụng. Một lực $\vec{F}$ không đổi tác động vào một vật và điểm đặt của lực chuyển động thẳng từ $A$ đến $B$. Lực $\vec{F}$ được phân tích thành hai lực thành phần là $\vec{F}_1$ và $\vec{F}_2$ ($\vec{F} = \vec{F}_1 + \vec{F}_2$).
- a) Dựa vào tính chất của tích vô hướng, hãy giải thích vì sao công sinh bởi lực $\vec{F}$ (đã được đề cập ở trên) bằng tổng của các công sinh bởi các lực $\vec{F}_1$ và $\vec{F}_2$.
- b) Giả sử các lực thành phần $\vec{F}_1$, $\vec{F}_2$ tương ứng cùng phương, vuông góc với phương chuyển động của vật. Hãy tìm mối quan hệ giữa các công sinh bởi lực $\vec{F}$ và lực $\vec{F}_1$.
> *Hình 4.46*

## BÀI TẬP

4.21. Trong mặt phẳng toạ độ Oxy, hãy tính góc giữa hai vecto $\vec{a}$ và $\vec{b}$ trong mỗi trường hợp sau:
a) $\vec{a} = (-3; 1)$, $\vec{b} = (2; 6)$;

b) $\vec{a} = (3; 1)$, $\vec{b} = (2; 4)$;

c) $\vec{a} = (-\sqrt{2}; 1)$, $\vec{b} = (2; -\sqrt{2})$.

4.22. Tìm điều kiện của $\vec{u}, \vec{v}$ để:
a) $\vec{u} \cdot \vec{v} = |\vec{u}| \cdot |\vec{v}|$;

b) $\vec{u} \cdot \vec{v} = -|\vec{u}| \cdot |\vec{v}|$.

4.23. Trong mặt phẳng toạ độ Oxy, cho hai điểm $A(1; 2)$, $B(-4; 3)$. Gọi $M(t; 0)$ là một điểm thuộc trục hoành.
- a) Tính $\overline{AM} \cdot \overline{BM}$ theo $t$.
- b) Tìm $t$ để $\overline{AMB} = 90^\circ$.
4.24. Trong mặt phẳng toạ độ Oxy, cho ba điểm không thẳng hàng $A(-4; 1)$, $B(2; 4)$, $C(2; -2)$.
- a) Giải tam giác ABC.
- b) Tìm toạ độ trực tâm $H$ của tam giác ABC.
4.25. Chứng minh rằng với mọi tam giác ABC, ta có:
$$
S_{ABC} = \frac{1}{2} \sqrt{\overline{AB}^2 \cdot \overline{AC}^2 - (\overline{AB} \cdot \overline{AC})^2}.
$$

4.26. Cho tam giác ABC có trọng tâm $G$. Chứng minh rằng với mọi điểm $M$, ta có:
$$
MA^2 + MB^2 + MC^2 = 3MG^2 + GA^2 + GB^2 + GC^2.
$$

---
*70*

BÀI TẬP CUỐI CHƯƠNG IV
## A - TRẮC NGHIỆM

- 4.27. Trong mặt phẳng toạ độ, cặp vecto nào sau đây có cùng phương?
- A. $\vec{u} = (2;3)$ và $\vec{v} = (\frac{1}{2};6)$.
- B. $\vec{a} = (\sqrt{2};6)$ và $\vec{b} = (1;3\sqrt{2})$.
- C. $\vec{i} = (0;1)$ và $\vec{j} = (1;0)$.
- D. $\vec{c} = (1;3)$ và $\vec{d} = (2;-6)$.
- 4.28. Trong mặt phẳng toạ độ, cặp vecto nào sau đây vuông góc với nhau?
- A. $\vec{u} = (2;3)$ và $\vec{v} = (4;6)$.
- B. $\vec{a} = (1;-1)$ và $\vec{b} = (-1;1)$.
- C. $\vec{z} = (a;b)$ và $\vec{t} = (-b;a)$.
- D. $\vec{n} = (1;1)$ và $\vec{k} = (2;0)$.
- 4.29. Trong mặt phẳng toạ độ, vecto nào sau đây có độ dài bằng 1?
- A. $\vec{a} = (1;1)$.
- B. $\vec{b} = (1;-1)$.
- C. $\vec{c} = (2;\frac{1}{2})$.
- D. $\vec{d} = (\frac{1}{\sqrt{2}},\frac{-1}{\sqrt{2}})$.
- 4.30. Góc giữa vecto $\vec{a} = (1;-1)$ và vecto $\vec{b} = (-2;0)$ có số đo bằng:
- A. $90^\circ$.
- B. $0^\circ$.
- C. $135^\circ$.
- D. $45^\circ$.
- 4.31. Khẳng định nào sau đây là đúng?
- A. $(\vec{a} \cdot \vec{b})\vec{c} = \vec{a}(\vec{b} \cdot \vec{c})$.
- B. $(\vec{a} \cdot \vec{b})^2 = \vec{a}^2 \cdot \vec{b}^2$.
- C. $\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}| \sin(\vec{a},\vec{b})$.
- D. $\vec{a} \cdot (\vec{b} - \vec{c}) = \vec{a} \cdot \vec{b} - \vec{a} \cdot \vec{c}$.
- 4.32. Cho hình vuông $ABCD$ có cạnh $a$. Khẳng định nào sau đây là đúng?
- A. $(\overline{AB},\overline{BD}) = 45^\circ$.
- B. $(\overline{AC},\overline{BC}) = 45^\circ$ và $\overline{AC} \cdot \overline{BC} = a^2$.
- C. $\overline{AC} \cdot \overline{BD} = a^2\sqrt{2}$.
- D. $\overline{BA} \cdot \overline{BD} = -a^2$.
## B - TỰ LUẬN

- 4.33. Trên cạnh $BC$ của tam giác $ABC$ lấy điểm $M$ sao cho $MB = 3MC$.
- a) Tìm mối liên hệ giữa hai vecto $\overline{MB}$ và $\overline{MC}$.
- b) Biểu thị vecto $\overline{AM}$ theo hai vecto $\overline{AB}$ và $\overline{AC}$.
---
*71*

