# Bai 03 Phương pháp quy nạp toán học

================================================================================

1.22. Cân bằng phương trình phản ứng hoá học sau
$$
\mathrm{FeS}_{2}+\mathrm{O}_{2} \rightarrow \mathrm{Fe}_{2} \mathrm{O}_{3}+\mathrm{SO}_{2}.
$$

1.23. Bạn Mai có ba lọ dung dịch chứa một loại acid. Dung dịch A chứa 10%, dung dịch B chứa 30% và dung dịch C chứa 50% acid. Bạn Mai lấy từ mỗi lọ một lượng dung dịch và hoà với nhau để có 50 g hỗn hợp chứa 32% acid này, và lượng dung dịch loại C lấy nhiều cấp đối dung dịch loại A. Tính lượng dung dịch mỗi loại bạn Mai đã lấy.
1.24. Cho đoạn mạch như Hình 1.3. Biết $R_1 = 36 \Omega$, $R_2 = 45 \Omega$, $I_3 = 1,5 \text{ A}$ là cường độ dòng điện trong mạch chính và hiệu điện thế giữa hai đâu đoạn mạch $U = 60 \text{ V}$. Gọi $I_1$ và $I_2$ là cường độ dòng điện mạch rẻ. Tính $I_1$, $I_2$ và $R_3$.
> *Hình 1.3*

1.25.
Em đi con đường
Anh gửi một tiền
Cam, thanh yên, quýt
Không nhiều thì ít
Mua đủ một trăm
Cam ba đồng một
Quýt một đồng năm
Thanh yên tơi tốt
Năm đồng một trái.
Hỏi mỗi thứ mua bao nhiêu trái, biết một tiền bằng 60 đồng?
1.26. Một con ngựa giá 204 đồng (đơn vị tiền cổ). Có ba người muốn mua nhưng mỗi người không đủ tiền mua.
Người thứ nhất nói với hai người kia: “Mối anh cho tôi vay một half số tiền của mình thì tôi đủ tiền mua ngựa”;
Người thứ hai nói: “Mối anh cho tôi vay một phần ba số tiền của mình, tôi sẽ mua được ngựa”;
Người thứ ba lại nói: “Chỉ cần mỗi anh cho tôi vay một phần tư số tiền của mình thì con ngựa sẽ là của tôi”.
Hỏi mỗi người có bao nhiêu tiền?
---
*24*

## CHUYÊN ĐỀ 2 PHƯƠNG PHÁP QUY NẠP TOÁN HỌC. NHỊ THỨC NEWTON

Chuyên đề này giới thiệu phương pháp quy nạp toán học (một phương pháp hiệu quả để chứng minh những mệnh đề toán học phụ thuộc số tự nhiên $n$) và công thức nhị thức Newton trong trường hợp tổng quát, cũng như những ứng dụng phong Cap của chúng.
##�Bài 3

## PHƯƠNG PHÁP QUY NẠP TOÁN HỌC

### Thuật ngữ

- Mệnh đề toán học
- Phương pháp quy nạp toán học
### Kiến thức, kĩ năng

- Mô tả các bước chứng minh tính đúng đắn của một mệnh đề toán học bằng phương pháp quy nạp toán học.
- Chứng minh tính đúng đắn của một mệnh đề toán học bằng phương pháp quy nạp toán học.
- Vận dụng phương pháp quy nạp để giải quyết một số vấn đề thực tiễn.
Trong toán học ta thường phải chứng minh những mệnh đề phụ thuộc vào số tự nhiên $n$. Phương pháp quy nạp toán học là một trong những phương pháp rất hiệu quả để chứng minh những mệnh đề như vậy.
> *Bước 1*

> *Bước 2*

---
*25*

## # 1. PHƯƠNG PHÁP QUY NẠP TOÁN HỌC

>> **H01.** Hãy quan sát các đằng thức sau:
$$
\begin{aligned} 1 &= 1^2 \\ 1+3 &= 4 = 2^2 \\ 1+3+5 &= 9 = 3^2 \\ 1+3+5+7 &= 16 = 4^2 \\ 1+3+5+7+9 &= 25 = 5^2 \\ ...... \end{aligned}
$$

Có nhận xét gì về các số ở vế trái và ở vế phải của các đằng thức trên? Từ đó hãy dự đoán công thức tính tổng của $n$ số lẻ đâu tiên
$$
1+3+5+...+(2n-1).
$$

>> **H02.** Xét đa thức $p(n) = n^2 - n + 41$.
a) Hãy tính $p(1)$, $p(2)$, $p(3)$, $p(4)$, $p(5)$ và chứng tỏ rằng các kết quả nhận được đều là số nguyên tố.
b) Hãy đưa ra một dự đoán cho $p(n)$ trong trường hợp tổng quát.
Số nguyên tố là số tự nhiên lớn hơn 1 chỉ có hai ước số là 1 và chính nó.
**Chú ý.** Khẳng định $p(n)$ là số nguyên tố với mọi số tự nhiên $n \ge 1$ là một khẳng định sai. Most dù khẳng định này đúng với $n = 1, 2, ..., 40$, nhưng nó lại sai khi $n = 41$. Thật vậy, với $n = 41$ ta có $p(41) = 41^2$ là hợp số (vì nó chia hết cho 41).
**Nhận xét.** Để khẳng định một **mệnh đề toán học** phụ thuộc số tự nhiên $n$ là đúng, ta cần phải chứng minh dù đã kiểm nghiệm nó với bao nhiêu giá trị $n$ đi nữa.
Để chứng minh tính đúng đắn của những mệnh đề phụ thuộc vào số tự nhiên $n \in \mathbb{N}^*$, ta không thể thử trực tiếp với mọi số tự nhiên $n \in \mathbb{N}^*$. Tuy nhiên, ta có thể tiến hành như sau:
- 1. Trước hết ta kiểm tra rằng mệnh đề là đúng với $n = 1$.
- 2. Ta chứng minh rằng: từ giả thiết mệnh đề đúng với số tự nhiên $n = k \ge 1$, suy ra nó cũng đúng với $n = k + 1$.
Như thế mệnh đề là đúng với mọi số tự nhiên $n \in \mathbb{N}^*$.
Phương pháp quy nạp toán học được minh hoạ mô phỏng gắn liền với tác dụng tuần tự của hiệu ứng domino: Nếu
- Pan domino đâu tiên bị đổ;
- M Pan domino đổ kéo theo Pan domino kế tiếp bị đổ;
thì tất cả các Pan domino sẽ bị đổ.
Phương pháp lập luận trên đây gọi là phương pháp quy nạp toán học (thường gọi tất là phương pháp quy nạp).
---
*26*

Chứng minh một m fisn đề toán học phụ thuộc $n \in \mathbb{N}^*$, đúng với mọi $n \in \mathbb{N}^*$, bằng phương pháp quy nạp toán học, gồm hai bước sau:
Bước 1. Kiểm tra rằng m fisn đề là đúng với $n = 1$.
Bước 2. Giả thiết m fisn đề đúng với số tự nhiên $n = k \ge 1$ (gọi là giả thiết quy nạp), chứng minh rằng m fisn đề đúng với $n = k + 1$. Kết luận.
Ví dụ 1. Chứng minh rằng với mọi số tự nhiên $n \ge 1$, ta có
$$
1+3+5+7+\cdots+(2n-1)=n^2. \quad (1)
$$

Dùng phương pháp quy nạp để chứng minh công thức thu được sau dự đoán ở HĐ1.
## Giải

Ta chứng minh bằng quy nạp theo $n$.
Bước 1. Với $n = 1$ ta có $1 = 1^2$.
Như vậy (1) đúng cho trường hợp $n = 1$.
Bước 2. Giả sử (1) đúng với $n = k$, tức là ta có
$$
1+3+5+7+\cdots+(2k-1)=k^2. \quad \rightarrow \text{Giả thiết quy nạp}
$$

Ta sẽ chứng minh rằng (1) cũng đúng với $n = k + 1$, nghĩa là ta sẽ chứng minh
$$
1+3+5+7+\cdots+(2k-1)+[2(k+1)-1]=(k+1)^2.
$$

Thật vậy, ta có
$$
\begin{aligned} 1+3+5+7+\cdots+(2k-1)+[2(k+1)-1] &= [1+3+5+7+\cdots+(2k-1)] + (2k+1) \\ &= k^2 + (2k+1) \\ &= k^2 + 2k + 1 = (k+1)^2. \end{aligned} \quad \rightarrow \text{Theo giả thiết quy nạp}
$$

Vậy (1) đúng với mọi số tự nhiên $n \ge 1$.
Lpolation tập 1. Chứng minh rằng với mọi số tự nhiên $n \ge 1$, ta có
$$
1+2+3+\cdots+n = \frac{n(n+1)}{2}.
$$

Chú ý. Nếu phải chứng minh một m fisn đề đúng với mọi số tự nhiên $n \ge p$ ($p$ là một số tự nhiên nào đó) thì:
- Bước 1. Kiểm tra m fisn đề là đúng với $n = p$.
- Bước 2. Giả thiết m fisn đề đúng với số tự nhiên $n = k \ge p$ và chứng minh m fisn đề đúng với $n = k + 1$. Kết luận.
Ví dụ 2. Chứng minh rằng với mọi số tự nhiên $n \ge 2$, ta có đằng thức
$$
\left(1-\frac{1}{2^2}\right)\left(1-\frac{1}{3^2}\right)\cdots\left(1-\frac{1}{n^2}\right) = \frac{n+1}{2n}. \quad (2)
$$

Giải. Ta chứng minh (2) bằng quy nạp theo $n$.
- Với $n = 2$, ta có $1-\frac{1}{2^2} = \frac{3}{4} = \frac{2+1}{2 \cdot 2}$. Như vậy (2) đúng với $n = 2$.
---
*27*

- Giả sử (2) đúng với $n = k (k \ge 2)$, tức là
$$
\left(1-\frac{1}{2^2}\right)\left(1-\frac{1}{3^2}\right)\cdots\left(1-\frac{1}{k^2}\right)=\frac{k+1}{2k}.
$$

Ta sẽ chứng minh rằng công thức trên cũng đúng với $n = k + 1$, nghĩa là ta sẽ chứng minh
$$
\left(1-\frac{1}{2^2}\right)\left(1-\frac{1}{3^2}\right)\cdots\left(1-\frac{1}{k^2}\right)\left(1-\frac{1}{(k+1)^2}\right)=\frac{k+2}{2(k+1)}.
$$

Thật vậy, sử dụng giả thiết quy nạp, ta có
$$
\begin{aligned} & \left(1-\frac{1}{2^2}\right)\left(1-\frac{1}{3^2}\right)\cdots\left(1-\frac{1}{k^2}\right)\left(1-\frac{1}{(k+1)^2}\right) \\ &= \frac{k+1}{2k} \cdot \left(1-\frac{1}{(k+1)^2}\right) = \frac{k+1}{2k} \cdot \frac{(k+1)^2-1}{(k+1)^2} \\ &= \frac{k+1}{2k} \cdot \frac{(k+1-1)(k+1+1)}{(k+1)^2} = \frac{k+2}{2(k+1)}. \end{aligned}
$$

Vậy (2) đúng với mọi số tự nhiên $n \ge 2$.
L induy tập 2. Chứng minh rằng với mọi số tự nhiên $n \ge 2$, ta có đằng thức
$$
a^n - b^n = (a - b)(a^{n-1} + a^{n-2}b + \dots + ab^{n-2} + b^{n-1}).
$$

$$
\begin{aligned} a^{k+1} - b^{k+1} &= a^{k+1} - a^k b + a^k b - b^{k+1} \\ &= a^k (a - b) + b(a^k - b^k). \end{aligned}
$$

## 2. MỘT SỐ ỨNG DỤNG KHÁC CỦA PHƯƠNG PHÁP QUY NẠP TOÁN HỌC

Trong mục 1 ta đã sử dụng phương pháp quy nạp toán học để chứng minh một số đằng thức phụ thuộc số tự nhiên $n$. Dưới đây ta xét một số ứng dụng khác của phương pháp quy nạp.
Ví dụ 3. Chứng minh rằng với mọi số tự nhiên $n$,
$$
n(n+1)(n+2)\text{ luôn chia hết cho 3.} \qquad (3)
$$

## Giải

Ta chứng minh (3) bằng quy nạp theo $n$.
- Với $n = 0$ ta có $0 \cdot (0+1) \cdot (0+2) = 0 \vdots 3$.
Vậy (3) đúng với $n = 0$.
- Giả sử (3) đã cho đúng với $n = k$, tức là
$$
k(k+1)(k+2) \vdots 3,
$$

ta cần chứng minh (3) đúng với $n = k + 1$.
Từ giả thiết quy nạp ta suy ra $k(k+1)(k+2) = 3m$, với $m$ là số tự nhiên nào đó.
---
*28*

Khi đó ta có
$$
\begin{aligned} (k+1)(k+2)(k+3) &= (k+3)(k+1)(k+2) = k(k+1)(k+2) + 3(k+1)(k+2) \\ &= 3m + 3(k+1)(k+2) = 3[m + (k+1)(k+2)] \div 3. \end{aligned}
$$

Vậy (3) đúng với mọi số tự nhiên $n$.
**Nhận xét.** Vì trong hai số tự nhiên liên tiếp luôn có một số chData nên từ kết quả của Ví dụ 3 suy ra: Tích của ba số tự nhiên liên tiếp luôn chia hết cho 6.
**Ví dụ 4.** Chứng minh rằng với mọi số tự nhiên $n \ge 3$, ta có
$$
2^n > 2n + 1. \tag{4}
$$

**Giải**
Ta chứng minh bất leftovers thức (4) bằng quy nạp theo $n$, với $n \ge 3$.
- Với $n = 3$ ta có $2^3 > 7 = 2 \cdot 3 + 1$.
Vậy (4) đúng với $n = 3$.
- Giả sử (4) đúng với $n = k \ge 3$, tức là ta có $2^k > 2k + 1$.
Ta cần chứng minh (4) đúng với $n = k + 1$, tức là chứng minh $2^{k+1} > 2(k+1) + 1 = 2k + 3$.
Thật vậy, theo giả thiết quy nạp, ta có
$$
2^{k+1} = 2 \cdot 2^k > 2 \cdot (2k + 1) = 4k + 2 = 2k + 2(k + 1) > 2k + 3 \text{ do } k \ge 3.
$$

Vậy bất leftovers thức (4) đúng với mọi số tự nhiên $n \ge 3$.
**Ví dụ 5.** Sử dụng phương pháp quy nạp toán học, chứng minh rằng tổng các góc trong của một đa giác $n$ cạnh ($n \ge 3$) là $(n - 2) \cdot 180^\circ$.
**Giải.** Ta chứng minh khẳng định trên bằng quy nạp theo $n$, với $n \ge 3$.
- Với $n = 3$, ta có tổng ba góc của một tam giác bằng $180^\circ = (3 - 2) \cdot 180^\circ$.
Vậy khẳng định đúng với $n = 3$.
- Giả sử khẳng định đúng với $n = k \ge 3$, ta sẽ chứng minh nó đúng với $n = k + 1$.
Thật vậy, xét đa giác $k+1$ cạnh $A_1A_2...A_kA_{k+1}$, nối hai định $A_1$ và $A_k$ ta được đa giác $k$ cạnh $A_1A_2...A_k$. Theo giả thiết quy nạp, tổng các góc của đa giác $k$ cạnh này bằng $(k - 2) \cdot 180^\circ$.
Dễ thấy tổng các góc của đa giác $A_1A_2...A_kA_{k+1}$ bằng tổng các góc của đa giác
$A_1A_2...A_k$ cộng với tổng các góc của tam giác $A_{k+1}A_kA_1$, tức là bằng
$$
(k - 2) \cdot 180^\circ + 180^\circ = (k - 1) \cdot 180^\circ = [(k + 1) - 2] \cdot 180^\circ.
$$

Vậy khẳng định đúng với mọi đa giác $n$ cạnh, $n \ge 3$.
---
*29*

## Vận dụng (Công thức lãi kép)

Lãi suất gửi tiết kiêm trong ngân hàng thường được tính theo thể thức lãi kép theo định kì. Theo thể thức này, nếu đến kì hạn người gửi không rút lãi ra thì tiền lãi được tính vào vốn của kì kế tiếp. Giả sử một người gửi số tiền $A$ với lãi suất $r$ không đổi trong mỗi kì.
- a) Tính tổng số tiền (cả vốn lẫn lãi) $T_1, T_2, T_3$ mà người đó nhận được sau kì thứ 1, sau kì thứ 2 và sau kì thứ 3.
- b) Dự đoán công thức tính tổng số tiền (cả vốn lẫn lãi) $T_n$ mà người đó thu được sau $n$ kì. Hãy chứng minh công thức nhận được đó bằng quy nạp.
## BÀI TẬP

2.1. Sử dụng phương pháp quy nạp toán học, chứng minh các đằng thức sau đúng với mọi số tự nhiên $n \ge 1$.
$$
\text{a) } 2 + 4 + 6 + \dots + 2n = n(n+1);
$$

$$
\text{b) } 1^2 + 2^2 + 3^2 + \dots + n^2 = \frac{n(n+1)(2n+1)}{6}.
$$

2.2. Mỗi kh� định sau là đúng hay sai? Nếu em nghĩ là nó đúng, hãy chứng minh nó. Nếu em nghĩ là nó sai, hãy đưa ra một phản ví dụ.
$$
\text{a) } p(n) = n^2 - n + 11 \text{ là số nguyên tố với mọi số tự nhiên } n;
$$

$$
\text{b) } n^2 > n \text{ với mọi số tự nhiên } n \ge 2.
$$

2.3. Chứng minh rằng $n^3 - n + 3$ chia hết cho 3 với mọi số tự nhiên $n \ge 1$.
2.4. Chứng minh rằng $n^2 - n + 41$ là số lẻ với mọi số nguyên dương $n$.
2.5. Chứng minh rằng nếu $x > -1$ thì $(1 + x)^n \ge 1 + nx$ với mọi số tự nhiên $n$.
2.6. Cho tổng $S_n = \frac{1}{1 \cdot 2} + \frac{1}{2 \cdot 3} + \dots + \frac{1}{n(n+1)}$.
a) Tính $S_1, S_2, S_3$.
b) Dự đoán công thức tính tổng $S_n$ và chứng minh bằng quy nạp.
2.7. Sử dụng phương pháp quy nạp toán học, chứng minh rằng số đường chéo của một đa giác $n$ cạnh ($n \ge 4$) là $\frac{n(n-3)}{2}$.
2.8. Ta sẽ “lập luận” bằng quy nạp toán học để chỉ ra rằng: “Mại con mèo đều có cùng màu”. Ta gọi $P(n)$ với $n$ nguyên dương là nh đề sau: “Mại con mèo trong một đàn gồm $n$ con đều có cùng màu”.
Bước 1. Với $n = 1$ thì nh đề $P(1)$ là “Mại con mèo trong một đàn gồm 1 con đều có cùng màu”. Hiển nhiên nh đề này là đúng!
Bước 2. Giả sử $P(k)$ đúng với một số nguyên dương $k$ nào đó. Xét một đàn mèo gồm $k + 1$ con. Gọi chúng là $M_1, M_2, \dots, M_{k+1}$. Bỏ con mèo $M_{k+1}$ ra khỏi đàn, ta nhận được một đàn mèo gồm $k$ con là $M_1, M_2, \dots, M_k$. Theo giả thiết quy nạp, các con mèo có
---
*30*

