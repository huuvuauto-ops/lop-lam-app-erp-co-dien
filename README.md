# ERP Cơ Điện: app quản lý doanh nghiệp cho xưởng tủ điện và nhà thầu cơ điện

> Bản nháp ngày 10/12/2026. Bài tập 1, lớp «Làm và bán App», nhóm «App riêng».
> Tên app chưa chốt, «ERP Cơ Điện» là tên tạm. Chỗ nào chưa có dữ liệu thì ghi **THIẾU DỮ LIỆU**, không đoán.

## 1. App tôi định làm

Một app quản lý doanh nghiệp (ERP) gọn, đọc được trên điện thoại, cho chủ xưởng sản xuất tủ điện, nhà thầu thi công điện và đơn vị tự động hóa quy mô nhỏ ở Việt Nam. Người dùng đầu tiên là chính công ty của tôi, một xưởng tủ điện.

Làm từng chặng, chặng nào xong dùng được ngay:

| Chặng | Phân hệ | Làm gì |
|---|---|---|
| 1 | Việc cần xử lý | Gom mọi việc đang chờ chủ doanh nghiệp quyết (báo giá chờ gửi, giá đã cũ cần kiểm lại...), xếp theo quan trọng và gấp |
| 1 | Báo giá | Lưu từng bản báo giá, ghi nguồn đơn giá và ngày báo giá của nhà cung cấp, tự đánh dấu giá đã cũ |
| 1 | Dự án, công trình | Theo dõi từng hạng mục, tiến độ và nhật ký công việc |
| 2 | Mua hàng, nhà cung cấp, kho vật tư, công nợ | Bảng giá nhà cung cấp, đơn mua, nhập xuất tồn, phải thu phải trả |
| 3 | Xưởng sản xuất, nhân sự | Lệnh sản xuất tủ điện, chấm công |

Báo cáo cuối ngày gọn đúng 3 phần để đọc nhanh trên điện thoại: **cần biết** / **đã làm, đã thử** / **chờ duyệt**.

## 2. Nhóm khách tôi nhắm tới

Chủ và quản lý của xưởng tủ điện, nhà thầu cơ điện, đơn vị tự động hóa cỡ nhỏ, đang quản lý bằng sổ tay, Excel và tin nhắn, chưa dùng ERP lớn. (Nhóm khách còn là giả thuyết: **THIẾU DỮ LIỆU**, chưa hỏi 10 người cùng ngành.)

## 3. App ngoài thị trường tôi đã nghiên cứu

| App | Làm gì | Số liệu có nguồn | Link |
|---|---|---|---|
| Joist | Báo giá và hóa đơn cho nhà thầu, thu thuê bao | Google Play: 1M+ lượt tải (tra 02/12/2026). Giá thuê bao các nguồn chênh nhau, **CẦN KIỂM TRA LẠI GIÁ** | https://www.joist.com/ |
| MaintainX | Quản lý bảo trì thiết bị nhà máy, thu theo người dùng | Google Play: 1M+ lượt tải, 4,5 sao (tra 02/12/2026). Định giá 2,5 tỷ đô sau vòng gọi vốn 07/2025 (theo Bloomberg Law) | https://www.getmaintainx.com/ |
| ERPNext | ERP mã nguồn mở: bán hàng và báo giá, kho, dự án, sản xuất | Một trang so sánh ghi 0 đô khi tự cài đặt. Nhận xét «hợp xưởng sản xuất nhỏ» là ý kiến của các trang so sánh, chưa kiểm | https://frappe.io/erpnext |
| Odoo | ERP nhiều ứng dụng. Theo trang so sánh, chỉ một phần mã nguồn mở, tính năng khác nằm ở bản trả phí | Bản trả phí tính theo người dùng, **CẦN KIỂM TRA LẠI GIÁ** trên trang hãng | https://www.odoo.com/ |
| MISA AMIS | ERP của Việt Nam chạy trên đám mây: tài chính kế toán, nhân sự, bán hàng, sản xuất, dự án | Thông tin lấy từ chính trang MISA (có tính quảng bá). Số doanh nghiệp đang dùng ghi không thống nhất giữa các trang nên không dùng | https://amis.misa.vn/ |

Bảng đầy đủ của bài tập 1 (báo giá, hóa đơn, bảo trì) nằm ở [nghien-cuu/bai-tap-1-bang-nghien-cuu.md](nghien-cuu/bai-tap-1-bang-nghien-cuu.md).

## 4. App của tôi khác ở điểm nào (dự định, chưa phải sự thật đã kiểm)

1. **Đúng việc của xưởng tủ điện và nhà thầu cơ điện.** Báo giá theo đơn giá nhà cung cấp Việt Nam, nhiều hãng thiết bị. Tìm «báo giá tủ điện» bằng tiếng Việt trên Google Play ngày 02/12/2026 không ra app nào.
2. **Bắt đầu từ «việc cần chủ xử lý»**, không bắt chủ nhập hết sổ sách rồi mới dùng được.
3. **Có nhân viên AI soạn nháp**, nhưng báo giá, tin nhắn gửi ra ngoài đều chờ chủ duyệt.
4. **Dữ liệu của doanh nghiệp nằm trong tay chủ**, không đưa ra ngoài khi chưa cho phép.

## 5. Việc chưa làm, chưa chắc

- Chưa hỏi 10 người cùng ngành (có chịu trả tiền không, trả bao nhiêu).
- Chưa mở App Store (Apple không công bố lượt tải).
- Chưa dùng thử ERPNext, Odoo, MISA AMIS. Thông tin về ba ERP này lấy từ trang so sánh và trang giới thiệu, chỉ để tham khảo.
- Giá thuê bao của các nguồn khác nhau, chưa kiểm lại trên trang chính hãng.

## 6. Nguồn (tra ngày 02/12/2026 và 10/12/2026)

- Google Play, lượt tải và đánh giá: tra tay ngày 02/12/2026 (khu vực Việt Nam).
- Giá Joist: https://www.joist.com/pricing/
- Giá MaintainX, UpKeep, Fiix: https://www.capterra.com/p/179296/GetMaintainx/pricing , https://facilio.com/blog/maintainx-pricing/ , https://tractian.com/en/blog/maintainx-vs-upkeep
- Định giá MaintainX: https://news.bloomberglaw.com/private-equity/maintainx-funding-values-manufacturing-startup-at-2-5-billion , https://www.getmaintainx.com/newsroom/maintainx-raises-150m
- So sánh ERPNext và Odoo (tra 10/12/2026): https://www.capterra.com/compare/135618-164441/Odoo-vs-ERPNext , https://g2.com/compare/erpnext-vs-odoo-odoo-erp , https://frappe.io/erpnext/comparisons/erpnext-vs-odoo
- MISA AMIS (tra 10/12/2026): https://amis.misa.vn/ , https://amis.misa.vn/114008/he-thong-erp-trong-san-xuat/
