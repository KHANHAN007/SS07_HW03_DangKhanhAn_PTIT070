# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code

## 1. Phân tích lỗi vi phạm Clean Code của mã nguồn ban đầu

Đoạn code `ReportGenerator` ban đầu có nhiều vấn đề nghiêm trọng về Clean Code và khả năng bảo trì.

Các lỗi chính gồm:

* **Tên phương thức và biến không rõ nghĩa:**
  Phương thức `gen`, biến `f`, `out`, `r`, `l`, `t`, `p`, `temp` không thể hiện rõ mục đích sử dụng. Điều này khiến người đọc khó hiểu code.

* **Vi phạm Single Responsibility Principle:**
  Một phương thức `gen()` đang làm quá nhiều việc: đọc file, parse dữ liệu, lọc đơn hàng, tính tổng tiền, ghi file và in log ra console.

* **Không xử lý lỗi an toàn:**
  Code khai báo `throws Exception` chung chung. Nếu file lỗi, dòng dữ liệu sai định dạng hoặc amount không parse được sang số, chương trình có thể bị dừng.

* **Không kiểm tra dữ liệu đầu vào:**
  Không kiểm tra `f`, `out` null hoặc rỗng. Nếu đường dẫn file không hợp lệ, chương trình sẽ lỗi.

* **Dễ lỗi khi dữ liệu thiếu cột:**
  Code truy cập trực tiếp `p[2]`, `p[1]`, `p[0]`. Nếu dòng CSV thiếu cột, chương trình có thể bị `ArrayIndexOutOfBoundsException`.

* **Dùng `double` cho tiền tệ:**
  Với nghiệp vụ tài chính, `double` có thể gây sai số. Nên dùng `BigDecimal` để tính toán chính xác hơn.

* **Hardcode logic và thông báo:**
  Trạng thái `"COMPLETED"` và ngưỡng `100` được viết trực tiếp trong code, khó thay đổi và khó cấu hình.

* **Không có logging chuẩn:**
  Code dùng `System.out.println()` thay vì logging framework như `Slf4j`, nên khó quản lý log trong môi trường Production.

* **Không dùng try-with-resources:**
  Việc tự gọi `close()` có thể gây rò rỉ tài nguyên nếu exception xảy ra trước khi đóng file.

---

## 2. Prompt vòng 1 - Robustness

```text id="r9jvkv"
Bạn là Senior Java Developer chuyên refactor mã nguồn legacy.

Hãy cải tiến đoạn code ReportGenerator dưới đây theo hướng Robustness.

Yêu cầu:
- Kiểm tra inputFilePath và outputFilePath không được null hoặc rỗng.
- Sử dụng try-with-resources để tự động đóng BufferedReader và PrintWriter.
- Xử lý IOException an toàn.
- Xử lý NumberFormatException khi amount không parse được.
- Nếu một dòng CSV sai định dạng hoặc thiếu cột, hãy bỏ qua dòng đó thay vì làm sập toàn bộ chương trình.
- Không dùng throws Exception chung chung.
- Giữ nguyên nghiệp vụ: chỉ lấy đơn hàng có status COMPLETED và amount > 100.

Mã nguồn ban đầu:

import java.io.*;
import java.util.*;

public class ReportGenerator {

    public void gen(String f, String out) throws Exception {

        BufferedReader r = new BufferedReader(new FileReader(f));

        String l;

        double t = 0;

        List<String> list = new ArrayList<>();

        while ((l = r.readLine()) != null) {

            String[] p = l.split(",");

            if (p[2].equals("COMPLETED")) {

                double amt = Double.parseDouble(p[1]);

                if (amt > 100) {

                    t += amt;

                    list.add(p[0]);
                }
            }
        }

        r.close();

        PrintWriter w = new PrintWriter(new FileWriter(out));

        w.println("Total: " + t);

        for (String id : list) {
            w.println("Order ID: " + id);
        }

        w.close();

        System.out.println("Done processing " + f);
    }
}
```

---

## 3. Prompt vòng 2 - Clean Code & SRP

```text id="g4nk9q"
Tiếp tục cải tiến mã nguồn ReportGenerator ở vòng trước theo hướng Clean Code và Single Responsibility Principle.

Yêu cầu:
- Đổi tên biến và phương thức theo quy ước camelCase, rõ nghĩa.
- Tách logic thành các phần riêng:
  + Đọc file CSV.
  + Parse từng dòng thành OrderRecord.
  + Lọc đơn hàng hợp lệ.
  + Tính tổng doanh thu.
  + Ghi file báo cáo.
- Có thể tạo class OrderRecord và ReportResult nếu cần.
- Tránh if-else lồng nhau sâu bằng guard clauses.
- Sử dụng BigDecimal cho amount thay vì double.
- Code phải dễ đọc, dễ test và dễ bảo trì.
```

---

## 4. Prompt vòng 3 - Logging & Context Tuning

```text id="sfsro1"
Tiếp tục tinh chỉnh mã nguồn ReportGenerator theo hướng Production-ready.

Yêu cầu:
- Tích hợp Lombok @Slf4j để thay thế System.out.println().
- Ghi log INFO khi bắt đầu và hoàn tất quá trình tạo báo cáo.
- Ghi log WARN khi bỏ qua dòng CSV lỗi định dạng hoặc amount không hợp lệ.
- Ghi log ERROR nếu đọc file hoặc ghi file thất bại.
- Không hardcode status COMPLETED và minimumAmount trực tiếp trong logic.
- Cho phép truyền completedStatus và minimumAmount vào constructor hoặc tham số cấu hình.
- Mã nguồn cuối cùng cần hoàn chỉnh, rõ ràng, có các class:
  + ReportGenerator
  + OrderRecord
  + ReportResult
  + ReportGenerationException
```

---

## 5. Mã nguồn Java hoàn chỉnh sau tối ưu

```java id="92ejl8"
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.math.BigDecimal;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    private final String completedStatus;
    private final BigDecimal minimumAmount;

    public ReportGenerator(
            String completedStatus,
            BigDecimal minimumAmount
    ) {
        if (completedStatus == null || completedStatus.isBlank()) {
            throw new IllegalArgumentException(
                    "Completed status must not be blank"
            );
        }

        if (minimumAmount == null) {
            throw new IllegalArgumentException(
                    "Minimum amount must not be null"
            );
        }

        this.completedStatus = completedStatus;
        this.minimumAmount = minimumAmount;
    }

    public void generateReport(
            String inputFilePath,
            String outputFilePath
    ) {
        validateFilePath(inputFilePath, "Input file path");
        validateFilePath(outputFilePath, "Output file path");

        log.info(
                "Start generating report from inputFile={}",
                inputFilePath
        );

        try {
            List<OrderRecord> orderRecords =
                    readOrderRecords(Path.of(inputFilePath));

            ReportResult reportResult =
                    buildReportResult(orderRecords);

            writeReport(
                    Path.of(outputFilePath),
                    reportResult
            );

            log.info(
                    "Report generated successfully. inputFile={}, outputFile={}, totalAmount={}, orderCount={}",
                    inputFilePath,
                    outputFilePath,
                    reportResult.totalAmount(),
                    reportResult.orderIds().size()
            );

        } catch (IOException exception) {
            log.error(
                    "Failed to generate report. inputFile={}, outputFile={}",
                    inputFilePath,
                    outputFilePath,
                    exception
            );

            throw new ReportGenerationException(
                    "Failed to generate report",
                    exception
            );
        }
    }

    private List<OrderRecord> readOrderRecords(
            Path inputPath
    ) throws IOException {
        List<OrderRecord> records = new ArrayList<>();

        try (BufferedReader reader =
                     Files.newBufferedReader(inputPath)) {

            String line;
            int lineNumber = 0;

            while ((line = reader.readLine()) != null) {
                lineNumber++;

                OrderRecord record =
                        parseOrderRecord(line, lineNumber);

                if (record != null) {
                    records.add(record);
                }
            }
        }

        return records;
    }

    private OrderRecord parseOrderRecord(
            String line,
            int lineNumber
    ) {
        if (line == null || line.isBlank()) {
            log.warn(
                    "Skip blank line. lineNumber={}",
                    lineNumber
            );
            return null;
        }

        String[] columns = line.split(",");

        if (columns.length < 3) {
            log.warn(
                    "Skip invalid CSV line. lineNumber={}, line={}",
                    lineNumber,
                    line
            );
            return null;
        }

        String orderId = columns[0].trim();
        String amountText = columns[1].trim();
        String status = columns[2].trim();

        if (orderId.isBlank()) {
            log.warn(
                    "Skip line with empty orderId. lineNumber={}",
                    lineNumber
            );
            return null;
        }

        try {
            BigDecimal amount = new BigDecimal(amountText);

            return new OrderRecord(
                    orderId,
                    amount,
                    status
            );

        } catch (NumberFormatException exception) {
            log.warn(
                    "Skip line with invalid amount. lineNumber={}, amount={}",
                    lineNumber,
                    amountText
            );
            return null;
        }
    }

    private ReportResult buildReportResult(
            List<OrderRecord> orderRecords
    ) {
        BigDecimal totalAmount = BigDecimal.ZERO;
        List<String> completedOrderIds = new ArrayList<>();

        for (OrderRecord record : orderRecords) {
            if (!isEligibleOrder(record)) {
                continue;
            }

            totalAmount = totalAmount.add(record.amount());
            completedOrderIds.add(record.orderId());
        }

        return new ReportResult(
                totalAmount,
                completedOrderIds
        );
    }

    private boolean isEligibleOrder(
            OrderRecord record
    ) {
        if (record == null) {
            return false;
        }

        if (!completedStatus.equals(record.status())) {
            return false;
        }

        return record.amount().compareTo(minimumAmount) > 0;
    }

    private void writeReport(
            Path outputPath,
            ReportResult reportResult
    ) throws IOException {
        try (BufferedWriter writer =
                     Files.newBufferedWriter(outputPath)) {

            writer.write(
                    "Total: " + reportResult.totalAmount()
            );
            writer.newLine();

            for (String orderId : reportResult.orderIds()) {
                writer.write("Order ID: " + orderId);
                writer.newLine();
            }
        }
    }

    private void validateFilePath(
            String filePath,
            String fieldName
    ) {
        if (filePath == null || filePath.isBlank()) {
            throw new IllegalArgumentException(
                    fieldName + " must not be blank"
            );
        }
    }
}
```

```java id="6o6unw"
import java.math.BigDecimal;

public record OrderRecord(
        String orderId,
        BigDecimal amount,
        String status
) {
}
```

```java id="uij9ju"
import java.math.BigDecimal;
import java.util.List;

public record ReportResult(
        BigDecimal totalAmount,
        List<String> orderIds
) {
}
```

```java id="6pq74v"
public class ReportGenerationException extends RuntimeException {

    public ReportGenerationException(
            String message,
            Throwable cause
    ) {
        super(message, cause);
    }
}
```

---

## 6. Giải thích kết quả refactor

Phiên bản mới đã cải thiện các điểm sau:

* Tên hàm `generateReport` rõ nghĩa hơn `gen`.
* Tên biến như `inputFilePath`, `outputFilePath`, `totalAmount`, `orderRecords` dễ hiểu hơn.
* Sử dụng `try-with-resources` để tự động đóng file.
* Dùng `BigDecimal` thay cho `double` để tính tiền chính xác hơn.
* Tách logic thành các phương thức nhỏ:

  * `readOrderRecords`
  * `parseOrderRecord`
  * `buildReportResult`
  * `writeReport`
* Dùng guard clauses để giảm if-else lồng nhau.
* Dùng `@Slf4j` thay cho `System.out.println`.
* Không hardcode `"COMPLETED"` và `100` trực tiếp trong logic, mà truyền qua constructor.
* Dòng CSV lỗi được bỏ qua có log cảnh báo, không làm sập toàn bộ quá trình tạo báo cáo.
