# Bai 07 Cấp số nhân

================================================================================

## Giải

Ta có $u_n - u_{n-1} = 4 - n - [4 - (n - 1)] = -1$, với mọi $n \ge 2$.
Do đó $(u_n)$ là cấp số cộng có số hàng đâu $u_1 = 3$ và công sai $d = -1$.
## Ví dụ 2. (Vận dụng tính chất của cấp số cộng)

Tìm $x$ sao cho $x + 3, 2x + 1$ và $5x + 2$ là ba số hàng liên tiếp của một cấp số cộng.
## Giải

Từ $x + 3, 2x + 1$ và $5x + 2$ là ba số hàng liên tiếp của một cấp số cộng, ta suy ra $(x + 3) + (5x + 2) = 2(2x + 1) \Leftrightarrow x = -\frac{3}{2}$.
Thử lại, ta có ba số tìm được là $\frac{3}{2}, -2, -\frac{11}{2}$ thoả mãn bài toán. Vì vậy $x = -\frac{3}{2}$.
## Ví dụ 3. (Vận dụng thực tiễn)

Một hội trường lớn có 35 ghế ở hàng đâu tiên, 37 ghế ở hàng thứ hai, 39 ghế ở hàng thứ ba và cứ tiếp tục theo quy luật như vậy. Có tất cả 27 hàng ghế. Hỏi hội trường đó có bao nhiêu ghế?
## Giải

Gọi $u_n$ là số ghế ở hàng thứ $n$. Vì hội trường lớn có 35 ghế ở hàng đâu tiên, 37 ghế ở hàng thứ hai, 39 ghế ở hàng thứ ba, ... nên dãy số $(u_n)$ lập thành cấp số cộng có $u_1 = 35$ và công sai $d = 2$. Suy ra tổng số ghế của hội trường với 27 hàng ghế là
$$
S_{27} = \frac{(2u_1 + 26d) \cdot 27}{2} = 1647 \text{ (ghế).}
$$

## C. BÀI TẬP

- 2.11. Mỗi dãy số $(u_n)$ sau có phải là một cấp số cộng hay không? Nếu có, hãy tìm số hàng đâu và công sai của nó:
- a) $u_n = 4 - 3n$;
- b) $u_n = n^2 + 1$;
- c) $u_n = 2n + 5$;
- d) $u_1 = 3, u_{n+1} = u_n + n$.
- 2.12. Số hàng thứ tám của một cấp số cộng là 75 và số hàng thứ hai mương là 39.
- a) Tìm số hàng đâu và công sai của cấp số cộng.
- b) Tìm hệ thức truy hồi cho cấp số cộng.
- c) Tìm công thức số hàng thứ $n$ của cấp số cộng.
- 2.13. Tổng 20 số hàng đâu của một cấp số cộng với công sai bằng 3 là 650. Tìm số hàng đâu của cấp số cộng này.
---
*36*

- 2.14. Find $x$ to $2x$, $3x + 2$ and $5x + 3$ are the numbers of rows in a pyramid.
- 2.15. The total of a bag of how many numbers of the first row of a pyramid of one level is 78 and the total of the last row is -4. Find the total of the pyramid.
- 2.16. One side of the pyramid is 2.4 m, the base is 1.2 m. The number of rows is 10 cm × 10 cm. Find the number of rows on each side. How many rows are needed to reach the top?
- 2.17. One pyramid with 30 levels. How many rows are needed?
- a) How many rows are needed for the top?
- b) How many rows are needed to build the pyramid?
- 2.18. How many rows of a pyramid are there in a 2040 square base?
- 2.19. If the number of rows of the pyramid is 35000, how many rows are needed to reach the top?
- 2.20. If $p, m$ and $q$ form a pyramid, tìm $m = \frac{p+q}{2}$. How many rows are needed?
- a) How many rows are needed to build a pyramid with 4 and 12 rows.
- b) How many rows are needed to build a pyramid with 16 and 91 rows.
## BÀI 7 CẤP SỐ NHÂN

## A. KIẾN THỨC CẦN NHỚ

- 1. A pyramid of $n$ rows has $n(n+1)/2$ numbers. How many rows are needed to reach the top?
---
*37*

- 2. Cấp số nhân $(u_n)$ với công bội $q$ được cho bởi hệ thức truy hồi
$$
u_n = u_{n-1} \cdot q \text{ với } n \ge 2.
$$

- 3. Nếu cấp số nhân $(u_n)$ có số hạng đâu $u_1$ và công bội $q$ thì số hạng tổng quát $u_n$ của nó được xác định bởi công thức
$$
u_n = u_1 \cdot q^{n-1} \text{ với } n \ge 2.
$$

- 4. Cho cấp số nhân $(u_n)$ với công bội $q \ne 1$. Đặt $S_n = u_1 + u_2 + ... + u_n$. Khi đó
$$
S_n = \frac{u_1(1-q^n)}{1-q}.
$$

## B. VÍ DỤ

### Ví dụ 1. (Nhận biết cấp số nhân)

Chứng tỏ rằng dãy số sau là cấp số nhân: $u_n = 3 \cdot 4^n$.
Tìm số hạng đâu và công bội của nó.
**Giải**
Với mọi $n \ge 2$, ta có $\frac{u_n}{u_{n-1}} = \frac{3 \cdot 4^n}{3 \cdot 4^{n-1}} = 4$,
tức là $u_n = 4u_{n-1}$ với mọi $n \ge 2$.
Vậy $(u_n)$ là một cấp số nhân với số hạng đâu $u_1 = 12$, công bội $q = 4$.
### Ví dụ 2. (Vận dụng tính chất của cấp số nhân)

Tìm $x$ để $x-1$, $x$ và $x+2$ là ba số hạng liên tiếp của một cấp số nhân.
**Giải**
Do $x-1$, $x$ và $x+2$ là ba số hạng liên tiếp của một cấp số nhân nên
$$
\frac{x}{x-1} = \frac{x+2}{x}.
$$

Do đó $x^2 = (x+2)(x-1)$, tức là $x = 2$.
Thử lại, ta có ba số tìm được là 1, 2, 4 thoả mãn bài toán. vậy $x = 2$.
### Ví dụ 3. (Vận dụng thực tế)

Ban đầu, một quả lắc đồng hồ dao động theo một cung tròn dài 46 cm (H. 2.1).
Sau mỗi lần đều liên tiếp, độ dài của cung tròn bằng 0,98 độ dài cung tròn ở ngay lần trước đó.
a) độ dài của cung tròn ở lần thứ 10 là bao nhiêu?
---
*38*

b) Sau 15 lần dao động, quả lắc sẽ đi được quăng đường tổng cộng là bao nhiêu?
(Kết quả tính theo centimét và làm tròn đến chữ số thập phân thứ hai).
Giải
Gọi $u_n$ là độ dài cung tròn ở lần thứ $n$ khi con lắc dao động. Do lần một, quả lắc đồng hồ dao động theo một cung tròn dài 46 cm, sau mỗi lần dao động liên tiếp, độ dài của cung tròn bằng 0,98 độ dài cung tròn ở ngay lần trước đó nên dãy số $(u_n)$ lập thành cấp số nhân có $u_1 = 46$ và công bội $q = 0,98$.
> *Hình 2.1*

a) độ dài của cung tròn ở lần thứ 10 là $u_{10} = u_1 q^9 = 46 \cdot 0,98^9 \approx 38,35$ (cm).
b) Sau 15 lần dao động, quả lắc sẽ đi được quăng đường tổng cộng là
$$
S_{15} = u_1 \frac{1-q^{15}}{1-q} = 46 \cdot \frac{1-0,98^{15}}{1-0,98} \approx 601,29 \text{ (cm).}
$$

## C. BÀI TẬP

- 2.21. Chứng minh rằng mỗi dãy số $(u_n)$ sau là một cấp số nhân. Hãy tìm số hạng đâu và công bội của nó.
a) $u_n = -3 \cdot \left(\frac{1}{2}\right)^n$;

b) $u_n = \frac{2^n}{3^{n-1}}$.

- 2.22. tìm số hạng thứ 10 của cấp số nhân 64, -32, 16, -8, ...
- 2.23. Cho một cấp số nhân với tất cả các số hạng đều dương. Số hạng thứ 4 của cấp số nhân là 125 và số hạng thứ 10 là $\frac{125}{64}$. tìm số hạng thứ 14 của cấp số nhân này.
- 2.24. tìm x sao cho $x, x+2, x+3$ là ba số hạng liên tiếp của một cấp số nhân.
- 2.25. Tính các tổng sau:
a) $1+4+16+64+...+4^9$;

b) $\frac{1}{3} + \frac{2}{3} + \frac{2^2}{3} + ... + \frac{2^{12}}{3}$.

- 2.26. Các bệnh truyền nhiễm có thể lây lan rất nhanh. Giả sử có năm người bị bệnh trong tuần đâu tiên của một đợt dịch, và mỗi người bị bệnh sẽ lây bệnh cho bốn người vào cuối tuần tiếp theo. Tính đến hết tuần thứ 10 của đợt dịch, có bao nhiêu người đã bị lây bởi căn bệnh này?
---
*39*

- 2.27. Nếu một kĩ sư được một công ty thuê với mức lương hằng năm là 180 triệu đồng và nhận được mức tăng lương hằng năm là 5%, thì mức lương của người kĩ sư đó là bao nhiêu khi bắt đâu năm thứ sáu làm việc cho công ty?
- 2.28. Để tích luỹ tiền cho việc học đại học của con, cô Hoa quyết định hằng tháng bỏ ra 500 nghìn đồng vào tài khoản tiết kiệm, được trả lãi 0,5% cộng dồn hằng tháng. Cô bắt đâu chương trình tích luỹ này khi con cô tròn 3 tuổi. Cô ấy sẽ tích luỹ được bao nhiêu tiền vào thời điểm gửi khoản tiền thứ 180? Lúc này con cô Hoa bao nhiêu tuổi?
- 2.29. Các cạnh của hình vuông ban đâu có chiều dài 16 cm. Một hình vuông mới được hình thành bằng cách nối các điểm giữa của các cạnh của hình vuông ban đâu và hai trong số các hình tam giác kết quả được tô màu (hình vẽ dưới). Nếu quá trình này được lặp lại năm lần nữa, hãy xác định tổng diện tích của vùng được tô màu.
- 2.30. Nếu $p, m$ và $q$ lập thành một cấp số nhân thì dễ thấy $m^2 = p \cdot q$. Số $m$ được gọi là trung bình nhân của $p$ và $q$. Cho hai số $p$ và $q$, nếu ta tìm được $k$ số khác $m_1, m_2, \dots, m_k$ sao cho $p, m_1, m_2, \dots, m_k, q$ lập thành một cấp số nhân, thì chúng ta nói rằng đã "chèn $k$ trung bình nhân vào giữa $p$ và $q$". Hãy: a) Chèn hai trung bình nhân vào giữa 3 và 24; b) Chèn ba trung bình nhân vào giữa 2,25 và 576.
## BÀI TẬP CUỐI CHƯƠNG II

## A. TRẮC NGHIỆM

- 2.31. Cho dãy số $(u_n)$ xác định bởi: $u_1 = 1, u_{n+1} = u_n + n$. Số hạng $u_4$ là A. 5. B. 6. C. 7. D. 10.
- 2.32. Hãy chọn dãy số bị chặn trong các dãy số $(u_n)$ sau:
- A. $u_n = 1 - n^2$.
- B. $u_n = 2^n$.
- C. $u_n = n \sin n$.
- D. $u_n = \frac{2-n}{n+1}$.
---
*40*

- 2.33. Hãy chọn dãy số tăng trong các dãy số $(u_n)$ sau:
- A. $u_n = -2n + 1$.
- B. $u_n = n^2 - n + 1$.
- C. $u_n = (-1)^n 2^n$.
- D. $u_n = 1 + \sin n$.
- 2.34. Cho dãy số $u_n = 2020 \sin \frac{n\pi}{2} + 2021 \cos \frac{n\pi}{3}$. Mệnh nào dưới đây là đúng?
- A. $u_{n+6} = u_n$.
- B. $u_{n+9} = u_n$.
- C. $u_{n+4} = u_n$.
- D. $u_{n+12} = u_n$.
- 2.35. Chọn cấp số cộng trong các dãy số $(u_n)$ sau:
- A. $u_n = 3^n + 2$.
- B. $u_n = \frac{3}{n} + 1$.
- C. $u_n = 3n$.
- D. $u_1 = 1, u_{n+1} = u_n + n$.
- 2.36. Cho cấp số cộng với $u_1 = -2, u_9 = 22$. Tổng của 50 số hàng đâu của cấp số cộng này là
- A. 3 570.
- B. 3 575.
- C. 3 576.
- D. 3 580.
- 2.37. Chọn cấp số nhân trong các dãy số $(u_n)$ sau:
- A. $u_n = 2n$.
- B. $u_n = \frac{2}{n}$.
- C. $u_n = 2^n$.
- D. $u_1 = 1, u_{n+1} = nu_n$.
- 2.38. Tổng $1 + \frac{1}{2} + \frac{1}{2^2} + \dots + \frac{1}{2^n}$ bằng
- A. $2 + \frac{1}{2^n}$.
- B. $2 - \frac{1}{2^{n-1}}$.
- C. $2 - \frac{1}{2^{n+1}}$.
- D. $2 - \frac{1}{2^n}$.
- 2.39. Có bao nhiêu cấp số nhân có năm số hàng mà tổng của năm số hàng đó là 31 và tích của chúng là 1 024?
- A. 1.
- B. 2.
- C. 3.
- D. 4.
- 2.40. Ông Trung có 100 triệu đồng gửi tiết kiêm vào ngân hàng theo thể thức lãi kép kì hạn 6 tháng với lãi suất 8% một năm. Giả sử lãi suất không thay đổi. Hỏi sau 3 năm số tiền trong tài khoản tiết kiêm của ông Trung gần nhất với số nào sau đây?
- A. 126 532 000 đồng.
- B. 158 687 000 đồng.
- C. 125 971 000 đồng.
- D. 112 486 000 đồng.
- 2.41. Một du khách vào trường đưa ngựa xem đưa ngựa và đặt cược chọn con thẳng cuộc. Nếu chọn đúng con thẳng cuộc thì sẽ nhận được số tiền cấp đối
---
*41*

số tiền đặt cược, còn nếu chọn sai thì sẽ mất số tiền đặt cược. Người du khách đó lần đâu tiên đặt 20 000 đồng, mỗi lần sau tiền đặt cấp đối tiền đặt lần trước. Người đó thua 9 lần liên tiếp và thắng ở lần thứ 10. Hỏi du khách đó thắng hay thua bao nhiêu?
- A. Thắng 20 000 đồng.
- B. Hoà vốn.
- C. Thua 20 000 đồng.
- D. Thua 40 000 đồng.
- 2.42. Ba số phân biệt có tổng là 217 có thể coi là các số hàng liên tiếp của một cấp số nhân, cũng có thể coi là số hàng thứ 2, thứ 9, thứ 44 của một cấp số cộng. Hỏi phải lấy bao nhiêu số hàng đâu của cấp số cộng này để tổng của chúng bằng 210?
- A. 40.
- B. 30.
- C. 20.
- D. 10.
## B. TỰ LUẬN

- 2.43. Trong các dãy số $(u_n)$ dưới đây, dãy số nào là cấp số cộng, dãy số nào là cấp số nhân? Nếu dãy số là cấp số cộng hoặc cấp số nhân, hãy xác định công sai hoặc công bội của nó.
a) $u_1 = 2, u_{n+1} = u_n + n$;

b) $u_n = 6n + 3$;

c) $u_1 = 1, u_{n+1} = n \cdot u_n$;

d) $u_n = 3 \cdot 5^n$.

- 2.44. Chứng minh rằng:
- a) Nếu $a_1, a_2, a_3, \dots$ và $b_1, b_2, b_3, \dots$ là hai cấp số cộng thì $a_1 + b_1, a_2 + b_2, a_3 + b_3, \dots$ cũng là cấp số cộng.
- b) Nếu $a_1, a_2, a_3, \dots$ và $b_1, b_2, b_3, \dots$ là hai cấp số nhân thì $a_1b_1, a_2b_2, a_3b_3, \dots$ cũng là cấp số nhân.
- 2.45. Một con chó con nặng 0,4 kg khi mới sinh và sau mỗi tuần tuổi khối lượng của nó tăng thêm 24%. Giả sử $u_n$ (kg) là khối lượng của con chó vào cuối tuần tuổi thứ $n$.
- a) Viết lần lượt các công thức tính $u_2, u_3$. Từ đó dự đoán công thức của $u_n$.
- b) Con chó nặng bao nhiêu kilôgam khi được sáu tuần tuổi?
- 2.46. Bác Hưng quyết định tham gia một chương trình bơi lội để duy trì sức khoẻ. Bác bắt đâu bằng cách bơi 10 phút vào ngày đâu tiên, sau đó thêm 2 phút mỗi ngày sau đó.
- a) Tìm công thức truy hồi cho số phút $T_n$ mà bác ấy bơi vào ngày thứ $n$ của chương trình.
- b) Tìm sáu số hàng đâu của dãy số $T_n$.
- c) Tìm công thức tổng quát của dãy số $(T_n)$.
---
*42*

