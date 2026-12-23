# BG — 4 TƯỚNG HOÀN TOÀN MỚI: HARIKA · HAKARI · DRACULA · BATTER

> Bản hướng dẫn thiết kế, không có code. Thang số theo `js/heroes.js` của BG (máu 80–140, Dame gốc 1.6–3.4, sân 640, bán kính bóng chuẩn 54).
> Nội tại cốt lõi theo ý tưởng của bạn; phần còn lại (chỉ số, tiến hóa A/B/C, con số) do tôi thiết kế.
> Kèm một nhánh mới cho **Koda** dùng cơ chế bám của Dracula (mục 6).

| Tướng | Bản sắc | Nội tại (ý của bạn) |
|---|---|---|
| **Harika** | Đao phủ: chậm, nặng, một nhát chí mạng | **Trảm** — cứ 3s cảnh báo vùng trước mặt 2s rồi chém cực mạnh, gây **Đánh Văng** |
| **Hakari** | Kiếm khách: nhanh, chém liên tục | **Liên Trảm** — có địch trong vùng trước mặt thì chém liên tục |
| **Dracula** | Ma cà rồng: cắn bằng đầu có răng, bám và hút | **Hút Máu** — chạm địch bằng đầu có răng thì bám dính, hút máu liên tục 3s |
| **Batter** | Cầu thủ đánh bóng: chờ bị chạm rồi phản đòn | **Đánh Bóng** — bị chạm thì vào thế gậy, sau 5s vung cực mạnh như Harika (Đánh Văng) |

Harika và Hakari là cặp chị em, tên gần nhau, lối đánh đối lập nhau (một nhát cực nặng ↔ ngàn nhát nhẹ). Khi bốc gacha ra cả hai, người chơi được chọn một bóng nặng hoặc một bóng nhanh.

---

## 1. Bốn hệ thống mới (dựng trước)

### 1.1. Hướng mặt
Bóng hiện chỉ có vận tốc. Ba tướng này cần một **hướng mặt** để biết "phía trước" ở đâu.
- Mặc định: hướng mặt = hướng bay, xoay mượt (tối đa 540° mỗi giây) để không giật khi nảy tường.
- Tướng có thể có **tốc xoay riêng** (Harika xoay chậm, Hakari tự xoay mặt về địch).
- Vẽ: mặt trước có chi tiết rõ (lưỡi kiếm, răng nanh) để người xem biết bóng đang nhìn đâu.

### 1.2. Vùng trước mặt + cảnh báo
- Vùng hình nón theo hướng mặt: `R` (bán kính), `deg` (góc mở).
- **Cảnh báo:** vùng tô đỏ, đậm dần theo thời gian đếm ngược. Ở **0.5s cuối, hướng vùng bị khóa**, để đối thủ có cơ hội né. Đây là luật công bằng: thấy rõ, kịp né.
- Dùng chung với vùng cảnh báo đã có (thiên thạch của Ignatius).

### 1.3. Đánh Văng (hiệu ứng mới)
- Bóng bị Đánh Văng **bay rất nhanh** (tốc 1100, gấp khoảng 2.7 lần tốc chuẩn 400) theo hướng bị chém, **không điều khiển được**, tối đa 1s.
- **Chạm vật thể đầu tiên** thì dừng bay và **nhận sát thương chuẩn = 10% máu tối đa của chính nó**. Vật thể gồm: tường sân, bóng khác, ụ pháo, ảo ảnh, tường lửa, vòng tường của Borg.
- Nếu bay hết 1s mà không chạm gì: không nhận thêm sát thương. Sân 640 nên gần như luôn đập tường.
- Chạm **bóng khác** (ảo ảnh, Oktava, ụ pháo…): vật đó cũng nhận 5% máu tối đa của nó.
- Sau khi bị Đánh Văng: **miễn Đánh Văng 1.5s**.
- Không tác dụng lên: bóng đang bám tường (Koda), đang trong trứng (Ignatius), đang miễn sát thương, Valerius có Trụ Vững (chỉ bị đẩy nhẹ 300, không bay).
- Tính là "đẩy" cho luật Đập Tường của Lyra và Borg. Nếu cùng lúc có cả Đánh Văng và Đập Tường: lấy hiệu ứng mạnh hơn, không cộng.
- Vẽ: vệt gió dài sau bóng, tiếng rít; lúc đập vào vật thể thì có tiếng nổ và rung màn hình.

### 1.4. Bám dính
- Bóng A **bám** vào bóng B: A dính vào đúng điểm chạm trên mặt B, đi theo B. B vẫn bay và nảy bình thường.
- **Gỡ ra khi:**
  - hết thời gian;
  - B đập tường **ở phía có A** (A bị ép vào tường) — A rơi ra, nhận 8% máu tối đa của A;
  - A bị choáng, câm lặng hoặc Đánh Văng;
  - B dịch chuyển hoặc bất tử.
- Trong lúc bám, A không va chạm bình thường được và không tự kích hoạt hiệu ứng "chạm tường".
- Không bám được khi chạm vào **mặt khiên** của Valerius, hoặc vào bóng đang bám tường.

---

## 2. HARIKA — Đao phủ *(một nhát chí mạng)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Đao phủ | Cảnh báo rồi chém văng | 3 | 120 | 0.9 | 1 | 1.2 | 1.1 | `#ff4a4a` / `#3a0a10` |

**Hướng mặt:** xoay chậm (240°/giây). Mặt trước vẽ một thanh đại kiếm chĩa ra.

**Nội tại — Trảm**
- Chu kỳ **3s**: nghỉ 1s → **cảnh báo 2s** vùng nón trước mặt (bán kính 190, góc 100°) → **chém**.
- Trong 2s cảnh báo, Harika chậm 40% (đang vung kiếm). Hướng vùng theo hướng mặt, **khóa ở 0.5s cuối**.
- Nhát chém trúng: **×4 Dame** + **Đánh Văng** theo hướng chém.
- Chạm địch bình thường: ×0.6 Dame (Harika không đánh bằng thân).

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Lưỡi Nặng** — Trảm ×5 Dame nhưng vùng nhỏ hơn 20% | **Trảm Rộng** — vùng mở 160° thay 100° | **Nhát Thăm Dò** — chạm địch bằng mặt trước: ×1.5 Dame và chậm 30% 1s (giữ địch trong vùng sắp chém) |
| **B** | **Tụ Lực** — cứ 3 lần chạm tường: nhát Trảm kế chỉ cảnh báo 1s | **Đoạn Đầu Đài** — cứ 2 nhát Trảm trượt: nhát kế Đánh Văng mạnh hơn, đập vật thể mất 15% máu thay 10% | **Kiếm Phản** — cứ 3 lần bị chạm: chém ngay không cảnh báo, ×2 Dame (không Đánh Văng), rồi bắt đầu lại chu kỳ |
| **C** | **Song Trảm** — sau 6s: mỗi chu kỳ chém 2 nhát, nhát thứ hai 0.4s sau nhát đầu, vùng xoay thêm 90° | **Phán Quyết Định Mệnh** — mỗi 12s: cảnh báo **một đường thẳng xuyên sân** (rộng 120) theo hướng mặt 1.5s, rồi chém ×6 Dame + Đánh Văng | **Ý Chí Đao Phủ** — mỗi nhát Trảm trúng hồi 8% máu tối đa |

**P:** `dmg:2.6, turn:240, cycle:3, rest:1, warn:2, lock:.5, R:190, deg:100, warnSlow:.4, slashX:4, body:.6, heavyX:5, heavyR:.8, wideDeg:160, probeX:1.5, probeSl:.3, focusN:3, focusWarn:1, missN:2, hardPct:.15, counterN:3, counterX:2, twinT:6, twinGap:.4, twinRot:90, fateT:12, fateW:120, fateWarn:1.5, fateX:6, mendPct:.08`
**Đánh Văng (dùng chung):** `flySpd:1100, flyMax:1, hitPct:.1, sidePct:.05, flyImm:1.5`

- **Nguồn:** hoàn toàn mới. Cảm hứng từ chiêu "cảnh báo đỏ rồi chém trảm" của Ariston (Đại Phán Quyết) và Gideon (Bổ Dọc) ở bản cũ.
- **Ghi chú cân bằng:** cảnh báo 2s rất rõ nên bóng nhanh (Koda, Kip, Hakari) né được; bóng to, chậm, hoặc đang bị bám thì khó né. Trúng 1 nhát ≈ 4 Dame + 10% máu tối đa, nên khoảng 4–5 nhát trúng là hạ một bóng trung bình. Nếu mô phỏng thấy quá mạnh, giảm `slashX` trước, giữ nguyên 10% của Đánh Văng vì đó là bản sắc.
- **Khắc chế:** Alice (bóng giả hứng nhát chém), Kip (dịch chuyển khỏi vùng), Valerius có Trụ Vững (không bị văng).

---

## 3. HAKARI — Kiếm khách *(ngàn nhát nhẹ)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Kiếm khách | Bám sát, chém liên tục | 3 | 100 | 1.15 | 1 | 0.9 | 0.95 | `#4ad8ff` / `#0a2a3a` |

**Hướng mặt:** **tự xoay mặt về địch** (270°/giây), không theo hướng bay. Vì vậy Hakari giữ được địch trong vùng chém dù đang nảy. Mặt trước vẽ thanh katana.

**Nội tại — Liên Trảm**
- Vùng nón trước mặt: bán kính 120, góc 90°.
- **Có địch trong vùng:** chém liên tục, mỗi 0.25s một nhát ×0.35 Dame.
- **Nhịp Trảm:** cứ 4 nhát trúng liên tiếp, tốc chém +10% (tối đa ×2). Địch ra khỏi vùng quá 1s thì nhịp về 0.
- Chạm địch bằng thân: ×0.7 Dame.
- Không cảnh báo, vì sát thương mỗi nhát nhỏ. Vùng vẽ mờ để người xem biết tầm.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Kiếm Dài** — vùng dài thêm 40% | **Song Kiếm** — chém cả phía sau lưng (vùng thứ hai đối diện, 60% sát thương) | **Chém Xé** — mỗi nhát gắn 1 tầng Chảy Máu (tối đa 5, mỗi tầng 1 máu/giây trong 3s) |
| **B** | **Bão Kiếm** — cứ 12 nhát trúng: xoay 360° trong 1.5s, vùng thành hình tròn | **Áp Sát** — cứ 2 lần chạm tường: lao về địch tốc ×1.8 trong 0.5s để vào vùng chém | **Gạt Đạn** — cứ 3 lần bị chạm: 2s nhát chém phá mọi đạn bay vào vùng |
| **C** | **Vô Tận Trảm** — sau 6s: Nhịp Trảm luôn ở mức tối đa | **Trảm Ảnh** — mỗi 10s: 3 dư ảnh lao chéo qua địch, mỗi dư ảnh ×1 Dame | **Cuồng Kiếm** — sau 8s: mỗi nhát trúng hồi 0.3 máu |

**P:** `dmg:2.2, turn:270, R:120, deg:90, tick:.25, cut:.35, rampN:4, ramp:.1, rampMax:2, rampReset:1, body:.7, longX:1.4, backX:.6, bleedMax:5, bleed:1, bleedT:3, stormN:12, stormT:1.5, rushN:2, rushSpd:1.8, rushT:.5, parryN:3, parryT:2, maxT:6, ghostT:10, ghostN:3, ghostX:1, healT:8, heal:.3`

- **Nguồn:** hoàn toàn mới. Cảm hứng từ Kazuki (song kiếm, nhịp) và Ryoma (Liên Hoàn) ở bản cũ, cùng kiểu "vũ khí quay nhanh dần mỗi lần trúng" của thể loại đấu bóng.
- **Ghi chú cân bằng:** ở nhịp tối đa, Hakari gây khoảng 8 nhát/giây × 0.35 Dame ≈ 2.8 Dame/giây. Mạnh nếu dính lâu. Bóng đẩy mạnh (Borg, Lyra, Valerius) hất Hakari ra khỏi vùng và reset nhịp.
- **Đối đầu Harika:** Hakari phải áp sát nên dễ ăn trọn nhát Trảm; Harika chậm nên khó thoát vùng chém liên tục. Ai thắng tùy tiến hóa.

---

## 4. DRACULA — Ma cà rồng *(cắn, bám, hút)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Ma cà rồng | Cắn bằng đầu, bám và hút máu | 3 | 105 | 1.1 | 1 | 0.8 | 1.0 | `#b0102a` / `#1a0610` |

**Hướng mặt:** theo hướng bay. **Đầu có răng** = mặt trước, vẽ hai răng nanh trắng.

**Nội tại — Hút Máu**
- Chạm địch **bằng đầu** (điểm chạm lệch dưới 60° so với hướng mặt): **bám dính 3s**.
  - Mỗi 0.25s hút ×0.3 Dame và **hồi đúng lượng đó** cho Dracula.
  - Hết 3s thì nhả ra, bật đi theo hướng mặt; **3s sau** mới bám lại được.
- Chạm bằng thân (không phải đầu): ×0.6 Dame, không bám.
- Luật gỡ theo mục 1.4. Nạn nhân đập tường ở phía Dracula đang bám thì Dracula rơi ra và mất 8% máu: đây là cách đối thủ chống lại.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Nanh Sắc** — mỗi nhịp hút ×1.5 | **Nọc Tê Liệt** — đang bị bám thì nạn nhân chậm 30%, khó đập tường để gỡ | **Hút Tủy** — mỗi nhịp hút còn lấy 0.5 máu tối đa của địch sang Dracula (giữ cả vòng) |
| **B** | **Bầy Dơi** — cứ 3 lần bị chạm: hóa đàn dơi 1s (miễn sát thương, bay xuyên qua địch), tụ lại sau lưng địch và **bám luôn** | **Khát Máu** — cứ 2 lần bám xong: lần bám kế kéo dài 4.5s | **Huyết Tộc Cổ** — cứ hút đủ 30 máu: +10% tốc và +0.3 Dame cho cả vòng |
| **C** | **Đêm Trăng Đỏ** — mỗi 12s: 4s mọi cú chạm (đầu hay thân) đều bám | **Bất Tử** — lần đầu vỡ: hóa sương mù 2s (miễn sát thương, không va chạm) rồi sống lại với 30% máu | **Tử Huyết** — sau 6s: nạn nhân đang bị bám không hồi máu được và mất thêm 1% máu tối đa mỗi giây |

**P:** `dmg:2.4, head:60, latchT:3, sipT:.25, sip:.3, sipHeal:1, latchCd:3, body:.6, wallPct:.08, fangX:1.5, numbSl:.3, marrow:.5, batN:3, batT:1, longN:2, latchT2:4.5, elderAt:30, elderSpd:.1, elderD:.3, moonT:12, moonDur:4, mistT:2, mistHp:.3, rotT:6, rotPct:.01`

- **Nguồn:** hoàn toàn mới. Cảm hứng từ Vesper (độc rút máu, đánh từ phía sau) và vật phẩm Nanh Dơi đang có trong BG.
- **Ghi chú cân bằng:** bám đủ 3s ≈ 12 nhịp × 0.3 Dame ≈ 3.6 Dame và hồi lại đúng lượng đó. Mạnh nhất khi kết hợp A2 Nọc Tê Liệt. Nếu quá mạnh, tăng thời gian chờ bám lại (`latchCd`) trước khi giảm lượng hút.
- **Khắc chế:** Valerius (mặt khiên không bị bám), Koda (đang bám tường thì không bị bám), Harika (Đánh Văng gỡ Dracula ra ngay), bóng nảy mạnh đập tường liên tục.

---

## 5. BATTER — Cầu thủ đánh bóng *(phản đòn bằng gậy)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Cầu thủ đánh bóng | Bị chạm thì vào thế gậy, vung văng | 3 | 115 | 0.95 | 1 | 1.3 | 1.05 | `#f2f2f2` / `#1f3fa8` |

**Hướng mặt:** bình thường theo hướng bay. Trong **Thế Gậy**, mặt khóa về kẻ vừa chạm, xoay 300°/giây. Mặt trước vẽ cây gậy bóng chày.

**Nội tại — Đánh Bóng**
- Bị bóng địch chạm (khi chưa ở Thế Gậy, hồi 2s) → vào **Thế Gậy**:
  - Tốc bóng −50%.
  - Hiện **vùng cảnh báo** hình nón trước mặt (bán kính 170, góc 110°), hướng về kẻ vừa chạm; khóa hướng ở 0.5s cuối.
  - **Sau 5s:** vung gậy cực mạnh — **×4 Dame + Đánh Văng** (cùng hiệu ứng của Harika, mục 1.3).
- **Tích lực:** mỗi lần bị chạm thêm trong Thế Gậy, cú vung mạnh thêm 10% (tối đa +50%).
- Chạm địch bình thường: ×0.7 Dame.
- Khác Harika: Harika chém theo nhịp đều 3s; Batter **chờ bị đánh** rồi mới phản đòn, nên là tướng phản công.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Mắt Tinh** — trong Thế Gậy, bóng địch **đi vào vùng cảnh báo** thì vung **ngay** (0.15s), không chờ hết 5s. Cú vung này **chuẩn hơn**: hướng văng tự chỉnh về **tường gần nhất của nạn nhân** (chắc chắn đập vật thể) và ×4.5 Dame | **Đánh Bật Đạn** — cú vung trúng đạn địch trong vùng thì đánh ngược lại kẻ bắn, ×2 sát thương | **Gậy Sắt** — cú vung ×5 Dame, nhưng Thế Gậy kéo dài 6s |
| **B** | **Dồn Lực** — mỗi lần bị chạm trong Thế Gậy: +15% lực vung (tối đa +60%) và Thế Gậy ngắn đi 1s | **Chặn Bóng** — cứ 3 lần chạm tường: vung nhẹ không cần vào thế, ×1.5 Dame, đẩy 400 (không Đánh Văng) | **Chạy Gôn** — sau mỗi cú vung trúng: +40% tốc 2s và hồi 5 máu |
| **C** | **Home Run** — mỗi 12s: cú vung kế Đánh Văng siêu mạnh, đập vật thể mất 18% máu tối đa thay 10% | **Ngôi Sao Sân Bóng** — sau 6s: Thế Gậy chỉ còn 3s | **Tự Ném Tự Đánh** — mỗi 8s ném một quả bóng chày vào địch, ×1.2 Dame, choáng 0.3s; quả bóng nảy về trong vùng gậy thì Batter đánh lại lần nữa ×2 |

**P:** `dmg:2.5, stanceCd:2, stanceSlow:.5, R:170, deg:110, lock:.5, turn:300, stanceT:5, swingX:4, stackX:.1, stackMax:.5, body:.7, eyeDelay:.15, eyeX:4.5, reflX:2, ironX:5, ironT:6, loadX:.15, loadMax:.6, loadCut:1, buntN:3, buntX:1.5, buntPush:400, runSpd:.4, runT:2, runHeal:5, homerT:12, homerPct:.18, starT:6, starStance:3, pitchT:8, pitchX:1.2, pitchStun:.3, rebatX:2`

- **Nguồn:** hoàn toàn mới, theo ý tưởng của bạn. Dùng lại vùng cảnh báo (1.2) và Đánh Văng (1.3) của Harika, nên dựng ngay sau Harika gần như không tốn thêm hệ thống.
- **Ghi chú cân bằng:**
  - Không có A1 thì 5s chờ khá lâu, đối thủ có nhiều thời gian né khỏi vùng; đó là lý do A1 Mắt Tinh mạnh. Nếu chơi thử thấy bản gốc quá thụ động, rút thời gian thế gậy (`stanceT`) xuống 3s trước khi đụng các số khác.
  - Batter khắc chế bóng chuyên húc (Koda, Borg, Dracula): húc vào là tự kích hoạt thế gậy.
  - Batter yếu trước bóng đánh xa không bao giờ chạm (Elara, Zero), trừ khi chọn A2 Đánh Bật Đạn.
- **Đối đầu đáng xem:** Batter vs Harika (hai vùng cảnh báo, ai vung trước?), Batter vs Dracula (bám vào Batter là tự kích thế gậy, Đánh Văng gỡ Dracula ra).

---

## 6. Đối đầu đáng xem
| Cặp | Vì sao hay |
|---|---|
| Harika vs Dracula | Dracula muốn bám sát, Harika muốn địch đứng trước mặt 2s. Ai bắt được nhịp của ai? |
| Hakari vs Valerius | Ngàn nhát nhẹ gặp khiên chặn và phản kích |
| Dracula vs Koda (nhánh mới) | Hai bóng cùng biết cắn giữ, nhưng một bên hồi máu, một bên gây chảy máu |
| Harika vs Lyra | Cả hai đẩy địch vào tường; Đánh Văng 10% máu vs Đập Tường ×1.5 |
| Batter vs Harika | Hai vùng cảnh báo cùng lúc, ai vung trước thì người kia bay |

---

## 7. KODA — nhánh mới "Cắn Giữ"
Theo yêu cầu: Koda có khả năng bám như Dracula ở một nhánh, nhưng **gây chảy máu thay vì hút máu**, để hai tướng không trùng nhau.

**Đổi lựa chọn C2 của Koda:** *Mùi Máu Tươi* → **Cắn Giữ**
- Cú phóng từ tường trúng địch thì **cắn giữ 1.5s** (dùng hệ bám ở mục 1.4).
- Mỗi 0.25s gắn 1 tầng Chảy Máu (vượt giới hạn tầng thường thêm 3).
- Nhả ra thì bật thẳng về tường gần nhất và bám tường luôn.

**P thêm cho Koda:** `biteT:1.5, biteTick:.25, biteOver:3`

Lý do chọn C2: *Mùi Máu Tươi* hiện chỉ là tăng số (cú phóng nhanh và mạnh hơn), còn Cắn Giữ thêm một lối chơi mới. Nếu bạn muốn giữ Mùi Máu Tươi, phương án dự phòng là thay **B3 Săn Mồi** (hồi máu sau 2 lần chạm), vì cắn giữ cũng là một kiểu "săn mồi".

---

## 8. Thứ tự dựng
| Bước | Việc |
|---|---|
| 1 | Hệ **hướng mặt** (1.1) và **vùng trước mặt + cảnh báo** (1.2) |
| 2 | **Hakari** — dùng vùng trước mặt, chưa cần hiệu ứng mới |
| 3 | Hiệu ứng **Đánh Văng** (1.3) + **Harika** |
| 4 | **Batter** — dùng lại vùng cảnh báo và Đánh Văng của Harika |
| 5 | Hệ **bám dính** (1.4) + **Dracula** |
| 6 | Nhánh **Cắn Giữ** cho Koda (dùng lại hệ bám) |

Mỗi tướng xong: thêm vào `HEROES` ở `server.py`, vẽ mặt trong `art.js` (Harika: đại kiếm; Hakari: katana; Dracula: răng nanh; Batter: gậy bóng chày), chạy `bal()`.
