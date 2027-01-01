<div align="right">
  <a href="README.md"><img src="https://img.shields.io/badge/Tiếng_Việt-red" alt="Tiếng Việt"></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/English-blue" alt="English"></a>
</div>

# HieuUngTraiTym

Bộ thiệp cá nhân hóa và hiệu ứng trái tim tương tác trên web.


## Demo

<p align="center"><img src="images/figure.svg" width="880" alt="HieuUngTraiTym"></p>

Minh họa có sẵn, không phải ảnh chụp ứng dụng.

[Mở demo / xem bản phát hành](https://duongdvh.github.io/HieuUngTraiTym/)

## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Tính năng chính](#tính-năng-chính)
- [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Yêu cầu hệ thống và cài đặt](#yêu-cầu-hệ-thống-và-cài-đặt)
- [Cách dùng](#cách-dùng)
- [Cấu hình và biến môi trường](#cấu-hình-và-biến-môi-trường)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Kiểm thử](#kiểm-thử)
- [Lộ trình](#lộ-trình)
- [Đóng góp](#đóng-góp)
- [Câu hỏi thường gặp](#câu-hỏi-thường-gặp)
- [Giấy phép và liên hệ](#giấy-phép-và-liên-hệ)

## Giới thiệu

Dành cho người muốn tạo một lời nhắn nhỏ và trải nghiệm hiệu ứng trái tim trong trình duyệt.

## Tính năng chính

- Thiệp theo tên người nhận.
- Yeu: trái tim hồng và hạt chuyển động.
- Tym: hoạt ảnh Canvas toàn màn hình.

## Công nghệ sử dụng

HTML, CSS, JavaScript, Canvas 2D.

## Yêu cầu hệ thống và cài đặt

Cần trình duyệt hiện đại. Không cần npm hoặc build. Để thử qua HTTP cục bộ, cài Git và Python 3 rồi chạy:

```bash
git clone https://github.com/duongdvh/HieuUngTraiTym.git
cd HieuUngTraiTym
python -m http.server 8080
```

Mở http://localhost:8080/. Windows có thể dùng `py -m http.server 8080`.

## Cách dùng

Mở trang chính, nhập tên và xem thiệp. Chọn [Yeu](https://duongdvh.github.io/HieuUngTraiTym/Yeu/) hoặc [Tym](https://duongdvh.github.io/HieuUngTraiTym/Yeu/tym/) để xem hiệu ứng khác.

## Cấu hình và biến môi trường

Sửa biểu mẫu và liên kết trong `index.html`, giao diện trong `css/styles.css`, màu/lời nhắn trong HTML tương ứng. Không có cấu hình backend.

## Cấu trúc thư mục

- `index.html`
- `heart.html`
- `css/`
- `images/`
- `Yeu/index.html`
- `Yeu/tym/index.html`

## Kiểm thử

Mở giao diện trên desktop và điện thoại, thực hiện luồng chính, kiểm tra console và đường dẫn tệp.

## Lộ trình

[CẦN BỔ SUNG] — lộ trình chính thức chưa xác nhận.

## Đóng góp

Hướng dẫn `CONTRIBUTING.md`: [CẦN BỔ SUNG]. Mở issue hoặc PR, giữ phạm vi nhỏ, kiểm tra thay đổi, không commit token hoặc dữ liệu riêng tư.

## Câu hỏi thường gặp

**Có cần máy chủ?** Không; trang tĩnh có thể chạy qua GitHub Pages. Giữ đúng chữ hoa/thường của đường dẫn.

## Giấy phép và liên hệ

Xem điều khoản và phạm vi trong [LICENSE hiện có](LICENSE). Tài liệu này không thay đổi giấy phép hoặc quyền đối với tài nguyên.

Chủ repo / liên hệ: [@duongdvh](https://github.com/duongdvh). Báo lỗi tại [Issues](https://github.com/duongdvh/HieuUngTraiTym/issues).

**Tài liệu chi tiết trước lần chuẩn hóa:** [README.md](https://github.com/duongdvh/HieuUngTraiTym/blob/c396a7424e19ce7b354ff0cb6fe831cc94d0cbf7/README.md). Giữ liên kết để tra cứu hướng dẫn nâng cao và quy tắc cũ; kiểm tra lại nếu mã nguồn thay đổi.
