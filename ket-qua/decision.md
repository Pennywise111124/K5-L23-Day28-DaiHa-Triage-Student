# Quyết định — Nhóm DaiHa

Giao thức đo: BEV IoU ≥ 0,3, khớp tham lam, không xét class, gộp 5 sequence bằng cách cộng tử số và mẫu số. Quyết định cho bộ nhãn dựa trên mẫu 40 episode và các phép đo toàn sequence ghi trong từng dòng.

| Đối tượng | Quyết định | Lý do bằng số | Điều kiện |
| --- | --- | --- | --- |
| Mô hình v2 | Rework | Recall 79,8% (5438/6816) so với 83,4% (5683/6816) của v1; class 5 từ 84,5% (441/522) xuống 44,3% (231/522), chiếm 210/245 hộp mất; IDSW 94 so với 49; nhãn và đầu vào hai bản giống nhau | Release khi recall class 5 ≥ 84,5%, recall gộp ≥ 83,4%, IDSW ≤ 49 trên cùng 5 sequence và cùng giao thức; giữ v1 trong thời gian làm lại |
| Bộ nhãn sequence_01 | Rework | Trong mẫu có 2 nhãn trùng (tâm lệch 0,14 m và 0,1–0,2 m) và 1 đoạn nhãn thiếu 6 frame (dự đoán có 38–419 điểm) | Áp thao tác 1–3 trong `fixes.csv`, bổ sung đoạn nhãn thiếu, chạy kiểm nhãn trùng tâm dưới 0,5 m cho cả sequence |
| Bộ nhãn sequence_02 | Hold | Không có lỗi nhãn đã xác nhận trong mẫu; qua 3 khoảng đứt chỉ giữ 0/14, 0/8, 0/11 ID track nhãn (bình thường 80–85%) | Release sau khi nối lại ID track nhãn qua khoảng đứt và IDSW tính lại không đổi chiều kết luận |
| Bộ nhãn sequence_03 | Rework | Sau frame đứt 21, 53/53 track nhãn mang ID mới và 34/54 nhãn bắt đầu từ frame đó có 0 điểm LiDAR trong 3 frame sau, dù cùng hướng có 46–317 điểm | Căn lại tọa độ nhãn sau khoảng đứt; Release khi tỉ lệ nhãn 0 điểm ở các frame đó về mức của frame thường |
| Bộ nhãn sequence_04 | Hold | 1 lỗi yaw nhãn trong mẫu (349° so với 194° và 188° ở hai frame kề); qua 2 khoảng đứt giữ 0/28 và 0/25 ID | Áp thao tác 6, nối lại ID qua khoảng đứt; đo chiều dài đám điểm cho 1 nhãn class 3 ở 58–67 m chưa kiểm được |
| Bộ nhãn sequence_05 | Rework | Trong mẫu có 1 nhãn trùng, 1 track nhãn đổi vật thể giữa chừng (tâm lùi 7,7 m, cao thêm 0,9 m), 1 nhãn trên khoảng trống (0 điểm trong 5 frame), 1 đoạn nhãn thiếu 5 frame (1643–5043 điểm trong hộp dự đoán); qua 4 khoảng đứt đã đo chỉ giữ 0/47, 0/37, 0/16 và 1/23 ID | Áp thao tác 4, 5, 7, 8; bổ sung đoạn nhãn thiếu; nối lại ID qua khoảng đứt |
