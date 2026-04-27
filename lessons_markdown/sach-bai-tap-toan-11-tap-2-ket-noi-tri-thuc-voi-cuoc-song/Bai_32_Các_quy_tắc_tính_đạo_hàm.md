# Bai 32 Các quy tắc tính đạo hàm

================================================================================

$$
\text{Ta có: } -\frac{8}{x_0^2} = -2 \Leftrightarrow x_0^2 = 4 \Leftrightarrow \begin{cases} x_0 = 2 \\ x_0 = -2 \end{cases}
$$

Với $x_0 = 2$, phương trình tiếp tuyến là: $y - 4 = -2(x - 2)$, hay $y = -2x + 8$ (loại, do tiếp tuyến trùng với đường thẳng đã cho).
Với $x_0 = -2$, phương trình tiếp tuyến là:
$$
y - (-4) = -2(x - (-2)), \text{ hay } y = -2x - 8.
$$

Vậy $y = -2x - 8$ là tiếp tuyến cần tìm.
Chú ý. Đối với bài toán viết phương trình tiếp tuyến của đồ thị hàm số song song với đường thẳng cho trước, ta cần kiểm tra lại kết quả và loại trường hợp hai đường thẳng trùng nhau do điều kiện hệ số góc bằng nhau chỉ là điều kiện cần.
## C - Bioset

- 9.1. Tính (bằng định nghĩa) đạo hàm của hàm số $y = 2x^2 + 3x - 1$ tại điểm $x_0 = 1$.
- 9.2. Cho hàm số $f(x) = x(2x - 1)^2$. Tính $f'(0)$ và $f'(1)$.
- 9.3. Cho hàm số $f(x) = \begin{cases} (x-1)^2 & \text{nếu } x \ge 0 \\ 1-2x & \text{nếu } x < 0 \end{cases}$. Tính $f'(0)$.
- 9.4. Tính đạo hàm của hàm số:
- a) $y = ax^2$ (a là hằng số) tại điểm $x_0$ bất kì.
- b) $y = \frac{1}{x-1}$ tại điểm $x_0$ bất kì, $x_0 \neq 1$.
- 9.5. Tìm toạ độ điểm $M$ trên đồ thị hàm số $y = x^3 + 1$, biết hệ số góc của tiếp tuyến của đồ thị hàm số tại $M$ bằng 3.
- 9.6. Viết phương trình tiếp tuyến của đồ thị hàm số $y = -3x^2$, biết tiếp tuyến đó song song với đường thẳng có phương trình $y = 6x + 5$.
- 9.7. Vị trí của một vật chuyển động thẳng được cho bởi phương trình $s = t^3 - 4t^2 + 4t$, trong đó $t$ tính bằng giây và $s$ tính bằng mét. Tính vận tốc của vật tại các thời điểm $t = 3$ giây và $t = 5$ giây.
---
*57*

BÀI 32
## CÁC QUY TẮC TÍNH ĐẠO HÀM

## A - Kiến thức cần nhớ

## 1. Phép toán

$$
(u + v)' = u' + v';
$$

$$
(ku)' = k u' \ (k \text{ là hằng số});
$$

$$
(u - v)' = u' - v';
$$

$$
\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2} \ (v \neq 0);
$$

$$
(uv)' = u'v + uv';
$$

$$
\left(\frac{1}{v}\right)' = -\frac{v'}{v^2} \ (v \neq 0).
$$

## 2. Đạo hàm của hàm số hợp

Nếu hàm số $u = g(x)$ có đạo hàm $u'_x$ tại $x$ và hàm số $y = f(u)$ có đạo hàm $y'_u$ tại $u$ thì hàm số hợp $y = f(g(x))$ có đạo hàm $y'_x$ tại $x$ và ta có $y'_x = y'_u \cdot u'_x$.
## 3. Công thức đạo hàm

$$
(x^n)' = nx^{n-1} \ (n \in \mathbb{N});
$$

$$
(x^{\alpha})' = \alpha x^{\alpha-1} \ (\text{nếu } x^{\alpha-1} \text{ có nghĩa});
$$

$$
(\sqrt{x})' = \frac{1}{2\sqrt{x}}, \ x > 0;
$$

$$
(\sin x)' = \cos x;
$$

$$
(\cos x)' = -\sin x;
$$

$$
(a^x)' = a^x \ln a;
$$

$$
(\tan x)' = \frac{1}{\cos^2 x}, \ x \neq \frac{\pi}{2} + k\pi;
$$

$$
(\ln|x|)' = \frac{1}{x}, \ x \neq 0;
$$

$$
(\cot x)' = -\frac{1}{\sin^2 x}, \ x \neq k\pi;
$$

$$
(\log_a x)' = \frac{1}{x \ln a}, \ x > 0 \ (0 < a \neq 1);
$$

$$
(e^x)' = e^x.
$$

## B - Ví dụ

Ví dụ 1. Tính đạo hàm của các hàm số sau:
$$
\text{a) } y = (\sqrt{x} + 2)(x^2 + 1);
$$

$$
\text{b) } y = \frac{x - 1}{x^2 + 1}.
$$

---
*58*

## Giải

a) Áp dụng các công thức và phép toán đạo hàm, ta có:
$$
\begin{aligned} y' &= (\sqrt{x} + 2)' (x^2 + 1) + (\sqrt{x} + 2)(x^2 + 1)' = \frac{1}{2\sqrt{x}} (x^2 + 1) + (\sqrt{x} + 2) 2x \\ &= \frac{x^2 + 1}{2\sqrt{x}} + 2x(\sqrt{x} + 2). \end{aligned}
$$

b) Ta có:
$$
y' = \frac{(x - 1)'(x^2 + 1) - (x - 1)(x^2 + 1)'}{(x^2 + 1)^2} = \frac{(x^2 + 1) - (x - 1)2x}{(x^2 + 1)^2} = \frac{-x^2 + 2x + 1}{(x^2 + 1)^2}.
$$

Ví dụ 2. Tính đạo hàm của hàm số $y = \sin^2\left(x + \frac{\pi}{4}\right)$.
## Giải

$$
\begin{aligned} \text{Ta có: } y' &= 2\sin\left(x + \frac{\pi}{4}\right)\left(\sin\left(x + \frac{\pi}{4}\right)\right)' = 2\sin\left(x + \frac{\pi}{4}\right)\cos\left(x + \frac{\pi}{4}\right)\left(x + \frac{\pi}{4}\right)' \\ &= 2\sin\left(x + \frac{\pi}{4}\right)\cos\left(x + \frac{\pi}{4}\right) = \sin\left(2x + \frac{\pi}{2}\right) = \cos 2x. \end{aligned}
$$

Ví dụ 3. Tính đạo hàm của hàm số $y = x^2 e^{-2x}$ và tìm $x$ để $y' = 0$.
## Giải

$$
\begin{aligned} \text{Ta có: } y' &= (x^2)' e^{-2x} + x^2 (e^{-2x})' = 2xe^{-2x} + x^2 e^{-2x} (-2x)' \\ &= 2xe^{-2x} - 2x^2 e^{-2x} = 2(x - x^2)e^{-2x}. \end{aligned}
$$

$$
\text{Do } e^{-2x} > 0 \text{ nên } y' = 0 \Leftrightarrow x - x^2 = 0 \Leftrightarrow \begin{bmatrix} x = 0 \\ x = 1 \end{bmatrix}.
$$

Ví dụ 4. Cho hàm số $f(x) = x + \tan\left(x + \frac{\pi}{4}\right)$ và $g(x) = x \ln|2 - x|$. Tính $\frac{f'(0)}{g'(0)}$.
## Giải

$$
\text{Ta có: } f'(x) = 1 + \frac{\left(x + \frac{\pi}{4}\right)'}{\cos^2\left(x + \frac{\pi}{4}\right)} = 1 + \frac{1}{\cos^2\left(x + \frac{\pi}{4}\right)};
$$

$$
g'(x) = \ln|2 - x| + x \frac{(2 - x)'}{2 - x} = \ln|2 - x| - \frac{x}{2 - x}.
$$

---
*59*

