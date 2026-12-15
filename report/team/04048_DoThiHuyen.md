# Báo cáo cá nhân · Day 28

- MSSV: 04048
- Họ và tên: Đỗ Thị Huyền
- Mã nhóm và vai trò: DAIHA, P2 Trưởng phân loại

## Việc đã thực hiện

- T4: tạo mẫu 40 episode bằng `python -m evalkit --sample DAIHA` (`ket-qua/sample40.json`: 18 id, 12 miss, 4 fp, 2 cls, 2 yaw, 2 size trên tổng 1009 episode của v2).
- T4: phân loại 10 episode (mục 11–20), mỗi `evidence` có số và có kiểm chéo v1: 9 MDL, 1 PRC.
- T4: phản biện chéo 5 episode của P3 (mục 21–25).
- T4: hợp nhất `ket-qua/triage.json` của nhóm: đủ 40/40 mục có mã, 40/40 bằng chứng có số, trùng mẫu `sample40.json` (MDL 21, LBL 8, SNS 8, PRC 3).
- T5: đề xuất 2 ứng viên sửa nhãn có căn cứ điểm LiDAR cho P3.
- T6: đếm nguyên nhân trong mẫu và viết phần giới hạn suy luận cho `report/team/group_report.md`.

## Kiểm chứng và điều đã học

Kết quả đã kiểm: trong 7 episode id thuộc phần của mình, 6 episode xảy ra ở frame mà v1 vẫn giữ được ID, với IoU lúc đổi ID là 0,74–0,90, nên được gán MDL. Episode còn lại nằm sát frame đứt dữ liệu, và v1 cũng đổi ID ở đúng frame đó, nên được gán PRC. Cách kiểm: so trạng thái khớp của cùng hộp nhãn ở cùng frame giữa v1 và v2, rồi đếm số ID track nhãn giữ được qua khoảng đứt. Qua frame đứt chỉ giữ được 0–3 ID, trong khi frame thường giữ được 80–85%.

Điều đã học: cùng một loại episode (id) có thể có nguyên nhân khác nhau, nên phải đo từng episode chứ không gán theo loại. Ngoài ra, một episode miss có 0 điểm LiDAR chưa chắc là lỗi nhãn. Ở một episode của P3, cả cung ±15° quanh nhãn mất điểm trong 6 frame, nên nguyên nhân là cảm biến (SNS).

