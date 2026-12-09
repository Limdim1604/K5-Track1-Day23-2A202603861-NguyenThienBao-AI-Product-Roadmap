# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Đề xuất triển khai LogiX-VN Mức 1 cho 20 CSKH xử lý hoàn phí đơn nội địa: đạt đóng ≤ 24h không mở lại ≥ 85%, 0đ hoàn sai, chi phí biến đổi ≤ 3.500 đ/việc (so với 12.000 đ thủ công); chốt quyết định lên Mức 2 vào ngày 90. |
| 2. Ba việc chính | Bây giờ: pilot đơn nội địa lên Mức 1 (50% duyệt), bộ đề 500 ca và hồ sơ tuân thủ Luật AI/DLCN. Tiếp theo: khóa chống hoàn trùng, mở rộng đơn hàng nặng, lên Mức 2 (15% duyệt). Sau này: lên Mức 3 (5% duyệt) và xét đơn đối tác khi đủ điều kiện. |
| 3. Cần gì | Nhân sự: 4→20 CSKH pilot, 2 QA gắn nhãn 500 ca và đối soát 100 đơn/tuần, Pháp chế duyệt hồ sơ Điều 9/NĐ 356/2025. Ngân sách: cố định 40 triệu đ/tháng cộng biến đổi 4.275 đ/việc ở Mức 1 (so với 12.000 đ thủ công). Dữ liệu: API vận đơn 12 depot. |
| 4. Rủi ro lớn nhất | Tỷ lệ sửa/bỏ tăng cao kéo chi phí biến đổi vượt 8.000 đ/việc hoặc phát sinh hoàn sai/lộ PII khi mở rộng 20 CSKH. Kiểm chứng sớm: đo phút duyệt thật và chấm bộ đề 500 ca trước ngày 30, đối soát 100 đơn/tuần; vi phạm thì lùi về Mức 0 trong ≤ 60 phút. |
| 5. Khi nào xem lại | Định kỳ ngày 30 (bộ đề 500 ca, mở 10 NV), ngày 60 (ký cổng Mức 1 cho 20 NV) và ngày 90 (quyết định lên Mức 2, mở hàng nặng hoặc dừng). Rà soát đột xuất khi có mô hình mới, đổi giá API, đối thủ ra tính năng hoặc luật mới. |

## B · Slide

- Link hoặc file slide: [ngay-23/slide-lanh-dao.pdf](slide-lanh-dao.pdf)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Với tầng **Bây giờ**, chúng tôi cam kết giao cổng Mức 1 cho 10–20 CSKH vào **ngày 60** (xong bộ đề 500 ca ngày 30, hồ sơ tuân thủ ngày 45) và hoàn tất đánh giá pilot vào ngày 90. Với tầng **Tiếp theo** (khóa `idempotency`, `hang_nang`, Mức 2), chúng tôi cam kết **ngày ra quyết định là ngày 90** dựa trên số liệu Mức 1, chưa hứa ngày giao cố định. Với tầng **Sau này** (Mức 3 và `doi_tac`), không hứa ngày mà chỉ mở khi đạt đủ điều kiện cổng ≥ 3.000 ca không lỗi nghiêm trọng và số hóa xong SLA đối tác. |
| Nếu sai thì sao? | Chúng tôi khóa rủi ro bằng điều kiện dừng đo được: nếu vào ngày 90 tỷ lệ đóng ≤ 24h < 80%, hoặc sửa/bỏ > 20%, hoặc chi phí biến đổi > 8.000 đ/việc trong 2 tuần liên tiếp, hoặc có > 0đ hoàn sai/lộ PII, hệ thống sẽ **lùi ngay về Mức 0 trong ≤ 60 phút** và dừng mở rộng. Nhờ đối soát 100 đơn/tuần và rà soát sớm tại ngày 30–60, mức lỗ tối đa trong giai đoạn pilot 3 tháng được giới hạn trong chi phí cố định 40 triệu đ/tháng (tối đa 120 triệu đ nếu chạy trọn 3 tháng) và không phát sinh thất thoát hoàn tiền sai cho khách. |
