# ĐỢT 17 — Lazarus, Arthur, Belphegor

> Tài liệu ý tưởng, **không có code**. File này có đủ: chỉ số, chiêu, luật chạy, nhánh, hoạt ảnh, ngoại hình, cách AI chơi, bài thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `200/300/400` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. "7→5s · 40" là hồi chiêu và mana. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng.
> Quãng đẩy, hút cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Rớt vực là chết ngay, không gì cứu được.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Lazarus** | Pháp Sư Cấu Rỉa | 1400 +162 | 52 +2.8 | 24 +3.7 | 30 +1.5 | 0.64 +1.7% | 3.35 | 5.2 | Mana 420 +48 | `#5fd08a` |
| **Arthur** | Đấu Sĩ Hỗn Hợp | 1530 +172 | 62 +3.5 | 31 +3.9 | 32 +1.8 | 0.66 +2.5% | 3.45 | 2.0 *(Excalibur 2.5)* | Mana 330 +40 | `#2f5fc4` |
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
*Thanh kiếm không chọn kẻ mạnh nhất. Nó chọn kẻ dám bước tới.*

> **Cách chơi trong ba câu:** đầu hiệp **Excalibur cắm trong tảng đá giữa sân**, Arthur chỉ có kiếm thường. Chiến đấu để đủ **Xứng Đáng**, rồi giành lấy tảng đá và rút kiếm: mọi chiêu lên một bậc. Chiêu cuối là nhát chém quyết định cả hiệp, nhưng chém xong thì kiếm trở về đá.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Thanh Kiếm Trong Đá** | Đầu mỗi hiệp, Excalibur cắm ở **giữa sân**, ai cũng thấy. Chỉ Arthur rút được, khi đủ **100 Xứng Đáng**: đứng trong 1.5 đv quanh đá và rút trong **1s** *(khống chế thì phải rút lại)*. Cầm kiếm tới hết hiệp, trừ khi dùng nhát chém của S4 |
| **Xứng Đáng** | Thanh riêng 0–100, đầu hiệp 0. Đánh thường trúng tướng +6 · chiêu trúng tướng +12 · chịu đòn hoặc chiêu của tướng +4 *(tối đa +12 mỗi giây)* · đồng đội trong 5 đv bị đánh dưới 40% máu mà Arthur trúng kẻ đánh: +15 |
| **Cầm Excalibur** | Tầm +0.5 đv. Đòn thường thêm 10 +2/cấp +20% SMVL. **Mọi sát thương của Arthur tự chọn loại địch chống kém hơn** *(vật lý hoặc phép)*. S1, S2, S3 đổi sang bản Excalibur |
| **Vỏ Kiếm Avalon** | Arthur không bị chảy máu, cháy, độc quá 2s. Lần đầu xuống dưới 35% máu trong hiệp: hồi 12% máu tối đa trong 4s |

Mọi chiêu của Arthur tính theo **SMVL**. Khi chưa có Excalibur, sát thương là vật lý.

### Ba chiêu và chiêu cuối
| Ô | Kiếm thường | Excalibur |
|---|---|---|
| **S1** · 7→5s · 30 | **Kiếm Hiệp Sĩ:** chém nửa vòng 2.6 đv: 55→150 +60% SMVL. Đòn thường kế nhanh gấp đôi | **Kiếm Quang:** thêm sóng sáng bay tiếp 6 đv, rộng 1.6 đv: 60% sát thương, người bị cả hai chỉ chịu thêm nửa sóng |
| **S2** · 15→11s · 45 | **Bàn Tròn:** vẽ vòng tròn bán kính 3.5 đv dưới chân, **5s**. Arthur và đồng đội trong vòng: giảm 12→20% sát thương nhận. **"Không ai đứng đầu Bàn Tròn":** địch trong vòng mất **mọi tăng tốc chạy, tốc đánh tạm thời** từ chiêu và giáp ảo mới nhận chỉ còn 60% | **Mười Hai Ghế:** lúc mở vòng, bóng hiệp sĩ ánh sáng ngồi quanh **cùng chém vào trong**: 70→190 +50% SMVL, chậm 35% 1s |
| **S3** · 14→10s · 40 | **Bước Tới:** lao 4.5 đv, dừng ở tướng đầu tiên: 50→140 +45% SMVL, **choáng 0.6s**. **Lao vào tảng đá:** rút kiếm chỉ mất **0.4s** | **Vương Đạo:** lao **xuyên** mọi người, mỗi người 0.6s choáng; để lại vệt sáng 3s, Arthur và đồng đội đi trên đó +25% tốc chạy |

**S4 — Excalibur** *(115/100/85s · 100 mana)*
| Bước | Tác dụng |
|---|---|
| **1. Đáp Lời Ta** *(chưa cầm kiếm)* | Giơ tay 0.4s, Excalibur **tự bay từ đá về tay**, dù chưa đủ Xứng Đáng: 150/225/300 +50% SMVL lên địch trên đường bay. Trong 12s được dùng bước 2 |
| **2. Phán Quyết Của Vua** *(đang cầm kiếm)* | Giơ kiếm, **đứng yên tụ 1s**, chém xuống cột sáng dài 10 đv rộng 2.4 đv: **600/900/1200 +170% SMVL**. Chém xong, **Excalibur bay về đá, Xứng Đáng về 0** |

Đã rút kiếm bằng tay thì bấm S4 là vào thẳng bước 2.

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Giành kiếm** | Đánh gần giữa sân tới 100 → S3 lao vào đá → rút 0.4s → S1 Kiếm Quang |
| **Giữ chỗ** | S2 vẽ Bàn Tròn **trùm lên tảng đá** → rút kiếm trong vòng, được giảm sát thương |
| **Lật kèo** | Máu thấp, địch đứng giữa mình và đá → S4 gọi kiếm bay xuyên lưng địch → S3 choáng → S4 chém |
| **Đánh dài** | Có kiếm rồi thì **không** dùng S4, giữ Excalibur tới hết hiệp |

### Luật chạy
1. **Tảng đá** ở điểm giữa sân, hoặc chỗ có sàn gần nhất. Cao 0.8 đv, chặn đi bộ, không chặn đạn, không phá được, không tính là tường. Võ Đài: vẫn một tảng.
2. **Địch đứng gần đá** không cản được việc rút, chỉ khống chế hoặc đẩy Arthur mới cản được. Địch bấm rút chỉ có hoạt ảnh kéo không nhúc nhích, không mất gì.
3. **Đang rút** vẫn nhận sát thương, không đánh được. Đủ 100 thì đá phát sáng, cả hai bên thấy.
4. **Xứng Đáng** không tụt theo thời gian. Đang cầm kiếm thì không tích. Sau Phán Quyết tích lại từ 0 và rút được lần nữa.
5. **Chọn loại sát thương** xét từng đòn, sau xuyên giáp, xuyên phép. Địch có lớp chặn một loại thì chọn loại kia.
6. **Bàn Tròn** nằm yên. Chỉ xóa phần tăng **tạm thời từ chiêu**, không xóa chỉ số từ trang bị, cấp, cộng dồn vĩnh viễn; ra khỏi vòng thì phần còn giờ có lại. Không xóa dạng biến thân.
7. **S3** không xuyên cột, dừng ở mép vực. Choáng của bản Excalibur tính trần chung 2.5s trong 6s.
8. **Đáp Lời Ta:** kiếm bay 16 đv/giây xuyên mọi thứ. Hết 12s mà chưa chém: vẫn giữ kiếm tới hết hiệp nếu đã đủ 100 Xứng Đáng, chưa đủ thì kiếm bay về đá và hoàn 30% hồi.
9. **Phán Quyết:** hướng khóa ở 0.3s cuối. Trong 1s tụ, giảm 30% sát thương nhận; bị choáng, hất, đẩy thì **hủy**, giữ kiếm, S4 hồi một nửa. Cả hai bước cộng lại không quá 65% máu tối đa.
10. Arthur chết thì kiếm về đá.

| Cấp | Nhánh 1 *(Excalibur: thanh kiếm)* | Nhánh 2 *(Bàn Tròn: đồng đội)* | Nhánh 3 *(Kẻ Được Chọn: tự mình)* |
|---|---|---|---|
| **3** | **Mài Kiếm:** S1 rộng 2.6→3 đv | **Ghế Trống:** Bàn Tròn kéo dài 5→6.5s | **Dòng Máu:** đầu hiệp có 25 Xứng Đáng |
| **6** | **Ánh Sáng Hồ:** đòn thường Excalibur hồi máu 10% sát thương | **Lời Thề:** vào Bàn Tròn, Arthur và đồng đội nhận giáp ảo 60 +10/cấp 3s | **Không Lùi:** đi về phía địch gần nhất +10% tốc chạy |
| **9** | **Kiếm Gọi Chủ:** cầm Excalibur, S1 trúng tướng giảm 1s hồi S3 | **Cùng Bàn:** Bàn Tròn **đi theo Arthur** | **Avalon:** Vỏ Kiếm hồi 12→20% máu và xóa khống chế |
| **12** | **Hai Nhát Vua:** Phán Quyết xong vẫn giữ kiếm thêm 5s rồi mới về đá | **Hiệp Sĩ Bàn Tròn:** Phán Quyết trúng thì mọi đồng đội trên sân +20% sát thương 5s. Solo: Arthur tự nhận | **Vua Một Ngày:** không cần tảng đá: đủ 100 thì kiếm **tự về tay**, nhưng chỉ cầm 14s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Kiếm hai tay kéo ngang hông | Chém rộng, nặng | Thường: tia lửa thép. Excalibur: vệt vàng trắng |
| Rút kiếm | Hai tay nắm chuôi, quỳ một gối | Ánh sáng tràn ra từ khe đá | Rút khỏi đá, áo choàng tung, cả sân im 0.2s, khựng mạnh |
| S1 | Xoay hông | Nửa vòng, sóng sáng tách khỏi lưỡi | Mảnh sáng văng |
| S2 | Cắm mũi kiếm vẽ vòng | Mặt bàn tròn ánh sáng hiện dưới sàn, mười hai ghế | Bóng hiệp sĩ đứng dậy chém |
| S3 | Hạ vai | Lao thẳng, áo choàng thành vệt | Húc vai, khựng vừa |
| S4 gọi kiếm | Đưa tay về phía đá | Kiếm rung, bay thẳng về tay | Xuyên địch, vệt sáng dài |
| S4 chém | Giơ kiếm bằng hai tay, hạt sáng bay lên từ khắp sân | Cột sáng nối trời, bổ xuống | Sàn rạch một đường sáng, khựng rất mạnh |

### Ngoại hình
**Ba điểm 🔑:** **vương miện đơn giản bằng vàng cát, hơi lệch** · **áo choàng lam dài có viền hoa văn mặt trời** · **vỏ kiếm ngọc lam rỗng** đeo bên hông, chỉ đầy khi có Excalibur.

| | |
|---|---|
| Khung | Trẻ, vạm vỡ vừa, 1,85 đv, vai 0,76, đứng thẳng |
| Màu | Chủ lam vương giả `#2f5fc4` · phụ trắng lanh `#efe6d2` · nhấn vàng `#e3b23c` · tóc vàng cát `#d9b36a` |
| Trang phục | Giáp nhẹ trên áo lanh sa mạc, khăn quàng cổ chống cát, tay phải để trần có vết hằn chuôi kiếm |
| Vũ khí | Kiếm thường: cũ, mẻ lưỡi. Excalibur: dài 1,4 đv, lưỡi trắng, chuôi ngọc lam và vàng. Tảng đá: sa thạch khắc chữ cổ, nửa chôn trong cát |
| Xứng Đáng | Hoa văn trên áo choàng sáng dần từ gấu lên vai |
| Thấp máu | Vương miện rơi, vẫn đứng thẳng |

**Khác với các tướng gần giống:** Valerius khiên to; Augustus chùy xích, Đức Tin; Aurelion kiêu ngạo, sáu vũ khí. Arthur **không khiên, kiếm hai tay, và thanh kiếm nằm ngoài sân**.
**Lai lịch:** Hoang Mạc Lorrane. Người chăn lạc đà ở rìa Đế Đô, vô tình rút được thanh kiếm mà mọi vị vua trước đều thất bại. Chưa từng muốn làm vua, nhưng không ai khác bước tới.
**Thoại:** "Ta không xứng? Vậy để thanh kiếm trả lời." · rút kiếm: "Ta ở đây." · S2: "Ngồi xuống. Ngang hàng." · S4: "Excalibur!" · Gặp Aurelion: "Vua thì cúi xuống được, ngươi thì không." · Gặp Cresia: "Điệu múa đó... ta xem trộm từ bé."

**🤖 Tự chơi**
- **Kéo giao tranh về gần giữa sân**, trong 4 đv quanh đá, khi Xứng Đáng từ 60 trở lên.
- **Đủ 100:** rút ngay nếu địch vừa dùng khống chế hoặc ở ngoài 4 đv; không thì S3 vào đá hoặc mở Bàn Tròn trước.
- **S2** khi địch vừa bật tăng tốc hoặc giáp ảo, hoặc khi mình sắp rút kiếm.
- **S4:** chưa có kiếm và máu dưới 50% thì gọi kiếm, ưu tiên lúc địch nằm trên đường bay. Phán Quyết chỉ khi địch đang choáng, chậm, dồn góc, hoặc đủ giết. **Đang thắng thế thì giữ kiếm**, không chém.
- **Mua đồ:** giày Thép hoặc Thủy Ngân → Kiếm Song Sinh → Giáp Cuồng Chiến → Huyết Kiếm → Lưỡi Hái Tàn Cuộc; kích hoạt Rìu Lốc. Không cần xuyên giáp.
- **Cấm:** rút kiếm khi địch trong 3 đv còn choáng hoặc đẩy và mình không có Bàn Tròn; Phán Quyết khi địch còn lướt và chưa bị khống chế, trừ khi mình sắp chết.

**🤝 Võ Đài** — Vai Mở và Bảo kê. Bàn Tròn trùm lên đồng đội đang bị dồn. Đồng đội giữ chân địch để Arthur rút kiếm.
**👁 Gặp Arthur** — **Giữ tảng đá.** Kéo giao tranh ra xa giữa sân, để dành choáng hoặc đẩy cho lúc đá phát sáng. Đừng đứng thẳng hàng giữa Arthur và đá. Phán Quyết tụ 1s: lướt ngang hoặc choáng là hủy. Chém hụt rồi thì Arthur trở lại yếu: vào ngay.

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
1. Đủ 100 Xứng Đáng, đứng cạnh đá 1s: có kiếm. Bị choáng ở 0.9s: phải rút lại từ đầu.
2. S3 lao vào đá khi đủ 100: rút trong 0.4s. Chưa đủ 100: chỉ dừng lại ở đá.
3. Địch 150 giáp, 40 kháng phép, Arthur cầm Excalibur: mọi sát thương tính là phép. Chưa cầm: vật lý.
4. Địch có +40% tốc chạy từ chiêu, bước vào Bàn Tròn: mất phần đó; bước ra khi chiêu còn giờ: có lại.
5. S4 khi có 20 Xứng Đáng: kiếm bay về, trúng địch trên đường. 12s không chém: kiếm về đá, hoàn 30% hồi.
6. Phán Quyết bị choáng khi đang tụ: hủy, vẫn cầm kiếm, S4 hồi một nửa. Chém xong: kiếm về đá, Xứng Đáng 0.
7. Hai bước S4 cấp 3 lên một địch ít giáp: không quá 65% máu tối đa.
8. Địch bấm vào đá: không có gì xảy ra.
9. AI: rút được kiếm trong ít nhất 60% số hiệp dài hơn 15s, thời điểm trung bình giây 10–16.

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
