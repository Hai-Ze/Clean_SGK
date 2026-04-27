# Bai 05 Elip

================================================================================

BÀI TẬP CUỐI CHUYÊN ĐỀ 2
- 2.19. Chứng minh rằng với mọi số tự nhiên $n \ge 1$, ta có
$$
2 \cdot 2^1 + 3 \cdot 2^2 + 4 \cdot 2^3 + \dots + (n+1) \cdot 2^n = n \cdot 2^{n+1}.
$$

- 2.20. Đặt $S_n = \frac{1}{1 \cdot 3} + \frac{1}{3 \cdot 5} + \dots + \frac{1}{(2n-1)(2n+1)}$.
- a) Tính $S_1, S_2, S_3$.
- b) Dự đoán công thức tính tổng $S_n$ và chứng minh nó bằng quy nạp.
- 2.21. Chứng minh rằng với mọi số tự nhiên $n$, ta có $10^{2n+1} + 1$ chia hết cho 11.
- 2.22. Chứng minh rằng với mọi số tự nhiên $n \ge 2$, ta có
$$
5^n \ge 3^n + 4^n.
$$

- 2.23. a) Khai triển $(1 + x)^{10}$.
- b) So sánh $(1,1)^{10}$ và 2.
- 2.24. Tìm hệ số của $x^9$ trong khai triển thành đa thức của
$(2x - 3)^{11}$.

- 2.25. Khai triển đa thức $(1 + 2x)^{12}$ thành dạng
$$
a_0 + a_1x + a_2x^2 + \dots + a_{12}x^{12}.
$$

Tìm hệ số $a_k$ lớn nhất.
- 2.26. Chứng minh rằng
$$
C_{2n}^{0} + C_{2n}^{2} + C_{2n}^{4} + \dots + C_{2n}^{2n} = C_{2n}^{1} + C_{2n}^{3} + C_{2n}^{5} + \dots + C_{2n}^{2n-1}.
$$

Áp dụng: Tìm số nguyên dương $n$ thoả mãn
$$
C_{2n}^{1} + C_{2n}^{3} + \dots + C_{2n}^{2n-1} = 2\,048.
$$

- 2.27. Tìm giá trị lớn nhất trong các giá trị
$$
C_n^0, C_n^1, \dots, C_n^n.
$$

Áp dụng: Tìm hệ số lớn nhất của khai triển $(a + b)^n$, biết rằng tổng các hệ số của khai triển bằng 4 096.
- 2.28. Tìm số hạng có giá trị lớn nhất của khai triển $(p + q)^n$ với $p > 0, q > 0, p + q = 1$.
---
*38*

## CHUYÊN ĐỀ 3 BA ĐƯỜNG CONIC VÀ ỨNG DỤNG

Ta đã biết định nghĩa và phương trình chính tắc của ba đường conic. Chuyên đề này sẽ đưa em tới những hiểu biết sâu hơn về các yếu tố đặc trưng, hình dạng và một số ứng dụng của ba đường đó.
###Board 5

## ELIP

## Thuật ngữ

- Đỉnh, độ dài trục
- Đường chuẩn, tâm sai
- Bán kính qua tiêu
- Hình chữ nhật cơ sở
## Kiến thức, kĩ năng

- Xác định các yếu tố đặc trưng của elip (ellipse) khi biết phương trình chính tắc.
- một số vấn đề thực tiễn gắn với elip.
Mối hành tinh trong hệ Mặt Trời chuyển động theo một quỹ đạo hình elip nhận tâm Mặt Trời là một tiêu điểm. Khoảng cách lớn nhất và nhỏ nhất từ Trái Đất đến tâm Mặt Trời tương ứng khoảng $152 \cdot 10^6$ km và $147 \cdot 10^6$ km (Theo: nssdc.gsfc.nasa.gov). Liệu có lập được phương trình chính tắc của elip là quỹ đạo của Trái Đất?
---
*39*

## # 1. HÌNH DẠNG CỦA ELIP

HĐ1. Cho elip có phương trình chính tắc $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ (H.3.1).
- a) Tìm toạ độ các giao điểm của elip với các trục toạ độ.
- b) Hãy giải thích vì sao, nếu điểm $M(x_0; y_0)$ thuộc elip thì các điểm có toạ độ $(x_0; -y_0)$, $(-x_0; y_0)$, $(-x_0; -y_0)$ cũng thuộc elip.
- c) Với điểm $M(x_0; y_0)$ thuộc elip, hãy so sánh $OM^2$ với $a^2, b^2$.
> *Hình 3.1*

Cho elip có phương trình chính tắc $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$. Khi đó
- Elip có hai trục đối xứng là $Ox, Oy$ và tâm đối xứng là gốc toạ độ $O$.
- Các điểm $A_1(-a; 0)$, $A_2(a; 0)$, $B_1(0; -b)$, $B_2(0; b)$ được gọi là các đỉnh.
- Các đoạn thẳng $A_1A_2$, $B_1B_2$ tương ứng được gọi là trục lớn, trục nhỏ.
- Độ dài trục lớn, trục nhỏ tương ứng là $2a$ và $2b$.
- $b \le OM \le a$ với $M$ thuộc elip.
- Hình chữ nhật với bốn đỉnh $P(-a; b)$, $Q(-a; -b)$, $R(a; -b)$, $S(a; b)$ gọi là hình chữ nhật cơ sở của elip.
Ví dụ 1. Cho elip $\frac{x^2}{100} + \frac{y^2}{25} = 1$. Tính diện tích của tử giác có bốn đỉnh là bốn đỉnh của elip.
Giải
Các trục lớn, trục nhỏ của elip tương ứng (H.3.2) có độ dài $2a = 2\sqrt{100} = 20$ và $2b = 2\sqrt{25} = 10$.
Do đó, elip có các đỉnh là $A_1(-10; 0)$, $A_2(10; 0)$, $B_1(0; -5)$, $B_2(0; 5)$. Tứ giác $A_1B_1A_2B_2$ có hai đường chéo vuông góc với nhau, nên có diện tích là
$$
S = \frac{1}{2} A_1A_2 \cdot B_1B_2 = \frac{1}{2} \cdot 20 \cdot 10 = 100.
$$

> *Hình 3.2*

Lpolation tập 1. Viết phương trình chính tắc của elip với độ dài trục lớn bằng 10 và tiêu cự bằng 6.
---
*40*

- Ví dụ 2. Cho elip có phương trình chính tắc $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$. Chứng minh rằng, các điểm thuộc elip và khác định đều nằm trong hình chữ nhật cơ sở, còn bốn định của elip là trung điểm của các cạnh của hình chữ nhật đó.
## Giải

Gọi $M(x_0; y_0)$ là một điểm thuộc elip. Do $\frac{x_0^2}{a^2} + \frac{y_0^2}{b^2} = 1$ nên $x_0^2 \le a^2$, $y_0^2 \le b^2$ và nếu $x_0^2 = a^2$ thì $y_0 = 0$, nếu $y_0^2 = b^2$ thì $x_0 = 0$. Vì vậy hoặc $-a < x_0 < a$, $-b < y_0 < b$ hoặc gặp $(x_0; y_0)$ là một trong bốn gặp $(-a; 0)$, $(a; 0)$, $(0; -b)$, $(0; b)$. Từ đó, ta có điều phải chứng minh.
> *Hình 3.3*

## Chú ý

Khi tỉ số $\frac{b}{a}$ càng nhỏ (càng gần về 0), thì hình chữ nhật cơ sở càng “dẹt” và elip càng “gầy”.
Khi tỉ số $\frac{b}{a}$ càng lớn (càng gần tới 1), thì hình chữ nhật cơ sở càng gần với hình vuông và elip càng “béo” (càng gần đường tròn) (H.3.4).
$$
\frac{b}{a} = \frac{1}{4}
$$

$$
\frac{b}{a} = \frac{1}{2}
$$

$$
\frac{b}{a} = \frac{4}{5}
$$

> *Hình 3.4*

- Lpolation tập 2. (Phép co đường tròn). Cho đường tròn có phương trình $x^2 + y^2 = a^2$ và số $k$ ($0 < k < 1$). Với mỗi điểm $M(x_0; y_0)$ thuộc đường tròn, gọi $H(x_0; 0)$ là hình chiếu vuông góc của $M$ lên trục Ox và $N$ là điểm thuộc đoạn $MH$ sao cho $HN = kHM$ (H.3.5).
- a) Tính toạ độ của $N$ theo $x_0; y_0; k$.
---
*41*

- b) Chứng minh rằng khi điểm $M$ thay đổi trên đường tròn thì $N$ thay đổi trên elip có phương trình chính tắc $\frac{x^2}{a^2} + \frac{y^2}{(ka)^2} = 1$.
### Chú ý

Người ta nói: Phép co về trục hoành hệ số $k$ biến đường tròn $x^2 + y^2 = a^2$ thành elip có phương trình $\frac{x^2}{a^2} + \frac{y^2}{(ka)^2} = 1$.
> *Hình 3.5*

## 2. BÁN KÍNH QUA TIÊU, TÂM SAI VÀ ĐƯỜNG CHUẤN

- » **HĐ2.** Cho elip có hai tiêu điểm $F_1(-c; 0)$, $F_2(c; 0)$ và độ dài trục lớn bằng $2a$ và điểm $M(x; y)$.
- a) Tính $MF_1^2 - MF_2^2$.
- b) Khi điểm $M$ thuộc elip ($MF_1 + MF_2 = 2a$), tính $MF_1 - MF_2$, $MF_1$, $MF_2$.
Cho elip có phương trình chính tắc $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$, với các tiêu điểm $F_1(-c; 0)$, $F_2(c; 0)$ (với $c = \sqrt{a^2 - b^2}$). Với điểm $M(x; y)$ thuộc elip, ta có $MF_1 = a + \frac{c}{a}x$, $MF_2 = a - \frac{c}{a}x$.
Các đoạn thẳng $MF_1$, $MF_2$ được gọi là bán kính qua tiêu của $M$.
- » **Ví dụ 3.** Cho elip có phương trình chính tắc $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$. Find các điểm trên elip để khoảng cách từ điểm đó đến tiêu điểm $F_1$ tương ứng đạt giá trị nhỏ nhất, lớn nhất.
**Giải.** Elip có nữa tiêu cự là $c = \sqrt{a^2 - b^2}$. Với mỗi điểm $M(x_0; y_0)$ thuộc elip, ta có bán kính qua tiêu của $M$ ứng với tiêu điểm $F_1$ là $MF_1 = a + \frac{c}{a}x_0$. Mặt khác $M(x_0; y_0)$ thuộc elip nên $-a \le x_0 \le a$. Do đó, $a - c \le MF_1 = a + \frac{c}{a}x_0 \le a + c$., $MF_1 = a - c \Leftrightarrow x_0 = -a, y_0 = 0$ và $MF_1 = a + c \Leftrightarrow x_0 = a, y_0 = 0$. vậy $MF_1$ nhỏ nhất khi điểm $M$ trùng đỉnh $A_1(-a; 0)$ và $MF_1$ lớn nhất khi điểm $M$ trùng đỉnh $A_2(a; 0)$ của elip.
### Chú ý

Tương tự Ví dụ 3, khoảng cách từ $M$ đến tiêu điểm $F_2$ là nhỏ nhất khi $M$ trùng đỉnh $A_2(a; 0)$ và lớn nhất khi $M$ trùng đỉnh $A_1(-a; 0)$.
Bán kính qua tiêu có độ dài lớn nhất bằng nữa tổng của độ dài trục lớn và tiêu cự, và có độ dài nhỏ nhất bằng nữa hiệu của độ dài trục lớn và tiêu cự.
---
*42*

- Luyên tập 3. Cho elip $\frac{x^2}{36} + \frac{y^2}{20} = 1$, điểm $M$ thay đổi trên elip. Hỏi khoảng cách từ $M$ tới một tiêu điểm của elip lớn nhất bằng bao nhiêu, nhỏ nhất bằng bao nhiêu?
- Vận dụng 1. Với thông tin được đưa ra trong tình huống mở đầu, lập phương trình chính tắc của elip quỹ đạo của Trái Đất, với 1 đơn vị đo trên mặt phẳng toạ độ ứng với $10^6$ km trên thực tế.
- HĐ3. Cho elip có phương trình chính tắc $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$, với các tiêu điểm $F_1(-c; 0)$, $F_2(c; 0)$, ở đây $c = \sqrt{a^2 - b^2}$ (H.3.6). Xét các đường thẳng $\Delta_1: x = -\frac{a^2}{c}$ và $\Delta_2: x = \frac{a^2}{c}$. Với điểm $M(x; y)$ thuộc elip, tính các tỉ số $\frac{MF_1}{d(M, \Delta_1)}$ và $\frac{MF_2}{d(M, \Delta_2)}$ theo $a$ và $c$.
> *Hình 3.6*

Cho elip có phương trình chính tắc $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$, với các tiêu điểm $F_1(-c; 0)$, $F_2(c; 0)$ (với $c = \sqrt{a^2 - b^2}$).
Khi điểm $M(x; y)$ thay đổi trên elip, ta luôn có $\frac{MF_1}{d(M, \Delta_1)} = \frac{MF_2}{d(M, \Delta_2)} = e$ không đổi, trong đó
- $e = \frac{c}{a}$ được gọi là **tâm sai** của elip.
- $\Delta_1: x = -\frac{a}{e}$ và $\Delta_2: x = \frac{a}{e}$ được gọi là các **đường chuẩn** tương ứng với $F_1$ và $F_2$ của elip.
## Chú ý

- Tâm sai $e$ của elip là một số dương nhỏ hơn 1.
- Độ dài các bán kính qua tiêu của điểm $M(x; y)$ thuộc elip còn được viết dưới dạng $MF_1 = a + ex$, $MF_2 = a - ex$.
- Ví dụ 4. Cho elip $\frac{x^2}{64} + \frac{y^2}{39} = 1$. Tìm tâm sai, tiêu điểm và các đường chuẩn của elip.
---
*43*

## Giải

Ta có $a^2 = 64$, $b^2 = 39$. Suy ra $a = 8$, $b = \sqrt{39}$ và $c = \sqrt{a^2 - b^2} = 5$.
Vậy elip có hai tiêu điểm là $F_1(-5; 0)$, $F_2(5; 0)$ và tâm sai là $e = \frac{c}{a} = \frac{5}{8} = 0,625$. Đường chuẩn ứng với tiêu điểm $F_1$ là $\Delta_1: x = -\frac{64}{5}$ và đường chuẩn ứng với tiêu điểm $F_2$ là $\Delta_2: x = \frac{64}{5}$.
L induy tập 4. Cho elip có phương trình chính tắc $\frac{x^2}{36} + \frac{y^2}{25} = 1$. Tìm tâm sai và các đường chuẩn của elip. Tính các bán kính qua tiêu của điểm $M$ thuộc elip và có hoành độ bằng $-2$.
Nhận xét. Trong phương trình chính tắc của elip, vì tâm sai $e = \frac{c}{a} = \frac{\sqrt{a^2 - b^2}}{\sqrt{a^2}} = \sqrt{1 - (\frac{b}{a})^2}$ nên:
- $e$ càng nhỏ (càng gần về 0) thì $\frac{b}{a}$ càng lớn và do đó elip càng “béo” (càng gần đường tròn);
- $e$ càng lớn (càng gần tới 1) thì $\frac{b}{a}$ càng nhỏ và do đó elip càng “dẹt” (H.3.7).
$e = 0,1$
$e = 0,5$
$e = 0,68$
$e = 0,86$
> *Hình 3.7*

Vận dụng 2. Mặt Trăng chuyển động theo một quỹ đạo hình elip nhận tâm Trái Đất là một tiêu điểm. Các khoảng cách lớn nhất và nhỏ nhất từ các vị trí của Mặt Trăng đến tâm Trái Đất tương ứng là 400 000 km và 363 000 km (Theo: nssdc.gsfc.nasa.gov).
## BÀI TẬP

3.1. Cho elip $\frac{x^2}{12} + \frac{y^2}{4} = 1$.
- a) Xác định các đỉnh và độ dài các trục của elip.
- b) Xác định tâm sai và các đường chuẩn của elip.
- c) Tính các bán kính qua tiêu của điểm $M$ thuộc elip, biết điểm $M$ có hoành độ bằng $-3$.
3.2. Viết phương trình chính tắc của elip trong mỗi trường hợp sau:
- a) độ dài trục lớn bằng 8, tiêu cự bằng 6;
- b) độ dài trục lớn bằng 8 và tâm sai bằng $\frac{\sqrt{3}}{2}$.
---
*44*

3.3. Cho elip $\frac{x^2}{9} + \frac{y^2}{5} = 1$.
a) Qua tiêu điểm của elip vẽ đường thẳng vuông góc với trục Ox, cắt elip tại hai điểm A và B. Tính độ dài đoạn thẳng AB.
b) Tìm điểm M trên elip sao cho $MF_1 = 2MF_2$ với $F_1$ và $F_2$ là hai tiêu điểm của elip (hoành độ của $F_1$ âm).
3.4. Đường tròn phụ của hình elip là đường tròn có đường kính là trục nhỏ của elip (H.3.8). Do đó, đường tròn phụ là đường tròn lớn nhất có thể nằm bên trong một hình elip. Tìm phương trình đường tròn phụ của elip $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ và chứng minh rằng, nếu điểm $M(x_0; y_0)$ thuộc elip thì điểm $N(\frac{b}{a}x_0; y_0)$ thuộc đường tròn phụ.
> *Hình 3.8*

3.5. Với tâm sai khoảng 0,244, quỹ đạo elip của sao Diêm Vương “dẹt” hơn so với quỹ đạo của tám hành tinh trong hệ Mặt Trời (xem Em có biết? ở cuối bài). Nửa độ dài trục lớn của elip quỹ đạo là khoảng $590\,635 \cdot 10^6$ km. Tìm khoảng cách gần nhất và khoảng cách xa nhất giữa sao Diêm Vương và tâm Mặt Trời (tiêu điểm của quỹ đạo) (Theo: nssdc.gsfc.nasa.gov).
3.6. Một phòng thì thầm có trần vòm elip với hai tiêu điểm ở độ cao 1,6 m (so với mặt sàn) và cách nhau 16 m. Đình của mái vòm cao 7,6 m (H.3.9). Hỏi âm thanh thì thầm từ một tiêu điểm thì sau bao nhiêu giây đến được tiêu điểm kia? Biết vận tốc âm thanh là 343,2m/s và làm tròn đáp số tới 4 chữ số sau dấu phấy.
> *Hình 3.9*

---
*45*

