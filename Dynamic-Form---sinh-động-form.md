# Thông số kỹ thuật
## Ý tưởng
**C1:** Lưu cứng trường thông số kỹ thuật trong database
- Ưu điểm:
  + Dễ làm, nhanh gon, không phải suy nghĩ nhiều
- Nhược điểm:
  + Có n loại sản phẩm thì phải có n bảng thông số kỹ thuật
  + Thêm, sửa, xóa các trường (Không phải thêm, sửa, xóa dữ liệu) rất khó khăn vì phải sửa cả code

**C2:** Lưu trường thông số kỹ thuật thành dữ liệu động
- ưu điểm:
  + Dễ quản lý
  + Dùng cho nhiều loại sản phẩm mà không phải chỉnh sửa database
  + Thêm, sửa, xóa các trường mà không phải sửa code
- Nhược điểm:
  + Lưu dữ liệu hơi khó khăn

---- Còn tiếp ----