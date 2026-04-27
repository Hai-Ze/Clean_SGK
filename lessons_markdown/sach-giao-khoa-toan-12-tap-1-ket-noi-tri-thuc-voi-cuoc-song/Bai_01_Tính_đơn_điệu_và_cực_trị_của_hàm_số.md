# Bai 01 Tính đơn điệu và cực trị của hàm số

================================================================================

## LỜI NÓI ĐẦU

Các em học sinh yêu quý!
Trên tay các em là cuốn *TOÁN 12* của bộ sách “Kết nối tri thức với cuộc sống”. Đúng như tên gọi của bộ sách, các kiến thức trình bày ở đây chủ yếu xuất phát từ những tình huống của cuộc sống quanh ta và trở lại giúp ta giải quyết những vấn đề của cuộc sống. Vì thế, khi học Toán theo cuốn sách này, các em sẽ cảm nhận được rằng, Toán học thật là gần gũi.
Đoạn mở đâu của các chương, các bài học thường đưa ra những tình huống, những ví dụ thực tế cho thấy sự cần thiết phải đưa đến những khái niệm toán học mới. Qua đó, các em sẽ được trau dồi những kĩ năng cần thiết cho một công dân trong thời hiện đại, đó là khả năng “mô hình hoá”. Khi đã đưa vấn đề thực tiễn về bài toán (mô hình toán học), chúng ta sẽ phát hiện thêm những kiến thức toán học mới, để cùng với những kiến thức đã biết giải quyết bài toán thực tiễn đặt ra.
Hi vọng rằng, qua mỗi bài học, mỗi chương sách, qua mỗi vòng lặp từ thực tiễn đến tri thức toán học, rồi từ tri thức toán học quay về thực tiễn, *TOÁN 12* sẽ giúp các em trưởng thành nhanh chóng và trở thành người bạn thân thiết của các em.
Chúc các em thành công cùng *TOÁN 12*!
---
*3*

## # MỤC LỤC

## CHƯƠNG I. ỨNG DỤNG ĐẠO HÀM ĐỀ KHẢO SÁT VÀ VỀ ĐỒ THỊ HÀM SỐ

- Bài 1. Tính đơn điệu và cực trị của hàm số 5
- Bài 2. Giá trị lớn nhất và giá trị nhỏ nhất của hàm số 15
- Bài 3. Đường tiệm cận của đồ thị hàm số 20
- Bài 4. Khảo sát sự biến thiên và vẽ đồ thị của hàm số 26
- Bài 5. Ứng dụng đạo hàm để giải quyết một số vấn đề liên quan đến thực tiễn 33
- Bài tập cuối chương I 42
## CHƯƠNG II. VECTƠ VÀ HỆ TRỤC TOẠ ĐỘ TRONG KHÔNG GIAN

- Bài 6. Vecto trong không gian 45
- Bài 7. Hệ trục toạ độ trong không gian 60
- Bài 8. Biểu thức toạ độ của các phép toán vecto 67
- Bài tập cuối chương II 73
## CHƯƠNG III. CÁC SỐ ĐẠC TRƯNG ĐO MỨC ĐỘ PHÂN TÁN CỦA MẪU SỐ LIỆU GHÉP NHÓM

- Bài 9. Khoảng biến thiên và khoảng tức phân vị 75
- Bài 10. Phương sai và độ lệch chuẩn 80
- Bài tập cuối chương III 85
## HOẠT ĐỘNG THỰC HÀNH TRẢI NGHIỆM

- Khảo sát và vẽ đồ thị hàm số với phần mềm GeoGebra 87
- Vẽ vecto tổng của ba vecto trong không gian bằng phần mềm GeoGebra 92
- Độ dài gang tay (gang tay của bạn dài bao nhiêu?) 94
- Bảng tra cứu từ ngữ 99
- Bảng giải thích thuật ngữ 100
---
*4*

## # CHƯƠNG I

## ỨNG DỤNG ĐẠO HÀM ĐỂ KHẢO SÁT VÀ VỀ ĐỒ THỊ HÀM SỐ

Trong chương này chúng ta ứng dụng đạo hàm để khảo sát sự biến thiên, vẽ đồ thị của hàm số và giải quyết những vấn đề thực tiễn liên quan.
##�Bài 1

### TÍNH ĐƠN ĐIỆU VÀ CỰC TRỊ CỦA HÀM SỐ

#### THUẬT NGỮ

- Bảng biến thiên
- Đồng biến
- Nghịch biến
- Cực đại
- Cực tiểu
- Cực trị
#### KIẾN THỨC, KĨ NĂNG

- NHận biết tính đồng biến, nghịch biến của một hàm số trên một khoảng dựa vào dấu đạo hàm cấp một của nó.
- Thể hiện tính đồng biến, nghịch biến của hàm số trong bảng biến thiên.
- NHận biết tính đơn điệu của hàm số thông qua bảng biến thiên hoặc thông qua hình ảnh hình học của đồ thị hàm số.
- NHận biết điểm cực trị, giá trị cực trị của hàm số thông qua bảng biến thiên hoặc thông qua hình ảnh hình học của đồ thị hàm số.
Xét một chất điểm chuyển động trên một trục số nằm ngang, chiều dương từ trái sang phải (H.1.1). Giả sử vị trí $s(t)$ (mét) của chất điểm trên trục số đã chọn tại thời điểm $t$ (giây) được cho bởi công thức
$$
s(t) = t^3 - 9t^2 + 15t, t \ge 0.
$$

Hỏi trong khoảng thời gian nào thì chất điểm chuyển động sang phải, trong khoảng thời gian nào thì chất điểm chuyển động sang trái?
> *Hình 1.1*

---
*5*

### HĐ2. NHận biết mối quan hệ giữa tính đơn điệu và dấu của đạo hàm

$$
\text{Xét hàm số } y = \begin{cases} -x & \text{nếu } x < -1 \\ 1 & \text{nếu } -1 \le x \le 1 \\ x & \text{nếu } x > 1 \end{cases}
$$

> *Hình 1.6*

- a) Xét dấu đạo hàm của hàm số trên các khoảng $(-\infty; -1)$, $(1; +\infty)$. Nêu nhận xét về mối quan hệ giữa tính đồng biến, nghịch biến và dấu đạo hàm của hàm số trên mỗi khoảng này.
- b) Có nhận xét gì về đạo hàm $y'$ và hàm số $y$ trên khoảng $(-1; 1)$?
### ĐỊNH LÍ

Cho hàm số $y = f(x)$ có đạo hàm trên khoảng $K$.
- a) Nếu $f'(x) > 0$ với mọi $x \in K$ thì hàm số $f(x)$ đồng biến trên khoảng $K$.
- b) Nếu $f'(x) < 0$ với mọi $x \in K$ thì hàm số $f(x)$ nghịch biến trên khoảng $K$.
### Chú ý

- Định lí trên vẫn đúng trong trường hợp $f'(x)$ bằng 0 tại một số hữu hạn điểm trong khoảng $K$.
- Người ta chứng minh được rằng, nếu $f'(x) = 0$ với mọi $x \in K$ thì hàm số $f(x)$ không đổi trên khoảng $K$.
### Ví dụ 2. Tìm các khoảng đồng biến, khoảng nghịch biến của hàm số $y = x^2 - 4x + 2$.

####

Tập xác định của hàm số là $\mathbb{R}$.
Ta có: $y' = 2x - 4$; $y' > 0$ với $x \in (2; +\infty)$; $y' < 0$ với $x \in (-\infty; 2)$.
Do đó, hàm số đồng biến trên khoảng $(2; +\infty)$, nghịch biến trên khoảng $(-\infty; 2)$.
### Lpolation tập 2. Tìm các khoảng đồng biến, khoảng nghịch biến của hàm số $y = -x^2 + 2x + 3$.

### b) Sử dụng bảng biến thiên xét tính đơn điệu của hàm số

### HĐ3. Xét tính đơn điệu của hàm số bằng bảng biến thiên

Cho hàm số $y = f(x) = x^3 - 3x^2 + 2x + 1$.
- a) Tính đạo hàm $f'(x)$ và tìm các điểm $x$ mà $f'(x) = 0$.
- b) Lập bảng biến thiên của hàm số, tức là lập bảng thể hiện dấu của đạo hàm và sự đồng biến, nghịch biến của hàm số trên các khoảng tương ứng.
- c) Nêu kết luận về khoảng đồng biến, nghịch biến của hàm số.
---
*7*

Các bước để xét tính đơn điệu của hàm số $y = f(x)$:
- 1. Tìm tập xác định của hàm số.
- 2. Tính đạo hàm $f'(x)$. Tìm các điểm $x_i$ ($i = 1, 2, \dots$) mà tại đó đạo hàm bằng 0 hoặc không tồn tại.
- 3. Sắp xếp các điểm $x_i$ theo thứ tự tăng dẫn và lập bảng biến thiên của hàm số.
- 4. Nêu kết luận về khoảng đồng biến, nghịch biến của hàm số.
### Ví dụ 3. Tìm các khoảng đơn điệu của hàm số $y = \frac{x^2 - 2x + 5}{x - 1}$.
**Giải**
Tập xác định của hàm số là $\mathbb{R} \setminus \{1\}$.
$$
\text{Ta có: } y' = \frac{(2x-2)(x-1) - (x^2-2x+5)}{(x-1)^2} = \frac{x^2-2x-3}{(x-1)^2}; y' = 0 \Leftrightarrow x = -1 \text{ hoặc } x = 3.
$$

Lập bảng biến thiên của hàm số:
Từ bảng biến thiên, ta có:
Hàm số đồng biến trên các khoảng $(-\infty; -1)$ và $(3; +\infty)$.
Hàm số nghịch biến trên các khoảng $(-1; 1)$ và $(1; 3)$.
### Ví dụ 4. Xét chiều biến thiên của hàm số $y = \frac{x-2}{x+1}$.
**Giải**
Tập xác định của hàm số là $\mathbb{R} \setminus \{-1\}$.
$$
\text{Ta có: } y' = \frac{(x+1) - (x-2)}{(x+1)^2} = \frac{3}{(x+1)^2} > 0, \text{ với mọi } x \neq -1.
$$

Lập bảng biến thiên của hàm số:
Việc tìm các khoảng đồng biến, nghịch biến của hàm số còn được nói gọn là xét chiều biến thiên của hàm số.
Từ bảng biến thiên, ta có: Hàm số đồng biến trên các khoảng $(-\infty; -1)$ và $(-1; +\infty)$.
---
*8*

L cruc 3. T im các khoảng đơn điệu cua cua ham so sau:
a) $y = \frac{1}{3}x^3 + 3x^2 + 5x + 2$;

b) $y = \frac{-x^2 + 5x - 7}{x - 2}$.

V crn 1. Gi al bai to an cua t in h ong m o 3 b a c c h thuc h i en l n l l u o t cua y e ca sau:
- a) Theo ý ngh i ha c o h o l cua d ao ham, v crn t o c v(t) l a d ao ham cua s(t). Ha y t im v crn t o c v(t).
- b) X et dau cua ham v(t), t u r do suy ra cau tr a l i.
Ch a t di em ch y en do n theo chi 3 d uong k h i v crn t o c v(t) > 0.
## 2. C ỰC TR I CỦA HÀM SỐ

## a) Khái niệm cực trị của hàm số

H 4. N h a n bi et k hái n i em c ực d l a i, c ực ti ểu c u a hà m số
Quan sát đồ thị của hàm số $y = x^3 + 3x^2 - 4$ (H.1.7). Xét dấu đạo hàm của hàm số đã cho và hoàn thành các bảng sau vào v o ̂n:
<table><tr><td>x</td><td>-3</td><td>-2</td><td>-1</td></tr><tr><td>y'</td><td>?</td><td>0</td><td>?</td></tr><tr><td>y</td><td>-4</td><td>?</td><td>-2</td></tr></table>
<table><tr><td>x</td><td>-1</td><td>0</td><td>1</td></tr><tr><td>y'</td><td>?</td><td>0</td><td>?</td></tr><tr><td>y</td><td>-2</td><td>?</td><td>0</td></tr></table>
> *Hình 1.7*

Tổng quát, ta có định nghĩa sau:
Cho hàm số $y = f(x)$ xác định và liên tục trên khoảng $(a; b)$ ($a$ có thể là $-\infty$, $b$ có thể là $+\infty$) và điểm $x_0 \in (a; b)$.
- Nếu tồn tại số $h > 0$ sao cho $f(x) < f(x_0)$ với mọi $x \in (x_0 - h; x_0 + h) \subset (a; b)$ và $x \neq x_0$ thì ta nói hàm số $f(x)$ đạt cực đại tại $x_0$.
- Nếu tồn tại số $h > 0$ sao cho $f(x) > f(x_0)$ với mọi $x \in (x_0 - h; x_0 + h) \subset (a; b)$ và $x \neq x_0$ thì ta nói hàm số $f(x)$ đạt cực tiểu tại $x_0$.
## Chú ý

- Nếu hàm số $y = f(x)$ đạt cực đại tại $x_0$ thì $x_0$ được gọi là điểm cực đại của hàm số $f(x)$. Khi đó, $f(x_0)$ được gọi là giá trị cực đại của hàm số $f(x)$ và kí hiệu là $f_{CD}$ hay $y_{CD}$.ú ̂n 0 (x_0; f(x_0)) được gọi là điểm cực đại của đồ thị hàm số.
- Nếu hàm số $y = f(x)$ đạt cực tiểu tại $x_0$ thì $x_0$ được gọi là điểm cực tiểu của hàm số $f(x)$. Khi đó, $f(x_0)$ được gọi là giá trị cực tiểu của hàm số $f(x)$ và kí hiệu là $f_{CT}$ hay $y_{CT}$.ú ̂n 0 (x_0; f(x_0)) được gọi là điểm cực tiểu của đồ thị hàm số.
- Các điểm cực đại và điểm cực tiểu được gọi chung là điểm cực trị. Giá trị cực đại và giá trị cực tiểu được gọi chung là giá trị cực trị (hay cực trị) của hàm số.
---
*9*

- Ví dụ 5. Hình 1.8 là đồ thị của hàm số $y = f(x)$. Hãy tìm các cực trị của hàm số.
Giải
Từ đồ thị hàm số, ta có:
Hàm số đạt cực tiểu tại $x = -1$ và $y_{CT} = y(-1) = 2$.
Hàm số đạt cực đại tại $x = 0$ và $y_{CD} = y(0) = 3$.
Hàm số đạt cực tiểu tại $x = 1$ và $y_{CT} = y(1) = 2$.
> *Hình 1.8*

- Lpolation tập 4. Hình 1.9 là đồ thị của hàm số $y = f(x)$. Hãy tìm các cực trị của hàm số.
> *Hình 1.9*

## b) Cách tìm cực trị của hàm số

- HĐ5. NHận biết cách tìm cực trị của hàm số
Cho hàm số $y = \frac{1}{3}x^3 - 3x^2 + 8x + 1$.
- a) Tính đạo hàm $f'(x)$ và tìm các điểm mà tại đó đạo hàm $f'(x)$ bằng 0.
- b) Lập bảng biến thiên của hàm số.
- c) Từ bảng biến thiên suy ra các điểm cực trị của hàm số.
## ĐỊNH LÍ

Giả sử hàm số $y = f(x)$ liên tục trên khoảng $(a; b)$ chứa điểm $x_0$ và có đạo hàm trên các khoảng $(a; x_0)$ và $(x_0; b)$. Khi đó:
- a) Nếu $f'(x) < 0$ với mọi $x \in (a; x_0)$ và $f'(x) > 0$ với mọi $x \in (x_0; b)$ thì $x_0$ là một điểm cực tiểu của hàm số $f(x)$.
- b) Nếu $f'(x) > 0$ với mọi $x \in (a; x_0)$ và $f'(x) < 0$ với mọi $x \in (x_0; b)$ thì $x_0$ là một điểm cực đại của hàm số $f(x)$.
---
*10*

Giải thích vì sao nếu $f'(x)$ không đổi dấu khi $x$ qua $x_0$ thì $x_0$ không phải là điểm cực trị của hàm số $f(x)$?
Định lí trên được viết gọn lại trong hai bảng biến thiên sau:
**Chú ý.** Từ định lí trên ta có các bước tìm cực trị của hàm số $y = f(x)$ như sau:
- 1. Tìm tập xác định của hàm số.
- 2. Tính đạo hàm $f'(x)$. Tìm các điểm mà tại đó đạo hàm $f'(x)$ bằng 0 hoặc đạo hàm không tồn tại.
- 3. Lập bảng biến thiên của hàm số.
- 4. Từ bảng biến thiên suy ra các cực trị của hàm số.
**Ví dụ 6.** Tìm cực trị của hàm số $y = x^3 - 6x^2 + 9x + 30$.
**Giải**
Tập xác định của hàm số là $\mathbb{R}$.
Ta có: $y' = 3x^2 - 12x + 9$; $y' = 0 \Leftrightarrow x = 1$ hoặc $x = 3$.
Lập bảng biến thiên của hàm số:
Từ bảng biến thiên, ta có:
Hàm số đạt cực đại tại $x = 1$ và $y_{CD} = y(1) = 34$.
Hàm số đạt cực tiểu tại $x = 3$ và $y_{CT} = y(3) = 30$.
**Chú ý.** Nếu $f'(x_0) = 0$ nhưng $f'(x)$ không đổi dấu khi $x$ qua $x_0$ thì $x_0$ không phải là điểm cực trị của hàm số. Chẳng hạn, hàm số $f(x) = x^3$ có $f'(x) = 3x^2$, $f'(0) = 0$, nhưng $x = 0$ không phải là điểm cực trị của hàm số (H.1.10).
> *Hình 1.10*

---
*11*

>> **Ví dụ 7.** Tìm cực trị của hàm số $y = \frac{x^2 - 2x + 9}{x - 2}$.
Giải
Tập xác định của hàm số là $\mathbb{R} \setminus \{2\}$.
$$
\text{Ta có: } y' = \frac{(2x-2)(x-2) - (x^2-2x+9)}{(x-2)^2} = \frac{x^2-4x-5}{(x-2)^2}; y' = 0 \Leftrightarrow x = -1 \text{ hoặc } x = 5.
$$

Lập bảng biến thiên của hàm số:
<table><tr><td>$x$</td><td>$-\infty$</td><td>$-1$</td><td>$2$</td><td>$5$</td><td>$+\infty$</td></tr><tr><td>$y'$</td><td>$+$</td><td>$0$</td><td>$-$</td><td>$-$</td><td>$0$</td><td>$+$</td></tr><tr><td>$y$</td><td>$-\infty$</td><td>$-4$</td><td>$-\infty$</td><td>$+\infty$</td><td>$8$</td><td>$+\infty$</td></tr></table>
Từ bảng biến thiên, ta có:
Hàm số đạt cực đại tại $x = -1$ và $y_{CD} = y(-1) = -4$.
Hàm số đạt cực tiểu tại $x = 5$ và $y_{CT} = y(5) = 8$.
>> **Ví dụ 8.** Tìm cực trị của hàm số $y = \frac{x+1}{x-1}$.
Giải
Tập xác định của hàm số là $\mathbb{R} \setminus \{1\}$.
$$
\text{Ta có: } y' = \frac{(x-1)-(x+1)}{(x-1)^2} = \frac{-2}{(x-1)^2} < 0, \text{ với mọi } x \neq 1.
$$

Lập bảng biến thiên của hàm số:
<table><tr><td>$x$</td><td>$-\infty$</td><td>$1$</td><td>$+\infty$</td></tr><tr><td>$y'$</td><td>$-$</td><td>$-$</td><td>$-$</td></tr><tr><td>$y$</td><td>$1$</td><td>$-\infty$</td><td>$+\infty$</td><td>$1$</td></tr></table>
Từ bảng biến thiên suy ra hàm số không có cực trị.
>> **Lpolation tập 5.** Tìm cực trị của các hàm số sau:
a) $y = x^4 - 3x^2 + 1$;

b) $y = \frac{-x^2 + 2x - 1}{x + 2}$.

>> **Vận dụng 2.** Một vật được phóng thẳng đứng lên trên từ độ cao 2 m với vận tốc ban đâu là 24,5 m/s. Trong Vật lí, ta biết rằng khi bỏ qua sức cản của không khí thì độ cao $h$ (mét) của vật sau $t$ (giây) được cho bởi công thức
$$
h(t) = 2 + 24,5t - 4,9t^2.
$$

Hỏi tại thời điểm nào thì vật đạt độ cao lớn nhất?
---
*12*

