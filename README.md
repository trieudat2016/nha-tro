# Vỏ PWA "Nhà Trọ KG"

Thư mục này là một trang tĩnh rất nhỏ: nó chỉ mở ứng dụng Apps Script bên trong một iframe toàn màn hình, để thêm vào màn hình chính điện thoại và mở như app (không có thanh địa chỉ).

## Đổi địa chỉ ứng dụng
Mở `index.html`, sửa hằng số `APP_URL` (đường dẫn `.../exec` của bản triển khai Apps Script). Sau khi sửa, tăng số phiên bản `CACHE` trong `sw.js` (ví dụ `v2`) để điện thoại nhận bản mới.

Lưu ý: bản triển khai Apps Script phải đặt "Ai có quyền truy cập" phù hợp và code server dùng `setXFrameOptionsMode(ALLOWALL)` (đã có trong `src/Code.js`).

## Đăng lên GitHub Pages
1. Tạo repo GitHub, đưa nội dung thư mục `pwa/` lên (file `index.html` ở gốc repo, hoặc để nguyên thư mục `pwa/`).
2. Vào Settings > Pages > Source: chọn nhánh `main` và thư mục `/ (root)` (hoặc `/docs` nếu đổi tên `pwa` thành `docs`).
3. Mở `https://<tên-github>.github.io/<tên-repo>/` trên điện thoại:
   - Android (Chrome): menu ⋮ > "Cài đặt ứng dụng" / "Thêm vào màn hình chính".
   - iPhone (Safari): nút Chia sẻ > "Thêm vào Màn hình chính".

## Tạo lại icon
`node pwa/tools/make-icons.js` (chỉ dùng thư viện có sẵn của Node).

## Hạn chế
- Trên iOS, trang trong iframe khác nguồn có thể bị chặn lưu cookie/bộ nhớ trình duyệt, nên đăng nhập Google hoặc ghi nhớ trạng thái có thể không giữ được; nếu gặp, dùng bản mở trực tiếp trên Safari.
- Cần có mạng để dùng; chỉ phần vỏ được lưu offline.
