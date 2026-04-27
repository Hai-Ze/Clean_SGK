# Bai 33 Đạo hàm cấp hai

================================================================================

Thay $x = 0$ vào các đằng thức trên, ta được:
$$
f'(0) = 1 + \frac{1}{\cos^2 \frac{\pi}{4}} = 3, g'(0) = \ln 2 \text{ và } \frac{f'(0)}{g'(0)} = \frac{3}{\ln 2}.
$$

## C - Biosap

9.8. Tính đạo hàm của các hàm số sau:
a) $y = (x + 1)^2(x^2 - 1)$;

b) $y = \left(x^2 - \frac{2}{\sqrt{x}}\right)^3$.

9.9. Tính đạo hàm của các hàm số sau:
a) $y = \frac{x^2 - x + 1}{x + 2}$;

b) $y = \frac{1 - x^2}{x^2 + 1}$.

9.10. Cho hàm số $f(x) = \frac{x}{\sqrt{4 - x^2}}$ và $g(x) = \frac{1}{x} + \frac{1}{\sqrt{x}} + x^2$. Tính $f'(0) - g'(1)$.
9.11. Tính đạo hàm của hàm số $y = 3 \tan\left(x + \frac{\pi}{4}\right) - 2 \cot\left(\frac{\pi}{4} - x\right)$.
9.12. Cho hàm số $f(x) = \cos^2 x + \cos^2\left(\frac{2\pi}{3} + x\right) + \cos^2\left(\frac{2\pi}{3} - x\right)$. Tính đạo hàm $f'(x)$ và chứng tỏ $f'(x) = 0$ với mọi $x \in \mathbb{R}$.
9.13. Cho hàm số $f(x) = 4 \sin^2\left(2x - \frac{\pi}{3}\right)$. Chứng minh rằng $|f'(x)| \le 8$ với mọi $x \in \mathbb{R}$. Tìm $x$ để $f'(x) = 8$.
9.14. Biết $y$ là hàm số của $x$ thoả mãn phương trình $xy = 1 + \ln y$. Tính $y'(0)$.
9.15. Một vật được phóng thẳng đứng lên trên từ mặt đất với vận tốc ban đâu là $v_0$ (m/s) (bỏ qua sức cản của không khí) thì độ cao $h$ của vật (tính bằng mét) sau $t$ giây được cho bởi công thức $h = v_0 t - \frac{1}{2}gt^2$ ($g$ là gia tốc trọng trường). Tìm vận tốc của vật khi chậm đất.
9.16. Chuyển động của một hạt trên một dây rung được cho bởi công thức $s(t) = 10 + \sqrt{2} \sin\left(4\pi t + \frac{\pi}{6}\right)$, trong đó $s$ tính bằng centimét và $t$ tính bằng giây. Tính vận tốc của hạt sau $t$ giây. Vận tốc cực đại của hạt là bao nhiêu? (Làm tròn kết quả đến chữ số thập phân thứ nhất).
---
*60*

## # ĐẠO HÀM CẤP HAI

## A - Kiến thức cần nhớ

- * Định nghĩa: $f''(x) = (f'(x))'$.
- * Ý nghĩa cơ học của đạo hàm cấp hai: Gia tốc tức thời của chuyển động có phương trình $s = s(t)$ là $a(t) = s''(t)$.
## B - Ví dụ

Ví dụ 1. Tính đạo hàm cấp hai của các hàm số sau:
a) $y = \sqrt{2} \cos\left(4\pi t + \frac{\pi}{3}\right)$;

b) $y = x^2 e^{-x}$.

Giải
a) Ta có:
$$
y' = -\sqrt{2} \sin\left(4\pi t + \frac{\pi}{3}\right) \left(4\pi t + \frac{\pi}{3}\right)' = -4\pi\sqrt{2} \sin\left(4\pi t + \frac{\pi}{3}\right);
$$

$$
y'' = -4\pi\sqrt{2} \cos\left(4\pi t + \frac{\pi}{3}\right) \left(4\pi t + \frac{\pi}{3}\right)' = -16\pi^2\sqrt{2} \cos\left(4\pi t + \frac{\pi}{3}\right).
$$

b) Ta có:
$$
y' = (x^2)' e^{-x} + x^2 (e^{-x})' = 2xe^{-x} - x^2 e^{-x};
$$

$$
\begin{aligned} y'' &= (2x - x^2)' e^{-x} + (2x - x^2)(e^{-x})' \\ &= (2 - 2x)e^{-x} - (2x - x^2)e^{-x} \\ &= (x^2 - 4x + 2)e^{-x}. \end{aligned}
$$

Chú ý. Hàm số dạng $y = A \cos(\omega t + \varphi)$ ($A, \omega, \varphi$ là các hằng số, $A > 0, \omega > 0$) biểu diễn phương trình chuyển động của một dao động điều hoà. Hàm số đó thoả mãn phương trình $y'' = -\omega^2 y$. Phương trình này vì vậy được gọi là phương trình dao động điều hoà (một lớp phương trình quan trọng trong Vật lí).
---
*61*

Ví dụ 2. Cho hàm số $f(x) = \ln(x + \sqrt{1 + x^2})$. Tính $f''(0)$.
Giải
Ta có:
$$
\begin{aligned} f'(x) &= \frac{(x + \sqrt{1 + x^2})'}{x + \sqrt{1 + x^2}} = \frac{1 + \frac{(1 + x^2)'}{2\sqrt{1 + x^2}}}{x + \sqrt{1 + x^2}} = \frac{1 + \frac{x}{\sqrt{1 + x^2}}}{x + \sqrt{1 + x^2}} \\ &= \frac{\sqrt{1 + x^2} + x}{(x + \sqrt{1 + x^2})\sqrt{1 + x^2}} = \frac{1}{\sqrt{1 + x^2}}; \end{aligned}
$$

$$
f''(x) = -\frac{(\sqrt{1 + x^2})'}{(\sqrt{1 + x^2})^2} = -\frac{1}{1 + x^2} \cdot \frac{(1 + x^2)'}{2\sqrt{1 + x^2}} = -\frac{x}{(1 + x^2)\sqrt{1 + x^2}}.
$$

Thay $x = 0$ vào biểu thức trên ta được $f''(0) = 0$.
## C - BÀI TẬP

9.17. Tính đạo hàm cấp hai của các hàm số sau:
a) $y = \frac{x^4}{4} - 2x^2 + 1$;

b) $y = \frac{2x + 1}{x - 1}$.

9.18. Tính đạo hàm cấp hai của các hàm số sau:
a) $y = \ln|2x - 1|$;

b) $y = \tan\left(x + \frac{\pi}{3}\right)$.

9.19. Cho hàm số $f(x) = xe^{x^2} + \ln(x + 1)$.
Tính $f'(0)$ và $f''(0)$.
9.20. Cho $f(x) = (x^2 + a)^2 + b$ ($a, b$ là tham số). Biết $f(0) = 2$ và $f''(1) = 8$, tìm $a$ và $b$.
9.21. Phương trình chuyển động của một hạt được cho bởi công thức $s(t) = 15 + \sqrt{2} \sin\left(4\pi t + \frac{\pi}{6}\right)$, trong đó $s$ tính bằng centimét và $t$ tính bằng giây. Tính gia tốc của hạt tại thời điểm $t = 3$ giây (làm tròn kết quả đến chữ số thập phân thứ nhất).
---
*62*

## # BÀI TẬP CUỐI CHƯƠNG IX

## A - Trắc nghiệm

- 9.22. Cho $f(x) = \cos^2\left(2x + \frac{\pi}{12}\right)$. Đạo hàm $f'(0)$ bằng
- A. 1.
- B. -1.
- C. $2\cos\frac{\pi}{12}$.
- D. $-2\cos\frac{\pi}{12}$.
- 9.23. Cho $f(x) = -\frac{1}{3}x^3 + x^2 + 3x - 1$. Đạo hàm $f'(x) > 0$ khi
- A. $x < -1$.
- B. $x > 3$.
- C. $-1 < x < 3$.
- D. $x > -1$.
- 9.24. Đạo hàm của hàm số $y = \ln|1 - 2x|$ là
- A. $y' = \frac{1}{|1 - 2x|}$.
- B. $y' = \frac{1}{1 - 2x}$.
- C. $y' = \frac{2}{2x - 1}$.
- D. $y' = \frac{-2}{2x - 1}$.
- 9.25. Đạo hàm của hàm số $y = \left(\frac{2x + 1}{x - 1}\right)^3$ là
- A. $3\left(\frac{2x + 1}{x - 1}\right)^2$.
- B. $-9\frac{(2x + 1)^2}{(x - 1)^5}$.
- C. $-9\frac{(2x + 1)^2}{(x - 1)^4}$.
- D. $9\frac{(2x + 1)^2}{(x - 1)^4}$.
- 9.26. Đạo hàm của hàm số $y = \sqrt{1 + 2\sin^2 x}$ là
- A. $y' = \frac{\sin 2x}{\sqrt{1 + 2\sin^2 x}}$.
- B. $y' = \frac{\sin 2x}{2\sqrt{1 + 2\sin^2 x}}$.
- C. $y' = \frac{2\sin 2x}{\sqrt{1 + 2\sin^2 x}}$.
- D. $y' = \frac{\sin x \cos x}{2\sqrt{1 + 2\sin^2 x}}$.
- 9.27. Đạo hàm của hàm số $y = x \sin^2 x$ là
- A. $y' = \sin^2 x + 2x \sin x$.
- B. $y' = \sin^2 x + x \sin 2x$.
- C. $y' = \sin^2 x + 2x \cos x$.
- D. $y' = \sin^2 x + x \cos 2x$.
---
*63*

- 9.28. Cho hàm số $f(x) = \sqrt{1 + 5g(x)}$ với $g(0) = 3$, $g'(0) = -8$. Đạo hàm $f'(0)$ bằng A. 10. B. -8. C. -5. D. 5.
- 9.29. Cho $f(x) = x \sin x$ và $g(x) = \frac{\cos x}{x}$. Giá trị $\frac{f'(1)}{g'(1)}$ là A. -1. B. $\sin 1 + \cos 1$. C. 1. D. $-\sin 1 - \cos 1$.
- 9.30. Cho $f(x) = x e^{\frac{x^2}{2}}$. Tập nghiệm của phương trình $f'(x) = 0$ là A. $\{1\}$. B. $\{-1\}$. C. $\{0; 1\}$. D. $\{-1; 1\}$.
- 9.31. Cho hai hàm số $f(x) = 2x^3 + 3x - 1$ và $g(x) = 3(x^2 + x) + 2$. Tập nghiệm của bất phương trình $f'(x) < g'(x)$ là A. $(-\infty; 0)$. B. $(1; +\infty)$. C. $(-\infty; 0) \cup (1; +\infty)$. D. $(0; 1)$.
- 9.32. Cho $S(r)$ là diện tích hình tròn bán kính $r$. Khẳng định nào sau đây đúng? A. $S'(r)$ là diện tích half hình tròn đó. B. $S'(r)$ là chu vi đường tròn đó. C. $S'(r)$ là chu vi half đường tròn đó. D. $S'(r)$ là hai lần chu vi đường tròn đó.
- 9.33.Tiếp tuyến của đồ thị hàm số $y = x(x-1)^2 + x^2 + 1$ tại điểm $A(-1,-2)$ có phương trình là A. $y = 6x + 4$. B. $y = 6x - 4$. C. $y = -2x - 4$. D. $y = -2x + 4$.
- 9.34.Tiếp tuyến của đồ thị hàm số $y = \frac{2}{3}x^3 - 4x^2 + 5x + 3$ với hệ số góc nhỏ nhất có phương trình là A. $y = 3x - 25$. B. $y = -3x + 25$. C. $y = -3x + \frac{25}{3}$. D. $y = 3x - \frac{25}{3}$.
- 9.35. Hệ số góc của tiếp tuyến của đồ thị hàm số $y = \frac{1-2x}{x+2}$ tại điểm có hoành độ $x = -1$ là A. $k = 5$. B. $k = 2$. C. $k = -2$. D. $k = -5$.
- 9.36.Tiếp tuyến của đồ thị hàm số $y = -x^3 + 6x^2 - 9x + 1$ với hệ số góc lớn nhất có phương trình là A. $y = 3x - 5$. B. $y = 3x - 7$. C. $y = 3x + 5$. D. $y = 3x + 7$.
---
*64*

- 9.37. Cho $f(x) = (x^2 - x)e^{-x}$. Giá trị của $f''(0)$ là
- A. 4.
- B. -4.
- C. 0.
- D. -1.
- 9.38. Cho hàm số $y = e^x \cos x$. Đẳng thức đúng là
- A. $y'' - 2y' - 2y = 0$.
- B. $y'' - 2y' + 2y = 0$.
- C. $y'' + 2y' - 2y = 0$.
- D. $y'' + 2y' + 2y = 0$.
- 9.39. Độ cao (tính bằng mét) của một vật rơi tự do sau $t$ giây là $h(t) = 400 - 4,9t^2$. Giá trị tuyệt đối của vận tốc của vật khi nó chạm đất (làm tròn kết quả đến chữ số thập phân thứ nhất) là
- A. 88,5 m/s.
- B. 86,7 m/s.
- C. 89,4 m/s.
- D. 90 m/s.
- 9.40. Chuyển động của một vật có phương trình $s = 5 + \sin\left(0,8\pi t + \frac{\pi}{6}\right)$, ở đó $s$ tính bằng centimét và thời gian $t$ tính bằng giây. tại các thời điểm vận tốc bằng 0, giá trị tuyệt đối của gia tốc của vật gần với giá trị nào sau đây nhất?
- A. 4,5 cm/s².
- B. 5,5 cm/s².
- C. 6,3 cm/s².
- D. 7,1 cm/s².
- 9.41. Vị trí của một vật chuyển động (tính bằng mét) sau $t$ giây được xác định bởi $s = t^4 - 4t^3 - 20t^2 + 20t, t > 0$. Gia tốc của vật tại thời điểm mà vận tốc $v = 20$ m/s là
- A. 140 m/s².
- B. 120 m/s².
- C. 130 m/s².
- D. 100 m/s².
## B - Tự luận

- 9.42. Tính đạo hàm các hàm số sau:
$$
\text{a) } y = \left( x^2 - \frac{2}{x} + 4\sqrt{x} \right)^3;
$$

$$
\text{b) } y = 2^x + \log_3 (1 - 2x);
$$

$$
\text{c) } y = \frac{1 - 2x}{x^2 + 1};
$$

$$
\text{d) } y = \sin 2x + \cos^2 3x.
$$

- 9.43. Cho hàm số $f(x) = x + \sqrt{4 - x^2}$.
- a) Tìm tập xác định của hàm số đã cho.
- b) Tính đạo hàm $f'(x)$ và tìm tập xác định của $f'(x)$.
- c) Tìm $x$ sao cho $f'(x) = 0$.
---
*65*

- 9.44. Cho hàm số $f(x) = \begin{cases} x^2 - x & \text{nếu } x \le 0 \\ -x^3 + mx & \text{nếu } x > 0 \end{cases}$, với $m$ là tham số. Tim $m$ để hàm số có đạo hàm tại mọi $x \in \mathbb{R}$.
- 9.45. Cho $f(x) = x^3 + ax^2 + 3x + 1$ ($a \in \mathbb{R}$ là tham số). Tim $a$ để $f'(x) > 0$ với mọi $x \in \mathbb{R}$.
- 9.46. Cho hàm số $y = x^3 - 3x^2 + 2x - 1$ có đồ thị là đường cong (C). Tim toạ độ điểm $M$ thuộc đồ thị (C) sao cho tiếp tuyến của (C) tại điểm $M$ song song với đường thẳng có phương trình $y = 2x - 1$.
- 9.47. Viết phương trình tiếp tuyến của đồ thị hàm số $y = (x^2 - 1)^2 - 3$ tại các giao điểm của nó với đồ thị hàm số $y = 10 - x^2$.
- 9.48. Một vật gắn trên lò xo chuyển động theo phương ngang trên một mặt phẳng nhẫn (H.9.1). Phương trình chuyển động của vật được cho bởi $x = 8\sin\left(\sqrt{2\pi t} + \frac{\pi}{3}\right)$, với $t$ tính bằng giây và $x$ tính bằng centimét. Tim vận tốc và gia tốc của vật tại thời điểm $t = 5$ giây (làm tròn kết quả đến chữ số thập phân thứ nhất). Vật chuyển động theo hướng nào tại thời điểm đó?
> *Hình 9.1*

## BÀI TẬP ÔN TẬP CUỐI NĂM

## A - Trắc nghiệm

- 1. Khẳng định nào sau đây là sai?
- A. $\sin x - \cos x = \sqrt{2} \sin\left(x - \frac{\pi}{4}\right)$.
- B. $\sin x + \cos x = \sqrt{2} \sin\left(x + \frac{\pi}{4}\right)$.
- C. $\sin x + \cos x = \sqrt{2} \cos\left(x + \frac{\pi}{4}\right)$.
- D. $\cos x - \sin x = \sqrt{2} \cos\left(x - \frac{\pi}{4}\right)$.
- 2. Hàm số $y = \cos\frac{2x}{3}$ là hàm số tuần hoàn với chu kí
- A. $2\pi$.
- B. $\pi$.
- C. $\frac{3\pi}{2}$.
- D. $3\pi$.
---
*66*

- 3. Nghiêm lớn nhất của phương trình lượng giác $\cos(2x - \frac{\pi}{3}) = \sin x$ trong đoạn $[-\frac{\pi}{2}, \frac{5\pi}{4}]$ là
- A. $-\frac{\pi}{6}$.
- B. $\frac{5\pi}{6}$.
- C. $\frac{5\pi}{18}$.
- D. $\frac{17\pi}{18}$.
- 4. Cho cấp số cộng $(u_n)$ có $u_1 = 1, u_{10} = -17$. Số hạng thứ 100 của cấp số cộng này là
- A. -197.
- B. -199.
- C. -170.
- D. 289.
- 5. Cho cấp số nhân có số hạng thứ năm bằng 48 và số hạng thứ mười hai bằng -6 144. Số hạng thứ mười của cấp số nhân này bằng
- A. 1 536.
- B. -1 536.
- C. 3 072.
- D. -3 072.
- 6. Số thập phân vô hạn tuần hoàn $x = 1, (2) = 1,2222...$ viết được dưới dạng phân số tối là
- A. $1\frac{2}{9}$.
- B. $\frac{11}{9}$.
- C. $\frac{10}{9}$.
- D. $\frac{22}{18}$.
- 7. Trong cácoorh n emh th de sau, m emh de sa là
- A. $\lim_{x \to 0^-} \frac{1}{x} = -\infty$.
- B. $\lim_{x \to 0^+} \frac{1}{x} = +\infty$.
- C. $\lim_{x \to 0^-} \frac{1}{x^2} = -\infty$.
- D. $\lim_{x \to 0^+} \frac{1}{\sqrt[3]{x}} = +\infty$.
- 8. Giá trị của $m$ để hàm số $f(x) = \begin{cases} \frac{x^2 + 3x + 2}{x + 1} & \text{khi } x > -1 \\ -2x + m & \text{khi } x \le -1 \end{cases}$ liên tục trên $\mathbb{R}$ là
- A. 3.
- B. 1.
- C. -3.
- D. -1.
- 9. Hàm số đồng biến trên toàn bộ tập số thực $\mathbb{R}$ là
- A. $y = 2^{-x}$.
- B. $y = \left(\frac{\pi}{e}\right)^x$.
- C. $y = \ln x$.
- D. $y = \log x$.
- 10. Tập nghiệm của bất phương trình $\left(\frac{1}{2}\right)^{2x^2-x+1} \le \left(\frac{1}{4}\right)^x$ là
- A. $\left[\frac{1}{2}; 1\right]$.
- B. $\left(-\infty; \frac{1}{2}\right] \cup [1; +\infty)$.
- C. $\left(\frac{1}{2}; 1\right)$.
- D. $\left(-\infty; \frac{1}{2}\right) \cup (1; +\infty)$.
---
*67*

- 11. Đạo hàm của hàm số $y = \sin^2 2x + e^{x^2-1}$ là
- A. $y' = \sin 4x + 2xe^{x^2-1}$.
- B. $y' = 2\sin 2x + 2xe^{x^2-1}$.
- C. $y' = 2\sin 4x + 2xe^{x^2-1}$.
- D. $y' = 4\sin 2x \cos 2x + e^{x^2-1}$.
- 12. Cho chuyển động thẳng xác định bởi phương trình $s = t^3 - 3t^2$ ($s$ tính bằng mét, $t$ tính bằng giây). Trong các khẳng định sau, khẳng định đúng là
- A. Gia tốc của chuyển động tại thời điểm $t = 2$ giây là $a = 0 \text{ m/s}^2$.
- B. Vận tốc của chuyển động tại thời điểm $t = 2$ giây là $v = -4 \text{ m/s}$.
- C. Gia tốc của chuyển động tại thời điểm $t = 3$ giây là $a = 12 \text{ m/s}^2$.
- D. Vận tốc của chuyển động tại thời điểm $t = 3$ giây là $v = 0 \text{ m/s}$.
Dữ liệu sau dùng cho các câu hỏi 13, 14.
Cho mẫu số liệu ghép nhóm sau về thời gian sử dụng mạng xã hội của một nhóm học sinh trong ngày.
<table><tr><td>Thời gian (giờ)</td><td>[0; 0,5)</td><td>[0,5; 1)</td><td>[1; 1,5)</td><td>[1,5; 2)</td><td>[2; 2,5)</td></tr><tr><td>Số học sinh</td><td>2</td><td>5</td><td>8</td><td>6</td><td>4</td></tr></table>
- 13. Thời gian (giờ) sử dụng mạng xã hội trung bình trong ngày của nhóm học sinh là
- A. 1,0.
- B. 1,25.
- C. 1,35.
- D. 1,5.
- 14. Nhóm chứa tử phân vị thứ ba là nhóm
- A. [0,5; 1).
- B. [1; 1,5).
- C. [1,5; 2).
- D. [2; 2,5).
- 15. Trong tỉnh X, tỉ lệ học sinh học giải môn Ngữ văn là 9%, học giải môn Toán là 12% và học giải cả hai môn là 7%. Tỉ lệ học sinh tỉnh X học giải môn Ngữ văn hoặc học giải môn Toán là
- A. 14%.
- B. 15%.
- C. 13%.
- D. 14,5%.
- 16. Có hai bi. Hộp I có 3 viên bi xanh và 2 viên bi đỏ. Hộp II có 5 viên bi xanh và 1 viên bi đỏ. Bạn An lấy ngẫu nhiên một viên bi từ I và bạn Bình lấy ngẫu nhiên một viên bi từ II. Xác suất để hai viên bi lấy ra có màu khác nhau là
- A. $\frac{14}{29}$.
- B. $\frac{13}{30}$.
- C. $\frac{15}{28}$.
- D. $\frac{13}{31}$.
- 17. Có bốn đồng xu I, II, III và IV. Xác suất xuất hiện mặt ngửa khi gieo đồng xu I và II là $\frac{1}{2}$. Xác suất xuất hiện mặt ngửa khi gieo đồng xu III và IV là $\frac{2}{3}$.
---
*68*

Ben Sơn gieo đồng thời hai đồng xu I, II. Ben Tùng độc lập với bạn Sơn, gieo đồng thời hai đồng xu III, IV. Xác suất để cả 4 đồng xu đều xuất hiện mặt ngửa là
- A. $\frac{2}{9}$
- B. $\frac{3}{10}$
- C. $\frac{1}{9}$
- D. $\frac{4}{11}$
- 18. Cho hai mặt phẳng ($P$) và ($Q$) vuông góc với nhau, giao tuyến của ($P$) và ($Q$) là đường thẳng $c$. Gọi $a$ là đường thẳng nằm trên ($P$) và vuông góc với đường thẳng $c$; $b$ là đường thẳng nằm trên ($Q$) và tạo với đường thẳng $c$ một góc $60^\circ$. Góc giữa hai đường thẳng $a$ và $b$ bằng
- A. $60^\circ$
- B. $90^\circ$
- C. $150^\circ$
- D. $30^\circ$
- 19. Cho hình lập phương $ABCD.A'B'C'D'$ có cạnh bằng $a$. Góc giữa hai đường thẳng $AC$ và $BC'$ bằng
- A. $90^\circ$
- B. $30^\circ$
- C. $60^\circ$
- D. $45^\circ$
- 20. Cho hình chóp $S.ABCD$ có mặt phẳng ($SAB$) vuông góc với mặt đáy ($ABCD$), tam giác $SAB$ đều, đáy $ABCD$ là hình vuông cạnh bằng $a$. Gọi $H$ là trung điểm của cạnh $AB$. Khoảng cách từ điểm $H$ đến mặt phẳng ($SAC$) bằng
- A. $\frac{a\sqrt{30}}{5}$
- B. $\frac{a\sqrt{30}}{10}$
- C. $\frac{a\sqrt{6}}{10}$
- D. $\frac{a\sqrt{6}}{5}$
- 21. Cho hình chóp đều $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh bằng $a$, cạnh bên $SA$ bằng $a\sqrt{2}$. Khoảng cách giữa hai đường thẳng $BD$ và $SC$ là
- A. $\frac{a\sqrt{6}}{4}$
- B. $\frac{a\sqrt{6}}{3}$
- C. $\frac{a\sqrt{6}}{2}$
- D. $\frac{a\sqrt{3}}{2}$
- 22. Cho hình lăng trụ $ABC.A'B'C'$ có $AA'B'C'$ là hình diện đều cạnh bằng $a$. Thế tích khối lăng trụ $ABC.A'B'C'$ bằng
- A. $\frac{a^3\sqrt{2}}{12}$
- B. $\frac{a^3\sqrt{2}}{4}$
- C. $\frac{a^3\sqrt{6}}{3}$
- D. $\frac{a^3\sqrt{6}}{12}$
- 23. Cho hình chữ nhật $ABCD.A'B'C'D'$ có $AB = AD = a$, $AA' = a\sqrt{2}$. Thế tích khối diện $ACB'D'$ bằng
- A. $\frac{a^3\sqrt{2}}{3}$
- B. $\frac{a^3\sqrt{2}}{6}$
- C. $\frac{a^3\sqrt{6}}{3}$
- D. $\frac{a^3\sqrt{6}}{6}$
- 24. Cho hình chóp $S.ABC$ có đáy $ABC$ là tam giác đều cạnh bằng $a$ và $SA$ vuông góc với mặt phẳng ($ABC$). Khoảng cách giữa hai đường thẳng $SA$ và $BC$ bằng
- A. $\frac{a\sqrt{2}}{2}$
- B. $\frac{a\sqrt{3}}{4}$
- C. $\frac{a\sqrt{6}}{2}$
- D. $\frac{a\sqrt{3}}{2}$
---
*69*

## B - Tự luận

- 25. Cho $\sin x = -\frac{1}{3}$, $x \in (\pi, \frac{3\pi}{2})$. Tính giá trị $\cos(2x - \frac{\pi}{3})$.
- 26. Chứng minh rằng:
a) $\sin 3x = 4 \sin x \sin(60^\circ - x) \sin(60^\circ + x)$;

b) $\frac{\sin x - \sin 2x + \sin 3x}{\cos x - \cos 2x + \cos 3x} = \tan 2x$.

- 27. Xét xem các dãy số với công thức tổng quát sau có phải là cấp số cộng/cấp số nhân hay không. Tìm số hạng đâu tiên và công sai/công bội nếu có.
a) $u_n = 5n - 7$;

b) $u_n = 9 \cdot 2^n$;

c) $u_n = n^2 - n + 1$.

- 28. Một công ty kĩ thuật đưa ra hai phương án về lương cho kĩ sư làm việc tại công ty như sau:
Phương án 1: Mức lương của quý làm việc đâu tiên là 64,5 triệu đồng/quý, và kể từ quý làm việc thứ hai, mức lương sẽ được tăng thêm 10 triệu đồng mỗi quý.
Phương án 2: Mức lương của quý làm việc đâu tiên là 24 triệu đồng/quý, và kể từ quý làm việc thứ hai, mức lương sẽ được tăng thêm 1,2 lần mỗi quý.
Hãy tính tổng số tiền lương một kĩ sư nhận được sau 5 năm làm việc cho công ty này theo mỗi phương án trên. Kĩ sư nên chọn phương án nhận lương nào?
- 29. Giả sử $u_n$ là số hạng thứ $n$ của dãy số $(u_n)$ và $u_n = \frac{(1 + \sqrt{5})^n - (1 - \sqrt{5})^n}{2^n \sqrt{5}}$.
a) Chứng tỏ rằng $u_1 = 1$, $u_2 = 1$ và $u_{n+2} = u_{n+1} + u_n$ với mọi $n \in \mathbb{N}^*$.
Từ đó suy ra $(u_n)$ là dãy số Fibonacci.
b) Viết 11 số hạng đâu tiên của dãy Fibonacci và 10 tỉ số $\frac{u_{n+1}}{u_n}$ đâu tiên.
Tính $\lim_{n \to +\infty} \frac{u_{n+1}}{u_n}$.
- 30. Tính các giới hạn sau:
a) $\lim_{x \to -2} \frac{2x^2 - x - 10}{x + 2}$;

c) $\lim_{x \to 2} \left( \frac{1}{x-2} - \frac{2}{(x-2)^2} \right)$;

b) $\lim_{x \to -\infty} \frac{\sqrt{4x^2 + x + 1} - x}{2x + 1}$;

d) $\lim_{x \to -5^{-}} \frac{2x}{x + 5}$.

---
*70*

- 31. Tim $m$ để hàm số sau liên tục trên toàn bộ tập số thực $\mathbb{R}$:
$$
f(x) = \begin{cases} \frac{\sqrt{x+5}-2}{x+1} & \text{khi } x > -1 \\ m \cdot 4^{-x} + 1 & \text{khi } x \le -1. \end{cases}
$$

- 32. các phương trình sau:
a) $3^{x^2-3x} = 4^{4x}$;

b) $\log_3(x^2 - x - 3) = \log_3(2x - 1) + 1$.

- 33. Cho các hàm số $f(x) = 3^{2x-1}$ và $g(x) = x\ln 9$. phương trình $f'(x) < g'(x)$.
- 34. Tính đạo hàm của các hàm số sau:
a) $y = \cos^2 x + \sqrt{3x^2 + x + 1}$;

b) $y = \log_5 x + e^{2-7x}$.

- 35.Tiếp tuyến của đồ thị hàm số $y = 2x^3 - 3x^2 - 11x + 13$ tại điểm $M$ có hệ số góc là 1. Tim toạ độ điểm $M$.
- 36. Cho phương trình dao động $x(t) = 10\cos\left(\frac{2\pi}{5}t + \frac{\pi}{3}\right)$, ở đây li độ $x$ tính bằng centimét và thời gian $t$ tính bằng giây.
- a) Tim thời điểm đâu tiên để vật có li độ lớn nhất.
- b) Tim thời điểm đâu tiên để vật có vận tốc bằng 0.
- c) Tim thời điểm đâu tiên để vật có gia tốc bằng 0.
- 37. Một công ty bất động sản đã thống kê số lượng khách hàng theo giá đất họ đâu tư và thu được kết quả như sau:
<table><tr><td>Mức giá (triệu đồng/m²)</td><td>[10; 15)</td><td>[15; 20)</td><td>[20; 25)</td><td>[25; 30)</td><td>[30; 35)</td></tr><tr><td>Số khách hàng</td><td>15</td><td>25</td><td>38</td><td>29</td><td>13</td></tr></table>
- a) Ước lượng mức giá có nhiều khách hàng lựa chọn nhất.
- b) Công ty muốn hướng đến 25% khách hàng cao cấp nhất thì nên kinh doanh bất động sản với mức giá ít nhất là bao nhiêu?
- 38. Gieo hai xúc xắc I và II cân đối, đồng chất một cách độc lập. Xét các biến cố $A, B$ sau đây:
- A: “Có ít nhất một xúc xắc xuất hiện mặt 6 chấm”.
- B: “Tổng số chấm xuất hiện trên mặt của hai xúc xắc bằng 7”.
- a) Tính $P(A), P(B)$.
- b) Hai biến cố $A$ và $B$ có độc lập hay không?
---
*71*

- 39. Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh bằng $a$, đường thẳng $SA$ vuông góc với mặt phẳng ($ABCD$) và $SA = a\sqrt{2}$.
- a) Chứng minh rằng $(SBC) \perp (SAB)$.
- b) Tính góc giữa đường thẳng $SC$ và mặt phẳng ($ABCD$).
- c) Tính theo $a$ khoảng cách từ điểm $A$ đến mặt phẳng ($SBC$).
- 40. Cho hình chóp đều $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh bằng $a$ và $SA = a\sqrt{2}$.
- a) Tính theo $a$ thể tích khối chóp $S.ABCD$.
- b) Tính theo $a$ khoảng cách giữa hai đường thẳng $AD$ và $SB$.
- 41. Cho hình lăng trụ tam giác $ABC.A'B'C'$ có đáy $ABC$ là tam giác đều cạnh bằng $a$, tam giác $AB'C'$ cân tại $A$, mặt phẳng ($AB'C'$) vuông góc với mặt phẳng ($A'B'C'$) và $AA' = a\sqrt{3}$.
- a) Chứng minh rằng $BCC'B'$ là hình chữ nhật.
- b) Tính theo $a$ thể tích khối lăng trụ $ABC.A'B'C'$.
- c) Tính góc giữa đường thẳng $AA'$ và mặt phẳng ($A'B'C'$).
- 42. Cho hình chữ nhật $ABCD.A'B'C'D'$ có $AB = a$, $AD = a\sqrt{2}$, góc giữa đường thẳng $A'C$ và mặt phẳng ($ABCD$) bằng $30^\circ$.
- a) Tính theo $a$ thể tích khối chữ nhật.
- b) Tính theo $a$ khoảng cách giữa hai đường thẳng $BD$ và $CD'$.
- 43. Cho hình lăng trụ tam giác đều $ABC.A'B'C'$ có $AB = a$, $AA' = 2a$. Gọi $M, N$ lần lượt là trung điểm của các cạnh $BB'$ và $CC'$.
- a) Tính theo $a$ thể tích khối tử diện $AA'MN$.
- b) Tính côsin góc nhị diện $[A, MN, A']$.
---
*72*

LỜI GIẢI - HƯỚNG DÃN - ĐÁP SỐ
CHƯƠNG VI - HÀM SỐ MỮ VÀ HÀM LÔGARIT
## Bài 18 LUỸ THÙA VỚI SỐ MỮ THỰC

$$
6.1. \text{a) } \sqrt[3]{-27} = \sqrt[3]{(-3)^3} = -3.
$$

$$
\text{c) } 32^{\frac{2}{5}} = (2^5)^{\frac{2}{5}} = 2^{-2} = \frac{1}{4}.
$$

$$
\text{b) } 25^{\frac{3}{2}} = (5^2)^{\frac{3}{2}} = 5^3 = 125.
$$

$$
\text{d) } \left(\frac{27}{8}\right)^{\frac{2}{3}} = \left(\frac{3}{2}\right)^{3 \cdot \frac{2}{3}} = \left(\frac{3}{2}\right)^2 = \frac{9}{4}.
$$

$$
6.2. \text{a) Do } \frac{3}{4} < \frac{5}{6} \text{ và } a^{\frac{3}{4}} > a^{\frac{5}{6}} \text{ nên } a < 1.
$$

$$
\text{b) Do } \frac{11}{6} < \frac{15}{8} \text{ và } a^{\frac{11}{6}} < a^{\frac{15}{8}} \text{ nên } a > 1.
$$

$$
6.3. \text{a) } \sqrt[5]{32x^{15}y^{20}} = \sqrt[5]{2^5 \cdot (x^3)^5 \cdot (y^4)^5} = 2x^3y^4.
$$

$$
\text{b) } 6\sqrt[3]{9x^2} \cdot 3\sqrt[3]{24x} = 18\sqrt[3]{9x^2 \cdot 24x} = 18\sqrt[3]{6^3 \cdot x^3} = 18 \cdot 6 \cdot x = 108x.
$$

$$
6.4. \text{a) } 2\sqrt{12} - 3\sqrt{27} + 2\sqrt{48} = 2\sqrt{3 \cdot 2^2} - 3\sqrt{3 \cdot 3^2} + 2\sqrt{3 \cdot 4^2} \\ = 4\sqrt{3} - 9\sqrt{3} + 8\sqrt{3} = 3\sqrt{3}.
$$

$$
\text{b) } 8xy - \sqrt{25x^2y^2} + \sqrt[3]{8x^3y^3} = 8xy - 5xy + 2xy = 5xy.
$$

$$
6.5. \text{a) } (a\sqrt[6]{6})^{\sqrt{24}} = a\sqrt[6]{6 \cdot 24} = a^{12}.
$$

$$
\text{b) } a^{\sqrt{2}} \left(\frac{1}{a}\right)^{\sqrt{2}-1} = a^{\sqrt{2}} \cdot a^{1-\sqrt{2}} = a.
$$

---
*73*

$$
\text{c) } a^{-\sqrt{3}} : a^{(\sqrt{3}-1)^2} = a^{-\sqrt{3}} : a^{4-2\sqrt{3}} = a^{-4+\sqrt{3}}.
$$

$$
\text{d) } \sqrt[3]{a} \cdot \sqrt[4]{a} \cdot \sqrt[12]{a^5} = a^{\frac{1}{3}} \cdot a^{\frac{1}{4}} \cdot a^{\frac{5}{12}} = a.
$$

$$
\text{6.6. Vì } \frac{a-b}{\frac{3}{a^4} + \frac{1}{a^2}b^4} = \frac{a-b}{\frac{1}{a^2}\left(\frac{1}{a^4} + \frac{1}{b^4}\right)} \text{ nên}
$$

$$
\begin{aligned} B &= \frac{a-b}{\frac{3}{a^4} + \frac{1}{a^2}b^4} - \frac{\frac{1}{a^2} - \frac{1}{b^2}}{\frac{1}{a^4} + \frac{1}{b^4}} = \frac{a-b}{\frac{1}{a^2}\left(\frac{1}{a^4} + \frac{1}{b^4}\right)} - \frac{\frac{1}{a^2} - \frac{1}{b^2}}{\frac{1}{a^4} + \frac{1}{b^4}} = \frac{a-b-a^2\left(\frac{1}{a^2} - \frac{1}{b^2}\right)}{\frac{1}{a^2}\left(\frac{1}{a^4} + \frac{1}{b^4}\right)} \\ &= \frac{\frac{1}{a^2}b^2 - b}{\frac{1}{a^2}\left(\frac{1}{a^4} + \frac{1}{b^4}\right)} = \frac{b^2\left(\frac{1}{a^2} - \frac{1}{b^2}\right)}{\frac{1}{a^2}\left(\frac{1}{a^4} + \frac{1}{b^4}\right)}. \end{aligned}
$$

$$
\text{Ta có: } a^{\frac{1}{2}} - b^{\frac{1}{2}} = \left(a^{\frac{1}{4}} - b^{\frac{1}{4}}\right)\left(a^{\frac{1}{4}} + b^{\frac{1}{4}}\right) \text{ nên}
$$

$$
B = \frac{b^2 \cdot \left(a^{\frac{1}{4}} - b^{\frac{1}{4}}\right)\left(a^{\frac{1}{4}} + b^{\frac{1}{4}}\right)}{\frac{1}{a^2}\left(a^{\frac{1}{4}} + b^{\frac{1}{4}}\right)} = \left(\frac{b}{a}\right)^{\frac{1}{2}} \cdot \left(a^{\frac{1}{4}} - b^{\frac{1}{4}}\right).
$$

$$
\text{Do đó } A = \left(\frac{b}{a}\right)^{\frac{1}{2}} \cdot \left(a^{\frac{1}{4}} - b^{\frac{1}{4}}\right) \cdot \frac{1}{\frac{1}{a^4} - \frac{1}{b^4}} = \left(\frac{b}{a}\right)^{\frac{1}{2}}.
$$

$$
\text{6.7. Thay } t = 3\frac{1}{2} = \frac{7}{2} \text{ (giờ) vào công thức ta được số vi khuẩn sau } 3\frac{1}{2} \text{ giờ là}
$$

$$
N = 100 \cdot 2^{\frac{t}{2}} = 100 \cdot 2^{\frac{7}{2}} \approx 336 \text{ (con).}
$$

$$
\text{6.8. Thay } L = 19,6 \text{ vào công thức ta được chu kì dao động của con lắc là}
$$

$$
T = 2\pi\sqrt{\frac{L}{9,8}} = 2\pi\sqrt{\frac{19,6}{9,8}} \approx 8,9 \text{ (giây).}
$$

$$
\text{6.9. a) Theo định luật thứ ba của Kepler, ta có:}
$$

$$
p^2 = d^3 \text{ hay } p = \sqrt{d^3}.
$$

$$
\text{b) Thay } p = 29,46 \text{ vào công thức } p = \sqrt{d^3}, \text{ ta được } d \approx 9,54 \text{ AU.}
$$

---
*74*

- 6.10. a) Thay $t = 687$ vào công thức ta được khoảng cách từ Sao Hoả đến mặt Trời là
$$
d = \sqrt[3]{6t^2} = \sqrt[3]{6 \cdot 687^2} \approx 141,48 \text{ (triệu dặm).}
$$

- b) Thay $t = 365$ vào công thức ta được khoảng cách từ Trái Đất đến mặt Trời là:
$$
d = \sqrt[3]{6t^2} = \sqrt[3]{6 \cdot 365^2} \approx 92,81 \text{ (triệu dặm).}
$$

## Bài 19 LÔGARIT

$$
6.11. \text{ a) } \log_2 \frac{1}{64} = \log_2 2^{-6} = -6.
$$

$$
\text{b) } \log 1\,000 = \log 10^3 = 3.
$$

$$
\text{c) } \log_5 1\,250 - \log_5 10 = \log_5 \frac{1\,250}{10} = \log_5 125 = \log_5 5^3 = 3.
$$

$$
\text{d) } 4^{\log_2 3} = (2^{\log_2 3})^2 = 3^2 = 9.
$$

6.12.
$$
\text{a) } \log_a (x + \sqrt{x^2 - 1}) + \log_a (x - \sqrt{x^2 - 1}) = \log_a [(x + \sqrt{x^2 - 1})(x - \sqrt{x^2 - 1})] = \log_a 1 = 0.
$$

$$
\text{b) } \ln(1 + e^{2x}) = \ln[e^{2x}(1 + e^{-2x})] = \ln e^{2x} + \ln(1 + e^{-2x}) = 2x + \ln(1 + e^{-2x}).
$$

$$
6.13. \text{ a) } \log_2 48 = \log_2(3 \cdot 2^4) = \log_2 3 + \log_2 2^4 \approx 1,585 + 4 = 5,585.
$$

$$
\text{b) } \log_4 27 = \frac{\log_2 27}{\log_2 4} = \frac{\log_2 3^3}{\log_2 2^2} = \frac{3\log_2 3}{2} \approx \frac{3}{2} \cdot 1,585 = 2,3775.
$$

$$
6.14. \text{ Ta có: } \log_{15} 10 = \frac{\log_5 10}{\log_5 15} = \frac{\log_5(2 \cdot 5)}{\log_5(3 \cdot 5)} = \frac{\log_5 2 + 1}{\log_5 3 + 1}.
$$

$$
\text{Mà } \log_5 3 = \frac{1}{\log_3 5} = \frac{1}{a} \text{ và } \log_5 2 = \frac{1}{\log_2 5} = \frac{1}{2b}
$$

$$
\text{nên } \log_{15} 10 = \frac{\frac{1}{2b} + 1}{\frac{1}{a} + 1} = \frac{(1 + 2b)a}{2b(a + 1)}.
$$

---
*75*

6.15. Ta có: $\log_{49} 32 = \log_{49} 2^5 = 5\log_{49} 2 = \frac{5}{\log_2 49} = \frac{5}{\log_2 7^2} = \frac{5}{2} \cdot \frac{1}{\log_2 7}$
Do $\log_2 14 = a$ nên $a = \log_2(7 \cdot 2) = 1 + \log_2 7$. Suy ra $\log_{49} 32 = \frac{5}{2} \cdot \frac{1}{a-1}$.
6.16. a) $\log_4 \frac{1}{3} < \log_3 4$.
b) $2^{\log_6 3} > 3^{\log_6 \frac{1}{2}}$.
6.17. Số chữ số của $2^{2023}$ là: $[\log_2 2^{2023}] + 1 = [2023 \cdot \log_2 2] + 1 = 609$.
6.18. Để số tiền ban đâu tăng cấp đối thì $A = 2P$.
Thay $A = 2P$ vào công thức lãi kép ta có:
$$
2P = P(1 + r)^t, \text{ suy ra } (1 + r)^t = 2, \text{ tức là } t = \log_{1+r} 2 \text{ (năm).}
$$

6.19. Lãi suất năm là 8% nên lãi suất kì hạn 6 tháng sẽ là $r = 4\% = 0,04$.
Thay $P = 100; r = 0,04$ và $A = 120$ vào công thức $A = P(1 + r)^t$, ta được:
$$
120 = 100(1 + 0,04)^t.
$$

$$
\text{Suy ra } 1,2 = 1,04^t, \text{ hay } t = \log_{1,04} 1,2 \approx 4,65.
$$

Vậy sau 5 kì gửi tiết kia kì hạn 6 tháng, tức là sau 30 tháng, người đó sẽ nhận được ít nhất 120 triệu đồng.
6.20. a) Thay $R = 1,4$ và $x = 0,02\%$ vào công thức, ta được: $1,4 = e^{k \cdot \frac{0,02}{100}}$.
$$
\text{Suy ra } k \approx 1\,682,36.
$$

$$
\text{b) } R = e^{1\,682,36 \cdot \frac{0,17}{100}} \approx 17,46.
$$

$$
\text{c) Thay } R = 100 \text{ vào công thức, ta được: } 100 = e^{1\,682,36x}. \text{ Suy ra } x \approx 0,27\%.
$$

$$
\text{d) Với } R \ge 5 \text{ thì } x \ge 0,096\%, \text{ tức là một người có nồng độ cồn trong máu từ khoảng } 0,096\% \text{ trở lên thì không được lái xe.}
$$

## protection

6.21. a) Lập bảng giá trị của hàm số tại một số điểm như sau:
<table><tr><td>x</td><td>-4</td><td>-2</td><td>0</td><td>2</td><td>4</td></tr><tr><td>y = (√3)<sup>x</sup></td><td>1/9</td><td>1/3</td><td>1</td><td>3</td><td>9</td></tr></table>
---
*76*

Từ đó, ta vẽ được đồ thị của hàm số $y = (\sqrt{3})^x$ như hình sau:
b) Lập bảng giá trị của hàm số tại một số điểm như sau:
<table><tr><td>$x$</td><td>$-2$</td><td>$-1$</td><td>$0$</td><td>$1$</td><td>$2$</td></tr><tr><td>$y = (\frac{1}{4})^x$</td><td>$16$</td><td>$4$</td><td>$1$</td><td>$\frac{1}{4}$</td><td>$\frac{1}{16}$</td></tr></table>
Từ đó, ta vẽ được đồ thị của hàm số $y = (\frac{1}{4})^x$ như hình sau:
6.22. a) Lập bảng giá trị của hàm số tại một số điểm như sau:
<table><tr><td>$x$</td><td>$\frac{1}{9}$</td><td>$\frac{1}{3}$</td><td>$1$</td><td>$3$</td><td>$9$</td></tr><tr><td>$y = \log_{\sqrt{3}} x$</td><td>$-4$</td><td>$-2$</td><td>$0$</td><td>$2$</td><td>$4$</td></tr></table>
---
*77*

Từ đó, ta vẽ được đồ thị của hàm số $y = \log_{\sqrt{3}} x$ như hình sau:
b) Lập bảng giá trị của hàm số tại một số điểm như sau:
<table><tr><td>$x$</td><td>$\frac{9}{4}$</td><td>$\frac{3}{2}$</td><td>$1$</td><td>$\frac{2}{3}$</td><td>$\frac{4}{9}$</td></tr><tr><td>$y = \log_{\frac{2}{3}} x$</td><td>$-2$</td><td>$-1$</td><td>$0$</td><td>$1$</td><td>$2$</td></tr></table>
Từ đó, ta vẽ được đồ thị của hàm số $y = \log_{\frac{2}{3}} x$ như hình sau:
$$
6.23. \text{ a) } \frac{f(x+1)}{f(x)} = \frac{a^{x+1}}{a^x} = a;
$$

$$
\text{ b) } f(-x) = a^{-x} = \frac{1}{a^x} = \frac{1}{f(x)};
$$

$$
\text{ c) } f(x_1 + x_2) = a^{x_1+x_2} = a^{x_1} \cdot a^{x_2} = f(x_1) \cdot f(x_2).
$$

---
*78*

6.24. a) Tập xác định của hàm số là $(-1; +\infty)$.
b) Tập xác định của hàm số là $\mathbb{R} \setminus \{1\}$ do $|x - 1| > 0 \forall x \neq 1$.
6.25. a) $f(\frac{1}{x}) = \log_a \frac{1}{x} = -\log_a x = -f(x)$.
b) $f(x^\alpha) = \log_a x^\alpha = \alpha \log_a x = \alpha f(x)$.
6.26. a) Ta có: $f(x) = \sinh x = \frac{1}{2}(e^x - e^{-x}) \Rightarrow f(-x) = \frac{1}{2}(e^{-x} - e^x) = -f(x), \forall x \in \mathbb{R}$.
Do đó, $\sinh x$ là hàm số lẻ.
b) Ta có: $g(x) = \cosh x = \frac{1}{2}(e^x + e^{-x}) \Rightarrow g(-x) = \frac{1}{2}(e^{-x} + e^x) = g(x), \forall x \in \mathbb{R}$.
Do đó, $\cosh x$ là hàm số chăn.
c) Ta có: $(\cosh x)^2 - (\sinh x)^2 = \frac{1}{4}(e^x + e^{-x})^2 - \frac{1}{4}(e^x - e^{-x})^2 = \frac{1}{4} \cdot 2e^{-x} \cdot 2e^x = 1$.
6.27. a) $p(10) = 100 \cdot (0,97)^{10} \approx 74\%$.
b) $p(25) = 100 \cdot (0,97)^{25} \approx 47\%$.
6.28. Để giải câu a và câu b, ta sử dụng công thức lãi kép theo định kì để tính tổng số tiền thu được $A = P\left(1 + \frac{r}{n}\right)^t$, trong đó $P$ là số tiền vốn ban đầu, $r$ là lãi suất năm ($r$ cho dưới dạng số thập phân), $n$ là số kì tính lãi trong một năm và $t$ là số kì gửi.
a) Ta có: $P = 120, r = 6\% = 0,06, n = 4, t = 20$. Thay vào công thức trên, ta được:
$$
A = 120 \left(1 + \frac{0,06}{4}\right)^{20} = 120 \cdot 1,015^{20} \approx 161,623 \text{ (triệu đồng).}
$$

b) Ta có: $P = 120, r = 6\% = 0,06, n = 12, t = 60$. Thay vào công thức trên, ta được:
$$
A = 120 \left(1 + \frac{0,06}{12}\right)^{60} = 120 \cdot 1,005^{60} \approx 161,862 \text{ (triệu đồng).}
$$

c) Ta sử dụng công thức lãi kép liên tục $A = Pe^{rt}$, ở đây $r$ là lãi suất năm ($r$ cho dưới dạng số thập phân) và $t$ là số năm gửi tiết kiệm.
Ta có: $P = 120, r = 6\% = 0,06, t = 5$ nên
$$
A = 120 \cdot e^{0,06 \cdot 5} = 120 \cdot e^{0,3} \approx 161,983 \text{ (triệu đồng).}
$$

---
*79*

$$
6.29. \text{ a) } m(0) = 25 \cdot \left(\frac{1}{2}\right)^0 = 25 \text{ (g).}
$$

$$
\text{b) } m(2500) = 25 \cdot \left(\frac{1}{2}\right)^{\frac{2500}{1600}} \approx 8,46 \text{ (g).}
$$

$$
6.30. \text{ a) Mức cường độ âm của cuộc trò chuyện bình thường có cường độ âm } 10^{-7} \text{ W/m}^2 \text{ là } L = 10\log\frac{10^{-7}}{10^{-12}} = 50 \text{ (dB).}
$$

$$
\text{b) Ta có: } 10\log\frac{1000}{I_0} = 10 \cdot \left(\log 1000 + \log\frac{I}{I_0}\right) = 30 + 10\log\frac{I}{I_0}.
$$

Vậy mức cường độ âm tăng lên 30 dB.
##�Bài 21 PHƯƠNG TRÌNH, BẤT PHƯƠNG TRÌNH MỮ VÀ LÔGARIT

$$
6.31. \text{ a) } 4^{2x-1} = 8^{x+3} \Leftrightarrow 2^{4x-2} = 2^{3x+9} \Leftrightarrow 4x-2=3x+9 \Leftrightarrow x=11.
$$

$$
\text{b) } 9^{2x} \cdot 27^{x^2} = \frac{1}{3} \Leftrightarrow 3^{4x} \cdot 3^{3x^2} = 3^{-1} \Leftrightarrow 3^{3x^2+4x+1} = 1
$$

$$
\Leftrightarrow 3x^2 + 4x + 1 = 0 \Leftrightarrow \begin{cases} x = -\frac{1}{3} \\ x = -1. \end{cases}
$$

$$
\text{c) } (e^4)^x \cdot e^{x^2} = e^{12} \Leftrightarrow e^{4x} \cdot e^{x^2} = e^{12} \Leftrightarrow e^{x^2+4x-12} = 1
$$

$$
\Leftrightarrow x^2 + 4x - 12 = 0 \Leftrightarrow \begin{cases} x = 2 \\ x = -6. \end{cases}
$$

$$
\text{d) } 5^{2x-1} = 20 \Leftrightarrow 2x-1 = \log_5 20 \Leftrightarrow x = \frac{1}{2}(1+\log_5 20).
$$

$$
6.32. \text{ a) Điều kiện: } x > \frac{1}{4}.
$$

$$
\text{Khi đó: } \log_3(4x-1) = 2 \Leftrightarrow 4x-1=9 \Leftrightarrow x = \frac{5}{2} \text{ (thoả mãn).}
$$

$$
\text{b) Điều kiện: } x > 1. \text{ Khi đó: } \log_2(x^2-1) = \log_2(3x+3) \Leftrightarrow x^2-1=3x+3
$$

$$
\Leftrightarrow x^2 - 3x - 4 = 0 \Leftrightarrow \begin{cases} x = -1 \text{ (loại)} \\ x = 4. \end{cases}
$$

---
*80*

c) Điều kiện: $0 < x \neq 1$. Ta có: $\log_x 81 = 2 \Leftrightarrow x^2 = 81 \Leftrightarrow \begin{cases} x = -9 \text{ (loại)} \\ x = 9. \end{cases}$
d) $\log_2 8^x = -3 \Leftrightarrow 8^x = 2^{-3} \Leftrightarrow 2^{3x} = 2^{-3} \Leftrightarrow 3x = -3 \Leftrightarrow x = -1$.
$$
6.33. \text{a) } 2^{2x-3} > \frac{1}{4} \Leftrightarrow 2^{2x-3} > 2^{-2} \Leftrightarrow 2x-3 > -2 \Leftrightarrow x > \frac{1}{2}.
$$

$$
\text{b) } \left(\frac{1}{2}\right)^{x^2} \geq \left(\frac{1}{2}\right)^{5x-6} \Leftrightarrow x^2 \leq 5x-6 \Leftrightarrow (x-2)(x-3) \leq 0 \Leftrightarrow 2 \leq x \leq 3.
$$

$$
\text{c) } 25^x \leq 5^{4x-3} \Leftrightarrow 5^{2x} \leq 5^{4x-3} \Leftrightarrow 2x \leq 4x-3 \Leftrightarrow x \geq \frac{3}{2}.
$$

$$
\text{d) } 9^x - 3^x - 6 \leq 0 \Leftrightarrow (3^x)^2 - 3^x - 6 \leq 0 \Leftrightarrow (3^x - 3)(3^x + 2) \leq 0 \\ \Leftrightarrow -2 \leq 3^x \leq 3 \Leftrightarrow x \leq 1.
$$

$$
6.34. \text{a) Điều kiện: } x > -\frac{1}{2}.
$$

$$
\text{Ta có: } \log_3(2x + 1) \geq 2 \Leftrightarrow 2x + 1 \geq 3^2 \Leftrightarrow x \geq 4 \text{ (thoả mãn).}
$$

$$
\text{b) Điều kiện: } \frac{1}{3} < x < \frac{9}{2}.
$$

$$
\text{Ta có: } \log_2(3x - 1) < \log_2(9 - 2x) \Leftrightarrow 3x - 1 < 9 - 2x \Leftrightarrow 5x < 10 \Leftrightarrow x < 2.
$$

$$
\text{Kết hợp với điều kiện, ta được: } \frac{1}{3} < x < 2.
$$

$$
\text{c) Điều kiện: } x > \frac{5}{4}.
$$

$$
\text{Ta có: } \log_{\frac{1}{2}}(x + 1) \leq \log_{\frac{1}{2}}(4x - 5) \Leftrightarrow x + 1 \geq 4x - 5 \Leftrightarrow 3x \leq 6 \Leftrightarrow x \leq 2.
$$

$$
\text{Kết hợp với điều kiện, ta được: } \frac{5}{4} < x \leq 2.
$$

$$
\text{d) Điều kiện: } x > \frac{1}{2}. \text{ Ta có: } \log_2(2x - 1) \leq \log_4(x + 1)^2 \\ \Leftrightarrow \log_2(2x - 1) \leq \frac{\log_2(x + 1)^2}{\log_2 4} \Leftrightarrow \log_2(2x - 1) \leq \frac{\log_2(x + 1)^2}{2} \\ \Leftrightarrow \log_2(2x - 1)^2 \leq \log_2(x + 1)^2 \Leftrightarrow (2x - 1)^2 \leq (x + 1)^2 \Leftrightarrow 3x(x - 2) \leq 0 \Leftrightarrow 0 \leq x \leq 2.
$$

$$
\text{Kết hợp với điều kiện, ta được: } \frac{1}{2} < x \leq 2.
$$

---
*81*

- 6.35. a) $y = \frac{1}{3^x - 9}$. Hàm số xác định khi $3^x \neq 9$, tức là $x \neq 2$.
- b) $y = \ln(4 - x^2)$. Hàm số xác định khi $4 - x^2 > 0$, tức là $-2 < x < 2$.
- c) $y = \log\frac{1}{5-x}$. Hàm số xác định khi $\frac{1}{5-x} > 0$, tức là $x < 5$.
- d) $y = \frac{2}{\log_4(x-1)}$. Hàm số xác định khi $\begin{cases} x - 1 > 0 \\ \log_4(x-1) \neq 0 \end{cases} \Leftrightarrow x > 1, x \neq 2$.
- 6.36. a) $760e^{-0,145h} = 320$, ta tìm được $h \approx 5,965$ km. Vậy độ cao của máy bay là khoảng 5,965 km.
- b) $760e^{-0,145h} = 667$, ta tìm được $h \approx 0,9$ km. Vậy độ cao của ngọn núi là khoảng 0,9 km.
- 6.37. a) $730 \cdot (0,82)^t = 500$, ta được $t \approx 1,91$ năm. Vậy chiếc xe có giá trị 500 triệu đồng sau khoảng 2 năm.
- b) $730 \cdot (0,82)^t = 200$, ta được $t \approx 6,52$ năm. Vậy chiếc xe có giá trị 200 triệu đồng sau khoảng 7 năm.
- 6.38. Chi phí hoạt động của công ty đó vào năm thứ 10 sau khi thành lập là:
$$
C(10) = 90 - 50e^{-10} \approx 89,998 \text{ (tỉ đồng).}
$$

- 6.39. Ta có: $7,30 \le -\log[H^+] \le 7,45$
$$
\Leftrightarrow -7,30 \ge \log[H^+] \ge -7,45
$$

$$
\Leftrightarrow 10^{-7,30} \ge [H^+] \ge 10^{-7,45}.
$$

Vậy nồng độ ion hydrogen trong $[5,01 \cdot 10^{-8}; 3,55 \cdot 10^{-8}]$
- 6.40. a) $100 = 10 \log \frac{l}{10^{-12}}$, ta tìm được $l = 0,01$.
- b) Ta có: $70 \le 10 \log \frac{l}{10^{-12}} \le 85$.
$10^{-5} \le l \le 10^{-3,5}$.
Vậy độ âm thay đổi trong đoạn $[10^{-5}; 10^{-3,5}]$.
---
*82*

## # BÀI TẬP CUỐI CHƯƠNG VI

## A - Trắc nghiệm

- 6.41. A.
- 6.42. A.
- 6.43. C.
- 6.44. C.
- 6.45. D.
- 6.46. B.
- 6.47. D.
- 6.48. A.
- 6.49. C.
- 6.50. D.
- 6.51. A.
- 6.52. D.
## B - Tự luận

- 6.53. Ta tính lần lượt như sau:
$$
\log_4 8 = \frac{\log_2 8}{\log_2 4} = \frac{3}{2}; \log_{\frac{1}{8}} 16 = \frac{\log_2 16}{\log_2 \frac{1}{8}} = \frac{4}{\log_2 2^{-3}} = -\frac{4}{3},
$$

$$
4^{\log_2 3} = (2^{\log_2 3})^2 = 3^2 = 9.
$$

Thay các kết quả vào A, ta được: $A = 2 \cdot \frac{3}{2} - 3 \cdot \left(-\frac{4}{3}\right) + 9 = 16$. $A = 16$.
- 6.54. a) Điều kiện: $x \neq 3, x \neq 7$. Khi đó, ta có:
$$
\begin{aligned} \frac{x+5}{32^{x-7}} &= 0,25 \cdot 128^{\frac{x+17}{x-3}} \Leftrightarrow 2^{5 \cdot \frac{x+5}{x-7}} = 2^{-2} \cdot 2^{7 \cdot \frac{x+17}{x-3}} \Leftrightarrow 2^{\frac{5(x+5)}{x-7}} = 2^{-2+\frac{7(x+17)}{x-3}} \\ \Leftrightarrow \frac{5(x+5)}{x-7} &= -2 + \frac{7(x+17)}{x-3} \end{aligned}
$$

$$
\Leftrightarrow 5(x+5)(x-3) = -2(x-7)(x-3) + 7(x+17)(x-7) \Leftrightarrow x = 10.
$$

Kết hợp với điều kiện, ta được nghiệm của phương trình đã cho là $x = 10$.
- b) Điều kiện: $x > 1$. Khi đó, ta có:
$$
\log_2 x + \log_2(x-1) = 1 \Leftrightarrow \log_2 x(x-1) = 1 \Leftrightarrow x(x-1) = 2 \Leftrightarrow x^2 - x - 2 = 0.
$$

Giải phương trình trên ta được hai nghiệm $x_1 = -1, x_2 = 2$. Chỉ có nghiệm $x = 2$ thoả mãn điều kiện. Vì vậy nghiệm của phương trình đã cho là $x = 2$.
$$
6.55. a) \left(\frac{1}{2}\right)^{3x-1} \geq 4 \cdot 2^x \Leftrightarrow 2^{1-3x} \geq 2^{2+x} \Leftrightarrow 1-3x \geq 2+x \Leftrightarrow x \leq -\frac{1}{4}.
$$

- b) Điều kiện: $1 < x < 3$. Khi đó, ta có:
$$
\begin{aligned} 2\log(x-1) &> \log(3-x) + 1 \Leftrightarrow \log(x-1)^2 > \log 10(3-x) \\ \Leftrightarrow (x-1)^2 &> 10(3-x) \Leftrightarrow x^2 + 8x - 29 > 0. \end{aligned}
$$

Giải bất phương trình này ta được $x > -4 + 3\sqrt{5}$ hoặc $x < -4 - 3\sqrt{5}$.
Kết hợp với điều kiện, ta được $-4 + 3\sqrt{5} < x < 3$.
---
*83*

- 6.56. a) Đồ thị của hai hàm số $y = e^x$ và $y = \ln x$ trên cùng một hệ trục toạ độ như hình sau:
- b) Xét điểm $A(x_0, e^{x_0})$ nằm trên đồ thị hàm số $y = e^x$.
Viết phương trình đường thẳng đi qua $A$ vuông góc với đường thẳng $y = x$:
$$
d: y = -x + x_0 + e^{x_0}.
$$

Toạ độ giao điểm của đường thẳng $d$ và đường thẳng $y = x$ là điểm
$$
B\left(\frac{x_0 + e^{x_0}}{2}, \frac{x_0 + e^{x_0}}{2}\right).
$$

Gọi $A'$ là điểm đối xứng của $A$ qua đường thẳng $y = x$. Ta tìm được $A'(e^{x_0}; x_0)$.
Khi đó $A'$ thuộc đồ thị hàm số $y = \ln x$.
---
*84*

Tương tự, nếu điểm $B(x_0; \ln x_0)$ nằm trên đồ thị hàm số $y = \ln x$ thì ta cũng có thể tìm toạ độ của điểm $B'$ đối xứng với $B$ qua đường thẳng $y = x$ và chứng minh $B'$ thuộc đồ thị hàm số $y = e^x$.
Vậy hai đồ thị đã cho đối xứng với nhau qua đường thẳng $y = x$.
Chú ý. Tổng quát, có thể chứng minh rằng đồ thị của hai hàm số $y = a^x$ và $y = \log_a x$ ($0 < a \neq 1$) đối xứng với nhau qua đường phân giác của góc phần tư thứ nhất (tức là đường thẳng $y = x$).
$$
6.57. f(x) = \log_3(2x + 1) - 2.
$$

a) Tập xác định của hàm số là $\left(-\frac{1}{2}; +\infty\right)$.
$$
\text{b) } f(40) = \log_3(2 \cdot 40 + 1) - 2 = 2.
$$

Điểm tương ứng trên đồ thị hàm số là (40; 2).
$$
\text{c) } f(x) = 3 \Leftrightarrow \log_3(2x + 1) - 2 = 3 \Leftrightarrow \log_3(2x + 1) = 5 \Leftrightarrow 2x + 1 = 3^5 \Leftrightarrow x = 121.
$$

Điểm tương ứng trên đồ thị hàm số là (121; 3).
d) Gọi $A(x_0; 0)$ là giao điểm của đồ thị hàm số $f(x) = \log_3(2x + 1) - 2$ với trục hoành. Khi đó $\log_3(2x_0 + 1) - 2 = 0 \Leftrightarrow 2x_0 + 1 = 9 \Leftrightarrow x_0 = 4$.
Vậy giao điểm cần tìm là (4; 0).
6.58. Chi phí cho mỗi lần thay dầu ô tô sau 5 năm nữa là:
$$
C(5) = 800(1 + 0,04)^5 \approx 973 \text{ (nghìn đồng).}
$$

6.59. a) $100\left(\frac{1}{2}\right)^{\frac{t}{138}} = 50$, ta được $t = 138$.
Vậy sau 138 ngày thì khối lượng polonium-210 còn 50 g.
b) $100\left(\frac{1}{2}\right)^{\frac{t}{138}} = 10$, ta được $t \approx 458,43$.
Vậy sau khoảng 458,43 ngày thì khối lượng polonium-210 còn 10 g.
6.60. a) Khoảng thời gian giữa hai nốt khi tần số thay đổi từ 443 Hz về 415 Hz là $1200 \cdot \log_2 \frac{443}{415} \approx 113$ (cent).
b) $55 = 1200 \cdot \log_2 \frac{225}{b}$, ta được $b \approx 218$.
Vậy tần số cuối cùng cần tìm là 218 Hz.
---
*85*

CHƯƠNG VII – QUAN HỆ VUÔNG GÓC TRONG KHÔNG GIAN
## Bài 22 HAI ĐƯỜNG THỂNG VUÔNG GÓC

7.1. (H.7.21) Vì $BC // AD$ nên
$$
(BC, SA) = (AD, SA) = \overline{SAD} = 60^{\circ} \text{ và}
$$

$$
(BC, SM) = (AD, SM) = 90^{\circ}.
$$

> *Hình 7.21*

7.2. (H.7.22) Vì $ABCD$ là hình thoi và $A'C' // AC$ nên
$$
(A'C', BD) = (AC, BD) = 90^{\circ}.
$$

Vì $BB' // AA'$ nên
$$
(AD, BB') = (AD, AA') = 180^{\circ} - \overline{A'AD} = 60^{\circ} \text{ và}
$$

$$
(A'D, BB') = (A'D, AA') = \overline{AA'D} = 30^{\circ}.
$$

> *Hình 7.22*

7.3. (H.7.23) Lấy $K$ là trung điểm của cạnh $BC$, ta có: $NK$ và $MK$ lần lượt là đường trung bình của tam giác $BCD$ và tam giác $ABC$ nên $NK = a$, $MK = a\sqrt{2}$.
Do đó, $MN^2 = 3a^2 = NK^2 + MK^2$ suy ra tam giác $MNK$ vuông tại $K$, hay $MK \perp NK$, mà $MK // AB$ và $NK // CD$ nên $(AB, CD) = (MK, NK) = 90^{\circ}$, hay $AB \perp CD$.
> *Hình 7.23*

7.4. (H.7.24) a) Ta có: $BD^2 = SB^2 + SD^2 = 2a^2$ nên $\triangle SBD$ vuông tại $S$, mà $MN // SB$, suy ra $(MN, SD) = (SB, SD) = 90^{\circ}$.
Với $O$ là giao điểm của $AC$ và $BD$ thì $MO // SC$.
$$
\text{Khi đó } (MO, SB) = (SC, SB) = \overline{BSC} = 60^{\circ}.
$$

b) Vì $ON // BC$ nên $(SN, BC) = (SN, ON) = \overline{SNO}$.
Ta có $SO = \frac{a\sqrt{2}}{2}$; $ON = \frac{a}{2}$ và tam giác $SNO$ vuông tại $O$ nên $\tan \overline{SNO} = \frac{SO}{ON} = \sqrt{2}$. Vì $\tan(SN, BC) = \sqrt{2}$.
> *Hình 7.24*

---
*86*

- 7.5. (H.7.25) Gọi A, B là hai điểm tại hai vị trí chân thang và C, D là hai điểm tại hai vị trí ngọn thang, EF là đường chân tường.
Ta có $EF // AB$ nên $(EF, AC) = (AB, AC) = \widehat{BAC}$.
Kẻ CH vuông góc với AB tại H, khi đó
$$
AH = \frac{AB - CD}{2} = 10 \text{ (cm)} = 0,1 \text{ (m)}.
$$

Tam giác ACH vuông tại H nên
$$
\cos \widehat{CAH} = \frac{AH}{AC} = \frac{0,1}{6} = \frac{1}{60},
$$

suy ra $\widehat{CAH} \approx 89,05^\circ$.
Vậy góc tạo giữa đường thẳng chân tường và cạnh cột thang bằng khoảng 89,05°.
> *Hình 7.25*

##�Bài 23 ĐƯỜNG THỂNG VUÔNG GÓC VỚI MẠT PHẢNG

- 7.6. (H.7.26)
a) Ta có: $BC \perp AB$ và $SA \perp (ABC)$ nên $SA \perp BC$, suy ra $BC \perp (SAB)$.
b) Vì $BC \perp (SAB)$ nên $BC \perp AM$, mà $AM \perp SB$, suy ra $AM \perp (SBC)$.
c) Vì $AM \perp (SBC)$ nên $AM \perp SC$, mà $AN \perp SC$, suy ra $SC \perp (AMN)$.
> *Hình 7.26*

- 7.7. (H.7.27)
a) Vì $OA \perp OB$, $OA \perp OC$ nên $OA \perp (OBC)$, suy ra $OA \perp BC$.
Vì $OH \perp (ABC)$ nên $OH \perp BC$, suy ra $BC \perp (OAH)$.
b) Vì $BC \perp (OAH)$ nên $BC \perp AH$. Tương tự, $CA \perp BH$, do đó H là trực tâm của tam giác ABC.
c) Gọi K là giao điểm của AH và BC, ta có: $OK \perp BC$ và $OA \perp OK$ nên $OK$ là đường cao của tam giác vuông OBC và $OH$ là đường cao của tam giác vuông OAK.
> *Hình 7.27*

---
*87*

Áp dụng hệ thức lượng trong các tam giác vuông OBC và OAK, ta có:
$$
\frac{1}{OH^2} = \frac{1}{OA^2} + \frac{1}{OK^2} \text{ và } \frac{1}{OK^2} = \frac{1}{OB^2} + \frac{1}{OC^2}.
$$

$$
\text{Từ đó suy ra: } \frac{1}{OH^2} = \frac{1}{OA^2} + \frac{1}{OB^2} + \frac{1}{OC^2}.
$$

- 7.8. (H.7.28) Gọi M là trung điểm của BC, ta có: $BC \perp AM, BC \perp MD$. Do đó $BC \perp (AMD)$, suy ra $BC \perp AD$.
> *Hình 7.28*

- 7.9. (H.7.29) a) Vì $AA' \perp (ABC)$, $AA' // BB'$ và $(ABC) // (A'B'C')$ nên $BB' \perp (A'B'C')$. b) Vì $BC \perp AB, BC \perp BB'$ nên $BC \perp (ABB'A')$, mà $BC // B'C'$, suy ra $B'C' \perp (ABB'A')$.
> *Hình 7.29*

- 7.10. (H.7.30) a) Vì O là giao điểm của AC và BD nên O là trung điểm của AC và BD, suy ra $SO \perp AC, SO \perp BD$. Do đó $SO \perp (ABCD)$. b) Vì $AC \perp BD, AC \perp SO$ nên $AC \perp (SBD)$. Tương tự, ta được $BD \perp (SAC)$.
> *Hình 7.30*

- 7.11. (H.7.31) a) Vì $BC \perp SA, BC \perp AH$ nên $BC \perp (SAH)$. Gọi M là giao điểm của AH và BC, ta có: $BC \perp (SAM)$, suy ra $BC \perp SM$, mà K là trực tâm của tam giác SBC nên $SM$ đi qua K. Do đó, $SK, AH, BC$ đồng quy tại M. b) Vì $SA \perp (ABC)$ nên $SA \perp CH$, mà $CH \perp AB$, suy ra $CH \perp (SAB)$. Do đó $CH \perp SB$, lại có $SB \perp CK$ nên $SB \perp (CHK)$. Từ đó ta có $SB \perp HK$, tương tự, ta chứng minh được $SC \perp (BHK)$, suy ra $SC \perp HK$. Do đó $HK \perp (SBC)$.
> *Hình 7.31*

- 7.12. Vì dây dội song song với cây cột và dây dội vuông góc với mặt phẳng sàn nên cây cột vuông góc với mặt phẳng sàn.
---
*88*

## Bài 24 PHÉP CHIẾU VUÔNG GÓC. GÓC GIỮA ĐƯỜNG THỂNG VÀ MẠT PHẢNG

- 7.13. (H.7.32) Kẻ $AH \perp (BCD)$ tại $H$, ta có $BH$ là hình chiếu vuông góc của $AB$ trên mặt phẳng $(BCD)$ nên góc giữa đường thẳng $AB$ và mặt phẳng $(BCD)$ bằng góc giữa hai đường thẳng $AB$ và $BH$, mà $(AB, BH) = \overline{ABH}$.
Vì $AB = AC = AD$ nên $HD = HB = HC$, hay $H$ là tâm của tam giác $BCD$, suy ra $BH = \frac{a\sqrt{3}}{3}$.
Từ đó ta tính được: $\cos \overline{ABH} = \frac{BH}{AB} = \frac{\sqrt{3}}{3}$.
Vậy côsin của góc giữa đường thẳng $AB$ và mặt phẳng $(BCD)$ bằng $\frac{\sqrt{3}}{3}$.
> *Hình 7.32*

- 7.14. (H.7.33)
a) Vì $SA \perp (ABCD)$ nên $AC$ là hình chiếu vuông góc của $SC$ trên mặt phẳng $(ABCD)$, do đó góc giữa đường thẳng $SC$ và mặt phẳng $(ABCD)$ bằng góc giữa hai đường thẳng $SC$ và $AC$, mà $(SC, AC) = \overline{SCA}$. Vì tam giác $SAC$ vuông cân tại $A$ nên $\overline{SCA} = 45^\circ$. vậy góc giữa đường thẳng $SC$ và mặt phẳng $(ABCD)$ bằng $45^\circ$.
b) Ta có: $BC \perp AB$, $BC \perp SA$ nên $BC \perp (SAB)$, suy ra $SB$ là hình chiếu vuông góc của $SC$ trên mặt phẳng $(SAB)$, góc giữa đường thẳng $SC$ và mặt phẳng $(SAB)$ bằng góc giữa hai đường thẳng $SC$ và $SB$.
Ta có: $(SB, SC) = \overline{BSC}$. Xét tam giác $SBC$ vuông tại $B$, có:
$$
SB = \sqrt{SA^2 + AB^2} = a\sqrt{3}, BC = a.
$$

Do đó, $\tan \overline{BSC} = \frac{BC}{SB} = \frac{\sqrt{3}}{3}$. vậy tang của góc giữa đường thẳng $SC$ và mặt phẳng $(SAB)$ bằng $\frac{\sqrt{3}}{3}$.
> *Hình 7.33*

- 7.15. (H.7.34)
a) Kẻ $BH \perp AC$ tại $H$, mà $SA \perp (ABC)$ nên $SA \perp BH$, suy ra $BH \perp (SAC)$. Do đó, $SH$ là hình chiếu vuông góc của $SB$ trên mặt phẳng $(SAC)$ nên góc giữa
> *Hình 7.34*

---
*89*

đường thẳng $SB$ và mặt phẳng ($SAC$) bằng góc giữa hai đường thẳng $SB$ và $SH$, mà $(SB,SH) = \overline{BSH}$.
Ta tính được: $BH = \frac{a\sqrt{2}}{2}$, $SH = \frac{a\sqrt{26}}{2}$, suy ra $\tan \overline{BSH} = \frac{BH}{SH} = \frac{\sqrt{13}}{13}$.
b) Kẻ $AK \perp SB$ tại $K$, mà $BC \perp (SAB)$ nên $BC \perp AK$, suy ra $AK \perp (SBC)$. Do đó $CK$ là hình chiếu vuông góc của $AC$ trên $(SBC)$, suy ra góc giữa đường thẳng $AC$ và $(SBC)$ bằng góc giữa hai đường thẳng $AC$ và $CK$, mà $(AC,CK) = \overline{ACK}$.
Ta có: $AK = \frac{SA \cdot AB}{SB} = a\sqrt{\frac{6}{7}}$, suy ra $\sin \overline{ACK} = \frac{AK}{AC} = \sqrt{\frac{3}{7}}$.
### 7.16. (H.7.35)

Gọi $O$ là giao điểm của $A'C'$ và $B'D'$. Ta có: $A'O$ là hình chiếu vuông góc của $AA'$ trên mặt phẳng ($A'B'C'D'$), góc giữa đường thẳng $AA'$ và mặt phẳng ($A'B'C'D'$) bằng góc giữa $AA'$ và $A'O$. Mà $(AA',A'O) = \overline{AA'O}$, ta lại
có $A'O = \frac{a\sqrt{2}}{2}$. Do đó $\cos \overline{AA'O} = \frac{OA'}{AA'} = \frac{1}{2}$,
suy ra $\overline{AA'O} = 60^\circ$. Vì góc giữa đường thẳng $AA'$ và mặt phẳng ($A'B'C'D'$) bằng $60^\circ$.
> *Hình 7.35*

### 7.17. (H.7.36)

a) Ta có: $SO \perp AC$; $SO \perp BD$ nên $SO \perp (ABCD)$.
b) Vì $AO \perp (SBD)$ nên $SO$ là hình chiếu vuông góc của $SA$ trên mặt phẳng $(SBD)$, do đó góc giữa đường thẳng $SA$ và mặt phẳng $(SBD)$ bằng góc giữa hai đường thẳng $SA$ và $SO$. Mà $(SA,SO) = \overline{ASO}$ nên góc giữa đường thẳng $SA$ và mặt phẳng $(SBD)$ bằng góc $ASO$.
Xét tam giác $SAC$ có $SA^2 + SC^2 = AC^2$ và $SA = SC$ nên tam giác $SAC$ vuông cân tại $S$, suy ra $\overline{ASO} = 45^\circ$. Vì góc giữa đường thẳng $SA$ và mặt phẳng $(SBD)$ bằng $45^\circ$.
c) Kẻ $OK \perp BC$ tại $K$, $OH \perp SK$ tại $H$ thì ta chứng minh được $OH \perp (SBC)$, suy ra $HM$ là hình chiếu vuông góc của $OM$ trên mặt phẳng $(SBC)$, do đó góc giữa đường thẳng $OM$ và mặt phẳng $(SBC)$ bằng góc giữa hai đường thẳng $OM$ và $MH$, mà $(OM, MH) = \overline{OMH}$ nên góc giữa đường thẳng $OM$ và mặt phẳng $(SBC)$ bằng góc $OMH$ hay $\overline{OMH} = \alpha$.
> *Hình 7.36*

---
*90*

Ta có: $OM = \frac{a}{2}$, $OK = \frac{a}{2}$, $SO = \frac{a\sqrt{2}}{2}$.
Tam giác SOK vuông tại O, đường cao OH nên $OH = \frac{SO \cdot OK}{SK} = \frac{a\sqrt{6}}{6}$.
Vì tam giác OMH vuông tại H nên $\sin \alpha = \sin \widehat{OMH} = \frac{OH}{OM} = \frac{\sqrt{6}}{3}$.
- 7.18. (H.7.37) Gọi A là vị trí con điều, B là vị trí đâu dây điều trên mặt đất, H là hình chiếu vuông góc của A trên mặt đất.
Tam giác ABH vuông tại H, góc ABH bằng $60^\circ$ và $AB = 10 \text{ m} = 1\,000 \text{ cm}$.
Ta có: $AH = AB \cdot \sin 60^\circ \approx 866 (\text{cm})$.
> *Hình 7.37*

## Bài 25 HAI MẠT PHẢNG VUÔNG GÓC

- 7.19. (H.7.38)
a) Vì M là trung điểm của CD nên $CD \perp BM$, $CD \perp AM$, do đó $CD \perp (ABM)$, suy ra $CD \perp AH$, ta lại có $AH \perp BM$ nên $AH \perp (BCD)$.
b) Vì $AM \perp CD$, $BM \perp CD$ nên góc giữa hai mặt phẳng (ACD) và (BCD) bằng góc giữa hai đường thẳng $AM$ và $BM$, mà $(AM, BM) = \widehat{AMB}$ nên góc giữa hai mặt phẳng (ACD) và (BCD) bằng $\widehat{AMB}$.
Ta có: $HM = \frac{1}{3}BM = \frac{a\sqrt{3}}{6}$ và $AM = \frac{a\sqrt{3}}{2}$, tam giác AHM vuông tại H nên $\cos \widehat{AMB} = \frac{HM}{AM} = \frac{1}{3}$.
> *Hình 7.38*

- 7.20. (H.7.39) Vì M là trung điểm của AB nên $AB \perp CM$, $AB \perp DM$, suy ra $AB \perp (CDM)$.
Vì hai mặt phẳng (ABC) và (ABD) đều chứa đường thẳng AB nên $(ABC) \perp (CDM)$, $(ABD) \perp (CDM)$.
> *Hình 7.39*

---
*91*

### 7.21. (H.7.40)

a) Ta có $SA \perp (ABCD)$ nên $SA \perp BD$ mà $BD \perp AC$, do đó $BD \perp (SAC)$.
Vì mặt phẳng $(SBD)$ chứa $BD$ nên $(SBD) \perp (SAC)$.
b) Ta có $BD \perp (SAC)$ nên $BD \perp SC$ mà $SC \perp OH$, do đó $SC \perp (BDH)$.
Vì mặt phẳng $(SBC)$ chứa $SC$ nên $(SBC) \perp (BDH)$.
c) Ta có: $SC = \sqrt{SA^2 + AC^2} = \frac{3a\sqrt{2}}{2}$.
Vì $\triangle CHO \sim \triangle CAS$ nên $\frac{HO}{AS} = \frac{CO}{CS}$, suy ra $HO = \frac{CO \cdot AS}{CS} = \frac{a}{2} = \frac{BD}{2}$.
Do đó, tam giác $BDH$ vuông tại $H$, suy ra $\widehat{BHD} = 90^\circ$.
Ta lại có $BH \perp SC$, $DH \perp SC$ nên $(SBC) \perp (SCD)$.
> *Hình 7.40*

### 7.22. (H.7.41)

a) Gọi $O$ là giao điểm của $AC$ và $BD$. Khi đó $SO \perp (ABCD)$ nên $SO \perp AB$, kẻ $OH \perp AB$ tại $H$ thì $AB \perp (SOH)$, suy ra $AB \perp SH$. Do đó, góc giữa hai mặt phẳng $(SAB)$ và $(ABCD)$ bằng góc giữa hai đường thẳng $SH$ và $HO$, mà $(SH, HO) = \widehat{SHO}$ nên góc giữa hai mặt phẳng $(SAB)$ và $(ABCD)$ bằng $\widehat{SHO}$.
Ta tính được $OH = \frac{a}{2}$, $SH = \frac{a\sqrt{3}}{2}$, suy ra $\cos \widehat{SHO} = \frac{OH}{SH} = \frac{\sqrt{3}}{3}$.
b) Gọi $K$ là trung điểm của $SB$. Khi đó $AK \perp SB$, $CK \perp SB$, suy ra góc giữa hai mặt phẳng $(SAB)$ và $(SBC)$ bằng góc giữa hai đường thẳng $AK$ và $CK$.
Ta có: $AK = CK = \frac{a\sqrt{3}}{2}$, $AC = a\sqrt{2}$.
Áp dụng định lí côsin trong tam giác $ACK$, ta có:
$$
\cos \widehat{AKC} = \frac{AK^2 + CK^2 - AC^2}{2 \cdot AK \cdot CK} = \frac{-1}{3}, \text{ suy ra } \cos(AK, CK) = -\cos \widehat{AKC} = \frac{1}{3}.
$$

Vậy côsin góc giữa hai mặt phẳng $(SAB)$ và $(SBC)$ bằng $\frac{1}{3}$.
> *Hình 7.41*

### 7.23. (H.7.42)

a) Gọi $O$ là giao điểm của $AC$ và $BD$, ta có: $AO \perp BD$, $A'O \perp BD$ nên góc giữa hai mặt phẳng $(A'BD)$ và $(ABCD)$ bằng góc giữa hai đường thẳng $AO$, $A'O$ mà
---
*92*

$(AO, A'O) = \overline{AOA'}$ nên góc giữa hai mặt phẳng $(A'BD)$ và $(ABCD)$ bằng $\overline{AOA'}$. Ta có:
$$
OA = \frac{a\sqrt{2}}{2}, OA' = \sqrt{OA^2 + AA'^2} = \frac{a\sqrt{6}}{2}.
$$

$$
\text{Suy ra } \cos \overline{AOA'} = \frac{AO}{A'O} = \frac{\sqrt{3}}{3}.
$$

b) Vì $A'O \perp BD$, $CO' \perp BD$ nên góc nhị diện $[A', BD, C']$ bằng $\overline{A'OC'}$.
$$
\text{Ta có } OA' = OC' = \frac{a\sqrt{6}}{2}, A'C' = a\sqrt{2} \text{ nên } \cos \overline{A'OC'} = \frac{OA'^2 + OC'^2 - A'C'^2}{2 \cdot OA' \cdot OC'} = \frac{2}{9}.
$$

> *Hình 7.42*

7.24. (H.7.43) Ta có $SO \perp BD$, $CO \perp BD$ nên góc nhị diện $[S, BD, C]$ bằng $\overline{SOC}$. Vì tam giác $SAO$ vuông tại $A$
$$
\text{nên } SO = \sqrt{SA^2 + AO^2} = \frac{a\sqrt{6}}{2} \text{ và}
$$

$$
\cos \overline{SOC} = -\cos \overline{SOA} = -\frac{OA}{SO} = -\frac{\sqrt{3}}{3}.
$$

Kẻ $BM \perp SC$ tại $M$ thì $DM \perp SC$ nên $[B, SC, D] = \overline{BMD}$.
Ta có $BC \perp (SAB)$ nên tam giác $SBC$ vuông tại $B$, tính được $SB = a\sqrt{2}$, $SC = a\sqrt{3}$ và $DM = BM = \frac{SB \cdot BC}{SC} = \frac{a\sqrt{6}}{3}$. Áp dụng định lí côsin trong tam giác $BDM$, ta có: $\cos \overline{BMD} = \frac{BM^2 + DM^2 - BD^2}{2 \cdot BM \cdot DM} = -\frac{3}{4}$.
> *Hình 7.43*

7.25. (H.7.44)
a) Ta có $(SAD) \perp (ABCD)$ và $SH \perp AD$ nên $SH \perp (ABCD)$, suy ra góc giữa đường thẳng $SC$ và mặt phẳng $(ABCD)$ bằng góc giữa hai đường thẳng $SC$ và $CH$, mà $(SC, CH) = \overline{SCH}$, ta tính
$$
\text{được } SH = \frac{a\sqrt{3}}{2}, HC = \frac{a\sqrt{5}}{2} \text{ và } SC = a\sqrt{2}.
$$

$$
\text{Do đó } \cos \overline{SHC} = \frac{HC}{SC} = \frac{\sqrt{10}}{4}.
$$

b) Ta có $DM \perp CH$, $DM \perp SH$ nên $DM \perp (SCH)$. hơn nữa, mặt phẳng $(SDM)$ chứa đường thẳng $DM$ nên $(SDM) \perp (SCH)$.
> *Hình 7.44*

---
*93*

- 7.26. (H.7.45) Gọi $a$ là giao tuyến của mặt phẳng nằm ngang và mặt phẳng nằm nghiêng. Phương của lực hút trái đất vuông góc với mặt phẳng nằm ngang, phương của phản lực vuông góc với mặt phẳng nghiêng nên phương của hai lực nói trên đều vuông góc với đường thẳng $a$, do đó đường thẳng $a$ vuông góc với mặt phẳng ($P$) chứa hai phương của hai lực đó. Vì tổng hợp lực của trọng lực và phản lực là một lực có phương nằm trên mặt phẳng ($P$) nên phương đó vuông góc với $a$. Do đó, viên bi lăn đọc theo đường thẳng vuông góc với đường thẳng $a$.
> *Hình 7.45*

## Bài 26 KHOẢNG CÁCH

7.27. (H.7.46)
a) Vì $BC'$ vuông góc với cả hai đường thẳng $AB$ và $C'D'$ nên $d(AB, C'D') = BC' = a\sqrt{2}$.
b) Vì $AC // (A'B'C'D')$ nên
$$
d(AC, (A'B'C'D')) = d(A, (A'B'C'D')) = AA' = a.
$$

c) Gọi $O'$ là giao điểm của $A'C'$ và $B'D'$, ta có $AO' \perp B'D'$, theo định lí Pythagore, áp dụng cho
tam giác $AA'O'$ vuông tại $A'$ thì $AO' = \frac{a\sqrt{6}}{2}$. Do đó $d(A, B'D') = AO' = \frac{a\sqrt{6}}{2}$.
d) Ta có: $d(AC, B'D') = d(AC, (A'B'C'D')) = d(A, (A'B'C'D')) = AA' = a$.
> *Hình 7.46*

7.28. (H.7.47)
a) Kẻ $BH \perp AC$ tại $H$, mà $SA \perp (ABC)$ nên $SA \perp BH$, suy ra $BH \perp (SAC)$. Do đó $d(B, (SAC)) = BH = \frac{a\sqrt{3}}{2}$.
b) Kẻ $AM \perp BC$ tại $M$ và $AK \perp SM$ tại $K$ thì $AK \perp (SBC)$, suy ra $d(A, (SBC)) = AK$.
$$
\text{Ta có: } \frac{1}{AK^2} = \frac{1}{SA^2} + \frac{1}{AM^2} = \frac{19}{12a^2},
$$

> *Hình 7.47*

---
*94*

suy ra $AK = 2a\sqrt{\frac{3}{19}}$. Vì vậy $d(A, (SBC)) = 2a\sqrt{\frac{3}{19}}$.
c) Dựng hình bình hành $ABCD$ thì $AB \parallel (SCD)$ và mặt phẳng $(SCD)$ chứa $SC$ nên $d(AB, SC) = d(AB, (SCD))$. Mà $d(AB, (SCD)) = d(A, (SCD))$, tính tương
tự như câu b ta được: $d(A, (SCD)) = 2a\sqrt{\frac{3}{19}}$. Vì vậy $d(AB, SC) = 2a\sqrt{\frac{3}{19}}$.
### 7.29. (H.7.48)

a) Kẻ $SH$ vuông góc với $BC$ tại $H$ thì $SH \perp (ABC)$,
suy ra $d(S, (ABC)) = SH = \frac{a\sqrt{3}}{2}$.
b) Kẻ $HK$ vuông góc với $AC$ tại $K$, $HQ$ vuông góc với $SK$ tại $Q$ thì $d(H, (SAC)) = HQ$.
Ta có: $AB = \frac{a}{2}$, $HK = \frac{a}{4}$ và tam giác $SHK$ vuông
tại $H$, đường cao $HQ$ nên $HQ = \frac{SH \cdot HK}{SK} = \frac{a\sqrt{39}}{26}$.
Lại có $H$ là trung điểm của $BC$ nên $d(B, (SAC)) = 2d(H, (SAC)) = \frac{a\sqrt{39}}{13}$.
c) Dựng hình bình hành $ABMC$, chứng minh được $ABMC$ là hình chữ nhật.
Khi đó $AB \parallel (SCM)$ và mặt phẳng $(SMC)$ chứa $SC$ nên
$d(AB, SC) = d(AB, (SCM)) = d(B, (SCM)) = 2d(H, (SCM))$.
Kẻ $HN$ vuông góc với $CM$ tại $N$, $HE$ vuông góc với $SN$ tại $N$ thì $HE \perp (SCM)$,
suy ra $d(H, (SCM)) = HE$. Ta có: $HN = \frac{BM}{2} = \frac{a\sqrt{3}}{4}$, tam giác $SHN$ vuông tại $H$,
đường cao $HE$ nên $HE = \frac{SH \cdot HN}{SN} = \frac{a\sqrt{15}}{10}$. Vì vậy $d(AB, SC) = \frac{a\sqrt{15}}{5}$.
> *Hình 7.48*

### 7.30. (H.7.49)

a) Kẻ $AH$ vuông góc với $BD$ tại $H$.
Khi đó $AH \perp (BB'D'D)$, suy ra
$d(A, (BB'D'D)) = AH = \frac{AB \cdot AD}{BD} = \frac{a\sqrt{6}}{3}$.
b) Ta có: $CD' \parallel (A'BD)$ nên
$d(CD', BD) = d(CD', (A'BD)) = d(C, (A'BD))$.
> *Hình 7.49*

---
*95*

Vì $AC$ cắt $BD$ tại trung điểm của $AC$ nên $d(C, (A'BD)) = d(A, (A'BD))$.
Kẻ $AK$ vuông góc với $A'H$ tại $K$. Khi đó $AK \perp (A'BD)$, suy ra
$$
d(A, (A'BD)) = AK = \frac{AH \cdot AA'}{A'H} = \frac{a\sqrt{66}}{11}. \quad \text{Vậy } d(CD', BD) = \frac{a\sqrt{66}}{11}.
$$

7.31. (H.7.50)
a) Kẻ $AH$ vuông góc với $B'C'$ tại $H$ thì $d(A, B'C') = AH$.
$$
\text{Ta có: } AB' = AC' = B'C' = a\sqrt{2} \text{ nên } AH = \frac{a\sqrt{6}}{2}.
$$

$$
\text{Vậy } d(A, B'C') = \frac{a\sqrt{6}}{2}.
$$

b) Vì $BC \parallel (AB'C')$ nên
$$
d(BC, AB') = d(BC, (AB'C')) = d(C, (AB'C')).
$$

Mà $CA'$ cắt $AC'$ tại trung điểm của $CA'$ nên
$$
d(C, (AB'C')) = d(A', (AB'C')).
$$

$$
\text{Đặt } d(A', (AB'C')) = h \text{ thì } \frac{1}{h^2} = \frac{1}{A'A^2} + \frac{1}{A'B'^2} + \frac{1}{A'C'^2} = \frac{3}{a^2}, \text{ suy ra } h = \frac{a\sqrt{3}}{3}.
$$

$$
\text{Vậy } d(BC, AB') = \frac{a\sqrt{3}}{3}.
$$

> *Hình 7.50*

7.32. (H.7.51). Gọi $AB$ là giao tuyến của mặt phẳng mái nhà và mặt phẳng nằm ngang, $AD$ là đường thẳng nằm trên mái nhà và vuông góc với $AB$, đường thẳng $DE$ là chiếc cột vuông góc với mái nhà, đường thẳng $AE$ nằm trên mặt phẳng nằm ngang, khi đó tam giác $ADE$ vuông tại $D$, đường thẳng $AE$ là hình chiếu vuông góc của $DE$ trên mặt phẳng nằm ngang, mà góc $DAE$ bằng $30^\circ$ nên góc giữa hai đường thẳng $DE$ và $AE$ bằng $60^\circ$.
Vậy góc giữa đường thẳng $DE$ (chiếc cột) và mặt phẳng nằm ngang bằng góc giữa hai đường thẳng $DE$ và $AE$ bằng $60^\circ$.
> *Hình 7.51*

---
*96*

Bài 27 THẾ TÍCH
- 7.33. (H.7.52) Ta có: $SA = AB \cdot \tan 60^{\circ} = a\sqrt{3}$;
$$
S_{ABC} = \frac{1}{2} \cdot AB \cdot AC \cdot \sin \widehat{BAC} = \frac{a^2}{2}.
$$

$$
\text{Vậy } V_{S.ABC} = \frac{1}{3} \cdot S_{ABC} \cdot SA = \frac{a^3 \sqrt{3}}{6}.
$$

> *Hình 7.52*

- 7.34. (H.7.53) Gọi O là giao điểm của AC và BD, ta có SO vuông góc với mặt đáy (ABCD). Kẻ OM vuông góc với CD tại M thì SM cũng vuông góc với CD nên góc giữa hai mặt phẳng (SCD) và (ABCD) bằng góc giữa hai đường thẳng SM và OM, mà $(SM,OM) = \widehat{SMO} = 60^{\circ}$.
$$
\text{Ta có: } OM = \frac{a}{2}; SO = OM \cdot \tan \widehat{SMO} = \frac{a\sqrt{3}}{4}.
$$

$$
\text{Vậy } V_{S.ABCD} = \frac{1}{3} \cdot S_{ABCD} \cdot SO = \frac{1}{3} \cdot a^2 \cdot \frac{a\sqrt{3}}{4} = \frac{a^3\sqrt{3}}{12}.
$$

> *Hình 7.53*

- 7.35. (H.7.54) Kẻ $AH \perp A'C'$ tại H thì $AH \perp (A'B'C')$.
$$
\text{Ta có: } S_{A'B'C'} = \frac{a^2\sqrt{3}}{4}; AH = \frac{a\sqrt{3}}{2},
$$

$$
\text{suy ra } V_{ABC.A'B'C'} = S_{A'B'C'} \cdot AH
$$

$$
= \frac{a^2\sqrt{3}}{4} \cdot \frac{a\sqrt{3}}{2} = \frac{3a^3}{8}.
$$

> *Hình 7.54*

- 7.36. (H.7.55) Ta có: $AB = a\sqrt{2}, BC = a, CA = a\sqrt{3}$, tam giác ABC vuông tại B. Kẻ OH vuông góc với mặt phẳng (ABC) tại H. Vì $OA = OB = OC$ nên $HA = HB = HC$, hay H là trung điểm của AC. Xét tam giác OAH vuông tại H, theo định lí Pythagore ta tính được: $OH = \frac{a}{2}$.
$$
\text{Do đó } V_{OABC} = \frac{1}{3} \cdot S_{ABC} \cdot OH = \frac{1}{3} \cdot \frac{1}{2} \cdot a\sqrt{2} \cdot a \cdot \frac{a}{2} = \frac{a^3\sqrt{2}}{12}.
$$

> *Hình 7.55*

---
*97*

- 7.37. (H.7.56) Kẻ $OM$ vuông góc với $BC$ tại $M$, $OH$ vuông góc với $SM$ tại $H$, ta chứng minh được $OH \perp (SBC)$. Vì $O$ là trung điểm của $AC$ nên
$$
d(A, (SBC)) = 2 \cdot d(O, (SBC)) = 2 \cdot OH = \frac{a\sqrt{3}}{2}, \\ \text{suy ra } OH = \frac{a\sqrt{3}}{4}.
$$

Tam giác $OBC$ vuông tại $O$, có $OB = a$, $OC = a\sqrt{3}$ và đường cao $OM$ nên $OM = \frac{OB \cdot OC}{BC} = \frac{a\sqrt{3}}{2}$.
Tam giác $SOM$ vuông tại $O$, đường cao $OH$ nên $\frac{1}{OH^2} = \frac{1}{OM^2} + \frac{1}{OS^2}$, suy ra $SO = \frac{a}{2}$. Vì $V_{S,ABCD} = \frac{1}{3} \cdot S_{ABCD} \cdot SO = \frac{1}{3} \cdot \frac{1}{2} \cdot 2a\sqrt{3} \cdot 2a \cdot \frac{a}{2} = \frac{a^3\sqrt{3}}{3}$.
> *Hình 7.56*

- 7.38. (H.7.57) Ta có: $V_{S,ABC} = \frac{a^3\sqrt{3}}{6}$, tam giác $SAB$ vuông cân tại $A$ nên $\frac{SM}{SB} = \frac{1}{2}$; tam giác $SAC$ vuông tại $A$, đường cao $AN$ nên $\frac{SN}{SC} = \frac{SN \cdot SC}{SC^2} = \frac{SA^2}{SC^2} = \frac{1}{4}$.
Do đó $\frac{V_{S,AMN}}{V_{S,ABC}} = \frac{SM}{SB} \cdot \frac{SN}{SC} = \frac{1}{8}$, suy ra
$$
V_{S,AMN} = \frac{1}{8} \cdot V_{S,ABC} = \frac{1}{8} \cdot \frac{a^3\sqrt{3}}{6} = \frac{a^3\sqrt{3}}{48}.
$$

> *Hình 7.57*

- 7.39. (H.7.58) Đặt $SA = a$, $AB = b$, $AC = c$. Khi đó
$$
V_{S,ABC} = \frac{1}{3} \cdot S_{ABC} \cdot SA = \frac{1}{3} \cdot \frac{1}{2} \cdot bc \cdot \sin 60^{\circ} \cdot a = \frac{abc\sqrt{3}}{12}.
$$

Theo đề bài, ta có: $S_{ABC} = \frac{1}{2}bc \cdot \sin 60^{\circ} = 3\sqrt{3}$, suy ra $bc = 12$.
$S_{SAB} = \frac{ab}{2} = 9$, suy ra $ab = 18$; $S_{SAC} = \frac{ac}{2} = 12$, suy ra
$ac = 24$. Do đó $(abc)^2 = 12 \cdot 18 \cdot 24 = 72^2$, hay $abc = 72$. Vì $V_{S,ABC} = 6\sqrt{3}$.
> *Hình 7.58*

---
*98*

- 7.40. (H.7.59) Gọi $x$ (m) là chiều dài cạnh hình vuông nhỏ tại mỗi góc của tấm tôn được cắt bỏ đi (với $0 < x < \frac{1}{2}$). Thế tích hình hộp chữ nhật nhận được là
$$
V = (1-2x)^2 \cdot x = \frac{1}{4} \cdot (1-2x) \cdot (1-2x) \cdot 4x \le \frac{1}{4} \cdot \left( \frac{1-2x+1-2x+4x}{3} \right)^3 = \frac{2}{27}.
$$

Dấu “=” xảy ra khi $1-2x = 4x \Leftrightarrow x = \frac{1}{6}$.
Vậy để thể tích chiếc thùng là lớn nhất thì các cạnh của hình vuông được cắt bỏ đi là $\frac{1}{6}$ m.
> *Hình 7.59*

## BÀI TẬP CUỐI CHƯƠNG VII

## A - Trắc nghiệm

- 7.41. B.
- 7.42. D.
- 7.43. D.
- 7.44. B.
- 7.45. D.
- 7.46. A.
- 7.47. C.
- 7.48. B.
- 7.49. A.
- 7.50. C.
## B - Tự luận

- 7.51. (H.7.60)
a) Ta có: $SH = \frac{a\sqrt{3}}{2}$, $HC = \frac{a\sqrt{5}}{2}$,
suy ra $SH^2 + HC^2 = SC^2$,
do đó $\triangle SHC$ vuông tại $H$,
hay $SH \perp HC$. Lại có $SH \perp AB$
nên $SH \perp (ABCD)$.
> *Hình 7.60*

---
*99*

b) Ta có: $SH = \frac{a\sqrt{3}}{2}$, $S_{ABCD} = a^2$.
Suy ra $V_{S,ABCD} = \frac{1}{3} \cdot S_{ABCD} \cdot SH = \frac{1}{3} \cdot a^2 \cdot \frac{a\sqrt{3}}{2} = \frac{a^3\sqrt{3}}{6}$.
c) Vì H là trung điểm của AB nên $d(A, (SBD)) = 2 \cdot d(H, (SBD))$. Kẻ HK vuông góc với BD tại K, HQ vuông góc với SK tại Q. Khi đó $HQ \perp (SBD)$, suy ra $d(H, (SBD)) = HQ$.
Ta tính được $HK = \frac{AC}{4} = \frac{a\sqrt{2}}{4}$, $SH = \frac{a\sqrt{3}}{2}$, mà tam giác SHK vuông tại H, đường cao HQ nên $\frac{1}{HQ^2} = \frac{1}{HK^2} + \frac{1}{HS^2}$.
Suy ra $HQ = \frac{a\sqrt{21}}{14}$, do đó $d(A, (SBD)) = 2HQ = \frac{a\sqrt{21}}{7}$.
## 7.52. (H.7.61)

a) Ta có: $BD \perp AC$, $SA \perp (ABCD)$ nên $SA \perp BD$, suy ra $BD \perp (SAC)$, mà mặt phẳng $(SBD)$ chứa đường thẳng $BD$, do đó $(SBD) \perp (SAC)$.
Ta có: $CD \perp AD$, $CD \perp SA$, suy ra $CD \perp (SAD)$, mà mặt phẳng $(SCD)$ chứa đường thẳng $CD$, do đó $(SCD) \perp (SAD)$.
b) Ta có: $AD \perp (SAB)$ nên $AD \perp SB$, mà $SB \perp DF$ suy ra $SB \perp (ADF)$, do đó $SB \perp AF$. Ta lại có $BC \perp (SAB)$ nên $BC \perp AF$, suy ra $AF \perp (SBC)$, mà mặt phẳng $(ACF)$ chứa đường thẳng $AF$ nên $(ACF) \perp (SBC)$.
Vì $AF \perp (SBC)$ nên $AF \perp SC$. Tương tự, ta có $AE \perp (SCD)$ nên $AE \perp SC$, suy ra $SC \perp (AEF)$, mà mặt phẳng $(SAC)$ chứa đường thẳng $SC$ nên $(AEF) \perp (SAC)$.
c) Gọi O là giao điểm của AC và BD, kẻ $OH \perp SC$ tại H, mà $BD \perp (SAC)$ nên $OH \perp BD$, suy ra $OH$ là đoạn vuông góc chung của $BD$ và $SC$, hay $d(BD, SC) = OH$.
Ta có: $\triangle CHO \sim \triangle CAS$ nên $\frac{OC}{CS} = \frac{OH}{AS}$, suy ra $OH = \frac{AS \cdot OC}{CS} = \frac{a}{2}$.
Vậy $d(BD, SC) = \frac{a}{2}$.
> *Hình 7.61*

---
*100*

## 7.53. (H.7.62)

a) Gọi O là giao điểm của AC và BD.
Ta có: $AD \perp SM$, $AD // BC$ nên $BC \perp SM$, mà $BC \perp SN$, suy ra $BC \perp (SMN)$.
Do đó $(SMN) \perp (ABCD)$.
b) Vì $MN$ đi qua O và $OM \perp AD$, $SM \perp AD$ nên $[S, AD, B] = \overline{SMO}$, ta tính được $SM = SN = MN = a$.
Do đó tam giác $SMN$ đều, suy ra $\overline{SMN} = 60^\circ$.
Vậy $[S, AD, B] = 60^\circ$.
c) Ta có: $SO = \frac{a\sqrt{3}}{2}$, $S_{ABCD} = a^2$, suy ra $V_{S,ABCD} = \frac{1}{3} \cdot S_{ABCD} \cdot SO = \frac{a^3\sqrt{3}}{6}$.
> *Hình 7.62*

## 7.54. (H.7.63)

a) Kẻ $AH$ vuông góc với $BC$ tại $H$, $AK$ vuông góc với $A'H$ tại $K$ thì $AK \perp (A'BC)$, suy ra $A'H \perp BC$.
Góc nhị diện $[A', BC, A]$ bằng $\overline{AHA'}$, suy ra $\overline{AHA'} = 45^\circ$.
Theo định lí côsin, áp dụng cho tam giác $ABC$, ta có:
$$
BC^2 = AB^2 + AC^2 - 2 \cdot AB \cdot AC \cdot \cos \overline{BAC} = 7a^2, \\ \text{suy ra } BC = a\sqrt{7}.
$$

Do đó
$$
AH = \frac{2 \cdot S_{ABC}}{BC} = \frac{AB \cdot AC \cdot \sin \overline{BAC}}{BC} = \frac{3\sqrt{21}}{7}a.
$$

Vì tam giác $AHA'$ vuông cân tại $A$ nên $AK = \frac{A'H}{2} = \frac{AH\sqrt{2}}{2} = \frac{3\sqrt{42}}{14}a$.
$$
\text{Vậy } d(A, (A'BC)) = \frac{3\sqrt{42}}{14}a.
$$

b) Thể tích khối lăng trụ $ABC.A'B'C'$ là
$$
\begin{aligned} V_{ABC.A'B'C'} &= S_{ABC} \cdot AA' \\ &= \frac{1}{2} \cdot AB \cdot AC \cdot \sin 60^\circ \cdot AA' \\ &= \frac{27\sqrt{7}}{14}a^3. \end{aligned}
$$

> *Hình 7.63*

---
*101*

7.55. (H.7.64)
a) Ta có:
$$
S_{A'B'D'} = \frac{a^2}{2}; S_{AMN} = \frac{a^2}{8}; S_{ABCD} = a^2; AA' = a,
$$

suy ra thể tích khối chóp cụt $AMN.A'B'D'$ là:
$$
\begin{aligned} V &= \frac{1}{3} \cdot AA' \cdot (S_{AMN} + S_{A'B'D'} + \sqrt{S_{AMN} \cdot S_{A'B'D'}}) \\ &= \frac{1}{3} \cdot a \cdot \left( \frac{a^2}{8} + \frac{a^2}{2} + \sqrt{\frac{a^2}{8} \cdot \frac{a^2}{2}} \right) = \frac{7a^3}{24}. \end{aligned}
$$

> *Hình 7.64*

b) Vì $MN // BD$ nên $MN // (A'BD)$, do đó:
$$
d(MN, A'B) = d(MN, (A'BD)) = d(M, (A'BD)).
$$

Vì $M$ là trung điểm của $AB$ nên $d(M, (A'BD)) = \frac{1}{2}d(A, (A'BD))$.
$$
\text{Đặt } h = d(A, (A'BD)) \text{ thì } \frac{1}{h^2} = \frac{1}{AB^2} + \frac{1}{AD^2} + \frac{1}{AA'^2} = \frac{3}{a^2}, \text{ suy ra } h = \frac{a\sqrt{3}}{3}.
$$

$$
\text{Vậy } d(MN, A'B) = d(M, (A'BD)) = \frac{a\sqrt{3}}{6}.
$$

7.56. (H.7.65) Gọi $MN$ là đường mép nước ở trên mặt $(ABB'A')$, $EF$ là đường mép nước trên mặt $(CDD'C')$. Khi đó $ABNM.DCEF$ là một hình chóp cụt. Kẻ $MH$ vuông góc với $DD'$ tại $H$ thì $HF = MH \cdot \tan 10^\circ = \tan 10^\circ$ (m).
$$
\text{Suy ra } DF = DH - HF = AM - HF = 0,8 - \tan 10^\circ \approx 0,62 \text{ (m).}
$$

$$
\text{Ta có: } S_1 = S_{DCEF} = DF \cdot CD \approx 0,62 \, (\text{m}^2); S_2 = S_{ABNM} = AB \cdot AM = 0,8 \, (\text{m}^2).
$$

Vậy thể tích phần nước trong bể là
$$
V = \frac{1}{3} \cdot (S_1 + S_2 + \sqrt{S_1 S_2}) \cdot AD = \frac{1}{3} \cdot (0,62 + 0,8 + \sqrt{0,62 \cdot 0,8}) \approx 0,71 \, (\text{m}^3).
$$

> *Hình 7.65*

---
*102*

CHƯƠNG VIII - CÁC QUY TẮC TÍNH XÁC SUẤT
## Bài 28 BIẾN CỐ HỢP, BIẾN CỐ GIAO, BIẾN CỐ ĐỘC LẬP

8.1. $A = \{1;2;4;7;14;28\}; B = \{1;2;5;7;10;14;35;70\}; C = \{1;2;7;14\}$.
Ta có $A \cap B = \{1;2;7;14\}$.
Vậy $C$ là biến cố giao của $A$ và $B$.
8.2. Nếu biến cố $H$ xảy ra thì $B$ trúng một quả ngư lôi, $C$ trúng một quả ngư lôi.
Từ điều kiện ta thấy chiến hạm không bị chìm (biến cố $M$ xảy ra).
Nếu biến cố $K$ xảy ra thì $C$ trúng hai quả ngư lôi. Từ điều kiện ta thấy chiến hạm không bị chìm (biến cố $M$ xảy ra).
Ngược lại giả sử chiến hạm không bị chìm, khi đó cả hai quả hoặc trúng vào $C$ (biến cố $K$ xảy ra) hoặc chỉ một quả trúng vào $B$ và quả còn lại không trúng $A$, tức là trúng $C$ (biến cố $H$ xảy ra).
Vậy $M$ là biến cố hợp của $H$ và $K$.
8.3. a) $ad$ là số lẻ khi và chỉ khi cả $a$ và $d$ đều là số lẻ, tức là không xảy ra cả biến cố $A$ và $D$. Vì vậy $E = \overline{AD}$. Tương tự $bc$ là số lẻ chỉ khi cả $b$ và $c$ đều là số lẻ, tức là không xảy ra cả biến cố $B$ và $C$. Vì vậy $F = \overline{BC}$.
b) Giả sử $G$ xảy ra, tức là $ad$ và $bc$ có cùng tính chắn, lẻ. Nếu $ad$ là số lẻ, $bc$ là số lẻ thì $E$ và $F$ đều xảy ra. Do đó $EF$ xảy ra.
Nếu $ad$ là số chắn, $bc$ là số chắn thì $E$ và $F$ đều không xảy ra. Do đó $\overline{EF}$ xảy ra.
Ngược lại, nếu $EF$ xảy ra thì $ad$ là số lẻ, $bc$ là số lẻ. Suy ra $ad - bc$ là số chắn.
Nếu $\overline{EF}$ xảy ra thì $ad$ là số chắn, $bc$ là số chắn. Do đó $ad - bc$ là số chắn.
Vậy $G = EF \cup \overline{EF}$.
8.4. Nếu $F$ xảy ra thì $P(E) = \frac{1}{4}$; nếu $F$ không xảy ra thì $P(E) = \frac{1}{4}$.
Nếu $E$ xảy ra thì $P(F) = \frac{1}{2}$; nếu $E$ không xảy ra thì $P(F) = \frac{1}{2}$.
Vậy $E$ và $F$ độc lập.
---
*103*

8.5. Có 6 số lẻ là $\{1;3;5;7;9;11\}$ và 6 số ch� là $\{2;4;6;8;10;12\}$.
Nếu $M$ xảy ra, tức là bạn Hoà rút được tấm thẻ ghi số lẻ thì sau đó trong túi còn 11 tấm thẻ với 5 tấm thẻ ghi số lẻ và 6 tấm thẻ ghi số ch�.
$$
Vậy P(N) = \frac{6}{11}.
$$

Nếu $M$ không xảy ra, tức là bạn Hoà rút được tấm thẻ ghi số ch� thì sau đó trong túi còn 11 tấm thẻ với 6 tấm thẻ ghi số lẻ và 5 tấm thẻ ghi số ch�.
$$
Vậy P(N) = \frac{5}{11}.
$$

Như vậy xác suất của $N$ thay đổi tuỳ theo $M$ xảy ra hay $M$ không xảy ra. Do đó $M$ và $N$ không độc lập.
##�Bài 29 CÔNG THỨC CỘNG XÁC SUẤT

8.6. Xét các biến cố sau:
A: “Cả hai người được chọn đều họ Nguyễn”; B: “Cả hai người được chọn đều họ Trần”.
C: “Cả hai người được chọn có cùng họ”. C là biến cố hợp của A và B. Do A và B xung khắc nên $P(C) = P(A \cup B) = P(A) + P(B)$.
$$
Ta có: n(\Omega) = C_{36}^{2} = 630;
$$

$$
n(A) = C_{25}^{2} = 300; n(B) = C_{11}^{2} = 55.
$$

$$
Suy ra P(A) = \frac{300}{630}; P(B) = \frac{55}{630}.
$$

$$
Vậy P(C) = P(A) + P(B) = \frac{300}{630} + \frac{55}{630} = \frac{355}{630} = \frac{71}{126}.
$$

8.7. Gọi A là biến cố: “Người đó thích chơi bóng bàn”; B là biến cố: “Người đó thích chơi cầu lông”.
a) Ta cần tính $P(A \cup B)$. Biến cố đối của biến cố $A \cup B$: “Người đó thích chơi ít nhất một trong hai môn” là biến cố $\overline{AB}$: “Người đó không thích chơi cả cầu lông và bóng bàn”.
$$
Ta có: P(A) = \frac{19}{40}; P(B) = \frac{20}{40}; P(\overline{AB}) = \frac{8}{40}.
$$

$$
Vậy P(A \cup B) = 1 - P(\overline{AB}) = 1 - \frac{8}{40} = \frac{32}{40} = \frac{4}{5}.
$$

---
*104*

b) Ta cần tính $P(\overline{AB})$.
$$
\text{Ta có: } P(AB) = P(A) + P(B) - P(A \cup B) = \frac{19}{40} + \frac{20}{40} - \frac{32}{40} = \frac{7}{40}.
$$

$$
B = AB \cup \overline{AB}, \text{ suy ra } P(B) = P(AB) + P(\overline{AB}), \text{ do đó}
$$

$$
P(\overline{AB}) = P(B) - P(AB) = \frac{20}{40} - \frac{7}{40} = \frac{13}{40}.
$$

c) Ta cần tính $P(\overline{AB})$. Ta có: $A = AB \cup \overline{AB}$, suy ra $P(A) = P(AB) + P(\overline{AB})$,
$$
\text{do đó } P(\overline{AB}) = P(A) - P(AB) = \frac{19}{40} - \frac{7}{40} = \frac{12}{40} = \frac{3}{10}.
$$

d) Gọi $E$ là biến cố: “Người đó thích chơi đúng một trong hai môn cầu lông hay bóng bàn”.
$$
\text{Ta có: } E = \overline{AB} \cup \overline{AB}, \text{ suy ra } P(E) = P(\overline{AB}) + P(\overline{AB}) = \frac{12}{40} + \frac{13}{40} = \frac{25}{40} = \frac{5}{8}.
$$

8.8. a) Gọi $A$ là biến cố: “Người đó mua cành đào”, $B$ là biến cố: “Người đó mua cây quất”.
$$
\text{Ta cần tính } P(A \cup B). \text{ Ta có: } P(A) = \frac{31}{50}; P(B) = \frac{12}{50}; P(AB) = \frac{5}{50} = \frac{1}{10}.
$$

$$
\text{Do đó: } P(A \cup B) = P(A) + P(B) - P(AB) = \frac{31}{50} + \frac{12}{50} - \frac{5}{50} = \frac{38}{50} = \frac{19}{25}.
$$

b) Ta cần tính $P(\overline{AB})$. Ta có: $A = AB \cup \overline{AB}$, suy ra $P(A) = P(AB) + P(\overline{AB})$,
$$
\text{do đó } P(\overline{AB}) = P(A) - P(AB) = \frac{31}{50} - \frac{5}{50} = \frac{26}{50} = \frac{13}{25}.
$$

c) Ta cần tính $P(\overline{AB})$. Ta có biến cố đối của biến cố $\overline{AB}$ là biến cố $A \cup B$.
$$
\text{Vậy } P(\overline{AB}) = 1 - P(A \cup B) = 1 - \frac{38}{50} = \frac{12}{50} = \frac{6}{25}.
$$

d) Ta cần tính $P(\overline{AB})$. Ta có: $B = AB \cup \overline{AB}$, suy ra $P(B) = P(AB) + P(\overline{AB})$,
$$
\text{do đó } P(\overline{AB}) = P(B) - P(AB) = \frac{12}{50} - \frac{5}{50} = \frac{7}{50}.
$$

---
*105*

Bài 30
CÔNG THỨC NHÂN XÁC SUẤT CHO HAI BIẾN CỐ ĐỘC LẬP
- 8.9. $P(AB) = P(A) + P(B) - P(A \cup B) = 0,3 \neq P(A) \cdot P(B) = 0,2$. Vậy A và B không độc lập.
- 8.10. $P(AB) = P(A) + P(B) - P(A \cup B) = \frac{7}{30} \neq P(A) \cdot P(B) = \frac{2}{15} = \frac{4}{30}$. Vậy A và B không độc lập.
- 8.11. Tính $P(A)$: Ta có $\Omega = \{SS; SN; NS; NN\}$, $n(\Omega) = 4$, $A = \{SS\}$, $n(A) = 1$. Vậy $P(A) = \frac{1}{4}$.
Tính $P(B)$: Ta có $B = \{SS; SN; NS\}$, $n(B) = 3$. Vậy $P(B) = \frac{3}{4}$.
Tính $P(AB)$: Ta có $AB = A \cap B = \{SS\}$, $n(A \cap B) = 1$.
Vậy $P(AB) = \frac{1}{4}$.
Ta có $P(AB) = \frac{1}{4} = \frac{4}{16} \neq P(A) \cdot P(B) = \frac{1}{4} \cdot \frac{3}{4} = \frac{3}{16}$. Vậy A và B không độc lập.
- 8.12. Tính $P(A)$: Xét biến cố đối $\bar{A}$: “Cả hai con xúc xắc không xuất hiện mặt 5 chấm”, $\bar{A} = \{(a,b) : a,b \in \{1,2;3;4;6\}\}$. Ta có $n(\bar{A}) = 25$; $n(\Omega) = 36$.
Vậy $P(\bar{A}) = \frac{25}{36}$, do đó $P(A) = 1 - \frac{25}{36} = \frac{11}{36}$.
Tính $P(B)$: Ta có $B = \{(1,6); (2,5); (3,4); (4,3); (5,2); (6,1)\}$, $n(B) = 6$.
Vậy $P(B) = \frac{6}{36}$.
Tính $P(AB)$: Ta có $AB = A \cap B = \{(2,5); (5,2)\}$, $n(A \cap B) = 2$.
Vậy $P(AB) = \frac{2}{36}$.
Ta có: $P(AB) = \frac{2}{36} = \frac{72}{36^2}$; $P(A) \cdot P(B) = \frac{11}{36} \cdot \frac{6}{36} = \frac{66}{36^2}$.
Suy ra $P(AB) \neq P(A) \cdot P(B)$.
Vậy A và B không độc lập.
---
*106*

8.13. a) Ta có $\Omega = \{(a,b,c) : 1 \le a,b,c \le 3\}$, $n(\Omega) = 27$.
Tính $P(A)$: $A = \{(1,2,3); (2,1,3); (3,1,2); (1,3,2); (3,2,1); (2,3,1); (2,2,2)\}$, $n(A) = 7$.
Suy ra $P(A) = \frac{7}{27}$.
Tính $P(B)$: $B = \{(1,1,1); (2,2,2); (3,3,3)\}$, $n(B) = 3$. Suy ra $P(B) = \frac{3}{27}$.
b) Tính $P(AB)$: Ta có $A \cap B = \{(2,2,2)\}$. Vì $P(AB) = \frac{1}{27}$.
Vì $P(AB) = \frac{1}{27} = \frac{27}{27^2} \neq \frac{21}{27^2} = \frac{7}{27} \cdot \frac{3}{27} = P(A) \cdot P(B)$ nên $A$ và $B$ không độc lập.
8.14. Gọi $A, B$ tương ứng là các biến cố: “Bạn An về thăm nhà vào ngày Chủ nhật” và “Bạn Bình về thăm nhà vào ngày Chủ nhật”. $A$ và $B$ là hai biến cố độc lập.
Ta có sơ đồ hình cây:
a) $P(AB) = 0,2 \cdot 0,25 = 0,05$.

b) $P(A \cup B) = P(A) + P(B) - P(AB) = 0,2 + 0,25 - 0,05 = 0,4$.

c) $P(\overline{AB}) = 0,8 \cdot 0,75 = 0,6$.

---
*107*

d) $P(\overline{A\overline{B}}) = 0,2 \cdot 0,75 = 0,15$.

e) $P(\overline{A\overline{B}} \cup \overline{A\overline{B}}) = P(\overline{A\overline{B}}) + P(\overline{A\overline{B}}) = 0,2 \cdot 0,75 + 0,8 \cdot 0,25 = 0,35$.

8.15. $P(A \cup \overline{B}) = P(A) + P(\overline{B}) - P(A\overline{B})$.

$$
P(A) = P(AB) + P(A\overline{B}) = 0,1 + 0,4 = 0,5.
$$

$$
P(AB) = P(A) \cdot P(B) = 0,1. \text{ Khi đó } 0,1 = 0,5 \cdot P(B), \text{ suy ra } P(B) = 0,2.
$$

$$
P(A \cup \overline{B}) = P(A) + P(\overline{B}) - P(A\overline{B}) = 0,5 + 0,8 - 0,4 = 0,9.
$$

## BÀI TẬP CUỐI CHƯƠNG VIII

## A - Trắc nghiệm

- 8.16. B.
- 8.17. A.
- 8.18. B.
- 8.19. A.
- 8.20. C.
## B - Tự luận

- 8.21. Xét các biến cố A: “Người đó điều trị bệnh X”, B: “Người đó điều trị bệnh Y”.
a) $P(B) = P(A \cup B) + P(AB) - P(A) = \frac{26}{30} + \frac{12}{30} - \frac{24}{30} = \frac{14}{30} = \frac{7}{15}$.

b) Ta có $B = AB \cup \overline{AB}$, suy ra $P(B) = P(AB) + P(\overline{AB})$,

do đó $P(\overline{AB}) = P(B) - P(AB) = \frac{14}{30} - \frac{12}{30} = \frac{2}{30} = \frac{1}{15}$.

c) $P(\overline{AB}) = 1 - P(A \cup B) = 1 - \frac{26}{30} = \frac{4}{30} = \frac{2}{15}$.

- 8.22. Xét các biến cố A: “Học sinh đó thích ăn chuối”, B: “Học sinh đó thích ăn cam”.
Ta có $P(A) = \frac{34}{40}$, $P(B) = \frac{22}{40}$, $P(\overline{AB}) = \frac{2}{40} = \frac{1}{20}$.

a) $P(A \cup B) = 1 - P(\overline{AB}) = 1 - \frac{2}{40} = \frac{38}{40} = \frac{19}{20}$.

b) $P(AB) = P(A) + P(B) - P(A \cup B) = \frac{34}{40} + \frac{22}{40} - \frac{38}{40} = \frac{18}{40} = \frac{9}{20}$.

---
*108*

- 8.23. Xét các biến cố A: “Gia đình đó có điện thoại thông minh”, B: “Gia đình đó có laptop”.
$$
\text{a) Ta có } P(A) = \frac{23}{40}, P(B) = \frac{18}{40}, P(A \cup B) = \frac{26}{40} = \frac{13}{20}.
$$

$$
P(AB) = P(A) + P(B) - P(A \cup B) = \frac{23}{40} + \frac{18}{40} - \frac{26}{40} = \frac{15}{40} = \frac{3}{8}.
$$

$$
\text{b) Ta có } A = AB \cup A\bar{B}, \text{ suy ra } P(A) = P(AB) + P(A\bar{B}), \text{ do đó:}
$$

$$
P(A\bar{B}) = P(A) - P(AB) = \frac{23}{40} - \frac{15}{40} = \frac{8}{40} = \frac{1}{5}.
$$

$$
\text{c) } P(\bar{AB}) = 1 - P(A \cup B) = 1 - \frac{26}{40} = \frac{14}{40} = \frac{7}{20}.
$$

- 8.24. Xét các biến cố A: “Học sinh đó mang theo bánh ngọt”, B: “Học sinh đó mang theo nước uống”.
$$
\text{a) } P(A \cup B) = P(A) + P(B) - P(AB) = \frac{23}{50} + \frac{22}{50} - \frac{5}{50} = \frac{40}{50} = \frac{4}{5}.
$$

$$
\text{b) } P(\bar{AB}) = 1 - P(A \cup B) = 1 - \frac{40}{50} = \frac{10}{50} = \frac{1}{5}.
$$

- 8.25. Xét các biến cố A: “Học sinh đó học khá môn Toán”, B: “Học sinh đó học khá môn Ngữ văn”.
$$
\text{Ta có } P(A) = \frac{22}{40}, P(B) = \frac{25}{40}, P(\bar{AB}) = \frac{3}{40}.
$$

$$
\text{a) } P(A \cup B) = 1 - P(\bar{AB}) = 1 - \frac{3}{40} = \frac{37}{40}.
$$

$$
\text{b) } P(AB) = P(A) + P(B) - P(A \cup B) = \frac{22}{40} + \frac{25}{40} - \frac{37}{40} = \frac{10}{40} = \frac{1}{4}.
$$

- 8.26. Xét các biến cố A: “Cả hai người là nam”, B: “Cả hai người là nữ”.
Biến cố C: “Hai người có cùng giới tính” là biến cố hợp của A và B. Hai biến cố A và B là xung khắc nên $P(C) = P(A) + P(B)$.
$$
\text{Ta có } n(\Omega) = C_9^2 = 36, n(A) = C_5^2 = 10, n(B) = C_4^2 = 6.
$$

$$
\text{Do đó } P(A) = \frac{10}{36}, P(B) = \frac{6}{36} = \frac{1}{6}.
$$

$$
P(C) = P(A) + P(B) = \frac{10}{36} + \frac{6}{36} = \frac{16}{36} = \frac{4}{9}.
$$

---
*109*

8.27. a) Do A, B xung khắc nên $P(A \cup B) = P(A) + P(B)$,
suy ra $P(B) = P(A \cup B) - P(A) = 0,8 - 0,35 = 0,45$.

b) Do A, B độc lập nên $P(AB) = P(A) \cdot P(B) = 0,35 \cdot 0,45 = 0,1575$.

c) Do $(A, \bar{B})$ độc lập và $(\bar{A}, B)$ độc lập nên
$$
P(\bar{A}\bar{B}) = P(A) \cdot P(\bar{B}) = 0,35 \cdot 0,55 = 0,1925.
$$

$$
P(\bar{A}B) = P(\bar{A}) \cdot P(B) = 0,65 \cdot 0,45 = 0,2925.
$$

Xác suất xảy ra đúng một trong hai biến cố A hoặc B là
$$
P(\bar{A}\bar{B} \cup A\bar{B}) = P(\bar{A}\bar{B}) + P(A\bar{B}) = 0,1925 + 0,2925 = 0,485.
$$

$$
8.28. P(AB) = P(A) + P(B) - P(A \cup B) = \frac{1}{4} + \left(1 - \frac{1}{5}\right) - \frac{7}{8} = \frac{7}{40}.
$$

$$
P(A) \cdot P(B) = \frac{1}{4} \cdot \frac{4}{5} = \frac{1}{5} = \frac{8}{40} \neq \frac{7}{40} = P(AB).
$$

Vậy hai biến cố A, B không độc lập.
KẾT NỐI TRI THỨC VỚI CUỘC SỐNG
---
*110*

CHƯƠNG IX - ĐẠO HÀM
## Bài 31 ĐỊNH NGHĨA VÀ Ý NGHĨA CỦA ĐẠO HÀM

- 9.1. $y'(1) = 7$.
- 9.2. $f'(0) = \lim_{x \to 0} (2x - 1)^2 = (-1)^2 = 1$. Để tính $f'(1)$, ta phân tích:
$$
\begin{aligned} f(x) - f(1) &= x(2x - 1)^2 - 1 = (x - 1)(2x - 1)^2 + (2x - 1)^2 - 1 \\ &= (x - 1)(2x - 1)^2 + 4x(x - 1). \end{aligned}
$$

$$
\text{Khi đó, } f'(1) = \lim_{x \to 1} \frac{f(x) - f(1)}{x - 1} = \lim_{x \to 1} ((2x - 1)^2 + 4x) = 5.
$$

- 9.3. Tìm giới hạn bên phải và bên trái tại điểm $x = 0$. Ta có $f(0) = 1$ và
$$
\begin{aligned} \lim_{x \to 0^+} \frac{f(x) - f(0)}{x - 0} &= \lim_{x \to 0^+} \frac{(x - 1)^2 - 1}{x} = \lim_{x \to 0^+} \frac{(x - 1 - 1)(x - 1 + 1)}{x} \\ &= \lim_{x \to 0^+} (x - 2) = -2; \end{aligned}
$$

$$
\lim_{x \to 0^-} \frac{f(x) - f(0)}{x - 0} = \lim_{x \to 0^-} \frac{(1 - 2x) - 1}{x} = \lim_{x \to 0^-} (-2) = -2.
$$

$$
\text{Vậy } f'(0) = -2.
$$

- 9.4. a) $y'(x_0) = 2ax_0$; b) $y'(x_0) = -\frac{1}{(x_0 - 1)^2}, x_0 \neq 1$.
- 9.5. Gọi $M(a; a^3 + 1)$ là toạ độ điểm cần tìm. Hệ số góc của tiếp tuyến của đồ thị hàm số tại $M$ là $k = y'(a) = 3a^2$.
Theo giả thiết: $k = 3a^2 = 3 \Leftrightarrow a^2 = 1 \Leftrightarrow \begin{cases} a = 1 \\ a = -1 \end{cases}$. Vì vậy $M(1,2)$ và $M(-1,0)$ là toạ độ các điểm cần tìm.
- 9.6. $y = 6x + 3$.
- 9.7. Vận tốc của vật tại thời điểm $t = 3$ giây là $v(3) = s'(3) = 7$ m/s. Tương tự, $v(5) = 39$ m/s.
---
*111*

Bài 32
CÁC QUY TẮC TÍNH ĐẠO HÀM
9.8. Dùng quy tắc và công thức đạo hàm của hàm số hợp.
$$
\text{a) } y' = 2(x + 1)(x^2 - 1) + 2x(x + 1)^2 = 2(x + 1)(2x^2 + x - 1).
$$

$$
\text{b) } y' = 3\left(x^2 - \frac{2}{\sqrt{x}}\right)^2\left(2x + \frac{1}{x\sqrt{x}}\right).
$$

$$
\text{9.9. a) } y' = \frac{x^2 + 4x - 3}{(x + 2)^2};
$$

$$
\text{b) } y' = -\frac{4x}{(x^2 + 1)^2}.
$$

9.10. Dùng quy tắc tính đạo hàm $f'(x), g'(x)$ và thay giá trị tương ứng.
Ta có:
$$
f'(x) = \frac{\sqrt{4 - x^2} + \frac{x^2}{\sqrt{4 - x^2}}}{(\sqrt{4 - x^2})^2} = \frac{4}{(4 - x^2)\sqrt{4 - x^2}};
$$

$$
g'(x) = -\frac{1}{x^2} - \frac{1}{2x\sqrt{x}} + 2x.
$$

$$
\text{Do đó, } f'(0) = \frac{1}{2}, g'(1) = \frac{1}{2} \text{ và } f'(0) - g'(1) = 0.
$$

$$
\text{9.11. } y' = \frac{3}{\cos^2\left(x + \frac{\pi}{4}\right)} - \frac{2}{\sin^2\left(\frac{\pi}{4} - x\right)} = \frac{1}{\cos^2\left(x + \frac{\pi}{4}\right)} = 1 + \tan^2\left(x + \frac{\pi}{4}\right).
$$

9.12. Ta có:
$$
\begin{aligned} f'(x) &= -2\cos x \sin x - 2\cos\left(\frac{2\pi}{3} + x\right)\sin\left(\frac{2\pi}{3} + x\right) + 2\cos\left(\frac{2\pi}{3} - x\right)\sin\left(\frac{2\pi}{3} - x\right) \\ &= -\sin 2x - \sin\left(\frac{4\pi}{3} + 2x\right) + \sin\left(\frac{4\pi}{3} - 2x\right) \\ &= -\sin 2x + \sin\left(\frac{\pi}{3} + 2x\right) - \sin\left(\frac{\pi}{3} - 2x\right) \\ &= -\sin 2x + 2\cos\frac{\pi}{3}\sin 2x \\ &= -\sin 2x + \sin 2x = 0. \end{aligned}
$$

---
*112*

9.13. Ta có:
$$
\begin{aligned} f'(x) &= 8 \sin\left(2x - \frac{\pi}{3}\right) \left(\sin\left(2x - \frac{\pi}{3}\right)\right)' = 8 \sin\left(2x - \frac{\pi}{3}\right) \cos\left(2x - \frac{\pi}{3}\right) \left(2x - \frac{\pi}{3}\right)' \\ &= 16 \sin\left(2x - \frac{\pi}{3}\right) \cos\left(2x - \frac{\pi}{3}\right) = 8 \sin\left(4x - \frac{2\pi}{3}\right). \end{aligned}
$$

$$
\text{Từ đó suy ra: } |f'(x)| = 8 \left| \sin\left(4x - \frac{2\pi}{3}\right) \right| \le 8, \forall x \in \mathbb{R}.
$$

$$
f'(x) = 8 \Leftrightarrow \sin\left(4x - \frac{2\pi}{3}\right) = 1 \Leftrightarrow 4x - \frac{2\pi}{3} = \frac{\pi}{2} + k2\pi \Leftrightarrow x = \frac{7\pi}{24} + k\frac{\pi}{2}, k \in \mathbb{Z}.
$$

9.14. Dùng quy tắc tính đạo hàm của hàm số hợp, ta có:
$$
y + xy' = (\ln y)' = \frac{y'}{y} \Rightarrow y'\left(\frac{1}{y} - x\right) = y \Rightarrow y' = \frac{y^2}{1 - xy}.
$$

$$
\text{Tại } x = 0, \text{ thay vào phương trình ta được } 1 + \ln y = 0 \Leftrightarrow y = e^{-1} = \frac{1}{e}.
$$

$$
\text{Vậy } y'(0) = \frac{1}{e^2}.
$$

9.15. At thời điểm vật chạm đất: $h = v_0 t - \frac{1}{2}gt^2 = 0$ ($t > 0$).
$$
\text{Giải phương trình ta được } t = \frac{2v_0}{g}.
$$

$$
\text{Vận tốc của vật khi chạm đất là } v = h'\left(\frac{2v_0}{g}\right) = -v_0.
$$

9.16. Vận tốc của hạt sau $t$ giây là: $v(t) = s'(t) = 4\pi\sqrt{2} \cos\left(4\pi t + \frac{\pi}{6}\right)$.
$$
\text{Vận tốc cực đại của hạt là: } v_{max} = 4\pi\sqrt{2} \approx 17,8 \text{ m/s, đạt được khi:}
$$

$$
\left|\cos\left(4\pi t + \frac{\pi}{6}\right)\right| = 1 \text{ hay } t = \frac{5}{24} + \frac{k}{4}, k \in \mathbb{N}.
$$

## Bài 33

## ĐẠO HÀM CẤP HAI

9.17. a) $y'' = 3x^2 - 4$;
b) $y'' = \frac{6}{(x-1)^3}$.
---
*113*

9.18. a) $y' = -\frac{4}{(2x - 1)^2}$;

b) $y' = \tan\left(x + \frac{\pi}{3}\right) = \frac{1}{\cos^2\left(x + \frac{\pi}{3}\right)} = 1 + \tan^2\left(x + \frac{\pi}{3}\right)$;

$$
y'' = 2\tan\left(x + \frac{\pi}{3}\right)\left(\tan\left(x + \frac{\pi}{3}\right)\right)' = \frac{2\tan\left(x + \frac{\pi}{3}\right)}{\cos^2\left(x + \frac{\pi}{3}\right)}.
$$

9.19. Ta có:
$$
f'(x) = (1 + 2x^2)e^{x^2} + \frac{1}{x+1};
$$

$$
f''(x) = (6x + 4x^3)e^{x^2} - \frac{1}{(x+1)^2}.
$$

Thay $x = 0$ ta được $f'(0) = 2$ và $f''(0) = -1$.
9.20. Tính đạo hàm cấp hai ta được $f''(x) = 12x^2 + 4a$. Từ đó có $f''(1) = 12 + 4a = 8$ nên $a = -1$. Mặt khác, $f(0) = a^2 + b = 2$. Thay $a = -1$ ta được $b = 1$. Vậy $a = -1$, $b = 1$ là các giá trị cần tìm.
9.21. Gia tốc của hạt tại thời điểm $t$ là: $a(t) = s''(t) = -16\pi^2\sqrt{2}\sin\left(4\pi t + \frac{\pi}{6}\right)$.
Tại thời điểm $t = 3$ giây, gia tốc của hạt là:
$$
a = -16\pi^2\sqrt{2}\sin\left(12\pi + \frac{\pi}{6}\right) \approx -111,7 \, \text{m/s}^2.
$$

## BÀI TẬP CUỐI CHƯƠNG IX

## A - Trắc nghiệm

- 9.22. B.
- 9.23. C.
- 9.24. C.
- 9.25. C.
- 9.26. A.
- 9.27. B.
- 9.28. C.
- 9.29. A.
- 9.30. D.
- 9.31. D.
- 9.32. B.
- 9.33. A.
- 9.34. C.
- 9.35. D.
- 9.36. B.
- 9.37. A.
- 9.38. B.
- 9.39. A.
- 9.40. C.
- 9.41. A.
---
*114*

- 9.34. Hệ số góc tiếp tuyến của đồ thị hàm số có dạng $k = y' = 2x^2 - 8x + 5$. Khi đó ta có:
$$
k = 2(x^2 - 4x + 4) - 3 = 2(x - 2)^2 - 3 \geq -3.
$$

Dấu “=” đạt được, $k_{min} = -3$, khi $x = 2$ và $y = \frac{7}{3}$. Phương trình tiếp tuyến cần tìm là:
$$
y - \frac{7}{3} = -3(x - 2) \Leftrightarrow y = -3x + \frac{25}{3}.
$$

## B - Tự luận

$$
\begin{aligned} \text{9.42. a) } y' &= 3\left(x^2 - \frac{2}{x} + 4\sqrt{x}\right)^2 \left(x^2 - \frac{2}{x} + 4\sqrt{x}\right)' \\ &= 6\left(x^2 - \frac{2}{x} + 4\sqrt{x}\right)^2 \left(x + \frac{1}{x^2} + \frac{1}{\sqrt{x}}\right). \end{aligned}
$$

$$
\text{b) } y' = 2^x \ln 2 + \frac{(1-2x)'}{(1-2x)\ln 3} = 2^x \ln 2 - \frac{2}{(1-2x)\ln 3}.
$$

$$
\text{c) } y' = \frac{2(x^2 - x - 1)}{(x^2 + 1)^2}.
$$

$$
\begin{aligned} \text{d) } y' &= 2\cos 2x + 2\cos 3x (\cos 3x)' = 2\cos 2x - 6\cos 3x \sin 3x \\ &= 2\cos 2x - 3\sin 6x. \end{aligned}
$$

- 9.43. a) Điều kiện: $4 - x^2 \geq 0 \Leftrightarrow -2 \leq x \leq 2$. Tập xác định của hàm số là $[-2; 2]$.
$$
\text{b) Ta có: } f'(x) = 1 + \frac{(4 - x^2)'}{2\sqrt{4 - x^2}} = 1 - \frac{x}{\sqrt{4 - x^2}}.
$$

Tập xác định của $f'(x)$ là $(-2; 2)$.
c) Ta có:
$$
f'(x) = 1 - \frac{x}{\sqrt{4 - x^2}} = 0 \Leftrightarrow \sqrt{4 - x^2} = x \Leftrightarrow \begin{cases} x > 0 \\ 4 - x^2 = x^2 \end{cases} \Leftrightarrow x = \sqrt{2}.
$$

- 9.44. Ta có $f'(x) = 2x - 1$ với $x \in (-\infty; 0)$ và $f'(x) = -3x^2 + m$ với $x \in (0; +\infty)$. Do đó, hàm số có đạo hàm tại mọi $x \in \mathbb{R}$ khi và chỉ khi tồn tại $f'(0)$.
---
*115*

Ta tính đạo hàm bên phải và bên trái điểm $x = 0$:
$$
\lim_{x \to 0^+} \frac{f(x) - f(0)}{x - 0} = \lim_{x \to 0^+} (-x^2 + m) = m;
$$

$$
\lim_{x \to 0^-} \frac{f(x) - f(0)}{x - 0} = \lim_{x \to 0^-} (x - 1) = -1.
$$

Vậy hàm số có đạo hàm tại mọi $x \in \mathbb{R}$ khi và chỉ khi $m = -1$.
9.45. Ta có $f'(x) = 3x^2 + 2ax + 3$. Do đó, $f'(x) > 0$ với mọi $x \in \mathbb{R}$ khi và chỉ khi:
$$
3x^2 + 2ax + 3 > 0, \forall x \Leftrightarrow \Delta' = a^2 - 9 < 0 \Leftrightarrow -3 < a < 3.
$$

9.46.Tiếp tuyến song song với đường thẳng $y = 2x - 1$ có hệ số góc $k = 2$. Mặt khác, hệ số góc của tiếp tuyến có dạng $k = y' = 3x^2 - 6x + 2$. Từ đó, ta có:
$$
3x^2 - 6x + 2 = 2 \Leftrightarrow 3x^2 - 6x = 0 \Leftrightarrow \begin{cases} x = 0 \\ x = 2. \end{cases}
$$

Thay $x = 0, x = 2$ vào biểu thức hàm số ta được $y = -1$. Thử lại ta thấy điểm $M(0; -1)$ thuộc đường thẳng $y = 2x - 1$ (tiếp tuyến trùng với đường thẳng đã cho) và điểm $M(2; -1)$ không thuộc đường thẳng đó. Vì vậy $M(2; -1)$ là điểm cần tìm.
9.47. Phương trình hoành độ giao điểm: $(x^2 - 1)^2 - 3 = 10 - x^2$. phương trình ta được nghiệm $x = 2$ và $x = -2$. Toa độ các giao điểm là $A(2; 6)$ và $B(-2; 6)$. Phương trình các tiếp tuyến cần tìm là $y = 24x - 42$ và $y = -24x - 42$.
9.48. Vận tốc và gia tốc của vật tại thời điểm $t$ là:
$$
v(t) = x'(t) = 8\pi\sqrt{2} \cos\left(\sqrt{2}\pi t + \frac{\pi}{3}\right);
$$

$$
a(t) = x''(t) = -16\pi^2 \sin\left(\sqrt{2}\pi t + \frac{\pi}{3}\right).
$$

Tại $t = 5$ giây, vận tốc và gia tốc của vật là $v = -10,5$ m/s và $a = 150,8$ m/s². Khi ấy vật đang chuyển động theo hướng từ phải sang trái (hướng tới vách chắn cố định).
---
*116*

## # BÀI TẬP ÔN TẬP CUỐI NĂM

## A – Trắc nghiệm

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>C</td><td>D</td><td>D</td><td>A</td><td>B</td><td>B</td><td>C</td><td>D</td><td>B</td><td>B</td><td>C</td><td>C</td></tr><tr><td>13</td><td>14</td><td>15</td><td>16</td><td>17</td><td>18</td><td>19</td><td>20</td><td>21</td><td>22</td><td>23</td><td>24</td></tr><tr><td>C</td><td>C</td><td>A</td><td>B</td><td>C</td><td>B</td><td>C</td><td>B</td><td>A</td><td>B</td><td>A</td><td>D</td></tr></table>
## B – Tự luận

25. Ta tính được: $\cos x = -\frac{2\sqrt{2}}{3}$. Khi đó:
$$
\cos\left(2x - \frac{\pi}{3}\right) = \frac{1}{2}\cos 2x + \frac{\sqrt{3}}{2}\sin 2x = \frac{1}{2}(1 - 2\sin^2 x) + \sqrt{3}\sin x \cos x = \frac{7 + 4\sqrt{6}}{18}.
$$

$$
\begin{aligned} \text{26. a) Vế phải} &= 4 \sin x \sin(60^\circ - x) \sin(60^\circ + x) = 2 \sin x [\cos 2x - \cos 120^\circ] \\ &= 2 \sin x \cos 2x + \sin x = \sin 3x + \sin(-x) + \sin x = \sin 3x = \text{Vế trái.} \end{aligned}
$$

$$
\begin{aligned} \text{b) Vế trái} &= \frac{\sin x - \sin 2x + \sin 3x}{\cos x - \cos 2x + \cos 3x} = \frac{2\sin 2x \cos x - \sin 2x}{2\cos 2x \cos x - \cos 2x} = \frac{\sin 2x(2\cos x - 1)}{\cos 2x(2\cos x - 1)} \\ &= \frac{\sin 2x}{\cos 2x} = \tan 2x = \text{Vế phải.} \end{aligned}
$$

$$
\text{27. a) Ta có } u_{n+1} = 5(n + 1) - 7 = 5n - 2, \text{ suy ra}
$$

$$
u_{n+1} - u_n = 5n - 2 - (5n - 7) = 5 \quad \forall n.
$$

Vậy $(u_n)$ là cấp số cộng và $u_1 = -2, d = 5$.
Lại có $\frac{u_2}{u_1} = \frac{3}{-2} \neq \frac{u_3}{u_2} = \frac{8}{3}$ nên $(u_n)$ không là cấp số nhân.
$$
\text{b) Ta có } u_{n+1} = 9 \cdot 2^{n+1} = 18 \cdot 2^n, \text{ suy ra } u_{n+1} : u_n = 2 \quad \forall n.
$$

Vậy $(u_n)$ là cấp số nhân và $u_1 = 18, q = 2$.
Lại có $u_2 - u_1 = 36 - 18 \neq u_3 - u_2 = 72 - 36$ nên $(u_n)$ không là cấp số cộng.
$$
\text{c) Ta có } \frac{u_2}{u_1} = \frac{3}{1} \neq \frac{u_3}{u_2} = \frac{7}{3} \text{ nên } (u_n) \text{ không là cấp số nhân.}
$$

Lại có $u_2 - u_1 = 3 - 1 \neq u_3 - u_2 = 7 - 3$ nên $(u_n)$ không là cấp số cộng.
---
*117*

28. Ta biết rằng 5 năm là 20 quý.
Phương án 1: Theo giả thiết, số tiền lương kĩ sư nhận được theo mỗi quý là cấp số cộng với số hạng đâu $u_1 = 64,5$ và công sai $d = 10$. Do đó, tổng số tiền lương kĩ sư nhận được sau 5 năm là $S_{20} = \frac{(2u_1 + 19d) \cdot 20}{2} = 3\,190$ (triệu đồng).
Phương án 2: Theo giả thiết, số tiền lương kĩ sư nhận được theo mỗi quý là cấp số nhân với số hạng đâu $v_1 = 24$ và công bội $q = 1,2$. Do đó, tổng số tiền lương kĩ sư nhận được sau 5 năm là $S'_{20} = v_1 \frac{1-q^{20}}{1-q} \approx 4\,480,51$ (triệu đồng). Vậy kĩ sư nên chọn phương án 2.
29. a) Ta có $u_1 = 1, u_2 = 1$ và
$$
\begin{aligned} u_{n+2} &= \frac{(1+\sqrt{5})^{n+2} - (1-\sqrt{5})^{n+2}}{2^{n+2}\sqrt{5}} \\ &= \frac{[(1+\sqrt{5})^{n+1} - (1-\sqrt{5})^{n+1}][1+\sqrt{5}+1-\sqrt{5}] - (1+\sqrt{5})(1-\sqrt{5})[(1+\sqrt{5})^n - (1-\sqrt{5})^n]}{2^{n+2}\sqrt{5}} \\ &= \frac{[(1+\sqrt{5})^{n+1} - (1-\sqrt{5})^{n+1}] \cdot 2 + 4 \cdot [(1+\sqrt{5})^n - (1-\sqrt{5})^n]}{2^{n+2}\sqrt{5}} \\ &= \frac{(1+\sqrt{5})^{n+1} - (1-\sqrt{5})^{n+1}}{2^{n+1}\sqrt{5}} + \frac{(1+\sqrt{5})^n - (1-\sqrt{5})^n}{2^n\sqrt{5}} = u_{n+1} + u_n. \end{aligned}
$$

Vậy $(u_n)$ là dãy số Fibonacci.
<table><tr><td>b)</td><td>n</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td></tr><tr><td></td><td>u<sub>n</sub></td><td>1</td><td>1</td><td>2</td><td>3</td><td>5</td><td>8</td><td>13</td><td>21</td><td>34</td><td>55</td><td>89</td></tr><tr><td></td><td>u<sub>n+1</sub>/u<sub>n</sub></td><td>1</td><td>2</td><td>1,5</td><td>5/3</td><td>8/5</td><td>13/8</td><td>21/13</td><td>34/21</td><td>55/34</td><td>89/55</td><td></td></tr></table>
$$
\begin{aligned} \text{Ta có: } \lim_{n \to +\infty} \frac{u_{n+1}}{u_n} &= \lim_{n \to +\infty} \frac{(1+\sqrt{5})^{n+1} - (1-\sqrt{5})^{n+1}}{2^{n+1}\sqrt{5}} : \frac{(1+\sqrt{5})^n - (1-\sqrt{5})^n}{2^n\sqrt{5}} \\ &= \lim_{n \to +\infty} \frac{1}{2} \cdot \frac{(1+\sqrt{5})^{n+1} - (1-\sqrt{5})^{n+1}}{(1+\sqrt{5})^n - (1-\sqrt{5})^n} = \lim_{n \to +\infty} \frac{1}{2} \cdot \frac{1+\sqrt{5} - (1-\sqrt{5})\left(\frac{1-\sqrt{5}}{1+\sqrt{5}}\right)^n}{1-\left(\frac{1-\sqrt{5}}{1+\sqrt{5}}\right)^n} = \frac{1+\sqrt{5}}{2} \\ \text{(do } \left|\frac{1-\sqrt{5}}{1+\sqrt{5}}\right| < 1 \text{ nên } \lim_{n \to +\infty} \left(\frac{1-\sqrt{5}}{1+\sqrt{5}}\right)^n = 0\text{).} \end{aligned}
$$

---
*118*

$$
30. \text{ a) } \lim_{x \to -2} \frac{2x^2 - x - 10}{x + 2} = \lim_{x \to -2} \frac{(x + 2)(2x - 5)}{x + 2} = \lim_{x \to -2} (2x - 5) = -9.
$$

$$
\text{b) } \lim_{x \to -\infty} \frac{\sqrt{4x^2 + x + 1} - x}{2x + 1} = \lim_{x \to -\infty} \frac{-\sqrt{4 + \frac{1}{x} + \frac{1}{x^2}} - 1}{2 + \frac{1}{x}} = -\frac{3}{2}.
$$

$$
\text{c) } \lim_{x \to 2} \left( \frac{1}{x-2} - \frac{2}{(x-2)^2} \right) = \lim_{x \to 2} \frac{x-4}{(x-2)^2} = -\infty
$$

(do $\lim_{x \to 2} (x-4) = -2 < 0$ và $\lim_{x \to 2} (x-2)^2 = 0$, $(x-2)^2 > 0 \forall x \neq 2$).
$$
\text{d) } \lim_{x \to -5^{-}} \frac{2x}{x+5} = +\infty
$$

(do $\lim_{x \to -5^{-}} 2x = -10 < 0$, $\lim_{x \to -5^{-}} (x+5) = 0$ và $x+5 < 0 \forall x < -5$).
31. Dễ thấy hàm số liên tục trên các khoảng $(-\infty; -1)$ và $(-1; +\infty)$.
Hàm số liên tục trên toàn bộ tập số thực $\mathbb{R}$ khi và chỉ khi hàm số liên tục tại $x = -1$.
Ta xét tính liên tục của hàm số tại $x = -1$. Ta có:
$$
\lim_{x \to -1^{+}} f(x) = \lim_{x \to -1^{+}} \frac{\sqrt{x+5}-2}{x+1} = \lim_{x \to -1^{+}} \frac{x+5-4}{(x+1)(\sqrt{x+5}+2)} = \lim_{x \to -1^{+}} \frac{1}{\sqrt{x+5}+2} = \frac{1}{4}
$$

$$
\lim_{x \to -1^{-}} f(x) = \lim_{x \to -1^{-}} (m \cdot 4^{-x} + 1) = 4m + 1, \text{ và } f(-1) = 4m + 1.
$$

Suy ra hàm số liên tục trên $\mathbb{R}$ khi và chỉ khi $\frac{1}{4} = 4m + 1 \Leftrightarrow m = -\frac{3}{16}$.
32. a) Ta có: $3^{x^2-3x} = 4^{4x} \Leftrightarrow x^2 - 3x = 4x\log_3 4 \Leftrightarrow x(x-3-4\log_3 4) = 0 \Leftrightarrow x = 0$ hoặc $x = 3 + 4\log_3 4$. Vì vậy tập nghiệm của phương trình đã cho là $S = \{0; 3 + 4\log_3 4\}$.
b) Điều kiện: $x^2 - x - 3 > 0$ và $2x - 1 > 0$. Ta có:
$$
\log_3 (x^2 - x - 3) = \log_3 (2x - 1) + 1
$$

$$
\Leftrightarrow \log_3 (x^2 - x - 3) = \log_3 (2x - 1) + \log_3 3
$$

$$
\Leftrightarrow \log_3 (x^2 - x - 3) = \log_3 3(2x - 1)
$$

$$
\Leftrightarrow x^2 - x - 3 = 3(2x - 1)
$$

$$
\Leftrightarrow x^2 - 7x = 0 \Leftrightarrow x = 0; x = 7.
$$

---
*119*

Đối chiếu với điều kiện, thì chỉ có $x = 7$ thoả mãn.
Vậy nghiệm của phương trình đã cho là $x = 7$.
33. Ta có $f'(x) = 2 \cdot 3^{2x-1} \cdot \ln 3$; $g'(x) = \ln 9$.
Khi đó: $f'(x) < g'(x) \Leftrightarrow 2 \cdot 3^{2x-1} \cdot \ln 3 < \ln 9 \Leftrightarrow 3^{2x-1} < 1 \Leftrightarrow 2x - 1 < 0 \Leftrightarrow x < \frac{1}{2}$.
Vậy nghiệm của bất phương trình đã cho là $(-\infty; \frac{1}{2})$.
$$
34. \text{a) } y' = -\sin 2x + \frac{6x + 1}{2\sqrt{3x^2 + x + 1}}.
$$

$$
\text{b) } y' = \frac{2\log_5 x}{x \ln 5} - 7e^{2-7x}.
$$

35. Gọi hoành độ điểm $M$ là $x_0$.
Theo giả thiết: $y'(x_0) = 1 \Leftrightarrow 6x_0^2 - 6x_0 - 11 = 1 \Leftrightarrow x_0 = -1$ hoặc $x_0 = 2$.
Vậy $M(-1; 19)$ hoặc $M(2; -5)$.
36. a) Vật có li độ lớn nhất khi $10\cos\left(\frac{2\pi}{5}t + \frac{\pi}{3}\right) = 10 \Leftrightarrow t = \frac{-5}{6} + 5k, k \in \mathbb{Z}$.
Do $t \ge 0$ nên thời điểm đâu tiên vật có li độ lớn nhất tương ứng với $k = 1$, tức là tại thời điểm $t = \frac{-5}{6} + 5 = \frac{25}{6}$ (giây).
b) Ta có vận tốc $v(t) = x'(t) = -4\pi\sin\left(\frac{2\pi}{5}t + \frac{\pi}{3}\right)$.
Vận tốc bằng 0 tức là $-4\pi\sin\left(\frac{2\pi}{5}t + \frac{\pi}{3}\right) = 0 \Leftrightarrow t = \frac{-5}{6} + \frac{5}{2}k, k \in \mathbb{Z}$.
Do $t \ge 0$ nên thời điểm đâu tiên vật có vận tốc bằng 0 tương ứng với $k = 1$, tức là tại thời điểm $t = \frac{-5}{6} + \frac{5}{2} = \frac{5}{3}$ (giây).
c) Ta có gia tốc $a(t) = x''(t) = -\frac{8\pi^2}{5}\cos\left(\frac{2\pi}{5}t + \frac{\pi}{3}\right)$.
Gia tốc bằng 0 tức là $-\frac{8\pi^2}{5}\cos\left(\frac{2\pi}{5}t + \frac{\pi}{3}\right) = 0 \Leftrightarrow t = \frac{5}{12} + \frac{5}{2}k, k \in \mathbb{Z}$.
Do $t \ge 0$ nên thời điểm đâu tiên vật có gia tốc bằng 0 tương ứng với $k = 1$, tức là tại thời điểm $t = \frac{5}{12} + \frac{5}{2} = \frac{35}{12}$ (giây).
---
*120*

- 37. a) Tổng số khách hàng là $n = 15 + 27 + 38 + 27 + 13 = 120$. Nhóm chứa mốt là nhóm [20; 25). Mốt của mẫu số liệu ghép nhóm này là:
$$
M_0 = 20 + \frac{38 - 25}{(38 - 25) + (38 - 29)} \cdot 5 \approx 22,95.
$$

Vậy mức giá có nhiều khách hàng lựa chọn nhất là khoảng 22,95 triệu đồng/m².
- b) Nhóm chứa tứ phân vị thứ ba là nhóm [25; 30). Tứ phân vị thứ ba của mẫu số liệu ghép nhóm là:
$$
Q_3 = 25 + \frac{90 - 78}{29} \cdot 5 \approx 27,07.
$$

Vậy công ty nên tập trung vào các bất động sản có mức giá ít nhất là 27,07 triệu đồng/m².
- 38. a) Các kết quả thuận lợi cho B là: (1,6); (2,5); (3,4); (4,3); (5,2); (6,1).
$$
\text{Vậy } P(B) = \frac{6}{36} = \frac{1}{6}.
$$

- b) Gọi $A_1$ là biến cố: “Xúc xắc I ra mặt 6 chấm”, $A_2$ là biến cố: “Xúc xắc II ra mặt 6 chấm”. Khi đó $A = A_1 \cup A_2$. Theo công thức cộng xác suất, ta có:
$$
P(A) = P(A_1 \cup A_2) = P(A_1) + P(A_2) - P(A_1A_2). \quad (1)
$$

$$
\text{Ta có: } P(A_1) = P(A_2) = \frac{1}{6}.
$$

Vì việc gieo hai xúc xắc là độc lập nên hai biến cố $A_1, A_2$ độc lập. Theo quy tắc nhân xác suất, ta có: $P(A_1A_2) = P(A_1)P(A_2) = \frac{1}{36}$.
$$
\text{Thay vào (1) ta được } P(A) = \frac{11}{36}.
$$

- b) Xét biến cố AB: “Tổng số chấm xuất hiện trên mặt của hai xúc xắc bằng 7, trong đó có ít nhất một xúc xắc xuất hiện mặt 6 chấm.”
Các kết quả thuận lợi cho AB là (1,6); (6,1).
$$
\text{Do đó: } P(AB) = \frac{2}{36} = \frac{1}{18}.
$$

$$
\text{Lại có } P(A) \cdot P(B) = \frac{11}{36} \cdot \frac{1}{6} = \frac{11}{216}.
$$

$$
\text{Suy ra } P(AB) \neq P(A)P(B).
$$

Vậy A, B không độc lập.
---
*121*

39. a) Vì $SA \perp (ABCD) \Rightarrow SA \perp BC$ mà $BC \perp AB \Rightarrow BC \perp (SAB) \Rightarrow (SBC) \perp (SAB)$.
b) Vì $SA \perp (ABCD)$ nên đường thẳng $AC$ là hình chiếu vuông góc của $SC$ trên mặt phẳng $(ABCD)$, do đó góc giữa đường thẳng $SC$ và mặt phẳng $(ABCD)$ là góc giữa hai đường thẳng $SC$ và $AC$.
Ta có: $SA \perp AC$ và $SA = AC = a\sqrt{2}$ nên tam giác $SAC$ vuông cân tại $A$, suy ra góc giữa hai đường thẳng $SC$ và $AC$ bằng $45^\circ$.
Vậy góc giữa đường thẳng $SC$ và mặt phẳng $(ABCD)$ bằng $45^\circ$.
c) Kẻ $AH$ vuông góc với $SB$ tại $H$, vì $BC \perp (SAB)$ nên $BC \perp AH$, suy ra $AH \perp (SBC)$. Do đó khoảng cách từ điểm $A$ đến mặt phẳng $(SBC)$ bằng $AH$.
Xét tam giác $SAB$ vuông tại $A$, có đường cao $AH$, khi đó:
$$
AH = \frac{SA \cdot AB}{SB} = \frac{a \cdot a\sqrt{2}}{\sqrt{a^2 + 2a^2}} = \frac{a\sqrt{6}}{3}.
$$

40. a) Gọi $O$ là giao điểm của $AC$ và $BD$. Vì $S.ABCD$ là hình chóp đều nên $SO \perp (ABCD)$.
Ta có tam giác $SAO$ vuông tại $O$ nên theo định lí
$$
\text{Pythagore: } SO = \sqrt{SA^2 - OA^2} = \frac{a\sqrt{6}}{2}.
$$

Thể tích khối chóp $S.ABCD$ bằng
$$
\frac{1}{3} \cdot S_{ABCD} \cdot SO = \frac{a^3 \sqrt{6}}{6}.
$$

b) Vì $AD // (SBC)$ và mặt phẳng $(SBC)$ chứa $SB$ nên
$$
d(AD, SB) = d(AD, (SBC)) = d(A, (SBC)).
$$

Đường thẳng $AO$ cắt mặt phẳng $(SBC)$ tại $C$ và $O$ là trung điểm của đoạn $AC$ nên $d(A, (SBC)) = 2 \cdot d(O, (SBC))$.
Kẻ $OM$ vuông góc với $BC$ tại $M$, $OH$ vuông góc với $SM$ tại $H$ thì
$$
BC \perp (SOM) \Rightarrow BC \perp OH \Rightarrow OH \perp (SBC) \Rightarrow d(O, (SBC)) = OH.
$$

Tam giác $SOM$ vuông tại $O$, có đường cao $OH$, khi đó $OH = \frac{SO \cdot OM}{SM} = \frac{a\sqrt{42}}{14}$.
$$
\text{Vậy } d(AD, SB) = 2 \cdot OH = \frac{a\sqrt{42}}{7}.
$$

---
*122*

- 41. a) Kẻ $AH$ vuông góc với $B'C'$ tại $H$ thì $AH \perp (A'B'C')$ và $H$ là trung điểm của $B'C'$, tam giác $A'B'C'$ đều nên $A'H \perp B'C'$ $\Rightarrow B'C' \perp (AA'H) \Rightarrow B'C' \perp AA'$.
Mà $BB' // AA'$ nên $B'C' \perp BB'$ hay $BCC'B'$ là hình chữ nhật.
b) Tam giác $AA'H$ vuông tại $H$, ta có:
$$
A'H = \frac{a\sqrt{3}}{2} \Rightarrow AH = \sqrt{AA'^2 - A'H^2} = \frac{3a}{2}.
$$

Thể tích khối lăng trụ $ABC.A'B'C'$ bằng $S_{A'B'C'} \cdot AH = \frac{3a^3\sqrt{3}}{8}$.
c) Vì $A'H$ là hình chiếu vuông góc của $AA'$ trên mặt phẳng $(A'B'C')$ nên góc giữa đường thẳng $AA'$ và mặt phẳng $(A'B'C')$ là góc giữa hai đường thẳng $AA'$ và $A'H$, mà $(AA', A'H) = \overline{AA'H}$.
Tam giác $AA'H$ vuông tại $H$, ta có: $\cos \overline{AA'H} = \frac{A'H}{AA'} = \frac{1}{2} \Rightarrow \overline{AA'H} = 60^\circ$.
Vậy góc giữa đường thẳng $AA'$ và mặt phẳng $(A'B'C')$ bằng $60^\circ$.
- 42. a) Góc giữa đường thẳng $A'C$ và mặt phẳng $(ABCD)$ là góc giữa hai đường thẳng $A'C$ và $AC$ bằng $\overline{A'CA} = 30^\circ$ $\Rightarrow AA' = AC \cdot \tan 30^\circ = a\sqrt{3} \cdot \frac{1}{\sqrt{3}} = a$.
Thể tích khối chữ nhật $ABCD.A'B'C'D'$ bằng $AB \cdot AD \cdot AA' = a^3\sqrt{2}$.
b) Vì $CD' // (A'BD)$ và mặt phẳng $(A'BD)$ chứa $BD$ nên
$$
d(CD', BD) = d(CD', (A'BD)) = d(D', (A'BD)).
$$

Vì $AD'$ cắt mặt phẳng $(A'BD)$ tại trung điểm của đoạn $AD'$ nên
$$
d(D', (A'BD)) = d(A, (A'BD)).
$$

Đặt $d(A, (A'BD)) = h$ thì $\frac{1}{h^2} = \frac{1}{AB^2} + \frac{1}{AD^2} + \frac{1}{AA'^2} = \frac{5}{2a^2} \Rightarrow h = \frac{a\sqrt{10}}{5}$.
$$
\text{Vậy } d(CD', BD) = \frac{a\sqrt{10}}{5}.
$$

---
*123*

43. a) Ta có $S_{AA'M} = \frac{1}{2} \cdot S_{ABB'A'} = a^2$ và $CC' \parallel (ABB'A')$
$$
\text{nên } d(N, (AA'M)) = d(C, (ABB'A')) = \frac{a\sqrt{3}}{2}.
$$

Thể tích khối chóp $AA'MN$ bằng
$$
\frac{1}{3} \cdot S_{AA'M} \cdot d(N, (AA'M)) = \frac{a^3 \sqrt{3}}{6}.
$$

b) Gọi $I$ là trung điểm của $MN$ thì
$$
AI \perp MN, A'I \perp MN \Rightarrow [A, MN, A'] = \overline{AIA'}.
$$

$$
\text{Ta có } AI = A'I = \sqrt{AM^2 - MI^2} = \sqrt{AB^2 + BM^2 - MI^2} = \frac{a\sqrt{7}}{2}.
$$

Theo định lí côsin áp dụng cho tam giác $AA'I$, ta có:
$$
\cos \overline{AIA'} = \frac{AI^2 + A'I^2 - AA'^2}{2 \cdot AI \cdot A'I} = \frac{-1}{7}.
$$

---
*124*

---
*KẾT NỐI TRI THỨC VỚI CUỘC SỐNG*

HUÂN CHƯƠNG HỔ CHÍ MINH
## BỘ SÁCH BÀI TẬP LỚP 11 – KẾT NỐI TRI THỨC VỚI CUỘC SỐNG

- 1.ài tập Ngữ văn 11, tập một
- 2.ài tập Ngữ văn 11, tập hai
- 3.ài tập Toán 11, tập một
- 4.ài tập Toán 11, tập hai
- 5.ài tập Lịch sử 11
- 6.ài tập Di lí 11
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
- Sách điện tử: http://hanhtrangso.nxbgd.vn
Kích hoạt để mở học liệu điện tử: Cào lớp nhũ trên tem để nhận mã số. Truy cập http://hanhtrangso.nxbgd.vn và nhập mã số tại biểu tượng chìa khoá.
ISBN 978-604-0-34974-3
9 786040 349743
Giá: ... đ
