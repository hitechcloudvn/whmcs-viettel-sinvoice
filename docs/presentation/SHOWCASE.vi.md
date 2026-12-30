<p align="center"><img src="images/banner-vi.png" alt="Viettel SInvoice cho WHMCS"></p>

# Showcase: Viettel SInvoice cho WHMCS

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Addon WHMCS phát hành hoá đơn điện tử qua Viettel SInvoice khi khách đã thanh toán.

Tải về: [PowerPoint](whmcs-viettel-sinvoice-vi.pptx) · [PDF](whmcs-viettel-sinvoice-vi.pdf)

## Một khoản tiền, hai lần nhập

| Trước đây | Với dự án này |
| --- | --- |
| Kế toán nhập lại từng hoá đơn vào Viettel | Hoá đơn WHMCS đã trả được phát hành tự động |
| Hết giờ chờ, không rõ đã phát hành chưa | Dùng UUID đã lưu để hỏi lại Viettel |
| Gửi lại có thể thành hai hoá đơn | Trạng thái từng hoá đơn được theo dõi trước khi gửi lại |

## Addon làm gì

<img src="images/features-vi.png" alt="Tự phát hành; Làm bằng tay; Đối soát; Ba cách đăng nhập; Kết nối cẩn thận; Hai ngôn ngữ">

## Từ thanh toán đến hoá đơn

<img src="images/flow-vi.png" alt="Đã trả → Gửi → Ghi lại → Đối soát">

## Trong repo

| Thành phần | Nhiệm vụ |
| --- | --- |
| viettel_sinvoice.php | Addon: cấu hình, trang quản trị, kích hoạt |
| hooks.php | InvoicePaid và DailyCronJob |
| lib/ | Gọi Viettel, dựng dữ liệu hoá đơn và lưu trữ |
| lang/ | Chuỗi tiếng Anh và tiếng Việt |
| docs/ | Hướng dẫn cài đặt và cấu hình |

## Thiết lập

1. Lấy tài khoản API, mẫu số và ký hiệu từ Viettel
2. Cài bản phát hành và kích hoạt addon
3. Điền thông tin bên bán, VAT, quy tắc mã số thuế
4. Phát hành thử một hoá đơn rồi mới bật tự động

```bash
# release package, unpacked in the WHMCS root
cp -r viettel_sinvoice <whmcs>/modules/addons/

# WHMCS admin: activate Viettel SInvoice, then fill in
#   sign-in: API key, Basic Auth or token cookie
#   seller details, template and series, default VAT

# pay a test invoice in VND, then open the addon page
```

## Hạn chế

- **Chỉ có VND.** Hoá đơn bằng tiền khác không được phát hành
- **Dữ liệu do bạn chịu trách nhiệm.** Kiểm tra thuế suất và người mua, addon không tư vấn thuế
- **Giấy phép thương mại.** Phần mềm độc quyền, sử dụng cần được chủ sở hữu cấp phép

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](whmcs-viettel-sinvoice-vi.pdf)
