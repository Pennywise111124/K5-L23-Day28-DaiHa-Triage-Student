# Báo cáo gửi đội mô hình — Nhóm DaiHa

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Recall của v2 giảm là do mô hình chứ không do nhãn: nhãn và dữ liệu cảm biến của hai bản giống hệt nhau, và 210/245 hộp bị mất là class 5 (recall class 5 giảm từ 84,5% xuống 44,3%), chủ yếu ở 10–30 m và ở hộp có từ 30 điểm LiDAR trở lên. Bộ nhãn vẫn có lỗi thật (nhãn trùng, nhãn thiếu, nhãn trên khoảng trống, ID track bị đặt lại qua khoảng đứt dữ liệu), nhưng các lỗi này hạ cả hai bản như nhau và không giải thích được phần chênh lệch.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683 / 6816), v2 = 79,8% (5438 / 6816). Chênh lệch = 3,6 điểm phần trăm. So cùng hộp nhãn và cùng frame giữa hai bản: v2 mất 245 hộp mà v1 khớp và không được thêm hộp nào; 243/245 hộp mất có từ 8 điểm LiDAR trở lên. Kết quả giữ nguyên khi đổi ngưỡng IoU 0,3 sang 0,5 (3,5 điểm, 239 hộp).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 21 | 40 |
| LBL | 8 | 40 |
| SNS | 8 | 40 |
| PRC | 3 | 40 |

Ở 19/21 episode MDL, v1 khớp đúng hộp nhãn hoặc giữ đúng ID ở cùng frame; 2 episode còn lại là dự đoán sai trên khoảng trống chỉ có ở v2 (0–2 điểm trong hộp). Ở 8/8 episode SNS, cả hai bản sót đúng cùng các frame. 3 episode có mã tạm (2 SNS, 1 LBL), giả thuyết còn lại ghi trong `triage.json`.

Giới hạn suy luận: mẫu 40 được chọn có chủ đích, tối đa 24 episode loại id, cls, yaw, size (mẫu thực có 18 id, 12 miss, 4 fp, 2 cls, 2 yaw, 2 size trên tổng 1009 episode). Recall chỉ chịu ảnh hưởng trực tiếp của episode miss. Vì vậy tỉ lệ nguyên nhân trong bảng chỉ mô tả mẫu, không phải đóng góp của từng nguyên nhân vào phần giảm recall. Một số sự kiện xuất hiện hai lần trong mẫu (phía nhãn và phía dự đoán của cùng một lần đổi ID, 3 cặp). Việc quy phần chênh lệch cho MDL dựa trên phép so cùng hộp ở trên, với giả định nhãn và đầu vào cảm biến của hai bản trùng nhau (đã kiểm: cùng 6816 hộp nhãn, cùng tọa độ). Nhóm chưa đủ chứng cứ để chia phần chênh lệch giữa các nguyên nhân MDL nhỏ hơn (class 5 và ghép ID).

## Căn cứ sửa nhãn

`ket-qua/fixes.csv` có 8 thao tác, chọn theo điểm LiDAR, không theo dự đoán v2.

| Thao tác | Lý do | Phép đo LiDAR |
| --- | --- | --- |
| 1 delete_label | Nhãn trùng, track 1 frame | 4/4 điểm BEV trong hộp cũng nằm trong hộp nhãn kia; tâm lệch 0,14 m; 57 và 54 điểm |
| 2 delete_label | Nhãn trùng qua 5 frame, giữ track dài hơn | Tâm lệch 0,1–0,2 m, cùng số điểm ở mọi frame chung (56/56 đến 126/125) |
| 3 set_class | Track giữ ở thao tác 2 đổi class ở 1/10 frame | Chiều cao 2,10 m ở frame đó, bằng 1,96–2,46 m ở 9 frame class 2 còn lại |
| 4 delete_label | Nhãn trùng 2 frame | Tâm hai nhãn lệch dưới 0,1 m, 387–505 điểm trong cả hai hộp |
| 5 split | Track nhãn chuyển sang vật thể khác giữa chừng | Tâm lùi 7,7 m ngược chiều di chuyển, chiều cao nhảy từ 1,42 lên 2,33 m sau 1 frame |
| 6 set_yaw | Yaw nhãn lật ở 1 frame | 349° so với 194° và 188° ở hai frame kề; đặt 3,334 rad (191°); 26 điểm trong hộp |
| 7 delete_label | Nhãn trên khoảng trống, 5 frame | 0 điểm trong hộp và trong bán kính 2 m, dù cùng hướng có 11–252 điểm BEV; kích thước giống hệt cả 5 frame |
| 8 delete_label | Hộp chép nguyên ở frame thiếu ego pose | 3 điểm so với 9–16 ở frame kề; vật thể đi 10,6 m/s nên hộp giữ nguyên là sai vị trí |

Không sửa được bằng 6 thao tác, ghi khuyến nghị: 2 đoạn nhãn thiếu (dự đoán score 0,92–0,99 với 38–5043 điểm trong hộp nhưng không có nhãn trong 5–6 frame); ID track nhãn bị đặt lại qua khoảng đứt. Phần chất lượng nhãn khôi phục: [điền khi coach trả kết quả].

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL: bỏ sót class 5 | Recall class 5 từ 84,5% (441/522) xuống 44,3% (231/522), mất 210/245 hộp; 10–20 m từ 91,5% xuống 18,6%; hộp ≥ 30 điểm từ 95,9% xuống 25,7%; có ở cả 5 sequence | Kiểm lại dữ liệu huấn luyện và ngưỡng của class 5 ở v2; không dùng v2 cho class 5 đến khi recall class 5 ≥ 84,5% | 1 |
| 2 | MDL: ghép ID | IDSW từ 49 lên 94 (27 lên 51 nếu chỉ đếm frame liền kề); 13/18 episode id trong mẫu xảy ra ở frame v1 giữ được ID, phần lớn khi hai vật cách nhau dưới 6 m hoặc đang rẽ | Rà bước liên kết track của v2 (gating, dùng hướng chuyển động) | 2 |
| 3 | PRC: ID nhãn qua khoảng đứt | Qua mỗi frame thiếu ego pose chỉ giữ được 0–3 ID track nhãn (ví dụ 0/47, 0/48), so với 80–85% ở frame thường, ở 4/5 sequence; sau một khoảng đứt có 34/54 nhãn 0 điểm trong 3 frame | Sửa quy trình nối track và căn tọa độ nhãn qua frame thiếu ego pose; tính lại IDSW và Frag sau khi sửa | 2 |
| 4 | SNS: mất cung góc | 8/40 episode SNS, trong đó 6 episode có cả cung ±15° quanh nhãn 0 điểm BEV trong 3–7 frame (frame kề có 224–711 điểm), 2 episode là vật xa hoặc thưa điểm (mã tạm); v1 và v2 sót cùng frame ở cả 8 | Kiểm log cảm biến ở các đoạn này; loại các frame mất cung khỏi phép so mô hình | 3 |
| 5 | LBL: trùng, thiếu, khoảng trống | 8/40 episode; 3 cặp nhãn trùng (tâm lệch dưới 0,2 m), 2 đoạn nhãn thiếu, 1 nhãn trên khoảng trống | Áp 8 thao tác trong `fixes.csv`; bổ sung nhãn cho 2 đoạn thiếu; thêm kiểm tự động nhãn trùng tâm dưới 0,5 m | 3 |

## Recall có trọng số theo class

Trọng số: 2 cho class 4 và 5, 1 cho class 1–3, vì class 4–5 là đối tượng nhỏ và dễ bị tổn thương hơn. Cùng bộ trọng số và cách khớp (BEV IoU ≥ 0,3, khớp tham lam, không xét class) cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83,5% |
| v2 | 6762 | 8658 | 78,1% |

So với recall thường, mức giảm v1 → v2 tăng từ 3,6 lên 5,4 điểm, vì phần mất tập trung ở class 5. Nếu chỉ nhân 3 cho class 5, mức giảm là 8,5 điểm (83,5% xuống 75,1%). IDSW báo riêng: 49 (v1) và 94 (v2).

## Quyết định: Rework mô hình v2 — điều kiện: recall class 5 ≥ 84,5% và IDSW ≤ 49 trên cùng 5 sequence, cùng giao thức

Chi tiết trong `ket-qua/decision.md`.
