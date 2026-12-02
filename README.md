# KiloCrisp — Nén Ảnh WebP & AVIF Giữ Nguyên Độ Nét

![KiloCrisp Open Graph Banner](./assets/og-image.png)

**KiloCrisp** là ứng dụng web miễn phí giúp nén hàng loạt ảnh dung lượng lớn (`PNG`, `JPG`, `WebP`, `BMP`) sang định dạng **WebP** và **AVIF** ngay tại trình duyệt bằng **WebAssembly**. Ảnh không bao giờ bị tải lên máy chủ, đảm bảo riêng tư tuyệt đối và giảm mạnh dung lượng nhưng vẫn giữ nguyên độ sắc nét.

---

## Tính năng nổi bật

- **100% Client-Side & Bảo mật tuyệt đối**: Toàn bộ quá trình giải mã và nén ảnh diễn ra cục bộ trên thiết bị người dùng bằng **WebAssembly Web Worker** (có cơ chế tự động fallback khi mở trực tiếp file).
- **Ưu tiên độ nét trước — Dung lượng tối ưu**:
  - Bắt đầu mã hóa ở mức chất lượng cao (`Sharp YUV` cho WebP, `SSIM` + `4:4:4` cho đồ họa AVIF), không làm mờ chi tiết gốc.
  - Tự động tối ưu ngân sách dung lượng cho các file nặng nhiều MB về mức gọn nhẹ mà vẫn giữ độ nét cao.
  - Đấu thầu tự động chế độ Near-Lossless cho ảnh đồ họa/UI phẳng để chọn bản nhỏ hơn.
  - Tự động bảo vệ: nếu ảnh gốc đã tối ưu hơn bản nén thì giữ nguyên file gốc.
- **Tiến trình xử lý trực quan**:
  - Bảng điều khiển tiến độ tổng, đồng hồ đếm thời gian thực, thanh tiến trình và dải thống kê 4 chỉ số (*Tiến độ*, *Dung lượng gốc*, *Sau khi nén*, *Tiết kiệm được*).
  - Pipeline trạng thái chi tiết cho từng ảnh (`Hàng đợi` → `Đọc ảnh` → `WebP` / `AVIF`).
- **So sánh Trước / Sau trực quan**: Kéo thanh trượt trực tiếp trên modal để kiểm chứng độ sắc nét giữa ảnh gốc và ảnh sau nén.
- **Tiện ích thao tác nhanh**: Kéo thả nhiều file, dán trực tiếp bằng `Ctrl+V` / `Cmd+V`, dừng hàng đợi, xóa từng ảnh và tải toàn bộ thành 1 file `.ZIP` có hiển thị `%` đóng gói.

---

## Công nghệ sử dụng

- **Giao diện**: HTML5 + [Tailwind CSS](https://tailwindcss.com/) (Play CDN, utility thuần) + [Lucide Icons](https://lucide.dev/)
- **Bộ nén WebAssembly**: [`@jsquash/webp`](https://github.com/jamsinclair/jSquash) & [`@jsquash/avif`](https://github.com/jamsinclair/jSquash)
- **Đóng gói hàng loạt**: [JSZip](https://stuk.github.io/jszip/)
- **Triển khai tự động**: GitHub Actions + GitHub Pages

---

## Cấu trúc thư mục

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml          # Workflow tự động deploy GitHub Pages khi push lên nhánh main
├── assets/
│   ├── apple-touch-icon.png    # Icon 180×180 cho iOS
│   ├── favicon-32x32.png       # Favicon PNG 32×32
│   ├── favicon.svg             # Favicon vector SVG
│   ├── icon-192.png            # Icon PWA 192×192
│   ├── icon-512.png            # Icon PWA 512×512
│   └── og-image.png            # Ảnh chia sẻ mạng xã hội (Open Graph 1200×630)
├── index.html                  # Ứng dụng KiloCrisp (không cần bước build)
├── site.webmanifest            # Cấu hình Web App Manifest
├── .gitignore
└── README.md
```

---

## Chạy cục bộ (Local Development)

Vì ứng dụng chạy thuần client-side không cần cài đặt `node_modules`, bạn chỉ cần khởi chạy một static server bất kỳ để kích hoạt đầy đủ **Web Worker**:

```bash
python3 -m http.server 8080
```

Sau đó mở trình duyệt tại `http://localhost:8080`.

---

## Tự động Deploy lên GitHub Pages

Dự án đã tích hợp sẵn GitHub Actions workflow tại [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml). Mỗi khi bạn `push` code lên nhánh `main`, GitHub Actions sẽ tự động đóng gói và triển khai phiên bản mới lên GitHub Pages.

### Các bước kích hoạt lần đầu

1. **Khởi tạo Git và đẩy code lên GitHub** (nhánh `main`):
   ```bash
   git init -b main
   git add .
   git commit -m "feat: release KiloCrisp webp & avif image optimizer"
   git remote add origin https://github.com/khoativi/kilocrisp.git
   git push -u origin main
   ```
2. **Bật GitHub Pages bằng GitHub Actions**:
   - Vào repository trên GitHub → chọn **Settings** → **Pages**.
   - Ở mục **Build and deployment → Source**, chọn **GitHub Actions**.
3. **Kiểm tra trạng thái deploy**:
   - Mở tab **Actions**, chọn workflow **Deploy KiloCrisp to GitHub Pages** để xem đường dẫn website sau khi triển khai thành công: https://khoativi.github.io/kilocrisp/
