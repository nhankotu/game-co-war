# Hướng dẫn AI
Đọc README, DECISIONS và docs liên quan trước code. Tài liệu tiếng Việt, identifier tiếng Anh. Không coi đề xuất là đã duyệt; ưu tiên yêu cầu chủ dự án mới nhất, ghi xung đột.
Prototype web multiplayer 7 ngày, gameplay trước đồ họa. Engine TS thuần, deterministic, clock injectable; server authoritative, projection bí mật. Validate/idempotent command; kiểm tra tài nguyên/quân/quyền; test cạnh biên/replay.
Task nhỏ, PR dễ review, không ghi đè ngoài phạm vi; không commit secret/token. Sửa luật cập nhật docs/DECISIONS và test. Báo giả định, lệnh test thật, lỗi, phần chưa làm. Không tuyên bố deploy/test nếu chưa chạy.
Tiếp theo: chốt Rules V0.1, tạo engine/test/simulator tối thiểu trước UI lớn. Chưa có code nền, không giả định dependencies.
