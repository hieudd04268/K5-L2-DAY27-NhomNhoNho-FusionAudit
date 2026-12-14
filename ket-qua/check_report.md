# Bảng đúng/sai của bộ kiểm tra · Day 27

Ngưỡng dùng: `ket-qua/thresholds.yaml` (size_cv 0.01, v_max_car_ms 30, các ngưỡng khác giữ mặc định). 10 cờ trên sequence 01–04 (S01: 2, S02: 0, S03: 6, S04: 2), nhóm đã xem cả 10.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | S01 | 1 | 1 | 1 | 0 | 1/1 | cam03 frame 8–19, 1.10° (~19 px): xe đỗ và xe chạy lệch như nhau, cam01 cùng frame khớp → calibration (SNS) |
| moving_only | S03 | 1 | 1 | 1 | 0 | 1/1 | cam05 frame 0–9: xe chạy lệch, xe đỗ khớp → lệch đồng bộ thời gian (SNS/PRC) |
| size_plausible | S04 | 1 | 1 | 1 | 0 | 1/1 | track 5 dài 9.50 m suốt 20 frame; điểm LiDAR chỉ phủ ~4.7 m giữa cuboid → sai kích thước (LBL) |
| size_drift | S01, S03 | 3 | 3 | 1 | 2 | 1/3 | S01 track 3 đúng: dài 4.35 m (frame 0–9) → 5.44 m (frame 10–19) trong khi xe đứng yên (LBL). S03 track 4 và 6 (1%, frame 12–19) tính là sai: kích thước đổi là do hai track tráo ID ở frame 12, không phải box trôi |
| yaw_flip (trong size_drift) | S03 | 1 | 1 | 1 | 0 | 1/1 | track 2 frame 6–9: mũi tên hướng quay ngược 180° so với 9 xe còn lại, hộp vẫn ôm khít LiDAR (LBL) |
| implied_speed | S03 | 2 | 2 | 2 | 0 | 2/2 | track 4 và 6 frame 11→12 (84 m/s): hai box tráo chỗ cho nhau (23.7 m ↔ 31.9 m) → ID swap (LBL) |
| no_support | S04 | 1 | 1 | 1 | 0 | 1/1 | track 90 frame 4–11: 0 điểm LiDAR, không có detection 2D trên cam01/cam05 → box ma (LBL/MDL) |
| **Tổng** | | **10** | **10** | **8** | **2** | **8/10** | yaw_flip do hàm size_drift sinh ra nhưng tính riêng thành một dòng |

Nhận xét: cờ size_drift ở S03 đúng vị trí có lỗi nhưng sai họ lỗi. Nguyên nhân gốc là ID swap, đã được implied_speed bắt. Khi trình bày, size_drift 1% đi kèm implied_speed cùng track và cùng frame nên được đọc là hệ quả của ID swap.

## Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó

- **S02 không có cờ nào**, kể cả sau khi siết `size_cv` 0.05 → 0.01 và `v_max_car_ms` 50 → 30. Bảng sức khỏe S02: độ lệch trung vị xe đỗ 1.4–3.4 px, xe chạy 1.9–4.6 px (đều dưới 9 px ≈ 0.5°); `size_cv` = 0 và bước nhảy yaw = 0 ở cả 10 track; tốc độ cao nhất 13.06 m/s.
- Ngưỡng đã siết đủ để bắt lỗi nhỏ (size_drift 1% ở S03) mà vẫn không sinh cờ ở S02, nên nhóm đánh giá **ngưỡng không quá lỏng** với S02. Nhóm không nới hay siết thêm ngưỡng nào vì S02.
- Hai lượt mở ảnh đối chứng ở S02 (frame 10 cam01, track 2 xe đỗ và track 7 xe chạy) **chưa đủ rõ để kết luận bằng mắt**, vì khung chiếu chồng lấn. Vì vậy kết luận "S02 sạch" hiện chỉ dựa trên số đo, chưa có xác nhận bằng mắt.

## Phân biệt đồng bộ và calibration

- **Calibration, S01 cam03:** ở frame 12 (ảnh nhóm đã mở), trung vị xe đỗ lệch 17.4 px, xe chạy track 7 lệch 21.5 px (trung vị xe chạy 20.3 px), cùng một hướng. Trên cả đoạn frame 8–19, trung vị xe đỗ là 17.0–19.5 px và xe chạy 18.3–22.2 px. Chênh lệch chạy − đỗ chỉ −0.6 đến +3.8 px, cùng một hướng. Trước bước nhảy (frame 0–7), xe đỗ lệch 1.2–2.7 px. Cùng frame đó, cam01 chỉ lệch 1.7–3.6 px. Kết luận: một bước nhảy ở frame 8 rồi giữ nguyên, xe đỗ và xe chạy lệch như nhau. 19 px ≈ 1000·tan(1.1°), khớp với cờ 1.10° → **calibration cam03 từ frame 8 (SNS)**.
- **Đồng bộ, S03 cam05:** ở frame 0–9, trung vị xe đỗ chỉ lệch 1.5–3.5 px, còn xe chạy lệch 8.8–15.5 px (chênh +6.3 đến +13.8 px). Từ frame 10 trở đi, chênh lệch giảm xuống còn +1.4 đến +5.8 px. Trên ảnh, xe đỗ track 1 khớp từng cạnh, xe chạy track 10 tụt khỏi thân xe trong khi hộp 3D vẫn ôm khít LiDAR. Kết luận: xe đỗ khớp, chỉ xe chạy lệch → **lệch đồng bộ thời gian cam05 frame 0–9 (SNS/PRC)**.

Nguồn số đo: `local/residual_table.py`. Script này dùng cùng cách tính độ lệch với `scripts/fusion_checks_l2.py`, nhưng in ra theo từng frame và tách xe đỗ (speed ≤ 1 m/s) với xe chạy.

Nhánh C: không áp dụng (nhóm làm nhánh A).
