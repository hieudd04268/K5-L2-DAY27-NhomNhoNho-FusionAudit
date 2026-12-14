# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): NhomNhoNho
- Lớp / Level: L2B · L2
- Nhánh thực hiện: A (nâng lên B nếu còn thời gian sau T3)
- Repo nhóm: `K5-L2-DAY27-NhomNhoNho-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Doãn Thị Phương Thảo | 2A202603255 | dthao18102004@gmail.com | P1 | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Đinh Đức Hiếu | 2A202603327 | dinhduchieu60@gmail.com | P2 | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Ngô Xuân Tùng | 2A202603225 | tunglaw1308@gmail.com | P3 | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt) kiêm Điều phối (giữ giờ, 5 slide, `group_report.md`) |
|   4 | Lê Duy Bảo | 2A202603257 | duybaole2004@gmail.com | P4 | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

| Sequence | Máy CVAT |
| -------- | -------- |
| sequence_01 | P2 · Đinh Đức Hiếu |
| sequence_02 | P1 · Doãn Thị Phương Thảo |
| sequence_03 | P3 · Ngô Xuân Tùng |
| sequence_04 | P4 · Lê Duy Bảo |

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 1 (speed 0,58 m/s; median residual 4,6 px). Nhóm xe đỗ là track 1–6 (0,36–0,58 m/s). Frame 0: cuboid ôm khít điểm LiDAR, hộp chiếu trùng thân xe trên cam01/cam03/cam05.
- Xe chạy track: 7 (speed 13,05 m/s; median residual 2,0 px). Nhóm xe chạy là track 7–10 (6,77–13,36 m/s). Frame 0: hộp chiếu trùng thân xe trên cả 3 camera.
- Nhân chứng đang bất đồng (nếu có): Không thấy ở frame 0, ba nhân chứng đồng ý trên cả 3 camera. Median residual mọi track 2,0–4,6 px, dưới mức 9 px (≈ 0,5°), nên chưa có dấu hiệu lệch calibration hay đồng bộ. Cần kiểm ở T3: track 3 có size_cv 0,111 (các track khác 0) và l_mean 4,9 m, nghi kích thước trôi (LBL).

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
