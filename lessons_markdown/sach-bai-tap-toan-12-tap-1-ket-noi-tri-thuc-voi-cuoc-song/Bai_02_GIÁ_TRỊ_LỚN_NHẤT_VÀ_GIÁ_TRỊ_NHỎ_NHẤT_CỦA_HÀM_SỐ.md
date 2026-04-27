# Bai 02 GIÁ TRỊ LỚN NHẤT VÀ GIÁ TRỊ NHỎ NHẤT CỦA HÀM SỐ

================================================================================

b) Tập xác định của hàm số là $\mathbb{R}$.
Ta có: $y' = \frac{x^2 + 2 - 2x^2}{(x^2 + 2)^2} = \frac{2 - x^2}{(x^2 + 2)^2}$; $y' = 0 \Leftrightarrow x = -\sqrt{2}$ hoặc $x = \sqrt{2}$.
Lập bảng biến thiên của hàm số:
<table><tr><td>$x$</td><td>$-\infty$</td><td>$-\sqrt{2}$</td><td>$\sqrt{2}$</td><td>$+\infty$</td></tr><tr><td>$y'$</td><td>$-$</td><td>$0$</td><td>$+$</td><td>$0$</td><td>$-$</td></tr><tr><td>$y$</td><td>$0$</td><td>$\frac{-\sqrt{2}}{4}$</td><td>$\frac{\sqrt{2}}{4}$</td><td>$0$</td></tr></table>
Từ bảng biến thiên, ta được:
$$
\min_{\mathbb{R}} y = y(-\sqrt{2}) = \frac{-\sqrt{2}}{4}; \max_{\mathbb{R}} y = y(\sqrt{2}) = \frac{\sqrt{2}}{4}.
$$

$$
1.14. \text{ a) Ta có: } f'(x) = \sqrt{4 - x^2} + \frac{-x^2}{\sqrt{4 - x^2}} = \frac{4 - 2x^2}{\sqrt{4 - x^2}};
$$

$$
f'(x) = 0 \Leftrightarrow x = \sqrt{2} \text{ hoặc } x = -\sqrt{2}.
$$

$$
f(-2) = f(2) = 0; f(\sqrt{2}) = 2; f(-\sqrt{2}) = -2.
$$

$$
\text{Do đó, } \min_{[-2;2]} f(x) = f(-\sqrt{2}) = -2; \max_{[-2;2]} f(x) = f(\sqrt{2}) = 2.
$$

b) Ta có: $f'(x) = 1 + \sin x$; trong khoảng $(-\frac{\pi}{2}; \frac{\pi}{2})$, phương trình $f'(x) = 0$ vô nghiệm;
$$
f(\frac{\pi}{2}) = \frac{\pi}{2}; f(-\frac{\pi}{2}) = -\frac{\pi}{2}.
$$

$$
\text{Vậy } \min_{[-\frac{\pi}{2};\frac{\pi}{2}]} f(x) = f(-\frac{\pi}{2}) = -\frac{\pi}{2}; \max_{[-\frac{\pi}{2};\frac{\pi}{2}]} f(x) = f(\frac{\pi}{2}) = \frac{\pi}{2}.
$$

1.15. Xét $x \in (0;2)$, ta có: $f(x) = 2x - 1$ suy ra $f'(x) = 2 \neq 0$ với mọi $x \in (0;2)$. Mặt khác, $f(0) = -1$; $f(2) = 3$.
---
*78*

Xét $x \in (2;3)$, ta có: $f(x) = x^2 - 5x + 9$ suy ra $f'(x) = 2x - 5 = 0 \Leftrightarrow x = \frac{5}{2}$ (thoả mãn điều kiện). Mặt khác, $f(\frac{5}{2}) = \frac{11}{4}$; $f(3) = 3$.
Vậy $\min_{[0;3]} f(x) = f(0) = -1$; $\max_{[0;3]} f(x) = f(2) = f(3) = 3$.
1.16. a) Ta có: $P' = -\frac{3}{10}s^2 + 12s$; $P' = 0 \Leftrightarrow s = 0$ hoặc $s = 40$.
Lập bảng biến thiên hàm số:
<table><tr><td>s</td><td>0</td><td>40</td><td>+∞</td></tr><tr><td>P'</td><td>+</td><td>0</td><td>-</td></tr><tr><td>P</td><td>400</td><td>3 600</td><td>-∞</td></tr></table>
Vậy để mang lại lợi nhuận tối đa, số tiền công ty phải chi choảng cáo là 40 nghìn USD.
b) Từ bảng biến thiên suy ra:
+ Lợi nhuận của công ty tăng dẫn khi số tiền chi choảng cáo tăng từ 0 đến 40 nghìn USD.
+ Lợi nhuận của công ty giảm dẫn khi số tiền chi choảng cáo lớn hơn 40 nghìn USD và khi đó, càng tăng tiềnảng cáo thì lợi nhuận càng giảm.
1.17. a) Ta có: $C'(x) = 3,6(-\frac{2500}{x^2} + 1)$; $C'(x) = 0 \Leftrightarrow x = 50$ (do $x \in [10;75]$).
Mặt khác, $C(10) = 936$; $C(50) = 360$; $C(75) = 390$. vậy xe tải đi với tốc độ 50 dặm/giờ thì chi phí nhiên liệu sẽ ít nhất.
b) Trong trường hợp người lái xe tải được trả lương 28 USD/giờ (khi xe chạy) thì chi phí $C(x)$ khi lái xe s dặm là
$$
C(x) = 28 \cdot \frac{s}{x} + \frac{s}{200} \left( \frac{2500}{x} + x \right) = s \left( \frac{81}{2x} + \frac{x}{200} \right).
$$

Ta có: $C'(x) = s(-\frac{81}{2x^2} + \frac{1}{200})$. Suy ra $C'(x) < 0$ với mọi $x \in [10;75]$, tức là hàm số $C(x)$ nghịch biến trên đoạn này.
Vậy khi xe tải di chuyển với tốc độ 75 dặm/giờ thì sẽ tiếtniêm chi phí nhất.
---
*79*

1.18. Xét hàm số $I = \frac{a}{x^2} + \frac{b}{(s-x)^2}$, $0 < x \le s$.
$$
\text{Ta có: } I' = -\frac{2a}{x^3} + \frac{2b}{(s-x)^3} = \frac{2[bx^3 - a(s-x)^3]}{x^3(s-x)^3}, \quad 0 < x < s.
$$

$$
\text{Do đó: } I' = 0 \Leftrightarrow \frac{x}{s-x} = \frac{\sqrt[3]{a}}{\sqrt[3]{b}} \Leftrightarrow x = \frac{s\sqrt[3]{a}}{\sqrt[3]{a} + \sqrt[3]{b}}.
$$

Lập bảng biến thiên hàm số:
<table><tr><td>x</td><td>0</td><td colspan="3">$\frac{s\sqrt[3]{a}}{\sqrt[3]{a} + \sqrt[3]{b}}$</td><td>s</td></tr><tr><td>I'</td><td></td><td>-</td><td>0</td><td>+</td><td></td></tr><tr><td>I</td><td>$+\infty$</td><td colspan="3">$I(x)$</td><td>$+\infty$</td></tr></table>
Vậy tại điểm P trên đoạn AB và cách A một khoảng $PA = x = \frac{s\sqrt[3]{a}}{\sqrt[3]{a} + \sqrt[3]{b}}$ (m) thì nhiệt độ sẽ thấp nhất.
1.19. Ta có:
$$
R(\theta) = \frac{v_0^2 \sqrt{2}}{16} (\cos \theta \sin \theta - \cos^2 \theta) = \frac{v_0^2 \sqrt{2}}{32} (\sin 2\theta - \cos 2\theta - 1), 45^{\circ} < \theta < 90^{\circ}.
$$

$$
\text{Do đó: } R'(\theta) = \frac{v_0^2 \sqrt{2}}{16} (\cos 2\theta + \sin 2\theta); \quad R'(\theta) = 0 \Leftrightarrow 2\theta = 135^{\circ} \Leftrightarrow \theta = 67,5^{\circ} \quad (\text{do } 45^{\circ} < \theta < 90^{\circ}). \quad \text{Mặt khác, } R(45^{\circ}) = 0; R(67,5^{\circ}) = \frac{v_0^2(2-\sqrt{2})}{32}; R(90^{\circ}) = 0.
$$

Bảng biến thiên:
<table><tr><td></td><td>45°</td><td colspan="2">67,5°</td><td>90°</td></tr><tr><td>R'</td><td></td><td>+</td><td>0</td><td>-</td></tr><tr><td>R</td><td>0</td><td colspan="3">$\frac{v_0^2(2-\sqrt{2})}{32}$</td><td>0</td></tr></table>
---
*80*

Vậy khi góc ném $\theta = 67,5^\circ$ thi quăng đường $R$ là lớn nhất và bằng $\frac{v_0^2(2 - \sqrt{2})}{32}$ feet, trong đó $v_0$ (feet/giây) là vận tốc ban đâu của vật.
1.20. a) Vận tốc của xe là $v(t) = s'(t) = -10\pi \sin \pi t$ (cm/s).
Do đó, gia tốc của xe là $a(t) = v'(t) = -10\pi^2 \cos \pi t$ (cm/s²).
Ta có: $v'(t) = 0 \Leftrightarrow t \in \{\frac{1}{2}; \frac{3}{2}; \frac{5}{2}; \frac{7}{2}\}$ (do $t \in [0;4]$).
Mặt khác, $v(0) = v(4) = 0$; $v(\frac{1}{2}) = v(\frac{3}{2}) = v(\frac{5}{2}) = v(\frac{7}{2}) = -10\pi$.
Tốc độ là độ lớn của vận tốc, tức là $|v(t)|$.
Vậy tốc độ lớn nhất của xe là $10\pi$ (cm/s), đạt được tại các thời điểm: $\frac{1}{2}; \frac{3}{2}; \frac{5}{2}; \frac{7}{2}$ giây.
Tại các thời điểm đó, xe đều có gia tốc bằng 0 và tại vị trí $s = 0$ (tức là ở vị trí xe đứng yên, khi mà chưa kéo lò xo).
b) Ta có: $a'(t) = 10\pi^3 \sin \pi t$; $a'(t) = 0 \Leftrightarrow t \in \{0;1;2;3;4\}$.
Khi đó, $a(0) = a(2) = a(4) = -10\pi^2$; $a(1) = a(3) = 10\pi^2$.
Độ lớn gia tốc của xe là $|a(t)|$. Do đó, độ lớn gia tốc là lớn nhất tại các thời điểm $0; 1; 2; 3; 4$ giây.
Khi $t = 0; 2; 4$ giây, xe ở vị trí $s = 10$ (cm); khi $t = 1; 3$ giây, xe ở vị trí $s = -10$ (cm).
Vậy độ lớn gia tốc của xe lớn nhất tại các vị trí $s = 10$ (cm) hoặc $s = -10$ (cm) (tức là khi xe ở mép phải hoặc mép trái của quăng đường dao động) và tại các vị trí đó, vận tốc của xe đều bằng 0.
## BÀI 3 ĐƯỜNG TIỆM CẬN CỦA ĐỒ THỊ HÀM SỐ

1.21. Ta có $\lim_{x \to 2} f(x) = \lim_{x \to 2} \frac{(x-2)(x+5)}{x-2} = \lim_{x \to 2} (x+5) = 7$. nữa, hàm số $y = f(x)$ liên tục tại mọi điểm $x \neq 2$. Do đó, đồ thị hàm $f(x)$ không có tiệm cận đứng.
---
*81*

- 1.22. a) Đồ thị hàm số có tiệm cận đứng là đường thẳng $x = \frac{3}{2}$, tiệm cận ngang là đường thẳng $y = \frac{1}{2}$.
- b) Đồ thị hàm số có tiệm cận đứng là đường thẳng $x = -2$, tiệm cận ngang là đường thẳng $y = 3$.
- 1.23. a) Ta có $y = x + 1 - \frac{3}{x-2}$. Đồ thị hàm số có tiệm cận đứng là đường thẳng $x = 2$, tiệm cận xiên là đường thẳng $y = x + 1$.
- b) Ta có $y = 3x - 1 + \frac{1}{x+3}$. Đồ thị hàm số có tiệm cận đứng là đường thẳng $x = -3$, tiệm cận xiên là đường thẳng $y = 3x - 1$.
- 1.24. Từ bảng biến thiên, ta thấy $\lim_{x \to 2^-} f(x) = +\infty$. Do đó, đồ thị hàm số có tiệm cận đứng là đường thẳng $x = 2$. mặt khác, ta có $\lim_{x \to +\infty} f(x) = 3$ nên đồ thị hàm số có tiệm cận ngang là đường thẳng $y = 3$.
- 1.25. Từ bảng biến thiên, ta thấy $\lim_{x \to -\infty} f(x) = -1$, $\lim_{x \to +\infty} f(x) = 1$. Do đó $\lim_{x \to -\infty} g(x) = 1$ và $\lim_{x \to +\infty} g(x) = \frac{1}{3}$. vậy đồ thị hàm số $g(x)$ có hai tiệm cận ngang là các đường thẳng $y = 1$ và $y = \frac{1}{3}$.
- 1.26. Đồ thị hàm số đã cho có tiệm cận đứng là đường thẳng $x = 1$, tiệm cận ngang là đường thẳng $y = 1$. Khoảng cách từ điểm $M = (x, y) \in (C)$ đến tiệm cận đứng là $d_1 = |x - 1|$, khoảng cách từ $M$ đến tiệm cận ngang là $d_2 = \left|\frac{x+1}{x-1} - 1\right| = \frac{2}{|x-1|}$. vậy tích các khoảng cách này là $d_1d_2 = 2$.
- 1.27. Đồ thị hàm số có tiệm cận đứng là đường thẳng $x = 2$, tiệm cận ngang là đường thẳng $y = 2$. vậy ta có $I(2; 2)$. đường thẳng đi qua $I(2; 2)$ và $K(3; 5)$ có hệ số góc là $a = \frac{5-2}{3-2} = 3$.
- 1.28. Đồ thị hàm số có tiệm cận đứng là đường thẳng $x = 1$, có hai tiệm cận ngang là các đường thẳng $y = -1$ và $y = 1$.
---
*82*

