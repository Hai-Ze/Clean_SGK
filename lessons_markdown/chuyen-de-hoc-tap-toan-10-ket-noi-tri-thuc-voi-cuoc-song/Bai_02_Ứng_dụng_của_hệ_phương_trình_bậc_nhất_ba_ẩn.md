# Bai 02 Ứng dụng của hệ phương trình bậc nhất ba ẩn

================================================================================

BÀI TẬP
1.1. Hệ nào dưới đây là hệ phương trình bậc nhất ba ẩn? Kiểm tra xem bộ số (2; 0; -1) có phải là nghiệm của hệ phương trình bậc nhất ba ẩn đó không.
$$
\text{a)} \begin{cases} x - 2z = 4 \\ 2x + y - z = 5 \\ -3x + 2y = -6; \end{cases}
$$

$$
\text{b)} \begin{cases} x - 2y + 3z = 7 \\ 2x - y^2 + z = 2 \\ x + 2y = -1. \end{cases}
$$

1.2.a) các hệ phương trình sau:
$$
\text{a)} \begin{cases} 2x - y - z = 20 \\ x + y = -5 \\ x = 10; \end{cases}
$$

$$
\text{b)} \begin{cases} x - y - 3z = 20 \\ x - z = 3 \\ x + 3z = -7. \end{cases}
$$

1.3. a) các hệ phương trình sau bằng phương pháp Gauss:
$$
\text{a)} \begin{cases} 2x - y - z = 2 \\ x + y = 3 \\ x - y + z = 2; \end{cases}
$$

$$
\text{b)} \begin{cases} 3x - y - z = 2 \\ x + 2y + z = 5 \\ -x + y = 2; \end{cases}
$$

$$
\text{c)} \begin{cases} x - 3y - z = -6 \\ 2x - y + 2z = 6 \\ 4x - 7y = -6; \end{cases}
$$

$$
\text{d)} \begin{cases} x - 3y - z = -6 \\ 2x - y + 2z = 6 \\ 4x - 7y = 3; \end{cases}
$$

$$
\text{e)} \begin{cases} 3x - y - 7z = 2 \\ 4x - y + z = 11 \\ -5x - y - 9z = -22; \end{cases}
$$

$$
\text{f)} \begin{cases} 2x - 3y - 4z = -2 \\ 5x - y - 2z = 3 \\ 7x - 4y - 6z = 1. \end{cases}
$$

Kiểm tra lại kết quả tìm được bằng cách sử dụng máy tính cầm tay.
1.4. Ba người cùng làm việc cho một công ty với vị trí lần lượt là quản lí kho, quản lí văn phòng và tài xế xe tải. Tổng tiền lương hằng năm của người quản lí kho và người quản lí văn phòng là 164 triệu đồng, còn của người quản lí kho và tài xế xe tải là 156 triệu đồng. Mối năm, người quản lí kho lĩnh lương nhiều hơn tài xế xe tải 8 triệu đồng. Hỏi lương hằng năm của mỗi người là bao nhiêu?
1.5. Năm ngoái, người ta có thể mua ba mẫu xe ôtô của ba hăng X, Y, Z với tổng số tiền là 2,8 tỉ đồng. Năm nay, do lạm phát, để mua ba chiếc xe đó cần 3,018 tỉ đồng. Giá xe ôtô của hăng X tăng 8%, của hăng Y tăng 5% và của hăng Z tăng 12%. Nếu trong năm ngoái giá chiếc xe của hăng Y thấp hơn 200 triệu đồng so với giá chiếc xe của hăng X thì giá của mỗi chiếc xe trong năm ngoái là bao nhiêu?
1.6. Cho hệ ba phương trình bậc nhất ba ẩn sau
$$
\begin{cases} a_1x + b_1y + c_1z = d_1 \\ a_2x + b_2y + c_2z = d_2 \\ a_3x + b_3y + c_3z = d_3. \end{cases}
$$

a) Giả sử $(x_0; y_0; z_0)$ và $(x_1; y_1; z_1)$ là hai nghiệm phân biệt của hệ phương trình trên.
Chứng minh rằng $\left( \frac{x_0 + x_1}{2}; \frac{y_0 + y_1}{2}; \frac{z_0 + z_1}{2} \right)$ cũng là một nghiệm của hệ.
b) Sử dụng kết quả của câu a) chứng minh rằng, nếu hệ phương trình bậc nhất ba ẩn có hai nghiệm phân biệt thì nó sẽ có vô số nghiệm.
---
*14*

Bài 2 ỨNG DỤNG CỦA HỆ PHƯƠNG TRÌNH BẬC NHẤT BA ẤN
## Thuật ngữ

- Hàm cung
- Hàm cầu
- Cân bằng cung – cầu
## Kiến thức, kĩ năng

- Vận dụng hệ phương trình bậc nhất ba ẩn vào giải một số bài toán vật lí, hoá học và sinh học.
- Vận dụng hệ phương trình bậc nhất ba ẩn để giải quyết một số vấn đề thực tiễn cuộc sống.
Hệ phương trình bậc nhất ba ẩn được vận dụng để giải quyết rất nhiều bài toán khác nhau. Trong bài này ta sẽ gặp một số ví dụ vận dụng như vậy trong các lĩnh vực vật lí, hoá học, sinh học, kinh tế học, ... chúng ta cũng sẽ được làm quen với một số dạng toán giải bằng cách lập hệ phương trình bậc nhất ba ẩn.
## 1. GIẢI MỘT SỐ BÀI TOÁN VẬT LÍ, HOÁ HỌC VÀ SINH HỌC

### ỨNG DỤNG TRONG SINH HỌC

Trong sinh học có nhiều bài toán dẫn đến việc giải hệ phương trình bậc nhất nhiều ẩn. Dưới đây giới thiệu hai ví dụ đơn giản trong ngành chăn nuôi và ngành sinh thái.
Bài toán sản xuất gà giống. Trong trang trại sản xuất gà giống, việc lựa chọn tỉ lệ giữa gà trống và gà mái rất quan trọng. Nếu quá nhiều gà trống thì không hiệu quả kinh tế, nếu ít gà trống quá thì ảnh hưởng đến hiệu quả sản xuất gà giống. Các nghiên cứu chỉ ra rằng tỉ lệ giữa gà trống và gà mái để sản xuất gà giống hiệu quả nhất là 1:10,5. Một đàn gà trưởng thành có tổng số 3 000 con, trong đó tỉ lệ giữa gà trống và gà mái là 5:3. Cần chuyển bao nhiêu gà trống cho mục đích nuôi lấy thịt để hiệu quả cao nhất?
> *Trang trại sản xuất gà giống*

H01. Gọi số gà trống trong đàn gà là $x$, số gà mái trong đàn gà là $y$, số gà trống cần chuyển sang mục đích nuôi lấy thịt là $z$.
- a) Điều kiện của $x$, $y$ và $z$ là gì?
- b) Từ giả thiết của bài toán, hãy tìm ba phương trình bậc nhất ràng buộc $x$, $y$ và $z$, từ đó có một hệ phương trình bậc nhất ba ẩn.
- c) Giải hệ phương trình bậc nhất thu được. Từ đó đưa ra câu trả lời cho bài toán.
---
*15*

Để giải bài toán bằng cách lập hệ phương trình, ta tiến hành theo ba bước sau:
Bước 1. Lập hệ phương trình:
- Chọn ẩn và đặt điều kiện cho ẩn;
- Biểu diễn các đại lượng chưa biết theo các ẩn và các đại lượng đã biết;
- Lập các phương trình biểu thị mối quan hệ giữa các đại lượng.
Bước 2. Giải hệ phương trình nói trên.
Bước 3. Kiểm tra xem trong các nghiệm của hệ phương trình, nghiệm nào thích hợp với bài toán và kết luận.
Việc giải nhiều bài toán trong thực tiễn dẫn đến phải đặt ẩn và giải hệ phương trình. Cách làm như vậy gọi là giải bài toán bằng cách lập hệ phương trình.
> *Rùng ngập mặn ở Thái Bình*

Ví dụ 1. Một khu rừng ngập mặn có diện tích là 1 ha. Bằng kĩ thuật viễn thám, người ta ước lượng sinh khối trên mặt đất của rừng này là 87,2 tấn/ha. Người ta đếm được trong các ô tiêu chuẩn 100 m² có tổng số 161 cây, trong đó số cây bần bằng 15% tổng số cây mắm và cây được. Khối lượng trung bình của một cây bần là 10 kg, cây được là 5 kg và cây mắm là 1 kg. Hãy tính sinh khối của từng loài trên 1 ha rừng.
Giải
$$
Đổi: 87,2 \text{ tấn} = 87\,200 \text{ kg}; 1 \text{ ha} = 10\,000 \text{ m}^2.
$$

Gọi $x, y, z$ theo thứ tự là số cây bần, cây được và cây mắm trong 1 ha rừng ngập mặn nói trên.
100 m² có tổng số 161 cây nên 10 000 m² có số cây là
$$
161 \cdot \frac{10\,000}{100} = 16\,100.
$$

$$
\text{Do đó } x + y + z = 16\,100.
$$

Số cây bần bằng 15% tổng số cây mắm và cây được nên ta có
$$
x = \frac{15}{100}(y + z) \text{ hay } 20x - 3y - 3z = 0.
$$

Khối lượng trung bình cây bần là 10 kg, cây được là 5 kg và cây mắm là 1 kg nên ta có
$$
10x + 5y + z = 87\,200.
$$

Vậy theo bài ra ta có hệ phương trình
$$
\begin{cases} x + y + z = 16\,100 \\ 20x - 3y - 3z = 0 \\ 10x + 5y + z = 87\,200. \end{cases}
$$

Dùng máy tính cầm tay giải hệ ta được $x = 2\,100, y = 13\,050, z = 950$.
Vậy sinh khối bần là $10x = 21\,000 \text{ kg/ha} = 21 \text{ tấn/ha}$; sinh khối được là $5y = 65\,250 \text{ kg/ha} = 62,25 \text{ tấn/ha}$; và sinh khối mắm là $z = 950 \text{ kg/ha} = 0,95 \text{ tấn/ha}$.
Sinh khối (còn gọi là sinh khối loài) là tổng trọng lượng của sinh vật sống trong sinh quyền hoặc số lượng sinh vật sống trên một đơn vị diện tích.
(Theo SGK Sinh học 12, Nhà xuất bản Giáo dục Việt Nam, 2017)
---
*16*

## ỨNG DỤNG TRONG HOÁ HỌC

Ứng dụng đơn giản nhất của hệ phương trình bậc nhất trong môn Hoá học là để cân bằng phương trình phản ứng hoá học. Các hệ phương trình trong trường hợp này thường có vô số nghiệm và người ta thường chọn nghiệm nguyên dương nhỏ nhất. Đầu tiên ta xét phản ứng giữa khí hydrogen tác dụng với oxygen ở nhiệt độ cao để tạo thành nước.
Ví dụ 2. Cân bằng phương trình phản ứng hoá học $H_2 + O_2 \xrightarrow{t^\circ} H_2O$.
Giải
Giả sử $x, y, z$ là ba số nguyên dương thoả mãn cân bằng phản ứng
$$
xH_2 + yO_2 \xrightarrow{t^\circ} zH_2O.
$$

Vì số nguyên tử hydrogen và oxygen ở hai vế phải bằng nhau nên ta có hệ
$$
\begin{cases} 2x = 2z \\ 2y = z \end{cases} \Leftrightarrow x = z = 2y.
$$

Về mặt toán học, hệ này có vô số nghiệm, tuy nhiên người ta thường chọn bộ nghiệm nguyên dương nhỏ nhất. Cụ thể chọn $y = 1$ ta được $x = z = 2$. Từ đó ta được phương trình cân bằng
$$
2H_2 + O_2 \xrightarrow{t^\circ} 2H_2O.
$$

Ta xét một phản ứng nữa rất quan trọng trong hoá sinh là phản ứng quang hợp, tức là quá trình thu nhận và chuyển hoá năng lượng ánh sáng mặt trời của thực vật tạo ra hợp chất hữu cơ (glucose) làm nguồn thức ăn cho hầu hết sinh vật trên Trái Đất.
Ví dụ 3. Cân bằng phương trình phản ứng quang hợp (dưới điều kiện ánh sáng và chất diệp lục):
$$
CO_2 + H_2O \rightarrow C_6H_{12}O_6 + O_2.
$$

Giải
Giả sử $x, y, z, t$ là bốn số nguyên dương thoả mãn cân bằng phản ứng
$$
xCO_2 + yH_2O \rightarrow zC_6H_{12}O_6 + tO_2.
$$

Vì số nguyên tử carbon, hydrogen và oxygen ở hai vế phải bằng nhau nên ta có hệ
$$
\begin{cases} x = 6z \\ 2y = 12z \\ 2x + y = 6z + 2t \end{cases} \Leftrightarrow \begin{cases} \frac{x}{t} = 6\frac{z}{t} \\ \frac{y}{t} = 6\frac{z}{t} \\ 2\frac{x}{t} + \frac{y}{t} = 6\frac{z}{t} + 2. \end{cases}
$$

Đặt $X = \frac{x}{t}, Y = \frac{y}{t}, Z = \frac{z}{t}$, ta được hệ phương trình bậc nhất ba ẩn
$$
\begin{cases} X = 6Z \\ Y = 6Z \\ 2X + Y = 6Z + 2 \end{cases} \text{ hay } \begin{cases} X - 6Z = 0 \\ Y - 6Z = 0 \\ 2X + Y - 6Z = 2. \end{cases}
$$

Quang hợp là quá trình thu nhận và chuyển hoá năng lượng ánh sáng mặt trời của thực vật, tạo và một số vi�uẩn để tạo ra hợp chất hữu cơ (đường glucose) phục vụ bản thân cũng như làm nguồn thức ăn cho hầu hết các sinh vật trên Trái Đất.
(Theo SGK Sinh học 11, Nhà xuất bản Giáo dục Việt Nam, 2017)
---
*17*

Dùng máy tính cầm tay giải hệ sau cùng, ta được $X = 1, Y = 1, Z = \frac{1}{6}$. Từ đây suy ra $x = y = t = 6z$.
Chọn $z = 1$ ta được $x = y = t = 6$. Từ đó ta được phương trình cân bằng
$$
6\text{CO}_2 + 6\text{H}_2\text{O} \xrightarrow{\text{ánh sáng}} \text{C}_6\text{H}_{12}\text{O}_6 + 6\text{O}_2.
$$

## ỨNG DỤNG TRONG VẬT LÍ

Nhiều bài toán tính điện trở, cường độ dòng điện trong Điện học; tính vận tốc, gia tốc trong Cơ học cũng dẫn đến giải hệ phương trình bậc nhất.
- Ví dụ 4. (Bài toán tính cường độ dòng điện) Cho đoạn mạch như Hình 1.1. Biết $R_1 = 25 \Omega, R_2 = 36 \Omega, R_3 = 45 \Omega$ và hiệu điện thế giữa hai đâu đoạn mạch $U = 60 \text{ V}$. Gọi $I_1$ là cường độ dòng điện của mạch chính, $I_2$ và $I_3$ là cường độ dòng điện mạch rẻ. Tính $I_1, I_2$ và $I_3$.
> *Hình 1.1*

Giải
Từ sơ đồ mạch điện, ta thấy $I_1, I_2$ và $I_3$ là nghiệm của hệ phương trình
$$
\begin{cases} I_1 - I_2 - I_3 = 0 \\ R_1I_1 + R_2I_2 = U \quad \text{hay} \\ R_2I_2 - R_3I_3 = 0 \end{cases} \quad \begin{cases} I_1 - I_2 - I_3 = 0 \\ 25I_1 + 36I_2 = 60 \\ 36I_2 - 45I_3 = 0. \end{cases}
$$

Dùng máy tính cầm tay giải hệ, ta được $I_1 = \frac{4}{3} \text{ A}, I_2 = \frac{20}{27} \text{ A}$ và $I_3 = \frac{16}{27} \text{ A}$.
- Luyện set 1. Cân bằng phương trình phản ứng hoá học đốt cháy octane trong oxygen
$$
\text{C}_8\text{H}_{18} + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}.
$$

## 2. GIẢI BÀI TOÁN CÂN BĂNG CUNG – CẦU

Các nhà kinh tế học đã chỉ ra rằng, giá cả của một mặt hàng bán trên thị trường phụ thuộc vào ba yếu tố chính. Thứ nhất, phụ thuộc vào giá trị của bản thân hàng hoá đó. Thứ hai, phụ thuộc vào giá trị đồng tiền. Thứ ba, phụ thuộc vào quan hệ cung và cầu về mặt hàng đó.
Trong thị trường nhiều mặt hàng, giá cả của mặt hàng này có ảnh hưởng tới giá cả của mặt hàng khác và giá cả của hàng hoá có ảnh hưởng đến lượng cung và lượng cầu của thị trường. Khi phân tích hoạt động của thị trường hàng hoá, các nhà kinh tế học sử dụng hàm cung và hàm cầu để biểu thị sự phụ thuộc của lượng cung và lượng cầu vào giá cả hàng hoá. Người ta thường phải giải bài toán cân bằng giữa cung và cầu. Vấn đề này thường dẫn đến việc giải hệ phương trình bậc nhất nhiều ẩn.
Để đơn giản, ta xét thị trường thực phẩm gồm ba loại mặt hàng là thị lợn, thị bò và thị gà. Khi thị lợn đắt, thị bò và thị gà rẻ thì người tiêu dùng có xu hướng giảm mua thị lợn, tăng mua thị bò và thị gà.
- H02. Kí hiệu $x, y, z$ lần lượt là giá của 1 kg thị lợn, 1 kg thị bò và 1 kg thị gà, ở đây $x, y, z > 0$ và đơn vị là nghìn đồng. Kí hiệu:
---
*18*

$Q_{s_1}$ là lượng thịt lợn mà người bán chấp thuận bán với giá $x$.
$Q_{s_2}$ là lượng thịt bò mà người bán chấp thuận bán với giá $y$.
$Q_{s_3}$ là lượng thịt gà mà người bán chấp thuận bán với giá $z$.
$Q_{d_1}$ là lượng thịt lợn mà người mua chấp thuận mua với giá $x$.
$Q_{d_2}$ là lượng thịt bò mà người mua chấp thuận mua với giá $y$.
$Q_{d_3}$ là lượng thịt gà mà người mua chấp thuận mua với giá $z$.
- a) Mức giá thịt lợn $x$, thịt bò $y$ và thịt gà $z$ phải thoả mãn điều kiện gì để người bán và người mua cùng hài lòng, tức là mức giá hợp lí nhất?
- b) Viết hệ phương trình ràng buộc giữa $x, y, z$ để người bán và người mua cùng hài lòng.
Trong kinh tế học người ta gọi:
- Các hàm $Q_{s_1}, Q_{s_2}$ và $Q_{s_3}$ phụ thuộc vào ba biến giá $x, y, z$ là hàm cung (supply function);
- Các hàm $Q_{d_1}, Q_{d_2}$ và $Q_{d_3}$ phụ thuộc vào ba biến giá $x, y, z$ là hàm cầu (demand function);
- Hệ phương trình $\begin{cases} Q_{s_1} = Q_{d_1} \\ Q_{s_2} = Q_{d_2} \\ Q_{s_3} = Q_{d_3} \end{cases}$ gọi là hệ phương trình cân bằng cung – cầu.
## Ví dụ 5. Cho biết:

<table><tr><td>Hàm cung thịt lợn là $Q_{s_1} = -120 + 2x$</td><td>Hàm cầu thịt lợn là $Q_{d_1} = 190 - 3x + y - z$</td></tr><tr><td>Hàm cung thịt bò là $Q_{s_2} = -200 + 2y$</td><td>Hàm cầu thịt bò là $Q_{d_2} = 440 + 2x - y - z$</td></tr><tr><td>Hàm cung thịt gà là $Q_{s_3} = -210 + 3z$</td><td>Hàm cầu thịt gà là $Q_{d_3} = 260 - x - 2y + 4z$</td></tr></table>
Hãy giải hệ phương trình cân bằng cung – cầu.
Giải
$$
\text{Hệ phương trình cân bằng cung – cầu là } \begin{cases} -120 + 2x = 190 - 3x + y - z \\ -200 + 2y = 440 + 2x - y - z \\ -210 + 3z = 260 - x - 2y + 4z. \end{cases}
$$

$$
\text{Thu gọn ta được hệ phương trình } \begin{cases} 5x - y + z = 310 \\ 2x - 3y - z = -640 \\ x + 2y - z = 470. \end{cases}
$$

Dùng máy tính cầm tay giải hệ, ta được $x = 90, y = 240, z = 100$.
Vậy giá thịt lợn 90 nghìn đồng/kg, thịt bò 240 nghìn đồng/kg và thịt gà 100 nghìn đồng/kg là giá bán hợp lí nhất.
Chú ý. Trong thực tế, thị trường hàng hoá rất�phức tap vì có nhiều mặt hàng. Khi đó, hệ phương trình cân bằng cung – cầu là một hệ phương trình nhiều ẩn, nhiều phương trình và do đó rất khó giải. Ngoài ra, giá cả của hàng hoá còn phụ thuộc vào nhiều yếu tố khác nữa, không phải chỉ là quan hệ cung – cầu.
---
*19*

- Luyên tập 2. Xét thị trường gồm ba mặt hàng là cua, tôm và cá. Kí hiệu $x, y, z$ lần lượt là giá 1 kg cua, 1 kg tôm và 1 kg cá (đơn vị nghìn đồng). Kí hiệu $Q_{s_1}, Q_{s_2}$ và $Q_{s_3}$ là lượng cua, tôm và cá mà người bán bằng lòng bán với giá $x, y$ và $z$. Kí hiệu $Q_{d_1}, Q_{d_2}$ và $Q_{d_3}$ tương ứng là lượng cua, tôm và cá mà người mua bằng lòng mua với giá $x, y$ và $z$. Cụ thể các hàm này được cho bởi
$$
Q_{s_1} = -300 + x; \quad Q_{d_1} = 1300 - 3x + 4y - z;
$$

$$
Q_{s_2} = -450 + 3y; \quad Q_{d_2} = 1150 + 2x - 5y - z;
$$

$$
Q_{s_3} = -400 + 2z; \quad Q_{d_3} = 900 - 2x - 3y + 4z.
$$

Tìm mức giá cua, tôm và cá mà người bán và người mua cùng.
## BÀI TẬP

1.7. Cho hàm cung và hàm cầu của ba mặt hàng như sau:
$$
Q_{s_1} = -4 + x; \quad Q_{d_1} = 70 - x - 2y - 6z;
$$

$$
Q_{s_2} = -3 + y; \quad Q_{d_2} = 76 - 3x - y - 4z;
$$

$$
Q_{s_3} = -6 + 3z; \quad Q_{d_3} = 70 - 2x - 3y - 2z.
$$

Hãy xác định giá cân bằng cung – cầu của ba mặt hàng.
1.8. Em Hà so sánh tuổi của mình với fig Mai và anh Nam. Tuổi của anh Nam cấp ba lần tuổi của em Hà. Cách đây bây năm tuổi của fig Mai bằng half số tuổi của anh Nam. Ba năm nữa tuổi của anh Nam bằng tổng số tuổi của fig Mai và em Hà. Hỏi tuổi của mỗi người là bao nhiêu?
1.9. Bác Việt có 330 740 nghìn đồng, bác chia số tiền này thành ba phần và bring đâu tư vào ba hình thức: Part nhất bác đâu tư vào chứng khoán với lãi thu được 4% một năm; phần thứ hai bác mua vàng thu lãi 5% một năm và phần thứ ba bác gửi tiết kiêm với lãi suất 6% một năm. Sau một năm, kể cả gốc và lãi bác thu được ba món tiền bằng nhau. Hỏi tổng số tiền cả gốc và lãi bác thu được sau một năm là bao nhiêu?
1.10. Một tuyến cáp treo có ba loại vé sau đây: vé đi lên giá 250 nghìn đồng; vé đi xuống giá 200 nghìn đồng và vé hai chiều giá 400 nghìn đồng. Một ngày nhà ga cáp treo thu được tổng số tiền là 251 triệu đồng. Tìm số vé bán ra mỗi loại, biết rằng nhân viên quản lí cáp treo đếm được 680 lượt người đi lên và 520 lượt người đi xuống.
1.11. Ba lớp 10A, 10B, 10C của một trường trung học phổ thông gồm 128 em cùng tham gia lao động trồng cây. Tính trung bình, mỗi em lớp 10A trồng được 3 cây xoan và 4 cây bạch đàn; mỗi em lớp 10B trồng được 2 cây xoan và 5 cây bạch đàn; mỗi em lớp 10C trồng được 6 cây xoan. Cả ba lớp trồng được tổng cộng 476 cây xoan và 375 cây bạch đàn. Hỏi mỗi lớp có bao nhiêu em?
1.12. Cân bằng phương trình phản ứng hoá học đốt cháy methane trong oxygen
$$
CH_4 + O_2 \rightarrow CO_2 + H_2O.
$$

1.13. Cho đoạn mạch như Hình 1.2. Gọi $I$ là cường độ dòng điện của mạch chính, $I_1, I_2$ và $I_3$ là cường độ dòng điện mạch rẻ. Cho biết $R_1 = 6 \Omega, R_2 = 8 \Omega, I = 3 A$ và $I_3 = 2 A$. Tính điện trở $R_3$ và hiệu điện thế $U$ giữa hai đâu đoạn mạch.
---
*20*

> *Hình 1.2*

1.14. Mỗi giai đoạn phát triển của thực vật cần phân bón với tỉ lệ N, P, K nhất định. Bác An làm vường muốn bón phân cho một cây cảnh có tỉ lệ N : P : K cân bằng nhau. Bác An có ba bao phân bón:
Bao 1 có tỉ lệ N : P : K là 12 : 7 : 12.
Bao 2 có tỉ lệ N : P : K là 6 : 30 : 25.
Bao 3 có tỉ lệ N : P : K là 30 : 16 : 11.
Hỏi phải trộn ba loại phân bón trên với tỉ lệ bao nhiêu để có hỗn hợp phân bón với tỉ lệ N : P : K là 15 : 15 : 15?
Chú ý rằng trên mỗi bao phân người ta thường viết một tỉ lệ N : P : K nhất định. Chẳng hạn trên bao phân 1 ghi tỉ lệ N : P : K là 12 : 7 : 12 nghĩa là hàm lượng đạm N (nitơ) chiếm 12%, lân P (tức là $P_2O_5$) chiếm 7% và kali K (tức là $K_2O$) chiếm 12%, còn các loại khác chiếm $100\% - (12\% + 7\% + 12\%) = 69\%$.
## Em có biết?

Wassily Leontief (1906 – 1999) là nhà kinh tế học người Mĩ, gốc Nga. Ông đã đóng góp một số lí thuyết sâu sắc cho kinh tế học, trong đó mô hình kinh tế Leontief đưa ông đến với giải thưởng Nobel năm 1973. Mô hình kinh tế Leontief biểu thị sự phụ thuộc giữa các ngành sản xuất trong một nền kinh tế bởi một hệ phương trình bậc nhất: Xét một nền kinh tế gồm $n$ ngành sản xuất hàng hoá $N_1, N_2, ..., N_n$. Để sản xuất, mỗi ngành cần tiêu thụ hàng hoá của bản thân ngành mình và các ngành khác của nền kinh tế đó. Giả sử để sản xuất ra một đơn vị hàng hoá, ngành $N_j$ cần tiêu thụ $a_{ij}$ đơn vị hàng hoá của ngành $N_i$ ($i, j \in \{1, 2, ..., n\}$). Vấn đề đặt ra là tính số đơn vị hàng hoá mà mỗi ngành trên cần sản xuất để sau tiêu thụ do sản xuất, ngành $N_i$ ($i \in \{1, ..., n\}$) có thể xuất ra ngoài nền kinh tế nói trên $b_i$ đơn vị hàng hoá.
> *Wassily Leontief (1906 – 1999)*

---
*21*

Gọi $x_1, \dots, x_n$ tương ứng là số đơn vị hàng hoá mà các ngành $N_1, \dots, N_n$ cần sản xuất. Để sản xuất $x_j$ đơn vị hàng hoá, ngành $N_j$ cần tiêu $a_{ij}x_j$ đơn vị hàng hoá của ngành $N_j$. Do đó, sau tiêu do sản xuất, số đơn vị hàng hoá ngành $N_j$ còn lại là $x_j - a_{j1}x_1 - \dots - a_{jn}x_n$.
Sau tiêu do sản xuất, ngành $N_j$ còn $b_j$ đơn vị hàng hoá nên ta có hệ phương trình (với $n$ ẩn là $x_1, \dots, x_n$):
$$
\begin{cases} x_1 - a_{11}x_1 - a_{12}x_2 - \dots - a_{1n}x_n = b_1 \\ \dots \\ x_n - a_{n1}x_1 - a_{n2}x_2 - \dots - a_{nn}x_n = b_n \end{cases} \quad \text{hay là} \quad \begin{cases} (1 - a_{11})x_1 - a_{12}x_2 - \dots - a_{1n}x_n = b_1 \\ \dots \\ -a_{n1}x_1 - a_{n2}x_2 - \dots + (1 - a_{nn})x_n = b_n. \end{cases}
$$

Trong trường hợp $n = 3$, hệ trên sẽ trở thành hệ phương trình bậc nhất ba ẩn.
Trong bài 1, em đã được học phương pháp Gauss để giải hệ ba phương trình bậc nhất ba ẩn. Phương pháp Gauss còn được áp dụng cho hệ phương trình bậc nhất $n$ ẩn, do đó hệ phương trình gắn với mô hình kinh tế Leontief là hoàn toàn có thể giải quyết được.
(Theo sách: Wassily Leontief (1986), Input-output Economics, Oxford University Press).
KẾT NỐI TRI THỨC VỚI CUỘC SỐNG
---
*22*

BÀI TẬP CUỐI CHUYÊN ĐỀ 1
1.15. Giải các hệ phương trình sau:
$$
\text{a)} \begin{cases} x + y + z = 6 \\ x + 2y + 3z = 14 \\ 3x - 2y - z = -4; \end{cases}
$$

$$
\text{b)} \begin{cases} 2x - 2y + z = 6 \\ 3x + 2y + 5z = 7 \\ 7x + 3y - 6z = 1; \end{cases}
$$

$$
\text{c)} \begin{cases} 2x + y - 6z = 1 \\ 3x + 2y - 5z = 5 \\ 7x + 4y - 17z = 7; \end{cases}
$$

$$
\text{d)} \begin{cases} 5x + 2y - 7z = 6 \\ 2x + 3y + 2z = 7 \\ 9x + 8y - 3z = 1. \end{cases}
$$

1.16. Tìm các số thực A, B và C thoả mãn
$$
\frac{1}{x^3 + 1} = \frac{A}{x + 1} + \frac{Bx + C}{x^2 - x + 1}.
$$

1.17. Tìm parabol $y = ax^2 + bx + c$ trong mỗi trường hợp sau:
a) Parabol đi qua ba điểm $A(2; -1)$, $B(4; 3)$ và $C(-1; 8)$;
b) Parabol nhận đường thẳng $x = \frac{5}{2}$ làm trục đối xứng và đi qua hai điểm $M(1; 0)$, $N(5; -4)$.
1.18. Trong mặt phẳng toạ độ, viết phương trình đường tròn đi qua ba điểm $A(0; 1)$, $B(2; 3)$ và $C(4; 1)$.
1.19. Một đoàn xe chở 255 tấnsigmao cho đồng bảo vùng bị lũ lụt. Đoàn xe có 36 chiếc gồm ba loại: xe chở 5 tấn, xe chở 7 tấn và xe chở 10 tấn. Biết rằng tổng số hai loại xe chở 5 tấn và chở 7 tấn nhiều gấp ba lần số xe chở 10 tấn. Hỏi mỗi loại xe có bao nhiêu chiếc?
1.20. Bác An là chủ cửa hàng kinh doanh cà phê cho những người sành cà phê. Bác có ba loại cà phê nổi tiếng của Việt Nam: Arabica, Robusta và Moka với giá bán lần lượt là 320 nghìn đồng/kg, 280 nghìn đồng/kg và 260 nghìn đồng/kg. Bác muốn trộn ba loại cà phê này để được một hỗn hợp cà phê, sau đó đóng thành các group 1 kg, bán với giá 300 nghìn đồng/kg và lượng cà phê Moka gấp đối lượng cà phê Robusta trong mỗi group. Hỏi bác cần trộn ba loại cà phê này theo tỉ lệ nào?
1.21. Bác Việt có 12 ha đất canh tác để trồng ba loại cây: ngô, khoai Tây và Đậu tương. Chi phí trồng 1 ha ngô là 4 triệu đồng, 1 ha khoai Tây là 3 triệu đồng và 1 ha Đậu tương là 4,5 triệu đồng. Do nhu cầu thị trường, bác đã trồng khoai Tây trên phần diện tích gấp đối diện tích trồng ngô. Tổng chi phí trồng ba loại cây trên là 45,25 triệu đồng. Hỏi diện tích trồng mỗi loại cây là bao nhiêu?
---
*23*

