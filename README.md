# Tam Chess & Xiangqi — PWA

Ứng dụng chơi **Cờ vua** và **Cờ tướng** chạy trực tiếp trên trình duyệt, không cần backend.

## Tính năng

- Hai chế độ độc lập: Cờ vua và Cờ tướng.
- Chơi với máy hoặc hai người trên cùng thiết bị.
- 5 cấp độ AI cho mỗi trò chơi; AI cờ tướng sử dụng tìm kiếm alpha-beta, iterative deepening và transposition table.
- Cờ tướng: bàn 9×10, luật Tướng/Sĩ/Tượng/Mã/Xe/Pháo/Tốt, cung, sông, cản chân Mã, mắt Tượng, ngòi Pháo và luật hai Tướng không đối mặt.
- 7 bài học thực hành: Xe, Mã, Tượng, Sĩ, Tướng, Pháo và Tốt qua sông.
- 4 phong cách quân cờ tướng dạng SVG nội tuyến; 5 giao diện bàn cờ.
- Gợi ý nước đi, đi lại, lịch sử nước đi, hiệu ứng, âm thanh, nhạc nền WebAudio và thống kê kết quả.
- Tốc độ máy: Bình thường / Chậm / Slow motion (mặc định Slow motion) — làm chậm cả thời gian máy suy nghĩ lẫn animation quân trượt, lưu lại giữa các lần mở.
- Lịch sử nước đi dạng bảng đánh số (có dấu … khi chưa có nước đáp), tự cuộn và đánh dấu nước mới nhất, cho cả Cờ vua và Cờ tướng.
- PWA có thể cài đặt và hỗ trợ cache offline sau lần tải đầu tiên.

## Chạy local

Chỉ cần mở thư mục bằng một static web server. Ví dụ với Python:

```bash
python -m http.server 8000
```

Mở `http://localhost:8000`.

## Upload GitHub Pages

1. Tạo repository GitHub mới.
2. Upload các file ở thư mục gốc: `index.html`, `manifest.json`, `sw.js`, `icon-192.webp`, `icon-512.webp` và `README.md`.
3. Vào **Settings → Pages**.
4. Chọn **Deploy from a branch**, branch `main`, folder `/ (root)`, rồi Save.
5. Mở URL GitHub Pages sau khi workflow deploy hoàn tất.

Không đổi tên các file icon hoặc đường dẫn trong `manifest.json` và `sw.js` nếu không cập nhật lại các tham chiếu tương ứng.

## Cập nhật phiên bản

Service worker cache đã được tăng lên `tam-boardgames-v8` để trình duyệt tải bản mới thay vì giữ cache cũ.

## Ghi chú kiểm thử

- Đã kiểm tra cú pháp JavaScript, JSON manifest và các nước đi mục tiêu của 7 bài học bằng kiểm thử luật độc lập.
- Bàn cờ tướng được vẽ theo đúng quy cách 9 đường dọc × 10 đường ngang; quân đặt trên giao điểm, có khoảng trống sông và hai cung Tướng. Tỷ lệ bàn được khóa 9:10 và tính cả viền để không tràn khung trên điện thoại.
- Lỗi đứng khi di chuyển đã được sửa: bổ sung hàm tọa độ A10–I1 được dùng trong lịch sử và gợi ý nước đi.
- Đây là ứng dụng client-side; AI chạy trên thiết bị nên thời gian phản hồi tùy hiệu năng điện thoại/máy tính.
- Các quy tắc tranh chấp lặp chiếu/lặp đuổi theo luật giải đấu chuyên sâu chưa được triển khai.
