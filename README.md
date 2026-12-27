# CHU DANG THU CHI — Android Native Offline

Ứng dụng Android native Kotlin + Jetpack Compose + Room/SQLite. Không khai báo quyền Internet; dữ liệu giao dịch lưu cục bộ trên thiết bị.

## Đã triển khai trong mã nguồn
- Tổng quan thu, chi, chênh lệch tuần và giao dịch gần đây.
- Thêm, sửa, xóa giao dịch thu/chi.
- Tìm kiếm theo ghi chú/danh mục; lọc loại giao dịch và khoảng ngày.
- Quản lý danh mục thu và chi (thêm, đổi tên, xóa).
- Báo cáo tháng: tổng thu/chi, chênh lệch, biểu đồ chi theo ngày và cơ cấu chi theo danh mục.
- Xuất JSON và nhập JSON; hỗ trợ JSON backup của app và cấu trúc website `{ cats, txs }`.
- Room migration 1→2 không xóa bảng giao dịch.
- Logo CHÚ ĐĂNG do người dùng cung cấp đã được tích hợp làm launcher icon; logo ngang được đóng gói trong drawable-nodpi.

## Mở và build APK
1. Cài Android Studio stable và Android SDK Platform 35.
2. Giải nén ZIP, mở thư mục dự án `CHU_DANG_THU_CHI_Android` bằng Android Studio.
3. Chờ Gradle Sync. Nếu Android Studio hỏi cài Build Tools/SDK Platform 35, chọn cài đặt.
4. Chọn **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. APK debug: `app/build/outputs/apk/debug/app-debug.apk`.

## Cài đặt
Chép APK sang điện thoại Android, mở file APK và cho phép cài ứng dụng từ nguồn được chọn nếu Android yêu cầu.

## Ký APK phát hành
Trong Android Studio: **Build → Generate Signed Bundle / APK → APK**, tạo keystore riêng và lưu an toàn. Không chia sẻ keystore hoặc mật khẩu. Bản debug chỉ dùng thử, không phải bản phát hành cuối.

## Dữ liệu cũ từ website
Trước khi chuyển, vào website và xuất JSON backup. Trong app chọn **Sao lưu → Nhập bản sao lưu JSON**. Trình nhập nhận diện cấu trúc `{ cats, txs }` (nếu các trường đúng như cấu trúc đã biết trong website) và ánh xạ tên danh mục. Hãy kiểm tra số giao dịch và tổng tiền sau khi nhập. Không xóa dữ liệu website cho đến khi xác minh bản native.

## Thông tin kỹ thuật
- Application ID: `vn.chudang.thuchi`
- Min SDK: 26 (Android 8.0)
- Compile/Target SDK: 35
- Kotlin, Jetpack Compose Material 3, Room, Gson
- Không có INTERNET permission; tính năng dữ liệu cục bộ hoạt động offline.


## Quy định bắt buộc về logo và icon
- `icon.jpg` người dùng gửi là nguồn duy nhất cho launcher icon.
- `logo.jpg` người dùng gửi là nguồn duy nhất cho logo thương hiệu trong app.
- Không tạo mới, vẽ lại, stylize, đổi màu, thay hình, hoặc dùng biểu tượng thay thế.
- Chỉ resize kỹ thuật để tạo các kích thước Android; giữ tỷ lệ, không crop, không bóp méo, không sửa nội dung.
- Hai tệp gốc được giữ nguyên byte trong `res/drawable-nodpi/chudang_icon_original.jpg` và `chudang_logo_original.jpg`.
