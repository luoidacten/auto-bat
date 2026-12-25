# ĐỢT 2 — CẬN CHIẾN THUẦN: Theron, Florian, Gideon, Koda, Borg, Death

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Khiên và hồi máu ghi "+5% máu tối đa" là máu tối đa của **người nhận**.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: xạ thủ, sát thủ, đấu sĩ dùng 320 +40; pháp sư dùng 400 +48.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Theron** | Đấu Sĩ VL | 1500 +170 | 62 +3.3 | 32 +4.0 | 32 +1.8 | 0.68 +2% | 3.5 | 2.3 | Mana 300 +36 | `#e0c070` |
| **Florian** | Đấu Sĩ VL | 1450 +165 | 61 +3.4 | 30 +3.8 | 31 +1.7 | 0.72 +2.5% | 3.55 | 1.75 | Mana 300 +36 | `#e0e0ff` |
| **Gideon** | SP Tank | 1550 +175 | 68 +3.8 | 35 +4.2 | 32 +2.0 | 0.60 cố định | 3.4 | 2.7 | Mana 300 +40 | `#ffd24a` |
| **Koda** | Sát Thủ VL | 1500 +170 | 61 +3.4 | 30 +3.6 | 31 +1.6 | 0.75 +3% | 3.65 | 1.45 | Không dùng | `#c0563a` |
| **Borg** | Đấu Sĩ VL | 1600 +180 | 63 +3.5 | 33 +4.0 | 32 +2.0 | 0.68 +2.5% | 3.5 | 1.45 | Không dùng | `#ff7a4a` |
| **Death** | Đấu Sĩ PT | 1550 +170 | 56 +2.9 | 31 +3.8 | 32 +1.8 | 0.65 +2% | 3.5 | 2.2 | Mana 320 +40 | `#8a7aa8` |

---

## 1. THERON — Thương binh ủi tường
*Xiên đối thủ trên mũi thương rồi ủi vào tường. Đáng sợ nhất ở sàn nhiều cột.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Xuyên Phá** | — | Đánh thường trúng cả kẻ đứng sau 50%; 15% sát thương đánh thường thành chuẩn |
| S1 | **Liên Hoàn Đâm** | 8→6 · 45 | 3 nhát thẳng 4.5 đv, mỗi nhát 28→76 +30% SMVL |
| S2 | **Xung Phong** | 14→10 · 60 | Lao 7 đv, ủi tướng đầu tiên theo mình. Ủi trúng tường hoặc cột: choáng 1.3s, 80→220 +70% SMVL. Không trúng tường: hất tung 0.4s, 60% sát thương |
| S3 | **Chống Thương Nhảy** | 13→9 · 50 | Bật lên 1s không thể bị chọn, vẫn đi chậm; dậm xuống 2.5 đv: 60→180 +40% SMVL, chậm 40% 1.5s |
| S4 | **Mưa Thương** | 90/75/60 · 100 | Vùng 4 đv trong 3s: tổng 300→600 +120% SMVL; trúng lần đầu trói 0.75s |
| P | **Quét Chân** | 11 · 30 | Quanh thân 2.6 đv: 35 +7/cấp +40% SMVL, ngã 0.4s, **ngắt chiêu** |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Kình Lực:** S1 xa hơn 25% | **Bật Nhảy Kỷ Luật:** S3 trên không 1.5s | **Quét Trụ:** chiêu phụ hồi 8s |
| **6** | **Vỡ Giáp:** ghim tường phá mọi khiên, choáng 1.6s | **Khiên Sparta:** đang dùng S1 thì chặn đạn phía trước | **Giáo Ném:** đang trên không, dùng lại để phóng giáo 6 đv, choáng 0.6s |
| **9** | **Trận Địa:** S4 trói 1.25s | **Tử Thần:** mọi đòn đâm 25% là chuẩn | **Sparta Bất Diệt:** S2 không thể cản phá, giảm 30% sát thương khi lao |
| **12** | **Xuyên Vạn Quân:** S2 phá cột đá mà không dừng, tính như ghim tường mỗi cột | **Phalanx:** giảm 15% sát thương, −10% tốc chạy | **Kỷ Luật:** sau S2 trúng, S1 hồi ngay |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S1 | Thương kéo về ngang hông | Ba tia vàng đồng thẳng băng, chân bước dồn | Lỗ tròn sáng xuyên lưng địch |
| S2 | 0.25s, hạ mũi, cờ đuôi thương dựng lên | Lao để lại hai rãnh trên sàn, địch mắc trên mũi | Tường nứt mạng nhện, chữ "GHIM!", khựng mạnh |
| S3 | Cắm thương làm sào | Bay lên, bóng dưới sàn nhỏ lại | Dậm xuống, đĩa bụi vàng |
| S4 | 0.4s, giơ thương lên trời | Hàng chục thương ánh sáng rơi xiên | Thương cắm lởm chởm rồi tan |
| P | Xoay thấp | Vòng quét sát sàn | Địch bổ ngửa |

**🤖 Tự chơi** — Cự ly 2–4 đv. Trước khi dùng S2 phải **đi vòng để địch nằm giữa mình và tường**, cách tường dưới 6 đv. Chuỗi: P ngã → S2 ghim → S1 → S4. S3 giữ để né chiêu lớn. P giữ lại nếu địch có chiêu tụ. Cấm: lao S2 hướng ra vực khi không có địch chắn trước mặt.
**👁 Gặp Theron** — Đừng đứng giữa hắn và tường. Thấy hạ mũi thương thì bước **ngang**. S2 vừa trượt là 10s an toàn, lao vào. Hắn đang trên không thì rời chỗ đáp.

---

## 2. FLORIAN — Kiếm sĩ tứ ấn
*Bốn ấn quanh người địch; đâm đúng hướng để phá. Càng đi vòng khéo càng mạnh.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Đâm Lao** | mỗi 3.5s | Đòn đánh kế lướt tới 3 đv ngoài tầm, +20 +4/cấp +25% SMVL. Trúng từ đúng hướng thì **phá ấn**: 25 +5/cấp chuẩn, −1.2s mọi hồi chiêu, hồi 2% máu |
| S1 | **Tứ Ấn** | 9→6 · 40 | Ném 7 đv: 60→180 +50% SMVL, đặt 4 ấn Đông Tây Nam Bắc 5s |
| S2 | **Phân Ảnh** | 10→7 · 50 | Ảnh hiện ở phía đối diện địch, lao ngược về: 70→190 +60% SMVL, phá được ấn |
| S3 | **Thế Thủ** | 15→11 · 50 | 0.9s chặn mọi sát thương và khống chế. Bị đánh: choáng kẻ đánh 1s, 60→180. Không ai đánh: hoàn 25% hồi |
| S4 | **Kiếm Thế Tứ Ấn** | 90/75/60 · 100 | 5s: đặt ngay 4 ấn, phá hết thì đặt lại; phá trọn bộ tung nhát đâm 8 đv 100/160/220 +60% SMVL chuẩn |
| P | **Lướt** | 0, chỉ trong 1.5s sau một chiêu | Lướt 2.2 đv, né sát thương 0.2s |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Vũ Bước:** Đâm Lao và Lướt xa hơn 25% | **Chuẩn Xác:** phá ấn +25% tốc chạy 2s | **Khai Màn:** Thế Thủ thành công hồi ngay Đâm Lao |
| **6** | **Trùng Điệp:** Phân Ảnh nổ khi tan, **đẩy 1 đv** | **Tử Huyệt:** phá ấn gây chảy máu 1% máu tối đa mỗi giây 3s | **Hồi Mã:** Thế Thủ thành công thì lướt ra sau lưng địch |
| **9** | **Cao Trào:** S4 dài 7s | **Phản Đòn Hoàn Mỹ:** choáng 1.4s | **Nhịp Hoàn Hảo:** Đâm Lao không thể bị chọn khi lao |
| **12** | **Sân Khấu:** phá 3 ấn thì S1 hồi ngay | **Song Kiếm:** đánh thường thêm nhát 35% | **Bất Tử Khúc:** phá trọn 4 ấn miễn sát thương 0.8s (mỗi 12s) |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đâm Lao | Kiếm giơ thẳng trước mặt | Người kéo thành nét bạc | Ấn vỡ như kính, cánh hoa trắng |
| S1 | Búng tay | Đóa hoa bạc bay xoay | 4 ấn hình cánh hoa hiện quanh địch, ấn đã phá thì xám |
| S2 | Cúi chào | Bóng gương lao ngược lại | Hai vệt cắt giao nhau |
| S3 | Kiếm dựng trước mũi, vòng ánh bạc | Tia lửa khi đỡ | Khựng mạnh, quay chậm 0.15s, đâm trả |
| S4 | 0.4s, sàn hóa sân khấu, rèm trắng | Mỗi ấn vỡ một nốt nhạc | Nhát cuối xuyên thẳng, hoa bung |

**🤖 Tự chơi** — Cự ly 2–3.5 đv, **đi vòng tới ấn gần nhất chưa phá**. Chuỗi: S1 → Đâm Lao phá ấn trước mặt → S2 phá ấn phía sau → P sang ấn bên. S3 chỉ bật khi địch **đang vung chiêu**, không bật chờ. S4 khi địch vừa hết chiêu thoát. Cấm: Thế Thủ lúc địch đứng ngoài tầm; Lướt ra mép.
**👁 Gặp Florian** — Thấy kiếm dựng trước mũi: **ngừng mọi đòn 0.9s**. Có ấn trên người thì áp lưng vào tường, ấn phía tường sẽ không bị phá. Đánh khi S3 vừa hụt.

---

## 3. GIDEON — Điểm ngọt mũi kiếm
*Chậm, nặng, một nhát đúng mũi kiếm là đổi cả hiệp.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Điểm Ngọt** | — | Tốc đánh cố định, % tốc đánh thành % sát thương. Trúng bằng 30% ngoài cùng tầm: +30% sát thương, chậm 20%. Trúng sát thân: −30% |
| S1 | **Quét Ngang** | 9→7 · 45 | Gồng 0.5s (giảm 35% sát thương), chém 180° 3 đv: 80→220 +80% SMVL |
| S2 | **Bổ Dọc** | 11→8 · 55 | Đường 5.5 đv: 90→250 +90% SMVL. Trúng mũi kiếm: trói 0.6→1.2s |
| S3 | **Địa Chấn** | 16→12 · 60 | Gồng tới 1.6s, giảm 40% sát thương, không thể cản phá; nổ 2→3.5 đv: 60→200 +50% SMVL, hất tung 0.5→0.9s theo thời gian gồng |
| S4 | **Khai Thiên Lập Địa** | 100/85/70 · 100 | Nhảy tới điểm trong 9 đv sau 0.9s báo: tâm 3 đv 350/500/650 +120% SMVL, hất tung 1s; rìa 6 đv 50%, chậm 50% |
| P | **Cán Kiếm** | 9 · 25 | Húc sát thân: 30 +6/cấp, choáng 0.4s, **đẩy 2.7 đv**, vào đúng Điểm Ngọt |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Chuẩn Xác:** Điểm Ngọt +45% | **Trọng Lực:** Điểm Ngọt chậm 35% | **Thiết Thân:** +25% Kháng Đẩy, +150 máu |
| **6** | **Trói Đinh:** S2 đúng mũi cấm lướt 1.5s | **Húc Văng:** P làm địch đập tường thì choáng thêm 0.6s | **Kiên Cố:** đang gồng hồi 2% máu mỗi giây |
| **9** | **Bộc Phá:** S3 để bãi đá chậm 40% 3s | **Đỡ Gạt:** S1 giảm 60% sát thương khi gồng | **Ngàn Cân:** quy đổi tốc đánh ×1.25 |
| **12** | **Vách Đá:** S4 dựng vòng đá 3s nhốt địch | **Xung Trận:** S4 hồi lại S1–S3 | **Gãy Binh Khí:** Điểm Ngọt giảm 20% sát thương địch 3s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Kiếm kéo lê, tia lửa trên sàn | Cung rộng, mũi kiếm sáng vàng | Đúng mũi: tiếng chuông, sao vàng, khựng mạnh |
| S1 | Xoay hông, giáp sáng lên | Dải vàng nửa vòng tròn | Gió quét bụi |
| S2 | Kiếm giơ thẳng qua đầu | Bổ xuống, sàn tách đôi | Đinh ánh sáng ghim chân địch |
| S3 | Cắm kiếm, vòng sáng lan dần | Rút kiếm | Đá trồi vòng tròn |
| S4 | 0.9s, nhảy khỏi màn hình, vòng đỏ hiện | Rơi như sao băng | Trắng màn 0.05s, vòng đá bật lên |
| P | Lật chuôi | Húc ngắn | Địch gập bụng trượt lùi |

**🤖 Tự chơi** — Cự ly đẹp nhất **2.2–2.7 đv**, lùi nửa bước khi địch sát. Chuỗi: P đẩy ra → S2 đúng mũi → đánh thường → S1. S3 khi địch đang xả chiêu vào mình. S4 vào chỗ địch bị trói hoặc bị dồn góc. Cấm: đánh thường khi địch dưới 1.2 đv mà P đã hồi.
**👁 Gặp Gideon** — Hoặc **dính sát dưới 1.5 đv**, hoặc đứng ngoài 6 đv; tránh vùng giữa. Hắn đang gồng thì đừng đánh vào. P vừa dùng thì ôm sát an toàn.

---

## 4. KODA — Thú săn bám tường
*Leo lên tường, vồ xuống, cào chảy máu rồi xé toạc.*

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Vết Thương Sâu** | — | Đòn và chiêu gắn 1 tầng Chảy Máu (tối đa 5, 4s): mỗi tầng 5 +1/cấp mỗi giây |
| S1 | **Cào Loạn Xạ** | 6→4 | 2 nhát, mỗi nhát 40→100 +40% SMVL và 1 tầng |
| S2 | **Xé Toạc** | 9→7 | Nổ mọi tầng: 40→120 +20% SMVL +15% cho mỗi tầng. Đủ 5 tầng: chậm 50% 1.5s, +8% máu đã mất |
| S3 | **Vồ Mồi** | 12→8 | Nhảy 5 đv: 60→160 +50% SMVL, trói 0.5s. Chạm tường thì bám |
| S4 | **Thú Tính** | 90/75/60 | 5s hóa bóng đen: +40% tốc chạy, đi xuyên người; mỗi lần lướt qua địch 60/90/120 +30% SMVL và 1 tầng (mỗi 0.6s) |
| P | **Bám Tường** | 8 | Cạnh tường hoặc cột: bám tối đa 2.5s, không thể bị chọn. Bấm lại: lao xuống 7 đv, 60 +6/cấp +50% SMVL, S1 kế ×1.4 |

Sàn không có tường: Koda bám được vào **cột** và vào **mặt ngoài mép vực** (treo mình bằng vuốt, vẫn an toàn).

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Leo Trèo:** bám 3.5s, lao 9 đv | **Vuốt Sắc:** Chảy Máu 6s | **Cuồng Bạo:** S1 hồi nhanh hơn 1s |
| **6** | **Từ Trên Cao:** lao từ tường choáng 0.7s | **Đứt Gân:** S2 đủ tầng trói 1s | **Cắn Giữ:** sau S3 dùng lại để ngoạm, quăng địch ra sau lưng 3 đv (tính là **đẩy**) |
| **9** | **Vuốt 360:** S1 thành vòng tròn | **Đánh Hơi:** +25% tốc chạy đuổi kẻ có 3 tầng | **Thú Tính Bất Diệt:** S4 thêm 2s, miễn chậm |
| **12** | **Độn Thổ:** S3 chui đất, không thể bị chọn | **Khát Máu:** tối đa 8 tầng | **Sinh Mệnh:** S2 đủ tầng hồi 40% sát thương gây ra |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S1 | Vai hạ thấp | Ba vạch đỏ nâu song song | Vạch cào còn lại trên người địch, mỗi tầng một vạch |
| S2 | Hai tay chộp vào vết thương | Giật ra hai bên | Mọi vạch lóe đỏ cùng lúc, khựng mạnh |
| S3 | Bốn chân bấu đất | Vồ hình vòng cung | Đè địch xuống, bụi tung |
| S4 | 0.3s, tru lên, mắt vàng | Người thành bóng lông đen | Mỗi lần xuyên qua để lại một vệt cào |
| P | Nhảy lên tường, đuôi đung đưa | Bật xuống, hai vệt mắt vàng | Địch ngã ngửa |

**🤖 Tự chơi** — Chờ trên tường, không đứng giữa sân. Chuỗi: P lao xuống → S1 → đánh thường → S3 → S1 → **S2 khi đủ 5 tầng**, rồi chạy về tường. S4 để đuổi hoặc để thoát vòng vây. Cấm: S2 dưới 3 tầng, trừ khi giết được; bám tường khi địch có vùng nổ sát tường.
**👁 Gặp Koda** — Ra **giữa sân**, xa tường trên 7 đv. Hắn đang bám thì đứng lệch góc, chuẩn bị bước ngang. Có 4–5 vạch cào trên người thì lùi 4s cho tan.

---

## 5. BORG — Nắm đấm huyết chiến
*Càng thấp máu càng đau. Gồng chịu đòn rồi trả lại.*

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Huyết Chiến** | — | Thêm sát thương theo máu đã mất, tối đa +30% khi dưới 30% máu. Đòn thường thứ 3 choáng 0.3s |
| S1 | **Chộp & Quật** | 13→9 | Lao 4 đv, chộp và quật ra sau lưng 1.5 đv: 80→220 +60% SMVL, choáng 0.8s |
| S2 | **Trả Đòn** | 8→6 | Nón 2.6 đv: 70→210 +70% SMVL. Trong 3s sau S3: cộng 40% sát thương đã hút (tối đa 15% máu tối đa của Borg) và **đẩy 2 đv** |
| S3 | **Gồng Mình** | 14→10 | 1.5s giảm 50% sát thương, không bị đẩy |
| S4 | **Đấu Trường La Mã** | 90/75/60 | Vòng rào 4.5 đv trong 4s: địch không ra được, chạm rào nhận 100/150/200 và choáng 0.4s (1 lần). Borg giảm 20% sát thương |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Kích Động:** dưới 60% máu +12% tốc chạy | **Cơ Bắp Thép:** +150 máu, +8% kháng hiệu ứng | **Móc Nhanh:** choáng mỗi đòn thứ 2, còn 0.2s |
| **6** | **Hấp Thụ:** 50% sát thương hút thành khiên 3s | **Ném Tử Thần:** S1 thành ném về trước, **đẩy 4 đv** | **Adrenaline:** bị khống chế thì tự Gồng (mỗi 20s) |
| **9** | **Bất Bại:** trong võ đài không thể cản phá | **Ngàn Cân:** S2 sau Gồng choáng 0.6s | **Nhiệt Lượng:** S2 gây thiêu 3s |
| **12** | **Xe Bọc Thép:** S2 không Gồng thì lao 5 đv, **đẩy 1.5 đv** | **Khát Máu:** càng ít máu càng nhanh tay, tối đa +50% tốc đánh | **Vĩnh Cửu:** võ đài 5.5s, hồi 2% máu mỗi giây |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Vai xoay | Đấm nặng, vòng khí | Đòn 3: móc hàm, sao bay |
| S1 | Chà hai tay | Vồ tới, túm cổ | Quật qua vai, sàn lún |
| S2 | Nắm tay đỏ rực theo lượng đã hút | Đấm thẳng | Vòng xung kích, địch bay |
| S3 | Khoanh tay | Cơ bắp phồng, mỗi đòn trúng thêm vạch đỏ | Hơi nóng bốc |
| S4 | 0.4s, đấm xuống sàn | Dây thừng và cọc võ đài mọc lên, khán giả bóng mờ | Địch chạm dây bật lại |

Máu càng thấp, da Borg càng đỏ và nét viền càng rung.

**🤖 Tự chơi** — Áp sát 1–1.5 đv. Chuỗi: S1 → đánh thường ×3 → S3 **khi địch đánh trả** → S2. S4 khi địch vừa hết chiêu thoát và đứng trong 3 đv. Thấp máu thì đánh dữ hơn, chỉ lùi khi địch có đòn kết liễu sẵn. Cấm: Gồng khi địch không đánh.
**👁 Gặp Borg** — Hắn Gồng: ngừng đánh, ra khỏi nón 2.6 đv. Khoảng 30% máu là lúc nguy hiểm nhất: **dồn sát thương một lượt** từ 40% về 0, đừng bào từng chút. Bị nhốt: đứng giữa, không chạm dây.

---

## 6. DEATH — Người gặt hồn
*Kéo về, bổ xuống. Ai dưới 30% máu coi như đã chết.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Lưỡi Hái** | — | Đánh thường quét cung. Trúng bằng lưỡi (nửa ngoài tầm): +15% sát thương, hồi 8 +2/cấp +0.6% máu tối đa. **Đòn Phép:** mỗi đòn thường thêm 12 +2/cấp +20% SMPT. Trúng bằng lưỡi liềm: ×1.3 |
| S1 | **Đoạt Mệnh** | 13→9 · 50 | Quăng liềm 7 đv, kéo kẻ đầu tiên về sát: 70→190 +40% SMPT |
| S2 | **Phán Quyết** | 8→6 · 45 | Bổ trước mặt và phóng cầu hắc ám 6 đv: 80→220 +55% SMPT; +40% lên kẻ dưới 30% máu |
| S3 | **Xoay Liềm** | 13→10 · 55 | Thả liềm xoay trong 6 đv, 2s: tổng 80→240 +45% SMPT, chậm 25%. Bấm lại: dịch tới liềm |
| S4 | **Gọi Hồn** | 90/75/60 · 100 | Đánh dấu một tướng 5s: hai bóng ma lặp lại 30/35/40% sát thương Death gây lên nó, chậm 20% |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Lưỡi Dài:** phần lưỡi tính từ 40% tầm | **Mùi Máu:** +20% tốc chạy về kẻ dưới 50% máu | **Gặt Nhanh:** S2 hồi nhanh hơn 1.5s |
| **6** | **Xoáy Hồn:** S3 hút về tâm | **Lưỡi Tàn Phế:** S1 trúng trói thêm 0.5s | **Hơi Thở:** địch trong 3 đv chậm 12% |
| **9** | **Án Tử:** S2 tăng sát thương từ 40% máu | **Tam Vị:** 3 bóng ma, lặp thêm 10% | **Thu Hồi:** S3 bấm lại thì kéo địch trên đường về |
| **12** | **Trảm Quyết:** S2 kết liễu kẻ dưới 8% máu | **Xích Liềm:** +0.8 tầm đánh, S1 bay 9 đv | **Oan Hồn:** S2 trúng cho 1 linh hồn, chặn 1 đòn đánh thường (tối đa 2) |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Liềm vắt sau vai | Vầng trăng khuyết tím xám | Đúng lưỡi: sợi hồn bay về Death |
| S1 | Xoay liềm trên đầu | Liềm bay có xích khói | Móc vào lưng, giật mạnh |
| S2 | 0.25s, đồng hồ cát hiện sau lưng | Bổ dọc | Địch thấp máu: đồng hồ vỡ, chữ "PHÁN QUYẾT" |
| S3 | Thả tay | Liềm xoay tự hát | Vệt cắt tròn trên sàn |
| S4 | 0.4s, gõ cán ba tiếng | Hai bóng áo choàng bước ra | Mỗi đòn có hai đòn mờ lặp sau 0.1s |

**🤖 Tự chơi** — Cự ly 1.6–2.2 đv để trúng lưỡi. Chuỗi: S3 đặt **sau lưng địch** → S1 kéo → S2 → đánh thường. S4 dùng trước khi xả chuỗi, không dùng khi các chiêu đang hồi. S2 giữ lại khi địch ở 30–38% máu để ăn ngưỡng. Cấm: S1 khi có cột ở giữa.
**👁 Gặp Death** — Nấp cột tránh móc. S1 vừa hụt là an toàn khoảng 9s. Giữ máu **trên 30%** bằng khiên hoặc hồi máu trước khi đổi đòn. Bị đánh dấu S4 thì chạy 5s.
