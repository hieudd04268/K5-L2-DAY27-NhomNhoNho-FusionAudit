# Báo cáo cá nhân Day 27 — Đinh Đức Hiếu

## 1. Thông tin thành viên

- **Họ tên:** Đinh Đức Hiếu
- **MSSV:** 2A202603327
- **Email:** dinhduchieu60@gmail.com
- **Nhóm và vai trò:** NhomNhoNho, P2 – Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ đúng tên tệp)
- **Sequence phụ trách trên CVAT:** `sequence_01`, và `sequence_05` (hold-out)

## 2. Phần việc phụ trách và đóng góp cụ thể

**Môi trường và dữ liệu.** Em dựng repo, giải nén gói thực hành vào `data/` và chạy `check_setup.py`. CVAT local đang ở bản 2.83.0 nên chưa chiếu được cuboid lên ảnh. Em nâng lên v2.85.0, giữ nguyên project Docker `cvat281` để không mất dữ liệu cũ, và sao lưu 3 volume `db`, `data`, `keys` trước khi đổi bản. Sau đó em đóng gói `seq01.zip` ra ngoài repo (`../d27-cvat/`) và tạo task `D27-NhomNhoNho-seq01` kèm cuboid bằng `push_cvat_labels.py`.

**Chạy bộ kiểm tra.** Em chạy `labkit --health` cho 4 sequence và `fusion_checks_l2.py` với ngưỡng nhóm đã chốt. Kết quả là 10 cờ trên sequence 01–04 (2 / 0 / 6 / 2). Em điền cột `checked`/`correct` cho `flags_01.csv`. Sau tag `lock-d27`, em chạy `sequence_05` đúng một lần, ra 5 cờ trong `flags_holdout.csv`, và không sửa ngưỡng.

**Đo độ lệch theo frame.** Bảng sức khỏe chỉ cho trung vị cả sequence, nên không thấy được bước nhảy. Em dùng script nháp `local/residual_table.py` (cùng cách tính với `fusion_checks_l2.py`) để in độ lệch theo từng frame, tách xe đỗ (speed ≤ 1 m/s) với xe chạy. Các số px trong `check_report.md` lấy từ bảng này.

- **Ngưỡng đã đề xuất và con số làm căn cứ:** Em không trực tiếp đề xuất ngưỡng, vì P1 phụ trách phần này. Em kiểm lại `moving_px: 6.0` bằng bảng theo frame. Trên cam01 và cam03 của `sequence_01`, chênh lệch xe chạy − xe đỗ chỉ từ −1,6 đến +3,8 px, kể cả trong đoạn cam03 bị lệch calibration. Vì vậy 6 px đủ cao để `moving_only` không gắn nhầm cờ đồng bộ, mà vẫn bắt được `sequence_03` cam05, nơi chênh lệch là +6,3 đến +13,8 px.
- **Một cờ đã xem trên CVAT:** `sequence_01`, cờ `calib_step` trên **cam03** frame 8–19 (1,10°). Em mở frame 12 cam03 và thấy mọi box, cả xe đỗ lẫn xe chạy, lệch cùng một phía và cùng một khoảng. Số đo: trung vị xe đỗ 17,4 px, xe chạy track 7 lệch 21,5 px. Frame 0–7 chỉ lệch 1,2–2,7 px. Cùng frame đó, cam01 chỉ lệch 2,0–2,2 px. **Cờ đúng**: lỗi calibration cam03 từ frame 8 (SNS).
- **Một lần đổi ý khi thấy số liệu mới:** với cờ `size_drift` track 3 (`sequence_01`), em mở cam01 frame 15 thì thấy box vẫn khớp đuôi xe, nên ban đầu nghĩ cờ sai. Sau đó em đọc `labels.json`: chiều dài nhảy từ 4,35 m (frame 0–9) lên 5,44 m (frame 10–19), rộng và cao giữ nguyên, trong khi xe đứng yên. Ảnh camera trước không thấy vì chiều dài nằm dọc hướng nhìn. Em đổi kết luận thành **cờ đúng (LBL)**, và rút ra rằng lỗi kích thước theo chiều dọc phải kiểm bằng LiDAR hoặc khung 3D, không kiểm được bằng ảnh camera trước.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** so **xe đỗ với xe chạy trên cùng một ảnh**. Ở `sequence_01` cam03, xe đỗ ≈ 17–19 px và xe chạy ≈ 18–22 px, lệch như nhau, có một bước nhảy ở frame 8 rồi giữ nguyên → calibration. Ở `sequence_03` cam05 frame 0–9, xe đỗ chỉ 1,5–3,5 px còn xe chạy 8,8–15,5 px → đồng bộ.

## 3. Bằng chứng

- `ket-qua/flags_01.csv`: 2 cờ, `checked=yes`, `correct=yes`.
- `ket-qua/flags_holdout.csv`: 5 cờ của `sequence_05`, chạy một lần sau tag `lock-d27`, commit `7354326`.
- `ket-qua/audit_log.csv`: 3 dòng P2 của `sequence_01` (frame 12 cam03 track 1 và 7, frame 15 cam01 track 3).
- `ket-qua/check_report.md`: đoạn "Phân biệt đồng bộ và calibration" dùng số px em đo.
- Commit: `cdb1ca7`, `5619338`, `d230032`, `7354326`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là lệch đồng bộ thời gian giữa camera và LiDAR. Nếu là calibration thì xe đỗ cũng phải lệch như xe chạy. Ở đây chỉ vật đang chuyển động bị lệch, vì trong khoảng lệch thời gian xe đã đi thêm một đoạn. Kiểm thêm: độ lệch phải tăng theo tốc độ và nằm dọc hướng chạy. Mã: `SNS` nếu do cảm biến hoặc đồng hồ phần cứng, `PRC` nếu do khâu ghép timestamp khi xử lý dữ liệu.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Ngưỡng được chọn bằng cách nhìn sequence 01–04, nên đo trên chính các sequence đó sẽ cho kết quả đẹp hơn thực tế. Sequence 05 là dữ liệu nhóm chưa thấy. Khóa ngưỡng bằng tag `lock-d27` trước khi chạy giúp kết quả trên seq05 là phép thử thật, và coach truy lại được đúng ngưỡng đã dùng. Nếu thấy kết quả rồi mới sửa ngưỡng thì đó là "học thuộc đáp án".
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (a) **Tráo ID**: hai xe đổi ID cho nhau, nên tâm box của một ID nhảy sang vị trí xe kia. (b) **Đặt sai box** ở một frame: cùng xe nhưng box bị kéo lệch khỏi đám điểm. Em xem khung 3D (không tốn lượt) ở hai frame quanh bước nhảy, rồi dùng một lượt mở ảnh ở frame ngay sau bước nhảy. Nếu box mang ID đó ôm khít một **xe khác**, và ID của xe kia cũng nhảy ngược lại, thì là tráo ID (như track 4 ↔ 6 ở `sequence_03` frame 12, hay track 3 ↔ 8 ở `sequence_05` frame 15). Nếu box nằm lệch khỏi chính chiếc xe cũ, không trùng xe nào, thì là đặt sai box. Cả hai trường hợp đều mã `LBL`.
