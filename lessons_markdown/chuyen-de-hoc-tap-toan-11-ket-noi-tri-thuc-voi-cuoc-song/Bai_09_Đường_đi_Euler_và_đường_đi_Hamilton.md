# Bai 09 Đường đi Euler và đường đi Hamilton

================================================================================

## Giải

Ta đặt tương ứng mỗi em học sinh trong lớp với một đỉnh của đồ thị và hai đỉnh được gọi là liên thông nếu hai em có số điện thoại của nhau.
Bài toán trở thành: Cho một đồ thị có 40 đỉnh. Biết mỗi đỉnh bất kì đều liên thông với ít nhất 20 đỉnh khác. Chứng minh rằng đồ thị là liên thông.
Đồ thị này có 40 đỉnh, mỗi đỉnh có bậc ít nhất là 20, do đó đồ thị là liên thông.
Vậy, bất cứ hai em học sinh nào trong lớp cũng có số điện thoại của nhau.
> *Hình 2.12*

Luyên tập 6. Chứng minh đồ thị ở Hình 2.12 là liên thông. Hãy chỉ ra một đường đi nối đỉnh 1 và đỉnh 6.
## BÀI TẬP

- 2.1. Vẽ hình biểu diễn của đồ thị $G$ với tập đỉnh $V(G) = \{1; 2; 3; 4; 5\}$ và tập cạnh $E(G) = \{12; 14; 23; 25; 34, 35\}$.
Đồ thị $G$ có phải là đơn đồ thị không? Có phải là đồ thị đầy đủ không?
- 2.2. Hãy vẽ một đồ thị có 4 đỉnh và:
- a) có đúng hai đỉnh cùng bậc và bậc là 1;
- b) có đúng hai đỉnh cùng bậc và bậc là 2.
- 2.3. Một đồ thị con của đồ thị $G$ là một đồ thị mà mọi đỉnh của nó đều là đỉnh của $G$ và mọi cạnh của nó cũng là cạnh của $G$.
Những đồ thị nào trong các hình a), b), c) dưới đây là đồ thị con của đồ thị $G$?
a)
b)
c)
> *Hình 2.13*

- 2.4. Chứng minh rằng một đồ thị đầy đủ có $n$ đỉnh thì có $\frac{n(n-1)}{2}$ cạnh.
- 2.5. Chứng minh rằng không tồn tại đồ thị với các đỉnh có bậc là 2, 3, 3, 4, 4 và 5.
- 2.6. Cho đồ thị $G$ như Hình 2.14.
- a) Tìm một đường đi từ đỉnh $A$ đến đỉnh $B$.
- b) $G$ có liên thông không?
- c) Trong $G$ có chu trình sơ cấp nào không?
> *Hình 2.14*

---
*40*

Bài 9
ĐƯỜNG ĐI EULER VÀ ĐƯỜNG ĐI HAMILTON
## THUẬT NGỮ

- Đường đi Euler
- Đường đi Hamilton
## KIẾN THỨC, KĨ NĂNG

Nhận biết đường đi Euler, đường đi Hamilton từ đồ thị.
Trong lí thuyết đồ thị, bài toán Bây cây cầu ở Königsberg (nay là thành phố Kaliningrad, nước Nga) được phát biểu như sau: Thành phố có 7 cây cầu bắc qua như Hình 2.15a dưới đây; có thể nào đi dạo qua khắp các cây cầu nhưng mỗi cầu chỉ đi qua một lần không?
> *Hình 2.15*

Nếu ta coi mỗi khu vực A, B, C, D của thành phố là một đỉnh, mỗi cầu qua lại hai khu vực như một cạnh nối hai đỉnh, thì bản đồ thành phố Königsberg là một đa đồ thị như Hình 2.15b. Vấn đề đặt ra chính là: Có thể vẽ được Hình 2.15b bằng một nét liền hay không?
## 1. ĐƯỜNG ĐI EULER

### a) Khái niệm đường đi Euler

#### HĐ1. NHận biết đường đi Euler

Hãy thử vẽ mỗi hình trên Hình 2.16 bằng một nét liền.
> *Hình 2.16*

Cho một đa đồ thị G.
Một đường đi đơn giản từ đỉnh A đến đỉnh B và chứa mọi cạnh của G được gọi là một đường đi Euler từ A đến B.
Một chu trình đơn giản chứa mọi cạnh của G được gọi là một chu trình Euler của G.
#### Ví dụ 1. Tìm một chu trình Euler của đồ thị trên Hình 2.17

#####

Một chu trình Euler của đồ thị là ABECDEA.
> *Hình 2.17*

---
*41*

## 2. ĐƯỜNG ĐI HAMILTON

### HĐ2. Nhận biết đường đi Hamilton

Có 5 thành phố du lịch $A, B, C, D, E$ và các con đường nối các thành phố này như Hình 2.20. Hãy chỉ ra một cách để đi tham quan cả 5 thành phố đó, mà không cần đến địa điểm nào quá một lần.
> *Hình 2.20*

Một đường đi sơ cấp từ đỉnh $A$ đến đỉnh $B$ và qua mọi đỉnh của đồ thị $G$ được gọi là một đường đi Hamilton từ $A$ đến $B$.
Một chu trình sơ cấp chứa mọi đỉnh của $G$ được gọi là một chu trình Hamilton của $G$.
### Ví dụ 4. Find one Hamiltonian path of the graph on Figure 2.21.

**Giải**
Một chu trình Hamilton của đồ thị là $ABECDA$.
Định lí sau đây cho ta một điều kiện đủ cho sự tồn tại chu trình Hamilton.
**Định lí 3 (Ore)**
> *Hình 2.21*

Nếu $G$ là đơn đồ thị có $n$ đỉnh ($n \ge 3$) và mỗi gặp đỉnh không kề nhau đều có tổng bậc không nhỏ hơn $n$ thì $G$ có một chu trình Hamilton.
**Hệ quả (Định lí Dirac).** Nếu $G$ là đơn đồ thị có $n$ đỉnh ($n \ge 3$) và mỗi đỉnh có bậc không nhỏ hơn $\frac{n}{2}$ thì $G$ có một chu trình Hamilton.
Từ Định lí Dirac ta chứng minh được :
**Định lí 4**
Nếu đơn đồ thị $G$ có $n$ đỉnh ($n \ge 3$) và mỗi đỉnh có bậc không nhỏ hơn $\frac{n-1}{2}$ thì $G$ có một đường đi Hamilton.
### Ví dụ 5. Is the graph in Figure 2.22 a Hamiltonian graph? If so, tìm one Hamiltonian path.

**Giải**
Đồ thị có 8 đỉnh, mỗi đỉnh đều có bậc là 4. Do đó, theo Định lí Dirac, đồ thị có một chu trình Hamilton.
Có thể thấy một chu trình Hamilton xuất phát từ đỉnh $A$ là: $AGCKDHBEA$.
> *Hình 2.22*

**Chú ý.** Trong một số trường hợp đơn giản, ta có thể tìm đường đi (chu trình Hamilton) của $G$ hoặc chứng minh $G$ không có đường đi (chu trình Hamilton) dựa vào nhận xét sau: Đường đi (chu trình) Hamilton phải đi qua các cạnh có đâu mút tại những đỉnh có bậc 2.
---
*43*

Luyên tập 2. Đồ thị nào trong Hình 2.23 có đường đi Hamilton? Hãy chỉ ra một đường đi Hamilton của nó.
> *a)*

> *b)*

Hình 2.23
## BÀI TẬP

- 2.7. Mỗi đồ thị sau có một chu trình Euler hoặc một chu trình Hamilton hay không? Hãy vẽ một chu trình Euler hoặc một chu trình Hamilton khi có thể.
> *a)*

> *b)*

> *c)*

> *d)*

Hình 2.24
- 2.8. Có thể nào đi dạo chơi qua các cây cầu trong Hình 2.25, mỗi cây cầu vừa đúng một lần?
Hình 2.25
- 2.9. Cho đồ thị G như Hình 2.26. Tìm một chu trình Hamilton xuất phát từ đỉnh S của G.
Hình 2.26
- 2.10. Cho đồ thị G như Hình 2.27. Tìm một đường đi Hamilton từ S đến R.
Hình 2.27
---
*44*

