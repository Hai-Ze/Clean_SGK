# Bai 01 Phép biến hình

================================================================================

## # MỤC LỤC

## CHUYÊN ĐỀ 1 PHÉP BIẾN HÌNH TRONG MẠT PHẢNG

<table><tr><td>Bài 1. Phép biến hình</td><td>5</td></tr><tr><td>Bài 2. Phép tịnh tiến</td><td>9</td></tr><tr><td>Bài 3. Phép đối xứng trục</td><td>12</td></tr><tr><td>Bài 4. Phép quay và phép đối xứng tâm</td><td>16</td></tr><tr><td>Bài 5. Phép dời hình</td><td>21</td></tr><tr><td>Bài 6. Phép vị tự</td><td>26</td></tr><tr><td>Bài 7. Phép đồng dạng</td><td>30</td></tr><tr><td>Bài tập cuối chuyên đề 1</td><td>33</td></tr></table>
## CHUYÊN ĐỀ 2 LÀM QUEN VỚI MỘT VÀI KHÁI NIỆM CỦA LÍ THUYẾT ĐỒ THỊ

<table><tr><td>Bài 8. Một số khái niệm cơ bản</td><td>34</td></tr><tr><td>Bài 9. Đường đi Euler và đường đi Hamilton</td><td>41</td></tr><tr><td>Bài 10.ài toán tìm đường đi tối ưu trong một vài trường hợp đơn giản</td><td>46</td></tr><tr><td>Bài tập cuối chuyên đề 2</td><td>50</td></tr></table>
## CHUYÊN ĐỀ 3 MỘT SỐ YẾU TỐ VỀ KĨ THUẬT

<table><tr><td>Bài 11. Hình chiếu vuông góc và hình chiếu trục đo</td><td>52</td></tr><tr><td>Bài 12. Bản vẽ kĩ thuật</td><td>68</td></tr><tr><td>Bài tập cuối chuyên đề 3</td><td>80</td></tr></table>
<table><tr><td>Bảng tra cứu thuật ngữ</td><td>82</td></tr><tr><td>Bảng giải thích thuật ngữ</td><td>83</td></tr></table>
---
*4*

## # CHUYÊN ĐỀ 1 # PHÉP BIẾN HÌNH TRONG MẠT PHẢNG

Nhìn những tấm bản đồ hành chính Việt Nam ở bên, ta thấy chúng giống nhau về hình dạng, hơn nữa, tấm a) và tấm d) còn giống nhau cả về kích thước. Toán học thể hiện điều đó như thế nào? Qua chuyên đề này, ta sẽ có câu trả lời.
##�Bài 1

## PHÉP BIẾN HÌNH

### THUẬT NGỮ

- Phép biến hình
- Phép đồng nhất
- Ảnh của một điểm
- Ảnh của một hình
### KIỂN THỨC, KĨ NĂNG

- NHận biết khái niệm phép biến hình.
- NHận biết khái niệm ảnh của một điểm, một hình qua một phép biến hình.
Để biểu diễn sự phụ thuộc của một đại lượng vào một đại lượng khác ta đã đi đến khái niệm hàm số. Tương tự như vậy, trong bài học này ta sẽ xây dựng đối tượng cho phép biểu diễn sự phụ thuộc của một điểm vào một điểm khác.
### 1. PHÉP BIẾN HÌNH

HĐ1. Hoa và Hưng cùng chơi trò sau: Hai bạn luân phiên nhau đặt các đồng xu có cùng kích thước lên trên một mặt mảnh giấy hình chữ nhật sao cho các xu nằm hoàn toàn trên mảnh giấy và xu đặt sau không chồng lên xu trước. Mối bạn, đến lượt mình được đặt một xu. Ai là người đâu tiên không còn chỗ để đặt xu là người thua cuộc.
---
*5*

Sau vài lần chơi, Hoa đã phát hiện ra cách chơi để nếu được là người đặt xu trước, Hoa sẽ thẳng cuộc. Hoa cho biết sẽ đặt đồng xu đâu tiên ở vị trí O ở chính giữa mảnh giấy và đưa ra quy tắc xác định vị trí đặt đồng xu kế tiếp mỗi đồng xu Hưng đặt.
Hỏi nếu Hưng đặt đồng xu ở vị trí M thì đến lượt mình, Hoa sẽ đặt đồng xu ở vị trí nào?
Phép biến hình trong mặt phẳng là một quy tắc để ứng với mỗi điểm $M$ thuộc mặt phẳng, xác định được duy nhất điểm $M'$ thuộc mặt phẳng đó.
Điểm $M'$ được gọi là ảnh của điểm $M$ qua phép biến hình đó.
## Chú ý

- * Nếu kí hiệu một phép biến hình là $f$ và $M'$ là ảnh của điểm $M$ qua $f$, thì ta nói $f$ biến điểm $M$ thành điểm $M'$. Ảnh $M'$ của $M$ qua $f$ được kí hiệu là $f(M)$.
- * Phép biến hình biến mỗi điểm $M$ thành chính $M$ được gọi là phép đồng nhất.
Ví dụ 1. Trong mặt phẳng, cho đường thẳng $d$.
- a) Với mỗi điểm $M$, gọi $M'$ là hình chiếu vuông góc của $M$ lên $d$. Chứng minh rằng quy tắc cho tương ứng điểm $M$ với điểm $M'$ là một phép biến hình.
- b) Gọi $a$ là một đường thẳng bất kí vuông góc với $d$. Chứng minh rằng tất cả các điểm thuộc $a$ có cùng ảnh qua phép biến hình trên.
> *Hình 1.1*

##

- a) Mối điểm $M$ đều có duy nhất hình chiếu vuông góc $M'$ trên $d$ (H.1.1). Do đó, quy tắc cho tương ứng điểm $M$ với điểm $M'$ như trên là một phép biến hình.
- b) Gọi $O$ là giao điểm của $a$ và $d$. Khi đó, tất cả các điểm trên $a$ đều có hình chiếu vuông góc trên $d$ là $O$. Do đó, các điểm này có cùng ảnh là $O$ qua phép biến hình nói trên.
## 2. ẢNH CỦA MỘT HÌNH QUA MỘT PHÉP BIỂN HÌNH

H02. Trên mặt phẳng toạ độ Oxy, cho phép biến hình $f$ biến mỗi điểm $M(x; y)$ thành điểm $M'(x + 1; y + 2)$.
- a) Xét các điểm $A(-1; 5)$, $B(2; 2)$, $C(4, 0)$ thuộc $\Delta: x + y - 4 = 0$. Xác định các ảnh của chúng qua $f$.
- b) Chứng minh rằng nếu $M(x_0; y_0)$ là điểm thuộc đường thẳng $\Delta: x + y - 4 = 0$ thì ảnh $M'(x_0 + 1; y_0 + 2)$ của nó thuộc đường thẳng $\Delta': x + y - 7 = 0$.
---
*6*

> *Hình 1.2*

Với mỗi hình $\mathcal{H}$, ta gọi hình $\mathcal{H}'$ gồm các điểm $M' = f(M)$, trong đó $M \in \mathcal{H}$, là ảnh của hình $\mathcal{H}$ qua phép biến hình $f$, và viết $\mathcal{H}' = f(\mathcal{H})$. Khi đó, ta cũng nói $f$ biến hình $\mathcal{H}$ thành hình $\mathcal{H}'$.
Ví dụ 2. Trên mặt phẳng toạ độ Oxy, với mỗi số dương $k$ khác 1 cho trước, xét phép biến hình $f$ biến mỗi điểm $M(x; y)$ thành điểm $M'(x; ky)$.
a)úp $N'(u_0; v_0)$ là ảnh của điểm nào?
b) Chứng minh rằng, phép biến hình $f$ biến đường tròn $(C): x^2 + y^2 = R^2$ thành elip
$$
(E): \frac{x^2}{R^2} + \frac{y^2}{(kR)^2} = 1.
$$

## Giải

a)úp $N'(u_0; v_0)$ là ảnh của điểm $N(u_0; \frac{v_0}{k})$.
b) Lấy điểm $M(x_0; y_0)$ thuộc đường tròn $(C)$, khi đó $x_0^2 + y_0^2 = R^2$ và $M$ có ảnh là $M'(x_0; ky_0)$ Ta có
$$
\frac{x_0^2}{R^2} + \frac{y_0^2}{R^2} = 1, \text{ hay là } \frac{x_0^2}{R^2} + \frac{(ky_0)^2}{(kR)^2} = 1.
$$

Như vậy, $M'(x_0; ky_0)$ thoả mãn phương trình elip $(E): \frac{x^2}{R^2} + \frac{y^2}{(kR)^2} = 1$.
Vậy, nếu điểm $M$ thuộc đường tròn $(C)$ thì ảnh $M'$ của nó thuộc elip $(E)$.
Ta lại có, nếu $\frac{u_0^2}{R^2} + \frac{v_0^2}{(kR)^2} = 1$ thì $u_0^2 + (\frac{v_0}{k})^2 = R^2$.
Do đó, mỗi điểm $N'(u_0; v_0)$ thuộc elip $(E)$ đều là ảnh của điểm $N(u_0; \frac{v_0}{k})$ thuộc đường tròn $(C)$.
Vậy $f$ biến đường tròn $(C)$ thành elip $(E)$.
---
*7*

