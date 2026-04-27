# Bai 26 Khoảng cách

================================================================================

$$
\text{Ta có } AA' = \sqrt{A'M^2 + MA^2} = \sqrt{H'H^2 + (HA - H'A')^2} = \sqrt{h^2 + \left(\frac{a}{\sqrt{3}} - \frac{a'}{\sqrt{3}}\right)^2} = \sqrt{h^2 + \frac{(a-a')^2}{3}}
$$

Vậy các cạnh bên của chóp cụt có độ dài bằng $\sqrt{h^2 + \frac{(a-a')^2}{3}}$.
## BÀI TẬP

- 7.16. Cho hình chóp $S.ABC$ có $SA \perp (ABC)$. Gọi $H$ là hình chiếu của $A$ trên $BC$.
- a) Chứng minh rằng $(SAB) \perp (ABC)$ và $(SAH) \perp (SBC)$.
- b) Giả sử tam giác $ABC$ vuông tại $A$, $\widehat{ABC} = 30^\circ$, $AC = a$, $SA = \frac{a\sqrt{3}}{2}$. Tính số đo của góc nhị diện $[S, BC, A]$.
- 7.17. Cho hình lập phương $ABCD.A'B'C'D'$ có cạnh bằng $a$.
- a) Tính độ dài đường chéo của hình lập phương.
- b) Chứng minh rằng $(ACC'A') \perp (BDD'B')$.
- c) Gọi $O$ là tâm của hình vuông $ABCD$. Chứng minh rằng $\widehat{COC'}$ là một góc phẳng của góc nhị diện $[C, BD, C']$. Tính (gần đúng) số đo của các góc nhị diện $[C, BD, C']$, $[A, BD, C']$.
- 7.18. Cho hình hộp chữ nhật $ABCD.A'B'C'D'$.
- a) Chứng minh rằng $(BDD'B') \perp (ABCD)$.
- b) Xác định hình chiếu của $AC'$ trên mặt phẳng $(ABCD)$.
- c) Cho $AB = a, BC = b, CC' = c$. Tính $AC'$.
- 7.19. Cho hình chóp đều $S.ABC$, đáy có cạnh bằng $a$, cạnh bên bằng $b$.
- a) Tính sin của góc tạo bởi cạnh bên và mặt đáy.
- b) Tính tang của góc giữa mặt phẳng chứa mặt đáy và mặt phẳng chứa mặt bên.
- 7.20. Hai mái nhà trong Hình 7.72 là hai hình chữ nhật. Giả sử $AB = 4,8 \text{ m}$; $OA = 2,8 \text{ m}$; $OB = 4 \text{ m}$.
- a) Tính (gần đúng) số đo của góc nhị diện tạo bởi hai half mặt phẳng tương ứng chứa hai mái nhà.
- b) Chứng minh rằng mặt phẳng $(OAB)$ vuông góc với mặt đất phẳng. Lưu ý: Đường giao giữa hai mái (đường nóc) song song với mặt đất.
- c)chiểm $A$ ở độ cao (so với mặt đất) hơn điểm $B$ là $0,5 \text{ m}$. Tính (gần đúng) góc giữa mái nhà (chứa $OB$) so với mặt đất.
> *Hình 7.72*

- 7.21. độ dốc của mái nhà, mặt sân, con đường thẳng là tang của góc tạo bởi mái nhà mặt sân, con đường thẳng đó với mặt phẳng nằm ngang. độ dốc của đường thẳng dành cho người khuyết tật được quy định là không quá $\frac{1}{12}$. Hỏi theo đó, góc tạo bởi đường dành cho người khuyết tật và mặt phẳng nằm ngang không vượt quá bao nhiêu độ? (Làm tròn kết quả đến chữ số thập phân thứ hai).
---
*53*

Bài 26
KHOẢNG CÁCH
## THUẬT NGỮ

- Khoảng cách
- Chiều cao của hình chóp, hình lăng trụ
- Đường vuông góc chung
## KIỂN THỨC, KĨ NĂNG

- Xác định khoảng cách giữa các đối tượng điểm, đường thẳng, mặt phẳng trong không gian.
- Xác định đường vuông góc chung của hai đường thẳng chéo nhau trong các trường hợp đơn giản.
- Vận dụng kiến thức về khoảng cách vào một số tình huống thực tế.
Khoảng cách là khái niệm được dùng trong nhiều lĩnh vực của đời sống. Trong bài học này ta tìm hiểu về khoảng cách giữa điểm, đường thẳng, mặt phẳng.
> *Hình 7.73. Các đâu phun nước chữaparzay sprinkler cần được lắp đặt theo tiêu chuẩn kĩ thuật, trong đó có tiêu chuẩn về khoảng cách tới từng loại trân, tường, nhà.*

## 1. KHOẢNG CÁCH TỪ MỘT ĐIỂM ĐẾN MỘT ĐƯỜNG TH, ĐẾN MỘT MẠT PH

## H01

- a) Cho điểm $M$ và đường thẳng $a$. Gọi $H$ là hình chiếu của $M$ trên $a$. Với mỗi điểm $K$ thuộc $a$, giải thích vì sao $MK \geq MH$ (H.7.74).
- b) Cho điểm $M$ và mặt phẳng ($P$). Gọi $H$ là hình chiếu của $M$ trên ($P$). Với mỗi điểm $K$ thuộc ($P$), giải thích vì sao $MK \geq MH$ (H.7.75).
> *Hình 7.74*

> *Hình 7.75*

- Khoảng cách từ một điểm $M$ đến một đường thẳng $a$, kí hiệu $d(M, a)$, là khoảng cách giữa $M$ và hình chiếu $H$ của $M$ trên $a$.
- Khoảng cách từ một điểm $M$ đến một mặt phẳng ($P$), kí hiệu $d(M, (P))$, là khoảng cách giữa $M$ và hình chiếu $H$ của $M$ trên ($P$).
Chú ý. $d(M, a) = 0$ khi và chỉ khi $M \in a$; $d(M, (P)) = 0$ khi và chỉ khi $M \in (P)$.
---
*54*

**Nhận xét.** Khoảng cách từ $M$ đến đường thẳng $a$ (mặt phẳng ($P$)) là khoảng cách nhỏ nhất giữa $M$ và một điểm thuộc $a$ (thuộc ($P$)).
**Chú ý.** Khoảng cách từ đến mặt phẳng chứa mặt đáy của một hình chóp được gọi là **chiều cao của hình chóp** đó.
- >> **Ví dụ 1.** Cho hình chóp đều $S.ABC$. Biết độ dài cạnh đáy, cạnh bên tương ứng bằng $a, b$ ($a < b\sqrt{3}$). Tính chiều cao của hình chóp.
**Giải.** (H.7.76)
Hình chiếu của $S$ trên mặt phẳng ($ABC$) là tâm $O$ của tam giác đều $ABC$. Trong tam giác đều $ABC$,
ta có $OA = \frac{a}{\sqrt{3}}$. Trong tam giác vuông $SOA$, ta có
$$
SO = \sqrt{SA^2 - OA^2} = \sqrt{b^2 - \frac{a^2}{3}}
$$

Vậy chiều cao của hình chóp là $SO = \sqrt{b^2 - \frac{a^2}{3}}$.
> *Hình 7.76*

- >> **Lpolation tập 1.** Cho hình lăng trụ đứng $ABC.A'B'C'$ có $ABC$ là tam giác vuông cân tại $A$, $AB = a, AA' = h$ (H.7.77).
- a) Tính khoảng cách từ $A$ đến mặt phẳng ($BCC'B'$).
- b) Tam giác $ABC'$ là tam giác gì? Tính khoảng cách từ $A$ đến $BC'$.
> *Hình 7.77*

## 2. KHOẢNG CÁCH GIỮA CÁC ĐƯỜNG THỂNG VÀ MẠT PHẢNG SONG SONG, GIỮA HAI MẠT PHẢNG SONG SONG

- >> **HĐ2.** Cho đường thẳng $a$ song song với mặt phẳng ($P$). Lấy hai điểm $M, N$ bất kí thuộc $a$ và gọi $A, B$ tương ứng là các hình chiếu của chúng trên ($P$) (H.7.78).
Giải thích vì sao $ABNM$ là một hình chữ nhật và $M, N$ có cùng khoảng cách đến ($P$).
> *Hình 7.78*

Khoảng cách giữa đường thẳng $a$ và mặt phẳng ($P$) song song với $a$, kí hiệu $d(a, (P))$, là khoảng cách từ một điểm bất kí trên $a$ đến ($P$).
---
*55*

- » **H03.** a) Cho hai đường thẳng $m$ và $n$ song song với nhau. Khi một điểm $M$ thay đổi trên $m$ thì khoảng cách từ nó đến đường thẳng $n$ có thay đổi hay không?
- b) Cho hai mặt phẳng song song ($P$) và ($Q$) và một điểm $M$ thay đổi trên ($P$) (H.7.79). Hỏi khoảng cách từ $M$ đến ($Q$) thay đổi thế nào khi $M$ thay đổi.
- Khoảng cách giữa hai mặt phẳng song song ($P$) và ($Q$), kí hiệu $d((P), (Q))$, là khoảng cách từ một điểm bất kì thuộc mặt phẳng này đến mặt phẳng kia.
- Khoảng cách giữa hai đường thẳng song song $m$ và $n$, kí hiệu $d(m, n)$, là khoảng cách từ một điểm thuộc đường thẳng này đến đường thẳng kia.
> *Hình 7.79*

Nếu đường thẳng $a$ thuộc mặt phẳng ($P$) và mặt phẳng ($Q$) song song với ($P$) thì giữa $d(a, (Q))$ và $d((P), (Q))$ có mối quan hệ gì?
**Chú ý.** Khoảng cách giữa hai đáy của một hình lăng trụ được gọi là **chiều cao của hình lăng trụ đó**.
- » **Ví dụ 2.** Cho một hình hợp đứng $ABCD.A'B'C'D'$, đáy là các hình thoi có cạnh bằng $a$, $\widehat{BAD} = 120^\circ$, $AA' = h$. Tính các khoảng cách giữa $A'C'$ và ($ABCD$), $AA'$ và ($BDD'B'$).
**Giải.** (H.7.80)
Đường thẳng $A'C'$ thuộc mặt phẳng ($A'B'C'D'$) nên nó song song với mặt phẳng ($ABCD$). Do $ABCD.A'B'C'D'$ là hình hợp đứng nên $A'A \perp (ABCD)$.
$$
\text{Vậy } d(A'C', (ABCD)) = d(A', (ABCD)) = A'A = h.
$$

Do $AA'$ song song với $BB'$ nên $AA'$ song song với ($BDD'B'$). Gọi $O$ là tâm của hình thoi $ABCD$. Do $AO \perp BD$ và $AO \perp BB'$ nên $AO \perp (BDD'B')$. vậy khoảng cách giữa $AA'$ và ($BDD'B'$) bằng độ dài đoạn thẳng $AO$.
$$
\text{Tam giác } BAD \text{ cân tại } A \text{ và có } \widehat{BAD} = 120^\circ \text{ nên } \widehat{ABO} = 30^\circ.
$$

$$
\text{Do đó, trong tam giác vuông } AOB, \text{ ta có } AO = \frac{1}{2}AB = \frac{a}{2}.
$$

$$
\text{Vậy khoảng cách giữa } AA' \text{ và } (BDD'B') \text{ bằng } \frac{a}{2}.
$$

> *Hình 7.80*

- » **Lpolation tập 2.** Cho hình chóp $S.ABC$ có $SA \perp (ABC)$, $SA = h$. Gọi $M, N, P$ tương ứng là trung điểm của $SA, SB, SC$.
- a) Tính $d((MNP), (ABC))$ và $d(NP, (ABC))$.
- b) Giả sử tam giác $ABC$ vuông tại $B$ và $AB = a$. Tính $d(A, (SBC))$.
> *Hình 7.81*

---
*56*

- Vận dụng. Ở một con dốc lên cầu, người ta đặt một khung khống chế chiều cao, hai cột của khung có phương thẳng đứng và có chiều dài bằng 2,28 m. Đường thẳng nối hai chân cột vuông góc với hai đường mép dốc. Thanh ngang được đặt trên đinh hai cột. Biết dốc nghiêng 15° so phương nằm ngang. Tính khoảng cách giữa thanh ngang của khung và mặt đường (theo đơn vị mét và làm tròn kết quả đến chữ số thập phân thứ hai). Hỏi cầu này có cho phép xe cao 2,21 m đi qua hay không?
> *Hình 7.82. At đâu một số cầu vuột ta có thể bắt gặp khung khống chế chiều cao.*

## 3. KHOẢNG CÁCH GIỮA HAI ĐƯỜNG THẢNG CHÉO NHAU

- H04. Cho hai đường thẳng chéo nhau $a$ và $b$. Gọi $(Q)$ là mặt phẳng chứa đường thẳng $b$ và song song với $a$. Hình chiếu $a'$ của $a$ trên $(Q)$ cắt $b$ tại $N$. Gọi $M$ là hình chiếu của $N$ trên $a$ (H.7.83).
- a) ặt phẳng chứa $a$ và $a'$ có vuông góc với $(Q)$ hay không?
- b) Đường thẳng $MN$ có vuông góc với cả hai đường thẳng $a$ và $b$ hay không?
- c) Nêu mối quan hệ của khoảng cách giữa $a$, $(Q)$ và độ dài đoạn thẳng $MN$.
> *Hình 7.83*

Đường thẳng $\Delta$ cắt hai đường thẳng chéo nhau $a$, $b$ và vuông góc với cả hai đường thẳng đó được gọi là đường vuông góc chung của $a$ và $b$.
Nếu đường vuông góc chung $\Delta$ cắt $a$, $b$ tương ứng tại $M$, $N$ thì độ dài đoạn thẳng $MN$ được gọi là khoảng cách giữa hai đường thẳng chéo nhau $a$, $b$.
> *Hình 7.84*

---
*57*

## NHẬN XÉT

- * Khoảng cách giữa hai đường thẳng chéo nhau bằng khoảng cách giữa một trong hai đường thẳng đó đến mặt phẳng song song với nó và chứa đường thẳng còn lại (H.7.85).
- * Khoảng cách giữa hai đường thẳng chéo nhau bằng khoảng cách giữa hai mặt phẳng song song, tương ứng chứa hai đường thẳng đó (H.7.86).
> *Hình 7.85*

> *Hình 7.86*

Ví dụ 3. Chohình chóp $S.ABC$ có $SA \perp (ABC)$, $AB = a$, $\widehat{BC} = 60^\circ$. Xác định đường vuông góc chung và tính khoảng cách giữa hai đường thẳng $SA$ và $BC$.
Giải. (H.7.87)
Gọi $H$ là hình chiếu của $A$ trên $BC$. Tam giác $ABH$ vuông tại $H$ và có $AB = a$, $\widehat{ABH} = 60^\circ$ nên $BH = \frac{a}{2}$.
Do $SA$ vuông góc với mặt phẳng $(ABC)$ nên $AH$ là đường vuông góc chung của $SA$ và $BC$ ($H$ thuộc tia $BC$ và $BH = \frac{a}{2}$).
Khoảng cách giữa hai đường thẳng $SA$ và $BC$ là
$$
d(SA, BC) = AH = \frac{a\sqrt{3}}{2}.
$$

> *Hình 7.87*

Khám phá. Cho đường thẳng $a$ vuông góc với mặt phẳng ($P$) và cắt ($P$) tại $O$. Cho đường thẳng $b$ thuộc mặt phẳng ($P$). Hãy tìm mối quan hệ giữa khoảng cách giữa $a$, $b$ và khoảng cách từ $O$ đến $b$ (H.7.88).
> *Hình 7.88*

Lpolation tập 3. Cho hình chóp $S.ABCD$ có đáy là hình vuông cạnh $a$, $SA \perp (ABCD)$, $SA = a\sqrt{2}$.
- a) Tính khoảng cách từ $A$ đến $SC$.
- b) Chứng minh rằng $BD \perp (SAC)$.
- c) Xác định đường vuông góc chung và tính khoảng cách giữa $BD$ và $SC$.
> *Hình 7.89*

Thảo luận. Khoảng cách giữa hai hình được nêu trong bài học (điểm, đường thẳng, mặt phẳng) là khoảng cách nhỏ nhất giữa một điểm thuộc hình này và một điểm thuộc hình kia. Hãy thảo luận để làm rõ nhận xét này.
---
*58*

## BÀI TẬP

- 7.22. Cho hình chóp $S.ABCD$ có đáy là một hình vuông cạnh $a$, mặt bên $SAD$ là một tam giác đều và $(SAD) \perp (ABCD)$.
- a) Tính chiều cao của hình chóp.
- b) Tính khoảng cách giữa $BC$ và $(SAD)$.
- c) Xác định đường vuông góc chung và tính khoảng cách giữa $AB$ và $SD$.
- 7.23. Cho hình chữ nhật $ABCD.A'B'C'D'$ có $AA' = a$, $AB = b$, $BC = c$.
- a) Tính khoảng cách giữa $CC'$ và $(BB'D'D)$.
- b) Xác định đường vuông góc chung và tính khoảng cách giữa $AC$ và $B'D'$.
- 7.24. Cho tức diện $ABCD$ có các cạnh đều bằng $a$. Gọi $M, N$ tương ứng là trung điểm của các cạnh $AB, CD$. Chứng minh rằng:
- a) $MN$ là đường vuông góc chung của $AB$ và $CD$.
- b) CácMeet cạnh đối diện trong tức diện $ABCD$ đều vuông góc với nhau.
- 7.25. Cho hình lập phương $ABCD.A'B'C'D'$ có cạnh $a$.
- a) Chứng minh rằng hai mặt phẳng $(D'AC)$ và $(BC'A')$ song song với nhau và $DB'$ vuông góc với hai mặt phẳng đó.
- b) Xác định các giao điểm $E, F$ của $DB'$ với $(D'AC), (BC'A')$. Tính $d((D'AC), (BC'A'))$.
- 7.26. Giá đỡ ba chân ở Hình 7.90 đang được mở sao cho ba gốc chân cách đều nhau một khoảng cách bằng 110 cm. Tính chiều cao của giá đỡ, biết các chân của giá đỡ dài 129 cm.
- 7.27. Một bể nước có đáy thuộc mặt phẳng nằm ngang. Trong trường hợp này, độ sâu của bể là khoảng cách giữa mặt nước và đáy bể. thích vì sao để đo độ sâu của bể, ta có thể thỏa quả dội chạm đáy bể và đo chiều dài của đoạn dây dội nằm trong bể nước.
> *Hình 7.90*

## Em có biết?

Vì sao vùng phía bắc chí tuyến Bắc và vùng phía nam chí tuyến Nam tia sáng mặt trời không bao giờ vuông góc với mặt đất (tức là, không xảy ra hiện tượng đứng bóng thực sự tại đó)? (Theo nationalgeographic.com)
Tia sáng mặt trời chỉ vuông góc với mặt đất (tức là có hướng đi qua tâm Trái Đất) tại vị trí $P_0$ trên mặt đất thuộc đoạn thẳng nối tâm $O$ của Trái Đất và tâm $I$ của Miặt Trời (H.7.91b).
Đường thẳng $OI$ thuộc mặt phẳng chứa quỹ đạo của Trái Đất và trục quay $SN$ (Bắc – Nam) của Trái Đất luôn tạo với mặt phẳng đó một góc khoảng $66,5^\circ$. Từ đó ta có thể rút ra $\widehat{NOI} \ge 66,5^\circ$.
Mối vị trí $P$ thuộc vùng phía bắc chí tuyến Bắc đều có vĩ độ bắc $\varphi > 23,5^\circ$, tức là $\widehat{NOP} = 90^\circ - \varphi < 66,5^\circ$. Để ý rằng $ON$ vuông góc với mặt phẳng xích đạo, nên $OP$ tạo với mặt phẳng xích đạo và đường thẳng $ON$ hai góc phụ nhau.
---
*59*

