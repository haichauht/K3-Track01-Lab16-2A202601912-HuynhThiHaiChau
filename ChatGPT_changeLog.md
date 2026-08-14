# ChatGPT Product Changelog — Timeline, bằng chứng và nguyên lý
## Tài liệu nghiên cứu nội bộ/phụ lục evidence
**Track 1 — AI Product · Step 1**

**Phiên bản kiểm tra:** 14/08/2026
**Phạm vi:** ChatGPT như một sản phẩm end-user; không phải toàn bộ OpenAI API.

## 1. Câu hỏi nghiên cứu và thesis

**Câu hỏi:** Những quyết định sản phẩm nào đã thay đổi interaction, segment, platform hoặc unit of value của ChatGPT?

**Thesis:** ChatGPT tiến hóa từ **conversation → tools → workplace → specialization → natural interaction → fresh information → delegation → finished work**. Định nghĩa sản phẩm “tốt” vì vậy dịch từ chất lượng câu trả lời sang chất lượng kết quả công việc.

## 2. Phương pháp và chuẩn trích nguồn

### 2.1. Thứ bậc bằng chứng

| Cấp | Loại nguồn | Dùng để làm gì | Không dùng để làm gì |
|---|---|---|---|
| A | Changelog, release note hoặc bài launch chính thức | Xác nhận ngày, feature, rollout, positioning công khai | Không tự chứng minh adoption, moat hay nguyên nhân nội bộ |
| B | Product blog của đối thủ, tài liệu kỹ thuật, báo chí độc lập | Đối chiếu bối cảnh thị trường và cách launch được diễn giải | Không thay nguồn gốc khi xác nhận feature |
| C | Hacker News, Reddit, Product Hunt, App Store history | Tìm tín hiệu định tính về kỳ vọng, confusion và friction | Không đại diện toàn bộ user; không xác nhận ngày nếu thiếu snapshot |

### 2.2. Cách ghi thống nhất

Mỗi citation ghi theo mẫu: **[Mã] Đơn vị/tác giả — “Tên tài liệu” — ngày xuất bản — URL**. Nếu trang động không có ngày ổn định, ghi ngày truy cập. Fact, context và suy luận PM được đặt ở các cột riêng.

## 3. Thành viên và phân công

| Thành viên | Mã sinh viên | Hai mốc phụ trách | Báo cáo riêng |
|---|---|---|---|
| Nguyễn Tuấn Vũ | 2A202601845 | ChatGPT launch; Plugins | [individual/Vu.md](individual/Vu.md) |
| Phạm Hải Yến | 2A202601152 | GPT‑4o; ChatGPT Search | [individual/Yen.md](individual/Yen.md) |
| Huỳnh Thị Hải Châu | 2A202601912 | ChatGPT Enterprise; GPTs | [individual/Chau.md](individual/Chau.md) |
| Mai Hồng Sơn | 2A202601921 | ChatGPT Agent; ChatGPT Work | [individual/Son.md](individual/Son.md) |

## 4. Timeline 8 quyết định sản phẩm

| Ngày | Quyết định sản phẩm — fact đã kiểm tra | Context | Nguyên lý do nhóm suy luận | Nguồn | Chủ nguồn |
|---|---|---|---|---|---|
| 30/11/2022 | ChatGPT ra mắt dưới dạng research preview miễn phí, dùng conversational interface và chủ động thu feedback. | Capability LLM đã tồn tại nhưng JTBD/failure mode đại trà chưa rõ; AI coding như Copilot đã chứng minh một vertical use case. | **Vòng lặp học:** interface dễ thử và distribution tạo learning loop từ usage thật. | [P1], [B1] | Nguyễn Tuấn Vũ |
| 23/03/2023 | Plugins cho ChatGPT truy cập thông tin mới, chạy computation và gọi third-party services; rollout bắt đầu với nhóm nhỏ. | Model thuần bị giới hạn bởi training data và output text; AI search đã tăng cạnh tranh retrieval. | **Model capability → product capability:** intelligence cần data, tools và workflow; action kéo theo permission/safety. | [P2], [B2] | Nguyễn Tuấn Vũ |
| 28/08/2023 | Enterprise thêm privacy/security, SSO, admin, analytics và deployment cho tổ chức. | Buyer chuyển từ individual sang organization; Microsoft đã nhấn mạnh commercial data protection cho enterprise AI. | **Trust mở khóa segment:** governance là phần của core product, không phải lớp phụ. | [P3], [B3] | Huỳnh Thị Hải Châu |
| 06/11/2023 | GPTs cho phép tạo ChatGPT chuyên biệt bằng instructions, knowledge và capabilities mà không cần code. | Một assistant chung không bao phủ mọi domain; các nền tảng cạnh tranh cũng mở lớp customization/copilot builder. | **Platform hóa expertise:** platform cung cấp model/tools/distribution; domain expert cung cấp specialization. | [P4], [B4] | Huỳnh Thị Hải Châu |
| 13/05/2024 | GPT‑4o hợp nhất text, vision và audio theo hướng end-to-end; OpenAI công bố audio response trung bình 320 ms. Text/image rollout trước, voice đầy đủ rollout sau. | Multimodal và latency trở thành mặt trận cạnh tranh; Gemini 1.5 đã nhấn mạnh multimodality/long context. | **Interaction quality:** đúng chưa đủ; assistant phải nhanh, tự nhiên và nhận nhiều modality. | [P5], [D1], [B5], [B6] | Phạm Hải Yến |
| 31/10/2024 | Search được tích hợp vào ChatGPT, có auto/manual routing và source links; access ban đầu theo tier. | SearchGPT đã thử với nhóm nhỏ; AI Overviews mở rộng hơn 100 quốc gia ba ngày trước launch. | **Current + verifiable:** retrieval, synthesis và citation đi vào cùng conversation; prototype giảm rủi ro trước core integration. | [P6], [P7], [B7], [B8] | Phạm Hải Yến |
| 17/07/2025 | Agent hợp nhất Operator, Deep Research và ChatGPT; dùng virtual computer, chuyển giữa reasoning/action và xin quyền cho action hệ trọng. | Computer-use agent đã trở thành hướng cạnh tranh; action làm cost of error cao hơn answer sai. | **Answer → outcome:** task completion là unit of value; supervision và recoverability là quality attribute. | [P8], [B9] | Mai Hồng Sơn |
| 09/07/2026 | Work làm qua app/file, ở lại với project nhiều giờ và tạo slide, sheet, doc hoặc web app có thể review. | Product surface dịch từ phiên chat sang project/workflow và finished materials. | **Finished work:** đo successful task và usable artifact; moat nằm ở context, tools, governance và workflow. | [P9], [D2] | Mai Hồng Sơn |

## 5. Evidence ledger

| Mốc | Claim trọng yếu | Trạng thái | Cảnh báo diễn giải |
|---|---|---|---|
| ChatGPT launch | 30/11/2022; research preview; free; lấy feedback | Đã đối chiếu [P1] | Không gọi đây là launch của ChatGPT Plus hoặc GA trả phí |
| Plugins | Initial support ngày 23/03/2023; rollout dần | Đã đối chiếu [P2] | Không viết “mở cho mọi user” hoặc “chỉ có browsing” |
| Enterprise | Launch 28/08/2023; security/privacy/admin/deployment | Đã đối chiếu [P3] | “Không train business data” là chính sách hãng công bố, không phải audit độc lập |
| GPTs | Tạo/share custom ChatGPT không cần code từ 06/11/2023 | Đã đối chiếu [P4] | GPT Store là mốc availability riêng; không nói Store GA cùng ngày |
| GPT‑4o | Capability end-to-end; 232 ms thấp nhất/320 ms trung bình theo hãng | Đã đối chiếu [P5], [D1] | Demo capability không đồng nghĩa full voice rollout ngày đầu |
| Search | Launch 31/10/2024; auto/manual search; source links; tiered rollout | Đã đối chiếu [P6], [P7] | Citation không bảo đảm mọi nguồn đúng; SearchGPT là prototype |
| Agent | Launch 17/07/2025; reasoning + action + virtual computer + control | Đã đối chiếu [P8] | Không mô tả agent là tự trị hoàn toàn hoặc luôn đúng |
| Work | Launch 09/07/2026; app/file context; long-running project; finished materials | Đã đối chiếu [P9], [D2] | Không suy diễn capability thành cam kết hoàn thành mọi task |

## 6. Bằng chứng theo chủ nguồn

### 6.1. Nguyễn Tuấn Vũ — product surface và tools

- **Fact:** [P1] và [P2] xác nhận launch/research preview và initial plugin support.
- **Context:** [B1] cho thấy AI đã có vertical utility trong coding; [B2] cho thấy conversational retrieval tăng cạnh tranh.
- **Suy luận:** Launch biến model thành product/learning surface; Plugins biến response thành bước đầu của action.
- **User/JTBD:** Early adopter muốn đi nhanh từ câu hỏi tới draft/code; power user muốn giảm copy/paste giữa dữ liệu, computation và app.

### 6.2. Huỳnh Thị Hải Châu — enterprise và platform

- **Fact:** [P3] xác nhận security/privacy/admin; [P4] xác nhận GPTs có instructions, knowledge và capability, không cần code.
- **Context:** [B3] và [B4] cho thấy enterprise protection và copilot customization là hướng cạnh tranh chung.
- **Suy luận:** Trust mở buyer tổ chức; GPTs phân phối khả năng specialization cho domain expert.
- **User/JTBD:** IT/admin cần deployment có kiểm soát; domain expert cần đóng gói knowledge/workflow thành assistant nhất quán.

### 6.3. Phạm Hải Yến — multimodal và current information

- **Fact:** [P5] xác nhận architecture/capability và latency do hãng công bố; [P6]/[P7] xác nhận Search và prototype.
- **Context:** [B5]–[B8] đối chiếu multimodal/search competition và rollout.
- **Suy luận:** Interaction quality và current + verifiable trở thành hai lớp chất lượng mới.
- **User/JTBD:** User muốn truyền context tự nhiên hơn text và research thông tin mới mà vẫn mở được nguồn.

### 6.4. Mai Hồng Sơn — delegation và finished work

- **Fact:** [P8] xác nhận unified agentic system và user control; [P9] xác nhận long-running work và finished materials.
- **Context:** [B9] cho thấy computer use là hướng cạnh tranh; [D2] cho thấy product hiện được trình bày theo workflow/deliverable.
- **Suy luận:** Unit of value đi từ answer tới task completion rồi tới artifact dùng được.
- **User/JTBD:** Knowledge worker muốn giao goal, giám sát action và nhận output có thể review/chỉnh sửa.

## 7. Các mốc không chọn và lý do

| Mốc | Lý do không nằm trong 8 mốc chính |
|---|---|
| ChatGPT Plus; GPT‑4 trong ChatGPT | Quan trọng về monetization/model quality nhưng thay đổi product thesis yếu hơn Plugins/Enterprise trong giới hạn 8 mốc |
| Voice/Image 2023; Memory; Canvas | Có ý nghĩa UX nhưng hướng tương ứng được GPT‑4o, Search hoặc Work đại diện rõ hơn |
| Operator; Deep Research | Là precursor trực tiếp của Agent; tách riêng sẽ lặp direction research/action → delegation |
| Các model refresh GPT‑5.x | Capability tăng nhưng không thể hiện product decision rõ bằng Work, vốn đổi unit of value |

## 8. Danh mục nguồn

### 8.1. Nguồn fact chính — cấp A

1. **[P1]** OpenAI — “Introducing ChatGPT” — 30/11/2022 — https://openai.com/index/chatgpt/
2. **[P2]** OpenAI — “ChatGPT plugins” — 23/03/2023 — https://openai.com/index/chatgpt-plugins/
3. **[P3]** OpenAI — “Introducing ChatGPT Enterprise” — 28/08/2023 — https://openai.com/index/introducing-chatgpt-enterprise/
4. **[P4]** OpenAI — “Introducing GPTs” — 06/11/2023 — https://openai.com/index/introducing-gpts/
5. **[P5]** OpenAI — “Hello GPT‑4o” — 13/05/2024 — https://openai.com/index/hello-gpt-4o/
6. **[P6]** OpenAI — “SearchGPT Prototype” — 25/07/2024 — https://openai.com/index/searchgpt-prototype/
7. **[P7]** OpenAI — “Introducing ChatGPT search” — 31/10/2024 — https://openai.com/index/introducing-chatgpt-search/
8. **[P8]** OpenAI — “Introducing ChatGPT agent: bridging research and action” — 17/07/2025 — https://openai.com/index/introducing-chatgpt-agent/
9. **[P9]** OpenAI — “ChatGPT is now a partner for your most ambitious work” — 09/07/2026 — https://openai.com/index/chatgpt-for-your-most-ambitious-work/

### 8.2. Nguồn documentation — cấp A/B

1. **[D1]** OpenAI Docs — “GPT‑4o Model” — truy cập 14/08/2026 — https://developers.openai.com/api/docs/models/gpt-4o
2. **[D2]** OpenAI Docs — “ChatGPT use cases” — truy cập 14/08/2026 — https://learn.chatgpt.com/use-cases
3. **[D3]** OpenAI Help Center — “ChatGPT agent release notes” — https://help.openai.com/en/articles/11794368-chatgpt-agent-release-notes

### 8.3. Nguồn context/đối chiếu — cấp B

1. **[B1]** GitHub — “GitHub Copilot is generally available to all developers” — 21/06/2022 — https://github.blog/news-insights/product-news/github-copilot-is-generally-available-to-all-developers/
2. **[B2]** Microsoft — “Reinventing search with a new AI-powered Microsoft Bing and Edge” — 07/02/2023 — https://blogs.microsoft.com/blog/2023/02/07/reinventing-search-with-a-new-ai-powered-microsoft-bing-and-edge-your-copilot-for-the-web/
3. **[B3]** Microsoft — “Furthering our AI ambitions…” — 18/07/2023 — https://blogs.microsoft.com/blog/2023/07/18/furthering-our-ai-ambitions-announcing-bing-chat-enterprise-and-microsoft-365-copilot-pricing/
4. **[B4]** Microsoft — “Announcing Microsoft Copilot Studio” — 15/11/2023 — https://www.microsoft.com/en-us/microsoft-copilot/blog/copilot-studio/announcing-microsoft-copilot-studio-customize-copilot-for-microsoft-365-and-build-your-own-standalone-copilots/
5. **[B5]** Google — “Our next-generation model: Gemini 1.5” — 15/02/2024 — https://blog.google/innovation-and-ai/products/google-gemini-next-generation-model-february-2024/
6. **[B6]** Axios, Ina Fried — “OpenAI debuts new model with enhanced real-time voice abilities” — 13/05/2024 — https://www.axios.com/2024/05/13/openai-google-chatgpt-ai
7. **[B7]** Google — “AI Overviews in Search are coming to more places around the world” — 28/10/2024 — https://blog.google/products-and-platforms/products/search/ai-overviews-search-october-2024/
8. **[B8]** Axios, Ina Fried — “OpenAI gives ChatGPT its own search engine” — 31/10/2024 — https://www.axios.com/2024/10/31/chatgpt-search-engine-openai
9. **[B9]** Anthropic — “Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku” — 22/10/2024 — https://www.anthropic.com/news/3-5-models-and-computer-use

### 8.4. Nguồn cộng đồng — cấp C

1. Hacker News — “GPT‑4o” — 13/05/2024 — https://news.ycombinator.com/item?id=40345775
2. Hacker News — “ChatGPT Search” — 31/10/2024 — https://news.ycombinator.com/item?id=42008569
3. Product Hunt — ChatGPT archive — truy cập 14/08/2026 — https://www.producthunt.com/products/chatgpt
4. Apple App Store — ChatGPT Version History — truy cập 14/08/2026 — https://apps.apple.com/us/app/chatgpt/id6448311069

**Giới hạn:** Product Hunt và App Store là trang động, hiện không hiển thị ổn định toàn bộ history 2022–2024. Không dùng chúng để xác nhận launch date nếu thiếu snapshot có timestamp.

## 9. AI log và trách nhiệm kiểm chứng

| Công việc | Vai trò AI | Trách nhiệm của nhóm |
|---|---|---|
| Trích và chuẩn hóa timeline | AI tổng hợp | Mỗi owner mở lại hai nguồn cấp A được giao |
| Tìm context và community signal | AI đề xuất | Owner xác nhận đúng tên bài/ngày và không suy rộng community sample |
| Viết nguyên lý, JTBD, moat và prediction | AI tạo bản nháp | Nhóm phản biện và chịu trách nhiệm cho inference PM |
| Gộp memo | AI biên tập từ bốn báo cáo riêng | Cả nhóm kiểm tra memo không thêm fact ngoài evidence ledger |