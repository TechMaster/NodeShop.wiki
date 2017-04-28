# 1. Chức năng cơ bản của NodeShop

#### a. Đăng ký, đăng nhập, chỉnh sửa thông tin cá nhân.

#### b. Tìm kiếm :
```
Tìm kiếm sản phẩm theo loại: điện thoại hoặc phụ kiện điện thoại
Tìm kiếm sản phẩm theo mức giá.
Tìm kiếm sản phẩm theo hãng sản xuất: OPPO, SAMSUNG, APPLE,...
```
#### c. Xem sản phẩm: 
```
Xem danh sách sản phẩm
Xem chi tiết thông tin của sản phẩm
```

#### d. Đặt hàng:
```
Thêm sản phẩm vào giỏ hàng
Gửi đơn hàng
```

#### e. Liên hệ/góp ý với shop


# 2. Hướng dẫn cài đặt
```
npm install

node index.js

http://localhost:3002
```

#### Chạy app sử dụng nightmare
```
node nightmare/crawl_all.js (crawl dữ liệu điện thoại)
node nightmare/crawl_pk.js (crawl dữ liệu phụ kiện)
```