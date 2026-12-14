# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply · biên bản họp AI cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân tuần 1 · hiện 49% (đợt 3) · XANH

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân tuần 1 | W1/W0 đợt 3 = 49/100 = 49%; hai đợt trước 58% và 55% | ≥36 / 30–<36 / <30% | TỰ TÍNH L1 | G1 · 4 tuần | XANH |
| BÁO SỚM | L2 | Kích hoạt 7 ngày | 4.080/12.000 = 34% ngay ngày đầu; thiếu ngày 2–7 | ≥54 / 45–<54 / <45% | TỰ TÍNH L2 | O3 · 3 tuần | XÁM |
| VẬN HÀNH | O1 | AI nhóm nặng | Thiếu chi phí tháng của nhóm 10% | ≤85 / >85–95 / >95 nghìn đ | TỰ TÍNH O1 | G2 · 1–4 tuần | XÁM |
| VẬN HÀNH | O2 | AI mỗi người trả phí | 610 là số cuối kỳ; thiếu phí AI nhóm trả phí | ≤28 / >28–29 / >29 nghìn đ | TỰ TÍNH O2 | G2 · 1–4 tuần | XÁM |
| VẬN HÀNH | O3 | Chuyển trả phí 30 ngày | 5,1% dùng thử → mua; thiếu nhóm đăng ký miễn phí qua quảng cáo đủ 30 ngày | ≥1,78 / 1,48–<1,78 / <1,48% | TỰ TÍNH O3 | G2 · 1 tháng | XÁM |
| KẾT QUẢ | G1 | Churn trả phí | Thiếu số khách đầu kỳ và số mất quyền cuối kỳ | ≤4,22 / >4,22–5,63 / >5,63% | TỰ TÍNH G1 | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn CAC | Thiếu O2 tháng này; mức gốc Khối 1 là 420.000/71.000 ≈ 5,92 tháng | ≤5 / >5–6 / >6 tháng hoặc không hoàn vốn | TỰ TÍNH G2 | — | XÁM |

L1 đọc W0 là nhóm bắt đầu ghi biên bản thật, W1 là tuần kế tiếp. Đến W6, đợt 3 chỉ còn 13% so với 35% và 32% ở hai đợt trước. Giữ chân W1 đang xanh nhưng chưa đủ để kết luận khách từ chiến dịch sẽ ở lại.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 <30% TRONG 2 nhóm kích hoạt tuần liên tiếp đã đủ 14 ngày VÀ mỗi nhóm có ít nhất 50 tài khoản THÌ Đóng băng phần tăng ngân sách quảng cáo và mời 5 người không quay lại kể về cuộc họp kế tiếp. KHÔNG THÌ Không mua thêm lượt cài để bù người bỏ dùng.
2. NẾU L2 <45% TRONG 2 nhóm đăng ký tuần liên tiếp đã đủ 7 ngày VÀ mỗi nhóm có ít nhất 50 tài khoản THÌ Sửa bước nhập cuộc họp đầu tiên và chạy thử với 5 đăng ký mới. KHÔNG THÌ Không tính mở app hoặc xem biên bản mẫu là kích hoạt.
3. ⏹ NẾU O1 >85.000đ/người dùng nặng/tháng TRONG 1 tháng đã chốt THÌ Dừng xử lý lặp với cùng tệp và cấu hình; trả lại biên bản đã tạo. KHÔNG THÌ Không cắt thời lượng cuộc họp thật cho tất cả khách trả phí.
4. ⏹ NẾU O2 >29.000đ/người trả phí/tháng TRONG 1 tháng đã chốt THÌ Dừng tác vụ AI tùy chọn tốn nhất trên gói hiện tại và giữ luồng tạo biên bản chính. KHÔNG THÌ Không hạ chất lượng mọi biên bản chỉ để giảm hóa đơn.
5. NẾU G1 >5,63% TRONG 1 tháng đã chốt VÀ có ít nhất 30 khách trả phí ở đầu kỳ THÌ Gọi 5 khách vừa rời, ghi lý do và chọn một lỗi có thể sửa trong tuần. KHÔNG THÌ Không giảm giá đồng loạt cho người còn dùng.

- GUARDRAIL: Khi thử giảm O1 hoặc O2, L2 của nhóm thử phải ≥45% sau 7 ngày và không thấp hơn nhóm đối chứng cùng tuần; trượt một điều kiện thì hoàn tác thử nghiệm.
- LUẬT CHẠY ĐẦU TIÊN: Chưa có luật đủ bằng chứng. Kiểm Luật 1 trước vì đợt sau quảng cáo suy giảm rõ nhất; W1 của hai đợt gần nhất là 55% và 49%, đều trên sàn 30%. Luật 2 thiếu số ngày 7; luật 3–5 thiếu số chốt tháng.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 · Kích hoạt 7 ngày | ≥45% | Báo cáo nhóm đăng ký đủ 7 ngày, đối chiếu log biên bản thật | FIX bước nhập cuộc họp đầu tiên. |
| Ngày 60 | L1 · Giữ chân tuần 1 | ≥30% | Bảng nhóm kích hoạt đủ 14 ngày và log lần tạo tiếp theo | PIVOT sang nhóm cá nhân có lịch họp hằng tuần. |
| Ngày 90 | G2 · Hoàn vốn CAC quảng cáo | ≤6 tháng | Bảng chi quảng cáo, số khách trả phí mới cùng kênh và phí AI chốt kỳ | KILL chiến dịch quảng cáo đang thử. |

- KILL CRITERIA: Ngày 14/03/2027 (90 ngày kể từ 14/12/2026), dừng chiến dịch quảng cáo đang thử nếu G2 vượt 6 tháng hoặc lãi gộp trực tiếp mỗi khách ≤0đ.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 | Ghép đăng ký với lần tạo biên bản đầu tiên, lọc nhóm đủ 7 ngày | 21/12/2026 |
| O1 | Nối phút họp với phí AI theo tài khoản, xếp hạng nhóm 10% sau chốt tháng | 04/01/2027 |
| O2 | Đối soát hóa đơn AI và danh sách người từng trả phí trong tháng | 04/01/2027 |
| O3 | Ghép nguồn quảng cáo với thanh toán đầu tiên của nhóm bắt đầu 14/12 đủ 30 ngày | 13/01/2027 |
| G1 | Đối chiếu danh sách còn quyền trả phí đầu và cuối tháng | 04/01/2027 |
| G2 | Ghép O2 đã chốt với CAC cùng kênh; dùng CAC Khối 1 nếu chưa có số mới | 04/01/2027 |
