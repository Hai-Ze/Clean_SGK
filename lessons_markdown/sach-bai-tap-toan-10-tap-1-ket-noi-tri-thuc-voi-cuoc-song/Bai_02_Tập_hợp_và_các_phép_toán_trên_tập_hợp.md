# Bai 02 Tập hợp và các phép toán trên tập hợp

================================================================================

## C – Bios

1.1. Xác định tính đúng sai của cácoorhthm
- a) Các số nguyên tố đều là số lẻ;
- b) Phương trình $x^2 + 1 = 0$ có hai nghiệm nguyên phân biệt;
- c) Mọi số nguyên lẻ đều không chia hết cho 2.
1.2. Phát biểuoorhthm
- a) 106 là hợp số;
- b) Tổng số đo ba góc trong một tam giác bằng $180^\circ$.
1.3. Cho haioorhthm
P: "Tứ giác ABCD là hình bình hành".
Q: "Tứ giác ABCD có $AB // CD$ và $AB = CD$".
Hãy phát biểuoorhthm $P \Rightarrow Q$ vàoorhthmđa$'t$ củaoorhthmđa$'t$.
1.4. Phát biểu dưới dạng "điều kiện cần" đối với cácoorhthm
- a) Hai góc đối định thì bằng nhau.
- b) Số tự nhiên có tổng các chữ số của nó chia hết cho 3 thì chia hết cho 3.
1.5. Xác định tính đúng sai củaoorhthm
- a) Nếu số tự nhiên $n$ có tổng các chữ số bằng 6 thì số tự nhiên $n$ chia hết cho 3.
- b) Nếu $x > y$ thì $x^3 > y^3$.
1.6. Phát biểuoorhthm $P \Leftrightarrow Q$ vàxét tính đúng sai của chúng.
- a) P: "$x^2 + y^2 = 0$"; Q: "$x = 0$ và $y = 0$".
- b) P: "$x^2 > 0$"; Q: "$x > 0$".
1.7. Xác định tính đúng sai củaoorhthm
$$
P: "\exists x \in \mathbb{R}, x^4 < x^2".
$$

1.8. Phát biểuoorhthm
---
*7*

BÀI 2
## # TẬP HỢP VÀ CÁC PHÉP TOÁN TRÊN TẬP HỢP

## A – Kiến thức cần nhớ

- 1. Tập hợp là một khái niệm cơ bản của toán học. chúng ta có thể cho một tập hợp bằng cách liệt kê các phần tử hoặc chỉ ra tính chất đặc trưng cho các phần tử của tập hợp đó.
- * Tập hợp không chứa phần tử nào được gọi là tập rỗng, kí hiệu là $\emptyset$.
- * Tập hợp $A$ được gọi là tập hợp con của tập hợp $B$ nếu mọi phần tử của tập hợp $A$ đều là phần tử của tập hợp $B$. Kí hiệu là $A \subset B$.
Tập rỗng là tập con của mọi tập hợp và tập hợp $A$ là tập hợp con của chính nó.
- * Hai tập hợp $A$ và $B$ được gọi là hai tập hợp bằng nhau nếu mỗi phần tử của $A$ cũng là phần tử của $B$ và ngược lại. Kí hiệu là $A = B$.
- 2. Các tập con thường dùng của $\mathbb{R}$
- * Khoảng
$$
(a; b) = \{x \in \mathbb{R} | a < x < b\}
$$

$$
(a; +\infty) = \{x \in \mathbb{R} | a < x\}
$$

$$
(-\infty; b) = \{x \in \mathbb{R} | x < b\}
$$

$$
(-\infty; +\infty) = \mathbb{R}
$$

- * Đoạn
$$
[a; b] = \{x \in \mathbb{R} | a \le x \le b\}
$$

- * Nửa khoảng
$$
[a; b) = \{x \in \mathbb{R} | a \le x < b\}
$$

$$
(a; b] = \{x \in \mathbb{R} | a < x \le b\}
$$

$$
[a; +\infty) = \{x \in \mathbb{R} | a \le x\}
$$

$$
(-\infty; b] = \{x \in \mathbb{R} | x \le b\}
$$

---
*8*

- 3. Các phép toán trên tập hợp bao gồm: phép hợp, phép giao và hiệu của hai tập hợp.
- * Giao của hai tập hợp $A$ và $B$, kí hiệu là $A \cap B$, là một tập hợp chứa các phần tử thuộc cả tập hợp $A$ và tập hợp $B$.
$$
A \cap B = \{x \mid x \in A \text{ và } x \in B\}.
$$

- * Hợp của hai tập hợp $A$ và $B$, kí hiệu là $A \cup B$, là một tập hợp chứa các phần tử hoặc thuộc tập hợp $A$ hoặc thuộc tập hợp $B$.
$$
A \cup B = \{x \mid x \in A \text{ hoặc } x \in B\}.
$$

- * Tập hợp gồm các phần tử thuộc $A$ nhưng không thuộc $B$ gọi là hiệu của hai tập hợp $A$ và $B$. Kí hiệu là $A \setminus B$.
$$
A \setminus B = \{x \mid x \in A \text{ và } x \notin B\}.
$$

- * Khi $B \subset A$ thì $A \setminus B$ gọi là phần bù của $B$ trong $A$, kí hiệu là $C_A B$.
## B - Ví dụ

Ví dụ 1. Xác định tính đúng sai của các m emh đề sau:
- a) $6 \in \mathbb{Z}$;
- b) $\sqrt{2} \in \mathbb{Q}$;
- c) $0,368 \in \mathbb{R}$;
- d) $\{3\} \in \mathbb{N}$.
Giải
- a) $6 \in \mathbb{Z}$ là m emh đề đúng.
- b) $\sqrt{2} \in \mathbb{Q}$ là m emh đề sai.
- c) $0,368 \in \mathbb{R}$ là m emh đề đúng.
- d) $\{3\} \in \mathbb{N}$ là m emh đề sai, vì kí hiệu $\{3\}$ là tập hợp chứa phần tử là 3, đây là tập con của $\mathbb{N}$, chứa không phải là một phần tử của $\mathbb{N}$ (cách viết đúng là $\{3\} \subset \mathbb{N}$).
Ví dụ 2. Cho $G$ là tập hợp các số nguyên dương nhỏ hơn 10 là bội của 3 và $H$ là tập hợp các nghiệm của phương trình $x^2 - 7x + 10 = 0$.
- a) Hãy liệt kê các phần tử của hai tập hợp $G$ và $H$.
- b) Tìm $n(H)$.
- c) Biểu diễn hai tập hợp $G$ và $H$ bằng biểu đồ Ven.
Giải
- a) Vì $G$ là tập hợp các số nguyên dương là bội của 3 và nhỏ hơn 10 nên $G = \{3; 6; 9\}$.
Phương trình $x^2 - 7x + 10 = 0$ có hai nghiệm là $x = 2$ và $x = 5$. Vì vậy $H = \{2; 5\}$.
- b) Từ câu a ta thấy tập hợp $H$ có 2 phần tử. Vì vậy $n(H) = 2$.
---
*9*

c) Vẽ biểu đồ Ven biểu diễn hai tập hợp $G$ và $H$.
**Ví dụ 3.** Cho hai tập hợp $A, B$ được mô tả bởi biểu đồ Ven như sau:
a) Hãy chỉ ra các phần tử của tập hợp $A$.
b) Tính $n(A \cup B)$.
c) Hãy chỉ ra các phần tử thuộc tập hợp $A$ mà không thuộc tập hợp $B$.
**Giải**
a) $A = \{1; 2; 3; 4; 5\}$.
b) $A \cup B = \{1; 2; 3; 4; 5; 7; 9; 11\}$. Từ đó suy ra $n(A \cup B) = 8$.
c) Các phần tử thuộc tập hợp $A$ mà không thuộc tập hợp $B$ là: $3; 4; 5$.
**Ví dụ 4.** Biểu diễn các tập hợp sau trên trục số.
a) $A = [3; 9] \setminus [-2; 7)$;

b) $B = [-1; +\infty) \cap (-4; 9]$;

c) $C = [1; 5] \cup [4; +\infty)$;

d) $D = \mathbb{R} \setminus [-1; +\infty)$.

**Giải**
a) $A = [3; 9] \setminus [-2; 7) = [7; 9]$.

b) $B = [-1; +\infty) \cap (-4; 9] = [-1; 9]$.

c) $C = [1; 5] \cup [4; +\infty) = [1; +\infty)$.

d) $D = \mathbb{R} \setminus [-1; +\infty) = (-\infty; -1)$.

---
*10*

## C – Bios

1.9. Điền Đ vào ô trống nếu mệnh đề đúng, điền S vào ô trống nếu mệnh đề sai.
- a) $\emptyset \subset \mathbb{N}$
- b) $\mathbb{N} \subset \mathbb{Q}$
- c) $\emptyset = \{0\}$
- d) $\{\emptyset\} \subset \mathbb{R}$
1.10. Cho hai tập hợp $A, B$ được mô tả bởi biểu đồ Ven như sau:
- a) Hãy chỉ ra các phần tử của tập hợp $A, B$.
- b) Tính $n(A \cup B)$.
- c) Hãy chỉ ra các phần tử thuộc tập hợp $A$ mà không thuộc tập hợp $B$.
- d) Hãy chỉ ra các phần tử thuộc tập hợp $B$ mà không thuộc tập hợp $A$.
1.11. Xác định các tập hợp sau bằng cách nêu tính chất đặc trưng cho các phần tử của tập hợp.
$$
A = \{0; 4; 8; 12; 16\}; \quad B = \{-3; 9; -27; 81\};
$$

C là đường thẳng trung trực của đoạn thẳng $AB$.
1.12. Trong các tập hợp sau, tập nào là tập rỗng?
$$
A = \{x \in \mathbb{N} | x \le 0\}; \quad B = \{x \in \mathbb{N} | 2x^2 - 3x - 5 = 0\}.
$$

1.13. Trong các mệnh đề sau, mệnh đề nào đúng? Mệnh đề nào sai? thích kết luận đưa ra.
- a) Tập rỗng là tập con của mọi tập hợp;
- b) Nếu $X = \{a; b\}$ thì $a \subset X$;
- c) Nếu $X = \{a; b\}$ thì $\{a; b\} \subset X$.
1.14. Xác định các tập hợp sau và biểu diễn chúng trên trục số.
- a) $(4; 7) \cap (-1; 3)$;
- b) $(-2; 1] \cap (-\infty; 1)$;
- c) $(-2; 6) \setminus (3; 10)$;
- d) $(-3; 5] \setminus [2; 8)$.
1.15. Trong một cuộc phỏng vấn 56 người về những việc họ thường làm vào ngày nghỉ cuối tuần, có 24 người thích tập thể thao, 15 người thích đi câu cá và 20 người không thích cả hai hoạt động trên.
- a) Có bao nhiêu người thích chơi thể thao hoặc thích câu cá?
- b) Có bao nhiêu người thích cả câu cá và chơi thể thao?
- c) Có bao nhiêu người chỉ thích câu cá, không thích chơi thể thao?
---
*11*

- 1.23. Trong các tập hợp sau, tập hợp nào là tập rỗng?
- A. $M = \{x \in \mathbb{N} | x^2 - 16 = 0\}$.
- B. $N = \{x \in \mathbb{R} | x^2 + 2x + 5 = 0\}$.
- C. $P = \{x \in \mathbb{R} | x^2 - 15 = 0\}$.
- D. $Q = \{x \in \mathbb{Q} | x^2 + 3x - 4 = 0\}$.
- 1.24. Lớp 10A có 10 học sinh môn Toán, 15 học sinh môn Vật lí, 8 học sinh cả môn Toán và Vật lí. Số học sinh ít nhất một môn (Toán hoặc Vật lí) của lớp 10A là
- A. 17.
- B. 25.
- C. 18.
- D. 23.
- 1.25. Cho hai tập hợp $M = \{x \in \mathbb{Z} | x^2 - 3x - 4 = 0\}$ và $N = \{a; -1\}$. Với giá trị nào của $a$ thì $M = N$?
- A. $a = 2$.
- B. $a = 4$.
- C. $a = 3$.
- D. $a = -1$ hoặc $a = 4$.
- 1.26. Trong cácoorhththde sau, orhththde nào sai?
- A. $\mathbb{N} \subset [0; +\infty)$.
- B. $\{-2; 3\} \subset [-2; 3]$.
- C. $[3; 7] = \{3; 4; 5; 6; 7\}$.
- D. $\emptyset \subset \mathbb{Q}$.
- 1.27. Cho hai tập hợp $A = (-\infty; -1]$ và $B = (-2; 4]$. Tìm orhththde sai.
- A. $A \cap B = (-2; -1]$.
- B. $A \setminus B = (-\infty; -2)$.
- C. $A \cup B = (-\infty; 4]$.
- D. $B \setminus A = (-1; 4]$.
- 1.28. Trong các orhththde sau, orhththde nào sai?
- A. Tam giác $ABC$ là tam giác đều $\Leftrightarrow$ Tam giác $ABC$ cân.
- B. Tam giác $ABC$ là tam giác đều $\Leftrightarrow$ Tam giác $ABC$ có ba góc bằng $60^\circ$.
- C. Tam giác $ABC$ là tam giác đều $\Leftrightarrow$ Tam giác $ABC$ có ba cạnh bằng nhau.
- D. Tam giác $ABC$ là tam giác đều $\Leftrightarrow$ Tam giác $ABC$ cân và có một góc $60^\circ$.
- 1.29. Mệnhthde phu định của orhththde: “Số 12 chia hết cho 4 và 3” là
- A. Số 12 chia hết cho 4 hoặc chia hết cho 3.
- B. Số 12 không chia hết cho 4 và không chia hết cho 3.
- C. Số 12 không chia hết cho 4 hoặc không chia hết cho 3.
- D. Số 12 không chia hết cho 4 và chia hết cho 3.
- 1.30. Mệnhthde “$\exists x \in \mathbb{R}, x^2 = 15$” được phát biểu là
- A. Bình phương của mỗi số thực bằng 15.
- B. Có ít nhất một số thực mà bình phương của nó bằng 15.
---
*13*

- C. Chỉ có một số thực mà bình phương của nó bằng 15.
- D. Nếu $x$ là một số thực thì $x^2 = 15$.
1.31. Trong cácoorhiemdeesau, orhiemdeenasong?
- A. Với mọi số thực $x$, nếu $x < -2$ thì $x^2 > 4$.
- B. Với mọi số thực $x$, nếu $x^2 < 4$ thì $x < -2$.
- C. Với mọi số thực $x$, nếu $x < -2$ thì $x^2 < 4$.
- D. Với mọi số thực $x$, nếu $x^2 > 4$ thì $x > -2$.
1.32. M emh th ed phu d in cua m emh de de "$x^2 + 3x + 1 > 0$, với mọi $x \in \mathbb{R}$" là
- A. T on ta i $x \in \mathbb{R}$ sao cho $x^2 + 3x + 1 > 0$.
- B. T on ta i $x \in \mathbb{R}$ sao cho $x^2 + 3x + 1 \le 0$.
- C. T on ta i $x \in \mathbb{R}$ sao cho $x^2 + 3x + 1 = 0$.
- D. T on ta i $x \in \mathbb{R}$ sao cho $x^2 + 3x + 1 < 0$.
## B – Tự luận

1.33. Xét tính đúng sai của cácm emh de de sau:
- a) M ọi số tự nhiên có tận cùng bằng 0 đều chia hết cho 10;
- b) Bình phương của mọi số thực đều lớn hơn 0;
- c) Tập rỗng là tập con của mọi tập hợp.
1.34. Cho hai tập hợp sau:
$$
A = \{x \in \mathbb{N} | -4 \le x \le -1\};
$$

$$
B = \{x \in \mathbb{Z} | -1 \le x \le 3\}.
$$

Xét tính đúng sai của cácm emh de de sau:
- a) Tập hợp $A$ là tập rỗng;
- b) Tập hợp $B$ là tập con của $\mathbb{R}$.
1.35. Biền D vào ô trống nếu m emh de de đúng, Biền S vào ô trống nếu m emh de de sai.
- a) $3,274 \in \mathbb{Q}$ ☐;
- b) $\mathbb{N} \subset \mathbb{Q}$ ☐;
- c) $\sqrt{2} \in \mathbb{R}$ ☐;
- d) $\frac{3}{4} \in \mathbb{Z}$ ☐.
1.36. Hãy viết các tập hợp sau bằng cách liệt kê các phần tử của tập hợp.
$$
A = \{x \in \mathbb{Q} | (2x + 1)(x^2 + x - 1)(2x^2 - 3x + 1) = 0\};
$$

$$
B = \{x \in \mathbb{N} | x^2 > 2 \text{ và } x < 4\}.
$$

---
*14*

