# Bai 20 Vị trí tương đối giữa hai đường thẳng. Góc và khoảng cách

================================================================================

## Lưu ý

- * Để giải quyết được các bài toán về tam giác hay mở rộng hơn là đa giác trong mặt phẳng toạ độ, ta cần ghi nhớ các mối liên hệ giữa các yếu tố quen thuộc trong tam giác. Chẳng hạn:
- Đường cao có yếu tố vuông góc.
- Đường trung tuyến có yếu tố trung điểm, trọng tâm.
- Đường trung bình có yếu tố song song và trung điểm.
- Đường trung trực có yếu tố vuông góc và trung điểm.
- * Khi viết phương trình đường thẳng, ta có thể viết phương trình đường thẳng dạng tổng quát hoặc tham số. Tuy nhiên khi đề bài hỏi cụ thể loại phương trình nào thì ta cần phải viết đúng loại phương trình đó.
## C – Bios

- 7.1. Trong mặt phẳng Oxy, cho điểm $D(0;2)$ và hai vecto $\vec{n} = (1;-3)$, $\vec{u} = (1;3)$.
- a) Viết phương trình tổng quát của đường thẳng $d$ đi qua $D$ và nhận $\vec{n}$ là một vecto pháp tuyến.
- b) Viết phương trình tham số của đường thẳng $\Delta$ đi qua $D$ và nhận $\vec{u}$ là một vecto chỉ phương.
- 7.2. Trong mặt phẳng Oxy, cho ba điểm $A(1;2)$, $B(0;-1)$ và $C(-2;3)$. Lập phương trình tổng quát của đường thẳng qua $A$ và vuông góc với đường thẳng $BC$.
- 7.3. Trong mặt phẳng Oxy, cho hai điểm $A(1;2)$ và $B(2;3)$. Tìm một vecto chỉ phương của đường thẳng $AB$ và viết phương trình tham số của đường thẳng $AB$.
- 7.4. Trong mặt phẳng Oxy, cho đường thẳng $\Delta: 2x - y + 5 = 0$. Tìm tất cả các vecto pháp tuyến có độ dài $2\sqrt{5}$ của đường thẳng $\Delta$.
- 7.5. Trong mặt phẳng Oxy, cho đường thẳng $d$ có phương trình $y = -2x + 3$. Viết phương trình tham số và phương trình tổng quát của đường thẳng $d$.
- 7.6. Trong mặt phẳng Oxy, cho điểm $M(2;1)$ và đường thẳng $\Delta: \begin{cases} x = 2 - t \\ y = 2t. \end{cases}$ Tìm điểm $N$ thuộc đường thẳng $\Delta$ sao cho $MN = \sqrt{2}$.
- 7.7. Trong mặt phẳng Oxy, cho tam giác $ABC$ có toạ độ ba định $A(0;-1)$, $B(2;3)$ và $C(-4;1)$. Lập phương trình tham số của đường trung bình ứng với cạnh $BC$ của tam giác $ABC$.
---
*31*

7.8. Trong mặt phẳng Oxy, cho hình vuông ABCD có A(-1;0) và B(1;2).
a) Lập phương trình đường thẳng BC.
b) Tìm toạ độ của điểm C biết rằng hoành độ của điểm C là số dương.
7.9. Nhà bạn Nam định đổi tử lạnh và dự định kê vào vị trí dưới cầu thang. Biết vị trí định kê tử lạnh có mặt cắt là một hình thang vuông với hai đáy lần lượt là 150 cm và 250 cm, chiều cao là 150 cm (như hình vẽ). Bố mẹ bạn Nam định mua một tử lạnh 2 cánh (Side by side) có chiều cao là 183 cm và bề ngang 90 cm. Bằng cách sử dụng toạ độ trong mặt phẳng, em hãy giúp Nam tính xem bố mẹ bạn Nam có thể kê vừa chiếc tử lạnh vào vị trí cần kê không ?
## BÀI 20

## VỊ TRÍ TƯƠNG ĐỐI GIỮA HAI ĐƯỜNG THỂNG. GÓC VÀ KHOẢNG CÁCH

## A – Kiến thức cần nhớ

## 1. Vị trí tương đối giữa hai đường thẳng

Trên mặt phẳng toạ độ, xét hai đường thẳng với phương trình tổng quát
$$
\Delta_1 : a_1x + b_1y + c_1 = 0 \text{ và } \Delta_2 : a_2x + b_2y + c_2 = 0.
$$

Toạ độ điểm chung của $\Delta_1$ và $\Delta_2$ là nghiệm của hệ phương trình:
$$
\begin{cases} a_1x + b_1y + c_1 = 0 \\ a_2x + b_2y + c_2 = 0. \end{cases} \qquad (1)
$$

Khi đó:
$$
\bullet \Delta_1 \text{ cắt } \Delta_2 \Leftrightarrow \text{hệ (1) có nghiệm duy nhất} \Leftrightarrow \begin{vmatrix} a_1 & b_1 \\ a_2 & b_2 \end{vmatrix} \neq 0;
$$

---
*32*

- $\Delta_1$ song song với $\Delta_2 \Leftrightarrow$ hệ (I) vô nghiệm $\Leftrightarrow \begin{vmatrix} a_1 & b_1 \\ a_2 & b_2 \end{vmatrix} = 0$ và $\begin{vmatrix} b_1 & c_1 \\ b_2 & c_2 \end{vmatrix}$ hoặc $\begin{vmatrix} c_1 & a_1 \\ c_2 & a_2 \end{vmatrix}$ khác 0;
- $\Delta_1$ trùng $\Delta_2 \Leftrightarrow$ hệ (I) có vô số nghiệm $\Leftrightarrow \begin{vmatrix} a_1 & b_1 \\ a_2 & b_2 \end{vmatrix} = \begin{vmatrix} b_1 & c_1 \\ b_2 & c_2 \end{vmatrix} = \begin{vmatrix} c_1 & a_1 \\ c_2 & a_2 \end{vmatrix} = 0$.
Trong trường hợp $a_2, b_2, c_2$ đều khác 0 thì ta có:
- $\Delta_1$ và $\Delta_2$ cắt nhau $\Leftrightarrow \frac{a_1}{a_2} \neq \frac{b_1}{b_2}$;
- $\Delta_1$ song song với $\Delta_2 \Leftrightarrow \frac{a_1}{a_2} = \frac{b_1}{b_2} \neq \frac{c_1}{c_2}$;
- $\Delta_1$ trùng $\Delta_2 \Leftrightarrow \frac{a_1}{a_2} = \frac{b_1}{b_2} = \frac{c_1}{c_2}$.
Xét hai đường thẳng $\Delta_1$ và $\Delta_2$ có hai vecto chỉ phương $\vec{u}_1, \vec{u}_2$ và hai vecto pháp tuyến $\vec{n}_1, \vec{n}_2$. Lấy một điểm $M$ thuộc $\Delta_1$. Khi đó ta cũng có kết quả sau:
- $\Delta_1$ và $\Delta_2$ trùng nhau khi và chỉ khi $\vec{n}_1$ cùng phương với $\vec{n}_2$ (hoặc $\vec{u}_1$ cùng phương với $\vec{u}_2$) và $M$ thuộc $\Delta_2$.
- $\Delta_1$ và $\Delta_2$ song song khi và chỉ khi $\vec{n}_1$ cùng phương với $\vec{n}_2$ (hoặc $\vec{u}_1$ cùng phương với $\vec{u}_2$) và $M$ không thuộc $\Delta_2$.
- $\Delta_1$ và $\Delta_2$ cắt nhau khi và chỉ khi $\vec{n}_1$ không cùng phương với $\vec{n}_2$ (hay khi và chỉ khi $\vec{u}_1$ không cùng phương với $\vec{u}_2$).
## 2. Góc giữa hai đường thẳng

Cho hai đường thẳng cắt nhau
$$
\Delta_1: a_1x + b_1y + c_1 = 0 \text{ và } \Delta_2: a_2x + b_2y + c_2 = 0.
$$

Khi đó, $\vec{n}_1(a_1; b_1)$, $\vec{n}_2(a_2; b_2)$ tương ứng là các vecto pháp tuyến của $\Delta_1$, $\Delta_2$ và góc $\varphi$ giữa hai đường thẳng $\Delta_1$, $\Delta_2$ được xác định thông qua công thức
$$
\cos \varphi = \left| \cos(\vec{n}_1, \vec{n}_2) \right| = \frac{\left| \vec{n}_1 \cdot \vec{n}_2 \right|}{\left| \vec{n}_1 \right| \left| \vec{n}_2 \right|} = \frac{\left| a_1 a_2 + b_1 b_2 \right|}{\sqrt{a_1^2 + b_1^2} \sqrt{a_2^2 + b_2^2}}.
$$

---
*33*

Hai đường thẳng $\Delta_1, \Delta_2$ vuông góc với nhau khi và chỉ khi
$$
\cos \varphi = 0 \Leftrightarrow \vec{n}_1 \cdot \vec{n}_2 = a_1 a_2 + b_1 b_2 = 0.
$$

### 3. Khoảng cách từ một điểm đến một đường thẳng

Cho điểm $M(x_0; y_0)$ và đường thẳng $\Delta: ax + by + c = 0$. Khoảng cách từ điểm $M$ đến đường thẳng $\Delta$, kí hiệu là $d(M, \Delta)$, được tính bởi công thức
$$
d(M, \Delta) = \frac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}.
$$

## B – Ví dụ

Ví dụ 1. Xét vị trí tương đối của các catch đường thẳng sau:
$$
\text{a) } d: x + y + 1 = 0 \text{ và } k: 2x + y - 3 = 0;
$$

$$
\text{b) } d: \begin{cases} x = 3 - t \\ y = 4 - 2t \end{cases} \text{ và } k: \begin{cases} x = 1 + t' \\ y = 2t' \end{cases};
$$

$$
\text{c) } d: \begin{cases} x = 6t \\ y = 2 + 2t \end{cases} \text{ và } k: x - 3y + 5 = 0.
$$

###

a) Do $\frac{1}{2} \neq \frac{1}{1}$ nên hai đường thẳng $d$ và $k$ cắt nhau.
b) Từ giả thiết ta có $\vec{u}_d = (-1; -2)$, $\vec{u}_k = (1; 2)$. Khi đó $\vec{u}_d = -\vec{u}_k$, do đó hai vecto chỉ phương của hai đường thẳng cùng phương. ặt khác, từ phương trình tham số của $d$ ta nhận thấy $d$ đi qua điểm $M(3; 4)$. Thay toạ độ điểm $M$ vào phương trình đường thẳng $k$ ta có
$$
\begin{cases} 3 = 1 + t' \\ 4 = 2t' \end{cases} \Leftrightarrow \begin{cases} t' = 2 \\ t' = 2 \end{cases} \Leftrightarrow t' = 2.
$$

Vậy $k$ cũng đi qua $M$. Từ đó suy ra hai đường thẳng trùng nhau.
c) Từ giả thiết ta có $\vec{u}_d = (6; 2)$, $\vec{n}_k = (1; -3)$. Khi đó vecto pháp tuyến của đường thẳng $d$ là $\vec{n}_d = (-2; 6)$, do đó $\vec{n}_d = -2\vec{n}_k$. vậy hai vecto pháp tuyến của hai đường thẳng cùng phương. ặt khác, từ phương trình tham số của $d$ ta nhận thấy $d$ đi qua điểm $N(0; 2)$. Thay toạ độ điểm $N$ vào phương trình đường thẳng $k$ ta có $0 - 3 \cdot 2 + 5 \neq 0$. Do đó $N$ không thuộc đường thẳng $k$. vậy hai đường thẳng song song với nhau.
---
*34*

## Lưu ý

- * Khi xét vị trí tương đối của hai đường thẳng, ta có thể chuyển về tìm số điểm chung của hai đường thẳng.
- * Một trong những sự lúng túng của nhiều em khi làm dạng bài này là ta cố hold chuyển tất cả các phương trình của các đường thẳng về dạng tổng quát.
- * Khi hai đường thẳng có các vecto pháp tuyến (các vecto chỉ phương tương ứng) cùng phương, nhiều em hay nhầm lấn khi kết luận ngay rằng hai đường thẳng song song mà không kiểm tra xem hai đường thẳng đó có trùng nhau hay không. Trong tình huống này, để biết chính xác vị trí giữa hai đường thẳng ta cần xét thêm điểm chung của hai đường thẳng.
Ví dụ 2. Tính góc giữa các catch đường thẳng sau.
$$
\text{a) } d: \sqrt{3}x - y + 2 = 0 \text{ và } k: x - \sqrt{3}y - 2 = 0.
$$

$$
\text{b) a: } \begin{cases} x = 2 + t \\ y = 1 - 2t \end{cases} \text{ và b: } \begin{cases} x = 1 + t' \\ y = 5 + 3t' \end{cases}.
$$

$$
\text{c) p: } \begin{cases} x = 3 - 5t \\ y = 2 + 4t \end{cases} \text{ và q: } 5x - 4y + 3 = 0.
$$

##

a) Gọi $\varphi$ là góc giữa hai đường thẳng $d$ và $k$. Từ giả thiết ta có $\vec{n}_d = (\sqrt{3}; -1)$, $\vec{n}_k = (1; -\sqrt{3})$. Do đó theo công thức tính góc của hai đường thẳng ta có
$$
\cos \varphi = |\cos(\vec{n}_d, \vec{n}_k)| = \frac{|\vec{n}_d \cdot \vec{n}_k|}{|\vec{n}_d| \cdot |\vec{n}_k|} = \frac{|2\sqrt{3}|}{2 \cdot 2} = \frac{\sqrt{3}}{2} \Rightarrow \varphi = 30^{\circ}.
$$

Vậy góc giữa hai đường thẳng là $\varphi = 30^{\circ}$.
b) Gọi $\alpha$ là góc giữa hai đường thẳng $a$ và $b$. Từ giả thiết ta có $\vec{u}_a = (1; -2)$, $\vec{u}_b = (1; 3)$. Do đó theo công thức tính góc của hai đường thẳng ta có
$$
\cos \alpha = |\cos(\vec{u}_a, \vec{u}_b)| = \frac{|\vec{u}_a \cdot \vec{u}_b|}{|\vec{u}_a| \cdot |\vec{u}_b|} = \frac{|-5|}{\sqrt{5} \cdot \sqrt{10}} = \frac{\sqrt{2}}{2} \Rightarrow \alpha = 45^{\circ}.
$$

Vậy góc giữa hai đường thẳng $a$ và $b$ là $\alpha = 45^{\circ}$.
---
*35*

c) Gọi $\beta$ là góc giữa hai đường thẳng $p$ và $q$. Từ giả thiết ta có $\vec{u}_p = (-5;4) \Rightarrow \vec{n}_p = (4;5)$. Mặt khác $\vec{n}_q = (5;-4)$. Do đó theo công thức tính góc của hai đường thẳng thì
$$
\cos\beta = |\cos(\vec{n}_p, \vec{n}_q)| = \frac{|\vec{n}_p \cdot \vec{n}_q|}{|\vec{n}_p| \cdot |\vec{n}_q|} = 0 \Rightarrow \beta = 90^{\circ}.
$$

Vậy góc giữa hai đường thẳng $p$ và $q$ là $\beta = 90^{\circ}$.
### Lưu ý

- * Khi tính góc giữa hai đường thẳng chúng ta cần phải dựa vào công thức góc giữa hai vecto chỉ phương hoặc hai vecto pháp tuyến của hai đường thẳng đó. nhiều em hay mắc sai lầm khi dùng công thức tính góc giữa hai đường thẳng bằng vecto chỉ phương của đường thẳng này và vecto pháp tuyến của đường thẳng kia.
- * nhiều em thường mắc lối khi tính góc giữa hai đường thẳng bằng cách đưa về góc giữa hai vecto pháp tuyến (hoặc hai vecto chỉ phương). Khi góc giữa hai vecto là góc tù thì góc giữa hai đường thẳng sẽ bù với góc giữa hai vecto.
- * Gọi góc giữa hai đường thẳng là $\alpha$. Khi đề bài cần tính $\sin\alpha, \tan\alpha, \cot\alpha$ thì các em phải dùng công thức tính $\cos\alpha$ rồi áp dụng các tính chất giá trị lượng giác của một góc để tính $\sin\alpha, \tan\alpha, \cot\alpha$.
**Ví dụ 3.** Cho đường thẳng $d: 2x - y + 1 = 0$ và hai điểm $A(-1;2), B(4;0)$.
a) Tính khoảng cách từ $A$ đến đường thẳng $d$.
b) Tìm toạ độ hình chiếu vuông góc của $A$ lên đường thẳng $d$.
c) Tìm điểm $C$ trên trục $Oy$ sao cho trọng tâm của tam giác $ABC$ thuộc đường thẳng $d$. Khi đó tính diện tích tam giác $ABC$.
###

a) Khoảng cách từ điểm $A$ đến đường thẳng $d$ là $\frac{|2 \cdot (-1) - 2 + 1|}{\sqrt{2^2 + (-1)^2}} = \frac{3}{\sqrt{5}} = \frac{3\sqrt{5}}{5}$.
b) Gọi $\Delta$ là đường thẳng đi qua $A$ và vuông góc với đường thẳng $d$. Khi đó $\Delta$ nhận vecto chỉ phương $\vec{u}_d = (1;2)$ của đường thẳng $d$ là một vecto pháp tuyến nên phương trình của $\Delta$ là $1(x+1)+2(y-2)=0 \Leftrightarrow x+2y-3=0$. Hình chiếu vuông góc $H$ của điểm $A$ trên đường thẳng $d$ là giao điểm của đường thẳng $d$
---
*36*

và $\Delta$. Do đó toạ độ của điểm $H$ là nghiệm của hệ phương trình $\begin{cases} 2x - y + 1 = 0 \\ x + 2y - 3 = 0 \end{cases}$. hệ phương trình ta được $x = \frac{1}{5}, y = \frac{7}{5}$. Vậy $H(\frac{1}{5}; \frac{7}{5})$.
c) điểm $C$ thuộc trục $Oy$ nên toạ độ của $C$ có dạng $C(0;c)$. Trọng tâm $G$ của tam giác $ABC$ có toạ độ là $G = (\frac{-1+4+0}{3}; \frac{2+0+c}{3}) = (1; \frac{2+c}{3})$. Do $G$ thuộc đường thẳng $d$ nên ta có $2 \cdot 1 - \frac{2+c}{3} + 1 = 0 \Rightarrow c = 7$. vậy $C(0;7)$.
Đường thẳng $AB$ nhận vecto $\overline{AB} = (5;-2)$ là một vecto chỉ phương nên $AB$ nhận vecto $\vec{n}(2;5)$ là một vecto pháp tuyến. Phương trình của $AB$ là $2x + 5y - 8 = 0$. Khi đó diện tích tam giác $ABC$ là
$$
S_{ABC} = \frac{1}{2} \cdot d(C, AB) \cdot AB = \frac{1}{2} \cdot \frac{|2 \cdot 0 + 5 \cdot 7 - 8|}{\sqrt{2^2 + 5^2}} \cdot \sqrt{5^2 + (-2)^2} = \frac{27}{2}.
$$

## Lưu ý

- Khi tìm hình chiếu vuông góc $H$ của $A$ lên đường thẳng $d$ ta có thể viết phương trình tham số của $d$ và biểu diễn toạ độ của $H$ tính theo một tham số. Sau đó dùng điều kiện $AH \perp d \Leftrightarrow \overline{AH} \cdot \vec{u}_d = 0$ để tính ra tham số. Từ đó các em tìm được toạ độ của điểm $H$.
- Diện tích tam giác $ABC$ có thể tính theo công thức $S_{ABC} = \frac{1}{2} \cdot AB \cdot AC \cdot \sin A$. Từ đó áp dụng các công thức tính diện tích tam giác để suy ra góc, độ dài các đường cao, bán kính đường tròn nội tiếp và bán kính đường tròn ngoại tiếp tam giác $ABC$.
## C -Board

7.10. Xét vị trí tương đối của các gặp đường thẳng sau:
a) $m: x + y - 2 = 0$ và $k: 2x + 2y - 4 = 0$.

b) $a: \begin{cases} x = 1 + 2t \\ y = 4 \end{cases}$ và $b: \begin{cases} x = 3t' \\ y = 1 + t' \end{cases}$.

c) $d_1: x - 2y - 1 = 0$ và $d_2: \begin{cases} x = 1 - 2t \\ y = 2 - t \end{cases}$.

---
*37*

