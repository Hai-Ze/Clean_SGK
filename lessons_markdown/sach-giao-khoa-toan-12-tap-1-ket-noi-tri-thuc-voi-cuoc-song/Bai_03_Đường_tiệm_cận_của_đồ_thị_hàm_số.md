# Bai 03 Đường tiệm cận của đồ thị hàm số

================================================================================

- b) Tính đạo hàm $f'(x)$ và tìm các điểm $x \in (-1; 2)$ mà $f'(x) = 0$.
- c) Tính giá trị của hàm số tại hai đâu mút của đoạn $[-1; 2]$ và tại các điểm $x$ đã tìm ở câu b. So sánh số nhỏ nhất trong các giá trị này với $\min_{[-1; 2]} f(x)$, số lớn nhất trong các giá trị này với $\max_{[-1; 2]} f(x)$.
Giả sử $y = f(x)$ là hàm số liên tục trên $[a; b]$ và có đạo hàm trên $(a; b)$, có thể trừ ra tại một số hữu hạn điểm mà tại đó hàm số không có đạo hàm. Giả sử chỉ có hữu hạn điểm trong đoạn $[a; b]$ mà đạo hàm $f'(x)$ bằng 0.
Các bước tìm giá trị lớn nhất và giá trị nhỏ nhất của hàm số $f(x)$ trên đoạn $[a; b]$:
- 1. Tìm các điểm $x_1, x_2, \dots, x_n \in (a; b)$, tại đó $f'(x)$ bằng 0 hoặc không tồn tại.
- 2. Tính $f(x_1), f(x_2), \dots, f(x_n), f(a)$ và $f(b)$.
- 3. Tìm số lớn nhất $M$ và số nhỏ nhất $m$ trong các số trên. Ta có:
$$
M = \max_{[a; b]} f(x); \quad m = \min_{[a; b]} f(x).
$$

### Ví dụ 4. Tìm giá trị lớn nhất và giá trị nhỏ nhất của hàm số $y = x^4 - 4x^2 + 3$ trên đoạn $[0; 4]$.
**Giải**
Ta có: $y' = 4x^3 - 8x = 4x(x^2 - 2)$; $y' = 0 \Leftrightarrow x = 0$ hoặc $x = \sqrt{2}$ (vì $x \in [0; 4]$); $y(0) = 3$; $y(4) = 195$; $y(\sqrt{2}) = -1$.
Do đó: $\max_{[0; 4]} y = y(4) = 195$; $\min_{[0; 4]} y = y(\sqrt{2}) = -1$.
### Ví dụ 5. Tìm giá trị lớn nhất và giá trị nhỏ nhất của hàm số $y = \sin x + \cos x$ trên đoạn $[0; 2\pi]$.
**Giải**
Ta có: $y' = \cos x - \sin x$; $y' = 0 \Leftrightarrow \cos x = \sin x \Leftrightarrow x = \frac{\pi}{4}$ hoặc $x = \frac{5\pi}{4}$ (vì $x \in [0; 2\pi]$); $y(0) = 1$; $y(2\pi) = 1$; $y(\frac{\pi}{4}) = \sqrt{2}$; $y(\frac{5\pi}{4}) = -\sqrt{2}$.
Do đó: $\max_{[0; 2\pi]} y = y(\frac{\pi}{4}) = \sqrt{2}$; $\min_{[0; 2\pi]} y = y(\frac{5\pi}{4}) = -\sqrt{2}$.
### Lpolation tập 2. Tìm giá trị lớn nhất và giá trị nhỏ nhất của các hàm số sau:
$$
\text{a) } y = 2x^3 - 3x^2 + 5x + 2 \text{ trên đoạn } [0; 2];
$$

$$
\text{b) } y = (x + 1)e^{-x} \text{ trên đoạn } [-1; 1].
$$

### Vận dụng. Giả sử sự lây lan của một loại virus ở một địa phương có thể được mô hình hoá bằng hàm số $N(t) = -t^3 + 12t^2$, $0 \le t \le 12$, trong đó $N$ là số người bị nhiễm bệnh (tính bằng trăm người) và $t$ là thời gian (tuần).
- a) Hãy ước tính số người tối đa bị nhiễm bệnh ở địa phương đó.
- b) Đạo hàm $N'(t)$ biểu thị tốc độ lây lan của virus (còn gọi là tốc độ truyền bệnh). Hỏi virus sẽ lây lan nhanh nhất khi nào?
---
*18*

## BÀI TẬP

1.10. Tìm giá trị lớn nhất và giá trị nhỏ nhất (nếu có) của các hàm số sau:
a) $y = -x^2 + 4x + 3$;

b) $y = x^3 - 2x^2 + 1$ trên $[0; +\infty)$;

c) $y = \frac{x^2 - 2x + 3}{x - 1}$ trên $(1; +\infty)$;

d) $y = \sqrt{4x - 2x^2}$.

1.11. Tìm giá trị lớn nhất và giá trị nhỏ nhất (nếu có) của các hàm số sau:
a) $y = x^4 - 2x^2 + 3$;

b) $y = xe^{-x}$;

c) $y = x \ln x$;

d) $y = \sqrt{x - 1} + \sqrt{3 - x}$.

1.12. Tìm giá trị lớn nhất và giá trị nhỏ nhất của các hàm số sau:
a) $y = 2x^3 - 6x + 3$ trên đoạn $[-1; 2]$;

b) $y = x^4 - 3x^2 + 2$ trên đoạn $[0; 3]$;

c) $y = x - \sin 2x$ trên đoạn $[0; \pi]$;

d) $y = (x^2 - x)e^x$ trên đoạn $[0; 1]$.

1.13. Trong các hình chữ nhật có chu vi là 24 cm, hãy tìm hình chữ nhật có diện tích lớn nhất.
1.14. Một nhà sản xuất muốn thiết kế một chiếc có dạng hình chữ nhật không có nắp, có đáy là hình vuông và diện tích bề mặt bằng $108 \text{ cm}^2$ như Hình 1.17. Tìm các kích thước củacollective sao cho thể tích củaset là lớn nhất.
> *Hình 1.17*

1.15. Một nhà sản xuất cần làm ra những collectives có dạng hình set với dung tích $1000 \text{ cm}^3$. Bề trên và bề dưới củaset được làm bằng vật liệu có giá 1,2 nghìn đồng/$\text{cm}^2$, trong khi bề bên củaset được làm bằng vật liệu có giá 0,75 nghìn đồng/$\text{cm}^2$. Tìm các kích thước củaset để chi phí vật liệu sản xuất mỗi collectives là nhỏ nhất.
---
*19*

Bài 3
ĐƯỜNG TIỆM CẬN CỦA ĐỒ THỊ HÀM SỐ
## THUẬT NGỮ

- Tiệm cận ngang
- Tiệm cận đứng
- Tiệm cận xiên
## KIẾN THỨC, KĨ NĂNG

Nhận biết hình ảnh hình học của đường tiệm cận ngang, đường tiệm cận đứng, đường tiệm cận xiên của đồ thị hàm số.
Giả sử khối lượng còn lại của một chất phóng xạ (gam) sau $t$ ngày phân rã được cho bởi hàm số
$$
m(t) = 15e^{-0,012t}
$$

Khối lượng $m(t)$ thay đổi ra sao khi $t \to +\infty$? Điều này thể hiện trên Hình 1.18 như thế nào?
> *Hình 1.18*

## 1. ĐƯỜNG TIỆM CẬN NGANG

## HĐ1. Nhận biết đường tiệm cận ngang

Cho hàm số $y = f(x) = \frac{2x+1}{x}$ có đồ thị (C). Với $x > 0$, xét điểm $M(x; f(x))$ thuộc (C). Gọi H là hình chiếu vuông góc của M trên đường thẳng $y = 2$ (H.1.19).
- a) Tính khoảng cách $MH$.
- b) Có nhận xét gì về khoảng cách $MH$ khi $x \to +\infty$?
> *Hình 1.19*

Đường thẳng $y = y_0$ gọi là đường tiệm cận ngang (gọi tắt là tiệm cận ngang) của đồ thị hàm số $y = f(x)$ nếu
$$
\lim_{x \to +\infty} f(x) = y_0 \text{ hoặc } \lim_{x \to -\infty} f(x) = y_0.
$$

Đường thẳng $y = y_0$ là tiệm cận ngang của đồ thị (khi $x \to +\infty$).
Đường thẳng $y = y_0$ là tiệm cận ngang của đồ thị (khi $x \to -\infty$).
> *Hình 1.20*

---
*20*

Ví dụ 1. Tìm tiệm cận ngang của đồ thị hàm số $y = f(x) = \frac{3x-2}{x+1}$.
Giải
Ta có: $\lim_{x \to +\infty} f(x) = \lim_{x \to +\infty} \frac{3x-2}{x+1} = \lim_{x \to +\infty} \frac{3-\frac{2}{x}}{1+\frac{1}{x}} = 3$. Tương tự, $\lim_{x \to -\infty} f(x) = 3$.
Vậy đồ thị hàm số $f(x)$ có tiệm cận ngang là đường thẳng $y = 3$.
Ví dụ 2. Tìm các tiệm cận ngang của đồ thị hàm số $y = f(x) = \frac{\sqrt{x^2+1}}{x}$.
Giải
Ta có:
$$
\lim_{x \to +\infty} f(x) = \lim_{x \to +\infty} \frac{\sqrt{x^2+1}}{x} = \lim_{x \to +\infty} \sqrt{\frac{x^2+1}{x^2}} = \lim_{x \to +\infty} \sqrt{1+\frac{1}{x^2}} = 1;
$$

$$
\lim_{x \to -\infty} f(x) = \lim_{x \to -\infty} \frac{\sqrt{x^2+1}}{x} = \lim_{x \to -\infty} \left( -\sqrt{\frac{x^2+1}{x^2}} \right) = \lim_{x \to -\infty} \left( -\sqrt{1+\frac{1}{x^2}} \right) = -1.
$$

Vậy đồ thị hàm số $f(x)$ có hai tiệm cận ngang là $y = 1$ và $y = -1$.
Nhận xét. Đồ thị hàm số $f(x)$ như Hình 1.21.
> *Hình 1.21*

Lpolation tập 1. Tìm tiệm cận ngang của đồ thị hàm số $y = f(x) = \frac{2x-1}{x-1}$.
Vận dụng 1. Giải bài toán trong tình huống mở đầu.
## 2. ĐƯỜNG TIỆM CẬN ĐỨNG

HĐ2. NHận biết đường tiệm cận đứng
Cho hàm số $y = f(x) = \frac{x}{x-1}$ có đồ thị (C). Với $x > 1$, xét điểm $M(x; f(x))$ thuộc (C). Gọi H là hình chiếu vuông góc của $M$ trên đường thẳng $x = 1$ (H.1.22).
- a) Tính khoảng cách $MH$.
- b) Khi $M$ thay đổi trên (C) sao cho khoảng cách $MH$ dẫn đến 0, có nhận xét gì về tung độ của điểm $M$?
> *Hình 1.22*

Đường thẳng $x = x_0$ gọi là đường tiệm cận đứng (gọi tắt là tiệm cận đứng) của đồ thị hàm số $y = f(x)$ nếu ít nhất một trong các điều kiện sau được thoả mãn:
$$
\lim_{x \to x_0^+} f(x) = +\infty;
$$

$$
\lim_{x \to x_0^-} f(x) = -\infty;
$$

$$
\lim_{x \to x_0^+} f(x) = -\infty;
$$

$$
\lim_{x \to x_0^-} f(x) = +\infty.
$$

---
*21*

> *a)*

> *b)*

> *c)*

a) và c). Đường thẳng $x = x_0$ là tiệm cận đứng của đồ thị (khi $x \to x_0$).
> *d)*

b) và d). Đường thẳng $x = x_0$ là tiệm cận đứng của đồ thị (khi $x \to x_0$).
> *Hình 1.23*

- » Ví dụ 3.tiệm cận đứng của đồ thị hàm số $y = f(x) = \frac{3-x}{x+2}$.
Giải
Ta có: $\lim_{x \to -2^+} f(x) = \lim_{x \to -2^+} \frac{3-x}{x+2} = +\infty$. Tương tự, $\lim_{x \to -2^-} f(x) = -\infty$. Vì vậy đồ thị hàm số $f(x)$ có tiệm cận đứng là đường thẳng $x = -2$.
- » Ví dụ 4.tiệm cận đứng của đồ thị hàm số $y = f(x) = \frac{x^2+2}{x}$.
Giải
Ta có: $\lim_{x \to 0^+} f(x) = \lim_{x \to 0^+} \frac{x^2+2}{x} = +\infty$. Tương tự, $\lim_{x \to 0^-} f(x) = -\infty$. Vì vậy đồ thị hàm số $f(x)$ có tiệm cận đứng là đường thẳng $x = 0$.
- » Lpolation tập 2.các tiệm cận ngang và tiệm cận đứng của đồ thị hàm số $y = f(x) = \frac{2x+1}{x-4}$.
- » Vận dụng 2.Để loại bỏ $p\%$ một loài tảo độc khỏi một hồ nước, người ta ước tính chi phí bỏ ra là
$$
C(p) = \frac{45p}{100-p} \text{ (triệu đồng), với } 0 \le p < 100.
$$

Tìm tiệm cận đứng của đồ thị hàm số $C(p)$ và nêu ý nghĩa thực tiễn của đường tiệm cận này.
---
*22*

### 3. ĐƯỜNG TIỆM CẬN XIÊN

#### HĐ3. NHận biết đường tiệm cận xiên

Cho hàm số $y = f(x) = x - 1 + \frac{2}{x+1}$ có đồ thị (C) và đường thẳng $y = x - 1$ như Hình 1.24.
- a) Với $x > -1$, xét điểm $M(x; f(x))$ thuộc (C). Gọi $H$ là hình chiếu vuông góc của $M$ trên đường thẳng $y = x - 1$. Có nhận xét gì về khoảng cách $MH$ khi $x \to +\infty$?
- b) Chứng tỏ rằng $\lim_{x \to +\infty} [f(x) - (x - 1)] = 0$. Tính chất này thể hiện trên Hình 1.24 như thế nào?
> *Hình 1.24*

Đường thẳng $y = ax + b$ ($a \neq 0$) gọi là đường tiệm cận xiên (gọi tắt là tiệm cận xiên) của đồ thị hàm số $y = f(x)$ nếu
$$
\lim_{x \to +\infty} [f(x) - (ax + b)] = 0 \text{ hoặc } \lim_{x \to -\infty} [f(x) - (ax + b)] = 0.
$$

Đường thẳng $y = ax + b$ là tiệm cận xiên của đồ thị (khi $x \to +\infty$).
Đường thẳng $y = ax + b$ là tiệm cận xiên của đồ thị (khi $x \to -\infty$).
> *Hình 1.25*

#### Ví dụ 5. Cho hàm số $y = f(x) = x + \frac{1}{x+2}$. Tìm tiệm cận xiên của đồ thị hàm số $f(x)$.
**Giải**
Ta có: $\lim_{x \to +\infty} [f(x) - x] = \lim_{x \to +\infty} \frac{1}{x+2} = 0$. Tương tự $\lim_{x \to -\infty} [f(x) - x] = 0$.
Vậy đồ thị hàm số $f(x)$ có tiệm cận xiên là đường thẳng $y = x$.
$$
\lim_{x \to +\infty} \frac{1}{x} = \lim_{x \to -\infty} \frac{1}{x} = 0.
$$

---
*23*

