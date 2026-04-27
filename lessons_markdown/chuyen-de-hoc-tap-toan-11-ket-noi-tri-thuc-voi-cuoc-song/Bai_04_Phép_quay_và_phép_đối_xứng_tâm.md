# Bai 04 Phép quay và phép đối xứng tâm

================================================================================

- Ví dụ 3. Cho đường thẳng $\Delta$ và hai điểm $A, B$ không thuộc đường thẳng đó. Tìm điểm $M$ thuộc $\Delta$ để $MA + MB$ nhỏ nhất.
## Giải

Trường hợp 1. $A$ và $B$ thuộc hai half mặt phẳng bờ $\Delta$ (H.1.18a). Khi đó đoạn thẳng $AB$ và đường thẳng $\Delta$ giao nhau tại một điểm.
Ta có $MA + MB \ge AB$, dấu đẳng thức xảy ra khi và chỉ khi $M$ thuộc đoạn thẳng $AB$. mặt khác $M$ thuộc $\Delta$, do đó, $MA + MB$ nhỏ nhất bằng $AB$, khi $M$ là giao điểm của $\Delta$ và đoạn thẳng $AB$.
Trường hợp 2. $A$ và $B$ thuộc cùng half mặt phẳng bờ $\Delta$ (H.1.18b). Gọi $A'$ là điểm đối xứng với $A$ qua $\Delta$. Khi đó $A'$ và $B$ thuộc hai half mặt phẳng bờ $\Delta$ và $MA + MB = MA' + MB$. Mặt khác, theo trường hợp 1, ta có $MA' + MB$ nhỏ nhất bằng $A'B$, khi $M$ là giao điểm của $\Delta$ và đoạn thẳng $A'B$. Do đó, $MA + MB$ nhỏ nhất bằng $A'B$, khi $M$ là giao điểm của $\Delta$ và đoạn thẳng $A'B$.
> *Hình 1.18a*

> *Hình 1.18b*

- Luyên tập 3. Cho đường thẳng $\Delta$ và hai điểm $A, B$, sao cho $\Delta$ không phải là đường trung trực của đoạn thẳng $AB$. điểm $M$ thay đổi trên $\Delta$ ($M$ không thuộc đường thẳng $AB$). Gọi $M'$ là điểm sao cho $A, B, M, M'$ là 4 đỉnh của một hình thang cân nhận $AB$ là một cạnh đáy. Chứng minh rằng $M'$ thay đổi trên một đường thẳng cố định.
- Vận dụng. Bằng quan sát, hãy cho biết, trong hai hình ảnh bên, hình nào có trục đối xứng.
## BÀI TẬP

- 1.6. Cho hai điểm phân biệt $A$ và $B$. Xác định phép đối xứng trục biến điểm $A$ thành điểm $B$.
- 1.7. Cho hai đường tròn không đồng tâm, nhưng có cùng bán kính $(O_1; R)$ và $(O_2; R)$. Xác định phép đối xứng trục biến $(O_1; R)$ thành $(O_2; R)$.
- 1.8. Cho đường thẳng $d$ và hai điểm phân biệt $A, B$ sao cho đường thẳng $AB$ không vuông góc với $d$. Gọi $M, N$ tương ứng là các điểm đối xứng với $A, B$ qua $d$. Hỏi $A, B, M, N$ có là 4 đỉnh của một hình thang cân hay không?
- 1.9. Trong mặt phẳng toạ độ $Oxy$, cho $\Delta: x + 2y - 1 = 0$. Viết phương trình đường thẳng $d$ đối xứng với $\Delta$ qua trục $Ox$.
- 1.10. Dùng com-pa, thước kẻ, bút, hãy vẽ lại các nét thẳng và tròn trong Hình 1.19.
> *Hình 1.19*

---
*15*

Bài 4
PHÉP QUAY VÀ PHÉP ĐỐI XỨNG TÂM
## THUẬT NGỮ

- Phép quay
- Góc quay, tâm quay
- Phép đối xứng tâm
- Mệnh mapping
## KIẾN THỨC, KĨ NĂNG

- NHận biết phép quay, phép đối xứng tâm và các tính chất của chúng.
- Xác định ảnh của điểm, đoạn thẳng, tam giác, đường tròn qua phép quay, phép đối xứng tâm.
- Vận dụng phép quay, phép đối xứng tâm trong đồ hoạ và trong một số vấn đề thực tiễn.
Bàn ăn tròn đông người thường được thiết kế sao cho mặt bàn tròn nơi đặt đồ ăn có thể quay quanh tâm của nó. Nhờ đó, đồ ăn trên bàn có thể đi tới được gần từng người, mà vị trí đặt mặt bàn không bị dịch chuyển. Cơ sở toán học nào cho phép thực hiện điều đó?
> *Mặt bàn tròn nơi đặt đồ ăn (hình tròn nhỏ) có thể quay quanh tâm của nó.*

## 1. PHÉP QUAY

- HĐ1. Ở mặt bàn ăn quay nói trên, trong một lần quay, nếu một đĩa thức ăn trên bàn được quay một phần tư vòng tới vị trí mới, thì mỗi đĩa không đặt ở chính giữa bàn có được quay một phần tư vòng tới vị trí mới hay không?
Cho điểm O và góc lượng giác $\alpha$. Phép biến hình biến điểm O thành điểm O và biến mỗi điểm M khác O thành điểm M' sao cho $OM' = OM$ và các góc lượng giác $(OM, OM') = \alpha$ gọi là phép quay tâm O, góc quay $\alpha$, kí hiệu $Q_{(O, \alpha)}$. Điểm O gọi là tâm quay, $\alpha$ gọi là góc quay của phép quay đó.
> *Hình 1.20a*

Phép quay với góc quay bằng 0 có gì đặc biệt?
### Chú ý

- Chiều dương, chiều âm của đường tròn lượng giác được quy ước tương ứng là ngược chiều, cùng chiều quay của kim đồng hồ (H. 1.20b).
- Hai phép quay có cùng tâm và có hai góc quay sai khác nhau bội của $2\pi$ (hay $360^\circ$) thì trùng nhau.
> *Hình 1.20b*

---
*16*

Ví dụ 1. Trong Hình 1.21, ABCD là hình vuông có tâm O. Hãy chỉ ra ảnh của điểm A qua các
phép quay $Q_{(0, \frac{\pi}{2})}$, $Q_{(0, -\frac{\pi}{2})}$, $Q_{(0, \pi)}$, $Q_{(0, \frac{3\pi}{2})}$.
Giải Vì $OA = OB$ và góc quay $\frac{\pi}{2}$ nên phép quay $Q_{(0, \frac{\pi}{2})}$ biến điểm A thành điểm B.
Vì $OA = OD$ và góc quay $-\frac{\pi}{2}$ nên phép quay $Q_{(0, -\frac{\pi}{2})}$ biến điểm A thành điểm D.
Tương tự, phép quay $Q_{(0, \pi)}$ biến điểm A thành điểm C, phép quay $Q_{(0, \frac{3\pi}{2})}$ biến điểm A thành điểm D.
> *Hình 1.21*

Lernh 1.22. Trong Hình 1.22, tam giác ABC đều.
Hãy chỉ ra ảnh của điểm B qua phép quay $Q_{(A, 60^\circ)}$.
Gọi D là ảnh của C qua phép quay $Q_{(A, 60^\circ)}$.
Hỏi B và D có mối quan hệ gì đối với đường thẳng AC?
> *Hình 1.22*

## 2. TÍNH CHẤT CỦA PHÉP QUAY

HĐ 2. Khi mặt bàn ăn quay, mặc dù các đĩa thức ăn trên bàn đều dịch chuyển tới vị trí mới nhưng khoảng cách giữa hai đĩa thức ăn có bị thay đổi hay không?
Phép quay bảo toàn khoảng cách giữa hai điểm bất kí.
Từ tính chất trên, ta có thể rút ra:
> *Hình 1.23*

Phép đối xứng trục biến:
- ạn thẳng thành đoạn thẳng bằng nó;
- Tam giác thành tam giác bằng nó;
- Đường tròn thành đường tròn có cùng bán kính và có tâm là ảnh của tâm;
- Ba điểm thẳng hàng thành ba điểm thẳng hàng và không làm thay đổi thứ tự ba điểm đó;
- Tia thành tia;
- Góc thành góc bằng nó;
- Đường thẳng thành đường thẳng.
---
*17*

> *Hình 1.24*

- » **Ví dụ 2.** Trong Hình 1.25, $ABC$ là tam giác đều, có tâm $O$. Tìm ảnh của đoạn thẳng $AB$ và ảnh của tam giác $ABC$ qua phép quay $Q_{(O, 120^\circ)}$. **Giải**
Phép quay $Q_{(O, 120^\circ)}$, biến $A$ thành $B$, biến $B$ thành $C$, biến $C$ thành $A$. Do đó, phép quay $Q_{(O, 120^\circ)}$ biến đoạn thẳng $AB$ thành đoạn thẳng $BC$ và biến tam giác $ABC$ thành chính nó.
> *Hình 1.25*

- » **Lpolation tập 2.** Trong Hình 1.26, $ABCDEF$ là lục giác đều có tâm $O$. Tìm ảnh của tam giác $ACE$ qua các phép quay $Q_{(O, \frac{\pi}{3})}$, $Q_{(O, -\frac{2\pi}{3})}$.
> *Hình 1.26*

- » **Vận dụng 1.** Trong tình huống mở đầu, mặt bàn tròn đặt đồ ăn được thiết kế để có thể quay quanh tâm mặt bàn. Coi mặt bàn tròn là hình tròn tâm $O$, bán kính $R$. Hỏi, khi thực hiện phép quay tâm $O$ với góc quay $\alpha$ bất kí thì:
-úp điểm $O$ biến thành điểm nào?
- đường tròn $(O, R)$ biến thành đường tròn nào?
- vị trí của mặt bàn có bị dịch chuyển hay không?
> *Hình 1.27*

## 3. PHÉP ĐỐI XỨNG TÂM

- » **HĐ2.** Trong Hình 1.27, hãy chỉ ra ảnh của các điểm $A, B, C, M, N, P$ qua phép quay tâm $O$, góc quay $\pi$.
Phép biến hình biến điểm $O$ thành điểm $O$ và biến mỗi điểm $M$ khác $O$ thành điểm $M'$ sao cho $O$ là trung điểm của đoạn thẳng $MM'$ được gọi là **phép đối xứng tâm $O$**, kí hiệu $Đ_O$.úp điểm $O$ được gọi là **tâm đối xứng**.
> *Hình 1.28*

---
*18*

## Nhận xét

- * Phép đối xứng tâm $O$ chính là phép quay tâm $O$, góc quay $\pi$, do đó, nó có đầy đủ các tính chất của phép quay.
- * Nếu $M'$ là ảnh của $M$ qua $\mathcal{D}_O$ thì $M$ cũng là ảnh của $M'$ qua $\mathcal{D}_O$. Do đó, nếu hình $\mathcal{H}'$ là ảnh của hình $\mathcal{H}$ qua $\mathcal{D}_O$ thì $\mathcal{H}$ cũng là ảnh của $\mathcal{H}'$ qua $\mathcal{D}_O$, và ta nói $\mathcal{H}$ và $\mathcal{H}'$ đối xứng với nhau qua $O$ (H.1.29a).
- * $\mathcal{D}_O$ biến đường thẳng thành đường thẳng song song hoặc trùng với nó.
- * Hình $\mathcal{H}$ nhận điểm $O$ là tâm đối xứng khi và chỉ khi $\mathcal{D}_O$ biến $\mathcal{H}$ thành chính nó (H.1.29b).
> *Hình 1.29a*

> *Hình 1.29b*

>> **Ví dụ 3.** Trong mặt phẳng toạ độ $Oxy$, cho đường thẳng $\Delta: x + 3y - 2 = 0$. Viết phương trình đường thẳng $\Delta'$ đối xứng với đường thẳng $\Delta$ qua điểm $I(1; 2)$.
###

Lấy hai điểm $A(2; 0)$ và $B(-1; 1)$ thuộc đường thẳng $\Delta$. Gọi $A'$, $B'$ tương ứng là các điểm đối xứng với $A$, $B$ qua $I(1; 2)$. Vì $\Delta'$ đối xứng với $\Delta$ qua $I(1; 2)$ nên $\Delta'$ đi qua $A'$, $B'$.
Do $I$ là trung điểm của đoạn thẳng $AA'$ nên toạ độ $(x_{A'}, y_{A'})$ của $A'$ thoả mãn
$$
\begin{cases} 1 = \frac{2 + x_{A'}}{2} \\ 2 = \frac{0 + y_{A'}}{2} \end{cases} \Rightarrow A'(0; 4).
$$

Do $I$ là trung điểm của đoạn thẳng $BB'$ nên toạ độ $(x_{B'}, y_{B'})$ của $B'$ thoả mãn
$$
\begin{cases} 1 = \frac{-1 + x_{B'}}{2} \\ 2 = \frac{1 + y_{B'}}{2} \end{cases} \Rightarrow B'(3; 3).
$$

Đường thẳng $\Delta'$ đi qua $A'(0; 4)$ và $B'(3; 3)$ nên nhận $\overline{A'B'} = (3; -1)$ là một vecto chỉ phương.
Do đó, $\vec{n} = (1; 3)$ là một vecto pháp tuyến của $\Delta'$. Vậy $\Delta'$ có phương trình
$$
1(x - 0) + 3(y - 4) = 0 \Leftrightarrow x + 3y - 12 = 0.
$$

>> **Lpolation tập 3.** Cho hình bình hành $ABCD$ có hai đường chéo cắt nhau tại $O$. Tìm ảnh của đường thẳng $AB$ qua $\mathcal{D}_O$.
---
*19*

