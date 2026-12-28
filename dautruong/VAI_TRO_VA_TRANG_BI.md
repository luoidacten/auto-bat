# AUTO BATTLE — 10 VAI TRÒ, ĐÒN PHÉP VÀ TRANG BỊ MỚI

> Tài liệu ý tưởng, **không có code**. Bổ sung cho `THIET_KE_TONG.md` mục 3 (chỉ số) và mục 7 (trang bị). 22 món thường, 8 món kích hoạt và 5 giày ở `THIET_KE_TONG.md` vẫn dùng cùng lúc.
> Mọi con số là khởi điểm, chưa đấu thử. VL = vật lý, PT = phép thuật. SMVL / SMPT = sức mạnh vật lý / phép.

## 1. Mười vai trò, thêm hai vai trò đặc biệt
| Vai trò | Thắng bằng cách | Yếu trước | Chỉ số cần |
|---|---|---|---|
| 🏹 **Xạ Thủ VL** | Đứng xa, đánh thường liên tục, chí mạng | Bị áp sát, nhiều giáp | SMVL, chí mạng, tốc đánh |
| 🔮 **Xạ Thủ PT** | Đánh thường nhanh, mỗi phát kèm Đòn Phép | Bị áp sát, nhiều kháng phép | SMPT, tốc đánh |
| ⚔ **Đấu Sĩ VL** | Đánh lâu ở cự ly gần, vừa đau vừa lì | Bị thả diều | SMVL, máu, hút máu |
| 🩸 **Đấu Sĩ PT** | Đánh lâu, gây phép và hồi lại | Giảm hồi máu, thả diều | SMPT, máu, hút máu phép |
| ⚜ **Đấu Sĩ Hỗn Hợp** *(đặc biệt)* | Đổi qua lại giữa vật lý và phép, đánh vào thứ địch chống kém | Mềm ở vài dạng, địch chống đủ cả hai loại | SMVL và SMPT đều được, máu, tăng tốc chiêu |
| 🗡 **Sát Thủ VL** | Vào nhanh, xả một chuỗi, rút ra | Khống chế, nhiều giáp | SMVL, xuyên giáp |
| 🌘 **Sát Thủ PT** | Đánh lừa, xả chuỗi chiêu rồi chốt bằng Đòn Phép | Khống chế, nhiều kháng phép | SMPT, xuyên phép |
| 💚 **SP Buff** | Hồi máu và khiên **rất lớn**, tăng sức; đổi lại máu gốc thấp nhất. Solo thì buff chính mình và vật triệu hồi | Dồn sát thương, giảm hồi máu, phá khiên | Tăng tốc chiêu, SMPT, một ít máu |
| 💰 **SP DPS** *(đặc biệt)* | Tự gây sát thương khá và **làm đồng đội gây sát thương lớn hơn hẳn**: chí mạng, tốc đánh. Hồi máu và khiên ít. Solo thì tự hưởng phần buff | Bị tách khỏi đồng đội, bị áp sát, thua sớm | SMVL, chí mạng, tăng tốc chiêu |
| 🛡 **SP Tank** | Chịu đòn, khống chế, đẩy vào tường | Sát thương chuẩn, bị thả diều | Máu, giáp, kháng phép |
| 💥 **Pháp Sư Dồn Dame** | Khống chế rồi nổ hết trong 2–3 giây | Hụt chiêu là hết bài | SMPT, xuyên phép |
| 🔥 **Pháp Sư Cấu Rỉa** | Bào máu từ xa bằng nhiều chiêu nhỏ, để lại vùng và vệt cháy | Bị áp sát nhanh, hồi máu nhiều | SMPT, tăng tốc chiêu |

### Khung chỉ số *(cấp 1, mức tăng mỗi cấp)*
Tướng mới phải nằm trong khung này. 81 tướng hiện có giữ số riêng ở từng file đợt.

| Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm |
|---|---|---|---|---|---|---|---|
| Xạ Thủ VL | 1350–1450 +155–165 | 56–62 +3.0–3.5 | 23–27 +3.7 | 30 +1.4 | 0.55–0.80 +2.5% | 3.3–3.6 | 5.8–7 *(Raven 5.5 hoặc 8.5 tùy súng)* |
| Xạ Thủ PT | 1350–1400 +155–160 | 50–54 +2.6–2.9 | 24–25 +3.6 | 30–31 +1.5 | 0.64–0.68 +2.5% | 3.3–3.45 | 5.5–6.5 |
| Đấu Sĩ VL | 1450–1650 +165–180 | 56–70 +3.1–3.9 | 29–33 +3.9 | 31–32 +1.8 | 0.55–0.80 +2.5% | 3.3–3.65 | 1.4–2.4 |
| Đấu Sĩ PT | 1480–1550 +168–170 | 52–56 +2.8–3.0 | 28–31 +3.8 | 31–32 +1.8 | 0.65–0.72 +2.5% | 3.4–3.6 | 1.5–2.2 |
| Đấu Sĩ Hỗn Hợp | 1500–1550 +170–175 | 60–64 +3.5 | 29–31 +3.9 | 31–32 +1.8 | 0.65–0.70 +2.5% | 3.4–3.5 | 1.5–7 *(theo vũ khí)* |
| Sát Thủ VL | 1450–1500 +165–170 | 58–64 +3.2–3.6 | 28–30 +3.6 | 30–31 +1.6 | 0.68–0.78 +2.8% | 3.55–3.7 | 1.3–2.3 |
| Sát Thủ PT | 1380–1420 +160 | 52–54 +2.8–2.9 | 24–26 +3.6 | 30–31 +1.6 | 0.65–0.72 +2% | 3.45–3.5 | 4.8–5.5 |
| SP Buff | 1180–1400 +134–152 *(thấp nhất game, bù bằng hồi và khiên lớn)* | 50–56 +2.6–3.0 | 24–31 +3.8 | 30–34 +1.8 | 0.63–0.65 +1.5% | 3.35 | 5–5.5 |
| SP DPS | 1300–1380 +150–156 | 52–56 +2.6–2.9 | 23–26 +3.7 | 30–31 +1.5 | 0.63–0.68 +2.3–2.5% | 3.35 | 5.5–5.8 |
| SP Tank | 1460–1650 +162–185 | 62–68 +3.2–3.8 | 35–36 +4.2 | 32–33 +2.0 | 0.60–0.68 +1.5% | 3.4–3.5 | 1.7–2.7 |
| Pháp Sư Dồn | 1380–1450 +160 | 52–54 +2.8 | 24–28 +3.6 | 30–31 +1.5 | 0.62–0.72 +1.8% | 3.35–3.45 | 4.8–5.8 |
| Pháp Sư Cấu | 1400–1420 +162 | 52–58 +2.8–3.0 | 22–28 +3.7 | 30–31 +1.5 | 0.63–0.66 +1.7% | 3.35–3.4 | 5–5.5 |

---

## 2. Đòn Phép: đánh thường kèm sát thương phép
**Mọi tướng PT đều có Đòn Phép trong nội tại** *(Aurelion thì không: vũ khí phép của Aurelion biến cả đòn đánh thành phép)*. Mỗi vai trò nhận theo một kiểu, nhiều hay ít khác nhau.

| Vai trò | Kiểu | Phần của đánh thường trong tổng sát thương *(mục tiêu)* |
|---|---|---|
| 🔮 Xạ Thủ PT | **Mỗi đòn**, nhiều | 55–65% |
| 🩸 Đấu Sĩ PT | **Mỗi đòn**, vừa | 35–45% |
| 🌘 Sát Thủ PT | Mỗi đòn ít, **đòn đúng lúc rất đau** | 25–35% |
| 💥 Pháp Sư Dồn | **Đòn kế sau khi dùng chiêu**, đau | 15–25% |
| 🔥 Pháp Sư Cấu | Mỗi đòn ít, hoặc cộng dồn rồi nổ | 20–30% |
| 💚 SP Buff | Mỗi đòn, ít | 15–25% |

**Luật:**
1. Đòn Phép cộng **thêm** vào đánh thường. Phần SMVL gốc vẫn là vật lý *(trừ Alice, Lan, Yuki, Antony, Livor, và Aurelion khi cầm Cung, Thương, Dao Găm: cả đòn là phép)*, phần Đòn Phép giảm theo kháng phép.
2. Đòn Phép **không chí mạng**, trừ Dr. Vector và đòn đầu sau Nhào Lộn của Helsa.
3. Một lần đánh thường chỉ kèm 1 Đòn Phép lên mỗi mục tiêu, dù bắn ra nhiều viên.
4. Đòn Phép hưởng xuyên phép và hút máu phép. Nó **không** tính là chiêu, nên không kích các món ghi "chiêu trúng".
5. Ảo ảnh, lính, ụ, robot không có Đòn Phép.
6. "Đòn kế" giữ được 4s; dùng thêm chiêu thì không cộng dồn.

### Bảng Đòn Phép của 38 tướng
| Tướng | Mỗi đòn thường | Khi đạt điều kiện |
|---|---|---|
| **Mira** | 10 +2/cấp +22% SMPT | Đòn thứ 3 tách 4 tia: thêm 20 +4/cấp +25% SMPT |
| **Dr. Vector** | 12 +2/cấp +30% SMPT | Đòn Phép **chí mạng được**, ×1.5 |
| **Seren** | 12 +2/cấp +28% SMPT | Địch đang bị ngưng thời: ×1.5 |
| **Aurelia** | 8 +1.5/cấp +15% SMPT | Súng gần nhất bắn theo: thêm 25 +5/cấp +20% SMPT |
| **Helsa** | 8 +1/cấp +15% SMPT, cộng 2% máu đã mất của mục tiêu (+0.8% mỗi 100 SMPT) | Đòn đầu sau Nhào Lộn: ×1.5 |
| **Yuki** | 8 +1.2/cấp +18% SMPT | Mỗi Tên Băng trên địch: cả đòn đau hơn 5%, tối đa 25% |
| **Luca** | 10 +2/cấp +18% SMPT | Đang đứng trong Sân Khấu: ×1.4 |
| **Death** | 12 +2/cấp +20% SMPT | Trúng bằng lưỡi liềm: ×1.3 |
| **Dracula** | 10 +2/cấp +20% SMPT | Địch đang bị bám: ×1.3 |
| **Galo** | Người: 8 +1.5/cấp +12% SMPT | Thú: 14 +2.5/cấp +25% SMPT |
| **Gorm** | 8 +1.5/cấp +10% SMPT +0.8% máu tối đa của Gorm | — |
| **Cassia** | 8 +1.5/cấp +15% SMPT, hồi 15% phần này | — |
| **Livor** | Cả đòn là phép, thêm 8 +1.5/cấp +15% SMPT, kèm 1 tầng Ăn Mòn | — |
| **Alice** | 8 +1/cấp +12% SMPT | Đánh từ sau lưng: ×2.5 |
| **Mirage** | 5 +1/cấp +10% SMPT | Đòn kế sau khi lướt hoặc đổi chỗ: 40 +7/cấp +55% SMPT |
| **Euclid** | 6 +1/cấp +12% SMPT | Đòn kiếm thứ 3 trong vùng: 25 +5/cấp +40% SMPT |
| **Cresia** | 5 +1/cấp +10% SMPT | Đòn kế sau khi đổi dạng: 30 +6/cấp +45% SMPT |
| **Dahlia** | 8 +1/cấp +12% SMPT, kèm 1 tầng Độc | Địch đang câm lặng: ×2 |
| **Thanh Phong** | Thuận, Bão Hòa: 6 +1/cấp +12% SMPT | Nghịch: 12 +2/cấp +28% SMPT |
| **Bạch Diệp** | — | Đòn kế sau chiêu (mỗi 2s): 25 +5/cấp +40% SMPT |
| **Dr. Caelus** | — | Địch đang choáng hoặc đứng trong Ma Trận (mỗi 3s): 30 +6/cấp +50% SMPT |
| **Joker** | — | Đòn kế sau khi ném bài (mỗi 2s): 25 +5/cấp +40% SMPT |
| **Antony** | Cả đòn là phép, thêm 15% SMPT | Đang có giáo S1: ném kèm một cây, 18→40 +10% SMPT |
| **Belphegor** | — | Đòn kế sau chiêu (mỗi 2s): 25 +5/cấp +40% SMPT |
| **Grimm** | Cả đòn là phép: 100% SMVL +25% SMPT | Đột Kích từ tàng hình: 35 +7/cấp +50% SMPT |
| **Lazarus** | 5 +1/cấp +10% SMPT | Địch đang bị linh đánh: ×1.5 |
| **Mochi** | 5 +1/cấp +10% SMPT | — |
| **Rannata** | — | Đòn kế sau chiêu (mỗi 2s): 25 +5/cấp +40% SMPT; địch đứng trên ray ×1.3 |
| **Ignatius** | Hỏa Ấn: 1 tầng cháy | Đủ 6 tầng nổ Hỏa Bạo |
| **Roxie** | 6 +1/cấp +12% SMPT | Có ụ trong 4 đv quanh Roxie: ×1.5 |
| **Tesla** | 5 +1/cấp +8% SMPT, kèm 1 Điện | Đủ 4 Điện: giật 40 +8/cấp +30% SMPT |
| **July** | 6 +1/cấp +12% SMPT | Địch đứng trong bụi Lối Mòn: ×2 |
| **Aurum** | 5 +1/cấp +10% SMPT | Bình pha thay cho Đòn Phép ở đòn đó |
| **Olivia** | 25% SMPT | Mỗi 3 đòn hồi 2.5% máu tối đa |
| **Lan** | 5 +1/cấp +12% SMPT | — |
| **Aria** | 4 +1/cấp +8% SMPT | Oktava đang sát địch: ×1.5 |
| **Justus** | 6 +1/cấp +12% SMPT | Địch đứng trong S4: ×1.5 |
| **Lyra** | 6 +1/cấp +12% SMPT | Địch có 2 tầng Thủy Triều: ×1.5 |

**AI:** tướng PT có Đòn Phép phải **chen một đòn thường giữa hai chiêu** khi địch trong tầm. Pháp Sư Dồn không được dùng hai chiêu liền mà bỏ phí đòn kế, trừ khi địch sắp thoát hoặc đủ giết.

---

## 3. Xếp 81 tướng
| Vai trò | Số | Tướng |
|---|---|---|
| 🏹 **Xạ Thủ VL** | 9 | Elara, Zero, Percy, Raven, Jack, Chrono & Neo, Sniper, Minh, Kestrel Dune |
| 🔮 **Xạ Thủ PT** | 6 | Mira, **Dr. Vector**, **Seren**, Aurelia, Helsa, Yuki |
| ⚔ **Đấu Sĩ VL** | 16 | Ryoma, Theron, Florian, Borg, Boran, Wukong, Kazuki, Clint, Harika, Hakari, Kurena, Batter, Classic, Khan, Yamada, Arthur |
| 🩸 **Đấu Sĩ PT** | 7 | Luca, **Death**, **Dracula**, **Galo**, Gorm, Cassia, Livor |
| ⚜ **Đấu Sĩ Hỗn Hợp** | 1 | Aurelion |
| 🗡 **Sát Thủ VL** | 9 | Vesper, Koda, Tsukiyo, Kip, Rinne, Lôi Minh, Zafir, Số 7, Lucy |
| 🌘 **Sát Thủ PT** | 7 | Alice, Mirage, Dahlia, Thanh Phong, Euclid, Cresia, Grimm |
| 💚 **SP Buff** | 7 | Olivia, Aria & Oktava, Justus, Lyra, Victoria *(VL)*, Lan, Mochi |
| 💰 **SP DPS** | 1 | Pactum |
| 🛡 **SP Tank** | 6 | Valerius, Gideon, Ariston, Ratok, Regina, Augustus |
| 💥 **Pháp Sư Dồn Dame** | 6 | Bạch Diệp, Dr. Caelus, Joker, Rannata, Antony, Belphegor |
| 🔥 **Pháp Sư Cấu Rỉa** | 6 | Ignatius, Roxie, Tesla, July, Aurum, Lazarus |

**Năm tướng in đậm gây sát thương phép:**
- **Dr. Vector:** laser là năng lượng. **Seren:** đạn thời gian. **Death:** hắc ám. **Dracula:** huyết thuật. **Galo dạng thú:** axit và độc.

**Lối phụ qua nhánh hoặc trang bị:**
| Tướng | Lối phụ |
|---|---|
| Aurelion | Kiếm, Rìu, Khiên là vật lý; Cung, Thương, Dao Găm là phép. Mang được cả đồ vật lý lẫn đồ phép |
| Tsukiyo | Từ 3 chiêu 🔮 Kỹ Thuật trở lên thành **Sát Thủ PT**; chọn nhẫn đạo cho bốn chiêu trước, rồi mới mua đồ. Đòn Phép chỉ có khi ghép từ 2 chiêu 🔮 |
| Lyra | Lên SMPT và xuyên phép thành **Pháp Sư Cấu Rỉa** |
| Justus | Lên máu và kháng thành **SP Tank** |
| Clint | Lên chí mạng thành **Xạ Thủ VL** tầm ngắn |
| Borg, Boran | Lên máu và giáp thành **SP Tank** |
| Victoria | Lên Cờ Lệnh thành tướng dồn lính, lên chí mạng thành **Xạ Thủ VL** ở thế Lục |

**Chỗ còn mỏng:** Đấu Sĩ VL có 16 người, Sát Thủ VL có 9; các vai trò còn lại có 6–9, trừ hai vai đặc biệt. Tướng mới nên tránh hai vai này.

---

## 4. Trang bị mới
Ngoài 22 món thường, 8 món kích hoạt và 5 giày ở `THIET_KE_TONG.md` mục 7, game có thêm các món dưới đây.

**Luật chống chồng:**
- Nhóm **"đòn kế sau chiêu"** (Kiếm Song Sinh, Kiếm Phù Phép): chỉ mang 1 món.
- **Giảm hồi máu** và **Phá Khiên** không cộng dồn, lấy mức cao nhất. Giảm hồi máu trần 60%.
- Nhóm **"giảm giáp theo tầng"** (Rìu Đồ Tể, Búa Nghiền Giáp): chỉ mang 1 món. **Hút máu phép** từ đồ tối đa 25%.
- Nhóm **"giữ mạng"** (Giáp Sinh Mệnh, Huyết Giáp): chỉ mang 1 món.
- Nhóm **"tích theo trận"** (Huyết Tâm Cổ, Lưỡi Gặt Hồn, Trượng Thời Đại): chỉ mang 1 món. Bán đi là mất hết phần đã tích.
- Món ghi "đồng đội": trong Solo, phần đó áp dụng cho chính mình khi có ghi.

### 4.1. Xạ Thủ VL
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Súng Bão | 2900 | +30 SMVL, +30% tốc đánh | Mỗi đòn trúng +4% tốc đánh, tối đa 6 lần, 3s |
| Khiên Sinh Tử | 2800 | +35 SMVL, +20% chí mạng | Dưới 30% máu: khiên 150 +15/cấp +5% máu tối đa, trong 3s (mỗi 40s) |

### 4.2. Xạ Thủ PT
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Nanh Hư Vô | 3000 | +50 SMPT, +35% tốc đánh | Đánh thường thêm 15 +12% SMPT phép |
| Cung Tinh Tú | 2900 | +55 SMPT, +30% tốc đánh | Cứ đòn thứ 3: Đòn Phép kích thêm 1 lần, 60% sức mạnh |
| Kính Nguyệt | 2700 | +45 SMPT, +30% tốc đánh | Đòn Phép giảm 4% kháng phép mục tiêu, tối đa 5 lần, 5s |

### 4.3. Đấu Sĩ VL
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Giáp Cuồng Chiến | 2900 | +30 SMVL, +400 máu | Dưới 50% máu: giảm 10% sát thương nhận, +10% tốc chạy |
| Búa Tam Hợp | 3000 | +25 SMVL, +20% tốc đánh, +250 máu | Mỗi 5 đòn trúng: đòn kế gây thêm 5% máu tối đa mục tiêu (vật lý) |

### 4.4. Đấu Sĩ PT
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Huyết Thư | 3000 | +60 SMPT, +300 máu | +12% hút máu phép, tính cả Đòn Phép |
| Ma Vực Chùy | 2800 | +55 SMPT, +300 máu | Mỗi giây giao tranh +2% sát thương, tối đa 10%; đủ 10% thì thêm +8% hút máu phép |
| Giáp Phù Văn | 2800 | +45 SMPT, +45 giáp, +200 máu | Nhận SMPT bằng 2% máu tối đa |

### 4.5. Sát Thủ VL
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Vuốt Trăng | 2900 | +45 SMVL, +12 xuyên giáp | Gây trên 25% máu tối đa mục tiêu trong 3s: khiên 100 +12/cấp +4% máu tối đa và +20% tốc chạy 2s (mỗi 20s) |
| Áo Choàng Đêm | 2800 | +40 SMVL, +35 kháng phép | Mỗi 30s chặn 1 chiêu |

### 4.6. Sát Thủ PT
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Kiếm Phù Phép | 3000 | +75 SMPT, +10 tăng tốc chiêu | Sau khi dùng chiêu, đòn đánh kế +40% SMPT phép (mỗi 1.5s) |
| Dao Nguyệt Thực | 2900 | +70 SMPT, +12 xuyên phép | Sau khi lướt, dịch chuyển hoặc hiện từ tàng hình: +12% sát thương phép 2s (mỗi 6s) |
| Hoa Tử Dạ | 3000 | +80 SMPT | Mục tiêu dưới 35% máu: +14% sát thương phép |

### 4.7. SP Buff
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Lư Hương Nhiệt Huyết | 2500 | +45 SMPT, +15 tăng tốc chiêu | Hồi hoặc tạo khiên cho ai (kể cả mình): người đó +20% tốc đánh, đòn đánh thêm 15 +2/cấp phép, 4s |
| Chén Thánh | 2500 | +45 SMPT, +40 kháng phép | Hồi máu và khiên **tạo ra** +18% |
| Cờ Lệnh | 2700 | +300 máu; +30 SMVL **hoặc** +60 SMPT tùy tướng | Vật triệu hồi +25% máu và +20% sát thương |
| Dây Đồng Tâm | 2500 | +350 máu, +15 tăng tốc chiêu | Võ Đài: nhận thay đồng đội 12% sát thương. Solo: khi có khiên giảm thêm 8% sát thương nhận |
| **Chuông Ban Mai** | 2700 | +50 SMPT, +250 máu | Hồi máu và khiên từ chiêu của bạn cộng thêm **3% máu tối đa** người nhận (mỗi người 1 lần mỗi 4s) |
| **Vương Miện Tràn Đầy** | 2700 | +45 SMPT, +15 tăng tốc chiêu, +150 máu | Hồi máu **dư** thành khiên 4s, tối đa 10% máu tối đa người nhận. Khiên tự hết giờ mà chưa vỡ: hồi lại 30% phần còn |
| **Áo Choàng Hộ Giới** | 2600 | +350 máu, +25 giáp, +25 kháng phép | Người nhận khiên của bạn: +15 giáp và kháng phép, kháng hiệu ứng +20% khi khiên còn |
| **Gương Trả Lễ** | 2800 | +70 SMPT, +10 tăng tốc chiêu | Tích 25% lượng hồi và khiên bạn tạo ra, tối đa 80 +14/cấp. Chiêu hoặc đòn thường kế trúng tướng xả hết thành sát thương phép (mỗi 6s) |
| 🕯 **Đồng Hồ Ân Huệ** *(kích hoạt, hồi 45s)* | 2600 | +45 SMPT, +250 máu | Chọn mình hoặc bạn trong 7 đv. 2.5s sau hồi lại **45% lượng máu người đó vừa mất** trong khoảng đó, ít nhất 7% máu tối đa. Không cứu được nếu đã chết |
| 📯 **Tù Và Dẫn Lối** *(kích hoạt, hồi 40s)* | 2600 | +300 máu, +20 tăng tốc chiêu | Mình và đồng đội trong 6 đv: xóa làm chậm và trói, +35% tốc chạy 2s, khiên 60 +10/cấp +6% máu tối đa trong 2.5s |

### 4.8. SP Tank
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Chuông Phán Xử | 2600 | +350 máu, +40 giáp | Kẻ bị bạn choáng, trói hoặc hất tung nhận +8% sát thương 3s |
| Xích Kìm Hãm | 2600 | +350 máu, +40 kháng phép | Chiêu trúng giảm 25% tốc đánh mục tiêu 3s |
| Tường Thành | 2900 | +400 máu, +30 giáp, +30 kháng phép | Dùng chiêu cuối: khiên 12% máu tối đa cho mình và đồng đội trong 5 đv, 3s |

### 4.9. Pháp Sư Dồn Dame
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Nhẫn Bùng Nổ | 3000 | +90 SMPT | Trúng 3 chiêu hoặc Đòn Phép trong 3s: nổ 70 +10/cấp +20% SMPT (mỗi 12s) |
| Cầu Tích Tụ | 2800 | +80 SMPT, +10 xuyên phép | 5s không dùng chiêu: chiêu kế +18% sát thương |
| **Lõi Linh Hải** | 2900 | +55 SMPT, +600 mana | Mỗi chiêu trúng tướng: +8 mana tối đa tới hết trận, tối đa +400 |
| **Giáp Suối Nguồn** | 2600 | +300 máu, +35 giáp, +500 mana | Tụt dưới 35% máu: tiêu 20% mana đang có, nhận khiên bằng đúng số đó cộng 5% máu tối đa, 3s (mỗi 25s) |

### 4.10. Pháp Sư Cấu Rỉa
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Sách Vạn Trang | 2700 | +55 SMPT, +300 mana, +10 tăng tốc chiêu | Mỗi chiêu trúng +4 SMPT tới hết hiệp, tối đa +60 |
| Đèn U Linh | 2800 | +65 SMPT, +20 tăng tốc chiêu | Chiêu trúng địch cách trên 5 đv: +10% sát thương và +15% tốc chạy 1.5s |

### 4.11. Khắc chế, vai trò nào cũng mua được
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Đao Cắt Mạch | 2700 | +40 SMVL, +10 tăng tốc chiêu | Gây sát thương vật lý: giảm 40% hồi máu mục tiêu 3s |
| Sách Nguyền | 2700 | +65 SMPT, +200 máu | Chiêu và Đòn Phép giảm 40% hồi máu mục tiêu 3s |

**Bốn món giảm hồi máu khác** *(cho các vai chưa có món hợp)*
| Món | Vàng | Hợp với | Chỉ số | Nội tại |
|---|---|---|---|---|
| **Nỏ Tẩm Độc** | 2800 | Xạ Thủ VL, PT | +30% tốc đánh, +15% chí mạng; +25 SMVL **hoặc** +45 SMPT tùy tướng | Đòn thường giảm 40% hồi máu 3s; trúng 4 đòn liền thì thành **55%** |
| **Răng Hút Mạch** | 2900 | Đấu Sĩ, Sát Thủ VL | +40 SMVL, +200 máu, +8% hút máu | Sát thương vật lý giảm 40% hồi máu 3s; bạn **hồi bằng 30% lượng bị chặn** |
| **Đèn Dịch Hạch** | 2800 | Pháp Sư, Sát Thủ PT | +70 SMPT, +15 tăng tốc chiêu | Chiêu trúng giảm 40% hồi máu 4s, **lây** sang địch trong 3 đv. Kẻ dính mà được hồi: nhận sát thương phép bằng 25% lượng hồi |
| **Giáp Ôn Dịch** | 2700 | SP Tank, SP Buff, Đấu Sĩ | +400 máu, +40 kháng phép | **Mọi địch trong 4 đv** bị giảm 40% hồi máu, không cần đánh trúng |

**Hai món giảm giáp và phá khiên**
| Món | Vàng | Hợp với | Chỉ số | Nội tại |
|---|---|---|---|---|
| **Búa Nghiền Giáp** | 3000 | Xạ Thủ VL, Đấu Sĩ VL, Sát Thủ VL | +40 SMVL, +15% tốc đánh | Sát thương vật lý lên tướng: −5% giáp, tối đa 5 tầng, 5s. **Phá Khiên 35%** trong 3s |
| **Quyền Trượng Xé Màn** | 3000 | Mọi vai PT | +75 SMPT, +200 máu | Chiêu và Đòn Phép: −10% **giáp và** kháng phép trong 4s. **Phá Khiên 35%** trong 3s |

*Phá Khiên 35%:* khiên mới nhận −35%, sát thương lên khiên đang có +35%.

### 4.12. Giày và trang bị kích hoạt mới
| Món | Vàng | Tác dụng |
|---|---|---|
| 👟 **Giày Tĩnh Tâm** | 1100 | +0.35 tốc chạy, +20 tăng tốc chiêu |
| 🔫 **Súng Ma Thuật** *(kích hoạt, hồi 35s)* | 2600 | +55 SMPT, +20% tốc đánh. Bắn mục tiêu trong 5.5 đv: 120 +30% SMPT phép, chậm 40% trong 1.5s |
| 🏰 **Thành Lũy** *(kích hoạt, hồi 50s)* | 2600 | +300 máu, +30 giáp, +30 kháng phép. Khiên 100 +15/cấp +7% máu tối đa cho mình và đồng đội trong 5 đv, 2.5s |

### 4.13. Tích số: càng đánh càng mạnh
Lúc mới mua yếu hơn món cùng giá, tích đủ thì mạnh hơn hẳn.

**Tích theo trận** *(giữ qua các hiệp, nên mua ở hiệp 1–2)*
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Huyết Tâm Cổ | 2600 | +300 máu, +10 tăng tốc chiêu | Mỗi chiêu trúng tướng +12 máu tối đa. Mỗi hiệp tích tối đa 120, cả trận tối đa **480** |
| Lưỡi Gặt Hồn | 2700 | +30 SMVL, +15% tốc đánh | Mỗi 4 đòn thường trúng tướng +1 SMVL. Mỗi hiệp tối đa 10, cả trận tối đa **40** |
| Trượng Thời Đại | 2700 | +45 SMPT, +200 máu | Sau mỗi hiệp +15 SMPT và +70 máu, tối đa **4 lần** (+60 SMPT, +280 máu) |

**Tích trong hiệp** *(hết hiệp về 0, mua lúc nào cũng được)*
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| Giáp Vảy Rồng | 2700 | +250 máu, +25 giáp, +25 kháng phép | Mỗi lần trúng đòn hoặc chiêu của tướng: +2 giáp và kháng phép, tối đa +40 |
| Móng Săn Mồi | 2800 | +35 SMVL, +10 tăng tốc chiêu | Mỗi chiêu trúng tướng +3 SMVL, tối đa +36 |
| Găng Nhịp Phép | 2800 | +45 SMPT, +25% tốc đánh | Mỗi 3 đòn thường trúng tướng +4 SMPT, tối đa +56 |

### 4.14. Sinh tồn
| Món | Vàng | Chỉ số | Nội tại |
|---|---|---|---|
| 🌿 **Giáp Sinh Mệnh** | 3200 | +250 máu, +30 giáp | **Hồi sinh:** khi chết, hóa kén 2s (không bị chọn, không bị đẩy) rồi sống lại tại chỗ với 25% máu tối đa. 1 lần mỗi hiệp |
| 🩸 **Huyết Giáp** | 3100 | +25 SMVL **hoặc** +50 SMPT tùy tướng, +200 máu, +8% hút máu mọi nguồn | **Chặn chí tử:** đòn chí tử, kể cả kết liễu, để lại 1 máu; 0.5s không nhận sát thương, rồi khiên 15% máu tối đa trong 2.5s. 1 lần mỗi hiệp |
| Giáp Hoãn Tử | 3000 | +25 SMVL, +35 giáp, +10 tăng tốc chiêu | 25% sát thương nhận chuyển thành chảy máu trong 3s. Hạ gục hoặc đẩy địch đập tường thì xóa phần còn lại |
| Vòng Hộ Mệnh | 2800 | +60 SMPT, +40 kháng phép | Dưới 35% máu: khiên 140 +14/cấp +5% máu tối đa, trong 3s và +15% tốc chạy (mỗi 40s) |
| Áo Đá Phiến | 2700 | +400 máu, +30 kháng phép | Một đòn gây trên 12% máu tối đa: giảm 35% sát thương đòn đó (mỗi 8s) |

**Chọn món giữ mạng nào?**
| | Giáp Sinh Mệnh | Huyết Giáp |
|---|---|---|
| Hợp với | SP Tank, SP Buff, Xạ Thủ, Pháp Sư | Đấu Sĩ, Sát Thủ |
| Mạnh khi | Cần thời gian cho chiêu hồi lại | Muốn đánh tiếp ngay, lật kèo bằng hút máu |
| Yếu vì | Địch có 2s đứng chờ sẵn | Hết khiên là lại nguy |

**Luật của hai món:**
- **Rớt vực thì cả hai đều vô dụng.**
- Trong lúc hóa kén, hiệp chưa kết thúc. Địch chết trong 2s đó (vì cháy, độc, vật triệu hồi) thì người hóa kén thắng.
- Hồi chiêu và mana vẫn chạy khi hóa kén; lúc sống lại xóa hết hiệu ứng xấu.
- Đối thủ thấy biểu tượng 🌿 hoặc 🩸 cạnh thanh máu khi món còn dùng được, vỡ đi khi đã dùng.

---

## 5. Bộ đồ gợi ý *(AI mua theo thứ tự này)*
| Vai trò | Giày | Món 1 | Món 2 | Món 3 | Món 4 | Kích hoạt |
|---|---|---|---|---|---|---|
| Xạ Thủ VL | Cuồng Nộ | Vô Cực Cung | Súng Bão | Tên Xuyên Tâm | Khiên Sinh Tử | Cung Phong Thần |
| Xạ Thủ PT | Cuồng Nộ | Nanh Hư Vô | Cung Tinh Tú | Mũ Đại Pháp | Kính Nguyệt | Súng Ma Thuật |
| Đấu Sĩ VL | Thép hoặc Thủy Ngân | Rìu Đồ Tể | Giáp Cuồng Chiến | Huyết Kiếm | Búa Tam Hợp | Rìu Lốc |
| Đấu Sĩ PT | Thép hoặc Thủy Ngân | Huyết Thư | Ma Vực Chùy | Giáp Phù Văn | Quyền Trượng Hư Không | Đai Tên Lửa |
| Đấu Sĩ Hỗn Hợp *(Aurelion)* | Thép hoặc Thủy Ngân | Ma Vực Chùy | Kiếm Song Sinh | Giáp Phù Văn | Giáp Cuồng Chiến | Rìu Lốc |
| Sát Thủ VL | Thủy Ngân | Dao Găm Bóng Đêm | Vuốt Trăng | Kiếm Song Sinh | Lưỡi Hái Tàn Cuộc | Gươm Tàn Bạo |
| Sát Thủ PT | Pháp Sư | Kiếm Phù Phép | Dao Nguyệt Thực | Mũ Đại Pháp | Hoa Tử Dạ | Đồng Hồ Cát |
| SP Buff | Tĩnh Tâm | Chuông Ban Mai | Chén Thánh | Gương Trả Lễ *(Solo)* hoặc Lư Hương Nhiệt Huyết *(Võ Đài)* | Áo Choàng Hộ Giới | Đồng Hồ Ân Huệ |
| SP DPS *(Solo)* | Cuồng Nộ | Vô Cực Cung | Súng Bão | Tên Xuyên Tâm | Khiên Sinh Tử | Cung Phong Thần |
| SP DPS *(Võ Đài)* | Tĩnh Tâm | Vô Cực Cung | Dây Đồng Tâm | Súng Bão | Khiên Sinh Tử | Tù Và Dẫn Lối |
| SP Tank | Thép hoặc Thủy Ngân | Đai Bàn Thạch | Chuông Phán Xử hoặc Xích Kìm Hãm | Tường Thành | Trái Tim Núi | Găng Từ Trường |
| Pháp Sư Dồn | Pháp Sư | Cầu Tích Tụ | Mũ Đại Pháp | Nhẫn Bùng Nổ | Quyền Trượng Hư Không | Đồng Hồ Cát |
| Pháp Sư Cấu | Tĩnh Tâm | Sách Vạn Trang | Mặt Nạ Tro Tàn | Đèn U Linh | Quyền Trượng Hư Không | Đồng Hồ Cát |

**Ngoại lệ theo tướng:**
- **Gideon, Clint:** không tự hưởng tốc đánh, nhưng đổi được thành sát thương. Bỏ Súng Bão, ưu tiên SMVL trước.
- **Raven:** Vô Cực Cung → Tên Xuyên Tâm → Cung Diệt Khổng Lồ → Lưỡi Hái Tàn Cuộc, hợp cả hai súng. Đi Nhánh Trường thì đổi Lưỡi Hái Tàn Cuộc lấy Súng Bão.
- **Sniper:** đánh thường chậm; thay Súng Bão bằng Cung Diệt Khổng Lồ hoặc Lưỡi Hái Tàn Cuộc.
- **Khan:** Huyết Kiếm trước, vì Viêm Hình tự đốt máu; Áo Choàng Tinh Linh nếu địch nhiều phép.
- **Olivia:** Vương Miện Tràn Đầy không cần thiết vì nội tại đã đổi máu dư thành khiên. Bị địch mua giảm hồi máu: chuyển sang đồ khiên (Áo Choàng Hộ Giới, Tù Và Dẫn Lối).
- **Justus, Lyra, Aria:** thiên về khiên, nên thay Gương Trả Lễ bằng Áo Choàng Hộ Giới ở món 3 khi địch đã có đồ giảm hồi máu.
- **Hakari:** nhiều nhát nên tích Búa Nghiền Giáp rất nhanh; không cần quá một món tốc đánh.
- **Lôi Minh:** ưu tiên tăng tốc chiêu để Thu Thương hồi nhanh: Móng Săn Mồi, Lưỡi Hái Tàn Cuộc.
- **Lan:** Trâm Sao vô dụng vì không có mana. Sách Vạn Trang cho +1 lá bùa. Ưu tiên tăng tốc chiêu để bùa hồi nhanh.
- **Antony:** cần mana nhất, vì mana cộng thêm biến thành SMPT và số giáo. Lõi Linh Hải → Sách Vạn Trang → Mũ Đại Pháp → Quyền Trượng Hư Không. Trâm Sao chỉ hoàn mana theo số giáo gốc.
- **Augustus:** mọi chiêu tính theo giáp cộng kháng phép, nên ưu tiên món có cả hai: Tường Thành trước.
- **Livor:** hút máu từ trang bị không có tác dụng. Ma Vực Chùy → Giáp Phù Văn → Quyền Trượng Hư Không → Trái Tim Núi.
- **Pactum:** Vật Sở Hữu cho chí mạng không giới hạn. Mua theo hai hàng SP DPS ở bảng trên; chí mạng quá 80% thì đổi món chí mạng chưa mua thành Cung Diệt Khổng Lồ.
- **Yamada:** Rìu Đồ Tể → Huyết Kiếm → Giáp Cuồng Chiến → Lưỡi Hái Tàn Cuộc.
- **Arthur:** Rìu Đồ Tể → Giáp Cuồng Chiến → Huyết Kiếm → Áo Choàng Tinh Linh, vì hồi máu nhiều.
- **Số 7:** Ma Đao bỏ qua giáp sẵn, không mua xuyên giáp. Lưỡi Hái Tàn Cuộc → Kiếm Song Sinh → Vuốt Trăng → Huyết Kiếm.
- **Lucy:** mua như Xạ Thủ: chí mạng và tốc chạy đều thành Né. Giày Cuồng Nộ → Vô Cực Cung → Súng Bão → Vuốt Trăng → Khiên Sinh Tử; kích hoạt Cung Phong Thần.
- **Grimm:** Kiếm Phù Phép → Dao Nguyệt Thực → Mũ Đại Pháp → Quyền Trượng Hư Không; kích hoạt Đai Tên Lửa.
- **Lazarus:** Cờ Lệnh trước, vì linh là vật triệu hồi.
- **Kestrel Dune:** đã có sát thương chuẩn nên bỏ Tên Xuyên Tâm. Vô Cực Cung → Súng Bão → Cung Diệt Khổng Lồ → Khiên Sinh Tử.
- **Zafir:** Dao Găm Bóng Đêm → Lưỡi Hái Tàn Cuộc → Vuốt Trăng → Kiếm Song Sinh.
- **Cresia:** Kiếm Phù Phép → Dao Nguyệt Thực → Mũ Đại Pháp → Quyền Trượng Hư Không; kích hoạt Đai Tên Lửa.
- **Euclid:** Kiếm Phù Phép → Mũ Đại Pháp → Quyền Trượng Hư Không → Dao Nguyệt Thực.
- **Minh:** đã có 50% chí mạng, nên chỉ mua tối đa **hai** món chí mạng (Vô Cực Cung, Tên Xuyên Tâm), rồi Súng Bão và Cung Diệt Khổng Lồ.
- **Yuki:** Kính Nguyệt thay Cung Tinh Tú nếu đi Nhánh Mưa tên.
- **Helsa:** đi Nhánh Bóng đêm thì đổi Kính Nguyệt lấy Dao Nguyệt Thực.
- **Gorm:** Giáp Phù Văn trước, rồi Huyết Thư; món 4 là Trái Tim Núi thay Quyền Trượng nếu địch ít kháng phép.
- **Regina:** Võ Đài mua Dây Đồng Tâm sớm; Solo ưu tiên Áo Choàng Tinh Linh vì hồi máu và khiên nhiều.
- **Aria, Victoria, Roxie:** món 1 là Cờ Lệnh. Victoria lấy bản SMVL và bỏ các món SMPT.

**AI chọn món tích số và giữ mạng:**
- **Hiệp 1–2** mà đối thủ không ép sớm: đổi món 1 hoặc 2 thành món tích theo trận. SP Tank, Gorm: Huyết Tâm Cổ. Xạ Thủ VL, Đấu Sĩ VL: Lưỡi Gặt Hồn. Pháp Sư, SP Buff: Trượng Thời Đại. **Từ hiệp 3 trở đi không mua mới** nhóm này.
- **Hiệp 4–5** hoặc khi đang bị dẫn: đổi món 4 thành Giáp Sinh Mệnh hoặc Huyết Giáp. **Không mua ở sàn vực** nếu địch có từ 2 chiêu đẩy.
- Tướng đã có cách thoát chết riêng (Valerius, Boran, Regina…): ưu tiên món tăng máu và kháng trước.

**AI đổi món khi thấy:**
| Địch | Mua thay món 3 hoặc 4 |
|---|---|
| Hồi máu nhiều (Olivia, Lan, Regina, Ariston, Dracula, Rinne, Boran, Livor) | **Từ món 2**: Xạ Thủ: Nỏ Tẩm Độc. Đấu Sĩ, Sát Thủ VL: Răng Hút Mạch hoặc Đao Cắt Mạch. Vai PT: Đèn Dịch Hạch hoặc Sách Nguyền. Tank: Giáp Ôn Dịch hoặc Giáp Gai. Cả đội mua **một** món là đủ, trừ khi hai người đánh hai mục tiêu |
| Khiên nhiều (Justus, Lyra, Aria, Regina, Lan, Yuki) | Búa Nghiền Giáp hoặc Quyền Trượng Xé Màn |
| Từ 120 giáp trở lên | Tên Xuyên Tâm hoặc Rìu Đồ Tể |
| Từ 100 kháng phép trở lên | Quyền Trượng Hư Không hoặc Kính Nguyệt |
| Đánh thường là chính | Giày Thép, Giáp Gai, Xích Kìm Hãm |
| Sát thương phép là chính | Giày Thủy Ngân, Khiên Phù Thủy, Áo Choàng Đêm |
| Dồn sát thương trong 2–3 giây | Áo Đá Phiến, Giáp Hoãn Tử hoặc Vòng Hộ Mệnh |
| Đẩy nhiều ở sàn vực | Giày Đinh, Đai Bàn Thạch |

---

**Ước lượng tay** ở cấp 9 với 3 món, chỉ tính đánh thường vào mục tiêu khoảng 85 giáp và 59 kháng phép: Elara khoảng 255 mỗi giây; Mira 239, Dr. Vector 228, Seren 211. Hai loại xạ thủ khá ngang nhau. Chưa tính chiêu và chưa kiểm tra các vai trò khác.

## 6. Khắc chế và ghép cặp
**Solo, xu hướng chung** *(lệch nhẹ, không quá 60–65%)*:
- **Sát Thủ** thắng Xạ Thủ, Pháp Sư Dồn, SP Buff; thua Đấu Sĩ và SP Tank.
- **Đấu Sĩ** thắng Sát Thủ, SP Buff; thua Xạ Thủ biết thả diều và Pháp Sư Cấu.
- **Xạ Thủ** thắng SP Tank, Đấu Sĩ; thua Sát Thủ và Pháp Sư Dồn.
- **SP Tank** thắng Sát Thủ, Pháp Sư Dồn; thua Xạ Thủ.
- **Pháp Sư Cấu** thắng Đấu Sĩ, SP Tank; thua Sát Thủ.

**SP trong Solo:** không có đồng đội thì vẫn phải thắng được. SP Buff thắng bằng sức bền và vật triệu hồi, SP Tank thắng bằng tường và vực.

**Võ Đài, cặp nên thử:**
| Cặp | Vì sao |
|---|---|
| SP Buff + Xạ Thủ PT | Lư Hương tăng tốc đánh, Đòn Phép ra nhiều hơn |
| SP Tank + Pháp Sư Dồn | Khống chế giữ địch trong vùng nổ |
| SP Tank + Xạ Thủ VL | Người chắn, người bắn |
| Đấu Sĩ PT + Đấu Sĩ VL | Địch khó mua đủ cả giáp và kháng phép |
| Hai Sát Thủ khác loại | Dồn một người chết trong 3 giây |
