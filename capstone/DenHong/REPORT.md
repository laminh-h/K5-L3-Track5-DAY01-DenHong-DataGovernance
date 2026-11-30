# Báo cáo nhóm · Mổ xẻ một sự cố

- **Nhóm:** Đen Hồng
- **Thành viên:** Hoàng Lam Minh (Trưởng nhóm), Nguyễn Thị Thanh Thúy (Steward dữ liệu), Nguyễn Thị Hồng San (Phụ trách quyền riêng tư), Đinh Thị Hường (Phụ trách rủi ro AI, Người trình bày)
- **Ca được giao:** Robodebt (Chính phủ Úc, 2015–2019)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** Robodebt xảy ra vì chưa từng có một quyết định chính thức, bằng văn bản, do một chức danh ký, về việc có được dùng thu nhập năm của ATO chia bình quân làm căn cứ duy nhất để ra nợ hay không, cả trước khi bật hệ thống (7/2016) lẫn khi có cảnh báo pháp lý và phán quyết AAT sau đó (Phần A, câu 4).
- **Con số đáng chú ý nhất:** cách tính đã bị cảnh báo là không phù hợp với luật từ cuối 2014, khoảng 18–20 tháng trước khi hệ thống chạy; có phán quyết đầu tiên kết luận trái luật sau khoảng 8 tháng chạy (8/3/2017), nhưng phải sau khoảng 40 tháng (11/2019) mới đổi hướng; hậu quả là 1,751 tỷ AUD nợ bị xóa hoặc giảm, gồm 746 triệu AUD hoàn cho khoảng 381.000 người ([`robodebt.md`](../../docs/ho-so-ca/robodebt.md), dòng 5; Dòng thời gian).
- **Đề nghị:** Tổng thư ký DHS, với vai trò Owner của quyết định (Phần A, câu 5), giao Trưởng pháp chế (Chief Counsel) của DHS ký và vận hành cổng phê duyệt pháp lý (Thẻ 1) trước khi bật hoặc đổi phiên bản quy tắc tính nợ kế tiếp; Phó Tổng thư ký phụ trách chương trình tuân thủ và thu nợ triển khai cơ chế tự dừng (Thẻ 3) trong 90 ngày làm lưới an toàn.

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| 6/2014 | Ý tưởng cốt lõi của Robodebt (so khớp thu nhập năm của ATO với thu nhập kê khai để tự ra nợ) được trình lần đầu trong một công văn nội bộ của DHS | Lãnh đạo DHS (đơn vị vận hành) | Law Society Journal (LSJ), "Crude, cruel and unlawful" |
| 11/2014 | **Có người thấy lỗi từ trước khi hệ thống chạy:** pháp chế nội bộ Bộ DSS được tư vấn rằng cách bình quân thu nhập "không phù hợp với luật" (bản ý kiến pháp lý đề ngày 18/12/2014 theo Báo cáo); LSJ cho biết không có bằng chứng ý kiến này được chuyển cho DHS lúc đó | Luật sư pháp chế Bộ DSS | LSJ; Royal Commission, *Report*, 7/7/2023, mục "2014 – Conceptual development" |
| 2015 | DHS xin ý kiến pháp lý ba lần nhưng chưa lần nào hỏi thẳng tính hợp pháp của bình quân thu nhập | Pháp chế DHS | Phần B, ghi chú dưới Thẻ 1 (Royal Commission, *Report*) |
| 1/7/2016 | **Lỗi bắt đầu chạy thật:** OCI phát hành giới hạn (khoảng 1.000 hồ sơ), từ 9/2016 chạy tự động hoàn toàn; lấy thu nhập năm chia đều cho từng kỳ làm căn cứ ra nợ | DHS (đơn vị vận hành hệ thống) | `docs/ho-so-ca/robodebt.md`:3; nghiên cứu "Robodebt: A Socio-Technical Case Study" (ResearchGate) |
| 2016–2017 | Nhiều quyết định của Tòa phúc thẩm hành chính (AAT) bắt đầu nghi ngờ căn cứ pháp lý của việc dùng bình quân thu nhập | Thành viên AAT | LSJ |
| 1/2017 | Thanh tra Liên bang (Commonwealth Ombudsman) mở điều tra hệ thống | Thanh tra Liên bang | LSJ |
| Đầu 2017 | Một luật sư cấp cao của DHS gửi email nội bộ nêu các vấn đề pháp lý của hệ thống, kể cả cho Trưởng pháp chế DHS; **không có hành động tiếp theo** | Luật sư cấp cao DHS; Trưởng pháp chế DHS | Policy and Society, "Avoiding the brakes" (Oxford Academic, 2025) |
| 8/3/2017 | **Được phát hiện chính thức:** một thành viên AAT ra quyết định đầu tiên kết luận cách tính nợ bằng bình quân là trái luật | Thành viên AAT | LSJ; Phần B, ghi chú dưới Thẻ 3 |
| 4/2017 | Thanh tra Liên bang công bố báo cáo, nêu thư báo nợ không giải thích được nợ được tính thế nào | Thanh tra Liên bang | Ethotechnics, "Robodebt: casebook entry" (tóm tắt báo cáo Ombudsman 10/4/2017) |
| 8/2018 | Ý kiến của hãng luật Clayton Utz tiếp tục cảnh báo trái luật | Luật sư ngoài được thuê | Phần B, ghi chú dưới Thẻ 1 |
| 3/2019 | Ý kiến của Văn phòng Luật sư Chính phủ (AGS) cho DHS tiếp tục cảnh báo trái luật | Văn phòng Luật sư Chính phủ | Phần B, ghi chú dưới Thẻ 1; Royal Commission, *Report*, biểu đồ timeline |
| 19/11/2019 | **Bắt đầu được xử lý:** Bộ trưởng phụ trách Dịch vụ Chính phủ tuyên bố từ nay không ra nợ chỉ dựa trên dữ liệu thu nhập của ATO | Bộ trưởng phụ trách Dịch vụ Chính phủ | Royal Commission, *Report*, Tập 1 (tóm tắt chương 1) |
| 27/11/2019 | Vụ *Amato v Commonwealth*: Chính phủ đồng ý để Tòa án Liên bang tuyên một khoản nợ ra bằng bình quân là không được ra hợp lệ | Chính phủ Úc (bị đơn); Tòa án Liên bang | Phần B, ghi chú dưới Thẻ 2 (Victoria Legal Aid, 27/11/2019); Royal Commission, *Report* |
| 7/7/2023 | Ủy ban Hoàng gia công bố báo cáo: gọi cơ chế là "crude and cruel", không công bằng cũng không hợp pháp; 57 khuyến nghị; nợ bị xóa hoặc giảm 1,751 tỷ AUD | Ủy ban Hoàng gia | `docs/ho-so-ca/robodebt.md`:5, :7 |

**Thời gian phát hiện và xử lý (tính từ khi lỗi chạy thật 1/7/2016):** có người thấy lỗi chính thức sau khoảng 8 tháng (8/3/2017); chính sách đổi hướng sau khoảng 40 tháng (19/11/2019). Nếu tính từ lúc pháp chế viết ý kiến (cuối 2014), lỗi đã được thấy trước khi chạy khoảng 18–20 tháng. Vì vậy khoảng cách lớn nhất không nằm ở "phát hiện" mà ở bước từ "có người thấy" sang "có quyết định chính thức".

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Từ 7/2016 đến 11/2019, hệ thống tự động của DHS (OCI, gọi là Robodebt) ra nợ trợ cấp bằng cách chia bình quân thu nhập năm của ATO cho từng kỳ hai tuần, trong khi luật tính theo thu nhập thực của từng kỳ, dù pháp chế đã cảnh báo từ cuối 2014, và hậu quả là 1,751 tỷ AUD nợ bị xóa hoặc giảm (đã gồm 746 triệu AUD hoàn cho khoảng 381.000 người). | `docs/ho-so-ca/robodebt.md`:3, :5; Dòng thời gian (11/2014, 1/7/2016, 19/11/2019) |
| 2 | Lỗi gì tồn tại? | **Lỗi 1 (quy tắc nghiệp vụ cài trong hệ thống):** lấy thu nhập năm do ATO báo, chia đều cho từng kỳ rồi coi là thu nhập của kỳ đó để đối chiếu với thu nhập kê khai và tự ra nợ; số bình quân không chứng minh được thu nhập thực của một kỳ nên không đủ làm căn cứ ra nợ theo luật. Hệ thống chạy đúng như thiết kế, cái sai là quy tắc được cài. **Lỗi 2 (thiếu điểm dừng):** nợ được phát hàng loạt, khoảng 20.000 thư mỗi tuần so với khoảng 20.000 chênh lệch xử lý mỗi năm trước OCI, mà không có ngưỡng nào tự dừng khi có cảnh báo pháp lý hoặc phán quyết. | `docs/ho-so-ca/robodebt.md`:3, :7 ("không công bằng cũng không hợp pháp"); Phần B, ghi chú dưới Thẻ 2 (Commonwealth Ombudsman, 2017); LSJ |
| 3 | Ai đã thấy, khi nào? | Nhiều bên đã thấy, nhưng không bên nào ở vị trí buộc hệ thống dừng. (1) 11/2014: luật sư pháp chế Bộ DSS được tư vấn bình quân thu nhập không phù hợp với luật, trước khi hệ thống chạy khoảng 18–20 tháng. (2) 2015: pháp chế DHS xin ý kiến ba lần nhưng không hỏi thẳng tính hợp pháp. (3) 2016–2017: thành viên AAT nghi ngờ căn cứ pháp lý; ngày 8/3/2017 có quyết định đầu tiên kết luận trái luật. (4) Đầu 2017: luật sư cấp cao DHS nêu vấn đề pháp lý qua email, gửi cả Trưởng pháp chế DHS, không có hành động tiếp theo; 1/2017 Thanh tra Liên bang mở điều tra. (5) 8/2018 và 3/2019: Clayton Utz và AGS tiếp tục cảnh báo. (6) 27/11/2019: Chính phủ thừa nhận tại Tòa án Liên bang trong vụ *Amato*. | Dòng thời gian (các dòng 11/2014, 2015, 8/3/2017, đầu 2017, 8/2018, 3/2019, 27/11/2019); LSJ; Policy and Society, "Avoiding the brakes"; Phần B, ghi chú dưới Thẻ 1 và 3 |
| 4 | Quyết định nào đã không được ra? | **Quyết định chính thức, bằng văn bản, do đúng một chức danh ký, về việc có được dùng thu nhập năm của ATO chia bình quân làm căn cứ duy nhất để ra nợ hay không**, và nếu chưa chắc hợp pháp thì phải sửa luật hoặc dừng trước khi bật. Quyết định này phải ra ở hai thời điểm: (a) trước khi bật OCI tháng 7/2016, khi đã có ý kiến pháp lý cuối 2014; (b) ngay khi có cảnh báo mới (quyết định AAT 8/3/2017, ý kiến Clayton Utz 8/2018, ý kiến AGS 3/2019), để chọn giữ, sửa hay dừng. Thực tế chưa ai bị buộc ra quyết định này: các ý kiến pháp lý có mặt nhưng không dẫn tới một quyết định có chữ ký, nên hệ thống tiếp tục chạy đến 11/2019. (Chức danh lẽ ra giữ quyết định thuộc câu 5.) | `docs/ho-so-ca/robodebt.md`:3, :7; Dòng thời gian (11/2014, 1/7/2016, đầu 2017, 8/3/2017, 3/2019, 19/11/2019); Phần B, Thẻ 1 (điều kiện 1 và 2) |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | **Owner – Tổng thư ký Bộ Dịch vụ Nhân sinh (Secretary of DHS)**, vì đây là chức danh điều hành cơ quan triển khai Robodebt, cần chịu trách nhiệm quyết định tiếp tục, điều chỉnh hoặc dừng phương pháp tính nợ; Trưởng pháp chế chịu trách nhiệm tư vấn về tính hợp pháp. Việc xác định Tổng thư ký DHS là Owner là đề xuất quản trị của nhóm dựa trên bằng chứng này. | Ngày 06/01/2017, Quyền Tổng thư ký DHS yêu cầu đánh giá tính hợp pháp của phương pháp bình quân thu nhập. Báo cáo điều tra ghi nhận quá trình này không được tiếp tục và không có bản ghi về quyết định đó. Royal Commission into the Robodebt Scheme, *Report*, 07/07/2023, Chương 23, trang 645 (ngày và số trang cần đối chiếu lại với báo cáo gốc). |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | **Kiểu 2 – Chính sách không ai thực thi.** Quy định pháp luật đã tồn tại nhưng không có cơ chế bắt buộc kiểm tra tính tuân thủ trước khi triển khai phương pháp tính nợ. **Dấu hiệu đo được:** số ý kiến pháp lý cảnh báo tính hợp pháp của phương pháp tính nợ chưa được giải quyết bằng văn bản tại DSS và DHS. Ngưỡng cho phép triển khai là 0. | Ý kiến pháp lý ngày 18/12/2014 tại DSS đã cảnh báo về tính hợp pháp của phương pháp bình quân thu nhập, nhưng chưa có bằng chứng cho thấy ý kiến đầy đủ được chuyển đến DHS tại thời điểm đó. |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **Trực tiếp:** tổng giá trị nợ bị xóa hoặc giảm, trong đó có 746 triệu AUD hoàn cho khoảng 381.000 người: 1,751 tỷ AUD.<br>**Làm lại:** rà soát, đối soát và xử lý lại hồ sơ: 19,05–57,15 triệu AUD. Giả định mỗi người được hoàn tiền có một hồ sơ cần xử lý, chi phí 50–150 AUD/hồ sơ, tham khảo đơn giá rà soát phòng ngừa tại Thẻ 2.<br>**Cơ hội bị lỡ:** nguồn lực phải dành cho khắc phục sự cố thay vì cải thiện dịch vụ công. Chưa đưa vào bảng vì thiếu số liệu định lượng.<br>**Lưu ý:** khoản hoàn 746 triệu AUD đã nằm trong tổng 1,751 tỷ AUD, không được cộng thêm; 381.000 là số người được hoàn tiền, không phải tổng số hồ sơ cần xử lý lại; chi phí làm lại chỉ là ước tính theo giả định của nhóm, không phải chi phí thực tế được Ủy ban Hoàng gia xác nhận. | `docs/ho-so-ca/robodebt.md`:5 (trực tiếp); giả định của nhóm, tham khảo Phần B, Thẻ 2 (làm lại) |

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

**Nguồn dùng cho Dòng thời gian và Phần A (câu 1–4):** Tệp trong repo: [`robodebt.md`](../../docs/ho-so-ca/robodebt.md), dòng 3, 5, 7 (cách tính, hậu quả, báo cáo 7/7/2023). Ngoài repo (để đối chiếu các mốc 2014–2019, kiểm tra lại số trang trong Báo cáo trước khi nộp): Royal Commission into the Robodebt Scheme, *Report*, 7/7/2023 (https://robodebt.royalcommission.gov.au); Law Society Journal, "Crude, cruel and unlawful: Robodebt Royal Commission findings" (https://lsj.com.au/articles/crude-cruel-and-unlawful-robodebt-royal-commission-findings/); Policy and Society 44(2), "Avoiding the brakes: Malign policy and legal advice in the Robodebt scandal" (https://academic.oup.com/policyandsociety/article/44/2/229/8246832); "Robodebt: A Socio-Technical Case Study of Public Sector Information Systems Failure" (ResearchGate); Ethotechnics, "Robodebt: casebook entry" (https://ethotechnics.org/casebook/robodebt). Không dùng dữ liệu CaseCo (email, ticket, log ETL) làm bằng chứng cho ca này.

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

Nhóm đề cử **Thẻ 1 · Cổng phê duyệt pháp lý bắt buộc trước khi bật hoặc đổi quy tắc tính nợ tự động**. Thẻ này rẻ nhất trong ba thẻ: khoảng 0,15–0,45 triệu AUD cho 3 phiên bản quy tắc trong 2016–2019, so với 0,2–0,5 triệu AUD lập trình cộng 8–59 triệu AUD mỗi năm rà hồ sơ của Thẻ 2, và 0,3–0,6 triệu AUD cộng 0,1–0,2 triệu AUD mỗi năm của Thẻ 3 (Phần B, dòng "Đáng làm không"). Đây cũng là thẻ duy nhất chặn sự cố **trước khi hệ thống được bật**: theo căn cứ ghi dưới Thẻ 1 (tháng 11/2014 pháp chế đã được tư vấn rằng cách bình quân thu nhập không dùng được nếu không sửa luật), điều kiện (1) và (2) của thẻ lẽ ra đã giữ OCI lại từ tháng 7/2016. Thẻ 2 cũng chặn được thư nợ, nhưng phải chặn từng hồ sơ với chi phí lặp lại mỗi năm; Thẻ 3 phải chờ có đủ hồ sơ được rà soát hoặc có quyết định AAT mới kích hoạt, nên không chặn được đợt đầu (7/2016 đến 3/2017). Chi phí của Thẻ 1 nhỏ hơn rủi ro ước tính (175–525 triệu AUD, giả định 10–30% khả năng quy tắc trái luật lọt lên × 1,751 tỷ AUD) hàng trăm lần trở lên. Thẻ 3 và Thẻ 2 vẫn nên làm sau, làm lưới an toàn khi cổng phê duyệt bị bỏ qua hoặc ý kiến pháp lý sai. Thẻ 3 xếp ưu tiên vừa vì chi phí thấp và bắt được cả lỗi mà ý kiến pháp lý bỏ sót. Thẻ 2 xếp ưu tiên thấp vì khi Thẻ 1 hoạt động, quy tắc chỉ dựa trên thu nhập bình quân sẽ không được bật, nên Thẻ 2 chủ yếu là lớp dự phòng, trong khi chi phí lặp lại mỗi năm của nó cao nhất trong ba thẻ.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Triển khai Thẻ 1: nối pipeline triển khai với sổ phê duyệt pháp lý, chặn mọi phiên bản quy tắc tính nợ chưa có ý kiến "hợp pháp" khớp mã băm | Trưởng pháp chế (Chief Counsel) của DHS | Trước khi bật hoặc đổi phiên bản quy tắc tính nợ kế tiếp | Cao |
| Triển khai Thẻ 3: job hằng đêm tính tỉ lệ nợ bị giảm hoặc xóa theo phiên bản quy tắc, tự dừng khi vượt 10% hoặc có quyết định AAT/tòa án | Phó Tổng thư ký phụ trách chương trình tuân thủ và thu nợ (Deputy Secretary) của DHS | Trong 90 ngày | Vừa |
| Triển khai Thẻ 2: quy tắc trong engine giữ lại mọi hồ sơ chỉ có thu nhập ATO chia bình quân, không phát thư nợ khi thiếu chứng từ theo kỳ | Tổng giám đốc phụ trách Tuân thủ thanh toán (General Manager, Payment Integrity) của DHS | Trong 180 ngày | Thấp |
