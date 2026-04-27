# Bai 04 Khảo sát sự biến thiên và vẽ đồ thị của hàm số

================================================================================

Chú ý. Ta biết rằng nếu đường thẳng $y = ax + b$ ($a \neq 0$) là tiệm cận xiên của đồ thị hàm số $y = f(x)$ thì $\lim_{x \to +\infty} [f(x) - (ax + b)] = 0$ hoặc $\lim_{x \to -\infty} [f(x) - (ax + b)] = 0$.
Do đó $\lim_{x \to +\infty} [f(x) - (ax + b)] \cdot \frac{1}{x} = 0$ hoặc $\lim_{x \to -\infty} [f(x) - (ax + b)] \cdot \frac{1}{x} = 0$.
Từ đây suy ra $a = \lim_{x \to +\infty} \frac{f(x)}{x}$ hoặc $a = \lim_{x \to -\infty} \frac{f(x)}{x}$.
Khi đó, ta có $b = \lim_{x \to +\infty} [f(x) - ax]$ hoặc $b = \lim_{x \to -\infty} [f(x) - ax]$.
Ngược lại, với $a$ và $b$ xác định như trên, đường thẳng $y = ax + b$ ($a \neq 0$) là một tiệm cận xiên của đồ thị hàm số $y = f(x)$. đặc biệt, nếu $a = 0$ thì đồ thị hàm số có tiệm cận ngang.
Ví dụ 6. Tìm tiệm cận xiên của đồ thị hàm số $y = f(x) = \frac{x^2 - x + 2}{x + 1}$.
Giải
Ta có:
$$
a = \lim_{x \to +\infty} \frac{f(x)}{x} = \lim_{x \to +\infty} \frac{x^2 - x + 2}{x^2 + x} = 1;
$$

$$
b = \lim_{x \to +\infty} [f(x) - x] = \lim_{x \to +\infty} \frac{-2x + 2}{x + 1} = -2.
$$

(Tương tự, $\lim_{x \to -\infty} \frac{f(x)}{x} = 1$, $\lim_{x \to -\infty} [f(x) - x] = -2$.)
Vậy đồ thị hàm số $f(x)$ có tiệm cận xiên là đường thẳng $y = x - 2$.
Nhận xét. Trong thực hành, để tìm tiệm cận xiên của hàm phân thức trong Ví dụ 6, ta viết:
$$
y = f(x) = \frac{x^2 - x + 2}{x + 1} = x - 2 + \frac{4}{x + 1}.
$$

Ta có: $\lim_{x \to +\infty} [f(x) - (x - 2)] = \lim_{x \to +\infty} \frac{4}{x + 1} = 0$;
$$
\lim_{x \to -\infty} [f(x) - (x - 2)] = \lim_{x \to -\infty} \frac{4}{x + 1} = 0.
$$

Do đó, đồ thị hàm số $f(x)$ có tiệm cận xiên là đường thẳng $y = x - 2$.
Lpolation tập 3. Tìm các tiệm cận đứng và tiệm cận xiên của đồ thị hàm số $y = f(x) = \frac{x^2 - 4x + 2}{1 - x}$.
---
*24*

BÀI TẬP
- 1.16. Hình 1.26 là đồ thị của hàm số $y = f(x) = \frac{2x^2}{x^2 - 1}$.
Sử dụng đồ thị này, hãy:
- a) Viết kết quả của các giới hạn sau: $\lim_{x \to -\infty} f(x)$; $\lim_{x \to +\infty} f(x)$; $\lim_{x \to 1^+} f(x)$; $\lim_{x \to 1^-} f(x)$.
- b) Chỉ ra các tiệm cận của đồ thị hàm số đã cho.
> *Hình 1.26*

- 1.17. Đường thẳng $x = 1$ có phải là tiệm cận đứng của đồ thị hàm số $y = \frac{x^2 + 2x - 3}{x - 1}$ không?
- 1.18. Tìm các tiệm cận của đồ thị các hàm số sau:
a) $y = \frac{3 - x}{2x + 1}$

b) $y = \frac{2x^2 + x - 1}{x + 2}$

- 1.19. Một công ty sản xuất đồ gia dụng ước tính chi phí để sản xuất $x$ (sản phẩm) là
$$
C(x) = 2x + 50 \text{ (triệu đồng).}
$$

Khi đó $f(x) = \frac{C(x)}{x}$ là chi phí sản xuất trung bình cho mỗi sản phẩm. Chứng tỏ rằng hàm số $f(x)$ giảm và $\lim_{x \to +\infty} f(x) = 2$. Tính chất này nói lên điều gì?
- 1.20. Một mảnh vường hình chữ nhật có diện tích bằng $144 \text{ m}^2$. Biết độ dài một cạnh của mảnh vường là $x$ (m).
- a) Viết biểu thức tính chu vi $P(x)$ (mét) của mảnh vường.
- b) Tìm các tiệm cận của đồ thị hàm số $P(x)$.
---
*25*

Bài 4
KHẢO SÁT SỰ BIẾN THIÊN VÀ VỀ ĐỒ THỊ CỦA HÀM SỐ
## THUẬT NGỮ

- Chiều biến thiên
- Bảng biến thiên
- Cực trị
- Tiệm cận
- Đồ thị
- Tâm đối xứng
- Trục đối xứng
## KIẾN THỨC, KĨ NĂNG

- Mô tả sơ đồ tổng quát để khảo sát hàm số (tìm tập xác định, xét chiều biến thiên, tìm cực trị, tìm tiệm cận, lập bảng biến thiên, vẽ đồ thị).
- Khảo sát tập xác định, chiều biến thiên, cực trị, tiệm cận, bảng biến thiên và vẽ đồ thị của các hàm số: hàm bậc ba, hàm phân thức hữu tỉ đơn giản.
- NHận biết tính đối xứng (trục đối xứng, tâm đối xứng) của đồ thị các hàm số trên.
Một đơn vị sản xuất hàng tiêu dùng ước tính chi phí để sản xuất x đơn vị sản phẩm là $C(x) = 2x + 45$ (triệu đồng). Khi đó, chi phí trung bình cho mỗi đơn vị sản phẩm là $f(x) = \frac{C(x)}{x}$. Hãy giải thích tại sao chi phí trung bình giảm theo $x$ nhưng luôn lớn hơn 2 triệu đồng/sản phẩm. Điều này thể hiện trên đồ thị của hàm số $f(x)$ trong Hình 1.27 như thế nào?
> *Hình 1.27*

## 1. SƠ ĐỒ KHẢO SÁT HÀM SỐ

## HĐ1. Làm quen với việc khảo sát và vẽ đồ thị hàm số

Cho hàm số $y = x^2 - 4x + 3$. Thực hiện lần lượt các yêu cầu sau:
- a) Tính $y'$ và tìm các điểm tại đó $y' = 0$.
- b) Xét dấu $y'$ để tìm các khoảng đồng biến, khoảng nghịch biến và cực trị của hàm số.
- c) Tính $\lim_{x \to -\infty} y$, $\lim_{x \to +\infty} y$ và lập bảng biến thiên của hàm số.
- d) Vẽ đồ thị của hàm số và nhận xét về tính đối xứng của đồ thị.
Sơ đồ khảo sát hàm số $y = f(x)$:
- 1. Tìm tập xác định của hàm số.
- 2. Khảo sát sự biến thiên của hàm số:
- Tính đạo hàm $y'$. Tìm các điểm tại đó $y'$ bằng 0 hoặc đạo hàm không tồn tại.
- Xét dấu $y'$ để chỉ ra các khoảng đơn điệu của hàm số.
- Tìm cực trị của hàm số.
- Tìm các giới hạn tại vô cực, giới hạn vô cực và tìm tiệm cận của đồ thị hàm số (nếu có).
- Lập bảng biến thiên của hàm số.
- 3. Vẽ đồ thị của hàm số dựa vào bảng biến thiên.
---
*26*

Chú ý. Khi vẽ đồ thị, nên xác định thêm một số điểm đặc biệt của đồ thị, chẳng hạn tìm giao điểm của đồ thị với các trục toạ độ (khi có và việc tìm không quá phức tap). Ngoài ra, cần lưu ý đến tính đối xứng của đồ thị (đối xứng tâm, đối xứng trục).
## 2. KHẢO SÁT VÀ VỀ ĐỒ THỊ HÀM SỐ ĐA THỨC BẬC BA

Trong mục này, ta sử dụng sơ đồ tổng quát ở Mục 1 để khảo sát sự biến thiên và vẽ đồ thị của hàm số bậc ba.
Ví dụ 1. Khảo sát sự biến thiên và vẽ đồ thị của hàm số $y = -x^3 + 3x^2 - 4$.
Giải
1. Tập xác định của hàm số: $\mathbb{R}$.
2. sự biến thiên:
- Ta có: $y' = -3x^2 + 6x$. Vì $y' = 0$ khi $x = 0$ hoặc $x = 2$.
- Trên khoảng $(0; 2)$, $y' > 0$ nên hàm số đồng biến. Trên các khoảng $(-\infty; 0)$ và $(2; +\infty)$, $y' < 0$ nên hàm số nghịch biến trên mỗi khoảng đó.
- Hàm số đạt cực tiểu tại $x = 0$, giá trị cực tiểu $y_{CT} = -4$. Hàm số đạt cực đại tại $x = 2$, giá trị cực đại $y_{CD} = 0$.
- Global hạn tại vô cực: $\lim_{x \to -\infty} y = \lim_{x \to -\infty} x^3 \left(-1 + \frac{3}{x} - \frac{4}{x^3}\right) = +\infty$; $\lim_{x \to +\infty} y = \lim_{x \to +\infty} x^3 \left(-1 + \frac{3}{x} - \frac{4}{x^3}\right) = -\infty$.
- Bảng biến thiên:
<table><tr><td>$x$</td><td>$-\infty$</td><td>0</td><td>2</td><td>$+\infty$</td></tr><tr><td>$y'$</td><td>-</td><td>0</td><td>+</td><td>-</td></tr><tr><td>$y$</td><td>$+\infty$</td><td>$-4$</td><td>0</td><td>$-\infty$</td></tr></table>
3. Đồ thị (H.1.28):
- Giao điểm của đồ thị hàm số với trục tung là điểm $(0; -4)$.
- Ta có $y = 0 \Leftrightarrow -x^3 + 3x^2 - 4 = 0 \Leftrightarrow -(x - 2)^2(x + 1) = 0 \Leftrightarrow x = -1$ hoặc $x = 2$. Do đó giao điểm của đồ thị hàm số với trục hoành là các điểm $(-1; 0)$ và $(2; 0)$.
- Đồ thị hàm số có tâm đối xứng là điểm $(1; -2)$.
Chú ý. Đồ thị của hàm số bậc ba $y = ax^3 + bx^2 + cx + d$ ($a \neq 0$):
- Có tâm đối xứng là điểm có hoành độ thoả mãn $y'' = 0$, hay $x = -\frac{b}{3a}$.
- Không có tiệm cận.
> *Hình 1.28*

---
*27*

Ví dụ 2. Khảo sát sự biến thiên và vẽ đồ thị của hàm số $y = x^3 - 2x^2 + 2x - 1$.
Giải
1. Tập xác định của hàm số: $\mathbb{R}$.
2. sự biến thiên:
- Ta có: $y' = 3x^2 - 4x + 2$. vậy $y' > 0$ với mọi $x \in \mathbb{R}$.
- Hàm số đồng biến trên khoảng $(-\infty; +\infty)$.
- Hàm số không có cực trị.
- uới hạn tại vô cực: $\lim_{x \to -\infty} y = \lim_{x \to -\infty} x^3 \left(1 - \frac{2}{x} + \frac{2}{x^2} - \frac{1}{x^3}\right) = -\infty$;
$$
\lim_{x \to +\infty} y = \lim_{x \to +\infty} x^3 \left(1 - \frac{2}{x} + \frac{2}{x^2} - \frac{1}{x^3}\right) = +\infty.
$$

- Bảng biến thiên:
3. Đồ thị (H.1.29):
- Giao điểm của đồ thị hàm số với trục tung là điểm $(0; -1)$.
- Ta có $y = 0 \Leftrightarrow x^3 - 2x^2 + 2x - 1 = 0 \Leftrightarrow (x - 1)(x^2 - x + 1) = 0 \Leftrightarrow x = 1$.
Do đó giao điểm của đồ thị hàm số với trục hoành là điểm $(1; 0)$.
- Đồ thị hàm số có tâm đối xứng là điểm $\left(\frac{2}{3}; -\frac{7}{27}\right)$.
> *Hình 1.29*

Luyên tập 1. Khảo sát sự biến thiên và vẽ đồ thị của hàm số $y = -2x^3 + 3x^2 - 5x$.
## 3. KHẢO SÁT VÀ VỀ ĐỒ THỊ HÀM SỐ PHÂN THỨC HỮU TỈ

Trong mục này, ta sử dụng sơ đồ tổng quát ở Mục 1 để khảo sát sự biến thiên và vẽ đồ thị của một số hàm phân thức hữu tỉ đơn giản.
$$
\text{a) Hàm số phân thức } y = \frac{ax + b}{cx + d} \ (c \neq 0, ad - bc \neq 0)
$$

Ví dụ 3. Khảo sát sự biến thiên và vẽ đồ thị của hàm số $y = \frac{x+1}{x-2}$.
Giải
1. tập xác định của hàm số: $\mathbb{R} \setminus \{2\}$.
---
*28*

- b) Coi nồng độ chất khử trùng là hàm số $f(t)$ với $t \ge 0$. Khảo sát sự biến thiên và vẽ đồ thị của hàm số này.
- c) Hãy giải thích tại sao nồng độ chất khử trùng tăng theo $t$ nhưng không vượt ngưỡng 0,5 gam/lít.
b) Hàm số phân thức $y = \frac{ax^2 + bx + c}{px + q}$ ($a \neq 0, p \neq 0$, đa thức tử không chia hết cho đa thức mẫu)
» Ví dụ 4. Khảo sát và vẽ đồ thị của hàm số $y = \frac{x^2 - x - 1}{x - 2}$.
Giải
- 1. Tập xác định của hàm số: $\mathbb{R} \setminus \{2\}$.
- 2. sự biến thiên: Viết $y = x + 1 + \frac{1}{x-2}$.
- Ta có: $y' = 1 - \frac{1}{(x-2)^2} = \frac{x^2 - 4x + 3}{(x-2)^2}$. Vì $y' = 0 \Leftrightarrow \frac{x^2 - 4x + 3}{(x-2)^2} = 0 \Leftrightarrow x = 1$ hoặc $x = 3$.
- Trên các khoảng $(-\infty; 1)$ và $(3; +\infty)$, $y' > 0$ nên hàm số đồng biến trên từng khoảng này. Trên các khoảng $(1; 2)$ và $(2; 3)$, $y' < 0$ nên hàm số nghịch biến trên từng khoảng này.
- Hàm số đạt cực đại tại $x = 1$ với $y_{CD} = 1$; hàm số đạt cực tiểu tại $x = 3$ với $y_{CT} = 5$.
- $\lim_{x \to -\infty} y = \lim_{x \to -\infty} \frac{x^2 - x - 1}{x - 2} = \lim_{x \to -\infty} \frac{x - 1 - \frac{1}{x}}{1 - \frac{2}{x}} = -\infty$; $\lim_{x \to +\infty} y = \lim_{x \to +\infty} \frac{x^2 - x - 1}{x - 2} = \lim_{x \to +\infty} \frac{x - 1 - \frac{1}{x}}{1 - \frac{2}{x}} = +\infty$.
- Tiệm cận: $\lim_{x \to 2^-} y = \lim_{x \to 2^-} \left(x + 1 + \frac{1}{x-2}\right) = -\infty$; $\lim_{x \to 2^+} y = \lim_{x \to 2^+} \left(x + 1 + \frac{1}{x-2}\right) = +\infty$; $\lim_{x \to +\infty} [y - (x + 1)] = \lim_{x \to +\infty} \frac{1}{x-2} = 0$; $\lim_{x \to -\infty} [y - (x + 1)] = \lim_{x \to -\infty} \frac{1}{x-2} = 0$.
Do đó, đồ thị hàm số có tiệm cận đứng là đường thẳng $x = 2$, tiệm cận xiên là đường thẳng $y = x + 1$.
- Bảng biến thiên:
<table><tr><td>$x$</td><td>$-\infty$</td><td>1</td><td>2</td><td>3</td><td>$+\infty$</td></tr><tr><td>$y'$</td><td>$+$</td><td>0</td><td>$-$</td><td>$-$</td><td>0</td><td>$+$</td></tr><tr><td>$y$</td><td>$-\infty$</td><td>1</td><td>$-\infty$</td><td>$+\infty$</td><td>5</td><td>$+\infty$</td></tr></table>
- 3. Đồ thị (H.1.31):
- Giao điểm của đồ thị hàm số với trục tung là điểm $(0; \frac{1}{2})$.
> *Hình 1.31*

---
*30*

