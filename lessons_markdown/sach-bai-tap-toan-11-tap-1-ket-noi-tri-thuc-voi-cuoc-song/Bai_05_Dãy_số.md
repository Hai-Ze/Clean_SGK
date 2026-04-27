# Bai 05 Dãy số

================================================================================

CHƯƠNG II DÃY SỐ. CẤP SỐ CỘNG VÀ CẤP SỐ NHÂN
## BÀI 5 DÃY SỐ

## A. KIẾN THỨC CẦN NHỚ

- 1. Mỗi hàm số $u$ xác định trên tập các số nguyên dương $\mathbb{N}^*$ được gọi là một dãy số vô hạn (gọi tắt là dãy số), kí hiệu là $u = u(n)$.
Ta thường viết $u_n$ thay cho $u(n)$ và kí hiệu dãy số $u = u(n)$ bởi $(u_n)$, do đó dãy số $(u_n)$ được viết dưới dạng khai triển $u_1, u_2, \dots, u_n, \dots$. Số $u_1$ gọi là số hạng đầu, $u_n$ là số hạng thứ $n$ và gọi là số hạng tổng quát của dãy số.
- 2. Mỗi hàm số $u$ xác định trên tập $M = \{1; 2; 3; \dots; m\}$ với $m \in \mathbb{N}^*$ được gọi là một dãy số hữu hạn.
Dạng khai triển của dãy số hữu hạn là $u_1, u_2, \dots, u_m$. Số $u_1$ gọi là số hạng đầu, $u_m$ là số hạng cuối.
- 3. Một dãy số có thể cho bằng:
- Liệt kê các số hạng (chỉ dùng cho các dãy hữu hạn và có ít số hạng);
- Công thức của số hạng tổng quát;
- Phương pháp mô tả;
- Phương pháp truy hồi.
- 4. Dãy số $(u_n)$ được gọi là dãy số tăng nếu ta có $u_{n+1} > u_n$ với mọi $n \in \mathbb{N}^*$.
Dãy số $(u_n)$ được gọi là dãy số giảm nếu ta có $u_{n+1} < u_n$ với mọi $n \in \mathbb{N}^*$.
- 5. Dãy số $(u_n)$ được gọi là bị chặn trên nếu tồn tại một số $M$ sao cho
$$
u_n \le M \text{ với mọi } n \in \mathbb{N}^*.
$$

Dãy số $(u_n)$ được gọi là bị chặn dưới nếu tồn tại một số $m$ sao cho
---
*31*

$$
u_n \geq m \text{ với mọi } n \in \mathbb{N}^*.
$$

Dãy số $(u_n)$ được gọi là bị chặn nếu nó vừa bị chặn trên vừa bị chặn dưới, tức là tồn tại các số $m, M$ sao cho
$$
m \leq u_n \leq M \text{ với mọi } n \in \mathbb{N}^*.
$$

## B. VÍ DỤ

### Ví dụ 1. (Xác định dãy số)

Viết năm số hạng đâu tiên của mỗi dãy số $(u_n)$ sau:
a) $u_n = (-1)^{n+1} n^2$;

b) $u_1 = 1, u_2 = 2, u_n = u_{n-1} \cdot u_{n-2} \ (n \geq 3)$.

Giải
a) Thay lần lượt $n = 1, 2, 3, 4, 5$ vào công thức của $u_n$ ta có:
$$
u_1 = (-1)^2 \cdot 1^2 = 1; \ u_2 = (-1)^3 \cdot 2^2 = -4; \ u_3 = (-1)^4 \cdot 3^2 = 9;
$$

$$
u_4 = (-1)^5 \cdot 4^2 = -16; \ u_5 = (-1)^6 \cdot 5^2 = 25.
$$

b) Thay lần lượt $n = 3, 4, 5$ vào công thức của $u_n$ ta có:
$$
u_1 = 1; \ u_2 = 2; \ u_3 = u_1 \cdot u_2 = 2; \ u_4 = u_2 \cdot u_3 = 4; \ u_5 = u_3 \cdot u_4 = 8.
$$

### Ví dụ 2. (Xác định tính tăng, giảm, bị chặn của dãy số)

Xét tính tăng, giảm và tính bị chặn của dãy số $(u_n)$ với $u_n = \frac{1-n}{n+1}$.
Giải
Ta có
$$
\begin{aligned} u_{n+1} - u_n &= \frac{1-(n+1)}{n+2} - \frac{1-n}{n+1} = -\frac{n}{n+2} - \frac{1-n}{n+1} \\ &= \frac{-n(n+1) - (1-n)(n+2)}{(n+2)(n+1)} = -\frac{2}{(n+2)(n+1)} < 0, \forall n \geq 1. \end{aligned}
$$

Do đó $(u_n)$ là dãy số giảm.
Do $u_n = \frac{1-n}{n+1} = \frac{-(n+1)+2}{n+1} = -1 + \frac{2}{n+1} > -1, \forall n \geq 1$, nên dãy $(u_n)$ bị chặn dưới.
Dãy $(u_n)$ cũng bị chặn trên vì $u_n = -1 + \frac{2}{n+1} \leq -1 + \frac{2}{1+1} = 0, \forall n \geq 1$.
Do đó $(u_n)$ là dãy số bị chặn.
---
*32*

### Ví dụ 3. (Vận dụng thực tiễn)

Bác Hưng để 10 triệu đồng trong tài khoản ngân hàng. Vào cuối mỗi năm, ngân hàng trả lãi 3% vào tài khoản của bác ấy, nhưng sau đó sẽ tính phí duy trì tài khoản hằng năm là 120 nghìn đồng.
a) Gọi $A_0$ là số tiền bác Hưng đã gửi. Viết công thức tính lần lượt $A_1, A_2, A_3$. Từ đó dự đoán hệ thức truy hồi cho số dư $A_n$ (tính theo đơn vị đồng) trong tài khoản của bác Hưng vào cuối năm thứ $n$.
b) Tìm số dư trong tài khoản của bác Hưng sau 4 năm.
####

a) Vào cuối năm thứ nhất, số tiền trong tài khoản của bác Hưng là
$$
A_1 = A_0(1 + 3\%) - 120\,000 = 1,03A_0 - 120\,000 \text{ (đồng).}
$$

Vào cuối năm thứ hai, số tiền trong tài khoản của bác Hưng là
$$
A_2 = A_1(1 + 3\%) - 120\,000 = 1,03A_1 - 120\,000 \text{ (đồng).}
$$

Vào cuối năm thứ ba, số tiền trong tài khoản của bác Hưng là
$$
A_3 = A_2(1 + 3\%) - 120\,000 = 1,03A_2 - 120\,000 \text{ (đồng).}
$$

Tương tự, vào cuối năm thứ $n$ ($n \ge 1$), số tiền trong tài khoản của bác Hưng là
$$
A_n = A_{n-1}(1 + 3\%) - 120\,000 = 1,03A_{n-1} - 120\,000 \text{ (đồng).}
$$

b) Ta tính lần lượt $A_1, A_2, A_3, A_4$:
$$
A_1 = 10\,180\,000;
$$

$$
A_2 = 10\,365\,400;
$$

$$
A_3 = 10\,556\,362;
$$

$$
A_4 = 10\,753\,053.
$$

Như vậy, số dư trong tài khoản của bác Hưng sau 4 năm là 10 753 053 đồng.
## C. BÀI TẬP

2.1. Viết năm số hạng đâu tiên của mỗi dãy số $(u_n)$ sau:
a) $u_n = (-1)^{n-1} \frac{n}{2n-1}$;

b) $u_1 = 1, u_n = n - u_{n-1} \ (n \ge 2)$.

2.2. Xét tính tăng, giảm của mỗi dãy số sau:
a) $u_n = n^2 + n + 1$;

b) $u_n = \frac{2n + 5}{n + 2}$;

c) $u_n = \frac{(-1)^{n-1}}{n^2 + 1}$.

2.3. Xét tính bị quotes của các dãy số sau:
a) $u_n = \frac{n}{2n + 1}$;

b) $u_n = n^2 + n - 1$;

c) $u_n = -n^2 + 1$.

---
*33*

