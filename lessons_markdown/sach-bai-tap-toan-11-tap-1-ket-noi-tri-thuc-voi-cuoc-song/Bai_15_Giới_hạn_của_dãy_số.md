# Bai 15 Giới hạn của dãy số

================================================================================

- 4.61. Cho hình lăng trụ giác $ABCD.A'B'C'D'$. Gọi $M, N, M', N'$ lần lượt là trung điểm của các cạnh $AB, CD, A'B', C'D'$.
- a) Chứng minh rằng bốn điểm $M, N, M', N'$ đồng phẳng và giác $MNN'M'$ là hình bình hành.
- b) Giả sử $MN$ không song song với $BC$. Xác định giao tuyến của hai mặt phẳng ($MNN'M'$) và ($BCC'B'$).
- 4.62. Cho hình hộp $ABCD.A'B'C'D'$. Gọi $M, N, P, Q$ lần lượt là trung điểm của các cạnh $AA', BB', CC', DD'$. Chứng minh rằng bốn điểm $M, N, P, Q$ đồng phẳng và $MNPQ$ là hình bình hành.
- 4.63. Một người thợ đang cố hold đặt tấm kính $ABCD$ (mép $AB$ không song song với $CD$) dựa vào tường sao cho mép kính $CD$ song song với đường chân tường, còn mép kính $AB$ nằm hoàn toàn trên tường. Sau một hồi loay hoay, người thợ vấn không thể đặt được tấm kính như mong muốn. Hãy giải thích tại sao.
Có cách nào đặt tấm kính để một mép kính song song với đường chân tường, một mép kính khác nằm hoàn toàn trên tường không?
> *Hình 4.33*

---
*74*

CHƯƠNG V GIỚI HẠN. HÀM SỐ LIÊN TỤC
## BÀI 15 GIỚI HẠN CỦA DÃY SỐ

## A. KIẾN THỨC CẦN NHỚ

## 1. giới hạn hữu hạn

a) Ta nói dãy số $(u_n)$ có giới hạn là 0 khi $n$ dẫn tới dương vô cực, nếu $|u_n|$ có thể nhỏ hơn một số dương bé tuỳ ý, kể từ một số hạng nào đó trở đi, kí hiệu $\lim_{n \to +\infty} u_n = 0$ hay $u_n \to 0$ khi $n \to +\infty$.
Ta có:
- $\lim_{n \to +\infty} \frac{1}{n^k} = 0$ với $k$ là một số nguyên dương;
- $\lim_{n \to +\infty} q^n = 0$ nếu $|q| < 1$;
- Nếu $|u_n| \le v_n$ với mọi $n \ge 1$ và $\lim_{n \to +\infty} v_n = 0$ thì $\lim_{n \to +\infty} u_n = 0$.
b) Ta nói dãy số $(u_n)$ có giới hạn là số thực $a$ khi $n$ dẫn tới dương vô cực nếu $\lim_{n \to +\infty} (u_n - a) = 0$, kí hiệu $\lim_{n \to +\infty} u_n = a$ hay $u_n \to a$ khi $n \to +\infty$.
c) Định lí về giới hạn hữu hạn của dãy số
- Nếu $\lim_{n \to +\infty} u_n = a$ và $\lim_{n \to +\infty} v_n = b$ thì
$$
\lim_{n \to +\infty} (u_n + v_n) = a + b;
$$

$$
\lim_{n \to +\infty} (u_n - v_n) = a - b;
$$

$$
\lim_{n \to +\infty} (u_n \cdot v_n) = a \cdot b;
$$

$$
\lim_{n \to +\infty} \frac{u_n}{v_n} = \frac{a}{b} \text{ (nếu } b \neq 0 \text{).}
$$

- Nếu $u_n \ge 0$ với mọi $n$ và $\lim_{n \to +\infty} u_n = a$ thì $a \ge 0$ và $\lim_{n \to +\infty} \sqrt{u_n} = \sqrt{a}$.
---
*75*

## 2. giới hạn vô cực của dãy số

a) Dãy số $(u_n)$ được gọi là có giới hạn $+\infty$ khi $n \to +\infty$ nếu $u_n$ có thể lớn hơn một số dương bất kì, kể từ một số hạng nào đó trở đi, kí hiệu $\lim_{n \to +\infty} u_n = +\infty$ hay $u_n \to +\infty$ khi $n \to +\infty$.
Dãy số $(u_n)$ được gọi là có giới hạn $-\infty$ khi $n \to +\infty$ nếu $\lim_{n \to +\infty} (-u_n) = +\infty$, kí hiệu $\lim_{n \to +\infty} u_n = -\infty$ hay $u_n \to -\infty$ khi $n \to +\infty$.
Theo đó, ta có:
- $\lim_{n \to +\infty} n^k = +\infty$, với $k$ là số nguyên dương;
- $\lim_{n \to +\infty} q^n = +\infty$, với $q > 1$.
b) Một số quy tắc liên quan đến giới hạn vô cực của dãy số
- Nếu $\lim_{n \to +\infty} u_n = a$ và $\lim_{n \to +\infty} v_n = +\infty$ (hoặc $\lim_{n \to +\infty} v_n = -\infty$) thì $\lim_{n \to +\infty} \frac{u_n}{v_n} = 0$.
- Nếu $\lim_{n \to +\infty} u_n = a > 0$, $\lim_{n \to +\infty} v_n = 0$ và $v_n > 0$ với mọi $n$ thì $\lim_{n \to +\infty} \frac{u_n}{v_n} = +\infty$.
- Nếu $\lim_{n \to +\infty} u_n = +\infty$ và $\lim_{n \to +\infty} v_n = a > 0$ thì $\lim_{n \to +\infty} u_n v_n = +\infty$.
## 3. Tổng của cấp số nhân lùi vô hạn

Cấp số nhân vô hạn $(u_n)$ có công bội $q$ với $|q| < 1$ được gọi là cấp số nhân lùi vô hạn. Tổng của cấp số nhân lùi vô hạn $(u_n)$ kí hiệu là
$$
S = u_1 + u_2 + \dots + u_n + \dots
$$

Ta có $S = \frac{u_1}{1-q}$ ($|q| < 1$).
## B. VÍ DỤ

Ví dụ 1. Cho dãy số $(u_n)$ có tính chất $|u_n - 2| \le \frac{1}{3^n}$. Tính $\lim_{n \to +\infty} u_n$.
Giải
Do $\lim_{n \to +\infty} \frac{1}{3^n} = 0$ nên $\lim_{n \to +\infty} (u_n - 2) = 0$. Vì vậy $\lim_{n \to +\infty} u_n = 2$.
Ví dụ 2. Tính $\lim_{n \to +\infty} \frac{2n^2 + 1}{3n^2 + n}$.
---
*76*

Giải
$$
\lim_{n \to +\infty} \frac{2n^2 + 1}{3n^2 + n} = \lim_{n \to +\infty} \frac{2 + \frac{1}{n^2}}{3 + \frac{1}{n}} = \frac{2}{3}.
$$

Ví dụ 3. Tính $\lim_{n \to +\infty} (\sqrt{n^2 - n} - \sqrt{n^2 + 1})$.
Giải
$$
\begin{aligned} \lim_{n \to +\infty} (\sqrt{n^2 - n} - \sqrt{n^2 + 1}) &= \lim_{n \to +\infty} \frac{-n - 1}{\sqrt{n^2 - n} + \sqrt{n^2 + 1}} \\ &= \lim_{n \to +\infty} \frac{-1 - \frac{1}{n}}{\sqrt{1 - \frac{1}{n}} + \sqrt{1 + \frac{1}{n^2}}} = -\frac{1}{2}. \end{aligned}
$$

Ví dụ 4. Tính $\lim_{n \to +\infty} (n^2 - n + 3)$.
Giải
$$
\lim_{n \to +\infty} (n^2 - n + 3) = \lim_{n \to +\infty} n^2 \left(1 - \frac{1}{n} + \frac{3}{n^2}\right) = +\infty.
$$

Ví dụ 5. Tính tổng
$$
S = -\frac{1}{3} + \frac{1}{9} - \frac{1}{27} + \dots + (-1)^n \frac{1}{3^n} + \dots
$$

Giải
Ta thấy $S$ là tổng của cấp số nhân lùi vô hạn $(u_n)$ với $u_1 = -\frac{1}{3}$, $q = -\frac{1}{3}$.
Do đó
$$
S = \frac{u_1}{1 - q} = \frac{-\frac{1}{3}}{1 + \frac{1}{3}} = -\frac{1}{4}.
$$

## C. BÀI TẬP

5.1. Tính các giới hạn sau:
$$
\text{a) } \lim_{n \to +\infty} \frac{n^2 + 1}{2n^2 + n + 2};
$$

$$
\text{b) } \lim_{n \to +\infty} \frac{2^n + 3}{1 + 3^n}.
$$

---
*77*

