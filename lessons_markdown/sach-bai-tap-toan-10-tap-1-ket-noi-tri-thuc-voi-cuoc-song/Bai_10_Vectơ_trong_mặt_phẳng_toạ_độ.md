# Bai 10 Vectơ trong mặt phẳng toạ độ

================================================================================

b) Gọi $J$ là trung điểm của $IC$ (H.4.9b).
Khi đó $JA = 3JC$ và do đó $\overrightarrow{JA} = -3\overrightarrow{JC}$.
Từ đó suy ra
$$
\overrightarrow{NA} + 3\overrightarrow{NC} = (\overrightarrow{NJ} + \overrightarrow{JA}) + 3(\overrightarrow{NJ} + \overrightarrow{JC}) = 4\overrightarrow{NJ}.
$$

$$
\text{Do đó } |\overrightarrow{NA} + 3\overrightarrow{NC}| = 4|\overrightarrow{NB}| \Leftrightarrow 4|\overrightarrow{NJ}| = 4|\overrightarrow{NB}| \Leftrightarrow |\overrightarrow{NJ}| = |\overrightarrow{NB}|,
$$

tức là $N$ thuộc trung trực của đoạn $JB$.
Vậy tập hợp các điểm $N$ cần tìm là đường trung trực của đoạn $JB$.
> *Hình 4.9b*

## C – Bass tập

- 4.13. Cho tam giác $ABC$. Gọi $D, E$ tương ứng là trung điểm của $BC, CA$. Hãy biểu thị các vecto $\overrightarrow{AB}, \overrightarrow{BC}, \overrightarrow{CA}$ theo hai vecto $\overrightarrow{AD}$ và $\overrightarrow{BE}$.
- 4.14. Cho tam giác $OAB$ vuông cân, với $OA = OB = a$. Hãy xác định độ dài của các vecto sau $\overrightarrow{OA} + \overrightarrow{OB}, \overrightarrow{OA} - \overrightarrow{OB}, \overrightarrow{OA} + 2\overrightarrow{OB}, 2\overrightarrow{OA} - 3\overrightarrow{OB}$.
- 4.15. Cho tam giác $ABC$ có trực tâm $H$, trọng tâm $G$ và tâm đường tròn ngoại tiếp $O$.
- a) Gọi $M$ là trung điểm của $BC$. Chứng minh rằng $\overrightarrow{AH} = 2\overrightarrow{OM}$.
- b) Chứng minh rằng $\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} = \overrightarrow{OH}$.
- c) Chứng minh rằng ba điểm $G, H, O$ cùng thuộc một đường thẳng.
- 4.16. Cho tứ giác $ABCD$. Gọi $M, N$ theo thứ tự là trung điểm các cạnh $AB, CD$ và gọi $I$ là trung điểm của $MN$. Chứng minh rằng với điểm $O$ bất kì đều có
$$
\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} + \overrightarrow{OD} = 4\overrightarrow{OI}.
$$

- 4.17. Cho lục giác $ABCDEF$. Gọi $M, N, P, Q, R, S$ theo thứ tự là trung điểm của các cạnh $AB, BC, CD, DE, EF, FA$. Chứng minh rằng hai tam giác $MPR$ và $NQS$ có cùng trọng tâm.
- 4.18. Cho tam giác $ABC$ đều với trọng tâm $O$. $M$ là một điểm tuỳ ý nằm trong tam giác. Gọi $D, E, F$ theo thứ tự là hình chiếu vuông góc của $M$ trên $BC, CA, AB$.
$$
\text{Chứng minh rằng } \overrightarrow{MD} + \overrightarrow{ME} + \overrightarrow{MF} = \frac{3}{2}\overrightarrow{MO}.
$$

- 4.19. Cho tam giác $ABC$.
- a) Tìm điểm $M$ sao cho $\overrightarrow{MA} + \overrightarrow{MB} + 2\overrightarrow{MC} = \overrightarrow{0}$.
- b) Xác định điểm $N$ thoả mãn $4\overrightarrow{NA} - 2\overrightarrow{NB} + \overrightarrow{NC} = \overrightarrow{0}$.
---
*54*

4.20. Cho tam giác ABC.
a) Tìm điểm K thoả mãn $\overrightarrow{KA} + 2\overrightarrow{KB} + 3\overrightarrow{KC} = \vec{0}$.

b) Tìm tập hợp các điểm M thoả mãn $|\overrightarrow{MA} + 2\overrightarrow{MB} + 3\overrightarrow{MC}| = |\overrightarrow{MB} - \overrightarrow{MC}|$.

4.21. Một vật đồng chất được thỏa vào một cốc chất lỏng. Ở trạng thái cân bằng, vật chìm một nữa thể tích trong chất lỏng. Tìm mối liên hệ giữa trọng lực $\overrightarrow{P}$ của vật và lực đẩy Archimedes $\overrightarrow{F}$ mà chất lỏng tác động lên vật. Tính tỉ số giữa trọng lượng riêng của vật và của chất lỏng.
## BÀI 10

## VECTƠ TRONG MẠT PHẢNG TOẠ ĐỘ

## A – Kiến thức cần nhớ

1. Trục toạ độ, toạ độ đối với trục
Trục toạ độ (còn gọi là trục hay trục số) là một đường thẳng, mà trên đó đã xác định một điểm O và một vecto $\vec{e}$ có độ dài bằng 1. Điều O gọi là gốc toạ độ, vecto $\vec{e}$ gọi là vecto đơn vị của trục.
Điểm M trên trục biểu diễn số $x_0$ nếu $\overrightarrow{OM} = x_0\vec{e}$ (H.4.10).
> *Hình 4.10*

2. Hệ trục toạ độ, toạ độ đối với hệ trục toạ độ
Hệ trục toạ độ là một hệ gồm hai trục Ox (với vecto đơn vị $\vec{i}$) và trục Oy (với vecto đơn vị $\vec{j}$) vuông góc với nhau tại gốc chung O. Trục Ox được gọi là trục hoành, trục Oy được gọi là trục tung (H.4.11).
Với mỗi vecto $\vec{u}$ trên mặt phẳng Oxy, có duy nhất catch số thực $(x_0; y_0)$ sao cho $\vec{u} = x_0\vec{i} + y_0\vec{j}$.
> *Hình 4.11*

---
*55*

Cặp số $(x_0; y_0)$ ở đây được gọi là toạ độ của vecto $\vec{u}$ đối với hệ trục. Ta viết $\vec{u} = (x_0; y_0)$ hay $\vec{u}(x_0; y_0)$ để chỉ rằng vecto $\vec{u}$ có toạ độ là $(x_0; y_0)$ đối với hệ trục toạ độ. Các số $x_0, y_0$ tương ứng gọi là hoành độ, tung độ của vecto $\vec{u}$.
Nếu điểm $M$ có toạ độ $(x_0; y_0)$ thì vecto $\overrightarrow{OM}$ có toạ độ $(x_0; y_0)$ và $|\overrightarrow{OM}| = \sqrt{x_0^2 + y_0^2}$. Với hai điểm $M(x; y)$ và $N(x'; y')$ thì $\overrightarrow{MN} = (x' - x; y' - y)$ và khoảng cách giữa hai điểm $M, N$ bằng $MN = |\overrightarrow{MN}| = \sqrt{(x' - x)^2 + (y' - y)^2}$.
### 3. Tính chất

Cho hai vecto $\vec{u} = (x; y)$, $\vec{v} = (x'; y')$ và cho số thực $k$. Khi đó
$$
\vec{u} + \vec{v} = (x + x'; y + y'); \vec{u} - \vec{v} = (x - x'; y - y'); \vec{ku} = (kx; ky);
$$

$$
\vec{u} = \vec{v} \Leftrightarrow \begin{cases} x = x' \\ y = y' \end{cases}; \vec{u} = -\vec{v} \Leftrightarrow \begin{cases} x = -x' \\ y = -y' \end{cases}.
$$

- 4. Dấu hiệu cùng phương của hai vecto: Vecto $\vec{v}(x; y)$ cùng phương với vecto $\vec{u}(x'; y') \neq \vec{0}$ khi và chỉ khi tồn tại số $k$ sao cho $x = kx'$ và $y = ky'$.
- 5. Cho hai điểm $A(a_1; a_2)$, $B(b_1; b_2)$. Khi đó trung điểm $M$ của đoạn thẳng $AB$ có toạ độ $\left(\frac{a_1 + b_1}{2}; \frac{a_2 + b_2}{2}\right)$.
- 6. Cho tam giác $ABC$ với $A(a_1; a_2)$, $B(b_1; b_2)$, $C(c_1; c_2)$. Khi đó trọng tâm $G$ của tam giác $ABC$ có toạ độ $\left(\frac{a_1 + b_1 + c_1}{3}; \frac{a_2 + b_2 + c_2}{3}\right)$.
## B - Ví dụ

Ví dụ 1. Trong mặt phẳng toạ độ Oxy cho hai điểm $A(1; 2)$ và $B(3; -4)$.
- a) Tìm toạ độ trung điểm $M$ của đoạn $AB$.
- b) Tìm toạ độ điểm $N$ sao cho $\overrightarrow{NA} = 2\overrightarrow{NB}$.
Giải
- a) Gọi $M(x; y)$ là trung điểm của $AB$. Khi đó $\begin{cases} x = \frac{1+3}{2} = 2 \\ y = \frac{2+(-4)}{2} = -1 \end{cases}$. Suy ra $M(2; -1)$.
---
*56*

- b) Do $\overrightarrow{NA} = 2\overrightarrow{NB}$ nên $\overrightarrow{OA} - 2\overrightarrow{OB} = (1-2)\overrightarrow{ON} = -\overrightarrow{ON}$, suy ra $\overrightarrow{ON} = 2\overrightarrow{OB} - \overrightarrow{OA}$. Từ đó, do $\overrightarrow{OA} = (1; 2)$, $\overrightarrow{OB} = (3; -4)$ nên $\overrightarrow{ON} = (5; -10)$. $N(5; -10)$.
### NHận xét

Một cách khái quát, với hai điểm $A(a_1; a_2)$, $B(b_1; b_2)$ thì điểm $P$ thoả mãn $\overrightarrow{PA} = k\overrightarrow{PB} (k \neq 1)$ có toạ độ $\left(\frac{a_1 - kb_1}{1-k}, \frac{a_2 - kb_2}{1-k}\right)$.
**Ví dụ 2.** Trong mặt phẳng toạ độ Oxy cho ba điểm $A(2; -1)$, $B(1; 4)$ và $C(-2; 3)$.
- a) Chứng minh rằng $A, B, C$ là ba đỉnh của một tam giác.
- b) Tìm toạ độ trọng tâm $G$ của tam giác $ABC$.
###

- a) Từ giả thiết suy ra $\overrightarrow{AB} = (-1; 5)$, $\overrightarrow{AC} = (-4; 4)$. Do $\frac{-1}{-4} \neq \frac{5}{4}$ nên các vecto $\overrightarrow{AB}$ và $\overrightarrow{AC}$ không cùng phương. Suy ra $A, B, C$ là ba đỉnh của một tam giác.
- b) Gọi $G(x; y)$ là trọng tâm của tam giác $ABC$. Khi đó $\begin{cases} x = \frac{2+1+(-2)}{3} = \frac{1}{3} \\ y = \frac{(-1)+4+3}{3} = 2. \end{cases}$ Suy ra $G\left(\frac{1}{3}; 2\right)$.
**Ví dụ 3.** Trong mặt phẳng toạ độ Oxy cho hai điểm $A, B$ thoả mãn $\overrightarrow{OA} = 2\vec{i} - 3\vec{j}$, $\overrightarrow{OB} = 3\vec{i} + 2\vec{j}$.
- a) Chứng minh rằng $O, A, B$ không thẳng hàng.
- b) Tìm toạ độ của điểm $C$ sao cho tứ giác $ABCO$ là hình bình hành.
- c) Tìm toạ độ của điểm $D$ thuộc trục hoành sao cho $DA = DB$.
###

- a) Từ giả thiết suy ra $\overrightarrow{OA} = (2; -3)$ và $\overrightarrow{OB} = (3; 2)$. Vì $\frac{2}{3} \neq \frac{-3}{2}$ nên hai vecto $\overrightarrow{OA}$ và $\overrightarrow{OB}$ không cùng phương, hay $O, A, B$ không thẳng hàng.
- b) Từ giả thiết suy ra $\overrightarrow{AB} = (1; 5)$. Giả sử tìm được điểm $C$ sao cho tứ giác $ABCO$ là hình bình hành. Khi đó do $\overrightarrow{OC} = \overrightarrow{AB}$ nên $\overrightarrow{OC} = (1; 5)$. Suy ra $C(1; 5)$.
- c) Xét điểm $D(d; 0) \in Ox$. Khi đó $DA = \sqrt{(2-d)^2 + 9}$, $DB = \sqrt{(3-d)^2 + 4}$.
---
*57*

