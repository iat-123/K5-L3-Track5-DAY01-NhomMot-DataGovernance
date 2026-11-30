# Bản đồ vai trò · NhomMot

> Theo [handout 06](../../docs/handouts/06-capstone-lam-quen-caseco.md), Bước 3. Dùng bảng doanh thu theo kênh và bảng dữ liệu chuyến đi trong [Hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md).

| | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Giám đốc khối Tài chính. Nhóm Phân tích kinh doanh viết cách tổng hợp doanh thu và thuộc khối Tài chính, nên người chịu trách nhiệm cuối cùng là giám đốc khối | Trưởng khối Vận hành. Đây là người có quyền quyết định dữ liệu chuyến đi được dùng vào việc gì, kể cả duyệt hay từ chối yêu cầu của đối tác bảo hiểm; Data Engineering chỉ lưu trữ, hành khách là chủ thể dữ liệu chứ không phải owner |
| Steward | Trưởng nhóm Phân tích kinh doanh | Người phụ trách chất lượng dữ liệu chuyến đi trong khối Vận hành |
| Custodian | Trưởng nhóm Data Engineering (chạy khâu xử lý) | Trưởng nhóm Data Engineering (lưu trong kho); đội ứng dụng đặt xe ghi dữ liệu khi chuyến kết thúc |
| Consumer | Ban điều hành, Marketing (qua dashboard) | Khối Vận hành, nhóm Phân tích kinh doanh; đối tác bảo hiểm chỉ khi được duyệt (xem dưới) |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản; xem [trích luật](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md)) | CaseCo là chủ sở hữu dữ liệu (Đ.3 k.14), Giám đốc khối Tài chính quyết thay mặt; Data Engineering tương ứng chủ quản dữ liệu (Đ.3 k.13) | CaseCo là chủ sở hữu dữ liệu, Trưởng khối Vận hành quyết thay mặt; Data Engineering là chủ quản; hành khách là chủ thể dữ liệu (Đ.3 k.12), không phải vai trò quản trị |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân (xem [trích luật](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md)) | Không áp dụng: đây là số tổng hợp theo kênh, không xác định được người cụ thể | CaseCo là bên kiểm soát và xử lý dữ liệu cá nhân (Đ.2 k.9); hành khách là chủ thể dữ liệu cá nhân (Đ.2 k.5) |
| Dữ liệu này của ai? | Của CaseCo; Giám đốc khối Tài chính quyết | Của CaseCo; Trưởng khối Vận hành quyết. Dữ liệu phản ánh hành khách |
| Ai được dùng, vào mục đích gì? | Ban điều hành, để quyết ngân sách; Marketing, để phân bổ chi tiêu | Khối Vận hành và nhóm Phân tích, cho vận hành và phân tích nội bộ. Đối tác bảo hiểm chỉ được nhận khi hành khách đồng ý (Luật 91, Đ.15 k.2b) và owner duyệt |
| Thế nào là đúng? | Số trên dashboard khớp với cách tổng hợp đã được owner duyệt | Mỗi chuyến được ghi đủ trường khi kết thúc, và chỉ dùng đúng mục đích đã báo cho hành khách |
| Hỏng thì ai sửa, ai ký? | Nhóm Phân tích sửa cách tổng hợp, Data Engineering sửa khâu xử lý; Giám đốc khối Tài chính ký | Đội ứng dụng sửa nếu ghi sai, Data Engineering sửa khâu lưu; Trưởng khối Vận hành ký |
| Câu nào nhóm chưa trả lời được? | Ai quyết định khi muốn đổi cách tính doanh thu lúc gộp nhiều nguồn? | Khi hành khách rút lại sự đồng ý hoặc yêu cầu xoá dữ liệu, ai chịu trách nhiệm xoá cả bản đã gửi cho đối tác bảo hiểm? Hồ sơ không nói owner của bảng chuyến đi có quyền yêu cầu đối tác xoá hay không |

## Tự kiểm trước khi nộp

- [x] Không ô owner nào ghi tên một phòng ban.
- [x] Data Engineering không là owner của bảng nào.
- [x] Bảng chuyến đi có ghi vai trò theo Luật 91/2025.
- [x] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
- [x] Dòng cuối có ít nhất một câu: câu chưa trả lời được là chỗ cần governance.
