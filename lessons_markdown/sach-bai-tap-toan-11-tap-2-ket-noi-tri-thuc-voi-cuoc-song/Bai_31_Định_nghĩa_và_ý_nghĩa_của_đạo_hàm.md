# Bai 31 Định nghĩa và ý nghĩa của đạo hàm

================================================================================

- 8.24. Một nhóm 50 học sinh đi cắm trại, trong đó có 23 em mang theo bánh ngọt, 22 em mang theo nước uống và 5 em mang theo cả bánh ngọt lẫn nước uống. Chọn ngẫu nhiên một học sinh trong nhóm. Tính xác suất để học sinh đó:
- a) Mang theo hoặc bánh ngọt hoặc nước uống.
- b) Không mang theo cả bánh ngọt và nước uống.
- 8.25. Một lớp 40 học sinh, trong đó có 22 em học khá môn Toán, 25 em học khá môn Ngữ văn và 3 em không học khá cả hai môn này. Chọn ngẫu nhiên một học sinh trong lớp. Tính xác suất để em đó:
- a) Học khá ít nhất một trong hai môn Toán hoặc Ngữ văn.
- b) Học khá cả môn Toán và môn Ngữ văn.
- 8.26. Chọn ngẫu nhiên hai người từ một nhóm 9 nhà toán học tham dự hội thảo, trong nhóm có 5 nhà toán học nam và 4 nhà toán học nữ. Tính xác suất để hai người được chọn có cùng giới tính.
- 8.27. Cho $A, B$ là hai biến cố độc lập và xung khắc với $P(A) = 0,35; P(A \cup B) = 0,8$. Tính xác suất để:
- a) Xây ra $B$.
- b) Xây ra cả $A$ và $B$.
- c) Xây ra đúng một trong hai biến cố $A$ hoặc $B$.
- 8.28. Cho hai biến cố $A, B$ với $P(A) = \frac{1}{4}, P(\bar{B}) = \frac{1}{5}, P(A \cup B) = \frac{7}{8}$. Hỏi $A$ và $B$ có độc lập hay không?
---
*53*

CHƯƠNG IX ĐẠO HÀM
## BÀI 31 ĐỊNH NGHĨA VÀ Ý NGHĨA CỦA ĐẠO HÀM

## A – Kiến thức cần nhớ

## 1. Đạo hàm của hàm số tại một điểm

- Định nghĩa: Cho hàm số $y = f(x)$ xác định trên khoảng $(a; b)$ và điểm $x_0 \in (a; b)$. Nếu tồn tại, giới hạn (hữ hạn)
$$
\lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}
$$

thì giới hạn đó được gọi là đạo hàm của $f(x)$ tại điểm $x_0$, kí hiệu là $f'(x_0)$ hoặc $y'(x_0)$.
- Cách viết khác của định nghĩa: $f'(x_0) = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h}$.
- Quy tắc tính đạo hàm của hàm số tại một điểm bằng định nghĩa:
Bước 1: Tính $f(x) - f(x_0)$.
Bước 2: Lập và rút gọn tỉ số $\frac{f(x) - f(x_0)}{x - x_0}$ với $x \in (a; b), x \neq x_0$.
Bước 3: Tìm giới hạn $\lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}$.
## 2. Ý nghĩa hình học của đạo hàm

- Hệ số góc tiếp tuyến của đồ thị hàm số $y = f(x)$ tại điểm $M(x_0; f(x_0))$ là $k = f'(x_0)$ nếu đạo hàm $f'(x_0)$ tồn tại.
- Phương trình tiếp tuyến của đồ thị hàm số $y = f(x)$ tại điểm $M(x_0; y_0)$, $y_0 = f(x_0)$ là: $y - y_0 = f'(x_0)(x - x_0)$.
---
*54*

### 3. Ý nghĩa vật lí của đạo hàm

Vận tốc tức thời của chuyển động $s = s(t)$ tại thời điểm $t$ là $v(t) = s'(t)$.
## B - Ví dụ

**Ví dụ 1.** Tính đạo hàm của hàm số $y = x + \sqrt{x - 1}$ tại điểm $x_0 = 2$.
**Giải**
Tập xác định của hàm số là $D = [1; +\infty)$.
Tại điểm $x_0 = 2$, $y_0 = 2 + \sqrt{2-1} = 3$. Với $1 \le x \ne 2$, ta có:
$$
\frac{y - y_0}{x - x_0} = \frac{x + \sqrt{x - 1} - 3}{x - 2} = \frac{(x - 2) + (\sqrt{x - 1} - 1)}{x - 2} = 1 + \frac{\sqrt{x - 1} - 1}{x - 2}.
$$

Do đó:
$$
\begin{aligned} y'(2) &= \lim_{x \to 2} \left( 1 + \frac{\sqrt{x-1}-1}{x-2} \right) = 1 + \lim_{x \to 2} \frac{(\sqrt{x-1}-1)(\sqrt{x-1}+1)}{(x-2)(\sqrt{x-1}+1)} \\ &= 1 + \lim_{x \to 2} \frac{(x-1)-1}{(x-2)(\sqrt{x-1}+1)} = 1 + \lim_{x \to 2} \frac{1}{\sqrt{x-1}+1} = 1 + \frac{1}{1+1} = \frac{3}{2}. \end{aligned}
$$

$$
\text{Vậy } y'(2) = \frac{3}{2}.
$$

**Ví dụ 2.** Tính đạo hàm (nếu tồn tại) của hàm số $y = |x - 1|x^2$ tại điểm $x_0 = 1$.
**Giải**
Đạo hàm $y'(1)$ (nếu có) là:
$$
y'(1) = \lim_{x \to 1} \frac{y - 0}{x - 1} = \lim_{x \to 1} \frac{|x - 1|x^2}{x - 1}.
$$

Ta cần tính riêng các giới hạn bên phải và bên trái tại điểm 1. Ta có:
$$
\lim_{x \to 1^+} \frac{|x - 1|x^2}{x - 1} = \lim_{x \to 1^+} \frac{(x - 1)x^2}{x - 1} = \lim_{x \to 1^+} x^2 = 1;
$$

$$
\lim_{x \to 1^-} \frac{|x - 1|x^2}{x - 1} = \lim_{x \to 1^-} \frac{-(x - 1)x^2}{x - 1} = \lim_{x \to 1^-} (-x^2) = -1.
$$

Giới hạn bên phải và bên trái tại điểm 1 khác nhau nên không tồn tại giới hạn
$$
\lim_{x \to 1} \frac{|x - 1|x^2}{x - 1}. \text{ Do đó, đạo hàm } y'(1) \text{ không tồn tại.}
$$

---
*55*

Chú ý. $|x - 1|x^2 = (x - 1)x^2$ khi $x \ge 1$ và $|x - 1|x^2 = -(x - 1)x^2$ khi $x < 1$ nên để khử vô định trong giới hạn trên ta phải xét riêng các giới hạn một phía.
Ví dụ 3. Cho hàm số $y = (2x + 1)^2$.
- a) Bằng định nghĩa, hãy tính đạo hàm của hàm số đã cho tại điểm $x_0 = -1$.
- b) Viết phương trình tiếp tuyến của đồ thị hàm số tại điểm $A(-1, 1)$.
Giải
- a) Ati điểm $x_0 = -1$, $y_0 = (-2 + 1)^2 = 1$. Với $x \neq -1$, ta có:
$$
\frac{y - 1}{x - (-1)} = \frac{(2x + 1)^2 - 1}{x + 1} = \frac{(2x + 1 - 1)(2x + 1 + 1)}{x + 1} = 2 \cdot 2x.
$$

$$
\text{Do đó: } y'(-1) = \lim_{x \to -1} \frac{y - 1}{x - (-1)} = \lim_{x \to -1} 2 \cdot 2x = -4.
$$

- b) Phương trình tiếp tuyến của đồ thị hàm số tại điểm $A(-1, 1)$ là:
$$
y - 1 = y'(-1)(x - (-1)) = -4(x + 1) \text{ hay } y = -4x - 3.
$$

Ví dụ 4. Cho hàm số $y = \frac{8}{x}$, $x \neq 0$.
- a) Tính đạo hàm của hàm số tại điểm $x_0$ bất kì, $x_0 \neq 0$.
- b) Viết phương trình tiếp tuyến của đồ thị hàm số tại điểm có hoành độ $x_0 = 2$.
- c) Viết phương trình tiếp tuyến của đồ thị hàm số, biết tiếp tuyến đó song song với đường thẳng có phương trình $y = -2x + 8$.
Giải
- a) Với $x_0 \neq 0$ bất kì, ta có:
$$
y'(x_0) = \lim_{x \to x_0} \frac{\frac{8}{x} - \frac{8}{x_0}}{x - x_0} = \lim_{x \to x_0} \frac{8(x_0 - x)}{(x - x_0)x_0 \cdot x} = \lim_{x \to x_0} \frac{-8}{x_0 \cdot x} = -\frac{8}{x_0^2}.
$$

- b) Với $x_0 = 2$ ta có $y_0 = 4$ và $y'(2) = -2$. Phương trình tiếp tuyến của đồ thị hàm số tại điểm có hoành độ $x_0 = 2$ là:
$$
y - 4 = -2(x - 2) = -2x + 4 \text{ hay } y = -2x + 8.
$$

- c) Hệ số góc tiếp tuyến có dạng $k = y'(x_0) = -\frac{8}{x_0^2}$ ($x = x_0$ là hoành độ tiếp điểm).
Do tiếp tuyến song song với đường thẳng $y = -2x + 8$ nên hệ số góc của tiếp tuyến là $k = -2$.
---
*56*

