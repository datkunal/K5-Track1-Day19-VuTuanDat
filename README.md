# K5-Track1-Day19-VuTuanDat

Lab ngày 19 · Track 1 AI Product Management · 2–3/12/2026. Kế thừa bài ngày 17: [K5-Track1-Day17-VuTuanDat](https://github.com/datkunal/K5-Track1-Day17-VuTuanDat).

**Làm cá nhân** (thành viên: [TEAM.md](TEAM.md)). Chỗ khác format nhóm 3 người:

| Đề yêu cầu | Bài này | Ảnh hưởng |
|---|---|---|
| 3 thành viên, mỗi người dựng 1 option | 1 người dựng cả A/B/C | Không có góc nhìn khác nhau khi dựng. Giữ 70/30 bằng cách dùng chung một file, chung component |
| Bấm thử chéo nội bộ | Chạy kịch bản bấm tự động qua cả 3 option | Bắt được lỗi kỹ thuật, nhưng không thay được một người thật bấm thử |
| 3 tester, 3 Feedback Note | **1 tester (P1)**, 1 Feedback Note | Không có pattern giữa nhiều người. Thứ tự A/B/C không luân phiên được, nên có hiệu ứng học |

| File | Nội dung |
|---|---|
| [three-option-design-sheet.md](three-option-design-sheet.md) | Chặng 1–5: Hypothesis, Comparison Contract, Decision Table, annotation, kịch bản test |
| [prototype-link.md](prototype-link.md) · [prototype/index.html](prototype/index.html) | Prototype A/B/C |
| [prototype-feedback-2A202603744.md](prototype-feedback-2A202603744.md) | Phiếu ghi phiên thử với P1 |
| [group-feedback-synthesis.md](group-feedback-synthesis.md) | Tổng hợp và Next Change |
| [ai-support-log.md](ai-support-log.md) | Nhật ký dùng AI |

---

## 1. Case

**Case 3: Ví điện tử, chuyển tiền bằng một câu**, giữ nguyên từ ngày 17.

## 2. Hypothesis Problem

> **Khi** nhận tin chia tiền trong nhóm chat (ảnh hoá đơn tổng và số tài khoản) lúc đang bận việc, ví dụ sắp vào họp, **người chuyển**, tức nhân viên văn phòng còn nợ phần tiền ăn chung với đồng nghiệp, **gặp khó khi** trả đúng phần của mình cho người trả hộ, **bởi vì** họ phải tự tính phần tiền từ hoá đơn tổng (có cả món chung lẫn món gọi riêng) và lục lại chat để tìm số tài khoản, hai bước nằm trước app chuyển tiền, **dẫn đến** việc hoãn "lát nữa chuyển" rồi quên, tới khi có tín hiệu trong nhóm mới trả, có khi trả theo con số của người khác.

Bằng chứng (Insight 1 và 2 ngày 17, chỉ từ 1 người là P1): *"chị ấy chỉ chụp mỗi tờ hóa đơn tổng chứ không ghi rõ mỗi người bao nhiêu"* · *"Cái lâu nhất là lúc phải lội ngược tin nhắn trên nhóm chat để tìm xem số tài khoản"* · *"họp xong lại bị cuốn vào việc khác nên quên bẵng đi"*.

**Ẩn số buổi thử cần trả lời:** khi ví làm sẵn bước tính tiền và tìm người nhận ở ba mức tự trị khác nhau, người dùng tin con số ví đưa ra tới đâu, có tự kiểm minh chứng không, và có chấp nhận việc ví tự đọc chat không. Chi tiết: [design sheet, Chặng 1](three-option-design-sheet.md#chặng-1--khoá-giả-thuyết).

## 3. Three Solution Options

Fixture chung: hoá đơn bún chả 260k cho 5 người, trong đó có 1 nem cua bể 35k tester gọi riêng. Phần đúng là **80k**, chia đều ra 52k là sai. Người nhận là Nguyễn Thu Hương · Techcombank, lịch sử có thêm một người trùng tên Hương.

| | Cơ chế | Mức tự trị | Link |
|---|---|---|---|
| **A · Gõ một câu** | Người dùng tự tính rồi gõ "chuyển chị Hương 80k…". Ví chỉ bóc tên, số tiền, lời nhắn từ câu, hỏi lại khi trùng tên, không đọc hoá đơn | Thấp: người dẫn | [mở A→B→C](https://datkunal.github.io/K5-Track1-Day19-VuTuanDat/prototype/?order=ABC) |
| **B · Tách hoá đơn cùng AI** | Người dùng chọn ảnh hoá đơn và tin số tài khoản. Ví tách từng món, người dùng đánh dấu món nào của mình, ví cộng tiền và khớp người nhận | Trung bình: cùng làm | [mở B→C→A](https://datkunal.github.io/K5-Track1-Day19-VuTuanDat/prototype/?order=BCA) |
| **C · Ví tự phát hiện** | Ví đã được cấp quyền đọc nhóm chat tự phát hiện khoản nợ, soạn lệnh chia đều kèm cảnh báo món lẻ, đẩy thông báo. Người dùng chuyển, sửa, hẹn nhắc sau họp hoặc bỏ qua. Ví không bao giờ tự chuyển tiền | Cao: AI khởi động, người duyệt | [mở C→A→B](https://datkunal.github.io/K5-Track1-Day19-VuTuanDat/prototype/?order=CAB) |

Comparison Contract, Distance Check và Human–AI Decision Table nằm ở [design sheet](three-option-design-sheet.md).

## 4. Đóng góp của từng thành viên

### Vũ Tuấn Đạt · 2A202603744

<!-- KHUNG do AI dựng: chỉ có tiêu đề và câu hỏi gợi ý. Nội dung Đạt tự viết bằng lời của mình rồi xoá các dòng gợi ý (in nghiêng). -->

**Option phụ trách:** A, B và C (làm một mình).

**Đóng góp vào Human–AI Decision Table**

*Gợi ý: trụ cột nào bạn thấy khó quyết nhất (ví dụ C nên Act hay Ask ở bước chốt số tiền)? Bạn đồng ý với lựa chọn nào trong bảng, và vì sao giữ nguyên bản AI soạn?*

…

**Việc mình tự làm và việc giao cho AI**

*Gợi ý: đối chiếu cột "Học viên đã làm / quyết định gì" trong [ai-support-log.md](ai-support-log.md). Những quyết định nào là của bạn (làm một mình, chọn HTML, duyệt Chặng 1–3 và 5, tự bấm thử)? Phần nào AI làm (soạn nháp, viết code)?*

…

**Phiên thử với P1**

*Gợi ý: điền sau khi test. Bạn tự điều phối phiên, tự ghi Feedback Note và tự quyết Next Change.*

…

**Hỗ trợ đồng đội**

Không có đồng đội (làm một mình, xem [TEAM.md](TEAM.md)).

## 5. Dữ liệu kiểm thử & Bài học

> **Chưa test.** Mục này điền sau phiên với P1.

- **Phiên do Vũ Tuấn Đạt dẫn (P1):** tóm tắt từ [prototype-feedback-2A202603744.md](prototype-feedback-2A202603744.md): …
- **Bảng tổng hợp:** [group-feedback-synthesis.md](group-feedback-synthesis.md)
- **Next Change:** …
- **Still Unproven:** …

## 6. AI Support Log

Chi tiết: [ai-support-log.md](ai-support-log.md).

- **Công cụ:** Claude (Claude Code). Người dùng: Vũ Tuấn Đạt.
- **AI hỗ trợ:**
  - Soạn nháp Chặng 1–3 và 5 từ tài liệu ngày 17.
  - Viết fixture và toàn bộ code prototype với canned output.
  - Chạy kiểm tra kỹ thuật tự động.
- **Lỗi của AI đã sửa:** bộ tách số tiền và tô vàng ở Option A.
- **AI không làm:** không điền kết quả test, không viết quote, không viết phần Đóng góp và Bài học.
