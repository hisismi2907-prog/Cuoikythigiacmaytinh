# Smart Retail - Hệ thống bán hàng tự động

Ứng dụng mẫu hỗ trợ nhận diện sản phẩm bằng YOLOv8 và tính tổng giá trị đơn hàng từ hình ảnh/video với giao diện GUI trực quan.

## Tính năng
- Nhận diện sản phẩm trên kệ hàng bằng YOLOv8
- Hiển thị tên, mức độ chính xác và giá tiền
- **MỚI:** Giao diện GUI với video thời gian thực
- **MỚI:** Nhập số lượng cho từng sản phẩm
- **MỚI:** Tính tổng tiền thanh toán dựa trên số lượng nhập
- Hỗ trợ ảnh, video và webcam

## Cài đặt
1. Tạo môi trường Python:
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```
2. Cài đặt thư viện:
   ```powershell
   pip install -r requirements.txt
   ```
3. Tải model YOLOv8 (ví dụ `yolov8n.pt`) hoặc dùng model tùy chỉnh của bạn.

## Chạy ứng dụng
```powershell
python app.py --source image.jpg --weights yolov8n.pt
```

Hoặc dùng webcam:
```powershell
python app.py --source 0 --weights yolov8n.pt
```

## Cách sử dụng GUI
1. Ứng dụng sẽ hiển thị video/camera thời gian thực
2. **Sản phẩm được nhận diện sẽ tự động thêm vào danh sách** với số lượng = 1
3. **Nếu nhận diện lại sau 2 giây**, số lượng sẽ **tự động tăng thêm 1** (không cần thêm tay)
4. Có thể **chỉnh sửa thủ công** số lượng bất cứ lúc nào
5. Có thể xóa sản phẩm riêng lẻ hoặc xóa tất cả bằng "Xóa tất cả"
6. Nhấn nút "Tính tổng tiền" hoặc phím **Enter** để thanh toán
7. **Cửa sổ QR hiện lên** - quét mã QR để thanh toán
8. Nhấn **"✓ Đã quét và thanh toán"** để hoàn tất đơn hàng
9. Danh sách sẽ tự động reset cho giao dịch tiếp theo

## Tính năng nâng cao
- **Danh sách sản phẩm persistent**: Sản phẩm được lưu trữ và tích lũy theo thời gian
- **Nhận diện lặp lại thông minh**: Tự động tăng số lượng sau 2 giây khi nhận diện lại sản phẩm
- **Tự động đếm nhiều sản phẩm cùng loại trong cùng khung**: Nếu xuất hiện hai món hàng giống nhau, số lượng sẽ được cập nhật chính xác
- **Cập nhật số lượng thời gian thực**: Thay đổi số lượng tự động cập nhật tổng tiền ước tính
- **Thanh toán QR**: Hiển thị mã QR để quét thanh toán
- **Quản lý danh sách**: Xóa sản phẩm riêng lẻ hoặc xóa tất cả
- **Giao diện thân thiện**: Scrollable list, nút điều khiển, thống kê chi tiết
- **Bỏ chữ trên video**: Chỉ hiển thị thông tin tên/giá/chính xác trên hộp bao, không chữ tổng tiền
- **Camera lật ngang**: Hình ảnh camera hiển thị bình thường (không bị ngược)

## Ghi chú
- Đổi `products.json` để thêm/xóa sản phẩm mà không cần sửa code
- Với dữ liệu riêng, huấn luyện YOLOv8 trên bộ ảnh sản phẩm của cửa hàng để nhận diện chính xác
- Số lượng mặc định là 1, có thể thay đổi trước khi tính tổng
