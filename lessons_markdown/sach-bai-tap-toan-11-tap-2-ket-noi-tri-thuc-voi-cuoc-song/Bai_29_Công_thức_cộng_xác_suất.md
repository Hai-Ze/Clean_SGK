# Bai 29 Công thức cộng xác suất

================================================================================

- 8.2. Một chiến hạm có ba bộ phận A, B, C có tầm quan trọng khác nhau. Chiến hạm sẽ bị chìm khi và chỉ khi:
- Hoặc có một quả ngư lôi bắn trúng bộ phận A;
- Hoặc có hai quả ngư lôi bắn trúng bộ phận B;
- Hoặc có ba quả ngư lôi bắn trúng bộ phận C.
Giả sử có hai quả ngư lôi bắn trúng chiến hạm. Xét hai biến cố K: “Hai quả trúng vào C”, H: “Một quả trúng vào B, một quả trúng vào C”.
Gọi M là biến cố: “Chiến hạm không bị chìm”. Chứng tỏ rằng M là biến cố hợp của H và K.
- 8.3. Có bốn chiếc hộp I, II, III, IV mỗi hộp 10 tấm thẻ, đánh số từ 1 đến 10. Từ mỗi hộp rút ngẫu nhiên một tấm thẻ. Gọi a, b, c, d là số ghi trên thẻ tương ứng rút từ I, II, III, IV.
Xét các biến cố sau:
A: “a là số chans”; B: “b là số chans”; C: “c là số chans”; D: “d là số chans”;
E: “ad là số lẻ”; F: “bc là số lẻ”, G: “ad - bc là số chans”.
Chứng tỏ rằng:
$$
a) E = \overline{AD}, F = \overline{BC};
$$

$$
b) G = EF \cup \overline{EF}.
$$

- 8.4. Hai bạn Sơn và Tùng, mỗi bạn gieo đồng thời hai đồng xu cân đối. Xét hai biến cố sau:
E: “Cả hai đồng xu bạn Sơn gieo đều ra mặt sấp”.
F: “Hai đồng xu bạn Tùng gieo có một sấp, một ngửa”.
Chứng tỏ rằng E và F độc lập.
- 8.5. Một chiếc Put có 12 tấm thẻ được đánh số từ 1 đến 12. Bạn Hoà rút ngẫu nhiên một tấm thẻ trong Put để sang bên cạnh.Tiếp theo, bạn Bình rút ngẫu nhiên tiếp một tấm thẻ. Xét hai biến cố sau:
M: “Bạn Hoà rút được tấm thẻ ghi số lẻ”;
N: “Bạn Bình rút được tấm thẻ ghi số chans”.
Chứng tỏ rằng hai biến cố M và N không độc lập.
---
*46*

BÀI 29
## # CÔNG THỨC CỘNG XÁC SUẤT

## A - Kiến thức cần nhớ

- * Biến cố A và biến cố B được gọi là xung khắc nếu A và B không đồng thời xảy ra.
Giả sử A, B là tập con của không gian mẫu $\Omega$. A và B xung khắc khi và chỉ khi $A \cap B = \emptyset$.
- * Công thức cộng xác suất cho hai biến cố xung khắc: Cho A và B là hai biến cố xung khắc. Khi đó ta có:
$$
P(A \cup B) = P(A) + P(B).
$$

- * Công thức cộng xác suất: Cho hai biến cố A và B. Khi đó ta có:
$$
P(A \cup B) = P(A) + P(B) - P(AB).
$$

## B - Ví dụ

**Ví dụ 1.** Trong một có 8 viên bi xanh và 6 viên bi đỏ. Lấy ngẫu nhiên 2 viên bi trong. Gọi A là biến cố: “Cả hai viên bi có màu xanh”; B là biến cố: “Có một viên bi màu xanh và một viên bi màu đỏ”.
- a) Tính $P(A)$ và $P(B)$.
- b) Tính xác suất để trong hai viên bi lấy ra có ít nhất một viên bi màu xanh.
Giải
- a) Ta có $n(\Omega) = C_{14}^2 = 91$; $n(A) = C_8^2 = 28$, $n(B) = 8 \cdot 6 = 48$.
$$
\text{Vậy } P(A) = \frac{28}{91}, P(B) = \frac{48}{91}.
$$

- b) **Cách 1:** Xét biến cố C: “Trong hai viên bi lấy ra có ít nhất một viên bi màu xanh”, nên C là biến cố hợp của A và B. Do A và B là hai biến cố xung khắc
$$
\text{nên } P(C) = P(A) + P(B) = \frac{28}{91} + \frac{48}{91} = \frac{76}{91}.
$$

**Cách 2:** Xét biến cố đối $\bar{C}$: “Cả hai viên bi lấy ra đều có màu đỏ”. Khi đó
$$
n(\bar{C}) = C_6^2 = 15. \text{ Suy ra } P(\bar{C}) = \frac{15}{91}.
$$

$$
\text{Vậy } P(C) = 1 - P(\bar{C}) = 1 - \frac{15}{91} = \frac{76}{91}.
$$

---
*47*

