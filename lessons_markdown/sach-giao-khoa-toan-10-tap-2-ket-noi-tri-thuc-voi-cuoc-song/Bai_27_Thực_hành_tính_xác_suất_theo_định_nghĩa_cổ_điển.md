# Bai 27 Thực hành tính xác suất theo định nghĩa cổ điển

================================================================================

Vận dụng. Xác suất của biến cố có ý nghĩa thực tế như sau:
Giả sử biến cố A có xác suất $P(A)$. Khi thực hiện phép thử n lần ($n \ge 30$) thì số lần xuất hiện biến cố A sẽ xấp xỉ bằng $n \cdot P(A)$ (nói chung khi n càng lớn thì sai số tương đối càng bé).
Giả thiết rằng xác suất sinh con trai là 0,512 và xác suất sinh con là 0,488. Vận dụng ý nghĩa thực tế của xác suất, hãy ước tính trong số trẻ mới sinh với 10 000 bé thì có bao nhiêu bé trai.
Hướng dẫn. Gọi $n$ là số trẻ mới sinh. Ta coi mỗi lần sinh là một phép thử và biến cố liên quan đến phép thử là biến cố: “Sinh con”. Như vậy ta có $n$ phép thử. Ước tính $n$, từ đó ước tính số bé trai.
## BÀI TẬP

- 9.1. Chọn ngẫu nhiên một số nguyên dương không lớn hơn 30.
- a) Mô tả không gian mẫu.
- b) Gọi A là biến cố: “Số được chọn là số nguyên tố”. Các biến cố A và $\bar{A}$ là tập con nào của không gian mẫu?
- 9.2. Chọn ngẫu nhiên một số nguyên dương không lớn hơn 22.
- a) Mô tả không gian mẫu.
- b) Gọi B là biến cố: “Số được chọn chia hết cho 3”. Các biến cố B và $\bar{B}$ là các tập con nào của không gian mẫu?
- 9.3. Gieo đồng thời một con xúc xắc và một đồng xu.
- a) Mô tả không gian mẫu.
- b) Xét các biến cố sau:
- C: “Đồng xu xuất hiện mặt sấp”;
- D: “Đồng xu xuất hiện mặt ngửa hoặc số chấm xuất hiện trên con xúc xắc là 5”.
Các biến cố C, $\bar{C}$, D và $\bar{D}$ là các tập con nào của không gian mẫu?
- 9.4. Một Put có chứa một số bi xanh, bi đỏ, bi đen và bi trắng. Lấy ngẫu nhiên một viên bi từ trong Put.
- a) Gọi H là biến cố: “Bi lấy ra có màu đỏ”. Biến cố: “Bi lấy ra có màu xanh hoặc màu đen hoặc trắng” có phải là biến cố $\bar{H}$ hay không?
- b) Gọi K là biến cố: “Bi lấy ra có màu xanh hoặc màu trắng”. Biến cố: “Bi lấy ra màu đen” có phải là biến cố $\bar{K}$ hay không?
- 9.5. Hai bạn An và Bình mỗi người gieo một con xúc xắc cân đối. Tính xác suất để:
- a) Số chấm xuất hiện trên hai con xúc xắc bé hơn 3;
- b) Số chấm xuất hiện trên con xúc xắc mà An gieo lớn hơn hoặc bằng 5;
- c) Tích hai số chấm xuất hiện trên hai con xúc xắc bé hơn 6;
- d) Tổng hai số chấm xuất hiện trên hai con xúc xắc là một số nguyên tố.
---
*82*

Bài 27
THỰC HÀNH TÍNH XÁC SUẤT THEO ĐỊNH NGHĨA CỔ ĐIỂN
## THUẬT NGỮ

Xác suất của biến cố đối.
## KIỂN THỨC, KĨ NĂNG

- Tính xác suất trong một số bài toán đơn giản bằng phương pháp tổ hợp.
- Tính xác suất trong một số bài toán đơn giản bằng cách sử dụng sơ đồ hình cây.
- Nắm và vận dụng quy tắc tính xác suất của biến cố đối.
Trở lại tình huống mở đâu trong Barb 26. Hãy tính xác suất trúng giải độc đắc, trúng giải nhất của bạn An khi chọn bộ số {5; 13; 20; 31; 32; 35}.
## 1. SỬ DỤNG PHƯƠNG PHÁP TỔ HỢP

HĐ1. Theo định nghĩa cổ điển của xác suất, để tính xác suất của biến cố F: “Bạn An trúng giải độc đắc” và biến cố G: “Bạn An trúng giải nhất” ta cần xác định $n(\Omega)$, $n(F)$ và $n(G)$. Liệu có thể tính $n(\Omega)$, $n(F)$ và $n(G)$ bằng cách liệt kê ra hết các phần tử của $\Omega$, F và G rồi kiểm đếm được không?
Trong nhiều bài toán, để tính số phần tử của không gian mẫu, của các biến cố, ta thường sử dụng các quy tắc đếm, các công thức tính số hoán vị, chỉnh hợp và tổ hợp.
Đôi khi người ta gọi Đại số tổ hợp là “sự kiểm đếm không cần phải liệt kê”.
Ví dụ 1. Một tổ trong lớp 10A có 10 học sinh trong đó có 6 học sinh nam và 4 học sinh nữ. Giáo viên chọn ngẫu nhiên 6 học sinh trong tổ đó để tham gia đội tình nguyên Mùa hè xanh. Tính xác suất của hai biến cố sau:
C: “6 học sinh được chọn đều là nam”;
D: “Trong 6 học sinh được chọn có 4 nam và 2 nữ”.
## Giải

Không gian mẫu là tập tất cả các tập con gồm 6 học sinh trong 10 học sinh. vậy
$$
n(\Omega) = C_{10}^{6} = 210.
$$

a) Tập C chỉ có một phần tử là tập 6 học sinh nam. vậy $n(C) = 1$, do đó $P(C) = \frac{1}{210}$.
b) Mỗi phần tử của D được hình thành từ hai công đoạn.
Công đoạn 1. Chọn 4 học sinh nam từ 6 học sinh nam, có $C_6^4 = 15$ (cách chọn).
Công đoạn 2. Chọn 2 học sinh nữ từ 4 học sinh nữ, có $C_4^2 = 6$ (cách chọn).
Theo quy tắc nhân, tập D có $15 \cdot 6 = 90$ (phần tử). vậy $n(D) = 90$. Từ đó $P(D) = \frac{90}{210} = \frac{3}{7}$.
---
*83*

- Luyên tập 1. Một tổ trong lớp 10B có 12 học sinh, trong đó có 7 học sinh nam và 5 học sinh nữ. Giáo viên chọn ngẫu nhiên 6 học sinh trong tổ để kiểm tra vở bài tập Toán. Tính xác suất để trong 6 học sinh được chọn số học sinh nữ bằng số học sinh nam.
## 2. SỬ DỤNG SƠ ĐỒ HÌNH CÂY

- H02. Trong trò chơi "Vòng quay may mắn", người chơi sẽ quay hai bánh xe. Mũi tên ở bánh xe thứ nhất có thể ở một trong hai vị trí: Loại xe 50 cc và Loại xe 110 cc. Mũi tên ở bánh xe thứ hai có thể ở một trong bốn vị trí: màu đen, màu trắng, màu đỏ và màu xanh. Vị trí của mũi tên trên hai bánh xe sẽ xác định người chơi nhận được loại xe nào, màu gì.
Phép thử T là quay hai bánh xe. Hãy vẽ sơ đồ hình cây mô tả các phần tử của không gian mẫu.
Trong một số bài toán, phép thử T được hình thành từ một vài phép thử, chẳng hạn: gieo xúc xắc liên tiếp bốn lần; lấy ba viên bi, mỗi viên từ một hội;... Khi đó ta sử dụng sơ đồ hình cây để có thể mô tả đầy đủ, trực quan không gian mẫu và biến cố cần tính xác suất.
- Ví dụ 2. Có bachiếch hộ. Hộp I có chứa ba viên bi: 1 viên màu đỏ, 1 viên màu xanh và 1 viên màu vàng. Hộp II chứa hai viên bi: 1 viên màu xanh và 1 viên màu vàng. Hộp III chứa hai viên bi: 1 viên màu đỏ và 1 viên màu xanh. Từ mỗi hộ ta lấy ngẫu nhiên một viên bi.
- a) Vẽ sơ đồ hình cây để mô tả các phần tử của không gian mẫu.
- b) Tính xác suất để trong ba viên bi lấy ra có đúng một viên bi màu xanh.
Giải
- a) Kí hiệu Đ, X, V tương ứng là viên bi màu đỏ, màu xanh và màu vàng.
Đường đi màu đỏ ứng với kết quả có thể ĐXĐ.
Các kết quả có thể là: ĐXĐ, ĐXX, ĐVĐ, ĐVX, XXĐ, XXX, XVĐ, XVX, VXĐ, VXX, VVĐ, VVX.
Do đó $\Omega = \{ĐXĐ; ĐXX; ĐVĐ; ĐVX; XXĐ; XXX; XVĐ; XVX; VXĐ; VXX; VVĐ; VVX\}$.
Vậy $n(\Omega) = 12$.
---
*84*

b) Gọi $K$ là biến cố: "Trong ba viên bi lấy ra có đúng một viên bi màu xanh". Ta có
$$
K = \{\text{ĐXĐ}; \text{ĐVX}; \text{XVĐ}; \text{VXĐ}; \text{VVX}\}.
$$

$$
P(K) = \frac{n(K)}{n(\Omega)} = \frac{5}{12}.
$$

- Luyên tập 2. Trở lại trò chơi “Vòng quay may mắn” ở HĐ2. Tính xác suất để người chơi nhận được loại xe 110 cc có màu trắng hoặc màu xanh.
- Luyên tập 3. Trong một cuộc tổng điều tra dân số, điều tra viên chọn ngẫu nhiên một gia đình có ba người con và quan tâm giới tính của ba người con này.
- a) Vẽ sơ đồ hình cây để mô tả các phần tử của không gian mẫu.
- b) Giả thiết rằng khả năng sinh con trai và khả năng sinh con là như nhau. Tính xác suất để gia đình đó có một con trai và hai con.
## 3. XÁC SUẤT CỦA BIẾN CỐ ĐỐI

- HĐ3. Cho $E$ là một biến cố và $\Omega$ là không gian mẫu. Tính $n(\bar{E})$ theo $n(\Omega)$ và $n(E)$.
Ta có công thức sau đây liên hệ giữa xác suất của một biến cố với xác suất của biến cố đối.
Cho $E$ là một biến cố. Xác suất của biến cố $\bar{E}$ liên hệ với xác suất của $E$ bởi công thức sau:
$$
P(\bar{E}) = 1 - P(E).
$$

- Ví dụ 3. Chọn ngẫu nhiên hai số từ tập $\{1; 2; \dots; 9\}$. Gọi $H$ là biến cố: "Trong hai số được chọn có ít nhất một số chắn".
- a) Mô tả không gian mẫu.
- b) Biến cố $\bar{H}$ là tập con nào của không gian mẫu?
- c) Tính $P(\bar{H})$ và $P(H)$.
Giải
- a) Không gian mẫu là tập tất cả các tập con có 2 phần tử của tập $\{1; 2; \dots; 8; 9\}$.
- b) Biến cố $\bar{H}$: "Cả hai số được chọn đều là số lẻ". Khi đó $\bar{H}$ là tập tất cả các tập con có 2 phần tử của tập số lẻ $\{1; 3; 5; 7; 9\}$.
- c) Ta có $n(\Omega) = C_9^2 = 36$, $n(\bar{H}) = C_5^2 = 10$. Vì vậy $P(\bar{H}) = \frac{10}{36} = \frac{5}{18}$.
$$
\text{Từ đó } P(H) = 1 - P(\bar{H}) = 1 - \frac{5}{18} = \frac{13}{18}.
$$

Chú ý. Trong một số bài toán, nếu tính trực tiếp xác suất của biến cố gặp khó khăn, ta có thể tính gián tiếp bằng cách tính xác suất của biến cố đối của nó.
---
*85*

- L induy tập 4. Có ba A, B, C. Hộp A có chứa ba thẻ mang số 1, số 2 và số 3. Hộp B chứa hai thẻ mang số 2 và số 3. Hộp C chứa hai thẻ mang số 1 và số 2. Từ mỗi ta rút ra ngẫu nhiên một thẻ.
- a) Vẽ sơ đồ hình cây để mô tả các phần tử của không gian mẫu.
- b) Gọi M là biến cố: “Trong ba thẻ rút ra có ít nhất một thẻ số 1”. Biến cố $\overline{M}$ là tập con nào của không gian mẫu?
- c) Tính $P(M)$ và $P(\overline{M})$.
- Vận dụng. Giải bài toán trong tình huống mở đầu.
Hướng dẫn. Vì $\Omega$ là tập tất cả các tập con có 6 phần tử của tập $\{1; 2;...; 44; 45\}$ nên
$$
n(\Omega) = C_{45}^{6}.
$$

Gọi F là biến cố: “Bạn An trúng giải độc đắc”. F là tập hợp có duy nhất một phần tử là tập $\{5; 13; 20; 31; 32; 35\}$. vậy $n(F) = 1$. Từ đó tính được $P(F)$.
Gọi G là biến cố: “Bạn An trúng giải nhất”. G là tập hợp tấp cả các tập con gồm sáu phần tử của tập $\{1; 2; 3;...; 45\}$ có tính chất:
- 1. Năm phần tử của G thuộc tập $\{5; 13; 20; 31; 32; 35\}$.
- 2. Một phần tử còn lại của G không thuộc tập $\{5; 13; 20; 31; 32; 35\}$.
Mối phần tử của G được hình thành từ hai công đoạn.
Công đoạn 1. Chọn năm phần tử trong tập $\{5; 13; 20; 31; 32; 35\}$, có $C_6^5 = 6$ (cách chọn).
Công đoạn 2. Chọn một phần tử còn lại trong 39 phần tử không thuộc tập $\{5; 13; 20; 31; 32; 35\}$, có $C_{39}^1 = 39$ (cách chọn).
Theo quy tắc nhân, tập G có $6 \cdot 39 = 234$ (phần tử). vậy $n(G) = 234$. Từ đó tính được $P(G)$.
## BÀI TẬP

- 9.6. Chọn ngẫu nhiên một gia đình có ba con và quan sát giới tính của ba người con này. Tính xác suất của các biến cố sau:
- a) A: “Con đâu là”;
- b) B: “Có ít nhất một người con trai”.
- 9.7. Mộtdng các tấm thẻ đánh số 10; 11;...; 20. Rút ngẫu nhiên từ hai tấm thẻ. Tính xác suất của các biến cố sau:
- a) C: “Cả hai thẻ rút được đều mang số lẻ”;
- b) D: “Cả hai thẻ rút được đều mang số chẫn”.
- 9.8. Mộtchiếchdng 6 viên bi trắng, 4 viên bi đỏ và 2 viên bi đen. Chọn ngẫu nhiên ra 6 viên bi. Tính xác suất để trong 6 viên bi đó có 3 viên bi trắng, 2 viên bi đỏ và 1 viên bi đen.
- 9.9. Gieo liên tiếp một con xúc xắc và một đồng xu.
- a) Vẽ sơ đồ hình cây mô tả các phần tử của không gian mẫu.
- b) Tính xác suất của các biến cố sau:
- F: “Đồng xu xuất hiện mặt ngửa”;
- G: “Đồng xu xuất hiện mặt sấp hoặc số chấm xuất hiện trên con xúc xắc là 5”.
---
*86*

- 9.10. Trên một phố có hai quán ăn X, Y. Ba bạn Sơn, Hải, Văn mỗi người chọn ngẫu nhiên một quán ăn.
- a) Vẽ sơ đồ hình cây mô tả các phần tử của không gian mẫu.
- b) Tính xác suất của biến cố “Hai bạn vào quán X, bạn còn lại vào quán Y”.
- 9.11. Gieo lần lượt hai con xúc xắc cân đối. Tính xác suất để ít nhất một con xúc xắc xuất hiện mặt 6 chấm.
- 9.12. Màu hạt của dot Hà Lan có hai hình là màu vàng và màu xanh tương ứng với hai loại gen là gen trội A và gen lặn a. Hình dạng hạt của dot Hà Lan có hai hình là hạt trơn và hạt nhăn tương ứng với hai loại gen là gen trội B và gen lặn b. Biết rằng, cây con lấy ngẫu nhiên một gen từ cây bố và một gen từ cây mẹ.
Phép thử là cho lai hai loại dot Hà Lan, trong đó cả cây bố và cây mẹ đều có gen là (Aa, Bb) và hình là hạt màu vàng và trơn. Giả sử các kết quả có thể là đồng khả năng. Tính xác suất để cây con cũng có hình là hạt màu vàng và trơn.
## Em có biết?

Năm 1652, nhà toán học Pascal nhận được mộtttức thư từ một nhà quý tộc nhờ ông giải đáp câu hỏi sau:
“Khi tham gia một trò chơi, người chơi được chọn một trong ba phương án sau:
- Phương án 1: Được gieo con xúc xắc cân đối liên tiếp 6 lần. Người chơi thắng nếu có ít nhất một lần xuất hiện mặt 6 chấm.
- Phương án 2: Được gieo con xúc xắc cân đối liên tiếp 12 lần. Người chơi thắng nếu có ít nhất hai lần xuất hiện mặt 6 chấm.
- Phương án 3: Được gieo con xúc xắc cân đối liên tiếp 18 lần. Người chơi thắng nếu có ít nhất ba lần xuất hiện mặt 6 chấm.
Người chơi nên chọn phương án nào?”
Pascal đã tính ra xác suất thắng của Phương án 1 là 0,665; của Phương án 2 là 0,619 và của Phương án 3 là 0,597. Do đó, ông khuyến nhà quý tộc nên chọn Phương án 1.
---
*87*

BÀI TẬP CUỐI CHƯƠNG IX
## A - TRẮC NGHIỆM

- 9.13. Một có bốn loại bi: bi xanh, bi đỏ, bi trắng và bi vàng. Lấy ngẫu nhiên ra một viên bi. Gọi E là biến cố: “Lấy được viên bi đỏ”. Biến cố đối của E là biến cố
- A. Lấy được viên bi xanh.
- B. Lấy được viên bi vàng hoặc bi trắng.
- C. Lấy được viên bi trắng.
- D. Lấy được viên bi vàng hoặc bi trắng hoặc bi xanh.
- 9.14. Rút ngẫu nhiên ra một thẻ từ một có 30 tấm thẻ được đánh số từ 1 đến 30. Xác suất để số trên tấm thẻ được rút ra chia hết cho 5 là
- A. $\frac{1}{30}$.
- B. $\frac{1}{5}$.
- C. $\frac{1}{3}$.
- D. $\frac{2}{5}$.
- 9.15. Gieo hai con xúc xắc cân đối. Xác suất để tổng số chấm xuất hiện trên hai con xúc xắc không lớn hơn 4 là
- A. $\frac{1}{7}$.
- B. $\frac{1}{6}$.
- C. $\frac{1}{8}$.
- D. $\frac{2}{9}$.
- 9.16. Một tổ trong lớp 10T có 4 bạn nữ và 3 bạn nam. Giáo viên chọn ngẫu nhiên hai bạn trong tổ đó tham gia đội làm báo của lớp. Xác suất để hai bạn được chọn có một bạn nam và một bạn nữ là
- A. $\frac{4}{7}$.
- B. $\frac{2}{7}$.
- C. $\frac{1}{6}$.
- D. $\frac{2}{21}$.
## B - TỰ LUẬN

- 9.17. Mộtbày thẻ màu xanh đánh số từ 1 đến 7; năm thẻ màu đỏ đánh số từ 1 đến 5 và hai thẻ màu vàng đánh số từ 1 đến 2. Rút ngẫu nhiên ra một tấm thẻ.
- a) Mô tả không gian mẫu.
- b) Mỗi biến cố sau là tập con nào của không gian mẫu?
- A: “Rút ra được thẻ màu đỏ hoặc màu vàng”;
- B: “Rút ra được thẻ mang số hoặc là 2 hoặc là 3”.
- 9.18. CóI vàII, mỗi chứa 5 tấm thẻ đánh số từ 1 đến 5. Từ mỗi, rút ngẫu nhiên ra một tấm thẻ. Tính xác suất để thẻ rút ra từII mang số lớn hơn số trên thẻ rút ra từI.
- 9.19. Gieo đồng thời hai con xúc xắc cân đối. Tính xác suất để:
- a) Tổng số chấm trên hai con xúc xắc bằng 8;
- b) Tổng số chấm trên hai con xúc xắc nhỏ hơn 8.
---
*88*

- 9.20. Dự báo thời tiết trong ba ngày thứ Hai, thứ Ba, thứ Tư của tuần sau cho biết, trong mỗi ngày này, khả năng có mưa và không mưa như nhau.
a) Vẽ sơ đồ hình cây mô tả không gian mẫu.
b) Tính xác suất của các biến cố:
F: "Trong ba ngày, có đúng một ngày có mưa";
G: "Trong ba ngày, có ít nhất hai ngày không mưa".
- 9.21. Gieo một đồng xu cân đối liên tiếp bốn lần.
a) Vẽ sơ đồ hình cây mô tả không gian mẫu.
b) Tính xác suất để trong bốn lần gieo đó có hai lần xuất hiện mặt sấp và hai lần xuất hiện mặt ngửa.
- 9.22. Chọn ngẫu nhiên 4 viên bi từ một túi 4 viên bi đỏ và 6 viên bi xanh đối một khác nhau. Gọi A là biến cố: "Trong bốn viên bi đó có cả bi đỏ và cả bi xanh". Tính $P(A)$ và $P(\bar{A})$.
## Em có biết?

Về một số thành tựu của nhà toán học Pascal
Năm 16 tuổi, Pascal công bố một công trình toán học có nhan đề "Về thiết diện của đường conic", trong đó ông đã chứng minh một định lí, sau này được gọi là "Định lí Pascal về lục giác thần kỉ". Từ định lí này, người ta đã rút ra 400 hệ quả thú vị về hình học. Năm 17 tuổi Pascal đã chế tạo ra chiếc máy tính đâu tiên trong lịch sử nhân loại làm được bốn phép tính cộng, trừ, nhân, chia.
Năm 28 tuổi, Pascal đã toán học hoá các trò chơi may rủi để khai sinh ra lí thuyết Xác suất. Không chỉ là một nhà toán học lớn, Pascal còn là một nhà triết học, nhà vật lí và nhà văn lớn. Một số câu nói nổi tiếng của Pascal:
"Con người chỉ là một cây sây, một vật rất yếu cuối của tự nhiên nhưng là một cây sây biết suy nghĩ"; "Trái tim có những lí lẽ mà lí trí không giải thích được".
(Theo review.siu.edu.vn/nhan-vat-su-kien/ và www.tudiendanhngon.vn/).
> *Blaise Pascal (1623 – 1662)*

---
*89*

## 1. KIỂM TRA TÍNH ĐÚNG ĐẤN CỦA MỘT KẾT QUẢ HÌNH HỌC THÔNG QUA NHỮNG VÍ DỤ CỤ THỂ

Trong chương trình, em đã được học nhiều kết quả hình học, chẳng hạn, các định lí sin, côsin, công thức tính diện tích tam giác. Tuy vậy, sách giáo khoa chủ yếu thua nhận chúng mà không nêu phép chứng minh đầy đủ. Macro dù trước khi chấp nhận các kết quả đó, em cũng đã có những hoạt động để hình thành kiến thức, nhưng sẽ giúp ích hơn nữa cho quá trình nhận thức, nếu em làm những “thực nghiệm” nhỏ để kiểm tra tính đúng đắn của chúng qua một số trường hợp cụ thể trong thực tế, hay trên hình vẽ.
Chẳng hạn, sử dụng các thước đo độ dài, góc và máy tính bỏ túi, em có thể kiểm tra:
- a) Định lí sin đối với một tam giác nội tiếp trong một đường tròn;
- b) Định lí côsin đối với một tam giác;
- c) Đẳng thức $ah_a = 2\sqrt{p(p-a)(p-b)(p-c)}$ đối với tam giác ABC.
Về nguyên tắc, bao giờ cũng có sai khác nhỏ giữa kết quả thực nghiệm và kết quả lí thuyết mà em đã học. Tuy vậy, nếu gặp sai khác lớn, em nên kiểm tra hoặc thực hiện lại các bước của quá trình thực nghiệm. Một điểm nữa cần lưu ý là nếu em sử dụng một thiết bị tính toán có lập trình thì rất có thể phần mềm tính toán đó có sử dụng chính công thức mà em đang muốn thực nghiệm. Tuy vậy, với mục đích học tập, thực nghiệm của em vẫn là hữu ích ngay cả trong trường hợp đó.
## 2. SỬ DỤNG KẾT QUẢ HÌNH HỌC ĐỂ TÍNH TOÁN TRONG ĐO ĐẠC THỰC TẾ

Trong hoạt động trải nghiệm này, em (nên thực hiện theo nhóm) tiến hành đo khoảng cách từ vị trí của em tới một vị trí nào đó khó đến được, nhưng có thể quan sát, và đo khoảng cách giữa hai vị trí mà em có thể quan sát được. Dụng cụ cần chuẩn bị gồm: Ba cọc tiêu, thước dây đo độ dài, thước đo góc, hai sợi dây, máy tính cầm tay. Em thực hiện các bước như đã được trình bày và thảo luận tronginedai.
## 3. GẤP GIẤY, ĐO ĐẠC VÀ XÁC ĐỊNH CÁC YẾU TỐ CỦA BA ĐƯỜNG CONIC

Trong hoạt động này, với một đường conic đã được vẽ trên giấy (không kèm theo các yếu tố tiêu điểm, tiêu cự, tham số tiêu, đường chuẩn), em hãy tìm cách xác định vị trí các tiêu điểm, tiêu cự (đối với elip, hyperbol), tiêu điểm, tham số tiêu, đường chuẩn (đối với parabol). Để thực hiện hoạt động này, em cần nhớ lại các kiến thức đã được học về các đường conic (cách chọn hệ trục toạ độ để đường conic có phương trình chính tắc, mối liên hệ giữa các hệ số trong phương trình chính tắc với các yếu tố tiêu điểm, tiêu cự, tham số tiêu, đường chuẩn). Ngoài ra, em cần lưu ý, mỗi elip, hyperbol có hai trục đối xứng, đó là đường thẳng đi
---
*91*

qua hai tiêu điểm và đường thẳng trung trực của đoạn thẳng nối hai tiêu điểm; mỗi parabol có một trục đối xứng, đó là đường thẳng đi qua tiêu điểm và vuông góc với đường chuẩn. Bằng cách gấp giấy, em có thể xác định được các trục đối xứng của một đường conic đã được vẽ trên giấy (em có thể dùng kim châm thùng giấy, hoặc dùng bút tô đâm đường conic, để có thể quan sát nó từ cả mặt sau của giấy).
Hướng dẫn:
Bước 1: Gấp giấy để xác định trục đối xứng của đường conic.
Bước 2: Chọn hệ trục toạ độ để với hệ trục đó, đường conic đang xét có phương trình chính tắc (chọn đơn vị đo, chẳng hạn, cm).
Bước 3: Gọi phương trình chính tắc của đường conic (theo đơn vị đo đã chọn).
Bước 4: Lấy các điểm thuộc đường conic và đo khoảng cách từ điểm đó tới các trục toạ độ (đối với elip, hyperbol cần lấy 2 điểm, đối với parabol chỉ cần lấy 1 điểm). Từ đó xác định toạ độ của các điểm vừa lấy.
Bước 5: Thay toạ độ của các điểm vừa lấy vào phương trình của đường conic để tính $a, b$ (đối với elip, hyperbol) và $p$ (đối với parabol).
Bước 6: Xác định phương trình chính tắc của đường conic, từ đó xác định vị trí các tiêu điểm, tiêu cự (đối với elip, hyperbol), tiêu điểm, đường chuẩn (đối với parabol).
## 4. THỰC HÀNH TRẢI NGHIỆM TRONG PHÒNG MÁY

Em thực hiện hoạt động này với phần mềm vẽ hình GeoGebra.
- Vẽ đường tròn $(A; R)$ và điểm $B$ nằm ngoài đường tròn đó. Lấy một điểm $C$ trên đường tròn $(A; R)$ và vẽ $M$ là giao điểm của $AC$ và đường trung trực của đoạn thẳng $BC$. Cho điểm $C$ thay đổi và dùng lệch tìm quỹ tích để thấy rằng $M$ thay đổi trên một nhánh hyperbol.
- Vẽ đường tròn $(A; R)$ và điểm $B$ nằm trong đường tròn đó. Lấy một điểm $C$ trên đường tròn $(A; R)$ và vẽ $M$ là giao điểm của $AC$ và đường trung trực của đoạn thẳng $BC$. Cho điểm $C$ thay đổi và dùng lệch tìm quỹ tích để thấy rằng $M$ thay đổi trên một elip.
- Vẽ một số đường tròn $(\omega_1), (\omega_2), (\omega_3),...$ có cùng tâm $O_1$ tương ứng có bán kính $R_1, R_1 + a, R_1 + 2a, ...$ và một số đường tròn $(\Omega_1), (\Omega_2), (\Omega_3),...$ có cùng tâm $O_2$, tương ứng có bán kính $R_2, R_2 + a, R_2 + 2a, ...$ ($R_1 \neq R_2$). Khi đó, em sẽ quan sát thấy các catch giao điểm $A_1, B_1; A_2, B_2; A_3, B_3;...$ tương ứng của $(\omega_1)$ và $(\Omega_1)$; $(\omega_2)$ và $(\Omega_2)$; $(\omega_3)$ và $(\Omega_3);...$ là cùng thuộc một nhánh của một hyperbol. Kết quả này tương ứng với một hiện tượng vật lí mà em có thể quan sát được: Ném hai hòn sỏi (bằng nhau) xuống mặt hồthì em sẽ thấy hai họ đường tròn nước và nói chung giao của chúng tạo nên một đường hyperbol.
Chú ý. Em hoàn toàn có thể chứng minh được các kết quả quan sát nói trên.
---
*92*

ƯỚC TÍNH SỐ CÁ THỂ TRONG MỘT QUẦN THỂ
Trong nghiên cứu về những quần thể động vật, một vấn đề quan trọng là ước tính số cá thể trong quần thể. Một phương pháp được sử dụng là đánh dấu và bắt lại.
Phương pháp này gồm hai bước như sau:
Bước 1. Chọn $M$ cá thể từ quần thể, đánh dấu và thỏa chúng trở lại quần thể.
Bước 2. Sau một thời gian, chọn ngẫu nhiên $n$ cá thể trong quần thể. Gọi $k$ là số cá thể được đánh dấu trong $n$ cá thể đó.
Ở bước 2, xét phép thử: chọn ngẫu nhiên một cá thể từ quần thể và xét biến cố $A$: “Cá thể có được đánh dấu”. Gọi $N$ là số cá thể trong quần thể. Xác suất của $A$ là $P(A) = \frac{M}{N}$.
Trong $n$ cá thể được chọn số cá thể được đánh dấu là $k$ xấp xỉ với $n \cdot P(A) = n \cdot \frac{M}{N}$ (xem mục Vận dụnginedi 26). Do vậy $N$ được ước tính bởi công thức
$$
N \approx M \cdot \frac{n}{k}
$$

Ví dụ. Để ước tính số cá chưa biết trong một hồ nuôi cá, người ta đánh bắt 1 200 con, đánh dấu chúng rồi thỏa lại xuống hồ. Đánh bắt lần thứ hai được 1 300 con, thấy trong đó có 110 con có đánh dấu. Từ đó, ước tính số cá trong hồ là $1200 \cdot \frac{1300}{110} \approx 14182$ (con).
Chúng ta áp dụng phương pháp trên thông qua hoạt động sau đây.
## HOẠT ĐỘNG 1. Ước tính số hạt lạc trong một hội

Chuẩn bị:
- Cốc;
- Giấy, bút;
- Một Puti lạc.
## Tiến hành

Bước 1. Lấy ra 1 cốc lạc từ trong Puti, đấm số lượng và đánh dấu từng hạt lạc.
Bước 2. Đổ lạc đã được đánh dấu vào lại trong Puti và xáo trộn đều.
Bước 3. Lấy ra half cốc lạc, đấm tổng số hạt lạc và số hạt lạc có đánh dấu trong cốc.
Gọi $N$ là tổng số hạt lạc trong Puti ban đầu. Hãy dùng kết quả đấm được ở bước 3 để ước tính $N$.
---
*93*

## HOẠT ĐỘNG 2. Đánh giá sai số của ước tính

Trong tiết thực hành trải nghiệm của lớp 10A, tổ của Hà đã thực hiện các bước trên, trong đó lặp lại bước 3 thêm hai lần: lần hai lấy 1 cốc lạc, lần ba lấy 1,5 cốc lạc và thu được kết quả như sau:
<table><thead><tr><td>Lần thứ</td><td>Số hạt (n)</td><td>Số hạt có đánh dấu (k)</td></tr></thead><tbody><tr><td>1</td><td>51</td><td>4</td></tr><tr><td>2</td><td>103</td><td>11</td></tr><tr><td>3</td><td>155</td><td>16</td></tr></tbody></table>
> *Bảng 1. Kết quả thí nghiệm*

Giả sử số hạt lạc trong túidung là 1 000 (N = 1 000) và số hạt được đánh dấu là 100 (M = 100).
Kí hiệu $\hat{N}$ là số quy tròn đến hàng đơn vị của đại lượng $M \cdot \frac{n}{k}$.
Dựa vào dữ liệu trong Bảng 1, em hãy hoàn thành bảng tính theo mẫu sau:
<table><thead><tr><td>Lần</td><td>N</td><td>M</td><td>n</td><td>k</td><td>Ñ</td><td>Sai số tuyệt đối</td><td>Sai số tương đối</td></tr></thead><tbody><tr><td>1</td><td>1 000</td><td>100</td><td>51</td><td>4</td><td>?</td><td>?</td><td>?</td></tr><tr><td>2</td><td>1 000</td><td>100</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td></tr><tr><td>3</td><td>1 000</td><td>100</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td></tr></tbody></table>
> *Bảng 2. Tính sai số*

Em có nhận xét gì về sai số của việc tính xấp xỉ số hạt lạc trong túi khi n càng lớn?
### Em có biết?

Phương pháp đánh dấu và bắt lại còn có tên là phương pháp Petersen, đặt theo tên người có ý tưởng đánh dấu cá thể trong một nghiên cứu năm 1894. Macro dù mục đích trong nghiên cứu này là ước tính tỉ lệ cá thể bị chết, công thức ước tính N vẫn được gọi là ước lượng Petersen. Những ứng dụng đâu tiên của công thức này được thực hiện trên một số quần thể động vật như cá hồi, vịt.
Từ giữa thế kỉ XX, các nhà nghiên cứu không chỉ sử dụng phương pháp đánh dấu và bắt lại trong nghiên cứu những quần thể động vật mà còn phát triển nó để sử dụng vào việc giải quyết những vấn đề về sức khoẻ con người và một số lĩnh vực khác.
---
*94*

BÀI TẬP ÔN TẬP CUỐI NĂM
## A - TRẮC NGHIỆM

- 1. Cho hệ bất phương trình bậc nhất hai ẩn $\begin{cases} x + y > 2 \\ x - y \le 1 \end{cases}$. Điều nào sau đây thuộc�miền nghiệm của hệ bất phương trình đã cho?
- A. (1; 1).
- B. (2; 0).
- C. (3; 2).
- D. (3; -2).
- 2. Cho tam giác $ABC$. Có bao nhiêu điểm $M$ thoả mãn $|\overline{MA} + \overline{MB} + \overline{MC}| = 3$?
- A. Vô số.
- B. 1.
- C. 2.
- D. 3.
- 3. Biết rằng parabol $y = x^2 + bx + c$ có định là $l(1; 4)$. Khi đó giá trị của $b + c$ là
- A. 1.
- B. 2.
- C. 3.
- D. 4.
- 4. Trong mặt phẳng toạ độ $Oxy$, cho đường thẳng $\Delta: x + 2y - 5 = 0$. Tìmoormenhedestesai trong cácoormenhedestesau:
- A. Vecto $\vec{n} = (1; 2)$ là một vecto pháp tuyến của $\Delta$.
- B. Vecto $\vec{u} = (2; -1)$ là một vecto chỉ phương của $\Delta$.
- C. Đường thẳng $\Delta$ song song với đường thẳng $d$: $\begin{cases} x = 1 - 2t \\ y = 1 + t \end{cases}$.
- D. Đường thẳng $\Delta$ có hệ số góc $k = 2$.
- 5. Trong khai triển nhị thức Newton của $(2 + 3x)^4$, hệ số của $x^2$ là
- A. 9
- B. $C_4^2$.
- C. $9C_4^2$.
- D. $36C_4^2$.
- 6. Một tổ gồm 7 nam và 3 nữ. Chọn ngẫu nhiên hai người. Xác suất để trong hai người được chọn có ít nhất một nữ là
- A. $\frac{7}{15}$.
- B. $\frac{8}{15}$.
- C. $\frac{1}{15}$.
- D. $\frac{2}{15}$.
## B - TỰ LUẬN

- 7. Cho cácoormenhedestesau:
P: "Tam giác $ABC$ là tam giác vuông tại $A$";
Q: "Tam giác $ABC$ có các cạnh thoả mãn $AB^2 + AC^2 = BC^2$".
a) Hãy phát biểu cácoormenhedestesau: $P \Rightarrow Q$, $Q \Rightarrow P$, $P \Leftrightarrow Q$, $\overline{P} \Rightarrow \overline{Q}$. Xét tính đúng sai của cácoormenhedestesau.
b) Dùng các khái niệm "điều kiện cần" và "điều kiện đủ" để diễn tảoormenhedestesau $P \Rightarrow Q$.
c) Gọi $X$ là tập hợp các tam giác $ABC$ vuông tại $A$, $Y$ là tập hợp các tam giác $ABC$ có trung tuyến $AM = \frac{1}{2}BC$. Nêu mối quan hệ giữa hai tập hợp $X$ và $Y$.
---
*95*

- 8. a) Biểu diễn miền nghiệm $D$ của hệ bất phương trình bậc nhất hai ẩn sau:
$$
\begin{cases} x + y \le 6 \\ 2x - y \le 2 \\ x \ge 0 \\ y \ge 0. \end{cases}
$$

- b) Từ kết quả câu a, tìm giá trị lớn nhất và giá trị nhỏ nhất của biểu thức $F(x, y) = 2x + 3y$ trên miền $D$.
- 9. Cho hàm số $y = f(x) = ax^2 + bx + c$ với đồ thị là parabol ($P$) có định $I\left(\frac{5}{2}; -\frac{1}{4}\right)$ và đi qua điểm $A(1; 2)$.
- a) Biết rằng phương trình của parabol có thể viết dưới dạng $y = a(x - h)^2 + k$, trong đó $I(h; k)$ là toạ độ định của parabol. Hãy xác định phương trình của parabol ($P$) đã cho và vẽ parabol này.
- b) Từ parabol ($P$) đã vẽ ở câu a, hãy cho biết khoảng đồng biến và khoảng nghịch biến của hàm số $y = f(x)$.
- c) bất phương trình $f(x) \ge 0$.
- 10. các phương trình chứa căn thức sau:
a) $\sqrt{2x^2 - 6x + 3} = \sqrt{x^2 - 3x + 1}$;

b) $\sqrt{x^2 + 18x - 9} = 2x - 3$.

- 11. Từ các chữ số 0; 1; 2; ...; 9, có thể lập được tất cả bao nhiêu số tự nhiên nhỏ hơn 1 000, chia hết cho 5 và gồm các chữ số khác nhau?
- 12. Viết khai triển nhị thức Newton của $(2x - 1)^n$, biết $n$ là số tự nhiên thoả mãn $A_n^2 + 24C_n^1 = 140$.
- 13. Từ các công thức tính diện tích tam giác đã được học, hãy chứng minh rằng, trong tam giác $ABC$, ta có
$$
r = \frac{\sqrt{(b+c-a)(c+a-b)(a+b-c)}}{2\sqrt{a+b+c}}.
$$

- 14. Cho hình vuông $ABCD$ có cạnh bằng $a$. Gọi $M, N$ tương ứng là trung điểm của các cạnh $AB, BC$.
- a) Biểu thị các vecto $\overline{DM}, \overline{AN}$ theo các vecto $\overline{AB}, \overline{AD}$.
- b) Tính $\overline{DM} \cdot \overline{AN}$ và tìm góc giữa hai đường thẳng $DM$ và $AN$.
- 15. Trong mặt phẳng toạ độ, cho tam giác $ABC$ có ba định $A(-1; 3), B(1; 2), C(4; -2)$.
- a) Viết phương trình đường thẳng $BC$.
- b) Tính diện tích tam giác $ABC$.
- c) Viết phương trình đường tròn có tâm $A$ và tiếp xúc với đường thẳng $BC$.
- 16. Trên mặt phẳng toạ độ, hai vật thể khởi hành cùng lúc tại hai địa điểm $A(1; 1)$ và $B(-1; 2)$ với các vecto vận tốc tương ứng là $\vec{v}_A = (1; 2), \vec{v}_B = (1; -4)$. Hỏi hai vật thể đó có gặp nhau hay không?
---
*96*

- 17. Trong, một âm thanh cầu cứu phát ra từ một vị trí trong rừng và đã được hai trạm ghi tín hiệu ở các vị trí A, B nhận được. Khoảng cách giữa hai trạm là 16 km và trạm ở vị trí A nhận được tín hiệu sớm hơn 6 giây so với trạm ở vị trí B. Giả sử vận tốc âm thanh là 1 236 km/h. Hãy xác định phạm vi tìm kiếm vị trí phát ra âm thanh đó.
- 18. Các nhà toán học cổ đại Trung Quốc đã dùng phân số $\frac{22}{7}$ để xấp xỉ cho $\pi$.
- a) Cho biết điểm là số đúng, điểm là số gần đúng.
- b) Đánh giá sai số tuyệt đối, sai số tương đối của giá trị gần đúng này, biết
$$
3,1415 < \pi < 3,1416.
$$

- 19. Tỉ lệ hộ nghèo (%) của 10 tỉnh/thành phố thuộc đồng bằng sông Hồng trong năm 2010 và năm 2016 được cho trong bảng sau:
<table><thead><tr><td>Tỉnh/ thành phố</td><td>Năm 2010</td><td>Năm 2016</td></tr></thead><tbody><tr><td>Hà Nội</td><td>5,3</td><td>1,3</td></tr><tr><td>V Phúc</td><td>10,4</td><td>2,9</td></tr><tr><td>Bắc Ninh</td><td>7,0</td><td>1,6</td></tr><tr><td>Hải Dương</td><td>10,8</td><td>2,3</td></tr><tr><td>Hải Phòng</td><td>6,5</td><td>2,1</td></tr><tr><td>Hưng Yên</td><td>11,1</td><td>2,6</td></tr><tr><td>Thái Bình</td><td>10,7</td><td>3,7</td></tr><tr><td>Hà Nam</td><td>12,0</td><td>4,4</td></tr><tr><td>Nam Định</td><td>10,0</td><td>3,0</td></tr><tr><td>Ninh Bình</td><td>12,2</td><td>4,3</td></tr></tbody></table>
(Theo Tổng cực Thống kê)
- a) Tính số trung bình và độ lệch chuẩn của tỉ lệ hộ nghèo các tỉnh/thành phố thuộc đồng bằng sông Hồng trong các năm 2010, 2016.
- b) Dựa trên kết quả nhận được, em có nhận xét gì về số trung bình và độ phân tán của tỉ lệ hộ�nghèo các tỉnh/thành phố thuộc đồng bằng sông Hồng trong các năm 2010 và 2016.
- 20. Chọn ngẫu nhiên ba số khác nhau từ 23 số nguyên dương đâu tiên. Tìm xác suất để tổng ba số chọn được là một số chẫn.
---
*97*

## BẢNG TRA CỨU THUẬT NGỮ

- B Bất phương trình bậc hai một ẩn 22 Biến cố (là tập con của không gian mẫu) 78 Biến cố đối 79 Biến số 6
- C Chỉnh hợp 67 Công thức tính khoảng cách từ một điểm đến một đường thẳng 40 Công thức tính góc giữa hai đường thẳng 38
- Đ Định nghĩa cổ điển của xác suất 80 Đồ thị của hàm số 7 Đường chuẩn của parabol 52 Đường conic 48
- E Elip 49
- G Góc giữa hai đường thẳng 37
- H Hàm số 6 Hàm số bậc hai 11 Hàm số bậc nhất trên từng khoảng 7 Hàm số cho bằng bảng 6 Hàm số cho bằng biểu đồ 6 Hàm số cho bằng công thức 6 Hàm số đồng biến 8 Hàm số nghịch biến 8 Hoán vị 66 Hypebol 50
- N Nguyên lí xác suất bé 81 Nhị thức Newton 72
- P Phương pháp tổ hợp 83 Phương trình chính tắc của elip 49
- Phương trình chính tắc của hypebol 51 Phương trình chính tắc của parabol 53 Phương trình đường tròn 43 Phương trình tham số của đường thẳng 34 Phương trình tổng quát của đường thẳng 32
- Q Quy tắc cộng 61 Quy tắc nhân 63
- S Sơ đồ hình cây 61
- T Tam thức bậc hai 19 Tập giá trị (của hàm số) 6 Tập xác định (của hàm số) 6 Tham số tiêu của parabol 52 Tiêu điểm của parabol 52 Tiêu điểm, tiêu cự của elip 49 Tiêu điểm, tiêu cự của hypebol 50 Tính chất cơ bản của xác suất 80 Tính chất quang học của các đường conic 54 Tổ hợp 68
- V Vecto chỉ phương của đường thẳng 32 Vecto pháp tuyến của đường thẳng 31 Vị trí tương đối giữa hai đường thẳng 36
- X Xác suất của biến cố đối 85
---
*98*

## BẢNG GIẢI THÍCH THUẬT NGỮ

<table><thead><tr><td>Thuật ngữ</td><td>Giải thích</td></tr></thead><tbody><tr><td>Biến cố đối</td><td>Biến cố đối của biến cố E là biến cố xảy ra khi và chỉ khi E không xảy ra.</td></tr><tr><td>Định lí về dấu của tam thức bậc hai</td><td>Định lí cho phép xác định dấu của tam thức bậc hai $f(x) = ax^2 + bx + c$ tuỳ theo dấu của hệ số $a$ và biệt thức $\Delta$ của nó.</td></tr><tr><td>Định nghĩa cổ điện của xác suất</td><td>Xác suất của biến cố E bằng tỉ số giữa số kết quả thuận lợi cho E và tổng số kết quả có thể.</td></tr><tr><td>Giải một phương trình</td><td>Tìm tất cả các nghiệm của nó (nghĩa là tìm tập hợp nghiệm).</td></tr><tr><td>Hai phương trình tương đương</td><td>Hai phương trình có cùng tập hợp nghiệm.</td></tr><tr><td>Nguyên lí xác suất bé</td><td>Nếu một biến cố có xác suất rất bé thì trong một phép thử biến cố đó sẽ không xảy ra.</td></tr><tr><td>Phép biến đổi tương đương một phương trình</td><td>Phép biến đổi phương trình đó thành một phương trình tương đương.</td></tr><tr><td>Phương pháp toạ độ trong mặt phẳng</td><td>Đưa vào mặt phẳng một hệ trục toạ độ và chuyển các đối tượng hình học sang đối tượng đại số tương ứng, từ đó dùng phương pháp và ngôn ngữ đại số để giải quyết các bài toán hình học.</td></tr><tr><td>Phương pháp tổ hợp</td><td>Sử dụng các quy tắc đếm, các công thức tính số hoán vị, chỉnh hợp và tổ hợp để tính số phần tử của không gian mẫu, của các biến cố.</td></tr><tr><td>Phương trình một ẩn x</td><td>Mệnh đề chứa biến có dạng $f(x) = g(x)$, trong đó $f(x)$ và $g(x)$ là những biểu thức của $x$.</td></tr><tr><td>Xác suất của biến cố đối</td><td>Tổng xác suất của biến cố E với xác suất của biến cố đối bằng 1.</td></tr><tr><td>Xét chiều biến thiên của hàm số</td><td>Tìm các khoảng đồng biến và các khoảng nghịch biến của hàm số.</td></tr></tbody></table>
---
*99*

Nhà xuất bản Giáo dục Việt Nam xin trân trọng cảm on các tác giả có tác phẩm, tư liệu được sử dụng, trích dẫn trong cuốn sách này.
## Chịu trách nhiệm xuất bản:

Chủ tịch Hội đồng Thành viên NGUYỄN ĐỨC THÁI Tổng Giám đốc HOÀNG LÊ BÁCH
## Chịu trách nhiệm nội dung:

Tổng Giám đốc HOÀNG LÊ BÁCH
Biên tập nội dung: HOÀNG VIỆT – LƯU THẾ SƠN
Biên tập mĩ thuật: NGUYỄN BÍCH LA
Thiết kế sách: TRẦN ANH MINH
Trình bày bìa: NGUYỄN BÍCH LA
Minh hoạ: BÙI VIỆT DUY
Sửa bản in: NGUYỄN NGỌC TÚ
Chế bản: CÔNG TY CỔ PHẦN MĨ THUẬT VÀ TRUYỀN THÔNG
Bản quyền © (2021) thuộc Nhà xuất bản Giáo dục Việt Nam.
Xuất bản phẩm đã đăng kí quyền tác giả. tất cả các phần của nội dung cuốn sách này đều không được sao chép, lưu trữ, chuyển thể dưới bất kì hình thức nào khi chưa có sự cho phép bằng văn bản của Nhà xuất bản Giáo dục Việt Nam.
## TOÁN 10 - TẬP HAI

Mã số: ...
In ... bản, (QĐ ...) khô 19 x 26,5 cm.
Đơn vị in: ...
Địa chỉ: ...
Số ĐKXB: .../CXBIPH/.../GD.
Số QĐXB: .../QĐ - GD - HN ngày ... tháng ... năm ....
In xong và nộp lưu chiếu tháng ... năm 20...
Mã số ISBN: ...
HUÂN CHƯƠNG HỐ CHÍ MINH
## BỘ SÁCH GIÁO KHOA LỚP 10 – KẾT NỐI TRI THỨC VỚI CUỘC SỐNG

- 1. Toán 10, tập một
- 2. Toán 10, tập hai
- 3. Chuyên đề học tập Toán 10
- 4. Ngữ văn 10, tập một
- 5. Ngữ văn 10, tập hai
- 6. Chuyên đề học tập Ngữ văn 10
- 7. Lịch sử 10
- 8. Chuyên đề học tập Lịch sử 10
- 9. Địa lí 10
- 10. Chuyên đề học tập Địa lí 10
- 11. Giáo dục Kinh tế và Pháp luật 10
- 12. Chuyên đề học tập Giáo dục Kinh tế và Pháp luật 10
- 13. Vật lí 10
- 14. Chuyên đề học tập Vật lí 10
- 15. Hoá học 10
- 16. Chuyên đề học tập Hoá học 10
- 17. Sinh học 10
- 18. Chuyên đề học tập Sinh học 10
- 19. Công nghệ 10 – kế và Công nghệ
- 20. Chuyên đề học tập Công nghệ 10 – kế và Công nghệ
- 21. Công nghệ 10 – Công nghệ trống trọt
- 22. Chuyên đề học tập Công nghệ 10 – Công nghệ trống trọt
- 23. Tin học 10
- 24. Chuyên đề học tập Tin học 10 – Định hướng Tin học ứng dụng
- 25. Chuyên đề học tập Tin học 10 – Định hướng Khoa học máy tính
- 26. Mĩ thuật 10 – kế mĩ thuật đa phương tiện
- 27. Mĩ thuật 10 – kế đố hoạ
- 28. Mĩ thuật 10 – kế thời trang
- 29. Mĩ thuật 10 – kế mĩ thuật sân khấu, điện ảnh
- 30. Mĩ thuật 10 – Lí luận và lịch sử mĩ thuật
- 31. Mĩ thuật 10 – Điều black
- 32. Mĩ thuật 10 – Kiến trúc
- 33. Mĩ thuật 10 – Hội hoạ
- 34. Mĩ thuật 10 – Đố hoạ (tranh in)
- 35. Mĩ thuật 10 – kế công nghiệp
- 36. Chuyên đề học tập Mĩ thuật 10
- 37. Âm 10
- 38. Chuyên đề học tập Âm 10
- 39. Hoạt động trải nghiệm, hướng nghiệp 10
- 40. Giáo dục thể chất 10 – Cấu lông
- 41. Giáo dục thể chất 10 – Bóng đá
- 42. Giáo dục Quốc phòng và An ninh 10
- 43. Tiếng Anh 10, tập một
- 44. Tiếng Anh 10, tập hai
### Các đơn vị đâu mối phát hành

- **Miền Bắc:** CTCP Đầu tư và Phát triển Giáo dục Hà Nội CTCP Sách và bị Giáo dục miền Bắc
- **Miền Trung:** CTCP Đầu tư và Phát triển Giáo dục Đà Nẵng CTCP Sách và bị Giáo dục miền Trung
- **Miền Nam:** CTCP Đầu tư và Phát triển Giáo dục Phương Nam CTCP Sách và bị Giáo dục miền Nam
- **Cửu Long:** CTCP Sách và bị Giáo dục Cửu Long
Sách điện tử: http://hanhtrangso.nxbgd.vn
Kích hoạt để mở học liệu điện tử: Cào lớp nhũ trên tem để nhận mã số. Truy cập http://hanhtrangso.nxbgd.vn và nhập mã số tại biểu tượng chia khoa.
Giá: ...... đ
