# Báo cáo cá nhân — ChatGPT Product Teardown

**Nhóm:** Track 1

**Thành viên:** Nguyễn Tuấn Vũ — 2A202601845

**Phạm vi phụ trách:** 11/2022 — ChatGPT research preview; 03/2023 — ChatGPT Plugins.

**Ngày phân tích:** 14/08/2026

**Khung dự đoán:** 08/2026–08/2027.

## §1. Hai cột mốc được giao

| Thời điểm | Quyết định sản phẩm và bằng chứng | Context lúc đó | Nguyên lý product |
|---|---|---|---|
| 11/2022 | **ChatGPT research preview.** Ngày 30/11/2022, OpenAI phát hành ChatGPT dưới dạng bản thử nghiệm nghiên cứu miễn phí, sử dụng giao diện hội thoại trên web để thu thập phản hồi về điểm mạnh và điểm yếu của hệ thống. Nguồn: [V1 — OpenAI, “Introducing ChatGPT”, 30/11/2022](https://openai.com/index/chatgpt/). | Trước ChatGPT, các mô hình tạo sinh đã có năng lực đáng kể nhưng phần lớn người dùng vẫn phải tiếp cận qua API, playground hoặc sản phẩm chuyên biệt. GitHub Copilot GA cho thấy AI đã tạo giá trị rõ trong lập trình, nhưng thị trường chưa có một giao diện hội thoại đủ dễ tiếp cận để phục vụ nhiều JTBD. Nguồn context: [V3 — GitHub, “GitHub Copilot is generally available to all developers”, 21/06/2022](https://github.blog/news-insights/product-news/github-copilot-is-generally-available-to-all-developers/). | **Vòng lặp học:** phát hành một giao diện dễ thử → quan sát hành vi sử dụng thật → phát hiện JTBD và failure mode → cải thiện sản phẩm. Distribution không chỉ tạo tăng trưởng mà còn là cơ chế học từ người dùng. |
| 03/2023 | **ChatGPT Plugins.** Ngày 23/03/2023, OpenAI công bố hỗ trợ ban đầu cho plugin, cho phép ChatGPT truy cập thông tin mới, thực hiện tính toán và gọi dịch vụ bên thứ ba; tính năng được triển khai dần, bắt đầu với một nhóm nhỏ. Nguồn: [V2 — OpenAI, “ChatGPT plugins”, 23/03/2023](https://openai.com/index/chatgpt-plugins/). | Mô hình thuần bị giới hạn bởi dữ liệu huấn luyện và mặc định chỉ tạo văn bản. Tháng 02/2023, Microsoft đưa trải nghiệm hội thoại AI vào Bing và Edge, cho thấy truy xuất thông tin web đang trở thành một lớp cạnh tranh quan trọng. Nguồn context: [V4 — Microsoft, “Reinventing search with a new AI-powered Microsoft Bing and Edge”, 07/02/2023](https://blogs.microsoft.com/blog/2023/02/07/reinventing-search-with-a-new-ai-powered-microsoft-bing-and-edge-your-copilot-for-the-web/). | **Model capability → product capability:** năng lực của mô hình chỉ trở thành giá trị sử dụng vượt trội khi được nối với dữ liệu, công cụ và workflow để hoàn thành nhiều bước trong cùng một luồng. Đây là hướng tạo trải nghiệm x10; nếu hệ sinh thái và tích hợp tạo ra thói quen khó thay thế, lớp sản phẩm này còn có thể phát triển thành moat. Khi AI có thể hành động, permission và safety cũng trở thành một phần của UX. |

**Vì sao giữ hai mốc này:** mốc ra mắt tạo ra giao diện sản phẩm và vòng lặp học từ người dùng; Plugins là bước đầu đưa ChatGPT từ hệ thống trả lời sang hệ thống có thể sử dụng công cụ. Hai quyết định này đặt nền cho Search, Agent và Work về sau.

### Kết quả kiểm tra fact

| Fact cần kiểm tra | Kết quả |
|---|---|
| ChatGPT ra mắt ngày 30/11/2022 | **Đúng.** [V1] ghi rõ ngày và gọi đây là research preview. |
| Research preview được dùng để lấy feedback | **Đúng.** [V1] nói mục tiêu là học strengths và weaknesses từ người dùng. |
| ChatGPT launch đã là một sản phẩm trả phí | **Không đúng.** Bản preview ban đầu miễn phí; ChatGPT Plus xuất hiện sau. |
| Plugins ra mắt ngày 23/03/2023 | **Đúng.** [V2] ghi “initial support” và rollout dần. |
| Plugins ngay lập tức mở cho mọi user | **Không đúng.** Access ban đầu qua waitlist, ưu tiên nhóm nhỏ developer và Plus user. |
| Plugins chỉ có chức năng browsing | **Không đúng.** [V2] nêu ba nhóm giá trị: thông tin mới, computation và third-party services; OpenAI còn tự host browser và Code Interpreter. |

## §2. Tệp user và JTBD

| | Mốc launch | Mốc Plugins |
|---|---|---|
| Tệp user | Developer/maker và sinh viên CNTT thường xuyên làm việc trên máy tính; quen tự tìm câu trả lời qua Google, Stack Overflow và documentation; theo dõi sản phẩm AI mới và chấp nhận lỗi để đổi lấy tốc độ thử nghiệm. | Power user, developer và maker đã dùng ChatGPT cho research/coding nhưng thường xuyên phải rời cuộc hội thoại để tìm kiếm web, chạy Python hoặc thao tác trên các SaaS bên ngoài. |
| JTBD | “Khi bị kẹt ở một vấn đề hoặc trang giấy trắng, giúp tôi đi nhanh từ câu hỏi tới lời giải thích, đoạn mã hoặc bản nháp để tôi tiếp tục làm việc.” | “Khi công việc cần dữ liệu hoặc công cụ bên ngoài, hãy lấy thông tin, tính toán hoặc gọi dịch vụ trong cùng luồng hội thoại để tôi bớt sao chép dữ liệu thủ công.” |
| Cách làm trước đó | Google → mở nhiều liên kết → đọc tài liệu/thảo luận → tự tổng hợp → tự viết hoặc lập trình. | Mở riêng Google, Wolfram/Python, Expedia/Zapier hoặc ứng dụng nghiệp vụ rồi tự chuyển dữ liệu giữa các cửa sổ. |

**Switching cost — 4 forces**

- **Push:** quy trình tìm kiếm, đọc và tổng hợp bị phân mảnh qua nhiều công cụ.
- **Pull:** một ô hội thoại tạo đầu ra tức thời; Plugins hứa hẹn nối đầu ra với dữ liệu và hành động.
- **Anxiety:** câu trả lời sai nhưng thuyết phục, dữ liệu bị chia sẻ cho bên thứ ba hoặc mô hình gọi nhầm công cụ và hành động.
- **Habit:** người dùng đã quen và tin cậy Google, Stack Overflow, IDE, SaaS chuyên dụng cùng quy trình thủ công hiện có.

## §3. Các dự đoán nháp cá nhân cho 6–12 tháng

Ba dự đoán dưới đây là phương án do Nguyễn Tuấn Vũ chuẩn bị để đóng góp vào bước thảo luận chung. Sau khi cả nhóm phản biện và chọn lọc, các ý phù hợp được hợp nhất thành ba dự đoán cuối trong `memo.md`; vì vậy cách diễn đạt ở đây có thể chi tiết hoặc khác bản chốt của nhóm.

### Dự đoán 1 — Việc định tuyến công cụ sẽ ngày càng vô hình

- **Dự đoán:** ChatGPT sẽ tự chọn công cụ tìm kiếm, chạy mã, ứng dụng hoặc trình kết nối theo mục tiêu, thay vì bắt người dùng chọn plugin thủ công.
- **Lập luận:** Chuỗi Plugins → Search → Agent → Work ở Step 1 cho thấy OpenAI liên tục hấp thụ việc chọn công cụ vào sản phẩm lõi; JTBD ở Step 2 cũng cho thấy người dùng muốn hoàn thành công việc trong một luồng thay vì tự chuyển ứng dụng.

### Dự đoán 2 — Quyền truy cập trở thành một phần của thiết kế tương tác

- **Dự đoán:** ChatGPT sẽ hiển thị rõ dữ liệu nào được gửi tới công cụ, hành động nào cần người dùng phê duyệt và cách hoàn tác sau khi công cụ được gọi.
- **Lập luận:** Mốc Plugins cho thấy khi trợ lý chuyển từ tạo văn bản sang gọi công cụ, quyền truy cập và an toàn trở thành một phần của UX; lực Anxiety ở Step 2 cũng tăng nếu người dùng không biết dữ liệu hoặc hành động nào đang được thực hiện.

### Dự đoán 3 — Phân phối và hệ sinh thái tạo lợi thế mạnh hơn một lần nâng cấp mô hình

- **Dự đoán:** ChatGPT sẽ tiếp tục mở rộng hệ sinh thái công cụ và tích hợp để tăng switching cost ở cấp workflow, thay vì chỉ cạnh tranh bằng các lần nâng cấp mô hình.
- **Lập luận:** Mốc ra mắt tạo lợi thế phân phối và thói quen bắt đầu công việc trong ChatGPT, còn Plugins nối sản phẩm với dữ liệu và công cụ. Theo Step 2, lịch sử sử dụng, tích hợp và thói quen làm việc khó bị thay thế hơn một lần nâng cấp mô hình đơn lẻ.

## §4. Danh mục nguồn

**Ngày truy cập và kiểm tra nguồn:** 14/08/2026.

1. **[V1] Nguồn fact chính:** OpenAI — “Introducing ChatGPT” — 30/11/2022 — https://openai.com/index/chatgpt/
2. **[V2] Nguồn fact chính:** OpenAI — “ChatGPT plugins” — 23/03/2023 — https://openai.com/index/chatgpt-plugins/
3. **[V3] Nguồn context:** GitHub — “GitHub Copilot is generally available to all developers” — 21/06/2022 — https://github.blog/news-insights/product-news/github-copilot-is-generally-available-to-all-developers/
4. **[V4] Nguồn context:** Microsoft — “Reinventing search with a new AI-powered Microsoft Bing and Edge, your copilot for the web” — 07/02/2023 — https://blogs.microsoft.com/blog/2023/02/07/reinventing-search-with-a-new-ai-powered-microsoft-bing-and-edge-your-copilot-for-the-web/
5. **[V5] Tín hiệu cộng đồng, không dùng xác nhận ngày:** Product Hunt — ChatGPT product archive — https://www.producthunt.com/products/chatgpt

## §5. AI Log

| Việc | Ai làm? | Cách kiểm chứng |
|---|---|---|
| Tổng hợp hai mốc, context và bảng fact | AI hỗ trợ tổng hợp ban đầu | Vũ đã mở [V1]–[V4], đối chiếu ngày công bố, nội dung tính năng và phạm vi rollout; kết quả được ghi trong bảng kiểm tra fact ở §1. Nguyễn Tuấn Vũ xem lại các nguồn trước khi xác nhận bản nộp. |
| Viết nguyên lý, JTBD và dự đoán | AI gợi ý bản nháp | Phân biệt rõ fact có nguồn với suy luận product teardown; không trình bày nguyên lý, moat hoặc JTBD như phát ngôn của nguồn. Nguyễn Tuấn Vũ phản biện và chịu trách nhiệm với nhận định cuối cùng. |
| Dùng Product Hunt | AI gợi ý xem đây là tín hiệu phụ | Không dùng archive động để chứng minh launch date nếu không có snapshot có timestamp. |
