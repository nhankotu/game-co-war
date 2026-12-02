# Quân sự, hành quân, hậu cần
Quân đoàn: id, owner, troops, location/edge, status, morale, readiness, supply, order, arrivalAt. Một loại quân.
P=N×M×S×R×T, M/S/R từ 0–1; T chỉ áp dụng thủ. Ví dụ 200×.8×.75=120 <130×1.5=195. Thủ thắng hòa.
Đồng bằng 60s, rừng 90s, sông 120s, núi 180s; thủ +0/20/30/50%. Công sự +40% thử nghiệm; cách stack chưa chốt.
Công khai speed 1 cost 1; bí mật .6/1.25; cấp tốc 1.5/2 và readiness .8. ETA=ceil(base/speed). Hẹn giờ xuất phát để phối hợp là tính năng sau.
BFS từ kinh đô/kho nối nguồn qua vùng sở hữu hoặc quyền quá cảnh hợp lệ. Kho cô lập không cấp vô hạn. Quân xâm nhập tính từ cạnh nguồn hợp lệ. Dự trữ một chu kỳ; sau đó giảm sức mạnh 20% rồi 50%, kéo dài hao hụt 10%/chu kỳ. Thời gian chính xác, làm tròn, phục hồi cần test; phân biệt thiếu lương quốc gia và đứt tuyến.
Tổn thất chưa duyệt: ứng viên thử bên thắng mất ceil(N×.5×Pđịch/Pthắng) giới hạn N; thua mất ceil(N×.6), còn lại rút; không ai thắng mỗi bên mất 20%, chủ giữ đất nếu còn quân. Cần chốt rút không có đường, quân thủ bằng 0, chia tổn thất liên minh, gửi ít quân phá trận. Không coi là luật chính thức.
