# Bai 11 Tích vô hướng của hai vectơ

================================================================================

Suy ra $DA = DB \Leftrightarrow DA^2 = DB^2 \Leftrightarrow (2-d)^2 + 9 = (3-d)^2 + 4 \Leftrightarrow d = 0$.
Vậy điểm $D$ cần tìm trùng với gốc toạ độ $O(0; 0)$.
**Ví dụ 4.** Trong mặt phẳng toạ độ $Oxy$ cho hai điểm $A(1; 2)$ và $B(3; -4)$. Tìm toạ độ của điểm $C$ thuộc trục tung sao cho vecto $\overrightarrow{CA} + \overrightarrow{CB}$ có độ dài ngắn nhất.
**Giải**
Xét điểm $C(0; c) \in Oy$. Khi đó $\overrightarrow{CA} = (1; 2-c)$ và $\overrightarrow{CB} = (3; -4-c)$.
Do đó $\overrightarrow{CA} + \overrightarrow{CB} = (4; -2 - 2c)$, suy ra $|\overrightarrow{CA} + \overrightarrow{CB}| = \sqrt{16 + 4(1+c)^2}$.
Do $(1+c)^2 \ge 0 \forall c$, đằng thức xảy ra khi và chỉ khi $c = -1$, nên $|\overrightarrow{CA} + \overrightarrow{CB}| \ge 4$, đằng thức xảy ra khi và chỉ khi $c = -1$. vậy với điểm $C(0; -1) \in Oy$ thì vecto $\overrightarrow{CA} + \overrightarrow{CB}$ có độ dài ngắn nhất.
**Nhận xét**
- Với mỗi điểm $C$ đều có $\overrightarrow{CA} + \overrightarrow{CB} = 2\overrightarrow{CI}$, với $I$ là trung điểm $AB$. Suy ra vecto $\overrightarrow{CA} + \overrightarrow{CB}$ có độ dài ngắn nhất khi và chỉ khi vecto $\overrightarrow{CI}$ có độ dài ngắn nhất. Từ đó, do $C$ thuộc trục tung, nên $C$ là hình chiếu vuông góc của $I$ trên trục tung.
- Khái quát, ta có bài toán tìm được điểm $C$ thuộc đường thẳng $\Delta$ sao cho vecto $\alpha\overrightarrow{CA} + \beta\overrightarrow{CB}$ có độ dài ngắn nhất, với $\alpha, \beta$ là hai hằng số cho trước.
## C -Board

4.22. Trong mặt phẳng toạ độ $Oxy$ cho ba điểm $M(4; 0)$, $N(5; 2)$ và $P(2; 3)$. Tìm toạ độ các định của tam giác $ABC$, biết $M, N, P$ theo thứ tự là trung điểm các cạnh $BC, CA, AB$.
4.23. Trong mặt phẳng toạ độ $Oxy$ cho ba điểm $A(2; -1)$, $B(1; 4)$ và $C(7, 0)$.
a) Tính độ dài các đoạn thẳng $AB, BC$ và $CA$. Từ đó suy ra tam giác $ABC$ là một tam giác vuông cân.
b) Tìm toạ độ của điểm $D$ sao cho tứ giác $ABDC$ là một hình vuông.
4.24. Trong mặt phẳng toạ độ $Oxy$ cho hai điểm $M(-2; 1)$ và $N(4; 5)$.
a) Tìm toạ độ của điểm $P$ thuộc $Ox$ sao cho $PM = PN$.
b) Tìm toạ độ của điểm $Q$ sao cho $\overrightarrow{MQ} = 2\overrightarrow{PN}$.
c) Tìm toạ độ của điểm $R$ thoả mãn $\overrightarrow{RM} + 2\overrightarrow{RN} = \vec{0}$. Từ đó suy ra $P, Q, R$ thẳng hàng.
---
*58*

- 4.25. Trong mặt phẳng toạ độ Oxy cho hai điểm $M(-3; 2)$ và $N(2; 7)$.
- a) Tìm toạ độ của điểm $P$ thuộc trục tung sao cho $M, N, P$ thẳng hàng.
- b) Tìm toạ độ của điểm $Q$ đối xứng với $N$ qua $Oy$.
- c) Tìm toạ độ của điểm $R$ đối xứng với $M$ qua trục hoành.
- 4.26. Trong mặt phẳng toạ độ Oxy cho hai điểm $C(1; 6)$ và $D(11; 2)$.
- a) Tìm toạ độ của điểm $E$ thuộc trục tung sao cho vecto $\overrightarrow{EC} + \overrightarrow{ED}$ có độ dài ngắn nhất.
- b) Tìm toạ độ của điểm $F$ thuộc trục hoành sao cho $|2\overrightarrow{FC} + 3\overrightarrow{FD}|$ đạt giá trị nhỏ nhất.
- c) Tìm tập hợp các điểm $M$ sao cho $|\overrightarrow{MC} + \overrightarrow{MD}| = CD$.
- 4.27. Trong mặt phẳng toạ độ Oxy cho ba điểm $A(1; 2)$, $B(3; 4)$ và $C(2; -1)$.
- a) Chứng minh rằng $A, B, C$ là ba định của một tam giác. Tìm toạ độ trọng tâm của tam giác đó.
- b) Tìm toạ độ tâm $I$ của đường tròn ngoại tiếp và trực tâm $H$ của tam giác $ABC$.
- 4.28. Để kéo đường dây điện bằng qua một hồ hình chữ nhật $ABCD$ với độ dài $AB = 200 \text{ m}$, $AD = 180 \text{ m}$, người ta dự định làm 4 cột điện liên tiếp cách đều, cột thứ nhất nằm trên bờ $AB$ và cách định $A$ khoảng cách 20 m, cột thứ tư nằm trên bờ $CD$ và cách định $C$ khoảng cách 30 m. Tính các khoảng cách từ vị trí các cột thứ hai, thứ ba đến các bờ $AB, AD$.
## BÀI 11

## TÍCH VÔ HƯỚNG CỦA HAI VECTƠ

## A – Kiến thức cần nhớ

- 1. Góc giữa hai vecto: Cho hai vecto $\vec{u}$ và $\vec{v}$ khác vecto $\vec{0}$. Từ một điểm $A$ nào đó, vẽ $\overrightarrow{AB} = \vec{u}, \overrightarrow{AC} = \vec{v}$ (H.4.12). Khi đó số đo của góc $\widehat{BAC}$ được gọi là số đo của góc giữa hai vecto $\vec{u}$ và $\vec{v}$ hay đơn giản là góc giữa hai vecto $\vec{u}, \vec{v}$, kí hiệu $(\vec{u}, \vec{v})$.
> *Hình 4.12*

---
*59*

- 2. Tích vô hướng của hai vecto khác vecto-không $\vec{u}$ và $\vec{v}$ là một số, kí hiệu $\vec{u} \cdot \vec{v}$, được xác định bởi công thức $\vec{u} \cdot \vec{v} = |\vec{u}| \cdot |\vec{v}| \cdot \cos(\vec{u}, \vec{v})$.
## Chú ý

- Hai vecto khác vecto-không $\vec{u}$ và $\vec{v}$ có phương vuông góc với nhau khi và chỉ khi $\vec{u} \cdot \vec{v} = 0$.
- Bình phương vô hướng của một vecto bằng bình phương độ dài của vecto đó:
$$
\vec{u}^2 = |\vec{u}|^2.
$$

- 3. Biểu thức toạ độ của tích vô hướng: Trong mặt phẳng toạ độ cho hai vecto $\vec{u} = (x; y)$ và $\vec{v} = (x'; y')$. Khi đó tích vô hướng của hai vecto $\vec{u}, \vec{v}$ được tính theo công thức $\vec{u} \cdot \vec{v} = xx' + yy'$.
Nhận xét. Với vecto $\vec{u} = (x; y)$ và $\vec{v} = (x'; y')$, ta có:
- Hai vecto $\vec{u}$ và $\vec{v}$ vuông góc với nhau khi và chỉ khi $xx' + yy' = 0$.
- Bình phương vô hướng của vecto $\vec{u}$ là $\vec{u}^2 = x^2 + y^2$.
- Nếu $\vec{u} \neq \vec{0}$ và $\vec{v} \neq \vec{0}$ thì $\cos(\vec{u}, \vec{v}) = \frac{\vec{u} \cdot \vec{v}}{|\vec{u}| \cdot |\vec{v}|} = \frac{xx' + yy'}{\sqrt{x^2 + y^2} \cdot \sqrt{x'^2 + y'^2}}$.
## 4. Tính chất

Với ba vecto $\vec{u}, \vec{v}, \vec{w}$ bất kì và mọi số thực $k$, ta có:
- Tính chất giao hoán: $\vec{u} \cdot \vec{v} = \vec{v} \cdot \vec{u}$.
- Tính chất phân phối đối với phép cộng vecto: $\vec{u} \cdot (\vec{v} + \vec{w}) = \vec{u} \cdot \vec{v} + \vec{u} \cdot \vec{w}$.
- Tính chất kết hợp đối với phép nhân với số: $(k\vec{u}) \cdot \vec{v} = k(\vec{u} \cdot \vec{v}) = \vec{u} \cdot (k\vec{v})$.
Nhận xét. Với hai vecto $\vec{u}, \vec{v}$ bất kì, ta có:
$$
(\vec{u} + \vec{v})^2 = \vec{u}^2 + 2\vec{u} \cdot \vec{v} + \vec{v}^2;
$$

$$
(\vec{u} - \vec{v})^2 = \vec{u}^2 - 2\vec{u} \cdot \vec{v} + \vec{v}^2;
$$

$$
(\vec{u} + \vec{v}) \cdot (\vec{u} - \vec{v}) = \vec{u}^2 - \vec{v}^2.
$$

## B - Ví dụ

Ví dụ 1. Cho tam giác đều $ABC$ tâm $O$, có độ dài các cạnh bằng 1.
a) Xác định góc giữa các cặp vecto $\overrightarrow{AB}$ và $\overrightarrow{AC}$, $\overrightarrow{AB}$ và $\overrightarrow{BC}$, $\overrightarrow{OA}$ và $\overrightarrow{BC}$, $\overrightarrow{OB}$ và $\overrightarrow{CB}$.
---
*60*

b) Tính tích vô hướng của các cặp vecto sau:
$\overline{AB}$ và $\overline{AC}$, $\overline{AB}$ và $\overline{BC}$, $\overline{OA}$ và $\overline{OB}$, $\overline{OA}$ và $\overline{BC}$, $\overline{OB}$ và $\overline{CB}$.
Giải
a) Do tam giác $ABC$ đều, nên $\widehat{CAB} = \widehat{ABC} = \widehat{BCA} = 60^\circ$.
$$
\text{Suy ra } (\overline{AB}; \overline{AC}) = \widehat{CAB} = 60^\circ.
$$

Gọi $D$ là điểm đối xứng với $B$ qua $CA$ (H.4.13). Khi đó tứ giác $ABCD$ là một hình thoi, do đó $\overline{AD} = \overline{BC}$ và $\widehat{BAD} = 180^\circ - \widehat{ABC} = 120^\circ$.
$$
\text{Suy ra } (\overline{AB}; \overline{BC}) = (\overline{AB}; \overline{AD}) = \widehat{BAD} = 120^\circ.
$$

Gọi $M$ là trung điểm của $BC$ và $N$ là trung điểm của $OA$, $P$ là điểm đối xứng với $M$ qua $C$. Khi đó, do $O$ là tâm của tam giác đều $ABC$, nên $A, N, O, M$ thẳng hàng, $AM \perp BC$, $\widehat{MN} = \overline{OA}$ và $\overline{MP} = \overline{BC}$.
$$
\text{Suy ra } (\overline{OA}; \overline{BC}) = (\widehat{MN}; \overline{MP}) = 90^\circ.
$$

Lấy điểm $Q$ đối xứng với $O$ qua $M$. Khi đó tứ giác $BOCQ$ là một hình thoi, có $\widehat{OCQ} = 60^\circ$.
$$
\text{Suy ra } (\overline{OB}; \overline{CB}) = (\overline{CQ}; \overline{CB}) = \widehat{BCQ} = 30^\circ.
$$

> *Hình 4.13*

b) Do $AM \perp BC$ nên $AM = \sqrt{AB^2 - BM^2} = \sqrt{1^2 - (\frac{1}{2})^2} = \frac{\sqrt{3}}{2}$.
Do $O$ là tâm của tam giác đều $ABC$, nên $|\overline{OA}| = |\overline{OB}| = OA = \frac{2}{3}AM = \frac{2}{3} \cdot \frac{\sqrt{3}}{2} = \frac{\sqrt{3}}{3}$.
$$
\text{Suy ra } \overline{AB} \cdot \overline{AC} = |\overline{AB}| \cdot |\overline{AC}| \cdot \cos(\overline{AB}; \overline{AC}) = 1 \cdot 1 \cdot \cos 60^\circ = \frac{1}{2};
$$

$$
\overline{AB} \cdot \overline{BC} = |\overline{AB}| \cdot |\overline{BC}| \cdot \cos(\overline{AB}; \overline{BC}) = 1 \cdot 1 \cdot \cos 120^\circ = -\frac{1}{2};
$$

$$
\overline{OA} \cdot \overline{OB} = |\overline{OA}| \cdot |\overline{OB}| \cdot \cos(\overline{OA}; \overline{OB}) = \frac{\sqrt{3}}{3} \cdot \frac{\sqrt{3}}{3} \cdot \cos 120^\circ = -\frac{1}{6};
$$

$$
\overline{OA} \cdot \overline{BC} = |\overline{OA}| \cdot |\overline{BC}| \cdot \cos(\overline{OA}; \overline{BC}) = \frac{\sqrt{3}}{3} \cdot 1 \cdot \cos 90^\circ = 0;
$$

$$
\overline{OB} \cdot \overline{CB} = |\overline{OB}| \cdot |\overline{CB}| \cdot \cos(\overline{OB}; \overline{CB}) = \frac{\sqrt{3}}{3} \cdot 1 \cdot \cos 30^\circ = \frac{1}{2}.
$$

---
*61*

Nhận xét. Ta có thể xác định góc giữa hai vecto $\overrightarrow{OB}$, $\overrightarrow{CB}$ như sau: Lấy $O'$ đối xứng với $O$ qua $B$ và $C'$ đối xứng với $C$ qua $B$ (H.4.14).
Khi đó, do $\overrightarrow{BO'} = \overrightarrow{OB}$, $\overrightarrow{BC'} = \overrightarrow{CB}$, nên $(\overrightarrow{OB}; \overrightarrow{CB}) = (\overrightarrow{BO'}; \overrightarrow{BC'}) = \overrightarrow{O'BC'} = \overrightarrow{OBC} = 30^\circ$.
> *Hình 4.14*

Ví dụ 2. Cho nửa đường tròn với đường kính $AB = 2R$. Gọi $M$ và $N$ là hai điểm trên nửa đường tròn sao cho hai dây cung $AM$ và $BN$ cắt nhau tại một điểm $I$.
a) Chứng minh rằng $\overrightarrow{AI} \cdot \overrightarrow{AM} = \overrightarrow{AI} \cdot \overrightarrow{AB}$.
b) Tính $\overrightarrow{AI} \cdot \overrightarrow{AM} + \overrightarrow{BI} \cdot \overrightarrow{BN}$ theo $R$.
Giải
a) Do $M$ thuộc nửa đường tròn với đường kính $AB$ nên $\overrightarrow{AMB} = 90^\circ$ (H.4.15a).
Suy ra $AM = AB \cdot \cos \overrightarrow{BAM}$. Từ đó, để ý rằng $\overrightarrow{BAM} = (\overrightarrow{AI}; \overrightarrow{AB})$, ta có
$$
\overrightarrow{AI} \cdot \overrightarrow{AM} = |\overrightarrow{AI}| \cdot |\overrightarrow{AM}| \cdot \cos(\overrightarrow{AI}; \overrightarrow{AM}) = AI \cdot AM = AI \cdot AB \cdot \cos \overrightarrow{BAM} = \overrightarrow{AI} \cdot \overrightarrow{AB}.
$$

b) Tương tự như phần a), ta cũng được $\overrightarrow{BI} \cdot \overrightarrow{BN} = \overrightarrow{BI} \cdot \overrightarrow{BA} = -\overrightarrow{BI} \cdot \overrightarrow{AB}$.
$$
\begin{aligned} \text{Suy ra } \overrightarrow{AI} \cdot \overrightarrow{AM} + \overrightarrow{BI} \cdot \overrightarrow{BN} &= \overrightarrow{AI} \cdot \overrightarrow{AB} - \overrightarrow{BI} \cdot \overrightarrow{AB} = \overrightarrow{AB} \cdot (\overrightarrow{AI} - \overrightarrow{BI}) \\ &= \overrightarrow{AB} \cdot (\overrightarrow{AI} + \overrightarrow{IB}) = \overrightarrow{AB}^2 = 4R^2. \end{aligned}
$$

> *Hình 4.15a*

Nhận xét. Một cách khái quát, ta chứng minh được $\vec{a} \cdot \vec{b} = \vec{a} \cdot \vec{b'}$, trong đó $\vec{b'}$ là hình chiếu vuông góc của vecto $\vec{b}$ trên giá của vecto $\vec{a}$ (H.4.15b). Kết quả này được gọi là định lí chiếu.
> *Hình 4.15b*

---
*62*

Ví dụ 3. Cho tam giác $ABC$ cân tại $A$, có $\hat{A} = 120^\circ$, $AB = 3$.
a) Tính $\overrightarrow{AB} \cdot \overrightarrow{AC}$, $\overrightarrow{AB} \cdot \overrightarrow{CB}$, $\overrightarrow{AC} \cdot \overrightarrow{CB}$.
b) Tính độ dài cạnh $BC$.
c) Lấy điểm $M$ trên cạnh $BC$ sao cho $MB = 2MC$. Tính $\overrightarrow{MA} \cdot \overrightarrow{MB}$.
Giải
a) Do tam giác $ABC$ cân tại $A$, $\hat{A} = 120^\circ$, $AB = 3$, nên
$$
\overrightarrow{AB} \cdot \overrightarrow{AC} = |\overrightarrow{AB}| \cdot |\overrightarrow{AC}| \cdot \cos(\overrightarrow{AB}; \overrightarrow{AC}) = 3 \cdot 3 \cdot \cos 120^\circ = -\frac{9}{2}.
$$

Theo quy tắc ba điểm ta có $\overrightarrow{CB} = \overrightarrow{AB} - \overrightarrow{AC}$ và do đó:
$$
\overrightarrow{AB} \cdot \overrightarrow{CB} = \overrightarrow{AB} \cdot (\overrightarrow{AB} - \overrightarrow{AC}) = \overrightarrow{AB}^2 - \overrightarrow{AB} \cdot \overrightarrow{AC} = 3^2 - \left(-\frac{9}{2}\right) = \frac{27}{2};
$$

$$
\overrightarrow{AC} \cdot \overrightarrow{CB} = \overrightarrow{AC} \cdot (\overrightarrow{AB} - \overrightarrow{AC}) = \overrightarrow{AC} \cdot \overrightarrow{AB} - \overrightarrow{AC}^2 = \left(-\frac{9}{2}\right) - 3^2 = -\frac{27}{2}.
$$

b) Theo quy tắc ba điểm, ta có $\overrightarrow{BC} = \overrightarrow{AC} - \overrightarrow{AB}$. Từ đó
$$
BC^2 = \overrightarrow{BC}^2 = (\overrightarrow{AC} - \overrightarrow{AB})^2 = \overrightarrow{AC}^2 + \overrightarrow{AB}^2 - 2\overrightarrow{AC} \cdot \overrightarrow{AB} = 3^2 + 3^2 - 2 \cdot \left(-\frac{9}{2}\right) = 27.
$$

$$
\text{Suy ra } BC = 3\sqrt{3}.
$$

c) Gọi $I$ là trung điểm của $BC$ (H.4.16). Do $M$ thuộc cạnh $BC$ và $MB = 2MC$, $I$ là trung điểm của $BC$, nên theo kết quả của Ví dụ 2, Bios 9, ta có $\overrightarrow{MB} = \frac{2}{3}\overrightarrow{CB}$, $\overrightarrow{IB} = \frac{1}{2}\overrightarrow{CB}$.
Suy ra
$$
\begin{aligned} \overrightarrow{MI} &= \overrightarrow{MB} + \overrightarrow{BI} = \overrightarrow{MB} - \overrightarrow{IB} \\ &= \left(\frac{2}{3} - \frac{1}{2}\right)\overrightarrow{CB} = \frac{1}{6}\overrightarrow{CB}. \end{aligned}
$$

Từ đó, theo định lí chiếu, ta được
$$
\overrightarrow{MA} \cdot \overrightarrow{MB} = \overrightarrow{MI} \cdot \overrightarrow{MB} = \frac{1}{6} \cdot \frac{2}{3} \cdot \overrightarrow{CB}^2 = 3.
$$

> *Hình 4.16*

Nhận xét
- Để tính độ dài của một đoạn thẳng $XY$, trước hết ta biểu thị vecto $\overrightarrow{XY}$ theo hai vecto không cùng phương $\vec{a}$, $\vec{b}$ đã biết, rồi tính bình phương vô hướng của vecto $\overrightarrow{XY}$.
---
*63*

- Nhờ vào kết quả của Ví dụ 2, Bass 9, ta chứng minh được $\overrightarrow{MA} = \frac{1}{3}(\overrightarrow{BA} + 2\overrightarrow{CA})$.
Suy ra $\overrightarrow{MA} \cdot \overrightarrow{MB} = \frac{2}{9}(\overrightarrow{BA} \cdot \overrightarrow{CB} + 2\overrightarrow{CA} \cdot \overrightarrow{CB})$. Byi vậy cũng có thể tính tích vô hướng $\overrightarrow{MA} \cdot \overrightarrow{MB}$ nhờ vào việc tính các tích vô hướng $\overrightarrow{BA} \cdot \overrightarrow{CB}$ và $\overrightarrow{CA} \cdot \overrightarrow{CB}$.
**Ví dụ 4.** Trong mặt phẳng toạ độ Oxy cho hai điểm $A(1; 3)$ và $B(7; 1)$.
a) Tính chu vi của tam giác OAB.
b) Chứng minh rằng $OA$ vuông góc với $AB$. Tính diện tích của tam giác OAB.
c) Gọi $M$ là trung điểm của $AB$. Tính số đo góc $\widehat{BOM}$.
**Giải**
a) Do $A(1; 3)$ và $B(7; 1)$ suy ra
$$
OA = \sqrt{1^2 + 3^2} = \sqrt{10}; \quad OB = \sqrt{7^2 + 1^2} = \sqrt{50}; \quad AB = \sqrt{(7-1)^2 + (1-3)^2} = \sqrt{40}.
$$

Suy ra chu vi của tam giác OAB bằng
$$
OA + AB + OB = \sqrt{10} + \sqrt{50} + \sqrt{40} = 5\sqrt{2} + 3\sqrt{10}.
$$

b) Theo kết quả của phần a), ta có $OA^2 + AB^2 = 10 + 40 = 50 = OB^2$. Từ đó, theo định lí Pythagore tam giác OAB vuông tại $A$, hay $OA \perp AB$.
$$
\text{Suy ra diện tích tam giác OAB bằng } S_{OAB} = \frac{1}{2} \cdot OA \cdot AB = 10 \text{ (đ.v.d.t).}
$$

c) Do $M$ là trung điểm của $AB$ nên $M(4; 2)$. Suy ra $OM = \sqrt{4^2 + 2^2} = \sqrt{20}$ và do đó
$$
\cos(\overrightarrow{OB}; \overrightarrow{OM}) = \frac{\overrightarrow{OB} \cdot \overrightarrow{OM}}{|\overrightarrow{OB}| \cdot |\overrightarrow{OM}|} = \frac{7 \cdot 4 + 1 \cdot 2}{\sqrt{50} \cdot \sqrt{20}} = \frac{3}{\sqrt{10}}.
$$

$$
\text{Suy ra } 0^{\circ} < (\overrightarrow{OB}; \overrightarrow{OM}) < 90^{\circ} \text{ và do đó } \widehat{BOM} = (\overrightarrow{OB}; \overrightarrow{OM}) \approx 18^{\circ}26'6''.
$$

**Nhận xét.** Ta có thể chứng minh được $OA$ vuông góc với $AB$ nhờ vào tích vô hướng, mà không cần phải tính độ dài của các đoạn thẳng như sau:
Từ giả thiết suy ra $\overrightarrow{OA} = (1; 3)$, $\overrightarrow{AB} = (6; -2)$.
$$
\text{Suy ra } \overrightarrow{OA} \cdot \overrightarrow{AB} = 1 \cdot 6 + 3 \cdot (-2) = 0.
$$

Từ đó, do các vecto $\overrightarrow{OA}$, $\overrightarrow{AB}$ đều khác $\vec{0}$, suy ra $OA \perp AB$.
Một cách khái quát, để chứng minh hai đường thẳng $MN$ và $PQ$ vuông góc với nhau, ta chứng minh $\overrightarrow{MN} \cdot \overrightarrow{PQ} = 0$.
---
*64*

## C – Bios

4.29. Cho tam giác đều $ABC$ có độ dài các cạnh bằng 1.
a) Gọi $M$ là trung điểm của $BC$. Tính tích vô hướng của các catch $\overrightarrow{MA}$ và $\overrightarrow{BA}$, $\overrightarrow{MA}$ và $\overrightarrow{AC}$.
b) Gọi $N$ là điểm đối xứng với $B$ qua $C$. Tính tích vô hướng $\overrightarrow{AM} \cdot \overrightarrow{AN}$.
c) Lấy điểm $P$ thuộc đoạn $AN$ sao cho $AP = 3PN$. Hãy biểu thị các catch $\overrightarrow{AP}$, $\overrightarrow{MP}$ theo hai catch $\overrightarrow{AB}$ và $\overrightarrow{AC}$. Tính độ dài đoạn $MP$.
4.30. Cho hình chữ nhật $ABCD$ có $AB = 1$, $BC = \sqrt{2}$. Gọi $M$ là trung điểm của $AD$.
a) Chứng minh rằng các đường thẳng $AC$ và $BM$ vuông góc với nhau.
b) Gọi $H$ là giao điểm của $AC$, $BM$. Gọi $N$ là trung điểm của $AH$ và $P$ là trung điểm của $CD$. Chứng minh rằng tam giác $NBP$ là một tam giác vuông.
4.31. Cho tam giác $ABC$ có $\hat{A} < 90^{\circ}$. Dựng ra phía ngoài tam giác hai tam giác vuông cân định $A$ là $ABD$ và $ACE$. Gọi $M, N, P$ theo thứ tự là trung điểm $BC, BD, CE$. Chứng minh rằng:
a) $AM$ vuông góc với $DE$;
b) $BE$ vuông góc với $CD$;
c) Tam giác $MNP$ là một tam giác vuông cân.
4.32. Cho hai catch $\vec{a}$ và $\vec{b}$ thoả mãn $|\vec{a}| = 6$, $|\vec{b}| = 8$ và $|\vec{a} + \vec{b}| = 10$.
a) Tính tích vô hướng $\vec{a} \cdot (\vec{a} + \vec{b})$.
b) Tính số đo của góc giữa hai catch $\vec{a}$ và $\vec{a} + \vec{b}$.
4.33. Cho tam giác $ABC$ không cân. Gọi $D, E, F$ theo thứ tự là chân các đường cao kẻ từ $A, B, C$; gọi $M, N, P$ tương ứng là trung điểm các cạnh $BC, CA, AB$. Chứng minh rằng
$$
\overrightarrow{MD} \cdot \overrightarrow{BC} + \overrightarrow{NE} \cdot \overrightarrow{CA} + \overrightarrow{PF} \cdot \overrightarrow{AB} = 0.
$$

4.34. Trong mặt phẳng toạ độ $Oxy$ cho hai điểm $A(2; 1)$ và $B(4; 3)$.
a) Tìm toạ độ của điểm $C$ thuộc trục hoành sao cho tam giác $ABC$ vuông tại $A$. Tính chu vi và diện tích của tam giác $ABC$.
b) Tìm toạ độ của điểm $D$ sao cho tam giác $ABD$ vuông cân tại $A$.
4.35. Trong mặt phẳng toạ độ $Oxy$ cho hai điểm $A(1; 4)$ và $C(9; 2)$ là hai định của hình vuông $ABCD$. Tìm toạ độ các định $B, D$, biết rằng tung độ của $B$ là một số âm.
---
*65*

- 4.36. Trong mặt phẳng toạ độ Oxy cho hai điểm $A(1; 1)$ và $B(7; 5)$.
- a) Tìm toạ độ của điểm $C$ thuộc trục hoành sao cho $C$ cách đều $A$ và $B$.
- b) Tìm toạ độ của điểm $D$ thuộc trục tung sao cho vecto $\overrightarrow{DA} + \overrightarrow{DB}$ có độ dài ngắn nhất.
- 4.37. Trong mặt phẳng toạ độ Oxy cho ba điểm $A(-3; 2)$, $B(1; 5)$ và $C(3; -1)$.
- a) Chứng minh rằng $A, B, C$ là ba của một tam giác. Tìm toạ độ trọng tâm $G$ của tam giác ấy.
- b) Tìm toạ độ trực tâm $H$ của tam giác $ABC$.
- c) Gọi $I$ là tâm đường tròn ngoại tiếp tam giác $ABC$. Tìm toạ độ của $I$.
- 4.38. Cho ba điểm $M, N, P$. Nếu một lực $\vec{F}$ không đổi tác động lên một chất điểm trong suốt quá trình chuyển động của chất điểm, thì các công sinh bởi lực $\vec{F}$ trong hai trường hợp sau có mối quan hệ gì với nhau?
- a) Chất điểm chuyển động theo đường gấp khúc từ $M$ đến $N$ rồi tiếp tục từ $N$ đến $P$.
- b) Chất điểm chuyển động thẳng từ $M$ đến $P$.
## BÀI TẬP CUỐI CHƯƠNG IV

## A - Trắc nghiệm

- 4.39. Cho hình bình hành $ABCD$ tâm $O$. Xét các vecto có hai điểm mút lấy từ các điểm $A, B, C, D$ và $O$. Số các vecto khác vecto - không và cùng phương với $\overrightarrow{AC}$ là
- A. 6.
- B. 3.
- C. 4.
- D. 2.
- 4.40. Cho đoạn thẳng $AC$ và $B$ là một điểm nằm giữa $A, C$. Trong các khẳng định sau, khẳng định nào là một khẳng định đúng?
- A. Hai vecto $\overrightarrow{AB}$ và $\overrightarrow{CB}$ cùng hướng.
- B. Hai vecto $\overrightarrow{CA}$ và $\overrightarrow{BC}$ cùng hướng.
- C. Hai vecto $\overrightarrow{AB}$ và $\overrightarrow{AC}$ cùng hướng.
- D. Hai vecto $\overrightarrow{AC}$ và $\overrightarrow{BA}$ cùng hướng.
---
*66*

- 4.41. Cho hình bình hành $ABCD$ tâm $O$. Gọi $K, L, M, N$ tương ứng là trung điểm các cạnh $AB, BC, CD, DA$. Trong các vecto có đâu mút lấy từ các điểm $A, B, C, D, K, L, M, O$, có bao nhiêu vecto bằng vecto $\overrightarrow{AK}$?
- A. 2.
- B. 6.
- C. 4.
- D. 8.
- 4.42. Cho hình thoi $ABCD$ có độ dài các cạnh bằng 1 và $\widehat{DAB} = 120^\circ$. Khẳng định nào sau đây là đúng?
- A. $\overrightarrow{AB} = \overrightarrow{CD}$.
- B. $\overrightarrow{BD} = \overrightarrow{AC}$.
- C. $|\overrightarrow{BD}| = 1$.
- D. $|\overrightarrow{AC}| = 1$.
- 4.43. Cho tam giác $ABC$ đều, trọng tâm $G$, có độ dài các cạnh bằng 3. độ dài của vecto $\overrightarrow{AG}$ bằng
- A. $\sqrt{3}$.
- B. $\frac{3\sqrt{3}}{2}$.
- C. $\frac{\sqrt{3}}{2}$.
- D. $2\sqrt{3}$.
- 4.44. Cho tam giác $ABC$ vuông tại $A$ và $AB = 3, AC = 4$. độ dài của vecto $\overrightarrow{CB} + \overrightarrow{AB}$ bằng
- A. $\sqrt{13}$.
- B. $2\sqrt{13}$.
- C. 4.
- D. 2.
- 4.45. Cho tam giác $ABC$ có $AB = 2, BC = 4$ và $\widehat{ABC} = 60^\circ$. độ dài của vecto $\overrightarrow{AC} - \overrightarrow{BA}$ bằng
- A. 2.
- B. $\sqrt{19}$.
- C. 4.
- D. $\frac{\sqrt{19}}{2}$.
- 4.46. Cho tam giác $ABC$ và điểm $I$ sao cho $\overrightarrow{IB} + 2\overrightarrow{IC} = \vec{0}$. Khẳng định nào sau đây là một khẳng định đúng?
- A. $\overrightarrow{AI} = 2\overrightarrow{AC} - \overrightarrow{AB}$.
- B. $\overrightarrow{AI} = \overrightarrow{AB} - 2\overrightarrow{AC}$.
- C. $\overrightarrow{AI} = \frac{\overrightarrow{AB} - 2\overrightarrow{AC}}{-3}$.
- D. $\overrightarrow{AI} = \frac{\overrightarrow{AB} + 2\overrightarrow{AC}}{3}$.
---
*67*

- 4.47. Gọi G là trọng tâm của tam giác ABC và M là trung điểm cạnh BC. Khẳng định nào sau đây là một khẳng định đúng?
- A. $\overline{GA} = 2\overline{GM}$.
- B. $\overline{AB} + \overline{AC} = 3\overline{AG}$.
- C. $\overline{AM} = 3\overline{MG}$.
- D. $3\overline{GA} = 2\overline{AM}$.
- 4.48. Trong mặt phẳng toạ độ Oxy cho ba điểm $A(-3; 1)$, $B(2; -1)$, $C(4; 6)$. Trọng tâm G của tam giác ABC có toạ độ là
- A. (1; 2).
- B. (2; 1).
- C. (1; -2).
- D. (-2; 1).
- 4.49. Trong mặt phẳng toạ độ Oxy cho ba điểm $A(-3; 3)$, $B(5; -2)$ và $G(2; 2)$. Toạ độ của điểm C sao cho G là trọng tâm tam giác ABC là
- A. (5; 4).
- B. (4; 5).
- C. (4; 3).
- D. (3; 5).
- 4.50. Cho hình vuông ABCD với độ dài cạnh bằng a. Tích vô hướng $\overline{AB} \cdot \overline{AC}$ bằng
- A. $a^2\sqrt{2}$.
- B. $\frac{a^2}{\sqrt{2}}$.
- C. $a^2$.
- D. $\frac{a^2}{2}$.
- 4.51. Cho hai vecto $\vec{a}$, $\vec{b}$ cùng khác $\vec{0}$. Khi đó $\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}|$ tương đương với
- A. $\vec{a}$ và $\vec{b}$ cùng phương.
- B. $\vec{a}$ và $\vec{b}$ hướng.
- C. $\vec{a}$ và $\vec{b}$ cùng hướng.
- D. $\vec{a} \perp \vec{b}$.
- 4.52. Cho hai vecto $\vec{a}$, $\vec{b}$ cùng khác $\vec{0}$. Khi đó $\vec{a} \cdot \vec{b} = -|\vec{a}| \cdot |\vec{b}|$ tương đương với
- A. $\vec{a}$ và $\vec{b}$ cùng phương.
- B. $\vec{a}$ và $\vec{b}$ hướng.
- C. $\vec{a}$ và $\vec{b}$ cùng hướng.
- D. $\vec{a} \perp \vec{b}$.
- 4.53. Cho tam giác ABC có $AB = 1$, $BC = 2$ và $\widehat{ABC} = 60^\circ$. Tích vô hướng $\overline{BC} \cdot \overline{CA}$ bằng
- A. $\sqrt{3}$.
- B. $-\sqrt{3}$.
- C. 3.
- D. -3.
---
*68*

- 4.54. Trong mặt phẳng toạ độ Oxy cho ba điểm $A(2; -1)$, $B(-1; 5)$ và $C(3m; 2m -1)$. Tất cả các giá trị của tham số $m$ sao cho $AB \perp OC$ là
- A. $m = -2$.
- B. $m = 2$.
- C. $m = \pm 2$.
- D. $m = 3$.
- 4.55. Cho tam giác $ABC$ vuông tại $A$ với $AB = 1$, $AC = 2$. Lấy $M, N, P$ tương ứng thuộc các cạnh $BC, CA, AB$ sao cho $2BM = MC, CN = 2NA, AP = 2PB$. Giá trị của tích vô hướng $\overline{AM} \cdot \overline{NP}$ bằng
- A. $\frac{2}{3}$.
- B. $-\frac{1}{2}$.
- C. 0.
- D. 1.
- 4.56. Cho tam giác $ABC$ đều các cạnh có độ dài bằng 1. Lấy $M, N, P$ lần lượt thuộc các cạnh $BC, CA, AB$ sao cho $BM = 2MC, CN = 2NA$ và $AM \perp NP$. Tỉ số của $\frac{AP}{AB}$ bằng
- A. $\frac{5}{12}$.
- B. $\frac{7}{12}$.
- C. $\frac{5}{7}$.
- D. $\frac{7}{5}$.
- 4.57. Cho tam giác $ABC$ đều có độ dài các cạnh bằng $3a$. Lấy điểm $M$ thuộc cạnh $BC$ sao cho $MB = 2MC$. Tích vô hướng của hai vecto $\overline{MA}$ và $\overline{MC}$ bằng
- A. $\frac{a^2}{2}$.
- B. $-\frac{a^2}{2}$.
- C. $a^2$.
- D. $-a^2$.
- 4.58. Cho tam giác $ABC$. Tập hợp các điểm $M$ thoả mãn $|\overline{MC} - \overline{MB}| = |\overline{MC} - \overline{AC}|$ là A. đường tròn tâm $A$ bán kính $BC$.
- B. đường thẳng đi qua $A$ và song song với $BC$.
- C. đường tròn đường kính $BC$.
- D. đường thẳng đi qua $A$ và vuông góc với $BC$.
## B – Tự luận

- 4.59. Cho hình bình hành $ABCD$ tâm $O$. Gọi $M, N$ theo thứ tự là trung điểm của $BC, AD$. Gọi $I, J$ lần lượt là giao điểm của $BD$ với $AM, CN$. Xét các vecto khác $\vec{O}$, có đâu mút lấy từ các điểm $A, B, C, D, M, N, I, J, O$.
---
*69*

a) Hãy chỉ ra những vecto bằng vecto $\overline{AB}$; những vecto cùng hướng với $\overline{AB}$.
b) Chứng minh rằng $BI = IJ = JD$.
4.60. Trên cạnh $BC$ của tam giác $ABC$ lấy các điểm $M, N$, không trùng với $B$ và $C$ sao cho $BM = MN = NC$.
a) Chứng minh rằng hai tam giác $ABC$ và $AMN$ có cùng trọng tâm.
b) Gọi $G$ là trọng tâm của tam giác $ABC$. Đặt $\overline{GB} = \vec{u}$ và $\overline{GC} = \vec{v}$. Hãy biểu thị các vecto sau qua hai vecto $\vec{u}$ và $\vec{v}$: $\overline{GA}, \overline{GM}, \overline{GN}$.
4.61. Cho tam giác $ABC$ có $AB = 4, AC = 5$ và $\widehat{CAB} = 60^\circ$.
a) Tính tích vô hướng $\overline{AB} \cdot \overline{AC}, \overline{AB} \cdot \overline{BC}$.
b) Lấy các điểm $M, N$ thoả mãn $2\overline{AM} + 3\overline{MC} = \vec{0}$ và $\overline{NB} + x\overline{NC} = \vec{0}$ ($x \neq -1$). Xác định $x$ sao cho $AN$ vuông góc với $BM$.
4.62. Cho hình bình hành $ABCD$. Gọi $M, N$ theo thứ tự là trung điểm các cạnh $AB, CD$. Lấy $P$ thuộc đoạn $DM$ và $Q$ thuộc đoạn $BN$ sao cho $DP = 2PM, BQ = xQN$. Đặt $\overline{AB} = \vec{u}$ và $\overline{AD} = \vec{v}$.
a) Hãy biểu thị các vecto $\overline{AP}, \overline{AQ}$ qua hai vecto $\vec{u}$ và $\vec{v}$.
b) Tìm $x$ để $A, P, Q$ thẳng hàng.
4.63. Cho tam giác $ABC$ với trọng tâm $G$. Lấy điểm $A', B'$ sao cho $\overline{AA'} = 2\overline{BC}, \overline{BB'} = 2\overline{CA}$. Gọi $G'$ là trọng tâm của tam giác $A'B'C$. Chứng minh rằng $GG'$ song song với $AB$.
4.64. Cho tứ giác lồi $ABCD$, không có hai cạnh nào song song. Gọi $E, F$ theo thứ tự là trung điểm $AB, CD$. Gọi $K, L, M, N$ lần lượt là trung điểm của $AF, CE, BF, DE$.
a) Chứng minh rằng tứ giác $KLMN$ là một hình bình hành.
b) Gọi $I$ là giao điểm của $KM, LN$. Chứng minh rằng $E, I, F$ thẳng hàng.
4.65. Cho hình thang vuông $ABCD$ có $\widehat{DAB} = \widehat{ABC} = 90^\circ, BC = 1, AB = 2$ và $AD = 3$. Gọi $M$ là trung điểm của $AB$.
a) Hãy biểu thị các vecto $\overline{CM}, \overline{CD}$ theo hai vecto $\overline{AB}$ và $\overline{AD}$.
b) Gọi $N$ là trung điểm $CD, G$ là trọng tâm tam giác $MCD$, và $I$ là điểm thuộc cạnh $CD$ sao cho $9I/C = 5I/D$. Chứng minh rằng $A, G, I$ thẳng hàng.
c) Tính độ dài các đoạn thẳng $AI$ và $BI$.
---
*70*

