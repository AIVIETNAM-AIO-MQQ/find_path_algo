# So sánh các thuật toán tìm đường đi

Notebook này triển khai và so sánh ba thuật toán tìm đường đi phổ biến: BFS, Dijkstra và A*. Việc so sánh tập trung vào hiệu suất của chúng trong việc tìm đường đi giữa điểm bắt đầu và điểm đích trên Grid map có chướng ngại vật và không trọng số.

## Tổng quan dự án

Mục tiêu của dự án này là:

1. Triển khai các thuật toán tìm đường đi BFS, Dijkstra và A*.

2. Tạo một lớp `GridMap` để biểu diễn môi trường có chướng ngại vật.

3. Trực quan hóa các đường đi được tìm thấy bởi mỗi thuật toán.

4. So sánh độ dài đường đi, số ô đã đi qua và chi phí đường đi cho mỗi thuật toán.

## Các thuật toán đã triển khai

- **BFS**

- **Dijkstra**

- **A***

## Biểu diễn bản đồ lưới

Class `GridMap` biểu diễn môi trường, bao gồm:

- Xác định kích thước lưới (chiều rộng, chiều cao).

- Đặt chướng ngại vật tại các tọa độ cụ thể. - Kiểm tra xem một ô có trống hay là chướng ngại vật.

- Tìm các ô lân cận hợp lệ cho một ô nhất định.

## Cách chạy

1. **Thực thi tất cả các ô theo thứ tự**.

2. Hàm `create_test_map()` định nghĩa một lưới 100x100 với 500 chướng ngại vật ngẫu nhiên. Điểm bắt đầu là `(0,0)` và điểm đích là `(90,99)`.

3. Hàm `compare_algorithms()` sẽ:

- Chạy thuật toán BFS, Dijkstra và A* trên lưới đã tạo.

- In độ dài đường đi, số ô đã đi qua và chi phí đường đi cho mỗi thuật toán.

- Tạo hình ảnh tĩnh cho các đường đi được tìm thấy bởi mỗi thuật toán.

- Xác định thuật toán đã đi qua nhiều ô nhất (cho thấy phạm vi tìm kiếm rộng nhất).

## Kết quả đầu ra

Kết quả đầu ra sẽ bao gồm:

- So sánh bằng văn bản hiệu suất của BFS, Dijkstra và A* (độ dài đường đi, số ô đã đi qua, chi phí).

- Biểu đồ tĩnh trực quan hóa các đường đi được tìm thấy bởi mỗi thuật toán trên lưới.