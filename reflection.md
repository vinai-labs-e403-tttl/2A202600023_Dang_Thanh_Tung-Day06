# Individual reflection — Đặng Thanh Tùng (2A202600023)

## 1. Role
Core engineer. Phụ trách đưa ra ý tưởng và code luồng agent chính.

## 2. Đóng góp cụ thể
- Design và code luồng Agent chính sử dụng langgraph có memory trả lời câu hỏi tìm đường đi bằng bus.
- Tìm hiểu và đưa ra quyết định sử dụng tool call google map api cho tìm đường.
- Test case muốn đi bằng OCT1 free (mà google map ko hỗ trợ), yêu cầu thành viên bổ xung tool call cho OCT, crawl data json trên local.
- Design và code UI react
- Review và merge code cho team

## 3. SPEC mạnh/yếu
Mạnh nhất: phần Trust + Failure modes rất rõ ràng, đặc biệt đã chỉ ra rủi ro nguy hiểm nhất là hallucinate tuyến không tồn tại và có mitigation cụ thể (validate với route DB, fallback "không có dữ liệu", confidence/disclaimer).
Mạnh thứ hai: phần Eval metrics có threshold và red flag rõ (route precision, correction rate, fallback rate, latency p95), giúp team biết khi nào cần dừng để sửa thay vì làm theo cảm tính.
Yếu nhất: một số giả định ở ROI còn thô (benefit/retention chưa gắn chặt dữ liệu thực nghiệm ban đầu), nên cần kế hoạch đo thực tế theo tuần để tránh overestimate tác động.
Điểm cần cải thiện thêm: cần mô tả rõ hơn quy trình vận hành correction_log → phân tích → cập nhật prompt/logic theo chu kỳ (ví dụ weekly review), để data flywheel thành action cụ thể hơn.

## 4. Đóng góp khác
- Test prompt với nhiều tình huống khác nhau, đưa ra phản hồi.

## 5. Điều học được
Sử dụng LangGraph với tools call có memory.
Tập trung xử lý vấn đề người dùng cần nhất 1 cách chất lượng mà ko nên làm nhiều tính năng lan man.

## 6. Nếu làm lại
Dựng core agent sớm hơn và test luôn system prompt trên CLI mà ko cần chờ UI.
Có thể thêm các tool khác như xác định vị trí để trả lời được nhiều câu hỏi hơn.

## 7. AI giúp gì / AI sai gì
- **Giúp:** 
  - Dùng openai để brainstorm làm cách nào để lấy được đường đi => google map api
  - Dùng stich để thiết kế màn hình => AI Studio để sinh code react
- **Sai/mislead:** Stich sinh ra 1 màn hình hiển thị lịch trình đi realtime, AI vừa tư vấn trên lịch trình đó (vd: xuống nhỡ chuyến thì làm sao) => scope quá rộng