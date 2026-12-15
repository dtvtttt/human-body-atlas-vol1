# DTV Human Body Visual Atlas — Tập 1: Bộ Khung & Vận Động (GitHub Pages)

Gói học liệu web tương tác song ngữ (Anh – Việt) cho **DTV Education (`dtvedu.id.vn`)**, đã tách riêng thư mục ảnh `images/` để tải cực nhanh và nhúng vào Google Sites chỉ bằng **1 dòng link URL**.

## Cấu trúc thư mục
- `index.html`: Trang Web Atlas tương tác Tập 1 (chỉ ~50 KB mã thuần, không chứa Base64).
- `images/`: 6 hình giải phẫu 3D chuẩn nét + logo `dtv_logo.png`.
- `.nojekyll`: Giúp GitHub Pages xuất bản ngay lập tức, không bị lỗi đường dẫn.

## Hướng dẫn 4 bước đưa lên GitHub Pages & nhúng vào Google Sites
1. **Tạo kho mới trên GitHub:** Đăng nhập [github.com](https://github.com) → bấm **New repository** → đặt tên ví dụ `human-body-atlas-vol1` → chọn **Public** → bấm **Create repository**.
2. **Tải file lên:** Trong kho vừa tạo, bấm **uploading an existing file** → giải nén file ZIP này rồi kéo thả toàn bộ `index.html`, `.nojekyll` và thư mục `images` vào → bấm **Commit changes**.
3. **Bật GitHub Pages:** Vào tab **Settings** → chọn mục **Pages** ở cột trái → mục **Branch** chọn `main` và `/ (root)` → bấm **Save**. Chờ 1–2 phút sẽ hiện đường link dạng:
   `https://<ten-github-cua-thay>.github.io/human-body-atlas-vol1/`
4. **Nhúng vào `dtvedu.id.vn` (Google Sites):** Mở trang cần đặt bài → chọn **Chèn (Insert) → Nhúng (Embed) → Theo URL (By URL)** → dán đường link GitHub Pages ở trên → chọn **Toàn bộ trang (Whole page)** → kéo rộng khung hiển thị là xong!
