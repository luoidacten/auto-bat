# BG — TƯỚNG ĐỢT 3: NỘ · NỘI NĂNG · COMBO · VŨ KHÍ QUAY QUANH

> Bản hướng dẫn thiết kế, không có code. Theo **thang số đang chạy** trong `js/heroes.js` của BG (máu 80–140, Dame gốc 1.6–3.4, sân 640, bán kính bóng chuẩn 54).
> 9 tướng, chia 3 nhóm cơ chế. Mỗi tướng có: chỉ số, vũ khí quay quanh (nếu có), nội tại, tiến hóa A/B/C, bảng **P** để đưa thẳng vào `heroes.js`, nguồn chiêu bản cũ, ghi chú khắc chế.
> Mọi con số là điểm xuất phát; người code chạy `bal()` rồi chỉnh. Mục tiêu tỉ lệ thắng 45–55% với từng tướng cũ.

| Nhóm | Tướng | Vũ khí quay quanh |
|---|---|---|
| **Nộ** — tích khi giao tranh, đầy thì bùng nổ | Boran · Wukong · Ariston | 2 rìu · gậy hai đầu · đại đao |
| **Nội Năng** — tự hồi, tiêu để kích hoạt | Tsukiyo · Kazuki · Kip | vòng phi tiêu · song kiếm hai tốc độ · không có (dịch chuyển) |
| **Combo** — chuỗi sự kiện ra đòn đặc biệt | Ryoma · Bạch Diệp · Joker | không có (kiếm khí) · vòng phi kiếm mọc thêm · tay bài 3 lá |

---

## 1. Ba hệ thống dùng chung (dựng trước khi làm tướng)

### 1.1. Vũ khí quay quanh (Orbit)
Valerius đã có kiếm quay; ở đây tổng quát thành một hệ để 7 tướng dùng chung.

| Thông số | Nghĩa |
|---|---|
| `n` | Số vũ khí, chia đều quanh bóng |
| `len` | Chiều dài tính từ mép bóng ra ngoài |
| `turn` | Số giây cho một vòng quay (nhỏ = nhanh) |
| `hit` | Hệ số sát thương mỗi lần trúng (× Dame) |
| `cd` | Mỗi vũ khí trúng cùng một bóng tối đa 1 lần mỗi `cd` giây (mặc định 0.5) |
| `block` | Có chặn đạn không: không / đạn nhỏ / mọi đạn |
| `two` | Thanh hai đầu (gậy) thay vì một lưỡi từ tâm ra |

**Luật va chạm vũ khí**
- Vũ khí chạm bóng địch: tính như đoạn thẳng từ mép bóng ra ngoài (giống kiếm Valerius đang làm, hàm `segD`).
- **Vũ khí chạm vũ khí địch (gạt):** cả hai **đảo chiều quay**, tóe tia lửa, không ai mất máu. Đây là khoảnh khắc đẹp nhất của thể loại, người xem rất thích.
- **Mạnh dần mỗi lần trúng:** tiến hóa có thể cho vũ khí dài thêm hoặc quay nhanh thêm sau mỗi cú trúng, có giới hạn. Tôi dùng ý này cho Wukong A2 và Bạch Diệp.
- Trang bị **Giày Gió** không làm vũ khí quay nhanh hơn. Trang bị **Đồng Hồ Cát** vẫn chỉ tác động hàng C.
- Vẽ: vũ khí là hình lớn, rõ hướng; khi đảo chiều có hiệu ứng tia lửa và tiếng "keng".

### 1.2. Nộ (thanh đỏ cam)
- Thang 0–100, bắt đầu trận ở 0.
- Tích theo luật riêng từng tướng (đánh trúng, bị trúng, hoặc cả hai).
- **Tụt 10 mỗi giây** sau 2s không có va chạm nào (cả trúng lẫn bị trúng).
- Có **ngưỡng giữa (50)** và **ngưỡng đầy (100)**. Chạm ngưỡng thì có tiếng và hiệu ứng rõ.
- Khắc chế chung: bóng đánh xa, né va chạm (Elara, Zero, Lyra).

### 1.3. Nội Năng (thanh xanh lam)
- Thang 0–100 (Kip dùng **điểm**, xem tướng Kip), bắt đầu trận **đầy**.
- Tự hồi theo giây. Một số hành động hồi thêm.
- Mỗi tiến hóa có ghi giá Nội Năng: **đủ năng lượng và đúng điều kiện thì tự kích hoạt**, thiếu thì bỏ qua lần đó.
- Hai tiến hóa cùng sẵn sàng một lúc: ưu tiên **C → B → A** (chiêu lớn trước).
- Khắc chế chung: câm lặng (khóa tiêu Nội Năng), tiến hóa "đốt Nội Năng" về sau.

### 1.4. Combo
- Mỗi tướng combo có một **"chuỗi"**, ghi lại các sự kiện gần nhất bằng ký hiệu: **W** = chạm tường, **H** = chạm địch, **G** = bị chạm.
- Chuỗi bị xóa nếu quá **2s** không có sự kiện mới. Riêng Joker không xóa, giữ bài.
- Đủ mẫu thì ra đòn ngay ở sự kiện cuối cùng.
- Giao diện hiện **2–3 ký hiệu gần nhất** cạnh bóng (hoặc lá bài của Joker), để người xem đoán được đòn sắp ra.

---

## 2. BORAN — Song rìu băng *(Nộ)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Song rìu băng | Càng đánh càng điên | 3 | 120 | 1.0 | 1 | 1.2 | 1.05 | `#8ad8ff` / `#1d5a7a` |

**Vũ khí quay quanh:** 2 rìu đối xứng, `len` 60, `turn` 1.6s, `hit` 0.8, chặn đạn: không.

**Nội tại — Huyết Mạch Băng Cổ (Nộ)**
- Rìu hoặc thân trúng địch +8 Nộ; bị chạm +4 Nộ.
- Mỗi 10 Nộ: rìu quay nhanh hơn 6%, bóng nhanh hơn 2%.
- **100 Nộ — Thấu Cốt:** mọi đòn thêm 15% sát thương **chuẩn** (bỏ qua giảm sát thương, khiên, Bùa Chắn) và hút máu 15%.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Rìu Phi Phao** — mỗi lần chạm tường ném 1 rìu bay thẳng vào địch (rìu rời vòng 1.5s rồi bay về): ×1.5 Dame, chậm 40% 1.5s. Cả hai rìu trúng cùng một bóng trong 2s: **choáng 0.8s** | **Lưỡi Rìu Mở Rộng** — rìu dài thêm 50% | **Băng Thể** — mỗi lần rìu trúng làm chậm 15% (cộng dồn 3 lần); đủ 3 lần: trói 0.5s |
| **B** | **Cuồng Phong Băng Trảm** — cứ 3 lần trúng địch: xoay 2s, rìu quay nhanh gấp 3, bóng +15% tốc, miễn chậm | **Xích Kéo** — cứ 2 lần bị chạm: ném rìu xích vào tường xa nhất rồi giật thân bay tới; trúng gì trên đường thì ×1.2 Dame | **Tuyết Lở** — cứ 4 lần chạm tường: nhảy lên 0.5s (miễn sát thương) rồi dậm xuống chỗ địch: ×2 Dame, choáng 0.6s, để băng trơn 3s (địch trong vùng bị đẩy văng gấp đôi) |
| **C** | **Thức Tỉnh Cổ Thần** — sau 8s, khi Nộ ≥ 50: tiêu hết Nộ, hóa dã thú 6s — to ×1.25, miễn choáng và chậm, rìu dài thêm 50%, mọi đòn +40% | **Kiên Cường** — Nộ không tụt; sau 5s luôn có ít nhất 30 Nộ | **Khát Máu** — sau 6s: luôn hút máu 10% (không cần đầy Nộ) |

**P:** `dmg:2.4, axN:2, axLen:60, axTurn:1.6, axHit:.8, rHit:8, rHurt:4, rSpin:.06, rSpd:.02, trueX:.15, leech:.15, throwX:1.5, throwSl:.4, throwT:1.5, twinStun:.8, axLen2:1.5, chill:.15, chillN:3, chillRoot:.5, spinN:3, spinT:2, spinX:3, spinSpd:.15, chainN:2, chainX:1.2, slideN:4, slideX:2, slideStun:.6, ice:3, iceKnock:2, wakeT:8, wakeNeed:50, wakeDur:6, wakeSize:1.25, wakeX:.4, floor:30, floorT:5, leechT:6, leech2:.1`

- **Nguồn:** nội tại ← Nộ Khí + Thấu Cốt · A1 ← S1 Song Rìu Phi Phao · B1 ← S2 Cuồng Phong Băng Trảm · B2 ← S1 dùng lại (giật xích) · B3 ← S3 Tuyết Lở · C1 ← S4 Thức Tỉnh Cổ Thần · A2, A3, C2, C3 ← cây tiến hóa.
- **Ghi chú:** Boran yếu đầu vòng (0 Nộ), mạnh dần. Bóng thả diều (Elara) giữ Boran không đầy Nộ được. Sát thương chuẩn của Thấu Cốt là khắc chế Valerius.

---

## 3. WUKONG — Côn hai đầu *(Nộ)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Côn hai đầu | Tích Côn Thức, hóa đá | 3 | 115 | 1.05 | 1 | 1.1 | 1.0 | `#ffcf4a` / `#9a3b0c` |

**Vũ khí quay quanh:** 1 cây gậy **hai đầu** (`two`), mỗi bên dài 80, `turn` 1.4s, `hit` 0.7 mỗi đầu, **chặn đạn nhỏ** (tên, phi dao, bong bóng; không chặn cầu lửa lớn hay thiên thạch).

**Nội tại — Côn Thức (Nộ)**
- Gậy hoặc thân trúng +6; bị chạm +4; tụt 8/s sau 2s.
- **≥ 50:** tiến hóa kế tiếp được **cường hóa**, tiêu 50.
- **100:** cường hóa tối đa, tiêu 100, và gắn **Khí Ấn** lên địch.
- **Khí Ấn:** tối đa 2, tồn tại 4s. Đủ 2 → **Định Thân**: địch hóa đá 1.2s (đứng hình, nhận thêm 20% sát thương).

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Toàn Phong Côn** — mỗi lần chạm địch: gậy quay nhanh gấp đôi 1s. Cường hóa: hút địch về phía Wukong (lực 300) | **Như Ý Côn** — mỗi lần đầu gậy trúng: gậy dài thêm 6 (tối đa +60, giữ cả vòng) | **Kim Cô** — đầu gậy trúng thì đẩy văng 400 (tính là "đẩy" cho Đập Tường) |
| **B** | **Trực Thích** — cứ 2 lần chạm tường: thúc gậy thẳng theo hướng bay, dài 200, ×1.5 Dame, đẩy 300. Cường hóa: dài gấp đôi, xuyên qua địch | **Kình Thiên Trụ** — cứ 3 lần bị chạm: chống gậy bật lên 0.8s (miễn sát thương), rồi bổ xuống chỗ địch: ×2 Dame, choáng 0.5s. Cường hóa: gắn 1 Khí Ấn | **Thất Thập Nhị Biến** — cứ 4 lần đầu gậy trúng: sinh 1 khỉ con (bóng nhỏ) 4s tự lao vào địch, ×0.5 Dame mỗi lần chạm *(dùng hệ bóng giả của Alice)* |
| **C** | **Đại Thánh Hàng Thế** — mỗi 14s: sóng đẩy 360° (lực 500), 5s không thể cản phá, +30% tốc, mọi tiến hóa tự cường hóa mà không tiêu Côn Thức | **Hỏa Nhãn Kim Tinh** — sau 5s: Côn Thức tích nhanh gấp đôi | **Bất Hoại Kim Thân** — khi Côn Thức ≥ 80: giảm 20% sát thương nhận |

**P:** `dmg:2.3, stLen:80, stTurn:1.4, stHit:.7, cHit:6, cHurt:4, cDecay:8, half:50, full:100, markMax:2, markT:4, stone:1.2, stoneVuln:.2, whirlT:1, pull:300, grow:6, growMax:60, kick:400, thrustN:2, thrustLen:200, thrustX:1.5, thrustPush:300, vaultN:3, vaultT:.8, vaultX:2, vaultStun:.5, cloneN:4, cloneT:4, cloneX:.5, kingT:14, kingPush:500, kingDur:5, kingSpd:.3, eyeT:5, ironAt:80, ironRed:.2`

- **Nguồn:** nội tại ← Côn Thức Vũ + phụ Định Thân Thuật · A1 ← S1 Toàn Phong Côn · B1 ← S2 Trực Thích · B2 ← S3 Kình Thiên Trụ · C1 ← S4 Đại Thánh Hàng Thế · A2 "Như Ý Côn" ← thể loại (vũ khí dài ra mỗi lần trúng) · A3, B3, C2, C3 ← mới, theo hình tượng Tôn Ngộ Không.
- **Ghi chú:** gậy chặn đạn nhỏ nên Wukong khắc chế Elara và Zero. Hóa đá 1.2s là lúc người xem chờ đợi nhất; cần hiệu ứng đá xám phủ lên bóng.

---

## 4. ARISTON — Đại đao thánh *(Nộ phòng thủ)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Đại đao thánh | Càng bị đánh càng nguy hiểm | 3 | 140 | 0.85 | 0.9 | 1.4 | 1.25 | `#ffd27a` / `#6b4a12` |

**Vũ khí quay quanh:** 1 đại đao, `len` 90, `turn` 2.4s (chậm), `hit` 1.3, trúng thì đẩy 300, chặn đạn: không.
**Tốc độ quay cố định:** trang bị và hiệu ứng tăng tốc **không** làm đao quay nhanh hơn; mỗi 10% tốc cộng thêm đổi thành +5% sát thương đao (giữ tinh thần "tốc đánh cố định" bản cũ).

**Nội tại — Đức Tin & Phán Quyết (Nộ)**
- Bị chạm +6 Đức Tin; đòn mất trên 8% máu tối đa thì +12. Đao trúng địch +3.
- Đức Tin không tụt trong 4s đầu sau lần tích cuối, sau đó tụt 10/s.
- Mỗi 20 Đức Tin: +6% sát thương, giảm 4% sát thương nhận.
- **100 Đức Tin — Đại Phán Quyết sẵn sàng** (đao phát sáng). Lần đao trúng kế tiếp: cảnh báo 0.4s rồi **chém trảm** ×3 Dame + sát thương chuẩn bằng 30% máu đã mất của địch. Tiêu hết Đức Tin.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Thiết Trảm** — lưỡi đao bản rộng: vùng trúng rộng thêm 50%, chậm 35% 1s | **Liệt Đao** — đao trúng cùng một bóng lần thứ 2 trong 2s: Ariston nhảy vọt tới dậm, choáng 0.6s | **Đao Nặng** — đao quay chậm hơn 25% nhưng ×1.6 sát thương |
| **B** | **Thế Thủ Thánh Quan** — cứ 3 lần bị chạm: cắm đao 1.5s (đứng yên, giảm 60%, không bị đẩy), mỗi đòn đỡ được +8 Đức Tin; kẻ chạm vào bị dội lại 15% sát thương và chậm 30% | **Lời Nguyện Bất Diệt** — cứ 2 lần bị chạm khi dưới 50% máu: hồi 4 máu/giây trong 3s, không bị ngắt | **Hộ Vệ Thánh Đình** — lần đầu dưới 50% máu: giáp bằng 25% máu tối đa trong 4s |
| **C** | **Phán Quyết Nhân Từ** — sau 8s: Đức Tin tự tăng 3 mỗi giây | **Đức Tin Bất Tận** — Đại Phán Quyết chỉ tiêu 50 Đức Tin | **Thánh Quang Xuyên Giáp** — Đại Phán Quyết xuyên khiên và Bùa Chắn, câm lặng thêm 1.5s |

**P:** `dmg:2.5, bladeLen:90, bladeTurn:2.4, bladeHit:1.3, bladePush:300, spdToDmg:.5, fHurt:6, fBig:12, fBigAt:.08, fHit:3, fHold:4, fDecay:10, perStep:20, stepDmg:.06, stepRed:.04, judgeWarn:.4, judgeX:3, judgeTrue:.3, wideX:1.5, wideSlow:.35, leapStun:.6, heavyTurn:1.25, heavyX:1.6, guardN:3, guardT:1.5, guardRed:.6, guardF:8, guardBack:.15, prayN:2, prayHeal:4, prayT:3, wardAt:.5, ward:.25, wardT:4, autoF:3, autoT:8, judgeCost2:50, judgeSil:1.5`

- **Nguồn:** nội tại ← Đức Tin & Phán Quyết + S4 Đại Phán Quyết + Đại Kiếm Trọng Lực · A1 ← S1 Thiết Trảm · A2 ← S1 dùng lại (Liệt Đao) · B1 ← S2 Thế Thủ Thánh Quan · B2 ← S3 Lời Nguyện Bất Diệt · B3 ← nội tại Hộ Vệ Thánh Đình · A3, C1, C2, C3 ← cây tiến hóa.
- **Ghi chú:** Ariston "mời" địch đánh mình. Bóng húc nhiều lần (Koda, Borg) nạp đầy Đức Tin cho Ariston rất nhanh, nên Ariston là khắc chế của bóng húc. Đao chậm, to, nhìn rõ. Không chọn Đao Nặng thì người xem dễ đoán nhịp.

---

## 5. TSUKIYO — Nhẫn giả ba nhánh *(Nội Năng)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Nhẫn giả ba nhánh | Tiêu Nội Năng cho nhẫn thuật | 3 | 95 | 1.15 | 1 | 0.9 | 0.9 | `#b0a0ff` / `#2a1f5a` |

**Vũ khí quay quanh:** vòng **4 phi tiêu** sát người, `len` 30, `turn` 0.8s, `hit` 0.4.
- Địch ở xa hơn 220: cứ 1.2s ném 1 phi tiêu từ vòng vào địch (×0.6 Dame). Vòng mất 1 phi tiêu, mỗi 1.2s mọc lại 1.
- Địch ở gần: chạm thân **+20% Dame** (song đao).

**Nội tại — Nội Năng & Ba Nhánh**
- Nội Năng 0–100, bắt đầu đầy. Tự hồi 10/giây; phi tiêu hoặc thân trúng +6.
- Mỗi tiến hóa thuộc một trong ba nhánh: 🔮 **Kỹ Thuật** (phép, khống chế), ⚔ **Tất Sát** (dồn sát thương), 🌑 **Ẩn Thân** (né, đánh lừa). Mỗi hàng A / B / C có đủ ba nhánh.
- **Nhẫn Đạo Toàn Giác:** chọn **cả 3 tiến hóa cùng một nhánh** → mọi tiến hóa tốn ít hơn 25% Nội Năng. Đây là phần thưởng cho người chơi theo đuổi một lối.

| | 🔮 Kỹ Thuật | ⚔ Tất Sát | 🌑 Ẩn Thân |
|---|---|---|---|
| **A** | **A1 Hỏa Cầu Chi Thuật** (35 NN) — chạm tường: cầu lửa vào địch, nổ bán kính 110, ×2 Dame, thiêu 1/s trong 3s | **A2 Loạn Vũ Phi Tiêu** (30 NN) — chạm địch: 4s mỗi phi tiêu ném ra tách thêm 2 mũi, vòng phi tiêu quay nhanh gấp đôi | **A3 Ám Khí** (0 NN) — phi tiêu trúng: chậm 20% 1s, hồi thêm 4 NN |
| **B** | **B1 Mộc Độn — Bẫy Trói** (40 NN) — cứ 2 lần bị chạm: lướt lùi 150, đặt bẫy ở chỗ cũ; địch chạm bẫy bị trói 1.2s, ×1.5 Dame | **B2 Tam Trọng Trảm** (45 NN) — cứ 3 lần chạm địch: 3 lần chạm kế tiếp lần lượt chậm 40% → phá 50% khiên → ×2.5 Dame | **B3 Tiên Cảnh Thế Thân** (40 NN) — cứ 3 lần bị chạm: dịch chuyển 250 tới chỗ trống, để lại khúc gỗ nổ khói; đạn tự ngắm của địch mất mục tiêu 1.5s |
| **C** | **C1 Hắc Nguyệt Diệt Thế Cầu** (80 NN) — mỗi 12s: cảnh báo vùng 170 trên địch, 1.2s sau nổ ×5 Dame, choáng 1s, mù 2s (đạn tự ngắm của địch bắn lệch) | **C2 Huyền Ảnh Ám Bộ** (60 NN) — mỗi 10s: 4s +40% tốc, mỗi lần chạm địch ×1.5 và hồi 10 NN | **C3 Yên Mạc Dạ Hành** (50 NN) — sau 5s, mỗi 8s: thả khói 3s bán kính 150; Tsukiyo trong khói không bị đạn trúng |

**P:** `dmg:2.5, sN:4, sLen:30, sTurn:.8, sHit:.4, far:220, throwT:1.2, throwX:.6, near:.2, nnMax:100, nnRegen:10, nnHit:6, path:.25, fireC:35, fireR:110, fireX:2, fireBurn:1, fanC:30, fanT:4, fanN:2, dartSl:.2, dartNN:4, trapC:40, trapN:2, trapBack:150, trapRoot:1.2, trapX:1.5, tripleC:45, tripleN:3, tripleSl:.4, tripleSh:.5, tripleX:2.5, subC:40, subN:3, subTp:250, subBlind:1.5, moonC:80, moonT:12, moonR:170, moonWarn:1.2, moonX:5, moonStun:1, moonBlind:2, shadeC:60, shadeT:10, shadeDur:4, shadeSpd:.4, shadeX:1.5, shadeNN:10, smokeC:50, smokeT:8, smokeFrom:5, smokeDur:3, smokeR:150`

- **Nguồn:** nội tại ← Thích Ứng Cận – Viễn + Nội Năng + Tam Đại Nhẫn Thuật · A1 ← S1 🔮 Hỏa Cầu · A2 ← S1 ⚔ Loạn Vũ Phi Tiêu · B1 ← S2 🔮 Mộc Độn · B2 ← S2 ⚔ Tam Trọng Trảm · B3 ← S3 🔮 Tiên Cảnh Thế Thân · C1 ← S4 🔮 Hắc Nguyệt · C2 ← S4 ⚔ Huyền Ảnh Ám Bộ · C3 ← S3 ⚔ Yên Mạc Dạ Hành · A3 ← mới.
- **Ghi chú:** Tsukiyo có 27 tổ hợp tiến hóa, 3 tổ hợp "cùng nhánh" được thưởng. Trong màn chọn tiến hóa nên hiện biểu tượng nhánh trên mỗi thẻ.

---

## 6. KAZUKI — Song kiếm vô niệm *(Nội Năng + nhịp)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Song kiếm vô niệm | Hai kiếm hai nhịp, đỡ đòn hồi năng | 3 | 105 | 1.05 | 1 | 1.0 | 0.95 | `#e8e8f0` / `#3a3a52` |

**Vũ khí quay quanh:** 2 kiếm ở hai phía, **hai tốc độ khác nhau**:
- **Kiếm Trái (T):** `turn` 0.9s, `hit` 0.6, `len` 55.
- **Kiếm Phải (P):** `turn` 1.8s, `hit` 1.1, `len` 70.
- Vì quay khác tốc, hai kiếm định kỳ **chồng lên nhau**. Lúc chồng (lệch dưới 15°), đòn kiếm kế tiếp ×1.5: **Hợp Kiếm**. Người xem nhìn thấy trước được lúc này.

**Nội tại — Ý Niệm (Nội Năng) & Nhịp Kiếm**
- Ý Niệm 0–100, bắt đầu đầy. Tự hồi 4/giây. **Đỡ đòn thành công +25** (xem C1).
- Mỗi lần kiếm trúng ghi một nhịp **T** hoặc **P** (2 nhịp gần nhất, xóa sau 2s).
- **Kiếm Ý** 0–10: +1 mỗi lần ra Kiếm Thế Quyết (B1), +2 mỗi lần đỡ đòn (C1).

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Tả Trảm** (10 YN) — Kiếm Trái trúng: chém hình nón ra trước, phá mọi đạn địch trong nón | **Hữu Trảm** (15 YN) — Kiếm Phải trúng: ×1.6 và đẩy 350 | **Kiếm Phong** (0 YN) — cả hai kiếm dài thêm 40% |
| **B** | **Kiếm Thế Quyết** (25 YN) — cứ 3 đòn kiếm trúng: ra đòn theo 2 nhịp gần nhất — **TT** xoay 360° ×1.5 · **TP** đâm thẳng 200, choáng 0.8s · **PT** chém chữ X, địch không hồi máu 3s · **PP** lướt xuyên 200, choáng 0.8s | **Loạn Vũ Hư Không** — đủ 5 Kiếm Ý: tiêu hết, 6 nhát lướt xuyên quanh địch, mỗi nhát ×0.8 | **Tĩnh Tâm** — cứ 4 lần chạm tường: hồi 20 Ý Niệm |
| **C** | **Vô Tướng Nghịch Trảm** (20 YN) — mỗi 6s: thủ thế 0.6s; bị chạm trong lúc đó: chặn hết, choáng kẻ chạm 1s, +25 YN, +2 Kiếm Ý | **Vạn Cảnh Trảm Vực** (60 YN) — mỗi 14s: lướt xuyên qua địch, để vùng loạn kiếm 170 trong 3s, mỗi 0.3s ×0.4 Dame, hút nhẹ vào tâm | **Bất Diệt Ý Niệm** — sau 5s: Ý Niệm hồi gấp đôi |

**P:** `dmg:2.6, lTurn:.9, lHit:.6, lLen:55, rTurn:1.8, rHit:1.1, rLen:70, merge:15, mergeX:1.5, ynMax:100, ynRegen:4, ynParry:25, beatT:2, intentMax:10, leftC:10, rightC:15, rightX:1.6, rightPush:350, longX:1.4, formC:25, formN:3, ttX:1.5, tpLen:200, tpStun:.8, ptNoHeal:3, ppLen:200, ppStun:.8, chaosNeed:5, chaosN:6, chaosX:.8, calmN:4, calm:20, parryC:20, parryT:6, parryDur:.6, parryStun:1, parryIntent:2, domainC:60, domainT:14, domainR:170, domainDur:3, domainTick:.3, domainX:.4, doubleT:5`

- **Nguồn:** nội tại ← Song Kiếm Vô Niệm (trái nhanh 85% / phải nặng 125%) + Ý Niệm + Kiếm Ý · A1 ← S1 Tả Trảm · A2 ← S2 Hữu Trảm · B1 ← S3 Kiếm Thế Quyết · B2 ← Kiếm Ý đủ 5 (Loạn Vũ) · C1 ← chiêu phụ Vô Tướng Nghịch Trảm · C2 ← S4 Vạn Cảnh Trảm Vực · A3, B3, C3 ← cây tiến hóa.
- **Ghi chú:** Kazuki thuộc nhóm Nội Năng nhưng B1 là combo theo nhịp, nên chơi được với cả hai lối. Đỡ đòn (C1) mạnh nhất trước bóng húc liên tục.

---

## 7. KIP — Hư không *(Nội Năng dạng điểm)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Hư không | Tiêu điểm để dịch chuyển | 3 | 95 | 1.2 | 1 | 0.9 | 0.9 | `#a59aff` / `#1e1650` |

**Vũ khí quay quanh:** không có. Bản sắc của Kip là **dịch chuyển**, để tương phản với các bóng mang vũ khí.

**Nội tại — Điểm Hư Không**
- **3 điểm**, bắt đầu đầy. Điểm đã dùng hồi lần lượt, mỗi điểm 4s. Giao diện hiện 3 chấm tím.
- **Gia Tốc Trượt:** sau mỗi lần dịch chuyển, +15% tốc 2s và cú chạm kế ×1.4, xuyên khiên và Bùa Chắn.
- **Thể Phản Xạ Hư Vô:** mỗi 15s, viên đạn đầu tiên trúng Kip từ **phía sau** hướng bay bị vô hiệu.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Vết Nứt Hư Không** (1 điểm) — chạm tường: dịch chuyển 220 về phía địch, để Vết Nứt ở chỗ cũ 3s; bị chạm trong 3s đó thì giật về Vết Nứt, choáng 0.3s mọi bóng đứng ở đó | **Phi Đao Tọa Độ** (1 điểm) — chạm tường: phóng phi đao vào địch; trúng thì 0.4s sau dịch chuyển ra **sau lưng** nó, ×1.5 Dame | **Lưỡi Hư Không** — Gia Tốc Trượt cho ×2 thay vì ×1.4 |
| **B** | **Vòm Xoáy** (1 điểm) — cứ 2 lần bị chạm: lỗ đen 2s quanh mình nuốt mọi đạn; bóng địch chạm vào bị hất văng 600 | **Tàn Ảnh** — cứ 3 lần dịch chuyển: để lại bóng giả 2s ở chỗ cũ *(hệ bóng giả của Alice)* | **Hồi Nhanh** — cứ 3 lần chạm địch: hồi ngay 1 điểm |
| **C** | **Lãnh Địa Đa Chiều** — mỗi 14s: 5s dịch chuyển không tốn điểm; mỗi 0.8s tự dịch chuyển ra sau lưng địch và chạm | **Trôi Dạt Vô Định** — sau 5s: tối đa 4 điểm | **Sát Thủ Vô Hình** — mỗi lần dịch chuyển: 0.5s miễn sát thương |

**P:** `dmg:2.7, pts:3, ptT:4, slideSpd:.15, slideT:2, slideX:1.4, backT:15, riftD:220, riftT:3, riftStun:.3, knifeT:.4, knifeX:1.5, slideX2:2, holeN:2, holeT:2, holeKnock:600, ghostN:3, ghostT:2, refundN:3, realmT:14, realmDur:5, realmEvery:.8, ptsMax2:4, ptsT2:5, safe:.5`

- **Nguồn:** nội tại ← Gia Tốc Trượt Không Gian + Thể Phản Xạ Hư Vô + Điểm Hư Không · A1 ← S1 Vết Nứt Hư Không · A2 ← S2 Phi Đao Tọa Độ · B1 ← S3 Vòm Xoáy · C1 ← S4 Lãnh Địa Đa Chiều · A3, B2, B3, C2, C3 ← cây tiến hóa.
- **Ghi chú:** điểm hồi chậm nên Kip "xả hết 3 điểm" rất mạnh rồi yếu 8–12s. Lỗ đen B1 khắc chế mọi bóng bắn (Elara, Zero, Ignatius, Lyra).

---

## 8. RYOMA — Liên hoàn kiếm *(Combo chuỗi sự kiện)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Liên hoàn kiếm | Đòn đổi theo 2 sự kiện gần nhất | 3 | 105 | 1.1 | 1 | 1.0 | 0.95 | `#ff5d7a` / `#5a1022` |

**Vũ khí quay quanh:** không có. Ryoma đánh bằng thân bóng và kiếm khí, để combo dễ nhìn.

**Nội tại — Liên Hoàn**
- Ghi chuỗi 2 sự kiện gần nhất: **W** (chạm tường), **H** (chạm địch). Xóa sau 2s.
- Sự kiện thứ hai tạo thành cặp thì **ra đòn ngay**:

| Cặp | Đòn | Hiệu ứng |
|---|---|---|
| **W → W** | Thuấn Bộ | Lướt tốc ×2.5 về phía địch 0.4s, chém kẻ trên đường ×1.2 |
| **W → H** | Đột Thích | Cú chạm này ×1.8 và đẩy 400 |
| **H → W** | Hư Ảnh | Từ chỗ chạm tường bắn một dư ảnh lao vào địch, ×1 Dame |
| **H → H** | Song Trảm | Cú chạm này ×1.5 và choáng 0.6s |

- Mỗi đòn combo +1 **Kiếm Khí** (tối đa 3). Ra đòn xong thì chuỗi xóa, bắt đầu lại.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Nhất Đao Rộng** — Song Trảm (H→H) chém thêm một vòng quanh mình ×0.8, trúng cả bóng giả và ụ pháo | **Kiếm Nhanh** — chuỗi giữ 3s thay vì 2s | **Thuấn Bộ Kép** — Thuấn Bộ (W→W) lướt hai lần liền |
| **B** | **Kiếm Khí** — đủ 3 Kiếm Khí: chém một luồng xuyên sân vào địch ×2.5, phá mọi đạn trên đường | **Chuỗi Dài** — đòn combo thứ 3 liên tiếp (giữa chừng không bị chạm) ×2 | **Phản Đòn** — thêm ký hiệu **G** (bị chạm). Cặp **G → H** (bị chạm rồi chạm lại trong 1.5s): ×2 và choáng 0.8s |
| **C** | **Vô Ảnh Trảm** — mỗi 12s: lao vào địch, 1s không thể bị trúng, chém 5 nhát ×0.7 rồi nhát kết ×1.5 cộng 10% máu đã mất | **Kiếm Tâm** — sau 5s: mỗi đòn combo hồi 2 máu | **Liên Hoàn Vô Tận** — sau 8s: mỗi đòn combo cộng +4% sát thương cho cả vòng |

**P:** `dmg:2.6, chainT:2, wwDash:2.5, wwT:.4, wwX:1.2, whX:1.8, whPush:400, hwX:1, hhX:1.5, hhStun:.6, kiMax:3, wideX:.8, chainT2:3, dbl:2, beam:2.5, longN:3, longX:2, ghX:2, ghStun:.8, ghT:1.5, voidT:12, voidSafe:1, voidN:5, voidX:.7, voidEnd:1.5, voidMiss:.1, heartT:5, heartHeal:2, endlessT:8, endless:.04`

- **Nguồn:** nội tại ← Liên Hoàn (combo theo cặp AA / AB / AC / BB / BC / CC đổi thành cặp sự kiện W / H) · B1 ← chiêu phụ Kiếm Khí · C1 ← S4 Vô Ảnh Trảm · A1 ← S1 Nhất Đao · A3 ← S3 Thuấn Bộ · đòn W→H ← S2 Đột Thích · A2, B2, B3, C2, C3 ← cây tiến hóa.
- **Ghi chú:** chỉ 4 cặp nên người xem học được sau vài trận và đoán được đòn kế tiếp. Muốn sâu hơn thì B3 thêm ký hiệu G.

---

## 9. BẠCH DIỆP — Vạn kiếm *(Combo chuỗi + vũ khí mọc thêm)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Vạn kiếm | Càng nảy liên tục càng nhiều kiếm | 3 | 90 | 1.0 | 1 | 0.9 | 0.9 | `#bfe8ff` / `#264a66` |

**Vũ khí quay quanh:** vòng **phi kiếm**, bắt đầu 2 thanh, `len` 45, `turn` 1.2s.
- Mỗi **Kiếm** tích được mọc thêm 1 thanh trong vòng; vẽ tối đa 12 thanh, số Kiếm thật không giới hạn.
- Mỗi lần vòng kiếm trúng một bóng (0.5s/lần): ×(0.3 + 0.02 × số Kiếm) Dame.

**Nội tại — Vạn Kiếm Triệu (chuỗi)**
- **Loạn Trảm:** mỗi lần chạm tường phóng phi kiếm vào địch. Số kiếm = **1 + 2 × chuỗi**, với chuỗi = số lần chạm tường liên tiếp, mỗi lần cách nhau dưới 2s (tối đa chuỗi 4 → 9 kiếm). Mỗi phi kiếm ×0.4 Dame.
- Mỗi phi kiếm trúng **+1 Kiếm**. Mỗi Kiếm +1% sát thương (tối đa +60%).
- 3s không trúng gì: mất 2 Kiếm mỗi giây.
- **Mưa Kiếm:** mỗi 10s, lần phóng kế tiếp thay bằng 5 kiếm rơi thẳng xuống quanh địch.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Tụ Kiếm Thần Tốc** — chuỗi giữ được 3s giữa hai lần chạm tường | **Kiếm Khí Tầm Xa** — phi kiếm xuyên qua địch, trúng được cả bóng phía sau | **Kiếm Hộ Thân** — vòng kiếm chặn đạn; mỗi viên chặn tốn 1 Kiếm |
| **B** | **Kiếm Trận Vạn Cổ** — cứ 4 lần chạm tường: kiếm trận bán kính 150 quanh địch 3s, mỗi 0.35s một kiếm rơi ×0.5, chậm 25% | **Kiếm Hộ Pháp** — cứ 2 lần bị chạm: lướt lùi 150, nhận giáp 8 + 0.5 × số Kiếm; từ 15 Kiếm miễn chậm | **Hấp Năng Kiếm Trận** — cứ tích thêm 10 Kiếm: hồi 6 máu |
| **C** | **Thiên Kiếm Trận** — mỗi 12s: toàn bộ vòng kiếm phóng ra cùng lúc vào địch (mỗi thanh ×0.5), rồi vòng mọc lại dần theo số Kiếm | **Kiếm Ý Bất Diệt** — Kiếm không mất khi ngừng giao tranh | **Lục Tinh Cực Hạn** — sau 6s: giới hạn thưởng sát thương từ Kiếm tăng từ +60% lên +100% |

**P:** `dmg:1.8, swStart:2, swLen:45, swTurn:1.2, swDraw:12, swBase:.3, swPer:.02, chainT:2, chainMax:4, fly:.4, perSword:.01, swCap:.6, idleT:3, lose:2, rainT:10, rainN:5, chainT2:3, wardCost:1, fieldN:4, fieldR:150, fieldDur:3, fieldTick:.35, fieldX:.5, fieldSl:.25, guardN:2, guardBack:150, guardBase:8, guardPer:.5, noSlowAt:15, drainEvery:10, drain:6, heavenT:12, heavenX:.5, cap2T:6, cap2:1`

- **Nguồn:** nội tại ← Vạn Kiếm Triệu + Mưa Kiếm + S1 Loạn Trảm (số kiếm theo số lần liên tiếp) · B1 ← S2 Kiếm Trận Vạn Cổ · B2 ← S3 Kiếm Hộ Pháp · C1 ← S4 Thiên Kiếm Trận · vòng kiếm mọc thêm ← thể loại (vũ khí nhiều lên mỗi lần trúng) · A1, A2, A3, B3, C2, C3 ← cây tiến hóa.
- **Ghi chú:** đây là tướng "nhìn là hiểu": vòng kiếm càng dày thì càng mạnh. Đánh bại Bạch Diệp = cắt chuỗi nảy tường (bóng to, nặng đẩy Bạch Diệp ra giữa sân).

---

## 10. JOKER — Tay bài bịp *(Combo tay bài)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Tay bài bịp | Rút 3 lá, đánh ra theo bộ | 3 | 90 | 1.05 | 1 | 1.0 | 0.9 | `#7ee07e` / `#3d1a5c` |

**Vũ khí quay quanh:** **tay bài** — các lá đang giữ (0–3 lá) quay quanh bóng, `len` 40, `turn` 1.5s, mỗi lá trúng ×0.4 Dame. Người xem nhìn thấy đúng lá Joker đang giữ.

**Nội tại — Bịp Bợm (combo bài)**
- Mỗi lần **chạm tường** rút 1 lá. Chất ngẫu nhiên ♠ ♣ ♦ ♥; 10% ra **Joker 🃏**. *Dùng `sim.rnd()` để hai máy online ra cùng kết quả.*
- Giữ tối đa 3 lá. Đủ 3 lá thì **đánh cả tay bài** vào địch:

| Bộ | Điều kiện | Hiệu ứng |
|---|---|---|
| **Thùng** | 3 lá cùng chất | Hiệu ứng chất đó ×3 |
| **Đôi** | 2 lá cùng chất | Hiệu ứng chất đôi ×2, lá lẻ ×1 |
| **Rác** | 3 chất khác nhau | Mỗi lá ×1 |
| **Joker** | Có 🃏 | 🃏 tự thay thành chất giúp ra bộ cao nhất |

- **Hiệu ứng từng chất (×1):**
  - ♠ Bích: ×1.5 Dame.
  - ♣ Tép: khống chế ngẫu nhiên — choáng 0.5s, hoặc chậm 40% 1.5s, hoặc câm lặng 1s.
  - ♦ Rô: nổ lan ×0.8 Dame quanh địch, bán kính 110.
  - ♥ Cơ: Joker hồi 4 máu.
- **Ấn Mặt Trời / Mặt Trăng:** lá ♦ ♥ gắn Mặt Trời, lá ♠ ♣ gắn Mặt Trăng lên địch (4s). Địch mang đủ 2 Mặt Trời + 2 Mặt Trăng thì **choáng 1.2s**.
- **Giả Ngây Ngô:** mỗi 8s né hoàn toàn một cú chạm của địch.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Phi Bài Sắc Cạnh** — chạm địch: ném ngay lá giữ lâu nhất (hiệu ứng ×1), không chờ đủ tay | **Trộm Vặt** — chạm địch cũng rút 1 lá | **Bài Lưỡi Dao** — lá bài quay quanh to hơn, mỗi lá trúng ×0.7 |
| **B** | **Tráo Bài** — cứ 2 lần bị chạm: lướt 150 và đổi lá lẻ thành chất đang nhiều nhất trên tay | **Bộ Bài Vô Tận** — cứ 3 tay bài: tay kế tiếp giữ 4 lá, có thêm bộ **Tứ Quý** (4 lá cùng chất) ×4 | **Lừa Tình Tuyệt Đỉnh** — tỉ lệ ra 🃏 tăng lên 25% |
| **C** | **Ván Cờ Đổi Chiều** — mỗi 14s tung hộp bài: 45% Lá Toàn Năng (mọi chất ×1 cùng lúc) · 30% Đại Bác Bài (đường thẳng xuyên ×4) · 20% Tráo Sinh Mệnh (đổi % máu với địch, chênh tối đa 25%) · 5% Xì Dách (×6 và choáng 2s) | **Nhà Cái Thắng** — sau 5s: mỗi bộ Thùng hồi thêm 6 máu | **Thần Bài Gian Lận** — sau 8s: cứ tay bài thứ 2 luôn là Thùng |

**P:** `dmg:2.0, cardLen:40, cardTurn:1.5, cardHit:.4, hand:3, jokerP:.1, flush:3, pair:2, spade:1.5, clubStun:.5, clubSl:.4, clubSil:1, diaX:.8, diaR:110, heart:4, sunMoonT:4, sunMoonStun:1.2, dodgeT:8, bladeX:.7, swapN:2, swapD:150, deckN:3, quad:4, jokerP2:.25, boxT:14, boxAll:.45, boxCannon:.3, boxCannonX:4, boxSwap:.2, boxSwapCap:.25, boxBJ:.05, bjX:6, bjStun:2, houseT:5, houseHeal:6, cheatT:8`

- **Nguồn:** nội tại ← Bịp Bợm (4 chất, Ấn Mặt Trời / Mặt Trăng, Giả Ngây Ngô, luôn giữ 1 lá) · A1 ← S1 Phi Bài Sắc Cạnh · A2 ← S2 Rút Bài May Rủi · B1 ← S3 Tráo Bài · C1 ← S4 Ván Cờ Đổi Chiều · combo bộ bài ← mới (lấy cảm hứng từ bài tây, hợp chủ đề nhà cái của dự án) · A3, B2, B3, C2, C3 ← cây tiến hóa.
- **Ghi chú:** tướng ngẫu nhiên nhất, hợp để xem và đặt cược. Cần hiệu ứng "lật bài" rõ khi đánh tay bài: 3 lá bay ra, hiện tên bộ ("THÙNG BÍCH!"). Tráo Sinh Mệnh có giới hạn 25% để không lật kèo quá vô lý.

---

## 11. Thứ tự dựng đề xuất
| Bước | Việc | Lý do |
|---|---|---|
| 1 | Hệ **vũ khí quay quanh** tổng quát (mục 1.1), chuyển kiếm Valerius sang hệ mới | 7 tướng dùng chung; luật "gạt vũ khí" làm game đẹp hơn ngay cả với tướng cũ |
| 2 | **Wukong** | Thử hệ Nộ + gậy hai đầu + chặn đạn |
| 3 | **Boran**, **Ariston** | Nộ tấn công và Nộ phòng thủ |
| 4 | Hệ **Nội Năng** (mục 1.3) + **Kip** | Kip đơn giản nhất nhóm Nội Năng |
| 5 | **Kazuki**, **Tsukiyo** | Nội Năng có nhịp, có ba nhánh |
| 6 | Hệ **combo** (mục 1.4) + **Ryoma** | 4 cặp, dễ hiểu nhất |
| 7 | **Bạch Diệp** | Combo chuỗi + vòng kiếm mọc thêm |
| 8 | **Joker** | Ngẫu nhiên nhiều nhất, cân bằng sau cùng |

Mỗi tướng xong: thêm vào `HEROES` ở `server.py`, vẽ mặt trong `art.js`, chạy `bal()`.
