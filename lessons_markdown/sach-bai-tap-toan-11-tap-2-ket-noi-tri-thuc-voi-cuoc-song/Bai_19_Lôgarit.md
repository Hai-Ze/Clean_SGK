# Bai 19 Lôgarit

================================================================================

6.6. Cho $a$ và $b$ là hai số dương, $a \neq b$. Rút gọn biểu thức sau:
$$
A = \left[ \frac{a-b}{\frac{3}{a^4} + \frac{1}{a^2}b^4} - \frac{\frac{1}{a^2} - \frac{1}{b^2}}{\frac{1}{a^4} + \frac{1}{b^4}} \right] : \left( a^{\frac{1}{4}} - b^{\frac{1}{4}} \right).
$$

6.7. Giả sử một lọ nuôi cấy có 100 con vi�u lúc ban đâu và số lượng vi�u tăngup sau mỗi 2 giờ. Khi đó số vijui N sau t (giờ) sẽ là $N = 100 \cdot 2^{\frac{t}{2}}$ (con). Hỏi sau $3\frac{1}{2}$ giờ sẽ có bao nhiêu con vijui?
6.8. Chu kì dao động (tính bằng giây) của một con lắc có chiều dài $L$ (tính bằng mét) được cho bởi $T = 2\pi\sqrt{\frac{L}{9,8}}$. Nếu một con lắc có chiều dài 19,6 m, hãy tính chu kì $T$ của con lắc này (làm tròn kết quả đến chữ số thập phân thứ nhất).
6.9. Định luật thứ ba của Kepler nói rằng bình phương của chu kì quỹ đạo $p$ (tính bằng năm Trái Đất) của một hành tinh chuyển động xung quanh Miếng Trời (theo quỹ đạo là một đường elip với Miếng Trời nằm ở một tiêu điểm) bằng lập phương của bán trục lớn $d$ (tính bằng đơn vị thiên văn AU).
a) Tính $p$ theo $d$.
b) Nếu Sao Thổ có chu kì quỹ đạo là 29,46 năm Trái Đất, hãy tính bán trục lớn quỹ đạo của Sao Thổ đến Miếng Trời (kết quả tính theo đơn vị thiên văn và làm tròn đến hàng phần trăm).
6.10. Khoảng cách từ một hành tinh đến Miếng Trời có thể xấp xỉ bằng một hàm số của độ dài năm của hành tinh đó. Công thức của hàm số đó là $d = \sqrt[3]{6t^2}$, trong đó $d$ là khoảng cách từ hành tinh đó đến Miếng Trời (tính bằng triệu dặm) và $t$ là độ dài năm của hành tinh đó (tính bằng số ngày Trái Đất).
(Theo Algebra 2, NXB MacGraw-Hill, 2008).
a) Nếu độ dài của một năm trên Sao Hoả là 687 ngày Trái Đất thì khoảng cách từ Sao Hoả đến Miếng Trời là bao nhiêu?
b) Tính khoảng cách từ Trái Đất đến Miếng Trời (coi một năm trên Trái Đất có 365 ngày).
(Kết quả của câu a và câu b tính theo đơn vị triệu dặm và làm tròn đến chữ số thập phân thứ hai).
---
*7*

## # LÔGARIT

## A – Kiến thức cần nhớ

- 1. Cho $a$ là một số thực dương khác 1 và $M$ là một số thực dương. Số thực $\alpha$ để $a^{\alpha} = M$ được gọi là lôgarit cơ số $a$ của $M$ và kí hiệu là $\log_a M$.
$$
\alpha = \log_a M \Leftrightarrow a^{\alpha} = M.
$$

Chú ý. Không có lôgarit của số âm và số 0. Cơ số của lôgarit phải dương và khác 1.
- 2. Tính chất của lôgarit
- Với $0 < a \neq 1$, $M > 0$ và $\alpha$ là số thực tuỳ ý, ta có:
$$
\log_a 1 = 0; \log_a a = 1; a^{\log_a M} = M; \log_a a^{\alpha} = \alpha.
$$

- Giả sử $a$ là số thực dương khác 1, $M$ và $N$ là các số thực dương, $\alpha$ là số thực tuỳ ý. Khi đó:
$$
\log_a (MN) = \log_a M + \log_a N;
$$

$$
\log_a \left( \frac{M}{N} \right) = \log_a M - \log_a N;
$$

$$
\log_a M^{\alpha} = \alpha \log_a M.
$$

- Với các cơ số lôgarit $a$ và $b$ bất kì ($0 < a \neq 1, 0 < b \neq 1$) và $M$ là số thực dương tuỳ ý, ta luôn có:
$$
\log_a M = \frac{\log_b M}{\log_b a}.
$$

- 3. Lôgarit cơ số 10 của một số dương $M$ gọi là lôgarit thập phân của $M$, kí hiệu là $\log M$ hoặc $\lg M$.
Lôgarit cơ số $e$ của một số dương $M$ gọi là lôgarit tự nhiên của $M$, kí hiệu là $\ln M$.
## B – Ví dụ

Ví dụ 1. (Rút gọn biểu thức) Cho $a$ là một số thực dương. Rút gọn biểu thức sau:
$$
A = \log_{\frac{1}{3}} a - \log_{\sqrt{3}} a^2 + \log_{9} \frac{1}{a}.
$$

---
*8*

## Giải

Áp dụng công thức đổi cơ số, ta đưa các biểu thức lôgarit về lôgarit cơ số 3 như sau:
$$
\log_{\frac{1}{3}} a = \frac{\log_3 a}{\log_3 \frac{1}{3}} = \frac{\log_3 a}{\log_3 3^{-1}} = \frac{\log_3 a}{-1} = -\log_3 a;
$$

$$
\log_{\sqrt{3}} a^2 = 2\log_{\sqrt{3}} a = 2 \cdot \frac{\log_3 a}{\log_3 \sqrt{3}} = 2 \cdot \frac{\log_3 a}{\log_3 3^{\frac{1}{2}}} = 2 \cdot \frac{\log_3 a}{\frac{1}{2}} = 4\log_3 a;
$$

$$
\log_9 \frac{1}{a} = \frac{\log_3 \frac{1}{a}}{\log_3 9} = \frac{\log_3 \frac{1}{a}}{\log_3 3^2} = -\frac{\log_3 a}{2}.
$$

Thay các kết quả trên vào biểu thức A, ta được:
$$
A = -\log_3 a - 4\log_3 a - \frac{\log_3 a}{2} = -\frac{11}{2}\log_3 a.
$$

$$
\text{Vậy } A = -\frac{11}{2}\log_3 a.
$$

Ví dụ 2. (Tính toán biểu thức số) Tính $\log_{25} 32$ theo $a = \log_2 5$.
## Giải

Ta thực hiện biến đổi như sau:
$$
\log_{25} 32 = \log_{25} 2^5 = 5 \cdot \log_{25} 2 = 5 \cdot \frac{\log_5 2}{\log_5 25} = 5 \cdot \frac{\log_5 2}{2} = \frac{5}{2}\log_5 2.
$$

$$
\text{Mặt khác ta lại có: } \log_5 2 = \frac{1}{\log_2 5} \text{, do đó } \log_{25} 32 = \frac{5}{2} \cdot \frac{1}{\log_2 5} = \frac{5}{2a}.
$$

$$
\text{Vậy } \log_{25} 32 = \frac{5}{2a}.
$$

Ví dụ 3. (Vận dụng thực tiễn) Trong Hoá học, độ pH của một dung dịch được tính theo công thức $\text{pH} = -\log[H^+]$, trong đó $[H^+]$ là nồng độ ion hydrogen tính bằng mol/lít. Nếu $\text{pH} < 7$ thì dung dịch có tính acid, nếu $\text{pH} > 7$ thì dung dịch có tính base và nếu $\text{pH} = 7$ thì dung dịch là trung tính.
- a) Tính độ pH của dung dịch có nồng độ ion hydrogen bằng 0,001 mol/l.
- b) Xác định nồng độ ion hydrogen của một dung dịch có độ pH bằng 8.
- c) Khi pH tăng 1 đơn vị thì nồng độ ion hydrogen của dung dịch thay đổi thế nào?
---
*9*

