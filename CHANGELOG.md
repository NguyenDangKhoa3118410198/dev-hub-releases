# Có gì mới / Changelog

Bản mới nhất ở trên cùng. Tải ở [trang tải](README.md#tải-về). *Newest first; each version ends with a line in English.*

## 0.1.7 (30/12/2026)

- Sửa: tên lệnh bị cụt hoặc có ký tự lạ khi dự án nằm trong thư mục có dấu cách hay dấu tiếng Việt (Linux, macOS).
- Sửa: "Vì sao máy chậm?" bỏ sót chương trình chiếm trọn một nhân CPU trên máy có nhiều nhân.
- Bộ cài: mỗi bản có thêm file `SHA256SUMS.txt` để kiểm tra file tải về.

*English: command names are right for projects in folders with spaces or accents; a program that keeps one core busy is no longer missed on computers with many cores; checksums for the installers.*

## 0.1.6 (30/12/2026)

- Mới: **Vì sao máy chậm?** cho biết máy đang thiếu RAM, CPU quá tải hay ổ cứng bận (ổ cứng chỉ có trên Linux), và thứ gì đang tốn nhất.
- Mới: chọn nhiều cổng rồi đóng một lần.
- Sửa: server đã nhả cổng nhưng vẫn chạy ngầm giờ cũng được tắt hẳn.

*English: "Why is my computer slow?", close several ports at once, servers that keep running without their port are ended too.*

## 0.1.5 (29/12/2026)

- Mới: xem RAM của từng server.
- Mới: hỏi trước khi chạy thêm một server nếu máy sắp thiếu RAM.

*English: RAM of each server, and a question before one more is started when RAM may run short.*

## 0.1.4 (28/12/2026)

- Mới: xem file của một commit theo cây thư mục, mở sẵn phần thay đổi.
- Mới: nút mở trang web để tạo MR/PR khi token không đủ quyền.

*English: files of a commit as a tree with their changes open, a button to make the MR/PR on the web when the token may not.*

## 0.1.3 (28/12/2026)

- Mới: nút **Fetch mới nhất** ngay dưới tên dự án, để thấy code đồng nghiệp vừa đẩy lên.
- Mới: nút **Tạo MR** (hoặc PR) cho nhánh đã đẩy lên, kể cả khi đẩy từ terminal.

*English: fetch from the project page, make an MR/PR for any branch that was pushed.*

## 0.1.2 (28/12/2026)

- Nhanh hơn: đỡ khựng khi quay lại cửa sổ Dev Hub.
- Sửa: chọn mục khác ở danh sách dự án thì ô tìm kiếm được xóa, không còn báo trống nhầm.

*English: less waiting when the window comes to the front, choosing a tab clears the search.*

## 0.1.1 (25/12/2026)

- Mới: kéo cạnh để đổi kích thước thanh bên, terminal và các khung khác; bấm đúp để về cỡ ban đầu.
- Mới: terminal nằm ở khung bên dưới, xem được cùng lúc với log hoặc code.

*English: drag the edges of the panels, terminals in a frame below the view.*

## 0.1.0 (25/12/2026)

Bản đầu tiên cho Linux, Windows và macOS: chạy dự án, Git, đưa code lên nhánh chính, MR/PR, CI/CD, terminal.

*English: first version for Linux, Windows and macOS.*
