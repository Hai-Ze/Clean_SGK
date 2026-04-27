# Bai 32 Các quy tắc tính đạo hàm

================================================================================

## Em có biết?

Giả sử $y$ là một đại lượng phụ thuộc vào một đại lượng thay đổi $x$ khác. Khi đó, $y$ là một hàm số của $x$ và ta viết $y = f(x)$. Nếu $x$ thay đổi từ $x_1$ đến $x_2$ thì sự thay đổi của $x$ (còn gọi là số gia của $x$) là $\Delta x = x_2 - x_1$ và sự thay đổi tương ứng của $y$ là $\Delta y = f(x_2) - f(x_1)$.
Tỉ số $\frac{\Delta y}{\Delta x} = \frac{f(x_2) - f(x_1)}{x_2 - x_1}$ gọi là tốc độ thay đổi trung bình của $y$ đối với $x$ trên đoạn $[x_1; x_2]$. Global hạn của tỉ số này khi $x_2 \to x_1$ (hay khi $\Delta x \to 0$) gọi là tốc độ thay đổi tức thời của $y$ đối với $x$ tại $x = x_1$.
Như vậy, đạo hàm $f'(a)$ là tốc độ thay đổi tức thời của đại lượng $y = f(x)$ đối với $x$ tại $x = a$.
Nói riêng ở trong kinh tế, nếu $C(x)$ là tổng chi phí khi sản xuất $x$ đơn vị hàng hoá nào đó và $R(x)$ là số tiền thu được khi bán $x$ đơn vị hàng hoá đó thì $P(x) = R(x) - C(x)$ là phần lợi nhuận ứng với $x$ đơn vị hàng hoá. Các nhà kinh tế gọi tốc độ thay đổi tức thời của chi phí theo số lượng sản phẩm được sản xuất là chi phí biên:
$$
mc(x) = \lim_{\Delta x \to 0} \frac{\Delta C}{\Delta x} = C'(x).
$$

Lấy $\Delta x = 1$ và với số nguyên dương $n$ đủ lớn (để $\Delta x$ tương đối nhỏ so với $n$), ta có:
$$
C'(n) \approx C(n+1) - C(n).
$$

Vì vậy, chi phí biên để sản xuất $n$ đơn vị sản phẩm là chi phí sản xuất một đơn vị sản phẩm tiếp theo (đơn vị sản phẩm thứ $n+1$). Tương tự, lợi nhuận biên khi sản xuất $n$ đơn vị sản phẩm là phần lợi nhuận thu được khi sản xuất đơn vị sản phẩm tiếp theo. Để tối đa hoá lợi nhuận, công ty sẽ tiếp tục sản xuất khi $x$ chưa đạt đến điểm $x_0$ mà ở đó lợi nhuận biên bằng 0. Khi $x < x_0$, lợi nhuận biên dương và do đó lợi nhuận có thể tăng khi tiếp tục sản xuất. Khi $x > x_0$, lợi nhuận biên âm và lợi nhuận có thể được giữ ở mức cao hơn nếu sản xuất ít đi.
(Theo Stewart, Calculus, Nhà xuất bản Cengage Learning)
---
*87*

Bài 32
CÁC QUY TẮC TÍNH ĐẠO HÀM
## THUẬT NGỮ

- Đạo hàm của tổng, hiệu
- Đạo hàm của tích, thương
- Đạo hàm của hàm số hợp
- Đạo hàm của các hàm số sơ cấp cơ bản
## KIẾN THỨC, KĨ NĂNG

- Tính đạo hàm của một số hàm số sơ cấp cơ bản.
- Sử dụng các công thức tính đạo hàm của tổng, hiệu, tích, thương các hàm số và đạo hàm của hàm số hợp.
- Vận dụng các quy tắc đạo hàm để giải quyết một số bài toán thực tiễn.
Một vật được phóng theo phương thẳng đứng lên trên từ mặt đất với vận tốc ban đâu $v_0 = 20$ m/s. Trong Vật lí, ta biết rằng khi bỏ qua sức cản của không khí, độ cao $h$ so với mặt đất (tính bằng mét) của vật tại thời điểm $t$ (giây) sau khi ném được cho bởi công thức sau:
$$
h = v_0 t - \frac{1}{2} g t^2,
$$

trong đó $v_0$ là vận tốc ban đâu của vật, $g = 9,8$ m/s² là gia tốc rơi tự do. Hãy tính vận tốc của vật khi nó đạt độ cao cực đại và khi nó chậm đất.
> *Hình 9.7*

## 1. ĐẠO HÀM CỦA MỘT SỐ HÀM SỐ THƯỜNG GẬP

### a) Đạo hàm của hàm số $y = x^n$ ($n \in \mathbb{N}^*$)

HĐ1. NHận biết đạo hàm của hàm số $y = x^n$
- a) Tính đạo hàm của hàm số $y = x^3$ tại điểm $x$ bất kì.
- b) Dự đoán công thức đạo hàm của hàm số $y = x^n$ ($n \in \mathbb{N}^*$).
$(x)' = 1; (x^2)' = 2x.$

Hàm số $y = x^n$ ($n \in \mathbb{N}^*$) có đạo hàm trên $\mathbb{R}$ và $(x^n)' = nx^{n-1}$.
### b) Đạo hàm của hàm số $y = \sqrt{x}$

HĐ2. Dùng định nghĩa, tính đạo hàm của hàm số $y = \sqrt{x}$ tại điểm $x > 0$.
Hàm số $y = \sqrt{x}$ có đạo hàm trên khoảng $(0; +\infty)$ và $(\sqrt{x})' = \frac{1}{2\sqrt{x}}$.
Ví dụ 1. Tính đạo hàm của hàm số $y = \sqrt{x}$ tại các điểm $x = 4$ và $x = \frac{1}{4}$.
Giải
Với mọi $x \in (0; +\infty)$, ta có $y' = \frac{1}{2\sqrt{x}}$. Do đó $y'(4) = \frac{1}{2\sqrt{4}} = \frac{1}{4}$ và $y'\left(\frac{1}{4}\right) = \frac{1}{2\sqrt{\frac{1}{4}}} = 1$.
---
*88*

## 2. ĐẠO HÀM CỦA TỔNG, HIỆU, TÍCH, THƯƠNG

### H03. NHận biết quy tắc đạo hàm của tổng

a) Dùng định nghĩa, tính đạo hàm của hàm số $y = x^3 + x^2$ tại điểm $x$ bất kỉ.
b) So sánh: $(x^3 + x^2)'$ và $(x^3)' + (x^2)'$.
Giả sử các hàm số $u = u(x)$, $v = v(x)$ có đạo hàm trên khoảng $(a; b)$. Khi đó
$$
(u + v)' = u' + v';
$$

$$
(u - v)' = u' - v';
$$

$$
(uv)' = u'v + uv';
$$

$$
\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2} \quad (v = v(x) \neq 0).
$$

#### Chú ý

- Quy tắc đạo hàm của tổng, hiệu có thể áp dụng cho tổng, hiệu của hai hay nhiều hàm số.
- Với $k$ là một hằng số, ta có: $(ku)' = ku'$.
- Đạo hàm của hàm số nghịch đạo: $\left(\frac{1}{v}\right)' = -\frac{v'}{v^2} \quad (v = v(x) \neq 0)$.
### Ví dụ 2. Tính đạo hàm của các hàm số sau:

$$
\text{a) } y = \frac{1}{3}x^3 - x^2 + 2x + 1;
$$

$$
\text{b) } y = \frac{2x + 1}{x - 1}.
$$

####

$$
\begin{aligned} \text{a) Ta có: } y' &= \frac{1}{3}(x^3)' - (x^2)' + 2(x)' + 1' \\ &= \frac{1}{3} \cdot 3x^2 - 2x + 2 \\ &= x^2 - 2x + 2. \end{aligned}
$$

b) Với mọi $x \neq 1$, ta có:
$$
\begin{aligned} y' &= \frac{(2x + 1)'(x - 1) - (2x + 1)(x - 1)}{(x - 1)^2} \\ &= \frac{2(x - 1) - (2x + 1)}{(x - 1)^2} = -\frac{3}{(x - 1)^2}. \end{aligned}
$$

### Ví dụ 3. bài toán trong tình huống mở đầu.

####

Phương trình chuyển động của vật là $h = v_0 t - \frac{1}{2}gt^2$.
Vận tốc của vật tại thời điểm $t$ được cho bởi $v(t) = h' = v_0 - gt$.
Vật đạt độ cao cực đại tại thời điểm $t_1 = \frac{v_0}{g}$, tại đó vận tốc bằng $v(t_1) = v_0 - gt_1 = 0$.
Vật catch đất tại thời điểm $t_2$ mà $h(t_2) = 0$ nên ta có:
$$
v_0 t_2 - \frac{1}{2} g t_2^2 = 0 \Leftrightarrow t_2 = 0 \text{ (loại) và } t_2 = \frac{2v_0}{g}.
$$

---
*89*

Khi cham đất, vận tốc của vật là $v(t_2) = v_0 - gt_2 = -v_0 = -20$ (m/s).
Dấu âm của $v(t_2)$ thể hiện độ cao của vật giảm với vận tốc 20 m/s (tức là chiều chuyển động của vật ngược với chiều dương đã chọn).
## Luyên tập 1. Tính đạo hàm của các hàm số sau:

a) $y = \frac{\sqrt{x}}{x+1}$;

b) $y = (\sqrt{x} + 1)(x^2 + 2)$.

## 3. ĐẠO HÀM CỦA HÀM SỐ HỢP

## a) Khái niệm hàm số hợp

Diện tích của một chiếc đĩa kim loại hình tròn bán kính $r$ được cho bởi $S = \pi r^2$. Bán kính $r$ thay đổi theo nhiệt độ $t$ của chiếc đĩa, tức là $r = r(t)$. Khi đó, diện tích của chiếc đĩa phụ thuộc nhiệt độ $S = S(t) = \pi(r(t))^2$. Ta nói $S(t)$ là hàm số hợp của hàm $S = \pi r^2$ với $r = r(t)$.
Giả sử $u = g(x)$ là hàm số xác định trên khoảng $(a; b)$, có tập giá trị chứa trong khoảng $(c; d)$ và $y = f(u)$ là hàm số xác định trên khoảng $(c; d)$. Hàm số $y = f(g(x))$ được gọi là hàm số hợp của hàm số $y = f(u)$ với $u = g(x)$.
## Ví dụ 4. Biểu diễn hàm số $y = (2x + 1)^{10}$ dưới dạng hàm số hợp.

Giải
Hàm số $y = (2x + 1)^{10}$ là hàm số hợp của hàm số $y = u^{10}$ với $u = 2x + 1$.
## b) Đạo hàm của hàm số hợp

## HĐ4. NHận biết quy tắc đạo hàm của hàm số hợp

Cho các hàm số $y = u^2$ và $u = x^2 + 1$.
a) Viết công thức của hàm số hợp $y = (u(x))^2$ theo biến $x$.
b) Tính và so sánh: $y'(x)$ và $y'(u) \cdot u'(x)$.
Nếu hàm số $u = g(x)$ có đạo hàm $u'_x$ tại $x$ và hàm số $y = f(u)$ có đạo hàm $y'_u$ tại $u$ thì hàm số hợp $y = f(g(x))$ có đạo hàm $y'_x$ tại $x$ là
$$
y'_{x} = y'_{u} \cdot u'_{x}.
$$

## Ví dụ 5. Tính đạo hàm của hàm số $y = \sqrt{x^2 + 1}$.

Giải
Đặt $u = x^2 + 1$ thì $y = \sqrt{u}$ và $y'_{u} = \frac{1}{2\sqrt{u}}$, $u'_{x} = 2x$.
---
*90*

Theo công thức đạo hàm của hàm số hợp, ta có: $y'_{x} = y'_{u} \cdot u'_{x} = \frac{2x}{2\sqrt{x^2+1}} = \frac{x}{\sqrt{x^2+1}}$. Vậy đạo hàm của hàm số đã cho là $y' = \frac{x}{\sqrt{x^2+1}}$.
Trong thực hành, ta thường trình bày ngắn gone như sau:
$$
y' = \left(\sqrt{x^2+1}\right)' = \frac{\left(x^2+1\right)'}{2\sqrt{x^2+1}} = \frac{2x}{2\sqrt{x^2+1}} = \frac{x}{\sqrt{x^2+1}}.
$$

Lpolation tập 2. Tính đạo hàm của các hàm số sau:
a) $y = (2x - 3)^{10}$;

b) $y = \sqrt{1-x^2}$.

## 4. ĐẠO HÀM CỦA HÀM SỐ LƯỢNG GIÁC

a) Đạo hàm của hàm số $y = \sin x$
H05. Xây dựng công thức tính đạo hàm của hàm số $y = \sin x$
- a) Với $h \neq 0$, biến đổi hiệu $\sin(x+h) - \sin x$ thành tích.
- b) Sử dụng đẳng thức giới hạn $\lim_{h \to 0} \frac{\sin h}{h} = 1$ và kết quả của câu a, tính đạo hàm của hàm số $y = \sin x$ tại điểm $x$ bằng định nghĩa.
- Hàm số $y = \sin x$ có đạo hàm trên $\mathbb{R}$ và $(\sin x)' = \cos x$.
- Đối với hàm số hợp $y = \sin u$, với $u = u(x)$, ta có: $(\sin u)' = u' \cdot \cos u$.
Ví dụ 6. Tính đạo hàm của hàm số $y = \sin\left(2x + \frac{\pi}{8}\right)$.
Giải
Ta có: $y' = \left(2x + \frac{\pi}{8}\right)' \cdot \cos\left(2x + \frac{\pi}{8}\right) = 2\cos\left(2x + \frac{\pi}{8}\right)$.

Lpolation tập 3. Tính đạo hàm của hàm số $y = \sin\left(\frac{\pi}{3} - 3x\right)$.
b) Đạo hàm của hàm số $y = \cos x$
H06. Xây dựng công thức tính đạo hàm của hàm số $y = \cos x$
Bằng cách viết $y = \cos x = \sin\left(\frac{\pi}{2} - x\right)$, tính đạo hàm của hàm số $y = \cos x$.
- Hàm số $y = \cos x$ có đạo hàm trên $\mathbb{R}$ và $(\cos x)' = -\sin x$.
- Đối với hàm số hợp $y = \cos u$, với $u = u(x)$, ta có: $(\cos u)' = -u' \cdot \sin u$.
Ví dụ 7. Tính đạo hàm của hàm số $y = \cos\left(4x - \frac{\pi}{3}\right)$.
Giải
Ta có: $y' = -\left(4x - \frac{\pi}{3}\right)' \cdot \sin\left(4x - \frac{\pi}{3}\right) = -4\sin\left(4x - \frac{\pi}{3}\right)$.

---
*91*

- Luyên tập 4. Tính đạo hàm của hàm số $y = 2\cos\left(\frac{\pi}{4} - 2x\right)$.
- c) Đạo hàm của các hàm số $y = \tan x$ và $y = \cot x$
- HĐ7. Xây dựng công thức tính đạo hàm của các hàm số $y = \tan x$ và $y = \cot x$
a) Bằng cách viết $y = \tan x = \frac{\sin x}{\cos x}$ ($x \neq \frac{\pi}{2} + k\pi, k \in \mathbb{Z}$), tính đạo hàm của hàm số $y = \tan x$.
b) Sử dụng đằng thức $\cot x = \tan\left(\frac{\pi}{2} - x\right)$ với $x \neq k\pi$ ($k \in \mathbb{Z}$), tính đạo hàm của hàm số $y = \cot x$.
- Hàm số $y = \tan x$ có đạo hàm tại mọi $x \neq \frac{\pi}{2} + k\pi$ ($k \in \mathbb{Z}$) và $(\tan x)' = \frac{1}{\cos^2 x}$.
- Hàm số $y = \cot x$ có đạo hàm tại mọi $x \neq k\pi$ ($k \in \mathbb{Z}$) và $(\cot x)' = -\frac{1}{\sin^2 x}$.
- Đối với các hàm số hợp $y = \tan u$ và $y = \cot u$, với $u = u(x)$, ta có
$$
(\tan u)' = \frac{u'}{\cos^2 u}; (\cot u)' = -\frac{u'}{\sin^2 u} \text{ (giả thiết } \tan u \text{ và } \cot u \text{ có nghĩa).}
$$

- Ví dụ 8. Tính đạo hàm của hàm số $y = \tan\left(2x + \frac{\pi}{4}\right)$.
Giải
$$
\text{Ta có: } y' = \frac{\left(2x + \frac{\pi}{4}\right)'}{\cos^2\left(2x + \frac{\pi}{4}\right)} = \frac{2}{\cos^2\left(2x + \frac{\pi}{4}\right)}.
$$

- Luyên tập 5. Tính đạo hàm của hàm số $y = 2\tan^2 x + 3\cot\left(\frac{\pi}{3} - 2x\right)$.
- Vận dụng 1. Một vật chuyển động có phương trình $s(t) = 4\cos\left(2\pi t - \frac{\pi}{8}\right)$ (m), với $t$ là thời gian tính bằng giây. Tính vận tốc của vật khi $t = 5$ giây (làm tròn kết quả đến chữ số thập phân thứ nhất).
## 5. ĐẠO HÀM CỦA HÀM SỐ MỮ VÀ HÀM SỐ LÔGARIT

- a) Goi hạn liên quan đến hàm số mũ và hàm số lôgarit
- HĐ8. Goi hạn cơ bản của hàm số mũ và hàm số lôgarit
a) Sử dụng phép đổi biến $t = \frac{1}{x}$, tìm giới hạn $\lim_{x \to 0} (1+x)^{\frac{1}{x}}$.
b) Với $y = (1+x)^{\frac{1}{x}}$, tính $\ln y$ và tìm giới hạn của $\lim_{x \to 0} \ln y$.
c) Đặt $t = e^x - 1$. Tính $x$ theo $t$ và tìm giới hạn $\lim_{x \to 0} \frac{e^x - 1}{x}$.
Nhận xét. Ta có các giới hạn sau:
$$
\lim_{x \to 0} (1+x)^{\frac{1}{x}} = e;
$$

$$
\lim_{x \to 0} \frac{\ln(1+x)}{x} = 1;
$$

$$
\lim_{x \to 0} \frac{e^x - 1}{x} = 1.
$$

$$
\lim_{t \to +\infty} \left(1 + \frac{1}{t}\right)^t = e.
$$

$$
\lim_{t \to -\infty} \left(1 + \frac{1}{t}\right)^t = e.
$$

---
*92*

## b) Đạo hàm của hàm số mũ

### HĐ9. Xây dựng công thức tính đạo hàm của hàm số mũ

- a) Sử dụng giới hạn $\lim_{h \to 0} \frac{e^h - 1}{h} = 1$ và đằng thức $e^{x+h} - e^x = e^x(e^h - 1)$, tính đạo hàm của hàm số $y = e^x$ tại $x$ bằng định nghĩa.
- b) Sử dụng đằng thức $a^x = e^{x \ln a}$ ($0 < a \neq 1$), hãy tính đạo hàm của hàm số $y = a^x$.
- Hàm số $y = e^x$ có đạo hàm trên $\mathbb{R}$ và $(e^x)' = e^x$. Đối với hàm số hợp $y = e^u$, với $u = u(x)$, ta có: $(e^u)' = e^u \cdot u'$.
- Hàm số $y = a^x$ ($0 < a \neq 1$) có đạo hàm trên $\mathbb{R}$ và $(a^x)' = a^x \ln a$. Đối với hàm số hợp $y = a^u$, với $u = u(x)$, ta có: $(a^u)' = a^u \cdot u' \cdot \ln a$.
### Ví dụ 9. Tính đạo hàm của hàm số $y = 2^{x^2-x}$.

Giải
$$
\text{Ta có: } y' = 2^{x^2-x} \cdot (x^2 - x)' \cdot \ln 2 = 2^{x^2-x} (2x - 1) \ln 2.
$$

### Lpolation tập 6. Tính đạo hàm của các hàm số sau:

a) $y = e^{x^2-x}$;

b) $y = 3^{\sin x}$.

## c) Đạo hàm của hàm số lôgarit

### HĐ10. Xây dựng công thức tính đạo hàm của hàm số lôgarit

- a) Sử dụng giới hạn $\lim_{t \to 0} \frac{\ln(1+t)}{t} = 1$ và đằng thức $\ln(x+h) - \ln x = \ln\left(\frac{x+h}{x}\right) = \ln\left(1+\frac{h}{x}\right)$, tính đạo hàm của hàm số $y = \ln x$ tại điểm $x > 0$ bằng định nghĩa.
- b) Sử dụng đằng thức $\log_a x = \frac{\ln x}{\ln a}$ ($0 < a \neq 1$), hãy tính đạo hàm của hàm số $y = \log_a x$.
- Hàm số $y = \ln x$ có đạo hàm trên khoảng $(0; +\infty)$ và $(\ln x)' = \frac{1}{x}$. Đối với hàm số hợp $y = \ln u$, với $u = u(x)$, ta có: $(\ln u)' = \frac{u'}{u}$.
- Hàm số $y = \log_a x$ có đạo hàm trên khoảng $(0; +\infty)$ và $(\log_a x)' = \frac{1}{x \ln a}$. Đối với hàm số hợp $y = \log_a u$, với $u = u(x)$, ta có: $(\log_a u)' = \frac{u'}{u \ln a}$.
Chú ý. Với $x < 0$, ta có: $\ln|x| = \ln(-x)$ và $[\ln(-x)]' = \frac{(-x)'}{-x} = \frac{1}{x}$. Từ đó ta có:
$$
(\ln|x|)' = \frac{1}{x}, \forall x \neq 0.
$$

---
*93*

