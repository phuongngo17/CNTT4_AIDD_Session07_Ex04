# Bảng chỗ hở em tự lập (trước khi hỏi agent)

Lập lúc 15/12/2026, chỉ đối chiếu `docs/specs/booking-window.md` với `docs/team-answers.md`.

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | "chỉ cho đặt trong khoảng một tháng tới" | Đổi điều đã chốt | Xa nhất 14 ngày kể từ hôm nay, tính cả ngày thứ 14 (team-answers dòng 1) |
| 2 | "Nếu muốn, thêm màn quản trị để đổi số ngày." | Đổi điều đã chốt (và bỏ ngỏ "nếu muốn") | Không làm màn quản trị; 14 ngày là số cố định (team-answers dòng 6) |
| 3 | "Không làm: hạn mức theo người; duyệt ngoại lệ." | Tự thêm | Buổi hỏi đáp không nhắc. Tự chốt: giữ ở mục Không làm nhưng ghi rõ là ngoài phạm vi vì chưa ai yêu cầu, không phải điều team đã chốt |
| 4 | "web từ chối và báo lỗi phù hợp" | Bỏ ngỏ | Máy chủ từ chối; lời báo ghi rõ ngày xa nhất còn đặt được (team-answers dòng 4, 5) |
| 5 | "Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên." | Bỏ ngỏ (nói hai đường) | Giữ nguyên, kể cả khi xa hơn 14 ngày (team-answers dòng 3) |
| 6 | "Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không." | Bỏ ngỏ (nói hai đường) | Tính cả ngày thứ 14 (team-answers dòng 1) |
| 7 | "Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi." | Tự thêm | Chưa có câu trả lời. Tự chốt: đổi một lịch sang ngày khác thì kiểm giới hạn như đặt mới; đổi giờ trong cùng ngày thì không kiểm. Lý do: nếu kiểm cả đổi giờ thì lịch cũ xa hơn 14 ngày (đã chốt giữ nguyên) không đổi giờ được |
| 8 | "Giới hạn được kiểm ở màn Đặt phòng." | Đổi điều đã chốt | Máy chủ phải kiểm và từ chối; màn hình chặn thêm chỉ để tiện (team-answers dòng 4) |
| 9 | (không có câu nào) "Hôm nay đặt được" | Thiếu | Hôm nay đặt được, ngày đã qua thì không (team-answers dòng 2) |
| 10 | (không có câu nào) "ngày thứ 14" là ngày nào | Thiếu | Chưa có câu trả lời. Tự chốt: hôm nay là ngày 0, ngày xa nhất là hôm nay + 14 (hôm nay 15/12 thì xa nhất 29/12). Lý do: "kể từ hôm nay" thường đếm hôm nay là mốc 0 |
| 11 | (không có câu nào) "hôm nay" theo giờ nào | Thiếu | Chưa có câu trả lời. Tự chốt: theo giờ Việt Nam (UTC+7) trên máy chủ. Lý do: người dùng ở Việt Nam; lấy giờ trình duyệt thì người dùng sửa đồng hồ là vượt được |
| 12 | "Đặt một ngày quá xa thì hệ thống xử lý hợp lý." | Bỏ ngỏ | Thay bằng tiêu chí đo được: đặt hôm nay + 15 bị máy chủ từ chối, lời báo có ngày hôm nay + 14 |
| 13 | Tiêu chí nghiệm thu chỉ có 2 dòng | Thiếu | Thêm: hôm nay được; hôm nay + 14 được; hôm qua bị từ chối; gọi thẳng máy chủ (bỏ qua màn hình) vẫn bị từ chối; lịch cũ xa hơn 14 ngày vẫn còn |
