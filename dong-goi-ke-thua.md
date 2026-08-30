# CHỦ ĐỀ: SỰ ĐÓNG GÓI VÀ SỰ KẾ THỪA TRONG LẬP TRÌNH HƯỚNG ĐỐI TƯỢNG (C++)

## 1. Sự đóng gói (Encapsulation)

### 1.1. Định nghĩa và Vai trò của Sự đóng gói
Trong lập trình hướng đối tượng, **sự đóng gói (Encapsulation)** là một trong những đặc trưng cốt lõi nhất. Sự đóng gói mang lại các khả năng bảo mật và quản lý mã nguồn mạnh mẽ bao gồm:
*   **Che giấu sự cài đặt chi tiết:** Cho phép che giấu toàn bộ sự cài đặt chi tiết bên trong của các phương thức. Chương trình bên ngoài chỉ cần sử dụng phương thức mà không cần biết nó hoạt động chi tiết ra sao bên trong.
*   **Che giấu dữ liệu bên trong:** Cho phép che giấu các thuộc tính dữ liệu bên trong của đối tượng, ngăn chặn các truy cập hoặc chỉnh sửa trực tiếp trái phép từ bên ngoài.
*   **Hạn chế sửa đổi mã nguồn:** Nhờ việc cô lập dữ liệu và chi tiết cài đặt, sự đóng gói giúp hạn chế tối đa việc phải sửa lại mã chương trình của hệ thống khi có sự thay đổi cấu trúc bên trong của một lớp.

---

### 1.2. Hiện thực hóa qua thành phần Private và Public
Để thực hiện tính đóng gói, ngôn ngữ C++ cung cấp các từ khóa quy định phạm vi truy nhập (quy định mặc định là `private` nếu không khai báo cụ thể).

#### a. Thành phần Private (Khu vực riêng tư)
*   **Khái niệm:** Là khu vực dành riêng cho lớp, hoàn toàn không chia sẻ với bất kỳ lớp hay chương trình nào khác từ bên ngoài. Thành phần private chỉ cho phép truy nhập trong phạm vi nội bộ của lớp (trong thân các phương thức của lớp đó).
*   **Các thành phần thường đặt trong vùng private:**
    *   Tất cả các thuộc tính dữ liệu của lớp (để bảo vệ dữ liệu khỏi sự can thiệp trực tiếp từ bên ngoài).
    *   Các phương thức trung gian, đóng vai trò như các bước tính toán đệm hoặc bổ trợ cho các phương thức khác hoạt động.

#### b. Thành phần Public (Khu vực công cộng)
*   **Khái niệm:** Là khu vực mà lớp có thể chia sẻ công khai với tất cả các chương trình và đối tượng bên ngoài. Các thành phần này có thể truy nhập được từ cả bên trong lẫn bên ngoài lớp.
*   **Các thành phần thường đặt trong vùng public:**
    *   Các phương thức nhập/xem (thường gọi là các hàm `set/get`) để cho phép bên ngoài tương tác với thuộc tính dữ liệu một cách có kiểm soát.
    *   Các phương thức cung cấp chức năng hoạt động, thể hiện cách cư xử và chức năng của các đối tượng lớp đối với môi trường bên ngoài.

---

## 2. Sự kế thừa (Inheritance)

### 2.1. Khái niệm cơ bản
**Sự kế thừa (Inheritance)** là cơ chế cho phép chúng ta tạo dựng một lớp mới dựa trên một lớp đã có từ trước:
*   **Lớp cơ sở (Base class):** Lớp đã có sẵn, được dùng để xây dựng lớp mới.
*   **Lớp dẫn xuất (Derived class):** Lớp mới được tạo ra.
*   **Đặc điểm:** Lớp dẫn xuất ngoài việc định nghĩa thêm các thành phần riêng biệt của mình, còn được tự động thừa kế tất cả các thành phần (thuộc tính và phương thức) của các lớp cơ sở có liên quan.

---

### 2.2. Cách xây dựng lớp dẫn xuất trong C++
Cú pháp cơ bản để xây dựng lớp dẫn xuất từ một lớp cơ sở trong C++:

```cpp
class tên_lớp_dẫn_xuất : public tên_lớp_cơ_sở {
    // Khai báo các thành phần dữ liệu và phương thức riêng của lớp dẫn xuất
};
