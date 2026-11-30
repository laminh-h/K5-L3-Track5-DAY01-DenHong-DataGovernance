# TEAM · Track 5 · Day 01

- **Tên nhóm:** Đen Hồng
- **Lớp:** K5 · L3 · Track 5
- **Ca được giao:** Robodebt (Chính phủ Úc, 2015–2019)

## Thành viên và phân công

Điền một dòng cho mỗi thành viên. Dùng vai trò đã thống nhất trong [handout 06](docs/handouts/06-capstone-lam-quen-caseco.md) và ghi rõ phần việc mỗi người phụ trách.

| STT | Họ và tên | MSSV | Vai trò | Phần việc phụ trách |
|---:|---|---|---|---|
| 1 | Hoàng Lam Minh | 2A202603566 | Trưởng nhóm | `TEAM.md`, `cam-ket-nhom.md`; REPORT: Tóm tắt cho lãnh đạo, Đề xuất của nhóm; chốt khi bất đồng; rà bài theo Rubric, chạy `check_submission`, nộp bài |
| 2 | Nguyễn Thị Thanh Thúy |2A202603523 | Steward dữ liệu | REPORT Phần A câu 1–4 (tóm tắt, lỗi gì, ai thấy khi nào, quyết định bị thiếu) và Dòng thời gian; rà bằng chứng cho mọi kết luận. Câu 4 chốt sớm để TV3, TV4 làm tiếp |
| 3 | Nguyễn Thị Hồng San | 2A202603513 | Phụ trách quyền riêng tư | REPORT Phần A câu 5–7 (vai trò, kiểu hỏng, chi phí); `ban-do-vai-tro.md`, đối chiếu Luật 60/2024 và 91/2025; rà checklist tự kiểm handout 06 |
| 4 | Đinh Thị Hường | 2A202603569 | Phụ trách rủi ro AI + Người trình bày | REPORT Phần B (3 thẻ kiểm soát, mỗi thẻ đủ ngưỡng, người ký, tự động, bằng chứng, đáng làm không); trình bày 2 phút trên A1; lab mở rộng nếu còn thời gian |

## INDIVIDUAL

Mỗi thành viên sao chép mẫu dưới đây và điền phần của mình. Nêu một việc cụ thể bạn đã làm và một điều bạn học được từ ca của nhóm.

### HoVaTen-MSSV

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

### HoangLamMinh-2A202603566

- **Phần tôi đã đóng góp:** Làm trưởng nhóm (vai A của nhóm): tạo và đặt tên repo nhóm theo quy ước `K5-L3-Track5-DAY01-DenHong-DataGovernance`, mời thành viên, dựng thư mục `capstone/DenHong/`. Chia 5 vai cho 4 người (một bạn kiêm Người trình bày), ghi phân công vào `TEAM.md`. Chọn ca Robodebt cho nhóm. Viết và chốt `cam-ket-nhom.md`: đặt hạn 23h59 ngày 30/11/2026, lịch họp thứ Bảy 20h00 qua Google Meet, quy trình bất đồng (bàn 15 phút, biểu quyết, trưởng nhóm chốt), và sửa mục cam kết chung để chỉ một người chịu trách nhiệm giải trình thay vì "cả nhóm cùng chịu trách nhiệm". Gom bài thành viên, rà theo Rubric và nộp.
- **Điều tôi học được:** Governance là đặt ra quyết định (ai được quyết, theo quy tắc nào), còn management là thi hành quyết định đã đặt ra; một sự cố dữ liệu thường không đứt ở bước "lỗi tồn tại" mà ở bước chuyển từ "có người thấy" sang "có quyết định chính thức". Trách nhiệm chỉ có thật khi gắn với đúng một chức danh: theo RACI, nhiều người có thể là R nhưng chỉ một người là A, và ghi "cả nhóm" hay "phòng IT" nghĩa là chưa ai giữ quyết định. Một kiểm soát chỉ kiểm tra được khi có đủ ngưỡng cụ thể, một người ký, cách chạy tự động trong hệ thống và bằng chứng để lại, và nó đáng làm khi chi phí × số lần chạy nhỏ hơn xác suất × thiệt hại.

### DinhThiHuong-2A202603569

- **Phần tôi đã đóng góp:** Viết Phần B của REPORT: ba thẻ kiểm soát cho ca Robodebt, đặt ở ba điểm kiểm soát AI. Thẻ 1 là cổng phê duyệt pháp lý trước khi bật quy tắc tính nợ, Thẻ 2 chặn thư đòi nợ khi căn cứ duy nhất là thu nhập ATO chia bình quân, Thẻ 3 tự dừng phát nợ khi tỉ lệ nợ bị giảm hoặc xóa sau rà soát từ 10% trở lên. Mỗi thẻ có ngưỡng kiểm tra được, một chức danh ký, cách tự động trong hệ thống, bằng chứng để lại, và phép so "chi phí × số lần chạy" với "xác suất × thiệt hại" kèm giả định. Tôi đề xuất Thẻ 1 là kiểm soát rẻ nhất mà vẫn chặn được sự cố.
- **Điều tôi học được:** Ở Robodebt, sai sót không nằm ở chỗ không ai biết: pháp chế đã cảnh báo từ năm 2014 và Tòa phúc thẩm hành chính đã nói cách tính trái luật từ tháng 3/2017, vậy mà hệ thống vẫn chạy đến tháng 11/2019. Cái thiếu là một quyết định chính thức có người ký và một điểm dừng tự động. Từ đó tôi hiểu một kiểm soát chỉ có giá trị khi nó có ngưỡng rõ, đúng một người chịu trách nhiệm, và chạy trong hệ thống thay vì trông vào việc mọi người "chú ý hơn".

### NguyenThiThanhThuy-2A202603523
- **Phần tôi đã đóng góp:** Làm Steward dữ liệu cho ca Robodebt: viết REPORT Phần A câu 1–4 (tóm tắt, lỗi gì tồn tại, ai thấy khi nào, quyết định bị thiếu) và Dòng thời gian từ 6/2014 đến 7/2023, mỗi dòng ghi nguồn. Chốt sớm câu 4 để bạn làm câu 5–7 và Phần B nối tiếp. Rà bằng chứng: tách mốc có trong robodebt.md khỏi mốc lấy thêm từ báo cáo Ủy ban Hoàng gia và các bài tường thuật, và không dùng dữ liệu CaseCo cho ca Robodebt. Bản nháp đầu của tôi từng dùng nhầm timeline CaseCo và để sai thư mục docs/lab/; tôi đã làm lại trong capstone/DenHong/REPORT.md.
- **Điều tôi học được:** Ở Robodebt, "có người thấy" không bằng "có quyết định chính thức": pháp chế đã cảnh báo từ cuối 2014, AAT kết luận trái luật từ 8/3/2017, nhưng hệ thống chỉ đổi hướng vào 11/2019 vì không ai bị buộc phải ký một quyết định giữ, sửa hay dừng. Khi dựng timeline phải phân biệt ngày lỗi bắt đầu, ngày có người thấy và ngày có quyết định, nếu không sẽ tính sai thời gian phát hiện. Tôi cũng học được rằng bằng chứng của ca này phải lấy từ đúng hồ sơ ca, không thể mượn từ ca khác.

### NguyenThiHongSan-2A202603513

- **Phần tôi đã đóng góp:** Với vai trò Phụ trách quyền riêng tư, tôi hoàn thành `ban-do-vai-tro.md` cho hai bảng dữ liệu của CaseCo, đối chiếu Luật 60/2024 và Luật 91/2025, kiểm tra danh sách cột của `fct_revenue_daily` và xác định rủi ro tái nhận dạng từ dữ liệu nguồn chứa `rider_id`. Tôi thực hiện Phần A câu 5–7 trong `REPORT.md`, đề xuất Tổng thư ký DHS là Owner, xác định Robodebt thuộc kiểu 2 – Chính sách không ai thực thi, đồng thời phân loại thiệt hại và ước tính chi phí làm lại từ 19,05–57,15 triệu AUD.
- **Điều tôi học được:** Qua ca Robodebt, tôi nhận ra rằng phát hiện sai phạm không đồng nghĩa với việc sai phạm sẽ được xử lý. Dù đã có cảnh báo pháp lý từ năm 2014, hệ thống vẫn hoạt động đến năm 2019. Vì vậy, Governance cần xác định rõ một chức danh chịu trách nhiệm ra quyết định, đồng thời thiết lập các kiểm soát có ngưỡng cụ thể để buộc quyết định đó được thực thi.
