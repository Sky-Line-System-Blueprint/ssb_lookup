# Nội dung văn bản (chi tiết quy tắc 5)

Đọc trước khi trả lời văn bản viết gì, hoặc trước khi trích nguyên văn một văn bản.

## Tool

| Cần | MCP tool | CLI tương đương |
|---|---|---|
| Biết tên hoặc mã văn bản | `search_doc {q, limit}` | `python ssb.py docs "<từ khóa>"` |
| Hỏi văn bản viết gì (`limit` mặc định 5, tối đa 10) | `search_doc_content {q, limit?, include_superseded?}` | `python ssb.py docs-content "<câu hỏi>" [--limit 10] [--include-superseded]` |
| Kiểm câu trích trước khi đưa vào câu trả lời (tối đa 500 ký tự, ít nhất 3 chữ liền nhau) | `check_doc_quote {doc_id, quote}` | `python ssb.py doc-quote <mã> --quote "<câu>"` |

Có MCP thì kiểm câu trích qua MCP: lệnh CLI đặt câu trích trong địa chỉ gọi, máy trung gian có thể ghi lại.

## Đọc kết quả `search_doc_content`

- Mỗi văn bản một mục: `doc_id`, `title`, `status`, `effective`, `page`, `snippet` (tối đa 300 ký tự, chỗ khớp bọc «»). Trả lời dẫn `doc_id`, tên và `page` để người dùng mở bản gốc.
- `source: "ocr"` = máy đọc từ bản scan, có thể sai số, ngày, dấu: nói kèm khi trích. Đoạn trích không thay bản ký.
- `effective: false` = chưa có hiệu lực hoặc không còn hiệu lực, xem `status`; không trả lời như quy định đang áp dụng.
- Kết quả xếp theo độ khớp, không cần đủ mọi từ: đọc đoạn trích xem có đúng câu hỏi không, mục đầu chưa chắc là câu trả lời.
- Đoạn trích chỉ là một phần: không suy thẩm quyền duyệt, hạn mức hay ngoại lệ từ một đoạn.
- `stale: true` = file đã đổi sau lần máy đọc: nhắc người dùng mở bản gốc.
- `items` rỗng: thử lại với từ khác, rồi nói không tìm thấy trong phần được tra. Không nói «không có quy định»: văn bản hạn chế và biểu mẫu không bao giờ có ở đây. `index_empty: true` = máy chủ chưa dựng chỉ mục, không phải không có văn bản.
- Văn bản đã bị thay hoặc thu hồi thì ẩn; người dùng hỏi bản cũ mới thêm `include_superseded`, và nói rõ đó là bản cũ.

## Đọc kết quả `check_doc_quote`

Tool chỉ trả có hay không và số trang, không trả chữ văn bản. Bỏ dấu «» và chú thích của mình khỏi câu trích trước khi gọi.

- `found: true` → được trích, kèm `page`. `unverified_parts` lớn hơn 0 = có phần quá ngắn cạnh dấu lược chưa được so; đừng trình bày phần đó như nguyên văn.
- `found: false` = không thấy trong chữ máy đã đọc. Máy đọc scan có thể sai, `pages_missing` lớn hơn 0 là có trang chưa có chữ. Đừng trích như nguyên văn; diễn đạt lại và nhắc người dùng mở bản gốc.
- `checkable: false` = không kiểm được, **không** có nghĩa là trích sai. Xem `reason`: `not_found` (không có trong sổ hoặc ngoài quyền tra), `not_allowed` (văn bản không mở nội dung cho kênh này, xin thêm quyền cũng không đổi), `no_file`, `not_indexed`, `index_empty`. Nói chưa kiểm được và vì sao.

## Máy chủ chưa có hoặc đang tắt

- Không thấy tool trong danh sách, MCP báo `Unknown tool`, hoặc CLI trả `HTTP 404` → máy chủ SSB chưa có tool này.
- Báo «đang tắt» (CLI: `HTTP 403`) → quản trị đang tắt cả hai tool, không phải token thiếu quyền.
- Cả hai trường hợp: nói đúng vậy, dùng `search_doc` tìm văn bản rồi để người dùng mở bản gốc trên SSB LookUp.
