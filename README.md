# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Phương án được chọn

**Phương án B: Sử dụng Antigravity (v1.23+) để index toàn bộ mã nguồn Guai-api và yêu cầu AI tổng hợp luồng Checkout Flow thành tài liệu SRS.**

## Lý do lựa chọn Phương án B

* **Có khả năng phân tích toàn bộ ngữ cảnh hệ thống (Full Codebase Context)**

  * Antigravity index toàn bộ project nên AI có thể truy vết luồng xử lý từ Controller → Service → Repository → Security Filter.
  * Phù hợp với các nghiệp vụ phức tạp trải dài trên nhiều file và nhiều tầng kiến trúc.

* **Giảm nguy cơ bỏ sót logic nghiệp vụ**

  * AI có thể tự động phát hiện các class, method và dependency liên quan đến `/api/v1/checkout`.
  * Bao quát được cả các kiểm tra xác thực JWT, phân quyền, validation và xử lý ngoại lệ.

* **Tận dụng đúng sức mạnh của Antigravity trong Session 10**

  * Antigravity được thiết kế để hiểu cấu trúc dự án lớn thay vì chỉ phân tích từng đoạn code riêng lẻ.
  * Có khả năng truy xuất ngữ cảnh xuyên file (cross-file analysis) và xây dựng bức tranh tổng thể của hệ thống.

* **Tự động chuyển đổi từ góc nhìn kỹ thuật sang góc nhìn nghiệp vụ**

  * Prompt yêu cầu AI đóng vai trò System Analyst.
  * Kết quả đầu ra là tài liệu SRS với các phần:

    * Pre-conditions
    * Main Flow
    * Exceptions
  * Phù hợp trực tiếp với mục tiêu tài liệu hóa nghiệp vụ.

* **Tiết kiệm thời gian**

  * Không cần đọc thủ công hàng chục file.
  * Không cần tự ghép nối logic giữa các thành phần hệ thống.

---

## Phân tích hạn chế của Phương án A

### Mô tả

Mở từng file trong VSCode và yêu cầu Copilot giải thích từng đoạn code.

### Rủi ro và lỗ hổng

* **Mất ngữ cảnh tổng thể (Context Loss)**

  * Copilot chủ yếu nhìn thấy file hiện tại hoặc đoạn code được chọn.
  * Khó hiểu đầy đủ luồng nghiệp vụ xuyên nhiều tầng.

* **Phụ thuộc vào người phân tích**

  * Người dùng phải tự ghép nối các phần giải thích từ nhiều file khác nhau.
  * Dễ xảy ra sai sót khi tổng hợp.

* **Khó phát hiện dependency ẩn**

  * Có thể bỏ sót filter, interceptor, annotation hoặc service được gọi gián tiếp.

* **Không tạo được tài liệu SRS hoàn chỉnh**

  * AI chỉ giải thích từng phần kỹ thuật.
  * Việc chuyển đổi sang ngôn ngữ nghiệp vụ vẫn phải thực hiện thủ công.

### Kết luận

Phương án A phù hợp để hiểu từng đoạn code riêng lẻ nhưng không tối ưu cho việc xây dựng tài liệu SRS từ một luồng nghiệp vụ lớn.

---

## Phân tích hạn chế của Phương án C

### Mô tả

Copy thủ công 5 file Java vào ChatGPT/Gemini và yêu cầu viết tài liệu SRS.

### Rủi ro và lỗ hổng

* **Nguy cơ thất thoát ngữ cảnh rất cao**

  * Chỉ những file được copy mới được AI phân tích.
  * Nếu còn file liên quan chưa được đưa vào, AI sẽ không biết sự tồn tại của chúng.

* **Phụ thuộc vào khả năng chọn file của người dùng**

  * Có thể bỏ sót Security Filter, DTO, Validator hoặc các Service phụ trợ.
  * Tài liệu SRS tạo ra có thể không phản ánh đầy đủ hệ thống thực tế.

* **Giới hạn kích thước ngữ cảnh**

  * Dự án lớn thường có nhiều file và nhiều dòng code.
  * Việc copy toàn bộ mã nguồn là không khả thi.

* **Không có khả năng truy vết tự động**

  * AI không thể chủ động tìm thêm class hoặc dependency ngoài những gì được cung cấp.

### Kết luận

Phương án C tốt hơn A ở khả năng tổng hợp nhiều file cùng lúc, nhưng vẫn tồn tại rủi ro lớn về thiếu ngữ cảnh và bỏ sót logic nghiệp vụ.

---

## Kết luận cuối cùng

**Phương án tối ưu nhất là Phương án B.**

Lý do chính là Antigravity có khả năng index toàn bộ codebase, truy vết luồng xử lý xuyên nhiều tầng kiến trúc và duy trì ngữ cảnh đầy đủ của hệ thống. Điều này giúp AI tạo ra tài liệu SRS chính xác, đầy đủ và phản ánh đúng nghiệp vụ Checkout Flow, đồng thời giảm tối đa nguy cơ thất thoát ngữ cảnh so với Phương án A và Phương án C.
