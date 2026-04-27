# Bai 26 Biến cố và định nghĩa cổ điển của xác suất

================================================================================

- 8.33. Trong hình sau đây, mỗi cạnh của tam giác đều được chia thành 6 đoạn thẳng bằng nhau bởi 5 điểm nằm bên trong cùng với hai đâu mút. Hỏi có bao nhiêu tam giác có định là các chấm điểm ở trong hình:
- 8.34. Hình sau đây được tạo thành từ hai họ đường thẳng vuông góc, mỗi họ gồm 6 đường thẳng song song.
Hỏi có bao nhiêu hình chữ nhật khác nhau được tạo thành?
- 8.35. a) Có bao nhiêu dãy kí tự gồm 4 chữ cái (có thể là vô nghĩa) được tạo thành bằng cách sắp xếp các chữ cái của từ "NGHI"?
- b) Có bao nhiêu dãy kí tự gồm 6 chữ cái (có thể là vô nghĩa) được tạo thành bằng cách sắp xếp các chữ cái của từ "NGHIÊN"?
- c) Có bao nhiêu dãy kí tự gồm 7 chữ cái (có thể là vô nghĩa) được tạo thành bằng cách sắp xếp các chữ cái của từ "NGHIÊNG"?
- 8.36. Tính $(\sqrt{3} + \sqrt{2})^5 - (\sqrt{3} - \sqrt{2})^5$.
- 8.37. Giả sử hệ số của $x$ trong khai triển của $\left(x^2 + \frac{r}{x}\right)^5$ bằng 640. Xác định giá trị của $r$.
---
*60*

CHƯƠNG IX
TÍNH XÁC SUẤT
THEO ĐỊNH NGHĨA CỔ ĐIỂN
## BÀI 26

## BIẾN CỐ VÀ ĐỊNH NGHĨA CỔ ĐIỂN CỦA XÁC SUẤT

## A – Kiến thức cần nhớ

- * Phép thử ngẫu nhiên (gọi tắt là phép thử) là một thí nghiệm hay một hành động mà kết quả của nó không thể biết trước được. Tập hợp tất cả các kết quả có thể xảy ra khi thực hiện phép thử được gọi là không gian mẫu của phép thử và kí hiệu là $\Omega$.
- * Kết quả của phép thử làm cho biến cố $E$ xảy ra gọi là kết quả thuận lợi cho $E$. Biến cố $E$ là một tập con của không gian mẫu $\Omega$, bao gồm tất cả các kết quả thuận lợi cho $E$.
- * Biến cố đối của biến cố $E$ là biến cố: “$E$ không xảy ra” và được kí hiệu là $\bar{E}$. đó là phần bù của $E$ trong $\Omega$.
- * Cho phép thử $T$ có không gian mẫu là $\Omega$ với các kết quả có thể của $T$ là đồng khả năng. Nếu $E$ là một biến cố liên quan đến phép thử $T$ thì xác suất của $E$ được cho bởi công thức
$$
P(E) = \frac{n(E)}{n(\Omega)}
$$

tức là xác suất của $E$ bằng tỉ số giữa số kết quả thuận lợi của $E$ và số kết quả có thể.
- * Nếu biến cố $E$ có xác suất là $P(E)$ thì khi thực hiện phép thử $n$ lần ($n \ge 30$), thì số lần xuất hiện biến cố $E$ sẽ xấp xỉ bằng $nP(E)$ ($n$ càng lớn thì sai số tương đối càng bé).
## B – Ví dụ

Ví dụ 1. Một túi có chứa 3 viên bi xanh, 4 viên bi đỏ, 5 viên bi đen và 6 viên bi trắng. Lấy ngẫu nhiên một viên bi từ trong túi.
a) Mô tả không gian mẫu.
b) Gọi $H$ là biến cố “Bi rút ra có màu đỏ”. Các biến cố $H$ và $\bar{H}$ là các tập con nào của không gian mẫu?
---
*61*

- c) Gọi $K$ là biến cố “Bi rút ra có màu xanh hoặc màu trắng”. Các biến cố $K$ và $\bar{K}$ là các tập con nào của không gian mẫu?
## Giải

Kí hiệu 3 viên bi xanh là $X_1, X_2, X_3$; 4 viên bi đỏ là $D_1, D_2, D_3, D_4$; 5 viên bi đen là $B_1, B_2, B_3, B_4, B_5$, và 6 viên bi trắng là $T_1, T_2, T_3, T_4, T_5, T_6$. Ta có
$$
\text{a) } \Omega = \{X_1; X_2; X_3; D_1; D_2; D_3; D_4; B_1; B_2; B_3; B_4; B_5; T_1; T_2; T_3; T_4; T_5; T_6\}.
$$

$$
\text{b) } H = \{D_1; D_2; D_3; D_4\}.
$$

$$
\bar{H} = \{X_1; X_2; X_3; B_1; B_2; B_3; B_4; B_5; T_1; T_2; T_3; T_4; T_5; T_6\}.
$$

$$
\text{c) } K = \{X_1; X_2; X_3; T_1; T_2; T_3; T_4; T_5; T_6\}.
$$

$$
\bar{K} = \{D_1; D_2; D_3; D_4; B_1; B_2; B_3; B_4; B_5\}.
$$

Ví dụ 2. Xếp ngẫu nhiên 3 bạn An, Bình, Cường đứng thành một hàng dọc. Tính xác suất để
- a) An không đứng cuối hàng;
- b) Bình và Cường đứng cạnh nhau;
- c) An đứng giữa Bình và Cường;
- d) Bình đứng trước An.
## Giải

Kí hiệu A, B, C tương ứng là An, Bình, Cường. Ta có
$$
\Omega = \{ABC; ACB; BCA; BAC; CAB; CBA\}. \text{Vậy } n(\Omega) = 6.
$$

$$
\text{a) Gọi } E \text{ là biến cố đang xét. Ta có } E = \{ABC; BAC; CAB; ACB\}, n(E) = 4.
$$

$$
\text{Vậy } P(E) = \frac{4}{6} = \frac{2}{3}.
$$

$$
\text{b) Gọi } F \text{ là biến cố đang xét. Ta có } F = \{ABC; ACB; BCA; CBA\}, n(F) = 4.
$$

$$
\text{Vậy } P(F) = \frac{4}{6} = \frac{2}{3}.
$$

$$
\text{c) Gọi } G \text{ là biến cố đang xét. Ta có } G = \{BAC; CAB\}, n(G) = 2.
$$

$$
\text{Vậy } P(G) = \frac{2}{6} = \frac{1}{3}.
$$

$$
\text{d) Gọi } H \text{ là biến cố đang xét. Ta có } H = \{BAC; BCA; CBA\}, n(H) = 3.
$$

$$
\text{Vậy } P(H) = \frac{3}{6} = \frac{1}{2}.
$$

---
*62*

