# Bocchi Theme for Mochy Music

[English](README.md) | **Tiếng Việt**

Module theme phong cách **Bocchi the Rock!** cho [Mochy Music](https://github.com/realidkroo/Mochy-Music), trình phát nhạc Android mã nguồn mở. Màu hồng Bocchi, player riêng có album quay, sticker, kẹp tóc ôm viền album, các nút kính mờ và font riêng.

> Dự án fan làm, không liên kết với Mochy, tác giả hay studio của Bocchi the Rock!. Xem phần [Bản quyền](#bản-quyền--credits).

![banner](images/banner-v2.webp)

## Có gì trong module

| Thành phần | Mô tả |
|---|---|
| **Look** | accent hồng, tắt màu động theo cover, bo cover, bật blur và progressive blur |
| **Font** | font áp dụng cho cả app (`scope: app`) |
| **Nền toàn app** | wallpaper + lớp phủ tối + lớp grain (`appBackground`) |
| **Player "Bocchi"** | album tròn quay chậm có khung, sticker, kẹp tóc ôm viền album, lyrics kiểu Mochy, khung kính mờ cho thanh tiến trình và nút điều khiển, thanh lyrics/hàng đợi cùng tông |
| **Tuỳ chọn** | accent hồng Bocchi / vàng Nijika / xanh Ryo / đỏ Kita, và bo cover tròn hơn |

## Cài đặt

**Cách 1: từ file zip**
1. Tải `bocchi-theme.mochyymodule.zip` ở trang [Releases](../../releases).
2. Mochy: **Settings → Modules → Add a module → Add from a file**, chọn file zip, bấm **Add**.
3. Mở trang module, bật **Enable**.
4. Nếu player chưa tự chuyển, **giữ player** rồi chọn style **Bocchi**.

**Cách 2: từ GitHub**
Mochy: **Settings → Modules → Add a module → From GitHub**, dán link repo này. Mochy lấy file zip có chữ `mochyymodule` trong tên ở release mới nhất. Các bản sau sẽ hiện nút **update** tự động.

Yêu cầu: Mochy chạy Android 8 trở lên. Kính mờ ở Android 10–11 dùng bản dự phòng nhẹ, Android 7–9 sẽ hiện màu phủ thay cho kính ([chi tiết](https://mochy.fun/wiki/)).

## Cấu trúc

```
bocchi-theme/
├── manifest.json            # mô tả module: look, font, nền, player, tuỳ chọn
├── icon-v2.png              # icon vuông 512x512
├── images/
│   ├── banner-v2.webp       # banner trang module (2:1)
│   ├── bg-v2.webp           # wallpaper (1080 px ngang)
│   ├── grain.png            # lớp nhiễu nhẹ, trong suốt
│   ├── ring.png             # khung đè lên album đang quay, trong suốt
│   ├── sticker-main-v2.png  # sticker lớn, PNG trong suốt
│   └── sticker-clip-v2.png  # kẹp tóc, PNG trong suốt
└── fonts/
    ├── Ice-Cream.otf
    └── Quicksand-Bold.ttf
```

Đường dẫn trong manifest **phân biệt hoa thường**. Mochy chỉ đọc ảnh `.png .jpg .webp .gif`, font `.ttf .otf`.

## Tuỳ chỉnh

- **Đổi ảnh**: thay file cùng định dạng. Sticker và ring cần **PNG trong suốt**, wallpaper là ảnh thường.
- **Album quay nhanh hay chậm**: `spinSpeed` của khối `cover` (từ 0.1 đến 4).
- **Dời kẹp tóc**: `x`, `y`, `rotate`, `width` của `sticker-clip-v2.png`. Đường kính album là `width`/`height` của khối `cover` (230).
- **Màu**: màu chủ đạo lấy từ tuỳ chọn *Accent colour*. Màu kính mờ là `#4D2A1030` (hai chữ số đầu là độ trong suốt).

### Khi thay ảnh mà app vẫn hiện ảnh cũ
Có thể Mochy giữ ảnh đã giải nén theo đường dẫn. Cách xử lý:
1. Đổi tên file ảnh (ví dụ `icon-v3.png`) và sửa đúng tên đó trong `manifest.json`.
2. Tăng `version`.
3. Xoá module (vuốt dòng sang trái) rồi thêm lại. Nếu vẫn lỗi, xoá cache app trong cài đặt Android.

### Ảnh nền nên nhẹ
Giải mã ảnh 3000+ px sẽ ngốn RAM và làm giật máy yếu. Wallpaper 1080 px ngang là đủ.

### Font
Font Ice Cream trong bản này thiếu phần lớn chữ tiếng Việt có dấu, nên tên bài hát tiếng Việt sẽ lẫn font khác. Nếu cần tiếng Việt đẹp, đổi `font.regular` sang một font hỗ trợ tiếng Việt (ví dụ Quicksand).

## Build và phát hành

```bash
# đóng gói
zip -q -X -r bocchi-theme.mochyymodule.zip manifest.json icon-v2.png images fonts

# phát hành
gh release create v1.1 bocchi-theme.mochyymodule.zip --title "Bocchi Theme 1.1"

# sửa nhỏ, upload đè lên cùng release
gh release upload v1.1 bocchi-theme.mochyymodule.zip --clobber
```

- Tên zip phải chứa `mochyymodule`.
- Giữ nguyên `id` (`bocchi-theme`) ở mọi phiên bản, tăng `version` mỗi lần.
- Kiểm tra JSON trước khi zip: `python3 -c "import json; json.load(open('manifest.json'))"`

## Tài liệu tham khảo

**Wiki Mochy**
- [Tổng quan wiki](https://mochy.fun/wiki/)
- [Các loại module](https://mochy.fun/wiki/#modules-types)
- [Module hoạt động thế nào](https://mochy.fun/wiki/#modules-how)
- [Module đầu tiên](https://mochy.fun/wiki/#modules-first)
- [Cấu trúc file](https://mochy.fun/wiki/#modules-files)
- [manifest.json](https://mochy.fun/wiki/#modules-manifest)
- [Icon và banner](https://mochy.fun/wiki/#modules-art)
- [Settings](https://mochy.fun/wiki/#modules-settings)
- [Cài đặt và update](https://mochy.fun/wiki/#modules-install)
- [Đăng lên GitHub](https://mochy.fun/wiki/#modules-github)

**Mã nguồn app**
- [realidkroo/Mochy-Music](https://github.com/realidkroo/Mochy-Music) (GPL-3.0)

## Bản quyền & credits

- **Mochy Music** là dự án của [realidkroo](https://github.com/realidkroo), giấy phép GPL-3.0. Module này chỉ là gói theme dùng tính năng module của app, không chứa mã của Mochy.
- **Bocchi the Rock!** là tác phẩm của Aki Hamaji, anime do CloverWorks sản xuất. Nhân vật, hình ảnh và tên gọi thuộc về chủ sở hữu của họ.
- **Hình ảnh nhân vật** (wallpaper, sticker, kẹp tóc, icon, banner) là ảnh fan tự thu thập, **không thuộc quyền sở hữu của tác giả module** và không được cấp phép lại ở đây. Nếu đăng repo công khai, nên chỉ đưa ảnh placeholder tự vẽ vào repo và để người dùng tự thêm ảnh của họ, hoặc chỉ dùng ảnh bạn có quyền chia sẻ. Gỡ ngay khi chủ sở hữu yêu cầu.
- **Quicksand** do Andrew Paglinawan thiết kế, giấy phép SIL Open Font License 1.1, lấy từ [Google Fonts](https://github.com/google/fonts/tree/main/ofl/quicksand).
- **Ice Cream** (font hiển thị chính): kiểm tra giấy phép của font trước khi phân phối lại cùng module.
- Phần còn lại (manifest, ảnh nền tự vẽ, ring, grain) do tác giả module tạo. Có thể chọn giấy phép như MIT cho các phần đó.

Đây là dự án fan, dùng cho mục đích cá nhân và học tập.
