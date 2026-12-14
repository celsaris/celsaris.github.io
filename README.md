# celsaris.github.io

Trang chủ chính thức của **Celsaris** (song ngữ EN `/` và JP `/ja/`), sửa lỗi 404 tại `https://celsaris.github.io/`.

## Cách đưa lên GitHub Pages (không ảnh hưởng trang `/tojibo/` sẵn có)

1. Tạo repository public mới tên **`celsaris.github.io`** trong tổ chức `github.com/celsaris`.
2. Push toàn bộ nội dung thư mục này lên nhánh `main` của `github.com/celsaris/celsaris.github.io`:
   ```bash
   cd "/Users/kien86quang/WorkScope/Personal Project/celsaris-site"
   git init -b main
   git add .
   git commit -m "Launch Celsaris homepage (EN and JA)"
   git remote add origin https://github.com/celsaris/celsaris.github.io.git
   git push -u origin main
   ```
3. Vào `Settings → Pages` của repo `celsaris.github.io` và chọn **Source: Deploy from a branch (`main` / `/ (root)`)**.
4. Sau 1–2 phút, `https://celsaris.github.io/` và `https://celsaris.github.io/ja/` sẽ live, còn repo `celsaris/tojibo` vẫn tiếp tục chạy bình thường tại `https://celsaris.github.io/tojibo/` và `/tojibo/ja/`.
