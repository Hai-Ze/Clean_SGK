# Bai 06 Vecto trong không gian

================================================================================

- 1.37. Cho hàm số $y = f(x)$ xác định trên $\mathbb{R} \setminus \{1; 3\}$, liên tục trên mỗi khoảng xác định và có bảng biến thiên như sau:
Khẳng định nào sau đây là sai?
- A. Đường thẳng $y = 1$ là tiệm cận ngang của đồ thị hàm số đã cho.
- B. Đường thẳng $y = -1$ là tiệm cận ngang của đồ thị hàm số đã cho.
- C. Đường thẳng $x = 3$ là tiệm cận đứng của đồ thị hàm số đã cho.
- D. Đường thẳng $x = 1$ là tiệm cận đứng của đồ thị hàm số đã cho.
- 1.38. Đồ thị trong Hình 1.37 là đồ thị của hàm số:
A. $y = \frac{x+2}{x+1}$.

B. $y = \frac{2x+1}{x+1}$.

C. $y = \frac{x-1}{x+1}$.

D. $y = \frac{x+3}{1-x}$.

> *Hình 1.37*

- 1.39. Đồ thị trong Hình 1.38 là đồ thị của hàm số:
A. $y = x - \frac{1}{x+1}$.

B. $y = \frac{2x+1}{x+1}$.

C. $y = \frac{x^2 - x + 1}{x+1}$.

D. $y = \frac{x^2 + x + 1}{x+1}$.

> *Hình 1.38*

## B - TỰ LUẬN

- 1.40. Xét chiều biến thiên và tìm các cực trị (nếu có) của các hàm số sau:
a) $y = x^3 - 3x^2 + 3x - 1$;

b) $y = x^4 - 2x^2 - 1$;

c) $y = \frac{2x-1}{3x+1}$;

d) $y = \frac{x^2 + 2x + 2}{x+1}$.

---
*43*

- 1.41. Tim giá trị lớn nhất và giá trị nhỏ nhất (nếu có) của các hàm số sau:
a) $y = \frac{2x+1}{3x-2}$ trên half khoảng $[2; +\infty)$;

b) $y = \sqrt{2-x^2}$.

- 1.42. Tim các tiệm cận của mỗi đồ thị hàm số sau:
a) $y = \frac{3x-2}{x+1}$;

b) $y = \frac{x^2+2x-1}{2x-1}$.

- 1.43. Khảo sát sự biến thiên và vẽ đồ thị của các hàm số sau:
a) $y = -x^3 + 6x^2 - 9x + 12$;

b) $y = \frac{2x-1}{x+1}$;

c) $y = \frac{x^2-2x}{x-1}$.

- 1.44. Xét một thấu kính hội có tiêu cự $f$ (H.1.39). Khoảng cách $p$ từ vật đến thấu kính liên hệ với khoảng cách $q$ từ ảnh đến thấu kính bởi hệ thức:
$$
\frac{1}{p} + \frac{1}{q} = \frac{1}{f}.
$$

> *Hình 1.39*

- a) Viết công thức tính $q = g(p)$ như một hàm số của biến $p \in (f; +\infty)$.
- b) Tính các giới hạn $\lim_{p \to +\infty} g(p)$; $\lim_{p \to f^+} g(p)$ và giải thích ý nghĩa các kết quả này.
- c) Lập bảng biến thiên của hàm số $q = g(p)$ trên khoảng $(f; +\infty)$.
- 1.45. Dân số của một quốc gia sau $t$ (năm) kể từ năm 2023 được ước tính bởi công thức:
$$
N(t) = 100e^{0,012t} \quad (N(t) \text{ được tính bằng triệu người, } 0 \le t \le 50).
$$

- a) Ước tính dân số của quốc gia này vào các năm 2030 và 2035 (kết quả tính bằng triệu người, làm tròn kết quả đến chữ số thập phân thứ ba).
- b) Xem $N(t)$ là hàm số của biến số $t$ xác định trên đoạn $[0; 50]$. Xét chiều biến thiên của hàm số $N(t)$ trên đoạn $[0; 50]$.
- c) Đạo hàm của hàm số $N(t)$ biểu thị tốc độ tăng dân số của quốc gia đó (tính bằng triệu người/năm). Vào năm nào tốc độ tăng dân số của quốc gia đó là 1,6 triệu người/năm?
- 1.46. Một đường dây điện được nối từ một nhà máy điện ở $A$ đến một hòn đảo ở $C$ như
Hình 1.40. Khoảng cách từ $C$ đến $B$ là 4 km. Bờ biển chạy thẳng từ $A$ đến $B$ với khoảng cách là 10 km. Tổng chi phí lắp đặt cho 1 km dây điện trên biển là 50 triệu đồng, còn trên đất liền là 30 triệu đồng. Xác định vị trí điểm $M$ trên đoạn $AB$ (điểm nối dây từ đất liền ra đảo) để tổng chi phí lắp đặt là nhỏ nhất.
> *Hình 1.40*

---
*44*

## CHƯƠNG II ### VECTƠ VÀ HỆ TRỤC TOẠ ĐỘ TRONG KHÔNG GIAN

Vecto trong mặt phẳng là một công cụ hữu hiệu để biểu diễn các đối tượng hình học và các đại lượng có hướng trong mặt phẳng. Với mục đích tương tự, người ta cũng đưa ra khái niệm vecto trong không gian. Khái niệm này là cơ sở để xây dựng toạ độ trong không gian, từ đó cho phép đại số hoá các bài toán hình học không gian và giải quyết chúng bằng các biến đổi đại số.
Tờ tiền 200 Phò-răng của Thụy Sĩ gọi lên hình ảnh về một hệ toạ độ trong không gian.
### Bass 6 ### VECTƠ TRONG KHÔNG GIAN

#### THUẬT NGỮ

Vecto trong không gian
#### KIẾN THỨC, KĨ NĂNG

- NHận biết vecto trong không gian.
- NHận biết và thực hiện các phép toán vecto trong không gian.
Ở lớp 10, ta đã biết về vecto trong mặt phẳng và biết sử dụng vecto để biểu thị các đại lượng có hướng và độ lớn trong mặt phẳng, ví dụ như vận tốc hay lực. Đối với các đại lượng có hướng trong không gian, ta có thể sử dụng vecto để biểu diễn chúng hay không? Các phép toán vecto trong trường hợp này giống và khác như thế nào với các phép toán vecto trong mặt phẳng?
Hình 2.1. Các mũi tên chỉ đường gọi lên hình ảnh về vecto trong không gian.
---
*45*

## # 1. VECTƠ TRONG KHÔNG GIAN

## HĐ1. NHận biết vecto trong không gian

Trong Hình 2.2, lực căng dây (được tạo ra bởi sức nặng của kiện hàng) được thể hiện bởi các đoạn thẳng có mũi tên màu đỏ.
- a) Các đoạn thẳng này cho biết gì về hướng và độ lớn của các lực căng dây?
- b) Các đoạn thẳng này có cùng nằm trong một mặt phẳng không?
> *Hình 2.2*

- Vecto trong không gian là một đoạn thẳng có hướng.
- Độ dài của vecto trong không gian là khoảng cách giữa điểm đâu và điểm cuối của vecto đó.
Hình 2.3 cho ta ví dụ về một số đại lượng có thể được biểu diễn bởi vecto trong không gian. Hãy tìm thêm một số ví dụ tương tự.
> *Hình 2.3. Vận tốc god và vận tốc của máy bay có thể được biểu diễn bởi vecto trong không gian.*

Chú ý. Tương tự như vecto trong mặt phẳng, đối với vecto trong không gian ta cũng có các kí hiệu và khái niệm sau:
- Vecto có điểm đâu là A và điểm cuối là B được kí hiệu là $\overline{AB}$.
- Khi không cần chỉ rõ điểm đâu và điểm cuối của vecto thì vecto còn được kí hiệu là $\vec{a}, \vec{b}, \vec{x}, \vec{y},...$
- Độ dài của vecto $\overline{AB}$ được kí hiệu là $|\overline{AB}|$, độ dài của vecto $\vec{a}$ được kí hiệu là $|\vec{a}|$.
- Đường thẳng đi qua điểm đâu và điểm cuối của một vecto được gọi là giá của vecto đó (H.2.4).
> *Hình 2.4. Đường thẳng d là giá của vecto $\vec{a}$.*

---
*46*

## Ví dụ 1. Cho diện ABCD có độ dài mỗi cạnh bằng 1 (H.2.5).

- a) Có bao nhiêu vecto có điểm đâu là A và điểm cuối là một trong các đỉnh còn lại của diện?
- b) Trong các vecto tìm được ở câu a, những vecto nào có giá nằm trong mặt phẳng (ABC)?
- c) Tính độ dài của các vecto tìm được ở câu a.
Giải
- a) Có ba vecto là $\overline{AB}$, $\overline{AC}$ và $\overline{AD}$.
- b) Trong ba vecto $\overline{AB}$, $\overline{AC}$ và $\overline{AD}$ chỉ có hai vecto $\overline{AB}$ và $\overline{AC}$ có giá nằm trong mặt phẳng (ABC).
- c) Vì diện ABCD có độ dài mỗi cạnh bằng 1 nên $|\overline{AB}| = |\overline{AC}| = |\overline{AD}| = 1$.
> *Hình 2.5*

## Lpolation tập 1. Cho hình lập phương ABCD.A'B'C'D' (H.2.6).

Trong các vecto $\overline{AC}$, $\overline{AD}$, $\overline{AD'}$:
- a) Hai vecto nào có giá cùng nằm trong mặt phẳng (ABCD)?
- b) Hai vecto nào có cùng độ dài?
> *Hình 2.6*

## HĐ2. Hình thành khái niệm hai vecto cùng phương, cùng hướng/ngược hướng, hai vecto bằng nhau trong không gian

Cho hình hợp ABCD.A'B'C'D' (H.2.7).
- a) So sánh độ dài của hai vecto $\overline{AB}$ và $\overline{D'C'}$.
- b) NHận xét về giá của hai vecto $\overline{AB}$ và $\overline{D'C'}$.
- c) Hai vecto $\overline{AB}$ và $\overline{D'C'}$ có cùng phương không? Có cùng hướng không?
> *Hình 2.7*

Tương tự như trường hợp của vecto trong mặt phẳng, ta có các khái niệm sau đối với vecto trong không gian:
- Hai vecto được gọi là cùng phương nếu chúng có giá song song hoặc trùng nhau.
- Nếu hai vecto cùng phương thì chúng cùng hướng hoặc ngược hướng.
- Hai vecto $\vec{a}$ và $\vec{b}$ được gọi là bằng nhau, kí hiệu $\vec{a} = \vec{b}$, nếu chúng có cùng độ dài và cùng hướng.
Nếu hai vecto cùng bằng một vecto thứ ba thì hai vecto đó có bằng nhau không?
Chú ý. Tương tự như vecto trong mặt phẳng, ta có tính chất và các quy ước sau đối với vecto trong không gian:
- Trong không gian, với mỗi điểm O và vecto $\vec{a}$ cho trước, có duy nhất điểm M sao cho $\overline{OM} = \vec{a}$.
---
*47*

- Các vecto có điểm đâu và điểm cuối trùng nhau, ví dụ như $\overline{AA'}$, $\overline{BB'}$, ... gọi là các vecto-không.
- Ta quy ước vecto-không có độ dài là 0, cùng hướng (và vì vậy cùng phương) với mọi vecto. Do đó, các vecto-không đều bằng nhau và được kí hiệu chung là $\vec{0}$.
### Ví dụ 2. Cho hình lăng trụ $ABC.A'B'C'$ (H.2.8).

- a) Trong ba vecto $\overline{BC}$, $\overline{CC'}$ và $\overline{B'B}$, vecto nào bằng vecto $\overline{AA'}$? thích vì sao.
- b) Gọi $M$ là trung điểm của cạnh $BC$. Xác định điểm $M'$ sao cho $\overline{MM'} = \overline{AA'}$.
Giải
- a) Hai đường thẳng $AA'$ và $BC$ chéo nhau nên hai vecto $\overline{AA'}$ và $\overline{BC}$ không cùng phương. Do đó, hai vecto $\overline{AA'}$ và $\overline{BC}$ không bằng nhau.
Tứ giác $ACC'A'$ là hình bình hành nên $\overline{AA'} // \overline{CC'}$ và $\overline{AA'} = \overline{CC'}$. Hai vecto $\overline{AA'}$ và $\overline{CC'}$ có cùng độ dài và cùng hướng nên hai vecto đó bằng nhau.
Tương tự, hai vecto $\overline{AA'}$ và $\overline{B'B}$ có cùng độ dài và opposite hướng nên hai vecto $\overline{AA'}$ và $\overline{B'B}$ không bằng nhau.
- b) Gọi $M'$ là trung điểm của cạnh $B'C'$. Vì tứ giác $BCC'B'$ là hình bình hành nên $\overline{MM'} // \overline{BB'}$ và $\overline{MM'} = \overline{BB'}$. Hình lăng trụ $ABC.A'B'C'$ có $\overline{AA'} // \overline{BB'}$ và $\overline{AA'} = \overline{BB'}$, suy ra $\overline{MM'} // \overline{AA'}$ và $\overline{MM'} = \overline{AA'}$. Hai vecto $\overline{MM'}$ và $\overline{AA'}$ có cùng độ dài và cùng hướng nên $\overline{MM'} = \overline{AA'}$. Vì vậy trung điểm của cạnh $B'C'$ là điểm $M'$ cần tìm.
> *Hình 2.8*

### Lpolation tập 2. Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành.

- a) Trong ba vecto $\overline{SC}$, $\overline{AD}$ và $\overline{DC}$, vecto nào bằng vecto $\overline{AB}$?
- b) Gọi $M$ là một điểm thuộc cạnh $AD$. Xác định điểm $N$ sao cho $\overline{MN} = \overline{AB}$.
### Vận dụng 1. Một toà nhà có chiều cao của các tầng là như nhau. Một chiếc thang máy di chuyển từ tầng 15 lên tầng 22 của toà nhà, sau đó di chuyển từ tầng 22 lên tầng 29. Các vecto biểu diễn độ dịch chuyển của thang máy trong hai lần di chuyển đó có bằng nhau không? thích vì sao.

> *Hình 2.9*

---
*48*

## 2. TỔNG VÀ HIỆU CỦA HAI VECTƠ TRONG KHÔNG GIAN

### a) Tổng của hai vectơ trong không gian

**HĐ3.** Hình thành khái niệm tổng của hai vectơ trong không gian
Trong không gian, cho hai vectơ $\vec{a}$ và $\vec{b}$ không cùng phương. Lấy điểm $A$ và vẽ các vectơ $\overrightarrow{AB} = \vec{a}$, $\overrightarrow{BC} = \vec{b}$. Lấy điểm $A'$ khác $A$ và vẽ các vectơ $\overrightarrow{A'B'} = \vec{a}$, $\overrightarrow{B'C'} = \vec{b}$ (H.2.10).
a) Giải thích vì sao $\overrightarrow{AA'} = \overrightarrow{BB'}$ và $\overrightarrow{BB'} = \overrightarrow{CC'}$.
b) Giải thích vì sao $\overrightarrow{AA'} + \overrightarrow{CC'}$ là hình bình hành, từ đó suy ra $\overrightarrow{AC} = \overrightarrow{A'C'}$.
> *Hình 2.10*

Bốn điểm $A, B, A', B'$ đồng phẳng và tứ giác $ABB'A'$ là hình bình hành.
Trong không gian, cho hai vectơ $\vec{a}$ và $\vec{b}$. Lấy một điểm $A$ bất kì và các điểm $B, C$ sao cho $\overrightarrow{AB} = \vec{a}$, $\overrightarrow{BC} = \vec{b}$. Khi đó, vectơ $\overrightarrow{AC}$ được gọi là **tổng của hai vectơ $\vec{a}$ và $\vec{b}$**, kí hiệu là $\vec{a} + \vec{b}$.
Trong không gian, phép lấy tổng của hai vectơ được gọi là **phép cộng vectơ**.
> *Hình 2.11*

**Nhận xét.** Quy tắc ba điểm và quy tắc hình bình hành trong mặt phẳng vẫn đúng trong không gian:
- Nếu $A, B, C$ là ba điểm bất kì thì $\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$;
- Nếu $ABCD$ là hình bình hành thì $\overrightarrow{AB} + \overrightarrow{AD} = \overrightarrow{AC}$.
**Ví dụ 3.** Cho hình lập phương $ABCD.A'B'C'D'$ có độ dài mỗi cạnh bằng 1 (H.2.12). Tính độ dài của vectơ $\overrightarrow{BC} + \overrightarrow{DD'}$.
**Giải**
Tứ giác $ABCD$ là hình vuông nên $\overrightarrow{BC} = \overrightarrow{AD}$.
Do đó $\overrightarrow{BC} + \overrightarrow{DD'} = \overrightarrow{AD} + \overrightarrow{DD'} = \overrightarrow{AD'}$.
Tứ giác $ADD'A'$ là hình vuông nên $\overrightarrow{AD'} = \sqrt{\overrightarrow{AD}^2 + \overrightarrow{DD'}^2} = \sqrt{2}$, suy ra $|\overrightarrow{BC} + \overrightarrow{DD'}| = \sqrt{2}$.
> *Hình 2.12*

---
*49*

## Luyên tập 3. Trong Ví dụ 3, hãy tính độ dài của vecto $\overline{AC} + \overline{C'D'}$.

Chú ý. Tương tự như phép cộng vecto trong mặt phẳng, phép cộng vecto trong không gian có các tính chất sau:
- Tính chất giao hoán: Nếu $\vec{a}$ và $\vec{b}$ là hai vecto bất kì thì $\vec{a} + \vec{b} = \vec{b} + \vec{a}$.
- Tính chất kết hợp: Nếu $\vec{a}$, $\vec{b}$ và $\vec{c}$ là ba vecto bất kì thì $(\vec{a} + \vec{b}) + \vec{c} = \vec{a} + (\vec{b} + \vec{c})$.
- Tính chất cộng với vecto $\vec{0}$: Nếu $\vec{a}$ là một vecto bất kì thì $\vec{a} + \vec{0} = \vec{0} + \vec{a} = \vec{a}$.
Từ tính chất kết hợp của phép cộng vecto trong không gian, ta có thể viết tổng của ba vecto $\vec{a}$, $\vec{b}$ và $\vec{c}$ là $\vec{a} + \vec{b} + \vec{c}$ mà không cần sử dụng các dấu ngoặc. Tương tự đối với tổng của nhiều vecto trong không gian.
## Ví dụ 4. Cho diện $ABCD$ (H.2.13). Chứng minh rằng $\overline{AC} + \overline{BD} = \overline{AD} + \overline{BC}$.

Giải
Theo quy tắc ba điểm trong không gian, ta có $\overline{AC} = \overline{AD} + \overline{DC}$.
Từ đó lần lượt áp dụng tính chất của phép cộng vecto trong không gian, ta được:
$$
\begin{aligned} \overline{AC} + \overline{BD} &= (\overline{AD} + \overline{DC}) + \overline{BD} = \overline{AD} + (\overline{DC} + \overline{BD}) \\ &= \overline{AD} + (\overline{BD} + \overline{DC}) = \overline{AD} + \overline{BC}. \end{aligned}
$$

> *Hình 2.13*

## Luyên tập 4. Cho diện $ABCD$ (H.2.13). Chứng minh rằng

$$
\overline{AB} + \overline{CD} = \overline{AD} + \overline{CB}.
$$

## HĐ4.

Cho hình hợp $ABCD.A'B'C'D'$ (H.2.14).
- a) Hai vecto $\overline{AB} + \overline{AD}$ và $\overline{AC}$ có bằng nhau hay không?
- b) Hai vecto $\overline{AB} + \overline{AD} + \overline{AA'}$ và $\overline{AC'}$ có bằng nhau hay không?
> *Hình 2.14*

Ta có thể áp dụng quy tắc hình bình hành trong không gian.
Kết quả sau đây được gọi là quy tắc hình hợp.
$$
\text{Cho hình hợp } ABCD.A'B'C'D'. \text{ Khi đó, ta có } \overline{AB} + \overline{AD} + \overline{AA'} = \overline{AC'}.
$$

Trong Hình 2.14, hãy phát biểu quy tắc hình hợp với các vecto có điểm đâu là $B$.
## Ví dụ 5. Cho hình hợp $ABCD.A'B'C'D'$ (H.2.14). Chứng minh rằng $\overline{BC} + \overline{DC} + \overline{AA'} = \overline{AC'}$.

Giải
Vì $ABCD$ là hình bình hành nên $\overline{BC} = \overline{AD}$ và $\overline{DC} = \overline{AB}$. Áp dụng quy tắc hình hợp suy ra $\overline{BC} + \overline{DC} + \overline{AA'} = \overline{AD} + \overline{AB} + \overline{AA'} = \overline{AC'}$.
## Luyên tập 5. Cho hình hợp chữ nhật $ABCD.A'B'C'D'$. Chứng minh rằng $\overline{BB'} + \overline{CD} + \overline{AD} = \overline{BD'}$.

---
*50*

## b) Hiệu của hai vecto trong không gian

### H05. NHận biết vecto đối của một vecto trong không gian

Hình 2.15 mô tả một lọ hoa được đặt trên bàn, trọng lượng của lọ hoa tạo nên một lực tác dụng lên mặt bàn và một phản lực từ mặt bàn lên lọ hoa. Có nhận xét gì về độ dài và hướng của các vecto biểu diễn hai lực đó?
> *Hình 2.15*

Theo Định luật III Newton, lực tác dụng và phản lực là hai lực cùng phương, against hướng và có độ lớn bằng nhau.
Trong không gian, vecto có cùng độ dài và against hướng với vecto $\vec{a}$ được gọi là vecto đối của vecto $\vec{a}$, kí hiệu là $-\vec{a}$.
### Chú ý

- Hai vecto là đối nhau nếu và chỉ nếu tổng của chúng bằng $\vec{0}$.
- Vecto $\vec{BA}$ là một vecto đối của vecto $\vec{AB}$.
- Vecto $\vec{0}$ được coi là vecto đối của chính nó.
Tương tự như hiệu của hai vecto trong mặt phẳng, ta có định nghĩa về hiệu của hai vecto trong không gian:
Vecto $\vec{a} + (-\vec{b})$ được gọi là hiệu của hai vecto $\vec{a}$ và $\vec{b}$ và kí hiệu là $\vec{a} - \vec{b}$.
Trong không gian, phép lấy hiệu của hai vecto được gọi là phép trừ vecto.
Nhận xét. Với ba điểm $O, A, B$ bất kì trong không gian, ta có $\vec{OB} - \vec{OA} = \vec{AB}$.
### Ví dụ 6. Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành. Gọi $M, N$ lần lượt là trung điểm của $AB, CD$ (H.2.16). Chứng minh rằng:
- a) $\vec{AM}$ và $\vec{CN}$ là hai vecto đối nhau;
- b) $\vec{SC} - \vec{AM} - \vec{AN} = \vec{SA}$.
> *Hình 2.16*

---
*51*

## Giải

- a) Tứ giác $ABCD$ là hình bình hành nên $AB = CD$ và $AB // CD$, suy ra $AM = CN$ và $AM // CN$. Hai vecto $\overline{AM}$ và $\overline{CN}$ có cùng độ dài và opposite hướng nên chúng là hai vecto đối nhau.
- b) Từ câu a, ta có $\overline{CN} = -\overline{AM}$.
$$
\text{Suy ra } \overline{SC} - \overline{AM} - \overline{AN} = \overline{SC} + \overline{CN} - \overline{AN} = \overline{SN} - \overline{AN} = \overline{SN} + \overline{NA} = \overline{SA}.
$$

Lpolation tập 6. Trong Ví dụ 6, chứng minh rằng:
- a) $\overline{BN}$ và $\overline{DM}$ là hai vecto đối nhau;
- b) $\overline{SD} - \overline{BN} - \overline{CM} = \overline{SC}$.
Vận dụng 2. Thang cuốn tại các trung tâm thương mại, super thị lớn hay nhà ga, sân bay thường có hai làn, trong đó có một làn lên và một làn xuống. Khi thang cuốn chuyển động, vecto biểu diễn vận tốc của mỗi làn có là hai vecto đối nhau hay không? Giải thích vì sao.
Tốc độ di chuyển của thang cuốn thường từ 0,5 m/s đến 0,75 m/s. Khi sử dụng thang cuốn cần giữ tay vịn, tránh để trang phục vướng vào thang và chú ý giám sát trẻ nhỏ đi cùng.
## 3. TÍCH CỦA MỘT SỐ VỚI MỘT VECTƠ TRONG KHÔNG GIAN

HĐ6. Hình thành khái niệm tích của một số với một vecto trong không gian
Cho hình lăng trụ tam giác $ABC.A'B'C'$. Gọi $M, N$ lần lượt là trung điểm của $AB, AC$ (H.2.17).
- a) Hai vecto $\overline{MN}$ và $\overline{B'C'}$ có cùng phương không? Có cùng hướng không?
- b) Giải thích vì sao $|\overline{MN}| = \frac{1}{2}|\overline{B'C'}|$.
> *Hình 2.17*

---
*52*

Tương tự như tích của một số với một vecto trong mặt phẳng, ta có định nghĩa về tích của một số với một vecto trong không gian:
Trong không gian, tích của một số thực $k \neq 0$ với một vecto $\vec{a} \neq \vec{0}$ là một vecto, kí hiệu là $k\vec{a}$, được xác định như sau:
- cùng hướng với vecto $\vec{a}$ nếu $k > 0$; với vecto $\vec{a}$ nếu $k < 0$;
- Có độ dài bằng $|k| \cdot |\vec{a}|$.
Trong không gian, phép lấy tích của một số với một vecto được gọi là **phép nhân một số với một vecto**.
Hai vecto $1\vec{a}$ và $\vec{a}$ có bằng nhau không? Hai vecto $(-1)\vec{a}$ và $-\vec{a}$ có bằng nhau không?
## Chú ý

- Quy ước $k\vec{a} = \vec{0}$ nếu $k = 0$ hoặc $\vec{a} = \vec{0}$.
- Nếu $k\vec{a} = \vec{0}$ thì $k = 0$ hoặc $\vec{a} = \vec{0}$.
- Trong không gian, điều kiện cần và đủ để hai vecto $\vec{a}$ và $\vec{b}$ ($\vec{b} \neq \vec{0}$) cùng phương là có một số thực $k$ sao cho $\vec{a} = k\vec{b}$.
Ví dụ 7. Trong HĐ6, gọi O là giao điểm của $AB'$ và $A'B$ (H.2.18).
Chứng minh rằng $\overline{CC'} = (-2)\overline{OM}$.
## Giải

Vì O là trung điểm của $AB'$ nên $OM$ là đường trung bình của tam giác $AB'B$. Suy ra $B'B \parallel OM$ và $B'B = 2OM$. Tứ giác $BCC'B'$ là hình bình hành nên $B'B \parallel C'C$ và $B'B = C'C$. Do đó $C'C \parallel OM$ và $C'C = 2OM$. Vì hai vecto $\overline{CC'}$ và $\overline{OM}$ nên $\overline{CC'} = (-2)\overline{OM}$.
> *Hình 2.18*

Lpolation tập 7. Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành. Gọi $E, F$ lần lượt là các điểm thuộc các cạnh $SA, SB$ sao cho $SE = \frac{1}{3}SA$; $SF = \frac{1}{3}SB$. Chứng minh rằng $\overline{EF} = \frac{1}{3}\overline{DC}$.
Chú ý. Tương tự như phép nhân một số với một vecto trong mặt phẳng, phép nhân một số với một vecto trong không gian có các tính chất sau:
- Tính chất kết hợp: Nếu $h, k$ là hai số thực và $\vec{a}$ là một vecto bất kì thì $h(k\vec{a}) = (hk)\vec{a}$.
- Tính chất phân phối: Nếu $h, k$ là hai số thực và $\vec{a}, \vec{b}$ là hai vecto bất kì thì $(h+k)\vec{a} = h\vec{a} + k\vec{a}$ và $k(\vec{a}+\vec{b}) = k\vec{a} + k\vec{b}$.
- Tính chất nhân với 1 và -1: Nếu $\vec{a}$ là một vecto bất kì thì $1\vec{a} = \vec{a}$ và $(-1)\vec{a} = -\vec{a}$.
---
*53*

- Ví dụ 8. Cho diện ABCD. Gọi G là trọng tâm của tam giác BCD (H.2.19). Chứng minh rằng $\overline{AB} + \overline{AC} + \overline{AD} = 3\overline{AG}$.
Giải
Vì G là trọng tâm của tam giác BCD nên $\overline{GB} + \overline{GC} + \overline{GD} = \overline{0}$.
$$
\text{Do đó ta có: } \overline{AB} + \overline{AC} + \overline{AD} = \overline{AG} + \overline{GB} + \overline{AG} + \overline{GC} + \overline{AG} + \overline{GD} \\ = 3\overline{AG} + (\overline{GB} + \overline{GC} + \overline{GD}) = 3\overline{AG} + \overline{0} = 3\overline{AG}.
$$

Chú ý. Tương tự như trong mặt phẳng, nếu G là trọng tâm của tam giác ABC thì với điểm O tuỳ ý, ta có
$$
\overline{OA} + \overline{OB} + \overline{OC} = 3\overline{OG}.
$$

- L induy tập 8. Trong Ví dụ 8, gọi I là điểm thuộc đoạn thẳng AG sao cho $\overline{AI} = 3\overline{IG}$ (H.2.19). Chứng minh rằng
$$
\overline{IA} + \overline{IB} + \overline{IC} + \overline{ID} = \overline{0}.
$$

> *Hình 2.19*

Điểm I trong L induy tập 8 được gọi là trọng tâm của diện ABCD.
- Vận dụng 3. Khi chuyển động trong không gian, máy bay luôn chịu tác động của bốn lực chính: lực đẩy của động cơ, lực cản của không khí, trọng lực và lực nâng khí động học (H.2.20). Lực cản của không khí ngược hướng với lực đẩy của động cơ và có độ lớn tỉ lệ thuận với bình phương vận tốc máy bay. Một chiếc máy bay tăng vận tốc từ 900 km/h lên 920 km/h, trong quá trình tăng tốc máy bay giữ nguyên hướng bay. Lực cản của không khí khi máy bay đạt vận tốc 900 km/h và 920 km/h lần lượt được biểu diễn bởi hai vecto $\overline{F}_1$ và $\overline{F}_2$. Hãy giải thích vì sao $\overline{F}_1 = k\overline{F}_2$ với k là một số thực dương nào đó. Tính giá trị của k (làm tròn kết quả đến chữ số thập phân thứ hai).
> *Hình 2.20*

## 4. TÍCH VÔ HƯỚNG CỦA HAI VECTƠ TRONG KHÔNG GIAN

## a) Góc giữa hai vecto trong không gian

- H 07. Hình thành khái niệm góc giữa hai vecto trong không gian
Trong không gian, cho hai vecto $\overline{a}$, $\overline{b}$ khác $\overline{0}$. Lấy điểm O và vẽ các vecto $\overline{OA} = \overline{a}$, $\overline{OB} = \overline{b}$. Lấy điểm O' khác O và vẽ các vecto $\overline{O'A'} = \overline{a}$, $\overline{O'B'} = \overline{b}$ (H.2.21).
a) Giải thích vì sao $\overline{AB} = \overline{A'B'}$.
b) Áp dụng định lí côsin cho hai tam giác OAB và O'A'B' để giải thích vì sao $\widehat{AOB} = \widehat{A'O'B'}$.
---
*54*

> *Hình 2.21*

Áp dụng định lí côsin cho tam giác OAB, ta có:
$$
\cos \widehat{AOB} = \frac{OA^2 + OB^2 - AB^2}{2OA \cdot OB}
$$

Trong không gian, cho hai vecto $\vec{a}$, $\vec{b}$ khác $\vec{0}$. Lấy một điểm O bất kì và gọi A, B là hai điểm sao cho $\overline{OA} = \vec{a}$, $\overline{OB} = \vec{b}$. Khi đó, góc $\widehat{AOB}$ ($0^{\circ} \le \widehat{AOB} \le 180^{\circ}$) được gọi là **góc giữa hai vecto** $\vec{a}$ và $\vec{b}$, kí hiệu là $(\vec{a}, \vec{b})$.
> *Hình 2.22*

Nếu góc giữa hai vecto $\vec{a}$ và $\vec{b}$ là $90^{\circ}$ thì ta nói hai vecto $\vec{a}$ và $\vec{b}$ vuông góc với nhau và kí hiệu là $\vec{a} \perp \vec{b}$.
## Chú ý

- Để xác định góc giữa hai vecto $\overline{AB}$ và $\overline{CD}$ trong không gian ta có thể lấy điểm E sao cho $\overline{AE} = \overline{CD}$, khi đó $(\overline{AB}, \overline{CD}) = \widehat{BAE}$ (H.2.23).
- Quy ước góc giữa một vecto bất kì và $\vec{0}$ có thể nhận một giá trị tuỳ ý từ $0^{\circ}$ đến $180^{\circ}$.
Xác định góc giữa hai vecto cùng hướng (và khác $\vec{0}$), góc giữa hai vecto opposite hướng trong không gian.
> *Hình 2.23*

---
*55*

- Ví dụ 9. Cho hình lập phương $ABCD.A'B'C'D'$ (H.2.24). Tính góc giữa các cặp vecto sau:
- a) $\overline{AD}$ và $\overline{B'C'}$;
- b) $\overline{AC}$ và $\overline{A'D'}$.
Giải
- a) Hai vecto $\overline{AD}$ và $\overline{B'C'}$ cùng hướng nên $(\overline{AD}, \overline{B'C'}) = 0^\circ$.
- b) Vì tứ giác $ADD'A'$ là hình bình hành nên $\overline{AD} = \overline{A'D'}$. Do đó $(\overline{AC}, \overline{A'D'}) = (\overline{AC}, \overline{AD}) = \widehat{CAD}$. Tam giác $ADC$ vuông cân tại $D$ nên $\widehat{CAD} = 45^\circ$, vì vậy $(\overline{AC}, \overline{A'D'}) = 45^\circ$.
- L induy tập 9. Cho hình lăng trụ tam giác đều $ABC.A'B'C'$ (H.2.25). Tính các góc $(\overline{AA'}, \overline{BC})$ và $(\overline{AB}, \overline{A'C'})$.
> *Hình 2.24*

> *Hình 2.25*

## b) Tích vô hướng của hai vecto trong không gian

- H08. NHận biết khái niệm tích vô hướng của hai vecto trong không gian
Hãy nhớ lại công thức xác định tích vô hướng của hai vecto trong mặt phẳng.
Trong không gian, cho hai vecto $\vec{a}$, $\vec{b}$ đều khác $\vec{0}$. Tích vô hướng của hai vecto $\vec{a}$ và $\vec{b}$ là một số, kí hiệu là $\vec{a} \cdot \vec{b}$, được xác định bởi công thức:
$$
\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}| \cdot \cos(\vec{a}, \vec{b}).
$$

Chú ý
- Quy ước nếu $\vec{a} = \vec{0}$ hoặc $\vec{b} = \vec{0}$ thì $\vec{a} \cdot \vec{b} = 0$.
- Cho hai vecto $\vec{a}$, $\vec{b}$ đều khác $\vec{0}$. Khi đó: $\vec{a} \perp \vec{b} \Leftrightarrow \vec{a} \cdot \vec{b} = 0$.
- Với mọi vecto $\vec{a}$, ta có $\vec{a}^2 = |\vec{a}|^2$.
- Nếu $\vec{a}$, $\vec{b}$ là hai vecto khác $\vec{0}$ thì $\cos(\vec{a}, \vec{b}) = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}| \cdot |\vec{b}|}$.
- Ví dụ 10. Cho hình chóp tứ giác đều $S.ABCD$ có độ dài tất cả các cạnh bằng $a$ (H.2.26). Tính các tích vô hướng sau:
- a) $\overline{AS} \cdot \overline{BC}$;
- b) $\overline{AS} \cdot \overline{AC}$.
Giải
- a) Tam giác $SAD$ có ba cạnh bằng nhau nên là tam giác đều, suy ra $\widehat{SAD} = 60^\circ$. Tứ giác $ABCD$ là hình vuông nên $\overline{AD} = \overline{BC}$, suy ra $(\overline{AS}, \overline{BC}) = (\overline{AS}, \overline{AD}) = \widehat{SAD} = 60^\circ$. Do đó $\overline{AS} \cdot \overline{BC} = |\overline{AS}| \cdot |\overline{BC}| \cdot \cos 60^\circ = a \cdot a \cdot \frac{1}{2} = \frac{a^2}{2}$.
> *Hình 2.26*

---
*56*

- b) Tứ giác $ABCD$ là hình vuông có độ dài mỗi cạnh là $a$ nên độ dài đường chéo $AC$ là $\sqrt{2}a$. Tam giác $SAC$ có $SA = SC = a$ và $AC = \sqrt{2}a$ nên tam giác $SAC$ vuông cân tại $S$, suy ra $\widehat{SAC} = 45^\circ$. Do đó $\overline{AS} \cdot \overline{AC} = |\overline{AS}| \cdot |\overline{AC}| \cdot \cos \widehat{SAC} = a \cdot \sqrt{2}a \cdot \frac{\sqrt{2}}{2} = a^2$.
L induy tập 10. Trong Ví dụ 10, hãy tính các tích vô hướng $\overline{AS} \cdot \overline{BD}$ và $\overline{AS} \cdot \overline{CD}$.
Nhận xét. Tích vô hướng của hai vecto trong không gian cũng có các tính chất giống như các tính chất của tích vô hướng của hai vecto trong mặt phẳng. Cụ thể, nếu $\vec{a}, \vec{b}, \vec{c}$ là các vecto trong không gian và $k$ là một số thực thì ta có:
$$
\vec{a} \cdot \vec{b} = \vec{b} \cdot \vec{a};
$$

$$
k(\vec{a} \cdot \vec{b}) = (k\vec{a}) \cdot \vec{b} = \vec{a} \cdot (k\vec{b});
$$

$$
\vec{a} \cdot (\vec{b} + \vec{c}) = \vec{a} \cdot \vec{b} + \vec{a} \cdot \vec{c}.
$$

Ví dụ 11. Cho tức diện $ABCD$ có $AC$ và $BD$ cùng vuông góc với $AB$. Gọi $M, N$ lần lượt là trung điểm của hai cạnh $AB, CD$ (H.2.27). Chứng minh rằng:
$$
\text{a) } \overline{MN} = \frac{1}{2}(\overline{AC} + \overline{BD});
$$

$$
\text{b) } \overline{MN} \cdot \overline{AB} = 0.
$$

Giải
$$
\text{a) Ta có: } \overline{MN} = \overline{MA} + \overline{AC} + \overline{CN} \text{ và } \overline{MN} = \overline{MB} + \overline{BD} + \overline{DN}.
$$

$$
\text{Do đó } 2\overline{MN} = (\overline{MA} + \overline{MB}) + (\overline{AC} + \overline{BD}) + (\overline{CN} + \overline{DN}).
$$

$$
\text{Vì } M, N \text{ lần lượt là trung điểm của } AB, CD \text{ nên } \overline{MA} + \overline{MB} = \overline{CN} + \overline{DN} = \vec{0}.
$$

$$
\text{Suy ra } 2\overline{MN} = \overline{AC} + \overline{BD}, \text{ hay } \overline{MN} = \frac{1}{2}(\overline{AC} + \overline{BD}).
$$

$$
\text{b) Từ giả thiết, ta có } \overline{AC} \cdot \overline{AB} = \overline{BD} \cdot \overline{AB} = 0.
$$

$$
\text{Vì vậy, } \overline{MN} \cdot \overline{AB} = \frac{1}{2}(\overline{AC} + \overline{BD}) \cdot \overline{AB} = \frac{1}{2}\overline{AC} \cdot \overline{AB} + \frac{1}{2}\overline{BD} \cdot \overline{AB} = 0.
$$

L induy tập 11. Cho hình lập phương $ABCD.A'B'C'D'$. Chứng minh rằng $\overline{A'C} \cdot \overline{B'D'} = 0$.
Vận dụng 4. Như đã biết, nếu có một lực $\vec{F}$ tác động vào một vật tại điểm $M$ và làm cho vật đó di chuyển một quăng đường $MN$ thì công $A$ sinh ra được tính theo công thức $A = \vec{F} \cdot \overline{MN}$, trong đó lực $F$ có độ lớn tính bằng Newton, quăng đường $MN$ tính bằng mét và công $A$ tính bằng Jun (H.2.28). Do đó, nếu dùng một lực $\vec{F}$ có độ lớn không đổi để làm một vật di chuyển một quăng đường không đổi thì công sinh ra sẽ lớn nhất khi lực tác động cùng hướng với chuyển động của vật. Hãy giải thích vì sao.
Kết quả trên có thể được áp dụng như thế nào khi kéo (hoặc đẩy) các vật nặng?
> *Hình 2.27*

> *Hình 2.28*

---
*57*

