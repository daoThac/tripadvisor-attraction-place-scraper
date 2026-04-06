# TripAdvisor Local Attractions Scraper (Hue Province)

Đây là Dự án thứ 3 trong cụm sinh thái quét dữ liệu Du Lịch Thừa Thiên Huế. Module chuyên dụng (bot) này sinh ra để quét riêng bộ Danh Lam Thắng Cảnh và Các cơ sở giải trí (Attractions/Activities) của Huế. Mục tiêu là để phục vụ đồ án cá nhân.

## Yêu cầu cài đặt
Đảm bảo bạn có Python 3.9+ và chạy lệnh sau để tải engine quét:
```bash
pip install -r requirements.txt
playwright install
```

## Cách sử dụng
Mở Terminal, trỏ vào đường dẫn chứa thư mục này và khởi chạy crawler:
```bash
python attraction_scraper.py
```
> **Lưu ý:** Bot sẽ chia làm 2 giai đoạn tự trị khép kín:
> - **Bước 1:** Quét và gom thông tin gốc của gần 800 địa điểm danh thắng lưu vào `attractions_hue_summary.csv`.
> - **Bước 2:** Truy xuất từng địa danh cụ thể trên, tóm chính xác mọi bình luận review được gửi từ tháng 1 năm 2025 tới thực tại, chắt lọc dữ liệu đưa vào `attractions_hue_reviews_jan2025.csv`.

Mãnh liệt thừa kế công nghệ từ bản Restaurant, phiên bản này giữ tuyệt đối chức năng "Nhớ và đi tiếp". Bạn có thể để chạy ngầm hoặc ngừng chương trình tùy thích trên Terminal, máy móc sẽ không bao giờ xuất hiện đánh giá trùng lặp.
