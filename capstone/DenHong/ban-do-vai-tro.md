# Bản đồ vai trò · Đen Hồng

Theo [handout 06](../../docs/handouts/06-capstone-lam-quen-caseco.md), Bước 3. Dùng hai bảng trong [Hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md).

| | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Trưởng khối Tài chính – phê duyệt định nghĩa, phương pháp tính và chất lượng doanh thu. | Trưởng khối Vận hành – quyết định tiêu chuẩn chất lượng và phạm vi sử dụng dữ liệu nội bộ. |
| Steward | Nhóm Phân tích kinh doanh | Nhóm quản trị dữ liệu nghiệp vụ thuộc khối Vận hành (đề xuất thành lập mới). |
| Custodian | Data Engineering | Data Engineering |
| Consumer | Ban điều hành, Marketing | Khối Vận hành, nhóm Phân tích kinh doanh |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản; xem [trích luật](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md)) | Chủ sở hữu: CaseCo. Chủ quản: Data Engineering vận hành hệ thống, phối hợp với nhóm Phân tích kinh doanh xây dựng logic tổng hợp. | Chủ sở hữu: CaseCo. Chủ quản: Data Engineering quản lý kho dữ liệu, phối hợp với đội ứng dụng đặt xe thực hiện ghi nhận dữ liệu. |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân (xem [trích luật](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md)) | Không áp dụng Luật 91/2025 đối với bảng doanh thu tổng hợp theo ngày và kênh, xét ở cấp độ bảng hiện tại. Qua kiểm tra danh sách cột của fct_revenue_daily, không có cột nào chứa thông tin nhận dạng cá nhân; tuy nhiên, cần xác minh khả năng truy ngược cá nhân từ bảng dữ liệu nguồn có chứa rider_id. | CaseCo: bên kiểm soát và xử lý dữ liệu cá nhân. Hành khách: chủ thể dữ liệu cá nhân. |
| Dữ liệu này của ai? | CaseCo, do Trưởng khối Tài chính chịu trách nhiệm quản trị. | CaseCo quản lý, đồng thời có trách nhiệm bảo đảm quyền dữ liệu cá nhân của hành khách. |
| Ai được dùng, vào mục đích gì? | Ban điều hành ra quyết định; Marketing phân bổ ngân sách. | Vận hành quản lý chuyến đi; nhóm Phân tích đánh giá hoạt động kinh doanh. Đối tác bảo hiểm chưa được cấp quyền. |
| Thế nào là đúng? | Đầy đủ ngày và kênh bán hàng, không trùng bản ghi, tổng doanh thu khớp dữ liệu nguồn. | 100% trường bắt buộc có dữ liệu; số điện thoại đúng định dạng; điểm đón/trả hợp lệ; giá cước không âm và đúng quy tắc tính giá. |
| Hỏng thì ai sửa, ai ký? | Nhóm Phân tích sửa logic tổng hợp; Data Engineering sửa lỗi kỹ thuật; Trưởng khối Tài chính ký xác nhận. | Steward kiểm tra quy tắc nghiệp vụ; đội ứng dụng sửa lỗi ghi nhận; Data Engineering sửa lỗi lưu trữ; Trưởng khối Vận hành ký xác nhận. |
| Câu nào nhóm chưa trả lời được? | Ngưỡng sai lệch doanh thu bao nhiêu thì phải cảnh báo và tạm dừng sử dụng dashboard? Có thể truy ngược từ bảng doanh thu tổng hợp đến thông tin cá nhân thông qua dữ liệu nguồn chứa rider_id không? | Đối tác bảo hiểm cần những trường dữ liệu nào? Hành khách đã đồng ý cho mục đích chia sẻ này chưa? |

## Giải trình các quyết định

- **Steward bảng chuyến đi:** Đề xuất thành lập nhóm quản trị dữ liệu nghiệp vụ thuộc khối Vận hành vì hồ sơ hiện chỉ đề cập đến nhóm Định giá, chưa có đơn vị chuyên trách quản trị dữ liệu chuyến đi.
- **Quyền chia sẻ dữ liệu ra bên ngoài:** Đề xuất Tổng Giám đốc phê duyệt và ký thay mặt CaseCo. Trưởng khối Vận hành chịu trách nhiệm quản trị dữ liệu chuyến đi trong nội bộ và đề xuất phạm vi chia sẻ. Việc cung cấp dữ liệu cho đối tác bảo hiểm phải đáp ứng Điều 9 và Điều 15 Luật 91/2025.
- **Chủ quản dữ liệu:** Data Engineering đảm nhiệm phần quản lý kỹ thuật; các nhóm nghiệp vụ và đội ứng dụng phối hợp xây dựng, ghi nhận dữ liệu theo chức năng của từng bảng. Phạm vi chủ quản rộng hơn vai trò Custodian.
- **Phạm vi đánh giá Luật 91/2025:** Nhóm đánh giá bảng doanh thu tổng hợp theo ngày và kênh, phân biệt với bảng dữ liệu nguồn ở cấp giao dịch có chứa rider_id.

## Tự kiểm trước khi nộp

- [x] Owner của cả hai bảng đều là chức danh.
- [x] Data Engineering không là Owner.
- [x] Bảng chuyến đi có vai trò theo Luật 91/2025.
- [x] Hành khách không bị ghi là vai trò quản trị.
- [x] Cả hai bảng đều có câu hỏi Governance chưa được giải quyết.
