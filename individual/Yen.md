# Memo Teardown — ChatGPT

**Nhóm:** Track 1 · **Thành viên:** Phạm Hải Yến — 2A202601152
**Phạm vi phụ trách:** 05/2024 — GPT-4o và 10/2024 — ChatGPT Search.

**Vì sao chọn sản phẩm này:** ChatGPT là sản phẩm AI-native: AI không phải tính năng phụ mà là cơ chế tạo giá trị cốt lõi. Hai mốc Yến phụ trách cho thấy product promise chuyển từ “chat bằng text” sang “tương tác tự nhiên, nhận thông tin mới và kiểm chứng được”.

## §1. Hai cột mốc được giao

| Thời điểm | Cập nhật | Context lúc đó | Nguyên lý product |
|---|---|---|---|
| 05/2024 | **GPT-4o.** Ngày 13/05/2024, OpenAI giới thiệu model end-to-end xử lý text, vision và audio. Độ trễ audio trung bình được công bố khoảng 320 ms. Cần phân biệt capability được demo với rollout: lúc công bố, text và image input/text output được mở rộng trước; trải nghiệm audio mới được triển khai dần. **Nguồn gốc:** [OpenAI — Hello GPT-4o](https://openai.com/index/hello-gpt-4o/). | Voice Mode trước đó dùng chuỗi speech-to-text → model → text-to-speech, với độ trễ được OpenAI nêu khoảng 2,8 giây cho GPT-3.5 và 5,4 giây cho GPT-4. Cạnh tranh multimodal cũng tăng nhanh khi Google công bố Gemini 1.5 với context thử nghiệm đến 1 triệu token. **Nguồn context:** [Google — Gemini 1.5](https://blog.google/innovation-and-ai/products/google-gemini-next-generation-model-february-2024/). | **Định nghĩa “tốt” thay đổi:** không chỉ trả lời đúng mà còn phải nhanh, tự nhiên và hiểu nhiều modality. Giá trị x10 đến từ việc giảm ma sát tương tác, không chỉ từ benchmark model. “Moat” ở đây là giả thuyết product teardown: lợi thế chỉ bền hơn khi model end-to-end được kết hợp với UX, hạ tầng và distribution; bản thân model không tự động tạo moat. |
| 10/2024 | **ChatGPT Search.** Ngày 31/10/2024, OpenAI đưa web search vào ChatGPT. Hệ thống có thể tự tìm web khi cần hoặc để người dùng chủ động kích hoạt; câu trả lời cung cấp thông tin mới và liên kết nguồn. **Nguồn gốc:** [OpenAI — Introducing ChatGPT Search](https://openai.com/index/introducing-chatgpt-search/). | Đây là kết quả của vòng thử nghiệm SearchGPT từ 25/07/2024 với người dùng và publisher. Ba ngày trước khi ChatGPT Search ra mắt, Google công bố AI Overviews đã mở rộng tới hơn 100 quốc gia và dự kiến tiếp cận hơn 1 tỷ người dùng mỗi tháng. **Nguồn context:** [Google — AI Overviews mở rộng tháng 10/2024](https://blog.google/products-and-platforms/products/search/ai-overviews-search-october-2024/). | **Current + verifiable:** chất lượng câu trả lời không còn chỉ là “thông minh”, mà phải cập nhật và truy nguyên được. **Vòng lặp học:** prototype → feedback → tích hợp vào sản phẩm lõi. **Giảm workflow:** hỏi → tìm → tổng hợp → dẫn nguồn diễn ra trong cùng một hội thoại, thay vì buộc user mở và tự ghép nhiều tab. |

**Vì sao giữ hai mốc này:** GPT-4o thay đổi interaction model; ChatGPT Search thay đổi nguồn tri thức và workflow tìm hiểu. Cả hai đều tác động trực tiếp tới trải nghiệm và JTBD, mạnh hơn một model refresh chỉ cải thiện benchmark nhưng không đổi cách người dùng làm việc.

### Kết quả kiểm tra fact

| Fact cần kiểm tra | Kết quả |
|---|---|
| GPT-4o công bố ngày 13/05/2024 | Khớp nguồn OpenAI; OpenAI Docs cũng lưu snapshot GPT-4o mang ngày 2024-05-13. |
| Audio phản hồi trung bình khoảng 320 ms | Khớp nguồn launch; đây là số OpenAI công bố, không phải cam kết latency cho mọi phiên sử dụng. |
| GPT-4o audio được mở rộng đầy đủ ngay ngày launch | **Không đúng.** Bản timeline đã lưu ý đúng rằng audio được rollout dần. |
| ChatGPT Search ra mắt ngày 31/10/2024 | Khớp nguồn OpenAI. |
| SearchGPT là bước thử nghiệm trước ChatGPT Search | Khớp nguồn OpenAI; không nên trình bày SearchGPT như một sản phẩm GA độc lập. |
| AI Overviews mở rộng hơn 100 quốc gia ngày 28/10/2024 | Khớp nguồn Google; “hơn 1 tỷ người dùng/tháng” là dự kiến của Google tại thời điểm công bố. |

## §2. Tệp user và JTBD

| | Early adopters tại hai mốc | Tệp được mở rộng |
|---|---|---|
| Đặc điểm | Người đã dùng ChatGPT thường xuyên, power user, developer, creator; chấp nhận thử voice/multimodal và tự kiểm tra output. | Knowledge worker, sinh viên, researcher, người dùng mobile/voice và người cần thông tin mới có nguồn. |
| JTBD chính | “Khi text quá chậm hoặc không đủ diễn đạt context, giúp tôi nói, cho AI xem và tiếp tục hội thoại tự nhiên.” | “Khi cần hiểu một vấn đề có thông tin thay đổi, giúp tôi tìm, tổng hợp và chỉ ra nguồn để tôi ra quyết định nhanh hơn.” |
| Trước đó họ làm bằng cách nào | Gõ text, tải ảnh qua workflow riêng, dùng voice pipeline có độ trễ, chuyển qua nhiều ứng dụng. | Google → mở nhiều trang → đọc → ghi chú → tự tổng hợp → quay lại công cụ viết. |

**Dịch chuyển tệp:** GPT-4o giảm rào cản input và mở rộng sang các tình huống dùng voice/vision. ChatGPT Search kéo thêm nhóm người dùng có nhu cầu current information, nhưng đồng thời nâng yêu cầu về citation quality và trust.

**Switching cost — 4 forces:**

- **Push:** search truyền thống và workflow nhiều tab tạo chi phí đọc, tổng hợp và chuyển ngữ cảnh.
- **Pull:** một interface giữ được context, nhận nhiều modality và trả kết quả có nguồn.
- **Anxiety:** hallucination, nguồn chất lượng thấp, quyền riêng tư khi gửi audio/image và việc user dễ nhầm synthesis với fact.
- **Habit:** Google, browser, Microsoft Office, IDE và các công cụ chuyên biệt đã có thói quen sử dụng, trust và dữ liệu sẵn có.

## §3. Ba dự đoán 6–12 tháng tới

### Dự đoán 1 — Multimodal trở thành cơ chế routing mặc định

- **Dự đoán:** Người dùng sẽ ít phải chọn riêng voice, vision hay search; hệ thống tự phối hợp modality theo task.
- **Lập luận:** GPT-4o đã hợp nhất interaction, còn Search đã cho thấy ChatGPT có thể tự quyết định khi nào cần lấy dữ liệu ngoài model.

### Dự đoán 2 — Trust layer trở thành điểm cạnh tranh chính

- **Dự đoán:** Citation provenance, kiểm tra chéo nguồn, quyền riêng tư và khả năng cho user kiểm soát retrieval sẽ được productize rõ hơn.
- **Lập luận:** Khi định nghĩa “tốt” chuyển sang current + verifiable, một câu trả lời trôi chảy nhưng nguồn yếu không còn đủ giá trị.

### Dự đoán 3 — Search dịch từ “trả lời” sang “hoàn thành output”

- **Dự đoán:** Kết quả search sẽ ngày càng được đưa thẳng vào report, spreadsheet, slide hoặc workflow dài hạn thay vì dừng ở danh sách câu trả lời.
- **Lập luận:** Hai mốc 2024 giảm input friction và research friction; bước logic tiếp theo là giảm luôn công đoạn biến research thành deliverable.

## §4. AI Log

| Việc | AI làm hay nhóm làm? | Cách kiểm chứng/phán đoán lại |
|---|---|---|
| Trích hai mốc và lập bảng fact | AI tổng hợp từ timeline và nguồn chính thức | So ngày, phạm vi rollout và wording với link OpenAI; tách fact khỏi suy luận PM. |
| Viết nguyên lý, JTBD và dự đoán | AI đề xuất bản nháp | Đây là phán đoán product, không phải tuyên bố của OpenAI; Yến cần phản biện bằng evidence và use case của nhóm. |
| Xác nhận nguồn trước khi nộp | Thành viên phụ trách | Phạm Hải Yến phải tự mở lại hai link OpenAI, kiểm tra nội dung và ghi nhận ngày truy cập theo yêu cầu môn học. |
