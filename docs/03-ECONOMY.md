# Kinh tế — thông số thử nghiệm
Vàng tuyển/xây/ngoại giao, lương nuôi quân/hành quân, sắt trang bị/công sự. Mỗi vùng có tài nguyên chính; không nước nào tự đủ ngay đầu game; cân bằng tiềm lực xuất phát.
| Hành động | Vàng | Lương | Sắt |
|---|---:|---:|---:|
| Tuyển 100 quân |100|50|50|
| Kho tiếp tế |150|50|30|
| Công sự |100|0|100|
| Duy trì 100 quân/30s |0|5|0|
| Hành quân 100 quân/phút |0|10|0|
| Sứ giả tùy chọn |5|0|0|
Thu nhập mỗi 30s; số dư ban đầu/sản lượng chưa chốt. Đặt cọc chi phí trước, không âm kho; hoàn trả khi hủy cần quy tắc. Chi phí hành quân ceil(N/100 ×10×ETA/60×hệ số chế độ); upkeep riêng, kiểm tra double penalty.
Giả thuyết quản trị max(.3,1−max(0,vùng−6)×.07) có lỗi tổng thu nhập có thể giảm rồi tăng; nghiên cứu hiệu suất biên giảm dần hoặc bình định từng vùng. Đất mới sản lượng thấp trong thời gian bình định. Giao dịch nguyên tử, cả hai đủ tiền hoặc không chuyển.
