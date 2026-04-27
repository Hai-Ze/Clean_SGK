# Bai 03 Vận dụng hệ bất phương trình bậc nhất hai ẩn để giải quyết một số bài toán quy hoạch tuyến tính

================================================================================

- 1.10. Trong một lớp học có 6 bóng đen hoạt động độc lập với nhau. Mỗi bóng có xác suất bị hỏng là 0,25. Gọi X là số bóng sáng.
- a) Gọi tên phân bố xác suất biến ngẫu nhiên X.
- b) Biết rằng lớp học có đủ ánh sáng nếu có ít nhất 4 bóng sáng. Tính xác suất để lớp học đủ ánh sáng.
- c) Tính kì vọng, phương sai và độ lệch chuẩn của X.
- 1.11. Sơn và Tùng thi đấu bóng bàn với nhau. Trận đấu gồm 5 ván độc lập. Xác suất thẳng của Sơn trong mỗi ván là $\frac{1}{4}$. Biết rằng mỗi ván không có kết quả hoà. Người thẳng trận đấu nếu thẳng ít nhất 3 ván đấu.
- a) Gọi X là số trận thẳng của Sơn. Hỏi X là biến ngẫu nhiên có phân bố xác suất gì?
- b) Tính xác suất để Sơn thẳng Tùng trong trận đấu.
- 1.12. Cam xuất khẩu được đóng thành từng thùng. Xác suất để một quả cam không đạt chất lượng là 0,03. Vì số lượng cam trong mỗi thùng rất lớn nên không thể kiểm tra toàn bộ số cam trong thùng, người ta lấy ngẫu nhiên từ thùng cam 20 lần một cách độc lập, mỗi lần lấy 1 quả để kiểm tra rồi trả lại nó vào thùng. Gọi X là số quả cam không đạt chất lượng.
- a) Gọi tên phân bố xác suất biến ngẫu nhiên X.
- b) Các thùng cam được phân thành ba loại theo cách sau:
Trong 20 lần lấy đó:
- Nếu tất cả các quả cam lấy ra đều đạt chất lượng thì thùng được xếp loại I;
- Nếu có 1 hoặc 2 quả cam không đạt chất lượng thì thùng được xếp loại II;
- Nếu có ít nhất 3 quả cam không đạt chất lượng thì thùng được xếp loại III.
Tính tỉ lệ các thùng cam được xếp loại I, II, III.
---
*21*

BÀI TẬP CUỐI CHUYÊN ĐỀ 1
- 1.13. Một chiếc hộ ba tấm thẻ cùng loại ghi số 0, ghi số 1 và ghi số 2. Bạn An rút thẻ ba lần một cách độc lập, mỗi lần rút một tấm thẻ từ trong túi, ghi lại số trên tấm thẻ rồi trả lại thẻ vào hộ. Gọi X là tổng ba số An nhận được sau ba lần rút thẻ. Lập bảng phân bố xác suất của X.
- 1.14. Có ba chiếc túi I, II và III. Túi I có chứa 5 viên bi trắng và 5 viên bi đen cùng kích thước, khối lượng. Túi II và III mỗi túi có chứa 2 viên bi trắng và 8 viên bi đen. Bạn Minh lấy ngẫu nhiên từ mỗi túi một viên bi. Gọi X là số viên bi trắng lấy được.
- a) Lập bảng phân bố xác suất của X.
- b) Chứng minh rằng X không phải là biến ngẫu nhiên có phân bố.
- 1.15. Một cuộc thi gồm hai loại câu hỏi: Câu hỏi loại 1 và câu hỏi loại 2. Ở vòng 1 thí sinh bốc ngẫu nhiên câu hỏi loại $i \in \{1; 2\}$. Nếu trả lời sai thì thí sinh dùng cuộc thi tại đây. Nếu trả lời đúng, thí sinh sẽ đi tiếp vào vòng 2, tiếp tục bốc ngẫu nhiên một câu hỏi loại $j \in \{1; 2\} (j \neq i)$. Sau khi thí sinh trả lời câu hỏi này, cuộc thi kết thúc. Thí sinh sẽ nhận được $V_i$ điểm nếu trả lời đúng câu hỏi loại $i \in \{1; 2\}$. Giả thiết rằng việc trả lời đúng câu hỏi vòng 1 sẽ không ảnh hưởng đến xác suất trả lời đúng hay sai câu hỏi ở vòng 2. Bạn An tham gia cuộc thi. Gọi $E_i$ là biến cố: “An trả lời đúng câu hỏi loại $i$” ($i \in \{1; 2\}$). Giả sử $P(E_i) = p_i$.
- a) Với điều kiện nào thì ở vòng 1, An nên bốc ngẫu nhiên câu hỏi loại 1?
- b) Giả sử $p_1 = 0,6, p_2 = 0,8, V_1 = 20, V_2 = 10$. Khi đó ở vòng 1, An nên bốc ngẫu nhiên câu hỏi loại nào?
- 1.16. Hai kì thủ Hoà và Trường thi một trận đấu cờ. Biết rằng thể lệ ở mỗi ván đấu trong trận này không có kết quả hoà. Xác suất thẳng của Trường trong một ván là 0,4. Trận đấu gồm 7 ván. Người nào thẳng một số ván lớn hơn là người thẳng cuộc. Tính xác suất để Trường là người thẳng cuộc.
- 1.17. Một hệ thông tin có $n$ thành phần hoạt động độc lập với nhau. Xác suất hoạt động của mỗi thành phần là $p$. Hệ hoạt động nếu có ít nhất một nữa các thành phần hoạt động. Với giá trị nào của $p$ thì hệ 5 thành phần tốt hơn hệ 3 thành phần?
- 1.18. Một cửa hàng cho thuê xe ô tô tự lái. Chi phí cửa hàng phải tiêu tốn cho một chiếc xe là a triệu đồng/ngày. Mỗi chiếc xe được cho thuê thì cửa hàng thu về được 1 triệu đồng/ngày. Biết rằng nhu cầu cho thuê trong một ngày là một biến ngẫu nhiên rời rạc X có bảng phân bố xác suất như sau:
<table><tr><td>X</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>P</td><td>0,0608</td><td>0,1703</td><td>0,2384</td><td>0,2225</td><td>0,308</td></tr></table>
- a) Giả sử cửa hàng có 3 chiếc ô tô cho thuê. Gọi Y là số tiền cửa hàng thu được trong 1 ngày. Lập bảng phân bố xác suất của Y. Hỏi trung bình một ngày cửa hàng thu được bao nhiêu tiền từ việc cho thuê xe?
- b) Giả sử cửa hàng có 4 chiếc ô tô cho thuê. Gọi Z là số tiền cửa hàng thu được trong 1 ngày. Lập bảng phân bố xác suất của Z. Hỏi trung bình một ngày cửa hàng thu được bao nhiêu tiền từ việc cho thuê xe?
- c) Với giá trị nào của a thì cửa hàng chỉ nên duy trì 3 xe ô tô cho thuê?
---
*22*

## CHUYÊN ĐỀ 2 ### ỨNG DỤNG TOÁN HỌC ĐỂ GIẢI QUYẾT MỘT SỐ BÀI TOÁN TỐI ƯU

Trong cuộc sống, chúng ta thường phải giải quyết các bài toán tối ưu, chẳng hạn bài toán tìm phương án sản xuất hoặc vận chuyển sao cho chi phí cần thiết là nhỏ nhất hoặc lợi nhuận thu được là lớn nhất. Chuyên đề này giới thiệu phương pháp hình học để giải những bài toán quy hoạch tuyến tính hai biến và phương pháp đạo hàm để giải một số bài toán tối ưu đơn giản thường gặp có thể đưa về việc tìm giá trị lớn nhất hoặc nhỏ nhất của hàm số một biến số.
##�Bài 3 VẬN DỤNG HỆ BẤT PHƯƠNG TRÌNH BẬC NHẤT HAI ẢN ĐỂ GIẢI QUYẾT MỘT SỐ BÀI TOÁN QUY HOẠCH TUYẾN TÍNH

### THUẬT NGỮ

- Bass toán quy hoạch tuyến tính
- Hàm mục tiêu, các ràng buộc
- Phương án chấp nhận được, điểm cực biên, phương án cực biên và phương án tối ưu
### KIỂN THỨC, KĨ NĂNG

- Vận dụng các kiến thức về hệ bất phương trình bậc nhất hai ẩn để giải quyết một số bài toán quy hoạch tuyến tính.
Một xí nghiệp sản xuất hai loại sản phẩm I và II. Mỗi kilôgam sản phẩm loại I cần 2 kg nguyên liệu và 30 giờ làm, lại mức lợi nhuận 40 nghìn đồng. Mỗi kilôgam sản phẩm loại II cần 4 kg nguyên liệu và 15 giờ làm, lại mức lợi nhuận là 30 nghìn đồng. Xí nghiệp có 200 kg nguyên liệu và tối đa 1 200 giờ làm việc. Hãy đặt kế hoạch sản xuất để xí nghiệp có mức lợi nhuận cao nhất.
---
*23*

## # 1. GIỚI THIỆU BÀI TOÁN QUY HOẠCH TUYỂN TÍNH HAI BIỂN

- »**H01.** Trong bài toán mở đầu, gọi $x$ và $y$ lần lượt là số kilôgam sản phẩm loại I và loại II cần sản xuất.
- a) Kí hiệu $F(x; y)$ là lợi nhuận của xí nghiệp khi sản xuất $x$ kg sản phẩm loại I và $y$ kg sản phẩm loại II. Viết biểu thức tính $F(x; y)$ theo $x$ và $y$.
- b) Lập hệ bất phương trình bậc nhất hai ẩn ràng buộc $x$ và $y$ thoả mãn yêu cầu của bài toán.
- c) Biểu diễn trên mặt phẳng toạ độ để thấy rằng miền nghiệm của hệ bất phương trình tìm được trong ý b là một miền giác. Tìm toạ độ các đỉnh của miền giác này.
- d) Tính giá trị của $F(x; y)$ tại các đỉnh của miền giác tìm được trong ý b, từ đó dự đoán về mức lợi nhuận cao nhất.
Trong thực tiễn, ta thường gặp bài toán sau:
Tìm giá trị lớn nhất (tương ứng, giá trị nhỏ nhất) của biểu thức $F(x; y) = Ax + By$ trên miền nghiệm $S$ của một hệ bất phương trình bậc nhất hai ẩn:
$$
S: \begin{cases} a_1x + b_1y \le c_1 \\ a_2x + b_2y \le c_2 \\ \dots \\ a_nx + b_ny \le c_n \end{cases} \quad (1)
$$

ở đó $A, B$ là hai số thực cho trước, không đồng thời bằng 0.
Các bài toán như vậy gọi là bài toán quy hoạch tuyến tính hai biến. Biểu thức $F(x; y)$ ở trên gọi là hàm mục tiêu.
## Chú ý

- a) Mỗi bất phương trình trong hệ (1) gọi là một ràng buộc. Nếu $(x_0; y_0)$ là một nghiệm của hệ (1) thì ta nói $(x_0; y_0)$ là một phương án chấp nhận được hoặc phương án khả thi của bài toán. Tập các phương án chấp nhận được còn gọi là miền chấp nhận được. Nếu $F(x; y)$ đạt giá trị lớn nhất (tương ứng, giá trị nhỏ nhất) trên miền nghiệm $S$ tại $(x_0; y_0)$ thì catch $(x_0; y_0)$ gọi là một phương án tối ưu của bài toán và giá trị $F(x_0; y_0)$ gọi là giá trị tối ưu.
- b) Bass toán quy hoạch tuyến tính trên được kí hiệu như sau:
$$
F(x; y) = Ax + By \rightarrow \max (\min)
$$

với các ràng buộc
$$
\begin{cases} a_1x + b_1y \le c_1 \\ a_2x + b_2y \le c_2 \\ \dots \\ a_nx + b_ny \le c_n. \end{cases}
$$

- c) Trong hệ (1), một số ràng buộc có thể được viết dưới dạng $ax + by \ge c$.
- »**Ví dụ 1.** Một công ty sản xuất hai loại thực phẩm X, Y. Nguyên liệu để sản xuất gồm ba loại là bột, đường và dầu thực vật, với lượng dự trữ tương ứng là 15 tấn, 12 tấn, 10 tấn. Để sản xuất:
- 1 tấn thực phẩm loại X cần 0,5 tấn bột, 0,5 tấn đường, 0,2 tấn dầu thực vật;
- 1 tấn thực phẩm loại Y cần 0,6 tấn bột, 0,3 tấn đường, 0,5 tấn dầu thực vật.
---
*24*

Giá bán một tấn thực phẩm X là 100 triệu đồng, giá bán một tấn thực phẩm Y là 112 triệu đồng. Hỏi cần sản xuất mỗi loại thực phẩm bao nhiêu tấn để có doanh thu lớn nhất?
Gọi $x$ và $y$ lần lượt là số tấn thực phẩm X và Y cần sản xuất.
- a) Viết biểu thức $F(x; y)$ biểu thị số tiền bán thực phẩm thu được theo $x$ và $y$.
- b) Lập hệ bất phương trình bậc nhất hai ẩn $x$ và $y$ biểu thị các ràng buộc của bài toán.
- c) Biểu diễn miền nghiệm của hệ bất phương trình tìm được trong ý b. Tìm toạ độ các đỉnh của miền nghiệm và tính giá trị của $F(x; y)$ tại các điểm đó.
## Giải

- a) $F(x; y) = 100x + 112y$ triệu đồng.
- b) Số tấn bột để sản xuất $x$ tấn thực phẩm X và $y$ tấn thực phẩm Y là $0,5x + 0,6y$.
Số tấn đường để sản xuất $x$ tấn thực phẩm X và $y$ tấn thực phẩm Y là $0,5x + 0,3y$.
Số tấn dầu thực vật để sản xuất $x$ tấn thực phẩm X và $y$ tấn thực phẩm Y là $0,2x + 0,5y$.
Vì lượng nguyên liệu sử dụng không vượt quá lượng dự trữ nên ta có hệ:
$$
\begin{cases} 0,5x + 0,6y \le 15 \\ 0,5x + 0,3y \le 12 \\ 0,2x + 0,5y \le 10 \\ x \ge 0, y \ge 0. \end{cases}
$$

- c) Tập các phương án chấp nhận được là miền ngũ giác tô màu trong Hình 2.1.
Các đỉnh của miền nghiệm là:
$$
O(0;0), A(0;20), B\left(\frac{150}{13}; \frac{200}{13}\right), C(18;10), D(24;0).
$$

Ta có:
$$
F(0; 0) = 100 \cdot 0 + 112 \cdot 0 = 0;
$$

$$
F(0; 20) = 100 \cdot 0 + 112 \cdot 20 = 2240;
$$

$$
F\left(\frac{150}{13}; \frac{200}{13}\right) = 100 \cdot \frac{150}{13} + 112 \cdot \frac{200}{13} = \frac{37400}{13};
$$

$$
F(18; 10) = 100 \cdot 18 + 112 \cdot 10 = 2920;
$$

$$
F(24; 0) = 100 \cdot 24 + 112 \cdot 0 = 2400.
$$

> *Hình 2.1*

## Ví dụ 2. Xét bài toán:

$$
F(x; y) = 3x + 2y \rightarrow \min
$$

với các ràng buộc
$$
\begin{cases} x - y \le 1 \\ x + y \ge 3 \\ x \ge 0. \end{cases}
$$

- a) Biểu diễn tập nghiệm của hệ các ràng buộc trên mặt phẳng toạ độ.
- b) Gọi $A, B$ là giao điểm của đường thẳng $d: x + y = 3$ với đường thẳng $d'$: $x - y = 1$ và trục $Oy$. Tính giá trị $F(x; y)$ tại các điểm $A$ và $B$.
---
*25*

## Giải

- a) Tập nghiệm của hệ các ràng buộc là miền không bịInterception được tô màu như trong Hình 2.2.
- b) Toạ độ giao điểm A của hai đường thẳng $d$ và $d'$ là $A(2; 1)$. Toạ độ giao điểm B của đường thẳng $d$ và trục Oy là $B(0; 3)$.
$$
\text{Ta có: } F(2; 1) = 3 \cdot 2 + 2 \cdot 1 = 8; F(0; 3) = 3 \cdot 0 + 2 \cdot 3 = 6.
$$

> *Hình 2.2*

## Chú ý

- Trong Ví dụ 2, các điểm A, B cũng được gọi là “đỉnh” của miền nghiệm S.
- Nếu phương án chấp nhận được $(x_0; y_0)$ là một đỉnh của miền nghiệm thì $(x_0; y_0)$ được gọi là một điểm cực biên hoặc phương án cực biên.
Luyên tập 1. Người ta dự định dùng hai loại nguyên liệu để chiết xuất ít nhất 140 kg chất X và 9 kg chất Y. Từ mỗi tấn nguyên liệu loại I giá 4 triệu đồng có thể chiết xuất được 20 kg chất X và 0,6 kg chất Y. Từ mỗi tấn nguyên liệu loại II giá 3 triệu đồng, có thể chiết xuất được 10 kg chất X và 1,5 kg chất Y. Cơ sở cung cấp nguyên liệu chỉ có thể cung cấp không quá 10 tấn nguyên liệu loại I và không quá 9 tấn nguyên liệu loại II.
Phải dùng bao nhiêu tấn nguyên liệu mỗi loại để chi phí mua nguyên liệu là ít nhất mà vẫn đáp ứng được các yêu cầu đặt ra ở trên?
- a) Đặt ẩn và viết bài toán quy hoạch tuyến tính diễn tả yêu cầu của bài toán trên.
- b) Biểu diễn tập các phương án chấp nhận được và tìm các phương án cực biên.
## 2. BÀI TOÁN QUY HOẠCH TUYỂN TÍNH VỚI MIỀN CHẤP NHẬN ĐƯỢC LÀ MIỀN ĐA GIÁC

HĐ2. Ta giải bài toán trong Tình huống mở đầu.
Từ HĐ1 ta có bài toán quy hoạch tuyến tính sau:
$$
F(x; y) = 40x + 30y \rightarrow \max
$$

với các ràng buộc
$$
\begin{cases} x + 2y \le 100 \\ 2x + y \le 80 \\ x \ge 0, y \ge 0. \end{cases}
$$

Miền chấp nhận được S của bài toán là miền từ giác tô màu trong Hình 2.3.
- a) Tìm tập hợp các điểm $M(x; y)$ thoả mãn
$$
F(x; y) = 40x + 30y = 1200.
$$

> *Hình 2.3*

---
*26*

- b) Với mỗi số thực $m$ xét đường thẳng $d_m: 40x + 30y = m$.
Từ hình vẽ, tìm điều kiện của $m$ để $d_m \cap S \neq \emptyset$.
- c) Từ phần b suy ra giá trị lớn nhất của $F(x; y)$ trên miền $S$, từ đó suy ra lời giải của bài toán.
## NHận xét

Xét bài toán quy hoạch tuyến tính với tập các phương án chấp nhận được $S$. Người ta chứng minh được rằng:
- Nếu $S = \emptyset$ thì bài toán không có phương án tối ưu.
- Nếu $S \neq \emptyset$ và là miền đa giác thì bài toán luôn có phương án tối ưu và phương án tối ưu là một trong các phương án cực biên.
Các bước giải bài toán quy hoạch tuyến tính với miền chấp nhận được là miền đa giác:
Bước 1. Đặt biến.
Bước 2. Xác định hàm mục tiêu.
Bước 3. Xác định hệ bất phương trình bậc nhất gồm tất cả các ràng buộc của bài toán.
Bước 4. Biểu diễn tập các phương án chấp nhận được. Tìm các phương án cực biên.
Bước 5. Tính giá trị của hàm mục tiêu tại các điểm cực biên, từ đó suy ra giá trị lớn nhất và giá trị nhỏ nhất của hàm mục tiêu rồi kết luận.
>> **Ví dụ 3. (Bài toán vitamin)** Một nhà khoa học đã nghiên cứu về tác động phối hợp của hai loại vitamin A và B đối với cơ thể con người. Kết quả như sau:
- i) Một người mỗi ngày cần từ 400 đến 1 000 đơn vị vitamin cả A lẫn B;
- ii) Trong một ngày mỗi người có thể tiếp nhận không quá 600 đơn vị vitamin A và không quá 500 đơn vị vitamin B;
- iii) Do tác động phối hợp của hai loại vitamin trên, nên mỗi ngày, một người sử dụng số đơn vị vitamin B không ít hơn mộta số đơn vị vitamin A nhưng không nhiều hơn ba lần số đơn vị vitamin A.
Biết rằng mỗi đơn vị vitamin A có giá 90 đồng và mỗi đơn vị vitamin B có giá 75 đồng. Tìm phương án dùng hai loại vitamin A và B thoả mãn các điều kiện ở trên sao cho chi phí rẻ nhất.
##

Bước 1. Gọi $x$ và $y$ lần lượt là số đơn vị vitamin A và B mà một người dùng mỗi ngày.
Bước 2. Chi phí mua vitamin là $F(x; y) = 90x + 75y$ đồng.
Bước 3. Hệ bất phương trình ràng buộc $x$ và $y$ là
$$
\begin{cases} 0 \le x \le 600 \\ 0 \le y \le 500 \\ 400 \le x + y \le 1000 \\ \frac{1}{2}x \le y \le 3x. \end{cases}
$$

---
*27*

Bước 4. Miền nghiệm của hệ bất phương trình này làlục giác MNPQRS trong Hình 2.4.
Các điểm cực biên là:
$$
\begin{aligned} M(100; 300), N\left(\frac{500}{3}; 500\right), P(500; 500), \\ Q(600; 400), R(600; 300), S\left(\frac{800}{3}; \frac{400}{3}\right). \end{aligned}
$$

Bước 5.�ài toán yêu cầu tìm giá trị nhỏ nhất của $F(x; y)$ trênlục giác MNPQRS. Ta biết rằng $F(x; y)$ đạt giá trị nhỏ nhất tại một trong các đỉnh củalục giác. Tính giá trị của $F(x; y)$ tại các đỉnh củalục giác ta được:
$$
F(100; 300) = 31500; F\left(\frac{500}{3}; 500\right) = 52500; F(500; 500) = 82500;
$$

$$
F(600; 400) = 84000; F(600; 300) = 76500; F\left(\frac{800}{3}; \frac{400}{3}\right) = 34000.
$$

Giá trị nhỏ nhất của $F(x; y)$ bằng 31 500 tại $M(100; 300)$. Phương án tối ưu là (100; 300). Vậy chi phí mua vitamin nhỏ nhất là 31 500 đồng khi $x = 100$ và $y = 300$.
Bây giờ ta sẽ xét một tình huống mà phương án tối ưu của bài toán đạt được tại vô số điểm trênlục chấp nhận được.
> *Hình 2.4*

Ví dụ 4. Một công ty sơn sản xuất hai loại sơn là sơn nội thất và sơn ngoài trời. Nguyên liệu để sản xuất gồm hai loại X và Y với trữ lượng lần lượt là 6 tấn và 8 tấn. Để sản xuất một tấn sơn nội thất cần 2 tấn nguyên liệu X và 1 tấn nguyên liệu Y. Để sản xuất một tấn sơn ngoài trời cần 1 tấn nguyên liệu X và 2 tấn nguyên liệu Y. Qua nghiên cứu thị trường, công ty thấy rằng nhu cầu sơn nội thất không nhiều hơn sơn ngoài trời quá 1 tấn và nhu cầu cực đại của sơn nội thất là 2 tấn. Giá bán một tấn sơn nội thất là 60 triệu đồng, một tấn sơn ngoài trời là 30 triệu đồng. Công ty cần sản xuất mỗi loại sơn bao nhiêu tấn để doanh thu lớn nhất?
Giải
Bước 1. Gọi $x$ và $y$ lần lượt là số tấn sơn nội thất và sơn ngoài trời công ty cần sản xuất.
Bước 2. Doanh thu của công ty là:
$$
F(x; y) = 60x + 30y \text{ (triệu đồng).}
$$

Bước 3. Hệ bất phương trình bậc nhất ràng buộc $x$ và $y$ là
$$
\begin{cases} 0 \le x \le 2 \\ y \ge 0 \\ 2x + y \le 6 \\ x + 2y \le 8 \\ x \le y + 1. \end{cases}
$$

> *Hình 2.5*

Bước 4. Miền nghiệm của hệ bất phương trình này làlục giác OABCDE trong Hình 2.5.
Các điểm cực biên là: $O(0; 0)$, $A(1; 0)$, $B(2; 1)$, $C(2; 2)$, $D\left(\frac{4}{3}; \frac{10}{3}\right)$, $E(0; 4)$.
---
*28*

Bước 5. Bass toán yêu cầu tìm giá trị lớn nhất của $F(x; y)$ trên miền lục giác OABCDE.
Ta biết rằng, $F(x; y)$ đạt giá trị lớn nhất tại một trong các đỉnh của lục giác. Tính giá trị của $F(x; y)$ tại các đỉnh của đa giác ta được:
$$
F(0; 0) = 0; F(1; 0) = 60; F(2; 1) = 150; F(2; 2) = F\left(\frac{4}{3}; \frac{10}{3}\right) = 180; F(0; 4) = 120.
$$

Chú ý rằng vì đường thẳng CD có phương trình $2x + y = 6$, nên với mọi điểm $M(x; y)$ thuộc đường thẳng CD ta đều có $F(x; y) = 60x + 30y = 30(2x + y) = 30 \cdot 6 = 180$. vậy biểu thức $F(x; y)$ đạt giá trị lớn nhất bằng 180 tại mọi điểm $M(x; y)$ thuộc đoạn thẳng CD. Như vậy bài toán có vô số phương án tối ưu, đó là toạ độ của tất cả các điểm thuộc đoạn thẳng CD. Từ đó suy ra, công ty cần sản xuất $x$ tấn sơn nội thất và $y = 6 - 2x$ tấn sơn ngoài trời với $\frac{4}{3} \le x \le 2$ thì doanh thu lớn nhất.
Luyên tập 2. Một công ty cần thuê xe để chở 140 người và 9 tấn hàng. Nơi thuê xe có hai loại xe A và B, trong đó loại xe A có 10 chiếc và loại xe B có 9 chiếc. Một chiếc xe loại A cho thuê với giá 4 triệu đồng, một chiếc xe loại B cho thuê với giá 3 triệu đồng. Biết rằng mỗi xe loại A có thể chở tối đa 20 người và 0,6 tấn hàng; mỗi xe loại B có thể chở tối đa 10 người và 1,5 tấn hàng. Phải thuê bao nhiêu xe loại A và bao nhiêu xe loại B để chi phí bỏ ra là ít nhất mà vẫn chở được hết hàng và người?
## 3. BÀI TOÁN QUY HOẠCH TUYỂN TÍNH VỚI MIỀN CHẤP NHẬN ĐƯỢC KHÔNG LÀ MIỀN ĐA GIÁC

HĐ3. Xét bài toán quy hoạch tuyến tính
$$
F(x; y) = 3x + 4y \rightarrow \min
$$

với các ràng buộc
$$
\begin{cases} x \ge 0, y \ge 0 \\ x + 2y \ge 4 \\ x + y \ge 3. \end{cases}
$$

- a) Kiểm tra lại rằng miền $S$ tô màu trong Hình 2.6 là miền chấp nhận được của bài toán.
- b) Tìm tập hợp các điểm $M(x; y)$ thoả mãn
$$
F(x; y) = 3x + 4y = 12.
$$

- c) Với mỗi số thực $m$, xét đường thẳng
$$
d_m : 3x + 4y = m.
$$

Từ hình vẽ, tìm điều kiện của $m$ để $d_m \cap S \neq \emptyset$.
> *Hình 2.6*

- d) Từ phần c suy ra giá trị nhỏ nhất của $F(x; y)$ trên miền chấp nhận được. Chứng tỏ rằng, giá trị nhỏ nhất này chính là giá trị của $F(x; y)$ tại một điểm cực biên của miền chấp nhận được.
---
*29*

## NHẬN XÉT

Xét bài toán quy hoạch tuyến tính với tập các phương án chấp nhận được $S$. Người ta chứng minh được rằng:
- * Nếu bài toán có phương án tối ưu thì phương án tối ưu là một trong các phương án cực biên.
- * Nếu hàm mục tiêu $F(x; y) = Ax + By$ có $A > 0, B > 0$ và các ràng buộc bao gồm $x \ge 0, y \ge 0$ và miền chấp nhận được không là miền đa giác thì $F(x; y)$ có giá trị nhỏ nhất mà không có giá trị lớn nhất.
### Ví dụ 5. (Bài toán khẩu phần ăn) Một chuyên gia dinh dưỡng dự định làm một thực đơn gồm hai loại thực phẩm chính $X$ và $Y$. Biết rằng:
- * Cứ 100 gam thực phẩm $X$ chứa 2 đơn vị chất béo, 1 đơn vị carbohydrate và 4 đơn vị protein.
- * Cứ 100 gam thực phẩm $Y$ chứa 3 đơn vị chất béo, 3 đơn vị carbohydrate và 3 đơn vị protein.
Vị chuyên gia này muốn thức ăn phải cung cấp ít nhất 18 đơn vị chất béo, 12 đơn vị carbohydrate và 24 đơn vị protein. Chuyên gia này phải làm thực đơn thế nào để chi phí mua nguyên liệu là rẻ nhất và vẫn đảm bảo các yêu cầu ở trên? Biết rằng 100 gam thực phẩm $X$ có giá 20 nghìn đồng và 100 gam thực phẩm $Y$ có giá 25 nghìn đồng.
## GIẢI

Bước 1. Gọi $x$ và $y$ lần lượt là số trăm gam thực phẩm $X$ và $Y$ trong thực đơn.
Bước 2. Chi phí mua thực phẩm là $F(x; y) = 20x + 25y$ (nghìn đồng).
Bước 3. Hệ bất phương trình ràng buộc $x$ và $y$ là
$$
\begin{cases} x \ge 0, y \ge 0 \\ 2x + 3y \ge 18 \\ x + 3y \ge 12 \\ 4x + 3y \ge 24. \end{cases}
$$

Bước 4. Miền nghiệm của hệ bất phương trình này là miền tô màu, không là miền đa giác, trong Hình 2.7.
Ở đây $d_1: 2x + 3y = 18$; $d_2: x + 3y = 12$; $d_3: 4x + 3y = 24$.
Các điểm cực biên là $A(0; 8)$, $B(3; 4)$, $C(6; 2)$, $D(12; 0)$.
Bước 5. Biosán yêu cầu tìm giá trị nhỏ nhất của $F(x; y)$
trên miền nghiệm của hệ bất phương trình trên. Theo NHẬN XÉT ở trên, $F(x; y)$ có giá trị nhỏ nhất trên $S$ và đạt được tại một trong các điểm cực biên của miền chấp nhận được. Tính giá trị của $F(x; y)$ tại các điểm cực biên ta được:
$$
F(0; 8) = 200; F(3; 4) = 160; F(6; 2) = 170; F(12; 0) = 240.
$$

Vậy giá trị nhỏ nhất của $F(x; y)$ trên miền $S$ là 160 đạt được tại $B(3; 4)$. Suy ra phương án tối ưu là $B(3; 4)$ và giá trị tối ưu là 160.
Vậy chuyên gia thực phẩm cần mua 300 gam thực phẩm $X$ và 400 gam thực phẩm $Y$ thì chi phí mua thực phẩm sẽ ít nhất mà vẫn đảm bảo yêu cầu về dinh dưỡng.
> *Hình 2.7*

---
*30*

## Ví dụ 6. Xét hệ bất phương trình bậc nhất hai ẩn:

$$
\begin{cases} x + y \geq 3 \\ 2x - y \geq 1 \\ x - 2y \geq -4 \\ y \geq 0. \end{cases}
$$

- a) Biểu diễn miền nghiệm của hệ bất phương trình đã cho trên mặt phẳng toạ độ và tìm toạ độ các điểm cực biên.
- b) Tìm giá trị lớn nhất và giá trị nhỏ nhất (nếu có) của biểu thức $F(x; y) = 2x + 3y$ với $(x; y)$ thoả mãn hệ bất phương trình trên.
- c) Tìm giá trị lớn nhất và giá trị nhỏ nhất (nếu có) của biểu thức $G(x; y) = -x + 0,5y$ trên miền nghiệm của hệ bất phương trình trên.
## Giải

- a) Miền nghiệm của S hệ bất phương trình không là miền đa giác và được tô màu trong Hình 2.8. Ở đây $d_1, d_2$ và $d_3$ là các đường thẳng có phương trình lần lượt là $x + y = 3, 2x - y = 1$ và $x - 2y = -4$.
Có ba điểm cực biên là: $A(2; 3), B\left(\frac{4}{3}; \frac{5}{3}\right)$ và $C(3; 0)$.
- b) Vì miền chấp nhận được không là miền đa giác và có $x \geq 0, y \geq 0$, nên theo ghi chép ở trên thì $F(x; y)$ có giá trị nhỏ nhất mà không có giá trị lớn nhất.
Tính giá trị của $F(x; y)$ tại các điểm cực biên ta được:
$$
F(2; 3) = 2 \cdot 2 + 3 \cdot 3 = 13;
$$

$$
F\left(\frac{4}{3}; \frac{5}{3}\right) = 2 \cdot \frac{4}{3} + 3 \cdot \frac{5}{3} = \frac{23}{3};
$$

$$
F(3; 0) = 2 \cdot 3 + 3 \cdot 0 = 6.
$$

Vậy giá trị nhỏ nhất của $F(x; y)$ bằng 6 tại điểm cực biên $C(3; 0)$.
Thực tế, ta thấy biểu thức $F(x; y)$ có thể lớn tuỳ ý khi $x, y$ đủ lớn, vì vậy $F(x; y)$ không có giá trị lớn nhất trên miền S.
- c) Với mỗi số thực $m$, xét đường thẳng $L_m: -x + \frac{1}{2}y = m$.
Đường thẳng $L_m$ song song với $AB$ và cắt $Oy$ tại điểm $(0; 2m)$ (H.2.9). Dễ thấy $L_m \cap S \neq \emptyset$ nếu và chỉ nếu $2m \leq -1$ hay
$m \leq \frac{-1}{2}$. Từ đó suy ra, giá trị lớn nhất của $G(x; y)$ bằng $\frac{-1}{2}$ đạt được tại mọi điểm của đoạn
AB. Thực tế, với mọi điểm $M(x; y)$ thuộc đoạn AB ta đều có
$$
G(x; y) = -x + \frac{1}{2}y = -\frac{1}{2}(2x - y) = -\frac{1}{2} \cdot 1 = -\frac{1}{2}.
$$

> *Hình 2.8*

> *Hình 2.9*

---
*31*

