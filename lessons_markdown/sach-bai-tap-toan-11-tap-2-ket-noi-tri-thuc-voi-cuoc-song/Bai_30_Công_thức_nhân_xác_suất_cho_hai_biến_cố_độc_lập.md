# Bai 30 Công thức nhân xác suất cho hai biến cố độc lập

================================================================================

Ví dụ 2. Một lớp có 29 học sinh, trong đó có 22 em học khá môn Toán, 21 em học khá môn Ngữ văn, 3 em không học khá cả hai môn Ngữ văn và Toán. Chọn ngẫu nhiên một học sinh trong lớp. Tính xác suất để học sinh đó:
- a) Học khá cả hai môn Toán và Ngữ văn.
- b) Học khá môn Toán và không học khá môn Ngữ văn.
- c) Học khá môn Ngữ văn và không học khá môn Toán.
## Giải

- a) Gọi A là biến cố: “Học sinh đó học khá môn Toán”, B là biến số: “Học sinh đó học khá môn Ngữ văn”. Ta cần tính $P(AB)$.
$$
\text{Ta có: } P(AB) = P(A) + P(B) - P(A \cup B) = \frac{22}{29} + \frac{21}{29} - \frac{26}{29} = \frac{17}{29}.
$$

- b) Tính $P(A\bar{B})$:
$$
\text{Ta có: } A = AB \cup A\bar{B}, \text{ suy ra } P(A) = P(AB) + P(A\bar{B}).
$$

$$
\text{Do đó } P(A\bar{B}) = P(A) - P(AB) = \frac{22}{29} - \frac{17}{29} = \frac{5}{29}.
$$

- c) Tính $P(\bar{A}B)$:
$$
\text{Ta có: } B = AB \cup \bar{A}B, \text{ suy ra } P(B) = P(AB) + P(\bar{A}B).
$$

$$
\text{Do đó } P(\bar{A}B) = P(B) - P(AB) = \frac{21}{29} - \frac{17}{29} = \frac{4}{29}.
$$

## C - Biosap

- 8.6. Trong một căn phòng có 36 người, trong đó có 25 người họ Nguyễn và 11 người họ Trần. Chọn ngẫu nhiên hai người trong phòng đó. Tính xác suất để hai người được chọn có cùng họ.
- 8.7. Trong một công ty có 40 nhân viên, trong đó có 19 người thích chơi bóng bàn, 20 người thích chơi cầu lông, 8 người không thích chơi cả cầu lông và bóng bàn. Chọn ngẫu nhiên một nhân viên trong công ty đó. Tính xác suất để người đó:
- a) Thích chơi ít nhất một trong hai môn bóng bàn và cầu lông.
- b) Thích chơi cầu lông và không thích chơi bóng bàn.
- c) Thích chơi bóng bàn và không thích chơi cầu lông.
- d) Thích chơi đúng một trong hai môn.
---
*48*

- 8.8. Một nhóm có 50 người được phỏng vấn họ đã mua cành đào hay cây quất vàoep Tết vừa qua, trong đó có 31 người mua cành đào, 12 người mua cây quất và 5 người mua cả cành đào và cây quất. Chọn ngẫu nhiên một người. Tính xác suất để người đó:
- a) Mua cành đào hoặc cây quất.
- b) Mua cành đào và không mua cây quất.
- c) Không mua cành đào và không mua cây quất.
- d) Mua cây quất và không mua cành đào.
## BÀI 30

## CÔNG THỨC NHÂN XÁC SUẤT CHO HAI BIẾN CỐ ĐỘC LẬP

## A - Kiến thức cần nhớ

- Hai biến cố A và B được gọi là độc lập nếu việc xảy ra hay không xảy ra của biến cố này không ảnh hưởng tới xác suất xảy ra của biến cố kia.
- Nếu encounter (A, B) độc lập thì các encounter (A, B), (A, B̄), (Ā, B), (Ā, B̄) cũng độc lập.
- Nếu hai biến cố A và B độc lập với nhau thì ta có: $P(AB) = P(A)P(B)$. Công thức này gọi là công thức nhân cho hai biến cố độc lập.
## B - Ví dụ

Ví dụ 1. Một vận động viên thi bắn súng. Biết rằng xác suất để vận động viên đó bắn trúng vòng 10 là 0,2; bắn trúng vòng 9 là 0,25 và bắn trúng vòng 8 là 0,3. Nếu bắn trúng vòng k thì được k điểm. Vận động viên thực hiện bắn hai lần. Giả sử hai lần bắn của của vận động viên là độc lập. Vận động viên đạt huy chương vàng nếu được 20 điểm, đạt huy chương bạc nếu được 19 điểm và đạt huy chương đồng nếu được 18 điểm. Tính xác suất để vận động viên đạt được huy chương đồng.
## Giải

Gọi A, B, C tương ứng là các biến cố: “Vận động viên bắn trúng vòng 10”, “Vận động viên bắn trúng vòng 9”, “Vận động viên bắn trúng vòng 8”.
Gọi G là biến cố: “Vận động viên đạt được huy chương đồng”; U là biến cố: “Vận động viên hai lần bắn trúng vòng 9”, V là biến cố: “Vận động viên một lần bắn trúng vòng 10, một lần bắn trúng vòng 8”.
---
*49*

Ta có: $G = U \cup V$.
$$
P(U) = P(B) \cdot P(B) = 0,25 \cdot 0,25 = 0,0625.
$$

$$
P(V) = P(AC) + P(CA) = 0,2 \cdot 0,3 + 0,3 \cdot 0,2 = 0,12.
$$

Do $U$ và $V$ xung khắc nên $P(G) = P(U) + P(V) = 0,0625 + 0,12 = 0,1825$.
Ví dụ 2. Gieo ba xúc xắc cân đối và đồng chất. Xét các biến cố sau:
A: “Số chấm xuất hiện trên mặt của ba xúc xắc khác nhau”.
B: “Có ít nhất một xúc xắc xuất hiện mặt 6 chấm”.
Chứng minh rằng hai biến cố A và B không độc lập.
## Giải

Ta cần chứng minh $P(AB) \neq P(A)P(B)$.
- Tính $P(A)$: Ta có $\Omega = \{(a,b,c); 1 \le a,b,c \le 6\}$, $n(\Omega) = 6 \cdot 6 \cdot 6 = 216$. $A = \{(a,b,c); 1 \le a,b,c \le 6\}$ và $a, b, c$ là các số nguyên dương phân biệt. Mỗi bộ $(a,b,c)$ là một chỉnh hợp chập 3 của 6 phần tử $\{1; 2; 3; 4; 5; 6\}$. Ta có $n(A) = A_6^3 = 120$. Vì $P(A) = \frac{120}{216}$.
- Tính $P(B)$: Xét biến cố đối $\bar{B}$: “Số chấm xuất hiện trên mỗi xúc xắc đều khác 6”. Mỗi kết quả thuận lợi cho $\bar{B}$ là một bộ ba số $(a,b,c)$ trong đó $1 \le a,b,c \le 6$. Do đó theo quy tắc nhân, số kết quả thuận lợi cho $\bar{B}$ là $5 \cdot 5 \cdot 5 = 125$. Vì $P(\bar{B}) = \frac{125}{216}$. Suy ra $P(B) = 1 - P(\bar{B}) = \frac{91}{216}$.
- Tính $P(AB)$: Mỗi kết quả thuận lợi cho $AB$ là một bộ ba số $(a,b,c)$ trong đó $1 \le a,b,c \le 6$ và $a, b, c$ là các số nguyên dương khác nhau và có đúng một số bằng 6. Có 3 cách chọn một số bằng 6 và $A_5^2 = 20$ cách chọn hai số còn lại trong 5 số $\{1; 2; 3; 4; 5\}$. Theo quy tắc nhân, ta có $3 \cdot 20 = 60$ kết quả thuận lợi. Do đó $P(AB) = \frac{60}{216} \neq P(A)P(B) = \frac{120}{216} \cdot \frac{91}{216}$. Vì $A, B$ không độc lập.
---
*50*

## C – Biosap

- 8.9. Cho $P(A) = 0,4$; $P(B) = 0,5$; $P(A \cup B) = 0,6$. Hỏi A và B có độc lập hay không?
- 8.10. Cho $P(A) = \frac{2}{5}$, $P(B) = \frac{1}{3}$, $P(A \cup B) = \frac{1}{2}$. Hỏi A và B có độc lập hay không?
- 8.11. Gieo hai đồng xu cân đối. Xét các biến cố A: “Cả hai đồng xu đều ra mặt sấp”, B: “Có ít nhất một đồng xu ra mặt sấp”. Hỏi A và B có độc lập hay không?
- 8.12. Gieo hai con xúc xắc cân đối. Xét các biến cố A: “Có ít nhất một con xúc xắc xuất hiện mặt 5 chấm”, B: “Tổng số chấm xuất hiện trên hai con xúc xắc bằng 7”. Chứng tỏ rằng A và B không độc lập.
- 8.13. Có 3 I, II, III. Mỗi chứa ba tấm thẻ đánh số 1, 2, 3. Từ mỗi rút ngẫu nhiên một tấm thẻ. Xét các biến cố sau:
A: “Tổng các số ghi trên ba tấm thẻ là 6”; B: “Ba tấm thẻ có ghi số bằng nhau”.
- a) Tính $P(A)$, $P(B)$.
- b) Hỏi A, B có độc lập không?
- 8.14. Hai bạn An và Bình không quen biết nhau và đều học xa nhà. Xác suất để bạn An về thăm nhà vào ngày Chủ nhật là 0,2 và của bạn Bình là 0,25. Dùng so đồ hình cây để tính xác suất vào ngày Chủ nhật:
- a) Cả hai bạn đều về thăm nhà.
- b) Có ít nhất một bạn về thăm nhà.
- c) Cả hai bạn đều không về thăm nhà.
- d) Chỉ có bạn An về thăm nhà.
- e) Có đúng một bạn về thăm nhà.
- 8.15. Cho A, B là hai biến cố độc lập và $P(AB) = 0,1$; $P(A\bar{B}) = 0,4$. Tìm $P(A \cup \bar{B})$.
## BÀI TẬP CUỐI CHƯƠNG VIII

### A – Trắc nghiệm

- 8.16. Một vận động viên thi bắn súng. Biết rằng xác suất để vận động viên bắn trúng vòng 10 là 0,2; bắn trúng vòng 9 là 0,25 và bắn trúng vòng 8 là 0,3. Nếu bắn trúng vòng $k$ thì được $k$ điểm. Vận động viên đạt huy chương vàng nếu được 20 điểm, đạt huy chương bạc nếu được 19 điểm và đạt huy chương đồng nếu được 18 điểm. Vận động viên thực hiện bắn hai lần và hai lần bắn độc lập với nhau. Xác suất để vận động viên đạt được huy chương bạc là
- A. 0,15.
- B. 0,1.
- C. 0,2.
- D. 0,12.
---
*51*

- 8.17. Hai bạn Sơn và Tùng độc lập với nhau, mỗi người tung một con xúc xắc. Xác suất để xúc xắc của bạn Sơn xuất hiện số lẻ, xúc xắc của bạn Tùng xuất hiện số lớn hơn 4 là
- A. $\frac{1}{6}$.
- B. $\frac{1}{5}$.
- C. $\frac{1}{7}$.
- D. $\frac{2}{11}$.
- 8.18. Một trường học có hai máy in A và B hoạt động độc lập. Trong 24 giờ hoạt động, xác suất để máy A và máy B gặp lối kĩ thuật tương ứng là 0,08 và 0,12. Xác suất để trong 24 giờ hoạt động có nhiều nhất một máy gặp lối kĩ thuật là
- A. 0,99.
- B. 0,9904.
- C. 0,991.
- D. 0,9906.
- 8.19. Hai xạ thủ A và B thi bắn súng một cách độc lập với nhau. Xác suất để xạ thủ A và xạ thủ B bắn trúng bia tương ứng là 0,7 và 0,8. Xác suất để có đúng một xạ thủ bắn trúng là
- A. 0,38.
- B. 0,385.
- C. 0,37.
- D. 0,374.
- 8.20. Hai bạn An và Bình độc lập với nhau tham gia một cuộc thi. Xác suất để bạn An và bạn Bình đạt giải tương ứng là 0,8 và 0,6. Xác suất để có ít nhất một bạn đạt giải là
- A. 0,94.
- B. 0,924.
- C. 0,92.
- D. 0,93.
## B - Tự luận

- 8.21. Một nhóm 30 bệnh nhân có 24 người điều trị bệnh X, có 12 người điều trị cả bệnh X và bệnh Y, có 26 người điều trị ít nhất một trong hai bệnh X hoặc Y. Chọn ngẫu nhiên một bệnh nhân. Tính xác suất để người đó:
- a) Điều trị bệnh Y.
- b) Điều trị bệnh Y và không điều trị bệnh X.
- c) Không điều trị cả hai bệnh X và Y.
- 8.22. Một lớp có 40 học sinh, trong đó có 34 em thích ăn chuối, 22 em thích ăn cam và 2 em không thích ăn cả hai loại quả đó. Chọn ngẫu nhiên một học sinh trong lớp. Tính xác suất để em đó:
- a) Thích ăn ít nhất một trong hai loại quả chuối hoặc cam.
- b) Thích ăn cả hai loại quả chuối và cam.
- 8.23. Một dãy phố gồm 40 gia đình, trong đó 23 gia đình có điện thoại thông minh, 18 gia đình có laptop và 26 gia đình có ít nhất một trong hai thiết bị này. Chọn ngẫu nhiên một gia đình trong dãy phố. Tính xác suất để gia đình đó:
- a) Có điện thoại thông minh và laptop.
- b) Có điện thoại thông minh nhưng không có laptop.
- c) Không có cả điện thoại thông minh và laptop.
---
*52*

