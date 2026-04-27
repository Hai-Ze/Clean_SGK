# Bai 23 Quy tắc đếm

================================================================================

7.56. Trong mặt phẳng Oxy, cho hai điểm $A(-1,0)$ và $B(3;1)$.
- a) Viết phương trình đường tròn tâm $A$ và đi qua $B$.
- b) Viết phương trình tổng quát của đường thẳng $AB$.
- c) Viết phương trình đường tròn tâm $O$ và tiếp xúc với đường thẳng $AB$.
7.57. Cho đường tròn $(C)$ có phương trình $x^2 + y^2 - 4x + 6y - 12 = 0$.
- a) Tìm toạ độ tâm $I$ và bán kính $R$ của $(C)$.
- b) Chứng minh rằng điểm $M(5;1)$ thuộc $(C)$. Viết phương trình tiếp tuyến $d$ của $(C)$ tại $M$.
7.58. Các phương trình dưới đây là phương trình chính tắc của đường nào? Khi đó hãy tìm các tiêu điểm, tiêu cự, đường chuẩn (nếu là đường parabol).
a) $y^2 = 10x$.

b) $x^2 - y^2 = 1$.

c) $\frac{x^2}{25} + \frac{y^2}{16} = 1$.

7.59. Cho elip $(E)$ có phương trình là $\frac{x^2}{25} + \frac{y^2}{9} = 1$. Tìm toạ độ các điểm $M$ thuộc $(E)$, biết rằng $M$ nhìn hai tiêu điểm của $(E)$ dưới một góc vuông.
7.60. Lập phương trình chính tắc của parabol $(P)$ biết rằng, $(P)$ đi qua điểm $A(2;4)$. Khi đó hãy tìm điểm $M$ thuộc $(P)$ và cách tiêu điểm của $(P)$ một khoảng bằng 5.
7.61. Hình vẽ bên minh hoạ một phòng thì thầm (whispering gallery) với mặt cắt ngang là một hình bán elip với chiều cao 24 feet và chiều rộng 80 feet. Một âm thanh được phát ra từ một tiêu điểm của phòng thì thầm có thể được nghe thấy tại tiêu điểm còn lại. Hỏi hai người nói thầm qua lại với nhau thì sẽ cách trung tâm của phòng bao nhiêu mét? Theo đơn vị đo lường quốc tế, $1 \text{ feet} = 0,3048 \text{ m}$.
---
*50*

CHƯƠNG VIII ĐẠI SỐ TỔ HỢP
BÀI 23
## QUY TẮC ĐẾM

## A – Kiến thức cần nhớ

Có hai quy tắc đếm quan trọng nhất, đó là quy tắc cộng và quy tắc nhân.
**Quy tắc cộng.** Giả sử có một công việc có thể được thực hiện theo một trong $k$ phương án khác nhau:
- Phương án 1 có $n_1$ cách thực hiện;
- Phương án 2 có $n_2$ cách thực hiện;
...
- Phương án $k$ có $n_k$ cách thực hiện.
Khi đó số cách thực hiện công việc là $n_1 + n_2 + \dots + n_k$ cách.
**Quy tắc nhân.** Giả sử có một công việc nào đó phải hoàn thành qua $k$ công đoạn liên tiếp nhau:
- Công đoạn 1 có $m_1$ cách thực hiện;
- Công đoạn 2 có $m_2$ cách thực hiện;
...
- Công đoạn $k$ có $m_k$ cách thực hiện.
Khi đó số cách thực hiện công việc là $m_1 \cdot m_2 \cdot \dots \cdot m_k$ cách.
## B – Ví dụ

**Ví dụ 1.** Một lớp học có 16 bạn nam và 14 bạn nữ. Hỏi có bao nhiêu cách bầu ra bạn lớp trưởng ?
**Giải**
Có hai phương án để bầu ra bạn lớp trưởng:
---
*51*

- Phương án 1: bầu 1 trong số 16 bạn nam làm lớp trưởng;
- Phương án 2: bầu 1 trong số 14 bạn nữ làm lớp trưởng.
Với phương án 1, ta có 16 cách bầu và với phương án 2, ta có 14 cách. Như vậy, theo quy tắc cộng, có tất cả $16 + 14 = 30$ cách bầu ra một bạn làm lớp trưởng.
**Ví dụ 2.** Một câu lạc bộ cầu lông có 10 tay vợt nam và 8 tay vợt nữ. Hỏi có bao nhiêu cách lập một đối nam nữ để tham gia một giải đấu đối nam nữ?
## Giải

Để lập một đối nam nữ, câu lạc bộ có thể thực hiện hai công đoạn:
- Công đoạn 1: chọn 1 trong số 10 tay vợt nam;
- Công đoạn 2: chọn 1 trong số 8 tay vợt nữ.
Với công đoạn 1, câu lạc bộ có 10 cách chọn tay vợt nam và với công đoạn 2, có 8 cách chọn cây vợt nữ. Vì thế, theo quy tắc nhân, số các cách lập ra một đối nam nữ tham gia giải đấu là
$$
10 \cdot 8 = 80 \text{ (cách).}
$$

## C – Vấn đề

- 8.1. Cửa hàng ăn nhanh có bán combo bánh mì và nước uống. Có các loại bánh mì thịt bò, bánh mì thịt gà, bánh mì cá chien, bánh mì pa tê, bánh mì trứng và nước cam, nước táo, nước chanh và trà xanh. Hỏi có bao nhiêu loại combo bánh mì và nước uống khác nhau?
- 8.2. Một phòng chiếu phim có 4 cửa đi vào và 2 cửa đi ra. Có tất cả bao nhiêu cách để một khán giả vào phòng chiếu phim rồi sau đó ra về?
- 8.3. Để chuẩn bị cho giải mới, câu lạc bộ bóng đá của trường cần một mẫu áo thi đấu mới. Nhà sản xuất gửi đến câu lạc bộ các tuỳ chọn mẫu áo theo bảng sau:
<table><tr><td>Kiểu áo</td><td>- Có cổ<br/>- Không có cổ</td></tr><tr><td>Chất liệu</td><td>- 100% polyester<br/>- 70% polyester và 30% cotton<br/>- 30% polyester và 70% cotton<br/>- 100% cotton</td></tr></table>
---
*52*

