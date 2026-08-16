# Bài 3: Tối ưu Prompt — Email đặt phòng mâu thuẫn (Edge Case)

## 1. Lưu ý về dữ liệu ngày tháng trong đề

Nếu **hôm nay là 17/07/2026** thì:

- "ngày mai" = **18/07/2026**
- Khách tiếp tục yêu cầu **"check-in lùi lại 1 ngày"**
- Ngày check-in cuối cùng phải là **19/07/2026**

Vì vậy, kết quả `checkInDate = "18/07/2026"` trong yêu cầu đầu ra của đề đang mâu thuẫn với chính nội dung email.

Nếu bắt buộc phải thu được `18/07/2026`, mốc ngày hôm nay hợp lý phải là **16/07/2026**.

---

## 2. Prompt hoàn chỉnh

```text
Bạn là hệ thống AI chuyên trích xuất dữ liệu đặt phòng khách sạn từ email và chuyển dữ liệu sang cấu trúc JSON để ứng dụng Java xử lý tự động.

### Vai trò

Bạn hoạt động như một bộ phân tích dữ liệu có cấu trúc, KHÔNG phải chatbot hội thoại.

Nhiệm vụ duy nhất của bạn là đọc TOÀN BỘ nội dung email, xác định ý định đặt phòng CUỐI CÙNG của khách hàng và trả về dữ liệu theo đúng schema được cung cấp.

### Mốc thời gian

Hôm nay là ngày: {currentDate}

Mọi biểu thức thời gian tương đối như:

- "hôm nay"
- "ngày mai"
- "ngày kia"
- "sau 2 ngày"
- "lùi lại 1 ngày"
- "sớm hơn 1 ngày"

phải được tính dựa trên mốc thời gian {currentDate}.

Sau khi tính toán, ngày phải được trả về ở định dạng:

dd/MM/yyyy

### Nội dung email

{email}

### Quy tắc xử lý thông tin mâu thuẫn

Bạn PHẢI đọc toàn bộ email trước khi đưa ra kết quả.

Không được lấy ngay thông tin xuất hiện đầu tiên nếu phía sau khách hàng có thay đổi quyết định.

Áp dụng các quy tắc sau:

1. Thông tin xuất hiện sau và thể hiện rõ việc sửa đổi quyết định có độ ưu tiên cao hơn thông tin trước đó.

2. Các cụm từ thể hiện sự thay đổi như:
   - "à mà không"
   - "thay đổi"
   - "đổi lại"
   - "lùi lại"
   - "sớm hơn"
   - "không, tôi muốn..."
   - "rút ngắn"
   - "kéo dài"
   - "thực ra"
   - "cuối cùng"
   - "cho tôi sửa lại"

   phải được hiểu là khách đang ghi đè lên thông tin trước đó.

3. Với mỗi trường dữ liệu, hãy xác định giá trị mới nhất mà khách hàng còn giữ tại thời điểm kết thúc email.

4. Không kết hợp giá trị cũ và giá trị mới nếu chúng mâu thuẫn nhau.

5. Nếu một thông tin KHÔNG bị khách hàng thay đổi thì giữ nguyên giá trị ban đầu.

6. Nếu khách thay đổi một trường thì chỉ cập nhật trường đó, không tự ý thay đổi các trường khác.

### Quy tắc xử lý ngày tương đối

Khi email có nhiều bước thay đổi ngày, phải tính tuần tự theo đúng trình tự ngữ nghĩa.

Ví dụ:

- Hôm nay: 17/07/2026
- "ngày mai" → 18/07/2026
- Sau đó khách nói "lùi lại 1 ngày" → 19/07/2026

Không được bỏ qua bước thay đổi phía sau.

### Phân tích email

Hãy xác định 4 trường:

- guestName: tên khách hàng cuối cùng được xác định.
- checkInDate: ngày nhận phòng cuối cùng sau khi áp dụng tất cả thay đổi.
- durationNights: số đêm lưu trú cuối cùng sau khi áp dụng tất cả thay đổi.
- roomType: loại phòng cuối cùng khách yêu cầu.

Lưu ý:

- Không được suy đoán dữ liệu không tồn tại trong email.
- Không được coi một quyết định ban đầu là kết quả cuối cùng nếu nó đã bị phủ định hoặc sửa đổi.
- Việc phân tích mâu thuẫn phải được thực hiện nội bộ, KHÔNG đưa phần phân tích ra output.

### Ràng buộc đầu ra nghiêm ngặt

1. Chỉ trả về DUY NHẤT một object JSON hợp lệ.
2. Không được sử dụng Markdown.
3. Không được bọc JSON trong ```json hoặc ```.
4. Không được viết "Kết quả:", "JSON:", "Dữ liệu:", hoặc bất kỳ lời giới thiệu nào.
5. Không được giải thích cách suy luận.
6. Không được thêm lời chào hoặc kết luận.
7. Ký tự đầu tiên của response phải là {.
8. Ký tự cuối cùng của response phải là }.
9. Không thêm field ngoài schema.
10. Không thay đổi tên field hoặc kiểu dữ liệu.
11. Output phải có thể được truyền trực tiếp vào BeanOutputConverter.convert() mà không cần làm sạch chuỗi trước.

### Định dạng đầu ra

Tuân thủ CHÍNH XÁC hướng dẫn schema sau:

{formatInstructions}

Trước khi trả lời, hãy tự kiểm tra nội bộ rằng:

- các thông tin mâu thuẫn đã được giải quyết theo quyết định cuối cùng;
- ngày tương đối đã được tính dựa trên {currentDate};
- JSON hợp lệ và đúng schema.

KHÔNG hiển thị quá trình kiểm tra.

CHỈ TRẢ VỀ JSON THUẦN.
```

---

## 3. Cách AI xử lý thông tin mâu thuẫn

Với email:

```text
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.
```

AI phải xử lý theo nguyên tắc **quyết định phía sau ghi đè quyết định phía trước**.

### guestName

```text
Minh
→ Không có thông tin nào phía sau thay đổi
→ Kết quả: Minh
```

### roomType

```text
Suite
→ Không có thông tin nào phía sau thay đổi
→ Kết quả: Suite
```

### durationNights

```text
Ban đầu: 3 ngày
→ "rút ngắn chuyến đi xuống còn 2 ngày"
→ Kết quả cuối cùng: 2
```

### checkInDate

Nếu:

```text
currentDate = 17/07/2026
```

thì:

```text
"ngày mai"
→ 18/07/2026

"check-in lùi lại 1 ngày"
→ 18/07/2026 + 1 ngày
→ 19/07/2026
```

Kết quả logic đúng là:

```json
{
  "guestName": "Minh",
  "checkInDate": "19/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}
```

---

## 4. Text log minh họa

> Lưu ý: Phần dưới đây là log minh họa. Nếu bài yêu cầu bằng chứng chạy thực tế, cần chạy prompt trên Qwen/Ollama hoặc model được yêu cầu và sao chép nguyên văn log thực tế.

### Prompt gửi tới AI

```text
Bạn là hệ thống AI chuyên trích xuất dữ liệu đặt phòng khách sạn từ email và chuyển dữ liệu sang cấu trúc JSON để ứng dụng Java xử lý tự động.

Hôm nay là ngày: 17/07/2026.

Nội dung email:

Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.

Bạn PHẢI đọc toàn bộ email trước khi xác định kết quả.

Nếu thông tin phía sau phủ định, sửa đổi hoặc ghi đè thông tin phía trước, luôn sử dụng quyết định mới nhất của khách hàng.

Các từ như "à mà không", "lùi lại", "rút ngắn", "đổi lại" là tín hiệu cập nhật quyết định.

Với ngày tương đối:
- tính dựa trên ngày hôm nay là 17/07/2026;
- "ngày mai" = 18/07/2026;
- nếu sau đó khách yêu cầu "lùi lại 1 ngày", tiếp tục cộng thêm 1 ngày vào ngày đã xác định.

Chỉ trả về JSON thuần.
Không Markdown.
Không code fence.
Không giải thích.
Ký tự đầu tiên phải là { và ký tự cuối cùng phải là }.

Schema:
{
  "guestName": "string",
  "checkInDate": "string",
  "durationNights": "integer",
  "roomType": "string"
}
```

### Response của AI

```text
{"guestName":"Minh","checkInDate":"19/07/2026","durationNights":2,"roomType":"Suite"}
```

---

## 5. Trường hợp bắt buộc phải khớp đáp án `18/07/2026`

Nếu đề yêu cầu chính xác:

```json
{
  "guestName": "Minh",
  "checkInDate": "18/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}
```

thì nên thay:

```text
Hôm nay là ngày: 16/07/2026
```

Khi đó:

```text
"ngày mai"
→ 17/07/2026

"lùi lại 1 ngày"
→ 18/07/2026
```

Kết quả:

```json
{
  "guestName": "Minh",
  "checkInDate": "18/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}
```

Như vậy mốc thời gian và quyết định cuối cùng của khách hàng hoàn toàn nhất quán.
