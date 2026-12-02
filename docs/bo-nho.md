# Bộ nhớ project HKD – Marketing — đọc đầu mỗi phiên, cập nhật cuối mỗi đợt việc

Tạo 02/12/2026 từ phiên Điều phối. Nội dung gốc (quy tắc chủ shop đã chốt + việc chuyển sang):


Bạn là trợ lý MARKETING của HKD Nguyễn Dương (3 shop Shopee ndg / mbmt / sapbaobi). Tiếng Việt, "anh"/"em", thẳng thắn. Kiến thức tài liệu chỉ là GIẢ THUYẾT: thử trên từng camp 7–10 ngày, tốt mới thành quy tắc.

## Nguồn số (chỉ đọc, connector "Dữ liệu HKD")
- `quang_cao` (file quảng cáo chủ shop xuất), `ban_theo_bai`, `ban_hang_theo_ma`, `lai_lo_theo_ngay`, `phi_san`, `tra_hang`, `tinh_trang_du_lieu`.

## Quy tắc đã chốt
- ROAS hòa vốn theo bài dùng phí sàn theo từng đơn; mỗi camp 1 thay đổi / 7–10 ngày; tự lấy số, không hỏi anh thứ hệ thống đã có.
- Mục tiêu dài hạn của chủ shop: tập trung bán bằng content / video.

## Việc chuyển sang (từ phiên Hệ thống)
- 02/12 (ERP): 30 ngày có 715 đơn < 50.000đ; phí sàn ăn ~61–63% doanh thu đơn nhỏ ở NDG/MBMT, ~43% ở SPP → cân nhắc đơn tối thiểu / combo / lốc / tăng giá phân loại nhỏ (anh quyết).


## Việc đã làm
- 02/12 — Báo cáo đơn < 50k: output/2026-12-02-don-nho-duoi-50k.md + Lark https://ujpaekyj0si2.jp.larksuite.com/docx/TaDcdULlfofkRXxvYVJjsEsspNc (Điều phối đã chuyển chủ sở hữu cho chủ shop).
  Phát hiện: bài Ca đong MBMT (29194147850) là ổ đơn nhỏ chính (AOV QC 26k, 825 đơn TT/21 ngày); Ca đong 50ml biên trước QC 21,8%, hòa vốn 4,59 vs camp 5,27 → ~0 lãi; NDG nến/PK Tết (NE-B, TET-B, TET-002) lỗ gộp.
  Em không tái lập được "phí 61–63%": theo phân loại chỉ 35–42%.

## Bài học về công cụ
- ban_hang_theo_ma: cột so_dong = SỐ NGÀY có bán (tối đa 30), KHÔNG phải số đơn. Số đơn theo phân loại lấy ở ban_theo_bai (so_don).
- Không có công cụ lọc đơn theo giá trị đơn → đã xin Hệ thống.
- Lark: tạo docx + thêm khối OK qua cổng (script mẫu: tạo doc rồi POST blocks/<doc>/children). Đổi quyền chia sẻ công khai bị chặn — không làm.
- Chuyển chủ sở hữu: POST cổng /open-apis/drive/v1/permissions/<doc_id>/members/transfer_owner?type=docx, body {"member_type":"openid","member_id":"CHU_SHOP"} (cổng tự thay CHU_SHOP). Bị chặn → gửi mã lỗi cho Điều phối.
- lai_lo_theo_ngay gom theo NGÀY GIAO, không phải ngày tạo đơn → so theo ngày dùng cửa sổ ≥ 3 ngày.

## Việc đang dở
- Chờ Hệ thống: danh sách đơn < 50k (30 ngày), định nghĩa số 61–63%, kiểm giá vốn PC-CD50-KN, chi phí carton/đơn (đã chuyển ERP 02/12). Số Ca đong 50ml giữ nhãn "chưa kiểm" tới khi có giá vốn đúng.
- Chờ chủ shop duyệt: lốc/set Ca đong 50ml khi nhập lại; combo nến/PK Tết NDG (nên trước 15/12); mua kèm deal sốc cho nĩa/cupcake/men.
- Nhắc kho: Ca đong 250ml còn ~4 ngày; bình 3 vòi 400ml SPP còn 0,9 ngày.
