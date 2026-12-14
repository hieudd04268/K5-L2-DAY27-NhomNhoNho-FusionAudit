# Quyết định bàn giao · Day 27

Người lập: P4 · Lê Duy Bảo (Trưởng QC). Căn cứ: `flags_01..04.csv`, `flags_holdout.csv`, `audit_log.csv` (23/30 lượt: seq01 3, seq02 2, seq03 7, seq04 5, seq05 6), `check_report.md`, ngưỡng khóa tại tag `lock-d27`.

Đơn vị trong `qc6.csv`:
- Mỗi dòng camera (`cam01`, `cam03`, `cam05`) chỉ chứa lỗi theo camera: calibration và đồng bộ.
- Lỗi nhãn 3D (kích thước, hướng, ID, box ma) đúng trên mọi camera, nên gom vào một dòng `cuboid_3d` của sequence để không đếm lặp ba lần.

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| 01 | cam03, frame 8–19 | Rework (`SNS`) | `calib_step` 1,10° (~19 px). Xe đỗ 17,0–19,5 px, xe chạy 18,3–22,2 px (hiệu −0,6…+3,8 px, cùng hướng). Frame 0–7 chỉ 1,2–2,7 px; cam01 cùng frame 1,7–3,6 px. Precision 1/1 | Hiệu chỉnh lại ngoại tham số cam03 cho frame 8–19. Chạy lại `calib_step` không còn cờ (≤ 0,5°) |
| 01 | cam03 frame 0–7; cam01, cam05 cả sequence | Release | Không cờ calib/sync. cam01 1,7–3,6 px; xe đỗ cam03 frame 0–7 1,2–2,7 px | — |
| 01 | Track 3, frame 10–19 | Rework (`LBL`) | Dài 4,35 m (frame 0–9) → 5,44 m (frame 10–19), +25%. Rộng 1,92 m và cao 1,54 m giữ nguyên. Xe đứng yên. Precision 1/1 | Đưa chiều dài về 4,35 m. `size_drift` track 3 không còn cờ |
| 02 | Cả sequence (3 camera, 10 track) | Release | 0 cờ, kể cả sau khi siết `size_cv` 0,01 và `v_max_car_ms` 30. Trung vị xe đỗ 1,4–3,4 px, xe chạy 1,9–4,6 px (< 9 px). `size_cv` = 0 và yaw jump = 0 ở cả 10 track | — (xem ghi chú 1) |
| 03 | cam05, frame 0–9 | Rework (`SNS`, chấp nhận `PRC`) | `moving_only` 9,7 px. Xe đỗ 1,5–3,5 px, xe chạy 8,8–15,5 px (hiệu +6,3…+13,8 px). Frame 10–19 hiệu chỉ +1,4…+5,8 px. Precision 1/1 | Đồng bộ lại timestamp cam05 với LiDAR cho frame 0–9. `moving_only` không còn cờ (hiệu ≤ 6 px) |
| 03 | cam05 frame 10–19; cam01, cam03 cả sequence | Release | Không cờ calib/sync. Hiệu xe chạy − xe đỗ trên cam05 frame 10–19 ≤ 5,8 px | — |
| 03 | Track 2, frame 6–9 | Rework (`LBL`) | `yaw_flip` 180° (> 120°). Hộp vẫn ôm khít LiDAR, chỉ hướng quay ngược so với 9 xe còn lại. Precision 1/1 | Quay yaw về cùng hướng frame 0–5. `yaw_flip` không còn cờ |
| 03 | Track 4 ↔ 6, frame 12–19 | Rework (`LBL`) | `implied_speed` 84 m/s ở frame 11→12. Hai hộp tráo chỗ (23,7 m ↔ 31,9 m). Precision 2/2. Hai cờ `size_drift` 1% cùng track là hệ quả của ID swap, tính là cờ sai (0/2) | Tráo lại ID từ frame 12. `implied_speed` không còn cờ |
| 04 | cam01, cam03, cam05 cả sequence | Release | Không cờ calib/sync. Trung vị xe đỗ / xe chạy: cam01 2,6/2,1 px, cam03 1,8/2,9 px, cam05 3,1/2,3 px. Lượt đối chứng cam03 frame 12 (track 7): khớp | — |
| 04 | Track 5, frame 0–19 | Rework (`LBL`) | Dài 9,50 m (xe con 3–6 m). Điểm LiDAR chỉ phủ ~4,7 m giữa cuboid, 374 điểm như xe con khác. Độ lệch 9,3 px (cam01) và 7,8 px (cam05). Precision 1/1 | Vẽ lại chiều dài theo đám điểm (~4,7 m) cho cả track. `size_plausible` không còn cờ |
| 04 | Track 90, frame 4–11 | Rework (`LBL`, chấp nhận `MDL`) | 0 điểm LiDAR suốt 8 frame. Không có detection 2D trong 120 px trên cam01 và cam05. Box rỗng ở Top/Side/Front. Precision 1/1 | Xóa track 90. `no_support` không còn cờ |
| 05 (hold-out) | cam01, frame 12–19 | Rework (`SNS`) | `calib_step` 0,75° (~13 px = 1000·tan 0,75°) từ frame 12. Frame 15: xe đỗ track 2 và xe chạy track 9 lệch sang trái cùng hướng, cùng mức; cam03/cam05 cùng frame khớp. `moving_only` không báo cờ. Precision 1/1 | Hiệu chỉnh lại ngoại tham số cam01 cho frame 12–19. `calib_step` không còn cờ (≤ 0,5°) |
| 05 (hold-out) | cam01 frame 0–11; cam03, cam05 cả sequence | Release | Không cờ calib/sync | — |
| 05 (hold-out) | Track 3 ↔ 8, frame 15–19 | Rework (`LBL`) | `implied_speed` 95 m/s và 91 m/s ở frame 14→15. Frame 14: track 3 ở xe đỗ hàng phải (4,40×1,80×1,52 m), track 8 ở xe làn giữa (4,31×1,80×1,53 m). Frame 15: hai hộp tráo chỗ và tráo kích thước. Precision 2/2. Hai cờ `size_drift` 2% là hệ quả của ID swap (0/2) | Tráo lại ID frame 15–19. `implied_speed` không còn cờ |

**Tổng hợp.** Bộ kiểm tra có precision 8/10 trên seq 01–04 và 3/5 trên seq 05. Cả bốn cờ sai đều là `size_drift` đi kèm ID swap. Không có quyết định Hold, vì cả 15 cờ đều đã được xem và có kết luận kèm số đo trong `audit_log.csv`. Không đơn vị nào phải Rework cả sequence.

Mã nguyên nhân:
- `LBL`: người gán nhãn; box ma chấp nhận cả `MDL`.
- `MDL`: mô hình tiền gán nhãn, box ma.
- `SNS`: cảm biến/calibration; đồng bộ chấp nhận cả `PRC`.
- `PRC`: quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`.

**Ghi chú 1. Seq02 được Release dựa trên số đo.** Hai lượt mở ảnh đối chứng (frame 10, cam01, track 2 và track 7) chưa đủ rõ để kết luận bằng mắt. Nếu coach yêu cầu xác nhận bằng mắt, dùng tối đa 2 trong 7 lượt còn lại (seq02 mới dùng 2/10) cho cam03 và cam05.
