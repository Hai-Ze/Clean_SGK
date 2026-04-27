# Bai 21 Phương trình, bất phương trình mũ và lôgarit

================================================================================

## Ví dụ 2. Vẽ đồ thị của hàm số $y = \log_{\frac{1}{2}} x$.

Giải
Lập bảng giá trị của hàm số tại một số điểm như sau:
<table><tr><td>$x$</td><td>$\left(\frac{1}{2}\right)^{-3} = 8$</td><td>$\left(\frac{1}{2}\right)^{-2} = 4$</td><td>$\left(\frac{1}{2}\right)^{-1} = 2$</td><td>1</td><td>$\frac{1}{2}$</td><td>$\left(\frac{1}{2}\right)^2 = \frac{1}{4}$</td><td>$\left(\frac{1}{2}\right)^3 = \frac{1}{8}$</td></tr><tr><td>$y = \log_{\frac{1}{2}} x$</td><td>-3</td><td>-2</td><td>-1</td><td>0</td><td>1</td><td>2</td><td>3</td></tr></table>
Từ đó, ta vẽ được đồ thị của hàm số $y = \log_{\frac{1}{2}} x$ như Hình 6.4.
> *Hình 6.4*

## Vận dụng. Giải bài toán trong tình huống mở đâu (kết quả tính theo đơn vị triệu người và làm tròn đến chữ số thập phân thứ hai).

## BÀI TẬP

- 6.15. Vẽ đồ thị của các hàm số sau: a) $y = 3^x$; b) $y = \left(\frac{1}{3}\right)^x$.
- 6.16. Vẽ đồ thị của các hàm số sau: a) $y = \log x$; b) $y = \log_{\frac{1}{3}} x$.
- 6.17. Tìm tập xác định của các hàm số sau: a) $y = \log|x + 3|$; b) $y = \ln(4 - x^2)$.
- 6.18. Giả sử một chất phóng xạ bị phân rã theo cách sao cho khối lượng $m(t)$ của chất còn lại (tính bằng kilôgam) sau $t$ ngày được cho bởi hàm số $m(t) = 13e^{-0,015t}$.
- a) Tìm khối lượng của chất đó tại thời điểm $t = 0$.
- b) Sau 45 ngày khối lượng chất đó còn lại là bao nhiêu?
- 6.19. Trong một nghiên cứu, một nhóm học sinh được cho xem cùng một danh sách các loài động vật và được kiểm tra lại xem họ còn nhớ bao nhiêu phần trăm danh sách đó sau mỗi tháng. Giả sử sau $t$ tháng, khả năng nhớ trung bình của nhóm học sinh đó được tính theo công thức $M(t) = 75 - 20\ln(t + 1)$, $0 \le t \le 12$ (đơn vị: %). Hãy tính khả năng nhớ trung bình của nhóm học sinh đó sau 6 tháng.
---
*19*

Bài 21
PHƯƠNG TRÌNH, BẤT PHƯƠNG TRÌNH MỮ VÀ LÔGARIT
## THUẬT NGỮ

- Phương trình mũ
- Phương trình lôgarit
- Bất phương trình mũ
- Bất phương trình lôgarit
## KIẾN THỨC, KĨ NĂNG

- Giải phương trình, bất phương trình mũ và lôgarit ở dạng đơn giản.
- Giải quyết một số vấn đề liên môn hoặc có liên quan đến thực tiễn gắn với phương trình, bất phương trình mũ và lôgarit.
Giả sử giá trị còn lại (tính theo triệu đồng) của một chiếc xe ô tô sau $t$ năm sử dụng được mô hình hoá bằng công thức:
$$
V(t) = 780 \cdot (0,905)^t.
$$

Hỏi nếu theo mô hình này, sau bao nhiêu năm sử dụng thì giá trị của chiếc xe đó còn lại không quá 300 triệu đồng? (Làm tròn kết quả đến hàng đơn vị).
## 1. PHƯƠNG TRÌNH MỮ

H01. NHận biết nghiệm của phương trình mũ
Xét phương trình: $2^{x+1} = \frac{1}{4}$.
- a) Khi viết $\frac{1}{4}$ thành luỹ thua của 2 thì phương trình trên trở thành phương trình nào?
- b) So sánh số mũ của 2 ở hai vế của phương trình nhận được ở câu $a$ để tìm $x$.
Phương trình mũ cơ bản có dạng $a^x = b$ (với $0 < a \neq 1$).
- Nếu $b > 0$ thì phương trình có nghiệm duy nhất $x = \log_a b$.
- Nếu $b \le 0$ thì phương trình vô nghiệm.
Minh hoạ bằng đồ thị:
> *Hình 6.5*

Chú ý. Phương pháp giải phương trình mũ bằng cách đưa về cùng cơ số:
$$
\text{Nếu } 0 < a \neq 1 \text{ thì } a^u = a^v \Leftrightarrow u = v.
$$

---
*20*

Ví dụ 1.: $3^{x+1} = \frac{1}{3^{1-2x}}$.
Giải
Đưa về phải về cơ số 3, ta có $\frac{1}{3^{1-2x}} = 3^{2x-1}$.
Từ đó phương trình trở thành $3^{x+1} = 3^{2x-1} \Leftrightarrow x+1 = 2x-1 \Leftrightarrow x = 2$.
Vậy phương trình đã cho có nghiệm duy nhất $x = 2$.
Ví dụ 2. : $10^{x-1} = 2\,022$.
Giải
Lấy lôgarit thập phân hai về của phương trình ta được $x-1 = \log 2\,022$ hay $x = 1 + \log 2\,022$.
Vậy phương trình đã cho có nghiệm duy nhất $x = 1 + \log 2\,022$.
Lernn tpt 1.
a) $2^{3x-1} = \frac{1}{2^{x+1}}$;

b) $2e^{2x} = 5$.

## 2. PHƯƠNG TRÌNH LÔGARIT

H02. NHận biết nghiệm của phương trình lôgarit
Xét phương trình: $2\log_2 x = -3$.
a) Từ phương trình trên, hãy tính $\log_2 x$.
b) Từ kết quả ở câu a và sử dụng định nghĩa lôgarit, hãy tìm x.
Phương trình lôgarit cơ bản có dạng $\log_a x = b$ ($0 < a \neq 1$).
Phương trình lôgarit cơ bản $\log_a x = b$ có nghiệm duy nhất $x = a^b$.
Minh hoạ bằng đồ thị:
> *Hình 6.6*

Chú ý. Phương pháp giải phương trình lôgarit bằng cách đưa về cùng cơ số:
Nếu $u, v > 0$ và $0 < a \neq 1$ thì $\log_a u = \log_a v \Leftrightarrow u = v$.
---
*21*

## Ví dụ 3.: $4 + 3\log(2x) = 16$.

Giải
Điều kiện: $2x > 0$ hay $x > 0$.
Phương trình trở thành $\log(2x) = 4$. Từ đó $2x = 10^4$ hay $x = 5\,000$ (thoả mãn điều kiện).
Vậy phương trình đã cho có nghiệm là $x = 5\,000$.
## Ví dụ 4.: $\log_3(x + 1) = \log_3(x^2 - 1)$.

Giải
Điều kiện: $x + 1 > 0$ và $x^2 - 1 > 0$, tức là $x > 1$.
Phương trình trở thành $x + 1 = x^2 - 1$ hay $x^2 - x - 2 = 0$.
Từ đó tìm được $x = -1$ và $x = 2$, nhưng chỉ có nghiệm $x = 2$ thoả mãn điều kiện.
Vậy phương trình đã cho có nghiệm duy nhất $x = 2$.
## Luyên tập 2.

a) $4 - \log(3 - x) = 3$;

b) $\log_2(x + 2) + \log_2(x - 1) = 1$.

## 3. BẤT PHƯƠNG TRÌNH MỮ

## HĐ3. nhận biết nghiệm của bất phương trình mũ

Cho đồ thị của các hàm số $y = 2^x$ và $y = 4$ như Hình 6.7. Tìm khoảng giá trị của $x$ mà đồ thị hàm số $y = 2^x$ nằm phía trên đường thẳng $y = 4$ và từ đó suy ra tập nghiệm của bất phương trình $2^x > 4$.
> *Hình 6.7*

- Bất phương trình mũ cơ bản có dạng $a^x > b$ (hoặc $a^x \ge b$, $a^x < b$, $a^x \le b$) với $a > 0$, $a \ne 1$.
- Xét bất phương trình dạng $a^x > b$:
- Nếu $b \le 0$ thì tập nghiệm của bất phương trình là $\mathbb{R}$.
- Nếu $b > 0$ thì bất phương trình tương đương với $a^x > a^{\log_a b}$.
Với $a > 1$, nghiệm của bất phương trình là $x > \log_a b$.
Với $0 < a < 1$, nghiệm của bất phương trình là $x < \log_a b$.
Chú ý
a) Các bất phương trình mũ cơ bản còn lại được giải tương tự.
b) Nếu $a > 1$ thì $a^u > a^v \Leftrightarrow u > v$.
Nếu $0 < a < 1$ thì $a^u > a^v \Leftrightarrow u < v$.
---
*22*

Ví dụ 5.: $16^x > \frac{1}{8}$.
$$
\text{Ta có: } 16^x > \frac{1}{8} \Leftrightarrow 2^{4x} > 2^{-3} \Leftrightarrow 4x > -3 \Leftrightarrow x > -\frac{3}{4}.
$$

Ví dụ 6..
Ta cần tìm t sao cho
$$
V(t) \le 300 \Leftrightarrow 780 \cdot (0,905)^t \le 300 \Leftrightarrow (0,905)^t \le \frac{5}{13} \Leftrightarrow t \ge \log_{0,905} \frac{5}{13} \approx 9,6.
$$

Vậy sau khoảng 10 năm sử dụng, giá trị của chiếc xe đó còn lại không quá 300 triệu đồng.
Lyên tập 3.
$$
\text{a) } 0,1^{2x-1} \le 0,1^{2-x};
$$

$$
\text{b) } 3 \cdot 2^{x+1} \le 1.
$$

## 4. BẤT PHƯƠNG TRÌNH LÔGARIT

H04. $y = \log_2 x$ $y = 2$
Cho đồ thị của các hàm số $y = \log_2 x$ và $y = 2$ như Hình 6.8. Tìm khoảng giá trị của $x$ mà đồ thị hàm số $y = \log_2 x$ nằm phía trên đường thẳng $y = 2$ và từ đó suy ra tập nghiệm của bất phương trình $\log_2 x > 2$.
> *Hình 6.8*

- Bất phương trình lôgarit cơ bản có dạng $\log_a x > b$ (hoặc $\log_a x \ge b$, $\log_a x < b$, $\log_a x \le b$) với $a > 0$, $a \ne 1$.
- Xét bất phương trình dạng $\log_a x > b$:
- Nếu $a > 1$ thì nghiệm của bất phương trình là $x > a^b$.
- Nếu $0 < a < 1$ thì nghiệm của bất phương trình là $0 < x < a^b$.
Chú ý
a) Các bất phương trình lôgarit cơ bản còn lại được giải tương tự.
b) Nếu $a > 1$ thì $\log_a u > \log_a v \Leftrightarrow u > v > 0$.
Nếu $0 < a < 1$ thì $\log_a u > \log_a v \Leftrightarrow 0 < u < v$.
Ví dụ 7.: $\log_{0,3}(x + 1) \le \log_{0,3}(2x - 1)$.
$$
\text{Điều kiện: } x > \frac{1}{2}.
$$

Vì cơ số $0,3 < 1$ nên bất phương trình trở thành $x + 1 \ge 2x - 1$, từ đó tìm được $x \le 2$.
Kết hợp với điều kiện, ta được nghiệm của bất phương trình đã cho là $\frac{1}{2} < x \le 2$.
---
*23*

## Luyên tập 4.a c b

a) $\log_{\frac{7}{2}}(x+1) > \log_{7}(2-x)$;

b) $2\log(2x+1) > 3$.

## Vận dụng. Áp suất khí quyển $p$ (tính bằng kilopascal, viết tắt là kPa) ở độ cao $h$ (so với mực nước biển, tính bằng km) được tính theo công thức sau:

$$
\ln\left(\frac{p}{100}\right) = -\frac{h}{7}. \qquad (\text{Theo britannica.com})
$$

- a) Tính áp suất khí quyển ở độ cao 4 km.
- b) Ở độ cao trên 10 km thì áp suất khí quyển sẽ như thế nào?
## BÀI TẬP

## 6.20. a c b

a) $3^{x-1} = 27$;

b) $100^{2x^2-3} = 0,1^{2x^2-18}$;

c) $\sqrt{3}e^{3x} = 1$;

d) $5^x = 3^{2x-1}$.

## 6.21. a c b

a) $\log(x+1) = 2$;

b) $2\log_4 x + \log_2(x-3) = 2$;

c) $\ln x + \ln(x-1) = \ln 4x$;

d) $\log_3(x^2 - 3x + 2) = \log_3(2x - 4)$.

## 6.22. a c b

a) $0,1^{2-x} > 0,1^{4+2x}$;

b) $2 \cdot 5^{2x+1} \le 3$;

c) $\log_3(x+7) \ge -1$;

d) $\log_{0,5}(x+7) \ge \log_{0,5}(2x-1)$.

## 6.23. Bác Minh gửi tiết kia 500 triệu đồng ở một ngân hàng với lãi suất không đổi 7,5% một năm theo thể thức lãi kép kì hạn 12 tháng. Tổng số tiền bác Minh thu được (cả vốn lẫn lãi) sau $n$ năm là:

$$
A = 500 \cdot (1 + 0,075)^n \quad (\text{triệu đồng}).
$$

Tính thời gian tối thiểu gửi tiết kia để bác Minh thu được ít nhất 800 triệu đồng (cả vốn lẫn lãi).
## 6.24. Số lượng vi�uẩn ban đâu trong một mẻ nuôi cấy là 500 con. Người ta lấy một mẫu vijuẩn trong mẻ nuôi cấy đó, đếm số lượng vijuẩn và thấy rằng tỉ lệ tăng trưởng vijuẩn là 40% mỗi giờ. Khi đó số lượng vijuẩn $N(t)$ sau $t$ giờ nuôi cấy được ước tính bằng công thức sau:

$$
N(t) = 500e^{0,4t}.
$$

Hỏi sau bao nhiêu giờ nuôi cấy, số lượng vijuẩn vượt mức 80 000 con?
## 6.25. Giả sử nhiệt độ $T$ (°C) của một vật giảm dẫn theo thời gian cho bởi công thức:

$$
T = 25 + 70e^{-0,5t}, \text{ trong đó thời gian } t \text{ được tính bằng phút.}
$$

- a) Tìm nhiệt độ ban đâu của vật.
- b) Sau bao lâu nhiệt độ của vật còn lại 30 °C?
## 6.26. Tính nồng độ ion hydrogen (tính bằng mol/lít) của một dung dịch có độ pH là 8.

---
*24*

BÀI TẬP CUỐI CHƯƠNG VI
## A - TRẮC NGHIỆM

- 6.27. Cho hai số thực dương $x, y$ và hai số thực $\alpha, \beta$ tuỳ ý. Khẳng định nào sau đây là sai?
- A. $x^{\alpha} \cdot x^{\beta} = x^{\alpha+\beta}$.
- B. $x^{\alpha} \cdot y^{\beta} = (xy)^{\alpha+\beta}$.
- C. $(x^{\alpha})^{\beta} = x^{\alpha \cdot \beta}$.
- D. $(xy)^{\alpha} = x^{\alpha} \cdot y^{\alpha}$.
- 6.28. Rút gọn biểu thức $\sqrt[5]{x\sqrt[3]{x\sqrt{x}}} : x^{\frac{5}{8}}$ ($x > 0$) ta được
- A. $\sqrt[4]{x}$.
- B. $\sqrt{x}$.
- C. $\sqrt[3]{x}$.
- D. $\sqrt[5]{x}$.
- 6.29. Cho hai số thực dương $a, b$ với $a \neq 1$. Khẳng định nào sau đây là đúng?
- A. $\log_a(a^3b^2) = 3 + \log_a b$.
- B. $\log_a(a^3b^2) = 3 + 2\log_a b$.
- C. $\log_a(a^3b^2) = \frac{3}{2} + \log_a b$.
- D. $\log_a(a^3b^2) = \frac{1}{3} + \frac{1}{2}\log_a b$.
- 6.30. Cho bốn số thực dương $a, b, x, y$ với $a, b \neq 1$. Khẳng định nào sau đây là sai?
- A. $\log_a(xy) = \log_a x + \log_b y$.
- B. $\log_a \frac{x}{y} = \log_a x - \log_a y$.
- C. $\log_a \frac{1}{x} = \frac{1}{\log_a x}$.
- D. $\log_a b \cdot \log_b x = \log_a x$.
- 6.31. Đặt $\log_2 5 = a, \log_3 5 = b$. Khi đó, $\log_6 5$ tính theo $a$ và $b$ bằng
- A. $\frac{ab}{a+b}$.
- B. $\frac{1}{a+b}$.
- C. $a^2 + b^2$.
- D. $a + b$.
- 6.32. Cho hàm số $y = 2^x$. Khẳng định nào sau đây là sai?
- A. Tập xác định của hàm số là $\mathbb{R}$.
- B. Tập giá trị của hàm số là $(0; +\infty)$.
- C. Đồ thị của hàm số cắt trục Ox tại đúng một điểm.
- D. Hàm số đồng biến trên tập xác định của nó.
- 6.33. Hàm số nào sau đây đồng biến trên tập xác định của nó?
- A. $y = \log_{0,5} x$.
- B. $y = e^{-x}$.
- C. $y = \left(\frac{1}{3}\right)^x$.
- D. $y = \ln x$.
- 6.34. Cho đồ thị ba hàm số $y = \log_a x$, $y = \log_b x$ và $y = \log_c x$ như hình bên. Mệnh đề nào sau đây là đúng?
- A. $a > b > c$.
- B. $b > a > c$.
- C. $a > b > c$.
- D. $b > c > a$.
---
*25*

