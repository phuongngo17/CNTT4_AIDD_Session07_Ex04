# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm (đã chốt, docs/team-answers.md):
  - Được đặt xa nhất 14 ngày kể từ hôm nay, tính cả ngày thứ 14.
  - Hôm nay đặt được. Ngày đã qua thì không.
  - Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.
  - Máy chủ từ chối, không chỉ chặn trên màn hình.
  - Lời báo ghi rõ ngày xa nhất còn đặt được.
- Làm (chưa bàn trong buổi hỏi đáp, nhóm tự chốt):
  - Quyết định 1: Đếm ngày: hôm nay là ngày 0, ngày xa nhất là hôm nay + 14.
  - Quyết định 2: "Hôm nay" tính theo giờ Việt Nam (UTC+7) trên đồng hồ máy chủ, không theo máy người dùng.
  - Quyết định 3: Đổi một lịch sang ngày khác thì kiểm giới hạn như đặt mới. Đổi giờ trong cùng ngày thì không kiểm.
- Làm (nhóm tự chốt): lời báo khi bị từ chối, cả ngày quá xa lẫn ngày đã qua, theo mẫu "Chỉ đặt được từ hôm nay đến hết ngày 29/12/2026." (ngày thay theo hôm nay).
- Không làm:
  - Màn quản trị (đã chốt). 14 ngày là số cố định.
  - Hạn mức theo người (chưa bàn, nhóm tự chốt không làm trong spec này).
  - Duyệt ngoại lệ (chưa bàn, nhóm tự chốt không làm trong spec này).

## Hành vi
- "Hôm nay" là ngày theo giờ Việt Nam (UTC+7) trên đồng hồ máy chủ, không theo máy người dùng.
- Hôm nay là ngày 0. Ngày xa nhất đặt được là hôm nay + 14.
- Đặt một ngày từ hôm nay đến hết hôm nay + 14: máy chủ nhận.
- Đặt một ngày đã qua, hay một ngày sau hôm nay + 14: máy chủ từ chối, kể cả khi yêu cầu không đi qua màn hình. Lời báo theo mẫu "Chỉ đặt được từ hôm nay đến hết ngày <hôm nay + 14>.", ví dụ "Chỉ đặt được từ hôm nay đến hết ngày 29/12/2026." khi hôm nay là 15/12/2026.
- Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.
- Đổi một lịch sang ngày khác: máy chủ kiểm giới hạn như đặt mới.
- Đổi giờ một lịch trong cùng ngày: máy chủ không kiểm giới hạn, để lịch cũ xa hơn 14 ngày vẫn đổi giờ được.

## Trường hợp biên
- Ngày hôm nay + 14 đặt được. Ngày hôm nay + 15 bị từ chối.
- Hôm nay đặt được. Hôm qua bị từ chối.
- Ngày trên máy người dùng khác ngày trên máy chủ: máy chủ dùng ngày theo giờ Việt Nam (UTC+7) trên đồng hồ của máy chủ.
- Lịch cũ xa hơn 14 ngày: giữ nguyên; đổi giờ trong cùng ngày được; đổi sang ngày khác thì kiểm như đặt mới.

## Tiêu chí nghiệm thu
1. Hôm nay là 15/12/2026. Đặt ngày 15/12/2026 thì thành công.
2. Hôm nay là 15/12/2026. Đặt ngày 29/12/2026 thì thành công.
3. Hôm nay là 15/12/2026. Đặt ngày 30/12/2026 thì máy chủ từ chối, lời báo: "Chỉ đặt được từ hôm nay đến hết ngày 29/12/2026."
4. Hôm nay là 15/12/2026. Đặt ngày 14/12/2026 thì máy chủ từ chối, lời báo: "Chỉ đặt được từ hôm nay đến hết ngày 29/12/2026."
5. Hôm nay là 15/12/2026. Gửi yêu cầu đặt ngày 30/12/2026 thẳng tới máy chủ, không qua màn hình, thì máy chủ từ chối, lời báo: "Chỉ đặt được từ hôm nay đến hết ngày 29/12/2026."
6. Hôm nay là 15/12/2026 theo giờ Việt Nam (UTC+7) trên đồng hồ máy chủ, còn máy người dùng đang ở ngày 14/12/2026. Đặt ngày 14/12/2026 thì máy chủ từ chối; đặt ngày 15/12/2026 thì thành công.
7. Hôm nay là 15/12/2026. Một lịch đã đặt từ trước vào ngày 30/12/2026 vẫn còn nguyên, không bị hủy.
8. Hôm nay là 15/12/2026. Đổi giờ lịch có sẵn ngày 30/12/2026, vẫn trong ngày 30/12/2026, thì thành công.
9. Hôm nay là 15/12/2026. Đổi lịch có sẵn ngày 30/12/2026 sang ngày 29/12/2026 thì thành công.
10. Hôm nay là 15/12/2026. Đổi lịch có sẵn ngày 15/12/2026 sang ngày 30/12/2026 thì máy chủ từ chối, lời báo: "Chỉ đặt được từ hôm nay đến hết ngày 29/12/2026."
