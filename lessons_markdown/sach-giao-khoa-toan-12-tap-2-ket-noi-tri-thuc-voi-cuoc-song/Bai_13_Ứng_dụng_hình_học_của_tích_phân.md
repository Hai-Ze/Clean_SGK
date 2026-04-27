# Bai 13 Ứng dụng hình học của tích phân

================================================================================

## Ví dụ 5. Tính:

a) $\int_{1}^{4} (x^3 + 3\sqrt{x}) dx$;

b) $\int_{0}^{\frac{\pi}{2}} (e^x - 2 \cos x) dx$;

c) $\int_{1}^{4} \left(2^x - \frac{3}{x^2}\right) dx$.

Giải
$$
\begin{aligned} \text{a) } \int_{1}^{4} (x^3 + 3\sqrt{x}) dx &= \int_{1}^{4} x^3 dx + 3 \int_{1}^{4} \sqrt{x} dx = \frac{x^4}{4} \Big|_{1}^{4} + 3 \cdot \frac{x^{\frac{3}{2}}}{\frac{3}{2}} \Big|_{1}^{4} \\ &= \frac{1}{4}(4^4 - 1) + 2\left(4^{\frac{3}{2}} - 1\right) = \frac{255}{4} + 14 = \frac{311}{4}. \end{aligned}
$$

$$
\begin{aligned} \text{b) } \int_{0}^{\frac{\pi}{2}} (e^x - 2 \cos x) dx &= \int_{0}^{\frac{\pi}{2}} e^x dx - 2 \int_{0}^{\frac{\pi}{2}} \cos x dx \\ &= e^x \Big|_{0}^{\frac{\pi}{2}} - 2 \sin x \Big|_{0}^{\frac{\pi}{2}} = \left(e^{\frac{\pi}{2}} - 1\right) - 2(1 - 0) = e^{\frac{\pi}{2}} - 3. \end{aligned}
$$

$$
\begin{aligned} \text{c) } \int_{1}^{4} \left(2^x - \frac{3}{x^2}\right) dx &= \int_{1}^{4} 2^x dx - 3 \int_{1}^{4} x^{-2} dx = \frac{2^x}{\ln 2} \Big|_{1}^{4} + 3 \cdot \frac{1}{x} \Big|_{1}^{4} \\ &= \frac{1}{\ln 2}(2^4 - 2^1) + 3\left(\frac{1}{4} - 1\right) = \frac{15}{\ln 2} - \frac{9}{4}. \end{aligned}
$$

## Lpolation tập 3. Tính các tích phân sau:

a) $\int_{0}^{2\pi} (2x + \cos x) dx$;

b) $\int_{1}^{2} \left(3^x - \frac{3}{x}\right) dx$;

c) $\int_{\frac{\pi}{6}}^{\frac{\pi}{3}} \left(\frac{1}{\cos^2 x} - \frac{1}{\sin^2 x}\right) dx$.

## Ví dụ 6. Tính $\int_{0}^{3} |x - 2| dx$.

Giải
Ta có:
$$
\begin{aligned} \int_{0}^{3} |x - 2| dx &= \int_{0}^{2} |x - 2| dx + \int_{2}^{3} |x - 2| dx = \int_{0}^{2} (2 - x) dx + \int_{2}^{3} (x - 2) dx \\ &= \left(2x - \frac{x^2}{2}\right) \Big|_{0}^{2} + \left(\frac{x^2}{2} - 2x\right) \Big|_{2}^{3} = [(4 - 2) - 0] + \left[\left(\frac{9}{2} - 6\right) - (2 - 4)\right] = \frac{5}{2}. \end{aligned}
$$

## Lpolation tập 4. Tính $\int_{0}^{3} |2x - 3| dx$.

## Vận dụng 2. Giá trị trung bình của hàm số liên tục $f(x)$ trên đoạn $[a; b]$ được định nghĩa là

$$
\frac{1}{b-a} \int_{a}^{b} f(x) dx.
$$

Giả sử nhiệt độ (tính bằng °C) tại thời điểm $t$ giờ trong khoảng thời gian từ 6 giờ sáng đến 12 giờ trưa ở một địa phương vào một ngày nào đó được mô hình hoá bởi hàm số
$$
T(t) = 20 + 1,5(t - 6), \quad 6 \le t \le 12.
$$

Tìm nhiệt độ trung bình vào ngày đó trong khoảng thời gian từ 6 giờ sáng đến 12 giờ trưa.
---
*17*

## BÀI TẬP

4.8. Sử dụng ý nghĩa hình học của tích phân, tính:
a) $\int_{1}^{2} (2x + 1) dx;$

b) $\int_{-3}^{3} \sqrt{9 - x^2} dx.$

4.9. Cho $\int_{0}^{3} f(x) dx = 5$ và $\int_{0}^{3} g(x) dx = 2$. Tính:
a) $\int_{0}^{3} [f(x) + g(x)] dx;$

b) $\int_{0}^{3} [f(x) - g(x)] dx;$

c) $\int_{0}^{3} 3f(x) dx;$

d) $\int_{0}^{3} [2f(x) - 3g(x)] dx.$

4.10. Tính:
a) $\int_{0}^{3} (3x - 1)^2 dx;$

b) $\int_{0}^{\frac{\pi}{2}} (1 + \sin x) dx;$

c) $\int_{0}^{1} (e^{2x} + 3x^2) dx;$

d) $\int_{-1}^{2} |2x + 1| dx.$

4.11. Một vật chuyển động dọc theo một đường thẳng sao cho vận tốc của nó tại thời điểm $t$ (giây) là $v(t) = t^2 - t - 6$ (m/s).
a) Tìm độ dịch chuyển của vật trong khoảng thời gian $1 \le t \le 4$, tức là tính $\int_{1}^{4} v(t) dt$.
b) Tìm tổng quăng đường vật đi được trong khoảng thời gian này, tức là tính $\int_{1}^{4} |v(t)| dt$.
4.12. Giả sử lợi nhuận biên (tính bằng triệu đồng) của một sản phẩm được mô hình hoá bằng công thức
$$
P'(x) = -0,0005x + 12,2.
$$

Ở đây $P(x)$ là lợi nhuận (tính bằng triệu đồng) khi bán được $x$ đơn vị sản phẩm.
a) Tìm sự thay đổi của lợi nhuận khi doanh số tăng từ 100 lên 101 đơn vị sản phẩm.
b) Tìm sự thay đổi của lợi nhuận khi doanh số tăng từ 100 lên 110 đơn vị sản phẩm.
4.13. Giả sử vận tốc $v$ của dòng máu ở khoảng cách $r$ từ tâm của động mạch bán kính $R$ không đổi, có thể được mô hình hoá bởi công thức
$$
v = k(R^2 - r^2),
$$

trong đó $k$ là một hằng số. Tìm vận tốc trung bình (đối với $r$) của động mạch trong khoảng $0 \le r \le R$. So sánh vận tốc trung bình với vận tốc lớn nhất.
---
*18*

Bài 13
ỨNG DỤNG HÌNH HỌC CỦA TÍCH PHÂN
## THUẬT NGỮ

- Hình phẳng
- Thế tích
- Khối tròn xoay
## KIỂN THỨC, KĨ NĂNG

- Sử dụng tích phân để tính diện tích của một số hình phẳng.
- Sử dụng tích phân để tính thể tích của một số vật thể.
Trong phần Hình học ở Trung học cơ sở và lớp 11, chúng ta đã được học công thức tính thể tích của nhiều vật thể trong không gian như khối lăng trụ, khối chóp, khối chóp cụt đều, khối trụ, khối nón, khối cầu. Tuy nhiên, ta thường phải thua nhận các công thức này.
Bài học này sẽ cung cấp một phương pháp tổng quát giúp ta thiết lập một cách dễ dàng tất cả các công thức tính diện tích và thể tích đã được học trong Hình học, cũng như tính được diện tích của những hình phẳng và thể tích của những vật thể phúc tạp hơn gặp trong thực tiễn.
## 1. ỨNG DỤNG TÍCH PHÂN ĐỀ TÍNH DIỆN TÍCH HÌNH PHẢNG

a) Hình phẳng giới hạn bởi một đồ thị hàm số, trục hoành và hai đường thẳng $x = a, x = b$
### HĐ1. NHẬN BIẾT CÔNG THỨC TÍNH DIỆN TÍCH

Xét hình phẳng giới hạn bởi đường thẳng $y = f(x) = x + 1$, trục hoành và hai đường thẳng $x = -2, x = 1$ (H.4.12).
a) Tính diện tích $S$ của hình phẳng này.
b) Tính $\int_{-2}^{1} |f(x)| dx$ và so sánh với $S$.
Diện tích $S$ của hình phẳng giới hạn bởi đồ thị của hàm số $f(x)$ liên tục, trục hoành và hai đường thẳng $x = a, x = b$ ($a < b$), được tính bằng công thức
$$
S = \int_{a}^{b} |f(x)| dx.
$$

> *Hình 4.12*

---
*19*

- Ví dụ 1. Tính diện tích hình phẳng giới hạn bởi đồ thị của hàm số $y = x^3$, trục hoành và hai đường thẳng $x = 0, x = 2$ (H.4.13).
Giải
Diện tích hình phẳng cần tính là
$$
\begin{aligned} S &= \int_{0}^{2} |x^3| \, dx = \int_{0}^{2} x^3 \, dx \\ &= \frac{x^4}{4} \Big|_{0}^{2} = 4 - 0 = 4. \end{aligned}
$$

> *Hình 4.13*

- Ví dụ 2. Tính diện tích hình phẳng giới hạn bởi đồ thị hàm số $y = \sin x$, trục hoành và hai đường thẳng $x = 0, x = 2\pi$ (H.4.14).
Giải
Diện tích hình phẳng cần tính là
$$
\begin{aligned} S &= \int_{0}^{2\pi} |\sin x| \, dx = \int_{0}^{\pi} |\sin x| \, dx + \int_{\pi}^{2\pi} |\sin x| \, dx \\ &= \int_{0}^{\pi} \sin x \, dx + \int_{\pi}^{2\pi} (-\sin x \, dx) \\ &= -\cos x \Big|_{0}^{\pi} + \cos x \Big|_{\pi}^{2\pi} = 4. \end{aligned}
$$

> *Hình 4.14*

- Lpolation tập 1. Tính diện tích hình phẳng giới hạn bởi parabol $y = x^2 - 4$, trục hoành và hai đường thẳng $x = 0, x = 3$ (H.4.15).
> *Hình 4.15*

## b) Hình phẳng giới hạn bởi hai đồ thị hàm số và hai đường thẳng $x = a, x = b$

- HĐ2. NHận biết công thức tính diện tích
Gọi $S$ là diện tích hình phẳng giới hạn bởi đồ thị của các hàm số $f(x) = -x^2 + 4x$, $g(x) = x$ và hai đường thẳng $x = 1, x = 3$ (H.4.16).
> *Hình 4.16*

---
*20*

- a) Giả sử $S_1$ là diện tích hình phẳng giới hạn bởi parabol $y = -x^2 + 4x$, trục hoành và hai đường thẳng $x = 1, x = 3$; $S_2$ là diện tích hình phẳng giới hạn bởi đường thẳng $y = x$, trục hoành và hai đường thẳng $x = 1, x = 3$. Tính $S_1, S_2$ và từ đó suy ra $S$.
- b) Tính $\int_{1}^{3} |f(x) - g(x)| dx$ và so sánh với $S$.
Diện tích $S$ của hình phẳng giới hạn bởi đồ thị của hai hàm số $f(x), g(x)$ liên tục trên đoạn $[a; b]$ và hai đường thẳng $x = a, x = b$, được tính bằng công thức
$$
S = \int_{a}^{b} |f(x) - g(x)| dx.
$$

Chú ý. Nếu hiệu $f(x) - g(x)$ không đổi dấu trên đoạn $[a; b]$ thì
$$
\int_{a}^{b} |f(x) - g(x)| dx = \left| \int_{a}^{b} [f(x) - g(x)] dx \right|.
$$

- Ví dụ 3. Tính diện tích hình phẳng giới hạn bởi hai parabol $y = 4 - x^2, y = x^2$ và hai đường thẳng $x = -1, x = 1$ (H.4.17).
Giải
Diện tích hình phẳng cần tính là
$$
\begin{aligned} S &= \int_{-1}^{1} |(4 - x^2) - x^2| dx = \int_{-1}^{1} |4 - 2x^2| dx \\ &= \int_{-1}^{1} (4 - 2x^2) dx = \left( 4x - \frac{2}{3}x^3 \right) \Big|_{-1}^{1} = \frac{20}{3}. \end{aligned}
$$

> *Hình 4.17*

- Ví dụ 4. Tính diện tích hình phẳng giới hạn bởi đồ thị hai hàm số $y = \sin x, y = \cos x$ và hai đường thẳng $x = 0, x = \frac{\pi}{4}$ (H.4.18).
Giải
Diện tích hình phẳng cần tính là
$$
\begin{aligned} S &= \int_{0}^{\frac{\pi}{4}} |\sin x - \cos x| dx = \int_{0}^{\frac{\pi}{4}} (\cos x - \sin x) dx \\ &= (\sin x + \cos x) \Big|_{0}^{\frac{\pi}{4}} = \sqrt{2} - 1. \end{aligned}
$$

> *Hình 4.18*

- Lpolation tập 2. Tính diện tích hình phẳng giới hạn bởi đồ thị của các hàm số $y = \sqrt{x}, y = x - 2$ và hai đường thẳng $x = 1, x = 4$.
---
*21*

Vận dụng 1. Ta biết rằng hàm cầu liên quan đến giá $p$ của một sản phẩm với nhu cầu của người tiêu dùng, hàm cung liên quan đến giá $p$ của sản phẩm với mức độ sẵn sàng cung cấp sản phẩm của nhà sản xuất.úp
Điểm cắt nhau $(x_0; p_0)$ của đồ thị hàm cầu $p = D(x)$ và đồ thị hàm cung $p = S(x)$ được gọi là điểm cân bằng.
(Theo R. Larson, Brief Calculus: An Applied Approach, 8th edition, Cengage Learning, 2009)
Giả sử hàm cung và hàm cầu của một loại sản phẩm được mô hình hoá bởi:
Hàm cầu: $p = -0,36x + 9$ và hàm cung: $p = 0,14x + 2$, trong đó $x$ là số đơn vị sản phẩm. Tìm thặng dư tiêu dùng và thặng dư sản xuất cho sản phẩm này.
> *Hình 4.19*

## 2. ỨNG DỤNG TÍCH PHÂN ĐỀ TÍNH THỂ TÍCH VẬT THỂ

## a) Tính thể tích của vật thể

HĐ3. NHận biết công thức tính thể tích vật thể
Xét hình trụ có bán kính đáy $R$, có trục là trục hoành $Ox$, nằm giữa hai mặt phẳng $x = a$ và $x = b$ ($a < b$) (H.4.20).
a) Tính thể tích $V$ của hình trụ.
b) Tính diện tích mặt cắt $S(x)$ khi cắt hình trụ bởi mặt phẳng vuông góc với trục $Ox$ tại điểm có hoành độ là $x$
($a \le x \le b$). Từ đó tính $\int_a^b S(x)dx$ và so sánh với $V$.
Công thức tính thể tích vật thể
> *Hình 4.20*

Cho một vật thể trong không gian $Oxyz$. Gọi $\mathcal{B}$ là phần vật thể giới hạn bởi hai mặt phẳng vuông góc với trục $Ox$ tại các điểm có hoành độ $x = a, x = b$. Một mặt phẳng vuông góc với trục $Ox$ tại điểm có hoành độ là $x$ cắt vật thể theo mặt cắt có diện tích là $S(x)$. Giả sử $S(x)$ là hàm số liên tục trên đoạn $[a; b]$.
Khi đó thể tích $V$ của phần vật thể $\mathcal{B}$ được tính bởi công thức
$$
V = \int_a^b S(x)dx.
$$

> *Hình 4.21*

---
*22*

### Ví dụ 5. Tính thể tích của khối lăng trụ có diện tích đáy bằng $S$ và chiều cao bằng $h$.

Giải (H.4.22)
Chọn trục $Ox$ song song với đường cao của khối lăng trụ và hai đáy nằm trên hai mặt phẳng vuông góc với $Ox$ tại $x = 0$ và $x = h$.
Mối mặt phẳng vuông góc với trục $Ox$ tại điểm có hoành độ bằng $x$ ($0 \le x \le h$) cắt khối lăng trụ theo mặt cắt có diện tích không đổi là $S(x) = S$.
Do đó, thể tích của khối lăng trụ là
$$
V = \int_{0}^{h} S(x) dx = \int_{0}^{h} Sdx = Sx \Big|_{0}^{h} = Sh.
$$

> *Hình 4.22*

### Ví dụ 6. Tính thể tích của khối chóp đều có đáy là hình vuông cạnh $L$ và chiều cao là $h$.

Giải (H.4.23)
> *Hình 4.23*

Chọn trục $Ox$ sao cho gốc $O$ trùng với định của khối chóp và trục đi qua tâm của đáy. Khi đó, đáy của khối chóp nằm trên mặt phẳng vuông góc với $Ox$ tại $x = h$.
Mối mặt phẳng vuông góc với trục $Ox$ tại điểm có hoành độ bằng $x$ ($0 \le x \le h$), cắt khối chóp theo mặt cắt là hình vuông có cạnh là $a$.
Theo định lí Thalès, ta có $\frac{x}{h} = \frac{a}{L}$, suy ra $a = \frac{L}{h}x$.
Do đó, diện tích của mặt cắt này là $S(x) = \frac{L^2}{h^2}x^2$.
Vậy thể tích của khối chóp này là $V = \int_{0}^{h} S(x) dx = \int_{0}^{h} \frac{L^2}{h^2}x^2 dx = \frac{L^2}{h^2} \frac{x^3}{3} \Big|_{0}^{h} = \frac{1}{3}L^2h$.
Chú ý. Bằng ứng dụng của tích phân, người ta chứng minh được thể tích của khối chóp bất kì bằng $\frac{1}{3}$ diện tích mặt đáy nhân với chiều cao của nó.
### Vận dụng 2. Tính thể tích của khối chóp cut đều có diện tích hai đáy là $S_0$, $S_1$ và chiều cao bằng $h$ (H.4.24). Từ đó suy ra công thức tính thể tích khối chóp đều có diện tích đáy bằng $S$ và chiều cao bằng $h$.

> *Hình 4.24*

---
*23*

## b) Tính thể tích khối tròn xoay

### HĐ4. NHận biết công thức tính thể tích của khối tròn xoay

Xét hình phẳng giới hạn bởi đồ thị hàm số $f(x) = \frac{1}{2}x$, trục hoành và hai đường thẳng $x = 0, x = 4$. Khi quay hình phẳng này xung quanh trục hoành Ox ta được khối nón có định là gốc O, trục là Ox và đáy là hình tròn bán kính bằng 2 (H.4.25).
- a) Tính thể tích $V$ của khối nón.
- b) Chứng minh rằng khi cắt khối nón bởi mặt phẳng vuông góc với trục hoành tại điểm có hoành độ bằng $x$ ($0 \le x \le 4$) thì mặt cắt thu được là một hình tròn có bán kính là $f(x)$, do đó diện tích mặt cắt là $S(x) = \pi f^2(x)$.
Tính $\pi \int_{0}^{4} f^2(x) dx$ và so sánh với $V$.
> *Hình 4.25*

#### Công thức tính thể tích của khối tròn xoay

Cho hàm số $f(x)$ liên tục, không âm trên đoạn $[a; b]$.
Khi quay hình phẳng giới hạn bởi đồ thị hàm số $y = f(x)$, trục hoành và hai đường thẳng $x = a, x = b$ xung quanh trục hoành, ta được hình khối gọi là một khối tròn xoay.
Khi cắt khối tròn xoay đó bởi một mặt phẳng vuông góc với trục Ox tại điểm $x \in [a; b]$ được một hình tròn có bán kính $f(x)$.
Thể tích của khối tròn xoay này là
$$
V = \pi \int_{a}^{b} f^2(x) dx.
$$

### Ví dụ 7. Tính thể tích khối tròn xoay sinh ra khi quay quanh trục Ox hình phẳng giới hạn bởi đồ thị hàm số $y = \sqrt{x}$, trục hoành và hai đường thẳng $x = 0, x = 1$ (H.4.26).

> *Hình 4.26*

####

Thể tích khối tròn xoay cần tính là
$$
V = \pi \int_{0}^{1} f^2(x) dx = \pi \int_{0}^{1} (\sqrt{x})^2 dx = \pi \int_{0}^{1} x dx = \frac{\pi x^2}{2} \Big|_{0}^{1} = \frac{\pi}{2}.
$$

---
*24*

### Ví dụ 8. Tính thể tích của khối cầu bán kính $R$.

Giải
Khối cầu bán kính $R$ có thể xem là vật thể sinh ra khi quay quanh trục hoành nửa hình tròn giới hạn bởi đồ thị hàm số $y = \sqrt{R^2 - x^2}$ ($-R \le x \le R$), trục hoành và hai đường thẳng $x = -R, x = R$ (H.4.27).
Do đó, thể tích của khối cầu bán kính $R$ là
$$
\begin{aligned} V &= \pi \int_{-R}^{R} \left(\sqrt{R^2 - x^2}\right)^2 dx = \pi \int_{-R}^{R} (R^2 - x^2) dx \\ &= \pi \left[ R^2 x - \frac{x^3}{3} \right]_{-R}^{R} = \frac{4}{3} \pi R^3. \end{aligned}
$$

> *Hình 4.27*

### Vận dụng 3. a) Tính thể tích của khối tròn xoay sinh ra khi quay hình thang vuông $OABC$ trong mặt phẳng $Oxy$ với $OA = h, AB = R$ và $OC = r$, quanh trục $Ox$ (H.4.28).

- b) Từ công thức thu được ở phần a, hãy rút ra công thức tính thể tích của khối nón có bán kính đáy bằng $R$ và chiều cao $h$.
> *Hình 4.28*

## BÀI TẬP

- 4.14. Tính diện tích của hình phẳng được tô màu trong Hình 4.29.
- 4.15. Tính diện tích của hình phẳng giới hạn bởi các đường:
a) $y = e^x, y = x^2 - 1, x = -1, x = 1$;

b) $y = \sin x, y = x, x = \frac{\pi}{2}, x = \pi$;

c) $y = 9 - x^2, y = 2x^2, x = -\sqrt{3}, x = \sqrt{3}$;

d) $y = \sqrt{x}, y = x^2, x = 0, x = 1$.

> *Hình 4.29*

- 4.16. Các nhà kinh tế sử dụng đường cong Lorenz để minh hoạ sự phân phối thu nhập trong một quốc gia. Gọi $x$ là đại diện cho phần trăm số gia đình trong một quốc gia và $y$ là phần trăm tổng thu nhập, mô hình $y = x$ sẽ đại diện cho một quốc gia mà các gia đình có thu nhập như nhau. Đường cong Lorenz $y = f(x)$, biểu thị phân phối thu nhập thực tế. Diện tích giữa hai mô hình này, với $0 \le x \le 100$, biểu thị “sự bất bình đẳng về thu nhập” của một quốc gia. Năm 2005, đường cong Lorenz của Hoa Kỳ có thể được mô hình hoá bởi hàm số
$$
y = (0,00061x^2 + 0,0218x + 1\,723)^2, \quad 0 \le x \le 100,
$$

trong đó $x$ được tính từ các gia đình nghèo nhất đến giáu có nhất (Theo R. Larson, *Brief Calculus: An Applied Approach*, 8th edition, Cengage Learning, 2009)
Tìm sự bất bình về thu nhập của Hoa Kỳ vào năm 2005.
---
*25*

- 4.17. Tính thể tích của khối tròn xoay sinh ra khi quay hình phẳng giới hạn bởi các đường sau xung quanh trục Ox: $y = 2x - x^2$, $y = 0$, $x = 0$, $x = 2$.
- 4.18. Khối chỏm cầu có bán kính $R$ và chiều cao $h$ ($0 < h \le R$) sinh ra khi quay hình phẳng giới hạn bởi cung tròn có phương trình $y = \sqrt{R^2 - x^2}$, trục hoành và hai đường thẳng $x = R - h$, $x = R$ xung quanh trục Ox (H.4.30). Tính thể tích của khối chỏm cầu này.
> *Hình 4.30*

- 4.19. Cho tam giác vuông $OAB$ có cạnh $OA = a$ nằm trên trục Ox và $\widehat{AOB} = \alpha$ ($0 < \alpha \le \frac{\pi}{4}$). Gọi $\beta$ là khối tròn xoay sinh ra khi quay miền tam giác $OAB$ xung quanh trục Ox (H.4.31).
- a) Tính thể tích $V$ của $\beta$ theo $a$ và $\alpha$.
- b) Tìm $\alpha$ sao cho thể tích $V$ lớn nhất.
> *Hình 4.31*

---
*26*

