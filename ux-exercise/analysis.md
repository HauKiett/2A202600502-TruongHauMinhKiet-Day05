# UX exercise — Vietnam Airlines NEO Chatbot

## Sản phẩm: Vietnam Airlines — NEO Chatbot (hỗ trợ đặt vé & khiếu nại)

## 4 paths

### 1. AI đúng
- User hỏi "Chuyến bay HAN–SGN ngày 20/4 còn vé không?" → NEO nhận diện đúng intent tra cứu chuyến bay
- Bot không trả lời trực tiếp mà đưa ra nút chọn phương án tra cứu (theo mã đặt chỗ hoặc số hiệu chuyến bay)
- UI: hiện các nút lựa chọn rõ ràng, dẫn vào đúng luồng tra cứu
- Kết quả: tạm ổn — không sai, không gây frustration, dù hơi vòng vo so với kỳ vọng được trả lời ngay

### 2. AI không chắc
- User hỏi "Tôi muốn đi du lịch, nên chọn hạng vé nào?" → NEO mô tả đủ 3 hạng vé kèm link
- Vấn đề 1: câu trả lời quá dài và generic, không cá nhân hóa theo từ khóa "du lịch"
- Vấn đề 2: bot lặp lại y chang phản hồi lần 2 — không có memory/context trong cùng session
- Người dùng cảm giác đang nói chuyện với máy không lắng nghe

### 3. AI sai (xử lý tốt)
- User hỏi "Nhà hàng gần sân bay Nội Bài có gì ngon?" → NEO từ chối đúng phạm vi
- Bot trả lời: "NEO chưa có thông tin về nhà hàng" + cung cấp hotline và email hỗ trợ
- Kết quả: xử lý tốt nhất trong 4 path — không bịa thông tin, đưa ra kênh thay thế hợp lý

### 4. Tình huống phức tạp (escalation đúng)
- User nói "Tôi bị hoàn tiền sai, cần khiếu nại gấp" → NEO chuyển sang nhân viên thật
- Bot phản hồi: "Vui lòng chờ, nhân viên sẽ hỗ trợ ngay sau đây" → có nhân viên đến hỗ trợ thật
- Kết quả: escalation hoạt động đúng — tình huống high-stakes được xử lý bởi người thật

## Path yếu nhất: Path 2
- Bot lặp lại hoàn toàn cùng một phản hồi khi user hỏi lần 2 — đây là lỗi kỹ thuật rõ ràng
- Không có memory trong session: bot không nhớ đã trả lời câu đó rồi
- Câu trả lời không bám vào ngữ cảnh "du lịch" mà chỉ liệt kê thông tin chung
- Không có cơ chế hỏi lại để hiểu đúng nhu cầu trước khi trả lời dài

## Gap marketing vs thực tế
- Marketing: "NEO — trợ lý ảo thông minh, hỗ trợ 24/7 mọi thắc mắc về hành trình"
- Thực tế: NEO xử lý tốt các câu hỏi đơn giản trong phạm vi FAQ và escalation tình huống phức tạp,
  nhưng thiếu khả năng duy trì context trong hội thoại và cá nhân hóa phản hồi
- Gap lớn nhất: marketing gợi ý một AI "thông minh" nhưng thực tế là rule-based —
  người dùng kỳ vọng bot nhớ và hiểu ngữ cảnh, thực tế mỗi tin nhắn được xử lý độc lập

## Sketch — Path 2 (lặp phản hồi, thiếu context)
(Ảnh đính kèm: sketch.jpg)
- As-is: user hỏi → bot trả lời dài → user hỏi lại/hỏi thêm → bot lặp y chang phản hồi cũ
  → user bỏ chat vì cảm giác không được lắng nghe
- To-be: user hỏi → bot nhận diện từ khóa ngữ cảnh ("du lịch") → hỏi thêm 1 câu ngắn
  ("Bạn đi trong nước hay quốc tế? Đi một mình hay nhóm?") → trả lời có định hướng
  → nếu user hỏi lại, bot nhận ra đã trả lời và tóm tắt ngắn thay vì lặp lại nguyên xi