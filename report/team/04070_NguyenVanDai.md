# Báo cáo cá nhân · Day 28

- MSSV: 04070
- Họ và tên: Nguyễn Văn Đại
- Mã nhóm và vai trò: DAIHA, P1 Trưởng đánh giá

## Việc đã thực hiện

- **T2, tái lập số liệu** (`ket-qua/metrics_repro.md`): chạy `python -m evalkit --metrics all` cho v1 và v2, điền bảng gộp và hai bảng theo sequence, mọi tỉ lệ có tử số/mẫu số. Số của nhóm khớp số công bố: recall v1 83,4% (5683/6816), v2 79,8% (5438/6816); precision 96,8% (5683/5869) và 95,9% (5438/5673); IDSW 49 và 94; Frag 207 và 225. Thử độ nhạy, mỗi lần đổi một yếu tố: với `--iou 0.5` recall vẫn chênh 3,5 điểm (239 hộp); với `--consecutive-idsw` IDSW còn 27 và 51.
- **T3, cắt lát** (`ket-qua/slices.md`): viết script cục bộ (không commit) tính recall v1 và v2 trên cùng tập hộp nhãn theo khoảng cách, class, số điểm LiDAR, khoảng đứt dữ liệu, vị trí trong sequence và từng sequence, kèm số hộp mất, được và chênh TP; thêm bảng chi tiết riêng cho class 5. Gửi giả thuyết class 5 cho P2 trước T4.
- **T4, phân loại** (`ket-qua/triage.json`, mục 1–10): phân loại 10 episode (7 id, 2 yaw, 1 cls) kèm kiểm chéo v1 bằng `python -m evalkit --episodes sequence_0N --v1`. Kết quả: 5 MDL, 4 LBL, 1 SNS, mỗi `evidence` có số. Phản biện chéo 5 episode của P2 (mục 11–15).
- **T6, recall có trọng số theo class** (`report/team/group_report.md`): chọn trọng số 2 cho class 4–5 và 1 cho class 1–3, dùng cùng bộ trọng số và cùng cách khớp cho v1 và v2. Kết quả: v1 83,5% (7231/8658), v2 78,1% (6762/8658).
- **Trình bày:** slide 2 (số liệu tái lập) và slide 3 (các lát) trong `ket-qua/present.pdf`.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** recall v1 trừ v2 là 3,6 điểm, tức v2 mất 245 hộp TP trên cùng 6816 hộp nhãn và không có hộp nào được thêm. Cách kiểm: so trạng thái khớp của từng hộp nhãn giữa hai bản, rồi tách theo class. Class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), mất 210/245 hộp (85,7%). Bỏ class 5 ra thì recall chỉ chênh khoảng 0,6 điểm (83,3% so với 82,7%). Tổng chênh TP của mỗi họ lát (khoảng cách, class, số điểm, sequence) đều cộng lại đúng −245, nên các lát nhất quán với số gộp.

**Điều đã học:**

1. Một chỉ số gộp che nguyên nhân: một class chiếm gần 86% phần giảm. Recall có trọng số làm khoảng cách tăng từ 3,6 lên 5,4 điểm, nên kết luận phụ thuộc vào việc class nào được coi là quan trọng.
2. Hai bản dùng cùng bộ nhãn, nên phần chênh lệch trên cùng hộp nhãn không do lỗi nhãn gây ra. Bộ nhãn vẫn có lỗi thật: 4/10 episode của tôi là LBL. Nhưng các lỗi đó hạ cả hai bản như nhau.
3. Phần mất của class 5 có ở cả 5 sequence, ở khoảng 10–50 m, và chủ yếu ở hộp có từ 30 điểm LiDAR trở lên (156/210). Vì vậy thưa điểm và khoảng đứt dữ liệu không giải thích được.
4. Cùng một loại episode có thể có nguyên nhân khác nhau: 7 episode id của tôi được gán MDL, LBL và SNS tùy số đo. Mẫu 40 ưu tiên id, cls, yaw, size nên tỉ lệ nguyên nhân trong mẫu không dùng để ước lượng đóng góp vào phần giảm recall.