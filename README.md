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

## 3. Thay đổi chính ở v1.3.0

- **Bỏ giao diện Player thứ hai** (`starlight-vamp`) cùng 2 ảnh không còn dùng (`bg_halloween.jpg`, `lyrics_bg_vamp.webp`). Giữ lại `card_pumpkin.png` và các slide Halloween trong bộ sưu tập sticker & slideshow.
- **Điều khiển phong cách phần mềm nghe nhạc cũ (WMP / Winamp pixel art)**:
  - Thanh tua mới `shaders/rice_progress.agsl`: rãnh LCD lõm 3D, các ô LED phân đoạn hồng → blush, nút kéo kim loại có khe LED sáng, hàng thời gian + trạng thái `▶ PLAYING` / `❚❚ PAUSED`.
  - Bàn phím điều khiển mới `deck_wmp.png` + `btn_shuffle_*.png`, `btn_prev.png`, `btn_play.png`, `btn_pause.png`, `btn_next.png`, `btn_repeat_*.png`.
  - Khung LCD cho Visualizer (`viz_frame.png`) và lời bài hát gọn (`lyrics_box_slim.png`).
  - Dock tiện ích đáy (`dock_wmp.png` + `dock_lyrics.png`, `dock_queue.png`, `dock_audio.png`, `dock_timer.png`).
  - Đồng bộ lại nút trên `lyricsPage`, `queuePage`, `mini`, `like` và nút top bar (`btn_share.png`, `badge_status.png`, `badge_edit.png`).
- **Sửa lỗi lệch icon lên trên**:
  - Căn giữa toán học toàn bộ icon `ico_*.png` (đặc biệt `ico_timer.png`, `ico_back.png`, `ico_edit_lyr.png`, `ico_translate.png`) và bake icon trực tiếp vào mặt nút `btn_*.png`, `m_*.png`, `like_*.png`, `dock_*.png` theo tâm khung (không còn bị bóng đáy đẩy lệch lên trên).
  - Thêm `"align": "center"` cho tất cả `box` và `stack` chứa icon/nút.
- **Thêm 4 sticker mới từ `rice-images/` & sửa triệt để lỗi cắt ảnh sticker**:
  - `sticker_headpat_pixel.png` (Pixel Art · Xoa đầu)
  - `sticker_chibi_shy.png` (Chibi · Rụt rè đáng yêu)
  - `sticker_jukebox.gif` (GIF động · Nhảy bên máy nhạc, đã cắt bỏ UI góc phải và tối ưu còn ~937 KB)
  - `sticker_pixel_summer.png` (Pixel Art · Đồ bơi mùa hè)
  - Thêm tuỳ chọn **Sticker phụ (ở giữa)** (`extraSticker`, mặc định là `jukebox`) nằm gọn trong khoảng trống giữa bìa nhạc và sticker phải.
  - Tính kích thước từng sticker theo **đúng tỉ lệ pixel gốc** (có tính góc xoay) + đặt `"fit": "fit"` cho toàn bộ sticker/icon để không bao giờ bị crop hay tràn khung.
  - Đưa `rice_thumbsup.gif` vào trong khung stage (trước đây tràn lên trên `-20dp`).
- **Thêm GitHub Actions Release Workflow** (`.github/workflows/release.yml`) theo hướng dẫn của [Mochy Wiki](https://mochy.fun/wiki/#modules-types).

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

1. Cập nhật số `"version"` trong [`rice-shower/manifest.json`](rice-shower/manifest.json) (ví dụ `"1.3.0"`).
2. Tạo release bằng **một trong hai cách**:
   - **Đẩy tag**:
     ```sh
     git tag v1.3.0
     git push origin v1.3.0
     ```
   - **Chạy thủ công**: vào tab **Actions** trên GitHub → chọn **Release Mochy Module** → bấm **Run workflow**.
3. Workflow sẽ tự kiểm tra JSON, đường dẫn tài nguyên (phân biệt chữ hoa/thường), giới hạn dung lượng, nén `rice-shower.mochyymodule.zip` và đăng GitHub Release mới.
