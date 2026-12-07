# Lý do chọn từng hàng trong bảng `cases`

- **A 09:00 07/12**: Kiểm tra trường hợp chuẩn ban ngày có cả việc hạn hôm nay (`T2`), việc hạn ngày mai (`T4,T6`) và việc đã xong cùng ngày (`T5`), giúp bắt lỗi quên lọc `!t.done` hoặc chỉ lấy một trong hai ngày.
- **B 02:00 07/12**: Kiểm tra thời điểm sáng sớm trước 07:00 theo giờ Việt Nam để bắt lỗi tính ngày theo UTC (bị lùi sang ngày 06/12).
- **C 09:00 31/12**: Kiểm tra ngày cuối tháng/cuối năm để bắt lỗi tính ngày mai bằng cách cộng `1` trực tiếp vào số ngày (`2026-12-32`) thay vì dùng lịch chuẩn sang `2027-01-01` (`T7`).
- **D 09:00 09/12**: Kiểm tra trường hợp không có việc nào sắp đến hạn (kết quả `''`), đồng thời bắt lỗi không loại việc quá hạn hoặc việc không có hạn (`T8` có `due: null`).
