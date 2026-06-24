1. Đáp án lựa chọn
   Phương án B là phương án tối ưu nhất.

2. Phân tích chi tiết lý do lựa chọn Phương án B
   Phương án B là một prompt xuất sắc, áp dụng đầy đủ các kỹ thuật đặt câu lệnh (prompt engineering) nâng cao dành riêng cho mảng kiểm thử logic:

Thiết lập Vai trò rõ ràng (Role Design): Chỉ định AI đóng vai trò là một Senior QA Engineer. Điều này giúp định hình tư duy của AI tập trung vào việc tìm kiếm kịch bản phá vỡ hệ thống (destructive mindset), thay vì chỉ viết các test case chạy thông thường (happy path).

Ràng buộc công nghệ cụ thể: Prompt chỉ định rõ framework sử dụng là JUnit 5 và Assertions, đặc biệt là ép sử dụng kỹ thuật nâng cao @ParameterizedTest kết hợp với @ValueSource. Kỹ thuật này giúp bộ code test cực kỳ gọn gàng, có thể tái sử dụng một hàm để chạy cho hàng loạt data đầu vào khác nhau.

Xác định rõ ràng độ bao phủ biên (Edge Cases): Thay vì bảo AI "viết bao phủ biên" một cách chung chung, prompt liệt kê tường minh tất cả các kịch bản nhạy cảm dễ phát sinh lỗi logic trong thực tế: null, chuỗi rỗng "", khoảng trắng " ", thiếu ký tự hoa, thiếu ký tự đặc biệt, độ dài sát biên (7 ký tự và 21 ký tự). Điều này đảm bảo AI không bỏ sót bất kỳ kịch bản thử nghiệm nào.

3. Phân tích lý do loại trừ các phương án còn lại
   Phương án A:

Nhược điểm: Quá sơ sài và chung chung. Prompt này hoàn toàn thiếu ngữ cảnh và các ràng buộc kỹ thuật cốt lõi.

Nguy cơ: AI sẽ tự sinh ra bộ dữ liệu rất hạn chế (thường chỉ 1-2 case mẫu). Nó có thể dùng JUnit 4 cũ kỹ, viết các hàm test rời rạc gây lặp code (Boilerplate code) và chắc chắn sẽ bỏ sót các trường hợp biên nguy hiểm như null, chuỗi trống hay khoảng trắng.

Phương án C:

Nhược điểm: Tư duy sai lệch nghiêm trọng về mặt quy trình phát triển phần mềm. Việc cố gắng viết Regex ngắn gọn hơn không hề đồng nghĩa với việc mã nguồn đó không có lỗi.

Nguy cơ: Regex càng phức tạp, ngắn gọn thì càng khó đọc và càng dễ sót lỗi logic (ví dụ lỗi không bắt được ký tự đặc biệt ở cuối chuỗi). Trong môi trường phát triển ứng dụng doanh nghiệp, Unit Test là bắt buộc để làm tài liệu kiểm chứng và bảo vệ mã nguồn khi có sự thay đổi (Regression Testing). Trốn tránh viết Unit Test là một lỗi tư duy nghiêm trọng.

4. Mã nguồn JUnit 5 test class do AI sinh ra (Dựa trên Prompt B)
   Dưới đây là mã nguồn kiểm thử hoàn chỉnh, sạch đẹp, tận dụng tối đa sức mạnh của @ParameterizedTest để bao phủ toàn bộ các trường hợp biên của lớp PasswordValidator:

Java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.\*;

class PasswordValidatorTest {

    private PasswordValidator validator;

    @BeforeEach
    void setUp() {
        validator = new PasswordValidator();
    }

    @ParameterizedTest
    @ValueSource(strings = {
        "Abc@1234",          // Độ dài tối thiểu (8 ký tự), đủ thành phần
        "StrongPass#2026!",   // Độ dài trung bình, đủ thành phần
        "A@1bC#2dE$3fG%4hI*5j" // Độ dài tối đa (20 ký tự), đủ thành phần
    })
    @DisplayName("Test các mẫu mật khẩu HỢP LỆ đạt toàn bộ tiêu chuẩn biên")
    void testValidPasswords(String password) {
        assertTrue(validator.isValid(password),
            String.format("Mật khẩu hợp lệ nhưng hệ thống đánh giá sai: %s", password));
    }

    @ParameterizedTest
    @NullSource // Kiểm thử trường hợp dữ liệu đầu vào bị null (Edge case)
    @ValueSource(strings = {
        "",                  // Chuỗi rỗng (Edge case)
        "   ",               // Chuỗi chỉ chứa khoảng trắng (Edge case)
        "Ab@1234",           // Quá ngắn: 7 ký tự (Biên dưới - 1)
        "Abc@12345678901234567", // Quá dài: 21 ký tự (Biên trên + 1)
        "abc@1234",          // Lỗi: Thiếu chữ hoa
        "ABC@1234",          // Lỗi: Thiếu chữ thường
        "Abc@@@@@",          // Lỗi: Thiếu chữ số
        "Abc12345"           // Lỗi: Thiếu ký tự đặc biệt
    })
    @DisplayName("Test các mẫu mật khẩu KHÔNG HỢP LỆ do vi phạm điều kiện biên/thiếu thành phần")
    void testInvalidPasswords(String password) {
        assertFalse(validator.isValid(password),
            String.format("Mật khẩu không hợp lệ nhưng hệ thống lại cho qua: %s", password));
    }

}
