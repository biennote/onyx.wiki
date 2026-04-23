Welcome to the onyx wiki!

xây dựng bộ não riêng cho doanh nghiệp: giải mã onyx - bá chủ mã nguồn mở.
đây là con hàng ôm hơn 20.000 stars trên GitHub, dư sức giúp ae tự tay dựng lên một hệ thống tri thức (knowledge base) đánh bật cả ChatGPT bản enterprise.
hệ thống này tự trang bị máy tìm kiếm lai (hybrid search) và mạng lưới tri thức (knowledge graph) siêu việt. đến mức nội bộ Netflix với 14.000 nhân sự cũng đang phải dựa lưng vào nó để dọn dẹp mớ rác dữ liệu phân mảnh tàn khốc của họ.
1. bài toán cốt lõi mà onyx đập tan
data công ty ae có đang rải rác khắp nơi không? tin nhắn trên Slack, file cất mốc trong Google Drive, rồi lại chắp vá thêm hàng tá ghi chú trên Notion. mỗi lần tìm một quy trình hay tài liệu là một lần mò kim đáy bể.
onyx sinh ra để kết liễu thảm họa này.
nó cắm sẵn hơn 50 cái connector (đầu nối) ăn liền. tự động hút data từ mọi nền tảng phổ thông về một mối. đỉnh cao nhất là nó kế thừa nguyên vẹn bộ phân quyền (permissions) có sẵn của doanh nghiệp.
đây không phải là một hệ thống RAG băm tài liệu ngớ ngẩn. nó tự build các liên kết chéo giữa các file để tạo ra một mạng lưới tri thức AI hoàn chỉnh. nó đọc hiểu bối cảnh sâu như một chuyên gia nghiên cứu thực thụ: chẻ nhỏ câu hỏi phức tạp ra và nhả lại đáp án cực kỳ sắc lẹm.
2. đưa vào thực chiến thế nào?
lõi công nghệ của con này cực kỳ tinh gọn: backend chạy Python, frontend dùng Next.js.
nó hỗ trợ Docker tận răng, ae chỉ việc ốp thẳng lên server là chạy mượt mà.
khi hệ thống đã lên luồng, ae chui vào màn hình quản trị và tha hồ nặn ra dàn trợ lý AI chuyên biệt cho từng phòng ban.
nó cân hết từ OpenAI đến Claude. muốn cắm VLLM để chạy model nội bộ (local)? vã được luôn.
đặc biệt, chỉ cần nắm được giao thức MCP, ae có thể nhồi thêm hàng tá vũ khí tự động hóa hạng nặng vào để con AI này trực tiếp thực thi công việc.
3. chốt chặn rủi ro bảo mật (tử huyệt phải nhớ)
một khi đã nạp toàn bộ tài liệu mật của công ty vào máy, thì bài toán phân quyền là mạng sống.
mặc dù onyx trang bị SSO và cô lập quyền đọc rất khét, nhưng dưới góc độ quản trị rủi ro, anh nhấn mạnh: phải bưng cái não lõi này nhét thẳng vào mạng nội bộ (intranet) có kiểm soát khép kín.
trong trường hợp kẹt phần cứng mà bắt buộc phải xài API của OpenAI để xử lý?
vào hệ thống khóa chết ngay cái giới hạn ngân sách (spending cap) lại. nạp hàng terabyte tài liệu vào mà thả rông luồng API thì tiền núi cũng cháy sạch trong một đêm.
ae nào đang đi tìm một kho chứa data bảo mật tại gia, hoặc muốn tự tay tối ưu lại hệ thống vận hành, thì bưng ngay con này về mổ xẻ.
link bốc hàng tận gốc cho ae mổ xẻ và ốp vào hệ thống:
• trang chủ: [https://onyx.app/](https://l.facebook.com/l.php?u=https%3A%2F%2Fonyx.app%2F%3Ffbclid%3DIwZXh0bgNhZW0CMTAAYnJpZBExbDg5Zjc5bUl3SmtyOXpMS3NydGMGYXBwX2lkEDIyMjAzOTE3ODgyMDA4OTIAAR5paAg0QMr38mOfCffCHa3Mu8m1xldDhQFTgCPgpCGEQg3v7Zhpad7Bf2faTQ_aem_74rFbqnfm6EAgPUZxMhKoQ&h=AT5QtcfS1LgoN0vumpLEWY2VmEkiVm4AkwvbJXZ-PMoR5LV5RrVvXX3xLMDTcaEe94I63UFJ46H8RhnwXZzFK9OKTLLV4VwqGgimJ4KDrExofJk32uMhtQlHX1_bUnVHQ9Ky-nJ50sCrtLuygyAipOdAkbvfVIld&__tn__=-UK-R&c[0]=AT4ZZUOSqSIX1rb2sF3x3xUJbjNA7lsRXKf2FBHHhDuJguhVH1YISjdXR75JbotF8lIjW44qTSpxT1D_mGzXaRtOKhn6liRGR5RdWaM8Cdp-Z1HnqkKZxZSO6nMw3PRB0qRP3xfyvvbNfKhXQ9XiNErOKC6r0vTT_qaloXuS0itRcefdxueg4kQDqkcdIYXvyVM9QaR8pT7NayKUQiq5e81lnvpJ2HOEsT6YG9aCArYB)
• mã nguồn github: [https://github.com/onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx?fbclid=IwZXh0bgNhZW0CMTAAYnJpZBExbDg5Zjc5bUl3SmtyOXpMS3NydGMGYXBwX2lkEDIyMjAzOTE3ODgyMDA4OTIAAR6_jszqOI16ZxAOR1lu1DkKmlqS6TryMM0rImnUmICF1114O7ZQXDtCgHj-WQ_aem_f1OkqW75E5sAbJIIMNbutg)
cách đưa vào thực chiến? cực kỳ đơn giản. mở terminal lên và phang thẳng chuỗi lệnh này vào:
bước 1: kéo toàn bộ mã nguồn về máy.
git clone [https://github.com/onyx-dot-app/onyx.git](https://github.com/onyx-dot-app/onyx.git?fbclid=IwZXh0bgNhZW0CMTAAYnJpZBExbDg5Zjc5bUl3SmtyOXpMS3NydGMGYXBwX2lkEDIyMjAzOTE3ODgyMDA4OTIAAR5eVlax7QJFCgba1lKfZ1WFHAT8YI8wwI0NEm562CTpb9hWWJJ6IJJPJ_ueQw_aem_jDbM3F70xRhNdwlErXIQEA)
bước 2: chui vào đúng thư mục và kích hoạt luồng hệ thống qua docker.
cd onyx/deployment/docker_compose
docker compose -p onyx-stack up -d
xong xuôi. hệ thống sẽ tự động build và chạy ngầm. ae chỉ việc truy cập vào giao diện và bắt đầu nhào nặn não bộ cho doanh nghiệp.
