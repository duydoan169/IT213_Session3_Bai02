- Bài 2: Đọc hiểu & Dò lỗi — Endpoint Stream “giả SSE”

- 1. Chỉ ra nguyên nhân lỗi cốt lõi:
    - Thiếu cấu hình Media Type cho SSE: Trong annotation @GetMapping không khai báo thuộc tính produces = MediaType.TEXT_EVENT_STREAM_VALUE (hoặc "text/event-stream").
    - Khi không có MediaType SSE, Spring Boot / WebFlux mặc định hiểu response trả về là application/json hoặc text/plain. Do đó, WebFlux sẽ gom toàn bộ các chunk trong Flux lại (buffer) cho đến khi stream hoàn tất rồi mới gửi toàn bộ về client một lần duy nhất, làm mất tính năng stream thời gian thực và khiến client bị blocking chờ đợi.
    - Nguy cơ NullPointerException: Chunk cuối cùng hoặc chunk metadata của LLM có thể chứa giá trị null. Nếu không lọc (null-check), luồng Flux sẽ bị lỗi văng exception giữa chừng.

- 2. Cơ chế truyền dữ liệu Stream SSE của WebFlux:
    - Giao thức SSE (Server-Sent Events) hoạt động trên một kết nối HTTP được giữ mở liên tục (Keep-Alive) với Header Content-Type: text/event-stream.
    - Mỗi khi LLM sinh ra một token mới, Spring AI bắn ra một ChatResponse chunk. WebFlux nhận sự kiện này và đẩy ngay lập tức (flush) một dòng data: <nội dung>\n\n về client theo thời gian thực mà không đóng kết nối.
    - Trình duyệt/Client lắng nghe qua EventSource và render từng ký tự ngay khi nhận được mà không cần đợi toàn bộ câu trả lời hoàn tất.

- 3. Các điểm đã được sửa đổi và tối ưu trong mã nguồn project:
    - Đã thêm produces = MediaType.TEXT_EVENT_STREAM_VALUE vào @GetMapping của ChatStreamController.
    - Bổ sung bước kiểm tra null-safety và filter để loại bỏ các chunk rỗng/null trước khi emit về client.
    - Chi tiết mã nguồn hoàn chỉnh đã được triển khai tại file ChatStreamController.java trong package com.rikkei.ai.controller.