<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Affiliates Advanced cho HostBill: Module HostBill quản lý đại lý giới thiệu, gói hoa hồng, voucher và báo cáo hoa hồng"></p>

# Affiliates Advanced cho HostBill

[English](README.md) · **Tiếng Việt**

Module loại `Other` cho HostBill, gom việc quản lý đại lý giới thiệu (affiliate) vào một màn hình. Nhân viên tìm khách hàng affiliate, đặt gói hoa hồng và xem khoản nào chưa trả. Đại lý có bảng theo dõi riêng với voucher và hoa hồng, sáu đường dẫn API đưa cùng dữ liệu đó sang hệ thống khác.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/affiliates_adv-vi.pptx), [PDF](docs/presentation/affiliates_adv-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Module làm được gì: Danh sách đại lý; Gói hoa hồng; Voucher; Báo cáo hoa hồng; Trang cho đại lý; API"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Kích hoạt → Chọn gói → Voucher → Hoa hồng"></p>

## Phạm vi

Gói này cài vào HostBill dưới dạng module `Other` tên `affiliates_adv`, gồm:

- Danh sách và trang chi tiết khách hàng affiliate cho quản trị viên
- Bảng theo dõi affiliate ở khu vực khách hàng
- Xem và đổi gói hoa hồng
- Tạo, liệt kê, xoá voucher
- Lọc hoa hồng và chia trang đúng số lượng bằng SQL
- Nhãn giao diện lấy từ `$lang` của module nên dịch được

## Cấu trúc gói

| Đường dẫn | Nội dung |
| --- | --- |
| `class.affiliates_adv.php` | Lớp chính của module |
| `admin/class.affiliates_adv_controller.php` | Bộ điều khiển trang quản trị |
| `user/class.affiliates_adv_controller.php` | Bộ điều khiển khu vực khách hàng |
| `api/class.affiliates_adv_apiroutes.php` | Xử lý các đường dẫn API |
| `api/affiliates_adv_apiroutes.json` | Bản kê đường dẫn API |
| `templates/admin/`, `templates/user/` | Giao diện |

## Cài đặt

1. Chép gói vào `includes/modules/Other/affiliates_adv/`.
2. Mở trang quản trị HostBill, vào phần quản lý module, nhóm Other modules.
3. Bật `affiliates_adv`.
4. Kiểm tra trang quản trị tại `?cmd=affiliates_adv`.
5. Đăng nhập bằng khách hàng và kiểm tra cùng địa chỉ `?cmd=affiliates_adv`.

## Sử dụng

**Trang quản trị** (`?cmd=affiliates_adv`): liệt kê khách hàng affiliate, lọc theo mã khách hàng, email, trạng thái; kích hoạt tài khoản affiliate; mở trang chi tiết; đặt gói hoa hồng; tạo và xoá voucher; lọc hoa hồng theo `order_id`, `paid_status`, `date_from`, `date_to`.

**Khu vực khách hàng** (`?cmd=affiliates_adv`): kích hoạt tài khoản affiliate, xem số liệu tổng hợp, chọn gói hoa hồng khi HostBill cho phép, tạo và xoá voucher, xem hoa hồng kèm bộ lọc.

## API

Mọi yêu cầu cần header `Authorization: Bearer $token`, trong đó `$token` là mã JWT của UserApi. Thiếu header này, yêu cầu bị từ chối trước khi tới module.

| Phương thức | Đường dẫn | Tham số |
| --- | --- | --- |
| `GET` | `/affiliates_adv/@client_id/info` | |
| `GET` | `/affiliates_adv/@client_id/commission-plans` | `voucher_enabled=1` (tuỳ chọn) |
| `POST` | `/affiliates_adv/@client_id/commission-plan/@commission_id` | |
| `POST` | `/affiliates_adv/@client_id/vouchers/@plan_id` | `code`, `discount`, `cycle`, `expires`, `max_usage`, `audience` |
| `GET` | `/affiliates_adv/@client_id/vouchers` | |
| `GET` | `/affiliates_adv/@client_id/commissions` | `order_id`, `paid_status`, `date_from`, `date_to`, `page`, `perpage`, `orderby` |

Tạo voucher:

```bash
curl -X POST \
  -H "Authorization: Bearer $token" \
  -d "code=AFFWELCOME10" \
  -d "discount=10" \
  -d "cycle=once" \
  -d "expires=2026-12-31" \
  -d "max_usage=100" \
  -d "audience=new" \
  "https://your-hostbill.example/api/affiliates_adv/123/vouchers/3"
```

Lấy hoa hồng đã trả trong năm:

```bash
curl -H "Authorization: Bearer $token" \
  "https://your-hostbill.example/api/affiliates_adv/123/commissions?paid_status=paid&date_from=2026-01-01&date_to=2026-12-31&page=1&perpage=20"
```

`paid_status` nhận `paid` hoặc `unpaid`, ngày viết theo dạng `YYYY-MM-DD`, `orderby` viết như `date_created|DESC`. Câu trả lời gồm `orders` và `pagination` (`perpage`, `totalpages`, `sorterrecords`, `sorterpage`). Mẫu câu trả lời của từng đường dẫn có trong [README tiếng Anh](README.md#api-endpoint-reference).

## Ghi chú

- Đường dẫn giao diện và bộ điều khiển giả định module nằm ở `includes/modules/Other/affiliates_adv`.
- Hoa hồng được lọc và đếm ngay trong SQL trước khi tải chi tiết từng dòng, nên số trang khớp với bộ lọc.

## Giấy phép

Pho Tue Non-Commercial Use License v1.0, xem [LICENSE](LICENSE) và [NOTICE](NOTICE). Dùng cho mục đích thương mại cần được chủ sở hữu bản quyền cho phép riêng.

## Tài liệu dự án

[Giấy phép](LICENSE) · [Thông báo pháp lý](NOTICE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
