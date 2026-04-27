# Bai 25 Nhị thức Newton

================================================================================

**Ví dụ 2.** Cửa hàng kem có các vị va ni, số cô la, dâu, trà xanh, cà phê, chuối, sầu riêng. Lan muốn mua một cốc kem có hai vị khác nhau. Hỏi Lan có bao nhiêu cách chọn?
**Giải**
Có 7 loại kem khác nhau. Lan muốn chọn 2 loại từ 7 loại kem đó. Do đó, số cách chọn là
$$
C_7^2 = \frac{7 \cdot 6}{2} = 21 \text{ (cách).}
$$

## C – Vấn đề

- 8.5. Có bao nhiêu cách xếp 6 lá thư khác nhau vào 6 chiếc phong bì khác nhau (mối lá thư vào trong một phong bì)?
- 8.6. Có 12 thí sinh tham gia một cuộc thi âm nhạc. Hỏi có bao nhiêu cách trao ba giải cao nhất:est, Nhì và Ba của cuộc thi cho các thí sinh?
- 8.7. Minh có 4 vé xem bóng đá và muốn mời thêm các bạn đi xem cùng. Nhưng Minh có tới 6 người bạn thích bóng đá. Hỏi Minh có bao nhiêu cách mời 3 bạn để đi xem bóng đá cùng mình?
- 8.8. Ông An quyết định sơn ngồi nhà 4 tầng mới xây của mình bằng gam màu xanh. Hăng sơn mà ông An chọn có gam màu xanh với 10 màu xanh có mức độ đâm nhạt khác nhau.
a) Ông An có bao nhiêu cách sơn nhà sao cho 2 tầng khác nhau có màu khác nhau?
b) Sau khi tham khảo ý kiến của mọi người, ông điều chỉnh ý định ban đâu và bây giờ muốn các tầng sơn màu nhạt dần từ thấp lên cao. Số cách sơn nhà theo yêu cầu mới là bao nhiêu?
- 8.9. Một nhóm hành khách, gồm 2 nam và 3 nữ, lên một chiếc xe buýt. Trên xe có 10 ghế trống, trong đó có 5 ghế cạnh cửa sổ.
a) Hỏi họ bao nhiêu cách ngồi?
b) Các hành khách nữ mong muốn ngồi cạnh cửa sổ. Hỏi số cách ngồi của họ là bao nhiêu?
- 8.10. Để chuẩn bị cho buổi biểu diễn, 3 anh hề phải chọn trang phục biểu diễn cho mình gồm mũ, tóc giả, mũi và quần áo. Đoàn xidec có 10 chi� mũ, 6 bộ tóc giả, 5 cái mũi hề và 8 bộ quần áo hề. Hỏi các anh hề có bao nhiêu cách chọn trang phục biểu diễn?
- 8.11. Trong các số tự nhiên từ 1 đến 999 999, có bao nhiêu số chứa đúng một chữ số 1 và đúng một chữ số 2?
- 8.12. a) Có bao nhiêu cách sắp xếp các chữ cái của từ "KHIÊNG" thành một dãy kí tự gồm 6 chữ cái khác nhau (có thể là vô nghĩa)?
b) cùng câu hỏi như a) nhưng yêu cầu hai chữ cái đâu tiên là các phụ âm?
c) Giống câu hỏi a) nhưng yêu cầu các phụ âm phải đứng liên tiếp với nhau.
---
*55*

BÀI 25
## # NHỊ THỨC NEWTON

## A – Kiến thức cần nhớ

Các công thức khai triển nhị thức Newton cho $(a + b)^4$ và $(a + b)^5$:
$$
\begin{aligned} (a + b)^4 &= C_4^0 a^4 + C_4^1 a^3 b + C_4^2 a^2 b^2 + C_4^3 a b^3 + C_4^4 b^4 \\ &= a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4; \end{aligned}
$$

$$
\begin{aligned} (a + b)^5 &= C_5^0 a^5 + C_5^1 a^4 b + C_5^2 a^3 b^2 + C_5^3 a^2 b^3 + C_5^4 a b^4 + C_5^5 b^5 \\ &= a^5 + 5a^4b + 10a^3b^2 + 10a^2b^3 + 5ab^4 + b^5. \end{aligned}
$$

## B – Ví dụ

Ví dụ 1. Khai triển $(x + 3)^4$.
Giải
Áp dụng công thức khai triển của $(a + b)^4$ với $a = x$, $b = 3$, ta có
$$
\begin{aligned} (x + 3)^4 &= x^4 + 4x^3 \cdot 3 + 6x^2 \cdot 3^2 + 4x \cdot 3^3 + 3^4 \\ &= x^4 + 12x^3 + 54x^2 + 108x + 81. \end{aligned}
$$

Ví dụ 2. Hãy sử dụng ba hạng tử đâu tiên trong khai triển của $(3 - 0,02)^5$ để tính giá trị gần đúng của $2,98^5$. Xác định sai số tuyệt đối của giá trị gần đúng nhận được.
Giải
Ta có $2,98^5 = (3 - 0,02)^5$.
Sử dụng công thức khai triển $(a + b)^5$, áp dụng cho $a = 3$, $b = -0,02$, ta thu được:
$$
\begin{aligned} 2,98^5 &= (3 - 0,02)^5 = 3^5 + 5 \cdot 3^4 \cdot (-0,02) + 10 \cdot 3^3 \cdot (-0,02)^2 + \dots \\ &= 243 - 405 \cdot 0,02 + 270 \cdot 0,0004 + \dots \\ &= 243 - 8,1 + 0,108 + \dots \\ &\approx 235,008. \end{aligned}
$$

Bằng máy tính, ta kiểm tra được rằng giá trị đúng là 235,0072823968. Như vậy, sai số tuyệt đối của giá trị gần đúng nhận được trên đây là
$$
|235,0072823968 - 235,008| = 0,0007176032.
$$

---
*56*

## C – Biosap

- 8.13. Khai triển các đa thức
a) $(x - 2)^4$;

b) $(x + 2)^5$;

c) $(2x + 3y)^4$;

d) $(2x - y)^5$.

- 8.14. Trong khai triển của $(5x - 2)^5$, số của $x$ được sắp xếp theo luỹ thua tăng dẫn, hãy tìm hạng tử thứ hai.
- 8.15. Hãy sử dụng ba số hạng đâu tiên trong khai triển của $(1 + 0,03)^4$ để tính giá trị gần đúng của $1,03^4$. Xác định sai số tuyệt đối.
- 8.16. Xác định hạng tử không chứa $x$ trong khai triển của $\left(x + \frac{2}{x}\right)^4$.
- 8.17. Khai triển $\left(z^2 + 1 + \frac{1}{z}\right)^4$.
KẾT NỐI TRI THỨC VỚI CUỘC SỐNG
---
*57*

BÀI TẬP CUỐI CHƯƠNG VIII
## A – Trắc nghiệm

- 8.18. Có 5 nhà xe vận chuyển hành khách giữa Hà Nội và Hải Phòng. Số cách để một người đi từ Hà Nội tới Hải Phòng rồi sau đó quay lại Hà Nội bằng hai nhà xe khác nhau là
- A. 5.
- B. 10.
- C. 15.
- D. 20.
- 8.19. Số các số tự nhiên ch có ba chữ số, các chữ số đối một khác nhau, được tạo thành từ các chữ số 1; 2; 3; 4; 5; 6; 7; 8; 9 là
- A. 224.
- B. 280.
- C. 324.
- D. Không số nào trong các số đó.
- 8.20. Số các số tự nhiên trong khoảng từ 3 000 đến 4 000, chia hết cho 5, các chữ số đối một khác nhau, được tạo thành từ các chữ số 1; 2; 3; 4; 5; 6 là
- A. $C_4^2$.
- B. $A_4^2$.
- C. $A_5^2$.
- D. $C_6^4$.
- 8.21. Cho số nguyên dương $n \ge 4$. Người ta đánh dấu $n$ điểm phân biệt trên một đường tròn. Biết rằng số các hình tam giác với các định là các điểm được đánh dấu thì bằng số các tư giác với các định là các điểm được đánh dấu. Giá trị của $n$ là
- A. 4.
- B. 6.
- C. 7.
- D. 9.
- 8.22. Có 3 ứng viên cho 1 vị trí làm việc. Hội đồng tuyển dụng có 5 người, mỗi người bầu cho đúng 1 ứng viên. Số cách bầu của hội đồng là
- A. $C_5^3$.
- B. $5^3$.
- C. $3^5$.
- D. Không số nào trong các số đó.
- 8.23. Tại một cuộc họp của học sinh các lớp 10A, 10B, 10C, 10D và 10E, ban tổ chức đề nghị đại diện của mỗi lớp trình bày một báo cáo. Bạn đại diện của lớp 10A đề nghị được trình bày báo cáo ngay trước đại diện của lớp 10B và được ban tổ chức đồng ý. Số cách xếp chương trình là
- A. 24.
- B. 36.
- C. 48.
- D. 30.
- 8.24. Người ta muốn thành lập một uỷ ban gồm 6 thành viên, trong đó có ít nhất 3 thành viên nữ từ một nhóm đại biểu gồm 6 nam và 4 nữ. Số các cách thành lập uỷ ban như vậy là
- A. 100.
- B. 210.
- C. 60.
- D. 95.
---
*58*

- 8.25. Có 3 cấpIMO 6 vé xem phim với các chỗ ngồi liên tiếp nhau trên cùng một hàng ghế. Số cách xếp chỗ ngồi sao cho mỗi cấpIMO đều ngồi cạnh nhau là
- A. 24.
- B. 36.
- C. 48.
- D. 120.
- 8.26. Tổng các hệ số của các đơn thức trong khai triển của $(1+x)^4$ bằng
- A. 32.
- B. 8.
- C. 4.
- D. 16.
- 8.27. Giá trị của biểu thức $(\sqrt{5}+1)^5 - (\sqrt{5}-1)^5$ bằng
- A. 252.
- B. 352.
- C. 452.
- D. 425.
## B – Tự luận

- 8.28. Có bao nhiêu cách xếp 5 bạn nam và 3 bạn nữ thành một hàng ngang sao cho đứng ngoài cùng bên trái và đứng ngoài cùng bên phải là các bạn nam?
- 8.29. Một phòng thi có 4 hàng bàn ghế, mỗi hàng có 5 bộ bàn ghế. Có 10 thí sinh nam và 10 thí sinh nữ được xếp vào phòng thi đó. Người ta muốn xếp các thí sinh, mỗi thí sinh ngồi một bàn, sao cho mỗi hàng chỉ xếp các thí sinh cùng giới tính và thí sinh ở hai hàng liên tiếp thì khác giới tính với nhau. Hỏi có bao nhiêu cách xếp chỗ cho các thí sinh?
- 8.30. Ông giám đốc vường thú mua 10 con vật để nhốt vào 10 cái chuồng mới xây. Thế nhưng có 3 cái chuồng lại không vừa so với 5 con vật lớn nhất. Hỏi vị giám đốc có bao nhiêu cách nhốt 10 con vật, mỗi con trong một chuồng?
- 8.31. Một nhóm người gồm 3 bạn nam và 3 bạn nữ mua 6 chiếc vé xem phim với các chỗ ngồi liên tiếp nhau.
- a) Có bao nhiêu cách xếp chỗ ngồi sao cho các bạn nam và các bạn nữ ngồi xen kẽ nhau?
- b) Có bao nhiêu cách xếp chỗ ngồi sao cho các bạn nữ ngồi liên tiếp nhau?
- 8.32. Trong phần ca tại một cuộc gặp mặt của một nhóm bạn, hai người bất kì hát song ca đúng một lần với nhau trong 2 phút. Thời gian hát song ca kể từ lúc bắt đâu đến lúc kết thúc (coi các cấpHát nối tiếp nhau liên tục) là 30 phút. Hỏi nhóm bạn có bao nhiêu người?
---
*59*

