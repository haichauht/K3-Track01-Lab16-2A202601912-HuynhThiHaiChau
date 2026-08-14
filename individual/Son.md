# Báo cáo cá nhân — ChatGPT Product Teardown

**Nhóm:** Track 1

**Thành viên:** Mai Hồng Sơn — 2A202601921
**Phạm vi phụ trách:** 07/2025 — ChatGPT Agent; 07/2026 — ChatGPT Work.

## §1. Hai cột mốc được giao

| Thời điểm | Quyết định sản phẩm và bằng chứng | Context lúc đó | Nguyên lý product |
|---|---|---|---|
| 07/2025 | **ChatGPT Agent.** Ngày 17/07/2025, OpenAI hợp nhất khả năng thao tác website của Operator, research của Deep Research và conversation của ChatGPT. Agent dùng virtual computer, có thể chuyển giữa reasoning và action, và yêu cầu quyền trước hành động hệ trọng. Nguồn: [S1 — OpenAI, “Introducing ChatGPT agent: bridging research and action”, 17/07/2025](https://openai.com/index/introducing-chatgpt-agent/). | Operator và Deep Research trước đó tách hai nửa của workflow: thao tác và tổng hợp. Anthropic cũng đã giới thiệu computer use cho Claude từ 10/2024, cho thấy computer-using agent trở thành hướng cạnh tranh chung. Nguồn context: [S4 — Anthropic, “Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku”, 22/10/2024](https://www.anthropic.com/news/3-5-models-and-computer-use). | **Answer → outcome:** đơn vị giá trị chuyển từ lời khuyên sang task completion. Khi AI hành động, supervision, confirmation và recoverability là một phần của quality. |
| 07/2026 | **ChatGPT Work.** Ngày 09/07/2026, OpenAI mô tả Work là agent có thể làm qua apps/files, ở lại với project trong nhiều giờ và biến goal thành slide, sheet, doc hoặc web app. User có thể theo dõi, trả lời câu hỏi, đổi hướng và duyệt action quan trọng. Nguồn: [S2 — OpenAI, “ChatGPT is now a partner for your most ambitious work”, 09/07/2026](https://openai.com/index/chatgpt-for-your-most-ambitious-work/). | Product surface dịch từ phiên chat/task ngắn sang project và artifact có thể review. Thư viện use case hiện tại của ChatGPT cũng tổ chức công việc theo workflow và deliverable như slide deck, report, dashboard và research memo. Nguồn context: [S3 — OpenAI Docs, “ChatGPT use cases”, truy cập 14/08/2026](https://learn.chatgpt.com/use-cases). | **Finished work:** chất lượng được đo ở output dùng được, provenance, khả năng chỉnh sửa và successful completion, không chỉ ở một response trôi chảy. |

**Vì sao giữ hai mốc này:** Agent là bước chuyển rõ từ “tell me” sang “do it”; Work mở rộng từ task completion thành môi trường làm knowledge work dài hạn. Hai mốc chốt thesis toàn timeline.

### Kết quả kiểm tra fact

| Fact cần kiểm tra | Kết quả |
|---|---|
| ChatGPT Agent ra mắt ngày 17/07/2025 | **Đúng.** [S1] ghi rõ ngày. |
| Agent là sự kết hợp của Operator và Deep Research | **Đúng theo [S1].** Bài launch gọi đây là natural evolution và mô tả unified agentic system. |
| Agent có toàn quyền hành động mà không cần user | **Không đúng.** [S1] nhấn mạnh permission trước action hệ trọng và khả năng interrupt/take over/stop. |
| ChatGPT Work ra mắt ngày 09/07/2026 | **Đúng.** [S2] ghi rõ ngày. |
| Work chỉ là đổi tên Agent | **Không đủ căn cứ.** [S2] mở rộng product promise sang app/file context, project nhiều giờ và finished materials; nên mô tả là bước mở rộng, không khẳng định chỉ rebrand. |
| Work bảo đảm mọi task đều hoàn thành chính xác | **Không đúng.** Nguồn mô tả capability và use case, không phải bảo đảm outcome cho mọi trường hợp. |

## §2. Tệp user và JTBD

| | Agent | Work |
|---|---|---|
| Tệp user | Power user và knowledge worker có task nhiều bước trên web, dữ liệu và công cụ. | Team và professional cần tạo artifact hoàn chỉnh qua nhiều app/file, có thể kéo dài hàng giờ. |
| JTBD | “Khi task đòi hỏi research và thao tác nhiều bước, hãy phối hợp công cụ và thực hiện dưới sự giám sát của tôi.” | “Khi có một goal cùng files và context, hãy ở lại với project, tạo deliverable có thể review và để tôi can thiệp khi cần.” |
| Cách làm trước đó | Tự search, copy dữ liệu, chạy code, sửa spreadsheet, tạo slide và chuyển app thủ công. | Chia project thành nhiều prompt/task, tự giữ trạng thái và ghép output của nhiều công cụ. |

**Switching cost — 4 forces**

- **Push:** điều phối nhiều bước và nhiều app tốn thời gian, dễ mất context.
- **Pull:** giao goal một lần, theo dõi tiến độ và nhận artifact có thể chỉnh sửa.
- **Anxiety:** action sai, prompt injection, permission quá rộng, provenance yếu và khó hoàn tác.
- **Habit:** browser, Office/Workspace, BI, IDE và quy trình review của team đã ổn định.

## §3. Ba dự đoán 6–12 tháng

### Dự đoán 1 — Chat, research và agent mode tiếp tục hội tụ

User sẽ bắt đầu bằng goal; hệ thống tự chọn khi nào cần trả lời, research, dùng computer hoặc tạo artifact. Agent và Work đã cho thấy hướng hợp nhất này.

### Dự đoán 2 — Audit trail và recovery trở thành feature hạng nhất

Khi cost of error tăng, product cần log nguồn, action, permission, checkpoint và undo rõ hơn. Trust sẽ được thiết kế vào workflow thay vì chỉ đặt trong policy.

### Dự đoán 3 — Packaging dịch về outcome

Các gói và analytics có khả năng nhấn mạnh task hoàn tất, artifact được chấp nhận và thời gian tiết kiệm thay vì chỉ số message. Đây là hệ quả của unit of value “finished work”.

## §4. Danh mục nguồn

1. **[S1] Nguồn fact chính:** OpenAI — “Introducing ChatGPT agent: bridging research and action” — 17/07/2025 — https://openai.com/index/introducing-chatgpt-agent/
2. **[S2] Nguồn fact chính:** OpenAI — “ChatGPT is now a partner for your most ambitious work” — 09/07/2026 — https://openai.com/index/chatgpt-for-your-most-ambitious-work/
3. **[S3] Nguồn use-case/context:** OpenAI Docs — “ChatGPT use cases” — truy cập 14/08/2026 — https://learn.chatgpt.com/use-cases
4. **[S4] Nguồn context đối thủ:** Anthropic — “Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku” — 22/10/2024 — https://www.anthropic.com/news/3-5-models-and-computer-use
5. **[S5] Release notes:** OpenAI Help Center — “ChatGPT agent release notes” — https://help.openai.com/en/articles/11794368-chatgpt-agent-release-notes

## §5. AI Log

| Việc | Ai làm? | Cách kiểm chứng |
|---|---|---|
| Tìm và hệ thống hóa thông tin về Agent, Work | AI hỗ trợ tìm nguồn, tổng hợp và đề xuất cấu trúc; Mai Hồng Sơn chọn nguồn và hoàn thiện nội dung | Kiểm tra lại ngày ra mắt, capability và các giới hạn của sản phẩm trực tiếp trên [S1], [S2] và [S5]. |
| Viết phân tích product (nguyên lý, JTBD, 4 forces, dự đoán) | Mai Hồng Sơn chịu trách nhiệm lập luận; AI hỗ trợ cách trình bày và câu hỏi phản biện | Các nhận định được trình bày là phân tích/inference của người viết, không phải tuyên bố chính thức của OpenAI hoặc Anthropic. |
| Kiểm tra nguồn context và cách sử dụng nguồn | Mai Hồng Sơn kiểm tra; AI hỗ trợ rà soát sự nhất quán giữa claim và nguồn dẫn | [S3] chỉ dùng để minh họa use case/product surface hiện tại, không dùng làm bằng chứng cho sự kiện launch trong quá khứ; [S4] chỉ dùng làm context cạnh tranh. |
| Biên tập bản cuối | Mai Hồng Sơn | Kiểm tra lại phạm vi được giao, liên kết nguồn, thuật ngữ và lỗi diễn đạt trước khi nộp. |
