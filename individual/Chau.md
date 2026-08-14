# Báo cáo cá nhân — ChatGPT Product Teardown

**Nhóm:** Track 1

**Thành viên:** Huỳnh Thị Hải Châu — 2A202601912
**Phạm vi phụ trách:** 08/2023 — ChatGPT Enterprise; 11/2023 — GPTs.

## §1. Hai cột mốc được giao

| Thời điểm | Quyết định sản phẩm và bằng chứng | Context lúc đó | Nguyên lý product |
|---|---|---|---|
| 08/2023 | **ChatGPT Enterprise.** Ngày 28/08/2023, OpenAI bổ sung enterprise privacy/security, SSO, admin console, usage insights, context dài hơn và Advanced Data Analysis. OpenAI tuyên bố không train model bằng business data hoặc conversation của khách hàng Enterprise. Nguồn: [C1 — OpenAI, “Introducing ChatGPT Enterprise”, 28/08/2023](https://openai.com/index/introducing-chatgpt-enterprise/). | Adoption đang dịch từ cá nhân sang tổ chức, nơi người mua cần governance và deployment chứ không chỉ model quality. Microsoft đã công bố Bing Chat Enterprise với commercial data protection trước đó. Nguồn context: [C3 — Microsoft, “Furthering our AI ambitions…”, 18/07/2023](https://blogs.microsoft.com/blog/2023/07/18/furthering-our-ai-ambitions-announcing-bing-chat-enterprise-and-microsoft-365-copilot-pricing/). | **Trust mở khóa segment:** security, privacy, admin và organizational rollout là phần cốt lõi của enterprise product, không phải phụ kiện quanh model. |
| 11/2023 | **GPTs.** Ngày 06/11/2023, OpenAI cho phép user tạo phiên bản ChatGPT theo mục đích cụ thể bằng instructions, extra knowledge và capability như web search, image hoặc data analysis; không cần code. Nguồn: [C2 — OpenAI, “Introducing GPTs”, 06/11/2023](https://openai.com/index/introducing-gpts/). | Một assistant general-purpose khó bao phủ mọi domain. Cùng giai đoạn, Microsoft công bố Copilot Studio để doanh nghiệp tùy biến và xây copilot riêng, cho thấy specialization đang trở thành lớp sản phẩm cạnh tranh. Nguồn context: [C4 — Microsoft, “Announcing Microsoft Copilot Studio”, 15/11/2023](https://www.microsoft.com/en-us/microsoft-copilot/blog/copilot-studio/announcing-microsoft-copilot-studio-customize-copilot-for-microsoft-365-and-build-your-own-standalone-copilots/). | **Platform hóa expertise:** nền tảng cung cấp model, tools và distribution; domain expert đóng gói knowledge và workflow thành assistant chuyên biệt. |

**Vì sao giữ hai mốc này:** Enterprise thay đổi buyer, yêu cầu trust và cách triển khai; GPTs thay đổi supply side bằng cách cho community tạo specialization. Đây là hai quyết định về segment và platform, không chỉ là model upgrade.

### Kết quả kiểm tra fact

| Fact cần kiểm tra | Kết quả |
|---|---|
| ChatGPT Enterprise ra mắt ngày 28/08/2023 | **Đúng.** [C1] ghi rõ ngày và availability. |
| Enterprise chỉ là GPT‑4 nhanh hơn | **Không đúng.** [C1] còn nêu privacy, security, admin, analytics, SSO và deployment. |
| OpenAI nói không train trên business data/conversation Enterprise | **Đúng theo chính sách được [C1] công bố tại thời điểm launch.** Đây không phải audit độc lập. |
| GPTs ra mắt ngày 06/11/2023 | **Đúng.** [C2] nói user có thể bắt đầu tạo và chia sẻ GPT. |
| Tạo GPT bắt buộc phải code | **Không đúng.** [C2] mô tả cách tạo bằng hội thoại, instructions, knowledge và capability. |
| GPT Store đã mở GA cùng ngày 06/11 | **Không đúng.** Bài launch nói Store sẽ đến sau; GPT Store thực tế là một mốc riêng. Memo không nên gộp availability của GPTs với Store. |

## §2. Tệp user và JTBD

| | Enterprise | GPTs |
|---|---|---|
| Tệp user | CIO/IT/admin, security/legal, team lead và knowledge worker trong tổ chức. | Domain expert, educator, consultant, team vận hành và maker không nhất thiết biết code. |
| JTBD | “Khi muốn đưa AI vào công việc của nhiều nhân viên, cho tôi triển khai có kiểm soát, bảo vệ dữ liệu và quản lý access.” | “Khi có quy trình hoặc kiến thức chuyên môn lặp lại, cho tôi đóng gói nó thành assistant để bản thân hoặc người khác dùng nhất quán.” |
| Cách làm trước đó | Nhân viên dùng tài khoản consumer rời rạc hoặc tổ chức tự xây wrapper và policy. | Copy/paste prompt dài, dùng Custom Instructions hoặc thuê developer làm ứng dụng riêng. |

**Switching cost — 4 forces**

- **Push:** shadow AI, thiếu policy, prompt lặp lại và knowledge phân tán.
- **Pull:** workspace quản trị được; GPT chuyên biệt có instructions/knowledge cố định và dễ chia sẻ.
- **Anxiety:** data leakage, GPT chất lượng thấp, action không an toàn và ownership của knowledge.
- **Habit:** Microsoft 365, Google Workspace, SaaS ngành và quy trình nội bộ đã gắn sâu với dữ liệu tổ chức.

## §3. Ba dự đoán 6–12 tháng

### Dự đoán 1 — Enterprise controls đi vào từng agent và từng tool

Admin sẽ cần policy theo connector, action, data source và nhóm user, không chỉ quản lý seat. Lập luận đi từ Enterprise governance tới Agent/Work có khả năng hành động.

### Dự đoán 2 — GPTs dịch từ “prompt package” sang workflow package

GPT chuyên biệt sẽ có giá trị hơn khi đi kèm data, evaluation, permissions và action; một prompt đơn lẻ ngày càng dễ sao chép và khó tạo moat.

### Dự đoán 3 — Distribution nội bộ quan trọng hơn marketplace công khai với nhiều use case

Doanh nghiệp cần assistant gắn với knowledge riêng và policy riêng. Vì vậy, deployment nội bộ, discoverability và usage analytics có thể tạo giá trị bền hơn leaderboard công khai.

## §4. Danh mục nguồn

1. **[C1] Nguồn fact chính:** OpenAI — “Introducing ChatGPT Enterprise” — 28/08/2023 — https://openai.com/index/introducing-chatgpt-enterprise/
2. **[C2] Nguồn fact chính:** OpenAI — “Introducing GPTs” — 06/11/2023 — https://openai.com/index/introducing-gpts/
3. **[C3] Nguồn context:** Microsoft — “Furthering our AI ambitions—announcing Bing Chat Enterprise and Microsoft 365 Copilot pricing” — 18/07/2023 — https://blogs.microsoft.com/blog/2023/07/18/furthering-our-ai-ambitions-announcing-bing-chat-enterprise-and-microsoft-365-copilot-pricing/
4. **[C4] Nguồn context:** Microsoft — “Announcing Microsoft Copilot Studio” — 15/11/2023 — https://www.microsoft.com/en-us/microsoft-copilot/blog/copilot-studio/announcing-microsoft-copilot-studio-customize-copilot-for-microsoft-365-and-build-your-own-standalone-copilots/

## §5. AI Log

| Hạng mục | AI hỗ trợ | Phần Châu thực hiện và kiểm chứng |
|---|---|---|
| Chọn hai cột mốc và nguồn | Đề xuất thêm từ khóa và một số nguồn tham khảo. | Châu chọn Enterprise và GPTs vì chúng thể hiện hai thay đổi lớn về segment và platform; đồng thời chọn [C1]–[C4] làm nguồn fact và context. |
| Kiểm chứng fact | Hỗ trợ sắp xếp các claim thành bảng để rà soát, không quyết định claim cuối. | Châu tự đọc từng nguồn, đối chiếu ngày ra mắt, capability, chính sách dữ liệu và phân biệt GPTs với GPT Store. |
| Phân tích product | Đề xuất câu hỏi phản biện và một số cách diễn đạt. | Châu phát triển lập luận về trust, governance, platform hóa, moat, JTBD và switching cost từ evidence đã chọn. |
| Dự đoán và biên tập bản cuối | Hỗ trợ kiểm tra tính nhất quán của thuật ngữ và cấu trúc. | Châu chọn ba dự đoán, viết lại nội dung, kiểm tra nguồn dẫn và chịu trách nhiệm cho kết luận cuối cùng. |
