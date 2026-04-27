# Bai 08 Biểu thức toạ độ của các phép toán vecto

================================================================================

- 2.15. Trong không gian $Oxyz$, xác định toạ độ của vecto $\overline{AB}$ trong mỗi trường hợp sau:
- a) $A(0; 0; 0)$ và $B(4; 2; -5)$;
- b) $A(1; -3; 7)$ và $B(1; -3; 7)$;
- c) $A(5; 4; 9)$ và $B(-5; 7; 2)$.
- 2.16. Trong không gian $Oxyz$, xác định toạ độ của điểm $A$ trong mỗi trường hợp sau:
- a) $A$ trùng với gốc toạ độ;
- b) $A$ nằm trên tia $Ox$ và $OA = 2$;
- c) $A$ nằm trên tia đối của tia $Oy$ và $OA = 3$.
- 2.17. Trong không gian $Oxyz$, cho hình hợp chữ nhật $ABCD.A'B'C'D'$ có đỉnh $A$ trùng với gốc $O$ và các đỉnh $D, B, A'$ có toạ độ lần lượt là $(2; 0; 0), (0; 4; 0), (0; 0; 3)$ (H.2.45). Xác định toạ độ của các đỉnh còn lại của hình hợp chữ nhật.
> *Hình 2.45*

- 2.18. Trong không gian $Oxyz$, cho hình hợp $OABC.O'A'B'C'$ có $A(1; 1; -1), B(0; 3; 0), C'(2; -3; 6)$.
- a) Xác định toạ độ của điểm $C$.
- b) Xác định toạ độ các đỉnh còn lại của hình hợp.
- 2.19. Trong Vận dụng 2, hãy giải thích vì sao tại mỗi thời điểm chiếc máy bay di chuyển trên đường bằng thì toạ độ của nó luôn có dạng $(x; y; 0)$ với $x, y$ là hai số thực nào đó.
## Em có biết?

Tên gọi “toạ độ Descartes” được lấy theo tên của nhà toán học người , René Descartes, nhằm ghi nhớ những đóng góp của ông trong Hình học. Như đã biết, toạ độ Descartes xác định duy nhất vị trí của một điểm trong không gian.
Bên cạnh toạ độ Descartes, toạ độ cầu với vai trò tương tự cũng thường được sử dụng và được định nghĩa như sau: Với mỗi điểm $M$ trong không gian $Oxyz$, gọi $M'$ là hình chiếu vuông góc của $M$ trên mặt phẳng ($Oxy$). Gọi $r$ là khoảng cách từ $O$ đến $M$, gọi $\theta (0 \le \theta \le 2\pi)$ là số đo của góc lượng giác (trong mặt phẳng ($Oxy$)) có tia đâu là $Ox$, tia cuối là $OM'$ và gọi $\phi (0 \le \phi \le \pi)$ là số đo của góc tạo bởi hai tia $OM$ và $Oz$ (H.2.46). Bộ ba $(r; \theta; \phi)$ được gọi là toạ độ cầu của điểm $M$, trong đó $r$ là bán kính, $\theta$ là góc phương vị hay góc kinh độ và $\phi$ là góc cực của $M$.
> *René Descartes (1596 – 1650), nhà triết học, toán học người*

---
*65*

Toạ độ cầu $(r; \theta; \phi)$ và toạ độ Descartes $(x; y; z)$ của $M$ liên hệ với nhau qua các công thức:
$$
\begin{cases} r = \sqrt{x^2 + y^2 + z^2} \\ \tan\theta = \frac{y}{x} \\ \cos\phi = \frac{z}{\sqrt{x^2 + y^2 + z^2}} \end{cases} \quad \text{và} \quad \begin{cases} x = r \cos\theta \sin\phi \\ y = r \sin\theta \sin\phi \\ z = r \cos\phi. \end{cases}
$$

> *Hình 2.46*

Trong một số trường hợp, người ta thay góc cực $\phi$ bởi góc nâng (hay góc vĩ độ) $\varphi = \frac{\pi}{2} - \phi$ ($-\frac{\pi}{2} \le \varphi \le \frac{\pi}{2}$). Khi đó toạ độ cầu $(r; \theta; \phi)$ và toạ độ Descartes $(x; y; z)$ cũng được liên hệ với nhau bởi các công thức tương tự như trên.
Toạ độ cầu thuận tiện cho việc tính toán trên mặt cầu và trên một số đối tượng có tính đối xứng, do đó, được sử dụng phổ biến trong toán học, vật lí, địa lí và thiên văn. Cơ quan Hàng không và Vũ trụ Hoa Kỳ NASA (National Aeronautics and Space Administration) sử dụng toạ độ địa hình (Topodetic coordinates), một dạng tương tự của toạ độ cầu, trong việc xác định vị trí của vật thể trong không gian.
---
*66*

Bài 8
BIỂU THỨC TOẠ ĐỘ CỦA CÁC PHÉP TOÁN VECTƠ
## KIẾN THỨC, KĨ NĂNG

- NHận biết biểu thức toạ độ của các phép toán vecto trong không gian, thể hiện các phép toán vecto theo toạ độ, xác định độ dài của một vecto khi biết toạ độ hai đâu mút.
- Vận dụng biểu thức toạ độ của các phép toán vecto để giải một số bài toán có liên quan đến thực tiễn.
Những căn nhà gỗ trong Hình 2.47a được phác thảo dưới dạng một hình lăng trụ đứng tam giác OAB. O'A'B' như trong Hình 2.47b. Với hệ trục toạ độ Oxyz thể hiện như Hình 2.47b (đơn vị đo lấy theo centimét), hai điểm A' và B' có toạ độ lần lượt là (240; 450; 0) và (120; 450; 300). Từ những thông tin trên, có thể tính được kích thước mỗi chiều của những căn nhà gỗ hay không?
> *a)*

> *b)*

Hình 2.47
## 1. BIỂU THỨC TOẠ ĐỘ CỦA PHÉP CỘNG HAI VECTƠ, PHÉP TRỬ HAI VECTƠ, PHÉP NHÂN MỘT SỐ VỚI MỘT VECTƠ

HĐ1. Hình thành biểu thức toạ độ của phép cộng hai vecto, phép trừ hai vecto, phép nhân một số với một vecto trong không gian
Trong không gian Oxyz, cho hai vecto $\vec{a} = (1; 0; 5)$ và $\vec{b} = (1; 3; 9)$.
- a) Biểu diễn hai vecto $\vec{a}$ và $\vec{b}$ qua các vecto đơn vị $\vec{i}, \vec{j}, \vec{k}$.
- b) Biểu diễn hai vecto $\vec{a} + \vec{b}$ và $2\vec{a}$ qua các vecto đơn vị $\vec{i}, \vec{j}, \vec{k}$, từ đó xác định toạ độ của hai vecto đó.
Trong không gian Oxyz, cho hai vecto $\vec{a} = (x; y; z)$ và $\vec{b} = (x'; y'; z')$. Ta có:
$$
\vec{a} + \vec{b} = (x + x'; y + y'; z + z');
$$

$$
\vec{a} - \vec{b} = (x - x'; y - y'; z - z');
$$

$$
\vec{k}\vec{a} = (kx; ky; kz) \text{ với } k \text{ là một số thực.}
$$

Nếu toạ độ của vecto $\vec{a}$ là $(x; y; z)$ thì toạ độ của vecto đối của $\vec{a}$ là gì?
---
*67*

Nhận xét. Vecto $\vec{a} = (x; y; z)$ cùng phương với vecto $\vec{b} = (x'; y'; z') \neq \vec{0}$ khi và chỉ khi tồn tại
$$
\text{số thực } k \text{ sao cho } \begin{cases} x = kx' \\ y = ky' \\ z = kz' \end{cases}
$$

» Ví dụ 1. Trong không gian Oxyz, cho hai vecto $\vec{a} = (2; 1; 5)$ và $\vec{b} = (2; 2; 1)$. Tìm toạ độ của mỗi vecto sau:
a) $\vec{a} - \vec{b}$;

b) $3\vec{a} + 2\vec{b}$.

Giải
a) Vì $\vec{a} = (2; 1; 5)$ và $\vec{b} = (2; 2; 1)$ nên $\vec{a} - \vec{b} = (2-2; 1-2; 5-1) = (0; -1; 4)$.

b) Ta có $3\vec{a} = (3 \cdot 2; 3 \cdot 1; 3 \cdot 5) = (6; 3; 15)$ và $2\vec{b} = (2 \cdot 2; 2 \cdot 2; 2 \cdot 1) = (4; 4; 2)$.

Do đó $3\vec{a} + 2\vec{b} = (6+4; 3+4; 15+2) = (10; 7; 17)$.

» Lpolation tập 1. Trong không gian Oxyz, cho ba vecto $\vec{u} = (1; 8; 6)$, $\vec{v} = (-1; 3; -2)$ và $\vec{w} = (0; 5; 4)$. Tìm toạ độ của vecto $\vec{u} - 2\vec{v} + \vec{w}$.
» HĐ2. thiết lập toạ độ trung điểm đoạn thẳng, toạ độ trọng tâm tam giác
Trong không gian Oxyz, cho tam giác $ABC$ có $A(x_A; y_A; z_A)$, $B(x_B; y_B; z_B)$ và $C(x_C; y_C; z_C)$.
- a) Gọi $M$ là trung điểm của đoạn thẳng $AB$. Tìm toạ độ của $M$ theo toạ độ của $A$ và $B$.
- b) Gọi $G$ là trọng tâm của tam giác $ABC$. Tìm toạ độ của $G$ theo toạ độ của $A$, $B$ và $C$.
Ta đã biết:
$$
\overline{OM} = \frac{1}{2}(\overline{OA} + \overline{OB});
$$

$$
\overline{OG} = \frac{1}{3}(\overline{OA} + \overline{OB} + \overline{OC}).
$$

Trong không gian Oxyz, cho ba điểm không thẳng hàng $A(x_A; y_A; z_A)$, $B(x_B; y_B; z_B)$ và $C(x_C; y_C; z_C)$. Khi đó:
- Toạ độ trung điểm của đoạn thẳng $AB$ là $\left(\frac{x_A + x_B}{2}; \frac{y_A + y_B}{2}; \frac{z_A + z_B}{2}\right)$;
- Toạ độ trọng tâm của tam giác $ABC$ là $\left(\frac{x_A + x_B + x_C}{3}; \frac{y_A + y_B + y_C}{3}; \frac{z_A + z_B + z_C}{3}\right)$.
» Ví dụ 2. Trong không gian Oxyz, cho ba điểm $A(1; 2; 3)$, $B(3; 2; 1)$ và $C(2; -1; 5)$. Tìm toạ độ trung điểm $M$ của đoạn thẳng $AB$ và toạ độ trọng tâm $G$ của tam giác $ABC$.
Giải
Vì $M$ là trung điểm của đoạn thẳng $AB$ nên toạ độ của điểm $M$ là $\left(\frac{1+3}{2}; \frac{2+2}{2}; \frac{3+1}{2}\right)$, suy ra $M(2; 2; 2)$.
Vì $G$ là trọng tâm của tam giác $ABC$ nên toạ độ của điểm $G$ là $\left(\frac{1+3+2}{3}; \frac{2+2+(-1)}{3}; \frac{3+1+5}{3}\right)$, suy ra $G(2; 1; 3)$.
---
*68*

L induy tập 2. Trong không gian Oxyz, cho ba điểm A(2; 9; -1), B(9; 4; 5) và G(3; 0; 4). Tìm toạ độ điểm C sao cho tam giác ABC nhận G là trọng tâm.
## 2. BIỂU THỨC TOẠ ĐỘ CỦA TÍCH VÔ HƯỚNG

H03. thiết lập biểu thức toạ độ của tích vô hướng trong không gian
Trong không gian Oxyz, cho hai vecto $\vec{a} = (x; y; z)$ và $\vec{b} = (x'; y'; z')$.
a) Giải thích vì sao $\vec{i} \cdot \vec{i} = 1$ và $\vec{i} \cdot \vec{j} = \vec{i} \cdot \vec{k} = 0$.
b) sử dụng biểu diễn $\vec{a} = x\vec{i} + y\vec{j} + z\vec{k}$ để tính các tích vô hướng $\vec{a} \cdot \vec{i}$, $\vec{a} \cdot \vec{j}$ và $\vec{a} \cdot \vec{k}$.
c) sử dụng biểu diễn $\vec{b} = x'\vec{i} + y'\vec{j} + z'\vec{k}$ để tính tích vô hướng $\vec{a} \cdot \vec{b}$.
Trong không gian Oxyz, tích vô hướng của hai vecto $\vec{a} = (x; y; z)$ và $\vec{b} = (x'; y'; z')$ được xác định bởi công thức:
$$
\vec{a} \cdot \vec{b} = xx' + yy' + zz'.
$$

## Nhận xét

- Hai vecto $\vec{a}$ và $\vec{b}$ vuông góc với nhau nếu và chỉ nếu $xx' + yy' + zz' = 0$.
- Nếu $\vec{a} = (x; y; z)$ thì $|\vec{a}| = \sqrt{\vec{a} \cdot \vec{a}} = \sqrt{x^2 + y^2 + z^2}$.
- Nếu $\vec{a} = (x; y; z)$ và $\vec{b} = (x'; y'; z')$ là hai vecto khác $\vec{0}$ thì
$$
\cos(\vec{a}, \vec{b}) = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}| \cdot |\vec{b}|} = \frac{xx' + yy' + zz'}{\sqrt{x^2 + y^2 + z^2} \cdot \sqrt{x'^2 + y'^2 + z'^2}}
$$

Ví dụ 3. Trong không gian Oxyz, cho hai vecto $\vec{a} = (1; 4; 2)$ và $\vec{b} = (-4; 1; 0)$.
a) Tính $\vec{a} \cdot \vec{b}$ và cho biết hai vecto $\vec{a}$ và $\vec{b}$ có vuông góc với nhau hay không.
b) Tính độ dài của vecto $\vec{a}$.
## Giải

a) Ta có: $\vec{a} \cdot \vec{b} = 1 \cdot (-4) + 4 \cdot 1 + 2 \cdot 0 = 0$. Do đó, hai vecto $\vec{a}$ và $\vec{b}$ vuông góc với nhau.
b) độ dài của vecto $\vec{a}$ là $|\vec{a}| = \sqrt{1^2 + 4^2 + 2^2} = \sqrt{21}$.
L induy tập 3. Trong Ví dụ 3, tính $(\vec{a} + \vec{b})^2$.
Ví dụ 4. Cho hình chóp S.ABCD có đáy ABCD là hình chữ nhật và SA vuông góc với mặt phẳng (ABCD). Giả sử $SA = 2$, $AB = 3$, $AD = 4$. Xét hệ toạ độ Oxyz với O trùng A và các tia Ox, Oy, Oz lần lượt trùng với các tia AB, AD, AS (H.2.48).
a) Xác định toạ độ của các điểm S, A, B, C, D.
b) Tính BD và SC.
c) Tính $(\vec{BD}, \vec{SC})$.
## Giải

a) Vì A trùng gốc toạ độ nên $A(0; 0; 0)$. Vì B thuộc tia Ox và $AB = 3$ nên $B(3; 0; 0)$. Vì D thuộc tia Oy và $AD = 4$ nên $D(0; 4; 0)$. Vì S thuộc tia Oz và $AS = 2$ nên $S(0; 0; 2)$. Vì hình chiếu của C lên các trục Ox, Oy, Oz lần lượt là B, D, A nên $C(3; 4; 0)$.
> *Hình 2.48*

---
*69*

$$
\text{b) Ta có } \overline{BD} = (0-3; 4-0; 0-0) = (-3; 4; 0), \text{ suy ra } BD = |\overline{BD}| = \sqrt{(-3)^2 + 4^2 + 0^2} = 5.
$$

$$
\text{Ta có } \overline{SC} = (3-0; 4-0; 0-2) = (3; 4; -2), \text{ suy ra } SC = |\overline{SC}| = \sqrt{3^2 + 4^2 + (-2)^2} = \sqrt{29}.
$$

$$
\text{c) Ta có } \cos(\overline{BD}, \overline{SC}) = \frac{\overline{BD} \cdot \overline{SC}}{|\overline{BD}| \cdot |\overline{SC}|} = \frac{(-3) \cdot 3 + 4 \cdot 4 + 0 \cdot (-2)}{5\sqrt{29}} = \frac{7}{5\sqrt{29}}, \text{ suy ra } (\overline{BD}, \overline{SC}) \approx 74,9^{\circ}.
$$

$$
\text{Chú ý. Nếu } A(x_A; y_A; z_A) \text{ và } B(x_B; y_B; z_B) \text{ thì } AB = |\overline{AB}| = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2 + (z_B - z_A)^2}.
$$

$$
\text{Đặc biệt, khi } B \text{ O ta nhận được công thức } OA = \sqrt{x_A^2 + y_A^2 + z_A^2}.
$$

L induy tập 4. Trong không gian Oxyz, cho A(0; 2; 1), B(3; -2; 1) và C(-2; 5; 7).
a) Tính chu vi của tam giác ABC.
b) Tính $\overline{BAC}$.
## 3. VẬN DỤNG TOẠ ĐỘ CỦA VECTƠ TRONG MỘT SỐ BÀI TOÁN CÓ LIÊN QUAN ĐẾN THỰC TIỂN

Ví dụ 5. Trong không gian với một hệ trục toạ độ cho trước (đơn vị đo lấy theo kilômét), ra đa phát hiện mộtchiếcmáybay di chuyển với vận tốc và hướng không đổi từ điểm A(800; 500; 7) đến điểm B (940; 550; 8) trong 10 phút. Nếu máy bay tiếp tục giữ nguyên vận tốc và hướng bay thì toạ độ của máy bay sau 5 phút tiếp theo là gì?
> *Hình 2.49*

Giải (H.2.49)
Gọi $C(x; y; z)$ là vị trí của máy bay sau 5 phút tiếp theo. Vì hướng của máy bay không đổi nên $\overline{AB}$ và $\overline{BC}$ cùng hướng. Do vận tốc của máy bay không đổi và thời gian bay từ A đến B gấp đổi thời gian bay từ B đến C nên $AB = 2BC$.
$$
\text{Do đó } \overline{BC} = \frac{1}{2} \overline{AB} = \left( \frac{940-800}{2}; \frac{550-500}{2}; \frac{8-7}{2} \right) = (70; 25; 0,5).
$$

$$
\text{Mặt khác, } \overline{BC} = (x - 940; y - 550; z - 8) \text{ nên } \begin{cases} x - 940 = 70 \\ y - 550 = 25 \\ z - 8 = 0,5. \end{cases}
$$

$$
\text{Từ đó } \begin{cases} x = 1010 \\ y = 575 \\ z = 8,5 \end{cases} \text{ và vì vậy } C(1010; 575; 8,5).
$$

Vậy toạ độ của máy bay sau 5 phút tiếp theo là (1010; 575; 8,5).
---
*70*

- Luyên tập 5. Với các giả thiết như trong Ví dụ 5, hãy xác định toạ độ của chiếc máy bay sau 10 phút tiếp theo (tính từ thời điểm máy bay ở điểm B).
- Ví dụ 6. Hãy trả lời câu hỏi trong tình huống mở đầu.
Giải. Vì điểm $A'$ có toạ độ là (240; 450; 0) nên khoảng cách từ $A'$ đến các trục $Ox, Oy$ lần lượt là 450 cm và 240 cm. Suy ra $A'A = 450$ cm và $A'O' = 240$ cm. Từ giả thiết suy ra $\overline{A'B'} = (-120; 0; 300)$, do đó $A'B' = |\overline{A'B'}| = \sqrt{(-120)^2 + 0^2 + 300^2} = 60\sqrt{29} \approx 323$ (cm).
Vì $O'O = A'A = 450$ cm và $O'$ nằm trên trục $Oy$ nên toạ độ của điểm $O'$ là (0; 450; 0).
Do đó $\overline{O'B'} = (120; 0; 300)$ và $O'B' = |\overline{O'B'}| = \sqrt{120^2 + 0^2 + 300^2} = 60\sqrt{29} \approx 323$ (cm).
Vậy mỗi căn nhà gỗ có chiều dài là 450 cm, chiều rộng là 240 cm, mỗi cạnh bên của mặt tiền có độ dài là 323 cm.
Góc $\alpha$ chính là góc giữa mặt bên của căn nhà gỗ và mặt đất.
- Luyên tập 6. Trong tình huống mở đầu, hãy tính độ lớn của góc $\alpha$.
- Ví dụ 7. Hai chiếc khinh khí cầu bay lên từ cùng một địa điểm. Chiếc thứ nhất nằm cách điểm xuất phát 2 km về phía nam và 1 km về phía đông, đồng thời cách mặt đất 0,5 km. Chiếc thứ hai nằm cách điểm xuất phát 1 km về phía bắc và 1,5 km về phía Tây, đồng thời cách mặt đất 0,8 km.
Chọn hệ trục toạ độ $Oxyz$ với gốc $O$ đặt tại điểm xuất phát của hai khinh khí cầu, mặt phẳng ($Oxy$) trùng với mặt đất với trục $Ox$ hướng về phía nam, trục $Oy$ hướng về phía đông và trục $Oz$ hướng thẳng đứng lên trời (H.2.50), đơn vị đo lấy theo kilômét.
- a) Tìm toạ độ của mỗi chiếc khinh khí cầu đối với hệ toạ độ đã chọn.
- b) Xác định khoảng cách giữa hai khinh khí cầu (làm tròn kết quả đến chữ số thập phân thứ hai).
> *Hình 2.50*

Giải
- a) Chiếc khinh khí cầu thứ nhất và thứ hai có toạ độ lần lượt là (2; 1; 0,5) và (-1; -1,5; 0,8).
- b) Khoảng cách giữa hai chiếc khinh khí cầu là
$$
\sqrt{(-1-2)^2 + (-1,5-1)^2 + (0,8-0,5)^2} = \sqrt{15,34} \approx 3,92 \text{ (km).}
$$

---
*71*

Luyên tập 7. Trong Ví dụ 7, khinh khí cầu thứ nhất hay thứ hai ở xa điểm xuất phát hơn? ra vì sao.
## BÀI TẬP

2.20. Trong không gian Oxyz, cho ba vecto $\vec{a} = (3; 1; 2)$, $\vec{b} = (-3; 0; 4)$ và $\vec{c} = (6; -1; 0)$.
a) Tìm toạ độ của các vecto $\vec{a} + \vec{b} + \vec{c}$ và $2\vec{a} - 3\vec{b} - 5\vec{c}$.
b) Tính các tích vô hướng $\vec{a} \cdot (-\vec{b})$ và $(2\vec{a}) \cdot \vec{c}$.
2.21. Trong không gian Oxyz, cho ba điểm $M(-4; 3; 3)$, $N(4; -4; 2)$ và $P(3; 6; -1)$.
a) Tìm toạ độ của các vecto $\overrightarrow{MN}$, $\overrightarrow{MP}$, từ đó chứng minh rằng ba điểm $M, N, P$ không thẳng hàng.
b) Tìm toạ độ của vecto $\overrightarrow{NM} + \overrightarrow{NP}$, từ đó suy ra toạ độ của điểm $Q$ sao cho tứ giác $MNPQ$ là hình bình hành.
c) Tính chu vi của hình bình hành $MNPQ$.
2.22. Trong không gian Oxyz, cho tam giác $ABC$ có $A(1; 0; 1)$, $B(0; -3; 1)$ và $C(4; -1; 4)$.
a) Tìm toạ độ trọng tâm của tam giác $ABC$.
b) Chứng minh rằng $\overrightarrow{BAC} = 90^\circ$.
c) Tính $\overrightarrow{ABC}$.
2.23. Một phòng học có thiết kế dạng hình chữ nhật với chiều dài là 8 m, chiều rộng là 6 m và chiều cao là 3 m. Một chiếc đèn được treo tại chính giữa trần nhà của phòng học. Xét hệ trục toạ độ Oxyz có gốc O trùng với một góc phòng và mặt phẳng (Oxy) trùng với mặt sàn, đơn vị đo được lấy theo mét (H.2.51). Hãy tìm toạ độ của điểm treo đèn.
> *Hình 2.51*

2.24. Trong không gian, xét hệ toạ độ Oxyz có gốc O trùng với vị trí của một giàn khoan trên biển, mặt phẳng (Oxy) trùng với mặt biển (được coi là phẳng) với trục Ox hướng về phía Tây, trục Oy hướng về phía Nam và trục Oz hướng thẳng đứng lên trời (H.2.52). Đơn vị đo trong không gian Oxyz lấy theo kilômét. Một chiếc ra đa đặt tại giàn khoan có phạm vi theo dõi là 30 km. Hỏi ra đa có thể phát hiện được một chiếc tàu thám hiểm có toạ độ là (25; 15; -10) đối với hệ toạ độ nói trên hay không? Hãy giải thích vì sao.
> *Hình 2.52*

---
*72*

