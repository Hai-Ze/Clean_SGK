# Bai 19 Công thức xác suất toàn phần và công thức Bayes

================================================================================

Em có biết?
## Công nghệ cập nhật Bayesian (Bayesian updating)

Giả sử khi nghiên cứu một vấn đề $A$, ban đâu ta đưa ra các kịch bản $E_1, E_2, \dots, E_n$ về $A$ với các xác suất xảy ra $A$ là $P(E_1), \dots, P(E_n)$. Các xác suất này thể hiện sự hiểu biết ban đâu của ta về $A$. Khi có thông tin mới $H$, ta cập nhật hiểu biết về $A$ bằng cách tính các xác suất có điều kiện xảy ra $A$ với điều kiện $H$: $P(E_1|H), \dots, P(E_n|H)$. Khi lại có thêm thông tin mới $G$, ta lại tiếp tục cập nhật hiểu biết của ta về $A$ bằng cách tính các xác suất có điều kiện xảy ra $A$ với điều kiện $H, G$: $P(E_1|H, G), \dots, P(E_n|H, G)$. Cứ như thế, sử dụng các thông tin mới, ta liên tục cập nhật các hiểu biết về $A$. Quy trình này được gọi là công nghệ cập nhật Bayesian (công nghệ Bayesian updating). Công nghệ Bayesian updating đã và đang được áp dụng rộng rải trong nhiều lĩnh vực của khoa học, kĩ thuật, y học, triết học,...
Một minh hoạ ấn tượng cho ứng dụng của công nghệ Bayesian updating là câu chuyện đội tìm kiếm cứu najn của Mỹ tìm kiếm một người đánh cá bị mất tích khi rơi xuống biển (F.D. Flam, The Odds, Continually Updated, The New York Times, September, 29, 2014). Thông tin đâu tiên mà đội tìm kiếm nhận được là ông Aldridge bị rơi xuống biển trong khoảng từ 9 giờ tối ngày 27-7-2014 đến 6 giờ sáng ngày hôm sau. Những giờ sau đó, các thông tin mới do các trực thăng và tàu cứu hộ thu thập được tiếp tục được nạp vào máy tính. Sử dụng công nghệ Bayesian updating thông qua một phần mềm gọi là Sarops, máy tính đã liên tục cập nhật và định vị ngày càng chính xác khu vực mà người mất tích có khả năng đang ở đó. Sau 12 giờ đội tìm kiếm đã phát hiện được người đánh cá đang ôm phao trôi trên biển, gần kiệt sức nhưng vẫn còn sống.
Lực lượng bảo vệ bờ biển, được hướng dẫn bởi phương pháp thống kê của Thomas Bayes, đã có thể tìm thấy ngư dân mất tích John Aldridge.
Nguồn ảnh: Daniel Shea, nytimes.com.
---
*71*

## Bài 19 CÔNG THỨC XÁC SUẤT TOÀN PHẦN VÀ CÔNG THỨC BAYES

## THUẬT NGỮ

- Công thức xác suất toàn phần
- Sơ đồ hình cây
- Công thức Bayes
## KIỂN THỨC, KĨ NĂNG

- Mô tả và biết vận dụng công thức xác suất toàn phần vào các tình huống có nội dung thực tiễn.
- Nắm được và biết vận dụng công thức Bayes vào các tình huống có nội dung thực tiễn.
## 1. CÔNG THỨC XÁC SUẤT TOÀN PHẦN

Số khán giả đến xem buổi biểu diễn ca nhạc ngoài trời phụ thuộc vào thời tiết. Giả sử, nếu trời khônga thì xác suất để bán hết vé là 0,9; còn nếu trờia thì xác suất để bán hết vé chỉ là 0,4. Dự báo thời tiết cho thấy xác suất để trờia vào buổi biểu diễn là 0,75. Nhà tổ chức sự kiện quan tâm đến xác suất để bán được hết vé là bao nhiêu.
Công thức xác suất trong Mục 1 sẽ trả lời cho ta câu hỏi đó.
<table><thead><tr><th>Hiện tại</th><th>Theo giờ</th><th>Ngày mai</th><th>3 ngày tới</th><th>5 ngày tới</th><th>7 ngày tới</th></tr></thead><tbody><tr><td colspan="6">Thời tiết Hà Nội ngày mai</td></tr><tr><td>01:00</td><td>25°/ 25°</td><td>Mua nhẹ</td><td></td><td>34 %</td><td>18.47 km/h</td></tr><tr><td>04:00</td><td>24°/ 24°</td><td>Mây cụm</td><td></td><td>6 %</td><td>11.45 km/h</td></tr><tr><td>07:00</td><td>24°/ 25°</td><td>Mây cụm</td><td></td><td>22 %</td><td>10.51 km/h</td></tr><tr><td>10:00</td><td>26°/ 26°</td><td>Mua nhẹ</td><td></td><td>64 %</td><td>11.16 km/h</td></tr><tr><td>13:00</td><td>26°/ 26°</td><td>Mua nhẹ</td><td></td><td>78 %</td><td>9.4 km/h</td></tr><tr><td>16:00</td><td>27°/ 28°</td><td>Mua nhẹ</td><td></td><td>31 %</td><td>10.19 km/h</td></tr><tr><td>19:00</td><td>25°/ 26°</td><td>Mây cụm</td><td></td><td>1 %</td><td>5.83 km/h</td></tr><tr><td>22:00</td><td>23°/ 23°</td><td>Mua nhẹ</td><td></td><td>33 %</td><td>8.6 km/h</td></tr></tbody></table>
> *Hình 6.1. Minh hoạ về dự báo thời tiết (Ảnh: https://thoitiet.edu.vn/)*

## H01. Hình thành công thức xác suất toàn phần

Gọi A là biến cố “Trờia” và B là biến cố “Bán hết vé” trong tình huống mở đầu.
a) Tính $P(A)$, $P(\bar{A})$, $P(B|A)$, $P(B|\bar{A})$.
b) Trong hai xác suất $P(A)$ và $P(B)$, nhà tổ chức sự kiện quan tâm đến xác suất nào nhất?
Dựa trên các dữ kiện đã biết, có thể tính được $P(B)$ hay không? Công thức sau đây giúp ta trả lời cho câu hỏi này.
Cho hai biến cố A và B. Khi đó, ta có công thức sau:
$$
P(B) = P(A) \cdot P(B|A) + P(\bar{A}) \cdot P(B|\bar{A}).
$$

Công thức trên được gọi là công thức xác suất toàn phần.
---
*72*

Ví dụ 1. Ông An hằng ngày đi làm bằng xe máy hoặc xe buýt. Nếu hôm nay ông đi làm bằng xe buýt thì xác suất để hôm sau ông đi làm bằng xe máy là 0,4. Nếu hôm nay ông đi làm bằng xe máy thì xác suất để hôm sau ông đi làm bằng xe buýt là 0,7. Xét một tuần mà thứ Hai ông An đi làm bằng xe buýt. Tính xác suất để thứ Tư trong tuần đó, ông An đi làm bằng xe máy.
## Giải

Gọi A là biến cố: “Thứ Ba, ông An đi làm bằng xe máy”; B là biến cố: “Thứ Tư, ông An đi làm bằng xe máy”. Ta cần tính $P(B)$. Theo công thức xác suất toàn phần, ta có:
$$
P(B) = P(A) \cdot P(B | A) + P(\bar{A}) \cdot P(B | \bar{A}).
$$

- Tính $P(A)$: Vì thứ Hai, ông An đi làm bằng xe buýt nên xác suất để thứ Ba (hôm sau), ông đi làm bằng xe máy là 0,4. vậy $P(A) = 0,4$.
- Tính $P(\bar{A})$: Ta có $P(\bar{A}) = 1 - 0,4 = 0,6$.
- Tính $P(B | A)$: Đây là xác suất để thứ Tư, ông An đi làm bằng xe máy nếu thứ Ba, ông An đi làm bằng xe máy.
- Theo giả thiết, nếu hôm nay ông đi làm bằng xe máy thì xác suất để hôm sau ông đi làm bằng xe buýt là 0,7 và đi làm bằng xe máy là $1 - 0,7 = 0,3$. Do đó, nếu thứ Ba, ông An đi làm bằng xe máy thì xác suất để thứ Tư, ông An đi làm bằng xe máy là 0,3. vậy $P(B | A) = 0,3$.
- Tính $P(B | \bar{A})$: Đây là xác suất để thứ Tư, ông An đi làm bằng xe máy nếu thứ Ba, ông An đi làm bằng xe buýt. Theo giả thiết, nếu hôm nay ông đi làm bằng xe buýt thì xác suất để hôm sau ông đi làm bằng xe máy là 0,4. Do đó nếu thứ Ba, ông An đi làm bằng xe buýt thì xác suất để thứ Tư, ông An đi làm bằng xe máy là 0,4. Suy ra $P(B | \bar{A}) = 0,4$. vậy:
$$
P(B) = P(A) \cdot P(B | A) + P(\bar{A}) \cdot P(B | \bar{A}) = 0,4 \cdot 0,3 + 0,6 \cdot 0,4 = 0,36.
$$

Lpolation tập 1. Trở lại tình huống mở đâu Mục 1. Tính xác suất để nhà tổ chức sự kiện bán hết vé.
Chú ý. Một phương pháp mô tả trực quan công thức xác suất toàn phần là dùng sơ đồ hình cây.
Trở lại Ví dụ 1. Kí hiệu A là biến cố: “Thứ Ba, ông An đi làm bằng xe máy”; B là biến cố: “Thứ Tư, ông An đi làm bằng xe máy”.
Ta vẽ sơ đồ hình cây như sau:
> *Hình 6.2. Sơ đồ hình cây mô tả xác suất của biến cố*

---
*73*

Trên nhánh cây OA và $\overline{OA}$ tương ứng ghi $P(A)$ và $P(\overline{A})$;
Trên nhánh cây AB và $\overline{AB}$ tương ứng ghi $P(B|A)$ và $P(\overline{B}|A)$;
Trên nhánh cây $\overline{AB}$ và $\overline{\overline{AB}}$ tương ứng ghi $P(B|\overline{A})$ và $P(\overline{B}|\overline{A})$.
Có hai nhánh cây đi tới B là OAB và $\overline{OAB}$. Vậy:
$$
P(B) = 0,4 \cdot 0,3 + 0,6 \cdot 0,4 = 0,36.
$$

- Luyên tập 2. Trở lại Ví dụ 1. Sử dụng sơ đồ hình cây, hãy mô tả cách tính xác suất để thứ Tư, ông An đi làm bằng xe buýt.
- Vận dụng. Hình dạng hạt của dot Hà Lan có hai hình: hạt trơn và hạt nhăn, có hai gene ứng với hai hình này là gene trội B và gene lặn b.
Khi cho lai hai cây dot Hà Lan, cây con lấy ngẫu nhiên một cách độc lập một gene từ cây bố và một gene từ cây mẹ để hình thành một pair gene. Giả sử cây bố và cây mẹ được chọn ngẫu nhiên từ một whan thể các cây dot Hà Lan, ở đó tỉ lệ cây mang gene bb, Bb tương ứng là 40% và 60%. Tính xác suất để cây con có gene bb.
Hướng dẫn:
Gọi A là biến cố: “Cây bố có gene bb”;
M là biến cố: “Cây con lấy gene b từ cây bố”;
N là biến cố: “Cây con lấy gene b từ cây mẹ”;
E là biến cố: “Cây con có gene bb”.
Theo giả thiết, M và N độc lập nên $P(E) = P(M) \cdot P(N)$.
Tính $P(M)$: Ta áp dụng công thức xác suất toàn phần:
$$
P(M) = P(A) \cdot P(M|A) + P(\overline{A}) \cdot P(M|\overline{A}). \quad (*)
$$

Ta có $P(A) = 0,4$; $P(\overline{A}) = 0,6$.
$P(M|A)$ là xác suất để cây con lấy gene b từ cây bố với điều kiện cây bố có gene bb.
Do đó $P(M|A) = 1$.
$P(M|\overline{A})$ là xác suất để cây con lấy gene b từ cây bố với điều kiện cây bố có gene Bb.
Do đó $P(M|\overline{A}) = \frac{1}{2}$.
Thay vào (*) ta được: $P(M) = 0,4 + 0,3 = 0,7$.
Tương tự tính được $P(N) = 0,7$.
Vậy $P(E) = P(M) \cdot P(N) = 0,7 \cdot 0,7 = 0,49$.
Từ kết quả trên suy ra trong một whan thể các cây dot Hà Lan, mà ở đó tỉ lệ cây bố và cây mẹ mang gene bb, Bb tương ứng là 40% và 60%, thì tỉ lệ cây con có gene bb là khoảng 49%.
- Luyên tập 3. Với giả thiết như vận dụng trên.
- a) Hãy ước lượng tỉ lệ cây con có gene BB.
- b) Sử dụng kết quả của vận dụng trên và câu a, hãy ước lượng tỉ lệ cây con có gene Bb.
---
*74*

## 2. CÔNG THỨC BAYES

Trong Y học, để chẩn đoán bệnh X nào đó, người ta thường dùng một xét nghiệm. Xét nghiệm dương tính, tức là xét nghiệm đó kết luận một người mắc bệnh X. Xét nghiệm âm tính, tức là xét nghiệm đó kết luận một người không mắc bệnh X. Vì không có một xét nghiệm nào tuyệt đối đúng nên trên thực tế có thể xảy ra hai sai lầm sau:
- Xét nghiệm dương tính nhưng thực tế người xét nghiệm không mắc bệnh. Ta gọi đây là dương tính giả.
- Xét nghiệm âm tính nhưng thực tế người xét nghiệm lại mắc bệnh. Ta gọi đây là âm tính giả.
Ông M đi xét nghiệm bệnh hiểm nghèo X. Biết rằng, nếu một người mắc bệnh X thì với xác suất 0,95 xét nghiệm cho dương tính; nếu một người không bị bệnh X thì với xác suất 0,01 xét nghiệm cho dương tính.
Xét nghiệm của ông M cho kết quả dương tính. Ông M hoảng hốt khi nghĩ rằng mình có xác suất 0,95 mắc bệnh hiểm nghèo X. Mục 2 giúp chúng ta hiểu đúng xác suất đó.
Ảnh: https://thuocdantoc.vn/
### HĐ2. Phân biệt $P(A | B)$ và $P(B | A)$

Trong tình huống mở đâu Mục 2, gọi A là biến cố: “Ông M mắc bệnh hiểm nghèo X”; B là biến cố: “Xét nghiệm cho kết quả dương tính”.
- a) Nêu các nội dung còn thiếu tương ứng với “(?)” để hoàn thành các câu sau đây:
- $P(A | B)$ là xác suất để (?) với điều kiện (?);
- $P(B | A)$ là xác suất để (?) với điều kiện (?).
- b) 0,95 là $P(A | B)$ hay $P(B | A)$? Có phải ông M có xác suất 0,95 mắc bệnh hiểm nghèo X không?
Công thức sau đây cho ta tính $P(A | B)$ khi biết $P(B | A)$ và $P(A)$.
Cho A và B là hai biến cố, với $P(B) > 0$.
Khi đó, ta có công thức sau:
$$
P(A|B) = \frac{P(A) \cdot P(B|A)}{P(A) \cdot P(B|A) + P(\bar{A}) \cdot P(B|\bar{A})}
$$

Công thức trên có tên là công thức Bayes.
Công thức Bayes đóng vai trò quan trọng trong Lí thuyết Xác suất.
> *Thomas Bayes (1701 – 1761)*

Chú ý. Theo công thức xác suất toàn phần, ta có:
$$
P(B) = P(A) \cdot P(B|A) + P(\bar{A}) \cdot P(B|\bar{A})
$$

Do đó, công thức Bayes còn có thể viết dưới dạng:
$$
P(A|B) = \frac{P(A) \cdot P(B|A)}{P(B)}
$$

Ý nghĩa của công thức Bayes: Một nhà nghiên cứu quan tâm đến xác suất xảy ra của biến cố A. Theo tính toán ban đâu A có xác suất là $P(A) = p$. Sau đó, nhà nghiên cứu có được thông tin rằng: “Biến cố B đã xảy ra”. Với thông tin mới này, nhà nghiên cứu sẽ cập nhật lại hiểu biết của mình về khả năng xảy ra biến cố A, bằng cách tính $P(A | B)$, xác suất của A khi biết B đã xảy ra. Công thức Bayes cho ta tính $P(A | B)$.
---
*75*

- Ví dụ 2. Trong một kì thi tốt nghiệp trung học phổ thông, một tỉnh X có 80% học sinh lựa chọn tổ hợp A00 (gồm các môn Toán, Vật lí, Hoá học). Biết rằng, nếu một học sinh chọn tổ hợp A00 thì xác suất để học sinh đó đỗ đại học là 0,6; còn nếu một học sinh không chọn tổ hợp A00 thì xác suất để học sinh đó đỗ đại học là 0,7. Chọn ngẫu nhiên một học sinh của tỉnh X đã tốt nghiệp trung học phổ thông trong kì thi trên. Biết rằng học sinh này đã đỗ đại học. Tính xác suất để học sinh đó chọn tổ hợp A00.
## Giải

Gọi A là biến cố: “Học sinh đó chọn tổ hợp A00”; B là biến cố: “Học sinh đó đỗ đại học”.
Ta cần tính $P(A | B)$. Theo công thức Bayes, ta cần biết: $P(A)$, $P(\bar{A})$, $P(B|A)$ và $P(B|\bar{A})$.
$$
\text{Ta có: } P(A) = 0,8; \quad P(\bar{A}) = 1 - P(A) = 1 - 0,8 = 0,2.
$$

$P(B | A)$ là xác suất để một học sinh đỗ đại học với điều kiện học sinh đó chọn tổ hợp A00 $\Rightarrow P(B | A) = 0,6$.
$P(B | \bar{A})$ là xác suất để một học sinh đỗ đại học với điều kiện học sinh đó không chọn tổ hợp A00 $\Rightarrow P(B | \bar{A}) = 0,7$.
Thay vào công thức Bayes ta được:
$$
P(A|B) = \frac{P(A) \cdot P(B|A)}{P(A) \cdot P(B|A) + P(\bar{A}) \cdot P(B|\bar{A})} = \frac{0,8 \cdot 0,6}{0,8 \cdot 0,6 + 0,2 \cdot 0,7} \approx 0,7742.
$$

- Luyên tập 4. Trong một kho rược có 30% là rược loại I. Chọn ngẫu nhiên một chai rược đưa cho ông Tùng, một người sành rược, để nấm thử. Biết rằng, một chi rược loại I có xác suất 0,9 để ông Tùng xác nhận là loại I; một chi rược không phải loại I có xác suất 0,95 để ông Tùng xác nhận đây không phải là loại I. Sau khi nấm, ông Tùng xác nhận đây là rược loại I. Tính xác suất để chi rược đúng là rược loại I.
- Ví dụ 3. Trở lại tình huống mở đâu Mục 2. Tính xác suất để ông M mắc bệnh hiểmX nếu kết quả xét nghiệm cho kết quả dương tính.
## Giải

Gọi A là biến cố: “Ông M mắc bệnh hiểmX”; B là biến cố: “Xét nghiệm cho kết quả dương tính”.
Ta cần tính $P(A | B)$.
Theo công thức Bayes để tính $P(A | B)$, ta cần biết: $P(A)$, $P(\bar{A})$, $P(B|A)$ và $P(B|\bar{A})$.
Gọi $p$ là tỉ lệ dân số mắc bệnh hiểmX.
$$
\text{Khi đó } P(A) = p. \text{ Suy ra } P(\bar{A}) = 1 - p.
$$

$P(B | A)$ là xác suất để ông M có xét nghiệm là dương tính nếu ông M mắc bệnh hiểmX $\Rightarrow P(B | A) = 0,95$.
$P(B | \bar{A})$ là xác suất để ông M có xét nghiệm là dương tính nếu ông M không mắc bệnh hiểmX $\Rightarrow P(B | \bar{A}) = 0,01$.
Thay vào công thức Bayes ta có:
$$
P(A|B) = \frac{P(A) \cdot P(B|A)}{P(A) \cdot P(B|A) + P(\bar{A}) \cdot P(B|\bar{A})} = \frac{p \cdot 0,95}{p \cdot 0,95 + (1-p) \cdot 0,01}.
$$

---
*76*

Luyên tập 5. Trở lại tình huống mở đâu Mục 2. Thống kê cho thấy tỉ lệ dân số mắc bệnh hiểmX là 0,2%.
- a) Trước khi tiến hành xét nghiệm, xác suất mắc bệnh hiểmX của ông M là bao nhiêu?
- b) Sau khi xét nghiệm cho kết quả dương tính, xác suất mắc bệnh hiểmX của ông M là bao nhiêu?
Ví dụ 4. Một thống kê cho thấy tỉ lệ dân số mắc bệnh hiểmY là 0,5%. Bà N đi xét nghiệm bệnh hiểmY và nhận được kết quả là âm tính. Biết rằng, nếu mắc bệnh hiểmY thì với xác suất 0,94 xét nghiệm là dương tính; nếu không bị bệnh hiểmY thì với xác suất 0,97 xét nghiệm là âm tính.
- a) Trước khi tiến hành xét nghiệm xác suất không mắc bệnh hiểmY của bà N là bao nhiêu?
- b) Sau khi xét nghiệm cho kết quả âm tính, xác suất không mắc bệnh hiểmY của bà N là bao nhiêu?
## Giải

Gọi A là biến cố: “Bà N bị bệnh hiểmY”; B là biến cố: “Xét nghiệm cho kết quả dương tính”.
- a) Trước khi tiến hành xét nghiệm, xác suất không mắc bệnh hiểmY của bà N là
$$
P(\bar{A}) = 1 - P(A) = 1 - 0,005 = 0,995.
$$

- b) Ta cần tính $P(\bar{A}|\bar{B})$.
Theo công thức Bayes ta có
$$
P(\bar{A}|\bar{B}) = \frac{P(\bar{A}) \cdot P(\bar{B}|\bar{A})}{P(\bar{A}) \cdot P(\bar{B}|\bar{A}) + P(A) \cdot P(\bar{B}|A)}
$$

$P(\bar{B}|\bar{A})$ là xác suất để bà N có xét nghiệm là âm tính nếu bà N không bị bệnh Y.
Theo bài ra ta có:
$$
P(\bar{B}|\bar{A}) = 0,97;
$$

$P(\bar{B}|A)$ là xác suất để bà N có xét nghiệm là âm tính nếu bà N bị bệnh Y;
$$
P(\bar{B}|A) = 1 - 0,94 = 0,06.
$$

Thay vào công thức Bayes ta có
$$
P(\bar{A}|\bar{B}) = \frac{0,995 \cdot 0,97}{0,995 \cdot 0,97 + 0,005 \cdot 0,06} \approx 0,9997.
$$

Như vậy, với xét nghiệm cho kết quả âm tính, xác suất không mắc bệnh Y của bà N tăng lên thành 99,97% (trước xét nghiệm là 99,5%).
## BÀI TẬP

- 6.7. Trong quân sự, một máy bay chiến đấu của đối phương có thể xuất hiện ở vị trí X với xác suất 0,55. Nếu máy bay đó không xuất hiện ở vị trí X thì nó xuất hiện ở vị trí Y. Để phòng thủ, các bệ phóng tên lửa được bố trí tại các vị trí X và Y. Khi máy bay đối phương xuất hiện ở vị trí X hoặc Y thì tên lửa sẽ được phóng để hạ máy bay đó.
Xét phương án tác chiến sau: Nếu máy bay xuất hiện tại X thì bắn 2 quả tên lửa và nếu máy bay xuất hiện tại Y thì bắn 1 quả tên lửa.
---
*77*

- Biết rằng, xác suất bắn trúng máy bay của mỗi quả tên lửa là 0,8 và các bệ phóng tên lửa hoạt động độc lập. máy bay bị bắn hạ nếu nó trúng ít nhất 1 quả tên lửa. Tính xác suất bắn hạ máy bay đối phương trong phương án tác chiến nêu trên.
- 6.8. Có hai chuồng to. Chuồng I có 5 con to đen và 10 con to trắng. Chuồng II có 7 con to đen và 3 con to trắng. Trước tiên, từ chuồng II lấy ra ngẫu nhiên 1 con to rồi cho vào chuồng I. Sau đó, từ chuồng I lấy ra ngẫu nhiên 1 con to. Tính xác suất để con to được lấy ra là con to trắng.
- 6.9. tại nhà máy X sản xuất linh kiện điện tử tỉ lệ sản phẩm đạt tiêu chuẩn là 80%. Trước khi xuất xưởng ra thị trường, các linh kiện điện tử đều phải qua khâu kiểm tra chất lượng để đóng dấu OTK. Vì sự kiểm tra không tuyệt đối hoàn hảo nên nếu một linh kiện điện tử đạt tiêu chuẩn thì nó có xác suất 0,99 được đóng dấu OTK; nếu một linh kiện điện tử không đạt tiêu chuẩn thì nó có xác suất 0,95 không được đóng dấu OTK. Chọn ngẫu nhiên một linh kiện điện tử của nhà máy X trên thị trường.
- a) Tính xác suất để linh kiện điện tử đó được đóng dấu OTK.
- b) Dùng sơ đồ hình cây, hãy mô tả cách tính xác suất để linh kiện điện tử được chọn không được đóng dấu OTK.
- 6.10. Có hai đội thi đấu môn Bắn súng. Đội I có 5 vận động viên, đội II có 7 vận động viên. Xác suất đạt huy chương vàng của mỗi vận động viên đội I và đội II tương ứng là 0,65 và 0,55. Chọn ngẫu nhiên một vận động viên.
- a) Tính xác suất để vận động viên này đạt huy chương vàng;
- b) Giả sử vận động viên được chọn đạt huy chương vàng. Tính xác suất để vận động viên này thuộc đội I.
- 6.11. Một bộ lọc được sử dụng để chặn thư rác trong các tài khoản thư điện tử. Tuy nhiên, vì bộ lọc không tuyệt đối hoàn hảo nên một thư rác bị chặn với xác suất 0,95 và một thư đúng (không phải là thư rác) bị chặn với xác suất 0,01. Thống kê cho thấy tỉ lệ thư rác là 3%.
- a) Chọn ngẫu nhiên một thư bị chặn. Tính xác suất để đó là thư rác.
- b) Chọn ngẫu nhiên một thư không bị chặn. Tính xác suất để đó là thư đúng.
- c) Trong số các thư bị chặn, có bao nhiêu phần trăm là thư đúng? Trong số các thư không bị chặn, có bao nhiêu phần trăm là thư rác?
---
*78*

BÀI TẬP CUỐI CHƯƠNG VI
## A - TRẮC NGHIỆM

Sử dụng dữ kiện sau để trả lời các câu từ 6.12 đến 6.14:
$$
\text{Cho } P(A) = \frac{2}{5}; P(B|A) = \frac{1}{3}; P(B|\bar{A}) = \frac{1}{4}.
$$

- 6.12. Giá trị của $P(AB)$ là
- A. $\frac{2}{15}$.
- B. $\frac{3}{16}$.
- C. $\frac{1}{5}$.
- D. $\frac{4}{15}$.
- 6.13. Giá trị của $P(B\bar{A})$ là
- A. $\frac{1}{7}$.
- B. $\frac{4}{19}$.
- C. $\frac{4}{21}$.
- D. $\frac{3}{20}$.
- 6.14. Giá trị của $P(B)$ là
- A. $\frac{19}{60}$.
- B. $\frac{17}{60}$.
- C. $\frac{9}{20}$.
- D. $\frac{7}{30}$.
Sử dụng dữ kiện sau để trả lời các câu từ 6.15 đến 6.17:
Bạn An có một túi gồm một số chiếc kẹo cùng loại, chỉ khác màu, trong đó có 6 chiếc kẹo sô cô la đen, còn lại 4 chiếc kẹo sô cô la trắng. An lấy ngẫu nhiên 1 chiếc kẹo trong túi để cho Bình, rồi lại lấy ngẫu nhiên tiếp 1 chiếc kẹo nữa trong túi và cũng đưa cho Bình.
- 6.15. Xác suất để Bình nhận được 2 chiếc kẹo sô cô la đen là
- A. $\frac{1}{3}$.
- B. $\frac{1}{4}$.
- C. $\frac{2}{5}$.
- D. $\frac{3}{7}$.
- 6.16. Xác suất để Bình nhận được 2 chiếc kẹo sô cô la trắng là
- A. $\frac{1}{5}$.
- B. $\frac{2}{15}$.
- C. $\frac{3}{16}$.
- D. $\frac{4}{17}$.
- 6.17. Xác suất để Bình nhận được chiếc kẹo sô cô la đen ở lần thứ nhất, chiếc kẹo sô cô la trắng ở lần thứ hai là
- A. $\frac{1}{5}$.
- B. $\frac{3}{16}$.
- C. $\frac{1}{4}$.
- D. $\frac{4}{17}$.
## B - TỰ LUẬN

- 6.18. Để thử nghiệm tác dụng điều trị bệnh mất ngủ của hai loại thuốc X và thuốc Y, người ta tiến thành thử nghiệm trên 4 000 người bệnh tình nguyên. Kết quả được cho trong bảng thống kê $2 \times 2$ sau:
---
*79*

<table><thead><tr><th>Dùng thuốc<br>Kết quả</th><th>X</th><th>Y</th></tr></thead><tbody><tr><td>Khởi bệnh</td><td>1 600</td><td>1 200</td></tr><tr><td>Không khởi bệnh</td><td>800</td><td>400</td></tr></tbody></table>
Chọn ngẫu nhiên 1 người bệnh tham gia tình nguyên thử nghiệm thuốc.
a) Tính xác suất để người đó khỏi bệnh nếu biết người bệnh đó uống thuốc X.
b) Tính xác suất để người bệnh đó uống thuốc Y, biết rằng người đó khỏi bệnh.
- 6.19. Một nhóm có 25 học sinh, trong đó có 14 em học khá môn Toán, 16 em học khá môn Vật lí, 1 em không học khá cả hai môn Toán và môn Vật lí. Chọn ngẫu nhiên một học sinh trong số đó. Tính xác suất để học sinh đó:
a) Học khá môn Toán, đồng thời học khá môn Vật lí;
b) Học khá môn Toán, nhưng không học khá môn Vật lí;
c) Học khá môn Toán, biết rằng học sinh đó học khá môn Vật lí.
- 6.20. Chuồng I có 5 con gà mái, 2 con gà trống. Chuồng II có 3 con gà mái, 5 con gà trống. Bác Mai bắt một con gà trong số đó theo cách sau: “Bác tung một con xúc xắc cân đối, đồng chất. Nếu số chấm chia hết cho 3 thì bác chọn chuồng I. Nếu số chấm không chia hết cho 3 thì bác chọn chuồng II. Sau đó, từ chuồng đã chọn bác bắt ngẫu nhiên một con gà”. Tính xác suất để bác Mai bắt được con gà mái.
- 6.21. Một loại vaccine được tiêm ở địa phương X. Người có bệnh nền thì với xác suất 0,35 có phản ứng phụ sau tiêm; người không có bệnh nền thì chỉ có phản ứng phụ sau tiêm với xác suất 0,16. Chọn ngẫu nhiên một người được tiêm vaccine và người này có phản ứng phụ. Tính xác suất để người này có bệnh nền, biết rằng tỉ lệ người có bệnh nền ở địa phương X là 18%.
---
*80*

HOẠT ĐỘNG THỰC HÀNH TRẢI NGHIỆM
## TÍNH NGUYÊN HÀM VÀ TÍCH PHÂN VỚI PHẦN MỀM GEOGEBRA.

## TÍNH GẦN ĐÚNG TÍCH PHÂN BĂNG PHƯƠNG PHÁP HÌNH THANG

## MỤC TIÊU

Thực hành tính nguyên hàm và tính gần đúng tích phân với phần mềm GeoGebra. Tính gần đúng tích phân bằng phương pháp hình thang trong trường hợp hàm dưới dấu tích phân cho dạng bảng (tại một số mốc) hoặc cho bởi một đồ thị (mà ta không biết phương trình của nó) hoặc không có nguyên hàm dưới dạng hàm sơ cấp.
## 1. TÍNH NGUYÊN HÀM VÀ TÍCH PHÂN VỚI PHẦN MỀM GEOGEBRA

Khởi động phần mềm GeoGebra [1], chọn Complex Adaptive System (CAS) để thực hiện tính toán nguyên hàm và tích phân.
## a) Tính nguyên hàm của hàm số

Để tính nguyên hàm của hàm số, ta dùng lênh IntegralSymbolic (<hàm số>), kết quả sẽ được hiện thị ngay bên dưới.
$$
\begin{array}{ll} 1 & \text{IntegralSymbolic}(\sin(2x)) \\ \bullet & \rightarrow \frac{-1}{2} \cos(2x) + c_1 \end{array}
$$

$$
\begin{array}{ll} 2 & \text{IntegralSymbolic}\left(\frac{x + \sqrt{x}}{\sqrt[3]{x}}\right) \\ \rightarrow & \frac{3}{5} \sqrt[3]{x^2} x + \frac{6}{7} \sqrt[6]{x} x + c_2 \end{array}
$$

$$
\begin{array}{ll} 2 & \text{IntegralSymbolic}\left(x(1 + x^2)^{\frac{3}{2}}\right) \\ \rightarrow & \frac{1}{5} \sqrt{x^2 + 1} (x^2 + 1)^2 + c_2 \end{array}
$$

$$
\begin{array}{ll} 2 & \text{IntegralSymbolic}(x \sin(2x + 1)) \\ \rightarrow & \frac{1}{4} \sin(2x + 1) - \frac{1}{2} x \cos(2x + 1) + c_2 \end{array}
$$

---
*Hình T1*

---
*81*

## b) Tính tích phân

Để tính gần đúng tích phân, ta dùng lệch NIntegral (<hàm số, giá trị đầu, giá trị cuối>), kết quả sẽ được hiện thị ngay bên dưới.
$$
\text{1} \quad \text{NIntegral}\left(\frac{1+x}{\sqrt{x}}, 1, 30\right) \rightarrow 117.83
$$

$$
\text{1} \quad \text{NIntegral}\left((\sin(x) + \cos(x))^2, 0, \frac{\pi}{2}\right) \rightarrow 2.57
$$

$$
\text{1} \quad \text{NIntegral}\left(\sqrt{1 + \sin 2x}, 0, \pi\right) \rightarrow 4.95
$$

$$
\text{1} \quad \text{NIntegral}\left(x^2 e^x, -1, 1\right) \rightarrow 0.88
$$

> *Hình T2*

Chú ý. Nếu muốn sử dụng giao diện tiếng Việt, sau khi khởi động GeoGebra, chọn Options → Language → Vietnamese/Tiếng Việt. Khi đó, thay vì cú pháp lệch tiếng Anh như trình bày ở trên, ta dùng cú pháp lệch tiếng Việt tương ứng như trong bảng sau:
<table><thead><tr><td>Lệnh</td><td>Cú pháp lệch tiếng Anh</td><td>Cú pháp lệch tiếng Việt</td></tr></thead><tbody><tr><td>Tính nguyên hàm</td><td>IntegralSymbolic (<hàm số>)</td><td>TíchPhân (<hàm số>)</td></tr><tr><td>Tính tích phân</td><td>NIntegral (<hàm số, giá trị đầu, giá trị cuối>)</td><td>TíchPhânXácĐịnh (<hàm số, giá trị đầu, giá trị cuối>)</td></tr></tbody></table>
### Thực hành 1. Sử dụng phần mềm GeoGebra, tính:
$$
\text{a)} \int \frac{x^2 - 2x + 2}{x + 1} dx;
$$

$$
\text{b)} \int_{0}^{\frac{\pi}{2}} e^x \cos 2x dx.
$$

## 2. TÍNH GẦN ĐÚNG TÍCH PHÂN BĂNG PHƯƠNG PHÁP HÌNH THANG

Để tính tích phân $\int_a^b f(x) dx$ bằng định nghĩa, ta cần biết một nguyên hàm $F(x)$ của $f(x)$ trên đoạn $[a; b]$. Khi đó:
$$
\int_a^b f(x) dx = F(b) - F(a).
$$

Tuy nhiên, nếu hàm số $f(x)$ không có nguyên hàm dưới dạng hàm sơ cấp, chẳng hạn, người ta biết rằng
$$
\int e^{x^2} dx; \int e^{-x^2} dx; \int \frac{\sin x}{x} dx; \int \frac{\cos x}{x} dx; \int \frac{e^x}{x} dx; \int \frac{1}{\sqrt{1-x^3}} dx; \dots
$$

không phải là những hàm số sơ cấp, thì không thể dùng định nghĩa trên được. Tình huống tương tự xuất hiện khi $f(x)$ cho bởi một đồ thị mà ta không biết phương trình của nó. Khi đó, ta cần tính xấp xỉ $\int_a^b f(x) dx$ bằng các phương pháp số.
---
*82*

Phương pháp đơn giản nhất là **phương pháp hình thang**, có nội dung như sau:
Giả sử $f(x)$ là hàm số liên tục trên đoạn $[a; b]$. Khi đó:
$$
\int_a^b f(x) dx \approx \frac{b-a}{2n} [f(x_0) + 2f(x_1) + 2f(x_2) + \dots + 2f(x_{n-1}) + f(x_n)],
$$

ở đó đoạn $[a; b]$ được chia thành $n$ đoạn con $[x_0; x_1]$, $[x_1; x_2]$, ..., $[x_{n-1}; x_n]$, mỗi đoạn có độ dài là $\Delta x = \frac{b-a}{n}$.
Khi $f(x)$ là hàm liên tục và không âm trên đoạn $[a; b]$, ta có:
**Ý nghĩa hình học:** Diện tích của hình phẳng giới hạn bởi đồ thị $y = f(x)$, trục hoành và hai đường thẳng $x = a$, $x = b$ xấp xỉ với tổng diện tích của các hình thang con $A_1, A_2, \dots, A_n$ (H.T3).
**Đánh giá sai số:** Người ta chứng minh được rằng nếu $f''(x)$ liên tục trên đoạn $[a; b]$ thì sai số $|E|$ của phương pháp hình thang được đánh giá như sau:
$$
|E| \le \frac{(b-a)^3 M}{12n^2}, \text{ trong đó } M = \max_{x \in [a; b]} |f''(x)|.
$$

**Thuật toán:** Để tính xấp xỉ $\int_a^b f(x) dx$ với độ chính xác không vượt quá số $\varepsilon$ cho trước, ta thực hiện lần lượt các bước sau:
Bước 1. Tính $f''(x)$ và tìm $M = \max_{x \in [a; b]} |f''(x)|$ (hoặc đánh giá $\max_{x \in [a; b]} |f''(x)| \le M$, nếu việc tìm chính xác là khó).
Bước 2. Với sai số $\varepsilon$ cho trước, tìm số tự nhiên $n$ (nhỏ nhất) sao cho
$$
|E| \le \frac{(b-a)^3 M}{12n^2} < \varepsilon.
$$

Bước 3. Chia đoạn $[a; b]$ thành $n$ đoạn con có độ dài bằng nhau và áp dụng công thức hình thang.
>> **Ví dụ.** Tính gần đúng $\int_0^1 e^{-x^2} dx$ với độ chính xác nhỏ hơn 0,01.
**Giải**
a) Ta có: $f(x) = e^{-x^2}$; $f'(x) = -2xe^{-x^2}$;
$$
f''(x) = 4x^2e^{-x^2} - 2e^{-x^2}; f'''(x) = 4x(3 - 2x^2)e^{-x^2}; f'''(x) = 0 \Leftrightarrow x = 0 \text{ hoặc } x = \pm\sqrt{\frac{3}{2}}.
$$

$$
\text{Ta có: } f''(0) = -2; f''\left(\pm\sqrt{\frac{3}{2}}\right) = \frac{4}{e\sqrt{e}}; f''(1) = \frac{2}{e}.
$$

$$
\text{Do đó } M = \max_{x \in [0;1]} |f''(x)| = |f''(0)| = 2.
$$

---
*83*

b) Ta cần tìm $n$ sao cho
$$
\frac{(1-0)^3 \cdot 2}{12n^2} < 0,01 \Leftrightarrow \frac{1}{6n^2} < 0,01 \Leftrightarrow n > 4.
$$

Do đó, ta chọn $n = 5$.
c) Chia đoạn $[0; 1]$ thành 5 đoạn có độ dài bằng nhau là $[0; 0,2]$, $[0,2; 0,4]$, $[0,4; 0,6]$, $[0,6; 0,8]$, $[0,8; 1]$.
Áp dụng công thức hình thang, ta có:
$$
\int_{0}^{1} e^{-x^2} dx \approx \frac{1-0}{10} \left[ \frac{1}{e^0} + \frac{2}{e^{0,04}} + \frac{2}{e^{0,16}} + \frac{2}{e^{0,36}} + \frac{2}{e^{0,64}} + \frac{1}{e} \right] \approx 0,744.
$$

- » Thực hành 2. Sử dụng phương pháp hình thang, tính gần đúng $\int_{1}^{2} \frac{e^x}{x} dx$ với độ chính xác 0,01.
- » Vận dụng. Một thân cây dài 4,8 m được cắt thành các khúc gỗ dài 60 cm. Người ta đo đường kính của mỗi mặt cắt ngang và diện tích $S$ của nó được ghi lại trong bảng dưới đây, ở đây $x$ (cm) là khoảng cách tính từ đỉnh thân cây đến vết cắt.
<table><tr><td>x (cm)</td><td>0</td><td>60</td><td>120</td><td>180</td><td>240</td><td>300</td><td>360</td><td>420</td><td>480</td></tr><tr><td>S (cm²)</td><td>240</td><td>248</td><td>256</td><td>260</td><td>264</td><td>272</td><td>298</td><td>316</td><td>320</td></tr></table>
Tìm thể tích gần đúng của thân cây này.
Hướng dẫn.
Thể tích cần tính là $V = \int_{0}^{480} S(x) dx$, trong đó $S(x)$ là diện tích mặt cắt ngang tại vị trí cách đỉnh thân cây một khoảng $x$ (cm). Sử dụng phương pháp hình thang để tính gần đúng tích phân này.
---
*84*

VỀ ĐỒ HOẠ 3D VỚI PHẦN MỀM GEOGEBRA
AutoCAD và GeoGebra là các phần mềm hỗ trợ vẽ hình 2D, 3D trên máy tính. AutoCAD được sử dụng nhiều trong vẽ thiết kế kiến trúc, kĩ thuật, GeoGebra được dùng nhiều trong giáo dục. Nền tảng toán học cho các phần mềm này là hình học trong mặt phẳng toạ độ (hình 2D) và hình học trong không gian toạ độ (hình 3D). Em hãy trải nghiệm với việc dùng phần mềm GeoGebra cho một số thiết kế 3D.
## 1. VỀ TAM GIÁC PENROSE

> *Cầu thang bất khả*

> *Tam giác Penrose*

Tranh “Cầu thang bất khả” cho ta cảm giác rằng có mô hình cầu thang mà từng bước đưa ta lên cao, nhưng cuối cùng thì ta vẫn ở sàn nằm ngang đồng mức nơi xuất phát, đó là một điều không thể.
Hình ảnh “Tam giác Penrose” thể hiện một mô hình trong không gian mà có thể nhìn nó như được ghép từ ba hình chữ nhật cùng kích thước (ứng với ba cạnh) đối một vuông góc với nhau. đó cũng là một mô hình không thể thực hiện được trong thực tế.
Nếu tìm trên mạng Internet từ khoá “impossible models”, ta có thể bắt gặp nhiều hình ảnh cho các mô hình mà cũng như Cầu thang bất khả và Tam giác Penrose, chúng khả dĩ, hợp lí ở từng bộ phận, phạm vi-hep, nhưng tổng thể thì không.
Cấu trúc Cầu thang bất khả (Impossible Straircse) là sáng tạo nghệ thuật của hoạ sĩ Thụy Biển Oscar Reutersvard từ half đâu thế kỉ XX. Sau này, nhà Vật lí – Toán học lớn Sir Roger Penrose cũng đưa ra ý tưởng này mà điển hình là “Tam giác Penrose” để nói lên nguyên lí bất khả trong nhận thức cái toàn bộ, rằng nhận thức, mặc dù mỗi ngày một tiến hoá, nhưng không bao giờ đạt đến chỗ biết hết, biết đầy đủ, biết tận cùng. (Theo: F. David Peat (2002), From Certainty to Uncertainty: The Story of Science and Ideas in the Twentieth Century, Joseph Henry Press)
---
*85*

Trong hoạt động trải nghiệm này, em hãy theo hướng dẫn sau, để vẽ tam giác Penrose bằng cách dựng các hình hợp chữ nhật và lựa chọn một góc nhìn thích hợp.
**Chú ý.** Sử dụng giao diện GeoGebra bằng Tiếng Việt: Vào mục *Thiết lập*, chọn *Ngôn ngữ*, chọn *Tiếng Việt*. Các hướng dẫn được đưa ra trong bài học này ứng với phiên bản GeoGebra Classic.
- **Bước 1.** Mở phần mềm GeoGebra, vào mục Hiển thị và lần lượt lựa chọn các mục sau: Hiển thị danh sách đối tượng, Vùng làm việc, Hiển thị dạng 3D, Khung nhập lệnh.
- **Bước 2.** Trong Khung nhập lệnh, lần lượt sử dụng các đoạn lệnh sau:
<table><thead><tr><td>Đoạn lệnh</td><td>Ý nghĩa</td></tr></thead><tbody><tr><td>DaGiac((0, 0, 0), (-1, 0, 0), 4, TrucTung)</td><td>Hình vuông có toạ độ 2 đỉnh là (0, 0, 0), (-1, 0, 0) và nằm trong mặt phẳng (Oxz).</td></tr><tr><td>DaGiac((0, 9, 0), (0, 10, 0), 4, TrucZ)</td><td>Hình vuông có toạ độ 2 đỉnh là (0, 9, 0), (0, 10, 0) và nằm trong mặt phẳng (Oxy).</td></tr><tr><td>DaGiac((-1, 0, 0), (-1, 1, 0), 4, TrucHoanh)</td><td>Hình vuông có toạ độ 2 đỉnh là (-1, 0, 0), (-1, 1, 0) và nằm trong mặt phẳng (Oyz).</td></tr><tr><td>HìnhLăngTrụ(TenDaGiac1, 9)</td><td>Hình lăng trụ có đáy là TenDagiac1 và chiều cao bằng 9 nằm ở phần dương của trục Oy.</td></tr><tr><td>HìnhLăngTrụ(TenDaGiac2, 9)</td><td>Hình lăng trụ có đáy là TenDagiac2 và chiều cao bằng 9 nằm ở phần dương của trục Oz.</td></tr><tr><td>HìnhLăngTrụ(TenDaGiac3, -9)</td><td>Hình lăng trụ có đáy là TenDagiac3 và chiều cao bằng 9 nằm ở phần âm của trục Ox.</td></tr><tr><td>DaGiac((0, 9, 0), (0, 10, 0), (0, 10, 9), (0, 9, 8))</td><td>Đa giác có toạ độ 4 đỉnh là (0, 9, 0), (0, 10, 0), (0, 10, 9), (0, 9, 8).</td></tr></tbody></table>
---
*86*

- Bước 3. Di chuyển con trở vào khoảng trắng trong khung Hiển thị danh sách đối tượng, sau đó nháy chuột phải, lựa chọn mục Các đối tượng phụ.
- Bước 4. Di chuyển con trở vào mục Hình đa giác trong khung Hiển thị danh sách đối tượng, sau đó nháy chuột phải và lựa chọn mục Hiển thị đối tượng để ẩn 3 hình vuông đã dụng.
Làm tương tự Bước 4 cho đối tượng Doạn thẳng và đối tượng Hình� giác để ẩn tất cả các đoạn thẳng và� giác.
- Bước 5. Trong khung Hiển thị danh sách đối tượng, di chuyển con trở đến ô tròn màu trắng của mục Mat4, sau đó nháy chuột để Hiển thị Mat4.
Tiếp tục nháy chuột chọn Mat4, di chuyển con trở đến biểu tượng thiết lập màu và sự trong suốt để tô màu cho� giác (ở đây ta tô màu đỏ và kéo thanh trượt để ở độ đâm lớn nhất).
Làm tương tự Bước 5 cho các đối tượng:
Mat12 (ở đây ta tô màu đỏ);
Mat7, Mat11 (ở đây ta tô hai mặt này màu xanh da trời);
Mat2, q1 (ở đây ta tô hai mặt này màu xanh lá cây).
---
*87*

- Bước 6. Di chuyển con trở vào khoảng trắng trong khung Vùng làm việc, chọn công cụ để chèn nút tạo góc nhìn thích hợp.
Sau đó nháy chuột vào khoảng trắng trong khung Vùng làm việc, cửa sổ mới được bật ra, điền tên tiêu đề, chẳng hạn “TamgiacPenrose” và GeoGebra Scrip, chẳng hạn “setview direction [(-1, -1, -1)]”.
Sau khi tạo nút xong, nháy chuột vào nút Tam giác Penrose vừa tạo sẽ thu được hình vẽ sau.
## 2. VỀ MẠT MOBIUS

> *Mặt cầu*

> *Mặt trụ*

> *Mặt Mobius*

Từ một mảnh giấy hình chữ nhật $ABCD$, nếu dán hai mép $AB$ và $DC$ trùng nhau mà điểm $A$ trùng điểm $D$, điểm $B$ trùng điểm $C$ thì ta được một hình có dạng mặt trụ, nhưng nếu dán hai mép $AB$ và $CD$ trùng nhau mà điểm $A$ trùng điểm $C$, điểm $B$ trùng điểm $D$ thì ta sẽ được một hình có dạng gọi là mặt Mobius. Đối với mỗi mô hình có dạng mặt cầu, mặt trụ (hay nhiều mặt khác), ta có thể hình dung rõ rằng mỗi chúng có hai phía: trong và ngoài. Nhưng mô hình có dạng mặt Mobius không phân thành hai phía trong, ngoài như vậy.
Giả sử mảnh giấy hình chữ nhật nói trên có một mặt màu xanh và một mặt màu đỏ.�Mặt trụ được tạo từ mảnh giấy đó có hai phía ứng với hai màu. Giả sử một con kiến đang bám ở phía này của mặt trụ, nếu không được phép leo qua mép mặt trụ, thì nó không thể bò sang phía còn lại của mặt trụ. Trong khi đó, đối với mặt Mobius tạo từ mảnh giấy đó, con kiến có thể
---
*88*

bò từ một vị trí ở phần giấy được tô màu đỏ sang bất kì vị trí nào ở phần giấy được tô màu xanh mà không cần leo qua mép của mặt Mobius.
Trong không gian toạ độ Oxyz, tập những điểm có toạ độ $(x; y; z)$ được xác định bởi
$$
\begin{cases} x = \left(1 + \frac{v}{2} \cdot \cos\left(\frac{u}{2}\right)\right) \cdot \cos(u) \\ y = \left(1 + \frac{v}{2} \cdot \cos\left(\frac{u}{2}\right)\right) \cdot \sin(u) \\ z = \frac{v}{2} \cdot \sin\left(\frac{u}{2}\right) \end{cases}
$$

(với $u, v$ là các tham số thay đổi, thoả mãn $0 \le u < 2\pi$ và $-1 \le v \le 1$), là một mặt Mobius.
Ta có thể sử dụng phần mềm GeoGebra để vẽ mặt Mobius trên theo các bước sau:
- Bước 1. Mở phần mềm GeoGebra, vào mục Phối cảnh\Vẽ đồ hoa 3D, chọn int tri hệ trục toạ độ, Show Plane.
- Bước 2. Trong ô Nhập lệnh, nhập phương trình của mặt Mobius như sau:
Trên màn hình int tri hình vẽ:
- Bước 3. Để đổi màu cho hình vẽ, chọn mặt cần đổi màu trong ô Nhập lệnh, nháy chuột phải và chọn thiết lập. Trong mục thiết lập, chọn mục Màu sắc:
---
*89*

BÀI TẬP ÔN TẬP CUỐI NĂM
## A – TRẮC NGHIỆM

- 1. Khoảng nghịch biến của hàm số $y = x^3 - 6x^2 + 9x + 1$ là
- A. $(-\infty; 1)$.
- B. $(3; +\infty)$.
- C. $(1; 3)$.
- D. $(-\infty; +\infty)$.
- 2. Giá trị lớn nhất $M$ của hàm số $y = \frac{x^2 + 3}{x - 1}$ trên đoạn $[2; 4]$ là
- A. $M = 6$.
- B. $M = 7$.
- C. $M = \frac{19}{3}$.
- D. $M = \frac{20}{3}$.
- 3. Tổng số các đường tiệm cận của đồ thị hàm số $y = \frac{\sqrt{x^2 - 1}}{x}$ là
- A. 0.
- B. 1.
- C. 2.
- D. 3.
- 4. Đường cong trong hình bên là đồ thị của một trong bốn hàm số dưới đây. Hàm số đó là hàm số nào?
- A. $y = -x^3 + 3x^2 + 1$.
- B. $y = x^3 - 3x^2 + 3$.
- C. $y = -x^2 + 2x + 1$.
- D. $y = \frac{x+1}{x-1}$.
- 5. Cho hàm số $f(x) = x^2 + 3$. Khẳng định nào dưới đây là đúng?
- A. $\int f(x) dx = 2x + C$.
- B. $\int f(x) dx = x^2 + 3x + C$.
- C. $\int f(x) dx = x^3 + 3x + C$.
- D. $\int f(x) dx = \frac{x^3}{3} + 3x + C$.
- 6. Cho hàm số $f(x)$ thoả mãn $f(0) = 1$ và $f'(x) = 2\sin x + 1$. Khi đó $\int_{0}^{\frac{\pi}{2}} f(x) dx$ bằng
- A. $\frac{\pi^2 + 12\pi - 16}{8}$.
- B. $\frac{\pi^2 - 4\pi + 16}{8}$.
- C. $\frac{\pi^2 + 6\pi - 8}{4}$.
- D. $\frac{\pi^2 - 2\pi + 8}{4}$.
- 7. Cho hàm số $f(x)$ liên tục trên $\mathbb{R}$. Gọi $S$ là diện tích hình phẳng giới hạn bởi các đường $y = f(x)$, $y = 0$, $x = -1$ và $x = 4$ như hình bên.
---
*90*

Khẳng định nào dưới đây là đúng?
$$
A. S = \int_{-1}^{1} f(x) dx + \int_{1}^{4} f(x) dx.
$$

$$
B. S = \int_{-1}^{1} f(x) dx - \int_{1}^{4} f(x) dx.
$$

$$
C. S = -\int_{-1}^{1} f(x) dx + \int_{1}^{4} f(x) dx.
$$

$$
D. S = -\int_{-1}^{1} f(x) dx - \int_{1}^{4} f(x) dx.
$$

- 8. Gọi (H) là hình phẳng giới hạn bởi các đường $y = 2\sqrt{x}$, $y = 0$, $x = 0$ và $x = 4$. Thể tích V của khối tròn xoay sinh ra khi quay hình phẳng (H) quanh trục Ox là
- A. $V = 32$.
- B. $V = 32\pi$.
- C. $V = \frac{32}{3}$.
- D. $V = \frac{32\pi}{3}$.
- 9. Cho tức diện ABCD, gọi G là trọng tâm của tam giác BCD và M là trung điểm của đoạn thẳng AG. Khi đó $\overline{MA} + \overline{MB} + \overline{MC} + \overline{MD}$ bằng
- A. $\overline{MG}$.
- B. $2\overline{MG}$.
- C. $3\overline{MG}$.
- D. $4\overline{MG}$.
- 10. Cho hình hợp ABCD. A'B'C'D' có tâm O và gọi G là trọng tâm của tam giác BDA'. Tỉ số $\frac{AG}{AO}$ bằng
- A. $\frac{1}{3}$.
- B. $\frac{1}{2}$.
- C. $\frac{2}{3}$.
- D. $\frac{3}{4}$.
- 11. Trong không gian Oxyz, cho đường thẳng $d$: $\begin{cases} x = 2 - t \\ y = 3 \\ z = -1 + 2t \end{cases}$ và mặt phẳng (P): $2x - y - 2z + 1 = 0$. Côsin của góc giữa đường thẳng $d$ và mặt phẳng (P) là
- A. $\frac{2\sqrt{5}}{5}$.
- B. $\frac{\sqrt{5}}{5}$.
- C. $\frac{2\sqrt{3}}{5}$.
- D. $\frac{\sqrt{3}}{5}$.
- 12. Trong không gian Oxyz, cho điểm M(2; -1; 3). Gọi A, B, C lần lượt là hình chiếu vuông góc của M trên trục Ox, Oy, Oz. Phương trình mặt phẳng (ABC) là
- A. $3x - 6y + 2z + 6 = 0$.
- B. $3x - 6y + 2z + 6 = 0$.
- C. $3x - 2y + 2z - 1 = 0$.
- D. $3x - 6y + 2z - 1 = 0$.
- 13. Thống kê thời gian trong tuần dành cho đọc sách của một số nhân viên trong một công ty được cho trong bảng sau:
<table><tr><td>Thời gian (giờ)</td><td>[0; 2)</td><td>[2; 4)</td><td>[4; 6)</td><td>[6; 8)</td><td>[8; 10)</td></tr><tr><td>Số nhân viên</td><td>3</td><td>8</td><td>15</td><td>7</td><td>2</td></tr></table>
- a) Khoảng biến thiên của mẫu số liệu ghép nhóm này là
- A. 13.
- B. 10.
- C. 8.
- D. 6.
- b) Độ lệch chuẩn của mẫu số liệu ghép nhóm này là (làm tròn kết quả đến hàng phần trăm)
- A. 1,99.
- B. 2,02.
- C. 3,97.
- D. 4,09.
---
*91*

- 14. Trong một nhóm 25 người, có 15 người thích uống trà, 17 người thích uống cà phê, 9 người thích uống cả cà phê và trà. Chọn ngẫu nhiên một người trong nhóm. Biết rằng người đó thích uống cà phê. Xác suất để người đó thích uống trà là
- A. $\frac{9}{17}$.
- B. $\frac{8}{17}$.
- C. $\frac{9}{19}$.
- D. $\frac{10}{19}$.
- 15. Trong số 40 học sinh lớp 12A, có 22 em đăng kí thi ngành Kinh tế, 25 em đăng kí thi ngành Luật, 3 em không đăng kí thi cả hai ngành này. Chọn ngẫu nhiên một học sinh, biết rằng em đó đăng kí thi ngành luật. Xác suất để em đó đăng kí thi ngành kinh tế là
- A. $\frac{3}{5}$.
- B. $\frac{2}{5}$.
- C. $\frac{3}{7}$.
- D. $\frac{4}{7}$.
## B - TỰ LUẬN

- 16. Khảo sát sự biến thiên và vẽ đồ thị của các hàm số sau:
a) $y = x^3 - 3x^2$;

b) $y = \frac{2x + 1}{x + 2}$;

c) $y = \frac{2x^2 + x - 2}{x - 1}$.

- 17. Tìm giá trị lớn nhất và giá trị nhỏ nhất của các hàm số sau:
a) $y = \frac{x + 1}{\sqrt{x^2 + 1}}$ trên đoạn $[-1; 2]$;

b) $y = x + \sqrt{1 - x^2}$.

- 18. Khi đạp phanh thì một ô tô chuyển động chậm dần đều với gia tốc $10 \text{ m/s}^2$.
- a) Nếu khi bắt đâu đạp phanh ô tô đang chạy với vận tốc $54 \text{ km/h}$ thì sau bao lâu kể từ khi đạp phanh, ô tô sẽ anh hàn?
- b) Nếu ô tô anh hàn trong vòng $20 \text{ m}$ sau khi đạp phanh thì vận tốc lớn nhất của ô tô ngay trước lúc đạp phanh (tính bằng km/h) có thể là bao nhiêu?
- 19. Tìm hàm số $f(x)$ biết rằng $f'(x) = x - \frac{1}{x^2} + 2$ và $f(1) = 2$.
- 20. Tính các tích phân sau:
a) $I = \int_{0}^{2} |x^2 - x| dx$;

b) $I = \int_{0}^{1} (2x - 1)^3 dx$;

c) $I = \int_{0}^{\frac{\pi}{4}} \left( 3 \sin x - \frac{2}{\cos^2 x} \right) dx$;

d) $I = \int_{1}^{2} \left( 2e^x - \frac{1}{x} \right) dx$.

- 21. Tính diện tích hình phẳng giới hạn bởi các đường
$y = x^2 - 1, y = x + 5, x = -2, x = 3$.

- 22. Gọi $(H)$ là hình phẳng giới hạn bởi các đường $y = -x^2 + 2x, y = 0, x = 0$ và $x = 2$. Tính thể tích của khối tròn xoay thu được khi quay hình phẳng $(H)$ xung quanh trục $Ox$.
- 23. Cho tử diện $ABCD$, chứng minh rằng:
a) $\overline{AB} \cdot \overline{CD} + \overline{AC} \cdot \overline{DB} + \overline{AD} \cdot \overline{BC} = 0$;

b) Nếu $AB \perp CD$ và $AC \perp BD$ thì $AD \perp BC$.

---
*92*

- 24. Cho hình lập phương $ABCD.A'B'C'D'$ có cạnh bằng $a$. Gọi $G$ là trọng tâm của tam giác $BC'D'$.
- a) Chứng minh rằng $\overline{AG} = \frac{2}{3}(\overline{AB} + \overline{AD} + \overline{AA'})$.
- b) Tính theo $a$ độ dài đoạn thẳng $AG$.
- 25. Trong không gian $Oxyz$, cho điểm $I(-1; 2; 1)$ và mặt phẳng ($P$): $2x - 2y - z - 5 = 0$. Viết phương trình đường thẳng $d$ đi qua $I$ và vuông góc với mặt phẳng ($P$).
- 26. Trong không gian $Oxyz$, cho điểm $A(-1; 1; 2)$ và đường thẳng $d$: $$ \begin{cases} x = 2 + t \\ y = 3 - 2t \\ z = -1 + 2t. \end{cases} $$
- a) Viết phương trình đường thẳng $d'$ đi qua $A$ và song song với đường thẳng $d$.
- b) Viết phương trình mặt phẳng ($P$) chứa điểm $A$ và đường thẳng $d$.
- 27. Trong không gian $Oxyz$, cho hai điểm $A(1; -2; 3)$, $B(3; 0; -1)$.
- a) Viết phương trình mặt phẳng ($OAB$).
- b) Tìm toạ độ trung điểm $I$ của đoạn thẳng $AB$.
- c) Tìm điểm $M$ thuộc mặt phẳng ($Oxy$) sao cho $|\overline{MA} + \overline{MB}|$ nhỏ nhất.
- 28. Trong không gian $Oxyz$, có một nguồn sáng phát ra từ điểm $S(2; 3; 5)$ và một đoạn dây thẳng nối từ điểm $A(1; 2; 1)$ đến điểm $B(3; 1; 2)$. Dưới nguồn sáng, đoạn dây trên có bóng trên mặt phẳng ($xOy$) là một đoạn thẳng. Tính độ dài đoạn thẳng đó.
- 29. Thu nhập của người lao động trong một công ty được cho trong bảng sau:
<table><tr><td>Mức thu nhập (triệu đồng)</td><td>[8; 10)</td><td>[10; 12)</td><td>[12; 14)</td><td>[14; 16)</td><td>[16; 18)</td></tr><tr><td>Số người</td><td>2</td><td>60</td><td>90</td><td>50</td><td>1</td></tr></table>
Tính khoảng tử phân vị cho mẫu số liệu này.
- 30. Có hai chuồng nuôi gà. Chuồng I có 8 con gà trống và 13 con gà mái. Chuồng II có 10 con gà trống và 6 con gà mái. An bắt ngẫu nhiên một con gà từ chuồng II thả vào chuồng I. Sau đó, Bình bắt ngẫu nhiên một con gà từ chuồng I.
Giả sử Bình bắt được con gà mái. Tính xác suất để Bình bắt được con gà mái của chuồng I.
- 31. Trong một tuần, Sơn chọn ngẫu nhiên ba ngày chạy bộ buổi sáng. Nếu chạy bộ thì xác suất Sơn ăn thêm một quả trứng vào bữa sáng hôm đó là 0,7. Nếu không chạy bộ thì xác suất Sơn ăn thêm một quả trứng vào bữa sáng hôm đó là 0,25. Chọn ngẫu nhiên một ngày trong tuần của Sơn. Tính xác suất để hôm đó Sơn chạy bộ nếu biết rằng bữa sáng hôm đó Sơn có ăn thêm một quả trứng.
---
*93*

## BẢNG TRA CỨU TỪ NGỮ

- B Bán kính (của mặt cầu) 54
- Bảng nguyên hàm 10
- Bảng dữ liệu thống kê 2 × 2 66
- Biểu thức dưới dấu tích phân 14
- C Cập vecto chỉ phương (của mặt phẳng) 31
- Cận dưới (của tích phân) 14
- Cận trên (của tích phân) 14
- Công thức Bayes 75
- Công thức nhân xác suất 68
- Công thức xác suất toàn phần 72
- D Dấu tích phân 14
- Diện tích của hình phẳng 19
- G Góc giữa đường thẳng và mặt phẳng 51
- Góc giữa hai đường thẳng 50
- Góc giữa hai mặt phẳng 51
- H Hàm số dưới dấu tích phân 14
- Hình thang cong 12
- K Khoảng cách từ một điểm đến một mặt phẳng 38
- Khối tròn xoay 24
- M ặt cầu 54
- N Nguyên hàm 5
- P Phương pháp hình thang 83
- Phương trình chính tắc của đường thẳng 43
- Phương trình tham số của đường thẳng 42
- Phương trình của mặt cầu 54
- Phương trình tổng quát của mặt phẳng 33
- T Tâm (của mặt cầu) 54
- Thể tích của vật thể 22
- Thể tích khối tròn xoay 24
- Tích có hướng của hai vecto 30
- Tích phân 14
- Tính gần đúng tích phân 82
- V Vecto chỉ phương của đường thẳng 41
- Vecto pháp tuyến của mặt phẳng 30
- Vị trí tương đối giữa hai đường thẳng 46
- X Xác suất có điều kiện 64
---
*94*

## BẢNG GIẢI THÍCH THUẬT NGỮ

<table><thead><tr><td>THUẬT NGỮ</td><td>GIẢI THÍCH</td></tr></thead><tbody><tr><td>Bảng nguyên hàm cơ bản</td><td>Bảng nguyên hàm của một số hàm số sơ cấp cơ bản thường gặp</td></tr><tr><td>Cặp vecto chỉ phương của mặt phẳng</td><td>Hai vecto khác vecto-không, không cùng phương với nhau và có giá song song hoặc nằm trên mặt phẳng</td></tr><tr><td>Cận tích phân</td><td>Trong tích phân $\int_{a}^{b} f(x)dx$, $a$ gọi là cận dưới, $b$ gọi là cận trên của tích phân</td></tr><tr><td>Công thức Bayes</td><td>Công thức cho phép tính lại xác suất xảy ra của biến cố $A$ khi biết một sự kiện liên quan $B$ đã xảy ra</td></tr><tr><td>Hàm số dưới dấu tích phân</td><td>Trong tích phân $\int_{a}^{b} f(x)dx$, $f(x)$ gọi là hàm số dưới dấu tích phân</td></tr><tr><td>Hình thang cong</td><td>Hình phẳng giới hạn bởi đồ thị $y = f(x)$, trục hoành và hai đường thẳng $x = a, x = b$ ($a < b$), trong đó $f(x)$ là hàm số liên tục trên đoạn $[a; b]$</td></tr><tr><td>Nguyên hàm</td><td>Nguyên hàm của một hàm số trên một khoảng là hàm số có đạo hàm bằng hàm số đã cho trên khoảng đó</td></tr><tr><td>Phương trình chính tắc của đường thẳng</td><td>Phương trình chính tắc của đường thẳng đi qua điểm $M(x_0; y_0; z_0)$ và có vecto chỉ phương $\vec{u} = (a; b; c)$ với $a, b, c$ đều khác 0 là $\frac{x - x_0}{a} = \frac{y - y_0}{b} = \frac{z - z_0}{c}$</td></tr><tr><td>Phương trình mặt cầu</td><td>Phương trình mặt cầu tâm $l(a; b; c)$ bán kính $R$ là $(x - a)^2 + (y - b)^2 + (z - c)^2 = R^2$</td></tr><tr><td>Phương trình tham số của đường thẳng</td><td>Phương trình tham số của đường thẳng đi qua điểm $M(x_0; y_0; z_0)$ và có vecto chỉ phương $\vec{u} = (a; b; c)$ là $\begin{cases} x = x_0 + at \\ y = y_0 + bt \\ z = z_0 + ct \end{cases}$ ($t \in \mathbb{R}$)</td></tr><tr><td>Phương trình tổng quát của mặt phẳng</td><td>Phương trình có dạng $Ax + By + Cz + D = 0$, trong đó $A, B, C$ không đồng thời bằng 0</td></tr><tr><td>Tích phân</td><td>Tích phân từ $a$ đến $b$ của hàm số liên tục $f(x)$, kí hiệu bởi $\int_{a}^{b} f(x)dx$, là hiệu số $F(b) - F(a)$, trong đó $F(x)$ là một nguyên hàm của $f(x)$ trên đoạn $[a; b]$</td></tr><tr><td>Vecto chỉ phương của đường thẳng</td><td>Vecto khác vecto-không và có giá song song hoặc trùng với đường thẳng</td></tr><tr><td>Vecto pháp tuyến của mặt phẳng</td><td>Vecto khác vecto-không và có giá vuông góc với mặt phẳng</td></tr><tr><td>Xác suất có điều kiện</td><td>Xác suất của một biến cố $A$ nào đó, biết rằng một biến cố $B$ khác xảy ra</td></tr></tbody></table>
---
*95*

Nhà xuất bản Giáo dục Việt Nam xin trân trọng cảmony các tác giả có tác phẩm, tư liệu được sử dụng, trích dẫn trong cuốn sách này.
## Chịu trách nhiệm xuất bản:

Tổng Giám đốc HOÀNG LÊ BÁCH
## Chịu trách nhiệm nội dung:

Tổng biên tập PHẠM VĨNH THÁI
Biên tập nội dung: LƯU THẾ SƠN – VỮ THỊ VÂN
Biên tập mĩ thuật: NGUYỄN BÍCH LA
Thiết kế sách: NGUYỄN ĐÌNH HƯƠNG
Trình bày bìa: NGUYỄN BÍCH LA
Minh hoạ: BÙI VIỆT DUY
Sửa bản in: NGUYỄN DUY LONG – PHẠM THỊ TÌNH
Chế bản: CÔNG TY CỔ PHẦN MĨ THUẬT VÀ TRUYỀN THÔNG
Bản quyền © (2024) thuộc Nhà xuất bản Giáo dục Việt Nam.
Xuất bản phẩm đã đăng kí quyền tác giả. Tất cả các phần của nội dung cuốn sách này đều không được sao chép, lưu trữ, chuyển thể dưới bất kí hình thức nào khi chưa có sự cho phép bằng văn bản của Nhà xuất bản Giáo dục Việt Nam.
## TOÁN 12 - TẬP HAI

Mã số: ...
In ... bản, (QĐ ...) khô 19 x 26,5 cm.
Đơn vị in: ...
Địa chỉ: ...
Số ĐKXB: .../CXBIPH/.../GD
Số QĐXB: .../QĐ - GD - HN ngày ... tháng ... năm ....
In xong và nộp lưu chiếu_Qúy ... năm 20...
Mã số ISBN: Tập một: ...
Tập hai: ...
HUÂN CHƯƠNG HỐ CHÍ MINH
## BỘ SÁCH GIÁO KHOA LỚP 12 – KẾT NỐI TRI THỨC VỚI CUỘC SỐNG

- 1. Ngữ văn 12, tập một
- 2. Ngữ văn 12, tập hai
- 3. Chuyên đề học tập Ngữ văn 12
- 4. Toán 12, tập một
- 5. Toán 12, tập hai
- 6. Chuyên đề học tập Toán 12
- 7. Lịch sử 12
- 8. Chuyên đề học tập Lịch sử 12
- 9. Địa lí 12
- 10. Chuyên đề học tập Địa lí 12
- 11. Giáo dục Kinh tế và Pháp luật 12
- 12. Chuyên đề học tập Giáo dục Kinh tế và Pháp luật 12
- 13. Vật lí 12
- 14. Chuyên đề học tập Vật lí 12
- 15. Hoá học 12
- 16. Chuyên đề học tập Hoá học 12
- 17. Sinh học 12
- 18. Chuyên đề học tập Sinh học 12
- 19. Công nghệ 12 – Công nghệ Điện – Điện tử
- 20. Chuyên đề học tập Công nghệ 12 – Công nghệ Điện – Điện tử
- 21. Công nghệ 12 – Lâm nghiệp – Thuỷ sản
- 22. Chuyên đề học tập Công nghệ 12 – Lâm nghiệp – Thuỷ sản
- 23. Tin học 12 – Định hướng Tin học ứng dụng
- 24. Chuyên đề học tập Tin học 12 – Định hướng Tin học ứng dụng
- 25. Tin học 12 – Định hướng Khoa học máy tính
- 26. Chuyên đề học tập Tin học 12 – Định hướng Khoa học máy tính
- 27. Mĩ thuật 12 – thiết kế mĩ thuật đa phương tiện
- 28. Mĩ thuật 12 – thiết kế đồ hoạ
- 29. Mĩ thuật 12 – thiết kế thời trang
- 30. Mĩ thuật 12 – thiết kế mĩ thuật sân khấu, điện ảnh
- 31. Mĩ thuật 12 – Lí luận và lịch sử mĩ thuật
- 32. Mĩ thuật 12 – Điều black
- 33. Mĩ thuật 12 – Kiến trúc
- 34. Mĩ thuật 12 – Hội hoạ
- 35. Mĩ thuật 12 – Đồ hoạ (tranh in)
- 36. Mĩ thuật 12 – thiết kế công nghiệp
- 37. Chuyên đề học tập Mĩ thuật 12
- 38. Âm 12
- 39. Chuyên đề học tập Âm 12
- 40. Hoạt động trải nghiệm, hướng nghiệp 12
- 41. Giáo dục thể chất 12 – Bóng chuyền
- 42. Giáo dục thể chất 12 – Bóng đá
- 43. Giáo dục thể chất 12 – Cấu lông
- 44. Giáo dục thể chất 12 – Bóng rổ
- 45. Giáo dục quốc phòng và an ninh 12
- 46. Tiếng Anh 12 – Global Success – Sách học sinh
## Các đơn vị đâu mối phát hành

- **Miền Bắc:** CTCP Đầu tư và Phát triển Giáo dục Hà Nội CTCP Sách và thiết bị Giáo dục Miền Bắc
- **Miền Trung:** CTCP Đầu tư và Phát triển Giáo dục Đà Nẵng CTCP Sách và thiết bị Giáo dục Miền Trung
- **Miền Nam:** CTCP Đầu tư và Phát triển Giáo dục Phương Nam CTCP Sách và thiết bị Giáo dục Miền Nam CTCP Sách và thiết bị Giáo dục Cửu Long
- **Sách điện tử:** http://hanhtrangso.nxbgd.vn
+
