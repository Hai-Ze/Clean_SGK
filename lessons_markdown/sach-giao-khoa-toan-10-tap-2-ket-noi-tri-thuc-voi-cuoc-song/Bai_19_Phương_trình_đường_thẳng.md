# Bai 19 Phương trình đường thẳng

================================================================================

6.33. Giải các phương trình sau:
a) $\sqrt{2x^2 - 14} = x - 1$;

b) $\sqrt{-x^2 - 5x + 2} = \sqrt{x^2 - 2x - 3}$.

6.34. Một công ty bắt đâu sản xuất và bán một loại máy tính xách tay từ năm 2018. Số lượng loại máy tính đó bán được trong hai năm liên tiếp 2018 và 2019 lần lượt là 3,2 nghìn và 4 nghìn chiếc. Theo nghiên cứu dự báo thị trường của công ty, trong khoảng 10 năm kể từ năm 2018, số lượng máy tính loại đó bán được mỗi năm có thể được xấp xỉ bởi một hàm số bậc hai.
Giả sử $t$ là thời gian (theo đơn vị năm) tính từ năm 2018. Số lượng loại máy tính đó bán được trong năm 2018 và năm 2019 lần lượt được biểu diễn bởi các điểm (0; 3,2) và (1; 4). Giả sử điểm (0; 3,2) là đỉnh đồ thị của hàm số bậc hai này.
a) Lập công thức của hàm số mô tả số lượng máy tính xách tay bán được qua từng năm.
b) Tính số lượng máy tính xách tay đó bán được trong năm 2024.
c) reachable from 2018 to 2024
KẾT NỐI TRI THỨC VỚI CUỘC SỐNG
---
*29*

## CHƯƠNG VII PHƯƠNG PHÁP TOẠ ĐỘ TRONG MẠT PHẢNG

Sau điểm và vecto, những đối tượng khác của hình học phẳng như đường thẳng, đường tròn, ... sẽ lần lượt được đại số hoá ở chương này. Đối với mỗi đối tượng hình học đó, trước hết ta đưa ra đối tượng đại số tương ứng, được gọi là phương trình của nó. Các mối quan hệ, công thức tính toán hình học sẽ được thể hiện theo các yếu tố của phương trình tương ứng.
Nhờ đại số hoá hình học, ta có thể dùng ngôn ngữ và phương pháp của đại số để diễn đạt và học tập hình học. Ngoài ra, đại số hoá hình học là bước quan trọng cho phép ta dùng ngôn ngữ của máy tính để diễn đạt hình học. Nhờ đó, ta có thể sử dụng công nghệ thông tin trong học tập và áp dụng hình học, chẳng hạn, các phần mềm vẽ hình như GeoGebra (dùng trong học tập), Autocad (dùng trong vẽ thiết kế) đều sử dụng các kiến thức hình học.
###�Bài 19 PHƯƠNG TRÌNH ĐƯỜNG THẢNG

#### THUẬT NGỮ

- Vecto chỉ phương
- Vecto pháp tuyến
- Phương trình tổng quát
- Phương trình tham số
#### KIẾN THỨC, KĨ NĂNG

- Mô tả phương trình tổng quát và phương trình tham số của đường thẳng.
- Lập phương trình của đường thẳng khi biết một điểm và một vecto pháp tuyến hoặc một điểm và một vecto chỉ phương hoặc hai điểm.
- Giải thích mối liên hệ giữa đồ thị hàm bậc nhất và đường thẳng.
- Vận dụng kiến thức về phương trình đường thẳng để giải một số bài toán có liên quan đến thực tiễn.
Đường thẳng là một tập hợp điểm, được xác định bởi tính chất đặc trưng của các điểm thuộc đường thẳng đó. Do vậy, ta có thể đại số hoá đường thẳng bằng cách thể hiện tính chất đặc trưng đó bởi điều kiện đại số đối với toạ độ của các điểm tương ứng.
---
*30*

## # 1. PHƯƠNG TRÌNH TỔNG QUÁT CỦA ĐƯỜNG THỂNG

- HĐ1. Cho vecto $\vec{n} \neq \vec{0}$ và điểm A. Tìm tập hợp những điểm M sao cho $\overline{AM}$ vuông góc với $\vec{n}$.
> *Hình 7.1a*

Vecto $\vec{n}$ khác $\vec{0}$ được gọi là **vecto pháp tuyến** của đường thẳng $\Delta$ nếu giá của nó vuông góc với $\Delta$.
> *Hình 7.1b*

## NHẬN XÉT

- * Nếu $\vec{n}$ là vecto pháp tuyến của đường thẳng $\Delta$ thì $k\vec{n} (k \neq 0)$ cũng là vecto pháp tuyến của $\Delta$.
- * Đường thẳng hoàn toàn xác định nếu biết một điểm và một vecto pháp tuyến của nó.
- Ví dụ 1. Trong mặt phẳng toạ độ, cho tam giác có ba định là $A(3; 1)$, $B(4; 0)$, $C(5; 3)$. Hãy chỉ ra một vecto pháp tuyến của đường trung trực của đoạn thẳng $AB$ và một vecto pháp tuyến của đường cao kẻ từ $A$ của tam giác $ABC$.
###

Đường trung trực của đoạn thẳng $AB$ vuông góc với $AB$ nên có vecto pháp tuyến $\overline{AB}(1; -1)$.
Đường cao kẻ từ $A$ của tam giác $ABC$ vuông góc với $BC$ nên có vecto pháp tuyến $\overline{BC}(1; 3)$.
- HĐ2. Trong mặt phẳng toạ độ, cho đường thẳng $\Delta$ đi qua điểm $A(x_0; y_0)$ và có vecto pháp tuyến $\vec{n}(a; b)$. Chứng minh rằng điểm $M(x; y)$ thuộc $\Delta$ khi và chỉ khi
$$
a(x - x_0) + b(y - y_0) = 0. \quad (1)
$$

## NHẬN XÉT

Trong HĐ2, nếu đặt $c = -ax_0 - by_0$ thì (1) còn được viết dưới dạng $ax + by + c = 0$ và được gọi là phương trình tổng quát của $\Delta$. Như vậy, điểm $M(x; y)$ thuộc đường thẳng $\Delta$ khi và chỉ khi toạ độ của nó thoả mãn phương trình tổng quát của $\Delta$.
Trong mặt phẳng toạ độ, mọi đường thẳng đều có **phương trình tổng quát** dạng $ax + by + c = 0$, với $a$ và $b$ không đồng thời bằng 0. Ngược lại, mỗi phương trình dạng $ax + by + c = 0$, với $a$ và $b$ không đồng thời bằng 0, đều là phương trình của một đường thẳng, nhận $\vec{n}(a; b)$ là một vecto pháp tuyến.
- Ví dụ 2. Trong mặt phẳng toạ độ, lập phương trình tổng quát của đường thẳng $\Delta$ đi qua điểm $A(2; 1)$ và nhận $\vec{n}(3; 4)$ là một vecto pháp tuyến.
###

Đường thẳng $\Delta$ có phương trình là $3(x - 2) + 4(y - 1) = 0$ hay $3x + 4y - 10 = 0$.
---
*31*

- L induy tập 1. Trong mặt phẳng toạ độ, cho tam giác có ba đỉnh $A(-1; 5)$, $B(2; 3)$, $C(6; 1)$. Lập phương trình tổng quát của đường cao kẻ từ $A$ của tam giác $ABC$.
- Ví dụ 3. Trong mặt phẳng toạ độ, lập phương trình đường thẳng $\Delta$ đi qua điểm $A(0; b)$ và có vecto pháp tuyến $\vec{n}(a; -1)$, với $a, b$ là các số cho trước. Đường thẳng $\Delta$ có mối liên hệ gì với đồ thị của hàm số $y = ax + b$.
Giải
Đường thẳng $\Delta$ có phương trình là $a(x - 0) - 1(y - b) = 0$ hay $ax - y + b = 0$.
Đường thẳng $\Delta$ là tập hợp những điểm $M(x; y)$ thoả mãn $ax - y + b = 0$ (hay là, $y = ax + b$).
Do đó, đồ thị của hàm số $y = ax + b$ chính là đường thẳng $\Delta$: $ax - y + b = 0$.
- L induy tập 2. Hãy chỉ ra một vecto pháp tuyến của đường thẳng $\Delta$: $y = 3x + 4$.
Nhận xét. Trong mặt phẳng toạ độ, cho đường thẳng $\Delta$: $ax + by + c = 0$.
- Nếu $b = 0$ thì phương trình $\Delta$ có thể đưa về dạng $x = m$ (với $m = -\frac{c}{a}$) và $\Delta$ vuông góc với $Ox$.
- Nếu $b \neq 0$ thì phương trình $\Delta$ có thể đưa về dạng $y = nx + p$ (với $n = -\frac{a}{b}$, $p = -\frac{c}{b}$).
## 2. PHƯƠNG TRÌNH THAM SỐ CỦA ĐƯỜNG THẢNG

- H03. Trong Hình 7.2a, nếu một vật thể chuyển động với vecto vận tốc bằng $\vec{v}$ và đi qua $A$ thì nó di chuyển trên đường nào?
Vecto $\vec{u}$ khác $\vec{0}$ được gọi là vecto chỉ phương của đường thẳng $\Delta$ nếu giá của nó song song hoặc trùng với $\Delta$.
> *Hình 7.2a*

Nhận xét
- Nếu $\vec{u}$ là vecto chỉ phương của đường thẳng $\Delta$ thì $k\vec{u} (k \neq 0)$ cũng là vecto chỉ phương của $\Delta$.
- Đường thẳng hoàn toàn xác định nếu biết một điểm và một vecto chỉ phương của nó.
- Hai vecto $\vec{n}(a; b)$ và $\vec{u}(-b; a)$ vuông góc với nhau nên nếu $\vec{n}$ là vecto pháp tuyến của đường thẳng $\Delta$ thì $\vec{u}$ là vecto chỉ phương của đường thẳng đó và ngược lại.
> *Hình 7.2b*

- Ví dụ 4. Trong mặt phẳng toạ độ, cho $A(3; 2)$, $B(1; -4)$. Hãy chỉ ra hai vecto chỉ phương của đường thẳng $AB$.
Giải
Đường thẳng $AB$ nhận $\overline{AB}(-2; -6)$ là một vecto chỉ phương.
Lấy $\vec{u} = -\frac{1}{2}\overline{AB} = (1; 3)$, khi đó $\vec{u}$ cũng là một vecto chỉ phương của đường thẳng $AB$.
---
*32*

- Luyên tập 3. Hãy chỉ ra một vecto chỉ phương của đường thẳng $\Delta: 2x - y + 1 = 0$.
- HĐ4. Chuyển động của một vật thể được thể hiện trên mặt phẳng Oxy. Vật thể khởi hành từ $A(2; 1)$ và chuyển động thẳng đều với vecto vận tốc là $\vec{v}(3; 4)$.
- a) Hỏi vật thể chuyển động trên đường thẳng nào (chỉ ra điểm đi qua và vecto chỉ phương của đường thẳng đó)?
- b) Chứng minh rằng, tại thời điểm $t$ ($t > 0$) tính từ khi khởi hành, vật thể ở vị trí có toạ độ là $(2+3t; 1+4t)$.
Cho đường thẳng $\Delta$ đi qua điểm $A(x_0; y_0)$ và có vecto chỉ phương $\vec{u}(a; b)$. Khi đó điểm $M(x; y)$ thuộc đường thẳng $\Delta$ khi và chỉ khi tồn tại số thực $t$ sao cho $\overline{AM} = t\vec{u}$, hay
$$
\begin{cases} x = x_0 + at \\ y = y_0 + bt. \end{cases} \qquad (2)
$$

Hệ (2) được gọi là phương trình tham số của đường thẳng $\Delta$ ($t$ là tham số).
- Ví dụ 5. Lập phương trình tham số của đường thẳng $\Delta$ đi qua điểm $A(2; -3)$ và có vecto chỉ phương $\vec{u}(4; -1)$.
Giải
Phương trình tham số của đường thẳng $\Delta$ là
$$
\begin{cases} x = 2 + 4t \\ y = -3 - t. \end{cases}
$$

- Luyên tập 4. Lập phương trình tham số của đường thẳng $\Delta$ đi qua điểm $M(-1; 2)$ và song song với đường thẳng $d: 3x - 4y - 1 = 0$.
- Ví dụ 6. Lập phương trình tham số của đường thẳng đi qua hai điểm $A(2; 3)$ và $B(1; 5)$.
Giải
Đường thẳng $AB$ đi qua $A(2; 3)$ và có vecto chỉ phương $\overline{AB} = (-1; 2)$, do đó có phương trình
$$
\text{tham số là } \begin{cases} x = 2 - t \\ y = 3 + 2t. \end{cases}
$$

- Luyên tập 5. Lập phương trình tham số và phương trình tổng quát của đường thẳng đi qua hai điểm phân biệt $A(x_1; y_1)$, $B(x_2; y_2)$ cho trước.
---
*33*

Vận dụng. Việc quy đổi nhiệt độ giữa đơn vị độ C (Anders Celsius, 1 701 – 1 744) và đơn vị độ F (Daniel Fahrenheit, 1 686 – 1 736) được xác định bởi hai mốc sau:
Nước đóng băng ở 0°C, 32°F;
Nước sôi ở 100°C, 212°F.
Trong quy đổi đó, nếu $a^\circ\text{C}$ tương ứng với $b^\circ\text{F}$ thì trên mặt phẳng toạ độ Oxy, điểm $M(a; b)$ thuộc đường thẳng đi qua $A(0; 32)$ và $B(100; 212)$.
Hỏi 0°F, 100°F tương ứng với bao nhiêu độ C?
> *Nhiệt kế dùng hai đơn vị đo là độ F và độ C*

## BÀI TẬP

7.1. Trong mặt phẳng toạ độ, cho $\vec{n} = (2; 1)$, $\vec{v} = (3; 2)$, $A(1; 3)$, $B(-2; 1)$.
a) Lập phương trình tổng quát của đường thẳng $\Delta_1$ đi qua $A$ và có vecto pháp tuyến $\vec{n}$.
b) Lập phương trình tham số của đường thẳng $\Delta_2$ đi qua $B$ và có vecto chỉ phương $\vec{v}$.
c) Lập phương trình tham số của đường thẳng $AB$.
7.2. Lập phương trình tổng quát của các trục toạ độ.
7.3. Cho hai đường thẳng $\Delta_1: \begin{cases} x = 1 + 2t \\ y = 3 + 5t \end{cases}$ và $\Delta_2: 2x + 3y - 5 = 0$.
a) Lập phương trình tổng quát của $\Delta_1$.
b) Lập phương trình tham số của $\Delta_2$.
7.4. Trong mặt phẳng toạ độ, cho tam giác $ABC$ có $A(1; 2)$, $B(3; 0)$ và $C(-2; -1)$.
a) Lập phương trình đường cao kẻ từ $A$.
b) Lập phương trình đường trung tuyến kẻ từ $B$.
7.5. (Phương trình đoạn chắn của đường thẳng) Chứng minh rằng, đường thẳng đi qua hai điểm $A(a; 0)$, $B(0; b)$ với $ab \neq 0$ (H.7.3) có phương trình là
$$
\frac{x}{a} + \frac{y}{b} = 1.
$$

> *Hình 7.3*

7.6. Theo Google Maps, sân bay Nội_Bài có vĩ độ 21,2° Bắc, kinh độ 105,8° Đông, sân bay Đà Nẵng có vĩ độ 16,1° Bắc, kinh độ 108,2° Đông. Một máy bay, bay từ Nội_Bài đến sân bay Đà Nẵng. tại thời điểm $t$ giờ, tính từ lúc xuất phát, máy bay ở vị trí có vĩ độ $x^\circ$ Bắc, kinh độ $y^\circ$ Đông được tính theo công thức
---
*34*

