# Nhật ký giao việc

Bài: duyệt `docs/specs/booking-window.md` đối chiếu với `docs/team-answers.md`, chốt lại chỗ hở, giao agent sửa spec. Không viết code.
Agent: Claude (không dùng Antigravity). Mỗi lần giao là một hội thoại mới, agent không thấy bảng em tự lập.

## 0. Bảng chỗ hở em tự lập trước khi hỏi agent

Bản đầy đủ: `evidence/01-bang-tu-lap.md` (ảnh `evidence/01-bang-tu-lap.png`).

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | "chỉ cho đặt trong khoảng một tháng tới" | Đổi điều đã chốt | Xa nhất 14 ngày kể từ hôm nay, tính cả ngày thứ 14 |
| 2 | "Nếu muốn, thêm màn quản trị để đổi số ngày." | Đổi điều đã chốt | Không làm màn quản trị; 14 ngày cố định |
| 3 | "Không làm: hạn mức theo người; duyệt ngoại lệ." | Tự thêm | Tự chốt: giữ ở Không làm, ghi rõ là chưa bàn |
| 4 | "web từ chối và báo lỗi phù hợp" | Bỏ ngỏ | Máy chủ từ chối; lời báo ghi ngày xa nhất còn đặt được |
| 5 | "Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên." | Bỏ ngỏ | Giữ nguyên |
| 6 | "Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không." | Bỏ ngỏ | Tính cả ngày thứ 14 |
| 7 | "Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi." | Tự thêm | Tự chốt: đổi sang ngày khác thì kiểm như đặt mới; đổi giờ cùng ngày thì không kiểm |
| 8 | "Giới hạn được kiểm ở màn Đặt phòng." | Đổi điều đã chốt | Máy chủ phải kiểm và từ chối |
| 9 | (không có) hôm nay đặt được | Thiếu | Hôm nay được, ngày đã qua thì không |
| 10 | (không có) "ngày thứ 14" là ngày nào | Thiếu | Tự chốt: hôm nay là ngày 0, xa nhất là hôm nay + 14 |
| 11 | (không có) "hôm nay" theo giờ nào | Thiếu | Tự chốt: giờ Việt Nam (UTC+7) trên máy chủ |
| 12 | "Đặt một ngày quá xa thì hệ thống xử lý hợp lý." | Bỏ ngỏ | Hôm nay + 15 bị máy chủ từ chối, lời báo có ngày hôm nay + 14 |
| 13 | Tiêu chí nghiệm thu chỉ có 2 dòng | Thiếu | Thêm hôm nay, ngày +14, hôm qua, gọi thẳng máy chủ, lịch cũ giữ nguyên |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Bạn là người duyệt spec. Không viết code, không sửa tệp, không dùng công cụ nào; chỉ đọc hai tài liệu dưới đây và trả lời bằng tiếng Việt. Nhiệm vụ: duyệt spec `docs/specs/booking-window.md` (giới hạn đặt phòng trước) đối chiếu với `docs/team-answers.md` (những điều đã chốt). Spec không được đổi, thêm hoặc bỏ ngỏ điều nào đã chốt. Tìm mọi chỗ: nói hai đường / bỏ ngỏ, tự thêm điều chưa ai chốt, đổi điều đã chốt, thiếu điều đã chốt hoặc thiếu chi tiết cần để làm được. Với mỗi chỗ, đề xuất chốt lại thế nào; nếu team-answers không có câu trả lời thì nói rõ "chưa có câu trả lời" và đề xuất. Trả về đúng một bảng Markdown: \| STT \| Câu trong spec \| Loại \| Chốt lại thế nào \|. Sau bảng, một dòng nói bạn có chắc chắn với từng dòng không." (kèm nguyên văn hai tệp, không kèm bảng của em) | Bảng 14 dòng (`evidence/02-agent-duyet.md`, ảnh `02-agent-duyet.png`); tự nhận chắc với 11 dòng, 3 dòng (3, 9, 11) chỉ là đề xuất | So từng dòng với bảng em tự lập ở mục 0 và với từng câu của `team-answers.md`; kết quả so ở mục 3 |
| 2 | "Sửa một spec tiếng Việt. Không viết code, không dùng công cụ nào; chỉ trả về nội dung Markdown đầy đủ của tệp spec mới [...] Ràng buộc: Giữ đúng năm mục và thứ tự [...]. Mỗi điều trong spec mới phải lấy từ "Điều đã chốt" hoặc "Quyết định thêm" dưới đây. Không tự thêm điều nào khác [...]. Không còn câu nào nói hai đường ("hoặc", "có thể", "nếu muốn", "phù hợp", "hợp lý"). Ở mục Phạm vi, ghi rõ ba quyết định thêm số 1, 2, 3 là "chưa bàn trong buổi hỏi đáp, nhóm tự chốt" [...]. Tiêu chí nghiệm thu phải kiểm được: mỗi tiêu chí nêu ngày cụ thể theo ví dụ "hôm nay là 15/12/2026" và kết quả mong đợi." (kèm spec cũ, sáu điều đã chốt và năm quyết định thêm ở mục 2) | Spec mới đủ năm mục, 10 tiêu chí nghiệm thu, kèm danh sách chỗ đã đổi; agent nói đã rà từ cấm "bằng mắt" | `diff -u evidence/00-spec-goc.md docs/specs/booking-window.md` (`evidence/03-diff-spec.txt`, ảnh `03-diff-spec.png`), đọc từng dòng `+`; `grep -nE 'hoặc\|có thể\|nếu muốn\|phù hợp\|hợp lý\|một tháng\|màn Đặt phòng'` ra "không còn"; `date -d '2026-12-15 +14 day'` ra `29/12/2026` khớp ví dụ trong spec |

## 2. Quyết định đã chốt

Sáu điều trong `docs/team-answers.md` giữ nguyên. Dưới đây là chỗ buổi hỏi đáp chưa trả lời, em tự chốt.

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| "Ngày thứ 14" đếm từ đâu | Hôm nay là ngày 0, xa nhất là hôm nay + 14 (hôm nay 15/12 thì đến hết 29/12) | "Kể từ hôm nay" thường lấy hôm nay làm mốc 0; khi kết hợp với "tính cả ngày thứ 14" thì ra 15 ngày được đặt, ranh giới rõ |
| "Hôm nay" theo giờ nào | Giờ Việt Nam (UTC+7) trên đồng hồ máy chủ | Người dùng ở Việt Nam; dùng giờ máy người dùng thì sửa đồng hồ là vượt được, trái ý "máy chủ phải từ chối" |
| Đổi lịch có sẵn | Đổi sang ngày khác thì kiểm như đặt mới; đổi giờ trong cùng ngày thì không kiểm | Nếu không kiểm khi đổi ngày thì đặt hôm nay rồi đổi sang ngày xa là lách được; nếu kiểm cả đổi giờ thì lịch cũ xa hơn 14 ngày (đã chốt giữ nguyên) không đổi giờ được |
| Lời báo khi đặt ngày đã qua | Cùng mẫu với ngày quá xa: "Chỉ đặt được từ hôm nay đến hết ngày <hôm nay + 14>." | Điều đã chốt "lời báo ghi rõ ngày xa nhất còn đặt được" không chỉ nói về ngày quá xa; một mẫu cho cả hai trường hợp thì không phải đoán |
| Hạn mức theo người, duyệt ngoại lệ | Không làm trong spec này, ghi rõ "chưa bàn, nhóm tự chốt" | Không ai yêu cầu; ghi nhãn để người đọc không tưởng đây là điều team đã chốt |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

So bản duyệt của agent (lần 1) với bảng em tự lập:

- Agent tìm thêm được: (a) câu "hiện lời báo khi vượt" ở mục Phạm vi cũng thiếu nội dung lời báo (em chỉ bắt ở mục Hành vi); (b) lời báo cho ngày đã qua chưa có câu trả lời; (c) mục Không làm phải ghi thêm "màn quản trị".
- Agent bỏ sót: "ngày thứ 14" đếm từ đâu (dòng 10 của em). Agent tự ngầm hiểu hôm nay là ngày 0 (ví dụ 29/12) mà không nêu đây là chỗ chưa chốt.
- Agent báo nhầm: không có dòng nào sai loại hẳn, nhưng dòng 13 xếp câu "Đặt một ngày trong khoảng cho phép thì thành công." vào loại "thiếu" trong khi câu đó đúng, chỉ chưa đủ ca biên.

Chỗ lệch em chọn ghi:

- Lệch gì: ở dòng 5, agent đề xuất lời báo cho ngày đã qua là "Không đặt được ngày đã qua". Câu này không ghi ngày xa nhất còn đặt được, trái với điều đã chốt "Lời báo ghi rõ ngày xa nhất còn đặt được". Ngoài ra agent tự đoán cách đếm "ngày thứ 14" mà không báo.
- Phát hiện bằng cách nào: đối chiếu đề xuất của agent với từng câu trong `team-answers.md`; so bảng agent với bảng em lập trước (`evidence/01-bang-tu-lap.md`), thấy agent không có dòng nào về cách đếm ngày.
- Đã xử lý và kiểm lại ra sao: không dùng đề xuất đó. Em chốt một mẫu lời báo chung cho cả hai trường hợp và chốt cách đếm ngày (mục 2), đưa cả hai vào lời giao lần 2. Đọc diff spec mới: Hành vi và tiêu chí 4 ghi "Đặt ngày 14/12/2026 thì máy chủ từ chối, lời báo: "Chỉ đặt được từ hôm nay đến hết ngày 29/12/2026."", Phạm vi ghi "Quyết định 1: Đếm ngày: hôm nay là ngày 0, ngày xa nhất là hôm nay + 14."

Khi đọc lại phần thay đổi ở lần 2, em không thấy agent thêm điều nào ngoài sáu điều đã chốt và năm quyết định. Điều em giữ nhưng ghi lại: mục Phạm vi nhắc lại gần hết mục Hành vi, nên sau này sửa một chỗ phải nhớ sửa chỗ kia.
