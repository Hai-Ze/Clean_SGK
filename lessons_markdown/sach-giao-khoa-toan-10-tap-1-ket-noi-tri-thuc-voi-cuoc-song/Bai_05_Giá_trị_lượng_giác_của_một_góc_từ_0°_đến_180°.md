# Bai 05 Giá trị lượng giác của một góc từ 0° đến 180°

================================================================================

- 2.11. Cho hệ bất phương trình $\begin{cases} x - y < -3 \\ 2y \ge -4 \end{cases}$. Điều nào sau đây thuộc miền nghiệm của hệ đã cho?
- A. (0; 0).
- B. (-2; 1).
- C. (3; -1).
- D. (-3; 1).
## B - TỰ LUẬN

- 2.12. Biểu diễn miền nghiệm của bất phương trình $\frac{x+y}{2} \ge \frac{2x-y+1}{3}$ trên mặt phẳng toạ độ.
- 2.13. Biểu diễn miền nghiệm của hệ bất phương trình $\begin{cases} x+y < 1 \\ 2x-y \ge 3 \end{cases}$ trên mặt phẳng toạ độ.
- 2.14. Biểu diễn miền nghiệm của hệ bất phương trình $\begin{cases} y-2x \le 2 \\ y \le 4 \\ x \le 5 \\ x+y \ge -1 \end{cases}$ trên mặt phẳng toạ độ.
Từ đó tìm giá trị lớn nhất và giá trị nhỏ nhất của biểu thức $F(x; y) = -x - y$ với $(x; y)$ thoả mãn hệ trên.
- 2.15. Bác An đâu tư 1,2 tỉ đồng vào ba loại trái phiếu: trái phiếu chính phủ với lãi suất 7% một năm, trái phiếu ngân hàng với lãi suất 8% một năm và trái phiếu doanh nghiệp rủi ro cao với lãi suất 12% một năm. Vì lí do giảm thuế, bác An muốn số tiền đâu tư trái phiếu chính phủ gấp ít nhất 3 lần số tiền đâu tư trái phiếu ngân hàng. nữa, để giảm thiếu rủi ro, bác An đâu tư không quá 200 triệu đồng cho trái phiếu doanh nghiệp. Hỏi bác An nên đâu tư mỗi loại trái phiếu bao nhiêu tiền để lợi nhuận thu được sau một năm là lớn nhất?
- 2.16. Một công ty dự định chi tối đa 160 triệu đồng cho quảng cáo một sản phẩm mới trong một tháng trên các đài phát thanh và truyền hình. Biết cùng một thời lượng quảng cáo, số người mới quan tâm đến sản phẩm trên truyền hình gấp 8 lần trên đài phát thanh, tức là quảng cáo trên truyền hình có hiệu quả gấp 8 lần trên đài phát thanh. Đài phát thanh chỉ nhận các quảng cáo có tổng thời lượng trong một tháng tối đa là 900 giây với chi phí là 80 nghìn đồng/giây. Đài truyền hình chỉ nhận các quảng cáo có tổng thời lượng trong một tháng tối đa là 360 giây với chi phí là 400 nghìn đồng/giây. Công ty cần đặt thời gian quảng cáo trên các đài phát thanh và truyền hình như thế nào để hiệu quả nhất?
Gợi ý. Nếu coi hiệu quả khi quảng cáo 1 giây trên đài phát thanh là 1 (đơn vị) thì hiệu quả khi quảng cáo 1 giây trên đài truyền hình là 8 (đơn vị). Khi đó hiệu quả quảng cáo $x$ (giây) trên đài phát thanh và $y$ (giây) trên truyền hình là $F(x, y) = x + 8y$. Ta cần tìm giá trị lớn nhất của hàm $F(x, y)$ với $x, y$ thoả mãn các điều kiện trong đề bài.
---
*32*

## CHƯƠNG III # HỆ THỨC LƯỢNG TRONG TAM GIÁC

Lượng giác được phát triển từ nhu cầu tính toán góc và khoảng cách trong rất nhiều lĩnh vực như thiên văn học, lập bản đồ, bản vẽ thiết kế, khảo sát và tìm tầm bắn của pháo binh.
Ở lớp 9, em đã biết tỉ số lượng giác của một góc nhọn. Chương này mở rộng khái niệm đó cho một góc bất kì từ 0° đến 180°.
##ios 5

## GIÁ TRỊ LƯỢNG GIÁC CỦA MỘT GÓC TỪ 0° ĐẾN 180°

### THUẬT NGỮ

- Giá trị lượng giác của một góc
- Hai góc bù nhau
### KIỂN THỨC, KĨ NĂNG

- ghi biết giá trị lượng giác của một góc từ 0° đến 180°.
- giải thích hệ thức liên hệ giữa các giá trị lượng giác của hai góc phụ nhau, bù nhau.
- sử dụng máy tính cầm tay để tính các giá trị lượng giác của một góc.
- vận dụng giải một số bài toán có nội dung thực tiễn.
$$
\sin \alpha = \frac{b}{a}
$$

$$
\cos \alpha = \frac{c}{a}
$$

$$
\tan \alpha = \frac{b}{c}
$$

$$
\cot \alpha = \frac{c}{b}
$$

> *Hình 3.1*

Bạn đã biết tỉ số lượng giác của một góc nhọn. Đối với góc tù thì sao?
---
*33*

## # 1. GIÁ TRỊ LƯỢNG GIÁC CỦA MỘT GÓC

Trong mặt phẳng toạ độ Oxy,a đường tròn tâm O, bán kính R = 1 nằm phía trên trục hoành (H.3.2) được gọi là **nửa đường tròn đơn vị**.
Cho trước một góc $\alpha$, $0^{\circ} \le \alpha \le 180^{\circ}$. Khi đó, có duy nhất điểm $M(x_0; y_0)$ trêna đường tròn đơn vị nói trên để $\widehat{xOM} = \alpha$.
> *Hình 3.2*

H01. a) Nêu nhận xét về vị trí của điểm $M$ trêna đường tròn đơn vị trong mỗi trường hợp sau:
$\bullet \alpha = 90^{\circ};$

$\bullet \alpha < 90^{\circ};$

$\bullet \alpha > 90^{\circ}.$

b) Khi $0^{\circ} < \alpha < 90^{\circ}$, nêu mối quan hệ giữa $\cos \alpha$, $\sin \alpha$ với hoành độ và tung độ của điểm $M$.
Mở rộng khái niệm tỉ số lượng giác của một góc nhọn cho một góc bất kì từ $0^{\circ}$ đến $180^{\circ}$, ta có định nghĩa sau:
Với mỗi góc $\alpha$ ($0^{\circ} \le \alpha \le 180^{\circ}$), gọi $M(x_0; y_0)$ là điểm trêna đường tròn đơn vị sao cho $\widehat{xOM} = \alpha$. Khi đó:
- $\sin$ của góc $\alpha$ là tung độ $y_0$ của điểm $M$, được kí hiệu là $\sin \alpha$;
- $\cos$ của góc $\alpha$ là hoành độ $x_0$ của điểm $M$, được kí hiệu là $\cos \alpha$;
- Khi $\alpha \ne 90^{\circ}$ (hay là $x_0 \ne 0$), tang của $\alpha$ là $\frac{y_0}{x_0}$, được kí hiệu là $\tan \alpha$;
- Khi $\alpha \ne 0^{\circ}$ và $\alpha \ne 180^{\circ}$ (hay là $y_0 \ne 0$), cotang của $\alpha$ là $\frac{x_0}{y_0}$, được kí hiệu là $\cot \alpha$.
Từ định nghĩa trên, ta có:
$$
\tan \alpha = \frac{\sin \alpha}{\cos \alpha} (\alpha \ne 90^{\circ}); \cot \alpha = \frac{\cos \alpha}{\sin \alpha} (\alpha \ne 0^{\circ} \text{ và } \alpha \ne 180^{\circ}); \tan \alpha = \frac{1}{\cot \alpha} (\alpha \notin \{0^{\circ}; 90^{\circ}; 180^{\circ}\}).
$$

Sau đây là bảng giá trị lượng giác (GTLG) của một số góc đặc biệt mà em nên nhớ.
<table><tr><td><br>GTLG</td><td>0°</td><td>30°</td><td>45°</td><td>60°</td><td>90°</td><td>180°</td></tr><tr><td>sin </td><td>0</td><td>1/2</td><td>√2/2</td><td>√3/2</td><td>1</td><td>0</td></tr><tr><td>cos </td><td>1</td><td>√3/2</td><td>√2/2</td><td>1/2</td><td>0</td><td>-1</td></tr><tr><td>tan </td><td>0</td><td>√3/3</td><td>1</td><td>√3</td><td>||</td><td>0</td></tr><tr><td>cot </td><td>||</td><td>√3</td><td>1</td><td>√3/3</td><td>0</td><td>||</td></tr></table>
Trong bảng, kí hiệu || chỉ giá trị lượng giác tương ứng không xác định.
> *Bảng 3.1*

---
*34*

## Ví dụ 1. Tìm các giá trị lượng giác của góc 135°.

Giải (H.3.3)
Gọi $M$ là điểm trên nữa đường tròn đơn vị sao cho $\angle xOM = 135^\circ$. Gọi $N, P$ tương ứng là hình chiếu vuông góc của $M$ lên các trục $Ox, Oy$.
Vì $\angle xOM = 135^\circ$ nên $\angle MON = 45^\circ, \angle MOP = 45^\circ$. Vì vậy các tam giác $MON, MOP$ là vuông cân với cạnh huyền $OM = 1$.
Từ đó, ta có $ON = OP = \frac{\sqrt{2}}{2}$. ặt khác, điểm $M$ nằm bên trái trục tung nên có toạ độ là $\left(-\frac{\sqrt{2}}{2}; \frac{\sqrt{2}}{2}\right)$.
Theo định nghĩa, ta có:
$$
\sin 135^\circ = \frac{\sqrt{2}}{2}; \quad \cos 135^\circ = -\frac{\sqrt{2}}{2};
$$

$$
\tan 135^\circ = -1; \quad \cot 135^\circ = -1.
$$

> *Hình 3.3*

> *Hình 3.4*

## Lpolation tập 1. Tìm các giá trị lượng giác của góc 120° (H.3.4).

Ta có thể sử dụng máy tính cầm tay để tính (đúng hoặc gần đúng) các giá trị lượng giác của một góc và tính góc khi biết giá trị lượng giác của góc đó.
Chẳng hạn, với một loại máy tính cầm tay, sau khi mở máy ta bấm phím `SHIFT MODE` (SETUP) rồi bấm phím `3` để chọn đơn vị đo góc là “độ”. Sau đó tính giá trị lượng giác của góc hoặc tính góc khi biết giá trị lượng giác của góc đó.
- Tính giá trị lượng giác của một số góc:
<table><thead><tr><td>Tính</td><td>Bấm phím</td><td>Kết quả</td></tr></thead><tbody><tr><td>sin 48°50'40"</td><td>sin 4 8 ... 5 0 ... 4 0 ... =</td><td>sin 48°50'40" ≈ 0,7529256291</td></tr><tr><td>cos 112°12'45"</td><td>cos 1 1 2 ... 1 2 ... 4 5 ... =</td><td>cos 112°12'45" ≈ -0,3780427715</td></tr><tr><td>tan 15°</td><td>tan 1 5 =</td><td>tan 15° = 2 - √3</td></tr></tbody></table>
- Tìm góc khi biết một giá trị lượng giác của góc đó:
<table><thead><tr><td>Tìm x, biết</td><td>Bấm phím</td><td>Kết quả</td></tr></thead><tbody><tr><td>sin x = 0,3456</td><td>SHIFT sin (sin⁻¹) 0 • 3 4 5 6 = ...</td><td>x ≈ 20°13'7"</td></tr></tbody></table>
### Chú ý

- Khi tìm $x$ biết $\sin x$, máy tính chỉ đưa ra giá trị $x \le 90^\circ$.
- Muốn tìm $x$ khi biết $\cos x, \tan x$, ta cũng làm tương tự như trên, chỉ thay phím `sin` tương ứng bởi phím `cos, tan`.
---
*35*

## 2. MỐI QUAN HỆ GIỮA CÁC GIÁ TRỊ LƯỢNG GIÁC CỦA HAI GÓC BÙ NHAU

Ở lớp 9, em đã biết mối quan hệ giữa tỉ số lượng giác của hai góc phụ nhau. Trong mục này, em hãy tìm mối quan hệ giữa các giá trị lượng giác của hai góc bù nhau.
Đối với một góc $\alpha$ tuỳ ý ($0° \le \alpha \le 180°$), gọi $M, M'$ là hai điểm trên nửa đường tròn đơn vị tương ứng với hai góc bù nhau $\alpha$ và $180° - \alpha$ ($\widehat{xOM} = \alpha, \widehat{xOM'} = 180° - \alpha$) (H.3.5).
> *Hình 3.5*

- H02. Nêu nhận xét về vị trí của hai điểm $M, M'$ đối với trục $Oy$. Từ đó, nêu các mối quan hệ giữa $\sin \alpha$ và $\sin(180° - \alpha)$, giữa $\cos \alpha$ và $\cos(180° - \alpha)$.
Đối với hai góc bù nhau, $\alpha$ và $180° - \alpha$, ta có:
$$
\bullet \sin(180° - \alpha) = \sin \alpha;
$$

$$
\bullet \cos(180° - \alpha) = -\cos \alpha;
$$

$$
\bullet \tan(180° - \alpha) = -\tan \alpha \ (\alpha \neq 90°);
$$

$$
\bullet \cot(180° - \alpha) = -\cot \alpha \ (0° < \alpha < 180°).
$$

- Ví dụ 2. Tính các giá trị lượng giác của các góc 120°, 135°, 150°.
Giải
Do các góc 120°, 135°, 150° tương ứng bù với các góc 60°, 45°, 30° nên từ Bảng 3.1, ta cũng có bảng các giá trị lượng giác sau:
<table><thead><tr><th><br>GTLG</th><th>120°</th><th>135°</th><th>150°</th></tr></thead><tbody><tr><th>sin </th><td>√3/2</td><td>√2/2</td><td>1/2</td></tr><tr><th>cos </th><td>-1/2</td><td>-√2/2</td><td>-√3/2</td></tr><tr><th>tan </th><td>-√3</td><td>-1</td><td>-√3/3</td></tr><tr><th>cot </th><td>-√3/3</td><td>-1</td><td>-√3</td></tr></tbody></table>
> *Bảng 3.2*

Hai góc bù nhau có $\sin$ bằng nhau; có $\cos\alpha$, $\tan\alpha$, $\cot\alpha$ đối nhau.
- Lpolation tập 2. Trong Hình 3.6, hai điểm $M, N$ ứng với hai góc phụ nhau $\alpha$ và $90° - \alpha$ ($\widehat{xOM} = \alpha, \widehat{xON} = 90° - \alpha$). Chứng minh rằng $\Delta MOP = \Delta NOQ$. Từ đó nêu mối quan hệ giữa $\cos \alpha$ và $\sin(90° - \alpha)$.
> *Hình 3.6*

Hai góc phụ nhau có $\sin$ góc này bằng $\cos\alpha$ góc kia, $\tan$ góc này bằng $\cot\alpha$ góc kia.
---
*36*

