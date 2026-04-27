# Bai 16 Hàm số bậc hai

================================================================================

<table><thead><tr><td>STT</td><td>Mức sử dụng nước sinh hoạt của hộ dân cư (m³/tháng/hộ)</td><td>Giá nước (VND/m³)</td></tr></thead><tbody><tr><td>1</td><td>10 m³ đâu tiên</td><td>5 973</td></tr><tr><td>2</td><td>Từ trên 10 m³ đến 20 m³</td><td>7 052</td></tr><tr><td>3</td><td>Từ trên 20 m³ đến 30 m³</td><td>8 669</td></tr><tr><td>4</td><td>Trên 30 m³</td><td>15 929</td></tr></tbody></table>
(Theo hdđt.nshn.com.vn)
a) Hãy tính số tiền phải trả ứng với mỗi lượng nước sử dụng ở bảng sau:
<table><tr><td>Lượng nước sử dụng (m³)</td><td>10</td><td>20</td><td>30</td><td>40</td></tr><tr><td>Số tiền (VND)</td><td></td><td></td><td></td><td></td></tr></table>
b) Gọi x là lượng nước đã sử dụng (đơn vị m³) và y là số tiền phải trả tương ứng (đơn vị VND). Hãy viết công thức mô tả sự phụ thuộc của y vào x.
- 6.10. Có hai địa điểm A, B cùng nằm trên một tuyến quốc lộ thẳng. Khoảng cách giữa A và B là 20 km. Một xe máy xuất phát từ A lúc 6 giờ và chạy với vận tốc 40 km/h theo chiều từ A đến B. Một ô tô xuất phát từ B lúc 8 giờ và chạy với vận tốc 80 km/h theo cùng chiều với xe máy. Coi chuyển động của xe máy và ô tô là thẳng đều. Chọn A làm mốc, chọn thời điểm 6 giờ làm mốc thời gian và chọn chiều từ A đến B làm chiều dương. Khi đó toạ độ của xe máy và ô tô sẽ là những hàm số của biến thời gian.
a) Viết phương trình chuyển động của xe máy và ô tô (tức là công thức của hàm toạ độ theo thời gian).
b) Vẽ đồ thị hàm toạ độ của xe máy và ô tô trên cùng một hệ trục toạ độ.
c) Căn cứ vào đồ thị vẽ được, hãy xác định vị trí và thời điểm ô tô interpretations
d) Kiểm tra lại kết quả tìm được ở câu c) bằng cách giải các phương trình chuyển động của xe máy và ô tô.
---
*9*

BÀI 16
## HÀM SỐ BẬC HAI

## A – Kiến thức cần nhớ

- 1. Hàm số bậc hai là hàm số cho bởi công thức $y = ax^2 + bx + c$, trong đó $x$ là biến số $a, b, c$ là các hằng số và $a \neq 0$. Tập xác định của hàm số bậc hai là $D = \mathbb{R}$.
- 2. Đồ thị của hàm số bậc hai $y = ax^2 + bx + c$ ($a \neq 0$) là một đường parabol có định là điểm $l\left(-\frac{b}{2a}; -\frac{\Delta}{4a}\right)$, có trục đối xứng là đường thẳng $x = -\frac{b}{2a}$. Parabol này quay bề lõm lên trên nếu $a > 0$, quay bề lõm xuống dưới nếu $a < 0$.
- 3. Để vẽ đường parabol $y = ax^2 + bx + c$ ($a \neq 0$) ta làm như sau:
$$
+ \text{Xác định toạ độ định } l\left(-\frac{b}{2a}; -\frac{\Delta}{4a}\right);
$$

$$
+ \text{Xác định trục đối xứng } x = -\frac{b}{2a};
$$

+ Xác định toạ độ các giao điểm của parabol với trục tung, trục hoành (nếu có) và một vài điểm đặc biệt trên parabol;
+ Vẽ parabol.
- 4. Từ đồ thị hàm số $y = ax^2 + bx + c$ ($a \neq 0$), ta suy ra các tính chất của hàm số $y = ax^2 + bx + c$ ($a \neq 0$):
+ Với $a > 0$: Hàm số nghịch biến trên khoảng $(-\infty; -\frac{b}{2a})$, đồng biến trên khoảng $(-\frac{b}{2a}; +\infty)$; $-\frac{\Delta}{4a}$ là giá trị nhỏ nhất của hàm số.
+ Với $a < 0$: Hàm số đồng biến trên khoảng $(-\infty; -\frac{b}{2a})$, nghịch biến trên khoảng $(-\frac{b}{2a}; +\infty)$; $-\frac{\Delta}{4a}$ là giá trị lớn nhất của hàm số.
---
*10*

## B - Ví dụ

Ví dụ 1. Cho đồ thị của hàm số bậc hai như Hình 6.10.
- a) Tìm toạ độ đỉnh của đồ thị.
- b) Tìm khoảng đồng biến và khoảng nghịch biến của hàm số.
- c) Tìm giá trị lớn nhất của hàm số.
- d) Tìm tập xác định và tập giá trị của hàm số.
> *Hình 6.10*

###

- a) Toạ độ đỉnh của đồ thị hàm số là $I(2;1)$.
- b) Hàm số đồng biến trên khoảng $(-\infty;2)$ và nghịch biến trên khoảng $(2;+\infty)$.
- c) Hàm số có giá trị lớn nhất là 1, đạt được khi $x = 2$.
- d) Tập xác định của hàm số là $\mathbb{R}$. Tập giá trị của hàm số là $(-\infty;1]$.
Ví dụ 2. Vẽ các đường parabol sau:
a) $y = 2x^2 + 4x - 6$;

b) $y = -x^2 - 2$.

###

a) (H.6.11) Ta có $a = 2 > 0$ nên parabol quay bề lõm lên trên. Đỉnh $I(-1,-8)$.
Trục đối xứng $x = -1$. Giao điểm với Oy là $(0; -6)$.úp điểm đối xứng với điểm $(0; -6)$ qua trục đối xứng $x = -1$ là $(-2; -6)$. Giao điểm với Ox là $(-3; 0)$ và $(1; 0)$.
b) (H.6.12) Ta có $a = -1 < 0$ nên parabol quay bề lõm xuống dưới. Đỉnh $I(0; -2)$.
Trục đối xứng $x = 0$. Giao điểm với Oy là $(0; -2)$. Đồ thị hàm số không có giao điểm với trục Ox. Lấy điểm $(2; -6)$ thuộc đồ thị hàm số; điểm đối xứng với điểm đó qua trục đối xứng $x = 0$ là $(-2; -6)$.
> *Hình 6.11*

> *Hình 6.12*

---
*11*

**Ví dụ 3.** Tìm parabol $y = ax^2 + bx + 3$, biết rằng parabol đó
- a) đi qua hai điểm $A(2; 15)$ và $B(-1; 0)$;
- b) đi qua điểm $P(-3; 9)$ và có trục đối xứng $x = -1$;
- c) có định $l(-2; 19)$.
**Giải**
a) Theo giả thiết, hai điểm $A(2; 15)$ và $B(-1; 0)$ thuộc parabol nên ta có
$$
\begin{cases} 4a + 2b + 3 = 15 \\ a - b + 3 = 0 \end{cases} \Leftrightarrow \begin{cases} a = 1 \\ b = 4. \end{cases}
$$

Vậy parabol cần tìm là $y = x^2 + 4x + 3$.
b) Parabol nhận $x = -1$ làm trục đối xứng nên $-\frac{b}{2a} = -1 \Leftrightarrow b = 2a$.
Điểm $P(-3; 9)$ thuộc parabol nên $9a - 3b + 3 = 9 \Leftrightarrow 3a - b = 2$.
$$
\text{Do đó ta có } \begin{cases} b = 2a \\ 3a - b = 2 \end{cases} \Leftrightarrow \begin{cases} a = 2 \\ b = 4. \end{cases}
$$

Vậy parabol cần tìm là $y = 2x^2 + 4x + 3$.
c) Parabol có định là $l(-2; 19)$ nên ta có
$$
\begin{cases} -\frac{b}{2a} = -2 \\ 4a - 2b + 3 = 19 \end{cases} \Leftrightarrow \begin{cases} b = 4a \\ 2a - b = 8 \end{cases} \Leftrightarrow \begin{cases} a = -4 \\ b = -16. \end{cases}
$$

Vậy parabol cần tìm là $y = -4x^2 - 16x + 3$.
**Ví dụ 4.** Một cây cầu treo có trọng lượng phân bố đều dọc theo chiều dài của nó. Cây cầu có trụ tháp đối cao 75 m so với mặt của cây cầu và cách nhau 400 m. Các dây cáp có hình dạng đường parabol và được treo trên các định tháp. Các dây cáp chạm mặt cầu ở tâm của cây cầu. Tìm chiều cao của dây cáp tại điểm cách tâm của cây cầu 100 m (giả sử mặt của cây cầu là bằng phẳng).
**Giải**
Chọn hệ trục toạ độ Oxy như Hình 6.13: Trục Ox dọc theo mặt của cây cầu, trục Oy vuông góc với trục Ox tại tâm của cây cầu. Khi đó các dây cáp có hình dạng đường parabol có bề lõm hướng lên trên và định của parabol là gốc $O(0; 0)$. Vì thế ta giả sử công thức của parabol là $y = ax^2$, $a > 0$.
---
*12*

> *Hình 6.13*

Theo giả thiết, cây cầu có trụ tháp hai cao 75 m so với mặt của cây cầu và cách nhau 400 m nên ta có các điểm $A(-200; 75)$ và $B(200; 75)$ thuộc parabol. Khi đó ta có:
$$
75 = a \cdot 200^2 \Rightarrow a = \frac{3}{1600}
$$

Do đó, phương trình của parabol là: $y = \frac{3}{1600}x^2$.
$$
\text{Với } x = 100 \text{ ta có } y = \frac{3}{1600} \cdot 100^2 = 18,75.
$$

Vậy cao của dây cáp tại điểm cách tâm của cây cầu 100 m là 18,75 m.
## C –ài tập

6.11. Cho đồ thị của hai hàm số bậc hai như dưới đây.
> *Hình 6.14*

> *Hình 6.15*

---
*13*

Với mỗi đồ thị, hãy:
- a) Tìm toạ độ đỉnh của đồ thị;
- b) Tìm khoảng đồng biến và khoảng nghịch biến của hàm số;
- c) Tìm giá trị lớn nhất hoặc giá trị nhỏ nhất của hàm số;
- d) Tìm tập xác định và tập giá trị của hàm số.
6.12. Với mỗi hàm số bậc hai cho dưới đây:
$$
y = f(x) = -x^2 - x + 1; \quad y = g(x) = x^2 - 8x + 8;
$$

hãy thực hiện các yêu cầu sau:
- a) Viết lại hàm số bậc hai dưới dạng $y = a(x - h)^2 + k$;
- b) Tìm giá trị lớn nhất hoặc giá trị nhỏ nhất của hàm số;
- c) Vẽ đồ thị của hàm số.
6.13. Tìm tập xác định và tập giá trị của các hàm số bậc hai sau:
a) $f(x) = -x^2 + 4x - 3$;

b) $f(x) = x^2 - 7x + 12$.

6.14. Tìm parabol $y = ax^2 + bx + 2$, biết rằng parabol đó
- a) đi qua hai điểm $M(1; 5)$ và $N(-2; 8)$;
- b) đi qua điểm $A(3; -4)$ và có trục đối xứng $x = -\frac{3}{2}$;
- c) có đỉnh $I(2; -2)$.
6.15. Tìm phương trình của parabol có đỉnh $I(-1; 2)$ và đi qua điểm $A(1; 6)$.
6.16. Xác định dấu của các hệ số $a, b, c$ và dấu của biệt thức $\Delta = b^2 - 4ac$ của hàm số bậc hai $y = ax^2 + bx + c$, biết đồ thị của nó có dạng như Hình 6.16.
> *Hình 6.16*

6.17. Bác Hùng dùng 200 m hàng rào dây therm gai để rào miếng đất đủ rộng thành một mảnh vường hình chữ nhật.
- a) Tìm công thức tính diện tích $S(x)$ của mành vường hình chữ nhật rào được theo chiều rộng $x$ (m) của mành vường đó.
- b) Tìm kích thước của mành vường hình chữ nhật có diện tích lớn nhất có thể rào được.
---
*14*

