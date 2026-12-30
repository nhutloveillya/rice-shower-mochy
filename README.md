# Rice Shower · Midnight Rose (Mochy Music Look Module)

Custom **appearance/look module** cho **Mochy Music**, lấy cảm hứng từ **Rice Shower** (*Uma Musume*), kết hợp hài hoà:
- **Kawaii UI**: sticker Rice Shower die-cut nổi bật, nút tim pixel, GIF động giơ ngón cái khi bạn thả tim bài hát, hiệu ứng cánh hoa hồng & hoa xanh rơi.
- **Y2K**: khung cửa sổ `RICE_SHOWER.EXE` / `TRACK_COVER.DAT`, lớp bóng kính mờ (alpha-composited sheen), shader AGSL ánh sáng quét ngang và kính mờ `rice_glass.agsl`.
- **Pixel Art**: hình pixel-art Rice Shower gốc (`_.jpeg`) làm trung tâm & icon, nền lưới pixel tinh tế, toàn bộ icon nav bar / nút phát / cánh hoa / trái tim vẽ theo lưới pixel sắc nét.
- **Light Neo-Brutalism**: viền đậm 2px gọn gàng và bóng đổ cứng lệch (hard offset shadow) theo tông xanh đêm `#12162A` & `#384A86` — giữ độ tương phản cao nhưng vẫn dễ thương, không nặng nề.

---

## 1. Bảng màu chủ đạo

| Vai trò | Mã màu | Sử dụng |
|---|---|---|
| Primary Blue | `#384A86` | Viền chính, thanh tiêu đề cửa sổ, khung nút, outline `theme` |
| Accent Rose/Magenta | `#CA3E6D` | Màu nhấn chính, thanh tiến trình, nút Play/Like, pill nav bar đang chọn |
| Deep Midnight Ink | `#12162A` | Viền pixel & bóng đổ cứng Neo-Brutalism |
| Twilight Indigo Surface | `#1D2442` | Nền thẻ, sheet, thanh mini player, menu bong bóng |
| Deep Backdrop | `#131830` | Nền tổng thể của ứng dụng |
| Soft Periwinkle | `#B8C5F2` | Chữ phụ, icon chưa chọn, viền nhấn nhẹ |
| Blush Rose Petal | `#F5B8CC` | Highlight Y2K, tên nghệ sĩ trên mini player/lock screen |
| Crisp Porcelain Ink | `#F7F3FA` | Tiêu đề & chữ chính (độ tương phản cao trên nền tối) |

---

## 2. Typography (100% hỗ trợ đầy đủ dấu tiếng Việt)

> Đã kiểm tra trực tiếp bảng `cmap` của file TTF trên toàn bộ **134 ký tự có dấu tiếng Việt** (`ĂăÂâĐđÊêÔôƠơƯư` + đủ 5 dấu thanh tổ hợp) và kết xuất thử thực tế để chắc chắn không có lỗi ô vuông (`□`) hay lệch font fallback.

- **Font chính toàn app (`manifest.json → font`, `scope: "app"`):**
  - `fonts/ChakraPetch-Medium.ttf` (`regular`, 0 ký tự tiếng Việt thiếu)
  - `fonts/ChakraPetch-Bold.ttf` (`bold`, 0 ký tự tiếng Việt thiếu)
  - Lý do chọn: mang nét góc vuông Y2K / cyber-pixel nhẹ, tách rõ độ đậm Regular/Bold và hiển thị dấu tiếng Việt rõ nét ở mọi cỡ chữ từ 11sp đến 26sp (tĩnh TTF, tương thích Android 7–15).
- **Font pixel hiển thị (baked PNG headers, nhãn Y2K, badge trạng thái):**
  - `fonts/VT323-Regular.ttf` (0 ký tự tiếng Việt thiếu, đã kèm sẵn trong `fonts/`).
  - *Mẹo:* `Pixelify Sans` bản chính thức trên Google Fonts hiện **không** có subset `vietnamese`, vì vậy module dùng `Chakra Petch` + `VT323` thay thế. Nếu bạn muốn đổi toàn bộ chữ trong app sang font terminal pixel `VT323`, chỉ cần sửa mục `"font"` trong `manifest.json` thành `"regular": "fonts/VT323-Regular.ttf"` (bỏ dòng `"bold"`), rồi nén lại zip.

---

## 3. Cấu trúc thư mục module

```text
rice-shower.mochyymodule.zip
├── manifest.json                 # Cấu hình module (look, theme, font, glass, bar, mini, 2 players, lockScreen, pages, overlay, opening)
├── icon.png                      # Icon vuông 512×512 (pixel-art Rice Shower trong khung RICE.MP3)
├── banner.jpg                    # Banner 1200×600 (tỉ lệ 2:1, vùng đáy tối dịu cho icon + tên)
├── fonts/
│   ├── ChakraPetch-Medium.ttf    # Font chính (Regular) — đủ dấu tiếng Việt
│   ├── ChakraPetch-Bold.ttf      # Font chính (Bold) — đủ dấu tiếng Việt
│   └── VT323-Regular.ttf         # Font pixel terminal dự phòng — đủ dấu tiếng Việt
├── shaders/
│   ├── rice_stage.agsl           # Hào quang & sao pixel phản ứng bass/level sau bìa nhạc
│   ├── rice_bar.agsl             # Khung nav bar Neo-Brutalist + phím nổi + ánh sáng quét
│   ├── rice_label.agsl           # Hiệu ứng ánh sáng lướt qua thanh tiêu đề mục
│   └── rice_glass.agsl           # Kính mờ tông xanh chàm–hồng (mini player, popup, nút tròn)
├── art/
│   ├── petal_rose.png            # Sprite cánh hoa hồng pixel cho overlay
│   ├── petal_blue.png            # Sprite cánh hoa xanh pixel cho overlay
│   ├── star_pixel.png            # Sprite sao 4 cánh pixel cho overlay
│   ├── launch_ring.png           # Vòng sao Y2K cho màn hình mở app (opening)
│   ├── launch_rice.png           # Sticker Rice Shower cho opening
│   └── launch_wordmark.png       # Chữ RICE SHOWER cho opening
└── images/
    ├── bg_player.jpg             # Nền Player "Midnight Rose"
    ├── bg_petals.jpg             # Nền Home / Library / Search / appBackground
    ├── bg_halloween.jpg          # Nền Player "Starlight Vampire"
    ├── bg_lock.jpg               # Nền màn hình khoá (lockScreen)
    ├── bg_grid_overlay.png       # Lớp lưới pixel phủ nhẹ cho appBackground
    ├── hero_home.png             # Cửa sổ hero trang chủ (RICE_SHOWER.EXE)
    ├── sticker_pixel.png         # Cutout pixel-art Rice Shower (viền sticker trắng)
    ├── sticker_chibi.png         # Cutout chibi Rice Shower (viền sticker trắng)
    ├── sticker_pointing.png        # Cutout chibi mắt sao chỉ tay
    ├── sticker_run.png             # Cutout chibi tung tăng chạy
    ├── rice_thumbsup.gif         # GIF động 4 khung hiện ra khi thả tim (@liked)
    ├── card_bread.png              # Thẻ Polaroid ăn bánh
    ├── card_meadow.png           # Thẻ Polaroid đồng cỏ
    ├── card_headpat.png          # Thẻ Polaroid xoa đầu
    ├── card_pumpkin.png          # Thẻ Polaroid Halloween (Player 2)
    ├── cover_frame.png           # Khung cửa sổ TRACK_COVER.DAT
    ├── slide_01_petals.webp .. slide_10_summer.webp # 10 tranh slideshow Y2K
    ├── cover_sticker_frame.png     # Khung sticker bìa nhạc chồng lên slideshow
    ├── washi_tape.png            # Băng dính washi hồng sọc chéo
    ├── badge_status.png          # Nhãn RICE.MP3 // ON AIR
    ├── badge_edit.png            # Nút TUỲ BIẾN
    ├── like_off.png / like_on.png# Nút tim pixel
    ├── lyrics_box.png            # Hộp thoại lời bài hát
    ├── deck_frame.png            # Khay bàn phím điều khiển nhạc
    ├── key_prev/play/pause/next.png
    ├── m_play/pause/next.png     # Nút mini player
    ├── queue_ticket.png          # Cuống vé hàng đợi (UP NEXT / TIẾP THEO)
    ├── chev_down.png             # Mũi tên thu gọn player
    ├── glyph_home/search/library/settings.png
    ├── lbl_*.png                 # 13 thanh tiêu đề mục tiếng Việt
    └── tile_*.png                # 5 thẻ lối tắt Thư viện
```

---

## 4. Ánh xạ tài nguyên từ `rice-images/`

| File gốc trong `rice-images/` | Dùng ở đâu trong module |
|---|---|
| `_.jpeg` | `icon.png`, `images/sticker_pixel.png` (tách nền trắng + viền die-cut), `art/launch_rice.png` |
| `Rice.Shower.full.3306231.jpg` | `banner.jpg`, `images/hero_home.png`, `images/bg_petals.jpg`, `images/slide_01_petals.webp` |
| `1292271.jpg` | `images/bg_player.jpg` (*Midnight Rose*), `images/slide_02_lantern.webp` |
| `814518282611962017.jpeg` | `images/slide_03_umbrella.webp` (*Chiếc Ô Dưới Trăng*) |
| `1289815.jpg` | `images/bg_halloween.jpg` (*Starlight Vampire*), `images/slide_04_vampire.webp` |
| `Rice.Shower.full.4315380.png` | `images/bg_lock.jpg` (*lockScreen*), `images/slide_08_ribbon.webp` |
| `rice_shower_wallpaper.jpg` | `images/slide_09_plushie.webp` (*Giờ Nghỉ Trưa*) |
| `Rice.Shower.full.4268539.png` | `images/slide_10_summer.webp` (*Nắng Hè Bên Biển*) |
| `Rice.Shower.full.3720651.png` | `images/card_pumpkin.png`, `images/slide_05_pumpkin.webp` |
| `975451600567473753.jpeg` | `images/slide_06_kimono.webp` (*Kimono Chiều Tà*) |
| `Rice Shower 🌹💙 (no bg).jpeg` | `images/sticker_chibi.png` (tuỳ chọn sticker Chibi, tách nền giữ nét) |
    ├── sticker_pointing.png        # Cutout chibi mắt sao chỉ tay
    ├── sticker_run.png             # Cutout chibi tung tăng chạy
| `1091630397188877888.gif` | `images/rice_thumbsup.gif` (GIF động 4 khung hiện khi thích bài hát) |
| `rice_shower_reddit.jpg` | `images/card_meadow.png`, `images/slide_07_meadow.webp` |
| `1132162793857156054.jpeg` | `images/card_headpat.png` (tuỳ chọn thẻ Polaroid Xoa Đầu) |

---

## 5. Cách cài đặt vào Mochy Music

1. Sao chép file **`rice-shower.mochyymodule.zip`** sang điện thoại Android của bạn.
2. Mở **Mochy Music** → **Settings (Cài đặt)** → **Module Manager** → **Add modules** → **Add from a file**.
3. Chọn `rice-shower.mochyymodule.zip`. Mochy sẽ cài module ở trạng thái **tắt (off)**.
4. Mở trang module **Rice Shower · Midnight Rose** và gạt **Enable** để kích hoạt.
5. Nếu bạn đang bật nhiều Look module khác, kéo **Rice Shower · Midnight Rose** lên **trên cùng** của kệ **Looks** để ưu tiên font, theme, nav bar, mini player, kính mờ và cánh hoa rơi.
6. Vào **Cài đặt → Rice Shower · Giao diện** (hoặc nhấn nút **TUỲ BIẾN** góc phải Player) để chọn chế độ **Trình chiếu 10 ảnh** (`auto` tự động trượt 9 giây/ảnh như *Ki Ni Natteru*, hoặc ghim 1 bức bất kỳ), **Kiểu sóng nhạc Visualizer** (`bars`, `mirror`, `wave`, `dots`, `off`), đổi **Sticker** (7 kiểu), màu nhấn, mật độ cánh hoa, tỉ lệ Player, hoặc màn hình khởi động.
7. Trên Trang chủ, nhấn vào **khung tranh Rice Shower** để mở trang **Bộ sưu tập · Rice Shower** (`gallery-rice`) và chạm trực tiếp vào bất kỳ bức nào trong 10 bức để ghim lên Player & Trang chủ.
8. *Mẹo kiểm tra shader:* nếu máy chạy Android 12 trở xuống, `rice_glass.agsl` sẽ tự chạy qua GLES 3.0 hoặc `fallback` tông xanh chàm–hồng đã cấu hình sẵn. Khi muốn gỡ hoặc cập nhật, giữ nguyên `"id": "rice-shower"` và thêm lại file zip mới để cập nhật tại chỗ.
