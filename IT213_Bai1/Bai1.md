Bài 1: Phân tích & Lựa chọn — Cấu hình đa môi trường (Profiles)

Đáp án tối ưu: Phương án B

Phương án B là lựa chọn tối ưu nhất vì sử dụng đúng cơ chế Spring Profiles, tách riêng cấu hình theo từng môi trường và không cần sửa mã Java khi chuyển môi trường.

Lý do chọn B

application.properties chứa cấu hình chung và chọn profile bằng:
spring.profiles.active=local

application-local.properties chỉ chứa cấu hình Ollama + Qwen.

application-cloud.properties chỉ chứa cấu hình OpenRouter + Gemini.

Khi chuyển sang môi trường Cloud chỉ cần đổi:
spring.profiles.active=cloud

Các cấu hình của từng môi trường được đóng gói riêng, dễ đọc, dễ bảo trì và tránh việc hai ChatModel cùng được cấu hình/khởi tạo không cần thiết.

Không phải thay đổi bất kỳ dòng code Java nào.

Phân tích phương án A

Không tối ưu.

Phương án A gộp cả cấu hình Ollama và OpenRouter vào cùng một file nhưng lại đặt:

spring.profiles.active=local

Điều này không thực sự cô lập cấu hình theo môi trường. Khi ứng dụng chạy profile local, các thuộc tính Ollama và OpenRouter vẫn đều tồn tại trong Environment của Spring.

Hậu quả có thể là Spring AI cùng nhận được cấu hình cho nhiều ChatModel, dẫn đến xung đột/khó xác định bean ChatModel, hoặc ứng dụng sử dụng model không đúng mục đích tùy phiên bản/cơ chế auto-configuration.

Ngoài ra, khi chuyển sang Cloud phải sửa các thuộc tính trong file chung, làm giảm tính dễ bảo trì và tăng nguy cơ cấu hình nhầm.

Phân tích phương án C

Không phù hợp với Spring AI chuẩn.

Các key như:

spring.ai.active-model-type
spring.ai.ollama.url
spring.ai.openai.url

không phải là cách cấu hình chuẩn tương ứng để Spring AI tự động cấu hình ChatModel.

Ví dụ, với Ollama phải sử dụng các property chuẩn như:

spring.ai.ollama.base-url
spring.ai.ollama.chat.options.model

Với OpenAI/OpenRouter cần các property tương ứng như:

spring.ai.openai.api-key
spring.ai.openai.base-url
spring.ai.openai.chat.options.model

Do đó, C chỉ tự đặt tên key nhưng không tạo ra cơ chế chuyển đổi model thực tế. Muốn spring.ai.active-model-type có tác dụng phải tự viết thêm code Java để đọc key này và lựa chọn ChatModel, trái với yêu cầu đề bài là không sửa Java.

Kết luận

Chọn phương án B.

B đáp ứng tốt nhất 3 tiêu chí:

Đúng cơ chế Spring Profiles: mỗi môi trường có một profile riêng.

Tính đóng gói: cấu hình Local và Cloud được tách biệt.

Dễ bảo trì: chỉ cần đổi spring.profiles.active, không phải sửa code Java hay cấu hình model thủ công.

Xếp hạng: B > A > C.