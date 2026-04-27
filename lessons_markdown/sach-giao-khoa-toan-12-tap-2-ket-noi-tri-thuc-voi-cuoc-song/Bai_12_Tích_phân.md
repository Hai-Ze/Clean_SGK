# Bai 12 Tích phân

================================================================================

### c) Nguyên hàm của hàm số mũ

#### HĐ7. Khám phá nguyên hàm của hàm số mũ

a) Tính đạo hàm của các hàm số sau và nêu kết quả tương ứng vào bảng dưới đây.
<table><tr><td>$F(x)$</td><td>$e^x$</td><td>$\frac{a^x}{\ln a} (0 < a \neq 1)$</td></tr><tr><td>$F'(x)$</td><td>?</td><td>?</td></tr></table>
b) Sử dụng kết quả ở câu a, tìm nguyên hàm của các hàm số cho trong bảng dưới đây.
<table><tr><td>$f(x)$</td><td>$e^x$</td><td>$a^x (0 < a \neq 1)$</td></tr><tr><td>$\int f(x) dx$</td><td>?</td><td>?</td></tr></table>
Từ kết quả của HĐ7, ta có
$$
\bullet \int e^x dx = e^x + C.
$$

$$
\bullet \int a^x dx = \frac{a^x}{\ln a} + C (0 < a \neq 1).
$$

#### Ví dụ 8. Tìm:

a) $\int 2^x dx$;

b) $\int \frac{1}{3^x} dx$;

c) $\int (2e^x - 5^x) dx$.

Giải
a) $\int 2^x dx = \frac{2^x}{\ln 2} + C$.

b) $\int \frac{1}{3^x} dx = \int \left(\frac{1}{3}\right)^x dx = \frac{\left(\frac{1}{3}\right)^x}{\ln \frac{1}{3}} + C = -\frac{1}{3^x \ln 3} + C$.

c) $\int (2e^x - 5^x) dx = 2\int e^x dx - \int 5^x dx = 2e^x - \frac{5^x}{\ln 5} + C$.

#### Lpolation tập 7. Tìm:

a) $\int 4^x dx$;

b) $\int \frac{1}{e^x} dx$;

c) $\int \left(2 \cdot 3^x - \frac{1}{3} \cdot 7^x\right) dx$.

Ta tổng kết lại bảng nguyên hàm của một số hàm số thường gặp như sau.
<table><tr><td>$\int 0 dx = C$</td><td>$\int 1 dx = x + C$</td></tr><tr><td>$\int x^\alpha dx = \frac{x^{\alpha+1}}{\alpha+1} + C (\alpha \neq -1)$</td><td>$\int \frac{1}{x} dx = \ln|x| + C$</td></tr><tr><td>$\int e^x dx = e^x + C$</td><td>$\int a^x dx = \frac{a^x}{\ln a} + C (0 < a \neq 1)$</td></tr><tr><td>$\int \cos x dx = \sin x + C$</td><td>$\int \sin x dx = -\cos x + C$</td></tr><tr><td>$\int \frac{1}{\sin^2 x} dx = -\cot x + C$</td><td>$\int \frac{1}{\cos^2 x} dx = \tan x + C$</td></tr></table>
---
*10*

Dựa vào bảng nguyên hàm của các hàm số thường gặp và tính chất cơ bản của nguyên hàm, ta có thể tìm được nguyên hàm của nhiều hàm số khác.
## BÀI TẬP

- 4.1. Trong mỗi trường hợp sau, hàm số $F(x)$ có là một nguyên hàm của hàm số $f(x)$ trên khoảng tương ứng không? Vì sao?
$$
\text{a) } F(x) = x \ln x \text{ và } f(x) = 1 + \ln x \text{ trên khoảng } (0; +\infty);
$$

$$
\text{b) } F(x) = e^{\sin x} \text{ và } f(x) = e^{\cos x} \text{ trên } \mathbb{R}.
$$

- 4.2. Tìm nguyên hàm của các hàm số sau:
$$
\text{a) } f(x) = 3x^2 + 2x - 1;
$$

$$
\text{c) } f(x) = (2x + 1)^2;
$$

$$
\text{b) } f(x) = x^3 - x;
$$

$$
\text{d) } f(x) = \left(2x - \frac{1}{x}\right)^2.
$$

- 4.3. Tìm:
$$
\text{a) } \int \left( 3\sqrt{x} + \frac{1}{\sqrt[3]{x}} \right) dx;
$$

$$
\text{b) } \int \sqrt{x} (7x^2 - 3) dx \ (x > 0);
$$

$$
\text{c) } \int \frac{(2x + 1)^2}{x^2} dx;
$$

$$
\text{d) } \int \left( 2^x + \frac{3}{x^2} \right) dx.
$$

- 4.4. Tìm:
$$
\text{a) } \int \left( 2 \cos x - \frac{3}{\sin^2 x} \right) dx;
$$

$$
\text{b) } \int 4 \sin^2 \frac{x}{2} dx;
$$

$$
\text{c) } \int \left( \sin \frac{x}{2} - \cos \frac{x}{2} \right)^2 dx;
$$

$$
\text{d) } \int \left( x + \tan^2 x \right) dx.
$$

- 4.5. Cho hàm số $y = f(x)$ xác định trên khoảng $(0; +\infty)$. Biết rằng, $f'(x) = 2x + \frac{1}{x^2}$ với mọi $x \in (0; +\infty)$ và $f(1) = 1$. Tính giá trị $f(4)$.
- 4.6. Cho hàm số $y = f(x)$ có đồ thị là $(C)$. Xét điểm $M(x; f(x))$ thay đổi trên $(C)$. Biết rằng, hệ số góc của tiếp tuyến của đồ thị $(C)$ tại $M$ là $k_M = (x - 1)^2$ và điểm $M$ trùng với gốc toạ độ khi nó nằm trên trục tung. Tìm biểu thức $f(x)$.
- 4.7. Một viên đạn được bắn thẳng đứng lên trên từ mặt đất. Giả sử tại thời điểm $t$ giây (coi $t = 0$ là thời điểm viên đạn được bắn lên), vận tốc của nó được cho bởi $v(t) = 160 - 9,8t$ (m/s). Tìm độ cao của viên đạn (tính từ mặt đất):
$$
\text{a) Sau } t = 5 \text{ giây;}
$$

$$
\text{b) Khi nó đạt độ cao lớn nhất (làm tròn kết quả đến chữ số thập phân thứ nhất).}
$$

---
*11*

Bài 12
TÍCH PHÂN
## THUẬT NGỮ

- Tích phân
- Cận tích phân
- Hàm số dưới dấu tích phân
## KIỂN THỨC, KĨ NĂNG

- nhận biết định nghĩa và các tính chất của tích phân.
- Tính tích phân trong những trường hợp đơn giản.
- Vận dụng tích phân để giải một số bài toán liên quan đến thực tiễn.
Một ô tô đang chạy với vận tốc 20 m/s thì người lái đạp phanh. Sau khi đạp phanh, ô tô chuyển động chậm dần đều với vận tốc $v(t) = -40t + 20$ (m/s), trong đó $t$ là thời gian tính bằng giây kể từ lúc đạp phanh. Hỏi từ lúc đạp phanh đến khi stop, ô tô còn di chuyển bao nhiêu mét?
## 1. KHÁI NIỆM TÍCH PHÂN

## a) Diện tích hình thang cong

## Hình thang cong

Hình phẳng giới hạn bởi đồ thị $y = f(x)$, trục hoành và hai đường thẳng $x = a, x = b$ ($a < b$), trong đó $f(x)$ là hàm liên tục không âm trên đoạn $[a; b]$, gọi là một hình thang cong.
Ví dụ 1. Những hình phẳng được tô màu dưới đây có phải là hình thang cong không?
> *Hình 4.4*

## Giải

Hình 4.4a là hình thang cong giới hạn bởi đồ thị $y = x^2$, trục hoành và hai đường thẳng $x = 1, x = 2$.
Hình 4.4b là hình thang cong giới hạn bởi đồ thị $y = x^3$, trục hoành và hai đường thẳng $x = 0, x = 1$.
---
*12*

## H01. Diện tích của hình thang

Kí hiệu $T$ là hình thang vuông giới hạn bởi đường thẳng $y = x + 1$, trục hoành và hai đường thẳng $x = 1, x = t$ ($1 \le t \le 4$) (H.4.3).
- a) Tính diện tích $S$ của $T$ khi $t = 4$.
- b) Tính diện tích $S(t)$ của $T$ khi $t \in [1; 4]$.
- c) Chứng minh rằng $S(t)$ là một nguyên hàm của hàm số $f(t) = t + 1, t \in [1; 4]$ và diện tích $S = S(4) - S(1)$.
> *Hình 4.3*

## H02. Diện tích của hình thang cong

Xét hình thang cong giới hạn bởi đồ thị $y = x^2$, trục hoành và hai đường thẳng $x = 1, x = 2$.
Ta muốn tính diện tích $S$ của hình thang cong này.
- a) Với mỗi $x \in [1; 2]$, gọi $S(x)$ là diện tích phần hình thang cong đã cho nằm giữa hai đường thẳng vuông góc với trục Ox tại điểm có hoành độ bằng 1 và $x$ (H.4.5).
Cho $h > 0$ sao cho $x + h < 2$. So sánh hiệu $S(x + h) - S(x)$ với diện tích hai hình chữ nhật $MNPQ$ và $MNEF$ (H.4.6). Từ đó suy ra
$$
0 \le \frac{S(x+h) - S(x)}{h} - x^2 \le 2xh + h^2.
$$

- b) Cho $h < 0$ sao cho $x + h > 1$. Tương tự phần a, đánh giá hiệu $S(x) - S(x + h)$ và từ đó suy ra
$$
2xh + h^2 \le \frac{S(x+h) - S(x)}{h} - x^2 \le 0.
$$

- c) Từ kết quả phần a và phần b, suy ra với mọi $h \ne 0$, ta có
$$
\left| \frac{S(x+h) - S(x)}{h} - x^2 \right| \le 2x|h| + h^2.
$$

Từ đó chứng minh $S'(x) = x^2, x \in (1; 2)$.
Người ta chứng minh được $S'(1) = 1, S'(2) = 4$, tức là $S(x)$ là một nguyên hàm của $x^2$ trên $[1; 2]$.
- d) Từ kết quả của phần c, ta có $S(x) = \frac{x^3}{3} + C$. Sử dụng điều này với lưu ý $S(1) = 0$ và diện tích cần tính $S = S(2)$, hãy tính $S$.
> *Hình 4.5*

> *Hình 4.6*

Gọi $F(x)$ là một nguyên hàm tuỳ ý của $f(x) = x^2$ trên $[1; 2]$. Hãy so sánh $S$ và $F(2) - F(1)$.
Tổng quát, ta có:
---
*13*

## Định lí 1

Nếu hàm số $f(x)$ liên tục và không âm trên đoạn $[a; b]$, thì diện tích $S$ của hình thang cong giới hạn bởi đồ thị $y = f(x)$, trục hoành và hai đường thẳng $x = a, x = b$ là $S = F(b) - F(a)$, trong đó $F(x)$ là một nguyên hàm của hàm số $f(x)$ trên đoạn $[a; b]$.
> *Hình 4.7*

Ví dụ 2. Tính diện tích $S$ của hình thang cong giới hạn bởi đồ thị hàm số $y = f(x) = x^3$, trục hoành và hai đường thẳng $x = 1, x = 2$.
Giải (H.4.8)
Một nguyên hàm của hàm số $f(x) = x^3$ là $F(x) = \frac{x^4}{4}$.
Do đó, diện tích của hình thang cong cần tính là
$$
S = F(2) - F(1) = \frac{2^4}{4} - \frac{1^4}{4} = \frac{15}{4}.
$$

> *Hình 4.8*

## b) Định nghĩa tích phân

HĐ3. NHận biết khái niệm tích phân
Giả sử $f(x)$ là hàm số liên tục trên đoạn $[a; b]$, $F(x)$ và $G(x)$ là hai nguyên hàm tuỳ ý của $f(x)$ trên đoạn $[a; b]$. Chứng minh rằng $F(b) - F(a) = G(b) - G(a)$.
Từ đó, ta có định nghĩa sau:
Chú ý $G(x) = F(x) + C$, $C$ là hằng số.
Cho $f(x)$ là hàm số liên tục trên đoạn $[a; b]$. Nếu $F(x)$ là một nguyên hàm của hàm số $f(x)$ trên đoạn $[a; b]$ thì hiệu số $F(b) - F(a)$ được gọi là **tích phân** từ $a$ đến $b$ của hàm số $f(x)$, kí hiệu là $\int_a^b f(x) dx$.
### Chú ý

a) Hiệu $F(b) - F(a)$ thường được kí hiệu là $F(x)|_a^b$.
Như vậy
$$
\int_a^b f(x) dx = F(x)|_a^b.
$$

b) Ta gọi $\int_a^b$ là dấu tích phân, $a$ là **cận dưới**, $b$ là **cận trên**, $f(x)dx$ là biểu thức dưới dấu tích phân và $f(x)$ là hàm số dưới dấu tích phân.
c) Trong trường hợp $a = b$ hoặc $a > b$, ta quy ước:
$$
\int_a^b f(x) dx = 0; \int_a^b f(x) dx = -\int_b^a f(x) dx.
$$

Tích phân không phụ thuộc vào cách kí hiệu biến:
$$
\int_a^b f(x) dx = \int_a^b f(t) dt = \int_a^b f(u) du.
$$

---
*14*

### Ví dụ 3. Tính:

a) $\int_{-1}^{3} x^2 dx$;

b) $\int_{0}^{\frac{\pi}{6}} \cos t dt$;

c) $\int_{0}^{\frac{\pi}{4}} \frac{du}{\cos^2 u}$;

d) $\int_{1}^{2} 2^x dx$.

Giải
a) $\int_{-1}^{3} x^2 dx = \frac{x^3}{3} \Big|_{-1}^{3} = \frac{1}{3} [3^3 - (-1)^3] = \frac{28}{3}$.

b) $\int_{0}^{\frac{\pi}{6}} \cos t dt = \sin t \Big|_{0}^{\frac{\pi}{6}} = \sin \frac{\pi}{6} - \sin 0 = \frac{1}{2}$.

c) $\int_{0}^{\frac{\pi}{4}} \frac{du}{\cos^2 u} = \tan u \Big|_{0}^{\frac{\pi}{4}} = \tan \frac{\pi}{4} - \tan 0 = 1 - 0 = 1$.

d) $\int_{1}^{2} 2^x dx = \frac{2^x}{\ln 2} \Big|_{1}^{2} = \frac{2^2}{\ln 2} - \frac{2^1}{\ln 2} = \frac{2}{\ln 2}$.

### Lpolation tập 1. Tính:

a) $\int_{0}^{1} e^x dx$;

b) $\int_{1}^{e} \frac{1}{x} dx$;

c) $\int_{0}^{\frac{\pi}{2}} \sin x dx$;

d) $\int_{\frac{\pi}{6}}^{\frac{\pi}{3}} \frac{dx}{\sin^2 x}$.

Từ Định lí 1 và định nghĩa tích phân, ta có
Ý nghĩa hình học của tích phân:
Nếu hàm số $f(x)$ liên tục và không âm trên đoạn $[a; b]$, thì tích phân $\int_{a}^{b} f(x) dx$ là diện tích $S$ của hình thang cong giới hạn bởi đồ thị $y = f(x)$, trục hoành và hai đường thẳng $x = a$, $x = b$ (H.4.9). Vậy
$$
S = \int_{a}^{b} f(x) dx.
$$

> *Hình 4.9*

### Ví dụ 4. Sử dụng ý nghĩa hình học của tích phân, tính:

a) $\int_{0}^{1} (x + 1) dx$;

b) $\int_{-1}^{1} \sqrt{1 - x^2} dx$.

Giải
- a) Tích phân cần tính là diện tích của hình thang vuông $OABC$, có đáy nhỏ $OC = 1$, đáy lớn $AB = 2$ và đường cao $OA = 1$ (H.4.10). Do đó:
$$
\int_{0}^{1} (x + 1) dx = S_{OABC} = \frac{1}{2} (OC + AB) \cdot OA = \frac{1}{2} (1 + 2) \cdot 1 = \frac{3}{2}.
$$

> *Hình 4.10*

---
*15*

- b) Ta có $y = \sqrt{1-x^2}$ là phương trình halfa phía trên trục hoành của đường tròn tâm tại gốc toạ độ O và bán kính 1. Do đó, tích phân cần tính là diện tích halfa phía trên trục hoành của hình tròn tương ứng (H.4.11).
$$
\text{Vậy } \int_{-1}^{1} \sqrt{1-x^2} \, dx = \frac{\pi}{2}.
$$

> *Hình 4.11*

L induy tập 2. Sử dụng ý nghĩa hình học của tích phân, tính:
$$
\text{a) } \int_{1}^{3} (2x + 1) \, dx;
$$

$$
\text{b) } \int_{-2}^{2} \sqrt{4-x^2} \, dx.
$$

Lưu ý $v(t) = s'(t)$.
Vận dụng 1. Giải quyết bài toán ở tình huống mở đầu.
## 2. TÍNH CHẤT CỦA TÍCH PHÂN

H04. NHận biết tính chất của tích phân
Tính và so sánh:
$$
\text{a) } \int_{0}^{1} 2x \, dx \text{ và } 2 \int_{0}^{1} x \, dx;
$$

$$
\text{b) } \int_{0}^{1} (x^2 + x) \, dx \text{ và } \int_{0}^{1} x^2 \, dx + \int_{0}^{1} x \, dx;
$$

$$
\text{c) } \int_{0}^{3} x \, dx \text{ và } \int_{0}^{1} x \, dx + \int_{1}^{3} x \, dx.
$$

Tính chất của tích phân:
Cho $f(x)$, $g(x)$ là các hàm số liên tục trên đoạn $[a; b]$. Khi đó, ta có
$$
1) \int_{a}^{b} k f(x) \, dx = k \int_{a}^{b} f(x) \, dx \quad (k \text{ là hằng số});
$$

$$
2) \int_{a}^{b} [f(x) + g(x)] \, dx = \int_{a}^{b} f(x) \, dx + \int_{a}^{b} g(x) \, dx;
$$

$$
3) \int_{a}^{b} [f(x) - g(x)] \, dx = \int_{a}^{b} f(x) \, dx - \int_{a}^{b} g(x) \, dx;
$$

$$
4) \int_{a}^{b} f(x) \, dx = \int_{a}^{c} f(x) \, dx + \int_{c}^{b} f(x) \, dx \quad (a < c < b).
$$

---
*16*

