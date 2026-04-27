# Bai 01 Biến ngẫu nhiên rời rạc và các số đặc trưng

================================================================================

## LỜI NÓI ĐẦU

Các em học sinh yêu quý!
Tập sách nhỏ này gồm ba chuyên đề: “Biến ngẫu nhiên rời rạc. Các số đặc trưng của biến ngẫu nhiên rời rạc”; “Ứng dụng toán học để giải quyết một số bài toán tối ưu” và “Ứng dụng toán học trong một số vấn đề liên quan đến tài chính”.
Biến ngẫu nhiên là một chủ đề lớn trong Xác suất, tương tự như chủ đề Hàm số trongtích. Chuyên đề thứ nhất giới thiệu một loại biến ngẫu nhiên đơn giản là biến ngẫu nhiên rời rạc và một trường hợp riêng tiêu biểu của nó là biến ngẫu nhiên có phân bố nhi thức. Các em cũng sẽ được thấy một số áp dụng lí thú của biến ngẫu nhiên rời rạc vào thực tiễn như tìm phương án cho năng suất cao, tìm phương án để rủi ro ít nhất.
Chuyên đề “Ứng dụng toán học để giải quyết một số bài toán tối ưu” trình bày hai phương pháp cơ bản để giải một số bài toán tối ưu thường gặp trong thực tiễn và trong kinh tế, đó là phương pháp hình học giải bài toán quy hoạch tuyến tính và phương pháp đạo hàm.
Các kiến thức về tài chính là học vấn thiết yếu của mọi công dân thế kỉ XXI. Chuyên đề “Ứng dụng toán học trong một số vấn đề liên quan đến tài chính” sẽ giúp các em làm quen với việc quản lí tài chính cá nhân, đó là biết cách tính lãi suất của các khoản vay, gửi tiết kiệm hay đâu tư, biết thiết lập kế hoạch tài chính cá nhân cho các nhu cầu dài hạn.
Ba chuyên đề ngắn gọn, nhưng sẽ giúp chúng ta rất nhiều khi tìm kiếm vẻ đẹp của Toán học và những ứng dụng phongpurple của nó trong thực tiễn.
Chúc các em học tốt!
CÁC TÁC GIẢ
---
*3*

## # MỤC LỤC

## CHUYÊN ĐỀ 1 BIẾN NGẪU NHIÊN RỜI RẠC. CÁC SỐ ĐẠC TRƯNG CỦA BIẾN NGẪU NHIÊN RỜI RẠC

Bài 1. Biến ngẫu nhiên rời rạc và các số đặc trưng 5
Bài 2. Biến ngẫu nhiên có phân bố nhị thức và áp dụng 15
Bài tập cuối chuyên đề 1 22
## CHUYÊN ĐỀ 2 ỨNG DỤNG TOÁN HỌC ĐỀ GIẢI QUYẾT MỘT SỐ BÀI TOÁN TỐI ƯU

Bài 3. Vận dụng hệ bất phương trình bậc nhất hai ẩn để giải quyết một số bài toán quy hoạch tuyến tính 23
Bài 4. Vận dụng đạo hàm để giải quyết một số bài toán tối ưu 34
Bài tập cuối chuyên đề 2 44
## CHUYÊN ĐỀ 3 ỨNG DỤNG TOÁN HỌC TRONG MỘT SỐ VẤN ĐỀ LIÊN QUAN ĐẾN TÀI CHÍNH

Bài 5. Tiền tệ. Lãi suất 46
Bài 6. Tín dụng. Vay nợ 54
Bài 7. Đầu tư tài chính. Lập kế hoạch tài chính cá nhân 60
Bài tập cuối chuyên đề 3 69
Bảng tra cứu từ ngữ 70
Bảng giải thích thuật ngữ 71
---
*4*

## CHUYÊN ĐỀ 1 # BIẾN NGÃU NHIÊN RỜI RẠC. CÁC SỐ ĐẠC TRƯNG CỦA BIẾN NGÃU NHIÊN RỜI RẠC

Chuyên đề này giới thiệu biến ngẫu nhiên rời rạc, công thức Bernoulli (mang tên nhà toán học người Thụy Sĩ Jacob Bernoulli) và biến ngẫu nhiên có phân bố nhi thức (gắn với công thức Bernoulli). Chuyên đề cũng nêu ứng dụng của các kiến thức trên vào một số bài toán có nội dung thực tiễn.
> *Jacob Bernoulli (1655 – 1705) (Ảnh: wikipedia)*

> *Biến ngẫu nhiên có phân bố nhi thức với tham số p và n*

## accom 1 BIẾN NGÃU NHIÊN RỜI RẠC VÀ CÁC SỐ ĐẠC TRƯNG

### THUẬT NGỮ

- Biến ngẫu nhiên rời rạc
- Bảng phân bố xác suất của biến ngẫu nhiên rời rạc
- Kì vọng, phương sai và độ lệch chuẩn của biến ngẫu nhiên rời rạc
### KIỂN THỨC, KĨ NĂNG

- NHận biết khái niệm biến ngẫu nhiên rời rạc.
- Biết lập bảng phân bố xác suất của biến ngẫu nhiên rời rạc.
- Biết tính kì vọng, phương sai và độ lệch chuẩn của biến ngẫu nhiên rời rạc và giải thích ý nghĩa của chúng.
Trong một trò chơi, các câu hỏi gồm hai loại I và II:
- Với câu hỏi loại I: Trả lời đúng được 20 điểm. Trả lời sai không được điểm (0 điểm).
- Với câu hỏi loại II: Trả lời đúng được 80 điểm. Trả lời sai không được điểm (0 điểm).
---
*5*

Ở vòng 1, người chơi được chọn một trong hai loại câu hỏi. Sau khi chọn xong loại câu hỏi, người chơi bốc thăm ngẫu nhiên một câu hỏi trong loại đó. Nếu trả lời sai thì phải cuộc chơi. Nếu trả lời đúng, thí sinh sẽ bước vào vòng 2, bốc ngẫu nhiên một câu hỏi trong loại còn lại. Người chơi trả lời đúng hay sai, cuộc chơi cũng kết thúc tại đây. Giả thiết rằng việc trả lời đúng câu hỏi vòng 1 sẽ không ảnh hưởng đến xác suất trả lời đúng hay sai câu hỏi ở vòng 2.
Bạn Minh tham gia cuộc chơi. Giả sử xác suất để Minh trả lời đúng câu hỏi loại I là 0,8; xác suất để Minh trả lời đúng câu hỏi loại II là 0,6.
Hỏi ở vòng 1 Minh nên chọn câu hỏi loại I hay câu hỏi loại II?
## # 1. BIỂN NGẪU NHIÊN RỜ RẠC VÀ BẢNG PHÂN BỔ XÁC SUẤT CỦA NÓ

## HĐ1. Hình thành khái niệm biến ngẫu nhiên rời rạc

Gieo một xúc xắc cân đối, đồng chất liên tiếp 6 lần. Gọi $X$ là số lần xúc xắc xuất hiện mặt 6 chấm trong 6 lần gieo liên tiếp đó.
- a) Các giá trị có thể của $X$ là gì?
- b) Trước khi thực hiện việc gieo xúc xắc đó, ta có khẳng định trước được $X$ sẽ nhận giá trị nào không?
Đại lượng $X$ được gọi là một biến ngẫu nhiên rạc nếu nó nhận một số hữu hạn các giá trị có thể. Các giá trị đó là các số và không dự đoán được trước khi phép thử được thực hiện.
## Ví dụ 1. Tung một đồng xu cân đối, đồng chất liên tiếp 3 lần. Gọi $X$ là số lần đồng xu xuất hiện mặt ngửa.

- a) $X$ có là một biến ngẫu nhiên rạc hay không?
- b) Liệt kê các giá trị có thể của $X$ và tính các xác suất để $X$ nhận các giá trị đó.
###

- a) Vì $X$ chỉ nhận một số hữu hạn giá trị là 0, 1, 2, 3 và không dự đoán trước được khi tung đồng xu nên $X$ là một biến ngẫu nhiên rạc.
- b) Các giá trị có thể của biến ngẫu nhiên rạc $X$ là một số thuộc tập $A = \{0; 1; 2; 3\}$.
Ta phải tính các xác suất $P(X = 0)$; $P(X = 1)$; $P(X = 2)$; $P(X = 3)$, trong đó:
$P(X = 0)$ là xác suất để không có lần xuất hiện mặt ngửa;
$P(X = 1)$ là xác suất để có đúng 1 lần xuất hiện mặt ngửa;
$P(X = 2)$ là xác suất để có đúng 2 lần xuất hiện mặt ngửa;
$P(X = 3)$ là xác suất để cả ba lần đều xuất hiện mặt ngửa.
Không gian mẫu $\Omega = \{\text{SSN}; \text{SNN}; \text{NSN}; \text{NNN}; \text{SSS}; \text{SNS}; \text{NSS}; \text{NNS}\}$, $n(\Omega) = 8$.
Biến cố $\{X = 0\}$ là biến cố: “Không có lần nào xuất hiện mặt ngửa”.
$\{X = 0\}$ là tập $\{\text{SSS}\}$ có 1 phần tử. Vì vậy $P(X = 0) = \frac{1}{8}$.
---
*6*

Biến cố {X = 1} là biến cố: “Có đúng 1 lần xuất hiện mặt ngửa”.
{X = 1} là tập {SSN; SNS; NSS} có 3 phần tử. Vì vậy $P(X = 1) = \frac{3}{8}$.
Biến cố {X = 2} là biến cố: “Có đúng 2 lần xuất hiện mặt ngửa”.
{X = 2} là tập {SNN; NSN; NNS} có 3 phần tử. Vì vậy $P(X = 2) = \frac{3}{8}$.
Biến cố {X = 3} là biến cố: “Cả ba lần xuất hiện mặt ngửa”.
{X = 3} là tập {NNN} có 1 phần tử. Vì vậy $P(X = 3) = \frac{1}{8}$.
Giả sử X là một biến ngẫu nhiên rời rạc nhận các giá trị $x_1, x_2, \dots, x_{n-1}, x_n$ với các xác suất tương ứng là $p_1, p_2, \dots, p_{n-1}, p_n$, tức là $P(X = x_i) = p_i$ ($i = 1, 2, \dots, n$).
Bảng sau đây được gọi là bảng phân bố xác suất của biến ngẫu nhiên rời rạc X:
<table><tr><td>X</td><td>x<sub>1</sub></td><td>x<sub>2</sub></td><td>...</td><td>x<sub>n-1</sub></td><td>x<sub>n</sub></td></tr><tr><td>P</td><td>p<sub>1</sub></td><td>p<sub>2</sub></td><td>...</td><td>p<sub>n-1</sub></td><td>p<sub>n</sub></td></tr></table>
## HĐ2. Củng cố khái niệm bảng phân bố xác suất của biến ngẫu nhiên rời rạc

Hãy nêu số thích hợp với dấu “?” để hoàn thành bảng phân bố xác suất của biến ngẫu nhiên rời rạc X trong Ví dụ 1.
<table><tr><td>X</td><td>0</td><td>1</td><td>2</td><td>3</td></tr><tr><td>P</td><td>?</td><td>?</td><td>?</td><td>?</td></tr></table>
Trong bảng phân bố xác suất của biến ngẫu nhiên rời rạc X, ta có:
$$
p_1 + p_2 + \dots + p_{n-1} + p_n = 1.
$$

## Ví dụ 2. Cho biến ngẫu nhiên rời rạc X với bảng phân bố xác suất như sau:

<table><tr><td>X</td><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>P</td><td>a</td><td>a</td><td>3a</td><td>3a</td></tr></table>
Tìm a.
Giải
$$
\text{Ta có } a + a + 3a + 3a = 1. \text{ Suy ra } a = \frac{1}{8}.
$$

## Ví dụ 3. Giả sử số vụ vi phạm Luật Giao thông trên một đoạn đường vào tối thứ Bảy là một biến ngẫu nhiên rời rạc X với bảng phân bố xác suất như sau:

<table><tr><td>X</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>P</td><td>0,1</td><td>0,2</td><td>0,3</td><td>0,2</td><td>0,15</td><td>0,05</td></tr></table>
Tính xác suất để tối thứ Bảy:
- a) Xây ra nhiều nhất 1 vụ vi phạm Luật Giao thông;
- b) Xây ra ít nhất 3 vụ vi phạm Luật Giao thông;
- c) Xây ra ít nhất 2 vụ vi phạm Luật Giao thông.
---
*7*

## Giải

- a) Gọi A là biến cố: “Xsansa nhiều nhất 1 vụ vi phạm Luật Giao thông vào tối thứ Bsansa”. Khi đó, A là hợp của hai biến cố xung khắc: $\{X = 0\}$ và $\{X = 1\}$. Tức là $A = \{X = 0\} \cup \{X = 1\}$. Theo quy tắc cộng xác suất, ta có:
$$
P(A) = P(X = 0) + P(X = 1) = 0,1 + 0,2 = 0,3.
$$

- b) Gọi B là biến cố: “Xsansa ít nhất 3 vụ vi phạm Luật Giao thông vào tối thứ Bsansa”;
- C là biến cố: “Xsansa 4 hoặc 5 vụ vi phạm Luật Giao thông vào tối thứ Bsansa”.
Khi đó, B là hợp của hai biến cố xung khắc: biến cố $\{X = 3\}$ và biến cố C. Theo quy tắc cộng xác suất, ta có:
$$
P(B) = P(X = 3) + P(C).
$$

Biến cố C là hợp của hai biến cố xung khắc: $\{X = 4\}$ và $\{X = 5\}$. Theo quy tắc cộng xác suất, ta có:
$$
P(C) = P(X = 4) + P(X = 5).
$$

Do đó
$$
P(B) = P(X = 3) + P(C) = P(X = 3) + P(X = 4) + P(X = 5) = 0,2 + 0,15 + 0,05 = 0,4.
$$

- c) Gọi D là biến cố: “Xsansa ít nhất 2 vụ vi phạm Luật Giao thông vào tối thứ Bsansa”. Suy ra D là biến cố đối của biến cố A. Vậy $P(D) = 1 - P(A) = 1 - 0,3 = 0,7$.
» Ví dụ 4. Một túi 6 viên bi đỏ và 4 viên bi xanh. Các viên bi có cùng kích thước và khối lượng. Lấy ngẫu nhiên đồng thời 3 viên bi từ trong túi. Gọi X là số viên bi xanh trong 3 viên bi lấy ra. Lập bảng phân bố xác suất của X.
## Giải

Các giá trị có thể của X thuộc tập $\{0; 1; 2; 3\}$.
Tiếp theo, ta cần tính $P(X = 0)$, $P(X = 1)$, $P(X = 2)$, $P(X = 3)$.
Số kết quả có thể là $C_{10}^3 = 120$.
- Tính $P(X = 0)$: Biến cố $\{X = 0\}$ là: “Lấy được 3 viên bi đỏ”. Số kết quả thuận lợi cho biến cố $\{X = 0\}$ là $C_6^3 = 20$. Do đó $P(X = 0) = \frac{20}{120} = \frac{1}{6}$.
- Tính $P(X = 1)$: Biến cố $\{X = 1\}$ là: “Lấy được 1 viên bi xanh và 2 viên bi đỏ”. Có $C_4^1 = 4$ cách chọn 1 viên bi xanh trong 4 viên bi xanh và $C_6^2 = 15$ cách chọn 2 viên bi đỏ trong 6 viên bi đỏ. Theo quy tắc nhân ta có $4 \cdot 15 = 60$ cách chọn 1 viên bi xanh và 2 viên bi đỏ. Số kết quả thuận lợi cho biến cố $\{X = 1\}$ là 60. Do đó $P(X = 1) = \frac{60}{120} = \frac{1}{2}$.
- Tính $P(X = 2)$: Biến cố $\{X = 2\}$ là: “Lấy được 2 viên bi xanh và 1 viên bi đỏ”. Có $C_4^2 = 6$ cách chọn 2 viên bi xanh trong 4 viên bi xanh và $C_6^1 = 6$ cách chọn 1 viên bi đỏ trong 6 viên bi đỏ. Theo quy tắc nhân ta có $6 \cdot 6 = 36$ cách chọn 2 viên bi xanh và 1 viên bi đỏ. Số kết quả thuận lợi cho biến cố $\{X = 2\}$ là 36. Do đó $P(X = 2) = \frac{36}{120} = \frac{3}{10}$.
- Tính $P(X = 3)$: Biến cố $\{X = 3\}$ là: “Lấy được 3 viên bi xanh”. Số kết quả thuận lợi cho biến cố $\{X = 3\}$ là $C_4^3 = 4$. Do đó $P(X = 3) = \frac{4}{120} = \frac{1}{30}$.
---
*8*

Bảng phân bố xác suất của $X$ là:
<table><tr><td>X</td><td>0</td><td>1</td><td>2</td><td>3</td></tr><tr><td>P</td><td>1/6</td><td>1/2</td><td>3/10</td><td>1/30</td></tr></table>
- Luyên tập 1. Một tổ có 10 học sinh nam và 6 học sinh nữ. Giáo viên chọn ngẫu nhiên đồng thời 3 học sinh. Gọi $X$ là số học sinh nam trong 3 học sinh được chọn. Lập bảng phân bố xác suất của $X$.
- Vận dụng 1. Một trò chơi sử dụng một 20 quả cầu có kích thước và khối lượng như nhau được ghi số từ 1 đến 20. Người chơi lấy ngẫu nhiên đồng thời 3 quả cầu trong. Gọi $X$ là số lớn nhất ghi trên 3 quả cầu đã lấy ra.
- a) Lập bảng phân bố xác suất của $X$.
- b) Người chơi thẳng cuộc nếu trong 3 quả cầu lấy ra có ít nhất 1 quả cầu ghi số lớn hơn 18. Tính xác suất thẳng của người chơi.
## Hướng dẫn

- a) Tập các giá trị có thể của $X$ là $\{3; 4; \dots; 20\}$. Ta tính $P(X = k)$, với $k \in \{3; 4; \dots; 20\}$.
Số kết quả có thể là $C_{20}^3 = 1140$.
Biến cố $\{X = k\}$ là biến cố: “Trong 3 quả cầu lấy ra có một quả cầu đánh số $k$ và 2 quả cầu đánh số nhỏ hơn $k$”. Số kết quả thuận lợi là $C_{k-1}^2$.
$$
\text{Vậy } P(X = k) = \frac{C_{k-1}^2}{C_{20}^3} = \frac{(k-1)(k-2)}{2 \cdot 1140} = \frac{(k-1)(k-2)}{2280}.
$$

- b) Biến cố “Người chơi thẳng” là biến cố hợp của hai biến cố $\{X = 19\}$ và $\{X = 20\}$.
## 2. CÁC SỐ ĐẠC TRƯNG CỦA BIẾN NGẪU NHIÊN RỜI RẠC

## a) Kì vọng

- HĐ3. Hình thành khái niệm kì vọng
Giả sử số vụ vi phạm Luật Giao thông trên một đoạn đường AB trong 98 buổi tối thứ Bảy được thống kê như sau: 10 tối không có vụ nào; 20 tối có 1 vụ; 23 tối có 2 vụ; 25 tối có 3 vụ; 15 tối có 4 vụ; 5 tối có 7 vụ. Hỏi trung bình có bao nhiêu vụ vi phạm Luật Giao thông trên đoạn đường AB trong 98 buổi tối thứ Bảy đó?
Để có một ý niệm về độ lớn trung bình của biến ngẫu nhiên $X$ ta có khái niệm kì vọng của $X$.
Cho $X$ là một biến ngẫu nhiên rời rạc với bảng phân bố xác suất:
<table><tr><td>X</td><td>x<sub>1</sub></td><td>x<sub>2</sub></td><td>...</td><td>x<sub>n-1</sub></td><td>x<sub>n</sub></td></tr><tr><td>P</td><td>p<sub>1</sub></td><td>p<sub>2</sub></td><td>...</td><td>p<sub>n-1</sub></td><td>p<sub>n</sub></td></tr></table>
Kì vọng của $X$, kí hiệu là $E(X)$, là một số được tính theo công thức sau:
$$
E(X) = x_1p_1 + x_2p_2 + \dots + x_{n-1}p_{n-1} + x_n p_n.
$$

---
*9*

## NHẬN XÉT

- Kì vọng $E(X)$ là một số cho ta một ý niệm về độ lớn trung bình của $X$ nên kì vọng $E(X)$ còn được gọi là giá trị trung bình của $X$.
- $E(X)$ được tính thông qua bảng phân bố xác suất của $X$.
- $E(X)$ không nhất thiết thuộc tập các giá trị có thể của $X$.
» **Ví dụ 5.** Trong mỗi buổi ông An đi câu cá, ông có thể câu được 0; 1; 2; 3; 4 con cá với các xác suất tương ứng là 0,16; 0,17; 0,25; 0,28 và 0,13. Hỏi trung bình ông An câu được bao nhiêu cá trong một buổi đi câu?
### Giải

Gọi $X$ là số con cá ông An câu được trong một buổi câu.
Theo giả thiết $X$ là biến ngẫu nhiên rời rạc có bảng phân bố xác suất như sau:
<table><tr><td>X</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>P</td><td>0,16</td><td>0,18</td><td>0,25</td><td>0,28</td><td>0,13</td></tr></table>
Ta có:
$$
E(X) = 0 \cdot 0,16 + 1 \cdot 0,18 + 2 \cdot 0,25 + 3 \cdot 0,28 + 4 \cdot 0,13 = 2,04.
$$

Vậy trung bình ông An câu được 2,04 con cá trong một buổi đi câu.
» **Lpolation tập 2.** Giả sử số vụ vi phạm Luật Giao thông trên một đoạn đường vào tối thứ Bảy có thể là 0; 1; 2; 3; 4; 5 với các xác suất tương ứng là 0,1; 0,2; 0,25; 0,25; 0,15 và 0,05. Hỏi trung bình có bao nhiêu vụ vi phạm Luật Giao thông trên đoạn đường đó vào tối thứ Bảy?
» **Ví dụ 6.** Trở lại tình huống mở đầu. Giả sử ở vòng 1 bạn Minh bốc ngẫu nhiên một câu hỏi loại I. Hỏi trung bình Minh nhận được bao nhiêu điểm?
### Giải

Gọi $X$ là số điểm Minh nhận được. Số điểm trung bình mà Minh nhận được là $E(X)$.
Gọi $A$ là biến cố: “Minh trả lời đúng câu hỏi loại I”; $B$ là biến cố: “Minh trả lời đúng câu hỏi loại II”.
Ta có $P(A) = 0,8$; $P(B) = 0,6$.
- Vòng 1: Minh bốc ngẫu nhiên một câu hỏi loại I. Có hai khả năng:
- Nếu trả lời sai thì Minh nhận 0 điểm. Cuộc chơi kết thúc tại đây. Ta có $\{X = 0\} = \bar{A}$. Do đó
$$
P(X = 0) = P(\bar{A}) = 1 - P(A) = 1 - 0,8 = 0,2.
$$

- Nếu trả lời đúng thì Minh nhận 20 điểm và Minh sẽ bước vào vòng 2.
- Vòng 2: Minh bốc ngẫu nhiên một câu hỏi loại II. Khi đó có hai khả năng:
- + Nếu trả lời sai, Minh không có điểm và phải anh dãy cuộc chơi với tổng số điểm nhận được là:
$$
20 + 0 = 20 \text{ (điểm).}
$$

Ta có $\{X = 20\} = \bar{A}\bar{B}$. Theo giả thiết $A$ và $B$ là hai biến cố độc lập nên $A$ và $\bar{B}$ cũng độc lập. Theo công thức nhân xác suất cho hai biến cố độc lập ta có:
$$
P(X = 20) = P(\bar{A}\bar{B}) = P(A) \cdot P(\bar{B}) = 0,8 \cdot (1 - 0,6) = 0,32.
$$

- + Nếu trả lời đúng Minh nhận 80 điểm. Cuộc thi kết thúc tại đây và tổng số điểm Minh nhận được là:
$$
20 + 80 = 100 \text{ (điểm).}
$$

Ta có $\{X = 100\} = AB$. Theo giả thiết $A$ và $B$ là hai biến cố độc lập. Theo công thức nhân xác suất cho hai biến cố độc lập ta có:
$$
P(X = 100) = P(AB) = P(A) \cdot P(B) = 0,8 \cdot 0,6 = 0,48.
$$

---
*10*

Bảng phân bố xác suất của $X$:
<table><tr><td>$X$</td><td>0</td><td>20</td><td>100</td></tr><tr><td>$P$</td><td>0,2</td><td>0,32</td><td>0,48</td></tr></table>
$$
\text{Từ đó } E(X) = 0 \cdot 0,2 + 20 \cdot 0,32 + 100 \cdot 0,48 = 54,4.
$$

Vậy trung bình Minh được 54,4 điểm.
>> Vận dụng 2.Tiếp tục xét tình huống mở đầu, giả sử ở vòng 1 Minh chọn câu hỏi loại II.
a) Hỏi trung bình Minh nhận được bao nhiêu điểm?
b) Ở vòng 1 Minh nên chọn loại câu hỏi nào?
Hướng dẫn
Gọi $Y$ là số điểm Minh nhận được. Số điểm trung bình Minh nhận được là $E(Y)$. Tương tự như Ví dụ 6, ta lập bảng phân bố xác suất của $Y$ từ đó tính được $E(Y)$.
Nếu $E(Y) < E(X)$ thì ở vòng 1 Minh nên chọn câu hỏi loại I.
Nếu $E(Y) > E(X)$ thì ở vòng 1 Minh nên chọn câu hỏi loại II.
## b) Phương sai và độ lệch chuẩn

>> HĐ4. Hình thành khái niệm phương sai
Một nhà đâu tư xem xét hai phương án đâu tư. Với phương án 1 thì doanh thu một năm sẽ là 8 tỉ đồng hoặc 2 tỉ đồng với xác suất tương ứng là $\frac{1}{3}$ và $\frac{2}{3}$. Với phương án 2 thì doanh thu một năm sẽ là 5 tỉ đồng hoặc 3 tỉ đồng với hai xác suất bằng nhau.
a) Hãy so sánh doanh thu trung bình của phương án 1 và phương án 2.
b) Nhà đâu tư nên chọn phương án nào?
Cho $X$ là một biến ngẫu nhiên rời rạc. Để có một ý niệm về mức độ phân tán các giá trị của $X$ xung quanh kì vọng $E(X)$, ta có khái niệm phương sai và độ lệch chuẩn sau đây:
Cho $X$ là một biến ngẫu nhiên rời rạc với bảng phân bố xác suất như sau:
<table><tr><td>$X$</td><td>$x_1$</td><td>$x_2$</td><td>...</td><td>$x_{n-1}$</td><td>$x_n$</td></tr><tr><td>$P$</td><td>$p_1$</td><td>$p_2$</td><td>...</td><td>$p_{n-1}$</td><td>$p_n$</td></tr></table>
1) Phương sai của $X$, kí hiệu là $V(X)$, là một số được tính theo công thức sau:
$$
V(X) = (x_1 - \mu)^2 \cdot p_1 + (x_2 - \mu)^2 \cdot p_2 + \dots + (x_{n-1} - \mu)^2 \cdot p_{n-1} + (x_n - \mu)^2 \cdot p_n \quad (1)
$$

trong đó $\mu = E(X)$.
2) độ lệch chuẩn của $X$, kí hiệu là $\sigma(X)$, là căn bậc hai số học của phương sai:
$$
\sigma(X) = \sqrt{V(X)}.
$$

Trở lại HĐ4. Gọi $X$ và $Y$ tương ứng là doanh thu theo phương án 1 và phương án 2. Tính độ lệch chuẩn của $X$ và $Y$.
---
*11*

## Nhận xét

- $V(X)$ còn có thể tính theo công thức sau:
$$
V(X) = x_1^2 p_1 + x_2^2 p_2 + \cdots + x_{n-1}^2 p_{n-1} + x_n^2 p_n - \mu^2. \quad (2)
$$

Công thức trên giúp ta tính $V(X)$ nhanh hơn công thức (1) vì bớt đi được $n$ phép trừ.
- Phương sai $V(X)$ là một số không âm. Nó cho ta một ý niệm về mức độ phân tán các giá trị của $X$ xung quanh kì vọng $E(X)$. Phương sai càng lớn thì độ phân tán càng lớn.
- cũng như phương sai, độ lệch chuẩn $\sigma(X)$ cho ta một ý niệm về mức độ phân tán các giá trị của $X$ xung quanh kì vọng $E(X)$.
- Phương sai không có cùng đơn vị đo với $X$, còn độ lệch chuẩn có cùng đơn vị đo với $X$.
## Ví dụ 7. Cho biến ngẫu nhiên rời rạc $X$ với bảng phân bố xác suất:

<table><tr><td>X</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>P</td><td>0,1</td><td>0,2</td><td>0,3</td><td>0,2</td><td>0,1</td><td>0,1</td></tr></table>
- a) Tính $V(X)$ và $\sigma(X)$ theo định nghĩa.
- b) Tính $V(X)$ theo công thức (2).
###

- a) Ta có
$$
E(X) = 0 \cdot 0,1 + 1 \cdot 0,2 + 2 \cdot 0,3 + 3 \cdot 0,2 + 4 \cdot 0,1 + 5 \cdot 0,1 = 2,3.
$$

Theo định nghĩa phương sai, ta có:
$$
\begin{aligned} V(X) &= (0-2,3)^2 \cdot 0,1 + (1-2,3)^2 \cdot 0,2 + (2-2,3)^2 \cdot 0,3 + (3-2,3)^2 \cdot 0,2 \\ &\quad + (4-2,3)^2 \cdot 0,1 + (5-2,3)^2 \cdot 0,1 \\ &= 2,01. \end{aligned}
$$

$$
\sigma(X) = \sqrt{2,3} \approx 1,418.
$$

- b) Theo công thức (2), ta có:
$$
V(X) = 0^2 \cdot 0,1 + 1^2 \cdot 0,2 + 2^2 \cdot 0,3 + 3^2 \cdot 0,2 + 4^2 \cdot 0,1 + 5^2 \cdot 0,1 - 2,3^2 = 2,01.
$$

## Lpolation tập 3. Cho biến ngẫu nhiên rời rạc $X$ với bảng phân bố xác suất như sau:

<table><tr><td>X</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>P</td><td>0,16</td><td>0,18</td><td>0,25</td><td>0,28</td><td>0,13</td></tr></table>
- a) Tính $V(X)$ và $\sigma(X)$ theo định nghĩa.
- b) Tính $V(X)$ theo công thức (2).
---
*12*

