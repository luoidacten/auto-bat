# ĐỢT 8 — THIẾU NỮ PHÉP THUẬT VÀ PHÙ THỦY: Mira, Seren, Rinne, Aurelia, Kurena, Mochi

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Khiên và hồi máu ghi "+5% máu tối đa" là máu tối đa của **người nhận**.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: xạ thủ, sát thủ, đấu sĩ dùng 320 +40; pháp sư dùng 400 +48.
> Mọi con số là khởi điểm, chưa đấu thử.

## Luật chung: Ngọc Linh Hồn và Hóa Phù Thủy
Cả sáu tướng dùng chung. Mỗi người có **hai bộ chiêu**: thiếu nữ và phù thủy.

**Thanh Ô Uế 0–100**, đầu mỗi hiệp về 0, vẽ thành viên ngọc đeo trên người sẫm dần.
- **Tăng:** +0.6 cho mỗi 1% máu tối đa bị mất; mỗi S4 cộng số ghi ở từng tướng; vài chiêu khác có ghi riêng.
- **Giảm:** mỗi 10s một **Hạt Thanh Tẩy** mọc cách tướng 4 đv, tồn tại 6s. Thiếu nữ nhặt: −20. **Địch giẫm lên thì vỡ**, nên cả hai cùng phải để ý.

**Đầy 100 thì hóa phù thủy:**
1. 1.2s biến hình, miễn sát thương; ngọc vỡ, kết giới riêng phủ lên sàn. Chỉ đổi hình nền: cột, tường và vực vẫn thấy rõ.
2. Hồi 25% máu tối đa, xóa mọi khống chế. Bộ chiêu đổi thành **NT + W1 + W2 + W3**, cấp bằng cấp S1–S3; không dùng mana. Chỉ số thường giữ nguyên trừ chỗ ghi khác.
3. **Không quay lại trong hiệp đó.** Từ lúc biến, tự mất 2% máu tối đa mỗi giây; phần tự mất này dừng ở 1 máu, nên phù thủy chỉ gục khi bị đánh trúng. Phải thắng nhanh.
4. Hiệp sau trở lại thiếu nữ, Ô Uế về 0.

**🤖 AI quản Ô Uế:** đang thắng máu trên 15% thì đi nhặt hạt, giữ dưới 80. Đang thua, dưới 35% máu, S4 đã hồi: **chủ động dùng S4 để hóa**. Không để chết với Ô Uế từ 85 trở lên mà chưa hóa. Sau khi hóa: không lùi, không câu giờ.
**👁 Gặp thiếu nữ:** ngọc còn sáng thì đấu bình thường và **giẫm hạt**. Ngọc trên 70: hoặc dồn chết hẳn trong một lượt, hoặc ngừng đánh lẻ. Đã hóa phù thủy: **chạy và thủ**, phù thủy tự mất máu; chỉ đánh khi nó dưới 25%.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Mira** | Xạ Thủ PT | 1380 +158 | 52 +2.8 | 24 +3.6 | 30 +1.5 | 0.68 +2.2% | 3.35 | 6.2 | Mana | `#ffd6f0` |
| **Seren** | Xạ Thủ PT | 1350 +155 | 50 +2.6 | 24 +3.6 | 30 +1.4 | 0.68 +2.5% | 3.45 | 5.8 | Mana | `#a7a3c9` |
| **Rinne** | Sát Thủ VL | 1450 +165 | 60 +3.3 | 28 +3.7 | 31 +1.6 | 0.74 +2.8% | 3.65 | 1.6 | Không dùng | `#6fb8ff` |
| **Aurelia** | Xạ Thủ PT | 1400 +160 | 54 +2.9 | 25 +3.6 | 31 +1.5 | 0.66 +2.3% | 3.35 | 5.5 | Mana | `#ffcf5a` |
| **Kurena** | Đấu Sĩ VL | 1500 +170 | 61 +3.4 | 30 +3.8 | 31 +1.7 | 0.70 +2.5% | 3.55 | 2.4 | Mana | `#e8443a` |
| **Mochi** | Pháp Sư Dồn Dame | 1380 +158 | 52 +2.8 | 24 +3.6 | 30 +1.5 | 0.64 +1.6% | 3.4 | 5.2 | Mana | `#ff9ec8` |

---

## 1. MIRA — Cung hy vọng
*Mũi tên nở thành sao. Người ít sa ngã nhất, và đáng sợ nhất khi sa ngã.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Mũi Tên Hy Vọng** | — | **Đòn Phép:** mỗi đòn thường thêm 10 +2/cấp +22% SMPT. Đòn thứ 3 tách 4 tia quanh địch, tổng 20 +4/cấp +25% SMPT. Ô Uế tăng chậm hơn 25% |
| S1 | **Tên Xuyên Sáng** | 7→5 · 45 | Đường 9 đv xuyên: 70→210 +55% SMPT, tới cuối đường tách 4 tia, mỗi tia 25% |
| S2 | **Vòng Tên** | 11→8 · 50 | 12 tên quanh mình, 3.5 đv: 60→180 +40% SMPT, **đẩy 1.5 đv** |
| S3 | **Bước Sáng** | 13→10 · 45 | Lướt 3.5 đv, 3 đòn kế +20% tốc đánh và chậm 20% |
| S4 | **Nguyện Ước Cuối Cùng** | 90/75/60 · 100 · **+40 Ô Uế** | Mưa tên bám theo địch 2.5s: tổng 300/450/600 +100% SMPT, chậm 25% |

**Phù thủy: Thiên Đường Đen** — khổng lồ, tốc chạy còn 2.4, +60% Kháng Đẩy, đòn thường thành sóng 3 đv.
| NT | W1 | W2 | W3 |
|---|---|---|---|
| **Cứu Rỗi:** hút nhẹ địch về mình, mạnh dần mỗi giây; đạn nhỏ trong 2 đv bị nuốt | **Bàn Tay Trắng** (6s): đường 8 đv, 100→260 +60% SMPT, kéo về 3 đv | **Vòng Ôm** (9s): báo 0.7s quanh 3.5 đv, 120→320 +70% SMPT, trói 1s | **Mưa Ngược** (12s): 6 cột tối trồi từ sàn, mỗi cột 60→160 +30% SMPT |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Tên Dẫn Lối:** tia tách tự đuổi địch | **Chữa Lành:** mỗi tia trúng hồi 6 +1/cấp +0.3% máu tối đa | **Liên Tiễn:** cứ 2 đòn là tách |
| **6** | **Vòng Kép:** S2 bắn 2 vòng, vòng sau 40% | **Lan Tỏa:** mỗi S1 trúng −6 Ô Uế | **Ánh Mắt:** S3 lộ tàng hình 3s |
| **9** | **Ghim Sao:** S1 đập trúng tường sau lưng địch thì trói 0.7s | **Hộ Mệnh:** dưới 20% máu, Ô Uế về 0, hồi 15% máu (1 lần mỗi hiệp) | **Sao Băng:** tia tách +50% |
| **12** | **Hy Vọng Trọn Vẹn:** không bao giờ hóa; S4 +35% | **Tuyệt Vọng:** phù thủy không tự mất máu nhưng chỉ sống 9s | **Sức Hút:** Cứu Rỗi mạnh gấp rưỡi |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S1 | Cung sáng nở như cành hoa | Vệt hồng trắng, đuôi bụi sao | Sao nở 4 cánh |
| S2 | Xoay váy | Vòng tên như pháo hoa | Vòng đẩy |
| S3 | Nhón chân | Cầu ánh sáng ngắn | |
| S4 | Bắn một tên lên trời | Trời mở vòng ma trận hồng | Mưa sáng |
| Hóa | Ngọc nứt, hồng thành đen | Rễ và váy khổng lồ trồi, sân thành trời hoàng hôn | Im lặng 0.3s |

**🤖 Tự chơi** — Cự ly 5.5–6 đv. S1 bắn khi địch đứng trước tường. S2 chỉ để đẩy kẻ áp sát. S4 khi địch bị chậm. Phù thủy: đứng giữa sân, W1 kéo → W2 trói → W3.
**👁 Gặp Mira** — Áp sát sau khi S2 vừa dùng. Phù thủy: chạy **vòng tròn ở rìa**, càng ở lâu lực hút càng mạnh nên giữ chiêu lướt cho giây thứ 8 trở đi.

---

## 2. SEREN — Người dừng đồng hồ
*Trong lúc bạn đứng im, sáu viên đạn đã xếp hàng trước mặt.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Khiên Đồng Hồ** | — | Mỗi 8 đòn thường trúng: đòn kế **ngưng thời** địch 0.6s. Kẻ vừa bị ngưng miễn ngưng 5s (tính cả S4). **Đòn Phép:** mỗi đòn thường thêm 12 +2/cấp +28% SMPT. Địch đang bị ngưng thời: ×1.5 |
| S1 | **Bom Hẹn Giờ** | 8→6 · 45 | Ném 6 đv, nổ sau 1.5s hoặc ngay khi ngưng thời kết thúc: 2 đv, 80→240 +50% SMPT |
| S2 | **Súng Ba Nòng** | 9→7 · 50 | Quạt 5 đv 3 viên, mỗi viên 40→110 +26% SMPT, viên sau cùng mục tiêu 60% |
| S3 | **Tua Lại** | 16→12 · 55 · **+8 Ô Uế** | Về vị trí 2s trước, hồi 40→60% máu vừa mất trong 2s |
| S4 | **Mưa Đạn Thời Gian** | 100/85/70 · 100 · **+30 Ô Uế** | Báo 0.5s quanh 6 đv: ngưng thời 1.2/1.4/1.6s; Seren xếp 12 viên quanh địch, hết giờ cùng bay: tổng 300/450/600 +90% SMPT |

**Phù thủy: Đoàn Rước Đêm** — +20 giáp và kháng phép, 6 búp bê nối đuôi theo đúng đường vừa đi.
| NT | W1 | W2 | W3 |
|---|---|---|---|
| **Thế Thân:** búp bê cuối chịu thay 40% mỗi đòn (mỗi con 120 +20/cấp máu); chạm búp bê: 30 +5/cấp, chậm 30% | **Kim Đồng Hồ** (6s): quét 360° 3 đv, 90→250 +55% SMPT | **Diễu Hành** (10s): lao 7 đv, cả đoàn đi theo, ai bị đâm choáng 0.8s | **Giờ Chết** (14s): ngưng thời 0.8s kẻ đang trong vòng búp bê |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Nhịp Kim Giây:** nội tại mỗi 6 đòn | **Bom Đôi:** S1 có 2 lượt | **Bước Thời Gian:** sau ngưng +30% tốc chạy 2s |
| **6** | **Kim Đồng Hồ:** đánh kẻ bị ngưng +40% | **Bom Dính:** S1 trúng thì bám người | **Tua Sâu:** S3 về 3s trước |
| **9** | **Đồng Hồ Vỡ:** mỗi lần ngưng thời −8 Ô Uế | **Đạn Dày:** S2 5 viên | **Kẹt Kim:** hết ngưng thời, chậm 40% 1.5s |
| **12** | **Vòng Lặp:** đòn chí tử thì tua 3s, còn ít nhất 20% máu, **+50 Ô Uế** (1 lần mỗi hiệp) | **Thêm Tùy Tùng:** 9 búp bê | **Ngưng Lâu:** S4 +0.4s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S2 | Súng rút từ khiên đồng hồ | Tia tím xám | Kim số nhỏ |
| S1 | Vặn dây cót | Bom kêu tích tắc, vòng đỏ khép | Nổ tím, bánh răng văng |
| S3 | Khiên quay ngược | Bóng mờ kéo người lùi | |
| S4 | Khiên khép "cạch" | **Cả sân xám**, chỉ Seren có màu; đạn treo giữa không | Màu trở lại, 12 vệt cùng đâm |
| Hóa | Đồng hồ cát cạn | Đoàn búp bê đen bước ra theo nhịp trống | |

**🤖 Tự chơi** — Cự ly 5–5.5 đv. **S1 trước, rồi mới ngưng thời**, để bom nổ đúng lúc hết ngưng. Đếm đòn thứ 8 để ngắt chiêu tụ của địch. S3 khi vừa mất trên 20% máu trong 2s. S4 khi địch vừa hết chiêu lướt.
**👁 Gặp Seren** — Bom dưới chân: ra khỏi vòng **trước** đòn thứ 8 của cô ấy. Khi S4 báo 0.5s: lướt ra ngoài 6 đv. Phù thủy: phá búp bê trước, đừng để bị quấn vòng.

---

## 3. RINNE — Kiếm lượt xuyên tường
*Đâm vào tường, bật ra, xuyên qua người. Rồi lại đâm vào tường phía bên kia.*

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Hồi Phục** | — | Chiêu trúng hồi 2% máu tối đa, và **+2 Ô Uế** mỗi lần hồi |
| S1 | **Kiếm Lượt** | 7→5 | Lao xuyên 5 đv: 60→180 +60% SMVL. **Chạm tường, cột hoặc Tường Kiếm:** khựng 0.15s rồi được lao ngay lượt nữa, tối đa 3 lượt; lượt sau 65% |
| S2 | **Tường Kiếm** | 12→9 | Cắm tường kiếm rộng 2 đv **sau lưng địch**, 2.5s: tường thật, địch bị đẩy vào vẫn choáng. Ai chạm nhận 40→120 +30% SMVL |
| S3 | **Gạt Nước** | 13→10 | 0.8s né mọi đòn thường, giảm 40% sát thương chiêu; chém trả 60→180 +50% SMVL |
| S4 | **Kiếm Vũ Chiều Tà** | 90/75/60 · **+30 Ô Uế** | 6 lượt chém từ 6 hướng quanh địch trong 5 đv, không thể bị chọn 1.5s: tổng 300/450/600 +120% SMVL |

**Phù thủy: Nhà Hát Tiên Cá** — chậm lại (tốc chạy 3.0), tầm 2.6, +25% sát thương đòn thường.
| NT | W1 | W2 | W3 |
|---|---|---|---|
| **Dàn Nhạc:** 4 nhạc công ở 4 góc (200 +25/cấp máu), mỗi 2.5s một sóng âm 2 đv: 30 +5/cấp | **Bánh Xe** (5s): lăn 9 đv, bật tường 1 lần, 90→250 +60% SMVL, **đẩy 2 đv** | **Đại Kiếm** (8s): bổ 4 đv, 120→320 +90% SMVL | **Khúc Cao Trào** (14s): mọi nhạc công cùng nổ sóng 4 đv, 80→220, choáng 0.7s |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Lượt Kép:** mỗi lượt chém 2 nhát, nhát sau 35% | **Vô Ảnh Bộ:** đang lao giảm 50% sát thương | **Kiếm Sắc:** Tường Kiếm gây gấp đôi |
| **6** | **Liên Lượt:** S1 tối đa 5 lượt | **Lồng Kiếm:** S2 cắm 2 bức trước và sau | **Thủy Lực:** S3 chém trả choáng 0.5s |
| **9** | **Thân Bất Hoại:** nội tại hồi 3.5% | **Cắt Dây:** lượt thứ 3 cấm hồi máu 3s | **Nhanh Gọn:** đủ 3 lượt trúng hoàn 40% hồi S1 |
| **12** | **Chấp Nhận Bóng Tối:** phù thủy chỉ mất 1% máu mỗi giây | **Không Hối Tiếc:** không bao giờ hóa; S2 hồi nhanh gấp đôi | **Hòa Tấu:** 6 nhạc công |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | Kiếm chĩa thẳng, chân đạp tường | Vệt xanh thẳng tắp, áo choàng thành dải | Vết cắt nước, nốt nhạc văng |
| S2 | Phất áo, kiếm tuôn ra | Hàng kiếm cắm "cheng cheng" | Tường ánh lam |
| S3 | Nghiêng mình | Nước tạt | Tia trả đòn |
| S4 | Trời hoàng hôn, mây cam | 6 vệt đan thành sao | Vết sao nổ trễ |
| Hóa | Một giọt nước mắt rơi | Màn nhung đỏ mở, hiệp sĩ mang đuôi cá | Dàn nhạc nổi lên |

**🤖 Tự chơi** — Đứng sao cho **địch nằm giữa mình và tường gần nhất**, cách tường dưới 5 đv. Không có tường thì S2 trước, S1 sau. Chuỗi: S2 → S1 → S1 ngược → S1 → S3 khi địch đánh trả. Sàn vực trống: **không S1 về phía vực nếu chưa có Tường Kiếm**.
**👁 Gặp Rinne** — Đứng giữa sân. Tường Kiếm hiện sau lưng: bước ngang ra khỏi đường thẳng Rinne – tường. Mang giảm hồi máu. Phù thủy: giết 1–2 nhạc công rồi chạy.

---

## 4. AURELIA — Ruy băng hỏa mai
*Rót trà, buộc nơ, và một trăm khẩu súng.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Hàng Súng** | — | Mỗi chiêu đặt 1 súng hỏa mai cạnh mình (tối đa 5, 12s, 1 đòn là vỡ). Khi Aurelia đánh thường trúng, súng gần nhất bắn theo: 25 +5/cấp +20% SMPT rồi biến mất. **Đòn Phép:** mỗi đòn thường thêm 8 +1.5/cấp +15% SMPT, có súng hay không cũng được |
| S1 | **Ruy Băng Trói** | 11→8 · 50 | 7 đv: 70→190 +50% SMPT, trói 0.9→1.2s |
| S2 | **Loạt Đạn** | 9→7 · 50 | Mọi súng bắn cùng lúc 8 đv: mỗi súng 45→125 +25% SMPT, viên sau cùng mục tiêu 60%. Không có súng thì gọi 2 khẩu |
| S3 | **Đu Ruy Băng** | 13→10 · 45 | Đu tới tường, cột hoặc điểm trong 5 đv; ruy băng chắn 60→180 +30% SMPT 2s |
| S4 | **Đại Pháo Ruy Băng** | 100/85/70 · 100 · **+35 Ô Uế** | Báo 0.8s, đường 14 đv rộng 2: 375/550/725 +115% SMPT, **đẩy 3 đv** |

**Phù thủy: Tiệc Trà Cô Đơn** — nhỏ xíu, khó trúng, +25% tốc chạy; không gây nhiều sát thương thân.
| NT | W1 | W2 | W3 |
|---|---|---|---|
| **Khách Không Được Về:** dây nối với địch 6 đv; đi xa hơn bị kéo lại 1.5 đv (mỗi 2s). Dây chịu 5 đòn thường thì đứt, 4s sau nối lại | **Mời Trà** (5s): tách trà nóng 6 đv, 80→220 +55% SMPT, thiêu 3s | **Thị Nữ** (10s): 3 thị nữ (150 máu) bám địch, chậm 30%, mỗi con nổ 40→110 | **Thắt Nơ** (13s): siết dây, kéo thẳng địch vào 2 đv, trói 1.2s, 100→280 +60% SMPT |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Hỏa Mai Bền:** súng sống 20s | **Trà Chiều:** mỗi 8s −8 Ô Uế, hồi 3% máu | **Ruy Băng Dài:** S1 8.5 đv |
| **6** | **Lưới Ruy Băng:** 2 súng cách dưới 5 đv có dây giăng, chạm bị chậm 40% | **Kéo Nơ:** S1 kéo địch về 2 đv | **Bắn Bồi:** nội tại 2 súng cùng bắn |
| **9** | **Thao Diễn:** tối đa 8 súng | **Kén Cứu Rỗi:** dưới 25% máu vào kén 1.2s, hồi 12% (1 lần mỗi hiệp) | **Hỏa Mai Nặng:** S2 đủ 5 viên choáng 0.6s |
| **12** | **Đại Pháo Đôi:** S4 bắn thêm phát hai 40% sau 0.6s | **Dây Bền:** dây chịu 9 đòn | **Chủ Tiệc:** 5 thị nữ |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Bắn một khẩu rồi vứt đi, rút khẩu khác từ váy | Khói trắng | Súng cạnh bắn theo |
| S1 | Cởi nơ cổ | Ruy băng vàng xoắn | Buộc thành nơ trên người địch |
| S2 | Giơ tay "chuẩn bị" | Hàng súng nổ từ trái qua phải | Khói dày |
| S4 | Ruy băng cuộn thành đại pháo, tách trà trên tay | Một cột vàng | Địch bay, Aurelia nhấp trà |
| Hóa | Tách trà rơi vỡ | Người thu lại thành búp bê nhỏ | Bàn tiệc hiện khắp sàn |

**🤖 Tự chơi** — Cự ly 5 đv. Gom 4 súng → S1 trói → S2 → S4. **S4 chỉ bắn vào địch đang bị trói**, ưu tiên khi sau lưng nó là vực hoặc tường. S3 đu khi bị áp sát. Phù thủy: chạy vòng ngoài, để dây và thị nữ làm việc, W3 khi địch bị chậm.
**👁 Gặp Aurelia** — Đánh vỡ súng mỗi khi tiện. Dưới 2 súng là lúc lao vào. Phù thủy: đánh **đứt dây trước** (5 đòn), rồi đi xa.

---

## 5. KURENA — Thương xích đỏ
*Ăn vặt, ném móc, lao vào. Chiến đấu một mình cũng chẳng sao.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Ăn Vặt** | — | Mỗi 8s cắn một miếng, hồi 2% máu. Đòn thứ 3 thành roi xích 3.5 đv, chậm 25% |
| S1 | **Móc Xích** | 11→8 · 45 | Ném móc 7 đv. Trúng địch: bay tới, 70→190 +60% SMVL, choáng 0.4s. Trúng tường hoặc cột: đu tới đó |
| S2 | **Thương Trận** | 9→7 · 50 | Báo 0.5s, 5 ngọn giáo trồi trong 2.5 đv quanh điểm 6 đv: 80→220 +65% SMVL, chậm 35% |
| S3 | **Rào Xích** | 15→11 · 55 | Rào quanh mình 2.5 đv trong 2s: chặn đạn; địch chạm rào nhận 50→150, **đẩy 2 đv** theo phía nó đứng |
| S4 | **Đại Thương Hồng Liên** | 90/75/60 · 100 · **+30 Ô Uế** | Báo 0.8s, 2.5 đv dưới chân địch: 325/475/625 +120% SMVL, hất tung 0.9s |

**Phù thủy: Kỵ Sĩ Đèn Lồng** — cưỡi ngựa, tốc chạy 4.4, tầm 2.8.
| NT | W1 | W2 | W3 |
|---|---|---|---|
| **Vệt Lửa:** đường phi để lửa 2s, 20 +4/cấp mỗi giây | **Xung Phong** (6s): phi 8 đv, giáo đâm 110→290 +90% SMVL, **đẩy 3 đv** | **Phân Ảnh Kỵ** (11s): 2 bóng kỵ sĩ phi chéo qua địch, mỗi cái 60→160 | **Đèn Lồng Đỏ** (13s): ném đèn, 3 đv cháy 4s, tổng 120→320, địch trong đó giảm 40% hồi máu |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Roi Dài:** roi xích 4.5 đv | **Ăn No:** ăn vặt hồi 3.5% | **Móc Nhanh:** móc bay nhanh hơn 35% |
| **6** | **Móc Giật:** S1 kéo địch về thay vì bay tới | **Thương Xuyên:** bay xuyên qua, đáp sau lưng 2 đv | **Gai Rào:** rào kéo dài 3s |
| **9** | **Mười Ngọn:** S2 rộng 3.5 đv | **Độc Hành:** Ô Uế tăng chậm 40%, không nhặt được hạt | **Lửa Hồng:** S4 để lửa 3s |
| **12** | **Hy Sinh Cuối:** dưới 15% máu hóa ngay, bỏ qua Ô Uế, hồi 40% | **Kỵ Binh:** W1 có 2 lượt | **Thương Liên Hoàn:** S1 trúng hồi ngay S2 |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Que bánh trên miệng | Giáo hai nhịp, nhịp ba tách đốt thành roi | Tia đỏ |
| S1 | Xoay xích | Xích bay "xoảng" | Người lướt theo xích |
| S2 | Cắm giáo xuống | Giáo mọc từ sàn | Hoa sen đỏ nhỏ |
| S3 | Vung tròn | Lưới xích hình thoi | Tia lửa |
| S4 | Chắp tay | Giáo khổng lồ trồi | Sen lửa nở |
| Hóa | Cắn nốt miếng cuối | Ngựa lửa, đầu là ngọn đèn | Tiếng vó |

**🤖 Tự chơi** — Tìm góc móc 5–7 đv không bị cột chắn. Chuỗi: S1 → đánh thường ×3 → S2 dưới chân → S4 khi địch bị chậm. S3 lúc địch bắn đạn lớn, hoặc khi địch đứng giữa mình và vực. Phù thủy: phi ngang qua, không đứng lại; W1 theo hướng ra tường hoặc vực.
**👁 Gặp Kurena** — Cột chặn được móc. Đang có rào: đứng ngoài. Kỵ sĩ phi thẳng, chuyển hướng kém: bước ngang phút chót, để nó tự lao sát mép.

---

## 6. MOCHI — Kèn kẹo ngọt
*Kẹo chạy đến, dính vào chân. Dễ thương cho tới khi con rắn ngẩng đầu.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Kẹo Rơi** | — | Con kẹo chạy hết đường thì nằm lại 5s. Mochi nhặt: hồi 25 +5/cấp +1.5% máu tối đa và −6 Ô Uế. Địch giẫm lên: vỡ, chậm 20% 1s. **Đòn Phép:** Địch đang bị chậm hoặc bọc bong bóng (mỗi 2s): 20 +4/cấp +35% SMPT |
| S1 | **Kèn Kẹo** | 8→6 · 50 | 3 đường báo 0.7s từ rìa tới chỗ địch: mỗi con 50→150 +40% SMPT, chậm 30% 1.5s; con sau cùng mục tiêu 60% |
| S2 | **Bong Bóng** | 13→10 · 50 | 7 đv: bọc địch 0.9→1.2s: không làm gì được, trôi về phía Mochi chọn 1.5 đv (tính là **đẩy**), 60→180 +40% SMPT |
| S3 | **Kẹo Dẻo Nhún** | 13→10 · 45 | Nhún 4 đv; chỗ cũ để vũng dẻo 2 đv 3s, chậm 40% |
| S4 | **Đại Tiệc Bánh Ngọt** | 100/85/70 · 100 · **+30 Ô Uế** | Báo 1s, bánh kem rộng 3 đv lăn 12 đv: 350/500/650 +105% SMPT, **đẩy 4 đv** theo hướng lăn |

**Phù thủy: Rắn Bánh Ngọt** — dài 5 đv, tốc chạy 3.8. Đánh vào **thân** chỉ nhận 45%, đánh vào **đầu** nhận đủ.
| NT | W1 | W2 | W3 |
|---|---|---|---|
| **Lột Xác:** mỗi khi mất 25% máu tối đa: miễn sát thương 0.5s, để xác làm vật cản 2s | **Cắn** (4s): lao đầu 4 đv, 130→350 +80% SMPT; đang bị chậm thì ×1.3 | **Quấn** (11s): thân khép vòng 3 đv trong 2s, địch chạm bị chậm 50% | **Phun Kem** (9s): nón 5 đv, 80→220 +50% SMPT, làm mù 1s |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Kèn To:** S1 5 đường, mỗi con −20% | **Ăn Kẹo:** nhặt hồi gấp đôi | **Kẹo Nổ:** kẹo nằm nổ 1.5 đv khi địch giẫm, 40 +8/cấp |
| **6** | **Kẹo Dẻo:** 2 con cùng trúng thì trói 0.8s | **Bong Bóng Kép:** S2 xong tách thêm 1 quả nhỏ, chậm 40% | **Nhún Đôi:** S3 dùng 2 lần |
| **9** | **Hộ Thân:** mỗi 12s bong bóng chặn 1 đòn | **Kèn Dồn Dập:** kẹo trúng giảm 0.6s hồi S1 | **Bánh Nhiều Tầng:** S4 rộng 4 đv |
| **12** | **Hàm Đói:** W1 kết liễu kẻ dưới 8% máu, hồi 10% máu | **Rắn Dài:** thân dài 7 đv | **Ngọt Ngào:** nhặt kẹo −12 Ô Uế, S1 +20% |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S1 | Phồng má thổi kèn | Kẹo có chân chạy lon ton | Dính siro hồng |
| S2 | Thổi bong bóng | Bong bóng to dần | Địch lộn vòng bên trong |
| S3 | Kẹo dẻo dưới chân | Nảy vút | Vũng rung |
| S4 | Rung chuông bàn tiệc | Bánh kem lăn ầm ầm | Địch dính kem, bị cuốn theo |
| Hóa | Nuốt cả viên ngọc | Miệng búp bê mở, rắn chui ra | Cười, răng nhọn |

**🤖 Tự chơi** — Cự ly 5 đv. S2 bọc → S1 trong lúc địch bị bọc → S4 nếu hướng lăn ra tường hoặc vực. Nhặt kẹo khi an toàn, ưu tiên khi Ô Uế trên 50. Phù thủy: W3 mù → W2 quấn → W1 cắn.
**👁 Gặp Mochi** — Giẫm kẹo trước khi Mochi nhặt. Đường kẹo thẳng, đứng vào **khe giữa ba đường**. Phù thủy: vòng quanh để đánh vào đầu sau mỗi cú cắn hụt, đừng tốn chiêu vào thân.
