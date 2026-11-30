# Báo cáo nhóm · Mổ xẻ một sự cố

Thay mọi dấu "…" bằng nội dung của nhóm. Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** Đen Hồng
- **Thành viên:** Hoàng Lam Minh (Trưởng nhóm), Nguyễn Thị Thanh Thúy (Steward dữ liệu), Nguyễn Thị Hồng San (Phụ trách quyền riêng tư), Đinh Thị Hường (Phụ trách rủi ro AI, Người trình bày)
- **Ca được giao:** Robodebt (Chính phủ Úc, 2015–2019)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** sự cố xảy ra vì quyết định nào chưa ai ra? …
- **Con số đáng chú ý nhất:** thiệt hại hoặc độ trễ phát hiện, kèm khoảng ước đoán. …
- **Đề nghị:** chức danh nào phê duyệt kiểm soát nào, trước ngày nào. …

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| … | Lỗi bắt đầu | … | … |
| … | … | … | … |
| … | Được phát hiện | … | … |
| … | Được xử lý | … | … |

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | … | … |
| 2 | Lỗi gì tồn tại? | … | … |
| 3 | Ai đã thấy, khi nào? | … | … |
| 4 | Quyết định nào đã không được ra? | … | … |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | … | … |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | … | … |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | … | … |

## Phần B · Thẻ kiểm soát

> Ba thẻ đặt đúng ba điểm kiểm soát AI của khóa (phê duyệt mô hình, dùng dữ liệu ở điểm hai hệ thống trao đổi số liệu, theo dõi sau triển khai). Robodebt là hệ thống tự động, chưa phải AI, nhưng cùng bài học về điểm phê duyệt và theo dõi ([`robodebt.md`](../../docs/ho-so-ca/robodebt.md), dòng 11). Số tiền tính bằng đô la Úc (AUD). Thiệt hại dùng để so sánh: 1,751 tỷ AUD nợ bị xóa hoặc giảm, đã gồm 746 triệu AUD hoàn cho khoảng 381.000 người ([`robodebt.md`](../../docs/ho-so-ca/robodebt.md), dòng 5).

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng phê duyệt pháp lý bắt buộc trước khi bật hoặc đổi quy tắc tính nợ tự động |
| Đặt ở đâu | Điểm kiểm soát AI "phê duyệt mô hình": ngay trước khi một phiên bản quy tắc tính nợ được đưa lên môi trường chạy thật (các phiên bản OCI 7/2016, EIC 2/2017, CUPI 9/2018) |
| Ngưỡng hoặc điều kiện | Chỉ được triển khai khi sổ phê duyệt có đủ 3 điều kiện: (1) một ý kiến pháp lý viết cho đúng phiên bản này, hỏi thẳng "dùng thu nhập năm của Cơ quan Thuế (ATO) chia bình quân làm căn cứ duy nhất để ra nợ có đúng Luật An sinh xã hội 1991 không" và kết luận "hợp pháp"; (2) không còn ý kiến pháp lý nào, nội bộ hay thuê ngoài, kết luận "trái luật" hoặc "chưa chắc" mà chưa được trả lời bằng văn bản; (3) mã băm (hash) của phiên bản quy tắc trùng mã băm đã được phê duyệt. Thiếu một điều kiện là chặn |
| Người ký (một chức danh) | Trưởng pháp chế (Chief Counsel) của Bộ Dịch vụ Nhân sinh (DHS), đơn vị vận hành hệ thống |
| Tự động thế nào | Pipeline triển khai của hệ thống tính nợ gọi sổ phê duyệt; không tìm thấy bản ghi khớp mã băm, trạng thái "hợp pháp" và không có ý kiến mở thì job triển khai thất bại. Không có nút bỏ qua: muốn ngoại lệ phải tạo bản ghi phê duyệt mới |
| Bằng chứng để lại | Bản ghi phê duyệt (số hiệu ý kiến pháp lý, nguyên văn câu hỏi đã hỏi, chức danh người ký, ngày, mã băm phiên bản); log triển khai đạt hoặc bị chặn |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | **Chi phí:** 50.000–150.000 AUD mỗi lần (giả định 2–4 tuần công luật sư nội bộ hoặc thuê ngoài) × 3 phiên bản quy tắc trong 2016–2019 = 0,15–0,45 triệu AUD. **Rủi ro:** giả định 10–30% khả năng một quy tắc trái luật lọt lên khi không có cổng × 1,751 tỷ AUD = 175–525 triệu AUD. Chi phí nhỏ hơn rủi ro hơn 1.000 lần: **đáng làm, rẻ nhất trong 3 thẻ** |

*Căn cứ trong ca:* tháng 11/2014 pháp chế Bộ Dịch vụ Xã hội (DSS) đã được tư vấn rằng cách bình quân thu nhập dự kiến không dùng được nếu không sửa luật; năm 2015 DHS hỏi ý kiến pháp lý ba lần nhưng chưa lần nào hỏi thẳng tính hợp pháp của bình quân thu nhập; ý kiến của Clayton Utz (8/2018) và Văn phòng Luật sư Chính phủ (3/2019) tiếp tục cảnh báo trái luật (Royal Commission, *Report*, 7/7/2023; tường thuật của SBS, LSJ, Jurist). Điều kiện (1) và (2) lẽ ra đã chặn việc bật OCI tháng 7/2016.

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Không phát thư đòi nợ khi căn cứ duy nhất là thu nhập ATO chia bình quân |
| Đặt ở đâu | Điểm hai hệ thống trao đổi số liệu (thu nhập năm của ATO ghép với thu nhập kê khai hai tuần một lần của Centrelink), ngay trước bước dùng dữ liệu để phát thư đòi nợ |
| Ngưỡng hoặc điều kiện | Với mỗi hồ sơ: nếu có từ 1 kỳ hai tuần trở lên trong khoản nợ mà nguồn thu nhập là "ATO chia bình quân" và không có chứng từ theo kỳ (phiếu lương, sao kê ngân hàng, xác nhận của chủ lao động) thì không tạo thư nợ, không cộng phí thu hồi 10%, không chuyển sang thu nợ; hồ sơ vào hàng chờ cán bộ tuân thủ. Chỉ tiêu: 0 thư nợ phát ra chỉ dựa trên bình quân |
| Người ký (một chức danh) | Tổng giám đốc phụ trách Tuân thủ thanh toán (General Manager, Payment Integrity) của DHS |
| Tự động thế nào | Quy tắc trong engine tính nợ: `nguon_thu_nhap = 'BINH_QUAN' AND chung_tu_theo_ky IS NULL` thì trạng thái chuyển `GIU_RA_SOAT`; module tạo thư từ chối mọi hồ sơ ở trạng thái này. Báo cáo chạy hằng ngày đếm số hồ sơ bị giữ và số thư "lọt" (phải bằng 0); lớn hơn 0 thì tự mở sự cố gửi người ký |
| Bằng chứng để lại | Log quyết định từng hồ sơ (mã hồ sơ, kỳ, nguồn thu nhập, kết quả kiểm tra); bản ghi rà soát kèm chức danh cán bộ tuân thủ; báo cáo ngày |
| Đáng làm không | **Chi phí:** lập trình quy tắc 0,2–0,5 triệu AUD một lần; rà thủ công 50–150 AUD mỗi hồ sơ (giả định 1–2 giờ công). Năm 2016–17 có khoảng 783.000 lượt; giả định 20–50% hồ sơ cần người rà vì phần còn lại bổ sung được chứng từ tự động → 8–59 triệu AUD mỗi năm. **Rủi ro:** 1,751 tỷ AUD trải trên khoảng 4 năm (giả định chia đều) ≈ 440 triệu AUD mỗi năm × xác suất 50–100% (sự cố đã xảy ra) = 220–440 triệu AUD mỗi năm. **Đáng làm**, nhưng là thẻ đắt nhất vì chi phí chạy lặp lại theo từng hồ sơ |

*Căn cứ trong ca:* trước OCI, cán bộ tuân thủ xử lý khoảng 20.000 chênh lệch mỗi năm; OCI tạo khoảng 20.000 thư mỗi tuần và dự kiến 783.000 lượt trong năm 2016–17 (Commonwealth Ombudsman, 2017). Ngày 27/11/2019, trong vụ kiện thử nghiệm *Amato v Commonwealth* tại Tòa án Liên bang, Chính phủ thừa nhận ra nợ chỉ dựa trên bình quân thu nhập ATO là trái luật (Victoria Legal Aid). Đây chính là điều kiện thẻ này chặn.

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Tự dừng phát nợ khi tỉ lệ nợ bị giảm hoặc xóa sau rà soát vượt ngưỡng |
| Đặt ở đâu | Điểm kiểm soát AI "theo dõi sau triển khai" |
| Ngưỡng hoặc điều kiện | Tính theo tháng cho từng phiên bản quy tắc: tỉ lệ khoản nợ bị giảm hoặc xóa sau rà soát nội bộ hoặc tại Tòa phúc thẩm hành chính (AAT) từ 10% trở lên (trên tối thiểu 30 hồ sơ được rà), **hoặc** có từ 1 quyết định của AAT hay tòa án nhận định phương pháp tính là trái luật, thì tự dừng phát nợ mới của phiên bản đó. Chỉ chạy lại khi người ký phê duyệt bằng văn bản kèm ý kiến pháp lý mới (nối với Thẻ 1) |
| Người ký (một chức danh) | Phó Tổng thư ký phụ trách chương trình tuân thủ và thu nợ (Deputy Secretary) của DHS, người chịu trách nhiệm giải trình về các khoản nợ được phát |
| Tự động thế nào | Job chạy hằng đêm lấy kết quả từ hệ thống khiếu nại, rà soát nội bộ và danh sách quyết định AAT (mỗi hồ sơ gắn mã phiên bản quy tắc), tính tỉ lệ; vượt ngưỡng thì bật cờ "tạm dừng" trong engine, engine ngừng tạo thư và gửi cảnh báo tới người ký và Trưởng pháp chế |
| Bằng chứng để lại | Log chỉ số hằng ngày theo phiên bản; bản ghi bật cờ tạm dừng (thời điểm, giá trị chỉ số); quyết định cho chạy lại có chữ ký và số hiệu ý kiến pháp lý |
| Đáng làm không | **Chi phí:** 0,3–0,6 triệu AUD xây job và gắn mã phiên bản (một lần) + 0,1–0,2 triệu AUD vận hành mỗi năm; chạy 365 lần mỗi năm nên chi phí mỗi lần chạy không đáng kể. **Rủi ro:** giả định nếu dừng từ tháng 3/2017 thay vì 11/2019 thì tránh được 50–70% số nợ phát sai (giả định, chưa đối chiếu số nợ theo năm) → tránh 0,9–1,2 tỷ AUD. **Đáng làm**; điểm yếu là không chặn được đợt đầu (7/2016 đến 3/2017), nên phải đi cùng Thẻ 1 |

*Căn cứ trong ca:* ngày 8/3/2017 một thành viên AAT ra quyết định đầu tiên kết luận cách tính nợ bằng bình quân là trái luật, và thêm bốn quyết định tương tự trong năm đó; báo cáo Ủy ban ghi nhận 431 vụ tại AAT, tính từ 2016, mà Tòa không chấp nhận căn cứ của khoản nợ (tường thuật của Canberra Times, 7/2023). Hệ thống chỉ ngừng dùng bình quân làm căn cứ duy nhất vào tháng 11/2019 (Victoria Legal Aid). Thẻ này lẽ ra đã dừng hệ thống sớm khoảng 2 năm 8 tháng.

**Nguồn dùng cho Phần B:** Royal Commission into the Robodebt Scheme, *Report*, 7/7/2023 (https://robodebt.royalcommission.gov.au); Commonwealth Ombudsman, *Lessons learnt about digital transformation and public administration: Centrelink's Online Compliance Intervention*, 7/2017; Victoria Legal Aid, *Explainer: Deanna Amato's robo-debt case*, 27/11/2019; tường thuật của SBS, LSJ, Jurist (2/2023) và Canberra Times (7/2023) về các phiên điều trần và báo cáo của Ủy ban.

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

Nhóm đề cử **Thẻ 1 · Cổng phê duyệt pháp lý bắt buộc trước khi bật hoặc đổi quy tắc tính nợ tự động**. Thẻ này rẻ nhất trong ba thẻ: khoảng 0,15–0,45 triệu AUD cho 3 phiên bản quy tắc trong 2016–2019, so với 0,2–0,5 triệu AUD lập trình cộng 8–59 triệu AUD mỗi năm rà hồ sơ của Thẻ 2, và 0,3–0,6 triệu AUD cộng 0,1–0,2 triệu AUD mỗi năm của Thẻ 3 (Phần B, dòng "Đáng làm không"). Đây cũng là thẻ duy nhất chặn sự cố **trước khi hệ thống được bật**: theo căn cứ ghi dưới Thẻ 1 (tháng 11/2014 pháp chế đã được tư vấn rằng cách bình quân thu nhập không dùng được nếu không sửa luật), điều kiện (1) và (2) của thẻ lẽ ra đã giữ OCI lại từ tháng 7/2016. Thẻ 2 cũng chặn được thư nợ, nhưng phải chặn từng hồ sơ với chi phí lặp lại mỗi năm; Thẻ 3 phải chờ có đủ hồ sơ được rà soát hoặc có quyết định AAT mới kích hoạt, nên không chặn được đợt đầu (7/2016 đến 3/2017). Chi phí của Thẻ 1 nhỏ hơn rủi ro ước tính (175–525 triệu AUD, giả định 10–30% khả năng quy tắc trái luật lọt lên × 1,751 tỷ AUD) hàng trăm lần trở lên. Thẻ 3 và Thẻ 2 vẫn nên làm sau, làm lưới an toàn khi cổng phê duyệt bị bỏ qua hoặc ý kiến pháp lý sai. Thẻ 3 xếp ưu tiên vừa vì chi phí thấp và bắt được cả lỗi mà ý kiến pháp lý bỏ sót. Thẻ 2 xếp ưu tiên thấp vì khi Thẻ 1 hoạt động, quy tắc chỉ dựa trên thu nhập bình quân sẽ không được bật, nên Thẻ 2 chủ yếu là lớp dự phòng, trong khi chi phí lặp lại mỗi năm của nó cao nhất trong ba thẻ.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Triển khai Thẻ 1: nối pipeline triển khai với sổ phê duyệt pháp lý, chặn mọi phiên bản quy tắc tính nợ chưa có ý kiến "hợp pháp" khớp mã băm | Trưởng pháp chế (Chief Counsel) của DHS | Trước khi bật hoặc đổi phiên bản quy tắc tính nợ kế tiếp | Cao |
| Triển khai Thẻ 3: job hằng đêm tính tỉ lệ nợ bị giảm hoặc xóa theo phiên bản quy tắc, tự dừng khi vượt 10% hoặc có quyết định AAT/tòa án | Phó Tổng thư ký phụ trách chương trình tuân thủ và thu nợ (Deputy Secretary) của DHS | Trong 90 ngày | Vừa |
| Triển khai Thẻ 2: quy tắc trong engine giữ lại mọi hồ sơ chỉ có thu nhập ATO chia bình quân, không phát thư nợ khi thiếu chứng từ theo kỳ | Tổng giám đốc phụ trách Tuân thủ thanh toán (General Manager, Payment Integrity) của DHS | Trong 180 ngày | Thấp |
