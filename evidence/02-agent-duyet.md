# Kết quả agent duyệt (hội thoại mới, chỉ được xem spec và team-answers.md)

Lời giao: xem `ai-log.md`, mục 1, lần 1. Bảng dưới đây chép nguyên văn câu trả lời của agent.

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | "Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt." | đổi điều đã chốt | Team đã chốt 14 ngày, không phải một tháng. Sửa thành: "Chỉ cho đặt từ hôm nay đến hết ngày thứ 14 kể từ hôm nay, tính cả ngày thứ 14." |
| 2 | "hiện lời báo khi vượt." | thiếu | Team đã chốt nội dung lời báo. Sửa thành: "Lời báo ghi rõ ngày xa nhất còn đặt được", ví dụ "Chỉ đặt được đến hết ngày 29/12/2026". |
| 3 | "Không làm: hạn mức theo người; duyệt ngoại lệ." | tự thêm | Chưa có câu trả lời. Đề xuất: giữ hai mục này trong "Không làm" nhưng đánh dấu "chờ team xác nhận", hoặc bỏ đi. Riêng "Không làm màn quản trị" đã chốt thì phải thêm vào đây. |
| 4 | "Nếu muốn, thêm màn quản trị để đổi số ngày." | đổi điều đã chốt (và bỏ ngỏ) | Team đã chốt không làm màn quản trị. Xóa câu này và ghi vào "Không làm: màn quản trị (số ngày cố định là 14)." |
| 5 | "Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp." | bỏ ngỏ | Sửa thành: "Ngày sau ngày thứ 14 hoặc ngày đã qua thì máy chủ từ chối, lời báo ghi ngày xa nhất còn đặt được." Lời báo riêng cho ngày đã qua thì chưa có câu trả lời. Đề xuất ghi "Không đặt được ngày đã qua". |
| 6 | (không có) | thiếu | Team đã chốt hôm nay đặt được. Thêm câu: "Ngày hôm nay được đặt." |
| 7 | "Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên." | bỏ ngỏ | Team đã chốt giữ nguyên, kể cả khi xa hơn 14 ngày. Xóa vế "bị hủy". |
| 8 | "Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không." | bỏ ngỏ | Team đã chốt tính cả ngày thứ 14. Ví dụ: hôm nay là 15/12 thì đặt được đến hết 29/12, còn 30/12 thì bị từ chối. |
| 9 | "Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi." | tự thêm | Chưa có câu trả lời. Spec cũng không nói về đổi ngày. Đề xuất: đổi giờ trong cùng ngày thì không kiểm; đổi sang ngày khác thì kiểm như đặt mới. Cần team xác nhận. |
| 10 | "Giới hạn được kiểm ở màn Đặt phòng." | đổi điều đã chốt | Team đã chốt máy chủ phải từ chối. Sửa thành: "Máy chủ kiểm giới hạn và từ chối yêu cầu. Màn Đặt phòng có thể chặn thêm để tiện cho người dùng, nhưng không thay được việc kiểm ở máy chủ." |
| 11 | (không có) | thiếu | Chưa có câu trả lời về múi giờ của "hôm nay". Đề xuất: múi giờ cố định Asia/Ho_Chi_Minh, theo đồng hồ máy chủ. Cần team xác nhận. |
| 12 | "Đặt một ngày quá xa thì hệ thống xử lý hợp lý." | bỏ ngỏ | Sửa thành: "Đặt ngày thứ 15 (30/12 khi hôm nay là 15/12) thì máy chủ từ chối, lời báo ghi 'đặt được đến hết 29/12'." |
| 13 | "Đặt một ngày trong khoảng cho phép thì thành công." | thiếu | Tách thành: đặt hôm nay thì thành công; đặt đúng ngày thứ 14 thì thành công. |
| 14 | (không có) | thiếu | Thêm: (a) đặt hôm qua bị từ chối; (b) gọi thẳng API với ngày thứ 15 bị từ chối; (c) lịch cũ cách hôm nay hơn 14 ngày vẫn còn nguyên. |

Mức chắc chắn agent tự nêu: chắc với 1, 2, 4, 5, 6, 7, 8, 10, 12, 13, 14; với 3, 9, 11 chắc là chưa được chốt, còn cách chốt chỉ là đề xuất. Rủi ro lớn nhất agent nêu: không sửa dòng 10 thì vẫn đặt vượt được bằng cách gọi thẳng API.
