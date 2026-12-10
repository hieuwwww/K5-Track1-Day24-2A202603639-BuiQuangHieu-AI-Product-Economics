# TinMạch Voice AI · Lab Ngày 24 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Hoàn thành phần tính toán Lab 24 và chuẩn bị bản đối chiếu để học viên tự viết các mục cá nhân.

**Architecture:** Workbook mẫu là nguồn công thức; đầu vào kinh tế Voice không lẫn số đề giả định. Kết quả đã tính lại là nguồn duy nhất cho tài liệu đối chiếu và các câu hỏi phản biện.

**Tech Stack:** Excel `.xlsx`, LibreOffice để tính lại, Python 3 và script kiểm sẵn có, Markdown.

**Spec:** [Phạm vi đã chốt](../specs/2026-12-10-tinmach-voice-design.md)

## Global Constraints

- Chỉ điền ô nhập; giữ đường dẫn, tên sheet và công thức mẫu; không điền sheet nội bộ.
- Phần A dùng triệu đồng; phần sản phẩm dùng đồng trừ bảng độ nhạy hiển thị triệu đồng.
- Mỗi giá trị kinh tế có nguồn truy được hoặc ghi là giả định kèm lý do và phép đo. Không coi test demo là bằng chứng thương mại.
- Tách phần học viên tự viết khỏi hỗ trợ tính toán; không công bố dữ liệu riêng hoặc nộp thay.

## Review Focus

- Thu tiền trước khác doanh thu được ghi nhận: kiểm G33, G52 và G71 ở Task 1.
- Hạ tầng trả cố định không tính lặp với chi phí theo lượt: kiểm phân loại ở Task 2.
- Phương án không giới hạn và giá vượt phải dùng cùng giá vốn, không chỉ tiền token: kiểm B19 và dòng 30–32 ở Task 2.
- Kịch bản xấu phải có hai cú sốc đủ mạnh ngay cả khi biên gộp tốt: kiểm B21/B22 sheet 3 ở Task 2.
- Cache công thức cũ hoặc làm tròn lệch giữa tài liệu và Excel: đối chiếu toàn bộ số ở Task 3.

---

### Task 1: Tính ba báo cáo Trợ Lý Xanh

**Files:** Điền phần số `ngay-24/CS9_Workshop.xlsx`; kiểm bằng script có sẵn và cột G.

**Interfaces:** Dữ liệu giao dịch A7:F17 → kết quả C21:E31, C37:C51, C57:C70. Chừa phần phân loại và câu trả lời bằng lời cho học viên.

- [ ] Chạy `python3 check_setup.py` và `python3 scripts/kiem_nop_bai.py` để ghi baseline; setup phải báo `Sẵn sàng`, bản mẫu phải còn ô thiếu.
- [ ] Lập theo kỳ từng tháng; tính riêng bảng cân đối và lưu chuyển gián tiếp. Điền các ô số vàng và không gõ đè ô công thức.
- [ ] Tính lại file; xác nhận G33, G52, G53, G71, G72 báo `Đạt`; giải thích nguồn chênh lệch tiền và lãi bằng phép tính nháp để học viên kiểm.

### Task 2: Chi phí Voice, giá và ba kịch bản

**Files:** Điền `ngay-24/CS9_Workshop.xlsx` sheet 0–3; sửa mục 1 `README.md` bằng thông tin xác minh được; thêm `ngay-24/doi-chieu-tinmach.md` để lưu căn cứ và phần đối chiếu.

**Interfaces:** Sheet 1 B24/B26 → Sheet 2 bảng giá và hai phân khúc → Sheet 3 C7:C13 → Sheet 4 chỉ số khách và Sheet 5 dòng tiền. Báo cáo P-068 chỉ là bằng chứng phạm vi kỹ thuật.

- [ ] Kiểm nguồn model, ASR/TTS và đường xử lý trong repo demo; ghi rõ phần đo thật, giá tham khảo và phần suy ra. Đặt chi phí audio biến đổi theo lượt ở sheet 1, chi phí trả cố định ở sheet 3.
- [ ] Điền sheet 0–3: lượt hỏi bằng giọng nói, giá gói có hạn mức, hai mức dùng, mốc chi phí tra cứu thủ công và bảy đầu vào cơ sở. Đối tác 0% vì mô hình bán trực tiếp; tham chiếu gói không giới hạn chỉ để so sánh. Đưa căn cứ vào cột nguồn hoặc bản đối chiếu tương ứng để học viên rà lại và tự diễn đạt.
- [ ] Sau tính lại, xác nhận tỷ trọng B18 = `Đạt`, đối chiếu B19 với 3 × B24 sheet 1 (giữ và ghi giải thích nếu cảnh báo thật); kiểm ba phép thử giá dòng 29–32; B21 và B22 sheet 3 đều `Đạt`; Sheet 5 B66 có tên biến và C72:C77 đọc được.

### Task 3: Đối chiếu và bàn giao phần cá nhân

**Files:** `ngay-24/doi-chieu-tinmach.md`, `ngay-24/AI_SUPPORT_LOG.md`; giữ template `slide-trinh-bay.md` và các ô cá nhân để học viên hoàn thiện hoặc đưa số tham chiếu có nhãn rõ.

**Interfaces:** Kết quả đã lưu từ workbook → bảng số để học viên viết sheet 7 và slide; AI log chỉ ghi công việc thực tế.

- [ ] Recalculate khi lưu. `python3 scripts/tom_tat.py` phải đọc được ba NPV, biến nhạy nhất và ngưỡng; kiểm toàn bộ địa chỉ công thức vẫn còn so với bản ban đầu và không có lỗi giao diện Excel mới.
- [ ] Ghi các số cơ sở/xấu cho biên, LTV, CAC, hoàn vốn, tiền đáy/hết tiền và ngưỡng trong bản đối chiếu. Nêu tối thiểu hai câu hỏi phản biện; không viết nhận định cá nhân thay học viên.
- [ ] Ghi phần AI thực sự đã hỗ trợ, không tự nhận học viên đã tự kiểm. Chạy lại `python3 scripts/kiem_nop_bai.py`; liệt kê lỗi còn lại do phần học viên phải viết, không gọi bản chưa đủ là sẵn sàng nộp. Không commit/push ngoài yêu cầu của người dùng.
