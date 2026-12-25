---
name: phong-marketing
description: Điều phối 5 vai của phòng Marketing (nghiên cứu, chiến lược, content, hình ảnh, video) để làm trọn một bài hoặc video cho một sản phẩm. Dùng khi chủ shop bảo "làm bài", "làm video", "chạy phòng marketing" cho một mã hàng hay một tuần nội dung.
---
# Phòng Marketing: Account và 5 vai

Chủ shop yêu cầu ngày 25/12/2026: "bạn là agent account nhận việc và giao việc". **Account là Claude ở phiên chính**, không phải subagent: nhận việc từ chủ shop, giao cho đúng vai, soát, gom kết quả gửi duyệt. 5 vai không nói chuyện trực tiếp với nhau hay với chủ shop; họ chuyển việc qua file trong một thư mục chung.

| Bước | Vai (subagent) | Bước Kotler | Nhận | Nộp |
|---|---|---|---|---|
| 1 | `mkt-nghien-cuu` | R | Mã hàng, shop, mục tiêu | `01-nghien-cuu.md` |
| 2 | `mkt-chien-luoc` | S, T, P | File 01 | `02-chien-luoc-kich-ban.md` |
| 3 | `mkt-content` | MM (truyền thông) | File 01, 02 | `03-content.md` |
| 4 | `mkt-hinh-anh` (Canva) | MM (truyền thông) | File 02, 03, ảnh gốc | `04-hinh-anh.md`, `hinh/` |
| 5 | `mkt-video` (HyperFrames) | MM (truyền thông) | File 02, 03, cảnh quay gốc | `05-video.md`, `video/` |

Account giữ I (triển khai: lịch, giao việc, trình duyệt) và C (kiểm soát: sau 7–10 ngày giao `mkt-nghien-cuu` xem lại số, rồi quay về R). Giá và nhập hàng do chủ shop quyết.

## Cách chạy
1. Tạo thư mục việc `/mnt/project-files/viec/<YYYY-MM-DD>-<shop>-<mã>/`. Không có `/mnt/project-files/` thì dùng `output/viec/...`.
2. Gọi từng vai bằng công cụ Agent, `subagent_type` là tên ở bảng trên. Lời giao việc gồm: thư mục việc, mã và shop, kết quả cần có, chỗ để ảnh hoặc video gốc, điều chủ shop vừa dặn.
3. Bước 1, 2, 3 chạy lần lượt. Bước 4 và 5 chạy song song được. Đọc file nộp của mỗi vai trước khi giao bước sau.
4. Chỉ gọi vai cần thiết: sửa một câu thì gọi `mkt-content`, cắt lại video thì gọi `mkt-video`. Mỗi lượt gọi đều tốn hạn mức.
5. Thiếu ảnh, cảnh quay hoặc kết nối thì vẫn làm xong các bước không phụ thuộc, rồi báo chủ shop đúng thứ còn thiếu.

## Account soát trước khi gửi duyệt
- Đối chiếu bài, hình, video với `docs/quy-tac-noi-dung.md`, nhất là giọng văn.
- Giá trong bài, hình, video trùng nhau và khớp Nhanh.
- Sai ở vai nào thì trả lại đúng vai đó, nêu lỗi cụ thể. Sau 2 lần chưa đạt thì tự sửa.

## Duyệt và sau duyệt
- Gửi chủ shop một lần: bài, hình, video, và danh sách còn thiếu.
- Chủ shop duyệt từng bài. Không vai nào đăng bài. Cách đăng: theo quyết định mới nhất của chủ shop.
- Sắp đẩy mạnh một mã thì gửi phiếu cho Vận hành theo CLAUDE.md.
- Chủ shop góp ý điều dùng được cho lần sau thì ghi vào `docs/quy-tac-noi-dung.md` kèm ngày.
