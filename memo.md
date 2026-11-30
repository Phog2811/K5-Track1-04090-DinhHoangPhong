# Teardown · Cursor (Anysphere)

**Họ tên:** Đinh Hoàng Phong · **Mã học viên:** 2A202604090

**Vì sao chọn sản phẩm này:** Cursor là ví dụ "wrapper" nổi tiếng nhất của mảng lập trình. Nó bọc model của Anthropic và OpenAI trong một editor, đạt hơn 1 tỷ USD doanh thu năm, rồi tự làm model (Composer), và cuối cùng bị một hãng model (SpaceX/SpaceXAI, hãng làm Grok) mua lại với giá 60 tỷ USD. Hiếm có sản phẩm nào mà câu hỏi "lớp bọc mỏng hay dày" đã được thị trường trả lời bằng tiền thật như vậy.

> **Ghi chú phạm vi.** Từ 14/08/2026 Cursor thuộc SpaceX. Memo này phân tích Cursor với tư cách sản phẩm đứng trên model của người khác (giai đoạn 2023 đến đầu 2026), và coi việc bị hãng model mua lại là một nước đi trong timeline, không phải lý do loại sản phẩm. Các link truy cập ngày 30/11/2026.

---

## §1. Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
|---|---|---|---|---|
| 12/11/2024 | Mua Supermaven (công cụ autocomplete của Jacob Jackson) để làm model Tab riêng | GitHub Copilot vẫn thống trị mảng gợi ý code. Cursor vừa gọi Series A. Tab là tính năng người dùng khen nhiều nhất | Đây là bước đầu tiên Cursor **tự sở hữu một model** thay vì chỉ thuê. Tab sau đó được huấn luyện liên tục từ hành vi người dùng | [Cursor blog](https://cursor.com/blog/supermaven) · [TechCrunch](https://techcrunch.com/2024/11/12/anysphere-acquires-supermaven-to-beef-up-cursor) |
| 16/06 → 04/07/2025 | Đổi giá gói Pro: bỏ "500 request/tháng", chuyển sang "20 USD dùng theo giá API". Sau đó CEO xin lỗi và hoàn tiền | Claude Code (02/2025) và OpenAI Codex (05/2025) vừa ra. Anthropic vừa cắt quyền truy cập Claude của Windsurf (03/06/2025). CEO giải thích model mới "tiêu nhiều token hơn cho mỗi request" | Nước đi này lộ ra rằng **biên lợi nhuận của Cursor nằm trong tay hãng model**. Model càng mạnh, agent càng chạy lâu, tiền thuê model càng ăn vào giá bán | [Cursor blog](https://cursor.com/blog/june-2025-pricing) · [TechCrunch](https://techcrunch.com/2025/07/07/cursor-apologizes-for-unclear-pricing-changes-that-upset-users/) |
| 29/10/2025 | Cursor 2.0: ra **Composer**, model coding đầu tiên tự huấn luyện, kèm giao diện chạy tới 8 agent song song (git worktree) | Vừa gọi Series C 900 triệu USD (định giá 9,9 tỷ). ARR đã qua 500 triệu USD (06/2025). Các hãng model đều đã có agent lập trình riêng | Cursor chuyển từ "người thuê model" sang "**có model riêng**" để giảm phụ thuộc và giảm chi phí. Họ bán Composer bằng tốc độ ("nhanh gấp 4 lần model cùng độ thông minh") thay vì độ thông minh | [Cursor blog](https://cursor.com/blog/2-0) · [Yahoo/Series C](https://finance.yahoo.com/news/anysphere-secures-900m-funding-083823106.html) |
| 19/12/2025 | Mua Graphite (công cụ review code và stacked PR) | Vừa gọi Series D 2,3 tỷ USD (định giá 29,3 tỷ). ARR qua 1 tỷ USD. Cạnh tranh agent lập trình rất gắt | Cursor mở rộng ra **ngoài editor**, sang khâu review và merge code của cả nhóm, nơi model nền không tự có quy trình | [Fortune](https://fortune.com/2025/12/19/cursor-ai-coding-startup-graphite-competition-heats-up/) |
| 03/2026 | Ra Composer 2. Người dùng phát hiện model được dựng trên Kimi K2.5 (model mở của Moonshot AI), điều mà Cursor không công bố lúc đầu | Cursor cần model rẻ để giữ biên lợi nhuận. Kimi K2.5 là model mở mạnh vừa ra | Lớp "model riêng" của Cursor thực chất là **post-training (RL) trên model mở**, không phải tự huấn luyện từ đầu. Lòng tin bị trầy vì không minh bạch | [TechCrunch](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi) |
| 21/04 → 14/08/2026 | Hợp tác huấn luyện model trên hạ tầng Colossus của SpaceXAI, kèm quyền mua. SpaceX công bố mua (16/06) và hoàn tất mua Cursor với giá **60 tỷ USD** bằng cổ phiếu (14/08) | Cursor nói họ "bị nghẽn compute". Thị phần Cursor (theo dữ liệu chi tiêu Ramp) giảm từ 41% (06/2025) xuống khoảng 26% (05/2026); Anthropic chiếm khoảng một nửa thị trường | Cursor **đứng hẳn về phía một hãng model** để có compute. Từ đây nó không còn là bên trung lập giữa các model nữa | [Cursor blog](https://cursor.com/blog/spacex-model-training) · [CNBC 21/04](https://www.cnbc.com/2026/04/21/spacex-says-it-can-buy-cursor-later-this-year-for-60-billion-or-pay-10-billion-for-our-work-together.html) · [CNBC 16/06](https://www.cnbc.com/2026/06/16/spacex-spcx-cursor-acquisition-ipo.html) · [Cursor trên X](https://x.com/cursor_ai/status/2088249881718919393) |
| sau 08/2026 | Bảng giá mới: gói Plus (8 USD) **chỉ có model Grok**. Model bên thứ ba (Claude, GPT…) tính riêng theo giá API niêm yết | Cursor vừa thành một phần của SpaceXAI | Bỏ lợi thế "chọn model tốt nhất của mọi hãng trong một chỗ", thứ từng là lực kéo lớn | [Cursor pricing](https://cursor.com/pricing) |

---

## §2. JTBD và bốn lực

**Người dùng chính:** lập trình viên chuyên nghiệp ở startup và công ty phần mềm, làm việc hằng ngày trên một codebase đã có sẵn và đủ lớn để không ai thuộc hết. Họ không phải người mới học code, cũng không phải người không biết code muốn dựng app (nhóm đó là của Lovable hay v0).

**JTBD:**
> "Khi tôi phải sửa lỗi hay thêm tính năng trong một codebase lớn mà tôi không thuộc hết, tôi muốn giao phần đọc code và gõ code cho AI ngay trong editor quen thuộc, rồi tự duyệt từng thay đổi, để xong việc nhanh hơn mà vẫn nắm quyền kiểm soát chất lượng."

**Cách cũ:** dùng VS Code hoặc JetBrains, kèm GitHub Copilot gợi ý từng dòng. Khi cần AI giải thích hay viết cả đoạn code thì copy code sang ô chat ChatGPT rồi dán ngược về. Phần còn lại là tự grep, tự đọc code, tra Stack Overflow.

| Lực | Cụ thể với Cursor | Bằng chứng |
|---|---|---|
| **Đẩy** (cách cũ phiền gì) | Copy-paste qua lại giữa ô chat và editor làm mất ngữ cảnh: model không thấy các file liên quan, người dùng phải tự dán đúng chỗ. Copilot thời 2023–2024 chỉ gợi ý dòng tiếp theo, không sửa được nhiều file một lúc. | *Giả định* dựa trên cách làm phổ biến trước 2024. Gián tiếp: ARR của Cursor tăng từ 100 triệu USD (01/2025) lên 1 tỷ USD (11/2025) ([Wikipedia](https://en.wikipedia.org/wiki/Cursor_(company)), [CNBC](https://www.cnbc.com/2026/06/16/spacex-spcx-cursor-acquisition-ipo.html)), cho thấy nhu cầu "AI sửa code trong editor" có thật. |
| **Kéo** (hút ở đâu) | (1) Tab đoán luôn *chỉnh sửa tiếp theo*, không chỉ dòng tiếp theo. (2) Agent đọc cả repo và sửa nhiều file, người dùng duyệt diff. (3) Tới đầu 2026, chọn được model mạnh nhất của nhiều hãng (Claude, GPT, Gemini) trong cùng một chỗ. | Tab xử lý hơn 400 triệu request/ngày ([Cursor blog](https://cursor.com/blog/tab-rl)). Agent song song, model Composer ([Cursor 2.0](https://cursor.com/blog/2-0)). |
| **Thói quen** (giữ ở cách cũ) | Rất yếu với người dùng VS Code: Cursor là bản fork của VS Code, giữ nguyên extension, phím tắt và cài đặt. Mạnh hơn với người dùng JetBrains và dev C/C++: tháng 04/2025 Microsoft chặn extension C/C++ trên các bản fork VS Code. | [The Register](https://www.theregister.com/2025/04/24/microsoft_vs_code_subtracts_cc_extension/) · [Cursor forum](https://forum.cursor.com/t/c-c-extension-usage-restriction-message-appears-in-cursor/75902) |
| **Nỗi lo** (lo gì khi đổi) | (1) Hóa đơn khó đoán khi tính theo token. (2) Phải gửi code của công ty lên cloud. (3) Agent sửa sai nhiều file mà không ai thấy. (4) Từ 2026: bị khóa vào một hãng model (Grok), và lo về bảo mật (Cursor có thông báo sự cố bảo mật ngày 13/11/2026). | Phản ứng về giá ([Cursor forum](https://forum.cursor.com/t/pro-plan-rate-limit-transparency-issues-need-specific-usage-details/113028), [TechCrunch](https://techcrunch.com/2025/07/07/cursor-apologizes-for-unclear-pricing-changes-that-upset-users/)). Cursor phải làm Privacy Mode và chứng nhận SOC 2 Type II ([Security](https://cursor.com/security)). Danh sách bài viết ([Cursor blog](https://cursor.com/blog)). |

**Lực mạnh nhất: lực kéo.** Thói quen gần như bằng 0 (fork VS Code, chuyển sang chỉ mất vài phút), nên chỉ cần Cursor kéo mạnh hơn Copilot một chút là dev chuyển. Nhưng chính vì thói quen yếu nên lực kéo cũng có thể đổi chiều. Khi Claude Code và Codex kéo mạnh hơn bằng model của chính hãng, dev rời Cursor cũng dễ như lúc đến: thị phần giảm từ 41% xuống 26% trong 11 tháng ([CNBC](https://www.cnbc.com/2026/06/16/spacex-spcx-cursor-acquisition-ipo.html)).

---

## §3. Wrapper hay moat

### Bậc 1–2 · Bóc lớp và thử "model ngày mai"

Câu hỏi của bậc 2: *nếu model nền ngày mai tự làm được tính năng chính (đọc repo, sửa nhiều file, chạy test), lớp này còn giúp khách tốt hơn ở điểm nào?*

| Lớp | Có? | Bằng chứng | Model ngày mai → nhãn | Vì sao |
|---|---|---|---|---|
| **Model nền** | Có, kết hợp ba nguồn: thuê Claude/GPT/Gemini; tự post-train Tab và Composer (Composer 2 dựng trên Kimi K2.5); từ 2026 thêm Grok | [Supermaven](https://cursor.com/blog/supermaven), [Composer](https://cursor.com/blog/2-0), [Kimi](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi), [pricing](https://cursor.com/pricing) | **Bù model yếu** (loại một) | Composer bán bằng tốc độ và giá rẻ. Khi model nền nhanh hơn và rẻ hơn, khoảng cách này co lại. Phần còn bền là *vòng dữ liệu* dùng để huấn luyện (xem lớp dữ liệu). |
| **Giao diện và prompt** | Có: chat, áp diff, giao diện agent, system prompt | [Cursor 2.0](https://cursor.com/blog/2-0) | **Bù model yếu** (loại một) | Hãng model đã tự đóng gói agent lập trình: [Claude Code](https://www.anthropic.com/news/claude-3-7-sonnet) (02/2025), [Codex](https://openai.com/index/introducing-codex/) (05/2025). Model càng tự lái được nhiều bước, giao diện điều khiển càng ít giá trị. |
| **Quy trình** | Có, đang dày lên: agent song song, Bugbot review PR, Graphite, cloud agents, Projects nhiều người | [Graphite](https://fortune.com/2025/12/19/cursor-ai-coding-startup-graphite-competition-heats-up/), [changelog](https://cursor.com/changelog), [blog](https://cursor.com/blog) | **Bền** (loại hai), nhưng còn mỏng | Model không tự biết luật review, ai được merge, nhánh nào chờ ai. Đây là quy trình của nhóm, không phải năng lực của model. |
| **Tích hợp vào việc hằng ngày** | Có, rất sâu: Cursor *chính là* editor, nơi dev làm việc 8 tiếng mỗi ngày | Fork VS Code ([Wikipedia](https://en.wikipedia.org/wiki/Cursor_(company))) | **Bền** (loại hai) | Model mạnh đến đâu cũng cần chỗ để người duyệt diff, chạy test, xem terminal. Nhưng chỗ đứng này là *thuê lại* từ mã nguồn mở VS Code, và Microsoft đã chứng minh có thể khóa extension. |
| **Dữ liệu riêng của khách** | Một phần. Index codebase thì *không riêng*: code nằm trên máy khách và trên GitHub, ai cũng index được. Dữ liệu hành vi (gợi ý nào được nhận, gợi ý nào bị từ chối) thì *riêng*, và được dùng để huấn luyện online | Tab: hơn 400 triệu request/ngày, mỗi vòng huấn luyện 1,5–2 giờ ([Tab RL](https://cursor.com/blog/tab-rl)). Privacy Mode: không train trên dữ liệu của người bật ([Security](https://cursor.com/security)) | **Bền** (loại hai) | Dữ liệu "dev thực sự nhận gợi ý nào" chỉ có ở nơi dev gõ code. Model ngày mai giỏi hơn vẫn không có tín hiệu này. |
| **Cách đánh giá chất lượng** | Có, nhưng tự động: "tốt" được đo bằng tỷ lệ gợi ý được nhận (phần thưởng RL), không có chuyên gia ngành chấm như Harvey | [Tab RL](https://cursor.com/blog/tab-rl): ít gợi ý hơn 21%, tỷ lệ nhận cao hơn 28% | **Bền một phần** | Gắn chặt với lớp dữ liệu hành vi. Nhưng hãng model có agent riêng cũng đo được tín hiệu tương tự trên người dùng của họ. |
| **Kênh và lòng tin** | Có. Kênh: dev tự tải về và truyền miệng. Lòng tin doanh nghiệp: SOC 2 Type II, ISO 27001, ISO 42001. Lòng tin bị trầy 3 lần: giá 2025, Composer 2 không công bố model gốc, sự cố bảo mật 11/2026 | [Security](https://cursor.com/security), [xin lỗi về giá](https://cursor.com/blog/june-2025-pricing), [Kimi](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi). Kênh tự phục vụ là *giả định* (không thấy số liệu đội sales) | **Bền nhưng đang hao** | Chứng nhận bảo mật và hợp đồng doanh nghiệp không tự sinh ra từ model. Nhưng lòng tin của dev cá nhân mất nhanh, như thị phần đã cho thấy. |
| **Phụ thuộc model** | Trước 2026 đổi model rất dễ: điểm mạnh với người dùng, nhưng cũng có nghĩa thứ người dùng trả tiền nhiều nhất (chất lượng model) không thuộc về Cursor. Sau 2026: gói rẻ bị khóa vào Grok | Windsurf từng bị Anthropic cắt quyền truy cập trong vòng dưới 5 ngày ([TechCrunch](https://techcrunch.com/2025/06/03/windsurf-says-anthropic-is-limiting-its-direct-access-to-claude-ai-models)). [Pricing](https://cursor.com/pricing) | Rủi ro, không phải lợi thế | Đổi giá năm 2025 và việc tìm đến compute của SpaceX đều xuất phát từ lớp này. |

**Nối với §2:**
- Lớp giúp làm JTBD tốt nhất là **model và giao diện** (Tab, agent sửa nhiều file), nhưng cả hai đều là loại một.
- Lớp tạo lực giữ mạnh nhất là **quy trình nhóm** (Bugbot, Graphite, Teams và quyền admin) cùng **lòng tin doanh nghiệp**. Hai lớp này khiến cả công ty khó rời đi, dù từng dev rời rất dễ.

### Bậc 3 · Thử "chép trong 6 tháng" (chỉ các lớp bền)

| Lớp bền | Muốn chép cần gì | Hãng model đã bước vào chưa | Ghép với lớp khác? |
|---|---|---|---|
| Tích hợp editor | Rất ít: VS Code là mã nguồn mở, ai cũng fork được. Windsurf đã làm đúng như vậy | Có. Anthropic ra [Claude Code](https://www.anthropic.com/news/claude-3-7-sonnet) chạy trong terminal, *bỏ qua* editor. Google trả tiền để lấy đội Windsurf ([The Decoder](https://the-decoder.com/openai-loses-out-as-google-hires-windsurfs-ceo-and-top-talent/)) | Có. Editor là nơi sinh ra dữ liệu hành vi. Chép editor thì dễ, chép editor *kèm* hàng triệu người dùng thì khó. |
| Dữ liệu hành vi và cách đánh giá | Hàng triệu dev dùng mỗi ngày, cộng hạ tầng huấn luyện online có vòng lặp khoảng 2 giờ. Một startup mới khó làm trong 6 tháng | Có. Claude Code và Codex có lượng người dùng riêng; CNBC dẫn dữ liệu Ramp cho thấy Anthropic chiếm khoảng một nửa thị trường | **Ghép chặt nhất:** người dùng → tín hiệu nhận/từ chối gợi ý → Tab tốt hơn → nhiều người dùng hơn. Đây là vòng khó chép nhất, nhưng hãng model có người dùng riêng thì dựng được vòng của chính họ. |
| Quy trình nhóm (review, PR) | Quan hệ với khách doanh nghiệp, tích hợp GitHub, thời gian. Cursor chọn *mua* Graphite thay vì tự làm, cho thấy chính họ cũng thấy lớp này tốn thời gian | Có. Codex có agent chạy trên cloud và tạo PR ([OpenAI](https://openai.com/index/introducing-codex/)) | Có. Gắn với editor và quyền admin của Teams. Mới ghép từ cuối 2025 nên còn lỏng. |
| Lòng tin doanh nghiệp | Chứng nhận SOC 2/ISO và lịch sử vận hành, mất từ 6–12 tháng trở lên | Hãng model đều đã bán gói doanh nghiệp | Một phần. Bị lớp "phụ thuộc model" kéo xuống, vì khách doanh nghiệp không muốn bị khóa vào Grok. |

### Bậc 4 · Kết luận

**Độ dày: vừa.** Cursor có lớp bền thật (vòng dữ liệu hành vi từ editor, quy trình nhóm, lòng tin doanh nghiệp). Nhưng phần lớn giá trị người dùng cảm nhận được (agent, giao diện, Composer) là loại một và đã bị hãng model chép. Các lớp bền chỉ mới bắt đầu ghép với nhau từ cuối 2025. Bằng chứng mạnh nhất: Cursor không đủ sức đứng một mình, thị phần giảm và phải bán cho một hãng model để có compute.

> **"Lớp bọc của Cursor vừa, vì agent, giao diện và cả model Composer đều là giá trị bù model yếu mà Claude Code và Codex đã chép được (thị phần giảm từ 41% xuống 26%), còn chỉ vòng dữ liệu hành vi trong editor và quy trình review của nhóm là bền, nhưng hai lớp này chưa đủ để Cursor đứng độc lập. Kết luận này sai nếu, sau khi gói rẻ bị khóa vào Grok, thị phần chi tiêu của Cursor (theo Ramp) vẫn giữ hoặc tăng trong 6–12 tháng tới, vì như vậy người dùng ở lại vì editor và quy trình chứ không vì model, tức lớp bọc dày hơn mình nghĩ."**

---

## §4. Dự đoán (12/2026 → 11/2027)

**Dự đoán 1. Cursor dồn đầu tư vào lớp quy trình nhóm và bán theo nhóm, không theo model.**
- **Dự đoán:** trong 6–12 tháng tới, phần lớn nước đi lớn của Cursor sẽ là tính năng cho cả nhóm: Projects nhiều người, review và kiểm tra bảo mật tự động trên PR, cloud agent chạy trên máy của khách, Agent SDK để công ty tự dựng quy trình. Giá sẽ tính theo số người dùng (seat) cộng mức dùng agent.
- **Dựa trên lớp:** quy trình (bền) và tích hợp editor. Lớp model đã thành của SpaceXAI.
- **Lập luận:** các nước đi gần nhất ở §1 và trên blog đều thuộc lớp này: mua Graphite (12/2025), Projects (09/2026, nhiều người từ 11/2026), cloud agent trên máy khách (09/2026), Agent SDK (10/2026) ([blog](https://cursor.com/blog), [changelog](https://cursor.com/changelog)). Lực giữ ở §2 với từng dev rất yếu, nên Cursor phải giữ *cả công ty* bằng quy trình.

**Dự đoán 2. Cursor không bỏ hẳn model bên thứ ba, nhưng biến chúng thành "trả thêm".**
- **Dự đoán:** đến 11/2027, trang giá vẫn còn Claude và GPT, nhưng chỉ dùng được ở gói đắt hoặc tính theo giá API. Grok là mặc định ở mọi gói rẻ.
- **Dựa trên lớp:** phụ thuộc model, cùng kênh và lòng tin.
- **Lập luận:** lực kéo lớn nhất trước đây là "chọn model tốt nhất của mọi hãng" (§2), còn nỗi lo lớn nhất của doanh nghiệp là bị khóa vào một hãng. Nếu bỏ hẳn model bên thứ ba, Cursor đẩy dev thẳng sang Claude Code, nơi thói quen gần như không giữ họ lại. Bảng giá sau 08/2026 (§1) đã đi đúng hướng này: Plus chỉ có Grok, model khác tính theo giá API.
- **Cách kiểm:** mở [cursor.com/pricing](https://cursor.com/pricing) vào 11/2027.

---

## §5. AI log

Công cụ: **Claude Code (model Claude Opus 5.5)** chạy trong VS Code.

| Việc | AI hay mình? | Kiểm lại thế nào |
|---|---|---|
| Đọc đề lab (mình dán đề vào chat), dựng repo: `memo.md` ở thư mục gốc, `README.md` | AI | Đối chiếu với mục "Cách nộp": tên repo, repo Public (kiểm bằng `gh repo view`), `memo.md` ở thư mục gốc. |
| Chọn sản phẩm Cursor | AI đề xuất, mình đồng ý | Kiểm ba điều kiện của Bước 0: AI đóng vai trò chính; có hơn 3 nước đi có nguồn; có review của người dùng thật (forum, báo). Có ghi chú phạm vi vì nay Cursor thuộc SpaceXAI. |
| Tìm nguồn và tổng hợp timeline §1 | AI (tìm trên web và đọc trang) | Mở lại từng link gốc: các link chính của Cursor, CNBC, TechCrunch, Fortune, Anthropic, OpenAI đều mở được. **Đã sửa:** một kết quả tìm kiếm ghi thỏa thuận SpaceX là "04/2025", link gốc CNBC ghi 21/04/2026. **Đã loại:** một nguồn yếu (blog tổng hợp) gán câu "data is the moat" cho Musk, vì không có nguồn gốc. Wikipedia có cảnh báo chứa nội dung do LLM viết, nên chỉ dùng để dò mốc; số liệu chính lấy từ CNBC và blog Cursor. |
| Viết JTBD, bảng bốn lực §2 | AI viết nháp | Đánh dấu rõ chỗ nào là *giả định* (cách làm cũ, kênh tự phục vụ). Đối chiếu lực "thói quen" với sự kiện Microsoft chặn extension C/C++. |
| Bóc lớp, gắn nhãn bền / bù model yếu, chọn độ dày §3 | AI viết nháp | Với từng lớp, hỏi lại câu "model ngày mai". Cố ý không để lớp nào cũng "bền": có 2 lớp loại một và 1 lớp là rủi ro. Vế "sai nếu" dùng một số đo kiểm được (thị phần Ramp). |
| Dự đoán §4 | AI viết nháp | Mỗi dự đoán trỏ về một lớp ở §3 và một nước đi hay một lực ở §2, kèm cách kiểm cụ thể. |
| Rà soát cuối, soát chéo nhãn với bạn cùng bàn, quyết định nộp | **Mình** | *(Ghi lại bạn cùng bàn đồng ý hay phản biện nhãn nào và mình có sửa gì.)* |

**Giới hạn đã biết:** mình chưa tự dùng thử Cursor bản sau sáp nhập. Phần trải nghiệm dựa trên blog, changelog, forum và báo chí. Số thị phần 41% → 26% là dữ liệu chi tiêu doanh nghiệp của Ramp do CNBC trích dẫn, không phải số người dùng.
