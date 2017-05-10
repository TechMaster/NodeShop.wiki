Sửa config của database trong file config.json cho phù hợp. Trong DB có 2 bảng: carts và orders chứa thông tin người dùng
```
CREATE TABLE carts(id NOt NULL RIMARY KEY, session_user_id TEXT,product_id TEXT, qty);
CREATE TABLE orders(orders_id NOt NULL RIMARY KEY, user_id TEXT, name TEXT, phone TEXT, email TEXT , address TEXT, node TEXT,total INTEGER, method TEXT, order_date TEXT, delivery_date TEXT,status TEXT);
```
Các bước làm:
```
1. kiểm tra cookies.cart:
+ Nếu chưa có thì gán = id và session.cart =rỗng.
+ nếu có thì ktra session.cart = rỗng thì tra trong database. Nếu trong database có thì cho vào trong session.cart
2. khi người dùng thêm sp vào giỏ hàng thì sẽ cập nhật vào session và database.
```