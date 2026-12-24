# BG — TƯỚNG ĐỢT 6: THIẾT LẬP · GỌI · 2 THIẾU NỮ PHÉP THUẬT

> Bản hướng dẫn thiết kế, không có code. Thang số theo `js/heroes.js` của BG (máu 80–140, Dame gốc 1.6–3.4, sân 640, bán kính bóng chuẩn 54).
> 4 tướng, 2 lối đánh mới:

| Tướng | Lối đánh | Bản sắc | Ghi chú |
|---|---|---|---|
| **Rannata** | 🛤 **Thiết Lập** *(mới)* | Chạm tường chốt đường ray; đủ 3 ray thì có tàu chạy | Nội tại theo ý tưởng của bạn |
| **July** | 📯 **Gọi** *(mới)* | Mỗi 9s gọi 12 đường cảnh báo, 1s sau đàn sơn dương lần lượt lao qua | Nội tại theo ý tưởng của bạn |
| **Kurena** | 🔴 Húc / móc xích | Giáo đốt quay quanh, ném móc kéo mình hoặc kéo địch | Cảm hứng *Kyoko Sakura* (Madoka Magica) |
| **Mochi** | 📯 **Gọi** | Thổi kèn gọi đàn kẹo chạy qua sân, kẹo nằm lại để nhặt | Cảm hứng *Nagisa Momoe* (Madoka Magica) |

- **Kurena** và **Mochi** dùng hệ **Ngọc Linh Hồn & Dạng Phù Thủy** của đợt 4 (`TUONG_DOT4.md` mục 1.4). Tên, ngoại hình, màu sắc tự đặt, **không dùng tên hay hình nhân vật gốc**.
- Không mở được video tham khảo từ phiên này (mạng chặn YouTube). "Đường ray" và "tù và gọi đàn" thiết kế theo kiểu quen thuộc của thể loại đấu bóng, đổi cho hợp tướng BG.

---

## 1. Hai lối đánh mới

### 1.1. 🛤 Thiết Lập — Đường ray
**Ý tưởng:** bóng không đánh trực tiếp. Bóng **bày công trình bằng chính đường bay của mình**, rồi công trình đánh thay.

- **Ray** = đoạn thẳng giữa **hai lần chạm tường liên tiếp** của bóng (đúng quãng bóng vừa bay).
  - Nếu giữa quãng đó bóng va địch hoặc bị đẩy lệch, quãng đó **không chốt** thành ray.
- Ray chốt liên tiếp thì **nối đầu – cuối** với nhau (điểm chạm tường cuối của ray trước là điểm đầu của ray sau), tạo thành **một tuyến gấp khúc**.
- Đủ số ray thì **tàu** xuất hiện ở đầu tuyến, chạy dọc tuyến.
- **Tàu** là vật thể: đi xuyên bóng của mình, va bóng địch thì gây sát thương và đẩy văng **vuông góc với ray** (tính là "đẩy" cho Đập Tường).
- Vẽ: ray là hai vạch song song có tà vẹt; ray mới chốt chớp sáng; tàu có đèn pha chiếu trước 0.3s để báo hướng chạy.
- Dùng lại hệ đã có: **vật thể cắm** (đợt 4, mục 1.1) và **tia nối** (đoạn thẳng có `segD`).

### 1.2. 📯 Gọi — Đường cảnh báo + đàn được gọi
**Ý tưởng:** bóng thổi kèn, tù và; thứ được gọi **chạy từ mép sân sang mép bên kia** theo các đường đã báo trước. Nó không bay ra từ bóng như đạn, nên đòn đến từ khắp nơi trên sân.

- **Đường gọi:** một đường thẳng xuyên sân từ mép này sang mép kia, vẽ cảnh báo trước (vạch đỏ mờ đậm dần).
- Hết thời gian cảnh báo, thứ được gọi lao dọc đường với tốc cao, trúng bóng địch thì gây sát thương rồi **chạy tiếp** (xuyên).
- **Cách đặt đường:** một phần đường đi qua **vị trí địch lúc gọi** (ở các góc khác nhau), phần còn lại ngẫu nhiên (dùng `sim.rnd()` để hai máy online ra cùng kết quả).
- **Tương tác:**
  - Khiên Valerius và quạt Thuận của Phong **chặn được** (là vật cản).
  - Gương Mirage **không phản được** (không phải đạn).
  - Vòm Xoáy của Kip **không nuốt được**.
- Đối thủ né bằng cách **đọc đường cảnh báo** và đi vào khoảng trống giữa các đường.

---

## 2. RANNATA — Thợ đặt ray *(🛤 Thiết Lập)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thợ đặt ray | Chốt đường bay thành ray, tàu chạy đánh thay | 3 | 100 | 1.05 | 1 | 1 | 0.95 | `#c8a060` / `#3a2a14` |

**Nội tại — Đường Ray**
- Mỗi lần chạm tường, quãng bay vừa rồi được **chốt thành 1 ray** (mục 1.1). Ray tồn tại 8s.
- **Đủ 3 ray liền nhau = 1 tuyến:** tàu xuất hiện ở đầu tuyến, chạy dọc tuyến (tốc 750), tới cuối thì quay đầu. Chạy **3 lượt** rồi cả tuyến biến mất; Rannata bắt đầu đặt tuyến mới.
- **Tàu va địch:** ×2.5 Dame, đẩy văng 500 vuông góc với ray.
- Ray cũ hết hạn trước khi đủ 3 thì mất. Ray kế tiếp bắt đầu tuyến mới.
- Rannata chạm thân địch: ×0.6 Dame. Rannata bay **dọc theo ray của mình**: +20% tốc.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Ray Điện** — bóng địch chạm vào ray nhận ×0.2 Dame mỗi 0.25s | **Tàu Tốc Hành** — tàu nhanh gấp rưỡi và gây ×3 Dame | **Ga Tàu** — chạm địch khi nó đang đứng trên ray: trói nó vào ray 0.6s, chờ tàu tới |
| **B** | **Ghi Chuyển Hướng** — cứ 3 lần bị chạm: tàu đang chạy rời ray, lao thẳng vào địch ×2 Dame, rồi về lại ray | **Tuyến Ngắn** — đủ 2 ray là có tàu | **Hai Đoàn Tàu** — cứ 2 tuyến hoàn thành: tuyến kế có 2 tàu chạy ngược chiều nhau từ hai đầu |
| **C** | **Tàu Siêu Tốc** — mỗi 12s: một đoàn tàu khổng lồ chạy thẳng xuyên sân theo hướng bay hiện tại (cảnh báo 0.8s), ×5 Dame + **Đánh Văng** | **Mạng Lưới Đường Sắt** — sau 6s: ray tồn tại 14s, giữ tối đa 6 ray (2 tuyến cùng lúc) | **Lái Tàu** — khi có tàu, Rannata nhảy lên lái: miễn khống chế, đi theo tàu, cú va của tàu tính cả Dame cộng thêm của Rannata |

**P:** `dmg:2.0, railLife:8, railNeed:3, trainSpd:750, trainLaps:3, trainX:2.5, trainKnock:500, body:.6, railSpd:.2, zapX:.2, zapTick:.25, expSpd:1.5, expX:3, stationRoot:.6, switchN:3, switchX:2, railNeed2:2, twinN:2, bulletT:12, bulletWarn:.8, bulletX:5, netT:6, railLife2:14, railMax2:6`

- **Nguồn:** hoàn toàn mới, theo ý tưởng của bạn.
- **Ghi chú:**
  - Rannata **càng nảy thẳng, ít va chạm càng mạnh**: vì vậy bị bóng húc dí sát (quãng bay bị cắt, không chốt được ray) là điểm yếu.
  - Tuyến gấp khúc 3 đoạn vẽ ra hình chữ Z hoặc tam giác trên sân, người xem nhìn là hiểu "sắp có tàu".
  - Khắc chế: Koda, Rinne, Borg (dí sát), Kính Thật (đánh vật thể ×2, phá tàu).

---

## 3. JULY — Người gọi đàn *(📯 Gọi)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Người gọi đàn | Thổi tù và, đàn sơn dương lao qua sân | 3 | 95 | 1.0 | 1 | 0.9 | 0.9 | `#e0c27a` / `#4a3216` |

**Nội tại — Tù Và Gọi Đàn**
- Cứ **9s** thổi tù và:
  1. Hiện **12 đường cảnh báo** xuyên sân (mục 1.2): 4 đường đi qua vị trí địch lúc gọi (ở 4 góc khác nhau), 8 đường ngẫu nhiên.
  2. **Sau 1s**, lần lượt mỗi 0.15s một con **sơn dương đá** lao dọc một đường (tốc 1200). Cả đàn chạy hết trong khoảng 1.8s.
  3. Mỗi con trúng bóng địch: ×1.2 Dame, đẩy văng theo hướng chạy (tính "đẩy" cho Đập Tường). Mỗi con trúng mỗi bóng tối đa 1 lần.
- Giữa hai lần gọi, July yếu: chạm thân ×0.6 Dame.
- Vẽ: tiếng tù và vang khi gọi; 12 đường hiện như các vết móng đỏ trên sân; sơn dương chạy kéo bụi.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Đầu Đàn** — con đầu tiên to gấp đôi, ×3 Dame và choáng 0.5s | **Đường Hội Tụ** — cả 12 đường đều đi qua vị trí địch lúc gọi (khó né hơn), nhưng mỗi con ×0.8 Dame | **Tiếng Vọng** — mỗi lần chạm tường, 1 con sơn dương lẻ lao từ chỗ chạm thẳng về phía địch, ×0.8 Dame |
| **B** | **Gọi Sớm** — cứ 4 lần chạm tường: lần gọi kế đến sớm hơn 3s | **Đàn Hộ Vệ** — cứ 3 lần bị chạm: 4 con lao qua chỗ July từ trong ra ngoài, đẩy kẻ áp sát văng đi | **Lối Mòn** — đường đàn vừa chạy để lại vệt bụi 2s, làm chậm 25% |
| **C** | **Đại Di Cư** — mỗi 18s: 24 đường, chạy 2 lượt | **Nhịp Chạy** — sau 6s: cảnh báo chỉ 0.6s thay vì 1s | **Cưỡi Đầu Đàn** — July nhảy lên con cuối cùng, chạy theo đường đó (miễn sát thương lúc chạy), xuống ở mép sân bên kia |

**P:** `dmg:1.9, callT:9, lines:12, onFoe:4, warn:1, gap:.15, runSpd:1200, runX:1.2, runKnock:400, body:.6, leadX:3, leadSize:2, leadStun:.5, focusX:.8, echoX:.8, earlyN:4, early:3, guardN:3, guardK:4, dustT:2, dustSl:.25, migT:18, migLines:24, migLaps:2, fastT:6, warn2:.6`

- **Nguồn:** hoàn toàn mới, theo ý tưởng của bạn (12 đường cảnh báo, 1s sau lần lượt bắn).
- **Ghi chú cân bằng:** nếu đủ 12 con đều trúng thì ≈ 14 Dame, quá mạnh. Nhưng chỉ 4 đường đi qua vị trí địch, và địch có 1s để né, nên thực tế trúng khoảng 2–4 con. Nếu mô phỏng thấy quá mạnh thì giảm số đường qua địch (`onFoe`) trước khi giảm sát thương.
- **Khắc chế:** bóng nhanh đọc đường giỏi (Kip, Rinne); Neo Sắt giảm bị đẩy văng; bóng dí July trong 9s chờ.

---

## 4. KURENA — Thương xích đỏ *(🔴 Húc / móc xích · Ngọc Linh Hồn)*
> Cảm hứng: thiếu nữ dùng giáo đốt biến thành xích, ném móc, dựng rào xích; tính tự do, luôn ăn vặt.

| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thiếu nữ thương xích | Ném móc kéo mình lao vào, giáo đốt quay quanh | 3 | 105 | 1.1 | 1 | 1.1 | 1.0 | `#e8443a` / `#4a0f0c` |

**Vũ khí quay quanh:** **giáo đốt**, `len` 90, `turn` 1.6s, `hit` 0.7.

**Nội tại — Móc Xích**
- Mỗi lần chạm tường, ném móc (hồi 3s):
  - **Có địch trong 380:** móc vào địch, **kéo Kurena lao tới** (tốc ×2.5). Cú chạm khi tới nơi ×1.5 Dame.
  - **Không có địch:** móc vào tường đối diện, kéo Kurena bay qua sân (chủ động đổi vị trí).
- **Ăn Vặt:** mỗi 6s hồi 2 máu.
- **Ngọc Linh Hồn & Dạng Phù Thủy** (đợt 4, mục 1.4); dạng phù thủy ở mục 6.1.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Roi Xích** — giáo tách đốt thành roi xích: dài ×1.6 (`len` 145) nhưng `hit` 0.5 | **Móc Giật** — móc trúng địch thì **kéo địch về** phía Kurena thay vì Kurena lao tới | **Thương Xuyên** — cú lao bằng móc đi xuyên qua địch rồi bay tiếp (không bật lại) |
| **B** | **Rào Xích** — cứ 3 lần bị chạm: dựng rào xích (tường thật dạng lưới) quanh Kurena, bán kính 120, trong 2s; địch chạm rào bị đẩy ra và nhận ×0.8 Dame | **Thương Trận** — cứ 3 lần chạm tường: 6 ngọn giáo trồi từ sàn quanh địch (cảnh báo 0.5s), mỗi ngọn ×0.8 | **Ăn No** — cứ 2 lần móc trúng: hồi 4 máu |
| **C** | **Đại Thương Hồng Liên** *(+30 Ô Uế)* — mỗi 14s: cảnh báo 0.8s vùng bán kính 120 dưới địch, một ngọn giáo khổng lồ trồi lên ×6 Dame, hất tung 1s | **Một Mình Chiến Đấu** — không nhặt được Hạt Thanh Tẩy, nhưng Ô Uế tăng chậm hơn 40% | **Hy Sinh Cuối Cùng** — lần đầu dưới 15% máu: hóa phù thủy ngay (bất kể Ô Uế), dạng phù thủy kéo dài 10s |

**P:** `dmg:2.4, spLen:90, spTurn:1.6, spHit:.7, hookR:380, hookCd:3, zip:2.5, zipX:1.5, snackT:6, snack:2, whipLen:145, whipHit:.5, pullIn:1, pierce:1, fenceN:3, fenceR:120, fenceT:2, fenceX:.8, fieldN:3, fieldWarn:.5, fieldK:6, fieldX:.8, feastN:2, feast:4, lotusT:14, lotusTaint:30, lotusWarn:.8, lotusR:120, lotusX:6, lotusUp:1, aloneTaint:.6, lastAt:.15, lastWitchT:10`

---

## 5. MOCHI — Kèn kẹo ngọt *(📯 Gọi · Ngọc Linh Hồn)*
> Cảm hứng: thiếu nữ nhỏ tuổi thổi kèn và bong bóng, gọi ra bánh kẹo; ngây thơ nhưng đáng sợ.

| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thiếu nữ kèn kẹo | Gọi đàn kẹo chạy qua sân, nhặt kẹo hồi máu | 3 | 90 | 1.05 | 1 | 0.8 | 0.85 | `#ff9ec8` / `#5a1e3e` |

**Nội tại — Kèn Kẹo** *(Gọi, mục 1.2)*
- Cứ **6s** thổi kèn: hiện **3 đường cảnh báo** từ mép sân đi qua vị trí địch (3 góc khác nhau). **0.8s** sau, 3 **con kẹo** (bóng nhỏ) chạy dọc 3 đường (tốc 900).
- Mỗi con kẹo trúng: ×1 Dame và gắn **Nặng Nề** 2s (dính đường).
- Tới cuối đường, kẹo **nằm lại** trên sân 4s. Mochi chạm vào kẹo nằm: hồi 3 máu và **−10 Ô Uế**.
- Khác July: July gọi **nhiều**, **xa**, khó né mà ít khi trúng; Mochi gọi **ít**, **luôn nhắm vào địch**, và kẹo còn **nằm lại** để hồi phục.
- **Ngọc Linh Hồn & Dạng Phù Thủy** (đợt 4, mục 1.4); dạng phù thủy ở mục 6.2.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Kẹo Nổ** — tới cuối đường, kẹo nổ bán kính 100 ×1 Dame thay vì nằm lại | **Kẹo Bong Bóng** — kẹo trúng địch bọc nó trong bong bóng 0.6s (trôi thẳng, không đổi hướng, không kích hoạt gì) | **Kèn To** — mỗi lần thổi gọi 5 đường thay vì 3 |
| **B** | **Tiệc Ngọt** — cứ 3 lần bị chạm: gọi ngay 3 con kẹo từ ngoài lao vào qua chỗ Mochi, đẩy kẻ áp sát văng đi | **Kẹo Dẻo** — cứ 2 con kẹo trúng: con kế tiếp trói 0.8s | **Ăn Kẹo** — nhặt kẹo nằm hồi 6 máu thay vì 3 |
| **C** | **Đại Tiệc Bánh Ngọt** *(+30 Ô Uế)* — mỗi 15s: gọi một chiếc bánh kem khổng lồ lăn chậm xuyên sân theo đường qua địch (cảnh báo 1s), ×5 Dame và đẩy địch theo | **Kèn Dồn Dập** — sau 6s: thổi kèn mỗi 4s | **Bong Bóng Hộ Thân** — mỗi 8s, bong bóng bọc Mochi chặn trọn 1 cú chạm |

**P:** `dmg:1.9, callT:6, lines:3, warn:.8, candySpd:900, candyX:1, heavyT:2, lieT:4, pickHeal:3, pickPure:10, popR:100, popX:1, bubbleT:.6, lines2:5, partyN:3, partyK:3, gumN:2, gumRoot:.8, pickHeal2:6, cakeT:15, cakeTaint:30, cakeWarn:1, cakeX:5, fastT:6, callT2:4, shieldT:8`

---

## 6. Dạng phù thủy của 2 thiếu nữ
Luật chung theo đợt 4 (mục 1.4): 8s, kết giới bán kính 230, nội tại và tiến hóa dạng người tạm tắt, nhận ít hơn 20% sát thương, mất 3% máu tối đa mỗi giây, mỗi vòng 1 lần. Tên và hình tự đặt.

### 6.1. Kurena → **Phù Thủy Giáo Xích Hỏa Ngục**
| Phần | Nội dung |
|---|---|
| Hình | Bóng thành kỵ sĩ giáp đỏ cháy rực, giáo đốt dài gấp đôi bốc lửa |
| Kết giới | **Đấu trường xích:** 4 sợi xích căng ngang dọc trong kết giới (tia nối). Địch chạm xích bị đẩy văng và nhận ×0.5 Dame |
| Nội tại phù thủy — **Móc Không Ngừng** | Ném móc **mỗi 1s**, không cần chạm tường; mỗi cú lao móc ×2 Dame |
| Sức mạnh phù thủy — **Mưa Giáo Lửa** | Mỗi 2.5s: 3 ngọn giáo lửa rơi theo vị trí địch (cảnh báo 0.4s), mỗi ngọn ×1 Dame |

### 6.2. Mochi → **Phù Thủy Hộp Kẹo**
| Phần | Nội dung |
|---|---|
| Hình | Bóng thành hộp kẹo khổng lồ có nắp mở, kẹo tràn ra quanh |
| Kết giới | **Tiệm bánh:** mỗi 0.5s một viên kẹo rơi từ trên xuống chỗ ngẫu nhiên trong kết giới (cảnh báo nhỏ 0.3s), ×0.5 Dame |
| Nội tại phù thủy — **Kẹo Khổng Lồ** | Mọi con kẹo gọi ra to ×1.5 và tự đuổi địch |
| Sức mạnh phù thủy — **Hội Tụ Ngọt Ngào** | Mỗi 2s gọi 6 con kẹo từ 6 hướng cùng lao vào chỗ địch |

---

## 7. Đối đầu đáng xem
| Cặp | Vì sao hay |
|---|---|
| July vs Mochi | Hai bóng gọi: một bên 12 đường ít trúng, một bên 3 đường luôn nhắm |
| Rannata vs Tesla | Hai bóng dựng công trình bằng việc chạm tường |
| Kurena vs Death | Hai bóng cùng móc kéo: ai kéo được ai trước? |
| Rannata vs Koda / Rinne | Thiết lập gặp bóng dí sát cắt quãng bay |

## 8. Cập nhật lối đánh
Thêm 2 nhóm vào `DANH_SACH_TUONG.md`:
- **🛤 Thiết Lập:** Rannata (cũng gần với Tesla và Aurelia).
- **📯 Gọi:** July, Mochi.

Vòng khắc chế:
- Thiết Lập thua bóng dí sát (Húc, Sát thủ), thắng bóng chậm đứng yên (Đỡ đòn, Percy khi neo).
- Gọi thắng bóng đánh xa đứng yên (đường gọi đi qua), thua bóng nhanh đọc đường (Sát thủ).

## 9. Thứ tự dựng
| Bước | Việc |
|---|---|
| 1 | Hệ **Gọi** (mục 1.2) + **July** |
| 2 | **Mochi** (dùng lại hệ Gọi + kẹo nằm như vật thể nhặt được, dựa trên hoa Florian) |
| 3 | **Kurena** (móc kéo của Death, rào xích là vòng tường của Borg) |
| 4 | Hệ **Thiết Lập** (mục 1.1) + **Rannata**; cần lưu điểm chạm tường liên tiếp và kiểm tra quãng bay không bị va |

Mỗi tướng xong: thêm vào `HEROES` ở `server.py`, vẽ mặt trong `art.js`, chạy `bal()`.
