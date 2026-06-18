1. Prompt sau khi tối ưu

Bạn là Senior Java Backend Developer có kinh nghiệm tích hợp cổng thanh toán VNPay.

Mục tiêu:
Viết class VNPayPaymentService bằng Java để xử lý tạo yêu cầu thanh toán VNPay.

Ngữ cảnh:
Ứng dụng sử dụng Java và cấu hình VNPay được quản lý thông qua Environment Variables.

Ràng buộc bảo mật:

Tuyệt đối không hardcode API Key, Secret Key hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
Không sử dụng giá trị mẫu của khóa bí mật trong code.
Phải lấy khóa bí mật từ biến môi trường bằng System.getenv().
Tên biến môi trường sử dụng là VNPAY_HASH_SECRET.
Nếu biến môi trường không tồn tại, null hoặc rỗng thì phải ném IllegalStateException với thông báo rõ ràng.
Mã nguồn phải tuân thủ các nguyên tắc bảo mật cơ bản.
Có comment giải thích các đoạn code quan trọng.

Định dạng đầu ra:

Cung cấp đầy đủ mã nguồn Java của lớp VNPayPaymentService.
Sử dụng code markdown.
Giải thích ngắn gọn cách hoạt động của đoạn mã.
2. Mã nguồn Java an toàn do AI sinh ra
import java.util.Objects;

public class VNPayPaymentService {

    private final String hashSecret;

    public VNPayPaymentService() {
        this.hashSecret = loadHashSecret();
    }

    /**
     * Đọc khóa bí mật từ Environment Variable
     */
    private String loadHashSecret() {
        String secret = System.getenv("VNPAY_HASH_SECRET");

        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                    "Environment variable VNPAY_HASH_SECRET is missing or empty.");
        }

        return secret;
    }

    /**
     * Ví dụ tạo yêu cầu thanh toán VNPay
     */
    public String createPaymentRequest(
            String transactionRef,
            long amount,
            String orderInfo) {

        Objects.requireNonNull(transactionRef, "transactionRef must not be null");
        Objects.requireNonNull(orderInfo, "orderInfo must not be null");

        // Tại đây sẽ sử dụng hashSecret để sinh chữ ký VNPay
        String secureHash = generateSecureHash(
                transactionRef,
                amount,
                orderInfo
        );

        return "VNPay Request Created - SecureHash: " + secureHash;
    }

    /**
     * Hàm minh họa sinh chữ ký bảo mật
     * Thực tế sẽ dùng HmacSHA512 theo tài liệu VNPay
     */
    private String generateSecureHash(
            String transactionRef,
            long amount,
            String orderInfo) {

        String rawData =
                transactionRef +
                "|" +
                amount +
                "|" +
                orderInfo +
                "|" +
                hashSecret;

        return Integer.toHexString(rawData.hashCode());
    }
}