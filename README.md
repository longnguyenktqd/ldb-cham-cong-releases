# Chấm công cửa hàng LDB

## Mới trong LDB 1.0.24

- Nhắc đối soát cuối tháng, mở nhanh công/lương và báo cáo kế toán.
- Nhập nhiều nhân viên bằng cách dán từ Excel hoặc CSV UTF-8, có xem trước, che PIN và chống trùng; không ghi đè nhân viên cũ.
- Nhân viên xin nghỉ hoặc đổi giờ ca của mình; quản lý duyệt có lý do. Giữ lịch sử, không tự sửa giờ chấm hoặc trừ lương.
- Danh sách kiểm tra bàn giao: nhân viên, ca hoàn chỉnh, Excel, sao lưu, thử phục hồi và email.
- Dịch vụ Gmail đã sửa tương thích tên mẫu LDB-KE-TOAN-… và giữ mẫu cũ. Admin riêng có thống kê hạn mức và trạng thái tổng hợp.

### Quyền email
Mã khách cũ giữ nguyên quyền tự gửi và danh sách nhận hiện có (tối đa 10). Mã năm/gói riêng cấp mới vẫn tải Excel và gửi ngay; lịch tự gửi ngày 1 dành cho mã trọn đời cấp mới. Mã mới tối đa 2 địa chỉ nhận. Máy cần chạy và có mạng; máy tắt hoặc mất mạng sẽ gửi bù khi mở lại. Hạn mức Gmail tính theo người nhận, không phải số cửa hàng.

### Cập nhật giữ dữ liệu
Sao lưu trước. Chạy LDB-Cai-Dat-Cham-Cong-1.0.24.exe trên đúng máy và Windows đang dùng. Không tự gỡ hoặc xóa dữ liệu cũ. Giữ dữ liệu, ảnh, mã kích hoạt và cách tính lương; không cần cấp lại mã chỉ vì cập nhật. Kiểm tra lại dữ liệu và bản quyền sau cài.

Đã kiểm tra hồi quy, nâng cấp trong vùng riêng và kiểm tra mẫu Excel trên dịch vụ Google thật bằng dữ liệu giả, không gửi thư. Bộ cài chưa có chứng thư nhà phát hành Windows nên có thể vẫn có cảnh báo danh tiếng tải xuống.

Website: https://pmchamcong.pages.dev/ · Hỗ trợ/Zalo: 0355636456.

Tải bộ cài và PDF tại [bản phát hành mới nhất](https://github.com/longnguyenktqd/ldb-cham-cong-releases/releases/latest).
