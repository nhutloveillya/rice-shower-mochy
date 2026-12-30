# Rice Shower · Midnight Rose (Mochy Music Look Module)

Custom **appearance/look module** cho **Mochy Music**, lấy cảm hứng từ **Rice Shower** (*Uma Musume*), kết hợp hài hoà:
- **Retro Media Player (WMP / Winamp vibe)**: thanh tua **pixel-LED AGSL** (`shaders/rice_progress.agsl`) kèm nút kéo 3D kim loại, khung màn hình LCD quét dòng cho visualizer & lời bài hát, khay điều khiển phím nổi bevel cổ điển (`deck_wmp.png`), nút Play/Pause pha lê hồng mâm xôi và thanh dock tiện ích 4 nút ở đáy (`dock_wmp.png`).
- **Kawaii UI**: 12 sticker Rice Shower die-cut (kèm **GIF máy nhạc động** `sticker_jukebox.gif`), hỗ trợ hiển thị **2 sticker cùng lúc** (sticker chính góc phải + sticker phụ ở giữa), **tự khớp đúng tỉ lệ gốc (`fit: "fit"`) nên không bị cắt ảnh**, GIF giơ ngón cái khi thả tim và hiệu ứng `Umazing!`.
- **Y2K & Pixel Art**: khung cửa sổ `RICE_SHOWER.EXE` / `RICE_GALLERY.DAT`, lớp kính mờ `rice_glass.agsl`, nền lưới pixel và toàn bộ icon / nút bấm pixel căn giữa tuyệt đối.
- **1 giao diện Player duy nhất**: đã bỏ giao diện phụ *Starlight Vampire* để module gọn gàng, sạch sẽ và đồng nhất tông **Midnight Rose**.

---

## 1. Bảng màu chủ đạo

| Vai trò | Mã màu | Sử dụng |
|---|---|---|
| Primary Blue | `#384A86` | Viền chính, khung LCD/chassis, nút phụ, outline `theme` |
| Accent Rose/Magenta | `#CA3E6D` | Màu nhấn chính, LED thanh tua, nút Play/Pause/Like, pill nav bar |
| Deep Midnight Ink | `#12162A` | Viền pixel & bóng đổ cứng |
| Twilight Indigo Surface | `#1D2442` | Nền thẻ, sheet, thanh mini player, menu bong bóng |
| Deep LCD Screen | `#0C1022` | Nền màn hình visualizer, lyrics ticker, status badge & rãnh progress |
| Soft Periwinkle | `#B8C5F2` | Chữ phụ, icon chưa bật, viền nhấn nhẹ |
| Blush Rose Petal | `#F5B8CC` | Highlight LED, tên nghệ sĩ trên mini player/lock screen |
| Crisp Porcelain Ink | `#F7F3FA` | Tiêu đề & chữ chính |

---

## 2. Typography (hỗ trợ đầy đủ dấu tiếng Việt)

- **Font chính toàn app (`manifest.json → font`, `scope: "app"`):**
  - `fonts/ChakraPetch-Medium.ttf` (`regular`)
  - `fonts/ChakraPetch-Bold.ttf` (`bold`)
- **Font pixel hiển thị (LCD status badge, nhãn Y2K):**
  - `fonts/VT323-Regular.ttf`

---

## 3. Thay đổi chính ở v1.4.0

- **Toàn bộ góc vuông sắc nét (0 radius)**: đặt `"corners": "square"`, `"thumbnailCornerRadius": "0"`, `"coverShape": "square"`, đưa mọi `corner` / `thumbCorner` / `buttonCorner` / `coverCorner` / `rowCorner` về `0`, và dựng lại toàn bộ khung/nút pixel (`btn_*.png`, `deck_wmp.png`, `dock_wmp.png`, `viz_frame.png`, `lyrics_box_slim.png`, `cover_sticker_frame.png`, `rice_bar.agsl`, `rice_progress.agsl`) theo góc vuông 90°.
- **Bỏ hiệu ứng quét trắng → thay bằng hiệu ứng & icon lấp lánh**:
  - Loại bỏ toàn bộ dải quét sáng trắng trong `rice_bar.agsl`, `rice_label.agsl`, `rice_progress.agsl`, `rice_glass.agsl`, đặt `lyrics.sweep: false` và `glass.fallback.sheen: 0`.
  - Thêm hiệu ứng sao pixel 4 cánh nhấp nháy trong các shader + bộ icon mới `deco_sparkle_white.png`, `deco_sparkle_cluster.png` nhấp nháy quanh khung player, cạnh nút và trong mini player.
- **Mini player giao diện cửa sổ Windows**: thêm shader `shaders/rice_mini_win.agsl` với thanh tiêu đề Windows chuyển sắc xanh → hồng, 3 nút cửa sổ `[_] [□] [×]`, viền bevel 3D vuông, sao lấp lánh và bộ nút vuông `m_play.png` / `m_pause.png` / `m_next.png`.
- **Đổi nút yêu thích thành `UMAZING` / `UMAZED`**: `btn_umazing.png` (chưa thích) và `btn_umazed.png` (đã thích, có LED hồng và cặp sao lấp lánh).
- **Tăng kích thước sticker**: mở rộng khung stage lên `304dp`, phóng lớn cả sticker chính (`sticker`: lên tới `~122dp` cao) lẫn sticker phụ (`extraSticker`: lên tới `~98dp` cao), vẫn giữ `"fit": "fit"` đúng tỉ lệ gốc và nằm gọn trong khung không bị cắt ảnh.
- Kế thừa từ v1.3.0: chỉ giữ 1 giao diện player duy nhất (`midnight-rose`), bộ điều khiển retro WMP/Winamp pixel art, 4 sticker mới từ `rice-images/` (tổng 12 sticker), icon căn giữa tuyệt đối và GitHub Actions release workflow (`.github/workflows/release.yml`).

---

## 4. Cài đặt & tự động cập nhật từ GitHub

### Cài từ GitHub Releases (khuyên dùng)
1. Mở **Mochy Music** → **Settings (Cài đặt)** → **Module Manager** → **Add modules**.
2. Dán đường dẫn repo GitHub: `https://github.com/nhutloveillya/rice-shower-mochy`.
3. Cài đặt và gạt **Enable** cho **Rice Shower · Midnight Rose**. Mỗi khi có release mới (tên file chứa `mochyymodule`), nút **Update** sẽ tự xuất hiện.

### Cài thủ công từ file zip
1. Tải `rice-shower.mochyymodule.zip` từ trang **Releases** trên GitHub (hoặc tự nén nội dung bên trong thư mục `rice-shower/`).
2. Vào **Module Manager** → **Add modules** → **Add from a file** → chọn file zip → bật **Enable**.

---

## 5. Cách tạo Release tự động trên GitHub

Repo đã có sẵn workflow [`.github/workflows/release.yml`](.github/workflows/release.yml) tuân thủ quy chuẩn đóng gói của Mochy (`manifest.json` ở gốc zip và `< 256 KB`, tối đa 200 file, `<= 24 MB`/file, `<= 48 MB` tổng, tên file chứa `mochyymodule`, normal release không phải draft/prerelease):

1. Cập nhật số `"version"` trong [`rice-shower/manifest.json`](rice-shower/manifest.json) (ví dụ `"1.4.0"`) khi muốn tạo tag phiên bản mới.
2. Đẩy code lên nhánh `main` (workflow sẽ **tự động chạy và tạo/cập nhật Release ngay khi push**):
   ```sh
   git add .
   git commit -m "update module"
   git push origin main
   ```
   *(Cũng hỗ trợ đẩy tag `v*` như `git tag v1.4.0 && git push origin v1.4.0` hoặc bấm **Run workflow** thủ công trong tab **Actions**.)*
3. Workflow sẽ tự kiểm tra JSON, đường dẫn tài nguyên (phân biệt chữ hoa/thường), giới hạn dung lượng, nén `rice-shower.mochyymodule.zip` và đăng (hoặc cập nhật asset cho) GitHub Release tương ứng với `v<version>`.
