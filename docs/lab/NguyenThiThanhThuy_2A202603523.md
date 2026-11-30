# Phiếu hỗ trợ phần việc – Steward dữ liệu

**Thành viên:** Nguyễn Thị Thanh Thúy  
**Vai trò:** Steward dữ liệu  
**Phạm vi được giao:** REPORT Phần A, câu 1–4 và Dòng thời gian; rà bằng chứng cho mọi kết luận.

> **Lưu ý về phạm vi nguồn:** Repository này có hai loại tài liệu khác nhau: (1) bộ dữ liệu CaseCo giả lập dùng cho lab “doanh thu kênh Ví giảm 18%”; (2) hồ sơ tóm tắt ba sự kiện có thật, trong đó có Robodebt. Không được dùng email/ticket/log CaseCo làm bằng chứng cho Robodebt. Tệp `docs/ho-so-ca/robodebt.md` chỉ là tóm tắt ngắn, không cung cấp timeline chi tiết ai phát hiện ở thời điểm nào. Vì vậy, các mốc dưới đây chỉ áp dụng nếu nhóm đang làm **case CaseCo**. Nếu nhóm đã được giao **Robodebt**, cần dùng báo cáo Royal Commission làm nguồn riêng và không sao chép timeline CaseCo.

## 1. Bảng kiểm nguồn chứng cứ cho CaseCo

Các số dòng dưới đây tính từ dòng tiêu đề của CSV (dòng 1 là header). Tên chức danh được ghi đúng theo trường dữ liệu; không suy đoán danh tính cá nhân.

| Mốc / nội dung cần kiểm tra | Dữ kiện có trong nguồn | Nguồn chính xác | Cách sử dụng và giới hạn |
|---|---|---|---|
| Thay đổi định dạng dữ liệu từ phía cổng thanh toán | Release note ghi trường `amount` chuyển sang đơn vị nghìn đồng, có 3 chữ số thập phân; thí điểm W03 từ 24/02 | `data/incident/emails.csv`, dòng 2 (20/02/2026 17:45) | Bằng chứng về thông báo thay đổi định dạng và ngày áp dụng dự kiến. Không tự suy ra bên nhận đã phê duyệt ý nghĩa nghiệp vụ. |
| Kế hoạch triển khai | Email thông báo triển khai PayGW v4.2 cho W03 vào 22:00 ngày 23/02 | `data/incident/emails.csv`, dòng 3 (23/02/2026 18:10) | Mốc triển khai theo kế hoạch. Email không chứng minh đã có kiểm thử/đối soát thành công. |
| Lỗi kỹ thuật xuất hiện trong log | Job `ingest_paygw_settle` báo schema drift: `amount int64 -> decimal(18,3)`, auto-cast, load continued; ngày chạy 25/02, dữ liệu ngày 24/02 | `data/incident/etl_job_log.csv`, dòng 202 | Đây là bằng chứng log trực tiếp về cảnh báo. Job vẫn tiếp tục; không đồng nghĩa dữ liệu đúng về đơn vị đo. |
| Cảnh báo được xử lý như thế nào | Ticket T-1041 được tạo 25/02 01:36, đóng 09:05 cùng ngày; resolution “Won't fix: auto-cast OK, số dòng không đổi. Không hỏi bên nguồn.” | `data/incident/tickets.csv`, dòng 2 | Bằng chứng về quyết định đóng ticket và lý do ghi trong ticket. Không được gọi đây là phê duyệt nghiệp vụ nếu không có tài liệu khác. |
| Hợp đồng W05 kết thúc | Kênh Ví thông báo W05 không gia hạn, hết hợp đồng 28/02; W05 chiếm khoảng 8% số giao dịch Ví | `data/incident/emails.csv`, dòng 4 (27/02/2026 09:30) | Là yếu tố có thật trong case, nhưng không giải thích thay đổi đơn vị `amount` của W03. Tránh gộp hai sự kiện thành một nguyên nhân. |
| Báo cáo giảm doanh thu 18% | Báo cáo tuần 23/02–01/03 cho biết doanh thu kênh Ví giảm khoảng 18%, giả thuyết có thể do W05; số liệu lấy từ dashboard | `data/incident/emails.csv`, dòng 5 (02/03/2026 08:15) | Bằng chứng về điều mà nhóm Phân tích kinh doanh báo cáo và giả thuyết ban đầu, chưa phải kết luận nguyên nhân. |
| Quyết định ngân sách | CFO cắt 3,2 tỷ đồng ngân sách marketing Ví Q2, chuyển sang kênh thẻ và dừng chiến dịch đồng thương hiệu W03 dự kiến 16/03 | `data/incident/emails.csv`, dòng 6 (03/03/2026 15:20) | Bằng chứng quyết định quản trị và hậu quả kinh doanh. |
| Tín hiệu phản biện từ vận hành | Trưởng Kênh Ví báo số chuyến W03 không giảm, đề nghị kiểm tra dashboard; cho biết đã mở T-1057 | `data/incident/emails.csv`, dòng 7 (04/03/2026 16:45) | Bằng chứng một người dùng nghiệp vụ đã nghi ngờ số liệu. Đối chiếu ticket để xác định tình trạng tiếp nhận. |
| Ticket không có người nhận | T-1057 mở 04/03 16:40, trạng thái Open, assignee trống; mô tả ghi hàng đợi nhóm Phân tích kinh doanh không có SLA và không có người trực | `data/incident/tickets.csv`, dòng 4 | Bằng chứng về lỗ hổng tiếp nhận/escalation. Không khẳng định ai đã đọc ticket nếu hồ sơ không ghi. |
| Hủy chiến dịch và phí | Marketing xác nhận đã gửi thông báo hủy chiến dịch W03 cho đối tác và agency; phí hủy 180 triệu đồng | `data/incident/emails.csv`, dòng 8 (06/03/2026 10:00) | Bằng chứng hậu quả trực tiếp được ghi trong email. |
| Phát hiện chênh lệch khi khóa sổ | FP&A ghi nhận doanh thu Ví trên dashboard thấp hơn GL khoảng 3%, mở T-1063 | `data/incident/emails.csv`, dòng 9 (16/03/2026 10:10); `data/incident/tickets.csv`, dòng 5 | Mốc phát hiện qua đối soát tài chính; phân biệt với tín hiệu nghi vấn W03 ngày 04/03. |
| Truy nguyên nguyên nhân | DE Lead báo file W03 dùng nghìn đồng từ 24/02 nhưng ETL coi là đồng; cảnh báo schema drift ngày 25/02 đã bị đóng; dự kiến sửa ETL và nạp lại từ 24/02 | `data/incident/emails.csv`, dòng 10 (17/03/2026 19:30) | Bằng chứng kết luận điều tra nội bộ được gửi sau khi đối soát. |
| Chiến dịch bị dời | CFO khôi phục ngân sách Ví Q2; chiến dịch W03 đã hủy nên dời sang Q3 | `data/incident/emails.csv`, dòng 11 (19/03/2026 09:00) | Bằng chứng quyết định khôi phục ngân sách và trạng thái chiến dịch. |
| Ước tính doanh thu lỡ | Kênh Ví ước tính doanh thu cước lỡ trong hai tuần khoảng 350–600 triệu đồng, dựa trên chiến dịch cùng kỳ năm trước; email ghi rõ chưa đối chiếu | `data/incident/emails.csv`, dòng 12 (20/03/2026 14:00) | Chỉ được gọi là ước tính chưa đối chiếu, không trình bày như thiệt hại đã xác nhận. |

## 2. Dòng thời gian chứng cứ – CaseCo

Bảng này sắp xếp lại sự kiện theo thời gian để nhóm đối chiếu khi tự hoàn thiện phần “Dòng thời gian” trong `REPORT.md`. Cột “Ý nghĩa cần nhóm tự kết luận” để trống nội dung kết luận quản trị theo yêu cầu học tập.

| Ngày, giờ | Sự kiện được nguồn ghi nhận | Vai trò/chức danh xuất hiện trong nguồn | Bằng chứng | Ý nghĩa cần nhóm tự kết luận |
|---|---|---|---|---|
| 20/02/2026 17:45 | Release note thông báo `amount` chuyển sang nghìn đồng, 3 chữ số thập phân; thí điểm W03 từ 24/02 | PAY-PM | `emails.csv:2` | Nhóm xác định việc thông báo thay đổi đã được tiếp nhận/đánh giá ra sao. |
| 23/02/2026 18:10 | Thông báo triển khai PayGW v4.2 cho W03 vào 22:00 | PAY-PM; người nhận pay-ops và wallet-ops | `emails.csv:3` | Nhóm xác định điểm kiểm tra trước/sau triển khai có bằng chứng hay không. |
| 24/02/2026 | Ngày dữ liệu W03 bắt đầu dùng định dạng mới theo release note | PAY-PM (theo release note) | `emails.csv:2`; đối chiếu `etl_job_log.csv:202` | Đây là ngày bắt đầu thay đổi dữ liệu đầu vào; không nhầm với ngày log ghi cảnh báo. |
| 25/02/2026 01:30–01:33 | ETL ghi WARN schema drift và tự ép kiểu; job vẫn load | `ingest_paygw_settle` / scheduler | `etl_job_log.csv:202` | Nhóm đánh giá cảnh báo đo được nào xuất hiện. |
| 25/02/2026 01:36–09:05 | Ticket T-1041 được mở rồi đóng với lý do auto-cast OK, số dòng không đổi, không hỏi bên nguồn | Monitoring bot; DE-ONCALL-01 | `tickets.csv:2` | Nhóm xác định quyết định xử lý cảnh báo và căn cứ được ghi nhận. |
| 27/02/2026 09:30 | Kênh Ví thông báo W05 kết thúc hợp đồng ngày 28/02 | WALLET-HEAD | `emails.csv:4` | Phân biệt sự kiện W05 với lỗi đơn vị W03. |
| 02/03/2026 08:15 | Báo cáo tuần ghi doanh thu Ví giảm khoảng 18%, nêu W05 như giả thuyết | PTKD-01 | `emails.csv:5` | Nhóm xác định đây là lúc số liệu dashboard được báo cáo ra sao. |
| 03/03/2026 15:20 | CFO quyết định cắt 3,2 tỷ đồng ngân sách và dừng chiến dịch W03 | CFO | `emails.csv:6` | Nhóm đánh giá quyết định đã dựa vào thông tin nào tại thời điểm đó. |
| 04/03/2026 16:40–16:45 | T-1057 được mở; Kênh Ví báo số chuyến W03 không giảm nhưng dashboard gần bằng 0; ticket không có assignee | WALLET-HEAD; hàng đợi Phân tích kinh doanh | `tickets.csv:4`; `emails.csv:7` | Nhóm phân biệt “đã có người nêu nghi vấn” với “đã có người nhận và xử lý”. |
| 06/03/2026 10:00 | Marketing xác nhận hủy chiến dịch W03; phí hủy 180 triệu đồng | MKT-HEAD | `emails.csv:8` | Mốc hậu quả kinh doanh được xác nhận bằng email. |
| 16/03/2026 10:05–10:10 | FP&A mở T-1063 vì dashboard thấp hơn GL khoảng 3% | FPA-01; FP&A | `tickets.csv:5`; `emails.csv:9` | Đây là mốc đối soát tài chính phát hiện chênh lệch định lượng. |
| 17/03/2026 11:30 | T-1064 ghi chênh lệch tập trung ở W03 từ 24/02; `amount` nhỏ hơn khoảng 1.000 lần | PTKD-01; DE-LEAD | `tickets.csv:6` | Bằng chứng truy vết định lượng trong ticket. |
| 17/03/2026 19:30 | DE Lead gửi kết luận nguyên nhân và kế hoạch sửa ETL, nạp lại từ 24/02 | DE-LEAD | `emails.csv:10` | Mốc nguyên nhân được thông báo chính thức trong hồ sơ. |
| 19/03/2026 09:00 | CFO khôi phục ngân sách; chiến dịch W03 dời sang Q3 | CFO | `emails.csv:11` | Mốc điều chỉnh quyết định kinh doanh. |
| 20/03/2026 14:00 | Kênh Ví gửi ước tính doanh thu lỡ 350–600 triệu đồng, chưa đối chiếu | WALLET-HEAD | `emails.csv:12` | Phải ghi rõ đây là ước tính, không phải số đã kiểm toán. |

## 3. Những câu hỏi cần hoàn thiện trong REPORT Phần A (câu 1–4)

Để tuân thủ yêu cầu của bài lab, thành viên được giao cần tự viết câu trả lời cuối cùng dựa trên các bằng chứng ở trên. Trước khi chốt, hãy kiểm tra:

1. **Câu 1 – Tóm tắt một câu:** Có nêu đúng đối tượng dữ liệu, thời điểm, biểu hiện và tác động không? Không đưa giả thuyết W05 thành nguyên nhân đã xác nhận.
2. **Câu 2 – Lỗi gì tồn tại:** Có phân biệt thay đổi đơn vị dữ liệu (`nghìn đồng` so với `đồng`) với thay đổi kiểu dữ liệu (`int64` sang `decimal(18,3)`) không? Hai điều này liên quan nhưng không đồng nghĩa.
3. **Câu 3 – Ai thấy, khi nào:** Cần nêu ít nhất hai mốc khác nhau: cảnh báo kỹ thuật ngày 25/02; tín hiệu nghiệp vụ từ Kênh Ví ngày 04/03; đối soát FP&A ngày 16/03. Không viết “được phát hiện ngày 16/03” mà bỏ qua cảnh báo và ticket trước đó.
4. **Câu 4 – Quyết định bị thiếu:** Viết thành một quyết định quản trị cụ thể, không chỉ ghi “ETL sai” hoặc “cần kiểm tra dữ liệu”. Câu trả lời phải chỉ rõ quyết định nào cần có trước khi chấp nhận thay đổi schema/đơn vị và trước khi đóng cảnh báo; đối chiếu handout 02–05 và Rubric.

## 4. Ranh giới với case Robodebt

Tệp `docs/ho-so-ca/robodebt.md` chỉ hỗ trợ các dữ kiện khái quát sau:

- Hệ thống tự động dùng income averaging (lấy thu nhập trung bình năm chia đều cho từng kỳ), trong khi luật yêu cầu tính theo thu nhập thực của từng kỳ (`robodebt.md:3`).
- Báo cáo Ủy ban Hoàng gia nêu hoàn 746 triệu AUD cho khoảng 381.000 người; tổng nợ bị xóa/giảm 1,751 tỷ AUD, đã gồm khoản hoàn (`robodebt.md:5`).
- Báo cáo Royal Commission được công bố 07/07/2023 và có 57 khuyến nghị (`robodebt.md:7–9`).

**Nguồn trong ZIP không đủ** để xác định chính xác cá nhân/chức danh nào đầu tiên phát hiện sai phạm, thời điểm phát hiện nội bộ, hoặc dựng timeline đầy đủ từ 2015 đến 2019. Nếu case nhóm là Robodebt, không sử dụng timeline CaseCo ở mục 2; cần đối chiếu trực tiếp báo cáo Royal Commission và trích dẫn trang/đoạn cụ thể trước khi điền câu 1–4.

## 5. Danh sách kiểm tra của Steward trước khi bàn giao cho TV3, TV4

- [ ] Mỗi kết luận trong Phần A có nguồn, ngày và dòng cụ thể.
- [ ] Phân biệt sự kiện được ghi nhận, giả thuyết ban đầu và kết luận điều tra sau cùng.
- [ ] Phân biệt “có người thấy” với “có người nhận trách nhiệm xử lý”.
- [ ] Không gộp sự kiện W05 hết hợp đồng với lỗi định dạng dữ liệu W03.
- [ ] Không coi số dòng ETL không đổi là bằng chứng giá trị/đơn vị tiền tệ đúng.
- [ ] Câu 4 được nhóm thống nhất sớm và chuyển cho TV3, TV4; ghi rõ nội dung đã chốt và bằng chứng nền.
- [ ] Không chỉnh sửa bất kỳ tệp nào trong `data/`, `data/MANIFEST.json` hoặc `labkit/`.

---

**Người chuẩn bị phiếu đối chiếu:** Nguyễn Thị Thanh Thúy – Steward dữ liệu.
