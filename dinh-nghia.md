# CHỦ ĐỀ: ĐỐI TƯỢNG, LỚP ĐỐI TƯỢNG VÀ SỰ TRỪU TƯỢNG HÓA

## 1. Đối tượng (Object)

### 1.1. Định nghĩa
Trong lập trình hướng đối tượng, **đối tượng (Object)** được hiểu là các thực thể trong hệ thống hoạt động khi chương trình đang chạy.

*   **Ví dụ thực tế:** Một chiếc xe nhãn hiệu “Ford”, màu trắng, giá 5000$ là một đối tượng cụ thể tồn tại trong hệ thống.

### 1.2. Ba yếu tố xác định một đối tượng
Mỗi đối tượng luôn được xác định rõ ràng thông qua ba yếu tố cốt lõi:
1.  **Định danh (Identity):** Tên gọi hoặc cách thức để hệ thống phân biệt đối tượng này với đối tượng khác.
2.  **Trạng thái (State):** Tập hợp các giá trị của các thuộc tính hiện có của đối tượng (ví dụ: màu sắc là "trắng", giá là "5000$").
3.  **Hoạt động (Behavior):** Các hành động, hành vi mà đối tượng đó có thể thực hiện hoặc chịu tác động khi chương trình vận hành.

---

## 2. Lớp đối tượng (Class)

### 2.1. Định nghĩa và Bản chất
*   **Lớp đối tượng (Class)** là một khái niệm trừu tượng, được dùng để chỉ một tập hợp các đối tượng có mặt trong hệ thống.
    *   *Ví dụ:* “Xe hơi” là một lớp đối tượng dùng để chỉ chung tất cả các loại xe hơi có trong cửa hàng.
*   **Mối liên hệ giữa Lớp và Đối tượng:**
    *   Lớp là sự trừu tượng hóa của các đối tượng. Ngược lại, đối tượng là một thể hiện cụ thể, có thực và tồn tại trong hệ thống của lớp đó.
    *   Một lớp đóng vai trò là một "nguyên mẫu" (prototype) để từ đó sinh ra các đối tượng.
    *   Tất cả các đối tượng thuộc về cùng một lớp sẽ có chung các thuộc tính và các phương thức.
    *   Thuộc tính của lớp tương ứng với thuộc tính của đối tượng; phương thức của lớp tương ứng với các hành động của đối tượng.

### 2.2. Các khả năng cấu trúc của một Lớp
Mỗi lớp khi được thiết kế trong chương trình C++ có thể sở hữu một trong các khả năng cấu trúc sau:
*   Hoặc chỉ có thuộc tính dữ liệu mà không định nghĩa phương thức hoạt động.
*   Hoặc chỉ định nghĩa phương thức hoạt động mà không chứa thuộc tính dữ liệu.
*   Hoặc chứa cả thuộc tính và phương thức (đây là trường hợp phổ biến nhất trong lập trình thực tế).
*   Đặc biệt là **lớp trừu tượng (Abstract class)**: Đây là lớp đặc biệt không có đối tượng tương ứng trực tiếp dưới máy.

---
## 3. Trừu tượng hóa đối tượng (Abstraction)

Để xây dựng một lớp đối tượng từ thế giới thực vào chương trình, lập trình viên cần thực hiện quá trình trừu tượng hóa theo hai hướng tiếp cận:

### 3.1. Trừu tượng hóa đối tượng theo chức năng
Là quá trình mô hình hóa phương thức (hành vi) của lớp dựa trên các hành động thực tế của các đối tượng.

*   **Các bước tiến hành:**
    1.  Tập hợp tất cả các hành động có thể có của các đối tượng thực tế.
    2.  Nhóm các đối tượng có các hoạt động tương tự nhau lại.
    3.  Đề xuất một lớp tương ứng cho mỗi nhóm đối tượng này.
    4.  Cấu thành các phương thức của lớp từ chính các hành động chung của nhóm đối tượng đó.
*   **Ví dụ minh họa:** Mỗi chiếc ô tô thực tế là một đối tượng, chúng đều có chung các hành động cơ bản: *Có thể khởi động máy, có thể chạy, có thể dừng lại, có thể tắt máy*. Các hành động chung này sẽ được chuyển hóa thành các phương thức của lớp `XeHoi`. 
    *   *(Bên cạnh đó, một số ít xe cá biệt có thể có thêm hành động như: tự động bật/giấu đèn pha, phát tín hiệu báo động...)*

### 3.2. Trừu tượng hóa đối tượng theo dữ liệu
Là quá trình mô hình hóa các thuộc tính (dữ liệu thành viên) của lớp dựa trên các đặc điểm, thuộc tính vật lý của các đối tượng tương ứng.

*   **Ví dụ minh họa:** Mỗi chiếc ô tô khi đưa vào quản lý trong lớp `XeHoi` đều có chung các thuộc tính vật lý như: *nhãn hiệu, màu sắc, giá bán, công suất động cơ*. Các đặc điểm chung này sẽ được mô hình hóa thành các biến thuộc tính của lớp.
    *   *(Một số dòng xe đặc biệt hơn có thể có thêm các thuộc tính riêng biệt như: dàn nghe nhạc, màn hình xem ti vi, kính chống nắng, kính chống đạn...)*