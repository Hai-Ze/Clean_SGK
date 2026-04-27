# Bai 19 Lôgarit

================================================================================

## BÀI TẬP

- 6.1. Tính:
a) $\left(\frac{1}{5}\right)^{-2}$;

b) $4^{\frac{3}{2}}$;

c) $\left(\frac{1}{8}\right)^{-\frac{2}{3}}$;

d) $\left(\frac{1}{16}\right)^{-0,75}$.

- 6.2. Thực hiện phép tính:
a) $27^{\frac{2}{3}} + 81^{-0,75} - 25^{0,5}$;

b) $4^{2-3\sqrt{7}} \cdot 8^{2\sqrt{7}}$.

- 6.3. Rút gọn các biểu thức sau:
a) $A = \frac{x^5 y^{-2}}{x^3 y} (x, y \neq 0)$;

b) $B = \frac{x^2 y^{-3}}{(x^{-1} y^4)^{-3}} (x, y \neq 0)$.

- 6.4. Cho $x, y$ là các số thực dương. Rút gọn các biểu thức sau:
a) $A = \frac{x^{\frac{1}{3}}\sqrt{y} + y^{\frac{1}{3}}\sqrt{x}}{\sqrt[6]{x} + \sqrt[6]{y}}$;

b) $B = \left(\frac{x^{\sqrt{3}}}{y^{\sqrt{3}-1}}\right)^{\sqrt{3}+1} \cdot \frac{x^{-\sqrt{3}-1}}{y^{-2}}$.

- 6.5. Chứng minh rằng: $\sqrt{4+2\sqrt{3}} - \sqrt{4-2\sqrt{3}} = 2$.
- 6.6. Không sử dụng máy tính cầm tay, hãy so sánh:
a) $5^{6\sqrt{3}}$ và $5^{3\sqrt{6}}$;

b) $\left(\frac{1}{2}\right)^{-\frac{4}{3}}$ và $\sqrt{2} \cdot 2^{\frac{2}{3}}$.

- 6.7. Nếu một khoản tiền gốc $P$ được gửi ngân hàng với lãi suất hằng năm $r$ ($r$ được biểu thị dưới dạng số thập phân), được tính lãi $n$ lần trong một năm, thì tổng số tiền $A$ nhận được (cả vốn lẫn lãi) sau $N$ ki gửi cho bởi công thức sau:
$$
A = P \left(1 + \frac{r}{n}\right)^N
$$

Hỏi nếu bác An gửi tiết kiểm số tiền 120 triệu đồng theo ki hạn 6 tháng với lãi suất không đổi là 5% một năm, thì số tiền thu được (cả vốn lẫn lãi) của bác An sau 2 năm là bao nhiêu?
- 6.8. Năm 2021, dân số của một quốc gia ở châu Á là 19 triệu người. Người ta ước tính rằng dân số của quốc gia này sẽ tăng cấp đối sau 30 năm nữa. Khi đó dân số $A$ (triệu người) của quốc gia đó sau $t$ năm kể từ năm 2021 được ước tính bằng công thức $A = 19 \cdot 2^{\frac{t}{30}}$. Hỏi với tốc độ tăng dân số như vậy thì sau 20 năm nữa dân số của quốc gia này sẽ là bao nhiêu? (Làm tròn kết quả đến chữ số hàng triệu).
---
*9*

Bài 19
LÔGARIT
## THUẬT NGỮ

- Lôgarit
- Lôgarit thập phân
- Lôgarit tự nhiên
- Cơ số của lôgarit
- Số e
## KIỂN THỨC, KĨ NĂNG

- NHận biết khái niệm lôgarit cơ số $a$ của một số thực dương.
- Giải thích các tính chất của phép tính lôgarit nhờ sử dụng định nghĩa hoặc các tính chất đã biết trước đó.
- Sử dụng tính chất của phép tính lôgarit trong tính toán các biểu thức số và rút gọn các biểu thức chứa biến.
- Tính giá trị (đúng hoặc gần đúng) của lôgarit bằng cách sử dụng máy tính cầm tay.
- Giải quyết một số vấn đề có liên quan đến môn học khác hoặc thực tiễn gắn với phép tính lôgarit.
Bác An gửi tiết niêm ngân hàng 100 triệu đồng kì hạn 12 tháng, với lãi suất không đổi là 6% một năm. Khi đó sau $n$ năm gửi thì tổng số tiền bác An thu được (cả vốn lẫn lãi) cho bởi công thức sau:
$$
A = 100 \cdot (1 + 0,06)^n \text{ (triệu đồng).}
$$

Hỏi sau ít nhất bao nhiêu năm, tổng số tiền bác An thu được là không dưới 150 triệu đồng?
## 1. KHÁI NIỆM LÔGARIT

### HĐ1. NHận biết khái niệm lôgarit

Tìm $x$, biết:
a) $2^x = 8$;

b) $2^x = \frac{1}{4}$;

c) $2^x = \sqrt{2}$.

Cho $a$ là một số thực dương khác 1 và $M$ là một số thực dương. Số thực $\alpha$ để $a^\alpha = M$ được gọi là **lôgarit cơ số $a$ của $M$** và kí hiệu là $\log_a M$.
$$
\alpha = \log_a M \Leftrightarrow a^{\alpha} = M.
$$

**Chú ý.** Không có lôgarit của số âm và số 0. Cơ số của lôgarit phải dương và khác 1.
Từ định nghĩa lôgarit, ta có các tính chất sau:
Với $0 < a \neq 1$, $M > 0$ và $\alpha$ là số thực tuỳ ý, ta có:
$$
\log_a 1 = 0; \log_a a = 1;
$$

$$
a^{\log_a M} = M; \log_a a^{\alpha} = \alpha.
$$

Ví dụ 1. Tính: a) $\log_2 \frac{1}{8}$;
Giải
a) $\log_2 \frac{1}{8} = \log_2 2^{-3} = -3$.

b) $\log_{\sqrt{3}} 9$.

b) $\log_{\sqrt{3}} 9 = \log_{\sqrt{3}} (\sqrt{3})^4 = 4$.

---
*10*

- Luyên tập 1. Tính: a) $\log_3 3\sqrt{3}$;
- b) $\log_1 \frac{32}{2}$.
## 2. TÍNH CHẤT CỦA LÔGARIT

### a) Quy tắc tính lôgarit

- HĐ2. NHận biết quy tắc tính lôgarit
Cho $M = 2^5$, $N = 2^3$. Tính và so sánh:
- a) $\log_2 (MN)$ và $\log_2 M + \log_2 N$; b) $\log_2 \left(\frac{M}{N}\right)$ và $\log_2 M - \log_2 N$.
Giả sử $a$ là số thực dương khác 1, $M$ và $N$ là các số thực dương, $\alpha$ là số thực tuỳ ý. Khi đó:
$$
\log_a (MN) = \log_a M + \log_a N;
$$

$$
\log_a \left(\frac{M}{N}\right) = \log_a M - \log_a N;
$$

$$
\log_a M^\alpha = \alpha \log_a M.
$$

- Ví dụ 2. Tính giá trị của các biểu thức sau:
a) $\log_4 2 + \log_4 32$;

b) $\log_2 80 - \log_2 5$.

Giải
a) $\log_4 2 + \log_4 32 = \log_4 (2 \cdot 32) = \log_4 64 = \log_4 4^3 = 3\log_4 4 = 3$.

b) $\log_2 80 - \log_2 5 = \log_2 \frac{80}{5} = \log_2 16 = \log_2 2^4 = 4\log_2 2 = 4$.

- Luyên tập 2. Rút gọn biểu thức:
$$
A = \log_2 (x^3 - x) - \log_2 (x + 1) - \log_2 (x - 1) \quad (x > 1).
$$

### b) Đổi cơ số của lôgarit

Trong nhiều vấn đề lí thuyết và ứng dụng, chúng ta cần đổi từ lôgarit theo một cơ số này sang lôgarit theo một cơ số khác.
- HĐ3. Xây dựng công thức đổi cơ số của lôgarit
Giả sử đã cho $\log_a M$ và ta muốn tính $\log_b M$. Để tìm mối liên hệ giữa $\log_a M$ và $\log_b M$, hãy thực hiện các yêu cầu sau:
- a) Đặt $y = \log_a M$, tính $M$ theo $y$;
- b) Lấy lôgarit theo cơ số $b$ cả hai vế của kết quả nhận được trong câu a, từ đó suy ra công thức mới để tính $y$.
---
*11*

Với các cơ số lôgarit $a$ và $b$ bất kì $(0 < a \neq 1, 0 < b \neq 1)$ và $M$ là số thực dương tuỳ ý, ta luôn có:
$$
\log_a M = \frac{\log_b M}{\log_b a}
$$

### Ví dụ 3. Không dùng máy tính cầm tay, hãy tính $\log_4 8$.

**Giải**
$$
\text{Ta có: } \log_4 8 = \frac{\log_2 8}{\log_2 4} = \frac{\log_2 2^3}{\log_2 2^2} = \frac{3}{2}.
$$

### Ví dụ 4. Chứng minh rằng:

a) Nếu $a$ và $b$ là hai số dương khác 1 thì $\log_a b = \frac{1}{\log_b a}$;
b) Nếu $a$ là số dương khác 1, $M$ là số dương và $\alpha \neq 0$, thì $\log_{a^\alpha} M = \frac{1}{\alpha} \log_a M$.
**Giải**
a) Theo công thức đổi cơ số, ta có: $\log_a b = \frac{\log_b b}{\log_b a} = \frac{1}{\log_b a}$.
b) Theo công thức đổi cơ số, ta có: $\log_{a^\alpha} M = \frac{\log_a M}{\log_a a^\alpha} = \frac{1}{\alpha} \log_a M$.
### Lpolation tập 3. Không dùng máy tính cầm tay, hãy tính $\log_9 \frac{1}{27}$.

## 3. LÔGARIT THẬP PHÂN VÀ LÔGARIT TỰ NHIÊN

### a) Lôgarit thập phân

Trong thực hành, ta hay dùng hệ đếm thập phân (hệ đếm cơ số 10); lôgarit cơ số 10 đóng vai trò quan trọng trong tính toán.
Lôgarit cơ số 10 của một số dương $M$ gọi là lôgarit thập phân của $M$, kí hiệu là $\log M$ hoặc $\lg M$ (đọc là lốc của $M$).
### Ví dụ 5. Độ pH của một dung dịch hoá học được tính theo công thức:

$$
\text{pH} = -\log [\text{H}^+],
$$

trong đó $[\text{H}^+]$ là nồng độ (tính theo mol/lít) của các ion hydrogen. Giá trị pH nằm trong khoảng từ 0 đến 14. Nếu pH < 7 thì dung dịch có tính acid, nếu pH > 7 thì dung dịch có tính base, còn nếu pH = 7 thì dung dịch là trung tính.
a) Tính độ pH của dung dịch có nồng độ ion hydrogen bằng 0,01 mol/lít.
b) Xác định nồng độ ion hydrogen của một dung dịch có độ pH = 7,4.
**Giải**
a) Khi $[\text{H}^+] = 0,01$, ta có: $\text{pH} = -\log 0,01 = -\log 10^{-2} = 2$.
b) Nồng độ ion hydrogen trong dung dịch đó là $[\text{H}^+] = 10^{-7,4}$.
---
*12*

## b) Số e và lôgarit tự nhiên

###ined

Ta đã biết: Nếu bring gian hàng một số vốn ban đâu là $P$ theo thể thức lãi kép với lãi suất hằng năm không đổi là $r$ và chia mỗi năm thành $m$ thì tính lãi thì sau $t$ năm (tức là sau $tm$ thì) số tiền thu được (cả vốn lấn lãi) là
$$
A_m = P \left(1 + \frac{r}{m}\right)^{tm}.
$$

Nếu thì tính lãi được chia càng ngày càng nhỏ, tức là tính lãi hằng ngày, hằng giờ, hằng phút, hằng giây,... thì dẫn đến việc tính giới hạn của dãy số $A_m$ khi $m \to +\infty$. Ta có:
$$
A_m = P \left(1 + \frac{r}{m}\right)^{tm} = P \left[ \left(1 + \frac{1}{m}\right)^{\frac{m}{r}} \right]^{tr}.
$$

Để tính giới hạn $\lim_{m \to +\infty} A_m$, ta cần xét giới hạn $\lim_{m \to +\infty} \left(1 + \frac{1}{m}\right)^{\frac{m}{r}}$.
Một cách tổng quát, ta xét giới hạn $\lim_{x \to +\infty} \left(1 + \frac{1}{x}\right)^x$.
Người ta chứng minh được giới hạn trên tồn tại, nó là một số vô tỉ có giá trị bằng $2,718281828...$ và kí hiệu là $e$. vậy
$$
e = \lim_{x \to +\infty} \left(1 + \frac{1}{x}\right)^x \approx 2,7183.
$$

Từ các kết quả trên suy ra $\lim_{m \to +\infty} A_m = Pe^{tr}$.
Thể thức tính lãi khi $m \to +\infty$ theo cách trên gọi là thể thức lãi kép liên tục.
Như vậy, với số vốn ban đâu là $P$, theo thể thức lãi kép liên tục, lãi suất hằng năm không đổi là $r$ thì sau $t$ năm, số tiền thu được cả vốn lấn lãi sẽ là
$$
A = Pe^{tr}.
$$

Công thức trên gọi là công thức lãi kép liên tục.
### Lôgarit tự nhiên

Ta có định nghĩa sau:
Lôgarit cơ số e của một số dương $M$ gọi là lôgarit tự nhiên của $M$, kí hiệu là $\ln M$ (đọc là lôgarit Nêpe của $M$).
» Ví dụ 6. Biết thời gian cần thiết (tính theo năm) để tăng cấp số tiền đâu tư theo thể thức lãi kép liên tục với lãi suất không đổi $r$ mỗi năm được cho bởi công thức sau:
$$
t = \frac{\ln 2}{r}.
$$

Tính thời gian cần thiết để tăng cấp một khoản đâu tư khi lãi suất là 6% mỗi năm (làm tròn kết quả đến chữ số thập phân thứ nhất).
---
*13*

##

Ta có: $r = 6\% = 0,06$. Do đó thời gian cần thiết để tăng cấpinter khoản đâu tư là
$$
t = \frac{\ln 2}{r} = \frac{\ln 2}{0,06} \approx 11,6 (\text{năm}).
$$

### c) Tính lôgarit bằng máy tính cầm tay

Có thể dùng máy tính cầm tay để tính lôgarit của một số dương.
<table><thead><tr><th>Tính (làm tròn kết quả đến chữ số thập phân thứ tư)</th><th>Bấm phím</th><th>Màn hình hiện</th><th>Kết quả</th></tr></thead><tbody><tr><td>log 6,52</td><td>log 1 0 ▶ 6 • 5 2 =</td><td>0.8142475957</td><td>log 6,52 ≈ 0,8142</td></tr><tr><td>ln 6,52</td><td>ln 6 • 5 2 =</td><td>1.874874376</td><td>ln 6,52 ≈ 1,8749</td></tr><tr><td>log<sub>14</sub> 17</td><td>log<sub>14</sub> 1 4 ▶ 1 7 =</td><td>1.073570215</td><td>log<sub>14</sub> 17 ≈ 1,0736</td></tr></tbody></table>
### Ví dụ 7.
####

$$
\text{Ta có: } A = 100 \cdot (1 + 0,06)^n = 100 \cdot 1,06^n.
$$

$$
\text{Với } A = 150, \text{ ta có: } 100 \cdot 1,06^n = 150 \text{ hay } 1,06^n = 1,5, \text{ tức là } n = \log_{1,06} 1,5 \approx 6,96.
$$

Vì gửi tiết kia 12 tháng (tức là 1 năm) nên $n$ phải là số nguyên. Do đó ta chọn $n = 7$.
Vậy sau ít nhất 7 năm thì bác An nhận được số tiền ít nhất là 150 triệu đồng.
### Vận dụng. Cô Hương gửi tiết kia 100 triệu đồng với lãi suất 6% một năm.
- a) Tính số tiền cô Hương thu được (cả vốn lẫn lãi) sau 1 năm, nếu lãi suất được tính theo một trong các thể thức sau:
- Lãi kép kia hạn 12 tháng;
- Lãi kép kia hạn 1 tháng;
- Lãi kép liên tục.
- b) Tính thời gian cần thiết để cô Hương thu được số tiền (cả vốn lẫn lãi) là 150 triệu đồng nếu gửi theo thể thức lãi kép liên tục (làm tròn kết quả đến chữ số thập phân thứ nhất).
- Công thức lãi kép tính số tiền thu được sau $N$ kia gửi là $A = 100 \cdot \left(1 + \frac{0,06}{n}\right)^N$, trong đó $n$ là số kia tính lãi trong 1 năm.
- Công thức lãi kép liên tục tính số tiền thu được sau $t$ năm gửi là $A = 100 \cdot e^{0,06t}$.
## BÀI TẬP

6.9. Tính:
- a) $\log_2 2^{-13}$;
- b) $\ln e^{\sqrt{2}}$;
- c) $\log_8 16 - \log_8 2$;
- d) $\log_2 6 \cdot \log_6 8$.
6.10. Viết mỗi biểu thức sau thành lôgarit của một biểu thức (giả thiết các biểu thức đều có nghĩa):
$$
\text{a) } A = \ln\left(\frac{x}{x-1}\right) + \ln\left(\frac{x+1}{x}\right) - \ln(x^2 - 1);
$$

$$
\text{b) } B = 21\log_3 \sqrt[3]{x} + \log_3(9x^2) - \log_3 9.
$$

---
*14*

