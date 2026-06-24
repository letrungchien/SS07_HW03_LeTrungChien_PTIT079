# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Refinement Chain – Clean Code)

# 1. Phân tích các lỗi vi phạm Clean Code

Đoạn mã ban đầu vi phạm nhiều nguyên tắc Clean Code và thiết kế hướng đối tượng.

---

## 1.1 Tên biến không có ý nghĩa

```java
String l;
double t;
BufferedReader r;
PrintWriter w;
String[] p;
```

Các tên biến:

* l
* t
* r
* w
* p

không mô tả ý nghĩa dữ liệu.

---

## 1.2 Vi phạm SRP (Single Responsibility Principle)

Phương thức:

```java
gen(String f, String out)
```

đang thực hiện quá nhiều nhiệm vụ:

1. Đọc file.
2. Phân tích dữ liệu.
3. Tính tổng tiền.
4. Lọc đơn hàng.
5. Ghi báo cáo.
6. In thông báo.

Một phương thức chỉ nên có một trách nhiệm.

---

## 1.3 Xử lý ngoại lệ kém

```java
throws Exception
```

Quá tổng quát.

Không xử lý:

* IOException
* NumberFormatException

Một dòng dữ liệu lỗi có thể làm sập toàn bộ chương trình.

---

## 1.4 Không kiểm tra dữ liệu

Không kiểm tra:

* null
* dòng rỗng
* số cột thiếu

Dễ gây:

```text
ArrayIndexOutOfBoundsException
```

---

## 1.5 Không có Logging

```java
System.out.println(...)
```

Không phù hợp môi trường doanh nghiệp.

---

## 1.6 Hardcode xử lý

Mọi tham số nằm cố định trong mã nguồn.

Khó bảo trì và mở rộng.

---

# 2. Vòng 1 – Robustness Prompt

```text
Hãy đóng vai trò Java Code Reviewer.

Refactor mã nguồn hiện tại theo các yêu cầu:

1. Kiểm tra null và chuỗi rỗng.
2. Xử lý IOException.
3. Xử lý NumberFormatException.
4. Nếu một dòng dữ liệu lỗi thì bỏ qua dòng đó.
5. Không làm dừng toàn bộ chương trình.
6. Sử dụng try-with-resources.
7. Giữ nguyên chức năng hiện tại.
```

---

# 3. Vòng 2 – Clean Code & SRP Prompt

```text
Tiếp tục refactor mã nguồn.

Yêu cầu:

1. Áp dụng nguyên tắc Single Responsibility Principle.
2. Tách riêng:
   - Đọc file.
   - Xử lý dữ liệu.
   - Ghi báo cáo.
3. Đổi tên biến theo CamelCase.
4. Viết các phương thức ngắn.
5. Tăng khả năng bảo trì và kiểm thử.
```

---

# 4. Vòng 3 – Logging & Context Tuning Prompt

```text
Tiếp tục tối ưu mã nguồn theo chuẩn doanh nghiệp.

Yêu cầu:

1. Sử dụng Lombok.
2. Tích hợp @Slf4j.
3. Thay thế System.out.println bằng log.info().
4. Ghi log khi:
   - Bắt đầu xử lý.
   - Bỏ qua dòng lỗi.
   - Hoàn thành báo cáo.
5. Không hardcode tham số.
6. Truyền dữ liệu thông qua tham số.
7. Sinh mã hoàn chỉnh cuối cùng.
```

---

# 5. Lớp Order

```java
public class Order {

    private final String orderId;
    private final double amount;

    public Order(String orderId, double amount) {
        this.orderId = orderId;
        this.amount = amount;
    }

    public String getOrderId() {
        return orderId;
    }

    public double getAmount() {
        return amount;
    }
}
```

---

# 6. File Reader Service

```java
import lombok.extern.slf4j.Slf4j;

import java.io.*;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class OrderFileReader {

    public List<Order> readOrders(String inputFile)
            throws IOException {

        List<Order> orders = new ArrayList<>();

        try (BufferedReader reader =
                     new BufferedReader(
                             new FileReader(inputFile))) {

            String line;

            while ((line = reader.readLine()) != null) {

                if (line.isBlank()) {
                    continue;
                }

                try {

                    String[] parts = line.split(",");

                    if (parts.length < 3) {
                        log.warn("Invalid line: {}", line);
                        continue;
                    }

                    String status = parts[2];

                    if ("COMPLETED".equals(status)) {

                        double amount =
                                Double.parseDouble(parts[1]);

                        if (amount > 100) {

                            orders.add(
                                    new Order(
                                            parts[0],
                                            amount));
                        }
                    }

                } catch (NumberFormatException ex) {
                    log.warn(
                            "Invalid amount: {}",
                            line);
                }
            }
        }

        return orders;
    }
}
```

---

# 7. Report Writer

```java
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.List;

public class ReportWriter {

    public void writeReport(
            String outputFile,
            double totalAmount,
            List<Order> orders)
            throws IOException {

        try (PrintWriter writer =
                     new PrintWriter(
                             new FileWriter(outputFile))) {

            writer.println("Total: " + totalAmount);

            for (Order order : orders) {
                writer.println(
                        "Order ID: "
                        + order.getOrderId());
            }
        }
    }
}
```

---

# 8. ReportGenerator sau tối ưu

```java
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.util.List;

@Slf4j
public class ReportGenerator {

    private final OrderFileReader fileReader;
    private final ReportWriter reportWriter;

    public ReportGenerator(
            OrderFileReader fileReader,
            ReportWriter reportWriter) {

        this.fileReader = fileReader;
        this.reportWriter = reportWriter;
    }

    public void generateReport(
            String inputFile,
            String outputFile) {

        try {

            log.info(
                    "Start processing {}",
                    inputFile);

            List<Order> orders =
                    fileReader.readOrders(inputFile);

            double totalAmount =
                    orders.stream()
                          .mapToDouble(
                                  Order::getAmount)
                          .sum();

            reportWriter.writeReport(
                    outputFile,
                    totalAmount,
                    orders);

            log.info(
                    "Report generated successfully.");

        } catch (IOException ex) {

            log.error(
                    "File processing error",
                    ex);
        }
    }
}
```

---

# 9. Kết quả đạt được

| Tiêu chí           | Trước   | Sau     |
| ------------------ | ------- | ------- |
| SRP                | Vi phạm | Đạt     |
| Naming             | Kém     | Rõ ràng |
| Logging            | Không   | Có      |
| Exception Handling | Kém     | Tốt     |
| Try-with-resources | Không   | Có      |
| Encapsulation      | Thấp    | Tốt     |
| Bảo trì            | Khó     | Dễ      |
| Kiểm thử           | Khó     | Dễ      |

---

