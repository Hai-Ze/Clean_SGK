# Bai 24 Hoán vị, chỉnh hợp và tổ hợp

================================================================================

<table><tr><td>Hoạ tiết</td><td><ul><li>Trơn</li><li>Sọc dọc</li><li>Sọc ngang</li><li>Ô vuông</li><li>Quả trám</li></ul></td></tr><tr><td>Màu áo</td><td><ul><li>Trắng</li><li>Xám</li><li>Đỏ</li><li>Cam</li><li>Lam</li><li>Lá cây</li><li>Tím</li></ul></td></tr></table>
Hỏi câu lạc bộ có tất cả bao nhiêu sự lựa chọn cho mẫu áo thi đấu?
- 8.4. Số điện thoại cho mỗi thuê bao của một nhà mạng có 10 chữ số và có các đâu số là 081, 082, 083, 084, 085, 088, 091 hoặc 094. Giả sử hiện tại, nhà mạng đó đã cấp số cho tổng số 35 triệu thuê bao. Hỏi, nếu không có thêm các đâu số mới và không thu hồi các đâu số đã cấp thì nhà mạng đó còn có thể cung cấp bao nhiêu thuê bao nữa?
KẾT NỐI TRI THỨC VỚI CUỘC SỐNG
---
*53*

BÀI 24
## # HOÁN VỊ, CHỈNH HỢP VÀ TỔ HỢP

## A – Kiến thức cần nhớ

Trong các bài toán đếm, các khái niệm cơ bản nhất là hoán vị, tổ hợp và chỉnh hợp.
**Hoán vị.** Một hoán vị của một tập hợp $n$ phần tử là một cách sắp xếp có thứ tự $n$ phần tử đó ($n \in \mathbb{N}, n \ge 1$). Số các hoán vị của $n$, kí hiệu là $P_n$, được tính bằng công thức:
$$
P_n = n! = n \cdot (n-1) \cdot (n-2) \dots 2 \cdot 1.
$$

Ta quy ước $0! = 1$.
**Chỉnh hợp.** Một chỉnh hợp chập $k$ của $n$ là một cách sắp xếp có thứ tự $k$ phần tử từ một tập hợp $n$ phần tử, với $k, n \in \mathbb{N}, 1 \le k \le n$. Số các chỉnh hợp chập $k$ của $n$, kí hiệu là $A_n^k$ được tính bằng công thức:
$$
A_n^k = n \cdot (n-1) \cdot (n-2) \dots (n-k+1),
$$

hay
$$
A_n^k = \frac{n!}{(n-k)!}.
$$

**Tổ hợp.** Một tổ hợp chập $k$ của $n$ là một cách chọn $k$ phần tử từ một tập hợp $n$ phần tử, với $k, n \in \mathbb{N}, 0 \le k \le n$. Số các tổ hợp chập $k$ của $n$, kí hiệu là $C_n^k$, được tính bằng công thức:
$$
C_n^k = \frac{n!}{(n-k)! \cdot k!}.
$$

Để tránh nhầm lẫn các khái niệm tổ hợp và chỉnh hợp, cần lưu ý rằng chỉnh hợp liên quan đến việc chọn có xếp thứ tự còn tổ hợp là chọn không xếp thứ tự.
## B – Ví dụ

**Ví dụ 1.** Có bao nhiêu số có 5 chữ số, các chữ số là đối một khác nhau, được tạo thành từ các chữ số 1, 2, 3, 4, 5?
**Giải**
Mối số như vậy tương ứng với một cách sắp xếp có thứ tự các chữ số 1, 2, 3, 4, 5. Như vậy, số các số có 5 chữ số thoả mãn yêu cầu của bài toán bằng số các hoán vị của 5, nghĩa là có
$$
P_5 = 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120 \text{ (số).}
$$

---
*54*

