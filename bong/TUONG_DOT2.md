# BG — TƯỚNG ĐỢT 2 (thiết kế)

> Thứ tự làm: **Roxie → Alice → Lyra → Borg → Aria → Zero.**
> Viết theo **thang số đang chạy** trong `js/heroes.js` của BG (máu 80–140, Dame gốc 1.6–3.4, sân 640, bóng chuẩn bán kính 54), không theo bản mẫu cũ.
> Mọi con số là điểm xuất phát. Người code chạy `bal()` rồi chỉnh, như đã làm với 6 tướng đầu.
> Mỗi tướng kèm bảng **P** (tên khóa gợi ý) để đưa thẳng vào `heroes.js`: mô tả lấy số từ P, nên chữ và luật luôn khớp.

---

## 0. Ý tưởng thể loại đã dùng
Không mở được video từ phiên này (mạng chặn YouTube / Wikipedia). Các ý dưới đây là kiểu cơ chế quen thuộc của thể loại đấu bóng và bóng nảy, đã đổi cho hợp tướng của BG:

| Ý tưởng thể loại | Dùng cho |
|---|---|
| Bóng mạnh dần mỗi lần trúng (vũ khí dài ra, quay nhanh hơn, thêm đạn) | Borg B3, Zero A1 |
| Bóng tự nhân bản / bóng giả | Alice |
| Đạn **nảy tường** (ricochet) | Zero A2 |
| Vật thể nhặt trên sân → xây công trình | Roxie (dùng lại hệ hoa của Florian) |
| Hai bóng nối dây (tether), dây cũng gây sát thương | Aria & Oktava |
| Vùng đẩy, đập tường gây thêm sát thương | Lyra, Borg |
| Băng đạn + nạp đạn, nạp bằng cách nảy tường | Zero |

## 1. Vì sao thứ tự này
| # | Tướng | Vai trò mới cho đội hình | Hệ thống mới phải dựng |
|---|---|---|---|
| 1 | Roxie | Xây công trình: ụ pháo đứng yên trên sân | Vật thể nhặt được (dùng lại `flowers`), **ụ pháo** (đơn vị đứng yên có máu, tự bắn) |
| 2 | Alice | Đánh lừa: bóng giả nảy cùng, vỡ thì nổ | **Bóng giả** (đơn vị có máu, không gây sát thương, tự nảy), đánh từ phía sau |
| 3 | Lyra | Khống chế: làm chậm, trói, đẩy vào tường | **Đập tường** (bị đẩy rồi chạm tường trong 0.6s thì nhận thêm sát thương), vùng làm chậm |
| 4 | Borg | Đấu sĩ: càng ít máu càng đau, nhốt địch | **Vòng tường** quanh hai bóng (tường tròn tạm thời) |
| 5 | Aria | Hai bóng một tướng | **Bóng đồng hành** nối dây, 3 nốt nhạc theo sự kiện |
| 6 | Zero | Xạ thủ chính xác | Băng đạn, **đạn nảy tường** |

Roxie và Alice đi trước vì hai hệ "ụ pháo" và "bóng giả" dùng lại được cho tướng sau (lính của Victoria, phân thân của Mirage, Oktava của Aria).

---

## 2. ROXIE & T-ZERO — Thợ máy bánh răng
> **Đã làm lại ở `ROXIE.md`:** T-Zero là bóng riêng và là lớp giáp của Roxie. Phần dưới là bản cũ, giữ để tham khảo.

| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thợ máy bánh răng | Nhặt bánh răng, dựng ụ pháo | 3 | 95 | 1.0 | 1 | 1 | 0.95 | `#ffb347` / `#8a4b12` |

**Nội tại — Bánh Răng & Ụ Pháo**
- Mỗi **3.5s** một bánh răng rơi ở chỗ ngẫu nhiên trên sân (tối đa 4 cái nằm chờ). Roxie chạm vào là nhặt. Bóng địch đi qua thì đá văng nó đi.
- Mỗi bánh răng đang giữ: +3% tốc (tối đa 4 cái = +12%).
- Đủ **3 bánh răng**: tự tiêu 3 cái, dựng **Ụ Pháo** ngay tại chỗ.
  - Ụ đứng yên, 20 máu, sống 10s, tối đa 1 ụ.
  - Ụ tự bắn vào địch mỗi 1.2s, mỗi viên **0.7 × Dame**.
  - Bóng địch va vào ụ thì nảy ra như va tường và gây Dame lên ụ.
- Chạm địch trực tiếp chỉ gây 70% Dame: Roxie đánh bằng công trình.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Nam Châm** — bánh răng trong 180 bị hút về Roxie | **Pháo Kích** — mỗi lần chạm tường bắn 1 viên pháo vào địch, ×0.8 Dame | **Khai Tâm** — chạm địch khi đang có ụ: ụ nổ ×3 Dame quanh nó (bán kính 140), hoàn 2 bánh răng |
| **B** | **Bất Ngờ Chưa** — cứ 2 lần bị chạm: lộn ra sau 120 và nổ choáng 0.6s ở chỗ cũ (dùng được cả khi đang bị choáng) | **Ụ Đôi** — giữ tối đa 2 ụ; ụ thứ hai chỉ cần 2 bánh răng | **Dây Chuyền** — cứ 4 bánh răng nhặt được: bánh răng kế tiếp rơi ngay dưới chân Roxie |
| **C** | **Thiết Vệ T-Zero** — sau 15s (hoặc khi đã nhặt 8 bánh răng): cưỡi T-Zero 10s — to ×1.5, khiên 40, độ bật ×2, chạm địch ×2 Dame và đẩy văng. Hết giờ T-Zero tự hủy, nổ ×4 Dame | **Sản Xuất Hàng Loạt** — sau 5s: bánh răng rơi nhanh gấp đôi | **Sửa Chữa** — mỗi 3s, mỗi ụ còn sống hồi cho Roxie 1.5 máu |

**P gợi ý:** `dmg:1.9, touch:.7, gearT:3.5, gearMax:4, gearSpd:.03, need:3, turHp:20, turLife:10, turT:1.2, tur:.7, mag:180, shell:.8, det:3, detR:140, flipD:120, flipStun:.6, zeroT:15, zeroGears:8, zeroLife:10, zeroSh:40, zeroHit:2, zeroBoom:4, fastT:5, fixT:3, fix:1.5`

- **Nguồn:** nội tại ← nội tại Bánh Răng & S1 Ụ Pháo · A2 ← S1 dạng bắn · A3 ← S2 Khai Tâm · B1 ← S3 Bất Ngờ Chưa · C1 ← S4 Thiết Vệ T-Zero + phụ Tự Hủy.
- **Ghi chú:** bánh răng dùng chung hệ với hoa của Florian (vật thể có chủ, có `on`), chỉ khác hành vi khi nhặt. Khắc chế Roxie: bóng nhanh dí sát khiến Roxie không kịp đi nhặt (Koda, Florian). Ụ pháo phải hiện rõ máu để người xem hiểu vì sao nó vỡ.

---

## 3. ALICE — Ảo thuật gia
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Ảo thuật gia | Bóng giả nổ, đâm sau lưng | 3 | 85 | 1.15 | 1 | 0.9 | 0.9 | `#d070ff` / `#5a1f8a` |

**Nội tại — Náo Nhiệt & Bị Lừa Rồi Nha!**
- Mỗi **6s** sinh 1 **bóng giả** ngay cạnh Alice (tối đa 2).
  - Bóng giả trông y hệt Alice, 20 máu, tự nảy, có hút về địch như bóng thật, **không gây sát thương**.
  - Bị phá: **nổ** ×1.5 Dame quanh bán kính 120.
- **Náo Nhiệt** 0–100: +8 mỗi lần Alice gây sát thương, +25 mỗi khi bóng giả nổ. Các tiến hóa tiêu Náo Nhiệt để cường hóa.
- **Đâm sau lưng:** Alice chạm địch khi địch đang bay ra xa Alice (`dot(vận tốc địch, hướng Alice→địch) > 0`) thì ×1.5 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Phi Dao** — mỗi lần chạm tường phóng 1 dao vào địch, ×0.8 Dame. Đủ 20 Náo Nhiệt: tiêu 20, tỏa 6 dao quanh 360° | **Lướt Đâm** — đâm sau lưng ×2.5 thay vì ×1.5 và choáng 0.6s | **Ảo Ảnh Chân Thực** — bóng giả gây 40% Dame khi va |
| **B** | **Hoán Đổi** — cứ 3 lần bị chạm: đổi chỗ với bóng giả xa địch nhất, miễn sát thương 0.8s | **Đàn Ảo Ảnh** — cứ 2 bóng giả bị phá: sinh ngay 2 bóng giả mới | **Bẫy Hoa Lửa** — bóng giả nổ rộng hơn 50% và choáng 0.5s |
| **C** | **Hộp Ảo Thuật** — mỗi 12s: Alice vào hộp 1.5s (đứng yên, chặn mọi sát thương). Bị chạm trong hộp: đổi chỗ với kẻ chạm, trả ×2 sát thương đã chặn và choáng 1s. Không ai chạm: hiện ra sau lưng địch, ×3 Dame, choáng 1.2s | **Vạn Biến** — sau 8s: Náo Nhiệt đầy, bóng giả tự phóng Phi Dao như Alice | **Sân Khấu Cuối Cùng** — lần đầu vỡ: miễn sát thương 1.5s, hồi 25% máu, sinh 3 bóng giả |

**P gợi ý:** `dmg:2.4, decoyT:6, decoyMax:2, decoyHp:20, pop:1.5, popR:120, hype:8, hypeP:25, back:1.5, knife:.8, fanCost:20, fanN:6, back2:2.5, backStun:.6, real:.4, swapN:3, swapSafe:.8, popR2:1.5, popStun:.5, boxT:12, boxDur:1.5, boxBack:2, boxHit:3, boxStun:1.2, wildT:8, lastHeal:.25, lastN:3`

- **Nguồn:** nội tại ← Náo Nhiệt + Bị Lừa Rồi Nha! + S3 Ảo Ảnh · A1 ← S1 Phi Dao · A2 ← S2 Lướt Đâm · B1 ← chiêu phụ Tẩu Thoát · C1 ← S4 biến thể Mạo Hiểm · C2 ← S4 biến thể Vạn Biến · C3 ← nội tại Thoát Hiểm · A3, B2, B3 ← cây tiến hóa.
- **Ghi chú:** bóng giả làm **tất cả** đạn tự ngắm và lực hút của địch chọn nhầm mục tiêu (`near()` phải tính cả bóng giả). Đó chính là điểm mạnh của Alice. Bóng giả cần một chi tiết nhỏ để người xem tinh mắt phân biệt được (ví dụ viền mờ hơn một chút).

---

## 4. LYRA — Thủy triều
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thủy triều | Làm chậm, trói, đẩy vào tường | 3 | 95 | 1.0 | 1 | 1.2 | 0.95 | `#4ab8e8` / `#155a85` |

**Nội tại — Thủy Triều & Đập Tường**
- Mỗi lần chạm tường bắn 1 **bong bóng** (đạn chậm, tốc 380) vào địch: Dame + làm chậm 25% trong 1s.
- Bong bóng trúng địch **đang bị chậm**: +1 tầng Thủy Triều. Đủ 3 tầng: **trói 0.7s** (mỗi mục tiêu 1 lần mỗi 5s).
- **Đập Tường:** bóng địch bị Lyra đẩy (chạm, sóng, bong bóng) mà chạm tường trong 0.6s sau đó thì nhận thêm **×1.5 Dame**.
- Chạm địch trực tiếp gây 60% Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Bong Bóng Đuổi** — bong bóng tự đuổi mục tiêu | **Bong Bóng Lớn** — bong bóng to gấp rưỡi, nổ lan bán kính 110, chậm 40% | **Vũng Nước** — mỗi lần chạm địch để lại vũng nước 3s tại chỗ, làm chậm 30% |
| **B** | **Sóng Dâng** — cứ 3 lần chạm tường: sóng quét ngang sân, đẩy địch 700 về phía tường xa Lyra; đập tường thì choáng 0.8s | **Dòng Chảy** — cứ 2 lần bị chạm: khiên 12 trong 3s, +30% tốc 2s, hồi 20% máu đã mất | **Thủy Lao** — cứ 3 bong bóng trúng: bong bóng kế tiếp choáng 1s |
| **C** | **Đại Hồng Thủy** — mỗi 10s: cảnh báo 0.8s trên đầu địch rồi cột nước rơi xuống, ×5 Dame, choáng 0.8s, để lại vực xoáy 3s hút địch vào tâm | **Triều Cường** — sau 5s: mọi hiệu ứng chậm của Lyra mạnh thêm 20%, Lyra nhanh hơn 25% | **Giáp Bong Bóng** — mỗi 6s nhận giáp 12; giáp vỡ thì đẩy địch xung quanh ra 500 |

**P gợi ý:** `dmg:2.0, touch:.6, bub:380, slow:.25, tide:3, root:.7, rootCd:5, wallT:.6, wallX:1.5, bigR:110, slow2:.4, pool:3, poolS:.3, waveN:3, wave:700, waveStun:.8, flowSh:12, flowHeal:.2, lanceN:3, lanceStun:1, floodT:10, flood:5, floodStun:.8, vortex:3, tideT:5, tideX:.2, bubT:6, bubSh:12, bubPush:500`

- **Nguồn:** nội tại ← nội tại Thủy Triều + S1 Bong Bóng · B1 ← S2 Sóng Dâng · B2 ← S3 Dòng Chảy · C1 ← S4 Đại Hồng Thủy · "Đập Tường" mới, lấy từ tinh thần Sóng Dâng đẩy lùi · A1, A2, A3, B3, C2, C3 ← cây tiến hóa và thể loại.
- **Ghi chú:** "Đập Tường" là hệ dùng chung: Borg, Theron, Valerius về sau cũng dùng. Nên đánh dấu bóng "vừa bị đẩy bởi X" trong 0.6s. Lyra yếu trước bóng to nặng không bị đẩy (Valerius với Trụ Vững).

---

## 5. BORG — Nắm đấm huyết chiến
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Nắm đấm huyết chiến | Càng ít máu càng đau | 3 | 130 | 0.95 | 1 | 1.4 | 1.15 | `#ff7a4a` / `#8a2e12` |

**Nội tại — Huyết Chiến & Đấm Móc**
- Mọi sát thương × `(1 + 0.5 × nộ)`, với `nộ = clamp((1 − máu/máu_tối_đa) / 0.7, 0, 1)`: đầy máu ×1, từ 30% máu trở xuống ×1.5.
- Cứ lần chạm địch thứ 3: **Đấm Móc** — choáng 0.35s và đẩy văng 500. Đẩy văng này tính là "đẩy" cho Đập Tường (×1.5 nếu địch chạm tường ngay sau).

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Chộp & Quật** — chạm địch: nắm và ném ngược ra sau lưng Borg (đẩy 650); địch đập tường thì choáng 0.6s. Hồi 4s | **Móc Nhanh** — Đấm Móc mỗi lần chạm thứ 2 | **Cú Đấm Nhiệt** — dưới 50% máu, chạm địch thiêu 1 máu/giây trong 3s |
| **B** | **Gồng Mình** — cứ 3 lần bị chạm: 1.5s giảm 50% sát thương và không bị đẩy; cú chạm kế cộng 50% lượng đã gồng đỡ (**Trả Đòn**) | **Húc Tường** — cứ 2 lần chạm tường: lao tốc ×2 thẳng vào địch, cú chạm đó ×2 Dame | **Nổi Điên** — cứ 4 lần chạm địch: +12% tốc trong cả vòng (cộng dồn) |
| **C** | **Đấu Trường La Mã** — mỗi 12s: dựng **vòng tường tròn** bán kính 170 quanh cả hai bóng trong 4s. Cả hai bị nhốt, nảy bên trong; Borg giảm 25% sát thương nhận | **Khát Máu** — sau 5s: hút máu 20% sát thương gây ra | **Bất Khuất** — lần đầu dưới 20% máu: 3s hồi 3 máu/giây và tốc ×1.4 |

**P gợi ý:** `dmg:2.6, rage:.5, rageAt:.7, hookN:3, hookStun:.35, hookPush:500, grab:650, grabStun:.6, grabCd:4, hook2:2, heatAt:.5, heat:1, heatT:3, guardN:3, guardT:1.5, guard:.5, ret:.5, rushN:2, rush:2, madN:4, mad:.12, arenaT:12, arenaR:170, arenaDur:4, arenaRed:.25, leechT:5, leech:.2, lastAt:.2, lastT:3, lastHeal:3, lastSpd:1.4`

- **Nguồn:** nội tại ← Huyết Chiến + Đấm Móc · A1 ← S1 Chộp & Quật · B1 ← S3 Gồng Mình + S2 Trả Đòn · C1 ← S4 Đấu Trường La Mã · A2, A3 ← cây tiến hóa (Móc Nhanh, Cú Đấm Nhiệt Lượng) · B3 "Nổi Điên" ← thể loại (mạnh dần mỗi lần trúng) · B2, C2, C3 ← mới.
- **Ghi chú:** vòng tường tròn là bản tròn của tường lửa (`fw`) đang có. Trong vòng, Borg luôn ở gần địch nên Đấm Móc ra liên tục. Đây là khoảnh khắc "cao trào" dễ quay clip. Khắc chế: Alice hoán đổi ra ngoài vòng, Ignatius dịch chuyển (cho phép dịch chuyển thoát vòng).

---

## 6. ARIA & OKTAVA — Bóng đôi
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Bóng đôi | Hai bóng nối dây, nốt nhạc | 3 | Aria 80 · Oktava 36 | 1.0 / 0.85 | 1 | 0.8 / 1.6 | 0.8 / 1.25 | `#ff9ad5` / `#3b2a6b` |

**Nội tại — Oktava & Bản Nhạc**
- Aria vào sân cùng **Oktava**: bóng to, cùng đội, có máu riêng.
  - Hai bóng nối bằng **dây âm** dài tối đa 220; quá dài thì dây kéo hai bóng lại gần nhau.
  - Oktava vỡ thì hồi lại sau 12s.
  - **Chỉ Aria vỡ mới thua.**
  - Aria Dame 1.6, Oktava Dame 2.6.
- **3 nốt theo sự kiện:**
  - Aria **chạm tường** → nốt Đỏ.
  - **Oktava chạm địch** → nốt Xanh.
  - **Aria bị chạm** → nốt Vàng.
- Đủ 3 nốt = **1 Bản Nhạc**, cường hóa theo màu có nhiều nốt nhất:
  - **Đỏ:** Oktava nhảy dậm lên địch, ×2 Dame, đẩy 500.
  - **Xanh:** cả hai +30% tốc 2s, xóa chậm và trói.
  - **Vàng:** Oktava lao về Aria, choáng 0.75s mọi địch trên đường; Aria nhận khiên 10.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Nhịp Đồng Vọng** — nốt đầu tiên của mỗi Bản Nhạc tính 2 lần | **Oktava Khổng Lồ** — Oktava to ×1.3, máu ×1.5 | **Dây Âm** — địch chạm vào dây giữa hai bóng nhận 1 sát thương (mỗi 0.5s) |
| **B** | **Gắn Kết** — cứ 3 lần Aria bị chạm: Aria nhập vào Oktava 4s, mọi sát thương lên Aria do Oktava chịu | **Khúc Khải Hoàn** — cứ 2 Bản Nhạc: Oktava hồi 10 máu (hồi sinh ngay nếu đang vỡ) | **Sóng Phản Xạ** — Bản Nhạc Đỏ đẩy ngược mọi đạn địch quanh Oktava |
| **C** | **Giao Hưởng Tử Thần** — mỗi lần đủ 3 Bản Nhạc: sóng âm mê hoặc địch 1.2s (địch bị kéo về phía Oktava), Oktava bất tử 4s và ×2 Dame | **Âm Vang Tái Sinh** — Oktava hồi sinh sau 6s thay vì 12s | **Hòa Âm** — mỗi 4s cả hai bóng hồi 1.5 máu |

**P gợi ý:** `dmg:1.6, okDmg:2.6, okHp:.45, okSize:1.25, okSpd:.85, okKnock:1.6, tether:220, okBack:12, red:2, redPush:500, blueSpd:.3, blueT:2, gold:.75, goldSh:10, echo:2, big:1.3, bigHp:1.5, rope:1, ropeT:.5, rideN:3, rideT:4, healN:2, heal:10, symN:3, charm:1.2, immT:4, immX:2, okBack2:6, harmT:4, harm:1.5`

- **Nguồn:** nội tại ← nội tại Oktava + 3 nốt S1/S2/S3 · B1 ← chiêu phụ Gắn Kết · C1 ← S4 Giao Hưởng Tử Thần · A1, A2, B2, B3, C2, C3 ← cây tiến hóa · A3 "Dây Âm" ← thể loại (bóng nối dây).
- **Ghi chú cân bằng (quan trọng):** trong 1v1, Aria có **hai thân** nên dễ quá mạnh. Đề xuất: tổng máu Aria + Oktava ≈ 116, thấp hơn Valerius; Oktava không được hút về địch (chỉ đi theo dây). Chạy `bal()` riêng cho Aria trước khi mở.
- **Ghi chú hệ thống:** Oktava là "bóng đồng hành" có máu và va chạm thật. Hệ này dùng lại cho lính của Victoria và phân thân của Mirage.

---

## 7. ZERO — Xạ thủ băng đạn
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Xạ thủ băng đạn | Bắn chính xác, nạp bằng nảy tường | 3 | 90 | 1.05 | 1 | 0.8 | 0.85 | `#9ad0ff` / `#24486b` |

**Nội tại — Vũ Trang Hiện Đại**
- Súng gắn trên bóng, **luôn tự ngắm** địch (khác Elara: Zero chính xác nhưng nhịp đều, Elara phụ thuộc vòng quay).
- Băng **6 viên**: bắn mỗi 0.35s, mỗi viên **0.55 × Dame**. Hết đạn thì nạp 1.8s.
- **Mỗi lần chạm tường nạp ngay 1 viên.** Đây là bản sắc: Zero muốn nảy tường nhiều.
- Chạm địch trực tiếp gây 50% Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Khóa Mục Tiêu** — mỗi viên trúng cùng một địch: +5% sát thương lên nó (tối đa +50%, mất khi nạp đạn) | **Đạn Nảy** — đạn nảy 1 lần khi chạm tường (giữ nguyên sát thương) | **Đạn Nổ** — đạn nổ lan bán kính 90, phần lan 50% |
| **B** | **Xả Băng** — cứ 3 lần chạm tường: xả hết băng liên thanh, nhanh gấp 3 | **Nhảy Lùi** — cứ 2 lần bị chạm: bật lùi, giảm 25% sát thương 1s, nạp đầy băng | **Viên Thứ Sáu** — viên cuối mỗi băng ×3 Dame và choáng 0.5s |
| **C** | **Băng Đạn Nổ** — mỗi 12s: 5s bắn nhanh hơn 30%, mọi viên nổ lan | **Băng Mở Rộng** — sau 5s: băng 10 viên | **Ngắm Bắn** — 2s không bị chạm: viên kế chí mạng ×2.5 |

**P gợi ý:** `dmg:2.2, touch:.5, mag:6, rate:.35, shot:.55, reload:1.8, lock:.05, lockMax:.5, ric:1, boomR:90, boom:.5, dumpN:3, dump:3, hopN:2, hopRed:.25, lastX:3, lastStun:.5, burstT:12, burstDur:5, burstRate:.3, bigMagT:5, bigMag:10, aimT:2, crit:2.5`

- **Nguồn:** nội tại ← nội tại Vũ Trang Hiện Đại (băng 9 viên rút còn 6 cho nhịp bóng) · A1 ← S1 Khóa Mục Tiêu · B1 ← S2 Xả Băng · B2 ← S3 Nhảy Lùi · C1 ← S4 Băng Đạn Nổ · A2 "Đạn Nảy" ← thể loại (ricochet) · A3, B3, C2, C3 ← mới.
- **Ghi chú:** Zero là tướng đơn giản nhất đợt này, để cuối là hợp lý: dựng nhanh, dùng để kiểm tra lại cân bằng xạ thủ so với Elara. Khiên của Valerius chặn đạn Zero rất tốt: đó là khắc chế cố ý.

---

## 8. Việc cho người code (tóm tắt)
| Hệ thống mới | Tướng cần | Dựa trên phần đã có |
|---|---|---|
| Ụ pháo (đơn vị đứng yên có máu, tự bắn) | Roxie | `proj`, va chạm như tường |
| Bánh răng (vật thể nhặt được, bị địch đá văng) | Roxie | `flowers` của Florian |
| Bóng giả (máu, nảy, không gây sát thương, bị `near()` chọn) | Alice | `balls` thêm cờ `decoy` |
| Đập Tường (đánh dấu "vừa bị đẩy bởi X" trong 0.6s) | Lyra, Borg | `push()` + `onWall()` |
| Vùng làm chậm / vực xoáy | Lyra | `zones` của Ignatius |
| Vòng tường tròn tạm thời | Borg | `fw` (tường lửa thẳng) đổi sang tròn |
| Bóng đồng hành nối dây (thua khi bóng chính vỡ) | Aria | bóng giả + ràng buộc dây |
| Băng đạn, đạn nảy tường | Zero | `proj` thêm số lần nảy |

Mỗi tướng xong thì thêm vào `HEROES` ở `server.py` và mặt vẽ trong `art.js` (theo README), rồi chạy `bal()`. Mục tiêu tỉ lệ thắng 45–55% với từng tướng cũ.
