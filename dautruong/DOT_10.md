# ĐỢT 10 — PHẦN CÒN LẠI: Sniper, Aurum, Classic

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Khiên và hồi máu ghi "+5% máu tối đa" là máu tối đa của **người nhận**.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: xạ thủ, sát thủ, đấu sĩ dùng 320 +40; pháp sư dùng 400 +48.
> Mọi con số là khởi điểm, chưa đấu thử.
> Đợt này chỉ có 3 tướng, vì sau đợt 9 chỉ còn từng đó tướng chưa làm. Tướng mới hoàn toàn nằm ở `DOT_11.md`.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Sniper** | Xạ Thủ VL | 1350 +155 | 62 +3.5 | 23 +3.6 | 30 +1.3 | 0.55 +1.5% | 3.3 | 6.8 | Mana | `#7a8a5a` |
| **Aurum** | Pháp Sư Cấu Rỉa | 1420 +162 | 53 +2.9 | 25 +3.7 | 31 +1.6 | 0.66 +1.8% | 3.4 | 5.2 | Mana | `#e6b84a` |
| **Classic** | Đấu Sĩ VL | 1520 +170 | 61 +3.4 | 31 +3.9 | 32 +1.8 | 0.70 +2.5% | 3.5 | 1.7 | Mana | `#f0f0f0` |

---

## 1. SNIPER — Xạ thủ bám tường
*Tự xây chỗ nấp, rồi bắn xuyên qua nó.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Bám Tường** | — | Đứng sát tường, cột hoặc Dấu Cộng 0.4s thì **bám**: +20% sát thương, +1.5 tầm, 40% Kháng Đẩy. Di chuyển là mất |
| NT | **Hòa Vào Tường** | 6 | Ở cách tường, cột, Dấu Cộng hoặc bụi cây dưới 1 đv trong 0.4s thì **tàng hình**, đi dọc theo tường vẫn giữ. Bắn, dùng chiêu, trúng đòn hoặc rời tường quá 1s thì hiện ra, bắt đầu hồi 6s. Địch cách dưới 2.5 đv thấy bóng mờ; tia ngắm vẫn thấy được |
| S1 | **Phát Xuyên** | 8→6 · 50 | Ngắm 0.8s, tia đỏ, khóa 0.3s cuối (tia hóa trắng). Đường 14 đv **xuyên mọi thứ**, kể cả tường và khiên: 100→280 +105% SMVL. Bị choáng hoặc đẩy thì mất phát, hoàn nửa hồi |
| S2 | **Dấu Cộng** | 18→14 · 60 | Dựng hai bức tường chữ thập, mỗi cánh 2 đv, 6s, tâm trong 5 đv: **tường thật**, chặn địch và đạn địch; đạn thường của Sniper xuyên qua |
| S3 | **Giật Súng** | 13→10 · 40 | Bắn sát: nón 2.5 đv 60→180 +50% SMVL, **đẩy 1.5 đv**, Sniper bật lùi 4 đv |
| S4 | **Phát Bắn Định Mệnh** | 110/95/80 · 100 | Ngắm 1.5s, sân tối: 700/1000/1300 +220% SMVL xuyên cả sân, **đẩy 3 đv** |
| P | **Bụi Lùm** | 16 | Ném hạt giống trong 4 đv: 0.4s sau mọc bụi cây 1.8 đv, sống 7s, tối đa 1 bụi. **Kẻ ngoài bụi không thấy người trong bụi**, đạn vẫn bay qua. Bụi tính là chỗ bám của Sniper. Bắn từ trong bụi lộ vị trí 1s. Chiêu lửa đốt cháy bụi |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Ngắm Nhanh:** S1 ngắm 0.5s, −12% sát thương | **Đạn Nổ:** S1 nổ thêm 1.5 đv 30% | **Chỗ Quen:** bám chỉ cần 0.15s |
| **6** | **Đạn Ghim:** S1 **đẩy 2 đv** | **Tường Gai:** chạm Dấu Cộng nhận 40 +8/cấp (mỗi 1s) | **Đổi Ổ Bắn:** S3 bật tới điểm bám gần nhất trong 6 đv |
| **9** | **Đạn Kép:** mỗi S1 thứ 3 bắn thêm viên 50% | **Tường Dày:** Dấu Cộng 9s | **Ngụy Trang:** Hòa Vào Tường hồi 4s; phát bắn đầu từ tàng hình +20% sát thương |
| **12** | **Dấu Cộng Xoay:** chữ thập quay chậm, **đẩy 1 đv** kẻ bị quét | **Săn Đầu:** S1 trúng ở trên 9 đv +25% | **Không Trượt:** S4 trượt hoàn 50% hồi |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Bám | Tựa lưng, chân đạp tường, súng kê lên | | |
| S1 | Tia đỏ mảnh, ống ngắm lóe, tia trắng | Một vệt thẳng xuyên hết sân | Lỗ tròn trên mọi thứ nó đi qua |
| S2 | Ném hộp | Bê tông sọc vàng đen bật lên | |
| S3 | Kẹp nách | Nổ, bật lùi | Khói |
| Hòa Vào Tường | Áo lá ngả theo màu tường | Người mờ dần, chỉ còn đốm ống ngắm | Hiện ra: lá rơi lả tả |
| P | Búng hạt giống | Bụi lá rêu bung lên | Lá rung nhẹ khi có người bên trong |
| S4 | Sân tối, tiếng tim đập, chỉ còn tia ngắm | Im lặng 0.1s rồi nổ | Khựng cực mạnh, vỏ đạn rơi |

**🤖 Tự chơi** — Luôn tìm chỗ bám **xa địch nhất nhưng còn thấy đường đạn**. **Nhịp chính:** tàng hình → đổi chỗ dọc tường → S1 → chờ 6s rồi lặp lại; không bắn hai lần liền ở một chỗ. Sàn vực hoặc giữa sân không có tường: P tạo bụi, hoặc S2 dựng tường rồi nấp. S2 đặt giữa mình và địch, hoặc trước mặt kẻ đang lao tới. S1 khi địch bị vướng tường, đang niệm, hoặc đi thẳng. S3 khi bị áp dưới 2.5 đv. S4 khi địch bị chậm hoặc kẹt góc chữ thập. Cấm: ngắm khi địch cách dưới 4 đv; bám tường sát mép vực.
**👁 Gặp Sniper** — **Cột không che được Phát Xuyên.** Mất dấu: đừng đứng yên, đi ngang và tiến về bức tường gần chỗ thấy lần cuối; vào trong 2.5 đv là thấy bóng. Bụi cây: ném chiêu diện rộng vào giữa bụi hoặc bước vào trong. Vừa bắn xong: có 6s Sniper không tàng hình được. Nhìn tia: đỏ thì cứ đi, **vừa hóa trắng thì đổi hướng**. Lao vào lúc Sniper đang ngắm; một cú choáng hoặc đẩy là mất phát.

---

## 2. AURUM — Giả kim sư
*Lưu huỳnh, thủy ngân, muối. Hai viên, một công thức.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Ba Nguyên Chất** | — | Giữ 2 ô nguyên chất, địch thấy được. S1 lấy 🔥, S2 lấy 💧, S3 lấy 🧂. Đủ 2 ô: đòn thường kế thành **bình pha** ném 6 đv. **Đòn Phép:** các đòn thường khác thêm 5 +1/cấp +10% SMPT |
| S1 | **Lưu Huỳnh** 🔥 | **3 lượt**, mỗi lượt 5→3.5 · 25 | Tia lửa 6 đv: 45→130 +34% SMPT |
| S2 | **Thủy Ngân** 💧 | **3 lượt**, mỗi lượt 9→7 · 28 | Lướt 2.5 đv, để vệt bạc 2s chậm 30%, 40→115 +24% SMPT. Hai lần lướt cách nhau 0.6s |
| S3 | **Muối** 🧂 | **3 lượt**, mỗi lượt 10→8 · 28 | Vỏ muối: khiên 50→150 +26% SMPT +4% máu tối đa, 2s. Bấm tiếp thì thay khiên cũ, không cộng |
| S4 | **Đại Công Trình** | 100/85/70 · 100 | Báo 0.6s, vẽ **vòng luyện kim** 4.5 đv dưới chân mình, 7s, **đứng yên một chỗ**. Trong vòng: S1–S3 không tốn lượt và mana, bình ném ra ngay khi đủ 2 ô và mạnh ×1.3. Mỗi **công thức khác nhau** ném trúng địch thắp một góc vòng. **Hoàn thành:** địch trong 7 đv hóa tượng vàng rồi nổ. Bảng bên dưới |

### S4 — Đại Công Trình
| Góc đã thắp | Khi kết thúc |
|---|---|
| 0 | Không có gì |
| 1 | 180/270/360 +60% SMPT, chậm 40% 1.5s |
| 2 | 380/570/760 +110% SMPT, hóa vàng 0.8s |
| **3: Đá Triết Gia** | **Nổ ngay lúc thắp góc thứ ba:** hóa vàng 1.2/1.4/1.6s, rồi 650/950/1250 +190% SMPT; Aurum hồi 20% máu tối đa |

- Bình **Hồi Phục** thắp góc khi tự uống trên 50% khả năng hồi (đang mất đủ máu), không cần trúng địch.
- Hóa vàng: đứng yên, nhận thêm 25% sát thương. Kết thúc cần địch trong 7 đv quanh Aurum; ra ngoài thì thoát.
- Aurum bước ra khỏi vòng hoặc bị đẩy ra quá 1s: vòng tắt, tính theo số góc đã có. **Đẩy Aurum ra ngoài là cách phá chiêu.**
- Bấm S1–S3 trong vòng cách nhau ít nhất 0.35s.

| Công thức | Bình | Tác dụng *(cơ bản 60 +12/cấp +45% SMPT)* |
|---|---|---|
| 🔥🔥 | **Lửa** | 2 đv, ×1.2, thiêu 3s |
| 💧💧 | **Thủy Ngân** | Vũng 2.5 đv 3s, chậm 40%, ×0.8 |
| 🧂🧂 | **Hóa Đá** | ×0.8, trói 0.8s; mọc khối đá làm vật cản 4s |
| 🔥🧂 | **Thuốc Nổ** | 2.5 đv, ×1.3, **đẩy 2.5 đv** |
| 🔥💧 | **Axit** | ×1, xóa khiên, −20% giáp và kháng phép 4s |
| 💧🧂 | **Hồi Phục** | Tự uống: hồi 70 +14/cấp +40% SMPT +4% máu tối đa, +15 giáp 3s |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Ăn Mòn:** đòn thường −6% giáp 3s, dồn 3 lần | **Tay Nhanh:** bình bay nhanh hơn 40% | **Lọ Lớn:** vùng bình +25% |
| **6** | **Hóa Vàng:** bình trúng công trình hoặc vật triệu hồi thì gấp ba sát thương, hồi 3% máu | **Xúc Tác:** tối đa 4 lượt mỗi chiêu | **Dự Phòng:** dưới 35% máu tự uống Hồi Phục (mỗi 25s) |
| **9** | **Lò Luyện:** đứng yên 1s thì bình kế +30% | **Axit Đậm:** Axit −30% | **Thuốc Nổ Mạnh:** đập tường vì Thuốc Nổ choáng thêm 0.6s |
| **12** | **Tam Nguyên:** 3 ô, bình gộp 2 công thức, mỗi phần 70% | **Trường Sinh:** đòn chí tử thì hóa vàng 2s, còn 20% máu (1 lần mỗi trận) | **Vàng Ròng:** mỗi hiệp có từ 5 bình trúng: +200 vàng |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1–S3 | Rút ống nghiệm | Viên ngọc cam, bạc, trắng bay lên quay trên vai | |
| Pha | Hai viên nhập vào bình, sủi bọt 0.2s | Bình cong, **màu theo công thức** | Vỡ, mỗi loại một hình nổ |
| S4 | Quỳ, quẹt phấn đỏ, vòng luyện kim ba góc hiện | Mỗi công thức mới: một góc bùng sáng theo màu bình | Đủ ba góc: đá đỏ mọc giữa vòng, địch hóa vàng từ chân lên rồi vỡ tung thành xu |

**🤖 Tự chơi** — Quyết định **công thức trước**, rồi mới bấm chiêu: địch có khiên → Axit; địch gần tường hoặc vực → Thuốc Nổ; bị áp sát → Thủy Ngân hoặc Hóa Đá; dưới 45% máu → Hồi Phục; còn lại → Lửa. **S4** khi địch trong 5 đv và đang bị chậm hoặc trói: ném 🔥💧 Axit → 🧂🧂 Hóa Đá để giữ → 🔥🧂 Thuốc Nổ hoặc 🔥🔥 Lửa. Bị ép thì thay một bình bằng Hồi Phục. Cấm: bấm chiêu khi đủ 2 ô mà chưa ném bình; dùng hết cả 3 lượt Thủy Ngân, luôn giữ 1 lượt để thoát.
**👁 Gặp Aurum** — Nhìn **hai viên trên vai** để biết bình kế: 🔥🧂 thì tránh xa tường và vực, 💧🧂 thì dồn sát thương ngay. Bình bay cong, bước ngang là né được. Vòng luyện kim đã thắp hai góc: chạy ra ngoài 7 đv, hoặc đẩy Aurum khỏi vòng.

---

## 3. CLASSIC — Quả bóng đầu tiên
*Không có gì đặc biệt. Chỉ là đánh càng lâu càng đau. Tướng dễ nhất, dành cho người mới.*

Tạo hình: võ sĩ mặc đồ trắng trơn, mặt nạ tròn có hai chấm mắt.

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Càng Chạm Càng Đau** | — | Mỗi đòn hoặc chiêu trúng: +1.5% sát thương, tối đa 20 tầng (+30%). 6s không trúng thì mất 5 tầng mỗi giây |
| S1 | **Đấm Thẳng** | 6→4 · 35 | 3 đv: 70→200 +70% SMVL, tính 2 tầng |
| S2 | **Lăn Bóng** | 11→8 · 45 | Cuộn tròn lăn 5 đv: 60→180 +55% SMVL, **đẩy 1.5 đv**. Chạm tường: **nảy ngược lại** một lượt |
| S3 | **Phồng Lên** | 14→10 · 45 | 1.5s giảm 35% sát thương, không bị đẩy; hết giờ bật ra 2.5 đv, **đẩy 1.5 đv** |
| S4 | **Cú Chạm Cuối** | 90/75/60 · 100 | Lao 6 đv: 430/630/830 +150% SMVL, +3% mỗi tầng, choáng 0.7s |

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

## Danh sách 57 tướng từ đợt 1 tới đợt 10
| File | Tướng |
|---|---|
| `6_TUONG_MAU.md` | Valerius, Ryoma, Vesper, Ignatius, Elara, Roxie |
| `DOT_2.md` | Theron, Florian, Gideon, Koda, Borg, Death |
| `DOT_3.md` | Boran, Wukong, Ariston, Ratok, Kazuki, Tsukiyo |
| `DOT_4.md` | Zero, Percy, Raven, Dr. Vector, Jack, Clint |
| `DOT_5.md` | Alice, Mirage, Luca, Dahlia, Joker, Kip |
| `DOT_6.md` | Lyra, Diệp Thanh Phong, Bạch Diệp, Dr. Caelus, Justus, Olivia |
| `DOT_7.md` | Aria & Oktava, Victoria, Chrono & Neo, Galo, Harika, Hakari |
| `DOT_14.md` | Mira, Seren, Rinne, Aurelia, Kurena, Mochi |
| `DOT_9.md` | Dracula, Batter, Tesla, Lôi Minh, Rannata, July |
| `DOT_10.md` | Sniper, Aurum, Classic |
