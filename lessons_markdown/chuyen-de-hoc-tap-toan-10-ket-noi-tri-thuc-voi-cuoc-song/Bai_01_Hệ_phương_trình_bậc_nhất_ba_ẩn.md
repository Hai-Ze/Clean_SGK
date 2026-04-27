# Bai 01 Hệ phương trình bậc nhất ba ẩn

================================================================================

## # MỤC LỤC

## CHUYÊN ĐỀ 1 HỆ PHƯƠNG TRÌNH BẬC NHẤT BA ẦN

<table><tr><td>Bài 1. Hệ phương trình bậc nhất ba ẩn</td><td>5</td></tr><tr><td>Bài 2. Ứng dụng của hệ phương trình bậc nhất ba ẩn</td><td>15</td></tr><tr><td>Bài tập cuối chuyên đề 1</td><td>23</td></tr></table>
## CHUYÊN ĐỀ 2 PHƯƠNG PHÁP QUY NẠP TOÁN HỌC. NHỊ THỨC NEWTON

<table><tr><td>Bài 3. Phương pháp quy nạp toán học</td><td>25</td></tr><tr><td>Bài 4. Nhị thức Newton</td><td>32</td></tr><tr><td>Bài tập cuối chuyên đề 2</td><td>38</td></tr></table>
## CHUYÊN ĐỀ 3 BA ĐƯỜNG CONIC VÀ ỨNG DỤNG

<table><tr><td>Bài 5. Elip</td><td>39</td></tr><tr><td>Bài 6. Hypebol</td><td>47</td></tr><tr><td>Bài 7. Parabol</td><td>54</td></tr><tr><td>Bài 8. Hypotenuse of a right triangle</td><td>57</td></tr><tr><td>Bài tập cuối chuyên đề 3</td><td>61</td></tr></table>
<table><tr><td>Bảng tra cứu thuật ngữ</td><td>62</td></tr><tr><td>Bảng giải thích thuật ngữ</td><td>63</td></tr></table>
---
*4*

## CHUYÊN ĐỀ 1 # HỆ PHƯƠNG TRÌNH BẬC NHẤT BA ẢN

Ở lớp 9, các em đã biết cách giải hệ phương trình bậc nhất hai ẩn và làm quen với một vài ứng dụng của chúng. Trong chuyên đề này, các em sẽ được giới thiệu cách giải hệ phương trình bậc nhất ba ẩn bằng phương pháp Gauss và bằng máy tính cầm tay, cũng như những ứng dụng phong phủ của chúng trong vật lí, hoá học, sinh học và trong thực tế cuộc sống.
##Bài 1

## HỆ PHƯƠNG TRÌNH BẬC NHẤT BA ẢN

### Thuật ngữ

- Hệ phương trình bậc nhất ba ẩn
- Nghiêm của hệ phương trình bậc nhất ba ẩn
- Phương pháp Gauss
### Kiến thức, kĩ năng

- NHận biết hệ phương trình bậc nhất ba ẩn.
- Giải hệ phương trình bậc nhất ba ẩn bằng phương pháp Gauss.
- Tìm nghiệm của hệ phương trình bậc nhất ba ẩn bằng máy tính cầm tay.
Ông An đâu tư 240 triệu đồng vào ba quỹ khác nhau: một phần trong quỹ thị trường tiền tệ (là một loại quỹ đâu tư thị trường, tập trung vào các sản phẩm tài chính ngắn hạn như tín phiếu kho bậc, trái phiếu ngắn hạn, chứng chỉ tiền gửi,...) với tiền lãi nhận được là 3% một năm, một phần trong trái phiếu chính phủ với tiền lãi nhận được là 4% một năm và phần còn lại trong một ngân hàng với tiền lãi nhận được là 7% một năm. Số tiền ông An đâu tư vào ngân hàng nhiều hơn vào trái phiếu Chính phủ là 80 triệu đồng và tổng số tiền lãi thu được sau năm đâu tiên ở cả ba quỹ là 13,4 triệu đồng. Hỏi ông An đã đâu tư bao nhiêu tiền vào mỗi loại quỹ?
---
*5*

## # 1. KHÁI NIỆM HỆ PHƯƠNG TRÌNH BẬC NHẤT BA ẦN

## HĐ1. Khái niệm hệ phương trình bậc nhất ba ẩn

Xét hệ phương trình với ẩn là $x, y, z$ sau:
$$
\begin{cases} x + y + z = 2 \\ x + 2y + 3z = 1 \\ 2x + y + 3z = -1. \end{cases}
$$

- a) Mỗi phương trình của hệ trên có bậc.mấy đối với các ẩn $x, y, z$?
- b) Thử lại rằng bộ ba số $(x; y; z) = (1; 3; -2)$ thoả mãn cả ba phương trình của hệ.
- c) Bằng cách thay trực tiếp vào hệ, hãy kiểm tra bộ ba số $(1; 1; 2)$ có thoả mãn hệ phương trình đã cho không.
Đây là ba phương trình bậc nhất ba ẩn.
Bộ ba số $(1; 3; -2)$ gọi là một nghiệm của hệ.
- Phương trình bậc nhất ba ẩn có dạng tổng quát là
$$
ax + by + cz = d,
$$

trong đó $x, y, z$ là ba ẩn; $a, b, c, d$ là các hệ số và $a, b, c$ không đồng thời bằng 0.
Mối bộ ba số $(x_0; y_0; z_0)$ thoả mãn $ax_0 + by_0 + cz_0 = d$ gọi là một **nghiệm** của **phương trình bậc nhất ba ẩn** đã cho.
- **Hệ phương trình bậc nhất ba ẩn** là hệ gồm một số phương trình bậc nhất ba ẩn. Mối nghiệm chung của các phương trình đó được gọi là một **nghiệm của hệ phương trình** đã cho.
- Nói riêng, **hệ ba phương trình bậc nhất ba ẩn** có dạng tổng quát là
$$
\begin{cases} a_1x + b_1y + c_1z = d_1 \\ a_2x + b_2y + c_2z = d_2 \\ a_3x + b_3y + c_3z = d_3 \end{cases}
$$

trong đó $x, y, z$ là ba ẩn; các chữ số còn lại là các hệ số. Ở đây, trong mỗi phương trình, ít nhất một trong các hệ số $a_i, b_i, c_i, (i = 1, 2, 3)$ phải khác 0.
**Chú ý.** Trong sách này ta chỉ xét các hệ phương trình có số phương trình bằng đúng số ẩn, nên từ nay về sau ta sẽ gọi tắt là **hệ phương trình bậc nhất ba ẩn** (hay hệ bậc nhất ba ẩn) thay cho **hệ ba phương trình bậc nhất ba ẩn**.
## Ví dụ 1. Hệ phương trình nào dưới đây là hệ phương trình bậc nhất ba ẩn? Kiểm tra xem bộ ba số $(1; 2; -3)$ có phải là một nghiệm của hệ phương trình bậc nhất ba ẩn đó không.

$$
\text{a)} \begin{cases} 2x + 3y - 5z = 13 \\ 4x - 2y - 3z = 3 \\ -x + 2y + 4z^2 = -1; \end{cases}
$$

$$
\text{b)} \begin{cases} -2x + y + z = -3 \\ 5x + y - 3z = 16 \\ x + 2y = 5. \end{cases}
$$

---
*6*

##

Hệ phương trình ở câu a) không phải là hệ phương trình bậc nhất vì phương trình thứ ba chứa $z^2$.
Hệ phương trình ở câu b) là hệ phương trình bậc nhất ba ẩn. Thay $x = 1; y = 2; z = -3$ vào các phương trình trong hệ ta được
$$
\begin{cases} -3 = -3 \\ 16 = 16 \\ 5 = 5. \end{cases}
$$

Bộ ba số (1; 2; -3) nghiệm đúng cả ba phương trình của hệ.
Do đó (1; 2; -3) là một nghiệm của hệ.
L induy tập 1. Hệ nào dưới đây là hệ phương trình bậc nhất ba ẩn? Kiểm tra xem bộ ba số (-3; 2; -1) có phải là nghiệm của hệ phương trình bậc nhất ba ẩn đó không.
$$
\text{a)} \begin{cases} x + 2y - 3z = 1 \\ 2x - 3y + 7z = 15 \\ 3x^2 - 4y + z = -3; \end{cases}
$$

$$
\text{b)} \begin{cases} -x + y + z = 4 \\ 2x + y - 3z = -1 \\ 3x - 2z = -7. \end{cases}
$$

## 2. GIẢI HỆ PHƯƠNG TRÌNH BẬC NHẤT BA ẦN BẦNG PHƯƠNG PHÁP GAUSS

H02. Hệ bậc nhất ba ẩn có dạng tam giác
Cho hệ phương trình
$$
\begin{cases} x + y - 2z = 3 \\ y + z = 7 \\ 2z = 4. \end{cases}
$$

Hệ phương trình dạng tam giác có cách giải rất đơn giản.
Từ phương trình cuối hãy tính z, sau đó thay vào phương trình thứ hai để tìm y, cuối cùng thay y và z tìm được vào phương trình đâu để tìm x.
Để giải hệ phương trình dạng tam giác, trước hết ta giải từ phương trình chứa một ẩn, sau đó thay giá trị tìm được của ẩn này vào phương trình chứa hai ẩn để tìm giá trị của ẩn thứ hai, cuối cùng thay các giá trị tìm được vào phương trình còn lại để tìm giá trị của ẩn thứ ba.
Ví dụ 2. Giải hệ phương trình
$$
\begin{cases} x + y - 2z = 4 \\ 3y + z = 2 \\ -z = 1. \end{cases}
$$

##

Từ phương trình thứ ba ta có $z = -1$. Thay $z = -1$ vào phương trình thứ hai ta có $3y - 1 = 2$ hay $y = 1$. Với $y, z$ tìm được, thay vào phương trình thứ nhất ta được $x + 1 + 2 = 4$ hay $x = 1$.
Vậy nghiệm của hệ đã cho là $(x; y; z) = (1; 1; -1)$.
---
*7*

## Luyên tập 2.�phương trình

$$
\begin{cases} 2x = 3 \\ x + y = 2 \\ 2x - 2y + z = -1. \end{cases}
$$

## H03. �phương trình bậc nhất ba ẩn bằng phương pháp Gauss

Cho hệ phương trình
$$
\begin{cases} x + y - 2z = 3 \\ -x + y + 6z = 13 \\ 2x + y - 9z = -5. \end{cases}
$$

- a) Khử ẩn x của phương trình thứ hai bằng cách cộng phương trình này với phương trình thứ nhất. Viết phương trình nhận được (phương trình này không còn chứa ẩn x và là phương trình thứ hai của hệ mới, tương đương với hệ ban đầu).
- b) Khử ẩn x của phương trình thứ ba bằng cách nhân phương trình thứ nhất với -2 và cộng với phương trình thứ ba. Viết phương trình thứ ba mới nhận được. Từ đó viết hệ mới nhận được sau hai bước trên (đã khử x ở hai phương trình cuối).
- c) Làm tương tự đối với hệ mới nhận được ở câu b), từ phương trình thứ hai và thứ ba khử ẩn y ở phương trình thứ ba. Viết hệ dạng tam giác nhận được.
- d)�phương trình dạng tam giác nhận được ở câu c). Từ đó suy ra nghiệm của hệ đã cho.
> *Johann Carl Friedrich Gauss (1777 – 1855), nhà toán học và vật lí người Đức, là một trong những nhà toán học vĩ đại nhất trong lịch sử.*

Để giải một hệ phương trình bậc nhất ba ẩn, ta đưa hệ đó về một hệ đơn giản hơn (thường có dạng tam giác), bằng cách sử dụng các phép biến đổi sau đây:
- Nhân hai vế của một phương trình của hệ với một số khác 0;
- Đổi vị trí hai phương trình của hệ;
- Cộng mỗi vế của một phương trình (sau khi đã nhân với một số khác 0) với vế tương ứng của phương trình khác để được phương trình mới có số ẩn ít hơn.
Từ đó có thể giải hệ đã cho. Phương pháp này được gọi là phương pháp Gauss.
## Ví dụ 3. �phương trình sau bằng phương pháp Gauss

$$
\begin{cases} x + y + z = 2 \\ 7x + 3y + z = 4 \\ -5x + 7y - 2z = 5. \end{cases}
$$

## Giải

Nhân hai vế của phương trình thứ nhất của hệ với (-7) rồi cộng với phương trình thứ hai theo từng vế tương ứng ta được hệ phương trình (đã khử ẩn x ở phương trình thứ hai)
---
*8*

$$
\begin{cases} x + y + z = 2 \\ -4y - 6z = -10 \\ -5x + 7y - 2z = 5. \end{cases}
$$

Nhân hai vế của phương trình thứ nhất của hệ này với 5 rồi cộng với phương trình thứ ba theo từng vế tương ứng ta được hệ phương trình (đã khử ẩn $x$ ở phương trình cuối)
$$
\begin{cases} x + y + z = 2 \\ -4y - 6z = -10 \\ 12y + 3z = 15. \end{cases}
$$

Nhân hai vế của phương trình thứ hai của hệ này với 3 rồi cộng với phương trình thứ ba theo từng vế tương ứng ta được hệ phương trình tương đương dạng tam giác
$$
\begin{cases} x + y + z = 2 \\ -4y - 6z = -10 \\ -15z = -15. \end{cases}
$$

Từ phương trình thứ ba ta có $z = 1$. Thế vào phương trình thứ hai ta được $y = 1$. Cuối cùng ta có $x = 2 - 1 - 1 = 0$. Vậy nghiệm của hệ phương trình là $(x; y; z) = (0; 1; 1)$.
Hệ có nghiệm duy nhất.
### Ví dụ 4.

$$
\begin{cases} 2x + y - z = 5 \\ x + y + z = 3 \\ 5x + 4y + 2z = 10. \end{cases}
$$

####

Đổi chỗ phương trình thứ nhất và phương trình thứ hai ta được hệ phương trình
$$
\begin{cases} x + y + z = 3 \\ 2x + y - z = 5 \\ 5x + 4y + 2z = 10. \end{cases}
$$

Nhân hai vế của phương trình thứ nhất của hệ với $(-2)$ rồi cộng với phương trình thứ hai theo từng vế tương ứng ta được hệ phương trình (đã khử ẩn $x$ ở phương trình thứ hai)
$$
\begin{cases} x + y + z = 3 \\ -y - 3z = -1 \\ 5x + 4y + 2z = 10. \end{cases}
$$

Nhân hai vế của phương trình thứ nhất của hệ với $(-5)$ rồi cộng với phương trình thứ ba theo từng vế tương ứng ta được hệ phương trình (đã khử ẩn $x$ ở phương trình cuối)
---
*9*

$$
\begin{cases} x + y + z = 3 \\ -y - 3z = -1 \\ -y - 3z = -5. \end{cases}
$$

Từ hai phương trình cuối, suy ra $-1 = -5$, điều này vô lí.
Vậy hệ ban đâu vô nghiệm.
Hệ vô nghiệm.
## Ví dụ 5.

$$
\begin{cases} 5x + y - 4z = 2 \\ x - y - z = -1 \\ 3x + 3y - 2z = 4. \end{cases}
$$

Trước hết ta đổi chỗ phương trình thứ nhất và phương trình thứ hai:
$$
\begin{cases} x - y - z = -1 \\ 5x + y - 4z = 2 \\ 3x + 3y - 2z = 4. \end{cases}
$$

Nhân hai vế của phương trình thứ nhất của hệ với $(-5)$ rồi cộng với phương trình thứ hai theo từng vế tương ứng ta được hệ phương trình (đã khử ẩn $x$ ở phương trình thứ hai)
$$
\begin{cases} x - y - z = -1 \\ 6y + z = 7 \\ 3x + 3y - 2z = 4. \end{cases}
$$

Nhân hai vế của phương trình thứ nhất của hệ với $(-3)$ rồi cộng với phương trình thứ ba theo từng vế tương ứng ta được hệ phương trình (đã khử ẩn $x$ ở phương trình cuối)
$$
\begin{cases} x - y - z = -1 \\ 6y + z = 7 \\ 6y + z = 7. \end{cases}
$$

Nhận thấy phương trình thứ hai và thứ ba của hệ giống nhau. Như vậy, ta được hệ tương đương dạng hình thang
$$
\begin{cases} x - y - z = -1 \\ 6y + z = 7. \end{cases}
$$

Hệ có vô số nghiệm.
Rút $z$ theo $y$ từ phương trình thứ hai của hệ ta được $z = 7 - 6y$. Thế vào phương trình thứ nhất ta được $x - y - 7 + 6y = -1$ hay $x = -5y + 6$. vậy hệ đã cho có vô số nghiệm và tập nghiệm của hệ là $S = \{(-5y + 6; y; 7 - 6y) | y \in \mathbb{R}\}$.
Nhận xét. Hệ phương trình bậc nhất ba ẩn có thể có nghiệm duy nhất, vô nghiệm hoặc có vô số nghiệm.
---
*10*

## Luyên tập 3.a) b) c) các hệ phương trình sau:

$$
a) \begin{cases} 2x + y - 3z = 3 \\ x + y + 3z = 2 \\ 3x - 2y + z = -1; \end{cases}
$$

$$
b) \begin{cases} 4x + y + 3z = -3 \\ 2x + y - z = 1 \\ 5x + 2y = 1; \end{cases}
$$

$$
c) \begin{cases} x + 2z = -2 \\ 2x + y - z = 1 \\ 4x + y + 3z = -3. \end{cases}
$$

## Ví dụ 6. tình huống mở đầu. Gọi x, y, z (triệu đồng) lần lượt là số tiền đâu tư của ông An vào ba quỹ: thị trường tiền tệ, trái phiếu Chính phủ và một ngân hàng. Khi đó

$$
x + y + z = 240.
$$

Vì số tiền đâu tư vào quỹ trong ngân hàng nhiều hơn quỹ trái phiếu Chính phủ là 80 triệu đồng nên ta có
$$
z = y + 80, \text{ hay } -y + z = 80.
$$

Do tổng số tiền lãi trong một năm là 13,4 triệu đồng nên ta có
$$
0,03x + 0,04y + 0,07z = 13,4.
$$

Từ đó, ta được hệ phương trình bậc nhất ba ẩn
$$
\begin{cases} x + y + z = 240 \\ -y + z = 80 \\ 0,03x + 0,04y + 0,07z = 13,4. \end{cases}
$$

Ta giải hệ bằng phương pháp Gauss.
Nhân hai vế của phương trình thứ nhất của hệ với (-0,03) rồi cộng với phương trình thứ ba theo từng vế tương ứng, ta được hệ phương trình
$$
\begin{cases} x + y + z = 240 \\ -y + z = 80 \\ 0,01y + 0,04z = 6,2. \end{cases}
$$

Nhân hai vế của phương trình thứ hai của hệ với 0,01 rồi cộng với phương trình thứ ba theo từng vế tương ứng, ta được hệ phương trình dạng tam giác
$$
\begin{cases} x + y + z = 240 \\ -y + z = 80 \\ 0,05z = 7. \end{cases}
$$

Từ phương trình thứ ba ta có $z = 140$. Thế vào phương trình thứ hai ta được $y = 60$. Cuối cùng ta có $x = 240 - 140 - 60 = 40$.
Vậy số tiền ông An đâu tư vào ba quỹ: thị trường tiền tệ, trái phiếu Chính phủ và một ngân hàng lần lượt là 40 triệu đồng, 60 triệu đồng, 140 triệu đồng.
## Vận dụng 1. Hà mua văn phòng phẩm cho nhóm bạn cùng lớp gồm Hà, Lan và Minh hết tổng cộng 820 nghìn đồng. Hà quên không lưu hoá đơn của mỗi bạn, nhưng nhớ được rằng số tiền trả cho Lan ít hơn một nữa số tiền trả cho Hà là 5 nghìn đồng, số tiền trả cho Minh nhiều hơn số tiền trả cho Lan là 210 nghìn đồng. Hỏi mỗi bạn Lan và Minh phải trả cho Hà bao nhiêu tiền?

---
*11*

### 3. TÌM NGHIỆM CỦA HỆ PHƯƠNG TRÌNH BẬC NHẤT BA ẦN BĂNG MÁY TÍNH CẦM TAY

H04. Dùng máy tính cầm tay để tìm nghiệm của hệ:
$$
\begin{cases} -2x - 3y + z = 5 \\ 2x + y + 2z = -3 \\ -x + 2y - 3z = 2. \end{cases}
$$

Sử dụng máy tính cầm tay để tìm nghiệm của các hệ phương trình bậc nhất ba ẩn một cách dễ dàng và nhanh chóng!
Ta có thể dùng máy tính cầm tay để tìm nghiệm của hệ.
Sau khi mở máy, ta ấn liên tiếp các phím sau đây.
MODE 5 2 - 2 = - 3 = 1 = 5 = 2 = 1 = 2 = - 3 = - 1 = 2 = - 3 = 2 = =
Tức là $x = -4$.
Án tiếp phím = ta thấy màn hình hiện như sau:
Bạn sẽ thấy hiện ra trên màn hình.
Tức là $y = \frac{11}{7}$.
Án tiếp phím = ta thấy màn hình hiện như sau:
Tức là $z = \frac{12}{7}$.
Vậy nghiệm của hệ phương trình là $(x; y; z) = \left(-4; \frac{11}{7}; \frac{12}{7}\right)$.
Ta có thể dùng máy tính cầm tay để giải hệ phương trình bậc nhất ba ẩn. Sau khi mở máy, ta lần lượt thực hiện các thao tác sau:
+ Vào chương trình giải phương trình, ấn MODE 5
Màn hình máy tính sẽ hiện thị như sau:
1: $ax + by = c$ 2: $ax + by + cz = d$ 3: $ax^2 + bx + c = 0$ 4: $ax^3 + bx^2 + cx + d = 0$
---
*12*

+ Chọn hệ phương trình bậc nhất ba ẩn, ấn 2
Màn hình máy tính sẽ hiện thị như sau:
+ Nhập các hệ số để giải hệ phương trình.
Ví dụ 7. Dùng máy tính cầm tay tìm nghiệm của các hệ sau:
$$
\text{a)} \begin{cases} x + y + z = 7 \\ 3x - 2y + 2z = 5 \\ 4x - y + 3z = 10; \end{cases}
$$

$$
\text{b)} \begin{cases} x + y + 2z = 9 \\ 2x - y + 3z = 9 \\ 5x + 2y + 9z = 36. \end{cases}
$$

## Giải

a) Ta ấn liên tiếp dãy các phím
MODE 5 2 1 = 1 = 1 = 7 = 3 = - 2 = 2 = 5 = 4 = - 1 = 3 = 10 = =
Thấy hiện ra trên màn hình dòng chữ “No-Solution” như sau:
Tức là hệ phương trình đã cho vô nghiệm.
b) Ta ấn liên tiếp dãy các phím
MODE 5 2 1 = 1 = 2 = 9 = 2 = - 1 = 3 = 9 = 5 = 2 = 9 = 36 = =
Thấy hiện ra trên màn hình dòng chữ “Infinite Sol” như sau:
Tức là hệ phương trình đã cho có vô số nghiệm.
Lpolation 4. Sử dụng máy tính cầm tay tìm nghiệm của các hệ phương trình trong Ví dụ 3, Ví dụ 4, Ví dụ 5 và Lpolation 3.
Vận dụng 2. Ati một quốc gia, khoảng 400 loài động vật nằm trong danh sách các loài có nguy cơ tuyệt chủng. Các nhóm động vật có vú, chim và cá chiếm 55% các loài có nguy cơ tuyệt chủng. Nhóm chim chiếm nhiều hơn 0,7% so với nhóm cá, nhóm cá chiếm nhiều hơn 1,5% so với động vật có vú. Hỏi mỗi nhóm động vật có vú, chim và cá chiếm bao nhiêu phần trăm trong các loài có nguy cơ tuyệt chủng?
---
*13*

