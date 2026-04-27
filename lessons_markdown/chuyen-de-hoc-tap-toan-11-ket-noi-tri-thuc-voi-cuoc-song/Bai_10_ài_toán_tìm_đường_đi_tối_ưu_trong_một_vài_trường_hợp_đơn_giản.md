# Bai 10 ài toán tìm đường đi tối ưu trong một vài trường hợp đơn giản

================================================================================

- 2.11. Hãy chỉ ra một ví dụ chứng tỏ rằng điều kiện bậc của mỗi level của đồ thị G không nhỏ hơn $\frac{n}{2}$ trong Định lí Dirac, không thể thay bằng điều kiện “bạc của mỗi level không nhỏ hơn $\frac{n-1}{2}$”.
- 2.12. a) Giả sử G là một đồ thị với $n$ level và $\frac{(n-1)(n-2)}{2} + 2$ cạnh. Sử dụng Định lí Ore, hãy chứng minh G có một chu trình Hamilton.
- b) Tìm một đồ thị với $n$ level và $\frac{(n-1)(n-2)}{2} + 1$ cạnh mà không có chu trình Hamilton.
- 2.13. Với giá trị nào của $n$ thì đồ thị đầy đủ $K_n$ có một chu trình Euler? Có một đường đi Euler?
- 2.14. Với giá trị nào của $n$ thì đồ thị đầy đủ $K_n$ có một chu trình Hamilton? Có một đường đi Hamilton?
## Em có biết?

## Euler và lí thuyết đồ thị

Leonhard Euler (1707 – 1783) là một trong những nhà toán học vĩ đại nhất trong lịch sử. Ông đã có những khám phá quan trọng và đóng góp tiên phong trong nhiều chuyên ngành toán học. Ông cũng giới thiệu nhiều thuật ngữ và kí hiệu toán hiện đại, được dùng phổ biến ngày nay như kí hiệu số e dùng làm cơ số cho logarit tự nhiên, kí hiệu $f(x)$ cho hàm số, kí hiệu các hàm lượng giác, kí hiệu $\Sigma$ để chỉ tổng, ... Một nhận xét của nhà toán học người Laplace đã thể hiện ảnh hưởng của Euler đối với toán học: “Hãy đọc Euler, đọc Euler đi, ông ấy là bậc thây của tất cả chúng ta.”
> *Leonhard Euler (1707 – 1783), nhà toán học người Thụy Sĩ*

Bài báo của Euler về lời giải bài toán Bây cây cầu ở Königsberg, xuất bản năm 1736, được coi là công trình đâu tiên về lí thuyết đồ thị.
Một trong những bài toán nổi tiếng và thú vị nhất của lí thuyết đồ thị là bài toán bốn màu: “Liệu rằng chỉ với bốn màu có thể tô màu một bản đồ bất kì sao cho không có hai nước nào cùng biên giới được tô cùng màu hay không?” Bassim này được đề xuất bởi Francis Guthrine năm 1852, và chỉ được giải sau gần một thế kỉ vào năm 1976 bởi Kenneth Appel và Wolfgang Haken, với lời giải dựa vào sự hỗ trợ của máy tính. Trong khi cố hold giải quyết bài toán này, các nhà toán học đã phát minh ra nhiều thuật ngữ và khái niệm nền tảng cho lí thuyết đồ thị.
Đồ thị biểu diễn được rất nhiều cấu trúc, nhiều mối quan hệ và quá trình trong các hệ vật lí, sinh học, quan hệ xã hội, hệ thống thông tin, mạngHands on giao thông, ... và do đó ngày nay lí thuyết đồ thị được nghiên cứu rất mạnh mẻ và có nhiều ứng dụng thực tế quan trọng.
Một vài bài toán về tìm đường đi trong thực tế như bài toán tìm đường đi tối ưu (ngắn nhất, nhanh nhất, có chi phí rẻ nhất,...) trong những tình huống đơn giản sẽ được nghiên cứu ở bài học sau.
(Theo scienceworld.wolfram.com)
---
*45*

Bài 10
BÀI TOÁN TÌM ĐƯỜNG ĐI TỐI ƯU TRONG MỘT VÀI TRƯỜNG HỢP ĐƠN GIẢN
## THUẬT NGỮ

- Đồ thị có trọng số
- Trọng số
## KIẾN THỨC, KĨ NĂNG

- NHận biết được thuật toán về tìm đường đi tối ưu trong những trường hợp đơn giản.
- Sử dụng kiến thức về đồ thị để giải quyết một số tình huống liên quan đến thực tiễn.
Trong bài học này chúng ta sẽ sử dụng kiến thức về đồ thị để giải quyết một số tình huống liên quan đến thực tiễn như bài toán tìm đường đi thoả mãn điều kiện cho trước (ngắn nhất, nhanh nhất, có chi phí rẻ nhất, ...) trong một vài trường hợp đơn giản.
## 1. BÀI TOÁN TÌM ĐƯỜNG ĐI NGẮN NHẤT

HĐ. Cho sơ đồ như trên Hình 2.28, ở đó A, B, C, D, E, F là các địa điểm nối với nhau bởi các con đường với độ dài của mỗi con đường được cho như trên hình.
- a) Hãy chỉ ra 2 đường đi từ A đến F và so sánh độ dài của hai đường đi đó.
- b) Với mỗi đỉnh V của sơ đồ trên Hình
2.28, ta gắn số $I(V)$ là khoảng cách ngắn nhất để đi từ A đến V và gọi là *nhãn veeh viễn* của đỉnh V. Như vậy, ta có ngay $I(A) = 0$. Dựa vào Hình 2.28, hãy tìm các nhân veeh viễn $I(B)$, $I(C)$ của hai đỉnh kề với A là B, C.
Để giải quyết bài toán tìm đường đi ngắn nhất nối A với F, chúng ta sẽ xem sơ đồ đã cho như một đồ thị liên thông và mỗi cạnh được gắn với một số không âm, số đó chính là độ dài của con đường. Những đồ thị như vậy gọi là đồ thị có trọng số và con số được gắn với một cạnh gọi là trọng số của cạnh đó. Bass toán đã cho trở thành tìm một đường đi từ A đến F với tổng các trọng số nhỏ nhất, tức là cần xác định nhân veeh viễn $I(F)$.
> *Hình 2.28*

- Đồ thị có trọng số là một đồ thị liên thông và mỗi cạnh được gắn với một số không âm, gọi là **trọng số** của cạnh đó.
- Để tìm đường đi ngắn nhất từ đỉnh A đến đỉnh F của một đồ thị có trọng số, ta xuất phát từ đỉnh A và di chuyển theo các cạnh của đồ thị. Với mỗi đỉnh V, ta gắn một số $I(V)$ là khoảng cách ngắn nhất để đi từ A đến V, gọi là *nhãnh veeh viễn* của đỉnh V. Như vậy, để tìm độ dài của đường đi ngắn nhất nối A với F, ta cần tìm $I(F)$.
Ví dụ 1. Tìm độ dài của đường đi ngắn nhất nối A với F trong đồ thị có trọng số trên Hình 2.28
###

Ta áp dụng thuật toán đã mô tả ở trên.
---
*46*

Đầu tiên ta gắn nhân đỉnh $A$ là $I(A) = 0$ và gắn cho 2 đỉnh kề với $A$ là $B, C$ các nhânaco thời $I(A) + 3 = 3, I(A) + 1 = 1$. Chọn số nhỏ nhất trong chúng và viết $I(C) = 1$. Đỉnh $C$ bây giờ được gắn nhân veeh viễn là 1.
Tiếp theo ta gắn cho các đỉnh kề với $C$ là $B, D, E$ các nhânaco thời $I(C) + 6 = 7, I(C) + 4 = 5, I(C) + 5 = 6$ ($B$ hiện nay có hai nhânaco thời là 3 và 7). Nhânaco thời nhỏ nhất trong các nhân đã gán (ở $B, D, E$) hiện nay là 3 (tại $B$), nên ta viết $I(B) = 3$. Đỉnh $B$ được gắn nhân veeh viễn là 3.
Bây giờ ta xét các đỉnh kề với $B$ (mà chưa được gắn nhân veeh viễn) là $D$ và $E$. Ta gắn cho đỉnh $D$ nhânaco thời $I(B) + 7 = 10$ ($D$ hiện nay có hai nhânaco thời là 5 và 10), gắn cho đỉnh $E$ nhânaco thời $I(B) + 2 = 5$ ($E$ có hai nhânaco thời là 6 và 5). Nhânaco thời nhỏ nhất bây giờ là 5 (tại $D$ và $E$), do đó ta viết $I(D) = 5$ và $I(E) = 5$. Hai đỉnh $D$ và $E$ đều được gắn nhân veeh viễn là 5.
> *Hình 2.29*

Xét đỉnh kề với $D$ là $F$, ta gắn cho $F$ nhânaco thời $I(D) + 9 = 14$. Xét đỉnh kề với $E$ là $F$, ta gắn cho $F$ nhânaco thời $I(E) + 8 = 13$. vậy đỉnh $F$ sẽ được gắn nhân veeh viễn là 13.
Vì $I(F) = 13$ nên đường đi ngắn nhất từ $A$ đến $F$ có độ dài là 13.
Để tìm một đường đi ngắn nhất từ $A$ đến $F$ như vậy, ta sẽ lần lượt từ điểm cuối $F$. Ta chỉ cần giới hạn ở việc xét những cạnh mà độ dài là hiệu của các nhân gắn tại các đâu mút của nó, đó là: $EF, BE$ và $AB$ (do $I(F) - I(E) = 13 - 5 = 8, I(E) - I(B) = 5 - 3 = 2$ và $I(B) - I(A) = 3 - 0 = 3$). Khi đó ta có thể kết luận, đường đi ngắn nhất từ $A$ đến $F$ phải đi qua các cạnh $EF, BE$ và $AB$. vậy, đường đi ngắn nhất (trong trường hợp này là duy nhất) từ $A$ đến $F$ là
$$
A \to B \to E \to F.
$$

## Chú ý

- a) Nếu đồ thị có trọng số mà mỗi cạnh đều có trọng số là 1 thì bài toán trở thành tìm số các cạnh của đường đi ngắn nhất từ $A$ đến $F$.
- b) Các con số trong sơ đồ ở Hình 2.28 có thể là thời gian để đi dọc con đường đó, hoặc là chi phí khi đi hết con đường đó, ... Byi vậy, ta có sử dụng thuật toán giải quyết bài toán gốc về bài toán tìm đường đi ngắn nhất để giải quyết bài toán tìm đường đi nhanh nhất hoặc đường đi có chi phí rẻ nhất, ...
## 2. BÀI TOÁN NGƯỜI ĐƯA THƯ

Bài toán người đưa thư phát biểu như sau: Một người đưa thư xuất phát từ bưu điện phải đi qua một số con đường để phát thư rồi quay lại điểm xuất phát, hỏi người đó phải đi như thế nào để đường đi là ngắn nhất. Ở đây các điểm cần phát thư nằm dọc theo các con đường cần phải đi qua.
Trong bài toán này, người đưa thư sẽ phải đi trên mỗi con đường ít nhất một lần (để phát được thư cho các điểm cần phát nằm dọc theo con đường đó) và cuối cùng quay lại vị trí xuất phát. Ngoài ra, cần đảm bảo quăng đường phải đi là nhỏ nhất có thể.
---
*47*

Trong ngôn ngữ của lí thuyết đồ thị, bài toán người đưa thư tương đương với bài toán tìm chu trình ngắn nhất đi qua tất cả các cạnh của một đồ thị cho trước.
Bài toán này có thể phát biểu dưới dạng một đồ thị có trọng số, ở đó đồ thị ứng với hệ thống các con đường, và trọng số của mỗi cạnh là độ dài của con đường tương ứng. Các cạnh của đồ thị này mô tả các con đường cần phải đi qua, các định của đồ thị là điểm đâu và điểm cuối của các con đường đó (và có thể không phải là điểm cần phát thư). Khi đó ta cần tìm một chu trình có tổng trọng số nhỏ nhất và chứa mỗi cạnh ít nhất một lần. Trong trường hợp tổng quát, nói chung đây là một bài toán khá phúc tạp.
Trong mục này, ta chỉ xét hai tình huống đơn giản (liên quan đến đồ thị có trọng số, liên thông):
- 1) alignment
- 2) alignment
Dưới đây ta xét hai ví dụ minh hoạ cho hai trường hợp này.
Ví dụ 2. Cho đồ thị có trọng số như Hình 2.30. Chứng tỏ rằng đồ thị có chu trình Euler và hãy tìm một chu trình Euler xuất phát từ định A.
Giải
Vì đồ thị là liên thông và các định đều có bậc chẫn (ở đây đều là bậc 4) nên đồ thị có chu trình Euler.
Một chu trình Euler xuất phát từ định A là ABCBECDEADA.
> *Hình 2.30*

Chú ý. Nếu đồ thị có chu trình Euler thì độ dài quăng đường phải đi trong lời giải của bài toán người đưa thư chính là tổng các trọng số gắn trên các cạnh của đồ thị.
Ví dụ 3. Cho một đồ thị có trọng số như Hình 2.31.
Tìm một chu trình xuất phát từ định A của đồ thị, có tổng trọng số nhỏ nhất và chứa mỗi cạnh ít nhất một lần.
Giải
Đồ thị chỉ có hai định bậc lẻ là A và D nên ta có thể tìm được một đường đi Euler từ A đến D (đường đi này đi qua mỗi cạnh đúng một lần).
> *Hình 2.31*

Một đường đi Euler từ A đến D là AEABEDBCD và tổng độ dài của nó là
$$
6 + 8 + 1 + 7 + 5 + 4 + 2 + 3 = 36.
$$

Để quay trở lại điểm xuất phát và có đường đi ngắn nhất, ta cần tìm một đường đi ngắn nhất từ D đến A theo thuật toán đã mô tả ở Mục 1.
Đường đi ngắn nhất từ D đến A là DBA và có độ dài là $4 + 1 = 5$.
Vậy một chu trình cần tìm là AEABEDBCDBA và có độ dài là $36 + 5 = 41$.
---
*48*

BÀI TẬP CUỐI CHUYÊN ĐỀ 2
- 2.19. Viết tập hợp các đỉnh và tập hợp các cạnh của mỗi đồ thị sau:
> *Hình 2.37*

- 2.20. Vẽ đồ thị $G = (V, E)$ với các đỉnh và các cạnh như sau:
$$
V = \{1; 2; 3; 4; 5; 6; 7; 8\} \text{ và } E = \{12; 13; 23; 34; 35; 67; 68; 78\}.
$$

Đồ thị này có phải là đơn đồ thị không? Có phải là đồ thị đầy đủ không?
- 2.21. Chứng minh rằng không có đơn đồ thị với 12 đỉnh và 28 cạnh mà các đỉnh đều có bậc 3 hoặc 6.
- 2.22. Chứng minh rằng nếu $G$ là một đơn đồ thị có ít nhất hai đỉnh thì $G$ có ít nhất hai đỉnh có cùng bậc.
- 2.23. Tìm số đỉnh nhỏ nhất cần thiết để có thể xây dựng một đồ thị đầy đủ với ít nhất 1 000 cạnh.
- 2.24. Hãy chỉ ra ít nhất 5 đường đi từ $S$ đến $Y$ trong đồ thị trên Hình 2.38.
> *Hình 2.38*

- 2.25. Kiểm tra xem các điều kiện của định lí Ore có thoả mãn với các đồ thị trên Hình 2.39 không.
> *Hình 2.39*

---
*50*

