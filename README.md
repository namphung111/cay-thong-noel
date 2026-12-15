# 🎄 Cây thông Noel bằng code

Cây thông 3D ghép từ hàng nghìn hạt sáng vàng cam, nền đen, chữ "MERRY CHRISTMAS", có nhạc nền.
Viết bằng HTML + CSS + JavaScript thuần, gói gọn trong **một file `index.html`**.

## Cách mở
- **Máy tính:** nhấp đúp `index.html` (mở bằng Chrome/Edge/Firefox).
- **Điện thoại:** gửi file `index.html` qua Zalo/Messenger, mở bằng trình duyệt.
- Chạm vào hộp quà 🎁 để cây mọc lên và nhạc bắt đầu.
- Nút 🎵 ở góc dưới bên phải để bật/tắt nhạc.

## Chạm vào cây thông
**Vuốt** (kéo) trên màn hình để xoay cây/ảnh/trái tim theo ý muốn: kéo ngang để quay, kéo dọc để nghiêng. Thả tay ra vẫn quay tiếp theo đà.

Mỗi lần chạm chuyển sang cảnh tiếp theo:
1. 🎄 Cây thông
2. ✨ Hạt sáng bung ra khắp màn hình, ảnh kỷ niệm khung vàng bay lơ lửng
3. 💗 Hạt ghép lại thành trái tim với dòng chữ "I LOVE YOU 💗"
4. Chạm tiếp để quay lại cây thông

**Ảnh kỷ niệm:**
- Ở cảnh ảnh bay, bấm nút **📷 Đổi ảnh** (góc trên bên phải) để chọn ảnh từ máy tính hoặc điện thoại (tối đa 12 ảnh).
  Ảnh được lưu trong trình duyệt, lần sau mở lại vẫn còn. Bấm **↺ Ảnh mặc định** để bỏ ảnh đã chọn.
- Chạm vào một tấm ảnh để phóng to, chạm lần nữa để đóng.
- Cách khác: bỏ ảnh vào thư mục `anh`, đặt tên `1.jpg`, `2.jpg`, ... Không có ảnh thì trang dùng thẻ hình Giáng sinh (🎅 ⛄ 🎁 ...).

**Đổi chữ trên trái tim:** sửa dòng `const LOVE_TEXT = "I LOVE YOU 💗";` trong `index.html`.

## Tạo thiệp cho bạn bè (không cần biết code)
1. Mở link trang, ở màn hình hộp quà bấm **✨ Tạo thiệp của bạn**.
2. Chọn ảnh (1–12 ảnh), gõ lời chúc và chữ trên trái tim, bấm **Tạo link**.
3. Bấm **Sao chép link** hoặc **Chia sẻ** để gửi cho mọi người. Ai mở link cũng thấy đúng ảnh và lời chúc đó.

Ảnh được lưu trên Supabase (bucket `xmas-cards`, bảng `xmas_cards`), mỗi ảnh tối đa 1 MB, ảnh tự thu nhỏ trước khi tải lên.

## Nhạc nền
Trang chọn nhạc theo thứ tự:
1. **`music.mp3`** đặt cùng thư mục với `index.html`: phát trọn bài, lặp lại, không cần mạng. (Gửi qua điện thoại thì gửi kèm file này.)
2. Không có `music.mp3` mà có mạng: phát bài **"chẳng giống giáng sinh"** (Lu, Willistic, datfitzx) qua trình phát Spotify nhỏ ở góc dưới bên trái.
   Nếu trình duyệt chưa đăng nhập Spotify thì Spotify chỉ cho nghe khoảng 30 giây.
3. Không có mạng: tự chơi giai điệu Jingle Bells.

Muốn đổi bài Spotify khác: sửa dòng `SPOTIFY_TRACK` trong `index.html` (lấy mã bài từ đường link Spotify).

## Tùy chỉnh nhanh (trong `index.html`)
- Dòng chữ `MERRY CHRISTMAS` và lời chúc: sửa trong thẻ `#title`, `#wish`.
- Số hạt của cây: vòng lặp `for (let i = 0; i < 2600; i++)`.
- Tốc độ xoay: `rot += 0.006`.

Thư mục `_ban-nhap-cu` là bản nháp đầu tiên, có thể xóa.
