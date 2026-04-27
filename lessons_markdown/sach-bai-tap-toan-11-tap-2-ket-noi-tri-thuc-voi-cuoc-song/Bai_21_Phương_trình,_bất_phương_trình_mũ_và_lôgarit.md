# Bai 21 Phương trình, bất phương trình mũ và lôgarit

================================================================================

- 6.27. Nếu một ô kính ngăn khoảng 3% ánh sáng truyền qua nó thì phần trăm ánh sáng $p$ truyền qua $n$ ô kính liên tiếp được cho gần đúng bởi hàm số sau:
$$
p(n) = 100 \cdot (0,97)^n.
$$

- a) Có bao nhiêu phần trăm ánh sáng sẽ truyền qua 10 ô kính?
- b) Có bao nhiêu phần trăm ánh sáng sẽ truyền qua 25 ô kính?
(Kết quả ở câu a và câu b được làm tròn đến hàng đơn vị).
- 6.28. Số tiền ban đâu 120 triệu đồng được gửi tiếtniêm với lãi suất năm không đổi là 6%. Tính số tiền (cả vốn lẫn lãi) thu được sau 5 năm nếu nó được tính lãi kép:
- a) hằng quý;
- b) hằng tháng;
- c) liên tục.
(Kết quả được tính theo đơn vị triệu đồng và làm tròn đến chữ số thập phân thứ ba).
- 6.29. Chu kì bán rã của đồng vị phóng xạ Radi 226 là khoảng 1 600 năm. Giả sử khối lượng $m$ (tính bằng gam) còn lại sau $t$ năm của một lượng Radi 226 được cho bởi công thức:
$$
m = 25 \cdot \left(\frac{1}{2}\right)^{\frac{t}{1600}}.
$$

- a) Khối lượng ban đâu (khi $t = 0$) của lượng Radi 226 đó là bao nhiêu?
- b) Sau 2 500 năm khối lượng của lượng Radi 226 đó là bao nhiêu?
- 6.30. Trong Vật lí, mức cường độ âm (tính bằng deciben, kí hiệu là dB) được tính bởi công thức $L = 10 \log \frac{l}{l_0}$, trong đó $l$ là cường độ âm tính theo $W/m^2$ và $l_0 = 10^{-12} W/m^2$ là cường độ âm chuẩn, tức là cường độ âm thấp nhất mà tai người có thể nghe được.
- a) Tính mức cường độ âm của một cuộc trò chuyện bình thường có cường độ âm là $10^{-7} W/m^2$.
- b) Khi cường độ âm tăng lên 1 000 lần thì mức cường độ âm (đại lượng đặc trưng cho độ to nhỏ của âm) thay đổi thế nào?
---
*15*

BÀI 21
## # PHƯƠNG TRÌNH, BẤT PHƯƠNG TRÌNH MỮ VÀ LÔGARIT

## A – Kiến thức cần nhớ

- 1. Phương trình mũ cơ bản có dạng $a^x = b$ (với $0 < a \neq 1$).
- Nếu $b > 0$ thì phương trình có nghiệm duy nhất $x = \log_a b$.
- Nếu $b \le 0$ thì phương trình vô nghiệm.
- 2. Phương trình lôgarit cơ bản có dạng $\log_a x = b$ ($0 < a \neq 1$).
Phương trình lôgarit cơ bản $\log_a x = b$ có nghiệm duy nhất $x = a^b$.
- 3. Bất phương trình mũ cơ bản có dạng $a^x > b$ (hoặc $a^x \ge b, a^x < b, a^x \le b$) với $0 < a \neq 1$.
Xét bất phương trình dạng $a^x > b$:
- Nếu $b \le 0$ thì tập nghiệm của bất phương trình là $\mathbb{R}$.
- Nếu $b > 0$ thì bất phương trình tương đương với $a^x > a^{\log_a b}$.
Với $a > 1$, nghiệm của bất phương trình là $x > \log_a b$.
Với $0 < a < 1$, nghiệm của bất phương trình là $x < \log_a b$.
- 4. Bất phương trình lôgarit cơ bản có dạng $\log_a x > b$ (hoặc $\log_a x \ge b, \log_a x < b, \log_a x \le b$) với $0 < a \neq 1$.
Xét bất phương trình dạng $\log_a x > b$:
- Nếu $a > 1$ thì nghiệm của bất phương trình là $x > a^b$.
- Nếu $0 < a < 1$ thì nghiệm của bất phương trình là $0 < x < a^b$.
## B – Ví dụ

Ví dụ 1. (Giải phương trình mũ, lôgarit) các phương trình sau:
$$
\text{a) } 2^{2x-1} + 4^{x+1} = 3;
$$

$$
\text{b) } \log_5 (x + 6) + \log_5 (x + 2) = 1.
$$

---
*16*

## Giải

$$
\text{a) Ta có: } 2^{2x-1} + 4^{x+1} = 3 \Leftrightarrow \frac{4^x}{2} + 4 \cdot 4^x = 3 \Leftrightarrow \frac{9}{2} \cdot 4^x = 3 \Leftrightarrow 4^x = \frac{2}{3} \Leftrightarrow x = \log_4 \frac{2}{3}.
$$

Vậy nghiệm của phương trình đã cho là $x = \log_4 \frac{2}{3}$.
$$
\text{b) Điều kiện: } x + 6 > 0 \text{ và } x + 2 > 0, \text{ tức là } x > -2. \text{ Ta có:}
$$

$$
\log_5 (x + 6) + \log_5 (x + 2) = 1
$$

$$
\Leftrightarrow \log_5 [(x + 6)(x + 2)] = 1
$$

$$
\Leftrightarrow x^2 + 8x + 12 = 5
$$

$$
\Leftrightarrow x^2 + 8x + 7 = 0.
$$

Giải phương trình bậc hai này ta được hai nghiệm $x = -1, x = -7$. Chỉ có nghiệm $x = -1$ thoả mãn điều kiện.
Vậy nghiệm của phương trình đã cho là $x = -1$.
Ví dụ 2. (Giải bất phương trình mũ, lôgarit) các bất phương trình sau:
$$
\text{a) } 3^{x^2-x} \le 9 \cdot \left(\frac{1}{3}\right)^x;
$$

$$
\text{b) } \log_{0,5} (x - 3) + \log_{0,5} (x - 2) \ge -1.
$$

## Giải

$$
\text{a) } 3^{x^2-x} \le 9 \cdot \left(\frac{1}{3}\right)^x.
$$

Bất phương trình đã cho có thể viết ở dạng: $3^{x^2-x} \le 3^{2-x}$.
Vì cơ số $3 > 1$ nên bất phương trình trở thành $x^2 - x \le 2 - x$, hay $x^2 \le 2$.
Giải bất phương trình này, ta được $-\sqrt{2} \le x \le \sqrt{2}$.
Vậy tập nghiệm của bất phương trình đã cho là $[-\sqrt{2}; \sqrt{2}]$.
$$
\text{b) } \log_{0,5} (x - 3) + \log_{0,5} (x - 2) \ge -1.
$$

Điều kiện: $x > 3$.
Khi đó, bất phương trình đã cho tương đương với
$$
\log_{0,5} [(x - 3)(x - 2)] \ge \log_{0,5} 2.
$$

---
*17*

Vì cơ số $0,5 < 1$ nên bất phương trình trở thành $(x - 3)(x - 2) \le 2$, hay $x^2 - 5x + 4 \le 0$.
Giải bất phương trình bậc hai này, ta được $1 \le x \le 4$. Kết hợp với điều kiện, ta được $3 < x \le 4$.
Vậy tập nghiệm của bất phương trình đã cho là (3; 4].
**Ví dụ 3.** (Vận dụng thực tiễn) Dân số thế giới năm 2020 là khoảng 7,79 tỉ người và tăng với tốc độ khoảng 1,05% mỗi năm (theo danso.org). Giả sử tốc độ tăng này không đổi. Khi đó mô hình $P(t) = 7,79 \cdot (1,0105)^{t-2020}$ có thể dùng để ước tính dân số thế giới (theo đơn vị tỉ người) vào năm $t$.
a) Theo mô hình này, khi nào dân số thế giới đạt 8,5 tỉ người?
b) Theo mô hình này, khi nào dân số thế giới đạt 10 tỉ người?
**Giải**
a) Dân số thế giới đạt 8,5 tỉ người khi $t$ thoả mãn phương trình:
$$
\begin{aligned} 7,79 \cdot (1,0105)^{t-2020} &= 8,5 \\ \Leftrightarrow 1,0105^{t-2020} &= \frac{8,5}{7,79} \\ \Leftrightarrow t - 2020 &= \log_{1,0105} \frac{8,5}{7,79} \\ \Leftrightarrow t &= 2020 + \log_{1,0105} \frac{8,5}{7,79} \approx 2028,35. \end{aligned}
$$

Vậy theo mô hình đã cho thì đến năm 2029 dân số thế giới đạt 8,5 tỉ người.
b) Dân số thế giới là 10 tỉ người khi $t$ thoả mãn phương trình:
$$
\begin{aligned} 7,79 \cdot (1,0105)^{t-2020} &= 10 \\ \Leftrightarrow (1,0105)^{t-2020} &= \frac{10}{7,79} \\ \Leftrightarrow t - 2020 &= \log_{1,0105} \frac{10}{7,79} \\ \Leftrightarrow t &= 2020 + \log_{1,0105} \frac{10}{7,79} \approx 2043,91. \end{aligned}
$$

Vậy theo mô hình đã cho thì đến năm 2044 dân số thế giới đạt 10 tỉ người.
---
*18*

## C – Vấn đề

6.31. Giải các phương trình mũ sau:
a) $4^{2x-1} = 8^{x+3}$;

c) $(e^4)^x \cdot e^{x^2} = e^{12}$;

b) $9^{2x} \cdot 27^{x^2} = \frac{1}{3}$;

d) $5^{2x-1} = 20$.

6.32. Giải các phương trình lôgarit sau:
a) $\log_3(4x - 1) = 2$;

c) $\log_x 81 = 2$;

b) $\log_2(x^2 - 1) = \log_2(3x + 3)$;

d) $\log_2 8^x = -3$.

6.33. Giải các bất phương trình mũ sau:
a) $2^{2x-3} > \frac{1}{4}$;

c) $25^x \le 5^{4x-3}$;

b) $\left(\frac{1}{2}\right)^{x^2} \ge \left(\frac{1}{2}\right)^{5x-6}$;

d) $9^x - 3^x - 6 \le 0$.

6.34. Giải các bất phương trình lôgarit sau:
a) $\log_3(2x + 1) \ge 2$;

c) $\log_{\frac{1}{2}}(x + 1) \le \log_{\frac{1}{2}}(4x - 5)$;

b) $\log_2(3x - 1) < \log_2(9 - 2x)$;

d) $\log_2(2x - 1) \le \log_4(x + 1)^2$.

6.35. Tìm tập xác định của các hàm số sau:
a) $y = \frac{1}{3^x - 9}$;

c) $y = \log \frac{1}{5-x}$;

b) $y = \ln(4 - x^2)$;

d) $y = \frac{2}{\log_4(x - 1)}$.

6.36. Áp suất khí quyển $p$ lên một vật giảm khi độ cao tăng dẫn. Giả sử áp suất này (tính bằng milimét thuỷ ngân) được biểu diễn theo độ cao $h$ (tính bằng kilômét) so với mực nước biển bằng công thức $p(h) = 760 \cdot e^{-0,145h}$.
a) Một máy bay đang chịu áp suất khí quyển 320 mmHg. Tìm độ cao của máy bay đó.
b) Một người đứng trên đỉnh của một ngọn núi và chịu áp suất khí quyển 667 mmHg. Tìm chiều cao của ngọn núi này.
6.37. Giả sử giá trị còn lại $V$ (triệu đồng) của một chiếc ô tô nào đó sau $t$ năm được cho bằng công thức $V(t) = 730 \cdot (0,82)^t$.
---
*19*

- a) Theo mô hình này, khi nào chiếc xe có giá trị 500 triệu đồng?
- b) Theo mô hình này, khi nào chiếc xe có giá trị 200 triệu đồng? (Kết quả của câu a và câu b được tính tròn năm).
- 6.38. Giả sử tổng chi phí hoạt động (đơn vị tỉ đồng) trong một năm của một công ty được tính bằng công thức $C(t) = 90 - 50e^{-t}$, trong đó $t$ là thời gian tính bằng năm kể từ khi công ty được thành lập. Tính chi phí hoạt động của công ty đó vào năm thứ 10 sau khi thành lập (làm tròn kết quả đến chữ số thập phân thứ ba).
- 6.39. Nhắc lại rằng độ pH của một dung dịch được tính bằng công thức $\text{pH} = -\log[\text{H}^+]$, ở đó $[\text{H}^+]$ là nồng độ ion hydrogen của dung dịch tính bằng mol/lít. Biết rằng máu của người bình thường có độ pH từ 7,30 đến 7,45. Hỏi nồng độ ion hydrogen trong máu người bình thường nhận giá trị trong đoạn nào?
- 6.40. Nhắc lại rằng mức cường độ âm (đo bằng dB) được tính bởi công thức $L = 10 \log \frac{I}{I_0}$, trong đó $I$ là cường độ âm tính theo $\text{W/m}^2$ và $I_0 = 10^{-12} \text{ W/m}^2$.
- a) Tính cường độ âm của âm thanh tàu điện ngầm có mức cường độ âm là 100 dB.
- b) Âm thanh trên một tuyến đường giao thông có mức cường độ âm thay đổi từ 70 dB đến 85 dB. Hỏi cường độ âm thay đổi trong đoạn nào?
## BÀI TẬP CUỐI CHƯƠNG VI

## A - Trắc nghiệm

- 6.41. Cho $a$ là số dương. Rút gọn biểu thức $A = \frac{\sqrt{a} \cdot \sqrt[3]{a^2}}{\sqrt[6]{a}}$, ta được kết quả là
- A. $a$.
- B. $a^2$.
- C. $a^{\frac{1}{3}}$.
- D. $a^{\frac{1}{2}}$.
- 6.42. Cho $a$ là số dương khác 1. Giá trị của $\log_a a^2$ là
- A. $\frac{2}{3}$.
- B. $\frac{3}{2}$.
- C. $-\frac{2}{3}$.
- D. $-\frac{3}{2}$.
- 6.43. Giá trị của biểu thức $4^{\log_{\sqrt{2}} 3}$ là
- A. $\frac{1}{3}$.
- B. 3.
- C. 81.
- D. 9.
---
*20*

- 6.44. Trong các hàm số sau, hàm số nào đồng biến?
- A. $y = \left(\frac{\sqrt{3}}{2}\right)^x$.
- B. $y = \left(\frac{e}{3}\right)^x$.
- C. $y = \left(\frac{\pi}{2}\right)^x$.
- D. $y = \left(\frac{3}{\pi}\right)^x$.
- 6.45. Trong các hàm số sau, hàm số nào nghịch biến?
- A. $y = \log_{\sqrt{2}} x$.
- B. $y = \log x$.
- C. $y = \ln x$.
- D. $y = \log_{\frac{e}{3}} x$.
- 6.46. Với giá trị nào của $x$ thì đồ thị hàm số $y = \left(\frac{2}{3}\right)^x$ nằm phía trên đường thẳng $y = 1$?
- A. $x > 0$.
- B. $x < 0$.
- C. $x > 1$.
- D. $x < 1$.
- 6.47. Với giá trị nào của $x$ thì đồ thị hàm số $y = \log_{0,5} x$ nằm phía trên trục hoành?
- A. $x > 0,5$.
- B. $x < 0,5$.
- C. $x > 1$.
- D. $x < 1$.
- 6.48. Tập nghiệm của phương trình $8^{2x-1} = \left(\frac{1}{4}\right)^x$ là
- A. $\left\{\frac{3}{8}\right\}$.
- B. $\left\{\frac{2}{5}\right\}$.
- C. $\left\{\frac{3}{4}\right\}$.
- D. $\left\{\frac{2}{3}\right\}$.
- 6.49. Tập nghiệm của phương trình $\log_2[x(x-1)] = 1$ là
- A. $\{-1\}$.
- B. $\{-2\}$.
- C. $\{-1; 2\}$.
- D. $\left\{\frac{-1-\sqrt{5}}{2}; \frac{-1+\sqrt{5}}{2}\right\}$.
- 6.50. Nghiệm của bất phương trình $\left(\frac{1}{2}\right)^x \ge \left(\frac{1}{4}\right)^2$ là
- A. $x \ge 2$.
- B. $x \le 2$.
- C. $x \ge 4$.
- D. $x \le 4$.
- 6.51. Nghiệm của bất phương trình $\log_2(x+1) > 1$ là
- A. $x > 4$.
- B. $-1 < x < 4$.
- C. $x > -\frac{1}{2}$.
- D. $x > \frac{e}{2} - 1$.
- 6.52. Hàm số $y = \ln(x^2 - 2mx + 1)$ có tập xác định là $\mathbb{R}$ khi
- A. $m = 1$.
- B. $m > 1$ hoặc $m < -1$.
- C. $m < 1$.
- D. $-1 < m < 1$.
---
*21*

## B – Tự luận

6.53. Tính giá trị của biểu thức:
$$
A = 2\log_{4} 8 - 3\log_{1} 16 + 4^{\frac{\log_{2} 3}{8}}
$$

6.54.
$$
\text{a) } 32^{\frac{x+5}{x-7}} = 0,25 \cdot 128^{\frac{x+17}{x-3}}
$$

$$
\text{b) } \log_{2} x + \log_{2} (x - 1) = 1.
$$

6.55.
$$
\text{a) } \left(\frac{1}{2}\right)^{3x-1} \geq 4 \cdot 2^x;
$$

$$
\text{b) } 2\log(x - 1) > \log(3 - x) + 1.
$$

6.56. a) Vẽ đồ thị của hai hàm số $y = e^x$ và $y = \ln x$ trên cùng một hệ trục toạ độ.
b) Chứng minh rằng hai đồ thị trên đối xứng nhau qua đường thẳng $y = x$, tức là nếu điểm $M$ nằm trên một đồ thị thì điểm $M'$ đối xứng với $M$ qua đường thẳng $y = x$ sẽ nằm trên đồ thị còn lại.
6.57. Cho hàm số $f(x) = \log_3 (2x + 1) - 2$.
a) Tìm tập xác định của hàm số.
b) Tính $f(40)$. Xác định điểm tương ứng trên đồ thị hàm số.
c) Tìm $x$ sao cho $f(x) = 3$. Xác định điểm tương ứng trên đồ thị hàm số.
d) Tìm giao điểm của đồ thị với trục hoành.
6.58. Nếu tỉ lệ lạm phát trung bình hằng năm là 4% thì chi phí $C$ cho việc mua một loại hàng hoá hoặc sử dụng một dịch vụ nào đó sẽ được mô hình hoá bằng công thức:
$$
C(t) = P(1 + 0,04)^t,
$$

trong đó $t$ là thời gian (tính bằng năm) kể từ thời điểm hiện tại và $P$ là chi phí hiện tại cho hàng hoá hoặc dịch vụ đó.
Giả sử hiện tại chi phí cho mỗi lần thay dầu ô tô là 800 nghìn đồng. Hãy ước tính chi phí cho mỗi lần thay dầu ô tô sau 5 năm nữa (kết quả tính theo đơn vị nghìn đồng và làm tròn đến hàng đơn vị).
---
*22*

