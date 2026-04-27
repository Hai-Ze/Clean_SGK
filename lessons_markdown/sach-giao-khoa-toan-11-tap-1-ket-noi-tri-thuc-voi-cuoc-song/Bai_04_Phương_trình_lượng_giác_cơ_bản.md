# Bai 04 Phương trình lượng giác cơ bản

================================================================================

Từ đồ thị ở Hình 1.17, hãy tìm tập giá trị và các khoảng nghịch biến của hàm số $y = \cot x$.
Hàm số $y = \cot x$:
- Có tập xác định là $\mathbb{R} \setminus \{k\pi | k \in \mathbb{Z}\}$ và tập giá trị là $\mathbb{R}$;
- Là hàm số lẻ và tuần hoàn với chu kì $\pi$;
- Nghịch biến trên mỗi khoảng $(k\pi; \pi + k\pi)$, $k \in \mathbb{Z}$;
- Có đồ thị đối xứng qua gốc toạ độ.
» **Ví dụ 7.** Sử dụng đồ thị đã vẽ ở Hình 1.17, hãy xác định các giá trị của $x$ trên đoạn $[-\frac{\pi}{2}; 2\pi]$ để hàm số $y = \cot x$:
- a) NHận giá trị bằng 0;
- b) NHận giá trị âm.
**Giải**
- a) Từ đồ thị ta suy ra trên đoạn $[-\frac{\pi}{2}; 2\pi]$ $y = 0$ khi $x = -\frac{\pi}{2}$; $x = \frac{\pi}{2}$; $x = \frac{3\pi}{2}$.
- b) Hàm số nhận giá trị âm ứng với phần đồ thị nằm dưới trục hoành. Từ đồ thị ta suy ra trên đoạn $[-\frac{\pi}{2}; 2\pi]$ thì $y < 0$ khi $x \in (-\frac{\pi}{2}; 0) \cup (\frac{\pi}{2}; \pi) \cup (\frac{3\pi}{2}; 2\pi)$.
» **Luyên tập 7.** Sử dụng đồ thị đã vẽ ở Hình 1.17, hãy xác định các giá trị của $x$ trên đoạn $[-\frac{\pi}{2}; 2\pi]$ để hàm số $y = \cot x$ nhận giá trị dương.
## BÀI TẬP

1.15. Tìm tập xác định của các hàm số sau:
a) $y = \frac{1 - \cos x}{\sin x}$;

b) $y = \sqrt{\frac{1 + \cos x}{2 - \cos x}}$.

1.16. Xét tính chẫn lẻ của các hàm số sau:
a) $y = \sin 2x + \tan 2x$;

b) $y = \cos x + \sin^2 x$;

c) $y = \sin x \cos 2x$;

d) $y = \sin x + \cos x$.

1.17. Tìm tập giá trị của các hàm số sau:
a) $y = 2 \sin \left( x - \frac{\pi}{4} \right) - 1$;

b) $y = \sqrt{1 + \cos x} - 2$.

1.18. Từ đồ thị của hàm số $y = \tan x$, hãy tìm các giá trị $x$ sao cho $\tan x = 0$.
1.19. Giả sử khi một cơn sóng biển đi qua một cái cọc ở ngoài khơi, chiều cao của nước được mô hình hoá bởi hàm số $h(t) = 90 \cos \left( \frac{\pi}{10} t \right)$, trong đó $h(t)$ là độ cao tính bằng centimét trên mực nước biển trung bình tại thời điểm $t$ giây.
- a) Tìm chu kì của sóng.
- b) Tìm chiều cao của sóng, tức là khoảng cách theo phương thẳng đứng giữa đáy và đinh của sóng.
---
*30*

Bài 4
PHƯƠNG TRÌNH LƯỢNG GIÁC CƠ BẢN
## THUẬT NGỮ

- Phương trình lượng giác
- Phương trình lượng giác cơ bản
- Công thức nghiệm
## KIẾN THỨC, KĨ NĂNG

- NHận biết công thức nghiệm của phương trình lượng giác cơ bản bằng cách vận dụng đồ thị hàm số lượng giác tương ứng.
- Tính nghiệm gần đúng của phương trình lượng giác cơ bản bằng máy tính cầm tay.
- Giải phương trình lượng giác ở dạng vận dụng trực tiếp phương trình lượng giác cơ bản.
- Giải quyết một số vấn đề thực tiễn gắn với phương trình lượng giác.
Một quả đạn pháo được bắn ra khỏi nòng pháo với vận tốc ban đâu có độ lớn $v_0$ không đổi. Tìm góc bắn $\alpha$ để quả đạn pháo bay xa nhất, bỏ qua sức cản của không khí và coi quả đạn pháo được bắn ra từ mặt đất.
> *Hình 1.18. Dàn pháo*

## 1. KHÁI NIỆM PHƯƠNG TRÌNH TƯƠNG ĐƯƠNG

## HĐ1. NHận biết khái niệm hai phương trình tương đương

Cho hai phương trình $2x - 4 = 0$ và $(x - 2)(x^2 + 1) = 0$.
Tìm và so sánh tập nghiệm của hai phương trình trên.
- Hai phương trình được gọi là tương đương khi chúng có cùng tập nghiệm.
- Nếu phương trình $f(x) = 0$ tương đương với phương trình $g(x) = 0$ thì ta viết
$$
f(x) = 0 \Leftrightarrow g(x) = 0.
$$

Chú ý. Hai phương trình vô nghiệm là tương đương.
## Ví dụ 1. Hai phương trình sau có tương đương không?

$$
2x + 6 = 0 \text{ và } x^2 + 6x + 9 = 0.
$$

## Giải

Tập nghiệm của phương trình $2x + 6 = 0$ là $S_1 = \{-3\}$.
Phương trình $x^2 + 6x + 9 = 0$ được viết lại thành $(x + 3)^2 = 0$, do đó tập nghiệm của nó là $S_2 = \{-3\}$.
Vậy hai phương trình trên là tương đương.
---
*31*

L cruc 1. Xét sự tương đương của hai phương trình sau:
$$
\frac{x-1}{x+1} = 0 \text{ và } x^2 - 1 = 0.
$$

Chú ý. Để giải phương trình, thông thường ta biến đổi phương trình đó thành một phương trình tương đương đơn giản hơn. Các phép biến đổi như vậy gọi là các phép biến đổi tương đương.
Nếu thực hiện các phép biến đổi sau đây trên một phương trình mà không làm thay đổi điều kiện của nó thì ta được một phương trình mới tương đương với phương trình đã cho:
a) hay trừ hai vế với cùng một số hoặc một biểu thức:
$$
f(x) = g(x) \Leftrightarrow f(x) + h(x) = g(x) + h(x).
$$

b) Nhân hoặc chia hai vế với cùng một số khác 0 hoặc với cùng một biểu thức luôn có giá trị khác 0:
$$
f(x) = g(x) \Leftrightarrow f(x)h(x) = g(x)h(x), (h(x) \neq 0).
$$

## 2. PHƯƠNG TRÌNH $\sin x = m$

H 02. NHận biết công thức nghiệm của phương trình $\sin x = \frac{1}{2}$
a) Quan sát Hình 1.19, tìm các nghiệm của phương trình đã cho trong half khoảng $[0; 2\pi)$.
b) Dựa vào tính tuần hoàn của hàm số $\sin$, hãy viết công thức nghiệm của phương trình đã cho.
Minh hoạ bằng đồ thị: Nghiêm của phương trình $\sin x = \frac{1}{2}$
là hoành độ các giao điểm của đường thẳng $y = \frac{1}{2}$ và đồ thị hàm số $y = \sin x$.
> *Hình 1.19*

> *Hình 1.20. Đường thẳng $y = \frac{1}{2}$ và đồ thị hàm số $y = \sin x$*

Tổng quát, xét phương trình $\sin x = m$ (*).
- Nếu $|m| > 1$ thì phương trình (*) vô nghiệm vì $|\sin x| \le 1$ với mọi $x \in \mathbb{R}$.
- Nếu $|m| \le 1$ thì tồn tại duy nhất $\alpha \in [-\frac{\pi}{2}; \frac{\pi}{2}]$ thoả mãn $\sin \alpha = m$. Khi đó, trên đoạn có độ dài $2\pi$ là $[-\frac{\pi}{2}; \frac{3\pi}{2}]$, phương trình (*) có các nghiệm $\alpha$ và $\pi - \alpha$ (H.1.21).
> *Hình 1.21*

---
*32*

Do tính tuần hoàn với chu kì $2\pi$ của hàm sin, ta chỉ việc cộng vào các nghiệm này các bội nguyên của $2\pi$ thì sẽ được tất cả các nghiệm của phương trình (*).
- Phương trình $\sin x = m$ có nghiệm khi và chỉ khi $|m| \le 1$.
- Khi $|m| \le 1$, sẽ tồn tại duy nhất $\alpha \in [-\frac{\pi}{2}; \frac{\pi}{2}]$ thoả mãn $\sin \alpha = m$. Khi đó
$$
\sin x = m \Leftrightarrow \sin x = \sin \alpha \Leftrightarrow \begin{cases} x = \alpha + k2\pi \\ x = \pi - \alpha + k2\pi \end{cases} (k \in \mathbb{Z}).
$$

## Chú ý

a) Nếu số đo của góc $\alpha$ được cho bằng đơn vị độ thì
$$
\sin x = \sin \alpha^\circ \Leftrightarrow \begin{cases} x = \alpha^\circ + k360^\circ \\ x = 180^\circ - \alpha^\circ + k360^\circ \end{cases} (k \in \mathbb{Z}).
$$

b) Một số trường hợp đặc biệt:
$$
\bullet \sin x = 0 \Leftrightarrow x = k\pi, k \in \mathbb{Z}.
$$

$$
\bullet \sin x = 1 \Leftrightarrow x = \frac{\pi}{2} + k2\pi, k \in \mathbb{Z}.
$$

$$
\bullet \sin x = -1 \Leftrightarrow x = -\frac{\pi}{2} + k2\pi, k \in \mathbb{Z}.
$$

### Ví dụ 2. các phương trình sau:
$$
\text{a) } \sin x = -\frac{\sqrt{3}}{2};
$$

$$
\text{b) } \sin x = \frac{1}{3}.
$$

####

$$
\text{a) } \sin x = -\frac{\sqrt{3}}{2} \Leftrightarrow \sin x = \sin\left(-\frac{\pi}{3}\right) \Leftrightarrow \begin{cases} x = -\frac{\pi}{3} + k2\pi \\ x = \frac{4\pi}{3} + k2\pi \end{cases} (k \in \mathbb{Z}). \quad \sin u = \sin v \Leftrightarrow \begin{cases} u = v + k2\pi \\ u = \pi - v + k2\pi \end{cases} (k \in \mathbb{Z}).
$$

b) Gọi $\alpha \in [-\frac{\pi}{2}; \frac{\pi}{2}]$ là góc thoả mãn $\sin \alpha = \frac{1}{3}$. Khi đó ta có:
$$
\sin x = \frac{1}{3} \Leftrightarrow \sin x = \sin \alpha \Leftrightarrow \begin{cases} x = \alpha + k2\pi \\ x = \pi - \alpha + k2\pi \end{cases} (k \in \mathbb{Z}).
$$

### Ví dụ 3. phương trình $\sin 2x = \sin(60^\circ - 3x)$.
####

$$
\begin{aligned} \sin 2x = \sin(60^\circ - 3x) &\Leftrightarrow \begin{cases} 2x = 60^\circ - 3x + k360^\circ \\ 2x = 180^\circ - (60^\circ - 3x) + k360^\circ \end{cases} \\ &\Leftrightarrow \begin{cases} 5x = 60^\circ + k360^\circ \\ -x = 120^\circ + k360^\circ \end{cases} \Leftrightarrow \begin{cases} x = 12^\circ + k72^\circ \\ x = -120^\circ - k360^\circ \end{cases} (k \in \mathbb{Z}). \end{aligned}
$$

---
*33*

### Ví dụ 4. 4.

Chọn hệ trục toạ độ có gốc toạ độ đặt tại vị trí khẩu pháo, trục Ox theo hướng khẩu pháo như hình bên. Khi đó, theo Vật lí, ta biết rằng quỹ đạo của quả đạn pháo có dạng đường parabol có phương trình (với $g$ là gia tốc trọng trường) $y = \frac{-g}{2v_0^2 \cos^2 \alpha} x^2 + x \tan \alpha$.
Cho $y = 0$ ta được $\frac{-g}{2v_0^2 \cos^2 \alpha} x^2 + x \tan \alpha = 0$, suy ra $x = 0$ hoặc $x = \frac{v_0^2 \sin 2\alpha}{g}$.
Quả đạn tiếp đất khi $x = \frac{v_0^2 \sin 2\alpha}{g}$. Ta có $x = \frac{v_0^2 \sin 2\alpha}{g} \le \frac{v_0^2}{g}$, dấu bằng xảy ra khi $\sin 2\alpha = 1$.
Giải phương trình $\sin 2\alpha = 1$, ta được $\alpha = \frac{\pi}{4} + k\pi, k \in \mathbb{Z}$. Do $0 \le \alpha \le \frac{\pi}{2}$ nên $\alpha = \frac{\pi}{4}$ hay $\alpha = 45^\circ$.
Vậy quả đạn pháo sẽ bay xa nhất khi góc bắn bằng $45^\circ$.
### Lyên tập 2.
### 3. PHƯƠNG TRÌNH $\cos x = m$

### 3.1.
$$
\cos x = -\frac{1}{2}
$$

- a) Quan sát Hình 1.22a, tìm các nghiệm của phương trình đã cho trong half-angle $[-\pi; \pi)$.
- b) Dựa vào tính tuần hoàn của hàm số côsin, hãy viết công thức nghiệm của phương trình đã cho.
> *Hình 1.22a*

Minh hoạ bằng đồ thị: Nghiệm của phương trình $\cos x = -\frac{1}{2}$ là hoành độ các giao điểm của đường thẳng $y = -\frac{1}{2}$ và đồ thị hàm số $y = \cos x$.
> *Hình 1.23. Đường thẳng $y = -\frac{1}{2}$ và đồ thị hàm số $y = \cos x$*

---
*34*

- Phương trình $\cos x = m$ có nghiệm khi và chỉ khi $|m| \le 1$.
- Khi $|m| \le 1$, sẽ tồn tại duy nhất $\alpha \in [0; \pi]$ thoả mãn $\cos \alpha = m$. Khi đó
$$
\cos x = m \Leftrightarrow \cos x = \cos \alpha \Leftrightarrow \begin{cases} x = \alpha + k2\pi \\ x = -\alpha + k2\pi \end{cases} \quad (k \in \mathbb{Z}).
$$

> *Hình 1.22b*

## Chú ý

a) Nếu số đo của góc $\alpha$ được cho bằng đơn vị độ thì
$$
\cos x = \cos \alpha^\circ \Leftrightarrow \begin{cases} x = \alpha^\circ + k360^\circ \\ x = -\alpha^\circ + k360^\circ \end{cases} \quad (k \in \mathbb{Z}).
$$

b) Một số trường hợp đặc biệt:
$$
\bullet \cos x = 0 \Leftrightarrow x = \frac{\pi}{2} + k\pi, k \in \mathbb{Z}.
$$

$$
\bullet \cos x = 1 \Leftrightarrow x = k2\pi, k \in \mathbb{Z}.
$$

$$
\bullet \cos x = -1 \Leftrightarrow x = \pi + k2\pi, k \in \mathbb{Z}.
$$

### Ví dụ 5.
$$
\text{a) } \cos x = -\frac{\sqrt{3}}{2};
$$

$$
\text{b) } \cos x = 0,1.
$$

$$
\cos u = \cos v \Leftrightarrow u = \pm v + k2\pi (k \in \mathbb{Z}).
$$

####

$$
\text{a) } \cos x = -\frac{\sqrt{3}}{2} \Leftrightarrow \cos x = \cos \frac{5\pi}{6} \Leftrightarrow x = \pm \frac{5\pi}{6} + k2\pi, k \in \mathbb{Z}.
$$

b) Gọi $\alpha \in [0; \pi]$ là góc thoả mãn $\cos \alpha = 0,1$. Khi đó ta có:
$$
\cos x = 0,1 \Leftrightarrow \cos x = \cos \alpha \Leftrightarrow x = \pm \alpha + k2\pi, k \in \mathbb{Z}.
$$

### Ví dụ 6.
####

$$
\begin{aligned} \cos 2x = \cos(45^\circ - x) &\Leftrightarrow \begin{cases} 2x = 45^\circ - x + k360^\circ \\ 2x = -(45^\circ - x) + k360^\circ \end{cases} \\ &\Leftrightarrow \begin{cases} 3x = 45^\circ + k360^\circ \\ x = -45^\circ + k360^\circ \end{cases} \Leftrightarrow \begin{cases} x = 15^\circ + k120^\circ \\ x = -45^\circ + k360^\circ \end{cases} \quad (k \in \mathbb{Z}). \end{aligned}
$$

### Lpolation 3.
#### Lpolation 3

a) $2 \cos x = -\sqrt{2}$; b) $\cos 3x - \sin 5x = 0$.
$$
F = \frac{1}{2}(1 - \cos \alpha).
$$

(Theo trang usno.navy.mil).
---
*35*

Xác định góc $\alpha$ tương ứng với các pha sau của Mặt Trăng:
- a) $F = 0$ (trăng mới);
- b) $F = 0,25$ (trăng lưới liềm);
- c) $F = 0,5$ (trăng bán nguyệt đâu tháng hoặc trăng bán nguyệt cuối tháng);
- d) $F = 1$ (trăng tròn).
## 4. PHƯƠNG TRÌNH $\tan x = m$

### HĐ4. NHận biết công thức nghiệm của phương trình $\tan x = 1$

- a) Quan sát Hình 1.24, hãy cho biết đường thẳng $y = 1$ cắt đồ thị hàm số $y = \tan x$ tại mấy điểm trên khoảng $\left(-\frac{\pi}{2}; \frac{\pi}{2}\right)$?
> *Hình 1.24. Đường thẳng $y = 1$ và đồ thị hàm số $y = \tan x$*

- b) Dựa vào tính tuần hoàn của hàm tang, hãy viết công thức nghiệm của phương trình đã cho.
- Phương trình $\tan x = m$ có nghiệm với mọi $m$.
- Với mọi $m \in \mathbb{R}$, tồn tại duy nhất $\alpha \in \left(-\frac{\pi}{2}; \frac{\pi}{2}\right)$ thoả mãn $\tan \alpha = m$. Khi đó $$ \tan x = m \Leftrightarrow \tan x = \tan \alpha \Leftrightarrow x = \alpha + k\pi \ (k \in \mathbb{Z}). $$
**Chú ý.** Nếu số đo của góc $\alpha$ được cho bằng đơn vị độ thì $$ \tan x = \tan \alpha^\circ \Leftrightarrow x = \alpha^\circ + k \cdot 180^\circ \ (k \in \mathbb{Z}). $$
### Ví dụ 7. các phương trình sau: a) $\tan x = -\sqrt{3}$; b) $\tan x = 2$.
**Giải**
$$
\text{a) } \tan x = -\sqrt{3} \Leftrightarrow \tan x = \tan \left(-\frac{\pi}{3}\right) \Leftrightarrow x = -\frac{\pi}{3} + k\pi, k \in \mathbb{Z}.
$$

$$
\text{b) Gọi } \alpha \in \left(-\frac{\pi}{2}; \frac{\pi}{2}\right) \text{ là góc thoả mãn } \tan \alpha = 2. \text{ Khi đó ta có:} \\ \tan x = 2 \Leftrightarrow \tan x = \tan \alpha \Leftrightarrow x = \alpha + k\pi, k \in \mathbb{Z}.
$$

### Lpolation tập 4. các phương trình sau: a) $\sqrt{3} \tan 2x = -1$; b) $\tan 3x + \tan 5x = 0$.
---
*36*

## 5. PHƯƠNG TRÌNH $\cot x = m$

### HĐ5. Nhận biết công thức nghiệm của phương trình $\cot x = -1$

- a) Quan sát Hình 1.25, hãy cho biết đường thẳng $y = -1$ cắt đồ thị hàm số $y = \cot x$ tại mây điểm trên khoảng $(0; \pi)$?
> *Hình 1.25. Đường thẳng $y = -1$ và đồ thị hàm số $y = \cot x$*

- b) Dựa vào tính tuần hoàn của hàm côtang, hãy viết công thức nghiệm của phương trình đã cho.
- Phương trình $\cot x = m$ có nghiệm với mọi $m$.
- Với mọi $m \in \mathbb{R}$, tồn tại duy nhất $\alpha \in (0; \pi)$ thoả mãn $\cot \alpha = m$. Khi đó $$ \cot x = m \Leftrightarrow \cot x = \cot \alpha \Leftrightarrow x = \alpha + k\pi \ (k \in \mathbb{Z}). $$
**Chú ý.** Nếu số đo góc $\alpha$ được cho bằng đơn vị độ thì
$$
\cot x = \cot \alpha^\circ \Leftrightarrow x = \alpha^\circ + k180^\circ \ (k \in \mathbb{Z}).
$$

### Ví dụ 8.

a) $\cot x = -\sqrt{3}$;

b) $\cot x = 5$.

Giải
a) $\cot x = -\sqrt{3} \Leftrightarrow \cot x = \cot\left(-\frac{\pi}{6}\right) \Leftrightarrow x = -\frac{\pi}{6} + k\pi, k \in \mathbb{Z}.$

b) Gọi $\alpha \in (0; \pi)$ là góc thoả mãn $\cot \alpha = 5$. Khi đó ta có: $$ \cot x = 5 \Leftrightarrow \cot x = \cot \alpha \Leftrightarrow x = \alpha + k\pi, k \in \mathbb{Z}. $$

$$
\cot u = \cot v \Leftrightarrow u = v + k\pi \ (k \in \mathbb{Z}).
$$

### Lpolation 5.

a) $\cot x = 1$;
---
*37*

## 6. SỬ DỤNG MÁY TÍNH CẦM TAY TÌM MỘT GÓC KHI BIẾT GIÁ TRỊ LƯỢNG GIÁC CỦA NÓ

Các phím $(\sin^{-1})$, $(\cos^{-1})$ và $(\tan^{-1})$ của máy tính cầm tay được dùng để tìm số đo (độ hoặc radian) của một góc khi biết một trong các giá trị lượng giác của nó.
Để tìm số đo ta thực hiện các bước sau:
Bước 1. Chọn đơn vị đo góc (độ hoặc radian).
Muốn tìm số đo độ (dòng trên cùng của màn hình xuất hiện chữ nhỏ D), ta ấn
SHIFT MODE 3
Muốn tìm số đo radian (dòng trên cùng của màn hình xuất hiện chữ nhỏ R), ta ấn
SHIFT MODE 4
Bước 2. Tìm số đo góc.
Khi biết $\sin \alpha$, $\cos \alpha$ hay tang của góc $\alpha$ cần tìm bằng $m$, ta lần lượt ấn các phím SHIFT và một trong các phím $\sin$, $\cos$ và $\tan$, rồi nhập giá trị lượng giác $m$ và cuối cùng ấn phím =. Lúc này trên màn hình cho kết quả là số đo của góc $\alpha$ (độ hoặc radian).
### Chú ý

- Khi ở chế độ radian, các phím $(\sin^{-1})$, $(\tan^{-1})$, cho kết quả là một số thuộc khoảng $(-\frac{\pi}{2}; \frac{\pi}{2})$, phím $(\cos^{-1})$ cho kết quả là một số thuộc khoảng $(0; \pi)$, tất nhiên với $(\sin^{-1})$ và $(\cos^{-1})$ thì $|m| \le 1$.
- Khi ở chế độ số đo độ, các phím $(\sin^{-1})$ và $(\tan^{-1})$ cho kết quả là số đo góc $\alpha$ từ $-90^\circ$ đến $90^\circ$, phím $(\cos^{-1})$ cho kết quả là số đo góc $\alpha$ từ $0^\circ$ đến $180^\circ$, với $(\sin^{-1})$ và $(\cos^{-1})$ thì $|m| \le 1$.
- Khi có kết quả (trường hợp chọn đơn vị đo độ), ấn phím ... thì đưa kết quả về dạng độ - phút - giây.
>> **Ví dụ 9.** Sử dụng máy tính cầm tay, tìm số đo độ và radian của góc $\alpha$, biết $\sin \alpha = 0,58$.
###

Số đo độ:
<table><thead><tr><th>sin </th><th>Bấm phím</th><th>Màn hình hiện</th><th>Kết quả của a (gần đúng)</th></tr></thead><tbody><tr><td>0,58</td><td>SHIFT MODE 3 SHIFT sin 0 • 5 8 = ...</td><td>35.45054264</td><td>35°27'2"</td></tr></tbody></table>
Số đo radian:
<table><thead><tr><th>sin </th><th>Bấm phím</th><th>Màn hình hiện</th><th>Kết quả của (gần đúng)</th></tr></thead><tbody><tr><td>0,58</td><td>SHIFT MODE 4 SHIFT sin 0 • 5 8 =</td><td>0.6187286907</td><td>0,61873</td></tr></tbody></table>
>> **Lpolation tập 6.** Sử dụng máy tính cầm tay, tìm số đo độ và radian của góc $\alpha$, biết:
a) $\cos \alpha = -0,75$;

b) $\tan \alpha = 2,46$;

c) $\cot \alpha = -6,18$.

---
*38*

## BÀI TẬP

1.20.
a) $\sin x = \frac{\sqrt{3}}{2}$;

b) $2\cos x = -\sqrt{2}$;

c) $\sqrt{3} \tan\left(\frac{x}{2} + 15^{\circ}\right) = 1$;

d) $\cot(2x - 1) = \cot \frac{\pi}{5}$.

1.21. a) $\sin 2x + \cos 4x = 0$; b) $\cos 3x = -\cos 7x$.
1.22. $v_0 = 500$ m/s $\alpha$ $v_0$ $\alpha$
a) $y = \frac{-g}{2v_0^2 \cos^2 \alpha} x^2 + x \tan \alpha$ $g = 9.8$ m/s²
b) $\alpha$ $\tan \alpha$ 22 000
c) $\alpha$ $\tan \alpha$ 22 000
1.23.
$$
x = 2\cos\left(5t - \frac{\pi}{6}\right).
$$

$t$ $x$ $y$ $2\cos\left(5t - \frac{\pi}{6}\right)$ $t$ $y$
## Em có biết?

Lượng giác được phát triển bởi các nhà1500
Regiomontanus (1436 – 1476) Regiomontanus
Lượng giác
(Theo C.B. Boyer, U.C. Merzbach, A History of Mathematics, Third Edition, Wiley, 2011).
---
*39*

BÀI TẬP CUỐI CHƯƠNG I
## A - TRẮC NGHIỆM

- 1.24. Biểu diễn các góc lượng giác $\alpha = -\frac{5\pi}{6}$, $\beta = \frac{\pi}{3}$, $\gamma = \frac{25\pi}{3}$, $\delta = \frac{17\pi}{6}$ trên đường tròn lượng giác. Các góc nào có điểm biểu diễn trùng nhau?
- A. $\beta$ và $\gamma$.
- B. $\alpha, \beta, \gamma$.
- C. $\beta, \gamma, \delta$.
- D. $\alpha$ và $\beta$.
- 1.25. Trong các khẳng định sau, khẳng định nào là sai?
- A. $\sin(\pi - \alpha) = \sin \alpha$.
- B. $\cos(\pi - \alpha) = \cos \alpha$.
- C. $\sin(\pi + \alpha) = -\sin \alpha$.
- D. $\cos(\pi + \alpha) = -\cos \alpha$.
- 1.26. Trong các khẳng định sau, khẳng định nào là sai?
- A. $\cos(a - b) = \cos a \cos b - \sin a \sin b$.
- B. $\sin(a - b) = \sin a \cos b - \cos a \sin b$.
- C. $\cos(a + b) = \cos a \cos b - \sin a \sin b$.
- D. $\sin(a + b) = \sin a \cos b + \cos a \sin b$.
- 1.27. Rút gọn biểu thức $M = \cos(a + b)\cos(a - b) - \sin(a + b)\sin(a - b)$, ta được
- A. $M = \sin 4a$.
- B. $M = 1 - 2\cos^2 a$.
- C. $M = 1 - 2\sin^2 a$.
- D. $M = \cos 4a$.
- 1.28. Khẳng định nào sau đây là sai?
- A. Hàm số $y = \cos x$ có tập xác định là $\mathbb{R}$.
- B. Hàm số $y = \cos x$ có tập giá trị là $[-1; 1]$.
- C. Hàm số $y = \cos x$ là hàm số lẻ.
- D. Hàm số $y = \cos x$ tuần hoàn với chu kì $2\pi$.
- 1.29. Trong các hàm số sau đây, hàm số nào là hàm tuần hoàn?
- A. $y = \tan x + x$.
- B. $y = x^2 + 1$.
- C. $y = \cot x$.
- D. $y = \frac{\sin x}{x}$.
- 1.30. Đồ thị của các hàm số $y = \sin x$ và $y = \cos x$ cắt nhau tại bao nhiêu điểm có hoành độ thuộc đoạn $[-2\pi; \frac{5\pi}{2}]$?
- A. 5.
- B. 6.
- C. 4.
- D. 7.
- 1.31. Tập xác định của hàm số $y = \frac{\cos x}{\sin x - 1}$ là
- A. $\mathbb{R} \setminus \{k2\pi | k \in \mathbb{Z}\}$.
- B. $\mathbb{R} \setminus \{\frac{\pi}{2} + k2\pi | k \in \mathbb{Z}\}$.
- C. $\mathbb{R} \setminus \{\frac{\pi}{2} + k\pi | k \in \mathbb{Z}\}$.
- D. $\mathbb{R} \setminus \{k\pi | k \in \mathbb{Z}\}$.
---
*40*

