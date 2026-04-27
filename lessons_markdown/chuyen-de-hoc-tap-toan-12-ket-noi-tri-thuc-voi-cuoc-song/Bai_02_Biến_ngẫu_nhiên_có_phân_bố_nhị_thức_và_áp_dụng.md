# Bai 02 Biến ngẫu nhiên có phân bố nhị thức và áp dụng

================================================================================

## BÀI TẬP

- 1.1. Giả sử số ca cấp cứu ở một bệnh viện vào tối thứ Bảy là một biến ngẫu nhiên rời rạc X có bảng phân bố xác suất như sau:
<table><tr><td>X</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>P</td><td>0,12</td><td>0,28</td><td>0,31</td><td>0,19</td><td>0,08</td><td>0,02</td></tr></table>
- a) Tính xác suất để xảy ra ít nhất một ca cấp cứu ở bệnh viện đó vào tối thứ Bảy.
- b) Biết rằng nếu có hơn 3 ca cấp cứu thì bệnh viện phải tăng cường thêm bác sĩ trực. Tính xác suất phải tăng cường bác sĩ trực vào tối thứ Bảy ở bệnh viện đó.
- c) Tính $E(X)$, $V(X)$ và $\sigma(X)$.
- 1.2. Số cuộc điện thoại gọi đến một trung tâm cứu hộ trong khoảng thời gian từ 12 giờ đến 13 giờ là một biến ngẫu nhiên rời rạc X có bảng phân bố xác suất như sau:
<table><tr><td>X</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>P</td><td>0,25</td><td>0,2</td><td>0,15</td><td>0,15</td><td>0,13</td><td>0,12</td></tr></table>
- a) Tính xác suất để xảy ra ít nhất 2 cuộc gọi đến trung tâm cứu hộ đó.
- b) Tính xác suất để xảy ra nhiều nhất 3 cuộc gọi đến trung tâm cứu hộ đó.
- c) Tính $E(X)$, $V(X)$ và $\sigma(X)$.
- 1.3. Một túi gồm các tấm thẻ giống hệt nhau chỉ khác màu, trong đó có 10 tấm thẻ màu đỏ và 6 tấm thẻ màu xanh. Rút ngẫu nhiên đồng thời ra 3 tấm thẻ từ trong túi.
- a) Gọi X là số thẻ đỏ trong ba thẻ rút ra. Lập bảng phân bố xác suất của X. Tính $E(X)$.
- b) Giả sử rút mỗi tấm thẻ màu đỏ được 5 điểm và rút mỗi tấm thẻ màu xanh được 8 điểm. Gọi Y là số điểm thu được sau khi rút 3 tấm thẻ từ trong túi. Lập bảng phân bố xác suất của Y.
- 1.4. Hai xạ thủ An và Bình tập bắn một cách độc lập với nhau. Mỗi người thực hiện hai phát bắn một cách độc lập. Xác suất bắn trúng bia của An và của Bình trong mỗi phát bắn tương ứng là 0,4 và 0,5.
Gọi X là số phát bắn trúng bia của An, Y là số phát bắn trúng bia của Bình.
- a) Lập bảng phân bố xác suất của X, Y.
- b) Tính $E(X)$, $E(Y)$, $V(X)$, $V(Y)$.
- 1.5. Trong mộtchi có 10 quả cầu có kích thước và khối lượng giống nhau, trong đó có 4 quả ghi số 1; 3 quả ghi số 2; 2 quả ghi số 3 và 1 quả ghi số 4. Lấy ngẫu nhiên đồng thời hai quả cầu rồi cộng hai số trên hai quả cầu với nhau. Gọi X là kết quả thu được. Lập bảng phân bố xác suất của X.
---
*13*

Em có biết?
## Biến ngẫu nhiên nhận một số vô hạn các giá trị có thể

Bạn Tùng gieo một con xúc xắc cân đối liên tiếp một cách độc lập cho đến khi nào xuất hiện mặt 6 chấm thì stop. Gọi $X$ là số lần gieo cần thiết để xuất hiện mặt 6 chấm. Các giá trị có thể của $X$ là các số nguyên dương 1; 2; 3;... và không dự đoán trước được trước khi Tùng thực hiện việc gieo con xúc xắc. Như vậy $X$ là một biến ngẫu nhiên nhận một số vô hạn các giá trị có thể.
Ta hãy tính $P(X = k)$ ($k \in \mathbb{N}^*$) với $\{X = k\}$ là biến cố: “$k - 1$ lần gieo đâu tiên không xuất hiện mặt 6 chấm và lần gieo thứ $k$ xuất hiện mặt 6 chấm”.
Gọi $B_k$ là biến cố: “$k$ lần gieo đâu tiên không xuất hiện mặt 6 chấm”; $A_k$ là biến cố: “Lần gieo thứ $k$ xuất hiện mặt 6 chấm”. Khi đó $\{X = k\} = B_{k-1}A_k$.
Theo công thức nhân xác suất: $P(X = k) = P(B_{k-1}A_k) = P(B_{k-1}) \cdot P(A_k) = P(B_{k-1}) \cdot \frac{1}{6}$. (1)
Ta chứng minh $P(B_k) = \left(\frac{5}{6}\right)^k$. (2)
Chứng minh bằng quy nạp. Bước cơ sở: Với $k = 1$ công thức (2) hiện nhiên đúng.
Bước quy nạp: Giả sử khẳng định đúng với $k$. Ta phải chứng minh khẳng định đúng với $k + 1$. Ta có $B_{k+1} = B_k \overline{A}_{k+1}$. Theo công thức nhân xác suất và giả thiết quy nạp suy ra
$$
P(B_{k+1}) = P(B_k \overline{A}_{k+1}) = P(B_k) \cdot P(\overline{A}_{k+1}) = \left(\frac{5}{6}\right)^k \cdot \frac{5}{6} = \left(\frac{5}{6}\right)^{k+1}.
$$

Vậy khẳng định đúng với $k + 1$. Theo nguyên lí quy nạp, (2) đúng với mọi $k \in \mathbb{N}^*$.
Từ (1) và (2) ta suy ra $P(X = k) = \left(\frac{5}{6}\right)^{k-1} \cdot \frac{1}{6}$.
---
*14*

Bài 2
BIẾN NGÃU NHIÊN CÓ PHÂN BỐ NHỊ THỨC VÀ ÁP DỤNG
## THUẬT NGỮ

- Phép thử lặp
- Công thức Bernoulli
- Biến ngẫu nhiên có phân bố nhị thức với tham số $(n, p)$.
## KIẾN THỨC, KĨ NĂNG

- NHận biết khái niệm phép thử lặp.
- NHận biết công thức Bernoulli.
- Vận dụng công thức Bernoulli trong một số tình huống đơn giản.
- NHận biết khái niệm biến ngẫu nhiên có phân bố nhị thức với tham số $(n, p)$.
- Vận dụng phân bố nhị thức để giải quyết một số bài toán có nội dung thực tiễn.
## 1. PHÉP THỬ LẬP VÀ CÔNG THỨC BERNOULLI

Khi mua vé tham gia một trò chơi, người chơi được chọn một trong hai phương án sau:
- Phương án 1: Người chơi gieo một xúc xắc cân đối, đồng chất một cách độc lập liên tiếp 12 lần. Người chơi thẳng nếu có ít nhất hai lần xúc xắc xuất hiện mặt 6 chấm.
- Phương án 2: Người chơi gieo một xúc xắc cân đối, đồng chất một cách độc lập liên tiếp 6 lần. Người chơi thẳng nếu có ít nhất một lần xúc xắc xuất hiện mặt 6 chấm.
Hỏi người chơi nên chọn phương án nào để xác suất thẳng cao hơn?
## HĐ1. Hình thành khái niệm phép thử lặp và công thức Bernoulli

Trong tình huống mở đầu. Xét phép thử $T$ là gieo một xúc xắc cân đối, đồng chất. Gọi $E$ là biến cố: “Xúc xắc xuất hiện mặt 6 chấm”.
- a) Trong phương án 1, phép thử $T$ được lặp lại bao nhiêu lần? Người chơi thẳng khi biến cố $E$ xuất hiện bao nhiêu lần?
- b) cũng hỏi như trên với phương án 2.
Xét phép thử $T$ và $E$ là một biến cố liên quan tới phép thử $T$. Ở mỗi lần thực hiện phép thử $T$, biến cố $E$ có xác suất xuất hiện bằng $p$, tức là $P(E) = p, 0 < p < 1$.
Ta thực hiện phép thử $T$ lặp lại $n$ lần một cách độc lập, tức là các lần lặp này không ảnh hưởng lẫn nhau.
Phép thử $T$ thực hiện lặp lại nhiều lần một cách độc lập gọi là **phép thử lặp**.
Kí hiệu $E_k$ là biến cố: “Trong phép thử lặp này, biến cố $E$ xuất hiện đúng $k$ lần ($0 \le k \le n$)”. Khi đó
$$
P(E_k) = C_n^k \cdot p^k (1-p)^{n-k}.
$$

Công thức trên được gọi là **công thức Bernoulli**.
---
*15*

Ví dụ 1. Xác suất thành công khi làm một thí nghiệm $T$ là 0,4. Một nhóm gồm 9 học sinh độc lập với nhau tiến hành thí nghiệm $T$. Tính xác suất để:
- a) Có đúng 6 học sinh thực hiện thí nghiệm thành công;
- b) Có ít nhất 1 học sinh thực hiện thí nghiệm thành công;
- c) Có nhiều nhất 7 học sinh thực hiện thí nghiệm thành công.
## Giải

Gọi $E$ là biến cố: “Thí nghiệm $T$ thành công”. Ta có $P(E) = 0,4$; $n = 9$.
- a) Gọi $E_k$ ($0 \le k \le 6$) là biến cố: “Có đúng $k$ học sinh thực hiện thành công”.
Theo công thức Bernoulli ta có:
$$
P(E_6) = C_9^6 \cdot 0,4^6 \cdot 0,6^3 = 84 \cdot 0,4^6 \cdot 0,6^3 \approx 0,0743.
$$

- b) Gọi $M$ là biến cố: “Có ít nhất 1 học sinh thực hiện thí nghiệm thành công”.
Biến cố đối $\overline{M}$ của $M$ là: “Không có học sinh nào thực hiện thí nghiệm thành công”, hay $\overline{M} = E_0$.
$$
\text{Vậy } P(M) = 1 - P(\overline{M}) = 1 - P(E_0) = 1 - 0,6^9 \approx 0,9899.
$$

- c) Gọi $N$ là biến cố: “Có nhiều nhất 7 học sinh thực hiện thí nghiệm thành công”.
Biến cố đối $\overline{N}$ của $N$ là biến cố: “Có 8 học sinh hoặc 9 học sinh thực hiện thí nghiệm thành công”, tức là xảy ra một trong các biến cố $E_8$ hoặc $E_9$, hay $\overline{N} = E_8 \cup E_9$.
Vậy:
$$
\begin{aligned} P(\overline{N}) &= P(E_8 \cup E_9) = P(E_8) + P(E_9) = C_9^8 \cdot 0,4^8 \cdot 0,6 + 0,4^9 \approx 0,0038 \\ \Rightarrow P(N) &= 1 - P(\overline{N}) \approx 1 - 0,0038 = 0,9962. \end{aligned}
$$

Lpolation tập 1. Hai bạn An và Bình thi đấu bóng bàn. Xác suất thẳng của An trong một ván là 0,4. Hai bạn thi đấu đủ 3 ván đấu. Người nào có số ván đấu thẳng nhiều hơn là người thẳng trận đấu đó. Giả sử các ván đấu là độc lập. Tính xác suất để An thẳng trong trận đấu.
Ví dụ 2. Trở lại tình huống mở đầu. Tính xác suất thẳng của người chơi khi chọn chơi theo phương án 1.
## Giải

Gọi $T$ là phép thử: “Gieo một xúc xắc cân đối, đồng chất”; $E$ là biến cố: “Xúc xắc xuất hiện mặt 6 chấm”.
$$
\text{Xét phép thử lặp với } n = 12 \text{ và } p = P(E) = \frac{1}{6}.
$$

Gọi $B$ là biến cố: “Người chơi thẳng”. $B$ cũng là biến cố: “Trong phép thử lặp $T$, với $n = 12$, biến cố $E$ xuất hiện ít nhất hai lần”.
Xét biến cố đối $\overline{B}$: “Trong phép thử lặp $T$, biến cố $E$ xuất hiện nhiều nhất một lần”. Ta có $\overline{B} = E_0 \cup E_1$. Theo quy tắc cộng xác suất và công thức Bernoulli, ta có:
$$
P(\overline{B}) = P(E_0 \cup E_1) = P(E_0) + P(E_1) = \left(\frac{5}{6}\right)^{12} + C_{12}^{1} \left(\frac{1}{6}\right)^{1} \cdot \left(\frac{5}{6}\right)^{11}.
$$

---
*16*

Suy ra:
$$
P(B) = 1 - P(\bar{B}) = 1 - \left(\frac{5}{6}\right)^{12} - 12 \cdot \frac{1}{6} \cdot \left(\frac{5}{6}\right)^{11} = 1 - \frac{5^{12}}{6^{12}} - \frac{12 \cdot 5^{11}}{6^{12}} = \frac{6^{12} - 17 \cdot 5^{11}}{6^{12}} \approx 0,618667.
$$

Vậy xác suất thẳng của người chơi khi chơi theo phương án 1 xấp xỉ 0,618667.
## L induy tập 2. Trở lại tình huống mở đầu.

- a) Tính xác suất thẳng của người chơi khi chơi theo phương án 2.
- b) Qua các kết quả đã tính được, hãy cho biết người chơi nên chọn chơi theo phương án nào để xác suất thẳng cao hơn.
## 2. BIẾN NGẪU NHIÊN CÓ PHÂN BỐ NHỊ THỨC VÀ ÁP DỤNG

Một bài thi trắc nghiệm có 10 câu hỏi, mỗi câu có 4 phương án trả lời, trong đó chỉ có một phương án đúng. Mỗi câu trả lời đúng được 1 điểm, mỗi câu trả lời sai không được điểm (0 điểm). Thí sinh vượt qua bài thi đó nếu đạt ít nhất 5 điểm. Bạn An làm hết 10 câu trong bài thi bằng cách mỗi câu đều chọn ngẫu nhiên một phương án. Hỏi:
- a) Trung bình An được bao nhiêu điểm?
- b) Xác suất để An vượt qua bài thi đó là bao nhiêu?
## H02. Hình thành khái niệm biến ngẫu nhiên có phân bốhi thức

Cho T là một phép thử và E là một biến cố liên quan tới phép thử T. Ta thực hiện phép thử T lặp lại n lần một cách độc lập. Ở mỗi lần thực hiện phép thử T, biến cố E có xác suất xuất hiện bằng p, tức là $P(E) = p, 0 < p < 1$. Gọi X là số lần xuất hiện biến cố E trong n lần thực hiện lặp lại phép thử T. Tính $P(X = k)$ với mỗi $k \in \{0; 1; \dots; n\}$.
Biến ngẫu nhiên rời rạc X với tập các giá trị có thể là $\{0; 1; 2; \dots; n\}$ và có bảng phân bố xác suất như sau:
<table><tr><td>X</td><td>0</td><td>1</td><td>...</td><td>k</td><td>...</td><td>n</td></tr><tr><td>P</td><td>(1-p)<sup>n</sup></td><td>C<sub>n</sub><sup>1</sup> · p(1-p)<sup>n-1</sup></td><td>...</td><td>C<sub>n</sub><sup>k</sup> · p<sup>k</sup>(1-p)<sup>n-k</sup></td><td>...</td><td>p<sup>n</sup></td></tr></table>
Biến ngẫu nhiên X như trên được gọi là biến ngẫu nhiên có phân bốhi thức với tham số $(n, p)$, kí hiệu là $X \sim B(n, p)$.
Biến ngẫu nhiên X có phân bốhi thức với tham số $(1, p)$ được gọi là biến ngẫu nhiên có phân bố Bernoulli, kí hiệu là $X \sim Ber(p)$.
Viết bảng phân bố xác suất của biến ngẫu nhiên có phân bố Bernoulli.
---
*17*

**Nhận xét.** Cho $T$ là một phép thử và $E$ là một biến cố liên quan tới phép thử $T$. Ta thực hiện phép thử $T$ lặp lại $n$ lần một cách độc lập. Ở mỗi lần thực hiện phép thử $T$, biến cố $E$ có xác suất xuất hiện bằng $p$, $P(E) = p$. Gọi $X$ là số lần xuất hiện biến cố $E$ trong $n$ lần thực hiện lặp lại phép thử $T$. Khi đó $X \sim B(n, p)$.
## Chú ý về phân bố nhị thức

Cho $X$ là biến ngẫu nhiên với $X \sim B(n, p)$. Khi đó, với mỗi số nguyên dương $k$ ($1 \le k \le n$) ta có:
$$
\text{a) } P(X \le k) = C_n^0 (1-p)^n + C_n^1 p (1-p)^{n-1} + \dots + C_n^k p^k (1-p)^{n-k};
$$

$$
\text{b) } P(X \ge k) = C_n^k p^k (1-p)^{n-k} + C_n^{k+1} p^{k+1} (1-p)^{n-k-1} + \dots + C_n^n p^n.
$$

### Ví dụ 3. Bạn Minh tham gia một trò chơi như sau:
Trên mặt sàn có vẽ một trục số (H.1.2). Ban đầu, Minh đứng tại vị trí 0 trên trục số và tung một đồng xu cân đối, đồng chất một cách độc lập. Nếu đồng xu ra mặt ngửa (kí hiệu là $N$) thì di chuyển 1 đơn vị theo chiều dương. Nếu đồng xu ra mặt sấp (kí hiệu là $S$) thì di chuyển 1 đơn vị theo chiều âm. Minh thực hiện 8 lần tung đồng xu một cách độc lập. Nếu Minh di chuyển được ít nhất 4 đơn vị theo chiều dương thì sẽ thẳng cuộc. (Chẳng hạn, nếu kết quả 8 lần tung đồng xu là $N-S-N-N-N-N-N-N$ thì Minh thẳng.)
> *Hình 1.2*

Gọi $X$ là số lần đồng xu của Minh ra mặt ngửa.
a) Gọi tên phân bố xác suất của biến ngẫu nhiên $X$.
b) Tính xác suất thẳng của Minh.
###

- a) Phép thử $T$ là: “Tung đồng xu cân đối, đồng chất”. $E$ là biến cố: “Đồng xu ra mặt ngửa”. Ta có $P(E) = \frac{1}{2}$. $X$ là số lần xuất hiện biến cố $E$ trong 8 lần thực hiện lặp lại phép thử $T$ một cách độc lập. Theo NHận xét (sau HĐ2), khi đó $X$ là biến ngẫu nhiên có phân bố nhị thức với $n = 8$; $p = \frac{1}{2}$.
- b) Vì $X$ là số lần đồng xu của Minh ra mặt ngửa nên số lần đồng xu của Minh ra mặt sấp là $8 - X$. Minh di chuyển được $X - (8 - X) = 2X - 8$ đơn vị theo chiều dương. Minh thẳng cuộc nếu $2X - 8 \ge 4$, tức là $X \ge 6$.
Vậy xác suất để Minh thẳng cuộc là $P(X \ge 6)$. Theo chú ý về phân bố nhị thức, ta có:
$$
P(X \ge 6) = C_8^6 \cdot \left(\frac{1}{2}\right)^8 + C_8^7 \cdot \left(\frac{1}{2}\right)^8 + C_8^8 \cdot \left(\frac{1}{2}\right)^8 = \frac{1}{256} \cdot (28 + 8 + 1) = \frac{37}{256} \approx 0,1445.
$$

### Lpolation tập 3. Khi tham gia một trò chơi, người chơi gieo một con xúc xắc cân đối, đồng chất một cách độc lập liên tiếp 5 lần. Mỗi lần gieo nếu số chấm xuất hiện lớn hơn 4 thì người chơi được 10 điểm. Tính xác suất để người chơi nhận được ít nhất 30 điểm.
---
*18*

Chú ý. Người ta chứng minh được rằng kì vọng, phương sai và độ lệch chuẩn của biến ngẫu nhiên $X \sim B(n, p)$ được cho bởi các công thức sau:
$$
\begin{aligned} E(X) &= n \cdot p; \\ V(X) &= n \cdot p \cdot (1-p); \\ \sigma(X) &= \sqrt{n \cdot p \cdot (1-p)}. \end{aligned}
$$

» Ví dụ 4. Trong một trò chơi, người chơi gieo một xúc xắc cân đối, đồng chất liên tiếp 18 lần một cách độc lập. Người chơi thẳng cuộc nếu có ít nhất 3 lần xúc xắc xuất hiện mặt 6 chấm. Gọi $X$ là số lần xúc xắc xuất hiện mặt 6 chấm.
- a) Gọi tên phân bố xác suất của biến ngẫu nhiên $X$.
- b) Tính xác suất để người chơi thẳng cuộc.
- c) Tính kì vọng, phương sai và độ lệch chuẩn của $X$.
## Giải

- a) Phép thử $T$ là: “Gieo con xúc xắc cân đối, đồng chất”. $E$ là biến cố: “Con xúc xắc xuất hiện mặt 6 chấm”.
Ta có $P(E) = \frac{1}{6}$. $X$ là số lần xuất hiện biến cố $E$ trong 18 lần thực hiện lặp lại phép thử $T$ một cách độc lập. Theo NHận xét (sau HĐ2), khi đó $X$ là biến ngẫu nhiên có phân bố nhị thức với $n = 18$; $p = \frac{1}{6}$.
- b) Gọi $E$ là biến cố “Người chơi thẳng”. Ta có $E = \{X \ge 3\}$.
Biến cố đối $\bar{E}$: “Người chơi thua cuộc” là biến cố $\{X \le 2\}$.
Theo chú ý về phân bố nhị thức, ta có:
$$
P(X \le 2) = \left(\frac{5}{6}\right)^{18} + C_{18}^{1} \cdot \frac{1}{6} \cdot \left(\frac{5}{6}\right)^{17} + C_{18}^{2} \cdot \left(\frac{1}{6}\right)^{2} \cdot \left(\frac{5}{6}\right)^{16}.
$$

Do đó
$$
\begin{aligned} P(E) &= 1 - P(\bar{E}) = 1 - \left(\frac{5}{6}\right)^{18} - C_{18}^{1} \cdot \frac{1}{6} \cdot \left(\frac{5}{6}\right)^{17} - C_{18}^{2} \left(\frac{1}{6}\right)^{2} \cdot \left(\frac{5}{6}\right)^{16} \\ &= 1 - \frac{5^{18}}{6^{18}} - \frac{18 \cdot 5^{17}}{6^{18}} - \frac{153 \cdot 5^{16}}{6^{18}} = \frac{6^{18} - 5^{18} - 18 \cdot 5^{17} - 153 \cdot 5^{16}}{6^{18}} \approx 0,5973. \end{aligned}
$$

- c) Áp dụng công thức tính $E(X)$ và $V(X)$ ta có:
$$
E(X) = n \cdot p = 18 \cdot \frac{1}{6} = 3;
$$

$$
V(X) = n \cdot p(1-p) = 18 \cdot \frac{1}{6} \cdot \frac{5}{6} = 2,5;
$$

$$
\sigma(X) = \sqrt{2,5} \approx 1,5811.
$$

---
*19*

