# Memo Teardown — ChatGPT

**Nhóm:** Track 1 — AI Product
**Ngày rà soát:** 14/08/2026

## Thành viên và phân công nguồn

| Thành viên | Mã sinh viên | Hai mốc/nguồn chính phụ trách |
|---|---|---|
| Nguyễn Tuấn Vũ | 2A202601845 | ChatGPT launch; ChatGPT Plugins |
| Phạm Hải Yến | 2A202601152 | GPT-4o; ChatGPT Search |
| Hải Châu | 2A20260xxxx | ChatGPT Enterprise; GPTs |
| Mai Hồng Sơn | 2A20260xxxx | ChatGPT Agent; ChatGPT Work |

> Mỗi thành viên phải tự mở lại hai link mình phụ trách trước khi nộp. AI có thể tổng hợp, nhưng không thay thế bước kiểm chứng nguồn của thành viên.

**Vì sao chọn sản phẩm này:** ChatGPT thỏa cả ba tiêu chí: AI là trải nghiệm cốt lõi; có đủ nguồn công khai để dựng timeline trên sáu mốc; và JTBD có thể quan sát rõ từ “nhận câu trả lời” tới “giao mục tiêu và nhận finished work”. Phạm vi memo là ChatGPT như một sản phẩm end-user, không phải toàn bộ OpenAI API.

## §1. Timeline các quyết định sản phẩm lớn

| Thời điểm | Cập nhật | Context lúc đó | Nguyên lý | Chủ nguồn |
|---|---|---|---|---|
| 11/2022 | **ChatGPT research preview.** OpenAI đưa mô hình hội thoại thành sản phẩm miễn phí, dễ tiếp cận và chủ động thu feedback từ usage thật. [Nguồn OpenAI](https://openai.com/index/chatgpt/) | JTBD và failure modes của LLM trong sử dụng đại trà chưa rõ; research preview tạo lượng interaction cần thiết để khám phá use case thực. | **Vòng lặp học:** ship → observe → learn → improve. Distribution đồng thời là learning mechanism. | Nguyễn Tuấn Vũ |
| 03/2023 | **ChatGPT Plugins.** ChatGPT có thể truy cập thông tin mới, thực hiện computation và kết nối dịch vụ bên ngoài theo yêu cầu user. [Nguồn OpenAI](https://openai.com/index/chatgpt-plugins/) | Model thuần túy bị giới hạn bởi training data và mặc định chỉ sinh text; nhiều JTBD cần dữ liệu hiện tại và hành động trong tool. | **Model capability → product capability:** intelligence chỉ trở thành utility khi được nối với data, tools và workflow. | Nguyễn Tuấn Vũ |
| 08/2023 | **ChatGPT Enterprise.** OpenAI bổ sung privacy, security, SSO, admin console, analytics và khả năng triển khai ở quy mô tổ chức. [Nguồn OpenAI](https://openai.com/index/introducing-chatgpt-enterprise/) | Người mua chuyển từ individual user sang tổ chức; tiêu chuẩn “tốt” bổ sung governance, kiểm soát dữ liệu và khả năng vận hành. | **Trust mở khóa segment:** model là đầu vào; enterprise product cần wrapper gồm security, governance, deployment và organizational adoption. | Hải Châu |
| 11/2023 | **GPTs.** Người không cần code có thể tạo ChatGPT chuyên biệt bằng instructions, knowledge và actions. [Nguồn OpenAI](https://openai.com/index/introducing-gpts/) | Một assistant general-purpose không thể tự bao phủ mọi domain và workflow; domain expert có thể đóng gói hiểu biết thành use case cụ thể. | **Platformization:** OpenAI cung cấp model và distribution; ecosystem cung cấp specialization. GPT chỉ có prompt là wrapper mỏng, chưa tự tạo moat. | Hải Châu |
| 05/2024 | **GPT-4o.** Model end-to-end xử lý text, vision và audio; OpenAI công bố độ trễ audio trung bình khoảng 320 ms. Text/image được mở rộng trước, audio rollout dần. [Nguồn OpenAI](https://openai.com/index/hello-gpt-4o/) | Voice Mode cũ đi qua nhiều model và có độ trễ cao; interaction bằng text giới hạn tốc độ và lượng context user truyền cho AI. | **Định nghĩa “tốt” thay đổi:** đúng chưa đủ; assistant còn phải nhanh, tự nhiên và hiểu nhiều modality. | Phạm Hải Yến |
| 10/2024 | **ChatGPT Search.** ChatGPT có thể tự tìm web hoặc để user kích hoạt search, sau đó tổng hợp thông tin mới và dẫn link nguồn. [Nguồn OpenAI](https://openai.com/index/introducing-chatgpt-search/) | SearchGPT đã được dùng như prototype để lấy feedback trước khi khả năng search được đưa vào sản phẩm lõi. | **Current + verifiable:** câu trả lời cần cập nhật và truy nguyên được. Workflow nhiều tab được rút thành retrieve → synthesize → answer → cite trong một hội thoại. | Phạm Hải Yến |
| 07/2025 | **ChatGPT Agent.** OpenAI hợp nhất khả năng research nhiều bước và computer use; agent có thể chọn browser, terminal, connectors và tools để thực hiện task. [Nguồn OpenAI](https://openai.com/index/introducing-chatgpt-agent/) | Operator và Deep Research đã chứng minh hai phần riêng của workflow: thao tác và research. Product decision là orchestration chúng trong một trải nghiệm. | **“Tell me” → “Do it for me”:** đơn vị giá trị chuyển từ lời khuyên sang task completion; confirmation và supervision trở nên quan trọng hơn. | Mai Hồng Sơn |
| 07/2026 | **ChatGPT Work.** ChatGPT làm việc qua apps, files và context trong thời gian dài để tạo spreadsheet, slide, document và web app có thể sử dụng. [Nguồn OpenAI](https://openai.com/index/chatgpt-for-your-most-ambitious-work/) | Usage đã dịch từ task ngắn sang project nhiều bước và artifact hoàn chỉnh; chat đơn lẻ không còn là work surface đủ mạnh. | **Finished work:** thước đo chuyển từ answer quality sang successful task và usable deliverable. Moat tiềm năng nằm ở context, workflow, tools, governance và switching cost. | Mai Hồng Sơn |

**Vì sao chọn tám mốc này:** Mỗi mốc thay đổi ít nhất một trong bốn yếu tố: interaction, segment, platform hoặc đơn vị giá trị. Chuỗi quyết định tạo thesis nhất quán: **conversation → tools → workplace → specialization → natural interaction → fresh information → delegation → finished work**.

Các mốc Plus, GPT-4, Voice/Image 2023, Memory, Canvas, Operator và Deep Research vẫn quan trọng nhưng được loại khỏi tám mốc chính: hoặc chủ yếu là monetization/model refresh, hoặc đã được một mốc sau đại diện rõ hơn cho cùng hướng product.

## §2. Tệp user và JTBD

| | Early adopters 2022–2023 | Tệp hiện tại |
|---|---|---|
| Đặc điểm | Developer, student, creator và knowledge worker tự chủ cao; quen Google, Stack Overflow, Reddit và sẵn sàng thử công nghệ mới. | Cá nhân và tổ chức làm knowledge work; cần research, phân tích, viết, coding và tạo artifact qua nhiều nguồn dữ liệu/công cụ. |
| JTBD chính | “Khi bị kẹt ở một vấn đề hoặc blank page, giúp tôi đi nhanh từ câu hỏi tới explanation/code/draft để tôi tiếp tục công việc.” | “Khi có một goal cùng files và context, hãy research, phối hợp công cụ và trả lại một output tôi có thể kiểm tra, chỉnh sửa và sử dụng.” |
| Trước đó họ làm bằng cách nào | Search nhiều lần → mở nhiều trang → đọc documentation → tự tổng hợp → tự viết hoặc code. | Chuyển qua browser, email, docs, spreadsheet, BI/IDE và công cụ automation; tự copy/paste context và điều phối từng bước. |

**Dịch chuyển tệp:** Enterprise mở segment tổ chức; GPTs mở specialization; GPT-4o và Search giảm rào cản interaction/research; Agent và Work mở nhóm user muốn giao cả goal thay vì xin trợ giúp từng bước.

### Switching cost — map 4 forces

- **Push:** workflow cũ phân mảnh, tốn thời gian chuyển app, tìm kiếm, tổng hợp và dựng artifact.
- **Pull:** ChatGPT gom conversation, multimodal input, web, files, tools và artifact creation trong một context.
- **Anxiety:** hallucination, nguồn yếu, privacy, prompt injection và hậu quả thật khi agent hành động sai.
- **Habit:** Google, Microsoft 365, IDE, SaaS chuyên dụng và quy trình nội bộ đã có trust, dữ liệu và thói quen sử dụng.

Điều giữ user ở lại không chỉ là model: lịch sử/context, project files, integrations, workspace chung, governance và chi phí học lại workflow tạo switching cost mạnh hơn.

## §3. Ba dự đoán hướng đi trong 6–12 tháng tới

### Dự đoán 1 — Work trở thành product surface mặc định cho task dài

- **Loại:** mở rộng tính năng/segment.
- **Dự đoán:** Ranh giới giữa chat, research và agent mode tiếp tục mờ đi; user bắt đầu bằng goal, còn hệ thống tự chọn workflow.
- **Lập luận:** Timeline liên tục hấp thụ capability riêng lẻ vào sản phẩm lõi: Plugins → Search → Agent → Work.

### Dự đoán 2 — Trust và control trở thành lớp cạnh tranh bắt buộc

- **Loại:** moat/đe dọa Big Tech.
- **Dự đoán:** Citation provenance, approval, audit trail, permission theo tool và policy theo workspace sẽ được làm rõ hơn trong UX.
- **Lập luận:** Khi AI chuyển từ trả lời sang hành động, cost of error tăng từ “câu trả lời sai” thành thay đổi trên hệ thống thật.

### Dự đoán 3 — Thành công được đo bằng outcome thay vì số lượt chat

- **Loại:** mô hình sản phẩm/kiếm tiền.
- **Dự đoán:** Packaging và analytics sẽ dịch dần sang task completion, chất lượng artifact và thời gian công việc tiết kiệm được.
- **Lập luận:** ChatGPT Work đã đổi unit of value sang finished deliverable; seat hoặc message count đơn thuần không phản ánh đầy đủ giá trị đó.

## §4. AI Log và kiểm chứng

| Việc | AI làm hay nhóm làm? | Nhóm kiểm chứng/phán đoán lại thế nào? |
|---|---|---|
| Trích timeline và hyperlink từ PDF | AI | So với PDF gốc; kiểm tra đủ 8 link nguồn chính và đúng mốc. |
| Tổng hợp context và viết nguyên lý | AI đề xuất | Nhóm phân biệt fact có nguồn với inference PM; không trình bày moat/JTBD như phát ngôn của OpenAI. |
| Chọn 8 mốc, loại các mốc còn lại | Nhóm quyết định, AI hỗ trợ cấu trúc | Kiểm tra mỗi mốc có đổi product promise, segment, platform hoặc workflow. |
| Xác nhận nguồn trước khi nộp | Bốn thành viên | Mỗi người tự mở hai link được phân công, đối chiếu ngày/nội dung và ghi ngày truy cập. |

## Checklist trước khi nộp

- [ ] Nguyễn Tuấn Vũ đã mở và xác nhận hai nguồn.
- [ ] Phạm Hải Yến đã mở và xác nhận hai nguồn.
- [ ] Hải Châu đã mở và xác nhận hai nguồn.
- [ ] Mai Hồng Sơn đã mở và xác nhận hai nguồn.
- [ ] Thay hai mã sinh viên còn để dạng 2A20260xxxx.
- [ ] Nhóm thống nhất ba dự đoán là phán đoán của nhóm, không phải fact từ nguồn.
