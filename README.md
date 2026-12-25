# Dev Hub

Một cửa sổ để quản lý mọi dự án web trên máy: chạy server, xem thay đổi, commit, đổi nhánh, đưa code lên staging hay production, theo dõi MR/PR và CI/CD.

*[English below](#english)*

![Trang chủ của Dev Hub](dev-hub.png)

## Tải về

| Máy | Tải |
| --- | --- |
| Windows 10, 11 | [**dev-hub-win-x64.exe**](https://github.com/NguyenDangKhoa3118410198/dev-hub-releases/releases/latest/download/dev-hub-win-x64.exe) |
| macOS, chip Apple (M1 trở lên) | [**dev-hub-mac-arm64.dmg**](https://github.com/NguyenDangKhoa3118410198/dev-hub-releases/releases/latest/download/dev-hub-mac-arm64.dmg) |
| Ubuntu, Debian | [**dev-hub-linux-amd64.deb**](https://github.com/NguyenDangKhoa3118410198/dev-hub-releases/releases/latest/download/dev-hub-linux-amd64.deb) |

Chưa có bản cho Mac chip Intel.

## Cài

App chưa có chữ ký số, nên Windows và macOS sẽ cảnh báo ở lần mở đầu tiên.

- **Windows**: mở file vừa tải. Nếu máy chặn, bấm **More info**, rồi **Run anyway**.
- **macOS**: mở file, kéo Dev Hub vào Applications rồi mở app một lần. Khi máy chặn, vào **System Settings > Privacy & Security**, bấm **Open Anyway**.
- **Ubuntu**: mở terminal ở thư mục chứa file rồi chạy `sudo apt install ./dev-hub-linux-amd64.deb`

## Cần có

- [Git](https://git-scm.com) 2.40 trở lên
- [Node.js](https://nodejs.org), cùng npm, yarn hay pnpm mà dự án của bạn dùng

## Lần đầu mở

1. Chọn thư mục đang chứa các dự án của bạn.
2. Chọn một dự án ở danh sách bên trái, bấm **Chạy**.
3. Muốn xem MR/PR và CI/CD thì kết nối GitLab hay GitHub trong **Cài đặt**. Mỗi người dùng token của riêng mình; token được mã hóa và chỉ gửi tới máy chủ bạn kết nối.

## Bản mới

App báo khi có bản mới. Tải file mới ở trang này rồi cài đè lên, cài đặt của bạn vẫn giữ nguyên.

## English

One window for all web projects on your computer: run servers, review changes, commit, switch branches, promote code to staging or production, follow MRs/PRs and CI/CD. The app speaks Vietnamese and English.

Download the file for your system from the table above. You also need [Git](https://git-scm.com) 2.40 or newer and [Node.js](https://nodejs.org). There is no version for Macs with an Intel chip yet.

The app is not signed, so the system warns you the first time:

- **Windows**: click **More info**, then **Run anyway**.
- **macOS**: drag Dev Hub to Applications and open it once. Then go to **System Settings > Privacy & Security** and click **Open Anyway**.
- **Ubuntu**: `sudo apt install ./dev-hub-linux-amd64.deb`
