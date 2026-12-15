# Chốt hướng xử lý — Hiếu, nhóm DAIHA

**Ghi chú lịch sử, đã được thay thế khi đồng bộ Git:** quyết định 0 thao tác bên dưới được ghi trước khi nhóm cung cấp kết quả T4/T5. Remote sau đó có triage.json đủ 40 mục và fixes.csv 8 thao tác; bản fixes.csv của nhóm được giữ nguyên khi hợp nhất. Không dùng ghi chú này làm căn cứ mô tả fixes.csv hiện tại. Chất lượng từng thao tác vẫn cần nhóm/coach xác minh; việc giữ tệp không có nghĩa Hiếu đã tự thực hiện kiểm LiDAR.

Hiếu yêu cầu tự chốt phần việc P3/P4. Quyết định làm việc hiện tại là **Hold mô hình v2**, giữ nguyên nhãn và xuất `ket-qua/fixes.csv` chỉ có tiêu đề, **0 thao tác**. Không hiểu đây là xác nhận đồng thuận của cả nhóm hoặc kết luận của coach.

## Căn cứ

- Recall tái lập giảm từ 5683/6816 xuống 5438/6816, mất 245 TP trên cùng tập hộp nhãn.
- Class 5 chiếm 210/245 phần giảm; 156/210 TP mất của class này thuộc hộp có ít nhất 30 điểm LiDAR. Những số này không đủ xác định nhãn sai hay mô hình sai cho từng episode.
- IDSW tăng 49 → 94; kết luận theo dõi suy giảm vẫn còn khi đổi cách đếm sang các frame liền kề (27 → 51).
- Chưa có thao tác cụ thể được xác minh bằng quan sát LiDAR, nên không đổi nhãn để tăng chỉ số hay khớp dự đoán v2.

## Ý nghĩa của 0 thao tác

Đây là lựa chọn không sửa khi chưa đủ chứng cứ, không phải kết quả đã kiểm hết nhãn và không phải tuyên bố dữ liệu sạch. Chưa có số chất lượng nhãn trước/sau từ coach, nên không báo phần khôi phục. Quy định giới hạn tối đa 30 thao tác không đồng nghĩa phải tạo đủ 30; việc có được tính điểm phần sửa nhãn khi nộp 0 thao tác phụ thuộc coach.

## Giới hạn hồ sơ

40 episode mới có số đo tự động; chưa có nguyên nhân được xác minh và phản biện đầy đủ. Không tạo `triage.json` giả để vượt kiểm cấu trúc. Hồ sơ T4 vẫn thiếu; không thể gọi cả bài là hoàn tất hoặc gắn tag cuối như bộ bài đủ kết quả.

Xem xét lại Hold sau khi có phân loại 40/40 có bằng chứng số, kiểm v1/v2 trên cùng hộp/frame, kiểm LiDAR ứng viên LBL và thống nhất tiêu chí chấp nhận. Nếu sau đó tìm được thao tác có căn cứ, chỉ cập nhật fixes.csv trước mốc nộp một lần; không thay tag đã nộp.
