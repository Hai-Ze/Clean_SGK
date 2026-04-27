# Bai 19 Phương trình đường thẳng

================================================================================

- 6.61. Cho hình chữ nhật $ABCD$ có $AB = 6$ cm, $AD = 13$ cm. Tìm vị trí điểm $M$ trên cạnh $AD$ sao cho $BM = 2MD$.
- 6.62. Trong Vật lí ta biết rằng, khi một vật được ném xiên với vận tốc ban đâu $v_0$, góc ném hợp với phương ngang $Ox$ một góc $\alpha$, nếu ta bỏ qua sức cản của không khí và gió, vật chỉ chịu tác động của trọng lực với gia tốc trọng trường $g \approx 9,8$ m/s$^2$, thì độ cao $y$ (so với mặt đất) của vật phụ thuộc vào khoảng cách theo phương ngang $x$ (tính đến mặt đất tại điểm ném) theo một hàm số bậc hai cho bởi công thức
$$
y = \frac{-g}{2v_0^2 \cos^2 \alpha} x^2 + x \tan \alpha.
$$

Như vậy quỹ đạo chuyển động của vật là một phần của đường parabol. Hãy xác định
a) Các hệ số $a$, $b$ và $c$ của hàm số bậc hai này;
b) độ cao lớn nhất mà vật có thể đạt được;
c) Giả sử vận tốc ban đâu $v_0$ không đổi. Từ kết quả câu b) hãy xác định góc ném $\alpha$ để độ cao lớn nhất của vật đạt giá trị lớn nhất.
d) Một quả bóng được đá từ mặt đất lên cao với vận tốc ban đâu $v_0 = 20$ m/s và góc đá so với phương ngang là $\alpha = 45^\circ$. Khi quả bóng ở độ cao trên 5 m thì khoảng cách theo phương ngang từ vị trí của quả bóng đến vị trí đá bóng nằm trong khoảng nào (làm tròn kết quả đến hàng phần trăm)?
- 6.63. Một công ty kinh doanh máy tính cầm tay thấy rằng khi bán máy ở mức giá $x$ (nghìn đồng) một chiếc thì số lượng máy bán được $n$ cho bởi phương trình $n = 1\,200\,000 - 1\,200x$.
a) Tìm công thức biểu diễn doanh thu $R$ như là hàm số của đơn giá $x$. Tìm miền xác định của hàm số $R = R(x)$.
b) máy tính được bán ở đơn giá nào sẽ cho doanh thu lớn nhất? Tính doanh thu lớn nhất và số máy tính bán được trong trường hợp đó.
c) Với đơn giá nào thì công ty sẽ đạt được doanh thu trên 200 tỉ đồng (làm tròn đến nghìn đồng)?
---
*27*

CHƯƠNG VII PHƯƠNG PHÁP TOẠ ĐỘ TRONG MẠT PHỂNG
BÀI 19
## PHƯƠNG TRÌNH ĐƯỜNG THỂNG

## A – Kiến thức cần nhớ

- Vecto $\vec{n}$ khác $\vec{0}$ được gọi là vecto pháp tuyến của đường thẳng $\Delta$ nếu giá của nó vuông góc với $\Delta$.
- Trong mặt phẳng toạ độ, mọi đường thẳng đều có phương trình tổng quát dạng $ax + by + c = 0$, với $a$ và $b$ không đồng thời bằng 0.
- Phương trình đường thẳng đi qua $M(x_0; y_0)$ và nhận vecto $\vec{n}(a; b)$ là vecto pháp tuyến có dạng $a(x - x_0) + b(y - y_0) = 0$ hay $ax + by - ax_0 - by_0 = 0$.
- Mỗi phương trình dạng $ax + by + c = 0$ ($a$ và $b$ không đồng thời bằng 0) đều là phương trình tổng quát của một đường thẳng, nhận $\vec{n}(a; b)$ là vecto pháp tuyến.
- Vecto $\vec{u}$ khác $\vec{0}$ được gọi là vecto chỉ phương của đường thẳng $\Delta$ nếu giá của nó song song hoặc trùng với $\Delta$.
- Nếu $\vec{n}(a; b)$ là một vecto pháp tuyến của $\Delta$ thì $\vec{u}(-b; a)$ và $\vec{v}(b; -a)$ là các vecto chỉ phương của $\Delta$.
- Nếu $\vec{u}(a; b)$ là một vecto chỉ phương của $\Delta$ thì $\vec{n}_1(-b; a)$ và $\vec{n}_2(b; -a)$ là các vecto pháp tuyến của $\Delta$.
- Đường thẳng $\Delta$ đi qua điểm $M(x_0; y_0)$ và nhận $\vec{u}(a; b)$ là vecto chỉ phương.
Khi đó phương trình tham số của đường thẳng $\Delta$ là $\begin{cases} x = x_0 + at \\ y = y_0 + bt. \end{cases}$
## B – Ví dụ

Ví dụ 1. Trong mặt phẳng $Oxy$, cho điểm $M(-1; 2)$ và hai vecto $\vec{n}(3; -2)$, $\vec{u}(2; 1)$.
---
*28*

a) Lập phương trình tổng quát của đường thẳng đi qua $M$ nhận vecto $\vec{n}$ là vecto pháp tuyến.
b) Lập phương trình tham số của đường thẳng đi qua $M$ nhận vecto $\vec{u}$ là vecto chỉ phương.
c) Lập phương trình đường thẳng đi qua $M$ có hệ số góc bằng 3.
###

a) Áp dụng công thức ta có phương trình tổng quát của đường thẳng cần tìm là
$$
3(x+1)-2(y-2)=0 \Leftrightarrow 3x-2y+7=0.
$$

b) Áp dụng công thức ta có phương trình tham số của đường thẳng cần tìm là
$$
\begin{cases} x = -1+2t \\ y = 2+t. \end{cases}
$$

c) Phương trình đường thẳng đi qua $M$ có hệ số góc bằng 3 là $y = 3(x+1)+2$ hay $y = 3x+5$.
###

- Phương trình tham số của một đường thẳng có thể có hình thức khác nhau do cách chọn điểm đi qua và vecto chỉ phương.
- Phương trình đường thẳng $d$ đi qua điểm $M(x_0; y_0)$, có hệ số góc $k$ là:
$$
d: y = k(x - x_0) + y_0.
$$

Ví dụ 2. Trong mặt phẳng $Oxy$, cho ba điểm $A(-1;0)$, $B(1;2)$ và $C(3;3)$.
a) Lập phương trình tham số của đường thẳng $AB$.
b) Lập phương trình đường trung trực của đoạn $AB$.
c) Tìm điểm $D$ thuộc đường thẳng $AB$ sao cho $CD = 5$.
###

a) Đường thẳng $AB$ nhận vecto $\overline{AB} = (2;2)$ là một vecto chỉ phương. Khi đó đường thẳng $AB$ đi qua điểm $A$ và nhận $\vec{u}(1;1)$ là một vecto chỉ phương nên
đường thẳng $AB$ có phương trình tham số là $\begin{cases} x = -1+t \\ y = t. \end{cases}$
b) Trung điểm của đoạn thẳng $AB$ là $M = \left(\frac{-1+1}{2}; \frac{0+2}{2}\right) = (0;1)$. Đường trung trực $\Delta$ của $AB$ vuông góc với $AB$ nên nó nhận vecto $\overline{AB} = (2;2)$ là một vecto
---
*29*

pháp tuyến và đi qua trung điểm $M(0;1)$ của đoạn thẳng $AB$. Do đó phương trình đường thẳng $\Delta$ là
$$
2(x - 0) + 2(y - 1) = 0 \Leftrightarrow x + y - 1 = 0.
$$

c) Do điểm $D$ thuộc đường thẳng $AB$ nên toạ độ của $D$ có dạng $D(-1+t;t)$. Khi đó ta có
$$
CD = \sqrt{(t-4)^2 + (t-3)^2} = 5 \Leftrightarrow (t-4)^2 + (t-3)^2 = 25 \Leftrightarrow 2t^2 - 14t = 0.
$$

Giải phương trình ta có $t_1 = 0, t_2 = 7$. vậy có hai điểm $D$ thoả mãn là $D_1(-1;0), D_2(6;7)$.
### Lưu ý

Để tìm toạ độ của một điểm trên một đường thẳng, ta lập phương trình đường thẳng đó dưới dạng tham số và gọi toạ độ của điểm cần tìm theo một tham số. Khi đó, ta chỉ cần một điều kiện để tìm ra tham số, và từ đó suy ra điểm cần tìm.
**Ví dụ 3.** Trong mặt phẳng $Oxy$, cho tam giác $MNP$ có $M(2;1)$, $N(-3;0)$ và $P(1;4)$.
a) Lập phương trình tổng quát của đường cao kẻ từ $M$ của tam giác $MNP$.
b) Lập phương trình tổng quát của đường thẳng $MN$.
c) Lập phương trình tổng quát của đường trung tuyến kẻ từ $M$ của tam giác $MNP$.
### Giải

a) Đường cao kẻ từ $M$ của tam giác $MNP$ là đường thẳng đi qua $M$ và vuông góc với $NP$ nên nhận vecto $\overline{NP}$ là một vecto pháp tuyến. Ta có $\overline{NP} = (4;4)$ và $M(2;1)$, vậy phương trình tổng quát của đường cao kẻ từ $M$ là
$$
4(x - 2) + 4(y - 1) = 0 \Leftrightarrow x + y - 3 = 0.
$$

b) Đường thẳng $MN$ nhận vecto $\overline{MN}(-5;-1)$ là một vecto chỉ phương nên nhận vecto $\vec{n}(1;-5)$ là một vecto pháp tuyến. Phương trình tổng quát của đường thẳng $MN$ đi qua điểm $M(2;1)$ và có một vecto pháp tuyến $\vec{n}(1;-5)$ là
$$
1(x - 2) - 5(y - 1) = 0 \Leftrightarrow x - 5y + 3 = 0.
$$

c) Đường trung tuyến $\Delta$ kẻ từ $M$ của tam giác $MNP$ đi qua $M(2;1)$ và trung điểm của $NP$ là $I(-1;2)$, do đó $\Delta$ nhận $\overline{MI}(-3;1)$ là một vecto chỉ phương. Khi đó $\Delta$ nhận vecto $\vec{n}(1;3)$ là một vecto pháp tuyến. Phương trình tổng quát của đường trung tuyến đó là
$$
1(x - 2) + 3(y - 1) = 0 \Leftrightarrow x + 3y - 5 = 0.
$$

---
*30*

