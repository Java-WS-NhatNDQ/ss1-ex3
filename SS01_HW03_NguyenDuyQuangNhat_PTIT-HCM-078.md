- Prompt thiết kế: 
Tôi đang phát triển một chương trình Java để tính thuế VAT 10% cho hóa đơn sản phẩm. Dưới đây là đoạn mã hiện tại:

public class TaxCalculator {

    public static double calculateVAT(double amount) {

        return amount * 0.1;

    }

}

Hãy đóng vai trò là một chuyên gia review code Java. Đừng chỉ kiểm tra lỗi cú pháp mà hãy phân tích cả lỗi logic và các trường hợp biên

Bối cảnh rủi ro: Giá trị amount có thể bằng 0 hoặc là số âm do người dùng nhập sai hoặc dữ liệu không hợp lệ. Trong trường hợp này, chương trình không được phép tính VAT vì giá trị hóa đơn phải lớn hơn 0

Hãy:
Chỉ ra lỗi logic trong đoạn mã.
Chỉnh sửa lại code Java để chặn trường hợp amount <= 0.
Nếu dữ liệu không hợp lệ, hãy ném IllegalArgumentException với thông báo phù hợp.
Giữ nguyên cách tính VAT 10% đối với dữ liệu hợp lệ

- Đoạn code Java đã được AI sửa đổi:

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Amount must be greater than 0."
            );
        }

        return amount * 0.1;
    }
}
```