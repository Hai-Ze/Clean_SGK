# Bai 27 Thực hành tính xác suất theo định nghĩa cổ điển

================================================================================

## C – Vấn đề

- 9.1. Gieo một con xúc xắc liên tiếp hai lần.
a) Mô tả không gian mẫu.
b) Gọi A là biến cố: “Tổng số chấm xuất hiện lớn hơn hay bằng 8”. Biến cố A và $\bar{A}$ là các tập con nào của không gian mẫu?
- 9.2. Gieo một con xúc xắc đồng thời rút ngẫu nhiên một thẻ từ một có 4 thẻ A, B, C, D.
a) Mô tả không gian mẫu.
b) Xét các biến cố sau:
E: “Con xúc xắc xuất hiện mặt 6”;
F: “Rút được thẻ A hoặc con xúc xắc xuất hiện mặt 5”.
Các biến cố E, $\bar{E}$, F và $\bar{F}$ là các tập con nào của không gian mẫu?
- 9.3. Hai túi I và II chứa các tấm thẻ được đánh số. Túi I: {1; 2; 3; 4}, túi II: {1; 2; 3; 4; 5}. Rút ngẫu nhiên từ mỗi túi I và II một tấm thẻ.
a) Mô tả không gian mẫu.
b) Xét các biến cố sau:
A: “Hai số trên hai tấm thẻ bằng nhau”;
B: “Hai số trên hai tấm thẻ chênh nhau 2”;
C: “Hai số trên hai tấm thẻ chênh nhau lớn hơn hay bằng 2”.
Các biến cố A, $\bar{A}$, B, $\bar{B}$, C, $\bar{C}$, là các tập con nào của không gian mẫu?
- 9.4. Gieo một đồng xu và một con xúc xắc đồng thời. Tính xác suất của biến cố A: “Đồng xu xuất hiện mặt sấp hoặc con xúc xắc xuất hiện mặt 5 chấm”.
- 9.5. Có hai I và II. Hộp thứ nhất chứa 12 tấm thẻ vàng đánh số từ 1 đến 12. Hộp thứ hai chứa 6 tấm thẻ đỏ đánh số từ 1 đến 6. Rút ngẫu nhiên từ mỗi một tấm thẻ. Tính xác suất của các biến cố:
a) A: “Cả hai tấm thẻ đều mang số 5”.
b) B: “Tổng hai số trên hai tấm thẻ bằng 6”.
- 9.6. Có ba chiếc. Hộp thứ nhất chứa 5 tấm thẻ đánh số từ 1 đến 5. Hộp thứ hai chứa 6 tấm thẻ đánh số từ 1 đến 6. Hộp thứ ba chứa 7 tấm thẻ đánh số từ 1 đến 7. Từ mỗi rút ngẫu nhiên một tấm thẻ. Tính xác suất để tổng ba số ghi trên ba tấm thẻ bằng 15.
---
*63*

BÀI 27
## # THỰC HÀNH TÍNH XÁC SUẤT THEO ĐỊNH NGHĨA CỔ ĐIỂN

## A – Kiến thức cần nhớ

- * Trong nhiều bài toán, để tính số phần tử của không gian mẫu và biến cố ta sử dụng phương pháp tổ hợp như: các quy tắc đếm, các công thức tính số hoán vị, chỉnh hợp và tổ hợp.
- * Trong một số bài toán, phép thử được hình thành từ một vài phép thử. Khi đó để có thể mô tả đầy đủ, trực quan không gian mẫu và biến cố, ta sử dụng sơ đồ hình cây.
- * Cho $E$ là một biến cố. Xác suất của biến cố đối $\bar{E}$ liên hệ với xác suất của $E$ bởi công thức sau:
$$
P(\bar{E}) = 1 - P(E).
$$

Trong một số bài toán, nếu tính trực tiếp xác suất của một biến cố gặp khó khăn, ta có thể tính gián tiếp bằng cách tính xác suất biến cố đối của nó.
## B – Ví dụ

**Ví dụ 1.** Một 301301035
**Giải.** Ta có $n(\Omega) = C_{30}^{10}$.
Gọi $E$ là biến cố “Trong 10 số có 5 số chia hết cho 3 và 5 số không chia hết cho 3”. Trong tập $\{1; 2; \dots; 30\}$ có 10 số chia hết cho 3 và 20 số không chia hết cho 3. Vì vậy có $C_{10}^5$ cách chọn 5 số chia hết cho 3 từ 10 số chia hết cho 3; có $C_{20}^5$ cách chọn 5 số không chia hết cho 3 từ 20 số không chia hết cho 3. Theo quy tắc nhân, ta có $n(E) = C_{10}^5 C_{20}^5$.
$$
\text{Vậy } P(E) = \frac{C_{10}^5 C_{20}^5}{C_{30}^{10}} \approx 0,13.
$$

**Ví dụ 2.** Gieo một đồng tiền cân đối ba lần.
- a) Vẽ sơ đồ hình cây mô tả các phần tử của không gian mẫu.
---
*64*

b) Tính xác suất của các biến cố:
A: “Trong ba lần gieo có hai lần sấp, một lần ngửa”;
B: “Trong ba lần gieo có ít nhất một lần sấp”.
**Giải**
a) Kí hiệu S là đồng tiền ra mặt sấp, N là đồng tiền ra mặt ngửa.
Ta có sơ đồ hình cây:
Các nhánh cây là: SSS, SSN, SNS, SNN, NSS, NSN, NNS, NNN.
Vậy $\Omega = \{SSS; SSN; SNS; SNN; NSS; NSN; NNS; NNN\}$, $n(\Omega) = 8$.
$$
\text{b) } A = \{SSN; SNS; NSS\}, n(A) = 3. \text{ Vậy } P(A) = \frac{3}{8}.
$$

$$
B = \{SSS; SSN; SNS; SNN; NSS; NSN; NNS\}, n(B) = 7. \text{ Vậy } P(B) = \frac{7}{8}.
$$

**Ví dụ 3.** Gieo ba con xúc xắc cân đối. Tính xác suất để có ít nhất một con xúc xắc xuất hiện mặt 6 chấm.
**Giải**
Gọi E là biến cố “Có ít nhất một con xúc xắc xuất hiện mặt 6 chấm”.
Ta có $\Omega = \{(a; b; c), 1 \le a, b, c \le 6\}$. Theo quy tắc nhân $n(\Omega) = 6 \cdot 6 \cdot 6 = 216$.
Tuy nhiên khó kiểm đếm trực tiếp được $n(E)$. Ta chuyển qua tính xác suất của biến cố đối.
Ta có $\bar{E}$: “Không có con xúc xắc nào xuất hiện mặt 6 chấm” là biến cố đối của E.
$\bar{E} = \{(i; j; k), 1 \le i, j, k \le 5\}$. Theo quy tắc nhân $n(\bar{E}) = 5 \cdot 5 \cdot 5 = 125$.
$$
P(\bar{E}) = \frac{125}{216}.
$$

$$
\text{Do đó } P(E) = 1 - P(\bar{E}) = 1 - \frac{125}{216} = \frac{91}{216}.
$$

---
*65*

## C – Vấn đề

- 9.7. At one restaurant, there are 50 customers. There are $2x$ customers of the same gender and $y$ female customers. After one hour, $y - 6$ customers of the same gender leave and $2x - 5$ new customers come. Choose a group of one customer. Calculate the probability that a female customer is chosen. Find $x$ and $y$.
- 9.8. One class has 40 students. There are 16 boys. In the class, there are 3 boys and 16 girls. Choose a group of one student. Calculate the probability that a boy is chosen.
- 9.9. There are three groups of customers. Group I has one boy and one girl. Group II has one boy and one girl. Group III has one boy and one girl. All customers in each group have the same gender. From each group, one customer is chosen. Choose a group of one customer.
- a) Draw a diagram of the tree of the boy and girl of the same group. Draw all possible combinations.
- b) Calculate the probability that a boy is chosen from a group of one boy and one girl.
- 9.10. There are three groups of customers. Group I has 1 ticket. Group II has 2 tickets. Group III has 3 tickets. From each group, one ticket is drawn. Draw all possible combinations.
- 9.11. On one floor, there are 3 restaurants A, B, C. Two of you, Text and Sea, choose a restaurant.
- a) Draw a diagram of the tree of the two of you on the floor. Draw all possible combinations.
- b) Calculate the probability that you choose restaurant C.
- E: "Two of you are on the same restaurant".
- F: "Two of you are on different restaurants".
- 9.12. On one floor, there are two restaurants A, B. Two of you, Sun and Sea, choose a restaurant.
- a) Draw a diagram of the tree of the two of you on the floor. Draw all possible combinations.
- b) Calculate the probability that you choose restaurant C.
- All combinations are equal.
- Each combination has 2 people.
- Restaurant A has 3 people, restaurant B has 1 person.
- One restaurant has 3 people, the other has 1 person.
---
*66*

BÀI TẬP CUỐI CHƯƠNG IX
## A – Trắc nghiệm

9.13. Xếp ngẫu nhiên ba bạn An, Bình, Cường đứng trên một hàng dọc.
- a) Xác suất để An không đứng cuối hàng là
- A. $\frac{2}{3}$
- B. $\frac{1}{3}$
- C. $\frac{3}{5}$
- D. $\frac{2}{5}$
- b) Xác suất để Bình và Cường đứng cạnh nhau là
- A. $\frac{1}{4}$
- B. $\frac{2}{3}$
- C. $\frac{2}{5}$
- D. $\frac{1}{2}$
- c) Xác suất để An đứng giữa Bình và Cường là
- A. $\frac{2}{3}$
- B. $\frac{1}{3}$
- C. $\frac{3}{5}$
- D. $\frac{2}{5}$
- d) Xác suất để Bình đứng trước An là
- A. $\frac{1}{4}$
- B. $\frac{2}{3}$
- C. $\frac{2}{5}$
- D. $\frac{1}{2}$
9.14. Một cái túi đứng 3 viên bi đỏ, 5 viên bi xanh và 6 viên bi vàng. Chọn ngẫu nhiên 3 viên bi. Xác suất để chọn được 3 viên bi màu đỏ là
- A. $\frac{1}{364}$
- B. $\frac{1}{14}$
- C. $\frac{1}{182}$
- D. $\frac{1}{95}$
9.15. Gieo hai con xúc xắc cân đối.
- a) Xác suất để có đúng 1 con xúc xắc xuất hiện mặt 6 chấm là
- A. $\frac{11}{36}$
- B. $\frac{1}{3}$
- C. $\frac{5}{18}$
- D. $\frac{4}{9}$
- b) Xác suất để tổng số chấm xuất hiện trên hai con xúc xắc nhỏ hơn hoặc bằng 7 là
- A. $\frac{11}{36}$
- B. $\frac{7}{12}$
- C. $\frac{5}{11}$
- D. $\frac{4}{9}$
9.16. Chọn ngẫu nhiên 5 số trong tập $S = \{1; 2; \dots; 20\}$. Xác suất để cả 5 số được chọn không vượt quá 10 xấp xỉ là
- A. 0,016
- B. 0,013
- C. 0,014
- D. 0,015
---
*67*

- 9.17. Chọn ngẫu nhiên 5 học sinh trong một danh sách được đánh số thứ tự từ 1 đến 199.
- a) Xác suất để cả 5 học sinh được chọn có số thứ tự nhỏ hơn 100 xấp xỉ là
- A. 0,028.
- B. 0,029.
- C. 0,027.
- D. 0,026.
- b) Xác suất để cả 5 học sinh được chọn có số thứ tự lớn hơn 149 xấp xỉ là
- A. 0,00089.
- B. 0,00083.
- C. 0,00088.
- D. 0,00086.
- 9.18. Một túi 3 viên bi trắng và 5 viên bi đen. Chọn ngẫu nhiên 3 viên bi. Xác suất để trong 3 viên bi đó có cả bi trắng và bi đen là
- A. $\frac{13}{15}$.
- B. $\frac{9}{11}$.
- C. $\frac{43}{56}$.
- D. $\frac{45}{56}$.
- 9.19. Mũi tên của bánh xe trong trò chơi “Chiếc nón kì diệu” có thể lại ở một trong 7 vị trí. Người chơi được quay 3 lần. Xác suất để mũi tên lại ở ba vị trí khác nhau là
- A. $\frac{30}{49}$.
- B. $\frac{29}{50}$.
- C. $\frac{3}{5}$.
- D. $\frac{7}{11}$.
- 9.20. Gieo đồng thời hai con xúc xắc cân đối. Xác suất để số chấm xuất hiện trên hai con xúc xắc hơn kém nhau 2 là
- A. $\frac{5}{22}$.
- B. $\frac{1}{5}$.
- C. $\frac{2}{9}$.
- D. $\frac{7}{34}$.
- 9.21. Chọn ngẫu nhiên hai số từ tập hợp $S = \{1; 2; \dots; 19\}$ rồi nhân hai số đó với nhau. Xác suất để kết quả là một số lẻ là
- A. $\frac{9}{19}$.
- B. $\frac{10}{19}$.
- C. $\frac{4}{19}$.
- D. $\frac{5}{19}$.
- 9.22. Gieo ba con xúc xắc cân đối và đồng chất. Xác suất để số chấm xuất hiện trên mặt của ba con xúc xắc khác nhau là
- A. $\frac{5}{9}$.
- B. $\frac{4}{9}$.
- C. $\frac{7}{9}$.
- D. $\frac{2}{9}$.
- 9.23. Một khách done có 6 phòng đơn. Có 10 khách thuê phòng trong đó có 6 nam và 4 nữ. Người quản lí chọn ngẫu nhiên 6 người cho nhận phòng.
- a) Xác suất để cả 6 người là nam là
- A. $\frac{11}{210}$.
- B. $\frac{1}{105}$.
- C. $\frac{1}{210}$.
- D. $\frac{7}{210}$.
---
*68*

- b) Xác suất để có 4 nam và 2 nữ là
- A. $\frac{2}{7}$
- B. $\frac{3}{7}$
- C. $\frac{4}{7}$
- D. $\frac{5}{7}$
- c) Xác suất để có ít nhất 3 nữ là
- A. $\frac{17}{42}$
- B. $\frac{23}{42}$
- C. $\frac{25}{42}$
- D. $\frac{19}{42}$
## B – Tự luận

- 9.24. Gieo ba con xúc xắc cân đối. Tính xác suất để tổng số chấm xuất hiện trên ba con xúc xắc bằng 7.
- 9.25. Một cửa hàng bán ba loại kem: xoài, số cô la và sữa. Một học sinh chọn mua ba cốc kem một cách ngẫu nhiên. Tính xác suất để ba cốc kem chọn được thuộc hai loại.
- 9.26. Hai thầy trò đến dự một buổi hội thảo. Ban tổ chức xếp ngẫu nhiên 6 đại biểu trong đó có hai thầy trò ngồi trên một chiếc ghế dài. Tính xác suất để hai thầy trò ngồi cạnh nhau.
- 9.27. Có ba cặp� vợ chồng, trong đó có hai vợ chồng ông bà An đến dự một bữa ti economic. He được xếp ngẫu nhiên ngồi xung quanh một chiếc bàn tròn.
- a) Không gian mẫu có bao nhiêu phần tử.
Hai cách xếp chỗ ngồi quanh bàn tròn được coi là như nhau nếu đối với mỗi người A trong nhóm, trong hai cách xếp đó, người ngồi bên trái A và bên phải A không thay đổi.
- b) Tính xác suất để hai vợ chồng ông bà An ngồi cạnh nhau.
- 9.28. Một chiếc hộp 6 quả cầu trắng, 4 quả cầu đỏ và 2 quả cầu đen. Chọn ngẫu nhiên 6 quả cầu. Tính xác suất để chọn được 3 quả trắng, 2 quả đỏ và 1 quả đen.
---
*69*

BÀI TẬP ÔN TẬP CUỐI NĂM
- 1. Cho cácoorm nho de:
P: “Phương trình bậc hai $ax^2 + bx + c = 0$ có hai nghiệm phân biệt”;
Q: “Phương trình bậc hai $ax^2 + bx + c = 0$ có biệt thức $\Delta = b^2 - 4ac > 0$”.
a) Hãy phát biểu cácoorm nho de: $P \Rightarrow Q$, $Q \Rightarrow P$, $P \Leftrightarrow Q$, $\overline{P} \Rightarrow \overline{Q}$. Xét tính đúng sai của cácoorm nho de này.
b) Dùng các khái niệm “điều kiện cần” và “điều kiện đủ” để diễn tảoorm nho de $P \Rightarrow Q$.
c) Gọi $X$ là tập hợp các phương trình bậc hai $ax^2 + bx + c = 0$ có hai nghiệm phân biệt, $Y$ là tập hợp các phương trình bậc hai $ax^2 + bx + c = 0$ có hệ số $a$ và $c$ trái dấu. Nêu mối quan hệ giữa hai tập hợp $X$ và $Y$.
- 2. a) Biểu diễn hình học tập nghiệm $D$ của hệ bất phương trình bậc nhất hai ẩn sau:
$$
\begin{cases} x \ge 0 \\ y \ge 0 \\ 3x - 2y \ge -6 \\ 2x + y \le 10. \end{cases}
$$

b) Từ kết quả ở câu a), tìm giá trị lớn nhất và giá trị nhỏ nhất của biểu thức $F(x; y) = 2x + 3y$ trên miền $D$, biết rằng giá trị lớn nhất (tương ứng, nhỏ nhất) của $F$ đạt được tại một trong các định của miền đa giác $D$.
- 3. Cho tam thức bậc hai $f(x) = ax^2 + bx + c$ với đồ thị là parabol có định $I(1; 4)$ và đi qua điểm $A(2; 3)$.
a) Xác định các hệ số $a, b, c$ của tam thức bậc hai $f(x)$.
b) Vẽ parabol này.
c) Từ đồ thị đã vẽ ở câu b), hãy cho biết khoảng đồng biến, khoảng nghịch biến và tập giá trị của hàm số $y = f(x)$.
d) Lập bảng xét dấu để giải bất phương trình $\frac{f(x)}{x-2} \ge 0$.
---
*70*

- 4. Một quả bóng chày được đánh đi với vận tốc 35 m/s hợp với phương ngang một góc bằng $45^\circ$ ở độ cao 1 m so với mặt sân phẳng ở chỗ vụt bóng. Bỏ qua sức cản của không khí và lấy $g = 9,8 \text{ m/s}^2$.
- a) Biết rằng quỹ đạo chuyển động của quả bóng chày được cho bởi phương trình:
$$
y = \frac{-g}{2v_0^2 \cos^2 \alpha} x^2 + x \tan \alpha + h,
$$

trong đó $x$ là quăng đường (tính bằng mét) quả bóng bay được theo phương ngang, $h$ là độ cao của quả bóng lúc được đánh đi so với mặt đất, vận tốc ban đâu $v_0$ hợp với phương ngang một góc $\alpha$.
Viết phương trình chuyển động của quả bóng chày.
- b) Tính độ cao lớn nhất của quả bóng chày.
- c) Tính tầm xa của quả bóng chày, tức là khoảng cách từ mặt đất ở chỗ đánh bóng và nơi quả bóng chạm đất (kết quả làm tròn đến hàng đơn vị).
- d) Có một hàng rào cao 4 m cách chỗ đánh bóng 125 m theo hướng đánh bóng. Hỏi quả bóng chày được đánh đi như trên có bị bay qua hàng rào đó hay không?
- 5. Một công ty thời trang thấy rằng khi một loại áo phông được bán ở mức giá $x$ (nghìn đồng) một chiếc thì số lượng áo phông bán được $n$ cho bởi phương trình nhu cầu
$$
n = 21000 - 150x.
$$

- a) Tìm công thức biểu diễn doanh thu $R$ như là hàm của giá bán $x$. Tìm miền xác định của hàm số $R = R(x)$.
- b) Giá bán nào sẽ làm cho doanh thu đạt cực đại? Tính doanh thu cực đại đó và số áo phông bán được trong trường hợp đó.
- c) Với giá bán như thế nào thì công ty sẽ đạt được ít nhất 675 triệu đồng doanh thu?
- 6. Người ta ước tính rằng trong khoảng từ năm 2010 đến năm 2030, số lượng điện thoại di động bán được của một công ty có thể được xấp xỉ bởi một hàm số bậc hai. Năm 2010 công ty đó bán được khoảng 19 nghìn chiếc điện thoại di động và năm 2019 bán được khoảng 100 nghìn chiếc điện thoại di động. Giả sử $t$ là số năm tính từ năm 2010. Số điện thoại di động bán được năm 2010 được biểu diễn bởi điểm (0; 19) và số điện thoại di động bán được năm 2019 được biểu diễn bởi điểm (9; 100). Giả sử điểm (0;19) là định đồ thị của hàm số bậc hai này.
- a) Tìm hàm số bậc hai biểu diễn số điện thoại di động công ty đó bán được qua từng năm.
- b) Dựa trên mô hình này, hãy tính số điện thoại di động bán được năm 2024.
---
*71*

- c) Dựa trên mô hình này, hãy ước lượng xem khi nào thì số điện thoại di động bán được được vượt mức 300 nghìn chiếc.
- 7. Find các giá trị của tham số $m$ để hàm số $y = \sqrt{x^2 + 2mx - 2m + 3}$ có tập xác định là toàn bộ tập số thực $\mathbb{R}$.
- 8.a) $\sqrt{3x^2 - 4x + 1} = \sqrt{x^2 - x}$; b) $\sqrt{6x^2 - 11x - 3} = 2x - 1$.
a) $\sqrt{3x^2 - 4x + 1} = \sqrt{x^2 - x}$;

b) $\sqrt{6x^2 - 11x - 3} = 2x - 1$.

- 9. Đội văn nghệ của một trường trung học phổ thông gồm có 5 học sinh khối lớp 10, 5 học sinh khối lớp 11 và 5 học sinh khối lớp 12. Nhà trường cần chọn một đội gồm 10 học sinh để tham gia thi văn nghệ cấp huyện. Tính số cách lập đội văn nghệ sao cho có học sinh ở cả ba khối lớp và có nhiều nhất 2 học sinh khối lớp 10.
- 10. Viết khai triển nhi thức Newton của $(3x - 2)^n$, biết $n$ là số tự nhiên thoả mãn
$$
A_n^2 + 2C_n^1 = 30.
$$

- 11. Cho tam giác $ABC$ có $AB = 2$, $AC = 3$, $BC = 4$.
- a) Tính diện tích $S$ của tam giác.
- b) Tính bán kính đường tròn ngoại tiếp của tam giác.
- 12. Trong mặt phẳng toạ độ $Oxy$, cho hai điểm $A(3; 4)$, $B(8; 6)$. Kẻ đường phân giác trong $OD$ của tam giác $OAB$ ($D$ thuộc đoạn $AB$).
- a) Tính $OA$, $OB$.
- b) Chứng minh rằng $\overline{OD} = \frac{2}{3}\overline{OA} + \frac{1}{3}\overline{OB}$.
- c) Find toạ độ điểm $D$.
- 13. Trong mặt phẳng toạ độ $Oxy$, cho tam giác $ABC$ có $M, N, P$ lần lượt là trung điểm của các đoạn thẳng $BC, AC, AB$. Biết rằng $M(1; 2)$, $N(0; -1)$ và $P(-2; 3)$.
- a) Lập phương trình tham số của đường thẳng $BC$.
- b) Lập phương trình tổng quát của đường trung trực của đoạn thẳng $BC$.
- 14. Cho đường thẳng $\Delta: 3x + 4y - 25 = 0$. Gọi $(C)$ là đường tròn tâm $O$ và tiếp xúc với $\Delta$.
- a) Viết phương trình đường tròn $(C)$.
- b) Find toạ độ tiếp điểm $H$ của $\Delta$ và $(C)$.
---
*72*

- 15. Chuyển động của một vật thể trong khoảng thời gian 180 phút được thể hiện trong mặt phẳng toạ độ. Theo đó, tại thời điểm $t$ ($0 \le t \le 180$), vật thể có vị trí toạ độ ($4\cos t^\circ; 3\sin t^\circ$).
- a) Tìm vị trí ban đâu và vị trí kết thúc của vật thể.
- b) Tìm quỹ đạo chuyển động của vật thể.
- 16. Bảng sau đây cho biết lượng mưa trung bình hằng tháng tại Đà Nẵng và Hà Nội (mm).
<table><tr><td>Tháng</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>Đà Năng</td><td>39,5</td><td>13,2</td><td>14,1</td><td>28,0</td><td>60,2</td><td>62,5</td><td>58,6</td><td>119,6</td><td>291,2</td><td>253,5</td><td>304,0</td><td>145,1</td></tr><tr><td>Hà Nội</td><td>13,0</td><td>11,9</td><td>29,2</td><td>52,5</td><td>126,3</td><td>160,1</td><td>204,0</td><td>226,2</td><td>173,8</td><td>84,8</td><td>45,0</td><td>14,1</td></tr></table>
(Theo www.weatherspark.com)
- a) Đà Nẵng hay Hà Nội có lượng mưa trung bình cả năm cao hơn?
- b) Tính khoảng biến thiên, khoảng tức phân vị và độ lệch chuẩn của hai mẫu số liệu về lượng mưa trung bình các tháng tại Đà Nẵng và Hà Nội. Matching xét gì về sự phân tán của hai mẫu số liệu này?
- 17. Khi tham gia một trò chơi quay số trúng thưởng, mỗi người chơi chọn một số 4 chữ số (có tính cả số 0 ở đầu). Bạn An chọn số 0347. Người quản trò quay 4 tấm bìa cứng hình tròn I, II, III, IV, mỗi tấm bìa được chia thành 10 phần có diện tích bằng nhau và đánh số 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 được gắn vào trục quay có mũi tên ở tâm. Giả sử mũi tên của bìa cứng số I, II, III và IV tương ứng dùng ở các số a, b, c, d. Khi đó số abcd gọi là số trúng thưởng. Nếu số của người chơi trúng hoàn toàn với số trúng thưởng thì người chơi trúng giải nhất; trúng với 3 chữ số của số trúng thưởng (tính cả thứ tự) thì người chơi trúng giải nhì.
Tính xác suất bạn An trúng giải nhất, giải nhì.
- 18. Khi tham gia một trò chơi bốc thăm trúng thưởng, mỗi người chơi chọn một bộ 6 số đối một khác nhau từ 45 số: 1; 2; ...; 45, chẳng hạn bạn Bình chọn bộ số {4; 12; 20; 31; 32; 33}. Sau đó, người quản trò bốc thăm ngẫu nhiên 6 quả bóng (không hoàn lại) từ một thùng kín đứng 45 quả bóng như nhau ghi các số 1; 2; ...; 45. Bộ 6 số ghi trên 6 quả bóng đó, gọi là bộ số trúng thưởng. Nếu bộ số của người chơi trúng với 4 số của bộ số trúng thưởng thì người chơi trúng giải nhì. Tính xác suất bạn Bình trúng giải nhì khi chơi.
---
*73*

LỜI GIẢI – HƯỚNG DÃN – ĐÁP SỐ
CHƯƠNG VI – HÀM SỐ, ĐỒ THỊ VÀ ỨNG DỤNG
## BÀI 15. HÀM SỐ

- 6.1. Trong các trường hợp $a, b, d$ thì $y$ là một hàm số của $x$.
- 6.2. a) $D = \mathbb{R} \setminus \{2\}$; b) $D = \mathbb{R} \setminus \{1; 2\}$; c) $D = \left[\frac{3}{2}; +\infty\right)$; d) $D = (-\infty; 4)$.
- 6.3. a) Có. Tập xác định của hàm số là $D = \{-5; -3; -1; 0; 1; 2; 5; 8; 9\}$. Tập giá trị của hàm số là $\{-6; -8; -4; 1; 3; 2; 3; 12; 15\}$.
- b) Không. Vì tại $x = 6$ ta xác định được hai giá trị của $y$ là 20 và 24.
- 6.4. Trong Hình 6.6 và Hình 6.7, ta thấy rằng mỗi giá trị của $x$ cho hai giá trị của $y$ nên Hình 6.6 và Hình 6.7 không phải là đồ thị của hàm số.
Trong Hình 6.8, với mỗi giá trị của $x$ chỉ có duy nhất giá trị tương ứng của $y$ nên Hình 6.8 là đồ thị của hàm số. Tập xác định của hàm số là $D = [-6; 10]$. Tập giá trị của hàm số là $[0; 8]$.
- 6.5. a) Đường biểu diễn quăng đường chạy được của mỗi học sinh có là đồ thị hàm số.
- b) Từ đồ thị ta thấy, học sinh A về đích đâu tiên vì thời gian chạy là ít nhất.
Cả ba học sinh đều chạy hết quăng đường 100 m theo quy định.
- 6.6. a) (H.6.17) Đồ thị của hàm số $y = -\frac{1}{2}x + 5$:
Tập giá trị của hàm số là $\mathbb{R}$.
Hàm số nghịch biến trên $\mathbb{R}$.
---
*74*

> *Hình 6.17*

> *Hình 6.18*

b) (H.6.18) Đồ thị của hàm số $y = 3x^2$:
Tập giá trị của hàm số là $[0; +\infty)$. Hàm số nghịch biến trên khoảng $(-\infty; 0)$ và đồng biến trên khoảng $(0; +\infty)$.
c) (H.6.19) Đồ thị của hàm số
$$
y = \begin{cases} x^2 & \text{nếu } x \ge 0 \\ -x - 1 & \text{nếu } x < 0. \end{cases}
$$

Trong half khoảng $[0; +\infty)$, đồ thị của hàm số đã cho trùng với đồ thị của hàm số $y = x^2$.
Trong khoảng $(-\infty; 0)$, đồ thị của hàm số đã cho trùng với đồ thị của hàm số $y = -x - 1$.
> *Hình 6.19*

Tập giá trị của hàm số là $(-1; +\infty)$. Hàm số đồng biến trên khoảng $(0; +\infty)$ và nghịch biến trên khoảng $(-\infty; 0)$.
$$
6.7. \text{ a) } F = \frac{9}{5}C + 32.
$$

<table><tr><td>C (Celsius)</td><td>-10</td><td>0</td><td>10</td><td>20</td><td>30</td><td>40</td></tr><tr><td>F(Fahrenheit)</td><td>14</td><td>32</td><td>50</td><td>68</td><td>86</td><td>104</td></tr></table>
---
*75*

c) Đồ thị của hàm số $F = F(C) = \frac{9}{5}C + 32$ trên đoạn $[-10; 40]$ (H.6.20):
> *Hình 6.20*

$$
\text{6.8. a) } T = T(x) = \begin{cases} 750x & \text{nếu } 0 \le x \le 2 \\ 1500 + 500(x-2) & \text{nếu } x > 2. \end{cases}
$$

b) $T(2) = 1500$: khách sẽ phải trả 1,5 triệu đồng nếu thuê phòng khách puran 2 ngày;
$T(3) = 3000$: khách sẽ phải trả 3 triệu đồng nếu thuê phòng khách puran 5 ngày;
$T(7) = 4000$: khách sẽ phải trả 4 triệu đồng nếu thuê phòng khách puran 5 ngày.
6.9. a)
<table><tr><td>Lượng nước sử dụng (m³)</td><td>10</td><td>20</td><td>30</td><td>40</td></tr><tr><td>Số tiền (VND)</td><td>59 730</td><td>130 250</td><td>216 940</td><td>376 230</td></tr></table>
b) Công thức mô tả sự phụ thuộc của $y$ vào $x$ là:
$$
y = \begin{cases} 5973x & \text{với } x \le 10 \\ 59730 + 7052(x-10) & \text{với } 10 < x \le 20 \\ 130250 + 8669(x-20) & \text{với } 20 < x \le 30 \\ 216940 + 15929(x-30) & \text{với } x \ge 30 \end{cases}
$$

---
*76*

$$
\Leftrightarrow y = \begin{cases} 5\,973x & \text{với } x \le 10 \\ 7\,052x - 10\,790 & \text{với } 10 < x \le 20 \\ 8\,669x - 43\,130 & \text{với } 20 < x \le 30 \\ 15\,929x - 260\,930 & \text{với } x > 30 \end{cases}
$$

6.10. a) Phương trình chuyển động của xe máy là: $y = 40t$.
Phương trình chuyển động của ô tô là: $y = 20 + 80(t - 2) = 80t - 140$.
b) Hình 6.21
> *Hình 6.21*

c) Hai đồ thị cắt nhau tại điểm $(3,5; 140)$, suy ra ô tô đổi kịp xe máy khi $t = 3,5$, tức là đổi kịp lúc 9 giờ 30 phút tại vị trí cách địa điểm $A$ là 140 km.
d) Xét phương trình $40t = 80t - 140 \Leftrightarrow 40t = 140 \Leftrightarrow t = 3,5$. Khi $t = 3,5$ thì $y = 40 \cdot 3,5 = 140$.
Vậy ô tô đổi kịp xe máy lúc 9 giờ 30 phút tại vị trí cách địa điểm $A$ là 140 km.
---
*77*

## BÀI 16. HÀM SỐ BẬC HAI

6.11. a) Toạ độ định của đồ thị hàm số $y = f(x)$ là $l(3; 4)$, của $y = g(x)$ là $l(1; -4)$.
b) Hàm số $y = f(x)$ đồng biến trên khoảng $(-\infty; 0)$ và nghịch biến trên khoảng $(3; +\infty)$.
Hàm số $y = g(x)$ đồng biến trên khoảng $(1; +\infty)$ và nghịch biến trên khoảng $(-\infty; 1)$.
c) Giá trị lớn nhất của hàm số $y = f(x)$ là 4.
Giá trị nhỏ nhất của hàm số $y = g(x)$ là -4.
d) Hàm số $y = f(x)$ có tập xác định là $\mathbb{R}$, tập giá trị là $(-\infty; 4]$.
Hàm số $y = g(x)$ có tập xác định là $\mathbb{R}$, tập giá trị là $[-4; +\infty)$.
$$
6.12. \text{ a) } y = f(x) = -x^2 - x + 1 = -\left(x + \frac{1}{2}\right)^2 + \frac{5}{4}.
$$

$$
y = g(x) = x^2 - 8x + 8 = (x - 4)^2 - 8.
$$

b) Giá trị lớn nhất của hàm số $y = f(x) = -x^2 - x + 1$ là $\frac{5}{4}$.
Giá trị nhỏ nhất của hàm số $y = g(x) = x^2 - 8x + 8$ là -8.
c) * (H.6.22) Đồ thị hàm số
$$
y = f(x) = -x^2 - x + 1.
$$

Ta có $a = -1 < 0$ nên parabol quay bề lõm xuống dưới. Đỉnh $l\left(-\frac{1}{2}; \frac{5}{4}\right)$.
Trục đối xứng $x = -\frac{1}{2}$. Giao điểm với Oy là (0; 1).úp điểm đối xứng với điểm (0; 1) qua trục đối xứng $x = -\frac{1}{2}$ là $(-1; 1)$. Giao điểm với Ox là
$$
\left(\frac{-1-\sqrt{5}}{2}; 0\right) \text{ và } \left(\frac{-1+\sqrt{5}}{2}; 0\right).
$$

> *Hình 6.22*

---
*78*

* (H.6.23) Đồ thị hàm số $y = g(x) = x^2 - 8x + 8$.
Ta có $a = 1 > 0$ nên parabol quay bề lõm lên trên. Đỉnh $l(4; -8)$. Trục đối xứng $x = 4$. Giao điểm với Oy là $(0; 8)$. điểm đối xứng với điểm $(0; 8)$ qua trục đối xứng $x = 4$ là $(8; 8)$. Giao điểm với Ox là $(4 - 2\sqrt{2}; 0)$ và $(4 + 2\sqrt{2}; 0)$.
> *Hình 6.23*

6.13. a) Tập xác định $D = \mathbb{R}$. tập giá trị là $(-\infty; 1]$.
b) tập xác định $D = \mathbb{R}$. tập giá trị là $[-\frac{1}{4}; +\infty)$.
6.14. a) Parabol cần tìm là $y = 2x^2 + x + 2$.
b) Parabol cần tìm là $y = -\frac{1}{3}x^2 - x + 2$.
c) Parabol cần tìm là $y = x^2 - 4x + 2$.
6.15. Giả sử parabol có phương trình $y = a(x - h)^2 + k$.
Parabol có định là $l(-1; 2)$ nên ta có $h = -1, k = 2$.
---
*79*

Do đó $y = a(x + 1)^2 + 2$.
Vì parabol qua điểm $A(1; 6)$ nên $6 = a(1+1)^2 + 2$, do đó $a = 1$.
Vậy parabol cần tìm là $y = 1 \cdot (x + 1)^2 + 2 = x^2 + 2x + 3$.
6.16. Từ đồ thị của hàm số ta thấy:
+ Đồ thị quay bề lõm lên trên nên $a > 0$.
+ Đồ thị cắt trục tung tại điểm có tung độ dương nên $c > 0$.
+ Hoành độ định $x = -\frac{b}{2a}$ có giá trị dương nên $a$ và $b$ trái dấu. Vì $a > 0$ nên $b < 0$.
Mặt khác, vì đồ thị hàm số cắt trục hoành $Ox$ tại hai điểm phân biệt, tức là phương trình $ax^2 + bx + c = 0$ có hai nghiệm phân biệt nên $\Delta = b^2 - 4ac > 0$.
Vậy $a > 0, b < 0, c > 0$ và $\Delta = b^2 - 4ac > 0$.
6.17. a) Chiều dài của mảnh vường là: $100 - x$ (m).
Do đó, ta có công thức diện tích $S(x) = (100 - x)x = -x^2 + 100x$ (m$^2$).
b) Mành vường hình chữ nhật có diện tích lớn nhất khi hàm số $S(x) = -x^2 + 100x$ đạt giá trị lớn nhất. Vì $a = -1 < 0$ nên hàm số bậc hai này đạt giá trị lớn nhất tại $x = -\frac{b}{2a} = 50$.
Vậy mảnh vường có diện tích lớn nhất khi nó có kích thước là $50 \text{ m} \times 50 \text{ m}$ (tức là khi nó trở thành hình vuông).
6.18. a) Quả bóng đạt độ cao lớn nhất khi $h(t)$ đạt giá trị lớn nhất, tức là khi $t = 1,5$ (giây).
Vậy sau khi ném 1,5 giây thì quả bóng đạt độ cao lớn nhất.
b) Ta có $h(1,5) = -4,9 \cdot (1,5)^2 + 14,7 \cdot 1,5 = 11,025$.
Độ cao lớn nhất của quả bóng là 11,025 m.
c) Quả bóng chậm đất tức là $h(t) = 0 \Leftrightarrow -4,9t^2 + 14,7t = 0 \Leftrightarrow t = 0$ (loại) hoặc $t = 3$.
Vậy sau khi ném 3 giây thì quả bóng chậm đất.
---
*80*

6.19. a) Theo giả thiết điểm ném ở độ cao 1,5 m so với mặt đất nên $n = 1,5$.
Hòn đá đạt độ cao lớn nhất khi $t = -\frac{m}{2 \cdot (-4,9)} = \frac{m}{9,8}$.
Theo đề ra ta có $\frac{m}{9,8} = 1,2 \Leftrightarrow m = 11,76$.
Vậy phương trình chuyển động của hòn đá là: $y = -4,9t^2 + 11,76t + 1,5$.
b) Khi $t = 2$ ta có $y = -4,9 \cdot 2^2 + 11,76 \cdot 2 + 1,5 = 5,42$.
Vậy sau 2 giây, hòn đá có độ cao là 5,42 m.
c) Hòn đá rơi xuống mặt đất tức là $y = 0$. Xét phương trình
$$
-4,9t^2 + 11,76t + 1,5 = 0 \Leftrightarrow t \approx 2,52 \text{ hoặc } t \approx -0,12 \text{ (loại).}
$$

Vậy sau khoảng 2,52 giây kể từ khi ném thì hòn đá rơi xuống mặt đất.
6.20. a) Khi giá vé là $x$ (nghìn đồng) thì số tiền giảm giá mỗi vé so với mức giá cũ là $40 - x$ (nghìn đồng).
Số người tăng lên sau khi giảm giá vé là: $\frac{100(40 - x)}{10} = 10(40 - x)$.
Số người đến rạp chiếu phim mỗi ngày sau khi giảm giá là:
$$
300 + 10(40 - x) = 700 - 10x.
$$

Công thức của hàm số $R(x)$ mô tả doanh thu từ tiền bán vé mỗi ngày khi giá vé là $x$ (nghìn đồng) là:
$$
R(x) = x(700 - 10x) = -10x^2 + 700x \text{ (nghìn đồng).}
$$

b) Hàm số $R(x) = -10x^2 + 700x$ đạt giá trị lớn nhất tại $x = 35$. Khi đó
$$
R(35) = 12\,250.
$$

Vậy doanh thu lớn nhất mà rạp chiếu có thể thu được mỗi ngày là 12 250 000 đồng khi giá bán mỗi vé là 35 000 đồng.
---
*81*

BÀI 17.
DẤU CỦA TAM THỨC BẬC HAI
- 6.21. a) $f(x)$ có hệ số $a = -1 < 0$ và có hai nghiệm $x_1 = -1, x_2 = 7$ nên $f(x) < 0$ với mọi $x \in (-\infty; -1) \cup (7; +\infty)$ và $f(x) > 0$ với mọi $x \in (-1; 7)$.
- b) $g(x)$ có hệ số $a = 3 > 0$ và biệt thức thu forces $\Delta' = -5 < 0$ nên $g(x) > 0$ với mọi $x \in \mathbb{R}$.
- c) $h(x)$ có hệ số $a = -16 < 0$ và có biệt thức thu forces $\Delta' = 0$ nên $h(x) < 0$ với mọi $x \in \mathbb{R} \setminus \{\frac{3}{4}\}$ và $h(\frac{3}{4}) = 0$ (hay $h(x) = -(4x-3)^2 \le 0, \forall x \in \mathbb{R}$).
- d) $k(x)$ có hệ số $a = 2 > 0$ và có hai nghiệm $x_1 = \frac{3-\sqrt{7}}{2}, x_2 = \frac{3+\sqrt{7}}{2}$. Suy ra $k(x) > 0$ với mọi $x \in (-\infty; \frac{3-\sqrt{7}}{2}) \cup (\frac{3+\sqrt{7}}{2}; +\infty)$ và $k(x) < 0$ với mọi $x \in (\frac{3-\sqrt{7}}{2}; \frac{3+\sqrt{7}}{2})$.
- 6.22. a) Tam thức $3x^2 - 36x + 108$ có hệ số $a = 3 > 0$ và $\Delta' = 0$ nên $3x^2 - 36x + 108 > 0$ với mọi $x \ne 6$ và bằng 0 tại $x = 6$. Suy ra tập nghiệm của bất phương trình là $\mathbb{R} \setminus \{6\}$.
- b) Tam thức $-x^2 + 2x - 2$ có hệ số $a = -1 < 0$ và biệt thức thu forces $\Delta' = -1 < 0$ nên $-x^2 + 2x - 2 < 0$ với mọi $x$. Suy ra bất phương trình vô nghiệm.
- c) Đây là bất phương trình trùng phương nên nếu đặt $t = x^2 \ge 0$ thì ta được $t^2 - 3t + 2 \le 0$. Từ đó $1 \le t \le 2$ hay $1 \le x^2 \le 2$.
Giải bất phương trình $1 \le x^2$ ta được $x \le -1$ hoặc $x \ge 1$.
Giải bất phương trình $x^2 \le 2$ ta được $-\sqrt{2} \le x \le \sqrt{2}$.
Kết hợp nghiệm ta được tập nghiệm của bất phương trình là $[-\sqrt{2}; -1] \cup [1; \sqrt{2}]$.
- d) Dễ thấy $x^2 - x + 1 > 0$ với mọi $x$ (vì $a = 1 > 0$ và biệt thức $\Delta$ âm); $2x^2 + x + 2 > 0$ với mọi $x$ (vì $a = 2 > 0$ và biệt thức $\Delta$ âm). Do đó ta có thể nhân chéo để được bất phương trình $2x^2 + x + 2 \le x^2 - x + 1$ hay $x^2 + 2x + 1 \le 0$. Tam thức $x^2 + 2x + 1$ có hệ số $a = 1 > 0$ và biệt thức $\Delta = 0$ nên $x^2 + 2x + 1 > 0$ với mọi $x \ne -1$ và bằng 0 tại $x = -1$. Suy ra tập nghiệm của bất phương trình đã cho là $\{-1\}$.
---
*82*

6.23. Phương trình đã cho có biệt thức thu gọn $\Delta' = -3m^2 - m + 1$.
a) Phương trình đã cho có hai nghiệm phân biệt khi và chỉ khi $\Delta' > 0$ tức là
$$
\frac{-1-\sqrt{13}}{6} < m < \frac{-1+\sqrt{13}}{6}.
$$

b) Phương trình đã cho có hai nghiệm trái dấu khi và chỉ khi
$$
ac = 4m^2 - m < 0 \text{ hay } 0 < m < \frac{1}{4}.
$$

6.24. a) Ta có $a = -1 < 0$ nên $-x^2 + (m+1)x - 2m + 1 \le 0, \forall x \in \mathbb{R}$ khi và chỉ khi
$$
\Delta = (m+1)^2 - 4(2m-1) \le 0 \text{ hay } m^2 - 6m + 5 \le 0.
$$

Từ đó ta được $m \in [1; 5]$.
b) Ta có $a = 1 > 0$ nên $x^2 - (2m+1)x + m + 2 > 0, \forall x \in \mathbb{R}$ khi và chỉ khi
$$
\Delta = (2m+1)^2 - 4(m+2) < 0 \text{ hay } 4m^2 - 7 < 0.
$$

$$
\text{Từ đó ta được } m \in \left( -\frac{\sqrt{7}}{2}, \frac{\sqrt{7}}{2} \right).
$$

6.25. a) Doanh thu từ việc bán bình bằng 0 tức là
$$
R(x) = -560x^2 + 50000x = 0 \text{ hay } x = 0 \text{ hoặc } x \approx 89.
$$

Vậy theo mô hình đã cho, với đơn giá 89 nghìn đồng thì công ty sẽ không có doanh thu (đơn giá cao quá dẫn đến không có ai mua hàng).
b) Doanh thu vượt mức 1 tỉ đồng tức là $R(x) = -560x^2 + 50000x > 1000000$, hay $56x^2 - 5000x + 100000 < 0$. $30,25 < x < 59,04$.
Vậy đơn giá của bình từ khoảng 31 nghìn đồng đến 59 nghìn đồng thì doanh thu từ việc bán bình vượt mức 1 tỉ đồng.
6.26. a) Phương trình chuyển động của viên đạn là
$$
y = \left( \frac{-9,8}{2 \cdot 500^2 \cdot \cos^2 45^\circ} \right) x^2 + (\tan 45^\circ)x \text{ hay } y = \frac{-9,8}{250000} x^2 + x.
$$

b) Để viên đạn bay qua một ngọn núi cao 4 000 mét thì
$$
y = \frac{-9,8}{250000} x^2 + x > 4000. \text{Thu gọn ta được bất phương trình bậc hai}
$$

---
*83*

$9,8x^2 - 250\,000x + 1\,000\,000\,000 < 0$. bất phương trình này ta được $4\,967,17 < x < 20\,543,03$.
Vậy khẩu pháo phải đặt cách chân núi trong khoảng từ $4\,967\,\text{m}$ đến $20\,543\,\text{m}$ (tất nhiên là phải tính đến tầm bắn của khẩu pháo nữa) thì viên đạn sẽ bay qua đỉnh núi.
6.27. Biệt thức của tam thức bậc hai $f(x) = b^2x^2 - (b^2 + c^2 - a^2)x + c^2$ bằng
$$
\begin{aligned} \Delta &= (b^2 + c^2 - a^2)^2 - 4b^2c^2 = (b^2 + c^2 - a^2 - 2bc)(b^2 + c^2 - a^2 + 2bc) \\ &= ((b-c)^2 - a^2)((b+c)^2 - a^2). \end{aligned}
$$

Từ đó $\Delta = (a+b+c)(a+b-c)(b-c-a)(b+c-a)$. Vì $a, b, c$ là ba cạnh của tam giác nên tổng hai cạnh luôn lớn hơn cạnh thứ ba, suy ra $a+b-c>0, b+c-a>0$ và $b-c-a<0$, do đó $\Delta<0$. Theo định lí dấu tam thức bậc hai ta có $f(x) = b^2x^2 - (b^2 + c^2 - a^2)x + c^2 > 0$ với mọi $x$.
## BÀI 18.

## PHƯƠNG TRÌNH QUY VỀ PHƯƠNG TRÌNH BẬC HAI

6.28. a) Tập nghiệm $S = \{3; 35\}$.
b) Tập nghiệm $S = \{1\}$.
c) Phương trình đã cho vô nghiệm.
6.29. a) Tập nghiệm $S = \{-4; 5\}$.
b) Tập nghiệm $S = \{10\}$.
c) Phương trình đã cho vô nghiệm.
6.30. a) Tập nghiệm $S = \{6\}$.
b) Viết lại phương trình đã cho dưới dạng
$$
(x-3)\left[\sqrt{x^2+4}-(x+3)\right] = 0 \Leftrightarrow \begin{cases} x=3 \\ \sqrt{x^2+4} = x+3 \end{cases}
$$

Giải phương trình $\sqrt{x^2+4} = x+3$ ta được $x = -\frac{5}{6}$.
Vậy phương trình đã cho có hai nghiệm $x = 3$ và $x = -\frac{5}{6}$.
---
*84*

- 6.31. Bình phương hai vế phương trình đã cho và thu gọn ta được $x^2 + (1-m)x + 2 - m = 0$. (*)
Do $2x^2 + x + 1 > 0$ với mọi $x \in \mathbb{R}$ (vì $a = 2 > 0$ và $\Delta = -7 < 0$) nên nếu $x_0$ là một nghiệm của phương trình (*) thì khi thử lại ta được $2x_0^2 + x_0 + 1 > 0$, tức là $x_0$ thoả mãn phương trình đã cho. vậy phương trình đã cho có nghiệm khi và chỉ khi phương trình (*) có nghiệm. Điều này tương đương với
$$
\begin{aligned} \Delta = (1-m)^2 - 4(2-m) \ge 0 &\Leftrightarrow m^2 + 2m - 7 \ge 0 \\ &\Leftrightarrow m \ge -1 + 2\sqrt{2} \text{ hoặc } m \le -1 - 2\sqrt{2}. \end{aligned}
$$

- 6.32. Gọi đường kính của half hình tròn là $x$ (cm) ($x > 0$). độ dài cạnh bên của hình chữ nhật là $\sqrt{66^2 - x^2}$. Diện tích half hình tròn là $\frac{3,14x^2}{8}$. Diện tích hình chữ nhật là $x\sqrt{66^2 - x^2}$. Theo giả thiết ta có:
$$
\begin{aligned} \frac{3,14x^2}{8} &= 0,3x\sqrt{66^2 - x^2} \Leftrightarrow 157x = 120\sqrt{66^2 - x^2} \\ &\Leftrightarrow x^2 = \frac{62726400}{39049} \Leftrightarrow x \approx \pm 40,08. \end{aligned}
$$

Vậy kích thước của hình chữ nhật khoảng $40,08 \text{ cm} \times 52,44 \text{ cm}$.
## ÔN TẬP CUỐI CHƯƠNG

## A - Trắc nghiệm

- 6.33. D
- 6.34. B
- 6.35. C
- 6.36. B
- 6.37. A
- 6.38. A
- 6.39. D
- 6.40. B
- 6.41. D
- 6.42. A
- 6.43. D
- 6.44. A
- 6.45. A
- 6.46. B
- 6.47. A
- 6.48. B
- 6.49. C
- 6.50. D
- 6.51. A
- 6.52. C
- 6.53. B
## B - Tự luận

- 6.54. a) Hàm số xác định khi $-x^2 + 3x - 2 \ge 0$, tức là $1 \le x \le 2$. vậy tập xác định của hàm số là đoạn $[1; 2]$.
b) Điều kiện xác định: $x^2 - 1 > 0$, tức là $x < -1$ hoặc $x > 1$. vậy tập xác định của hàm số là $(-\infty; -1) \cup (1; +\infty)$.
---
*85*

6.55. a) Tập xác định của hàm số là đoạn $D = [-2; 3]$.
b) Đồ thị hàm số cho bởi hình dưới đây
> *Hình 6.24*

c) Hàm số đồng biến trên khoảng $(-2; 1)$ và nghịch biến trên khoảng $(1; 3)$.
d) Tập giá trị của hàm số là $[-1; 2) \cup [3; 4]$.
6.56. a) Ta có
$$
y = |x - 1| + |x + 1| = \begin{cases} -2x & \text{khi } x < -1 \\ 2 & \text{khi } -1 \le x < 1 \\ 2x & \text{khi } x \ge 1. \end{cases}
$$

Tập xác định của hàm số này là $\mathbb{R}$ còn tập giá trị của nó là $[2; +\infty)$. Hàm số này nghịch biến trên khoảng $(-\infty; -1)$, đồng biến trên khoảng $(1; +\infty)$ và là hàm hằng trên $(-1; 1)$. Đồ thị của hàm số được vẽ trong Hình 6.25.
> *Hình 6.25*

---
*86*

b) Tập xác định và tập giá trị của hàm số này đều là $\mathbb{R}$. Hàm số này đồng biến trên khoảng $(-\infty; -1)$ và $(0; +\infty)$ còn nghịch biến trên khoảng $(-1; 0)$. Đồ thị của hàm số được vẽ trong Hình 6.26.
> *Hình 6.26*

- 6.57. a) Parabol có bề lõm quay xuống nên $a < 0$. Parabol cắt trục Oy tại điểm $(0; c)$ nằm phía trên trục Ox nên $c > 0$. Trục đối xứng $x = -\frac{b}{2a} < 0$ kết hợp với $a < 0$ suy ra $b < 0$. Vậy $a < 0, b < 0, c > 0$.
- b) Parabol có bề lõm quay lên nên $a > 0$. Parabol cắt trục tại điểm $(0; c)$ nằm phía trên trục Ox nên $c > 0$. Trục đối xứng $x = -\frac{b}{2a} > 0$ kết hợp với $a > 0$ suy ra $b < 0$. Vậy $a > 0, b < 0, c > 0$.
- c) Parabol có bề lõm quay lên nên $a > 0$. Parabol đi qua gốc toạ độ $O(0; 0)$ nên $c = 0$. Trục đối xứng $x = -\frac{b}{2a} < 0$ kết hợp với $a > 0$ suy ra $b > 0$. Vậy $a > 0, b > 0, c = 0$.
- d) Parabol có bề lõm quay xuống nên $a < 0$. Parabol cắt trục Oy tại điểm $(0; c)$ nằm phía dưới trục Ox nên $c < 0$. Trục đối xứng $x = -\frac{b}{2a} > 0$ kết hợp với $a < 0$ suy ra $b > 0$. Vậy $a < 0, b > 0, c < 0$.
- 6.58. a) Đồ thị hàm số $y = -x + 3$ và $y = -x^2 - 4x + 1$ được vẽ trong Hình 6.27 dưới đây. Hai đồ thị này cắt nhau tại hai điểm $A(-2; 5)$ và $B(-1; 4)$.
---
*87*

> *Hình 6.27*

b) Đồ thị hàm số $y = 2x - 5$ và $y = x^2 - 4x - 1$ được vẽ trong Hình 6.28. Hai đồ thị này cắt nhau tại hai điểm $M$ và $N$.
> *Hình 6.28*

Xét phương trình hoành độ giao điểm của hai đồ thị:
$$
x^2 - 4x - 1 = 2x - 5 \Leftrightarrow x^2 - 6x + 4 = 0 \Leftrightarrow x = 3 \pm \sqrt{5}.
$$

Với $x = 3 - \sqrt{5}$ ta được $y = 2(3 - \sqrt{5}) - 5 = 1 - 2\sqrt{5}$. Vì $M(3 - \sqrt{5}; 1 - 2\sqrt{5})$.
Với $x = 3 + \sqrt{5}$ ta được $y = 2(3 + \sqrt{5}) - 5 = 1 + 2\sqrt{5}$. Vì $N(3 + \sqrt{5}; 1 + 2\sqrt{5})$.
---
*88*

- 6.59. a) Đồ thị hàm số $y = x^2 - 3x + 2$ được vẽ trong Hình 6.29 dưới đây. Việc giải bất phương trình $x^2 - 3x + 2 \ge 0$ ứng với việc tìm các khoảng mà phần đồ thị tương ứng của nó nằm phía trên trục hoành. Từ Hình 6.29 ta thấy khi $x \le 1$ và $x \ge 2$ thì đồ thị hàm số $y = x^2 - 3x + 2$ nằm phía trên trục hoành. vậy tập nghiệm của bất phương trình là $(-\infty; 1] \cup [2; +\infty)$.
> *Hình 6.29*

- b) Đồ thị hàm số $y = x^2 - x - 6$ được vẽ trong Hình 6.30. Việc giải bất phương trình $x^2 - x - 6 < 0$ ứng với việc tìm các khoảng mà phần đồ thị tương ứng của nó nằm phía dưới trục hoành. Từ Hình 6.30 ta thấy khi $-2 < x < 3$ thì đồ thị hàm số $y = x^2 - x - 6$ nằm phía dưới trục hoành.
Vậy tập nghiệm của bất phương trình là $(-2; 3)$.
> *Hình 6.30*

- 6.60. a) Hàm số $y = \frac{1}{\sqrt{mx^2 - 2mx + 5}}$ có tập xác định là $\mathbb{R}$ nếu và chỉ nếu $mx^2 - 2mx + 5 > 0$ với mọi $x \in \mathbb{R}$.
- Khi $m = 0$ thì hàm số cho bởi công thức $y = \frac{1}{\sqrt{5}}$, lúc này hàm số có tập xác định là $\mathbb{R}$.
---
*89*

c) Độ cao lớn nhất $y_{\max} = \frac{v_0^2 \sin^2 \alpha}{2g} \le \frac{v_0^2}{2g}$, dấu “=” xảy ra khi $\sin^2 \alpha = 1$ hay $\alpha = 90^\circ$. Như vậy góc ném $\alpha = 90^\circ$ thì độ cao lớn nhất của vật sẽ đạt giá trị lớn nhất.
d) Phương trình quỹ đạo của quả bóng là
$$
y = \left( \frac{-9,8}{2 \cdot 20^2 \cdot \cos^2 45^\circ} \right) x^2 + (\tan 45^\circ)x = -\frac{9,8}{400}x^2 + x.
$$

Quả bóng ở độ cao trên 5 m nghĩa là
$$
y = -\frac{9,8}{400}x^2 + x > 5 \Leftrightarrow 9,8x^2 - 400x + 2000 < 0 \Rightarrow 5,83 < x < 34,98.
$$

Vậy khi quả bóng ở độ cao trên 5 m thì khoảng cách theo phương ngang từ vị trí của quả bóng đến vị trí đá bóng nằm trong khoảng (5,83; 34,98) mét.
6.63. a) Công thức biểu thị doanh thu $R$ là
$$
R(x) = nx = (1200\,000 - 1200x)x = -1200x^2 + 1200\,000x.
$$

Điều kiện để hàm số $R = R(x)$ xác định là $x \ge 0$ và $n = 1200\,000 - 1200x \ge 0$, tức là $0 \le x \le 1000$. Tập xác định của hàm số $R = R(x)$ là đoạn $[0; 1000]$.
b) Hàm số $R = R(x)$ đạt giá trị lớn nhất tại $x = -\frac{b}{2a} = 500$ và giá trị lớn nhất của doanh thu bằng $R(500) = 300\,000\,000$. Như vậy với đơn giá 500 nghìn đồng một chiếc thì công ty đạt doanh thu cao nhất là 300 tỉ đồng và khi đó số máy tính bán được là $n = 600\,000$ chiếc.
c) Doanh thu đạt trên 200 tỉ đồng nghĩa là
$$
\begin{aligned} R(x) &= -1200x^2 + 1200\,000x > 200\,000\,000 \\ &\Leftrightarrow 1200x^2 - 1200\,000x + 200\,000\,000 < 0. \end{aligned}
$$

Giải bất phương trình ta được nghiệm gần đúng $211,32 < x < 788,68$. Như vậy với đơn giá từ 212 nghìn đồng đến 788 nghìn đồng thì doanh thu của công ty đạt trên 200 tỉ đồng.
---
*91*

CHƯƠNG VII – PHƯƠNG PHÁP TOẠ ĐỘ TRONG MẠT PHỂNG
## BÀI 19. PHƯƠNG TRÌNH ĐƯỜNG THỂNG

- 7.1. a) Phương trình tổng quát của đường thẳng $d$:
$$
1(x - 0) - 3(y - 2) = 0 \Leftrightarrow x - 3y + 6 = 0.
$$

- b) Phương trình tham số của đường thẳng $\Delta$ là $\begin{cases} x = t \\ y = 2 + 3t. \end{cases}$
- 7.2. Đường thẳng cần tìm là đường thẳng đi qua $A$ và nhận vecto $\overline{BC}$ là một vecto pháp tuyến. Ta có $\overline{BC} = (-2; 4)$ và $A(1; 2)$. Vì vậy phương trình tổng quát của đường thẳng cần tìm là $-2(x - 1) + 4(y - 2) = 0$ hay $x - 2y + 3 = 0$.
- 7.3. Đường thẳng $AB$ nhận vecto $\overline{AB} = (1; 1)$ là một vecto chỉ phương. Phương trình tham số của đường thẳng $AB$ đi qua điểm $A(1; 2)$ và có vecto chỉ phương $\overline{AB} = (1; 1)$ là $\begin{cases} x = 1 + t \\ y = 2 + t. \end{cases}$
- 7.4. Đường thẳng $\Delta$ có một vecto pháp tuyến là $\vec{n} = (2; -1)$ nên các vecto pháp tuyến của $\Delta$ có dạng là $\vec{n}' = (2t; -t)$. Theo giả thiết, ta có $|\vec{n}'| = \sqrt{(2t)^2 + (-t)^2} = 2\sqrt{5}$, suy ra $t_1 = 2, t_2 = -2$. Vì vậy các vecto thoả mãn yêu cầu đề bài là $\vec{n}'_1(4; -2), \vec{n}'_2(-4; 2)$.
Lưu ý. Một đường thẳng có vô số vecto pháp tuyến và các vecto đó cùng phương. Cụ thể, nếu $\vec{n}$ là một vecto pháp tuyến của đường thẳng $d$ thì $t \cdot \vec{n}$ cũng là vecto pháp tuyến của $d$ với mọi số thực $t$ khác 0. Sai lầm của nhiều em là nghĩ rằng đường thẳng chỉ có một vecto pháp tuyến.
- 7.5. Biến đổi tương đương phương trình ta có: $y = -2x + 3 \Leftrightarrow 2x + y - 3 = 0$ nên phương trình tổng quát của đường thẳng $d$ là $2x + y - 3 = 0$.
Đường thẳng $d$ có một vecto pháp tuyến là $\vec{n}(2; 1)$ nên $d$ nhận $\vec{u}(1; -2)$ là một vecto chỉ phương. Thay $x = 0$ vào phương trình tổng quát của đường thẳng $d$
---
*92*

- ta được $y=3$. Do đó $d$ đi qua điểm $M(0;3)$. vậy phương trình tham số của đường thẳng $d$ là: $$ \begin{cases} x = t \\ y = 3 - 2t. \end{cases} $$
- 7.6. Do điểm $N$ nằm trên đường thẳng $\Delta$ nên $N(2-t;2t)$, với $t$ là tham số. Khi đó ta có $\overline{MN}(-t;2t-1)$. Từ giả thiết ta suy ra $MN = \sqrt{(-t)^2 + (2t-1)^2} = \sqrt{2}$. phương trình trên ta được $t_1 = 1; t_2 = -\frac{1}{5}$.
Vậy các điểm cần tìm là $N_1(1;2); N_2(\frac{11}{5};-\frac{2}{5})$.
- 7.7. Gọi $d$ là đường trung bình ứng với cạnh $BC$, khi đó $d$ đi qua trung điểm $M(1;1)$ của cạnh $AB$ và song song với $BC$. Suy ra $d$ nhận $\overline{BC}(-6;-2)$ là một vecto chỉ phương. vậy phương trình tham số của $d$ là: $$ \begin{cases} x = 1-6t \\ y = 1-2t. \end{cases} $$
- 7.8. a) Do $ABCD$ là hình vuông nên $BC$ vuông góc với $AB$. Do đó, đường thẳng $BC$ đi qua điểm $B(1;2)$ và nhận vecto $\overline{AB}(2;2)$ là một vecto pháp tuyến. Phương trình của $BC$ là: $x + y - 3 = 0$.
- b) Ta có $C$ thuộc đường thẳng $BC$ nên toạ độ điểm $C$ có dạng $C(t;3-t), t > 0$. Do $ABCD$ là hình vuông nên $BC = AB$. Do đó, ta có phương trình $\sqrt{(t-1)^2 + (1-t)^2} = \sqrt{2^2 + 2^2}$. phương trình trên ta được $t_1 = -1; t_2 = 3$. Kết hợp điều kiện ta có $C(3;0)$.
- 7.9. Gắn hệ trục toạ độ $Oxy$ như hình vẽ. Khi đó để tận dụng tối đa chiều cao có thể khi kê tử lạnh thì bố mẹ bạn Nam sẽ kê tử sát vào trục $Oy$. Do đó để kê được một chiếc tử lạnh 2 carnh với bề ngang 90 cm thì chiều cao của tử phải nhỏ hơn tung độ của điểm $E$ thuộc đường thẳng $BC$ với hoành độ điểm $E$ bằng 90.
Ta có:
$$
\begin{aligned} B(150;150), C(0;250) \\ \Rightarrow \overline{BC} = (-150;100) \Rightarrow \overline{n_{BC}} = (100;150). \end{aligned}
$$

---
*93*

Phương trình đường thẳng $BC$ là:
$$
100(x - 0) + 150(y - 250) = 0 \Leftrightarrow 2x + 3y - 750 = 0.
$$

Điểm $E$ thuộc $BC$ có hoành độ bằng 90 nên tung độ của $E$ tính theo công thức $2 \cdot 90 + 3y_E - 750 = 0 \Rightarrow y_E = 190$.
Do $183 \text{ cm} < 190 \text{ cm}$ nên bố mẹ bạn Nam có thể kê chiếc tử lạnh có bề ngang là $90 \text{ cm}$ và chiều cao $183 \text{ cm}$.
## BÀI 20. VỊ TRÍ TƯƠNG ĐỐI GIỮA HAI ĐƯỜNG THỂNG. GÓC VÀ KHOẢNG CÁCH

- 7.10. a) Từ giả thiết ta có $\frac{1}{2} = \frac{1}{2} = \frac{-2}{-4}$ nên hai đường thẳng này nhau.
b) Từ giả thiết ta có $\vec{u}_a = (2;0)$, $\vec{u}_b = (3;1)$. Khi đó hai vecto chỉ phương của hai đường thẳng không cùng phương với nhau nên hai đường thẳng cắt nhau.
c) Từ giả thiết ta có $\vec{n}_{d_1} = (1;-2)$, $\vec{u}_{d_2} = (-2;-1)$. Khi đó vecto pháp tuyến của đường thẳng $d_2$ là $\vec{n}_{d_2} = (1;-2) = \vec{n}_{d_1}$, mà điểm $M(1;2)$ thuộc $d_2$ nhưng không thuộc $d_1$ nên hai đường thẳng song song với nhau.
- 7.11. a) Gọi $\varphi$ là góc giữa hai đường thẳng $d$ và $k$. Từ giả thiết ta có $\vec{n}_d = (0;1)$, $\vec{n}_k = (1;-1)$. Do đó, theo công thức tính góc của hai đường thẳng thì
$$
\cos \varphi = |\cos(\vec{n}_d, \vec{n}_k)| = \frac{|\vec{n}_d \cdot \vec{n}_k|}{|\vec{n}_d| \cdot |\vec{n}_k|} = \frac{|0 \cdot 1 + 1 \cdot (-1)|}{1 \cdot \sqrt{2}} = \frac{1}{\sqrt{2}} \Rightarrow \varphi = 45^{\circ}.
$$

Vậy góc giữa hai đường thẳng là $\varphi = 45^{\circ}$.
b) Gọi $\alpha$ là góc giữa hai đường thẳng $a$ và $b$. Từ giả thiết ta có $\vec{u}_a = (1;2)$, $\vec{n}_b = (3;1)$ nên $\vec{u}_b = (1;-3)$. Do đó, theo công thức tính góc của hai đường thẳng thì
$$
\cos \alpha = |\cos(\vec{u}_a, \vec{u}_b)| = \frac{|\vec{u}_a \cdot \vec{u}_b|}{|\vec{u}_a| \cdot |\vec{u}_b|} = \frac{|1 \cdot 1 + 2 \cdot (-3)|}{\sqrt{5} \cdot \sqrt{10}} = \frac{\sqrt{2}}{2} \Rightarrow \alpha = 45^{\circ}.
$$

Vậy góc giữa hai đường thẳng $a$ và $b$ là $\alpha = 45^{\circ}$.
---
*94*

c) Gọi $\beta$ là góc giữa hai đường thẳng $m$ và $n$. Từ giả thiết ta có $\vec{u}_m = (1;\sqrt{3})$, $\vec{u}_n = (-1;\sqrt{3})$. Do đó theo công thức tính góc giữa hai đường thẳng thì
$$
\cos\beta = |\cos(\vec{u}_m, \vec{u}_n)| = \frac{|\vec{u}_m \cdot \vec{u}_n|}{|\vec{u}_m| \cdot |\vec{u}_n|} = \frac{|1 \cdot (-1) + \sqrt{3} \cdot \sqrt{3}|}{2 \cdot 2} = \frac{1}{2} \Rightarrow \beta = 60^{\circ}.
$$

Vậy góc giữa hai đường thẳng $m$ và $n$ là $\beta = 60^{\circ}$.
- 7.12. a) Do $\frac{2}{2} \neq \frac{1}{5}$ nên hai đường thẳng này cắt nhau. Gọi $l$ là toạ độ giao điểm của hai đường thẳng. Khi đó toạ độ $l$ là nghiệm của hệ
$$
\begin{cases} 2x + y + 1 = 0 \\ 2x + 5y - 3 = 0 \end{cases} \Leftrightarrow \begin{cases} x = -1 \\ y = 1 \end{cases} \quad \text{Vậy } l(-1;1).
$$

b) Gọi $\varphi$ là góc giữa hai đường thẳng $d$ và $k$. Từ giả thiết ta có $\vec{n}_d = (2;1)$, $\vec{n}_k = (2;5)$. Do đó, theo công thức tính góc của hai đường thẳng thì
$$
\cos\varphi = |\cos(\vec{n}_d, \vec{n}_k)| = \frac{|\vec{n}_d \cdot \vec{n}_k|}{|\vec{n}_d| \cdot |\vec{n}_k|} = \frac{|2 \cdot 2 + 1 \cdot 5|}{\sqrt{5}\sqrt{29}} = \frac{9}{\sqrt{145}}.
$$

$$
\text{Do đó, } \tan^2 \varphi = \frac{1}{\cos^2 \varphi} - 1 = \frac{145}{81} - 1 = \frac{64}{81} \Rightarrow \tan \varphi = \frac{8}{9}.
$$

- 7.13. Do $M$ thuộc $Ox$ nên toạ độ của $M$ có dạng $M(m;0)$. Từ giả thiết ta có $d(M, \Delta) = \frac{|3m+0-3|}{\sqrt{3^2+1^2}} = \sqrt{10}$. ta được $m_1 = \frac{13}{3}$; $m_2 = -\frac{7}{3}$.
Vậy có hai điểm thoả mãn là $M_1\left(\frac{13}{3};0\right)$; $M_2\left(-\frac{7}{3};0\right)$.
- 7.14. a) $\Delta$ có một vecto pháp tuyến là $\vec{n}(2;1)$. Do $d$ song song với $\Delta$ nên $d$ nhận $\vec{n}(2;1)$ là một vecto pháp tuyến. Đường thẳng $d$ đi qua $A(3;1)$ và có vecto pháp tuyến $\vec{n}(2;1)$ nên có phương trình tổng quát là $2x + y - 7 = 0$.
b) $\Delta$ có một vecto chỉ phương là $\vec{u}_{\Delta} = (1;-2)$. Do $k$ vuông góc với $\Delta$ nên $k$ nhận vecto $\vec{u}_{\Delta} = (1;-2)$ là một vecto pháp tuyến. Đường thẳng $k$ đi qua $B(-1;0)$ và có vecto pháp tuyến là $\vec{n}_k = (1;-2)$ nên có phương trình tổng quát là $x - 2y + 1 = 0$.
---
*95*

c) Đường thẳng $a$ song song với $\Delta$ nên phương trình đường thẳng $a$ có dạng $2x + y + c = 0$ với $c \neq -5$. Theo công thức tính khoảng cách ta có $d(O, a) = \frac{|2 \cdot 0 + 0 + c|}{\sqrt{2^2 + 1^2}} = \sqrt{5}$. ta được $c = \pm 5$. Kết hợp điều kiện ta có $c = 5$. vậy phương trình đường thẳng $a$ là $2x + y + 5 = 0$.
Lưu ý. Khi viết phương trình đường thẳng song song với một đường thẳng cho trước thì các em có thể gọi dạng phương trình đường thẳng đó nhưng cần có điều kiện hai đường thẳng không trùng nhau.
7.15. a) độ dài đường cao của tam giác $ABC$ kẻ từ $A$ chính là khoảng cách từ điểm $A$ đến cạnh $BC$.
Đường thẳng $BC$ nhận $\overline{BC} = (-2;1)$ là một vecto chỉ phương. Do đó $\vec{n} = (1;2)$ là một vecto pháp tuyến của $BC$. Đường thẳng $BC$ đi qua điểm $B(2;-2)$ và có một vecto pháp tuyến là $\vec{n} = (1;2)$ nên có phương trình tổng quát là $x + 2y + 2 = 0$.
Theo công thức tính khoảng cách, ta có $d(A, BC) = \frac{|2 + 2 \cdot (-1) + 2|}{\sqrt{1^2 + 2^2}} = \frac{2}{\sqrt{5}}$.
b) Ta có $BC = \sqrt{5}$ nên $S_{ABC} = \frac{1}{2}d(A;BC) \cdot BC = \frac{1}{2} \cdot \frac{2}{\sqrt{5}} \cdot \sqrt{5} = 1$ (đvdt).
c) Ta có $AB = 1, BC = \sqrt{5}, AC = 2$. vậy bán kính đường tròn nội tiếp tam giác $ABC$ là $r = \frac{S_{ABC}}{p} = \frac{1}{\frac{1+\sqrt{5}+2}{2}} = \frac{2}{3+\sqrt{5}} = \frac{3-\sqrt{5}}{2}$ (đvđd).
Lưu ý. Có thể nhận xét tam giác $ABC$ vuông tại điểm $A$ rồi áp dụng hệ thức lượng trong tam giác để giải quyết bài toán.
7.16. a) Thay toạ độ điểm $A$ vào phương trình đường thẳng $d$ ta có $-2 - 2 \cdot 2 + 1 = -5 \neq 0$. vậy điểm $A$ không thuộc đường thẳng $d$.
b) Gọi $\Delta$ là đường thẳng đi qua $A$ và vuông góc với đường thẳng $d$. Khi đó $\Delta$ nhận vecto chỉ phương $\vec{u}_d = (2;1)$ của đường thẳng $d$ là một vecto pháp tuyến nên phương trình $\Delta$ là $2(x + 2) + 1(y - 2) = 0 \Leftrightarrow 2x + y + 2 = 0$. Hình chiếu vuông góc $H$ của điểm $A$ trên đường thẳng $d$ là giao điểm của đường thẳng $d$ và $\Delta$. Do đó, toạ độ của điểm $H$ là nghiệm của hệ phương trình $\begin{cases} x - 2y + 1 = 0 \\ 2x + y + 2 = 0 \end{cases}$. ta được $x = -1, y = 0$. vậy $H(-1;0)$.
---
*96*

c) Gọi $A'$ là điểm đối xứng với $A$ qua $d$. Khi đó $H$ là trung điểm của $AA'$. Từ đó ta có $A'(0;-2)$.
Lưu ý. Ta có thể tìm toạ độ điểm $A'$ đối xứng với điểm $A$ qua đường thẳng $d$ bằng cách gọi toạ độ điểm $A'(a; b)$. Sau đó dùng điều kiện $AA' \perp d$ và trung điểm của $AA'$ thuộc $d$ để tìm ra $a, b$.
- 7.17. a) Ta có $(-3+0-1) \cdot (1-2-1) = 8 > 0$ nên theo tập nghiệm của bất phương trình bậc nhất hai ẩn ta có $A, B$ nằm cùng phía so với đường thẳng $d$.
b) Do $M \in d$ nên toạ độ của điểm $M$ có dạng $M(t;1-t)$. Chu vi tam giác $ABM$ nhỏ nhất khi và chỉ khi $MA + MB$ nhỏ nhất.
Lấy $A'$ đối xứng với $A$ qua đường thẳng $d$. Khi đó ta có $MA + MB = MA' + MB \ge A'B$. Dấu bằng xảy ra khi $M = A'B \cap d$.
Gọi $H$ là hình chiếu vuông góc của $A$ lên $d$. Khi đó $AH$ đi qua điểm $A(-3;0)$ và nhận vecto chỉ phương $\vec{u}_d = (1;-1)$ của đường thẳng $d$ là vecto pháp tuyến nên phương trình của $AH$ là $x - y + 3 = 0$. vậy toạ độ điểm $H$ là nghiệm của hệ phương trình $\begin{cases} x + y - 1 = 0 \\ x - y + 3 = 0 \end{cases}$.� hệ phương trình ta được $x = -1, y = 2$. Suy ra $H(-1;2)$. mặt khác, $H$ là trung điểm của $AA'$ nên $A'(1;4)$.
Ta có $\overline{A'B} = (0;-6)$ là một vecto chỉ phương của đường thẳng $A'B$. Do đó $A'B$ là đường thẳng đi qua điểm $A'(1;4)$ và nhận $\vec{n}(1;0)$ là một vecto pháp tuyến. Phương trình của đường thẳng $A'B$ là $x = 1$.
Vậy toạ độ điểm $M$ là nghiệm của hệ phương trình $\begin{cases} x + y - 1 = 0 \\ x = 1 \end{cases}$.
Do đó ta có $M(1;0)$.
- 7.18. Gọi $x, y$ lần lượt là số chiếc bánh mì và chai nước khoáng mà lớp Việt định mua để bán. Khi đó từ giả thiết ta có: $x, y \in \mathbb{N}$.
Mặt khác từ giả thiết ta có:
$$
\begin{cases} x + y \le 200 \\ 15\,000x + 5\,000y \le 2\,000\,000 \end{cases} \\ \Leftrightarrow \begin{cases} x + y \le 200 \\ 3x + y \le 400. \end{cases}
$$

---
*97*

Nếu bán hết thì lợi nhuận lớp Việt có được là: $T = 5x + 3y$ (nghìn đồng).
Để tìm lợi nhuận lớn nhất ta cần tìm giá trị lớn nhất của biểu thức: $d = 5x + 3y$.
Trước hết, ta biểu diễn tập nghiệm của hệ bất phương trình
$$
\begin{cases} x \ge 0 \\ y \ge 0 \\ x + y \le 200 \\ 3x + y \le 400 \end{cases} \text{ trên mặt phẳng Oxy, là miền tứ giác OABC.}
$$

Khi đó cácMeet (x; y) thoả mãn đề bài là các Meet số tự nhiên sao cho điểm $M(x; y)$ nằm trong miền tứ giác OABC.
Ta có $d = 5x + 3y = \sqrt{34} \cdot \frac{|5x + 3y|}{\sqrt{5^2 + 3^2}} = \sqrt{34} \cdot d(M, \Delta)$, với $\Delta$ là đường thẳng có phương trình $5x + 3y = 0$.
Gọi $k$ là đường thẳng qua $M$ và song song với $\Delta$. Khi đó ta có $d(M, \Delta) = d(k, \Delta)$. Do đó $d$ lớn nhất tương ứng với khoảng cách giữa $k$ và $\Delta$ lớn nhất. Từ hình vẽ ta có khoảng cách giữa $k$ và $\Delta$ lớn nhất khi $M$ trùng B. Do đó giá trị lớn nhất của $d$ là $\sqrt{34} \cdot \frac{|5 \cdot 100 + 3 \cdot 100|}{\sqrt{5^2 + 3^2}} = 800$.
Vậy lợi nhuận tối đa mà lớp Việt có thể đạt được là 800 nghìn đồng khi các bạn mua và bán được 100 chiếcbánh mì và 100 chai nước.
Lưu ý. Dạng toán này các em đã được gặp ở phần hệ bất phương trình bậc nhất hai ẩn. Tuy nhiên khi đó các em thường công nhận kết quả là giá trị lớn nhất hoặc nhỏ nhất đạt được tại định của miền đa giác là miền nghiệm của hệ bất phương trình bậc nhất hai ẩn mà không có giải thích rõ ràng. import of the text
---
*98*

## BÀI 21.

## ĐƯỜNG TRÒN TRONG MẠT PHẢNG TOẠ ĐỘ

7.19. a) $I(2;8), R = 7$.
b) $I(-3;4), R = \sqrt{23}$.
7.20. a) Phương trình đã cho không là phương trình của đường tròn (hệ số của $x^2$ và $y^2$ không bằng nhau).
b) Phương trình đã cho không là phương trình của đường tròn (trong phương trình của đường tròn không có thành phần tích $x \cdot y$).
c) Phương trình đã cho có các hệ số $a = 4, b = 3, c = 26$, suy ra
$a^2 + b^2 - c = 3^2 + 4^2 - 26 = -1 < 0$, do đó nó không là phương trình của đường tròn.
d) Phương trình đã cho có các hệ số $a = -3, b = 2, c = 13$, suy ra
$a^2 + b^2 - c = (-3)^2 + 2^2 - 13 = 0$, do đó nó không là phương trình của đường tròn.
e) Phương trình đã cho có các hệ số $a = 2, b = -1, c = 1$ thoả mãn $a^2 + b^2 - c = 2^2 + (-1)^2 - 1 = 4 > 0$, nên là phương trình của đường tròn có tâm $I(2;-1)$ và có bán kính $R = \sqrt{4} = 2$.
7.21. a) $(x - 3)^2 + (y - 1)^2 = R^2 = 4$.
b) Bán kính của (C) bằng $R = IM = \sqrt{(-1-3)^2 + (7-1)^2} = \sqrt{52}$.
Mặt khác (C) có tâm là $I(3;1)$, suy ra (C) có phương trình là
$$
(x - 3)^2 + (y - 1)^2 = 52.
$$

c) Vì $\Delta$ là tiếp tuyến của đường tròn (C) nên bán kính của (C) bằng
$$
R = d(I, \Delta) = \frac{|3 \cdot 2 - 2 \cdot (-4) - 1|}{\sqrt{3^2 + (-2)^2}} = \sqrt{13}.
$$

Vậy phương trình của (C) là $(x - 2)^2 + (y + 4)^2 = 13$.
---
*99*

d) Vì $AB$ là đường kính của $(C)$ nên $(C)$ có tâm $I$ là trung điểm của $AB$ và bán kính $R = \frac{AB}{2}$. Ta có
$$
\begin{cases} x_I = \frac{x_A + x_B}{2} = \frac{4-2}{2} = 1 \\ y_I = \frac{y_A + y_B}{2} = \frac{1-5}{2} = -2 \end{cases} \Rightarrow I(1,-2); \\ R = \frac{AB}{2} = \frac{\sqrt{(-2-4)^2 + (-5-1)^2}}{2} = 3\sqrt{2}.
$$

Vậy phương trình của đường tròn $(C)$ là $(x-1)^2 + (y+2)^2 = 18$.
7.22. Gọi $I$ là tâm của đường tròn $(C)$. Ta có $I \in \Delta: y = 1 - x \Rightarrow I(t; 1-t)$.
Vì $A, B$ thuộc $(C)$ nên ta có
$$
\begin{aligned} AI^2 = BI^2 &\Leftrightarrow (t-6)^2 + (1-t-2)^2 = (t+1)^2 + (1-t-3)^2 \\ &\Leftrightarrow (t-6)^2 + (t+1)^2 = (t+1)^2 + (t+2)^2 \\ &\Leftrightarrow t^2 - 12t + 36 = t^2 + 4t + 4 \\ &\Leftrightarrow 16t = 32 \Leftrightarrow t = 2 \\ &\Rightarrow I(2;-1). \end{aligned}
$$

Bán kính của $(C)$ bằng
$$
R = IA = \sqrt{(6-2)^2 + (2-(-1))^2} = 5.
$$

Phương trình của $(C)$ là $(x-2)^2 + (y+1)^2 = 25$.
Lưu ý. Ta có thể viết phương trình đường thẳng trung trực $d$ của đoạn thẳng $AB$, sau đó tìm tâm $I$ là giao của hai đường thẳng $d$ và $\Delta$.
7.23. Đường tròn $(C)$ có tâm $I(-3;2)$. Đường thẳng $\Delta$ đi qua điểm $M(0;-2)$ và có vecto pháp tuyến là $\vec{n}_{\Delta} = \vec{IM} = (3;-4)$. Phương trình của $\Delta$ là
$$
3(x - 0) - 4(y + 2) = 0 \Leftrightarrow 3x - 4y - 8 = 0.
$$

7.24. a) Ta có $\vec{u}_{\Delta} = \vec{n}_{d} = (3;4) \rightarrow \vec{n}_{\Delta} = (4;-3)$. Phương trình của $\Delta$ là
$$
4(x - 4) - 3(y - 2) = 0 \Leftrightarrow 4x - 3y - 10 = 0.
$$

---
*100*

b) Gọi $l$ là tâm của đường tròn (C). Vì $d$ tiếp xúc với (C) tại điểm $A$ nên ta có $IA \perp d$, do đó $l$ thuộc $\Delta$. ặt khác, $l$ thuộc đường thẳng $d'$. Suy ra toạ độ của $l$ thoả mãn hệ phương trình
$$
\begin{cases} 4x - 3y - 10 = 0 \\ 2x + y = 0 \end{cases} \Leftrightarrow \begin{cases} x = 1 \\ y = -2 \end{cases} \Rightarrow l(1; -2).
$$

$$
\text{Bán kính của (C) bằng } R = IA = \sqrt{(4-1)^2 + (2-(-2))^2} = 5.
$$

$$
\text{Vậy phương trình của (C) là } (x-1)^2 + (y+2)^2 = 25.
$$

## Lưu ý

- Khi viết phương trình đường tròn, thông thường ta nên tìm tâm của đường tròn trước, sau đó tìm bán kính của nó.
- Ở câu b, sau khi tìm được tâm $l$, ta có thể tính bán kính $R$ như sau
$$
R = d(l, d) = \frac{|3 \cdot 1 + 4 \cdot (-2) - 20|}{\sqrt{3^2 + 4^2}} = 5.
$$

- Mệnh $l$, bán kính $R$ có thể tìm dựa theo hệ điều kiện sau đây
$$
\begin{cases} l \in d' \\ d(l, d) = R = IA. \end{cases}
$$

7.25. Đường tròn (C) có tâm $l(1; -1)$ và có bán kính $R = \sqrt{2}$.
a) Khoảng cách từ $l$ đến đường thẳng $\Delta$ là
$$
d(l, \Delta) = \frac{|1 - 1 + 2|}{\sqrt{1^2 + 1^2}} = \sqrt{2}.
$$

$$
\text{Ta có } d(l, \Delta) = R, \text{ do đó } \Delta \text{ là một tiếp tuyến của (C).}
$$

b) Vì đường thẳng $d$ song song với đường thẳng $\Delta$ nên phương trình đường thẳng $d$ có dạng $x + y + m = 0$, trong đó $m \neq 2$.
$d$ là tiếp tuyến của (C) khi và chỉ khi
$$
d(l, d) = R \Leftrightarrow \frac{|1 - 1 + m|}{\sqrt{1^2 + 1^2}} = \sqrt{2} \Leftrightarrow |m| = 2 \Leftrightarrow \begin{cases} m = 2 \\ m = -2. \end{cases}
$$

$$
\text{Đối chiếu với điều kiện } m \neq 2 \text{ ta được } m = -2. \text{ Vậy phương trình của đường thẳng } d \text{ là } x + y - 2 = 0.
$$

---
*101*

Lưu ý. Trong câu b, nếu không để ý đến điều kiện hai đường thẳng song song thì ta có thể sẽ không loại được trường hợp tiếp tuyến trùng với $\Delta$.
7.26. a) Khoảng cách từ $O$ đến đường thẳng $\Delta$ là
$$
d(O, \Delta) = \frac{|-1|}{\sqrt{(\sin \alpha^{\circ})^2 + (\cos \alpha^{\circ})^2}} = 1.
$$

b) Gọi $(C)$ là đường tròn có tâm $O$ và bán kính $R = 1$.
Vì $d(O, \Delta) = 1 = R$ nên $(C)$ luôn tiếp xúc với $\Delta$. vậy phương trình đường tròn $(C)$ cần tìm là $x^2 + y^2 = 1$.
7.27. Từ cách xác định toạ độ của chất điểm $M$ ta có
$$
\begin{cases} x_M = 3 + 5 \sin t^{\circ} \\ y_M = 4 + 5 \cos t^{\circ} \end{cases} \Leftrightarrow \begin{cases} x_M - 3 = 5 \sin t^{\circ} \\ y_M - 4 = 5 \cos t^{\circ} \end{cases} \Rightarrow (x_M - 3)^2 + (y_M - 4)^2 = 25.
$$

Vậy chất điểm $M$ luôn thuộc đường tròn $(C)$ có tâm $I(3;4)$ và có bán kính $R = 5$. mặt khác gốc toạ độ $O$ cũng thuộc đường tròn $(C)$. Do đó ta có
$$
OM \le 2R = 10.
$$

Dấu bằng xảy ra khi và chỉ khi $OM$ là đường kính của đường tròn $(C)$, nghĩa là $I$ là trung điểm của $OM$, điều đó tương đương với
$$
\begin{cases} x_M = 2x_I - x_O = 6 \\ y_M = 2y_I - y_O = 8 \end{cases} \Leftrightarrow \begin{cases} \sin t^{\circ} = \frac{3}{5} \\ \cos t^{\circ} = \frac{4}{5} \end{cases} \text{ (có } t \in (0;180) \text{ thoả mãn hệ).}
$$

Vậy $M(6;8)$.
---
*102*

BÀI 22.
BA ĐƯỜNG CONIC
7.28. Trong phương trình chính tắc của (E) ta có
$$
\begin{cases} a^2 = 36 \\ b^2 = 16 \end{cases} \Rightarrow c = \sqrt{a^2 - b^2} = 2\sqrt{5}.
$$

Vậy (E) có hai tiêu điểm là $F_1(-2\sqrt{5};0)$, $F_2(2\sqrt{5};0)$ và có tiêu cự là $2c = 4\sqrt{5}$.
7.29. Trong phương trình chính tắc của (H) ta có
$$
\begin{cases} a^2 = 16 \\ b^2 = 20 \end{cases} \Rightarrow c = \sqrt{a^2 + b^2} = 6.
$$

Vậy (H) có hai tiêu điểm là $F_1(-6;0)$, $F_2(6;0)$ và có tiêu cự là $2c = 12$.
7.30. Trong phương trình chính tắc của (P) ta có
$$
2p = 4 \Rightarrow p = 2.
$$

Vậy (P) có tiêu điểm là $F(1;0)$ và có đường chuẩn là $\Delta: x = -1$.
7.31. Phương trình chính tắc của (E) có dạng $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$, trong đó $a > b > 0$.
Vì (E) đi qua điểm $A(6;0)$ nên ta có $\frac{6^2}{a^2} + \frac{0^2}{b^2} = 1 \Rightarrow a = 6$.
Do (E) có tiêu cự là $2c = 8$ nên ta có $c = 4 \Rightarrow b^2 = a^2 - c^2 = 6^2 - 4^2 = 20$.
Vậy phương trình chính tắc của (E) là $\frac{x^2}{36} + \frac{y^2}{20} = 1$.
7.32. Phương trình chính tắc của (H) có dạng $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$, trong đó $a, b > 0$.
Do (H) có một tiêu điểm là $F_2(5;0)$ nên ta có
$$
c = 5 \Rightarrow a^2 + b^2 = c^2 = 25 \Leftrightarrow a^2 = 25 - b^2.
$$

Vì (H) đi qua điểm $M(3\sqrt{2};4)$ nên ta có
---
*103*

$$
\frac{(3\sqrt{2})^2}{a^2} - \frac{4^2}{b^2} = 1 \Leftrightarrow \frac{18}{a^2} - \frac{16}{b^2} = 1. \quad (1)
$$

Đặt $t = b^2 > 0 \Rightarrow a^2 = 25 - t$. Thay vào (1) ta được
$$
\begin{aligned} \frac{18}{25-t} - \frac{16}{t} &= 1 \Leftrightarrow 18t - 16(25-t) = (25-t)t \\ \Leftrightarrow t^2 + 9t - 400 &= 0 \Leftrightarrow \begin{cases} t = 16 \\ t = -25. \end{cases} \end{aligned}
$$

Đối chiếu với điều kiện $t > 0$ ta được $t = 16$.
Suy ra $b^2 = t = 16, a^2 = 25 - t = 9$.
Vậy phương trình chính tắc của (H) là $\frac{x^2}{9} - \frac{y^2}{16} = 1$.
Lưu ý. Trong phương trình chính tắc của hyperbol, ta có $0 < a, b < c$. Ngoài ra không có sự so sánh giữa $a$ và $b$.
7.33. Phương trình chính tắc của (P) có dạng $y^2 = 2px$, trong đó $p > 0$.
Vì (P) có đường chuẩn là $\Delta: x + 4 = 0 \Leftrightarrow x = -4 \Rightarrow -\frac{p}{2} = -4 \Leftrightarrow p = 8$.
Vậy phương trình chính tắc của (P) là $y^2 = 16x$.
Gọi $M(x_0; y_0)$. Vì $M$ thuộc (P) nên ta có
$$
\begin{aligned} d(M, \Delta) = MF = 5 \Leftrightarrow \frac{|x_0 + 4|}{\sqrt{1^2 + 0^2}} = 5 \\ \Leftrightarrow |x_0 + 4| = 5 \Leftrightarrow \begin{cases} x_0 + 4 = 5 \\ x_0 + 4 = -5 \end{cases} \Leftrightarrow \begin{cases} x_0 = 1 \\ x_0 = -9. \end{cases} \end{aligned}
$$

Với $x_0 = -9$, thay vào phương trình của (P) ta được $y_0^2 = 16 \cdot (-9) = -144$, phương trình này vô nghiệm.
Với $x_0 = 1$, thay vào phương trình của (P) ta được
$$
y_0^2 = 16 \cdot 1 = 16 \Leftrightarrow \begin{cases} y_0 = 4 \\ y_0 = -4. \end{cases}
$$

Vậy $M(1; 4)$ hoặc $M(1; -4)$.
---
*104*

Lưu ý. Ta có thể tìm được toạ độ điểm $M(x_0; y_0)$ bằng cách giải hệ
$$
\begin{cases} M \in (P) \\ MF = 5 \end{cases} \Leftrightarrow \begin{cases} y_0^2 = 16x_0 \\ \sqrt{(x_0 - 4)^2 + y_0^2} = 5. \end{cases}
$$

- 7.34. Gọi vecto chỉ phương của $\Delta$ là $\vec{u}_{\Delta} = (a; b)$. Vì $\Delta$ đi qua điểm $F(4;0)$ và $\Delta$ không trùng với trục $Ox$ nên ta có $b \neq 0$. Phương trình tham số của $\Delta$ là
$$
\begin{cases} x = 4 + at \\ y = 0 + bt = bt. \end{cases}
$$

Toạ độ giao điểm của $\Delta$ và $(P)$ ứng với $t$ thoả mãn phương trình
$$
(bt)^2 = 16 \cdot (4 + at) \Leftrightarrow b^2t^2 - 16at - 64 = 0. \quad (1)
$$

Phương trình (1) có $\Delta' = 64a^2 + 64b^2 > 0$ (do $b \neq 0$), suy ra phương trình (1) luôn có 2 nghiệm phân biệt. Vì vậy $\Delta$ luôn cắt $(P)$ tại hai điểm phân biệt $A, B$.
Gọi $A(4 + at_1; bt_1)$, $B(4 + at_2; bt_2)$, trong đó $t_1, t_2$ là hai nghiệm của phương trình (1). Ta có
$$
d(A,Ox) \cdot d(B,Ox) = \frac{|bt_1|}{\sqrt{0^2 + 1^2}} \cdot \frac{|bt_2|}{\sqrt{0^2 + 1^2}} = |b^2 \cdot t_1 t_2|.
$$

Theo định lí Vi-ét ta có $t_1 t_2 = \frac{-64}{b^2}$. Từ đó suy ra
$$
d(A,Ox) \cdot d(B,Ox) = \left| b^2 \cdot \frac{-64}{b^2} \right| = 64.
$$

Vậy tích các khoảng cách từ $A$ và $B$ đến trục hoành không đổi.
Lưu ý. Để tìm giao điểm của đường thẳng với các đường conic một cách thuận lợi, ta nên viết phương trình đường thẳng ở dạng tham số.
- 7.35. Phương trình chính tắc của $(E)$ là $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$, trong đó $a > b > 0$. Do các điểm $B(0; 3)$ và $A(6;0)$ thuộc $(E)$ nên thay vào phương trình của $(E)$ ta có $b = 3$ và $a = 6$. Suy ra phương trình của $(E)$ là
$$
\frac{x^2}{36} + \frac{y^2}{9} = 1.
$$

---
*105*

Với những xe tải có chiều cao 2,8 m, chiều rộng của xe tải là 3 m, tương ứng với $x = 1,5$. Thay vào phương trình của elip để ta tìm ra độ cao $y$ của điểm $M$ (có hoành độ bằng 1,5 thuộc (E)) so với trục Ox
$$
y_M = 3 \cdot \sqrt{1 - \frac{x_M^2}{16}} = 3 \cdot \sqrt{1 - \frac{1,5^2}{16}} \approx 2,905 > 2,8.
$$

Kết luận: Ô tô tải có thể đi được qua hầm, tuy nhiên cần khuyến cáo ô tô phải đi vào chính giữa hầm.
7.36. Trong phương trình chính tắc của (E) ta có $a = \sqrt{2}$, $b = 1$, $c = \sqrt{a^2 - b^2} = 1$. (E) có hai tiêu điểm là $F_1(-1;0)$, $F_2(1;0)$.
$$
\text{a) Ta có } MF_1^2 - MF_2^2 = (x_0 + 1)^2 + y_0^2 - \left[(x_0 - 1)^2 + y_0^2\right] = 4x_0.
$$

$$
\text{Mặt khác, do } M \text{ thuộc (E) nên ta có } MF_1 + MF_2 = 2a = 2\sqrt{2}. \quad (1)
$$

$$
\text{Từ đó suy ra } MF_1 - MF_2 = \frac{MF_1^2 - MF_2^2}{MF_1 + MF_2} = \frac{4x_0}{2\sqrt{2}} = \sqrt{2}x_0. \quad (2)
$$

$$
\text{Từ (1) và (2) ta suy ra } \begin{cases} MF_1 = \sqrt{2} + \frac{x_0}{\sqrt{2}} \\ MF_2 = \sqrt{2} - \frac{x_0}{\sqrt{2}}. \end{cases}
$$

b) Sử dụng kết quả của phần a) ta có
$$
MF_2 = 2MF_1 \Leftrightarrow \sqrt{2} - \frac{x_0}{\sqrt{2}} = 2\left(\sqrt{2} + \frac{x_0}{\sqrt{2}}\right) \Leftrightarrow \frac{3x_0}{\sqrt{2}} = -\sqrt{2} \Leftrightarrow x_0 = -\frac{2}{3}.
$$

Mặt khác do $M$ thuộc (E) nên ta có
$$
\frac{x_0^2}{2} + \frac{y_0^2}{1} = 1 \Leftrightarrow y_0^2 = 1 - \frac{x_0^2}{2} = 1 - \frac{\left(-\frac{2}{3}\right)^2}{2} = \frac{7}{9} \Leftrightarrow \begin{cases} y_0 = \frac{\sqrt{7}}{3} \\ y_0 = -\frac{\sqrt{7}}{3}. \end{cases}
$$

$$
\text{Vậy } M\left(-\frac{2}{3}; \frac{\sqrt{7}}{3}\right) \text{ hoặc } M\left(-\frac{2}{3}; -\frac{\sqrt{7}}{3}\right).
$$

---
*106*

c) Áp dụng định lí côsin trong tam giác $MF_1F_2$ ta có
$$
\begin{aligned} \cos \widehat{F_1MF_2} &= \frac{MF_1^2 + MF_2^2 - F_1F_2^2}{2 \cdot MF_1 \cdot MF_2} \\ &= \frac{\left(\sqrt{2} + \frac{x_0}{\sqrt{2}}\right)^2 + \left(\sqrt{2} - \frac{x_0}{\sqrt{2}}\right)^2 - 2^2}{2 \cdot \left(\sqrt{2} + \frac{x_0}{\sqrt{2}}\right) \cdot \left(\sqrt{2} - \frac{x_0}{\sqrt{2}}\right)} = \frac{x_0^2}{4 - x_0^2}. \end{aligned}
$$

$$
\text{Ta có } \frac{x_0^2}{2} = 1 - y_0^2 \le 1 \Rightarrow 0 \le x_0^2 \le 2.
$$

$$
\text{Suy ra } \cos \widehat{F_1MF_2} \ge 0 \Rightarrow \widehat{F_1MF_2} \le 90^{\circ}.
$$

$$
\text{Dấu bằng xảy ra khi và chỉ khi } x_0 = 0 \Rightarrow y_0 = \pm 1.
$$

Vậy $M(0; \pm 1)$ thì $M$ nhìn hai tiêu điểm dưới góc nhìn lớn nhất.
**Nhận xét.**úp của elip) nhìn hai tiêu điểm dưới góc nhìn lớn nhất chính là hai giao điểm của elip với trục tung.
7.37. Vì $2a = 768\ 800$ và $2b = 767\ 640$ nên ta có $a = 384\ 400$ và $b = 383\ 820$.
$$
\text{Từ đó suy ra } c = \sqrt{a^2 - b^2} = \sqrt{384400^2 - 383820^2} \approx 21\ 108.
$$

Vì vậy, khoảng cách lớn nhất từ tâm của Trái Đất đến Mặt Trăng là
$$
a + c \approx 384\ 400 + 21\ 108 = 405\ 508 \text{ (km)}
$$

và khoảng cách nhỏ nhất là
$$
a - c \approx 384\ 400 - 21\ 108 = 363\ 292 \text{ (km).}
$$

---
*107*

## # BÀI TẬP CUỐI CHƯƠNG VII

## A – Trắc nghiệm

<table><tr><td>7.38. C</td><td>7.39. A</td><td>7.40. B</td><td>7.41. C</td><td>7.42. D</td></tr><tr><td>7.43. C</td><td>7.44. D</td><td>7.45. B</td><td>7.46. A</td><td>7.47. A</td></tr><tr><td>7.48. D</td><td>7.49. A</td><td>7.50. D</td><td>7.51. C</td><td>7.52. B</td></tr></table>
## B – Tự luận

7.53. Phương trình tham số của đường thẳng $d$ đi qua $M(-3;2)$ và nhận
$$
\vec{u} = (2; -5) \text{ là một vecto chỉ phương là } \begin{cases} x = -3 + 2t \\ y = 2 - 5t. \end{cases}
$$

7.54. Phương trình tổng quát của đường thẳng $d$ đi qua điểm $N(2;-1)$ và nhận
$$
\vec{n} = (3; -1) \text{ là một vecto pháp tuyến là } 3x - y - 7 = 0.
$$

7.55. a) Ta có $\overline{AB} = (2;6)$ là một vecto chỉ phương của đường thẳng $AB$ nên vecto $\vec{u}(1;3)$ cũng là một vecto chỉ phương của $AB$. Đường thẳng $AB$ đi qua điểm $A(1;-1)$ và nhận $\vec{u}(1;3)$ là một vecto chỉ phương có phương trình tham số là
$$
\begin{cases} x = 1 + 1t \\ y = -1 + 3t. \end{cases}
$$

b) Do $AH$ vuông góc với $BC$ nên $\overline{BC}(-5;-1)$ là một vecto pháp tuyến của đường cao $AH$. Đường cao $AH$ đi qua điểm $A(1;-1)$ nhận $\vec{n}(5;1)$ là một vecto pháp tuyến có phương trình tổng quát là $5x + y - 4 = 0$.
c) Đường thẳng $BC$ nhận vecto $\overline{BC}(-5;-1)$ là một vecto chỉ phương nên $BC$ nhận $\vec{n}'(1;-5)$ là một vecto pháp tuyến. Do đó phương trình đường thẳng $BC$ là $x - 5y + 22 = 0$. Khoảng cách từ điểm $A(1;-1)$ đến đường thẳng $BC$ là
$$
d(A,BC) = \frac{|1 - 5 \cdot (-1) + 22|}{\sqrt{26}} = \frac{14\sqrt{26}}{13}.
$$

d) Gọi $\alpha$ là góc giữa hai đường thẳng $AB$ và $AC$. $\overline{AB} = (2;6)$, $\overline{AC} = (-3;5)$. Khi đó
---
*108*

$$
\begin{aligned} \cos \alpha &= |\cos(\overline{AB}, \overline{AC})| = \frac{|\overline{AB} \cdot \overline{AC}|}{|\overline{AB}| \cdot |\overline{AC}|} = \frac{|2 \cdot (-3) + 6 \cdot 5|}{\sqrt{40} \cdot \sqrt{34}} = \frac{6}{\sqrt{85}} \\ \Rightarrow \sin \alpha &= \sqrt{1 - \cos^2 \alpha} = \frac{7}{\sqrt{85}}. \end{aligned}
$$

- 7.56. a) Đường tròn tâm $A$ đi qua $B$ có bán kính $R = AB = \sqrt{17}$. Vì phương trình đường tròn tâm $A$ đi qua $B$ là $(x + 1)^2 + y^2 = 17$.
- b) Ta có $\overline{AB} = (4;1)$ là một vecto chỉ phương của đường thẳng $AB$. Do đó $\vec{n}(1;-4)$ là một vecto pháp tuyến của $AB$.
Phương trình đường thẳng $AB$ là $x - 4y + 1 = 0$.
- c) Đường tròn tâm $O$ và tiếp xúc với đường thẳng $AB$ có bán kính là $R = d(O, AB) = \frac{1}{\sqrt{17}}$.
Vậy phương trình đường tròn tâm $O$ tiếp xúc với $AB$ là $x^2 + y^2 = \frac{1}{17}$.
- 7.57. a) Ta có $I(2;-3)$, $R = \sqrt{2^2 + (-3)^2 - (-12)} = 5$.
- b) Thay toạ độ điểm $M$ vào phương trình của đường tròn (C) ta có $5^2 + 1^2 - 4 \cdot 5 + 6 \cdot 1 - 12 = 0$ nên điểm $M$ thuộc đường tròn (C).
Tiếp tuyến của (C) tại điểm $M$ là đường thẳng đi qua $M$ và vuông góc với $IM$ nên có một vecto pháp tuyến là $\overline{IM} = (3;4)$. Vì phương trình của tiếp tuyến đó là $3x + 4y - 19 = 0$.
- 7.58. a) $y^2 = 10x$ là phương trình chính tắc của parabol.
Ta có $y^2 = 10x = 2px \Rightarrow p = 5$.
Parabol trên có tiêu điểm là $F(\frac{5}{2};0)$, phương trình đường chuẩn là $x + \frac{5}{2} = 0$.
- b) $x^2 - y^2 = 1$ là phương trình chính tắc của hyperbol với $a = b = 1$ nên $c = \sqrt{a^2 + b^2} = \sqrt{2}$.
Tiêu điểm là $F_1(-\sqrt{2};0)$, $F_2(\sqrt{2};0)$, tiêu cự là $F_1F_2 = 2\sqrt{2}$.
---
*109*

c) $\frac{x^2}{25} + \frac{y^2}{16} = 1$ là phương trình chính tắc của elip với $a = 5, b = 4, c = \sqrt{a^2 - b^2} = 3$.
Tiêu điểm là $F_1(-3;0), F_2(3;0)$, tiêu cự $F_1F_2 = 6$.
7.59. Elip $\frac{x^2}{25} + \frac{y^2}{9} = 1$ có $a = 5, b = 3, c = 4$ nên hai tiêu điểm là $F_1(-4;0), F_2(4,0)$.
Do $M$ nhìn hai tiêu điểm dưới một góc vuông nên $M$ nằm trên đường tròn ($C$) đường kính $F_1F_2$.
Phương trình đường tròn ($C$) là $x^2 + y^2 = 16$. Khi đó toạ độ của $M$ là nghiệm của hệ phương trình
$$
\begin{cases} x^2 + y^2 = 16 \\ \frac{x^2}{25} + \frac{y^2}{9} = 1 \end{cases} \quad \text{Giải hệ trên ta được bốn điểm } M \text{ thoả mãn là } M \left( \pm \frac{5\sqrt{7}}{4}; \pm \frac{9}{4} \right).
$$

7.60. Phương trình chính tắc của ($P$) có dạng $y^2 = 2px$. Do ($P$) đi qua điểm $A(2;4)$ nên ta có $4^2 = 2p \cdot 2 \Leftrightarrow p = 4$. vậy phương trình chính tắc của ($P$) là $y^2 = 8x$ với tiêu điểm $F(2;0)$.
Cách 1. Ta có $MF = d(M,\Delta) = x_M + 2 = 5 \Rightarrow x_M = 3$. Thay vào phương trình parabol ta có: $y_M^2 = 24 \Rightarrow y_M = \pm 2\sqrt{6}$. vậy có hai điểm $M$ thoả mãn là $M(3;\pm 2\sqrt{6})$.
Cách 2. Do điểm $M$ thuộc ($P$) nên toạ độ của điểm $M$ có dạng $M\left(\frac{t^2}{8};t\right)$.
Từ giả thiết $MF = 5$ ta suy ra $\left(\frac{t^2}{8} - 2\right)^2 + t^2 = 25$. giải phương trình ta được $t = \pm 2\sqrt{6}$. vậy có hai điểm $M$ thoả mãn là $M(3;\pm 2\sqrt{6})$.
7.61. mặt cắt của phòng thì thầm là một nữa elip có $a = 40, b = 24$ nên $c = \sqrt{40^2 - 24^2} = 32$. vậy nếu hai người nói chuyện với nhau trong phòng thì sẽ cách trung tâm phòng là 32 feet = 9,7536 m.
---
*110*

CHƯƠNG VIII – ĐẠI SỐ TỔ HỢP
## BÀI 23. QUY TẮC ĐẾM

- 8.1. Để có một combo, khách hàng cần chọn bánh mì và chọn nước ngọt. Có 5 cách chọn bánh mì và 4 cách chọn nước ngọt. Theo quy tắc nhân, số các loại combo khác nhau là: $5 \cdot 4 = 20$.
- 8.2. Một khán giả có thể vào phòng chiếu phim bằng một cửa đi vào bất kì, do đó có 4 cách đi vào phòng chiếu phim. Sau khi vào phòng, khán giả có thể đi ra khỏi phòng bằng một cửa đi ra bất kì, như vậy, khán giả có 2 cách đi ra. Vì thế, theo quy tắc nhân, số cách mà một khán giả đi vào phòng rồi sau đó ra về là:
$$
4 \cdot 2 = 8 \text{ (cách).}
$$

- 8.3. Để chọn mẫu áo, câu lạc bộ cần thực hiện việc lựa chọn các mục: áo, chất liệu, hoạ tiết và màu áo. Có 2 cách chọn áo, 4 cách chọn chất liệu áo, 5 cách chọn hoạ tiết và 7 cách chọn màu áo. Vì thế, theo quy tắc nhân, số cách chọn mẫu áo là:
$$
2 \cdot 4 \cdot 5 \cdot 7 = 280 \text{ (cách).}
$$

- 8.4. Mỗi số thuê bao đâu số 081 của nhà mạng đó có dạng 081abcdefg, trong đó mỗi kí hiệu a,b,c,d,e,f,g có thể là bất kì 1 trong các chữ số 0; 1; 2; 3; 4; 5; 6; 7; 8; 9. Như vậy, theo quy tắc nhân thì số các thuê bao có đâu số 081 là:
$$
10^7 = 10\,000\,000 \text{ (số)} = 10 \text{ (triệu số).}
$$

Tương tự, số các thuê bao của mỗi đâu số 082, 083, 084, 085, 088, 091 và 094 cũng là 10 triệu.
Như vậy, theo quy tắc cộng thì kho số thuê bao của nhà mạng có tất cả
$$
10 + 10 + 10 + 10 + 10 + 10 + 10 + 10 = 80 \text{ (triệu số).}
$$

Do đó, nếu không có thêm các đâu số mới và không thu hồi các thuê bao đã cấp thì nhà mạng đó còn có thể cấp cho
$$
80 - 35 = 45 \text{ (triệu thuê bao).}
$$

---
*111*

BÀI 24.
HOÁN VỊ, CHỈNH HỢP VÀ TỔ HỢP
- 8.5. Số cách xếp như vậy chính là số các hoán vị của 6, nghĩa là bằng
$$
P_6 = 6! = 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 720 \text{ (cách).}
$$

- 8.6. Số cách trao giải bằng số cách lấy ra 3 người từ 12 thí sinh và xếp có thứ tự giữa họ, do đó chính là:
$$
A_{12}^{3} = 12 \cdot 11 \cdot 10 = 1320 \text{ (cách).}
$$

- 8.7. Số cách chọn ra 3 người từ 6 người bạn là:
$$
C_{6}^{3} = \frac{6 \cdot 5 \cdot 4}{3 \cdot 2 \cdot 1} = 20 \text{ (cách).}
$$

Vậy, Minh có tất cả 20 cách mời 3 bạn đi xem bóng đá cùng mình.
- 8.8. a) Để có một cách sơn, ông An cần chọn ra một bộ 4 màu sơn khác nhau, có sắp thứ tự (tương ứng với màu sơn của tầng 1, tầng 2, tầng 3 và tầng 4). Do có 10 màu sơn nên số cách sơn là:
$$
A_{10}^{4} = 10 \cdot 9 \cdot 8 \cdot 7 = 5040 \text{ (cách).}
$$

b) Để có một cách sơn nhà, ông An cần chọn ra 4 màu khác nhau từ 10 màu xanh rồi với mỗi bộ 4 màu đã chọn ra, ông An sắp thứ tự từ đâm nhất đến nhạt nhất để sơn các tầng từ thấp lên cao theo mong muốn. Nói cách khác, với mỗi bộ 4 màu khác nhau, ông An có một cách sơn. Ngược lại, rõ ràng mỗi cách sơn phải dùng 4 màu khác nhau. Như vậy, số cách sơn bằng số cách chọn ra 4 màu sơn từ 10 màu sơn, nghĩa là có:
$$
C_{10}^{4} = \frac{10 \cdot 9 \cdot 8 \cdot 7}{4 \cdot 3 \cdot 2 \cdot 1} = 210 \text{ (cách).}
$$

- 8.9. a) Số cách ngồi của nhóm hành khách chính là số cách chọn ra 5 chiếc ghế có xếp thứ tự từ 10 chiếc ghế trống, nghĩa là:
$$
A_{10}^{5} = 10 \cdot 9 \cdot 8 \cdot 7 \cdot 6 = 30240 \text{ (cách).}
$$

b) Việc xếp chỗ cho nhóm khách có thể được thực hiện theo 2 công đoạn:
- Công đoạn 1: xếp chỗ cho những hành khách nữ;
- Công đoạn 2: xếp chỗ cho những hành khách nam.
---
*112*

Với công đoạn 1, ta cần xếp chỗ cho 3 hành khách nữ vào 3 trong 5 chiếc ghế cạnh cửa sổ. Số cách xếp là:
$$
A_5^3 = 5 \cdot 4 \cdot 3 = 60 \text{ (cách).}
$$

Đối với công đoạn 2, ta cần xếp chỗ cho 2 hành khác nam vào 2 trong bất kì $10 - 3 = 7$ chiếc ghế còn lại. Số cách xếp là:
$$
A_7^2 = 7 \cdot 6 = 42 \text{ (cách).}
$$

Như vậy, theo quy tắc nhân thì số cách xếp chỗ là:
$$
60 \cdot 42 = 2520 \text{ (cách).}
$$

8.10. Để chọn trang phục biểu diễn, các anh hề có thể thực hiện 4 công đoạn, gồm:
- Công đoạn 1: chọn mũ;
- Công đoạn 2: chọn tóc giả;
- Công đoạn 3: chọn mũi giả;
- Công đoạn 4: chọn quần áo.
Có 3 anh hề và 10 chiếc mũ nên số cách chọn mũ để đội cho 3 anh hề là:
$$
A_{10}^3 = 10 \cdot 9 \cdot 8 = 720 \text{ (cách).}
$$

Tương tự, có $A_6^3 = 6 \cdot 5 \cdot 4 = 120$ cách chọn tóc giả, có $A_5^3 = 5 \cdot 4 \cdot 3 = 60$ cách chọn mũi hề và có $A_8^3 = 8 \cdot 7 \cdot 6 = 336$ cách chọn quần áo.
Như vậy, theo quy tắc nhân thì số cách chọn trang phục của 3 anh hề là:
$$
720 \cdot 120 \cdot 60 \cdot 336 = 1741824000 \text{ (cách).}
$$

8.11. Các số từ 1 đến 999 999 có thể được viết một cách duy nhất dưới dạng $abcdef$, trong đó mỗi kí hiệu $a, b, c, d, e, f$ nhận một trong các giá trị 0; 1; 2; ...; 9. Chẳng hạn số $001234$ được hiểu là số 1234.
Để tạo thành một số $abcdef$ thoả mãn yêu cầu ta có thể tiến hành qua hai công đoạn:
- Công đoạn 1: chọn ra 2 kí hiệu trong số $a, b, c, d, e, f$ để thay bằng các chữ số 1; 2;
- Công đoạn 2: thay 4 kí hiệu còn lại, mỗi kí hiệu bằng một chữ số bất kì trong số tám chữ số còn lại 0; 3; 4; ...; 9.
Có $A_6^2 = 6 \cdot 5 = 30$ cách chọn ra 2 kí hiệu từ 6 kí hiệu để thay chúng tương ứng bằng 1; 2.
---
*113*

Mối kí hiệu còn lại có thể được thay bằng 8 cách khác nhau. Do đó có tổng cộng
$$
8 \cdot 8 \cdot 8 \cdot 8 = 4\,096 \text{ (cách).}
$$

Theo quy tắc nhân, số các số từ 1 đến 999 999 cần tìm là:
$$
30 \cdot 4\,096 = 122\,880 \text{ (số).}
$$

8.12. a) Từ KHIÊNG có 6 chữ cái khác nhau. Do đó, số cách sắp xếp 6 chữ cái khác nhau theo yêu cầu là:
$$
6! = 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 720 \text{ (cách).}
$$

b) Từ "KHIÊNG" có 4 phụ âm là K, H, N và G. Việc sắp xếp 6 chữ cái thoả mãn yêu cầu có thể được thực hiện qua hai công đoạn:
- Công đoạn 1: chọn 2 trong số 4 phụ âm để xếp vào hai vị trí đâu tiên;
- Công đoạn 2: xếp 6 – 2 = 4 chữ cái còn lại vào 4 vị trí tiếp theo.
Số các cách chọn ra 2 trong 4 phụ âm để xếp vào hai vị trí đâu tiên là:
$$
A_4^2 = 4 \cdot 3 = 12 \text{ (cách).}
$$

Số các cách xếp 4 chữ cái còn lại vào 4 vị trí tiếp theo là:
$$
P_4 = 4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24 \text{ (cách).}
$$

Theo quy tắc nhân, số cách sắp xếp cần tìm là:
$$
12 \cdot 24 = 288 \text{ (cách).}
$$

c) Có 4 phụ âm trong từ KHIÊNG và ta yêu cầu chúng phải đứng liên tiếp nhau, do đó có ba phương án cho vị trí của các phụ âm:
- Phương án 1: vị trí các phụ âm (từ trái qua phải) là 1, 2, 3, 4;
- Phương án 2: vị trí các phụ âm (từ trái qua phải) là 2, 3, 4, 5;
- Phương án 3: vị trí các phụ âm (từ trái qua phải) là 3, 4, 5, 6.
Đối với phương án 1, việc xếp các chữ cái được thực hiện qua hai công đoạn:
- Công đoạn 1: xếp 4 phụ âm vào các vị trí 1, 2, 3, 4;
- Công đoạn 2: xếp 2 nguyên âm vào 2 vị trí còn lại.
Số các cách xếp 4 phụ âm vào 4 vị trí là:
$$
4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24 \text{ (cách).}
$$

---
*114*

Số các cách xếp 2 nguyên âm vào 2 vị trí còn lại là:
$$
2! = 2 \cdot 1 = 2 \text{ (cách).}
$$

Vậy, theo quy tắc nhân thì số cách xếp theo phương án 1 là:
$$
24 \cdot 2 = 48 \text{ (cách).}
$$

Tương tự, mỗi phương án 2 và 3 có 48 cách sắp xếp. Vì thế, theo quy tắc cộng thì số cách xếp thoả mãn là:
$$
48 + 48 + 48 = 144 \text{ (cách).}
$$

## BÀI 25. NHỊ THỨC NEWTON

8.13.
$$
\begin{aligned} \text{a) } (x-2)^4 &= x^4 + 4x^3 \cdot (-2) + 6x^2 \cdot (-2)^2 + 4x \cdot (-2)^3 + (-2)^4 \\ &= x^4 - 8x^3 + 24x^2 - 32x + 16. \end{aligned}
$$

$$
\begin{aligned} \text{b) } (x+2)^5 &= x^5 + 5x^4 \cdot 2 + 10x^3 \cdot 2^2 + 10x^2 \cdot 2^3 + 5x \cdot 2^4 + 2^5 \\ &= x^5 + 10x^4 + 40x^3 + 80x^2 + 80x + 32. \end{aligned}
$$

$$
\begin{aligned} \text{c) } (2x+3y)^4 &= (2x)^4 + 4 \cdot (2x)^3 \cdot 3y + 6 \cdot (2x)^2 \cdot (3y)^2 + 4 \cdot 2x \cdot (3y)^3 + (3y)^4 \\ &= 16x^4 + 96x^3y + 216x^2y^2 + 216xy^3 + 81y^4. \end{aligned}
$$

$$
\begin{aligned} \text{d) } (2x-y)^5 &= (2x)^5 + 5 \cdot (2x)^4 \cdot (-y) + 10 \cdot (2x)^3 \cdot (-y)^2 + \\ & \qquad + 10 \cdot (2x)^2 \cdot (-y)^3 + 5 \cdot 2x \cdot (-y)^4 + (-y)^5 \\ &= 32x^5 - 80x^4y + 80x^3y^2 - 40x^2y^3 + 10xy^4 - y^5. \end{aligned}
$$

8.14. Áp dụng công thức khai triển của $(a+b)^5$ với $a = 5x, b = -2$, ta có
$$
\begin{aligned} (5x-2)^5 &= (5x)^5 + 5 \cdot (5x)^4 \cdot (-2) + 10 \cdot (5x)^3 \cdot (-2)^2 + \\ & \qquad + 10 \cdot (5x)^2 \cdot (-2)^3 + 5 \cdot 5x \cdot (-2)^4 + (-2)^5 \\ &= -32 + 400x - 2\,000x^2 + 5\,000x^3 - 6\,250x^4 + 3\,125x^5. \end{aligned}
$$

Vậy, số hạng thứ hai trong khai triển theo số mũ tăng dẫn của $x$ là $400x$.
8.15. Ta có:
$$
\begin{aligned} 1,03^4 &= (1+0,03)^4 = 1^4 + 4 \cdot 1^3 \cdot 0,03 + 6 \cdot 1^2 \cdot (0,03)^2 + \dots \\ &= 1+0,12+0,0054+\dots \approx 1,1254. \end{aligned}
$$

---
*115*

Mặt khác, ta tính được giá trị đúng, chẳng hạn bằng máy tính,
$$
1,03^4 = 1,12550881.
$$

Như vậy, sai số tuyệt đối của giá trị gần đúng nhận được so với giá trị đúng là:
$$
|1,1254 - 1,12550881| = 0,00010881.
$$

8.16. Ta có:
$$
\begin{aligned} \left(x + \frac{2}{x}\right)^4 &= x^4 + 4x^3 \cdot \frac{2}{x} + 6x^2 \cdot \left(\frac{2}{x}\right)^2 + 4x \cdot \left(\frac{2}{x}\right)^3 + \left(\frac{2}{x}\right)^4 \\ &= x^4 + 8x^2 + 24 + \frac{32}{x^2} + \frac{16}{x^4}. \end{aligned}
$$

Vậy, hạng tử không chứa $x$ là 24.
8.17. Trước hết, ta sử dụng công thức khai triển của $(a+b)^4$ với $a = z^2 + 1$ và $b = \frac{1}{z}$, sau đó, ta sử dụng các công thức khai triển của $(a+b)^4$, $(a+b)^3$, $(a+b)^2$ với $a = z^2, b = 1$ để có:
$$
\begin{aligned} (z^2 + 1 + \frac{1}{z})^4 &= (z^2 + 1)^4 + 4(z^2 + 1)^3 \frac{1}{z} + 6(z^2 + 1)^2 \frac{1}{z^2} + 4(z^2 + 1) \frac{1}{z^3} + \frac{1}{z^4} \\ &= (z^8 + 4z^6 + 6z^4 + 4z^2 + 1) + 4(z^6 + 3z^4 + 3z^2 + 1) \frac{1}{z} \\ &\quad + 6(z^4 + 2z^2 + 1) \frac{1}{z^2} + 4(z^2 + 1) \frac{1}{z^3} + \frac{1}{z^4} \\ &= z^8 + 4z^6 + 4z^5 + 6z^4 + 12z^3 + 10z^2 + 12z + 13 + \frac{8}{z} + \frac{6}{z^2} + \frac{4}{z^3} + \frac{1}{z^4}. \end{aligned}
$$

---
*116*

## # BÀI TẬP CUỐI CHƯƠNG VIII

## A – Trắc nghiệm

- 8.18. Phân tích: Từ Hà Nội tới Hải Phòng, một hành khác có 5 cách chọn nhà xe. Để quay lại Hà Nội bằng một nhà xe khác thì hành khách có $5-1=4$ cách chọn. Như vậy, theo quy tắc nhân thì số cách đi là $5 \cdot 4 = 20$ (cách).
Chọn D.
- 8.19. Phân tích: Một số có ba chữ số như vậy có dạng $\overline{abc}$, với $a, b, c$ khác nhau, được chọn từ các chữ số 1; 2; 3; 4; 5; 6; 7; 8; 9 và $c$ chỉ nhận một trong các giá trị 2; 4; 6; 8. Ta có thể xây dựng một số như vậy bằng cách trước hết chọn $c$, sau đó chọn ra hai chữ số có sắp thứ tự $a, b$ từ các chữ số còn lại. Có 4 cách chọn $c$. Sau đó, có $A_8^2 = 8 \cdot 7 = 56$ cách chọn $a, b$. Vì thế, theo quy tắc nhân, số các số có tính chất của bài toán là:
$$
4 \cdot 56 = 224 \text{ (số).}
$$

Chọn A.
- 8.20. Phân tích: Một số tự nhiên nằm trong khoảng từ 3 000 đến 4 000 và chia hết cho 5 và có các chữ số được tạo thành từ các chữ số 1; 2; 3; 4; 5; 6 phải có chữ số hàng đơn vị là 5 và chữ số hàng nghìn là 3. Như vậy các số thoả mãn yêu cầu của bài toán có dạng $\overline{3ab5}$, trong đó $a, b$ là 2 chữ số khác nhau chọn trong các chữ số 1; 2; 4; 6. Số các bộ hai số khác nhau, có sắp thứ tự, lấy ra từ 4 số đó là $A_4^2$.
Chọn B.
- 8.21. Phân tích: Mỗi tam giác cần đếm có 3 định là các điểm được đánh dấu. Đảo lại, mỗi bộ ba điểm được đánh dấu xác định một tam giác. Như vậy, số các tam giác với các điểm được đánh dấu bằng $C_n^3$.
Tương tự, số các underwater với các điểm được đánh dấu bằng $C_n^4$. Suy ra $C_n^3 = C_n^4$, nghĩa là $\frac{n(n-1)(n-2)}{3 \cdot 2 \cdot 1} = \frac{n(n-1)(n-2)(n-3)}{4 \cdot 3 \cdot 2 \cdot 1}$. Điều này dẫn đến $n-3=4$, hay $n=7$.
Chọn C.
---
*117*

- 8.22. Phân tích: Mối thành viên của hội đồng có 3 cách bầu khác nhau. Số thành viên của hội đồng là 5. Như vậy, theo quy tắc nhân thì số cách bầu là $3 \cdot 3 \cdot 3 \cdot 3 \cdot 3 = 3^5$.
Chọn C.
- 8.23. Phân tích: Kí hiệu thứ tự các bài báo cáo là 1, 2, 3, 4, 5. Có 4 phương án xếp báo cáo của đại diện của lớp 10B ngay sau báo cáo đại diện của 10A là:
- Phương án 1: 10A báo cáo 1, 10B báo cáo 2;
- Phương án 2: 10A báo cáo 2, 10B báo cáo 3;
- Phương án 3: 10A báo cáo 3, 10B báo cáo 4;
- Phương án 4: 10A báo cáo 4, 10B báo cáo 5.
Đối với mỗi phương án, ban tổ chức có thể xếp đại diện của các lớp 10C, 10D và 10E theo thứ tự bất kí vào vị trí các báo cáo còn lại. Do đó, với mỗi phương án thì số cách xếp là:
$$
P_3 = 3! = 3 \cdot 2 \cdot 1 = 6 \text{ (cách).}
$$

Như vậy, theo quy tắc cộng thì số cách xếp chương trình là:
$$
6 + 6 + 6 + 6 = 24 \text{ (cách).}
$$

Chọn A.
- 8.24. Phân tích: Do chỉ có 4 đại biểu nữ nên có 2 phương án:
- Phương án 1: uỷ ban gồm 3 nữ và 3 nam;
- Phương án 2: uỷ ban gồm 4 nữ và 2 nam.
Đối với phương án 1: số cách chọn ra 3 người từ 4 đại biểu nữ là:
$$
C_4^3 = \frac{4 \cdot 3 \cdot 2}{3 \cdot 2 \cdot 1} = 4 \text{ (cách).}
$$

Số cách chọn ra 3 người từ 6 đại biểu nam là:
$$
C_6^3 = \frac{6 \cdot 5 \cdot 4}{3 \cdot 2 \cdot 1} = 20 \text{ (cách).}
$$

Như vậy, theo quy tắc nhân thì số cách chọn theo phương án 1 là:
$$
4 \cdot 20 = 80 \text{ (cách).}
$$

---
*118*

Đối với phương án 2: chỉ có duy nhất 1 cách chọn ra 4 người từ 4 đại biểu nữ (nghĩa là cả 4 đại biểu nữ sẽ nằm trong uỷ ban cần lập). Ngoài ra, số cách chọn ra 2 người từ 6 đại biểu nam là:
$$
C_6^2 = \frac{6 \cdot 5}{2 \cdot 1} = 15 \text{ (cách).}
$$

Do đó, có đúng 15 cách chọn theo phương án 2.
Từ đó, theo quy tắc cộng thì số các cách thành lập uỷ ban là:
$$
80 + 15 = 95 \text{ (cách).}
$$

Chọn D.
- 8.25. Phân tích: Trước hết, xét mỗi catch vợ như là một khối. Số cách xếp 3 khối vào 3 vị trí là $P_3 = 3! = 3 \cdot 2 \cdot 1 = 6$. Bây giờ, với mỗi cách xếp như vậy, mỗi catch vợ (của một khối) có thể đổi chỗ cho nhau để có một cách xếp mới. Như vậy, tổng số cách xếp chỗ cho 6 người với yêu cầu của bài toán là:
$$
6 \cdot 2 \cdot 2 \cdot 2 = 48 \text{ (cách).}
$$

Chọn C.
- 8.26. Phân tích: Công thức khai triển của $(1+x)^4$ là:
$$
(1+x)^4 = 1+4x+6x^2+4x^3+x^4.
$$

Do đó, tổng các hệ số của các đơn thức bằng
$$
1+4+6+4+1=16.
$$

Chọn D.
- 8.27. Phân tích: Áp dụng công thức khai triển của $(a+b)^5$, lần lượt cho $a = \sqrt{5}$ và $b = 1$, rồi cho $a = \sqrt{5}$ và $b = -1$, ta có
$$
\begin{aligned} & (\sqrt{5}+1)^5 - (\sqrt{5}-1)^5 \\ &= ((\sqrt{5})^5 + 5(\sqrt{5})^4 + 10(\sqrt{5})^3 + 10(\sqrt{5})^2 + 5\sqrt{5} + 1) \\ & - ((\sqrt{5})^5 - 5(\sqrt{5})^4 + 10(\sqrt{5})^3 - 10(\sqrt{5})^2 + 5\sqrt{5} - 1) \\ &= 10(\sqrt{5})^4 + 20(\sqrt{5})^2 + 2 \\ &= 10 \cdot 25 + 20 \cdot 5 + 2 \\ &= 352. \end{aligned}
$$

Chọn B.
---
*119*

## B – Tự luận

8.28. Có tất cả $5+3=8$ bạn học sinh. Việc xếp 8 bạn học sinh thoả mãn yêu cầu bài toán có thể được thực hiện qua hai công đoạn:
- Công đoạn 1: chọn ra 2 bạn trong số 5 bạn nam để xếp vào hai vị trí ngoài cùng bên trái và ngoài cùng bên phải;
- Công đoạn 2: xếp $8-2=6$ bạn còn lại vào các vị trí giữa hai bạn nam đã xếp.
Đối với công đoạn 1, số cách chọn ra hai người và xếp vào hai vị trí là:
$$
A_5^2 = 5 \cdot 4 = 20 \text{ (cách).}
$$

Đối với công đoạn 2, số cách xếp 6 người vào 6 vị trí còn lại là:
$$
P_6 = 6! = 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 720 \text{ (cách).}
$$

Theo quy tắc nhân, tổng số cách xếp là:
$$
20 \cdot 720 = 14\,400 \text{ (cách).}
$$

8.29. Ta cần phải xếp chỗ cho các thí sinh nam vào 2 hàng và các thí sinh nữ vào 2 hàng, hơn nữa giới tính của các hàng là xen kẽ nhau. Như vậy, nếu đánh số các hàng từ trên xuống là 1, 2, 3 và 4 thì người ta có 2 phương án:
- Phương án 1: xếp các thí sinh nam vào các hàng 1 và 3 còn các học thí sinh nữ vào các hàng 2 và 4;
- Phương án 2: xếp các thí sinh nam vào các hàng 2 và 4 còn các thí sinh nữ vào các hàng 1 và 3.
Đối với phương án 1, người ta có thể tiến hành qua 2 công đoạn:
- Công đoạn 1: xếp 10 thí sinh nam vào 10 chỗ ngồi thuộc các hàng 1 và 3;
- Công đoạn 2: xếp 10 thí sinh nữ vào 10 chỗ ngồi thuộc các hàng 2 và 4.
Với công đoạn 1, người ta có thể xếp 10 thí sinh nam vào 10 chỗ theo một thứ tự bất kì. Số cách xếp là:
$$
P_{10} = 10! = 10 \cdot 9 \cdots 1 = 3\,628\,800 \text{ (cách).}
$$

Tương tự, với công đoạn 2, người ta có thể xếp 10 thí sinh nữ vào 10 chỗ theo một thứ tự bất kì và số cách xếp là:
$$
P_{10} = 10! = 10 \cdot 9 \cdots 1 = 3\,628\,800 \text{ (cách).}
$$

---
*120*

Suy ra, theo quy tắc nhân, số cách xếp theo phương án 1 là:
$$
P_{10} \cdot P_{10} = 10! \cdot 10! = 3\,628\,800 \cdot 3\,628\,800 = 13\,168\,189\,440\,000 \text{ (cách).}
$$

Tương tự, số cách sắp xếp theo phương án 2 cũng là:
$$
P_{10} \cdot P_{10} = 10! \cdot 10! = 3\,628\,800 \cdot 3\,628\,800 = 13\,168\,189\,440\,000 \text{ (cách).}
$$

Như vậy, theo quy tắc cộng thì số các cách xếp là:
$$
2 \cdot P_{10} \cdot P_{10} = 2 \cdot 10! \cdot 10! = 2 \cdot 13\,168\,189\,440\,000 = 26\,336\,378\,880\,000 \text{ (cách).}
$$

- 8.30. Lưu ý rằng 5 con vật lớn nhất phải được nhốt vào các chuồng phù hợp với kích cỡ của chúng. Số chuồng như vậy là $10 - 3 = 7$. Để nhốt các con vật thì vị giám đốc có thể tiến hành qua 2 công đoạn như sau:
- Công đoạn 1: nhốt 5 con vật lớn nhất vào 5 trong 7 cái chuồng phù hợp với chúng;
- Công đoạn 2: nhốt 5 con vật còn lại vào 5 cái chuồng còn lại.
Số cách thực hiện công đoạn 1 bằng số cách lấy ra 5 phần tử có thứ tự từ một tập hợp có 7 phần tử, nghĩa là bằng
$$
A_{7}^{5} = 7 \cdot 6 \cdot 5 \cdot 4 \cdot 3 = 2\,520 \text{ (cách).}
$$

Số cách thực hiện công đoạn 2 bằng số các hoán vị của 5 phần tử, nghĩa là bằng
$$
P_{5} = 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120 \text{ (cách).}
$$

Như vậy, theo quy tắc nhân thì số cách nhốt là:
$$
2\,520 \cdot 120 = 302\,400 \text{ (cách).}
$$

- 8.31. a) Để tiện hình dung, ta đánh số các chiếc ghế từ trái qua phải 1, 2, 3, 4, 5, 6.
<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr></table>
Để các bạn nam, nữ ngồi xen kẽ thì có hai phương án:
- Phương án 1: các bạn nữ ngồi các ghế 1, 3 và 5, các bạn nam ngồi các ghế 2, 4 và 6;
- Phương án 2: các bạn nữ ngồi các ghế 2, 4 và 6, các bạn nam ngồi các ghế 1, 3 và 5;
Ta hãy đếm số cách ngồi theo từng phương án. Với mỗi phương án, mỗi cách ngồi có được thực hiện qua 2 công đoạn:
- Công đoạn 1: xếp chỗ cho các bạn nữ;
---
*121*

- Công đoạn 2: xếp chỗ cho các bạn nam.
Số cách xếp chỗ cho 3 bạn nữ vào 3 chỗ ngồi chính là số hoán vị của 3, nghĩa là:
$$
P_3 = 3 \cdot 2 \cdot 1 = 6 \text{ (cách).}
$$

Tương tự, số cách xếp chỗ cho 3 bạn nam vào 3 chỗ ngồi là:
$$
P_3 = 3 \cdot 2 \cdot 1 = 6 \text{ (cách).}
$$

Vì vậy, theo quy tắc nhân, số cách xếp chỗ ngồi của mỗi phương án là:
$$
6 \cdot 6 = 36 \text{ (cách).}
$$

Như vậy, theo quy tắc cộng thì tổng số các cách xếp chỗ là:
$$
36 + 36 = 72 \text{ (cách).}
$$

b) Để xếp các bạn nữ ngồi liên tiếp nhau, ta có 4 phương án:
- Phương án 1: các bạn nữ ngồi các ghế 1, 2 và 3;
- Phương án 2: các bạn nữ ngồi các ghế 2, 3 và 4;
- Phương án 3: các bạn nữ ngồi các ghế 3, 4 và 5;
- Phương án 4: các bạn nữ ngồi các ghế 4, 5 và 6.
Với mỗi phương án, việc xếp chỗ cho nhóm bạn có thể được thực hiện qua hai công đoạn:
- Công đoạn 1: xếp chỗ cho các bạn nữ;
- Công đoạn 2: xếp chỗ cho các bạn nam.
Tương tự như a), số cách xếp chỗ cho 3 bạn nữ vào 3 chỗ ngồi và số cách xếp chỗ cho 3 bạn nam vào 3 chỗ ngồi đều bằng 6. Do đó, số cách xếp chỗ theo mỗi phương án đều là 36. Vì vậy, theo quy tắc cộng, tổng số các cách ngồi là:
$$
36 + 36 + 36 + 36 = 144 \text{ (cách).}
$$

8.32. Giả sử nhóm bạn gồm $n$ người. Số các catch song ca chính là số các cách chọn ra 2 người từ $n$ người đó, nghĩa là bằng $C_n^2 = \frac{n(n-1)}{2}$. Mỗi catch song ca hát với nhau trong đúng 2 phút nên tổng thời gian hát, tính theo phút là:
$$
2 \cdot \frac{n(n-1)}{2} = n(n-1).
$$

Suy ra $n(n-1) = 30$, hay $(n+5)(n-6) = 0$. Từ đó suy ra $n = 6$.
Vậy, nhóm bạn có 6 người.
---
*122*

- 8.33. Tổng số chấm điểm trong hình là 18. Mỗi tam giác cần đếm được tạo ra bằng cách lấy ra 3 điểm không thẳng hàng. Để đếm số các tam giác ta lấy số các cách lấy ra 3 điểm từ 18 điểm trừ đi số các cách lấy ra 3 điểm thẳng hàng từ 18 điểm.
Số các cách chọn 3 điểm từ 18 điểm là:
$$
C_{18}^{3} = \frac{18!}{3! 15!} = 816 \text{ (cách).}
$$

Ba điểm thẳng hàng nếu chúng nằm trên cùng một cạnh. Số điểm của mỗi cạnh là 7. Do đó, số cách lấy ra 3 điểm trên mỗi cạnh là:
$$
C_{7}^{3} = \frac{7 \cdot 6 \cdot 5}{3 \cdot 2 \cdot 1} = 35 \text{ (cách).}
$$

Như vậy, theo quy tắc cộng thì số các cách chọn ra 3 điểm thẳng hàng từ 18 điểm là:
$$
35 + 35 + 35 = 105 \text{ (cách).}
$$

Suy ra số các tam giác cần tìm là:
$$
816 - 105 = 711 \text{ (tam giác).}
$$

- 8.34. Trong hình đã cho, mỗi hình chữ nhật được tạo thành từ giao điểm của 2 đường thẳng của họ các đường thẳng nằm ngang và 2 đường thẳng của họ các đường thẳng nằm dọc. Số cách chọn ra 2 đường thẳng từ 6 đường thẳng nằm ngang là:
$$
C_{6}^{2} = \frac{6 \cdot 5}{2 \cdot 1} = 15 \text{ (cách).}
$$

Tương tự, số cách chọn ra 2 đường thẳng nằm dọc cũng là $C_6^2 = 15$ cách. Vì vậy, theo quy tắc nhân thì số hình chữ nhật được tạo ra là:
$$
15 \cdot 15 = 225 \text{ (hình).}
$$

- 8.35. a) Từ "NGHI" có 4 chữ cái khác nhau là "N, G, H, I". Số cách sắp xếp chúng theo yêu cầu bằng số các hoán vị của 4 chữ cái, nghĩa là $P_4 = 4 \cdot 3 \cdot 2 \cdot 1 = 24$ (từ).
b) Từ "NGHIÊN" có 6 chữ cái, trong đó có 2 chữ cái giống nhau là "N, N". Việc xếp các chữ cái "N, G, H, I, Ê, N" của từ "NGHIÊN" theo yêu cầu giống như việc bỏ các chữ cái "N, G, H, I, Ê, N" vào 6 hộp, mỗi hộp có 1 chữ cái:
---
*123*

Việc bỏ các chữ cái "N, G, H, I, Ê, N" vào 6 chiếc hộp có thể thực hiện qua 2 công đoạn.
- Công đoạn 1: chọn 2 chiếc hộp trong 6 chiếc hộp rồi bỏ 2 chữ cái N, N vào 2 chiếc hộp đó;
- Công đoạn 2: bỏ các chữ cái G, H, I, Ê vào 4 chiếc hộp còn lại;
Số cách thực hiện công đoạn 1 bằng số các cách chọn 2 hộp từ 6 hộp, do đó bằng $C_6^2$. Số cách thực hiện công đoạn 2 bằng số các hoán vị của 4 chữ cái, do đó bằng $P_4$. Như vậy, theo quy tắc nhân thì số dãy kí tự được tạo thành là:
$$
C_6^2 \cdot P_4 = 15 \cdot 24 = 360 \text{ (từ).}
$$

c) Tương tự như b). Từ "NGHIÊNG" có 7 chữ cái, "N, G, H, I, Ê, N, G", trong đó có các chữ cái giống nhau là "N, N" và "G, G".
Việc xếp các chữ cái "N, G, H, I, Ê, N, G" của từ "NGHIÊNG" thành một dãy kí tự có 7 chữ cái giống như việc bỏ các chữ cái "N, G, H, I, Ê, N, G" vào 7 hộp (có thứ tự).
Việc bỏ các chữ cái "N, G, H, I, Ê, N, G" vào 7 cái hộp có thể thực hiện qua 2 công đoạn.
- Công đoạn 1: chọn 2 cái hộp trong 7 cái hộp rồi bỏ các chữ cái N, N vào 2 chiếc hộp đó;
- Công đoạn 2: chọn 2 cái hộp trong 5 cái hộp còn lại rồi bỏ các chữ cái G, G vào 2 chiếc hộp đó;
- Công đoạn 3: bỏ các chữ cái G, I, Ê vào 3 chiếc hộp còn lại.
Số cách thực hiện công đoạn 1 bằng số cách chọn 2 hộp từ 7 hộp, nghĩa là bằng $C_7^2$. Số cách thực hiện công đoạn 2 bằng số cách chọn 2 hộp từ 5 hộp, nghĩa là bằng $C_5^2$. Số cách thực hiện công đoạn 3 bằng số các hoán vị của 3, nghĩa là bằng $P_3$. Như vậy, theo quy tắc nhân thì số dãy kí tự được tạo thành là:
$$
C_7^2 \cdot C_5^2 \cdot P_3 = \frac{7 \cdot 6}{2 \cdot 1} \cdot \frac{5 \cdot 4}{2 \cdot 1} \cdot 3 \cdot 2 \cdot 1 = 21 \cdot 10 \cdot 6 = 1260 \text{ (từ).}
$$

8.36. Áp dụng công thức khai triển của $(a + b)^5$ lần lượt với $a = \sqrt{3}$ và $b = \sqrt{2}$, rồi $a = \sqrt{3}$ và $b = -\sqrt{2}$, ta có
$$
(\sqrt{3} + \sqrt{2})^5 - (\sqrt{3} - \sqrt{2})^5
$$

---
*124*

$$
\begin{align*} &= \left( (\sqrt{3})^5 + 5(\sqrt{3})^4 \cdot \sqrt{2} + 10(\sqrt{3})^3 \cdot (\sqrt{2})^2 + 10(\sqrt{3})^2 \cdot (\sqrt{2})^3 + 5\sqrt{3} \cdot (\sqrt{2})^4 + (\sqrt{2})^5 \right) \\ &\quad - \left( (\sqrt{3})^5 - 5(\sqrt{3})^4 \cdot \sqrt{2} + 10(\sqrt{3})^3 \cdot (\sqrt{2})^2 - 10(\sqrt{3})^2 \cdot (\sqrt{2})^3 + 5\sqrt{3} \cdot (\sqrt{2})^4 - (\sqrt{2})^5 \right) \\ &= 10(\sqrt{3})^4 \cdot \sqrt{2} + 20(\sqrt{3})^2 \cdot (\sqrt{2})^3 + 2(\sqrt{2})^5 \\ &= 10 \cdot 9 \cdot \sqrt{2} + 20 \cdot 3 \cdot 2\sqrt{2} + 2 \cdot 4\sqrt{2} \\ &= 218\sqrt{2}. \end{align*}
$$

8.37. Áp dụng công thức khai triển của $(a + b)^5$ cho $a = x^2, b = \frac{r}{x}$ ta được:
$$
\begin{align*} & \left( x^2 + \frac{r}{x} \right)^5 \\ &= (x^2)^5 + 5(x^2)^4 \cdot \frac{r}{x} + 10(x^2)^3 \cdot \left(\frac{r}{x}\right)^2 + 10(x^2)^2 \cdot \left(\frac{r}{x}\right)^3 + 5x^2 \cdot \left(\frac{r}{x}\right)^4 + \left(\frac{r}{x}\right)^5 \\ &= x^{10} + 5rx^7 + 10r^2x^4 + 10r^3x + \frac{5r^4}{x^2} + \frac{r^5}{x^5}. \end{align*}
$$

Do vậy, $10r^3 = 640$, hay $r^3 = 64$, suy ra $r = 4$.
KẾT NỐI TRI THỨC VỚI CUỘC SỐNG
---
*125*

CHƯƠNG IX – TÍNH XÁC SUẤT THEO ĐỊNH NGHĨA CỔ ĐIỂN
## BÀI 26.

## BIẾN CỐ VÀ ĐỊNH NGHĨA CỔ ĐIỂN CỦA XÁC SUẤT

- 9.1. a) Không gian mẫu $\Omega = \{(a, b), 1 \le a, b \le 6\}$, trong đó $a, b$ tương ứng là số chấm xuất hiện ở lần gieo thứ nhất và thứ hai.
b) $A = \{(2, 6); (3, 5); (3, 6); (4, 4); (4, 5); (4, 6); (5, 3); (5, 4); (5, 5); (5, 6); (6, 2); (6, 3); (6, 4); (6, 5); (6, 6)\}$.
$\bar{A} = \{(1, 1); (1, 2); (1, 3); (1, 4); (1, 5); (1, 6); (2, 1); (2, 2); (2, 3); (2, 4); (2, 5); (3, 1); (3, 2); (3, 3); (3, 4); (4, 1); (4, 2); (4, 3); (5, 1); (5, 2); (6, 1)\}$.
- 9.2. a) $\Omega = \{(1, A); (2, A); (3, A); (4, A); (5, A); (6, A); (1, B); (2, B); (3, B); (4, B); (5, B); (6, B); (1, C); (2, C); (3, C); (4, C); (5, C); (6, C); (1, D); (2, D); (3, D); (4, D); (5, D); (6, D)\}$.
b) $E = \{(6, A); (6, B); (6, C); (6, D)\}$.
$\bar{E} = \{(1, A); (2, A); (3, A); (4, A); (5, A); (1, B); (2, B); (3, B); (4, B); (5, B); (1, C); (2, C); (3, C); (4, C); (5, C); (1, D); (2, D); (3, D); (4, D); (5, D)\}$.
$F = \{(5, A); (5, B); (5, C); (5, D); (1, A); (2, A); (3, A); (4, A); (6, A)\}$.
$\bar{F} = \{(1, B); (2, B); (3, B); (4, B); (6, B); (1, C); (2, C); (3, C); (4, C); (6, C); (1, D); (2, D); (3, D); (4, D); (6, D)\}$.
- 9.3. a) $\Omega = \{(1, 1); (1, 2); (1, 3); (1, 4); (1, 5); (2, 1); (2, 2); (2, 3); (2, 4); (2, 5); (3, 1); (3, 2); (3, 3); (3, 4); (3, 5); (4, 1); (4, 2); (4, 3); (4, 4); (4, 5)\}$.
b) $A = \{(1, 1); (2, 2); (3, 3); (4, 4)\}$.
$\bar{A} = \{(1, 2); (1, 3); (1, 4); (1, 5); (2, 1); (2, 3); (2, 4); (2, 5); (3, 1); (3, 2); (3, 4); (3, 5); (4, 1); (4, 2); (4, 3); (4, 5)\}$.
$B = \{(1, 3); (3, 1); (2, 4); (4, 2); (3, 5)\}$.
$\bar{B} = \{(1, 1); (1, 2); (1, 4); (1, 5); (2, 1); (2, 2); (2, 3); (2, 5); (3, 2); (3, 3); (3, 4); (4, 1); (4, 3); (4, 4); (4, 5)\}$.
$C = \{(1, 3); (1, 4); (1, 5); (2, 4); (2, 5); (3, 1); (3, 5); (4, 1); (4, 2)\}$.
$\bar{C} = \{(1, 1); (1, 2); (2, 1); (2, 2); (2, 3); (3, 2); (3, 3); (3, 4); (4, 3); (4, 4); (4, 5)\}$.
---
*126*

- 9.4. $\Omega = \{(N, 1); (N, 2); (N, 3); (N, 4); (N, 5); (N, 6); (S, 1); (S, 2); (S, 3); (S, 4); (S, 5); (S, 6)\}$, $n(\Omega) = 12$.
$$
A = \{(S, 1); (S, 2); (S, 3); (S, 4); (S, 5); (S, 6); (N, 5)\}, n(A) = 7.
$$

$$
\text{Vậy } P(A) = \frac{7}{12} \approx 0,583.
$$

- 9.5. $\Omega = \{(a; b), 1 \le a \le 12, 1 \le b \le 6\}$, $n(\Omega) = 12 \cdot 6 = 72$.
$$
\text{a) } A = \{(5; 5)\}, n(A) = 1, P(A) = \frac{1}{72}.
$$

$$
\text{b) } B = \{(1, 5); (2, 4); (3, 3); (4, 2); (5, 1)\}, n(B) = 5, P(B) = \frac{5}{72}.
$$

- 9.6. $\Omega = \{(a, b, c), 1 \le a \le 5; 1 \le b \le 6; 1 \le c \le 7\}$, $n(\Omega) = 5 \cdot 6 \cdot 7 = 210$.
$$
A = \{(2, 6, 7); (3, 6, 6); (3, 5, 7); (4, 6, 5); (4, 5, 6); (4, 4, 7); (5, 3, 7); (5, 4, 6); (5, 5, 5); (5, 6, 4)\}, n(A) = 10.
$$

$$
\text{Từ đó } P(A) = \frac{10}{210} = \frac{1}{21}.
$$

## BÀI 27. THỰC HÀNH TÍNH XÁC SUẤT THEO ĐỊNH NGHĨA CỔ ĐIỂN

- 9.7. Ta có $2x + y = 50 \Rightarrow y = 50 - 2x$.
Sau một tiếng, trong quán có $50 - (y - 6) + 2x - 5 = 51 + 2x - y$ người, trong đó có $2x - 5 + y$ là nữ. vậy ta có
$$
\frac{2x - 5 + y}{51 + 2x - y} = \frac{9}{13} \Leftrightarrow 8x + 22y = 524 \Leftrightarrow 4x + 11y = 262.
$$

$$
\text{Suy ra } 4x + 11(50 - 2x) = 262 \Leftrightarrow 18x = 288 \Leftrightarrow x = 16 \Rightarrow y = 18.
$$

- 9.8. $n(\Omega) = C_{40}^2 = 780$. Gọi A là biến cố đang xét.
Lớp có $40 - 16 = 24$ nữ, trong đó có $24 - 2 = 22$ em không thuận tay trái.
Trong lớp có 3 em nam thuận tay trái. Do đó $n(A) = 22 \cdot 3 = 66$.
$$
\text{Vậy } P(A) = \frac{66}{780} = \frac{11}{130}.
$$

---
*127*

9.9. a) Kí hiệu Đ, X, V tương ứng là viên bi màu đỏ, xanh, vàng.
$$
\Omega = \{\text{ĐXĐ}; \text{ĐXX}; \text{ĐVĐ}; \text{ĐVX}; \text{XXĐ}; \text{XXX}; \text{XVĐ}; \text{XVX}; \text{VXĐ}; \text{VXX}; \text{VVĐ}; \text{VVX}\}.
$$

$$
n(\Omega) = 12.
$$

b) Gọi A là biến cố đang xét. Biến cố đối của A là $\bar{A}$: “Trong ba viên bi không có viên bi màu đỏ”.
$$
\bar{A} = \{\text{XXX}; \text{XVX}; \text{VXX}; \text{VVX}\}, n(\bar{A}) = 4. \text{Vậy } P(\bar{A}) = \frac{4}{12} = \frac{1}{3}.
$$

$$
\text{Do đó } P(A) = 1 - P(\bar{A}) = 1 - \frac{1}{3} = \frac{2}{3}.
$$

9.10. $\Omega = \{(a, b, c)\}$, trong đó $a \in \{1; 2; 3\}$, $b \in \{2; 4; 6; 8\}$, $c \in \{1; 3; 5; 7; 9; 11\}$,
$$
n(\Omega) = 3 \cdot 4 \cdot 6 = 72.
$$

$$
A = \{(a, b, c), a + b + c \le 1\}.
$$

$$
\text{Vậy } A = \{(2, b, c)\}, \text{ trong đó } b \in \{2; 4; 6; 8\}, c \in \{1; 3; 5; 7; 9; 11\}, n(A) = 1 \cdot 4 \cdot 6 = 24.
$$

$$
\text{Vậy } P(A) = \frac{24}{72} = \frac{1}{3}.
$$

9.11. a) So đồ hình cây:
$$
\text{b) } \Omega = \{\text{AA}; \text{AB}; \text{AC}; \text{BA}; \text{BB}; \text{BC}; \text{CA}; \text{CB}; \text{CC}\}.
$$

$$
E = \{\text{AA}; \text{BB}; \text{CC}\}. \text{Vậy } P(E) = \frac{3}{9} = \frac{1}{3}.
$$

$$
F = \{\text{AA}; \text{AB}; \text{BA}; \text{BB}\}. \text{Vậy } P(F) = \frac{4}{9}.
$$

---
*128*

9.12.
b) $\Omega = \{AAAA; AAAB; AABA; AABB; ABAA; ABAB; ABBA; ABBB; BAAA; BAAB; BABA; BABB; BBAA; BBAB; BBBA; BBBB\}$.
$$
n(\Omega) = 16.
$$

- E: “Tất cả đều vào một quán”. $E = \{AAAA; BBBB\}$, $n(E) = 2$, $P(E) = \frac{2}{16} = \frac{1}{8}$.
- F: “Mối quán có đúng hai bạn vào”. $F = \{AABB; ABAB; ABBA; BAAB; BABA; BBAA\}$, $n(F) = 6$, $P(F) = \frac{6}{16} = \frac{3}{8}$.
- G: “Quán A có ba bạn vào, quán B có một bạn vào”.
$$
G = \{AAAB; AABA; ABAA; BAAA\}, n(G) = 4, P(G) = \frac{4}{16} = \frac{1}{4}.
$$

- K: “Một quán có ba bạn vào, quán kia có một bạn vào”, $P(K) = \frac{1}{4} + \frac{1}{4} = \frac{1}{2}$.
## BÀI TẬP CUỐI CHƯƠNG IX

## A – Trắc nghiệm

<table><tr><td>9.13a. A</td><td>9.13b. B</td><td>9.13c. B</td><td>9.13d. D</td><td>9.14. A</td></tr><tr><td>9.15a. C</td><td>9.15b. B</td><td>9.16. A</td><td>9.17a. B</td><td>9.17b. D</td></tr><tr><td>9.18. D</td><td>9.19. A</td><td>9.20. C</td><td>9.21. D</td><td>9.22. A</td></tr><tr><td>9.23a. C</td><td>9.23b. B</td><td>9.23c. D</td><td></td><td></td></tr></table>
## B – Tự luận

9.24. $\Omega = \{(a, b, c)\}$ với $a, b, c$ là các số tự nhiên phân biệt và $1 \le a, b, c \le 6$, $n(\Omega) = 6^3 = 216$.
---
*129*

Gọi A là biến cố: “Tổng số chấm xuất hiện trên ba con xúc xắc bằng 7”.
$$
A = \{(a, b, c): a + b + c = 7\}.
$$

(1, 1, 5) có 3 hoán vị; (1, 2, 4) có 6 hoán vị; (1, 3, 3) có 3 hoán vị; (2, 2, 3) có 3 hoán vị.
$$
\text{Vậy } n(A) = 3 + 6 + 3 + 3 = 15. \text{ Do đó } P(A) = \frac{15}{6^3} = \frac{5}{72}.
$$

9.25. Kí hiệu A là kem xoài, B là kem sô cô la và C là kem sữa.
$$
\Omega = \{AAA; BBB; CCC; ABC; ABB; ACC; BCC; BAA; CAA; CBB\}, n(\Omega) = 10.
$$

Gọi E là biến cố: “Ba cốc kem chọn thuộc hai loại”, $E = \{ABB; ACC; BCC; BAA; CAA; CBB\}$. $n(E) = 6$. Vì vậy $P(E) = \frac{6}{10} = 0,6$.
9.26. $n(\Omega) = 6! = 720$. Gọi E là biến cố: “Hai thầy trò ngồi cạnh nhau”.
Công đoạn 1: Xếp hai thầy trò ngồi cạnh nhau: (1, 2); (2, 1); (2, 3); (3, 2); (3, 4); (4, 3); (4, 5); (5, 4); (5, 6); (6, 5). Có 10 cách xếp.
Công đoạn 2: Xếp 4 đại biểu còn lại. Có $4! = 24$ cách xếp.
Theo quy tắc nhân, ta có $10 \cdot 24 = 240$ cách xếp hai thầy trò ngồi cạnh nhau.
$$
\text{Vậy } n(E) = 240. \text{ Từ đó } P(E) = \frac{240}{720} = \frac{1}{3}.
$$

9.27. Mỗi cách xếp chỗ ngồi quanh bàn tròn là một phần tử của không gian mẫu.
Giả sử 6 chiếc ghế quanh bàn tròn được đánh số là 1, 2, ..., 6 và $x_i$ kí hiệu là người ngồi ở ghế mang số $i$. Khi đó mỗi cách xếp 6 người này ($x_1, x_2, x_3, x_4, x_5, x_6$) cho ta một hoán vị của tập hợp 6 người. Có tất cả $6!$ cách xếp chỗ ngồi cho họ.
Vì ngồi xung quanh một chiếc bàn tròn nên 6 cách xếp sau đây được xem là giống nhau. Macro dù số ghế họ ngồi có thay đổi nhưng vị trí tương đối giữa 6 người đó là không thay đổi.
$$
(x_1, x_2, x_3, x_4, x_5, x_6); (x_2, x_3, x_4, x_5, x_6, x_1); (x_3, x_4, x_5, x_6, x_1, x_2);
$$

$$
(x_4, x_5, x_6, x_1, x_2, x_3); (x_5, x_6, x_1, x_2, x_3, x_4); (x_6, x_1, x_2, x_3, x_4, x_5).
$$

$$
\text{Vậy chỉ có } \frac{6!}{6} = 5! = 120 \text{ cách xếp. Do đó } n(\Omega) = 120.
$$

---
*130*

b) Gọi $E$ là biến cố: “Hai ông bà An ngồi cạnh nhau”. Ta hãy tính xem có bao nhiêu cách xếp trong đó hai ông bà An ngồi cạnh nhau. Ta coi hai ông bà An ngồi chung một ghế. Như vậy có $(5-1)! = 4! = 24$ cách xếp. Vì hai ông bà An có thể đổi chỗ cho nhau nên có $24 \cdot 2 = 48$ cách xếp để hai ông bà An ngồi cạnh nhau.
$$
\text{Vậy } n(E) = 48. \text{ Từ đó } P(E) = \frac{48}{120} = \frac{2}{5} = 0,4.
$$

9.28. $n(\Omega) = C_{12}^6 = 924$. Gọi $E$ là biến cố: “Chọn được 3 quả trắng, 2 quả đỏ và 1 quả đen.”
Chọn 3 quả cầu trắng từ 6 quả cầu trắng, có $C_6^3 = 20$ cách chọn;
Chọn 2 quả cầu đỏ từ 4 quả cầu đỏ, có $C_4^2 = 6$ cách chọn;
Chọn 1 quả cầu đen từ 2 quả cầu đen, có 2 cách chọn.
$$
\text{Vậy } n(E) = 20 \cdot 6 \cdot 2 = 240. \text{ Do đó } P(E) = \frac{240}{924} = \frac{20}{77}.
$$

KẾT NỐI TRI THỨC VỚI CUỘC SỐNG
---
*131*

BÀI TẬP ÔN TẬP CUỐI NĂM
- 1. a) + Mệnh đề $P \Rightarrow Q$: Nếu phương trình bậc hai $ax^2 + bx + c = 0$ có hai nghiệm phân biệt thì nó có biệt thức $\Delta = b^2 - 4ac > 0$. Mệnh đề này đúng.
+ Mệnh đề $Q \Rightarrow P$: Nếu phương trình bậc hai $ax^2 + bx + c = 0$ có biệt thức $\Delta = b^2 - 4ac > 0$ thì nó có hai nghiệm phân biệt. Mệnh đề này đúng.
+ Mệnh đề $P \Leftrightarrow Q$: Phương trình bậc hai $ax^2 + bx + c = 0$ có hai nghiệm phân biệt khi và chỉ khi nó có biệt thức $\Delta = b^2 - 4ac > 0$. Mệnh đề này đúng.
+ Mệnh đề $\overline{P} \Rightarrow \overline{Q}$: Nếu phương trình bậc hai $ax^2 + bx + c = 0$ không có hai nghiệm phân biệt thì nó có biệt thức $\Delta = b^2 - 4ac \le 0$. Mệnh đề này đúng.
b) + Phương trình bậc hai $ax^2 + bx + c = 0$ có hai nghiệm phân biệt là điều kiện đủ để nó có biệt thức $\Delta = b^2 - 4ac > 0$.
+ Phương trình bậc hai $ax^2 + bx + c = 0$ có biệt thức $\Delta = b^2 - 4ac > 0$ là điều kiện cần để nó có hai nghiệm phân biệt.
c) Các phương trình bậc hai $ax^2 + bx + c = 0$ có hệ số $a$ và $c$ trái dấu thì luôn có hai nghiệm trái dấu. Vì thế $Y \subset X$.
- 2. a) Bước 1: Trục Oy có phương trình $x = 0$ và điểm $(1; 0)$ thoả mãn $1 > 0$. Do đó miền nghiệm của bất phương trình $x \ge 0$ là half mặt phẳng bờ Oy chứa điểm $(1; 0)$ (miền không bị gạch).
Bước 2: Trục Ox có phương trình $y = 0$ và điểm $(0; 1)$ thoả mãn $1 > 0$. Do đó miền nghiệm của bất phương trình $y \ge 0$ là half mặt phẳng bờ Ox chứa điểm $(0; 1)$ (miền không bị gạch).
Bước 3: Vẽ đường thẳng $d_1$: $3x - 2y = -6$. Lấy điểm $O(0; 0)$ không thuộc $d_1$ và thay $x = 0, y = 0$ vào biểu thức $3x - 2y$ ta được: $3 \cdot 0 - 2 \cdot 0 = 0 > -6$. Do đó miền nghiệm của bất phương trình $3x - 2y \ge -6$ là half mặt phẳng bờ $d_1$ chứa điểm $O(0; 0)$ (miền không bị gạch).
Bước 4: Vẽ đường thẳng $d_2$: $2x + y = 10$ và điểm $O(0; 0)$ thoả mãn $2 \cdot 0 + 0 = 0 < 10$. Do đó miền nghiệm của bất phương trình $2x + y \le 10$ là half mặt phẳng bờ $d_2$ chứa điểm $O(0; 0)$ (miền không bị gạch).
Vậy miền nghiệm $D$ của hệ là miền tư giác OABC (miền không bị gạch), trong đó $A(0; 3), B(2; 6), C(5; 0)$, như hình vẽ sau:
---
*132*

b) Ta có $F(0;0) = 2 \cdot 0 + 3 \cdot 0 = 0$; $F(0;3) = 2 \cdot 0 + 3 \cdot 3 = 9$;
$$
F(2;6) = 2 \cdot 2 + 3 \cdot 6 = 22; F(5;0) = 2 \cdot 5 + 3 \cdot 0 = 10.
$$

Vậy giá trị lớn nhất và giá trị nhỏ nhất của biểu thức $F(x,y) = 2x + 3y$ trên miền $D$ lần lượt là 22 và 0.
- 3. a) Parabol có định là $l(1; 4)$ nên có phương trình dạng $y = a(x - 1)^2 + 4$.
Vì điểm $A(2; 3)$ thuộc parabol nên ta có
$$
3 = a(2 - 1)^2 + 4 = a + 4 \Rightarrow a = -1.
$$

Vậy tam thức bậc hai cần tìm là $f(x) = -x^2 + 2x + 3$.
$$
\text{Từ đó } a = -1; b = 2; c = 3.
$$

b) Ta có $a = -1 < 0$ nên parabol quay bề lõm xuống dưới. Đỉnh $l(1; 4)$. Trục đối xứng $x = 1$. Giao điểm của parabol với trục Oy là $(0; 3)$.úp điểm đối xứng với điểm $(0; 3)$ qua trục đối xứng $x = 1$ là $(2; 3)$. Giao điểm của parabol với trục Ox là $(-1; 0)$ và $(3; 0)$.
c) Hàm số đồng biến trên khoảng $(-\infty; 1)$, hàm số nghịch biến trên khoảng $(1; +\infty)$.
Tập giá trị của hàm số là $(-\infty; 4]$.
d) Xét bất phương trình $\frac{f(x)}{x-2} \ge 0$, hay $\frac{-x^2 + 2x + 3}{x-2} \ge 0$.
$f(x) = -x^2 + 2x + 3$ có $\Delta' = 4 > 0$ và $a = -1 < 0$, $f(x)$ có hai nghiệm phân biệt $x_1 = -1$ và $x_2 = 3$. Do đó $f(x) > 0$ với mọi $x \in (-1; 3)$ và $f(x) < 0$ với mọi $x \in (-\infty; -1) \cup (3; +\infty)$.
---
*133*

Ta có bảng xét dấu:
<table><tr><td>x</td><td>-∞</td><td>-1</td><td>2</td><td>3</td><td>+∞</td></tr><tr><td>f(x)</td><td>-</td><td>0</td><td>+</td><td>|</td><td>0</td><td>-</td></tr><tr><td>x - 2</td><td>-</td><td>|</td><td>-</td><td>0</td><td>+</td><td>|</td><td>+</td></tr><tr><td>f(x) / (x - 2)</td><td>+</td><td>0</td><td>-</td><td>||</td><td>+</td><td>0</td><td>-</td></tr></table>
Vậy tập nghiệm của bất phương trình đã cho là $S = (-\infty; -1] \cup (2; 3]$.
- 4. a) Phương trình chuyển động của quả bóng chày là:
$$
y = \frac{-9,8}{2.35^2 \cdot \cos^2 45^\circ} x^2 + x \tan 45^\circ + 1 = \frac{-1}{125} x^2 + x + 1.
$$

b) Quả bóng chày đạt độ cao lớn nhất tức là hàm số $y = \frac{-1}{125}x^2 + x + 1$ đạt giá trị lớn nhất. Hàm số đạt giá trị lớn nhất tại $x = -\frac{b}{2a} = 62,5$, khi đó $y(62,5) = 32,25$.
Vậy độ cao cực đại của quả bóng chày là 32,25 m.
c) Xét $y = \frac{-1}{125}x^2 + x + 1 = 0 \Leftrightarrow x \approx 126$ hoặc $x \approx -1$ (loại). vậy tầm xa của quả bóng chày là khoảng 126 m.
d) Quả bóng chày không bị bay qua hàng rào khi độ cao của quả bóng chày nhỏ hơn độ cao của hàng rào là 4.
$$
\text{Xét } y < 4 \Leftrightarrow \frac{-1}{125}x^2 + x + 1 < 4 \Leftrightarrow x^2 - 125x + 375 > 0 \Leftrightarrow x < 3 \text{ hoặc } x > 122.
$$

Vậy quả bóng chày không bị bay qua hàng rào khi được đánh đi ở vị trí cách hàng rào 125 m.
- 5. a) Công thức biểu diễn doanh thu $R$ là:
$$
R(x) = (21\,000 - 150x)x = -150x^2 + 21\,000x \text{ (nghìn đồng).}
$$

Miền xác định của hàm số $R(x)$ là $D = [0; 140]$.
b) $R(x)$ đạt cực đại tại $x = -\frac{b}{2a} = 70$, khi đó $R(70) = 735\,000$.
---
*134*

Vậy công ty bán với giá 70 nghìn đồng mỗi chiếc thì doanh thu đạt cực đại là 735 triệu đồng. Số áo phông bán được trong trường hợp đó là:
$$
n = 21\,000 - 150 \cdot 70 = 10\,500 \text{ (chiếc).}
$$

c) Đổi: $675$ triệu đồng $= 675\,000$ nghìn đồng.
Xét bất phương trình $-150x^2 + 21\,000x \ge 675\,000$
$$
\Leftrightarrow -150x^2 + 21\,000x - 675\,000 \ge 0 \Leftrightarrow 50 \le x \le 90.
$$

Vậy với giá bán từ 50 nghìn đồng đến 90 nghìn đồng mỗi miếng thì công ty sẽ đạt được ít nhất 675 triệu đồng doanh thu.
- 6. a) Giả sử $y = at^2 + bt + c$ ($a \neq 0$) là hàm số mô tả số lượng điện thoại di động bán được qua từng năm, trong đó $t$ là số năm tính từ năm 2010. Do giả thiết $(0; 19)$ là định của đồ thị hàm số nên $b = 0$ và $c = 19$.úp (9; 100) thuộc đồ thị hàm số nên ta có $100 = a \cdot 9^2 + 19 \Leftrightarrow a = 1$.
Vậy hàm số cần tìm là: $y = t^2 + 19$.
b) Năm 2024 tương ứng với $t = 14$.
Do đó, số lượng điện thoại di động bán được trong năm 2024 là:
$$
y = 14^2 + 19 = 215 \text{ (nghìn miếng).}
$$

c) Xét bất phương trình $t^2 + 19 > 300$.
Bất phương trình đó tương đương với $t^2 - 281 > 0$.
Nghiệm của phương trình $t^2 - 281 = 0$ là $t \approx -16,8$; $t \approx 16,8$.
Vậy từ năm 2027 trở đi (đến năm 2030) thì số điện thoại di động bán được vượt 300 nghìn miếng.
- 7. Hàm số đã cho có tập xác định là toàn bộ tập số thực $\mathbb{R}$ khi và chỉ khi $x^2 + 2mx - 2m + 3 \ge 0$ với mọi $x \in \mathbb{R}$.
Xét $f(x) = x^2 + 2mx - 2m + 3$ có $\Delta' = m^2 - (-2m + 3) = m^2 + 2m - 3$ và $a = 1 > 0$.
Ta có $f(x) \ge 0 \forall x \in \mathbb{R} \Leftrightarrow \Delta' \le 0 \Leftrightarrow m^2 + 2m - 3 \le 0 \Leftrightarrow -3 \le m \le 1$.
Vậy $-3 \le m \le 1$.
- 8. a) $\sqrt{3x^2 - 4x + 1} = \sqrt{x^2 - x}$.
Bình phương cả hai vế ta được phương trình: $3x^2 - 4x + 1 = x^2 - x$.
---
*135*

Sau khi thu gọn, ta được $2x^2 - 3x + 1 = 0$, do đó $x = 1$ hoặc $x = \frac{1}{2}$.
Thử lại ta thấy phương trình đã cho có nghiệm duy nhất $x = 1$.
b) $\sqrt{6x^2 - 11x - 3} = 2x - 1$.

Bình phương cả hai về ta được phương trình: $6x^2 - 11x - 3 = (2x - 1)^2$.
Sau khi thu gọn ta được $2x^2 - 7x - 4 = 0$, do đó $x = 4$ hoặc $x = -\frac{1}{2}$.
Thử lại ta thấy phương trình đã cho có nghiệm duy nhất $x = 4$.
- 9. Trường hợp 1: Có đúng 1 học sinh khối lớp 10.
Số cách chọn 1 học sinh khối lớp 10 là: $C_5^1$ cách.
Số cách chọn 9 học sinh còn lại ở hai khối lớp 11 và 12 là: $C_{10}^9$ cách.
Trường hợp 2: Có đúng 2 học sinh khối lớp 10.
Số cách chọn 2 học sinh khối lớp 10 là: $C_5^2$ cách.
Số cách chọn 8 học sinh còn lại ở hai khối lớp 11 và 12 là: $C_{10}^8$ cách.
Vậy số cách lập đội văn nghệ thoả mãn đề bài là:
$$
C_5^1 \cdot C_{10}^9 + C_5^2 \cdot C_{10}^8 = 500 \text{ (cách).}
$$

- 10. Ta có $A_n^2 + 2C_n^1 = 30 \Leftrightarrow \frac{n!}{(n-2)!} + 2 \cdot \frac{n!}{1!(n-1)!} = 30 \Leftrightarrow n(n-1) + 2n - 30 = 0 \Leftrightarrow n^2 + n - 30 = 0 \Leftrightarrow n = 5 \text{ (thoả mãn) hoặc } n = -6 \text{ (loại).}$
Vậy $n = 5$.
Khi đó ta có
$$
\begin{aligned} (3x - 2)^5 &= C_5^0(3x)^5 + C_5^1(3x)^4 \cdot (-2) + C_5^2(3x)^3 \cdot (-2)^2 \\ &\quad + C_5^3(3x)^2 \cdot (-2)^3 + C_5^4(3x)^1 \cdot (-2)^4 + C_5^5 \cdot (-2)^5 \\ &= 243x^5 - 810x^4 + 1080x^3 - 720x^2 + 240x - 32. \end{aligned}
$$

- 11. a) Ta có $p = \frac{a+b+c}{2} = \frac{4+3+2}{2} = \frac{9}{2}$. Suy ra
---
*136*

$$
\begin{aligned} S &= \sqrt{p(p-a)(p-b)(p-c)} \\ &= \sqrt{\frac{9}{2}\left(\frac{9}{2}-4\right)\cdot\left(\frac{9}{2}-3\right)\cdot\left(\frac{9}{2}-2\right)} = \frac{3\sqrt{15}}{4}. \end{aligned}
$$

b) Gọi $R$ là bán kính đường tròn ngoại tiếp của tam giác $ABC$. Ta có
$$
S = \frac{abc}{4R} \Rightarrow R = \frac{abc}{4S} = \frac{4 \cdot 3 \cdot 2}{4 \cdot \frac{3\sqrt{15}}{4}} = \frac{8\sqrt{15}}{15}.
$$

$$
12. \text{ a) Ta có } OA = \sqrt{3^2 + 4^2} = 5; OB = \sqrt{8^2 + 6^2} = 10.
$$

$$
\text{b) Theo tính chất của đường phân giác ta có } \frac{AD}{BD} = \frac{OA}{OB} = \frac{5}{10} = \frac{1}{2}.
$$

Suy ra $2AD = BD$. Mặt khác do $D$ thuộc đoạn $AB$ nên hai vecto $\overline{AD}$, $\overline{BD}$ hướng. Do vậy $\overline{BD} = -2\overline{AD}$. Từ đó ta được
$$
\overline{OD} - \overline{OB} = -2(\overline{OD} - \overline{OA}) \Leftrightarrow 3\overline{OD} = 2\overline{OA} + \overline{OB} \Leftrightarrow \overline{OD} = \frac{2}{3}\overline{OA} + \frac{1}{3}\overline{OB}.
$$

c) Gọi $D(x_0; y_0)$. Từ b) ta suy ra
$$
\begin{cases} x_0 = \frac{2}{3}x_A + \frac{1}{3}x_B = \frac{14}{3} \\ y_0 = \frac{2}{3}y_A + \frac{1}{3}y_B = \frac{14}{3}. \end{cases}
$$

$$
\text{Vậy } D\left(\frac{14}{3}; \frac{14}{3}\right).
$$

$$
13. \text{ a) Vì } P, N \text{ lần lượt là trung điểm của } AB, AC \text{ nên } PN \text{ song song với } BC. \text{ Do đó } \overrightarrow{u_{BC}} = \frac{1}{2}\overrightarrow{PN} = (1; -2) \text{ là vecto chỉ phương của } BC. \text{ Mặt khác, đường thẳng}
$$

$$
BC \text{ đi qua điểm } M(1; 2) \text{ nên } BC \text{ có phương trình tham số là } \begin{cases} x = 1 + t \\ y = 2 - 2t. \end{cases}
$$

b) Gọi $\Delta$ là đường trung trực của đoạn thẳng $BC$. Ta có $\Delta$ đi qua trung điểm $M$ của $BC$ và vuông góc với $BC$. Do đó $\overline{n_\Delta} = \overline{u_{BC}} = (1; -2)$ là vecto pháp tuyến của $\Delta$. vậy phương trình tổng quát của $\Delta$ là
$$
1(x - 1) - 2(y - 2) = 0 \Leftrightarrow x - 2y + 3 = 0.
$$

---
*137*

- 14. a) Bán kính của (C) bằng $R = d(O, \Delta) = \frac{|-25|}{\sqrt{3^2 + 4^2}} = 5$.
Vậy phương trình của (C) là: $x^2 + y^2 = 25$.
b) Vì $\Delta$ tiếp xúc với (C) tại tiếp điểm $H$ nên ta có $OH \perp \Delta$. Do đó $\overline{u_{OH}} = \overline{n_{\Delta}} = (3; 4)$. Suy ra $\overline{n_{OH}} = (4; -3)$. Phương trình của đường thẳng $OH$ là $4x - 3y = 0$.
Ta có $H = OH \cap \Delta$, do đó toạ độ của $H$ là nghiệm của hệ
$$
\begin{cases} 3x + 4y - 25 = 0 \\ 4x - 3y = 0 \end{cases} \Leftrightarrow \begin{cases} x = 3 \\ y = 4 \end{cases}.
$$

Vậy $H(3; 4)$.
- 15. a) Vị trí ban đâu của vật thể ứng với $t = 0$, suy ra vật thể ở vị trí có toạ độ là $A_1(4; 0)$.
Vị trí kết thúc của vật thể ứng với $t = 180$, suy ra vật thể ở vị trí có toạ độ là $A_2(-4; 0)$.
b) Từ đẳng thức $(\sin t^\circ)^2 + (\cos t^\circ)^2 = 1$ và toạ độ của vật thể $M$, ta suy ra
$$
\left(\frac{y_M}{3}\right)^2 + \left(\frac{x_M}{4}\right)^2 = 1 \Leftrightarrow \frac{x_M^2}{16} + \frac{y_M^2}{9} = 1.
$$

Do đó vật thể chuyển động trên đường elip (E) có phương trình
$$
\frac{x^2}{16} + \frac{y^2}{9} = 1.
$$

Khi $t$ thay đổi trên đoạn $[0; 180]$ thì $\sin t^\circ$ thay đổi trên đoạn $[0; 1]$ và $\cos t^\circ$ thay đổi trên đoạn $[-1; 1]$. Do đó $4\cos t^\circ \in [-4; 4]$ và $3\sin t^\circ \in [0; 3]$.
Vậy quỹ đạo của vật thể (hay là tập hợp điểm $M$) là half đường elip (E) nằm trên trục hoành.
- 16. a) Lượngveda trung bình cả năm của Đà Nẵng là $\bar{x} \approx 115,79$;
Lượngveda trung bình cả năm của Hà Nội là $\bar{y} \approx 95,08$.
Vậy Đà Nẵng có lượngveda trung bình cả năm cao hơn Hà Nội.
b) Khoảng biến thiên, khoảng tức phân vị và độ lệch chuẩn của hai mẫu số liệu là:
---
*138*

Đà Năng: $R_1 = 290,8$; $\Delta_Q = 165,55$; $s_1 \approx 103,93$.
Hà Nội: $R_2 = 214,3$; $\Delta'_Q = 145,3$; $s_2 \approx 76,07$.
Dãy số liệu về lượng mua trung bình các tháng tại Đà Nẵng phân tán hơn so với tại Hà Nội.
- 17. Không gian mẫu $\Omega = \{\overline{abcd} ; a, b, c, d \in \{0; 1; 2; 3; 4; 5; 6; 7; 8; 9\}\}$.
Theo quy tắc nhân, ta có $n(\Omega) = 10^4$.
Gọi $E$ là biến cố “An trúng giải nhất”. Khi đó $E = \{0347\}$; $n(E)=1$. Vì $P(E) = \frac{1}{10^4}$.
Gọi $F$ là biến cố “An trúng giải nhì”.
Khi đó $F = \{\overline{a347}; \overline{0b47}; \overline{03c7}; \overline{034d} \mid a \in \{1; 2; 3; 4; 5; 6; 7; 8; 9\}; b \in \{0; 1; 2; 4; 5; 6; 7; 8; 9\}; c \in \{0; 1; 2; 3; 5; 6; 7; 8; 9\}; d \in \{0; 1; 2; 3; 4; 5; 6; 8; 9\}\}$.
Ta có $n(F) = 9 + 9 + 9 + 9 = 36$. Vì $P(F) = \frac{36}{10^4} = 0,0036$.
- 18. Không gian mẫu $\Omega$ là tập hợp tất cả các tập con có 6 phần tử của tập $\{1; 2; \dots; 44; 45\}$.
$$
n(\Omega) = C_{45}^{6} = 8\,145\,060.
$$

Gọi $E$ là biến cố: “Bạn Bình trúng giải nhì”.
$E$ là tập hợp tất cả các tập con gồm sáu phần tử của tập $\{1; 2; 3; \dots; 45\}$ có tính chất:
- Bốn phần tử của nó thuộc tập $\{4; 12; 20; 31; 32; 33\}$;
- Hai phần tử còn lại không thuộc tập $\{4; 12; 20; 31; 32; 33\}$.
Mối phần tử của $E$ được hình thành từ hai công đoạn.
Công đoạn 1: Chọn 4 phần tử trong tập $\{4; 12; 20; 31; 32; 33\}$. Có $C_6^4 = 15$ cách chọn.
Công đoạn 2: Chọn 2 phần tử còn lại trong 39 phần tử của tập
$\{1; 2; \dots; 44; 45\} \setminus \{4; 12; 20; 31; 32; 33\}$. Có $C_{39}^2 = 741$ cách chọn.
Theo quy tắc nhân, tập $E$ có $15 \cdot 741 = 11\,115$ phần tử. Vì $n(E) = 11\,115$.
Từ đó
$$
P(E) = \frac{11\,115}{8\,145\,060} \approx 0,001365.
$$

---
*139*

Nhà xuất bản Giáo dục Việt Nam xin trân trọng cảmony các tác giả có tác phẩm, tư liệu được sử dụng, trích dẫn trong cuốn sách này.
## Chịu trách nhiệm xuất bản

Chủ tịch Hội đồng thành viên NGUYỂN ĐỨC THÁI Tổng Giám đốc HOÀNG LÊ BÁCH
## Chịu trách nhiệm nội dung

Tổng biên tập PHẠM VĨNH THÁI
Biên tập nội dung: ĐĂNG THỊ MINH THU – HOÀNG VIỆT
Thiết kế sách: NGUYỂN NGUYỆT NGA
Trình bày bìa: NGUYỂN BÍCH LA
Sửa bản in: PHẠM THỊ TÌNH
Chế bản: CÔNG TY CỔ PHẦN DỊCH VỤ XUẤT BẢN GIÁO DỤC HÀ NỘI
## Bản quyền thuộc Nhà xuất bản Giáo dục Việt Nam

Tất cả các phần của nội dung cuốn sách này đều không được sao chép, lưu trữ, chuyển thể dưới bất kì hình thức nào khi chưa có sự cho phép bằng văn bản của Nhà xuất bản Giáo dục Việt Nam.
## BÀI TẬP TOÁN 10 – Tập hai

Mã số: G1BHXT002H22
In ............ cuốn (QĐ ............ SLK), phổ 17 × 24cm.
In tại Công ty cổ phần in ....................................
Số ĐKXB: 520-2022/CXBIPH/30-280/GD
Số QĐXB: ............ / QĐ-GD ngày ... tháng ... năm 2022
In xong và nộp lưu chiếu tháng ....... năm 2022.
Mã số ISBN: Tập một 978-604-0-31718-6
Tập hai 978-604-0-31719-3
---
*140*

KẾT NÕI TRI THỨC VỚI CUỘC SỐNG
HUÂN CHƯƠNG HỔ CHÍ MINH
## BỘ SÁCH BÀI TẬP LỚP 10 – KẾT NỐI TRI THỨC VỚI CUỘC SỐNG

- 1.ài tập Ngữ văn 10, tập một
- 2.ài tập Ngữ văn 10, tập hai
- 3.ài tập Toán 10, tập một
- 4.ài tập Toán 10, tập hai
- 5.ài tập Lịch sử 10
- 6.ài tập Địa lí 10
- 7.ài tập Giáo dục Kinh tế và Pháp luật 10
- 8.ài tập Vật lí 10
- 9.ài tập Hoá học 10
- 10.ài tập Sinh học 10
- 11.ài tập Tin học 10
- 12.ài tập Hoạt động trải nghiệm, hướng nghiệp 10
- 13.ài tập Giáo dục quốc phòng và an ninh 10
- 14.Tiếng Anh 10 – Global Success – Sách bài tập
## Các đơn vị đâu mối phát hành

- **Miền Bắc:** CTCP Đầu tư và Phát triển Giáo dục Hà Nội CTCP Sách và
- **Miền Trung:** CTCP Đầu tư và Phát triển Giáo dục Đà Nẵng CTCP Sách và
- **Miền Nam:** CTCP Đầu tư và Phát triển Giáo dục Phương Nam CTCP Sách và
- **Cửu Long:** CTCP Sách và Cửu Long
Sách điện tử: http://hanhtrangso.nxbgd.vn
Kích hoạt để mở học liệu điện tử: Cào lớp nhũ trên tem để nhận mã số. Truy cập http://hanhtrangso.nxbgd.vn và nhập mã số tại biểu tượng chìa khoá.
+
ISBN 978-604-0-31719-3
9 786040 317193
Giá: 19.000 đ
