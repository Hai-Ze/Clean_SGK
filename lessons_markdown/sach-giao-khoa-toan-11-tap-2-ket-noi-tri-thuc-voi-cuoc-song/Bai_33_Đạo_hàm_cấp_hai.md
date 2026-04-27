# Bai 33 Đạo hàm cấp hai

================================================================================

## Ví dụ 10. Tính đạo hàm của hàm số $y = \ln(x^2 + 1)$.

Giải
Vì $x^2 + 1 > 0$ với mọi $x$ nên hàm số xác định trên $\mathbb{R}$. Ta có: $y' = \frac{(x^2 + 1)'}{x^2 + 1} = \frac{2x}{x^2 + 1}$.
## Lpolation 7. Tính đạo hàm của hàm số $y = \log_2(2x - 1)$.

## Vận dụng 2. Ta đã biết, độ pH của một dung dịch được xác định bởi $\text{pH} = -\log[H^+]$, ở đó $[H^+]$ là nồng độ (mol/l) của ion hydrogen. Tính tốc độ thay đổi của pH đối với nồng độ $[H^+]$.

> *BẢNG ĐẠO HÀM*

<table><tr><td>$(x^n)' = nx^{n-1}$<br>$(\frac{1}{x})' = -\frac{1}{x^2}$<br>$(\sqrt{x})' = \frac{1}{2\sqrt{x}}$</td><td>$(\sin x)' = \cos x$<br>$(\cos x)' = -\sin x$<br>$(\tan x)' = \frac{1}{\cos^2 x}$<br>$(\cot x)' = -\frac{1}{\sin^2 x}$</td><td>$(e^x)' = e^x$<br>$(a^x)' = a^x \ln a$<br>$(\ln x)' = \frac{1}{x}$<br>$(\log_a x)' = \frac{1}{x \ln a}$</td></tr><tr><td>$(u^n)' = nu^{n-1} \cdot u'$<br>$(\frac{1}{u})' = -\frac{u'}{u^2}$<br>$(\sqrt{u})' = \frac{u'}{2\sqrt{u}}$</td><td>$(\sin u)' = u' \cdot \cos u$<br>$(\cos u)' = -u' \cdot \sin u$<br>$(\tan u)' = \frac{u'}{\cos^2 u}$<br>$(\cot u)' = -\frac{u'}{\sin^2 u}$</td><td>$(e^u)' = e^u \cdot u'$<br>$(a^u)' = a^u \cdot u' \cdot \ln a$<br>$(\ln u)' = \frac{u'}{u}$<br>$(\log_a u)' = \frac{u'}{u \ln a}$</td></tr></table>
## BÀI TẬP

- 9.6. Tính đạo hàm của các hàm số sau:
$$
\text{a) } y = x^3 - 3x^2 + 2x + 1; \quad \text{b) } y = x^2 - 4\sqrt{x} + 3.
$$

- 9.7. Tính đạo hàm của các hàm số sau:
$$
\text{a) } y = \frac{2x - 1}{x + 2}; \quad \text{b) } y = \frac{2x}{x^2 + 1}.
$$

- 9.8. Tính đạo hàm của các hàm số sau:
$$
\text{a) } y = x \sin^2 x; \quad \text{b) } y = \cos^2 x + \sin 2x;
$$

$$
\text{c) } y = \sin 3x - 3 \sin x; \quad \text{d) } y = \tan x + \cot x.
$$

- 9.9. Tính đạo hàm của các hàm số sau:
$$
\text{a) } y = 2^{3x - x^2}; \quad \text{b) } y = \log_3(4x + 1).
$$

- 9.10. Cho hàm số $f(x) = 2\sin^2(3x - \frac{\pi}{4})$. Chứng minh rằng $|f'(x)| \le 6$ với mọi $x$.
- 9.11. Một vật chuyển động rơi tự do có phương trình $h(t) = 100 - 4,9t^2$, ở đó độ cao $h$ so với mặt đất tính bằng mét và thời gian $t$ tính bằng giây. Tính vận tốc của vật:
$$
\text{a) Ati thời điểm } t = 5 \text{ giây;} \quad \text{b) Khi vật chậm đất.}
$$

- 9.12. Chuyển động của một hạt trên một dây rung được cho bởi $s(t) = 12 + 0,5 \sin(4\pi t)$, trong đó $s$ tính bằng centimét và $t$ tính bằng giây. Tính vận tốc của hạt sau $t$ giây. Vận tốc cực đại của hạt là bao nhiêu?
---
*94*

Bài 33
ĐẠO HÀM CẤP HAI
## THUẬT NGỮ

- Đạo hàm cấp hai
- Gia tốc tức thời
## KIẾN THỨC, KĨ NĂNG

- NHận biết khái niệm đạo hàm cấp hai của một hàm số.
- Tính đạo hàm cấp hai của một số hàm số đơn giản.
- Vận dụng đạo hàm cấp hai để giải quyết một số bài toán thực tiễn.
Chuyển động của một vật gắn trên con lắc lò xo (khi bỏ qua ma sát và sức cản không khí) được cho bởi phương trình sau:
$$
x(t) = 4\cos\left(2\pi t + \frac{\pi}{3}\right),
$$

ở đó $x$ tính bằng centimét và thời gian $t$ tính bằng giây. Tìm gia tốc tức thời của vật tại thời điểm $t = 5$ giây (làm tròn kết quả đến hàng đơn vị).
> *Hình 9.9*

## 1. KHÁI NIỆM ĐẠO HÀM CẤP HAI

## HĐ1. NHận biết đạo hàm cấp hai của một hàm số

- a) Gọi $g(x)$ là đạo hàm của hàm số $y = \sin\left(2x + \frac{\pi}{4}\right)$. Tìm $g(x)$.
- b) Tính đạo hàm của hàm số $y = g(x)$.
Giả sử hàm số $y = f(x)$ có đạo hàm tại mỗi điểm $x \in (a; b)$. Nếu hàm số $y' = f'(x)$ lại có đạo hàm tại $x$ thì ta gọi đạo hàm của $y'$ là đạo hàm cấp hai của hàm số $y = f(x)$ tại $x$, kí hiệu là $y''$ hoặc $f''(x)$.
## Ví dụ 1. Tính đạo hàm cấp hai của hàm số $y = x^2 + e^{2x-1}$. Từ đó tính $y''(0)$.

Giải
$$
\text{Ta có: } y' = 2x + (2x - 1)' \cdot e^{2x-1} = 2x + 2e^{2x-1};
$$

$$
y'' = 2 + 2(2x - 1)' \cdot e^{2x-1} = 2 + 4e^{2x-1}.
$$

Vậy đạo hàm cấp hai của hàm số đã cho là $y'' = 2 + 4e^{2x-1}$.
Khi đó ta có: $y''(0) = 2 + 4e^{-1}$.
## Lpolation tập 1. Tính đạo hàm cấp hai của các hàm số sau:

a) $y = xe^{2x}$;

b) $y = \ln(2x + 3)$.

---
*95*

## 2. Ý NGHĨA CƠ HỌC CỦA ĐẠO HÀM CẤP HAI

Xét một chuyển động có vận tốc tức thời $v(t)$. Cho số gia $\Delta t$ tại $t$ và $\Delta v = v(t + \Delta t) - v(t)$. Tỉ số $\frac{\Delta v}{\Delta t}$ gọi là gia tốc trung bình trong khoảng thời gian $\Delta t$. hạn của gia tốc trung bình (nếu có) khi $\Delta t$ dẫn tới 0 được gọi là gia tốc tức thời của chuyển động tại thời điểm $t$, kí hiệu là $a(t)$. Như vậy
$$
a(t) = \lim_{\Delta t \to 0} \frac{\Delta v}{\Delta t} = v'(t).
$$

### HĐ2. NHận biết ý nghĩa cơ học của đạo hàm cấp hai

Xét một chuyển động có phương trình $s = 4 \cos 2\pi t$.
- a) Tìm vận tốc tức thời của chuyển động tại thời điểm $t$.
- b) Tính gia tốc tức thời tại thời điểm $t$.
#### Ý nghĩa cơ học của đạo hàm cấp hai

Một chuyển động có phương trình $s = f(t)$ thì đạo hàm cấp hai (nếu có) của hàm số $f(t)$ là gia tốc tức thời của chuyển động. Ta có:
$$
a(t) = f''(t).
$$

### Ví dụ 2.

Vận tốc của vật tại thời điểm $t$ là
$$
v(t) = x'(t) = -\left(2\pi t + \frac{\pi}{3}\right)' \cdot 4 \sin\left(2\pi t + \frac{\pi}{3}\right) = -8\pi \sin\left(2\pi t + \frac{\pi}{3}\right).
$$

Gia tốc tức thời của vật tại thời điểm $t$ là
$$
a(t) = v'(t) = -8\pi \left(2\pi t + \frac{\pi}{3}\right)' \cdot \cos\left(2\pi t + \frac{\pi}{3}\right) = -16\pi^2 \cos\left(2\pi t + \frac{\pi}{3}\right).
$$

Tại thời điểm $t = 5$, gia tốc của vật là
$$
a(5) = -16\pi^2 \cos\left(10\pi + \frac{\pi}{3}\right) = -16\pi^2 \cos\frac{\pi}{3} \approx -79 \, (\text{cm/s}^2).
$$

### Vận dụng. Một vật chuyển động thẳng có phương trình $s = 2t^2 + \frac{1}{2}t^4$ ($s$ tính bằng mét, $t$ tính bằng giây). Tìm gia tốc của vật tại thời điểm $t = 4$ giây.

## BÀI TẬP

- 9.13. Cho hàm số $f(x) = x^2 e^x$. Tính $f''(0)$.
- 9.14. Tính đạo hàm cấp hai của các hàm số sau: a) $y = \ln(x + 1)$; b) $y = \tan 2x$.
- 9.15. Cho hàm số $P(x) = ax^2 + bx + 3$ ($a, b$ là hằng số). Tìm $a, b$ biết $P'(1) = 0$ và $P''(1) = -2$.
- 9.16. Cho hàm số $f(x) = 2\sin^2\left(x + \frac{\pi}{4}\right)$. Chứng minh rằng $|f''(x)| \le 4$ với mọi $x$.
- 9.17. Phương trình chuyển động của một hạt được cho bởi $s(t) = 10 + 0,5 \sin\left(2\pi t + \frac{\pi}{5}\right)$, trong đó $s$ tính bằng centimét và $t$ tính bằng giây. Tính gia tốc của hạt tại thời điểm $t = 5$ giây (làm tròn kết quả đến chữ số thập phân thứ nhất).
---
*96*

BÀI TẬP CUỐI CHƯƠNG IX
## A - TRẮC NGHIỆM

- 9.18. Quy tắc tính đạo hàm nào sau đây là đúng?
- A. $(u + v)' = u' - v'$.
- B. $(uv)' = u'v + uv'$.
- C. $\left(\frac{1}{v}\right)' = -\frac{1}{v^2}$.
- D. $\left(\frac{u}{v}\right)' = \frac{u'v + uv'}{v^2}$.
- 9.19. Cho hàm số $f(x) = x^2 + \sin^3 x$. Khi đó $f'\left(\frac{\pi}{2}\right)$ bằng
- A. $\pi$.
- B. $2\pi$.
- C. $\pi + 3$.
- D. $\pi - 3$.
- 9.20. Cho hàm số $f(x) = \frac{1}{3}x^3 - x^2 - 3x + 1$. Tập nghiệm của bất phương trình $f'(x) \le 0$ là
- A. $[1; 3]$.
- B. $[-1; 3]$.
- C. $[-3; 1]$.
- D. $[-3; -1]$.
- 9.21. Cho hàm số $f(x) = \sqrt{4 + 3u(x)}$ với $u(1) = 7$, $u'(1) = 10$. Khi đó $f'(1)$ bằng
- A. 1.
- B. 6.
- C. 3.
- D. -3.
- 9.22. Cho hàm số $f(x) = x^2e^{-2x}$. Tập nghiệm của phương trình $f'(x) = 0$ là
- A. $\{0; 1\}$.
- B. $\{-1; 0\}$.
- C. $\{0\}$.
- D. $\{1\}$.
- 9.23. Chuyển động của một vật có phương trình $s(t) = \sin\left(0,8\pi t + \frac{\pi}{3}\right)$, ở đó $s$ tính bằng centimét và thời gian $t$ tính bằng giây. At các thời điểm vận tốc bằng 0, giá trị tuyệt đối của gia tốc của vật gần với giá trị nào sau đây nhất?
- A. $4,5 \text{ cm/s}^2$.
- B. $5,5 \text{ cm/s}^2$.
- C. $6,3 \text{ cm/s}^2$.
- D. $7,1 \text{ cm/s}^2$.
- 9.24. Cho hàm số $y = x^3 - 3x^2 + 4x - 1$ có đồ thị là (C). Hệ số góc nhỏ nhất của tiếp tuyến tại một điểm $M$ trên đồ thị (C) là
- A. 1.
- B. 2.
- C. -1.
- D. 3.
## B - TỰ LUẬN

- 9.25. Tính đạo hàm của các hàm số sau:
a) $y = \left(\frac{2x - 1}{x + 2}\right)^5$;

b) $y = \frac{2x}{x^2 + 1}$;

c) $y = e^x \sin^2 x$;

d) $y = \log(x + \sqrt{x})$.

---
*97*

- 9.26. Xét hàm số luỹ thua $y = x^{\alpha}$ với $\alpha$ là số thực.
- a) Tim tập xác định của hàm số đã cho.
- b) Bằng cách viết $y = x^{\alpha} = e^{\alpha \ln x}$, tính đạo hàm của hàm số đã cho.
- 9.27. Cho hàm số $f(x) = \sqrt{3x+1}$. Đặt $g(x) = f(1) + 4(x^2-1)f'(1)$. Tính $g(2)$.
- 9.28. Cho hàm số $f(x) = \frac{x+1}{x-1}$. Tính $f''(1)$.
- 9.29. Cho hàm số $f(x)$ thoả mãn $f(1) = 2$ và $f'(x) = x^2f(x)$ với mọi $x$. Tính $f''(1)$.
- 9.30. Viết phương trình tiếp tuyến của đồ thị hàm số $y = x^3 + 3x^2 - 1$ tại điểm có hoành độ bằng 1.
- 9.31. Đồ thị của hàm số $y = \frac{a}{x}$ ($a$ là hằng số dương) là một đường hyperbol. Chứng minh rằng tiếp tuyến tại một điểm bất ki của đường hyperbol đó tạo với các trục toạ độ một tam giác có diện tích không đổi.
- 9.32. Hình 9.10 biểu diễn đồ thị của ba hàm số. Hàm số thứ nhất là hàm vị trí của một chiếc ô tô, hàm số thứ hai biểu thị vận tốc và hàm số thứ ba biểu thị gia tốc của ô tô đó. Hãy xác định đồ thị của mỗi hàm số này và giải thích.
> *Hình 9.10*

- 9.33. Vị trí của một vật chuyển động thẳng được cho bởi phương trình: $s = f(t) = t^3 - 6t^2 + 9t$, trong đó $t$ tính bằng giây và $s$ tính bằng mét.
- a) Tính vận tốc của vật tại các thời điểm $t = 2$ giây và $t = 4$ giây.
- b) Ati những thời điểm nào vật đứng yên?
- c) Tim gia tốc của vật tại thời điểm $t = 4$ giây.
- d) Tính tổng quăng đường vật đi được trong 5 giây đâu tiên.
- e) Trong 5 giây đâu tiên, khi nào vật tăng tốc, khi nào vật giảm tốc?
---
*98*

HOẠT ĐỘNG THỰC HÀNH TRẢI NGHIỆM
Phần này đưa em tới những hoạt động trải nghiệm đối với hàm số mũ, hàm số lôgarit và nhiều khái niệm, tính chất và kết quả của hình học không gian.
## MỘT VÀI MÔ HÌNH TOÁN HỌC SỬ DỤNG HÀM SỐ MỮ VÀ HÀM SỐ LÔGARIT

### 1. MÔ HÌNH TĂNG TRƯỞNG HOẠC SUY THOÁI CẤP MỮ

Người ta thấy rằng nhiều hiện tượng tự nhiên tuân theo quy luật một đại lượng $A$ biến thiên theo thời gian $t$ theo hàm số mũ sau:
$$
A(t) = A_0 e^{kt}.
$$

Ở đây $A_0$ là lượng ban đâu (ứng với $t = 0$) và $k \neq 0$ là một hằng số. Khi đó đại lượng $A$ được gọi là tuân theo luật hàm số mũ (tăng trưởng nếu $k > 0$, suy thoái nếu $k < 0$).
#### Vận dụng 1. (Ước tính dân số)

Năm 2020, dân số thế giới khoảng 7 795 triệu người và tỉ lệ tăng dân số là 1,05% mỗi năm (theo danso.org). Nếu tỉ lệ tăng dân số này giữ nguyên, hãy ước tính dân số thế giới vào năm 2050 (làm tròn kết quả đến hàng triệu).
Các chất phóng xạ đều có chu kì bán rã riêng, là thời gian cần thiết để một half số chất phóng xạ bị phân rã. Trong phương pháp xác định niên đại bằng carbon, người ta sử dụng thực tế là tất cả các sinh vật sống đều chứa hai loại carbon: carbon-12 (một loại carbon ổn định) và carbon-14 (một loại carbon phóng xạ với chu kì bán rã 5 730 năm). Khi một sinh vật đang sống, tỉ lệ giữa carbon-12 và carbon-14 là không đổi. Nhưng khi một sinh vật chết đi, lượng carbon-12 ban đâu không thay đổi nhưng lượng carbon-14 bắt đâu giảm. So thay đổi lượng carbon-14 này so với lượng carbon-12 hiện tại giúp chúng ta có thể tính được thời điểm sinh vật chết.
#### Vận dụng 2. (Ước tính thời đại của các công cụ cổ đại)

Dấu vết của gỗ bị đốt cháy cùng với các công cụ đá cổ đại trong một cuộc khai quật khảo cổ học được phát hiện có chứa khoảng 1,67% lượng carbon-14 ban đầu. Biết chu kì bán rã của carbon-14 là 5 730 năm (theo britannica.com), hãy ước tính khoảng thời gian cây bị chặt và đốt.
---
*99*

## 2. THANG ĐO LÔGARIT

Khi một đại lượng vật lí thay đổi trong một phạm vi rất lớn, để thuận tiện người ta thường lấy lôgarit thập phân của nó để có một bộ số dễ quản lí hơn. chúng ta sẽ xét ba tình huống như vậy: thang đo pH đo độ acid; thang độ Richter đo cường độ của các trận động đất và thang đo decibel đo độ lớn của âm thanh.
### a) Thang đo pH

Trước đây các nhà hoá học thường đo tính acid của một dung dịch bằng cách đo nồng độ ion hydrogen của nó. Vào năm 1909, nhà hoá học người Đan Mạch Søren Peter Lauritz Sørensen đề xuất một phương pháp thuận tiện hơn, ông định nghĩa
$$
pH = -\log [H^{+}],
$$

trong đó $[H^+]$ là nồng độ của các ion hydrogen được đo bằng mol/lít (M). Ông làm điều này để tránh những số rất nhỏ và số âm. Ví dụ, nếu $[H^+] = 10^{-4}$ M thì $pH = -\log[10^{-4}] = 4$.
Dung dịch có độ pH = 7 được xác định là trung tính, dung dịch có độ pH < 7 có tính acid và dung dịch có độ pH > 7 là dung dịch base. nhận thấy rằng khi pH tăng 1 đơn vị thì $[H^+]$ giảm đi 10 lần.
<table><thead><tr><th colspan="2">Độ pH của một số chất phổ biến</th></tr><tr><th>Chất</th><th>Độ pH</th></tr></thead><tbody><tr><td>Sữa magie</td><td>10,5</td></tr><tr><td>Nước biển</td><td>8,0 – 8,4</td></tr><tr><td>Máu người</td><td>7,3 – 7,5</td></tr><tr><td>Bánh quy giòn</td><td>7,0 – 8,5</td></tr><tr><td>Sữa bò</td><td>6,4 – 6,8</td></tr><tr><td>Cà chua</td><td>4,1 – 4,4</td></tr><tr><td>Cam</td><td>3,0 – 4,0</td></tr><tr><td>Táo</td><td>2,9 – 3,3</td></tr><tr><td>Pin acid</td><td>1,0</td></tr></tbody></table>
(Theo britannica.com)
### Vận dụng 3. (Tính độ pH)

Nồng độ ion hydrogen của nước chanh là $[H^+] = 5,0 \cdot 10^{-3}$ M. Hãy tính độ pH của nước chanh và cho biết nó có tính acid hay base.
### b) Thang độ Richter

Vào năm 1935, nhà địa chất học người Mỹ Charles Richter đã định nghĩa cường độ $M$ của một trận động đất là
$$
M = \log \frac{I}{S},
$$

trong đó $I$ là biên độ của trận động đất (được đo bằng biên độ của kết quả đo địa chấn lấy 100 km từ tâm động của trận động đất) và $S$ là biên độ của một trận động đất “tiêu chuẩn” (có biên độ là 1 micrômét = $10^{-6}$ mét). Cường độ của một trận động đất “tiêu chuẩn” là
$$
M = \log \frac{S}{I} = \log 1 = 0.
$$

Thang độ Richter cung cấp các con số dễ quản lí hơn để làm việc. Chẳng hạn, một trận động đất có cường độ 6 độ Richter mạnh hơn 10 lần so với một trận động đất có cường độ 5 độ Richter.
<table><thead><tr><th colspan="3">Những trận động đất lớn nhất (Từ năm 1900 trở lại đây)</th></tr><tr><th>Địa điểm</th><th>Năm</th><th>Độ Richter</th></tr></thead><tbody><tr><td>Chile</td><td>1960</td><td>9,5</td></tr><tr><td>Alaska</td><td>1964</td><td>9,2</td></tr><tr><td>Sumatra</td><td>2004</td><td>9,1</td></tr><tr><td>Alaska</td><td>1957</td><td>9,1</td></tr><tr><td>Kamchatka</td><td>1952</td><td>9,0</td></tr><tr><td>Chile</td><td>2010</td><td>8,8</td></tr><tr><td>Ecuador</td><td>1906</td><td>8,8</td></tr><tr><td>Alaska</td><td>1965</td><td>8,7</td></tr><tr><td>Sumatra</td><td>2005</td><td>8,7</td></tr><tr><td>Tibet</td><td>1950</td><td>8,6</td></tr></tbody></table>
(Theo britannica.com)
---
*100*

Ở 3 độ Richter, động đất chỉ có ảnh hưởng trong một vùng có diện tích nhỏ; ở 4 đến 5 độ Richter, động đất gây ra một số thiệt hại nhỏ; ở 6 đến 8 độ Richter, động đất gây ra thiệt hại lớn; ở 9 độ Richter, thiệt hại là cực kì lớn.
### Vận dụng 4. (Tính cường độ của một trận động đất)

Trận động đất năm 1906 ở San Francisco có cường độ ước tính là 8,3 độ Richter. Trong cùng năm đó, một trận động đất mạnh đã xảy ra ở biên giới Colombia-Ecuador với cường độ mạnh gấp 4 lần. Hỏi trận động đất ở biên giới Colombia-Ecuador có cường độ là bao nhiêu độ Richter?
(Theo britannica.com)
### c) Thang đo decibel

Tai người nhay cảm với nhiều cường độ âm thanh khác nhau. chúng ta lấy cường độ tham chiếu $I_0 = 10^{-12}$ W/m² (woát trên mét vuông) ở tần số 1 000 hertz, nó đo âm thanh nhỏ nhất mà tai người có thể phát hiện được (gọi là ngưỡng nghe). Cảm giác tâm lí về âm lượng thay đổi theo lôgarit của cường độ (định luật Weber-Fechner), do đó mức cường độ âm $L$, đo bằng decibel (dB), được định nghĩa là $L = 10 \log \frac{I}{I_0}$.
Mức cường độ âm đặc trưng cho độ to nhỏ của âm. Công thức trên cho thấy: Khi cường độ của âm tăng lên $10^2, 10^3, \dots$ lần thì cảm giác về độ to nhỏ của âm tăng lên gấp 2, 3, ... lần.
<table><thead><tr><th colspan="2">Mức cường độ âm của một số âm thanh thường nghe<br>(ngưỡng làm heavy tai là khoảng 120 dB)</th></tr><tr><th>Nguồn âm thanh</th><th>L (dB)</th></tr></thead><tbody><tr><td>Máy bay phản lực cất cảnh</td><td>140</td></tr><tr><td>Buổi hoà nhạc rock</td><td>120</td></tr><tr><td>Tàu điện ngầm</td><td>100</td></tr><tr><td>Nhiều xe cộ lưu thông</td><td>80</td></tr><tr><td>Giao thông bình thường</td><td>70</td></tr><tr><td>Cuộc trò chuyện bình thường</td><td>50</td></tr><tr><td>Thì thầm</td><td>30</td></tr><tr><td>Tiếng lá xào xạc</td><td>10 – 20</td></tr><tr><td>Ngưỡng nghe</td><td>0</td></tr></tbody></table>
(Theo britannica.com)
### Vận dụng 5. (Tính mức cường độ âm)

Cường độ của âm thanh giao thông tại một ngã tư đông đúc đo được là $2,0 \cdot 10^{-5}$ W/m². Find mức cường độ âm tính bằng decibel.
---
*101*

HOẠT ĐỘNG THỰC HÀNH TRẢI NGHIỆM HÌNH HỌC
Phụ thuộc vào từng tình huống thực tế cụ thể, ta có thể thực hiện các hoạt động phù hợp để có trải nghiệm Hình học. Sau đây là một số tình huống gợi ý.
## 1. GẤP GIẤY TẠO DỰNG HÌNH KHÔNG GIAN

Từ một tấm bìa hình vuông (quy ước), em hãy cắt, gấp, dán các mép bìa để được các hình sau mà các đường ghép, dán chỉ ở các cạnh của hình:
- a) Thùng không nắp hình hộ chữ nhật (đáy liền; không ghép, dán).
- b) Thùng không nắp hình lập phương (đáy liền; không ghép, dán).
- c) Hình lăng trụ đều không có hai đáy (chỉ dán 1 cạnh bên, các cạnh còn lại là liền).
- d) Thùng không nắp hình lăng trụ lục giác đều (đáy liền; không ghép, dán).
- e) Hình chóp tứ giác đều (đáy liền; không ghép, dán).
- f) Thùng không nắp hình chóp cụt tứ giác đều.
- g) Hình tức diện đều (chỉ dán 3 cạnh cùng xuất phát từ một đỉnh nào đó).
## * **Dụng cụ cần chuẩn bị:**

- Một số tấm bìa hình vuông (vùa có độ cứng nhất định, vùa có để gấp).
- Thước thẳng có chia vạch đo độ dài, ê ke, compa, bút.
- Băng dính, kéo.
- * **Gợi ý thực hiện:** Xem lại các bài tập về cách tạo thùng không nắp có dạng hình hộ chữ nhật, hình chóp cụt tứ giác đều, từ đó tìm cách làm đối với các hình còn lại.
## 2. ĐO ĐẠC VÀ TÍNH TOÁN

Hãy thực hiện đo và tính góc giữa đường thẳng và mặt phẳng, số đo góc diện, khoảng cách từ một điểm đến một mặt phẳng, khoảng cách giữa hai đường thẳng chéo nhau, thể tích của một khối hình, trong một số tình huống bắt gặp hoặc trong một số tình huống tạo dựng. Sau đây là một số gợi ý:
a) Đo góc giữa đường thẳng chứa tia sáng mặt trời và mặt đất phẳng
## * **Dụng cụ cần chuẩn bị:**

- Cọc nhỏ thẳng cao 1 m, thước dây đo độ dài, hình hộ chữ nhật.
- áy tính cầm tay, giấy, bút.
---
*102*

## • Gọi ý thực hiện (H.T.1):

- Dưới ánh sáng mặt trời, dựng cọc thẳng vuông góc với mặt đất (có thể đặt hình hợp chữ nhật trên mặt đất để tạo phương vuông góc với mặt đất).
- Đánh dấu bóng trên mặt đất của đâu cọc.
- Đường thẳng $a$ nối đâu cọc và bóng của nó chính là đường thẳng chứa tia sáng mặt trời.
- Vì cọc được dựng vuông góc với mặt đất nên đường thẳng $a'$ chứa bóng trên mặt đất của nó chính là hình chiếu vuông góc của đường thẳng $a$ trên mặt phẳng chứa mặt đất.
- Góc giữa $a$ và $a'$ là góc cần đo và có tang bằng tỉ số giữa độ dài của cọc và độ dài bóng của nó trên mặt đất.
Chú ý. Trong trường hợp mặt đất là mặt phẳng nằm ngang thì có thể dùng dây dội để tạo phương vuông góc với mặt đất.
b) Trên mặt đất phẳng kẻ một vạch thẳng $a$ và dựng một cọc thẳng, vuông góc với mặt đất sao cho chân cọc không thuộc đường thẳng $a$. Hãy đo và tính góc nhị diện có định là đường thẳng $a$ và có hai cạnh tương ứng chứa chân cọc (ở mặt đất) và ngọn cọc.
> *Hình T.1*

## • Dụng cụ cần chuẩn bị:

- máy tính cầm tay, giấy, bút, phấn, một hình hợp chữ nhật.
- Cọc nhỏ, thẳng cao 1 m, thước dây đo khoảng cách, một đoạn dây dài 5 m.
## • Gọi ý thực hiện (H.T.2):

- Dùng dây kéo căng và kẻ vạch thẳng $a$.
- Dựng cọc vuông góc với mặt đất, chân cọc không thuộc đường thẳng $a$ (đặt hình hợp chữ nhật trên mặt đất để xác định phương vuông góc với mặt đất).
- Gọi vị trí chân cọc là $A$ (trên mặt đất), ngọn cọc là $B$, hình chiếu vuông góc của chân cọc trên đường thẳng $a$ là $H$. Khi đó $\widehat{BHA}$ là góc phẳng của góc nhị diện cần đo.
- Vì $\tan \widehat{BHA} = \frac{AB}{AH}$ nên để tìm số đo của góc $\widehat{BHA}$, ta cần đo $AH$ và $AB$.
- đo trực tiếp $AB$.
- Có thể xác định và đo trực tiếp $AH$ hoặc đo gián tiếp thông qua diện tích. (Lấy hai điểm $M, N$ trên vạch $a$, đo các cạnh và dùng công thức Heron để tính diện tích tam giác $AMN$, sau đó tính chiều cao kẻ từ $A$ của tam giác $AMN$.)
## c) đo và tính thể tích hình được tạo dựng ở Mục 1

• Dụng cụ cần chuẩn bị: Như ở Mục 1 (có thể dùng hình chóp đều, hình chóp cụt đều, hình lăng trụ đều đã được tạo sẵn để bỏ qua bước tạo hình).
> *Hình T.2*

---
*103*

- * **Gọi ý thực hiện:** Đối với mỗi hình này ta có thể dùng thước để đo độ dài các cạnh. Từ đó, dựa vào kiến thức về các hình này để suy ra chiều cao và diện tích của mặt cần thiết, từ đó tính thể tích.
### 3. VỀ HÌNH VỚI PHẦN MỀM GEOGEBRA

Em có thể vẽ hình trên máy tính với phần mềm GeoGebra, chẳng hạn để vẽ một hình lăng trụ, em có thể thực hiện theo các bước sau:
**Bước 1.** Vẽ một đáy của hình lăng trụ.
Chọn công cụ Da giác và vẽ một đa giác với số cạnh tuỳ ý.
**Bước 2.** Vẽ đáy thứ hai của hình lăng trụ.
Chọn đa giác vừa vẽ và thực hiện lệch “Duplicate” để nhận được một bản sao của đa giác đó. Kéo và thả bản sao đến vị trí mới.
**Bước 3.** Vẽ các cạnh của hình lăng trụ.
Nối các định của đa giác ban đâu với các định tương ứng thuộc bản sao của nó.
**Bước 4.** Hoàn thành hình lăng trụ.
Chọn các đường khuất và thay nét liền thành nét đứt.
Hình T.3 minh hoạ các bước vẽ hình lăng trụ tam giác $ABC.A'B'C'$.
> *Bước 1*

> *Bước 2*

> *Bước 3*

> *Bước 4*

> *Hình T.3*

**Chú ý.** Để vẽ hình lăng trụ đứng, em chỉ cần di chuyển bản sao của đáy sao cho đường nối các định tương ứng là các đường thẳng đứng (H.T.4).
> *Hình T.4*

---
*104*

BÀI TẬP ÔN TẬP CUỐI NĂM
## A - TRẮC NGHIỆM

- 1. Khẳng định nào sau đây là sai?
- A. $\cos(\alpha + \beta) = \cos\alpha\cos\beta + \sin\alpha\sin\beta$.
- C. $\sin(\alpha + \beta) = \sin\alpha\cos\beta + \cos\alpha\sin\beta$.
- B. $\sin(\frac{\pi}{2} + \alpha) = \cos\alpha$.
- D. $\cos 2\alpha = \cos^2 \alpha - \sin^2 \alpha$.
- 2. Khẳng định nào sau đây là đúng?
- A. Hàm số $y = \sin x$ tuần hoàn với chu kì $\pi$.
- B. Hàm số $y = \cos x$ tuần hoàn với chu kì $2\pi$.
- C. Hàm số $y = \tan x$ tuần hoàn với chu kì $2\pi$.
- D. Hàm số $y = \cot x$ tuần hoàn với chu kì $2\pi$.
- 3. Cho dãy số $(u_n)$ với $u_n = 5^n$. Số hạng $u_{2n}$ bằng
- A. $2 \cdot 5^n$.
- B. $25^n$.
- C. $10^n$.
- D. $5^{2n}$.
- 4. Hãy cho biết dãy số $(u_n)$ nào dưới đây là dãy số tăng, nếu biết công thức số hạng tổng quát của nó là
- A. $\frac{1}{n^2 + 1}$.
- B. $2^{-n}$.
- C. $\log_1 n$.
- D. $\frac{n}{n+1}$.
- 5. Khẳng định nào sau đây là sai?
- A. Nếu $\lim_{x \to x_0} f(x) = L \ge 0$ thì $\lim_{x \to x_0} \sqrt{f(x)} = \sqrt{L}$.
- B. $\lim_{x \to 0} \frac{1}{x} = -\infty$.
- C. Nếu $|q| \le 1$ thì $\lim_{n \to +\infty} q^n = 0$.
- D. $\lim_{n \to +\infty} \frac{\sin n}{n+1} = 0$.
- 6. Hàm số nào dưới đây không liên tục trên $\mathbb{R}$?
- A. $y = \tan x$.
- B. $y = \frac{2x^2 + 3x - 1}{x^2 + 1}$.
- C. $y = \sin x$.
- D. $y = |x|$.
- 7. Cho $0 < a \ne 1$. Giá trị của biểu thức $\log_a (a^3 \cdot \sqrt[4]{a}) + (\sqrt[3]{a})^{\log_a 8}$ bằng
- A. $\frac{19}{4}$.
- B. 9.
- C. $\frac{21}{4}$.
- D. $\frac{47}{12}$.
- 8. Cho đồ thị ba hàm số mũ $y = a^x$, $y = b^x$ và $y = c^x$ như trong hình vẽ dưới đây. Khẳng định nào sau đây là đúng?
- A. $a > c > b$.
- B. $b > a > c$.
- C. $c > a > b$.
- D. $c > b > a$.
---
*105*

- 9. Nếu $f(x) = \sin^2 x + xe^{2x}$ thì $f''(0)$ bằng
- A. 4.
- B. 5.
- C. 6.
- D. 0.
- 10. Phương trình tiếp tuyến của đồ thị hàm số $y = -2x^3 + 6x^2 - 5$ tại điểm $M(3; -5)$ thuộc đồ thị là
- A. $y = 18x + 49$.
- B. $y = 18x - 49$.
- C. $y = -18x - 49$.
- D. $y = -18x + 49$.
- 11. Cho hình chóp $S.ABC$ có đáy $ABC$ là tam giác đều cạnh $a$ và $SA \perp (ABC)$, $SA = a\sqrt{2}$. Khoảng cách từ $A$ đến mặt phẳng ($SBC$) bằng
- A. $\frac{6a}{11}$.
- B. $\frac{a\sqrt{66}}{11}$.
- C. $\frac{a\sqrt{6}}{11}$.
- D. $\frac{a\sqrt{11}}{11}$.
- 12. Cho hình hộp $ABCD.A'B'C'D'$ có đáy $ABCD$ là hình chữ nhật. Biết $AC = AA' = 2a$. Giá trị lớn nhất của thể tích hình hộp $ABCD.A'B'C'D'$ bằng
- A. $8a^3$.
- B. $6a^3$.
- C. $4a^3$.
- D. $a^3$.
- 13. Cho tử diện đều $ABCD$ có cạnh bằng $a$. Gọi $M, N$ lần lượt là trung điểm của cạnh $AC$ và cạnh $AD$. Thể tích khối chóp $B.CMND$ bằng
- A. $\frac{a^3\sqrt{2}}{12}$.
- B. $\frac{a^3\sqrt{2}}{16}$.
- C. $\frac{a^3\sqrt{2}}{24}$.
- D. $\frac{a^3\sqrt{2}}{8}$.
- 14. Cho lăng trụ tam giác đều $ABC.A'B'C'$ có $AB = 1, AA' = 2$. Thể tích khối lăng trụ $ABC.A'B'C'$ bằng
- A. $\frac{\sqrt{3}}{2}$.
- B. $\frac{\sqrt{3}}{6}$.
- C. $\frac{\sqrt{3}}{4}$.
- D. $\frac{\sqrt{3}}{8}$.
- 15. Cho hình lập phương $ABCD.A'B'C'D'$ có $AC' = \sqrt{3}$. Khoảng cách giữa hai đường thẳng $AB'$ và $BC'$ bằng
- A. $\frac{1}{3}$.
- B. $\frac{\sqrt{3}}{3}$.
- C. $\frac{\sqrt{3}}{2}$.
- D. $\frac{1}{2}$.
Sử dụng dữ kiện sau để trả lời các câu hỏi 16, 17.
Cho mẫu số liệu ghép nhóm về thu nhập của các công nhân tại một doanh nghiệp lớn:
<table><tr><td>Mức thu nhập (triệu đồng/tháng)</td><td>[0; 5)</td><td>[5; 10)</td><td>[10; 15)</td><td>[15; 20)</td><td>[20; 25)</td></tr><tr><td>Số công nhân</td><td>7</td><td>18</td><td>35</td><td>57</td><td>28</td></tr></table>
- 16. Nhóm chứa trung vị là
- A. [5; 10).
- B. [10; 15).
- C. [15; 20).
- D. [20; 25).
- 17. Nhóm chứa mốt là
- A. [5; 10).
- B. [10; 15).
- C. [15; 20).
- D. [20; 25).
- 18. Vận động viên Tùng thi bắn súng. Biết rằng xác suất để Tùng bắn trúng vòng 10 là 0,2. Mối vận động viên được bắn hai lần và hai lần bắn là độc lập. Vận động viên đạt huy chương vàng nếu cả hai lần bắn trúng vòng 10. Xác suất để vận động viên Tùng đạt huy chương vàng là
- A. 0,04.
- B. 0,035.
- C. 0,05.
- D. 0,045.
---
*106*

- 19. Hai bạn Sơn và Tùng, mỗi người gieo một con xúc xắc. Xác suất để số chấm xuất hiện trên cả hai con xúc xắc của Sơn và Tùng lớn hơn 1 là
- A. $\frac{27}{36}$
- B. $\frac{25}{36}$
- C. $\frac{26}{35}$
- D. $\frac{28}{37}$
- 20. Hai bạn An và Bình tham gia một trò chơi độc lập với nhau. Xác suất để An và Bìnhignede giải thưởng tương ứng là 0,8 và 0,6. Xác suất để có ít nhất một bạnignede giải thưởng là
- A. 0,94.
- B. 0,924.
- C. 0,92.
- D. 0,93.
## B - TỰ LUẬN

- 21. Rút gọn các biểu thức sau:
$$
a) A = \frac{1 - 2\sin^2 x}{1 + \sin 2x} - \frac{1 - \tan x}{1 + \tan x};
$$

$$
b) B = \frac{\sin 4x}{1 + \cos 4x} \cdot \frac{\cos 2x}{1 + \cos 2x} - \cot\left(\frac{3\pi}{2} - x\right);
$$

$$
c) C = 2(\cos^4 x - \sin^4 x)\sin 2x.
$$

- 22. Mùa ở hội Lim (tỉnh Bắc Ninh) thường có trò chơi đủ. Khi người chơi đủ nhún cây đủ sẽ đưa người chơi dao động qua lại quanh vị trí cân bằng. Giả sử khoảng cách $h$ (tính bằng mét) từ người chơi đủ đến vị trí cân bằng được tính theo thời gian $t$ ($t \ge 0$ và được tính bằng giây) bởi hệ thức $h = |d|$ với
$$
d = 3 \cos\left[\frac{\pi}{3}(2t - 1)\right], \text{ trong đó ta quy ước rằng } d > 0 \text{ khi vị trí cân}
$$

bằng ở về phía sau lưng người chơi đủ và $d < 0$ trong trường hợp ngược lại.
- a) Tìm các thời điểm trong vòng 2 giây đâu tiên mà người chơi đủ ở xa vị trí cân bằng nhất.
- b) Tìm các thời điểm trong vòng 2 giây đâu tiên mà người chơi đủ cách vị trí cân bằng 2 m (tính chính xác đến 0,01 giây).
- 23. Cho cấp số nhân $(u_n)$ biết rằng ba số $u_1, u_4$ và $u_7$ lần lượt là các số hạng thứ nhất, thứ hai và thứ mười của một cấp số cộng có công sai $d \neq 0$. Hãy tìm công bội $q$ của cấp số nhân đó.
- 24. Một công ty đề xuất kí hợp đồng với một người lao động theo một trong hai loại hợp đồng sau:
Hợp đồng A: Lương 200 triệu đồng cho năm đâu tiên và sau mỗi năm tăng thêm 10 triệu đồng.
Hợp đồng B: Lương 180 triệu đồng cho năm đâu tiên và sau mỗi năm tăng thêm 5%.
---
*107*

Kí hiệu $u_n, v_n$ tương ứng là lương nhận được (triệu đồng) của năm thứ $n$ ứng với các hợp đồng $A$ và $B$.
- a) Tính $u_2, u_3$ và $u_n$ theo $n$. Nếu người lao động đó làm việc cho công ty trong thời gian 5 năm theo hợp đồng $A$ thì tổng số tiền lương người đó nhận được là bao nhiêu?
- b) Tính $v_2, v_3$ và $v_n$ theo $n$. Nếu người lao động đó làm việc cho công ty trong thời gian 5 năm theo hợp đồng $B$ thì tổng số tiền lương người đó nhận được là bao nhiêu?
- c) Sau bao nhiêu năm thì lương hằng năm theo hợp đồng $B$ vượt lương hằng năm theo hợp đồng $A$?
- 25. Tính các giới hạn sau:
a) $\lim_{n \to +\infty} \frac{1+3+5+\cdots+(2n-1)}{n^2+2n+3}$;

b) $\lim_{n \to +\infty} \left(1+\frac{2}{3}+\frac{4}{9}+\cdots+\frac{2^n}{3^n}\right)$;

c) $\lim_{x \to -2} \frac{2x^2+3x-2}{x^2-4}$;

d) $\lim_{x \to -\infty} \left(\sqrt{4x^2+x+1}+2x\right)$.

- 26. Tìm các giá trị của tham số $m$ để:
a) Hàm số $f(x) = \begin{cases} \frac{x^2+4x+3}{x+1} & \text{khi } x \neq -1 \\ m^2 & \text{khi } x = -1 \end{cases}$ liên tục tại điểm $x = -1$;

b) Hàm số $g(x) = \begin{cases} 2x+m & \text{khi } x \le 1 \\ \frac{x^3-x^2+2x-2}{x-1} & \text{khi } x > 1 \end{cases}$ liên tục trên $\mathbb{R}$.

- 27.
a) $3^{\frac{1}{x}} = 4$;

b) $2^{x^2-3x} = 4$;

c) $\log_4(x+1) + \log_4(x-3) = 3$;

d) $\left(\frac{1}{5}\right)^{x^2-2x} \ge \frac{1}{125}$;

e) $\left(2-\sqrt{3}\right)^x \le \left(2+\sqrt{3}\right)^{x+2}$;

f) $\log(3x^2+1) > \log(4x)$.

- 28. Để xác định tính acid và tính bazo của các dung dịch, người ta sử dụng khái niệm độ pH. độ pH của một dung dịch được cho bởi công thức $\text{pH} = -\log[H^+]$, trong đó $[H^+]$ là nồng độ của ion hydrogen (tính bằng mol/lít).
- a) Tính độ pH của một dung dịch có nồng độ ion hydrogen là 0,1 mol/lít.
- b) độ pH sẽ biến đổi như thế nào nếu nồng độ ion hydrogen giảm?
- c) Xác định nồng độ ion hydrogen trong bia biết độ pH của bia là khoảng 4,5.
- 29. Tính đạo hàm của các hàm số sau:
a) $y = 3x^2 - 2\sqrt{x}$;

b) $y = \sqrt{1+2x-x^2}$;

c) $y = \tan\frac{x}{2} - \cot\frac{x}{2}$;

d) $y = e^{ex} + \ln x^2$.

- 30. Một chất điểm chuyển động có phương trình $s(t) = t^3 - 3t^2 - 9t + 2$, ở đó thời gian $t > 0$ tính bằng giây và quăng đường $s$ tính bằng mét.
- a) Tính vận tốc của chất điểm tại thời điểm $t = 2$ giây.
- b) Tính gia tốc của chất điểm tại thời điểm $t = 3$ giây.
- c) Tính gia tốc của chất điểm tại thời điểm vận tốc bằng 0.
- d) Tính vận tốc của chất điểm tại thời điểm gia tốc bằng 0.
---
*108*

- 31. Cho tử diện OABC có $OA = OB = OC = a$, $\widehat{AOB} = \widehat{AOC} = 60^\circ$ và $\widehat{BOC} = 90^\circ$.
- a) Chứng minh rằng $(OBC) \perp (ABC)$.
- b) Tính theo $a$ khoảng cách từ $O$ đến mặt phẳng $(ABC)$ và thể tích khối tử diện $OABC$.
- 32. Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $a$. Biết $SA \perp (ABCD)$ và $SA = a\sqrt{2}$. Mặt phẳng $(P)$ đi qua điểm $A$ và vuông góc với đường thẳng $SC$, cắt các cạnh $SC, SB, SD$ lần lượt tại $M, E, F$.
- a) Chứng minh rằng $AE \perp (SBC)$.
- b) Tính theo $a$ thể tích khối chóp $S.ABCD$ và hình chóp $S.AEMF$.
- 33. Cho hình lăng trụ tam giác đều $ABC.A'B'C'$ có $AB = a, AA' = a\sqrt{2}$. Gọi $M, N$ lần lượt là trung điểm của cạnh $BB'$ và $CC'$. Mặt phẳng $(A'MN)$ cắt đường thẳng $AB, AC$ tương ứng tại $H$ và $K$.
- a) Chứng minh rằng $MN \parallel HK$.
- b) Tính theo $a$ thể tích khối chóp $A'.AHK$.
- 34. Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình thoi cạnh $a$ và $\widehat{BAD} = 60^\circ$. Biết $SA \perp (ABCD)$ và $SA = a$.
- a) Chứng minh rằng $BD \perp SC$.
- b) Tính theo $a$ khoảng cách giữa hai đường thẳng $BD$ và $SC$.
- 35. Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình chữ nhật, $AD = a, AB = a\sqrt{2}$. Biết $SA \perp (ABCD)$ và $SA = a\sqrt{3}$. Gọi $M$ là trung điểm của cạnh $CD$.
- a) Chứng minh rằng $BD \perp (SAM)$.
- b) Tính theo $a$ thể tích khối chóp $S.ABMD$.
- 36. Trong đại dịch Covid-19, một doanh nghiệp muốn hỗ trợ các gia đình thuộc nhóm 25% hộ gia đình có thu nhập thấp nhất ở một địa phương. Một mẫu số liệu ghép nhóm về thu nhập của các hộ gia đình ở địa phương này được cho trong bảng sau:
<table><tr><td>Thu nhập (triệu đồng/tháng)</td><td>[2; 5)</td><td>[5; 8)</td><td>[8; 11)</td><td>[11; 14)</td><td>[14; 17)</td><td>[17; 20)</td></tr><tr><td>Số hộ gia đình</td><td>8</td><td>17</td><td>35</td><td>56</td><td>27</td><td>15</td></tr></table>
Dựa trên mẫu số liệu trên, hãy xác định hộ gia đình có thu nhập dưới bao nhiêu sẽ nhận được hỗ trợ của doanh nghiệp đó?
- 37. Hai bạn Dùng và Cường tham gia một kì thi học sinh giải môn Toán. Xác suất để Dùng và Cường đạt giải tương ứng là 0,85 và 0,9. Tính xác suất để:
- a) Có ít nhất một trong hai bạn đạt giải;
- b) Có đúng một bạn đạt giải.
- 38. Một máy bay có 4 động cơ trong đó 2 động cơ ở carnh phải và 2 động cơ ở carnh trái. Chuyển bay hạ carnh an toàn khi trên mỗi carnh của nó có ít nhất một động cơ không bị lối. Giả sử mỗi động cơ ở carnh phải có xác suất bị lối là 0,01 và mỗi động cơ ở carnh trái có xác suất bị lối là 0,015. Các động cơ hoạt động độc lập với nhau. Tính xác suất để chuyển bay hạ carnh an toàn.
---
*109*

## BẢNG TRA CỨU THUẬT NGỮ

- B Bất phương trình lôgarit 23
- Bất phương trình mũ 22
- Biến cố độc lập 69
- Biến cố giao 68
- Biến cố hợp 67
- Biến cố xung khắc 72
- C Căn bậc n 6
- Công thức cộng 74
- Công thức nhân 76
- Cơ số (của luỹ thua) 5
- Cơ số (của lôgarit) 10
- Chiều cao của hình chóp 55
- Chiều cao của hình lăng trụ 56
- Đ Đạo hàm cấp hai 95
- Đạo hàm 82
- Đạo hàm của hàm số hợp 90
- Đạo hàm của hàm số tại một điểm 82
- Đạo hàm của hàm số trên một khoảng 83
- Đường thẳng vuông góc với mặt phẳng 31
- Đường vuông góc chung 57
- G Gia tốc tức thời 95
- Góc giữa hai đường thẳng 28
- Góc giữa hai mặt phẳng 44
- Góc giữa đường thẳng và mặt phẳng 41
- Góc nhị diện 47
- Góc phẳng nhị diện 48
- H Hai đường thẳng vuông góc 29
- Hai mặt phẳng vuông góc 44
- Hàm số hợp 90
- Hàm số lôgarit 18
- Hàm số mũ 16
- Hệ số góc của tiếp tuyến 85
- Hình chiếu vuông góc 39
- Hình chóp cụt đều 52
- Hình đứng 50
- Hình lăng trụ đều 50
- Hình lăng trụ đứng 49
- K Khoảng cách giữa đường thẳng và mặt phẳng song song 56
- Khoảng cách giữa hai đường thẳng chéo nhau 53
- Khoảng cách giữa hai mặt phẳng song song 56
- Khoảng cách từ một điểm đến một đường thẳng 55
- Khoảng cách từ một điểm đến một mặt phẳng 55
- L Lãi kép theo định kì 4
- Lãi kép liên tục 13
- Lôgarit cơ số a 10
- Lôgarit thập phân 12
- Lôgarit tự nhiên 13
- Luỹ thua với số mũ hữu tỉ 7
- Luỹ thua với số mũ nguyên 5
- Luỹ thua với số mũ thực 8
- Luỹ thua với số mũ vô tỉ 8
- M ặt phẳng trung trực của đoạn thẳng 34
- P Phép chiếu vuông góc 38
- Phương trình tiếp tuyến 85
- Phương trình lôgarit cơ bản 21
- Phương trình mũ cơ bản 20
- S Số e 13
- T Thể tích khối chóp 61
- Thể tích của khối 62
- Thể tích của khối lăng trụ 61
- Thể tích của khối chóp cụt đều 61
- Tiếp điểm 84
- Tiếp tuyến 84
- V Vận tốc tức thời 83
---
*110*

## BẢNG GIẢI THÍCH THUẬT NGỮ

<table><thead><tr><td>THUẬT NGỮ</td><td>GIẢI THÍCH</td></tr></thead><tbody><tr><td>Bất phương trình lôgarit</td><td>Bất phương trình có chứa ẩn số trong biểu thức dưới dấu lôgarit</td></tr><tr><td>Bất phương trình mũ</td><td>Bất phương trình có chứa ẩn số trong số mũ của luỹ thua</td></tr><tr><td>Đạo hàm</td><td>Đạo hàm của hàm số f(x) tại điểm x₀ là giới hạn lim<sub>x→0</sub> (f(x) - f(x₀))/(x - x₀) nếu giới hạn này tồn tại và hữu hạn</td></tr><tr><td>Góc nhị diện</td><td>Hình gồm hai nữa mặt phẳng (P), (Q) có chung bờ a được gọi là một góc nhị diện</td></tr><tr><td>Góc giữa hai mặt phẳng</td><td>Góc giữa hai đường thẳng lần lượt vuông góc với hai mặt phẳng.</td></tr><tr><td>Góc phẳng nhị diện</td><td>Góc xOy, trong đó O là điểm bất ki thuộc cạnh a của góc nhị diện [P, a, Q]; Ox, Oy tương ứng là hai tia thuộc (P), (Q) và vuông góc với a</td></tr><tr><td>Hai biến cố độc lập</td><td>Hai biến cố mà việc xảy ra hay không xảy ra của biến cố này không làm ảnh hưởng tới xác suất của biến cố kia</td></tr><tr><td>Hai biến cố xung khắc</td><td>Hai biến cố mà nếu biến cố này xảy ra thì biến cố kia không xảy ra</td></tr><tr><td>Hai mặt phẳng vuông góc</td><td>Hai mặt phẳng mà góc giữa chúng bằng 90°</td></tr><tr><td>Hàm số sơ cấp cơ bản</td><td>Hàm số đa thức, hàm số lượng giác, hàm số mũ và hàm số lôgarit</td></tr><tr><td>Hàm số sơ cấp</td><td>Hàm số tạo thành từ các hàm số sơ cấp cơ bản bằng một số hữu hạn các phép toán cộng, trừ, nhân, chia, phép lấy căn và phép lấy hàm hợp</td></tr><tr><td>Hình chóp đều</td><td>Hình chóp có đáy là đa giác đều và các cạnh bên bằng nhau</td></tr><tr><td>Hình đứng</td><td>Hình lăng trụ đứng có đáy là hình bình hành</td></tr><tr><td>Hình lăng trụ đứng</td><td>Hình lăng trụ có cạnh bên vuông góc với đáy</td></tr><tr><td>Hình lăng trụ đều</td><td>Hình lăng trụ đứng có đáy là đa giác đều</td></tr><tr><td>Phương pháp đưa về cùng cơ số</td><td>Phương pháp giải một số phương trình mũ (hoặc phương trình lôgarit) bằng cách đưa các luỹ thua (hoặc các lôgarit) trong phương trình về luỹ thua (hoặc lôgarit) với cùng một cơ số</td></tr><tr><td>Phương pháp lôgarit hoá</td><td>Phương pháp giải một số phương trình mũ (có cả hai vế đều dương) bằng cách lấy lôgarit cả hai vế theo cùng một cơ số thích hợp nào đó</td></tr><tr><td>Phương trình lôgarit</td><td>Phương trình có chứa ẩn số trong biểu thức dưới dấu lôgarit</td></tr><tr><td>Phương trình mũ</td><td>Phương trình có chứa ẩn số trong số mũ của luỹ thua</td></tr><tr><td>Phép chiếu vuông góc</td><td>Phép chiếu song song lên một mặt phẳng theo phương vuông góc với mặt phẳng đó</td></tr><tr><td>Quy tắc tính đạo hàm bằng định nghĩa</td><td>Quy tắc chỉ ra các bước tính đạo hàm của hàm số tại một điểm theo định nghĩa</td></tr></tbody></table>
---
*111*

Nhà xuất bản Giáo dục Việt Nam xin trân trọng cảm on các tác giả có tác phẩm, tư liệu được sử dụng, trích dẫn trong cuốn sách này.
## Chịu trách nhiệm xuất bản:

Chủ tịch Hội đồng Thành viên NGUYỄN ĐỨC THÁI Tổng Giám đốc HOÀNG LÊ BÁCH
## Chịu trách nhiệm nội dung:

Tổng biên tập PHẠM VĨNH THÁI
Biên tập nội dung: HOÀNG THỊ THANH – LƯU THẾ SƠN
Biên tập mĩ thuật: NGUYỄN BÍCH LA
Thiết kế sách: NGUYỄN ĐÌNH HƯƠNG
Trình bày bìa: NGUYỄN BÍCH LA
Minh hoạ: BÙI VIỆT DUY
Sửa bản in: PHAN THỊ THANH BÌNH – PHẠM THỊ TÌNH
Chế bản: CÔNG TY CỔ PHẦN MĨ THUẬT VÀ TRUYỀN THÔNG
## Bản quyền thuộc Nhà xuất bản Giáo dục Việt Nam.

Tất cả các phần của nội dung cuốn sách này đều không được sao chép, lưu trữ, chuyển thể dưới bất kì hình thức nào khi chưa có sự cho phép bằng văn bản của Nhà xuất bản Giáo dục Việt Nam.
## TOÁN 11 - TẬP HAI

Mã số: ...
In ... bản, (QĐ ...) khô 19 x 26,5 cm.
Đơn vị in: ...
Địa chỉ: ...
Số ĐKXB: ....
Số QĐXB: .../QĐ - GD - HN ngày ... tháng ... năm ....
In xong và nộp lưu chiếu tháng ... năm 20...
Mã số ISBN: Tập một: ...
Tập hai: ...
HUÂN CHƯƠNG HỔ CHỈ MINH
## BỘ SÁCH GIÁO KHOA LỚP 11 – KẾT NỐI TRI THỨC VỚI CUỘC SỐNG

- 1. Ngữ văn 11, tập một
- 2. Ngữ văn 11, tập hai
- 3. Chuyên đề học tập Ngữ văn 11
- 4. Toán 11, tập một
- 5. Toán 11, tập hai
- 6. Chuyên đề học tập Toán 11
- 7. Lịch sử 11
- 8. Chuyên đề học tập Lịch sử 11
- 9. Diịa lí 11
- 10. Chuyên đề học tập Diịa lí 11
- 11. Giáo dục Kinh tế và Pháp luật 11
- 12. Chuyên đề học tập Giáo dục Kinh tế và Pháp luật 11
- 13. Vật lí 11
- 14. Chuyên đề học tập Vật lí 11
- 15. Hoá học 11
- 16. Chuyên đề học tập Hoá học 11
- 17. Sinh học 11
- 18. Chuyên đề học tập Sinh học 11
- 19. Công nghệ 11 – Công nghệ cơ khí
- 20. Chuyên đề học tập Công nghệ 11 – Công nghệ cơ khí
- 21. Công nghệ 11 – Công nghệ chăn nuôi
- 22. Chuyên đề học tập Công nghệ 11 – Công nghệ chăn nuôi
- 23. Tin học 11 – Định hướng Khoa học máy tính
- 24. Tin học 11 – Định hướng Tin học ứng dụng
- 25. Chuyên đề học tập Tin học 11 – Định hướng Tin học ứng dụng
- 26. Chuyên đề học tập Tin học 11 – Định hướng Khoa học máy tính
- 27. Mĩ thuật 11 – thiết kế mĩ thuật đa phương tiện
- 28. Mĩ thuật 11 – thiết kế đồ hoạ
- 29. Mĩ thuật 11 – thiết kế thời trang
- 30. Mĩ thuật 11 – thiết kế mĩ thuật sân khấu, điện ảnh
- 31. Mĩ thuật 11 – Lí luận và lịch sử mĩ thuật
- 32. Mĩ thuật 11 – Diêu khắc
- 33. Mĩ thuật 11 – Kiến trúc
- 34. Mĩ thuật 11 – Hội hoạ
- 35. Mĩ thuật 11 – Đổ hoạ (tranh in)
- 36. Mĩ thuật 11 – thiết kế công nghiệp
- 37. Chuyên đề học tập Mĩ thuật 11
- 38. Âm 11
- 39. Chuyên đề học tập Âm 11
- 40. Hoạt động trải nghiệm, hướng nghiệp 11
- 41. Giáo dục thể chất 11 – Bóng chuyển
- 42. Giáo dục thể chất 11 – Bóng đá
- 43. Giáo dục thể chất 11 – Cầu lông
- 44. Giáo dục thể chất 11 – Bóng rổ
- 45. Giáo dục quốc phòng và an ninh 11
- 46. Tiếng Anh 11 – Global Success – Sách học sinh
## Các đơn vị đâu mối phát hành

- **Miền Bắc:** CTCP Đầu tư và Phát triển Giáo dục Hà Nội CTCP Sách và thiết bị Giáo dục
- **Miền Trung:** CTCP Đầu tư và Phát triển Giáo dục Đà Nẵng CTCP Sách và thiết bị Giáo dục
- **Miền Nam:** CTCP Đầu tư và Phát triển Giáo dục Phương Nam CTCP Sách và thiết bị Giáo dục CTCP Sách và thiết bị Giáo dục Cửu Long
- **Sách điện tử:** http://hanhtrangso.nxbgd.vn
---
*Kích hoạt để mở học liệu điện tử: Cào lớp nhú trên tem để nhận mã số. Truy cập http://hanhtrangso.nxbgd.vn và nhập mã số tại biểu tượng chìa khoá.*

---
*+*

---
*Giá: ... đ*

