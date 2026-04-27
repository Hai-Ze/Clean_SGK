# Bai 03 Hàm số lượng giác

================================================================================

Chú ý. Khi tính giá trị của các biểu thức lượng giác có chứa các góc không đặc biệt, ta thường khaitrác mối quan hệ giữa các góc trong biểu thức (tổng, hiệu) để tìm mối tương quan và sử dụng các công thức lượng giác để đưa về trường hợp các góc lượng giác đặc biệt.
Ví dụ 3. Không dùng máy tính, tính giá trị của biểu thức sau
$$
A = \frac{\sin\frac{\pi}{9} + \sin\frac{5\pi}{9}}{\cos\frac{\pi}{9} + \cos\frac{5\pi}{9}}
$$

Giải
$$
A = \frac{\sin\frac{\pi}{9} + \sin\frac{5\pi}{9}}{\cos\frac{\pi}{9} + \cos\frac{5\pi}{9}} = \frac{2\sin\frac{\pi}{3}\cos\frac{2\pi}{9}}{2\cos\frac{\pi}{3}\cos\frac{2\pi}{9}} = \frac{\sin\frac{\pi}{3}}{\cos\frac{\pi}{3}} = \tan\frac{\pi}{3} = \sqrt{3}.
$$

Ví dụ 4. Biết $\sin a = \frac{1}{3}$ và $\frac{\pi}{2} < a < \pi$. Hãy tính các giá trị lượng giác của góc 2a.
Giải
$$
\text{Do } \frac{\pi}{2} < a < \pi \text{ nên } \cos a < 0. \text{ Vì vậy } \cos a = -\sqrt{1 - \sin^2 a} = -\sqrt{1 - \frac{1}{9}} = -\frac{2\sqrt{2}}{3}.
$$

$$
\text{Ta có: } \sin 2a = 2 \sin a \cos a = 2 \cdot \left(-\frac{2\sqrt{2}}{3}\right) \cdot \frac{1}{3} = -\frac{4\sqrt{2}}{9};
$$

$$
\cos 2a = \cos^2 a - \sin^2 a = \frac{8}{9} - \frac{1}{9} = \frac{7}{9};
$$

$$
\tan 2a = \frac{\sin 2a}{\cos 2a} = \frac{-4\sqrt{2}}{9} : \frac{7}{9} = -\frac{4\sqrt{2}}{7}; \quad \cot 2a = \frac{1}{\tan 2a} = -\frac{7}{4\sqrt{2}} = -\frac{7\sqrt{2}}{8}.
$$

Chú ý. Để xác định giá trị lượng giác của một góc lượng giác a có điều kiện, đâu tiên ta dựa vào điều kiện để suy ra dấu của các giá trị lượng giác, sau đó áp dụng các công thức góc nhân đối/công thức hạ bậc để tính các giá trị lượng giác của góc 2a, $\frac{a}{2}$.
## C. BÀI TẬP

1.10. Không sử dụng máy tính, tính các giá trị lượng giác của góc 105°.
1.11. Cho $\cos 2x = -\frac{4}{5}$, với $\frac{\pi}{4} < x < \frac{\pi}{2}$.
---
*10*

Tính $\sin x, \cos x, \sin\left(x + \frac{\pi}{3}\right), \cos\left(2x - \frac{\pi}{4}\right)$.
1.12. Chứng minh đăng thức sau
$$
\sin^4 a + \cos^4 a = 1 - \frac{1}{2}\sin^2 2a = \frac{3}{4} + \frac{1}{4}\cos 4a.
$$

1.13. Tính giá trị của các biểu thức sau:
$$
\text{a) } A = \sin\frac{\pi}{9} - \sin\frac{5\pi}{9} + \sin\frac{7\pi}{9};
$$

$$
\text{b) } B = \sin 6^\circ \sin 42^\circ \sin 66^\circ \sin 78^\circ.
$$

1.14. Chứng minh rằng:
$$
\text{a) } \cos a - \sin a = \sqrt{2} \cos\left(a + \frac{\pi}{4}\right);
$$

$$
\text{b) } \sin a + \sqrt{3} \cos a = 2 \sin\left(a + \frac{\pi}{3}\right).
$$

1.15. Chứng minh rằng trong mọi tam giác $ABC$ ta đều có
$$
\sin A + \sin B + \sin C = 4 \cos \frac{A}{2} \cos \frac{B}{2} \cos \frac{C}{2}.
$$

## BÀI 3

## HÀM SỐ LƯỢNG GIÁC

## A. KIẾN THỨC CẦN NHỚ

1. Hàm số chẫn, hàm số lẻ
Cho hàm số $y = f(x)$ có tập xác định $D$.
- Hàm số $y = f(x)$ là hàm số chẫn nếu với mọi $x \in D$ ta có $-x \in D$ và $f(-x) = f(x)$.
- Hàm số $y = f(x)$ là hàm số lẻ nếu với mọi $x \in D$ ta có $-x \in D$ và $f(-x) = -f(x)$.
- Đồ thị của hàm số chẫn nhận trục $Oy$ làm trục đối xứng, còn đồ thị hàm số lẻ nhận gốc toạ độ $O$ làm tâm đối xứng.
- Để vẽ đồ thị của hàm số chẫn (tương ứng, hàm số lẻ), ta chỉ cần vẽ phần đồ thị của nó ở bên phải trục $Oy$ sau đó lấy đối xứng phần đồ thị này qua trục $Oy$ (tương ứng, qua gốc toạ độ $O$) là được đồ thị trên toàn tập xác định.
2. Hàm số tuần hoàn
- Hàm số $y = f(x)$ có tập xác định $D$ gọi là hàm số tuần hoàn nếu tồn tại số $T \neq 0$ sao cho với mọi $x \in D$, ta có:
---
*11*

- $x + T \in D$ và $x - T \in D$.
- $f(x + T) = f(x)$.
Số dương $T$ nhỏ nhất thoả mãn điều kiện trên (nếu tồn tại) được gọi là chu kì của hàm số tuần hoàn đó.
- Để vẽ đồ thị của một hàm số tuần hoàn với chu kì $T$, ta chỉ cần vẽ đồ thị của hàm số này trên đoạn $[a; a+T]$, sau đó dịch chuyển dọc theo trục hoành phần đồ thị đã vẽ sang phải và sang trái các đoạn có độ dài lần lượt là $T, 2T, 3T, ...$ ta được toàn bộ đồ thị của hàm số.
- Với $a > 0$, các hàm số $y = A\sin(\omega x + \varphi)$ và $y = A\cos(\omega x + \varphi)$ tuần hoàn với chu kì $T = \frac{2\pi}{\omega}$, các hàm số $y = Atan(\omega x + \varphi)$ và $y = Acot(\omega x + \varphi)$ tuần hoàn với chu kì $T = \frac{\pi}{\omega}$.
### 3. Hàm số sin

- Hàm số sin là hàm số cho bởi công thức $y = \sin x$.
- Tập xác định của hàm sin là $\mathbb{R}$. Tập giá trị của hàm sin là $[-1, 1]$.
- Hàm số $y = \sin x$ là hàm số lẻ, tuần hoàn với chu kì $2\pi$.
- Hàm số $y = \sin x$ nhận các giá trị đặc biệt:
- $\sin x = -1 \Leftrightarrow x = -\frac{\pi}{2} + k2\pi (k \in \mathbb{Z})$.
- $\sin x = 0 \Leftrightarrow x = k\pi (k \in \mathbb{Z})$.
- $\sin x = 1 \Leftrightarrow x = \frac{\pi}{2} + k2\pi (k \in \mathbb{Z})$.
- Đồ thị hàm $y = \sin x$
### 4. Hàm số côsin

- Hàm số côsin là hàm số cho bởi công thức $y = \cos x$.
- Tập xác định của hàm côsin là $\mathbb{R}$. Tập giá trị của hàm côsin là $[-1, 1]$.
- Hàm số $y = \cos x$ là hàm số chData, tuần hoàn với chu kì $2\pi$.
- Hàm số $y = \cos x$ nhận các giá trị đặc biệt:
- $\cos x = -1 \Leftrightarrow x = \pi + k2\pi (k \in \mathbb{Z})$.
---
*12*

$$
\bullet \cos x = 0 \Leftrightarrow x = \frac{\pi}{2} + k\pi (k \in \mathbb{Z}).
$$

$$
\bullet \cos x = 1 \Leftrightarrow x = k2\pi (k \in \mathbb{Z}).
$$

- Đồ thị hàm $y = \cos x$
## 5. Hàm số tang

- Hàm số tang là hàm số cho bởi công thức $y = \tan x$.
- Tập xác định của hàm tang là $\mathbb{R} \setminus \left\{\frac{\pi}{2} + k\pi | k \in \mathbb{Z}\right\}$.
Tập giá trị của hàm tang là $\mathbb{R}$.
- Hàm số $y = \tan x$ là hàm số lẻ, tuần hoàn với chu kì $\pi$.
- Hàm số $y = \tan x$ nhận các giá trị đặc biệt:
$$
\bullet \tan x = -1 \Leftrightarrow x = -\frac{\pi}{4} + k\pi (k \in \mathbb{Z}).
$$

$$
\bullet \tan x = 0 \Leftrightarrow x = k\pi (k \in \mathbb{Z})
$$

$$
\bullet \tan x = 1 \Leftrightarrow x = \frac{\pi}{4} + k\pi (k \in \mathbb{Z})
$$

- Đồ thị hàm số $y = \tan x$
## 6. Hàm số côtang

- Hàm số côtang là hàm số cho bởi công thức $y = \cot x$.
- Tập xác định của hàm côtang là $\mathbb{R} \setminus \{k\pi | k \in \mathbb{Z}\}$. Tập giá trị của hàm côtang là $\mathbb{R}$.
- Hàm số $y = \cot x$ là hàm số lẻ, tuần hoàn với chu kì $\pi$.
- Hàm số $y = \cot x$ nhận các giá trị đặc biệt:
---
*13*

$$
\bullet \cot x = -1 \Leftrightarrow x = -\frac{\pi}{4} + k\pi (k \in \mathbb{Z}).
$$

$$
\bullet \cot x = 0 \Leftrightarrow x = \frac{\pi}{2} + k\pi (k \in \mathbb{Z}).
$$

$$
\bullet \cot x = 1 \Leftrightarrow x = \frac{\pi}{4} + k\pi (k \in \mathbb{Z}).
$$

- Đồ thị hàm số $y = \cot x$
## B. VÍ DỤ

Ví dụ 1. Tìm tập xác định của các hàm số sau:
$$
\text{a) } y = \frac{\sin x}{\cos x + 1};
$$

$$
\text{b) } y = \frac{2x}{1 - \sin^2 x};
$$

$$
\text{c) } y = \frac{\cos x}{\sqrt{1 + \sin x}};
$$

$$
\text{d) } y = \sqrt{\frac{1 + \sin x}{1 - \sin x}}.
$$

Giải
a) Biểu thức $\frac{\sin x}{\cos x + 1}$ có nghĩa khi $\cos x \neq -1$ hay $x \neq \pi + k2\pi, k \in \mathbb{Z}$.
Vậy tập xác định của hàm số là
$$
D = \mathbb{R} \setminus \{\pi + k2\pi | k \in \mathbb{Z}\}.
$$

b) Biểu thức $\frac{2x}{1 - \sin^2 x}$ có nghĩa khi $1 - \sin^2 x \neq 0 \Leftrightarrow \cos^2 x \neq 0$
$$
\Leftrightarrow x \neq \frac{\pi}{2} + k\pi, k \in \mathbb{Z}.
$$

Vậy tập xác định của hàm số là
$$
D = \mathbb{R} \setminus \{\frac{\pi}{2} + k\pi | k \in \mathbb{Z}\}.
$$

---
*14*

c) Biểu thức $\frac{\cos x}{\sqrt{1 + \sin x}}$ có nghĩa khi $\sin x \neq -1$ hay $x \neq -\frac{\pi}{2} + k2\pi, k \in \mathbb{Z}$.
Vậy tập xác định của hàm số là: $D = \mathbb{R} \setminus \left\{ -\frac{\pi}{2} + k2\pi | k \in \mathbb{Z} \right\}$.
d) Biểu thức $\sqrt{\frac{1 + \sin x}{1 - \sin x}}$ có nghĩa khi $\sin x \neq 1$ hay $x \neq \frac{\pi}{2} + k2\pi, k \in \mathbb{Z}$.
Vậy tập xác định của hàm số là: $D = \mathbb{R} \setminus \left\{ \frac{\pi}{2} + k2\pi | k \in \mathbb{Z} \right\}$.
**Chú ý.** Cho hàm số $y = f(x)$ xác định trên tập $D$.
- Ta gọi $M$ là giá trị lớn nhất của hàm số $y = f(x)$ trên tập $D$ và kí hiệu là $M = \max_{x \in D} f(x)$ nếu $f(x) \le M, \forall x \in D$ và tồn tại $x_0 \in D$ thoả mãn $f(x_0) = M$.
- Tương tự, $m$ là giá trị nhỏ nhất của hàm số $y = f(x)$ trên tập $D$ và kí hiệu là $m = \min_{x \in D} f(x)$ nếu $f(x) \ge m, \forall x \in D$ và tồn tại $x_0 \in D$ thoả mãn $f(x_0) = m$.
- Khi không nói rõ tập $D$ ta sẽ hiểu là giá trị lớn nhất và giá trị nhỏ nhất được lấy trên tập xác định của nó.
**Nhận xét.** Nếu tập giá trị của hàm số $y = f(x)$ là đoạn $[m; M]$ thì $m$ và $M$ tương ứng sẽ là giá trị nhỏ nhất và giá trị lớn nhất của hàm số.
**Ví dụ 2.** Tìm tập giá trị của các hàm số sau, từ đó suy ra giá trị lớn nhất và giá trị nhỏ nhất của chúng:
a) $y = 2 + 3\sin x$;

b) $y = \frac{1 + 4\cos^2 x}{5}$;

c) $y = 2 - 4\sin^2 x \cos^2 x$;

d) $y = 2\sin^2 x - \cos 2x$.

**Giải**
a) Vì $-1 \le \sin x \le 1$ nên $-3 \le 3\sin x \le 3$, do đó $-1 \le 2 + 3\sin x \le 5$ với mọi $x \in \mathbb{R}$. vậy tập giá trị của hàm số là đoạn $[-1; 5]$. Suy ra giá trị lớn nhất của hàm số là 5, đạt được khi $\sin x = 1$ hay $x = \frac{\pi}{2} + k2\pi (k \in \mathbb{Z})$ và giá trị nhỏ nhất của hàm số là $-1$, đạt được khi $\sin x = -1$ hay $x = -\frac{\pi}{2} + k2\pi (k \in \mathbb{Z})$.
b) Vì $0 \le \cos^2 x \le 1$ nên $0 \le 4\cos^2 x \le 4$, do đó $\frac{1}{5} \le \frac{1 + 4\cos^2 x}{5} \le 1$ với mọi $x \in \mathbb{R}$. vậy tập giá trị của hàm số là đoạn $[\frac{1}{5}; 1]$. Suy ra giá trị lớn nhất của
---
*15*

hàm số là 1, đạt được khi $\cos^2 x = 1 \Leftrightarrow \sin x = 0$ hay $x = k\pi$, ($k \in \mathbb{Z}$) và giá trị nhỏ nhất của hàm số là $\frac{1}{5}$, đạt được khi $\cos x = 0$ hay $x = \frac{\pi}{2} + k\pi$, ($k \in \mathbb{Z}$).
c) Ta có $y = 2 - 4\sin^2 x \cos^2 x = 2 - \sin^2 2x = 1 + \cos^2 2x$. Vì $0 \le \cos^2 2x \le 1$ nên $1 \le 1 + \cos^2 2x \le 2$, với mọi $x \in \mathbb{R}$. vậy tập giá trị của hàm số là đoạn $[1; 2]$. Suy ra, giá trị lớn nhất của hàm số là 2, đạt được khi $\cos^2 2x = 1 \Leftrightarrow \sin 2x = 0$ hay $x = k\frac{\pi}{2}$, ($k \in \mathbb{Z}$) và giá trị nhỏ nhất của hàm số là 1, đạt được khi $\cos 2x = 0$ hay $x = \frac{\pi}{4} + k\frac{\pi}{2}$, ($k \in \mathbb{Z}$).
d) Ta có $y = 2\sin^2 x - \cos 2x = 1 - 2\cos 2x$. Vì $-1 \le \cos 2x \le 1$ nên $-1 \le 1 - 2\cos 2x \le 3$, với mọi $x \in \mathbb{R}$. vậy tập giá trị của hàm số là đoạn $[-1; 3]$. Suy ra, giá trị lớn nhất của hàm số là 3, đạt được khi $\cos 2x = -1$ hay $x = \frac{\pi}{2} + k\pi$, ($k \in \mathbb{Z}$) và giá trị nhỏ nhất của hàm số là -1, đạt được khi $\cos 2x = 1$ hay $x = k\pi$, ($k \in \mathbb{Z}$).
Ví dụ 3. Xét tính chắn lẻ của các hàm số sau:
a) $y = x \sin 3x$;

b) $y = \frac{1 + \cos 3x}{1 - \cos 3x}$;

c) $y = x^3 \cos 2x$;

d) $y = \sin x - \cos x$.

Giải
a) Tập xác định của hàm số là $\mathbb{R}$. Nếu kí hiệu $f(x) = x \sin 3x$ thì với mọi $x \in \mathbb{R}$, ta có:
$$
-x \in \mathbb{R} \text{ và } f(-x) = (-x)\sin 3(-x) = x \sin 3x = f(x).
$$

Vậy hàm số đã cho là hàm số chắn.
b) Tập xác định của hàm số là $D = \mathbb{R} \setminus \{k \frac{2\pi}{3} | k \in \mathbb{Z}\}$.
Nếu kí hiệu $f(x) = \frac{1 + \cos 3x}{1 - \cos 3x}$ thì với mọi $x \in D$, ta có:
$$
-x \in D \text{ và } f(-x) = \frac{1 + \cos 3(-x)}{1 - \cos 3(-x)} = \frac{1 + \cos 3x}{1 - \cos 3x} = f(x).
$$

Vậy hàm số đã cho là hàm số chắn.
---
*16*

c) Tập xác định của hàm số là $\mathbb{R}$. Nếu kí hiệu $f(x) = x^3 \cos 2x$ thì với mọi $x \in D$, ta có:
$$
-x \in D \text{ và } f(-x) = (-x)^3 \cos 2(-x) = -x^3 \cos 2x = -f(x).
$$

Vậy hàm số đã cho là hàm số lẻ.
d) Nếu kí hiệu $f(x) = \sin x - \cos x$
$$
\text{thì } f(-1) = \sin(-1) - \cos(-1) = -\sin 1 - \cos 1 \neq f(1) \text{ và } f(-1) \neq -f(1).
$$

Vậy hàm số đã cho không là hàm số chData và cũng không là hàm số lẻ.
Nhận xét. Tổng và hiệu của hai hàm số chData (tương ứng, lẻ) vẫn là một hàm số chData (lẻ). Tích của hai hàm số chData (lẻ) luôn là một hàm số chData, tích của một hàm số chData với một hàm số lẻ là một hàm số lẻ. Tổng của một hàm số chData và một hàm số lẻ, nói chung là một hàm số không chData cũng không lẻ.
Ví dụ 4. Xét tính tuần hoàn của các hàm số sau:
a) $y = \sin 3x$;

b) $y = x^2$.

Giải
a) Tập xác định của hàm số là $D = \mathbb{R}$. Nếu kí hiệu $f(x) = \sin 3x$ thì với mọi
$$
x \in D, \text{ ta có } x + \frac{2\pi}{3} \in D, x - \frac{2\pi}{3} \in D \text{ và}
$$

$$
f\left(x + \frac{2\pi}{3}\right) = \sin 3\left(x + \frac{2\pi}{3}\right) = \sin\left(3x + 2\pi\right) = \sin 3x = f(x).
$$

Vậy hàm số đã cho là hàm số tuần hoàn. Chú ý rằng, chu kì của hàm số này là $\frac{2\pi}{3}$.
b) Kí hiệu $f(x) = x^2$. Nếu $f(x + T) = f(x)$ với mọi $x$ thì $(x + T)^2 = x^2$ với mọi $x$.
Chọn $x = 0$ ta được $T^2 = 0$, hay $T = 0$. vậy hàm số $y = x^2$ không tuần hoàn.
## C. BÀI TẬP

1.16. Tìm tập xác định của các hàm số sau:
a) $y = \cot 3x$;

b) $y = \sqrt{1 - \cos 4x}$;

c) $y = \frac{\cos 2x}{\sin^2 x - \cos^2 x}$;

d) $y = \sqrt{\frac{1 + \cos 2x}{1 - \sin 2x}}$.

1.17. Tìm giá trị lớn nhất và giá trị nhỏ nhất của các hàm số sau:
a) $y = 2 + 3|\cos x|$;

b) $y = 2\sqrt{\sin x} + 1$;

---
*17*

