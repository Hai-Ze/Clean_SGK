# Bai 02 Giá trị lớn nhất và giá trị nhỏ nhất của hàm số

================================================================================

BÀI TẬP
1.1. Tim các khoảng đồng biến, khoảng nghịch biến của các hàm số có đồ thị như sau:
a) Đồ thị hàm số $y = x^3 - \frac{3}{2}x^2$ (H.1.11);

b) Đồ thị hàm số $y = \sqrt[3]{(x^2 - 4)^2}$ (H.1.12).

> *Hình 1.11*

> *Hình 1.12*

1.2. Xét sự đồng biến, nghịch biến của các hàm số sau:
a) $y = \frac{1}{3}x^3 - 2x^2 + 3x + 1$;

b) $y = -x^3 + 2x^2 - 5x + 3$.

1.3. Tim các khoảng đơn điệu của các hàm số sau:
a) $y = \frac{2x-1}{x+2}$;

b) $y = \frac{x^2 + x + 4}{x-3}$.

1.4. Xét chiều biến thiên của các hàm số sau:
a) $y = \sqrt{4 - x^2}$;

b) $y = \frac{x}{x^2 + 1}$.

1.5. Giả sử số dân của một thị trấn sau $t$ năm kể từ năm 2000 được mô tả bởi hàm số
$$
N(t) = \frac{25t + 10}{t + 5}, t \ge 0,
$$

trong đó $N(t)$ được tính bằng nghìn người.
a) Tính số dân của thị trấn đó vào các năm 2000 và 2015.
b) Tính đạo hàm $N'(t)$ và $\lim_{t \to +\infty} N(t)$. Từ đó, giải thích tại sao số dân của thị trấn đó luôn tăng nhưng sẽ không vượt quá một ngưỡng nào đó.
---
*13*

1.6. Đồ thị của đạo hàm bậc nhất $y = f'(x)$ của hàm số $f(x)$ được cho trong Hình 1.13.
- a) Hàm số $f(x)$ đồng biến trên những khoảng nào? thích.
- b) tại giá trị nào của $x$ thì $f(x)$ có cực đại hoặc cực tiểu? thích.
> *Hình 1.13*

1.7. tìm cực trị của các hàm số sau:
a) $y = 2x^3 - 9x^2 + 12x - 5$;

b) $y = x^4 - 4x^2 + 2$;

c) $y = \frac{x^2 - 2x + 3}{x - 1}$;

d) $y = \sqrt{4x - 2x^2}$.

1.8. Cho hàm số $y = f(x) = |x|$.
- a) Tính các giới hạn $\lim_{x \to 0^+} \frac{f(x) - f(0)}{x - 0}$ và $\lim_{x \to 0^-} \frac{f(x) - f(0)}{x - 0}$.
Từ đó suy ra hàm số không có đạo hàm tại $x = 0$.
- b) sử dụng định nghĩa, chứng minh hàm số có cực tiểu tại $x = 0$ (xem Hình 1.4).
1.9. Giả sử doanh số (tính bằng số sản phẩm) của một sản phẩm mới (trong vòng một số năm nhất định) tuân theo quy luật logistic được mô hình hoá bằng hàm số
$$
f(t) = \frac{5\,000}{1 + 5e^{-t}}, t \ge 0,
$$

trong đó thời gian $t$ được tính bằng năm, kể từ khi phát hành sản phẩm mới. Khi đó, đạo hàm $f'(t)$ sẽ biểu thị tốc độ bán hàng. Hỏi sau khi phát hành bao nhiêu năm thì tốc độ bán hàng là lớn nhất?
---
*14*

Bài 2
GIÁ TRỊ LỚN NHẤT VÀ GIÁ TRỊ NHỎ NHẤT CỦA HÀM SỐ
## THUẬT NGỮ

- Giá trị lớn nhất
- Giá trị nhỏ nhất
## KIẾN THỨC, KĨ NĂNG

- NHận biết giá trị lớn nhất, giá trị nhỏ nhất của hàm số trên một tập xác định cho trước.
- Xác định giá trị lớn nhất, giá trị nhỏ nhất của hàm số bằng đạo hàm trong những trường hợp đơn giản.
Từ một tấm bìa carton hình vuông có độ dài cạnh bằng 60 cm, người ta cắt bốn hình vuông bằng nhau ở bốn góc rồi gập thành một chiếc có dạng hình chữ nhật không có nắp (H.1.14). Tính cạnh của các hình vuông bị cắt sao cho thể tích củacollective là lớn nhất.
> *Hình 1.14*

## 1. ĐỊNH NGHĨA

## H01. NHận biết khái niệm giá trị lớn nhất, giá trị nhỏ nhất của hàm số

Cho hàm số $y = f(x) = x^2 - 2x$ với $x \in [0; 3]$, có đồ thị như Hình 1.15.
- a) Giá trị lớn nhất $M$ của hàm số trên đoạn $[0; 3]$ là bao nhiêu? Tìm $x_0$ sao cho $f(x_0) = M$.
- b) Giá trị nhỏ nhất $m$ của hàm số trên đoạn $[0; 3]$ là bao nhiêu? Tìm $x_0$ sao cho $f(x_0) = m$.
> *Hình 1.15*

Cho hàm số $y = f(x)$ xác định trên tập $D$.
- Số $M$ được gọi là giá trị lớn nhất của hàm số $y = f(x)$ trên tập $D$ nếu $f(x) \le M$ với mọi $x \in D$ và tồn tại $x_0 \in D$ sao cho $f(x_0) = M$.
Kí hiệu $M = \max_{x \in D} f(x)$ hoặc $M = \max_D f(x)$.
- Số $m$ được gọi là giá trị nhỏ nhất của hàm số $y = f(x)$ trên tập $D$ nếu $f(x) \ge m$ với mọi $x \in D$ và tồn tại $x_0 \in D$ sao cho $f(x_0) = m$.
Kí hiệu $m = \min_{x \in D} f(x)$ hoặc $m = \min_D f(x)$.
---
*15*

## Chú ý

- * Ta quy ước rằng khi nói giá trị lớn nhất và giá trị nhỏ nhất của hàm số $f(x)$ (mà không nói “trên tập $D$”) thì ta hiểu đó là giá trị lớn nhất hay giá trị nhỏ nhất của $f(x)$ trên tập xác định của hàm số.
- * Để tìm giá trị lớn nhất và giá trị nhỏ nhất của hàm số trên tập $D$, ta thường lập bảng biến thiên của hàm số trên tập $D$ để kết luận.
Ví dụ 1. Tìm giá trị lớn nhất và giá trị nhỏ nhất của hàm số $y = f(x) = \sqrt{1-x^2}$.
###

Tập xác định của hàm số là $[-1; 1]$.
Cách 1. Sử dụng định nghĩa.
Ta có:
- * $f(x) = \sqrt{1-x^2} \ge 0$; dấu bằng xảy ra khi $1-x^2 = 0$, tức là khi $x = -1$ hoặc $x = 1$. Do đó $\min_{[-1; 1]} f(x) = f(-1) = f(1) = 0$.
- * $f(x) = \sqrt{1-x^2} \le 1$; dấu bằng xảy ra khi $1-x^2 = 1$, tức là khi $x = 0$. Do đó $\max_{[-1; 1]} f(x) = f(0) = 1$.
Cách 2. Sử dụng bảng biến thiên.
Với $x \in (-1; 1)$, ta có: $y' = \frac{(1-x^2)'}{2\sqrt{1-x^2}} = -\frac{x}{\sqrt{1-x^2}}$; $y' = 0 \Leftrightarrow x = 0$.
Lập bảng biến thiên của hàm số trên đoạn $[-1; 1]$:
Từ bảng biến thiên, ta được: $\min_{[-1; 1]} f(x) = f(-1) = f(1) = 0$; $\max_{[-1; 1]} f(x) = f(0) = 1$.
Chú ý. Trong thực hành, ta cũng dùng các kí hiệu $\min_D y$, $\max_D y$ để chỉ giá trị nhỏ nhất, giá trị lớn nhất (nếu có) của hàm số $y = f(x)$ trên tập $D$. Do đó, trong Ví dụ 1 ta có thể viết:
$$
\min_{[-1; 1]} y = y(-1) = y(1) = 0; \max_{[-1; 1]} y = y(0) = 1.
$$

Ví dụ 2. Tìm giá trị lớn nhất và giá trị nhỏ nhất (nếu có) của hàm số $y = x - 2 + \frac{1}{x}$ trên khoảng $(0; +\infty)$.
###

Ta có: $y' = 1 - \frac{1}{x^2}$; $y' = 0 \Leftrightarrow x = 1$ (vì $x > 0$).
Tính các giới hạn:
$$
\lim_{x \to 0^+} y = \lim_{x \to 0^+} \left( x - 2 + \frac{1}{x} \right) = +\infty; \quad \lim_{x \to +\infty} y = \lim_{x \to +\infty} \left( x - 2 + \frac{1}{x} \right) = +\infty.
$$

---
*16*

Lập bảng biến thiên của hàm số trên khoảng $(0; +\infty)$:
<table><tr><td>$x$</td><td>0</td><td>1</td><td>$+\infty$</td></tr><tr><td>$y'$</td><td>-</td><td>0</td><td>+</td></tr><tr><td>$y$</td><td>$+\infty$</td><td>0</td><td>$+\infty$</td></tr></table>
Từ bảng biến thiên, ta được: $\min_{(0; +\infty)} y = y(1) = 0$; hàm số không có giá trị lớn nhất trên khoảng $(0; +\infty)$.
### Ví dụ 3.
####
Gọi $x$ (cm) là độ dài cạnh của các hình vuông nhỏ được cắt ở bốn góc của tấm bìa. Điều kiện: $0 < x < 30$. Khi cắt bỏ bốn hình vuông nhỏ có cạnh $x$ (cm) ở bốn góc và gập lên thì ta được một chiếc $\{x \mid 60 - 2x \le 30\}$ và chiều cao bằng $x$ (cm). thể tích của này là
$$
V(x) = (60 - 2x)^2 \cdot x = 4x^3 - 240x^2 + 3600x \ (\text{cm}^3).
$$

Ta có: $V'(x) = 12x^2 - 480x + 3600$; $V'(x) = 0 \Leftrightarrow x^2 - 40x + 300 = 0 \Leftrightarrow x = 10$ (thoả mãn điều kiện) hoặc $x = 30$ (loại).
Lập bảng biến thiên:
<table><tr><td>$x$</td><td>0</td><td>10</td><td>30</td></tr><tr><td>$V'(x)$</td><td>+</td><td>0</td><td>-</td></tr><tr><td>$V(x)$</td><td>0</td><td>16 000</td><td>0</td></tr></table>
Vậy để thể tích của $\{x \mid 60 - 2x \le 30\}$ là lớn nhất thì độ dài cạnh của các hình vuông nhỏ phải cắt là 10 cm.
### Lyên tập 1.
$$
\text{a) } y = \sqrt{2x - x^2};
$$

$$
\text{b) } y = -x + \frac{1}{x-1} \text{ trên khoảng } (1; +\infty).
$$

## 2. CÁCH TÌM GIÁ TRỊ LỚN NHẤT VÀ GIÁ TRỊ NHÓ NHẤT CỦA HÀM SỐ TRÊN MỘT ĐOẠN

### H02.
Xét hàm số $y = f(x) = x^3 - 2x^2 + 1$ trên đoạn $[-1; 2]$, với đồ thị như Hình 1.16.
a)
> *Hình 1.16*

---
*17*

