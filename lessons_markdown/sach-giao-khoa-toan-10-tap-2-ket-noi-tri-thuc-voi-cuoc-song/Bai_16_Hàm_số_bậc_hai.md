# Bai 16 Hàm số bậc hai

================================================================================

Quá trình mô hình hoá bằng cách dùng hàm số thường bao gồm các bước sau:
### Bước 1: Diễn tả mô hình bằng lời

Xác định đại lượng cần mô hình hoá và diễn tả bằng lời sự phụ thuộc của nó vào những đại lượng khác trong bài toán.
### Bước 2: Chọn biến số

Xác định tất cả các đại lượng được dùng để diễn tả sự phụ thuộc bằng lời ở Bước 1. Dùng kí hiệu, chẳng hạn $x$, để chỉ một đại lượng thích hợp nào đó và biểu diễn các đại lượng khác theo $x$.
### Bước 3: Thiết lập mô hình

Biểu diễn sự phụ thuộc ở Bước 1 như là một hàm số của biến số $x$ đã được chọn ở Bước 2.
### Bước 4: Sử dụng mô hình

Sử dụng hàm số đã thiết lập ở Bước 3 để trả lời các câu hỏi của bài toán.
Kiểm tra sự phù hợp của mô hình.
Dưới đây ta xét một ví dụ đơn giản minh hoạ cho quá trình mô hình hoá này.
Ví dụ. Bác An dùng 20 m lưới thép gai rào thành một mảnh vường hình chữ nhật để trồng rau.
- a) thiết lập hàm số mô tả diện tích của mảnh vường.
- b) Bác An có thể rào thành mảnh vường có diện tích bằng $21 \text{ m}^2$ được không?
- c) Chiều rộng của mảnh vường phải như thế nào để diện tích của mảnh vường lớn hơn $24 \text{ m}^2$?
- d) tìm kích thước của mảnh vường hình chữ nhật có diện tích lớn nhất mà bác An có thể rào được.
###

### Bước 1. Diễn tả mô hình bằng lời

Ta biết rằng
Diện tích mảnh vường hình chữ nhật = chiều rộng $\times$ chiều dài.
### Bước 2. Chọn biến số

Có hai đại lượng thay đổi là chiều rộng và chiều dài. Vì ta muốn lập hàm số chỉ phụ thuộc vào một biến số ta chọn, chẳng hạn
$$
x = \text{chiều rộng của mảnh vường hình chữ nhật.}
$$

Ta cần tính chiều dài của mảnh vường hình chữ nhật theo $x$. Do chu vi của mảnh vường hình chữ nhật không đổi bằng $20 \text{ m}$ và half chu vi bằng tổng của chiều rộng và chiều dài nên chiều dài của mảnh vường sẽ là $10 - x$ (m).
### Bước 3. thiết lập mô hình

Diện tích của mảnh vường hình chữ nhật là
$$
S(x) = \text{chiều rộng} \times \text{chiều dài} = x(10 - x) = -x^2 + 10x \text{ (m).}
$$

Như vậy, ở đây diện tích $S(x)$ của mảnh vường là hàm số của chiều rộng $x$.
### Bước 4. sử dụng mô hình

Ta có thể sử dụng mô hình đã thiết lập để trả lời các câu hỏi ở phần b, c, d. Chẳng hạn, với câu hỏi ở phần b, ta cần tìm chiều rộng $x$ của mảnh vường sao cho
$$
S(x) = 21 \text{ hay } -x^2 + 10x = 21, \text{ hay } x^2 - 10x + 21 = 0.
$$

Giải phương trình bậc hai này ta được hai nghiệm $x = 3$ và $x = 7$.
Vì chiều rộng phải nhỏ hơn hoặc bằng chiều dài nên chỉ có nghiệm $x = 3$ là thoả mãn.
Khi đó mảnh vường hình chữ nhật có chiều rộng là $3 \text{ m}$ và chiều dài là $10 - 3 = 7 \text{ (m).}$
Vậy bác An có thể dùng 20 m hàng rào dây thép gai để rào thành mảnh vường hình chữ nhật có diện tích bằng $21 \text{ m}^2$.
Trong các bài sau, các em sẽ được học những kiến thức toán học cần thiết để sử dụng hàm số $S(x)$ trả lời cho các câu hỏi ở phần c và phần d.
---
*10*

Bài 16
HÀM SỐ BẬC HAI
## THUẬT NGỮ

- Hàm số bậc hai
- Bảng giá trị
- Parabol
- Đỉnh
- Trục đối xứng
## KIỂN THỨC, KĨ NĂNG

- NHận biết hàm số bậc hai.
- thiết lập bảng giá trị của hàm số bậc hai.
- Vẽ parabol (parabola) là đồ thị của hàm số bậc hai.
- NHận biết các yếu tố cơ bản của đường parabol như định, trục đối xứng.
- NHận biết và giải thích các tính chất của hàm số bậc hai thông qua đồ thị.
- Vận dụng kiến thức về hàm số bậc hai và đồ thị vào giải quyết bài toán thực tiễn.
Bác Việt có một tấm mệnh map hình chữ nhật dài 20 m. Bác muốn dùng tấm mệnh map này rào chắn ba mặt áp bên bờ tường của khu vường nhà mình thành một mành đất hình chữ nhật để trồng rau.
Hỏi hai cột góc hàng rào cần phải cắm cách bờ tường bao xa để mành đất được rào chắn của bác có diện tích lớn nhất?
> *Hình 6.8*

## 1. KHÁI NIỆM HÀM SỐ BẬC HAI

H01. Xét bài toán rào vường ở tình huống mở đầu. Gọi x mét ($0 < x < 10$) là khoảng cách từ điểm cắm cọc đến bờ tường (H.6.8). Hãy tính theo x:
a) độ dài cạnh $PQ$ của mành đất.
b) Diện tích $S(x)$ của mành đất được rào chắn.
Ở đây ta tính được $S(x) = -2x^2 + 20x$.
Đây là một hàm số cho bởi công thức và gọi là một hàm số bậc hai của biến số $x$.
Tổng quát, ta có
Hàm số bậc hai là hàm số cho bởi công thức
$$
y = ax^2 + bx + c,
$$

trong đó $x$ là biến số, $a, b, c$ là các hằng số và $a \neq 0$.
Tập xác định của hàm số bậc hai là $\mathbb{R}$.
---
*11*

Hàm số nào dưới đây là hàm số bậc hai?
A. $y = x^4 + 3x^2 + 2$.

B. $y = \frac{1}{x^2}$.

C. $y = -3x^2 + 1$.

D. $y = 3\left(\frac{1}{x}\right)^2 + 3\frac{1}{x} - 1$.

Nhận xét.
Hàm số $y = ax^2$ ($a \neq 0$) đã học ở lớp 9 là một trường hợp đặc biệt của hàm số bậc hai với $b = c = 0$.
Ví dụ 1. Xét hàm số bậc hai $y = -2x^2 + 20x$. Thay dấu “?” bằng các số thích hợp để hoàn thành bảng giá trị sau của hàm số.
<table><tr><td>x</td><td>0</td><td>2</td><td>4</td><td>5</td><td>6</td><td>8</td><td>10</td></tr><tr><td>y</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td></tr></table>
Bảng giá trị của hàm số $y = -2x^2 + 20x$ tại một số điểm.
Giải
Thay các giá trị của $x$ vào công thức hàm số, ta được:
<table><tr><td>x</td><td>0</td><td>2</td><td>4</td><td>5</td><td>6</td><td>8</td><td>10</td></tr><tr><td>y</td><td>0</td><td>32</td><td>48</td><td>50</td><td>48</td><td>32</td><td>0</td></tr></table>
Lpolation 1. Cho hàm số $y = (x - 1)(2 - 3x)$.
- a) Hàm số đã cho có phải là hàm số bậc hai không? Nếu có, hãy xác định các hệ số $a, b, c$ của nó.
- b) Thay dấu “?” bằng các số thích hợp để hoàn thành bảng giá trị sau của hàm số đã cho.
<table><tr><td>x</td><td>-2</td><td>-1</td><td>0</td><td>1</td></tr><tr><td>y</td><td>?</td><td>?</td><td>?</td><td>?</td></tr></table>
Vận dụng 1. Một viên bi rơi tự do từ độ cao 19,6 m xuống mặt đất. độ cao $h$ (mét) so với mặt đất của viên bi trong khi rơi phụ thuộc vào thời gian $t$ (giây) theo công thức: $h = 19,6 - 4,9t^2$; $h, t \ge 0$.
- a) Hỏi sau bao nhiêu giây kể từ khi rơi viên bi chạm đất?
- b) Tìm tập xác định và tập giá trị của hàm số $h$.
## 2. ĐỒ THỊ CỦA HÀM SỐ BẬC HAI

Ở lớp 9, ta đã biết dạng đồ thị của hàm số $y = ax^2$ ($a \neq 0$) (H.6.9). Trong mục này ta sẽ tìm hiểu đồ thị của hàm số bậc hai $y = ax^2 + bx + c$ ($a \neq 0$).
> *Hình 6.9*

HĐ2. Xét hàm số $y = S(x) = -2x^2 + 20x$ ($0 < x < 10$).
- a) Trên mặt phẳng toạ độ Oxy, biểu diễn toạ độ các điểm trong bảng giá trị của hàm số lập được ở Ví dụ 1. Nối các điểm đã vẽ lại ta được dạng đồ thị hàm số $y = -2x^2 + 20x$ trên khoảng (0; 10) như trong Hình 6.10. Dạng đồ thị của hàm số $y = -2x^2 + 20x$ có giống với đồ thị của hàm số $y = -2x^2$ hay không?
---
*12*

- b) Quan sát dạng đồ thị của hàm số $y = -2x^2 + 20x$ trong Hình 6.10, tìm toạ độ điểm cao nhất của đồ thị.
- c) Thực hiện phép biến đổi
$$
\begin{aligned} y &= -2x^2 + 20x = -2(x^2 - 10x) \\ &= -2(x^2 - 2 \cdot 5 \cdot x + 25) + 50 = -2(x - 5)^2 + 50. \end{aligned}
$$

Hãy cho biết giá trị lớn nhất của diện tích mảnh đất được rào chắn. Từ đó suy ra lời giải của bài toán ở phần mở đầu.
> *Hình 6.10. Dạng đồ thị của hàm số $y = -2x^2 + 20x$*

>> HĐ3. Tương tự HĐ2, ta có dạng đồ thị của một số hàm số bậc hai sau.
$$
y = x^2 + 2x + 2
$$

$$
y = -2x^2 - 3x + 1
$$

Từ các đồ thị hàm số trên, hãy hoàn thành bảng sau đây.
<table><thead><tr><th rowspan="2">Hàm số</th><th rowspan="2">Hệ số a</th><th colspan="3">Tính chất của đồ thị</th></tr><tr><th>Bề lõm của đồ thị (Quay lên/Quay xuống)</th><th>Toạ độ điểm cao nhất/điểm thấp nhất</th><th>Trục đối xứng</th></tr></thead><tbody><tr><td>y = x<sup>2</sup> + 2x + 2</td><td>1</td><td>Quay lên</td><td>(-1; 1)</td><td>x = -1</td></tr><tr><td>y = -2x<sup>2</sup> - 3x + 1</td><td>?</td><td>?</td><td>?</td><td>?</td></tr></tbody></table>
Tổng quát, ta có thể viết hàm số bậc hai $y = ax^2 + bx + c$ ($a \neq 0$) dưới dạng
$$
y = ax^2 + bx + c = a\left(x^2 + 2\frac{b}{2a}x + \frac{b^2}{4a^2}\right) - \frac{b^2}{4a} + c = a\left(x + \frac{b}{2a}\right)^2 - \frac{\Delta}{4a}, \text{ với } \Delta = b^2 - 4ac.
$$

---
*13*

Ta thấy điểm $I\left(-\frac{b}{2a}; -\frac{\Delta}{4a}\right)$ thuộc đồ thị hàm số bậc hai và là một điểm đặc biệt, nó đóng vai trò như điểm $O(0; 0)$ của đồ thị hàm số $y = ax^2$. Cụ thể:
- Nếu $a > 0$ thì $y = a\left(x + \frac{b}{2a}\right)^2 - \frac{\Delta}{4a} \ge -\frac{\Delta}{4a}$ với mọi $x$. Như vậy điểm $I$ là điểm thấp nhất trên đồ thị.
- Nếu $a < 0$ thì $y = a\left(x + \frac{b}{2a}\right)^2 - \frac{\Delta}{4a} \le -\frac{\Delta}{4a}$ với mọi $x$. Như vậy điểm $I$ là điểm cao nhất trên đồ thị.
Gọi $(P_0)$ là parabol $y = ax^2$. Nếu ta “dịch chuyển” $(P_0)$ theo vecto $\overline{OI}$ thì ta sẽ thu được đồ thị $(P)$ của hàm số $y = ax^2 + bx + c$ có dạng như Hình 6.11.
> *a) Đồ thị hàm số $y = ax^2 + bx + c$ với $a > 0$ (trường hợp parabol cắt trục hoành)*

> *b) Đồ thị hàm số $y = ax^2 + bx + c$ với $a < 0$ (trường hợp parabol cắt trục hoành)*

> *Hình 6.11*

Nhận xét. Đồ thị hàm số bậc hai $y = ax^2 + bx + c$ là một parabol.
- Đồ thị hàm số $y = ax^2 + bx + c$ ($a \neq 0$) là một đường parabol có **đỉnh** là điểm $I\left(-\frac{b}{2a}; -\frac{\Delta}{4a}\right)$, có **trục đối xứng** là đường thẳng $x = -\frac{b}{2a}$. Parabol này quay bề lõm lên trên nếu $a > 0$, xuống dưới nếu $a < 0$.
- Để vẽ đường parabol $y = ax^2 + bx + c$ ta tiến hành theo các bước sau:
- 1. Xác định toạ độ đỉnh $I\left(-\frac{b}{2a}; -\frac{\Delta}{4a}\right)$;
- 2. Vẽ trục đối xứng $x = -\frac{b}{2a}$;
- 3. Xác định toạ độ các giao điểm của parabol với trục tung, trục hoành (nếu có) và một vài điểm đặc biệt trên parabol;
- 4. Vẽ parabol.
---
*14*

Ví dụ 2. a) Vẽ parabol $y = -2x^2 - 2x + 4$.
b) Từ đồ thị, hãy tìm khoảng đồng biến, nghịch biến và giá trị lớn nhất của hàm số $y = -2x^2 - 2x + 4$.
Giải
a) Ta có $a = -2 < 0$ nên parabol quay bề lõm xuống dưới. Đình $I\left(-\frac{1}{2}; \frac{9}{2}\right)$. Trục đối xứng $x = -\frac{1}{2}$. Giao điểm của đồ thị với trục Oy là $A(0; 4)$. Parabol cắt trục hoành tại hai điểm có hoành độ là nghiệm của phương trình $-2x^2 - 2x + 4 = 0$, tức là $x = 1$ và $x = -2$ (H.6.12).
> *Hình 6.12*

Để vẽ đồ thị chính xác hơn, ta có thể lấy thêm điểm đối xứng với $A$ qua trục đối xứng $x = -\frac{1}{2}$ là $B(-1; 4)$.
b) Từ đồ thị ta thấy:
- Hàm số $y = -2x^2 - 2x + 4$ đồng biến trên $(-\infty; -\frac{1}{2})$, nghịch biến trên $(-\frac{1}{2}; +\infty)$;
- Giá trị lớn nhất của hàm số là $y = \frac{9}{2}$, khi $x = -\frac{1}{2}$.
Lpolation 2. Vẽ parabol $y = 3x^2 - 10x + 7$. Từ đó tìm khoảng đồng biến, nghịch biến và giá trị nhỏ nhất của hàm số $y = 3x^2 - 10x + 7$.
Nhận xét. Từ đồ thị hàm số $y = ax^2 + bx + c$ ($a \neq 0$), ta suy ra tính chất của hàm số $y = ax^2 + bx + c$ ($a \neq 0$):
<table><thead><tr><th>Với $a > 0$</th><th>Với $a < 0$</th></tr></thead><tbody><tr><td>Hàm số nghịch biến trên khoảng $(-\infty; -\frac{b}{2a})$;</td><td>Hàm số đồng biến trên khoảng $(-\infty; -\frac{b}{2a})$;</td></tr><tr><td>Hàm số đồng biến trên khoảng $(-\frac{b}{2a}; +\infty)$;</td><td>Hàm số nghịch biến trên khoảng $(-\frac{b}{2a}; +\infty)$;</td></tr><tr><td>$-\frac{\Delta}{4a}$ là giá trị nhỏ nhất của hàm số.</td><td>$-\frac{\Delta}{4a}$ là giá trị lớn nhất của hàm số.</td></tr></tbody></table>
Vận dụng 2. Bạn Nam đứng dưới chân cầu vượt ba tầng ở nút giao ngã ba Huế, thuộc thành phố Đà Nẵng để ngắm cầu vượt (H.6.13). Biết rằng trụ tháp cầu có dạng đường parabol, khoảng cách giữa hai chân trụ tháp khoảng 27 m, height của trụ tháp tính từ điểm trên mặt đất cách chân trụ tháp 2,26 m là 20 m. Hãy giúp bạn Nam ước lượng độ cao của đình trụ tháp cầu (so với mặt đất).
Hướng dẫn
Chọn hệ trục toạ độ Oxy sao cho một chân trụ tháp đặt tại gốc toạ độ, chân còn lại đặt trên tia Ox. Khi đó trụ tháp là một phần của đồ thị hàm số dạng $y = ax^2 + bx$.
> *Hình 6.13. Cầu vượt ba tầng ở nút giao ngã ba Huế thuộc thành phố Đà Nẵng.*

---
*15*

## BÀI TẬP

6.7. Vẽ các đường parabol sau:
a) $y = x^2 - 3x + 2$;

c) $y = x^2 + 2x + 1$;

b) $y = -2x^2 + 2x + 3$;

d) $y = -x^2 + x - 1$.

6.8. Từ các parabol đã vẽ ở Basset 6.7, hãy cho biết khoảng đồng biến và khoảng nghịch biến của mỗi hàm số bậc hai tương ứng.
6.9. Xác định parabol $y = ax^2 + bx + 1$, trong mỗi trường hợp sau:
- a) Đi qua hai điểm $A(1; 0)$ và $B(2; 4)$;
- b) Đi qua điểm $A(1; 0)$ và có trục đối xứng $x = 1$;
- c) Có định $l(1; 2)$;
- d) Đi qua điểm $A(-1; 6)$ và có tung độ định $-0,25$.
6.10. Xác định parabol $y = ax^2 + bx + c$, biết rằng parabol đó đi qua điểm $A(8; 0)$ và có định là $l(6; -12)$.
6.11. Gọi (P) là đồ thị hàm số bậc hai $y = ax^2 + bx + c$. Hãy xác định dấu của hệ số $a$ và biết thức $\Delta$, trong mỗi trường hợp sau:
- a) (P) nằm hoàn toàn phía trên trục hoành;
- b) (P) nằm hoàn toàn phía dưới trục hoành;
- c) (P) cắt trục hoành tại hai điểm phân biệt và có định nằm phía dưới trục hoành;
- d) (P) tiếp xúc với trục hoành và nằm phía trên trục hoành.
6.12. Hai bạn An và Bình trao đổi với nhau.
An nói: Tớ đọc ở một tài liệu thấy nói rằng cổng Trường Đại học Bách khoa Hà Nội (H.6.14) có dạng một parabol, khoảng cách giữa hai chân cổng là 8 m và chiều cao của cổng tính từ một điểm trên mặt đất cách chân cổng 0,5 m là 2,93 m. Từ đó tớ tính ra được chiều cao của cổng parabol đó là 12 m.
Sau một hồi suy nghĩ, Bình nói: Nếu dữ kiện như bạn nói, thì chiều cao của cổng parabol mà bạn tính ra ở trên là không chính xác.
Dựa vào thông tin mà An đọc được, em hãy tính chiều cao của cổng Trường Đại học Bách khoa Hà Nội để xem kết quả bạn An tính được có chính xác không
> *Hình 6.14. Cổng parabol của trường Đại học Bách khoa Hà Nội*

6.13. Bác Hùng dùng 40 m dưới thế phàm rào thành một mảnh vường hình chữ nhật để trồng rau.
- a) Tính diện tích mảnh vường hình chữ nhật rào được theo chiều rộng $x$ (mét) của nó.
- b) Tìm kích thước của mảnh vường hình chữ nhật có diện tích lớn nhất mà bác Hùng có thể rào được.
6.14. Quỹ đạo của một vật được ném lên từ gốc $O$ (được chọn là điểm ném) trong mặt phẳng toạ độ Oxy là một parabol có phương trình $y = \frac{-3}{1000}x^2 + x$, trong đó $x$ (mét) là khoảng
---
*16*

cách theo phương ngang trên mặt đất từ vị trí của vật đến gốc O, $y$ (mét) là độ cao của vật so với mặt đất (H.6.15).
a) Tìm độ cao cực đại của vật trong quá trình bay.
b) Tính khoảng cách từ điểm chạm đất sau khi bay của vật đến gốc O. Khoảng cách này gọi là tầm xa của quỹ đạo.
> *Hình 6.15*

## Em có biết?

## Một số mô hình toán học sử dụng hàm số bậc hai

Hàm số bậc hai được sử dụng trong nhiều mô hình thực tế. Dưới đây ta xét một số mô hình đơn giản thường gặp.
- Phương trình chuyển động của vật chuyển động thẳng biến đổi đều
$$
y = x_0 + v_0 t + \frac{at^2}{2},
$$

trong đó $x_0$ là toạ độ ban đâu của vật, $v_0$ là vận tốc ban đâu của vật và $a$ là gia tốc của vật (a cùng dấu với $v_0$ nếu vật chuyển động nhanh dẫn đều và ngược dấu với $v_0$ nếu vật chuyển động chậm dẫn đều). Như vậy toạ độ $x(t)$ của vật là một hàm số bậc hai của thời gian $t$.
Nói riêng, khi bỏ qua sức cản của không khí, nếu ném một vật lên trên theo phương thẳng đứng thì chuyển động của vật sẽ chỉ chịu ảnh hưởng của trọng lực và vật sẽ có gia tốc bằng gia tốc trọng trường. Khi đó độ cao (so với mặt đất) của vật tại thời điểm $t$ cho bởi phương trình
$$
y(t) = y_0 + v_0 t - \frac{1}{2}gt^2,
$$

trong đó $y_0$ (mét) là độ cao ban đâu của vật khi ném lên, $v_0$ (m/s) là vận tốc ban đâu của vật và $g$ là gia tốc trọng trường ($g \approx 9,8 \text{ m/s}^2$).
Đặc biệt, khi bỏ qua sức cản không khí, nếu một vật rơi tự do từ độ cao $y_0$ (mét) so với mặt đất thì độ cao $y$ (mét) của nó tại thời điểm $t$ (giây) cho bởi công thức
$$
y(t) = h_0 - \frac{1}{2}gt^2.
$$

- Phương trình chuyển động của vật ném xiên
Một vật được ném từ độ cao $h$ (mét) so với mặt đất, với vận tốc ban đâu $v_0$ (m/s) hợp với phương ngang một góc $\alpha$. Khi đó quỹ đạo chuyển động của vật tuân theo phương trình
$$
y = \frac{-g}{2v_0^2\cos^2\alpha}x^2 + x\tan\alpha + h,
$$

ở đó $x$ (mét) là khoảng cách vật bay được theo phương ngang tính từ mặt đất tại điểm ném, $y$ (mét) là độ cao so với mặt đất của vật trong quá trình bay, $g$ là gia tốc trọng trường. Như vậy quỹ đạo chuyển động của một vật ném xiên là một parabol.
---
*17*

