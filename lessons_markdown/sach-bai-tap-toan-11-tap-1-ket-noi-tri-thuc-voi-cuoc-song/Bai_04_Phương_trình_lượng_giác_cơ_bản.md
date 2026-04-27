# Bai 04 Phương trình lượng giác cơ bản

================================================================================

c) $y = 3\cos^2 x + 4\cos 2x$;

d) $y = \sin x + \cos x$.

1.18. Xét tính chẫn lẻ của các hàm số sau:
a) $y = \frac{\cos 2x}{x^3}$;

b) $y = x - \sin 3x$;

c) $y = \sqrt{1 + \cos x}$;

d) $y = 1 + \cos x \sin\left(\frac{3\pi}{2} - 2x\right)$.

1.19. Xét tính tuần hoàn của các hàm số sau:
a) $y = A \sin(\omega x + \varphi)$ với $A > 0$;

b) $y = A \tan(\omega x + \varphi)$ với $A > 0$;

c) $y = 3 \sin 2x + 3 \cos 2x$;

d) $y = 3 \sin\left(2x + \frac{\pi}{6}\right) + 3 \sin\left(2x - \frac{\pi}{3}\right)$.

1.20. Với giá trị nào của $x$, mỗi đẳng thức sau đúng?
a) $\tan x \cot x = 1$;

b) $1 + \tan^2 x = \frac{1}{\cos^2 x}$;

c) $1 + \cot^2 x = \frac{1}{\sin^2 x}$;

d) $\tan x + \cot x = \frac{2}{\sin 2x}$.

1.21. Từ đồ thị hàm số $y = \cos x$, hãy vẽ các đồ thị hàm số sau:
a) $y = -\cos x$;

b) $y = |\cos x|$;

c) $y = \cos x + 1$;

d) $y = \cos\left(x + \frac{\pi}{2}\right)$.

1.22. Từ đồ thị hàm số $y = \sin x$, hãy xác định các giá trị của $x$ trên đoạn $\left[-\frac{3\pi}{2}, \frac{5\pi}{2}\right]$ sao cho:
a) $\sin x = 0$;

b) $\sin x > 0$.

1.23. Một con lắc lò xo dao động điều hoà quanh vị trí cân bằng theo phương trình $y = 25\sin 4\pi t$ ở đó $y$ được được tính bằng centimét còn thời gian $t$ được tính bằng giây.
a) Tìm chu kì dao động của con lắc lò xo.
b) Tìm tần số dao động của con lắc, tức là số lần dao động trong một giây.
c) Tìm khoảng cách giữa điểm cao nhất và thấp nhất của con lắc.
---
*18*

- 1.24. Hằng ngày, ặt Trời chiếu sáng, bóng của một toà chung cư cao 40 m in trên mặt đất, độ dài bóng của toà nhà này được tính bằng công thức
$$
S(t) = 40 \left| \cot \frac{\pi}{12} t \right|,
$$

ở đó $S$ được tính bằng mét, còn $t$ là số giờ tính từ 6 giờ sáng.
a) Tìm độ dài bóng của toà nhà tại các thời điểm 8 giờ sáng, 12 giờ trưa, 2 giờ chiều và 5 giờ 45 phút chiều.
b) At thời điểm nào thì độ dài bóng của toà nhà bằng chiều cao toà nhà?
c) Bóng toà nhà sẽ như thế nào khi thời gian tiến dẫn đến 6 giờ tối?
## BÀI 4

## PHƯƠNG TRÌNH LƯỢNG GIÁC CƠ BẢN

## A. KIẾN THỨC CẦN NHỚ

- 1. Phương trình $\sin x = m$ (1)
- Nếu $|m| > 1$ thì phương trình (1) vô nghiệm.
- Nếu $|m| \le 1$ thì tồn tại duy nhất số $\alpha \in [-\frac{\pi}{2}; \frac{\pi}{2}]$ thoả mãn $\sin \alpha = m$.
Khi đó phương trình (1) tương đương với
$$
\sin x = m \Leftrightarrow \sin x = \sin \alpha \Leftrightarrow \begin{cases} x = \alpha + k2\pi \\ x = \pi - \alpha + k2\pi \end{cases} (k \in \mathbb{Z}).
$$

## Chú ý

1) Nếu góc $\alpha$ được cho bằng đơn vị độ thì công thức nghiệm trên trở thành:
$$
\sin x = \sin \alpha^\circ \Leftrightarrow \begin{cases} x = \alpha^\circ + k360^\circ \\ x = 180^\circ - \alpha^\circ + k360^\circ \end{cases} (k \in \mathbb{Z}).
$$

2) Nếu $u, v$ là các biểu thức của $x$ thì
$$
\sin u = \sin v \Leftrightarrow \begin{cases} u = v + k2\pi \\ u = \pi - v + k2\pi \end{cases} (k \in \mathbb{Z}).
$$

- 2. Phương trình $\cos x = m$ (2)
- Nếu $|m| > 1$ thì phương trình (2) vô nghiệm.
- Nếu $|m| \le 1$ thì tồn tại duy nhất số $\alpha \in [0; \pi]$ thoả mãn $\cos \alpha = m$.
---
*19*

Khi đó phương trình (2) tương đương với
$$
\cos x = m \Leftrightarrow \cos x = \cos \alpha \Leftrightarrow \begin{cases} x = \alpha + k2\pi \\ x = -\alpha + k2\pi \end{cases} (k \in \mathbb{Z}).
$$

### Chú ý

1) Nếu góc $\alpha$ được cho bằng đơn vị độ thì công thức nghiệm trên trở thành:
$$
\cos x = \cos \alpha^\circ \Leftrightarrow \begin{cases} x = \alpha^\circ + k360^\circ \\ x = -\alpha^\circ + k360^\circ \end{cases} (k \in \mathbb{Z}).
$$

2) Nếu $u, v$ là các biểu thức của $x$ thì
$$
\cos u = \cos v \Leftrightarrow \begin{cases} u = v + k2\pi \\ u = -v + k2\pi \end{cases} (k \in \mathbb{Z}).
$$

### 3. Phương trình $\tan x = m$ (3)

Phương trình (3) luôn có nghiệm với mọi giá trị của tham số $m$.
Luôn tồn tại duy nhất số $\alpha \in (-\frac{\pi}{2}; \frac{\pi}{2})$ thoả mãn $\tan \alpha = m$.
Khi đó, phương trình (3) tương đương với
$$
\tan x = m \Leftrightarrow \tan x = \tan \alpha \Leftrightarrow x = \alpha + k\pi \ (k \in \mathbb{Z}).
$$

### Chú ý

1) Nếu góc $\alpha$ được cho bằng đơn vị độ thì công thức nghiệm trên trở thành:
$$
\tan x = \tan \alpha^\circ \Leftrightarrow x = \alpha^\circ + k180^\circ \ (k \in \mathbb{Z}).
$$

2) Nếu $u, v$ là các biểu thức của $x$ thì $\tan u = \tan v \Leftrightarrow u = v + k\pi \ (k \in \mathbb{Z})$.
### 4. Phương trình $\cot x = m$ (4)

Phương trình (4) luôn có nghiệm với mọi giá trị của tham số $m$.
Luôn tồn tại duy nhất số $\alpha \in (0; \pi)$ thoả mãn $\cot \alpha = m$.
Khi đó, phương trình (4) tương đương với
$$
\cot x = m \Leftrightarrow \cot x = \cot \alpha \Leftrightarrow x = \alpha + k\pi \ (k \in \mathbb{Z}).
$$

### Chú ý

1) Nếu góc $\alpha$ được cho bằng đơn vị độ thì công thức nghiệm trên trở thành:
$$
\cot x = \cot \alpha^\circ \Leftrightarrow x = \alpha^\circ + k180^\circ \ (k \in \mathbb{Z}).
$$

2) Nếu $u, v$ là các biểu thức của $x$ thì $\cot u = \cot v \Leftrightarrow u = v + k\pi \ (k \in \mathbb{Z})$.
---
*20*

## B. VÍ DỤ

Ví dụ 1. các phương trình sau:
a) $\sin x = -\frac{1}{2}$;

b) $\cos(x - 10^\circ) = -\frac{\sqrt{3}}{2}$;

c) $\tan 2x = \frac{2023}{2022}$;

d) $\cot(3x + 1) = -1$.

Giải
a) Ta có $\sin x = -\frac{1}{2} \Leftrightarrow \sin x = \sin\left(-\frac{\pi}{6}\right) \Leftrightarrow \begin{cases} x = -\frac{\pi}{6} + k2\pi \\ x = \frac{7\pi}{6} + k2\pi \end{cases} (k \in \mathbb{Z})$.

b) Ta có $\cos(x - 10^\circ) = -\frac{\sqrt{3}}{2} \Leftrightarrow \cos(x - 10^\circ) = \cos 150^\circ \Leftrightarrow \begin{cases} x - 10^\circ = 150^\circ + k360^\circ \\ x - 10^\circ = -150^\circ + k360^\circ \end{cases} \Leftrightarrow \begin{cases} x = 160^\circ + k360^\circ \\ x = -140^\circ + k360^\circ \end{cases} (k \in \mathbb{Z})$.

c) Giả sử $\alpha$ là góc thoả mãn $\tan \alpha = \frac{2023}{2022}$. Khi đó ta có $\tan 2x = \frac{2023}{2022} \Leftrightarrow \tan 2x = \tan \alpha \Leftrightarrow 2x = \alpha + k\pi \Leftrightarrow x = \frac{\alpha}{2} + k\frac{\pi}{2} (k \in \mathbb{Z})$.

d) Ta có $\cot(3x + 1) = -1 \Leftrightarrow \cot(3x + 1) = \cot\left(-\frac{\pi}{4}\right) \Leftrightarrow 3x + 1 = -\frac{\pi}{4} + k\pi \Leftrightarrow x = -\frac{1}{3} - \frac{\pi}{12} + k\frac{\pi}{3} (k \in \mathbb{Z})$.

Ví dụ 2. các phương trình sau:
a) $\sin x - \sin 4x = 0$;

b) $\sin 2x - \cos 3x = 0$;

c) $\sin x + \cos 2x = 0$;

d) $\tan x - \cot x = 0$.

Giải
a) Ta có $\sin x - \sin 4x = 0 \Leftrightarrow \sin 4x = \sin x \Leftrightarrow \begin{cases} 4x = x + k2\pi \\ 4x = \pi - x + k2\pi \end{cases} \Leftrightarrow \begin{cases} x = k\frac{2\pi}{3} \\ x = \frac{\pi}{5} + k\frac{2\pi}{5} \end{cases} (k \in \mathbb{Z})$.

---
*21*

$$
\text{b) Ta có } \sin 2x - \cos 3x = 0 \Leftrightarrow \cos 3x = \cos\left(\frac{\pi}{2} - 2x\right)
$$

$$
\Leftrightarrow \begin{cases} 3x = \left(\frac{\pi}{2} - 2x\right) + k2\pi \\ 3x = -\left(\frac{\pi}{2} - 2x\right) + k2\pi \end{cases} \Leftrightarrow \begin{cases} x = \frac{\pi}{10} + k\frac{2\pi}{5} \\ x = -\frac{\pi}{2} + k2\pi \end{cases} (k \in \mathbb{Z}).
$$

$$
\text{c) Ta có } \sin x + \cos 2x = 0 \Leftrightarrow \cos 2x = \cos\left(\frac{\pi}{2} + x\right)
$$

$$
\Leftrightarrow \begin{cases} 2x = \left(\frac{\pi}{2} + x\right) + k2\pi \\ 2x = -\left(\frac{\pi}{2} + x\right) + k2\pi \end{cases} \Leftrightarrow \begin{cases} x = \frac{\pi}{2} + k2\pi \\ x = -\frac{\pi}{6} + k\frac{2\pi}{3} \end{cases} (k \in \mathbb{Z}).
$$

$$
\text{d) Ta có } \tan x - \cot x = 0 \Leftrightarrow \tan x = \cot x \Leftrightarrow \tan x = \tan\left(\frac{\pi}{2} - x\right)
$$

$$
\Leftrightarrow x = \frac{\pi}{2} - x + k\pi \Leftrightarrow x = \frac{\pi}{4} + k\frac{\pi}{2} (k \in \mathbb{Z}).
$$

Ví dụ 3. các phương trình sau:
$$
\text{a) } \sin 2x + 2\cos x = 0;
$$

$$
\text{b) } \sin^3 x + \cos^3 x = 0;
$$

$$
\text{c) } \sin(x + 30^\circ)\cos(2x - 150^\circ) = 0;
$$

$$
\text{d) } (3\tan x - \sqrt{3})(2\sin x - 1) = 0.
$$

Giải
$$
\text{a) Ta có } \sin 2x + 2\cos x = 0 \Leftrightarrow 2\sin x \cos x + 2\cos x = 0
$$

$$
\Leftrightarrow 2\cos x(\sin x + 1) = 0 \Leftrightarrow \begin{cases} \cos x = 0 \\ \sin x = -1 \end{cases} \Leftrightarrow \begin{cases} x = \frac{\pi}{2} + k\pi \\ x = -\frac{\pi}{2} + k2\pi \end{cases} (k \in \mathbb{Z}).
$$

$$
\text{b) Ta có } \sin^3 x + \cos^3 x = 0 \Leftrightarrow \sin^3 x = (-\cos x)^3 \Leftrightarrow \sin x = -\cos x
$$

$$
\Leftrightarrow \sin x = \sin\left(-\frac{\pi}{2} + x\right) \Leftrightarrow \begin{cases} x = \left(-\frac{\pi}{2} + x\right) + k2\pi \\ x = \pi - \left(-\frac{\pi}{2} + x\right) + k2\pi \end{cases}.
$$

$$
\text{Từ đó, ta được nghiệm của phương trình là: } x = \frac{3\pi}{4} + k\pi (k \in \mathbb{Z}).
$$

---
*22*

$$
\begin{aligned} \text{c) Ta có } \sin(x + 30^\circ)\cos(2x - 150^\circ) = 0 &\Leftrightarrow \begin{cases} \sin(x + 30^\circ) = 0 \\ \cos(2x - 150^\circ) = 0 \end{cases} \\ &\Leftrightarrow \begin{cases} x + 30^\circ = k180^\circ \\ 2x - 150^\circ = 90^\circ + k180^\circ \end{cases} \Leftrightarrow \begin{cases} x = -30^\circ + k180^\circ \\ x = 120^\circ + k90^\circ \end{cases} \quad (k \in \mathbb{Z}). \end{aligned}
$$

d) Điều kiện $\cos x \neq 0$.
$$
\begin{aligned} \text{Ta có } (3\tan x - \sqrt{3})(2\sin x - 1) = 0 &\Leftrightarrow \begin{cases} \tan x = \frac{\sqrt{3}}{3} \\ \sin x = \frac{1}{2} \end{cases} \Leftrightarrow \begin{cases} \tan x = \tan \frac{\pi}{6} \\ \sin x = \sin \frac{\pi}{6} \end{cases} \\ &\Leftrightarrow \begin{cases} x = \frac{\pi}{6} + k\pi \\ x = \frac{\pi}{6} + k2\pi \\ x = \frac{5\pi}{6} + k2\pi \end{cases} \Leftrightarrow \begin{cases} x = \frac{\pi}{6} + k\pi \\ x = \frac{5\pi}{6} + k2\pi \end{cases} \quad (k \in \mathbb{Z}). \end{aligned}
$$

Vì góc $x$ với $\sin x = \frac{1}{2}$ thoả mãn điều kiện $\cos x \neq 0$, nên nghiệm của phương trình là
$$
x = \frac{\pi}{6} + k\pi \text{ và } x = \frac{5\pi}{6} + k2\pi \quad (k \in \mathbb{Z}).
$$

**Ví dụ 4.** Tìm tất cả các nghiệm của phương trình $\sin x = \cos x$ trên đoạn $[-5\pi; 10\pi]$.
**Giải**
$$
\begin{aligned} \text{Ta có } \sin x = \cos x &\Leftrightarrow \sin x = \sin\left(\frac{\pi}{2} - x\right) \\ &\Leftrightarrow \begin{cases} x = \frac{\pi}{2} - x + k2\pi \\ x = \pi - \left(\frac{\pi}{2} - x\right) + k2\pi \end{cases} \Leftrightarrow x = \frac{\pi}{4} + k\pi \quad (k \in \mathbb{Z}). \end{aligned}
$$

Vì $x \in [-5\pi; 10\pi]$ nên $-5\pi \le \frac{\pi}{4} + k\pi \le 10\pi \Leftrightarrow -\frac{21}{4} \le k \le \frac{39}{4}$.
Mặt khác, vì $k \in \mathbb{Z}$ nên $k \in \{-5; -4; \dots; 9\}$.
---
*23*

Vậy phương trình đã cho có 15 nghiệm trên đoạn $[-5\pi; 10\pi]$ là $x = \frac{\pi}{4} + k\pi$ với $k \in \{-5; -4; \dots; 9\}$.
## C. BÀI TẬP

1.25.
$$
\text{a) } 2\sin\left(\frac{x}{3} + 15^{\circ}\right) + \sqrt{2} = 0;
$$

$$
\text{b) } \cos\left(2x + \frac{\pi}{5}\right) = -1;
$$

$$
\text{c) } 3\tan 2x + \sqrt{3} = 0;
$$

$$
\text{d) } \cot(2x - 3) = \cot 15^{\circ}.
$$

1.26.
$$
\text{a) } \sin(2x + 15^{\circ}) + \cos(2x - 15^{\circ}) = 0;
$$

$$
\text{b) } \cos\left(2x + \frac{\pi}{5}\right) + \cos\left(3x - \frac{\pi}{6}\right) = 0;
$$

$$
\text{c) } \tan x + \cot x = 0;
$$

$$
\text{d) } \sin x + \tan x = 0.
$$

1.27.
$$
\text{a) } (2 + \cos x)(3\cos 2x - 1) = 0;
$$

$$
\text{b) } 2\sin 2x - \sin 4x = 0;
$$

$$
\text{c) } \cos^6 x - \sin^6 x = 0;
$$

$$
\text{d) } \tan 2x \cot x = 1.
$$

1.28. $x$ $x$
$$
\text{a) } y = \cos\left(2x - \frac{\pi}{3}\right) \text{ và } y = \cos\left(x - \frac{\pi}{4}\right);
$$

$$
\text{b) } y = \sin\left(3x - \frac{\pi}{4}\right) \text{ và } y = \sin\left(x - \frac{\pi}{6}\right).
$$

1.29. 2.5 m 2 m $h$ $r$ $r = h\sin\theta$ $\theta$
$$
y = 2 + 2.5 \sin 2\pi \left( x - \frac{1}{4} \right)
$$

$x$ $r$ $h$
a) $h$ $r$ $r = h\sin\theta$ $\theta$
b) $h$ $r$ $r = h\sin\theta$ $\theta$
> *Mô phỏng guồng nước*

---
*24*

- 1.30. Số giờ có ánh sáng mặt trời của một thành phố A trong ngày thứ t (ở đây t là số ngày tính từ ngày 1 tháng giêng) của một năm không nhuận được mô hình hoá bởi hàm số
$$
L(t) = 12 + 2,83 \sin \left( \frac{2\pi}{365} (t - 80) \right) \text{ với } t \in \mathbb{Z} \text{ và } 0 < t \le 365.
$$

- a) Vào ngày nào trong năm thì thành phố A có ít giờ ánh sáng mặt trời nhất?
- b) Vào ngày nào trong năm thì thành phố A có nhiều giờ ánh sáng mặt trời nhất?
- c) Vào ngày nào trong năm thì thành phố A có khoảng 10 giờ ánh sáng mặt trời?
## BÀI TẬP CUỐI CHƯƠNG I

## A. TRẮC NGHIỆM

- Câu 1.31. Đổi số đo góc $\alpha = 105^\circ$ sang radian ta được
- A. $\alpha = \frac{5\pi}{8}$.
- B. $\alpha = \frac{\pi}{8}$.
- C. $\alpha = \frac{7\pi}{12}$.
- D. $\alpha = \frac{9\pi}{12}$.
- Câu 1.32. Cho góc lượng giác (Ou, Ov) có số đo $\alpha$ mà $\widehat{Ov}$ là góc tù. Mệnh đề nào sau đây đúng?
- A. Có số nguyên $k$ để $\frac{\pi}{2} + k2\pi < \alpha < \frac{3\pi}{2} + k2\pi$.
- B. $-\pi \le \alpha < -\frac{\pi}{2}$.
- C. $-\frac{\pi}{2} < \alpha \le \frac{3\pi}{2}$.
- D. $\frac{\pi}{2} < \alpha < \pi$.
- Câu 1.33. Giá trị $\cot \frac{89\pi}{6}$ bằng
- A. $-\frac{\sqrt{3}}{3}$.
- B. $\sqrt{3}$.
- C. $-\sqrt{3}$.
- D. $\frac{\sqrt{3}}{3}$.
- Câu 1.34. Cho $\frac{\pi}{2} < \alpha < \pi$. Mệnh đề nào sau đây đúng?
- A. $\sin \alpha < 0; \cos \alpha > 0$.
- B. $\sin \alpha > 0; \cos \alpha > 0$.
- C. $\sin \alpha < 0; \cos \alpha < 0$.
- D. $\sin \alpha > 0; \cos \alpha < 0$.
- Câu 1.35. Trong các đằng thức sau, đằng thức nào sai?
- A. $\sin(\frac{\pi}{2} - x) = \cos x$.
- B. $\sin(\frac{\pi}{2} + x) = \cos x$.
- C. $\tan(\frac{\pi}{2} - x) = \cot x$.
- D. $\tan(\frac{\pi}{2} + x) = \cot x$.
---
*25*

Câu 1.36. Trong các đăng thức sau, đăng thức nào đúng?
- A. $\sin(180^\circ - a) = -\cos a$.
- B. $\sin(180^\circ - a) = -\sin a$.
- C. $\sin(180^\circ - a) = \sin a$.
- D. $\sin(180^\circ - a) = \cos a$.
Câu 1.37. Biết $\sin x = \frac{1}{2}$. Giá trị của $\cos^2 x$ bằng
- A. $\cos^2 x = \frac{1}{2}$.
- B. $\cos^2 x = \frac{\sqrt{3}}{2}$.
- C. $\cos^2 x = \frac{1}{4}$.
- D. $\cos^2 x = \frac{3}{4}$.
Câu 1.38. Biết $\cot x = \frac{1}{2}$. Giá trị của biểu thức $\frac{4\sin x + 5\cos x}{2\sin x - 3\cos x}$ bằng
- A. $\frac{1}{17}$.
- B. $\frac{5}{9}$.
- C. 13.
- D. $\frac{2}{9}$.
Câu 1.39. Trong các đăng thức sau, đăng thức nào sai?
- A. $\cos u + \cos v = 2\cos\frac{u+v}{2}\cos\frac{u-v}{2}$.
- B. $\cos u - \cos v = 2\sin\frac{u+v}{2}\sin\frac{u-v}{2}$.
- C. $\sin u + \sin v = 2\sin\frac{u+v}{2}\cos\frac{u-v}{2}$.
- D. $\sin u - \sin v = 2\cos\frac{u+v}{2}\sin\frac{u-v}{2}$.
Câu 1.40. Trong các đăng thức sau, đăng thức nào sai?
- A. $\sin 2a = 2\sin a \cos a$.
- B. $\cos 2a = \cos^2 a - \sin^2 a$.
- C. $\cos 2a = 1 - 2\sin^2 a$.
- D. $\tan 2a = \frac{2\tan a}{1 + \tan^2 a}$.
Câu 1.41. Tập xác định của hàm số $y = \sqrt{1 - \cos x}$ là
- A. $\mathbb{R} \setminus \{\frac{\pi}{2} + k2\pi | k \in \mathbb{Z}\}$.
- B. $\mathbb{R} \setminus \{k\pi | k \in \mathbb{Z}\}$.
- C. $\mathbb{R} \setminus \{k2\pi | k \in \mathbb{Z}\}$.
- D. $\mathbb{R}$.
Câu 1.42. Khẳng định nào sau đây đúng?
- A. Hàm số $y = \cos x$ nghịch biến trên khoảng $(-\pi; 0)$ và đồng biến trên khoảng $(0; \pi)$.
- B. Hàm số $y = \cos x$ đồng biến trên các khoảng $(-\pi; 0)$ và $(0; \pi)$.
---
*26*

- C. Hàm số $y = \cos x$ nghịch biến trên các khoảng $(-\pi; 0)$ và $(0; \pi)$.
- D. Hàm số $y = \cos x$ đồng biến trên khoảng $(-\pi; 0)$ và nghịch biến trên khoảng $(0; \pi)$.
**Câu 1.43.** Khẳng định nào sau đây sai?
- A. Tập xác định của hàm số $y = \tan x$ là $D = \mathbb{R} \setminus \left\{\frac{\pi}{2} + k\pi | k \in \mathbb{Z}\right\}$.
- B. Hàm số $y = \tan x$ đồng biến trên các khoảng $\left(-\frac{\pi}{2} + k\pi; \frac{\pi}{2} + k\pi\right)$ với mọi $k \in \mathbb{Z}$.
- C. Tập giá trị của hàm số $y = \tan x$ là $\left(-\frac{\pi}{2}; \frac{\pi}{2}\right)$.
- D. Hàm số $y = \tan x$ là hàm số tuần hoàn với chu kì $\pi$.
**Câu 1.44.** Hàm số nào dưới đây có đồ thị nhận trục tung làm trục đối xứng?
- A. $y = \cos x$.
- B. $y = \sin^3 x$.
- C. $y = \sin x$.
- D. $y = \tan x$.
**Câu 1.45.** Mệnh đề nào sau đây sai?
- A. Hàm số $y = \sin x$ tuần hoàn với chu kì $2\pi$.
- B. Hàm số $y = \cos x$ tuần hoàn với chu kì $2\pi$.
- C. Hàm số $y = \tan x$ tuần hoàn với chu kì $2\pi$.
- D. Hàm số $y = \cot x$ tuần hoàn với chu kì $\pi$.
**Câu 1.46.** Mệnh đề nào sau đây sai?
- A. Hàm số $y = \sin x \cos 2x$ là hàm số tuần hoàn.
- B. Hàm số $y = \sin x \cos 2x$ là hàm số lẻ.
- C. Hàm số $y = x \sin x$ là hàm số tuần hoàn.
- D. Hàm số $y = x \sin x$ là hàm số chắn.
**Câu 1.47.** Mệnh đề nào dưới đây đúng?
- A. $\cos x = -1 \Leftrightarrow x = \pi + k2\pi (k \in \mathbb{Z})$.
- B. $\sin x = 0 \Leftrightarrow x = k2\pi (k \in \mathbb{Z})$.
- C. $\tan x = 0 \Leftrightarrow x = k2\pi (k \in \mathbb{Z})$.
- D. $\cos x = 0 \Leftrightarrow x = \frac{\pi}{2} + k2\pi (k \in \mathbb{Z})$.
**Câu 1.48.** Số nghiệm của phương trình $2\cos x = \sqrt{3}$ trên đoạn $\left[0; \frac{5\pi}{2}\right]$ là
- A. 1.
- B. 4.
- C. 3.
- D. 2.
---
*27*

- Câu 1.49. Tổng các nghiệm thuộc khoảng $(0; 2\pi)$ của phương trình $3\cos x - 1 = 0$ bằng
- A. $S = 2\pi$.
- B. $S = 0$.
- C. $S = 4\pi$.
- D. $S = 3\pi$.
- Câu 1.50. Giá trị của các hàm số $y = \sin 3x$ và $y = \sin x$ bằng nhau khi và chỉ khi
- A. $\begin{cases} x = k\pi \\ x = \frac{\pi}{4} + k\frac{\pi}{2} \end{cases} (k \in \mathbb{Z})$.
- B. $x = k\frac{\pi}{4} (k \in \mathbb{Z})$.
- C. $x = k\frac{\pi}{2} (k \in \mathbb{Z})$.
- D. $\begin{cases} x = k2\pi \\ x = \frac{\pi}{4} + k2\pi \end{cases} (k \in \mathbb{Z})$.
## B. TỰ LUẬN

- 1.51. Trên đường tròn lượng giác, xác định điểm $M$ biểu diễn các góc lượng giác có số đo sau và tính các giá trị lượng giác của chúng:
- a) $\frac{23\pi}{4}$;
- b) $\frac{31\pi}{6}$;
- c) $-1380^\circ$.
- 1.52. Kim phút và kim giờ của đồng hồ lớn nhà Bưu điện Thành phố Hà Nội theo thứ tự dài 1,75 m và 1,26 m. Hỏi trong 15 phút, mũi kim phút vạch nên cung tròn có độ dài bao nhiêu mét? cũng câu hỏi đó cho mũi kim giờ.
- 1.53. Huyện lị Quản Bạ tỉnh Hà Giang và huyện lị Cái Nước tỉnh Cà Mau cùng nằm ở $105^\circ$ kinh đông, nhưng Quản Bạ ở $23^\circ$ vĩ bắc, Cái Nước ở vĩ độ $9^\circ$ bắc. Hãy tính độ dài cung kinh tuyến nối hai huyện lị đó (khoảng cách theo đường chim bay), coi Trái Đất có bán kính 6 378 km.
- 1.54. Cho $\cos \alpha = \frac{3}{4}$, $\sin \alpha > 0$; $\sin \beta = \frac{3}{5}$, $\beta \in (\frac{9\pi}{2}; 5\pi)$. Hãy tính $\cos 2\alpha$, $\sin 2\alpha$, $\cos 2\beta$, $\sin 2\beta$, $\cos(\alpha + \beta)$, $\sin(\alpha - \beta)$.
- 1.55. Rút gọn các biểu thức sau
- a) $\frac{\sin(45^\circ + \alpha) - \cos(45^\circ + \alpha)}{\sin(45^\circ + \alpha) + \cos(45^\circ + \alpha)}$;
- b) $\frac{\sin 2\alpha + \sin \alpha}{1 + \cos 2\alpha + \cos \alpha}$;
- c) $\frac{1 + \cos \alpha - \sin \alpha}{1 - \cos \alpha - \sin \alpha}$;
- d) $\frac{\sin \alpha + \sin 3\alpha + \sin 5\alpha}{\cos \alpha + \cos 3\alpha + \cos 5\alpha}$.
- 1.56. Chứng minh các biểu thức sau không phụ thuộc vào $x$:
- a) $A = \sin(\frac{\pi}{4} + x) - \cos(\frac{\pi}{4} - x)$;
- b) $B = \cos(\frac{\pi}{6} - x) - \sin(\frac{\pi}{3} + x)$;
---
*28*

$$
c) C = \sin^2 x + \cos\left(\frac{\pi}{3} - x\right) \cos\left(\frac{\pi}{3} + x\right); \quad c) D = \frac{1 - \cos 2x + \sin 2x}{1 + \cos 2x + \sin 2x} \cdot \cot x.
$$

1.57. Hai sóng âm có phương trình lần lượt là
$$
f_1(t) = C \sin \omega t \text{ và } f_2(t) = C \sin(\omega t + \alpha).
$$

Hai sóng này giao thoa với nhau tạo ra một âm kết hợp có phương trình
$$
f(t) = f_1(t) + f_2(t) = C \sin \omega t + C \sin(\omega t + \alpha).
$$

a) Sử dụng công thức cộng chỉ ra rằng hàm $f(t)$ có thể viết được dưới dạng $f(t) = A \sin \omega t + B \cos \omega t$, ở đó $A, B$ là hai hằng số phụ thuộc vào $\alpha$.
b) Khi $C = 10$ và $\alpha = \frac{\pi}{3}$, hãy tìm biên độ và pha ban đâu của sóng âm kết hợp, tức là tìm hai hằng số $k$ và $\varphi$ sao cho $f(t) = k \sin(\omega t + \varphi)$.
1.58. Tim tập xác định của các hàm số sau:
$$
a) y = \cos \frac{2x}{x-1};
$$

$$
b) y = \frac{1}{\cos x - \cos 3x};
$$

$$
c) y = \frac{1}{\cos x + \sin 2x};
$$

$$
d) y = \tan x + \cot x.
$$

1.59. Tim giá trị lớn nhất và giá trị nhỏ nhất của các hàm số sau:
$$
a) y = \sin x - \cos x;
$$

$$
b) y = \sin x + \sin\left(\frac{\pi}{3} - x\right);
$$

$$
c) y = \sin^4 x + \cos^4 x;
$$

$$
d) y = \cos 2x + 2 \cos x - 1.
$$

1.60. Xét tính chắn lẻ của các hàm số sau:
$$
a) y = \sin^3 x - \cot x;
$$

$$
b) y = \frac{\cos x + \tan^2 x}{\cos x};
$$

$$
c) y = \sin 2x + \cos x;
$$

$$
d) y = 2 \cos\left(\frac{3\pi}{4} + x\right) \sin\left(\frac{\pi}{4} - x\right).
$$

1.61. Xét tính tuần hoàn của các hàm số sau:
$$
a) y = \sin \frac{x}{2} + \cos 3x;
$$

$$
b) y = \cos 5x + \tan \frac{x}{3}.
$$

1.62. các phương trình sau:
$$
a) \sin 3x = -\frac{\sqrt{3}}{2};
$$

$$
b) \tan\left(\frac{x}{3} + 10^{\circ}\right) = -\frac{1}{\sqrt{3}};
$$

$$
c) \sin 3x - \cos 5x = 0;
$$

$$
d) \tan 3x \tan x = 1.
$$

---
*29*

