# Bai 26 Biến cố và định nghĩa cổ điển của xác suất

================================================================================

BÀI TẬP CUỐI CHƯƠNG VIII
## A - TRẮC NGHIỆM

- 8.17. Số cách cắm 4 bông hoa khác nhau vào 4 bình hoa khác nhau (mối bông hoa cắm vào một bình) là
- A. 16.
- B. 24.
- C. 8.
- D. 4.
- 8.18. Số các số có ba chữ số khác nhau, trong đó các chữ số đều lớn hơn 0 và nhỏ hơn hoặc bằng 5 là
- A. 120.
- B. 60.
- C. 720.
- D. 2.
- 8.19. Số cách chọn 3 bạn học sinh đi học bơi từ một nhóm 10 bạn học sinh là
- A. 3 628 800.
- B. 604 800.
- C. 120.
- D. 720.
- 8.20. Bạn An gieo một con xúc xắc hai lần. Số các trường hợp để tổng số chấm xuất hiện trên con xúc xắc bằng 8 qua hai lần gieo là
- A. 36.
- B. 6.
- C. 5.
- D. 4.
- 8.21. Hệ số của $x^4$ trong khai triển nhị thức $(3x - 4)^5$ là
- A. 1 620.
- B. 60.
- C. -60.
- D. -1 620.
## B - TỰ LUẬN

- 8.22. a) Có bao nhiêu cách viết một dãy 5 chữ cái in hoa từ bảng chữ cái tiếng Anh (gồm 26 chữ cái)?
b) Có bao nhiêu cách viết một dãy 5 chữ cái in hoa khác nhau từ bảng chữ cái tiếng Anh (gồm 26 chữ cái)?
- 8.23. Từ các chữ số: 1; 2; 3; 4; 5; 6.
a) Có thể lập được bao nhiêu số có ba chữ số khác nhau?
b) Có thể lập được bao nhiêu số có ba chữ số khác nhau và chia hết cho 3?
- 8.24. Tế bào A có $2n = 8$ nhiễm sắc thể (NST), và nguyên phân 5 lần liên tiếp. Tế bào B có $2n = 14$ NST và nguyên phân 4 lần liên tiếp. Tính và so sánh tổng số NST trong tế bào A và trong tế bào B được tạo ra.
- 8.25. Lớp 10B có 40 học sinh gồm 25 nam và 15 nữ. Hỏi có bao nhiêu cách chọn 3 bạn tham gia vào đội thiện nguyên của trường trong mỗi trường hợp sau?
a) Ba học sinh được chọn là bất kì.
b) Ba học sinh được chọn gồm 1 nam và 2 nữ.
c) Có ít nhất một nam trong ba học sinh được chọn.
- 8.26. Trong khai triển nhị thức Newton của $(2x + 3)^5$, hệ số của $x^4$ hay hệ số của $x^3$ lớn hơn?
---
*76*

## CHƯƠNG IX # TÍNH XÁC SUẤT THEO ĐỊNH NGHĨA CỔ ĐIỂN

Lí thuyết Xác suất là một ngành toán học nghiên cứu các hiện tượng ngẫu nhiên. Nhà toán học Pháp P. S. Laplace đã viết “Lí thuyết Xác suất ra đời từ việc nghiên cứu các trò chơi may rủi, đã và đang trở thành một trong những đối tượng quan trọng nhất của tri thức nhân loại. Perần lớn những vấn đề quan trọng nhất của cuộc sống là những bài toán của Lí thuyết Xác suất”.
Chương này giới thiệu định nghĩa cổ điển của xác suất, phương pháp tổ hợp và sơ đồ hình cây để tính xác suất theo định nghĩa cổ điển.
> *P. S. Laplace (1749 - 1827)*

## 26

## BIẾN CỐ VÀ ĐỊNH NGHĨA CỔ ĐIỂN CỦA XÁC SUẤT

### THUẬT NGỮ

- Biến cố đối
- Định nghĩa cổ điển của xác suất
- Nguyên lí xác suất bé
### KIỂN THỨC, KĨ NĂNG

- nhận biết một số khái niệm: Phép thử ngẫu nhiên, không gian mẫu, biến cố là tập con của không gian mẫu, biến cố đối, định nghĩa cổ điển của xác suất, nguyên lí xác suất bé.
- Mô tả không gian mẫu, biến cố trong một số phép thử đơn giản.
- Mô tả tính chất cơ bản của xác suất.
Khi tham gia một trò chơi bốc tham trúng thưởng, mỗi người chơi chọn một bộ 6 số đối một khác nhau từ 45 số: 1; 2; ...; 45, chẳng hạn bạn An chọn bộ số {5; 13; 20; 31; 32; 35}.
Sau đó, người quản trò bốc ngẫu nhiên 6 quả bóng (không hoàn lại) từ một thùng kín 45 quả bóng như nhau ghi các số 1; 2; ...; 45. Bộ 6 số ghi trên 6 quả bóng đó được gọi là bộ số trúng thưởng.
Nếu bộ số của người chơi trúng với bộ số trúng thưởng thì người chơi trúng giải độc đắc; nếu trúng với 5 số của bộ số trúng thưởng thì người chơi trúng giải nhất.
Tính xác suất bạn An trúng giải độc đắc, giải nhất khi chơi.
Trong bài học này, ta sẽ tìm hiểu một số khái niệm cơ bản và định nghĩa cổ điển của xác suất, từ đó giúp ta có cơ sở trả lời câu hỏi nêu trên.
---
*77*

## 1. BIỂN CỐ

Ở lớp 9 ta đã biết những khái niệm quan trọng sau:
- Phép thử ngẫu nhiên (gọi tắt là phép thử) là một thí nghiệm hay một hành động mà kết quả của nó không thể biết được trước khi phép thử được thực hiện.
- Không gian mẫu của phép thử là tập hợp tất cả các kết quả có thể khi thực hiện phép thử. Không gian mẫu của phép thử được kí hiệu là $\Omega$.
- Kết quả thuận lợi cho một biến cố $E$ liên quan tới phép thử $T$ là kết quả của phép thử $T$ làm cho biến cố đó xảy ra.
**Chú ý.** Ta chỉ xét các phép thử mà không gian mẫu gồm hữu hạn kết quả.
- Ví dụ 1. Một tổ trong lớp 10A có ba học sinh nữ là Hương, Hồng, Dung và bốn học sinh nam là Sơn, Tùng, Hoàng, Tiến. Giáo viên chọn ngẫu nhiên một học sinh trong tổ đó để kiểm tra vở bài tập. Phép thử ngẫu nhiên là gì? Mô tả không gian mẫu.
**Giải**
Phép thử ngẫu nhiên là chọn ngẫu nhiên một học sinh trong tổ để kiểm tra vở bài tập.
Không gian mẫu là tập hợp tất cả các học sinh trong tổ.
Ta có $\Omega = \{\text{Hương; Hồng; Dung; Sơn; Tùng; Hoàng; Tiến}\}$.
- HĐ1. Trở lại Ví dụ 1, xét hai biến cố sau:
A: “Học sinh được gọi là một bạn nữ”;
B: “Học sinh được gọi có tên bắt đâu bằng chữ H”.
Hãy liệt kê các kết quả thuận lợi cho biến cố $A, B$.
Theo định nghĩa, ta thấy mỗi kết quả thuận lợi cho biến cố $E$ chính là một phần tử thuộc không gian mẫu $\Omega$. Do đó về mặt toán học, ta có:
Mối biến cố là một tập con của không gian mẫu $\Omega$. Tập con này là tập tất cả các kết quả thuận lợi cho biến cố đó.
> *Không gian mẫu $\Omega$ và biến cố $E$*

Nhận xét. Biến cố chắc chắn là tập $\Omega$, biến cố không thể là tập $\emptyset$.
- Ví dụ 2. Trở lại tình huống mở đâu về trò chơi bốc tham trúng thưởng.
- a) Phép thử là gì? Mô tả không gian mẫu $\Omega$.
- b) Gọi $F$ là biến cố: “Bạn An trúng giải độc đắc”. Hỏi $F$ là tập con nào của không gian mẫu?
- c) Gọi $G$ là biến cố: “Bạn An trúng giải nhất”. Hãy chỉ ra ba phần tử của tập $G$. Từ đó, hãy mô tả tập hợp $G$ bằng cách chỉ ra tính chất đặc trưng cho các phần tử của tập $G$.
**Giải**
- a) Phép thử là chọn ngẫu nhiên 6 số trong 45 số: 1; 2;... ; 45. Không gian mẫu $\Omega$ là tập hợp tất cả các tập con có sáu phần tử của tập $\{1; 2;...; 44; 45\}$.
- b) $F = \{5; 13; 20; 31; 32; 35\}$.
---
*78*

c) Ba phần tử thuộc $G$ chẳng hạn là:
$\{6; 13; 20; 31; 32; 35\}; \{5; 7; 20; 31; 32; 35\}; \{5; 13; 8; 31; 32; 35\}$.
$G$ là tập hợp tất cả các tập con gồm sáu phần tử của tập $\{1; 2; 3; \dots; 45\}$ có tính chất: năm phần tử của nó thuộc tập $\{5; 13; 20; 31; 32; 35\}$ và một phần tử còn lại không thuộc tập $\{5; 13; 20; 31; 32; 35\}$.
- L induc 1. Phần thưởng trong một chương trình khuyếnmultiple của một siêu thị là: ti vi, bàn ghế, tử lạnh, máy tính, bếp từ, bộ bát đĩa. Ông Dùng tham gia chương trình được chọn ngẫu nhiên một mặt hàng.
a) Mô tả không gian mẫu.
b) Gọi $D$ là biến cố: “Ông Dùng chọn được mặt hàng là đồ điện”. Hỏi $D$ là tập con nào của không gian mẫu?
- H 02. Trở lại Ví dụ 1, hãy cho biết khi nào biến cố $C$: “Học sinh được gọi là một bạn nam” xảy ra?
Ta thấy biến cố $C$ xảy ra khi và chỉ khi biến cố $A$ không xảy ra.
Ta nói biến cố $C$ là biến cố đối của $A$.
Biến cố đối của biến cố $E$ là biến cố “$E$ không xảy ra”.
Biến cố đối của $E$ được kí hiệu là $\bar{E}$.
$\Omega$
Nhận xét. Nếu biến cố $E$ là tập con của không gian mẫu $\Omega$ thì biến cố đối $\bar{E}$ là tập tất cả các phần tử của $\Omega$ mà không là phần tử của $E$. vậy biến cố $\bar{E}$ là phần bù của $E$ trong $\Omega$: $\bar{E} = C_{\Omega}E$.
- Ví dụ 3. Gieo một con xúc xắc 6 mặt và quan sát số chấm xuất hiện trên con xúc xắc.
a) Mô tả không gian mẫu.
b) Gọi $M$ là biến cố: “Số chấm xuất hiện trên con xúc xắc là một số chData”. Nội dung biến cố đối $\bar{M}$ của $M$ là gì?
c) Biến cố $M$ và $\bar{M}$ là tập con nào của không gian mẫu?
Giải
a) Không gian mẫu $\Omega = \{1; 2; 3; 4; 5; 6\}$.
b) Biến cố đối $\bar{M}$ của $M$ là biến cố: “Số chấm xuất hiện trên con xúc xắc là một số lẻ”.
c) Ta có $M = \{2; 4; 6\} \subset \Omega$; $\bar{M} = C_{\Omega}M = \{1; 3; 5\} \subset \Omega$.
- L induc 2. Gieo một con xúc xắc. Gọi $K$ là biến cố: “Số chấm xuất hiện trên con xúc xắc là một số nguyên tố”.
a) Biến cố: “Số chấm xuất hiện trên con xúc xắc là một hợp số” có là biến cố $\bar{K}$ không?
b) Biến cố $K$ và $\bar{K}$ là tập con nào của không gian mẫu?
---
*79*

## 2. ĐỊNH NGHĨA CỔ ĐIỂN CỦA XÁC SUẤT

Ở lớp 9 ta đã học những kiến thức cơ bản sau:
- * Các kết quả có thể của phép thử $T$ gọi là đồng khả năng nếu chúng có khả năng xuất hiện như nhau.
- * Giả sử các kết quả có thể của phép thử $T$ là đồng khả năng. Khi đó xác suất của biến cố $E$ bằng tỉ số giữa số kết quả thuận lợi của $E$ và số kết quả có thể.
HĐ3. Một chứa 12 được đánh số 1; 2; 3; 4; 5; 6; 7; 8; 9; 10; 11; 12. Rút ngẫu nhiên từ đó một
- a) Mô tả không gian mẫu $\Omega$. Các kết quả có thể có đồng khả năng không?
- b) Xét biến cố $E$: “Rút được thẻ ghi số nguyên tố”. Biến cố $E$ là tập con nào của không gian mẫu?
- c) Phép thử có bao nhiêu kết quả có thể? Biến cố $E$ có bao nhiêu kết quả thuận lợi? Từ đó, hãy tính xác suất của biến cố $E$.
Ta đã biết không gian mẫu $\Omega$ của phép thử $T$ là tập hợp tất cả các kết quả có thể của $T$; biến cố $E$ liên quan đến phép thử $T$ là tập con của $\Omega$. Vì thế số kết quả có thể của phép thử $T$ chính là số phần tử tập $\Omega$; số kết quả thuận lợi của biến cố $E$ chính là số phần tử của tập $E$. Do đó, ta có định nghĩa cổ điển của xác suất như sau:
Cho phép thử $T$ có không gian mẫu là $\Omega$. Giả thiết rằng các kết quả có thể của $T$ là đồng khả năng. Khi đó nếu $E$ là một biến cố liên quan đến phép thử $T$ thì **xác suất** của $E$ được cho bởi công thức
$$
P(E) = \frac{n(E)}{n(\Omega)}
$$

trong đó $n(\Omega)$ và $n(E)$ tương ứng là số phần tử của tập $\Omega$ và tập $E$.
### NHận xét

- * Với mỗi biến cố $E$, ta có $0 \le P(E) \le 1$.
- * Với biến cố chắc chắn (là tập $\Omega$), ta có $P(\Omega) = 1$.
- * Với biến cố không thể (là tập $\emptyset$), ta có $P(\emptyset) = 0$.
Từ định nghĩa cổ điển của xác suất, hãy chứng minh các nhận xét trên.
Ví dụ 4. Gieo một đồng xu cân đối liên tiếp ba lần. Gọi $E$ là biến cố: “Có hai lần xuất hiện mặt sấp và một lần xuất hiện mặt ngửa”. Tính xác suất của biến cố $E$.
###

Kí hiệu S và N tương ứng là đồng xu ra mặt sấp và đồng xu ra mặt ngửa.
Không gian mẫu $\Omega = \{SSN; SNS; SNN; SSS; NSN; NNS; NNN; NSS\}$.
$E = \{SSN; SNS; NSS\}$.
Ta có $n(\Omega) = 8$; $n(E) = 3$. Do đồng xu cân đối nên các kết quả có thể là đồng khả năng.
$$
\text{Vậy } P(E) = \frac{n(E)}{n(\Omega)} = \frac{3}{8}.
$$

---
*80*

Ví dụ 5. Hai túi I và II chứa các tấm thẻ được đánh số. Túi I: {1; 2; 3; 4; 5}, túi II: {1; 2; 3; 4}. Rút ngẫu nhiên một tấm thẻ từ mỗi túi I và II. Tính xác suất để tổng hai số trên hai tấm thẻ lớn hơn 6.
Giải
Mô tả không gian mẫu $\Omega$ bằng cách lập bảng như sau.
<table><thead><tr><th>Túi II<br>Túi I</th><th>1</th><th>2</th><th>3</th><th>4</th></tr></thead><tbody><tr><th>1</th><td>(1, 1)</td><td>(1, 2)</td><td>(1, 3)</td><td>(1, 4)</td></tr><tr><th>2</th><td>(2, 1)</td><td>(2, 2)</td><td>(2, 3)</td><td>(2, 4)</td></tr><tr><th>3</th><td>(3, 1)</td><td>(3, 2)</td><td>(3, 3)</td><td>(3, 4)</td></tr><tr><th>4</th><td>(4, 1)</td><td>(4, 2)</td><td>(4, 3)</td><td>(4, 4)</td></tr><tr><th>5</th><td>(5, 1)</td><td>(5, 2)</td><td>(5, 3)</td><td>(5, 4)</td></tr></tbody></table>
Mối ô là một kết quả có thể. Có 20 ô, vậy $n(\Omega) = 20$.
Biến cố E: “Tổng hai số trên hai tấm thẻ lớn hơn 6” xảy ra khi tổng là một trong ba trường hợp:
Tổng bằng 7 gồm các kết quả: (3, 4); (4, 3); (5, 2).
Tổng bằng 8 gồm các kết quả: (4, 4); (5, 3).
Tổng bằng 9 có một kết quả: (5, 4).
Vậy biến cố $E = \{(3, 4); (4, 3); (5, 2); (4, 4); (5, 3); (5, 4)\}$. Từ đó $n(E) = 6$ và $P(E) = \frac{6}{20} = \frac{3}{10} = 0,3$.
Chú ý. Trong những phép thử đơn giản, ta đếm số phần tử của tập $\Omega$ và số phần tử của biến cố E bằng cách liệt kê ra tất cả các phần tử của hai tập hợp này.
L indun tập 3. Gieo đồng thời hai con xúc xắc cân đối. Tính xác suất để tổng số chấm xuất hiện trên hai con xúc xắc bằng 4 hoặc bằng 6.
## 3. NGUYÊN LÍ XÁC SUẤT BÉ

Qua thực tế người ta thấy rằng một biến cố có xác suất rất bé thì sẽ không xảy ra khi ta thực hiện một phép thử hay một vài phép thử. Từ đó người ta đã thua nhận nguyên lí sau đây gọi là nguyên lí xác suất bé:
Nếu một biến cố có xác suất rất bé thì trong một phép thử biến cố đó sẽ không xảy ra.
Chẳng hạn, xác suất một chiếc máy bay rơi là rất bé, khoảng 0,00000027. Eóm hành khách khi đi máy bay đều tin rằng biến cố: “Máy bay rơi” sẽ không xảy ra trong chuyển bay của mình, do đó người ta vẫn không ngần ngại đi máy bay.
Chú ý. Trong thực tế, xác suất của một biến cố được coi là bé phụ thuộc vào từng trường hợp cụ thể. Chẳng hạn, xác suất một chiếc điện thoại bị lối kĩ thuật là 0,001 được coi là rất bé, nhưng nếu xác suất cháy nổ động cơ của một máy bay là 0,001 thì xác suất này không được coi là rất bé.
---
*81*

