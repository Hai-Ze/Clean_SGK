# Bai 09 Tích của một vectơ với một số

================================================================================

## Ví dụ 4. Hãy giải bài toán trong tình huống mở đầu.

Giải
Ta biểu thị hai bờ sông là hai đường thẳng song song $d_1, d_2$ (H.4.17). Giả sử tàu xuất phát từ $A \in d_1$ và bánh lái luôn được giữ để tàu tạo với bờ góc $\alpha$. Gọi $\vec{v}_r$ và $\vec{v}_n$ lần lượt là vecto vận tốc riêng của tàu và vận tốc dòng nước. Gọi $M, N$ là các điểm sao cho $\vec{v}_r = \overline{AM}, \vec{v}_n = \overline{MN}$.
> *Hình 4.17*

Khi đó tàu chuyển động với vecto vận tốc thực tế là $\vec{v} = \vec{v}_r + \vec{v}_n = \overline{AM} + \overline{MN} = \overline{AN}$.
Gọi $B, C$ tương ứng là giao điểm của $AN, AM$ với $d_2$. Tàu chuyển động thẳng từ $A$ đến $B$ với vecto vận tốc thực tế $\overline{AN}$, do đó thời gian cần thiết để tàu sang được bờ $d_2$ là $\frac{AB}{AN} = \frac{AC}{AM}$.
Mặt khác, $AM = |\vec{v}_r|$ không đổi nên $\frac{AC}{AM}$ nhỏ nhất $\Leftrightarrow AC$ nhỏ nhất $\Leftrightarrow AC \perp d_2 \Leftrightarrow AM \perp d_2$.
Vậy để tàu sang được bờ bên kia nhanh nhất, ta cần giữ bánh lái để tàu luôn vuông góc với bờ.
## Vận dụng. Tính lực kéo cần thiết để kéo một khẩu pháo có trọng lượng 22 148 N (ứng với khối lượng xấp xỉ 2 260 kg) lên một con dốc nghiêng 30° so với phương nằm ngang (H.4.18). Nếu lực kéo của mỗi người bằng 100 N, thì cần tối bao nhiêu người để kéo pháo?

> *Hình 4.18*

Chú ý. Ta coi khẩu pháo chịu tác động của ba lực: trọng lực $\vec{P}$ (có độ lớn $|\vec{P}| = 22 148$ N, có phương vuông góc với phương nằm ngang và hướng xuống dưới), phản lực $\vec{w}$ (có độ lớn $|\vec{w}| = |\vec{P}|\cos 30^\circ$, có phương vuông góc với mặt dốc và hướng lên trên) và lực kéo $\vec{F}$ (theo phương dốc, hướng từ chân dốc lên đỉnh dốc).
## BÀI TẬP

4.6. Cho bốn điểm $A, B, C, D$. Chứng minh rằng:
a) $\overline{AB} + \overline{BC} + \overline{CD} + \overline{DA} = \vec{0}$;

b) $\overline{AC} - \overline{AD} = \overline{BC} - \overline{BD}$.

4.7. Cho hình bình hành $ABCD$. Hãy tìm điểm $M$ để $\overline{BM} = \overline{AB} + \overline{AD}$. Tìm mối quan hệ giữa hai vecto $\overline{CD}$ và $\overline{CM}$.
4.8. Cho tam giác đều $ABC$ có cạnh bằng a. Tính độ dài của các vecto $\overline{AB} - \overline{AC}, \overline{AB} + \overline{AC}$.
4.9. Hình 4.19 biểu diễn hai lực $\vec{F}_1, \vec{F}_2$ cùng tác động lên một vật, cho $|\vec{F}_1| = 3$ N, $|\vec{F}_2| = 2$ N. Tính độ lớn của hợp lực $\vec{F}_1 + \vec{F}_2$.
> *Hình 4.19*

4.10. Hai con tàu xuất phát cùng lúc từ bờ bên này để sang bờ bên kia của dòng sông với vận tốc riêng không đổi và có độ lớn bằng nhau. Hai tàu luôn được giữ lái sao cho chúng tạo với bờ cùng một góc nhọn nhưng một tàu hướng xuống hạ lưu, một tàu hướng lên thưởng nguồn (hình bên). Vận tốc dòng nước là đáng kể, các yếu tố bên ngoài khác không ảnh hưởng tới vận tốc của các tàu. Hỏi tàu nào sang bờ bên kia trước?
---
*54*

Bài 9
TÍCH CỦA MỘT VECTƠ VỚI MỘT SỐ
## THUẬT NGỮ

- Tích của vecto với một số
- Phân tích một vecto theo hai vecto không cùng phương
## KIỂN THỨC, KĨ NĂNG

- Thực hiện phép nhân vecto với một số.
- Mô tả các mối quan hệ cùng phương, cùng hướng bằng vecto.
Với mỗi cập vật đặt trên hai đâu của mộteanh tay đòn $AB$, luôn có duy nhất một điểm $M$ thuộc $AB$ để nếu đặt trụ đỡ tại $M$ thìeanh tay đòn ở trạng thái cân bằng (H.4.20). Điều trên còn đúng trong những trường hợp tổng quát hơn, chẳng hạn, canh tay đòn được thay bởi một tấm ván hình đa giác $n$ định $A_1, A_2, \dots, A_n$, tại mỗi định $A_i$ có đặt một vật nặng $m_i$ (kg). Ở đây, ta coi canh tay đòn, tấm ván là không có trọng lượng. Trong Vật lí, điểm $M$ như trên được gọi là điểm khối tâm của hệ chất điểm $A_1, A_2, \dots, A_n$ ứng với các khối lượng $m_1, m_2, \dots, m_n$ (kg).
Qua bài học này, ta sẽ thấy Hình học cho phép xác định vị trí khối tâm của một hệ chất điểm.
> *Hình 4.20*

## 1. TÍCH CỦA MỘT VECTƠ VỚI MỘT SỐ

H01. Cho vecto $\overrightarrow{AB} = \vec{a}$. Hãy xác định điểm $C$ sao cho $\overrightarrow{BC} = \vec{a}$.
- a) Tìm mối quan hệ giữa $\overrightarrow{AB}$ và $\vec{a} + \vec{a}$.
- b) Vecto $\vec{a} + \vec{a}$ có mối quan hệ như thế nào về hướng và độ dài đối với vecto $\vec{a}$?
Tích của một vecto $\vec{a} \neq \vec{0}$ với một số thực $k > 0$ là một vecto, kí hiệu là $k\vec{a}$, cùng hướng với vecto $\vec{a}$ và có độ dài bằng $k|\vec{a}|$.
> *Hình 4.21*

1 $\vec{a}$ và $\vec{a}$ có bằng nhau hay không?
---
*55*

- »**HĐ2.** Trên một trục số, gọi $O, A, M, N$ tương ứng biểu thị các số $0; 1; \sqrt{2}; -\sqrt{2}$. Hãy nêu mối quan hệ về hướng và độ dài của mỗi vecto $\overrightarrow{OM}, \overrightarrow{ON}$ với vecto $\vec{a} = \overrightarrow{OA}$. Viết đằng thức thể hiện mối quan hệ giữa hai vecto $\overrightarrow{OM}$ và $\overrightarrow{OA}$.
> *Hình 4.22*

Tích của một vecto $\vec{a} \neq \vec{0}$ với một số thực $k < 0$ là một vecto, kí hiệu là $k\vec{a}$, ngược hướng với vecto $\vec{a}$ và có độ dài bằng $(-k)|\vec{a}|$.
**Chú ý.** Ta quy ước $k\vec{a} = \vec{0}$ nếu $\vec{a} = \vec{0}$ hoặc $k = 0$.
Trong Hình 4.24, hai trung tuyến $AM$ và $BN$ của tam giác $ABC$ cắt nhau tại $G$.
$$
\text{Ta có } \overrightarrow{GA} = -2\overrightarrow{GM}, \overrightarrow{MN} = -\frac{1}{2}\overrightarrow{AB}.
$$

**Nhận xét.** Vecto $k\vec{a}$ có độ dài bằng $|k||\vec{a}|$ và cùng hướng với $\vec{a}$ nếu $k \ge 0$, ngược hướng với $\vec{a}$ nếu $\vec{a} \neq \vec{0}$ và $k < 0$.
$-\vec{a}$ và $(-1)\vec{a}$ có mối quan hệ gì?
- »**Ví dụ 1.** Chứng minh rằng hai vecto $\vec{a}$ và $\vec{b}$ ($\vec{b} \neq \vec{0}$) cùng phương khi và chỉ khi tồn tại số $k$ để $\vec{a} = k\vec{b}$.
**Giải**
Thật vậy, nếu $\vec{a} = k\vec{b}$ thì $\vec{a}$ và $\vec{b}$ cùng phương. Ngược lại, giả sử $\vec{a}$ và $\vec{b}$ cùng phương.
Ta lấy $k = \frac{|\vec{a}|}{|\vec{b}|}$ nếu $\vec{a}$ và $\vec{b}$ cùng hướng và lấy $k = -\frac{|\vec{a}|}{|\vec{b}|}$ nếu $\vec{a}$ và $\vec{b}$ ngược hướng.
Khi đó $\vec{a} = k\vec{b}$.
- »**Lpolation tập 1.** Cho đường thẳng $d$ đi qua hai điểm phân biệt $A$ và $B$ (H.4.25). Những thẳng định nào sau đây là đúng?
- a)úp $M$ thuộc đường thẳng $d$ khi và chỉ khi tồn tại số $t$ để $\overrightarrow{AM} = t\overrightarrow{AB}$.
- b) Với điểm $M$ bất kì, ta luôn có $\overrightarrow{AM} = \frac{AM}{AB}\overrightarrow{AB}$.
- c)úp $M$ thuộc tia đối của tia $AB$ khi và chỉ khi tồn tại số $t \le 0$ để $\overrightarrow{AM} = t\overrightarrow{AB}$.
Mối quan hệ giữa $\overrightarrow{ON}$ và $\overrightarrow{OA}$ được thể hiện bởi đằng thức nào?
> *Hình 4.23*

> *Hình 4.24*

Phép lấy tích của vecto với một số gọi là phép nhân vecto với một số (hay phép nhân một số với vecto).
> *Hình 4.25*

---
*56*

## 2. CÁC TÍNH CHẤT CỦA PHÉP NHÂN VECTƠ VỚI MỘT SỐ

H03. Với $\vec{u} \neq \vec{0}$ và hai số thực $k, t$, những khẳng định nào sau đây là đúng?
- a) Hai vecto $k(\vec{u})$ và $(kt)\vec{u}$ có cùng độ dài bằng $|kt| |\vec{u}|$.
- b) Nếu $kt \ge 0$ thì cả hai vecto $k(\vec{u})$, $(kt)\vec{u}$ cùng hướng với $\vec{u}$.
- c) Nếu $kt < 0$ thì cả hai vecto $k(\vec{u})$, $(kt)\vec{u}$ ngược hướng với $\vec{u}$.
- d) Hai vecto $k(\vec{u})$ và $(kt)\vec{u}$ bằng nhau.
H04. Hãy chỉ ra trên Hình 4.26 hai vecto $3(\vec{u} + \vec{v})$ và $3\vec{u} + 3\vec{v}$.
Từ đó, nêu mối quan hệ giữa $3(\vec{u} + \vec{v})$ và $3\vec{u} + 3\vec{v}$.
> *Hình 4.26*

Với hai vecto $\vec{a}, \vec{b}$ và hai số thực $k, t$, ta luôn có:
$$
\bullet k(\vec{a}) = (kt)\vec{a};
$$

$$
\bullet (k + t)\vec{a} = k\vec{a} + t\vec{a};
$$

$$
\bullet k(\vec{a} + \vec{b}) = k\vec{a} + k\vec{b}; \quad k(\vec{a} - \vec{b}) = k\vec{a} - k\vec{b};
$$

$$
\bullet 1\vec{a} = \vec{a}; \quad (-1)\vec{a} = -\vec{a}.
$$

Ví dụ 2. Cho đoạn thẳng $AB$ có trung điểm $I$. Chứng minh rằng với điểm $O$ tuỳ ý, ta có
$$
\overrightarrow{OA} + \overrightarrow{OB} = 2\overrightarrow{OI}.
$$

Giải
Vì $I$ là trung điểm của $AB$ nên $\overrightarrow{IA} + \overrightarrow{IB} = \vec{0}$ (Ví dụ 3a, Bai 8).
$$
\text{Do đó } \overrightarrow{OA} + \overrightarrow{OB} = (\overrightarrow{OI} + \overrightarrow{IA}) + (\overrightarrow{OI} + \overrightarrow{IB}) = 2\overrightarrow{OI} + (\overrightarrow{IA} + \overrightarrow{IB}) = 2\overrightarrow{OI}.
$$

Lpolation 2. Cho tam giác $ABC$ có trọng tâm $G$. Chứng minh rằng với điểm $O$ tuỳ ý, ta có
$$
\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} = 3\overrightarrow{OG}.
$$

Nhận xét
- •úp $I$ là trung điểm của đoạn thẳng $AB$ khi và chỉ khi $\overrightarrow{IA} + \overrightarrow{IB} = \vec{0}$.
- •úp $G$ là trọng tâm của tam giác $ABC$ khi và chỉ khi $\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0}$.
Lpolation 3. Trong Hình 4.27, hãy biểu thị mỗi
vector $\vec{u}, \vec{v}$ theo hai vecto $\vec{a}, \vec{b}$, tức là tìm các số $x, y, z, t$ để $\vec{u} = x\vec{a} + y\vec{b}, \vec{v} = t\vec{a} + z\vec{b}$.
> *Hình 4.27*

Chú ý. Cho hai vecto không cùng phương $\vec{a}, \vec{b}$ (H.4.28). Khi đó, mọi vecto $\vec{u}$ đều biểu thị (phân tích) được một cách duy nhất theo hai vecto $\vec{a}, \vec{b}$, nghĩa là có duy nhất catch số $(x; y)$ sao cho $\vec{u} = x\vec{a} + y\vec{b}$.
> *Hình 4.28*

---
*57*

Ví dụ 3. Cho tam giác $ABC$. Hãy xác định điểm $M$ để $\overline{MA} + 3\overline{MB} + 2\overline{MC} = \vec{0}$.
Giải (H.4.29)
> *Hình 4.29*

Để xác định vị trí của $M$, trước hết ta biểu thị $\overline{AM}$ (với gốc $A$ đã biết) theo hai vecto đã biết $\overline{AB}$, $\overline{AC}$.
Đẳng thức vecto đã cho tương đương với: $\overline{MA} + 3(\overline{MA} + \overline{AB}) + 2(\overline{MA} + \overline{AC}) = \vec{0}$ $\Leftrightarrow 6\overline{MA} + 3\overline{AB} + 2\overline{AC} = \vec{0} \Leftrightarrow \overline{AM} = \frac{1}{2}\overline{AB} + \frac{1}{3}\overline{AC}$.
Lấy điểm $E$ là trung điểm của $AB$ và điểm $F$ thuộc cạnh $AC$ sao cho $AF = \frac{1}{3}AC$.
Khi đó $\overline{AE} = \frac{1}{2}\overline{AB}$ và $\overline{AF} = \frac{1}{3}\overline{AC}$. Vì vậy $\overline{AM} = \overline{AE} + \overline{AF}$.
Suy ra $M$ là định thứ tư của hình bình hành $EAFM$.
Ta trở lại vấn đề đã được nêu trong phần đâu bài học.chiểm khối tâm $M$ của hệ các chất điểm $A_1, A_2, \dots, A_n$ với các khối lượng tương ứng $m_1, m_2, \dots, m_n$ được xác định bởi đẳng thức vecto
$$
m_1\overline{MA}_1 + m_2\overline{MA}_2 + \dots + m_n\overline{MA}_n = \vec{0}.
$$

Vì vậy, việc xác định điểm khối tâm được quy về việc xác định điểm thoả mãn đẳng thức vecto tương ứng.
## BÀI TẬP

- 4.11. Cho hình bình hành $ABCD$. Gọi $M$ là trung điểm của cạnh $BC$. Hãy biểu thị $\overline{AM}$ theo hai vecto $\overline{AB}$ và $\overline{AD}$.
- 4.12. Cho tử giác $ABCD$. Gọi $M, N$ tương ứng là trung điểm của các cạnh $AB, CD$. Chứng minh rằng $\overline{BC} + \overline{AD} = 2\overline{MN} = \overline{AC} + \overline{BD}$.
- 4.13. Cho hai điểm phân biệt $A$ và $B$.
- a) Hãy xác định điểm $K$ sao cho $\overline{KA} + 2\overline{KB} = \vec{0}$.
- b) Chứng minh rằng với mọi điểm $O$, ta có $\overline{OK} = \frac{1}{3}\overline{OA} + \frac{2}{3}\overline{OB}$.
- 4.14. Cho tam giác $ABC$.
- a) Hãy xác định điểm $M$ để $\overline{MA} + \overline{MB} + 2\overline{MC} = \vec{0}$.
- b) Chứng minh rằng với mọi điểm $O$, ta có $\overline{OA} + \overline{OB} + 2\overline{OC} = 4\overline{OM}$.
---
*58*

