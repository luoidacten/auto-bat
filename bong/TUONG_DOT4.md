# BG — TƯỚNG ĐỢT 4: SẤM SÉT & THIẾU NỮ PHÉP THUẬT

> Bản hướng dẫn thiết kế, không có code. Thang số theo `js/heroes.js` của BG (máu 80–140, Dame gốc 1.6–3.4, sân 640, bán kính bóng chuẩn 54).
> 6 tướng:
> - **Tesla**, **Lôi Minh**: nội tại theo ý tưởng của bạn; phần còn lại tôi thiết kế.
> - **Mira, Seren, Rinne, Aurelia**: lấy **cảm hứng** từ *Madoka Magica* (thiếu nữ phép thuật, viên ngọc linh hồn vẩn đục rồi hóa phù thủy). Tên, ngoại hình, màu sắc đều tự đặt, **không dùng tên hay hình nhân vật gốc**, để tránh vấn đề bản quyền.

| Tướng | Bản sắc | Nhóm lối đánh |
|---|---|---|
| **Tesla** | Cắm cột thu lôi, địch chạm cột bị giật | 🔵 Công trình |
| **Lôi Minh** | Cắm 3 giáo, hóa tia sét lao qua 3 giáo | 💥 Một nhát chí mạng (có cảnh báo) |
| **Mira** | Cung ánh sáng, mưa tên hy vọng | 🟢 Bắn xa |
| **Seren** | Ngưng thời gian, đạn chờ rồi đồng loạt lao tới | 🟢 Bắn xa / khống chế |
| **Rinne** | Chạm tường rồi chém lượt xuyên qua địch, tự tạo tường kiếm | ⚔ Kiếm khách |
| **Aurelia** | Ruy băng trói, hàng súng hỏa mai, đại pháo | 🔵 Công trình / bắn xa |

Đợt này bổ sung đúng chỗ thiếu trong `DANH_SACH_TUONG.md`: thêm 2–3 tướng **bắn xa** (Mira, Seren, Aurelia) và 1 tướng **một nhát chí mạng** (Lôi Minh).

---

## 1. Hệ thống mới (dựng trước)

### 1.1. Vật thể cắm trên sân
Tesla (cột thu lôi), Lôi Minh (giáo), Aurelia (súng hỏa mai) cùng dùng.
- Đứng yên, có **chủ**, có **số thứ tự** (thứ tự cắm), có thể có máu.
- Dựa trên hệ đang có: hoa của Florian (vật thể có chủ) và ụ pháo của Roxie (vật thể có máu, tự bắn).
- Vượt quá số tối đa thì vật **cũ nhất** biến mất.

### 1.2. Tia nối giữa hai vật thể
Tesla A1 / C1 (lưới điện). Một đoạn thẳng giữa hai vật thể; bóng địch chạm đoạn này thì nhận sát thương theo nhịp.
Dựa trên **Dây Âm** của Aria (A3): cùng hàm khoảng cách tới đoạn thẳng `segD`.

### 1.3. Hóa tia sét (bất tử khi lao)
Lôi Minh. Bóng thành tia sét: **miễn sát thương, không va chạm**, lao theo một chuỗi điểm định sẵn, gây sát thương lên mọi bóng địch trên đường.

### 1.4. Ngọc Linh Hồn & Dạng Phù Thủy (hệ chung của 4 thiếu nữ phép thuật)
- Thanh **Ô Uế** 0–100 (màu tím đen, vẽ như viên ngọc dần sẫm lại), bắt đầu 0.
- **Tăng:**
  - +1 cho mỗi 1% máu bị mất.
  - Mỗi lần kích hoạt tiến hóa hàng C: + số ghi ở từng tướng.
- **Giảm:**
  - **Hạt Thanh Tẩy** mọc trên sân mỗi 8s (chỉ bóng có Ngọc Linh Hồn nhặt được): −30.
  - Một số tiến hóa có ghi thanh tẩy.

**Đầy 100 Ô Uế → HÓA PHÙ THỦY** (mỗi vòng tối đa 1 lần):
1. **Biến hình 0.8s:** ngọc vỡ, bóng đứng yên và miễn sát thương, màn hình tối lại.
2. **Kết giới:** một vòng tường tròn bán kính 230 hiện quanh tâm sân. Cả hai bóng bị nhốt bên trong; bóng đang ở ngoài thì bị kéo vào. Mỗi phù thủy có kết giới với hiệu ứng riêng.
3. **Dạng phù thủy 8s:**
   - Bóng to ×1.4, đổi hình và màu.
   - **Nội tại và cả 3 tiến hóa A/B/C của dạng người tạm tắt.** Thay bằng **nội tại phù thủy** và **sức mạnh phù thủy** (chiêu tự kích hoạt theo nhịp).
   - Nhận ít hơn 20% sát thương. **Mất 3% máu tối đa mỗi giây.**
4. **Kết thúc:** kết giới vỡ, trở về dạng người, Ô Uế về 30, **kiệt sức 0.6s** (chậm 50%). Sau đó Ô Uế dừng ở 99 tới hết vòng (không hóa lần nữa).

- Đây là đánh đổi rủi ro / phần thưởng: 8s phù thủy rất mạnh, nhưng tự mất khoảng 24% máu tối đa và để lộ khoảng kiệt sức. Người chơi chọn tiến hóa **thanh tẩy** (an toàn), **chủ động hóa phù thủy** (liều), hoặc **từ chối hóa phù thủy**.
- Chi tiết 4 dạng phù thủy ở **mục 8**.
- Vẽ: biến hình có vết mực loang và tiếng chuông vỡ; kết giới mỗi phù thủy một họa tiết riêng.

### 1.5. Ngưng Thời
Seren.
- Trong thời gian ngưng: **mọi bóng địch, đạn địch, vật thể địch đứng yên**; đồng hồ hiệu ứng của địch cũng dừng.
- Seren vẫn di chuyển. Đạn Seren bắn ra trong lúc ngưng **đứng chờ tại chỗ**, hết ngưng thì đồng loạt bay tiếp.
- Sân phủ lớp màu xám, chỉ Seren và đạn của Seren giữ màu.
- Sau một lần Ngưng Thời, địch **miễn ngưng thời 4s**.

### 1.6. Tua lại
Seren B2 / C3. Lưu **vị trí và máu** của bóng trong 3s gần nhất (mỗi 0.1s một mốc), để tua về. Bản cũ Dr. Caelus cũng cần hệ này.

---

## 2. TESLA — Cột thu lôi *(công trình)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Kỹ sư sấm sét | Cắm cột, địch chạm cột bị giật | 3 | 100 | 1.0 | 1 | 1 | 0.95 | `#7fd4ff` / `#0d2f5a` |

**Nội tại — Cột Thu Lôi**
- Mỗi lần chạm tường, **cắm 1 cột** tại điểm chạm, sát tường (tối đa 4; cột thứ 5 thay cột cũ nhất).
- Cột **tích điện** từ 0 lên đầy trong 3s (vẽ cuộn dây sáng dần).
- Bóng địch chạm cột: nhận **Dame × (1 + 3 × mức điện)**, tức đầy điện là ×4. Cột xả về 0 và địch **Tê Liệt** 0.3s.
- Cột có 15 máu; bóng địch húc cột thì gây Dame lên cột (nhưng vẫn bị giật).
- Tesla chạm thân địch: ×0.7 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Lưới Điện** — hai cột nằm trên **hai tường đối diện** tự nối tia điện. Bóng địch chạm tia: ×0.3 Dame mỗi 0.25s và **giật** (Tê Liệt 0.2s, mỗi bóng 1 lần mỗi 1s) | **Quá Tải** — cột đầy điện chỉ trong 1.5s; chạm cột đầy điện ×5 thay ×4 | **Cuộn Tesla** — cột đầy điện mỗi 2s tự phóng sét vào bóng địch trong 200, ×1 Dame (phóng xong xả về 0) |
| **B** | **Tích Điện Thân** — cứ 3 lần chạm địch: lần chạm kế giật ×2 và tia điện nhảy sang cột gần nhất, làm cột đó đầy điện ngay | **Dời Cột** — cứ 2 lần bị chạm: dịch chuyển tới cột xa địch nhất; cột đó nổ điện quanh bán kính 120, ×1.5 Dame | **Lắp Đặt Nhanh** — cứ 4 lần chạm tường: cắm 2 cột cùng lúc (cột thứ hai ở tường đối diện) |
| **C** | **Bão Điện Từ** — mỗi 12s: 3s mọi cột nối với nhau thành lưới (theo thứ tự cắm, khép vòng), sát thương tia như A1 | **Siêu Dẫn** — sau 6s: tối đa 6 cột, cột không mất máu khi bị húc | **Sạc Ngược** — mỗi lần cột xả điện vào địch, Tesla hồi 3 máu |

**P:** `dmg:2.2, poleMax:4, charge:3, poleX:3, poleHp:15, zap:.3, body:.7, beamX:.3, beamTick:.25, beamZap:.2, beamCd:1, fast:1.5, overX:4, coilT:2, coilR:200, coilX:1, selfN:3, selfX:2, hopN:2, hopR:120, hopX:1.5, twinN:4, stormT:12, stormDur:3, superT:6, poleMax2:6, back:3`

- **Nguồn:** theo ý tưởng của bạn (nội tại cột thu lôi, nhánh nối cột đối diện). Dùng lại vật thể có máu của Roxie và tia nối (Dây Âm) của Aria.
- **Ghi chú:** Tesla mạnh nhất khi nảy tường nhiều và đối thủ buộc phải đi qua giữa sân. A1 Lưới Điện biến sân thành bãi mìn chia ô. Khắc chế: bóng to, nặng đẩy Tesla ra giữa sân; Kính Thật (đánh vật thể ×2) phá cột nhanh.

---

## 3. LÔI MINH — Lôi Phong Thương *(một nhát chí mạng)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thương thần sấm | Cắm 3 giáo, hóa sét lao qua | 3 | 105 | 1.05 | 1 | 1 | 0.95 | `#ffe14a` / `#4a2a00` |

**Nội tại — Lôi Phong Thương**
- Mỗi lần chạm tường, **cắm 1 giáo** tại đó, đánh số **1, 2, 3** theo thứ tự cắm (tối đa 3).
- Đủ 3 giáo: lần chạm tường **kế tiếp** →
  1. **Cảnh báo 0.6s:** hiện đường sét vàng từ Lôi Minh → giáo **3** → giáo **2** → giáo **1**.
  2. Lôi Minh **hóa tia sét bất tử** (mục 1.3), lao theo đúng thứ tự 3 → 2 → 1 với tốc 1600.
  3. Mỗi bóng địch trên đường nhận **×2 Dame** (mỗi đoạn tính riêng, nên một bóng có thể dính 2–3 đoạn).
  4. Tới giáo 1 thì hiện hình lại; cả 3 giáo được thu về, bắt đầu lại từ đầu.
- Chạm địch bình thường: ×0.8 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Phi Thương** — mỗi lần chạm tường **ném giáo** thẳng vào địch thay vì cắm tại chỗ: trúng ×1.2 Dame, giáo cắm xuống **ngay chỗ địch vừa đứng** (đường sét về sau sẽ đi qua đó) | **Thu Thương** — chạm địch: mọi giáo đang cắm **bay về** phía Lôi Minh, xuyên bóng địch trên đường ×0.8 Dame, rồi cắm lại xung quanh Lôi Minh (vẫn giữ số thứ tự) | **Giáo Sấm** — mỗi giáo đang cắm cứ 1.5s phóng tia sét nhỏ vào bóng địch trong 150, ×0.5 Dame |
| **B** | **Lôi Ấn** — cứ 3 đoạn sét trúng địch: địch bị **Tê Liệt** 0.5s | **Tứ Thương** — giữ tối đa **4 giáo**; đường sét đi 4 đoạn (4 → 3 → 2 → 1), mỗi đoạn ×2.5 | **Thu Hồi Khẩn** — cứ 2 lần bị chạm: thu ngay giáo gần nhất và dịch chuyển tới chỗ giáo đó |
| **C** | **Thiên Lôi Giáng Thế** *(tất sát)* — mỗi 14s: **biến mất khỏi sân 1.2s** (không thể bị trúng). Vòng cảnh báo bán kính 130 bám theo địch, khóa ở 0.4s cuối. Rồi **đáp xuống**: ×6 Dame, choáng 1s, mọi giáo đang cắm phóng sét về điểm đáp (mỗi giáo ×1) | **Lôi Thần** — sau 6s: đường sét chạy **2 vòng** qua các giáo | **Thân Sét Bất Diệt** — mỗi lần hóa tia sét hồi 10% máu đã mất |

**P:** `dmg:2.3, spearMax:3, warn:.6, boltSpd:1600, boltX:2, body:.8, throwX:1.2, pullX:.8, sparkT:1.5, sparkR:150, sparkX:.5, sealN:3, sealT:.5, spearMax2:4, boltX2:2.5, fetchN:2, skyT:14, skyHide:1.2, skyR:130, skyLock:.4, skyX:6, skyStun:1, skySpear:1, loopsT:6, loops:2, boltHeal:.1`

- **Nguồn:** theo ý tưởng của bạn (nội tại Lôi Phong Thương; nhánh ném giáo = A1, thu giáo = A2, biến mất rồi đáp xuống = C1 tất sát).
- **Ghi chú:**
  - Cảnh báo 0.6s cho đối thủ thấy trước đường sét để né. Vì thứ tự luôn là 3 → 2 → 1, người xem đoán được và chờ khoảnh khắc nổ.
  - A1 Phi Thương cắm giáo **ngay chỗ địch đứng**, nên đường sét đi qua khu vực địch hay lui tới: mạnh hơn nhưng khó đoán hơn.
  - Khắc chế: Kip và Alice né đường sét; Neo Sắt không giúp được vì đây không phải Đánh Văng.

---

## 4. MIRA — Cung hy vọng *(bắn xa · Ngọc Linh Hồn)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thiếu nữ cung sáng | Tên tách thành mưa sáng | 3 | 90 | 1.05 | 1 | 0.8 | 0.85 | `#ffd6f0` / `#c9446e` |

**Vũ khí quay quanh:** cung ánh sáng, `len` 45, `turn` 1.6s, `hit` 0.3.

**Nội tại — Mũi Tên Hy Vọng**
- Mỗi 1.6s bắn một tên sáng vào địch (tự ngắm), ×0.7 Dame.
- Tên trúng thì **tách** thành 4 tia nhỏ tỏa ra quanh địch, mỗi tia ×0.25. Tia trúng tường thì tan thành hạt sáng.
- **Ngọc Linh Hồn** (mục 1.4). Mira chịu Ô Uế **chậm hơn 25%** (lối an toàn).
- **Dạng phù thủy:** Phù Thủy Ánh Sáng Đảo Ngược (mục 8.1).

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Tên Xuyên Sáng** — tên chính xuyên qua địch và vẫn tách tia | **Tên Dẫn Lối** — tia nhỏ tự đuổi địch | **Ánh Sáng Chữa Lành** — mỗi tia trúng hồi 0.3 máu |
| **B** | **Vòng Tên** — cứ 3 lần bị chạm: bắn 12 tên quanh 360°, mỗi tên ×0.4 | **Hy Vọng Lan Tỏa** — cứ 5 tên trúng: thanh tẩy 15 Ô Uế | **Liên Tiễn** — cứ 2 lần chạm tường: bắn thêm ngay 1 tên |
| **C** | **Nguyện Ước Cuối Cùng** *(+40 Ô Uế)* — mỗi 15s: mưa tên sáng phủ cả sân 2s, mỗi 0.2s một tên rơi vào vị trí địch ×0.6 | **Thiên Sứ Hộ Mệnh** — lần đầu dưới 20% máu: Ô Uế về 0, hồi 20% máu, 1.5s miễn sát thương | **Hy Vọng Tuyệt Vọng** — dạng phù thủy không mất máu nhưng chỉ kéo dài 5s |

**P:** `dmg:2.1, bowLen:45, bowTurn:1.6, bowHit:.3, shotT:1.6, shotX:.7, split:4, splitX:.25, taint:.75, mend:.3, ringN:3, ringK:12, ringX:.4, hopeN:5, hope:15, twinN:2, wishT:15, wishTaint:40, wishDur:2, wishTick:.2, wishX:.6, angelAt:.2, angelHeal:.2, angelSafe:1.5, witchT2:5`

- **Cảm hứng:** thiếu nữ cầm cung ánh sáng, hy vọng, lời nguyện ước cuối cùng.
- **Ghi chú:** bắn xa ổn định, ít rủi ro. Tia tách đánh tốt bóng giả, ụ pháo, cột. Gậy của Wukong và gương của Mirage khắc chế tên chính.

---

## 5. SEREN — Người dừng đồng hồ *(bắn xa · khống chế · Ngọc Linh Hồn)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thiếu nữ ngưng thời | Dừng thời gian, đạn đồng loạt lao tới | 3 | 85 | 1.1 | 1 | 0.8 | 0.85 | `#a7a3c9` / `#1b1836` |

**Nội tại — Khiên Đồng Hồ**
- Bắn súng lục mỗi 1s vào địch (tự ngắm), ×0.6 Dame.
- Cứ **4 lần chạm tường → Ngưng Thời 1.5s** (mục 1.5): Seren vẫn bay và bắn; đạn bắn ra đứng chờ; hết ngưng thì đồng loạt lao tới. Mỗi lần Ngưng Thời **+25 Ô Uế**.
- **Ngọc Linh Hồn** (mục 1.4).
- **Dạng phù thủy:** Phù Thủy Đồng Hồ Vỡ (mục 8.2).

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Bom Hẹn Giờ** — mỗi lần chạm tường đặt 1 quả bom tại đó; bom nổ (bán kính 120, ×1.5) khi Ngưng Thời kết thúc, hoặc sau 4s | **Súng Ba Nòng** — mỗi phát bắn 3 viên tỏa quạt, mỗi viên ×0.35 | **Kim Đồng Hồ** — chạm địch đang bị ngưng thời ×2 Dame |
| **B** | **Tua Lại** — cứ 3 lần bị chạm: tua vị trí và máu của Seren về **2s trước** (mục 1.6) | **Nhịp Kim Giây** — cứ 3 lần chạm tường (thay vì 4) là Ngưng Thời | **Đồng Hồ Vỡ** — cứ 2 lần Ngưng Thời: thanh tẩy 30 Ô Uế |
| **C** | **Mưa Đạn Thời Gian** *(+30 Ô Uế)* — mỗi 14s: Ngưng Thời 1.5s và tự bắn liên thanh 12 viên dồn quanh địch | **Vòng Lặp Vô Tận** — lần đầu vỡ: tua về trạng thái **3s trước** (vị trí và máu) | **Bước Thời Gian** — sau mỗi Ngưng Thời: +40% tốc 2s |

**P:** `dmg:2.0, gunT:1, gunX:.6, stopN:4, stopT:1.5, stopTaint:25, stopImm:4, bombR:120, bombX:1.5, bombLife:4, fanN:3, fanX:.35, frozenX:2, rewN:3, rewT:2, stopN2:3, crackN:2, crack:30, rainT:14, rainTaint:30, rainN:12, loopT:3, stepSpd:.4, stepT:2`

- **Cảm hứng:** thiếu nữ dừng thời gian, khiên đồng hồ, bom, vòng lặp thời gian.
- **Ghi chú cân bằng (quan trọng):** Ngưng Thời là hiệu ứng mạnh nhất game. Giữ ở 1.5s, có miễn 4s sau mỗi lần, và Ô Uế tăng nhanh làm Seren hóa phù thủy sớm (tự mất máu). Chạy `bal()` riêng cho Seren trước khi mở.
- **Khắc chế:** Kip (dịch chuyển trước khi bị ngưng), Áo Choàng Gió (giảm sát thương đạn), bóng húc dí sát để Seren khó chạm tường liên tục.

---

## 6. RINNE — Kiếm lượt xuyên tường *(kiếm khách · Ngọc Linh Hồn)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thiếu nữ kiếm xanh | Chạm tường rồi chém lượt xuyên qua địch | 3 | 100 | 1.2 | 1 | 0.9 | 0.9 | `#6fb8ff` / `#10305e` |

**Hướng mặt:** theo hướng lao. Mặt trước vẽ một thanh kiếm chĩa thẳng (không quay quanh người).

**Nội tại — Kiếm Lượt**
- **Chạm tường:** khựng **0.15s** (Koda bám 0.5s, Rinne nhanh hơn hẳn), rồi **lao** thẳng về phía địch gần nhất với tốc ×3.
- Đường lao **xuyên qua** địch: chém ×1.4 Dame lên mọi bóng địch trên đường, **không bật lại**, bay tiếp tới tường phía sau. Chạm tường đó thì lại khựng 0.15s và chém lượt về.
  → Rinne chém qua lại xuyên địch như con thoi.
- Mỗi bóng địch dính tối đa 1 nhát mỗi lượt lao.
- Chạm thân địch ngoài lúc lao: ×0.6 Dame.

**Nội tại — Tường Kiếm** (chủ động tạo tường để bật nhanh)
- Khi có địch **ngay trước mặt** (trong nón 60°, gần hơn 260) và Rinne đang lao: cắm một **bức tường kiếm** ngay **sau lưng địch**, theo hướng lao (cách địch 90, dài 140, tồn tại 1.2s). Hồi 4s.
- Rinne chém xuyên qua địch → đập vào tường kiếm → khựng 0.15s → **chém lượt ngược lại ngay**. Thành 2 nhát liền mà không phải đợi bay tới tường sân.
- Tường kiếm là **tường thật**: bóng địch cũng nảy vào nó. Đặt đúng lúc thì địch bị kẹt giữa tường kiếm và đường chém.

**Nội tại — Hồi Phục**
- Mỗi lượt chém trúng hồi 2 máu. **Mỗi 1 máu hồi +1 Ô Uế**, nên Rinne hóa phù thủy nhanh nhất.
- **Ngọc Linh Hồn** (mục 1.4); dạng phù thủy ở mục 8.3.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Lượt Kép** — mỗi lượt chém 2 nhát, mỗi nhát ×0.8 Dame | **Tường Kiếm Sắc** — tường kiếm gây ×1 Dame lên bóng địch chạm vào nó | **Vô Ảnh Bộ** — trong lúc lao, Rinne miễn sát thương |
| **B** | **Liên Lượt** — cứ 3 lượt chém trúng liên tiếp (giữa chừng không bị chạm): lượt kế ×2.5 Dame | **Lồng Kiếm** — tường kiếm cắm **2 bức** (trước và sau địch), nhốt địch ở giữa; Rinne bật qua lại 4 lượt rất nhanh. Hồi 6s | **Thân Bất Hoại** — cứ 3 lần bị chạm: hồi 12 máu (vẫn tính Ô Uế) |
| **C** | **Kiếm Vũ Chiều Tà** *(+30 Ô Uế)* — mỗi 12s: 6 lượt chém xuyên liên tiếp từ 6 hướng quanh địch, không cần tường | **Chấp Nhận Bóng Tối** — dạng phù thủy kéo dài 12s và chỉ mất 1.5% máu mỗi giây | **Không Hối Tiếc** — không bao giờ hóa phù thủy (Ô Uế dừng ở 99); bù lại Tường Kiếm hồi 2.5s |

**P:** `dmg:2.2, cling:.15, dashSpd:3, slashX:1.4, body:.6, wallCone:60, wallRange:260, wallGap:90, wallLen:140, wallLife:1.2, wallCd:4, slashHeal:2, healTaint:1, twinX:.8, wallX:1, chainN:3, chainX:2.5, cageCd:6, cageN:4, tankN:3, tank:12, duskT:12, duskTaint:30, duskN:6, embraceT:12, embraceDrain:.015, wallCd2:2.5`

- **Cảm hứng:** kiếm sĩ lao nhanh, tự hồi phục, đánh đổi bản thân rồi sa vào bóng tối.
- **Khác Koda:** Koda bám tường lâu (0.5s), phóng vào địch rồi **va và bật lại**, gây chảy máu. Rinne khựng rất ngắn, **chém xuyên qua** rồi bay tiếp, lại tự tạo được tường để chém liên hoàn.
- **Khắc chế:** bóng to, nặng đứng gần tường (đường lao ngắn, khó tạo tường kiếm); hiệu ứng chặn hồi máu (Tử Huyết của Dracula); Kip dịch chuyển ra khỏi lồng kiếm.

---

## 7. AURELIA — Ruy băng hỏa mai *(công trình · bắn xa · Ngọc Linh Hồn)*
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thiếu nữ ruy băng vàng | Trói bằng ruy băng, hàng súng, đại pháo | 3 | 95 | 1.0 | 1 | 0.9 | 0.9 | `#ffcf5a` / `#7a4a10` |

**Nội tại — Hàng Súng Ruy Băng**
- Mỗi lần chạm tường, ruy băng thả 1 **súng hỏa mai** đứng tại đó (vật thể cắm, mục 1.1; tối đa 5).
- Mỗi súng **bắn 1 phát** khi bóng địch đi qua trước họng (họng hướng ra giữa sân), ×1.2 Dame, rồi biến mất.
- Chạm địch: quấn ruy băng, **trói 0.5s** (mỗi địch 1 lần / 4s).
- **Ngọc Linh Hồn** (mục 1.4).
- **Dạng phù thủy:** Phù Thủy Tiệc Trà (mục 8.4).

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Ruy Băng Dài** — trói 0.8s và kéo địch về phía Aurelia | **Hỏa Mai Tự Ngắm** — súng xoay họng theo địch, không cần địch đi ngang trước họng | **Ruy Băng Chắn** — chạm địch quấn ruy băng quanh mình: giáp 8 trong 3s |
| **B** | **Loạt Đạn** — cứ 5 súng đang đứng: tất cả bắn cùng lúc vào địch | **Lưới Ruy Băng** — cứ 3 lần bị chạm: giăng lưới ruy băng giữa 2 súng gần nhất, địch chạm lưới bị trói 1s | **Trà Chiều** — cứ 4 lần chạm tường: thanh tẩy 25 Ô Uế, hồi 5 máu |
| **C** | **Đại Pháo Ruy Băng** *(+35 Ô Uế)* — mỗi 14s: ruy băng trói địch 1s, triệu đại pháo bắn một phát ×7 Dame (có cảnh báo 0.8s) | **Thao Diễn** — sau 5s: tối đa 8 súng | **Ruy Băng Cứu Rỗi** — lần đầu dưới 25% máu: ruy băng quấn thành kén 1.5s (miễn sát thương), hồi 20% máu |

**P:** `dmg:2.1, gunMax:5, gunX:1.2, bind:.5, bindCd:4, bind2:.8, bindPull:300, aim:1, ribbonSh:8, ribbonT:3, volleyN:5, netN:3, netRoot:1, teaN:4, tea:25, teaHeal:5, cannonT:14, cannonTaint:35, cannonBind:1, cannonWarn:.8, cannonX:7, drillT:5, gunMax2:8, cocoonAt:.25, cocoonT:1.5, cocoonHeal:.2`

- **Cảm hứng:** thiếu nữ dùng ruy băng biến thành súng hỏa mai, đại pháo kết liễu, tiệc trà.
- **Ghi chú:** chạm tường càng nhiều thì sân càng nhiều súng, giống Tesla nhưng súng **bắn một lần rồi biến mất**. Tesla là bãi mìn lâu dài, Aurelia là loạt đạn ngắn hạn. Khắc chế: Kính Thật (đánh vật thể ×2, phá súng nhanh), Bùa Tỉnh Táo (rút ngắn trói ruy băng), bóng dí sát không cho Aurelia chạm tường.

---

## 8. Dạng Phù Thủy
Luật chung ở mục 1.4: 8s, kết giới bán kính 230, nội tại và tiến hóa dạng người tạm tắt, nhận ít hơn 20% sát thương, mất 3% máu tối đa mỗi giây, mỗi vòng 1 lần. Tên và hình phù thủy đều tự đặt.

### 8.1. Mira → **Phù Thủy Ánh Sáng Đảo Ngược**
| Phần | Nội dung |
|---|---|
| Hình | Bóng trắng thành đen, quầng sáng thành vòng gai; cung hóa thành đôi cánh kính vỡ |
| Kết giới | **Giáo đường kính màu:** tường kết giới là kính, mũi tên chạm tường **nảy lại** (tối đa 2 lần) |
| Nội tại phù thủy — **Tia Tuyệt Vọng** | Mỗi tên tách 8 tia đen thay vì 4. Địch trúng 3 tia trong 2s bị **Tuyệt Vọng**: gây ít hơn 30% sát thương trong 3s |
| Sức mạnh phù thủy — **Vòng Gai Sáng** | Mỗi 2s bắn một vòng 10 tên đen quanh 360°, mỗi tên ×0.4 Dame (nảy trên tường kính) |

### 8.2. Seren → **Phù Thủy Đồng Hồ Vỡ**
| Phần | Nội dung |
|---|---|
| Hình | Bóng thành mặt đồng hồ nứt, các bánh răng lơ lửng quanh |
| Kết giới | **Mặt đồng hồ:** kim giờ (dài 200) và kim phút (dài 150) quay quanh tâm kết giới như hai vũ khí quay khổng lồ. Địch chạm kim nhận ×1 Dame và bị đẩy 300 |
| Nội tại phù thủy — **Thời Gian Riêng** | Seren và đạn của Seren nhanh ×1.6. Mọi đạn địch trong kết giới chậm 50% |
| Sức mạnh phù thủy — **Giật Lùi** | Mỗi 2.5s: địch bị **tua về vị trí 1s trước** (mục 1.6) và choáng 0.3s. Tiếng tích tắc ngược báo trước 0.5s |

### 8.3. Rinne → **Phù Thủy Kiếm Mộ**
| Phần | Nội dung |
|---|---|
| Hình | Bóng thành giáp sắt đen, kiếm thành đại kiếm dài gấp đôi, áo choàng rách |
| Kết giới | **Nghĩa địa kiếm:** tường kết giới cắm đầy kiếm. Bóng địch chạm tường kết giới nhận ×1 Dame |
| Nội tại phù thủy — **Đại Kiếm Không Ngừng** | Chạm tường là chém xuyên ngay, **không khựng**, tốc ×4. Mỗi lần chạm tường tự mọc một tường kiếm sau lưng địch (không cần hồi). Ngừng tự hồi máu; thay bằng **hút máu 30%** sát thương gây ra |
| Sức mạnh phù thủy — **Mộ Kiếm Trồi** | Mỗi 3s: cảnh báo 0.5s, 6 thanh kiếm trồi lên từ sàn quanh địch, mỗi thanh ×0.8 Dame |

### 8.4. Aurelia → **Phù Thủy Tiệc Trà**
| Phần | Nội dung |
|---|---|
| Hình | Bóng thành ấm trà vàng khổng lồ, ruy băng tung bay thành tua rua |
| Kết giới | **Phòng tiệc ruy băng:** 12 khẩu súng hỏa mai mọc quanh tường kết giới, **bắn tuần tự** vào địch, mỗi 0.4s một phát ×0.5 Dame |
| Nội tại phù thủy — **Ruy Băng Siết** | Chạm địch: trói 1s (hồi 2s thay 4s), mỗi lần trói gắn **Vết Nứt** 3s |
| Sức mạnh phù thủy — **Mời Ngồi** | Mỗi 3s: ruy băng kéo địch về giữa phòng tiệc (lực 600), ngay vào tầm hàng súng |

### 8.5. Cân bằng dạng phù thủy
- 8s phù thủy tự mất ≈ 24% máu tối đa, cộng 0.6s kiệt sức lúc kết thúc. Đối thủ có cách đáp trả: **né trong kết giới 8s** rồi phản công lúc phù thủy kiệt sức.
- Kết giới nhốt cả hai, nên bóng bắn xa của đối thủ không thả diều được nữa. Đó là điểm mạnh cố ý của dạng phù thủy.
- Nếu mô phỏng thấy quá mạnh: giảm thời gian dạng phù thủy (8s → 6s) trước, giữ mức mất máu.

---

## 9. Đối đầu đáng xem
| Cặp | Vì sao hay |
|---|---|
| Tesla vs Aurelia | Hai bên cùng biến sân thành bãi công trình |
| Lôi Minh vs Harika | Hai nhát chí mạng có cảnh báo, ai né được? |
| Seren vs Lôi Minh | Ngưng thời giữa lúc Lôi Minh đang hóa sét? Luật: tia sét **bất tử** nên không bị ngưng, nhưng giáo thì bị ngưng |
| Rinne vs Dracula | Hồi máu không ngừng gặp kẻ chặn hồi máu |
| Rinne vs Koda | Hai bóng cùng chơi tường: một bên chém xuyên, một bên bám rồi va |
| Phù thủy vs phù thủy | Cả hai cùng đầy Ô Uế: hai kết giới chồng nhau, lấy kết giới hóa sau |
| Mira vs Mirage | Tên sáng gặp gương phản đạn |

## 10. Thứ tự dựng
| Bước | Việc |
|---|---|
| 1 | Hệ **vật thể cắm** (1.1) + **Tesla** (tia nối 1.2 làm ở A1) |
| 2 | **Lôi Minh** — dùng lại vật thể cắm, thêm hóa tia sét (1.3) |
| 3 | Hệ **Ngọc Linh Hồn & Dạng Phù Thủy** (1.4, mục 8) + **Mira** (đơn giản nhất trong 4) |
| 4 | **Aurelia** (vật thể cắm + Ngọc Linh Hồn) |
| 5 | **Rinne** — thêm tường kiếm tạm (dùng lại tường lửa / vòng tường đã có) |
| 6 | Hệ **Ngưng Thời** (1.5) + **Tua lại** (1.6) + **Seren**; cân bằng riêng |

Mỗi tướng xong: thêm vào `HEROES` ở `server.py`, vẽ mặt trong `art.js`, chạy `bal()`.
