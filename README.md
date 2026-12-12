# Quay số may mắn

Phần mềm quay số may mắn chạy trên trình duyệt, dùng để chiếu lên màn hình sự kiện. Chỉ một file `index.html`, không cần cài đặt.

## Tính năng
- Quay theo khoảng số (ví dụ 1–200) hoặc danh sách mã + họ tên (dán từ Excel, nhập .xlsx/.csv)
- Loại trừ số (`13, 44, 100-120`)
- Cơ cấu giải thưởng: tên giải, số lượng, số người mỗi lượt quay, thời gian quay riêng (giây), quà tặng, giá trị giải (bật/tắt hiện trên màn hình); sắp xếp thứ tự quay
- 10 tông màu sân khấu có sẵn (Đỏ may mắn, Xanh hoàng gia, Tím sang trọng, Đen vàng gala, Xanh ngọc, Xanh lá, Cam rực rỡ, Hồng cưới, Xanh pastel, Trắng tối giản) và tự chọn màu chủ đạo / màu nhấn
- Ảnh nền tùy chọn (chọn file hoặc kéo thả), chỉnh độ tối
- Mở từng chữ số chia đều theo thời gian quay (vd 15 giây · 3 chữ số = 5 giây mở 1 số; Space để mở sớm), pháo giấy (không phát âm thanh — dùng nhạc riêng của sự kiện)
- Không có người nhận: bấm nút (hoặc phím R) hai lần để hủy số vừa quay và quay lại ngay; số bị hủy không được quay lại và hiện công khai trên màn hình
- Với lượt quay nhiều số: bấm × trên từng số để hủy, rồi quay bổ sung
- Không trùng giải
- Sao chép kết quả dạng bảng để dán vào Excel / Google Sheets
- Quản lý nhiều dự án sự kiện: tạo mới, đổi tên, nhân bản (giữ cài đặt, bỏ kết quả), xóa, chuyển qua lại; mọi thay đổi tự lưu
- Mang sang máy khác: tải file dự án (.json) hoặc sao chép mã dự án, rồi nhập ở máy chạy sự kiện (kèm cả ảnh nền và kết quả)
- Dữ liệu lưu trong trình duyệt của máy đang dùng (cài đặt trong localStorage, ảnh nền trong IndexedDB), chạy được không cần mạng sau khi đã mở trang

## Mật khẩu
Phần mềm yêu cầu mật khẩu khi mở. Đã mở khóa thì giữ đến khi đóng tab trình duyệt; nút **Khóa** trên thanh công cụ để khóa lại ngay.

## Phím tắt
Space: quay / mở chữ số tiếp · R: không có người nhận, hủy & quay lại · ← →: đổi giải · F: toàn màn hình · H: ẩn thanh công cụ

## Chạy
Mở `index.html` bằng trình duyệt, hoặc bật GitHub Pages (Settings → Pages → Deploy from branch `main`).
