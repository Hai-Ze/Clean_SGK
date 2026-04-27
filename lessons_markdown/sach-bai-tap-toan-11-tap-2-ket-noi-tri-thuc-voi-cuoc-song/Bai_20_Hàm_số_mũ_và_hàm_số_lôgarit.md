# Bai 20 Hàm số mũ và hàm số lôgarit

================================================================================

## Giải

- a) Thay $[H^+] = 0,001$ vào công thức, ta được $pH = -\log[H^+] = -\log 0,001 = 3$. Vậy độ pH của dung dịch bằng 3.
- b) Thay $pH = 8$ vào công thức, ta được $8 = -\log[H^+]$, do đó $[H^+] = 10^{-8} \text{ mol/l}$. Vậy nồng độ ion hydrogen trong dung dịch đó là $[H^+] = 10^{-8}$.
- c) Thay vào công thức ta thấy khi $pH$ tăng 1 đơn vị thì nồng độ ion hydrogen giảm đi 10 lần.
## C – Vấn đề

6.11. Tính:
a) $\log_2 \frac{1}{64}$;

b) $\log 1000$;

c) $\log_5 1250 - \log_5 10$;

d) $4^{\log_2 3}$.

6.12. Chứng minh rằng:
a) $\log_a (x + \sqrt{x^2 - 1}) + \log_a (x - \sqrt{x^2 - 1}) = 0$;

b) $\ln(1 + e^{2x}) = 2x + \ln(1 + e^{-2x})$.

6.13. Biết $\log_2 3 \approx 1,585$. Hãy tính:
a) $\log_2 48$;

b) $\log_4 27$.

6.14. Đặt $a = \log_3 5$, $b = \log_4 5$. Hãy biểu diễn $\log_{15} 10$ theo $a$ và $b$.
6.15. Tìm $\log_{49} 32$, biết $\log_2 14 = a$.
6.16. So sánh các số sau:
a) $\log_3 4$ và $\log_4 \frac{1}{3}$;

b) $2^{\log_6 3}$ và $3^{\log_6 \frac{1}{2}}$.

6.17. Biết rằng số chữ số của một số nguyên dương $N$ viết trong hệ thập phân được cho bởi công thức $[\log N] + 1$, ở đó $[\log N]$ là phần nguyên của số thực dương $\log N$. Tìm số các chữ số của $2^{2023}$ khi viết trong hệ thập phân.
6.18. Khi gửi tiếtniêm $P$ (đồng) theo thể thức trả lãi kép định kì với lãi suất mỗi kì là $r$ ($r$ cho dưới dạng số thập phân) thì số tiền $A$ (cả vốn lấn lãi) nhận được sau $t$ kì gửi là $A = P(1 + r)^t$ (đồng). Tính thời gian gửi tiếtniêm cần thiết để số tiền ban đâu tăng cấp đối.
---
*10*

- 6.19. Một người gửi tiết ki 100 triệu đồng vào ngân hàng theo thể thức lãi kép kì hạn 6 tháng với lãi suất 8% một năm. Giả sử lãi suất không thay đổi. Hỏi sau bao lâu người đó nhận được ít nhất 120 triệu đồng?
- 6.20. Nồng độ cồn trong máu (BAC) là chỉ số dùng để đo lượng cồn trong máu của một người. Chẳng hạn, BAC 0,02% hay 0,2 mg/ml, nghĩa là có 0,02 g cồn trong 100 ml máu. Nếu một người với BAC bằng 0,02% có nguy cơ bị tai nạn ô tô cao cấp 1,4 lần so với một người không uống rược, thì nguy cơ tương đối của tai nạn với BAC 0,02% là 1,4. Nghiên cứu y tế gần đây cho thấy rằng nguy cơ tương đối của việc gặp tai nạn khi đang lái ô tô có thể được mô hình hoá bằng một phương trình có dạng
$$
R = e^{kx},
$$

trong đó $x$ (%) là nồng độ cồn trong máu và $k$ là một hằng số.
a) Nghiên cứu chỉ ra rằng nguy cơ tương đối của một người bị tai nạn với BAC bằng 0,02% là 1,4. Tìm hằng số $k$ trong phương trình.
b) Nguy cơ tương đối là bao nhiêu nếu nồng độ cồn trong máu là 0,17%?
c) Tìm BAC tương ứng với nguy cơ tương đối là 100.
d) Giả sử nếu một người có nguy cơ tương đối từ 5 trở lên sẽ không được phép lái xe, thì một người có nồng độ cồn trong máu từ bao nhiêu trở lên sẽ không được phép lái xe?
## BÀI 20

## HÀM SỐ MỮ VÀ HÀM SỐ LÔGARIT

## A – Kiến thức cần nhớ

- 1. Cho $a$ là số thực dương khác 1.
Hàm số $y = a^x$ được gọi là hàm số mũ cơ số $a$.
- 2. Hàm số mũ $y = a^x$:
- Có tập xác định là $\mathbb{R}$ và tập giá trị là $(0; +\infty)$;
- Đồng biến trên $\mathbb{R}$ khi $a > 1$ và nghịch biến trên $\mathbb{R}$ khi $0 < a < 1$;
- Liên tục trên $\mathbb{R}$;
- Có đồ thị đi qua các điểm $(0; 1)$, $(1; a)$ và luôn nằm phía trên trục hoành.
---
*11*

- 3. Cho $a$ là số thực dương khác 1.
Hàm số $y = \log_a x$ được gọi là hàm số lôgarit cơ số $a$.
- 4. Hàm số lôgarit $y = \log_a x$:
- Có tập xác định là $(0; +\infty)$ và tập giá trị là $\mathbb{R}$;
- Đồng biến trên $(0; +\infty)$ khi $a > 1$ và nghịch biến trên $(0; +\infty)$ khi $0 < a < 1$;
- Liên tục trên $(0; +\infty)$;
- Có đồ thị đi qua các điểm $(1; 0)$, $(a; 1)$ và luôn nằm bên phải trục tung.
## B - Ví dụ

Ví dụ 1. (Vẽ đồ thị hàm số mũ) Vẽ đồ thị của hàm số mũ $y = (\sqrt{2})^x$.
Giải
Lập bảng giá trị của hàm số tại một số điểm như sau:
<table><tr><td>$x$</td><td>$-4$</td><td>$-2$</td><td>$0$</td><td>$2$</td><td>$4$</td></tr><tr><td>$y = (\sqrt{2})^x$</td><td>$\frac{1}{4}$</td><td>$\frac{1}{2}$</td><td>$1$</td><td>$2$</td><td>$4$</td></tr></table>
Từ đó, ta vẽ được đồ thị của hàm số $y = (\sqrt{2})^x$ như hình sau:
Ví dụ 2. (Vẽ đồ thị hàm số lôgarit) Vẽ đồ thị của hàm số lôgarit $y = \log_{\sqrt{2}} x$.
Giải
Lập bảng giá trị của hàm số tại một số điểm như sau:
---
*12*

<table><tr><td>x</td><td>1/4</td><td>1/2</td><td>1</td><td>2</td><td>4</td></tr><tr><td>y = log<sub>√2</sub> x</td><td>-4</td><td>-2</td><td>0</td><td>2</td><td>4</td></tr></table>
Từ đó, ta thể hiện đồ thị của hàm số $y = \log_{\sqrt{2}} x$ như hình dưới đây.
**Ví dụ 3.** (Vận dụng thực tiễn) Trong Vật lí, sự phân rã của các chất phóng xạ được biểu diễn bằng công thức:
$$
m(t) = m_0 \left(\frac{1}{2}\right)^{\frac{t}{T}},
$$

trong đó $m_0$ là khối lượng của chất phóng xạ tại thời điểm ban đâu $t = 0$, $m(t)$ là khối lượng của chất phóng xạ tại thời điểm $t$, $T$ là chu kì bán rã (là thời gian để một half số nguyên tử của chất phóng xạ bị biến thành chất khác). Biết rằng đồng vị plutonium-234 có chu kì bán rã khoảng 9 giờ. Từ khối lượng plutonium-234 ban đâu là 100 g, hãy tính khối lượng plutonium-234 còn lại sau:
- a) 9 giờ;
- b) 1 ngày.
(Kết quả tính theo gam và làm tròn đến chữ số thập phân thứ hai).
**Giải**
a) Thay $t = 9$, $T = 9$, $m_0 = 100$ vào công thức, ta được:
$$
m(t) = m_0 \left(\frac{1}{2}\right)^{\frac{t}{T}} = 100 \cdot \left(\frac{1}{2}\right)^{\frac{9}{9}} = 100 \cdot \frac{1}{2} = 50 \text{ (g).}
$$

---
*13*

b) Do 1 ngày = 24 giờ nên thay $t = 24, T = 9, m_0 = 100$ vào công thức, ta được:
$$
m(t) = m_0 \left(\frac{1}{2}\right)^{\frac{t}{T}} = 100 \cdot \left(\frac{1}{2}\right)^{\frac{24}{9}} \approx 15,75 (\text{g}).
$$

## C - Biosap

6.21. Vẽ đồ thị của các hàm số mũ sau:
a) $y = (\sqrt{3})^x$;

b) $y = \left(\frac{1}{4}\right)^x$.

6.22. Vẽ đồ thị của các hàm số lôgarit sau:
a) $\log_{\sqrt{3}} x$;

b) $y = \log_{\frac{2}{3}} x$.

6.23. Cho hàm số mũ $f(x) = a^x$ ($a > 0$). Chứng minh rằng:
a) $\frac{f(x + 1)}{f(x)} = a$;

b) $f(-x) = \frac{1}{f(x)}$;

c) $f(x_1 + x_2) = f(x_1) \cdot f(x_2)$.

6.24. Tìm tập xác định của các hàm số sau:
a) $y = \log_3 (x + 1)$;

b) $y = \log_{\frac{1}{2}} |x - 1|$.

6.25. Cho hàm số lôgarit $f(x) = \log_a x$ ($0 < a \neq 1$). Chứng minh rằng:
a) $f(\frac{1}{x}) = -f(x)$;

b) $f(x^{\alpha}) = \alpha f(x)$.

6.26. Ta định nghĩa các hàm sin hyperbolic và hàm côsin hyperbolic như sau:
$$
\sinh x = \frac{1}{2}(e^x - e^{-x}); \quad \cosh x = \frac{1}{2}(e^x + e^{-x}).
$$

Chứng minh rằng:
a) $\sinh x$ là hàm số lẻ;

b) $\cosh x$ là hàm số chData;

c) $(\cosh x)^2 - (\sinh x)^2 = 1$ với mọi $x$.

---
*14*

