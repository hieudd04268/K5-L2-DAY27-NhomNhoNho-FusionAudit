# Báo cáo cá nhân — NgoXuanTung-2A202603225

## 1. Thông tin thành viên

- Họ tên: Ngô Xuân Tùng
- MSSV: 2A202603225
- Email: tunglaw1308@gmail.com
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký (`ket-qua/audit_log.csv`, quản lý quỹ 30 lượt mở ảnh) kiêm Điều phối (giữ giờ, `report/team/group_report.md`, 5 slide `ket-qua/present.pdf`)
- Sequence phụ trách trên CVAT local: `sequence_03` (`D27-NHOMNHONHO-seq03`) và `sequence_05` (`D27-NHOMNHONHO-seq05`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Chuẩn bị môi trường & nạp CVAT:** Nâng cấp CVAT local từ `2.83.0` lên `2.85.0` trên WSL Ubuntu (sao lưu 3 volume `db`, `data`, `keys` trước khi nâng cấp), cập nhật `cvat-sdk 2.85.0`, đóng gói và đẩy cuboid 3D lên CVAT cho `sequence_03` và `sequence_05`.
- **Quản lý quỹ 30 lượt & ghi nhật ký:** Lập kế hoạch phân bổ quỹ 30 lượt cho 4 máy (ưu tiên phủ 100% các cờ T3 và chừa dự trữ cho T4 hold-out). Trực tiếp mở CVAT xác nhận 7 lượt trên `sequence_03` và 6 lượt trên `sequence_05`, đồng thời tổng hợp đủ 23/30 lượt của cả 4 thành viên vào `ket-qua/audit_log.csv` (mỗi sequence ≤ 7/10 lượt, mỗi track ≤ 2/3 lượt) và cập nhật cột `checked`/`correct` cho toàn bộ 6 cờ của `ket-qua/flags_03.csv`.
- **Ngưỡng đã đề xuất và con số làm căn cứ:** Phối hợp cùng P1 rà soát ngưỡng `v_max_car_ms: 30` và `size_cv: 0.01` trên bảng cờ thực tế. Khi kiểm chứng trên `sequence_03` (`track 4` và `6` đạt `84 m/s` ở frame 11–12) và `sequence_05` (`track 3` và `8` đạt `95 m/s` và `91 m/s` ở frame 14–15), ngưỡng `30 m/s` bắt chính xác 100% các cặp tráo ID mà không gây báo nhầm trên các xe chạy bình thường (tốc độ cao nhất `13.36 m/s`). Ngược lại, siết `size_cv` xuống `0.01` làm xuất hiện các cờ `size_drift` 1–2% đi kèm đúng các cặp tráo ID.
- **Một cờ đã xem trên CVAT:** `sequence_03`, cờ `moving_only` trên `cam05` frame 0–9 (`moving-static 9.7 px`). Mở frame 5 `cam05`: với xe chạy `track 10` (màu hồng), hộp 3D vẫn ôm khít điểm LiDAR nhưng khung chiếu trong suốt trên ảnh `cam05` tụt hẳn lên trên–phải còn thân xe hồng trồi ra góc dưới–trái; đối chứng cùng ảnh với xe đỗ `track 1` (màu đỏ) và hàng xe đỗ bên phải thấy khung chiếu ôm khít từng cạnh thân xe. **Kết luận: cờ đúng**, lỗi đồng bộ thời gian `cam05` frame 0–9 (`SNS`/`PRC`).
- **Một lần đổi ý khi thấy số liệu và hình ảnh mới:** Ban đầu khi nhìn bảng `flags_03.csv` thấy `track 4` và `track 6` báo `size_drift` (1%, frame 12–19), tôi dự định đánh dấu là lỗi kích thước trôi (`correct=yes`). Tuy nhiên khi mở CVAT so sánh frame 11 và frame 12 trên `cam01` và khung 3D, thấy hai hộp nhảy tráo vị trí đối xứng cho nhau (giữa xe đỗ giữa hàng trái `4.42×1.93×1.46 m` và xe đỗ xa nhất hàng trái `4.48×1.85×1.49 m`). Tôi đổi kết luận thành `size_drift` là **`correct=no` (hệ quả phụ)** do nhảy sang xe khác kích thước chênh 1%, còn nguyên nhân gốc là **ID swap** đã được `implied_speed` bắt. Hiện tượng tương tự tiếp tục lặp lại trên `sequence_05` (`track 3 ↔ 8`, chênh 2%).
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** So sánh **xe đỗ và xe chạy trên cùng một khung ảnh camera**. Ở `sequence_05` `cam01` frame 15, cả xe đỗ (`track 2`, màu cam) lẫn xe chạy (`track 9`, màu xanh tím) đều lệch khung chiếu ngang sang trái cùng hướng và cùng mức, trong khi `cam03` và `cam05` khớp khít → **lỗi calibration (`SNS`)**. Ngược lại, ở `sequence_03` `cam05` frame 5, xe đỗ (`track 1`) khớp khít từng cạnh còn xe chạy (`track 10`) trượt lệch rõ rệt → **lỗi đồng bộ thời gian (`SNS`/`PRC`)**.

## 3. Bằng chứng

- `ket-qua/audit_log.csv`: khởi tạo tệp (`ee539eb`), ghi 7 lượt `sequence_03` (`34365e7`) và 6 lượt `sequence_05` (`7842ee3`), tổng quỹ nhóm `23/30` lượt, qua kiểm tra `labkit --checkpoint holdout`.
- `ket-qua/flags_03.csv`: cập nhật đủ `checked=yes` và `correct` cho 6/6 cờ (`4/6` đúng nguyên nhân gốc, `2/6` cờ phụ `size_drift`), commit `34365e7`.
- `report/team/group_report.md` và `ket-qua/present.pdf`: tổng hợp báo cáo nhóm và 5 slide trình bày.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là **lệch đồng bộ thời gian (timestamp offset)** giữa camera và LiDAR, không phải lỗi calibration (vì nếu calibration sai thì xe đỗ và xe chạy phải lệch như nhau). Xe đỗ đứng yên nên lệch thời gian không tạo dịch chuyển, còn xe đang chạy đã đi thêm một quãng đường trong khoảng trễ đó nên hình chiếu lệch theo vận tốc. Mã nguyên nhân: **`SNS`** (đồng hồ/trigger cảm biến lệch) hoặc **`PRC`** (quy trình ghép timestamp giữa hai luồng dữ liệu sai).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Bộ ngưỡng được tinh chỉnh dựa trên phân bố của `sequence_01..04`. Nếu không khóa ngưỡng bằng tag `lock-d27` trước khi mở `sequence_05`, nhóm có thể vô tình hoặc cố ý chỉnh ngưỡng cho khớp với lỗi nhìn thấy trên `sequence_05` (overfitting vào tập kiểm tra), làm mất giá trị đánh giá khách quan khả năng tổng quát hóa của bộ luật kiểm định.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể (đều thuộc nhóm nhãn **`LBL`**): (1) **ID swap (tráo nhãn giữa hai xe)** làm tâm cuboid của cùng một `track_id` nhảy phắt từ xe này sang xe khác giữa 2 frame liên tiếp; (2) **Lỗi đặt/kéo nhầm box đơn lẻ** ở một frame khiến cuboid bị văng ra khỏi đúng chiếc xe ban đầu (hoặc sai vị trí 3D đột ngột). **Cách phân biệt bằng 1 lượt mở ảnh** tại frame ngay sau bước nhảy: nếu cuboid mang `track_id` đó đang ôm khít thân của **một chiếc xe khác** (và ID của xe kia cũng đổi chỗ ngược lại như `track 4 ↔ 6` ở `sequence_03` hay `track 3 ↔ 8` ở `sequence_05`) thì là **ID swap**; nếu cuboid nằm trơ trọi lệch hẳn khỏi chiếc xe gốc mà không ôm khít xe nào khác thì là **đặt sai box**.
