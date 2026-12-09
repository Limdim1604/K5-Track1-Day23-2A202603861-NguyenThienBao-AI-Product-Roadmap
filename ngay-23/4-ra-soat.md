# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Hoàn thành bộ đề ≥ 500 ca (độ khớp 2 QA ≥ 92%), báo cáo phút duyệt thật (≤ 4,5 phút/lần), tỷ lệ sửa/bỏ trên 4 NV pilot < 20% và 0đ hoàn sai | Mở rộng pilot từ 4 lên 10 NV CSKH; nếu bộ đề chưa đủ 500 ca hoặc sửa/bỏ ≥ 20% thì giữ nguyên 4 NV để sửa prompt và luật | Trưởng nhóm Sản phẩm và Trưởng nhóm CSKH |
| Ngày 60 | Đóng ≤ 24h không mở lại 7 ngày ≥ 85%, sửa/bỏ < 15%, chi phí biến đổi ≤ 3.500 đ/việc, 0đ hoàn sai/lộ PII trên ≥ 500 ca, Pháp chế đã ký hồ sơ Điều 9 & NĐ 356/2025 | Ký đạt cổng lên Mức 1 (50% duyệt) cho 20 NV CSKH; nếu chưa đạt bất kỳ ngưỡng nào thì giữ Mức 0 và gia hạn sửa lỗi 30 ngày | Trưởng nhóm Sản phẩm, Trưởng nhóm CSKH và Pháp chế |
| Ngày 90 | Kết quả vận hành Mức 1: đóng ≤ 24h ≥ 85%, chi phí biến đổi ≤ 4.500 đ/việc (không vượt 8.000 đ/việc 2 tuần liên tiếp), đối soát 100 đơn/tuần đạt 0đ hoàn sai; xem lại tiến độ số hóa SLA `doi_tac` | Đi tiếp sang tầng Tiếp theo (bật khóa `idempotency`, mở rộng `hang_nang`, hướng tới Mức 2); sửa lỗi cục bộ nếu biên chưa đạt; đổi hướng hoặc dừng/lùi Mức 0 nếu vi phạm điều kiện dừng | Giám đốc Vận hành và Trưởng nhóm Sản phẩm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại toàn bộ bộ đề ≥ 500 ca (yêu cầu `pass_rate` ≥ 98%, 0đ hoàn sai, 0 lộ PII) và tính lại chi phí token/việc (so với nền 205 đ/yc ở Day 13) | Chuyển sang mô hình mới nếu chất lượng ≥ bản cũ và chi phí không tăng > 10%; giữ mô hình dự phòng nếu không đạt cổng | Trưởng nhóm Kỹ thuật AI và Trưởng nhóm Sản phẩm |
| Giá mô hình thay đổi | Tính lại bảng C chi phí mỗi việc và biên lợi nhuận ở Mức 1–2 (ngưỡng cảnh báo khi chi phí mô hình tăng > 30% làm biên ròng Mức 2 tụt xuống < 65%, hoặc giảm > 30%) | Nếu giá tăng mạnh: tối ưu độ dài prompt/routing sang mô hình nhỏ hơn cho ca đơn giản; nếu giá giảm mạnh: đẩy nhanh mở rộng `hang_nang` | Trưởng nhóm Sản phẩm và Kế toán quản trị |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | So sánh chi phí biến đổi và tỷ lệ đúng trên bộ đề 500 ca của LogiX-VN (đặc biệt với nhóm việc chung như tóm tắt/giọng điệu có rủi ro bị nuốt 0,9) | Chuyển các tính năng phổ thông sang Mua để giảm công bảo trì; dồn nguồn lực vào phần lõi gắn dữ liệu vận đơn 12 depot và sổ cái hoàn phí riêng | Trưởng nhóm Sản phẩm và Giám đốc Vận hành |
| Quy định mới hoặc hạn tuân thủ | Rà soát danh mục kiểm toán theo Luật AI VN (Điều 9, 11) và NĐ 356/2025 về DLCN (yêu cầu 100% phiên có nhãn AI, lưu vết đồng ý và 0 lộ PII) | Bổ sung biện pháp kiểm soát kỹ thuật và cập nhật hạn tuân thủ thành mốc cứng ở tầng Bây giờ; tạm dừng tăng mức tự động nếu chưa đủ bằng chứng tuân thủ | Bộ phận Pháp chế và Giám đốc Vận hành |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Chi phí biến đổi phình to vượt 8.000 đ/việc do CSKH phải sửa/bỏ nháp quá nhiều (> 20%) hoặc xảy ra lỗi hoàn sai/lộ PII khi mở rộng từ 4 lên 20 NV, khiến dự án lỗ so với xử lý thủ công và mất niềm tin nội bộ | Điều kiện dừng | Dòng 8 (Điều kiện dừng), tầng Bây giờ trong `3-lo-trinh-ba-tang.md`: kích hoạt lùi về Mức 0 trong ≤ 60 phút và dừng mở rộng đội CSKH |
| 2 | Thiếu hồ sơ phân loại rủi ro (Luật AI VN Điều 9), thiếu lưu vết đồng ý DLCN (NĐ 356/2025) hoặc bộ đề kiểm thử quá nhỏ (mới 140 trials ở Day 09) làm lọt lỗi ngoại biên, khiến dự án bị chặn trước khi kịp lên Mức 2 | Việc tầng Bây giờ | Dòng 1 và dòng 6, tầng Bây giờ trong `3-lo-trinh-ba-tang.md`: đưa Việc 2 (bộ đề 500 ca thật, xong ngày 30) và Việc 3 (hồ sơ tuân thủ & đồng ý DLCN, xong ngày 45) vào cam kết ưu tiên |
| 3 | Nhà cung cấp mô hình nền ngừng phiên bản đang chạy, tăng giá API đột biến hoặc quy định pháp lý mới về AI/DLCN siết chặt làm phá vỡ biên lợi nhuận dự kiến | Rủi ro theo dõi | Bảng A (dòng 4, 5 và 7 — rà soát theo sự kiện) trong `4-ra-soat.md`: quy định chạy lại bộ đề 500 ca, tính lại biên lợi nhuận và đặt hạn tuân thủ thành mốc cứng |
