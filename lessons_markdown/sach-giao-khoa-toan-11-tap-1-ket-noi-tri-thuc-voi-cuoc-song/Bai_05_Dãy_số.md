# Bai 05 Dãy số

================================================================================

## B - TỰ LUẬN

- 1.32. Cho góc $\alpha$ thoả mãn $\frac{\pi}{2} < \alpha < \pi$, $\cos \alpha = -\frac{1}{\sqrt{3}}$. Tính giá trị của các biểu thức sau:
a) $\sin\left(\alpha + \frac{\pi}{6}\right)$;

b) $\cos\left(\alpha + \frac{\pi}{6}\right)$;

c) $\sin\left(\alpha - \frac{\pi}{3}\right)$;

d) $\cos\left(\alpha - \frac{\pi}{6}\right)$.

- 1.33. Cho góc bất kì $\alpha$. Chứng minh các đằng thức sau:
a) $(\sin \alpha + \cos \alpha)^2 = 1 + \sin 2\alpha$;

b) $\cos^4 \alpha - \sin^4 \alpha = \cos 2\alpha$.

- 1.34. Tìm tập giá trị của các hàm số sau:
a) $y = 2 \cos\left(2x - \frac{\pi}{3}\right) - 1$;

b) $y = \sin x + \cos x$.

- 1.35.a các phương trình sau:
a) $\cos\left(3x - \frac{\pi}{4}\right) = -\frac{\sqrt{2}}{2}$;

b) $2\sin^2 x - 1 + \cos 3x = 0$;

c) $\tan\left(2x + \frac{\pi}{5}\right) = \tan\left(x - \frac{\pi}{6}\right)$.

- 1.36. Huyết áp là áp lực cần thiết tác động lên thành của động mạch để đưa máu từ tim đến nuôi dưỡng các mô trong cơ thể. Huyết áp được tạo ra do lực co bóp của cơ tim và sức cản của thành động mạch. Mỗi lần tim đập, huyết áp của chúng ta tăng rồi giảm giữa các nhịp. Huyết áp tối đa và huyết áp tối được gọi tương ứng là huyết áp tâm thu và tâm trưởng. Chỉ số huyết áp của chúng ta được viết là huyết áp tâm thu/huyết áp tâm trưởng. Chỉ số huyết áp 120/80 là bình thường. Giả sử huyết áp của một người nào đó được mô hình hoá bởi hàm số
$$
p(t) = 115 + 25 \sin(160\pi t),
$$

trong đó $p(t)$ là huyết áp tính theo đơn vị mmHg (milimét thuỷ ngân) và thời gian $t$ tính theo phút.
a) Tìm chu kì của hàm số $p(t)$.
b) Tìm số nhịp tim mỗi phút.
c) Tìm chỉ số huyết áp. So sánh huyết áp của người này với huyết áp bình thường.
- 1.37. Khi một tia sáng truyền từ không khí vào mặt nước thì một phần tia sáng bị phản xạ trên bề mặt, phần còn lại bị khúc xạ như trong Hình 1.26. Góc tới $i$ liên hệ với góc khúc xạ $r$ bởi Định luật khúc xạ ánh sáng
$$
\frac{\sin i}{\sin r} = \frac{n_2}{n_1}.
$$

Ở đây, $n_1$ và $n_2$ tương ứng là chiết suất của môi trường 1 (không khí) và môi trường 2 (nước). Cho biết góc tới $i = 50^\circ$, hãy tính góc khúc xạ, biết rằng chiết suất của không khí bằng 1 còn chiết suất của nước là 1,33.
> *Hình 1.26*

---
*41*

## CHƯƠNG II # DÃY SỐ. CẤP SỐ CỘNG VÀ CẤP SỐ NHÂN

Chương này giới thiệu những khái niệm cơ bản về dãy số (hữ hạn và vô hạn), một loại hàm số mà biến số là những số nguyên dương, và trình bày một cách hệ thống hai dãy số đặc biệt, có nhiều ứng dụng trong thực tiễn là cấp số cộng và cấp số nhân.
##�Bài 5

## DÃY SỐ

### THUẬT NGỮ

- Dãy số
- Dãy số tăng
- Dãy số giảm
- Dãy số bị chặn
### KIẾN THỨC, KĨ NĂNG

- NHận biết dãy số hữu hạn, dãy số vô hạn.
- Thể hiện cách cho dãy số bằng liệt kê các số hạng; bằng công thức tổng quát; bằng hệ thức truy hồi; bằng cách mô tả.
- NHận biết tính chất tăng, giảm, bị chặn của dãy số trong những trường hợp đơn giản.
Năm 2020, số dân của một thành phố trực thuộc tỉnh là khoảng 500 nghìn người. Người ta ước tính rằng số dân của thành phố đó sẽ tăng trưởng với tốc độ khoảng 2% mỗi năm. Khi đó số dân $P_n$ (nghìn người) của thành phố đó sau $n$ năm, kể từ năm 2020, được tính bằng công thức $P_n = 500(1+0,02)^n$. Hỏi nếu tăng trưởng theo quy luật như vậy thì vào năm 2030, số dân của thành phố đó là khoảng bao nhiêu nghìn người?
### 1. ĐỊNH NGHĨA DÃY SỐ

#### HĐ1. NHận biết dãy số vô hạn

Viết năm số chính phương đâu theo thứ tự tăng dẫn. Từ đó, dự đoán công thức tính số chính phương thứ $n$.
Từ công thức nhận được, ta có quy tắc để viết được dãy gồm tất cả các số chính phương.
Số chính phương là số bằng bình phương của một số tự nhiên.
- Mỗi hàm số $u$ xác định trên tập các số nguyên dương $\mathbb{N}^*$ được gọi là một **dãy số vô hạn** (gọi tắt là dãy số), kí hiệu là $u = u(n)$.
- Ta thường viết $u_n$ thay cho $u(n)$ và kí hiệu dãy số $u = u(n)$ bởi $(u_n)$, do đó dãy số $(u_n)$ được viết dưới dạng khai triển $u_1, u_2, u_3, \dots, u_n, \dots$ Số $u_1$ gọi là **số hạng đầu**, $u_n$ là số hạng thứ $n$ và gọi là **số hạng tổng quát** của dãy số.
Chú ý. Nếu $\forall n \in \mathbb{N}^*$, $u_n = c$ thì $(u_n)$ được gọi là dãy số không đổi.
---
*42*

## Ví dụ 1. Xác định số hạng đâu và số hạng tổng quát của mỗi dãy số sau:

- a) Dãy số $(u_n)$ các số tự nhiên lẻ: 1, 3, 5, 7 ...
- b) Dãy số $(v_n)$ các số nguyên dương chia hết cho 5: 5, 10, 15, 20, ...
## Giải

- a) Dãy $(u_n)$ có số hạng đâu $u_1 = 1$ và số hạng tổng quát $u_n = 2n - 1$.
- b) Dãy $(v_n)$ có số hạng đâu $v_1 = 5$ và số hạng tổng quát $v_n = 5n$.
## HĐ2. Nhận biết dãy số hữu hạn

- a) Liệt kê tất cả các số chính phương nhỏ hơn 50 và sắp xếp chúng theo thứ tự từ bé đến lớn.
- b) Viết công thức số hạng $u_n$ của các số tìm được ở câu a) và nêu rõ điều kiện của $n$.
- Mỗi hàm số $u$ xác định trên tập $M = \{1; 2; 3; \dots, m\}$ với $m \in \mathbb{N}^*$ được gọi là một dãy số hữu hạn.
- Dạng khai triển của dãy số hữu hạn là $u_1, u_2, \dots, u_m$. Số $u_1$ gọi là số hạng đầu, số $u_m$ gọi là số hạng cuối.
## Ví dụ 2. Xét dãy số hữu hạn gồm các số tự nhiên lẻ nhỏ hơn 20, sắp xếp theo thứ tự từ bé đến lớn.

- a) Liệt kê tất cả các số hạng của dãy số hữu hạn này.
- b) Tìm số hạng đâu và số hạng cuối của dãy số đó.
## Giải

- a) Các số hạng của dãy số là: 1, 3, 5, 7, 9, 11, 13, 15, 17, 19.
- b) Số hạng đâu của dãy số này là 1 và số hạng cuối của dãy số là 19.
## L winh tập 1. a) Xét dãy số gồm tất cả các số tự nhiên chia cho 5 dư 1 theo thứ tự tăng dẫn. Xác định số hạng tổng quát của dãy số.

- b) Viết dãy số hữu hạn gồm năm số hạng đâu của dãy số trong câu a. Xác định số hạng đâu và số hạng cuối của dãy số hữu hạn này.
## 2. CÁC CÁCH CHO MỘT DÃY SỐ

## HĐ3. Nhận biết các cách cho một dãy số

Xét dãy số $(u_n)$ gồm tất cả các số nguyên dương chia hết cho 5: 5, 10, 15, 20, 25, 30, ...
- a) Viết công thức số hạng tổng quát $u_n$ của dãy số.
- b) Xác định số hạng đâu và viết công thức tính số hạng thứ $n$ theo số hạng thứ $n-1$ của dãy số. Công thức thu được gọi là hệ thức truy hồi.
Hãy để ý đến hiệu hai số hạng liên tiếp của dãy số.
---
*43*

Một dãy số có thể cho bằng:
- Liệt kê các số hạng (chỉ dùng cho các dãy hữu hạn và có ít số hạng);
- Công thức của số hạng tổng quát;
- Phương pháp mô tả;
- Phương pháp truy hồi.
### Ví dụ 3. Tìm năm số hạng đâu và số hạng thứ 100 của dãy số cho bởi công thức sau:
$$
\text{a) } u_n = 2n; \qquad \text{b) } u_n = \frac{(-1)^n}{n}.
$$

**Giải**
a) Năm số hạng đâu của dãy số là: 2, 4, 6, 8, 10.
Số hạng thứ 100 của dãy số là $u_{100} = 2 \cdot 100 = 200$.
b) Năm số hạng đâu của dãy số là: $-1, \frac{1}{2}, -\frac{1}{3}, \frac{1}{4}, -\frac{1}{5}$.
Số hạng thứ 100 của dãy số là $u_{100} = \frac{(-1)^{100}}{100} = \frac{1}{100}$.
Số nguyên tố là số tự nhiên lớn hơn 1 mà chỉ có hai ước số là 1 và chính nó.
### Ví dụ 4. Xét dãy số gồm tất cả các số nguyên tố theo thứ tự tăng dẫn. Viết năm số hạng đâu của dãy số đó.
**Giải.** Năm số hạng đâu của dãy số là: 2, 3, 5, 7, 11.
**Chú ý.** Dãy số gồm tất cả các số nguyên tố ở Ví dụ 4 được cho bởi phương pháp mô tả (số hạng thứ $n$ là số nguyên tố thứ $n$). Cho đến nay người ta vẫn chưa biết có hay không một công thức tính số nguyên tố thứ $n$ theo $n$ (với $n$ bất kì), hoặc là một hệ thức tính số nguyên tố thứ $n$ theo một vài số nguyên tố đứng trước nó.
Hệ thức truy hồi là hệ thức biểu thị số hạng thứ $n$ của dãy số qua số hạng (hay vài số hạng) đứng trước nó.
### Ví dụ 5. Cho dãy số xác định bằng hệ thức truy hồi:
$$
u_1 = 1, u_n = 3u_{n-1} + 2 \text{ với } n \ge 2.
$$

Viết ba số hạng đâu của dãy số này.
**Giải**
Ta có: $u_1 = 1, u_2 = 3u_1 + 2 = 3 \cdot 1 + 2 = 5, u_3 = 3u_2 + 2 = 3 \cdot 5 + 2 = 17$.
### Ví dụ 6.
**Giải**
Ở đây ta có $n = 2030 - 2020 = 10$. vậy số dân của thành phố đó vào năm 2030 sẽ là
$$
P_{10} = 500 \cdot (1,02)^{10} \approx 609 \text{ (nghìn người).}
$$

### Lernung 2.
a) Viết năm số hạng đâu của dãy số ($u_n$) với số hạng tổng quát $u_n = n!$.
b) Viết năm số hạng đâu của dãy số Fibonacci ($F_n$) cho bởi hệ thức truy hồi
$$
\begin{cases} F_1 = 1, F_2 = 1 \\ F_n = F_{n-1} + F_{n-2} \quad (n \ge 3). \end{cases}
$$

---
*44*

Chú ý. Để có hình ảnh trực quan về dãy số, ta thường biểu diễn các số hạng của nó trên trục số. Chẳng hạn, xét dãy số $(u_n)$ với $u_n = \frac{(-1)^n}{2^n}$. Năm số hạng đâu của dãy số này là $u_1 = -\frac{1}{2}, u_2 = \frac{1}{4}, u_3 = -\frac{1}{8}, u_4 = \frac{1}{16}, u_5 = -\frac{1}{32}$ và được biểu diễn trên trục số như sau:
### 3. DÃY SỐ TĂNG, DÃY SỐ GIẢM VÀ DÃY SỐ BỊ CHẠN

#### HĐ4. NHận biết dãy số tăng, dãy số giảm

a) Xét dãy số $(u_n)$ với $u_n = 3n - 1$. Tính $u_{n+1}$ và so sánh với $u_n$.
b) Xét dãy số $(v_n)$ với $v_n = \frac{1}{n^2}$. Tính $v_{n+1}$ và so sánh với $v_n$.
- Dãy số $(u_n)$ được gọi là **dãy số tăng** nếu ta có $u_{n+1} > u_n$ với mọi $n \in \mathbb{N}^*$.
- Dãy số $(u_n)$ được gọi là **dãy số giảm** nếu ta có $u_{n+1} < u_n$ với mọi $n \in \mathbb{N}^*$.
#### Ví dụ 7. Xét tính tăng, giảm của dãy số $(u_n)$, với $u_n = -2n + 5$.

**Giải**
Ta có
$$
u_{n+1} - u_n = [-2(n+1) + 5] - (-2n + 5) = (-2n + 3) + 2n - 5 = -2 < 0, \text{ tức là } u_{n+1} < u_n, \forall n \in \mathbb{N}^*.
$$

Vậy $(u_n)$ là dãy số giảm.
#### Lpolation tập 3. Xét tính tăng, giảm của dãy số $(u_n)$, với $u_n = \frac{1}{n+1}$.

#### HĐ5. NHận biết dãy số bị chặn

Cho dãy số $(u_n)$ với $u_n = \frac{n+1}{n}, \forall n \in \mathbb{N}^*$.
a) So sánh $u_n$ và 1.
b) So sánh $u_n$ và 2.
- Dãy số $(u_n)$ được gọi là **bị chặn trên** nếu tồn tại một số $M$ sao cho $u_n \le M$ với mọi $n \in \mathbb{N}^*$.
- Dãy số $(u_n)$ được gọi là **bị chặn dưới** nếu tồn tại một số $m$ sao cho $u_n \ge m$ với mọi $n \in \mathbb{N}^*$.
- Dãy số $(u_n)$ được gọi là **bị chặn** nếu nó vừa bị chặn trên vừa bị chặn dưới, tức là tồn tại các số $m, M$ sao cho $m \le u_n \le M$ với mọi $n \in \mathbb{N}^*$.
#### Ví dụ 8. Xét tính bị chặn của dãy số $(u_n)$, với $u_n = \frac{n-1}{n}$.

---
*45*

## Giải

Dãy số $(u_n)$ bị chặn trên, vì $u_n = \frac{n-1}{n} = 1 - \frac{1}{n} < 1, \forall n \in \mathbb{N}^*$.
Dãy số $(u_n)$ cũng bị chặn dưới, vì $u_n = \frac{n-1}{n} \ge 0, \forall n \in \mathbb{N}^*$.
Vậy dãy số $(u_n)$ bị chặn.
L induy tập 4. Xét tính bị chặn của dãy số $(u_n)$, với $u_n = 2n - 1$.
Vận dụng. Anh Thanh vừa được tuyển dụng vào một công ty công nghệ, được cam kết lương năm đâu sẽ là 200 triệu đồng và lương mỗi năm tiếp theo sẽ được tăng thêm 25 triệu đồng.
Gọi $s_n$ (triệu đồng) là lương vào năm thứ $n$ mà anh Thanh làm việc cho công ty đó. Khi đó ta có:
$$
s_1 = 200, s_n = s_{n-1} + 25 \text{ với } n \ge 2.
$$

a) Tính lương của anh Thanh vào năm thứ 5 làm việc cho công ty.
b) Chứng minh $(s_n)$ là dãy số tăng. Giải thích ý nghĩa thực tế của kết quả này.
## BÀI TẬP

2.1. Viết năm số hàng đâu và số hàng thứ 100 của các dãy số $(u_n)$ có số hàng tổng quát cho bởi:
a) $u_n = 3n - 2$;

b) $u_n = 3 \cdot 2^n$;

c) $u_n = \left(1 + \frac{1}{n}\right)^n$.

2.2. Dãy số $(u_n)$ cho bởi hệ thức truy hồi: $u_1 = 1, u_n = n \cdot u_{n-1}$ với $n \ge 2$.
a) Viết năm số hàng đâu của dãy số.
b) Dự đoán công thức số hàng tổng quát $u_n$.
2.3. Xét tính tăng, giảm của dãy số $(u_n)$, biết:
a) $u_n = 2n - 1$;

b) $u_n = -3n + 2$;

c) $u_n = \frac{(-1)^{n-1}}{2^n}$.

2.4. Trong các dãy số $(u_n)$ sau, dãy số nào bị chặn dưới, bị chặn trên, bị chặn?
a) $u_n = n - 1$;

b) $u_n = \frac{n+1}{n+2}$;

c) $u_n = \sin n$;

d) $u_n = (-1)^{n-1} n^2$.

2.5. Viết số hàng tổng quát của dãy số tăng gồm tất cả các số nguyên dương mà mỗi số hàng của nó:
a) Điều chia hết cho 3;
b) Khi chia cho 4 dư 1.
2.6. Ông An gửi tiết kiêm 100 triệu đồng kí hạn 1 tháng với lãi suất 6% một năm theo hình thức tính lãi kép. Số tiền (triệu đồng) của ông An thu được sau $n$ tháng được cho bởi công thức
$$
A_n = 100 \left(1 + \frac{0,06}{12}\right)^n.
$$

a) Tìm số tiền ông An nhận được sau tháng thứ nhất, sau tháng thứ hai.
b) Tìm số tiền ông An nhận được sau 1 năm.
---
*46*

