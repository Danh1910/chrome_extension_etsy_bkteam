# EtsyHelperAddon
Sync order to app Merchbrigde and add tracking for orders 

### 1. Cài đặt
  - **B1:** Giải nén file zip. \
  - **B2:** Vào phần cài đặt extensions(chrome://extensions/) rồi bật **Developer mode** (https://prnt.sc/O92Sa8IkBSu0). \
  - **B3:** Click vào **Load unpacked** và trỏ đến thư mục vừa giản nén(https://prnt.sc/5hzq8UhHAZhz, https://prnt.sc/RXToqCrs6rzB). \

### 2. Sử dụng
  - **B1:** Vào app MerchBridge(https://dashboard.merchbridge.com/seller/stores/etsy) lấy api key cho store (https://prnt.sc/F4oLpxRtOSiU). \
  - **B2:** Nhập api key vừa lấy được vào extension và lưu lại (https://prnt.sc/cHhT9eLVlioS). \
  - **B3:** Lấy order: Vào trang quản lý orders, sau đó chuột phải chọn **Inspect** (https://prnt.sc/-Qn265gq4FwS) rồi load lại trang. \
  - **B4:** Sau khi load lại page, trường hợp order chưa có bên MB thì nó sẽ show lên tab **Not Synced**, còn nếu  tất cả order đều đã về bên MB thì addon sẽ báo **Orders not found** (https://prnt.sc/jNt0tgzamvO8). \
  - **B5:** Click vào **Sync Orders** để kéo về MB(https://prnt.sc/3GQxD-YOCRXL). \
  - **B6:** Sau khi sync orders xong, orders sẽ nằm ở mục **Mapping Orders**. Trường hợp nếu order không phải là personalized và đã từng được mapping thì app sẽ tự động mapping rồi sau đó nằm ở mục **Orders**. \
  

### 3. Tìm request của trang Etsy bằng file HAR (cho người sửa code)
Addon đọc dữ liệu từ request trang Etsy gọi khi load (vì thế B3 phải mở Inspect rồi load lại). Làm chức năng mới
hoặc sửa lỗi khi Etsy đổi giao diện / API (báo **Orders not found** sai, thiếu đơn, thiếu trường): nhờ người dùng
xuất **file HAR** — mở F12 **trước**, Network → tick Preserve log + Disable cache → F5, làm đủ thao tác cần đọc →
nút ⬇ **Export HAR (sanitized)** — rồi đọc file để tìm đúng request, tham số và giá trị thật, thay cho đoán.

Hướng dẫn đầy đủ + bẫy đã gặp: `md/HAR_CAPTURE.md` trong repo `bkteam-pod`. HAR còn tên / địa chỉ người mua:
không commit, mẫu đưa vào test phải che người mua.
