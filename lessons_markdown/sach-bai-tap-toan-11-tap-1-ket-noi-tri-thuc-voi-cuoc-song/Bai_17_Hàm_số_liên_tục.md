# Bai 17 Hàm số liên tục

================================================================================

## C. BÀI TẬP

- 5.11. Cho hàm số $f(x) = \begin{cases} x & nếu x > 1 \\ 2 & nếu x = 1 \\ 1 & nếu x < 1 \end{cases}$. Hàm số $f(x)$ có giới hạn khi $x \to 1$ không?
- 5.12. Tính các giới hạn sau:
- a) $\lim_{x \to 2} \frac{\sqrt{4x + 1} - 3}{x - 2}$;
- b) $\lim_{x \to 1} \frac{x^3 + x^2 + x - 3}{x^3 - 1}$;
- c) $\lim_{x \to 2^+} \frac{x^2 - 5x + 6}{(x - 2)^2}$;
- d) $\lim_{x \to 0^-} \frac{x^2 + x - 2}{x}$.
- 5.13. Tìm $a$ để hàm số $f(x) = \begin{cases} x^2 + ax & nếu x > 3 \\ 3x^2 + 1 & nếu x \le 3 \end{cases}$ có giới hạn khi $x \to 3$.
- 5.14. Tìm các số thực $a$ và $b$ sao cho $\lim_{x \to 1} \frac{2x^2 - ax + 1}{x^2 - 3x + 2} = b$.
- 5.15. Cho hàm số $f(x) = \frac{\sqrt{x^2 - x + 2}}{x}$. Tính:
- a) $\lim_{x \to +\infty} f(x)$;
- b) $\lim_{x \to -\infty} f(x)$.
- 5.16. Tính giới hạn $\lim_{x \to +\infty} (1-x)(1-x^2)(1-x^3)$.
- 5.17. Cho hàm số $g(x) = \sqrt{x^2 + 2x} - \sqrt{x^2 - 1} - 2m$ với $m$ là tham số. Biết $\lim_{x \to +\infty} g(x) = 0$, tìm giá trị của $m$.
- 5.18. Cho $m$ là một số thực. Biết $\lim_{x \to -\infty} [(m-x)(mx+1)] = -\infty$. Xác định dấu của $m$.
- 5.19. Cho hàm số $f(x) = \frac{\sin^2 x}{x^2}$. Chứng minh rằng $\lim_{x \to +\infty} f(x) = 0$.
- 5.20. Một đơn vị sản xuất hàng thủ công ước tính chi phí để sản xuất $x$ đơn vị sản phẩm là $C(x) = 2x + 55$ (triệu đồng).
- a) Tìm hàm số $f(x)$ biểu thị chi phí trung bình để sản xuất mỗi đơn vị sản phẩm.
- b) Tính $\lim_{x \to +\infty} f(x)$. giới hạn này có ý nghĩa gì?
---
*83*

BÀI 17
## # HÀM SỐ LIÊN TỤC

## A. KIẾN THỨC CẦN NHỚ

### 1. Hàm số liên tục tại một điểm

a) Cho hàm số $y = f(x)$ xác định trên khoảng $(a; b)$ chứa điểm $x_0$. Hàm số $f(x)$ được gọi là liên tục tại điểm $x_0$ nếu $\lim_{x \to x_0} f(x) = f(x_0)$. Hàm số $f(x)$ không liên tục tại $x_0$ được gọi là gián đoạn tại điểm đó.
b) Hàm số $f(x)$ liên tục tại $x_0$ khi và chỉ khi $\lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = f(x_0)$.
### 2. Hàm số liên tục trên một khoảng

a) Hàm số $y = f(x)$ được gọi là liên tục trên khoảng $(a; b)$ nếu nó liên tục tại mọi điểm thuộc khoảng này.
Hàm số $y = f(x)$ được gọi là liên tục trên $[a; b]$ nếu nó liên tục trên khoảng $(a; b)$ và $\lim_{x \to a^+} f(x) = f(a)$, $\lim_{x \to b^-} f(x) = f(b)$.
Các khái niệm hàm số liên tục trên half-open interval như $(a; b]$, $[a; +\infty)$, ... được định nghĩa theo cách tương tự.
b) Đồ thị của hàm số liên tục trên một khoảng là một đường liền trên khoảng đó.
c) Tính liên tục của các hàm số sơ cấp cơ bản:
- Hàm số đa thức và các hàm số $y = \sin x$, $y = \cos x$ liên tục trên $\mathbb{R}$.
- Các hàm số $y = \tan x$, $y = \cot x$, $y = \sqrt{x}$ và hàm phân thức hữu tỉ (thương của hai đa thức) liên tục trên tập xác định của chúng.
### 3. Một số tính chất cơ bản

a) Giả sử hai hàm số $y = f(x)$ và $y = g(x)$ liên tục tại điểm $x_0$. Khi đó:
- Các hàm số $y = f(x) + g(x)$, $y = f(x) - g(x)$ và $y = f(x)g(x)$ liên tục tại điểm $x_0$;
- Hàm số $y = \frac{f(x)}{g(x)}$ liên tục tại điểm $x_0$ nếu $g(x_0) \neq 0$.
---
*84*

Ví dụ 5. Chứng tỏ rằng phương trình $2x^5 + a(x^2 - 1) + 1 = 0$ luôn có nghiệm với mọi số thực $a$.
Giải
Xét hàm số $f(x) = 2x^5 + a(x^2 - 1) + 1$. Ta có $f(1) = 3 > 0$, $f(-1) = -1 < 0$. Do $f(x)$ là hàm đa thức nên nó liên tục trên $[-1; 1]$. Do đó, theo tính chất của hàm liên tục, tồn tại ít nhất một điểm $c \in [-1; 1]$ sao cho $f(c) = 0$. Nói cách khác, $x = c$ là một nghiệm của phương trình đã cho.
## C. BÀI TẬP

5.21. Cho hàm số $g(x)$ liên tục trên $\mathbb{R}$ trừ điểm $x = 0$. Xét tính liên tục của hàm số $f(x) = \frac{g(x)}{x}$ tại $x = 1$.
5.22. Cho hàm số $f(x) = \begin{cases} 3 & \text{nếu } x \le 1 \\ ax + b & \text{nếu } 1 < x < 2 \\ 5 & \text{nếu } x \ge 2 \end{cases}$. Xác định $a, b$ để hàm số liên tục trên $\mathbb{R}$.
5.23. Tìm tham số $m$ để hàm số $f(x) = \begin{cases} \frac{x^2 - 1}{x - 1} & \text{nếu } x < 1 \\ mx + 1 & \text{nếu } x \ge 1 \end{cases}$ liên tục trên $\mathbb{R}$.
5.24. Xét tính liên tục của các hàm số sau trên tập xác định của chúng:
$$
\text{a) } f(x) = \frac{x^3 + x + 1}{x^2 - 3x + 2};
$$

$$
\text{b) } g(x) = \frac{\cos x}{x^2 + 3x - 4}.
$$

5.25. Chứng tỏ rằng các phương trình sau có nghiệm trong khoảng tương ứng:
$$
\text{a) } x^2 = \sqrt{x + 1}, \text{ trong khoảng } (1; 2).
$$

$$
\text{b) } \cos x = x, \text{ trong khoảng } (0; 1).
$$

---
*86*

## BÀI TẬP CUỐI CHƯƠNG V

## A. TRẮC NGHIỆM

- 5.26. Cho hai dãy số $(u_n)$ và $(v_n)$ thoả mãn $\lim_{n \to +\infty} u_n = 1$ và $\lim_{n \to +\infty} v_n = b \in \mathbb{R}$. Xét các khẳng định sau:
$$
(1) \lim_{n \to +\infty} (u_n + v_n) = 1 + b;
$$

$$
(2) \lim_{n \to +\infty} \frac{v_n}{u_n} = b;
$$

$$
(3) \lim_{n \to +\infty} (u_n + v_n) = b;
$$

$$
(4) \lim_{n \to +\infty} \frac{u_n}{v_n} = \frac{1}{b}.
$$

Số khẳng định đúng là
- A. 2.
- B. 1.
- C. 3.
- D. 4.
- 5.27. Cho $L = \lim_{n \to +\infty} (n^3 - 2n^2 + 1)$. Giá trị của $L$ là
- A. $L = 0$.
- B. $L = -\infty$.
- C. $L = +\infty$.
- D. $L = 1$.
- 5.28. Biết $\lim_{n \to +\infty} \frac{2n^2 + n - 1}{an^2 + 1} = 1$ với $a$ là tham số. Giá trị của $a^2 - 2a$ là
- A. $-1$.
- B. 0.
- C. 2.
- D. Không xác định.
- 5.29. Cho $u_n = \sqrt{n}(\sqrt{n+2} - \sqrt{n+1})$. Khi đó $\lim_{n \to +\infty} u_n$ bằng
- A. $+\infty$.
- B. 0.
- C. $\frac{1}{2}$.
- D. 1.
- 5.30. Tính tổng $S = -\frac{2}{3} + \frac{2}{9} - \frac{2}{27} + \dots + (-1)^n \frac{2}{3^n} + \dots$
- A. $S = \frac{1}{2}$.
- B. $S = -\frac{1}{2}$.
- C. $S = -3$.
- D. $S = 3$.
- 5.31. Cho hàm số $f(x)$ thoả mãn $\lim_{x \to 1^+} f(x) = 3$ và $\lim_{x \to 1^-} f(x) = -3$.
Khẳng định đúng là
- A. $\lim_{x \to 1} f(x) = 3$.
- B. $\lim_{x \to 1} f(x) = 0$.
- C. Không tồn tại $\lim_{x \to 1} f(x)$.
- D. $\lim_{x \to 1} f(x) = -3$.
---
*87*

- 5.32. Cho hàm số $f(x)$ thoả mãn $\lim_{x \to 1^+} f(x) = 2$ và $\lim_{x \to 1^-} f(x) = m + 1$.
Biết giới hạn của $f(x)$ khi $x \to 1$ tồn tại. Giá trị của $m$ là
- A. $m = 1$.
- B. $m = -1$.
- C. $m = 3$.
- D. Không tồn tại $m$.
- 5.33. Biết hàm số $f(x) = \begin{cases} x^2 + a & \text{nếu } x \le 1 \\ 2x + b & \text{nếu } x > 1 \end{cases}$ có giới hạn khi $x \to 1$.
Giá trị của $a - b$ bằng
- A. $-1$.
- B. 0.
- C. 1.
- D. 3.
- 5.34. giới hạn $\lim_{x \to 1^+} \frac{x-1}{\sqrt{x-1}}$ là
- A. $+\infty$.
- B. Không tồn tại.
- C. 2.
- D. 0.
- 5.35. Cho $f(x) = \frac{x^2 - x}{|x|}$. Khi đó, giới hạn $\lim_{x \to 0} f(x)$ là
- A. 0.
- B. $-1$.
- C. 1.
- D. Không tồn tại.
- 5.36. giới hạn $\lim_{x \to \infty} \frac{\sqrt{x^2 + 2} - x}{x}$ là
- A. $+\infty$.
- B. 0.
- C. $-2$.
- D. Không tồn tại.
- 5.37. Cho hàm số $f(x) = \begin{cases} 2 & \text{nếu } -1 < x \le 1 \\ 1-x & \text{nếu } x \le -1 \text{ hoặc } x > 1 \end{cases}$. Mệnh đề đúng là
- A. Hàm số $f(x)$ liên tục trên $[-1; 1]$.
- B. Hàm số $f(x)$ liên tục trên $(-1; 1]$.
- C. Hàm số $f(x)$ liên tục trên $[-1; 1)$.
- D. Hàm số $f(x)$ liên tục trên $\mathbb{R}$.
- 5.38. Xét hàm số $f(x) = \begin{cases} \frac{x^2 + 3x + 2}{x + 1} & \text{nếu } x \neq -1 \\ m & \text{nếu } x = -1 \end{cases}$ với $m$ là tham số. Hàm số
$f(x)$ liên tục trên $\mathbb{R}$ khi
- A. $m = 0$.
- B. $m = 3$.
- C. $m = -1$.
- D. $m = 1$.
---
*88*

- 5.39. Cho hàm số $f(x) = \frac{x(x-1)}{\sqrt{x-1}}$. Hàm số này liên tục trên
- A. $(1; +\infty)$.
- B. $(-\infty; 1)$.
- C. $[1; +\infty)$.
- D. $(-\infty; 1]$.
- 5.40. Cho phương trình $x^7 + x^5 = 1$. Mệnh đề đúng là
- A. Phương trình có nghiệm âm.
- B. Phương trình có nghiệm trong khoảng $(0; 1)$.
- C. Phương trình có nghiệm trong khoảng $(1; 2)$.
- D. Phương trình vô nghiệm.
## B. TỰ LUẬN

- 5.41. Cho dãy số $(u_n)$ thoả mãn $|u_n| \le 1$. Tính $\lim_{n \to +\infty} \frac{u_n}{n+1}$.
- 5.42. Tìm giới hạn của dãy số $(u_n)$ với $u_n = \frac{n\sqrt{1+2+\cdots+n}}{2n^2+3}$.
- 5.43. Viết các số thập phân vô hạn tuần hoàn sau dưới dạng phân số:
- a) $-0,(31)$;
- b) $2,(121)$.
- 5.44. Cho hình vuông $H_1$ có cạnh bằng $a$. Chia mỗi cạnh của hình vuông này thành bốn phần bằng nhau và nối các điểm chia một cách thích hợp để có hình vuông $H_2$. Lặp lại cách làm như trên với hình vuông $H_2$ để được hình vuông $H_3$.
Tiếp tục quá trình trên ta nhận được dãy hình vuông $H_1, H_2, H_3, \dots, H_n, \dots$. Gọi $s_n$ là diện tích của hình vuông $H_n$.
- a) Tính $s_n$.
- b) Tính tổng $T = s_1 + s_2 + \cdots + s_n + \cdots$
- 5.45. Tìm $a$ là số thực thoả mãn $\lim_{x \to +\infty} \left( \frac{2x^2 + 1}{x^2 + 2x + 3} + a^2 + 3a \right) = 0$.
- 5.46. Tính các giới hạn sau:
- a) $\lim_{x \to -\infty} \frac{x(x+1)(2x-1)}{5x^3 + x + 7}$;
---
*89*

b) $\lim_{x \to \infty} (x^3 - 1)(2 - x^5)$;

c) $\lim_{x \to +\infty} (\sqrt[3]{x^3 + x^2 + 1} - x)$.

5.47. Tính $\lim_{x \to \infty} (1-x)(1-2x)...(1-2018x)$.
5.48. Biết $\lim_{x \to 0} \frac{\sin x}{x} = 1$. Hãy tính:
a) $\lim_{x \to 0} \frac{\sin x}{x^3}$;

b) $\lim_{x \to 0^+} \frac{\sin x}{x^2}$;

c) $\lim_{x \to 0^-} \frac{\sin x}{x^2}$.

5.49. Tính $\lim_{x \to 0} x \sin \frac{1}{x}$.
5.50. Cho hàm số $f(x) = \frac{\sqrt{x-1} - \sqrt{1-x}}{x}$. Phải bổ sung thêm giá trị $f(0)$ bằng bao nhiêu để hàm số $f(x)$ liên tục tại $x = 0$?
5.51. Cho hàm số $f(x) = \begin{cases} \frac{1}{x} & \text{nếu } x \neq 0 \\ 2 & \text{nếu } x = 0 \end{cases}$.
a) Chứng minh rằng $f(-1) \cdot f(1) < 0$.

b) Chứng minh rằng phương trình $f(x) = 0$ không có nghiệm thuộc khoảng $(-1, 1)$.

c) Có kết luận gì về tính liên tục của hàm số $f(x)$ trên đoạn $[-1, 1]$?

5.52. Một điểm dịch vụ trông giữ xe ô tô thu phí 30 nghìn đồng trong giờ đâu tiên và thu thêm 20 nghìn đồng cho mỗi giờ tiếp theo.
a) Viết hàm số $f(x)$ mô tả số tiền phí theo thời gian trông giữ.

$$
b) Xét tính liên tục của hàm số này.
$$

---
*90*

LỜI GIẢI – HƯỚNG DÃN – ĐÁP SỐ
## CHƯƠNG I. HÀM SỐ LƯỢNG GIÁC VÀ PHƯƠNG TRÌNH LƯỢNG GIÁC

### BÀI 1. GIÁ TRỊ LƯỢNG GIÁC CỦA GÓC LƯỢNG GIÁC

1.1. Hoàn thành bảng sau:
<table><tr><td>Số đo độ</td><td>20°</td><td>990°</td><td>150°</td><td>500°</td><td>-150°</td><td>84°</td></tr><tr><td>Số đo radian</td><td>/9</td><td>11/2</td><td>5/6</td><td>25/9</td><td>-5/6</td><td>7/15</td></tr></table>
1.2. HD. Vẽ đường tròn lượng giác và tìm điểm biểu diễn trên đường tròn lượng giác.
$$
1.3. \text{a) Ta có } l = R\alpha = 20 \cdot \frac{2\pi}{7} = \frac{40\pi}{7} \text{ (m).}
$$

$$
\text{b) Ta có } l = R \cdot \frac{\pi a}{180} = 20 \cdot \frac{\pi 36}{180} = 4\pi \text{ (m).}
$$

1.4. TừStreet, $\sin^2 x + \cos^2 x = 1$, suy ra
$$
\sin^2 x = 1 - \cos^2 x = 1 - \frac{25}{169} = \frac{144}{169}.
$$

Mặt khác $90° < x < 180°$ nên $\sin x > 0$. Do đó
$$
\sin x = \sqrt{\frac{144}{169}} = \frac{12}{13}.
$$

$$
\text{Từ đó tính được } \tan x = \frac{12}{13} : \left(-\frac{5}{13}\right) = -\frac{12}{5}; \cot x = -\frac{5}{12}.
$$

---
*91*

- 1.5. a) Ta có: $\sin a + \cos a = m$ nên $(\sin a + \cos a)^2 = m^2$ hay $1 + 2\sin a \cos a = m^2$.
Từ đó suy ra $\sin a \cos a = \frac{m^2 - 1}{2}$.
$$
\begin{aligned} \text{b) } \sin^3 a + \cos^3 a &= (\sin a + \cos a)^3 - 3\sin a \cos a(\sin a + \cos a) \\ &= m^3 - 3m \frac{m^2 - 1}{2} = \frac{3m - m^3}{2}. \end{aligned}
$$

$$
\begin{aligned} \text{c) } \sin^4 a + \cos^4 a &= (\sin^2 a + \cos^2 a)^2 - 2\sin^2 a \cos^2 a \\ &= 1 - 2\sin^2 a \cos^2 a = 1 - \frac{(m^2 - 1)^2}{2}. \end{aligned}
$$

- 1.6. a) $VT = \cos^4 x - \sin^4 x = (\cos^2 x - \sin^2 x)(\cos^2 x + \sin^2 x) = \cos^2 x - \sin^2 x$ $= \cos^2 x - (1 - \cos^2 x) = 2\cos^2 x - 1 = VP$.
b) Ta có
$$
\begin{aligned} VT &= \tan^2 x - \sin^2 x = \frac{\sin^2 x}{\cos^2 x} - \sin^2 x = \frac{\sin^2 x (1 - \cos^2 x)}{\cos^2 x} = \frac{\sin^2 x}{\cos^2 x} \cdot \sin^2 x \\ &= \tan^2 x \cdot \sin^2 x = VP. \end{aligned}
$$

$$
\begin{aligned} \text{c) } VT &= (\sin x + \cos x)^2 + (\sin x - \cos x)^2 \\ &= \sin^2 x + 2\sin x \cos x + \cos^2 x + \sin^2 x - 2\sin x \cos x + \cos^2 x \\ &= 2\sin^2 x + 2\cos^2 x = 2(\sin^2 x + \cos^2 x) = 2 = VP. \end{aligned}
$$

$$
\begin{aligned} 1.7. \quad A &= 2 \cos^4 x - \sin^4 x + \sin^2 x \cos^2 x + 3 \sin^2 x \\ &= \cos^4 x - \sin^4 x + \cos^4 x + \sin^2 x \cos^2 x + 3 \sin^2 x \\ &= \cos^2 x - \sin^2 x + \cos^2 x + 3 \sin^2 x = 2\cos^2 x + 2\sin^2 x = 2. \end{aligned}
$$

- 1.8. a) Trong 1 giây, bánh xe quay được $\frac{12}{6} = 2$ vòng, tức là quay được một góc $4\pi$ (rad) hay $720^\circ$.
b) Trong 1 phút, quăng đường mà người đi xe đã đi được là:
$$
I = 430 \cdot 4\pi \cdot 60 = 103200\pi (\text{mm}).
$$

---
*92*

- 1.9. Một giờ, kim phút quét được một góc lượng giác $2\pi$; kim giờ quét được một góc $\frac{\pi}{6}$. Hiệu vận tốc giữa kim phút và kim giờ là $2\pi - \frac{\pi}{6} = \frac{11\pi}{6}$.
Vào lúc 4 giờ hai kim tạo với nhau một góc là $\frac{2\pi}{3}$.
Khoảng thời gian ít nhất để hai kim vuông góc với nhau là
$$
\left(\frac{2\pi}{3} - \frac{\pi}{2}\right) \cdot \frac{11\pi}{6} = \frac{1}{11} \text{ (giờ).}
$$

Vậy sau $\frac{1}{11}$ (giờ) hai kim sẽ vuông góc với nhau.
Tổng quăng đường hai đâu mút kim đi được là
$$
I = R \cdot \alpha = 6 \cdot \frac{1}{11} \cdot \frac{\pi}{6} + 11 \cdot \frac{1}{11} \cdot 2\pi = \frac{23\pi}{11} \text{ (cm).}
$$

## BÀI 2. CÔNG THỨC LƯỢNG GIÁC

$$
\begin{aligned} 1.10. \cos 105^\circ &= \cos(60^\circ + 45^\circ) = \cos 60^\circ \cos 45^\circ - \sin 60^\circ \sin 45^\circ \\ &= \frac{1}{2} \cdot \frac{\sqrt{2}}{2} - \frac{\sqrt{3}}{2} \cdot \frac{\sqrt{2}}{2} = \frac{\sqrt{2} - \sqrt{6}}{4}. \end{aligned}
$$

$$
\begin{aligned} \sin 105^\circ &= \sin(60^\circ + 45^\circ) = \sin 60^\circ \cos 45^\circ + \cos 60^\circ \sin 45^\circ \\ &= \frac{\sqrt{3}}{2} \cdot \frac{\sqrt{2}}{2} + \frac{1}{2} \cdot \frac{\sqrt{2}}{2} = \frac{\sqrt{2} + \sqrt{6}}{4}. \end{aligned}
$$

$$
\tan 105^\circ = \frac{\sqrt{2} + \sqrt{6}}{\sqrt{2} - \sqrt{6}}; \cot 105^\circ = \frac{\sqrt{2} - \sqrt{6}}{\sqrt{2} + \sqrt{6}}.
$$

- 1.11. Vì $\frac{\pi}{4} < x < \frac{\pi}{2}$ nên $\sin x > 0$, $\cos x > 0$. Áp dụng công thức hạ bậc, ta có
$$
\sin^2 x = \frac{1 - \cos 2x}{2} = \frac{9}{10} \Rightarrow \sin x = \frac{3}{\sqrt{10}}.
$$

$$
\cos^2 x = \frac{1 + \cos 2x}{2} = \frac{1}{10} \Rightarrow \cos x = \frac{1}{\sqrt{10}}.
$$

Theo công thức cộng, ta có
$$
\sin\left(x + \frac{\pi}{3}\right) = \sin x \cos \frac{\pi}{3} + \cos x \sin \frac{\pi}{3} = \frac{3}{\sqrt{10}} \cdot \frac{1}{2} + \frac{1}{\sqrt{10}} \cdot \frac{\sqrt{3}}{2} = \frac{3 + \sqrt{3}}{2\sqrt{10}}.
$$

---
*93*

$$
\cos\left(2x - \frac{\pi}{4}\right) = \cos 2x \cos \frac{\pi}{4} + \sin \frac{\pi}{4} \sin 2x = -\frac{4}{5} \cdot \frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2} \cdot 2 \cdot \frac{3}{\sqrt{10}} \cdot \frac{1}{\sqrt{10}} = -\frac{\sqrt{2}}{10}.
$$

$$
\begin{aligned} 1.12. \sin^4 a + \cos^4 a &= (\sin^2 a + \cos^2 a)^2 - 2\sin^2 a \cos^2 a = 1 - 2 \cdot (\sin a \cos a)^2 \\ &= 1 - \frac{1}{2}\sin^2 2a = 1 - \frac{1}{2}\left(\frac{1 - \cos 4a}{2}\right) = 1 - \frac{1}{4} + \frac{1}{4}\cos 4a = \frac{3}{4} + \frac{1}{4}\cos 4a. \end{aligned}
$$

$$
\begin{aligned} 1.13. \text{a) } A &= \sin \frac{\pi}{9} - \sin \frac{5\pi}{9} + \sin \frac{7\pi}{9} = \left(\sin \frac{\pi}{9} + \sin \frac{7\pi}{9}\right) - \sin \frac{5\pi}{9} \\ &= 2\sin \frac{4\pi}{9} \cdot \cos \frac{\pi}{3} - \sin \frac{5\pi}{9} = \sin \frac{4\pi}{9} - \sin \frac{5\pi}{9} = 0. \end{aligned}
$$

$$
\text{b) Vì } \sin 78^\circ = \cos 12^\circ; \sin 66^\circ = \cos 24^\circ; \sin 42^\circ = \cos 48^\circ \text{ nên} \\ B = \sin 6^\circ \cos 12^\circ \cos 24^\circ \cos 48^\circ.
$$

Nhân hai vế với $\cos 6^\circ$ và áp dụng công thức góc nhân đối, ta được:
$$
\begin{aligned} \cos 6^\circ \cdot B &= \cos 6^\circ \sin 6^\circ \cos 12^\circ \cos 24^\circ \cos 48^\circ = \frac{1}{16} \sin 96^\circ \\ &= \frac{1}{16} \sin(90^\circ + 6^\circ) = \frac{1}{16} \cos 6^\circ. \end{aligned}
$$

$$
\text{Vậy } B = \frac{1}{16}.
$$

1.14. a) Ta có
$$
\begin{aligned} \sqrt{2} \cos\left(a + \frac{\pi}{4}\right) &= \sqrt{2} \left(\cos a \cos \frac{\pi}{4} - \sin a \sin \frac{\pi}{4}\right) = \sqrt{2} \left(\frac{\sqrt{2}}{2} \cos a - \frac{\sqrt{2}}{2} \sin a\right) \\ &= \sqrt{2} \cdot \frac{\sqrt{2}}{2} \cdot (\cos a - \sin a) = \cos a - \sin a. \end{aligned}
$$

$$
\begin{aligned} \text{b) Ta có } 2\sin\left(a + \frac{\pi}{3}\right) &= 2\left(\sin a \cos \frac{\pi}{3} + \cos a \sin \frac{\pi}{3}\right) = 2\left(\frac{1}{2}\sin a + \frac{\sqrt{3}}{2}\cos a\right) \\ &= \sin a + \sqrt{3} \cos a. \end{aligned}
$$

$$
1.15. VT = 2\sin\frac{A+B}{2}\cos\frac{A-B}{2} + 2\sin\frac{C}{2}\cos\frac{C}{2}.
$$

$$
\text{Mặt khác, trong tam giác } ABC, \text{ ta có } A + B + C = \pi \text{ nên } \frac{A+B}{2} = \frac{\pi}{2} - \frac{C}{2}.
$$

$$
\text{Từ đó suy ra: } \sin \frac{A+B}{2} = \cos \frac{C}{2}, \sin \frac{C}{2} = \cos \frac{A+B}{2}.
$$

---
*94*

Vậy
$$
\begin{aligned} VT &= 2\cos\frac{C}{2}\cos\frac{A-B}{2} + 2\cos\frac{A+B}{2}\cos\frac{C}{2} = 2\cos\frac{C}{2}\left(\cos\frac{A-B}{2} + \cos\frac{A+B}{2}\right) \\ &= 4\cos\frac{C}{2}\cos\frac{A}{2}\cos\frac{B}{2} = VP \text{ (điều phải chứng minh).} \end{aligned}
$$

## BÀI 3. HÀM SỐ LƯỢNG GIÁC

- 1.16. a) Biểu thức $\cot 3x$ có nghĩa khi $\sin 3x \neq 0$ hay $x \neq k\frac{\pi}{3}, k \in \mathbb{Z}$. vậy tập xác định của hàm số là
$$
D = \mathbb{R} \setminus \left\{ k\frac{\pi}{3} \mid k \in \mathbb{Z} \right\}.
$$

- b) Biểu thức $\sqrt{1 - \cos 4x}$ có nghĩa với mọi $x$ vì $\cos 4x \le 1$ với mọi $x$. vậy tập xác định của hàm số là $\mathbb{R}$.
- c) Biểu thức $\frac{\cos 2x}{\sin^2 x - \cos^2 x} = \frac{\cos 2x}{-\cos 2x}$ có nghĩa khi
$$
\cos 2x \neq 0 \text{ hay } x \neq \frac{\pi}{4} + k\frac{\pi}{2}, k \in \mathbb{Z}.
$$

Vậy tập xác định của hàm số là
$$
D = \mathbb{R} \setminus \left\{ \frac{\pi}{4} + k\frac{\pi}{2} \mid k \in \mathbb{Z} \right\}.
$$

- d) Biểu thức $\sqrt{\frac{1 + \cos 2x}{1 - \sin 2x}}$ có nghĩa khi $\sin 2x \neq 1$ hay $x \neq \frac{\pi}{4} + k\pi, k \in \mathbb{Z}$.
Vậy tập xác định của hàm số là
$$
D = \mathbb{R} \setminus \left\{ \frac{\pi}{4} + k\pi \mid k \in \mathbb{Z} \right\}.
$$

- 1.17. a) Vì $0 \le |\cos x| \le 1$ nên $0 \le 3|\cos x| \le 3$, do đó $2 \le 2 + 3|\cos x| \le 5$ với mọi $x \in \mathbb{R}$.
Vậy giá trị lớn nhất của hàm số là 5, đạt được khi
$$
|\cos x| = 1 \Leftrightarrow \sin x = 0 \Leftrightarrow x = k\pi, (k \in \mathbb{Z})
$$

và giá trị nhỏ nhất của hàm số là 2, đạt được khi
---
*95*

$$
\cos x = 0 \Leftrightarrow x = \frac{\pi}{2} + k\pi (k \in \mathbb{Z}).
$$

b) Điều kiện $\sin x \ge 0$. Vì $0 \le \sqrt{\sin x} \le 1$ nên $0 \le 2\sqrt{\sin x} \le 2$, do đó $1 \le 2\sqrt{\sin x} + 1 \le 3$ với mọi $x$ thoả mãn $0 \le \sin x \le 1$.
Vậy giá trị lớn nhất của hàm số là 3, đạt được khi $\sin x = 1$ hay
$$
x = \frac{\pi}{2} + k2\pi (k \in \mathbb{Z}).
$$

Giá trị nhỏ nhất của hàm số là 1, đạt được khi $\sin x = 0$ hay $x = k\pi (k \in \mathbb{Z})$.
$$
\text{c) Ta có } y = 3\cos^2 x + 4\cos 2x = 3 \cdot \frac{1 + \cos 2x}{2} + 4\cos 2x = \frac{3}{2} + \frac{11}{2}\cos 2x.
$$

$$
\text{Vì } -1 \le \cos 2x \le 1 \text{ nên } -\frac{11}{2} \le \frac{11}{2}\cos 2x \le \frac{11}{2},
$$

$$
\text{do đó } -4 = \frac{3}{2} - \frac{11}{2} \le \frac{3}{2} + \frac{11}{2}\cos 2x \le \frac{3}{2} + \frac{11}{2} = 7 \text{ với mọi } x \in \mathbb{R}.
$$

Vậy giá trị lớn nhất của hàm số là 7, đạt được khi
$$
\cos 2x = 1 \Leftrightarrow 2x = k2\pi \Leftrightarrow x = k\pi (k \in \mathbb{Z})
$$

và giá trị nhỏ nhất của hàm số là -4, đạt được khi
$$
\cos 2x = -1 \Leftrightarrow 2x = \pi + k2\pi \Leftrightarrow x = \frac{\pi}{2} + k\pi (k \in \mathbb{Z}).
$$

$$
\text{d) Ta có } y = \sin x + \cos x = \sqrt{2} \sin \left( x + \frac{\pi}{4} \right).
$$

$$
\text{Vì } -1 \le \sin \left( x + \frac{\pi}{4} \right) \le 1 \text{ nên } -\sqrt{2} \le \sqrt{2} \sin \left( x + \frac{\pi}{4} \right) \le \sqrt{2}, \text{ với mọi } x \in \mathbb{R}.
$$

$$
\text{Vậy giá trị lớn nhất của hàm số là } \sqrt{2}, \text{ đạt được khi } \sin \left( x + \frac{\pi}{4} \right) = 1
$$

$$
\Leftrightarrow x + \frac{\pi}{4} = \frac{\pi}{2} + k2\pi \text{ hay } x = \frac{\pi}{4} + k2\pi (k \in \mathbb{Z}).
$$

$$
\text{Giá trị nhỏ nhất của hàm số là } -\sqrt{2}, \text{ đạt được khi } \sin \left( x + \frac{\pi}{4} \right) = -1
$$

$$
\Leftrightarrow x + \frac{\pi}{4} = -\frac{\pi}{2} + k2\pi \text{ hay } x = -\frac{3\pi}{4} + k2\pi (k \in \mathbb{Z}).
$$

- 1.18. a) Tập xác định của hàm số là $D = \mathbb{R} \setminus \{0\}$. Nếu kí hiệu $f(x) = \frac{\cos 2x}{x^3}$ thì với mọi $x \in D$, ta có
$$
-x \in D \text{ và } f(-x) = \frac{\cos 2(-x)}{(-x)^3} = -\frac{\cos 2x}{x^3} = -f(x).
$$

---
*96*

Vậy hàm số đã cho là hàm số lẻ.
b) Tập xác định của hàm số là $D = \mathbb{R}$. Nếu kí hiệu $f(x) = x - \sin 3x$ thì với mọi $x \in D$, ta có
$$
-x \in D \text{ và } f(-x) = (-x) - \sin 3(-x) = -x + \sin 3x = -(x - \sin 3x) = -f(x).
$$

Vậy hàm số đã cho là hàm số lẻ.
c) Tập xác định của hàm số là $\mathbb{R}$. Nếu kí hiệu $f(x) = \sqrt{1 + \cos x}$ thì với mọi $x \in D$, ta có
$$
-x \in D \text{ và } f(-x) = \sqrt{1 + \cos(-x)} = \sqrt{1 + \cos x} = f(x).
$$

Vậy hàm số đã cho là hàm số ch.
d) Tập xác định của hàm số là $\mathbb{R}$.
Nếu kí hiệu $f(x) = 1 + \cos x \sin\left(\frac{3\pi}{2} - 2x\right) = 1 - \cos x \cos 2x$ thì với mọi $x \in D$
$$
\text{ta có } -x \in D \text{ và } f(-x) = 1 - \cos(-x) \cos 2(-x) = 1 - \cos x \cos 2x = f(x).
$$

Vậy hàm số đã cho là hàm số ch.
1.19. a) Tập xác định của hàm số là $D = \mathbb{R}$. Nếu kí hiệu $f(x) = A \sin(\omega x + \varphi)$ thì với mọi $x \in D$, ta có
$$
x + \frac{2\pi}{\omega} \in D, \quad x - \frac{2\pi}{\omega} \in D \text{ và}
$$

$$
\begin{aligned} f\left(x + \frac{2\pi}{\omega}\right) &= A \sin\left(\omega\left(x + \frac{2\pi}{\omega}\right) + \varphi\right) \\ &= A \sin(\omega x + 2\pi + \varphi) = A \sin(\omega x + \varphi) = f(x). \end{aligned}
$$

Vậy hàm số đã cho là hàm số tuần hoàn. Chú ý rằng, chu kì của hàm số này là $\frac{2\pi}{\omega}$.
Tương tự, hàm số $y = A \cos(\omega x + \varphi)$ cũng tuần hoàn chu kì $\frac{2\pi}{\omega}$.
b) Nếu kí hiệu $D$ là tập xác định của hàm số $f(x) = A \tan(\omega x + \varphi)$ thì với mọi $x \in D$, ta có:
$$
x + \frac{\pi}{\omega} \in D, \quad x - \frac{\pi}{\omega} \in D \text{ và}
$$

$$
f\left(x + \frac{\pi}{\omega}\right) = A \tan\left(\omega\left(x + \frac{\pi}{\omega}\right) + \varphi\right) = A \tan(\omega x + \pi + \varphi) = A \tan(\omega x + \varphi) = f(x).
$$

---
*97*

Vậy hàm số đã cho là hàm số tuần hoàn. Chú ý rằng, chu kì của hàm số này là $\frac{\pi}{\omega}$.
Chú ý. Tương tự, hàm số $y = A \cot(\omega x + \varphi)$ cũng tuần hoàn chu kì $\frac{\pi}{\omega}$.
c) Ta có $3\sin 2x + 3\cos 2x = 3\sqrt{2}\sin\left(2x + \frac{\pi}{4}\right)$.

Theo câu a, hàm số $y = 3\sin 2x + 3\cos 2x$ tuần hoàn chu kì $\pi$.
d) Ta có
$$
\begin{aligned} & 3\sin\left(2x + \frac{\pi}{6}\right) + 3\sin\left(2x - \frac{\pi}{3}\right) \\ &= 3 \cdot 2\sin\frac{\left(2x + \frac{\pi}{6}\right) + \left(2x - \frac{\pi}{3}\right)}{2}\cos\frac{\left(2x + \frac{\pi}{6}\right) - \left(2x - \frac{\pi}{3}\right)}{2} = 3\sqrt{2}\sin\left(2x - \frac{\pi}{12}\right). \end{aligned}
$$

Vậy theo câu a, hàm số $y = 3\sin\left(2x + \frac{\pi}{6}\right) + 3\sin\left(2x - \frac{\pi}{3}\right)$ là hàm số tuần hoàn chu kì $\pi$.
1.20. a) Đẳng thức $\tan x \cot x = 1$ đúng với mọi $x$ khi $\tan x$ và $\cot x$ có nghĩa, tức là
$$
\begin{cases} \sin x \neq 0 \\ \cos x \neq 0 \end{cases} \Leftrightarrow 2\sin x \cos x \neq 0 \Leftrightarrow \sin 2x \neq 0 \Leftrightarrow 2x \neq k\pi \Leftrightarrow x \neq k\frac{\pi}{2} \ (k \in \mathbb{Z}).
$$

b) Đẳng thức $1 + \tan^2 x = \frac{1}{\cos^2 x}$ đúng với mọi $x$ khi $\cos x \neq 0$, tức là $x \neq \frac{\pi}{2} + k\pi \ (k \in \mathbb{Z})$.

c) Đẳng thức $1 + \cot^2 x = \frac{1}{\sin^2 x}$ đúng với mọi $x$ khi $\sin x \neq 0$, tức là $x \neq k\pi \ (k \in \mathbb{Z})$.

d) Đẳng thức $\tan x + \cot x = \frac{2}{\sin 2x}$ đúng với mọi $x$ khi

$$
\begin{cases} \sin x \neq 0 \\ \cos x \neq 0 \end{cases} \Leftrightarrow 2\sin x \cos x \neq 0 \Leftrightarrow \sin 2x \neq 0 \Leftrightarrow 2x \neq k\pi \Leftrightarrow x \neq k\frac{\pi}{2} \ (k \in \mathbb{Z}).
$$

1.21. a) Lấy đối xứng đồ thị hàm số $y = \cos x$ qua trục hoành ta được đồ thị hàm số $y = -\cos x$.
---
*98*

Trong hình trên, đồ thị hàm số $y = \cos x$ là đường nét đứt còn đồ thị hàm số $y = -\cos x$ là đường nét liền.
b) Ta có
$$
y = |\cos x| = \begin{cases} \cos x & \text{khi } \cos x \ge 0 \\ -\cos x & \text{khi } \cos x < 0. \end{cases}
$$

Từ đó, để vẽ đồ thị hàm số $y = |\cos x|$ đâu tiên ta vẽ đồ thị hàm số $y = \cos x$, sau đó giữ nguyên phần đồ thị hàm số $y = \cos x$ ở phía trên trục Ox và lấy đối xứng qua trục Ox phần đồ thị hàm số $y = \cos x$ ở phía dưới trục Ox. Trong hình dưới đây, đồ thị hàm số $y = |\cos x|$ là đường nét liền.
c) Để vẽ đồ thị hàm số $y = \cos x + 1$, đâu tiên ta vẽ đồ thị hàm số $y = \cos x$, sau đó dịch chuyển đồ thị này dọc theo trục Oy lên phía trên 1 đơn vị, ta được đồ thị hàm số $y = \cos x + 1$. Trong hình dưới đây, đồ thị hàm số $y = \cos x + 1$ là đường nét liền.
d) Để vẽ đồ thị hàm số $y = \cos\left(x + \frac{\pi}{2}\right)$ đâu tiên ta vẽ đồ thị hàm số $y = \cos x$, sau đó dịch chuyển đồ thị này dọc theo trục Ox sang bên trái $\frac{\pi}{2}$ đơn vị ta sẽ
---
*99*

được đồ thị hàm số $y = \cos\left(x + \frac{\pi}{2}\right)$. Trong hình vẽ dưới đây đồ thị hàm số $y = \cos\left(x + \frac{\pi}{2}\right)$ là đường nét liền.
Chú ý rằng $\cos\left(x + \frac{\pi}{2}\right) = -\sin x$ nên đồ thị hàm số $y = \cos\left(x + \frac{\pi}{2}\right)$ cũng có thể có được bằng cách lấy đối xứng đồ thị hàm số $y = \sin x$ qua trục Ox.
1.22.
a) Trên đoạn $\left[-\frac{3\pi}{2}; \frac{5\pi}{2}\right]$ đồ thị hàm số $y = \sin x$ cắt trục Ox tại bốn điểm $x = -\pi, x = 0, x = \pi$ và $x = 2\pi$. Suy ra phương trình $\sin x = 0$ có bốn nghiệm trên đoạn $\left[-\frac{3\pi}{2}; \frac{5\pi}{2}\right]$ là $x = -\pi, x = 0, x = \pi$ và $x = 2\pi$.
b) $\sin x > 0$ $x$ $y = \sin x$ 0 $\sin x > 0$ $\left[-\frac{3\pi}{2}; \frac{5\pi}{2}\right]$
$$
S = \left(-\frac{3\pi}{2}; -\pi\right) \cup (0; \pi) \cup \left(2\pi; \frac{5\pi}{2}\right).
$$

1.23. a) Hàm số $y = 25 \sin 4\pi t$ tuần hoàn với chu kì $T = \frac{2\pi}{4\pi} = \frac{1}{2}$. Suy ra chu kì dao động của con lắc lò xo (tức là khoảng thời gian để con lắc thực hiện được một dao động toàn phần) là $T = \frac{1}{2}$ giây.
---
*100*

b) Vì chu kì dao động của con lắc là $T = \frac{1}{2}$ giây nên trong 1 giây con lắc thực hiện được 2 dao động, tức là tần số dao động của con lắc là $f = \frac{1}{T} = 2$ Hz.
c) Vì phương trình dao động của con lắc là $y = 25 \sin 4\pi t$, nên biên độ dao động của nó là $A = 25$ cm. Từ đó, khoảng cách giữa điểm cao nhất và điểm thấp nhất của con lắc là $2A = 50$ cm.
1.24. a) – At the time of 8 hours of the day, we have $t = 8 - 6 = 2$. Why the length of the ball is 40√3 (m).
$$
S(2) = 40 \left| \cot \left( \frac{\pi}{12} \cdot 2 \right) \right| = 40\sqrt{3} \text{ (m).}
$$

– At the time of 12 hours of the day, we have $t = 12 - 6 = 6$. Why the length of the ball is 0 (m).
$$
S(6) = 40 \left| \cot \left( \frac{\pi}{12} \cdot 6 \right) \right| = 0 \text{ (m).}
$$

At the time of 12 hours of the day, the ground of the ball is at the same height as the ground of the house.
– At the time of 2 hours of the day, we have $t = 14 - 6 = 8$. Why the length of the ball is 0 (m).
$$
S(8) = 40 \left| \cot \left( \frac{\pi}{12} \cdot 8 \right) \right| = \frac{40\sqrt{3}}{3} \text{ (m).}
$$

– At the time of 5 hours of the day, 45 minutes of the day, we have $t = \left( 17 + \frac{3}{4} \right) - 6 = \frac{39}{4}$. Why the length of the ball is 59.86 (m).
$$
S\left(\frac{39}{4}\right) = 40 \left| \cot \left( \frac{\pi}{12} \cdot \frac{39}{4} \right) \right| \approx 59.86 \text{ (m).}
$$

b) The length of the ball of the house is 40√3 (m) when
$$
\begin{aligned} S(t) &= 40 \Leftrightarrow 40 \left| \cot \frac{\pi}{12} t \right| = 40 \Leftrightarrow \cot \frac{\pi}{12} t = \pm 1 \\ \Leftrightarrow \frac{\pi}{12} t &= \pm \frac{\pi}{4} + k\pi \Leftrightarrow t = \pm 3 + 12k \ (k \in \mathbb{Z}). \end{aligned}
$$

Because $0 \le t \le 12$ because $t = 3$ or $t = 9$, which is at the time of 9 hours of the day or 3 hours of the day.
c) When the time interval is 6 hours of the day, $t \to 12$, because $\frac{\pi}{12}t \to \pi$, so $\cot \frac{\pi}{12}t \to -\infty$. Thus, the ball of the house will come to rest.
---
*101*

BÀI 4.
PHƯƠNG TRÌNH LƯỢNG GIÁC CƠ BẢN
1.25. a) Ta có
$$
\begin{aligned} 2\sin\left(\frac{x}{3} + 15^{\circ}\right) + \sqrt{2} = 0 &\Leftrightarrow \sin\left(\frac{x}{3} + 15^{\circ}\right) = -\frac{\sqrt{2}}{2} \Leftrightarrow \\ &\Leftrightarrow \begin{cases} \frac{x}{3} + 15^{\circ} = -45^{\circ} + k360^{\circ} \\ \frac{x}{3} + 15^{\circ} = 225^{\circ} + k360^{\circ} \end{cases} \\ &\Leftrightarrow \begin{cases} x = -180^{\circ} + k1080^{\circ} \\ x = 630^{\circ} + k1080^{\circ} \end{cases} \quad (k \in \mathbb{Z}). \end{aligned}
$$

$$
\text{b) Ta có } \cos\left(2x + \frac{\pi}{5}\right) = -1 \Leftrightarrow 2x + \frac{\pi}{5} = \pi + k2\pi \Leftrightarrow x = \frac{2\pi}{5} + k\pi \quad (k \in \mathbb{Z}).
$$

$$
\begin{aligned} \text{c) Ta có } 3 \tan 2x + \sqrt{3} = 0 &\Leftrightarrow \tan 2x = -\frac{\sqrt{3}}{3} \Leftrightarrow \tan 2x = \tan\left(-\frac{\pi}{6}\right) \\ &\Leftrightarrow 2x = -\frac{\pi}{6} + k\pi \Leftrightarrow x = -\frac{\pi}{12} + k\frac{\pi}{2} \quad (k \in \mathbb{Z}). \end{aligned}
$$

$$
\begin{aligned} \text{d) Ta có } \cot(2x - 3) = \cot 15^{\circ} &\Leftrightarrow \cot(2x - 3) = \cot\frac{\pi}{12} \Leftrightarrow 2x - 3 = \frac{\pi}{12} + k\pi \Leftrightarrow x = \frac{3}{2} + \frac{\pi}{24} + k\frac{\pi}{2} \quad (k \in \mathbb{Z}). \end{aligned}
$$

1.26. a) Ta có
$$
\begin{aligned} \sin(2x + 15^{\circ}) + \cos(2x - 15^{\circ}) = 0 &\Leftrightarrow \sin(2x + 15^{\circ}) = -\cos(2x - 15^{\circ}) \\ &\Leftrightarrow \sin(2x + 15^{\circ}) = \sin[-90^{\circ} + (2x - 15^{\circ})]. \end{aligned}
$$

$$
\begin{aligned} \text{Vậy phương trình đã cho tương đương với } \sin(2x + 15^{\circ}) = \sin(2x - 105^{\circ}) & \\ \Leftrightarrow \begin{cases} 2x + 15^{\circ} = 2x - 105^{\circ} + k360^{\circ} \\ 2x + 15^{\circ} = 180^{\circ} - (2x - 105^{\circ}) + k360^{\circ} \end{cases} &\Leftrightarrow \begin{cases} 120^{\circ} = k360^{\circ} \\ x = 67,5^{\circ} + k90^{\circ} \end{cases} \quad (k \in \mathbb{Z}). \end{aligned}
$$

$$
\text{Không xảy ra trường hợp } 120^{\circ} = k360^{\circ}.
$$

$$
\text{Vậy phương trình đã cho có nghiệm } x = 67,5^{\circ} + k90^{\circ} \quad (k \in \mathbb{Z}).
$$

$$
\text{b) Ta có } \cos\left(2x + \frac{\pi}{5}\right) + \cos\left(3x - \frac{\pi}{6}\right) = 0 \Leftrightarrow \cos\left(2x + \frac{\pi}{5}\right) = \cos\left[\pi - \left(3x - \frac{\pi}{6}\right)\right].
$$

---
*102*

Vậy phương trình đã cho tương đương với
$$
\cos\left(2x + \frac{\pi}{5}\right) = \cos\left(\frac{7\pi}{6} - 3x\right)
$$

$$
\Leftrightarrow \begin{cases} 2x + \frac{\pi}{5} = \frac{7\pi}{6} - 3x + k2\pi \\ 2x + \frac{\pi}{5} = -\left(\frac{7\pi}{6} - 3x\right) + k2\pi \end{cases} \Leftrightarrow \begin{cases} x = \frac{29\pi}{150} + k\frac{2\pi}{5} \\ x = \frac{41\pi}{30} - k2\pi \end{cases} (k \in \mathbb{Z}).
$$

$$
\text{c) Ta có } \tan x + \cot x = 0 \Leftrightarrow \tan x = \tan\left(x - \frac{\pi}{2}\right)
$$

$$
\Leftrightarrow x = x - \frac{\pi}{2} + k\pi \Leftrightarrow -\frac{\pi}{2} + k\pi = 0 (k \in \mathbb{Z}). \text{ Vô lí.}
$$

Vậy phương trình đã cho vô nghiệm.
$$
\text{d) Điều kiện } \cos x \neq 0. \text{ Ta có } \sin x + \tan x = 0 \Leftrightarrow \sin x \left(1 + \frac{1}{\cos x}\right) = 0
$$

$$
\Leftrightarrow \begin{cases} \sin x = 0 \\ \cos x = -1 \end{cases} \Leftrightarrow \sin x = 0 \Leftrightarrow x = k\pi (k \in \mathbb{Z}).
$$

Vì $x = k\pi$ thoả mãn điều kiện $\cos x \neq 0$ nên nghiệm của phương trình đã cho là $x = k\pi (k \in \mathbb{Z})$.
$$
\text{1.27. a) Ta có } (2 + \cos x)(3 \cos 2x - 1) = 0 \Leftrightarrow \begin{cases} 2 + \cos x = 0 \\ 3 \cos 2x - 1 = 0 \end{cases}.
$$

- Phương trình $2 + \cos x = 0$ vô nghiệm.
- Gọi $\alpha$ là góc thoả mãn $\cos \alpha = \frac{1}{3}$. Vậy
$$
3 \cos 2x - 1 = 0 \Leftrightarrow \cos 2x = \cos \alpha \Leftrightarrow 2x = \pm \alpha + k2\pi \Leftrightarrow x = \pm \frac{\alpha}{2} + k\pi (k \in \mathbb{Z}).
$$

$$
\text{b) Ta có } 2 \sin 2x - \sin 4x = 0 \Leftrightarrow 2 \sin 2x - 2 \sin 2x \cos 2x = 0
$$

$$
\Leftrightarrow 2 \sin 2x (1 - \cos 2x) = 0 \Leftrightarrow \begin{cases} \sin 2x = 0 \\ \cos 2x = 1 \end{cases}.
$$

Vì $\cos 2x = 1$ kéo theo $\sin 2x = 0$, nên phương trình tương đương với
$$
\sin 2x = 0 \Leftrightarrow 2x = k\pi \Leftrightarrow x = k\frac{\pi}{2} (k \in \mathbb{Z}).
$$

$$
\text{c) Ta có } \cos^6 x - \sin^6 x = 0 \Leftrightarrow (\cos^2 x)^3 = (\sin^2 x)^3 \Leftrightarrow \cos^2 x = \sin^2 x
$$

$$
\Leftrightarrow \cos^2 x - \sin^2 x = 0 \Leftrightarrow \cos 2x = 0.
$$

---
*103*

Từ đó ta được $2x = \frac{\pi}{2} + k\pi$ hay $x = \frac{\pi}{4} + k\frac{\pi}{2}$ ($k \in \mathbb{Z}$).
d) Điều kiện $\sin x \neq 0$ và $\cos 2x \neq 0$.
Ta có $\tan 2x \cot x = 1 \Leftrightarrow \tan 2x = \tan x \Leftrightarrow 2x = x + k\pi \Leftrightarrow x = k\pi$.
Ta thấy $x = k\pi$ không thoả mãn điều kiện $\sin x \neq 0$. vậy phương trình đã cho vô nghiệm.
- 1.28. a) Giá trị tương ứng của hai hàm số $y = \cos\left(2x - \frac{\pi}{3}\right)$ và $y = \cos\left(x - \frac{\pi}{4}\right)$ bằng nhau nếu
$$
\cos\left(2x - \frac{\pi}{3}\right) = \cos\left(x - \frac{\pi}{4}\right)
$$

$$
\Leftrightarrow \begin{cases} 2x - \frac{\pi}{3} = x - \frac{\pi}{4} + k2\pi \\ 2x - \frac{\pi}{3} = -\left(x - \frac{\pi}{4}\right) + k2\pi \end{cases} \Leftrightarrow \begin{cases} x = \frac{\pi}{12} + k2\pi \\ x = \frac{7\pi}{36} + k\frac{2\pi}{3} \end{cases} \quad (k \in \mathbb{Z}).
$$

- b) Giá trị tương ứng của hai hàm số $y = \sin\left(3x - \frac{\pi}{4}\right)$ và $y = \sin\left(x - \frac{\pi}{6}\right)$ bằng nhau nếu
$$
\sin\left(3x - \frac{\pi}{4}\right) = \sin\left(x - \frac{\pi}{6}\right)
$$

$$
\Leftrightarrow \begin{cases} 3x - \frac{\pi}{4} = x - \frac{\pi}{6} + k2\pi \\ 3x - \frac{\pi}{4} = \pi - \left(x - \frac{\pi}{6}\right) + k2\pi \end{cases} \Leftrightarrow \begin{cases} x = \frac{\pi}{24} + k\pi \\ x = \frac{17\pi}{48} + k\frac{\pi}{2} \end{cases} \quad (k \in \mathbb{Z}).
$$

- 1.29. a) Vì $-1 \le \sin 2\pi\left(x - \frac{1}{4}\right) \le 1$ nên $-2,5 \le 2,5 \sin 2\pi\left(x - \frac{1}{4}\right) \le 2,5$ và do đó ta có
$$
-0,5 = 2 - 2,5 \le 2 + 2,5 \sin 2\pi\left(x - \frac{1}{4}\right) \le 2 + 2,5 = 4,5 \quad \forall x \in \mathbb{R}.
$$

Suy ra, gầu ở vị trí cao nhất khi
$$
\sin 2\pi\left(x - \frac{1}{4}\right) = 1 \Leftrightarrow 2\pi\left(x - \frac{1}{4}\right) = \frac{\pi}{2} + k2\pi \Leftrightarrow x = \frac{1}{2} + k \quad (k \in \mathbb{Z}).
$$

Vậy gầu ở vị trí cao nhất tại các thời điểm $\frac{1}{2}, \frac{3}{2}, \frac{5}{2}, \dots$ phút.
Tương tự, gầu ở vị trí thấp nhất khi
---
*104*

$$
\sin 2\pi \left(x - \frac{1}{4}\right) = -1 \Leftrightarrow 2\pi \left(x - \frac{1}{4}\right) = -\frac{\pi}{2} + k2\pi \Leftrightarrow x = k \ (k \in \mathbb{Z}).
$$

Vậy gầu ở vị trí thấp nhất tại các thời điểm 0, 1, 2, 3, ... phút.
$$
\text{b) Gầu cách mặt nước 2 m khi } 2 + 2,5 \sin 2\pi \left(x - \frac{1}{4}\right) = 2
$$

$$
\Leftrightarrow \sin 2\pi \left(x - \frac{1}{4}\right) = 0 \Leftrightarrow 2\pi \left(x - \frac{1}{4}\right) = k\pi \Leftrightarrow x = \frac{1}{4} + \frac{k}{2} \ (k \in \mathbb{Z}).
$$

Vậy chiếc gầu cách mặt nước 2 m lần đâu tiên tại thời điểm $x = \frac{1}{4}$ phút.
1.30. Vì $-1 \le \sin\left(\frac{2\pi}{365}(t-80)\right) \le 1$ nên $-2,83 \le 2,83 \sin\left(\frac{2\pi}{365}(t-80)\right) \le 2,83$, do đó
$$
9,17 = 12 - 2,83 \le 12 + 2,83 \sin\left(\frac{2\pi}{365}(t-80)\right) \le 12 + 2,83 = 14,83 \quad \forall t \in \mathbb{R}.
$$

a) Ngày thành phố A có ít giờ ánh sáng mặt trời nhất ứng với
$$
\sin\left[\frac{2\pi}{365}(t-80)\right] = -1 \Leftrightarrow \frac{2\pi}{365}(t-80) = -\frac{\pi}{2} + k2\pi \Leftrightarrow t = -\frac{45}{4} + 365k \ (k \in \mathbb{Z}).
$$

Vì $0 < t \le 365$ nên $k = 1$, suy ra $t = -\frac{45}{4} + 365 = 353,75$. Như vậy, vào ngày thứ 353 của năm, tức là khoảng ngày 20 tháng 12 thì thành phố A sẽ có ít giờ ánh sáng mặt trời nhất.
b) Ngày thành phố A có nhiều giờ ánh sáng mặt trời nhất ứng với
$$
\sin\left[\frac{2\pi}{365}(t-80)\right] = 1 \Leftrightarrow \frac{2\pi}{365}(t-80) = \frac{\pi}{2} + k2\pi \Leftrightarrow t = 171,25 + 365k \ (k \in \mathbb{Z}).
$$

Vì $0 < t \le 365$ nên $k = 0$, suy ra $t = 171,25$. Như vậy, vào ngày thứ 171 của năm, tức là khoảng ngày 20 tháng 6 thì thành phố A sẽ có nhiều giờ ánh sáng mặt trời nhất.
c) Thành phố A có khoảng 10 giờ ánh sáng mặt trời trong ngày nếu
$$
\begin{aligned} 12 + 2,83 \sin\left[\frac{2\pi}{365}(t-80)\right] &= 10 \Leftrightarrow \sin\left[\frac{2\pi}{365}(t-80)\right] = -\frac{200}{283} \\ &\Leftrightarrow \begin{cases} \frac{2\pi}{365}(t-80) \approx -0,78 + k2\pi \\ \frac{2\pi}{365}(t-80) \approx 3,93 + k2\pi. \end{cases} \end{aligned}
$$

---
*105*

Từ đó ta được $\begin{cases} t \approx 34,69 + 365k \\ t \approx 308,30 + 365k \end{cases} (k \in \mathbb{Z})$. Vì $0 < t \le 365$ nên $k = 0$ suy ra $t \approx 34,69$ hoặc $t \approx 308,30$. Như vậy, vào khoảng ngày thứ 34 của năm, tức là ngày 3 tháng 2 và ngày thứ 308 của năm, tức là ngày 4 tháng 11 thành phố A sẽ có 10 giờ ánh sáng mặt trời.
## BÀI TẬP CUỐI CHƯƠNG I

## A. TRẮC NGHIỆM

1.31. C
1.32. A
1.33. C
1.34. D
1.35. D
1.36. C
1.37. D
1.38. C
1.39. B
1.40. D
1.41. D
1.42. D
1.43. C
1.44. A
1.45. C
1.46. C
1.47. A
1.48. C
1.49. B
1.50. A
## B. TỰ LUẬN

- 1.51. a) Ta có $\frac{23\pi}{4} = 6\pi - \frac{\pi}{4}$. Góc $\frac{23\pi}{4}$ được biểu diễn bởi điểm $M\left(\frac{\sqrt{2}}{2}; -\frac{\sqrt{2}}{2}\right)$ trên đường tròn lượng giác (hình dưới).
Vậy $\sin \frac{23\pi}{4} = -\frac{\sqrt{2}}{2}$; $\cos \frac{23\pi}{4} = \frac{\sqrt{2}}{2}$ và $\tan \frac{23\pi}{4} = \cot \frac{23\pi}{4} = -1$.
- b) Ta có $\frac{31\pi}{6} = \frac{7\pi}{6} + 4\pi$. Góc $\frac{31\pi}{6}$ được biểu diễn bởi điểm $M\left(-\frac{\sqrt{3}}{2}; -\frac{1}{2}\right)$ trên đường tròn lượng giác (hình trang bên).
---
*106*

Vậy $\sin \frac{31\pi}{6} = -\frac{1}{2}$; $\cos \frac{31\pi}{6} = -\frac{\sqrt{3}}{2}$; $\tan \frac{31\pi}{6} = \frac{1}{\sqrt{3}}$ và $\cot \frac{31\pi}{6} = \sqrt{3}$.
c) Ta có $-1\,380^\circ = -4 \cdot 360^\circ + 60^\circ$. Góc $-1\,380^\circ$ được biểu diễn bởi điểm $M\left(\frac{1}{2}; \frac{\sqrt{3}}{2}\right)$ trên đường tròn lượng giác (hình dưới).
Vậy $\sin(-1\,380^\circ) = \frac{\sqrt{3}}{2}$; $\cos(-1\,380^\circ) = \frac{1}{2}$;
$\tan(-1\,380^\circ) = \sqrt{3}$ và $\cot(-1\,380^\circ) = \frac{1}{\sqrt{3}}$.
- 1.52. a) Trong 15 phút thì mũi kim phút vạch nên một cung tròn có độ dài bằng $\frac{1}{4}$ độ dài đường tròn, do đó độ dài của cung này bằng
---
*107*

$$
\frac{1}{4} \cdot 2\pi \cdot R = \frac{1}{4} \cdot 2\pi \cdot 1,75 = \frac{7}{8}\pi \approx 2,75 \text{ (m).}
$$

b) Trong 15 phút thì mũi kim giờ vạch nên một cung tròn có độ dài bằng $\frac{1}{4} \cdot \frac{1}{12}$ đường tròn, do đó độ dài của cung này bằng
$$
\frac{1}{4} \cdot \frac{1}{12} \cdot 2\pi \cdot R = \frac{1}{4} \cdot \frac{1}{12} \cdot 2\pi \cdot 1,26 = \frac{21}{400}\pi \approx 0,16 \text{ (m).}
$$

- 1.53. Góc ở tâm chắn cung kinh tuyến nối huyện Quản Bạ tỉnh Hà Giang và huyện Cái Nước tỉnh Cà Mau có số đo bằng $23^{\circ} - 9^{\circ} = 14^{\circ}$. Vậy độ dài cung kinh tuyến đó bằng $\frac{6378 \cdot 14 \cdot \pi}{180} \approx 1558$ (km).
- 1.54. Ta có $\cos 2\alpha = 2\cos^2 \alpha - 1 = 2 \cdot \frac{9}{16} - 1 = \frac{1}{8}$.
Ta có $\sin^2 \alpha = 1 - \cos^2 \alpha = 1 - \left(\frac{3}{4}\right)^2 = \frac{7}{16}$. Lại do $\sin \alpha > 0$ nên $\sin \alpha = \frac{\sqrt{7}}{4}$.
Suy ra
$$
\sin 2\alpha = 2 \sin \alpha \cos \alpha = 2 \cdot \frac{\sqrt{7}}{4} \cdot \frac{3}{4} = \frac{3\sqrt{7}}{8}.
$$

$$
\text{Ta có } \cos 2\beta = 1 - 2\sin^2 \beta = 1 - 2 \cdot \frac{9}{25} = \frac{7}{25}.
$$

$$
\text{Ta có } \cos^2 \beta = 1 - \sin^2 \beta = 1 - \left(\frac{3}{5}\right)^2 = \frac{16}{25}.
$$

Lại do $\beta \in \left(\frac{9\pi}{2}; 5\pi\right)$ nên $\cos \beta < 0$, do đó $\cos \beta = -\frac{4}{5}$. Suy ra
$$
\sin 2\beta = 2 \sin \beta \cos \beta = 2 \cdot \frac{3}{5} \cdot \left(-\frac{4}{5}\right) = -\frac{24}{25}.
$$

Ta có
$$
\cos(\alpha + \beta) = \cos \alpha \cos \beta - \sin \alpha \sin \beta = \frac{3}{4} \cdot \left(-\frac{4}{5}\right) - \frac{\sqrt{7}}{4} \cdot \frac{3}{5} = \frac{-12 - 3\sqrt{7}}{20}.
$$

$$
\sin(\alpha - \beta) = \sin \alpha \cos \beta - \cos \alpha \sin \beta = \frac{\sqrt{7}}{4} \cdot \left(-\frac{4}{5}\right) - \frac{3}{4} \cdot \frac{3}{5} = \frac{-9 - 4\sqrt{7}}{20}.
$$

- 1.55. a) Ta có
$$
\frac{\sin(45^{\circ} + \alpha) - \cos(45^{\circ} + \alpha)}{\sin(45^{\circ} + \alpha) + \cos(45^{\circ} + \alpha)}
$$

---
*108*

$$
\begin{aligned} &= \frac{(\sin 45^\circ \cos \alpha + \cos 45^\circ \sin \alpha) - (\cos 45^\circ \cos \alpha - \sin 45^\circ \sin \alpha)}{(\sin 45^\circ \cos \alpha + \cos 45^\circ \sin \alpha) + (\cos 45^\circ \cos \alpha - \sin 45^\circ \sin \alpha)} \\ &= \frac{\left(\frac{\sqrt{2}}{2}\cos \alpha + \frac{\sqrt{2}}{2}\sin \alpha\right) - \left(\frac{\sqrt{2}}{2}\cos \alpha - \frac{\sqrt{2}}{2}\sin \alpha\right)}{\left(\frac{\sqrt{2}}{2}\cos \alpha + \frac{\sqrt{2}}{2}\sin \alpha\right) + \left(\frac{\sqrt{2}}{2}\cos \alpha - \frac{\sqrt{2}}{2}\sin \alpha\right)} = \frac{\sqrt{2} \sin \alpha}{\sqrt{2} \cos \alpha} = \tan \alpha. \end{aligned}
$$

b) Ta có
$$
\frac{\sin 2\alpha + \sin \alpha}{1 + \cos 2\alpha + \cos \alpha} = \frac{2 \sin \alpha \cos \alpha + \sin \alpha}{2 \cos^2 \alpha + \cos \alpha} = \frac{\sin \alpha (2 \cos \alpha + 1)}{\cos \alpha (2 \cos \alpha + 1)} = \tan \alpha.
$$

c) Ta có
$$
\begin{aligned} & \frac{1 + \cos \alpha - \sin \alpha}{1 - \cos \alpha - \sin \alpha} \\ &= \frac{2 \cos^2 \frac{\alpha}{2} - 2 \sin \frac{\alpha}{2} \cos \frac{\alpha}{2}}{2 \sin^2 \frac{\alpha}{2} - 2 \sin \frac{\alpha}{2} \cos \frac{\alpha}{2}} = \frac{2 \cos \frac{\alpha}{2} \left( \cos \frac{\alpha}{2} - \sin \frac{\alpha}{2} \right)}{2 \sin \frac{\alpha}{2} \left( \sin \frac{\alpha}{2} - \cos \frac{\alpha}{2} \right)} = -\cot \frac{\alpha}{2}. \end{aligned}
$$

d) Ta có
$$
\begin{aligned} & \frac{\sin \alpha + \sin 3\alpha + \sin 5\alpha}{\cos \alpha + \cos 3\alpha + \cos 5\alpha} \\ &= \frac{2 \sin 3\alpha \cos 2\alpha + \sin 3\alpha}{2 \cos 3\alpha \cos 2\alpha + \cos 3\alpha} = \frac{\sin 3\alpha (2 \cos 2\alpha + 1)}{\cos 3\alpha (2 \cos 2\alpha + 1)} = \tan 3\alpha. \end{aligned}
$$

1.56. a) *Cách 1. Ta có*
$$
\begin{aligned} A &= \sin\left(\frac{\pi}{4} + x\right) - \cos\left(\frac{\pi}{4} - x\right) \\ &= \left(\sin\frac{\pi}{4}\cos x + \cos\frac{\pi}{4}\sin x\right) - \left(\cos\frac{\pi}{4}\cos x + \sin\frac{\pi}{4}\sin x\right) \\ &= \left(\frac{\sqrt{2}}{2}\cos x + \frac{\sqrt{2}}{2}\sin x\right) - \left(\frac{\sqrt{2}}{2}\cos x + \frac{\sqrt{2}}{2}\sin x\right) = 0, \forall x. \end{aligned}
$$

*Cách 2. Ta có*
$$
\begin{aligned} A &= \sin\left(\frac{\pi}{4} + x\right) - \cos\left(\frac{\pi}{4} - x\right) \\ &= \sin\left(\frac{\pi}{4} + x\right) - \sin\left[\frac{\pi}{2} - \left(\frac{\pi}{4} - x\right)\right] = \sin\left(\frac{\pi}{4} + x\right) - \sin\left(\frac{\pi}{4} + x\right) = 0, \forall x. \end{aligned}
$$

---
*109*

b) Ta có
$$
\begin{aligned} B &= \cos\left(\frac{\pi}{6} - x\right) - \sin\left(\frac{\pi}{3} + x\right) \\ &= \cos\left(\frac{\pi}{6} - x\right) - \cos\left[\frac{\pi}{2} - \left(\frac{\pi}{3} + x\right)\right] = \cos\left(\frac{\pi}{6} - x\right) - \cos\left(\frac{\pi}{6} - x\right) = 0 \quad \forall x. \end{aligned}
$$

$$
\begin{aligned} \text{c) Ta có } C &= \sin^2 x + \cos\left(\frac{\pi}{3} - x\right)\cos\left(\frac{\pi}{3} + x\right) = \sin^2 x + \frac{1}{2}\left(\cos\frac{2\pi}{3} + \cos(-2x)\right) \\ &= \sin^2 x + \frac{1}{2}\left(-\frac{1}{2} + \cos 2x\right) = \sin^2 x + \frac{1}{2}\left(-\frac{1}{2} + \left(1 - 2\sin^2 x\right)\right) = \frac{1}{4} \quad \forall x. \end{aligned}
$$

$$
\begin{aligned} \text{d) Ta có } D &= \frac{1 - \cos 2x + \sin 2x}{1 + \cos 2x + \sin 2x} \cdot \cot x = \frac{2 \sin^2 x + 2 \sin x \cos x}{2 \cos^2 x + 2 \sin x \cos x} \cdot \cot x \\ &= \frac{2 \sin x (\sin x + \cos x)}{2 \cos x (\sin x + \cos x)} \cdot \cot x = \tan x \cdot \cot x = 1 \quad \forall x. \end{aligned}
$$

$$
\begin{aligned} \text{1.57. a) Ta có } f(t) &= f_1(t) + f_2(t) \\ &= C \sin \omega t + C \sin(\omega t + \alpha) = C \sin \omega t + C(\sin \omega t \cos \alpha + \cos \omega t \sin \alpha). \end{aligned}
$$

$$
\begin{aligned} \text{Vậy } f(t) &= C(1 + \cos \alpha)\sin \omega t + C \sin \alpha \cos \omega t = A \sin \omega t + B \cos \omega t \\ \text{với } A &= C(1 + \cos \alpha), B = C \sin \alpha. \end{aligned}
$$

b) Khi $C = 10$ và $\alpha = \frac{\pi}{3}$, ta có
$$
f(t) = 10 \sin \omega t + 10 \sin \left( \omega t + \frac{\pi}{3} \right) = 10 \cdot 2 \sin \left( \omega t + \frac{\pi}{6} \right) \cos \frac{\pi}{6} = 10\sqrt{3} \sin \left( \omega t + \frac{\pi}{6} \right).
$$

Vậy biên độ và pha ban đâu của sóng âm kết hợp lần lượt là $k = 10\sqrt{3}$ và $\varphi = \frac{\pi}{6}$.
$$
\begin{aligned} \text{1.58. a) Biểu thức } \cos\frac{2x}{x-1} &\text{ có nghĩa khi } x \neq 1. \text{ Vậy tập xác định của hàm số là} \\ D &= \mathbb{R} \setminus \{1\}. \end{aligned}
$$

$$
\begin{aligned} \text{b) Biểu thức } \frac{1}{\cos x - \cos 3x} &\text{ có nghĩa khi} \\ \cos x \neq \cos 3x &\Leftrightarrow 3x \neq \pm x + k2\pi \Leftrightarrow x \neq k\frac{\pi}{2}, (k \in \mathbb{Z}). \end{aligned}
$$

$$
\text{Vậy tập xác định của hàm số là } D = \mathbb{R} \setminus \left\{ k\frac{\pi}{2} \mid k \in \mathbb{Z} \right\}.
$$

---
*110*

c) Biểu thức $\frac{1}{\cos x + \sin 2x}$ có nghĩa khi
$$
\cos x + \sin 2x \neq 0 \Leftrightarrow \cos x \neq \cos\left(2x + \frac{\pi}{2}\right)
$$

$$
\Leftrightarrow \begin{cases} 2x + \frac{\pi}{2} \neq x + k2\pi \\ 2x + \frac{\pi}{2} \neq -x + k2\pi \end{cases} \Leftrightarrow \begin{cases} x \neq -\frac{\pi}{2} + k2\pi \\ x \neq -\frac{\pi}{6} + k\frac{2\pi}{3} \end{cases} (k \in \mathbb{Z}).
$$

Vậy tập xác định của hàm số là
$$
D = \mathbb{R} \setminus \left\{ -\frac{\pi}{2} + k2\pi, -\frac{\pi}{6} + k\frac{2\pi}{3} \mid k \in \mathbb{Z} \right\}.
$$

d) Biểu thức $\tan x + \cot x$ có nghĩa khi
$$
\begin{cases} \sin x \neq 0 \\ \cos x \neq 0 \end{cases} \Leftrightarrow 2\sin x \cos x \neq 0 \Leftrightarrow \sin 2x \neq 0 \Leftrightarrow 2x \neq k\pi \Leftrightarrow x \neq k\frac{\pi}{2} \ (k \in \mathbb{Z}).
$$

Vậy tập xác định của hàm số là
$$
D = \mathbb{R} \setminus \left\{ k\frac{\pi}{2} \mid k \in \mathbb{Z} \right\}.
$$

$$
1.59. \text{ a) Ta có } y = \sin x - \cos x = \sqrt{2} \sin\left(x - \frac{\pi}{4}\right).
$$

$$
\text{Vì } -1 \le \sin\left(x - \frac{\pi}{4}\right) \le 1 \text{ nên } -\sqrt{2} \le \sqrt{2} \sin\left(x - \frac{\pi}{4}\right) \le \sqrt{2}, \text{ với mọi } x \in \mathbb{R}.
$$

$$
\text{Vậy giá trị lớn nhất của hàm số là } \sqrt{2}, \text{ đạt được khi } \sin\left(x - \frac{\pi}{4}\right) = 1
$$

$$
\Leftrightarrow x - \frac{\pi}{4} = \frac{\pi}{2} + k2\pi \text{ hay } x = \frac{3\pi}{4} + k2\pi \ (k \in \mathbb{Z}).
$$

$$
\text{Giá trị nhỏ nhất của hàm số là } -\sqrt{2}, \text{ đạt được khi } \sin\left(x - \frac{\pi}{4}\right) = -1
$$

$$
\Leftrightarrow x - \frac{\pi}{4} = -\frac{\pi}{2} + k2\pi \text{ hay } x = -\frac{\pi}{4} + k2\pi \ (k \in \mathbb{Z}).
$$

$$
\text{b) Ta có } y = \sin x + \sin\left(\frac{\pi}{3} - x\right) = 2\sin\frac{\pi}{6}\cos\left(x - \frac{\pi}{6}\right) = \cos\left(x - \frac{\pi}{6}\right). \text{ Vậy giá trị lớn nhất của hàm số là 1, đạt được khi } \cos\left(x - \frac{\pi}{6}\right) = 1 \Leftrightarrow x - \frac{\pi}{6} = k2\pi \text{ hay}
$$

---
*111*

$x = \frac{\pi}{6} + k2\pi, (k \in \mathbb{Z})$ và giá trị nhỏ nhất của hàm số là $-1$, đạt được khi $\cos\left(x - \frac{\pi}{6}\right) = -1 \Leftrightarrow x - \frac{\pi}{6} = \pi + k2\pi$ hay $x = \frac{7\pi}{6} + k2\pi (k \in \mathbb{Z})$.
c) Ta có $y = \sin^4 x + \cos^4 x$ $= (\sin^2 x + \cos^2 x)^2 - 2\sin^2 x \cos^2 x = 1 - \frac{1}{2}\sin^2 2x = \frac{3}{4} + \frac{1}{4}\cos 4x$.
Vì $-1 \le \cos 4x \le 1$ nên $\frac{1}{2} = \frac{3}{4} - \frac{1}{4} \le \frac{3}{4} + \frac{1}{4}\cos 4x \le \frac{3}{4} + \frac{1}{4} = 1$, với mọi $x \in \mathbb{R}$.
Vậy giá trị lớn nhất của hàm số là $1$, đạt được khi $\cos 4x = 1$
$$
\Leftrightarrow 4x = k2\pi \Leftrightarrow x = k\frac{\pi}{2} (k \in \mathbb{Z}).
$$

Giá trị nhỏ nhất của hàm số là $\frac{1}{2}$, đạt được khi $\cos 4x = -1$
$$
\Leftrightarrow 4x = \pi + k2\pi \Leftrightarrow x = \frac{\pi}{4} + k\frac{\pi}{2} (k \in \mathbb{Z}).
$$

d) Ta có $y = \cos 2x + 2\cos x - 1 = 2\cos^2 x + 2\cos x - 2 = 2t^2 + 2t - 2$ với $t = \cos x \in [-1;1]$.
Xét hàm số $y = 2t^2 + 2t - 2$ trên đoạn $[-1;1]$. Hàm số này có đồ thị như trong hình vẽ dưới đây.
Từ đồ thị ta dễ dàng suy ra giá trị lớn nhất của hàm số là $2$, đạt được khi $\cos x = 1 \Leftrightarrow x = k2\pi (k \in \mathbb{Z})$ và giá trị nhỏ nhất của hàm số là $-\frac{5}{2}$, đạt được khi $\cos x = -\frac{1}{2} \Leftrightarrow x = \pm\frac{2\pi}{3} + k2\pi (k \in \mathbb{Z})$.
---
*112*

1.60. a) Tập xác định của hàm số là $D = \mathbb{R} \setminus \{k\pi | k \in \mathbb{Z}\}$.
Nếu kí hiệu $f(x) = \sin^3 x - \cot x$ thì với mọi $x \in D$ ta có: $-x \in D$ và
$$
f(-x) = \sin^3(-x) - \cot(-x) = -\sin^3 x + \cot x = -(\sin^3 x - \cot x) = -f(x).
$$

Vậy hàm số đã cho là hàm số lẻ.
b) Tập xác định của hàm số là $D = \mathbb{R} \setminus \{\frac{\pi}{2} + k\pi | k \in \mathbb{Z}\}$.
Nếu kí hiệu $f(x) = \frac{\cos x + \tan^2 x}{\cos x}$ thì với mọi $x \in D$ ta có: $-x \in D$ và
$$
f(-x) = \frac{\cos(-x) + \tan^2(-x)}{\cos(-x)} = \frac{\cos x + \tan^2 x}{\cos x} = f(x).
$$

Vậy hàm số đã cho là hàm số chData.
c) Nếu kí hiệu $f(x) = \sin 2x + \cos x$ thì ta có
$$
f(-1) = \sin 2(-1) + \cos(-1) = -\sin 2 + \cos 1 \neq \pm f(1).
$$

Vậy hàm số đã cho là hàm số không chData cũng không lẻ.
d) Ta có
$$
\begin{aligned} y &= 2\cos\left(\frac{3\pi}{4} + x\right)\sin\left(\frac{\pi}{4} - x\right) \\ &= \sin\left[\left(\frac{\pi}{4} - x\right) + \left(\frac{3\pi}{4} + x\right)\right] + \sin\left[\left(\frac{\pi}{4} - x\right) - \left(\frac{3\pi}{4} + x\right)\right] \\ &= \sin\pi - \sin\left(\frac{\pi}{2} + 2x\right) = -\cos 2x \end{aligned}
$$

là hàm số chData.
1.61. a) Hàm số $y = \sin\frac{x}{2}$ tuần hoàn với chu kì $T_1 = 4\pi$, hàm số $y = \cos 3x$ tuần hoàn với chu kì $T_2 = \frac{2\pi}{3}$. Ta có $4\pi = 6 \times \frac{2\pi}{3}$. Ta chỉ ra rằng hàm số $f(x) = \sin\frac{x}{2} + \cos 3x$ tuần hoàn như sau:
$$
\begin{aligned} f(x + 4\pi) &= \sin\frac{x + 4\pi}{2} + \cos 3(x + 4\pi) \\ &= \sin\left(\frac{x}{2} + 2\pi\right) + \cos(3x + 12\pi) = \sin\frac{x}{2} + \cos 3x = f(x) \quad \forall x \in \mathbb{R}. \end{aligned}
$$

Chú ý rằng, chu kì của hàm số này là $T = 4\pi$.
---
*113*

b) Hàm số $y = \cos 5x$ tuần hoàn với chu kì $T_1 = \frac{2\pi}{5}$, hàm số $y = \tan \frac{x}{3}$ tuần hoàn với chu kì $T_2 = 3\pi$.
Ta có $6\pi = 2 \times 3\pi = 15 \times \frac{2\pi}{5}$. Ta có thể chỉ ra hàm số $f(x) = \cos 5x + \tan \frac{x}{3}$ tuần hoàn như sau
$$
\begin{aligned} f(x + 6\pi) &= \cos 5(x + 6\pi) + \tan \frac{x + 6\pi}{3} \\ &= \cos(5x + 30\pi) + \tan\left(\frac{x}{3} + 2\pi\right) = \cos 5x + \tan \frac{x}{3} = f(x) \quad \forall x \in \mathbb{R}. \end{aligned}
$$

Chú ý rằng, chu kì của hàm số này là $T = 6\pi$.
$$
\begin{aligned} \text{1.62. a) Ta có } \sin 3x &= -\frac{\sqrt{3}}{2} \Leftrightarrow \sin 3x = \sin\left(-\frac{\pi}{3}\right) \\ &\Leftrightarrow \begin{cases} 3x = -\frac{\pi}{3} + k2\pi \\ 3x = \pi + \frac{\pi}{3} + k2\pi \end{cases} \Leftrightarrow \begin{cases} x = -\frac{\pi}{9} + k\frac{2\pi}{3} \\ x = \frac{4\pi}{9} + k\frac{2\pi}{3} \end{cases} \quad (k \in \mathbb{Z}). \end{aligned}
$$

$$
\begin{aligned} \text{b) Ta có} \\ \tan\left(\frac{x}{3} + 10^\circ\right) &= -\frac{1}{\sqrt{3}} \Leftrightarrow \tan\left(\frac{x}{3} + 10^\circ\right) = \tan(-30^\circ) \\ \Leftrightarrow \frac{x}{3} + 10^\circ &= -30^\circ + k180^\circ \Leftrightarrow x = -120^\circ + k540^\circ \quad (k \in \mathbb{Z}). \end{aligned}
$$

$$
\begin{aligned} \text{c) Ta có} \\ \sin 3x - \cos 5x = 0 \Leftrightarrow \sin 3x = \sin\left(\frac{\pi}{2} - 5x\right) \\ \Leftrightarrow \begin{cases} 3x = \frac{\pi}{2} - 5x + k2\pi \\ 3x = \pi - \left(\frac{\pi}{2} - 5x\right) + k2\pi \end{cases} \Leftrightarrow \begin{cases} x = \frac{\pi}{16} + k\frac{\pi}{4} \\ x = -\frac{\pi}{4} - k\pi \end{cases} \quad (k \in \mathbb{Z}). \end{aligned}
$$

d) Điều kiện $\cos 3x \neq 0 \& \cos x \neq 0 \Leftrightarrow \cos 3x \neq 0$. Ta có
$$
\tan 3x \tan x = 1 \Leftrightarrow \tan 3x = \cot x \Leftrightarrow \tan 3x = \tan\left(\frac{\pi}{2} - x\right)
$$

---
*114*

$$
\Leftrightarrow 3x = \frac{\pi}{2} - x + k\pi \Leftrightarrow x = \frac{\pi}{8} + k\frac{\pi}{4} \ (k \in \mathbb{Z}).
$$

Ta thấy $x = \frac{\pi}{8} + k\frac{\pi}{4}$ thoả mãn điều kiện.
Vậy nghiệm của phương trình là $x = \frac{\pi}{8} + k\frac{\pi}{4} \ (k \in \mathbb{Z})$.
$$
1.63. \text{ a) Ta có } \sin 5x + \cos 5x = -1 \Leftrightarrow \sqrt{2} \sin \left( 5x + \frac{\pi}{4} \right) = -1
$$

$$
\Leftrightarrow \sin \left( 5x + \frac{\pi}{4} \right) = -\frac{1}{\sqrt{2}} \Leftrightarrow \begin{cases} 5x + \frac{\pi}{4} = -\frac{\pi}{4} + k2\pi \\ 5x + \frac{\pi}{4} = \pi + \frac{\pi}{4} + k2\pi. \end{cases}
$$

$$
\text{Từ đó ta được } \begin{cases} x = -\frac{\pi}{10} + k\frac{2\pi}{5} \\ x = \frac{\pi}{5} + k\frac{2\pi}{5} \end{cases} \ (k \in \mathbb{Z}).
$$

$$
\text{b) Ta có } \cos 3x - \cos 5x = \sin x \Leftrightarrow -2\sin \frac{3x+5x}{2} \sin \frac{3x-5x}{2} = \sin x
$$

$$
\Leftrightarrow 2\sin 4x \sin x = \sin x \Leftrightarrow \begin{cases} \sin x = 0 \\ \sin 4x = \frac{1}{2}. \end{cases}
$$

$$
- \text{Với } \sin x = 0 \text{ ta được } x = k\pi \ (k \in \mathbb{Z}).
$$

$$
- \text{Với } \sin 4x = \frac{1}{2} \Leftrightarrow \begin{cases} 4x = \frac{\pi}{6} + k2\pi \\ 4x = \frac{5\pi}{6} + k2\pi \end{cases} \Leftrightarrow \begin{cases} x = \frac{\pi}{24} + k\frac{\pi}{2} \\ x = \frac{5\pi}{24} + k\frac{\pi}{2} \end{cases} \ (k \in \mathbb{Z}).
$$

c) Ta có
$$
2\cos^2 x + \cos 2x = 2 \Leftrightarrow (2\cos^2 x - 1) + \cos 2x = 1
$$

$$
\Leftrightarrow 2\cos 2x = 1 \Leftrightarrow \cos 2x = \cos \frac{\pi}{3} \Leftrightarrow 2x = \pm \frac{\pi}{3} + k2\pi.
$$

$$
\text{Từ đó ta được } x = \pm \frac{\pi}{6} + k\pi \ (k \in \mathbb{Z}).
$$

---
*115*

d) Ta có
$$
\begin{aligned} \sin^4 x + \cos^4 x &= \frac{1}{2}\sin^2 2x \Leftrightarrow (\sin^2 x + \cos^2 x)^2 - 2\sin^2 x \cos^2 x = \frac{1}{2}\sin^2 2x \\ &\Leftrightarrow 1 - \frac{1}{2}(2\sin x \cos x)^2 = \frac{1}{2}\sin^2 2x. \end{aligned}
$$

$$
\text{Từ đó, ta được } 1 - \frac{1}{2}\sin^2 2x = \frac{1}{2}\sin^2 2x \Leftrightarrow \sin^2 2x = 1 \Leftrightarrow \cos 2x = 0
$$

$$
\Leftrightarrow 2x = \frac{\pi}{2} + k\pi \Leftrightarrow x = \frac{\pi}{4} + k\frac{\pi}{2} (k \in \mathbb{Z}).
$$

- 1.64. a) Mặt cắt của thanh xà gồ (hình dưới) là hình chữ nhật có hai kích thước là $AB = 30 \cos \theta$ và $BC = 30 \sin \theta$.
Vậy diện tích mặt cắt là $S = AB \cdot BC = 30 \cdot 30 \sin \theta \cos \theta = 450 \sin 2\theta$.
b) Ta có $S = 450 \sin 2\theta \le 450$. Vì vậy diện tích mặt cắt của thanh xà gồ lớn nhất khi $\sin 2\theta = 1$ hay góc $\theta = 45^\circ$.
- 1.65. a) Huyết áp là 100 mmHg khi
$$
P(t) = 100 \Leftrightarrow 100 + 20 \sin \left( \frac{7\pi}{3} t \right) = 100
$$

$$
\Leftrightarrow \sin \left( \frac{7\pi}{3} t \right) = 0 \Leftrightarrow \frac{7\pi}{3} t = k\pi \Leftrightarrow t = \frac{3k}{7} (k \in \mathbb{Z}).
$$

$$
\text{Xét } 0 < t < 1 \Leftrightarrow 0 < \frac{3k}{7} < 1 \Leftrightarrow 0 < k < \frac{7}{3} \Leftrightarrow k \in \{1,2\} \text{ vì } k \in \mathbb{Z}.
$$

Vậy trong khoảng từ 0 đến 1 giây, có 2 lần huyết áp là 100 mmHg.
b) Huyết áp là 120 mmHg khi
$$
P(t) = 120 \Leftrightarrow 100 + 20 \sin \left( \frac{7\pi}{3} t \right) = 120
$$

$$
\Leftrightarrow \sin \left( \frac{7\pi}{3} t \right) = 1 \Leftrightarrow \frac{7\pi}{3} t = \frac{\pi}{2} + k2\pi \Leftrightarrow t = \frac{3}{14} + \frac{6k}{7} (k \in \mathbb{Z}).
$$

$$
\text{Xét } 0 < t < 1 \Leftrightarrow 0 < \frac{3}{14} + \frac{6k}{7} < 1 \Leftrightarrow -\frac{1}{4} < k < \frac{11}{12} \Leftrightarrow k = 0 \text{ vì } k \in \mathbb{Z}.
$$

Vậy trong khoảng từ 0 đến 1 giây, có 1 lần huyết áp là 120 mmHg.
---
*116*

CHƯƠNG II. DÃY SỐ. CẤP SỐ CỘNG VÀ CẤP SỐ NHÂN
## BÀI 5. DÃY SỐ

$$
\begin{array}{l} \text{2.1. a) } u_1 = (-1)^0 \cdot \frac{1}{2 \cdot 1 - 1} = 1; \quad u_2 = (-1)^1 \cdot \frac{2}{2 \cdot 2 - 1} = -\frac{2}{3}; \quad u_3 = (-1)^2 \cdot \frac{3}{2 \cdot 3 - 1} = \frac{3}{5}; \\ u_4 = (-1)^3 \cdot \frac{4}{2 \cdot 4 - 1} = -\frac{4}{7}; \quad u_5 = (-1)^4 \cdot \frac{5}{2 \cdot 5 - 1} = \frac{5}{9}. \end{array}
$$

$$
\text{b) } u_1 = 1; \ u_2 = 2 - u_1 = 1; \ u_3 = 3 - u_2 = 2; \ u_4 = 4 - u_3 = 2; \ u_5 = 5 - u_4 = 3.
$$

$$
\begin{array}{l} \text{2.2. a) Ta có } u_{n+1} - u_n = (n + 1)^2 + n + 1 + 1 - (n^2 + n + 1) = 2n + 3 > 0, \forall n \ge 1, \text{ nên } \\ (u_n) \text{ là dãy số tăng.} \end{array}
$$

b) Ta có
$$
\begin{aligned} u_{n+1} - u_n &= \frac{2(n+1)+5}{n+3} - \frac{2n+5}{n+2} = \frac{2n+7}{n+3} - \frac{2n+5}{n+2} \\ &= \frac{(2n+7)(n+2) - (2n+5)(n+3)}{(n+2)(n+3)} = \frac{-1}{(n+2)(n+3)} < 0, \forall n \ge 1 \end{aligned}
$$

nên $(u_n)$ là dãy số giảm.
$$
\begin{aligned} \text{c) Ta có } u_{n+1} - u_n &= \frac{(-1)^n}{(n+1)^2 + 1} - \frac{(-1)^{n-1}}{n^2 + 1} = \frac{(-1)^n}{(n+1)^2 + 1} + \frac{(-1)^n}{n^2 + 1} \\ &= (-1)^n \left( \frac{1}{(n+1)^2 + 1} + \frac{1}{n^2 + 1} \right). \end{aligned}
$$

Rõ ràng hiệu này dương hay âm phụ thuộc vào $n$, cụ thể là dương khi $n$ chăn và âm khi $n$ lẻ.
Do đó dãy số $(u_n)$ không tăng cũng không giảm.
$$
\text{2.3. a) Ta có } u_n = \frac{n}{2n+1} = \frac{\frac{1}{2}(2n+1) - \frac{1}{2}}{2n+1} = \frac{1}{2} - \frac{\frac{1}{2}}{2n+1} = \frac{1}{2} - \frac{1}{2(2n+1)}.
$$

---
*117*

Suy ra $\frac{1}{3} \le u_n \le \frac{1}{2}$, với mọi $n \ge 1$.
Do đó $(u_n)$ là dãy số bị ch�.
b) Ta có dãy số $(u_n)$ bị ch� dưới bởi 1 với mọi $n \ge 1$.
c) Ta có dãy số $(u_n)$ bị ch� trên bởi 1 với mọi $n \ge 1$.
2.4. a) Với $p = 5 \Rightarrow \sqrt{5} \approx 2,23607$. Nếu ta chọn $u_1 = 3$ thì ta có bảng giá trị sau:
$$
u_1 = 3 \qquad u_2 = 2,3333 \qquad u_3 = 2,2381 \qquad u_4 = 2,2361 \qquad u_5 = 2,2361.
$$

Sai số tuyệt đối khoảng 0,00003.
b) Với $p = 8$ thì $\sqrt{8} \approx 2,82843$.
Nếu ta chọn $u_1 = 3$ thì ta có bảng giá trị sau
$$
u_1 = 3 \qquad u_2 = 2,8333 \qquad u_3 = 2,8284 \qquad u_4 = 2,8284 \qquad u_5 = 2,8284.
$$

Sai số tuyệt đối khoảng 0,00003.
2.5. a) Bây số tam giác đâu là
$$
u_1 = 1 \qquad u_2 = 3 \qquad u_3 = 6 \qquad u_4 = 10 \qquad u_5 = 15 \qquad u_6 = 21 \qquad u_7 = 28.
$$

Ta nhận thấy $u_2 = 1 + 2, u_3 = 1 + 2 + 3, u_4 = 1 + 2 + 3 + 4, ...$
$$
\text{b) Ta có: } u_{n+1} = 1 + 2 + \dots + (n + 1) = \frac{(n + 1)(n + 2)}{2}.
$$

c) Theo công thức ở câu b) ta có:
$$
u_{n+1} + u_n = \frac{(n + 1)(n + 2)}{2} + \frac{n(n + 1)}{2} = \frac{(n + 1)(n + 2 + n)}{2} = (n + 1)^2.
$$

Vậy tổng của hai số tam giác liên tiếp là một số chính phương.
2.6. Giá trị của máy photocopy sau 1 năm sử dụng là
$$
T_1 = 50 \cdot 75\% = 37,5 \text{ (triệu đồng).}
$$

Giá trị của máy photocopy sau 2 năm sử dụng là
$$
T_2 = T_1 \cdot 75\% = 28,125 \text{ (triệu đồng).}
$$

Giá trị của máy photocopy sau 3 năm sử dụng là
$$
T_3 = T_2 \cdot 75\% = 21,0938 \text{ (triệu đồng).}
$$

Giá trị của máy photocopy sau 4 năm sử dụng là
$$
T_4 = T_3 \cdot 75\% = 15,8203 \text{ (triệu đồng).}
$$

Giá trị của máy photocopy sau 5 năm sử dụng là
$$
T_5 = T_4 \cdot 75\% = 11,8652 \text{ (triệu đồng).}
$$

---
*118*

Chú ý. Tổng quát, giá trị của máy photocopy sau $n$ năm sử dụng là
$$
T_n = T_1 \cdot (0,75)^{n-1} \text{ (triệu đồng).}
$$

2.7. Giá trung bình của một căn hộ chung cư mới sau 5 năm là
$$
A_5 = 2,5 \cdot (1,035)^5 = 2,9692 \text{ (tỉ đồng).}
$$

2.8. a) Ba số hạng đâu của dãy số là $A_1 = 201,5$; $A_2 = 203,0113$; $A_3 = 204,5338$.
b) Chú ý rằng 2 năm bằng 8 quý, tức là $n = 8$. Do đó, sau 2 năm số tiền bác An nhận được là $A_8 = 212,3198$ triệu đồng.
2.9. Giả sử ban đâu có 1 vi�uẩn E. Coli.
Sau 20 phút lần một, số vi�uẩn là $1 \cdot 2 = 2$.
Sau 20 phút lần hai, số vijuẩn là $2 \cdot 2 = 2^2$.
Sau 20 phút lần ba, số vijuẩn là $2^2 \cdot 2 = 2^3$.
Sau 20 phút lần bốn, số vijuẩn là $2^3 \cdot 2 = 2^4$.
....
Tương tự như vậy sau 12 giờ (bằng $3 \cdot 12$ lần 20 phút) thì số vijuẩn là
$$
2^{3 \cdot 12} = 2^{36} \approx 6,87 \cdot 10^{10} \text{ (con).}
$$

Sau 48 giờ (bằng $3 \cdot 48 = 144$ lần 20 phút) thì số vijuẩn là
$$
2^{144} \approx 2,23 \cdot 10^{43} \text{ (con).}
$$

2.10. a) Gọi $u_0 = 1,0 \cdot 10^9$ là số vijuẩn tại thời điểm ban đâu và $u_n$ là số vijuẩn trước lần dùng thuốc thứ $n$.
Do mỗi liều thuốc được sử dụng sau bốn giờ có thể tiêu diệt $4,0 \cdot 10^8$ vijuẩn và giữa các liều thuốc, số lượng vijuẩn tăng lên 25% nên ta có
$$
u_{n+1} = (u_n - 4,0 \cdot 10^8) + 25\% \cdot u_n = 1,25u_n - 4,0 \cdot 10^8.
$$

b) Ta tính $u_5$ như sau:
$$
u_1 = 1,0 \cdot 10^9;
$$

$$
u_2 = 1,25u_1 - 4,0 \cdot 10^8 = 8,5 \cdot 10^8;
$$

$$
u_3 = 1,25u_2 - 4,0 \cdot 10^8 = 6,625 \cdot 10^8;
$$

$$
u_4 = 1,25u_3 - 4,0 \cdot 10^8 = 4,28125 \cdot 10^8;
$$

$$
u_5 = 1,25u_4 - 4,0 \cdot 10^8 = 1,3515625 \cdot 10^8.
$$

Vậy số vijuẩn còn sống trước lần sử dụng thuốc thứ năm là 135 156 250 con.
---
*119*

## BÀI 6. CẤP SỐ CỘNG

- 2.11. a) Từ $u_n = 4 - 3n$ suy ra $u_{n+1} = 4 - 3(n + 1) = 1 - 3n$.
Như vậy $u_{n+1} - u_n = (1 - 3n) - (4 - 3n) = -3 \forall n$. vậy dãy số là cấp số cộng.
- b) Từ $u_n = n^2 + 1$ suy ra $u_{n+1} = (n + 1)^2 + 1 = n^2 + 2n + 2$.
Như vậy $u_{n+1} - u_n = 2n + 1$, phụ thuộc vào $n$. vậy dãy số không là cấp số cộng.
- c) Từ $u_n = 2n + 5$ suy ra $u_{n+1} = 2(n + 1) + 5 = 2n + 7$.
Như vậy $u_{n+1} - u_n = 2 \forall n$. vậy dãy số là cấp số cộng.
- d) Từ hệ thức truy hồi ta có $u_{n+1} - u_n = n$, phụ thuộc vào $n$. vậy dãy số không là cấp số cộng.
- 2.12. a) Do số hàng thứ tám của một cấp số cộng là 75 và số hàng thứ hai mevenodd là 39 nên ta có
$$
\begin{cases} u_8 = 75 \\ u_{20} = 39 \end{cases} \Leftrightarrow \begin{cases} u_1 + 7d = 75 \\ u_1 + 19d = 39 \end{cases} \Leftrightarrow \begin{cases} u_1 = 96 \\ d = -3. \end{cases}
$$

- b) Hệ thức truy hồi của cấp số cộng này là $\begin{cases} u_1 = 96 \\ u_{n+1} = u_n - 3. \end{cases}$
- c) Công thức tổng quát của cấp số cộng này là $u_n = 96 - (n - 1)3 = 99 - 3n$.
- 2.13. Áp dụng công thức tính tổng $n$ số hàng đâu của cấp số cộng với $n = 20$ và $d = 3$ ta có
$$
650 = S_{20} = \frac{20}{2} [2u_1 + (20 - 1)3].
$$

Suy ra $u_1 = 4$.
- 2.14. Từ $2x, 3x + 2, 5x + 3$ là ba số hàng liên tiếp của một cấp số cộng ta suy ra
$$
2x + (5x + 3) = 2(3x + 2) \Leftrightarrow x = 1.
$$

Thử lại, ta có ba số tìm được là 2, 5, 8 thoả mãn bài toán. vậy $x = 1$.
- 2.15. Áp dụng công thức tính tổng của $n$ số hàng đâu của cấp số cộng ta có
$$
702 = S_n = \frac{n}{2} [2 \cdot 78 + (n - 1)(-4)].
$$

Suy ra $n = 13$, tức là ta cần lấy 13 số hàng đầu.
- 2.16. Đổi $2,4m = 240cm$; $1,2m = 120cm$.
Số viên gạch ở hàng đâu tiên (ứng với đáy lớn) là $u_1 = 240 : 10 = 24$.
Số viên gạch ở hàng trên cùng (ứng với đáy nhỏ) là
$$
u_n = 120 : 10 = 12.
$$

---
*120*

Vì mỗi hàng ở phía trên chứa ít hơn một viên so với hàng ở ngay phía dưới nó nên ta thu được cấp số cộng có công sai $d = -1$.
Như vậy $u_n = 12 = u_1 + (n-1)(-1) \Rightarrow n = 13$.
Vậy số viên gạch hình vuông cần thiết để ốp hết bước tường đó là
$$
S_{13} = \frac{(u_1 + u_{13})13}{2} = 234 \text{ (viên gạch).}
$$

2.17. Công thức của cấp số cộng biểu thị số viên gạch cho mỗi bậc cầu thang như sau:
$$
u_1 = 100, u_{n+1} = u_n + (-2) \text{ với } n \ge 2.
$$

$$
\text{a) Ta tính } u_{30} = u_1 + (30-1)(-2) = 42.
$$

$$
\text{b) Ta tính } S_{30} = u_1 + u_2 + \dots + u_{30} = \frac{30}{2}[2 \cdot 100 + (30-1)(-2)] = 2130.
$$

Như vậy, ta cần 2130 viên gạch để xây cầu thang.
2.18. Áp dụng công thức tính tổng $n$ số hàng đâu của cấp số cộng với $S_n = 2040$, $u_1 = 10$, $d = 4$ để tìm $n$, ta được
$$
2040 = S_n = \frac{n}{2}[2 \cdot 10 + (n-1)4].
$$

Suy ra $n = 30$, tức là góc khán đài đó có 30 hàng ghế.
2.19. Áp dụng công thức tính tổng $n$ số hàng đâu của cấp số cộng với
$$
S_n = 319200, u_1 = 35000, d = 1400, \text{ ta có}
$$

$$
319200 = S_n = \frac{n}{2}[2 \cdot 35000 + (n-1) \cdot 1400].
$$

Suy ra $n = 8$.
Vậy sau 8 năm làm việc thì tổng lương mà anh Nam nhận được là 319200 đô la.
2.20. a) Theo định nghĩa, chèn ba trung bình cộng vào giữa 4 và 12 ta được cấp số cộng có $u_1 = 4$ và $u_{2+3} = u_5 = 12$. Do tính chất của cấp số cộng nên $u_5 = u_1 + 4d \Rightarrow d = 2$.
Vậy chèn ba trung bình cộng vào giữa 4 và 12 ta được cấp số cộng là: 4, 6, 8, 10, 12.
b) Theo định nghĩa, chèn bốn trung bình cộng vào giữa 16 và 91 ta được cấp số cộng có $u_1 = 6$ và $u_{2+4} = u_6 = 91$. Do tính chất của cấp số cộng nên $u_6 = u_1 + 5d \Rightarrow d = 15$.
Vậy chèn bốn trung bình cộng vào giữa 16 và 91 ta được cấp số cộng là: 16, 31, 46, 61, 76, 91.
---
*121*

## BÀI 7. CẤP SỐ NHÂN

2.21. a) Từ $u_n = -3 \cdot \left(\frac{1}{2}\right)^n$ suy ra $u_{n+1} = -3 \cdot \left(\frac{1}{2}\right)^{n+1}$.
$$
\text{Như vậy } \frac{u_{n+1}}{u_n} = \frac{-3 \cdot \left(\frac{1}{2}\right)^{n+1}}{-3 \cdot \left(\frac{1}{2}\right)^n} = \frac{1}{2} \quad \forall n.
$$

Vậy dãy số là cấp số nhân có $u_1 = -\frac{3}{2}$ và công bội $q = \frac{1}{2}$.
b) Từ $u_n = \frac{2^n}{3^{n-1}}$ suy ra $u_{n+1} = \frac{2^{n+1}}{3^n}$. Như vậy $\frac{u_{n+1}}{u_n} = \frac{\frac{2^{n+1}}{3^n}}{\frac{2^n}{3^{n-1}}} = \frac{2}{3} \quad \forall n$.
Vậy dãy số là cấp số nhân có $u_1 = 2$ và công bội $q = \frac{2}{3}$.
2.22. Do cấp số nhân có $u_1 = 64$ và công bội $q = \frac{-32}{64} = -\frac{1}{2}$ nên số hạng thứ 10 của cấp số nhân là $u_{10} = u_1 q^9 = -\frac{1}{8}$.
2.23. Giả sử rằng các số hạng của cấp số nhân đều là số dương.
$$
\text{Theo giả thiết ta có } \begin{cases} u_4 = 125 \\ u_{10} = \frac{125}{64} \end{cases} \Leftrightarrow \begin{cases} u_1 q^3 = 125 \\ u_1 q^9 = \frac{125}{64} \end{cases}.
$$

$$
\text{Chia vế theo vế của hai phương trình ta có } q^6 = \frac{1}{64} \Leftrightarrow q = \pm \frac{1}{2}.
$$

$$
\text{Với } q = \frac{1}{2} \Rightarrow u_1 = 1000 \Rightarrow u_{14} = u_1 q^{13} = \frac{125}{1024}.
$$

$$
\text{Với } q = -\frac{1}{2} \Rightarrow u_1 = -1000 \text{ (loại).}
$$

$$
\text{Vậy } u_{14} = \frac{125}{1024}.
$$

---
*122*

2.24. Từ $x, x + 2$ và $x + 3$ là ba số hạng liên tiếp của một cấp số nhân ta suy ra
$$
x(x + 3) = (x + 2)^2 \Leftrightarrow x = -4.
$$

Thử lại, ta có ba số là $-4; -2; -1$ thoả mãn bài toán. Vì $x = -4$.
2.25. a) Ta nhận thấy các số hạng của tổng là cấp số nhân có $u_1 = 1$, công bội $q = 4$ và có 10 số hạng. Vì $1 + 4 + 16 + \dots + 4^9 = 1 \cdot \frac{1 - 4^{10}}{1 - 4} = 349\,525$.
b) Ta nhận thấy các số hạng của tổng là cấp số nhân có $u_1 = \frac{1}{3}$, công bội $q = 2$ và có 13 số hạng.
$$
\text{Vậy } \frac{1}{3} + \frac{2}{3} + \frac{2^2}{3} + \dots + \frac{2^{12}}{3} = \frac{1}{3} \cdot \frac{1 - 2^{13}}{1 - 2} = \frac{8\,191}{3}.
$$

2.26. Gọi $u_n$ là số người bị bệnh ở cuối tuần thứ $n$. Vì có năm người bị bệnh trong tuần đâu tiên của một đợt dịch, và mỗi người bị bệnh sẽ lây bệnh cho bốn người vào cuối tuần tiếp theo nên dãy số $(u_n)$ là một cấp số nhân có $u_1 = 5$ và công bội $q = 4$. Suy ra số người bị ảnh hưởng bởi dịch bệnh ở cuối tuần 10 là $u_{10} = u_1 q^9 = 5 \cdot 4^9 = 1\,310\,720$ (người).
2.27. Gọi $u_n$ là số triệu đồng mà người kĩ sư đó nhận được ở năm thứ $n$. Vì người kĩ sư được công ty thuê với mức lương hằng năm là 180 triệu đồng và nhận được mức tăng lương hằng năm là 5% nên dãy số $(u_n)$ là một cấp số nhân có $u_1 = 180$ và công bội $q = 1 + 5\% = 1,05$. Khi bắt đâu năm thứ sáu làm việc cho công ty thì mức lương năm của người kĩ sư đó là
$$
u_6 = u_1 q^5 = 229,73 \text{ (triệu đồng).}
$$

2.28. Gọi $u_n$ là số triệu đồng mà cô Hoa có trong chương trình tích luỹ ở lần gửi thứ $n$ (vào đâu tháng thứ $n$). Kí hiệu $a = 0,5$ triệu đồng, $r = 0,5\%$.
Số tiền của cô Hoa trong chương trình ở đâu tháng 1 là $u_1 = a$.
Số tiền của cô Hoa trong chương trình ở đâu tháng 2 là $u_2 = u_1(1 + r) + a$.
Số tiền của cô Hoa trong chương trình ở đâu tháng 3 là
$$
u_3 = u_2(1 + r) + a = a(1 + r)^2 + a(1 + r) + a.
$$

Tương tự cho các tháng tiếp theo, suy ra số tiền của cô Hoa trong chương trình ở đâu tháng $n$ là
$$
u_n = a(1 + r)^{n-1} + a(1 + r)^{n-2} + \dots + a(1 + r) + a = a \frac{(1 + r)^n - 1}{(1 + r) - 1} = a \frac{(1 + r)^n - 1}{r}.
$$

---
*123*

Vào thời điểm gửi khoản tiền thứ 180, cô ấy sẽ tích luỹ được $u_{180} = a \frac{(1+r)^{180} - 1}{r} = 145,41$ (triệu đồng). Khi đó, tuổi của con cô Hoa là $3 + 180 : 12 = 18$ tuổi.
2.29. Gọi $u_n$ là diện tích hai tam giác được tô màu ở lần thực hiện thứ $n$. Gọi $a$ là độ dài cạnh của hình vuông ban đầu.
Ở lần 1 thì độ dài cạnh tam giác vuông cân là $\frac{a}{2}$ nên $u_1 = 2 \cdot \frac{1}{2} \cdot \frac{a}{2} \cdot \frac{a}{2} = \frac{a^2}{2^2}$ và độ dài cạnh hình vuông sau đó là $\frac{a\sqrt{2}}{2}$.
Ở lần 2 thì độ dài cạnh tam giác vuông cân là $\frac{a}{2} \cdot \frac{\sqrt{2}}{2}$ nên $u_2 = \frac{a^2}{2^3}$.
Ở lần 3 thì độ dài cạnh tam giác vuông cân là $\frac{a}{2} \cdot \frac{\sqrt{2}}{2} \cdot \frac{\sqrt{2}}{2}$ nên $u_3 = \frac{a^2}{2^4}$.
Như vậy, dãy số $(u_n)$ là cấp số nhân với $u_1 = \frac{a^2}{4}$ và công bội $q = \frac{1}{2}$.
Vậy tổng diện tích sau năm lần thực hiện là $S_5 = u_1 \frac{1-q^5}{1-q} = 124$ ($cm^2$).
Chú ý. Diện tích cần tính bằng diện tích hình vuông ngoài cùng trừ đi diện tích hình vuông trong cùng rồi chia 2.
2.30. a) Theo định nghĩa, chèn hai trung bình nhân vào giữa 3 và 24 ta được cấp số nhân có
$$
u_1 = 3 \text{ và } u_{2+2} = u_4 = 24.
$$

Do tính chất của cấp số nhân nên $u_4 = u_1q^3 \Rightarrow q = 2$.
Vậy chèn hai trung bình nhân vào giữa 3 và 24 ta được cấp số nhân là: 3, 6, 12, 24.
b) Theo định nghĩa, chèn ba trung bình nhân vào giữa 2,25 và 576 ta được cấp số nhân có
$$
u_1 = 2,25 \text{ và } u_{2+3} = u_5 = 576.
$$

Do tính chất của cấp số nhân nên $u_5 = u_1q^4 \Rightarrow q = \pm 4$.
Với $q = 4$, chèn ba trung bình nhân vào giữa 2,25 và 576 ta được cấp số nhân: 2,25; 9; 36; 144; 576.
Với $q = -4$, chèn ba trung bình nhân vào giữa 2,25 và 576 ta được cấp số nhân: 2,25; -9; 36; -144; 576.
---
*124*

## # BÀI TẬP CUỐI CHƯƠNG II

## A. TRẮC NGHIỆM

- 2.31. C.
- 2.32. D.
- 2.33. B.
- 2.34. D.
- 2.35. C.
- 2.36. C.
- 2.37. C.
- 2.38. D.
- 2.39. C.
- 2.40. A.
- 2.41. A.
- 2.42. D.
## B. TỰ LUẬN

- 2.43. a) Từ hệ thức truy hồi ta có $u_1 = 2$; $u_2 = 3$; $u_3 = 5$. Vì $u_2 - u_1 \neq u_3 - u_2$ và $\frac{u_2}{u_1} \neq \frac{u_3}{u_2}$ nên dãy số đã cho không là cấp số cộng và cũng không là cấp số nhân.
- b) Từ $u_n = 6n + 3$, suy ra $u_{n+1} = 6n + 9$. Ta có $u_{n+1} - u_n = 6 \quad \forall n \ge 1$.
- Vậy dãy số đã cho là cấp số cộng với công sai $d = 6$.
- c) Từ hệ thức truy hồi ta có $u_1 = 1$; $u_2 = 1$; $u_3 = 2$; $u_4 = 6$.
- Vì $u_2 - u_1 \neq u_3 - u_2$ và $\frac{u_2}{u_1} \neq \frac{u_3}{u_2}$ nên dãy số đã cho không là cấp số cộng và cũng không là cấp số nhân.
- d) Từ $u_n = 3 \cdot 5^n$, suy ra $u_{n+1} = 3 \cdot 5^{n+1}$. Ta có $u_{n+1} - u_n = 5 \quad \forall n \ge 1$.
- Vậy dãy số đã cho là cấp số nhân với công bội $q = 5$.
- 2.44. a) Theo giả thiết, dãy số $a_n$ là cấp số cộng với công sai $d_1$ nên $a_{n+1} = a_n + d_1 \quad \forall n \ge 1$ và dãy số $b_n$ là cấp số cộng với công sai $d_2$ nên $b_{n+1} = b_n + d_2 \quad \forall n \ge 1$.
- Khi đó $(a_{n+1} + b_{n+1}) = (a_n + b_n) + d_1 + d_2 \quad \forall n \ge 1$.
- Vậy dãy số $(a_n + b_n)$ là cấp số cộng với công sai $d_1 + d_2$.
- b) Theo giả thiết, dãy số $a_n$ là cấp số nhân với công bội $q_1$ nên $a_{n+1} = a_n q_1 \quad \forall n \ge 1$ và dãy số $b_n$ là cấp số nhân với công bội $q_2$ nên $b_{n+1} = b_n q_2 \quad \forall n \ge 1$.
- Khi đó $(a_{n+1}b_{n+1}) = (a_n b_n)q_1q_2 \quad \forall n \ge 1$.
- Vậy dãy số $(a_n b_n)$ là cấp số nhân với công bội $q_1q_2$.
- 2.45. a) Giả sử $u_n(\text{kg})$ là khối lượng của con chó vào cuối tuần tuổi thứ $n$.
- Ta có $u_1 = 0,4$; $u_2 = u_1 + u_124\% = u_1(1+24\%)$; $u_3 = u_2 + u_224\% = u_1(1+24\%)^2$.
- Tương tự, ta có $u_n = u_1(1+24\%)^{n-1} \quad \forall n \ge 1$.
- b) Sau sáu tuần tuổi thì con chó nặng là
$$
u_6 = 0,4 \cdot (1+24\%)^5 = 1,17 \text{ (kg).}
$$

---
*125*

2.46. Gọi $T_n$ là số phút mà bác Hưng bơi vào ngày thứ $n$ của chương trình.
a) Do bác bắt đâu bằng cách bơi 10 phút vào ngày đâu tiên, sau đó thêm 2 phút mỗi ngày sau đó nên ta có hệ thức truy hồi sau $T_1 = 10, T_{n+1} = T_n + 2 \forall n \ge 1$.
b) Sáu số hạng đâu của dãy số là
$$
T_1 = 10; T_2 = 12; T_3 = 14; T_4 = 16; T_5 = 18; T_6 = 20.
$$

c) Theo định nghĩa dãy số $T_n$ là cấp số cộng có $T_1 = 10$ và công sai $d = 2$.
Suy ra, công thức tổng quát của dãy số là $T_n = T_1 + (n-1)d = 8 + 2n \forall n \ge 1$.
d) Ta có $T_n \ge 60 \Leftrightarrow 8 + 2n \ge 60 \Leftrightarrow n \ge 26$.
Vậy bác Hưng đạt được mục tiêu bơi ít nhất 60 phút mỗi ngày vào ngày thứ 26 của chương trình.
e) Tổng thời gian bác Hưng bơi trong 30 ngày đâu của chương trình là
$$
S_{30} = \frac{[2T_1 + (30-1)d]30}{2} = 1170 \text{ (phút).}
$$

2.47. a) Công thức số hạng thứ $n$ của dãy các số chính phương đã cho là $n^2 \forall n \ge 1$.
Tám số hạng đâu của cấp số cộng được mô tả là 3; 5; 7; 9; 11; 13; 15; 17.
Theo giả thiết chúng ta xét hiệu của hai số hạng liên tiếp là
$$
u_n = (n + 1)^2 - n^2 = 2n + 1 \forall n \ge 1.
$$

Ta chứng minh được $(u_n)$ là cấp số cộng với công sai $d = 2$.
b) Xét dãy các số lập phương, với ba số hạng liên tiếp ta lấy số đâu cộng với số thứ ba trừ đi 2 lần số thứ hai ta thu được một cấp số cộng.
c) Blcy số hạng đâu của cấp số cộng ở trong câu b là 12; 18; 24; 30; 36; 42; 48.
Công thức tổng quát là $u_n = n^3 + (n+2)^3 - 2(n+1)^3 = 6n + 6 \forall n \ge 1$.
2.48. Gọi $x, y$ lần lượt là số thứ nhất và số thứ ba trong ba số đó.
Vì ba số theo thứ tự đó lập thành một cấp số cộng nên số thứ hai là $\frac{x+y}{2}$. Khi đó, ba số cần tìm có dạng: $x, \frac{x+y}{2}, y$.
Vì ba số này lập thành một cấp số nhân nên ta có
$$
xy = \left(\frac{x+y}{2}\right)^2, \text{hay } (x-y)^2 = 0, \text{ tức là } x = y.
$$

Suy ra ba số đó bằng nhau.
---
*126*

2.49. Ta tính tổng tiền lương của anh Nam theo từng phương án:
- Phương án 1: Eoí năm ngoài mức lương cố định như trên, sẽ được thưởng thêm 50 triệu đồng thì sau 5 năm tổng số tiền lương của anh Nam là
$$
5 \cdot 300 + 5 \cdot 50 = 1750 \text{ (triệu đồng).}
$$

- Phương án 2: Eoí năm lương sẽ tăng thêm 10% so với lương năm trước đó, bắt đâu kể từ năm thứ hai thì sau 5 năm tổng số tiền lương của anh Nam là
$$
\begin{aligned} & 300 + 300 \cdot (1 + 10\%) + 300 \cdot (1 + 10\%)^2 + 300 \cdot (1 + 10\%)^3 + 300 \cdot (1 + 10\%)^4 \\ &= 1831,53 \text{ (triệu đồng).} \end{aligned}
$$

- Phương án 3: Eoí năm lương sẽ tăng thêm 30 triệu so với lương năm trước đó, bắt đâu kể từ năm thứ hai thì sau 5 năm tổng số tiền lương của anh Nam là
$$
300 + 330 + 360 + 390 + 420 = 1800 \text{ (triệu đồng).}
$$

Vậy anh Nam nên sử dụng Phương án 2 để nhận được tổng lương sau 5 năm là cao nhất.
2.50. a) Ta viết lần lượt các số hạng của dãy:
$$
u_2 = qu_1 + d;
$$

$$
u_3 = qu_2 + d = q(qu_1 + d) + d = q^2u_1 + qd + d = q^2u_1 + d(q + 1);
$$

$$
\begin{aligned} u_4 &= qu_3 + d = q(q^2u_1 + qd + d) + d \\ &= q^3u_1 + q^2d + qd + d = q^3u_1 + d(q^2 + q + 1) = q^3u_1 + d \frac{1-q^3}{1-q}. \end{aligned}
$$

Làm tương tự ta được công thức số hạng tổng quát $u_n$:
$$
u_n = q^{n-1}u_1 + d(q^{n-2} + q^{n-3} + \dots + 1) = q^{n-1}u_1 + d \frac{1-q^{n-1}}{1-q}.
$$

b) Ta viết tổng $n$ số hạng đâu như sau
$$
\begin{aligned} S_n &= u_1 + u_2 + \dots + u_n = u_1 + (qu_1 + d) + (qu_2 + d) + \dots + (qu_{n-1} + d) \\ &= u_1 + qS_{n-1} + (n-1)d = qS_{n-1} + a + (n-1)d. \end{aligned}
$$

Như vậy, ta được $(S_n)$ cũng là một cấp số nhân cộng với $S_1 = u_1 = a$.
Áp dụng công thức số hạng tổng quát vừa tìm được để tính $S_n$ ta có
$$
S_n = q^{n-1}S_1 + [a + (n-1)d] \frac{1-q^{n-1}}{1-q} = q^{n-1}a + [a + (n-1)d] \frac{1-q^{n-1}}{1-q}.
$$

---
*127*

## CHƯƠNG III CÁC SỐ ĐẠC TRƯNG ĐO XU THẾ TRUNG TÂM CỦA MẪU SỐ LIỆU GHÉP NHÓM

### BÀI 8. MẪU SỐ LIỆU GHÉP NHÓM

3.1. a) Mẫu số liệu ghép nhóm:
<table><tr><td>GNIPC</td><td>[1026; 3996)</td><td>[3996; 12376)</td><td>Từ 12376 trở lên</td></tr><tr><td>Số nền kinh tế</td><td>1</td><td>12</td><td>13</td></tr></table>
b) Nền kinh tế Việt Nam được xếp ở mức thu nhập trên trung bình.
3.2. a) Trong tháng 6/2022 có 5 ngày chỉ số AQI dưới 50; 11 ngày chỉ số AQI từ 50 đến dưới 100; 7 ngày chỉ số AQI từ 100 đến dưới 150; 4 ngày chỉ số AQI từ 150 đến dưới 200; 3 ngày chỉ số AQI trên 200.
b) Số ngày chất lượng không khí dưới mức trung bình là: $7 + 4 + 3 = 14$.
3.3. a) Số trẻ nhẹ cân, cân nặng trung bình, thua cân tương ứng là 1, 12, 2.
b) Mẫu số liệu ghép nhóm:
<table><tr><td>Cân nặng (kg)</td><td>Dưới 2</td><td>[2; 4]</td><td>Trên 4</td></tr><tr><td>Số trẻ</td><td>1</td><td>12</td><td>2</td></tr></table>
3.4. a) Các nhóm số liệu [25; 30), [30; 35), [35; 40), [40; 45] với tần số tương ứng là 2, 7, 10, 25.
b) Số học sinh hoàn thành bài kiểm tra trước khi hết giờ ít nhất 5 phút là $2 + 7 + 10 = 19$.
### BÀI 9. CÁC SỐ ĐẠC TRƯNG ĐO XU THẾ TRUNG TÂM

3.5. ĐS. 7,48 km.
3.6. Cỡ mẫu $n = 2 + 5 + 6 + 9 + 3 = 25$. Nhóm chứa trung vị là [6; 8). Trung vị là
$$
M_e = 6 + \frac{\frac{25}{2} - (2 + 5)}{6} \cdot (8 - 6) \approx 7,83.
$$

Có 50% số cầu thủ chạy nhiều hơn 7,83 km và có 50% số cầu thủ chạy ít hơn 7,83 km.
3.7. HD. Số a chính là tử phân vị thứ ba.
3.8. Nhóm chứa mốt là [8; 10). Mốt là $M_o = 8 + \frac{(9 - 6)}{(9 - 6) + (9 - 3)} \cdot 2 \approx 8,67$.
Số cầu thủ chạy khoảng 8,67 km là nhiều nhất.
---
*128*

- 3.9. ĐS. Trung bình trong học kí mỗi học sinh đi muộn 3,325 buổi.
- 3.10. HD. Hiệu chỉnh mẫu số liệu ghép nhóm và tính các phân vị theo định nghĩa.
## BÀI TẬP CUỐI CHƯƠNG III

## A. TRẮC NGHIỆM

- 3.11. D.
- 3.12. D.
- 3.13. C.
- 3.14. D.
- 3.15. A.
- 3.16. B.
- 3.17. C.
- 3.18. B.
- 3.19. C.
- 3.20. C.
- 3.21. B.
## B. TỰ LUẬN

- 3.22. a) Bảng thống kê:
<table><tr><td>Số tiền phạm (triệu đồng)</td><td>6-8</td><td>16-18</td><td>30-40</td></tr><tr><td>Số người vi phạm</td><td>8</td><td>4</td><td>8</td></tr></table>
- b) Cỡ mẫu $n = 20$. Số tiền trung bình một người bị phạm là
$$
\bar{x} = \frac{8 \cdot 7 + 4 \cdot 17 + 8 \cdot 35}{20} = 20,2 \text{ (triệu đồng).}
$$

Tổng số tiền 20 lái xe bị phạm là $20,2 \cdot 20 = 404$ (triệu đồng).
- 3.23. a) Có 20 loại điện thoại mức giá dưới 2 triệu đồng, ..., 21 loại điện thoại mức giá từ 13 đến 20 triệu đồng.
- b) HD. Tìm trung vị của mẫu số liệu.
- 3.24. a) Số trung bình của mẫu số liệu là
$$
\bar{x} = \frac{5.2 + 18.5 + 13.8 + 7.11}{43} \approx 6,53.
$$

- b) HD. Hiệu chỉnh mẫu số liệu ta được bảng thống kê sau:
<table><tr><td>Số nguyên vọng</td><td>[0,5; 3,5)</td><td>[3,5; 6,5)</td><td>[6,5; 9,5)</td><td>[9,5; 12,5)</td></tr><tr><td>Số học sinh</td><td>5</td><td>18</td><td>13</td><td>7</td></tr></table>
Tính các phân vị theo định nghĩa.
- 3.25. Các nhóm số liệu trong bài tập 3.23 không có độ dài bằng nhau nên người ta không định nghĩa mốt. Hiệu chỉnh mẫu số liệu trong bài 3.24 như trên ta thấy nhóm chứa mốt là nhóm [3,5; 6,5), do đó mốt là
$$
M_o = 3,5 + \frac{(18 - 5)}{(18 - 5) + (18 - 13)} \cdot 3 \approx 5,67.
$$

Số học sinh đăng kí khoảng 5,67 nguyên vọng là nhiều nhất.
---
*129*

CHƯƠNG IV - QUAN HỆ SONG SONG TRONG KHÔNG GIAN
## BÀI 10. ĐƯỜNG THỂNG VÀ MẠT PHẢNG TRONG KHÔNG GIAN

## 4.1. (H.4.34)

- a) Giao tuyến là đường thẳng $SC$.
- b) Giao tuyến là đường thẳng $DM$.
> *Hình 4.34*

## 4.2. (H.4.35)

- a) Trong mặt phẳng ($ABCD$), gọi $P$ là giao điểm của $AM$ và $CD$ thì $SP$ là giao tuyến cần tìm.
- b) Trong mặt phẳng ($ABCD$), gọi $Q$ là giao điểm của $BN$ và $AD$ thì $SQ$ là giao tuyến cần tìm.
- c) Trong mặt phẳng ($ABCD$), gọi $R$ là giao điểm của $AM$ và $BN$ thì $SR$ là giao tuyến cần tìm.
> *Hình 4.35*

---
*130*

### 4.3. (H.4.36)

Trong mặt phẳng (ABD) gọi E là giao điểm của MP và BD, trong mặt phẳng (ACD) gọi F là giao điểm của NP và CD. Khi đó đường thẳng EF là giao tuyến cần tìm.
> *Hình 4.36*

### 4.4. (H.4.37)

a) Trong mặt phẳng (BCD), gọi E là giao điểm của NP và BD thì E là giao điểm của đường thẳng BD và mặt phẳng (MNP).
b) Trong mặt phẳng (ABC), gọi F là giao điểm của MP và AC thì F là giao điểm của đường thẳng AC và mặt phẳng (MNP).
c) Trong mặt phẳng (ACD), gọi G là giao điểm của NF và AD thì G là giao điểm của đường thẳng AD và mặt phẳng (MNP).
> *Hình 4.37*

### 4.5. (H.4.38)

a) Trong mặt phẳng (SCD), gọi M là giao điểm của SO và CD. Trong mặt phẳng (ABCD), gọi N là giao điểm của BM và AC. Khi đó N là điểm chung của hai mặt phẳng (SBO) và (SAC), suy ra SN là giao tuyến của hai mặt phẳng đó.
b) Trong mặt phẳng (SBO) (hay (SBM)), gọi P là giao điểm của SN và BO thì P là giao điểm của BO và (SAC).
> *Hình 4.38*

---
*131*

### 4.6. (H.4.39)

a) Trong mặt phẳng (ABC), gọi G là giao điểm của EF và BC.
Trong mặt phẳng (BCD), gọi H là giao điểm của OG và BD. Khi đó H là một điểm chung của hai mặt phẳng (OEF) và (ABD), suy ra EH là giao tuyến của hai mặt phẳng đó.
b) Trong mặt phẳng (ABD), gọi I là giao điểm (nếu có) của EH và AD. Khi đó I là giao điểm của AD và (OEF).
> *Hình 4.39*

### 4.7. (H.4.40)

a) Trong mặt phẳng (BCD), gọi E là giao điểm của BO và CD thì AE là giao tuyến của hai mặt phẳng (ABO) và (ACD).
b) Trong mặt phẳng (ACD), gọi F là giao điểm của AE và NP thì F là một điểm chung của hai mặt phẳng (ABO) và (MNP), suy ra MF là giao tuyến của hai mặt phẳng đó.
c) Trong mặt phẳng (ABE), gọi G là giao điểm của AO và MF thì G là giao điểm của AO và (MNP).
> *Hình 4.40*

### 4.8. Ba điểm D, E, F cùng thuộc giao tuyến của hai mặt phẳng (ABC) và (A'B'C') nên ba điểm đó thẳng hàng (H.4.41).
> *Hình 4.41*

---
*132*

- 4.9. Ba điểm $C, D, E$ đều thuộc giao tuyến của hai mặt phẳng ($OAB$) và ($Q$) nên ba điểm đó thẳng hàng (H.4.42).
> *Hình 4.42*

- 4.10. Đường cắt là giao tuyến của hai mặt phẳng: mặt phẳng chứa tờ giấy và mặt phẳng tạo bởi hai lối kéo. Do đó đường cắt luôn là đường thẳng.
- 4.11. Vệt màu trên mỗi thành bể là giao tuyến của hai mặt phẳng: mặt phẳng tạo bởi thành bể và mặt nước. Do đó vệt màu luôn là đường thẳng.
- 4.12. Mặt bàn có thể được đỡ cố định bằng khung sát dựa theo tính chất: một mặt phẳng được hoàn toàn xác định khi biết nó chứa hai đường thẳng cắt nhau.
## BÀI 11. HAI ĐƯỜNG THẢNG SONG SONG

- 4.13. a) Trong mặt phẳng ($ABD$) vẽ đường thẳng $MQ // BD$ ($Q \in AD$) thì $Q$ là giao điểm của đường thẳng $AD$ và mặt phẳng ($MNP$) (H.4.43a).
- b) Trong mặt phẳng ($BCD$), gọi $R$ là giao điểm của $NP$ và $BD$. Trong mặt phẳng ($ABD$), gọi $S$ là giao điểm của $MR$ và $AD$. Khi đó $R$ là giao điểm của đường thẳng $AD$ và mặt phẳng ($MNP$) (H.4.43b).
> *Hình 4.43*

---
*133*

- 4.14. a) Trong mặt phẳng (SCD), vẽ $MN // CD$ ($N \in SD$). Giao tuyến của mặt phẳng (MAB) và các mặt của hình chóp là các đường thẳng AB, BM, MN, NA (H.4.44a).
- b) Tương tự câu a (H.4.44b).
> *Hình 4.44*

- 4.15. (H.4.45)
- a) Trong mặt phẳng (SAD), gọi P là giao điểm của AN và DM.
Trong mặt phẳng (NAB), vẽ đường thẳng $d$ đi qua P và song song với AB thì $d$ là giao tuyến cần tìm.
- b) Theo cách dụng thì $d$ song song với AB.
> *Hình 4.45*

- 4.16. (H.4.46) a) Trong mặt phẳng (ABC), gọi E là giao điểm của AN và CM. Trong mặt phẳng (ACD), gọi F là giao điểm của AP và CQ. Đường thẳng EF là giao tuyến của hai mặt phẳng (ANP) và (CMQ).
Vì $MQ$ và $NP$ lần lượt là đường trung bình của các tam giác $ABD$ và $CBD$ nên $MQ // BD // NP$, suy ra $EF // MQ // NP // BD$.
- b) Giao tuyến là đường thẳng qua A và song song với BD.
- c) Giao tuyến là đường thẳng qua C và song song với BD.
- d) Các giao tuyến đều song song với BD nên chúng đối một song song với nhau.
> *Hình 4.46*

---
*134*

4.17. (H.4.47)
Vì $GH$ là đường trung bình của hai tam giác $ACE$ và $BDF$ nên $GH \parallel CE$ và $GH \parallel DF$.
> *Hình 4.47*

4.18. (H.4.48)
a) Vì $E, F$ lần lượt là trọng tâm của các tam giác $SAD, SBC$ nên $\frac{SE}{SM} = \frac{SF}{SN} = \frac{2}{3}$.
Theo định lí Thalès suy ra trong tam giác $SMN$ có $EF \parallel MN$. Vì $MN$ là đường trung bình của hình thang $ABCD$ nên $MN \parallel AB$. Từ đó suy ra $EF \parallel AB$.
b) Trong mặt phẳng ($SAD$), gọi $P$ là giao điểm của $AE$ và $SD$. Trong mặt phẳng ($SBC$), gọi $Q$ là giao điểm của $BF$ và $SC$. Các giao tuyến của mặt phẳng ($AEF$) và các mặt của hình chóp là các đường thẳng $AP, PQ, QB, AB$.
c) Hai mặt phẳng ($AEF$) và ($SCD$) chứa hai đường thẳng song song là $EF$ và $CD$ (cùng song song với $AB$) nên giao tuyến của hai mặt phẳng đó song song với $EF$, tức là $PQ$ song song với $EF$. Vì vậy có hai giao tuyến song song với đường thẳng $EF$ là $AB$ và $PQ$.
> *Hình 4.48*

4.19. a) Áp dụng định lí về ba đường giao tuyến cho ba mặt phẳng ($ABC$), ($ACD$) và ($MNPQ$) (H.4.49).
b) Tương tự câu a.
> *Hình 4.49*

---
*135*

- 4.20. Áp dụng định lí về ba đường giao tuyến cho ba mặt phẳng: mặt sàn nhà, mặt chân tường và mặt phẳng tạo bởi bốn đâu của chân thang. Từ đó suy ra đường thẳng đi qua hai đâu của chân thang trên sàn nhà song song với đường chân tường.
- 4.21. Hai nữa của tờ giấy có thể coi như hai mặt phẳng chứa hai đường thẳng song song là hai mép giấy. Đường nếp gấp chính là giao tuyến của hai mặt phẳng này nên nó song song với hai mép giấy.
## BÀI 12. ĐƯỜNG THẢNG VÀ MẠT PHẢNG SONG SONG

- 4.22. (H.4.50) a) Vì $ABCD$ là hình bình hành nên $CD \parallel AB$, suy ra $CD \parallel (ABEF)$.
- b) Vì $ABEF$ là hình bình hành nên $EF \parallel AB$, suy ra $EF \parallel (ABCD)$.
- c) Vì $CEFD$ là hình bình hành nên $CE \parallel DF$, suy ra $CE \parallel (ADF)$.
- 4.23. (H.4.50) a) Vì $KL$ là đường trung bình của tam giác $BDF$ nên $KL \parallel DF$, suy ra $KL \parallel (ADF)$.
- b) Tương tự câu a.
- 4.24. (H.4.51) Gọi $E, F$ lần lượt là trung điểm của các cạnh $BC, CD$. Vì $G$ là trọng tâm của tam giác $ABC$, nên $A, G, E$ thẳng hàng và $\frac{AG}{AE} = \frac{2}{3}$.
Tương tự có $A, H, F$ thẳng hàng và $\frac{AH}{AF} = \frac{2}{3}$. Do đó $\frac{AG}{AE} = \frac{AH}{AF}$.
Theo định lí Thalès đảo, suy ra tam giác $AEF$ có $GH \parallel EF$, vì vậy $GH \parallel (BCD)$.
> *Hình 4.50*

> *Hình 4.51*

---
*136*

- 4.25. (H.4.52) a) Miets phẳng (SAB) chứa đường thẳng SB song song với (P) nên giao tuyến của hai mặt phẳng đó song song với SB, suy ra $EM // SB$. Tương tự có $EN // SD$.
b) Gọi F, G lần lượt là giao điểm của đường thẳng MN và hai đường thẳng BC, CD. Trong mặt phẳng (SBC), vẽ đường thẳng qua F và song song với SB thì đường thẳng đó là giao tuyến của mặt phẳng (P) và mặt phẳng (SBC). Trong mặt phẳng (SCD), vẽ đường thẳng qua G và song song với SD thì đường thẳng đó là giao tuyến của mặt phẳng (P) và mặt phẳng (SCD).
> *Hình 4.52*

- 4.26. (H.4.53) a) Miets phẳng (SAC) chứa đường thẳng SC song song với mặt phẳng (P) nên giao tuyến của hai mặt phẳng (SAC) và (P) song song với SC. Do đó, trong mặt phẳng (SAC), vẽ đường thẳng $EF // SC$ ($F \in AC$) thì $EF$ là giao tuyến của hai mặt phẳng (P) và (SAC). Điểm F là điểm chung của mặt phẳng (P) và mặt phẳng (ABCD).
b) Trong mặt phẳng (ABCD), vẽ đường thẳng MN qua F và song song với AB ($M \in AD, N \in BC$) thì MN là giao tuyến của (P) và mặt phẳng (ABCD).
c) Trong mặt phẳng (SAB), vẽ đường thẳng $EG // AB$ ($G \in SB$) thì $EG$ là giao tuyến của hai mặt phẳng (P) và (SAB). Các giao tuyến của (P) và các mặt của hình chóp là $EG, MN, EM, GN$.
> *Hình 4.53*

- 4.27. (H.4.54) Gọi (P) là mặt tường và (Q) là mặt bảng. Gọi a là mép dưới của bảng và b là mép trên thì b nằm trong (P). Vì bảng có dạng hình chữ nhật nên $a // b$, do đó $a // (P)$, tức là mép dưới của bảng song song với mặt tường. giải thích tương tự suy ra mép trên của bảng song song với mặt đất.
> *Hình 4.54*

---
*137*

- 4.28. (H.4.55) Gọi hai đâu của hai thanh sắt trên mặt đất là $A, B$ và hai đâu tương ứng còn lại là $M, N$ thì $AM // BN$ và $AM = BN$, suy ra $ABNM$ là hình bình hành. Vì vậy $MN // AB$ và do đó dây phơi (nối hai điểm $M, N$) song song với mặt đất (chứa đường thẳng $AB$).
> *Hình 4.55*

## BÀI 13. HAI MẠT PHẢNG SONG SONG

- 4.29. (H.4.56) a) Vì $a // d$ nên $a // mp(c, d)$. Vì $ABCD$ là hình bình hành nên $AB // CD$, suy ra $AB // mp(c, d)$. Miets phẳng $mp(a, b)$ chứa hai đường thẳng cắt nhau là $a$ và $AB$ cùng song song với $mp(c, d)$ nên mặt phẳng $mp(a, b)$ song song với mặt phẳng $mp(c, d)$.
- b) Chứng minh tương tự câu a.
- c) Vì mặt phẳng $mp(a, b)$ song song với mặt phẳng $mp(c, d)$ nên giao tuyến của mặt phẳng $(A'B'C'D')$ với hai mặt phẳng đó song song với nhau, tức là $A'B' // C'D'$. Lập luận tương tự có $A'D' // B'C'$, suy ra tứ giác $A'B'C'D'$ là hình bình hành.
> *Hình 4.56*

- 4.30. (H.4.57)
- a) Trong mặt phẳng $(BCD)$, vẽ đường thẳng qua $O$ và song song với $BD$ cắt các cạnh $BC, CD$ lần lượt tại $E, F$. Khi đó $EF$ là giao tuyến của mặt phẳng $(P)$ và mặt phẳng $(BCD)$.
- b) Trong mặt phẳng $(ABC)$, vẽ $EG // AB$ ($G \in AC$) thì $EG$ là giao tuyến của mặt phẳng $(P)$ và mặt phẳng $(ABC)$. Khi đó $FG$ là giao tuyến của mặt phẳng $(P)$ và mặt phẳng $(ACD)$.
> *Hình 4.57*

---
*138*

4.31. (H.4.58)
a) Trong mặt phẳng ($SAB$), vẽ $EF \parallel AB$ ($F \in SB$).
Trong mặt phẳng ($SBC$), vẽ $FG \parallel BC$ ($G \in SC$).
Trong mặt phẳng ($SCD$), vẽ $GH \parallel CD$ ($H \in SD$).
Các giao tuyến cần tìm là các đường thẳng $EF, FG, GH, HE$.
b) Hình tạo bởi các giao tuyến là hình bình hành $EFGH$.
> *Hình 4.58*

4.32. (H.4.59) Giả sử $AB \parallel CD$.
Các mặt $ABB'A'$ và $CDD'C'$ của hình lăng trụ là hình bình hành nên $AB \parallel A'B'$ và $CD \parallel C'D'$. Vì vậy ta có $A'B' \parallel C'D'$, tức là tứ giác $A'B'C'D'$ là hình thang.
> *Hình 4.59*

4.33. (H.4.60) Các đường thẳng $AB, CD, EF$ đối một song song với nhau. Hai mặt phẳng ($ADF$) và ($BCE$) song song với nhau (xem SGK,�Bài 14, Ví dụ 1). Do đó $ADF.BCE$ là hình lăng trụ tam giác.
> *Hình 4.60*

4.34. (H.4.61) Vì hai mặt ($ABCD$) và ($A'B'C'D'$) của hình hộp song song với nhau nên giao tuyến của mặt phẳng ($EFGH$) và hai mặt phẳng đó song song với nhau, tức là $EF \parallel HG$. Tương tự có $EH \parallel FG$ nên tứ giác $EFGH$ là hình bình hành.
> *Hình 4.61*

---
*139*

- 4.35. (H.4.62) a) Gọi E là giao điểm của $AB'$ và $A'B$; F là giao điểm của $CD'$ và $C'D$. Đường thẳng $EF$ là giao tuyến của hai mặt phẳng ($ADC'B'$) và ($A'D'CB$).
- b) Hai mặt phẳng ($ADC'B'$) và ($A'D'CB$) chứa hai đường thẳng song song là $AD$ và $BC$ nên giao tuyến $EF$ của hai mặt phẳng đó song song với $AD$.
- c) Tứ giác $ABCD$ và $BCC'B'$ là hình bình hành nên $AD \parallel BC$, $AD = BC$ và $BC \parallel B'C'$, $BC = B'C'$. Do đó $AD \parallel B'C'$ và $AD = B'C'$, suy ra $ADC'B'$ là hình bình hành. Vì $E$ và $F$ lần lượt là trung điểm của $AB'$ và $C'D$ nên $EF$ đi qua trung điểm của $AC'$. Vì các đường chéo của hình cùng đi qua trung điểm của mỗi đường nên đường thẳng $EF$ đi qua trung điểm của các đường chéo đó.
- 4.36. (H.4.63) a) Theo bài tập 4.35c thì tứ giác $ADC'B'$ là hình bình hành, do đó $AB' \parallel C'D$.
- b) Từ câu a suy ra $AB' \parallel (C'BD)$. Chứng minh tương tự có $AD' \parallel BC'$ nên $AD' \parallel (C'BD)$. Miets phẳng ($AB'D'$) có hai đường thẳng cắt nhau $AB'$ và $AD'$ cùng song song với mặt phẳng ($C'BD$) nên hai mặt phẳng ($AB'D'$) và ($C'BD$) song song với nhau.
- 4.37. Áp dụng định lí Thalès tính được $B'C' = 9$.
- 4.38. (H.4.64) a) Áp dụng định lí Thalès cho ba mặt phẳng ($ABCD$), ($MNPQ$), ($A'B'C'D'$) và hai cát tuyến $AA'$ và $DB'$ suy ra $\frac{AM}{MA'} = \frac{DO}{OB'}$. Vì $O$ là trung điểm của $DB'$ nên $M$ là trung điểm của $AA'$. Chứng minh tương tự với các điểm $N, P, Q$.
- b) Vì $M, N$ lần lượt là trung điểm của các cạnh $AA', BB'$ nên $MN \parallel AB$ và $MN = AB$.
Tương tự $PQ \parallel CD$ và $PQ = CD$.
Vì $AB \parallel CD$ và $AB = CD$ nên $MN \parallel PQ$ và $MN = PQ$, suy ra $MNPQ$ là hình bình hành. Vì các đường thẳng $AM, BN, CP, DQ$ đối một song song nên suy ra $ABCD.MNPQ$ là hình.
> *Hình 4.62*

> *Hình 4.63*

> *Hình 4.64*

---
*140*

- 4.39. Khi Thuý cắt bánh thì lANA dao di chuyển tạo thành một mặt phẳng cắt hai mặt trên và dưới của chi� bánh. Vì mặt trên và mặt dưới của chi� bánh song song với nhau nên các vết cắt (chính là giao tuyến của mặt phẳng cắt và hai mặt bánh) song song với nhau.
- 4.40. Hoàng nói sai. Theo định lí Thalès trong không gian thì độ dài của phần ống bị ước bằng $\frac{1}{2}$ độ dài của toàn bộ ống hút. (Xem thêm bài 13, Vận dụng 2).
## BÀI 14. PHÉP CHIẾU SONG SONG

- 4.41. (H.4.65) a) Trong mặt phẳng ($BCC'B'$) vẽ $MM' // BB' (M' \in B'C')$ thì $M'$ là hình chiếu của $M$ qua phép chiếu đã cho.
b) Vì $AA' // BB' // CC'$ nên $B', C'$ lần lượt là hình chiếu của $B, C$ lên mặt phẳng ($A'B'C'$) theo phương chiếu $AA'$. Theo tính chất của phép chiếu
song song suy ra $\frac{M'B'}{M'C'} = \frac{MB}{MC} = 2$.
> *Hình 4.65*

- 4.42. (H.4.66) Qua phép chiếu lên mặt phẳng ($A'B'C'D'$) theo phương $AA'$, các điểm $A, B, C, D, O$ lần lượt có hình chiếu là $A', B', C', D', O'$. Vì phép chiếu song song bảo toàn tính thẳng hàng của các điểm và $O$ nằm giữa $A$ và $C$ nên $O'$ nằm giữa $A'$ và $C'$. Tương tự suy ra $O'$ nằm giữa $B'$ và $D'$. Vì $O'$ là giao điểm của $A'C'$ và $B'D'$.
> *Hình 4.66*

- 4.43. (H.4.67) a) Trong mặt phẳng ($ABCD$), gọi $E$ là giao điểm của $AB$ và $CD$. Khi đó $SE$ là giao tuyến của hai mặt phẳng ($SAB$) và ($SCD$).
b) Trong mặt phẳng ($SAB$), vẽ đường thẳng qua $A$ và song song với $SB$ cắt $SE$ tại $A'$. Khi đó $A'$ là hình chiếu của điểm $A$ qua phép chiếu đã cho.
> *Hình 4.67*

---
*141*

- 4.44. (H.4.68) a) Vì đường thẳng $MN$ là phương chiếu nên hình chiếu $M'$ của $M$ trùng với hình chiếu $N'$ của $N$.
- b) Vì $M$ là trung điểm của $AB$ nên theo tính chất của phép chiếu song song suy ra $M'$ là trung điểm của $A'B'$. Tương tự có $N'$ là trung điểm của $C'D'$. Vì $M'$ trùng $N'$ nên tứ giác tạo bởi bốn điểm $A', B', C', D'$ có các đường chéo đi qua trung điểm của mỗi đường, suy ra tứ giác đó là hình bình hành.
> *Hình 4.68*

- 4.45. Học sinh tự thực hiện. Đáy của hình chóp cần có hình biểu diễn là hình bình hành.
- 4.46. Hình 4.31c.
- 4.47. Gọi $d$ là đường thẳng song song với ba chiếc gây và ($P$) là mặt sàn. Khi đó ba đâu gây trên sàn chính là hình chiếu của ba đâu gây trên tường qua phép chiếu lên mặt phẳng ($P$) theo phương $d$. Vì phép chiếu song song bảo toàn tính thẳng hàng của các điểm nên nếu ba đâu gây trên tường thẳng hàng thì ba đâu gây trên sàn cũng thẳng hàng.
## BÀI TẬP CUỐI CHƯƠNG IV

## A. TRẮC NGHIỆM

- 4.48. D.
- 4.49. D.
- 4.50. A.
- 4.51. B.
- 4.52. B.
- 4.53. C.
- 4.54. A.
- 4.55. D.
- 4.56. B.
## B. TỰ LUẬN

- 4.57. (H.4.69) a) Gọi $O$ là giao điểm của hai đường thẳng $AD$ và $BE$ thì $SO$ là giao tuyến của hai mặt phẳng ($SAD$) và ($SBE$).
- b) Vì $AB \parallel DE$ nên giao tuyến của hai mặt phẳng ($SAB$) và ($SDE$) là đường thẳng $m$ đi qua $S$ và song song với $AB$.
- c) Gọi $d$ là giao tuyến của hai mặt phẳng ($SAE$) và ($SBC$) thì $d \parallel AE$. Vì $d$ nằm trong mặt phẳng ($SBC$) nên $AE \parallel (SBC)$. Miets phẳng ($SBC$) song song với đường thẳng $AE$ nằm trong mặt phẳng ($ABCDE$) nên giao tuyến $BC$ của hai mặt phẳng đó song song với $AE$.
> *Hình 4.69*

---
*142*

- 4.58. (H.4.70) a) Vì $NP$ là đường trung bình của tam giác $ABC$ nên $BC \parallel NP$, suy ra $BC \parallel (MNP)$.
b) Trong mặt phẳng ($ABB'A'$) gọi $E$ là giao điểm của $MN$ và $A'B'$. Trong mặt phẳng ($ACC'A'$) gọi $F$ là giao điểm của $MP$ và $A'C'$. Khi đó $EF$ là giao tuyến của hai mặt phẳng ($MNP$) và ($A'B'C'$).
c) Vì $NP \parallel BC$ và $BC \parallel B'C'$ nên $NP \parallel B'C'$, suy ra $NP \parallel (A'B'C')$. Miets phẳng ($MNP$) chứa đường thẳng $NP$ song song với mặt phẳng ($A'B'C'$) nên giao tuyến $d$ của hai mặt phẳng đó song song với $B'C'$, suy ra $d \parallel NP$.
> *Hình 4.70*

- 4.59. (H.4.71) a) Giao tuyến là đường thẳng $m$ qua $S$ và song song với $AB$.
b) Miets phẳng ($P$) chứa đường thẳng $AD$ song song với mặt phẳng ($SBC$) nên giao tuyến $EF$ của hai mặt phẳng đó song song với $AD$.
Vậy tứ giác $AEFD$ là hình thang.
c) Trong mặt phẳng ($AEFD$) gọi $L$ là giao điểm của hai đường thẳng $AF$ và $DE$.
Trong mặt phẳng ($SBC$) gọi $K$ là giao điểm của hai đường thẳng $BF$ và $CE$.
Giao tuyến của hai mặt phẳng ($ECD$) và ($FAB$) là đường thẳng $KL$.
d) Hai mặt phẳng ($ECD$) và ($FAB$) lần lượt chứa hai đường thẳng song song là $CD$ và $AB$ nên giao tuyến $KL$ của hai mặt phẳng đó song song với $AB$. Do đó $KL$ song song với $m$.
> *Hình 4.71*

- 4.60. (H.4.72) a) Trong mặt phẳng ($SAD$) gọi $E$ là giao điểm của $AO$ và $SD$ thì $E$ là giao điểm của $AO$ và mặt phẳng ($SCD$).
b) Trong mặt phẳng ($SAD$) gọi $F$ là giao điểm của $SO$ và $AD$. Trong hình thang $ABCD$, đường thẳng $AC$ cắt $BF$ tại $G$. Khi đó $SG$ là giao tuyến của hai mặt phẳng ($SBO$) và ($SAC$).
c) Trong mặt phẳng ($SBO$) gọi $H$ là giao điểm của $BO$ và $SG$ thì $H$ là giao điểm của đường thẳng $BO$ và mặt phẳng ($SAC$).
> *Hình 4.72*

---
*143*

- 4.61. (H.4.73) a) Vì $M, M'$ lần lượt là trung điểm của hai cạnh $AB, A'B'$ của hình bình hành $ABB'A'$ nên $MM' // AA'$ và $MM' = AA'$.
Tương tự $NN' // DD'$ và $NN' = DD'$.
Tứ giác $ADD'A'$ là hình bình hành nên $AA' // DD'$ và $AA' = DD'$. Vì vậy $MM' // NN'$ và $MM' = NN'$, suy ra bốn điểm $M, N, M', N'$ đồng phẳng và tứ giác $MNN'M'$ là hình bình hành.
b) Trong mặt phẳng ($ABCD$) gọi $P$ là giao điểm của hai đường thẳng $MN$ và $BC$. Khi đó giao tuyến của hai mặt phẳng ($MNN'M'$) và ($BCC'B'$) là đường thẳng $d$ đi qua $P$ và song song với $BB'$.
> *Hình 4.73*

- 4.62. (H.4.74) Vì $M, N$ lần lượt là trung điểm của hai cạnh $AA', BB'$ của hình bình hành $ABB'A'$ nên $MN // AB$, suy ra $MN // (ABCD)$.
Tương tự $NP // (ABCD)$, do đó $(MNP) // (ABCD)$.
Lập luận tương tự suy ra $(NPQ) // (ABCD)$.
Qua $N$ có hai mặt phẳng ($MNP$) và ($NPQ$) cùng song song với mặt phẳng ($ABCD$) nên hai mặt phẳng ($MNP$) và ($NPQ$) trùng nhau, tức là bốn điểm $M, N, P, Q$ đồng phẳng.
> *Hình 4.74*

- 4.63. Áp dụng định lí ba đường giao tuyến cho ba mặt phẳng gồm: mặt đất, mặt tường và mặt kính. Khi đó ba giao tuyến là mép chân tường và hai mép kính $AB, CD$. Vì $AB$ không song song với $CD$ nên ba giao tuyến đồng quy, vì vậy không thể đặt tấm kính sao cho mép $CD$ song song với đường chân tường.
Có thể đặt tấm kính sao cho mép kính $BC$ nằm trên tường và mép kính $AD$ nằm trên mặt đất. Khi đó cả hai mép kính đều song song với đường chân tường.
---
*144*

CHƯƠNG V. GIỚI HẠN. HÀM SỐ LIÊN TỤC
## BÀI 15. GIỚI HẠN CỦA DÃY SỐ

$$
5.1. \text{a) } \lim_{n \to +\infty} \frac{n^2 + 1}{2n^2 + n + 2} = \lim_{n \to +\infty} \frac{1 + \frac{1}{n^2}}{2 + \frac{1}{n} + \frac{2}{n^2}} = \frac{1}{2}.
$$

$$
\text{b) } \lim_{n \to +\infty} \frac{2^n + 3}{1 + 3^n} = \lim_{n \to +\infty} \frac{\left(\frac{2}{3}\right)^n + \left(\frac{1}{3}\right)^{n-1}}{\left(\frac{1}{3}\right)^n + 1} = 0.
$$

$$
5.2. \text{a) } \lim_{n \to +\infty} \left(\sqrt{n^2 + 2n} - n - 2\right) = \lim_{n \to +\infty} \frac{-2n - 4}{\sqrt{n^2 + 2n} + n + 2} \\ = \lim_{n \to +\infty} \frac{-2 - \frac{4}{n}}{\sqrt{1 + \frac{2}{n}} + 1 + \frac{2}{n}} = -1.
$$

$$
\text{b) } \lim_{n \to +\infty} \left(2 + n^2 - \sqrt{n^4 + 1}\right) = \lim_{n \to +\infty} \frac{4n^2 + 3}{2 + n^2 + \sqrt{n^4 + 1}} \\ = \lim_{n \to +\infty} \frac{4 + \frac{3}{n^2}}{\frac{2}{n^2} + 1 + \sqrt{1 + \frac{1}{n^4}}} = 2.
$$

$$
\text{c) } \lim_{n \to +\infty} \left(\sqrt{n^2 - n + 2} + n\right) = \lim_{n \to +\infty} n \left(\sqrt{1 - \frac{1}{n} + \frac{2}{n^2}} + 1\right) = +\infty.
$$

$$
\text{d) } \lim_{n \to +\infty} \left(3n - \sqrt{4n^2 + 1}\right) = \lim_{n \to +\infty} n \left(3 - \sqrt{4 + \frac{1}{n^2}}\right) = +\infty.
$$

---
*145*

$$
5.3. \text{Ta có } u_n = \frac{1+a+a^2+\cdots+a^n}{1+b+b^2+\cdots+b^n} = \frac{\frac{1-a^{n+1}}{1-a}}{\frac{1-b^{n+1}}{1-b}} = \frac{1-b}{1-a} \cdot \frac{1-a^{n+1}}{1-b^{n+1}}.
$$

$$
\text{Do đó } \lim_{n \to +\infty} u_n = \frac{1-b}{1-a}.
$$

$$
5.4. \text{Ta có } \lim_{n \to +\infty} \frac{1+3+5+\cdots+(2n-1)}{n^2+2n} = \lim_{n \to +\infty} \frac{n^2}{n^2+2n} = 1.
$$

5.5. Ta thấy $S$ là tổng của cấp số nhân lùi vô hạn ($u_n$) với $u_1 = -1$ và $q = -\frac{1}{5}$.
Do đó
$$
S = \frac{-1}{1 + \frac{1}{5}} = -\frac{5}{6}.
$$

$$
5.6. \text{a) } 1,(03) = 1 + \frac{3}{100} + \frac{3}{100^2} + \cdots + \frac{3}{100^n} + \cdots = 1 + \frac{\frac{3}{100}}{1 - \frac{1}{100}} = 1\frac{3}{99} = \frac{102}{99}.
$$

$$
\text{b) } 3,(23) = 3 + \frac{23}{100} + \frac{23}{100^2} + \cdots + \frac{23}{100^n} + \cdots = 3 + \frac{\frac{23}{100}}{1 - \frac{1}{100}} = 3\frac{23}{99} = \frac{320}{99}.
$$

$$
5.7. \text{Ta có } |u_n| = \frac{|\cos n|}{n^2} \le \frac{1}{n^2}. \text{ Do } \frac{1}{n^2} \to 0 \text{ khi } n \to +\infty \text{ nên } \lim_{n \to +\infty} u_n = 0.
$$

5.8. Theo cách xác định tam giác $A_2B_2C_2$, ta có $s_2 = \frac{1}{4}s_1$. Tương tự, $s_3 = \frac{1}{4}s_2, \dots$,
$$
s_n = \frac{1}{4}s_{n-1}. \text{ Vậy } s_n = \left(\frac{1}{4}\right)^{n-1}s_1 = 3\left(\frac{1}{4}\right)^{n-1}.
$$

$$
\text{Từ đó } s_1 + s_2 + \cdots + s_n + \cdots = \frac{3}{1 - \frac{1}{4}} = 4.
$$

$$
5.9. \text{Ta có } v_n = \frac{2}{3^n}. \text{ Do vậy } v_1 + v_2 + \cdots + v_n = 2\left(\frac{1 - \frac{1}{3^{n+1}}}{1 - \frac{1}{3}}\right) = 3\left(1 - \frac{1}{3^{n+1}}\right).
$$

---
*146*

Mặt khác
$$
v_1 + v_2 + \cdots + v_n = (u_2 - u_1) + (u_3 - u_2) + \cdots + (u_{n+1} - u_n) = u_{n+1} - u_1 = u_{n+1} - 2.
$$

$$
\text{Vậy } u_n = 3\left(1 - \frac{1}{3^n}\right) + 2 \text{ và } \lim_{n \to +\infty} u_n = 5.
$$

$$
5.10. \text{ Ta có } \lim_{n \to +\infty} \left( u_n - \frac{n}{n+1} \right) = \lim_{n \to +\infty} (u_n - 1) = 0. \text{ Vì vậy } \lim_{n \to +\infty} u_n = 1.
$$

## BÀI 16. GIỚI HẠN CỦA HÀM SỐ

$$
5.11. \lim_{x \to 1^+} f(x) = \lim_{x \to 1^-} f(x) = 1. \text{ Hàm số } f(x) \text{ có giới hạn khi } x \to 1.
$$

$$
5.12. \text{ a) } \lim_{x \to 2} \frac{\sqrt{4x + 1} - 3}{x - 2} = \lim_{x \to 2} \frac{4x - 8}{(x - 2)(\sqrt{4x + 1} + 3)} = \lim_{x \to 2} \frac{4}{\sqrt{4x + 1} + 3} = \frac{2}{3}.
$$

$$
\begin{aligned} \text{b) } \lim_{x \to 1} \frac{x^3 + x^2 + x - 3}{x^3 - 1} &= \lim_{x \to 1} \frac{(x^3 - 1) + (x^2 - 1) + (x - 1)}{x^3 - 1} \\ &= \lim_{x \to 1} \frac{(x^2 + x + 1) + (x + 1) + 1}{x^2 + x + 1} = 2. \end{aligned}
$$

$$
\text{c) } \lim_{x \to 2^+} \frac{x^2 - 5x + 6}{(x - 2)^2} = \lim_{x \to 2^+} \frac{(x - 2)(x - 3)}{(x - 2)^2} = \lim_{x \to 2^+} \frac{x - 3}{x - 2} = -\infty.
$$

$$
\text{d) } \lim_{x \to 0^-} \frac{x^2 + x - 2}{x} = +\infty.
$$

$$
5.13. \text{ Theo cách xác định hàm số } f(x), \text{ ta có } \lim_{x \to 3^+} f(x) = 9 + 3a \text{ và } \lim_{x \to 3^-} f(x) = 28. \text{ Hàm số này có giới hạn khi } x \to 3 \text{ nếu } 9 + 3a = 28, \text{ hay } a = \frac{19}{3}.
$$

$$
5.14. \text{ Do } x = 1 \text{ là nghiệm của mẫu số nên ta phải có } 2x^2 - ax + 1 = 0 \text{ với } x = 1.
$$

$$
\text{Tức là } a = 3. \text{ Khi đó } \lim_{x \to 1} \frac{2x^2 - 3x + 1}{x^2 - 3x + 2} = \lim_{x \to 1} \frac{2x - 1}{x - 2} = -1. \text{ Vì vậy } b = -1.
$$

---
*147*

$$
5.15. \text{a) } \lim_{x \to +\infty} f(x) = \lim_{x \to +\infty} \sqrt{1 - \frac{1}{x} + \frac{2}{x^2}} = 1.
$$

$$
\text{b) } \lim_{x \to -\infty} f(x) = -\lim_{x \to -\infty} \sqrt{1 - \frac{1}{x} + \frac{2}{x^2}} = -1.
$$

$$
5.16. \lim_{x \to +\infty} (1-x)(1-x^2)(1-x^3) = \lim_{x \to +\infty} x^6 \left(\frac{1}{x} - 1\right) \left(\frac{1}{x^2} - 1\right) \left(\frac{1}{x^3} - 1\right) = -\infty.
$$

$$
5.17. \text{Ta có } g(x) = \frac{2x + 1}{\sqrt{x^2 + 2x} + \sqrt{x^2 - 1}} - 2m = \frac{2 + \frac{1}{x}}{\sqrt{1 + \frac{2}{x}} + \sqrt{1 - \frac{1}{x^2}}} - 2m.
$$

$$
\text{Do đó } \lim_{x \to +\infty} g(x) = 1 - 2m = 0. \text{ Vậy } m = \frac{1}{2}.
$$

$$
5.18. \text{Ta có } \lim_{x \to -\infty} [(m-x)(mx+1)] = \lim_{x \to -\infty} x^2 \left(\frac{m}{x} - 1\right) \left(m + \frac{1}{x}\right) = -\infty.
$$

$$
\text{Do } \lim_{x \to -\infty} \left(\frac{m}{x} - 1\right) \left(m + \frac{1}{x}\right) = -m \text{ nên ta phải có } m > 0.
$$

$$
5.19. \text{Lấy dãy số } (x_n) \text{ bất kì sao cho } x_n \to +\infty. \text{ Khi đó}
$$

$$
|f(x_n)| = \frac{\sin^2 x_n}{x_n^2} \le \frac{1}{x_n^2} \to 0 \text{ khi } n \to +\infty.
$$

$$
\text{Vậy } \lim_{n \to +\infty} f(x_n) = 0. \text{ Từ đó } \lim_{x \to +\infty} f(x) = 0.
$$

$$
5.20. \text{a) } f(x) = \frac{C(x)}{x} = \frac{2x + 55}{x}.
$$

$$
\text{b) } \lim_{x \to +\infty} f(x) = 2. \text{ Khi số lượng sản phẩm sản xuất được càng lớn thì chi phí trung bình để sản xuất một đơn vị sản phẩm càng gần với 2 (triệu đồng).}
$$

## BÀI 17. HÀM SỐ LIÊN TỤC

$$
5.21. \text{Do hàm số } g(x) \text{ liên tục tại } x = 1 \text{ nên hàm số } f(x) = \frac{g(x)}{x} \text{ cũng liên tục tại } x = 1.
$$

---
*148*

- 5.22. Theo cách xác định hàm số $f(x)$, ta có $f(1) = 3 = \lim_{x \to 1^-} f(x)$ và $f(2) = 5 = \lim_{x \to 2^+} f(x)$. , $\lim_{x \to 1^+} f(x) = a + b$, $\lim_{x \to 2^-} f(x) = 2a + b$. Vậy hàm số $f(x)$ liên tục tại $x = 1$ và $x = 2$ khi và chỉ khi $a + b = 3, 2a + b = 5$. Từ đó, $a = 2, b = 1$.
- 5.23. Ta có $f(1) = m + 1 = \lim_{x \to 1^+} f(x)$, $\lim_{x \to 1^-} f(x) = \lim_{x \to 1} \frac{x^2 - 1}{x - 1} = 2$. Vậy hàm số liên tục tại $x = 1$ khi và chỉ khi $m = 1$.
- 5.24. a) Hàm số $f(x) = \frac{x^3 + x + 1}{x^2 - 3x + 2}$ liên tục trên $(-\infty; 1) \cup (1; 2) \cup (2; +\infty)$.
- b) Hàm số $g(x) = \frac{\cos x}{x^2 + 3x - 4}$ liên tục trên $(-\infty; -4) \cup (-4; 1) \cup (1; +\infty)$.
- 5.25. a) Hàm số $f(x) = x^2 - \sqrt{x + 1}$ liên tục trên đoạn $[1; 2]$. $f(1) = 1 - \sqrt{2} < 0, f(2) = 4 - \sqrt{2} > 0$. Do đó, theo tính chất của hàm liên tục, tồn tại điểm $c \in (1; 2)$ sao cho $f(c) = 0$.
- b) Hàm số $g(x) = \cos x - x$ liên tục trên đoạn $[0; 1]$, $g(0) = 1 > 0$, $g(1) = \cos 1 - 1 < 0$. Do vậy tồn tại điểm $d \in (0; 1)$ sao cho $g(d) = 0$.
## BÀI TẬP CUỐI CHƯƠNG V

## A. TRẮC NGHIỆM

- 5.26. C.
- 5.27. C.
- 5.28. B.
- 5.29. C.
- 5.30. B.
- 5.31. C.
- 5.32. A.
- 5.33. C.
- 5.34. D.
- 5.35. D.
- 5.36. C.
- 5.37. C.
- 5.38. D.
- 5.39. A.
- 5.40. B.
## B. TỰ LUẬN

- 5.41. Đặt $v_n = \frac{u_n}{n + 1}$, ta có $|v_n| \le \frac{1}{n + 1}$. Vậy $\lim_{n \to +\infty} v_n = 0$.
---
*149*

$$
5.42. u_n = \frac{n\sqrt{1+2+\cdots+n}}{2n^2+3} = \frac{n\sqrt{n(n+1)}}{\sqrt{2}(2n^2+3)}.
$$

Từ đó, ta có $\lim_{n \to +\infty} u_n = \frac{1}{2\sqrt{2}}$.
5.43. Viết các số thập phân vô hạn tuần hoàn dưới dạng phân số
$$
\text{a) } -0.(31) = -\left[ \frac{31}{100} + \frac{31}{100^2} + \cdots + \frac{31}{100^n} + \cdots \right] = -\frac{31}{99}.
$$

$$
\text{b) } 2.(121) = 2 + \frac{121}{1000} + \frac{121}{1000^2} + \cdots + \frac{121}{1000^n} + \cdots = 2\frac{121}{999} = \frac{2119}{999}.
$$

$$
5.44. \text{Cạnh của hình vuông } H_2 \text{ là } a_2 = \sqrt{\left(\frac{a}{4}\right)^2 + \left(\frac{3a}{4}\right)^2} = \sqrt{\frac{5}{8}}a.
$$

$$
\text{Khi đó } s_2 = \frac{5}{8}a^2 = \frac{5}{8}s_1.
$$

$$
\text{Lí luận tương tự, ta có } s_3 = \frac{5}{8}s_2, \dots, s_n = \frac{5}{8}s_{n-1} = \left(\frac{5}{8}\right)^{n-1}a^2. \text{ Từ đó}
$$

$$
T = s_1 + s_2 + \cdots + s_n + \cdots = a^2 \left[ 1 + \frac{5}{8} + \left(\frac{5}{8}\right)^2 + \cdots + \left(\frac{5}{8}\right)^{n-1} + \cdots \right] = \frac{8a^2}{3}.
$$

$$
5.45. \text{Ta có } \lim_{x \to +\infty} \left( \frac{2x^2 + 1}{x^2 + 2x + 3} + a^2 + 3a \right) = 2 + a^2 + 3a = 0.
$$

$$
\text{Do đó } a = -1 \text{ hoặc } a = -2.
$$

$$
5.46. \text{a) } \lim_{x \to -\infty} \frac{x(x+1)(2x-1)}{5x^3 + x + 7} = \frac{2}{5}.
$$

$$
\text{b) } \lim_{x \to -\infty} (x^3 - 1)(2 - x^5) = \lim_{x \to -\infty} x^8 \left(1 - \frac{1}{x^3}\right) \left(\frac{2}{x^5} - 1\right) = -\infty.
$$

$$
\text{c) } \lim_{x \to +\infty} \left( \sqrt[3]{x^3 + x^2 + 1} - x \right) = \lim_{x \to +\infty} \frac{x^2 + 1}{\sqrt[3]{(x^3 + x^2 + 1)^2} + x\sqrt[3]{x^3 + x^2 + 1} + x^2} = \frac{1}{3}.
$$

5.47. Ta có
$$
\begin{aligned} \lim_{x \to -\infty} (1-x)(1-2x)\cdots(1-2018x) \\ = \lim_{x \to -\infty} x^{2018} \left(\frac{1}{x}-1\right)\left(\frac{1}{x}-2\right)\cdots\left(\frac{1}{x}-2018\right) = +\infty. \end{aligned}
$$

---
*150*

5.48. Đặt $f(x) = \frac{\sin x}{x}$. Khi đó
$$
\text{a) } \lim_{x \to 0} \frac{\sin x}{x^3} = \lim_{x \to 0} \frac{f(x)}{x^2} = +\infty.
$$

$$
\text{b) } \lim_{x \to 0^+} \frac{\sin x}{x^2} = \lim_{x \to 0^+} \frac{f(x)}{x} = +\infty.
$$

$$
\text{c) } \lim_{x \to 0^-} \frac{\sin x}{x^2} = \lim_{x \to 0^-} \frac{f(x)}{x} = -\infty.
$$

$$
5.49. \lim_{x \to 0} x \sin \frac{1}{x} = 0.
$$

Thật vậy, đặt $f(x) = x \sin \frac{1}{x}$. Lấy dãy số $(x_n)$ bất kì thoả mãn $x_n \to 0$.
$$
\text{Khi đó } |f(x_n)| = |x_n| \left| \sin \frac{1}{x_n} \right| \le |x_n| \to 0.
$$

$$
\text{Vậy } \lim_{n \to +\infty} f(x_n) = 0.
$$

$$
5.50. \text{Ta có } \lim_{x \to 0} f(x) = 2. \text{ Vậy } f(0) = 2.
$$

$$
5.51. \text{a) } f(-1) \cdot f(1) = -1 < 0.
$$

$$
\text{b) Vì } f(0) = 2 \neq 0 \text{ và } f(x) = \frac{1}{x} \neq 0 \text{ với mọi } x \in (-1; 1) \setminus \{0\} \text{ nên phương trình } f(x) = 0 \text{ không có nghiệm thuộc khoảng } (-1; 1).
$$

$$
\text{c) Từ kết quả câu b, suy ra hàm số } f(x) \text{ không liên tục trên đoạn } [-1; 1].
$$

$$
5.52. \text{a) } f(x) = \begin{cases} 30 & \text{nếu } 0 < x \le 1 \\ 10 + 20x & \text{nếu } x > 1. \end{cases}
$$

$$
\text{b) Hàm số này liên tục trên khoảng } (0; +\infty).
$$

---
*151*

Nhà xuất bản Giáo dục Việt Nam xin trân trọng cảm các tác giả có tác phẩm, tư liệu được sử dụng, trích dẫn trong cuốn sách này.
## Chịu trách nhiệm xuất bản

Tổng Giám đốc HOÀNG LÊ BÁCH
## Chịu trách nhiệm nội dung

Tổng biên tập PHẠM VỊNH THÁI
Biên tập nội dung: HOÀNG VIỆT – VỮ THỊ VÂN
Thiết kế sách: PHẠM NGỌC THÀNH
Trình bày bìa: NGUYỂN BÍCH LA
Sửa bản in: PHAN THỊ THANH BÌNH – PHẠM THỊ TÌNH – TRẦN THU HÀ
Chế bản: CÔNG TY CỔ PHẦN DỊCH VỤ XUẤT BẢN GIÁO DỤC HÀ NỘI
## Bản quyền thuộc Nhà xuất bản Giáo dục Việt Nam

Tất cả các phần của nội dung cuốn sách này đều không được sao chép, lưu trữ, chuyển thể dưới bất kì hình thức nào khi chưa có sự cho phép bằng văn bản của Nhà xuất bản Giáo dục Việt Nam.
## BÀI TẬP TOÁN 11 – Tập một

Mã số: G1BHYT001H23
In ......... cuốn (QĐ ......... SLK), khô 17 × 24cm.
In tại Công ty cổ phần in ....................................
Số ĐKXB: 8-2023/CXBIPH/29-2097/GD
Số QĐXB: ............ / QĐ-GD ngày ... tháng ... năm 2023
In xong và nộp lưu chiếu tháng ....... năm 2023
Mã số ISBN: Tập một 978-604-0-34973-6 Tập hai 978-604-0-34974-3
---
*152*

HUÂN CHƯƠNG HỐ CHÍ MINH
## BỘ SÁCH BÀI TẬP LỚP 11 – KẾT NỐI TRI THỨC VỚI CUỘC SỐNG

- 1.ài tập Ngữ văn 11, tập một
- 2.ài tập Ngữ văn 11, tập hai
- 3.ài tập Toán 11, tập một
- 4.ài tập Toán 11, tập hai
- 5.ài tập Lịch sử 11
- 6.ài tập Địa lí 11
- 7.ài tập Giáo dục Kinh tế và Pháp luật 11
- 8.ài tập Vật lí 11
- 9.ài tập Hoá học 11
- 10.ài tập Sinh học 11
- 11.ài tập Tin học 11 – Định hướng Khoa học máy tính
- 12.ài tập Tin học 11 – Định hướng Tin học ứng dụng
- 13.ài tập Hoạt động trải nghiệm, hướng nghiệp 11
- 14.ài tập Giáo dục quốc phòng và an ninh 11
- 15.Tiếng Anh 11 – Global Success – Sách bài tập
## Các đơn vị đâu mối phát hành

- Miền Bắc: CTCP Đầu tư và Phát triển Giáo dục Hà Nội CTCP Sách và thiết bị Giáo dục Miền Bắc
- Miền Trung: CTCP Đầu tư và Phát triển Giáo dục Đà Nẵng CTCP Sách và thiết bị Giáo dục Miền Trung
- Miền Nam: CTCP Đầu tư và Phát triển Giáo dục Phương Nam CTCP Sách và thiết bị Giáo dục Miền Nam CTCP Sách và thiết bị Giáo dục Cửu Long
Sách điện tử: http://hanhtrangso.nxbgd.vn
Kích hoạt để mở học liệu điện tử: Cao lớp nhù trên tem để nhận mã số. Truy cập http://hanhtrangso.nxbgd.vn và nhập mã số tại biểu tượng chia khoa.
ISBN 978-604-0-34973-6
9 786040 349736
Giá: ... đ
