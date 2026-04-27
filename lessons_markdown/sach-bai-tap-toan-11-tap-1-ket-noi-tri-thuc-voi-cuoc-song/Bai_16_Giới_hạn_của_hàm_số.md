# Bai 16 Giới hạn của hàm số

================================================================================

5.2. Tính các giới hạn sau:
a) $\lim_{n \to +\infty} (\sqrt{n^2 + 2n} - n - 2)$;

b) $\lim_{n \to +\infty} (2 + n^2 - \sqrt{n^4 + 1})$;

c) $\lim_{n \to +\infty} (\sqrt{n^2 - n + 2} + n)$;

d) $\lim_{n \to +\infty} (3n - \sqrt{4n^2 + 1})$.

- 5.3. Cho $u_n = \frac{1+a+a^2+\cdots+a^n}{1+b+b^2+\cdots+b^n}$ với $a, b$ là các số thực thoả mãn $|a| < 1, |b| < 1$. Tính $\lim_{n \to +\infty} u_n$.
- 5.4. Tính $\lim_{n \to +\infty} \frac{1+3+5+\cdots+(2n-1)}{n^2+2n}$.
- 5.5. Tính tổng $S = -1 + \frac{1}{5} - \frac{1}{5^2} + \cdots + (-1)^n \frac{1}{5^{n-1}} + \cdots$.
5.6. Viết các số thập phân vô hạn tuần hoàn sau dưới dạng phân số:
- a) $1, (03)$;
- b) $3, (23)$.
- 5.7. Cho dãy số $(u_n)$ với $u_n = \frac{\cos n}{n^2}$. Tính $\lim_{n \to +\infty} u_n$.
5.8. Cho tam giác $A_1B_1C_1$ có diện tích là 3 (đơn vị diện tích). Dụng tam giác $A_2B_2C_2$ bằng cách nối các trung điểm của các cạnh $B_1C_1, C_1A_1, A_1B_1$.Tiếp tục quá trình này, ta có các tam giác $A_3B_3C_3, \dots, A_nB_nC_n, \dots$. Kí hiệu $s_n$ là diện tích của tam giác $A_nB_nC_n$.
- a) Tính $s_n$.
- b) Tính tổng $s_1 + s_2 + \cdots + s_n + \cdots$.
- 5.9. Cho dãy số $(u_n)$ với $u_1 = 2, u_{n+1} = u_n + \frac{2}{3^n}, n \ge 1$. Đặt $v_n = u_{n+1} - u_n$.
- a) Tính $v_1 + v_2 + \cdots + v_n$ theo $n$.
- b) Tính $u_n$ theo $n$.
- c) Tính $\lim_{n \to +\infty} u_n$.
- 5.10. Cho dãy số $(u_n)$ có tính chất $\left|u_n - \frac{n}{n+1}\right| \le \frac{1}{n^2}$. Tính $\lim_{n \to +\infty} u_n$.
---
*78*

BÀI 16
## GIỚI HẠN CỦA HÀM SỐ

## A. KIẾN THỨC CẦN NHỚ

## 1. hạn hữu hạn của hàm số tại một điểm

a) hạn của hàm số tại một điểm: Giả sử $(a; b)$ là một khoảng chứa điểm $x_0$ và hàm số $y = f(x)$ xác định trên tập $(a; b)$ có thể trừ điểm $x_0$. Ta nói hàm số $f(x)$ có hạn là số $L$ khi $x$ dần tới $x_0$ nếu với dãy số $(x_n)$ bất kì, $x_n \in (a; b)$, $x_n \neq x_0$ và $x_n \to x_0$, ta có $f(x_n) \to L$, kí hiệu $\lim_{x \to x_0} f(x) = L$ hay $f(x) \to L$ khi $x \to x_0$.
b) Quy tắc tính hạn hữu hạn của hàm số:
- Nếu $\lim_{x \to x_0} f(x) = L$ và $\lim_{x \to x_0} g(x) = M$ thì
$$
\lim_{x \to x_0} [f(x) + g(x)] = L + M;
$$

$$
\lim_{x \to x_0} [f(x) - g(x)] = L - M;
$$

$$
\lim_{x \to x_0} [f(x) \cdot g(x)] = L \cdot M;
$$

$$
\lim_{x \to x_0} \frac{f(x)}{g(x)} = \frac{L}{M}, \text{ nếu } M \neq 0.
$$

- Nếu $f(x) \ge 0$ với mọi $x \in (a; b) \setminus \{x_0\}$ thì $L \ge 0$ và $\lim_{x \to x_0} \sqrt{f(x)} = \sqrt{L}$.
c) hạn một bên: Cho hàm số $y = f(x)$ xác định trên khoảng $(x_0; b)$. Ta nói số $L$ là hạn bên phải của $f(x)$ khi $x \to x_0$ nếu với dãy số $(x_n)$ bất kì thoả mãn $x_0 < x_n < b$ và $x_n \to x_0$, ta có $f(x_n) \to L$, kí hiệu $\lim_{x \to x_0^+} f(x) = L$.
Tương tự, với hàm số $y = f(x)$ xác định trên khoảng $(a; x_0)$, ta nói số $L$ là hạn bên trái của $f(x)$ khi $x \to x_0$ nếu với dãy số $(x_n)$ bất kì thoả mãn $a < x_n < x_0$ và $x_n \to x_0$, ta có $f(x_n) \to L$, kí hiệu $\lim_{x \to x_0^-} f(x) = L$.
d) Các quy tắc tính hạn nêu trên cũng đúng cho hạn một bên.
---
*79*

## 2. giới hạn hữu hạn của hàm số tại vô cực

a) giới hạn tại vô cực: Cho hàm số $y = f(x)$ xác định trên khoảng $(a; +\infty)$. Ta nói hàm số $f(x)$ có giới hạn là số $L$ khi $x \to +\infty$ nếu với dãy số $(x_n)$ bất kì, $x_n > a$ và $x_n \to +\infty$, ta có $f(x_n) \to L$, kí hiệu $\lim_{x \to +\infty} f(x) = L$ hay $f(x) \to L$ khi $x \to +\infty$.
Tương tự, cho hàm số $y = f(x)$ xác định trên khoảng $(-\infty; b)$. Ta nói hàm số $f(x)$ có giới hạn là số $L$ khi $x \to -\infty$ nếu với dãy số $(x_n)$ bất kì, $x_n < b$ và $x_n \to -\infty$, ta có $f(x_n) \to L$, kí hiệu $\lim_{x \to -\infty} f(x) = L$ hay $f(x) \to L$ khi $x \to -\infty$.
b) Các quy tắc tính giới hạn hữu hạn của hàm số tại một điểm trên cũng đúng cho giới hạn hữu hạn tại vô cực.
## 3. giới hạn vô cực của hàm số tại một điểm

a) giới hạn vô cực: Giả sử khoảng $(a; b)$ chứa điểm $x_0$ và hàm số $y = f(x)$ xác định trên $(a; b) \setminus \{x_0\}$. Ta nói hàm số $f(x)$ có giới hạn $+\infty$ khi $x \to x_0$ nếu với dãy số $(x_n)$ bất kì, $x_n \in (a; b) \setminus \{x_0\}$, $x_n \to x_0$, ta có $f(x_n) \to +\infty$, kí hiệu $\lim_{x \to x_0} f(x) = +\infty$. Ta nói hàm số $f(x)$ có giới hạn $-\infty$ khi $x \to x_0$, kí hiệu $\lim_{x \to x_0} f(x) = -\infty$, nếu $\lim_{x \to x_0} [-f(x)] = +\infty$.
b) giới hạn vô cực một bên: Cho hàm số $y = f(x)$ xác định trên khoảng $(x_0; b)$. Ta nói hàm số $f(x)$ có giới hạn $+\infty$ khi $x \to x_0$ về bên phải nếu với dãy số $(x_n)$ bất kì thoả mãn $x_0 < x_n < b$, $x_n \to x_0$, ta có $f(x_n) \to +\infty$, kí hiệu $\lim_{x \to x_0^+} f(x) = +\infty$.
Tương tự, với hàm số $y = f(x)$ xác định trên khoảng $(a; x_0)$, ta nói hàm số $f(x)$ có giới hạn $+\infty$ khi $x \to x_0$ về bên trái nếu với dãy số $(x_n)$ bất kì thoả mãn $a < x_n < x_0$, $x_n \to x_0$, ta có $f(x_n) \to +\infty$, kí hiệu $\lim_{x \to x_0^-} f(x) = +\infty$.
Các giới hạn một bên $\lim_{x \to x_0^+} f(x) = -\infty$ và $\lim_{x \to x_0^-} f(x) = -\infty$ được định nghĩa tương tự.
c) Một số quy tắc tính giới hạn vô cực:
- Quy tắc tìm giới hạn của tích $f(x)g(x)$.
---
*80*

Giả sử $\lim_{x \to x_0} f(x) = L \neq 0$ và $\lim_{x \to x_0} g(x) = +\infty$ (hoặc $-\infty$).
Khi đó $\lim_{x \to x_0} f(x)g(x)$ được tính theo quy tắc cho trong bảng sau:
<table><thead><tr><th>lim<sub>x→x₀</sub> f(x)</th><th>lim<sub>x→x₀</sub> g(x)</th><th>lim<sub>x→x₀</sub> f(x)g(x)</th></tr></thead><tbody><tr><td rowspan="2">L > 0</td><td>+∞</td><td>+∞</td></tr><tr><td>-∞</td><td>-∞</td></tr><tr><td rowspan="2">L < 0</td><td>+∞</td><td>-∞</td></tr><tr><td>-∞</td><td>+∞</td></tr></tbody></table>
- Quy tắc tìm giới hạn của thương $\frac{f(x)}{g(x)}$.
<table><thead><tr><th>lim<sub>x→x₀</sub> f(x)</th><th>lim<sub>x→x₀</sub> g(x)</th><th>Dấu của g(x)</th><th>lim<sub>x→x₀</sub> $\frac{f(x)}{g(x)}$</th></tr></thead><tbody><tr><td>L</td><td>±∞</td><td>Tuỳ ý</td><td>0</td></tr><tr><td rowspan="2">L > 0</td><td rowspan="2">0</td><td>+</td><td>+∞</td></tr><tr><td>-</td><td>-∞</td></tr><tr><td rowspan="2">L < 0</td><td rowspan="2">0</td><td>+</td><td>-∞</td></tr><tr><td>-</td><td>+∞</td></tr></tbody></table>
Các quy tắc trên vẫn đúng cho các trường hợp $x \to x_0^+$, $x \to x_0^-$, $x \to +\infty$ và $x \to -\infty$.
## B. VÍ DỤ

Ví dụ 1. Tính $\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}$.
Giải
$$
\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4} = \lim_{x \to 4} \frac{\sqrt{x} - 2}{(\sqrt{x} - 2)(\sqrt{x} + 2)} = \lim_{x \to 4} \frac{1}{\sqrt{x} + 2} = \frac{1}{4}.
$$

---
*81*

Ví dụ 2. Biết $\lim_{x \to 1} f(x) = 2$. Tính $\lim_{x \to 1} \frac{f(x)}{(x-1)^2}$.
Giải
Rõ ràng $(x-1)^2 > 0$, $(x-1)^2 \to 0$ khi $x \to 1$. Theo quy tắc giới hạn vô cực (của thương hai hàm số), ta có $\lim_{x \to 1} \frac{f(x)}{(x-1)^2} = +\infty$.
Ví dụ 3. Tính giới hạn $\lim_{x \to 1^-} (x-1)\sqrt{\frac{x+2}{1-x^2}}$.
Giải
$$
\lim_{x \to 1^-} (x-1)\sqrt{\frac{x+2}{1-x^2}} = -\lim_{x \to 1^-} \sqrt{\frac{(x+2)(1-x)^2}{1-x^2}} = -\lim_{x \to 1^-} \sqrt{\frac{(x+2)(1-x)}{1+x}} = 0.
$$

Ví dụ 4. Tính $\lim_{x \to +\infty} (\sqrt{x^2+1} - x - 1)$.
Giải
$$
\lim_{x \to +\infty} (\sqrt{x^2+1} - x - 1) = \lim_{x \to +\infty} \frac{-2x}{\sqrt{x^2+1}+x+1} = \lim_{x \to +\infty} \frac{-2}{\sqrt{1+\frac{1}{x^2}}+1+\frac{1}{x}} = -1.
$$

Ví dụ 5. Biết $\lim_{x \to -\infty} g(x) = 1$. Tính $\lim_{x \to -\infty} (x^2 - 1)g(x)$.
Giải
$$
\begin{gathered} \text{Ta có } \lim_{x \to -\infty} (x^2 - 1)g(x) = \lim_{x \to -\infty} x^2 \left[ \left(1 - \frac{1}{x^2}\right)g(x) \right] = +\infty \\ \text{(do } \lim_{x \to -\infty} x^2 = +\infty \text{ và } \lim_{x \to -\infty} \left[ \left(1 - \frac{1}{x^2}\right)g(x) \right] = 1 > 0). \end{gathered}
$$

Ví dụ 6. Cho hàm số $f(x) = \begin{cases} x + m & \text{nếu } x < 0, \\ x^2 - 1 & \text{nếu } x \ge 0 \end{cases}$ với $m$ là tham số.
Biết hàm số $f(x)$ có giới hạn hữu hạn khi $x \to 0$. Tìm $m$.
Giải
$$
\text{Do } \lim_{x \to 0^+} f(x) = \lim_{x \to 0^+} (x^2 - 1) = -1, \lim_{x \to 0^-} f(x) = \lim_{x \to 0^-} (x + m) = m \text{ nên } m = -1.
$$

---
*82*

