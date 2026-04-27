# Bai 20 Hàm số mũ và hàm số lôgarit

================================================================================

Bài 20
HÀM SỐ MỮ VÀ HÀM SỐ LÔGARIT
## THUẬT NGỮ

- Hàm số mũ
- Hàm số lôgarit
## KIỂN THỨC, KĨ NĂNG

- NHận biết hàm số mũ và hàm số lôgarit. Nêu một số ví dụ thực tế về hàm số mũ, hàm số lôgarit.
- NHận dạng đồ thị của các hàm số mũ, hàm số lôgarit.
- Giải thích các tính chất của hàm số mũ, hàm số lôgarit thông qua đồ thị của chúng.
- Giải quyết một số vấn đề có liên quan đến môn học khác hoặc thực tiễn gắn với hàm số mũ và hàm số lôgarit.
Sự tăng trưởng dân số được ước tính theo công thức tăng trưởng mũ sau:
$$
A = Pe^{rt},
$$

trong đó $P$ là dân số của năm lấy làm mốc, $A$ là dân số sau $t$ năm, $r$ là tỉ lệ tăng dân số hằng năm. Biết rằng vào năm 2020, dân số Việt Nam là khoảng 97,34 triệu người và tỉ lệ tăng dân số là 0,91% (theo danso.org). Nếu tỉ lệ tăng dân số này giữ nguyên, hãy ước tính dân số Việt Nam vào năm 2050.
## 1. HÀM SỐ MỮ

## HĐ1. NHận biết hàm số mũ

- a) Tính $y = 2^x$ khi $x$ lần lượt nhận các giá trị $-1$; $0$; $1$. Với mỗi giá trị của $x$ có bao nhiêu giá trị của $y = 2^x$ tương ứng?
- b) Với những giá trị nào của $x$, biểu thức $y = 2^x$ có nghĩa?
Cho $a$ là số thực dương khác 1.
Hàm số $y = a^x$ được gọi là hàm số mũ cơ số $a$.
Trong các hàm số sau, những hàm số nào là hàm số mũ? Khi đó hãy chỉ ra cơ số.
a) $y = (\sqrt{2})^x$;

b) $y = 2^{-x}$;

c) $y = 8^{\frac{x}{3}}$;

d) $y = x^{-2}$.

## HĐ2. NHận dạng đồ thị và tính chất của hàm số mũ

Cho hàm số mũ $y = 2^x$.
- a) Hoàn thành bảng giá trị sau:
<table><tr><td>x</td><td>-3</td><td>-2</td><td>-1</td><td>0</td><td>1</td><td>2</td><td>3</td></tr><tr><td>y = 2<sup>x</sup></td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td></tr></table>
---
*16*

- b) Trong mặt phẳng toạ độ Oxy, biểu diễn các điểm $(x; y)$ trong bảng giá trị ở câu a. Bằng cách làm tương tự, lấy nhiều điểm $(x; 2^x)$ với $x \in \mathbb{R}$ và nối lại ta được đồ thị của hàm số $y = 2^x$.
- c) Từ đồ thị đã vẽ ở câu b, hãy kết luận về tập giá trị và tính chất biến thiên của hàm số $y = 2^x$.
Hàm số mũ $y = a^x$:
- Có tập xác định là $\mathbb{R}$ và tập giá trị là $(0; +\infty)$;
- Đồng biến trên $\mathbb{R}$ khi $a > 1$ và nghịch biến trên $\mathbb{R}$ khi $0 < a < 1$;
- Liên tục trên $\mathbb{R}$;
- Có đồ thị đi qua các điểm $(0; 1)$, $(1; a)$ và luôn nằm phía trên trục hoành.
> *Hình 6.1. Dạng đồ thị của hàm số $y = a^x$*

Ví dụ 1. Vẽ đồ thị hàm số $y = \left(\frac{1}{2}\right)^x$.
Giải
Lập bảng giá trị của hàm số tại một số điểm như sau:
<table><tr><td>$x$</td><td>$-3$</td><td>$-2$</td><td>$-1$</td><td>$0$</td><td>$1$</td><td>$2$</td><td>$3$</td></tr><tr><td>$y = \left(\frac{1}{2}\right)^x$</td><td>$8$</td><td>$4$</td><td>$2$</td><td>$1$</td><td>$\frac{1}{2}$</td><td>$\frac{1}{4}$</td><td>$\frac{1}{8}$</td></tr></table>
Hàm số $y = \left(\frac{1}{2}\right)^x$ còn được viết dưới dạng $y = 2^{-x}$.
Từ đó, ta vẽ được đồ thị của hàm số $y = \left(\frac{1}{2}\right)^x$ như Hình 6.2.
> *Hình 6.2*

Lpolation. Vẽ đồ thị của hàm số $y = \left(\frac{3}{2}\right)^x$.
---
*17*

## 2. HÀM SỐ LÔGARIT

### HĐ3. NHẬN BIẾT HÀM SỐ LÔGARIT

- a) Tính $y = \log_2 x$ khi $x$ lần lượt nhận các giá trị 1; 2; 4. Với mỗi giá trị của $x > 0$ có bao nhiêu giá trị của $y = \log_2 x$ tương ứng?
- b) Với những giá trị nào của $x$, biểu thức $y = \log_2 x$ có nghĩa?
Cho $a$ là số thực dương khác 1.
Hàm số $y = \log_a x$ được gọi là hàm số lôgarit cơ số $a$.
Trong các hàm số sau, những hàm số nào là hàm số lôgarit? Khi đó hãy chỉ ra cơ số.
a) $y = \log_{\sqrt{3}} x$;

b) $y = \log_{2^{-2}} x$;

c) $y = \log_x 2$;

d) $y = \log_{\frac{1}{x}} 5$.

### HĐ4. NHẬN DẠNG ĐỒ THỊ VÀ TÍNH CHẤT CỦA HÀM SỐ LÔGARIT

Cho hàm số lôgarit $y = \log_2 x$.
- a) Hoàn thành bảng giá trị sau:
<table><tr><td>$x$</td><td>$2^{-3}$</td><td>$2^{-2}$</td><td>$2^{-1}$</td><td>1</td><td>2</td><td>$2^2$</td><td>$2^3$</td></tr><tr><td>$y = \log_2 x$</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td><td>?</td></tr></table>
- b) Trong mặt phẳng toạ độ Oxy, biểu diễn các điểm $(x; y)$ trong bảng giá trị ở câu a. Bằng cách làm tương tự, lấy nhiều điểm $(x; \log_2 x)$ và nối lại ta được đồ thị của hàm số $y = \log_2 x$.
- c) Từ đồ thị đã vẽ ở câu b, hãy kết luận về tập giá trị và tính chất biến thiên của hàm số $y = \log_2 x$.
Hàm số lôgarit $y = \log_a x$:
- Có tập xác định là $(0; +\infty)$ và tập giá trị là $\mathbb{R}$;
- Đồng biến trên $(0; +\infty)$ khi $a > 1$ và nghịch biến trên $(0; +\infty)$ khi $0 < a < 1$;
- Liên tục trên $(0; +\infty)$;
- Có đồ thị đi qua các điểm $(1; 0)$, $(a; 1)$ và luôn nằm bên phải trục tung.
> *Hình 6.3. Dạng đồ thị của hàm số $y = \log_a x$*

---
*18*

