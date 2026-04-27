# Bai 16 Giới hạn của hàm số

================================================================================

Em có biết?
## Dãy số Fibonacci và tỉ lệ vàng

Ta đã biết dãy Fibonacci cho bởi hệ thức truy hồi:
$$
\begin{gathered} u_1 = u_2 = 1, u_n = u_{n-1} + u_{n-2} \\ \text{với } n > 2. \end{gathered}
$$

Chia hai vế cho $u_{n-1}$ và đặt $v_n = \frac{u_n}{u_{n-1}}$, ta có công thức
$$
v_n = 1 + \frac{1}{v_{n-1}}.
$$

Dãy $(v_n)$ có giới hạn là một số dương $r$ thoả mãn phương trình $r = 1 + \frac{1}{r}$, hay tương đương $r^2 - r - 1 = 0$. phương trình này ta được $r = \frac{1+\sqrt{5}}{2}$.
Đây chính là tỉ lệ vàng (golden ratio) được sử dụng trong kiến trúc, hội hoạ, tôn giáo, ... Dãy Fibonacci và tỉ lệ vàng cũng xuất hiện nhiều trong thế giới tự nhiên.
## Dãy số logistic

Trong sinh thái học, người ta sử dụng dãy $(p_n)$ cho bởi công thức truy hồi $p_{n+1} = kp_n(1-p_n)$ để mô phỏng hệ sinh thái của một loài (động vật hoặc thực vật), trong đó $p_n$ là tỉ lệ giữa số lượng cá thể theo thời gian và sức chứa của môi trường, $k$ là hệ số phụ thuộc đặc điểm của loài và điều kiện môi trường. Dãy số này được gọi là dãy logistic, do nhà sinh học Robert May đưa ra năm 1976. Tuỳ thuộc hệ số $k$ và giá trị ban đâu $p_0$, ta có thể dự đoán sự thay đổi của hệ trong tương lai. đặc biệt, trong trường hợp dãy $(p_n)$ có giới hạn là một số dương, ta nói hệ sinh thái của loài là ổn định.
(Theo Stewart, Calculus, Nhà xuất bản Cengage Learning)
---
*110*

Bài 16
GIỚI HẠN CỦA HÀM SỐ
## THUẬT NGỮ

- giới hạn của hàm số
- giới hạn một phía
- giới hạn tại vô cực
- giới hạn vô cực
## KIẾN THỨC, KĨ NĂNG

- nhận biết khái niệm giới hạn hữu hạn của hàm số tại một điểm và tại vô cực.
- nhận biết khái niệm giới hạn một phía.
- nhận biết khái niệm giới hạn vô cực.
- tính một số dạng giới hạn của hàm số.
- giải quyết một số vấn đề thực tiễn gắn với giới hạn của hàm số.
Trong Thuyết tương đối của Einstein, khối lượng của vật chuyển động với vận tốc $v$ cho bởi công thức
$$
m = \frac{m_0}{\sqrt{1 - \frac{v^2}{c^2}}}
$$

trong đó $m_0$ là khối lượng của vật khi nó đứng yên, $c$ là vận tốc ánh sáng. Chuyên gì xảy ra với khối lượng của vật khi vận tốc của vật gần với vận tốc ánh sáng?
> *Albert Einstein (1879 – 1955)*

## 1. GIỚI HẠN HỮU HẠN CỦA HÀM SỐ TẠI MỘT ĐIỂM

## HĐ1. ghi nhận biết khái niệm giới hạn tại một điểm

Cho hàm số $f(x) = \frac{4-x^2}{x-2}$.
- a) tìm tập xác định của hàm số $f(x)$.
- b) Cho dãy số $x_n = \frac{2n+1}{n}$. Rút gọn $f(x_n)$ và tính giới hạn của dãy $(u_n)$ với $u_n = f(x_n)$.
- c) Với dãy số $(x_n)$ bất kì sao cho $x_n \neq 2$ và $x_n \to 2$, tính $f(x_n)$ và tìm $\lim_{n \to +\infty} f(x_n)$.
Giả sử $(a; b)$ là một khoảng chứa điểm $x_0$ và hàm số $y = f(x)$ xác định trên khoảng $(a; b)$, có thể trừ điểm $x_0$. Ta nói hàm số $f(x)$ có **giới hạn** là số $L$ khi $x$ dẫn tới $x_0$ nếu với dãy số $(x_n)$ bất kì, $x_n \in (a; b)$, $x_n \neq x_0$ và $x_n \to x_0$, ta có $f(x_n) \to L$, kí hiệu $\lim_{x \to x_0} f(x) = L$ hay $f(x) \to L$ khi $x \to x_0$.
Ví dụ 1. Cho hàm số $f(x) = \frac{x-1}{x^2-1}$. Chứng tỏ rằng $\lim_{x \to 1} f(x) = \frac{1}{2}$.
---
*111*

## Giải

Lấy dãy số $(x_n)$ bất kì sao cho $x_n \neq 1$ và $x_n \to 1$. Ta có $f(x_n) = \frac{x_n - 1}{x_n^2 - 1} = \frac{1}{x_n + 1}$.
Do đó $\lim_{n \to +\infty} f(x_n) = \lim_{n \to +\infty} \frac{1}{x_n + 1} = \frac{1}{2}$. $\lim_{x \to 1} f(x) = \frac{1}{2}$.
Tương tự đối với dãy số, ta có các quy tắc tính giới hạn của hàm số tại một điểm như sau:
a) Nếu $\lim_{x \to x_0} f(x) = L$ và $\lim_{x \to x_0} g(x) = M$ thì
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

b) Nếu $f(x) \ge 0$ với mọi $x \in (a; b) \setminus \{x_0\}$ và $\lim_{x \to x_0} f(x) = L$ thì $L \ge 0$ và $\lim_{x \to x_0} \sqrt{f(x)} = \sqrt{L}$.
- $\lim_{x \to x_0} c = c$ với $c$ là hằng số.
- $\lim_{x \to x_0} x^n = x_0^n$ với $n \in \mathbb{N}$.
Ví dụ 2. Cho $f(x) = x - 1$ và $g(x) = x^3$. Tính các giới hạn sau:
a) $\lim_{x \to 1} [3f(x) - g(x)];$
b) $\lim_{x \to 1} \frac{[f(x)]^2}{g(x)}$.
## Giải

Ta có $\lim_{x \to 1} f(x) = \lim_{x \to 1} (x - 1) = \lim_{x \to 1} x - \lim_{x \to 1} 1 = 1 - 1 = 0$. mặt khác, ta thấy $\lim_{x \to 1} g(x) = \lim_{x \to 1} x^3 = 1$.
a) Ta có
$$
\lim_{x \to 1} [3f(x) - g(x)] = \lim_{x \to 1} [3f(x)] - \lim_{x \to 1} g(x) = \lim_{x \to 1} 3 \cdot \lim_{x \to 1} f(x) - \lim_{x \to 1} g(x) = 3 \cdot 0 - 1 = -1.
$$

b) Ta có
$$
\lim_{x \to 1} \frac{[f(x)]^2}{g(x)} = \frac{\lim_{x \to 1} [f(x)]^2}{\lim_{x \to 1} g(x)} = \frac{\lim_{x \to 1} f(x) \cdot \lim_{x \to 1} f(x)}{\lim_{x \to 1} g(x)} = \frac{0}{1} = 0.
$$

Ví dụ 3. Tính $\lim_{x \to 0} \frac{\sqrt{x + 9} - 3}{x}$.
## Giải

Do mẫu thức có giới hạn là 0 khi $x \to 0$ nên ta không thể áp dụng ngay quy tắc tính giới hạn của thương hai hàm số.
$$
\text{Chú ý rằng } \frac{\sqrt{x + 9} - 3}{x} = \frac{(\sqrt{x + 9})^2 - 3^2}{x(\sqrt{x + 9} + 3)} = \frac{x}{x(\sqrt{x + 9} + 3)} = \frac{1}{\sqrt{x + 9} + 3}.
$$

---
*112*

$$
\text{Do đó } \lim_{x \to 0} \frac{\sqrt{x+9}-3}{x} = \lim_{x \to 0} \frac{1}{\sqrt{x+9}+3} = \frac{1}{\lim_{x \to 0} [\sqrt{x+9}+3]} = \frac{1}{6}.
$$

L cruc 1. Tinh lim $\frac{x-1}{\sqrt{x-1}}$
H02. NHN biet khai niem giori han mone ben
$$
\text{Cho hàm số } f(x) = \frac{|x-1|}{x-1}.
$$

$$
a) \text{ Cho } x_n = \frac{n}{n+1} \text{ và } x'_n = \frac{n+1}{n}. \text{ Tinh } y_n = f(x_n) \text{ và } y'_n = f(x'_n).
$$

$$
b) \text{ Tinh giori han cua cak days so } (y_n) \text{ và } (y'_n).
$$

$$
c) \text{ Cho cak days so } (x_n) \text{ và } (x'_n) \text{ bất kia sao cho } x_n < 1 < x'_n \text{ và } x_n \to 1, x'_n \to 1, \text{ tinh } \lim_{n \to +\infty} f(x_n) \text{ và } \lim_{n \to +\infty} f(x'_n).
$$

- Cho hàm số $y = f(x)$ xác định trên khoảng $(x_0; b)$. Ta nói số $L$ là giới hạn bên phải của $f(x)$ khi $x \to x_0$ nếu với dãy số $(x_n)$ bất kia thoả mãn $x_0 < x_n < b$ và $x_n \to x_0$, ta có $f(x_n) \to L$, kí hiệu $\lim_{x \to x_0^+} f(x) = L$.
- Cho hàm số $y = f(x)$ xác định trên khoảng $(a; x_0)$. Ta nói số $L$ là giới hạn bên trái của $f(x)$ khi $x \to x_0$ nếu với dãy số $(x_n)$ bất kia thoả mãn $a < x_n < x_0$ và $x_n \to x_0$, ta có $f(x_n) \to L$, kí hiệu $\lim_{x \to x_0^-} f(x) = L$.
Ví dụ 4. Cho hàm số $f(x) = \begin{cases} x^2 & \text{nếu } 0 < x < 1 \\ x+1 & \text{nếu } 1 \le x < 2. \end{cases}$
$$
\text{Tinh } \lim_{x \to 1^-} f(x) \text{ và } \lim_{x \to 1^+} f(x).
$$

Giải
$$
\text{Với dãy số } (x_n) \text{ bất kia sao cho } 0 < x_n < 1 \text{ và } x_n \to 1, \text{ ta có } f(x_n) = x_n^2.
$$

$$
\text{Do đó } \lim_{x \to 1^-} f(x) = \lim_{n \to +\infty} f(x_n) = 1.
$$

$$
\text{Tương tự, với dãy số } (x_n) \text{ bất kia mà } 1 < x_n < 2, x_n \to 1, \text{ ta có } f(x_n) = x_n + 1, \text{ cho nên } \lim_{x \to 1^+} f(x) = \lim_{n \to +\infty} f(x_n) = 2.
$$

$$
\lim_{x \to x_0} f(x) = L \text{ khi và chỉ khi } \lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = L.
$$

L cruc 2. Cho hàm số $f(x) = \begin{cases} -x & \text{nếu } x < 0 \\ \sqrt{x} & \text{nếu } x \ge 0. \end{cases}$
$$
\text{Tinh } \lim_{x \to 0^+} f(x), \lim_{x \to 0^-} f(x) \text{ và } \lim_{x \to 0} f(x).
$$

---
*113*

## 2. GIỚI HẠN HỮU HẠN CỦA HÀM SỐ TẠI VÔ CỰC

### HĐ3. Nhận biết khái niệm giới hạn tại vô cực

Cho hàm số $f(x) = 1 + \frac{2}{x-1}$ có đồ thị như Hình 5.4.
> *Hình 5.4*

Giả sử $(x_n)$ là dãy số sao cho $x_n > 1$, $x_n \to +\infty$. Tính $f(x_n)$ và tìm $\lim_{n \to +\infty} f(x_n)$.
- Cho hàm số $y = f(x)$ xác định trên khoảng $(a; +\infty)$. Ta nói hàm số $f(x)$ có giới hạn là số $L$ khi $x \to +\infty$ nếu với dãy số $(x_n)$ bất kì, $x_n > a$ và $x_n \to +\infty$, ta có $f(x_n) \to L$, kí hiệu $\lim_{x \to +\infty} f(x) = L$ hay $f(x) \to L$ khi $x \to +\infty$.
- Cho hàm số $y = f(x)$ xác định trên khoảng $(-\infty; b)$. Ta nói hàm số $f(x)$ có giới hạn là số $L$ khi $x \to -\infty$ nếu với dãy số $(x_n)$ bất kì, $x_n < b$ và $x_n \to -\infty$, ta có $f(x_n) \to L$, kí hiệu $\lim_{x \to -\infty} f(x) = L$ hay $f(x) \to L$ khi $x \to -\infty$.
### Ví dụ 5. Cho $f(x) = 2 + \frac{4}{x-1}$. Sử dụng định nghĩa, tìm $\lim_{x \to +\infty} f(x)$ và $\lim_{x \to -\infty} f(x)$.

Giải
Lấy dãy $(x_n)$ bất kì sao cho $x_n > 1$ và $x_n \to +\infty$, ta có $f(x_n) = 2 + \frac{4}{x_n - 1}$. Do đó $\lim_{n \to +\infty} f(x_n) = 2$.
Vậy $\lim_{x \to +\infty} f(x) = 2$. Tương tự, ta cũng có $\lim_{x \to -\infty} f(x) = 2$.
- Các quy tắc tính giới hạn hữu hạn tại một điểm cũng đúng cho giới hạn hữu hạn tại vô cực.
- Với $c$ là hằng số, ta có: $\lim_{x \to +\infty} c = c$, $\lim_{x \to -\infty} c = c$.
- Với $k$ là một số nguyên dương, ta có: $\lim_{x \to +\infty} \frac{1}{x^k} = 0$, $\lim_{x \to -\infty} \frac{1}{x^k} = 0$.
---
*114*

Ví dụ 6. Tính $\lim_{x \to -\infty} \frac{\sqrt{x^2 + 1}}{x}$.
Giải
$$
\begin{aligned} \text{Ta có } \lim_{x \to -\infty} \frac{\sqrt{x^2 + 1}}{x} &= \lim_{x \to -\infty} \left( -\sqrt{\frac{x^2 + 1}{x^2}} \right) = -\lim_{x \to -\infty} \sqrt{1 + \frac{1}{x^2}} \\ &= -\sqrt{\lim_{x \to -\infty} \left( 1 + \frac{1}{x^2} \right)} = -\sqrt{1 + \lim_{x \to -\infty} \frac{1}{x^2}} = -\sqrt{1 + 0} = -1. \end{aligned}
$$

Lpolation 3. Tính $\lim_{x \to +\infty} \frac{\sqrt{x^2 + 2}}{x + 1}$.
Vận dụng. Cho tam giác vuông OAB với $A = (a; 0)$ và $B = (0; 1)$ như Hình 5.5. Đường cao OH có độ dài là $h$.
- a) Tính $h$ theo $a$.
- b) Khi điểm $A$ dịch chuyển về $O$, điểm $H$ thay đổi thế nào? Tại sao?
- c) Khi $A$ dịch chuyển ra vô cực theo chiều dương của trục $Ox$, điểm $H$ thay đổi thế nào? Tại sao?
$$
a\sqrt{b} = \begin{cases} \sqrt{a^2b} & a \ge 0 \\ -\sqrt{a^2b} & a < 0. \end{cases}
$$

> *Hình 5.5*

## 3. GIỚI HẠN VÔ CỰC CỦA HÀM SỐ TẠI MỘT ĐIỂM

## a) Goi hàn vô cực

H04. NHận biết khái niệm giới hạn vô cực
Xét hàm số $f(x) = \frac{1}{x^2}$ có đồ thị như Hình 5.6.
Cho $x_n = \frac{1}{n}$, chứng tỏ rằng $f(x_n) \to +\infty$.
> *Hình 5.6*

Giả sử khoảng $(a; b)$ chứa $x_0$ và hàm số $y = f(x)$ xác định trên $(a; b) \setminus \{x_0\}$. Ta nói hàm số $f(x)$ có giới hạn $+\infty$ khi $x \to x_0$ nếu với dãy số $(x_n)$ bất kì, $x_n \in (a; b) \setminus \{x_0\}$, $x_n \to x_0$, ta có $f(x_n) \to +\infty$, kí hiệu $\lim_{x \to x_0} f(x) = +\infty$.
Ta nói hàm số $f(x)$ có giới hạn $-\infty$ khi $x \to x_0$, kí hiệu $\lim_{x \to x_0} f(x) = -\infty$, nếu $\lim_{x \to x_0} [-f(x)] = +\infty$.
Ví dụ 7. Tính $\lim_{x \to 1} \frac{1}{|x - 1|}$.
Giải
Xét hàm số $f(x) = \frac{1}{|x-1|}$. Lấy dãy số $(x_n)$ bất kì sao cho $x_n \neq 1$, $x_n \to 1$. Khi đó, $|x_n - 1| \to 0$.
Do đó $f(x_n) = \frac{1}{|x_n - 1|} \to +\infty$. $\lim_{x \to 1} \frac{1}{|x - 1|} = +\infty$.
---
*115*

- H05. Cho hàm số $f(x) = \frac{1}{x-1}$. Với các dãy số $(x_n)$ và $(x'_n)$ cho bởi $x_n = 1+\frac{1}{n}$, $x'_n = 1-\frac{1}{n}$, tính $\lim_{n \to +\infty} f(x_n)$ và $\lim_{n \to +\infty} f(x'_n)$.
- Cho hàm số $y = f(x)$ xác định trên khoảng $(x_0; b)$. Ta nói hàm số $f(x)$ có giới hạn $+\infty$ khi $x \to x_0$ về bên phải nếu với dãy số $(x_n)$ bất kì thoả mãn $x_0 < x_n < b$, $x_n \to x_0$, ta có $f(x_n) \to +\infty$, kí hiệu $\lim_{x \to x_0^+} f(x) = +\infty$.
- Cho hàm số $y = f(x)$ xác định trên khoảng $(a; x_0)$. Ta nói hàm số $f(x)$ có giới hạn $+\infty$ khi $x \to x_0$ về bên trái nếu với dãy số $(x_n)$ bất kì thoả mãn $a < x_n < x_0$, $x_n \to x_0$, ta có $f(x_n) \to +\infty$, kí hiệu $\lim_{x \to x_0^-} f(x) = +\infty$.
- Các giới hạn một bên $\lim_{x \to x_0^+} f(x) = -\infty$ và $\lim_{x \to x_0^-} f(x) = -\infty$ được định nghĩa tương tự.
- Ví dụ 8.
Từ công thức khối lượng
$$
m = \frac{m_0}{\sqrt{1 - \frac{v^2}{c^2}}}
$$

ta thấy $m$ là một hàm số của $v$, với tập xác định là half interval $[0; c)$. Rõ ràng khi $v$ tiến gần tới vận tốc ánh sáng, tức là $v \to c^-$, ta có $\sqrt{1 - \frac{v^2}{c^2}} \to 0$. Do đó $\lim_{v \to c^-} m(v) = +\infty$, nghĩa là khối lượng $m$ của vật trở nên vô cùng lớn khi vận tốc của vật gần với vận tốc ánh sáng.
- Lyện tập 4. Tính các giới hạn sau:
$$
\text{a) } \lim_{x \to 0} \frac{2}{|x|};
$$

$$
\text{b) } \lim_{x \to 2^{-}} \frac{1}{\sqrt{2-x}}.
$$

Chú ý. Các giới hạn $\lim_{x \to +\infty} f(x) = +\infty$, $\lim_{x \to -\infty} f(x) = +\infty$, $\lim_{x \to +\infty} f(x) = -\infty$ và $\lim_{x \to -\infty} f(x) = -\infty$ được định nghĩa tương tự như giới hạn của hàm số $f(x)$ tại vô cực. Chẳng hạn: Ta nói hàm số $y = f(x)$, xác định trên khoảng $(a; +\infty)$, có giới hạn là $-\infty$ khi $x \to +\infty$ nếu với dãy số $(x_n)$ bất kì, $x_n > a$ và $x_n \to +\infty$, ta có $f(x_n) \to -\infty$, kí hiệu $\lim_{x \to +\infty} f(x) = -\infty$ hay $f(x) \to -\infty$ khi $x \to +\infty$. Một số giới hạn đặc biệt:
- $\lim_{x \to +\infty} x^k = +\infty$ với $k$ nguyên dương;
- $\lim_{x \to -\infty} x^k = +\infty$ với $k$ là số chắn;
- $\lim_{x \to -\infty} x^k = -\infty$ với $k$ là số lẻ.
---
*116*

## b) Một số quy tắc tính giới hạn vô cực

Chú ý các quy tắc tính giới hạn hữu hạn không còn đúng cho giới hạn vô cực.
Ta có một số quy tắc tính giới hạn của tích và thương hai hàm số khi một trong hai hàm số đó có giới hạn vô cực.
- * Quy tắc tìm giới hạn của tích $f(x)g(x)$.
Giả sử $\lim_{x \to x_0} f(x) = L \neq 0$ và $\lim_{x \to x_0} g(x) = +\infty$ (hoặc $-\infty$). Khi đó $\lim_{x \to x_0} f(x)g(x)$ được tính theo quy tắc cho trong bảng sau:
<table><thead><tr><th>lim<sub>x→x₀</sub> f(x)</th><th>lim<sub>x→x₀</sub> g(x)</th><th>lim<sub>x→x₀</sub> f(x)g(x)</th></tr></thead><tbody><tr><td rowspan="2">L > 0</td><td>+∞</td><td>+∞</td></tr><tr><td>-∞</td><td>-∞</td></tr><tr><td rowspan="2">L < 0</td><td>+∞</td><td>-∞</td></tr><tr><td>-∞</td><td>+∞</td></tr></tbody></table>
- * Quy tắc tìm giới hạn của thương $\frac{f(x)}{g(x)}$.
<table><thead><tr><th>lim<sub>x→x₀</sub> f(x)</th><th>lim<sub>x→x₀</sub> g(x)</th><th>Dấu của g(x)</th><th>lim<sub>x→x₀</sub> <sup>f(x)</sup>&frasl;<sub>g(x)</sub></th></tr></thead><tbody><tr><td>L</td><td>±∞</td><td>Tuỳ ý</td><td>0</td></tr><tr><td rowspan="2">L > 0</td><td rowspan="2">0</td><td>+</td><td>+∞</td></tr><tr><td>-</td><td>-∞</td></tr><tr><td rowspan="2">L < 0</td><td rowspan="2">0</td><td>+</td><td>-∞</td></tr><tr><td>-</td><td>+∞</td></tr></tbody></table>
Các quy tắc trên vẫn đúng cho các trường hợp $x \to x_0^+$, $x \to x_0^-$.
» Ví dụ 9. Tính $\lim_{x \to 0} \frac{x+1}{x^2}$.
Giải
Ta sử dụng quy tắc tìm giới hạn của thương. Rõ ràng, giới hạn của tử số $\lim_{x \to 0} (x+1) = 1$.
Ngoài ra, mẫu số nhận giá trị dương với mọi $x \neq 0$ và $\lim_{x \to 0} x^2 = 0$. Do vậy $\lim_{x \to 0} \frac{x+1}{x^2} = +\infty$.
» Ví dụ 10. Tính $\lim_{x \to 1^+} \frac{1}{x(1-x)}$ và $\lim_{x \to 1^-} \frac{1}{x(1-x)}$.
Giải
Viết $\frac{1}{x(1-x)} = \frac{1}{x} \cdot \frac{1}{1-x}$, ta có $\lim_{x \to 1^+} \frac{1}{x} = 1 > 0$. hơn nữa $\lim_{x \to 1^+} \frac{1}{1-x} = -\infty$ do $1-x < 0$ khi $x > 1$.
Áp dụng quy tắc tìm giới hạn của tích, ta được $\lim_{x \to 1^+} \frac{1}{x(1-x)} = -\infty$.
Lí luận tương tự, ta có $\lim_{x \to 1^-} \frac{1}{x(1-x)} = +\infty$.
---
*117*

