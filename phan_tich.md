# Nguyên nhân gốc rễ

## 1. Ứng dụng chưa tích hợp Spring Security
- Project hiện tại **không có dependency `spring-boot-starter-security`**.
- Do đó, Spring Boot không tự động áp dụng bất kỳ cơ chế bảo mật nào.
- Mọi request HTTP đều được chuyển thẳng đến Controller mà không qua bước xác thực.

## 2. Cấu hình Controller mặc định
- `ProductController` định nghĩa endpoint `/products` trả về danh sách sản phẩm.
- Vì không có lớp bảo mật nào chặn trước, bất kỳ ai có URL `/products` đều có thể gọi trực tiếp và nhận dữ liệu.

## 3. Hệ quả
- Toàn bộ dữ liệu sản phẩm trong kho được hiển thị công khai.
- Không có cơ chế đăng nhập hay kiểm tra quyền truy cập.
- Đây là một **lỗ hổng bảo mật nghiêm trọng**, vì dữ liệu nhạy cảm có thể bị lộ ra ngoài.

# Kết luận
Nguyên nhân chính khiến `/products` truy cập được mà không cần đăng nhập là:
- **Ứng dụng chưa tích hợp Spring Security** -> không có lớp bảo mật mặc định.
- **Không có quy tắc xác thực hoặc phân quyền** -> mọi request đều được xử lý trực tiếp bởi Controller.

Để khắc phục, cần bổ sung Spring Security và cấu hình yêu cầu đăng nhập cho các endpoint quan trọng.
