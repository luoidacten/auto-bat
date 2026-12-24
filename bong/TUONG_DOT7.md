# BG — TƯỚNG ĐỢT 7: SNIPER & GIẢ KIM SƯ

> Bản hướng dẫn thiết kế, không có code. Riêng dấu cộng của Sniper đã theo sân 1000 đang chạy; các số khoảng cách khác viết theo sân 640, đổi theo bảng ở `TUONG_DOT8.md` mục 10.

| Tướng | Bản sắc | Lối đánh | Ghi chú |
|---|---|---|---|
| **Sniper** | Bám tường ngắm bắn, đạn xuyên mọi thứ, dựng dấu cộng giữa sân | 🟢 Bắn xa / kiểm soát sân | Hai nội tại theo ý tưởng của bạn |
| **Aurum** | Gom nguyên liệu, pha bình theo công thức, hóa vàng | 🟢 Bắn xa / 🟠 Phép | Tự thiết kế toàn bộ, từ khóa **Giả Kim Thuật** |

---

## 1. SNIPER — Xạ thủ bám tường *(bắn xa · kiểm soát sân)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Xạ thủ bám tường | Đứng yên trên tường, một phát xuyên tất cả | 3 | 85 | 1.05 | 1 | 0.8 | 0.85 | `#7a8a5a` / `#1a2010` |

**Nội tại 1 — Bám Tường Ngắm Bắn**
- **Chạm tường khi súng đã nạp:** bám dính vào tường, **đứng yên** và ngắm.
  - Có tia ngắm đỏ mảnh từ nòng súng bám theo địch.
  - **Khóa hướng ở 0.3s cuối.** Tia ngắm đổi sang trắng để đối thủ có lúc né.
- **Ngắm 1.2s thì bắn:** viên đạn bay rất nhanh (tốc 2400) và **xuyên thủng mọi thứ**: bóng, vật thể, khiên, bóng giả, tường giữa sân. Chỉ dừng ở tường sân.
  - ×2.0 Dame lên mỗi bóng địch trên đường.
  - Gương Mirage và Vòm Xoáy của Kip **không** chặn được.
- Bắn xong rời tường, bật ra theo hướng ngược với hướng bắn (giật súng). Súng nạp lại trong 2.5s.
  - Trong lúc nạp, chạm tường thì nảy bình thường.
- **Bị chạm trong lúc ngắm:** bị đánh văng khỏi tường, mất phát đó, nạp lại ngay từ đầu.
- Chạm thân địch: ×0.5 Dame.
- Vẽ: lúc bám, súng dài chĩa ra khỏi bóng; ống ngắm lóe sáng ngay trước phát bắn.

**Nội tại 2 — Dấu Cộng Giữa Sân**
- Đầu vòng, giữa sân mọc **2 bức tường thật** cắt nhau tại tâm sân:
  - **1 tường ngang**, dài 560.
  - **1 tường dọc**, dài 560.
- Hai đầu mỗi tường cách tường sân 220, nên bóng vẫn đi qua lại giữa 4 ô được.
- **Co theo bo:** tường luôn dài bằng 56% cạnh bo (bo 400 thì tường dài 224, khe 88, chỉ vừa một bóng chuẩn đường kính 80). Bóng to hơn khe thì được đẩy sang ô rộng hơn; nếu mô phỏng thấy kẹt, cho dấu cộng biến mất khi bo dưới 500.
- Mọi bóng đều nảy vào dấu cộng. **Sniper bám được** vào dấu cộng như tường sân, nên có chỗ ngắm ngay giữa sân.
- **Đạn Sniper xuyên qua dấu cộng; đạn và bóng của địch thì không.** Sniper núp sau dấu cộng rồi bắn xuyên qua.
- Dấu cộng tồn tại tới hết vòng; Sniper chết thì dấu cộng mất.
- Vẽ: tường bê tông xám có vạch sơn vàng đen.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Đạn Nổ** — mỗi phát trúng nổ thêm bán kính 90, ×0.5 Dame | **Ngắm Nhanh** — ngắm chỉ 0.7s, nhưng mỗi phát ×1.7 thay vì ×2.0 | **Đạn Ghim** — phát trúng đẩy địch theo hướng đạn 500; đập vào tường thì tính **Đập Tường** |
| **B** | **Đổi Ổ Bắn** — cứ 2 lần bị chạm: dịch chuyển tới điểm trên dấu cộng xa địch nhất, bám vào và ngắm ngay (súng nạp đầy) | **Băng Đạn Kép** — cứ 3 phát: phát kế bắn 2 viên liền, cách nhau 0.15s | **Tường Gai** — cứ 4 lần chạm tường: dấu cộng mọc gai 4s, địch chạm vào nhận ×0.6 Dame |
| **C** | **Phát Bắn Định Mệnh** — mỗi 14s: lần bám kế ngắm 2s (sân tối, tia ngắm dày), rồi bắn ×7 Dame, xuyên luôn cả **tường sân**, ra mép bên kia | **Dấu Cộng Xoay** — sau 6s: dấu cộng bắt đầu xoay quanh tâm (1 vòng / 8s), quét và đẩy bóng địch | **Ngụy Trang** — mỗi 10s: lần bám kế **tàng hình** tới lúc bắn (không hiện tia ngắm đỏ, chỉ hiện tia trắng 0.3s cuối); phát đó chí mạng ×2 |

**P:** `dmg:2.6, aimT:1.2, lockT:.3, bulletSpd:2400, shotX:2, reload:2.5, recoil:450, body:.5, crossLen:.56, boomR:90, boomX:.5, aimT2:.7, shotX2:1.7, pinKnock:500, hopN:2, twinN:3, twinGap:.15, spikeN:4, spikeT:4, spikeX:.6, fateT:14, fateAim:2, fateX:7, spinT:6, spinTurn:8, camoT:10, camoX:2`

- **Nguồn:** hai nội tại theo ý tưởng của bạn (bám tường ngắm bắn, đạn xuyên mọi thứ; hai tường ngang và dọc giữa sân). Phần tiến hóa tôi thiết kế.
- **Khác Raven:**
  - Raven vẫn bay tự do, có quạ đi theo, và mạnh hơn khi ở xa.
  - Sniper **đứng yên** trên tường mỗi lần bắn, một phát xuyên tất cả, và **đổi hình sân** bằng dấu cộng.
- **Ghi chú:**
  - Dấu cộng làm sân thành 4 ô. Tướng húc (Koda, Rinne, Borg) có nhiều tường hơn để bật, nhưng cũng khó bay thẳng tới Sniper.
  - Tướng Thiết Lập (Rannata) và Tesla cũng được lợi từ dấu cộng. Đối đầu có Sniper luôn có thêm điểm này để tính.
- **Khắc chế:**
  - Bóng nhanh lao vào lúc Sniper đang ngắm (đánh văng là mất phát).
  - Kip dịch chuyển khỏi đường ngắm.
  - Mỡ Trơn (không bị bám) **không** chống được, vì Sniper tự bám tường chứ không bám địch.

---

## 2. AURUM — Giả kim sư *(bắn xa · phép · Giả Kim Thuật)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Giả kim sư | Gom nguyên liệu, pha bình, biến mọi thứ thành vàng | 3 | 95 | 1.0 | 1 | 0.9 | 0.9 | `#e6b84a` / `#3a2410` |

**Ý tưởng:** giả kim thuật dựa trên **ba nguyên chất**: Lưu Huỳnh (cháy), Thủy Ngân (lỏng), Muối (rắn), và giấc mơ **biến chì thành vàng**. Aurum gom nguyên chất từ cách bóng nảy, ghép 2 nguyên chất thành **một bình theo công thức**, rồi ném vào địch. Mỗi trận ra công thức gì phụ thuộc vào cách đánh.

**Nội tại — Ba Nguyên Chất**
- **Gom nguyên chất** (giữ 2 ô, vẽ thành 2 viên ngọc nhỏ trên bóng):

| Cách lấy | Nguyên chất | Màu |
|---|---|---|
| Chạm **tường** | 🧂 **Muối** | trắng |
| Chạm **địch** | 🔥 **Lưu Huỳnh** | vàng cam |
| **Bị** địch chạm | 💧 **Thủy Ngân** | bạc |

- **Đủ 2 ô** thì tự pha thành bình (0.3s, bóng sủi bọt) và **ném** vào địch (đạn cong, tốc 700). Bình vỡ khi trúng địch hoặc chạm sàn ở chỗ địch đứng lúc ném.
- **6 công thức:**

| Công thức | Bình | Hiệu ứng |
|---|---|---|
| 🔥 + 🔥 | **Bình Lửa** | Nổ bán kính 100, ×1.2 Dame, gây **Cháy** 3s |
| 🧂 + 🧂 | **Bình Hóa Đá** | Địch trúng bị **Nặng Nề** 2s; tại chỗ vỡ mọc một khối đá (vật cản thật, bán kính 30) trong 4s |
| 💧 + 💧 | **Bình Thủy Ngân** | Vũng bạc bán kính 110 trong 3s: địch trong vũng chậm 35% và nhận ×0.15 Dame mỗi 0.25s |
| 🔥 + 🧂 | **Thuốc Nổ** | Nổ bán kính 130, ×2 Dame, đẩy văng 500 (tính Đập Tường) |
| 🔥 + 💧 | **Bình Axit** | ×1 Dame, gắn **Vết Nứt** 3s, xóa ngay giáp và Bùa Chắn của địch |
| 🧂 + 💧 | **Bình Hồi Phục** | Không ném. Aurum **tự uống**: hồi 6 máu và có giáp 6 trong 3s |

- Chạm thân địch: ×0.6 Dame.
- **Đọc trận:** đánh áp sát nhiều sẽ ra Lửa và Thuốc Nổ; nảy tường nhiều sẽ ra Hóa Đá; bị dí nhiều sẽ ra Thủy Ngân và Hồi Phục. Aurum tự cân theo hoàn cảnh: càng bị đánh càng nhận được bình thủ.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Hóa Vàng** — chạm vật thể của địch (ụ pháo, cột, giáo, súng hỏa mai, búp bê, bóng giả, lính, quạ) thì phá ngay, rơi 1 đồng vàng; Aurum nhặt đồng vàng hồi 3 máu | **Ăn Mòn** — mỗi lần chạm địch gắn Vết Nứt 1.5s | **Chất Xúc Tác** — mỗi lần chạm tường có 30% lấy được **2** nguyên chất cùng lúc (dùng `sim.rnd()`) |
| **B** | **Tam Nguyên** — cứ 3 bình ném ra: bình kế được pha từ **3 nguyên chất** (2 ô + 1 ngẫu nhiên), gây đủ hiệu ứng của cả hai công thức ghép được, mạnh thêm 50% | **Bình Dự Phòng** — cứ 3 lần bị chạm: tự uống ngay một Bình Hồi Phục, không tốn nguyên chất | **Lò Luyện** — cứ 4 lần chạm tường: đặt một lò luyện tại đó (vật thể, 12 máu, 6s), lò tự pha và ném một bình ngẫu nhiên mỗi 2s |
| **C** | **Đá Triết Gia** — mỗi 15s: ném viên đá đỏ (cảnh báo vòng 0.6s quanh địch); trúng thì địch **hóa tượng vàng** 1.2s: đứng yên, nhận thêm 40% sát thương | **Vàng Ròng** — sau 6s: mỗi bình trúng địch +1 vàng luyện; đủ 5 thì **vòng mua sắm kế tiếp +1 vàng** (tối đa +2 mỗi vòng) | **Thuốc Trường Sinh** — mỗi 12s: tự pha Thuốc Trường Sinh: hồi 10% máu tối đa và xóa mọi hiệu ứng xấu |

**P:** `dmg:2.2, slots:2, brewT:.3, flaskSpd:700, body:.6, fireR:100, fireX:1.2, burnT:3, stoneHeavy:2, stoneR:30, stoneT:4, hgR:110, hgT:3, hgSl:.35, hgX:.15, hgTick:.25, bombR:130, bombX:2, bombKnock:500, acidX:1, acidCrack:3, potHeal:6, potSh:6, potT:3, coinHeal:3, rustT:1.5, catal:.3, triN:3, triX:1.5, spareN:3, ovenN:4, ovenHp:12, ovenT:6, ovenRate:2, stoneT2:15, stoneWarn:.6, goldT:1.2, goldTake:.4, pureT:6, pureN:5, pureMax:2, elixT:12, elixHeal:.1`

- **Nguồn:** tự thiết kế, từ khóa Giả Kim Thuật: ba nguyên chất cổ điển, pha chế theo công thức, hóa vàng, đá triết gia, thuốc trường sinh, lò luyện.
- **C2 Vàng Ròng cần máy chủ:**
  - Hiện vàng tính ở máy người chơi, còn `server.py` chỉ kiểm tra trang bị không vượt số vàng có thể kiếm được. Phải nới mức trần đó thêm 2 vàng mỗi vòng cho người có Aurum chọn C2, nếu không máy chủ sẽ từ chối.
  - Mô phỏng chỉ cần báo số vàng luyện cuối trận.
- **Vẽ:**
  - Bóng là một bình cầu thủy tinh có chất lỏng vàng bên trong, 2 viên ngọc nguyên chất lơ lửng trên đỉnh.
  - Bình ném ra đổi màu theo công thức để đối thủ đoán được thứ sắp vỡ.
- **Khắc chế:**
  - Bóng to bền chịu được đòn (Borg, Gideon), vì bình chỉ gây sát thương vừa phải.
  - Bóng nhanh né bình cong (Kip, Rinne).
- **Aurum khắc chế:** tướng triệu hồi và công trình (A1 Hóa Vàng phá vật thể ngay), tướng có khiên và giáp (Bình Axit).

---

## 3. Đối đầu đáng xem
| Cặp | Vì sao hay |
|---|---|
| Sniper vs Raven | Hai xạ thủ: một bên đứng yên xuyên tất cả, một bên bay tự do có quạ |
| Sniper vs Rannata | Dấu cộng giữa sân cắt đường bay, nhưng cũng cho thêm tường để chốt ray |
| Aurum vs Tesla / Aurelia / Victoria | Hóa Vàng phá sạch công trình và lính |
| Aurum vs Valerius | Bình Axit xóa giáp, nhưng khiên vẫn chặn được bình bay tới |

## 4. Thứ tự dựng
| Bước | Việc |
|---|---|
| 1 | **Sniper:** bám tường (dùng lại phần bám của Koda) + tia ngắm khóa hướng + đạn xuyên. Dấu cộng là 2 đoạn tường thêm vào hàm va tường của `sim.js`, mọi bóng đều nảy |
| 2 | **Aurum:** 2 ô nguyên chất + bảng 6 công thức. Các hiệu ứng (Cháy, Nặng Nề, Vết Nứt, vũng, nổ) đều đã có, chỉ cần ghép |
| 3 | C2 Vàng Ròng: cộng vàng luyện ở máy khách và nới trần vàng ở `server.py` |

Mỗi tướng xong: thêm vào `HEROES` ở `server.py`, vẽ mặt trong `art.js`, chạy `bal()`.
