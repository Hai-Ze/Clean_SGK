# Bai 06 Phép vị tự

================================================================================

gạch bằng nhau, ta có thể nhìn mỗi viên gạch là ảnh của viên gạch khác qua một phép dời hình (vì các viên gạch bằng nhau). Rõ ràng, người thợ sẽ có thể yên tâm tuần tự lát các viên gạch mà không sợ đến một lúc nào đó buộc phải cắt gạch nếu anh ta được cung cấp một “túi” các phép dời hình để sau khi đặt viên gạch thứ nhất, anh ta chỉ việc lần lượt đặt các viên tiếp theo là ảnh của viên đâu tiên qua các phép dời hình thuộc “túi” đó. Năm 1891, Fedorov đã chứng minh được rằng có tất cả 17 loại “túi” cho phép lát kín mặt phẳng mà không cần cắt gạch. Một điều khá thú vị là cả 17 cách lát mà toán học chứng minh được đều đã được con người thực hiện trước đó rải rác ở nhiều nơi trên thế giới (Theo A.B.Sossinsky, GEOMETRIES).
Để có thể thực hiện thành công việc lát mặt phẳng, rõ ràng người thợ đã “hành động địa phương” nhưng “tư duy toàn cực” (Khấu hiệu “Think globally, act locally” được dùng trong nhiều lĩnh vực như môi trường, quy hoạch, giáo dục,...).
Các phép dời hình trong mỗi việc lát còn mang đến cho người ngắm cảm hưng khám phá và tạo nên sự chuyển động cho hình ảnh tổng thể.
Nếu yêu cầu “túi” chỉ gồm phép tịnh tiến và phép quay thì có đúng 5 loại “túi” đảm bảo cho việc lát, ứng với 5 cách lát bên.
> *Hình 1.40*

---
*25*

Bài 6
PHÉP VỊ TỰ
## THUẬT NGỮ

- Phép vị tự
- Mệnh position
- Index of the formula
## KIỂN THỨC, KĨ NĂNG

- Understand the concept of the formula
- Understand the concept of the formula
- Determine the image of the point, the line, the plane, the line segment
> *Hình 1.41. Em bé ôm chú gà (Tranh Đông Hồ)*

Haitt phép vị tự ở Hình 1.41 có hình dạng giống nhau nhưng khác nhau về kích thước, nên không có phép dời hình biếntt phép vị tự. Tuy vậy, ta sẽ biếttt phép vị tự – đối tượng mà ta sẽ học trong bài này.
## 1. PHÉP VỊ TỰ

H01. Trong haitt phép vị tự ở Hình 1.41, các hình chữ nhật ABCD, A'B'C'D' có các cạnh tương ứng song song,tt phép vị tự lớn có kích thước gấp đốitt phép vị tự nhỏ.
- a) Giải thích vì sao các đường thẳng AA', BB', CC', DD' cùng đi qua một điểm O.
- b) Hãy tính các tỉ số $\frac{OA}{OA'}, \frac{OB}{OB'}, \frac{OC}{OC'}, \frac{OD}{OD'}$
- c) Dùng thước thẳng nối hai điểm tương ứng nào đó trên haitt phép vị tự (chẳng hạn, đâu mỏ trên của chú gà ở haitt phép vị tự). Đường thẳng đó có đi qua O hay không?
---
*26*

Cho điểm O và số thực $k \neq 0$. Phép biến hình biến mỗi điểm $M$ thành điểm $M'$ sao cho $\overline{OM'} = k\overline{OM}$ được gọi là phép vị tự tâm O, tỉ số $k$, kí hiệu là $V_{(O,k)}$.úm O gọi là tâm vị tự, $k$ gọi là tỉ số vị tự.
> *Hình 1.42*

Phép vị tự $V_{(O, k)}$ biến điểm O thành điểm nào? Nếu phép vị tự $V_{(O, k)}$ biến điểm $M$ thành điểm $M'$ thì phép vị tự $V_{(O, \frac{1}{k})}$ biến điểm $M'$ thành điểm nào?
Ví dụ 1. Cho tam giác ABC có ba đường trung tuyến AM, BN, CP và trọng tâm G.
- a) Tìm ảnh của các điểm A, N, P qua phép vị tự $V_{(A,2)}$.
- b) Tìm ảnh của các điểm A, B, C qua phép vị tự $V_{(G, -\frac{1}{2})}$.
Giải
> *Hình 1.43*

- a) Phép vị tự $V_{(A, 2)}$ biến điểm A thành điểm A. Do $\overline{AC} = 2\overline{AN}$, $\overline{AB} = 2\overline{AP}$ nên phép vị tự $V_{(A, 2)}$ biến các điểm N, P tương ứng thành các điểm C, B.
Vậy ảnh của các điểm A, N, P qua phép vị tự $V_{(A, 2)}$ tương ứng là A, C, B.
- b) Vì G là trọng tâm của tam giác ABC nên $\overline{GM} = -\frac{1}{2}\overline{GA}$, $\overline{GN} = -\frac{1}{2}\overline{GB}$, $\overline{GP} = -\frac{1}{2}\overline{GC}$. Do đó, ảnh của các điểm A, B, C qua phép vị tự $V_{(G, -\frac{1}{2})}$ tương ứng là M, N, P.
Lazien set 1. Chứng minh rằng, phép vị tự $V_{(O,1)}$ là phép đồng nhất, phép vị tự $V_{(O, -1)}$ là phép đối xứng tâm O.
Vận dụng 1. Quan sát hai bước tranh chú bé ôm gà ở phần mở đâu bài học và chỉ ra phép vị tự biến bước tranh nhỏ thành bước tranh lớn và phép vị tự biến bước tranh lớn thành bước tranh nhỏ.
## 2. TÍNH CHẤT

HĐ2. Cho phép vị tự tâm O, tỉ số $k$ biến điểm $M$ thành điểm $M'$, điểm $N$ thành điểm $N'$.
- a) Biểu diễn các vecto $\overline{OM'}$, $\overline{ON'}$ tương ứng theo các vecto $\overline{OM}$, $\overline{ON}$.
- b) Giải thích vì sao $\overline{M'N'} = k\overline{MN}$.
> *Hình 1.44*

Nếu một phép vị tự tâm O, tỉ số $k$ biến điểm $M$ thành điểm $M'$, điểm $N$ thành điểm $N'$ thì $\overline{M'N'} = k\overline{MN}$ (và do đó, $M'N' = |k|MN$).
---
*27*

Chú ý. Từ tính chất trên, người ta chứng minh được rằng, phép vị tự tâm $O$, tỉ số $k$:
- Biến ba điểm thẳng hàng thành ba điểm thẳng hàng và bảo toàn thứ tự giữa ba điểm đó;
- Biến đoạn thẳng (độ dài $a$) thành đoạn thẳng (độ dài $|k|a$);
- Biến đường tròn (bán kính $R$) thành đường tròn (bán kính $|k|R$) với tâm là ảnh của tâm;
- Biến tam giác thành tam giác đồng dạng với nó (tỉ số đồng dạng là $|k|$);
- Biến đường thẳng thành đường thẳng song song hoặc trùng với đường thẳng đó.
Ví dụ 2. Một phép vị tự tâm $O$, tỉ số $k$ biến tam giác $ABC$ thành tam giác $A'B'C'$. Tính tỉ số diện tích hai tam giác $A'B'C'$ và $ABC$.
Giải
Phép vị tự tỉ số $k$ biến tam giác $ABC$ thành tam giác $A'B'C'$ nên tam giác $A'B'C'$ đồng dạng với tam giác $ABC$ theo tỉ số $|k|$ (để ý rằng $B'C' = |k|BC$, $C'A' = |k|CA$, $A'B' = |k|AB$). Do đó, $\frac{S_{A'B'C'}}{S_{ABC}} = |k|^2 = k^2$.
Luyên tập 2. Trong mặt phẳng toạ độ $Oxy$, cho đường tròn $(C)$: $(x - 1)^2 + (y - 2)^2 = 25$.
- a) Tìm tâm $I$ và bán kính $R$ của đường tròn $(C)$.
- b) Tìm tâm $I'$ và bán kính $R'$ của đường tròn $(C')$ là ảnh của đường tròn $(C)$ qua phép vị tự tâm $A(3; 5)$, tỉ số 2.
- c) Viết phương trình của $(C')$.
Ví dụ 3. Cho đường tròn $(O, R)$ và hai điểm phân biệt $B, C$ sao cho đường thẳng $BC$ và $(O, R)$ không có điểm chung. Cho điểm $A$ thay đổi trên đường tròn $(O, R)$. Chứng minh rằng trọng tâm $G$ của tam giác $ABC$ thuộc một đường tròn cố định.
Giải (H.1.46)
Gọi $M$ là trung điểm của đoạn thẳng $BC$. Vì $G$ là trọng tâm tam giác $ABC$ nên $\overline{MG} = \frac{1}{3}\overline{MA}$. Do đó, phép vị tự tâm $M$, tỉ số $\frac{1}{3}$ biến điểm $A$ thành điểm $G$. Mặt khác, $A$ thuộc đường tròn $(O, R)$ nên $G$ thuộc đường tròn $(O', R')$ cố định là ảnh của đường tròn $(O, R)$ qua phép vị tự $V_{(M, \frac{1}{3})}$. Ở đó, $R' = \frac{1}{3}R$ và $O'$ là ảnh của $O$ qua $V_{(M, \frac{1}{3})}$ nên được xác định bởi $\overline{MO'} = \frac{1}{3}\overline{MO}$.
Tâm $I'(x; y)$ của $(C')$ thoả mãn $\overline{AI'} = 2\overline{AI}$.
---
*28*

