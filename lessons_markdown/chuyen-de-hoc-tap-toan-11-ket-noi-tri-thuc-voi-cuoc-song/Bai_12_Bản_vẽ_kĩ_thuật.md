# Bai 12 Bản vẽ kĩ thuật

================================================================================

## Em có biết?

Công nghệ in 3D đã được phát triển và áp dụng vào thực tế từ những năm 1980 bởi Charles Hull. Để in 3D, phần mềm của máy in sẽ phân tách vật thể thành các lớp chồng lên nhau, sau đó tính toán đường chạy cho đâu in để in từng lớp. Hết một lớp in, đâu in sẽ dịch chuyển lên trên để in lớp tiếp theo. Làm thế nào để phần mềm máy in 3D thực hiện được điều đó?
> *Máy in 3D*

> *Quá trình in từng lớp của vật thể*

Bắt đâu từ bản vẽ kĩ thuật của vật thể, các phần mềm đồ hoạ sẽ dụng lên hình ảnh ba chiều của vật thể cần in. Hình ảnh này thường được lưu trữ ở dạng tệp STL (Standard Triangle Language) cho phép mã hoá bề mặt của vật thể dưới dạng một “lưới tam giác”. Phần mềm của máy in 3D khi nhận tệp STL có thể phân tích “lưới tam giác” này để chia vật thể thành các lớp; độ phân giải của “lưới tam giác” càng cao, tức là kích thước của mỗi tam giác trong lưới càng nhỏ, thì mỗi lớp in càng mỏng và do đó sản phẩm sau khi in càng mịn.
> *Bề mặt một vật thể được mã hoá bởi các lưới tam giác có độ phân giải tăng dẫn*

(Theo www.sculpteo.com)
---
*67*

Bài 12
BẢN VỀ KĨ THUẬT
## KIỂN THỨC, KĨ NĂNG

- nhận biết được nguyên tắc cơ bản trong vẽ kĩ thuật.
- đọc được thông tin từ một số bản vẽ kĩ thuật đơn giản.
- vẽ được bản vẽ kĩ thuật đơn giản.
Bản vẽ kĩ thuật của một vật thể là tài liệu mô tả chính xác hình dạng, kết cấu và kích thước của vật thể đó. Bản vẽ kĩ thuật cần tuân thủ các nguyên tắc nào? Làm thế nào để đọc được thông tin từ một bản vẽ kĩ thuật và lập một bản vẽ kĩ thuật đơn giản?
> *Hình 3.32. Bản vẽ kĩ thuật của một chi tiết máy*

## 1. MỘT SỐ TIÊU CHUẢN CỦA BẢN VỀ KĨ THUẬT

Bản vẽ kĩ thuật đều có khung bản vẽ, khung tên và luôn được vẽ trên một khô giấy nhất định. Kích thước của các khô giấy chính được cho như trong bảng dưới đây.
<table><thead><tr><th>Khổ giấy</th><th>A0</th><th>A1</th><th>A2</th><th>A3</th><th>A4</th></tr></thead><tbody><tr><td>Kích thước (mm x mm)</td><td>1 189 x 841</td><td>841 x 594</td><td>594 x 420</td><td>420 x 297</td><td>297 x 210</td></tr></tbody></table>
---
*68*

H01. Quan sát bản vẽ kĩ thuật trong Hình 3.32 và trả lời các câu hỏi sau.
- a) Bản vẽ kĩ thuật được vẽ trên khô giấy nào?
- b) Các cạnh của khung bản vẽ cách các cạnh của khô giấy bao nhiêu milimét?
- c) Khung tên được đặt ở vị trí nào của bản vẽ và trình bày những thông tin cơ bản nào?
Mối bản vẽ đều có khung bản vẽ, khung tên. Khung bản vẽ cách cạnh trái của khô giấy là 20 mm và cách các cạnh còn lại là 10 mm. Khung tên ghi các nội dung về quản lí bản vẽ và được đặt ở góc dưới bên phải của bản vẽ.
## Chú ý

- Kích thước và nội dung khung tên của bản vẽ ở trường phổ thông được cho như trong Hình 3.33. Nội dung cụ thể của các ô trong khung tên như sau: (1) Tên vật thể/đề bài tập; (2) Tên vật liệu; (3) Tỉ lệ của bản vẽ; (4) Kí hiệu số bài tập; (5) They, tên người vẽ; (6) Ngày lập bản vẽ; (7) Chữ kí của người kiểm tra; (8) Ngày kiểm tra; (9) Tên trường, lớp.
> *Hình 3.33*

Kích thước ghi trên bản vẽ kĩ thuật, nếu không nói gì thêm, luôn được lấy theo đơn vị milimét.
- Tỉ lệ ghi ở ô số (3) là tỉ số giữa kích thước đo được trên bản vẽ và kích thước thực của vật thể đó, vì vậy tỉ lệ giúp người đọc bản vẽ ước lượng được kích thước thực của vật thể. Một số tỉ lệ hay sử dụng được cho trong bảng sau.
<table><tr><td>Thu nhỏ</td><td>1 : 2</td><td>1 : 5</td><td>1 : 10</td><td>1 : 20</td><td>1 : 50</td></tr><tr><td>Nguyên hình</td><td colspan="5">1 : 1</td></tr><tr><td>Phóng to</td><td>2 : 1</td><td>5 : 1</td><td>10 : 1</td><td>20 : 1</td><td>50 : 1</td></tr></table>
Ví dụ 1. Một bản vẽ kĩ thuật được vẽ trên khô giấy A3 như trong Hình 3.34a. Xác định kích thước khung bản vẽ của bản vẽ đó.
> *a)*

> *b)*

> *Hình 3.34*

---
*69*

## Giải

Khổ giấy A3 có chiều dài là 420 mm và chiều rộng là 297 mm. Do đó chiều dài của khung bản vẽ là $420 - 20 - 10 = 390$ mm và chiều rộng là $297 - 10 - 10 = 277$ mm.
- L induy tập 1. Hình 3.34b thể hiện một bản vẽ kĩ thuật có kích thước khung bản vẽ là 564mm x 400 mm. Hỏi bản vẽ đó được vẽ trên khối giấy nào?
- H02. Quan sát bản vẽ kĩ thuật trong Hình 3.32 và cho biết trên bản vẽ đó có những loại nét vẽ nào? Chiều rộng (hay độ dày) của các nét vẽ đó có giống nhau không?
Các loại nét vẽ thường dùng được cho trong bảng sau và minh hoạ bởi Hình 3.35.
<table><thead><tr><td>Tên gọi</td><td>Hình dạng</td><td>Ứng dụng</td></tr></thead><tbody><tr><td>Nét liền đâm</td><td></td><td>Đường bao thấy, cạnh thấy (G), (H)</td></tr><tr><td>Nét liền mảnh</td><td></td><td>Đường kích thước (A), đường đóng (B), đường gạch gạch trên mặt cắt (C)</td></tr><tr><td>Nét đứt mảnh</td><td></td><td>Đường bao khuất, cạnh khuất (F)</td></tr><tr><td>Nét l reln s ong</td><td></td><td>Đường giới hạn hình cắt (D)</td></tr><tr><td>Nét gạch dài chấm mảnh</td><td></td><td>Đường tâm, đường trục đối xứng (E), (I)</td></tr></tbody></table>
Trong bảng trên, d là chiều rộng của nét vẽ và thường được chọn trong dấy kích thước: 0,13; 0,18; 0,25; 0,35; 0,5; 0,7; 1,4; 2 (mm).
> *Hình 3.35*

---
*70*

- Ví dụ 2. Trên bản vẽ kĩ thuật ở Hình 3.32 có bao nhiêu nét đứt mảnh? Các nét đứt mảnh đó thể hiện đường bao khuất hay cạnh khuất nào?
## Giải

Bản vẽ kĩ thuật ở Hình 3.32a có hai nét đứt mảnh. Hai nét đứt mảnh này thể hiện hai cạnh bị che khuất ở phần dưới của khối chữ T.
- Luyên tập 2. Trên bản vẽ kĩ thuật ở Hình 3.32 có bao nhiêu nét liền mảnh?
Chú ý. Ngoài các quy ước về nét vẽ, bản vẽ kĩ thuật còn có các quy ước về chữ viết. Cụ thể, mỗi chữ cái, chữ số hay kí tự tuân theo một complex chữ nhất định: complex chữ được xác định bằng chiều cao $h$ của chữ hoa; chiều rộng của nét chữ thường lấy bằng $1/10 h$ (H.3.36).
> *Hình 3.36. Một số chữ viết, chữ số và kí tự đứng*

- HĐ2. Quan sát bản vẽ kĩ thuật trong Hình 3.32 và cho biết các kích thước được viết ở vị trí nào của đường kích thước.
## Nhận xét.

- Đường kích thước được vẽ bằng nét liền mảnh và thường song song với kích thước được viết. Ở đâu mút của đường kích thước có vẽ mũi tên.
- Đường đóng kích thước được vẽ bằng nét liền mảnh và vượt quá đường kích thước từ 2 mm đến 4 mm. Đường đóng kích thước thường được vẽ vuông góc với đường kích thước.
- Vị trí của chữ số kích thước phụ thuộc vào đường kích thước và được viết theo hướng dẫn trong Hình 3.37a. Trước chữ số kích thước thể hiện đường kính của đường tròn, viết kí hiệu $\phi$ (đọc là “phi”), trước chữ số kích thước thể hiện bán kính của cung tròn, viết kí hiệu $R$ (H.3.37b).
> *Hình 3.37*

---
*71*

- Ví dụ 3. Hình 3.37b thể hiện một phần bản vẽ kĩ thuật. Trong hai kí hiệu A, B, kí hiệu nào ứng với đường đóng kích thước và kí hiệu nào ứng với chữ số kích thước?
Giải
Kí hiệu A ứng với đường đóng kích thước và kí hiệu B ứng với chữ số kích thước.
- Luyên tập 3. Trong Hình 3.37b, kí hiệu nào trong hai kí hiệu C, D ứng với đường kích thước và kí hiệu nào ứng với chữ số kích thước?
## 2. NGUYÊN TẮC CƠ BẢN TRONG VỀ KĨ THUẬT

- H04. Quan sát bản vẽ kĩ thuật trong Hình 3.32 và trả lời các câu hỏi sau:
- a) Các hình biểu diễn trong bản vẽ có giúp hình dung được hình dạng và cấu tạo của vật thể hay không?
- b) Có kích thước nào của vật thể mà em không thể xác định được từ bản vẽ hay không?
Bản vẽ kĩ thuật cần đảm bảo các nguyên tắc cơ bản sau:
- Nguyên tắc phản chuyển: các hình biểu diễn trên bản vẽ kĩ thuật xác định duy nhất hình dạng và cấu tạo của vật thể được biểu diễn.
- Nguyên tắc đầy đủ: các kích thước của vật thể được biểu diễn đầy đủ trên bản vẽ kĩ thuật.
- Ví dụ 4. Hình 3.38a thể hiện một phần của bản vẽ. Bản vẽ đó có đáp ứng được các nguyên tắc cơ bản của vẽ kĩ thuật hay không?
> *Hình 3.38*

Giải
Bản vẽ trong Hình 3.38a thể hiện duy nhất vật thể cần được biểu diễn, đồng thời các kích thước của vật thể có thể được xác định đầy đủ từ bản vẽ. Do đó bản vẽ trong Hình 3.38a đáp ứng được các nguyên tắc cơ bản của vẽ kĩ thuật.
- Luyên tập 4. Hình 3.38b thể hiện một phần của bản vẽ. Bản vẽ đó có đáp ứng được các nguyên tắc cơ bản của vẽ kĩ thuật hay không?
---
*72*

Nhận xét. Bản vẽ kĩ thuật không nhất thiết phải thể hiện đầy đủ cả ba hình chiếu vuông góc, hoặc phải thể hiện đầy đủ cả hình chiếu vuông góc và hình chiếu trục đo của vật thể. Đối với một số vật thể đơn giản thì 2 hoặc 3 hình chiếu là đủ để giúp người đọc bản vẽ hình dung đầy đủ về vật thể.
- Ví dụ 5. Hãy quan sát một hình chữ nhật có đáy là hình vuông và một hình trụ có chiều cao bằng nhau (H.3.39a), từ đó giải thích vì sao hình biểu diễn được thể hiện trong Hình 3.39b không đáp ứng nguyên tắc phản chuyển trong vẽ kĩ thuật.
> *Hình 3.39*

## Giải

Hình chữ nhật và hình trụ với chiều cao 60 mm trong Hình 3.39a đều có hình chiếu đứng và hình chiếu cạnh được thể hiện như trong bản vẽ ở Hình 3.39b. Do đó bản vẽ trong Hình 3.39b không xác định duy nhất vật thể được biểu diễn và vì vậy không đáp ứng nguyên tắc phản chuyển.
Để phân biệt hình chữ nhật và hình trụ trong Hình 3.39a ta nên sử dụng thêm hình chiếu gì?
- L induy tập 5. Một phần của bản vẽ được thể hiện trong Hình 3.40. Bản vẽ đó có đáp ứng nguyên tắc đầy đủ trong vẽ kĩ thuật không?
> *Hình 3.40*

---
*73*

### 3. ĐỌC VÀ VỀ BẢN VỀ KĨ THUẬT ĐƠN GIÀN

H05. Quan sát bản vẽ kĩ thuật trong Hình 3.32 và trả lời các câu hỏi sau:
- a) Vật thể được biểu diễn trên bản vẽ có tên gọi là gì?
- b) Bản vẽ thể hiện các hình chiếu nào của vật thể?
- c) Em xác định chiều cao của vật thể từ bản vẽ bằng cách nào?
Khi đọc thông tin từ bản vẽ kĩ thuật ta tuân theo trình tự sau:
- Khung tên: xác định tên gọi của vật thể, vật liệu sử dụng để chế tạo vật thể, tỉ lệ bản vẽ.
- Hình biểu diễn: xác định tên gọi của các hình chiếu có trong bản vẽ và các hình biểu diễn khác (nếu có).
- Kích thước: xác định kích thước chung của vật thể và kích thước các thành phần.
- Yêu cầu kĩ thuật: xác định yêu cầu về gia công, xử lí bề mặt của vật thể.
Ví dụ 6. Đọc bản vẽ kĩ thuật trong Hình 3.41a.
####

Bản vẽ kĩ thuật trong Hình 3.41a cho ta các nội dung sau đây.
- Khung tên:
- + Tên gọi vật thể: lăng trụ tam giác đều;
- + Vật liệu: sát;
- + Tỉ lệ: 1:5.
- Hình biểu diễn:
- + Tên gọi hình chiếu: hình chiếu đứng, hình chiếu bằng, hình chiếu cạnh và hình chiếu trục đo vuông góc đều.
- Kích thước:
- + Vật thể có kích thước chung là: cao 40, ngang 20.
- Yêu cầu kĩ thuật:
- + Gia công: làm từ cạnh;
- + Xử lí bề mặt: mạ kẽm
> *a)*

> *b) Hình 3.41*

---
*74*

## Luyên tập 6. Đọc bản vẽ kĩ thuật trong Hình 3.41b.

Chú ý. Thông thường trong bản vẽ kĩ thuật, hình chiếu trục đo giúp hình dung hình dạng tổng thể của vật thể, hình chiếu vuông góc giúp hình dung cấu tạo và kích thước chi tiết của vật thể.
Vận dụng. Một nhà máy dự định sử dụng 1 tấn hợp kim để sản xuất các chi tiết máy được mô tả như trong bản vẽ kĩ thuật ở Hình 3.30. Tính số lượng chi tiết máy sản xuất được, biết rằng khối lượng riêng của hợp kim là 7,85 tấn/m³ và giả sử rằng lượng hợp kim hao hụt trong sản xuất là không đáng kể.
HĐ6. Để lập bản vẽ kĩ thuật gồm các hình chiếu vuông góc và hình chiếu trục đo vuông góc đều của một vật thể ta cần tuân theo trình tự nào? Sấp xếp các bước sau để nhận được trình tự đúng.
- a) Chọn hướng chiếu phù hợp.
- b) Chỉnh sửa các nét vẽ và ghi kích thước.
- c) Vẽ hình chiếu vuông góc của mỗi hình khối cấu tạo nên vật thể.
- d) Phân tích vật thể thành các hình khối đơn giản.
- e) Từ các hình chiếu vuông góc và hình biểu diễn của vật thể dựng hình chiếu trục đo.
- f) Kẻ khung bản vẽ, khung tên để hoàn thành bản vẽ.
Khi lập bản vẽ kĩ thuật của một vật thể ta thực hiện theo các bước sau:
- Bước 1: Quan sát vật thể và phân tích vật thể thành các hình khối đơn giản.
- Bước 2: Chọn các hướng chiếu phù hợp, thường là các hướng vuông góc với các mặt của vật thể.
- Bước 3: Vẽ hình chiếu vuông góc của các hình khối cấu tạo nên vật thể.
- Bước 4: Xoá các nét thửa, chỉnh sửa các nét vẽ theo đúng tiêu chuẩn và ghi kích thước trên các hình chiếu.
- Bước 5: Từ ba hình chiếu vuông góc vừa vẽ, vẽ hình chiếu trục đo vuông góc đều của vật thể.
- Bước 6: Kẻ khung bản vẽ, khung tên, ghi các nội dung vào khung tên để hoàn thành bản vẽ.
Ví dụ 7. Lập bản vẽ kĩ thuật của vật thể giá chữ L được cho trong Hình 3.42. Kích thước của vật thể được cho như sau:
- Khối chữ L: chiều dài 60, chiều cao 60, chiều rộng 30 và bề dày 20.
- Rãnh hình hộp: chiều rộng 10, chiều dài 30 và chiều cao 20.
> *Hình 3.42*

---
*75*

## Giải

Bước 1. NHận thấy rằng vật thể có dạng khối chữ L được bao bởi một hình chữ nhật, phần nằm ngang của vật thể có rãnh cũng là hình chữ nhật (H.3.43a).
Bước 2. Chọn các hướng chiếu lần lượt vuông góc với mặt trước, mặt trên và mặt bên trái của vật thể (H.3.43b).
> *Hình 3.43*

---
*76*

Bước 3. Lần lượt vẽ hình chiếu vuông góc của hình chữ nhật bao bên ngoài vật thể (H.3.43c), của khối chữ L (H.3.43d) và của rãnh chữ nhật (H.3.43e).
Bước 4. Xoá các nét thua, chỉnh sửa các nét vẽ theo quy tắc: các đường thấy vẽ bằng nét liền; các đường khuất vẽ bằng nét đứt. Ghi các kích thước của vật thể trên các hình chiếu.
Bước 5: Vẽ hình chiếu trục đo vuông góc đều của vật thể.
- Vẽ ba trục đo $O'x'$, $O'y'$, $O'z'$ đối một tạo với nhau một góc 120°. Vẽ hình chữ nhật bao bên ngoài của vật thể với các chiếu nằm dọc theo các trục đo, các kích thước lần lượt là 60 (chiều dài), 30 (chiều rộng) và 60 (chiều cao) (H3.44a).
- Trên mặt nằm trong $mp(O'x', O'z')$ và mặt song song với $mp(O'x', O'z')$ của hình chữ nhật, vẽ hình chiếu đứng theo đúng các kích thước của vật thể; trên mặt nằm trong $mp(O'y', O'z')$ của hình chữ nhật, vẽ hình chiếu cạnh theo đúng các kích thước của vật thể (H3.44b).
- Dựa vào hình chiếu bằng để xác định được mặt còn lại của vật thể (H.3.44c). Hoàn thành các nét còn thiếu, xoá các nét thua, chỉnh sửa các nét vẽ theo tiêu chuẩn của nét vẽ (H.3.44d).
> *Hình 3.44*

---
*77*

Bước 6. Hoàn thành khung tên, khung bản vẽ để được bản vẽ cuối cùng có dạng như trong Hình 3.45.
> *Hình 3.45*

Luyên tập 7. Lập bản vẽ kĩ thuật của vật thể giá chữ U được biểu diễn trên giấy kẻ ô tam giác đều trong Hình 3.46. Quy ước mỗi cạnh của tam giác đều có chiều dài là 1 cm.
> *Hình 3.46*

## BÀI TẬP

- 3.12. Quan sát một phần bản vẽ được thể hiện trong Hình 3.47 và giải thích vì sao bản vẽ đó không đáp ứng nguyên tắc đầy đủ trong vẽ kĩ thuật.
> *Hình 3.47*

---
*78*

3.13. Đọc bản vẽ kĩ thuật trong Hình 3.46.
> *Hình 3.48*

3.14. Lập bản vẽ kĩ thuật của vật thể giá chữ U được biểu diễn trên giấy kẻ ô tam giác đều trong Hình 3.49. Quy ước mỗi cạnh của tam giác đều có chiều dài là 1 cm.
3.15. Tính thể tích của vật thể được biểu diễn trên giấy kẻ ô tam giác đều trong Hình 3.46. Quy ước mỗi cạnh của tam giác đều có chiều dài là 1 cm.
3.16. Hãy chọn một vật thể đơn giản theo ý thích của mình và lập bản vẽ kĩ thuật cho vật thể đó.
> *Hình 3.49*

---
*79*

## BÀI TẬP CUỐI CHUYÊN ĐỀ 3

- 3.17. Cho hình chữ nhật $ABCD.A'B'C'D'$. Trong cácoorh thought, thought about
- a) Nếu mặt phẳng chiếu đứng song song với mặt phẳng ($ABB'A'$) thì các hình chiếu đứng của $A$ và $D$ trùng nhau.
- b) Nếu mặt phẳng chiếu bằng song song với mặt phẳng ($ABCD$) thì các hình chiếu bằng của $C$ và $C'$ trùng nhau.
- c) Nếu mặt phẳng chiếu cạnh song song với mặt phẳng ($BCC'B'$) thì các hình chiếu cạnh của $A$ và $C$ trùng nhau.
- 3.18. Bản vẽ trong Hình 3.50 có đáp ứng các nguyên tắc cơ bản của vẽ kĩ thuật hay không? Giải thích vì sao.
> *Hình 3.50*

- 3.19. Trong không gian cho điểm $A$ và ba mặt phẳng đối một vuông góc ($P_1$), ($P_2$) và ($P_3$) giao nhau tại $O$. Gọi $A_1, A_2, A_3$ lần lượt là hình chiếu vuông góc của $A$ trên các mặt phẳng ($P_1$), ($P_2$) và ($P_3$). Gọi $M, N, P$ lần lượt là chân đường vuông góc hạ từ $A$ xuống các giao tuyến của ($P_1$) và ($P_2$), ($P_2$) và ($P_3$), ($P_3$) và ($P_1$).
- a) Chứng minh $OA^2 = OM^2 + ON^2 + OP^2$.
- b) Áp dụng ý a để chứng minh $OA = \sqrt{\frac{OA_1^2 + OA_2^2 + OA_3^2}{2}}$.
Sử dụng kết quả trên để tính độ dài của một đoạn thẳng mà ba hình chiếu có độ dài lần lượt là 1 cm, 2 cm và 3 cm.
- 3.20. Bạn Long nói rằng khi vẽ hình chiếu trục đo thì các hệ số biến dạng luôn nhỏ hơn hoặc bằng 1. Bạn Long nói đúng hay sai? Vì sao?
- 3.21. Hình 3.51 thể hiện hình chiếu đứng và hình chiếu bằng của một đoạn thẳng $AB$ trong không gian.
- a) Xác định hình chiếu cạnh $A_3B_3$ của đoạn thẳng đó.
- b) Biết $A_1B_1 = 10$ cm và $A_2B_2 = 6$ cm, tính độ dài của $A_3B_3$.
> *Hình 3.51*

---
*80*

- 3.22. Sử dụng thức đo góc nếu cần thiết, hãy cho biết hình nào trong Hình 3.52 là hình chiếu trục đo vuông góc đều.
> *Hình 3.52*

- 3.23. Bản vẽ ở Hình 3.53 mô tả vật thể nào trong thực tế? Cho biết hình nào là hình chiếu vuông góc, hình nào là hình chiếu trục đo của vật thể đó.
> *a)*

> *b)*

> *c)*

> *d)*

> *Hình 3.53*

- 3.24. Một vật thể được biểu diễn trên giấy kẻ ô tam giác đều như trong Hình 3.54. Quy ước chiếu dài mỗi cạnh của tam giác đều là 10 mm, hãy lập bản vẽ kĩ thuật của vật thể đó và tính thể tích của nó.
> *Hình 3.54*

---
*81*

## BẢNG TRA CỨU THUẬT NGỮ

- A Ảnh của một điểm 6 Ảnh của một hình 7
- B.Bài toán người đưa thư 47 Bài toán tìm đường đi ngắn nhất 47 Bộc của đỉnh 37
- C. Cạnh 35 Cầu 39 Chu trình 38 Chu trình đơn giản 38 Chu trình Euler 41 Chu trình Hamilton 43 Chu trình sơ cấp 38
- Đ. Đa đồ thị 36 Đỉnh 35 Đỉnh cô lập 37 Đỉnh treo 37 Định lí bắt tay 37 Định lí Dirac 43 Định lí Euler 42 Định lí Ore 43 Đồ thị 35 Đồ thị có trọng số 46 Đồ thị con 39 Đồ thị đầy đủ 37 Đơn đồ thị 36 Đường đi 38 Đường đi đơn giản 38 Đường đi Euler 41 Đường đi Hamilton 43 Đường đi sơ cấp 38
- G Góc quay 16
- H Hai hình bằng nhau 21 Hai hình đồng dạng 31 Hệ số biến dạng 61 Hình chiếu đứng 55 Hình chiếu bằng 55 Hình chiếu cạnh 55 Hình chiếu trục đo 60 Hình chiếu trục đo vuông góc đều 63
- K Khuyên 35
- P. Phép biến hình 6 Phép dời hình 21 Phép đối xứng tâm 18 Phép đối xứng trục 12 Phép đồng dạng 30 Phép đồng nhất 6 Phép quay 16 Phép tịnh tiến 9 Phép vị tự 27
- T. Mệnh of the mệnh 27 Tâm đối xứng 18 Tâm quay 16 Tỉ số của phép vị tự 27 Tỉ số đồng dạng 30 Thành phần liên thông 39 Trọng số 46
---
*82*

## BẢNG GIẢI THÍCH THUẬT NGỮ

<table><thead><tr><td>Thuật ngữ</td><td>Giải thích</td></tr></thead><tbody><tr><td>Bài toán người đưa thư (trong Lí thuyết đồ thị)</td><td>Bài toán tìm chu trình ngắn nhất đi qua tất cả các cạnh của một đồ thị cho trước</td></tr><tr><td>Bài toán tìm đường đi tối ưu (trong Lí thuyết đồ thị)</td><td>Bài toán tìm đường đi từ đỉnh A đến đỉnh L trong một đồ thị có trọng số sao cho tổng các trọng số trên các cạnh của đường đi là nhỏ nhất</td></tr><tr><td>Chu trình</td><td>Một đường đi khép kín, tức là đường đi có đâu đường trùng với cuối đường</td></tr><tr><td>Chu trình Euler</td><td>Một chu trình đơn giản chứa mọi cạnh của đồ thị</td></tr><tr><td>Chu trình Hamilton</td><td>Một chu trình sơ cấp chứa mọi đỉnh của đồ thị</td></tr><tr><td>Đồ thị</td><td>Tập hợp hữu hạn các điểm (gọi là các đỉnh của đồ thị) cùng với tập hợp các đoạn đường cong hay thẳng (gọi là cạnh của đồ thị) có đâu mút tại các đỉnh của đồ thị.</td></tr><tr><td>Đồ thị có trọng số</td><td>Đồ thị liên thông và mỗi cạnh được gắn với một số không âm, gọi là trọng số của cạnh đó</td></tr><tr><td>Đơn đồ thị</td><td>Một đồ thị không có khuyến, trong đó hai đỉnh được nối bằng nhiều nhất một cạnh.</td></tr><tr><td>Đường đi</td><td>Một dãy cạnh nối tiếp, nối hai đỉnh nào đó của đồ thị</td></tr><tr><td>Hai đỉnh kề nhau</td><td>Hai đỉnh của đồ thị được nối với nhau bằng một cạnh</td></tr><tr><td>Hai đỉnh liên thông</td><td>Hai đỉnh của một đồ thị gọi là liên thông nếu có một đường đi nối chúng.</td></tr><tr><td>Hai hình bằng nhau</td><td>Nếu có một phép dời hình, biến hình này thành hình kia.</td></tr><tr><td>Hai hình đồng dạng</td><td>Nếu có một phép đồng dạng, biến hình này thành hình kia.</td></tr></tbody></table>
---
*83*

Nhà xuất bản Giáo dục Việt Nam xin trân trọng cảm ơn các tác giả có tác phẩm, tư liệu được sử dụng, trích dẫn trong cuốn sách này.
## Chịu trách nhiệm xuất bản:

Chủ tịch Hội đồng Thành viên NGUYỄN ĐỨC THÁI Tổng Giám đốc HOÀNG LÊ BÁCH
## Chịu trách nhiệm nội dung:

Tổng biên tập PHẠM VĨNH THÁI
Biên tập nội dung: HOÀNG VIỆT – ĐĂNG THỊ MINH THU
Biên tập mĩ thuật: NGUYỄN BÍCH LA
Thiết kế sách: NGUYỄN ĐÌNH HƯƠNG
Trình bày bìa: NGUYỄN BÍCH LA
Minh hoạ: BÙI VIỆT DUY
Sửa bản in: NGUYỄN DUY LONG
Chế bản: CÔNG TY CỔ PHẦN MĨ THUẬT VÀ TRUYỀN THÔNG
## Bản quyền thuộc Nhà xuất bản Giáo dục Việt Nam.

Tất cả các phần của nội dung cuốn sách này đều không được sao chép, lưu trữ, chuyển thể dưới bất kì hình thức nào khi chưa có sự cho phép bằng văn bản của Nhà xuất bản Giáo dục Việt Nam.
## CHUYÊN ĐỀ HỌC TẬP TOÁN 11

Mã số: ...
In ... bản, (QĐ ...) cao 19 x 26,5 cm.
Đơn vị in: ...
Địa chỉ: ...
Số ĐKXB: .../CXBIPH/.../GD
Số QĐXB: .../QĐ - GD - HN ngày ... tháng ... năm ....
In xong và nộp lưu chiếu tháng ... năm 20...
Mã số ISBN: ...
HUÂN CHƯƠNG HỐ CHÍ MINH
## BỘ SÁCH GIÁO KHOA LỚP 11 – KẾT NỐI TRI THỨC VỚI CUỘC SỐNG

- 1. Ngữ văn 11, tập một
- 2. Ngữ văn 11, tập hai
- 3. Chuyên đề học tập Ngữ văn 11
- 4. Toán 11, tập một
- 5. Toán 11, tập hai
- 6. Chuyên đề học tập Toán 11
- 7. Lịch sử 11
- 8. Chuyên đề học tập Lịch sử 11
- 9. Diịa lí 11
- 10. Chuyên đề học tập Diịa lí 11
- 11. Giáo dục Kinh tế và Pháp luật 11
- 12. Chuyên đề học tập Giáo dục Kinh tế và Pháp luật 11
- 13. Vật lí 11
- 14. Chuyên đề học tập Vật lí 11
- 15. Hoá học 11
- 16. Chuyên đề học tập Hoá học 11
- 17. Sinh học 11
- 18. Chuyên đề học tập Sinh học 11
- 19. Công nghệ 11 – Công nghệ cơ khí
- 20. Chuyên đề học tập Công nghệ 11 – Công nghệ cơ khí
- 21. Công nghệ 11 – Công nghệ chăn nuôi
- 22. Chuyên đề học tập Công nghệ 11 – Công nghệ chăn nuôi
- 23. Tin học 11 – Định hướng Khoa học máy tính
- 24. Tin học 11 – Định hướng Tin học ứng dụng
- 25. Chuyên đề học tập Tin học 11 – Định hướng Tin học ứng dụng
- 26. Chuyên đề học tập Tin học 11 – Định hướng Khoa học máy tính
- 27. Mĩ thuật 11 – thiết kế mĩ thuật đa phương tiện
- 28. Mĩ thuật 11 – thiết kế đồ hoạ
- 29. Mĩ thuật 11 – thiết kế thời trang
- 30. Mĩ thuật 11 – thiết kế mĩ thuật sân khấu, điện ảnh
- 31. Mĩ thuật 11 – Lí luận và lịch sử mĩ thuật
- 32. Mĩ thuật 11 – Điều black
- 33. Mĩ thuật 11 – Kiến trúc
- 34. Mĩ thuật 11 – Hội hoạ
- 35. Mĩ thuật 11 – Đồ hoạ (tranh in)
- 36. Mĩ thuật 11 – thiết kế công nghiệp
- 37. Chuyên đề học tập Mĩ thuật 11
- 38. Âm 11
- 39. Chuyên đề học tập Âm 11
- 40. Hoạt động trải nghiệm, hướng nghiệp 11
- 41. Giáo dục thể chất 11 – Bóng chuyển
- 42. Giáo dục thể chất 11 – Bóng đá
- 43. Giáo dục thể chất 11 – Cầu lông
- 44. Giáo dục thể chất 11 – Bóng rổ
- 45. Giáo dục quốc phòng và an ninh 11
- 46. Tiếng Anh 11 – Global Success – Sách học sinh
## Các đơn vị đâu mối phát hành

- **Miền Bắc:** CTCP Đầu tư và Phát triển Giáo dục Hà Nội CTCP Sách và thiết bị Giáo dục
- **Miền Trung:** CTCP Đầu tư và Phát triển Giáo dục Đà Nẵng CTCP Sách và thiết bị Giáo dục
- **Miền Nam:** CTCP Đầu tư và Phát triển Giáo dục Phương Nam CTCP Sách và thiết bị Giáo dục CTCP Sách và thiết bị Giáo dục Cửu Long
- **Sách điện tử:** http://hanhtrangso.nxbgd.vn
Kích hoạt để mở học liệu điện tử: Cáo lớp nhũ trên tem để nhận mã số. Truy cập http://hanhtrangso.nxbgd.vn và nhập mã số tại biểu tượng chìa khoá.
Giá: ... đ
