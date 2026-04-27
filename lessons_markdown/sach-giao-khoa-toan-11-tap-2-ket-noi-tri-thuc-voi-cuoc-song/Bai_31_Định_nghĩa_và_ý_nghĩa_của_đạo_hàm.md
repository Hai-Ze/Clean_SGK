# Bai 31 Định nghĩa và ý nghĩa của đạo hàm

================================================================================

## B - TỰ LUẬN

- 8.22. Hai vận động viên bắn súng A và B mỗi người bắn một viên đạn vào tấm bia một cách độc lập. Xét các biến cố sau:
M: “Vận động viên A bắn trúng vòng 10”;
N: “Vận động viên B bắn trúng vòng 10”.
Hãy biểu diễn các biến cố sau theo biến cố M và N:
- • C: “Có ít nhất một vận động viên bắn trúng vòng 10”;
- • D: “Cả hai vận động viên bắn trúng vòng 10”;
- • E: “Cả hai vận động viên đều không bắn trúng vòng 10”;
- • F: “Vận động viên A bắn trúng và vận động viên B không bắn trúng vòng 10”;
- • G: “Chỉ có duy nhất một vận động viên bắn trúng vòng 10”.
- 8.23. Một đoàn khách du lịch gồm 31 người, trong đó có 7 người đến từ Hà Nội, 5 người đến từ Hải Phòng. Chọn ngẫu nhiên một người trong đoàn. Tính xác suất để người đó đến từ Hà Nội hoặc đến từ Hải Phòng.
- 8.24. Gieo một con xúc xắc cân đối, đồng chất liên tiếp hai lần. Xét các biến cố sau:
A: “Ở lần gieo thứ nhất, số chấm xuất hiện trên con xúc xắc là 1”;
B: “Ở lần gieo thứ hai, số chấm xuất hiện trên con xúc xắc là 2”;
C: “Tổng số chấm xuất hiện trên con xúc xắc ở hai lần gieo là 8”;
D: “Tổng số chấm xuất hiện trên con xúc xắc ở hai lần gieo là 7”.
Chứng tỏ rằng các gặp biến cố A và C; B và C; C và D không độc lập.
- 8.25. Hai chuyển bay của hai hăng hàng không X và Y, hoạt động độc lập với nhau. Xác suất để chuyển bay của hăng X và hăng Y khởi hành đúng giờ tương ứng là 0,92 và 0,98. Dùng sơ đồ hình cây, tính xác suất để:
- a) Cả hai chuyển bay khởi hành đúng giờ;
- b) Chỉ có duy nhất một trong hai chuyển bay khởi hành đúng giờ;
- c) Có ít nhất một trong hai chuyển bay khởi hành đúng giờ.
---
*80*

## # CHƯƠNG IX ĐẠO HÀM

Chương này trình bày khái niệm và các quy tắc tính đạo hàm, công thức tính đạo hàm của một số hàm số sơ cấp cơ bản, cũng như ý nghĩa hình học và ý nghĩa cơ học của đạo hàm.
##�Bài 31

## ĐỊNH NGHĨA VÀ Ý NGHĨA CỦA ĐẠO HÀM

### THUẬT NGỮ

- Đạo hàm tại một điểm
- Đạo hàm trên một khoảng
- Hệ số góc của tiếp tuyến
- Vận tốc tức thời
- Tốc độ biến đổi tức thời
### KIỂN THỨC, KĨ NĂNG

- NHận biết một số bài toán dẫn đến khái niệm đạo hàm.
- NHận biết định nghĩa đạo hàm. Tính đạo hàm của một số hàm đơn giản bằng định nghĩa.
- NHận biết ý nghĩa hình học của đạo hàm. thiết lập phương trình tiếp tuyến của đồ thị hàm số tại một điểm thuộc đồ thị.
- Vận dụng định nghĩa đạo hàm vào giải quyết một số bài toán thực tiễn.
Nếu một quả bóng đượcobarơi tự do từ đài quan sát trên sân thường của toà nhà Landmark 81 (Thành phố Hồ Chí Minh) cao 461,3 m xuống mặt đất. Có tính được vận tốc của quả bóng khi nó chạm đất hay không? (Bỏ qua sức cản không khí).
> *Hình 9.1. Toà nhà Landmark 81*

### 1. MỘT SỐ BÀI TOÁN DẪN ĐẾN KHÁI NIỆM ĐẠO HÀM

#### a) Vận tốc tức thời của một vật chuyển động thẳng

HĐ1. Một vật di chuyển trên một đường thẳng (H.9.2). Quăng đường $s$ của chuyển động là một hàm số của thời gian $t$, $s = s(t)$ (được gọi là phương trình của chuyển động).
- a) Tính vận tốc trung bình của vật trong khoảng thời gian từ $t_0$ đến $t$.
- b) Glioi hạn $\lim_{t \to t_0} \frac{s(t) - s(t_0)}{t - t_0}$ cho ta biết điều gì?
> *Hình 9.2*

---
*81*

## b) Cường độ tức thời

» **HĐ2.** Điện lượng Q truyền trong dây dẫn là một hàm số của thời gian t, có dạng $Q = Q(t)$.
a) Tính cường độ trung bình của dòng điện trong khoảng thời gian từ $t_0$ đến $t$.
b) $\lim_{t \to t_0} \frac{Q(t) - Q(t_0)}{t - t_0}$ cho ta biết điều gì?
Nhận xét. nhiều bài toán trong Vật lí, Hoá học, Sinh học,... đưa đến việc tìm giới hạn dạng
$$
\lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0},
$$

ở đó $y = f(x)$ là một hàm số đã cho.
Giới hạn trên dẫn đến một khái niệm quan trọng trong Toán học, đó là khái niệm đạo hàm.
## 2. ĐẠO HÀM CỦA HÀM SỐ TẠI MỘT ĐIỂM

Cho hàm số $y = f(x)$ xác định trên khoảng $(a; b)$ và điểm $x_0 \in (a; b)$.
Nếu tồn tại giới hạn hữu hạn
$$
\lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}
$$

thì giới hạn đó được gọi là đạo hàm của hàm số $y = f(x)$ tại điểm $x_0$, kí hiệu bởi $f'(x_0)$ (hoặc $y'(x_0)$), tức là
$$
f'(x_0) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}.
$$

Chú ý. Để tính đạo hàm của hàm số $y = f(x)$ tại điểm $x_0 \in (a; b)$, ta thực hiện theo các bước sau:
1. Tính $f(x) - f(x_0)$.
2. Lập và rút near tỉ số $\frac{f(x) - f(x_0)}{x - x_0}$ với $x \in (a; b)$, $x \neq x_0$.
3. tìm giới hạn $\lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}$.
» **Ví dụ 1.** Tính đạo hàm của hàm số $y = f(x) = x^2 + 2x$ tại điểm $x_0 = 1$.
Giải
Ta có: $f(x) - f(1) = x^2 + 2x - 3 = x^2 - 1 + 2x - 2 = (x - 1)(x + 3)$.
Với $x \neq 1$, $\frac{f(x) - f(1)}{x - 1} = \frac{(x - 1)(x + 3)}{x - 1} = x + 3$.
Tính giới hạn: $\lim_{x \to 1} \frac{f(x) - f(1)}{x - 1} = \lim_{x \to 1} (x + 3) = 4$.
Vậy $f'(1) = 4$.
---
*82*

Trong thực hành, ta thường trình bày ngắn gọn như sau:
$$
\begin{aligned} f'(1) &= \lim_{x \to 1} \frac{f(x) - f(1)}{x - 1} = \lim_{x \to 1} \frac{(x^2 + 2x) - 3}{x - 1} \\ &= \lim_{x \to 1} \frac{(x - 1)(x + 3)}{x - 1} = \lim_{x \to 1} (x + 3) = 4. \end{aligned}
$$

**Chú ý.** Đặt $h = x - x_0$, khi đó đạo hàm của hàm số đã cho tại điểm $x_0 = 1$ có thể tính như sau:
$$
\begin{aligned} f'(1) &= \lim_{h \to 0} \frac{f(1+h) - f(1)}{h} = \lim_{h \to 0} \frac{[(1+h)^2 + 2(1+h)] - (1^2 + 2)}{h} \\ &= \lim_{h \to 0} \frac{(h^2 + 4h + 3) - 3}{h} = \lim_{h \to 0} (h + 4) = 4. \end{aligned}
$$

$$
f'(x_0) = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h}.
$$

- L induy tập 1. Tính đạo hàm của hàm số $y = -x^2 + 2x + 1$ tại điểm $x_0 = -1$.
## 3. ĐẠO HÀM CỦA HÀM SỐ TRÊN MỘT KHOẢNG

- H03. Tính đạo hàm $f'(x_0)$ tại điểm $x_0$ bất kì trong các trường hợp sau:
- a) $f(x) = c$ ($c$ là hằng số);
- b) $f(x) = x$.
Hàm số $y = f(x)$ được gọi là có đạo hàm trên khoảng (a; b) nếu nó có đạo hàm $f'(x)$ tại mọi điểm $x$ thuộc khoảng đó, kí hiệu là $y' = f'(x)$.
- Ví dụ 2. Tìm đạo hàm của hàm số $y = cx^2$, với $c$ là hằng số.
Giải
Với $x_0$ bất kì, ta có:
$$
\begin{aligned} f'(x_0) &= \lim_{x \to x_0} \frac{cx^2 - cx_0^2}{x - x_0} = \lim_{x \to x_0} \frac{c(x - x_0)(x + x_0)}{x - x_0} \\ &= \lim_{x \to x_0} c(x + x_0) = c(x_0 + x_0) = 2cx_0. \end{aligned}
$$

Vậy hàm số $y = cx^2$ (với $c$ là hằng số) có đạo hàm là hàm số $y' = 2cx$.
$$
\begin{aligned} (c)' &= 0; (x)' = 1; \\ (cx^2)' &= 2cx. \end{aligned}
$$

Chú ý. Nếu phương trình chuyển động của vật là $s = f(t)$ thì $v(t) = f'(t)$ là vận tốc tức thời của vật tại thời điểm $t$.
---
*83*

**Nhận xét.** Hệ số góc của tiếp tuyến của đồ thị hàm số $y = f(x)$ tại điểm $P(x_0; f(x_0))$ là đạo hàm $f'(x_0)$.
» **Ví dụ 4.** Tìm hệ số góc của tiếp tuyến của parabol $y = x^2$ tại điểm có hoành độ $x_0 = -1$.
**Giải**
Ta có $(x^2)' = 2x$ nên $y'(-1) = 2 \cdot (-1) = -2$. vậy hệ số góc của tiếp tuyến của parabol $y = x^2$ tại điểm có hoành độ $x_0 = -1$ là $k = -2$.
» **Lpolation tập 3.** Tìm hệ số góc của tiếp tuyến của parabol $y = x^2$ tại điểm có hoành độ $x_0 = \frac{1}{2}$.
## b) Phương trình tiếp tuyến

» **H05.** Cho hàm số $y = x^2$ có đồ thị là đường parabol (P).
a) Tìm hệ số góc của tiếp tuyến của (P) tại điểm có hoành độ $x_0 = 1$.
b) Viết phương trình tiếp tuyến đó.
Từ ý nghĩa hình học của đạo hàm, ta rút ra kết luận sau:
Nếu hàm số $y = f(x)$ có đạo hàm tại điểm $x_0$ thì phương trình tiếp tuyến của đồ thị hàm số tại điểm $P(x_0; y_0)$ là $y - y_0 = f'(x_0)(x - x_0)$, trong đó $y_0 = f(x_0)$.
» **Ví dụ 5.** Viết phương trình tiếp tuyến của parabol (P): $y = 3x^2$ tại điểm có hoành độ $x_0 = 1$.
**Giải**
Từ Ví dụ 2, ta có $y' = 6x$. Do đó, hệ số góc của tiếp tuyến là $k = f'(1) = 6$. Ngoài ra, ta có $f(1) = 3$ nên phương trình tiếp tuyến cần tìm là $y - 3 = 6(x - 1)$ hay $y = 6x - 3$.
» **Lpolation tập 4.** Viết phương trình tiếp tuyến của parabol (P): $y = -2x^2$ tại điểm có hoành độ $x_0 = -1$.
» **Vận dụng.** Người ta xây dựng một cây cầu vượt giao thông hình parabol nối hai điểm có khoảng cách là 400 m (H.9.4). độ dốc của mặt cầu không vượt quá 10° (độ dốc tại một điểm được xác định bởi góc giữa phương tiếp xúc với mặt cầu và phương ngang như Hình 9.5). Tính chiều cao giới hạn từ đình cầu đến mặt đường (làm tròn kết quả đến chữ số thập phân thứ nhất).
> *Hình 9.4. Cầu vượt thép tại nút giao Nguyễn Văn Cừ quận Long Biên, Hà Nội*

> *Hình 9.5*

---
*85*

Hướng dẫn. Chọn hệ trục toạ độ sao cho định cầu là gốc toạ độ và mặt cắt của cây cầu có hình dạng parabol $y = -ax^2$ (với $a$ là hằng số dương). Hệ số góc xác định độ dốc của mặt cầu là $k = y' = -2ax$, $-200 \le x \le 200$.
Do đó, $|k| = 2a|x| \le 400a$. Vì độ dốc của mặt cầu không quá $10^\circ$ nên ta có: $400a \le \tan 10^\circ$.
Từ đó tính được chiều cao giới hạn từ định cầu đến mặt đường.
## BÀI TẬP

- 9.1. Tính (bằng định nghĩa) đạo hàm của các hàm số sau:
a) $y = x^2 - x$ tại $x_0 = 1$;

b) $y = -x^3$ tại $x_0 = -1$.

- 9.2. Sử dụng định nghĩa, tìm đạo hàm của các hàm số sau:
a) $y = kx^2 + c$ (với $k, c$ là các hằng số);

b) $y = x^3$.

- 9.3. Viết phương trình tiếp tuyến của parabol $y = -x^2 + 4x$, biết:
a)Tiếp điểm có hoành độ $x_0 = 1$;

b)Tiếp điểm có tung độ $y_0 = 0$.

- 9.4. Một vật được phóng theo phương thẳng đứng lên trên từ mặt đất với vận tốc ban đâu là $19,6 \text{ m/s}$ thì độ cao $h$ của nó (tính bằng mét) sau $t$ giây được cho bởi công thức $h = 19,6t - 4,9t^2$. Tìm vận tốc của vật khi nó chạm đất.
- 9.5. Một kĩ sư thiết kế một đường ray tàu l mutn, mà mặt cắt của nó gồm một cung đường cong có dạng parabol (H.9.6a), đoạn dốc lên $L_1$ và đoạn dốc xuống $L_2$ là những phần đường thẳng có hệ số góc lần lượt là $0,5$ và $-0,75$. Để tàu l mutn chạy êm và không bị đổi hướng đột ngột, $L_1$ và $L_2$ phải là những tiếp tuyến của cung parabol tại các điểm chuyển tiếp $P$ và $Q$ (H.9.6b). Giả sử gốc toạ độ đặt tại $P$ và phương trình của parabol là $y = ax^2 + bx + c$, trong đó $x$ tính bằng mét.
a) Tim $c$.

b) Tính $y'(0)$ và tìm $b$.

c) Giả sử khoảng cách theo phương ngang giữa $P$ và $Q$ là $40 \text{ m}$. Tim $a$.

d) Tim chênh lệch độ cao giữa hai điểm chuyển tiếp $P$ và $Q$.

> *Hình 9.6a*

> *Hình 9.6b*

---
*86*

