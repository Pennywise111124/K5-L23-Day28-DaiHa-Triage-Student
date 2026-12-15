# Tái lập số liệu — Nhóm DaiHa

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0,0 điểm | 5683 / 6816 | Khớp. Dùng cùng giao thức công bố (BEV IoU ≥ 0,3, khớp tham lam, không xét class, cộng tử số và mẫu số của 5 sequence). |
| Recall | v2 | 79,8% | 79,8% | 0,0 điểm | 5438 / 6816 | Khớp, cùng giao thức. Số hộp nhãn bằng nhau ở hai bản (6816), TP giảm 245. |
| Precision | v1 | 96,8% | 96,8% | 0,0 điểm | 5683 / 5869 | Khớp. |
| Precision | v2 | 95,9% | 95,9% | 0,0 điểm | 5438 / 5673 | Khớp. |
| IDSW | v1 | 49 | 49 | 0 | số đếm (tổng 5 sequence: 18+0+12+10+9) | Khớp đúng. IDSW đếm lần pred ID đổi giữa hai lần khớp liên tiếp của cùng một track nhãn, không yêu cầu hai lần khớp ở frame liền kề. |
| IDSW | v2 | 94 | 94 | 0 | số đếm (25+11+22+20+16) | Khớp đúng, cùng cách đếm. |
| Frag | v1 | 207 | 207 | 0 | số đếm (57+26+33+50+41) | Khớp đúng. Frag là số đoạn khớp liên tiếp trừ một trên mỗi track nhãn có ít nhất một lần khớp. |
| Frag | v2 | 225 | 225 | 0 | số đếm (62+32+34+54+43) | Khớp đúng, cùng cách đếm. |

Recall v1 trừ v2 = 83,4% − 79,8% = 3,6 điểm (TP giảm 245 trên cùng 6816 hộp nhãn).

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

Recall và precision là TP / số hộp nhãn và TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện.

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3 (mặc định, giống đội mô hình)
- Cách khớp: tham lam theo IoU, cặp có IoU cao nhất được nhận trước, mỗi hộp khớp tối đa một lần trong cùng frame
- Có xét class không: không (class-agnostic)
- Cách gộp sequence: cộng tử số và mẫu số của 5 sequence rồi mới chia
- Nếu có số không khớp công bố: không có, mọi số ở giao thức mặc định khớp số công bố. Để kiểm kết luận "v2 kém hơn v1" có nhạy với giao thức không, nhóm đổi **một** yếu tố mỗi lần (gộp 5 sequence):

| Phép thử | Bản | Recall (TP / số hộp nhãn) | Precision (TP / số hộp dự đoán) | IDSW | Frag |
| --- | --- | --- | --- | --- | --- |
| Mặc định (IoU 0,3) | v1 | 83,4% (5683 / 6816) | 96,8% (5683 / 5869) | 49 | 207 |
| Mặc định (IoU 0,3) | v2 | 79,8% (5438 / 6816) | 95,9% (5438 / 5673) | 94 | 225 |
| `--iou 0.5` | v1 | 82,1% (5598 / 6816) | 95,4% (5598 / 5869) | 48 | 221 |
| `--iou 0.5` | v2 | 78,6% (5359 / 6816) | 94,5% (5359 / 5673) | 92 | 233 |
| `--consecutive-idsw` | v1 | 83,4% (5683 / 6816) | 96,8% (5683 / 5869) | 27 | 207 |
| `--consecutive-idsw` | v2 | 79,8% (5438 / 6816) | 95,9% (5438 / 5673) | 51 | 225 |

Nhận xét:

- **Ngưỡng IoU.** Nâng từ 0,3 lên 0,5 làm cả hai bản giảm recall khoảng 1,2–1,3 điểm (v1 từ 83,4% xuống 82,1%, v2 từ 79,8% xuống 78,6%). Khoảng cách v1 trừ v2 gần như không đổi: 3,6 điểm (TP giảm 245) thành 3,5 điểm (TP giảm 239). Thứ tự v1 cao hơn v2 giữ nguyên ở cả 5 sequence. Kết luận recall giảm không nhạy với ngưỡng trong khoảng này.
- **Cách đếm IDSW.** Chỉ đếm khi lần khớp trước ở frame liền kề thì IDSW giảm từ 49 xuống 27 (v1) và từ 94 xuống 51 (v2). Vì vậy 22 trong 49 (v1) và 43 trong 94 (v2) lần đổi ID xảy ra sau ít nhất một frame chưa khớp. Dù đếm cách nào, v2 vẫn có IDSW gần gấp đôi v1 (1,92 lần và 1,89 lần), nhưng mức tăng tuyệt đối đổi từ 45 xuống 24.
- **Frag.** Ở IoU 0,5 chênh lệch v2 trừ v1 thu hẹp từ 18 xuống 12 (v1 từ 207 lên 221, v2 từ 225 lên 233). Frag nhạy với ngưỡng hơn recall và IDSW.