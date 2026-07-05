# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

## 1. Prompt mới thiết kế
```
Đoạn mã nguồn Java dưới đây thực hiện tính thuế VAT (10%) cho hóa đơn sản phẩm. Tuy nhiên, hàm này đang gặp lỗi logic nghiêm trọng khi giá trị hóa đơn đầu vào `amount` là số âm hoặc bằng không (amount <= 0). 
Hãy chỉnh sửa lại mã nguồn này để chặn lỗi nghiệp vụ biên trên bằng cách ném ra ngoại lệ `IllegalArgumentException` kèm thông báo lỗi phù hợp khi `amount` không hợp lệ.

Mã nguồn:
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}
```

## 2. Đoạn code Java đã được AI sửa đổi
```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {
        // Chặn lỗi logic khi giá trị hóa đơn đầu vào nhỏ hơn hoặc bằng 0
        if (amount <= 0) {
            throw new IllegalArgumentException("Giá trị hóa đơn (amount) phải lớn hơn 0.");
        }
        return amount * 0.1;
    }

}
```
