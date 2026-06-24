# BÀI 2: Tối ưu Prompt giải nghĩa Stack Trace và gỡ lỗi

## 1. Prompt sau khi tối ưu

Hãy đóng vai trò là một Java Debugger (chuyên gia gỡ lỗi Java).

[Ngữ cảnh]
Tôi đang chạy chương trình Java và gặp lỗi NullPointerException. Dưới đây là mã nguồn và Stack Trace thực tế:

[Mã nguồn]
```java
import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi
        return amount * rate;
    }
}
```

[Stack Trace]
```
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
at PaymentProcessor.processPayment(PaymentProcessor.java:7)
at Main.main(Main.java:8)
```

[Yêu cầu xử lý]
1. Phân tích Stack Trace và xác định chính xác dòng gây lỗi.
2. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi NullPointerException.
3. Đề xuất cách sửa an toàn:
    - Khởi tạo Map bằng ConcurrentHashMap
    - Không phá vỡ tính bao đóng (Encapsulation)
4. Giải thích vì sao cách sửa này là tốt nhất.
5. Cung cấp mã nguồn Java hoàn chỉnh sau khi đã sửa.

---

## 2. Mã nguồn Java đã sửa và giải thích

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    // Khởi tạo trong constructor để đảm bảo không bao giờ null
    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();
    }

    public double processPayment(String currency, double amount) {

        Double rate = exchangeRates.get(currency);

        if (rate == null) {
            throw new IllegalArgumentException("Currency not supported: " + currency);
        }

        return amount * rate;
    }
}
```

## 3. Giải thích lỗi

### Nguyên nhân gốc rễ (Root Cause)
- Biến `exchangeRates` chưa được khởi tạo → giá trị mặc định là null
- Khi gọi:
  ```java
  exchangeRates.get(currency)
  ```
  → chương trình cố gọi method trên null → gây ra NullPointerException

### Phân tích Stack Trace
- Lỗi xảy ra tại:
  ```
  PaymentProcessor.java:7
  ```
- Đây chính là dòng gọi `exchangeRates.get(currency)`

### Vì sao cách sửa này tối ưu

- Dùng `ConcurrentHashMap`:
    - Thread-safe (phù hợp môi trường Spring Boot)
- Khởi tạo trong constructor:
    - Đảm bảo object luôn ở trạng thái hợp lệ
    - Không cần kiểm tra null nhiều nơi
- Giữ nguyên Encapsulation:
    - Không expose setter
    - Không cho bên ngoài sửa trực tiếp Map

### So sánh với cách sửa sai

| Cách sửa | Vấn đề |
|--------|--------|
| if (exchangeRates == null) | Che lỗi, không giải quyết gốc |
| Khởi tạo ở ngoài class | Phá vỡ encapsulation |
| Dùng HashMap thường | Không thread-safe |