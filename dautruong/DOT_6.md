# ĐỢT 6 — PHÉP VÀ THÁNH ĐƯỜNG: Lyra, Diệp Thanh Phong, Bạch Diệp, Dr. Caelus, Justus, Olivia

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Khiên và hồi máu ghi "+5% máu tối đa" là máu tối đa của **người nhận**.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: xạ thủ, sát thủ, đấu sĩ dùng 320 +40; pháp sư dùng 400 +48.
> Mọi con số là khởi điểm, chưa đấu thử.
> Tướng có hiệu ứng cho đồng minh (Justus, Olivia, Lyra): khi Solo thì tự dùng cho mình; khi Võ Đài thì chia theo luật ghi ở từng chiêu.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Lyra** | SP Buff | 1260 +142 | 52 +2.8 | 24 +3.6 | 30 +1.5 | 0.63 +1.5% | 3.35 | 5.5 | Mana 420 +50 | `#4ab8e8` |
| **Thanh Phong** | Sát Thủ PT | 1420 +163 | 54 +2.9 | 26 +3.7 | 31 +1.6 | 0.68 +2% | 3.45 | 4.8 | Thước Gió | `#7ad0b0` |
| **Bạch Diệp** | Pháp Sư Dồn Dame | 1380 +160 | 52 +2.8 | 24 +3.6 | 30 +1.5 | 0.72 +2.2% | 3.45 | 4.8 | Mana 420 +50 | `#bfe8ff` |
| **Dr. Caelus** | Pháp Sư Dồn Dame | 1380 +160 | 52 +2.8 | 24 +3.6 | 31 +1.5 | 0.62 +1.5% | 3.35 | 5.8 | Mana 420 +50 | `#4ad0ff` |
| **Justus** | SP Buff | 1320 +148 | 54 +2.9 | 30 +3.9 | 34 +2.0 | 0.63 +1.5% | 3.35 | 5.0 | Đức Tin 100 | `#f0d27a` |
| **Olivia** | SP Buff | 1250 +140 | 52 +2.8 | 27 +3.8 | 32 +1.8 | 0.63 +1.5% | 3.35 | 5.5 | Mana 400 +48 | `#ffe9a0` |

---

## 1. LYRA — Thủy triều
*Làm chậm, trói, rồi con sóng cuốn đi. Ở sàn vực, sóng là án tử.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Thủy Triều** | — | Đòn thường chậm 12% 1s. Chiêu trúng gắn 1 tầng (4s); đủ 3 tầng: trói 0.75s (mỗi mục tiêu 6s). **Đòn Phép:** mỗi đòn thường thêm 6 +1/cấp +12% SMPT. Địch có 2 tầng Thủy Triều: ×1.5 |
| S1 | **Bong Bóng Nước** | 6→4 · 50 | 8 đv: 70→210 +55% SMPT, chậm 25%. Mục tiêu đang bị chậm bởi **chiêu**: choáng 0.7s (mỗi 6s) |
| S2 | **Sóng Dâng** | 11→8 · 60 | Sóng 7 đv rộng 1.4: 60→180 +45% SMPT, **đẩy 1.5→3 đv** theo hướng sóng |
| S3 | **Dòng Chảy** | 14→10 · 60 | Khiên 90→260 +45% SMPT +8% máu tối đa, 2.5s, +30% tốc chạy 2s. Võ Đài: thêm cho đồng minh thấp máu nhất |
| S4 | **Đại Hồng Thủy** | 100/85/70 · 100 | Báo 0.8s, điểm trong 9 đv, 3.5 đv: 430/640/850 +135% SMPT, hất tung 0.8s; vực xoáy 4s chậm 35%, hút nhẹ, mỗi giây 1 tầng; phe mình trong đó hồi 3/4/5% máu tối đa mỗi giây |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Bật Nảy:** S1 nảy lại mục tiêu sau 0.6s, 35% sát thương | **Tốc Hành:** đòn trúng +4% tốc chạy, tối đa 3 | **Mạch Ngầm:** S3 hồi thêm 4% máu tối đa và 8% máu đã mất |
| **6** | **Cắt Góc:** S2 rộng 2.6 đv | **Chắn Lối:** khiên S3 vỡ để 3 bẫy trói 0.6s | **Giữ Chân:** trói 3 tầng dài 1.1s |
| **9** | **Xuyên Phá:** S2 làm đập tường choáng thêm 0.5s | **Niệm Chú:** đang niệm S4 có khiên 20% máu | **Tử Địa:** vực xoáy cấm lướt |
| **12** | **Thủy Trụ:** S4 thêm 4 cột nước quanh Lyra, **đẩy 2 đv** kẻ áp sát | **Đại Dương:** S4 rộng 5 đv | **Nước Mắt:** đòn chí tử vào bong bóng 2s rồi hồi 25% máu (1 lần mỗi trận) |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Ngón tay vẽ vòng | Giọt nước xoay | Gợn sóng dưới chân, 1–3 vòng = số tầng |
| S1 | Thổi | Bong bóng ánh cầu vồng | Bọc đầu địch rồi vỡ |
| S2 | Hai tay nâng, nước dâng sau lưng | Tường sóng bạc đầu | Địch cuộn trong sóng |
| S3 | Ôm vai | Dải nước quấn người | Vỡ thành mưa |
| S4 | 0.8s, trời tối, vòng nước quay | Cột nước phụt lên | Vực xoáy lấp lánh |

**🤖 Tự chơi** — Cự ly 5–6 đv. Chuỗi: đánh thường → S1 → S2 → S1 cho đủ 3 tầng. **S2 chỉ tung khi có việc**: đẩy vào tường, đẩy xuống vực, hoặc đẩy kẻ áp sát. S4 khi địch bị trói. S3 lúc địch vừa mở chuỗi. Cấm: S2 đẩy địch ra khỏi vực xoáy.
**👁 Gặp Lyra** — Có 2 vòng nước dưới chân: lùi 4s. Không đứng quay lưng ra vực khi S2 chưa dùng. Áp sát ngay sau khi S2 hụt.

---

## 2. DIỆP THANH PHONG — Người điều gió
*Mỗi chiêu làm gió đổi chiều, và gió đổi chiều thì chiêu cũng đổi.*

**Thước Gió 0–100**, bắt đầu 50. Dưới 35 là **Thuận** (thủ, kiểm soát); 35–65 là **Bão Hòa** (ru ngủ); trên 65 là **Nghịch** (đánh gần, đau). Chiêu dùng theo gió **lúc bấm**, sau đó gió mới đổi.

**Nội Năng 100**, không dùng mana. Tự hồi 6/giây, đòn thường trúng +4.

| Bấm chiêu | Tốn |
|---|---|
| Giá gốc S1 / S2 / S3 | 18 / 20 / 24 |
| **Khác** chiêu vừa dùng, cùng gió | ×0.7 |
| **Lặp lại** đúng chiêu vừa dùng, cùng gió | ×1.6, lần nữa ×2.5, rồi ×3.5 |
| Gió vừa đổi | Về giá gốc, và **hồi 30 Nội Năng** nếu 4s qua chưa vào gió đó; nếu vừa rời nó thì chỉ hồi 8 |

Thiếu Nội Năng thì không bấm được. Vì vậy cách đánh đúng là **đi qua cả ba gió** và xen kẽ chiêu; đứng một gió bấm mãi một chiêu là cạn.

| Ô | Hồi | 🌿 Thuận | 🌫 Bão Hòa | 🌪 Nghịch |
|---|---|---|---|---|
| NT | — | +12% tốc chạy; mỗi 12s chặn 1 đòn thường. **Đòn Phép:** 6 +1/cấp +12% SMPT | Đòn trúng gắn Gió Mê, 4 tầng ngủ 0.9s (mỗi 10s). **Đòn Phép:** 6 +1/cấp +12% SMPT | Tầm đánh còn 2.5 đv, +15% sát thương; **địch trong 2.5 đv thì +30%**. **Đòn Phép:** 12 +2/cấp +28% SMPT |
| S1 **Toàn Phong Quy** *(gió −18)* | 3.5→2.5 | Lốc 7 đv, cuối đường giữ chân 0.6s (mỗi địch 5s) | Lốc nhanh, hất tung 0.4s (mỗi địch 5s) | **Cưỡi Lốc**, xem luật dưới |
| | | 40→110 +32% SMPT | như bên | 50→140 +42% SMPT |
| S2 **Bát Diện Phong Trận** *(gió +18)* | 4.5→3.5 | **Đẩy 2 đv** (mỗi địch 4s), màn gió chặn đạn 1.2s | **Đẩy 1 đv**, chậm 40% | Hiện sau lưng địch trong 5 đv, đâm ×1.3 |
| | | 40→115 +32% SMPT, quanh 3 đv | như bên | như bên |
| S3 **Mê Tung** *(gió không đổi)* | 7→5 | Vùng 3.5 đv 2.5s, chậm 35%, địch trong vùng giảm tầm nhìn | Lướt 4 đv, tàng hình 0.8s | Lướt 5 đv, sét gió 55→150 +42% SMPT |
| S4 **Tam Phong Quy Nhất** | 100/85/70 | **Phong Thành** | **Gió Đưa Giấc** | **Cuồng Phong Thập Trảm** |
| P **Nghịch Chuyển** | 9 | Nhảy sang Nghịch, lướt tới 3 đv | Xóa khống chế, **đẩy 1.5 đv** | Về Thuận, lướt lùi 3 đv, khiên 80 +12/cấp +5% máu tối đa |

### S1 Nghịch — Cưỡi Lốc
1. Một cơn lốc lao thẳng 7 đv trong 0.7s, Thanh Phong **bay theo trong lốc**: giảm 35% sát thương nhận, đi xuyên địch và gây sát thương dọc đường. Để yên thì đi hết đường, thường là ra sau lưng địch.
2. **Bấm lại:** nhảy xuống ngay tại đó. Lốc **bay tiếp phần đường còn lại** thêm 3.5 đv; chạm địch đầu tiên thì **cuốn nó theo** tới cuối đường, tối đa 3.5 đv, tính là **đẩy**.
3. Tới mép vực hoặc tường: Thanh Phong tự rơi ra ở chỗ an toàn. Lốc không người vẫn bay qua mép, nên cuốn được địch xuống vực.
4. Bấm lại không tốn Nội Năng. Mỗi lốc gây sát thương mỗi địch một lần.

### S4 — Tam Phong Quy Nhất: mỗi gió một chiêu
| Gió | Chiêu | Tác dụng |
|---|---|---|
| 🌿 Thuận | **Phong Thành** *(sống sót)* | 5s, vòm gió 4.5 đv **đi theo** Thanh Phong: nuốt mọi đạn từ ngoài vào, hồi 5/6/7% máu tối đa mỗi giây, địch trong vòm chậm 35%. Hết giờ hoặc bấm lại: vòm nổ, 200/300/400 +70% SMPT, **đẩy 3.5 đv** |
| 🌫 Bão Hòa | **Gió Đưa Giấc** *(giăng bẫy)* | Vùng 5 đv trong 7 đv, 5s, chậm 40%, tổng 300/450/600 +90% SMPT. Ở trong đủ 1.5s thì **ngủ 1.8s**; đòn đánh thức thêm 60/80/100% sát thương |
| 🌪 Nghịch | **Cuồng Phong Thập Trảm** *(dứt điểm)* | Lao thẳng 6 đv. **Phải trúng** cú lao: hóa thành bão, không thể bị chọn 1.6s, chém 10 nhát tổng 550/825/1100 +165% SMPT, nhát cuối **đẩy 3 đv**. Trượt: chỉ mất nửa hồi chiêu, đứng khựng 0.5s |

Dùng xong: Thước Gió về 50, Nội Năng đầy.

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Thuận Chiều:** Thuận +20% tốc chạy | **Tàn Bạo:** Nghịch +22% sát thương | **Phong Hộ:** chặn đòn hồi 8s |
| **6** | **Xuyên Thấu:** lốc Thuận hút mạnh, giữ 1.2s | **Phản Hồi:** màn gió dội đạn, 40 +6/cấp mỗi viên | **Lốc Kép:** sau đâm sau lưng, dùng lại hất tung 0.4s |
| **9** | **Hơi Thở:** P hồi 6% máu và 30 Nội Năng | **Vô Hạn:** S1 Nghịch trúng hồi ngay và hoàn Nội Năng (mỗi 6s) | **Tâm Bão:** Bão Hòa giảm 12% sát thương, +50% Kháng Đẩy |
| **12** | **Tuyệt Ảnh:** khóa gió ở Nghịch; chiêu tốn ít hơn 40% và tính như gió vừa đổi mỗi 5s | **Long Quyển:** S4 ở mọi gió mở đầu bằng vòi rồng 2.5 đv, hất tung 0.8s | **Lời Ru:** mọi giấc ngủ dài thêm 0.5s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Chung | Quạt sắt: **mở rộng** khi Thuận, **nửa khép** khi Bão Hòa, **khép thành dao** khi Nghịch | Lá trúc bay theo hướng gió, màu xanh → trắng → đỏ | |
| S1 | Vẽ vòng | Lốc cuốn lá; Nghịch: đứng một chân trên đầu lốc, áo bay | Địch xoay trong lốc, văng ở cuối đường |
| S2 | Quạt quét | Vòng gió, hoặc hiện sau lưng | Lá cắt áo |
| S3 | Che mặt | Sương hoặc vệt lướt | Sấm nhỏ |
| S4 | Thổi nhẹ lên quạt, cả ba màu gió tụ lại | Vòm trúc xanh xoay / cánh đồng cỏ gợn sóng / vòi rồng đỏ nuốt cả hai người | Lá bung ra / chữ "zZ" bằng mây / mười vệt quạt nổ cùng lúc |

**🤖 Tự chơi** — Chọn gió theo cảnh: đang bị dí thì về Thuận, địch dưới 50% máu thì sang Nghịch, chờ hồi chiêu thì ở Bão Hòa. **Vòng chuẩn:** Bão Hòa S1 → (Thuận) S3, S2 → (Bão Hòa) S2 → (Nghịch) S3 lao vào → S2 ra sau lưng → S1 cưỡi lốc. Không bấm một chiêu lần thứ ba liền trong cùng gió. Cưỡi lốc: bấm lại khi địch ở phía trước và sau nó là vực hoặc tường. S4: dưới 45% máu thì ở Thuận, địch dưới 55% máu và đang bị chậm thì ở Nghịch. P để đổi cực khi cần gấp, giữ làm *Thoát* nếu dưới 40% máu. Cấm: S1, S2 luân phiên vô nghĩa làm gió kẹt ở giữa khi cần đánh.
**👁 Gặp Thanh Phong** — Nhìn quạt. Khép thành dao: giữ khống chế cho lúc Thanh Phong bước ra khỏi lốc, tựa lưng vào cột. Thấy bấm lặp một chiêu nhiều lần là sắp cạn Nội Năng. Mở rộng: ngừng bắn đạn vào màn gió. Vùng cỏ S4: ra ngay, đừng ở quá 1.5s. Vòm trúc xanh: ngừng bắn, bước ra ngoài 4.5 đv. Quạt đỏ mà Thanh Phong lao thẳng: bước ngang, trượt là hết chiêu.

---

## 3. BẠCH DIỆP — Vạn kiếm triệu
*Càng đánh trúng, sau lưng càng nhiều kiếm.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Vạn Kiếm** | — | Mỗi 4 đòn thường trúng hoặc mỗi chiêu trúng: +1 Kiếm (tối đa 20 trong hiệp). Mỗi Kiếm +1.5% sát thương phép. Ngoài giao tranh 5s mất 1 mỗi giây. **Hồi Lưu:** đòn thường trúng hồi **12 mana**; mỗi thanh kiếm ném ra trúng địch hồi **5 mana**, tối đa 20 mỗi lần bấm. **Đòn Phép:** Đòn kế sau chiêu (mỗi 2s): 25 +5/cấp +40% SMPT |
| S1 | **Loạn Trảm** | 0.6 · 25, tăng +20 mỗi lần liên tiếp trong 2s | Bắn 1/2/3/4 kiếm tùy lần liên tiếp, 7.5 đv, mỗi kiếm 20→48 +14% SMPT, kiếm sau cùng mục tiêu 60% |
| S2 | **Kiếm Trận** | 12→9 · 60 | Vùng 3 đv trong 8 đv, 3s: tổng 90→270 +70% SMPT, chậm 25% |
| S3 | **Kiếm Hộ Pháp** | 15→11 · 50 | Lướt lùi 4 đv; khiên 50→150 +6 mỗi Kiếm +4% máu tối đa, 2.5s |
| S4 | **Thiên Kiếm Trận** | 100/85/70 · 100 | **Ba thế.** Bấm nhanh: tự chọn thế hợp nhất. Giữ 0.3s: hiện ba biểu tượng, vuốt tới thế muốn dùng. Bảng bên dưới |

### S4 — Thiên Kiếm Trận: ba thế
| Thế | Tự chọn khi | Tác dụng |
|---|---|---|
| ✡ **Lục Tinh Kiếm Trận** | Từ 12 Kiếm hoặc từ 2 địch | Báo 0.8s, vùng 5 đv trong 7 đv: mọi Kiếm rơi, 420/630/840 +130% SMPT, **+2.5% mỗi Kiếm**, choáng 1s. Trận còn 6s: Bạch Diệp đứng trong thì chiêu rẻ hơn 30% mana, giảm 25% sát thương nhận, +20% SMPT. **Mất nửa số Kiếm** |
| 🔒 **Phong Ấn Kiếm Vực** | Một địch trong 6 đv | Báo 0.5s, giam **cả hai** trong kiếm giới 4 đv, 4s, không ai ra được. Mỗi 0.5s hai kiếm đâm xuống chỗ địch đang đứng sau 0.35s báo: mỗi kiếm 40/60/80 +13% SMPT. Bạch Diệp hồi 35 mana mỗi giây, mỗi nhịp trúng +1 Kiếm. **Đánh đổi:** nhốt chính mình với địch |
| 🕊 **Thiên Vũ Thăng Hoa** | Dưới 40% mana | Ngay lập tức +10 Kiếm, hồi 40% mana. 8s: +70% tốc đánh, mỗi đòn bắn thêm 2 tia kiếm, mỗi tia 18/28/38 +14% SMPT, sát thương lên khiên +30% |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Tụ Kiếm:** 3 đòn được 1 Kiếm | **Tiết Kiệm:** S1 chỉ tăng +12 mana | **Tầm Xa:** +0.7 tầm đánh |
| **6** | **Trọng Lực:** S2 cấm lướt 1.2s | **Bộc Phá:** S3 tiêu 3 Kiếm, **đẩy 2 đv** quanh mình | **Hấp Năng:** S2 trúng hồi 8 mana mỗi nhịp |
| **9** | **Xuyên Giáp:** S1 xuyên 25% kháng phép | **Bất Diệt:** Kiếm không tụt | **Kiếm Hộ Thân:** từ 10 Kiếm, chặn 1 đạn nhỏ mỗi 3s |
| **12** | **Kiếm Hải:** sau S4, S1 miễn mana 3s | **Quy Tông:** S4 không mất Kiếm | **Kiếm Giáp:** mỗi Kiếm +1.5 giáp và kháng phép |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Nội tại | Số kiếm bay sau lưng xếp hình quạt; 20 kiếm thành đôi cánh | | |
| S1 | Ngón tay chỉ | Kiếm băng lam nối đuôi | Cắm rồi tan thành tuyết |
| S2 | Ấn tay xuống | Kiếm cổ rơi thẳng | Vòng trận sáng |
| S3 | Phất tay áo | Lướt, kiếm khép thành vỏ | Tiếng leng keng |
| S4 | 0.7s, kiếm bay hết lên trời | Trời mở, kiếm trút xuống | Trắng xanh, khựng cực mạnh |

**🤖 Tự chơi** — Cự ly 4.8 đv, đánh thường đều tay để gom Kiếm. S1 bấm 2–3 lần liên tiếp rồi nghỉ, không bấm lần 4 trừ khi kết liễu. S2 đặt trên đường địch lùi. S4 theo bảng ba thế: Lục Tinh khi địch bị chậm, Phong Ấn khi địch vừa hết chiêu lướt và mình trên 50% máu, Thăng Hoa khi cạn mana giữa trận. Cấm: để mana dưới 50 khi S3 đã hồi.
**👁 Gặp Bạch Diệp** — Đánh sớm, **trước khi đủ 8 Kiếm**. Câu giờ 5s cho Kiếm rụng. Mọi kiếm bay lên trời: chạy khỏi vòng. Bị nhốt trong kiếm vực: **không đứng yên**, và đánh trả vì Bạch Diệp cũng không ra được.

---

## 4. DR. CAELUS — Nhà tính toán thời không
*Anh ta đặt bẫy ở nơi bạn sắp tới, rồi trả bạn về nơi bạn vừa rời.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Điểm Xác Suất** | — | Địch di chuyển hoặc lướt trong 10 đv: +4 mỗi giây, +10 mỗi lần lướt. Đủ 100: chiêu kế miễn mana, +25% sát thương. **Đòn Phép:** Địch đang choáng hoặc đứng trong Ma Trận (mỗi 3s): 30 +6/cấp +50% SMPT |
| S1 | **Ma Trận** | 12→9 · 60 | Điểm trong 8 đv, báo 0.6s, 2.5 đv: 70→210 +55% SMPT, choáng 0.9s; vùng còn 3s, cấm lướt |
| S2 | **Phản Xạ Lượng Tử** | 14→10 · 50 | 2s chặn mọi đạn phía trước. Bấm lại: 60→180 +40% SMPT, **đẩy 2.5 đv** |
| S3 | **Tia Phân Rã** | 9→7 · 60 | Tụ 0.5s, đường 10 đv: 90→250 +75% SMPT. Trúng kẻ trong Ma Trận: +25%, ma trận thêm 1s |
| S4 | **Nghịch Đảo** | 110/95/80 · 100 | Chọn địch trong 8 đv: sau 0.5s kéo nó về **vị trí 3s trước**, 420/630/840 +130% SMPT, chậm 40%. Hoặc chọn mình: về vị trí và lấy lại **70/85/100% số máu đã mất** trong 3s |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Dữ Liệu:** điểm tích nhanh +50% | **Bước Nhảy:** +8% tốc chạy | **Cường Hóa:** S1 rộng 3 đv |
| **6** | **Khóa:** kẻ bị tua cấm lướt 2s | **Tường Lửa:** S2 chắn cả hai bên | **Hấp Thụ:** S2 chặn đạn cho khiên 40% |
| **9** | **Bào Mòn:** S3 bỏ qua 35% kháng phép | **Dự Đoán:** S1 báo chỉ 0.4s | **Điểm Yếu:** +10% lên kẻ vừa lướt |
| **12** | **Khởi Động Lại:** dưới 20% máu tự tua (1 lần mỗi hiệp) | **Vòng Lặp:** S4 lên địch hồi S1 và S3 | **Tối Ưu:** +20 tăng tốc chiêu |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Nội tại | Đường dự đoán nét đứt hiện trước mặt địch (người xem thấy) | | |
| S1 | Thả khối lập phương sáng | Lưới ô vuông trải ra | Ô sập khóa chân |
| S2 | Đưa bàn tay | Mặt phẳng lục giác | Đạn đứng yên giữa lưới |
| S3 | Hai tay tụ điểm sáng | Tia lam trắng | Vật thể vỡ thành điểm ảnh |
| S4 | Đồng hồ cát lật ngược | Bóng mờ các vị trí cũ của địch hiện ra, địch trôi ngược | Kim đồng hồ dừng |

**🤖 Tự chơi** — Cự ly 6–7 đv. S1 đặt ở **chỗ địch sẽ tới sau 0.6s**, ưu tiên phía sau lưng nó để chặn đường lùi. Chuỗi: S1 choáng → S3. **S4 lên địch ngay sau khi nó lao vào** (trả nó về xa) hoặc vừa thoát. S4 lên mình khi vừa mất trên 30% máu trong 3s. Cấm: S4 lên mình khi không mất máu.
**👁 Gặp Dr. Caelus** — Đổi hướng ngay khi thấy khối lập phương. Trước khi lao vào, đi qua **chỗ an toàn** 3s trước đó, đừng từ sát mép mà vào. Dồn sát thương giết hẳn, đừng để hắn kịp tua.

---

## 5. JUSTUS — Kiếm phán xét
*Không cần mana, chỉ cần tin. Đứng trong trận của Justus là đang chịu tội.*

| Ô | Chiêu | Hồi · Đức Tin | Tác dụng |
|---|---|---|---|
| NT | **Ý Chí Kiên Định** | 25 | Đức Tin tự hồi 4/giây. **Chứng Nghiệm:** đòn thường trúng +5, S1 trúng +15, S4 mỗi giây có địch trong trận +4. Chặn chiêu đầu tiên trúng mình, rồi chậm 35% quanh 3.5 đv 1.5s. **Đòn Phép:** mỗi đòn thường thêm 6 +1/cấp +12% SMPT. Địch đứng trong S4: ×1.5 |
| S1 | **Kiếm Trừng Phạt** | 8→6 · 20 | Đánh dấu địch trong 7 đv, 0.5s sau kiếm rơi 1.5 đv: 75→215 +55% SMPT, choáng 0.6s. **Trúng: +15 Đức Tin** |
| S2 | **Thánh Quang Hộ Thể** | 15→11 · 25 | Khiên 100→270 +45% SMPT +9% máu tối đa, 3s, xóa khống chế. Khiên bị phá sớm: hoàn 20 Đức Tin. Võ Đài: cả đồng minh trong 5 đv, 60% |
| S3 | **Hơi Thở Thánh Quang** | 5→3 · 12/giây | **Giữ để chiếu**, tối đa 4s. Tia sáng 8 đv dừng ở địch đầu tiên, vẫn đi được, chậm 20%. Mỗi 0.25s: 7→18 +5% SMPT. **Chiếu liền một địch đủ mỗi 1s: nổ** 30→90 +25% SMPT +1.5% máu tối đa của nó. Luật bên dưới |
| S4 | **Trận Địa Thanh Tẩy** | 100/85/70 · 40 | Pháp trận 5 đv 6s: mỗi giây 60/90/120 +18% SMPT, −20% kháng phép; mỗi 1.5s Justus và đồng minh nhận khiên 8% máu tối đa. **Trong trận S3 không tốn Đức Tin và không giới hạn 4s.** Giây cuối, đại kiếm rơi giữa trận 2.5 đv, báo 0.8s: 350/500/650 +90% SMPT |

**Luật Hơi Thở Thánh Quang**
- Tia đuổi theo hướng ngắm, xoay tối đa 120° mỗi giây, nên địch chạy vòng thật nhanh thì tuột được. Tuột quá 0.25s thì đếm lại từ đầu.
- Kẻ đứng trong 1.5 đv quanh mục tiêu nhận 40% sát thương thường, không nhận vụ nổ.
- Buông tay, hết Đức Tin, bị choáng, câm lặng hoặc hất tung thì tia tắt. Hồi chiêu đếm từ lúc tắt; chiếu dưới 1s thì hồi còn nửa.
- Trong lúc chiếu không đánh thường được, nhưng dùng S1, S2, S4 được mà tia không tắt. Cột và tường chặn tia.

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Thuần Khiết:** hồi 5.5 mỗi giây | **Rơi Nhanh:** S1 rơi sau 0.35s | **Cổ Ngữ:** đòn thường trúng +3 Đức Tin |
| **6** | **Hộ Thể:** khiên S2 +25% | **Xuyên Thấu:** S3 bỏ qua 25% kháng phép, vụ nổ mỗi giây còn 0.8s | **Cương Nhu:** nội tại thêm **đẩy 2 đv** kẻ áp sát |
| **9** | **Cầu Nguyện:** nội tại hồi 18s | **Giam Cầm:** S4 cấm lướt | **Bất Hoại:** trên 80 Đức Tin giảm 12% sát thương |
| **12** | **Giáo Hoàng:** S4 câm lặng 1s lúc mở | **Thiên Sứ:** dưới 25% máu nhận khiên 25% máu (1 lần mỗi hiệp) | **Tam Kiếm:** S1 rơi 3 kiếm nối nhau, kiếm sau 35% |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | Lật trang kinh | Vòng đỏ rồi kiếm vàng rơi | Kiếm cắm, chữ cổ cháy |
| S2 | Chắp tay | Vòm kính màu nhà thờ | Vỡ kính nhiều màu |
| S3 | Giơ sách mở về phía trước | Chùm sáng trắng vàng phun liên tục như hơi thở, dày dần từng giây | Mỗi giây một vòng thánh giá nổ trên người địch |
| S4 | Cắm sách xuống sàn | Vòng hoa văn cửa sổ hoa hồng | Cột sáng nhỏ quanh rìa |
| Nội tại | — | Bàn tay thiên sứ đỡ đòn | Lông vũ rơi |

**🤖 Tự chơi** — Cự ly 4.5–5 đv. Chuỗi: S1 choáng → S3 chiếu ngay để chắc nhịp nổ đầu → S1 lần nữa khi tia vẫn đang chiếu. Đức Tin dưới 30: ngừng tia, đánh thường cho đầy lại. S4 dưới chân **mình** khi địch cận chiến, dưới chân **địch** khi địch tầm xa. S2 để giải khống chế hoặc đỡ chuỗi. Giữ tối thiểu 25 Đức Tin cho S2. Cấm: S3 khi địch có cột che.
**👁 Gặp Justus** — Dùng **chiêu rẻ nhất phá nội tại trước**, rồi mới tung chiêu chính. Tia S3: nấp cột, chạy vòng quanh Justus ở cự ly gần, hoặc khống chế để ngắt trước nhịp nổ. Ra khỏi pháp trận, đừng đấu trong đó.

---

## 6. OLIVIA — Nữ tu ban phước
*Người mỏng, phép dày. Muốn thắng phải cắt được dòng máu.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Thánh Ý** | 15 | Tự nhận khiên phép 60 +10/cấp +5% máu tối đa. **Đòn Phép:** đòn thường là tia sáng, thêm 25% SMPT. Mỗi 3 đòn trúng: hồi 2.5% máu tối đa. **Ân Huệ Tràn:** phần hồi máu dư thành khiên 3s, tối đa 12% máu tối đa |
| S1 | **Dây Dẫn Thánh Linh** | 12→9 · 55 | Lên địch 7 đv: 75→215 +55% SMPT, trói 0.9→1.3s, và **Olivia hồi một nửa** lượng hồi bên. Lên đồng minh: hồi 80→220 +45% SMPT +6% máu tối đa và kéo về cạnh |
| S2 | **Thánh Hộ Thể** | 14→10 · 60 | Khiên 80→220 +45% SMPT +8% máu tối đa, cộng 10% máu đã mất, 3s; vỡ hoặc hết giờ nổ 2.5 đv 50→150 +35% SMPT, **cộng 25% lượng khiên đã đỡ**. Võ Đài: cả đồng minh trong 5 đv |
| S3 | **Thánh Lễ** | 13→10 · 60 | Vùng 3.5 đv 4s: hồi 2→3.2% máu tối đa mỗi giây, +15% sát thương; địch bên trong **mất khiên và tăng tốc**, nhận 80→240 +60% SMPT |
| S4 | **Ban Phước** | 110/95/80 · 100 | Hồi 300/450/600 +85% SMPT +16/19/22% máu tối đa (tổng +30% nếu dưới 40% máu), +30% tốc chạy 3s, không thể cản phá 1.5s. Võ Đài: cả đội |
| P | **Ý Chí Thần Quan** | 20 | Cầu nguyện tối đa 2.5s: mỗi giây hồi 4% máu, 8% mana. Bị tướng đánh là ngắt |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Xuyên Thấu:** đòn thường −12% kháng phép 3s | **Thánh Ý:** khiên nội tại +40% | **Thanh Tịnh:** P thêm 1.5% máu mỗi giây |
| **6** | **Kháng Bộc Phá:** có khiên S2 giảm 10% sát thương | **Thần Phạt:** S1 thêm 40% sát thương nếu địch thử lướt lúc bị trói | **Vội Vã:** P chỉ cần 1.5s |
| **9** | **Thanh Trừng:** kẻ trong S3 không nhận khiên mới 2s | **Cuồng Tín:** đứng trong S3 hút máu 12% mọi nguồn | **Cứu Rỗi:** khiên S2 nổ choáng 0.5s |
| **12** | **Tối Cao:** S4 mở thêm một Thánh Lễ dưới chân | **Phán Xét:** hồi máu dư thành sát thương chuẩn 30% quanh mình | **Hy Sinh** *(Võ Đài)*: khi gục, đồng minh hồi 25% máu, +15% sát thương 8s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Chuông nhỏ rung | Hạt sáng vàng | Vòng sáng nhỏ |
| S1 | Chuỗi hạt quấn tay | Dây sáng bay | Chuỗi hạt khóa chân; đồng minh thì kéo nhẹ |
| S2 | Ôm ngực | Vỏ sáng hoa huệ | Nổ cánh hoa trắng |
| S3 | Rung chuông | Thảm nến tròn mọc | Khiên địch bong như giấy |
| S4 | 0.4s, cánh sáng mở | Cột sáng ấm | Mưa lông vũ |

**🤖 Tự chơi** — Cự ly 5 đv, đánh **trong vùng S3 của mình**. Chuỗi: S1 trói → S3 đặt giữa hai người → đánh thường. S2 khi dưới 70% và địch xả chuỗi, đứng gần để vụ nổ trúng địch. S1 lên địch cũng là chiêu hồi máu, đừng để dành. P chỉ khi địch ở xa trên 8 đv hoặc bị trói. S4 khi dưới 40%, không chờ dưới 15%. Võ Đài: đứng sau đồng đội 3 đv, ưu tiên cứu.
**👁 Gặp Olivia** — Olivia **máu gốc thấp**, sống nhờ hồi và khiên: mang Thiêu Đốt, đồ giảm hồi máu hoặc phá khiên. Dồn sát thương lúc S2 và S4 vừa dùng xong. Kéo giao tranh **ra ngoài thảm nến**. Thấy quỳ cầu nguyện: ngắt ngay bằng bất cứ đòn gì. Võ Đài: giết Olivia trước.
