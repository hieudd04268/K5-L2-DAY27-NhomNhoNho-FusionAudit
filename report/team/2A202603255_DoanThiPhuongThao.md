# Báo cáo cá nhân Day 27 — Doãn Thị Phương Thảo

## 1. Thông tin thành viên

- **Họ tên** Doãn Thị Phương Thảo
- **MSSV** 2A202603255
- **Email** dthao18102004@gmail.com
- **Nhóm và vai trò** NhomNhoNho, P1 – Trưởng guideline
- **Sequence phụ trách trên CVAT** `sequence_02`

## 2. Phần việc phụ trách và đóng góp cụ thể

Em chạy thống kê sức khỏe cho 41 track trong `sequence_01` đến `sequence_04`. Em dùng các bảng CSV để chọn ngưỡng ban đầu, sau đó chạy lại cả bốn sequence với hai giá trị điều chỉnh trước khi nhóm khóa ngưỡng.

| Thông số | Điều chỉnh | Căn cứ |
| --- | --- | --- |
| `size_cv` | 0,05 → 0,01 | 38/41 track có CV hiển thị bằng 0. Quy tắc kiểm mức thay đổi chiều dài, rộng hoặc cao so với trung vị ba frame đầu, với ngưỡng bằng hai lần `size_cv`. Hạ ngưỡng từ 10% xuống 2% làm xuất hiện thêm hai cờ ở track 4 và 6 của sequence 03, frame 12–19. |
| `v_max_car_ms` | 50 → 30 m/s | Em thử 30 m/s để gắn cờ các bước nhảy vượt 30 m/s giữa hai frame. Tốc độ trung vị cao nhất trong bảng là 13,36 m/s. Hai bước nhảy 84 m/s ở sequence 03 vốn đã vượt 50 m/s, nên thay đổi này chưa tạo thêm cờ tốc độ trong bốn sequence. |

Số cờ theo thứ tự sequence 01–04 tăng từ **2 / 0 / 4 / 2** lên **2 / 0 / 6 / 2**. Ban đầu em giữ `size_cv` ở 0,05. Sau khi thấy hai track của sequence 03 chỉ được gắn cờ `size_drift` ở cấu hình mới và sequence 02 vẫn có 0 cờ, em chọn 0,01 để nhóm đưa hai trường hợp đó vào danh sách xác minh.

**Kiểm tra trực tiếp trên CVAT.** Em xem xe đỗ track 2 và xe chạy track 7 trên `sequence_02`, `cam01`, frame 10. Các hình chiếu chồng lấn nên em chưa đánh giá chắc độ khớp bằng mắt. Hai lượt đã được ghi vào nhật ký. Sequence 02 có 0 cờ ở cả hai cấu hình, nên đây là hai lượt đối chứng. Mục xác minh một cờ cụ thể sẽ được bổ sung sau khi em xem lại cờ `calib_step` của sequence 01 trên `cam03`, frame 12.

**Dấu hiệu phân biệt calibration và đồng bộ.** Em so xe đỗ với xe chạy trên cùng camera và cùng khoảng frame. Nếu cả hai nhóm lệch cùng hướng và mức tương tự, em ưu tiên kiểm tra calibration. Nếu xe đỗ vẫn khớp, xe chạy lệch dọc theo hướng chuyển động và xe nhanh lệch nhiều hơn, em ưu tiên kiểm tra đồng bộ thời gian.

## 3. Bằng chứng

- `ket-qua/track_health_01.csv` đến `ket-qua/track_health_04.csv` ghi thống kê của 41 track.
- `ket-qua/thresholds.yaml` lưu các ngưỡng nhóm dùng và lý do điều chỉnh.
- `ket-qua/flags_02.csv` có 0 cờ.
- `ket-qua/audit_log.csv` có hai dòng P1 cho track 2 và 7 trên `cam01`, frame 10 của `sequence_02`. Hai dòng được thêm ở commit `1494b15`.

## 4. Exit Ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**  
   Em nghi lệch đồng bộ thời gian giữa camera và LiDAR. Khi hai cảm biến ghi ở hai thời điểm khác nhau, xe chạy đã đổi vị trí trong lúc xe đỗ gần như đứng yên. Em ghi `SNS` nếu nguyên nhân nằm ở đồng bộ cảm biến. Nếu xác nhận khâu ghép frame hoặc timestamp trong quy trình xử lý sai, em ghi `PRC`.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**  
   Sequence 05 là tập giữ lại để kiểm tra ngưỡng trên dữ liệu nhóm chưa dùng để tinh chỉnh. Khóa bằng tag `lock-d27` giúp truy lại đúng phiên bản ngưỡng đã chốt và giữ cho kết quả đánh giá độc lập với quá trình chọn ngưỡng.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể là gì, và dùng một lượt mở ảnh để phân biệt thế nào?**  
   Hai khả năng là ID bị gán sang một xe khác hoặc tâm cuboid của cùng một xe bị đặt sai ở một frame. Em xem point cloud trước và sau bước nhảy để định vị hai xe, rồi dùng một lượt mở ảnh ở frame ngay sau bước nhảy, trên camera thấy rõ hai vị trí. Nếu ID chuyển sang xe khác và cuboid vẫn ôm khít xe đó, em nghi tráo ID. Nếu cụm điểm của xe vẫn ở vị trí hợp lý nhưng cuboid lệch khỏi cụm, em nghi lỗi đặt cuboid.
