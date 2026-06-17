Prompt mới:
Hãy đóng vai một lập trình viên Java đang review code. Phân tích đoạn mã dưới đây và tập trung kiểm tra lỗi logic nghiệp vụ, đặc biệt với các trường hợp biên khi giá trị `amount` nhỏ hơn hoặc bằng 0. Nếu phát hiện vấn đề, hãy giải thích ngắn gọn nguyên nhân và chỉnh sửa lại hàm Java để chỉ tính VAT cho hóa đơn có giá trị dương, còn nếu `amount <= 0` thì không cho phép tính thuế và xử lý phù hợp.
Đoạn code Java đã được AI sửa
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
