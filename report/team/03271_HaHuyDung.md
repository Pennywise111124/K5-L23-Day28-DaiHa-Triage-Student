# Báo cáo cá nhân · Day 28

- MSSV: 03271
- Họ và tên: Hà Huy Dũng
- Mã nhóm và vai trò: DAIHA, P4 Trưởng báo cáo

## Việc đã thực hiện

- **T6, nhận bàn giao P4:** nhận gói bàn giao bản nháp (`group_report.md`, `decision.md`, `present.pdf`, đề xuất Hold, 0 thao tác sửa) do Hiếu chuẩn bị với AI hỗ trợ. Đối chiếu với repo thì thấy bản đã commit mới hơn: có `triage.json` 40/40 và `fixes.csv` 8 thao tác, quyết định đã chuyển sang Rework. Vì vậy tôi giữ bản trong repo và không chép đè gói nháp.
- **T6, rà soát hồ sơ cuối** (`report/team/group_report.md`, `ket-qua/decision.md`, `ket-qua/present.pdf`): kiểm chéo số trong báo cáo, quyết định và 5 slide với các tệp nguồn T2–T5 (kết quả ở mục dưới).

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** số liệu trong hồ sơ T6 khớp với tệp nguồn.

- `triage.json` có 40/40 mục; tập `ep` trùng khớp hoàn toàn với 40 mục trong `sample40.json` (tổng 1009 episode của v2).
- Số đếm nguyên nhân tính lại từ `triage.json` là MDL 21, LBL 8, SNS 8, PRC 3. Kết quả này khớp bảng trong báo cáo nhóm và slide 4.
- `fixes.csv` có 8 thao tác: 5 delete_label, 1 set_class, 1 split, 1 set_yaw. Số này khớp bảng "Căn cứ sửa nhãn" và dòng "Sửa 8 nhãn" ở slide 4.
- Slide 3 ghi "hộp ≥ 30 điểm: 95,4% → 91,0%", còn báo cáo ghi "95,9% → 25,7%". Hai số này không mâu thuẫn. Theo `slices.md`, số thứ nhất tính trên mọi class (3973/4164 → 3791/4164). Số thứ hai chỉ tính class 5 (213/222 → 57/222).

**Cách kiểm:** đọc trực tiếp `triage.json`, `sample40.json` và `fixes.csv` bằng script ngắn để đếm lại. Trích chữ từ `present.pdf` rồi so từng con số với `slices.md` và `metrics_repro.md`.

**Điều đã học:**

1. Một con số cần đi kèm mẫu số và phạm vi. Cùng nhãn "hộp ≥ 30 điểm" mà hai số khác hẳn nhau, vì một số tính trên mọi class, một số chỉ tính class 5. Báo cáo phải ghi rõ lát nào để người đọc không hiểu nhầm.
2. Quyết định phải đi theo bằng chứng. Gói nháp đề xuất Hold khi chưa có phân loại và kiểm LiDAR. Khi đã có 40/40 mã nguyên nhân và 8 thao tác có số đo LiDAR, nhóm có đủ căn cứ để chọn Rework v2 với điều kiện cụ thể: class 5 ≥ 84,5%, recall ≥ 83,4%, IDSW ≤ 49.
3. Tỉ lệ nguyên nhân trong mẫu 40 không phải đóng góp vào phần giảm recall, vì mẫu được chọn có chủ đích (ưu tiên id, cls, yaw, size). Phần giới hạn suy luận trong báo cáo nhóm phải nói rõ điều này.
