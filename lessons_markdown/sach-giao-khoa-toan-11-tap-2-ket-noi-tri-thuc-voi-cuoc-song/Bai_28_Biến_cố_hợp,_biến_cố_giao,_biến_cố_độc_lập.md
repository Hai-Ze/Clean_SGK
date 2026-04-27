# Bai 28 Biến cố hợp, biến cố giao, biến cố độc lập

================================================================================

## B - TỰ LUẬN

- 7.38. Cho tử diện OABC có $OA, OB, OC$intersect một vuông góc với nhau và $OA = a, OB = a\sqrt{2}$ và $OC = 2a$. Tính khoảng cách từ điểm O đến mặt phẳng (ABC).
- 7.39. Cho tử diện ABCD có tam giác ABC cân tại A, tam giác BCD cân tại D. Gọi I là trung điểm của cạnh BC.
- a) Chứng minh rằng $BC \perp (AID)$.
- b) Kẻ đường cao AH của tam giác AID. Chứng minh rằng $AH \perp (BCD)$.
- c) Kẻ đường cao IJ của tam giác AID. Chứng minh rằng IJ là đường vuông góc chung của AD và BC.
- 7.40. Cho hình chóp S.ABC có đáy ABC là tam giác vuông tại B, $BC = a$ và $\widehat{CAB} = 30^\circ$.
Biết $SA \perp (ABC)$ và $SA = a\sqrt{2}$.
- a) Chứng minh rằng $(SBC) \perp (SAB)$.
- b) Tính theo $a$ khoảng cách từ điểm A đến đường thẳng SC và khoảng cách từ điểm A đến mặt phẳng (SBC).
- 7.41. Cho hình chóp S.ABCD có đáy ABCD là hình vuông cạnh bằng $a$. Biết tam giác SAD vuông cân tại S và $(SAD) \perp (ABCD)$.
- a) Tính theo $a$ thể tích của khối chóp S.ABCD.
- b) Tính theo $a$ khoảng cách giữa hai đường thẳng AD và SC.
- 7.42. Cho hình hộp ABCD.A'B'C'D' có độ dài tất cả các cạnh bằng $a$, $AA' \perp (ABCD)$ và $\widehat{BAD} = 60^\circ$.
- a) Tính thể tích của khối hộp ABCD.A'B'C'D'.
- b) Tính khoảng cách từ A đến mặt phẳng (A'BD).
- 7.43. Cho hình lăng trụ ABCD.A'B'C'D'. Biết A'.ABCD là hình chóp đều có tất cả các cạnh đều bằng nhau và bằng $a$. Tính theo $a$ thể tích của khối lăng trụ ABCD.A'B'C'D' và thể tích của khối chóp A'.BB'C'C.
- 7.44. Cho hình chóp S.ABCD có đáy ABCD là hình thang cân, $AB // CD$ và $AB = BC = DA = a$, $CD = 2a$. Biết hai mặt phẳng (SAC) và (SBD) cùng vuông góc với mặt phẳng đáy (ABCD) và $SA = a\sqrt{2}$. Tính theo $a$ khoảng cách từ S đến mặt phẳng (ABCD) và thể tích của khối chóp S.ABCD.
- 7.45. Trên mặt đất phẳng, người ta dựng một cây cột AB có chiều dài bằng 10 m và tạo với mặt đất góc 80°. At một thời điểm dưới ánh sáng mặt trời, bóng BC của cây cột trên mặt đất dài 12 m vào tạo với cây cột một góc bằng 120° (tức là $\widehat{ABC} = 120^\circ$). Tính góc giữa mặt đất và đường thẳng chứa tia sáng mặt trời tại thời điểm nói trên.
---
*65*

## CHƯƠNG VIII # CÁC QUY TẮC TÍNH XÁC SUẤT

Nếu biết xác suất xảy ra của biến cố A, xác suất xảy ra của biến cố B, làm thế nào để tính xác suất xảy ra biến cố A hoặc biến cố B, xác suất xảy ra biến cố A và biến cố B?
Chương này đưa ra các quy tắc tính xác suất nhằm mục đích giúp ta trả lời các câu hỏi trên.
### cul 28 BIẾN CỐ HỢP, BIẾN CỐ GIAO, BIẾN CỐ ĐỘC LẬP

## THUẬT NGỮ

- Biến cố hợp
- Biến cố giao
- Biến cố độc lập
## KIẾN THỨC, KĨ NĂNG

Nhận biết các khái niệm biến cố hợp, biến cố giao, biến cố độc lập.
Trong một cuộc khảo sát về mức sống của người Hà Nội, người khảo sát chọn ngẫu nhiên một gia đình ở Hà Nội. Xét các biến cố sau:
M: “Gia đình đó có ti vi”;
N: “Gia đình đó có máy vi tính”;
E: “Gia đình đó có ti vi hoặc máy vi tính”;
F: “Gia đình đó có cả ti vi và máy vi tính”;
G: “Gia đình đó có ti vi hoặc máy vi tính nhưng không có cả hai thiết bị nói trên”;
H: “Gia đình đó không có cả ti vi và máy vi tính”.
Các biến cố trên rõ ràng có mối liên hệ với nhau. chúng ta có thể mô tả các mối liên hệ đó một cách cô đọng, súc tích bằng các khái niệm và kí hiệu toán học được không?
---
*66*

b) $E \cup F$ là biến cố “Số ghi trên tấm thẻ là số lẻ hoặc số nguyên tố”.
Ta có $E = \{1; 3; 5; 7; 9; 11; 13; 15\}; F = \{2; 3; 5; 7; 11; 13\}$.
Vậy $G = E \cup F = \{1; 2; 3; 5; 7; 9; 11; 13; 15\}$.
- L induy tập 1. Một tổ trong lớp 11B có 4 học sinh nữ là Hương, Hồng, Dung, Phương và 5 học sinh nam là Sơn, Tùng, Hoàng, Tiến, Hải. Trong giờ học, giáo viên chọn ngẫu nhiên một học sinh trong tổ đó lên bảng để kiểm tra bài.
Xét các biến cố sau:
$H$: “Học sinh đó là một bạn nữ”;
$K$: “Học sinh đó có tên bắt đâu là chữ cái H”.
a) Mô tả không gian mẫu.
b) Nêu nội dung của biến cố hợp $M = H \cup K$. Mỗi biến cố $H, K, M$ là tập con nào của không gian mẫu?
## 2. BIỂN CỐ GIAO

- HĐ2. Trở lại tình huống trong HĐ1. Xét biến cố $D$: “Học sinh đó được điểm giải môn Ngữ văn và điểm giải môn Toán”.
a) Hỏi $D$ là tập con nào của không gian mẫu?
b) Tìm $A \cap B$.
Cho $A$ và $B$ là hai biến cố. Biến cố: “Cả $A$ và $B$ đều xảy ra” được gọi là biến cố giao của $A$ và $B$, kí hiệu là $AB$.
Biến cố giao của $A$ và $B$ là tập con $A \cap B$ của không gian mẫu $\Omega$.
> *Hình 8.2*

- Ví dụ 2. Một tổ trong lớp 11C có 9 học sinh. Phỏng vấn 9 bạn này với câu hỏi: “Bạn có biết chơi môn thể thao nào trong hai môn này không?”. Nếu biết thì đánh dấu X vào ô ghi tên môn thể thao đó, không biết thì để trống. Kết quả thu được như sau:
<table><thead><tr><th>Môn thể thao<br>Tên học sinh</th><th>Cầu lông</th><th>Bóng bàn</th></tr></thead><tbody><tr><td>Bảo</td><td>X</td><td></td></tr><tr><td>Đăng</td><td>X</td><td></td></tr><tr><td>Giang</td><td></td><td>X</td></tr><tr><td>Hoa</td><td></td><td></td></tr><tr><td>Long</td><td>X</td><td>X</td></tr><tr><td>Mai</td><td></td><td></td></tr><tr><td>Phúc</td><td>X</td><td>X</td></tr><tr><td>Tuấn</td><td>X</td><td>X</td></tr><tr><td>Yến</td><td>X</td><td></td></tr></tbody></table>
---
*68*

Chọn ngẫu nhiên một học sinh trong tổ. Xét các biến cố sau:
$U$: “Học sinh được chọn biết chơi cầu lông”;
$V$: “Học sinh được chọn biết chơi bóng bàn”.
- a) Mô tả không gian mẫu.
- b) Nội dung của biến cố giao $T = UV$ là gì? Mỗi biến cố $U, V, T$ là tập con nào của không gian mẫu?
## Giải

- a) Không gian mẫu $\Omega = \{Bảo; Đăng; Giang; Hoa; Long; Mai; Phúc; Tuấn; Yến\}$.
- b) $T$ là biến cố “Học sinh được chọn biết chơi cả cầu lông và bóng bàn”.
Ta có: $U = \{Bảo; Đăng; Long; Phúc; Tuấn; Yến\}$; $V = \{Giang; Long; Phúc; Tuấn\}$.
Vậy $T = U \cap V = \{Long; Phúc; Tuấn\}$.
L induy tập 2. Một 25 1 25 4 6
- a) Mô tả không gian mẫu.
- b) Nội dung của biến cố giao $S = PQ$ là gì? Mỗi biến cố $P, Q, S$ là tập con nào của không gian mẫu?
Vận dụng. Trở lại tình huống mở đầu. sử dụng khái niệm biến cố hợp, biến cố giao, biến cố đối, ta biểu diễn biến cố $G, H$ theo các biến cố $M$ và $N$ như sau:
Biến cố $G$ xảy ra khi và chỉ khi hoặc gia đình đó có ti vi và không có máy vi tính hoặc gia đình đó không có ti vi và có máy vi tính. Vậy $G = M\bar{N} \cup \bar{M}N$.
Biến cố $H$ xảy ra khi và chỉ khi gia đình đó không có cả ti vi và máy vi tính. Vậy $H = \bar{M}\bar{N}$.
Hãy biểu diễn mỗi biến cố $E, F$ theo các biến cố $M$ và $N$.
## 3. BIẾN CỐ ĐỘC LẬP

H03. Hai bạn Minh và Sơn, mỗi người gieo đồng thời một con xúc xắc cân đối, đồng chất. Xét hai biến cố sau:
A: “Số chấm xuất hiện trên con xúc xắc bạn Minh gieo là số chData”;
B: “Số chấm xuất hiện trên con xúc xắc bạn Sơn gieo là số chia hết cho 3”.
Việc xảy ra hay không xảy ra biến cố $A$ có ảnh hưởng tới xác suất xảy ra của biến cố $B$ không? Việc xảy ra hay không xảy ra biến cố $B$ có ảnh hưởng tới xác suất xảy ra của biến cố $A$ không?
Cặp biến cố $A$ và $B$ được gọi là **độc lập** nếu việc xảy ra hay không xảy ra của biến cố này không ảnh hưởng tới xác suất xảy ra của biến cố kia.
Chú ý. Nếu cập biến cố $A$ và $B$ độc lập thì các cập biến cố: $A$ và $\bar{B}$; $\bar{A}$ và $B$; $\bar{A}$ và $\bar{B}$ cũng độc lập.
---
*69*

### Ví dụ 3. Mộthộd 4 viên bi màu đỏ và 5 viên bi màu xanh, có cùng kích thước và khối lượng.

- a) Bạn Minh lấy ngẫu nhiên một viên bi, ghi lại màu của viên bi được lấy ra rồi trả lại viên bi vàohộd.Tiếp theo, bạn Hùng lấy ngẫu nhiên một viên bi từhộd đó. Xét hai biến cố sau:
- A: “Minh lấy được viên bi màu đỏ”;
- B: “Hùng lấy được viên bi màu xanh”.
Chứng tỏ rằng hai biến cố A và B độc lập.
- b) Bạn Sơn lấy ngẫu nhiên một viên bi và không trả lại vàohộd.Tiếp theo, bạn Tùng lấy ngẫu nhiên một viên bi từhộd đó. Xét hai biến cố sau:
- C: “Sơn lấy được viên bi màu đỏ”;
- D: “Tùng lấy được viên bi màu xanh”.
Chứng tỏ rằng hai biến cố C và D không độc lập.
###

- a) Nếu A xảy ra, tức là Minh lấy được viên bi màu đỏ. Vì Minh trả lại viên bi đã lấy vàohộd nên tronghộd có 4 viên bi màu đỏ và 5 viên bi màu xanh. Vậy $P(B) = \frac{5}{9}$.
Nếu A không xảy ra, tức là Minh lấy được viên bi màu xanh. Vì Minh trả lại viên bi đã lấy vàohộd nên tronghộd vẫn có 4 viên bi màu đỏ và 5 viên bi màu xanh. Vậy $P(B) = \frac{5}{9}$.
Như vậy, xác suất xảy ra của biến cố B không thay đổi bởi việc xảy ra hay không xảy ra của biến cố A.
Vì Hùng lấy sau Minh nên $P(A) = \frac{4}{9}$ dù biến cố B xảy ra hay không xảy ra.
Vậy A và B độc lập.
- b) Nếu C xảy ra, tức là Sơn lấy được viên bi màu đỏ. Vì Sơn không trả lại viên bi đó vàohộd nên tronghộd có 8 viên bi với 3 viên bi màu đỏ và 5 viên bi màu xanh. Vậy $P(D) = \frac{5}{8}$.
Nếu C không xảy ra, tức là Sơn lấy được viên bi màu xanh. Vì Sơn không trả lại viên bi đã lấy vàohộd nên tronghộd có 4 viên bi màu đỏ và 4 viên bi màu xanh. Vậy $P(D) = \frac{4}{8}$.
Như vậy, xác suất xảy ra của biến cố D đã thay đổi phụ thuộc vào việc biến cố C xảy ra hay không xảy ra. Do đó, hai biến cố C và D không độc lập.
### Lociyên tập 3. Trở lại tình huống trong HĐ3. Xét hai biến cố sau:

- E: “Số chấm xuất hiện trên con xúc xắc bạn Minh gieo là số nguyên tố”;
- B: “Số chấm xuất hiện trên con xúc xắc bạn Sơn gieo là số chia hết cho 3”.
Hai biến cố E và B độc lập hay không độc lập?
---
*70*

