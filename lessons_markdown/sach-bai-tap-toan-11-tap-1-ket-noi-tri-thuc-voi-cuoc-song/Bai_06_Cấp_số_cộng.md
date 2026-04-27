# Bai 06 Cấp số cộng

================================================================================

- 2.4. Để tính xấp xỉ giá trị $\sqrt{p}$, người ta có thể dùng dãy số cho bởi hệ thức truy hồi sau:
$$
u_1 = k, u_n = \frac{1}{2}\left(u_{n-1} + \frac{p}{u_{n-1}}\right) \text{ với } n \ge 2,
$$

ở đó $k$ là một giá trị dự đoán ban đâu của $\sqrt{p}$.
Sử dụng hệ thức truy hồi này, hãy tính xấp xỉ các giá trị sau bằng cách tính $u_5$ và tính sai số tuyệt đối khi so với giá trị tính bằng máy tính cầm tay (làm tròn kết quả đến chữ số thập phân thứ năm).
- a) $\sqrt{5}$ (lấy $k = 3$);
- b) $\sqrt{8}$ (lấy $k = 3$).
- 2.5. Cho dãy số $(u_n)$ xác định bằng hệ thức truy hồi
$$
u_1 = 1, u_{n+1} = u_n + (n + 1).
$$

- a) Mỗi số hạng của dãy số này gọi là một số tam giác. Viết bây số tam giác đầu.
- b) Biết rằng $1 + 2 + ... + n = \frac{n(n+1)}{2}$. Hãy chứng tỏ công thức của số hạng tổng quát là $u_{n+1} = \frac{(n+1)(n+2)}{2}$.
- c) Chứng minh rằng $u_{n+1} + u_n = (n + 1)^2$, tức là tổng của hai số tam giác liên tiếp là một số chính phương.
- 2.6. Giá của một chiếc máy photocopy lúc mới mua là 50 triệu đồng. Biết rằng giá trị của nó sau mỗi năm sử dụng chỉ còn 75% giá trị trong năm liền trước đó. Tính giá trị còn lại của chiếc máy photocopy đó sau mỗi năm, trong khoảng thời gian 5 năm kể từ khi mua.
- 2.7. Nếu tỉ lệ lạm phát là 3,5% mỗi năm và giá trung bình của một căn hộ chung cư mới tại thời điểm hiện tại là 2,5 tỉ đồng thì giá trung bình của một căn hộ chung cư mới sau $n$ năm nữa được cho bởi công thức
$$
A_n = 2,5 \cdot (1,035)^n \text{ (tỉ đồng).}
$$

Tìm giá trung bình của một căn hộ chung cư mới sau 5 năm nữa.
- 2.8. Bác An gửi tiết kiêm 200 triệu đồng kì hạn 3 tháng, với lãi suất 3% một năm. Số tiền (triệu đồng) cả vốn lẫn lãi mà bác An nhận được sau $n$ quý (mối quý là 3 tháng) sẽ là
$$
A_n = 200\left(1 + \frac{0,03}{4}\right)^n, n = 0,1,2,\dots
$$

- a) Viết ba số hạng đâu của dãy số.
- b) Tìm số tiền bác An nhận được sau 2 năm.
---
*34*

- 2.9. Vi�uẩn E. Coli sinh sản thông qua một quá trình gọi là quá trình phân. Vi�uẩn E. Coli phân chia làm cứ sau 20 phút. Giả sử tốc độ phân chia này được duy trì trong 12 giờ kể từ khi vi�uẩn ban đâu xâm nhập vào cơ thể. Hỏi sau 12 giờ sẽ có bao nhiêu vi�uẩn E. Coli trong cơ thể? Giả sử có một nguồn dinh dưỡng vô hạn để vijuẩn E. Coli duy trì tốc độ phân chia như cũ trong 48 giờ kể từ khi vijuẩn ban đâu xâm nhập vào cơ thể. Hỏi sau 48 giờ sẽ có bao nhiêu vijuẩn E. Coli trong cơ thể?
- 2.10. Một công ty dược phẩm đang thử nghiệm một loại thuốc mới. Một thí nghiệm bắt đâu với $1,0 \times 10^9$ vijuẩn. Một liều thuốc được sử dụng sau mỗi bốn giờ có thể tiêu diệt $4,0 \times 10^8$ vijuẩn. Giữa các liều thuốc, số lượng vijuẩn tăng lên 25%.
- a) Viết hệ thức truy hồi cho số lượng vijuẩn sống trước mỗi lần sử dụng thuốc.
- b) Tìm số vijuẩn còn sống trước lần sử dụng thuốc thứ năm.
## BÀI 6 CẤP SỐ CỘNG

## A. KIẾN THỨC CẦN NHỚ

- 1. Cấp số cộng là một dãy số (hữ hạn hay vô hạn), trong đó kể từ số hạng thứ hai, mỗi số hạng đều bằng số hạng đứng ngay trước nó cộng với một số không đổi $d$. Số $d$ được gọi là công sai của cấp số cộng.
- 2. Cấp số cộng $(u_n)$ với công sai $d$ được cho bởi hệ thức truy hồi
$$
u_n = u_{n-1} + d \text{ với } n \ge 2.
$$

- 3. Nếu cấp số cộng $(u_n)$ có số hạng đâu $u_1$ và công sai $d$ thì số hạng tổng quát $u_n$ của nó được xác định theo công thức
$$
u_n = u_1 + (n - 1)d.
$$

- 4. Cho cấp số cộng $(u_n)$ với công sai $d$. Đặt $S_n = u_1 + u_2 + \dots + u_n$. Khi đó
$$
S_n = \frac{n}{2}[2u_1 + (n - 1)d] = \frac{n(u_1 + u_n)}{2}.
$$

## B. VÍ DỤ

## Ví dụ 1. (Nhận biết cấp số cộng)

Chứng tỏ rằng dãy số $(u_n)$ với $u_n = 4 - n$ là một cấp số cộng. Tìm số hạng đâu và công sai của nó.
---
*35*

