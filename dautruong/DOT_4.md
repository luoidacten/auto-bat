# ĐỢT 4 — SÚNG VÀ NỎ: Zero, Percy, Raven, Dr. Vector, Jack, Clint

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Khiên và hồi máu ghi "+5% máu tối đa" là máu tối đa của **người nhận**.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: xạ thủ, sát thủ, đấu sĩ dùng 320 +40; pháp sư dùng 400 +48.
> Mọi con số là khởi điểm, chưa đấu thử.
> **Luật băng đạn chung:** hết đạn thì tự nạp, thanh đạn hiện dưới chân. Địch nhìn thấy số đạn, nên AI được phép dựa vào đó.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Zero** | Xạ Thủ VL | 1400 +160 | 58 +3.2 | 26 +3.8 | 30 +1.4 | 0.70 +2.5% | 3.3 | 6.2 | Mana, băng 9 viên | `#9aa0a8` |
| **Percy** | Xạ Thủ VL | 1400 +160 | 48 +2.8 | 26 +3.8 | 30 +1.4 | 0.80 +3% | 3.6 | 6.0 | Mana | `#4ae0d0` |
| **Raven** | Xạ Thủ VL | 1350 +155 | 60 +3.4 | 24 +3.6 | 30 +1.3 | 0.68 +2.2% | 3.35 | 5.5 / 8.5 | Mana, trường 30 viên, ngắm 5 viên | `#6a7a9a` |
| **Dr. Vector** | Xạ Thủ PT | 1380 +158 | 52 +2.7 | 25 +3.7 | 30 +1.4 | 0.67 +2.5% | 3.3 | 6.5 | Mana, ổ 8 viên | `#40e0ff` |
| **Jack** | Xạ Thủ VL | 1450 +165 | 61 +3.3 | 27 +3.8 | 30 +1.4 | 0.70 +2.5% | 3.35 | 5.8 | Mana, ổ 6 viên | `#c0a080` |
| **Clint** | Đấu Sĩ VL | 1500 +170 | 64 +3.5 | 30 +3.9 | 31 +1.6 | 0.60 +1.5% | 3.5 | 3.4 | Mana, 2 viên | `#d0a060` |

---

## 1. ZERO — Điệp viên băng đạn
*Khóa một mục tiêu, bắn đủ 5 phát thì cú nhảy kế tiếp nạp đầy đạn.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Vũ Trang Hiện Đại** | — | Băng 9 viên, nạp 1.6s. Viên cuối cùng +50% sát thương |
| S1 | **Khóa Mục Tiêu** | 12→9 · 40 | Dấu 6s trong 9 đv: đòn thường lên nó +10→18%. Trúng 5 phát: S3 kế cường hóa |
| S2 | **Xả Băng** | 9→7 · 50 | Bắn hết đạn còn lại, mỗi viên 40→60% SMVL +8→20, rồi nạp |
| S3 | **Nhảy Lùi** | 13→10 · 45 | Lùi 3 đv, giảm 25% sát thương 1s. Cường hóa: lướt 5 đv hướng bất kỳ, nạp đầy đạn |
| S4 | **Băng Đạn Nổ** | 90/75/60 · 100 | Nạp ngay; 8s +40% tốc đánh, đạn +35/50/65% và nổ lan 1.5 đv. **Viên cuối mỗi băng** thêm 100/150/200 +45% SMVL |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Thay Đạn:** nạp 1.2s | **Gia Tốc:** +0.4 tầm | **Phản Ứng:** giảm sát thương S3 kéo dài 2s |
| **6** | **Áp Chế:** viên cuối S2 choáng 0.5s | **Khói:** S3 để khói, tàng hình 1.2s | **Khóa Họng Súng:** chỉ cần 4 phát |
| **9** | **Kích Nổ:** dùng lại S1 để nổ dấu 60 +10/cấp | **Quân Dụng:** S2 bỏ qua 25% giáp | **Đạn Chùm:** S2 tỏa quạt 60° |
| **12** | **Ám Sát:** S3 cường hóa hiện sau lưng mục tiêu | **Tuyệt Mật:** băng 14 viên, mỗi viên −10% | **Triệt Tiêu:** mục tiêu bị khóa nhận +12% mọi sát thương |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Súng ngang vai | Lửa đầu nòng vuông, vỏ đạn văng | Tia thép xám |
| S1 | Kính ngắm hiện trên mặt | Vòng khóa khép vào địch | 5 vạch quanh dấu đầy dần |
| S2 | Gạt chốt "cách" | Chớp liên tục, người trượt lùi | Loạt lỗ sáng |
| S3 | Khuỵu gối | Bật lùi, áo khoác bay | Cường hóa: vệt xanh, băng đạn mới lắp giữa không trung |
| S4 | Lắp băng đỏ | Đạn cam nổ tròn | Rung nhẹ mỗi viên |

**🤖 Tự chơi** — Cự ly 5.5–6.2 đv. Mở bằng S1, bắn đủ 5 phát. **S2 khi còn 6–9 viên** và địch bị khống chế hoặc vừa hết chiêu né. Còn 1–2 viên thì lùi nấp cột mà nạp. S3 cường hóa dùng để đổi góc, chưa cường hóa thì chỉ để thoát. S4 ngay khi băng sắp cạn. Cấm: S2 với dưới 3 viên, trừ khi giết được.
**👁 Gặp Zero** — Đếm đạn: lao vào **đúng lúc nạp 1.6s**. Bị khóa thì nấp cột cho hết 6s. Thấy S3 thường đã dùng là mở chuỗi.

---

## 2. PERCY — Trận địa nỏ
*Chạy rất nhanh, nhưng muốn đau phải dám đứng yên.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Dồn Dập** | — | Mỗi phát trúng +7% sát thương, tối đa 8 tầng; 2.5s không trúng thì mất hết |
| S1 | **Trận Địa Nỏ** | 12→8 · 50 | Đứng yên tối đa 4→6s: mỗi 0.2s bắn một tên vào địch trong 7 đv, 14→22% SMVL +4→10. Di chuyển là dừng |
| S2 | **Móc & Đạp** | 15→11 · 60 | Móc 7 đv kéo về, choáng 0.6s, 60→180 +50% SMVL, rồi đạp **đẩy 3.5 đv** |
| S3 | **Lướt Chiến Thuật** | 10→7 · 35 | Lướt 4 đv, dời cả trận địa theo |
| S4 | **Liên Châu** | 90/75/60 · 100 | 5s: đánh thường và trận địa bắn 3 tên, tên phụ 55/70/85%. Percy đứng yên thì +20% tốc đánh |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Bộ Đếm:** Dồn Dập giữ 4s | **Tầm Bắn:** +0.6 tầm | **Lách Trận:** S3 hồi nhanh hơn 1.5s |
| **6** | **Cáp Điện:** S2 trúng kẻ đang lướt choáng 1.1s | **Gia Cố:** rời trận địa vẫn bắn thêm 1.5s | **Gỉ Sét:** tên trận địa chậm 25% |
| **9** | **Bùng Nổ:** kết thúc S1 bắn pháo nón, **đẩy 2 đv** | **Lưới Điện:** S2 không kéo, trói 1.2s | **Móc Kép:** S2 dùng được 2 lần trong 4s, lần hai 50% |
| **12** | **Drone:** S3 thả drone 3s bắn hạ đạn | **Xuyên Phá:** tên xuyên mục tiêu | **Biến Hóa:** S1 không dừng khi đi, bắn chậm hơn 25% |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Nỏ tay kẹp khuỷu | Tên ngọc lam ngắn | Số tầng hiện trên nỏ |
| S1 | 0.3s, bung giá ba chân, vòng tầm hiện sàn | Nỏ xoay, mưa tên | Tia dày, vỏ tên chất đống |
| S2 | Nheo mắt | Dây cáp bắn, giật về | Đế giày in lên ngực địch |
| S3 | Bánh răng ở gót quay | Trượt, tóe lửa | Giá nỏ chạy theo |
| S4 | Lắp băng ba nòng | Ba vệt song song | Chớp liên hồi |

**🤖 Tự chơi** — Đánh thường gom 4 tầng → S1 → S3 dời khi địch áp sát. S2 dùng khi địch vào 3–6 đv; **quay lưng Percy vào giữa sân** để cú đạp hướng ra tường hoặc vực. S4 bật ngay sau khi mở S1. Cấm: mở S1 khi địch cận chiến trong 3 đv mà S2, S3 đều đang hồi.
**👁 Gặp Percy** — Hắn cắm nỏ: nấp cột, hoặc ra khỏi vòng 7 đv. S2 vừa dùng thì lao thẳng vào trận địa. Bắn trượt 2.5s là mất tầng, hãy câu giờ.

---

## 3. RAVEN — Hai khẩu súng, một con quạ
*Gần thì súng trường xé giáp, xa thì súng ngắm kết liễu. Raven đổi súng, con quạ đổi hình.*

| Ô | Hồi · Mana | 🔫 Súng Trường *(tầm 5.5, băng 30 viên, nạp 2s)* | 🎯 Súng Ngắm *(tầm 8.5, ổ 5 viên, nạp 2.5s)* |
|---|---|---|---|
| NT | — | **Áp Chế:** mỗi đòn là loạt 3 viên, tổng 108% SMVL, **vừa đi vừa bắn**. Trúng 4 loạt liên tiếp: địch chậm 20% 1s | **Càng Xa Càng Đau:** mỗi viên 160% SMVL, thêm tối đa 25% từ 7 đv. Phải đứng yên để bắn. Tốc đánh cố định 0.42, mỗi 1% tốc đánh thành 0.5% sát thương đòn thường |
| S1 | Trường 9→7 · 45<br>Ngắm 11→8 · 55 | **Xả Đạn:** 1.5s bắn 9 viên theo đường 6 đv, tổng 80→220 +80% SMVL. Vẫn đi được, chậm 20% | **Bắn Tỉa:** ngắm 0.75s, đường 14 đv, 100→280 +100% SMVL, tốn 1 viên. Mục tiêu có Dấu Quạ: xuyên cột, phá khiên |
| S2 | 16→12 · 50 *(chung)* | **Oca Chiến Đấu:** quạ xòe cánh dao, bám địch trong 7 đv suốt 7s. Mỗi giây mổ 12→30 +10% SMVL và giảm 3% giáp, tối đa 5 lần | **Oca Trinh Sát:** quạ mở mắt đỏ, lượn trên đầu địch trong 10 đv suốt 7s. Không gây sát thương; lộ tàng hình, chậm 15%, gắn **Dấu Quạ** |
| S3 | Trường 13→10 · 45<br>Ngắm 16→12 · 45 | **Phóng Lựu:** 5 đv, nổ 1.5 đv, 60→160 +40% SMVL, **đẩy 2 đv** ra khỏi tâm nổ | **Khói Ẩn Nấp:** lăn lùi 3 đv, để khói 2.5 đv 3s. Raven tàng hình trong khói; địch trong khói chỉ nhìn được 2 đv |
| S4 | 100/85/70 · 100 *(chung)* | **Bầy Quạ:** 5s không tốn đạn, +25/35/45% tốc đánh. Hai quạ phụ bay quanh Raven; mỗi loạt trúng, chúng lao vào gây 35/50/65 +16% SMVL | **Màn Đêm:** 5s tầm nhìn địch còn 40%, Raven tàng hình (nổ súng lộ 1s), sát thương +30/40/50%, Bắn Tỉa hồi ngay 1 lần; hạ gục trong Màn Đêm thì kéo dài thêm 3s |
| P | 4 *(không tốn mana)* | **Đổi sang Súng Trường** (0.35s): +20% tốc chạy 1.5s, loạt đầu bắn 5 viên thay vì 3 | **Đổi sang Súng Ngắm** (0.35s): trong 3s, phát đầu +25% sát thương; nếu là Bắn Tỉa thì chỉ ngắm 0.5s |

**Luật hai súng**
- Vào hiệp cầm Súng Ngắm. S1 và S3 của mỗi súng **hồi riêng**, súng đang cất vẫn hồi chiêu. S2 và S4 dùng chung lượt hồi.
- Súng cất đủ 3s thì **tự nạp đầy**.
- Đổi súng lúc Oca đang bay: quạ **biến hình ngay trên không** trong 0.4s, giữ nguyên mục tiêu và thời gian còn lại. Dấu Quạ và phần giáp đã giảm còn lại 2s.
- Oca có 250 +30/cấp máu ở cả hai hình, mất thì phải chờ S2 hồi.
- Đổi súng khi đang có S4: S4 giữ nguyên loại đã bật, hai quạ phụ không biến hình. Tàng hình và sát thương thêm của Màn Đêm dùng được với cả Súng Trường.
- Loạt súng trường tính là **1 đòn**: một lần chí mạng, một lần nội tại trang bị.

| Cấp | 🔫 Nhánh Trường | 🎯 Nhánh Ngắm | 🐦 Nhánh Quạ |
|---|---|---|---|
| **3** | **Băng Lớn:** băng 42 viên, Xả Đạn bắn 12 viên (+20% sát thương) | **Sơ Tốc Cao:** đạn tỉa nhanh hơn 50% | **Lông Thép:** Oca +40% máu, ở thêm 2s |
| **6** | **Lựu Choáng:** Phóng Lựu làm choáng 0.5s | **Cắt Gân:** tỉa trúng kẻ có Dấu Quạ trói 0.8s | **Biến Hình Bạo:** quạ biến hình thì nổ 1.5 đv: 40 +6/cấp, chậm 30% 1s |
| **9** | **Vừa Tiến Vừa Bắn:** Xả Đạn không còn chậm chân, +20% tốc chạy | **Khói Thần Kinh:** địch vào khói câm lặng 0.75s | **Mắt Quạ:** kẻ bị quạ bám nhận +8% sát thương từ Raven |
| **12** | **Xung Kích:** Súng Trường xuyên người, kẻ sau nhận 60%; 8 loạt trúng thì Phóng Lựu hồi ngay | **Vô Hình:** bắn khi tàng hình không lộ phát đầu; Bắn Tỉa hạ gục thì hồi ngay | **Oca Song Hình:** quạ có cả hai tác dụng cùng lúc, mổ còn 60% sát thương |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đổi súng | Súng cũ quăng ra lưng, súng mới bật lên tay | Áo choàng xoay che nửa người; Oca gập lại rồi bung hình mới | Tiếng khóa nòng "cạch" |
| Đánh thường | Trường: súng ngang hông / Ngắm: quỳ, súng dài tì vai | Ba chớp cam liền / một vệt khói xanh xám | Tia lửa nhỏ / càng xa tia càng dài |
| S1 | Trường: chân trụ, vai rung / Ngắm: tia đỏ mảnh dần rõ | Dòng đạn cam quét / một vệt trắng xuyên sân | Vỏ đạn rơi rào / khựng mạnh, một vỏ rơi "keng" |
| S2 | Huýt sáo | Quạ cánh dao, vệt cam / quạ mắt đỏ, vòng quét | Lông thép bật / vòng mắt đỏ trên đầu địch |
| S3 | Bật nắp ống phóng / kéo chốt bằng răng | Quả lựu xoay vòng cung / khói xám cuộn | Nổ cam / chỉ còn hai mắt sáng |
| S4 | Giơ tay gọi / mũ trùm kéo xuống | Ba quạ xoáy quanh người / rèm đêm khép từ rìa màn hình | Lông quạ rơi |

**🤖 Tự chơi**
- **Chọn súng theo khoảng cách:** trên 6.5 đv cầm Ngắm, dưới 5 đv cầm Trường, ở giữa thì giữ súng đang cầm để không đổi liên tục.
- **Mở trận xa:** S2 Trinh Sát → chờ Dấu Quạ → Bắn Tỉa → bắn thường. Địch lọt vào 5 đv thì P sang Trường.
- **Bị áp sát:** P sang Trường → Phóng Lựu vào giữa hai người để đẩy địch ra → Xả Đạn. Địch bị đẩy ra trên 6 đv thì P sang Ngắm, phát đầu +25%.
- **Hết đạn:** P sang súng kia, đừng đứng nạp.
- **Săn mép:** địch đứng gần tường hoặc vực thì đổi Trường, đặt lựu **phía trong** để đẩy ra ngoài.
- **S4:** Bầy Quạ khi địch trong 5 đv và đã hết chiêu lướt. Màn Đêm khi địch bắn xa, hoặc khi mình thấp máu.
- **Cấm:** cầm Ngắm khi địch dưới 3 đv, trừ khi P đang hồi; Bắn Tỉa khi có cột ở giữa mà địch chưa có Dấu Quạ; tung S2 Trinh Sát khi Bắn Tỉa còn hồi trên 4s.

**👁 Gặp Raven** — **Nhìn con quạ là biết súng:** cánh dao là Trường, mắt đỏ là Ngắm. Gặp Ngắm: nấp cột và áp sát, thấy tia đỏ thì đổi hướng ngang ở **0.2s cuối**; đã có Dấu Quạ thì cột vô dụng. Gặp Trường: lùi quá 6 đv hoặc vòng sau cột, giữ mình không nằm giữa quả lựu và mép sân. Vào mạnh nhất là **ngay sau khi Raven đổi súng**, vì 4s kế không đổi lại được. Bắn hạ Oca nếu dưới 3 đòn.

---

## 4. DR. VECTOR — Kỹ sư laser
*Tia bắn là trúng ngay. Đừng để anh ta tính xong.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Laser Gun** | — | Đòn thường là tia tức thời, xuyên thẳng hàng (kẻ sau 60%). +15% chí mạng gốc. Ổ 8 viên, nạp 1.8s. **Đòn Phép:** mỗi đòn thường thêm 12 +2/cấp +30% SMPT. Đòn Phép **chí mạng được**, ×1.5 |
| S1 | **Tái Kích** | 12→9 · 45 | Nạp đầy ngay; 3 phát kế +20→36% sát thương, phát 3 chắc chắn chí mạng |
| S2 | **Radar** | 16→12 · 50 | Khiên 80→220 +30% SMPT +5% máu tối đa, 3s, +25% tốc chạy 2s, lộ tàng hình 4s, ảo ảnh địch đứng hình 2s; tầm +1.5 đv trong 4s |
| S3 | **Bom Từ Tính** | 15→11 · 55 | Ném 7 đv, nổ 2.5 đv: 60→180 +45% SMPT, choáng 0.8s, nhận thêm 10→18% sát thương 3s; cấm lướt 1.5s |
| S4 | **Pháo Hư Không** | 100/85/70 · 100 | Đứng yên tụ 0.7s, tia dài 14 đv rộng 1.5 đv: 500/725/950 +145% SMPT, bỏ qua 30% kháng phép. **Giữ tụ thêm** tối đa 0.8s: tới +35% sát thương |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Tụ Quang:** nạp 1.3s | **Tuyệt Đối:** +12% chí mạng | **Gia Tốc:** S2 +45% tốc chạy |
| **6** | **Vực Từ:** S3 để vùng cấm lướt 3s | **Xung Điện:** khiên S2 vỡ thì chậm 50% quanh 3 đv | **Tăng Cường:** S1 cường hóa 4 phát |
| **9** | **Triệt Tiêu:** S2 xóa ảo ảnh địch | **Hút Năng Lượng:** chí mạng hồi 12 mana | **Xuyên Hoàn Hảo:** kẻ sau nhận 90% |
| **12** | **Hyper-Beam:** S4 tụ 0.4s | **Siêu Cự Ly:** S2 tầm +3 đv | **Lượng Tử:** S1 xuyên 40% kháng phép |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Thấu kính xoay | Tia lam mảnh, có ngay | Chấm cháy, phương trình lóe |
| S1 | Lắp pin | Ba viên sáng hơn | Chí mạng: tia vỡ như lăng kính |
| S2 | Gõ cổ tay | Vòng quét xanh lan sàn | Bóng ẩn hiện viền đỏ |
| S3 | Tung quả cầu | Cầu hút sắt vụn | Lưới từ xanh ép xuống |
| S4 | Cắm chân máy, lưới tọa độ khóa địch | Cột laser | Trắng màn, vệt cháy trên sàn |

**🤖 Tự chơi** — Cự ly 6 đv. Chuỗi: S3 trúng → S1 → 3 phát → S4 nếu địch còn choáng 0.4s trở lên. S2 bật khi có tàng hình, khi bị áp sát, hoặc cần thêm tầm để kết liễu. Hết đạn thì dùng S1, đừng nạp tay. Cấm: S4 lúc địch tự do di chuyển và trên 25% máu.
**👁 Gặp Dr. Vector** — Tia không né được, nên **dùng cột**. Bom S3 bay cong, bước ngang. Thấy lưới tọa độ và chân máy: vòng ra bên hông ngay. Đánh vào nhịp nạp đạn khi S1 đang hồi.

---

## 5. JACK "SÁU LỖ" — Tay chơi xúc xắc
*Mỗi băng đạn là một ván bạc.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Gieo Xúc Xắc** | — | Ổ 6 viên, nạp 1.8s, mỗi lần nạp gieo: ⚀ mất 3% máu · ⚁–⚄ cả ổ +5/10/15/20% · ⚅ cả ổ chí mạng |
| S1 | **Quạt Cò** | 9→7 · 45 | Xả hết đạn hình nón 4.5 đv, mỗi viên 8→24 +40% SMVL |
| S2 | **Cò Quay Nga** | 14→10 · 50 | Một trong 6 phát kế là Viên Định Mệnh: 120→320 +120% SMVL, choáng 0.8s |
| S3 | **Lăn Né** | 11→8 · 35 | Lăn 3.5 đv, né sát thương 0.25s, nhét 2 viên |
| S4 | **Nhà Cái Trả Thưởng** | 90/75/60 · 100 | Nạp ngay ổ ⚅; 7s mọi ổ đều là ⚅, thêm 30/45/60% sát thương. **Cược mạng:** bấm khi dưới 35% máu thì thêm 20% nữa và hút máu 15% |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Chuyên Nghiệp:** ⚀ không mất máu | **Thay Đạn:** +30% tốc chạy khi nạp | **Đạn Nặng:** đòn thường +8% |
| **6** | **Tăng Tỷ Lệ:** ⚅ gấp đôi cơ hội | **Xả Hết Vốn:** viên cuối S1 choáng 0.5s | **May Mắn:** mỗi phát trượt của S2 cho khiên 30 +5/cấp +1.5% máu tối đa |
| **9** | **Liều Lĩnh:** S3 nạp đầy và bắn vòng quanh 3 đv | **Bắn Nhanh:** S1 thành 3 viên thẳng tầm 7 đv, Jack tự lùi 2 đv | **Tẩy Bài:** ⚀ được gieo lại |
| **12** | **Tất Tay:** dưới 40% máu +25% chí mạng | **Gian Lận:** ổ 8 viên, luôn ⚂ trở lên | **Mạng Thứ Hai:** đòn chí tử lùi 5 đv, còn 1 máu và khiên 150 +5% máu tối đa (1 lần mỗi trận) |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Nạp đạn | Ổ quay, xúc xắc 3D lăn trên đầu 0.4s | Mặt số to, màu theo kết quả | ⚅: pháo giấy vàng; ⚀: mặt méo |
| S1 | Tay trái đặt lên búa | Sáu chớp liền | Khói phủ nòng |
| S2 | Quay ổ sát tai, cười | Mỗi phát trượt "tách" | Trúng: khựng mạnh, chữ "TRÚNG SỐ" |
| S3 | Giữ mũ | Lăn, mũ rơi rồi đội lại | Bụi |
| S4 | Tung đồng xu | Đèn sòng bạc sáng quanh | Xu vàng rơi |

**🤖 Tự chơi** — Cự ly 4–5.5 đv. Đọc xúc xắc: ⚄⚅ thì áp vào xả; ⚀⚁ thì bắn cầm chừng cho hết ổ. S2 bật khi ổ **vừa nạp đầy**. S1 khi địch trong 3 đv hoặc bị khống chế. S4 khi địch dưới 60%. Cấm: S1 khi đang chờ Viên Định Mệnh và địch ở xa.
**👁 Gặp Jack** — Xúc xắc ⚅ (đạn vàng): nấp cột tới khi hết ổ. ⚀: lao vào. Sau Quạt Cò có 1.8s nạp là lúc phạt.

---

## 6. CLINT — Súng ghém giật bay
*Hai viên đạn, sát mặt mà bắn. Lực giật cũng là đôi chân.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Hai Viên Đạn** | — | Đòn thường là chùm nón 3.4 đv: dưới 1.8 đv ×1.4, rìa ×0.8. Khóa 2 viên, tự nạp 1.1s mỗi viên. % tốc đánh thành % SMVL |
| S1 | **Báng Súng** | 7→5 · 35 | Nện 1.8 đv: 60→180 +50% SMVL, chậm 35% 1.5s, nạp 1 viên |
| S2 | **Nạp Khẩn Cấp** | 12→9 · 45 | Ném vỏ đạn 5 đv: choáng 0.5s; nạp 2 viên, phát kế chí mạng |
| S3 | **Bắn Nhảy** | 13→9 · 50 | Bắn xuống sàn: 60→180 +50% SMVL quanh 2 đv, **đẩy 1.5 đv**; Clint bay 5 đv, qua được cột |
| S4 | **Dragon's Breath** | 90/75/60 · 100 | 2 viên đạn rồng trong 8s: mỗi phát nón 6 đv, 270/400/530 +100% SMVL, **trong 2.5 đv ×1.3**, thiêu 3s, **đẩy 2.5 đv** |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Cò Kép:** nạp 0.85s | **Báng Thép:** S1 rộng hơn 30% | **Phản Lực:** S3 xa hơn 30% |
| **6** | **Dập Lửa:** S3 choáng 0.5s kẻ dưới chân | **Vỏ Đạn Mù:** S2 choáng 0.8s | **Nạp Kép:** S1 trúng nạp 2 viên |
| **9** | **Đoạt Mệnh:** S1 thành tọng họng súng, **đẩy 2.5 đv** | **Dậm Gót:** sau S3 dùng lại để bổ xuống địch 4 đv | **Hạt Chì:** bắn sát người choáng 0.3s (mỗi 5s) |
| **12** | **Bất Tận:** S4 có 3 viên | **Cỡ Lớn:** S2 nạp 1 viên đặc chế ×1.8 | **Thợ Săn:** +0.8 tầm, rìa không giảm sát thương |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Kẹp súng ngang hông | Chùm lửa cam ngắn, vai giật | Sát mặt: khựng mạnh, khói đen |
| S1 | Xoay ngược súng | Nện ngang | Răng rắc, sao |
| S2 | Bẻ gập nòng | Hai vỏ đạn văng | "Cách-cách" |
| S3 | Chĩa xuống sàn | Nổ dưới chân, bay vòng cung | Vòng cháy |
| S4 | Thổi nòng, mắt rồng sáng | Đầu rồng lửa phun nón | Địch cháy bay lùi |

**🤖 Tự chơi** — Lao vào 1–1.8 đv, bắn 2 phát, S1 nạp, bắn tiếp, rồi **S3 bay ra**. Hết đạn mà S1, S2 đều hồi thì lùi 2s. S4 dùng khi địch đứng giữa mình và vực hoặc tường. Cấm: bắn khi địch xa trên 3 đv, trừ khi kết liễu.
**👁 Gặp Clint** — Giữ **ngoài 4 đv**. Hắn vừa bắn 2 phát: có khoảng 1.1s an toàn. Thấy mắt rồng: đừng đứng quay lưng ra vực.
