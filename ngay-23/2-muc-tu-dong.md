# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

*Việc chính được thiết kế 4 mức tự động:* **Việc 1 — Trợ lý AI xử lý yêu cầu hoàn phí giao hàng trễ/hỏng (`noi_dia`, mở rộng sang `hang_nang`).**

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Tra cứu vận đơn, đối chiếu quy định trễ/hỏng và soạn sẵn nháp quyết định hoàn phí cho 1 `order_id` | Nhân viên CSKH đọc toàn bộ nháp, kiểm chứng bằng chứng vận đơn, sửa nội dung và tự bấm phê duyệt mọi yêu cầu | Không cần: điểm xuất phát | Dữ liệu: API vận đơn 12 depot và Eval v2 140 trials (Day 09). Hạ tầng: guard chặn 3 trường PII (`phone`, `street`, `customer_note`) từ Day 10 và nhật ký từng lượt. Tuân thủ: thông báo người dùng đang tương tác với AI (Luật AI VN Điều 11). Con người: 4 NV CSKH chạy thử và quy trình rollback ≤ 60 phút. | 100% | Nhân viên CSKH (4 NV pilot) |
| Mức 1 · Hỗ trợ có duyệt | Tự động xử lý và đóng các đơn `noi_dia` giá trị thấp, bằng chứng rõ ràng đã qua cổng; đẩy toàn bộ ca ngoại biên vào hàng chờ duyệt | Nhân viên CSKH duyệt toàn bộ ca AI không chắc, ca giá trị cao và QA đối soát ngẫu nhiên 100 đơn/tuần | Đóng ≤ 24h không mở lại 7 ngày ≥ 85% và tỷ lệ sửa/bỏ < 15% trên ≥ 500 ca; 0đ hoàn sai, 0 lỗi hãng oan và 0 lộ PII trên ≥ 500 ca (chứng minh lỗi nghiêm trọng < 0,6% theo Quy tắc ba). Trưởng nhóm Sản phẩm và Trưởng nhóm CSKH xác nhận | Dữ liệu: bộ đề chuẩn ≥ 500 ca thật (độ khớp 2 QA ≥ 92%) và số đo phút duyệt thật. Hạ tầng: hàng chờ ưu tiên cho CSKH, bảng giám sát chi phí biến đổi và nút lùi về Mức 0 ≤ 60 phút. Tuân thủ: lưu vết đồng ý xử lý DLCN (NĐ 356/2025) và nhãn AI trên 100% phiên. Con người: mở rộng 10 → 20 NV CSKH, phân công QA đối soát 100 đơn/tuần. | 50% | Nhân viên CSKH (10–20 NV) và QA đối soát |
| Mức 2 · Tự động một phần | Tự động ra quyết định và kích hoạt hoàn phí cho phần lớn đơn `noi_dia` và `hang_nang` đủ điều kiện; tự chuyển người khi độ tin cậy thấp hoặc vượt hạn mức | Tổ CSKH chuyên trách chỉ xử lý ca chuyển lên; QA kiểm tra ngẫu nhiên và rà soát ca mồi sai để chống thiên lệch tự động | Đóng ≤ 24h không mở lại 7 ngày ≥ 88%, tỷ lệ sửa/bỏ < 10%, mở lại 7 ngày < 3% và điểm CSAT khảo sát sau đóng đơn ≥ 4,5/5 trên ≥ 1.000 ca; 0đ hoàn sai, 0đ hoàn trùng và 0 lộ PII trên ≥ 1.000 ca (chứng minh lỗi nghiêm trọng < 0,3% theo Quy tắc ba). Giám đốc Vận hành, Trưởng nhóm Sản phẩm và Pháp chế xác nhận | Dữ liệu: bộ đề ≥ 1.000 ca gồm cả `hang_nang` và biên bản đồng kiểm. Hạ tầng: khóa chống hoàn trùng (`idempotency`) theo `order_id`, đối soát sổ cái tự động hàng ngày và cảnh báo trôi mô hình. Tuân thủ: hoàn tất hồ sơ phân loại rủi ro Luật AI VN Điều 9 được Pháp chế ký duyệt. Con người: đội trực ca chuyển lên, quy trình cài ca mồi sai và luân phiên giữ kỹ năng CSKH. | 15% | Tổ CSKH xử lý ngoại lệ và QA kiểm tra ngẫu nhiên |
| Mức 3 · Tự động có giám sát | Xử lý trọn quy trình hoàn phí trong toàn phạm vi `noi_dia` và `hang_nang`, tự động đối chiếu sổ cái và phát cảnh báo bất thường | Trưởng ca Vận hành và Kế toán giám sát bảng số liệu thời gian thực, kiểm tra mẫu ngẫu nhiên 5% và xử lý sự cố/ngoại lệ | Đóng ≤ 24h không mở lại 7 ngày ≥ 92% và tỷ lệ mở lại 7 ngày < 1,5% trên ≥ 3.000 ca; 0đ hoàn sai, 0đ hoàn trùng và 0 lộ PII trên ≥ 3.000 ca (chứng minh lỗi rất nghiêm trọng < 0,1% theo Quy tắc ba); tỷ lệ CSKH bắt đúng ca mồi sai ≥ 90%. Giám đốc Vận hành và Giám đốc Tài chính xác nhận | Dữ liệu: bộ đề hồi quy tự cập nhật hàng tháng theo 12 depot. Hạ tầng: hệ thống tự ngắt (circuit breaker) khi chi phí hoặc tỷ lệ hoàn bất thường, audit trail đầy đủ cho kiểm toán. Tuân thủ: kiểm toán định kỳ tuân thủ Luật AI VN và NĐ 356/2025. Con người: trực ứng cứu sự cố 24/7 có quyền dừng hệ thống ngay lập tức và duy trì diễn tập xử lý thủ công. | 5% | Trưởng ca Vận hành CSKH và Kế toán kiểm mẫu |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 205
- Chi phí hạ tầng, công cụ khác mỗi việc: 70
- Số phút mỗi lần duyệt: 4
- Chi phí một giờ của người duyệt: 120.000
- Doanh thu hoặc giá trị mỗi việc: 12.000
- Nguồn các số trên: [Day 13 · LaunchEconomics](https://github.com/Limdim1604/K5-L3B-DAY13-369-LaunchEconomics) — chi phí token 205 đ/yc, tool 70 đ/yc (tổng 274,65 đ/yc); đơn giá nhân sự CSKH 2.000 đ/phút = 120.000 đ/giờ; giá trị tiết kiệm mỗi việc = chi phí xử lý thủ công 12.000 đ/việc (6 phút × 2.000 đ/phút); số phút mỗi lần duyệt 4 phút (ước lượng của nhóm cho thao tác rà soát nháp AI, sẽ bấm giờ đo lại trên ≥ 300 lượt ở Việc 2). Chi phí cố định 40 triệu đ/tháng (từ Day 13) được phân tích riêng ở phần kết luận.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 8.275 | 31% |
| Mức 1 | 50% | 4.275 | 64% |
| Mức 2 | 15% | 1.475 | 88% |
| Mức 3 | 5% | 675 | 94% |

- Kết luận từ bảng C: Biên chi phí biến đổi vượt ngưỡng 60% ngay từ Mức 1 (64%, chi phí 4.275 đ/việc so với giá trị thủ công 12.000 đ/việc), nhưng nếu cộng thêm chi phí cố định 40 triệu đ/tháng từ Day 13 (phân bổ ~889–1.185 đ/việc ở quy mô 33.750–45.000 yc/tháng) thì biên ròng Mức 1 chỉ đạt khoảng 54–57%. Do đó Mức 0 (biên 31%) và Mức 1 chỉ nên chạy ngắn hạn để gom đủ cỡ mẫu qua cổng; **Mức 2** (15% duyệt, chi phí biến đổi 1.475 đ/việc, biên 88% trước cố định và ~78% sau cố định) mới là đích vận hành chủ lực để tạo biên ròng bền vững ≥ 60% trước khi cân nhắc Mức 3 (biên 94%).
