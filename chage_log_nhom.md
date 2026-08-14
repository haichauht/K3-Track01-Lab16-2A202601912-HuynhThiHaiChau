Lưu ý: “Nguyên lý” là phần revert/suy luận product teardown của nhóm; các fact về mốc và context được gắn link nguồn chính thức ngay trong từng hàng.

2. Timeline — đọc như chuỗi quyết định sản phẩm
Thời điểm
Cập nhật
Context lúc đó
Nguyên lý
11/2022
Ra mắt ChatGPT (research preview)
OpenAI đưa mô hình hội thoại ra thành một sản phẩm mà người dùng phổ thông có thể trực tiếp sử dụng miễn phí. Điểm quan trọng không chỉ là giao diện chat: OpenAI nói rõ mục tiêu của research preview là thu thập phản hồi từ người dùng thực để hiểu strengths, weaknesses và các failure modes chưa được phát hiện trong môi trường nghiên cứu. Đây cũng là một phần trong cách tiếp cận “iterative deployment” của OpenAI: đưa hệ thống ra sử dụng thực tế, quan sát vấn đề rồi tiếp tục cập nh
Nguồn: OpenAI
Trước ChatGPT, GenAI đã bắt đầu chứng minh rằng nó có thể tạo giá trị ngay bên trong một workflow cụ thể. GitHub Copilot chuyển sang general availability từ 21/06/2022, được tích hợp trực tiếp vào editor và bán cho developer cá nhân với giá $10/tháng hoặc $100/năm. Điều này cho thấy AI tạo sinh không nhất thiết chỉ là demo công nghệ: nó có thể được đóng gói thành một sản phẩm có workflow, distribution và willingness-to-pay rõ ràng. Trong bối cảnh đó, lựa chọn của OpenAI với ChatGPT là đi theo một hướng rộng hơn: thay vì giới hạn vào một use case như coding, họ đưa một interface hội thoại tổng quát đến số đông để khám phá xem người dùng thực sự muốn dùng LLM cho những JTBD nào. OpenAI cũng nói rõ giao diện dễ tiếp cận sẽ giúp họ nhận được những feedback mà nội bộ chưa biết tới.
Nguồn context: GitHub Copilot GA · OpenAI launch
VÒNG LẶP HỌC
Ship → Observe → Learn → Improve. Khi một công nghệ mới có capability rộng nhưng JTBD, UX và failure modes thực tế còn chưa rõ, lợi thế không chỉ nằm ở việc có model tốt hơn mà còn ở tốc độ học từ usage thật. Một sản phẩm dễ tiếp cận tạo ra nhiều interaction hơn; nhiều interaction tạo ra nhiều tín hiệu hơn về use case, lỗi, hành vi và nhu cầu; những tín hiệu đó lại định hướng vòng cải tiến tiếp theo. Nói cách khác, ở giai đoạn đầu của một category mới, distribution có thể đồng thời là một learning mechanism.
03/2023
ChatGPT Plugins
OpenAI công bố hỗ trợ ban đầu cho plugins. Plugins cho phép ChatGPT truy cập thông tin cập nhật, thực hiện tính toán và sử dụng dịch vụ của bên thứ ba. OpenAI mô tả giới hạn căn bản của LLM lúc đó là dữ liệu huấn luyện có thể lỗi thời và bản thân model mặc định chỉ có thể tạo text; plugins giúp model tiếp cận dữ liệu bên ngoài và, theo yêu cầu của user, thực hiện một số hành động có kiểm soát. Những plugin đầu tiên đến từ các dịch vụ như Expedia, Instacart, KAYAK, OpenTable, Shopify, Slack, Wolfram và Zapier; OpenAI cũng thử nghiệm browsing và code interpreter. 
Nguồn: OpenAI
Đầu năm 2023, cạnh tranh đã nhanh chóng mở rộng khỏi ChatGPT. Google giới thiệu Bard, một conversational AI service sử dụng thông tin từ web để cung cấp câu trả lời mới hơn; Microsoft ra mắt AI-powered Bing và Edge ngày 07/02, kết hợp search, browsing và chat thành một trải nghiệm mà họ gọi là “copilot for the web”; Anthropic đưa Claude ra rộng hơn ngày 14/03 sau thời gian closed alpha, với chat interface, API và nhiều use case từ Q&A, writing đến coding. Cuộc cạnh tranh vì vậy không còn đơn thuần là “ai có chatbot tốt hơn?”. Search engine đã nối LLM với web; Claude được tích hợp vào các sản phẩm như Notion và DuckDuckGo; Microsoft đưa AI vào search và browser. Trong bối cảnh đó, Plugins là bước để ChatGPT vượt khỏi knowledge nằm sẵn trong model và bắt đầu kết nối với data, computation và services bên ngoài.
Nguồn context: Google Bard · Microsoft Bing · Claude
MODEL CAPABILITY → PRODUCT CAPABILITY
 Một LLM thuần túy chủ yếu có thể suy luận và tạo nội dung dựa trên context nó nhận được. Nhưng nhiều JTBD thực tế cần thêm ba thứ: dữ liệu hiện tại, dữ liệu riêng của người dùng và khả năng thực hiện hành động. Chính OpenAI cũng chỉ ra rằng model mặc định chỉ “emit text”, trong khi plugins có thể trở thành “eyes and ears” giúp nó tiếp cận thế giới bên ngoài. Vì vậy, lợi thế sản phẩm dần dịch chuyển từ “model biết gì?” sang “assistant có thể truy cập gì, hiểu context nào và hoàn thành workflow nào?”. Có thể diễn đạt ngắn gọn là: Model tạo intelligence; integrations biến intelligence thành utility. Ecosystem, tool access và workflow integration từ đó trở thành một lớp differentiation quan trọng bên trên model.
08/2023
ChatGPT Enterprise
Ra mắt ChatGPT Enterprise — chuyển từ consumer chatbot sang workplace product.
OpenAI bổ sung lớp sản phẩm dành cho triển khai ở quy mô tổ chức: dữ liệu và hội thoại doanh nghiệp không được dùng để huấn luyện model, mã hóa khi lưu trữ và truyền tải, SOC 2, SSO, domain verification, admin console, quản lý thành viên và usage analytics. Gói Enterprise đồng thời cung cấp GPT-4 không giới hạn, tốc độ cao hơn, context 32K, Advanced Data Analysis và shared chat templates. Như vậy đây không chỉ là gói ChatGPT có giới hạn cao hơn, mà là thay đổi cả người mua, yêu cầu sản phẩm và cách triển khai.
Nguồn: OpenAI
Thị trường chuyển từ thử nghiệm cá nhân sang triển khai GenAI trong doanh nghiệp. Trước đó, Microsoft đưa Bing Chat Enterprise ra preview ngày 18/07/2023 với commercial data protection: dữ liệu chat không được lưu, không được dùng để train model và không bị rò rỉ ra ngoài tổ chức. Microsoft cũng chuẩn bị đưa Copilot vào Word, Excel, PowerPoint, Outlook và Teams; Google đưa Duet AI trong Workspace ra general availability ngày 29/08/2023. Bản thân OpenAI cho biết đã có tài khoản ChatGPT từ hơn 80% Fortune 500, dù con số này chỉ phản ánh tài khoản đăng ký bằng corporate email, không đồng nghĩa 80% đã mua Enterprise. Bối cảnh cho thấy cuộc đua không còn chỉ là “model nào thông minh hơn”, mà là sản phẩm nào đủ an toàn, quản trị được và ăn vào workflow doanh nghiệp. 
Nguồn context: Bing Chat Enterprise · OpenAI Enterprise· Google Duet AI


WRAPPER / MOAT 
TRUST & GOVERNANCE MỞ KHÓA SEGMENT ENTERPRISE — map vào WRAPPER/MOAT. Model intelligence chỉ là capability đầu vào; để trở thành sản phẩm doanh nghiệp, capability đó phải được bao bọc bởi privacy, security, quyền quản trị, khả năng kiểm toán và cơ chế triển khai ở quy mô tổ chức. “Tốt” với user cá nhân có thể là trả lời nhanh và thông minh, nhưng “tốt” với doanh nghiệp còn phải an toàn, kiểm soát được và phù hợp chính sách nội bộ. Tuy nhiên, SSO hay encryption riêng lẻ chỉ là table stakes, chưa phải moat bền vững. Moat chỉ hình thành khi trust và governance kết hợp với organizational distribution, dữ liệu, integrations, workspace chung và switching cost sau khi cả tổ chức đã đưa ChatGPT vào workflow. 
11/2023
GPTs — tự tạo ChatGPT chuyên biệt
Ra mắt GPTs — chuyển ChatGPT từ một assistant dùng chung thành nền tảng cho nhiều assistant chuyên biệt. Người không cần biết code có thể tạo một phiên bản ChatGPT cho mục đích cụ thể bằng cách kết hợp instructions, knowledge riêng và các capabilities như browsing, image generation, data analysis hoặc actions kết nối API. GPT có thể dùng cá nhân, chia sẻ công khai hoặc triển khai nội bộ trong workspace doanh nghiệp. OpenAI đồng thời công bố kế hoạch GPT Store để builder phân phối sản phẩm của mình. Nước đi này chuyển một phần hoạt động phát triển use case từ roadmap tập trung của OpenAI sang cộng đồng và domain expert. 
Nguồn: OpenAI
Nhu cầu thị trường đang dịch từ chatbot chung sang assistant có context và workflow cụ thể. Trước GPTs, power user thường phải lưu rồi sao chép lại prompt, instruction hoặc quy trình của mình vào mỗi cuộc trò chuyện; Custom Instructions tháng 07/2023 mới chỉ giải quyết một phần vấn đề. Ngày 01/11/2023, Microsoft 365 Copilot bắt đầu general availability cho doanh nghiệp, sử dụng dữ liệu từ email, meeting, chat và document để hỗ trợ công việc ngay trong Microsoft 365. Điều này cho thấy category đang tiến về các assistant gắn với công việc, dữ liệu và vai trò cụ thể. Hai tháng sau khi công bố GPTs, OpenAI cho biết người dùng đã tạo hơn 3 triệu GPT và bắt đầu triển khai GPT Store. Con số này chứng minh nguồn cung được tạo rất nhanh, nhưng chưa chứng minh usage, retention hoặc chất lượng của các GPT. 
Nguồn context: M365 Copilot GA · Copilot Studio · GPT Store 
PLATFORMIZATION + DOMAIN EXPERTISE — map vào VERTICAL AI
PLATFORMIZATION + VERTICALIZATION THROUGH DOMAIN EXPERTISE. OpenAI cung cấp foundation model, công cụ và distribution; người có kiến thức ngành đóng gói instructions, domain knowledge, dữ liệu và actions thành assistant cho một JTBD cụ thể. Vì vậy GPTs không phải bản thân một Vertical AI hoàn chỉnh, mà là nền tảng giúp tạo ra các sản phẩm gần với Vertical AI. Moat tiềm năng nằm ở builder ecosystem, GPT Store, proprietary knowledge, integrations và workflow riêng. Ngược lại, GPT chỉ chứa prompt và vài file công khai là wrapper mỏng: dễ sao chép, switching cost thấp và có thể bị model thế hệ sau hấp thụ. Mốc này thể hiện OpenAI không chỉ muốn tự xây mọi use case, mà muốn cộng đồng tạo supply và specialization trên nền ChatGPT. 
05/2024
GPT-4o – chuyển ChatGPT thành AI assistant đa phương thức realtime. Ngày 13/5/2024, OpenAI giới thiệu GPT-4o, một model end-to-end có thể xử lý text, vision và audio thay vì ghép nhiều model riêng biệt. Với audio, thời gian phản hồi trung bình khoảng 320 ms, gần tốc độ hội thoại tự nhiên của con người. Đây không chỉ là nâng intelligence mà là thay đổi cách user tương tác với ChatGPT: từ nhập text → nói, nhìn và tương tác tự nhiên hơn. Lưu ý: khi công bố, OpenAI mới phát hành rộng text/image input và text output; các khả năng audio được rollout dần sau đó.
Nguồn: OpenAI
Trước GPT-4o, Voice Mode của ChatGPT dùng pipeline speech-to-text → GPT → text-to-speech, khiến độ trễ trung bình khoảng 2,8 giây với GPT-3.5 và 5,4 giây với GPT-4, đồng thời làm mất các tín hiệu như giọng điệu hay âm thanh nền. 
Cạnh tranh multimodal cũng tăng nhanh: Google đã giới thiệu Gemini 1.5 với khả năng multimodal và context lên tới 1 triệu token từ tháng 2/2024; tại Google I/O ngày 14/5, Google tiếp tục đẩy Gemini 1.5, Gemini 1.5 Flash và Project Astra theo hướng trợ lý AI đa phương thức. 
Nguồn context: Gemini 1.5 
ĐỊNH NGHĨA “TỐT”
① x10: cải thiện mạnh trải nghiệm chứ không chỉ benchmark model — giảm hội thoại từ vài giây xuống gần realtime và gom nhiều modality vào một interaction. ② Định nghĩa “tốt” thay đổi: AI tốt không chỉ là “trả lời đúng”, mà còn phải nhanh, tự nhiên, nghe/nhìn/hiểu được ngữ cảnh như một assistant. ③ Wrapper → moat: thay vì ghép STT + LLM + TTS như một wrapper, GPT-4o đưa multimodal vào một model end-to-end, biến năng lực model và hạ tầng thành lợi thế sản phẩm khó sao chép hơn. 
10/2024
ChatGPT Search – đưa web search trực tiếp vào trải nghiệm ChatGPT. Ngày 31/10/2024, OpenAI tích hợp khả năng tìm kiếm web vào ChatGPT. ChatGPT có thể tự quyết định khi nào cần search hoặc user chủ động bật search; kết quả có thông tin cập nhật và link tới nguồn gốc. Như vậy ChatGPT chuyển từ hệ thống chủ yếu trả lời dựa trên kiến thức model sang một assistant có thể retrieve → tổng hợp → trả lời → dẫn nguồn trong cùng cuộc hội thoại.  Nguồn: OpenAI
Đây không phải quyết định xuất hiện đột ngột. Tháng 7/2024, OpenAI đã thử nghiệm SearchGPT với một nhóm nhỏ user và publisher để lấy feedback rồi tuyên bố sẽ tích hợp những phần tốt nhất vào ChatGPT. Thị trường search cũng đang bị AI tái định hình: Google đã rollout AI Overviews từ tháng 5; chỉ ba ngày trước ChatGPT Search, Google công bố mở rộng AI Overviews tới hơn 100 quốc gia và dự kiến tiếp cận hơn 1 tỷ người dùng mỗi tháng.  
Nguồn context: Google AI Overviews
ĐỊNH NGHĨA “TỐT”
① Vòng lặp học: SearchGPT prototype → lấy feedback từ user/publisher → tích hợp phần tốt nhất thành ChatGPT Search. Đây là ví dụ rõ của build → learn → iterate → scale. ② Định nghĩa “tốt” thay đổi: câu trả lời hay không chỉ cần thông minh mà còn phải current + verifiable + có nguồn. ③ Wrapper/moat: ChatGPT bắt đầu kết hợp model, web retrieval, nguồn từ publisher và context hội thoại trong một workflow; user không phải rời ChatGPT để search rồi tự tổng hợp nhiều link. ④ x10: rút ngắn workflow “search nhiều lần → mở nhiều trang → đọc → tổng hợp” thành hỏi và follow-up ngay trong một cuộc hội thoại. Nguồn: OpenAI
07/2025
OpenAI ra ChatGPT Agent, cho ChatGPT dùng một virtual computer riêng, tự lựa chọn giữa visual browser, text browser, terminal, API và connectors để thực hiện task. User có thể giao một mục tiêu, theo dõi quá trình, interrupt hoặc điều chỉnh giữa chừng.
Hợp nhất Deep Research + Operator: một bên mạnh ở research nhiều bước, một bên mạnh ở thao tác UI/web. Product decision là biến các capability rời rạc thành một agent tổng quát nằm ngay trong ChatGPT. 
Nguồn: OpenAI
Anthropic đã công bố computer use cho Claude từ 10/2024; Google giới thiệu Gemini 2.0 như model cho “agentic era” và Project Mariner có thể nhìn browser rồi thực hiện task từ 12/2024. Đến giữa 2025, Google tiếp tục mở rộng Mariner. Như vậy battlefield đã chuyển từ chatbot/reasoning sang computer-use + agentic action.
OpenAI đã thử nghiệm Operator từ 01/2025 và Deep Research từ 02/2025. Khi Agent ra mắt, Operator được tích hợp vào Agent còn Deep Research trở thành một capability bên trong Agent 
Nguồn context: Anthropic computer use · Gemini 2.0 agentic era · Claude 4
x10
 thay vì giúp user làm từng bước nhanh hơn, agent loại bỏ cả chuỗi thao tác → user chỉ giao goal. 
-Trước đó: “Tìm thông tin cho tôi”, “phân tích cái này”, “nói cho tôi phải làm gì”
-Sau Agent:“Làm việc này cho tôi”: research → mở website → lấy dữ liệu → chạy code → sửa spreadsheet → tạo presentation → thực hiện action. OpenAI đưa ra các ví dụ như cập nhật financial model, chuẩn bị client meeting, lên kế hoạch và booking 
“Làm việc này cho tôi”: research → mở website → lấy dữ liệu → chạy code → sửa spreadsheet → tạo presentation → thực hiện action. OpenAI đưa ra các ví dụ như cập nhật financial model, chuẩn bị client meeting, lên kế hoạch và booking. 
=> Cải tiến bình thường là làm câu trả lời nhanh hơn/chính xác hơn. Agent có thể xóa cả chuỗi thao tác giữa câu hỏi và kết quả. User chuyển từ làm từng bước sang giao goal. 
=> Xuất hiện trade off mới: Khi AI chỉ trả lời sai, user nhận một câu trả lời sai. Khi AI hành động sai, hậu quả có thể xảy ra trên hệ thống thật. Vì vậy OpenAI thêm confirmation cho action quan trọng, active supervision và các biện pháp chống prompt injection 
07/2026
ChatGPT Work — từ goal tới finished work
OpenAI giới thiệu ChatGPT Work: một agent có thể làm việc qua apps và files, ở lại với project trong nhiều giờ, chia công việc thành các bước nhỏ và tạo finished materials như spreadsheets, slides, docs và web apps. 
Không đơn giản là “Agent phiên bản mạnh hơn”. OpenAI đang productize agent cho knowledge work: từ mode thử khả năng hành động → một workspace tập trung vào task dài hạn và finished deliverables. ChatGPT Agent sau đó được ngừng như một mode riêng và OpenAI hướng user sang Work.
GPT-5.6 + technology từ Codex được đưa vào Work để xử lý multi-step tasks, dùng reference files/templates và tạo artifact. 

Nguồn: OpenAI
Anthropic đã đẩy Claude Cowork theo đúng hướng “beyond chat → delegate real multi-step work”, lấy context từ tools/browser/documents và đi tới finished deliverable. Google tại I/O 2026 cũng gọi đây là “agentic Gemini era” và giới thiệu các information agents chạy background. Category đã chuyển sang long-horizon work agents, không còn chỉ computer-use demo 
OpenAI thấy usage pattern thay đổi ngay trong chính công ty. Đến 2026, Codex trở thành AI tool chính ở mọi department, kể cả Legal, Finance và Recruiting. Đến 05/2026, 70.2% sampled individual users đã từng giao ít nhất một Codex task được ước tính tương đương hơn 1 giờ công của con người, và 25.6% từng giao task trên 8 giờ. 
Nguồn context: Claude Cowork GA · Google I/O 2026
WRAPPER / MOAT
Wrapper/Moat — context + workflow + finished work. 
Định nghĩa ‘tốt’ thay đổi: từ answer quality → successful task / usable finished output. 
Moat nằm ở đâu: Không chỉ ở GPT-5.6. Work kết nối intelligence với apps + files + existing context + tools + artifact creation + organizational governance. Đây là lớp sản phẩm bao quanh model 
-Trước đó:Agent, hãy hoàn thành task X 
-Bây giờ: Đây là project/goal của tôi. Hãy lấy context từ những thứ tôi đang làm, ở lại với nó và trả lại một output tôi có thể sử dụng 

3. Revert nguyên lý — pattern xuyên suốt
2022
CONVERSATION
Hỏi AI
2023
TOOLS + WORKPLACE
AI dùng tool / vào doanh nghiệp
2024
NATURAL + FRESH
AI multimodal / biết web mới
2025
DELEGATION
Giao goal cho agent
2026
FINISHED WORK
Agent tạo deliverable

Kết luận nguyên lý: ChatGPT không chỉ tăng capability của model; mỗi giai đoạn còn thay đổi “điểm đặt AI” trong workflow. Càng về sau, moat dịch từ model/interface sang context, tools, trust, orchestration và khả năng tạo kết quả hoàn chỉnh.
4. Vì sao chọn những mốc này?
Vì sao giữ 8 mốc này?
Vì mỗi mốc làm thay đổi ít nhất một trong ba thứ: product promise, segment hoặc đơn vị giá trị mà user nhận được. Nhìn xuyên timeline, user đi từ “nhận câu trả lời” → “được AI hoàn thành công việc”.


Vì sao không chọn mọi lần ra model mới?
Model release là capability input. Nếu model mạnh hơn nhưng user vẫn dùng cùng workflow và product promise gần như không đổi, đó chưa phải product decision đủ lớn cho bảng 6–8 mốc.


Vì sao không tách Deep Research và Operator thành hai mốc?
OpenAI sau đó mô tả ChatGPT Agent là sự tiến hóa tự nhiên của Operator + Deep Research. Giữ cả ba sẽ double-count cùng một thesis: chuyển từ trả lời sang delegation/action.


5. Những mốc đã cân nhắc nhưng loại
Mốc cân nhắc
Vì sao loại khỏi 8 mốc chính
02/2023 — ChatGPT Plus
Có ý nghĩa monetization/pricing, nhưng với giới hạn 8 mốc, Enterprise là quyết định segment mạnh hơn: nó thay đổi trust, governance và cách sản phẩm được deploy.
03/2023 — GPT-4 vào ChatGPT
Capability jump rất lớn nhưng thiên về model. Plugins cùng tháng cho thấy product decision rõ hơn: intelligence được nối vào tools và external world.
09/2023 — Voice + Image / 10/2023 — DALL·E 3
Quan trọng về multimodality, nhưng thesis này được đại diện gọn và mạnh hơn bởi GPT-4o — một trải nghiệm realtime đa phương thức thống nhất.
02/2024 — Memory / 10/2024 — Canvas
Đều là feature chiến lược, nhưng chưa thay đổi product promise/segment mạnh bằng Search hoặc GPT-4o trong bảng giới hạn 6–8 mốc.
01–02/2025 — Operator + Deep Research
Là các bước thử nghiệm quan trọng dẫn tới Agent; tách riêng sẽ lặp lại cùng direction “research/action → delegation”.
Các lần đổi GPT-5.x
Model capability tiếp tục tăng, nhưng Step 1 đang đọc chuỗi quyết định sản phẩm. ChatGPT Work là mốc rõ hơn vì nó đổi unit of value thành finished deliverable.

7. Nguồn đã mở kiểm chứng
Nguồn OpenAI — milestone
•  Introducing ChatGPT — 30/11/2022
•  ChatGPT plugins — 23/03/2023
•  Introducing ChatGPT Enterprise — 28/08/2023
•  Introducing GPTs — 06/11/2023
•  Hello GPT-4o — 13/05/2024
•  Introducing ChatGPT search — 31/10/2024
•  Introducing ChatGPT agent — 17/07/2025
•  ChatGPT is now a partner for your most ambitious work — 09/07/2026
Nguồn context — đối thủ / market
•  GitHub Copilot GA — 21/06/2022
•  Google Bard announcement — 06/02/2023
•  Microsoft AI-powered Bing — 07/02/2023
•  Anthropic introduces Claude — 14/03/2023
•  Bing Chat Enterprise — 18/07/2023
•  Microsoft 365 Copilot GA — 01/11/2023
•  Microsoft Copilot Studio — 15/11/2023
•  Gemini 1.5 — 15/02/2024
•  Claude 3 family — 04/03/2024
•  Google Project Astra — 14/05/2024
•  Google AI Overviews >100 countries — 28/10/2024
•  Anthropic computer use — 22/10/2024
•  Gemini 2.0: agentic era — 11/12/2024
•  Claude 4 — 22/05/2025
•  Claude Cowork GA — 09/04/2026
•  Google I/O 2026 — agentic Gemini era — 19/05/2026

8. Tệp user và JTBD

11/2022 - Ra mắt ChatGPT: 
* Early adopters: Những người làm việc trên máy tính, tự chủ cao, đã quen tìm cách giải quyết vấn đề trên Google/Stack Overflow/Reddit, nhạy bén với công nghệ mới
* Product hunt: Reddit các cộng đồng coding/education, Twitter/X của AI và developer, Product Hunt và các cộng đồng maker. Việc ChatGPT đứng #1 Product of the Week vào tuần 2/12/2022 và #3 Product of the Month trên Product Hunt là một tín hiệu rõ rằng maker/tech audience là một phần đáng kể của lớp discovery đầu tiên
*JTBD:
Lập trình viên: “Khi bị kẹt ở một đoạn code nhỏ hoặc API mình chưa quen, giúp tôi đi từ vấn đề → một implementation khả dụng nhanh hơn mà không phải đọc nhiều thread/docs.” Trước đó: Google → Stack Overflow → documentation → tự viết/debug.
Học sinh, sinh viên: “Khi tôi không hiểu một khái niệm hoặc bài tập, giải thích lại theo cách tôi có thể hỏi tiếp cho đến khi hiểu.” Trước đó: Google, textbook, YouTube, Stack Overflow hoặc hỏi giáo viên/bạn bè.
* Switch cost: 
Push: Google/Stack Overflow/documentation yêu cầu mở nhiều link, tổng hợp thông tin và chuyển từ information → output bằng tay. Blank-page problem trong writing cũng tạo friction.
Pull:Một textbox có thể tạo code, explanation hoặc draft trong vài giây, sau đó cho phép user tiếp tục refine bằng hội thoại. Đây là “wow moment” chính của early adopter.
Anxiety: Hallucination, code sai nhưng nghe có vẻ đúng, dữ liệu cũ, plagiarism/cheating và chưa rõ nên tin output đến đâu. Những concern này xuất hiện gần như ngay lập tức
Google, Stack Overflow, IDE/Copilot, Grammarly, documentation, giáo viên và cách viết thủ công vẫn đáng tin hơn ở những task đòi hỏi source/accuracy 


03/2023 - ChatGPT Plugins
* Early adopters: Developer, AI enthusiast, maker, creator, student/teacher tò mò về capability mới.
* Product hunt: Reddit các cộng đồng coding/education, Twitter/X của AI và developer, Product Hunt và các cộng đồng maker. 
*JTBD:
Lập trình viên: “Khi cần giải quyết một technical problem, giúp tôi tìm cách làm, tính toán hoặc truy cập dữ liệu cần thiết mà không phải chuyển liên tục giữa nhiều tool.”. Trước đó: Docs + Google + Stack Overflow + Wolfram/Python + copy/paste giữa các cửa sổ.
Knowledge worker: “Khi phải tổng hợp thông tin để ra một output công việc, giảm thời gian search → synthesize → draft”. Trước đó: Search web → đọc nhiều nguồn → ghi note → Word/Docs → draft.
Ops / business user: “Khi có một yêu cầu bằng ngôn ngữ tự nhiên, giúp tôi biến nó thành hành động trong các ứng dụng tôi đang dùng.”. Trước đó: Hiểu yêu cầu → mở app → nhập dữ liệu → execute thủ công; hoặc xây automation trong Zapier.
* Switch cost: 
Push: User đã biết ChatGPT hữu ích, nhưng bắt đầu khó chịu vì knowledge cutoff, hallucination, không truy cập được live information và phải copy/paste giữa ChatGPT với các app khác
Pull: GPT-4 tăng reasoning; Plugins hứa hẹn live data, computation và external services. Assistant có thể tiến gần hơn đến outcome, không chỉ tạo một đoạn text để user tự xử lý tiếp.
Anxiety: “ChatGPT có gọi nhầm action không?”, “plugin có an toàn không?”, “có gửi dữ liệu cho third party không?”, “model có chọn đúng tool không?”. OpenAI chính họ nhấn mạnh safety risks khi model bắt đầu kết nối với external tools
Habit: User vẫn quen mở Google, Expedia, Wolfram, Zapier, IDE… trực tiếp. Các incumbent tool có trust, UX và workflow đã được học từ trước.
