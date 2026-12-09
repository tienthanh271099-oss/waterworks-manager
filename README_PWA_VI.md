# WATERWORKS MANAGER 0.3 — PWA cho iPhone

## Có gì trong gói
- `index.html`: ứng dụng web.
- `manifest.webmanifest`: cấu hình cài lên màn hình chính.
- `sw.js`: cache tài nguyên để mở lại khi offline sau lần tải đầu.
- `icon-192.png`, `icon-512.png`: biểu tượng ứng dụng.

## Cài bằng iPhone, không cần máy tính
1. Tải ZIP và mở trong ứng dụng Tệp (Files) để iPhone giải nén.
2. Trên Safari, đăng nhập GitHub và tạo repository Public tên `waterworks-manager`.
3. Trong repository chọn Add file > Upload files.
4. Tải lên 5 tệp nằm trực tiếp trong thư mục `waterworks_pwa_v03` (không tải thư mục ZIP): `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
5. Chọn Commit changes.
6. Vào Settings > Pages. Ở Build and deployment chọn Deploy from a branch; Branch `main`, folder `/(root)`, nhấn Save.
7. Chờ GitHub Pages xuất bản. Địa chỉ thường có dạng `https://TEN-GITHUB.github.io/waterworks-manager/`.
8. Mở địa chỉ đó bằng Safari. Nhấn nút Chia sẻ > Add to Home Screen (Thêm vào MH chính). Bật Open as Web App nếu xuất hiện, rồi nhấn Add.

## Chức năng PWA
- Bóc tách thủ công, tìm kiếm, lọc, trạng thái chờ duyệt/đã duyệt.
- Nhập CSV, xuất CSV tương thích Excel; dùng chức năng in của trình duyệt để lưu/in PDF.
- Danh mục vật tư và nhập/xuất kho.
- Nhật ký thi công.
- Lưu và mở PDF Shop trong bộ nhớ IndexedDB của trình duyệt.
- Checklist kiểm tra và tra cứu đường kính tham khảo.
- Sao lưu/khôi phục dữ liệu nghiệp vụ JSON.
- Cache ứng dụng để hỗ trợ mở offline sau khi tải lần đầu.

## Lưu ý
- Đây là PWA chạy cục bộ trên thiết bị; chưa kết nối tài khoản Supabase, đồng bộ nhiều thiết bị hay AI đọc bản vẽ. Không coi số liệu demo/AI là hồ sơ nghiệm thu.
- Dữ liệu nghiệp vụ lưu trong localStorage của Safari; PDF Shop lưu trong IndexedDB. Sao lưu JSON hiện không bao gồm các tệp PDF Shop, vì vậy hãy giữ bản PDF gốc trong Files/iCloud Drive.
- Xóa dữ liệu website/lịch sử Safari, dùng chế độ riêng tư hoặc gỡ dữ liệu trang có thể làm mất dữ liệu ứng dụng. Sao lưu thường xuyên.
- Để cài như PWA, website phải được host bằng HTTPS. GitHub Pages cung cấp HTTPS.
- Tệp `index.html` có thể được mở trực tiếp để xem thử, nhưng tính năng cài PWA/offline cần host HTTPS.
