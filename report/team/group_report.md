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

- **`qc6.csv` có 20 dòng**, mỗi sequence 4 dòng:
  - 3 dòng camera, chỉ ghi lỗi calibration và đồng bộ.
  - 1 dòng `cuboid_3d` cho lỗi nhãn. Lỗi nhãn đúng trên mọi camera, nên gom một dòng để không đếm lặp ba lần.
- Tổng cờ đúng/sai trong `qc6.csv` khớp với `check_report.md`: **`8/10`** trên `S01–S04` và **`3/5`** trên `S05`.

| Sequence | Rework (đơn vị nhỏ nhất · mã) | Con số làm bằng chứng | Điều kiện mở lại | Release |
| --- | --- | --- | --- | --- |
| `S01` | `cam03` frame 8–19 · `SNS` | `1.10°` (~19 px); xe đỗ `17.0–19.5 px`, xe chạy `18.3–22.2 px`; frame 0–7 chỉ `1.2–2.7 px` | Hiệu chỉnh lại ngoại tham số `cam03`; `calib_step` frame 8–19 không còn cờ (≤ `0.5°`) | `cam03` frame 0–7, `cam01`, `cam05` |
| `S01` | `track 3` frame 10–19 · `LBL` | Dài `4.35 m → 5.44 m` (+25%), xe đứng yên | Đưa chiều dài về `4.35 m`; `size_drift` không còn cờ | Các track còn lại |
| `S02` | — | 0 cờ; độ lệch trung vị `1.4–4.6 px` (< 9 px); `size_cv = 0`, yaw jump = 0 | — | Cả sequence (dựa trên số đo; 2 lượt đối chứng chưa rõ bằng mắt) |
| `S03` | `cam05` frame 0–9 · `SNS`/`PRC` | Xe đỗ `1.5–3.5 px`, xe chạy `8.8–15.5 px` (hiệu `+6.3…+13.8 px`) | Đồng bộ lại timestamp `cam05`; `moving_only` không còn cờ (hiệu ≤ `6 px`) | `cam05` frame 10–19, `cam01`, `cam03` |
| `S03` | `track 2` frame 6–9 · `LBL` | Yaw lật `180°` (> `120°`) | Quay yaw về hướng frame 0–5; `yaw_flip` không còn cờ | — |
| `S03` | `track 4 ↔ 6` frame 12–19 · `LBL` | `84 m/s` ở frame 11→12; hai hộp tráo chỗ `23.7 m ↔ 31.9 m` | Tráo lại ID; `implied_speed` không còn cờ | Các track còn lại |
| `S04` | `track 5` frame 0–19 · `LBL` | Dài `9.50 m` (xe con 3–6 m); LiDAR chỉ phủ ~`4.7 m` | Vẽ lại chiều dài theo đám điểm; `size_plausible` không còn cờ | `cam01`, `cam03`, `cam05` (trung vị xe đỗ/xe chạy `2.6/2.1`, `1.8/2.9`, `3.1/2.3 px`) |
| `S04` | `track 90` frame 4–11 · `LBL`/`MDL` | `0` điểm LiDAR suốt 8 frame, không detection 2D | Xóa `track 90`; `no_support` không còn cờ | Các track còn lại |
| `S05` | `cam01` frame 12–19 · `SNS` | `0.75°` (~13 px); xe đỗ `track 2` và xe chạy `track 9` lệch cùng hướng, `cam03`/`cam05` khớp | Hiệu chỉnh lại ngoại tham số `cam01`; `calib_step` không còn cờ | `cam01` frame 0–11, `cam03`, `cam05` |
| `S05` | `track 3 ↔ 8` frame 15–19 · `LBL` | `95` và `91 m/s` ở frame 14→15; hai hộp tráo vị trí và kích thước | Tráo lại ID; `implied_speed` không còn cờ | Các track còn lại |

- **Kết luận:** 9 đơn vị Rework (ứng với 7 dòng Rework trong `qc6.csv`), phần còn lại Release.
  - Không có quyết định **Hold**, vì cả 15 cờ đã được xem trong 23/30 lượt và có kết luận kèm số đo.
  - Không có đơn vị nào phải Rework cả sequence.
- **Cờ sai:** 4 cờ `size_drift` (2 ở `S03`, 2 ở `S05`) không thành quyết định riêng. Chúng là hệ quả của ID swap đã Rework theo `implied_speed`.
- **Rủi ro còn lại:** `S02` được Release dựa trên số đo. Nếu cần xác nhận bằng mắt, dùng tối đa 2 trong 7 lượt còn lại cho `cam03`/`cam05`.

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md` (4 thành viên: P1 `2A202603255_DoanThiPhuongThao.md`, P2 `2A202603327_DinhDucHieu.md`, P3 `2A202603225_NgoXuanTung.md`, P4 `2A202603257_LeDuyBao.md`).
- Nhóm tập trung hoàn thiện đầy đủ Nhánh A, không thực hiện phần cộng điểm Xưởng tính năng CVAT.
