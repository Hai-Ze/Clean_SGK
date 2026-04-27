# Bai 04 Nhị thức Newton

================================================================================

cùng màu. Bây giờ, thay vì bỏ con mèo $M_{k+1}$, ta bỏ con mèo $M_1$ để có đàn mèo gồm $k$ con là $M_2, M_3, \dots, M_{k+1}$. Vẫn theo giả thiết quy nạp thì các con mèo $M_2, M_3, \dots, M_{k+1}$ có cùng màu. Cuối cùng, đưa con mèo $M_1$ trở lại đàn để có đàn mèo ban đầu. Theo các lập luận trên: các con mèo $M_1, M_2, \dots, M_k$ có cùng màu và các con mèo $M_2, M_3, \dots, M_{k+1}$ có cùng màu. Từ đó suy ra tất cả các con mèo $M_1, M_2, \dots, M_{k+1}$ đều có cùng màu.
Vậy, theo nguyên lí quy nạp thì $P(n)$ đúng với mọi số nguyên dương $n$. Nói riêng, nếu gọi $N$ là số mèo hiện tại trên Trái Đất thì việc $P(N)$ đúng cho thấy tất cả các con mèo (trên Trái Đất) đều có cùng màu!
Tất nhiên là ta có thể tìm được các con mèo khác màu nhau! Theo em thì “lập luận” trên đây sai ở chỗ nào?
## Em có biết?

- Phương pháp lập luận bằng quy nạp không phải là một phát minh của một cá nhân tại một thời điểm cố định nào. Người ta cho rằng các nhà toán học Hy Lạp đã biết tới nguyên lí quy nạp, nhưng không thật sự rõ ràng.
- Lập luận bằng quy nạp lần đâu tiên xuất hiện một cách tường minh trong cuốn sách *Arithmeticorum Libri Duo* năm 1575 của nhà toán học và thiên văn học người Ý Francesco Maurolico (1494 – 1575).
- Nhà toán học người Anh John Wallis (1616 – 1703) được coi là người đâu tiên sử dụng thuật ngữ *quy nạp*.
KẾT NỐI TRI THỨC VỚI CUỘC SỐNG
---
*31*

Bài 4
NHỊ THỨC NEWTON
## Thuật ngữ

- Tam giác Pascal
- Hệ số
- Nhị thức Newton
## Kiến thức, kĩ năng

- Xác định các hệ số trong khai triển nhị thức Newton thông qua tam giác Pascal.
- Khai triển nhị thức Newton $(a + b)^n$ bằng cách sử dụng tam giác Pascal hoặc sử dụng công thức tổ hợp.
- Xác định hệ số của $x^k$ trong khai triển $(ax + b)^n$ thành đa thức.
Quan sát các khai triển nhị thức Newton sau:
$$
\begin{aligned} (a + b)^0 &= 1 \\ (a + b)^1 &= 1a + 1b \\ (a + b)^2 &= 1a^2 + 2ab + 1b^2 \\ (a + b)^3 &= 1a^3 + 3a^2b + 3ab^2 + 1b^3 \\ (a + b)^4 &= 1a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + 1b^4 \\ (a + b)^5 &= 1a^5 + 5a^4b + 10a^3b^2 + 10a^2b^3 + 5ab^4 + 1b^5 \end{aligned}
$$

Các hệ số trong khai triển của $(a + b)^n$ tạo thành tam giác như ở hình trên. Có thể xác định được một hàng bất kì của tam giác này và do đó tính được các hệ số hay không?
## 1. TAM GIÁC PASCAL

### HĐ1. Khai triển $(a + b)^n$, $n \in \{1; 2; 3; 4; 5\}$
Trong Barb 25 SGK Toán 10 (bộ sách Kết nối tri thức với cuộc sống), ta đã biết:
$$
(a + b)^1 = a + b
$$

$$
(a + b)^2 = a^2 + 2ab + b^2
$$

$$
(a + b)^3 = a^3 + 3a^2b + 3ab^2 + b^3
$$

$$
(a + b)^4 = a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4
$$

$$
(a + b)^5 = a^5 + 5a^4b + 10a^3b^2 + 10a^2b^3 + 5ab^4 + b^5
$$

Với $n \in \{1; 2; 3; 4; 5\}$, trong khai triển của mỗi nhị thức $(a + b)^n$:
- a) Có bao nhiêu số hạng?
- b) Tổng số của $a$ và $b$ trong mỗi số hạng bằng bao nhiêu?
- c) Số của $a$ và $b$ thay đổi thế nào khi chuyển từ số hạng này đến số hạng tiếp theo, tính từ trái sang phải?
---
*32*

Trong khai triển của $(a + b)^n$ (với $n = 1, 2, 3, 4, 5$):
- 1. Có $n + 1$ số hạng, số hạng đâu tiên là $a^n$ và số hạng cuối cùng là $b^n$.
- 2. Tổng số mũ của $a$ và $b$ trong mỗi số hạng đều bằng $n$.
- 3. Số mũ của $a$ giảm 1 đơn vị và số mũ của $b$ tăng 1 đơn vị khi chuyển từ số hạng này đến số hạng tiếp theo, tính từ trái sang phải.
Từ những quan sát này ta có thể dự đoán, chẳng hạn:
$$
(a + b)^6 = a^6 + ?a^5b + ?a^4b^2 + ?a^3b^3 + ?a^2b^4 + ?ab^5 + b^6.
$$

Ở đây dấu “?” để chỉ các hệ số chưa biết. Để hoàn thành khai triển, ta cần xác định các hệ số này.
## HĐ2. Tam giác Pascal

Viết các hệ số của khai triển $(a + b)^n$ với một số giá trị đâu tiên của $n$, trong bảng tam giác sau đây, gọi là tam giác Pascal
Hàng đâu quy ước gọi là hàng 0. Hàng $n$ ứng với các hệ số trong khai triển nhị thức $(a + b)^n$.
Trong tam giác Pascal:
Mại số (khác 1) đều là tổng của hai số ở ngay phía trên nó.
Từ tính chất này ta có thể tìm bất kì hàng nào của tam giác Pascal từ hàng ở ngay phía trên nó. Chẳng hạn ta có thể tìm hàng 6 từ hàng 5 như sau:
$$
\begin{array}{l} (a + b)^5 \\ (a + b)^6 \end{array} \quad \begin{array}{ccccccccc} 1 & 5 & 10 & 10 & 5 & 1 \\ 1 & 6 & 15 & 20 & 15 & 6 & 1 \end{array} \quad \rightarrow 1 + 5 = 6, 5 + 10 = 15, 10 + 10 = 20
$$

Tìm các hàng 7 và 8 của tam giác Pascal.
## Ví dụ 1. Sử dụng tam giác Pascal viết khai triển của $(a + b)^6$.

Giải
Khai triển của $(a + b)^6$ có dạng
$$
(a + b)^6 = a^6 + ?a^5b + ?a^4b^2 + ?a^3b^3 + ?a^2b^4 + ?ab^5 + b^6.
$$

Các hệ số trong khai triển này là các hệ số ở hàng 6 của tam giác Pascal. Do đó ta có ngay
$$
(a + b)^6 = a^6 + 6a^5b + 15a^4b^2 + 20a^3b^3 + 15a^2b^4 + 6ab^5 + b^6.
$$

---
*33*

### Ví dụ 2. Sử dụng tam giác Pascal viết khai triển của $(3 - 2x)^5$.

####

Ta viết khai triển của $(a + b)^5$ rồi sau đó thay $a = 3$, $b = -2x$ vào khai triển nhận được.
Dựa vào hàng 5 của tam giác Pascal, ta có
$$
(a + b)^5 = a^5 + 5a^4b + 10a^3b^2 + 10a^2b^3 + 5ab^4 + b^5.
$$

Với $a = 3$, $b = -2x$, ta được
$$
\begin{aligned} (3 - 2x)^5 &= 3^5 + 5 \cdot 3^4 (-2x) + 10 \cdot 3^3 (-2x)^2 + 10 \cdot 3^2 (-2x)^3 + 5 \cdot 3 (-2x)^4 + (-2x)^5 \\ &= 243 - 810x + 1080x^2 - 720x^3 + 240x^4 - 32x^5. \end{aligned}
$$

### Luyên tập 1. a) Sử dụng tam giác Pascal viết khai triển của $(a + b)^7$.

b) Sử dụng tam giác Pascal viết khai triển của $(2x - 1)^4$.
Dưới đây ta sẽ xây dựng công thức cho phép xác định trực tiếp hệ số bất kì trong khai triển $(a + b)^n$.
### HĐ3. Tính chất của các số $C_n^k$

a) Quan sát ba dòng đầu, hoàn thành tiếp hai dòng cuối theo mẫu:
$$
(a + b)^1 = a + b = C_1^0 a + C_1^1 b
$$

$$
(a + b)^2 = a^2 + 2ab + b^2 = C_2^0 a^2 + C_2^1 ab + C_2^2 b^2
$$

$$
(a + b)^3 = a^3 + 3a^2b + 3ab^2 + b^3 = C_3^0 a^3 + C_3^1 a^2b + C_3^2 ab + C_3^3 b^3
$$

$$
(a + b)^4 = a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4 = \dots
$$

$$
(a + b)^5 = a^5 + 5a^4b + 10a^3b^2 + 10a^2b^3 + 5ab^4 + b^5 = \dots
$$

Nhận xét rằng các hệ số khai triển của hai số hạng cách đều số hạng đâu và số hạng cuối luôn bằng nhau. Hãy so sánh, chẳng hạn, $C_4^1$ và $C_4^3$, $C_5^2$ và $C_5^3$. Từ đó hãy dự đoán hệ thức giữa $C_n^k$ và $C_n^{n-k}$ ($0 \le k \le n$).
b) Dựa vào kết quả của HĐ3a, ta có thể viết những hàng đâu của tam giác Pascal dưới dạng:
Từ tính chất của tam giác Pascal, hãy so sánh $C_1^0 + C_1^1$ và $C_2^1$, $C_2^0 + C_2^1$ và $C_3^1$, ... Từ đó hãy dự đoán hệ thức giữa $C_{n-1}^{k-1} + C_{n-1}^k$ và $C_n^k$.
---
*34*

Tính chất của các số $C_n^k$:
$$
\bullet C_n^k = C_n^{n-k} \quad (0 \le k \le n) \text{ (Tính chất đối xứng).}
$$

$$
\bullet C_{n-1}^{k-1} + C_{n-1}^k = C_n^k \quad (1 \le k \le n) \text{ (Hệ thức Pascal).}
$$

Hãy chứng minh các công thức trên bằng cách sử dụng công thức tính số các tổ hợp.
## 2. CÔNG THỨC NHỊ THỨC NEWTON

- HĐ4. Quan sát khai triển nhị thức của $(a+b)^n$ với $n \in \{1; 2; 3; 4; 5\}$ ở HĐ3, hãy dự đoán công thức khai triển trong trường hợp tổng quát.
$$
(a + b)^n = C_n^0 a^n + C_n^1 a^{n-1} b + \dots + C_n^{n-1} ab^{n-1} + C_n^n b^n. \quad (1)
$$

Chứng minh
Ta chứng minh (1) bằng quy nạp theo $n$.
- Khi $n = 1$, ta có
$$
(a + b)^1 = a + b = C_1^0 a + C_1^1 b.
$$

Vậy công thức (1) đúng khi $n = 1$.
- Với giả thiết (1) là đúng với $n = m$, tức là ta có
$$
(a + b)^m = C_m^0 a^m + C_m^1 a^{m-1} b + \dots + C_m^{m-1} ab^{m-1} + C_m^m b^m.
$$

Ta sẽ chứng minh rằng (1) cũng đúng khi $n = m + 1$, tức là
$$
(a + b)^{m+1} = C_{m+1}^0 a^{m+1} + C_{m+1}^1 a^m b + \dots + C_{m+1}^m ab^m + C_{m+1}^{m+1} b^{m+1}. \quad (2)
$$

Thật vậy, ta có
$$
\begin{aligned} (a + b)^{m+1} &= (a + b)^m (a + b) \\ &= (C_m^0 a^m + C_m^1 a^{m-1} b + \dots + C_m^k a^{m-k} b^k + \dots + C_m^{m-1} ab^{m-1} + C_m^m b^m) (a + b) \\ &= (C_m^0 a^m + C_m^1 a^{m-1} b + \dots + C_m^k a^{m-k} b^k + \dots + C_m^{m-1} ab^{m-1} + C_m^m b^m) a + \\ &\quad + (C_m^0 a^m + C_m^1 a^{m-1} b + \dots + C_m^k a^{m-k} b^k + \dots + C_m^{m-1} ab^{m-1} + C_m^m b^m) b \\ &= C_m^0 a^{m+1} + (C_m^1 + C_m^0) a^m b + \dots + (C_m^k + C_m^{k-1}) a^{m+1-k} b^k + \dots + (C_m^m + C_m^{m-1}) ab^m + C_m^m b^{m+1}. \end{aligned}
$$

Vì $C_m^0 = 1 = C_{m+1}^0$, $C_m^m = 1 = C_{m+1}^{m+1}$, $C_m^k + C_m^{k-1} = C_{m+1}^k$, nên ta có (2).
Vậy công thức nhị thức Newton là đúng với mọi số nguyên dương $n$.
Chú ý. Số hạng thứ $(k + 1)$ trong khai triển của $(a + b)^n$ thành dạng (1) là $T_{k+1} = C_n^k a^{n-k} b^k$.
Ví dụ 3. Viết khai triển nhị thức Newton $(a + b)^6$.
Giải
Ta có
$$
\begin{aligned} (a + b)^6 &= C_6^0 a^6 + C_6^1 a^5 b + C_6^2 a^4 b^2 + C_6^3 a^3 b^3 + C_6^4 a^2 b^4 + C_6^5 ab^5 + C_6^6 b^6 \\ &= a^6 + 6a^5 b + 15a^4 b^2 + 20a^3 b^3 + 15a^2 b^4 + 6ab^5 + b^6. \end{aligned}
$$

Như vậy, ta tìm lại được kết quả của Ví dụ 1, nhưng bằng phương pháp khác.
---
*35*

Chú ý. Vì $C_6^k = C_6^{6-k}$ ($0 \le k \le 6$) nên ta chỉ cần tính $C_6^0, C_6^1, C_6^2, C_6^3$ và dùng tính chất này để suy ra $C_6^4, C_6^5, C_6^6$.
### Ví dụ 4. Khai triển biểu thức $(3x - 2)^4$.

Giải
Theo công thức nhị thức Newton, ta có
$$
\begin{aligned} (3x - 2)^4 &= C_4^0(3x)^4 + C_4^1(3x)^3(-2) + C_4^2(3x)^2(-2)^2 + C_4^3(3x)(-2)^3 + C_4^4(-2)^4 \\ &= 81x^4 - 216x^3 + 216x^2 - 96x + 16. \end{aligned}
$$

### L induy tập 2. Khai triển $(x - 2y)^6$.

Số hạng chứa $x^k$ trong khai triển của $(ax + b)^n$ là $C_n^{n-k}(ax)^k b^{n-k}$ hay $C_n^{n-k}a^k b^{n-k}x^k$. Do đó, hệ số của $x^k$ trong khai triển của $(ax + b)^n$ là $C_n^{n-k}a^k b^{n-k}$.
### Ví dụ 5. Tìm hệ số của $x^4$ trong khai triển của $(x + 2)^{10}$.

Giải. Số hạng chứa $x^k$ trong khai triển của $(x + 2)^{10}$ là $C_{10}^{10-k}x^k 2^{10-k}$.
Số hạng chứa $x^4$ ứng với $k = 4$, tức là số hạng $C_{10}^6 x^4 2^6$ hay $13\,440x^4$.
Vậy hệ số của $x^4$ trong khai triển của $(x + 2)^{10}$ là $13\,440$.
### L induy tập 3. Tìm hệ số của $x^7$ trong khai triển thành đa thức của $(2 - 3x)^{10}$.

### Ví dụ 6. Tìm số nguyên dương $n$ thoả mãn

$$
C_n^0 3^n + C_n^1 3^{n-1} + \dots + C_n^{n-1} 3 + C_n^n = 64.
$$

Giải. nhận thấy về trái của đăng thức trên có chứa các luỹ thua của 3 nên áp dụng khai triển nhị thức Newton cho $(x + 3)^n$ ta được
$$
(x + 3)^n = C_n^0 3^n + C_n^1 3^{n-1}x + \dots + C_n^{n-1} 3x^{n-1} + C_n^n x^n.
$$

Cho $x = 1$ ta được
$$
4^n = (1 + 3)^n = C_n^0 3^n + C_n^1 3^{n-1} + \dots + C_n^{n-1} 3 + C_n^n = 64 = 4^3.
$$

Vậy số nguyên dương cần tìm là $n = 3$.
### Vận dụng (Số các tập con của tập hợp có $n$ phần tử)

- a) Viết khai triển nhị thức Newton của $(1 + x)^n$.
- b) Cho $x = 1$ trong khai triển ở câu a), viết đăng thức nhận được. giải thích ý nghĩa của đăng thức này với lưu ý rằng $C_n^k$ ($0 \le k \le n$) chính là số tập con gồm $k$ phần tử của một tập hợp có $n$ phần tử.
- c) Tương tự, cho $x = -1$ trong khai triển ở câu a), viết đăng thức nhận được. giải thích ý nghĩa của đăng thức này.
---
*36*

## BÀI TẬP

2.9. Sử dụng tam giác Pascal, viết khai triển:
a) $(x - 1)^5$;

b) $(2x - 3y)^4$.

2.10. Viết khai triển theo nhị thức Newton:
a) $(x + y)^6$;

b) $(1 - 2x)^5$.

2.11. Tìm hệ số của $x^8$ trong khai triển của $(2x + 3)^{10}$.
2.12. Biết hệ số của $x^2$ trong khai triển của $(1 - 3x)^n$ là 90. Tìm $n$.
2.13. Từ khai triển biểu thức $(3x - 5)^4$ thành đa thức, hãy tính tổng các hệ số của đa thức nhận được.
2.14. Tìm hệ số của $x^5$ trong khai triển thành đa thức của biểu thức
$$
x(1 - 2x)^5 + x^2(1 + 3x)^{10}.
$$

2.15. Tính tổng sau đây:
$$
C_{2021}^{0} - 2C_{2021}^{1} + 2^{2}C_{2021}^{2} - 2^{3}C_{2021}^{3} + \dots - 2^{2021}C_{2021}^{2021}.
$$

2.16. Tìm số tự nhiên $n$ thoả mãn
$$
C_{2n}^{0} + C_{2n}^{2} + C_{2n}^{4} + \dots + C_{2n}^{2n} = 2^{2021}.
$$

2.17. Tìm số nguyên dương $n$ sao cho
$$
C_{n}^{0} + 2C_{n}^{1} + 4C_{n}^{2} + \dots + 2^{n}C_{n}^{n} = 243.
$$

2.18. Biết rằng $(2 + x)^{100} = a_0 + a_1x + a_2x^2 + \dots + a_{100}x^{100}$. Với giá trị nào của $k$ ($0 \le k \le 100$) thì $a_k$ lớn nhất?
## Em có biết?

- Tam giác Pascal được đặt tên theo nhà toán học người Blaise Pascal. Ông là người có công lớn trong việc mở ra hai lĩnh vực mới trong toán học là Hình học xạ ảnh và Lí thuyết xác suất.
Thật ra tam giác Pascal đã được nghiên cứu từ nhiều thế kỉ trước đó bởi các nhà toán học ấn độ, Ba Tư, Trung Hoa, Đức, Ý.
> *Blaise Pascal (1623 – 1662)*

- Nhị thức Newton được đặt tên theo nhà bác học người Anh Isaac Newton. Ông được biết đến như một trong những nhà toán học vĩ đại nhất của mọi thời đại, đồng thời là một trong những nhà khoa học có ảnh hưởng nhất trong lịch sử khoa học.
Thật ra công thức nói tới được biết đến từ trước. Newton là người có công mở rộng công thức cho trường hợp $n$ là số thực!
> *Isaac Newton (1643 – 1727)*

---
*37*

