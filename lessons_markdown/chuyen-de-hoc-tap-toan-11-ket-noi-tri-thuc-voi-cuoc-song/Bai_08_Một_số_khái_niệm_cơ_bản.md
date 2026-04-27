# Bai 08 Một số khái niệm cơ bản

================================================================================

BÀI TẬP CUỐI CHUYÊN ĐỀ 1
- 1.27. Trong mặt phẳng toạ độ Oxy, cho đường thẳng $\Delta: 2x - y - 1 = 0$ và hai điểm $A(-1; 2)$, $B(-3; 4)$.
- a) Tìm toạ độ điểm $A'$ là ảnh của điểm $A$ qua phép đối xứng trục $\Delta$.
- b) Xác định điểm $M$ thuộc đường thẳng $\Delta$ sao cho $MA + MB$ đạt giá trị nhỏ nhất.
- 1.28. Trong mặt phẳng toạ độ Oxy, cho đường thẳng $d: 2x - y + 5 = 0$. Viết phương trình đường thẳng $d'$ là ảnh của đường thẳng $d$ qua phép tịnh tiến theo vecto $\vec{u}(-3; 4)$.
- 1.29. Trong mặt phẳng toạ độ Oxy, cho đường tròn $(C): x^2 + y^2 - 2x - 4y - 4 = 0$. Viết phương trình của đường tròn $(C')$ là ảnh của đường tròn $(C)$ qua phép đối xứng tâm $A(3; -3)$.
- 1.30. Trong mặt phẳng toạ độ Oxy, cho đường tròn $(C): (x - 1)^2 + (y + 2)^2 = 9$. Phép vị tự tâm $O(0; 0)$ với tỉ số $k = -2$ biến đường tròn $(C)$ thành đường tròn $(C')$. Viết phương trình đường tròn $(C')$.
- 1.31. Cho đường thẳng $d$ và hai điểm $A, B$ cùng thuộc một half mặt phẳng bờ $d$. Hai điểm $E, F$ thay đổi trên $d$ sao cho $\overline{EF}$ không đổi. Xác định vị trí của hai điểm $E, F$ để $AE + BF$ nhỏ nhất.
- 1.32. Cho tam giác $ABC$ nội tiếp đường tròn tâm $O$. Các định $B, C$ cố định còn định $A$ thay đổi trên đường tròn đó. Vẽ hình bình hành $ABCD$. Chứng minh rằng điểm $D$ luôn thuộc một đường tròn cố định.
- 1.33. Cho half đường tròn tâm $O$, đường kinh $AB$ và điểm $M$ trên half đường tròn đó. Dựng về phía ngoài của tam giác $ABM$ tam giác $AMN$ vuông cân tại $M$. Chứng minh rằng khi $M$ thay đổi trên half đường tròn thì điểm $N$ luôn thuộc một half đường tròn cố định.
- 1.34. Bằng quan sát và đo đạc, hãy cho biết hai hình sau (H.1.55) có đồng dạng với nhau hay không.
> *Hình 1.55*

---
*33*

## CHUYÊN ĐỀ 2 LÀM QUEN VỚI MỘT VÀI KHÁI NIỆM CỦA LÍ THUYẾT ĐỒ THỊ

> *Đường đi Hamilton trên khối thập nhị diện đều (khối 12 mặt đều)*

Chuyên đề này giới thiệu một vài khái niệm cơ bản và kết quả ban đâu của lí thuyết đồ thị, một nhánh của toán học rời rạc có nhiều ứng dụng trong thực tế, và áp dụng giải quyết bài toán tìm đường đi tối ưu trong một vài trường hợp đơn giản.
### Bass 8

### MỘT VÀI KHÁI NIỆM CƠ BẢN

#### THUẬT NGỮ

- Đồ thị
- Đỉnh, cạnh
- Đường đi, chu trình
- Bạc của đỉnh
#### KIẾN THỨC, KĨ NĂNG

Nhận biết một số khái niệm cơ bản: đồ thị, đỉnh, cạnh, đường đi, chu trình, bậc của đỉnh.
Trước khi vào một hội nghị, các đại biểu bắt tay nhau (hai người bắt tay nhau nhiều nhất 1 lần). Có một đại biểu không bắt tay ai hết và thấy rằng có 4 người bắt tay 4 lần, 5 người bắt tay 5 lần và 6 người bắt tay 6 lần. Nếu hội nghị có đúng 16 đại biểu thì ông ta đã đ nhầm. Vì sao có thể kết luận như vậy?
Những kiến thức ban đâu về lí thuyết đồ thị trong bài học này sẽ giúp chúng ta tìm được câu trả lời cho tình huống trên.
---
*34*

## # 1. ĐỒ THỊ

## a) Khái niệm đồ thị

### HĐ1. NHận biết khái niệm đồ thị

Có bốn bạn học sinh khối 11 là An, Bình, Cường và Dung, trong đó: An là bạn của Bình và Cường, nhưng không là bạn của Dung; Dung là bạn của Cường, nhưng không là bạn của Bình; Bình là bạn của Cường.
- a) Hãy biểu diễn mỗi bạn An, Bình, Cường, Dung bằng một điểm trên mặt phẳng và dùng chữ cái đâu (in hoa) trong tên của họ để đặt tên cho các điểm này.
- b) Nếu hai người là bạn của nhau, hãy nối các điểm biểu diễn tương ứng bằng một đoạn thẳng (hay đoạn đường cong).
- c) Từ hình vẽ thu được ở HĐ1b, hãy cho biết: ai có nhiều bạn nhất và ai có ít bạn nhất?
Hình vẽ thu được ở HĐ1b (diễn tả mối quan hệ bạn bè giữa bốn học sinh đã cho) gọi là một đồ thị. Tổng quát ta có định nghĩa sau:
Một đồ thị là một tập hợp hữu hạn các điểm (gọi là các định của đồ thị) cùng với tập hợp các đoạn đường cong hay thẳng (gọi là cạnh của đồ thị) có đâu mút tại các định của đồ thị.
**Chú ý.** Theo định nghĩa của đồ thị, các cạnh của đồ thị thẳng hay cong, dài hay ngắn, các định ở vị trí nào đều không quan trọng, mà bản chất là đồ thị có bao nhiêu định, bao nhiêu cạnh và định nào được nối với định nào.
Ta thường kí hiệu $V(G)$ là tập hợp các định và $E(G)$ là tập hợp các cạnh của đồ thị $G$, và viết $G = (V, E)$. Cạnh nối hai định $A$ và $B$ thường được kí hiệu là $AB$ hoặc $BA$, và khi đó $A$ và $B$ gọi là hai định kể nhau. Nếu hai đâu mút của cạnh trùng nhau tại định $C$ thì ta gọi cạnh ấy là một khuyến, kí hiệu là $CC$.
Hình 2.1 cho ta một đồ thị có 4 định là $A, B, C, D$ và 5 cạnh là $AB, AC, AD, BC$ và $CC$.
> *Hình 2.1*

### Ví dụ 1. Viết tập hợp các định và tập hợp các cạnh của đồ thị $G$ trong Hình 2.2.

####

Tập hợp các định của đồ thị $G$ là
$$
V(G) = \{A, B, C, D\}.
$$

Tập hợp các cạnh của đồ thị $G$ là
$$
E(G) = \{AB, AC, BC, CD\}.
$$

> *Hình 2.2*

---
*35*

- Luyên tập 1. Bảng F của giải vô dịch bóng đá thế giới World Cup 2018 gồm bốn đội: Đức, Hàn Quốc, Mexico và Thụy Biển. Biểu diễn các đội này bằng các điểm phân biệt kí hiệu lần lượt là D, H, M, T (vẽ sao cho không có ba điểm nào thẳng hàng để dễ quan sát) và nếu hai đội nào đấu với nhau thì ta nối hai điểm tương ứng bằng một đoạn thẳng, ta sẽ được một đồ thị G.
Viết tập hợp các đỉnh và tập hợp các cạnh của đồ thị G.
## b) Đơn đồ thị và đa đồ thị

- HĐ2. NHận biết khái niệm đơn đồ thị
Xét đồ thị cho trong Hình 2.2.
- a) Đồ thị trên có khuyến không?
- b) Có hai đỉnh nào của đồ thị được nối với nhau bằng nhiều hơn một cạnh không?
Một đồ thị không có khuyến, trong đó hai đỉnh được nối bằng nhiều nhất một cạnh (không có hai cạnh nào cùng nối một catch đỉnh) gọi là một đơn đồ thị.
Một đồ thị không có khuyến, trong đó hai đỉnh có thể nối bằng nhiều cạnh, gọi là một đa đồ thị.
Chú ý. Trong cuốn sách này, khi chỉ nói từ “đồ thị” thì ta hiểu là đơn đồ thị. Khi nào cần xét đa đồ thị thì ta sẽ nói rõ.
- Ví dụ 2. Hình nào sau đây biểu diễn một đơn đồ thị? Một đa đồ thị?
> *Hình 2.3*

## Giải

Hình a) không có khuyến và có hai cạnh nối hai đỉnh Z và W, nên là một đa đồ thị.
Hình b) có khuyến nên không phải là đơn đồ thị, cũng không phải là đa đồ thị.
Hình c) không có khuyến và hai đỉnh chỉ được nối bằng nhiều nhất một cạnh nên là một đơn đồ thị.
- Luyên tập 2. Vẽ đồ thị G với các đỉnh và các cạnh như sau:
$$
V(G) = \{U, W, X, Z\} \text{ và } E(G) = \{UW, WX, WZ, XZ\}.
$$

G có phải là một đơn đồ thị không?
## c) Đồ thị đầy đủ

- HĐ3. NHận biết đồ thị đầy đủ
Xét đồ thị nhận được trong Luyên tập 1. Có catch đỉnh nào của đồ thị này mà không có cạnh nào nối chúng không?
---
*36*

Một đồ thị là đầy đủ khi và chỉ khi mỗi cập đỉnh của nó đều được nối bằng một cạnh.
**Nhận xét.** Một đồ thị đầy đủ là đồ thị mà mọi cập đỉnh của nó đều là kề nhau. Một đồ thị đầy đủ hoàn toàn được xác định bởi số đỉnh của nó. Đồ thị đầy đủ có $n$ đỉnh thường được kí hiệu là $K_n$.
>> **Ví dụ 3.** Vẽ các đồ thị đầy đủ $K_2, K_3$ và $K_4$.
**Giải**
Ta có các đồ thị $K_2, K_3$ và $K_4$ như Hình 2.4.
> *Hình 2.4*

>> **Lpolation tập 3.** Vẽ các đồ thị đầy đủ có 5 đỉnh, có 6 đỉnh.
## 2. BẬC CỦA ĐÌNH

>> **HĐ4.** NHận biết bậc của đỉnh
Cho đồ thị như Hình 2.5. Tìm các đỉnh là đâu mút của: 0 cạnh; 1 cạnh; 2 cạnh; 3 cạnh.
> *Hình 2.5*

Một đỉnh của đồ thị được gọi là **đỉnh bậc $n$** nếu nó là đâu mút của $n$ cạnh.
**Chú ý.** Đỉnh bậc 0 gọi là **đỉnh cô lập**. Đỉnh bậc 1 gọi là **đỉnh treo**.
Trong đồ thị ở Hình 2.5, $D$ là đỉnh bậc 3, $F$ là đỉnh treo, $G$ là đỉnh cô lập.
>> **Ví dụ 4.** Xác định bậc của các đỉnh của đồ thị ở Hình 2.6
**Giải**
$A$ là đỉnh bậc 2, $B$ là đỉnh bậc 3, $C$ là đỉnh bậc 4, $D$ là đỉnh bậc 1, $E$ là đỉnh bậc 0.
> *Hình 2.6*

Ta có thể chứng minh định lí (gọi là *Định lí bắt tay*) sau đây.
Trong mọi đồ thị $G$, tổng tất cả các bậc của các đỉnh là một số chăn và bằng hai lần tổng tất cả các cạnh của $G$.
---
*37*

Hệ quả. Số đỉnh bậc lẻ của mọi đồ thị là một số chẫn.
Ví dụ 5. Cho đồ thị G với 14 đỉnh và 25 cạnh. Biết rằng mỗi đỉnh của đồ thị G đều có bậc 3 hoặc bậc 5. Hỏi G có bao nhiêu đỉnh bậc 3?
Giải
Gọi x là số đỉnh bậc 3 của G. Khi đó số đỉnh bậc 5 của G là $14 - x$. Tổng tất cả các bậc của đỉnh là $3x + 5(14 - x)$.
Vì đồ thị có 25 cạnh nên ta có: $3x + 5(14 - x) = 2 \cdot 25 = 50 \Leftrightarrow 2x = 20 \Leftrightarrow x = 10$.
Vậy đồ thị G có 10 đỉnh bậc 3.
Ví dụ 6. Hãy giải bài toán trong tình huống mở đầu.
Giải
Ta về một đồ thị với 16 đỉnh tương ứng với 16 đại biểu tham dự hội nghị. Nếu hai đại biểu nào bắt tay nhau thì ta nối hai đỉnh tương ứng bằng một cạnh.
Theo số liệu mà đại biểu đếm số bắt tay cung cấp, ta có một đồ thị với 16 đỉnh, trong đó có 1 đỉnh bậc 0, 4 đỉnh bậc 4, 5 đỉnh bậc 5 và 6 đỉnh bậc 6.
Ở đây số đỉnh bậc 5 là 5, là một số lẻ. Điều này mâu thuẫn với hệ quả của Định lí bắt tay.
Vậy đại biểu đó đã đếm sai.
Lyên tập 4. Chứng minh rằng không có đơn đồ thị với 12 đỉnh và 28 cạnh mà các đỉnh đều có bậc 3 hoặc 4.
## 3. ĐƯỜNG ĐI VÀ CHU TRÌNH

## a) Khái niệm đường đi và chu trình

HĐ5. ghi biết khái niệm đường đi và chu trình
Cho đồ thị như Hình 2.7. Bằng cách đi dọc theo các cạnh, với điều kiện không đi qua cạnh nào quá một lần (có thể có cạnh không cần đi qua), hãy chỉ ra các cách để:
- a) Đi từ đỉnh A đến đỉnh E.
- b) Đi từ đỉnh A và lại quay về đỉnh A.
> *Hình 2.7*

Trong một đồ thị G, một dãy cạnh nối tiếp (hai cạnh nối tiếp là hai cạnh có chung một đâu mút) AB, BC, CD, ..., MN, NP gọi là một đường đi nối A với P, kí hiệu là ABCD...MNP.úm A gọi là đâu đường, điểm P gọi là cuối đường.
Một đường đi khép kín (đâu đường trùng với cuối đường) gọi là một chu trình.
Một đường đi (chu trình) qua $n$ cạnh gọi là một đường đi (chu trình) có độ dài $n$.
Một đường đi (hay chu trình) là sơ cấp nếu nó không đi qua đỉnh nào hai lần trở lên.
Một đường đi (chu trình) là đơn giản nếu nó không đi qua cạnh nào hai lần trở lên.
---
*38*

Ví dụ 7. Cho đồ thị đầy đủ có 4 đỉnh như Hình 2.8. Tìm những chu trình sơ cấp xuất phát từ đỉnh A và có: độ dài 3; độ dài 4.
Giải
Những chu trình sơ cấp có độ dài 3 xuất phát từ đỉnh A là: ABCA, ABDA, ACBA, ACDA, ADBA, ADCA.
Những chu trình sơ cấp có độ dài 4 xuất phát từ đỉnh A là: ABCDA, ABDCA, ACBDA, ACDBA, ADBCA, ADCBA.
Lpolation tập 5. Cho đồ thị đầy đủ có 5 đỉnh như Hình 2.9. Tìm những chu trình sơ cấp xuất phát từ đỉnh A và có: độ dài 4; độ dài 5.
> *Hình 2.8*

> *Hình 2.9*

> *Hình 2.10*

## b) Tính liên thông của đồ thị

H06. NHận biết tính liên thông của đồ thị
Trong đồ thị ở Hình 2.10, hãy:
- a) Tìm một đường đi từ đỉnh A đến đỉnh E.
- b) Có tồn tại một đường đi từ đỉnh A đến đỉnh F hay không?
Hai đỉnh A và B của một đồ thị gọi là liên thông nếu có một đường đi nối A và B.
Một đồ thị G được gọi là liên thông nếu mọi cặp đỉnh của G là liên thông.
Một cạnh CD của đồ thị G gọi là một cầu nếu khi bỏ cạnh CD thì hai đỉnh C và D không còn liên thông nữa.
Mối đồ thị G không liên thông đều được chia thành một số đồ thị (gọi là đồ thị con của G) liên thông, đi qua nhau, mỗi đồ thị con đó gọi là một thành phần liên thông của G.
Ví dụ 8. Tìm các thành phần liên thông của đồ thị trong Hình 2.11.
Giải
Đồ thị ở Hình 2.11 có hai thành phần liên thông: một thành phần gồm 3 đỉnh A, B, C và các cạnh AB, AC, BC; một thành phần gồm hai đỉnh D, E và cạnh DE.
Người ta chứng minh được rằng:
Một đồ thị $2n$ đỉnh, mỗi đỉnh có bậc ít nhất bằng $n$, là đồ thị liên thông.
> *Hình 2.11*

Ví dụ 9. Giả sử một lớp có 40 học sinh. Biết rằng mỗi em có số điện thoại của ít nhất là 20 bạn trong lớp và nếu bạn A có số điện thoại của bạn B thì bạn B cũng có số điện thoại của bạn A. Chứng minh rằng bất cứ hai em nào trong lớp cũng có số điện thoại của nhau.
---
*39*

