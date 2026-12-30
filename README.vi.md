<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Viettel SInvoice cho WHMCS: Addon WHMCS phát hành hoá đơn điện tử qua Viettel SInvoice khi khách đã thanh toán"></p>

# Viettel SInvoice cho WHMCS

[English](README.md) · **Tiếng Việt**

Doanh nghiệp ở Việt Nam phải lập hoá đơn điện tử cho hàng hoá, dịch vụ bán ra. Addon này gửi hoá đơn WHMCS đã thanh toán sang Viettel SInvoice, lưu mã giao dịch UUID và hỏi lại khi câu trả lời của Viettel chưa rõ. Nhân viên cũng có thể tự phát hành, phát hành lại hoặc đối soát từng hoá đơn.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/whmcs-viettel-sinvoice-vi.pptx), [PDF](docs/presentation/whmcs-viettel-sinvoice-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Addon làm gì: Tự phát hành; Làm bằng tay; Đối soát; Ba cách đăng nhập; Kết nối cẩn thận; Hai ngôn ngữ"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Đã trả → Gửi → Ghi lại → Đối soát"></p>

## Tổng quan

[![CI](https://github.com/hitechcloudvn/whmcs-viettel-sinvoice/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/whmcs-viettel-sinvoice/actions/workflows/ci.yml) [GitHub](https://github.com/hitechcloudvn/whmcs-viettel-sinvoice) · [GitLab](https://gitlab.com/hitechcloudvn/whmcs-viettel-sinvoice)

Addon kết nối WHMCS với Viettel SInvoice (`vinvoice.viettel.vn`) để phát hành hóa đơn điện tử tại Việt Nam. Mô-đun có thể tự phát hành hóa đơn khi WHMCS kích hoạt `InvoicePaid`, hỗ trợ phát hành/đối soát thủ công từ trang quản trị, và đối soát các phản hồi chưa rõ kết quả của Viettel theo `transactionUuid` đã lưu.

## Yêu cầu

- Môi trường addon tương thích WHMCS 8.x/9.x.
- PHP có extension cURL và JSON.
- Thông tin xác thực API Viettel SInvoice cùng mẫu số/ký hiệu hóa đơn đang hoạt động.
- Chỉ hỗ trợ hóa đơn VND.

## Tính năng

- Vòng đời addon WHMCS: kích hoạt, tắt, nâng cấp và giao diện quản trị.
- Hook tự phát hành khi `InvoicePaid`.
- Hook `DailyCronJob` đối soát bản ghi đang chờ.
- Thao tác thủ công: phát hành, phát hành lại, đối soát, đối soát bản ghi đang chờ.
- Bảng cục bộ `mod_viettel_sinvoice_invoices` theo dõi UUID/trạng thái.
- Ba chế độ xác thực: API Key, Basic Auth và Token Cookie.
- Kiểm chứng TLS nghiêm ngặt, timeout giới hạn và log WHMCS đã che dữ liệu nhạy cảm.
- Giao diện và thông báo song ngữ (Anh / Việt).

## Cài đặt

Chép thư mục này vào `modules/addons/viettel_sinvoice/`, kích hoạt addon trong WHMCS và cấu hình cài đặt. Xem [`docs/INSTALLATION.md`](docs/INSTALLATION.md).

## Cấu hình

Cấu hình thông tin xác thực Viettel, thông tin bên bán, mẫu số/ký hiệu hóa đơn, VAT mặc định và quy tắc MST bên mua. Xem [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md).

## Phát hành

Gói phát hành được CI/CD tự động build và đăng khi đẩy tag `v*`. Không cần tự build, hãy tải từ [GitHub Releases](https://github.com/hitechcloudvn/whmcs-viettel-sinvoice/releases).

## Hỗ trợ

- Hỗ trợ thương mại: `support@photuesoftware.com`
- Báo cáo bảo mật: `report@photuesoftware.com`

## Giấy phép

Giấy phép thương mại độc quyền, bản quyền © 2026 Công ty Cổ phần Giải pháp Công nghệ và Phần mềm Phổ Tuệ. Xem [`LICENSE`](LICENSE), [`COMMERCIAL-LICENSE.md`](COMMERCIAL-LICENSE.md) và [`LEGAL-NOTICE.md`](LEGAL-NOTICE.md).

## Tài liệu dự án

[Giấy phép](LICENSE) · [Giấy phép thương mại](COMMERCIAL-LICENSE.md) · [Thông báo pháp lý](NOTICE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
