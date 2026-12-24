# BG — TƯỚNG ĐỢT 8: 7 TƯỚNG TỪ GAME CŨ, 7 LỐI CHƠI KHÁC NHAU

> Bản hướng dẫn thiết kế, không có code. Bộ chiêu lấy gốc từ game cũ **Kẻ Đặt Cược** (`NHAN_VAT.md`).
> **Thang số theo bản BG đang chạy:** sân 1000, bán kính bóng chuẩn 40, tốc gốc 560, bo thu từ giây 6 xuống còn 400 ở giây 38. Bóng chỉ nảy thẳng, không tự bẻ hướng về địch.
> Các số trong dòng **P** là số khởi điểm, chưa chạy mô phỏng. Cần chỉnh lại bằng `bal()`.

| Tướng | Lối chơi | Một câu |
|---|---|---|
| **Jack** | 🎲 May rủi | Mỗi băng đạn gieo một xúc xắc, sáu mặt là sáu loại đạn |
| **Clint** | 💥 Giật súng | Súng ghém 2 viên, sức giật là cách di chuyển |
| **Theron** | 🔱 Ủi và ghim | Xiên địch trên mũi thương, ủi thẳng vào tường |
| **Galo** | 🧪 Hai dạng | Dạng người gài độc bằng máu mình, dạng thú ăn lại số độc đó |
| **Dr. Caelus** | 🔮 Đoán trước | Tính điểm địch sẽ bay tới, đặt bẫy ở đó, tua ngược địch |
| **Luca** | 🎭 Cải trang | Lừa đòn để đầy thanh, rồi biến thành chính đối thủ |
| **Dahlia** | 🥀 Màn diễn chết người | Cài thược dược đen lên nạn nhân, biến mất ra sau lưng, diễn ba màn rồi kết liễu |

---

## 1. JACK "SÁU LỖ" — 🎲 May rủi
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Tay súng cờ bạc | Gieo xúc xắc mỗi băng đạn | 3 | 95 | 1.05 | 1 | 0.9 | 0.9 | `#c0a080` / `#3a2414` |

**Nội tại — Gieo Xúc Xắc**
- Súng tự ngắm địch, băng 6 viên, bắn mỗi 0.35s, hết đạn nạp 1.6s.
- Mỗi lần nạp thì gieo một xúc xắc (`sim.rnd()`). Mặt xúc xắc hiện to trên đầu Jack và quyết định **cả băng là loại đạn gì**:

| Mặt | Loại đạn | Mỗi viên |
|---|---|---|
| ⚀ | **Đạn Xịt** | ×0.3 Dame, Jack mất 3 máu khi gieo |
| ⚁ | **Đạn Đôi** | 2 viên song song, mỗi viên ×0.3 |
| ⚂ | **Đạn Nảy** | ×0.5, nảy tường 2 lần |
| ⚃ | **Đạn Nổ** | ×0.45, trúng thì nổ thêm ×0.2 |
| ⚄ | **Đạn Nặng** | ×0.75, đẩy địch 350 |
| ⚅ | **Đại Cát** | ×1, choáng 0.15s ở viên đầu và viên cuối |

- Chạm thân địch: ×0.5 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Quạt Cò** — chạm địch: xả hết đạn còn lại thành hình quạt vào mặt địch rồi nạp ngay (hồi 3s) | **Đặt Phỉnh** — mỗi lần chạm tường: trả 1 máu, đặt 1 phỉnh (tối đa 5). Lần gieo kế ra ⚃⚄⚅: mỗi phỉnh cho băng đó +12% sát thương; ra ⚀⚁⚂: mất hết phỉnh | **Tay Bịp** — chạm địch: lật xúc xắc của băng đang bắn lên 1 mặt (mỗi băng 1 lần) |
| **B** | **Cò Quay Nga** — cứ 3 băng: giấu 1 **Viên Định Mệnh** vào vị trí ngẫu nhiên trong băng, ×3.5 Dame, choáng 0.8s | **Gỡ Gạc** — cứ 3 lần bị chạm: gieo lại ngay, băng mới đầy đạn và giữ mặt cao hơn | **Chuỗi Đỏ** — cứ 2 lần liên tiếp ra từ ⚃ trở lên: +10% sát thương tới hết trận (tối đa +50%) |
| **C** | **Nhà Cái Trả Thưởng** — mỗi 15s: trong 4s, mọi viên đều là ⚅ và không tốn đạn | **Xúc Xắc Đúc Chì** — sau 8s: không còn ra ⚀ và ⚁ | **Mạng Thứ Hai** — lần đầu vỡ: gieo xúc xắc. Ra ⚀ thì vỡ thật; ra mặt khác thì sống lại với số nút × 5% máu |

**P:** `dmg:4.2, touch:.5, mag:6, rate:.35, reload:1.6, f1:.3, f1Cost:3, f2:.3, f3:.5, f3N:2, f4:.45, f4Boom:.2, f5:.75, f5Push:350, f6:1, f6Stun:.15, fanCd:3, chipCost:1, chipMax:5, chipX:.12, fateN:3, fateX:3.5, fateStun:.8, rerollN:3, streakN:2, streak:.1, streakMax:.5, houseT:15, houseDur:4, leadT:8, lifePct:.05`

- **Nguồn:** Gieo Xúc Xắc, Quạt Cò, Cò Quay Nga, Nhà Cái Trả Thưởng, Mạng Thứ Hai. Bản cũ mỗi mặt chỉ cộng phần trăm; ở đây mỗi mặt là một loại đạn để người xem nhìn là hiểu.
- **Khác Zero:** Zero đều tay, thưởng cho việc bắn trúng. Jack mỗi băng một kiểu, thưởng cho việc dám cược.
- **Khắc chế:** khiên Valerius, gương Mirage (phản lại cả băng ⚅).

---

## 2. CLINT — 💥 Giật súng
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thợ săn súng ghém | Bắn để bay, càng sát càng đau | 3 | 110 | 0.9 | 1 | 1.1 | 1.0 | `#b8743a` / `#33200f` |

**Nội tại — Hai Viên & Phản Lực**
- Súng có đúng **2 viên**, tự nạp 1.1s mỗi viên. Hai viên vẽ thành hai chấm đỏ trên bóng.
- **Phát Ghém:** địch vào trong 260 thì bắn một chùm nón 50° về phía địch.
  - Sát dưới 110: ×2.2 Dame. Dưới 190: ×1.4. Xa hơn: ×0.8.
  - Đẩy địch 400, và **giật Clint về hướng ngược lại** với tốc ×1.8 trong 0.4s.
- **Phóng Mình:** chạm tường khi địch ở ngoài 260 thì bắn 1 viên vào tường, Clint phóng thẳng về phía địch với tốc ×2. Tới nơi thường còn đúng 1 viên để bắn sát mặt.
- Hết đạn thì Clint chỉ là quả bóng chậm: chạm thân ×0.6 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Báng Súng** — chạm địch: nện báng ×1 Dame, choáng 0.25s, nạp ngay 1 viên (hồi 2.5s) | **Bắn Nhảy** — mỗi lần Phóng Mình để lại vùng lửa bán kính 90 tại chỗ bật, 3s, gây Cháy | **Giật Kép** — sau khi bị giật, lần chạm tường kế bật về phía địch thay vì nảy thường |
| **B** | **Hai Nòng** — cứ 3 phát ghém trúng: phát kế bắn cả hai nòng, ×2 Dame, giật xa gấp đôi | **Vỏ Đạn** — cứ 2 lần bị chạm: ném vỏ đạn vào kẻ chạm, choáng 0.5s, nạp đầy súng | **Hạt Chì Nặng** — cứ 2 phát bắn sát: phát sát kế xóa giáp và Bùa Chắn, choáng 0.4s |
| **C** | **Hơi Thở Rồng** — mỗi 14s: nạp 2 viên lửa, mỗi viên phun nón 90° dài 420, ×2.5 Dame, gây Cháy, đẩy 700 | **Cò Kép** — sau 6s: nạp 0.75s mỗi viên | **Ép Vào Bo** — từ lúc bo bắt đầu thu: địch bị phát ghém đẩy trúng tường nhận thêm ×0.8 Dame |

**P:** `dmg:3.6, touch:.6, mag:2, load:1.1, range:260, cone:50, near:110, mid:190, nearX:2.2, midX:1.4, farX:.8, push:400, recoil:1.8, recoilT:.4, zip:2, buttX:1, buttStun:.25, buttCd:2.5, fireR:90, fireT:3, twinN:3, twinX:2, shellN:2, shellStun:.5, slugN:2, slugStun:.4, dragT:14, dragR:420, dragX:2.5, dragPush:700, quickT:6, load2:.75, edgeX:.8`

- **Nguồn:** 2 Viên Đạn & Phản Lực, Báng Súng, Nạp Đạn Khẩn Cấp, Bắn Nhảy, Dragon's Breath, Hạt Chì Nặng.
- **Ghi chú:** mỗi phát vừa là đòn đánh vừa là cú bật. Càng về cuối, bo càng nhỏ thì Clint càng mạnh.
- **Khắc chế:** Neo Sắt (giảm đẩy), bóng bắn xa khi sân còn rộng, bóng bám dính (Dracula, Koda) lúc Clint hết đạn.

---

## 3. THERON — 🔱 Ủi và ghim
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thương binh | Xiên địch rồi ủi vào tường | 3 | 125 | 1.0 | 1 | 1.3 | 1.05 | `#c8483a` / `#3a1512` |

**Hướng mặt:** theo hướng bay. Thương chĩa thẳng phía trước, dài 95.

**Nội tại — Xung Phong Ghim**
- Mũi thương chạm địch: đâm ×1.1 Dame. Nếu Xung Phong sẵn sàng (hồi 4s) thì **xiên và ủi**:
  - Địch dính trên mũi thương, cả hai lao theo hướng của Theron với tốc ×1.6, tối đa 1s.
  - **Ủi vào tường:** ghim địch, ×1.8 Dame, choáng 0.6s. Cú ghim thay cho Đập Tường, không tính hai lần.
  - Hết 1s mà chưa tới tường: hất địch ra, đẩy 450.
- Địch đang bị xiên vẫn dùng được nội tại và vũ khí, nên xiên một bóng có vũ khí quay là có rủi ro.
- Bị chạm từ bên hông hoặc sau lưng thì không có thương đỡ. Chạm thân: ×0.6 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Liên Hoàn Đâm** — mũi thương trúng: đâm thêm 2 nhát ×0.4 | **Bật Tường Thương** — mỗi lần chạm tường: thương dài thêm 60% trong 0.8s | **Quét Chân** — chạm thân địch: quét cán thương một vòng bán kính 120, địch bị ngã (choáng 0.35s, hồi 4s) |
| **B** | **Phá Phalanx** — cứ 2 cú ghim: cú ghim kế ×1.6 và xóa giáp | **Chống Thương Nhảy** — cứ 3 lần bị chạm: bật lên không 0.8s (không trúng đòn), dậm xuống bán kính 130, ×1.2 Dame, chậm 40% 1.5s | **Ủi Liên Tường** — cứ 4 lần chạm tường: cú ghim kế rút thương ra rồi ủi tiếp địch sang **tường đối diện** |
| **C** | **Mưa Thương** — mỗi 13s: thương rơi quanh địch bán kính 170 trong 2.5s (cảnh báo 0.6s), mỗi 0.25s ×0.35 Dame; lần trúng đầu trói 0.6s | **Đấu Sĩ Phalanx** — sau 6s: nhận ít hơn 35% sát thương từ phía trước | **Kỷ Luật Sắt** — Xung Phong hồi 2.8s; trong lúc ủi miễn khống chế |

**P:** `dmg:3.4, touch:.6, spLen:95, stab:1.1, rushCd:4, rushSpd:1.6, rushT:1, pinX:1.8, pinStun:.6, toss:450, comboN:2, comboX:.4, longX:1.6, longT:.8, sweepR:120, sweepStun:.35, sweepCd:4, breakN:2, breakX:1.6, jumpN:3, jumpT:.8, jumpR:130, jumpX:1.2, jumpSl:.4, crossN:4, rainT:13, rainR:170, rainWarn:.6, rainDur:2.5, rainTick:.25, rainX:.35, rainRoot:.6, wallT:6, wallRed:.35, rushCd2:2.8`

- **Nguồn:** Xuyên Phá, Liên Hoàn Đâm, Xung Phong (ủi vào tường thì choáng), Chống Thương Nhảy, Mưa Thương, Quét Chân.
- **Khác Harika và Batter:** hai tướng đó đánh địch bay đi. Theron **bay cùng** địch, người xem thấy rõ cú ủi suốt đường.
- **Khắc chế:** Mỡ Trơn (chống bám, cũng chống bị xiên), Kip dịch chuyển khỏi mũi thương, đánh từ sau lưng.

---

## 4. GALO — 🧪 Hai dạng
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Kẻ nghiện độc | Gài độc bằng máu mình, hóa thú ăn lại | 3 | 115 | 0.95 | 1 | 1.0 | 1.0 | `#7ac043` / `#1f3310` |

**Nội tại — Tiêu Xương & Quá Liều**
- **Tiêu Xương:** tầng độc trên địch, tối đa 6, mỗi tầng 5s. Mỗi tầng gây ×0.05 Dame mỗi 0.5s và làm địch nhận thêm 3% sát thương.
- **Dạng Người:** cứ 1.8s trả **2 máu** để ném lọ độc vào địch: ×0.6 Dame, gắn 1 tầng. Dưới 15 máu thì ném không mất máu.
- **Quá Liều:** ném đủ 5 lọ thì uống cạn bình, hóa **Dạng Thú 6s**:
  - To ×1.25, tốc +35%, không ném lọ và không trả máu.
  - Chạm địch là **cào** ×1.1 Dame, gắn 1 tầng.
  - Chạm địch đang đủ 6 tầng là **ngoạm**: ×2.4 Dame, ăn hết tầng, hồi máu bằng 40% sát thương cú ngoạm.
- **Vã Thuốc:** hết dạng thú thì chậm 40% trong 1.2s. Đây là lúc đối thủ phản công.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Độc Ăn Da** — chạm địch ở dạng nào cũng gắn thêm 1 tầng | **Bước Chân Hóa Chất** — mỗi lần chạm tường để lại vũng axit bán kính 80, 3s, làm chậm 25% và gắn 1 tầng mỗi 1s | **Hàm Răng Bạo Lực** — ngoạm xóa giáp và chỉ cần 4 tầng |
| **B** | **Khói Thoát Thân** — cứ 3 lần bị chạm: bật lùi, thả khói độc bán kính 130 trong 2s, địch trong khói bị **Mù** và dính 2 tầng | **Quăng Quật** — cứ 2 cú ngoạm: tóm địch đập xuống sàn, choáng 0.8s, ×1.5 Dame | **Lọ Liều Cao** — cứ 3 lọ: lọ kế gắn 3 tầng nhưng tốn 4 máu |
| **C** | **Đại Dịch** — mỗi 15s: sương độc bán kính 230 quanh địch trong 3s; đứng trong sương được 1s là đủ 6 tầng | **Chimera Bất Hoại** — sau 12s: ở lại dạng thú tới hết trận, không còn hồi máu khi ngoạm | **Bản Năng Bất Tử** — lần đầu vỡ khi đang ở dạng thú: sống với 1 máu, miễn sát thương 1s; cú ngoạm kế hồi gấp đôi |

**P:** `dmg:3.0, touch:.7, bone:6, boneT:5, boneTick:.05, boneAmp:.03, vialT:1.8, vialCost:2, vialX:.6, vialSafe:15, doseN:5, beastT:6, beastSize:1.25, beastSpd:.35, clawX:1.1, biteX:2.4, biteHeal:.4, crashSl:.4, crashT:1.2, poolR:80, poolT:3, poolSl:.25, biteN2:4, smokeN:3, smokeR:130, smokeT:2, slamN:2, slamStun:.8, slamX:1.5, strongN:3, strongK:3, strongCost:4, plagueT:15, plagueR:230, plagueDur:3, foreverT:12, undying:1`

- **Nguồn:** Tiêu Xương, Ném Lọ Độc trả bằng máu, Ngoạm Cắn, Quá Liều, Vã Thuốc, Đại Dịch, Chimera Bất Hoại, Bản Năng Bất Tử.
- **Ghi chú:** hai dạng cần nhau. Dạng người thua máu để gài độc; dạng thú thu lại. Địch phải trốn 6s đó rồi đánh lúc Vã Thuốc.
- **Khắc chế:** bóng nhanh né được dạng thú, hiệu ứng chặn hồi máu, xóa hiệu ứng xấu.

---

## 5. DR. CAELUS — 🔮 Đoán trước
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Nhà lượng tử | Đánh vào chỗ địch sắp tới | 3 | 90 | 1.0 | 1 | 0.8 | 0.9 | `#5ae0e0` / `#0d2f3a` |

**Nội tại — Thuật Toán Dự Đoán**
- Bóng trong BG nảy thẳng, nên đường bay tính trước được. Cứ 2.5s, Caelus kéo dài đường bay hiện tại của địch (tính cả nảy tường, không tính va chạm), lấy điểm địch sẽ tới sau **1.3s**.
- Tại điểm đó hiện một vòng bán kính 95, kèm đường chấm mờ. **Cả hai bên đều thấy.** Đúng 1.3s sau vòng nổ:
  - **Đoán Đúng** (địch ở trong vòng): ×2 Dame, choáng 0.3s, +25 **Xác Suất**.
  - **Đoán Sai:** không gây gì, +5 Xác Suất.
- Đủ 100 Xác Suất: lần dự đoán kế đặt **3 vòng** nối tiếp trên đường bay (sau 0.9s, 1.3s, 1.7s), rồi thanh về 0.
- Chạm thân địch: ×0.6 Dame. Va vào địch cũng làm lệch đường bay của nó, nên Caelus muốn đứng ngoài.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Hiệu Chỉnh** — mỗi lần chạm tường: vòng đang chờ dời lại theo đường bay mới nhất của địch (mỗi vòng 1 lần) | **Phản Xạ Lượng Tử** — chạm địch: khiên chặn đạn quanh mình 1.2s, mỗi viên chặn được +5 Xác Suất (hồi 4s) | **Nhiễu Quỹ Đạo** — chạm địch: đẩy địch thẳng về phía vòng đang chờ |
| **B** | **Ma Trận** — cứ 2 lần Đoán Đúng: vòng nổ để lại lưới điện 2.5s, địch trong lưới chậm 35% và không dịch chuyển hay lao được | **Tia Phân Rã** — cứ 4 lần chạm tường: bắn tia tức thời dọc **đường bay sắp tới** của địch, ×1.5 Dame, xóa giáp | **Tính Lại** — cứ 3 lần bị chạm: tua bản thân về vị trí và máu 1.5s trước |
| **C** | **Nghịch Đảo Dữ Liệu** — mỗi 13s: tua địch về vị trí 1.5s trước, giữ nguyên máu; vòng dự đoán đặt ngay tại đó và nổ sau 0.5s | **Thu Thập Dữ Liệu** — cứ mỗi 5s trận đấu: vòng dự đoán rộng thêm 8% (tối đa +40%) | **Khởi Động Lại** — lần đầu dưới 20% máu: tua bản thân về máu và vị trí 3s trước (hồi tối đa 25% máu) |

**P:** `dmg:4.0, touch:.6, predT:2.5, ahead:1.3, predR:95, hitX:2, hitStun:.3, probHit:25, probMiss:5, triA:.9, triB:1.7, shT:1.2, shCd:4, shProb:5, nudge:300, gridN:2, gridT:2.5, gridSl:.35, rayN:4, rayX:1.5, selfN:3, selfT:1.5, revT:13, revBack:1.5, revWarn:.5, dataT:5, data:.08, dataMax:.4, bootAt:.2, bootT:3, bootMax:.25`

- **Nguồn:** Nhãn Cảm Lượng Tử (Điểm Xác Suất), Ma Trận Khóa Tọa Độ, Phản Xạ Lượng Tử, Tia Laser Phân Rã, Nghịch Đảo Dữ Liệu, Khởi Động Lại Hệ Thống.
- **Dựng:** phần tua dùng lại `rewind` và lịch sử vị trí của Seren trong `js/sim5.js`; hiện lịch sử chỉ bật khi có Seren, cần bật thêm cho Caelus. Phần dự đoán chỉ là phản xạ tia trong hình vuông của bo.
- **Khắc chế:** tướng đổi hướng giữa chừng (Kip, Koda, Rinne, Clint) làm hỏng dự đoán; bóng húc bám sát. **Caelus khắc chế** bóng nảy đều, ít đổi hướng (Valerius, Gideon, Classic).

---

## 6. LUCA — 🎭 Cải trang
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Ngôi sao sân khấu | Lừa đòn rồi biến thành đối thủ | 3 | 95 | 1.1 | 1 | 0.9 | 0.9 | `#ff5a7a` / `#4a1024` |

**Nội tại 1 — Ánh Đèn Rọi Vào Tôi**
- Cứ 5s, Luca tạo dáng 1.1s dưới đèn sân khấu (bay chậm 50%, có vòng sáng rõ).
- Địch chạm vào hoặc bắn trúng trong lúc đó: **đòn bị xóa hoàn toàn**, Luca dịch chuyển ra sau lưng địch, đâm ×1.6 Dame, +30 **Náo Nhiệt**. Không ai mắc lừa thì không được gì.

**Nội tại 2 — Cải Trang Tuyệt Đỉnh**
- **Náo Nhiệt** 0–100: chạm địch +10, chạm tường +2, lừa đòn +30.
- Đủ 100: lần chạm địch kế, Luca **biến thành tướng của đối thủ trong 6s**: dùng nội tại, vũ khí và hình của tướng đó, kèm ria mép và mũ sân khấu để người xem phân biệt.
  - **Giữ nguyên** máu, trang bị và Dame gốc của Luca.
  - **Tiến hóa:** dùng cùng ô đã chọn. Luca chọn A2, B1, C3 thì dùng A2, B1, C3 của tướng kia.
  - Thanh tài nguyên của tướng kia (Nộ, Nội Năng…) bắt đầu ở một nửa.
  - Hết giờ: mọi vật thể, lính, đạn đã tạo tan thành cánh hoa; Náo Nhiệt về 0.
- **Ngoại lệ:** Luca gặp Luca thì biến thành Classic. Gặp thiếu nữ phép thuật thì Ô Uế không tăng; gặp phù thủy thì biến thành dạng thiếu nữ.
- Khi chưa cải trang, chạm thân địch ×0.9 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Cánh Hoa Thép** — chạm tường: phóng 3 cánh hoa vào địch, mỗi cánh ×0.25 Dame | **Hoán Vị Ảnh Hồng** — chạm địch: để lại đóa hồng; lần chạm địch kế, Luca về chỗ đóa hồng và nó nổ ×0.8 Dame, bán kính 120 | **Khán Giả Cuồng Nhiệt** — chạm địch: +18 Náo Nhiệt thay vì +10 |
| **B** | **Đèn Chói** — cứ 2 lần lừa được đòn: địch bị **Mù** 1.5s và nhận thêm 20% sát thương 3s | **Ứng Biến** — cứ 3 lần bị chạm: tạo dáng ngay, không chờ hồi | **Vỗ Tay** — cứ 5 lần chạm tường: hồi 3 máu và +10 Náo Nhiệt |
| **C** | **Sân Khấu Mở Ra** — mỗi 14s: vòng sân khấu bán kính 220 trong 5s; Luca ở trong thì +25% tốc và lướt xuyên địch ×0.9 Dame thay vì nảy ra | **Ảo Thuật Hoàn Hảo** — cải trang kéo dài 9s, thanh tài nguyên mượn được bắt đầu đầy | **Áo Choàng Thoát Hiểm** — lần đầu dưới 20% máu: tàng hình 1.5s, dịch chuyển ra xa, +50 Náo Nhiệt |

**P:** `dmg:3.5, touch:.9, poseT:5, poseDur:1.1, poseSl:.5, trickX:1.6, hypeFoe:10, hypeWall:2, hypeTrick:30, maskT:6, maskRes:.5, petalN:3, petalX:.25, roseX:.8, roseR:120, hypeFoe2:18, blindN:2, blindT:1.5, blindAmp:.2, blindAmpT:3, improvN:3, clapN:5, clap:3, clapHype:10, stageT:14, stageR:220, stageDur:5, stageSpd:.25, stageX:.9, maskT2:9, cloakAt:.2, cloakT:1.5, cloakHype:50`

- **Nguồn:** Sân Khấu Náo Nhiệt, Ánh Đèn Rọi Vào Tôi Nè, Hoán Vị Ảnh Hồng, Bước Nhảy Ngàn Hoa, Cải Trang Tuyệt Đỉnh, Áo Choàng Thoát Hiểm.
- **Dựng (khó nhất đợt):**
  - Lúc cải trang phải đổi mã tướng, bảng `P` và bộ đếm sang của tướng kia, rồi khôi phục khi hết giờ. Đây là cùng một hàm "đổi sang bóng khác" mà phù thủy mới cần (`PHU_THUY.md` mục 1.2), nên làm chung.
  - `P.dmg` thay bằng Dame gốc của Luca. Dame gốc trong game đang trải từ khoảng 2 tới hơn 6, nên các tướng Dame thấp nhưng đánh nhiều nhát sẽ mạnh lên khi bị Luca mượn. Nếu lệch nhiều thì dùng trung bình hai số.
- **Khắc chế:** bóng đánh thưa, biết đợi hết tạo dáng (Harika, Sniper); công trình có sẵn trên sân.

---

## 7. DAHLIA — 🥀 Màn trình diễn chết người
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Sát thủ thược dược đen | Biến mất, hiện ra sau lưng, diễn ba màn rồi hạ màn | 3 | 85 | 1.15 | 1 | 0.8 | 0.85 | `#4a1030` / `#120610` |

**Nhân vật:** sát thủ tàn nhẫn, làm một mình. Ảo thuật với cô không phải để mua vui mà là cách giết người. Cô cài một bông **thược dược đen** lên nạn nhân như tấm vé mời, rồi bắt họ làm "người tình nguyện" cho tới màn cuối. Lạnh lùng, đúng giờ, cúi chào khi hạ màn.

**Nội tại 1 — Vé Mời Đen**
- Dahlia chạm địch: ×0.7 Dame, cài **1 bông thược dược đen** lên người nó (tối đa 5, không tự rụng).
- **Biến Mất:** chạm tường khi địch đang mang ít nhất 1 bông (hồi 3.5s): Dahlia tan thành cánh hoa đen 0.4s (không trúng đòn), hiện ra **sau lưng địch**, đâm ×1.2 Dame và diễn màn kế tiếp.
- Nơi cô sắp hiện ra có cánh hoa đen xoáy suốt 0.4s đó, nên đối thủ thấy trước được.

**Nội tại 2 — Ba Màn Diễn** (luôn đúng thứ tự, số màn hiện trên đầu nạn nhân)

| Màn | Tên | Diễn ra |
|---|---|---|
| I | **Vòng Phi Dao** | 6 con dao treo lơ lửng quanh nạn nhân, bay theo nó 0.5s rồi cùng lao vào, mỗi dao ×0.25 Dame |
| II | **Tủ Kiếm** | Tủ đen sập xuống nhốt nạn nhân 0.8s, 3 thanh kiếm lần lượt xuyên qua, mỗi thanh ×0.55 Dame |
| III | **Hạ Màn** | Đèn tắt, một bông thược dược đen khổng lồ nở dưới chân nạn nhân (cảnh báo 0.6s, bán kính 120) rồi khép lại: ×1.8 Dame, cộng ×0.35 cho **mỗi bông** đang cài. Nạn nhân còn dưới 15% máu sau đòn đó thì **chết ngay** |

- Sau Hạ Màn, hoa rụng hết và quay về màn I.
- **Hỏng Màn:** địch chạm được Dahlia trong 1s sau khi cô hiện ra thì lùi lại một màn. Đây là cách phản công chính.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Gai Ngược** — chạm địch: cài 2 bông thay vì 1 | **Cửa Sập** — chạm tường: để lại một cửa sập ở cách tường 120 (tối đa 2, 6s). Địch bay qua thì sụp chân, choáng 0.35s, bị cài 1 bông | **Không Nương Tay** — chạm địch đang dưới 50% máu: ×1.8 Dame thay vì ×0.7 |
| **B** | **Mũ Cao Đen** — cứ 3 lần bị chạm: mũ khổng lồ úp kẻ vừa chạm 0.8s, kiếm đâm xuyên ×1.8 Dame, Dahlia hiện ra ở xa | **Đôi Ảnh** — cứ 2 màn diễn: 2 ảnh Dahlia lao chéo qua nạn nhân thành hình chữ X, mỗi ảnh ×0.6 Dame và cài 1 bông | **Diễn Dồn** — cứ 5 lần chạm tường: lần Biến Mất kế diễn **hai màn liền nhau** |
| **C** | **Sân Khấu Chết Chóc** — mỗi 15s: rèm nhung đen nhốt cả hai trong vòng bán kính 240, 4s. Trong rèm, Biến Mất hồi 1.5s và không bị Hỏng Màn | **Đêm Diễn Cuối** — sau 10s: Hạ Màn giết ngay từ dưới 22% máu, và mỗi bông cộng ×0.45 | **Chiếc Mũ Thoát Hiểm** — lần đầu dưới 25% máu: để lại chiếc mũ phát nổ, choáng 0.8s; Dahlia tàng hình 1.5s rồi Biến Mất ngay, không chờ hồi |

**P:** `dmg:3.4, touch:.7, tagMax:5, vanCd:3.5, vanT:.4, stabX:1.2, knifeN:6, knifeT:.5, knifeX:.25, boxT:.8, boxN:3, boxX:.55, endWarn:.6, endR:120, endX:1.8, endTag:.35, killAt:.15, failT:1, tag2:2, trapIn:120, trapMax:2, trapT:6, trapStun:.35, lowAt:.5, lowX:1.8, hatN:3, hatT:.8, hatX:1.8, twinN:2, twinX:.6, rushN:5, stageT:15, stageR:240, stageDur:4, stageCd:1.5, lastT:10, killAt2:.22, endTag2:.45, escAt:.25, escStun:.8, escHide:1.5`

- **Vẽ:**
  - Bóng đỏ rượu gần như đen, nửa mặt che mạng, mũ cao cài một bông thược dược đen, một tay cầm dao.
  - Hoa có nhiều vòng cánh nhọn xếp xoắn, viền tím đỏ để nổi trên nền sân.
  - Hạ Màn: rèm đen kéo ngang, chỉ còn một vệt đèn rọi vào nạn nhân; xong thì Dahlia cúi chào. Vẽ theo kiểu sân khấu cách điệu, không có máu me.
- **Nguồn:** Hoán Vị & Màn Ảo Thuật (mũ và kiếm), Thoát Nguy, Đôi Ảnh Quấy Nhiễu, Sân Khấu Chết Chóc, Chiếc Mũ Thoát Hiểm. Thược dược đen và cách diễn ba màn là mới.
- **Khác các tướng gần giống:**
  - **Alice và Luca** dùng ảo thuật để đùa và lừa. Dahlia dùng ảo thuật để **kết liễu**.
  - **Mirage** phải tự làm đủ 3 bước đúng thứ tự. Dahlia diễn lần lượt, đối thủ mới là người phải phá màn.
  - **Vesper** (chưa làm) là sát thủ rình trong bóng tối. Dahlia giết giữa ánh đèn.
- **Khắc chế:** bóng có vũ khí quay hoặc phản đòn (Valerius, Batter) dễ làm Hỏng Màn; bóng hồi máu tốt thoát được ngưỡng kết liễu. **Dahlia khắc chế** bóng mỏng bắn xa: Jack, Caelus, Percy, Elara.

### Cặp đôi Alice và Luca
- **Alice và Luca là một cặp**: cùng dùng thanh Náo Nhiệt, cùng phong cách vui nhộn. Dahlia không thuộc cặp này.
- **Vẽ cho ra cặp:** Luca có một lá bài tím của Alice cài trên mũ, Alice có một bông hồng đỏ của Luca cài trên tóc.
- **Khi gặp nhau:** Luca cải trang thành Alice thì bóng giả của Luca mang ria mép, để người xem phân biệt.

---

## 8. Bảng khắc chế trong đợt
| Tướng | Thắng thế trước | Yếu trước |
|---|---|---|
| Jack | Galo dạng người (chậm) | Clint áp sát |
| Clint | Jack, Caelus | Theron (ghim lúc hết đạn) |
| Theron | Clint, Galo | Luca (ủi trúng lúc tạo dáng là mắc lừa) |
| Galo | Luca (độc không bị tạo dáng chặn) | Theron, Jack |
| Caelus | Theron (đường lao rất dễ đoán) | Clint (đổi hướng liên tục) |
| Luca | Theron | Galo |
| Dahlia | Jack, Caelus (mỏng, bắn xa) | Theron, Clint (dễ làm Hỏng Màn) |

Đây là dự đoán từ thiết kế, cần kiểm lại bằng mô phỏng.

## 9. Thứ tự dựng
| Bước | Tướng | Vì sao |
|---|---|---|
| 1 | **Jack** | Dùng lại súng và băng đạn của Zero, thêm bảng 6 loại đạn |
| 2 | **Clint** | Nón bắn + `launch` có sẵn |
| 3 | **Theron** | Dùng lại phần bám của Dracula, thêm ghim tường |
| 4 | **Caelus** | Hàm đoán đường bay + `rewind` của Seren |
| 5 | **Galo** | Hai dạng, tầng độc |
| 6 | **Dahlia** | Dịch chuyển ra sau lưng của Kip, nhốt trong hộp của Mirage, vòng tường của Borg |
| 7 | **Luca** | Cần hàm đổi sang bóng khác; làm cùng lúc với phù thủy mới |

Mỗi tướng xong: thêm vào `HEROES` ở `server.py`, vẽ mặt trong file `art`, chạy `bal()`.

## 10. Đổi số cho các đợt trước
Đợt 5, 6, 7 và `PHU_THUY.md` viết theo sân 640 và bóng 54. Sân đang chạy là 1000 và bóng 40. Khi dựng các đợt đó:

| Loại số | Đổi thành |
|---|---|
| Tầm bắn, tầm móc, kết giới, độ dài dây hoặc tường | × 1.5 |
| Bán kính vụ nổ, vũng | Giữ nguyên (đợt 4 đã dựng như vậy) |
| Độ dài vũ khí quay (`len`) | Giữ nguyên, code đã tự thu theo cỡ bóng |
| Tốc đạn, tốc tàu, tốc đàn | × 1.3 |
| Dame gốc | Lấy khoảng 3–4.5 làm điểm xuất phát rồi chạy `bal()` |

Vật nằm sát tường hoặc giữa sân (dấu cộng của Sniper, đường ray của Rannata, nhạc công của Nhà Hát Tiên Cá) phải **co theo bo**, vì bo thu còn 400 ở giây 38.
