# Báo cáo cá nhân — ChatGPT Product Teardown

**Nhóm:** Track 1

**Thành viên:** Phạm Hải Yến — 2A202601152
**Phạm vi phụ trách:** 05/2024 — GPT‑4o; 10/2024 — ChatGPT Search.

## §1. Hai cột mốc được giao

| Thời điểm | Quyết định sản phẩm và bằng chứng | Context lúc đó | Nguyên lý product |
|---|---|---|---|
| 05/2024 | **GPT‑4o.** Ngày 13/05/2024, OpenAI giới thiệu model end-to-end across text, vision và audio. Hãng công bố audio response thấp nhất 232 ms, trung bình 320 ms. Cần tách capability demo khỏi rollout: text/image input và text output được mở trước; audio rollout dần. Nguồn: [Y1 — OpenAI, “Hello GPT‑4o”, 13/05/2024](https://openai.com/index/hello-gpt-4o/). | Voice Mode cũ dùng pipeline speech-to-text → model → text-to-speech, với độ trễ OpenAI công bố là 2,8 giây cho GPT‑3.5 và 5,4 giây cho GPT‑4. Google trước đó đã công bố Gemini 1.5 với multimodality và context thử nghiệm đến 1 triệu token. Nguồn context: [Y4 — Google, “Our next-generation model: Gemini 1.5”, 15/02/2024](https://blog.google/innovation-and-ai/products/google-gemini-next-generation-model-february-2024/). | **Interaction quality:** đúng chưa đủ; assistant còn phải nhanh, tự nhiên và hiểu nhiều modality. Capability chỉ thành product value khi đi cùng UX, serving và rollout. |
| 10/2024 | **ChatGPT Search.** Ngày 31/10/2024, OpenAI đưa web search vào ChatGPT. Hệ thống có thể tự search hoặc để user kích hoạt, dùng context hội thoại và trả lời kèm source links. Access ban đầu dành cho Plus, Team và SearchGPT waitlist, không phải mọi user. Nguồn: [Y2 — OpenAI, “Introducing ChatGPT search”, 31/10/2024](https://openai.com/index/introducing-chatgpt-search/). | Đây là kết quả của SearchGPT prototype thử với nhóm nhỏ user và publisher từ 25/07/2024. Ba ngày trước launch, Google công bố AI Overviews mở rộng hơn 100 quốc gia. Nguồn: [Y3 — OpenAI, “SearchGPT Prototype”, 25/07/2024](https://openai.com/index/searchgpt-prototype/) và [Y5 — Google, “AI Overviews in Search are coming to more places around the world”, 28/10/2024](https://blog.google/products-and-platforms/products/search/ai-overviews-search-october-2024/). | **Current + verifiable:** câu trả lời cần mới và truy nguyên được. **Vòng lặp học:** prototype → feedback → tích hợp vào core product. Citation tăng khả năng kiểm tra nhưng không tự bảo đảm nguồn đúng. |

**Vì sao giữ hai mốc này:** GPT‑4o thay đổi interaction model; Search thay đổi nguồn tri thức và workflow research. Cả hai tác động trực tiếp tới JTBD, mạnh hơn một model refresh chỉ đổi benchmark.

### Kết quả kiểm tra fact

| Fact cần kiểm tra | Kết quả |
|---|---|
| GPT‑4o công bố ngày 13/05/2024 | **Đúng.** [Y1] ghi rõ ngày; [Y6] còn lưu snapshot gpt-4o-2024-05-13. |
| Audio phản hồi trung bình khoảng 320 ms | **Đúng theo số OpenAI công bố**, không phải latency bảo đảm cho mọi phiên. |
| Full audio/voice được mở cho mọi user ngay ngày launch | **Không đúng.** Capability được demo nhưng audio rollout sau; text/image được mở trước. |
| ChatGPT Search ra mắt ngày 31/10/2024 | **Đúng.** [Y2] ghi rõ ngày. |
| Search mở cho mọi user ngay ngày 31/10 | **Không đúng.** [Y2] ghi rollout theo tier; các đợt mở rộng được cập nhật sau. |
| SearchGPT là một sản phẩm GA độc lập | **Không đúng.** [Y3] gọi đây là temporary prototype và dự kiến đưa phần tốt nhất vào ChatGPT. |
| AI Overviews mở rộng hơn 100 quốc gia ngày 28/10/2024 | **Đúng theo Google.** Con số hơn 1 tỷ user/tháng là dự kiến của Google tại thời điểm công bố. |

## §2. Tệp user và JTBD

| | GPT‑4o | ChatGPT Search |
|---|---|---|
| Tệp user | Power user, developer, creator và người dùng mobile/voice muốn truyền context nhanh hơn text. | Knowledge worker, sinh viên và researcher cần thông tin thay đổi và nguồn để kiểm tra. |
| JTBD | “Khi text quá chậm hoặc thiếu context, cho tôi nói, cho AI xem và tiếp tục hội thoại tự nhiên.” | “Khi cần hiểu một vấn đề có thông tin mới, hãy tìm, tổng hợp và chỉ nguồn để tôi ra quyết định nhanh hơn.” |
| Cách làm trước đó | Gõ text, upload ảnh theo luồng riêng, dùng voice pipeline có độ trễ hoặc đổi app. | Google → mở nhiều trang → đọc → ghi chú → tự tổng hợp → quay lại công cụ viết. |

**Switching cost — 4 forces**

- **Push:** text và workflow nhiều tab làm mất thời gian, context và nhịp suy nghĩ.
- **Pull:** một interface nhận nhiều modality, giữ context và trả kết quả có nguồn.
- **Anxiety:** hallucination, source quality, privacy của audio/image và nhầm synthesis với fact.
- **Habit:** Google, browser, Office, IDE và công cụ chuyên biệt đã có trust/dữ liệu.

## §3. Ba dự đoán 6–12 tháng

### Dự đoán 1 — Multimodal trở thành routing mặc định

User sẽ ít phải chọn riêng voice, vision hay search; hệ thống tự phối hợp modality theo task. GPT‑4o hợp nhất interaction, còn Search cho thấy ChatGPT đã có thể tự quyết định khi cần retrieval.

### Dự đoán 2 — Trust layer trở thành điểm cạnh tranh chính

Citation provenance, source comparison, privacy và control retrieval sẽ được productize rõ hơn. Khi định nghĩa “tốt” là current + verifiable, câu trả lời trôi chảy nhưng nguồn yếu không đủ giá trị.

### Dự đoán 3 — Search tiến từ answer sang deliverable

Research sẽ ngày càng được đưa thẳng vào report, sheet hoặc slide. Hai mốc 2024 giảm input/research friction; bước tiếp theo hợp lý là giảm công đoạn biến research thành output.

## §4. Danh mục nguồn

1. **[Y1] Nguồn fact chính:** OpenAI — “Hello GPT‑4o” — 13/05/2024 — https://openai.com/index/hello-gpt-4o/
2. **[Y2] Nguồn fact chính:** OpenAI — “Introducing ChatGPT search” — 31/10/2024 — https://openai.com/index/introducing-chatgpt-search/
3. **[Y3] Nguồn prototype:** OpenAI — “SearchGPT Prototype” — 25/07/2024 — https://openai.com/index/searchgpt-prototype/
4. **[Y4] Nguồn context:** Google — “Our next-generation model: Gemini 1.5” — 15/02/2024 — https://blog.google/innovation-and-ai/products/google-gemini-next-generation-model-february-2024/
5. **[Y5] Nguồn context:** Google — “AI Overviews in Search are coming to more places around the world” — 28/10/2024 — https://blog.google/products-and-platforms/products/search/ai-overviews-search-october-2024/
6. **[Y6] Nguồn đối chiếu model:** OpenAI Docs — “GPT‑4o Model” — https://developers.openai.com/api/docs/models/gpt-4o
7. **[Y7] Báo chí độc lập:** Axios, Ina Fried — “OpenAI debuts new model with enhanced real-time voice abilities” — 13/05/2024 — https://www.axios.com/2024/05/13/openai-google-chatgpt-ai
8. **[Y8] Báo chí độc lập:** Axios, Ina Fried — “OpenAI gives ChatGPT its own search engine” — 31/10/2024 — https://www.axios.com/2024/10/31/chatgpt-search-engine-openai
9. **[Y9] Tín hiệu cộng đồng:** Hacker News — “GPT‑4o” — 13/05/2024 — https://news.ycombinator.com/item?id=40345775
10. **[Y10] Tín hiệu cộng đồng:** Hacker News — “ChatGPT Search” — 31/10/2024 — https://news.ycombinator.com/item?id=42008569

## §5. AI Log

| Hạng mục | AI hỗ trợ | Phần Phạm Hải Yến tư duy, thực hiện và chịu trách nhiệm |
|---|---|---|
| Chọn hai cột mốc và câu hỏi cần trả lời | Hỗ trợ hệ thống hóa thông tin và gợi ý các khía cạnh cần kiểm tra như capability, rollout, user và bối cảnh cạnh tranh. | Hai mốc GPT‑4o và ChatGPT Search do nhóm phân công. Yến xác định lý do giữ chúng: GPT‑4o thay đổi cách user tương tác, còn Search thay đổi nguồn tri thức và workflow research; từ đó đặt câu hỏi cần chứng minh cho từng mốc. |
| Chọn nguồn và kiểm chứng fact | Hỗ trợ tập hợp link, chuẩn hóa tên bài/ngày và lập danh sách claim để kiểm tra. | Yến cần trực tiếp mở [Y1]–[Y10], ưu tiên [Y1]–[Y5], đối chiếu ngày, capability và phạm vi rollout trước khi xác nhận bản nộp. Yến chịu trách nhiệm phân biệt demo với availability, nguồn fact với nguồn context, và không dùng HN như bằng chứng đại diện cho toàn bộ user. |
| Xây dựng nguyên lý, JTBD và switching cost | Hỗ trợ đề xuất cách diễn đạt và câu hỏi phản biện. | Yến chủ động nối evidence với vấn đề của user để lập luận về interaction quality, current + verifiable, prototype learning loop và bốn lực switching cost. Đây là phán đoán product của Yến, không phải kết luận có sẵn trong nguồn. |
| Xây dựng dự đoán và hoàn thiện báo cáo | Hỗ trợ kiểm tra cấu trúc, tính nhất quán thuật ngữ và lỗi diễn đạt. | Yến chọn ba dự đoán, kiểm tra từng lập luận có dẫn ngược về hai mốc và tệp user, sửa hoặc loại phần suy diễn quá mức, kiểm tra lại link rồi chịu trách nhiệm cho nội dung cuối cùng. |
