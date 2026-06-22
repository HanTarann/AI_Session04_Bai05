# BÀI TẬP VỀ NHÀ: SESSION 4 - BÀI 5
**Họ và tên:** Trần Khánh An  
**Mã sinh viên:** PTIT118  
**Tên file:** SS04_HW05_TranKhanhAn_PTIT118.md

---

## I. MÔ TẢ Ý ĐỒ THIẾT KẾ QUY TRÌNH 2 BƯỚC

Ý đồ cốt lõi của quy trình 2 bước này là áp dụng kỹ thuật **Kiểm thử tăng dần và Tối ưu hóa có định hướng (Iterative Optimization & Code Audit)** thông qua AI.
* **Bước 1 (Sinh mã nguồn chức năng):** Tập trung vào việc hiện thực hóa chính xác toàn bộ quy tắc nghiệp vụ (Business Rules) phức tạp và xử lý triệt để các trường hợp biên dữ liệu bẩn (Null, Empty, Missing Data). Ở bước này, chúng ta chưa ép buộc tối ưu thuật toán để AI tập trung viết code tường minh, đúng logic nghiệp vụ trước. Thông thường, AI sẽ chọn giải pháp tự nhiên nhất là dùng 2 vòng lặp lồng nhau ($O(N^2)$).
* **Bước 2 (Kiểm chứng chéo và Tối ưu hiệu năng):** Đặt AI vào một bối cảnh tải cao (High-scale context với 10,000+ phần tử). Prompt này đóng vai trò như một đòn bẩy kỹ thuật, chỉ rõ điểm nghẽn (bottleneck) hiệu năng, yêu cầu AI nâng cấp tư duy từ xử lý thô sang xử lý cấu trúc dữ liệu nâng cao (gộp nhóm + sắp xếp tuần tự), hạ độ phức tạp từ $O(N^2)$ xuống $O(N \log N)$, đáp ứng tiêu chuẩn chạy mượt mà trên môi trường Production của FinTech "SmartCheck".

---

## II. NỘI DUNG PROMPT BƯỚC 1: SINH MÃ NGUỒN (CODE GENERATION PROMPT)

```text
[Role] Hãy đóng vai trò là một Kỹ sư phần mềm Hệ thống (Backend System Engineer) tại ứng dụng FinTech SmartCheck.

[Goal] Nhiệm vụ của bạn là tạo ra một lớp Java có tên `FraudDetector` chứa phương thức `detectFraud(List<Transaction> transactions)` để phát hiện và trả về danh sách các giao dịch đáng ngờ.

[Context] Hệ thống cần áp dụng các Quy tắc nghiệp vụ phát hiện giao dịch gian lận (Fraud Detection Rules) sau:
1. Giao dịch đơn lẻ: Bất kỳ giao dịch nào có số tiền (amount) vượt quá 100,000,000 VND sẽ lập tức bị coi là đáng ngờ.
2. Giao dịch vị trí bất thường: Nếu xuất hiện hai giao dịch liên tiếp trên cùng một thẻ (cardId) được thực hiện tại hai vị trí địa lý khác nhau (location) trong khoảng thời gian dưới 10 phút, CẢ HAI giao dịch này đều bị gắn cờ là đáng ngờ.

[Constraint]
1. Sử dụng Java 8 Date Time API (`LocalDateTime` và `Duration` hoặc `ChronoUnit`) để tính toán chính xác chênh lệch thời gian giữa các giao dịch.
2. Xử lý nghiêm ngặt các trường hợp dữ liệu lỗi biên: Nếu danh sách `transactions` bị null hoặc rỗng, trả về một danh sách trống thay vì ném lỗi. Nếu giao dịch bị thiếu thông tin vị trí (`location` là null hoặc trống), hãy bỏ qua quy tắc số 2 cho giao dịch đó nhưng vẫn phải kiểm tra quy tắc số 1.
3. Giả định lớp `Transaction` đã có sẵn các thuộc tính: `id` (String), `cardId` (String), `amount` (double), `location` (String), và `timestamp` (LocalDateTime).

[Format] Trình bày mã nguồn lớp `FraudDetector` hoàn chỉnh bên trong một khối mã markdown code block.
```

---

## III. NỘI DUNG PROMPT BƯỚC 2: KIỂM CHỨNG CHÉO HIỆU NĂNG (PERFORMANCE AUDIT PROMPT)

```text
[Role] Hãy đóng vai trò là một Chuyên gia Tối ưu hóa Thuật toán hệ thống tải cao (Performance Tuning Expert).

[Goal] Nhiệm vụ của bạn là phân tích điểm nghẽn hiệu năng của đoạn code vừa sinh ra ở Bước 1 khi kích thước danh sách giao dịch lên tới N = 10,000+ phần tử, sau đó tiến hành tái cấu trúc tối ưu lại thuật toán.

[Context] Đoạn code ở Bước 1 đang sử dụng hai vòng lặp lồng nhau duyệt qua toàn bộ danh sách để so sánh cặp giao dịch, dẫn tới độ phức tạp thời gian là O(N^2). Với hệ thống tài chính xử lý thời gian thực như SmartCheck, tốc độ này sẽ làm nghẽn luồng giao dịch và treo hệ thống.

[Constraint]
1. Hãy phân tích chi tiết tại sao thuật toán O(N^2) lại nguy hiểm khi dữ liệu tăng lớn.
2. Tối ưu lại phương thức `detectFraud` bằng cách thay đổi chiến lược thuật toán: Sử dụng `Map` để gom nhóm các giao dịch theo `cardId`, sau đó tiến hành sắp xếp (sort) các giao dịch trong từng nhóm theo thứ tự thời gian (`timestamp`) tăng dần. Lúc này, bạn chỉ cần so sánh các giao dịch lân cận nhau trong cùng một nhóm thẻ.
3. Mục tiêu: Đưa độ phức tạp thời gian từ O(N^2) xuống mức O(N log N) hoặc tốt hơn. Bảo toàn toàn bộ các ràng buộc dữ liệu lỗi biên và quy tắc nghiệp vụ ở Bước 1.

[Format] Trình bày phần phân tích hiệu năng và cung cấp mã nguồn lớp `FraudDetector` đã tối ưu hoàn chỉnh trong khối markdown code block.
```

---

## IV. MINH CHỨNG THỰC TẾ: LOG CHAT QUA 2 LƯỢT TRỰC TIẾP

### LƯỢT CHAT 1: SINH CODE BAN ĐẦU (THUẬT TOÁN DUYỆT LẶP O(N^2))

**Người dùng (User):**
*(Gửi nội dung Prompt Bước 1)*

**Trợ lý AI (SmartCheck Backend Engineer):**
```markdown
Chào bạn, tôi đã hiện thực hóa lớp `FraudDetector` đáp ứng đầy đủ các quy tắc nghiệp vụ và ràng buộc xử lý lỗi biên mà bạn yêu cầu cho ứng dụng SmartCheck. Dưới đây là mã nguồn Java hoàn chỉnh:

```java
import java.time.Duration;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        // Kiểm tra lỗi biên: danh sách null hoặc rỗng
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        // Sử dụng Set để tránh trùng lặp khi một giao dịch vi phạm nhiều quy tắc
        Set<Transaction> fraudSet = new HashSet<>();
        int n = transactions.size();

        // Duyệt qua từng giao dịch để kiểm tra các quy tắc
        for (int i = 0; i < n; i++) {
            Transaction t1 = transactions.get(i);

            // Quy tắc 1: Kiểm tra giá trị đơn lẻ vượt quá 100,000,000 VND
            if (t1.getAmount() > 100000000.0) {
                fraudSet.add(t1);
            }

            // Quy tắc 2: Kiểm tra vị trí bất thường (so sánh với các giao dịch khác)
            for (int j = i + 1; j < n; j++) {
                Transaction t2 = transactions.get(j);

                // Kiểm tra xem có cùng cardId hay không
                if (t1.getCardId() != null && t1.getCardId().equals(t2.getCardId())) {
                    
                    // Kiểm tra điều kiện biên: thiếu dữ liệu địa điểm
                    if (t1.getLocation() != null && !t1.getLocation().isEmpty() &&
                        t2.getLocation() != null && !t2.getLocation().isEmpty()) {
                        
                        // Nếu vị trí khác nhau
                        if (!t1.getLocation().equalsIgnoreCase(t2.getLocation())) {
                            // Tính toán chênh lệch thời gian dưới 10 phút
                            long minutesBetween = Math.abs(Duration.between(t1.getTimestamp(), t2.getTimestamp()).toMinutes());
                            if (minutesBetween < 10) {
                                fraudSet.add(t1);
                                fraudSet.add(t2);
                            }
                        }
                    }
                }
            }
        }

        return new ArrayList<>(fraudSet);
    }
}
```
*Đoạn mã trên đã xử lý các trường hợp dữ liệu bẩn như location rỗng, danh sách đầu vào null một cách an toàn. Tuy nhiên, luồng xử lý này sử dụng vòng lặp lồng nhau để rà soát cặp giao dịch.*
```

---

### LƯỢT CHAT 2: PHÂN TÍCH VÀ TỐI ƯU THUẬT TOÁN XUỐNG O(N LOG N)

**Người dùng (User):**
*(Gửi nội dung Prompt Bước 2)*

**Trợ lý AI (Performance Tuning Expert):**
```markdown
Chào bạn, dưới góc nhìn của một chuyên gia tối ưu hệ thống tải cao, tôi xin phân tích điểm nghẽn nguy hiểm của đoạn code ở Bước 1 và cung cấp giải pháp tối ưu toàn diện như sau:

### 1. Phân tích điểm nghẽn hiệu năng (Bottleneck Analysis)
* **Vấn đề O(N^2):** Ở mã nguồn Bước 1, việc dùng vòng lặp `for` lồng nhau khiến hệ thống phải so sánh cặp đôi cơ học từng giao dịch này với toàn bộ giao dịch khác. Số phép so sánh lên tới $rac{N 	imes (N-1)}{2}$.
* **Khi N = 10,000 phần tử:** Số phép toán sẽ rơi vào khoảng $pprox 50,000,000$ (50 triệu) phép tính toán. Nếu hệ thống nhận 10,000 giao dịch mỗi giây trong giờ cao điểm, CPU sẽ lập tức quá tải (100%), gây nghẽn và sập luồng xử lý thời gian thực của SmartCheck.

### 2. Chiến lược cải tiến thuật toán (O(N log N))
* **Gom nhóm (Grouping):** Ta sử dụng `HashMap` gom các giao dịch theo từng `cardId`. Thay vì so sánh chéo thẻ này với thẻ khác (vô nghĩa), ta chỉ tập trung xử lý cục bộ trong nội bộ một chiếc thẻ.
* **Sắp xếp thời gian (Sorting):** Trong mỗi nhóm thẻ, ta sắp xếp các giao dịch tăng dần theo `timestamp`. Nhờ đã sắp xếp, hai giao dịch có khoảng cách thời gian dưới 10 phút **bắt buộc phải nằm cạnh nhau** (lân cận). Ta chỉ cần chạy 1 vòng lặp duy nhất từ đầu đến cuối nhóm để so sánh phần tử `i` và `i+1`.
* **Độ phức tạp mới:** Gom nhóm mất $O(N)$, sắp xếp mất $O(N \log N)$, và duyệt lân cận mất $O(N)$. Tổng thể thuật toán đạt mức **$O(N \log N)$**, hoàn toàn đáp ứng tốt cho dữ liệu lớn lên tới hàng trăm nghìn phần tử.

### 3. Mã nguồn Java đã tối ưu hoàn chỉnh

```java
import java.time.Duration;
import java.util.*;
import java.util.stream.Collectors;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        // Kiểm tra lỗi biên: danh sách null hoặc rỗng
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        Set<Transaction> fraudSet = new HashSet<>();

        // Bước 1: Quét nhanh 1 lần để xử lý Quy tắc 1 (Ưu tiên hiệu năng)
        for (Transaction t : transactions) {
            if (t.getAmount() > 100000000.0) {
                fraudSet.add(t);
            }
        }

        // Bước 2: Gom nhóm các giao dịch theo CardId (Loại bỏ các giao dịch có cardId null)
        Map<String, List<Transaction>> transactionsByCard = transactions.stream()
                .filter(t -> t.getCardId() != null)
                .collect(Collectors.groupingBy(Transaction::getCardId));

        // Bước 3: Áp dụng thuật toán O(N log N) cho quy tắc vị trí bất thường
        for (List<Transaction> cardTransactions : transactionsByCard.values()) {
            // Nếu thẻ chỉ có 1 giao dịch, không cần so sánh vị trí bất thường
            if (cardTransactions.size() < 2) {
                continue;
            }

            // Sắp xếp các giao dịch của thẻ theo thời gian tăng dần: O(K log K) với K là size nhóm
            cardTransactions.sort(Comparator.comparing(Transaction::getTimestamp));

            // Duyệt lân cận tuyến tính: O(K)
            for (int i = 0; i < cardTransactions.size() - 1; i++) {
                Transaction current = cardTransactions.get(i);
                Transaction next = cardTransactions.get(i + 1);

                // Kiểm tra điều kiện biên: đầy đủ thông tin địa điểm
                if (current.getLocation() != null && !current.getLocation().isEmpty() &&
                    next.getLocation() != null && !next.getLocation().isEmpty()) {

                    // Nếu địa điểm khác nhau
                    if (!current.getLocation().equalsIgnoreCase(next.getLocation())) {
                        // Tính toán thời gian chênh lệch
                        long minutesBetween = Math.abs(Duration.between(current.getTimestamp(), next.getTimestamp()).toMinutes());
                        
                        // Nếu dưới 10 phút, gắn cờ đáng ngờ cho cả hai
                        if (minutesBetween < 10) {
                            fraudSet.add(current);
                            fraudSet.add(next);
                        }
                    }
                }
            }
        }

        return new ArrayList<>(fraudSet);
    }
}
```
```
