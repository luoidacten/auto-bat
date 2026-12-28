# AUTO BATTLE — THIẾT KẾ TỔNG

> Bản ý tưởng và số liệu, **không có code**. Dựng lại từ bản Legacy: giữ đẩy lùi, đập tường, rớt đài, mệnh lệnh HLV; thay điểm văng % bằng **máu, giáp và bộ chỉ số MOBA**.
> Tướng đã làm lại (Roxie, Cassia, Elara, Boran, Valerius, Ryoma): `LAM_LAI.md`. Vesper, Ignatius: `6_TUONG_MAU.md`. Các tướng còn lại: `DOT_2.md` đến `DOT_18.md` (danh sách đủ 81 tướng: `DANH_SACH_TUONG.md`). Luật cho AI: `AI_CHIEN_DAU.md`; phối hợp 2v2 và lệnh đội: `AI_VO_DAI.md`. Cách tạo tướng mới và đưa nhân vật truyện vào game: `HUONG_DAN_TAO_TUONG.md`.
> Mọi con số là khởi điểm. Tôi mới ước lượng thời gian hạ gục bằng phép tính tay ở cấp 9 (mục 12), chưa thử trong trận thật.

## 1. Ba chế độ

| | ⚔ Solo 1v1 | 🏟 Võ Đài | 🎮 Tự Điều Khiển |
|---|---|---|---|
| Ai đánh | AI | AI | Bạn |
| Bạn làm gì | HLV: mua đồ, chọn nhánh, chọn lối đánh, ra mệnh lệnh | Như Solo, thêm Lõi nâng cấp | Tự tay di chuyển và ra chiêu |
| Quy mô | 1 đấu 1 | 4 đội, mỗi đội 2 tướng | 1 đấu 1 |
| Thắng khi | Thắng trước **3 hiệp** | Đội cuối cùng còn máu đội | Thắng trước **3 hiệp** |
| Thời lượng dự kiến | 6–8 phút | khoảng 15 phút | 6–8 phút |

Cả ba dùng **chung** tướng, chỉ số, trang bị và sàn đấu. Làm đấu máy trước, luật viết sẵn cho online.

## 2. Bộ chiêu của một tướng

| Ô | Tên | Ghi chú |
|---|---|---|
| NT | **Nội tại** | Luôn có |
| S1, S2, S3 | **3 chiêu thường** | Mỗi chiêu 5 cấp |
| S4 | **Chiêu cuối** | 3 cấp, mở ở cấp 6, lên ở 11 và 16 |
| P | **Chiêu phụ** | Chỉ tướng nào có mới có; không tốn điểm, mạnh theo cấp tướng |
| BT | **Phép bổ trợ** | Chọn 1 trước trận (mục 6) |
| TB | **Trang bị kích hoạt** | Mang 1 món (mục 7.3) |

- Mỗi cấp tướng có 1 điểm chiêu. Bạn chọn thứ tự ưu tiên trước trận, ví dụ S1 → S2 → S3; máy tự cộng.
- **Cây tiến hóa:** ở cấp **3, 6, 9, 12** chọn 1 trong 3 nhánh. Đây là cách một tướng có nhiều lối chơi.

## 3. Chỉ số

> 10 vai trò và 2 vai trò đặc biệt, khung chỉ số từng vai trò, **Đòn Phép** (đánh thường kèm sát thương phép) và xếp vai cho 81 tướng: `VAI_TRO_VA_TRANG_BI.md`.

| Chỉ số | Tác dụng |
|---|---|
| **Máu** | Hết là thua hiệp |
| **Sát Thương Vật Lý (SMVL)** | Đánh thường và chiêu vật lý |
| **Sức Mạnh Phép (SMPT)** | Chiêu phép |
| **Giáp / Kháng Phép** | Giảm sát thương vật lý / phép: nhận `100 / (100 + chỉ số)` |
| **Tốc Đánh** | Số đòn mỗi giây, tối đa 2.5 |
| **Chí Mạng** | Tỉ lệ đánh thường gây ×1.75 |
| **Tăng Tốc Chiêu** | Hồi chiêu thật = gốc × `100 / (100 + chỉ số)` |
| **Xuyên Giáp / Xuyên Phép** | Bỏ qua phần trăm trước, số cố định sau |
| **Hút Máu / Hút Máu Phép** | Hồi theo sát thương đánh thường / chiêu và Đòn Phép |
| **Kháng Hiệu Ứng** | Rút ngắn khống chế, trừ hất tung và bị đẩy |
| **Tốc Chạy** | Khoảng 3.3–3.7 đv/giây |
| **Tầm Đánh** | Cận chiến 1.3–1.8, tầm xa 5–6.2 |
| **Kháng Đẩy** | Rút ngắn quãng bị chiêu đẩy (mục 4); gốc là 0% |
| **Mana hoặc tài nguyên riêng** | Hồi đầy đầu mỗi hiệp. Tướng dùng mana tự hồi 1% mana tối đa mỗi giây trong hiệp |

`1 đv` ≈ bề ngang một tướng. Sát thương **chuẩn** bỏ qua mọi giáp.

### Hồi máu và khiên
- Hồi máu và khiên từ chiêu gồm 3 phần: **số gốc + % SMPT hoặc SMVL + % máu tối đa của người nhận**. Buff cho người trâu thì được nhiều hơn.
- Tổng khiên trên một người tối đa **50% máu tối đa** của họ. Nhiều khiên thì cái sắp hết giờ bị trừ trước.
- **Giảm hồi máu:** lấy mức cao nhất, không cộng dồn, trần **60%** *(trừ hiệu ứng ghi "không hồi máu được")*. Áp dụng cho hồi máu và hút máu, không áp dụng cho khiên và máu lúc hồi sinh.
- **Phá Khiên:** khiên **mới nhận** ít đi theo % ghi, và sát thương lên khiên đang có tăng theo % ghi. Lấy mức cao nhất, không cộng dồn.

### Chiêu cuối
- Chiêu cuối là lúc **lật kèo**: gây rất nhiều sát thương, hồi rất nhiều máu, hoặc biến tướng thành thứ khác hẳn trong vài giây. Càng khó trúng hoặc càng phải đánh đổi thì càng mạnh.
- **Trần an toàn:** một lần dùng chiêu cuối (kể cả mọi nhát, mọi quả của nó) không lấy quá **65% máu tối đa** của một tướng. Kết liễu và lá Thần Chết của Joker không tính vào trần này. Chiêu cuối kiểu cường hóa chỉ tính phần sát thương của chính chiêu, không tính đánh thường trong lúc đó.

## 4. Đẩy lùi, đập tường, rớt đài

**Đẩy lùi chỉ đến từ chiêu.** Mỗi chiêu ghi sẵn quãng đẩy của nó, ví dụ "đẩy 2.5 đv" là đẩy đúng 2.5 đv.

- **Máu còn nhiều hay ít không ảnh hưởng.** Đầy máu hay gần chết đều bị đẩy xa như nhau.
- **Đánh thường không bao giờ đẩy.** Chiêu nào không ghi "đẩy" thì không đẩy.
- Phép bổ trợ và trang bị kích hoạt ghi rõ quãng đẩy cũng tính như chiêu.
- **Kháng Đẩy** chỉ có từ vài món đồ và vài chiêu, rút ngắn quãng bị đẩy theo %. Mặc định mọi tướng là 0%, tối đa 60%.

| Luật | Chi tiết |
|---|---|
| **Đập tường** | Bị đẩy trúng tường hoặc cột: choáng **0.5s**, thêm 0.1s cho mỗi đv còn dư (tối đa 1s), nhận 40 +10/cấp sát thương vật lý. Mỗi người chỉ dính 1 lần mỗi 4s |
| **Rớt đài** | Bị đẩy ra ngoài mép ở sàn có vực: **chết ngay**, còn bao nhiêu máu cũng thua hiệp |
| **Đi bộ và tự lướt** | Không bao giờ tự rơi; tới mép thì dừng |
| **Trụ Vững** | Vừa bị đẩy từ 2 đv trở lên thì 2s kế lực đẩy còn một nửa, để không bị đẩy liên hoàn |
| **Kết liễu, bất tử, hồi sinh** | Kết liễu không giết được kẻ đang bất tử; kẻ có hồi sinh vẫn hồi sinh. Rớt vực thì cả hai đều vô dụng |
| **Nhiều thứ cứu mạng cùng lúc** | Một đòn chí tử chỉ kích **một** thứ, theo thứ tự: chiêu đang bật → nhánh hoặc nội tại tướng → trang bị → Lõi. Mỗi hiệp một tướng thoát chết tối đa 2 lần. Máu nhận khi hồi sinh không bị giảm hồi máu |
| **Vừa vào hiệp** | 5s đầu không ai rớt được: mép có rào sáng, rồi rào tắt |
| **Cứu mình** | Đang bay ra ngoài vẫn dùng được Tốc Biến hoặc Neo Trọng Lực, nếu còn hồi và không bị choáng |

## 5. Một trận Solo

| Hiệp | Cấp | Vàng nhận | Mở thêm |
|---|---|---|---|
| 1 | 3 | 3000 | Nhánh tiến hóa cấp 3 |
| 2 | 6 | 3000 | Chiêu cuối, nhánh cấp 6 |
| 3 | 9 | 3000 | Nhánh cấp 9 |
| 4 | 12 | 3000 | Nhánh cấp 12 |
| 5 | 15 | 3000 | — |

- Người thua hiệp trước nhận thêm **400 vàng**, để trận không lăn cầu tuyết.
- **Pha chuẩn bị 30s:** mua đồ, chọn nhánh, chọn lối đánh, chọn 3 mệnh lệnh.
- **Pha đấu:** máu và mana đầy, hồi chiêu về 0. Riêng chiêu cuối vào hiệp còn hồi 8s.
- **Giây 45:** sàn thu hẹp dần. Sàn có vực thì rìa vỡ từng mảng; sàn có tường thì vòng lửa khép lại (3% máu tối đa mỗi giây, chuẩn).
- **Giây 75:** mọi sát thương +10% mỗi 3s, hồi máu và khiên mới −60%.
- Cùng chết trong 0.1s: hòa hiệp, đánh lại, không cộng vàng.

### Bạn điều khiển AI bằng gì
**Lối đánh** (chọn trước mỗi hiệp):

| Lối đánh | AI ưu tiên |
|---|---|
| Lao vào | Rút ngắn khoảng cách, xả chiêu sớm |
| Cân bằng | Đổi chiêu khi có lợi |
| Thả diều | Giữ mép tầm đánh, vừa lùi vừa bắn |
| Rình rập | Chờ đối thủ dùng chiêu thủ hoặc chiêu né rồi mới vào |
| Săn mép | Luôn đứng phía trong, tìm góc đẩy đối thủ vào tường hoặc vực |

**Mệnh lệnh** (mang 3 loại, mỗi hiệp có **4 lượt**, cách nhau 6s):

| Lệnh | Tác dụng |
|---|---|
| 📣 Tất tay! | 4s chỉ tiến và xả chiêu, không né |
| 🏃 Rút lui! | 3s chạy ra xa, giữ chiêu |
| ✋ Giữ chiêu cuối! | Khóa chiêu cuối tới khi bấm lại |
| ⚡ Tung chiêu cuối! | Dùng ngay khi hợp lệ |
| 🧭 Về giữa sân! | Tránh mép và tường |
| 🧪 Dùng trang bị! | Kích hoạt món TB ngay |
| 🎭 Lệnh riêng của tướng | Mỗi tướng có 1, ví dụ Valerius: "Giơ khiên!" |

**AI chơi sạch:** hai bên cùng luật, cùng phản xạ 0.2–0.35s, không đọc trước chiêu của nhau. Độ khó chỉ đổi phản xạ và độ khôn khi chọn chiêu, không cộng chỉ số ẩn.

## 6. Phép bổ trợ *(chọn 1)*

| Phép | Hồi | Tác dụng |
|---|---|---|
| 🌀 **Tốc Biến** | 60s | Dịch chuyển 4 đv; dùng được khi đang bị đẩy bay |
| ⚓ **Neo Trọng Lực** | 40s | 1.5s không thể bị đẩy, kéo hay hất tung; dùng giữa không trung thì rơi thẳng xuống sàn nếu còn trong 2 đv quanh mép |
| 💚 **Hồi Máu** | 60s | Hồi 15% máu tối đa, +30% tốc chạy 1s |
| 🛡 **Lá Chắn** | 45s | Khiên 150 +20/cấp +7% máu tối đa, trong 2.5s |
| 🔥 **Thiêu Đốt** | 50s | 80 +20/cấp sát thương chuẩn trong 5s, giảm 40% hồi máu |
| 🥀 **Kiệt Sức** | 50s | Trong 2.5s mục tiêu chậm 30% và gây ít hơn 35% sát thương |
| ✊ **Thanh Tẩy** | 50s | Xóa khống chế, 1s kế miễn khống chế |
| 💥 **Sóng Xung Lực** | 40s | Đẩy mọi kẻ địch trong 3 đv ra 3 đv |

Hồi của phép tính xuyên hiệp: hiệp sau dùng tiếp phần còn lại, giảm 30s mỗi lần nghỉ.

## 7. Trang bị
- **6 ô:** 1 giày, 4 món thường, **1 trang bị kích hoạt**.
- Mỗi hiệp mua được khoảng một món lớn. Bán lại hoàn 70%, hoàn đủ nếu mua trong cùng pha chuẩn bị.
- Mỗi nội tại chỉ tính 1 lần. Hồi chiêu nội tại về 0 đầu mỗi hiệp.

> Món mới theo từng vai trò, bộ đồ gợi ý và luật AI đổi món: `VAI_TRO_VA_TRANG_BI.md` mục 4 và 5.

### 7.1. Giày *(1100 vàng, đều +0.35 tốc chạy)*
| Giày | Thêm |
|---|---|
| Giày Cuồng Nộ | +30% tốc đánh |
| Giày Pháp Sư | +15 xuyên phép |
| Giày Thép | +25 giáp, −10% sát thương đánh thường nhận |
| Giày Thủy Ngân | +25 kháng phép, +25% kháng hiệu ứng |
| Giày Đinh | +15% Kháng Đẩy, đập tường choáng ngắn hơn 40% |

### 7.2. Món thường
**Đấu sĩ, sát thủ**
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Rìu Đồ Tể | 2900 | +35 SMVL, +300 máu | Đánh trúng: giảm 4% giáp mục tiêu, tối đa 6 lần, 6s |
| Kiếm Song Sinh | 2900 | +35 SMVL, +15 tăng tốc chiêu | Sau khi dùng chiêu, đòn đánh kế +60% SMVL |
| Huyết Kiếm | 3000 | +40 SMVL, +15% hút máu | Hút máu dư thành khiên, tối đa 200 +4% máu tối đa |
| Dao Găm Bóng Đêm | 2800 | +45 SMVL, +15 xuyên giáp | Đứng yên hoặc tàng hình quá 1.5s: đòn kế +70 +8/cấp |
| Chùy Phá Thành | 2800 | +30 SMVL, +250 máu | Chiêu của bạn làm địch đập tường thì gây thêm 6% máu tối đa |
| Lưỡi Hái Tàn Cuộc | 3000 | +45 SMVL, +10 tăng tốc chiêu | Mục tiêu dưới 35% máu: +12% sát thương |

**Xạ thủ**
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Vô Cực Cung | 3200 | +50 SMVL, +25% chí mạng | Chí mạng ×2.0 |
| Nỏ Gió | 2700 | +35% tốc đánh, +20% chí mạng | Cứ 3 đòn: đòn thứ ba nảy thêm 50 +6/cấp phép |
| Cung Diệt Khổng Lồ | 2900 | +35 SMVL, +20% tốc đánh | Đánh thường thêm 4% máu hiện tại của mục tiêu |
| Tên Xuyên Tâm | 3000 | +35 SMVL, +20% chí mạng | +30% xuyên giáp |

**Pháp sư**
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Mũ Đại Pháp | 3300 | +110 SMPT | Tổng SMPT +20% |
| Quyền Trượng Hư Không | 2900 | +75 SMPT | +35% xuyên phép |
| Mặt Nạ Tro Tàn | 2800 | +65 SMPT, +300 máu | Chiêu đốt 1.5% máu tối đa mỗi giây, 3s |
| Trượng Băng | 2700 | +65 SMPT, +300 máu | Chiêu làm chậm 25% trong 1s |
| Tiếng Vọng | 2800 | +75 SMPT, +20 tăng tốc chiêu | Mỗi 8s: chiêu trúng nổ thêm 70 +25% SMPT |
| Trâm Sao | 2700 | +70 SMPT, +15 tăng tốc chiêu | Hồi 60% mana đã tốn khi chiêu trúng |

**Đỡ đòn**
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Giáp Gai | 2600 | +300 máu, +60 giáp | Phản 15 +12% giáp phép khi bị đánh thường; giảm 40% hồi máu của kẻ đánh |
| Áo Choàng Tinh Linh | 2700 | +400 máu, +55 kháng phép | Hồi máu và khiên nhận +20% |
| Trái Tim Núi | 3000 | +700 máu | 5s không bị đánh: hồi 3% máu mỗi giây |
| Áo Choàng Lửa | 2700 | +400 máu, +45 giáp | Đốt quanh người 20 +2/cấp phép mỗi giây |
| Khiên Phù Thủy | 2700 | +350 máu, +45 kháng phép | Mỗi 25s chặn 1 chiêu |
| Đai Bàn Thạch | 2700 | +350 máu, +30 giáp, +30 kháng phép | +20% Kháng Đẩy; bị đẩy thì nhận khiên 100 +15/cấp +3% máu tối đa |

### 7.3. Trang bị kích hoạt *(mang 1 món, 2600 vàng)*
| Món | Hồi | Chỉ số | Kích hoạt |
|---|---|---|---|
| ⏳ **Đồng Hồ Cát** | 60s | +60 SMPT, +35 giáp | Hóa vàng 2s: bất động, không nhận sát thương, không bị đẩy |
| 🗡 **Gươm Tàn Bạo** | 30s | +35 SMVL, +20% tốc đánh | Chém 12% máu tối đa mục tiêu trong 4 đv và cướp 25% tốc chạy 2s |
| 🚀 **Đai Tên Lửa** | 25s | +60 SMPT, +250 máu | Lướt 3 đv, bắn 5 tia lửa hình quạt, tổng 120 +30% SMPT |
| 🌪 **Rìu Lốc** | 12s | +35 SMVL, +300 máu | Xoay rìu 2.2 đv: 90% SMVL, hồi máu 15% máu đã mất |
| 🧲 **Găng Từ Trường** | 30s | +350 máu, +40 giáp | Kéo mục tiêu trong 5 đv lại 2.5 đv |
| 🕊 **Lời Nguyện** | 45s | +350 máu, +20 tăng tốc chiêu | Hồi 100 +15/cấp +7% máu tối đa cho bản thân và đồng minh trong 5 đv |
| 🩸 **Khăn Thủy Ngân** | 45s | +35 SMVL, +40 kháng phép | Xóa mọi khống chế, kể cả áp chế |
| 🏹 **Cung Phong Thần** | 40s | +30 SMVL, +20% chí mạng | Lướt 3 đv rồi bắn 3 mũi tên, mỗi mũi 60% SMVL |

## 8. Sàn đấu *(lấy từ Legacy)*

| Sàn | Viền | Điểm riêng |
|---|---|---|
| **Đấu Trường Đá** | 🧱 Tường | 4 cột đá; đá lở có báo trước, choáng 0.5s |
| **Rừng Cổ Thụ** | 🧱 Tường | Bụi rậm che tầm nhìn, nhiều gốc cây chắn đạn |
| **Đền Sấm Sét** | 🧱 Tường | Tia sét giáng gần tướng, báo trước 1s |
| **Đảo Thiên Không** | 🕳 Vực | Bệ mây bật người về giữa sân |
| **Miệng Hỏa Sơn** | 🕳 Vực | Sàn nhỏ, mạch dung nham phun trào |
| **Bến Cảng Bão Tố** | 🕳 Vực | Sóng quét ngang có báo trước: chậm 40% trong 1.5s và nhận 60 sát thương, không đẩy |
| **Ngai Võ Thần** *(Võ Đài)* | Nửa tường, nửa vực | Ấn Võ Thần: chiếm 2s nhận +15% sát thương trong 8s |

- Kích thước Solo khoảng **22 × 16 đv**; Võ Đài khoảng **30 × 22 đv**.
- Màn chọn tướng hiện rõ biểu tượng 🧱 hoặc 🕳. Hai bên cấm mỗi người 1 sàn, còn lại bốc ngẫu nhiên. Một trận đánh trên cùng một sàn.

## 9. Võ Đài
- **4 đội × 2 tướng**, mỗi đội 100 **máu đội**. Chơi một mình: bạn quản **cả 2 tướng**. Chơi online: mỗi người quản 1 tướng.
- Mỗi vòng ghép cặp 2 trận 2v2. Đội thua mất máu đội: vòng 1–3 mất **15**, vòng 4–6 mất **25**, từ vòng 7 mất **35**. Còn 3 đội thì đội lẻ gặp **Bóng Ma** của một đội khác: thắng không được gì, thua vẫn mất máu.
- Bắt đầu cấp 3, mỗi vòng +2 cấp, tối đa 18. Mỗi vòng mỗi tướng nhận 2000 vàng, vòng đầu 3000.
- **Hồi sinh đồng đội:** ngã xuống để lại vòng hồn 10s. Đồng đội đứng trong vòng đủ 3s thì cứu dậy với 30% máu, mỗi tướng 1 lần mỗi vòng. **Rớt vực thì không cứu được.** Người cứu bị choáng thì tạm dừng, bị đẩy ra thì tụt dần, địch đứng trong vòng thì dừng hẳn.
- **Lệnh đội và chiến thuật đội:** mang 4 lệnh (ít nhất 2 lệnh đội), 5 lượt mỗi vòng, chọn 1 trong 6 chiến thuật trước mỗi vòng. Chi tiết: `AI_VO_DAI.md`.
- **Chống khóa cứng:** bị choáng, trói, ngủ, hất tung cộng lại 3s trong 5s thì 2s kế miễn những thứ đó.
- **Hoa hồi máu:** từ giây 15, 2 bông mọc ở hai bên sân, chạm vào hồi 10% máu.
- Giây 40 sàn bắt đầu thu hẹp.

### Lõi nâng cấp
Chọn 1 trong 3 trước **vòng 2, 4, 6, 8**; đổi lại được 1 lần mỗi lượt. Vòng 2 ra Bạc, vòng 4 và 6 ra Vàng, vòng 8 ra Lăng Kính.

| 🥈 Bạc | 🥇 Vàng | 💎 Lăng Kính |
|---|---|---|
| **Chân Nhẹ:** +12% tốc chạy | **Vừa Đi Vừa Chém:** đòn đánh giảm 0.4s hồi chiêu | **Khổng Lồ:** to ×1.4, +35% máu, +30% Kháng Đẩy |
| **Da Dày:** +300 máu | **Bóng Bida:** kẻ bị chiêu của bạn đẩy đập trúng kẻ khác thì cả hai choáng 0.75s | **Song Đấu:** S1 dùng hai lần, lần hai 60% sát thương |
| **Mở Hàng:** 6s đầu vòng +20% sát thương | **Nhà Giả Kim:** mua đồ rẻ hơn 20% | **Tường Vô Hình:** đẩy kẻ địch 2 đv trở lên thì tính như đập tường |
| **Hút Nhẹ:** +8% hút máu mọi nguồn | **Tim Sắt:** dưới 30% máu nhận khiên 25% máu tối đa, 1 lần mỗi vòng | **Bất Tử Điểu:** đòn chí tử thì hồi sinh 35% máu, 1 lần mỗi 2 vòng |
| **Nhanh Tay:** +20 tăng tốc chiêu | **Bom Hẹn Giờ:** chiêu cuối trúng gắn bom, 2s sau nổ 8% máu tối đa | **Hai Phép:** mang thêm 1 phép bổ trợ |
| **Bám Rễ:** +20% Kháng Đẩy, miễn nhiễm địa hình | **Đồng Lòng:** đứng gần đồng đội 4 đv, cả hai +12% sát thương | **Hai Bảo Vật:** mang thêm 1 trang bị kích hoạt |

## 10. Tự Điều Khiển
| | PC | Điện thoại |
|---|---|---|
| Di chuyển | WASD | Cần trái |
| Đánh thường | Giữ chuột trái | Nút lớn bên phải |
| S1 / S2 / S3 | Q / E / F | 3 nút vòng cung |
| Chiêu cuối | R | Nút vàng |
| Chiêu phụ | Shift | Nút nhỏ, ẩn nếu tướng không có |
| Phép bổ trợ | Space | Nút tròn trên |
| Trang bị kích hoạt | 1 | Nút vuông trên |

- Giữ nút để xem vùng chiêu, thả để tung, kéo vào ✕ để hủy. Chạm nhanh thì tự ngắm.
- Đối thủ là AI (Dễ / Vừa / Khó) hoặc người thật khi có online.

---

## 11. Đồ họa và hoạt ảnh

### 11.1. Phong cách chung: "Truyện tranh mực và ánh màu"
- **Đã chốt:** nhân vật và sàn 3D tô kiểu truyện tranh, hiệu ứng chiêu 2D, chạy trên web bằng Three.js. Hướng dẫn làm hình: `DO_HOA.md`. Tướng dựng thẳng bằng khối trong game, mô tả đủ 64 tướng: `TAO_HINH_TUONG.md`.
- **Góc nhìn:** xiên từ trên khoảng 50°, thấy rõ mặt sàn, mép vực và cả vũ khí của tướng.
- **Tướng:** tỉ lệ khoảng 3,5 đầu, đầu và vũ khí to hơn thật. Viền mực đậm, tô 2 tông sáng tối, không dùng bóng mờ phức tạp.
- **Hiệu ứng:** nét cọ quét, đầu nhọn đuôi xơ, lõi trắng rồi tới màu tướng.
- **Sàn đấu:** màu trầm, bão hòa thấp hơn tướng và chiêu khoảng 40%, để chiêu luôn nổi nhất.
- **Nhận ra trong 1 giây:** mỗi tướng có một dáng bóng đen riêng và **một màu chủ** duy nhất.

| Tướng | Màu chủ | Dáng | Chất hiệu ứng |
|---|---|---|---|
| Valerius | Xanh thép `#5aa9ff` | Khiên to gần bằng người | Mảng khối vuông, tia thép |
| Ryoma | Đỏ hồng `#ff5a7a` | Khăn dài bay phía sau | Nét mực mảnh, cánh hoa |
| Vesper | Tím than `#8a5cff` | Cúi thấp, áo choàng rách | Khói mực, vệt dao |
| Ignatius | Cam lửa `#ff7a3a` | Trượng cao, cổ áo lớn | Lửa cuộn, tàn tro |
| Elara | Xanh lá `#7ad67a` | Cung dài, tóc buộc cao | Vệt sao, gió |
| Roxie | Vàng cam `#ffb030` | Cờ lê to, kính bảo hộ | Bánh răng, hơi nước, tia hàn |

### 11.2. Mỗi chiêu đủ 4 nhịp
| Nhịp | Để làm gì | Thời lượng |
|---|---|---|
| **1. Lấy đà** | Dáng báo trước, vũ khí lóe sáng để đối thủ kịp đọc | Chiêu nhỏ 0.1–0.2s, chiêu lớn 0.3–0.6s, chiêu cuối 0.5–1s |
| **2. Tung** | Động tác nhanh nhất, có vệt mờ | 0.05–0.15s |
| **3. Trúng** | Khựng hình, chớp trắng, tia bắn, mục tiêu giật theo hướng lực | Khựng 0.03–0.12s |
| **4. Thu chiêu** | Vũ khí về chỗ, áo tóc đung đưa theo | 0.15–0.4s |

**Bốn luật:**
1. Đối thủ phải thấy **vùng trúng** trước khi bị trúng: phe bạn viền xanh, phe địch viền đỏ, độc lập với màu tướng.
2. Đòn càng mạnh, khựng hình càng lâu và rung màn hình càng mạnh. Đòn đánh thường **không** rung.
3. Trượt cũng phải thấy: vệt chém mờ, không chớp trắng, không khựng.
4. Hiệu ứng tan trong 0.5s, trừ thứ còn gây sát thương trên sàn.

| Mức | Khựng hình | Rung | Dùng cho |
|---|---|---|---|
| Nhẹ | 0.03s | Không | Đánh thường, đạn nhỏ |
| Vừa | 0.06s | 3px, 0.1s | S1, S2, S3 |
| Mạnh | 0.10s | 6px, 0.2s | Đập tường, chí mạng, chiêu tụ đầy |
| Cực mạnh | 0.12s, quay chậm 0.3s | 10px, 0.35s | Chiêu cuối, đòn kết liễu |

Trong Võ Đài giảm một nửa rung và bỏ quay chậm. Có tùy chọn tắt rung và giảm chớp.

### 11.3. Hoạt ảnh dùng chung
| Tình huống | Hình |
|---|---|
| Đứng, chạy | Thở nhẹ lệch nhịp theo tính cách; chạy nghiêng người, bụi dưới chân |
| Bị đẩy | Người gập lại, hai vệt chân cày trên sàn |
| **Đập tường** | Người bẹp vào tường, tường nứt hình mạng nhện, mảnh đá rơi, chữ "RẦM!" |
| **Sắp rớt đài** | Đứng sát mép: đá vụn rơi, viền đỏ nhấp nháy dưới chân |
| **Rớt đài** | Quay chậm 0.4s, tay với lại, nhỏ dần rồi lóe sáng ở đáy vực |
| Choáng | Sao vàng quay trên đầu, người lảo đảo |
| Trói chân | Rễ hoặc xích màu của kẻ gây ra quấn cổ chân |
| Hất tung | Bay lên, bóng dưới sàn nhỏ lại |
| Câm lặng | Dấu ✕ tím trước miệng, thanh chiêu xám đi |
| Khiên | Vỏ sáng bọc người, vỡ thành mảnh kính |
| Hồi máu | Hạt sáng xanh bay vào ngực |
| Máu dưới 25% | Thở gấp, ôm vết thương, viền thanh máu đập theo nhịp |
| Thắng / thua | Mỗi tướng 1 dáng thắng riêng; thua thì quỵ gối, vũ khí rơi |

### 11.4. Danh sách động tác cho mỗi tướng
Đứng, chạy, đánh thường 1 và 2, S1, S2, S3, S4, chiêu phụ (nếu có), trúng đòn, bay lùi, choáng, hất tung, gục, thắng. Ảnh chân dung chụp từ mẫu 3D.

**Cách tiết kiệm:** mẫu 3D tự xoay mọi hướng nên không vẽ nhiều góc. Tướng dáng người dùng chung bộ xương và các động tác trúng đòn, bay lùi, choáng, hất tung, gục. Chỉ làm riêng S1–S4, chiêu phụ và dáng thắng.

---

## 12. Cân bằng
- **Mục tiêu:** một hiệp giữa hai tướng ngang cấp kéo dài 20–40s, đủ dài để kịp xem chiêu và ra lệnh.
- **Ước lượng ở cấp 9 với 3 món đồ**, giả định đòn trúng 60–75%: phần lớn cặp rơi vào 15–35s. Nhanh nhất là Elara đấu Elara (14s), lâu nhất là Valerius đấu Valerius (48s). Phép tính này chưa kể khoảng cách, khống chế, đập tường và rớt đài.
- Đẩy là vũ khí mạnh nhất ở sàn vực. Theo dõi tỉ lệ hiệp kết thúc vì rớt đài: nên ở mức **15–25%**. Cao hơn thì giảm quãng đẩy của từng chiêu gây rớt nhiều nhất.
- Không tướng nào thắng quá 55% tổng thể; kèo khắc chế được phép tới 60–65%.

## 13. Thứ tự làm
1. Solo 1v1 với Valerius và Elara trên Đấu Trường Đá: thử đẩy, đập tường, nhịp hiệp.
2. Đủ 6 tướng, thêm Đảo Thiên Không để thử rớt đài.
3. Trang bị, nhánh tiến hóa, mệnh lệnh.
4. Chế độ Tự Điều Khiển.
5. Võ Đài và Lõi nâng cấp.
6. Online, rồi thêm tướng.
