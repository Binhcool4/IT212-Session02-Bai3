# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt – Phát hiện Ảo giác AI (Hallucination)

## 1. Giải thích nguyên lý sinh lỗi ảo giác của AI

Hiện tượng **AI Hallucination (ảo giác AI)** xảy ra khi mô hình AI tạo ra thông tin có vẻ hợp lý nhưng thực tế không chính xác hoặc không tồn tại. Trong lập trình, điều này thường xuất hiện khi AI sinh ra tên hàm, tên lớp hoặc API không có thật.

Trong tình huống trên, prompt ban đầu đã đưa ra giả định rằng thư viện Apache Commons Lang có phương thức `StringUtils.hasSpecialCharacters()`. Vì AI được huấn luyện để dự đoán câu trả lời phù hợp dựa trên ngữ cảnh người dùng cung cấp, mô hình có thể xem giả định này là đúng và tiếp tục sinh ra đoạn mã sử dụng phương thức đó mà không xác minh sự tồn tại thực tế của API.

Kết quả là AI có thể tạo ra đoạn code trông hợp lý về mặt cú pháp nhưng sẽ gây lỗi biên dịch vì phương thức `hasSpecialCharacters()` không tồn tại trong lớp `StringUtils`.

Để hạn chế lỗi Hallucination khi lập trình với AI, prompt cần:

* Không áp đặt các giả định chưa được kiểm chứng về tên phương thức hoặc thư viện.
* Yêu cầu AI chỉ sử dụng các API chính thức, có tài liệu rõ ràng.
* Yêu cầu AI giải thích nguồn gốc của API hoặc dẫn tài liệu chính thống để xác nhận phương thức thực sự tồn tại.
* Luôn kiểm tra lại các phương thức, lớp và thư viện được AI đề xuất trước khi đưa vào dự án thực tế.

---

## 2. Prompt tối ưu mới

```text
Hãy đóng vai trò là một lập trình viên Java có kinh nghiệm.

Tôi cần viết một hàm Java để kiểm tra xem một chuỗi đầu vào có chứa ký tự đặc biệt hay không.

Yêu cầu:
- Chỉ sử dụng các API chính thức của Java Standard Library hoặc các thư viện phổ biến có tài liệu chính thức.
- Không được tự tạo hoặc sử dụng các phương thức nếu không chắc chắn chúng tồn tại.
- Trước khi viết mã, hãy giải thích phương thức, lớp hoặc thư viện sẽ sử dụng và nêu cơ sở tài liệu chính thống chứng minh API đó tồn tại.
- Viết mã Java hoàn chỉnh, có thể biên dịch và chạy được.
- Nếu sử dụng biểu thức chính quy (Regular Expression), hãy giải thích ý nghĩa của biểu thức đó.
```

---

## 3. Mã nguồn Java do AI sinh ra sau khi chạy prompt mới

Giải pháp sử dụng lớp `Pattern` và `Matcher` thuộc package `java.util.regex` trong Java Standard Library. Đây là API chính thức được Oracle cung cấp để làm việc với biểu thức chính quy (Regular Expressions).

Biểu thức chính quy `[^a-zA-Z0-9 ]` có ý nghĩa:

* `^` bên trong dấu `[]` mang nghĩa phủ định tập ký tự.
* `a-zA-Z0-9` đại diện cho các chữ cái tiếng Anh và chữ số.
* Dấu cách `" "` được cho phép.
* Bất kỳ ký tự nào không thuộc các nhóm trên sẽ được xem là ký tự đặc biệt.

```java
import java.util.regex.Pattern;

public class StringValidator {

    // Regex kiểm tra sự xuất hiện của ký tự đặc biệt
    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^a-zA-Z0-9 ]");

    public static boolean hasSpecialCharacter(String input) {
        if (input == null || input.isEmpty()) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN.matcher(input).find();
    }

    public static void main(String[] args) {
        System.out.println(hasSpecialCharacter("Hello123"));     // false
        System.out.println(hasSpecialCharacter("Hello@123"));    // true
        System.out.println(hasSpecialCharacter("Java#AI"));      // true
        System.out.println(hasSpecialCharacter("Open AI"));      // false
    }
}
```

Tài liệu tham khảo chính thống:

* `java.util.regex.Pattern`: API chính thức của Java dùng để biên dịch và xử lý biểu thức chính quy.
* `java.util.regex.Matcher`: API dùng để thực hiện tìm kiếm và so khớp chuỗi dựa trên Pattern.

Việc sử dụng `Pattern.compile()` và `matcher().find()` là các phương thức có thật trong Java Standard Library, giúp tránh nguy cơ sử dụng API không tồn tại như trường hợp `StringUtils.hasSpecialCharacters()`.