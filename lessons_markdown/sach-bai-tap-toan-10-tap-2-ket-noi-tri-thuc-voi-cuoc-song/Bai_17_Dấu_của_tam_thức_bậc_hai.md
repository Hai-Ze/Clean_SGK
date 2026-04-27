# Bai 17 Dấu của tam thức bậc hai

================================================================================

- 6.18. Một quả bóng được ném lên trên theo phương thẳng đứng từ mặt đất với vận tốc ban đâu 14,7 m/s. Khi bỏ qua sức cản của không khí, độ cao của quả bóng so với mặt đất (tính bằng mét) có thể mô tả bởi phương trình
$$
h(t) = -4,9t^2 + 14,7t.
$$

- a) Sau khi ném bao nhiêu giây thì quả bóng đạt độ cao lớn nhất?
- b) Tìm độ cao lớn nhất của quả bóng.
- c) Sau khi ném bao nhiêu giây thì quả bóng rơi chạm đất?
- 6.19. Một hòn đá được ném lên trên theo phương thẳng đứng. Khi bỏ qua sức cản không khí, chuyển động của hòn đá tuân theo phương trình sau:
$$
y = -4,9t^2 + mt + n,
$$

với $m, n$ là các hằng số. Ở đây $t = 0$ là thời điểm hòn đá được ném lên, $y(t)$ là độ cao của hòn đá tại thời điểm $t$ (giây) sau khi ném và $y = 0$ ứng với bóng chạm đất.
- a) Tìm phương trình chuyển động của hòn đá, biết rằng điểm ném cách mặt đất 1,5 m và thời gian để hòn đá đạt độ cao lớn nhất là 1,2 giây sau khi ném.
- b) Tìm độ cao của hòn đá sau 2 giây kể từ khi bắt đâu ném.
- c) Sau bao lâu kể từ khi ném, hòn đá rơi xuống mặt đất (Kết quả làm tròn đến chữ số thập phân thứ hai)?
- 6.20. Một rạp chiếu phim có sức chứa 1 000 người. Với giá vé là 40 000 đồng, trung bình sẽ có khoảng 300 người đến rạp xem phim mỗi ngày. Để tăng số lượng vé bán ra, rạp chiếu phim đã khảo sát thị trường và thấy rằng nếu giá vé cứ giảm 10 000 đồng thì sẽ có thêm 100 người đến rạp mỗi ngày.
- a) Tìm công thức của hàm số $R(x)$ mô tả doanh thu từ tiền bán vé mỗi ngày của rạp chiếu phim khi giá vé là $x$ nghìn đồng.
- b) Tìm mức giá vé để doanh thu từ tiền bán vé mỗi ngày của rạp là lớn nhất.
---
*15*

BÀI 17
## # DẤU CỦA TAM THỨC BẬC HAI

## A – Kiến thức cần nhớ

- 1. Tam thức bậc hai (đối với $x$) là biểu thức có dạng $ax^2 + bx + c$, trong đó $a, b, c$ là những số thực cho trước (với $a \neq 0$) và được gọi là các hệ số của tam thức bậc hai.
- 2. Cho tam thức bậc hai $f(x) = ax^2 + bx + c$ ($a \neq 0$).
- Nếu $\Delta < 0$ thì $f(x)$ cùng dấu với hệ số $a$ với mọi $x \in \mathbb{R}$.
- Nếu $\Delta = 0$ thì $f(x)$ cùng dấu với hệ số $a$ với mọi $x \neq -\frac{b}{2a}$ và $f\left(-\frac{b}{2a}\right) = 0$.
- Nếu $\Delta > 0$ thì tam thức $f(x)$ có hai nghiệm phân biệt $x_1$ và $x_2$ ($x_1 < x_2$). Khi đó:
$f(x)$ cùng dấu với hệ số $a$ với mọi $x \in (-\infty; x_1) \cup (x_2; +\infty)$,
$f(x)$ trái dấu với hệ số $a$ với mọi $x \in (x_1; x_2)$.
Dấu của $f(x)$ được thể hiện trong bảng dưới đây:
<table><tr><td>$x$</td><td>$-\infty$</td><td>$x_1$</td><td>$x_2$</td><td>$+\infty$</td></tr><tr><td>$f(x)$</td><td colspan="4">cùng dấu với $a$ 0 trái dấu với $a$ 0 cùng dấu với $a$</td></tr></table>
- 3. Cho tam thức bậc hai $f(x) = ax^2 + bx + c$ ($a \neq 0$). Ta có các kết quả sau:
Phương trình $ax^2 + bx + c = 0$ có nghiệm khi và chỉ khi $\Delta \ge 0$.
Phương trình $ax^2 + bx + c = 0$ có hai nghiệm trái dấu khi và chỉ khi $ac < 0$.
## B – Ví dụ

Ví dụ 1.a các bất phương trình sau:
$$
\text{a) } -2x^2 + 5x - 2 \ge 0;
$$

$$
\text{b) } \frac{1}{x^2 - x + 1} < 1.
$$

Giải
a) Tam thức bậc hai $f(x) = -2x^2 + 5x - 2$ có hệ số $a = -2 < 0$ và có hai nghiệm $x_1 = \frac{1}{2}$ và $x_2 = 2$ nên ta có bảng xét dấu
---
*16*

<table><tr><td>$x$</td><td>$-\infty$</td><td>$\frac{1}{2}$</td><td>2</td><td>$+\infty$</td></tr><tr><td>$f(x)$</td><td>$-$</td><td>0</td><td>$+$</td><td>0</td><td>$-$</td></tr></table>
Từ bảng xét dấu, ta được tập nghiệm của bất phương trình là $[\frac{1}{2};2]$.
b) Bất phương trình đã cho tương đương với $\frac{1}{x^2 - x + 1} - 1 < 0$ hay $\frac{-x^2 + x}{x^2 - x + 1} < 0$. Do mẫu thức $x^2 - x + 1$ là tam thức bậc hai có $a = 1 > 0$ và $\Delta = -3 < 0$ nên $x^2 - x + 1 > 0$ với mọi $x \in \mathbb{R}$. Vì vậy bất phương trình đã cho tương đương với $-x^2 + x < 0$. Tam thức $f(x) = -x^2 + x$ có $a = -1 < 0$ và có hai nghiệm $x_1 = 0$ và $x_2 = 1$. Lập bảng xét dấu tương tự ý a) ta được tập nghiệm của bất phương trình là $(-\infty; 0) \cup (1; +\infty)$.
**Ví dụ 2.** Tìm các giá trị của tham số $m$ để phương trình
$$
x^2 - 2(m+1)x + 3m^2 - 3 = 0 \quad (1)
$$

a) có nghiệm;
b) có hai nghiệm trái dấu.
**Giải**
Biệt thức thu gọn của tam thức $f(x) = x^2 - 2(m+1)x + 3m^2 - 3$ là
$$
\Delta' = -2m^2 + 2m + 4.
$$

a) Phương trình (1) có nghiệm khi và chỉ khi $\Delta' = -2m^2 + 2m + 4 \ge 0$, tức là $-1 \le m \le 2$.
b) Phương trình (1) có hai nghiệm trái dấu khi và chỉ khi $ac = 3m^2 - 3 < 0$, tức là $-1 < m < 1$.
**Ví dụ 3.** Tìm các giá trị của tham số $m$ để bất phương trình sau nghiệm đúng với mọi $x \in \mathbb{R}$
$$
x^2 + 2(m-2)x + 2m - 1 \ge 0. \quad (2)
$$

**Giải**
Vì hệ số $a = 1 > 0$, nên bất phương trình (2) nghiệm đúng với mọi $x \in \mathbb{R}$ khi và chỉ khi $\Delta' = (m-2)^2 - (2m-1) \le 0$. (3)
Thu gọn bất phương trình (3) ta được $m^2 - 6m + 5 \le 0$, từ đó $1 \le m \le 5$. Vì vậy bất phương trình (2) nghiệm đúng với mọi $x \in \mathbb{R}$ khi và chỉ khi $1 \le m \le 5$.
---
*17*

