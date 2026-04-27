# Bai 18 Luỹ thua với số mũ thực

================================================================================

## MỤC LỤC

Trang
<table><tr><td>Chương VI. HÀM SỐ MỮ VÀ HÀM SỐ LÔGARIT</td><td>4</td></tr><tr><td>Bài 18. Luỹ thua với số mũ thực</td><td>4</td></tr><tr><td>Bài 19. Lôgarit</td><td>8</td></tr><tr><td>Bài 20. Hàm số mũ và hàm số lôgarit</td><td>11</td></tr><tr><td>Bài 21. Phương trình, bất phương trình mũ và lôgarit</td><td>16</td></tr><tr><td>Bài tập cuối chương VI</td><td>20</td></tr><tr><td>Chương VII. QUAN HỆ VUÔNG GÓC TRONG KHÔNG GIAN</td><td>24</td></tr><tr><td>Bài 22. Hai đường thẳng vuông góc</td><td>24</td></tr><tr><td>Bài 23. Đường thẳng vuông góc với mặt phẳng</td><td>26</td></tr><tr><td>Bài 24. Phép chiếu vuông góc. Góc giữa đường thẳng và mặt phẳng</td><td>29</td></tr><tr><td>Bài 25. Hai mặt phẳng vuông góc</td><td>31</td></tr><tr><td>Bài 26. Khoảng cách</td><td>35</td></tr><tr><td>Bài 27. Thế tích</td><td>38</td></tr><tr><td>Bài tập cuối chương VII</td><td>41</td></tr><tr><td>Chương VIII. CÁC QUY TẮC TÍNH XÁC SUẤT</td><td>44</td></tr><tr><td>Bài 28. Biến cố hợp, biến cố giao, biến cố độc lập</td><td>44</td></tr><tr><td>Bài 29. Công thức cộng xác suất</td><td>47</td></tr><tr><td>Bài 30. Công thức nhân xác suất cho hai biến cố độc lập</td><td>49</td></tr><tr><td>Bài tập cuối chương VIII</td><td>51</td></tr><tr><td>Chương IX. ĐẠO HÀM</td><td>54</td></tr><tr><td>Bài 31. Định nghĩa và ý nghĩa của đạo hàm</td><td>54</td></tr><tr><td>Bài 32. Các quy tắc tính đạo hàm</td><td>58</td></tr><tr><td>Bài 33. Đạo hàm cấp hai</td><td>61</td></tr><tr><td>Bài tập cuối chương IX</td><td>63</td></tr><tr><td>Bài tập ôn tập cuối năm</td><td>66</td></tr><tr><td>LỜI GIẢI – HƯỚNG DẪN – ĐÁP SỐ</td><td>73</td></tr><tr><td>Chương VI</td><td>73</td></tr><tr><td>Chương VII</td><td>86</td></tr><tr><td>Chương VIII</td><td>103</td></tr><tr><td>Chương IX</td><td>111</td></tr></table>
---
*3*

CHƯƠNG VI HÀM SỐ MỮ VÀ HÀM SỐ LÔGARIT
## BÀI 18 LUỸ THỦA VỚI SỐ MỮ THỰC

## A – Kiến thức cần nhớ

- 1. Cho $n$ là một số nguyên dương. Ta định nghĩa:
Với $a$ là số thực tuỳ ý:
$$
a^n = \underbrace{a \cdot a \dots a}_{n \text{�a số}}
$$

Với $a$ là số thực khác 0:
$$
a^0 = 1; a^{-n} = \frac{1}{a^n}.
$$

Trong biểu thức $a^m$, $a$ gọi là cơ số, $m$ gọi là số mũ.
- 2. Cho số thực $a$ dương và số hữu tỉ $r = \frac{m}{n}$, trong đó $m$ là một số nguyên và $n$ là số nguyên dương. Luỹ thửa của $a$ với số mũ $r$, kí hiệu là $a^r$, xác định bởi $a^r = a^{\frac{m}{n}} = \sqrt[n]{a^m}$.
- 3. Cho $a$ là số thực dương và $\alpha$ là một số vô tỉ. Xét dãy số hữu tỉ $(r_n)$ mà $\lim_{n \to +\infty} r_n = \alpha$. Khi đó, dãy số $(a^{r_n})$ có giới hạn xác định và không phụ thuộc vào dãy số hữu tỉ $(r_n)$ đã chọn. Giới hạn đó gọi là luỹ thửa của $a$ với số mũ $\alpha$, kí hiệu là $a^\alpha$.
$$
a^{\alpha} = \lim_{n \to +\infty} a^{r_n}.
$$

Chú ý. Luỹ thửa với số mũ thực (của một số dương) có đầy đủ các tính chất như luỹ thửa với số mũ nguyên.
---
*4*

## B - Ví dụ

Ví dụ 1. (Tính toán biểu thức số) Thực hiện phép tính sau:
$$
A = 27^{\frac{2}{3}} + \left(\frac{1}{16}\right)^{-0,75} - 36^{0,5} + (\sqrt{2})^{0}.
$$

Giải
Ta tính lần lượt các luỹ thua như sau:
$$
27^{\frac{2}{3}} = (3^3)^{\frac{2}{3}} = 3^2 = 9;
$$

$$
\left(\frac{1}{16}\right)^{-0,75} = (2^{-4})^{-0,75} = 2^3 = 8;
$$

$$
36^{0,5} = (6^2)^{0,5} = 6;
$$

$$
(\sqrt{2})^{0} = 1.
$$

$$
\text{Do đó } A = 9 + 8 - 6 + 1 = 12.
$$

Ví dụ 2. (Rút gọn biểu thức) Cho $a$ và $b$ là hai số dương. Rút gọn biểu thức sau:
$$
A = \left( \frac{a^{\sqrt{2}}}{b^{\sqrt{2}-1}} \right)^{\sqrt{2}+1} \cdot \frac{a^{-1-\sqrt{2}}}{b^{-1}}.
$$

Giải
$$
\text{Ta có: } \left( \frac{a^{\sqrt{2}}}{b^{\sqrt{2}-1}} \right)^{\sqrt{2}+1} = \frac{(a^{\sqrt{2}})^{\sqrt{2}+1}}{(b^{\sqrt{2}-1})^{\sqrt{2}+1}} = \frac{a^{\sqrt{2}(\sqrt{2}+1)}}{b}.
$$

Thay vào biểu thức $A$, ta được:
$$
A = \frac{a^{\sqrt{2}(\sqrt{2}+1)}}{b} \cdot \frac{a^{-1-\sqrt{2}}}{b^{-1}} = a^{2+\sqrt{2}} \cdot a^{-1-\sqrt{2}} = a^{(2+\sqrt{2})+(-1-\sqrt{2})} = a.
$$

$$
\text{Vậy } A = a.
$$

Ví dụ 3. (Vận dụng thực tiễn) Giả sử cường độ ánh sáng $I$ dưới mặt biển giảm dần theo độ sâu theo công thức $I = I_0 \cdot a^d$,
trong đó $I_0$ là cường độ ánh sáng tại mặt nước biển,
$a$ là một hằng số dương,
$d$ là độ sâu tính từ mặt nước biển (tính bằng mét).
- a) Ở một vùng biển cường độ ánh sáng tại độ sâu 1 m bằng 95% cường độ ánh sáng tại mặt nước biển. Tìm giá trị của hằng số $a$.
- b) At độ sâu 15 m ở vùng biển đó, cường độ ánh sáng bằng bao nhiêu phần trăm so với cường độ ánh sáng tại mặt nước biển? (Làm tròn kết quả đến hàng đơn vị).
---
*5*

## Giải

a) Từ giả thiết, ta có $d = 1$ và $l = \frac{95}{100}l_0$.
Thay vào biểu thức $l = l_0 \cdot a^d$, ta được: $a^d = \frac{l}{l_0} = \frac{95}{100}$.
Mà $d = 1$ nên $a = \frac{95}{100} = \frac{19}{20}$. Vì $a = \frac{19}{20}$.
b) Từ giả thiết, ta có $d = 15$.
Thay $d = 15$ và $a = \frac{19}{20}$ vào công thức $l = l_0 \cdot a^d$, ta được:
$$
\frac{l}{l_0} = a^d = \left(\frac{19}{20}\right)^{15} \approx 0,46.
$$

Như vậy, tại độ sâu 15 m ở vùng biển đó, cường độ ánh sáng bằng khoảng 46% cường độ ánh sáng tại mặt nước biển.
## C - Bios

## 6.1. Tính:

- a) $\sqrt[3]{-27}$;
- b) $25^{\frac{3}{2}}$;
- c) $32^{\frac{2}{5}}$;
- d) $(\frac{27}{8})^{\frac{2}{3}}$.
## 6.2. So sánh cơ số $a$ ($a > 0$) với 1, biết rằng:

- a) $a^{\frac{3}{4}} > a^{\frac{5}{6}}$;
- b) $a^{\frac{11}{6}} < a^{\frac{15}{8}}$.
## 6.3. Rút snगन कर कर कर कर

- a) $\sqrt[5]{32x^{15}y^{20}}$;
- b) $6\sqrt[3]{9x^2} \cdot 3\sqrt[3]{24x}$.
## 6.4. Rút snगन कर कर कर कर

- a) $2\sqrt{12} - 3\sqrt{27} + 2\sqrt{48}$;
- b) $8xy - \sqrt{25x^2y^2} + \sqrt[3]{8x^3y^3} \ (x > 0, y > 0)$.
## 6.5. Cho $a$ là số thực dương. Rút snगन कर कर कर कर

- a) $(a^{\sqrt{6}})^{\sqrt{24}}$;
- b) $a^{\sqrt{2}} (\frac{1}{a})^{\sqrt{2}-1}$;
- c) $a^{-\sqrt{3}} : a^{(\sqrt{3}-1)^2}$;
- d) $\sqrt[3]{a} \cdot \sqrt[4]{a} \cdot \sqrt[12]{a^5}$.
---
*6*

