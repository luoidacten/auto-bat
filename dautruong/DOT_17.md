# ĐỢT 17 — Lazarus, Arthur, Belphegor

> Tài liệu ý tưởng, **không có code**. File này có đủ: chỉ số, chiêu, luật chạy, nhánh, hoạt ảnh, ngoại hình, cách AI chơi, bài thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `200/300/400` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. "7→5s · 40" là hồi chiêu và mana. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng.
> Quãng đẩy, hút cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Rớt vực là chết ngay, không gì cứu được.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Lazarus** | Pháp Sư Cấu Rỉa | 1400 +162 | 52 +2.8 | 24 +3.7 | 30 +1.5 | 0.64 +1.7% | 3.35 | 5.2 | Mana 420 +48 | `#5fd08a` |
| **Arthur** | Đấu Sĩ VL | 1620 +178 | 62 +3.5 | 33 +3.9 | 32 +1.8 | 0.65 +2.5% | 3.4 | 2.0 *(Excalibur 2.5)* | Vương Nộ 100 | `#2f5fc4` |
| **Belphegor** | Pháp Sư Dồn Dame | 1450 +160 | 52 +2.8 | 27 +3.6 | 31 +1.5 | 0.62 +1.8% | **2.9** *(thấp nhất game, có chủ ý)* | 5.5 | Mana 440 +50 | `#8a7fb0` |

---

## 1. LAZARUS — Trỗi Dậy
*Cái chết không phải là hết. Nó chỉ là lúc ngươi đổi chủ.*

> **Cách chơi trong ba câu:** chiêu trúng tướng thì thu được **Vong Linh**, tích suốt trận. Đủ mốc thì chiêu biến thành dạng mới và đàn linh mạnh lên hẳn. Ai ngã xuống cũng thuộc về Lazarus: địch thành đồng minh, đồng đội thành tàn hồn chiến đấu tiếp.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Vong Linh** *(tích cả trận)* | Mỗi lần dùng chiêu trúng tướng: **+1**. Hạ gục hoặc hỗ trợ: **+5**. **Không có trần, chết không mất.** Mỗi Vong Linh: **+0.8 SMPT**, và linh của Lazarus **+0.6% máu, +0.6% sát thương** |
| **Hóa Dạng** | Đủ **10 / 25 / 45** Vong Linh thì lần lượt **S1 / S2 / S3** đổi sang dạng Vong *(cột bên phải bảng chiêu)*, giữ tới hết trận |
| **Linh Xương** | Lính triệu hồi, tối đa **4 con** cùng lúc, sống 10s. Mỗi con: 160 +22/cấp máu, đánh gần 1 lần/giây, mỗi đòn 8 +1.5/cấp +8% SMPT sát thương phép |
| **Chưa Tới Lượt Ta** | Một lần mỗi hiệp: chết khi còn ít nhất 1 linh trong 8 đv thì **hiến hết linh**, sống lại sau 1.2s với **7% máu tối đa mỗi con** *(tối đa 28%)*. Rớt vực thì không |
| **Đòn Phép** | Mỗi đòn thường thêm 5 +1/cấp +10% SMPT. Địch đang bị linh đánh: ×1.5 |

### Ba chiêu và chiêu cuối
| Ô | Dạng thường | Dạng Vong |
|---|---|---|
| **S1** · 7→5s · 40 | **Tay Mộ:** báo 0.35s, tay xương trồi dọc đường 7 đv rộng 1 đv: 60→180 +60% SMPT, chậm 25% 1s. Trúng tướng thì **một Linh Xương chui lên** cạnh nó | *(10 Vong Linh)* **Nghĩa Địa:** đường dài 8 đv, cuối đường tay xương **bóp lại** trong 1.5 đv: thêm 40% sát thương, **trói 0.7s**. Trúng tướng cho **2 linh** |
| **S2** · 13→9s · 55 | **Gọi Đàn:** gọi 2 Linh Xương trong 5 đv. **Bấm lại** trong 8s: mọi linh lao vào một điểm rồi nổ 1.2 đv, mỗi con 45→115 +28% SMPT, một người chịu tối đa 3 con | *(25)* **Quân Đoàn:** linh thành **Kỵ Sĩ Xương**: máu +40%, lao tới 3 đv khi vào trận, đòn đánh giảm 4% kháng phép *(tối đa 5 lần, 4s)*. Nổ xong **còn lại 1 con** |
| **S3** · 16→12s · 45 | **Đổi Xác:** đổi chỗ với một linh trong 7 đv. Chỗ cũ, con linh nổ sau 0.5s: 50→150 +40% SMPT trong 1.5 đv. Không có linh thì trôi 3 đv | *(45)* **Vô Hình Vô Xác:** thêm giáp ảo 60→160 +35% SMPT 3s, và con linh ở chỗ cũ nổ xong **không chết** |

**S4 — Trỗi Dậy** *(110/95/80s · 100 mana)*. Chọn một xác hoặc một tướng địch trong 8 đv, niệm 0.6s.
| Dùng lên | Kết quả |
|---|---|
| **Xác tướng địch** *(chết trong 8s qua)* | Đứng dậy thành **Nô Lệ**, phe Lazarus, **12s**: 60/75/90% máu, sát thương của nó, dùng được S1, S2, S3 *(không S4)* |
| **Xác đồng đội** *(chết trong 8s qua)* | Thành **Tàn Hồn** 10s: đủ bộ chiêu, chủ tự điều khiển, 50/60/70% máu tối đa, **không hồi máu được**, máu tự cháy hết trong 10s. Hạ gục hoặc hỗ trợ hạ gục trong lúc đó thì **sống lại thật** với 25% máu |
| **Tướng địch đang sống** *(bản dùng ở Solo)* | Gọi **Tử Ảnh** của nó: "cái chết tương lai" đứng dậy từ mộ ngay sau lưng. Mồ mở ra gây 250/375/500 +80% SMPT trong 2 đv, sợ 0.8s. Tử Ảnh sống 10s, 40/50/60% máu và sát thương của địch, dùng được **S1 của nó** |

Mọi linh đang có **hồi đầy máu và kéo dài thêm 6s** mỗi khi S4 thành công.

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Gom Vong Linh** | S1 trúng → linh mọc lên → đánh thường *(×1.5)* → lùi, chờ S1 |
| **Đàn nổ** | S2 → S1 trói → bấm lại S2, ba con nổ cùng chỗ |
| **Thoát** | Để một linh ở xa → S3 đổi chỗ → chỗ cũ nổ vào kẻ đuổi |
| **Đại chiến Solo** | S4 lên địch → nó bị kẹp giữa Tử Ảnh và đàn linh → S1 → S2 nổ |
| **Đại chiến Võ Đài** | Hạ một địch → S4 lấy xác nó → 3 đánh 1 |

### Luật chạy
1. **Vong Linh:** mỗi lần bấm chiêu tối đa +1, dù trúng mấy người. S2 tính ở lúc nổ, S3 tính ở lúc nổ, S4 không cho. Trúng ảo ảnh, vật triệu hồi: không có. Đổi dạng chiêu ngay khi đủ mốc, kể cả giữa hiệp.
2. **Linh** tự đánh địch gần Lazarus nhất, ưu tiên tướng vừa bị S1 trúng. Quá 4 con: con cũ nhất tan. Chiêu vùng của địch trúng linh như thường. Linh không chắn đường đi, có chắn đạn thường. Linh rớt vực thì mất.
3. **Chưa Tới Lượt Ta:** trong 1.2s là một đống tro, không bị nhắm, không di chuyển, không tính là thua hiệp. Kết liễu vẫn bị tính là chết và vẫn kích được phần này. Có thêm món hồi sinh: phần này dùng trước.
4. **Xác** nằm lại 8s, có cột khói xanh, cả hai phe thấy. Chết do rớt vực, do bị nuốt không có xác. Địch không phá xác được. Một xác chỉ gọi dậy một lần.
5. **Nô Lệ** do AI điều khiển, mang chỉ số lúc chết. Không cướp người thật: đội kia vẫn tính là đã mất tướng đó. Nô Lệ chết không cho ai thưởng.
6. **Tàn Hồn:** đội **chưa tính là thua** khi còn Tàn Hồn trên sân. Sống lại thật thì đứng yên 0.5s, hết hiệu ứng cháy máu. Lazarus chết thì Tàn Hồn cháy nhanh gấp đôi.
7. **Tử Ảnh** không có nội tại, không có trang bị kích hoạt, đi 90% tốc chạy. Giết được nó thì Lazarus mất 5% máu tối đa. Trần 65% máu tối đa của S4 tính **sát thương mở mồ**, không tính đòn đánh của Tử Ảnh.
8. **Đổi Xác** không dùng được với linh đang đứng chỗ không có sàn. Choáng thì không dùng được.
9. **Niệm S4** bị choáng thì hủy, hoàn nửa hồi. Sợ: địch chạy ngược hướng Tử Ảnh, tính vào trần khống chế 2.5s trong 6s.

| Cấp | Nhánh 1 *(Chủ Mộ: chiêu của mình)* | Nhánh 2 *(Tướng Quân Xương: đàn linh)* | Nhánh 3 *(Kẻ Gọi Hồn: hồi sinh)* |
|---|---|---|---|
| **3** | **Tay Dài:** S1 dài thêm 1 đv | **Xương Cứng:** linh +25% máu | **Mộ Chưa Lạnh:** xác nằm lại 8→12s. Solo: linh sống thêm 2s |
| **6** | **Khế Ước Máu:** S1 trúng tướng hồi 4% máu đã mất | **Đông Đúc:** tối đa 5 linh | **Lễ Vật:** linh chết trong 6 đv: hồi 1.5% máu tối đa |
| **9** | **Thu Hoạch:** địch dưới 35% máu: S1 trúng cho 2 Vong Linh | **Mệnh Lệnh:** lúc lao vào nổ, linh nhanh gấp đôi và chậm địch 30% | **Hai Lần Chôn:** hiến linh hồi 7→10% máu mỗi con *(tối đa 40%)* |
| **12** | **Biển Tay:** S1 trồi **ba đường** hình quạt, đường thứ hai lên cùng một người chỉ 40% | **Tướng Xương:** 4 linh cùng tồn tại đủ 3s thì **nhập thành một** Tướng Xương: máu và sát thương bằng 5 con, đòn quét 2 đv | **Đội Quân Của Kẻ Chết:** S4 thành công thì giảm 40% hồi S4; Nô Lệ và Tử Ảnh kéo dài +4s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Lắc chuông tang | Đốm hồn xanh bay lượn | Mặt người thoáng hiện rồi tan |
| S1 | Gõ gậy xuống đất | Tay xương mọc nối nhau như sóng | Dạng Vong: bàn tay khổng lồ nắm lại, khựng vừa |
| S2 | Hai tay nâng lên từ từ | Nắp mộ bật, linh bò lên | Nổ: xương văng, hồn bay về áo |
| S3 | Người sụp thành đống xương | Con linh đằng xa mọc da thịt thành Lazarus | Đống xương cũ nổ xanh |
| S4 | Rung chuông ba tiếng, sân tối, sương dâng | "Trỗi dậy." Xác bị sợi hồn kéo đứng lên như con rối | Mắt xác sáng xanh, khựng mạnh |
| Sống lại | — | Linh tan thành tro, chảy vào đống xương | Bàn tay thò lên trước, rồi cả người |

### Ngoại hình
**Ba điểm 🔑:** **quan tài hẹp đeo sau lưng**, nắp hé, có ánh xanh · **chuông tang treo đầu gậy xương** · **khăn liệm quấn nửa mặt**, một mắt sáng xanh.

| | |
|---|---|
| Khung | Cao gầy, 1,88 đv, vai 0,6, hơi khom vì quan tài |
| Màu | Chủ lục ma `#5fd08a` · phụ tím than `#26222f` · nhấn trắng xương `#ddd6c4` · da xám `#9aa39b` |
| Vong Linh | Hồn nhỏ bay quanh: 10: ba đốm. 25: nắp quan tài mở nửa. 45: quan tài mở toang, có bàn tay bám ra ngoài |
| Linh | Bộ xương thấp 0,9 đv, mắt xanh, vải liệm rách. Kỵ Sĩ: có mũ và giáo gãy |
| Thấp máu | Khăn liệm bung, lộ nửa mặt là sọ |

**Khác với các tướng gần giống:** Death cầm lưỡi hái, đánh gần; Victoria chỉ huy lính sống; Regina hồi sinh bạn bằng ánh sáng. Lazarus **đeo quan tài, xanh lục, dùng cả xác địch**.
**Lai lịch gợi ý:** Deadzone, Làng Bị Nguyền *(chưa chốt)*. Người đầu tiên chết trong làng, cũng là người đầu tiên đứng dậy.
**Thoại:** "Đứng dậy. Ta chưa cho ngươi nghỉ." · S4 lên địch sống: "Ta cho ngươi xem trước nhé." · S4 lên bạn: "Mượn ngươi thêm mười giây." · Gặp Death: "Đừng vội gặt. Ta còn dùng."

**🤖 Tự chơi**
- Cự ly **5–6 đv**, luôn để đàn linh ở giữa mình và địch. S1 bất cứ khi nào có đường trúng tướng.
- **S2 bấm lại** khi có từ 2 linh trong 2 đv quanh địch, hoặc linh sắp hết giờ. **Giữ lại 1 linh** nếu chưa dùng mạng hiến linh.
- **S3** khi bị áp sát trong 2.5 đv, chọn linh xa địch nhất.
- **S4 Solo:** khi địch vừa dùng lướt và đang dưới 70% máu. **Võ Đài:** ưu tiên xác địch mạnh nhất; xác đồng đội chỉ khi mình trên 40% máu và còn địch dưới 50% máu để bạn có cơ hội sống lại.
- **Mua đồ:** giày Tĩnh Tâm → Cờ Lệnh → Sách Vạn Trang → Mặt Nạ Tro Tàn → Quyền Trượng Hư Không; kích hoạt Đồng Hồ Cát.
- **Cấm:** cho nổ hết linh khi máu dưới 25% và chưa dùng mạng hiến linh; đứng sát mép vực, vì rớt vực thì không sống lại.

**🤝 Võ Đài** — Vai Sát thương, càng về cuối càng nguy hiểm. Đồng đội đấu sĩ hợp nhất, vì Tàn Hồn của đấu sĩ dễ kiếm mạng để sống lại.
**👁 Gặp Lazarus** — Dọn linh trước khi kết liễu, hoặc đẩy xuống vực. Né S1 thì không có Vong Linh. Chết gần Lazarus là cho hắn thêm quân: sắp chết thì chạy xa quá 8 đv. Đánh sớm, trước mốc 25.

---

## 2. ARTHUR — Vị Vua Được Chọn
*Đế Quốc có thể sụp đổ. Nhà vua thì không được phép ngã.*

> **Cách chơi trong ba câu:** Arthur là đấu sĩ cận chiến rất khó hạ: tự hồi máu, có giáp ảo, càng thấp máu càng lì. Càng đánh, càng chịu đòn thì **Vương Nộ** càng đầy. Đầy thanh là **rút Excalibur**: 8 giây mọi chiêu đều lên bậc.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Vương Nộ** | Thay cho mana, 0–100, đầu hiệp 0. Chiêu **không tốn gì**. Đánh thường trúng tướng +6 · chiêu trúng tướng +12 · bị tướng đánh +3 *(tối đa +9 mỗi giây)*. Đầy 100: **tự rút Excalibur trong 8s**, hết giờ thì tra kiếm, thanh về 0 |
| **Cầm Excalibur** | Tầm đánh +0.5 đv, đòn thường thêm 10 +2/cấp +15% SMVL, **hút máu 12%** từ đánh thường và chiêu, S1, S2, S3 đổi sang bản Excalibur |
| **Thân Thể Đế Vương** *(trụ)* | Luôn hồi **0.6% máu tối đa mỗi giây**. Dưới 40% máu: hồi **gấp đôi** và nhận ít hơn 10% sát thương. 4s không bị tướng đánh: hồi **gấp ba** |

### Ba chiêu và chiêu cuối
| Ô | ⚔ Kiếm Vua | ✨ Excalibur |
|---|---|---|
| **S1** · 7→5s | **Vương Kiếm:** chém nửa vòng trước mặt 2.6 đv: 55→150 +60% SMVL, hồi 3% máu đã mất nếu trúng tướng | Thêm **sóng kiếm** bay tiếp 6 đv, rộng 1.6 đv: 60% sát thương |
| **S2** · 13→9s | **Bất Khuất:** giáp ảo 60→180 +6% máu tối đa trong 3s, giảm 30% thời gian bị khống chế | Thêm: lúc bật, hào quang nổ quanh người 3 đv: 60→160 +45% SMVL, chậm 35% 1.5s |
| **S3** · 14→10s | **Ngự Giá:** lao 4 đv, dừng ở tướng đầu tiên: 50→140 +45% SMVL, choáng 0.5s | Lao **xuyên** mọi người 5 đv, choáng **0.7s** từng người |
| **S4** · 110/95/80s | **Phán Quyết Của Đế Vương:** giơ kiếm, báo **0.8s**, chém xuống đường sáng dài 8 đv rộng 2.4 đv: 450/675/900 +150% SMVL. **Excalibur được rút ngay**, đủ 8s, dù trúng hay hụt và dù thanh đang trống | Như bên trái, và thời gian Excalibur **đếm lại đủ 8s** |

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Vào trận** | S3 choáng → S1 → đánh thường, dồn Vương Nộ |
| **Rút kiếm** | Thanh khoảng 80 → S3 → S1 thì đầy, rút Excalibur → S2 nổ → đánh thường |
| **Trụ** | S2 đón chiêu lớn của địch → S1 hồi máu → lùi 4s để hồi gấp ba → vào lại |
| **Lật kèo** | Máu thấp, thanh trống → S4 → có Excalibur → S1, đánh thường hút máu |

### Luật chạy
1. **Vương Nộ** không tụt theo thời gian trong hiệp. Mỗi lần dùng chiêu chỉ +12 dù trúng mấy người. Trúng ảo ảnh, vật triệu hồi không được gì. Đang cầm Excalibur thì không tích.
2. **Rút kiếm** xảy ra ngay, không khựng, không ngắt chiêu đang ra. Chiêu bấm trước khi rút vẫn ra bản Kiếm Vua. Bị choáng vẫn rút được.
3. **Đổi kiếm không làm hồi lại chiêu.** Hồi chiêu dùng chung cho hai bản.
4. **S1 Excalibur:** người trúng cả nhát chém lẫn sóng chỉ chịu nửa sóng. Sóng bị tường và cột chặn.
5. **S3** dừng ở tường, cột và mép vực, cả hai bản.
6. **S4:** hướng khóa ở 0.3s cuối. Bị choáng, hất, đẩy trong lúc báo thì hủy, hoàn nửa hồi, chưa rút kiếm. Không quá 65% máu tối đa mỗi người.
7. **Thân Thể Đế Vương:** hồi gấp đôi và gấp ba không nhân với nhau, lấy mức cao hơn. Giảm hồi máu có tác dụng đầy đủ. Chiêu bị giáp ảo chặn hết vẫn tính là bị đánh.

| Cấp | Nhánh 1 *(Excalibur: sát thương)* | Nhánh 2 *(Đế Vương: trụ)* | Nhánh 3 *(Vương Nộ: rút kiếm nhiều hơn)* |
|---|---|---|---|
| **3** | **Kiếm Dài:** S1 rộng thêm 0.4 đv | **Long Thể:** Thân Thể Đế Vương 0.6→0.8% mỗi giây | **Dòng Máu Vua:** đầu hiệp có 25 Vương Nộ |
| **6** | **Chém Giáp:** S1 giảm 15% giáp trong 3s | **Áo Choàng Sắt:** S2 còn giáp ảo thì +20 giáp và kháng phép | **Uy Nghi:** cầm Excalibur 8→10s |
| **9** | **Vương Pháp:** địch dưới 40% máu chịu thêm 12% sát thương khi Arthur cầm Excalibur | **Không Quỳ:** S2 xóa khống chế đang chịu | **Kiếm Chưa Nguội:** tra kiếm xong giữ lại 30 Vương Nộ |
| **12** | **Phán Quyết Kép:** S4 để lại vệt sáng, 1s sau nổ thêm 40% sát thương | **Nhà Vua Không Ngã:** một lần mỗi hiệp, đòn chí tử thì còn 1 máu, miễn sát thương 1s và **đầy Vương Nộ**. Không cứu được rớt vực | **Vua Thật Sự:** đã rút kiếm **3 lần** trong hiệp thì cầm Excalibur tới hết hiệp |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Kiếm hai tay kéo ngang hông | Chém rộng, chậm rãi, dứt khoát | Kiếm Vua: tia lửa thép. Excalibur: vệt vàng trắng |
| Rút Excalibur | Tra kiếm cũ, tay đưa sang bên | Ánh sáng tụ thành Excalibur trong tay, áo choàng tung | Vòng sáng lan ra sàn, bóng ngai vàng hiện sau lưng 0.3s |
| S1 | Xoay hông | Nửa vòng, sóng sáng tách khỏi lưỡi | Mảnh sáng văng, khựng vừa |
| S2 | Đứng thẳng, cắm mũi kiếm xuống sàn | Vỏ sáng hình huy hiệu sư tử | Excalibur: hào quang nổ tròn |
| S3 | Hạ vai | Lao thẳng, áo choàng thành vệt lam | Húc vai, địch bị ép khuỵu gối |
| S4 | Giơ kiếm bằng hai tay, hạt sáng bay lên từ khắp sân | Cột sáng nối trời, bổ xuống | Sàn rạch một đường sáng, khựng rất mạnh |

### Ngoại hình
**Ba điểm 🔑:** **vương miện vàng** · **áo choàng lam dài chấm đất, cổ lông trắng, thêu sư tử vàng** · **Excalibur**, chỉ hiện ra khi đầy Vương Nộ.

| | |
|---|---|
| Khung | Trung niên, cao lớn, 1,92 đv, vai 0,84, lưng luôn thẳng |
| Màu | Chủ lam vương giả `#2f5fc4` · phụ giáp trắng bạc `#e8ebf2` · nhấn vàng `#e3b23c` · tóc và râu vàng sẫm `#b98a3e` |
| Trang phục | Giáp tấm trắng bạc viền vàng, giáp vai hình đầu sư tử, đai lưng có ấn Đế Quốc. Lớp lót vải lanh và khăn cổ mỏng gợi gốc Lorrane |
| Kiếm Vua | Kiếm thép dài 1,25 đv, chuôi vàng, đơn giản |
| Excalibur | Dài 1,45 đv, lưỡi trắng phát sáng, chuôi sư tử vàng ôm viên ngọc lam |
| Vương Nộ | Đường viền vàng trên giáp sáng dần từ găng tay lên vai. Đầy: vương miện phát sáng |
| Thấp máu | Áo choàng rách, giáp nứt, đứng càng thẳng hơn |

**Khác với các tướng gần giống:** Valerius khiên to; Augustus trắng và xanh ngọc, chùy xích; Aurelion sáu vũ khí, kiêu ngạo. Arthur **không khiên, một thanh kiếm, áo choàng lam cổ lông và vương miện**.
**Lai lịch:** hoàng đế của **Đế Quốc Lorrane**, ngự ở Đế Đô giữa Hoang Mạc Lorrane. Được Excalibur chọn từ lúc còn trẻ, giữ ngai suốt bao năm chiến tranh và cát lấn.
**Điệu bộ:** đi chậm, không bao giờ vội, không cúi đầu. Thắng thì tra kiếm, phất áo choàng quay đi.
**Thoại:** "Ngươi đang đứng trên đất của ta." · rút kiếm: "Excalibur." · S2: "Trẫm không lùi." · S4: "Đây là phán quyết." · Gặp Aurelion: "Ngai vàng không chứa nổi kẻ chỉ biết có mình." · Gặp Cresia: "Vũ công của Đế Đô. Hôm nay nàng múa cho ai?" · Gặp Zafir: "Kẻ săn trộm trên đất của ta."

**🤖 Tự chơi**
- **Đánh dài hơi là lợi thế.** Trao đổi đòn liên tục ở cự ly gần, không cần kết thúc nhanh.
- **Thanh từ 80:** vào bằng S3 rồi S1 để rút kiếm ngay giữa giao tranh. Đừng để đầy lúc địch ở xa.
- **Có Excalibur:** dùng hết chiêu trong 8s, bám sát để hút máu.
- **S2** ngay trước khi chịu chiêu lớn hoặc khống chế; có Excalibur thì dùng khi địch trong 3 đv.
- **Máu dưới 40%, không có Excalibur, thanh dưới 60:** lùi 4s để hồi gấp ba rồi vào lại.
- **S4** khi địch đang choáng, chậm; hoặc khi máu dưới 50% và cần Excalibur gấp. Không dùng khi vừa rút kiếm, trừ lúc đủ giết.
- **Mua đồ:** giày Thép hoặc Thủy Ngân → Rìu Đồ Tể → Giáp Cuồng Chiến → Huyết Kiếm → Áo Choàng Tinh Linh; kích hoạt Rìu Lốc.
- **Cấm:** S3 về phía mép vực khi địch còn chiêu đẩy; đuổi theo địch tầm xa khi S3 đang hồi.

**🤝 Võ Đài** — Vai Mở, đứng hàng trước. Trụ được lâu nên kéo cả hai địch về phía mình cho đồng đội đánh.
**👁 Gặp Arthur** — **Đừng đánh lắt nhắt**, vừa bị hồi lại vừa nuôi thanh. Mua giảm hồi máu, dồn sát thương trong một lượt khi hắn vừa tra kiếm. Viền giáp sáng tới vai là sắp rút kiếm: lùi ra và thả diều 8s. Sàn vực thì đẩy xuống.

---

## 3. BELPHEGOR — Đại Tội Lười Biếng
*"Đi bộ á? ...Để thế giới tự lại gần ta đi."*

> **Cách chơi trong ba câu:** Belphegor gần như không đi, nằm trên ghế và bắt **trọng lực** làm hết mọi việc. **Đen** thì hút, ép, giữ lại; **Trắng** thì hất, đẩy, đuổi ra. Đảo qua lại đúng lúc để kéo địch vào chỗ chết rồi đẩy nó đi luôn.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Đại Tội: Lười Biếng** | Không **tự đi** thì mỗi giây được 1 tầng **Ì**, tối đa 5. Mỗi tầng: **+3% sát thương, −2% sát thương nhận**, chiêu hồi nhanh hơn 3%. Tự đi: mất 1 tầng mỗi 0.5s. **Dịch chuyển, bị đẩy, bị kéo không làm mất tầng** |
| **Lây Lười** | Địch ở trong 5 đv quá **2.5s** liên tục thì **Uể Oải**: −15% tốc đánh, −10% tốc chạy tới khi ra ngoài. Địch vừa bị Belphegor hút, đẩy, hất, ép thì dính ngay 2s |
| **Lơ Lửng** | Ghế bay cách mặt đất: không bị vùng nằm trên sàn *(acid, băng, dầu, lửa)* **làm chậm**, vẫn chịu sát thương. Vẫn bị đẩy và **vẫn rớt vực**, vì ghế chỉ bay được khi dưới có sàn |
| **Búng Tay** *(Đòn Phép)* | Đòn thường kế sau khi dùng chiêu *(mỗi 2s)*: thêm 25 +5/cấp +40% SMPT |

### Chiêu phụ — P: Trọng Lực Đảo *(hồi 2.5s · 0 mana)*
Đảo giữa **⚫ Đen** và **⚪ Trắng**. Đầu hiệp là Đen. **Chiêu đầu tiên sau khi đảo gây thêm 15% sát thương.** Hai mặt của mỗi chiêu dùng chung hồi.

### Ba chiêu và chiêu cuối
| Ô | ⚫ Đen | ⚪ Trắng |
|---|---|---|
| **S1** · 9→6.5s · 45 | **Ép:** chọn vùng bán kính 2.2 đv trong 8 đv. Mặt đất rung **0.5s**, rồi áp lực đè xuống: 60→170 +55% SMPT, **choáng 0.6→0.9s** mọi địch trong vùng | **Hất:** báo **0.25s**, **3 mảng đất** ở chỗ ngẫu nhiên trong 4 đv quanh mình bật lên: kẻ đứng trên bị **hất tung 0.6s** và chịu 25→65 +15% SMPT. Ba tảng bay trên đầu Belphegor 6s. **Bấm lại:** chọn vùng bán kính 1.6 đv trong 9 đv, ném **lần lượt 3 tảng**, mỗi tảng bay chậm 0.8s: **50→120 +35% SMPT mỗi tảng** |
| **S2** · 1 lượt mỗi 9→6s · 35 *(tích **2→4** lượt)* | **Hút:** chọn hướng, báo **0.5s**, hút mọi địch trên đường 8 đv rộng 1.6 đv **về ngay trước mặt mình**: 60→170 +45% SMPT, **choáng 0.5s**. Lực hút xuyên tường và cột, nhưng **người bị hút thì không**: đụng tường là dừng, tính là đập tường | **Đẩy:** báo **0.25s**, sóng đẩy theo đường 6 đv rộng 1.6 đv: 40→110 +35% SMPT, **đẩy 2.5 đv** theo hướng đó |
| **S3** · 1 lượt mỗi 15→11s · 40 *(tích 2 lượt)* | **Đổi Chỗ Nằm:** cả ghế lẫn người **dịch chuyển** 4.5 đv, xuyên tường và cột, không mất tầng Ì | *(như bên Đen)* |
| **S4** · 115/100/85s · 100 | **Hố Đen: Giấc Ngủ Không Đáy** — vùng bán kính 3.5 đv trong 8 đv, báo **1s**. Trong **3s** hút liên tục vào tâm **rất mạnh**, mỗi 0.5s 20/30/40 +7% SMPT. Hết 3s **phát nổ**: 330/500/670 +105% SMPT, choáng 0.7s | **Hố Trắng: Đừng Lại Gần Ta** — vùng bán kính 3.5 đv trong 8 đv, báo **0.5s**. Trong **3s** phát sóng mỗi 0.5s đẩy lùi kẻ tới gần: 20/30/40 +7% SMPT, **mạnh ở giây đầu rồi yếu dần**. Hết 3s **nổ sóng lớn** bán kính 4.5 đv: 250/375/500 +85% SMPT, **đẩy 3 đv** |

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Kéo rồi ép** | ⚫ S2 hút về, choáng → S1 ép ngay trước mặt → Búng Tay |
| **Kéo rồi tống** | ⚫ S2 hút về → P → ⚪ S2 đẩy ra phía vực hoặc tường |
| **Mưa đá** | ⚪ S1 hất → P → ⚫ S2 hút, choáng → bấm lại S1, ném 3 tảng xuống đúng chỗ nó nằm |
| **Không đáy** | ⚫ S4 → S1 ép vào tâm → P → ⚪ S1 ném đá vào hố → nổ |
| **Đuổi khách** | Bị áp sát: ⚪ S4 ngay dưới ghế mình → ⚪ S2 đẩy → S3 đi chỗ khác nằm |

### Luật chạy
1. **Tự đi** là khi người hoặc AI ra lệnh di chuyển. Đánh thường, dùng chiêu, bị khống chế không làm mất tầng Ì. Đầu hiệp 0 tầng.
2. **Đảo** dùng được cả khi đang báo chiêu, chiêu đang ra giữ màu cũ. Đảo lúc choáng thì không. Thêm 15% giữ 4s, tính cho cả lần dùng chiêu đó, gồm cả ba tảng đá nếu là S1.
3. **S1 Trắng:** ba mảng đất không trùng nhau, cách nhau ít nhất 1 đv, **ít nhất một mảng nằm dưới chân địch gần nhất trong 4 đv** *(nếu có)*, hai mảng kia ngẫu nhiên. Không chọn chỗ không có sàn. Mặt đất trở lại bình thường sau 1s, không thành hố.
4. **Ba tảng đá** rơi cách nhau 0.35s, vòng rơi hiện rõ. Trúng cùng một người thì tảng hai và ba gây 70%. Đảo sang Đen vẫn giữ đá và vẫn ném được. S1 chỉ hồi sau khi ném hoặc hết 6s; hết giờ mà không ném thì đá rơi mất. Trong lúc giữ đá, S1 Đen chưa dùng được.
5. **Hút** tối đa 6 đv, dừng cách Belphegor 1 đv. Đây là chỗ **vượt trần đẩy 3.5 đv**, trả giá bằng báo trước 0.5s và kéo địch vào sát mình. Đường hút đi ngang qua vực thì địch **rơi thật**. Nhiều người trúng: hút hết.
6. **S2 tích lượt:** cấp 1–2: 2 lượt, cấp 3–4: 3 lượt, cấp 5: 4 lượt; Đen và Trắng dùng chung lượt, cách nhau ít nhất 0.6s. **Hút** lên cùng một người cách nhau ít nhất 4s, trong lúc đó chỉ gây 50% sát thương, không kéo.
7. **Chống đẩy liên hoàn:** trên cùng một người trong 4s, lần Đẩy thứ hai chỉ còn 1.2 đv, từ lần thứ ba không đẩy. Tổng quãng đẩy từ S2 và S4 không quá **4.5 đv trong 4s**, không tính quãng hút.
8. **S3** phải tới chỗ có sàn. Không dùng được khi choáng, trói. Hai lượt cách nhau ít nhất 0.5s.
9. **Hố Đen** kéo 2.6 đv/giây ở rìa, 4 đv/giây ở trong 1.5 đv. Đi bộ từ rìa ra được, chậm; ở giữa thì phải lướt hoặc dịch chuyển. Lướt trong hố chỉ còn 60% quãng. Không hút Belphegor và đồng đội. Vật triệu hồi bị hút, đạn thường của địch bay qua bị kéo cong vào tâm rồi mất.
10. **Hố Trắng:** ba sóng đầu đẩy 1.2 / 0.9 / 0.6 đv, ba sóng sau 0.3 đv. Đạn thường của địch bay vào bị hất ra. Sóng lớn đẩy từ tâm hố, áp luật 7. Đặt được lên chính mình.
11. **S4 đã đặt thì không đổi màu**. Belphegor chết hoặc choáng, hố vẫn chạy hết. Cả chiêu không quá 65% máu tối đa mỗi người.
12. **Khống chế** từ Belphegor lên một người *(choáng, hất)* tối đa **2.5s trong 6s**, vượt thì đổi thành chậm 30%. Kéo của Hố Đen không tính là choáng.

| Cấp | Nhánh 1 *(Đen: giữ lại và nghiền)* | Nhánh 2 *(Trắng: đuổi đi)* | Nhánh 3 *(Lười Tuyệt Đối: nằm yên)* |
|---|---|---|---|
| **3** | **Nặng Mi Mắt:** Ép rộng 2.2→2.6 đv | **Đá To Hơn:** vùng rơi mỗi tảng 1.6→2 đv | **Ngủ Nướng:** đầu hiệp có 3 tầng Ì |
| **6** | **Dính Ghế:** địch bị Hút xong chậm 30% trong 1.5s | **Đập Vào Đâu Đó:** Đẩy làm địch đập tường: thêm 50 +8/cấp +25% SMPT | **Lây Nhanh:** Uể Oải sau 1.5s thay vì 2.5s, và giảm 15% sát thương gây ra |
| **9** | **Ép Hai Lần:** 1s sau Ép, vùng đó ép thêm một lần 50% sát thương, không choáng | **Bốn Tảng:** Hất bật 4 mảng đất, ném 4 tảng | **Gối Êm:** đủ 5 tầng Ì, mỗi 8s nhận giáp ảo 60 +10/cấp +25% SMPT |
| **12** | **Chân Trời Sự Kiện:** Hố Đen rộng 3.5→4.2 đv, địch trong hố không lướt được trong **1s đầu** | **Vụ Nổ Lớn:** Hố Trắng **đẩy cả mình** bay tới chỗ chọn trong 6 đv lúc nổ, và sóng lớn choáng 0.6s nếu địch đập tường | **Khỏi Cần Đảo:** đủ 5 tầng Ì thì mỗi chiêu S1, S2 **kèm luôn mặt kia** ở 35% sát thương, không kèm khống chế hay đẩy |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đứng yên | Nằm nghiêng, một tay chống đầu, ghế nhấp nhô | — | Đủ 5 tầng Ì: ngáy khẽ, mắt nhắm một bên |
| Di chuyển | Thở dài | Ghế trôi, người không đổi dáng | — |
| Đánh thường | Không ngồi dậy | Búng một ngón tay | Vòng méo nhỏ dội vào địch |
| Đảo | Lật cái gối sang mặt kia | Màu viền ghế, mắt, sừng đổi đen ↔ trắng | Hạt bụi quanh người đổi chiều rơi: xuống ↔ lên |
| S1 Ép | Bàn tay úp xuống | Sàn rung, không khí sẫm lại như có tấm kính đè | Địch dán xuống sàn, sàn lõm tròn, khựng vừa |
| S1 Hất | Ngửa bàn tay, nhấc một ngón | Đất bật lên từng mảng, bay lơ lửng xoay chậm | Ném: phẩy tay ba cái chán nản, đá rơi nặng, khựng mạnh |
| S2 Hút | Ngoắc ngón tay | Đường tối, không gian co lại về phía ghế | Địch trượt lê tới, dừng trước ghế |
| S2 Đẩy | Phẩy mu bàn tay như đuổi ruồi | Sóng trắng | Địch bật đi, vệt bụi dài |
| S3 | Ngáp | Ghế gập vào một chấm đen | Hiện ra từ một chấm trắng, vẫn đúng tư thế cũ |
| S4 Đen | Chỉ xuống một ngón | Cầu đen viền sáng nở ra, đá, cát, ánh sáng cong vào | Im 0.2s rồi nổ, khựng rất mạnh |
| S4 Trắng | Kéo chăn trùm đầu | Cầu trắng đập nhịp, mỗi nhịp một vòng sóng nhạt dần | Sóng lớn quét sạch bụi trên sàn |

### Ngoại hình
**Ba điểm 🔑:** **ghế trường kỷ cũ bọc nhung đặt trên mảng đá vỡ lơ lửng** · **sừng dê cong to quá khổ**, nặng tới mức kê lên gối · **chiếc gối hai mặt đen trắng** ôm trước ngực.

| | |
|---|---|
| Khung | Ác quỷ to, dài 2,1 đv khi nằm; cả ghế rộng 1,9, cao 1,5 đv tính từ sàn. Không bao giờ đứng, kể cả khi thắng |
| Màu | Chủ tím xám buồn ngủ `#8a7fb0` · phụ đen `#1b1922` · nhấn trắng ngà `#f0ebe0` · nhung đỏ rượu bạc màu `#6e3240` |
| Đầu | Mắt lim dim có quầng, tóc rối, đuôi dài buông thõng khỏi ghế, một chiếc dép sắp rơi |
| Dấu Đại Tội | **Con mắt nhắm một nửa**, ở giữa trán. Đủ 5 tầng Ì thì nhắm hẳn. Dùng S4 thì mở to |
| Quanh ghế | Đồ vật trôi lơ lửng: sách chưa đọc, tách trà nguội, đồng hồ chết |
| Thấp máu | Ghế nghiêng, đá rụng từng mảng, lần đầu tiên có vẻ khó chịu |

**Khác với các tướng gần giống:** Dr. Caelus cũng khống chế vùng nhưng dùng thời gian và đứng thẳng; Gorm là Đại Tội béo tròn đi bộ. Belphegor **nằm**, và là tướng duy nhất có cả ghế.
**Lai lịch:** Deadzone. Các Đại Tội khác tranh giành, còn hắn ngủ. Vùng đất quanh chỗ hắn ngủ đã sụp xuống vì quá nặng.
**Thoại:** "Ồn quá..." · Hút: "Lại đây, ta lười ra đó lắm." · Đẩy: "Thôi, đi đi." · S4 Đen: "Ngủ nhé." · S4 Trắng: "Đừng. Lại. Gần." · thắng: *(ngáy)* · Gặp Livor: "Ngươi ghen với ta? ...Vì cái ghế à?" · Gặp Pactum: "Bán ta năm phút yên tĩnh." · Gặp Gorm: "Đừng ăn cái ghế."

**🤖 Tự chơi**
- **Ưu tiên không đi.** Cự ly 5–8 đv; chỉ tự đi khi địch ra ngoài 8.5 đv quá 2s, khi đứng trong vùng gây sát thương, hoặc cách vực dưới 2 đv.
- **Chọn màu:** địch xa hoặc đang chạy: ⚫. Địch trong 2.5 đv, hoặc sau lưng địch là vực, tường: ⚪. Đảo ngay trước chiêu sẽ dùng để lấy thêm 15%.
- **S2:** luôn giữ lại **1 lượt** để đẩy khi bị áp sát. Hút khi địch không còn lướt, và S1 sẵn sàng để nối. Không hút đấu sĩ đầy máu về mặt mình khi S1 và lượt Đẩy đều đang hồi.
- **S1 Trắng:** ném đá khi địch đang choáng, chậm, đứng trong Hố Đen, hoặc đứng yên ngắm. Không có dịp thì ném ở giây 5.
- **S3** giữ 1 lượt làm đường thoát. Dùng khi địch lướt vào trong 2 đv, dịch tới chỗ có tường phía sau **địch**, không phải sau mình.
- **S4 ⚫** khi địch đang choáng hoặc vừa hết lướt. **S4 ⚪** khi máu dưới 40% và có địch trong 3 đv, hoặc khi địch đứng giữa chỗ đặt và vực.
- **Mua đồ:** giày Pháp Sư → Cầu Tích Tụ → Mũ Đại Pháp → Nhẫn Bùng Nổ → Quyền Trượng Hư Không; kích hoạt Đồng Hồ Cát.
- **Cấm:** đứng cách mép vực dưới 2 đv; đẩy địch ra khỏi Hố Đen của chính mình.

**🤝 Võ Đài** — Vai Mở. Hút địch về cho đồng đội cận chiến đánh, Hố Đen gom cả hai người vào một chỗ cho bạn dùng chiêu vùng. Đồng đội bị đuổi thì đặt Hố Trắng lên bạn.
**👁 Gặp Belphegor** — **Bắt hắn phải đi:** vùng cháy, độc dưới ghế, hoặc đứng ngoài 8.5 đv. Nhìn viền ghế: đen thì đừng đứng thẳng hàng trước mặt, trắng thì đừng để lưng quay về vực. Hết hai lượt dịch chuyển là hắn chậm nhất sân, lao vào ngay. Hố Đen: ra trong **1s báo**, đừng tiếc chiêu lướt.

---

## 4. Bài thử
**Lazarus**
1. S1 trúng hai tướng cùng lúc: +1 Vong Linh. Hạ gục: +5. Chết: giữ nguyên.
2. Có 9 Vong Linh, S1 trúng: thành 10, lần S1 sau là Nghĩa Địa. 30 Vong Linh: +24 SMPT, linh +18% máu và sát thương.
3. Có 4 linh, S1 mọc thêm một: con cũ nhất tan.
4. Chết khi có 3 linh gần: sống lại sau 1.2s với 21% máu. Lần chết thứ hai trong hiệp: chết hẳn. Rớt vực khi có linh: chết hẳn.
5. S2 cho 4 con nổ vào một người: chỉ tính 3.
6. Solo, S4 lên địch: Tử Ảnh hiện sau lưng nó, dùng S1 của nó, 10s rồi tan. Giết Tử Ảnh: Lazarus mất 5% máu.
7. Võ Đài, S4 lên xác địch: 12s có S1–S3, không S4. Đội địch vẫn tính là mất người.
8. Tàn Hồn hạ được một tướng ở giây 9: sống lại thật với 25% máu. Không hạ được ai: tan ở giây 10. Đội chỉ còn Tàn Hồn: chưa thua.
9. Đo số Vong Linh mỗi hiệp: mong đợi 8–12, để mốc 45 đạt ở hiệp 4–5 của Solo.

**Arthur**
1. Đánh trúng 10 đòn thường và 4 lần chiêu: đủ 100, rút Excalibur. Hết 8s: tra kiếm, thanh 0.
2. Bị trúng 6 đòn trong 1s: chỉ +9. Dùng chiêu khi thanh bằng 0: vẫn dùng được.
3. S1 đang hồi thì rút kiếm: S1 vẫn hồi tiếp, không reset.
4. 3000 máu tối đa: hồi 18 mỗi giây. Dưới 1200 máu: 36. Ngoài giao tranh 4s: 54, kể cả khi dưới 40%.
5. S1 Excalibur cấp 5, 250 SMVL, địch 0 giáp trúng cả hai phần: 300 + 90 = 390 *(chưa tính đòn thường)*, hồi 46.8 nhờ hút máu.
6. S4 hụt: vẫn có Excalibur 8s. Bị choáng lúc giơ kiếm: hủy, chưa rút, hoàn nửa hồi. Đang cầm còn 2s: đếm lại 8s.
7. S4 cấp 3 lên một địch: không quá 65% máu tối đa.
8. Chạy ở cả ba chế độ: không có vật thể nào phải đặt trên sân.
9. Đấu 50 trận với từng tướng trong 6 tướng mẫu: Arthur phải nằm trong nhóm sống lâu nhất của Đấu Sĩ VL, nhưng hiệp trung bình không quá 45s. Dài hơn thì giảm hồi mỗi giây 0.6→0.45% trước.
10. AI: mỗi hiệp dài từ 20s rút kiếm ít nhất một lần nhờ thanh, ít nhất 70% số lần khi có địch trong 4 đv.

**Belphegor**
1. Đứng yên 5s: 5 tầng, +15% sát thương, −10% nhận. Dịch chuyển hai lần: vẫn 5 tầng. Tự đi 1s: còn 3.
2. Ép cấp 5, 400 SMPT, 0 tầng Ì, địch 0 kháng phép: 170 + 220 = 390. Vừa đảo xong: 448.5.
3. Hất khi có địch trong 4 đv: một mảng đất luôn nằm dưới chân nó, 0.25s để bước ra.
4. Ba tảng cùng trúng, cấp 5, 400 SMPT: 260 + 182 + 182 = 624. Né hai tảng: 260.
5. Hút địch đứng sau tường 5 đv: địch bị kéo tới tường thì dừng, đập tường, không xuyên qua.
6. Hút ngang qua khoảng vực: địch rơi, chết.
7. Bốn lượt Đẩy liền lên một địch: 2.5 + 1.2 + 0 + 0 = 3.7 đv.
8. Hố Đen: đi bộ từ rìa ra thoát được; ở tâm phải lướt. Belphegor đứng trong hố: không bị hút.
9. Hố Trắng đặt lên mình: địch cận chiến bị đẩy ra trong giây đầu, từ giây thứ hai đi vào được chậm chạp.
10. Hố Đen cấp 3 trúng đủ, 400 SMPT: 6 nhịp × 68 + 1090 = 1498, rồi áp trần 65% máu tối đa.
11. Đảo màu khi Hố Đen đang mở: hố vẫn là Hố Đen.
12. Bị đẩy khỏi mép: rơi, dù đang lơ lửng.
13. AI: ít nhất 60% thời gian có từ 3 tầng Ì; không bao giờ tự đứng cách vực dưới 2 đv quá 1s.
