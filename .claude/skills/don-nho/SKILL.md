---
name: don-nho
description: Phân tích đơn Shopee nhỏ (< 50.000đ) của 3 shop - mã nào tạo đơn nhỏ, lãi thật sau phí/giá vốn/carton/QC, đề xuất lốc/combo/giá. Dùng khi chủ shop hoặc Điều phối hỏi về đơn nhỏ, phí sàn ăn doanh thu, hoặc cần so trước/sau khi đổi phân loại.
---

# Đơn nhỏ < 50k

## Khi nào dùng
- Hỏi "đơn nhỏ", "phí sàn ăn bao nhiêu", "mã nào bán lẻ lỗ", hoặc kiểm tra 10 ngày sau khi đổi phân loại/lốc/combo.

## Bước làm
1. `tinh_trang_du_lieu` → ghi giờ cập nhật dataset `don_nho_50k`.
2. `don_nho kieu=tom_tat` → số đơn, doanh thu, phí, tỷ lệ phí CÓ TRỌNG SỐ theo shop.
3. `don_nho kieu=theo_ma shop=<shop>` cho từng shop. Kết quả dài → bị lưu file; đọc bằng python (key `ma`), gộp theo `ma_nhanh` (cộng cả dòng item_id '?').
4. Giá vốn: `ban_hang_theo_ma` 30 ngày, đơn giá = cogs / qty (cùng đơn vị với `sl`). Carton: 532đ/đơn (bình quân T11, ước tính).
5. Lãi/đơn = (doanh_thu − phi − sl×đơn giá − 532×so_don) / so_don. Biên = lãi / doanh thu.
6. Quảng cáo: `quang_cao` → ROAS trực tiếp camp của bài; chi phí QC ≈ 1/ROAS × doanh thu. Không tách được theo phân loại → ghi ƯỚC.
7. Phân nhóm: biên < 15% → bỏ bán lẻ / lốc / tăng giá, không QC; 15–22% → mua kèm, phân loại x2; ≥ 22% hoặc hàng chủ lực → giữ.
8. Báo cáo: file `output/`, Lark docx (scratchpad script tạo doc + blocks), chuyển chủ sở hữu (`transfer_owner`, member_id CHU_SHOP).

## Kiểm tra kết quả
- Tổng so_don theo mã ≥ số đơn tom_tat (một đơn nhiều mã) — đúng là thế, đừng cộng làm số đơn.
- Không dùng "61–63%" (đó là 716 đơn phí tệ nhất, không trọng số).
- Ghi rõ SỐ / ƯỚC / GIẢ THUYẾT; quyết định giá là của chủ shop.
