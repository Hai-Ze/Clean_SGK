# Bai 06 Cấp số cộng

================================================================================

- 2.7. Chị Hương vay trả góp một khoản tiền 100 triệu đồng và đồng ý trả dẫn 2 triệu đồng mỗi tháng với lãi suất 0,8% số tiền còn lại của mỗi tháng.
Gọi $A_n (n \in \mathbb{N})$ là số tiền còn nợ (triệu đồng) của figeing sau $n$ tháng.
- a) Tìm lần lượt $A_0, A_1, A_2, A_3, A_4, A_5, A_6$ để tính số tiền còn nợ của figeing sau 6 tháng.
- b) Dự đoán hệ thức truy hồi đối với dãy số ($A_n$).
## Em có biết?

## Dãy số Fibonacci

Fibonacci là nhà toán học nổi tiếng người Italia. Trong cuốn sách Liber Abaci (Sách tính) của ông, được viết năm 1202, có bài toán sau:
"Một đối thỏa (gồm một thỏa được và một thỏa cái) cứ mỗi tháng đề được một đối thỏa con (cùng gồm một thỏa được và thỏa cái); một đối thỏa con, khi tròn 2 tháng tuổi, sau mỗi tháng đề ra một đối thỏa con, và quá trình sinh nở cứ thế tiếp diễn. Hỏi sau $n$ tháng có bao nhiêu đối thỏa, nếu đâu năm (tháng Giêng) có một đối thỏa sơ sinh?"
Việc giải quyết bài toán nói trên dẫn đến việc nghiên cứu dãy số ($F_n$) cho bởi hệ thức truy hồi
$$
\begin{cases} F_1 = 1, F_2 = 1 \\ F_n = F_{n-1} + F_{n-2} (n \ge 3). \end{cases}
$$

> *Fibonacci (1170 – 1250)*

Dãy số này được gọi là dãy số Fibonacci và các số hạng của nó được gọi là các số Fibonacci.
Người ta chứng minh được rằng số hạng tổng quát của dãy Fibonacci cho bởi
$$
F_n = \frac{1}{\sqrt{5}} \left[ \left( \frac{1+\sqrt{5}}{2} \right)^n - \left( \frac{1-\sqrt{5}}{2} \right)^n \right].
$$

Dãy số Fibonacci có rất nhiều tính chất đẹp, chẳng hạn:
$$
1) F_n^2 = F_{n-1}F_{n+1} + (-1)^{n-1} \text{ với mọi } n \ge 2;
$$

$$
2) F_1 + F_3 + F_5 + \dots + F_{2n-1} = F_{2n} \text{ với mọi } n \ge 1;
$$

$$
3) F_n^2 + F_{n+1}^2 = F_{2n+1} \text{ với mọi } n \ge 1.
$$

Dãy số Fibonacci liên quan mật thiết với nhiều vấn đề của Toán học, Vật lí, Hội hoạ, Âm nhạc.
Các số Fibonacci xuất hiện ở khấp nơi trong thiên nhiên.
Hầu hết các bông hoa có số carnh hoa là một trong các số: $F_4, F_5, F_6, F_7, F_8, F_9, F_{10}, F_{11}$. Chẳng hạn, hoa loa kèn có 3 carnh, hoa mao lương vàng có 5 carnh, hoa cải ô rô thường có 8 carnh, hoa cúc vạn thọ có 13 carnh, hoa cúc Tây có 21 carnh, hoa cúc thường có 34, hoặc 55 hoặc 89 carnh.
---
*47*

Bài 6
CẤP SỐ CỘNG
## THUẬT NGỮ

- Cấp số cộng
- Công sai
- Số hạng tổng quát
- Tổng của $n$ số hạng đầu
## KIẾN THỨC, KĨ NĂNG

- NHận biết một dãy số là cấp số cộng.
- Giải thích công thức xác định số hạng tổng quát của cấp số cộng.
- Tính tổng của $n$ số hạng đâu của cấp số cộng.
- Giải quyết một số vấn đề thực tiễn gắn với cấp số cộng.
Một nhà hát có 25 hàng ghế với 16 ghế ở hàng thứ nhất, 18 ghế ở hàng thứ hai, 20 ghế ở hàng thứ ba và cứ tiếp tục theo quy luật đó, tức là hàng sau nhiều hơn hàng liền trước nó 2 ghế. Tính tổng số ghế của nhà hát đó.
## 1. ĐỊNH NGHĨA

## >> HĐ1. NHận biết cấp số cộng

Cho dãy số $(u_n)$ gồm tất cả các số tự nhiên lẻ, xếp theo thứ tự tăng dần.
- a) Viết năm số hạng đâu của dãy số.
- b) Dự đoán công thức biểu diễn số hạng $u_n$ theo số hạng $u_{n-1}$.
- **Cấp số cộng** là một dãy số (hữu hạn hay vô hạn), trong đó kể từ số hạng thứ hai, mỗi số hạng đều bằng số hạng đứng ngay trước nó cộng với một số không đổi $d$. Số $d$ được gọi là **công sai** của cấp số cộng.
- Cấp số cộng $(u_n)$ với công sai $d$ được cho bởi hệ thức truy hồi
$$
u_n = u_{n-1} + d \text{ với } n \ge 2.
$$

Dãy số không đổi $a, a, a, \dots$ có phải là một cấp số cộng không?
>> Ví dụ 1. Cho cấp số cộng $(u_n)$ có số hạng đâu $u_1 = 2$ và công sai $d = 3$. Hãy viết năm số hạng đâu của cấp số cộng này.
## Giải

Năm số hạng đâu của cấp số cộng này là:
$$
u_1 = 2, u_2 = u_1 + d = 2 + 3 = 5, u_3 = u_2 + d = 5 + 3 = 8,
$$

$$
u_4 = u_3 + d = 8 + 3 = 11, u_5 = u_4 + d = 11 + 3 = 14.
$$

---
*48*

- Ví dụ 2. Cho dãy số $(u_n)$ với $u_n = 5n - 1$. Chứng minh rằng $(u_n)$ là một cấp số cộng. Tìm số hạng đâu $u_1$ và công sai $d$ của nó.
Giải
Ta có $u_n - u_{n-1} = (5n-1) - [5(n-1)-1] = 5$, với mọi $n \ge 2$.
Do đó $(u_n)$ là cấp số cộng có số hạng đâu $u_1 = 5 \cdot 1 - 1 = 4$ và công sai $d = 5$.
Để chứng minh $(u_n)$ là một cấp số cộng, hãy chứng minh hiệu hai số hạng liên tiếp $u_n - u_{n-1}$ không đổi.
- L induy tập 1. Cho dãy số $(u_n)$ với $u_n = -2n + 3$. Chứng minh rằng $(u_n)$ là một cấp số cộng. Xác định số hạng đâu và công sai của cấp số cộng này.
## 2. SỐ HẠNG TỔNG QUÁT

- H02. Công thức số hạng tổng quát của cấp số cộng
Cho cấp số cộng $(u_n)$ với số hạng đâu $u_1$ và công sai $d$.
- a) Tính các số hạng $u_2, u_3, u_4, u_5$ theo $u_1$ và $d$.
- b) Dự đoán công thức tính số hạng tổng quát $u_n$ theo $u_1$ và $d$.
Nếu cấp số cộng $(u_n)$ có số hạng đâu $u_1$ và công sai $d$ thì số hạng tổng quát $u_n$ của nó được xác định theo công thức
$$
u_n = u_1 + (n-1)d.
$$

- Ví dụ 3. Tìm năm số hạng đâu và số hạng thứ 100 của cấp số cộng $(u_n)$: 10, 5, ...
Giải
Cấp số cộng này có số hạng đâu $u_1 = 10$ và công sai $d = -5$.
Do đó năm số hạng đâu là: 10, 5, 0, -5, -10.
Số hạng thứ 100 là $u_{100} = u_1 + (100-1)d = 10 + 99 \cdot (-5) = -485$.
- Ví dụ 4. Số hạng thứ 10 của một cấp số cộng $(u_n)$ bằng 48 và số hạng thứ 18 bằng 88. Tìm số hạng thứ 100 của cấp số cộng đó.
Giải
Giả sử $u_1$ là số hạng đâu và $d$ là công sai của cấp số cộng đó. Ta có:
$$
u_{10} = u_1 + 9d = 48
$$

$$
u_{18} = u_1 + 17d = 88.
$$

Giải hệ này ta được $u_1 = 3$ và $d = 5$.
Vậy số hạng thứ 100 của cấp số cộng này là $u_{100} = u_1 + 99d = 3 + 99 \cdot 5 = 498$.
- L induy tập 2. Cho dãy số $(u_n)$ với $u_n = 4n - 3$. Chứng minh rằng $(u_n)$ là một cấp số cộng. Xác định số hạng đâu $u_1$ và công sai $d$ của cấp số cộng này. Từ đó viết số hạng tổng quát $u_n$ dưới dạng $u_n = u_1 + (n-1)d$.
---
*49*

### 3. TỔNG $n$ SỐ HẠNG ĐẦU CỦA MỘT CẤP SỐ CỘNG

#### HĐ3. Xây dựng công thức tính tổng $n$ số hạng đâu của cấp số cộng

Cho cấp số cộng $(u_n)$ với số hạng đâu $u_1$ và công sai $d$.
Để tính tổng của $n$ số hạng đầu
$$
S_n = u_1 + u_2 + \dots + u_{n-1} + u_n,
$$

hãy lần lượt thực hiện các yêu cầu sau:
- a) Biểu diễn mỗi số hạng trong tổng $S_n$ theo số hạng đâu $u_1$ và công sai $d$.
- b) Viết $S_n$ theo thứ tự ngược lại: $S_n = u_n + u_{n-1} + \dots + u_2 + u_1$ và sử dụng kết quả ở phần a) để biểu diễn mỗi số hạng trong tổng này theo $u_1$ và $d$.
- c) Cộng từng vế hai đằng thức nhận được ở a), b), để tính $S_n$ theo $u_1$ và $d$.
Cho cấp số cộng $(u_n)$ với công sai $d$. Đặt $S_n = u_1 + u_2 + \dots + u_n$. Khi đó
$$
S_n = \frac{n}{2} [2u_1 + (n-1)d].
$$

Chú ý. Sử dụng công thức $u_n = u_1 + (n-1)d$, ta có thể viết tổng $S_n$ dưới dạng
$$
S_n = \frac{n(u_1 + u_n)}{2}.
$$

#### Ví dụ 5.

Giải. Số ghế ở mỗi hàng của nhà hát lập thành một cấp số cộng, gồm 25 số hạng, với số hạng đâu $u_1 = 16$ và công sai $d = 2$. Tổng các số hạng này là
$$
S_{25} = u_1 + u_2 + \dots + u_{25} = \frac{25}{2} [2u_1 + (25-1)d] = \frac{25}{2} [2 \cdot 16 + 24 \cdot 2] = 1000.
$$

Vậy nhà hát đó có tổng cộng 1 000 ghế.
#### Ví dụ 6.

Cấp số cộng này có số hạng đâu $u_1 = 2$ và công sai $d = 3$. Gọi $n$ là số các số hạng đâu của cấp số cộng cần lấy tổng, ta có
$$
345 = S_n = \frac{n}{2} [2u_1 + (n-1)d] = \frac{n}{2} [2 \cdot 2 + (n-1) \cdot 3] = \frac{n}{2} (3n + 1).
$$

Do đó $3n^2 + n - 690 = 0$. $3n^2 + n - 690 = 0$ $n = -\frac{230}{15}$ () $n = 15$.
Vậy phải lấy tổng của 15 số hạng đâu của cấp số cộng đã cho để được tổng bằng 345.
Vận dụng. Anh Nam được nhận vào làm việc ở một công ty về công nghệ với mức lương khởi điểm là 100 triệu đồng một năm. Công ty sẽ tăng thêm lương cho anh Nam mỗi năm là 20 triệu đồng. Tính tổng số tiền lương mà anh Nam nhận được sau 10 năm làm việc cho công ty đó.
---
*50*

