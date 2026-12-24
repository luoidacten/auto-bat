# BG — TƯỚNG ĐỢT 9: 5 TƯỚNG CUỐI TỪ GAME CŨ

> Bản hướng dẫn thiết kế, không có code. Bộ chiêu lấy gốc từ **Kẻ Đặt Cược** (`NHAN_VAT.md`).
> Thang số theo bản BG đang chạy: sân 1000, bóng chuẩn bán kính 40, tốc gốc 560, bo thu từ giây 6 xuống 400 ở giây 38.
> Số trong dòng **P** là số khởi điểm, chưa chạy mô phỏng.
> Xong đợt này, **cả 40 tướng của game cũ đều đã có bản thiết kế cho BG**.

| Tướng | Lối chơi | Một câu |
|---|---|---|
| **Vesper** | 🌑 Săn từ bóng tối | Vào vùng tối là biến mất, ra khỏi vùng tối là một nhát sau lưng |
| **Justus** | ⛪ Chiếm đất | Ba lần chạm tường vẽ một tam giác Thánh Địa, địch ở trong bị thiêu |
| **Chrono & Neo** | ⏳ Tiếng vọng | Quá khứ của mình lặp lại đúng đường bay và phát bắn 3s trước |
| **Ratok** | ⛓ Vung tạ | Kéo quả tạ sắt sau lưng, móc vào tường để đu vòng cung |
| **Olivia** | 🕊 Hy sinh vì đồng đội | Tự nó yếu, nhưng khi vỡ để lại phước lành cho bóng kế |

---

## 1. VESPER — 🌑 Săn từ bóng tối
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thích khách bóng đêm | Ẩn trong vùng tối, đâm sau lưng | 3 | 85 | 1.15 | 1 | 0.8 | 0.85 | `#3a3a6a` / `#0a0a18` |

**Nội tại 1 — Vùng Tối**
- Trên sân có 2 **Vùng Tối** bán kính 150 trôi chậm, luôn nằm trong bo. Cả hai bên đều thấy.
- Vesper ở trong Vùng Tối thì **Ẩn Thân**: +30% tốc, đạn tự ngắm và Truy Đuổi của địch không tìm thấy cô.
- Ra khỏi vùng, Ẩn Thân còn 1s. Chạm địch hoặc trúng đòn thì lộ ngay.
- **Hiển thị:** người chơi Vesper thấy cô mờ mờ; đối thủ chỉ thấy bụi chân. Hai máy vẫn chạy cùng một mô phỏng, chỉ khác phần vẽ.

**Nội tại 2 — Đâm Sau Lưng**
- Chạm địch từ sau lưng (ngược hướng bay của nó, góc 120°): ×1.4 Dame. Chạm từ hướng khác: ×0.8.
- **Đòn Bất Ngờ:** cú chạm đầu tiên khi đang Ẩn Thân gây ×2.2 Dame dù từ hướng nào, và làm địch choáng 0.4s (choáng mỗi 5s một lần).

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Phi Dao Ảnh Bộ** — chạm tường: ném dao ×0.5 Dame (hồi 4s); trúng thì hiện ra sau lưng địch | **Xuyên Tâm** — chạm địch từ sau lưng: lướt xuyên qua thay vì nảy ra, chém thêm ×0.5 | **Kéo Màn Đêm** — chạm tường: Vùng Tối gần nhất trôi nhanh về phía địch 220 |
| **B** | **Thế Thân** — cứ 3 lần bị chạm: để lại khúc gỗ, dịch chuyển vào Vùng Tối xa địch nhất | **Bóng Dày** — cứ 3 lần chạm tường: thêm 1 Vùng Tối tạm thời tại chỗ chạm, 4s | **Tử Huyệt** — cứ 2 Đòn Bất Ngờ: đòn kế ×3.4 thay vì ×2.2 |
| **C** | **Bão Phi Đao** — mỗi 14s: 12 phi dao tỏa quanh, mỗi dao ×0.3; trúng ít nhất 1 dao thì Vesper hiện ra sau lưng địch và đâm Đòn Bất Ngờ | **Nguyệt Thực** — sau 8s: cứ mỗi 10s, cả sân tối 2.5s, chỗ nào cũng là Vùng Tối | **Kiên Nhẫn** — mỗi giây Ẩn Thân liên tục: Đòn Bất Ngờ +15%, tối đa +75% |

**P:** `dmg:3.8, zoneN:2, zoneR:150, hideSpd:.3, hideOut:1, back:1.4, backDeg:120, side:.8, ambX:2.2, ambStun:.4, ambCd:5, knifeCd:4, knifeX:.5, pierceX:.5, creep:220, logN:3, tmpN:3, tmpT:4, ambN:2, ambX2:3.4, stormT:14, stormN:12, stormX:.3, eclT:8, eclEvery:10, eclDur:2.5, waitX:.15, waitMax:.75`

- **Nguồn:** Đâm Sau Lưng, Phi Dao Ảnh Bộ, Xuyên Tâm, Ẩn Thân & Bóng Đêm Vĩnh Cửu, Bão Phi Đao Tuyệt Diệt, Thế Thân. Bỏ độc và câm lặng vì Dahlia đã giữ hai thứ đó.
- **Khác Tsukiyo:** Tsukiyo trả Nội Năng để ẩn bất cứ lúc nào. Vesper ẩn miễn phí, nhưng **phải ở đúng chỗ** và đối thủ biết chỗ đó ở đâu.
- **Khắc chế:** đòn diện rộng, bóng to nằm lì trong Vùng Tối, bóng đổi hướng liên tục nên khó bắt lưng.

---

## 2. JUSTUS — ⛪ Chiếm đất
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Hộ giáo thánh đình | Vẽ Thánh Địa, thiêu kẻ đứng trong | 3 | 120 | 0.9 | 1 | 1.1 | 1.05 | `#f0d880` / `#5a4210` |

**Nội tại 1 — Thánh Địa**
- Mỗi lần chạm tường, đóng 1 **Dấu Thánh** tại đó. Đủ 3 dấu thì nối thành **tam giác Thánh Địa**, sáng lên 6s.
- Địch ở trong: ×0.12 Dame mỗi 0.25s. Justus ở trong: nhận ít hơn 20% sát thương.
- Hết 6s thì ba dấu biến mất, vẽ lại từ đầu. Trong 6s đó không đóng dấu mới.
- **Chống tam giác quá hẹp:** hai dấu phải cách nhau ít nhất 30% cạnh bo, dấu quá gần thì dời dấu cũ sang chỗ mới. Ba dấu trên cùng một tường không tính, dấu thứ ba phải ở tường khác.
- Dấu trượt theo tường khi bo thu, nên tam giác nhỏ dần cùng sân.

**Nội tại 2 — Đức Tin**
- Thanh 0–100: tự hồi 3/s, mỗi nhịp thiêu trúng +2.
- Đủ 50 và địch đang ở trong Thánh Địa: tiêu 50, **Kiếm Thánh** rơi xuống đầu nó (cảnh báo 0.5s, bán kính 80), ×1.6 Dame, choáng 0.4s.
- Chạm thân địch: ×0.8 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Cổ Ngữ** — chạm địch: +8 Đức Tin; địch đang ở trong Thánh Địa thì đẩy nó **vào tâm** thay vì văng ra | **Tia Phán Quyết** — chạm tường: chiếu tia thánh vào địch 0.6s, ×0.15 Dame mỗi 0.1s (hồi 3s) | **Thánh Quang Hộ Thể** — chạm địch: giáp 6 trong 3s; giáp bị phá thì +10 Đức Tin |
| **B** | **Tam Kiếm** — cứ 3 Kiếm Thánh: lần kế rơi 3 thanh liền nhau, thanh sau đuổi theo chỗ địch đang đứng | **Tứ Giác** — cứ 2 lần Thánh Địa hoàn thành: lần kế dùng 4 dấu, vùng rộng hơn và thiêu mạnh gấp rưỡi | **Ý Chí Kiên Định** — cứ 4 lần bị chạm: chặn trọn cú chạm kế, tỏa sóng bán kính 170 làm chậm 40% 1.5s |
| **C** | **Trận Địa Thanh Tẩy** — mỗi 16s: Thánh Địa mở ngay theo tam giác đều quanh tâm bo, 5s, không cần dấu; địch bên trong không dịch chuyển hay lao được | **Đất Thiêng** — sau 6s: Thánh Địa tồn tại 9s | **Thiên Sứ Hộ Vệ** — lần đầu dưới 25% máu: thiên sứ gánh toàn bộ sát thương trong 2s, rồi hất văng địch gần đó 600 |

**P:** `dmg:3.6, body:.8, sealN:3, sealGap:.3, holyT:6, holyX:.12, holyTick:.25, holyRed:.2, faith:3, faithHit:2, swordCost:50, swordWarn:.5, swordR:80, swordX:1.6, swordStun:.4, runeFaith:8, rayT:.6, rayX:.15, rayTick:.1, rayCd:3, shield:6, shieldT:3, shieldFaith:10, triN:3, quadN:2, quadX:1.5, willN:4, willR:170, willSl:.4, willT:1.5, domT:16, domDur:5, longT:6, holyT2:9, angAt:.25, angT:2, angPush:600`

- **Nguồn:** Đức Tin Cứu Rỗi, Tam Kiếm Trừng Phạt, Thánh Quang Hộ Thể, Tia Phán Quyết, Trận Địa Thanh Tẩy, Ý Chí Kiên Định, Hộ Vệ Thánh Đình.
- **Khác các tướng gần giống:** Rannata đánh bằng **đường** ray, Tesla bằng **tia** nối. Justus đánh bằng cả **mảnh đất** ở giữa.
- **Khắc chế:** bóng nhanh chạy ra ngoài tam giác, Kip dịch chuyển. Càng cuối trận bo càng nhỏ, tam giác càng khó tránh.

---

## 3. CHRONO & NEO — ⏳ Tiếng vọng
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Xạ thủ hai thời đại | Quá khứ lặp lại, bắn cùng hiện tại | 3 | 90 | 1.05 | 1 | 0.9 | 0.9 | `#6ac0ff` / `#123050` |

**Nội tại 1 — Hai Thời Đại**
- Một người, hai khẩu súng, tự ngắm. Cứ **4 lần chạm tường** thì đổi thế; đổi thế là nạp đầy đạn.

| Thế | Súng | Thân |
|---|---|---|
| 🟤 **Chrono** (quá khứ) | 4 viên nặng, mỗi 0.8s, ×0.8 Dame, xuyên qua địch, đẩy 200, nạp 2s | Nhận ít hơn 15% sát thương |
| 🔵 **Neo** (tương lai) | 10 viên nhẹ, mỗi 0.25s, ×0.22 Dame, nạp 1.3s | +20% tốc |

**Nội tại 2 — Tiếng Vọng**
- Mỗi lần đổi thế, một **cái bóng quá khứ** hiện ra ở chỗ Chrono đứng **3s trước**, bay lại **đúng đường** đã bay và bắn lại **đúng lúc** đã bắn, với 45% sát thương. Hết 3s thì tan.
- Đạn của bóng bay theo **hướng bắn cũ**, không ngắm lại. Địch đứng yên một chỗ hoặc quay lại chỗ cũ sẽ ăn đạn hai lần.
- Bóng quá khứ không trúng đòn, nhưng Dahlia chạm vào thì cướp được.
- Chạm thân địch: ×0.5 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Vọng Va Chạm** — chạm địch: bóng quá khứ cũng gây ×0.6 Dame khi bay qua địch | **Chuyển Thế Tự Do** — chạm tường 2 lần là đổi thế, nhưng Tiếng Vọng chỉ lặp lại 1.5s | **Sóng Thời Gian** — chạm địch: thế Chrono đẩy địch 450; thế Neo làm chậm 25% 1.2s |
| **B** | **Hoán Đổi Ảo Ảnh** — cứ 3 lần bị chạm: đổi chỗ với bóng quá khứ (không có bóng thì lùi về chỗ 1.5s trước) | **Giao Thoa** — cứ 8 viên trúng: viên kế bắn cả hai súng cùng lúc, ×2 sát thương | **Nhiệt Hỏa Quá Khứ** — cứ 3 viên của bóng trúng địch: gây Cháy 3s |
| **C** | **Liên Hoa Thời Không** — mỗi 15s: 3s bắn vòng đạn tỏa đều, xen đạn nặng và đạn nhẹ, mỗi đợt xoay lệch thành bông sen; mỗi viên ×0.25 | **Nghịch Lý** — sau 8s: bóng quá khứ gây 75% thay vì 45% | **Vòng Lặp** — lần đầu vỡ: quay về vị trí 3s trước với 15% máu và gọi ngay một Tiếng Vọng |

**P:** `dmg:4.0, touch:.5, stN:4, cMag:4, cRate:.8, cX:.8, cPush:200, cLoad:2, cRed:.15, nMag:10, nRate:.25, nX:.22, nLoad:1.3, nSpd:.2, echoT:3, echoX:.45, echoTouch:.6, stN2:2, echoT2:1.5, waveP:450, waveSl:.25, waveT:1.2, swapN:3, swapBack:1.5, bothN:8, bothX:2, burnN:3, burnT:3, lotusT:15, lotusDur:3, lotusX:.25, paraT:8, echoX2:.75, loopHp:.15`

- **Nguồn:** Hai Thời Đại, Chuyển Thế, Bước Thời Gian (ảo ảnh bất tử tự bắn), Nghịch Lý Thời Gian, Liên Hoa Thời Không, Vòng Lặp Vĩnh Cửu.
- **Dựng:** dùng lịch sử vị trí có sẵn cho Seren (`hist` trong `js/sim5.js`), ghi thêm thời điểm và hướng mỗi phát bắn. Lịch sử đang giữ khoảng 3.2s, vừa đủ.
- **Khác Seren:** Seren dừng thời gian để dồn đạn. Chrono & Neo **để quá khứ bắn tiếp**.
- **Khắc chế:** bóng đổi chỗ liên tục (đạn cũ bay vào chỗ trống), khiên chặn đạn, Dahlia.

---

## 4. RATOK — ⛓ Vung tạ
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Tù nhân xiềng xích | Kéo tạ sắt, đu vòng cung quét cả sân | 3 | 135 | 0.9 | 0.9 | 1.4 | 1.15 | `#8a6a4a` / `#2a1c10` |

**Nội tại 1 — Tạ Sắt**
- Sau lưng Ratok kéo một **quả tạ** bán kính 26, nối bằng xích dài 150. Tạ có quán tính: Ratok đổi hướng thì tạ văng ra ngoài.
- Tạ trúng địch: sát thương theo **tốc độ của tạ**, từ ×0.4 (lê chậm) tới ×1.8 (đang văng), đẩy theo hướng tạ bay. Mỗi 0.6s trúng một lần.
- Tạ chặn được đạn nhỏ và đẩy lùi vũ khí quay của địch. Chạm thân địch: ×0.6 Dame.

**Nội tại 2 — Móc Neo**
- Chạm tường (hồi 3s): móc cắm vào điểm cách tường 170 về phía trong sân. Ratok **đu quanh móc** theo vòng cung nửa vòng trong 0.7s, tốc ×1.5, tạ văng ra ngoài cùng quét một vòng lớn.
- Buông móc thì Ratok bay thẳng theo hướng đang đu, chọn lúc hướng về phía địch trong nửa vòng đó.
- Bị choáng hoặc bám dính lúc đang đu thì tuột móc.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Xích Quấn** — tạ trúng địch khi đang đu: xích quấn địch, kéo nó đu theo rồi quăng 550 lúc buông | **Tạ Lăn** — chạm tường mà không đu: tạ bật khỏi tường về phía địch, tính như tạ đang văng | **Ràng Buộc Thép** — chạm địch: nhận ít hơn 20% sát thương trong 1.5s |
| **B** | **Thiết Phá** — cứ 3 lần tạ trúng: lần kế thêm 5% máu tối đa của địch và choáng 0.5s | **Tử Xích Toàn Phong** — cứ 3 lần bị chạm: xoay tạ hai vòng quanh mình 0.8s, hút địch vào tầm tạ | **Đại Đu** — cứ 2 lần đu: lần kế đu trọn **một vòng rưỡi**, bán kính lớn hơn 30% |
| **C** | **Tàn Phá Thế Giới** — mỗi 15s: ném móc vào chỗ địch (cảnh báo 0.75s, bán kính 140), kéo cả thân bay tới dộng xuống, ×3.5 Dame, hất tung 0.8s | **Xích Dài** — sau 6s: xích dài 210, tạ to thêm 25% | **Bền Bỉ Vô Song** — lần đầu dưới 30% máu: xóa khống chế, hồi 12 máu trong 4s, Móc Neo không cần hồi trong lúc đó |

**P:** `dmg:3.3, body:.6, ballR:26, chain:150, ballLo:.4, ballHi:1.8, ballCd:.6, hookCd:3, hookIn:170, swingT:.7, swingSpd:1.5, wrapToss:550, bindRed:.2, bindT:1.5, smashN:3, smashPct:.05, smashStun:.5, whirlN:3, whirlT:.8, bigN:2, bigArc:1.5, bigR:1.3, endT:15, endWarn:.75, endR:140, endX:3.5, endUp:.8, longT:6, chain2:210, ball2:1.25, toughAt:.3, tough:12, toughT:4`

- **Nguồn:** Ràng Buộc Thép, Thiết Phá, Móc Sắt Rỉ Sét, Tử Xích Toàn Phong, Tàn Phá Thế Giới (cắm móc rồi kéo thân mình bay tới).
- **Khác Death và Kurena:** hai tướng đó móc để kéo địch hoặc kéo thẳng mình tới. Ratok móc vào sân để **đu vòng cung**, và vũ khí chính là quả tạ.
- **Dựng:** dây xích giống dây thun của Aria (`elastic` trong `js/sim.js`) nhưng không co giãn. Khi bo dưới 500, rút xích còn 110 để tạ không kẹt ngoài tường.
- **Khắc chế:** bóng áp sát thân (tạ yếu khi gần), bóng nhanh né lúc Ratok buông móc.

---

## 5. OLIVIA — 🕊 Hy sinh vì đồng đội
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Đại nữ tu | Cầu nguyện, để lại phước lành cho bóng kế | 3 | 100 | 0.95 | 1 | 0.8 | 0.95 | `#fff0c0` / `#8a6a30` |

**Ý tưởng:** ở game cũ Olivia hồi máu cho cả đội. BG đánh 1v1, nhưng mỗi người có **đội 3 bóng ra lần lượt**. Olivia hỗ trợ đồng đội theo cách đó: đánh cầm chừng, gom phước, rồi truyền lại.

**Nội tại 1 — Phước Lành**
- Thanh **Phước** 0–100: mỗi giây sống +1.5, mỗi tia thánh trúng +3, mỗi 1 máu tự hồi +1.
- **Khi Olivia vỡ**, bóng kế của bạn vào sân nhận phước theo thanh lúc đó:
  - Giáp bằng 25% số Phước (đầy thanh là 25 giáp), tồn tại 10s.
  - Từ 50 Phước: thêm +10% sát thương trong 10s.
- Olivia là bóng cuối cùng thì không còn ai để nhận: lần đầu vỡ, cô dùng phước cho chính mình, sống lại với máu bằng 20% số Phước.
- Phước chỉ truyền **1 lần, cho đúng 1 bóng**, không cộng dồn. Ván mới thì về 0.

**Nội tại 2 — Tia Thánh & Cầu Nguyện**
- Mỗi 1.1s bắn tia thánh tự ngắm, ×0.5 Dame.
- 2.5s không bị chạm: quỳ **cầu nguyện**, bay chậm 40%, hồi 2 máu mỗi giây tới khi bị chạm hoặc trúng đòn.
- Chạm thân địch: ×0.5 Dame.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Dây Dẫn Thánh Linh** — chạm địch: xích thánh trói 0.5s (hồi 4s), rồi Olivia bật ra xa | **Thánh Niệm** — chạm tường: tia kế ×1.8 và +5 Phước | **Thánh Hộ Thể** — chạm địch: giáp bằng 8% máu đã mất trong 3s |
| **B** | **Thánh Trận** — cứ 6 tia trúng: vòng thánh dưới chân địch (cảnh báo 0.7s, bán kính 110), ×1.5 Dame, trói 0.8s | **Thanh Trừng** — cứ 3 lần bị chạm: xóa giáp và cường hóa của kẻ chạm, đẩy nó ra 500 | **Cầu Nguyện Vội Vã** — cứ 4 lần chạm tường: hồi ngay 5 máu, không cần quỳ |
| **C** | **Thánh Lễ** — mỗi 14s: vùng bán kính 160 quanh Olivia trong 4s; cô hồi 3 máu mỗi giây trong vùng, địch vào vùng bị thiêu ×0.1 Dame mỗi 0.25s | **Tử Đạo** — phước truyền lại mạnh hơn 60%, nhưng Olivia mất 20% máu tối đa ngay từ đầu trận | **Thánh Linh Ban Phước** — Olivia **thắng** trận và ở lại sân: hồi 25% máu tối đa trước trận kế |

**P:** `dmg:3.6, touch:.5, blessT:1.5, blessHit:3, blessHeal:1, blessSh:.25, blessShT:10, blessNeed:50, blessX:.1, lastHp:.2, rayT:1.1, rayX:.5, prayAt:2.5, praySl:.4, pray:2, bindT:.5, bindCd:4, chantX:1.8, chantB:5, wardPct:.08, wardT:3, fieldN:6, fieldWarn:.7, fieldR:110, fieldX:1.5, fieldRoot:.8, purgeN:3, purgePush:500, hasteN:4, haste:5, massT:14, massR:160, massDur:4, mass:3, massX:.1, martX:1.6, martHp:.2, stayHeal:.25`

- **Nguồn:** Đức Tin Tự Sinh, Dây Dẫn Thánh Linh, Thánh Trận Cứu Rỗi, Thánh Hộ Thể, Thánh Lễ Thanh Trừng, Thánh Linh Ban Phước, Ý Chí Thần Quan (quỳ cầu nguyện).
- **Chiến thuật chọn bóng:** ra Olivia trước rồi đến bóng chủ lực, hoặc giữ cô làm bóng cuối. Đây là tướng đầu tiên làm **thứ tự ra sân** có ý nghĩa.
- **Dựng:**
  - Phước phải đi từ kết quả trận này sang lúc tạo trận sau, giống như máu còn lại của bóng thắng.
  - Khi chơi online, **cả hai máy** phải nhận cùng số Phước trước khi trận sau bắt đầu, nếu không hai mô phỏng sẽ lệch.
- **Cân bằng:** một mình cô chỉ nên thắng khoảng **40–43%**. Đo bằng tỉ lệ thắng **cả ván 3 bóng** có Olivia so với không có, không đo riêng từng trận.
- **Khắc chế:** bóng bám sát liên tục (không cầu nguyện được), hiệu ứng chặn hồi máu, và hạ cô thật nhanh khi thanh Phước còn thấp.

---

## 6. Đối đầu đáng xem
| Cặp | Vì sao hay |
|---|---|
| Vesper vs Dahlia | Hai sát thủ: một người giấu mình trong tối, một người giết giữa ánh đèn |
| Justus vs Vesper | Thánh Địa phủ lên Vùng Tối. Luật: Vùng Tối nằm trong Thánh Địa thì **mất tác dụng ẩn thân** |
| Chrono & Neo vs Dr. Caelus | Một bên lặp lại quá khứ, một bên đoán tương lai |
| Ratok vs Gideon | Tạ sắt gặp đại kiếm: hai vũ khí nặng chạm nhau thì cả hai đảo chiều |
| Olivia vs Dracula | Người hồi máu gặp kẻ hút máu |

## 7. Thứ tự dựng
| Bước | Tướng | Vì sao |
|---|---|---|
| 1 | **Justus** | Dấu cắm trên tường có sẵn từ Tesla, thêm phép thử điểm nằm trong tam giác |
| 2 | **Vesper** | Hai vùng tròn trôi trên sân; phần vẽ khác nhau cho hai người chơi |
| 3 | **Chrono & Neo** | Lịch sử vị trí của Seren, thêm lịch sử bắn |
| 4 | **Ratok** | Vật lý xích và đu vòng cung là phần mới hoàn toàn |
| 5 | **Olivia** | Trận đánh đơn giản, nhưng phải sửa luồng chuyển trận và online |

Mỗi tướng xong: thêm vào `HEROES` ở `server.py`, vẽ mặt trong file `art`, chạy `bal()`.
