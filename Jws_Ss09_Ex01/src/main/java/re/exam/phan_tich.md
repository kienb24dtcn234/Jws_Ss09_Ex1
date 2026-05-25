# Phân tích: Tại sao không dùng System.out.println() trên Production

- **Thiếu ngữ cảnh:** Không có Timestamp, Thread, Class name — khi lỗi xảy ra không biết lúc nào, ở đâu, ai gọi.
- **Hiệu suất kém:** Là lệnh đồng bộ (synchronous), khóa tài nguyên khi nhiều request đồng thời, làm chậm ứng dụng.
- **Mất dữ liệu:** Dữ liệu in ra console mất hoàn toàn khi restart server, không lưu vào file để kiểm toán.
