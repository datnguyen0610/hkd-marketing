# Nguồn dữ liệu để nắm thị trường, từ khóa, lượt truy cập, số lượng bán trên Shopee

Lập 06/12/2026, phiên HKD – Marketing.
Đã tìm ở: danh mục plugin Claude, danh mục connector Claude, thư viện dữ liệu Firecrawl/Alexandria, tài liệu Shopee Open Platform, web.

## 1. Kết luận nhanh
- **Không có connector Claude nào đọc thẳng dữ liệu Shopee hay Metric.**
  - Plugin và connector tìm được (Semrush, Ubersuggest, Similarweb, các plugin SEO) đều đo **Google và website**, không đo được tìm kiếm hay sản phẩm **bên trong Shopee**.
  - Thư viện dữ liệu Firecrawl có Amazon, eBay, 1688, Alibaba nhưng **không có Shopee**.
- **Nguồn chính thức và miễn phí tốt nhất là Shopee Open Platform (API của Shopee).** Em đã kiểm tài liệu, nó có:
  - `v2.ads.get_recommended_keyword_list`: từ khóa gợi ý cho từng sản phẩm, kèm **lượt tìm kiếm trên Shopee 30 ngày gần nhất** (search_volume), điểm chất lượng, giá thầu gợi ý.
  - `v2.product.get_item_extra_info`: với sản phẩm của shop mình, trả **lượt xem trang sản phẩm** (views), **số lượng đã bán** (sale), lượt thích, sao, số đánh giá.
  - Nhóm API quảng cáo: số liệu camp tự động. Thay được cách gửi file Ads qua Telegram (đã tắt 05/12).
  - Hạn chế: chỉ đọc được **shop của mình**. Không đọc được lượt xem hay doanh số của đối thủ.
- **Để nhìn thị trường và đối thủ** (quy mô ngành, doanh số shop khác, top sản phẩm bán chạy): cần công cụ trả phí như **Metric.vn**. Metric phân tích Shopee, Lazada, Tiki, TikTok Shop theo ngành hàng, từ khóa, phân khúc giá. Em chưa xác minh Metric có API hay chỉ xuất báo cáo, và chưa có giá gói hiện tại.

## 2. Nhu cầu → nguồn phù hợp
| Anh cần | Nguồn | Shop mình | Đối thủ / thị trường | Chi phí | Mức chắc chắn |
|---|---|---|---|---|---|
| **Từ khóa:** khách gõ gì, bao nhiêu lượt | Shopee Open Platform: `get_recommended_keyword_list` (lượt tìm 30 ngày) | Có, theo từng sản phẩm của mình | Lượt tìm là của toàn sàn → **dùng được cho thị trường** | Miễn phí | Đã thấy trong tài liệu Shopee |
| | Metric.vn: phân tích từ khóa | — | Có | Trả phí | Theo giới thiệu của Metric |
| | Google Trends | — | Xu hướng theo mùa (ngoài sàn) | Miễn phí | Chắc |
| **Lượt truy cập sản phẩm** | Shopee Open Platform: `get_item_extra_info` (views) | Có | **Không** | Miễn phí | Đã thấy trong tài liệu |
| | Kênh Người Bán → Phân tích bán hàng (xuất file) | Có (lượt xem, tỷ lệ chuyển đổi) | Không | Miễn phí | Chắc |
| **Số lượng bán** | Nhanh (đang có trong Dữ liệu HKD) | Có, đầy đủ | Không | Đang có | Chắc |
| | Metric.vn | — | Có (ước tính theo shop, sản phẩm, ngành) | Trả phí | Theo giới thiệu |
| **Thị trường ngành** (quy mô, thị phần, giá) | Metric.vn | — | Có | Trả phí | Theo giới thiệu |

Không khuyên dùng: tự cào dữ liệu Shopee bằng tool hoặc API bên thứ ba không chính thức. Dễ bị chặn, vi phạm điều khoản sàn, có rủi ro cho tài khoản shop.

## 3. Đề xuất (anh quyết)
1. **Shopee Open Platform cho 3 shop. Ưu tiên cao, miễn phí.**
   - Cần: anh đăng ký tài khoản nhà phát triển trên open.shopee.com, tạo ứng dụng cho chính HKD dùng, rồi cho ứng dụng truy cập 3 shop.
   - Sau đó Hệ thống (Điều phối) làm phần kết nối, đưa dữ liệu vào Dữ liệu HKD: từ khóa + lượt tìm, lượt xem, số bán, số quảng cáo.
   - Em **chưa chắc** điều kiện duyệt ứng dụng loại "shop tự dùng" ở Việt Nam hiện nay. Lúc đăng ký cần xem lại.
2. **Metric.vn: thử 1 tháng nếu anh cần nhìn đối thủ.**
   - Xin demo hoặc báo giá. Hỏi rõ: có API hay xuất file, có phủ được ngành bao bì bánh, dụng cụ pha chế, đồ dùng 1 lần không.
3. **Google Trends:** dùng ngay, miễn phí, để xem mùa vụ (Tết, Trung thu, 20/11…).

## 4. Việc em làm được ngay khi có dữ liệu
- Bảng từ khóa cho từng sản phẩm chủ lực: lượt tìm, độ cạnh tranh (qua giá thầu gợi ý), từ khóa nào chưa có trong tên sản phẩm.
- Phễu từng sản phẩm: lượt xem → đơn → lãi. Thấy được sản phẩm nhiều người xem nhưng ít mua (lỗi ở giá, ảnh, mô tả) hay ít người xem (cần quảng cáo hoặc sửa từ khóa).
- Với Metric: so doanh số và giá của mình với top shop cùng ngành, xem thị phần mình đang ở đâu.
