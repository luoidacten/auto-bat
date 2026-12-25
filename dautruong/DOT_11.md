# ĐỢT 11 — TƯỚNG MỚI: Helsa, Gorm, Regina

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: xạ thủ, sát thủ, đấu sĩ dùng 320 +40; pháp sư dùng 400 +48.
> Mọi con số là khởi điểm, chưa đấu thử.
> Ba tướng mới hoàn toàn, không có trong bản Legacy hay BG. Đợt này còn 3 chỗ trống.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Helsa** | Xạ Thủ PT | 1360 +156 | 52 +2.7 | 24 +3.6 | 30 +1.5 | 0.67 +2.5% | 3.4 | 5.8 | Mana | `#a0305a` |
| **Gorm** | Đấu Sĩ PT | 1550 +170 | 55 +2.9 | 31 +3.8 | 32 +1.8 | 0.65 +2% | 3.4 | 1.8 | Mana | `#8a3f7a` |
| **Regina** | SP Tank | 1600 +180 | 62 +3.2 | 36 +4.2 | 33 +2.0 | 0.62 +1.5% | 3.4 | 2.0 | Mana | `#c83c50` |

---

## 1. HELSA — "Giết sạch ác quỷ!"
*Nữ thợ săn ác ma dùng súng. Địch càng to, càng mất máu, phát bắn càng đau.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Thợ Săn Ác Ma** | — | Địch có máu tối đa cao hơn Helsa: +1% sát thương mỗi 100 máu chênh, tối đa 12%. **Đòn Phép:** mỗi đòn thường thêm 8 +1/cấp +15% SMPT, cộng 2% máu đã mất của mục tiêu (+0.8% mỗi 100 SMPT) |
| NT | **Săn Đêm** | 12 | Tự kích hoạt lần đầu ở giây 8 của hiệp, sau đó mỗi khi hồi xong; **bước ra khỏi bụi** thì kích hoạt sớm từ đầu hiệp. Tàng hình 1.5s, đòn kế trong 4s thêm 40 +6/cấp +30% SMPT và choáng 0.6s. Mỗi chiêu trúng giảm 2s hồi |
| S1 | **Dấu Tà Ma** | 10→8 · 50 | Ném ấn theo đường 8 đv: 60→180 +50% SMPT, chậm 25% 1.5s. Dấu 5s: địch nhận thêm 8→14% sát thương từ Helsa. Hết 5s dấu nổ, gây phép bằng **25%** sát thương Helsa đã gây trong lúc đó; địch dưới 50% máu thì **40%** |
| S2 | **Phán Quyết** | 12→9 · 55 | Bom 7 đv, nổ 1.8 đv: 70→210 +55% SMPT, giảm 15→25% giáp và kháng phép 4s. **Bị động:** sát thương của Helsa **kết liễu** kẻ còn dưới 4% máu, +1% mỗi 100 SMPT, tối đa 8% |
| S3 | **Nhào Lộn** | 10→7 · 40 | Lộn 3 đv. 3 đòn kế trong 5s, mỗi đòn thêm 15→35 +12% SMPT; đòn đầu **chắc chắn chí mạng**, Đòn Phép của nó cũng ×1.5. Lộn **về phía địch** thì tàng hình 1s |
| S4 | **Không Khoan Nhượng** | 100/85/70 · 100 | 8s: +15/22/30% tốc đánh. **S1** ném 3 ấn hình quạt, mỗi địch dính 1. **S2** nổ rộng 2.6 đv, ngưỡng kết liễu +2/3/4%. **S3** hồi còn 3s, hướng nào cũng tàng hình |
| P | **Vô Hình** | 24 | Tàng hình 2s, +20% tốc chạy. Bắn hoặc dùng chiêu thì lộ |

| Cấp | Nhánh 1 *(Phán quan)* | Nhánh 2 *(Bóng đêm)* | Nhánh 3 *(Tay súng)* |
|---|---|---|---|
| **3** | **Ấn Sâu:** Dấu Tà Ma chậm 40% | **Quen Bóng Tối:** ra khỏi tàng hình +25% tốc chạy 1.5s | **Đạn Bạc:** Đòn Phép thêm 0.8% máu đã mất |
| **6** | **Ấn Lây:** dấu nổ lan 2 đv, 50% sát thương | **Phục Kích:** đòn Săn Đêm giảm 15% kháng phép 4s | **Tay Nhanh:** Nhào Lộn cường hóa 4 đòn |
| **9** | **Bản Án:** Phán Quyết trúng kẻ có dấu thì câm lặng 0.7s | **Màn Sương:** P xóa làm chậm và trói | **Đuổi Cùng:** địch dưới 50% máu thì Helsa +20% tốc đánh |
| **12** | **Hành Quyết:** ngưỡng kết liễu tối đa 12% thay vì 8% | **Đêm Vô Tận:** Săn Đêm hồi 8s, chiêu trúng giảm 2.5s | **Hai Khẩu:** mỗi đòn bắn thêm viên phụ 30% sát thương, không kèm Đòn Phép |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Súng lục dài giơ thẳng tay | Chớp bạc, đạn kéo vệt đỏ rượu | Thánh giá nhỏ lóe; máu địch càng thấp càng to |
| Săn Đêm | Áo choàng khép, người tan thành dơi khói | Hiện ra đúng lúc bóp cò | Khựng mạnh, chữ thập bạc ghim ngực |
| S1 | Rút ấn giấy đỏ giữa hai ngón | Ấn xoay, vệt mực đỏ | Mặt quỷ hiện trên đầu, nứt dần; hết 5s vỡ toang |
| S2 | Rút chốt bằng răng | Bom bạc xoáy | Vòng chữ thập, giáp địch rơi mảnh |
| S3 | Hạ vai | Lộn, áo xòe tròn | Vỏ đạn văng, súng nạp giữa vòng lộn |
| S4 | Kéo khăn che mặt, mắt đỏ | Sân ngả đỏ rượu, trăng khuyết sau lưng | Mọi hiệu ứng thêm viền bạc |
| Kết liễu | | Phát súng im tiếng | Địch cháy thành tro bạc |

**🤖 Tự chơi** — Cự ly 5–5.8 đv. Chuỗi chính: S1 → S2 → S3 → 3 đòn thường, dồn hết **trong 5s có dấu**. Bị áp sát: P, hoặc S3 lộn **ngang**. Chỉ lộn về phía địch khi địch đã dùng chiêu khống chế, hoặc khi đủ giết. Đang tàng hình nhờ Săn Đêm thì đi vòng rồi mới bắn, đừng bắn ngay chỗ cũ. S4 khi địch dưới 70% máu và S1 đã sẵn sàng. Sàn có bụi: đứng gần bụi đầu hiệp. Cấm: S3 về phía mép vực; dùng P khi Săn Đêm còn dưới 2s.
**👁 Gặp Helsa** — Bị dán dấu thì **lùi và thủ 5s**, vì mọi thứ nhận trong lúc đó đều nổ lại. Giữ máu trên 50%: dưới mức đó Helsa đau hẳn lên. Thấy biến mất thì quét chiêu quanh thân. Mang khiên, đồ kháng phép; áp sát ngay khi Nhào Lộn vừa dùng.

---

## 2. GORM — "Ăn... ăn... ăn nữa, nữa!"
*Con quái vật bụng phệ. Trúng một chiêu là to thêm một chút, nuốt được bạn là nhổ bạn vào tường.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Đại Tội Phàm Ăn** | — | Mỗi chiêu trúng tướng: +15 +2/cấp máu tối đa tới hết hiệp, tối đa 15 lần, hồi luôn phần vừa tăng. Mỗi mạng hạ gục: +40 máu tối đa tới hết trận, tối đa 200. Càng ăn càng to, tối đa ×1.25 (dễ trúng đòn hơn). **Đòn Phép:** mỗi đòn thường thêm 8 +1.5/cấp +10% SMPT +0.8% máu tối đa của Gorm |
| NT | **Cơ Thể Bất Diệt** | — | Mỗi 1 SMPT cho 1.5 máu tối đa. 4s không nhận sát thương: mỗi giây hồi 1.5% máu tối đa, +0.6% mỗi 100 SMPT |
| S1 | **Dịch Nhầy** | 9→7 · 45 | Phun 7 đv theo hướng: 60→180 +45% SMPT. Trong 4s địch −15→25% giáp và kháng phép, −12% sát thương, −20% tốc đánh, mất 1% máu tối đa mỗi giây (phép). Gorm +20% tốc chạy 2s |
| S2 | **Nghiền Nát** | 13→10 · 55 | Nhảy tới điểm trong 5 đv, báo trước 0.5s, đáp 2 đv: 80→220 +55% SMPT +3% máu tối đa của Gorm, choáng 0.7→1s |
| S3 | **Hấp Thụ** | 17→13 · 60 | Há miệng 0.35s, nhận khiên 80→220 +4% máu tối đa 3s rồi lao 5 đv, **nuốt** mọi đạn, vật triệu hồi nhỏ và tướng đầu tiên đụng phải. Giữ tướng tối đa 1.2s. **Dùng lại:** phun theo hướng chọn, 70→210 +50% SMPT, **đẩy 3 đv** |
| S4 | **Ăn!** | 110/95/80 · 100 | Báo 0.5s, phóng đuôi 7 đv (cột chặn được). Trúng: kéo sát miệng rồi ngoạm 300/425/550 +80% SMPT +4% máu tối đa của Gorm. Sau cú ngoạm, địch dưới 10/13/16% máu bị **kết liễu**. Hạ gục thì hoàn 50% hồi |

**Luật nuốt**
- Tướng trong bụng không hành động được và không nhận sát thương từ ai. Khăn Thủy Ngân và Thanh Tẩy thoát ra ngay.
- Lúc ngậm người, Gorm chậm 30% và **không lại gần mép dưới 1.5 đv**. Hướng phun hiện mũi tên 0.3s cho cả hai thấy.
- Đang bay vì bị phun vẫn dùng được Tốc Biến và Neo Trọng Lực. Kháng Đẩy có tác dụng.
- Không nuốt được robot T-Zero, Oktava, tướng đang miễn khống chế. Trúng những thứ đó thì gây sát thương phun và dừng lại.
- Máu tối đa nhận từ SMPT không tính ngược lại vào Giáp Phù Văn.

| Cấp | Nhánh 1 *(Bụng to)* | Nhánh 2 *(Nhổ)* | Nhánh 3 *(Răng)* |
|---|---|---|---|
| **3** | **Háu Đói:** mỗi lần ăn +30% máu tối đa nhận được | **Nhầy Dính:** S1 để vũng 1.8 đv 2.5s, chậm 25% | **Răng Nhọn:** Đòn Phép +0.4% máu tối đa của Gorm |
| **6** | **Mỡ Dày:** đủ 8 lần ăn giảm 10% sát thương nhận | **Đạn Người:** kẻ bị phun trúng người khác thì cả hai choáng 0.6s; Solo: đập tường choáng thêm 0.3s | **Nhai:** kẻ trong bụng chịu thêm 60 +8/cấp |
| **9** | **Tiêu Hóa:** Cơ Thể Bất Diệt chỉ cần 2.5s | **Nhổ Trả:** mỗi viên đạn nuốt được +10% sát thương phun, tối đa 50% | **Mùi Máu:** +20% tốc chạy về phía địch dưới 40% máu |
| **12** | **Đáy Không Đáy:** không giới hạn số lần ăn; từ lần 16 chỉ còn 50% | **Địa Chấn:** S2 dùng được lần hai trong 3s, 50% sát thương, choáng 0.4s | **Đại Tiệc:** S4 trúng hồi 20% máu tối đa, ngưỡng kết liễu +4% |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Tay quờ, miệng nhai | Táp ngang | Vết răng tím |
| Ăn được | | Bụng phập phồng, ợ một tiếng | Cả người to lên một nấc |
| S1 | Cổ phồng, má căng | Cục nhầy tím xanh bay lúc lắc | Nhầy bám, giáp địch xỉn màu |
| S2 | Lùn xuống như lò xo | Bay lên, bóng đen dưới đất lớn dần | Bụng đập trước, sàn lún |
| S3 | Miệng mở tới bụng, gió hút vào | Lao, nuốt chửng | Bụng lộ hình địch đang đạp; phun ra kèm nước dãi |
| S4 | Đuôi có miệng thứ hai giương lên | Đuôi phóng, quấn | Màn hình khép như hàm răng, khựng cực mạnh |

**🤖 Tự chơi** — Muốn đánh **dài** và trúng nhiều chiêu. Chuỗi: S1 → chạy tới nhờ tốc độ → S2 choáng → S3 nuốt → phun. **Chọn hướng phun theo thứ tự:** vực trong 3 đv, tường trong 3 đv, vật nguy hiểm, cuối cùng là ra xa đồng đội địch. S4 khi địch dưới 40% máu, hoặc để kéo kẻ thả diều lại. Dưới 30% máu và địch hết chiêu: lùi 4s cho Cơ Thể Bất Diệt chạy. Cấm: S3 thẳng về phía vực khi địch chưa choáng; S4 khi có cột ở giữa.
**👁 Gặp Gorm** — Giết **sớm**, đừng để ăn đủ 15 lần. Mang giảm hồi máu và đánh rỉa đều để Gorm không được 4s yên. Thấy há miệng: bước **ngang**, đừng bắn đạn vào miệng. Đứng xa vực và tường quá 3 đv khi Hấp Thụ sẵn sàng. Đuôi giương lên: nấp cột.

---

## 3. REGINA — "Cờ chưa tàn đâu!"
*Nữ tướng giữ cờ. Còn cờ là còn người, còn người là chưa thua.*

| Ô | Chiêu | Hồi · Mana | Tác dụng *(có đồng minh)* | Solo |
|---|---|---|---|---|
| NT | **Liên Kết Sinh Mệnh** | — | Regina và đồng minh gần nhất trong 6 đv: +10 +1.2/cấp giáp và kháng phép | Regina nhận gấp rưỡi khi đứng trong 6 đv quanh Cờ Hiệu |
| NT | **Liên Kết Vĩnh Hằng** | — | Gắn với 1 đồng minh trong 12 đv: nhận thay 15% sát thương của họ, hồi máu bằng 12% sát thương họ gây ra | **Cờ Hiệu** (400 +60/cấp máu) nhận thay Regina 15% sát thương; Regina hồi bằng 12% sát thương **chính mình** gây ra |
| S1 | **Bảo Hộ** | 13→10 · 50 | Cả hai nhận khiên 80→200 +5% máu tối đa của Regina. Sau 2s hoặc khi vỡ: nổ 2.2 đv, 50→150 +50% giáp (phép), choáng 0.6→0.9s | Khiên cho Regina và cờ, **nổ ở hai nơi** |
| S2 | **Phục Sinh** | 14→11 · 60 | Cả hai hồi 12→20% máu đã mất, +25% tốc chạy 2s | Regina hồi 18→28% máu đã mất; cờ đầy máu lại |
| S3 | **Bảo Vệ** | 15→12 · 50 | Lướt tới đồng minh, tối đa 7 đv, **khiêu khích** địch trong 3 đv 3s. Trong 3s đó Regina giảm 25→37% sát thương nhận | Lướt tới cờ, hoặc tới địch trong 5 đv |
| S4 | **Bất Diệt** | 120/105/90 · 100 | 6s cho cả hai, +20/30/40 giáp và kháng phép. Máu về 0 thì **hồi sinh ngay** với 30% máu tối đa, mỗi người 1 lần. Hết 6s mà chưa ai phải hồi sinh: cả hai hồi 30% máu tối đa | Chỉ Regina, tác dụng như bên |
| P | **Gắn Kết** | 12 | **Chưa gắn:** chọn đồng minh trong 8 đv. **Đã gắn:** lao 4 đv, choáng 0.6s kẻ đầu tiên trước mặt | **Chưa có cờ:** cắm cờ trong 4 đv. **Có cờ:** lao như bên, cờ cách trên 8 đv thì bay theo |

**Luật**
- **Khiêu khích:** địch không dùng được chiêu và chỉ đánh thường được vào Regina. Vẫn tự đi lại, vẫn dùng được phép bổ trợ và trang bị kích hoạt. Ra xa Regina quá 6 đv thì hết. Kháng Hiệu Ứng rút ngắn; cùng một người 8s mới dính lại.
- Sát thương nhận thay là sát thương chuẩn đã tính giáp của người gốc. Nó không chuyển tiếp, không kích nội tại, và **không giết được Regina** (dừng ở 1 máu, phần dư trả về đồng minh).
- **Rớt vực không được Bất Diệt cứu.** Cả hai người chết cùng lúc thì ai cũng tự hồi sinh.
- Vào hiệp: Solo có sẵn Cờ Hiệu cạnh mình; Võ Đài đã gắn sẵn đồng đội. Cờ không bị đẩy; cờ vỡ thì P hồi lại từ đầu. Có đồng minh thì không có Cờ Hiệu, trừ nhánh 12. Đồng đội gục: cờ hiện ra, dùng cột Solo.

| Cấp | Nhánh 1 *(Lá chắn)* | Nhánh 2 *(Sợi dây)* | Nhánh 3 *(Quân Hậu)* |
|---|---|---|---|
| **3** | **Khiên Dày:** S1 +30% khiên | **Dây Bền:** nhận thay 22%, hồi 16% | **Khai Cuộc:** 8s đầu hiệp +15% tốc chạy và sát thương |
| **6** | **Nổ Lớn:** S1 nổ rộng 3 đv | **Cùng Nhịp:** Regina và đồng minh (Solo: Regina cạnh cờ) +15% tốc đánh | **Chiếu Tướng:** P **đẩy 1.5 đv** |
| **9** | **Thành Trì:** đang khiêu khích, phản 20% sát thương nhận | **Hồi Sức:** S2 xóa khống chế | **Bắt Quân:** kẻ bị choáng bởi Regina nhận +10% sát thương 3s |
| **12** | **Cờ Chưa Tàn:** hồi sinh nhờ S4 thì nổ 3 đv, choáng 0.8s | **Hai Ngọn Cờ:** Võ Đài có thêm Cờ Hiệu; Solo cắm được 2 cờ | **Phong Hậu:** S4 không cần kích hoạt lúc sống: đòn chí tử tự bật S4 nếu sẵn sàng, hồi sinh còn 18% máu |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Cán cờ kẹp nách | Đâm giáo, cờ quét theo | Ô vuông đỏ trắng vỡ |
| Gắn kết | Chống cán cờ | Sợi chỉ đỏ nối hai người, sáng khi truyền sát thương | |
| S1 | Đập cán xuống sàn | Bốn quân Xe trong suốt quây quanh | Quân cờ vỡ, sóng ô vuông |
| S2 | Phất cờ lên cao | Vải cờ trùm qua, sợi chỉ hóa vàng | Vết thương khép |
| S3 | Cờ cuộn lại | Lao thẳng một đường như quân Xe | Vua trắng nhỏ hiện trên đầu Regina, mắt địch đỏ |
| S4 | 0.4s, cắm cờ, gió nổi | Bàn cờ sáng mở dưới chân, vương miện hiện | Gục xuống, tay vẫn nắm cán cờ, **đứng dậy theo lá cờ** |

**🤖 Tự chơi** — **Solo:** đánh quanh cờ trong 4 đv, đặt cờ ở giữa sân, cách mép trên 5 đv. Chuỗi: P choáng → S1 → S3 khiêu khích trước khi khiên nổ. S3 khi địch **sắp xả chuỗi** là đáng nhất. S2 khi dưới 50% máu. S4 khi dưới 30% máu **hoặc** khi địch tung chiêu cuối đủ giết; không chờ dưới 10%. **Võ Đài:** gắn với người gây sát thương nhiều nhất, đứng trong 6 đv; S3 về ngay khi đồng đội bị áp sát. Cấm: đứng sát mép vực lúc có S4; gắn kết khi đồng đội lành mà mình dưới 25% máu, trừ khi có S4.
**👁 Gặp Regina** — S4 bật: **đẩy xuống vực**, hoặc dừng đánh và chạy đủ 6s; đừng đổ chiêu vào hai mạng. Solo: phá cờ trước nếu dưới 5 đòn. Khiên sắp hết 2s: lùi quá 2.2 đv. Bị khiêu khích: chạy ra quá 6 đv thay vì đứng đánh. Mang giảm hồi máu.

---

## Danh sách đủ 60 tướng
| File | Tướng |
|---|---|
| `6_TUONG_MAU.md` | Valerius, Ryoma, Vesper, Ignatius, Elara, Roxie |
| `DOT_2.md` | Theron, Florian, Gideon, Koda, Borg, Death |
| `DOT_3.md` | Boran, Wukong, Ariston, Ratok, Kazuki, Tsukiyo |
| `DOT_4.md` | Zero, Percy, Raven, Dr. Vector, Jack, Clint |
| `DOT_5.md` | Alice, Mirage, Luca, Dahlia, Joker, Kip |
| `DOT_6.md` | Lyra, Diệp Thanh Phong, Bạch Diệp, Dr. Caelus, Justus, Olivia |
| `DOT_7.md` | Aria & Oktava, Victoria, Chrono & Neo, Galo, Harika, Hakari |
| `DOT_8.md` | Mira, Seren, Rinne, Aurelia, Kurena, Mochi |
| `DOT_9.md` | Dracula, Batter, Tesla, Lôi Minh, Rannata, July |
| `DOT_10.md` | Sniper, Aurum, Classic |
| `DOT_11.md` | Helsa, Gorm, Regina |
