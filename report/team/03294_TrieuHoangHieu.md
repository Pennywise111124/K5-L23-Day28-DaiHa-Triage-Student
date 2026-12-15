# Báo cáo cá nhân — Day 28

- Họ tên: Triệu Hoàng Hiếu; MSSV: 03294; nhóm: DAIHA.
- Vai trò: P3 — Trưởng sửa nhãn kiêm Điều phối; hỗ trợ chuẩn bị bản nháp P4 và bàn giao cho Dũng rà soát, hoàn thiện, tự commit.

## Việc đã thực hiện và kiểm chứng

Đã ghi TEAM.md, kiểm gói dữ liệu bằng check_setup.py đến khi in “Sẵn sàng.”, tạo mẫu DAIHA gồm 40 episode; chạy tái lập v1/v2, các lát và phân tích trọng số bằng script cục bộ. Đã chuẩn bị báo cáo nhóm, đề xuất quyết định và PDF 5 slide. Các đầu ra: ket-qua/metrics_repro.md, slices.md, sample40.json, decision.md, present.pdf và report/team/group_report.md. Chưa đối chiếu mẫu trên giao diện, chưa xác nhận nguyên nhân của 40 episode, chưa kiểm thao tác LiDAR hoặc nộp Git/LMS.

## Kết quả và điều học được

Phần P3: ghép support theo src=label, frame và ID; không có hộp thiếu support. Lát dưới 8 điểm có cùng mẫu số 888 ở hai bản, recall 73/888 → 71/888. Cả hai bản đều thấp nên cần kiểm cảm biến, nhãn và giới hạn mô hình thay vì mặc định v2 là nguyên nhân duy nhất.

Phần P4: tổng hợp recall 83.38% (5683/6816) → 79.78% (5438/6816); class 5 giảm 40,23 điểm; đề xuất Hold để kiểm thêm. Học được rằng số gộp có thể che khuất hồi quy lớn ở một class, và mẫu 40 ưu tiên lỗi cấu trúc không đại diện toàn bộ lỗi.

## Phần chưa hoàn thành

Cập nhật khi đồng bộ để push: GitHub đã có kết quả T4 của nhóm gồm 40 mục khớp mẫu DAIHA và fixes.csv 8 thao tác. Giữ bản sửa nhãn mới của nhóm thay cho quyết định 0 thao tác trước đó. Đây là kết quả nhận từ nhóm, không nhận là Hiếu đã tự xác minh toàn bộ episode hoặc thao tác; các ghi chú thiếu tệp dưới đây mô tả giai đoạn chuẩn bị trước cập nhật này.

Đã chủ động xuất ket-qua/fixes.csv với 0 thao tác vì chưa có sửa nhãn được xác minh LiDAR; lý do tại report/team/quyet_dinh_khong_sua.md. Không coi đây là xác nhận nhãn sạch hay kết quả cải thiện. Phân loại 10 episode được giao, phản biện ít nhất 5 episode, kiểm căn cứ LiDAR, duyệt quyết định và hai mốc tag còn cần thực hiện. Không nhận các mục này là đã hoàn thành.

## Sử dụng AI

AI hỗ trợ chuẩn bị tài liệu và mã tính số tổng hợp; dữ liệu đầu vào được xử lý cục bộ, không đưa ảnh hoặc dòng dữ liệu từng hộp vào chat. Nhóm cần xác nhận việc dùng AI với coach theo RULES.md; kiểm lại bằng evalkit, định nghĩa giao thức và quan sát LiDAR trực tiếp. Đây là bản cần Hiếu đọc và xác nhận trước khi nộp.
