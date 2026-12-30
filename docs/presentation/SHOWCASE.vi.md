<p align="center"><img src="images/banner-vi.png" alt="Affiliates Advanced cho HostBill"></p>

# Showcase: Affiliates Advanced cho HostBill

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Module HostBill quản lý đại lý giới thiệu, gói hoa hồng, voucher và báo cáo hoa hồng.

Tải về: [PowerPoint](affiliates_adv-vi.pptx) · [PDF](affiliates_adv-vi.pdf)

## Việc affiliate hay vướng ở đâu

| Trước đây | Với dự án này |
| --- | --- |
| Xem một đại lý phải mở nhiều màn hình | Gói, voucher, hoa hồng nằm chung một trang chi tiết |
| Khó lọc ra hoa hồng chưa trả | Lọc theo đơn hàng, tình trạng trả và khoảng ngày |
| Sang trang là số tổng lại khác | Lọc và đếm bằng SQL trước khi chia trang |

## Module làm được gì

<img src="images/features-vi.png" alt="Danh sách đại lý; Gói hoa hồng; Voucher; Báo cáo hoa hồng; Trang cho đại lý; API">

## Từ kích hoạt đến đối soát

<img src="images/flow-vi.png" alt="Kích hoạt → Chọn gói → Voucher → Hoa hồng">

## Các tệp trong gói

| Thành phần | Nhiệm vụ |
| --- | --- |
| class.affiliates_adv.php | Lớp chính của module |
| admin/, user/ | Bộ điều khiển cho nhân viên và cho khách hàng |
| api/ | Phần xử lý API và bản kê đường dẫn |
| templates/ | Giao diện quản trị và khu vực khách hàng |

## Cài đặt

1. Chép thư mục vào includes/modules/Other/affiliates_adv/
2. Bật affiliates_adv trong HostBill
3. Mở ?cmd=affiliates_adv ở trang quản trị
4. Đăng nhập bằng một khách hàng và mở cùng địa chỉ

```bash
cp -r affiliates_adv <hostbill>/includes/modules/Other/

# enable it: HostBill admin, modules of type Other
# then open ?cmd=affiliates_adv as admin and as client

curl -H "Authorization: Bearer $token" \
  "https://<hostbill>/api/affiliates_adv/123/info"

curl -H "Authorization: Bearer $token" \
  "https://<hostbill>/api/affiliates_adv/123/vouchers"
```

## Cần biết

- **Chỉ dùng cho HostBill.** Module dựa trên hệ thống affiliate có sẵn của HostBill
- **Quyền chọn gói do HostBill.** Khách chỉ tự chọn gói khi HostBill cho phép
- **Giấy phép phi thương mại.** Dùng thương mại cần thoả thuận riêng với chủ sở hữu

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](affiliates_adv-vi.pdf)
