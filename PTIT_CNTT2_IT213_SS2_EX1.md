# Đáp Án: Bài 1 — Cấu hình đa môi trường (Profiles)

## 1. Phương án tối ưu nhất: **Phương án B**

### Lý do lựa chọn:
* **Chuẩn Spring Profiles:** Phân tách rõ ràng giữa cấu hình môi trường phát triển (`application-local.properties`) và môi trường thực tế (`application-cloud.properties`), file `application.properties` chỉ giữ cấu hình profile mặc định (`spring.profiles.active=local`).
* **Tự động cấu hình (Auto-Configuration):** Mỗi profile chỉ nạp cấu hình của một mô hình tương ứng, tránh xung đột Bean `ChatModel` và không lãng phí tài nguyên.
* **Chuyển đổi Zero-Code:** Dễ dàng đổi môi trường bằng biến môi trường (ví dụ `SPRING_PROFILES_ACTIVE=cloud`) hoặc tham số dòng lệnh mà không cần sửa bất kỳ dòng code Java nào.
* **Bảo mật:** Biến môi trường `${OPENROUTER_API_KEY}` được cô lập ở profile cloud, giúp môi trường local khởi động bình thường mà không bắt buộc phải có API key.

---

## 2. Điểm hạn chế & Lỗi kỹ thuật của các phương án còn lại

### ❌ Phương án A (Gộp chung cấu hình vào 1 file)
* **Xung đột Bean (`NoUniqueBeanDefinitionException`):** Spring AI sẽ cố khởi tạo đồng thời cả `OllamaChatModel` và `OpenAiChatModel`, gây lỗi xung đột khi inject `ChatModel` nếu không can thiệp code Java để định danh `@Primary` / `@Qualifier`.
* **Lỗi khởi động (Startup Failure):** Khởi chạy ở local sẽ bị lỗi nếu máy không có sẵn biến môi trường `${OPENROUTER_API_KEY}`.
* **Kém bảo trì:** Khó quản lý và vi phạm nguyên lý phân tách cấu hình theo môi trường.

---

### ❌ Phương án C (Tự đặt key cấu hình riêng)
* **Sai chuẩn Spring AI Starter:** Các key `spring.ai.active-model-type`, `spring.ai.ollama.url`, `spring.ai.openai.url` là tự chế, framework không tự động nhận diện (chuẩn phải là `spring.ai.ollama.base-url`, `spring.ai.openai.base-url`, `spring.ai.openai.api-key`).
* **Phát sinh code Java thừa:** Buộc lập trình viên phải tự viết các class `@Configuration` và logic `@ConditionalOnProperty` để đọc key và khởi tạo Bean thủ công, vi phạm yêu cầu không can thiệp mã nguồn.
* **Bỏ qua cơ chế Profiles:** Quản lý môi trường thủ công qua biến tự tạo làm tăng nợ kỹ thuật (Technical Debt).