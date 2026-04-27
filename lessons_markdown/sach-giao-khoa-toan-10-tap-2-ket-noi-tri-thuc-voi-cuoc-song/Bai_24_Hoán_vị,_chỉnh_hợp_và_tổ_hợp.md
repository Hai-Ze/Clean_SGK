# Bai 24 Hoán vị, chỉnh hợp và tổ hợp

================================================================================

Vì có hai trường hợp rời nhau, mật khẩu có thể rơi vào một trong hai trường hợp, nên ta áp dụng quy tắc cộng. Tổng số mật khẩu có thể là $260 + 2\,600 = 2\,860$.
- Vận dụng. Khối lớp 10 của một trường trung học phổ thông có ba lớp 10A, 10B, 10C. Lớp 10A có 30 bạn, lớp 10B có 35 bạn, lớp 10C có 32 bạn. Nhà trường muốn chọn 4 bạn để thành lập đội cờ đỏ của khối sao cho có đủ đại diện của các lớp. Hỏi có bao nhiêu cách lựa chọn?
## BÀI TẬP

- 8.1. Trên giá sách có 8 cuốn chuyện ngắn, 7 cuốn tiểu thuyết và 5 tập thơ (tất cả đều khác nhau). Vẽ sơ đồ hình cây minh hoạ và cho biết bạn Phong có bao nhiêu cách chọn một cuốn để đọc vào ngày cuối tuần.
- 8.2. Một người gieo đồng xu hai mặt, sau mỗi lần gieo thì ghi lại kết quả là sấp hay ngửa. Hỏi nếu người đó gieo 3 lần thì có thể có bao nhiêu khả năng xảy ra?
- 8.3. Ở một loài thực vật, A là gen trội quy định tính trạng hoa kép, a là gen lặn quy định tính trạng hoa đơn.
- a) sự tổ hợp giữa hai gen trên tạo ra may kiều gen? Viết các kiều gen đó.
- b) Khi giao phối ngẫu nhiên, có bao nhiêu kiều giao phối khác nhau từ các kiều gen đó?
- 8.4. Có bao nhiêu số tự nhiên
- a) có 3 chữ số khác nhau?
- b) là số lẻ có 3 chữ số khác nhau?
- c) là số có 3 chữ số và chia hết cho 5?
- d) là số có 3 chữ số khác nhau và chia hết cho 5?
- 8.5. a) Mật khẩu của chương trình máy tính quy định gồm 3 kí tự, mỗi kí tự là một chữ số. Hỏi có thể tạo được bao nhiêu mật khẩu khác nhau?
- b) Nếu chương trình máy tính quy định mới mật khẩu vấn gồm 3 kí tự, nhưng kí tự đâu tiên phải là một chữ cái in hoa trong bảng chữ cái tiếng Anh gồm 26 chữ (từ A đến Z) và 2 kí tự sau là các chữ số (từ 0 đến 9). Hỏi quy định mới có thể tạo được nhiều hơn quy định cũ bao nhiêu mật khẩu khác nhau?
---
*65*

Bài 24
HOÁN VỊ, CHỈNH HỢP VÀ TỔ HỢP
## THUẬT NGỮ

- Hoán vị
- Chỉnh hợp
- Tổ hợp
## KIẾN THỨC, KĨ NĂNG

- Tính số hoán vị, chỉnh hợp, tổ hợp.
- Tính số hoán vị, chỉnh hợp, tổ hợp bằng máy tính cầm tay.
Danh sách các cầu thủ của Đội tuyển bóng đá quốc gia tham dự một trận đấu quốc tế có 23 cầu thủ gồm 3 thủ môn, 7 hậu vệ, 8 tiền vệ và 5 tiền đạo. Huấn luyện viên rất bí mật, không cho ai biết đội hình (danh sách 11 cầu thủ) sẽ ra sân. Trong cuộc họp báo, ông chỉ tiết lộ đội sẽ đá theo sơ đồ 3 – 4 – 3 (nghĩa là 3 hậu vệ, 4 tiền vệ, 3 tiền đạo và 1 thủ môn). Đối thủ đã có danh sách 23 cầu thủ (tên và vị trí của từng cầu thủ) và rất muốn dự đoán đội hình, họ xét hết các khả năng có thể xảy ra. Hỏi nếu đối thủ đã dự đoán được trước vị trí thủ môn thì họ sẽ phải xét bao nhiêu đội hình có thể?
## 1. HOÁN VỊ

HĐ1. Một nhóm gồm bốn bạn Hà, Mai, Nam, Đạt xếp thành một hàng, từ trái sang phải, để tham gia một cuộc phỏng vấn.
> *Hà*

> *Mai*

> *Nam*

> *Đạt*

- a) Hãy liệt kê ba cách sắp xếp bốn bạn trên theo thứ tự.
- b) Có bao nhiêu cách sắp xếp thứ tự bốn bạn trên để tham gia phỏng vấn?
Nhận xét. Mỗi cách sắp xếp thứ tự của bốn bạn tham gia phỏng vấn ở HĐ1 được gọi là một hoán vị của tập hợp gồm bốn bạn này. Số các hoán vị của bốn bạn ở HĐ1 là 4 · 3 · 2 · 1.
---
*66*

Tổng quát ta có
Một hoán vị của một tập hợp có $n$ phần tử là một cách sắp xếp có thứ tự $n$ phần tử đó (với $n$ là một số tự nhiên, $n \ge 1$).
Số các hoán vị của tập hợp có $n$ phần tử, kí hiệu là $P_n$, được tính bằng công thức
$$
P_n = n \cdot (n-1) \cdot (n-2) \cdots 2 \cdot 1.
$$

Chú ý. Kí hiệu $n \cdot (n-1) \cdot (n-2) \cdots 2 \cdot 1$ là $n!$ (đọc là $n$ giai thua), ta có: $P_n = n!$. Chẳng hạn $P_3 = 3! = 3 \cdot 2 \cdot 1 = 6$.
Quy ước $0! = 1$.
Ví dụ 1. Từ các chữ số 6, 7, 8 và 9 có thể lập được bao nhiêu số có bốn chữ số khác nhau?
Giải
Mối cách sắp xếp bốn chữ số đã cho để lập thành một số có bốn chữ số khác nhau là một hoán vị của bốn chữ số đó.
Vậy số các số có bốn chữ số khác nhau có thể lập được là $P_4 = 4! = 24$.
Lpolation tập 1. Trong một cuộc thi điền kinh gồm 6 vận động viên chạy trên 6 đường chạy. Hỏi có bao nhiêu cách xếp các vận động viên vào các đường chạy đó?
## 2. CHỈNH HỢP

HĐ2. Trong lớp 10T có bốn bạn Tuấn, Hương, Việt, Dung đủ tiêu chuẩn tham gia cuộc thi hùng biện của trường.
- a) Giáo viên cần chọn ra hai bạn phụ trách nhóm trên. Hỏi có bao nhiêu cách chọn hai bạn từ bốn bạn nêu trên?
- b) Có bao nhiêu cách chọn hai bạn, trong đó một bận làm nhóm trưởng, một bạn làm nhóm phó?
Nhận xét. Trong HĐ2b, mỗi cách sắp xếp hai bạn từ bốn bạn làm nhóm trưởng, nhóm phó được gọi là một chỉnh hợp chập 2 của 4. Để tính số các chỉnh hợp ta dùng quy tắc nhân. Tổng quát ta có:
Một chỉnh hợp chập $k$ của $n$ là một cách sắp xếp có thứ tự $k$ phần tử từ một tập hợp $n$ phần tử (với $k, n$ là các số tự nhiên, $1 \le k \le n$).
Số các chỉnh hợp chập $k$ của $n$, kí hiệu là $A_n^k$, được tính bằng công thức
$$
A_n^k = n \cdot (n-1) \cdots (n-k+1) \text{ hay } A_n^k = \frac{n!}{(n-k)!} \quad (1 \le k \le n).
$$

Ví dụ 2. Một lớp có 30 học sinh, giáo viên cần chọn lần lượt 4 học sinh trồng bốn cây khác nhau để tham gia event phát động Tet trồng cây của trường. Hỏi giáo viên có bao nhiêu cách chọn?
---
*67*

## Giải

Mối cách chọn lần lượt 4 trong 30 học sinh để trồng bốn cây khác nhau là một chỉnh hợp chập 4 của 30.
Vậy số cách chọn là $A_{30}^4 = 657\,720$.
## Chú ý

- Hoán vị sắp xếp tất cả các phần tử của tập hợp, còn chỉnh hợp chọn ra một số phần tử và sắp xếp chúng.
- Mối hoán vị của $n$ phần tử cũng chính là một chỉnh hợp chập $n$ của $n$ phần tử đó. Vì vậy $P_n = A_n^n$.
Ngày 28-11-1959, Chủ tịch Hồ Chí Minh đã phát động ngày “Tết trồng cây” với mong muốn: Trong mười năm, đất nước ta phong cảnh sẽ ngày càng tơi đẹp hơn, khí hậu điều hoà hơn, ...
L induy tập 2. Trong một giải đưa ngựa gồm 12 con ngựa, người ta chỉ quan tâm đến 3 con ngựa: con nhanh nhất, nhanh nhì và nhanh thứ ba. Hỏi có bao nhiêu kết quả có thể xảy ra?
## 3. TỔ HỢP

H03. Trở lại HĐ2.
- a) Hãy cho biết sự khác biệt khi chọn ra hai bạn ở câu HĐ2a và HĐ2b.
- b) Từ kết quả tính được ở câu HĐ2b (áp dụng chỉnh hợp), hãy chỉ ra cách tính kết quả ở câu HĐ2a.
## Nhận xét

Mối cách chọn ra 2 bạn từ 4 bạn ở HĐ2a được gọi là một tổ hợp chập 2 của 4. Vì không cần sắp xếp thứ tự hai bạn được chọn nên số cách chọn sẽ giảm đi $2!$ lần so với việc chọn ra hai bạn có sắp xếp thứ tự (ở câu HĐ2b).
Tổng quát ta có:
Một tổ hợp chập $k$ của $n$ là một cách chọn $k$ phần tử từ một tập hợp $n$ phần tử (với $k, n$ là các số tự nhiên, $0 \le k \le n$).
Số các tổ hợp chập $k$ của $n$, kí hiệu là $C_n^k$, được tính bằng công thức
$$
C_n^k = \frac{n!}{(n-k)!k!} \quad (0 \le k \le n).
$$

## Chú ý

- $C_n^k = \frac{A_n^k}{k!}$.
- Chỉnh hợp và tổ hợp có điểm giống nhau là đều chọn một số phần tử trong một tập hợp, nhưng khác nhau ở chỗ, chỉnh hợp là chọn có xếp thứ tự, còn tổ hợp là chọn không xếp thứ tự.
Ví dụ 3. Có 7 bạn học sinh muốn chơi cờ cá ngựa, nhưng mỗi ván chỉ có 4 người chơi. Hỏi có bao nhiêu cách chọn 4 bạn chơi cờ cá ngựa?
---
*68*

Vận dụng. Một câu lạc bộ có 20 học sinh.
- a) Có bao nhiêu cách chọn 6 thành viên vào Ban quản lí?
- b) Có bao nhiêu cách chọn Trưởng ban, 1 Phó ban, 4 thành viên khác vào Ban quản lí?
## 5. SỬ DỤNG MÁY TÍNH CẦM TAY

Ta có thể dùng máy tính cầm tay để tính số các hoán vị, chỉnh hợp và tổ hợp.
### Hoán vị

Để tính $n!$, ta ấn phím theo trình tự sau:
Ẩn số $n$, ấn phím [SHIFT] [X], sau đó ấn phím [=} . Khi đó, kết quả sẽ hiện thị ở dòng kết quả.
Ví dụ. Tính $9!$.
Ta ấn liên tiếp các phím như sau: [9] [SHIFT] [X] [=}
Dòng kết quả hiện ra 362 880.
### Chỉnh hợp

Để tính $A_n^k$ ta ấn phím theo trình tự sau:
Ẩn số $n$, ấn phím [SHIFT] [X], ấn số $k$, sau đó ấn phím [=} . Khi đó, kết quả sẽ hiện thị ở dòng kết quả.
Ví dụ. Tính $A_{15}^2$.
Ta ấn các phím theo trình tự sau: [1] [5] [SHIFT] [X] [2] [=}
Dòng kết quả hiện ra 210.
### Tổ hợp

Để tính $C_n^k$ ta ấn phím theo trình tự sau:
Ẩn số $n$, ấn phím [SHIFT] [÷], ấn số $k$, sau đó ấn phím [=} . Khi đó, kết quả sẽ hiện thị ở dòng kết quả.
Ví dụ. Tính $C_{20}^5$.
Ta ấn các phím theo trình tự sau: [2] [0] [SHIFT] [÷] [5] [=}
Dòng kết quả hiện ra 15 504.
## BÀI TẬP

- 8.6. Một hoạ sĩ cần trưng bày 10 bước tranh nghệ thuật khác nhau thành một hàng ngang. Hỏi có bao nhiêu cách để hoạ sĩ sắp xếp các bước tranh?
- 8.7. Từ các chữ số 0, 1, 2, 3, 4 có thể lập được bao nhiêu số tự nhiên có ba chữ số khác nhau?
- 8.8. Có bao nhiêu cách chọn một tập hợp gồm hai số nguyên dương nhỏ hơn 100? Có bao nhiêu cách chọn một tập hợp gồm ba số nguyên dương nhỏ hơn 100?
- 8.9. Bạn Hà có 5 viên bi xanh và 7 viên bi đỏ. Có bao nhiêu cách để Hà chọn ra đúng 2 viên bi khác màu?
---
*70*

