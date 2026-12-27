# ĐỢT 9 — BÁM, PHẢN ĐÒN, CÔNG TRÌNH VÀ GỌI: Dracula, Batter, Tesla, Lôi Minh, Rannata, July

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Khiên và hồi máu ghi "+5% máu tối đa" là máu tối đa của **người nhận**.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: xạ thủ, sát thủ, đấu sĩ dùng 320 +40; pháp sư dùng 400 +48.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Dracula** | Đấu Sĩ PT | 1480 +168 | 54 +2.8 | 29 +3.7 | 32 +1.8 | 0.70 +2.5% | 3.6 | 1.5 | Máu | `#b0102a` |
| **Batter** | Đấu Sĩ VL | 1550 +172 | 63 +3.5 | 32 +3.9 | 31 +1.7 | 0.62 +2% | 3.45 | 2.0 | Không dùng | `#1f3fa8` |
| **Tesla** | Pháp Sư Cấu Rỉa | 1420 +162 | 53 +2.9 | 25 +3.7 | 31 +1.5 | 0.64 +1.8% | 3.35 | 5.2 | Mana | `#7fd4ff` |
| **Lôi Minh** | Sát Thủ VL | 1450 +165 | 61 +3.4 | 28 +3.7 | 31 +1.6 | 0.68 +2.3% | 3.55 | 2.3 | Mana | `#ffe14a` |
| **Rannata** | Pháp Sư Dồn Dame | 1450 +165 | 54 +2.9 | 28 +3.8 | 31 +1.6 | 0.64 +1.8% | 3.45 | 4.8 | Than 100 | `#c8a060` |
| **July** | Pháp Sư Cấu Rỉa | 1400 +160 | 52 +2.8 | 25 +3.6 | 31 +1.5 | 0.64 +1.6% | 3.4 | 5.0 | Mana | `#e0c27a` |

---

## 1. DRACULA — Ma cà rồng
*Cắn, bám, hút. Muốn gỡ hắn ra, hãy đập hắn vào tường.*

| Ô | Chiêu | Hồi · Giá | Tác dụng |
|---|---|---|---|
| NT | **Khát Máu** | — | Hồi 8% +0.6%/cấp sát thương gây ra. Dưới 40% máu: gấp rưỡi. **Đòn Phép:** mỗi đòn thường thêm 10 +2/cấp +20% SMPT. Địch đang bị bám: ×1.3 |
| S1 | **Hút Máu** | 12→9 · 4% máu | Lao 4 đv cắn và **bám 2s**: tổng 90→270 +55% SMPT, hồi 60% lượng đó. Nạn nhân vẫn đi và đánh được, chậm 20%. Bị đẩy, hất tung hoặc nạn nhân lướt chạm tường thì **rơi ra**, Dracula choáng 0.6s |
| S2 | **Móng Đêm** | 6→4 · 2% máu | Cào nón 2.5 đv: 60→180 +45% SMPT, giảm 30% hồi máu 3s |
| S3 | **Bầy Dơi** | 15→11 · 4% máu | 1.2s hóa dơi: không thể bị chọn, bay 5 đv, xuyên địch gây 50→150 |
| S4 | **Đêm Trăng Đỏ** | 100/85/70 | 8s trăng đỏ: hút máu gấp đôi, S1 hồi còn 3s, +25% tốc chạy; máu hồi dư thành khiên, tối đa 20% máu tối đa. Mở đầu: 320/480/640 +105% SMPT quanh 3.5 đv, hồi bằng nửa số đó |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Nanh Sắc:** S1 +20% sát thương | **Nọc Tê Liệt:** bị bám chậm 35% | **Đêm Dài:** +7% tốc chạy |
| **6** | **Hút Tủy:** mỗi lần bám đủ 2s lấy 2% máu tối đa của địch tới hết hiệp | **Dơi Bám:** kết thúc S3 trên người địch thì bám ngay 1s | **Bám Chắc:** cần 2 lần đẩy mới gỡ được |
| **9** | **Khát Lâu:** bám 2.8s | **Tử Huyết:** kẻ bị bám không hồi máu được | **Áo Choàng:** S3 xóa khống chế |
| **12** | **Bất Tử:** đòn chí tử hóa sương 1.5s, trở lại 20% máu (1 lần mỗi trận) | **Huyết Tộc:** khiên từ máu hồi dư trong S4 tối đa 35% | **Dạ Tiệc:** S4 11s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S2 | Móng tay dài ra | Vạch đỏ đen | Giọt máu bay ngược về |
| S1 | Nhe nanh, áo choàng mở | Vồ | Bám lưng, sợi máu chảy đều; bị gỡ thì "bộp" vào tường |
| S3 | Áo quấn kín | Người tan thành dơi | Dơi tụ thành người |
| S4 | Trăng đỏ lên sau sân | Sương đỏ loang | Mắt sáng |

**🤖 Tự chơi** — Bám **khi địch đang xa tường trên 4 đv** và đã dùng chiêu đẩy. Chuỗi: S2 → S1 → đánh thường → S3 thoát hoặc bám tiếp. S4 khi còn 35–60% máu. Cấm: S1 khi địch còn chiêu đẩy, trừ khi có Bám Chắc; dùng chiêu khi máu dưới 8%.
**👁 Gặp Dracula** — Giữ **một chiêu đẩy** cho lúc bị bám. Không có thì lướt vào tường. Mang giảm hồi máu. Trăng đỏ: chạy hết 6s.

---

## 2. BATTER — Cầu thủ đánh bóng
*Ném đi. Cú nào anh ta cũng đánh trả được.*

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Dồn Lực** | — | Mỗi đòn hoặc chiêu trúng Batter: +1 Lực (tối đa 5, 6s). S1 dùng hết: mỗi Lực +10% sát thương, **+0.4 đv** quãng đẩy |
| S1 | **Vung Gậy** | 8→6 | Giữ thế tối đa 1.5s, thả thì vung nón 3 đv 110°: 90→250 +90% SMVL, **đẩy 2 đv** (đủ 5 Lực: 4 đv) |
| S2 | **Tự Ném Tự Đánh** | 9→7 | Bóng chày 8 đv: 70→190 +60% SMVL, choáng 0.4s; bật từ tường về, vung gậy trúng thì bắn lại ×1.4 (1 lần) |
| S3 | **Đánh Bật** | 13→10 | 0.8s: đạn bay vào bị đánh ngược về kẻ bắn 70→100% sát thương; bị đánh gần thì hất kẻ đó, **đẩy 1.5 đv** |
| S4 | **Home Run** | 90/75/60 | Chỉ tay lên khán đài 0.8s (giảm 40% sát thương), vung 3.5 đv: 520/760/1000 +190% SMVL, **đẩy 6 đv**; đập tường mất thêm 12% máu tối đa |

Quãng đẩy của S1 lớn dần theo **số Lực**, không theo máu của ai, nên vẫn đúng luật.

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Mắt Tinh:** S1 rộng 140° | **Gậy Sắt:** S1 +18% | **Chạy Gôn:** S1 trúng +35% tốc chạy 2s |
| **6** | **Bóng Xoáy:** S2 bay cong theo địch | **Bắt Bóng:** S3 thành công +3 Lực | **Trượt Gôn:** S2 trúng, dùng lại trượt tới 5 đv |
| **9** | **Đánh Chuẩn:** S1 đủ Lực, hướng đẩy tự chỉnh về tường gần nhất trong 30° | **Găng Tay:** giảm 10% sát thương khi có từ 3 Lực | **Bóng Nặng:** S2 choáng 0.8s |
| **12** | **Ngôi Sao:** S4 chỉ báo 0.5s | **Ba Bóng:** S2 ném 3 quả quạt, quả sau 40% | **Phút Bù Giờ:** dưới 30% máu luôn có 5 Lực |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | Xoay hông, gậy vắt vai, vạch Lực sáng | Cung trắng xanh | "KENG!", địch bay thành vệt |
| S2 | Tung bóng lên | Đánh | Bóng in vết |
| S3 | Hạ thấp người | Gạt | Đạn quay đầu đổi màu xanh |
| S4 | **Chỉ tay lên khán đài**, đèn sân bật | Vung trọn vòng | Khựng cực mạnh, địch bay nhỏ dần, chữ "HOME RUN" |

**🤖 Tự chơi** — Chịu 3–5 đòn nhỏ để lấy Lực rồi mới S1. **Vòng ra đứng phía trong sân**, để địch ở phía tường hoặc vực. S3 khi có đạn lớn. S2 lúc địch xa. S4 khi địch bị choáng bởi S2 hoặc vừa hết chiêu lướt. Cấm: S1 khi 0 Lực và địch không ở gần tường.
**👁 Gặp Batter** — Không đánh lắt nhắt nuôi Lực: dồn một lượt rồi lùi. Gậy sáng 5 vạch: ra khỏi 3 đv, đừng quay lưng về vực. Không bắn đạn lớn khi S3 của hắn sẵn sàng.

---

## 3. TESLA — Cột thu lôi
*Mỗi cột là một dấu chấm. Nối lại là cái lồng.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Tích Điện** | — | Mỗi đòn hoặc chiêu trúng +1 Điện lên địch (tối đa 4, 5s). Đủ 4: giật 40 +8/cấp +30% SMPT, tê liệt 0.4s, xóa hết. **Đòn Phép:** mỗi đòn thường thêm 5 +1/cấp +8% SMPT |
| S1 | **Cắm Cột** | 7→5 · 45, 2 lượt | Cột 6 đv, 20s, tối đa 4 (máu 180 +25/cấp). Tích điện 3s; địch vào 1.5 đv: 60→180 +50% SMPT, chậm 30%, rồi tích lại |
| S2 | **Lưới Điện** | 11→8 · 55 | Các cột cách nhau dưới 7 đv nối tia 2.5s: qua tia nhận 70→190 +45% SMPT, choáng 0.5s (mỗi tia 1 lần). Dưới 2 cột: phóng sét 6 đv, 60% |
| S3 | **Dời Cột** | 14→10 · 50 | Dịch tới một cột trong 9 đv, cột nổ 2.5 đv: 60→180, **đẩy 1.5 đv**. Không có cột: lướt 2.5 đv |
| S4 | **Bão Điện Từ** | 100/85/70 · 100 | 4s mọi cột đầy điện, nối kín thành lưới, thêm 1 cột quanh địch: tổng 450/675/900 +150% SMPT, chậm 30% trong lưới. **Hết giờ:** mỗi cột còn sống giáng sét vào địch trong lưới, 60/90/120 +15% SMPT |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Lắp Nhanh:** S1 3 lượt | **Quá Tải:** cột tích điện 1.8s | **Dây Cao Thế:** tầm nối 9 đv |
| **6** | **Cuộn Tesla:** cột đầy điện tự phóng sét 3 đv mỗi 3s, 35% | **Cột Thép:** cột +80% máu | **Rò Điện:** đứng gần cột Tesla +15% tốc chạy |
| **9** | **Siêu Dẫn:** tối đa 6 cột | **Sạc Ngược:** cột giật trúng hồi 1.5% máu | **Đoản Mạch:** tê liệt 0.7s |
| **12** | **Lồng Faraday:** đứng giữa 3 cột nhận ít hơn 25% sát thương | **Cột Di Động:** cột trôi chậm về phía địch | **Bão Dai:** S4 6s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Găng tay tóe điện | Tia gãy ngắn | Số Điện hiện quanh cổ địch |
| S1 | Đóng cọc | Cuộn đồng xoay, sáng dần | Sét nhảy |
| S2 | Gạt cầu dao | Tia lam nối các cột, có báo mờ 0.3s | Tóc dựng, xương hiện |
| S3 | Người thành tia | Theo dây tới cột | Vòng nổ |
| S4 | Kéo cần gạt lớn | Mây tím, lưới sáng | Rung, đèn sân chập |

**🤖 Tự chơi** — Đặt cột thành **tam giác quanh giữa sân**, không đặt thẳng hàng. Đứng sao cho địch muốn tới phải qua đường nối. Chuỗi: 3 cột → S2 lúc địch **đang ở giữa hai cột** → đánh thường đủ 4 Điện. S3 tới cột xa địch. Cấm: S4 khi có dưới 2 cột.
**👁 Gặp Tesla** — Phá cột **đang tắt**, đừng lại gần cột sáng. Đếm: có hai cột hai bên thì đi ngay. Đánh sớm, trước khi hắn có 3 cột.

---

## 4. LÔI MINH — Lôi Phong Thương
*Năm ngọn thương trên lưng. Ném đi là hiểm, thu về còn hiểm hơn.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Lôi Phong Thương Tách** | — | Mang **5 thương** trên người. Chiêu có dấu ⚡ tốn 1 thương và cắm nó xuống sân; **hết thương thì không dùng được chiêu ⚡**. Thương cắm 12s rồi tự tan về người; chạm vào là nhặt lại ngay |
| S1 | **Lôi Tốc** *(chạm)* | **2 lượt**, mỗi lượt 8→6 · 35 | **Không tốn thương.** Đường sét hiện 0.35s, rồi hóa sét (không nhận sát thương) lao qua các thương đang cắm trong 10 đv, từ thương mới nhất về cũ nhất, tối đa 3 thương. Mỗi đoạn 70→190 +55% SMVL, mỗi địch tối đa 2 đoạn. Cần ít nhất 1 thương trên sân |
| S1 | **Phi Thương** ⚡ *(giữ)* | *(chung lượt)* | Ném 8 đv: 65→185 +60% SMVL. Trúng tướng thì cắm **ngay sau lưng** nó, trượt thì cắm ở cuối đường |
| S2 | **Lôi Bộ** ⚡ | 11→8 · 45 | **Có thương:** lướt 4 đv rồi đâm tới 2 đv: 70→200 +60% SMVL, chậm 30% 1s, thương cắm ở cuối đường. **Hết thương:** vẫn dùng được, chỉ lướt 4 đv |
| S3 | **Lôi Vũ** ⚡ | 14→10 · 55 | Chọn vùng 2 đv trong 7 đv, ném thương lên trời. 0.5s sau rơi xuống: 80→220 +65% SMVL, **choáng 0.7→1s**, thương cắm giữa vùng |
| S4 | **Thiên Lôi Giáng Thế** ⚡ | 100/85/70 · 100 | Biến mất 1.2s, vòng 2.5 đv bám địch, khóa 0.4s cuối: 550/800/1050 +185% SMVL, choáng 0.9s, cắm thương tại chỗ rơi; mỗi thương đang cắm phóng sét về, +8%, tối đa +32% |
| P | **Thu Thương** | 8 | **Mọi thương trên sân** rung và hiện đường bay 0.25s, rồi bay ngược về Lôi Minh, xuyên địch: 35 +7/cấp +30% SMVL mỗi thương. Thương thứ hai trở đi lên cùng một địch còn 50%. Về tới người là dùng lại được ngay |

| Cấp | Nhánh 1 *(Nhiều thương)* | Nhánh 2 *(Sấm sét)* | Nhánh 3 *(Đi săn)* |
|---|---|---|---|
| **3** | **Lục Thương:** mang 6 thương | **Lôi Khí:** +4% tốc chạy mỗi thương đang cắm, tối đa 12% | **Phi Nhanh:** Phi Thương 10 đv, bay nhanh hơn 25% |
| **6** | **Từ Thương:** Thu Thương kéo địch trúng 1.5 đv theo hướng bay | **Lôi Ấn:** dính 2 đoạn Lôi Tốc thì tê liệt 0.5s | **Mài Thương:** địch cách thương cắm 2 đv bị −10% giáp |
| **9** | **Thất Thương:** thêm 1 thương; nhặt thương hồi 1s cho Thu Thương | **Dư Chấn:** đường Lôi Tốc để điện 1.5s, chậm 40% | **Thu Hồi Khẩn:** dưới 30% máu, S2 dịch tới thương xa nhất |
| **12** | **Vạn Thương Quy Tông:** thêm 1 thương; Thu Thương về tới người thì phóng tiếp một vòng quanh 4 đv, 60% sát thương | **Lôi Thần:** Lôi Tốc đi qua tối đa 5 thương, mỗi địch tối đa 3 đoạn | **Trời Phạt:** S4 kết liễu thì mọi thương về người và hồi mọi chiêu |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Số thương | 5 thương xòe quạt sau lưng, vơi từng cây | | Hết thương: lưng trống, tay không |
| S1 chạm | Đường sét mờ nối các thương 0.35s | Người thành tia gấp khúc | Khựng ở mỗi góc, vết cháy gấp khúc |
| S1 giữ | Ngả người, tay kéo ra sau | Thương vàng vút đi | Xuyên qua, cắm rung sau lưng địch |
| S2 | Nhún | Vệt điện, mũi thương đâm tới | Thương ở lại, người lướt qua |
| S3 | Ném thẳng lên trời, vòng vàng hiện | Bóng thương to dần trong vòng | Thương cắm "ẦM", sét lan theo vòng |
| P | Mở tay, mọi thương rung, đường bay sáng 0.25s | Thương nhổ khỏi đất bay ngược "vút vút" | Xòe lại thành quạt sau lưng |
| S4 | Nhảy, sân tối, mây cuộn | Một cột sét vàng | Trắng màn, sàn nứt |

**🤖 Tự chơi** — Luôn **giữ lại 1 thương** cho S3 hoặc S2, trừ khi đủ giết. Cắm thương sao cho **địch nằm giữa thương và mình**. Chuỗi chính: S3 choáng → S2 đâm → giữ S1 ném ra sau lưng địch → P thu về xuyên người địch → chạm S1 nếu còn thương cắm. Lôi Tốc trước rồi mới Thu Thương, vì thu xong thì không còn gì để lao tới. Bị dí: chạm S1 tới thương ở xa. Thương trên người còn 0–1 và P sẵn sàng: P ngay khi đường bay cắt qua địch. S4 khi địch vừa dùng chiêu lướt. Cấm: P khi không thương nào bay qua địch mà trên người còn từ 3 thương.
**👁 Gặp Lôi Minh** — **Đếm thương trên lưng.** Hết thương và P vừa dùng: 8s tới Lôi Minh chỉ còn đánh thường, lao vào. Thương cắm sau lưng bạn nghĩa là sắp bị xuyên: **đừng đứng trên đường nối giữa thương và Lôi Minh**. Thương rung 0.25s: bước ngang. Đứng cạnh thương cắm để Lôi Minh khó nhặt. Vòng S3: ra khỏi 2 đv trong 0.5s. Vòng S4: chạy đều, đổi hướng ở 0.4s cuối.

---

## 5. RANNATA — Thợ đặt ray
*Đừng đứng trên đường ray.*

| Ô | Chiêu | Hồi · Than | Tác dụng |
|---|---|---|---|
| NT | **Trên Ray** | — | Than hồi 6/giây. Đi trên ray của mình: +20% tốc chạy, +15 giáp. **Đòn Phép:** Đòn kế sau chiêu (mỗi 2s): 25 +5/cấp +40% SMPT; địch đứng trên ray ×1.3 |
| S1 | **Đặt Ray** | 5→3.5 · 15 | Kẻ 1 đoạn ray 4 đv từ chỗ mình (hoặc nối tiếp ray cũ), 14s, tối đa 4 đoạn. Địch đứng trên ray chậm 15% |
| S2 | **Gọi Tàu** | 9→7 · 30 | Đèn pha báo 0.4s, tàu chạy hết tuyến: 80→220 +65% SMPT +15% mỗi đoạn, **đẩy 2.5 đv** ra ngang ray. Không có ray: xe goòng 4 đv, 60% |
| S3 | **Bẻ Ghi** | 12→9 · 25 | Đang có tàu: tàu rời ray lao thẳng vào địch 5 đv. Không có tàu: ném cờ lê, 60→180 +45% SMPT, trói 0.8s |
| S4 | **Tàu Siêu Tốc** | 100/85/70 · 60 | Báo 0.9s, tàu rộng 2.5 đv xuyên sân: 550/825/1100 +165% SMPT, **đẩy 4.5 đv** |
| P | **Lên Tàu** | 16 | Nhảy lên tàu đang chạy: không thể bị đẩy, giảm 40% sát thương, xuống bất cứ đâu |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Ray Dài:** mỗi đoạn 5 đv | **Than Tốt:** hồi 9 mỗi giây | **Thép Tốt:** ray 20s |
| **6** | **Ray Điện:** đứng trên ray 15 +3/cấp mỗi giây | **Ga Tàu:** cờ lê trúng kẻ trên ray trói 1.3s | **Tốc Hành:** tàu báo 0.25s, nhanh hơn 30% |
| **9** | **Hai Đoàn:** S2 chạy thêm tàu ngược chiều 45% | **Tàu Bọc Thép:** P có khiên 15% máu | **Tuyến Vòng:** ray khép kín thì tàu chạy 2 vòng, vòng sau 50% |
| **12** | **Mạng Lưới:** 7 đoạn | **Trật Bánh:** cuối tuyến tàu nổ 2.5 đv, 120 +50% SMPT | **Đêm Trên Tàu:** S4 kéo theo 2 toa, mỗi toa 25% |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Búa đinh | Ném đinh ray | Tia lửa |
| S1 | Vung búa | Tà vẹt lật ra từng thanh | |
| S2 | Thổi còi | **Đèn pha chiếu trước**, tàu hơi nước | Địch bị hất ngang, còi hụ |
| S3 | Đạp cần ghi | Tàu nghiêng rời ray | Khói |
| S4 | Đồng hồ ga điểm | Tàu khổng lồ | Khựng cực mạnh, toa chạy qua lấp cả màn |

**🤖 Tự chơi** — Đặt ray **song song với mép vực hoặc tường**, cách 2–3 đv, vì tàu đẩy ngang ray. Chuỗi: 2–3 đoạn → S3 cờ lê trói địch trên ray → S2. S4 khi địch bị trói. P để thoát. Cấm: S2 khi địch không ở gần tuyến và không có S3 để bẻ ghi.
**👁 Gặp Rannata** — Không đứng yên trên ray; đèn pha sáng thì bước **về phía giữa sân**, đừng về phía vực. Dí sát ngay từ đầu, trước đoạn thứ ba.

---

## 6. JULY — Người gọi đàn
*Một tiếng tù và. Một giây im lặng. Rồi mặt đất rung.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Lối Mòn** | — | Nơi đàn chạy qua để bụi 2.5s: địch chậm 20%, July +20% tốc chạy. **Đòn Phép:** mỗi đòn thường thêm 6 +1/cấp +12% SMPT. Địch đứng trong bụi Lối Mòn: ×2 |
| S1 | **Sơn Dương** | 6→4 · 40 | Một con lao từ July 9 đv: 70→200 +55% SMPT, **đẩy 1 đv** |
| S2 | **Tù Và Gọi Đàn** | 12→9 · 60 | Báo 1s, 8 đường xuyên sân, 3 đường đi qua địch: mỗi con 55→155 +40% SMPT, con sau 50%, **đẩy 1 đv** |
| S3 | **Đàn Hộ Vệ** | 14→10 · 50 | 4 con chạy từ July ra bốn phía 4 đv: 60→180 +40% SMPT, **đẩy 2 đv** |
| S4 | **Đại Di Cư** | 100/85/70 · 100 | Chọn một hướng, báo 1.2s: cả đàn quét dải rộng 6 đv qua toàn sân 2s: tổng 480/720/960 +155% SMPT, **đẩy 3.5 đv** theo hướng chạy |
| P | **Cưỡi Đầu Đàn** | 16 | Cưỡi 6 đv, không thể bị cản phá |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Đầu Đàn:** con S1 to hơn, choáng 0.4s | **Tiếng Vọng:** 3 đòn thường gọi 1 con nhỏ, 35% | **Chăn Thả:** +8% tốc chạy |
| **6** | **Hội Tụ:** S2 5 đường qua địch | **Bụi Mù:** Lối Mòn chậm 35% | **Vòng Vây:** S3 đàn chạy ra rồi chạy về |
| **9** | **Gọi Sớm:** S1 trúng giảm 1.5s hồi S2 | **Sừng Cứng:** đập tường vì đàn mất thêm 5% máu tối đa | **Da Dày:** cưỡi có khiên 12% máu |
| **12** | **Nhịp Chạy:** S2, S4 báo nhanh hơn 35% | **Lượt Về:** S4 quét ngược lại 45% | **Đàn Hoang:** S2 12 đường |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | Huýt sáo | Sơn dương cúi sừng | "Cộc", bụi |
| S2 | Thổi tù và, sóng âm | Vết móng đỏ hiện từng đường | Đàn băng qua lệch nhịp 0.1s |
| S3 | Gõ gậy | Bốn con bung ra | Vòng bụi |
| S4 | Tù và dài, mặt sàn rung, chim bay | Cả đàn lấp ngang màn hình | Địch bị cuốn theo |
| P | Túm sừng | Nhảy lên lưng | |

**🤖 Tự chơi** — Cự ly 5–6 đv. S2 ngay sau khi địch hết chiêu lướt. S1 bắn khi địch đang né đường S2. **S4 chọn hướng đẩy ra vực hoặc tường gần nhất.** S3 chỉ khi bị áp sát. Cấm: S4 theo hướng đẩy địch vào giữa sân.
**👁 Gặp July** — Nhìn vết móng, đứng vào **khoảng trống**. S4: chạy vuông góc với hướng đàn, hoặc lùi sao cho sau lưng là **tường**, không phải vực. Áp sát sau khi S3 dùng rồi.
