# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: NhomNhoNho (Lớp L2B · Level L2)
- Nhánh thực hiện: A
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- **Bảng ngưỡng đã khóa tại tag `lock-d27`:** xem `ket-qua/thresholds.yaml` (`calib_deg: 0.5` giữ nguyên tiêu chí lô; `calib_min_frames: 3`; `moving_px: 6.0`; `size_cv: 0.01`; `yaw_jump_deg: 120`; `v_max_car_ms: 30`; `no_support_frames: 3`).
- **Kết quả bộ kiểm tra trên `sequence_01..04`:** phát hiện **10 cờ** (`S01`: 2, `S02`: 0, `S03`: 6, `S04`: 2), nhóm đã xác nhận cả 10/10 cờ với độ chính xác tổng **`8/10`** (chi tiết trong `ket-qua/check_report.md`):
  - `calib_step` (`1/1`): `S01` `cam03` frame 8–19 (`1.10°`), cả xe đỗ (`17.4 px`) và xe chạy (`20.3 px`) lệch cùng hướng → lỗi calibration (`SNS`).
  - `moving_only` (`1/1`): `S03` `cam05` frame 0–9 (`9.7 px`), xe đỗ khớp (`1.5–3.5 px`) còn xe chạy lệch mạnh (`8.8–15.5 px`) → lệch đồng bộ thời gian (`SNS`/`PRC`).
  - `size_plausible` (`1/1`): `S04` `track 5` dài `9.50 m` suốt 20 frame trong khi LiDAR chỉ phủ ~`4.7 m` giữa box → sai kích thước (`LBL`).
  - `size_drift` (`1/3`): đúng tại `S01` `track 3` (`4.35 m → 5.44 m` từ frame 10, `LBL`); 2 cờ `1%` ở `S03` `track 4` và `6` (frame 12–19) tính là sai họ lỗi vì là hệ quả phụ của ID swap.
  - `yaw_flip` (`1/1`): `S03` `track 2` frame 6–9 quay ngược hướng `180°` (`LBL`).
  - `implied_speed` (`2/2`): `S03` `track 4` và `6` frame 11→12 (`84 m/s`) tráo ID đối xứng (`LBL`).
  - `no_support` (`1/1`): `S04` `track 90` frame 4–11 (`0` điểm LiDAR, không detection 2D) → box ma (`LBL`/`MDL`).
  - `sequence_02` có **0 cờ** (độ lệch trung vị 1.4–4.6 px < 9 px, `size_cv = 0`, yaw jump = 0), nhưng 2 lượt mở ảnh đối chứng tại frame 10 `cam01` bị chồng lấn nên chưa xác nhận dứt điểm bằng mắt.
- **Quỹ lượt mở ảnh đã dùng:** **`23 / 30` lượt** (`sequence_01`: 3, `sequence_02`: 2, `sequence_03`: 7, `sequence_04`: 5, `sequence_05`: 6; chi tiết trong `ket-qua/audit_log.csv`).

## 3. Kết quả sequence kiểm tra (sequence 05)

Chạy đúng **1 lần** bằng ngưỡng đã khóa tại tag `lock-d27`, xuất `ket-qua/flags_holdout.csv` phát hiện **5 cờ** và đã xác nhận bằng **6 lượt mở ảnh** trên CVAT (độ chính xác **`3/5`** đúng nguyên nhân gốc, **`2/5`** cờ phụ do ID swap):

- **`calib_step` (`cam01`, frame 12–19, `0.75°`) — Đúng (`SNS`):** Tại frame 15 `cam01`, cả xe đỗ (`track 2`, màu cam) và xe chạy (`track 9`, màu xanh tím) đều lệch khung chiếu ngang sang trái cùng hướng và cùng mức (3D vẫn ôm khít điểm LiDAR), trong khi `cam03` và `cam05` cùng frame khớp khít.
- **`implied_speed` (`track 3`: `95 m/s`, `track 8`: `91 m/s`, frame 14–15) — Đúng (`LBL`):** Xác nhận tráo ID đối xứng giữa `track 3` (xe đỗ vàng chanh hàng phải, `4.40×1.80×1.52 m`) và `track 8` (xe tím hồng làn giữa bên trái, `4.31×1.80×1.53 m`) tại bước chuyển frame 14→15.
- **`size_drift` (`track 3` và `track 8`, frame 15–19, `2%`) — Sai họ lỗi (`correct=no`):** Chênh lệch kích thước 2% chỉ là hệ quả phụ của cặp ID swap `track 3 ↔ 8`, không phải box tự trôi kích thước.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

[CHỜ CẬP NHẬT TỪ P4 sau khi P4 push `ket-qua/qc6.csv` và `ket-qua/decision.md`]

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md` (4 thành viên: P1 `2A202603255_DoanThiPhuongThao.md`, P2 `2A202603327_DinhDucHieu.md`, P3 `2A202603225_NgoXuanTung.md`, P4 `2A202603257_LeDuyBao.md`).
- Nhóm tập trung hoàn thiện đầy đủ Nhánh A, không thực hiện phần cộng điểm Xưởng tính năng CVAT.
