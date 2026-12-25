# ĐỢT 12 — TƯỚNG TỪ TRUYỆN: Khan, Lan, Yuki, Minh

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`, phối hợp 2v2: `AI_VO_DAI.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Khiên và hồi máu ghi "+5% máu tối đa" là máu tối đa của **người nhận**.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: 320 +40.
> Mọi con số là khởi điểm, chưa đấu thử.
> **Đi kèm:** ngoại hình `TAO_HINH_DOT_12.md`, thứ tự xử lý và trường hợp dễ sai `LOGIC_DOT_12.md`.
> **Suy Yếu:** gây ít hơn 25% sát thương và chậm 15%.
> Bốn nhân vật lấy từ truyện của chủ dự án. Mỗi tướng có dòng **Bản gốc** ghi năng lực nào thành chiêu nào và phần nào do người thiết kế tự bù. Vài chi tiết truyện chưa công bố được giữ riêng, không ghi trong tài liệu này.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Khan** | Đấu Sĩ VL | 1560 +176 | 64 +3.6 | 31 +3.9 | 32 +1.8 | 0.66 +2.5% | 3.5 | 2.2 | Thịnh Nộ 0–100 | `#9a1f24` |
| **Lan** | SP Buff | 1200 +136 | 48 +2.6 | 23 +3.6 | 31 +1.7 | 0.64 +1.6% | 3.35 | 5.2 | 3–9 lá bùa | `#a8623e` |
| **Yuki** | Xạ Thủ PT | 1350 +155 | 50 +2.6 | 23 +3.6 | 30 +1.5 | 0.66 +2.5% | 3.4 | 6.2 | Mana | `#5ad8d0` |
| **Minh** | Xạ Thủ VL | 1380 +158 | 50 +2.8 | 24 +3.6 | 30 +1.4 | 0.60 +2% | 3.35 | 6.3 | Mana | `#2f6b52` |

---

## 1. KHAN — Cơn Thịnh Nộ của Lửa
*"Ta sẽ bảo vệ gia đình mình." Càng giận càng mạnh, giận quá thì không còn là mình.*

### Dạng thường: đại kiếm xích
| Ô | Hồi | 🌪 Phong *(dưới 50 Nộ)* | 🔥 Hỏa *(từ 50 Nộ)* |
|---|---|---|---|
| NT | — | **Thịnh Nộ Trong Tâm:** đòn trúng +5 Nộ, chiêu trúng +8, bị đánh +3. 5s không giao tranh thì tụt 5 mỗi giây. Mỗi 10 Nộ: +2% chí mạng, +2% tốc đánh, +0.8% tốc chạy, +1% sát thương | Mọi đòn và chiêu gây **Cháy** 3s: mỗi giây 8 +1.5/cấp +5% SMVL (phép), không cộng dồn |
| S1 | 7→5 | **Phong Trảm:** chém ngang rộng 120°, xa 3 đv: 70→200 +70% SMVL, rồi **kiếm khí** hình lưỡi liềm bay tiếp tới 7 đv, rộng 2 đv, xuyên địch: 50→150 +50% SMVL. Đã dính nhát chém thì kiếm khí chỉ còn 40% | **Hỏa Trảm:** kiếm khí thành **hình chữ thập lửa** bay tới 8.5 đv, 65→185 +60% SMVL (đã dính nhát chém: 40%) |
| S2 | 14→11 | **Phá Phong:** ① đập kiếm quanh 2 đv, 40→110 +35% SMVL, hất tung 0.4s, Khan bật lên 0.8s. ② Chọn điểm đáp trong 5 đv: 60→170 +50% SMVL trong 2 đv, hất tung 0.5s | **Hỏa Diệt:** đáp xuống thì cắm kiếm, rút ra xoay 360° rộng 3 đv, thêm 50→140 +40% SMVL |
| S3 | 13→10 | **Phong Bộ:** lướt 4 đv, khiên 60→180 +30% SMVL +5% máu tối đa, trong 2s | **Hỏa Ảnh:** hút địch trong 3 đv phía trước, lướt vào xoay kiếm choáng 0.6s; cùng khiên đó và **miễn khống chế 1s** |
| S4 | 120/105/90 | **Thẩm Phán:** cần từ 30 Nộ. Báo 0.5s, cắm đại kiếm xuống đất: 150/225/300 +60% SMVL trong 2.5 đv, rồi vào **Viêm Hình** | như bên |

**100 Nộ: Mất Kiểm Soát.** Khan tự lao vào đánh địch gần nhất, **không dùng được chiêu, phép, trang bị**, không nghe lệnh. Trong lúc đó +30% tốc đánh, giảm 15% sát thương nhận. Nộ tụt 15 mỗi giây, về 40 thì tỉnh lại (4s). Khan không tự chạy xuống vực, nhưng vẫn bị đẩy xuống được.

### Viêm Hình: song dao lửa *(tối đa 15s)*
- +15/22/30% SMVL và tốc đánh, +15/25/35 giáp và kháng phép, +10% tốc chạy. Mọi đòn đều gây Cháy.
- Mất **2.5% máu tối đa mỗi giây**. Còn dưới 10% máu thì tự trở lại dạng thường, nên không tự chết vì nó.
- **Xích Thẩm Phán trói chính Khan**, không trói địch. Khan bị nối với đại kiếm, đi quá **6 đv** thì bị xích kéo lại tâm. Thanh Nộ bị khóa, không Mất Kiểm Soát. Hết dạng: còn 30 Nộ.
- **Cái giá:** trở về dạng thường **bằng bất kỳ cách nào** (hết giờ, còn dưới 10% máu, dùng Ràng Buộc) thì Khan bị **Suy Yếu 5s**.

| Ô | Hồi | Tác dụng |
|---|---|---|
| S1 | 6→4.5 | **Phi Dao:** hai dao bay hai vòng cung, gặp nhau ở 5 đv. Mỗi dao 40→110 +40% SMVL; điểm gặp nổ 1.5 đv: 60→160 +50% SMVL, choáng 0.6s. Dao về tay sau 1.2s; trong lúc đó Khan **đấm tay không**: tầm 1.5, −20% sát thương |
| S2 | 8→6 | **Hỏa Bộ:** lướt 2.5 đv, +25% tốc chạy 3s. 3 đòn kế xoay tròn 2.2 đv, +15→35% sát thương, hút máu 15% |
| S3 | 9→7 | **Liên Thích:** đâm tới 3 đv: 50→130 +45% SMVL. Trúng thì dùng lại được trong 2s, tối đa **2/2/3/3/4** lần, mỗi lần sau 80% sát thương |
| S4 | một lần | **Thẩm Phán – Ràng Buộc:** chỉ mở khi đã ở Viêm Hình **đủ 10s**. Lao vào địch trong 4 đv, loạn trảm 1.2s, địch bị giữ chân trong lúc đó: 325/475/625 +130% SMVL. Chém xong, xích siết lại **kéo Khan về đại kiếm**: Viêm Hình kết thúc, Khan bị **choáng 1s** và Suy Yếu 5s. Lúc bị kéo Khan không thể bị đẩy |

| Cấp | Nhánh 1 *(Kiềm Chế)* | Nhánh 2 *(Bùng Nổ)* | Nhánh 3 *(Xiềng Xích)* |
|---|---|---|---|
| **3** | **Hít Sâu:** S3 trúng địch giảm 15 Nộ, hồi 4% máu | **Dễ Nổi Giận:** mỗi hiệp bắt đầu với 30 Nộ | **Xích Dài:** tầm đánh dạng thường +0.4 |
| **6** | **Giữ Lửa:** từ 50 tới 80 Nộ giảm 8% sát thương nhận | **Hỏa Ngục:** Cháy cộng dồn 2 tầng | **Móc Xích:** kiếm khí Hỏa Trảm kéo địch lại 1.5 đv |
| **9** | **Vì Gia Đình:** đồng minh trong 5 đv dưới 35% máu thì Khan +15% sát thương và tốc chạy. Solo: tính khi chính Khan dưới 35% | **Cuồng Nộ:** Mất Kiểm Soát hút máu 15% | **Xích Níu:** đang ở Viêm Hình mà rớt vực thì xích kéo lên 1 lần, mất 20% máu, hết Viêm Hình |
| **12** | **Tỉnh Táo:** không bao giờ Mất Kiểm Soát, Nộ dừng ở 95; thưởng của Nộ còn 80% | **Lửa Thật:** Viêm Hình không giới hạn 15s, mất 3.5% máu mỗi giây | **Thẩm Phán Kép:** Ràng Buộc mở sau 7s, chém cả địch thứ hai trong 3 đv; Khan bị choáng còn 0.5s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Thanh Nộ | 0: xích xám | 50: xích đỏ rực, tóc dựng thêm, tàn lửa | 100: mắt trắng, thở khói, viền người rung |
| S1 | Kéo kiếm lê đất | Kiếm quét, lưỡi liềm gió trắng tách khỏi kiếm bay đi / chữ thập lửa bay xoay chậm | Khựng mạnh, xích leng keng |
| S2 | Hai tay giơ quá đầu | Đất nứt, người bật theo xích | Hố lửa, vòng xoay đỏ |
| S3 | Hạ vai | Vệt gió / bóng lửa để lại phía sau | Địch bị cuốn vào vòng kiếm |
| S4 | Quỳ một gối, cắm kiếm | Xích bung khỏi chuôi quấn tay, băng trắng cháy rụi | Hai dao lửa hiện trong tay |
| S1 Viêm Hình | Bắt chéo tay | Hai vòng cung lửa | Nổ hình hoa; Khan nắm tay không thủ thế |
| Ràng Buộc | Im lặng 0.1s: "Không." | Hơn mười vệt chém chồng nhau | Khựng cực mạnh ở nhát cuối; xích siết cổ tay, giật Khan bay ngược về đại kiếm, lửa tắt, quỳ thở dốc |

**🤖 Tự chơi**
- **Giữ Nộ ở 50–90** là lúc mạnh nhất. Từ 85 Nộ mà chiêu còn đủ thì xả chiêu ngay trước khi chạm 100.
- Địch ở 4–7 đv, hoặc đang lùi: **S1 bắn kiếm khí** để cấu và nạp Nộ, ngắm vào chỗ địch sắp tới. Sát người thì S1 trúng cả hai phần.
- Chuỗi: S3 vào → S1 → đánh thường tới 50 Nộ → S2 Hỏa → S1 Hỏa. Cố ý để tới 100 khi chiêu đã hồi hết lượt và địch cận chiến đang dưới 40% máu.
- **S4:** khi trên 55% máu, địch trong 5 đv, cắm kiếm **giữa sân**. Viêm Hình: S1 khi địch cách 4–5 đv, S3 bám đuổi, S2 để hồi máu. Đủ 10s thì Ràng Buộc khi **đủ giết**, hoặc khi địch đã hết chiêu mạnh. Không đủ giết và địch còn chiêu: đánh tiếp tới gần hết giờ. Nên chém lúc cách đại kiếm 4–6 đv, để bị kéo về là thoát khỏi tầm địch. Đang Suy Yếu: lùi, giữ S3 để thủ.
- **Cấm:** S4 khi dưới 35% máu, trừ khi đủ giết; cắm kiếm cách mép vực dưới 7 đv nếu còn chỗ khác; ném dao khi địch cận chiến đang sát người.

**🤝 Võ Đài** — Vai Mở. Cứu bằng Hỏa Ảnh hút địch khỏi bạn. Khan vừa hết Viêm Hình: bạn phải **che cho Khan 5s**. Bạn của Khan không trông vào Khan lúc 100 Nộ.
**👁 Gặp Khan** — Kiếm khí bay thẳng: bước ngang, đừng lùi theo đường bay; cột chắn được. Nhìn màu xích. Gần 100: **lùi và thả diều 4s**, lúc đó Khan không né, không dùng chiêu, rất dễ bị khống chế và đẩy. Viêm Hình: ra ngoài **6 đv quanh đại kiếm** và để Khan tự cháy; phải quay lại thì tránh lúc đã đủ 10s. **Khan vừa về dạng thường là lúc phản công:** Suy Yếu 5s, sau Ràng Buộc còn choáng 1s ngay tại đại kiếm, nên đứng gần kiếm mà chờ. Dao vừa ném: áp vào.

**Bản gốc** — Giữ đủ: thanh Nộ, hai mốc, 4 chiêu, Viêm Hình. **Tự bù:** mọi con số, tên Liên Thích, 12 nhánh, giới hạn 15s. Xích trói và kéo **Khan**; Khan suy yếu khi trở về dạng thường. Tự bù thêm: địch bị giữ chân trong 1.2s loạn trảm.

---

## 2. LAN — Lời Nguyện Vô Danh
*"Tôi sẽ bảo vệ tất cả mọi người... nếu có thể?" Không mana, không vũ khí, chỉ có một xấp bùa vẽ rất chuẩn.*

| Ô | Chiêu | Tác dụng |
|---|---|---|
| NT | **Vô Linh Lực** | Không có mana. Mỗi 300 mana từ trang bị đổi thành +1 lá bùa tối đa |
| NT | **Bùa Chú** | 3 lá ở cấp 1, thêm 1 lá mỗi 3 cấp, tối đa **9**. Hồi 1 lá mỗi 2.2s (tăng tốc chiêu rút ngắn). S1–S3 tốn 1 lá, **không hồi chiêu**, cách nhau 0.5s. Đánh thường **gây sát thương phép**. **Đòn Phép:** mỗi đòn thường thêm 5 +1/cấp +12% SMPT |
| NT | **Linh Cảm Tuyệt Đối** | Kẻ tàng hình trong 5 đv hiện thành bóng mờ với Lan và đồng đội: ném bùa vào được, chưa đánh thường được |
| S1 | **Bùa Nổ** · +1 **T** | 6.5 đv, nổ 1.2 đv: 40→110 +35% SMPT |
| S2 | **Bùa Trói** · +1 **K** | 6.5 đv: 30→80 +25% SMPT, trói 0.5→0.9s, giảm tầm nhìn còn 3 đv trong 1.5s |
| S3 | **Bùa Hồi Phục** · +1 **S** | **Lên bạn hoặc mình:** hồi 30→85 +22% SMPT +3% máu tối đa, +8→16 giáp và kháng phép 3s; ném liền trong 4s thì lần sau chỉ hồi 60%. **Lên địch:** 25→65 +20% SMPT, −8→16 giáp và kháng phép, giảm 40% hồi máu 3s |
| S4 | **Lời Nguyện Không Tên** *(hồi 110/95/80)* | Giơ gương tròn, compa vẽ pháp trận 5 đv trong 0.6s. **Hồi đầy bùa ngay.** Trong 6s, đứng trong trận: bùa hồi nhanh gấp ba; đồng minh và Lan được xóa khống chế một lần khi vào và **miễn choáng, trói, câm lặng 3s đầu** (vẫn bị đẩy). Hết giờ, trận khép lại: địch bên trong nhận 200/300/400 +80% SMPT, phe mình hồi bằng 40% số đó +8% máu tối đa |
| P | **Ứng Biến** *(không tốn bùa, không hồi chiêu)* | Đủ **3 chữ** thì ghép thành một bùa lớn theo bảng dưới. Thứ tự chữ không quan trọng. Chữ hiện quanh Lan, địch thấy được |

**Luật:** một địch chỉ bị choáng hoặc trói bởi Lan **1 lần mỗi 4s**; lần thừa thành chậm 30%. Cây có 300 +40/cấp máu, tối đa 2 cây cùng lúc.

**Trợ Lực:** chỉ Ứng Biến có **cả T và S** mới tăng sát thương cho đồng minh: **T T S +12%**, **T K S +6%**, **S S T +6%**.
- T T S và T K S: phải **ném vào bạn** (hoặc mình), người đó nhận trong 4s. Ném vào địch thì không có.
- S S T: đồng minh đứng trong 6 đv quanh Cây Bắn được nhận khi cây còn sống.
- Không cộng dồn, lấy mức cao nhất. Solo thì Lan tự nhận.

### Bảng Ứng Biến *(X = 60 +12/cấp +45% SMPT, ném 6.5 đv)*
| Công thức | Tên | Ném vào địch hoặc xuống đất | Ném vào bạn hoặc mình |
|---|---|---|---|
| **T T T** | **Bùa Nén** | Quả bom năm hình vuông: nổ 2.5 đv, X ×1.6 | — |
| **T T K** | **Bùa Chấn** | X ×1.1, choáng 0.6s, **đẩy 2 đv** | — |
| **T T S** | **Bùa Phản** | X ×0.9; 2.5s **không nhận được khiên và hồi máu** | Khiên X +6% máu tối đa, trong 4s; vỡ hoặc hết giờ nổ 2.5 đv, X ×0.8. *Trợ Lực +12%* |
| **T K S** | **Bùa Tam Hợp** | X ×0.8, choáng 0.5s, giảm 50% hồi máu 4s | Khiên X ×0.9 +6% máu tối đa, miễn khống chế 1.5s; khi vỡ **đẩy 2 đv** và choáng 0.5s. *Trợ Lực +6%* |
| **K K K** | **Bùa Phong Ấn** | X ×0.5, choáng **1.2s**, sau đó câm lặng 1s; tầm nhìn còn 3 đv trong 3s | — |
| **K K T** | **Bùa Mù** | Nổ nhỏ X ×0.7, choáng 0.8s, tầm nhìn còn 3 đv trong 2s | — |
| **K K S** | **Song Rễ** | 2 rễ cây tự bò tìm địch trong 5s, mỗi rễ X ×0.4 và trói 0.8s | — |
| **S S S** | **Cổ Thụ** | Cây 8s, vùng 3 đv: địch chậm 25% | Trong vùng: +15 giáp và kháng phép, khiên X ×0.6 +5% máu tối đa một lần, hồi 1.8% máu tối đa mỗi giây, xóa hiệu ứng xấu một lần |
| **S S K** | **Cây Canh** | Cây 5s, tự trói 0.9s kẻ tới gần 2.5 đv, mỗi địch 1 lần. Phá được | — |
| **S S T** | **Cây Bắn** | Cây 6s, mỗi 1.5s bắn 1 viên trong 6 đv: X ×0.3, nổ nhỏ, **không hồi máu được 1s** | Nếu bạn yếu máu hơn thì viên đó bay về hồi X ×0.25 +2% máu tối đa. *Trợ Lực +6%* quanh cây |

| Cấp | Nhánh 1 *(Tấn công)* | Nhánh 2 *(Trận pháp)* | Nhánh 3 *(Sinh mệnh)* |
|---|---|---|---|
| **3** | **Nét Đậm:** S1 nổ rộng 1.6 đv | **Tay Nhanh:** hai lần ném cách nhau 0.35s | **Bùa Ấm:** S3 thêm 15% tốc chạy 1.5s |
| **6** | **Bùa Cháy:** T trong Ứng Biến để lại lửa 2s, 15 +3/cấp mỗi giây | **Rễ Sâu:** cây +60% máu, thêm 2s | **Chia Phần:** S3 lên bạn cũng hồi Lan 50% |
| **9** | **Chuẩn Từng Li:** 3 lần trúng liền thì bùa kế không tốn lá | **Thước Kẻ:** Ứng Biến xa thêm 2 đv, bay nhanh hơn 40% | **Vùng Yên:** đồng minh trong 3 đv quanh Lan bị khống chế ngắn hơn 25% |
| **12** | **Song Bùa Nén:** T T T nổ hai lần, lần hai 50% | **Bốn Chữ:** giữ được 4 chữ, Ứng Biến dùng 3 và giữ lại chữ cuối | **Lời Nguyện Giữ Được:** trong S4, đồng minh hoặc Lan nhận đòn chí tử thì còn 1 máu và khiên X, mỗi người 1 lần mỗi hiệp |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Búng nhẹ lá giấy | Lá bùa xoay, vệt vàng kim nhạt | Dấu mực tròn nhỏ |
| S1 / S2 / S3 | Rút từ sổ: đỏ / xanh / lục | Bay thẳng | Nổ mực đỏ / dây mực quấn chân / lá non bung |
| Ứng Biến | Ba chữ nhập lại, thước và compa vẽ một nét | Lá bùa lớn sáng viền | Mỗi công thức một dấu riêng dưới sàn |
| Trợ Lực | | Dấu mực đỏ bay từ Lan sang bạn | Vũ khí của bạn viền đỏ, 1–2 vạch theo số chữ T |
| Cây | Bùa cắm xuống đất | Mầm vươn trong 0.3s | Cây bị phá thì hóa giấy vụn |
| S4 | Giơ gương tròn viền đồng | Vòng tròn vàng kim trơn mở rộng, **không có biểu tượng bên trong** | Khép lại như trang sổ gập, giấy bay |
| Hết bùa | Lục túi, bối rối | | |

**🤖 Tự chơi** — Quyết định **công thức trước**, rồi mới ném ba lá:
| Tình huống | Công thức |
|---|---|
| Bị áp sát, sàn vực hoặc gần tường | T T K, hoặc T K S lên mình |
| Địch có hồi máu, khiên dày | T T S lên địch |
| Địch sắp tung chiêu lớn | K K K |
| Bạn hoặc mình dưới 45% máu | S S S, rồi T T S lên người đó |
| Đang hơn máu, giữ đất | S S K cạnh đường địch tới, S S T phía sau |
| Đủ giết | T T T |
| Bạn sắp tung chiêu cuối hoặc đang bắn thoải mái *(Võ Đài)* | T T S lên bạn; giao tranh dài thì S S T cạnh bạn |

Luôn giữ **1 lá dự phòng** khi trên 40% máu. S4 khi dưới 2 lá bùa **và** đang giao tranh, hoặc ngay trước chuỗi khống chế của địch. Cấm: ném lá thứ ba không đúng công thức đã chọn; bỏ phí đủ 3 chữ quá 3s.
**🤝 Võ Đài** — Vai Bảo kê. Bạn đang an toàn thì ưu tiên T T S lên bạn để có Trợ Lực, tung **ngay trước** chuỗi chính của bạn. Cứu mức 2: T K S lên bạn. Cứu mức 3: S4. Vòng hồn: S S S đặt ngay lên vòng rồi đứng cứu.
**👁 Gặp Lan** — Đếm lá bùa và nhìn chữ: K K thì đừng dùng chiêu tụ, T T thì đừng đứng sát tường. **Hết bùa là lúc vào**; Lan không có chiêu lướt nào. Phá cây dưới 3 đòn. Sát thủ tàng hình: đừng ở trong 5 đv quanh Lan quá lâu.

**Bản gốc** — Giữ đủ: không mana, bùa dùng chung, 3 chữ T K S, cả 10 công thức, công thức có cả T và S tăng sát thương cho đồng minh. **Tự bù:** S4 (gương tròn và compa trong truyện, cùng ý "đứng gần thì đồng đội không bị khống chế"), tên công thức, giới hạn khống chế 4s để bùa không hồi chiêu không khóa cứng địch.

---

## 3. YUKI — Công Chúa của Tuyết
*"Yuki đã có mặt!" Càng nhiều tên băng trên người địch, mũi kế tiếp càng đau.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Tên Băng** | — | Đánh thường **gây sát thương phép**. Đòn và chiêu găm 1 Tên (tối đa 5, 4s): mỗi Tên chậm 5% và khiến đòn thường của Yuki đau hơn 5%. **Đòn Phép:** mỗi đòn thường thêm 8 +1.2/cấp +18% SMPT |
| S1 | **Thế Cung** | 10→7 · 45 | Trong 5s, 3 đòn thường kế bắn **3 mũi liên tiếp**, mỗi mũi 45→60% sát thương đòn; cả loạt găm 2 Tên, Đòn Phép tính 1 lần |
| S2 | **Băng Hóa** | 12→9 · 55 | **Trượt** 3.5 đv theo hướng chọn (dừng ở mép vực), để lại **Đường Băng** rộng 1.2 đv trong 4s: Yuki và đồng minh trên đó +30% tốc chạy; địch trên đó chậm 30%, **bị chiêu đẩy thì trượt xa thêm 1 đv**. Cuối đường trượt bắn tên 8 đv vào địch gần nhất: 80→220 +55% SMPT, choáng 0.6→0.9s, −12→24% kháng phép 4s |
| S3 | **Khiên Băng** *(chạm)* | 14→11 · 50 *(chung)* | Khiên 70→200 +40% SMPT +5% máu tối đa, trong 3s, quả cầu băng **chặn đạn**: đạn vỡ trên khiên và trừ vào khiên. Khiên hết thì cầu tan |
| S3 | **Trụ Băng** *(giữ)* | | Dán bùa xuống chân, báo 1s, vùng 2 đv. **Yuki còn trong vùng:** được đẩy lên trời 1.6s, nhào lộn, **không thể bị chọn**, tự bắn tối đa 4 mũi 50% xuống địch trong 5 đv, đáp trong 3 đv. **Địch trong vùng:** 70→190 +50% SMPT, hất tung 0.6s, **đẩy 2 đv** |
| S4 | **Băng Long Vọng Nguyệt** | 110/95/80 · 100 | Lướt lùi 3 đv rồi tụ tối đa 2.5s; quanh Yuki 4 đv là bão tuyết, địch chậm 40%. Bắn đường 16 đv, rộng dần 1.2→2.4 đv theo lúc tụ. **Trúng tâm:** 280/360/440 +90% SMPT khi chưa tụ, tới **600/800/1000 +170% SMPT** khi tụ đầy, **thêm 6% mỗi Tên Băng** trên địch (tối đa 30%). Trúng rìa: 60%. Bắn xong Yuki **Suy Yếu** 1–3s theo thời gian tụ. Bị choáng hoặc đẩy khi đang tụ: mất phát, hoàn nửa hồi |

| Cấp | Nhánh 1 *(Mưa tên)* | Nhánh 2 *(Vũ điệu tuyết)* | Nhánh 3 *(Bão tuyết)* |
|---|---|---|---|
| **3** | **Tên Nhọn:** Tên găm giữ 6s | **Chân Sáo:** +10% tốc chạy khi có địch dính từ 3 Tên | **Lạnh Thấu:** mỗi Tên chậm 7% |
| **6** | **Bốn Đòn:** Thế Cung cường hóa 4 đòn | **Sân Trượt:** Đường Băng 6s; đánh thường khi đứng trên đó +20% tốc đánh | **Trụ Đứng:** Trụ Băng ở lại 3s làm vật cản |
| **9** | **Xuyên Băng:** đủ 5 Tên, đòn thường xuyên 20% kháng phép | **Lộn Thêm:** trên không bắn 6 mũi, đáp trong 5 đv | **Đóng Băng:** đủ 5 Tên thì trói 0.7s (mỗi mục tiêu 8s) |
| **12** | **Ngàn Mũi:** S1 không giới hạn số đòn trong 5s, mỗi mũi còn 40% | **Hai Lá Bùa:** S3 giữ 2 lượt, mỗi dạng 1 lượt riêng | **Rồng Quay Đầu:** mũi tên S4 tới cuối đường bay ngược lại, 50% sát thương |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Kéo dây cung băng, tên tự tụ | Vệt lam ngọc | Mũi tên băng cắm lại trên người địch, đếm được |
| S1 | Xoay cung ngang, chân dạng | Ba vệt song song | Ba tiếng "tách" liền |
| S2 | Lấy đà, ngậm mũi tên | Trượt một chân như trượt băng, sàn đông lại phía sau; xoay người bắn tên trắng to | Địch đóng băng trong khối, nứt vỡ |
| S3 chạm | Vẫy tay | Cầu băng trong suốt quay | Đạn hóa bụi tuyết |
| S3 giữ | Dậm lá bùa từ túi hồng | Trụ băng trồi, Yuki lộn vòng | Tên rơi như mưa đá |
| S4 | Nhảy lùi, quỳ kéo cung hết cỡ | Rồng tuyết cuộn sau lưng, trăng tròn hiện; bắn: rồng bay theo tên | Khựng cực mạnh, đường băng phủ sàn 2s |

**🤖 Tự chơi** — Cự ly 5.5–6.2 đv, vừa lùi vừa bắn. S2 trượt **ngang hoặc ra xa** để giữ cự ly, rồi đánh thường trên Đường Băng; địch cận chiến đuổi theo thì trượt sao cho đường băng nằm giữa hai người. Chuỗi: S2 choáng → S1 → đánh thường tới 5 Tên. **Chọn dạng S3:** địch bắn đạn hoặc tôi đang bị xả từ xa thì Khiên Băng; địch cận chiến lao tới, hoặc địch gần vực, tường thì Trụ Băng. S4 tụ đầy chỉ khi địch đang choáng, dính 4–5 Tên, hoặc cách trên 7 đv và đã hết chiêu lướt; còn lại tụ 0.8–1.2s. Sau S4 lùi cho hết Suy Yếu. Cấm: S4 lướt lùi hoặc S2 trượt về phía vực dưới 4 đv; Trụ Băng khi địch đang có chiêu ngắt sẵn.
**🤝 Võ Đài** — Vai Sát thương. Trụ Băng để gỡ kẻ bám bạn. Xin bạn khống chế trước khi tụ S4.
**👁 Gặp Yuki** — Dính 3–4 Tên thì lùi 4s cho rơi hết. Đừng đuổi dọc Đường Băng, đi vòng bên cạnh; sát vực mà đứng trên băng thì rất dễ rớt. S2 vừa dùng: Yuki hết đường trượt. Lá bùa dưới chân Yuki: ra khỏi 2 đv trong 1s. Rồng hiện: **bước ngang** vuông góc, hoặc choáng ngay, vì Yuki đứng yên. Vừa bắn xong là lúc áp sát: Yuki đang Suy Yếu.

**Bản gốc** — Giữ đủ. **Tự bù:** tên chiêu cuối mới *(kẹp tóc mặt trăng và con rồng)*, số tầng, thời gian. S4 bản đầu là 600 ở cấp chiêu 3, tụ đầy, trúng tâm; đã tăng lên 1000 theo ý chủ dự án. Tự bù ở S2: giữ mũi tên choáng, địch bị đẩy trên băng thì trượt thêm.

---

## 4. MINH — Wisdom, Hunter số 10
*"Tất cả đều nằm trong tính toán của ta." Hiệp đầu quan sát, hiệp sau biết hết.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Phân Tích Kẻ Thù** | — | Thanh **Dữ Liệu** 0–100% riêng cho từng địch, bảng dưới |
| NT | **Tinh Ranh** | — | Có sẵn **50% chí mạng**. Hệ số chí mạng ×1.4, +0.02 mỗi cấp. Vô Cực Cung với Minh là +0.25 hệ số thay vì ×2.0 |
| S1 | **Lựu Đạn Nhiễu Loạn** | 14→11 · 55 | 7 đv, nổ 2 đv: 70→200 +60% SMVL, −12→20% giáp và kháng phép 4s, chậm 25%. Để lại vùng nhiễu 2s: đứng trong bị câm lặng, tối đa 1.2s |
| S2 | **Bẫy Công Nghệ** | nạp 12→8s · 30 | Giữ 3 bẫy, tối đa 5/5/6/6/7 bẫy trên sân, 45s. Đặt trong 4 đv, **vô hình**, chỉ hiện mờ khi địch cách 1 đv. Giẫm lên: báo 0.5s rồi nổ 1.5 đv: 60→180 +50% SMVL, lộ diện 3s, trói và câm lặng 0.9s, Suy Yếu 2s. Mỗi địch 5s mới dính trói lại |
| S3 | **Lướt Chiến Thuật** | nạp 12→9s · 25 | Giữ 3 lượt, cách nhau 1.5s. Lướt lùi 3 đv, ném lưới ra trước 4 đv chậm 35% 1.5s. 3 đòn kế thêm 15→35 sát thương và +0.1→0.2 hệ số chí mạng |
| S4 | **Phương Án Cuối** | 110/95/80 · 100 | Đẩy gọng kính, báo 0.6s: mục tiêu trong 12 đv lộ diện 5s, +25% Dữ Liệu, mọi bẫy cách nó dưới 2 đv nổ ngay. Đội hỗ trợ ngoài sân bắn **4 phát**, mỗi 0.9s, vào **chỗ địch sẽ đứng** nếu giữ nguyên hướng: vòng 1.3 đv, 90/130/170 +45% SMVL mỗi phát. Phát thứ tư luôn chí mạng |

### Dữ Liệu
Địch dùng chiêu trước mắt Minh **+5%**, đòn thường của Minh trúng **+1.5%**, chiêu trúng **+4%**, bẫy trúng **+10%**. Sang hiệp sau (hoặc gặp lại ở Võ Đài) **giữ một nửa**.

| Mốc | Tên | Được gì |
|---|---|---|
| **25%** | **Nhận Diện** | Loại sát thương địch gây nhiều nhất (vật lý hoặc phép): Minh nhận ít hơn 8% |
| **50%** | **Đọc Bài** | Thấy đúng hồi chiêu và mana của địch đó. Đây là tướng **duy nhất** AI được phép đọc, và địch thấy con mắt đỏ trên đầu mình. **Mở Giáp Thích Ứng** (bảng dưới) |
| **75%** | **Yếu Điểm** | Hồng tâm đỏ hiện trên địch: mỗi đòn thường thứ 3 chắc chắn chí mạng và xuyên 20% giáp. Giáp Thích Ứng mạnh hơn |
| **100%** | **Nằm Trong Tính Toán** | +10% sát thương lên địch đó. Mỗi 12s, chiêu đầu tiên của nó trúng Minh giảm 40% sát thương. Giáp Thích Ứng mạnh nhất |

### Giáp Thích Ứng *(từ mốc 50%)*
Minh nhìn xem địch gây **vật lý hay phép** nhiều hơn rồi đổi giáp theo loại đó. Được hai thứ cùng lúc:

| Mốc Dữ Liệu | Lớp chắn *(chỉ chặn đúng 1 loại sát thương)* | Chỉ số cộng luôn *(đúng loại đó)* |
|---|---|---|
| **50%** | 70 +8/cấp | +12 giáp **hoặc** +12 kháng phép |
| **75%** | 90 +11/cấp | +20 |
| **100%** | 110 +14/cấp | +30 |

- **Lớp chắn** giống giáp ảo nhưng loại sát thương kia và sát thương chuẩn **đi xuyên qua**. Hồi **20s**, mỗi đòn thường của Minh trúng tướng **giảm 1s**. Hồi xong thì tự bật khi Minh sắp trúng đúng loại đó, kéo dài 4s.
- Loại được chọn lại mỗi 5s theo sát thương Minh nhận trong 10s gần nhất; chưa đủ dữ kiện thì theo loại chính của tướng địch. Lớp chắn đang bật không đổi loại.
- Võ Đài: tính theo địch **đang đánh Minh nhiều nhất** và mốc Dữ Liệu của chính địch đó.
- Màu báo cho mọi người thấy: **cam** chặn vật lý, **tím** chặn phép.

| Cấp | Nhánh 1 *(Hồ sơ)* | Nhánh 2 *(Bẫy)* | Nhánh 3 *(Tay súng)* |
|---|---|---|---|
| **3** | **Ghi Chép:** Dữ Liệu nhận thêm 25% | **Bẫy Nhanh:** báo trước còn 0.35s | **Lên Đạn:** S3 cường hóa 4 đòn |
| **6** | **Hồ Sơ Cũ:** giữ 75% qua hiệp | **Dây Chuyền:** bẫy nổ kích bẫy cách dưới 2.5 đv | **Đạn Xuyên:** đòn chí mạng trúng cả kẻ đứng sau 40% |
| **9** | **Mô Phỏng:** đủ 50% Dữ Liệu, S4 bắn thêm 1 phát | **Lưới Điện:** S3 để lại 1 bẫy ở chỗ cũ, tốn 1 bẫy | **Giữ Khoảng Cách:** địch cách trên 5 đv: +10% sát thương |
| **12** | **Kết Luận:** 100% Dữ Liệu và địch dưới 10% máu: đòn thường kết liễu | **Bàn Cờ Của Ta:** hiệp bắt đầu với 3 bẫy đặt sẵn ngẫu nhiên phía sân mình | **Trừ Lương:** mỗi 5 đòn chí mạng hồi 1 lượt S3 |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Một tay đút túi, tay kia giơ súng | Chớp đỏ gọn | Con số phần trăm nhỏ nhảy lên trên đầu địch |
| Giáp Thích Ứng | Máy tính bảng kêu "bíp" | Ô lục giác cam hoặc tím ghép quanh người | Đúng loại: ô sáng rồi vỡ từng mảnh; sai loại: đòn xuyên qua như không có |
| Đạt mốc | Đẩy gọng kính, kính lóe | Dòng chữ chạy trên máy tính bảng | Con mắt đỏ mở dần: khép, hé, mở, hồng tâm |
| S1 | Tung lựu đạn lên, đá đi | Nổ lục nhạt | Màn nhiễu sọc như ti vi hỏng |
| S2 | Búng một đĩa nhỏ | Chìm vào sàn, tan | Đỏ nhấp nháy 0.5s, lưới điện bật |
| S3 | Bước lùi thản nhiên | Lưới xanh bung | |
| S4 | "Đúng như dự đoán." | Vòng đỏ hiện **trước mặt** địch | Bốn tiếng nổ theo nhịp, phát cuối Minh tự bóp cò |
| Thua | Say xe, nằm bẹp ôm túi | | |

**🤖 Tự chơi** — 10s đầu giữ 6 đv, rải 2–3 bẫy: một ở đường lui của mình, một cạnh cột, một ở chỗ hoa mọc (Võ Đài). Chuỗi: S1 vào chân địch → đánh thường → S3 lùi khi địch vào 3 đv, **lướt sao cho bẫy nằm giữa hai người**. Từ 50% Dữ Liệu: vào ngay khi chiêu thoát của địch vừa dùng. S4 khi địch đang bị chậm, trói, hoặc chạy trong lối hẹp; tốt nhất khi có bẫy gần nó. Luôn giữ 1 lượt S3. Lớp chắn sắp hồi (còn dưới 3s) thì ráng bắn thêm vài phát trước khi lùi; vừa bật đúng loại thì được đứng lại đổi đòn. Cấm: đặt hai bẫy chồng nhau; dùng cả 3 lượt S3 trong 6s nếu không nguy hiểm.
**🤝 Võ Đài** — Vai Sát thương, kiêm nối khống chế. Đặt bẫy quanh bạn đánh xa. Chặn cứu: đặt bẫy lên vòng hồn. Từ 50% Dữ Liệu, chia sẻ hồi chiêu địch cho bạn.
**👁 Gặp Minh** — **Đánh nhanh, đừng cho thời gian đọc.** Đừng dùng chiêu vô ích, mỗi chiêu là 5% Dữ Liệu. Đi theo đường Minh vừa đi qua, tránh cột và lối hẹp. Lớp chắn cam thì đánh phép, tím thì đánh vật lý; chỉ có một loại thì chờ 4s cho nó tan. Giữ Minh không bắn trúng để lớp chắn hồi chậm. S4: **đổi hướng liên tục**, đứng khựng rồi quay lại. Dùng hết 3 lượt lướt thì Minh rất mỏng.

**Bản gốc** — Giữ đủ: 50% chí mạng, bẫy, lưới, lựu đạn. Giáp Thích Ứng theo ý chủ dự án. **Tự bù:** Phân Tích Kẻ Thù (4 mốc) và S4, dựa trên "gọi người hỗ trợ", "đọc luật trận" và câu cửa miệng. "Tối đa 5–7" được hiểu là **số bẫy trên sân**.
