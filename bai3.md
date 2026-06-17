# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

## Prompt mới do tôi thiết kế

```text
Tôi đang kiểm tra logic nghiệp vụ của hàm Java tính thuế VAT 10% cho hóa đơn. Hãy phân tích xem hàm có lỗi logic nào khi giá trị amount bằng 0 hoặc là số âm hay không. Nếu có, hãy giải thích ngắn gọn rủi ro nghiệp vụ và sửa lại mã nguồn Java để chỉ chấp nhận các hóa đơn có giá trị lớn hơn 0, đồng thời xử lý trường hợp dữ liệu không hợp lệ.
```

## Đoạn code Java đã được AI sửa đổi

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Giá trị hóa đơn phải lớn hơn 0."
            );
        }

        return amount * 0.1;
    }
}
```
