# BG — PHÙ THỦY: MỖI PHÙ THỦY LÀ MỘT BÓNG MỚI

> Bản hướng dẫn thiết kế, không có code. Thay toàn bộ phần "Dạng Phù Thủy" cũ (`TUONG_DOT4.md` mục 8 và `TUONG_DOT6.md` mục 6).
> Thang số theo `js/heroes.js` của BG (máu 80–140, Dame gốc 1.6–3.4, sân 640, bán kính bóng chuẩn 54).
>
> - **Cách cũ** (đang chạy ở `heroes5.js`): phù thủy chỉ là thiếu nữ to ra và đổi màu, có thêm 1 nội tại và 1 sức mạnh, sống 8s rồi trở lại dạng người.
> - **Cách mới:** đầy Ô Uế thì thiếu nữ **biến hẳn thành một bóng khác**, có chỉ số, nội tại và **bảng A/B/C riêng**.
> - **Nguồn cảm hứng:** mỗi phù thủy lấy chủ đề và lối đánh từ phù thủy tương ứng trong *Madoka Magica*. Tên, hình vẽ, màu sắc đều tự đặt, **không vẽ lại phù thủy gốc**.

| Thiếu nữ | Phù thủy | Cảm hứng từ phim | Lối đánh của phù thủy |
|---|---|---|---|
| Mira | **Thiên Đường Đen** | Phù thủy cứu rỗi khổng lồ hút mọi sinh linh về "thiên đường" | 🌀 Hút cả sân, tay bóng đen trồi lên |
| Seren | **Đoàn Rước Đêm** | Phù thủy tự lừa dối: đoàn rước tang, búp bê tùy tùng, máy chém | 🐍 Đoàn búp bê nối đuôi, máy chém rơi |
| Rinne | **Nhà Hát Tiên Cá** | Kỵ sĩ tiên cá, nhà hát giao hưởng, bánh xe khổng lồ | 🎻 Bánh xe lăn, nhịp sóng âm của dàn nhạc |
| Aurelia | **Tiệc Trà Cô Đơn** | Phù thủy hiếu khách nhỏ bé, ruy băng, người hầu | 🎀 Bóng nhỏ, dây ruy băng xích địch, người hầu húc |
| Kurena | **Kỵ Sĩ Đèn Lồng** | Kỵ sĩ không đầu cưỡi ngựa, đầu là ngọn nến, giáo, lửa | 🐎 Phi ngựa đâm giáo, vệt lửa |
| Mochi | **Rắn Bánh Ngọt** | Búp bê bánh ngọt lột xác thành con rắn miệng khổng lồ, sợ phô mai | 🍬 Rắn dài, đầu cắn cực mạnh, lột xác |

---

## 1. Luật hóa phù thủy (mới)

### 1.1. Khi nào hóa
Giữ nguyên thanh **Ô Uế** 0–100 (`G.WITCH` trong `heroes5.js`): mất máu làm tăng, Hạt Thanh Tẩy làm giảm, chiêu hàng C cộng thêm. Đầy 100 thì hóa.

### 1.2. Biến hình
1. **0.8s biến hình:** ngọc vỡ, bóng đứng yên và miễn sát thương, sân tối lại.
2. **Đổi sang bóng phù thủy:** dùng chỉ số, nội tại và bảng A/B/C của phù thủy. Nội tại và tiến hóa của thiếu nữ **tắt hẳn**.
3. **Máu giữ theo phần trăm:** thiếu nữ còn 40% máu thì phù thủy cũng có 40% máu tối đa *của phù thủy*.
4. **Kết giới 6s:** vòng tường tròn bán kính 230 nhốt cả hai bóng, mỗi phù thủy một họa tiết. Hết 6s thì tan, phù thủy được đánh trên cả sân.

### 1.3. Không quay lại (như trong phim)
- Phù thủy ở nguyên dạng đó **tới hết vòng**, không trở lại làm thiếu nữ.
- **Tuyệt Vọng:** phù thủy **không hồi máu** bằng bất cứ cách nào (vật phẩm, hút máu, hồi theo giây). Chỉ những nhánh ghi rõ "phù thủy được hồi" mới hồi được.
- Hạt Thanh Tẩy vẫn mọc nhưng không còn tác dụng, trừ với Rắn Bánh Ngọt (xem phô mai ở mục 7).
- **Nếu thấy quá mạnh:** thêm `drain` 1% máu tối đa mỗi giây, hoặc cho phù thủy sống 15s rồi vỡ (về thiếu nữ với 10% máu). Hai số này để trong `G.WITCH` cho dễ chỉnh.

### 1.4. Phù thủy dùng tiến hóa thế nào
- Mỗi phù thủy có bảng 3×3 riêng, theo đúng luật hàng: **A = mỗi lần chạm, B = đếm số lần, C = theo thời gian.**
- **Phù thủy dùng cùng ô** người chơi đã chọn cho thiếu nữ. Chọn A2 cho Mira thì khi hóa, phù thủy dùng A2 của Thiên Đường Đen.
- **Màn chọn tiến hóa:** mỗi ô hiện **hai mặt** (trên là thiếu nữ, dưới là phù thủy, chữ tím). Người chơi phải tính trước cho cả hai dạng; đó là chiều sâu của nhóm này.
- Mỗi ô của phù thủy được thiết kế **cùng ý** với ô của thiếu nữ (ô bắn thì vẫn bắn, ô phòng thủ thì vẫn phòng thủ), để lựa chọn không bị "lừa".

### 1.5. Cần thêm vào code
- `G.WITCH` thêm `perm:true, barT:6, heal:false`.
- `heroes5.js`: mỗi phù thủy có một mục riêng giống một tướng (`hp, spd, size, P, passive, evo`), đánh dấu `witch:true` để **không xuất hiện trong gacha** và không có trong `HEROES` ở `server.py`.
- `sim5.js`: lúc hóa, đổi `b.h` sang id phù thủy (`miraW`…) và giữ `b.evo` (chỉ số ô A/B/C).
- `art5.js`: vẽ mặt riêng cho từng phù thủy thay cho hàm `witch()` đang chỉ phủ màu tối.
- Đổi tên trong bảng `U`: `miraW` → Thiên Đường Đen, `serenW` → Đoàn Rước Đêm, `rinneW` → Nhà Hát Tiên Cá, `aureliaW` → Tiệc Trà Cô Đơn. Thêm `kurenaW`, `mochiW`.

---

## 2. MIRA → THIÊN ĐƯỜNG ĐEN
> Cảm hứng: phù thủy cứu rỗi to như núi, kéo mọi linh hồn về thiên đường của mình. Hình tự vẽ: bóng đen khổng lồ có quầng sáng hồng vỡ trên đỉnh, rễ đen tỏa xuống sàn.

| hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|
| 150 | 0.55 | 0.6 | 2.0 | 1.8 | `#2a0f24` / `#ff7ac8` |

**Nội tại — Cứu Rỗi**
- **Hút cả sân:** mỗi giây kéo địch về phía phù thủy với lực 150. Lực tăng thêm 25 mỗi giây, tối đa 450. Càng để lâu càng khó thoát.
- **Nuốt đạn:** mọi đạn địch bay vào trong 200 quanh phù thủy bị hút vào rồi biến mất.
- **Tay Bóng Đen:** mỗi 2s một bàn tay trồi lên dưới chỗ địch (cảnh báo 0.5s), ×1 Dame, hất tung 0.3s.
- Chạm thân địch: ×0.6 Dame. Phù thủy không bắn tên nữa.
- **Kết giới:** bầu trời đỏ tím, sàn mọc cỏ đen.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Nuốt Trọn** — chạm địch: giữ dính 0.8s, ×0.4 Dame mỗi 0.2s | **Tay Dẫn Lối** — vòng cảnh báo của tay bám theo địch, chỉ khóa ở 0.25s cuối | **Hút Sinh Lực** — chạm địch: **phù thủy được hồi** 30% sát thương gây ra |
| **B** | **Vòng Tay** — cứ 3 lần bị chạm: 8 bàn tay trồi thành vòng quanh mình, đẩy văng 500 | **Thiên Đường Mở** — cứ 4 tay trúng: lực hút gấp đôi trong 3s | **Rễ Đen** — cứ 2 lần chạm tường: rễ đen nối tường đó với tường đối diện 3s, địch chạm rễ chậm 40% |
| **C** | **Ngày Tận Thế** — mỗi 12s: cột sáng đen bắn lên trời, cả sân hút mạnh 2s (lực 900); địch bị kéo tới sát thân thì ×4 Dame | **Thiên Sứ Sa Ngã** — sau 6s: to ×2.2, lực hút gốc gấp đôi | **Mười Ngày** — mỗi giây phù thủy còn sống: +4% sát thương, không giới hạn |

**P:** `hp:150, dmg:2.4, pull:150, pullUp:25, pullMax:450, eatR:200, handT:2, handWarn:.5, handX:1, handUp:.3, body:.6, holdT:.8, holdX:.4, holdTick:.2, trackLock:.25, leech:.3, ringN:3, ringK:8, ringKnock:500, openN:4, openT:3, rootN:2, rootT:3, rootSl:.4, endT:12, endDur:2, endPull:900, endX:4, fallT:6, fallSize:2.2, dayX:.04`

---

## 3. SEREN → ĐOÀN RƯỚC ĐÊM
> Cảm hứng: phù thủy tự lừa dối mình, đi giữa đoàn rước tang có búp bê tùy tùng vừa đi vừa cười, có máy chém. Hình tự vẽ: ngai đen trôi, trên ngai là ngọn đuốc tím thay cho đầu; búp bê là những bóng nhỏ đội nón chóp.

| hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|
| 115 | 0.85 | 1 | 1.2 | 1.4 | `#1b1836` / `#b48cff` |

**Nội tại — Đoàn Rước**
- **6 búp bê tùy tùng** nối đuôi, đi **đúng đường phù thủy vừa đi**, mỗi con trễ 0.25s, như một con rắn.
  - Mỗi búp bê có 6 máu, chết thì không hồi lại.
  - Địch chạm búp bê: ×0.6 Dame, choáng 0.2s.
- **Thế Thân:** mỗi khi phù thủy bị chạm, búp bê cuối hàng chịu thay 50% sát thương.
- **Máy Chém:** mỗi 3s, một lưỡi máy chém rơi theo đường thẳng ngang hoặc dọc qua chỗ địch (cảnh báo 0.6s), ×1.5 Dame.
- **Kết giới:** con đường đá có hai hàng nến, cả đoàn đi vòng.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Búp Bê Nổ** — chạm địch: búp bê cuối hàng lao vào địch, nổ ×1.2 Dame (mất búp bê đó) | **Ba Lưỡi** — máy chém rơi 3 lưỡi song song cách nhau 90 | **Lời Dối** — chạm địch: đổi chỗ với búp bê xa nhất |
| **B** | **Tua Đoàn Rước** — cứ 3 lần bị chạm: tua phù thủy và cả đoàn về vị trí 2s trước | **Thêm Tùy Tùng** — cứ 2 lần chạm tường: +1 búp bê (tối đa 10) | **Đuốc Tím** — cứ 2 máy chém trúng: đuốc bắn cầu lửa ×1, gây Cháy 3s |
| **C** | **Đêm Diễu Hành** — mỗi 14s: cả đoàn tách ra chạy vòng quanh địch, khép vòng rồi siết dần trong 2s, ×0.4 Dame mỗi 0.25s | **Ngai Trống** — lần đầu vỡ: linh hồn nhập vào búp bê đầu hàng, sống tiếp với 15% máu (búp bê thành phù thủy) | **Ngưng Đoàn** — mỗi 10s: Ngưng Thời 1s, chỉ phù thủy và đoàn búp bê được di chuyển |

**P:** `hp:115, dmg:2.2, dollN:6, dollLag:.25, dollHp:6, dollX:.6, dollStun:.2, shield:.5, bladeT:3, bladeWarn:.6, bladeX:1.5, popX:1.2, bladeK:3, bladeGap:90, rewN:3, rewT:2, addN:2, dollMax:10, torchN:2, torchX:1, burnT:3, paradeT:14, paradeDur:2, paradeX:.4, paradeTick:.25, throneHp:.15, stopT:10, stopDur:1`

---

## 4. RINNE → NHÀ HÁT TIÊN CÁ
> Cảm hứng: kỵ sĩ tiên cá trong nhà hát giao hưởng, dàn nhạc chơi không ngừng, ném bánh xe khổng lồ. Hình tự vẽ: bóng giáp xanh thép có đuôi cá vây xanh, cầm đại kiếm; nhạc công là những hình nhân mảnh cầm vĩ cầm.

| hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|
| 140 | 0.9 | 1 | 1.5 | 1.6 | `#10305e` / `#7ad0ff` |

**Nội tại — Dàn Nhạc & Bánh Xe**
- **Dàn Nhạc:** 4 nhạc công đứng ở 4 góc sân (vật thể cắm, mỗi người 10 máu). Mỗi 1.5s cả dàn đánh một **nhịp**: sóng âm hình vòng lan ra 200 từ mỗi nhạc công, ×0.4 Dame và đẩy 250.
- **Bánh Xe:** mỗi lần chạm tường ném 1 bánh xe khổng lồ (bán kính 40) lăn về phía địch, nảy tường tối đa 2 lần, ×1.5 Dame, đẩy văng 400.
- Chạm thân địch (đại kiếm): ×1.2 Dame.
- **Kết giới:** sân khấu có màn nhung đỏ, khán đài trống.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Hai Bánh Xe** — chạm tường ném 2 bánh xe xòe hai bên | **Bánh Xe Sắc** — bánh xe trúng gắn **Vết Nứt** 3s | **Đuôi Cá Quật** — chạm địch: quật đuôi **Đánh Văng** (hồi 5s) |
| **B** | **Cao Trào** — cứ 3 nhịp trúng địch: nhịp kế ×3 Dame và choáng 0.5s | **Màn Nhung** — cứ 3 lần bị chạm: màn nhung kéo ngang qua sân (tường thật) 2s, chia sân làm đôi, địch kẹt phía có nhiều nhạc công | **Khán Giả** — cứ 4 lần chạm tường: thêm 1 nhạc công ở chỗ chạm (tối đa 6) |
| **C** | **Bản Giao Hưởng Cuối** — mỗi 12s: 6 bánh xe từ 6 mép sân cùng lăn vào chỗ địch (cảnh báo 0.8s), mỗi bánh ×1.5 | **Nhạc Trưởng** — sau 6s: dàn nhạc đánh nhịp mỗi 0.8s | **Kiếm Tình Yêu** — mỗi 8s: phóng đại kiếm thẳng xuyên sân về phía địch (cảnh báo 0.5s), ×4 Dame |

**P:** `hp:140, dmg:2.4, playerN:4, playerHp:10, beatT:1.5, beatR:200, beatX:.4, beatPush:250, wheelR:40, wheelBounce:2, wheelX:1.5, wheelKnock:400, body:1.2, twinWheel:2, crackT:3, tailCd:5, climaxN:3, climaxX:3, climaxStun:.5, curtainN:3, curtainT:2, crowdN:4, playerMax:6, finaleT:12, finaleK:6, finaleWarn:.8, finaleX:1.5, maestroT:6, beatT2:.8, loveT:8, loveWarn:.5, loveX:4`

---

## 5. AURELIA → TIỆC TRÀ CÔ ĐƠN
> Cảm hứng: phù thủy hiếu khách bé xíu, sợ bị bỏ lại một mình, giữ khách bằng ruy băng. Hình tự vẽ: búp bê tròn nhỏ đội mũ trà, tua ruy băng vàng; người hầu là những chiếc tách trà có chân.
>
> **Đảo ngược:** Aurelia hóa thành bóng **nhỏ và nhanh**. Đây là phù thủy duy nhất nhỏ hơn thiếu nữ.

| hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|
| 105 | 1.35 | 1.1 | 0.7 | 0.6 | `#ffd76a` / `#6a3a08` |

**Nội tại — Khách Không Được Về**
- **Dây ruy băng** nối phù thủy với địch, dài 260. Địch đi xa hơn thì dây căng kéo lại (lực 500). Địch không bao giờ thả diều được.
- **3 người hầu** (bóng nhỏ, 8 máu, chết thì hồi sau 6s) quay vòng **quanh địch** (không quanh phù thủy), bán kính 110, chạm địch ×0.5 Dame.
- **Bàn tiệc:** giữa sân hiện một bàn tròn (vật cản thật, bán kính 70) tới hết vòng.
- Phù thủy chạm địch: ×0.8 Dame, trói 0.4s (mỗi 3s một lần).
- **Kết giới:** phòng tiệc giấy dán tường hoa, đèn chùm.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Dây Ngắn** — mỗi lần chạm địch, dây ruy băng rút còn 160 trong 3s | **Rót Trà** — chạm địch: để lại vũng trà nóng bán kính 70 trong 2s, gây Cháy | **Thắt Nơ** — chạm địch: gắn nơ, 2s sau nơ siết ×1.5 Dame |
| **B** | **Mời Ngồi** — cứ 3 lần bị chạm: dây giật địch đập vào bàn tiệc (tính Đập Tường) | **Thêm Người Hầu** — cứ 3 lần chạm tường: +1 người hầu (tối đa 6) | **Bánh Ngọt** — cứ 4 lần người hầu trúng: phù thủy có giáp 10 trong 3s |
| **C** | **Tiệc Không Hồi Kết** — mỗi 14s: ruy băng quấn địch thành kén 1.2s, mọi người hầu cùng lao vào, mỗi người ×1 Dame | **Đừng Bỏ Tôi** — sau 6s: dây kéo mạnh gấp 3, và địch ở xa hơn 200 bị chậm 30% | **Hộp Nhạc** — mỗi 10s: dây xoay một vòng, phù thủy và địch đổi chỗ cho nhau |

**P:** `hp:105, dmg:2.1, tether:260, tetherPull:500, maidN:3, maidHp:8, maidBack:6, maidR:110, maidX:.5, tableR:70, body:.8, bind:.4, bindCd:3, short:160, shortT:3, teaR:70, teaT:2, bowT:2, bowX:1.5, seatN:3, addN:3, maidMax:6, cakeN:4, cakeSh:10, cakeT:3, partyT:14, partyBind:1.2, partyX:1, aloneT:6, alonePull:3, aloneD:200, aloneSl:.3, swapT:10`

---

## 6. KURENA → KỴ SĨ ĐÈN LỒNG
> Cảm hứng: kỵ sĩ không đầu cưỡi ngựa, đầu là một ngọn nến cháy, tay cầm giáo, phi qua những ngọn lửa. Hình tự vẽ: bóng giáp đỏ sẫm cưỡi trên lưng một con ngựa xương, ngọn nến xanh lửa trên cổ.

| hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|
| 135 | 1.4 | 1 | 1.6 | 1.5 | `#4a0f0c` / `#ff8a3a` |

**Nội tại — Phi Ngựa**
- **Hướng mặt** theo hướng phi. Không bị lực hút về địch; đi thẳng như ngựa phi.
- **Xung Phong:** mỗi lần chạm tường, quay đầu thẳng về phía địch, tốc ×2 trong 1s. **Giáo phía trước** (dài 90) đâm ×1.8 Dame; cú đâm đang xung phong thì đẩy văng 500.
- **Vệt Lửa:** đường phi để lại vệt lửa 2s; địch chạm vệt bị **Cháy**.
- Chạm thân địch (từ bên hông hoặc phía sau): ×0.6 Dame.
- **Kết giới:** nhà thờ đổ nát, hàng ghế cháy.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Giáo Dài** — giáo dài 150 | **Thòng Lọng Xích** — chạm địch: quăng xích kéo địch chạy theo ngựa 1s rồi thả | **Giẫm Đạp** — chạm địch: vó ngựa giẫm, choáng 0.6s (mỗi 4s một lần) |
| **B** | **Vòng Lửa** — cứ 3 lần bị chạm: dựng vòng lửa bán kính 130 quanh mình 2s, đẩy địch ra | **Kỵ Binh Ma** — cứ 3 lần chạm tường: một kỵ sĩ ma phi ngang sân theo đường thẳng qua chỗ địch (cảnh báo 0.6s), ×1.2 Dame | **Nến Bùng** — cứ 4 lần chạm tường: ngọn nến bùng lửa, +30% sát thương 3s |
| **C** | **Hỏa Ngục Thương** — mỗi 14s: cảnh báo 0.8s vùng bán kính 140 dưới địch, ngọn giáo lửa khổng lồ trồi lên ×5 Dame, hất tung 1s | **Phi Mãi Không Dừng** — sau 6s: va chạm không làm ngựa giảm tốc; mỗi cú va +5% tốc (tối đa +50%) | **Thiêu Thân** — mỗi 10s: tự bốc cháy, nổ vòng 160 ×3 Dame, phù thủy mất 5% máu tối đa |

**P:** `hp:135, dmg:2.5, charge:2, chargeT:1, lanceLen:90, lanceX:1.8, lanceKnock:500, trailT:2, burnT:2, body:.6, lanceLen2:150, lassoT:1, stompT:.6, stompCd:4, fireN:3, fireR:130, fireT:2, ghostN:3, ghostWarn:.6, ghostX:1.2, candleN:4, candleX:.3, candleT:3, hellT:14, hellWarn:.8, hellR:140, hellX:5, hellUp:1, endlessT:6, spdUp:.05, spdMax:.5, selfT:10, selfR:160, selfX:3, selfCost:.05`

---

## 7. MOCHI → RẮN BÁNH NGỌT
> Cảm hứng: búp bê bánh ngọt nhỏ ngồi ghế cao, rồi há miệng lột ra một con rắn dài sặc sỡ có cái miệng khổng lồ; rất thèm phô mai. Hình tự vẽ: đầu tròn hồng với hàm răng kẹo trắng, thân là chuỗi viên kẹo nhiều màu.

| hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|
| 120 | 1.1 | 1 | 1.2 | 1.1 (đầu) | `#ff9ec8` / `#5a1e3e` |

**Nội tại — Lột Xác & Cắn**
- **Thân rắn:** đầu và 8 **đốt kẹo** nối đuôi (cùng hệ nối đuôi với Đoàn Rước Đêm).
  - Địch chạm đốt: ×0.3 Dame và nảy ra.
  - Sát thương đánh vào đốt chỉ tính 30% lên phù thủy. **Phải đánh vào đầu.**
- **Cắn:** đầu chạm địch là cắn, ×3 Dame (hồi 1.2s; trong lúc hồi, chạm chỉ ×0.6).
- **Lột Xác:** mỗi khi mất thêm 25% máu tối đa, lột xác: bỏ lại xác cũ làm vật cản 2s, miễn sát thương 0.5s, thân mới dài thêm 2 đốt.
- **Phô Mai (điểm yếu):** Hạt Thanh Tẩy biến thành miếng phô mai. Phù thủy bị kéo về phía phô mai (lực 200); ăn được thì đứng yên 1s. Phô mai mọc **gần đối thủ**, nên đối thủ dùng nó làm mồi.
- **Kết giới:** bàn tiệc bánh khổng lồ, nến sinh nhật cắm quanh tường.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Răng Kẹo Nổ** — cắn trúng: mỗi đốt thân bắn 1 viên kẹo về phía địch, mỗi viên ×0.3 | **Miệng Bong Bóng** — cắn trúng: bọc địch trong bong bóng 0.6s | **Hàm To** — cắn ×4 Dame, nhưng hồi 2s |
| **B** | **Cuộn Thân** — cứ 3 lần bị chạm: thân cuộn thành vòng tròn nhốt địch 1.5s | **Thân Dẻo** — cứ 2 lần cắn trúng: +2 đốt (tối đa 16) | **Hết Thèm** — cứ 3 lần chạm tường: miếng phô mai kế tiếp bị bỏ qua (không bị kéo, không đứng yên) |
| **C** | **Nuốt Chửng** — mỗi 15s: há miệng (cảnh báo hình nón 0.8s), hút địch trong nón vào miệng 1s, ×6 Dame | **Lột Xác Liên Tục** — sau 6s: lột xác mỗi khi mất 15% máu thay vì 25% | **Ghế Cao** — mỗi 8s: thu về thành búp bê nhỏ 1s (miễn sát thương), rồi bung thân rắn lao thẳng về phía địch |

**P:** `hp:120, dmg:2.3, segN:8, segX:.3, segTake:.3, biteX:3, biteCd:1.2, body:.6, moltAt:.25, moltWall:2, moltSafe:.5, moltSeg:2, cheesePull:200, cheeseStop:1, candyX:.3, bubbleT:.6, jawX:4, jawCd:2, coilN:3, coilT:1.5, growN:2, segMax:16, fullN:3, gulpT:15, gulpWarn:.8, gulpHold:1, gulpX:6, moltT:6, moltAt2:.15, chairT:8, chairSafe:1`

---

## 8. Làm lại ABC
### 8.1. Thiếu nữ (vì phù thủy giờ là bóng riêng)
Các ô cũ "chỉnh dạng phù thủy" không còn hợp. Mỗi thiếu nữ nên có **một ô đẩy nhanh** và **một ô làm chậm** việc hóa phù thủy.

| Tướng | Ô | Cũ | Mới |
|---|---|---|---|
| Mira | C3 | Hy Vọng Tuyệt Vọng (dạng phù thủy không mất máu, ngắn hơn) | **Lời Nguyện Đổi Lấy** — Ô Uế tăng nhanh gấp đôi; cứ mỗi 10 Ô Uế đang có thì +4% sát thương *(đẩy nhanh)* |
| Rinne | C2 | Chấp Nhận Bóng Tối (phù thủy lâu hơn) | **Bản Tình Ca Tuyệt Vọng** — mỗi lượt chém trúng +4 Ô Uế và ×1.2 Dame *(đẩy nhanh)* |
| Rinne | C3 | Không Hối Tiếc (không bao giờ hóa) | **Hiệp Sĩ Công Lý** — Ô Uế dừng ở 99 cho tới khi máu dưới 30%; trước đó tường kiếm hồi 2.5s và lượt chém ×1.3 *(làm chậm; không khóa hẳn, để ô C3 của phù thủy vẫn có ý nghĩa)* |
| Kurena | C3 | Hy Sinh Cuối Cùng (hóa ngay, phù thủy 10s) | **Hy Sinh Cuối Cùng** — lần đầu dưới 15% máu: hóa phù thủy ngay và phù thủy có máu như lúc đầy Ô Uế bình thường (40%) |
| Seren | — | giữ nguyên | B3 Đồng Hồ Vỡ (làm chậm), C1 Mưa Đạn (+Ô Uế) đã đủ |
| Aurelia | — | giữ nguyên | B3 Trà Chiều (làm chậm), C1 Đại Pháo (+Ô Uế) đã đủ |
| Mochi | B3 | Ăn Kẹo (hồi 6 thay 3) | **Ăn Kẹo** — giữ, thêm: mỗi viên kẹo nhặt −15 Ô Uế thay vì −10 *(làm chậm)* |

### 8.2. Tướng khác (trùng ý nhau)
| Tướng | Ô | Vấn đề | Mới |
|---|---|---|---|
| Gideon | C1 Khai Thiên Lập Địa | Trùng kiểu với Lôi Minh C1 (biến mất → vòng cảnh báo → đáp xuống) | **Nhất Kiếm Đoạn Sân** — mỗi 14s: kiếm ngừng quay, dựng thẳng 0.8s (cảnh báo nửa vòng tròn bán kính 230 phía trước), rồi chém một vòng 180°: trúng bằng mũi kiếm ×5 + Đánh Văng, trúng bằng cán ×2 |
| Raven | C3 Thợ Săn Kiên Nhẫn | Trùng tên với Percy C2 | **Lông Quạ** — mỗi phát tỉa trúng, Oca thả 1 lông vũ tại chỗ; Raven chạm lông hồi 3 máu và +20% tốc 1s |
| Percy | B1 Móc & Đạp | Đã có 2 tướng dùng móc kéo (Death, Kurena) | **Lưới Bẫy** — cứ 3 lần bị chạm: bắn lưới chụp kẻ vừa chạm, trói 0.8s, rồi đạp văng 500 (tính Đập Tường) |

---

## 9. Thứ tự dựng
| Bước | Việc |
|---|---|
| 1 | Luật mới (mục 1): đổi `b.h` sang phù thủy, giữ % máu, giữ ô tiến hóa, kết giới 6s, chặn hồi máu. Màn chọn tiến hóa hiện hai mặt |
| 2 | **Tiệc Trà Cô Đơn** và **Kỵ Sĩ Đèn Lồng** (dây nối, vệt lửa: dùng lại hệ có sẵn) |
| 3 | **Nhà Hát Tiên Cá** (vật thể cắm + bánh xe nảy tường) |
| 4 | **Thiên Đường Đen** (lực hút cả sân, nuốt đạn) |
| 5 | Hệ **nối đuôi** (đi theo đường đã đi, trễ dần) → **Đoàn Rước Đêm**, rồi **Rắn Bánh Ngọt** |
| 6 | Làm lại ABC ở mục 8; chạy `bal()` cho từng cặp thiếu nữ – phù thủy |

**Kiểm tra cân bằng:** cho mỗi thiếu nữ đấu với 25 tướng, ghi lại tỉ lệ thắng **trong các trận có hóa phù thủy** và **các trận không hóa**. Nếu trận có hóa thắng trên 65%, bật `drain` (mục 1.3) trước khi giảm chỉ số phù thủy.
