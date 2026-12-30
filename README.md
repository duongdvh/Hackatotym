<p align="right"><a href="./README.md"><img alt="Tiếng Việt" src="https://img.shields.io/badge/VN-Ti%E1%BA%BFng%20Vi%E1%BB%87t-138c78?style=for-the-badge"></a> <a href="./README.en.md"><img alt="English" src="https://img.shields.io/badge/EN-English-355d91?style=for-the-badge"></a></p>

# HieuUngTraiTym · Hiệu ứng trái tim
<p align="center"><strong>Bộ thiệp và hiệu ứng trái tim tương tác trên web.</strong></p>
<p align="center">[Mở website](https://duongdvh.github.io/HieuUngTraiTym/) · [GitHub](https://github.com/duongdvh/HieuUngTraiTym)</p>
<p align="center"><img src="images/figure.svg" alt="Hiệu ứng Trái Tim" width="880"></p>
<p align="center"><sub>Ảnh minh họa có sẵn trong dự án.</sub></p>

| Điểm nổi bật | Nội dung |
|---|---|
| 01 | Thiệp cá nhân hóa |
| 02 | Hiệu ứng Canvas |
| 03 | Nhiều chế độ trái tim |

---


**Trang chính / Main site** (sau khi cập nhật GitHub Pages): [Mở HieuUngTraiTym](https://duongdvh.github.io/HieuUngTraiTym/)

**Trang Yeu / Yeu heart page:** [Mở hiệu ứng trái tim hồng](https://duongdvh.github.io/HieuUngTraiTym/Yeu/)

**Trang Tym / Tym Canvas page:** [Mở hiệu ứng Canvas](https://duongdvh.github.io/HieuUngTraiTym/Yeu/tym/)

<details open>
<summary><strong>🇻🇳 VN · Hướng dẫn tiếng Việt</strong></summary>

## Giới thiệu

HieuUngTraiTym là một bộ thiệp và hiệu ứng trái tim chạy trên trình duyệt. Repo gồm trang thiệp nhập tên, trang Yeu với tim hồng và hạt, cùng trang Tym với hoạt ảnh Canvas toàn màn hình.

## Cách sử dụng

1. Mở [trang chính](https://duongdvh.github.io/HieuUngTraiTym/) để nhập tên và xem thiệp cá nhân hóa.
2. Từ trang chính, chọn một trong hai hiệu ứng bổ sung; hoặc mở trực tiếp [Yeu](https://duongdvh.github.io/HieuUngTraiTym/Yeu/) và [Tym](https://duongdvh.github.io/HieuUngTraiTym/Yeu/tym/).
3. Không cần cài đặt hay build; đây là website tĩnh.

## Cấu trúc

- `index.html`, `heart.html`, `css/`, `images/`: trang thiệp HieuUngTraiTym hiện có.
- `Yeu/index.html`: hiệu ứng trái tim hồng kèm hạt.
- `Yeu/tym/index.html`: hiệu ứng Canvas Tym.

## Tùy chỉnh

- Sửa form và liên kết trang con trong `index.html`; kiểu dáng form ở `css/styles.css`.
- Sửa hiệu ứng, màu hoặc nội dung trong tệp HTML tương ứng.


## Quy tắc đặt tên và commit

Những điểm bên dưới ghi nhận cấu trúc hiện có và đề xuất cách thống nhất cho thay đổi mới; không yêu cầu đổi tên tệp hoặc sửa commit cũ.

### Đặt tên

- Giữ nguyên đường dẫn phân biệt chữ hoa/thường `Yeu/index.html`, `Yeu/tym/index.html`, `css/styles.css` và các liên kết hiện có.
- Với tệp/thư mục mới, ưu tiên tên mô tả rõ, chữ thường và gạch ngang khi phù hợp với loại dự án; không áp dụng máy móc cho tên framework, file Python hoặc những tên đã có. Đường dẫn phân biệt chữ hoa/thường; khi đổi tên cần sửa mọi tham chiếu.
- Nhánh mới có thể đặt theo mục đích như `feat/mo-ta-ngan` hoặc `fix/mo-ta-ngan`; giữ nguyên nhánh mặc định hiện tại.

### Commit

Lịch sử gần đây chủ yếu dùng thông điệp mô tả trực tiếp bằng tiếng Anh. Với commit mới, dùng câu ngắn bắt đầu bằng động từ, ví dụ `Add image preview`, `Fix mobile layout`, `Update setup guide`. Một số commit cũ có thể khác; không viết lại lịch sử.

- Chỉ đưa một nhóm thay đổi liên quan vào mỗi commit; kiểm tra `git status`, `git diff`, phần đã chọn bằng `git diff --cached` và chạy kiểm tra phù hợp trước khi commit.
- Không commit mật khẩu, token, `.env` thật, dữ liệu riêng tư hoặc file sinh không cần thiết. Khi dùng mã/tài nguyên bên ngoài, kiểm tra giấy phép, giữ thông báo bản quyền và ghi nguồn theo yêu cầu.
- Nếu có đồng tác giả thật sự, chỉ thêm `Co-authored-by: Tên <email>` khi thông tin chính xác và được đồng ý; không sửa tác giả hay viết lại lịch sử đã chia sẻ.
- Trên GitHub dùng **Commit changes…**; trên máy có thể chọn tệp bằng `git add <đường-dẫn>`, xem `git diff --cached`, rồi dùng `git commit -m "Mô tả thay đổi"`. Đẩy lên nhánh đã chọn và tạo pull request khi cần xem lại.

</details>

<details>
<summary><strong>🇬🇧 EN · English guide</strong></summary>

## About

HieuUngTraiTym is a browser based collection of greeting cards and heart effects. It includes the name-personalized greeting page, the Yeu pink heart with particles, and the Tym full-screen Canvas animation.

## Use

1. Open the [main page](https://duongdvh.github.io/HieuUngTraiTym/) to enter a name and view the personalized card.
2. Choose either additional effect from the main page, or open [Yeu](https://duongdvh.github.io/HieuUngTraiTym/Yeu/) and [Tym](https://duongdvh.github.io/HieuUngTraiTym/Yeu/tym/) directly.
3. No installation or build is required; this is a static website.

## Structure

- `index.html`, `heart.html`, `css/`, and `images/`: the existing HieuUngTraiTym greeting page.
- `Yeu/index.html`: the pink heart and particle animation.
- `Yeu/tym/index.html`: the Tym Canvas effect.

## Customize

- Edit the form and page links in `index.html`; form styling is in `css/styles.css`.
- Change each effect, colors, or message in its corresponding HTML file.


## Naming and commit conventions

These notes describe the current structure and suggest a consistent approach for new changes; existing file names and history are not automatically renamed or rewritten.

### Naming

- Preserve the case-sensitive `Yeu/index.html`, `Yeu/tym/index.html`, and `css/styles.css` paths and existing links.
- Prefer descriptive names for new files and folders; use lowercase kebab-case where appropriate, without overriding framework conventions or existing Python/module names. Paths are case-sensitive; update references if a rename is necessary.
- New branch names may describe their purpose, e.g. `feat/short-description` or `fix/short-description`; keep the existing default branch.

### Commits

Recent history mainly uses direct English descriptions. Use a concise imperative subject for new commits, e.g. `Add image preview`, `Fix mobile layout`, `Update setup guide`; do not rewrite existing history.

- Keep each commit focused; inspect `git status`, `git diff`, and `git diff --cached`, then run the checks relevant to the change.
- Never commit secrets, real `.env` files, private data, or unnecessary generated files. Check third-party licenses and retain required notices and attribution.
- Add a `Co-authored-by: Name <email>` trailer only for a real consenting co-author; do not rewrite shared history. On GitHub use **Commit changes…**, or stage specific files and use `git commit -m "Describe the change"`.

</details>

## Công nghệ / Built with

HTML, CSS và JavaScript thuần / Plain HTML, CSS, and JavaScript.