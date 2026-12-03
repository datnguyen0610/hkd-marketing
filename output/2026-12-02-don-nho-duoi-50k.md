# Đơn Shopee dưới 50.000đ (bản 2): mã nào gây ra, lãi thật, đề xuất

Bản 2 lập 03/12/2026, thay bản 1 ngày 02/12. Phiên HKD – Marketing.
Nguồn: connector Dữ liệu HKD, công cụ `don_nho` (số theo từng đơn). Theo tinh_trang_du_lieu, dữ liệu don_nho_50k cập nhật 12:11 ngày 03/12 và không có sự cố đang mở.
Kỳ số: đơn THÀNH CÔNG giao từ 03/11 đến 02/12 (30 ngày theo ngày giao). Quảng cáo lấy kỳ 01–25/11 (NDG 01–19/11).
Quy ước: **[SỐ]** = lấy từ công cụ. **[ƯỚC]** = em tự tính. **[GIẢ THUYẾT]** = cần thử 7–10 ngày.

## 1. Kết luận chính
1. **Đơn nhỏ nhiều hơn mình nghĩ.** [SỐ] 30 ngày có **7.689 đơn thành công dưới 50k**: NDG 4.240, MBMT 2.226, SPP 1.223. Tổng doanh thu nhóm này 230,9 triệu, phí sàn 87,1 triệu.
   [ƯỚC] Số này bằng khoảng 40% số đơn nhưng chỉ khoảng 10% doanh thu của 3 shop.
2. **Đính chính:** con số "715 đơn, phí 61–63%" ở bản 1 là sai định nghĩa. Đó là trung bình không trọng số của 716 đơn phí tệ nhất (5% đơn có phí cao nhất), không phải đơn nhỏ nói chung.
   Phí đúng của đơn nhỏ [SỐ]: NDG 37,5%, MBMT 40,4%, SPP 35,2%. Đơn thường của shop chịu khoảng 31–33%.
3. **MBMT: gần một nửa số đơn nhỏ đến từ bài Ca đong (29194147850).** [SỐ] Ca đong 50/100/250/500 và phễu 100ml chiếm khoảng 1.000 / 2.226 đơn nhỏ của shop. Ca đong 50ml và 100ml bị phí sàn ăn khoảng 49–50% doanh thu. Phần lớn đơn chỉ có đúng 1 mã đó.
4. **Ca đong 50ml gần như không có lãi; khi đơn đến từ quảng cáo thì lỗ.** [ƯỚC] Đơn nhỏ 50ml trung bình 12.160đ. Sau phí sàn, giá vốn và carton còn khoảng 1.200đ/đơn (biên 9,8%). Nếu đơn đến từ quảng cáo (tốn khoảng 19% doanh thu) thì lỗ khoảng 1.100đ/đơn.
5. **NDG: đơn nhỏ chủ yếu là hộp mica 3 chi tiết mua lẻ 1 cái.** [SỐ] Khoảng 796 đơn. Đây là hàng chủ lực, phí chỉ 31–37%, nên vẫn lãi khoảng 4.700–10.800đ/đơn [ƯỚC]. Nên giữ.
   Nhóm đáng xử lý là **nĩa nhựa, hộp giấy 4 ngăn, cốc cupcake, men 100g**: phí 39–45%, biên chỉ 16–23%.
6. **SPP ít vấn đề.** Đơn nhỏ chủ yếu là túi rác (phí 30%) và hũ xốt 2oz/4oz (37–40%). Giá trị trung bình 38,7k/đơn.

## 2. Số theo shop [SỐ]
| Shop | Đơn < 50k | Doanh thu | Phí sàn | Tỷ lệ phí | Giá trị TB/đơn |
|---|---|---|---|---|---|
| NDG | 4.240 | 126,3 tr | 47,3 tr | 37,5% | 29.786 |
| MBMT | 2.226 | 57,3 tr | 23,1 tr | 40,4% | 25.733 |
| SPP | 1.223 | 47,3 tr | 16,7 tr | 35,2% | 38.701 |
Tỷ lệ phí ở đây có trọng số: tổng phí ÷ tổng doanh thu.

## 3. Mã tạo nhiều đơn nhỏ nhất và lãi thật [SỐ + ƯỚC]
Lãi/đơn = doanh thu − phí sàn − giá vốn − carton 532đ. Giá vốn là giá nhập gần nhất, tính từ ban_hang_theo_ma [ƯỚC]. Carton 532đ là bình quân OPEX tháng 11 do ERP cung cấp [ƯỚC]. Số dưới đây chưa trừ quảng cáo.

### 3.1 MBMT
| Mã | Đơn nhỏ | DT/đơn | Phí sàn % | Giá vốn % | Lãi/đơn | Biên |
|---|---|---|---|---|---|---|
| PC-CD50-KN (Ca đong 50ml) | 325 | 12.160 | 49,8% | 36,1% | ~1.200 | **9,8%** |
| PC-CD100-KN (Ca đong 100ml) | 322 | 13.402 | 48,6% | 22,1% | ~3.400 | 25,4% |
| PC-CD250-KN (Ca đong 250ml) | 178 | 20.376 | 41,9% | 24,8% | ~6.300 | 30,7% |
| PC-100ml (Phễu đong) | 95 | 14.779 | 46,0% | 26,2% | ~3.600 | 24,2% |
| PC-CD500-KN (Ca đong 500ml) | 87 | 25.000 | 40,0% | 20,0% | ~9.500 | 37,9% |
| XY150G (hộp oval) | 82 | 32.780 | 38,2% | 33,6% | ~8.700 | 26,7% |
| HM-VL20x20 (hộp vali) | 68 | 23.801 | 36,4% | 38,0% | ~5.600 | 23,4% |
| HGK-NM-4 / -6 / QX-1 (hộp giấy nhỏ) | 47 / 52 / 25 | 12–13k | 48–51% | chưa tính | — | — |

Quảng cáo: camp Ca đong chạy ROAS trực tiếp 5,27, tức tốn khoảng 19% doanh thu. Với đơn đến từ quảng cáo [ƯỚC]:
- 50ml: lỗ khoảng 1.100đ/đơn.
- 100ml: lãi khoảng 850đ/đơn.
- 250ml: lãi khoảng 2.400đ/đơn.
- 500ml: lãi khoảng 4.700đ/đơn.

Giá vốn Ca đong 50ml đã được ERP xác nhận đúng theo phiếu nhập: 3.430đ/cái, mua từ NCC Trúc Vân. Ca đong 100ml giá 2.400đ, mua từ NCC Tuấn Phát. **Anh cần xem lại giá NCC Trúc Vân**: có thể khác đơn vị tính, hoặc giá nhập đang cao. Hệ thống không kiểm được điểm này.

### 3.2 NDG
| Mã | Đơn nhỏ | DT/đơn | Phí sàn % | Lãi/đơn | Biên |
|---|---|---|---|---|---|
| Hộp mica 3CT (9 size, cộng lại) | ~796 | 23–44k | 31–37% | ~4.700–10.800 | 20–29% |
| CK-CN (lốc 50 cốc cupcake nhỏ) | 170 | 24.921 | 40,1% | ~5.100 | 20,6% |
| HM-VL20x20 (hộp vali) | 156 | 26.732 | 40,0% | ~6.500 | 24,4% |
| DC-LB28 (cây lăn bột) | 134 | 22.305 | 41,9% | ~5.000 | 22,3% |
| XY583 (hộp nhựa tròn) | 114 | 25.543 | 40,7% | ~6.100 | 23,9% |
| CK-CT (lốc 50 cốc cupcake to) | 92 | 29.413 | 38,4% | ~4.900 | **16,7%** |
| DNN-H / DNN-TS / DNN-XPAS (nĩa 50 cái) | 92 / 85 / 67 | 16–19k | 43–45% | ~2.900–4.100 | 18–22% |
| HGK-4N (hộp giấy 4 ngăn) | 91 | 18.022 | 44,2% | ~4.200 | 23,4% |
| NL-5GMAURI / NL-SAFD100 (men) | 74 / 70 | 34k / 28k | 37–39% | ~7.000 / ~4.500 | 20,7% / **16,2%** |
| NE-15cm-B (nến) | 51 | 10.669 | 53,7% | chưa tính | — |
| NE-016 / NE-020 (nến số) | 59 / 59 | 5,6–6,2k (dòng) | 53% | — | 50 / 59 đơn có kèm hàng khác: đây là hàng mua kèm, tốt |

Quảng cáo NDG: camp nhóm Mica3CT chạy ROAS trực tiếp 11 (tốn khoảng 9% doanh thu). Đơn mica lẻ sau quảng cáo vẫn lãi [ƯỚC].
Khoảng 12% số dòng đơn nhỏ của NDG chưa ghép được với bài Shopee, nên số theo bài của NDG có thể thiếu.

### 3.3 SPP
| Mã | Đơn nhỏ | DT/đơn | Phí sàn % |
|---|---|---|---|
| Túi rác EIG (4 size) | 268 | ~41k | 30,4% |
| 2Oz / 4OZ (hũ xốt) | 69 / 68 | 27k / 37k | 40,2% / 37,2% |
| FLAN2-VP | 59 | 39.449 | 36,0% |
| HSC-S120 (hũ sữa chua) | 90 | ~48k | 34,5% |
| Bình 3 vòi (3 size) | 121 | 27–32k | 38,6–40,6% |
| Ống hút (nhiều mã) | >150 | 43–49k | 35–36% |

## 4. Đề xuất (anh quyết)
| Nhóm | Đề xuất | Loại | Cách đo |
|---|---|---|---|
| **Ca đong 50ml (MBMT)** | Khi nhập lại: **bỏ phân loại lẻ 1 cái**, bán lốc 3 (khoảng 29–32k) hoặc set 50+100ml. Đồng thời xem lại giá NCC Trúc Vân. | GIẢ THUYẾT, thử 10 ngày | Biên đơn nhỏ ≥ 25% |
| **Ca đong 100ml + phễu 100ml** | Thêm phân loại lốc 2 hoặc set với ca 250ml. Có thể tăng giá lẻ thêm 2–3k. Hiện phí ăn 46–49%. | GIẢ THUYẾT | Phí sàn của mã ≤ 40% |
| **Bài Ca đong (cả bài)** | Thêm phân loại "Bộ 4 ca" với giá lớn hơn 70k. Thêm mua kèm deal sốc với bình siro hoặc bình sữa đặc. | GIẢ THUYẾT | AOV trực tiếp của camp từ 26k lên ≥ 35k |
| **Camp Ca đong** | Không tăng ngân sách khi 50ml còn bán lẻ. Đổi phân loại trước, mỗi lần 1 thay đổi. | Quy tắc đã chốt | ROAS trực tiếp theo tuần |
| **Hộp giấy nhỏ MBMT (HGK-NM-4/6, QX-1, khoảng 12–13k/đơn, phí khoảng 50%)** | Đặt số lượng tối thiểu theo phân loại, ví dụ lốc 5 hoặc 10 cái. Em cần xem giá vốn trước khi chốt mức. | GIẢ THUYẾT | Phí sàn ≤ 40% |
| **NDG hộp mica 3CT lẻ** | **Giữ.** Đây là hàng chủ lực và vẫn lãi. Có thể thêm mua kèm (ruy băng, giấy rơm, thiệp) để tăng giá trị đơn. | GIẢ THUYẾT nhẹ | AOV đơn mica |
| **NDG nĩa, cupcake, men 100g, hộp 4 ngăn** | Phân loại x2 (ví dụ 2 lốc nĩa 50 cái) với giá tốt hơn mua lẻ. Gắn "mua kèm deal sốc" vào hộp mica và hộp kraft. | GIẢ THUYẾT | Phí sàn của mã ≤ 38%, biên ≥ 22% |
| **NDG nến, phụ kiện Tết lỗ (NE-B, TET-B, TET-002, NE-15cm-B)** | Không bán lẻ 1 món. Bán combo với hộp bánh hoặc lốc 3. Không chạy quảng cáo. Nên làm trước 15/12. | GIẢ THUYẾT | Hết cảnh báo loại 17 |
| **NDG nến số NE-016, NE-020** | Giữ. Hơn 80% đơn có kèm hàng khác. | SỐ | — |
| **SPP** | Giữ nguyên. Theo dõi hũ xốt 2oz (phí 40%). | — | — |
| **Đơn tối thiểu toàn shop** | Em không chắc Shopee có cho người bán cài đặt chặn đơn dưới X đồng. Cách làm thay: không để phân loại nào giá dưới khoảng 20k khi biên < 25%. | Cần kiểm | — |

Quy tắc đề xuất (GIẢ THUYẾT, chưa thành luật): **phân loại có biên đơn nhỏ < 15% (sau phí, giá vốn, carton) thì không bán lẻ 1 cái và không chạy quảng cáo.**

## 5. Giới hạn của số
- Giá vốn là giá nhập gần nhất. Carton là bình quân (532đ/đơn). Quảng cáo không tách được theo phân loại.
- "Đơn nhỏ" tính theo doanh thu đơn trên Nhanh, đơn thành công, theo ngày giao.
- NDG còn khoảng 12% dòng chưa ghép được với bài Shopee. MBMT khoảng 5%.
