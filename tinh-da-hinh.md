
# 4. TÍNH ĐA HÌNH VÀ ỨNG DỤNG THỰC TẾ CỦA LẬP TRÌNH HƯỚNG ĐỐI TƯỢNG

## 4.1. Tính đa hình (Polymorphism)

### 4.1.1. Khái niệm

Tính đa hình (Polymorphism) là một trong những đặc trưng quan trọng của lập trình hướng đối tượng (LTHĐT), bên cạnh tính đóng gói, tính kế thừa và tính trừu tượng.

"Đa hình" có thể hiểu đơn giản là: cùng một tên phương thức hoặc cùng một lời gọi nhưng có thể được thực hiện theo những cách khác nhau tùy thuộc vào đối tượng cụ thể.

Trong một hệ thống hướng đối tượng, các lớp có quan hệ kế thừa có thể cùng định nghĩa một phương thức có cùng tên. Khi chương trình gọi phương thức đó thông qua một đối tượng, chương trình sẽ xác định cách thực hiện phù hợp với đối tượng hoặc lớp tương ứng.

Ví dụ, trong hệ thống quản lý phương tiện giao thông, có lớp cơ sở `Vehicle` và các lớp dẫn xuất `Car`, `Motorcycle`, `Bus`.

Các lớp này đều có thể có phương thức:

`run()`

Tuy nhiên, cách thực hiện phương thức `run()` có thể khác nhau:

- `Car` thực hiện `run()` theo cách của ô tô.
- `Motorcycle` thực hiện `run()` theo cách của xe máy.
- `Bus` thực hiện `run()` theo cách của xe buýt.

Như vậy, cùng một lời gọi `run()` nhưng kết quả thực hiện có thể khác nhau tùy thuộc vào đối tượng cụ thể.

---

## 4.2. Ví dụ minh họa về tính đa hình

Giả sử chúng ta xây dựng một hệ thống quản lý phương tiện giao thông.

Ta có lớp cơ sở:

`Vehicle`

và ba lớp dẫn xuất:

- `Car`
- `Motorcycle`
- `Bus`

Các lớp này đều có phương thức `run()`.

Có thể mô hình hóa như sau:

```text
                 Vehicle
                    |
          -----------------------
          |          |          |
         Car    Motorcycle      Bus
          |          |          |
        run()      run()       run()
        4.3. Tính đa hình trong C++

Trong C++, tính đa hình thường được thể hiện thông qua việc ghi đè phương thức (method overriding) và hàm ảo (virtual).

Ví dụ:

#include <iostream>
using namespace std;

class Vehicle {
public:
    virtual void run() {
        cout << "Phuong tien dang chay" << endl;
    }
};

class Car : public Vehicle {
public:
    void run() override {
        cout << "O to dang chay" << endl;
    }
};

class Motorcycle : public Vehicle {
public:
    void run() override {
        cout << "Xe may dang chay" << endl;
    }
};

int main() {
    Vehicle* v1 = new Car();
    Vehicle* v2 = new Motorcycle();

    v1->run();
    v2->run();

    delete v1;
    delete v2;

    return 0;
}
Kết quả:
O to dang chay
Xe may dang chay

Trong ví dụ trên, v1 và v2 đều có kiểu con trỏ là Vehicle*, nhưng:

v1 thực tế trỏ đến đối tượng Car.
v2 thực tế trỏ đến đối tượng Motorcycle.

Khi gọi:

v1->run();

chương trình thực hiện:

Car::run()

Khi gọi:

v2->run();

chương trình thực hiện:

Motorcycle::run()

Đây chính là một ví dụ về đa hình động trong C++.

4.4. Hàm ảo (Virtual Function)
4.4.1. Khái niệm

Hàm ảo là một phương thức được khai báo bằng từ khóa virtual trong lớp cơ sở.

Hàm ảo cho phép lớp dẫn xuất định nghĩa lại phương thức của lớp cơ sở. Khi chương trình gọi phương thức thông qua con trỏ hoặc tham chiếu của lớp cơ sở, chương trình có thể lựa chọn phương thức tương ứng với đối tượng thực tế.

Ví dụ:

class Vehicle {
public:
    virtual void run() {
        cout << "Phuong tien dang chay";
    }
};

Từ khóa:

virtual

cho phép phương thức run() được thực hiện theo lớp thực tế của đối tượng khi sử dụng đa hình động.

4.4.2. Vai trò của hàm ảo

Hàm ảo có vai trò quan trọng trong việc xây dựng các chương trình có cấu trúc lớn.

Hàm ảo giúp:

Thực hiện đa hình động.
Cho phép lớp dẫn xuất thay đổi cách thực hiện phương thức.
Giúp chương trình xử lý nhiều loại đối tượng thông qua cùng một kiểu lớp cơ sở.
Giảm sự phụ thuộc giữa các thành phần trong chương trình.
Giúp chương trình dễ mở rộng và bảo trì.

Ví dụ, thay vì viết riêng chương trình để xử lý:

Car
Motorcycle
Bus

ta có thể xử lý chúng thông qua lớp cơ sở:

Vehicle

và sử dụng tính đa hình để chương trình tự lựa chọn phương thức phù hợp.

4.5. Ý nghĩa của tính đa hình

Tính đa hình có ý nghĩa rất lớn trong thiết kế và xây dựng phần mềm.

4.5.1. Giúp chương trình linh hoạt

Một lời gọi phương thức có thể làm việc với nhiều loại đối tượng khác nhau.

Ví dụ:

Vehicle
   |
   +--- Car
   |
   +--- Motorcycle
   |
   +--- Bus

Chương trình có thể xử lý các đối tượng Car, Motorcycle và Bus thông qua kiểu Vehicle.

4.5.2. Giúp giảm sự phụ thuộc

Khi sử dụng đa hình, chương trình không cần biết quá nhiều chi tiết về từng lớp dẫn xuất.

Ví dụ, chương trình chỉ cần biết rằng:

Vehicle có phương thức run()

Còn cách run() được thực hiện như thế nào sẽ do từng lớp dẫn xuất quyết định.

Điều này giúp các thành phần của chương trình ít phụ thuộc vào nhau hơn.

4.5.3. Dễ mở rộng hệ thống

Giả sử ban đầu hệ thống có:

Vehicle
├── Car
├── Motorcycle
└── Bus

Sau này cần thêm:

Truck

Ta có thể tạo thêm lớp:

Truck : Vehicle

và định nghĩa phương thức run() riêng cho Truck.

Nhờ tính đa hình, phần lớn chương trình hiện có không cần thay đổi.

4.5.4. Dễ bảo trì

Khi mỗi lớp chịu trách nhiệm cho hành vi riêng của mình, việc sửa lỗi hoặc nâng cấp chương trình sẽ dễ dàng hơn.

Ví dụ:

Muốn thay đổi cách ô tô chạy → sửa lớp Car.
Muốn thay đổi cách xe máy chạy → sửa lớp Motorcycle.
Muốn thay đổi cách xe buýt chạy → sửa lớp Bus.

Không cần thay đổi toàn bộ hệ thống.

4.6. Kết hợp tính đa hình với lớp trừu tượng

Tính đa hình có thể kết hợp với lớp trừu tượng để xây dựng những hệ thống có cấu trúc rõ ràng.

Ví dụ:

                  Vehicle
               (Lớp trừu tượng)
                     |
          -----------------------
          |          |          |
         Car    Motorcycle      Bus

Lớp Vehicle có thể chứa những đặc điểm và hành động chung của mọi phương tiện.

Các lớp:

Car
Motorcycle
Bus

sẽ kế thừa từ Vehicle và triển khai những hành động cụ thể.

Ví dụ:

class Vehicle {
public:
    virtual void run() = 0;
};

Phương thức:

virtual void run() = 0;

là một hàm ảo thuần túy.

Các lớp dẫn xuất có thể triển khai phương thức này theo cách riêng:

class Car : public Vehicle {
public:
    void run() override {
        cout << "O to dang chay";
    }
};

và:

class Motorcycle : public Vehicle {
public:
    void run() override {
        cout << "Xe may dang chay";
    }
};

Nhờ đó, cùng một phương thức run() nhưng mỗi loại phương tiện có cách thực hiện riêng.

4.7. Các ứng dụng thực tế của lập trình hướng đối tượng

Lập trình hướng đối tượng được sử dụng rộng rãi trong việc xây dựng các phần mềm và hệ thống có quy mô lớn.

Một trong những cách thiết kế phổ biến là xây dựng các lớp cơ sở chứa những thuộc tính và hành động chung của các thực thể cần quản lý.

Sau đó, từ các lớp cơ sở này phát triển thành các lớp dẫn xuất cụ thể.

Mô hình tổng quát:

                 Lớp cơ sở
                     |
          -----------------------
          |          |          |
       Lớp A       Lớp B       Lớp C
          |          |          |
       Đối tượng   Đối tượng   Đối tượng

Cách thiết kế này giúp hệ thống có cấu trúc rõ ràng và dễ phát triển.

4.8. Ứng dụng trong hệ thống quản lý

LTHĐT được sử dụng nhiều trong các hệ thống quản lý.

Ví dụ: hệ thống quản lý sinh viên.

Có thể xây dựng:

Person
   |
   +--- Student
   |
   +--- Teacher
   |
   +--- Employee

Lớp Person có thể chứa các thuộc tính chung:

Họ tên.
Ngày sinh.
Mã số.
Địa chỉ.

Các lớp dẫn xuất có thể bổ sung những đặc điểm riêng.

Ví dụ:

Student:

Mã sinh viên.
Lớp.
Điểm số.

Teacher:

Mã giảng viên.
Bộ môn.
Chuyên môn.

Nhờ LTHĐT, hệ thống có thể quản lý các loại đối tượng khác nhau một cách có tổ chức.

4.9. Ứng dụng trong phần mềm doanh nghiệp

LTHĐT được sử dụng để xây dựng các phần mềm quản lý doanh nghiệp.

Ví dụ:

Employee
   |
   +--- Manager
   |
   +--- Developer
   |
   +--- Accountant

Lớp cơ sở Employee có thể chứa:

Mã nhân viên.
Họ tên.
Ngày sinh.
Lương.

Các lớp dẫn xuất có thể có thêm những đặc điểm riêng.

Ví dụ:

Manager quản lý nhân viên.
Developer phát triển phần mềm.
Accountant thực hiện công việc kế toán.

Cách thiết kế này giúp hệ thống dễ dàng bổ sung thêm các loại nhân viên mới.

4.10. Ứng dụng trong trò chơi điện tử

LTHĐT cũng được sử dụng trong phát triển game.

Ví dụ:

Character
    |
    +--- Player
    |
    +--- Enemy
    |
    +--- Boss

Các đối tượng đều có thể có những hành động chung như:

Di chuyển.
Tấn công.
Phòng thủ.
Nhận sát thương.

Nhưng mỗi loại nhân vật có cách thực hiện khác nhau.

Ví dụ:

Player.attack()
Enemy.attack()
Boss.attack()

Đây là một ví dụ phù hợp để áp dụng tính kế thừa và đa hình.

4.11. Ứng dụng trong hệ thống bán hàng

Trong hệ thống bán hàng có thể xây dựng:

Product
   |
   +--- Book
   |
   +--- Electronic
   |
   +--- Clothing

Lớp Product chứa những thông tin chung:

Mã sản phẩm.
Tên sản phẩm.
Giá bán.

Các lớp dẫn xuất có thể có những thuộc tính riêng.

Ví dụ:

Book có:

Tác giả.
Nhà xuất bản.

Electronic có:

Thương hiệu.
Thời hạn bảo hành.

Clothing có:

Kích thước.
Chất liệu.

Nhờ đó, hệ thống có thể quản lý nhiều loại sản phẩm khác nhau.

