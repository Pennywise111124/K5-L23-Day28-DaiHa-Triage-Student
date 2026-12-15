# Cắt lát — Nhóm DaiHa

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số. Lát có mẫu số dưới 30 thì ghi rõ là ít mẫu. Cùng một tập hộp nhãn cho v1 và v2; một hộp tính vào tử số khi `lab_match >= 0` (BEV IoU ≥ 0,3, khớp tham lam, không xét class). Gộp 5 sequence.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Tổng | mọi hộp nhãn | 83,4% (5683/6816) | 79,8% (5438/6816) | Mất 245 TP, không hộp nào được thêm. |
| Khoảng cách 0–10 m | khoảng cách BEV từ tâm hộp nhãn tới xe ego | 92,3% (492/533) | 91,2% (486/533) | Giảm ít (1,1 điểm, mất 6 hộp). |
| Khoảng cách 10–20 m | như trên | 89,2% (1044/1171) | 80,8% (946/1171) | Giảm nhiều nhất theo khoảng cách (8,4 điểm, mất 98 hộp). |
| Class 5 | hộp nhãn có `cls` = 5 | 84,5% (441/522) | 44,3% (231/522) | Giảm 40,2 điểm, mất 210 trên 245 hộp (85,7% tổng phần giảm). |
| Class 1–4 | hộp nhãn có `cls` từ 1 đến 4 | 83,3% (5242/6294) | 82,7% (5207/6294) | Chỉ giảm khoảng 0,6 điểm khi bỏ class 5. |
| < 8 điểm LiDAR | `n_points` < 8, dòng `src=label` trong `support.csv` | 8,2% (73/888) | 8,0% (71/888) | Rất thấp ở cả hai bản, mất 2 hộp: khả năng không do v2. |
| ≥ 30 điểm LiDAR | `n_points` ≥ 30 | 95,4% (3973/4164) | 91,0% (3791/4164) | Mất 182 hộp (74% phần giảm): hộp có nhiều điểm vẫn bị mất. |
| Gần khoảng đứt dữ liệu | trong vòng 2 frame quanh một frame đứt (`ego.json` null) | 88,5% (1127/1274) | 84,8% (1080/1274) | Giảm 3,7 điểm. |
| Xa khoảng đứt dữ liệu | cách khoảng đứt hơn 3 frame (gồm cả sequence_01, không có khoảng đứt) | 82,0% (4235/5163) | 78,5% (4051/5163) | Giảm 3,6 điểm: gần bằng lát gần khoảng đứt. |
| Cuối sequence | frame 40–59 | 76,9% (1448/1884) | 74,6% (1406/1884) | Thấp nhất theo vị trí ở cả hai bản. |
| Khoảng cách ≥ 50 m | như trên | 74,5% (1085/1456) | 74,4% (1083/1456) | Thấp ở cả hai bản, gần như không đổi. |
| sequence_03 | hộp nhãn của sequence_03 | 75,2% (869/1155) | 71,4% (825/1155) | Thấp nhất theo sequence ở cả hai bản. |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

Class 5: recall giảm từ 84,5% (441/522) xuống 44,3% (231/522), mất 210 trong 245 hộp TP (85,7%). Bỏ class 5 ra thì chênh lệch recall gộp còn khoảng 0,6 điểm (83,3% so với 82,7%), nên lát này làm thay đổi kết luận chung. Theo khoảng cách, lát 10–20 m giảm nhiều nhất (8,4 điểm); chưa kiểm xem phần giảm này có trùng với class 5 hay không.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

Lát dưới 8 điểm LiDAR (8,2% và 8,0%), khoảng cách từ 50 m (74,5% và 74,4%), sequence_03 (75,2% và 71,4%) và cuối sequence (76,9% và 74,6%). Lát gần khoảng đứt không thấp hơn lát xa khoảng đứt, nên khoảng đứt chưa giải thích được phần suy giảm. Chưa phân biệt được lát dưới 8 điểm là thưa điểm (SNS) hay nhãn không có điểm (LBL); cần chia theo `n_points` = 0 và 1–7.

## Chi tiết class 5 (v1 so với v2, cùng hộp nhãn)

| Lát (chỉ hộp class 5) | Recall v1 (a/b) | Recall v2 (a/b) | Chênh TP |
| --- | --- | --- | --- |
| Khoảng cách 0–10 m | 92,9% (13/14) | 92,9% (13/14) | 0 (ít mẫu) |
| Khoảng cách 10–20 m | 91,5% (108/118) | 18,6% (22/118) | −86 |
| Khoảng cách 20–30 m | 90,7% (88/97) | 19,6% (19/97) | −69 |
| Khoảng cách 30–50 m | 87,6% (191/218) | 62,4% (136/218) | −55 |
| Khoảng cách ≥ 50 m | 54,7% (41/75) | 54,7% (41/75) | 0 |
| < 8 điểm LiDAR | 12,5% (8/64) | 9,4% (6/64) | −2 |
| 8–29 điểm LiDAR | 93,2% (220/236) | 71,2% (168/236) | −52 |
| ≥ 30 điểm LiDAR | 95,9% (213/222) | 25,7% (57/222) | −156 |
| sequence_01 | 87,4% (132/151) | 39,1% (59/151) | −73 |
| sequence_02 | 88,9% (96/108) | 41,7% (45/108) | −51 |
| sequence_03 | 74,5% (70/94) | 36,2% (34/94) | −36 |
| sequence_04 | 80,8% (59/73) | 38,4% (28/73) | −31 |
| sequence_05 | 87,5% (84/96) | 67,7% (65/96) | −19 |

Nhận xét: phần mất của class 5 xảy ra ở cả 5 sequence, ở khoảng 10–50 m, và chủ yếu ở hộp có từ 30 điểm LiDAR trở lên (156 trên 210), nên không giống thưa điểm. Hộp class 5 gần (0–10 m) và xa (từ 50 m) không đổi, nhưng mẫu nhỏ. Đây mới là giả thuyết về mô hình (MDL); chưa gán mã cho episode nào.