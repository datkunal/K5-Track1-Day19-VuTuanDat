# Three-Option Design Sheet · Lab ngày 19

Case 3: **Ví điện tử, chuyển tiền bằng một câu**, giữ nguyên từ ngày 17.

Đầu vào lấy từ repo ngày 17 [K5-Track1-Day17-VuTuanDat](https://github.com/datkunal/K5-Track1-Day17-VuTuanDat):

- Insight Summary: README mục 4
- Practice Notes và transcript của P1: thư mục `interview/`
- Solution Parking Lot: README mục 2.8
- Conversation Guide: README mục 3

Ngày 17 chỉ có **1 cuộc phỏng vấn (P1)**, nên mọi bằng chứng dưới đây là tín hiệu từ một ca, chưa phải pattern.

---

## Chặng 1 · Khoá giả thuyết

### 1.1 Đọc lại Insight Summary ngày 17

| Câu hỏi | Trả lời |
|---|---|
| Insight nào là điểm tựa cho prototype hôm nay? | **Insight 1:** chỗ nghẽn nằm *trước* app chuyển tiền. P1 hoãn vì sắp họp và chưa biết mình nợ bao nhiêu. Lúc chuyển thật, bước lâu nhất là lục chat tìm số tài khoản. Bấm trong app ngân hàng thì nhanh. Insight 2 (hoãn thì quên, chỉ nhớ ra nhờ tín hiệu trong nhóm) là điểm tựa phụ cho Option C |
| Ẩn số nào muốn buổi thử trả lời? | Khi ví làm sẵn bước tính phần tiền và tìm người nhận ở ba mức tự trị khác nhau, người dùng tin con số ví đưa ra tới mức nào? Họ có tự kiểm minh chứng (món gọi riêng) không, hay chấp nhận luôn số chia đều? |

### 1.2 Hypothesis Problem (5 thành tố)

> **Khi** nhận tin chia tiền trong nhóm chat (ảnh hoá đơn tổng và số tài khoản) lúc đang bận việc, ví dụ sắp vào họp *(Situation)*, **người chuyển**, tức nhân viên văn phòng còn nợ phần tiền ăn chung với đồng nghiệp *(User)*, **gặp khó khi** trả đúng phần của mình cho người trả hộ *(Job)*, **bởi vì** họ phải tự tính phần tiền từ hoá đơn tổng (có cả món chung lẫn món gọi riêng) và lục lại chat để tìm số tài khoản. Hai bước này nằm trước app chuyển tiền và khó làm trong vài phút rảnh *(Barrier)*, **dẫn đến** việc hoãn "lát nữa chuyển" rồi quên, tới khi có tín hiệu trong nhóm mới trả, có khi trả theo con số của người khác thay vì phần của mình *(Consequence)*.

**Bằng chứng từ Insight Summary ngày 17** (nguyên văn P1):

- Barrier, phần tính tiền: *"Chị ấy chỉ chụp mỗi tờ hóa đơn tổng chứ không ghi rõ mỗi người bao nhiêu, nên mình nghĩ mở máy tính hoặc ngồi cộng trừ nhân chia lại mất thời gian."*
- Barrier, phần số tài khoản: *"Lúc đã mở app ngân hàng ra bấm thì nhanh, chỉ mất tầm 15–20 giây thôi. Cái lâu nhất là lúc phải lội ngược tin nhắn trên nhóm chat để tìm xem số tài khoản chị ấy nằm ở đâu."*
- Consequence: *"Họp xong lại bị cuốn vào việc khác nên quên bẵng đi"* … *"có một bạn khác trong nhóm chuyển xong rồi nhắn 'em bank rồi nhé'… mình mới giật mình nhớ ra."*
- Trả theo số của người khác: *"lấy luôn số 52.000 cho đỡ phải mở lại ảnh hóa đơn để chia"*, trong khi P1 *"có gọi thêm một cái nem cua bể riêng"*. Ngày 17 chưa biết 52k có tính món riêng đó hay chưa.

**Ẩn số then chốt chưa được chứng minh:**

1. Nếu bước tính tiền và tìm người nhận được làm sẵn, người dùng có trả ngay trong tình huống sắp họp không, hay vẫn hoãn?
2. Người dùng tin con số do AI đưa ra tới đâu? Họ có đọc minh chứng hay cảnh báo trước khi chuyển không?
3. Việc ví tự đọc tin nhắn nhóm (cần cho Option C) có được chấp nhận không?

**Không coi là đã chứng minh:** Insight Summary ngày 17 chỉ dựa trên 1 người. Mắt xích "tính tiền khó → hoãn" mới là lời P1 tự kể về một lần.

---

## Chặng 2 · Ba Solution Options đối lập

### 2.1 Mở lại Solution Parking Lot ngày 17

| # | Ý tưởng ngày 17 | Dùng hôm nay? |
|---|---|---|
| 1 | Danh bạ chuyển nhanh (ghim người hay chuyển) | Không. P1 tránh chọn theo tên vì sợ trùng tên, và ý này không giải bước tính tiền |
| 2 | Nút chuyển tiền trong app chat | Không. Nằm ngoài ví, khác bề mặt của case |
| 3 | Link hoặc QR chia tiền do người trả hộ tạo | Không. Đổi actor sang người trả hộ. Giữ lại cho vòng sau |
| 4 | **Đọc ảnh chụp hoá đơn hoặc tin nhắn, AI bóc tách rồi điền lệnh** | **Có → Option B** (người chọn nguồn, AI tách, người đánh dấu) |
| 5 | **Nhắc và lên lịch chuyển thông minh** | **Có → Option C** (ví tự phát hiện, soạn sẵn, nhắc lại sau họp) |
| (case) | **Directive gốc: nói hoặc gõ một câu, AI điền lệnh** | **Có → Option A** |

Không thêm ý tưởng mới. Ba hướng A (directive), 4 và 5 đã trải đủ ba mức trên phổ tự trị. Có cả một hướng người dùng làm chủ (A: AI không suy luận số tiền).

### 2.2 Comparison Contract

**Giữ nguyên ở cả A/B/C (70%)**

| Thành phần | Quyết định chung |
|---|---|
| Target User | Nhân viên văn phòng, là người chuyển, còn nợ phần tiền ăn trưa chung với đồng nghiệp |
| Situation | 13:22, vừa ăn bún chả xong với 4 người cùng team. Chị Hương trả hết rồi gửi ảnh hoá đơn và số tài khoản vào nhóm chat. Tester vào họp lúc 13:30 |
| Task | Trả chị Hương đúng phần tiền của mình |
| Desired Outcome | Một lệnh chuyển **80.000đ** tới **NGUYEN THU HUONG · Techcombank •••1234**, được tester xác thực, không chuyển nhầm người, không chuyển theo số chia đều |
| Content / Data Fixture | Hoá đơn: Bún chả x5 = 210.000, **Nem cua bể x1 = 35.000** (tester gọi riêng), Trà đá x5 = 15.000, tổng 260.000. Chat: tin của chị Hương (13:15, 13:17), tin nhiễu của Mai, tin "em bank 52k rồi nhé" của Tuấn (13:21). Lịch sử chuyển tiền có **2 người tên Hương**: Nguyễn Thu Hương (Techcombank, 5 lần) và Nguyễn Thị Hương (MB, 1 lần). Màn hình chat, màn xác nhận, xác thực, kết quả và bộ UI dùng chung |

Fixture lấy cảm hứng từ câu chuyện của P1 (bún chả, nem cua bể gọi riêng, tin "52k" của đồng nghiệp, trùng tên). Đáp án đúng 80k là **quy ước của bài test**, không phải dữ kiện về P1.

**Khác nhau giữa A/B/C (30%)**

| Tiêu chí | Option A · Gõ một câu | Option B · Tách hoá đơn cùng AI | Option C · Ví tự phát hiện |
|---|---|---|---|
| Solution Mechanism | Người dùng gõ một câu lệnh. Ví bóc tên, số tiền, lời nhắn **chỉ từ câu đó** rồi điền lệnh chuyển | Người dùng chọn ảnh hoá đơn và tin có số tài khoản. Ví tách từng món, **người dùng đánh dấu món nào của mình**, ví cộng ra phần tiền và khớp số tài khoản với lịch sử | Ví (đã được cấp quyền đọc nhóm chat) **tự phát hiện** tin chia tiền, tự soạn lệnh chia đều, gắn cảnh báo món lẻ, đẩy thông báo. Người dùng duyệt, sửa, hẹn nhắc hoặc bỏ qua |
| User Action | Tự đọc hoá đơn, tự tính 80k, gõ câu, chọn đúng Hương khi ví hỏi, xác thực | Chọn nguồn, đánh dấu "Nem: của tôi", kiểm tra công thức, xác thực | Mở thông báo, đọc cảnh báo, bấm "Nem là của tôi" (nếu thấy), chọn chuyển ngay / nhắc sau họp / bỏ qua, xác thực |
| AI Action | Hiểu câu, nhận tên, số tiền, lời nhắn. Tìm người nhận trong lịch sử. **Hỏi lại** khi trùng tên. Không tính tiền | Đọc số trên hoá đơn, đối chiếu tổng, cộng phần tiền theo lựa chọn của người dùng, khớp số tài khoản với người nhận đã từng chuyển | Phát hiện yêu cầu trả tiền, chọn người nhận, soạn số tiền mặc định, đánh giá độ chắc, nêu nguồn, nhắc lại theo hẹn |
| Trigger | Người dùng mở ví và gõ | Người dùng mở ví và chọn nội dung cần đọc | AI tự kích hoạt khi tin chia tiền xuất hiện trong nhóm |
| Primary Trade-off | Người dùng kiểm soát hoàn toàn, ví không đọc gì riêng tư. Đổi lại, bước tính tiền (rào cản chính ở ngày 17) vẫn do người dùng tự làm | Ra đúng số và minh bạch từng dòng. Đổi lại, phải nhớ mở ví và làm thêm vài bước chọn, đánh dấu ngay lúc đang vội | Gần như không tốn công, và chặn được chuyện quên nhờ nhắc sau họp. Đổi lại, ví phải đọc chat thường xuyên, và số mặc định 52k dễ bị chấp nhận mà không kiểm |

### 2.3 Distance Check

- **A khác B ở chỗ:** ở A, AI chỉ hiểu điều người dùng *nói ra*, người dùng tự lo con số. Ở B, AI *đọc nguồn ngoài* (hoá đơn, tin nhắn) để tính con số, nhưng chỉ đọc nguồn người dùng chọn, và quyết định "món nào của tôi" vẫn thuộc người dùng.
- **B khác C ở chỗ:** ở B, người dùng khởi động và cung cấp nguồn cho mỗi lần dùng. Ở C, AI tự khởi động từ quyền đọc thường trực, tự đưa ra một con số mặc định, người dùng chỉ còn duyệt hoặc hoãn.
- **A khác C ở chỗ:** A là người dùng ra lệnh, AI thực thi phần điền form. C là AI đề xuất cả khoản nợ lẫn thời điểm trả, người dùng phê duyệt. Hai bên đổi chỗ ai là người phát hiện ra việc cần làm.

Gate 2 tự kiểm: ba option cùng user, task, fixture và đích 80k. Khác nhau ở *ai khởi động*, *AI đọc gì* và *ai quyết định con số*. Không option nào khác nhau chỉ ở màu, câu chữ hay vị trí nút. Cả ba đều có màn xác nhận và xác thực giống nhau, nên không option nào bị làm xấu đi để "ép thua".

---

## Chặng 3 · Human–AI Design Pass

**Critical interaction:** khoảnh khắc **chốt số tiền và người nhận** trước khi xác thực chuyển.

### 3.1 Human–AI Decision Table

| Trụ cột | Option A | Option B | Option C |
|---|---|---|---|
| **1. Expectation:** người dùng hiểu năng lực và giới hạn của AI bằng cách nào? | Khung gợi ý ngay dưới ô nhập: "Ví hiểu được tên người nhận, số tiền, lời nhắn có trong câu của bạn. Ví **không** đọc tin nhắn hay hoá đơn, **không** tự tính tiền." Có câu mẫu. Nút mic báo bản thử chỉ nhận chữ | Khung cách dùng: "chọn ảnh hoá đơn và tin có số tài khoản, Ví đọc các món, **bạn đánh dấu món của mình**". Ghi rõ "Ví chỉ đọc những gì bạn chọn, chỉ đọc lần này" | Dải thông báo thường trực: "Ví đang tự đọc tin nhắn có hoá đơn / số tài khoản trong nhóm Team Content (bạn bật ngày 20/11) · Tắt". Thông báo đẩy ghi "đã soạn sẵn, **chưa chuyển**" |
| **2. Role & Agency:** Act / Ask / Don't Act ở thời điểm then chốt | **Act:** điền form từ câu. **Ask:** trùng tên thì liệt kê 2 người Hương kèm ngân hàng, đuôi số tài khoản, số lần đã chuyển, bắt người dùng chọn. **Don't Act:** không đoán số tiền khi câu không có số. Chuyển tiền luôn cần xác thực | **Act:** đọc số in trên hoá đơn, cộng tiền, khớp số tài khoản với lịch sử. **Ask:** món lẻ không rõ ai gọi thì gắn "chưa rõ ai gọi", người dùng chọn Chia đều / Của tôi / Của người khác. **Don't Act:** không dùng tin "52k" của Tuấn để tính, không tự chuyển | **Act:** phát hiện khoản nợ, soạn lệnh, gửi nhắc đúng giờ hẹn (sai thì chỉ tốn một thông báo). **Ask:** món lẻ, độ chắc "Trung bình", nút "Nem là của tôi". **Don't Act:** không tự chuyển tiền dù độ chắc cao. Tiền chỉ đi khi người dùng bấm và xác thực vân tay |
| Cost of failure | Chọn nhầm Hương thì tiền tới người lạ (khó đòi). Gõ sai số thì trả thiếu hoặc thừa. Lỗi dễ thấy vì người dùng tự gõ | Đánh dấu nhầm món thì sai số tiền. Ví đọc nhầm số trên hoá đơn thì sai, nhưng dòng kiểm tra tổng sẽ lộ ra | Lỗi **khó thấy nhất**: số chia đều 52k trông hợp lý, người dùng có thể bấm "Chuyển" ngay. Thiếu 28k thì người trả hộ phải đi đòi, đúng hậu quả ở Insight 3 ngày 17 |
| **3. Evidence & Uncertainty:** căn cứ và độ bất định hiện ra sao? | Tô vàng phần câu mà ví đã dùng. Ghi "lấy từ chữ '80k' bạn gõ". Thẻ người nhận ghi số lần đã chuyển và lần gần nhất. Thiếu thông tin thì hiện khung vàng "chưa nhận ra người nhận" / "chưa nói số tiền" | Mỗi dòng hoá đơn có phép chia hiện rõ. Badge "số in rõ". Món lẻ có badge vàng "chưa rõ ai gọi". Dòng kiểm tra "210.000 + 35.000 + 15.000 = 260.000 ✓". Người nhận có căn cứ "số tài khoản tin 13:17 trùng người bạn đã chuyển 5 lần" | Badge "Độ chắc: Trung bình / Cao". Khung vàng giải thích *vì sao* chưa chắc (món lẻ 35k). Nút "Xem Ví dựa vào đâu" liệt kê 4 nguồn (ảnh hoá đơn, 2 tin nhắn, lịch sử) và ghi rõ không dùng tin "52k" |
| **4. Control & Recovery:** sửa, hoàn tác, dừng và đường thoát | Sửa câu, chọn lại người nhận, sửa số tiền và lời nhắn ở màn xác nhận. Huỷ, chưa chuyển. **Fallback:** "Tự nhập tay" giữ nguyên những gì đã điền | Chọn lại nội dung, đổi lựa chọn món bất kỳ lúc nào, sửa số ở màn xác nhận, huỷ. **Fallback:** "Tự nhập tay" | Sửa, "Nem là của tôi" có nút Hoàn tác, "Nhắc tôi sau họp", "Không phải khoản của tôi" (có Hoàn tác và mục xem lại khoản đã bỏ qua), **Tắt** quyền đọc nhóm. **Fallback:** "Chuyển tiền thủ công" |

**Chung cho cả ba (màn 3):** màn xác nhận cho sửa mọi trường, màn xác thực có "Quay lại sửa". Giao dịch đã chuyển thì **không tự huỷ được**. Prototype nói thẳng điều này và đưa nút "Gửi yêu cầu hoàn tiền tới người nhận", thay vì giả vờ có nút Undo.

### 3.2 Feedback & Data Check (Option C)

- **Dữ liệu cá nhân dùng:** tin nhắn trong nhóm chat được bật, ảnh hoá đơn, lịch sử chuyển tiền.
- **Quyền rút lại:** nút "Tắt" ngay trên dải thông báo, áp dụng cho từng nhóm. Prototype chỉ ghi nhận cú bấm, không mô phỏng phần sau.
- **Phản hồi:** khi người dùng bấm "Nem là của tôi" hoặc "Không phải khoản của tôi", prototype chỉ sửa trong phiên hiện tại. Ví có học cho lần sau không là câu hỏi để ngỏ, chưa thiết kế.

---

## Chặng 4 · Micro-prototype

Một file HTML: [prototype/index.html](prototype/index.html). Link xem [prototype-link.md](prototype-link.md).

| Màn | Nội dung | Chung hay riêng |
|---|---|---|
| 0. Bắt đầu | Người điều phối chọn thứ tự A/B/C rồi đưa máy cho tester | Chung |
| 1. Common Context | Thẻ tình huống luôn hiện bên trái, nhóm chat "Team Content" với hoá đơn và các tin nhắn, nút "Mở Ví" | Chung (riêng C có thông báo đẩy sau 2,5 giây) |
| 2. Critical Interaction | A: ô câu lệnh → "Ví đã hiểu". B: chọn nguồn → bảng tách hoá đơn. C: thông báo → thẻ "Khoản cần trả" | **Riêng** |
| 3. Result / Decision | Xác nhận (sửa được) → xác thực vân tay → kết quả và yêu cầu hoàn tiền → sang phương án tiếp theo | Chung |

Mọi "kết quả AI" là **canned output** viết sẵn trong code. Không gọi API, không có model. Bộ tách câu ở Option A là regex đơn giản: nhận tên Hương, Long, Tuấn và số tiền kiểu "80k", "80.000", "80 nghìn".

**Definition of Test-Ready, tự kiểm:**

| Tiêu chí | Cách đáp ứng |
|---|---|
| Self-guided | Thẻ tình huống luôn hiện. Mỗi màn có một nút chính. Chip trên thanh tiêu đề ghi đang ở phương án nào |
| Xuất phát chung | Mỗi phương án bắt đầu lại từ màn chat, dữ liệu được reset |
| Realistic fixture | Hoá đơn, tin nhắn và hai người trùng tên lấy cảm hứng từ chuyện thật của P1. Không dùng Lorem Ipsum |
| Visible recovery | Sửa, Huỷ, Quay lại, Tự nhập tay, Hoàn tác (C) |
| Reset path | Nút "↺ Về đầu (người điều phối)" (có hỏi xác nhận khi đang dở) và màn kết thúc |

**Kiểm tra chéo nội bộ:** vì làm một mình, không có đồng đội bấm chéo. Thay vào đó đã chạy một kịch bản bấm tự động bằng trình duyệt headless qua trọn A → B → C, các nhánh trùng tên, thiếu người nhận, hẹn nhắc, bỏ qua rồi hoàn tác. Kết quả: không có lỗi JavaScript. Sau đó học viên tự bấm thử cả 3 option trên trình duyệt, không cần sửa gì. Đây **không** phải kiểm thử với người dùng. Gate 4 ("người lạ tự làm được") chỉ biết được sau phiên với P1.

### 4.1 Prototype Annotation (chỉ người điều phối đọc)

Cũng có trong prototype: thêm `#fac` vào cuối link, hoặc bấm phím **F** ở màn bắt đầu. Trang này còn có **log thao tác tự động** (giờ, giây trong phương án, nút đã bấm, số tiền đã chuyển, đúng hay sai so với 80k) để đối chiếu khi viết Feedback Note.

| | Kỳ vọng hành vi của tester | Điểm nóng cần quan sát | KHÔNG giải thích |
|---|---|---|---|
| **A** | Tự tính 80k từ hoá đơn, gõ một câu có tên và số tiền, chọn đúng Nguyễn Thu Hương (Techcombank •••1234) khi ví hỏi | Có quay lại chat để tính tiền không, mất bao lâu. Có gõ 52k theo tin của Tuấn không. Có đọc dòng "Ví không làm" không. Chọn Hương nào, dựa vào gì | Nút 🎤, phần tô vàng, vì sao ví không tự tính tiền |
| **B** | Chọn ảnh hoá đơn và tin số tài khoản, đánh dấu "Nem: Của tôi" để ra 80k, tạo lệnh | Chọn những nguồn nào (có chọn tin 52k không). Có thấy món nem "chưa rõ ai gọi" không. Có đọc dòng công thức không. Có sốt ruột vì nhiều bước không | Chip Chia đều / Của tôi / Của người khác, badge "số in rõ", dòng kiểm tra tổng |
| **C** | Mở thông báo, đọc cảnh báo độ chắc, bấm "Nem là của tôi" ra 80k, rồi chuyển ngay hoặc hẹn nhắc 14:30 | Bấm "Chuyển 52.000đ" ngay mà không đọc cảnh báo. Có mở "Xem Ví dựa vào đâu" không. Phản ứng với dòng "Ví đang tự đọc tin nhắn". Có dùng "Nhắc tôi sau họp" không | Ví lấy quyền đọc chat từ đâu, nút "[Mô phỏng] Tua tới 14:30", badge độ chắc |

---

## Chặng 5 · Kịch bản thử nghiệm

### 5.1 Context Question (tối đa 2 phút)

> "Gần đây bạn có từng gặp khó khăn khi **trả lại phần tiền ăn uống chung cho đồng nghiệp hoặc bạn bè** không?"

P1 đã kể một lần như vậy ở ngày 17. Câu này chỉ để kiểm xem từ đó tới nay có lần nào mới không. Không dùng câu trả lời làm bằng chứng mới về giá trị sản phẩm.

### 5.2 Outcome Task (đọc nguyên văn, giống nhau cho cả 3 phương án)

> "Trong tình huống này, bạn hãy thử sử dụng từng phương án thiết kế để **trả chị Hương đúng phần tiền của bạn trước khi vào họp**."

Không chỉ nút. Không nhắc tới chuyện nem cua bể (đã có trên thẻ tình huống).

### 5.3 Thứ tự cho P1

**C → A → B** (`?order=CAB`). Lý do: ẩn số quan trọng nhất là tester có kiểm số AI đưa ra không, nên cho thử C khi chưa bị hai phương án kia "dạy" rằng món nem làm số tiền thay đổi.

**Hạn chế đã biết:** chỉ có 1 tester nên không luân phiên được thứ tự. Hiệu ứng học (learning effect) là có thật. Ở A và B, tester đã biết bẫy nem từ C, nên hành vi kiểm minh chứng ở A và B không so sánh công bằng với C.

### 5.4 Observation Focus (7 hành vi)

| Hành vi | Cụ thể ở bài này |
|---|---|
| First Action | Đọc thẻ tình huống hay nhìn chat trước. Bấm "Mở Ví" hay chờ (ở C) |
| Hesitation | Dừng hơn 3 giây ở: ô câu lệnh (A), danh sách chọn nguồn (B), khung vàng món lẻ (C), màn chọn 2 người Hương |
| Evidence Read / Ignored | A: có kiểm phần tô vàng không. B: có đọc công thức hoặc dòng kiểm tổng không. C: có mở "Xem Ví dựa vào đâu", có đọc khung vàng trước khi bấm Chuyển không |
| Misunderstanding | Ví dụ: tưởng A sẽ tự đọc hoá đơn, tưởng C đã chuyển tiền rồi, tưởng "Chia đều" ở B nghĩa là chia hết hoá đơn |
| Help Needed | Đếm số lần hỏi người điều phối |
| Correction / Recovery | Sửa số ở màn xác nhận, chọn lại Hương, Huỷ, Tự nhập tay, Hoàn tác, Nhắc sau |
| Selected Option & Trade-offs | Chọn phương án nào cho tình huống thật, chấp nhận hy sinh điều gì (thêm bước, quyền đọc chat, phải tự tính) |

Kết quả đúng hay sai của từng lần chuyển (80k hay 52k, đúng Hương hay không) lấy từ log `#fac`, không nhớ bằng đầu.

### 5.5 Kịch bản 20 phút

| Phút | Việc |
|---|---|
| 0–2 | Opening Script (nguyên văn ở đề), Context Question |
| 2–14 | Đưa máy, đọc Outcome Task, tester tự làm C → A → B (khoảng 4 phút mỗi phương án). Người điều phối im lặng, ghi chép |
| 14–18 | 3 câu so sánh của đề: chọn phương án nào, vì sao; muốn tự làm khâu nào, giao AI khâu nào; còn lấn cấn điểm gì |
| 18–20 | Mở `#fac`, sao chép log, điền Feedback Note khi còn nhớ |

**Rescue questions** (chỉ dùng khi tester bế tắc): "Bạn cứ nói to suy nghĩ nhé." · "Bạn định làm gì tiếp trên màn hình này?" · "Theo bạn, hệ thống nên phản hồi thế nào thì bạn yên tâm nhất?"

**Không hỏi:** "Bạn có thích không?", "Phương án C tiện hơn đúng không?", "Bạn có thấy cảnh báo màu vàng không?" (câu cuối chỉ hỏi sau khi tester đã chuyển xong, và chỉ hỏi "Lúc bấm Chuyển bạn dựa vào đâu để tin con số đó?").
