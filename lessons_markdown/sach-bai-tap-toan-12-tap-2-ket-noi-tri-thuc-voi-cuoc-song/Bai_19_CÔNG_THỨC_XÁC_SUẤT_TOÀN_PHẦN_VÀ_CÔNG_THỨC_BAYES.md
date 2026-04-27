# Bai 19 CÔNG THỨC XÁC SUẤT TOÀN PHẦN VÀ CÔNG THỨC BAYES

================================================================================

## 6.14. D.

Gọi E là biến cố: "Gia đình đó có một con trai, một con gál"; F là biến cố: "Gia đình đó có con gál". Cần tính $P(E|F)$.
$$
F = \{GT, GG, TG\}, n(F) = 3;
$$

$$
E = \{TG, GT\}, EF = \{TG, GT\}, n(EF) = 2.
$$

$$
\text{Do đó } P(F) = \frac{3}{4}, P(EF) = \frac{2}{4} \text{ suy ra } P(E|F) = \frac{P(EF)}{P(F)} = \frac{2}{3}.
$$

## 6.15. B.

Gọi A là biến cố: "Tổng số chấm xuất hiện trên hai con xúc xắc bằng 7";
B là biến cố: "Có một con xúc xắc xuất hiện mặt 5 chấm".
Ta phải tính $P(A|B)$.
$$
A = \{(1, 6); (2, 5); (3, 4); (4, 3); (5, 2); (6, 1)\}.
$$

$$
B = \{(5, 1); (1, 5); (2, 5); (5, 2); (3, 5); (5, 3); (4, 5); (5, 4); (5, 5); (6, 5); (5, 6)\}.
$$

$$
AB = A \cap B = \{(2, 5); (5, 2)\}.
$$

$$
\text{Từ đó } n(B) = 11, n(AB) = 2, \text{ suy ra } P(B) = \frac{11}{36}, P(AB) = \frac{2}{36}.
$$

$$
\text{Vậy } P(A|B) = \frac{P(AB)}{P(B)} = \frac{2}{11}.
$$

## 6.16. A.

Gọi C là biến cố: "Ít nhất có một con xúc xắc xuất hiện mặt 3 chấm";
D là biến cố: "Tổng số chấm xuất hiện trên hai con xúc xắc bằng 8".
$$
D = \{(2, 6); (3, 5); (4, 4); (5, 3); (6, 2)\}; CD = \{(3, 5); (5, 3)\}.
$$

$$
\text{Từ đó } n(D) = 5, n(CD) = 2, \text{ suy ra } P(D) = \frac{5}{36}, P(CD) = \frac{2}{36}.
$$

$$
\text{Vậy } P(C|D) = \frac{P(CD)}{P(D)} = \frac{2}{5}.
$$

## 6.17. D.

Gọi A là biến cố: "Em đó đăng kí thi ĐHQG";
B là biến cố: "Em đó đăng kí thi ĐHBK".
Ta có biến cố $A \cup B$: "Em đó đăng kí thi ĐHQG hoặc ĐHBK" là biến cố đối của biến cố: "Em đó không đăng kí thi cả hai đại học này".
---
*96*

$$
P(A) = \frac{22}{40}; P(B) = \frac{25}{40}; P(\overline{A\overline{B}}) = \frac{3}{40}.
$$

$$
\text{Từ đó: } P(A \cup B) = 1 - P(\overline{A\overline{B}}) = 1 - \frac{3}{40} = \frac{37}{40}.
$$

$$
P(AB) = P(A) + P(B) - P(A \cup B) = \frac{22}{40} + \frac{25}{40} - \frac{37}{40} = \frac{10}{40}.
$$

$$
\text{Vậy } P(B|A) = \frac{P(AB)}{P(A)} = \frac{10}{22} = \frac{5}{11}.
$$

## B – Tự luận

6.18. a) Gọi A là biến cố: “Chọn được học sinh nam”;
B là biến cố: “Chọn được học sinh chơi violon”.
$$
\text{Ta có: } P(A) = 0,4; P(\overline{A}) = 0,6; P(B|A) = 0,3; P(B|\overline{A}) = 0,2.
$$

$$
\text{Vậy } P(AB) = P(A) \cdot P(B|A) = 0,4 \cdot 0,3 = 0,12.
$$

b) Theo công thức xác suất toàn phần, ta có:
$$
P(B) = P(A) \cdot P(B|A) + P(\overline{A}) \cdot P(B|\overline{A}) = 0,4 \cdot 0,3 + 0,6 \cdot 0,2 = 0,24.
$$

6.19. a) Gọi A là biến cố: “Học sinh đó đạt bài thi tự luận”.
B là biến cố: “Học sinh đó đạt bài thi trắc nghiệm”.
$$
\text{Ta có } P(A) = \frac{26}{30}; P(B) = \frac{25}{30}; P(\overline{A\overline{B}}) = \frac{3}{30}.
$$

$$
\text{Suy ra } P(A \cup B) = 1 - P(\overline{A\overline{B}}) = 1 - \frac{3}{30} = \frac{27}{30}.
$$

$$
P(AB) = P(A) + P(B) - P(A \cup B) = \frac{26}{30} + \frac{25}{30} - \frac{27}{30} = \frac{24}{30}.
$$

$$
\text{Vậy } P(A|B) = \frac{P(AB)}{P(B)} = \frac{24}{25}.
$$

$$
\text{b) } P(B|A) = \frac{P(AB)}{P(A)} = \frac{24}{26} = \frac{12}{13}.
$$

6.20. a) Gọi A là biến cố: “Đó là trận thắng”;
B là biến cố: “Đó là trận đá trên sân nhà”;
AB là biến cố: “Đó là trận thắng và đá trên sân nhà”.
---
*97*

Ta có $n(A) = 11 + 6 = 17$, $n(B) = 11 + 5 + 3 = 19$, $n(AB) = 11$.
Do đó $P(A) = \frac{17}{37}$; $P(B) = \frac{19}{37}$; $P(AB) = \frac{11}{37}$.
Vậy $P(A|B) = \frac{P(AB)}{P(B)} = \frac{11}{19}$.
b) $P(B|A) = \frac{P(AB)}{P(A)} = \frac{11}{17}$.
6.21. a) Gọi A là biến cố: “Hộ đó nuôi 2 vật nuôi”; B là biến cố: “Hộ đó có 4 người”.
Cần tính $P(A|B)$.
Ta có: $n(B) = 7 + 12 + 11 + 7 = 37$; $n(AB) = 11$.
Do đó: $P(B) = \frac{37}{98}$; $P(AB) = \frac{11}{98}$.
Vậy $P(A|B) = \frac{P(AB)}{P(B)} = \frac{11}{37}$.
b) Gọi C là biến cố: “Hộ đó có 3 người”; D là biến cố: “Hộ đó có ít nhất 2 vật nuôi”.
Cần tính $P(C|D)$.
Ta có: $n(D) = 29 + 16 = 45$; $n(CD) = 9 + 3 = 12$.
Do đó: $P(D) = \frac{45}{98}$; $P(CD) = \frac{12}{98}$.
Vậy $P(C|D) = \frac{P(CD)}{P(D)} = \frac{12}{45} = \frac{4}{15}$.
c) Gọi E là biến cố: “Hộ đó có ít nhất một vật nuôi”; F là biến cố: “Hộ đó có ít nhất 4 người”.
Cần tính $P(E|F)$.
Ta có: $n(F) = 37 + 21 = 58$; $n(EF) = 30 + 18 = 48$.
Do đó: $P(F) = \frac{58}{98}$; $P(EF) = \frac{48}{98}$.
Vậy $P(E|F) = \frac{P(EF)}{P(F)} = \frac{48}{58} = \frac{24}{29}$.
---
*98*

6.22. Ta có $\Omega = \{(a, b, c); 1 \le a, b, c \le 3\}$, suy ra $n(\Omega) = 27$.
Tính $P(A)$: $A = \{(1, 2, 3); (2, 1, 3); (3, 1, 2); (1, 3, 2); (3, 2, 1); (2, 3, 1); (2, 2, 2)\}$;
$$
n(A) = 7, \text{ suy ra } P(A) = \frac{7}{27}.
$$

Tính $P(B)$: $B = \{(1, 1, 1); (2, 2, 2); (3, 3, 3)\}$; $n(B) = 3$, suy ra $P(B) = \frac{3}{27}$.
Tính $P(AB)$: $A \cap B = \{(2, 2, 2)\}$, suy ra $P(AB) = \frac{1}{27}$.
$$
\text{Vậy } P(A|B) = \frac{P(AB)}{P(B)} = \frac{1}{3};
$$

$$
P(B|A) = \frac{P(AB)}{P(A)} = \frac{1}{7}.
$$

## # BÀI TẬP ÔN TẬP CUỐI NĂM

## A – Trắc nghiệm

1. Chọn A.
HD. Ta có $y' = x^2 - 2mx + 4$. Nếu hàm số đạt cực trị tại $x = 2$ thì $y'(2) = 0$, tức là $2^2 - 2m \cdot 2 + 4 = 0 \Leftrightarrow m = 2$. Thử lại, với $m = 2$ hàm số trở thành:
$$
y = \frac{1}{3}x^3 - 2x^2 + 4x - 2023. \text{ suy ra } y' = x^2 - 4x + 4 = (x - 2)^2 \ge 0, \forall x \in \mathbb{R}.
$$

Vậy hàm số đồng biến trên $\mathbb{R}$, nên hàm số không có cực trị.
2. Chọn D.
HD. Đường thẳng đi qua điểm $A(-3;1)$ và có hệ số góc $k$ có phương trình $d: y = k(x + 3) + 1$. Hoành độ giao điểm của đường thẳng đó và đồ thị (C) là nghiệm của phương trình $x^3 + 3x^2 + 1 = k(x + 3) + 1$. (*)
$$
(*) \Leftrightarrow (x + 3)(x^2 - k) = 0 \Leftrightarrow \begin{cases} x = -3 \\ x^2 = k. \end{cases}
$$

Đường thẳng $d$ cắt đồ thị (C) tại ba điểm phân biệt khi và chỉ khi phương trình (*) có ba nghiệm phân biệt, điều này xảy ra nếu phương trình $x^2 = k$ có hai nghiệm phân biệt khác $-3$, tức là $0 < k \neq 9$.
---
*99*

- 3. Chọn B.
HD. Đồ thị hàm số $y = \frac{x^2 + 2x}{x + 1} = x + 1 - \frac{1}{x + 1}$ có tiệm cận đứng $x = -1$ và tiệm cận xiên $y = x + 1$. Ta có $y' = 1 + \frac{1}{(x + 1)^2} > 0, \forall x \neq -1$ nên hàm số đồng biến trên mỗi khoảng xác định $(-\infty; -1)$ và $(-1; +\infty)$. Đồ thị hàm số đi qua gốc toạ độ và đi qua điểm $(-2; 0)$.
- 4. Chọn D.
HD. Phương trình hoành độ giao điểm của đồ thị và đường thẳng là:
$$
\frac{2x + 1}{x + 1} = x + m - 1 \Leftrightarrow x^2 + (m - 2)x + m - 2 = 0. \quad (1)
$$

Để đường thẳng cắt đồ thị tại hai điểm phân biệt thì phương trình (1) phải có hai nghiệm phân biệt, vì vậy $\Delta = (m - 2)^2 - 4(m - 2) > 0 \Leftrightarrow \begin{cases} m > 6 \\ m < 2 \end{cases}$.
Khi đó đường thẳng cắt đồ thị tại hai điểm $A(x_1; x_1 + m - 1)$ và $B(x_2; x_2 + m - 1)$ với $x_1$ và $x_2$ là hai nghiệm của phương trình (1). Theo định lí Viète ta có
$$
x_1 + x_2 = 2 - m; \quad x_1x_2 = m - 2.
$$

Ta có $AB = 2\sqrt{3}$
$$
\Leftrightarrow \sqrt{(x_1 - x_2)^2 + ((x_1 + m - 1) - (x_2 + m - 1))^2} = 2\sqrt{3} \Leftrightarrow (x_1 - x_2)^2 = 6
$$

$$
\Leftrightarrow (x_1 + x_2)^2 - 4x_1x_2 = 6 \text{ hay } (2 - m)^2 - 4(m - 2) = 6 \Leftrightarrow m = 4 \pm \sqrt{10} \text{ (thoả mãn } \Delta > 0).
$$

- 5. Chọn B.
HD. Đồ thị hàm số $y = \frac{x^2 - 2x + 1}{x + 1}$ không có tiệm cận ngang mà chỉ có tiệm cận đứng là $x = -1$ và tiệm cận xiên $y = x - 3$.
- 6. Chọn A theo định nghĩa tích phân.
- 7. Chọn C.
$$
HD. \text{ Ta có } \int \frac{1}{x} dx = \ln|x| + C.
$$

---
*100*

8. Chọn C.
$$
HD. Ta có: F(x) = \int f(x)dx = \int (4x^3 + 2x - 1)dx = x^4 + x^2 - x + C.
$$

$$
Vì F(1) = 10 nên 1^4 + 1^2 - 1 + C = 10 \Leftrightarrow C = 9. Vậy F(x) = x^4 + x^2 - x + 9.
$$

9. Chọn A.
$$
HD. Ta có: \int_{0}^{4} [f(x) + 2g(x)]dx = \int_{0}^{4} f(x)dx + 2\int_{0}^{4} g(x)dx = 5 + 2 \cdot 6 = 17.
$$

10. Chọn B.
HD. Thế tích khối tròn xoay hình thành khi quay hình phẳng giới hạn bởi các đường: $y = x - 1$, $y = 0$, $x = 1$, $x = 3$ quanh trục Ox được tính bởi công thức:
$$
V = \pi \int_{1}^{3} y^2 dx = \pi \int_{1}^{3} (x - 1)^2 dx.
$$

11. Chọn B.
HD. Diện tích hình phẳng giới hạn bởi đồ thị các hàm số $y = x^2 + 2$, $y = 3x$ và các đường thẳng $x = 1, x = 2$ là
$$
S = \int_{1}^{2} |(x^2 + 2) - 3x| dx = \int_{1}^{2} (-x^2 + 3x - 2) dx = \frac{1}{6}.
$$

12. Chọn A.
$$
HD. Ta có: \overline{SM} \cdot \overline{BC} = (\overline{SA} + \overline{AM}) \cdot \overline{BC} = \overline{AM} \cdot \overline{BC} = \frac{1}{2} \overline{AC} \cdot \overline{BC} = \frac{a^2}{2}.
$$

13. Chọn C.
$$
HD. Ta có: \overline{GM} = \overline{GA} + \overline{AC} + \overline{CM} = -\frac{1}{3}\overline{AD'} + (\overline{AB} + \overline{AD}) + \frac{1}{2}\overline{CC'} \\ = -\frac{1}{3}(\overline{AD} + \overline{AA'}) + (\overline{AB} + \overline{AD}) + \frac{1}{2}\overline{AA'} = \overline{AB} + \frac{2}{3}\overline{AD} + \frac{1}{6}\overline{AA'}.
$$

14. Chọn B.
HD. Một vecto chỉ phương của đường thẳng $\Delta$ là $\vec{u} = (2;1;-3)$. Vecto này cùng phương với vecto $\vec{u}_2 = (-4;-2;6)$.
15. Chọn A.
$$
HD. Khoảng cách từ điểm A đến mặt phẳng (P) bằng $\frac{|4 + 2 + 3|}{\sqrt{4 + 4 + 1}} = 3.
$$

---
*101*

- 16. Chọn B.
- HD. Toạ độ tâm $I$ và bán kính $R$ của mặt cầu (S) lần lượt là $I(1;2;-3)$; $R = \sqrt{1+4+9-9} = \sqrt{5}$.
- 17. Chọn D. HD. Khoảng biến thiên là: $8,5 - 6 = 2,5$.
- 18. Chọn B.
- HD. $n = 20$. Tứ phân vị thứ nhất $Q_1 = 6,75$. Tứ phân vị thứ ba là $Q_3 = 7,5$. Do đó $\Delta_Q = 0,75$.
- 19. Chọn A.
- HD. Chọn giá trị đại diện cho mỗi nhóm sau đó tính số trung bình và độ lệch chuẩn theo định nghĩa.
- 20. Chọn A.
- HD. Gọi $A$ là biến cố: “Lá bài có chất rô”; $B$ là biến cố: “Lá bài có số chans”. Ta cần tính $P(A|B)$.
Có 5 số chans {2; 4; 6; 8; 10}. Có 4 chất {rô; cơ; bích; nhép} nên có $5 \cdot 4 = 20$ lá bài có số chans. Vậy $n(B) = 20$.
Có 5 lá bài số chans chất rô {2 rô; 4 rô; 6 rô; 8 rô; 10 rô}. Vậy $n(AB) = 5$.
$$
\text{Do đó } P(AB) = \frac{5}{52}, P(B) = \frac{20}{52} \Rightarrow P(A|B) = \frac{P(AB)}{P(B)} = \frac{5}{20} = \frac{1}{4}.
$$

- 21. Chọn B.
- HD. Kí hiệu $G$ là con, $T$ là con trai. Gọi $A$ là biến cố: “Cả hai là con”; $B$ là biến cố: “Người con đâu là con”. Ta phải tính $P(A|B)$.
$$
\text{Ta có } B = \{GT; GG\} \Rightarrow n(B) = 2; AB = \{GG\} \Rightarrow n(AB) = 1.
$$

$$
\text{Vậy } P(B) = \frac{1}{2}, P(AB) = \frac{1}{4} \Rightarrow P(A|B) = \frac{1}{2}.
$$

- 22. Chọn D.
- HD. Gọi $A$ là biến cố: “Tổng số chấm bằng 6”; $B$ là biến cố: “Số chấm trên hai con xúc xắc bé hơn 5”. Cần tìm $P(A|B)$.
$$
B = \{(1; 1); (1; 2); (1; 3); (1; 4); (2; 1); (2; 2); (2; 3); (2; 4); (3; 1); (3; 2); (3; 3); (3; 4); (4; 1); (4; 2); (4; 3); (4; 4)\}. \text{ Suy ra } n(B) = 16. \text{ Vậy } P(B) = \frac{16}{36}.
$$

---
*102*

$$
AB = A \cap B = \{(2; 4); (4; 2); (3; 3)\} \Rightarrow n(AB) = 3.
$$

$$
\text{Suy ra } P(AB) = \frac{3}{36}. \text{ Vậy } P(A|B) = \frac{P(AB)}{P(B)} = \frac{3}{16}.
$$

## B – Tự luận

23. a) Tập xác định $\mathbb{R}$.
Chiều biến thiên: $y' = -3x^2 + 6x$; $y' = 0 \Leftrightarrow x = 0$ hoặc $x = 2$.
Hàm số đồng biến trên $(0; 2)$. Hàm số nghịch biến trên hai khoảng $(-\infty; 0)$ và $(2; +\infty)$.
Điểm cực tiểu và điểm cực đại của đồ thị hàm số lần lượt là $(0; -2)$ và $(2; 2)$.
Giới hạn vô cực $\lim_{x \to -\infty} y = +\infty$; $\lim_{x \to +\infty} y = -\infty$.
Bảng biến thiên:
<table><tr><td>$x$</td><td>$-\infty$</td><td>0</td><td>2</td><td>$+\infty$</td></tr><tr><td>$y'$</td><td>-</td><td>0</td><td>+</td><td>-</td></tr><tr><td>$y$</td><td>$+\infty$</td><td>$-2$</td><td>2</td><td>$-\infty$</td></tr></table>
Đồ thị hàm số trong hình dưới đây:
Đồ thị nhận điểm uốn $I(1; 0)$ làm tâm đối xứng.
---
*103*

b) Ta có: $x^3 - 3x^2 + 5 - m = 0 \Leftrightarrow -x^3 + 3x^2 - 2 = 3 - m$.
Vậy phương trình đã cho có ba nghiệm phân biệt khi và chỉ khi đường thẳng $y = 3 - m$ cắt đồ thị hàm số $y = -x^3 + 3x^2 - 2$ tại ba điểm phân biệt. Điều này tương đương với $-2 < 3 - m < 2 \Leftrightarrow 1 < m < 5$.
c) Ta có $y' = -3x^2 + 6x = (-3x^2 + 6x - 3) + 3 = -3(x - 1)^2 + 3 \le 3, \forall x \in \mathbb{R}$.
Vậy tiếp tuyến có hệ số góc lớn nhất bằng 3 tại $x = 1$. Phương trình tiếp tuyến này là $y = y'(1)(x - 1) + y(1) \Leftrightarrow y = 3(x - 1) + 0 \Leftrightarrow y = 3x - 3$.
24. a) Tập xác định: $\mathbb{R} \setminus \{1\}$.
Chiều biến thiên: $y' = \frac{-1}{(x-1)^2} < 0, \forall x \neq 1$. vậy hàm số nghịch biến trên mỗi khoảng xác định $(-\infty; 1)$ và $(1; +\infty)$. Hàm số không có cực trị.
Giới hạn tại vô cực: $\lim_{x \to -\infty} y = 2$; $\lim_{x \to +\infty} y = 2$. vậy đường thẳng $y = 2$ là tiệm cận ngang của đồ thị hàm số.
Giới hạn vô cực: $\lim_{x \to 1^-} y = -\infty$; $\lim_{x \to 1^+} y = +\infty$. vậy đường thẳng $x = 1$ là tiệm cận đứng của đồ thị hàm số.
Bảng biến thiên:
<table><tr><td>$x$</td><td>$-\infty$</td><td>1</td><td>$+\infty$</td></tr><tr><td>$y'$</td><td>-</td><td>-</td><td>-</td></tr><tr><td>$y$</td><td>2</td><td>$-\infty$</td><td>$+\infty$</td></tr></table>
Đồ thị hàm số trong hình dưới đây:
Đồ thị hàm số nhận giao điểm $I(1; 2)$ của hai tiệm cận làm tâm đối xứng.
---
*104*

b) Đường thẳng $d: y = -x + m$ cắt đồ thị hàm số $y = \frac{2x-1}{x-1}$ tại hai điểm phân biệt khi và chỉ khi phương trình
$\frac{2x-1}{x-1} = -x + m \Leftrightarrow x^2 + (1-m)x + m - 1 = 0 (x \neq 1)$ có hai nghiệm phân biệt khác 1. Điều này tương đương với
$$
\begin{cases} \Delta = (1-m)^2 - 4(m-1) > 0 \\ 1+1-m+m-1 \neq 0 \end{cases} \Leftrightarrow m^2 - 6m + 5 > 0 \Leftrightarrow m \in (-\infty; 1) \cup (5; +\infty).
$$

c) Lấy điểm $M\left(t; \frac{2t-1}{t-1}\right)$ bất kì thuộc đồ thị (H) với $t \neq 1$. Phương trình tiếp tuyến của đồ thị (H) tại tiếp điểm $M$ là
$$
\Delta: y = y'(t)(x-t) + y(t) \text{ hay } \Delta: y = \frac{-1}{(t-1)^2}(x-t) + \frac{2t-1}{t-1}.
$$

Đường thẳng $\Delta$ cắt tiệm cận đứng tại điểm $A\left(1; \frac{2t}{t-1}\right)$. Ta có $IA = \frac{2}{|t-1|}$.
Đường thẳng $\Delta$ cắt tiệm cận ngang tại điểm $B(2t-1; 2)$. Ta có $IB = 2|t-1|$.
Vậy diện tích tam giác $IAB$ là $S_{\Delta IAB} = \frac{1}{2} IA \cdot IB = \frac{1}{2} \cdot \frac{2}{|t-1|} \cdot 2|t-1| = 2$ (đvdt).
25. a) Tập xác định: $\mathbb{R} \setminus \{0\}$.
Chiều biến thiên:
$$
\text{Ta có: } y = -\frac{x^2 + x + 1}{x} = -x - 1 - \frac{1}{x} \Rightarrow y' = -1 + \frac{1}{x^2} = \frac{1-x^2}{x^2}; y' = 0 \Leftrightarrow x = \pm 1.
$$

Hàm số nghịch biến trên các khoảng $(-\infty; -1)$ và $(1; +\infty)$.
Hàm số đồng biến trên các khoảng $(-1; 0)$ và $(0; 1)$.
Điểm cực tiểu và điểm cực đại của đồ thị hàm số lần lượt là $(-1; 1)$ và $(1; -3)$.
---
*105*

Các giới hạn:
$$
\lim_{x \to -\infty} y = +\infty; \lim_{x \to +\infty} y = -\infty.
$$

$\lim_{x \to \pm\infty} [y - (-x - 1)] = \lim_{x \to \pm\infty} \left(-\frac{1}{x}\right) = 0$. vậy đường thẳng $y = -x - 1$ là tiệm cận xiên của đồ thị.
$\lim_{x \to 0^-} y = +\infty; \lim_{x \to 0^+} y = -\infty$. vậy trục tung là tiệm cận đứng của đồ thị.
Bảng biến thiên:
<table><tr><td>x</td><td>-∞</td><td>-1</td><td>0</td><td>1</td><td>+∞</td></tr><tr><td>y'</td><td>-</td><td>0</td><td>+</td><td>+</td><td>0</td><td>-</td></tr><tr><td>y</td><td>+∞</td><td>1</td><td>+∞</td><td>-3</td><td>-∞</td></tr></table>
Đồ thị hàm số trong hình dưới đây:
Đồ thị hàm số nhận giao điểm $I(0; -1)$ của hai tiệm cận làm tâm đối xứng.
b) Hoành độ giao điểm của đồ thị hàm số $y = -\frac{x^2 + x + 1}{x}$ và đường thẳng $d: y = -2x + m$ (nếu có) là nghiệm của phương trình
$$
-\frac{x^2 + x + 1}{x} = -2x + m \Leftrightarrow x^2 - (1+m)x - 1 = 0 (x \neq 0). (*)
$$

---
*106*

Phương trình (*) có $ac = -1 < 0$ nên luôn có hai nghiệm trái dấu. vậy với mọi $m$, đường thẳng luôn cắt đồ thị tại hai điểm $A(x_1; -2x_1 + m)$ và $B(x_2; -2x_2 + m)$ thuộc hai nhánh của đồ thị, ở đó $x_1$ và $x_2$ là hai nghiệm của phương trình (*). Ta có:
$$
\begin{aligned} AB^2 &= (x_1 - x_2)^2 + ((-2x_1 + m) - (-2x_2 + m))^2 \\ &= 5(x_1 - x_2)^2 = 5[(x_1 + x_2)^2 - 4x_1x_2]. \end{aligned}
$$

Theo định lí Viète ta có $AB^2 = 5[(1+m)^2 + 4] \ge 20 \forall m$.
Vậy $AB \ge 2\sqrt{5}$. Dấu bằng xảy ra khi $m = -1$, tức là $d: y = -2x - 1$ là đường thẳng đi qua hai điểm cực trị $A(-1;1)$ và $B(1;-3)$.
$$
26. a) Ta có $y' = \frac{x^2 + 2x}{(x+1)^2}; y' = 0 \Leftrightarrow \begin{cases} x = -2 \\ x = 0. \end{cases}$
$$

Bảng biến thiên:
<table><tr><td>$x$</td><td>$-\infty$</td><td>$-2$</td><td>$-1$</td><td>$0$</td><td>$+\infty$</td></tr><tr><td>$y'$</td><td>$+$</td><td>$0$</td><td>$-$</td><td>$-$</td><td>$0$</td><td>$+$</td></tr><tr><td>$y$</td><td>$-\infty$</td><td>$-4$</td><td>$-\infty$</td><td>$+\infty$</td><td>$0$</td><td>$+\infty$</td></tr></table>
---
*107*

b) Đặt $x = \cos\alpha$, ta có $M = \frac{\cos^2\alpha}{\cos\alpha + 1} = \frac{x^2}{x + 1}$, $x \in (-1; 1]$.
Dựa vào câu a, ta có bằng biến thên của hàm số $f(x) = \frac{x^2}{x + 1}$ trên $(-1; 1]$ dưới đây:
<table><tr><td>$x$</td><td>$-1$</td><td>$0$</td><td>$1$</td></tr><tr><td>$f'(x)$</td><td colspan="3">$-$ $0 $ $+$</td></tr><tr><td>$f(x)$</td><td colspan="3">$+\infty$ $0$ $\frac{1}{2}$</td></tr></table>
Suy ra $\min_{\alpha} \frac{\cos^2\alpha}{\cos\alpha + 1} = \min_{x \in (-1; 1]} \frac{x^2}{x + 1} = 0$ khi $x = 0 \Leftrightarrow \cos\alpha = 0 \Leftrightarrow \alpha = \frac{\pi}{2} + k\pi$ và không tồn tại giá trị lớn nhất.
27. a) Ta có $HN = x \cot\alpha$; $MN = 2x \cot\alpha$.
Thể tích khối chóp là $V = \frac{1}{3}MN^2 \cdot SH = \frac{4}{3}x^3 \cot^2\alpha$.
Ta tính $\cot^2\alpha$ theo $R$ và $x$.
Từ đằng thức $SH = IH + IS$ ta có $x = R + \frac{R}{\cos\alpha}$.
Do đó $\cos\alpha = \frac{R}{x - R}$. Suy ra
$$
\sin^2 \alpha = 1 - \cos^2 \alpha = 1 - \frac{R^2}{(x - R)^2} = \frac{x^2 - 2Rx}{(x - R)^2}; \cot^2 \alpha = \frac{\cos^2 \alpha}{\sin^2 \alpha} = \frac{R^2}{x(x - 2R)}.
$$

Từ đó ta được $V = \frac{4R^2x^2}{3(x - 2R)}$.
b) Xét hàm số $f(x) = \frac{4R^2x^2}{3(x - 2R)}$ với $x > 2R$.
Ta có $f'(x) = \frac{12R^2x^2 - 48R^3x}{9(x - 2R)^2} = \frac{12R^2x(x - 4R)}{9(x - 2R)^2}$; $f'(x) = 0 \Leftrightarrow x = 4R$.
---
*108*

Ta có bảng biến thiên:
<table><tr><td>x</td><td>2R</td><td>4R</td><td>+∞</td></tr><tr><td>f'(x)</td><td>-</td><td>0</td><td>+</td></tr><tr><td>f(x)</td><td colspan="3">+∞ &rarr; <sup>32</sup>&frasl;<sub>3</sub>R<sup>3</sup> &rarr; +∞</td></tr></table>
Vậy $\min_{x>2R} V = \frac{32}{3}R^3$ khi $x = 4R$.
$$
28. a) \int \left( 3x^2 - 2x + \frac{2}{x} \right) dx = x^3 - x^2 + 2\ln|x| + C.
$$

$$
b) \int \left( \sin x - \frac{3}{\cos^2 x} + 1 \right) dx = -\cos x - 3\tan x + x + C.
$$

$$
c) \int \left[ (3x - 1)^2 - 2\sqrt{x} + \sin x - 1 \right] dx = \frac{1}{9}(3x - 1)^3 - \frac{4}{3}x\sqrt{x} - \cos x - x + C.
$$

$$
29. a) Ta có: \int_{0}^{\frac{\pi}{4}} \sin^2 \frac{x}{2} dx = \frac{1}{2} \int_{0}^{\frac{\pi}{4}} (1 - \cos x) dx = \frac{1}{2} (x - \sin x) \Big|_{0}^{\frac{\pi}{4}} = \frac{\pi}{8} - \frac{\sqrt{2}}{4}.
$$

$$
b) Ta có: \int_{0}^{1} (3x - 4x^3) dx + \int_{1}^{2} (4x^3 - 3x) dx = \left( \frac{3}{2}x^2 - x^4 \right) \Big|_{0}^{1} + \left( x^4 - \frac{3}{2}x^2 \right) \Big|_{1}^{2} = 11.
$$

c) Ta có:
$$
\begin{aligned} \int_{0}^{6} (|2x - 2| + 4x^2) dx &= \int_{0}^{1} (|2x - 2| + 4x^2) dx + \int_{1}^{6} (|2x - 2| + 4x^2) dx \\ &= \int_{0}^{1} (4x^2 - 2x + 2) dx + \int_{1}^{6} (4x^2 + 2x - 2) dx \\ &= \left( \frac{4}{3}x^3 - x^2 + 2x \right) \Big|_{0}^{1} + \left( \frac{4}{3}x^3 + x^2 - 2x \right) \Big|_{1}^{6} = 314. \end{aligned}
$$

$$
30. Ta có f(x) = \int f'(x) dx = \int (10x - e^x) dx = 5x^2 - e^x + C. Vì f(0) = 1 nên C = 2, suy ra f(x) = 5x^2 - e^x + 2. Vậy f(2) = 22 - e^2.
$$

---
*109*

- 31. a) Ta có $v(t) = \frac{3}{2}t^2 - 8t + c$; $v(0) = 15$. Từ đó suy ra $c = 15$; $a + b + c = 10$.
- b) Quăng đường ô tô đi được sau 10 giây kể từ lúc bắt đâu tăng tốc là
$$
s = \int_{0}^{10} v(t) dt = \int_{0}^{10} \left( \frac{3}{2}t^2 - 8t + 15 \right) dt = 250 \text{ (m).}
$$

- 32. Diện tích hình phẳng là $S = \int_{4}^{9} |\sqrt{x} - 2| dx = \int_{4}^{9} (\sqrt{x} - 2) dx = \frac{8}{3} \text{ (dvdt).}$
- 33. Thế tích khối tròn xoay tạo thành là $V = \pi \int_{1}^{2} (x^2 - 3x + 2)^2 dx = \frac{\pi}{30} \text{ (dvtt).}$
- 34. Ta có:
$$
\begin{aligned} (\overrightarrow{AB} + \overrightarrow{AD}) \cdot \overrightarrow{BC} &= \overrightarrow{AB} \cdot \overrightarrow{BC} + \overrightarrow{AD} \cdot (\overrightarrow{AC} - \overrightarrow{AB}) = \overrightarrow{AB} \cdot \overrightarrow{BC} + \overrightarrow{AD} \cdot \overrightarrow{AC} - \overrightarrow{AD} \cdot \overrightarrow{AB} \\ &= a \cdot a \cdot \cos 120^\circ + a \cdot a \cdot \cos 60^\circ - a \cdot a \cdot \cos 60^\circ = -\frac{a^2}{2}. \end{aligned}
$$

- 35. a) Ta có: $\overrightarrow{u}_{\Delta} = (1; 2; 2)$, $\overrightarrow{n}_{P} = (2; 1; -1)$
$$
\Rightarrow \sin(\Delta, (P)) = |\cos(\overrightarrow{u}_{\Delta}, \overrightarrow{n}_{P})| = \frac{|\overrightarrow{u}_{\Delta} \cdot \overrightarrow{n}_{P}|}{|\overrightarrow{u}_{\Delta}| \cdot |\overrightarrow{n}_{P}|} = \frac{\sqrt{6}}{9} \Rightarrow (\Delta, (P)) \approx 15,8^\circ.
$$

- b) Ta có: $\overrightarrow{n}_{Q} = [\overrightarrow{u}_{\Delta}, \overrightarrow{n}_{P}] = (-4; 5; -3)$ là một vecto pháp tuyến của mặt phẳng (Q).
Mặt phẳng (Q) đi qua $A(2; -2; 3)$ nên phương trình mặt phẳng (Q) là:
$$
-4(x - 2) + 5(y + 2) - 3(z - 3) = 0 \Leftrightarrow 4x - 5y + 3z - 27 = 0.
$$

- 36. a) ặt cầu có tâm $I(0; 0; 2)$, bán kính $R = 3$.
- b) Khoảng cách từ tâm $I$ đến mặt phẳng (P) là:
$$
d = d(I, (P)) = \frac{|-2 + 8|}{\sqrt{4 + 4 + 1}} = 2 < R = 3 \text{ nên mặt phẳng (P) cắt mặt cầu (S).}
$$

Bán kính của đường tròn là giao tuyến của (P) và (S) là:
$$
r = \sqrt{R^2 - d^2} = \sqrt{9 - 4} = \sqrt{5}.
$$

---
*110*

37. a) Đường thẳng $\Delta$ đi qua $A(3; 1; -1)$ và nhận $\vec{u} = (0; 1; 3)$ làm vecto chỉ phương.
Đường thẳng $\Delta'$ đi qua $B(1; -2; -5)$ và nhận $\vec{u'} = (1; 3; 0)$ làm vecto chỉ phương.
Ta có: $[\vec{u}, \vec{u'}] = (-9; 3; -1)$ và $\overrightarrow{AB} = (-2; -3; -4) \Rightarrow [\vec{u}, \vec{u'}] \cdot \overrightarrow{AB} = 13 \neq 0$ nên hai đường thẳng $\Delta$ và $\Delta'$ chéo nhau.
$$
\text{b) Ta có: } \cos(\Delta, \Delta') = |\cos(\vec{u}, \vec{u'})| = \frac{|\vec{u} \cdot \vec{u'}|}{|\vec{u}| \cdot |\vec{u'}|} = \frac{3}{10}.
$$

38. a) Ta có: $\overrightarrow{AB} = (2; 0; 2)$ là một vecto chỉ phương của đường thẳng $AB$.
Phương trình tham số của đường thẳng $AB$ là: $\begin{cases} x = 1 + 2t \\ y = 2 \\ z = 2t. \end{cases}$
b) Mặt cầu đường kính $AB$ có tâm $I$ là trung điểm của $AB$, ta có $I = (2; 2; 1)$ và bán kính mặt cầu đường kính $AB$ là $IA = \sqrt{1+0+1} = \sqrt{2}$.
Phương trình mặt cầu đường kính $AB$ là: $(x - 2)^2 + (y - 2)^2 + (z - 1)^2 = 2$.
c) Ta có: $[\overrightarrow{OA}, \overrightarrow{OB}] = (4; -2; -4) = 2(2; -1; -2)$ là một vecto pháp tuyến của mặt phẳng $(OAB)$ nên phương trình mặt phẳng $(OAB)$ là:
$$
2(x - 0) - 1(y - 0) - 2(z - 0) = 0 \Leftrightarrow 2x - y - 2z = 0.
$$

d) Gọi $I$ là trung điểm của $AB$ thì $I = (2; 2; 1)$ và
$$
MA^2 + MB^2 = (\overrightarrow{MI} + \overrightarrow{IA})^2 + (\overrightarrow{MI} + \overrightarrow{IB})^2 = 2MI^2 + IA^2 + IB^2,
$$

do đó $MA^2 + MB^2$ nhỏ nhất khi $MI$ nhỏ nhất hay $M$ là hình chiếu vuông góc của điểm $I$ trên mặt phẳng $(Oxy)$, suy ra $M(2; 2; 0)$.
$$
\begin{array}{l} 39. \text{ Ta có } OA = 20 \text{ (m) nên } \begin{cases} x_A = OA \cdot \cos 30^\circ = 10 \\ y_A = OA \cdot \cos 60^\circ = 10\sqrt{3} \\ z_A = 0 \end{cases} \text{ tức là } A(10; 10\sqrt{3}; 0) \\ \Rightarrow \overrightarrow{OA} = (10; 10\sqrt{3}; 0) = 10(1; \sqrt{3}; 0). \end{array}
$$

---
*111*

Mặt phẳng ($\alpha$) là mặt phẳng chứa $OA$ và trục $Oz$.
Trục $Oz$ có vecto chỉ phương là $\vec{k} = (0;0;1) \Rightarrow \vec{n} = [\overline{OA}, \vec{k}] = 10(\sqrt{3};-1;0)$ là một vecto pháp tuyến của mặt phẳng ($\alpha$). Phương trình mặt phẳng ($\alpha$) là:
$$
\sqrt{3}(x - 0) - 1(y - 0) + 0(z - 0) = 0 \Leftrightarrow \sqrt{3}x - y = 0.
$$

40. Theo Mục 2 bài 17 SGK Toán 12 tập hai, ta có:
$$
M(\cos 30^{\circ} \cos 60^{\circ}; -\cos 30^{\circ} \sin 60^{\circ}; \sin 30^{\circ}) = \left(\frac{\sqrt{3}}{4}; \frac{-3}{4}; \frac{1}{2}\right).
$$

Vì 1 đơn vị dài trong không gian $Oxyz$ tương ứng với 6 371 km trên thực tế.
Do đó 19 113 km trên thực tế ứng với $19\ 113 : 6\ 371 = 3$ đơn vị dài trong không gian $Oxyz$, tức là $OP = 3 + 1 = 4$. Do đó $\overline{OP} = 4\overline{OM} = (\sqrt{3};-3;2)$.
Vậy $P(\sqrt{3}; -3; 2)$.
41. a) Chọn giá trị đại diện cho mỗi nhóm ta có bảng số liệu:
<table><tr><td>Giá trị đại diện</td><td>72,5</td><td>73,5</td><td>74,5</td><td>75,5</td><td>76,5</td></tr><tr><td>Số lần đo dùng thiết bị 1</td><td>1</td><td>3</td><td>8</td><td>5</td><td>3</td></tr><tr><td>Số lần đo dùng thiết bị 2</td><td>3</td><td>4</td><td>6</td><td>5</td><td>2</td></tr></table>
Với mẫu số liệu về kết quả đo dùng thiết bị 1:
Cỡ mẫu là: $n = 1 + 3 + 8 + 5 + 3 = 20$.
Số trung bình là: $\bar{x} = \frac{1}{20}(1 \cdot 72,5 + \dots + 3 \cdot 76,5) = 74,8$.
Độ lệch chuẩn là: $s_1 = \sqrt{\frac{1}{20}(72,5^2 + \dots + 3 \cdot 76,5^2) - 74,8^2} \approx 1,05$.
Tương tự, với mẫu số liệu về kết quả đo dùng thiết bị 2 ta có:
$$
n = 20; \bar{y} = 74,45; s_2 \approx 1,20.
$$

b) Do $s_1 < s_2$ nên thiết bị 1 cho kết quả đo ổn định hơn.
42. Gọi $A$ là biến cố: “Người đó dùng thuốc A”, $B$ là biến cố: “Người đó dùng thuốc B”, $E$ là biến cố: “Người đó hạ huyết áp”, $F$ là biến cố: “Người đó không hạ huyết áp”.
Ta có:
$$
n(A) = 1\ 600 + 800 = 2\ 400, \ n(B) = 1\ 200 + 400 = 1\ 600,
$$

---
*112*

$$
n(E) = 1\,600 + 1\,200 = 2\,800, \quad n(F) = 800 + 400 = 1\,200,
$$

$$
n(EA) = 1\,600, \quad n(FB) = 400.
$$

$$
\text{a) } P(A) = \frac{2\,400}{4\,000}; \quad P(EA) = \frac{1\,600}{4\,000} \Rightarrow P(E|A) = \frac{P(EA)}{P(A)} = \frac{1\,600}{2\,400} = \frac{2}{3}.
$$

$$
\text{b) } P(E) = \frac{2\,800}{4\,000}; \quad P(EA) = \frac{1\,600}{4\,000} \Rightarrow P(A|E) = \frac{P(EA)}{P(E)} = \frac{1\,600}{2\,800} = \frac{4}{7}.
$$

$$
\text{c) } P(F) = \frac{1\,200}{4\,000}; \quad P(FB) = \frac{400}{4\,000} \Rightarrow P(B|F) = \frac{P(FB)}{P(F)} = \frac{400}{1\,200} = \frac{1}{3}.
$$

$$
\text{d) } P(B) = \frac{1\,600}{4\,000}; \quad P(FB) = \frac{400}{4\,000} \Rightarrow P(F|B) = \frac{P(FB)}{P(B)} = \frac{400}{1\,600} = \frac{1}{4}.
$$

43. • Tính $P(A)$: Ta có $\Omega = \{(a; b; c); 1 \le a, b, c \le 6\} \Rightarrow n(\Omega) = 6 \cdot 6 \cdot 6 = 216$.
$A = \{(a; b; c)\}$, trong đó $1 \le a, b, c \le 6$ và $a, b, c$ là các số nguyên dương phân biệt. Đó chính là một chỉnh hợp chập 3 của 6 phần tử $\{1; 2; 3; 4; 5; 6\}$.
$$
\text{Suy ra } n(A) = A_6^3 = 120. \text{ Vậy } P(A) = \frac{120}{216}.
$$

• Tính $P(B)$: Xét biến cố đối $\bar{B}$: “Số chấm xuất hiện trên mỗi con xúc xắc đều khác 6”. Mỗi kết quả thuận lợi cho $\bar{B}$ là một bộ ba số $(a; b; c)$, trong đó $a, b, c$ là các số nguyên dương bé hơn 6. Do đó theo quy tắc nhân số kết quả thuận lợi cho $\bar{B}$ là $5 \cdot 5 \cdot 5 = 125$. Vậy $P(\bar{B}) = \frac{125}{216}$.
$$
\text{Suy ra } P(B) = 1 - P(\bar{B}) = \frac{91}{216}.
$$

• Tính $P(AB)$: Mỗi kết quả thuận lợi cho $AB$ là một bộ ba $(a; b; c)$, trong đó $1 \le a, b, c \le 6$ và $a, b, c$ là các số nguyên dương khác nhau và có đúng một số bằng 6. Có 3 cách chọn một số bằng 6 và $A_5^2 = 20$ cách chọn hai số còn lại trong 5 số $\{1; 2; 3; 4; 5\}$. Theo quy tắc nhân ta có $3 \cdot 20 = 60$ kết quả thuận lợi.
$$
\text{Do đó } P(AB) = \frac{60}{216}.
$$

---
*113*

Từ các kết quả vừa tính, ta có:
$$
P(A|B) = \frac{P(AB)}{P(B)} = \frac{60}{91}; P(B|A) = \frac{P(AB)}{P(A)} = \frac{60}{120} = \frac{1}{2}.
$$

- 44. a) Gọi A là biến cố: “Cặp sinh double là song sinh cùng trúng” và B là biến cố: “Cặp sinh double có cùng giới tính”. Đặt $P(A) = p$.
$$
\text{Ta có } P(B|A) = 1, P(B|\bar{A}) = \frac{1}{2} \text{ và } P(B) = 0,34 + 0,3 = 0,64. \quad (*)
$$

Theo công thức xác suất toàn phần, ta có:
$$
P(B) = P(A) \cdot P(B|A) + P(\bar{A}) \cdot P(B|\bar{A}).
$$

Thay (*) vào ta được:
$$
0,64 = p + (1-p) \cdot \frac{1}{2} \Leftrightarrow 1,28 = 2p + 1 - p \Leftrightarrow p = 0,28.
$$

Vậy xác suất để cặp trẻ sinh double được chọn là cặp song sinh cùng trúng bằng 0,28.
$$
\text{b) Ta phải tính } P(A|B). \text{ Ta có } P(A|B) = \frac{P(AB)}{P(B)}. \quad (1)
$$

Theo công thức nhân xác suất ta có $P(AB) = P(A)P(B|A)$.
Theo câu a ta có $P(A) = 0,28$. Theo giả thiết $P(B|A) = 1$.
Từ công thức nhân xác suất ta có $P(AB) = P(A)P(B|A) = 0,28$.
Lại có $P(B) = 0,34 + 0,3 = 0,64$. Thay vào (1) ta được
$$
P(A|B) = \frac{P(AB)}{P(B)} = \frac{0,28}{0,64} = 0,4375.
$$

- 45. Kí hiệu A là biến cố: “Người đó mắc bệnh X”, B là biến cố: “Người đó có triệu chứng S”.
Xác suất để một người có triệu chứng S mắc bệnh X là $P(A|B)$.
Ta phải tính $P(A|B)$.
a) Theo đánh giá của bác sĩ M, nếu một người mắc bệnh X thì 90% khả năng người đó có triệu chứng S tức là $P(B|A) = 0,9$; nếu người đó không
---
*114*

mắc bệnh X thì xác suất người đó có triệu chứng S là 15% tức là $P(B|\bar{A}) = 0,15$.
Theo công thức Bayes:
$$
P(A|B) = \frac{P(A)P(B|A)}{P(A)P(B|A) + P(\bar{A})P(B|\bar{A})} = \frac{0,2 \cdot 0,9}{0,2 \cdot 0,9 + 0,8 \cdot 0,15} = \frac{0,18}{0,3} = 0,6.
$$

Vậy bác sĩ M kết luận: Nếu một người có triệu chứng S thì người đó mắc bệnh X với xác suất 0,6.
b) Theo bác sĩ N thì $P(B|A) = 0,95$ và $P(B|\bar{A}) = 0,1$. Thay vào công thức Bayes ta có:
$$
P(A|B) = \frac{P(A)P(B|A)}{P(A)P(B|A) + P(\bar{A})P(B|\bar{A})} = \frac{0,2 \cdot 0,95}{0,2 \cdot 0,95 + 0,8 \cdot 0,1} = \frac{0,19}{0,27} \approx 0,704.
$$

Vậy bác sĩ N kết luận: Nếu một người có triệu chứng S thì người đó mắc bệnh X với xác suất khoảng 0,704.
c) Theo bác sĩ P thì $P(B|A) = 0,99$ và $P(B|\bar{A}) = 0,01$. Thay vào công thức Bayes ta có:
$$
\begin{aligned} P(A|B) &= \frac{P(A)P(B|A)}{P(A)P(B|A) + P(\bar{A})P(B|\bar{A})} \\ &= \frac{0,2 \cdot 0,99}{0,2 \cdot 0,99 + 0,8 \cdot 0,01} = \frac{0,198}{0,206} \approx 0,961. \end{aligned}
$$

Bác sĩ P kết luận: Nếu một người có triệu chứng S thì người đó mắc bệnh X với xác suất khoảng 0,961.
---
*115*

## # ĐỀ MINH HOẠ KIỂM TRA CUỐI HỌC KÌ II

## A – Trắc nghiệm

<table><tr><td>1. C</td><td>2. A</td><td>3. A</td><td>4. D</td><td>5. D</td><td>6. A</td><td>7. C</td></tr><tr><td>8. B</td><td>9. A</td><td>10. D</td><td>11. B</td><td>12. C</td><td>13. B</td><td>14. D</td></tr><tr><td>15. C</td><td>16. A</td><td>17. C</td><td>18. B</td><td>19. C</td><td>20. C</td><td>21. B</td></tr><tr><td>22. C</td><td>23. A</td><td>24. B</td><td>25. A</td><td>26. D</td><td>27. C</td><td>28. B</td></tr><tr><td>29. C</td><td>30. B</td><td>31. A</td><td>32. B</td><td>33. B</td><td>34. C</td><td>35. B</td></tr></table>
### Hướng dẫn giải

Câu 14. Ta có:
$$
\begin{aligned} P(B) \cdot P(A|B) &= P(A) \cdot P(B|A) \Rightarrow P(B) = 0,4 \cdot 0,3 : 0,7 = \frac{6}{35} \\ \Rightarrow P(\bar{B}) &= 1 - P(B) = \frac{29}{35}. \end{aligned}
$$

Câu 26. Gọi biến cố A: “Xạ thủ đó bắn trúng bia số 1”; B: “Xạ thủ đó bắn trúng bia số 2”.
$$
\text{Ta có } P(A) = 0,8; P(B) = 0,9; P(AB) = 0,75.
$$

Biết xạ thủ đó bắn không trúng bia số 1, xác suất để xạ thủ đó bắn trúng bia số 2 là
$$
P(B|\bar{A}) = \frac{P(B\bar{A})}{P(\bar{A})} = \frac{P(B) - P(BA)}{1 - P(A)} = \frac{0,9 - 0,75}{1 - 0,8} = \frac{3}{4}.
$$

Câu 28. Hoành độ điểm cân bằng là nghiệm của phương trình
$$
-0,01e^x + 19 = 0,09e^x + 1 \Rightarrow 0,1e^x = 18 \Rightarrow x = \ln 180.
$$

$$
\text{Suy ra tung độ điểm cân bằng là } y = 0,09 \cdot e^{\ln 180} + 1 = 17,2.
$$

Thặng dư sản xuất cho sản phẩm đã cho là
$$
\int_{0}^{\ln 180} |17,2 - 0,09e^x - 1| dx \approx 68,02.
$$

---
*116*

Thặng dư tiêu dùng cho sản phẩm đã cho là
$$
\int_{0}^{\ln 100} |-0,01e^x + 19 - 17,2| \, dx \approx 7,56.
$$

**Câu 29.** Xét phương trình $-5t + 10 = 0 \Leftrightarrow t = 2$.
Do vậy, kể từ lúc người lái đạp phanh thi sau 2 giây ô tô đứng hẩn.
Quăng đường ô tô đi được kể từ lúc người lái đạp phanh đến khi ô tô đứng hẩn là
$$
s = \int_{0}^{2} (-5t + 10) \, dt = \left[ -\frac{5}{2}t^2 + 10t \right]_{0}^{2} = 10 \, (\text{m}).
$$

**Câu 30.** Gọi $H$ là hình chiếu của $C$ trên mặt phẳng ($P$). Khoảng cách từ điểm $C$
$$
\text{tới mặt phẳng } (P) \text{ là } d(C; (P)) = CH = \frac{|1 + 4 - 4 + 5|}{\sqrt{1 + 2^2 + 2^2}} = 2.
$$

Vùng quan sát là hình tròn tâm $H$ bán kính $HA$ và có diện tích là
$$
\pi \cdot (CH \cdot \tan 65^{\circ})^2 \approx 57,8.
$$

**Câu 31.** Ta có $d_1 // d_2$ nên hai đường thẳng đó xác định duy nhất một mặt phẳng ($P$).
Giả sử có đường thẳng $d$ cắt cả 4 đường thẳng đã cho thi $d$ phải thuộc ($P$).
Kiểm tra được các đường thẳng $d_3, d_4$ cắt ($P$) lần lượt tại $A$ và $B$. Vậy có duy nhất đường thẳng $AB$ cắt cả 4 đường thẳng đã cho.
**Câu 32.** Ta có: $P\left(\frac{\sqrt{6}}{4}; \frac{\sqrt{6}}{4}; \frac{1}{2}\right)$, $Q\left(\frac{\sqrt{2}}{4}; \frac{\sqrt{2}}{4}; \frac{\sqrt{3}}{2}\right)$.
$$
\text{Từ đó } \cos(\widehat{POQ}) = \frac{\overline{OP} \cdot \overline{OQ}}{|\overline{OP}| \cdot |\overline{OQ}|} = \frac{\sqrt{3}}{2} \Rightarrow \widehat{POQ} = \frac{\pi}{6}.
$$

Khoảng cách trên mặt đất từ $P$ tới $Q$ là
$$
\frac{30 \cdot 2\pi}{360} \cdot 6\,371 \approx 3\,335,8478.
$$

**Câu 33.** Gọi biến cố $A$: “Lấy từ chuồng I ra được thỏa trắng”;
$B$: “Lấy từ chuồng II ra được thỏa trắng”;
---
*117*

Ta có: $P(A) = \frac{10}{16}$; $P(\bar{A}) = \frac{6}{16}$;
$$
P(B|A) = \frac{5}{13}; P(B|\bar{A}) = \frac{4}{13}.
$$

$$
\text{Vậy } P(B) = P(A) \cdot P(B|A) + P(\bar{A}) \cdot P(B|\bar{A}) = \frac{10}{16} \cdot \frac{5}{13} + \frac{6}{16} \cdot \frac{4}{13} = \frac{37}{104}.
$$

Câu 34. Gọi biến cố $M$: “Người đó macc bệnh”;
$D$: “Người đó có xét nghiệm dương tính”.
$$
\text{Ta có } P(M) = 0,01\% = 0,0001 \Rightarrow P(\bar{M}) = 1 - 0,0001 = 0,9999.
$$

Trong số những người không macc bệnh nhưng có 5% số người có xét nghiệm dương tính nên
$$
P(D|\bar{M}) = 5\% = 0,05.
$$

Nếu một người macc bệnh thì xác suất xét nghiệm cho kết quả dương tính là 90% nên $P(D|M) = 90\% = 0,9$.
Khi một người xét nghiệm có kết quả dương tính thì khả năng macc bệnh của người đó là $P(M|D)$. Áp dụng công thức Bayes, ta có
$$
\begin{aligned} P(M|D) &= \frac{P(M) \cdot P(D|M)}{P(M) \cdot P(D|M) + P(\bar{M}) \cdot P(D|\bar{M})} \\ &= \frac{0,0001 \cdot 0,9}{0,0001 \cdot 0,9 + 0,9999 \cdot 0,05} = 0,1797\%. \end{aligned}
$$

Câu 35. Gọi $A$ là biến cố: “Vận động viên được chọn thuộc đội I”;
$V$ là biến cố: “Vận động viên đạt huy chương vàng”.
$$
\text{Ta có: } P(A) = \frac{6}{14} = \frac{3}{7}; P(\bar{A}) = 1 - P(A) = \frac{4}{7};
$$

$$
P(V|A) = 0,65; P(V|\bar{A}) = 0,55.
$$

Xác suất để vận động viên được chọn thuộc đội I khi vận động viên ấy đạt huy chương vàng được tính theo công thức Bayes là
$$
P(A|V) = \frac{P(A) \cdot P(V|A)}{P(A) \cdot P(V|A) + P(\bar{A}) \cdot P(V|\bar{A})} = \frac{\frac{3}{7} \cdot 0,65}{\frac{3}{7} \cdot 0,65 + \frac{4}{7} \cdot 0,55} = \frac{39}{83}.
$$

---
*118*

## B – Tự luận

**Câu 36.** Chọn hệ trục Oxy sao cho $A(-1,1; 0)$, $B(1,1; 0)$, khi đó ta có $C(1,1; 4)$, $D(-1,1; 4)$, $E(0; 5,5)$.
Phương trình của parabol có dạng $(P): y = ax^2 + bx + c$. Do $(P)$ đi qua $C, D, E$ nên có phương trình
$$
y = -\frac{150}{121}x^2 + 1,5.
$$

Vậy diện tích của cánh cửa gỗ là
$$
2,2 \cdot 4 + \int_{-1,1}^{1,1} \left| -\frac{150}{121}x^2 + 1,5 \right| dx = 11 \ (m^2).
$$

Vậy chi phí sản xuất cánh cửa gỗ đã cho là $11 \cdot 30 = 330$ (triệu đồng).
**Câu 37.** Ta có một vecto pháp tuyến của mặt phẳng $(P)$ là $\vec{n} = (1; 2; -2)$.
Một vecto chỉ phương của đường thẳng $d$ là $\vec{u} = (2; -1; 1)$.
Ta có:
$$
\sin(d, (P)) = \frac{|\vec{n} \cdot \vec{u}|}{|\vec{n}| \cdot |\vec{u}|} = \frac{|2 - 2 - 2|}{3 \cdot \sqrt{6}} = \frac{2}{3\sqrt{6}} \Rightarrow (d, (P)) \approx 15,79^{\circ}.
$$

**Câu 38.** Gọi $A$ là biến cố: “Bạn Sơn lấy được chiếc bút bi xanh”; $B$ là biến cố: “Bạn Tùng lấy được chiếc bút bi đỏ”.
$$
\text{Vì } n(A) = 10 \text{ nên } P(A) = \frac{10}{16} = \frac{5}{8}.
$$

Nếu $A$ xảy ra tức là Sơn lấy được chiếc bút bi xanh thì trong hộp còn lại 9 chiếc bút bi xanh và 6 chiếc bút bi đỏ.
$$
\text{Vậy } P(B|A) = \frac{6}{15}.
$$

Theo công thức nhân xác suất:
$$
P(AB) = P(A) \cdot P(B|A) = \frac{5}{8} \cdot \frac{6}{15} = \frac{1}{4}.
$$

Vậy xác suất bạn Sơn lấy được chiếc bút bi xanh và Tùng lấy được chiếc bút bi đỏ là $\frac{1}{4}$.
---
*119*

Nhà xuất bản Giáo dục Việt Nam xin trân trọng cảmony các tác giả có tác phẩm, tư liệu được sử dụng, trích dẫn trong cuốn sách này.
### Chịu trách nhiệm xuất bản:

Chủ tịch Hội đồng thành viên klôm Tổng Giám đốc NGUYỄN TIẾN THANH
### Chịu trách nhiệm nội dung:

Tổng blôn tập PHẠM VĨNH THÁI
Blôn tập nội dung: VỮ THỊ VÂN - LƯU THẾ SƠN
Thiết kế sách: NGUYỄN THÀNH TRUNG
Trình bày bia: NGUYỄN BÍCH LA
Sửa bản in: PHẠM THỊ TÌNH - NGUYỄN DUY LONG
Chế bản: CTCP DỊCH VỤ XUẤT BẢN GIÁO DỤC HÀ NỘI
### Bản quyền thuộc Nhà xuất bản Giáo dục Việt Nam.

Tất cả các phần của nội dung cuốn sách này đều không được sao chép, lưu trữ, chuyển thể dưới bất kì hình thức nào khi chưa có sự cho phép bằng văn bản của Nhà xuất bản Giáo dục Việt Nam.
## BÀI TẬP TOÁN 12 - Tập hai

Mã số: G1BHZT002H24
In 10.000 bản, (QĐ In số 07BT), khô 17 x 24 cm.
Đơn vị In: Công ty TNHH một thành viên In Đăk Lăk
Địa chỉ: 45 Nguyễn Tất Thành, P. Tân An, TP. Buôn Ma Thuột, tỉnh Đăk Lăk
Số ĐKXB: 02-2024/CXBIPH/29-2316/GD
Số QĐXB: 56 SBT/QĐ-GD-HCM ngày 28 tháng 5 năm 2024
In xong và nộp lưu chiếu tháng 6 năm 2024.
Mã số ISBN: Tập một: 978-604-0-39163-6
Tập hai: 978-604-0-39164-3
