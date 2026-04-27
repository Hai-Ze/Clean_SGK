# Bai 28 Biến cố hợp, biến cố giao, biến cố độc lập

================================================================================

## B - Tự luận

- 7.51. Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $a$, tam giác $SAB$ đều và $SC = a\sqrt{2}$. Gọi $H$ là trung điểm của cạnh $AB$.
- a) Chứng minh rằng $SH \perp (ABCD)$.
- b) Tính theo $a$ thể tích khối chóp $S.ABCD$.
- c) Tính theo $a$ khoảng cách từ điểm $A$ đến mặt phẳng $(SBD)$.
- 7.52. Cho hình chóp $S.ABCD$ có $SA \perp (ABCD)$, biết $ABCD$ là hình vuông cạnh bằng $a$ và $SA = a\sqrt{2}$.
- a) Chứng minh rằng $(SAC) \perp (SBD)$ và $(SAD) \perp (SCD)$.
- b) Gọi $BE, DF$ là hai đường cao của tam giác $SBD$. Chứng minh rằng $(ACF) \perp (SBC)$ và $(AEF) \perp (SAC)$.
- c) Tính theo $a$ khoảng cách giữa hai đường thẳng $BD$ và $SC$.
- 7.53. Cho hình chóp tư giác đều $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh bằng $a$, cạnh bên $SA = \frac{a\sqrt{5}}{2}$. Gọi $SM, SN$ lần lượt là đường cao của tam giác $SAD$ và tam giác $SBC$.
- a) Chứng minh rằng $(SMN) \perp (ABCD)$.
- b) Tính số đo của góc nhị diện $[S, AD, B]$.
- c) Tính theo $a$ thể tích khối chóp $S.ABCD$.
- 7.54. Cho hình lăng trụ đứng $ABC.A'B'C'$ có $\widehat{BAC} = 60^\circ$, $AB = 2a$, $AC = 3a$ và số đo của góc nhị diện $[A', BC, A]$ bằng $45^\circ$.
- a) Tính theo $a$ khoảng cách từ điểm $A$ đến mặt phẳng $(A'BC)$.
- b) Tính theo $a$ thể tích khối lăng trụ $ABC.A'B'C'$.
- 7.55. Cho hình lập phương $ABCD.A'B'C'D'$ có cạnh bằng $a$. Gọi $M, N$ lần lượt là trung điểm của các cạnh $AB, AD$.
- a) Tính theo $a$ thể tích khối chóp cụt $AMN.A'B'D'$.
- b) Tính theo $a$ khoảng cách giữa hai đường thẳng $MN$ và $A'B$.
- 7.56. Một bể chứa nước hình chữ nhật $ABCD.A'B'C'D'$ được đặt trên một mái nhà nghiêng so với mặt đất nằm ngang góc $10^\circ$, $AB = 1$ m, $AD = 1,5$ m, $AA' = 1$ m. Đáy bể là hình chữ nhật $ABCD$. Các điểm $A, B$ cùng ở độ cao $5$ m (so với mặt đất), các điểm $C, D$ ở độ cao lớn hơn so với độ cao của các điểm $A, B$. Khi nước trong bể phẳng lăng người ta đo được khoảng cách giữa đường mép nước ở mặt phẳng $(ABB'A')$ và mặt đáy của bể là $80$ cm. Tính thể tích của phần nước trong bể.
---
*43*

CHƯƠNG VIII CÁC QUY TẮC TÍNH XÁC SUẤT
## BÀI 28

## BIẾN CỐ HỢP, BIẾN CỐ GIAO, BIẾN CỐ ĐỘC LẬP

## A – Kiến thức cần nhớ

- Cho A và B là hai biến cố. Biến cố: “A hoặc B xảy ra” được gọi là biến cố hợp của A và B và được kí hiệu là $A \cup B$.
- Giả sử A, B là tập con của không gian mẫu $\Omega$. Biến cố hợp của A và B là tập con $A \cup B$ của không gian mẫu $\Omega$.
- Cho A và B là hai biến cố. Biến cố: “A và B đều xảy ra” được gọi là biến cố giao của A và B và được kí hiệu là $AB$.
- Giả sử A, B là tập con của không gian mẫu $\Omega$. Biến cố giao $AB$ là tập con $A \cap B$ của không gian mẫu $\Omega$.
- Hai biến cố A và B được gọi là độc lập nếu việc xảy ra hay không xảy ra của biến cố này không ảnh hưởng tới xác suất xảy ra của biến cố kia.
- Nếu cặp biến cố $(A, B)$ độc lập thì các cặp biến cố $(A, \bar{B})$; $(\bar{A}; B)$ và $(\bar{A}, \bar{B})$ cũng độc lập.
## B – Ví dụ

Ví dụ 1. Hai xạ thủ X, Y mỗi người bắn một viên đạn vào một mục tiêu. Xét các biến cố A: “Xạ thủ X bắn trúng”; B: “Xạ thủ Y bắn trúng”.
Nêu nội dung của các biến cố $AB, A \cup B, \bar{A}\bar{B}, \bar{A}B, A\bar{B}, A\bar{B} \cup \bar{A}\bar{B}$.
Giải
- $AB$: “Cả hai xạ thủ bắn trúng”.
- $A \cup B$: “Có ít nhất một xạ thủ bắn trúng”.
- $\bar{A}\bar{B}$: “Cả hai xạ thủ bắn trượt”.
- $\bar{A}B$: “Xạ thủ X bắn trượt, xạ thủ Y bắn trúng”.
---
*44*

- $\overline{AB}$: “Xạ thủ X bắn trúng, xạ thủ Y bắn trượt”.
- $\overline{AB} \cup \overline{AB}$: “Chỉ có một xạ thủ bắn trúng”.
**Ví dụ 2.** Có haichiếchộpA, B mỗihộphộdựng30tấmthẻ, đánh số từ 1 đến 30. Từ mỗihộphộrút ngẫu nhiên mộttấmthẻ. Kí hiệua, b là số ghi trên theltương ứng rút từhộpA vàhộpB.
Gọi M là biến cố: “a là số chắn”; N là biến cố: “b là số chắn”.
Xét biến cố E: “a + b là số lẻ”.
Chứng tỏ rằng $E = \overline{MN} \cup \overline{MN}$.
## Giải

Nếu $\overline{MN}$ xảy ra thì a là số chắn, b là số lẻ, do đó $a + b$ lẻ tức là E xảy ra.
Nếu $\overline{MN}$ xảy ra thì a là số lẻ, b là số chắn, do đó $a + b$ lẻ tức là E xảy ra.
Ngược lại, nếu E xảy ra thì a và b phải khác tính chắn lẻ. Nếu a chắn, b lẻ thì $\overline{MN}$ xảy ra. Nếu a lẻ, b chắn thì $\overline{MN}$ xảy ra.
Vậy $E = \overline{MN} \cup \overline{MN}$.
**Ví dụ 3.** Có hai lọ hoa. Lọ I cắm 5 bông hoa hồng và 3 bông hoa cúc. Lọ II cắm 4 bông hoa hồng và 5 bông hoa thược dược. Lấy ngẫu nhiên đồng thời từ mỗi lọ một bông hoa. Xét hai biến cố sau:
A: “Lấy được bông hoa hồng từ lọ I”, B: “Lấy bông hoa hồng từ lọ II”.
Chứng tỏ rằng A và B độc lập.
## Giải

Dù A có xảy ra (lấy được bông hoa hồng) hay A không xảy ra (lấy được bông hoa cúc) ta đều có $P(B) = \frac{4}{9}$.
Dù B có xảy ra (lấy được bông hoa hồng) hay B không xảy ra (lấy được bông hoa thược dược) ta đều có $P(A) = \frac{5}{8}$.
Việc xảy ra hay không xảy ra của biến cố này không ảnh hưởng tới xác suất xảy ra của biến cố kia. vậy A và B độc lập.
## C -Board

- 8.1. Mộthộphộdựng70tấmthẻ, đánh số từ 1 đến 70. Rút ngẫu nhiên mộttấmthẻ. Kí hiệua là số ghi trên the. GọiA là biến cố: “a là ước của 28”, B là biến cố: “a là ước của 70”. Xét biến cố C: “a là ước của 14”. Chứng tỏ C là biến cố giao của A và B.
---
*45*

