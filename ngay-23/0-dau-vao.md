# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Có | [Day 13 · LaunchEconomics](https://github.com/Limdim1604/K5-L3B-DAY13-369-LaunchEconomics) — Token 205 đ + tool 70 đ = 274,65 đ/yc; chi phí biến đổi TB 4.471,97 đ/việc (`noi_dia` 2.695,64 đ, `hang_nang` 8.220,73 đ, `quoc_te` 22.515,17 đ); thủ công 12.000 đ/việc (6 phút × 2.000 đ/phút); cố định 40 triệu đ/tháng; dừng nếu biến đổi > 8.000 đ/việc 2 tuần liên tiếp | Dùng cho mục B và bảng C ở NV3, dòng Căn cứ kinh tế và Điều kiện dừng ở NV4, và tính Tác động ở NV2 |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [Day 09 · PRD v1.1](https://github.com/duyhale95/K5-L3B-DAY09-HaLeDuy-2A202603851-EvaluationandFailureAnalysis) — phạm vi pilot 1 `order_id`, mô tả quy trình hoàn phí giao trễ/hỏng và 9 failure modes thực tế | Dùng để tách danh sách việc và viết giả thuyết ở NV1, tránh sót lỗi nghiệp vụ |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [Day 10 · Gate 1](https://github.com/duyhale95/K5-L3B-DAY10-369-PoCtoPilotGate1) (`pass_rate = 1,0` / 110 trials, 0đ hoàn sai, 0 lỗi hãng oan, 0 lộ PII; chặn `phone`, `street`, `customer_note`) & [Day 13 · Pilot 1.200 yc](https://github.com/Limdim1604/K5-L3B-DAY13-369-LaunchEconomics) (đóng ≤24h không mở lại 7 ngày: 82,83%, mở lại 4,25%, sửa/bỏ 27,12%) | Dùng làm cơ sở cho cổng đánh giá ở NV3, chấm Tự tin và Sẵn sàng đánh giá ở NV2 |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | [Day 09 · Eval set v2](https://github.com/duyhale95/K5-L3B-DAY09-HaLeDuy-2A202603851-EvaluationandFailureAnalysis) (28 items × 5 seeds = 140 trials, `pass_rate = 0,9786`, `pass_hat_5 = 0,8929`) & [Day 10 · Gate 1](https://github.com/duyhale95/K5-L3B-DAY10-369-PoCtoPilotGate1) (110 trials) | Dùng cho cổng đánh giá NV3; tuy nhiên cỡ mẫu mới 140 trials nên cần thêm việc mở rộng lên ≥ 500 ca thật ở NV1 để đạt độ tin cậy cổng Mức 1–2 |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Mới có guard kỹ thuật chặn 3 trường PII (`phone`, `street`, `customer_note`) ở Day 10; chưa có hồ sơ phân loại rủi ro theo Luật AI VN Điều 9, thông báo người dùng Điều 11 và biểu mẫu đồng ý xử lý DLCN theo NĐ 356/2025 | Việc cần làm (đưa vào NV1 & tầng Bây giờ): lập hồ sơ phân loại rủi ro, gắn thông báo tương tác AI và hoàn thiện luồng đồng ý DLCN trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Có | [Day 13 · Pilot Plan](https://github.com/Limdim1604/K5-L3B-DAY13-369-LaunchEconomics) — rollout 4 → 10 → 20 NV, đối soát 100 đơn/tuần, rollback ≤ 60 phút, ngưỡng dừng chi phí biến đổi > 8.000 đ/việc 2 tuần liên tiếp | Dùng để thiết lập lịch rà soát 30/60/90 ngày, rà soát theo sự kiện và kế hoạch lùi mức ở NV4 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số yêu cầu hoàn phí giao hàng trễ/hỏng của khách hàng được xử lý đúng quy định trong vòng 24 giờ và không bị mở lại trong 7 ngày, tính theo mỗi tuần (đơn vị: yêu cầu/tuần; chu kỳ đo: hàng tuần).
- Chỉ số đầu vào 1: Tỷ lệ yêu cầu AI xử lý đạt tiêu chuẩn đóng ≤ 24h không mở lại trong 7 ngày (mục tiêu ≥ 85%, nền chạy thử Day 13 là 82,83%).
- Chỉ số đầu vào 2: Tỷ lệ nhân viên CSKH phải sửa hoặc bỏ nháp AI đề xuất (mục tiêu giảm từ 27,12% ở Day 13 xuống < 15% cho nhóm `noi_dia`).
- Chỉ số đầu vào 3: Chi phí biến đổi trung bình mỗi yêu cầu hoàn phí (mục tiêu < 4.500 đ/việc ở Mức 1 và < 2.000 đ/việc ở Mức 2, so với 12.000 đ/việc xử lý thủ công).
