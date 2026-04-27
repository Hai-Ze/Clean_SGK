# Bai 12 TÍCH PHÂN

================================================================================

b) Tổng chi phí sau 5 năm là
$$
C = 5\,000 \left( 25 + 3 \int_{0}^{5} t^{\frac{1}{4}} dt \right) = 5\,000 \left( 25 + 3 \cdot \frac{t^{\frac{5}{4}}}{\frac{5}{4}} \bigg|_{0}^{5} \right) \approx 214\,720,93.
$$

c) Tổng chi phí sau 10 năm là
$$
C = 5\,000 \left( 25 + 3 \int_{0}^{10} t^{\frac{1}{4}} dt \right) = 5\,000 \left( 25 + 3 \cdot \frac{t^{\frac{5}{4}}}{\frac{5}{4}} \bigg|_{0}^{10} \right) \approx 338\,393,53.
$$

4.20. a) Quăng đường vật đi được trong $T$ giây đâu tiên là
$$
S = \int_{0}^{T} v(t) dt = \int_{0}^{T} 9,8t \, dt \, (\text{m}).
$$

b) Quăng đường vật đi được trong 5 giây đâu tiên là
$$
S = \int_{0}^{5} v(t) dt = \int_{0}^{5} 9,8t \, dt = 4,9t^{2} \bigg|_{0}^{5} = 122,5 \, (\text{m}).
$$

## BÀI 13

## ỨNG DỤNG HÌNH HỌC CỦA TÍCH PHÂN

4.21. a) Diện tích cần tính là
$$
\begin{aligned} S &= \int_{0}^{5} |x^2 - 4| \, dx = \int_{0}^{2} |x^2 - 4| \, dx + \int_{2}^{5} |x^2 - 4| \, dx \\ &= \int_{0}^{2} (4 - x^2) \, dx + \int_{2}^{5} (x^2 - 4) \, dx \\ &= \left( 4x - \frac{x^3}{3} \right) \bigg|_{0}^{2} + \left( \frac{x^3}{3} - 4x \right) \bigg|_{2}^{5} = \frac{97}{3}. \end{aligned}
$$

b) Diện tích cần tính là
$$
\begin{aligned} S &= \int_{0}^{2} |-x^2 + 9 - (2x + 1)| \, dx = \int_{0}^{2} |-x^2 - 2x + 8| \, dx \\ &= \int_{0}^{2} (-x^2 - 2x + 8) \, dx = \left( -\frac{x^3}{3} - x^2 + 8x \right) \bigg|_{0}^{2} = \frac{28}{3}. \end{aligned}
$$

---
*72*

4.22. a) Do $(x-1)^3 \ge x-1, \forall x \in [0; 1]$, nên diện tích cần tính là
$$
\begin{aligned} S &= \int_{0}^{1} |(x-1)^3 - (x-1)| \, dx = \int_{0}^{1} [(x-1)^3 - (x-1)] \, dx \\ &= \int_{0}^{1} (x^3 - 3x^2 + 2x) \, dx = \left( \frac{x^4}{4} - x^3 + x^2 \right) \Big|_{0}^{1} = \frac{1}{4}. \end{aligned}
$$

b) Ta có:
$$
x^3 + 2x^2 - 3x - x^2 - 3x = x^3 + x^2 - 6x = x(x-2)(x+3) \ge 0, \forall x \in [-3; 0].
$$

Vậy diện tích cần tính là
$$
\begin{aligned} S &= \int_{-3}^{0} |x^3 + 2x^2 - 3x - x^2 - 3x| \, dx = \int_{-3}^{0} |x^3 + x^2 - 6x| \, dx \\ &= \int_{-3}^{0} (x^3 + x^2 - 6x) \, dx = \left( \frac{x^4}{4} + \frac{x^3}{3} - 3x^2 \right) \Big|_{-3}^{0} = \frac{63}{4}. \end{aligned}
$$

4.23. a) Vì $e^x \ge 1 \ge \sqrt{x}, \forall x \in [0; 1]$, nên diện tích cần tính là
$$
S = \int_{0}^{1} |e^x - \sqrt{x}| \, dx = \int_{0}^{1} (e^x - \sqrt{x}) \, dx = \left( e^x - \frac{2}{3} x^{\frac{3}{2}} \right) \Big|_{0}^{1} = e - \frac{5}{3}.
$$

b) Vì $\cos x \ge \frac{1}{2}, \forall x \in [0; \frac{\pi}{3}]$, nên diện tích cần tính là
$$
S = \int_{0}^{\frac{\pi}{3}} \left| \cos x - \frac{1}{2} \right| \, dx = \int_{0}^{\frac{\pi}{3}} \left( \cos x - \frac{1}{2} \right) \, dx = \left( \sin x - \frac{1}{2} x \right) \Big|_{0}^{\frac{\pi}{3}} = \frac{\sqrt{3}}{2} - \frac{\pi}{6}.
$$

4.24. a) Thể tích cần tính là
$$
V = \pi \int_{1}^{4} (2\sqrt{x})^2 \, dx = \pi \int_{1}^{4} 4x \, dx = \pi 2x^2 \Big|_{1}^{4} = 30\pi.
$$

b) (H.4.10)
Nhận xét: Đồ thị hàm số $y = 4x$ nằm phía trên đồ thị hàm số $y = x^3$ so với trục hoành, với $x \in [0; 2]$.
Thể tích khối tròn xoay sinh ra khi quay hình phẳng giới hạn bởi các đường $y = 4x, y = 0, x = 0, x = 2$ quanh trục Ox là
> *Hình 4.10*

---
*73*

$$
V_1 = \pi \int_{0}^{2} (4x)^2 dx = \pi \int_{0}^{2} 16x^2 dx = \frac{128\pi}{3}.
$$

Thể tích khối tròn xoay sinh ra khi quay hình phẳng giới hạn bởi các đường $y = x^3$, $y = 0$, $x = 0$, $x = 2$ quanh trục Ox là
$$
V_2 = \pi \int_{0}^{2} (x^3)^2 dx = \pi \int_{0}^{2} x^6 dx = \frac{128\pi}{7}.
$$

Thể tích cần tính là
$$
V = V_1 - V_2 = \frac{512\pi}{21}.
$$

## 4.25. a) (H.4.11)

Nhận xét: Đồ thị hàm số $y = \sqrt{x}$ nằm phía trên đồ thị hàm số $y = \frac{x^2}{8}$ so với trục hoành, với $x \in [0; 4]$.
> *Hình 4.11*

Diện tích cần tính là
$$
S = \int_{0}^{4} \left| \sqrt{x} - \frac{x^2}{8} \right| dx = \int_{0}^{4} \left( \sqrt{x} - \frac{x^2}{8} \right) dx = \left( \frac{2}{3} x^{\frac{3}{2}} - \frac{x^3}{24} \right) \Big|_{0}^{4} = \frac{8}{3}.
$$

b) Thể tích khối tròn xoay sinh ra khi quay hình phẳng giới hạn bởi các đường $y = \sqrt{x}$, $y = 0$, $x = 0$, $x = 4$ quanh trục Ox là
$$
V_1 = \pi \int_{0}^{4} (\sqrt{x})^2 dx = \pi \int_{0}^{4} x dx = 8\pi.
$$

---
*74*

