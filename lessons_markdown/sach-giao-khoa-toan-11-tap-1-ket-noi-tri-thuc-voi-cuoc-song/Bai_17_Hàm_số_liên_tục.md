# Bai 17 Hàm số liên tục

================================================================================

L cruc 5. Tinh lim $\frac{2x-1}{x-2}$ và lim $\frac{2x-1}{x-2}$.
## BÀI TẬP

5.7. Cho hai hàm số $f(x) = \frac{x^2 - 1}{x - 1}$ và $g(x) = x + 1$. Khẳng định nào sau đây là đúng?
a) $f(x) = g(x)$;

b) $\lim_{x \to 1} f(x) = \lim_{x \to 1} g(x)$.

5.8. Tinh các giới hạn sau:
a) $\lim_{x \to 0} \frac{(x+2)^2 - 4}{x}$;

b) $\lim_{x \to 0} \frac{\sqrt{x^2 + 9} - 3}{x^2}$.

5.9. Cho hàm số $H(t) = \begin{cases} 0 & \text{nếu } t < 0 \\ 1 & \text{nếu } t \ge 0 \end{cases}$ (hàm Heaviside, thường được dùng để mô tả việc chuyển trạng thái tắt/mở của dòng điện tại thời điểm $t = 0$).
Tinh $\lim_{t \to 0^+} H(t)$ và $\lim_{t \to 0^-} H(t)$.

5.10. Tinh các giới hạn một bên:
a) $\lim_{x \to 1^+} \frac{x-2}{x-1}$;

b) $\lim_{x \to 4^-} \frac{x^2 - x + 1}{4-x}$.

5.11. Cho hàm số $g(x) = \frac{x^2 - 5x + 6}{|x-2|}$.
Tìm $\lim_{x \to 2^+} g(x)$ và $\lim_{x \to 2^-} g(x)$.

5.12. Tinh các giới hạn sau:
a) $\lim_{x \to +\infty} \frac{1-2x}{\sqrt{x^2+1}}$;

b) $\lim_{x \to +\infty} (\sqrt{x^2 + x + 2} - x)$.

5.13. Cho hàm số $f(x) = \frac{2}{(x-1)(x-2)}$.
Tìm $\lim_{x \to 2^+} f(x)$ và $\lim_{x \to 2^-} f(x)$.

---
*118*

Bài 17
HÀM SỐ LIÊN TỤC
## THUẬT NGỮ

- Hàm số liên tục tại một điểm
- Hàm số gián đoạn
- Hàm số liên tục trên một khoảng
- Hàm số liên tục trên một đoạn
## KIẾN THỨC, KĨ NĂNG

- nhận dạng hàm số liên tục tại một điểm, hoặc trên một khoảng, trên một đoạn.
- nhận dạng tính liên tục của tổng, hiệu, tích, thương của hai hàm số liên tục.
- nhận biết tính liên tục của một số hàm sơ cấp cơ bản trên tập xác định của chúng.
Một người lái xe từ địa điểm A đến địa điểm B trong thời gian 3 giờ. Biết quăng đường từ A đến B dài 180 km. Chứng tỏ rằng có ít nhất một thời điểm trên hành trình, xe chạy với vận tốc 60 km/h.
## 1. HÀM SỐ LIÊN TỤC TẠI MỘT ĐIỂM

### HĐ1. nhận biết tính liên tục của hàm số tại một điểm
$$
\text{Cho hàm số } f(x) = \begin{cases} \frac{x^2 - 1}{x - 1} & \text{nếu } x \neq 1 \\ 2 & \text{nếu } x = 1. \end{cases}
$$

Tính giới hạn $\lim_{x \to 1} f(x)$ và so sánh giá trị này với $f(1)$.
Cho hàm số $y = f(x)$ xác định trên khoảng $(a; b)$ chứa điểm $x_0$. Hàm số $f(x)$ được gọi là liên tục tại điểm $x_0$ nếu $\lim_{x \to x_0} f(x) = f(x_0)$.
Hàm số $f(x)$ không liên tục tại $x_0$ được gọi là gián đoạn tại điểm đó.
### Ví dụ 1. Xét tính liên tục của hàm số $f(x) = \frac{x+1}{x-1}$ tại điểm $x_0 = 2$.
Giải
Rõ ràng hàm số $f(x)$ xác định trên $\mathbb{R} \setminus \{1\}$, do đó $x_0 = 2$ thuộc tập xác định của hàm số.
$$
\text{Ta có } \lim_{x \to 2} f(x) = \lim_{x \to 2} \frac{x+1}{x-1} = 3 = f(2). \text{ vậy hàm số } f(x) \text{ liên tục tại } x_0 = 2.
$$

---
*119*

Ví dụ 2. Xét tính liên tục của hàm dấu $s(x) = \begin{cases} 1 & \text{nếu } x > 0 \\ 0 & \text{nếu } x = 0 \\ -1 & \text{nếu } x < 0 \end{cases}$ tại điểm $x_0 = 0$.
Giải
Ta thấy $\lim_{x \to 0^+} s(x) = 1$, $\lim_{x \to 0^-} s(x) = -1$. Do đó không tồn tại giới hạn $\lim_{x \to 0} s(x)$.
Vậy hàm số này gián đoạn tại 0.
Hàm số $f(x)$ liên tục tại $x_0$ khi và chỉ khi
$$
\lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = f(x_0).
$$

L induy tập 1. Xét tính liên tục của hàm số $f(x) = \begin{cases} -x & \text{nếu } x < 0 \\ 0 & \text{nếu } x = 0 \\ x^2 & \text{nếu } x > 0 \end{cases}$ tại điểm $x_0 = 0$.
## 2. HÀM SỐ LIÊN TỤC TRÊN MỘT KHOẢNG

H02. Cho hai hàm số $f(x) = \begin{cases} 2x & \text{nếu } 0 \le x \le \frac{1}{2} \\ 1 & \text{nếu } \frac{1}{2} < x \le 1 \end{cases}$ và $g(x) = \begin{cases} x & \text{nếu } 0 \le x \le \frac{1}{2} \\ 1 & \text{nếu } \frac{1}{2} < x \le 1 \end{cases}$
với đồ thị tương ứng như Hình 5.7
> *Hàm số $y = f(x)$*

> *Hàm số $y = g(x)$*

> *Hình 5.7*

Xét tính liên tục của các hàm số $f(x)$ và $g(x)$ tại điểm $x = \frac{1}{2}$ và nhận xét về sự khác nhau giữa hai đồ thị.
Hàm số $y = f(x)$ được gọi là liên tục trên khoảng $(a; b)$ nếu nó liên tục tại mọi điểm thuộc khoảng này.
Hàm số $y = f(x)$ được gọi là liên tục trên đoạn $[a; b]$ nếu nó liên tục trên khoảng $(a; b)$ và $\lim_{x \to a^+} f(x) = f(a)$, $\lim_{x \to b^-} f(x) = f(b)$.
Các khái niệm hàm số liên tục trên half khoảng như $(a; b]$, $[a; +\infty)$, ... được định nghĩa theo cách tương tự. Có thể thấy đồ thị của hàm số liên tục trên một khoảng là một đường liền trên khoảng đó.
---
*120*

BÀI TẬP CUỐI CHƯƠNG V
## A - TRẮC NGHIỆM

5.18. Cho dãy số $(u_n)$ với $u_n = \sqrt{n^2 + 1} - \sqrt{n}$. Mệnh đề đúng là
- A. $\lim_{n \to +\infty} u_n = -\infty$.
- B. $\lim_{n \to +\infty} u_n = 1$.
- C. $\lim_{n \to +\infty} u_n = +\infty$.
- D. $\lim_{n \to +\infty} u_n = 0$.
5.19. Cho $u_n = \frac{2+2^2+\dots+2^n}{2^n}$. Goi hạn của dãy số $(u_n)$ bằng
- A. 1.
- B. 2.
- C. -1.
- D. 0.
5.20. Cho cấp số nhân lùi vô hạn $(u_n)$ với $u_n = \frac{2}{3^n}$. Tổng của cấp số nhân này bằng
- A. 3.
- B. 2.
- C. 1.
- D. 6.
5.21. Cho hàm số $f(x) = \sqrt{x+1} - \sqrt{x+2}$. Mệnh đề đúng là
- A. $\lim_{x \to +\infty} f(x) = -\infty$.
- B. $\lim_{x \to +\infty} f(x) = 0$.
- C. $\lim_{x \to +\infty} f(x) = -1$.
- D. $\lim_{x \to +\infty} f(x) = -\frac{1}{2}$.
5.22. Cho hàm số $f(x) = \frac{x-x^2}{|x|}$. Khi đó $\lim_{x \to 0^+} f(x)$ bằng
- A. 0.
- B. 1.
- C. $+\infty$.
- D. -1.
5.23. Cho hàm số $f(x) = \frac{x+1}{|x+1|}$. Hàm số $f(x)$ liên tục trên
- A. $(-\infty; +\infty)$.
- B. $(-\infty; -1]$.
- C. $(-\infty; -1) \cup (-1; +\infty)$.
- D. $[-1; +\infty)$.
5.24. Cho hàm số $f(x) = \begin{cases} \frac{x^2 + x - 2}{x - 1} & \text{nếu } x \neq 1 \\ a & \text{nếu } x = 1 \end{cases}$. Hàm số $f(x)$ liên tục tại $x = 1$ khi
- A. $a = 0$.
- B. $a = 3$.
- C. $a = -1$.
- D. $a = 1$.
---
*123*

## B - TỰ LUẬN

- 5.25. Cho dãy số $(u_n)$ có tính chất $|u_n - 1| < \frac{2}{n}$. Có kết luận gì về giới hạn của dãy số này?
- 5.26. Tìm giới hạn của các dãy số sau:
a) $u_n = \frac{n^2}{3n^2 + 7n - 2}$;

b) $v_n = \sum_{k=0}^{n} \frac{3^k + 5^k}{6^k}$;

c) $w_n = \frac{\sin n}{4n}$.

- 5.27. Viết các số thập phân vô hạn tuần hoàn sau đây dưới dạng phân số.
- a) 1,(01);
- b) 5,(132).
- 5.28. Tính các giới hạn sau:
a) $\lim_{x \to 7} \frac{\sqrt{x+2}-3}{x-7}$;

b) $\lim_{x \to 1} \frac{x^3-1}{x^2-1}$;

c) $\lim_{x \to 1} \frac{2-x}{(1-x)^2}$;

d) $\lim_{x \to -\infty} \frac{x+2}{\sqrt{4x^2+1}}$.

- 5.29. Tính các giới hạn một bên:
a) $\lim_{x \to 3^+} \frac{x^2-9}{|x-3|}$;

b) $\lim_{x \to 1^-} \frac{x}{\sqrt{1-x}}$.

- 5.30. Chứng minh rằng giới hạn $\lim_{x \to 0} \frac{|x|}{x}$ không tồn tại.
- 5.31.: tại sao các hàm số sau đây gián đoạn tại điểm đã cho.
a) $f(x) = \begin{cases} \frac{1}{x} & \text{nếu } x \neq 0 \\ 1 & \text{nếu } x = 0 \end{cases}$ tại điểm $x = 0$;

b) $g(x) = \begin{cases} 1+x & \text{nếu } x < 1 \\ 2-x & \text{nếu } x \ge 1 \end{cases}$ tại điểm $x = 1$.

- 5.32. Lực hấp dẫn tác dụng lên một đơn vị khối lượng ở khoảng cách $r$ tính từ tâm Trái Đất là
$$
F(r) = \begin{cases} \frac{GMr}{R^3} & \text{nếu } r < R \\ \frac{GM}{r^2} & \text{nếu } r \ge R, \end{cases}
$$

trong đó $M$ và $R$ lần lượt là khối lượng và bán kính của Trái Đất, $G$ là hằng số hấp dẫn. Xét tính liên tục của hàm số $F(r)$.
- 5.33. Tìm tập xác định của các hàm số sau và giải thích tại sao các hàm này liên tục trên các khoảng xác định của chúng.
a) $f(x) = \frac{\cos x}{x^2 + 5x + 6}$;

b) $g(x) = \frac{x-2}{\sin x}$.

- 5.34. Tìm các giá trị của $a$ để hàm số $f(x) = \begin{cases} x+1 & \text{nếu } x \le a \\ x^2 & \text{nếu } x > a \end{cases}$ liên tục trên $\mathbb{R}$.
---
*124*

HOẠT ĐỘNG THỰC HÀNH TRẢI NGHIỆM
## MỘT VÀI ÁP DỤNG CỦA TOÁN HỌC TRONG TÀI CHÍNH

## MỤC TIÊU

Học sinh biết vận dụng toán học để giải quyết một số vấn đề tài chính như bài toán gửi tiết kiệm tích luỹ, bài toán vay trả góp.
Chuẩn bị:
- Bảng lãi suất gửi tiết kiệm tích luỹ của một số ngân hàng;
- Bảng lãi suất vay trả góp (khi mua nhà, ô tô, ...) của một số ngân hàng;
- máy tính cầm tay.
Thực hiện: Chia lớp làm bốn nhóm và tiến hành như sau:
Bước 1. Các nhóm cùng thực hiện HĐ1, HĐ2, HĐ3 trong bài học, dưới sự hướng dẫn của giáo viên, để hiểu các khái niệm và công thức cần thiết.
Bước 2. Dựa vào dữ liệu đã có ở phần Chuẩn bị và gọi ý trong các Vận dụng trong bài học, GV đặt ra nhiệm vụ thực tế cụ thể cho từng nhóm. Mối nhóm sẽ thực hiện một nhiệm vụ riêng. Các nhóm hoàn thành nhiệm vụ được giao, sau đó báo cáo trước lớp.
Nhiều giao dịch tài chính như gửi tiết kiệm tích luỹ, vay trả góp, ... liên quan đến các khoản thanh toán được thực hiện đều đặn. Ví dụ, nếu gửi đều đặn 5 triệu đồng mỗi tháng vào một tài khoản tích luỹ có lãi suất 6% một năm, thì giá trị tài khoản của bạn sẽ là bao nhiêu vào cuối năm thứ 5? Nếu vay 1 tỉ đồng để mua nhà với lãi suất 9% một năm, thì số tiền bạn phải trả hằng tháng là bao nhiêu để có thể trả hết khoản vay này trong 10 năm?
Những câu hỏi như vậy liên quan đến tổng các số hạng của một dãy số. Trong bài này, chúng ta sẽ sử dụng kiến thức về công thức lãi kép và cấp số nhân để trả lời những câu hỏi này.
---
*125*

## 1. SỐ TIỀN CỦA MỘT NIÊN KIM

Niên kim là một khoản tiền được trả bằng các khoản thanh toán đều đặn. Macro dù từ “niên kim” nghĩa là các khoản thanh toán hằng năm, thực tế chúng có thể được thực hiện thanh toán nữa năm, hằng quý, hằng tháng hoặc sau những khoảng thời gian đều đặn khác. Thanh toán thường được thực hiện vào cuối khoảng thời gian thanh toán. Số tiền của một niên kim là tổng của tất cả các khoản thanh toán riêng lẻ từ thời điểm thanh toán đâu tiên cho đến khi thanh toán cuối cùng được thực hiện, cùng với tất cả tiền lãi.
### HĐ1. Số tiền của một niên kim

Bác Lan gửi đều đặn 10 triệu đồng vào ngày đâu mỗi tháng trong vòng 5 năm vào một tài khoản tích luỹ hưởng lãi suất 6% mỗi năm, theo hình thức tính lãi kép hằng tháng.
a) Tính số tiền có trong tài khoản vào cuối kì thứ nhất, cuối kì thứ hai.
b) Tính số tiền có trong tài khoản vào cuối kì thứ $n$.
c) Tính số tiền có trong tài khoản ngay sau lần thanh toán cuối cùng.
Nói chung, khoản thanh toán theo niên kim được gọi là tiền thuê định kì và kí hiệu là $R$. Gọi $i$ là lãi suất trong mỗi khoảng thời gian thanh toán và gọi $n$ là số lần trả. chúng ta luôn giả thiết rằng khoảng thời gian tính lãi kép bằng thời gian giữa các lần thanh toán. Bằng cách lập luận tương tự như trong HĐ1, chúng ta thấy rằng số tiền $A_f$ của một niên kim là
$$
A_f = R + R(1+i) + R(1+i)^2 + \dots + R(1+i)^{n-1}
$$

Vì đây là tổng của $n$ số hàng đâu tiên của một cấp số nhân với số hàng đâu tiên $a = R$ và công bội $r = 1 + i$, nên ta có
#### Số tiền của niên kim

Số tiền $A_f$ của một niên kim bao gồm $n$ khoản thanh toán đều đặn bằng nhau và bằng $R$ với lãi suất $i$ trong mỗi khoảng thời gian được cho bởi
$$
A_f = R \frac{(1+i)^n - 1}{i}
$$

Vận dụng 1. Anh Bình cần đâu tư bao nhiêu tiền hằng tháng với lãi suất 9% mỗi năm, theo hình thức tính lãi kép hằng tháng, để có 200 triệu đồng sau hai năm?
## 2. GIÁ TRỊ HIỆN TẠI CỦA MỘT NIÊN KIM

Nếu bạn nhận được 100 triệu đồng trong vòng 5 năm kể từ bây giờ, nó sẽ có giá trị thấp hơn nhiều so với việc nếu bạn nhận được 100 triệu đồng ngay bây giờ. Điều này là do số tiền lãi mà bạn có thể tích lũy trong 5 năm tới nếu bạn đâu tư số tiền đó ngay bây giờ. Bạn sẽ chấp nhận số tiền nhỏ hơn nào bây giờ thay vì việc nhận 100 triệu đồng trong 5 năm tới? Đây là số tiền, cùng với tiền lãi, sẽ trị giá 100 triệu đồng trong 5 năm tới. Số tiền này được gọi là giá trị hiện tại.
### HĐ2. NHẬN BIẾT GIÁ TRỊ HIỆN TẠI CỦA MỘT SỐ TIỀN

Giả sử một người gửi tiếtniêm với lãi suất không đổi 6% một năm, theo hình thức tính lãi kép hằng quý.
a) Tính lãi suất $i$ trong mỗi quý và số khoảng thời gian tính lãi trong vòng 5 năm.
---
*126*

b) Giả sử sau 5 năm người đó nhận được số tiền 100 triệu đồng cả vốn lẫn lãi. Tính giá trị hiện tại của số tiền 100 triệu đồng đó.
Tương tự, nếu số tiền $A_f$ được trả dẫn trong $n$ khoảng thời gian kể từ bây giờ và lãi suất trong mỗi khoảng thời gian là $i$, thì giá trị hiện tại $A_p$ của nó được cho bởi
$$
A_p = A_f(1+i)^{-n} = R \frac{(1+i)^n - 1}{i} (1+i)^{-n} = \frac{1-(1+i)^{-n}}{i}.
$$

### Giá trị hiện tại của một niên kim

Giá trị hiện tại của một niên kim bao gồm $n$ khoản thanh toán đều đặn bằng nhau và bằng $R$ với lãi suất $i$ trong mỗi khoảng thời gian được cho bởi
$$
A_p = R \frac{1-(1+i)^{-n}}{i}.
$$

>> **Vận dụng 2.** Một người trúng xổ số giải đặc biệt với trị giá 5 tỉ đồng và số tiền trúng thưởng sẽ được trả dẫn hằng năm, mỗi năm là 500 triệu đồng trong vòng 10 năm. Giá trị hiện tại của giải đặc biệt này là bao nhiêu? Giả sử rằng người đó có thể tìm được hình thức đâu tư với lãi suất 8% mỗi năm, tính lãi kép hằng năm.
## 3. MUA TRẢ GÓP

Khi bạn mua một căn nhà hoặc một chiếc xe ô tô theo hình thức trả góp, các khoản thanh toán mà bạn thực hiện là một khoản niên kim có giá trị hiện tại là số tiền của khoản vay.
>> **HĐ3.** Anh Hưng muốn mua một chiếc xe ô tô theo hình thức trả góp để chạy xe dịch vụ. Anh ấy có thể trả dẫn 10 triệu đồng mỗi tháng nhưng không có tiền trả trước. Nếu anh Hưng có thể thực hiện các khoản thanh toán này trong vòng 5 năm và lãi suất là 10% một năm, thì hiện tại anh ấy có thể mua được chiếc xe ô tô với mức giá nào?
Trả góp là phương thức cho vay tiền mà các kì trả nợ gốc và lãi trúng nhau. Số tiền trả nợ của mỗi kì là bằng nhau theo thoả thuận và số lãi được tính dựa trên số dư nợ gốc và thời hạn thực tế của kì hạn trả nợ. Trả góp còn áp dụng trong việc cho vay tiêu dùng, mua tài sản giá trị lớn như nhà đất, ô tô, ...
### Mua trả góp

Nếu một khoản vay $A_p$ phải được hoàn trả trong $n$ lần thanh toán đều đặn bằng nhau với lãi suất $i$ trong mỗi khoảng thời gian thì số tiền $R$ của mỗi khoản thanh toán là
$$
R = \frac{iA_p}{1-(1+i)^{-n}}.
$$

>> **Vận dụng 3.** Một(cup) vợ chồng trẻ vay ngân hàng 1 tỉ đồng với lãi suất 9% một năm để mua nhà. He dự định sẽ trả góp hằng tháng trong vòng 10 năm để hoàn trả khoản vay này. Hỏi mỗi tháng họ sẽ phải trả cho ngân hàng bao nhiêu tiền?
---
*127*

LỰC CĂNG MẠT NGOÀI CỦA NƯỚC
## MỤC TIÊU

Học sinh biết thực hiện thí nghiệm để thu thập dữ liệu, biết sử dụng những số đặc trưng của số liệu ghép nhóm để so sánh kết quả và rút ra một số kết luận.
Nước cũng như các chất lỏng đều có lực Căng bề mặt hình thành do sự tương tác giữa các phân tử của chất lỏng. Sẽ rất khó để thổi bong bóng từ nước do lực Căng bề mặt của nước lớn. Tuy nhiên, nếu pha thêm xà phòng vào nước việc này sẽ được thực hiện do xà phòng làm giảm lực này của nước. Lực càng yếu bong bóng càng lớn.
Trong bài trải nghiệm này chúng ta sẽ xem xét ảnh hưởng của nhiệt độ tới lực Căng mặt ngoài của nước xà phòng thông qua việc so sánh đường kính bong bóng thổi từ dung dịch xà phòng ở nhiệt độ khác nhau.
## H01. Thu thập dữ liệu

Chuẩn bị:
- Nước, nước nóng
- Xà phòng
- Nhiệt kế
- Cốc, thìa, ống hút
- Giấy bóng kính, giấy có đường kẻ chia centimét
- Bút, giấy.
Thực hiện:
- Nhóm 1:
- Bước 1. Pha xà phòng vào nước ở nhiệt độ phòng
- Bước 2. Đặt tờ giấy kẻ ô li xuống dưới tấm nhựa
- Bước 3. Dùng thìa múc một lượng nước xà phòng đổ lên trên tấm nhựa
- Bước 4. Dùng ống hút thổi bóng đến khi bóng vỡ
- Bước 5. Xác định đường kính bong bóng
- Bước 6. Lưu kết quả đo vào bảng theo mẫu sau:
---
*128*

<table><thead><tr><th colspan="11">Nhóm 1</th></tr></thead><tbody><tr><td>Đường kính bong bóng (cm)</td><td>[2; 4)</td><td>[4; 6)</td><td>[6; 8)</td><td>[8; 10)</td><td>[10; 12)</td><td>[12; 14)</td><td>[14; 16)</td><td>[16; 18)</td><td>[18; 20)</td><td>[20; 22]</td></tr><tr><td>Kết quả (đánh dấu /)</td><td></td><td>I</td><td>III</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></tbody></table>
> *Bảng 1. Kết quả thí nghiệm trên nước xà phòng ở nhiệt độ phòng*

- Nhóm 2: Thực hiện tương tự với nước nóng (70° C – 80° C).
- » HĐ2. Lập bảng tần số ghép nhóm cho kết quả thí nghiệm thu được ở hai nhóm theo mẫu sau:
<table><thead><tr><th>Đường kính bong bóng (cm)</th><th></th><th>[2; 4)</th><th>[4; 6)</th><th>[6; 8)</th><th>[8; 10)</th><th>[10; 12)</th><th>[12; 14)</th><th>[14; 16)</th><th>[16; 18)</th><th>[18; 20)</th><th>[20; 22]</th></tr></thead><tbody><tr><td rowspan="2">Tần số</td><td>Nhóm 1</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Nhóm 2</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></tbody></table>
> *Bảng 2. Bảng tần số ghép nhóm cho dữ liệu đường kính bong bóng*

- » HĐ3. Dựa vào Bảng 2, hãy tính và so sánh số trung bình, trung vị, mốt của mẫu dữ liệu thu được về đường kính bong bóng của mỗi nhóm.
- » HĐ4. Các bạn học sinh lớp 11B đã thực hiện thí nghiệm và thu được bảng kết quả sau:
<table><thead><tr><th></th><th colspan="8">Đường kính bong bóng (cm)</th></tr><tr><th></th><th>[4; 6)</th><th>[6; 8)</th><th>[8; 10)</th><th>[10; 12)</th><th>[12; 14)</th><th>[14; 16)</th><th>[16; 18)</th><th>[18; 20]</th></tr></thead><tbody><tr><th>Nhóm 2</th><td></td><td></td><td>I</td><td>II</td><td>I</td><td>IIII<br>III</td><td>IIII<br>III</td><td>II</td></tr><tr><th>Nhóm 1</th><td>I</td><td>I</td><td>IIII<br>III</td><td>IIII<br>III</td><td>IIII</td><td>IIII</td><td>I</td><td></td></tr></tbody></table>
- a) Hãy thực hiện HĐ2 và HĐ3 dựa vào bảng kết quả thí nghiệm trên. Từ đó rút ra kết luận về ảnh hưởng của nhiệt độ lên sức căng bề mặt của nước xà phòng.
- b) Ati sao giặt quần áo bằng nước ấm (với nhiệt độ thích hợp với chất liệu vải) sẽ làm sạch dễ dàng và nhanh chóng hơn?
---
*129*

## BẢNG TRA CỨU THUẬT NGỮ

- C Cấp số cộng 48 Cấp số nhân 52 Chiều quay (âm, dương) 6 Công bội 52 Công sai 48 Công thức biến đổi tích thành tổng 19 Công thức biến đổi tổng thành tích 20 Công thức cộng 17
- D Dãy số 42 Dãy số bị chặn 45 Dãy số có giới hạn hữu hạn 105 Dãy số có giới hạn 0 105 Dãy số có giới hạn vô cực 108 Dãy số giảm 45 Dãy số hữu hạn 43 Dãy số không đổi 48 Dãy số tăng 45 Dãy số vô hạn 42
- Đ Định lí Thalès trong không gian 91 Định lí về giao tuyến của ba mặt phẳng 81 Đồng phẳng của các điểm 72 Đồng phẳng của hai đường thẳng 78 Đường thẳng cắt mặt phẳng 84 Đường thẳng song song với mặt phẳng 84 Đường tròn lượng giác 10
- G Giao tuyến của hai mặt phẳng 73 Giới hạn vô cực của hàm số tại một điểm 115 Giới hạn của hàm số tại một điểm 111 Giới hạn của hàm số tại vô cực 114 Giới hạn một bên 113 Góc lượng giác 6
- H Hai đường thẳng chéo nhau 78 Hai đường thẳng song song 78 Hai đường thẳng cắt nhau 78
- Hai mặt phẳng song song 88 Hàm số chẫn 24 Hàm số lẻ 24 Hàm số liên tục tại một điểm 119 Hàm số liên tục trên một khoảng 120 Hàm số lượng giác 23 Hàm số tuần hoàn 24 Hệ thức Chasles 7 Hình biểu diễn 98 Hình chiếu song song 96 Hình chóp 75 Hình 93 Hình lăng trụ 92 Hình tử diện 76
- M ặt phẳng 71 Mẫu số liệu ghép nhóm 59 Mốt 66
- N Nghiệm của phương trình lượng giác 32
- P Phép chiếu song song 96 Phương trình lượng giác cơ bản 31
- S Số đo của góc lượng giác 6 Số hạng của dãy số 43 Số hạng tổng quát của dãy số 42 Số hạng tổng quát của cấp số cộng 49 Số hạng tổng quát của cấp số nhân 53 Số trung bình 62
- T Tia cuối của góc lượng giác 6 Tia đâu của góc lượng giác 6 Tổng $n$ số hạng đâu của cấp số cộng 50 Tổng $n$ số hạng đâu của cấp số nhân 54 Tổng cấp số nhân lùi vô hạn 107 Trung vị 64 Trục côsin 11 Trục sin 11 Tứ phân vị 65
---
*130*

## BẢNG GIẢI THÍCH THUẬT NGỮ

<table><thead><tr><td>Thuật ngữ</td><td>Giải thích</td></tr></thead><tbody><tr><td>Biểu diễn một góc lượng giác trên đường tròn lượng giác</td><td>Phép biểu diễn giao điểm của tia cuối của một góc lượng giác với đường tròn lượng giác</td></tr><tr><td>Cấp số nhân lùi vô hạn</td><td>Cấp số nhân vô hạn có công bội q với |q| &lt; 1</td></tr><tr><td>Dãy số hữu hạn</td><td>Dãy số chỉ gồm có hữu hạn số hạng</td></tr><tr><td>Đường hình sin</td><td>Đồ thị của các hàm số y = sinx và y = cosx</td></tr><tr><td>Đường tròn lượng giác</td><td>Đường tròn có tâm tại gốc toạ độ, bán kính bằng 1, được định hướng và lấy điểm A(1; 0) làm điểm gốc của đường tròn</td></tr><tr><td>Giá trị lượng giác của một góc lượng giác</td><td>Các giá trị sin, côsin và tang, côtang (khi chúng xác định) của một góc lượng giác</td></tr><tr><td>Giới hạn một bên của hàm số tại một điểm</td><td>Giới hạn bên phải hoặc giới hạn bên trái của hàm số tại một điểm</td></tr><tr><td>Hàm số gián đoạn tại một điểm</td><td>Hàm số không liên tục tại điểm đó</td></tr><tr><td>Hàm số liên tục trên đoạn [a; b]</td><td>Hàm số liên tục tại mọi điểm của khoảng (a; b), liên tục phải tại điểm a và liên tục trái tại điểm b</td></tr><tr><td>Hệ thức lượng giác cơ bản</td><td>Các hệ thức lượng giác liên hệ giữa các giá trị lượng giác sin , cos , tan , cot của góc </td></tr><tr><td>Hình biểu diễn của một hình không gian</td><td>Hình chiếu song song của hình không gian trên một mặt phẳng hoặc hình đồng dạng với hình chiếu đó</td></tr><tr><td>Hình học không gian</td><td>Môn học nghiên cứu tính chất của các hình có thể không cùng nằm trong một mặt phẳng</td></tr><tr><td>Phép chiếu song song</td><td>Phép đặt tương ứng mỗi điểm M trong không gian với điểm M' là giao của đường thẳng qua M và song song (hoặc trùng) với đường thẳng l cho trước và mặt phẳng (P) cho trước</td></tr><tr><td>Phương trình lượng giác</td><td>Phương trình có chứa ẩn số dưới dấu hàm số lượng giác</td></tr><tr><td>Rađian</td><td>Đơn vị đo góc lượng giác</td></tr></tbody></table>
---
*131*

Nhà xuất bản Giáo dục Việt Nam xin trân trọng cảm on các tác giả có tác phẩm, tư liệu được sử dụng, trích dẫn trong cuốn sách này.
## Chịu trách nhiệm xuất bản:

Chủ tịch Hội đồng Thành viên NGUYỄN ĐỨC THÁI Tổng Giám đốc HOÀNG LÊ BÁCH
## Chịu trách nhiệm nội dung:

Tổng biên tập PHẠM VĨNH THÁI
Biên tập nội dung: HOÀNG VIỆT – VỮ THỊ VÂN
Biên tập mĩ thuật: NGUYỄN BÍCH LA
Thiết kế sách: PHAN THỊ THU HƯƠNG
Trình bày bìa: NGUYỄN BÍCH LA
Minh hoạ: BÙI VIỆT DUY
Sửa bản in: VỮ THỊ THANH TÂM
Chế bản: CTCP MĨ THUẬT VÀ TRUYỀN THÔNG
## Bản quyền thuộc Nhà xuất bản Giáo dục Việt Nam.

Tất cả các phần của nội dung cuốn sách này đều không được sao chép, lưu trữ, chuyển thể dưới bất kì hình thức nào khi chưa có sự cho phép bằng văn bản của Nhà xuất bản Giáo dục Việt Nam.
## TOÁN 11 – TẬP MỘT

Mã số: ...
In ... bản, (QĐ ...) 19 x 26,5 cm.
Đơn vị in: ...
Cơ sở in: ...
Số ĐKXB: .../CXBIPH/.../GD.
Số QĐXB: .../QĐ - GD - HN ngày ... tháng ... năm ...
In xong và nộp lưu chiếu tháng ... năm 20...
Mã số ISBN: ...
HUÂN CHƯƠNG HỐ CHÍ MINH
## BỘ SÁCH GIÁO KHOA LỚP 11 – KẾT NỐI TRI THỨC VỚI CUỘC SỐNG

- 1. Ngữ văn 11, tập một
- 2. Ngữ văn 11, tập hai
- 3. Chuyên đề học tập Ngữ văn 11
- 4. Toán 11, tập một
- 5. Toán 11, tập hai
- 6. Chuyên đề học tập Toán 11
- 7. Lịch sử 11
- 8. Chuyên đề học tập Lịch sử 11
- 9. Diịa lí 11
- 10. Chuyên đề học tập Diịa lí 11
- 11. Giáo dục Kinh tế và Pháp luật 11
- 12. Chuyên đề học tập Giáo dục Kinh tế và Pháp luật 11
- 13. Vật lí 11
- 14. Chuyên đề học tập Vật lí 11
- 15. Hoá học 11
- 16. Chuyên đề học tập Hoá học 11
- 17. Sinh học 11
- 18. Chuyên đề học tập Sinh học 11
- 19. Công nghệ 11 – Công nghệ cơ khí
- 20. Chuyên đề học tập Công nghệ 11 – Công nghệ cơ khí
- 21. Công nghệ 11 – Công nghệ chăn nuôi
- 22. Chuyên đề học tập Công nghệ 11 – Công nghệ chăn nuôi
- 23. Tin học 11 – Định hướng Khoa học máy tính
- 24. Tin học 11 – Định hướng Tin học ứng dụng
- 25. Chuyên đề học tập Tin học 11 – Định hướng Tin học ứng dụng
- 26. Chuyên đề học tập Tin học 11 – Định hướng Khoa học máy tính
- 27. Mĩ thuật 11 – thiết kế mĩ thuật đa phương tiện
- 28. Mĩ thuật 11 – thiết kế đồ hoạ
- 29. Mĩ thuật 11 – thiết kế thời trang
- 30. Mĩ thuật 11 – thiết kế mĩ thuật sân khấu, điện ảnh
- 31. Mĩ thuật 11 – Lí luận và lịch sử mĩ thuật
- 32. Mĩ thuật 11 – Điều khắc
- 33. Mĩ thuật 11 – Kiến trúc
- 34. Mĩ thuật 11 – Hội hoạ
- 35. Mĩ thuật 11 – Đồ hoạ (tranh in)
- 36. Mĩ thuật 11 – thiết kế công nghiệp
- 37. Chuyên đề học tập Mĩ thuật 11
- 38. Ăm acoustic 11
- 39. Chuyên đề học tập Ăm acoustic 11
- 40. Hoạt động trải nghiệm, hướng nghiệp 11
- 41. Giáo dục thể chất 11 – Bóng chuyển
- 42. Giáo dục thể chất 11 – Bóng đá
- 43. Giáo dục thể chất 11 – Cấu lông
- 44. Giáo dục thể chất 11 – Bóng rổ
- 45. Giáo dục quốc phòng và an ninh 11
- 46. Tiếng Anh 11 – Global Success – Sách học sinh
## Các đơn vị đâu mối phát hành

- **Miền Bắc:** CTCP Đầu tư và Phát triển Giáo dục Hà Nội CTCP Sách và thiết bị Giáo dục
- **Miền Trung:** CTCP Đầu tư và Phát triển Giáo dục Đà Nẵng CTCP Sách và thiết bị Giáo dục
- **Miền Nam:** CTCP Đầu tư và Phát triển Giáo dục Phương Nam CTCP Sách và thiết bị Giáo dục CTCP Sách và thiết bị Giáo dục Cửu Long
- **Sách điện tử:** http://hanhtrangso.nxbgd.vn
Kích hoạt để mở học liệu điện tử: Cào lớp nhũ trên tem để nhận mã số. Truy cập http://hanhtrangso.nxbgd.vn và nhập mã số tại biểu tượng chìa khoá.
Giá: ... đ
