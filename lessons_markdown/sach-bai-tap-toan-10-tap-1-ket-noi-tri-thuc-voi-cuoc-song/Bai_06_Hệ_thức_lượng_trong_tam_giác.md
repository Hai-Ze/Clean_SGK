# Bai 06 Hệ thức lượng trong tam giác

================================================================================

3.3. Cho góc $\alpha$ thoả mãn $0^{\circ} < \alpha < 180^{\circ}$, $\tan\alpha = 2$. Tính giá trị của các biểu thức sau:
a) $G = 2\sin\alpha + \cos\alpha$;

b) $H = \frac{2\sin\alpha + \cos\alpha}{\sin\alpha - \cos\alpha}$.

3.4*. Cho góc $\alpha$ thoả mãn $0^{\circ} < \alpha < 180^{\circ}$, $\tan\alpha = \sqrt{2}$. Tính giá trị của biểu thức
$$
K = \frac{\sin^3 \alpha + \sin \alpha \cdot \cos^2 \alpha + 2\sin^2 \alpha \cdot \cos \alpha - 4\cos^3 \alpha}{\sin \alpha - \cos \alpha}.
$$

3.5. Chứng minh rằng:
a) $\sin^4 \alpha + \cos^4 \alpha = 1 - 2\sin^2 \alpha \cdot \cos^2 \alpha$;

b) $\sin^6 \alpha + \cos^6 \alpha = 1 - 3\sin^2 \alpha \cdot \cos^2 \alpha$;

c*) $\sqrt{\sin^4 \alpha + 6\cos^2 \alpha + 3} + \sqrt{\cos^4 \alpha + 4\sin^2 \alpha} = 4$.

3.6. Góc nghiêng của Mặt Trời tại một vị trí trên Trái Đất là góc nghiêng giữa tia nắng lúc giữa trưa với mặt đất. Trong thực tế, để đo trực tiếp góc này, vào giữa trưa (khoảng 12 giờ), em có thể dụng một thước thẳng vuông góc với mặt đất, đo độ dài của bóng thước trên mặt đất. Khi đó, tang của góc nghiêng Mặt Trời tại vị trí đặt thước bằng tỉ số giữa độ dài của thước và độ dài của bóng thước. Góc nghiêng của Mặt Trời phụ thuộc vào vĩ độ của vị trí đo và phụ thuộc vào thời gian đo trong năm (ngày thứ may trong năm). tại vị trí có vĩ độ $\phi$ và ngày thứ $N$ trong năm, góc nghiêng của Mặt Trời $\alpha$ còn được tính theo công thức sau:
$$
\alpha = 90^{\circ} - \phi - \left| \cos \left( \left( \frac{2(N + 10)}{365} - m \right) 180^{\circ} \right) \right| \cdot 23,5^{\circ}
$$

trong đó $m = 0$ nếu $1 \le N \le 172$, $m = 1$ nếu $173 \le N \le 355$, $m = 2$ nếu $356 \le N \le 365$.
a) Hãy áp dụng công thức trên để tính góc nghiêng của Mặt Trời vào ngày 10/10 trong năm không nhuận (năm mà tháng 2 có 28 ngày) tại vị trí có vĩ độ $\phi = 20^{\circ}$.
b) Hãy xác định vĩ độ tại nơi em sinh sống và tính góc nghiêng của Mặt Trời tại đó theo hai cách đã được đề cập trong bài toán (đo trực tiếp và tính theo công thức) và so sánh hai kết quả thu được.
Chú ý. Công thức tính toán nói trên chính xác tới $\pm 0,5^{\circ}$.
Góc nghiêng của�ặt Trời có ảnh hưởng tới sự hấp thu nhiệt từ�ặt Trời của Trái Đất, tạo nên các trong năm trên Trái Đất, chẳng hạn, vào hè, góc nghiêng lớn nên nhiệt độ cao.
---
*33*

BÀI 6
## # HỆ THỨC LƯỢNG TRONG TAM GIÁC

## A – Kiến thức cần nhớ

Quy ước, kí hiệu. Với tam giác $ABC$, ta thường sử dụng các kí hiệu sau:
$a, b, c$ : Độ dài các cạnh $BC, CA, AB$
$h_a, h_b, h_c$ : Độ dài đường cao kẻ từ $A, B, C$
$p = \frac{a + b + c}{2}$ : Nửa chu vi của tam giác
$S$ : Diện tích của tam giác
$R, r$ : Bán kính đường tròn ngoại tiếp, bán kính đường tròn nội tiếp
$m_a, m_b, m_c$ : Độ dài đường trung tuyến kẻ từ $A, B, C$.
Định lí côsin. Trong tam giác $ABC$, ta có $a^2 = b^2 + c^2 - 2bc \cos A$.
Định lí sin. Trong tam giác $ABC$, ta có $\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = 2R$.
Các công thức tính diện tích:
$$
S = \frac{1}{2}ah_a = \frac{1}{2}ab\sin C = \frac{abc}{4R} = pr = \sqrt{p(p-a)(p-b)(p-c)}.
$$

## B – Ví dụ

Ví dụ 1. Cho tam giác $ABC$ có $a = 8, b = 9, c = 6$.
- a) Tính số đo các góc của tam giác.
- b) Tính diện tích, bán kính đường tròn ngoại tiếp, bán kính đường tròn nội tiếp, độ dài các đường cao của tam giác.
Giải
- a) Áp dụng định lí côsin, ta có
$$
\cos A = \frac{b^2 + c^2 - a^2}{2bc} = \frac{81 + 36 - 64}{2 \cdot 9 \cdot 6} = \frac{53}{108}.
$$

Suy ra $\hat{A} \approx 60^{\circ}36'39''$.
Hoàn toàn tương tự, tính được $\hat{B} \approx 78^{\circ}35'5''$, $\hat{C} \approx 40^{\circ}48'16''$.
---
*34*

b) Do $a = 8, b = 9, c = 6$ nên tam giác $ABC$ có nữa chu vi $p = \frac{8+9+6}{2} = \frac{23}{2}$.
Suy ra $p - a = \frac{7}{2}, p - b = \frac{5}{2}$ và $p - c = \frac{11}{2}$. Từ đó, theo công thức Heron ta được diện tích của tam giác là $S = \sqrt{\frac{23}{2} \cdot \frac{7}{2} \cdot \frac{5}{2} \cdot \frac{11}{2}} = \frac{\sqrt{8855}}{4}$.
Suy ra bán kính đường tròn nội tiếp $r = \frac{S}{p} = \frac{\sqrt{8855}}{46}$ và bán kính đường tròn ngoại tiếp $R = \frac{abc}{4S} = \frac{432}{\sqrt{8855}}$.
## NHận xét

- Định lí côsin giúp ta giải tam giác trong trường hợp biết ba cạnh của tam giác hoặc biết hai cạnh và góc xen giữa hai cạnh đó (bài tập 3.8 và 3.9).
- Từ $\cos A = \frac{53}{108}$, sử dụng hệ thức cơ bản (bài tập 3.3, SGK Toán 10, tập một), tính được $\sin A = \frac{\sqrt{8855}}{108}$. Từ đó, sử dụng công thức $S = \frac{1}{2}bc \sin A$ ta cũng thu được $S = \frac{\sqrt{8855}}{4}$.
**Ví dụ 2.** Cho tam giác $ABC$ có $\hat{A} = 15^\circ, c = 6$ và $\hat{B} = 120^\circ$.
a) Tính độ dài các cạnh $a, b$.
b) Tính độ dài bán kính đường tròn ngoại tiếp tam giác và diện tích của tam giác.
c) Tính độ dài đường cao $h_a$.
##

a) Do $\hat{A} = 15^\circ, \hat{B} = 120^\circ$ nên $\hat{C} = 180^\circ - \hat{A} - \hat{B} = 45^\circ$.
Áp dụng định lí sin ta được:
$$
a = \frac{c}{\sin C} \cdot \sin A = \frac{6}{\sin 45^\circ} \cdot \sin 15^\circ = 3(\sqrt{3} - 1),
$$

$$
b = \frac{c}{\sin C} \cdot \sin B = \frac{6}{\sin 45^\circ} \cdot \sin 120^\circ = 3\sqrt{6}.
$$

b) Theo định lí sin, bán kính đường tròn ngoại tiếp của tam giác là
$$
R = \frac{c}{2\sin C} = \frac{6}{2\sin 45^\circ} = 3\sqrt{2}.
$$

---
*35*

Do $a = 3(\sqrt{3} - 1)$, $b = 3\sqrt{6}$, $c = 6$ và $R = 3\sqrt{2}$ nên
$$
S = \frac{abc}{4R} = \frac{3(\sqrt{3} - 1) \cdot 3\sqrt{6} \cdot 6}{4 \cdot 3\sqrt{2}} = \frac{9\sqrt{3}(\sqrt{3} - 1)}{2}.
$$

$$
\text{c) Từ kết quả của phần b), suy ra } h_a = \frac{2S}{a} = \frac{9\sqrt{3}(\sqrt{3} - 1)}{3(\sqrt{3} - 1)} = 3\sqrt{3}.
$$

## Nhận xét

- Định lí sin giúp ta giải tam giác trong trường hợp biết hai góc và một cạnh của tam giác.
- Ở phần b) cũng có thể sử dụng công thức $S = \frac{1}{2}ab\sin C$ để tính diện tích của tam giác.
**Ví dụ 3.** Cho tam giác $ABC$. Chứng minh rằng:
$$
\text{a) } m_a^2 = \frac{b^2 + c^2}{2} - \frac{a^2}{4};
$$

$$
\text{b) } \frac{1}{h_a} + \frac{1}{h_b} + \frac{1}{h_c} = \frac{1}{r}.
$$

##

- a) Gọi $M$ là trung điểm của $BC$. Khi đó $m_a = AM$. Có hai trường hợp sau xảy ra: * Trường hợp 1. $b = c$. Trong trường hợp này $AM$ cũng chính là đường cao kẻ từ $A$ của tam giác. Do đó $m_a^2 = AC^2 - CM^2 = b^2 - \frac{a^2}{4} = \frac{b^2 + b^2}{2} - \frac{a^2}{4}$.
* Trường hợp 2. $b \neq c$. Không mất tính tổng quát, xét trường hợp $b < c$ (H.3.2), trường hợp còn lại chứng minh tương tự.
Gọi $D$ là chân đường cao kẻ từ $A$. Do $b < c$ nên $D$ thuộc tia $MC$.
Áp dụng định lí Pythagore cho tam giác $ADB$, ta có
$$
\begin{aligned} AB^2 &= BD^2 + AD^2 = (BM + MD)^2 + AD^2 \\ &= BM^2 + 2 \cdot BM \cdot MD + MD^2 + AD^2. \end{aligned}
$$

$$
\text{Suy ra } AB^2 = BM^2 + 2 \cdot BM \cdot MD + AM^2. \quad (1)
$$

Một cách tương tự, áp dụng định lí Pythagore cho tam giác $ADC$, cũng được
$$
\begin{aligned} AC^2 &= AD^2 + (MC - MD)^2 \\ &= MC^2 - 2 \cdot MC \cdot MD + AM^2. \end{aligned} \quad (2)
$$

> *Hình 3.2*

---
*36*

Từ (1) và (2) suy ra
$$
\begin{aligned} AB^2 + AC^2 &= (BM^2 + CM^2) + 2(BM \cdot MD - CM \cdot MD) + 2AM^2 \\ &= (BM^2 + CM^2) + 2AM^2 \end{aligned}
$$

$$
\text{hay } m_a^2 = \frac{b^2 + c^2}{2} - \frac{a^2}{4}.
$$

b) Từ công thức tính diện tích tam giác suy ra
$$
\frac{1}{r} = \frac{p}{S} = \frac{a}{2S} + \frac{b}{2S} + \frac{c}{2S} = \frac{1}{h_a} + \frac{1}{h_b} + \frac{1}{h_c}.
$$

## NHận xét

- Công thức $m_a^2 = \frac{b^2 + c^2}{2} - \frac{a^2}{4}$ cho phép ta tính được độ dài đường trung tuyến của một tam giác, khi biết ba cạnh của nó. Có thể thu được công thức này bằng cách làm như trong bài 3.16 (Toán 10, tập một).
- Nếu gọi E là điểm đối xứng với A qua M, thì tứ giác ABEC là một hình bình hành với hai đường chéo BC, AE. Khi đó công thức tính độ dài đường trung tuyến ở phần a) trở thành $BC^2 + AE^2 = AB^2 + BE^2 + EC^2 + CA^2$.
**Ví dụ 4.** Cho tam giác ABC có các góc thoả mãn $\sin C = 2 \cdot \sin B \cdot \cos A$. Chứng minh rằng tam giác ABC là một tam giác cân.
##

Áp dụng các định lí sin và côsin, ta có
$$
\begin{aligned} \sin C = 2\sin B \cos A &\Leftrightarrow c = 2b \cos A \Leftrightarrow c = 2b \cdot \frac{b^2 + c^2 - a^2}{2bc} \\ &\Leftrightarrow c^2 = b^2 + c^2 - a^2 \Leftrightarrow a = b. \end{aligned}
$$

Vậy tam giác ABC cân tại C.
**Ví dụ 5.** Để đo chiều cao của một toà nhà, người ta chọn hai điểm A và B thẳng hàng với chân C của toà nhà, cách nhau 15 m. Sử dụng giác kế, từ A và B tương ứng nhìn thấy định D của toà nhà dưới các góc 35° và 40° so với phương nằm ngang. Hỏi chiều cao của toà nhà đo được là bao nhiêu mét?
##

Do $\widehat{CBD} = 40^\circ$, $\widehat{BAD} = 35^\circ$ nên $\widehat{ADB} = 40^\circ - 35^\circ = 5^\circ$ (H.3.3). Áp dụng định lí $\sin$ cho tam giác ABD ta được $BD = \frac{AB}{\sin D} \cdot \sin A = \frac{15}{\sin 5^\circ} \cdot \sin 35^\circ$.
---
*37*

Từ đó suy ra chiều cao của toà nhà bằng
$$
h = CD = BD \cdot \sin \widehat{CBD} = \frac{15}{\sin 5^\circ} \cdot \sin 35^\circ \cdot \sin 40^\circ \\ \approx 63,45 (\text{m}).
$$

> *Hình 3.3*

**Nhận xét.** Việc sử dụng các hệ thức lượng trong tam giác giúp ta có thể giải được những bài toán về đo đạc trong thực tế, như đo chiều cao của một vật thể, đo khoảng cách giữa hai điểm mà không thể đo trực tiếp được (xem bài tập 3.10, 3.11, 3.12).
## C – Bios tập

3.7. Cho tam giác $ABC$ có $\hat{A} = 45^\circ$, $\hat{C} = 30^\circ$ và $c = 12$.
- a) Tính độ dài các cạnh còn lại của tam giác.
- b) Tính độ dài bán kính đường tròn ngoại tiếp của tam giác.
- c) Tính diện tích của tam giác.
- d) Tính độ dài các đường cao của tam giác.
3.8. Tam giác $ABC$ có $a = 19$, $b = 6$ và $c = 15$.
- a) Tính $\cos A$.
- b) Tính diện tích tam giác.
- c) Tính độ dài đường cao $h_c$.
- d) Tính độ dài bán kính đường tròn nội tiếp của tam giác.
---
*38*

- 3.9. Cho tam giác $ABC$ có $a = 4$, $\hat{C} = 60^\circ$, $b = 5$.
- a) Tính các góc và cạnh còn lại của tam giác.
- b) Tính diện tích của tam giác.
- c) Tính độ dài đường trung tuyến kẻ từ định $A$ của tam giác.
- 3.10. Một tàu cá xuất phát từ đảo $A$, chạy 50 km theo hướng $N24^\circ E$ đến đảo $B$ để lấy thêm ngư cụ, rồi chuyển hướng $N36^\circ W$ chạy tiếp 130 km đến ngư trường $C$.
- a) Tính khoảng cách từ vị trí xuất phát $A$ đến $C$ (làm tròn đến hàng đơn vị, theo đơn vị đo kilômét).
- b) Tìm hướng từ $A$ đến $C$ (làm tròn đến hàng đơn vị, theo đơn vị độ).
- 3.11. Một tàu du lịch xuất phát từ Biển Đồ Sơn (Hải Phòng), chạy theo hướng $N80^\circ E$ với vận tốc 20 km/h. Sau khi đi được 30 phút, tàu chuyển sang hướng $E20^\circ S$ giữ nguyên vận tốc và chạy tiếp 36 phút nữa đến đảo Cát Bà. Hỏi khi đó tàu du lịch cách vị trí xuất phát bao nhiêu kilômet?
- 3.12. Một cây cổ thu mọc thẳng đứng bên lề một con dốc có độ dốc $10^\circ$ so với phương nằm ngang. Từ một điểm dưới chân dốc, cách gốc cây 31 m người ta nhìn định ngọn cây dưới một góc $40^\circ$ so với phương nằm ngang. Hãy tính chiều cao của cây.
- 3.13. Cho tam giác $ABC$. Chứng minh rằng:
$$
a) \cot A + \cot B + \cot C = \frac{a^2 + b^2 + c^2}{4S};
$$

$$
b) m_a^2 + m_b^2 + m_c^2 = \frac{3}{4}(a^2 + b^2 + c^2).
$$

- 3.14. Cho tam giác $ABC$ có hai trung tuyến kẻ từ $A$ và $B$ vuông góc. Chứng minh rằng:
$$
a) a^2 + b^2 = 5c^2;
$$

$$
b) \cot C = 2(\cot A + \cot B).
$$

- 3.15. Cho tam giác $ABC$ có các góc thoả mãn $\frac{\sin A}{1} = \frac{\sin B}{2} = \frac{\sin C}{\sqrt{3}}$. Tính số đo các góc của tam giác.
- 3.16. Cho tam giác $ABC$ có $S = 2R^2 \sin A \sin B$. Chứng minh rằng tam giác $ABC$ là một tam giác vuông.
---
*39*

## # BÀI TẬP CUỐI CHƯƠNG III

## A – Trắc nghiệm

- 3.17. Tam giác $ABC$ có $\hat{A} = 15^\circ$, $\hat{B} = 45^\circ$. Giá trị của $\tan C$ bằng
- A. $-\sqrt{3}$.
- B. $\sqrt{3}$.
- C. $\frac{1}{\sqrt{3}}$.
- D. $-\frac{1}{\sqrt{3}}$.
- 3.18. Trên mặt phẳng toạ độ $Oxy$, lấy điểm $M$ thuộc half đường tròn đơn vị sao cho $\widehat{xOM} = 135^\circ$. Tích hoành độ và tung độ của điểm $M$ bằng
- A. $\frac{1}{2\sqrt{2}}$.
- B. $\frac{1}{2}$.
- C. $-\frac{1}{2}$.
- D. $-\frac{1}{2\sqrt{2}}$.
- 3.19. Trên mặt phẳng toạ độ $Oxy$, lấy điểm $M$ thuộc half đường tròn đơn vị sao cho $\widehat{xOM} = 150^\circ$. $N$ là điểm đối xứng với $M$ qua trục tung. Giá trị của $\tan \widehat{xON}$ bằng
- A. $\frac{1}{\sqrt{3}}$.
- B. $-\frac{1}{\sqrt{3}}$.
- C. $\sqrt{3}$.
- D. $-\sqrt{3}$.
- 3.20. Cho góc nhọn $\alpha$ có $\tan \alpha = \frac{3}{4}$. Giá trị của tích $\sin \alpha \cdot \cos \alpha$ bằng
- A. $\frac{4}{3}$.
- B. $\frac{12}{25}$.
- C. $\frac{25}{12}$.
- D. $\frac{3}{4}$.
- 3.21. Cho góc $\alpha$ ($0^\circ < \alpha < 180^\circ$) thoả mãn $\sin \alpha + \cos \alpha = 1$. Giá trị của $\cot \alpha$ là
- A. 0.
- B. 1.
- C. -1.
- D. Không tồn tại.
- 3.22. Cho góc $\alpha$ thoả mãn $\sin \alpha + \cos \alpha = \sqrt{2}$. Giá trị của $\tan \alpha + \cot \alpha$ là
- A. 1.
- B. -2.
- C. 0.
- D. 2.
- 3.23. Trên mặt phẳng toạ độ $Oxy$ lấy điểm $M$ thuộc half đường tròn đơn vị, sao cho
$$
\cos \widehat{xOM} = -\frac{3}{5} \quad (\text{H.3.4}).
$$

Diện tích của tam giác $AOM$ bằng
- A. $\frac{4}{5}$.
- B. $\frac{2}{5}$.
- C. $\frac{3}{5}$.
- D. $\frac{3}{10}$.
> *Hình 3.4*

---
*40*

- 3.24. Trên mặt phẳng toạ độ Oxy lấy điểm M thuộc half đường tròn đơn vị, sao cho $\widehat{xOM} = 150^\circ$ (H.3.5). Lấy N đối xứng với M qua trục tung. Diện tích của tam giác MAN bằng
- A. $\frac{\sqrt{3}}{4}$.
- B. $\frac{\sqrt{3}}{2}$.
- C. $\sqrt{3}$.
- D. $2\sqrt{3}$.
> *Hình 3.5*

- 3.25. Cho $\cos \alpha = \frac{1}{4}$. Giá trị của $P = \frac{\tan \alpha + 2 \cot \alpha}{2 \tan \alpha + 3 \cot \alpha}$ là
- A. $-\frac{17}{33}$.
- B. $\frac{17}{33}$.
- C. $\frac{1}{2}$.
- D. $\frac{16}{33}$.
- 3.26. Tam giác ABC có $a = 2, b = 3, c = 4$. Bán kính đường tròn ngoại tiếp của tam giác ABC là
- A. $R = \frac{\sqrt{15}}{2}$.
- B. $R = \frac{7}{\sqrt{15}}$.
- C. $R = \frac{\sqrt{15}}{6}$.
- D. $R = \frac{8}{\sqrt{15}}$.
- 3.27. Tam giác ABC có $a = 4, b = 5, c = 6$. độ dài đường cao $h_b$ bằng
- A. $\frac{3\sqrt{7}}{2}$.
- B. $\frac{3}{2\sqrt{7}}$.
- C. $\frac{3\sqrt{7}}{4}$.
- D. $\frac{3}{4\sqrt{7}}$.
- 3.28. Cho tam giác ABC có $a = 20, b = 16$ và $m_a = 10$. Diện tích của tam giác bằng
- A. 92.
- B. 100.
- C. 96.
- D. 88.
- 3.29. Tam giác ABC có $a = 14, b = 9$ và $m_a = 8$. độ dài đường cao $h_a$ bằng
- A. $\frac{24\sqrt{5}}{7}$.
- B. $\frac{12\sqrt{5}}{7}$.
- C. $12\sqrt{5}$.
- D. $24\sqrt{5}$.
---
*41*

- 3.30. Tam giác $ABC$ có $\hat{A} = 45^\circ$, $c = 6$, $\hat{B} = 75^\circ$.
Độ dài đường cao $h_b$ bằng
- A. $3\sqrt{2}$.
- B. $\frac{3}{\sqrt{2}}$.
- C. $6\sqrt{2}$.
- D. $2\sqrt{3}$.
- 3.31. Tam giác $ABC$ có $\hat{A} = 45^\circ$, $c = 6$, $\hat{B} = 75^\circ$.
Độ dài bán kính đường tròn ngoại tiếp của tam giác bằng
- A. $8\sqrt{3}$.
- B. $2\sqrt{3}$.
- C. $6\sqrt{3}$.
- D. $4\sqrt{3}$.
- 3.32. Tam giác $ABC$ có diện tích $S = 2R^2 \cdot \sin B \sin C$, với $R$ là độ dài bán kính đường tròn ngoại tiếp của tam giác. Số đo góc $A$ bằng
- A. $60^\circ$.
- B. $90^\circ$.
- C. $30^\circ$.
- D. $75^\circ$.
- 3.33. Tam giác $ABC$ có $AB = \sqrt{5}$, $AC = \sqrt{2}$ và $\hat{C} = 45^\circ$.
Độ dài cạnh $BC$ bằng
- A. 3.
- B. 2.
- C. $\sqrt{3}$.
- D. $\sqrt{2}$.
- 3.34. Tam giác $ABC$ có $\hat{C} = 60^\circ$, $AC = 2$ và $AB = \sqrt{7}$.
Diện tích của tam giác $ABC$ bằng
- A. $\frac{\sqrt{3}}{2}$.
- B. $3\sqrt{3}$.
- C. $\frac{3\sqrt{3}}{2}$.
- D. $\sqrt{3}$.
- 3.35. Tam giác $ABC$ có $\hat{A} = 60^\circ$, $AB = 3$ và $BC = 3\sqrt{3}$.
Độ dài bán kính đường tròn nội tiếp của tam giác $ABC$ là
- A. $\frac{3(\sqrt{3} - 1)}{2}$.
- B. $\frac{3(\sqrt{3} + 1)}{2}$.
- C. $\frac{\sqrt{3} - 1}{2}$.
- D. $\sqrt{3} - 1$.
---
*42*

- 3.36. Một ca nô xuất phát từ cảng A, chạy theo hướng đông với vận tốc 60 km/h. cùng lúc đó, một mess, xuất phát từ A, chạy theo hướng N30°E với vận tốc 50 km/h. Sau 2 giờ, hai mess cách nhau bao nhiêu kilômét?
- A. 110 km.
- B. 112 km.
- C. 111,4 km.
- D. 110,5 km.
- 3.37. Một người đứng trên đài quan sát đặt ở cuối một đường đưa thẳng. Ở độ cao 6 m so với mặt đường đưa, tại một thời điểm người đó nhìn hai vận động viên A và B dưới các góc tương ứng là 60° và 30°, so với phương nằm ngang (H.3.6). Khoảng cách giữa hai vận động viên A và B (làm tròn đến hàng đơn vị, theo đơn vị mét) tại thời điểm đó là
> *Hình 3.6*

- A. 8 m.
- B. 7 m.
- C. 6 m.
- D. 9 m.
## B – Tự luận

- 3.38. Cho góc tù $\alpha$ có $\sin \alpha = \frac{1}{3}$.
- a) Tính $\cos \alpha, \tan \alpha, \cot \alpha$.
- b) Tính giá trị của các biểu thức :
$$
A = \sin \alpha \cdot \cot(180^{\circ} - \alpha) + \cos(180^{\circ} - \alpha) \cdot \cot(90^{\circ} - \alpha);
$$

$$
B = \frac{3(\sin \alpha + \sqrt{2} \cdot \cos \alpha) - 2}{\sin \alpha - \sqrt{2} \cdot \cos \alpha}.
$$

- 3.39. Cho $\sin 15^{\circ} = \frac{\sqrt{6} - \sqrt{2}}{4}$.
- a) Tính $\sin 75^{\circ}, \cos 105^{\circ}, \tan 165^{\circ}$.
- b) Tính giá trị của biểu thức
$$
A = \sin 75^{\circ} \cdot \cos 165^{\circ} + \cos 105^{\circ} \cdot \sin 165^{\circ}.
$$

- 3.40. Cho tam giác ABC có AB = 1, BC = 2 và $\widehat{ABC} = 60^{\circ}$. Tính độ dài cạnh và số đo các góc còn lại của tam giác.
---
*43*

