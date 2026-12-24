# BG — TƯỚNG ĐỢT 5: 6 TƯỚNG TỪ GAME CŨ

> Bản hướng dẫn thiết kế, không có code. Thang số theo `js/heroes.js` của BG (máu 80–140, Dame gốc 1.6–3.4, sân 640, bán kính bóng chuẩn 54).
> 6 tướng lấy từ game cũ **Kẻ Đặt Cược** (`NHAN_VAT.md`), chưa có trong BG. Mỗi tướng giữ tinh thần bộ chiêu cũ và **tích hợp các hệ đã thiết kế** ở các đợt trước. **Không dùng cơ chế phù thủy.**

| Tướng | Bản sắc | Lối đánh | Hệ dùng lại |
|---|---|---|---|
| **Death** | Lưỡi hái điểm ngọt, móc kéo hồn | 🔴 Húc / kết liễu | Vũ khí quay + điểm ngọt · móc kéo · vùng hút · đánh dấu lặp sát thương |
| **Victoria** | 3 lính đổi thế Cờ / AR / Lục | 🔵 Triệu hồi | Bóng đồng hành (Aria) · vũ khí quay sống · vật thể cắm (cờ) · đổi thế theo nhịp |
| **Gideon** | Đại kiếm, mũi kiếm là điểm ngọt | 🟤 Đỡ đòn | Vũ khí quay + điểm ngọt · Đánh Văng · gồng · vùng cảnh báo · gạt vũ khí |
| **Percy** | Nỏ dồn dập, neo trận địa | 🟢 Bắn xa | Neo đứng yên · đẩy đập tường · vật thể cắm (bẫy) |
| **Dr. Vector** | Laser tức thời xuyên thẳng hàng | 🟢 Bắn xa | Tia nối (vệt nóng) · Từ Hóa · Vết Nứt · lộ bóng giả |
| **Raven** | Súng tỉa càng xa càng mạnh + quạ Oca | 🟢 Bắn xa | Bóng đồng hành tự do · Mù · tàng hình · đánh dấu |

Đợt này đưa nhóm **bắn xa** từ 2 lên 5 tướng (cộng Mira, Seren, Aurelia của đợt 4 là 8), khớp với nhận xét "thiếu bắn xa" trong `DANH_SACH_TUONG.md`.

---

## 1. Hai luật nhỏ cần thêm
- **Điểm ngọt vũ khí quay** (Death, Gideon): vũ khí quay chia làm **cán** (phần trong) và **mũi** (30% ngoài cùng). Trúng bằng mũi thì mạnh hơn. Hàm `segD` đã có cho biết điểm trúng nằm ở đâu trên đoạn.
- **Tia tức thời** (Vector): sát thương áp ngay trên cả đường thẳng, không có viên đạn bay.
  - Khiên Valerius và quạt Thuận của Phong **chặn được** (tia dừng ở khiên).
  - Gương Mirage **không phản được** (tia không phải đạn).
  - Vẽ một vệt sáng 0.1s.

---

## 2. DEATH — Thần chết lưỡi hái *(húc · kết liễu)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thần chết lưỡi hái | Móc hồn kéo về, chém bằng mũi lưỡi | 3 | 110 | 1.0 | 1 | 1.1 | 1.0 | `#8a7aa8` / `#1e1630` |

**Vũ khí quay quanh:** lưỡi hái, `len` 75, `turn` 1.5s. Cán ×0.6 Dame; **mũi lưỡi** (điểm ngọt) ×1.5 Dame và Death hồi 2 máu.

**Nội tại — Móc Hồn**
- Mỗi lần chạm tường, quăng liềm móc vào địch (đạn tốc 900, tầm 350; hồi 4s).
- Trúng: **kéo địch về sát Death** (đẩy ngược về phía Death, lực 700). Địch "vừa bị kéo" trong 2s: cú trúng kế của lưỡi hái ×1.5 và hất tung (choáng 0.4s).
- Chạm thân địch: ×0.8 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Phán Quyết** — lưỡi hái trúng địch dưới 30% máu ×1.8 | **Lưỡi Tử Thần** — lưỡi dài thêm 40%, mũi lưỡi chiếm 40% chiều dài | **Hơi Thở Tử Thần** — bóng địch trong 180 quanh Death chậm 15% |
| **B** | **Xoay Liềm** — cứ 3 lần chạm tường: thả liềm xoay tại đó 2s (vùng bán kính 110 hút địch về tâm, ×0.3 Dame mỗi 0.25s); lần chạm tường kế dịch chuyển tới liềm và chém vòng ×1.5 | **Lưỡi Kéo Tàn Phế** — móc trúng thì trói 0.6s sau khi kéo | **Thu Hoạch Linh Hồn** — cứ 3 lần mũi lưỡi trúng: hồi 8 máu |
| **C** | **Gọi Hồn** — mỗi 12s: đánh dấu địch 5s; mọi sát thương Death gây lên nó **lặp thêm 40%** (2 bóng ma bay theo) | **Án Tử** — sau 6s: mũi lưỡi trúng địch dưới 15% máu thì **kết liễu** | **Hộ Thân Oan Hồn** — mỗi 10s có 1 linh hồn xoay quanh, chặn trọn 1 cú chạm hoặc 1 viên đạn |

**P:** `dmg:2.4, scyLen:75, scyTurn:1.5, shaft:.6, tip:1.5, tipAt:.7, tipHeal:2, hookSpd:900, hookR:350, hookCd:4, pull:700, pulledT:2, pulledX:1.5, pulledStun:.4, body:.8, execAt:.3, execX:1.8, tip2:1.4, tipAt2:.6, breathR:180, breathSl:.15, spinN:3, spinT:2, spinR:110, spinTick:.25, spinX:.3, blinkX:1.5, hookRoot:.6, reapN:3, reap:8, markT:12, markDur:5, echo:.4, killT:6, killAt:.15, soulT:10`

- **Nguồn:** nội tại ← Lưỡi Hái Tử Thần (điểm ngọt, hồi máu) + S1 Lưỡi Hái Đoạt Mệnh (móc kéo) · A1 ← S2 Phán Quyết · B1 ← S3 Xoay Liềm · C1 ← S4 Gọi Hồn · B2, B3, A2, A3, C2, C3 ← cây tiến hóa.
- **Khắc chế:** Mỡ Trơn và Neo Sắt (giảm kéo), bóng nhanh luôn giữ xa; Ariston, Batter (bị kéo vào là tự nạp phản đòn).

---

## 3. VICTORIA — Chỉ huy cờ lệnh *(triệu hồi)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Chỉ huy cờ lệnh | 3 lính đổi thế theo nhịp nảy | 3 | 105 | 0.95 | 1 | 1 | 1.0 | `#e04a4a` / `#3a0e0e` |

**Nội tại — Quân Lệnh**
- **3 Lính Tinh Nhuệ:** bóng nhỏ (bán kính 0.45 bóng chuẩn), 18 máu mỗi con, ×0.5 Dame. Lính chết thì hồi sau 8s. Dùng hệ **bóng đồng hành** của Aria.
- **3 thế, đổi theo nhịp:** cứ **4 lần chạm tường** xoay **Cờ → AR → Lục**. Thế hiện bằng lá cờ nhỏ trên bóng.

| Thế | Lính làm gì | Hào quang cho Victoria |
|---|---|---|
| 🚩 **Cờ** | Quay quanh Victoria như **vũ khí quay sống** (bán kính 90, 1 vòng / 1.2s), chạm địch ×0.5 | +15% tốc, khống chế ngắn hơn 25% |
| 🔥 **AR** | Bay tự do, lao vào địch | Lính +20% sát thương |
| 🔫 **Lục** | Đứng thành hàng sau Victoria, bắn đạn mỗi 1s, ×0.4 | Victoria nhận ít hơn 15% sát thương |

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Cắm Cờ Lệnh** — mỗi lần chạm tường cắm 1 cờ (vật thể cắm, tối đa 1, 5s): địch trong 150 quanh cờ chậm 20%; Victoria và lính trong vùng +15% sát thương | **Giáp Chống Bạo Động** — lính +60% máu | **Đạn Phá Giáp** — đạn lính (thế Lục) gắn **Vết Nứt** 2s |
| **B** | **Xung Phong** — cứ 3 lần bị chạm: mọi lính lao vào kẻ chạm, mỗi lính choáng 0.3s và ×0.5 | **Chuyển Thế Nhanh** — đổi thế cứ 2 lần chạm tường thay vì 4 | **Lá Chắn Thị Vệ** — cứ 3 lần bị chạm: 1 lính lao ra **đỡ trọn** cú chạm kế (lính đó mất 50% máu) |
| **C** | **Mệnh Lệnh Tuyệt Đối** — mỗi 14s: hồi sinh mọi lính; 5s lính ×2 máu và sát thương; mỗi 1s một tên lửa đuổi vào địch ×0.6 | **Quân Đội Thép** — 4 lính | **Bậc Thầy Chỉ Huy** — Victoria tự gây ít hơn 50% sát thương, lính +60% sát thương |

**P:** `dmg:1.9, troopN:3, troopR:.45, troopHp:18, troopX:.5, troopBack:8, stanceN:4, orbR:90, orbTurn:1.2, flagSpd:.15, flagTen:.25, arX:.2, gunT:1, gunX:.4, lucRed:.15, flagLife:5, flagR:150, flagSl:.2, flagX:.15, riotHp:.6, crackT:2, chargeN:3, chargeStun:.3, chargeX:.5, stanceN2:2, guardN:3, ironT:14, ironDur:5, ironX:2, rocketT:1, rocketX:.6, troopN2:4, cmdSelf:.5, cmdX:.6`

- **Nguồn:** nội tại ← Quân Lệnh & Cờ Chiến (3 lính, 3 thế, hào quang) · A1 ← S2 thế Cờ (cắm cờ, vùng quân lệnh) · B1 ← S3 thế Cờ (lính xung phong) · B3 ← nhánh Lá Chắn Thị Vệ · C1 ← S4 Mệnh Lệnh Tuyệt Đối · A2, A3, B2, C2, C3 ← cây tiến hóa.
- **Khắc chế:** đòn diện rộng (Ignatius, Harika C2), Kính Thật (×2 lên bóng đồng hành), Bão Kiếm của Hakari quét cả lính.

---

## 4. GIDEON — Đại trường kiếm *(đỡ đòn · điểm ngọt)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Đại trường kiếm | Đặt địch vào mũi kiếm rồi chém văng | 3 | 135 | 0.85 | 0.9 | 1.4 | 1.2 | `#c0c8d8` / `#2e3442` |

**Vũ khí quay quanh:** đại kiếm một lưỡi, `len` 110, `turn` 2.2s. Phần cán (70% trong) ×0.5 Dame; **mũi kiếm** (30% ngoài, điểm ngọt) ×1.6 Dame và chậm 20% 1s.
**Tốc quay cố định:** tốc cộng thêm không làm kiếm quay nhanh hơn; mỗi 10% tốc cộng thêm đổi thành +5% sát thương kiếm.

**Nội tại — Điểm Ngọt**
- Cứ 3 lần mũi kiếm trúng địch: lần mũi kiếm trúng kế gây **Đánh Văng**.
- Chạm thân địch: ×0.6 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Quét Ngang** — mỗi lần chạm địch, kiếm quay nhanh gấp đôi trong 0.6s | **Bổ Dọc** — mỗi lần chạm tường bổ một đường thẳng dài 200 theo hướng bật; điểm cuối đường là điểm ngọt: ×1.6 và trói 0.6s | **Kiếm Khổng Lồ** — kiếm dài thêm 30% |
| **B** | **Địa Chấn** — cứ 3 lần bị chạm: cắm kiếm gồng 1.2s (giảm 40%, không bị đẩy), rồi hất tung vòng bán kính 160, choáng 0.6s | **Cán Kiếm** — cứ 2 lần chạm địch bằng thân: húc chuôi đẩy địch văng ra **đúng khoảng cách mũi kiếm**, mũi kiếm trúng ngay sau đó | **Thiết Thân** — đang có kiếm chạm vật thể (tường, địch): giảm 15% sát thương nhận |
| **C** | **Khai Thiên Lập Địa** — mỗi 14s: nhảy lên (miễn sát thương 0.8s), vùng cảnh báo bám theo địch, khóa 0.3s cuối; giáng kiếm: tâm ×5 + Đánh Văng, rìa ×2 | **Thế Nặng Ngàn Cân** — sau 6s: mọi cú mũi kiếm trúng đều Đánh Văng | **Chém Gãy Thần Binh** — mũi kiếm trúng **vũ khí quay của địch** thì vũ khí đó gãy, ngừng hoạt động 3s |

**P:** `dmg:2.5, gsLen:110, gsTurn:2.2, hilt:.5, tip:1.6, tipAt:.7, tipSl:.2, spdToDmg:.5, tipN:3, body:.6, sweepT:.6, sweepX:2, cleaveLen:200, cleaveX:1.6, cleaveRoot:.6, bigLen:1.3, quakeN:3, quakeT:1.2, quakeRed:.4, quakeR:160, quakeStun:.6, pommelN:2, ironRed:.15, skyT:14, skyHide:.8, skyLock:.3, skyX:5, skyEdge:2, heavyT:6, breakT:3`

- **Nguồn:** nội tại ← Điểm Ngọt & Đại Trường Kiếm (tốc đánh cố định, mũi kiếm mạnh) · A1 ← S1 Quét Ngang · A2 ← S2 Bổ Dọc · B1 ← S3 Địa Chấn · B2 ← chiêu phụ Cán Kiếm (đẩy địch vào đúng điểm ngọt) · C1 ← S4 Khai Thiên Lập Địa · C3 ← nhánh Chém Gãy Thần Binh · A3, B3, C2 ← cây tiến hóa.
- **Khắc chế:** bóng nhanh sát thân (đánh vào vùng cán, ×0.5); Neo Sắt (chống Đánh Văng). Gideon khắc chế mọi tướng có vũ khí quay khi chọn C3.

---

## 5. PERCY — Thợ săn nỏ *(bắn xa)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thợ săn nỏ | Dồn dập, neo trận địa | 3 | 90 | 1.15 | 1 | 0.8 | 0.85 | `#9ad06a` / `#2a3e12` |

**Nội tại — Dồn Dập**
- Bắn nỏ tự ngắm mỗi 0.8s, ×0.5 Dame.
- Mỗi phát trúng: +10% sát thương (tối đa +80%); 2.5s không trúng thì mất hết.

**Nội tại — Trận Địa**
- Cứ 4 lần chạm tường: **neo đứng yên 3s**. Bóng dừng nảy, bị đẩy yếu đi 50%, bắn nhanh gấp 4 (mỗi 0.2s).
- Đây là lúc Percy mạnh nhất, cũng là lúc dễ bị húc nhất.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Liên Châu** — mỗi phát bắn 3 mũi tỏa quạt, 2 mũi phụ 60% | **Mũi Xuyên** — mũi nỏ xuyên qua bóng địch, trúng cả vật thể phía sau | **Đạp Văng** — chạm địch: đạp văng 400 (tính là "đẩy" cho Đập Tường) |
| **B** | **Móc & Đạp** — cứ 3 lần bị chạm: bắn móc kéo địch sát vào, rồi đạp văng 500, choáng 0.5s | **Lướt Chiến Thuật** — cứ 2 lần bị chạm khi đang neo: lướt 200, **vẫn giữ trận địa** | **Trận Địa Rộng** — neo 4.5s thay 3s |
| **C** | **Mưa Nỏ** — mỗi 12s: 2s mưa tên rơi quanh địch, mỗi 0.1s một mũi ×0.3 | **Thợ Săn Kiên Nhẫn** — sau 6s: Dồn Dập không bao giờ mất | **Bẫy Kẹp** — mỗi 8s đặt 1 bẫy (vật thể cắm) trên đường bay của địch; địch đạp phải bị trói 1s |

**P:** `dmg:1.8, shotT:.8, shotX:.5, stack:.1, stackMax:.8, stackLose:2.5, fortN:4, fortT:3, fortPush:.5, fortRate:4, fanN:3, fanSide:.6, kick:400, hookN:3, hookKick:500, hookStun:.5, rollN:2, rollD:200, fortT2:4.5, rainT:12, rainDur:2, rainTick:.1, rainX:.3, patientT:6, trapT:8, trapRoot:1`

- **Nguồn:** nội tại ← Dồn Dập + S1 Trận Địa Nỏ (đứng yên tự bắn) · A1 ← S4 Liên Châu · B1 ← S2 Móc & Đạp · B2 ← S3 Lướt Chiến Thuật (dời trận địa) · A2, A3, B3, C1, C2, C3 ← cây tiến hóa và mới.
- **Khắc chế:** bóng húc lao vào lúc Percy neo (Koda, Rinne, Borg); Nam Châm hút Percy ra khỏi chỗ neo.

---

## 6. DR. VECTOR — Laser tức thời *(bắn xa xuyên)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Nhà khoa học laser | Tia tức thời xuyên thẳng hàng | 3 | 90 | 1.0 | 1 | 0.8 | 0.9 | `#ff4a8a` / `#2a0a1e` |

**Nội tại — Laser Gun** *(tia tức thời, mục 1)*
- Bắn tia laser thẳng tới địch, ×0.7 Dame, **xuyên** mọi bóng và vật thể trên đường; bóng phía sau nhận 65%.
- Ổ 8 phát, mỗi 0.5s một phát, hết ổ nạp 2s.
- 25% chí mạng ×1.75 (dùng `sim.rnd()`).

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Tái Kích** — mỗi lần chạm tường nạp 1 phát và phát kế +35% | **Laser Gấp Khúc** — tia nảy tường 1 lần (gấp khúc một góc) | **Hội Tụ** — bắn liên tiếp cùng một mục tiêu, mỗi phát +6% (tối đa +30%) |
| **B** | **Bom Từ Tính** — cứ 3 lần chạm tường ném bom: nổ bán kính 120, choáng 0.8s, **Vết Nứt** 3s, để lại vực từ 3s; bóng trong vực bị **Từ Hóa** hút về tâm | **Radar Quét** — cứ 2 lần bị chạm: giáp 10 trong 3s; bóng giả và ảo ảnh của địch bị lộ và đứng yên 2s | **Ổ Mở Rộng** — ổ 12 phát |
| **C** | **Pháo Laser Hư Không** — mỗi 14s: ghim 0.6s (cảnh báo một đường rộng 70 xuyên sân), rồi bắn ×6 Dame, xuyên mọi vật thể, **xóa khiên và Bùa Chắn** | **Tính Toán Tuyệt Đối** — sau 6s: chí mạng 50% | **Vệt Nóng** — tia laser để lại vệt nóng 1.5s trên đường bắn; bóng địch chạm vệt nhận ×0.1 Dame mỗi 0.25s *(dùng hệ tia nối)* |

**P:** `dmg:2.3, beamX:.7, behind:.65, mag:8, rate:.5, reload:2, crit:.25, critX:1.75, reArm:.35, bounceN:1, focus:.06, focusMax:.3, bombN:3, bombR:120, bombStun:.8, crackT:3, vortexT:3, radarN:2, radarSh:10, radarT:3, revealT:2, mag2:12, cannonT:14, cannonLock:.6, cannonW:70, cannonX:6, calcT:6, crit2:.5, trailT:1.5, trailX:.1, trailTick:.25`

- **Nguồn:** nội tại ← Laser Gun (tia tức thời xuyên, ổ 8 viên, chí mạng sẵn) · A1 ← S1 Nạp Năng Lượng Tái Kích · B1 ← S3 Bom Từ Tính Khóa Trọng Lực · B2 ← S2 Radar Quét Tọa Độ (lộ và đóng băng ảo ảnh) · C1 ← S4 Pháo Laser Quét Hư Không · A2, A3, B3, C2, C3 ← cây tiến hóa.
- **Khắc chế:** khiên Valerius và quạt Thuận của Phong chặn tia; Kip dịch chuyển tránh đường cảnh báo. Vector khắc chế Alice, Mirage (B2 lộ bóng giả; tia xuyên bóng giả trúng luôn bóng thật).

---

## 7. RAVEN — Sát thủ và quạ *(bắn tỉa · đồng hành)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Sát thủ và quạ | Tỉa càng xa càng mạnh, quạ đánh dấu | 3 | 85 | 1.0 | 1 | 0.8 | 0.85 | `#5a6a8a` / `#0e121e` |

**Nội tại — Súng Tỉa**
- Mỗi 2.2s bắn một phát tỉa tự ngắm, ×1.4 Dame.
- **Càng xa càng mạnh:** cách địch trên 400 thì +50%.

**Nội tại — Quạ Oca**
- Một bóng đồng hành nhỏ bay tự do (không bị lực hút về địch), luôn lượn quanh địch. 15 máu, chết thì hồi sau 8s.
- Cứ 3s Oca **đánh dấu** địch: phát tỉa kế lên mục tiêu bị đánh dấu xuyên khiên và gương, ×1.3.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Súng Trường** — thêm loạt 3 viên ngắn mỗi 1s, mỗi viên ×0.25, chỉ bắn khi địch gần dưới 250 | **Đạn Xuyên Phá** — phát tỉa xuyên mọi bóng và vật thể | **Ngắm Chuẩn** — 2s không bị chạm: phát tỉa kế chí mạng ×2 |
| **B** | **Bom Khói** — cứ 2 lần bị chạm: thả khói bán kính 130 trong 2.5s; Raven trong khói không bị đạn trúng, địch trong khói bị **Mù** | **Lăn Lùi** — cứ 3 lần bị chạm: lăn ra xa 220 và bắn ngay một phát tỉa | **Quạ Săn Mồi** — Oca mổ địch ×0.3 mỗi 0.5s |
| **C** | **Màn Đêm** — mỗi 14s: 4s sân tối; Raven tàng hình (bắn thì lộ 0.6s), đạn tự ngắm của địch bị **Mù**, phát tỉa +30% | **Đàn Quạ** — 2 con Oca | **Thợ Săn Kiên Nhẫn** — sau 6s: mỗi phát tỉa trúng hồi 3 máu |

**P:** `dmg:2.6, snipeT:2.2, snipeX:1.4, farD:400, farX:.5, ocaHp:15, ocaBack:8, markT:3, markX:1.3, rifleT:1, rifleN:3, rifleX:.25, rifleR:250, aimT:2, aimX:2, smokeN:2, smokeR:130, smokeT:2.5, rollN:3, rollD:220, peckX:.3, peckT:.5, nightT:14, nightDur:4, nightPeek:.6, nightX:.3, ocaN2:2, patientT:6, patientHeal:3`

- **Nguồn:** nội tại ← Sát Thủ Chuyên Nghiệp (súng trường, súng tỉa, càng xa càng mạnh) + S2 Quạ Cơ Giới Oca · A2 ← S1 Bắn Tỉa Xuyên Phá · B1 ← S3 Kỹ Thuật Ẩn Nấp · C1 ← S4 Màn Đêm Vĩnh Cửu · A1, A3, B2, B3, C2, C3 ← cây tiến hóa.
- **Khắc chế:** bóng húc nhanh dí sát (tỉa mạnh ở xa, yếu ở gần); Kính Thật (đánh Oca ×2); Áo Choàng Gió.

---

## 8. Thứ tự dựng
| Bước | Tướng | Hệ mới cần |
|---|---|---|
| 1 | **Percy** | Neo đứng yên (gần như có sẵn) |
| 2 | **Death** | Điểm ngọt vũ khí quay (mục 1), móc kéo |
| 3 | **Gideon** | Dùng lại điểm ngọt + Đánh Văng |
| 4 | **Raven** | Bóng đồng hành tự do (Oca) |
| 5 | **Dr. Vector** | Tia tức thời (mục 1) |
| 6 | **Victoria** | Bóng đồng hành ×3, 3 thế; phức tạp nhất |

Mỗi tướng xong: thêm vào `HEROES` ở `server.py`, vẽ mặt trong `art.js`, chạy `bal()`.
