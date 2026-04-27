# Bai 13 Các số đặc trưng đo xu thế trung tâm

================================================================================

## Giải

- a) Giá trị $999,985 \text{ kg/m}^3$ là số gần đúng cho khối lượng riêng của nước tinh khiết ở $4\,^{\circ}\text{C}$.
- b) Số đúng là $\bar{a} = 1000 \text{ kg/m}^3$, số gần đúng là $a = 999,985 \text{ kg/m}^3$. Do đó sai số tuyệt đối là $|a - \bar{a}| = 1000 - 999,985 = 0,015$.
- c) Chữ số ở hàng phần nghìn là 5 nên ta tăng chữ số ở hàng phần trăm lên 1 đơn vị, từ đó suy ra số quy tròn là $999,99 \text{ kg/m}^3$.
Ví dụ 2. Cho kết quả hai phép đo như sau:
- (1) Đo vận tốc trung bình của một chiếc xe ô tô chạy trên đường cao tốc cho kết quả là $100 \pm 5 \text{ km/h}$.
- (2) Đo vận tốc trung bình của một người đi bộ cho kết quả là $5 \pm 0,5 \text{ km/h}$.
- a) Đánh giá sai số tương đối của mỗi phép đo.
- b) Dựa vào sai số tương đối, phép đo nào chính xác hơn?
## Giải

- a) Đối với phép đo (1), ta có $a = 100$, $d = 5$ nên sai số tương đối là $\delta_1 \le \frac{5}{100} = 5\%$.
- Đối với phép đo (2), ta có $a = 5$, $d = 0,5$ nên sai số tương đối là $\delta_2 \le \frac{0,5}{5} = 10\%$.
- b) Dựa vào đánh giá sai số tương đối ở câu a, có thể kết luận phép đo (1) chính xác hơn phép đo (2).
## C - Vấn đề

5.1. Hãy xác định số đúng, số gần đúng trong các trường hợp sau:
- a) Kết quả 2 lần đo chiều cao định Phan-Xi-Păng như sau:
- Kết quả đo của người Pháp năm 1909 là 3 143 m;
- Kết quả đo của Cục đạc, Bản đồ và Thông tin địa lí Việt Nam ngày 26-6-2019 là 3 147,3 m.
(Theo Thông báo xã Việt Nam)
- b) Hai giá trị thể hiện chu vi của hình tròn trung tâm sân bóng đá 11 người với bán kính $9,15 \text{ m}$ là: $18,3\pi \text{ m}$ và $57,462 \text{ m}$.
5.2. Dùng thước đo có độ chia nhỏ nhất $1 \text{ cm}$ để đo chiều cao của một học sinh được giá trị là $163 \text{ cm}$. Đánh giá sai số tuyệt đối và sai số tương đối của phép đo này.
---
*73*

5.3. Biết $e$ là một số vô tỉ và $2,7182 < e < 2,7183$. Lấy $e \approx 2,71828$.
- a) Xác định số đúng, số gần đúng.
- b) Đánh giá sai số tuyệt đối và sai số tương đối của phép xấp xỉ này.
5.4. Sử dụng máy tính cầm tay tìm số gần đúng (làm tròn đến hàng phần nghìn) cho các số sau:
a) $1 + 2\sqrt{3}$;

b) $4\pi - 1$.

5.5. Thực hiện làm tròn số:
- a) 23 167 đến hàng trăm;
- b) 18,062 đến hàng phần trăm.
5.6. Thực hiện làm tròn các số gần đúng sau:
- a) Phép đo hiệu điện thế với kết quả là $120 \pm 7,5$ V;
- b) Phép đo gia tốc trọng trường với kết quả là $9,78 \pm 0,20$ m/s².
## BÀI 13

## CÁC SỐ ĐẠC TRƯNG ĐO XU THẾ TRUNG TÂM

## A - Kiến thức cần nhớ

- Các số đặc trưng đo xu thế trung tâm là các số cho ta biết thông tin về vị trí trung tâm của mẫu số liệu.
- Số trung bình của mẫu số liệu $x_1, x_2, \dots, x_n$, kí hiệu là $\bar{x}$ được tính bằng công
thức: $\bar{x} = \frac{x_1 + x_2 + \dots + x_n}{n}$.

- + Trong trường hợp mẫu số liệu cho dưới dạng bảng tần số thì số trung bình được tính theo công thức:
$$
\bar{x} = \frac{m_1x_1 + m_2x_2 + \dots + m_kx_k}{n},
$$

trong đó $m_k$ là tần số của giá trị $x_k$ và $n = m_1 + m_2 + \dots + m_k$.
- + Ý nghĩa: Số trung bình là giá trị trung bình cộng của các số trong mẫu số liệu, nó cho biết vị trí trung tâm của mẫu số liệu và có thể dùng để đại diện cho mẫu số liệu.
---
*74*

- Trung vị (kí hiệu là Me) là giá trị chia-interm so sánh, nghĩa là trong dãy số liệu được sắp xếp theo thứ tự tăng dẫn thì trung vị ở vị trí chính giữa.
- + Để tìm trung vị của một mẫu số liệu, ta thực hiện như sau:
- • Sắp xếp các giá trị trong mẫu số liệu theo thứ tự không giảm.
- • Nếu số giá trị của mẫu số liệu là số lẻ thì giá trị chính giữa của dãy là trung vị, còn nếu là số chẫn thì trung vị là trung bình cộng của hai giá trị chính giữa của dãy.
- + Ý nghĩa: Trung vị không bị ảnh hưởng bởi giá trị bất thường trong khi số trung bình bị ảnh hưởng bởi giá trị bất thường.
- Các điểm $Q_1, Q_2, Q_3$ chia dãy dữ liệu đã sắp xếp theo thứ tự không giảm thành bốn phần, mỗi phần đều chứa 25% giá trị được gọi là các *tứ phân vị*.
- Để tìm các tứ phân vị của mẫu số liệu có $n$ giá trị, ta làm như sau:
- + Sắp xếp mẫu số liệu theo thứ tự không giảm.
- + Tìm trung vị. Giá trị này là $Q_2$.
- + Tìm trung vị của half số liệu bên trái $Q_2$ (không bao gồm $Q_2$ nếu $n$ lẻ). Giá trị này là $Q_1$.
- + Tìm trung vị của half số liệu bên phải $Q_2$ (không bao gồm $Q_2$ nếu $n$ lẻ). Giá trị này là $Q_3$.
$Q_1$ được gọi là *tứ phân vị thứ nhất* hay *tứ phân vị dưới*, $Q_3$ được gọi là *tứ phân vị thứ ba* hay *tứ phân vị trên*, $Q_2$ chính là trung vị.
- Mốt của mẫu số liệu là giá trị hoặc những giá trị xuất hiện với tần số lớn nhất. Người ta thường dùng mốt để đo xu thế trung tâm của mẫu số liệu khi mẫu số liệu có nhiều giá trị trùng nhau. Mốt có thể không là duy nhất.
## B - Ví dụ

Ví dụ 1. Theo báo cáo của WTTC (World Travel and Tourism Council), mức tăng đóng góp của ngành du lịch cho GDP năm 2021 so với năm 2020 tại một số khu vực (đơn vị: %) như sau:
-42 -58 -41 -52 -50 -56 -37 -53 -45 -54.
- a) Tính số trung bình, trung vị của dãy số liệu trên.
- b)ý nghĩa các giá trị thu được.
###

$$
\text{a) Cỡ mẫu } n = 10. \text{ Số trung bình là: } \bar{x} = \frac{-42 + (-58) + \dots + (-54)}{10} = -48,8.
$$

---
*75*

Sắp xếp các giá trị trên theo thứ tự không giảm:
-58 -56 -54 -53 -52 -50 -45 -42 -41 -37.
Vì $n = 10$ là số chẫn nên trung vị là trung bình cộng của hai giá trị ở các vị trí thứ 5 và thứ 6:
$$
Me = \frac{-52 + (-50)}{2} = -51.
$$

- b) Về trung bình, mức đóng góp của ngành du lịch cho GDP năm 2021 giảm khoảng 48,8% so với mức đóng góp của ngành du lịch cho GDP năm 2020. Trung vị $Me = -51\%$ tức là có 50% số khu vực (5 khu vực) có mức giảm dưới 51% và có 50% số khu vực (5 khu vực) có mức giảm trên 51%.
**Ví dụ 2.** Tính các tức phân vị cho dữ liệu về diện tích đất (đơn vị: km²) của 266 quốc gia và vùng lãnh cho số liệu như sau:
$$
Q_1 = 20\,574,1; \quad Q_2 = 194\,690; \quad Q_3 = 1\,249\,825.
$$

(Theo World Bank)
- a) Có bao nhiêu quốc gia, vùng lãnh có diện tích đất lớn hơn 194 690 km²?
- b) Diện tích đất của Việt Nam khoảng 310 070 km² có thuộc nhóm 25% quốc gia và vùng lãnh có diện tích đất lớn nhất không?
## Giải

- a) Vì $Q_2 = 194\,690$ nên có 133 số quốc gia, vùng lãnh (50%) có diện tích đất lớn hơn 194 690 km².
- b) Do diện tích đất của Việt Nam nhỏ hơn $Q_3 = 1\,249\,825$ nên Việt Nam không thuộc nhóm 25% quốc gia và vùng lãnh có diện tích đất lớn nhất.
## C - Vấn đề

- 5.7. Để ước lượng xem trung bình cần thực hiện bao nhiêu lần gieo xúc xắc để xuất hiện mặt 6 chấm, một nhóm học sinh đã gieo xúc xắc và đếm số lần thực hiện cho đến khi xuất hiện mặt 6 chấm cho kết quả như sau:
8 5 7 10 4 6 7 5 7 6 4 5 5 7 6 5 4 2.
Tính số lần gieo trung bình để xuất hiện mặt 6 chấm.
- 5.8. Ati một lớp học chứng chỉ Tin học, nếu mức độ hoàn thành trung bình 5 bài kiểm tra của học viên lớn hơn hoặc bằng 85% thì học viên sẽ được giảm 30% học phí. An đã làm 4 bài kiểm tra với kết quả là 94%, 82%, 78%, 80%. Hỏi bài cuối cùng An cần đạt được ít nhất bao nhiêu phần trăm để được giảm 30% học phí?
---
*76*

