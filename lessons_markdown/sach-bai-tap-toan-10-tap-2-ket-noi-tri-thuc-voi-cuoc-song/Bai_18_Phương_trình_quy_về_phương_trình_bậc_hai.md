# Bai 18 Phương trình quy về phương trình bậc hai

================================================================================

## C – Vấn đề

6.21. Xét dấu các tam thức bậc hai sau:
a) $f(x) = -x^2 + 6x + 7$;

c) $h(x) = -16x^2 + 24x - 9$;

b) $g(x) = 3x^2 - 2x + 2$;

d) $k(x) = 2x^2 - 6x + 1$.

6.22.:
a) $3x^2 - 36x + 108 > 0$;

c) $x^4 - 3x^2 + 2 \le 0$;

b) $-x^2 + 2x - 2 \ge 0$;

d) $\frac{1}{x^2 - x + 1} \le \frac{1}{2x^2 + x + 2}$.

6.23. Find the values of the parameter $m$ of the quadratic equation
$$
x^2 - 2(m-1)x + 4m^2 - m = 0
$$

- a) có hai nghiệm phân biệt;
- b) có hai nghiệm trái dấu.
6.24. Find the values of the parameter $m$ of the quadratic equation
a) $-x^2 + (m+1)x - 2m + 1 \le 0, \forall x \in \mathbb{R}$;

b) $x^2 - (2m+1)x + m + 2 > 0, \forall x \in \mathbb{R}$.

6.25. One company uses a product that is not stable in water. When the order of the price of the product is $x$ (in hundreds of thousands of RSD), the revenue $R$ (in RSD) will be $R(x) = -560x^2 + 50000x$.
a) The model of the revenue $R$ is, then the price $x$ is not stable in water because $R(x) = 0$ (it will not be sold).
b) With the price $x$ of the product, the revenue $R$ is not stable in water because $R(x) > 0$ (it will be sold).
6.26. One vehicle is driven at a speed of 500 m/s, with the angle of the road $\alpha$ of 45°. It is known that the speed of the vehicle is constant. The formula for the motion of the vehicle is:
$$
y = \frac{-g}{2v_0^2 \cos^2 \alpha} x^2 + x \tan \alpha,
$$

where $x$ is the distance (in meters) the vehicle has traveled, $v_0$ is the initial speed (in m/s), $\alpha$ is the angle of the road (in degrees), and $g = 9.8 \text{ m/s}^2$ is the acceleration due to gravity.
a) Write the motion formula of the vehicle.
---
*18*

b) Để viên đạn bay qua một ngọn núi cao 4 000 mét thì khẩu pháo phải đặt cách chân núi một khoảng cách bao xa?
6.27. Cho $a, b, c$ là độ dài ba cạnh của một tam giác. Chứng minh rằng:
$$
b^2x^2 - (b^2 + c^2 - a^2)x + c^2 > 0, \forall x \in \mathbb{R}.
$$

## BÀI 18

## PHƯƠNG TRÌNH QUY VỀ PHƯƠNG TRÌNH BẬC HAI

## A – Kiến thức cần nhớ

1. Để giải phương trình $\sqrt{ax^2 + bx + c} = \sqrt{dx^2 + ex + f}$, bình phương hai vế sau đó thu gọn ta được phương trình
$$
(a - d)x^2 + (b - e)x + (c - f) = 0. \quad (1)
$$

Giải phương trình (1) được các nghiệm, sau đó thay vào phương trình ban đâu để thử lại xem nghiệm nào thoả mãn và kết luận.
Chú ý rằng nếu $x_0$ là một nghiệm của phương trình (1) thì khi thử lại ta chỉ cần kiểm tra xem, nếu $ax_0^2 + bx_0 + c \ge 0$ thì $x_0$ sẽ là nghiệm của phương trình đã cho.
2. Để giải phương trình $\sqrt{ax^2 + bx + c} = dx + e$, bình phương hai vế sau đó thu gọn ta được phương trình
$$
(a - d^2)x^2 + (b - 2de)x + (c - e^2) = 0. \quad (2)
$$

Giải phương trình (2) được các nghiệm, sau đó thay vào phương trình ban đâu để thử lại xem nghiệm nào thoả mãn và kết luận.
Chú ý rằng nếu $x_0$ là một nghiệm của phương trình (2) thì khi thử lại ta chỉ cần kiểm tra xem, nếu $dx_0 + e \ge 0$ thì $x_0$ sẽ là nghiệm của phương trình đã cho.
## B – Ví dụ

Ví dụ 1.
$$
a) \sqrt{2x^2 + 7x + 1} = \sqrt{3x^2 + 4x - 9}; \quad (3)
$$

$$
b) \sqrt{5x^2 - 5x} = 2x - 1. \quad (4)
$$

---
*19*

## Giải

a) Bình phương hai vế của (3) và thu gọn ta được $x^2 - 3x - 10 = 0$. Từ đó $x = -2$ và $x = 5$.
- Thay $x = -2$ vào phương trình đã cho:
$$
\sqrt{2(-2)^2 + 7(-2) + 1} = \sqrt{3(-2)^2 + 4(-2) - 9} \text{ hay } \sqrt{-5} = \sqrt{-5}, \text{ vô lí.}
$$

- Thay $x = 5$ vào phương trình đã cho: $\sqrt{2 \cdot 5^2 + 7 \cdot 5 + 1} = \sqrt{3 \cdot 5^2 + 4 \cdot 5 - 9}$ hay $\sqrt{86} = \sqrt{86}$, thoả mãn.
Vậy phương trình (3) có nghiệm duy nhất $x = 5$.
b) Bình phương hai vế của (4) và thu gọn ta được $x^2 - x - 1 = 0$. Từ đó
$$
x = \frac{1-\sqrt{5}}{2} \text{ và } x = \frac{1+\sqrt{5}}{2}.
$$

- Thay $x = \frac{1-\sqrt{5}}{2}$ vào vế phải của phương trình (4) ta được:
$$
2 \cdot \frac{1-\sqrt{5}}{2} - 1 = -\sqrt{5} < 0.
$$

- Thay $x = \frac{1+\sqrt{5}}{2}$ vào vế phải của phương trình (4) ta được:
$$
2 \cdot \frac{1+\sqrt{5}}{2} - 1 = \sqrt{5} > 0.
$$

Vậy phương trình (4) có nghiệm duy nhất $x = \frac{1+\sqrt{5}}{2}$.
Ví dụ 2. Tìm điều kiện của tham số $m$ để phương trình sau có nghiệm:
$$
\sqrt{x^2 + x + 1} = \sqrt{2x^2 + mx + m + 1}. \quad (5)
$$

## Giải

Bình phương hai vế của phương trình (5) và thu gọn ta được
$$
x^2 + (m-1)x + m = 0. (*)
$$

Nhận thấy rằng tam thức bậc hai $x^2 + x + 1$ có $a = 1 > 0$ và $\Delta = -3 < 0$. Suy ra $x^2 + x + 1 > 0$ với mọi $x$. Như vậy nếu phương trình (*) có nghiệm $x_0$ thì khi thử lại ta thấy $x_0^2 + x_0 + 1 > 0$, tức là $x_0$ thoả mãn phương trình (5).
---
*20*

Vậy phương trình (5) có nghiệm khi và chỉ khi phương trình (*) có nghiệm. Điều này tương đương với $\Delta = (m-1)^2 - 4m \ge 0$ hay $m^2 - 6m + 1 \ge 0$. Từ đó ta được $m \le 3 - 2\sqrt{2}$ hoặc $m \ge 3 + 2\sqrt{2}$.
## C – Bass tập

6.28.
a) $\sqrt{-x^2 + 77x - 212} = \sqrt{x^2 + x - 2}$;

b) $\sqrt{x^2 + 25x - 26} = \sqrt{x - x^2}$;

c) $\sqrt{4x^2 + 8x - 37} = \sqrt{-x^2 - 2x + 3}$.

6.29.
a) $\sqrt{2x^2 - 13x + 16} = 6 - x$;

b) $\sqrt{3x^2 - 33x + 55} = x - 5$;

c) $\sqrt{-x^2 + 3x + 1} = x - 4$.

6.30.
a) $\sqrt{2x - 3} = x - 3$;

b) $(x - 3)\sqrt{x^2 + 4} = x^2 - 9$.

6.31.
$$
\sqrt{2x^2 + x + 1} = \sqrt{x^2 + mx + m - 1}.
$$

6.32. 66cm66cm$\pi = 3,14$
---
*21*

BÀI TẬP CUỐI CHƯƠNG VI
## A – Trắc nghiệm

- 6.33. Thu nhập bình quân theo đâu người (GDP) của Việt Nam (tính theo USD) trong vòng 10 năm, từ năm 2009 đến năm 2018 được cho bởi bảng sau (dựa theo số liệu của Tổng cực Thống kê):
<table><tr><td>Năm</td><td>2009</td><td>2010</td><td>2011</td><td>2012</td><td>2013</td><td>2014</td><td>2015</td><td>2016</td><td>2017</td><td>2018</td></tr><tr><td>GDP</td><td>1 055</td><td>1 273</td><td>1 517</td><td>1 749</td><td>1 908</td><td>2 052</td><td>2 109</td><td>2 215</td><td>2 385</td><td>2 587</td></tr></table>
Bảng này xác định một hàm số chỉ sự phụ thuộc của GDP (kí hiệu là $y$) vào thời gian $x$ (tính bằng năm). Khẳng định nào dưới đây là sai?
- A. Giá trị của hàm số tại $x = 2\ 018$ là $2\ 587$.
- B. Tập xác định của hàm số có 10 phần tử.
- C. Tập giá trị của hàm số có 10 phần tử.
- D. Giá trị của hàm số tại $x = 2\ 587$ là $2\ 018$.
- 6.34. Các đường dưới đây, đường nào không là đồ thị của hàm số?
- A.
- B.
- C.
- D.
- 6.35. Tập xác định của hàm số $y = \sqrt{x}$ là
- A. $\mathbb{R} \setminus \{0\}$.
- B. $\mathbb{R}$.
- C. $[0; +\infty)$.
- D. $(0; +\infty)$.
---
*22*

6.36. Hàm số $y = \frac{1}{x}$ có
- A. Tập xác định là $\mathbb{R} \setminus \{0\}$ và tập giá trị là $\mathbb{R}$.
- B. Tập xác định và tập giá trị cùng là $\mathbb{R} \setminus \{0\}$.
- C. Tập xác định là $\mathbb{R}$ và tập giá trị là $\mathbb{R} \setminus \{0\}$.
- D. Tập xác định và tập giá trị cùng là $\mathbb{R}$.
6.37. Với những giá trị nào của $m$ thì hàm số $f(x) = (m+1)x + 2$ đồng biến trên $\mathbb{R}$?
- A. $m > -1$.
- B. $m = 1$.
- C. $m < 0$.
- D. $m = 0$.
6.38. Đồ thị trong hình vẽ dưới đây là của hàm số nào?
- A. $y = \left|\frac{1}{2}x\right|$.
- B. $y = |3 - x|$.
- C. $y = |x|$.
- D. $y = |2x|$.
6.39. Trục đối xứng của parabol $(P): y = 2x^2 + 6x + 3$ là
- A. $y = -3$.
- B. $y = -\frac{3}{2}$.
- C. $x = -3$.
- D. $x = -\frac{3}{2}$.
6.40. Parabol $y = -4x - 2x^2$ có định là
- A. $I(-1; 1)$.
- B. $I(-1; 2)$.
- C. $I(1; 1)$.
- D. $I(2; 0)$.
6.41. Cho hàm số $y = x^2 - 2x + 3$. Mệnh đề nào dưới đây đúng?
- A. Hàm số đồng biến trên $(-\infty; 2)$.
- B. Hàm số nghịch biến trên $(-\infty; 2)$.
- C. Hàm số đồng biến trên $(-\infty; 1)$.
- D. Hàm số nghịch biến trên $(-\infty; 1)$.
---
*23*

6.42. Đường parabol trong hình dưới đây là đồ thị của hàm số nào?
- A. $y = x^2 + 2x - 3$.
- B. $y = -x^2 - 2x + 3$.
- C. $y = -x^2 + 2x - 3$.
- D. $y = x^2 - 2x - 3$.
6.43. Cho hàm số bậc hai $y = ax^2 + bx + c$ có đồ thị là đường parabol dưới đây. Khẳng định nào dưới đây là đúng?
- A. $a < 0, b < 0, c < 0$.
- B. $a < 0, b < 0, c > 0$.
- C. $a < 0, b > 0, c < 0$.
- D. $a < 0, b > 0, c > 0$.
6.44. Điều kiện cần và đủ của tham số $m$ để parabol ($P$): $y = x^2 - 2x + m - 1$ cắt trục Ox tại hai điểm phân biệt nằm về hai phía của trục tung là
- A. $m < 1$.
- B. $m < 2$.
- C. $m > 2$.
- D. $m > 1$.
6.45. Bảng xét dấu dưới đây là của tam thức bậc hai nào?
<table><tr><td>$x$</td><td>$-\infty$</td><td>$-2$</td><td>$3$</td><td>$+\infty$</td></tr><tr><td>$f(x)$</td><td>$-$</td><td>$0$</td><td>$+$</td><td>$0$</td><td>$-$</td></tr></table>
- A. $f(x) = -x^2 + x + 6$.
- B. $f(x) = x^2 - x - 6$.
- C. $f(x) = -x^2 + 5x - 6$.
- D. $f(x) = x^2 - 5x + 6$.
6.46. Bảng xét dấu nào sau đây là bảng xét dấu của tam thức $f(x) = x^2 + 12x + 36$?
---
*24*

<table><tr><td>A.</td><td>x</td><td>-∞</td><td>-6</td><td>+∞</td></tr><tr><td></td><td>f(x)</td><td>+</td><td>0</td><td>-</td></tr></table>
<table><tr><td>B.</td><td>x</td><td>-∞</td><td>-6</td><td>+∞</td></tr><tr><td></td><td>f(x)</td><td>+</td><td>0</td><td>+</td></tr></table>
<table><tr><td>C.</td><td>x</td><td>-∞</td><td>-6</td><td>+∞</td></tr><tr><td></td><td>f(x)</td><td>-</td><td>0</td><td>-</td></tr></table>
<table><tr><td>D.</td><td>x</td><td>-∞</td><td>-6</td><td>+∞</td></tr><tr><td></td><td>f(x)</td><td>-</td><td>0</td><td>+</td></tr></table>
- 6.47. Tập nghiệm của bất phương trình $x^2 - 4x + 3 < 0$ là
- A. (1; 3).
- B. $(-\infty; 1) \cup [3; +\infty)$.
- C. [1; 3].
- D. $(-\infty; 1] \cup [4; +\infty)$.
- 6.48. Các giá trị của tham số $m$ làm cho biểu thức $f(x) = x^2 + 4x + m - 5$ luôn dương là
- A. $m \ge 9$.
- B. $m > 9$.
- C. Không có $m$.
- D. $m < 9$.
- 6.49. Phương trình $(m+2)x^2 - 3x + 2m - 3 = 0$ có hai nghiệm trái dấu khi và chỉ khi
- A. $m < -2$ hoặc $m > \frac{3}{2}$.
- B. $m > \frac{3}{2}$.
- C. $-2 < m < \frac{3}{2}$.
- D. $m < 2$.
- 6.50. Bất phương trình $mx^2 - (2m-1)x + m + 1 < 0$ vô nghiệm khi và chỉ khi
- A. $m \le \frac{1}{8}$.
- B. $m > \frac{1}{8}$.
- C. $m < \frac{1}{8}$.
- D. $m \ge \frac{1}{8}$.
- 6.51. Số nghiệm của phương trình $\sqrt{x^2 + 4x - 2} = x - 3$ là
- A. 0.
- B. 1.
- C. 2.
- D. 3.
- 6.52. Tập nghiệm của phương trình $\sqrt{2x^2 - 9x - 9} = 3 - x$ là
- A. $S = \{6\}$.
- B. $S = \emptyset$.
- C. $S = \{-3\}$.
- D. $S = \{-3; 6\}$.
- 6.53. Tập nghiệm của phương trình $\sqrt{2x^2 - 5x + 1} = \sqrt{x^2 + 2x - 9}$ là
- A. $S = \{2\}$.
- B. $S = \{5\}$.
- C. $S = \emptyset$.
- D. $S = \{2; 5\}$.
## B – Tự luận

- 6.54. Tim tập xác định của các hàm số sau:
a) $y = \sqrt{-x^2 + 3x - 2}$;

b) $y = \frac{x - 1}{\sqrt{x^2 - 1}}$.

---
*25*

$$
6.55. \text{Cho hàm số } y = \begin{cases} 2x+3 & \text{khi } -2 \le x < -1 \\ \frac{1}{2}x + \frac{3}{2} & \text{khi } -1 \le x < 1 \\ -\frac{1}{2}x + \frac{9}{2} & \text{khi } 1 \le x \le 3. \end{cases}
$$

- a) Tìm tập xác định của hàm số.
- b) Vẽ đồ thị hàm số.
- c) Từ đồ thị vẽ ở ý b) hãy chỉ ra các khoảng đồng biến, khoảng nghịch biến của hàm số.
- d) Tìm tập giá trị của hàm số.
6.56. Với mỗi hàm số dưới đây, hãy vẽ đồ thị, tìm tập xác định, tập giá trị, khoảng đồng biến và khoảng nghịch biến của chúng.
$$
\text{a) } y = |x - 1| + |x + 1|; \quad \text{b) } y = \begin{cases} x + 1 & \text{khi } x < -1 \\ x^2 - 1 & \text{khi } x \ge -1. \end{cases}
$$

6.57. Dựa vào đồ thị của hàm số $y = ax^2 + bx + c$, hãy xác định dấu của các hệ số $a, b, c$ trong mỗi trường hợp dưới đây.
> *a)*

> *b)*

> *c)*

> *d)*

6.58. Trong mỗi trường hợp dưới đây, hãy vẽ đồ thị của các hàm số trên cùng một mặt phẳng toạ độ rồi xác định toạ độ giao điểm của chúng:
$$
\text{a) } y = -x + 3 \text{ và } y = -x^2 - 4x + 1.
$$

$$
\text{b) } y = 2x - 5 \text{ và } y = x^2 - 4x - 1.
$$

6.59. Vẽ đồ thị mỗi hàm số sau, từ đó suy ra tập nghiệm của bất phương trình tương ứng
$$
\text{a) } y = x^2 - 3x + 2 \text{ và bất phương trình: } x^2 - 3x + 2 \ge 0;
$$

$$
\text{b) } y = x^2 - x - 6 \text{ và bất phương trình: } x^2 - x - 6 < 0.
$$

6.60. Tìm các giá trị của tham số $m$ để:
$$
\text{a) Hàm số } y = \frac{1}{\sqrt{mx^2 - 2mx + 5}} \text{ có tập xác định } \mathbb{R};
$$

$$
\text{b) Tam thức bậc hai } y = -x^2 + mx - 1 \text{ có dấu không phụ thuộc vào } x;
$$

$$
\text{c) Hàm số } y = \sqrt{-2x^2 + mx - m - 6} \text{ có tập xác định chỉ gồm một phần tử.}
$$

---
*26*

