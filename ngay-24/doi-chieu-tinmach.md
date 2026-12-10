# TinMạch Voice AI · Bảng đối chiếu Lab 24

Đây là bản tính để đối chiếu và phản biện, không phải báo cáo doanh thu thật. Các ô G7:G17, C75:C77 (sheet A), A15/A18/A21/A24/A27 (sheet 7), cùng Slide 1 và Slide 3 hiện là **ví dụ do AI soạn** để học viên tham khảo và tự viết lại. Nguồn sản phẩm: [P-068/TinMạch AI](https://github.com/AI20K-Build-Phase-Cohort-5/P-068). Không giả định TA mở được repo demo nếu quyền truy cập bị hạn chế.

## 1. Dữ liệu nào được dùng?

| Tài liệu trong P-068 | Dùng để làm gì | Không suy ra |
|---|---|---|
| `README.md` (mục Voice AI) | Xác định người dùng, luồng hỏi tin tiếng Việt, các nhà cung cấp ASR/LLM/TTS | Tỷ lệ trả tiền, số lượt mỗi tháng hoặc giá bán |
| `services/voice/agent/cp5/openai_adapter.py` | Mặc định cấu hình `MODEL_GENERATE` là `gpt-4o`; môi trường có thể đặt khác | Model thực tế hoặc số token đã tính phí trong từng lần demo |
| `reports/pre_merge_voice/performance_report.md`, 26/11/2026 | Benchmark pipeline RSS fallback dùng `llm=None`, không phải lượt thoại tính phí | Giá vốn, token, TTFA, tải đồng thời, tỷ lệ lỗi sản xuất |
| `reports/pre_merge_voice/microphone_e2e.md`, 26/11/2026 | Kiểm tra capture và LiveKit với fixture im lặng; lượt nói đến audio trả về được ghi `BLOCKED` | Bằng chứng đã chạy thành công hoặc đã đo chi phí đầu-cuối |

GPT-4o được dùng làm **mốc chi phí theo cấu hình demo**, không phải đề xuất triển khai mới. Trang model OpenAI tra 10/12/2026 ghi trạng thái **Deprecated**, giá chuẩn **2,50 USD/triệu token vào** và **10 USD/triệu token ra**.[1] Nếu chuyển model, cần chạy lại chi phí lẫn kiểm chất lượng tiếng Việt. Tỷ giá **26.170 đ/USD** là số tham khảo trong sheet 9, B12 ngày 04/10/2026, không phải giá hiện hành.

## 2. Phần A · Kiểm bằng phép tính (triệu đồng)

- Dòng 7–9: tách vốn góp, nợ gốc và nguyên giá tài sản khỏi các khoản ghi vào kết quả từng tháng. Lãi vay `300 × 12% ÷ 12 = 3`; khấu hao `360 ÷ 36 = 10` mỗi tháng.
- Dòng 10–17: kiểm riêng ngày thu/chi và kỳ ghi nhận: doanh thu gói tháng; trả trước ngân hàng X; nghiệm thu công ty Y; hóa đơn AI; người kiểm tra; đội phát triển/bán hàng; văn phòng; thuế.
- Câu 1: lợi nhuận sau thuế tháng 1, 2, 3 lần lượt `−108 / +2 / −68`. Tiền mặt tháng 2: `80 − (15 + 10 + 120 + 20 + 3) = −88`; khoản nghiệm thu `90` chưa thu.
- Câu 2: `240 ÷ 12 = 20` doanh thu mỗi tháng; sau tháng 3 chưa phục vụ `240 − 3 × 20 = 180`, kiểm bên nợ phải trả C44.
- Câu 3: đối chiếu dòng tiền kinh doanh `−174 + 30 − 90 + 35 + 180 = −19`. Phân biệt khách trả trước và chưa trả nhà cung cấp với lợi nhuận, rồi kiểm tiền cuối kỳ `−19 − 360 + 1.300 = 921`.

## 3. Giá vốn và giá thử (đồng)

Một việc tính cho **lượt hỏi tin hoàn tất**. Lượt bị lỗi không xuất hóa đơn thêm. Để đo đúng mẫu số, cộng cả chi phí của lượt thất bại, phiên mic chờ và lần gọi lại trong kỳ, rồi chia cho số lượt hoàn tất. Bản tính hiện chỉ có đệm giả định; chưa đo phút thoại, ký tự TTS, tỷ lệ thất bại hay phí bản quyền nguồn. Cần chốt quyền sử dụng tin trước pilot, và thêm phí bản quyền nếu có báo giá.

| Giá vốn mỗi việc | Giá trị làm tròn | Ô sheet 1 |
|---|---:|---|
| LLM, đã gồm đệm gọi lại | 432 | B21 |
| Người kiểm tra theo tỷ lệ | 150 | B22 |
| ASR/TTS, truy xuất/LiveKit tăng theo lượt, QA mẫu, phí thanh toán và log | 430 | B23 |
| Tổng | 1.012 | B24 |
| Giá sàn 3× | 3.035 | B26 |

Giá giả thuyết: **99.000 đ/tháng**, gồm **40 lượt**, thêm **3.200 đ/lượt** vượt mức. Giả sử nhóm thường dùng 30 lượt, nhóm dùng nhiều dùng 120 lượt, tỷ trọng tương ứng 80/20. Không suy mức sẵn sàng trả từ thời gian tự tra cứu.

| Phép thử | Số đọc từ sheet 2 | Câu hỏi để tự giải thích |
|---|---|---|
| Neo chi phí công quy đổi (không thay nhân viên) | 99.000 đ = 66,0% mốc 150.000 đ; khách dùng nhiều trả 355.000 đ = 236,7% cùng mốc (C29:C30) | Khách nhiều có tin rằng giá trị của họ tăng theo số lượt, hay họ sẽ dùng nguồn miễn phí? |
| Giá vốn phục vụ / doanh thu của khách dùng nhiều | 34,2% có hạn mức, 122,6% nếu 99.000 đ không giới hạn (E30:E31) | Vì sao sheet ghi “Tiền AI” nhưng tỷ lệ dùng **toàn bộ giá vốn**? Nếu chỉ lấy LLM B21 × 120 / 355.000 thì khoảng 14,6%; không dùng số này để thay phép thử chuẩn. |
| Biên sau chia đối tác | 67,7% với chia 0% (B27/B32); trần hòa vốn mô hình khoảng 26,3% (sheet 5 C77) | Trần NPV không phải đề xuất hoa hồng. Còn biên đủ bù biến động hay không? |

Gói không giới hạn lỗ gộp khoảng **22.417 đ/khách dùng nhiều/tháng** (99.000 − 121.417, sheet 2). Nhóm dùng nhiều đóng **47,3% doanh thu** dù chỉ là 20% khách. Mốc công quy đổi 150.000 đ dựa trên 40 lượt nên tỷ lệ 236,7% không phải so sánh cùng khối lượng với nhóm dùng 120 lượt. Phí vượt 3.200 đ chỉ còn khoảng **5,4%** dư địa tăng giá vốn trước khi thấp hơn sàn 3× (`3.200 ÷ B26 − 1`). Theo dõi phí thanh toán trên doanh thu thực; workbook đang dùng proxy theo lượt, nên không phản ánh hoàn hảo phí theo phần trăm doanh thu.

## 4. Ba kịch bản 24 tháng

| Chỉ số | Lạc quan | Cơ sở | Xấu |
|---|---:|---:|---:|
| ARPU (đ/tháng) | 165.220 | 150.200 | 120.160 |
| Biên gộp | 73,5% | 67,7% | 51,5% |
| LTV trên lợi nhuận gộp (đ) | 2.531.459 | 1.270.417 | 483.438 |
| CAC (đ) | 152.000 | 190.000 | 285.000 |
| LTV/CAC | 16,65× | 6,69× | 1,70× |
| Hoàn vốn CAC (tháng) | 1,25 | 1,87 | 4,61 |
| NPV (triệu đ) | 7.207,1 | 1.646,8 | −1.212,4 |
| Tiền mặt thấp nhất trong mô hình (triệu đ) | 283,9 | 190,8 | −789,4 |
| Tháng đầu hết tiền | Không trong kỳ | Không trong kỳ | 6 |
| Hoàn vốn dự án (tháng) | 8 | 13 | Chưa hoàn vốn |

Nguồn: sheet 3–5. Churn xấu **12,8%** so với **8%** cơ sở; CAC xấu **285.000 đ** so với **190.000 đ**. Số dư âm sau tháng 6 biểu diễn thiếu vốn nếu vẫn tiếp tục kịch bản, không phải tiền thực có thể chi. Lạc quan phụ thuộc tăng trưởng kép và churn thấp; không dùng như dự báo đã xác thực. Hệ số chi phí sheet 3 áp lên **toàn bộ giá vốn phục vụ**, không chỉ token. Mô hình đơn giản chưa mô phỏng thuế, độ trễ nhận tiền, chi phí theo bậc, hay phản ứng của số khách khi đổi giá.

### Độ nhạy và mức cảnh báo

- `B66`: **Doanh thu bình quân giảm**. Giảm 20% riêng ARPU, NPV từ **1.646,8 xuống 395,9 triệu đ** (giảm **1.250,9 triệu đ**, dòng 58). Dòng 68 thay nhóm dùng nhiều bằng khách thường là phép thử riêng, không nằm trong nhóm biến được xếp hạng: NPV còn **273,2 triệu đ**.
- Cách đo ARPU: người phụ trách tăng trưởng đối chiếu doanh thu gói + phí vượt đã ghi nhận sau hoàn/giảm giá và chia cho khách trả phí hoạt động; chia theo nhóm dùng, cập nhật hằng tuần theo cửa sổ 30 ngày. Đây là vai trò đề xuất, chưa giao cho người cụ thể.

| Ô sheet 5 | Ngưỡng NPV hòa vốn tham khảo khi đổi một biến | Báo nguy |
|---|---:|---|
| C72 · ARPU tối thiểu | 110.653 đ/khách/tháng | Thấp hơn ngưỡng |
| C73 · Biên gộp tối thiểu | 41,3% | Thấp hơn ngưỡng |
| C74 · CAC tối đa | 436.176 đ | Cao hơn ngưỡng |
| C75 · Khách mới tháng đầu | 80 (làm tròn lên từ 79,9) | Dưới 80 |
| C76 · Chi phí cố định | 134.848.388 đ/tháng | Cao hơn ngưỡng |
| C77 · Chia đối tác | 26,3% | Cao hơn ngưỡng |

Đây là các ngưỡng riêng lẻ nội suy từ mẫu, không phải sáu điều kiện đạt đồng thời là an toàn. Kiểm dòng tiền và NPV chung khi nhiều biến cùng xấu; tránh dùng trần NPV thay cho hạn mức chi nếu tiền mặt thấp.

## 5. Chuẩn bị phần tự viết

- **Sheet A:** hoàn thiện G7:G17 và C75:C77 bằng lời của bạn; đối chiếu phép tính phía trên.
- **Sheet 7, A15:** quyết định gì khi cơ sở NPV dương nhưng xấu hết tiền tháng 6? Nếu muốn thử nghiệm nhỏ, nêu số khách trả tiền, thời hạn, trần chi và điều kiện mở rộng. Viết kế hoạch trước tháng 6: chọn khoản sẽ dừng (ví dụ quảng cáo thu hút mới), khoản sẽ hoãn (ví dụ tuyển thêm hoặc mở rộng kênh), và khoản phải giữ (chi phí phục vụ khách hoặc rà quyền nguồn).
- **A18/A21:** dùng cả ba phép thử và giải thích vì sao ARPU dễ hụt, không nhầm giá vốn với doanh thu. **A24:** tự đặt cửa sổ và mẫu tối thiểu cho ngưỡng ARPU; điền hành động dừng/siết cụ thể và việc cấm làm. **A27:** chép sáu ngưỡng phía trên và xác nhận ai thực sự theo dõi mỗi chỉ số.
- **Slide 1 và 3:** tự viết quyết định và lý do bằng số, rồi nêu rủi ro và luật xử lý. Slide 2 đã có bảng đối chiếu. Hoàn thiện phần việc đã làm trong AI log; rà các giả định và tự viết lại lý do ở cột nguồn theo yêu cầu nộp cá nhân.

**Hai câu phản biện:** (1) Nếu ARPU giảm 20%, dự án còn NPV dương bao nhiêu, và đó có phải kịch bản xấu kết hợp không? (2) Nếu toàn bộ nhóm dùng nhiều rời đi và được thay bằng khách thường (cả mức dùng và giá vốn cùng đổi), NPV còn bao nhiêu? Vì sao kết quả đó không phải kịch bản họ vẫn dùng 120 lượt nhưng không trả phí vượt?

## Sources

[1] https://developers.openai.com/api/docs/models/gpt-4o — OpenAI · GPT-4o
    > "| Input | $2.5 | 1M tokens |"
    > "| Output | $10 | 1M tokens |"
