# Test cases — chưa chạy
| ID | Tình huống | Kỳ vọng |
|---|---|---|
| T01 | A250 B120 BOT100 | A chiếm |
| T02 | A200 B120 BOT100 | Không tấn công nào chiếm |
| T03 | A220 B120 BOT100 | Hòa giữ chủ |
| T04 | A120 B100 liên minh BOT100 | Thắng, chủ theo ước |
| T05 | A đến 0 B8 C50 giây | A/B cùng trận, C trận sau |
| T06 | Đến đúng hạn 15s | Cửa sổ mới |
| T07 | 200×.8×.75 vs 130 thủ núi | 120 vs 195, thủ thắng |
| T08 | 200 quân bí mật đồng bằng | ETA100s |
| T09 | Cắt cầu nối | Mất tiếp tế, dự trữ rồi phạt |
| T10 | Đường thay thế | Tiếp tế còn |
| T11 | PvP trước phút 10 | Từ chối |
| T12 | BOT đổi chủ khi quân khác đi thời bảo hộ | Không tự PvP |
| T13 | Hai lệnh dùng cùng quân/kho | Không âm, không nhân đôi |
| T14 | Gửi lại commandId | Không xử lý hai lần |
| T15 | Ký hòa ước lúc quân đi | Chờ/rút theo luật duyệt |
| T16 | Tranh slot cuối cùng | Không vượt cap |
| T17 | Giao dịch thiếu tiền | Cả hai số dư giữ nguyên |
| T18 | B kiểm payload lệnh bí mật A | Không có dữ liệu cấm |
| T19 | Reconnect | State đúng, không chi lần hai |
| T20 | Hết ván | Không nhận lệnh gameplay |
| T21 | Hai trận cùng tick | Snapshot nhất quán |
| T22 | Không đường rút | Không nhân quân, luật cần duyệt |
| T23 | Chat khác phòng | Không rò rỉ |
Property: quân/tài nguyên không âm; một vùng một chủ; replay cùng lệnh/thời gian cho kết quả giống nhau. Test luật chưa duyệt là acceptance draft.
