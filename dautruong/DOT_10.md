# ĐỢT 10 — Sniper, Aurum, Classic, Helsa, Gorm, Regina

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: xạ thủ, sát thủ, đấu sĩ dùng 320 +40; pháp sư dùng 400 +48.
> Mọi con số là khởi điểm, chưa đấu thử.
> Ba tướng cuối là tướng mới hoàn toàn.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Sniper** | Xạ Thủ VL | 1350 +155 | 62 +3.5 | 23 +3.6 | 30 +1.3 | 0.55 +1.5% | 3.3 | 6.8 | Mana | `#7a8a5a` |
| **Aurum** | Pháp Sư Cấu Rỉa | 1420 +162 | 53 +2.9 | 25 +3.7 | 31 +1.6 | 0.66 +1.8% | 3.4 | 5.2 | Mana | `#e6b84a` |
| **Classic** | Đấu Sĩ VL | 1520 +170 | 61 +3.4 | 31 +3.9 | 32 +1.8 | 0.70 +2.5% | 3.5 | 1.7 | Mana | `#f0f0f0` |
| **Helsa** | Xạ Thủ PT | 1360 +156 | 52 +2.7 | 24 +3.6 | 30 +1.5 | 0.67 +2.5% | 3.4 | 5.8 | Mana | `#a0305a` |
| **Gorm** | Đấu Sĩ PT | 1550 +170 | 55 +2.9 | 31 +3.8 | 32 +1.8 | 0.65 +2% | 3.4 | 1.8 | Mana | `#8a3f7a` |
| **Regina** | SP Tank | 1600 +180 | 62 +3.2 | 36 +4.2 | 33 +2.0 | 0.62 +1.5% | 3.4 | 2.0 | Mana | `#c83c50` |

---

## 1. SNIPER — Xạ thủ bám tường
*Tự xây chỗ nấp, rồi bắn xuyên qua nó.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Bám Tường** | — | Đứng sát tường, cột hoặc Dấu Cộng 0.4s thì **bám**: +20% sát thương, +1.5 tầm, 40% Kháng Đẩy. Di chuyển là mất |
| S1 | **Phát Xuyên** | 8→6 · 50 | Ngắm 0.8s, tia đỏ, khóa 0.3s cuối (tia hóa trắng). Đường 14 đv **xuyên mọi thứ**, kể cả tường và khiên: 100→280 +105% SMVL. Bị choáng hoặc đẩy thì mất phát, hoàn nửa hồi |
| S2 | **Dấu Cộng** | 18→14 · 60 | Dựng hai bức tường chữ thập, mỗi cánh 2 đv, 6s, tâm trong 5 đv: **tường thật**, chặn địch và đạn địch; đạn thường của Sniper xuyên qua |
| S3 | **Giật Súng** | 13→10 · 40 | Bắn sát: nón 2.5 đv 60→180 +50% SMVL, **đẩy 1.5 đv**, Sniper bật lùi 4 đv |
| S4 | **Phát Bắn Định Mệnh** | 110/95/80 · 100 | Ngắm 1.5s, sân tối: 450/650/850 +150% SMVL xuyên cả sân, **đẩy 3 đv** |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Ngắm Nhanh:** S1 ngắm 0.5s, −12% sát thương | **Đạn Nổ:** S1 nổ thêm 1.5 đv 30% | **Chỗ Quen:** bám chỉ cần 0.15s |
| **6** | **Đạn Ghim:** S1 **đẩy 2 đv** | **Tường Gai:** chạm Dấu Cộng nhận 40 +8/cấp (mỗi 1s) | **Đổi Ổ Bắn:** S3 bật tới điểm bám gần nhất trong 6 đv |
| **9** | **Đạn Kép:** mỗi S1 thứ 3 bắn thêm viên 50% | **Tường Dày:** Dấu Cộng 9s | **Ngụy Trang:** bám 1.5s thì tàng hình tới khi bắn |
| **12** | **Dấu Cộng Xoay:** chữ thập quay chậm, **đẩy 1 đv** kẻ bị quét | **Săn Đầu:** S1 trúng ở trên 9 đv +25% | **Không Trượt:** S4 trượt hoàn 50% hồi |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Bám | Tựa lưng, chân đạp tường, súng kê lên | | |
| S1 | Tia đỏ mảnh, ống ngắm lóe, tia trắng | Một vệt thẳng xuyên hết sân | Lỗ tròn trên mọi thứ nó đi qua |
| S2 | Ném hộp | Bê tông sọc vàng đen bật lên | |
| S3 | Kẹp nách | Nổ, bật lùi | Khói |
| S4 | Sân tối, tiếng tim đập, chỉ còn tia ngắm | Im lặng 0.1s rồi nổ | Khựng cực mạnh, vỏ đạn rơi |

**🤖 Tự chơi** — Luôn tìm chỗ bám **xa địch nhất nhưng còn thấy đường đạn**. S2 đặt giữa mình và địch, hoặc trước mặt kẻ đang lao tới. S1 khi địch bị vướng tường, đang niệm, hoặc đi thẳng. S3 khi bị áp dưới 2.5 đv. S4 khi địch bị chậm hoặc kẹt góc chữ thập. Cấm: ngắm khi địch cách dưới 4 đv; bám tường sát mép vực.
**👁 Gặp Sniper** — **Cột không che được Phát Xuyên.** Nhìn tia: đỏ thì cứ đi, **vừa hóa trắng thì đổi hướng**. Lao vào lúc hắn đang ngắm; một cú choáng hoặc đẩy là hắn mất phát.

---

## 2. AURUM — Giả kim sư
*Lưu huỳnh, thủy ngân, muối. Hai viên, một công thức.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Ba Nguyên Chất** | — | Giữ 2 ô nguyên chất, địch thấy được. S1 lấy 🔥, S2 lấy 💧, S3 lấy 🧂. Đủ 2 ô: đòn thường kế thành **bình pha** ném 6 đv. **Đòn Phép:** các đòn thường khác thêm 5 +1/cấp +10% SMPT |
| S1 | **Lưu Huỳnh** 🔥 | 5→3.5 · 35 | Tia lửa 6 đv: 55→155 +40% SMPT |
| S2 | **Thủy Ngân** 💧 | 8→6 · 40 | Lướt 2.5 đv, để vệt bạc 2s chậm 30%, 40→120 +25% SMPT |
| S3 | **Muối** 🧂 | 9→7 · 40 | Vỏ muối: khiên 60→180 +30% SMPT 2s |
| S4 | **Đá Triết Gia** | 100/85/70 · 100 | Báo 0.6s, 7 đv: địch **hóa tượng vàng** 1.2/1.4/1.6s, nhận thêm 25% sát thương, 250/375/500 +80% SMPT. Lấp đầy 2 ô bằng nguyên chất tự chọn |

| Công thức | Bình | Tác dụng *(cơ bản 60 +12/cấp +45% SMPT)* |
|---|---|---|
| 🔥🔥 | **Lửa** | 2 đv, ×1.2, thiêu 3s |
| 💧💧 | **Thủy Ngân** | Vũng 2.5 đv 3s, chậm 40%, ×0.8 |
| 🧂🧂 | **Hóa Đá** | ×0.8, trói 0.8s; mọc khối đá làm vật cản 4s |
| 🔥🧂 | **Thuốc Nổ** | 2.5 đv, ×1.3, **đẩy 2.5 đv** |
| 🔥💧 | **Axit** | ×1, xóa khiên, −20% giáp và kháng phép 4s |
| 💧🧂 | **Hồi Phục** | Tự uống: hồi 70 +14/cấp +40% SMPT, +15 giáp 3s |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Ăn Mòn:** đòn thường −6% giáp 3s, dồn 3 lần | **Tay Nhanh:** bình bay nhanh hơn 40% | **Lọ Lớn:** vùng bình +25% |
| **6** | **Hóa Vàng:** bình trúng công trình hoặc vật triệu hồi thì gấp ba sát thương, hồi 3% máu | **Xúc Tác:** 25% lấy 2 viên cùng lúc | **Dự Phòng:** dưới 35% máu tự uống Hồi Phục (mỗi 25s) |
| **9** | **Lò Luyện:** đứng yên 1s thì bình kế +30% | **Axit Đậm:** Axit −30% | **Thuốc Nổ Mạnh:** đập tường vì Thuốc Nổ choáng thêm 0.6s |
| **12** | **Tam Nguyên:** 3 ô, bình gộp 2 công thức, mỗi phần 70% | **Trường Sinh:** đòn chí tử thì hóa vàng 2s, còn 20% máu (1 lần mỗi trận) | **Vàng Ròng:** mỗi hiệp có từ 5 bình trúng: +200 vàng |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1–S3 | Rút ống nghiệm | Viên ngọc cam, bạc, trắng bay lên quay trên vai | |
| Pha | Hai viên nhập vào bình, sủi bọt 0.2s | Bình cong, **màu theo công thức** | Vỡ, mỗi loại một hình nổ |
| S4 | Lấy viên đá đỏ, vòng luyện kim hiện | Đá bay | Địch hóa vàng từ chân lên, đứng nguyên dáng; hết giờ vỏ vàng nứt |

**🤖 Tự chơi** — Quyết định **công thức trước**, rồi mới bấm chiêu: địch có khiên → Axit; địch gần tường hoặc vực → Thuốc Nổ; bị áp sát → Thủy Ngân hoặc Hóa Đá; dưới 45% máu → Hồi Phục; còn lại → Lửa. S4 → Axit → Lửa là chuỗi kết. Cấm: bấm chiêu khi đủ 2 ô mà chưa ném bình.
**👁 Gặp Aurum** — Nhìn **hai viên trên vai** để biết bình kế: 🔥🧂 thì tránh xa tường và vực, 💧🧂 thì dồn sát thương ngay. Bình bay cong, bước ngang là né được.

---

## 3. CLASSIC — Quả bóng đầu tiên
*Không có gì đặc biệt. Chỉ là đánh càng lâu càng đau. Tướng dễ nhất, dành cho người mới.*

Tạo hình: võ sĩ mặc đồ trắng trơn, mặt nạ tròn có hai chấm mắt, để nhớ tới quả bóng Classic trong BG.

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Càng Chạm Càng Đau** | — | Mỗi đòn hoặc chiêu trúng: +1.5% sát thương, tối đa 20 tầng (+30%). 6s không trúng thì mất 5 tầng mỗi giây |
| S1 | **Đấm Thẳng** | 6→4 · 35 | 3 đv: 70→200 +70% SMVL, tính 2 tầng |
| S2 | **Lăn Bóng** | 11→8 · 45 | Cuộn tròn lăn 5 đv: 60→180 +55% SMVL, **đẩy 1.5 đv**. Chạm tường: **nảy ngược lại** một lượt |
| S3 | **Phồng Lên** | 14→10 · 45 | 1.5s giảm 35% sát thương, không bị đẩy; hết giờ bật ra 2.5 đv, **đẩy 1.5 đv** |
| S4 | **Cú Chạm Cuối** | 90/75/60 · 100 | Lao 6 đv: 275/400/525 +100% SMVL, +2.5% mỗi tầng, choáng 0.7s |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Nhớ Đòn:** tầng giữ 9s | **Chắc Nịch:** +200 máu | **Nhanh Nhẹn:** +8% tốc chạy |
| **6** | **Nảy Mãi:** S2 nảy tới 3 lượt | **Đấm Đôi:** S1 hai cú, cú sau 40% | **Đàn Hồi:** S3 phản 25% sát thương |
| **9** | **Không Trần:** tối đa 30 tầng | **Lấy Sức:** đủ 20 tầng hút máu 10% | **Bóng Thép:** S2 choáng 0.5s |
| **12** | **Huyền Thoại:** S4 không làm mất nhịp, hoàn 50% hồi nếu đủ tầng | **Khởi Đầu Nóng:** bắt đầu hiệp với 10 tầng | **Bất Diệt:** dưới 20% máu nhận khiên 1% máu mỗi tầng (1 lần mỗi hiệp) |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S1 | Nắm tay tròn | Đấm, vòng khí trắng | Số tầng hiện to dần; từ 15 tầng viền chuyển đỏ |
| S2 | Cuộn lại | Lăn, tiếng "bộp" khi nảy | Địch bẹp rồi bật |
| S3 | Hít vào | Phồng như bóng | Xì hơi, đẩy ra |
| S4 | Kéo tay ra sau, thời gian chậm | Lao | Khựng dài theo số tầng |

**🤖 Tự chơi** — Đánh đều, không để quá 6s không trúng. Chuỗi: S2 vào → S1 → đánh thường → S3 khi bị xả chiêu → S4 khi từ 12 tầng, hoặc khi giết được. Cấm: S2 về phía vực khi không có địch chắn.
**👁 Gặp Classic** — Đánh ngắn rồi lùi, đừng để hắn có 20 tầng. Viền đỏ: giữ xa 6s.

---

## 4. HELSA — "Giết sạch ác quỷ!"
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

## 5. GORM — "Ăn... ăn... ăn nữa, nữa!"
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

## 6. REGINA — "Cờ chưa tàn đâu!"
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
| `DOT_10.md` | Sniper, Aurum, Classic, Helsa, Gorm, Regina |
