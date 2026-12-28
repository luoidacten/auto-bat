# ĐỢT 3 — NỘ, NỘI NĂNG VÀ SỨC NẶNG: Boran, Wukong, Ariston, Ratok, Kazuki, Tsukiyo

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Khiên và hồi máu ghi "+5% máu tối đa" là máu tối đa của **người nhận**.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: xạ thủ, sát thủ, đấu sĩ dùng 320 +40; pháp sư dùng 400 +48.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Boran** | Đấu Sĩ VL | 1550 +175 | 62 +3.4 | 32 +4.0 | 32 +1.8 | 0.70 +2.5% | 3.55 | 1.6 | Nộ 100 | `#8ad8ff` |
| **Wukong** | Đấu Sĩ VL | 1500 +170 | 60 +3.3 | 32 +3.9 | 32 +1.8 | 0.70 +2.5% | 3.55 | 2.0 | Côn Thức 100 | `#e0a030` |
| **Ariston** | SP Tank | 1500 +168 | 64 +3.4 | 35 +4.2 | 33 +2.0 | 0.60 +1.5% | 3.45 | 2.5 | Mana 320 +40 | `#e8c060` |
| **Ratok** | SP Tank | 1650 +185 | 62 +3.2 | 36 +4.2 | 33 +2.0 | 0.62 +2% | 3.5 | 1.8 | Mana 300 +40 | `#a0582a` |
| **Kazuki** | Đấu Sĩ VL | 1450 +165 | 60 +3.4 | 30 +3.8 | 31 +1.7 | 0.75 +3% | 3.55 | 1.6 | Ý Niệm 100 | `#9ad0ff` |
| **Tsukiyo** | Sát Thủ VL | 1450 +165 | 58 +3.2 | 29 +3.7 | 31 +1.6 | 0.72 +2.5% | 3.55 | 5.0 / 1.6 | Nội Năng 100 | `#6b6bd6` |

---

## 1. BORAN — Chiến binh băng cổ
*Hai rìu không rời tay. Càng chém càng điên, đủ nửa thanh Nộ thì hóa thú.*

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Huyết Mạch Băng Cổ** | — | Chém trúng +8 Nộ, bị đánh +4; 5s không đánh thì tụt. Mỗi 10 Nộ: +2.5% tốc đánh, +1% tốc chạy. Đủ 100: đòn thường thêm 10% chuẩn, hút máu 10%, và **thời gian bị khống chế giảm 70%** |
| S1 | **Song Rìu Phi Phao** | 12→9 | Ném 2 rìu 8 đv, mỗi rìu 45→125 +40% SMVL. Rìu 1 chậm 35% 1.5s; rìu 2 trúng cùng người choáng 0.7s. Bấm lại trong 2.5s: giật xích bay tới, đạp thêm 50% |
| S2 | **Cuồng Phong** | 11→8 | Xoay 2s vừa đi vừa chém 2.5 đv, 6 nhịp, mỗi nhịp 20→48 +18% SMVL |
| S3 | **Tuyết Lở** | 14→10 | Nhảy tới 6 đv sau 0.5s báo, vùng 2.5 đv: 80→220 +60% SMVL, hất tung 0.6s, để băng trơn chậm 30% 2.5s |
| S4 | **Băng Ma** | 90/75/60, tính từ lúc hết dạng | Cần 50 Nộ, tiêu hết. Gầm 3.5 đv 200/300/400 +80% SMVL, rồi **12s** hóa thú băng: **miễn mọi khống chế**, **miễn thương 30/40/50%** *(giảm từng đó sát thương nhận)*, **+20/25/30% tốc chạy**, **hút máu 100%** từ đánh thường và chiêu, hơi lạnh **chậm 30%** mọi địch trong 3.5 đv, +25/35/45% xuyên giáp, +300/550/800 máu, đánh thường quét cung và thêm 3% máu tối đa của địch |

**Luật chạy**
1. **Giảm 70% thời gian khống chế** xét lúc trúng: đủ 100 Nộ thì choáng 1s còn 0.3s. Tụt xuống dưới 100 thì hết. Không giảm quãng đẩy, không áp dụng cho làm chậm.
2. **Miễn mọi khống chế** của Băng Ma: choáng, trói, câm lặng, sợ, làm chậm. **Vẫn bị đẩy, bị kéo và vẫn chết nếu rớt vực.**
3. **Hút máu 100%** tính trên sát thương thật sự gây ra sau giáp, lên tướng; lên vật triệu hồi chỉ 30%. Quét trúng nhiều người: người đầu 100%, từ người thứ hai 30%. Giảm hồi máu của địch có tác dụng đầy đủ.
4. Trong dạng thú không tích Nộ. Hết dạng: Nộ về 0, mất phần máu cộng thêm, còn ít nhất 1.
5. Vùng hơi lạnh đi theo người, địch miễn làm chậm thì không bị.

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Rìu Cắt Gió:** rìu nhanh hơn 35% | **Tráng Kiện:** +200 máu | **Săn Mồi:** +15% tốc chạy về kẻ dưới 50% máu |
| **6** | **Lưỡi Rộng:** S2 rộng 3.3 đv | **Ghìm Chân:** S3 trúng cấm lướt 1.5s | **Dâng Trào:** chém trúng +14 Nộ |
| **9** | **Băng Khôi:** đu tới bằng S1 nhận khiên 12% máu | **Đồ Tể:** mỗi nhịp S2 trúng giảm 0.4s hồi S3 | **Khát Máu:** đủ 100 Nộ hút máu 20% |
| **12** | **Máy Xay:** S2 hồi nhanh hơn 40% | **Cổ Ma Bất Tử:** đang Băng Ma mà nhận đòn chí tử: bất tử 2.5s (1 lần mỗi hiệp) | **Ngàn Năm:** +25 giáp và kháng phép |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Hai rìu bắt chéo | Chém trái phải, vụn băng | Càng nhiều Nộ, vụn băng càng to và đỏ |
| S1 | Vung tay sau vai | Hai rìu xoay nối xích băng | Rìu cắm, băng nứt; bấm lại thì xích căng, Boran bay tới |
| S2 | Hít sâu | Bão tuyết xoắn quanh thân | Tia băng văng theo nhịp |
| S3 | Gầm, hơi lạnh | Nhảy, bóng lớn trên sàn | Vòng gai băng trồi |
| S4 | 0.5s, lông băng mọc, sừng nhú | To ×1.3, mắt xanh sáng, vòng hơi lạnh quanh chân | Mỗi bước in dấu băng, đòn trúng kéo sợi băng đỏ về miệng |

**🤖 Tự chơi** — Luôn muốn đứng 1–1.6 đv. Chuỗi: S1 rìu trúng → giật xích → S2 → S3 khi địch lùi. S4 khi đủ 50 Nộ **và** địch còn trên 30% máu, hoặc sắp ăn khống chế. Đang đủ Nộ mà địch chạy thì đuổi ngay, đừng để tụt. Cấm: S3 vào chỗ trống chỉ để di chuyển.
**👁 Gặp Boran** — Thả diều 5s là hắn mất đà. Bước ngang tránh rìu thứ hai. Dạng thú **12s**, hút máu 100%: chạy, đừng đứng đổi đòn, đừng ném choáng; giữ chiêu đẩy và giảm hồi máu. Đủ 100 Nộ thì choáng gần như vô dụng.

---

## 2. WUKONG — Hầu vương
*Tích Côn Thức, chiêu nào cũng có bản mạnh hơn. Hai Khí Ấn là hóa đá.*

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Côn Thức Vũ** | — | +6 khi đánh trúng, +4 khi bị đánh, +8 khi chiêu trúng. Đủ 50: chiêu kế **cường hóa** (tiêu 50) và gắn 1 Khí Ấn (tối đa 2, 5s) |
| S1 | **Toàn Phong Côn** | 7→5 | Xoay 0.5s, 2.3 đv, gạt đạn nhỏ: 70→190 +60% SMVL. Cường hóa: hút địch vào |
| S2 | **Trực Thích** | 9→7 | Thúc 4 đv: 70→190 +60% SMVL, **đẩy 2 đv**. Cường hóa: dài 7 đv, xuyên |
| S3 | **Kình Thiên Trụ** | 14→10 | Bật lên 0.8s không thể bị chọn, chọn điểm đáp trong 5 đv (lộ 0.3s trước): 80→220 +60% SMVL, hất tung 0.6s. Cường hóa: rộng gấp rưỡi |
| S4 | **Đại Thánh Hàng Thế** | 100/85/70 | Sóng 3.5 đv: 350/500/650 +120% SMVL, **đẩy 2.5 đv**. Rồi 7s không thể cản phá, +25% tốc chạy, +20% sát thương, mọi chiêu tự cường hóa |
| P | **Định Thân Thuật** | 10 | Mục tiêu trong 5 đv có 2 Khí Ấn: hóa đá 1.3s |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Nhập Môn:** đánh trúng +9 | **Khỉ Đột:** S3 đáp xa hơn 25% | **Sải Côn:** S1, S2 +20% tầm |
| **6** | **Cản Đạn:** S1 phá mọi đạn trong 3 đv | **Rung Chấn:** S3 để vùng chậm 40% 3s | **Thúc Gãy Xương:** S2 làm đập tường choáng thêm 0.6s |
| **9** | **Hoành Tảo:** S2 trúng, dùng lại để trượt tới hất tung 0.4s | **Kim Cang:** S1 chặn 1 đòn bất kỳ | **Côn Khí:** đủ 100 hồi S1–S3 (mỗi 20s) |
| **12** | **Phân Thân:** S3 để lại phân thân xoay côn 1.5s | **Kim Bổng:** S4 thêm côn khổng lồ 8×3 đv, choáng 0.8s | **Bất Hoại:** trong S4 giảm 25% sát thương |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Côn vắt vai | Hai đầu côn thay nhau | Tia vàng, chữ Hán mờ |
| S1 | Gãi đầu, cười | Côn thành đĩa tròn vàng | Đạn bật tung |
| S2 | Rút côn dài ra | Côn vươn 4–7 đv | Vết lõm tròn trên giáp |
| S3 | Chống côn, côn dài vút | Ngồi trên đầu côn, tay che mắt nhìn | Bổ xuống, sàn vỡ hình sao |
| S4 | 0.4s, mây vàng, mũ lông | Bóng Đại Thánh khổng lồ | Sóng vàng tròn |
| P | Kết ấn | Hai ấn ghép lại | Địch hóa đá xám, nứt dần rồi vỡ |

**🤖 Tự chơi** — Cự ly 1.6–2.3 đv. Giữ 50 Côn Thức cho chiêu gắn ấn; được 1 ấn thì tìm ấn thứ hai trong 5s. Chuỗi: S2 cường hóa → S1 cường hóa → P hóa đá → đánh thường → S3. S3 cũng là chiêu né. Cấm: P khi địch đang bị choáng sẵn.
**👁 Gặp Wukong** — Có **1 Khí Ấn** thì chạy cho hết 5s. Hắn đang trên cột: đi liên tục, đổi hướng khi thấy điểm đáp. Đừng ném đạn nhỏ lúc hắn xoay côn.

---

## 3. ARISTON — Phán quan đại đao
*Đánh Ariston càng nhiều, cái chết càng gần.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Đức Tin** | — | Nhận sát thương +4 Đức Tin (+10 nếu đòn trên 8% máu). Mỗi 20: +4% sát thương, +5 giáp và kháng phép. Tụt sau 6s yên |
| S1 | **Thiết Trảm** | 9→7 · 45 | Quét 160° 3.2 đv: 70→190 +65% SMVL, chậm 30%. Bấm lại trong 2s: nhảy 4 đv bổ đao, 60→180 +50% SMVL, choáng 0.7s |
| S2 | **Thế Thủ Thánh Quan** | 14→10 · 50 | 1.75s giảm 55% sát thương, không bị đẩy; mỗi đòn trúng +8 Đức Tin; kẻ cận chiến đánh vào bị chậm 30% và nhận lại 15% |
| S3 | **Lời Nguyện Bất Diệt** | 12 · 30 | Bật tối đa 5s: hồi 2→3.8% máu tối đa mỗi giây, tốn 15 mana mỗi giây |
| S4 | **Đại Phán Quyết** | 60/50/40 | **Cần 100 Đức Tin**, tiêu hết. Khóa mục tiêu 5 đv, báo 0.6s, chém: 420/600/780 +140% SMVL, cộng chuẩn bằng **40/50/60%** sát thương nó đã gây lên Ariston trong 5s, phần cộng tối đa 25% máu tối đa của Ariston. Ariston hồi bằng phần cộng đó |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Kiên Cố:** mỗi 20 Đức Tin +7 giáp và kháng phép | **Nặng Trịch:** % tốc đánh thành % sát thương | **Tu Sĩ:** S3 tốn ít hơn 30% mana |
| **6** | **Chấn Động:** S1 phá khiên | **Phản Kích:** hết S2 quét ngược 25% sát thương đã chặn | **Lan Tỏa:** S3 hồi đồng minh 50% |
| **9** | **Xuyên Tường:** nhát nhảy S1 qua được cột | **Tẩy Trần:** S3 giải khống chế lúc bật | **Bất Tận:** Đức Tin không tụt |
| **12** | **Cuồng Tín:** S4 kết liễu kẻ dưới 10% máu | **Pháo Đài:** đang S3 nhận ít hơn 20% sát thương | **Thánh Khí:** +30 giáp và kháng phép |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Đao kéo lê | Cung vàng nặng | Bụi vàng |
| S1 | Vặn người | Quét rộng; bấm lại thì nhảy cao | Sàn nứt hình thập tự |
| S2 | Cắm đao | Cổng thánh mờ trước mặt | Mỗi đòn đỡ thêm một ngọn nến sáng (5 nến = 100) |
| S3 | Quỳ một gối | Cột sáng ấm | Vết nứt giáp liền lại |
| S4 | 0.6s, cán cân khổng lồ nghiêng về phía địch | Đao ánh sáng rơi thẳng | Trắng màn, tiếng búa tòa |

**🤖 Tự chơi** — Đứng 2–2.5 đv, **chấp nhận ăn đòn** khi trên 50% máu để lấy Đức Tin. S2 bật lúc địch xả chuỗi. Chuỗi: S1 quét → S1 nhảy → đánh thường. S4 dùng ngay khi đủ 100 nếu địch vừa gây nhiều sát thương trong 5s qua. S3 khi dưới 60%. Cấm: S2 khi địch đang lùi.
**👁 Gặp Ariston** — Đếm nến. Đủ 4 nến thì **ngừng đánh lẻ, lùi 6s** cho tụt, hoặc dồn giết hẳn. Không đánh vào cổng thánh. Đủ 5 nến: đứng ngoài 5 đv.

---

## 4. RATOK — Đao phủ móc sắt
*Móc trúng một lần là mất nửa thanh máu.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Thiết Phá** | 12 | Đòn thường kế: +4% máu tối đa mục tiêu, choáng 0.5s. Mỗi đòn trúng giảm 1s hồi. Có địch trong 4 đv: +12 giáp và kháng phép |
| S1 | **Móc Sắt** | 14→10 · 55 | Móc 8 đv: 60→180 +40% SMVL, giữ địch trong bán kính 8 đv 1s. Bấm lại: kéo về sát, chậm 30% |
| S2 | **Bộc Phá Húc** | 11→8 · 50 | Lao 3.5 đv: 70→190 +50% SMVL, choáng 0.5s, **đẩy 1.5 đv**. Địch đang bị móc: co xích bay tới, nổ 2.5 đv, choáng 0.9s, không đẩy |
| S3 | **Tử Xích** | 10→8 · 50 | Quay xích 3 đv: 60→180 +50% SMVL, kéo vào 1.5 đv, **ngắt chiêu** |
| S4 | **Tàn Phá Thế Giới** | 100/85/70 · 100 | Cắm neo vào điểm 9 đv, báo 0.75s, bay tới: vùng 3.5 đv 500/725/950 +140% SMVL, hất tung 1s |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Khí Áp:** đòn thường giảm 1.5s hồi S1 | **Gai Góc:** nội tại +18 giáp và kháng phép | **Thợ Săn:** +20% tốc chạy khi có địch bị móc |
| **6** | **Xích Nặng:** giữ 1.5s | **Dư Chấn:** S3 để vũng chậm 40% 2s | **Liên Hoàn:** Thiết Phá hồi 8s |
| **9** | **Khiên Bộc Phá:** bay theo xích nhận khiên 12% máu | **Thịt Dày:** +350 máu | **Đoạt Mệnh:** S1 kéo trúng hoàn 40% hồi |
| **12** | **Bắt Lẻ:** móc xa 10 đv, trúng cấm lướt 1.5s | **Mở Giao Tranh:** S4 báo 0.45s | **Bền Bỉ:** dưới 30% máu hồi 15% máu đã mất trong 4s (1 lần mỗi hiệp) |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Búa xích gõ sàn | Vung nặng | Thiết Phá: tia lửa cam to |
| S1 | 0.25s, quay móc bên hông, tiếng xích | Móc gỉ bay thẳng | "Phập", xích căng; kéo thì địch lê trên sàn |
| S2 | Chúi đầu | Húc vai | Vòng nổ rỉ sét |
| S3 | Giang tay | Xích thành vòng tròn | Địch bị cuốn vào |
| S4 | Quay neo tàu trên đầu | Neo cắm, Ratok bay theo như đạn | Hố lõm lớn, đá bay |

**🤖 Tự chơi** — Đứng 5–7.5 đv tìm đường móc **không có cột chắn**; tung S1 lúc địch vừa dùng xong chiêu di chuyển. Chuỗi: S1 → S2 bay theo → Thiết Phá → S3 → đánh thường. Muốn đẩy xuống vực: áp sát bằng đường khác rồi dùng S2 **không móc**. S3 giữ để ngắt chiêu tụ. S4 để nối tầm hoặc sau khi S1 trúng.
**👁 Gặp Ratok** — Luôn để **một cột giữa mình và hắn**. Nghe xích quay thì bước ngang. S1 hụt thì có 10s để đánh. Bị móc: dùng chiêu lướt hoặc khiên ngay trong 1s giữ xích.

---

## 5. KAZUKI — Song kiếm vô niệm
*Trái, phải, rồi quyết. Mỗi nhịp ra một thế khác.*

| Ô | Chiêu | Hồi · Ý Niệm | Tác dụng |
|---|---|---|---|
| NT | **Song Kiếm** | — | Đánh thường luân phiên tay trái 85% / tay phải 125%. Ý Niệm tự hồi 5/giây. Kiếm Ý (tối đa 5): +1 mỗi S3, +2 mỗi lần chiêu phụ thành công |
| S1 | **Tả Trảm** *(A)* | 4→3 · 10 | Nón 2.2 đv: 45→125 +40% SMVL, gạt đạn nhỏ |
| S2 | **Hữu Trảm** *(B)* | 6→4 · 15 | Cung 2.6 đv: 60→160 +55% SMVL |
| S3 | **Kiếm Thế Quyết** | 7→5 · 25 | Theo 2 nhịp trước: **AA** xoay tròn 2.8 đv · **AB** đâm 4.5 đv choáng 0.7s · **BA** chữ X giảm 40% hồi máu · **BB** lướt xuyên 4 đv. Đều 70→190 +60% SMVL. Đủ 5 Kiếm Ý: **Loạn Vũ** 5 nhát, tổng ×1.8, khóa 0.9s |
| S4 | **Vạn Cảnh Trảm Vực** | 90/75/60 | Lướt 6 đv, để vùng 3 đv trong 4s: tổng 300/450/600 +110% SMVL, cấm lướt trong vùng. **Tra kiếm:** hết 4s mọi vết chém nổ cùng lúc, 250/375/500 +80% SMVL |
| P | **Nghịch Trảm** | 14 | Thủ 0.6s. Đỡ trúng: chặn đòn, choáng 0.8s, lướt xuyên, 60 +10/cấp +40% SMVL, S3 hồi ngay. Hụt: khựng 0.4s |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Tĩnh Tâm:** hồi 7 Ý Niệm mỗi giây | **Kéo Dài Nhịp:** nhịp nhớ 3s thay vì 2s | **Kiếm Phong:** S1, S2 +20% tầm |
| **6** | **Phá Giáp:** AB phá khiên, −15% giáp 3s | **Huyết Trảm:** BA chảy máu 1.2% máu tối đa mỗi giây 3s | **Thấu Thị:** P hồi 10s |
| **9** | **Trảm Khí:** P thành công phóng chữ X 6 đv | **Quy Nhất:** sau S3 dùng lại để lướt chém thêm 50% | **Trảm Đạn:** S1, S2 chém tan đạn, mỗi viên hồi 8 Ý Niệm |
| **12** | **Iaido:** S3 không cần nhịp, luôn lướt xuyên 5 đv | **Đoạn Thời Không:** địch dưới 40% máu trong S4 choáng 0.8s (1 lần) | **Hợp Nhất:** mỗi S3 giảm 5s hồi S4 |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Hai kiếm buông | Trái mảnh trắng, phải dày xanh | Hai màu xen kẽ |
| S1 / S2 | 0.08s / 0.15s | Dưới chân hiện chữ A hoặc B | Vết cắt tương ứng |
| S3 | Hai chữ nhập lại lóe sáng | Mỗi thế một dáng riêng | Khựng vừa |
| S4 | 0.3s, mắt nhắm | Lướt, để lại lồng vết kiếm | Không khí nứt như kính |
| P | Kiếm bắt chéo | Tia lửa, quay chậm 0.15s | Vết chém nổ trễ sau lưng địch |

**🤖 Tự chơi** — Chọn nhịp theo cảnh: xa → BB; địch tụ chiêu → AB; đông → AA; địch hay hồi máu → BA. Không để nhịp quá 2s. Giữ 25 Ý Niệm cho S3. P chỉ bật khi **đã thấy địch vung tay**. S4 đặt khi địch hết chiêu thoát. Cấm: P liên tục khi địch đứng xa.
**👁 Gặp Kazuki** — Đánh **giả rồi dừng** để hắn thủ hụt, phạt trong 0.4s khựng. Nhìn hai chữ dưới chân để đoán thế: AB thì bước ngang, AA thì lùi. Hắn cạn Ý Niệm thì vào.

---

## 6. TSUKIYO — Nhẫn giả ba nhánh
*Bốn chiêu, mỗi chiêu ba nhẫn đạo. Ghép thế nào là việc của bạn.*

**Cách chọn:** trong pha chuẩn bị, chọn nhẫn đạo **riêng cho từng chiêu** S1, S2, S3, S4. Đổi lại được mỗi hiệp. Nút chiêu mang màu nhẫn đạo đang lắp: tím, đỏ, xanh. **Nội Năng:** 100, không dùng mana.

| Ô | Hồi · Nội Năng | 🔮 Kỹ Thuật *(phép)* | ⚔ Tất Sát *(vật lý)* | 🌪 Ẩn Thân *(cơ động)* |
|---|---|---|---|---|
| NT | — | **Thích Ứng:** địch xa ném phi tiêu, gần 2 đv song đao +20%. Nội Năng hồi 10/giây, đòn trúng +8, S1 và S2 trúng tướng +12. **Nhẫn Đạo:** xem bảng dưới | như bên | như bên |
| S1 | 8→6 · 35 | **Hỏa Cầu:** 7.5 đv, nổ 2.5 đv, 80→220 +60% SMPT, thiêu 3s | **Loạn Vũ Phi Tiêu:** 5s +60% tốc đánh, mỗi đòn thêm 2 phi tiêu 20→44 +8% SMVL; hết giờ xả một loạt phi tiêu tự tìm địch, 1 cây cho mỗi 2 cây đã ném, tối đa 8 | **Thuấn Trảm:** lướt 4.5 đv, 60→180 +60% SMVL, +35% tốc chạy 1.5s. Tích 3 lượt, mỗi lượt hồi 8→6s, tốn 25 |
| S2 | 11→8 · 40 | **Bẫy Trói:** lùi 3.5 đv, bẫy ở chỗ cũ trói 1.2s, 60→180 +50% SMPT | **Tam Trọng Trảm:** 3 đòn kế trong 5s: nhát 1 chậm 40%, nhát 2 xóa 150 +10/cấp khiên, nhát 3 chí mạng ×2 | **Song Nhận:** chữ X nón 3 đv, 50→150 +45% SMVL, **toàn bộ là chuẩn** |
| S3 | 15→11 · 40 | **Thế Thân:** trong 2s trúng đòn thì dời 6 đv tới chỗ an toàn, khúc gỗ ở lại nổ khói mù 1s | **Yên Mạc:** khói 3.5 đv 4s, địch trong khói bị mù, đứng trong thì tàng hình | **Phản Pháo:** thủ thế tối đa 1.5s. Đòn cận chiến đầu tiên: choáng kẻ đánh 0.8s. Đạn: chém ngược về kẻ bắn, giảm 60→80% sát thương |
| S4 | 90/75/60 | **Hắc Nguyệt:** báo 1.2s, vùng 5 đv trong 7 đv: 550/825/1100 +165% SMPT, choáng 1.2s, mù 2s | **Huyền Ảnh:** 6/7/8s +40% tốc chạy, mỗi đòn có hư ảnh chém thêm **60%** và chậm 30%; hạ gục thì dài thêm 4s | **Song Ảnh:** gọi 1/1/2 phân thân lao lên trước, 12s, **50% chỉ số**, tự dùng S1 đang lắp |

**Nhẫn Đạo: thưởng theo cách ghép**

| Ghép | Thưởng |
|---|---|
| **2 chiêu cùng 🔮** | Phi tiêu và nhát chém thêm 10 +2/cấp +20% SMPT |
| **2 chiêu cùng ⚔** | Mỗi 4s một đòn ném 3 phi tiêu hoặc chém 2 nhát, phần thêm 50% |
| **2 chiêu cùng 🌪** | Mỗi 12s né một đòn thường |
| **4 chiêu cùng màu** | Thưởng ở trên mạnh gấp đôi (🌪: còn 6s) |
| **Đủ 3 màu – Toàn Giác** | Dùng chiêu khác màu với chiêu ngay trước đó trong 3s: hoàn 15 Nội Năng, chiêu đó +12% sát thương |

Ghép 2-2 thì nhận cả hai thưởng. Đủ 3 màu thì có một cặp cùng màu, nhận cả thưởng cặp lẫn Toàn Giác.
**Mẫu ghép cho AI:** địch chậm: 🔮 S1, S2, S4 và 🌪 S3. Địch giòn: cả bốn ⚔. Địch bắn đạn: 🌪 S1, S3 và ⚔ S2, S4. Địch lao vào: 🔮 S2, S3, S4 và 🌪 S1.

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Tuôn Trào:** hồi 14 mỗi giây | **Ám Tiêu:** phi tiêu tầm 6 đv | **Nhẫn Bộ:** +8% tốc chạy |
| **6** | **Tâm Pháp:** S1 trúng hoàn 15 Nội Năng | **Hậu Thủ:** S3 kích hoạt xong, đòn kế +50% | **Lan Tỏa:** S1 rộng hoặc nhiều hơn 25% |
| **9** | **Thuấn Niệm:** S4 bung nhanh hơn 40% | **Phá Giáp:** S2 bỏ qua 30% giáp hoặc kháng phép | **Dư Âm:** S4 dài hoặc để lại vùng chậm 2s |
| **12** | **Vô Song:** có chiêu phụ (hồi 8s): đổi **một chiêu** chọn trước sang nhẫn đạo kế tiếp ngay giữa hiệp | **Huyền Thiết:** +12% sát thương mọi loại | **Bất Diệt:** S3 thành công hồi 8% máu |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Kết ấn chung | 0.1–0.15s, tay kết ấn, chữ nổi: tím / đỏ / xanh theo nhẫn đạo | | |
| Kỹ Thuật | Hít sâu, má phồng | Lửa hoặc rễ gỗ | Nổ tròn, khói gỗ |
| Tất Sát | Rút 6 phi tiêu | Mưa thép ánh đỏ | Tia nhỏ dồn dập |
| Ẩn Thân | Khăn che mặt kéo lên | Thành vệt gió xanh | Vết cắt chữ thập |
| S4 | Trăng đen / hai bóng / hai người | Sân tối 30% | Khựng cực mạnh |

**🤖 Tự chơi** — Ghép theo bảng mẫu. S1 hoặc S2 Kỹ Thuật thì giữ 5 đv: S2 bẫy → S1 → S4. Yên Mạc rồi mới Loạn Vũ, Tam Trọng Trảm. Thuấn Trảm lướt vào, **luôn giữ một lượt để ra**. Toàn Giác thì xen kẽ màu. Cấm: tiêu Nội Năng xuống dưới 40 khi S3 đã hồi.
**👁 Gặp Tsukiyo** — Nhìn **bốn chấm màu** dưới thanh máu để biết cách ghép ngay đầu hiệp. S1 tím: áp sát. S1 đỏ: giữ xa 5s. S3 xanh: đừng bắn đạn lớn khi Tsukiyo thủ thế. Khúc gỗ rơi ra thì quay lưng tìm người.
