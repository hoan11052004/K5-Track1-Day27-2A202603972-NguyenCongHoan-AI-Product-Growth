# Trạm 3 · Ngưỡng

Nguồn đầu vào: [Khối 1 · Keeply](../docs/02-bon-de.md). Giá 99.000đ/tháng, CAC quảng cáo 420.000đ/người mua, AI bình quân 28.000đ/người trả phí, 85.000đ/người dùng nặng và 2.500đ/người miễn phí. Mục tiêu hoàn vốn ≤6 tháng và LTV/CAC ≥3. Bảng được chốt trên máy trước khi đọc Khối 2.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân tuần 1 | ≥36% | 30% đến <36% | <30% | TỰ TÍNH: xem phép tính L1 | Với phễu quảng cáo giả định bên dưới, tỷ lệ quay lại này phân biệt kịch bản còn một tháng dự phòng với kịch bản tiêu hết thời gian hoàn vốn. |
| L2 | Kích hoạt 7 ngày | ≥54% | 45% đến <54% | <45% | TỰ TÍNH: xem phép tính L2 | Đủ người tạo biên bản đầu tiên mới có đủ khách quay lại và chuyển trả phí để bù chi phí thu hút. |
| O1 | Chi phí AI nhóm dùng nặng | ≤85.000đ | >85.000 đến 95.000đ | >95.000đ | TỰ TÍNH: xem phép tính O1 | Khi 90% còn lại giữ nguyên mức dùng, nhóm nặng có thể tiêu hết phần dư 1.000đ của cả danh mục. |
| O2 | Chi phí AI mỗi người trả phí | ≤28.000đ | >28.000 đến 29.000đ | >29.000đ | TỰ TÍNH: xem phép tính O2 | Vàng cao hơn mức gốc của đề nhưng vẫn còn hoàn vốn trong sáu tháng. |
| O3 | Chuyển miễn phí sang trả phí 30 ngày | ≥1,78% | 1,48% đến <1,78% | <1,48% | TỰ TÍNH: xem phép tính O3 | Với cùng giá mua một đăng ký, chuyển đổi thấp làm CAC mỗi người trả tiền tăng. |
| G1 | Churn trả phí tháng | ≤4,22% | >4,22% đến 5,63% | >5,63% | TỰ TÍNH: xem phép tính G1 | Xanh dự phòng một CAC trong LTV, đỏ khi không còn đạt sàn LTV/CAC của công ty. |
| G2 | Hoàn vốn CAC quảng cáo | ≤5 tháng | >5 đến 6 tháng | >6 tháng hoặc không hoàn vốn | TỰ TÍNH: xem phép tính G2 | Xanh chừa một kỳ thanh toán để sửa chi phí trước hạn sáu tháng. |

## Phép tính TỰ TÍNH

### L1

Lãi gộp trực tiếp mỗi tháng = 99.000 − 28.000 = 71.000đ. CAC cho hoàn vốn 5 hoặc 6 tháng lần lượt = 355.000đ hoặc 426.000đ. Giả định thiết kế để thử phễu: mua một đăng ký với 6.300đ, 1/2 kích hoạt, 1/10 người quay lại mua gói trước ngày 30, mọi lượt mua đi qua các bước này. Đây là giả thuyết, chưa phải kết quả đo. Dùng tỷ lệ toàn app làm tín hiệu khi cơ cấu hành vi tương đương kênh quảng cáo; kiểm lại riêng theo kênh sau hai nhóm đủ tuổi.

- Tỷ lệ quay lại cần cho 5 tháng = 6.300 ÷ (355.000 × 0,5 × 0,1) ≈ 35,49%.
- Tỷ lệ quay lại cần cho 6 tháng = 6.300 ÷ (426.000 × 0,5 × 0,1) ≈ 29,58%.
- Làm tròn lên điểm phần trăm nguyên để đặt sàn vận hành 36% và 30%. Cần đo lại giá mua một đăng ký và tỷ lệ mua sau quay lại trước khi tăng chi.

### L2

Giữ các giả định của L1, cố định tỷ lệ quay lại ở 1/3 để kiểm độ nhạy riêng của kích hoạt.

- Mức kích hoạt cho 5 tháng = 6.300 ÷ (355.000 × 1/3 × 0,1) ≈ 53,24%.
- Mức kích hoạt cho 6 tháng = 6.300 ÷ (426.000 × 1/3 × 0,1) ≈ 44,37%. Làm tròn lên thành 54% và 45%.

### O1

- Mức gốc nhóm nặng = 85.000đ/người/tháng. Dư địa toàn danh mục = 29.000 − 28.000 = 1.000đ/người/tháng.
- Mức tăng tối đa riêng cho nhóm nặng = 1.000 ÷ 10% = 10.000đ. Trần = 85.000 + 10.000 = 95.000đ/người/tháng. Khi cơ cấu dùng của 90% còn lại đổi, đọc thêm O2.

### O2

- Mức đóng góp tối thiểu = 420.000 ÷ 6 = 70.000đ/tháng.
- Trần chi phí AI = 99.000 − 70.000 = 29.000đ. Mốc xanh 28.000đ lấy từ Khối 1. Phép tính trực tiếp chưa phân bổ trợ giá nhóm miễn phí.

### O3

- Cùng giả định 6.300đ/đăng ký quảng cáo, tỷ lệ mua cần cho 5 tháng = 6.300 ÷ 355.000 ≈ 1,775%.
- Tỷ lệ cần cho 6 tháng = 6.300 ÷ 426.000 ≈ 1,479%. Làm tròn lên 0,01 điểm phần trăm làm sàn.

### G1

- Với churn ổn định, LTV xấp xỉ lãi gộp tháng ÷ churn. Khi LTV/CAC = 3, churn tối đa = 71.000 ÷ (3 × 420.000) ≈ 5,635%.
- Mốc dự phòng một CAC: 71.000 ÷ (4 × 420.000) ≈ 4,226%. Hạ hai trần xuống 5,63% và 4,22%. So tỷ lệ thực trước làm tròn với trần đã chốt.

### G2

- Mốc gốc = 420.000 ÷ 71.000 ≈ 5,92 tháng; hạn của đề = 6 tháng. Trừ một chu kỳ thanh toán để có thời gian can thiệp: 6 − 1 = 5 tháng.
- Khi lãi gộp tháng bằng hoặc dưới 0, CAC không thu hồi được ở mức sử dụng hiện tại.
