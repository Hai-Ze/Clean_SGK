# Bai 15 Phương trình đường thẳng trong không gian

================================================================================

L induy tập 11. Trong không gian Oxyz, cho hai mặt phẳng (P): $x + 3y + z + 2 = 0$ và (Q): $x + 3y + z + 5 = 0$.
- a) Chứng minh rằng (P) và (Q) song song với nhau.
- b) Lấy một điểm thuộc (P), tính khoảng cách từ điểm đó đến (Q). Từ đó tính khoảng cách giữa hai mặt phẳng (P) và (Q).
Vận dụng 5. (H.5.14) Góc quan sát ngang của một camera là 115°. Trong không gian Oxyz, camera được đặt tại điểm C(1; 2; 4) và chiếu thẳng về phía mặt phẳng (P): $x + 2y + 2z + 3 = 0$. Hỏi vùng quan sát được trên mặt phẳng (P) của camera là hình tròn có bán kính bằng bao nhiêu? (Làm tròn kết quả đến chữ số thập phân thứ nhất.)
> *Hình 5.14*

## BÀI TẬP

- 5.1. Trong không gian Oxyz, viết phương trình mặt phẳng đi qua điểm $M(1; 2; -1)$ và vuông góc với trục Ox.
- 5.2. Trong không gian Oxyz, cho hình hộp $ABCD.A'B'C'D'$, với $A(1; -1; 3)$, $B(0; 2; 4)$, $D(2; -1; 1)$, $A'(0; 1; 2)$.
- a) Tính toạ độ các điểm $C, B', D'$.
- b) Viết phương trình mặt phẳng ($CB'D'$).
- 5.3. Trong không gian Oxyz, viết phương trình mặt phẳng (P) đi qua điểm $M(1; -1; 5)$ và vuông góc với hai mặt phẳng (Q): $3x + 2y - z = 0$, (R): $x + y - z = 0$.
- 5.4. Trong không gian Oxyz, viết phương trình mặt phẳng đi qua $M(2; 3; -1)$, song song với trục Ox và vuông góc với mặt phẳng (Q): $x + 2y - 3z + 1 = 0$.
- 5.5. Trong không gian Oxyz, tính khoảng cách từ gốc toạ độ đến mặt phẳng (P): $2x + 2y - z + 1 = 0$.
- 5.6. Trong không gian Oxyz, cho hai mặt phẳng (P): $x + y + z + 2 = 0$, (Q): $x + y + z + 6 = 0$. Chứng minh rằng hai mặt phẳng đã cho song song với nhau và tính khoảng cách giữa hai mặt phẳng đó.
- 5.7. Trong không gian Oxyz, cho hai mặt phẳng (P): $x + 3y - z = 0$, (Q): $x - y - 2z + 1 = 0$.
- a) Chứng minh rằng hai mặt phẳng (P) và (Q) vuông góc với nhau.
- b) Tìm điểm $M$ thuộc trục Ox và cách đều hai mặt phẳng (P) và (Q).
- 5.8. Bác An dự định làm bốn mái củai nhà sao cho chúng là bốn mặt bên của một hình chóp đều và các mái nhà kề nhau thì vuông góc với nhau. Hỏi ý tưởng trên có thực hiện được không?
> *Hình 5.15*

- 5.9. Trong không gian Oxyz, mộti nhà có sàn nhà thuộc mặt phẳng Oxy, trần nhà tầng 1 thuộc mặt phẳng $z - 1 = 0$, mái nhà tầng 2 thuộc mặt phẳng $x + y + 50z - 100 = 0$. Hỏi trong ba mặt phẳng tương ứng chứa sàn nhà, trần tầng 1, mái tầng 2, hai mặt phẳng nào song song với nhau?
---
*39*

5.10. Xét một cối xay lúa trong không gian Oxyz, với đơn vị đo là mét. Nếu tác động vào tai cối xay lúa (ở vị trí P) một lực $\vec{F}$ thì moment lực $\vec{M}$ được tính bởi công thức $\vec{M} = [\vec{OP}, \vec{F}]$ (H.5.16). Trong quá trình xay, các thanh gỗ AB và PQ luôn có phương nằm ngang. Vecto lực $\vec{F}$ có giá song song với AB. Giải thích vì sao giá của vecto moment lực $\vec{M}$ có phương thẳng đứng?
> *Hình 5.16*

## Em có biết?

Hình học giải tích hay còn gọi là hình học toạ độ là lĩnh vực toán học dùng ngôn ngữ và phương pháp đại số để nghiên cứu hình học. Trong hình học giải tích, mỗi đối tượng hình học được cho tương ứng với một đối tượng đại số: điểm cho tương ứng với toạ độ của điểm, đường cho tương ứng với phương trình của đường, mặt cho tương ứng với phương trình của mặt. Ngoài phương trình mặt phẳng đã được trình bày ở bài học trên và phương trình mặt cầu sẽ được học trong� 17, sau đây là phương trình của một số mặt xuất hiện nhiều trong cuộc sống:
Mặt ellipsoid hay còn gọi là mặt trái xoan (H.5.17) có phương trình:
$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1.
$$

> *Hình 5.17*

Mặt hyperboloid một tầng (H.5.18) có phương trình:
$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} - \frac{z^2}{c^2} = 1.
$$

> *Hình 5.18*

Mặt hyperboloid hai tầng (H.5.19) có phương trình:
$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} - \frac{z^2}{c^2} = -1.
$$

> *Hình 5.19*

Mặt nón elliptic (H.5.20) có phương trình:
$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} - \frac{z^2}{c^2} = 0.
$$

> *Hình 5.20*

Mặt paraboloid elliptic (H.5.21) có phương trình:
$$
z = \frac{x^2}{a^2} + \frac{y^2}{b^2}.
$$

> *Hình 5.21*

Mặt paraboloid hyperbolic hay còn gọi là mặt yên ngựa (H.5.22) có phương trình:
$$
z = \frac{x^2}{a^2} - \frac{y^2}{b^2}.
$$

> *Hình 5.22*

($a, b, c > 0$ và không bằng nhau.)
---
*40*

## Bài 15 PHƯƠNG TRÌNH ĐƯỜNG THỂNG TRONG KHÔNG GIAN

## THUẬT NGỮ

- Vecto chỉ phương của đường thẳng
- Phương trình tham số của đường thẳng
- Phương trình chính tắc của đường thẳng
- Hai đường thẳng vuông góc với nhau
- Hai đường thẳng song song với nhau
- Hai đường thẳng trùng nhau
- Hai đường thẳng chéo nhau
- Hai đường thẳng cắt nhau
## KIỂN THỨC, KĨ NĂNG

- NHận biết các phương trình tham số, chính tắc của đường thẳng.
- Viết phương trình đường thẳng đi qua một điểm và biết vecto chỉ phương.
- Viết phương trình đường thẳng đi qua hai điểm
- NHận biết vị trí tương đối của hai đường thẳng.
- Vận dụng kiến thức về phương trình đường thẳng, vị trí tương đối giữa hai đường thẳng vào một số bài toán liên quan đến thực tiễn.
Trong không gian $Oxyz$, mắt một người quan sát đặt ở điểm $M(2; 3; -4)$ và vật cần quan sát đặt tại điểm $N(-1; 0; 8)$. Một tấm bìa chắn đường truyền của ánh sáng có dạng hình tròn với tâm $O(0; 0; 0)$, bán kính bằng 3 và đặt trong mặt phẳng $Oxy$. Hỏi bìa có che khuất tâm nhìn của người quan sát đối với vật đặt ở điểm $N$ hay không?
## 1. PHƯƠNG TRÌNH ĐƯỜNG THỂNG

## a) Vecto chỉ phương của đường thẳng

## H01. Hình thành khái niệm vecto chỉ phương của đường thẳng

Trong không gian, cho điểm $M$ và vecto $\vec{u}$ khác vecto-không. Khẳng định nào trong hai khẳng định sau là đúng?
- a) Có duy nhất đường thẳng đi qua $M$ và vuông góc với giá của $\vec{u}$.
- b) Có duy nhất đường thẳng đi qua $M$ và song song hoặc trùng với giá của $\vec{u}$.
Vecto $\vec{u} \neq \vec{0}$ được gọi là vecto chỉ phương của đường thẳng $\Delta$ nếu giá của $\vec{u}$ song song hoặc trùng với $\Delta$.
> *Hình 5.23*

## Chú ý

- Đường thẳng hoàn toàn xác định khi biết một điểm mà nó đi qua và một vecto chỉ phương.
- Nếu $\vec{u}$ là một vecto chỉ phương của $\Delta$ thì $k\vec{u}$ (với $k$ là một số khác 0) cũng là một vecto chỉ phương của $\Delta$.
Ví dụ 1. Cho hình $ABCD.A'B'C'D'$. Hãy chỉ ra các vecto chỉ phương của đường thẳng $BC'$ mà điểm đâu và điểm cuối của vecto đó đều là các định của hình $ABCD.A'B'C'D'$.
Giải (H.5.24)
Đường thẳng $BC'$ nhận các vecto $\overline{BC'}$, $\overline{C'B}$, $\overline{AD'}$, $\overline{D'A}$ là các vecto chỉ phương.
> *Hình 5.24*

---
*41*

L cruc 1. Cho hình lăng trụ ABC.A'B'C' (H.5.25). Trong các vecto có điểm đâu và điểm cuối đều là đỉnh của hình lăng trụ, những vecto nào là vecto chỉ phương của đường thẳng AB?
## b) Phương trình tham số của đường thẳng

H 02. Hình thành khái niệm phương trình tham số của đường thẳng
Trong không gian Oxyz, một vật thể chuyển động với vecto vận tốc không đổi $\vec{u} = (a; b; c) \neq \vec{0}$ và xuất phát từ điểm $A(x_0; y_0; z_0)$ (H.5.26).
- a) Hỏi vật thể chuyển động trên đường thẳng nào (chỉ ra điểm mà nó đi qua và vecto chỉ phương của đường thẳng đó)?
- b) Giả sử tại thời điểm $t$ ($t > 0$) tính từ khi xuất phát, vật thể ở vị trí $M(x; y; z)$. Tính $x, y, z$ theo $a, b, c, x_0, y_0, z_0$ và $t$.
> *Hình 5.25*

> *Hình 5.26*

Trong không gian Oxyz, cho đường thẳng $\Delta$ đi qua điểm $A(x_0; y_0; z_0)$ và có vecto chỉ phương $\vec{u} = (a; b; c)$. Hệ phương trình:
$$
\begin{cases} x = x_0 + at \\ y = y_0 + bt \\ z = z_0 + ct \end{cases}
$$

được gọi là phương trình tham số của đường thẳng $\Delta$ ($t$ là tham số, $t \in \mathbb{R}$).
## Chú ý

- Với các số $a, b, c$ không đồng thời bằng 0, hệ phương trình $\begin{cases} x = x_0 + at \\ y = y_0 + bt \\ z = z_0 + ct \end{cases}$ ($t \in \mathbb{R}$) xác định một đường thẳng đi qua $M(x_0; y_0; z_0)$ và có vecto chỉ phương $\vec{u} = (a; b; c)$.
- Từ phương trình tham số của đường thẳng, mỗi giá trị của tham số tương ứng với một điểm thuộc đường thẳng đó và ngược lại.
Ví dụ 2. Trong không gian Oxyz, cho đường thẳng $\Delta$: $\begin{cases} x = -1 + 3t \\ y = 1 \\ z = 2t. \end{cases}$
- a) Hãy chỉ ra một điểm thuộc $\Delta$ và một vecto chỉ phương của $\Delta$.
- b) Viết phương trình tham số của đường thẳng $\Delta'$ đi qua $A(2; 1; 0)$ và có vecto chỉ phương $\vec{v} = (3; 0; 2)$.
## Giải

$$
\text{a) Do } \Delta \text{ có phương trình } \begin{cases} x = -1 + 3t \\ y = 1 + 0t \\ z = 0 + 2t \end{cases}
$$

nên điểm $M(-1; 1; 0)$ thuộc $\Delta$ và $\vec{u}(3; 0; 2)$ là một vecto chỉ phương của $\Delta$.
$$
\text{b) Đường thẳng } \Delta' \text{ có phương trình tham số là } \begin{cases} x = 2 + 3s \\ y = 1 \\ z = 2s. \end{cases}
$$

---
*42*

Luyên tập 2. Trong không gian Oxyz, cho đường thẳng $\Delta: \begin{cases} x = 2 + t \\ y = 3t \\ z = 1 + t. \end{cases}$
- a) Hãy chỉ ra hai điểm thuộc $\Delta$ và một vecto chỉ phương của $\Delta$.
- b) Viết phương trình tham số của đường thẳng đi qua gốc toạ độ $O(0; 0; 0)$ và có vecto chỉ phương $\vec{v} = (1; 3; 1)$.
## c) Phương trình chính tắc của đường thẳng

HĐ3. Hình thành khái niệm phương trình chính tắc của đường thẳng
Trong không gian Oxyz, cho đường thẳng $\Delta$ đi qua điểm $A(x_0; y_0; z_0)$ và có vecto chỉ phương $\vec{u} = (a; b; c)$ ($a, b, c$ là các số khác 0).
- a) điểm $M(x; y; z)$ thuộc $\Delta$ khi và chỉ khi hai vecto $\overline{AM} = (x - x_0; y - y_0; z - z_0)$ và $\vec{u} = (a; b; c)$ có mối quan hệ gì?
- b) điểm $M(x; y; z)$ thuộc $\Delta$ khi và chỉ khi các phân số $\frac{x-x_0}{a}, \frac{y-y_0}{b}, \frac{z-z_0}{c}$ có mối quan hệ gì?
Trong không gian Oxyz, cho đường thẳng $\Delta$ đi qua điểm $A(x_0; y_0; z_0)$ và có vecto chỉ phương $\vec{u} = (a; b; c)$ với $a, b, c$ là các số khác 0.
Hệ phương trình
$$
\frac{x - x_0}{a} = \frac{y - y_0}{b} = \frac{z - z_0}{c}
$$

được gọi là phương trình chính tắc của đường thẳng $\Delta$.
Ví dụ 3. Trong không gian Oxyz, cho đường thẳng $\Delta: \frac{x-1}{2} = \frac{y}{3} = \frac{z+2}{1}$.
Hãy chỉ ra một điểm thuộc $\Delta$ và một vecto chỉ phương của $\Delta$.
Giải
Đường thẳng $\Delta$ có phương trình $\frac{x-1}{2} = \frac{y-0}{3} = \frac{z-(-2)}{1}$ nên điểm $A(1; 0; -2)$ thuộc $\Delta$ và $\vec{u} = (2; 3; 1)$ là một vecto chỉ phương của $\Delta$.
Luyên tập 3. Trong không gian Oxyz, cho đường thẳng $\Delta: \frac{x+1}{3} = \frac{y-1}{1} = \frac{z-2}{5}$. Hãy chỉ ra một vecto chỉ phương của $\Delta$ và hai điểm thuộc $\Delta$.
Ví dụ 4. Trong không gian Oxyz, viết phương trình tham số và phương trình chính tắc của đường thẳng $\Delta$ đi qua điểm $M(1; -2; 4)$ và có vecto chỉ phương $\vec{u} = (3; -5; 1)$.
Giải
Đường thẳng $\Delta$ có phương trình tham số là: $\begin{cases} x = 1 + 3t \\ y = -2 - 5t \\ z = 4 + t \end{cases}$ và có phương trình chính tắc là: $$ \frac{x-1}{3} = \frac{y+2}{-5} = \frac{z-4}{1} $$
---
*43*

- L induy tập 4. Trong không gian Oxyz, viết phương trình tham số và phương trình chính tắc của đường thẳng $\Delta$ đi qua điểm $A(2; -1; 0)$ và có vecto chỉ phương $\vec{u} = (-1; 2; 3)$.
- Ví dụ 5. Trong không gian Oxyz, viết phương trình tham số của đường thẳng $\Delta$ đi qua điểm $M(-1; 4; 5)$ và vuông góc với mặt phẳng ($\alpha$): $3x + 2y = 0$.
Giải
Mặt phẳng ($\alpha$) có vecto pháp tuyến $\vec{n} = (3; 2; 0)$. Giá của $\vec{n} = (3; 2; 0)$ và $\Delta$ cùng vuông góc với ($\alpha$) nên chúng trùng nhau hoặc song song với nhau. Do đó $\Delta$ nhận $\vec{n} = (3; 2; 0)$ làm một vecto chỉ phương.
Vậy $\Delta$ có phương trình tham số là: $$ \begin{cases} x = -1 + 3t \\ y = 4 + 2t \\ z = 5. \end{cases} $$
Nhận xét. Đường thẳng $\Delta$ trong Ví dụ 5 không có phương trình chính tắc.
- L induy tập 5. Trong không gian Oxyz, viết phương trình tham số của đường thẳng $\Delta$ đi qua điểm $M(2; -1; 3)$ và vuông góc với mặt phẳng Oyz.
## d) Lập phương trình đường thẳng đi qua hai điểm

- HĐ4. Lập phương trình đường thẳng đi qua hai điểm
Trong không gian Oxyz, cho hai điểm phân biệt $A_1(x_1; y_1; z_1)$, $A_2(x_2; y_2; z_2)$.
- a) Hãy chỉ ra một vecto chỉ phương của đường thẳng $A_1A_2$.
- b) Viết phương trình đường thẳng $A_1A_2$.
Trong không gian Oxyz, cho hai điểm phân biệt $A_1(x_1; y_1; z_1)$ và $A_2(x_2; y_2; z_2)$. Đường thẳng $A_1A_2$ có vecto chỉ phương $\vec{A_1A_2} = (x_2 - x_1; y_2 - y_1; z_2 - z_1)$.
- Đường thẳng $A_1A_2$ có phương trình tham số là $$ \begin{cases} x = x_1 + (x_2 - x_1)t \\ y = y_1 + (y_2 - y_1)t \\ z = z_1 + (z_2 - z_1)t \end{cases} \quad (t \in \mathbb{R}). $$
- Trong trường hợp $x_1 \neq x_2$, $y_1 \neq y_2$, $z_1 \neq z_2$ thì đường thẳng $A_1A_2$ có phương trình chính tắc là:
$$
\frac{x - x_1}{x_2 - x_1} = \frac{y - y_1}{y_2 - y_1} = \frac{z - z_1}{z_2 - z_1}.
$$

- Ví dụ 6. Trong không gian Oxyz, viết phương trình tham số và phương trình chính tắc của đường thẳng đi qua hai điểm $A(1; 2; -1)$ và $B(2; 4; 0)$.
Giải
Đường thẳng $AB$ đi qua $A(1; 2; -1)$ và có vecto chỉ phương $\vec{AB} = (1; 2; 1)$. Do đó $AB$ có phương trình chính tắc là $\frac{x-1}{1} = \frac{y-2}{2} = \frac{z+1}{1}$ và có phương trình tham số là $$ \begin{cases} x = 1 + t \\ y = 2 + 2t \\ z = -1 + t. \end{cases} $$
- L induy tập 6. Trong không gian Oxyz, viết phương trình đường thẳng đi qua hai điểm $A(2; 1; 3)$ và $B(2; 4; 6)$.
---
*44*

- Vận dụng 1. (H.5.27) Trong tình huống mở đâu hãy thực hiện các bước sau và trả lời câu hỏi đã được nêu ra.
- a) Viết phương trình tham số của đường thẳng $MN$.
- b) Tính toạ độ giao điểm $D$ của đường thẳng $MN$ với mặt phẳng $Oxy$.
- c) Hỏi điểm $D$ có nằm giữa hai điểm $M$ và $N$ hay không?
> *Hình 5.27*

## 2. HAI ĐƯỜNG THỂNG VUÔNG GÓC

- HĐ5. Tim điều kiện để hai đường thẳng vuông góc với nhau
Trong không gian $Oxyz$, cho hai đường thẳng $\Delta_1, \Delta_2$ tương ứng có vecto chỉ phương $\vec{u}_1 = (a_1; b_1; c_1), \vec{u}_2 = (a_2; b_2; c_2)$.
- a) Hai đường thẳng $\Delta_1$ và $\Delta_2$ vuông góc với nhau khi và chỉ khi hai giá của $\vec{u}_1, \vec{u}_2$ có mối quan hệ gì?
- b) Tim điều kiện đối với $\vec{u}_1, \vec{u}_2$ để $\Delta_1$ và $\Delta_2$ vuông góc với nhau.
> *Hình 5.28*

Trong không gian $Oxyz$, cho hai đường thẳng $\Delta_1, \Delta_2$ tương ứng có vecto chỉ phương $\vec{u}_1 = (a_1; b_1; c_1), \vec{u}_2 = (a_2; b_2; c_2)$. Khi đó:
$$
\Delta_1 \perp \Delta_2 \Leftrightarrow \vec{u}_1 \cdot \vec{u}_2 = 0 \Leftrightarrow a_1a_2 + b_1b_2 + c_1c_2 = 0.
$$

- Ví dụ 7. Trong không gian $Oxyz$, chứng minh rằng hai đường thẳng sau vuông góc với nhau:
$$
\Delta_1: \begin{cases} x = 1 + 2t \\ y = -1 - 3t \\ z = 2 - t \end{cases}, \quad \Delta_2: \begin{cases} x = 2 + s \\ y = 1 - 2s \\ z = 3 + 8s. \end{cases}
$$

Giải
Các đường thẳng $\Delta_1, \Delta_2$ tương ứng có vecto chỉ phương $\vec{u}_1 = (2; -3; -1), \vec{u}_2 = (1; -2; 8)$.
Do $\vec{u}_1 \cdot \vec{u}_2 = 2 \cdot 1 + (-3) \cdot (-2) + (-1) \cdot 8 = 0$ nên $\Delta_1 \perp \Delta_2$.
- Lpolation 7. Trong không gian $Oxyz$, cho đường thẳng $\Delta: \frac{x-1}{2} = \frac{y}{1} = \frac{z-1}{-1}$. Hỏi đường thẳng $\Delta$ có vuông góc với trục Oz hay không?
- Vận dụng 2. At một nút giao thông có hai con đường. Trên thiết kế, trong không gian $Oxyz$, hai con đường đó tương ứng thuộc hai đường thẳng:
$$
\Delta_1: \begin{cases} x = 2 + t \\ y = 1 + t \\ z = 0 \end{cases}, \quad \Delta_2: \begin{cases} x = 1 - 2s \\ y = 2s \\ z = 1. \end{cases}
$$

Hỏi hai con đường trên có vuông góc với nhau hay không?
---
*45*

### 3. VỊ TRÍ TƯƠNG ĐỐI GIỮA HAI ĐƯỜNG THẢNG

#### HĐ6. Xác định vị trí tương đối giữa hai đường thẳng

Trong không gian Oxyz, cho hai đường thẳng $\Delta_1, \Delta_2$ lần lượt đi qua các điểm $A_1(x_1; y_1; z_1)$, $A_2(x_2; y_2; z_2)$ và tương ứng có vecto chỉ phương $\vec{u}_1 = (a_1; b_1; c_1)$, $\vec{u}_2 = (a_2; b_2; c_2)$ (H.5.29).
- a) Tìm điều kiện đối với $\vec{u}_1$ và $\vec{u}_2$ để $\Delta_1$ và $\Delta_2$ song song hoặc trùng nhau.
- b) Giả sử $[\vec{u}_1, \vec{u}_2] \neq \vec{0}$ và $\overline{A_1A_2} \cdot [\vec{u}_1, \vec{u}_2] = 0$ thì $\Delta_1$ và $\Delta_2$ có cắt nhau hay không?
- c) Giả sử $\overline{A_1A_2} \cdot [\vec{u}_1, \vec{u}_2] \neq 0$ thì $\Delta_1$ và $\Delta_2$ có chéo nhau hay không?
> *Hình 5.29*

Trong không gian Oxyz, cho hai đường thẳng $\Delta_1, \Delta_2$ lần lượt đi qua các điểm $A_1(x_1; y_1; z_1)$, $A_2(x_2; y_2; z_2)$ và tương ứng có vecto chỉ phương $\vec{u}_1 = (a_1; b_1; c_1)$, $\vec{u}_2 = (a_2; b_2; c_2)$. Khi đó:
- $\Delta_1 // \Delta_2 \Leftrightarrow \vec{u}_1$ cùng phương với $\vec{u}_2$ và $A_1 \notin \Delta_2$.
- $\Delta_1 \equiv \Delta_2 \Leftrightarrow \vec{u}_1$ cùng phương với $\vec{u}_2$ và $A_1 \in \Delta_2$.
- $\Delta_1$ và $\Delta_2$ cắt nhau $\Leftrightarrow \begin{cases} [\vec{u}_1, \vec{u}_2] \neq \vec{0} \\ \overline{A_1A_2} \perp [\vec{u}_1, \vec{u}_2] \end{cases} \Leftrightarrow \begin{cases} [\vec{u}_1, \vec{u}_2] \neq \vec{0} \\ \overline{A_1A_2} \cdot [\vec{u}_1, \vec{u}_2] = 0. \end{cases}$
- $\Delta_1$ và $\Delta_2$ chéo nhau $\Leftrightarrow \overline{A_1A_2} \cdot [\vec{u}_1, \vec{u}_2] \neq 0$.
#### Ví dụ 8. Trong không gian Oxyz, chứng minh rằng hai đường thẳng sau vuông góc với nhau và chéo nhau:

$$
\Delta_1: \begin{cases} x = 1 + t \\ y = 2 - t \\ z = -1 + 2t \end{cases} \text{ và } \Delta_2: \frac{x-4}{3} = \frac{y+1}{1} = \frac{z}{-1}.
$$

#####

Đường thẳng $\Delta_1$ đi qua điểm $A_1(1; 2; -1)$ và có vecto chỉ phương $\vec{u}_1 = (1; -1; 2)$.
Đường thẳng $\Delta_2$ đi qua điểm $A_2(4; -1; 0)$ và có vecto chỉ phương $\vec{u}_2 = (3; 1; -1)$.
Vì $\vec{u}_1 \cdot \vec{u}_2 = 1 \cdot 3 + (-1) \cdot 1 + 2 \cdot (-1) = 0$ nên $\vec{u}_1$ vuông góc với $\vec{u}_2$. Do đó $\Delta_1$ vuông góc với $\Delta_2$.
Ta có $\overline{A_1A_2} = (3; -3; 1)$ và $[\vec{u}_1, \vec{u}_2] = (-1; 7; 4)$.
Do $\overline{A_1A_2} \cdot [\vec{u}_1, \vec{u}_2] = 3 \cdot (-1) + (-3) \cdot 7 + 1 \cdot 4 = -20 \neq 0$ nên $\Delta_1$ và $\Delta_2$ chéo nhau.
#### Lpolation tập 8. Trong không gian Oxyz, chứng minh rằng hai đường thẳng sau song song với nhau:

$$
\Delta_1: \frac{x-3}{1} = \frac{y}{-2} = \frac{z-1}{3} \text{ và } \Delta_2: \frac{x-1}{1} = \frac{y-2}{-2} = \frac{z}{3}.
$$

---
*46*

## Ví dụ 9. Trong không gian Oxyz, chứng minh rằng hai đường thẳng sau cắt nhau:

$$
\Delta_1: \begin{cases} x = 1 - t \\ y = 2 + t \\ z = -1 + 2t \end{cases} \quad \text{và} \quad \Delta_2: \begin{cases} x = -6 + s \\ y = 5 + s \\ z = 5 + 2s. \end{cases}
$$

## Giải

Đường thẳng $\Delta_1$ đi qua $A_1(1; 2; -1)$ và có vecto chỉ phương $\vec{u}_1 = (-1; 1; 2)$. Đường thẳng $\Delta_2$ đi qua $A_2(-6; 5; 5)$ và có vecto chỉ phương $\vec{u}_2 = (1; 1; 2)$. Ta có $\overrightarrow{A_1A_2} = (-7; 3; 6)$ và $[\vec{u}_1, \vec{u}_2] = (0; 4; -2)$. Do $\overrightarrow{A_1A_2} \cdot [\vec{u}_1, \vec{u}_2] = (-7) \cdot 0 + 3 \cdot 4 + 6 \cdot (-2) = 0$ và $[\vec{u}_1, \vec{u}_2] \neq \vec{0}$ nên hai đường thẳng $\Delta_1$ và $\Delta_2$ cắt nhau.
## L indun tập 9. Trong không gian Oxyz, cho hai đường thẳng $\Delta_1: \frac{x-1}{1} = \frac{y+2}{1} = \frac{z-3}{4}$ và $\Delta_2: \frac{x+1}{1} = \frac{y+1}{1} = \frac{z}{4}$. Chứng minh rằng:

- a) Hai đường thẳng $\Delta_1$ và $\Delta_2$ song song với nhau;
- b) Đường thẳng $\Delta_1$ và trục Ox chéo nhau;
- c) Đường thẳng $\Delta_2$ trùng với đường thẳng $\Delta_3: \frac{x+2}{1} = \frac{y+2}{1} = \frac{z+4}{4}$;
- d) Đường thẳng $\Delta_2$ cắt trục Oz.
Chú ý. Để xét vị trí tương đối giữa hai đường thẳng, ta cũng có thể dựa vào các vecto chỉ phương và phương trình của hai đường thẳng đó theo tiêu chuẩn sau đây.
Trong không gian Oxyz, cho hai đường thẳng $\Delta_1, \Delta_2$ tương ứng có vecto chỉ phương $\vec{u}_1 = (a_1; b_1; c_1)$, $\vec{u}_2 = (a_2; b_2; c_2)$ và có phương trình tham số:
$$
\Delta_1: \begin{cases} x = x_1 + a_1 t \\ y = y_1 + b_1 t \\ z = z_1 + c_1 t, \end{cases} \quad \Delta_2: \begin{cases} x = x_2 + a_2 s \\ y = y_2 + b_2 s \\ z = z_2 + c_2 s. \end{cases}
$$

Xét hệ phương trình hai ẩn $t, s$: $\begin{cases} x_1 + a_1 t = x_2 + a_2 s \\ y_1 + b_1 t = y_2 + b_2 s \\ z_1 + c_1 t = z_2 + c_2 s \end{cases}$ (*).
Khi đó:
- • $\Delta_1 // \Delta_2 \Leftrightarrow \vec{u}_1$ cùng phương với $\vec{u}_2$ và hệ (*) vô nghiệm.
- • $\Delta_1 \equiv \Delta_2 \Leftrightarrow$ Hệ (*) có vô số nghiệm.
- • $\Delta_1$ cắt $\Delta_2 \Leftrightarrow$ Hệ (*) có nghiệm duy nhất.
- • $\Delta_1$ và $\Delta_2$ chéo nhau $\Leftrightarrow \vec{u}_1$ và $\vec{u}_2$ không cùng phương và hệ (*) vô nghiệm.
---
*47*

