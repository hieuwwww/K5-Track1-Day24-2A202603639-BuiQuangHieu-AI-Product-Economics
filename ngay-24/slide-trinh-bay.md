# Ba slide trình bày · Nhiệm vụ 5

> **Bản minh họa do AI soạn:** Slide 1 và Slide 3 là ví dụ, chưa phải lời trình bày do học viên tự viết.

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

**Thử nghiệm nhỏ** gói TinMạch Voice AI giá **99.000 đồng/tháng** (40 lượt, vượt **3.200 đồng/lượt**), vì NPV cơ sở dương **1.646,8 triệu đồng** nhưng kịch bản xấu hết tiền vào **tháng 6**.

*Ví dụ:* thử trong 2 tháng với ít nhất 30 khách trả phí, trần chi tăng thêm 15 triệu đồng. Chỉ cân nhắc mở rộng khi doanh thu bình quân và chi phí có khách đạt ngưỡng thử nghiệm, đồng thời mô phỏng lại kịch bản xấu vẫn đủ tiền.


## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.012 đ | Sheet 1, B24 |
| Biên lợi nhuận gộp | 67,7% | Sheet 4, C7 |
| LTV ÷ CAC | 6,69× | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 1,70× | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,87 | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,61 | Sheet 4, D12 |
| NPV 24 tháng | 1.646,8 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -1.212,4 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 6 | Sheet 5, D47 |

Đối chiếu: LTV cơ sở **1.270.417 đ**, xấu **483.438 đ** (sheet 4 C9/D9); tiền mặt thấp nhất cơ sở **190,8 triệu**, xấu **−789,4 triệu** (sheet 5 C46/D46). Cơ sở không hết tiền trong 24 tháng.

## Slide 3 · Rủi ro

**Ví dụ:** Biến nguy hiểm nhất là doanh thu bình quân mỗi khách: giảm 20% làm NPV giảm **1.250,9 triệu đồng**. Khoản phí vượt lượt có thể hụt nếu khách dùng nhiều không mua thêm. Người phụ trách tăng trưởng kiểm doanh thu sau hoàn và giảm giá mỗi tuần.

- **NẾU** doanh thu bình quân dưới **110.653 đồng/khách/tháng**
- **TRONG** 2 tháng liên tiếp trên ít nhất 30 khách trả phí
- **THÌ** dừng mở rộng quảng cáo; thử lại hạn mức hoặc giá với nhóm dùng nhiều.
- **KHÔNG THÌ** không hạ giá gói tháng chỉ để kéo thêm khách.

Khi pilot không đạt, dừng quảng cáo thu hút mới sau tháng 2, hoãn tuyển và giữ chi phí phục vụ khách hiện tại; không chờ tới tháng 6 mới hành động.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
