# 10 TƯỚNG, HỒI MÁU VÀ KHIÊN, 12 TRANG BỊ — BẢN ĐẦY ĐỦ CHO AI VIẾT CODE

> **File này tự đủ.** Không cần file nào khác để làm những gì ghi ở đây. Mọi thứ ghi ở đây là **trạng thái cuối cùng cần có trong game**.
> Nếu code đang có khác với file này thì **sửa code theo file này**. Chỗ file không nhắc tới thì giữ nguyên.
> Tài liệu mô tả, không có code. Số là khởi điểm, sẽ chỉnh sau khi đấu thử, nên hãy để số ở một chỗ dễ sửa.

**Trong file có gì**
| Phần | Nội dung |
|---|---|
| **A** | Cách đọc số và nghĩa từng từ |
| **B** | Luật hồi máu và khiên |
| **C** | 10 tướng: chỉ số, chiêu, luật chạy từng bước, nhánh, hoạt ảnh, ngoại hình, cách AI chơi |
| **D** | Các tướng khác chỉ đổi máu gốc hoặc lượng hồi, khiên |
| **E** | 12 trang bị |
| **F** | Bài thử |

**Thứ tự làm:** A và B → E → C theo thứ tự trong file → D → chạy F.

---

# PHẦN A — CÁCH ĐỌC

## A1. Cách ghi số
| Ghi | Nghĩa |
|---|---|
| `1 đv` | Bề ngang một tướng. Sân 1v1 khoảng 22 × 16 đv |
| `70→210` *(ở S1, S2, S3)* | Theo cấp chiêu 1 tới 5, tăng đều: 70 / 105 / 140 / 175 / 210 |
| `300/450/600` | Chiêu cuối cấp 1 / 2 / 3 |
| `12 +2/cấp` | 12 cộng 2 nhân với cấp tướng. Cấp 9 là 30 |
| `1250 +140` *(bảng chỉ số)* | Cấp 1 là 1250, mỗi cấp sau thêm 140. Cấp 9 = 1250 + 140 × 8 = 2370 |
| `0.80 +3%` *(tốc đánh)* | Cấp 1 là 0.80 đòn mỗi giây, mỗi cấp sau cộng thêm 3% của 0.80 |
| `+55% SMPT` | Cộng 0.55 × sức mạnh phép |
| `7→5 · 45` | Hồi chiêu 7 giây ở cấp 1, 5 giây ở cấp 5; tốn 45 mana |
| **SMVL / SMPT** | Sát thương vật lý / sức mạnh phép |
| **NT, S1, S2, S3, S4, P** | Nội tại, ba chiêu thường, chiêu cuối, chiêu phụ |
| Nhánh cấp 3, 6, 9, 12 | Tới cấp đó người chơi chọn **1 trong 3** ô của hàng |

## A2. Trạng thái
| Từ | Làm gì |
|---|---|
| **Choáng** | Không đi, không đánh, không dùng chiêu |
| **Hất tung** | Như choáng, thân bay lên; không rút ngắn được |
| **Trói** | Không đi, không lướt; vẫn đánh và dùng chiêu khác |
| **Câm lặng** | Không dùng chiêu; vẫn đi và đánh thường |
| **Chậm x%** | Giảm tốc chạy. Nhiều nguồn chậm: lấy mức mạnh nhất |
| **Suy Yếu** | Gây ít hơn 25% sát thương và chậm 15% |
| **Không thể cản phá** | Miễn choáng, trói, hất tung, câm lặng, đẩy, kéo; vẫn nhận sát thương |
| **Tàng hình** | Địch không thấy, không chọn làm mục tiêu được. Chiêu diện rộng vẫn trúng |
| **Đẩy x đv** | Dời mục tiêu đúng x đv, **không phụ thuộc máu**. Chỉ chiêu mới đẩy. Bị đẩy ra ngoài mép vực là **chết ngay**. Bị đẩy vào tường: choáng 0.5s và mất máu |
| **Lướt** | Tự di chuyển nhanh. Dừng ở tường và mép vực, không tự rớt |
| **Đòn Phép** | Sát thương phép kèm mỗi đòn đánh thường. Không chí mạng, tính 1 lần cho mỗi lần đánh |
| **Hút máu** | Hồi theo % sát thương gây ra |
| **Chuẩn** | Sát thương bỏ qua giáp và kháng phép |
| **Khiên** *(giáp ảo)* | Lớp máu tạm, mất trước máu thật |

## A3. Giảm sát thương
Sát thương nhận = sát thương × 100 ÷ (100 + giáp) với vật lý, hoặc kháng phép với phép.

---

# PHẦN B — HỒI MÁU VÀ KHIÊN

## B1. Công thức
**Lượng = số gốc + hệ số × SMPT (hoặc SMVL) + % × máu tối đa của NGƯỜI NHẬN**

- Người nhận là người được hồi hoặc được khiên, **không phải** người dùng chiêu. Tự dùng cho mình thì chính mình là người nhận.
- Máu tối đa tính cả máu từ trang bị, lấy ngay lúc hồi.

**Ví dụ:** Olivia S2 cấp chiêu 3, có 200 SMPT, đặt lên đồng đội 3000 máu tối đa.
Khiên = 150 *(giữa 80→220)* + 0.45 × 200 + 8% × 3000 = 150 + 90 + 240 = **480**, chưa tính phần "10% máu đã mất".

## B2. Thứ tự tính hồi máu
1. Tính lượng theo công thức B1.
2. Nhân phần tăng của **người dùng** *(ví dụ trang bị Chén Thánh +18%)*.
3. Nhân phần tăng của **người nhận** *(ví dụ Áo Choàng Tinh Linh +20%)*.
4. Nhân `(1 − giảm hồi máu)` nếu người nhận đang bị giảm hồi máu.
5. Cộng vào máu, không vượt máu tối đa. Phần vượt gọi là **hồi dư**; chỉ có tác dụng nếu nội tại hoặc trang bị ghi rõ.

Khiên đi qua bước 1, 2, 3, rồi nhân `(1 − Phá Khiên)` nếu người nhận đang bị Phá Khiên.

## B3. Giới hạn
| Luật | Chi tiết |
|---|---|
| Trần khiên | Tổng khiên trên một người tối đa **50% máu tối đa**. Phần vượt bỏ đi |
| Nhiều khiên cùng lúc | Khiên sắp hết giờ bị trừ trước |
| Giảm hồi máu | Nhiều nguồn: lấy mức cao nhất, không cộng. Trần 60%. Áp dụng cho hồi máu và hút máu; không áp dụng cho khiên và máu nhận lúc hồi sinh |
| Phá Khiên 35% | Khiên **mới nhận** ít đi 35%; sát thương **lên khiên đang có** tăng 35%. Lấy mức cao nhất, không cộng |
| Cuối hiệp | Từ giây 75: mọi hồi máu và khiên mới giảm 60%, nhân sau cùng |

---

# PHẦN C — MƯỜI TƯỚNG

**Cách dùng:** bảng chiêu nói *làm gì, bao nhiêu*. Mục **Luật chạy** nói *xảy ra theo thứ tự nào* và các trường hợp dễ sai.

---

## C1. OLIVIA — Nữ tu ban phước
*Người mỏng, phép dày. Muốn thắng phải cắt được dòng máu.*

### Chỉ số
| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Olivia** | SP Buff | 1250 +140 | 52 +2.8 | 27 +3.8 | 32 +1.8 | 0.63 +1.5% | 3.35 | 5.5 | Mana 400 +48 | `#ffe9a0` |

### Chiêu
| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Thánh Ý** | 15 | Tự nhận khiên phép 60 +10/cấp +5% máu tối đa. **Đòn Phép:** đòn thường là tia sáng, thêm 25% SMPT. Mỗi 3 đòn trúng: hồi 2.5% máu tối đa. **Ân Huệ Tràn:** phần hồi máu dư thành khiên 3s, tối đa 12% máu tối đa |
| S1 | **Dây Dẫn Thánh Linh** | 12→9 · 55 | Lên địch 7 đv: 75→215 +55% SMPT, trói 0.9→1.3s, và **Olivia hồi một nửa** lượng hồi bên. Lên đồng minh: hồi 80→220 +45% SMPT +6% máu tối đa và kéo về cạnh |
| S2 | **Thánh Hộ Thể** | 14→10 · 60 | Khiên 80→220 +45% SMPT +8% máu tối đa, cộng 10% máu đã mất, 3s; vỡ hoặc hết giờ nổ 2.5 đv 50→150 +35% SMPT, **cộng 25% lượng khiên đã đỡ**. Võ Đài: cả đồng minh trong 5 đv |
| S3 | **Thánh Lễ** | 13→10 · 60 | Vùng 3.5 đv 4s: hồi 2→3.2% máu tối đa mỗi giây, +15% sát thương; địch bên trong **mất khiên và tăng tốc**, nhận 80→240 +60% SMPT |
| S4 | **Ban Phước** | 110/95/80 · 100 | Hồi 220/330/440 +65% SMPT +12/15/18% máu tối đa (tổng +30% nếu dưới 40% máu), +30% tốc chạy 3s, không thể cản phá 1.5s. Võ Đài: cả đội |
| P | **Ý Chí Thần Quan** | 20 | Cầu nguyện tối đa 2.5s: mỗi giây hồi 4% máu, 8% mana. Bị tướng đánh là ngắt |

### Luật chạy
| Thông số | Giá trị |
|---|---|
| Đạn S1 | Bay 18 đv/giây, rộng 0.5 đv, dừng ở mục tiêu đầu tiên |
| Kéo đồng minh (S1) | Kéo về cách Olivia 1.5 đv, trong 0.4s |
| Vùng S3 | Đứng yên tại chỗ đặt, tâm trong 6 đv, tính mỗi 0.5s |

1. **Nội tại, khiên:** cứ 15s tự nhận 1 lần, tồn tại tới khi vỡ. Chỉ chặn sát thương phép. Lần đầu ở ngay đầu hiệp.
2. **Nội tại, đếm đòn:** đếm đòn thường **trúng tướng**. Đòn thứ 3 hồi rồi đếm lại từ 0. Đòn trượt không làm mất đếm.
3. **Ân Huệ Tràn:** mọi hồi dư do **chiêu và nội tại của Olivia** gây ra, trên bất kỳ ai, thành khiên 3s. Tổng khiên loại này tối đa 12% máu tối đa người đó. Thêm lần nữa thì cộng vào và đặt lại 3s.
4. **S1** chọn một mục tiêu, địch hoặc bạn:
   - Trúng địch: gây sát thương, trói, và **Olivia** hồi một nửa lượng `80→220 +45% SMPT +6% máu tối đa của Olivia`.
   - Trúng bạn: bạn hồi trọn lượng đó, rồi bị kéo về cạnh Olivia. Bạn đang không thể cản phá thì vẫn hồi, không bị kéo.
   - Trượt: không ai hồi.
5. **S2:** ghi lại số sát thương khiên này đã đỡ. Vỡ hoặc hết 3s thì nổ quanh **người mang**: `50→150 +35% SMPT + 25% lượng đã đỡ`, sát thương phép. Người mang chết trước: không nổ.
6. **S3:** người trong vùng rời ra thì mất hồi ngay. "+15% sát thương" cho Olivia và đồng minh đang đứng trong vùng. Địch **bước vào** thì mất hết khiên và tăng tốc đang có; đứng trong vùng vẫn nhận khiên mới được, trừ khi có nhánh Thanh Trừng. Sát thương chia đều cho 8 nhịp.
7. **S4:** tác dụng tức thì. Đang bị choáng hoặc câm lặng thì không bấm được. Điều kiện "dưới 40% máu" xét **trước** khi hồi, riêng cho từng người; đúng thì nhân cả lượng hồi với 1.3.
8. **P:** đứng yên cầu nguyện, tính mỗi 0.5s. Bị tướng gây sát thương hoặc khống chế thì ngắt, vào hồi đủ 20s. Tự đi hoặc dùng chiêu khác cũng ngắt.

### Nhánh
| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Xuyên Thấu:** đòn thường −12% kháng phép 3s | **Thánh Ý:** khiên nội tại +40% | **Thanh Tịnh:** P thêm 1.5% máu mỗi giây |
| **6** | **Kháng Bộc Phá:** có khiên S2 giảm 10% sát thương | **Thần Phạt:** S1 thêm 40% sát thương nếu địch thử lướt lúc bị trói | **Vội Vã:** P chỉ cần 1.5s |
| **9** | **Thanh Trừng:** kẻ trong S3 không nhận khiên mới 2s | **Cuồng Tín:** đứng trong S3 hút máu 12% mọi nguồn | **Cứu Rỗi:** khiên S2 nổ choáng 0.5s |
| **12** | **Tối Cao:** S4 mở thêm một Thánh Lễ dưới chân | **Phán Xét:** hồi máu dư thành sát thương chuẩn 30% quanh mình | **Hy Sinh** *(Võ Đài)*: khi gục, đồng minh hồi 25% máu, +15% sát thương 8s |

### Hoạt ảnh
| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Chuông nhỏ rung | Hạt sáng vàng | Vòng sáng nhỏ |
| S1 | Chuỗi hạt quấn tay | Dây sáng bay | Chuỗi hạt khóa chân; đồng minh thì kéo nhẹ |
| S2 | Ôm ngực | Vỏ sáng hoa huệ | Nổ cánh hoa trắng |
| S3 | Rung chuông | Thảm nến tròn mọc | Khiên địch bong như giấy |
| S4 | 0.4s, cánh sáng mở | Cột sáng ấm | Mưa lông vũ |

### Ngoại hình
Khung **Gọn**, nữ. Màu `#ffe9a0` / `#ffffff` / `#6a8ac0` / tóc nâu mật bím một bên `#b98a52`.
- 🔑 Khăn trùm trắng viền vàng 〰 · trượng trắng có vành hào quang và **chuông** · chuỗi hạt to quấn tay trái 〰
- **Đồ:** áo dòng trắng dài xòe chuông, tạp dề xanh nhạt. Mắt tròn ấm.
- **Điệu bộ:** bước nhỏ, hai tay ôm trượng; đánh thì nhắm mắt lắc chuông.

### Cách AI chơi
**🤖 Tự chơi** — Cự ly 5 đv, đánh **trong vùng S3 của mình**. Chuỗi: S1 trói → S3 đặt giữa hai người → đánh thường. S2 khi dưới 70% và địch xả chuỗi, đứng gần để vụ nổ trúng địch. S1 lên địch cũng là chiêu hồi máu, đừng để dành. P chỉ khi địch ở xa trên 8 đv hoặc bị trói. S4 khi dưới 40%, không chờ dưới 15%. Võ Đài: đứng sau đồng đội 3 đv, ưu tiên cứu.
**👁 Gặp Olivia** — Olivia **máu gốc thấp**, sống nhờ hồi và khiên: mang Thiêu Đốt, đồ giảm hồi máu hoặc phá khiên. Dồn sát thương lúc S2 và S4 vừa dùng xong. Kéo giao tranh **ra ngoài thảm nến**. Thấy quỳ cầu nguyện: ngắt ngay bằng bất cứ đòn gì. Võ Đài: giết Olivia trước.

---

## C2. KHAN — Cơn Thịnh Nộ của Lửa
*"Ta sẽ bảo vệ gia đình mình." Càng giận càng mạnh, giận quá thì không còn là mình.*

### Chỉ số
| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Khan** | Đấu Sĩ VL | 1560 +176 | 64 +3.6 | 31 +3.9 | 32 +1.8 | 0.66 +2.5% | 3.5 | 2.2 | Thịnh Nộ 0–100 | `#9a1f24` |

### Chiêu
#### Dạng thường: đại kiếm xích
| Ô | Hồi | 🌪 Phong *(dưới 50 Nộ)* | 🔥 Hỏa *(từ 50 Nộ)* |
|---|---|---|---|
| NT | — | **Thịnh Nộ Trong Tâm:** đòn trúng +5 Nộ, chiêu trúng +8, bị đánh +3. 5s không giao tranh thì tụt 5 mỗi giây. Mỗi 10 Nộ: +2% chí mạng, +2% tốc đánh, +0.8% tốc chạy, +1% sát thương | Mọi đòn và chiêu gây **Cháy** 3s: mỗi giây 8 +1.5/cấp +5% SMVL (phép), không cộng dồn |
| S1 | 7→5 | **Phong Trảm:** chém ngang rộng 120°, xa 3 đv: 70→200 +70% SMVL, rồi **kiếm khí** hình lưỡi liềm bay tiếp tới 7 đv, rộng 2 đv, xuyên địch: 50→150 +50% SMVL. Đã dính nhát chém thì kiếm khí chỉ còn 40% | **Hỏa Trảm:** kiếm khí thành **hình chữ thập lửa** bay tới 8.5 đv, 65→185 +60% SMVL (đã dính nhát chém: 40%) |
| S2 | 14→11 | **Phá Phong:** ① đập kiếm quanh 2 đv, 40→110 +35% SMVL, hất tung 0.4s, Khan bật lên 0.8s. ② Chọn điểm đáp trong 5 đv: 60→170 +50% SMVL trong 2 đv, hất tung 0.5s | **Hỏa Diệt:** đáp xuống thì cắm kiếm, rút ra xoay 360° rộng 3 đv, thêm 50→140 +40% SMVL |
| S3 | 13→10 | **Phong Bộ:** lướt 4 đv, khiên 60→180 +30% SMVL +5% máu tối đa, trong 2s | **Hỏa Ảnh:** hút địch trong 3 đv phía trước, lướt vào xoay kiếm choáng 0.6s; cùng khiên đó và **miễn khống chế 1s** |
| S4 | 120/105/90 | **Thẩm Phán:** cần từ 30 Nộ. Báo 0.5s, cắm đại kiếm xuống đất: 150/225/300 +60% SMVL trong 2.5 đv, rồi vào **Viêm Hình** | như bên |

**100 Nộ: Mất Kiểm Soát.** Khan tự lao vào đánh địch gần nhất, **không dùng được chiêu, phép, trang bị**, không nghe lệnh. Trong lúc đó +30% tốc đánh, giảm 15% sát thương nhận. Nộ tụt 15 mỗi giây, về 40 thì tỉnh lại (4s). Khan không tự chạy xuống vực, nhưng vẫn bị đẩy xuống được.

#### Viêm Hình: song dao lửa *(tối đa 15s)*
- +15/22/30% SMVL và tốc đánh, +15/25/35 giáp và kháng phép, +10% tốc chạy. Mọi đòn đều gây Cháy.
- Mất **2.5% máu tối đa mỗi giây**. Còn dưới 10% máu thì tự trở lại dạng thường, nên không tự chết vì nó.
- **Xích Thẩm Phán trói chính Khan**, không trói địch. Khan bị nối với đại kiếm, đi quá **6 đv** thì bị xích kéo lại tâm. Thanh Nộ bị khóa, không Mất Kiểm Soát. Hết dạng: còn 30 Nộ.
- **Cái giá:** trở về dạng thường **bằng bất kỳ cách nào** (hết giờ, còn dưới 10% máu, dùng Ràng Buộc) thì Khan bị **Suy Yếu 5s**.

| Ô | Hồi | Tác dụng |
|---|---|---|
| S1 | 6→4.5 | **Phi Dao:** hai dao bay hai vòng cung, gặp nhau ở 5 đv. Mỗi dao 40→110 +40% SMVL; điểm gặp nổ 1.5 đv: 60→160 +50% SMVL, choáng 0.6s. Dao về tay sau 1.2s; trong lúc đó Khan **đấm tay không**: tầm 1.5, −20% sát thương |
| S2 | 8→6 | **Hỏa Bộ:** lướt 2.5 đv, +25% tốc chạy 3s. 3 đòn kế xoay tròn 2.2 đv, +15→35% sát thương, hút máu 15% |
| S3 | 9→7 | **Liên Thích:** đâm tới 3 đv: 50→130 +45% SMVL. Trúng thì dùng lại được trong 2s, tối đa **2/2/3/3/4** lần, mỗi lần sau 80% sát thương |
| S4 | một lần | **Thẩm Phán – Ràng Buộc:** chỉ mở khi đã ở Viêm Hình **đủ 10s**. Lao vào địch trong 4 đv, loạn trảm 1.2s, địch bị giữ chân trong lúc đó: 325/475/625 +130% SMVL. Chém xong, xích siết lại **kéo Khan về đại kiếm**: Viêm Hình kết thúc, Khan bị **choáng 1s** và Suy Yếu 5s. Lúc bị kéo Khan không thể bị đẩy |

### Luật chạy
| Thông số | Giá trị |
|---|---|
| Nhát chém S1 | Quạt 120°, bán kính 3 đv, gây sát thương ngay |
| Kiếm khí Phong | Lưỡi liềm rộng 2 đv, xuất phát cách Khan 1 đv, bay 16 đv/giây, tan ở cách Khan **7 đv** |
| Kiếm khí Hỏa | Chữ thập rộng 2 đv, bay 18 đv/giây, tan ở **8.5 đv**, gây Cháy |

**Kiếm khí của S1, từng bước:**
1. Bấm S1. Ghi lại số Nộ **lúc bấm** để biết là bản Phong hay Hỏa.
2. Lấy đà 0.2s, chém quạt: mọi địch trong quạt nhận sát thương nhát chém. Ghi nhớ những địch này.
3. Cùng lúc, kiếm khí bay ra theo hướng chém và xuyên mọi địch. Mỗi địch trúng tối đa 1 lần.
4. Địch **đã bị ghi nhớ** ở bước 2: kiếm khí chỉ gây 40%. Địch chưa dính nhát chém: đủ 100%.
5. Cả lần dùng S1 cộng Nộ **một lần** 8 điểm, dù trúng mấy người hay mấy phần.
6. Kiếm khí bị tường và cột chặn, bị màn chặn đạn phá. Nó không đẩy.
7. Trong Viêm Hình, S1 là Phi Dao, **không** có kiếm khí.

#### Trạng thái
| Trạng thái | Vào khi | Ra khi |
|---|---|---|
| **Phong** | Nộ dưới 50 | Nộ đạt 50 |
| **Hỏa** | Nộ từ 50 | Nộ xuống dưới 50, hoặc đạt 100 |
| **Mất Kiểm Soát** | Nộ chạm 100 | Nộ về 40, chuyển thẳng sang Phong |
| **Viêm Hình** | S4 cắm kiếm xong | Hết 15s, máu dưới 10%, hoặc dùng Ràng Buộc |
| **Suy Yếu** | Rời Viêm Hình bằng cách nào cũng vậy | Sau 5s |

#### Các luật khác
1. **Bản chiêu chốt lúc bấm.** Bấm S2 lúc 49 Nộ thì cả hai giai đoạn là Phong, dù giữa chừng lên 50.
2. Chiêu diện rộng trúng nhiều người chỉ cộng 8 Nộ **một lần mỗi lần dùng**. S1: nhát chém và kiếm khí tính là một lần. Kiếm khí xuất phát từ mép nhát chém ngay khi chém, xuyên địch, bị tường và cột chặn, bị màn chặn đạn phá; bản Phong hay Hỏa chốt lúc bấm. S2 tính cả hai giai đoạn là một lần.
3. **Chạm 100 giữa lúc đang ra chiêu:** làm xong chiêu rồi mới Mất Kiểm Soát.
4. **Mất Kiểm Soát:** mục tiêu là địch gần nhất nhìn thấy được, xét lại mỗi 0.5s. Không có mục tiêu thì đứng gầm. Không nhận thêm Nộ. Di chuyển tự động dừng ở mép vực. Vẫn bị choáng, đẩy; Nộ vẫn tụt trong lúc bị khống chế. Lệnh người chơi bị từ chối, **không tốn lượt**.
5. **S4** cần từ 30 Nộ và không ở trạng thái Mất Kiểm Soát. Bị choáng trong 0.5s báo: hủy, hoàn nửa hồi.
6. Vào Viêm Hình: hồi chiêu của **bộ chiêu mới** bắt đầu ở 0. Hồi chiêu bộ cũ vẫn chạy ngầm.
7. **Tự đốt máu:** 2.5% máu tối đa mỗi giây, trừ thẳng vào máu, không qua khiên, không kích phản đòn, không tính là "bị đánh", không bao giờ tự giết.
8. **Dây xích:** đo từ Khan tới đại kiếm.
   - Tự đi hoặc lướt: dừng ở mốc 6 đv, không bị giật.
   - Bị địch đẩy, kéo vượt 6 đv: sau khi quãng đẩy kết thúc, xích kéo lại tới cách kiếm 3 đv trong 0.4s. Bị đẩy ra **ngoài mép** thì rớt trước khi xích kịp kéo.
   - Dịch chuyển bằng Tốc Biến cũng không vượt được 6 đv.
   - Đại kiếm không bị phá, không bị đẩy, không chặn đường.
9. **Phi Dao:** còn dao trên không thì đánh thường là đấm. Đổi về dạng thường lúc dao đang bay: dao biến mất. Một địch trúng cả hai dao thì chịu cả hai, nhưng chỉ choáng 1 lần.
10. **Liên Thích:** mỗi lần dùng lại phải trúng lần trước, trong 2s. Trượt là kết thúc và vào hồi.
11. **Ràng Buộc**, theo thứ tự: lao tới → 1.2s loạn trảm, địch bị giữ chân → tắt Viêm Hình → xích kéo **Khan** về đại kiếm trong 0.4s (không thể bị đẩy) → Khan choáng 1s **đồng thời** Suy Yếu 5s → đại kiếm về tay. Địch chết giữa chừng: vẫn làm đủ các bước sau. Khan bị choáng lúc đang chém: ngừng chém, vẫn trả đủ giá. Mục tiêu bất tử: vẫn chém, không giết.
12. Choáng 1s này **không** rút ngắn, không xóa được.
13. Rời dạng: Nộ đặt về 30, tức là trở lại bản Phong.

### Nhánh
| Cấp | Nhánh 1 *(Kiềm Chế)* | Nhánh 2 *(Bùng Nổ)* | Nhánh 3 *(Xiềng Xích)* |
|---|---|---|---|
| **3** | **Hít Sâu:** S3 trúng địch giảm 15 Nộ, hồi 4% máu | **Dễ Nổi Giận:** mỗi hiệp bắt đầu với 30 Nộ | **Xích Dài:** tầm đánh dạng thường +0.4 |
| **6** | **Giữ Lửa:** từ 50 tới 80 Nộ giảm 8% sát thương nhận | **Hỏa Ngục:** Cháy cộng dồn 2 tầng | **Móc Xích:** kiếm khí Hỏa Trảm kéo địch lại 1.5 đv |
| **9** | **Vì Gia Đình:** đồng minh trong 5 đv dưới 35% máu thì Khan +15% sát thương và tốc chạy. Solo: tính khi chính Khan dưới 35% | **Cuồng Nộ:** Mất Kiểm Soát hút máu 15% | **Xích Níu:** đang ở Viêm Hình mà rớt vực thì xích kéo lên 1 lần, mất 20% máu, hết Viêm Hình |
| **12** | **Tỉnh Táo:** không bao giờ Mất Kiểm Soát, Nộ dừng ở 95; thưởng của Nộ còn 80% | **Lửa Thật:** Viêm Hình không giới hạn 15s, mất 3.5% máu mỗi giây | **Thẩm Phán Kép:** Ràng Buộc mở sau 7s, chém cả địch thứ hai trong 3 đv; Khan bị choáng còn 0.5s |

### Hoạt ảnh
| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Thanh Nộ | 0: xích xám | 50: xích đỏ rực, tóc dựng thêm, tàn lửa | 100: mắt trắng, thở khói, viền người rung |
| S1 | Kéo kiếm lê đất | Kiếm quét, lưỡi liềm gió trắng tách khỏi kiếm bay đi / chữ thập lửa bay xoay chậm | Khựng mạnh, xích leng keng |
| S2 | Hai tay giơ quá đầu | Đất nứt, người bật theo xích | Hố lửa, vòng xoay đỏ |
| S3 | Hạ vai | Vệt gió / bóng lửa để lại phía sau | Địch bị cuốn vào vòng kiếm |
| S4 | Quỳ một gối, cắm kiếm | Xích bung khỏi chuôi quấn tay, băng trắng cháy rụi | Hai dao lửa hiện trong tay |
| S1 Viêm Hình | Bắt chéo tay | Hai vòng cung lửa | Nổ hình hoa; Khan nắm tay không thủ thế |
| Ràng Buộc | Im lặng 0.1s: "Không." | Hơn mười vệt chém chồng nhau | Khựng cực mạnh ở nhát cuối; xích siết cổ tay, giật Khan bay ngược về đại kiếm, lửa tắt, quỳ thở dốc |

### Ngoại hình
**Ba điểm 🔑:** tóc đỏ dựng đứng như ngọn lửa · đại kiếm có xích quấn chuôi · hai cánh tay quấn băng trắng.

| Phần | Dựng bằng |
|---|---|
| Đầu | Khối vuông vát cằm, mặt dữ, mắt sắc, lông mày đậm. Tóc: 7–9 nón nhọn chĩa lên, cao 0,45 đv |
| Thân | Ngực hộp rộng vát, eo hẹp hơn. Áo khoác đen dài tới gối, 2 vạt 〰, cổ dựng |
| Tay | Từ khuỷu tới cổ tay quấn băng: 4 vòng trụ trắng lệch nhau, đuôi băng ngắn 〰 |
| Đồ đeo | Túi vải đeo chéo; ba lô vàng nhạt nhỏ sau lưng |
| Đại kiếm | Dài 2 đv, bản 0,32 đv, mũi vát một bên, lưng kiếm đen, lưỡi xám. Chuôi quấn 6–8 mắt xích vàng kim, đuôi xích thừa 0,6 đv 〰 |

**Hình thay đổi theo Nộ**
| Nộ | Xích | Người |
|---|---|---|
| 0–49 | Vàng kim xỉn | Bình thường |
| 50–99 | Đỏ rực | Tóc cao thêm 15%, ngọn tóc sáng cam, tàn lửa rơi theo bước |
| 100 | Trắng chói, rung | Mắt trắng, thở khói, viền người đỏ run, khom lưng như thú |

**Viêm Hình** *(chiêu cuối)*
- Đại kiếm **cắm giữa sân**, nghiêng 10°, đất nứt quanh. Xích dài nối từ chuôi tới **cổ tay phải Khan**: chùng khi gần, căng thẳng và rung khi sắp đủ 6 đv. Vòng mờ bán kính 6 đv hiện trên sàn.
- Băng tay cháy hết, cẳng tay lộ vệt than đỏ. Hai vạt áo thành dải lửa 〰. Hai dao lửa 0,8 đv, cầm ngược.
- **Kiếm khí (S1 dạng thường):** lưỡi liềm nằm ngang rộng 2 đv, nét cọ trắng xám khi Phong; hai lưỡi bắt chéo màu cam đỏ khi Hỏa. Tan dần ở cuối tầm.
- Dao đang bay: **hai tay trống**, thủ thế nắm đấm.
- **Bị xích kéo về:** cổ tay phải giật ra trước, người bay ngược, lửa tắt dần. **Suy Yếu:** quỳ rồi đứng lom khom, thở dốc, màu nhạt 25%, tóc xẹp một nửa.

**Điệu bộ:** đứng vác kiếm trên vai, chân dạng; chạy thì kéo lê mũi kiếm, tóe lửa. Thoại: "Im.", "Không."
**Đừng nhầm với** Kurena (giáo xích, áo đỏ tươi): Khan áo **đen**, kiếm to, tóc cao.

### Cách AI chơi
**🤖 Tự chơi**
- **Giữ Nộ ở 50–90** là lúc mạnh nhất. Từ 85 Nộ mà chiêu còn đủ thì xả chiêu ngay trước khi chạm 100.
- Địch ở 4–7 đv, hoặc đang lùi: **S1 bắn kiếm khí** để cấu và nạp Nộ, ngắm vào chỗ địch sắp tới. Sát người thì S1 trúng cả hai phần.
- Chuỗi: S3 vào → S1 → đánh thường tới 50 Nộ → S2 Hỏa → S1 Hỏa. Cố ý để tới 100 khi chiêu đã hồi hết lượt và địch cận chiến đang dưới 40% máu.
- **S4:** khi trên 55% máu, địch trong 5 đv, cắm kiếm **giữa sân**. Viêm Hình: S1 khi địch cách 4–5 đv, S3 bám đuổi, S2 để hồi máu. Đủ 10s thì Ràng Buộc khi **đủ giết**, hoặc khi địch đã hết chiêu mạnh. Không đủ giết và địch còn chiêu: đánh tiếp tới gần hết giờ. Nên chém lúc cách đại kiếm 4–6 đv, để bị kéo về là thoát khỏi tầm địch. Đang Suy Yếu: lùi, giữ S3 để thủ.
- **Cấm:** S4 khi dưới 35% máu, trừ khi đủ giết; cắm kiếm cách mép vực dưới 7 đv nếu còn chỗ khác; ném dao khi địch cận chiến đang sát người.

**🤝 Võ Đài** — Vai Mở. Cứu bằng Hỏa Ảnh hút địch khỏi bạn. Khan vừa hết Viêm Hình: bạn phải **che cho Khan 5s**. Bạn của Khan không trông vào Khan lúc 100 Nộ.
**👁 Gặp Khan** — Kiếm khí bay thẳng: bước ngang, đừng lùi theo đường bay; cột chắn được. Nhìn màu xích. Gần 100: **lùi và thả diều 4s**, lúc đó Khan không né, không dùng chiêu, rất dễ bị khống chế và đẩy. Viêm Hình: ra ngoài **6 đv quanh đại kiếm** và để Khan tự cháy; phải quay lại thì tránh lúc đã đủ 10s. **Khan vừa về dạng thường là lúc phản công:** Suy Yếu 5s, sau Ràng Buộc còn choáng 1s ngay tại đại kiếm, nên đứng gần kiếm mà chờ. Dao vừa ném: áp vào.

---

## C3. HARIKA — Đao phủ
*Cảnh báo rất rõ. Nhưng trúng là bay.*

### Chỉ số
| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Harika** | Đấu Sĩ VL | 1650 +180 | 70 +3.9 | 33 +4.0 | 32 +1.9 | 0.55 +1.5% | 3.3 | 2.4 | Không dùng | `#ff4a4a` |

### Chiêu
| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Lưỡi Đao Phủ** | — | Đòn thường chậm, 2.4 đv, 130% SMVL. Địch đập tường vì chiêu của Harika: **mất thêm 5% máu tối đa** |
| S1 | **Trảm** | 9→7 | Báo 1s vùng nón 3.5 đv 100°, khóa hướng 0.35s cuối: 130→350 +130% SMVL, **đẩy 3.5 đv** |
| S2 | **Nhát Thăm Dò** | 8→6 | Đâm 3 đv: 50→150 +50% SMVL, chậm 45% 1.2s |
| S3 | **Ý Chí Đao Phủ** | 15→11 | 2s giảm 30% sát thương, không bị ngắt; nếu bị đánh trên 8% máu: S1 kế chỉ báo 0.6s |
| S4 | **Phán Quyết Định Mệnh** | 100/85/70 | Báo 1.2s đường 14 đv rộng 2 đv: 400/600/800 +150% SMVL, **đẩy 5 đv** |
| P | **Chỉnh Bước** | 6 | Lướt nhẹ 1.5 đv theo hướng chọn. **Dùng được khi đang nâng đao** ở S1 hoặc S4, trước lúc khóa hướng: vùng đỏ đi theo và xoay về phía địch tối đa 60°. Không làm chậm nhát chém |

### Luật chạy
| Thông số | Giá trị |
|---|---|
| S1 | Tổng báo 1s: 0.65s đầu còn xoay được, 0.35s cuối **khóa hướng** |
| S4 | Tổng báo 1.2s: 0.85s đầu còn xoay được, 0.35s cuối khóa hướng |
| P, Chỉnh Bước | Lướt 1.5 đv trong 0.15s |

1. **S1, từng bước:** bấm → Harika đứng lại nâng đao, vùng đỏ hình quạt hiện trên sàn → khóa hướng → chém, mọi địch trong quạt nhận sát thương và bị đẩy 3.5 đv **ra xa Harika**.
2. Trong lúc nâng đao, vùng đỏ **không tự xoay theo địch**. Chỉ P mới đổi được hướng.
3. **P khi đang nâng đao S1 hoặc S4, chưa khóa hướng:** Harika trượt 1.5 đv theo hướng chọn; vùng đỏ dời theo thân và xoay về phía địch gần nhất, tối đa 60° so với hướng cũ. Vùng đỏ vẽ lại **ngay** để địch thấy. Đồng hồ báo **không** đặt lại và không kéo dài.
4. P trong 0.35s khóa hướng: **bị từ chối**, không tốn lượt.
5. P lúc không nâng đao: lướt 1.5 đv bình thường.
6. P dừng ở mép vực và tường. Đang bị trói: không dùng được. Không bao giờ gây sát thương.
7. **Bị ngắt:** choáng, hất tung hoặc bị đẩy khi đang nâng đao thì mất nhát chém và vào hồi đủ. Đang có S3 thì không bị ngắt.
8. **Nội tại "đập tường":** địch bị S1 hoặc S4 của Harika đẩy trúng tường hoặc cột thì mất thêm 5% máu tối đa, sát thương vật lý, mỗi địch 1 lần mỗi 4s.
9. **S3 → S1:** trong 2s của S3, cứ có **một đòn** trên 8% máu tối đa trúng Harika thì S1 kế tiếp trong 5s chỉ báo 0.6s (0.25s đầu xoay được, 0.35s khóa).

### Nhánh
| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Trảm Rộng:** S1 140°, sát thương −15% | **Lưỡi Nặng:** S1 +20%, nón 80° | **Bước Nặng:** +12% tốc chạy khi S1 sẵn sàng |
| **6** | **Tụ Lực:** S2 trúng thì S1 báo 0.75s | **Kiếm Phản:** S3 kết thúc bằng nhát quét 60 +60% SMVL | **Ghìm:** S2 cấm lướt 1s |
| **9** | **Song Trảm:** 0.4s sau S1 có nhát hai 45%, không đẩy | **Đoạn Đầu Đài:** S1 trượt thì hoàn 40% hồi | **Hồi Sinh Lực:** S1 trúng hồi 7% máu |
| **12** | **Tường Máu:** địch đập tường mất 9% máu tối đa | **Không Lối Thoát:** S4 báo 0.9s | **Bất Khuất:** đang vung S1, S4 không thể cản phá, giảm 30% sát thương |

### Hoạt ảnh
| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | 1s, đại kiếm nâng dần, vùng đỏ đậm dần, tiếng kim loại rít | Một nhát nặng, không khí tách đôi | Khựng mạnh, địch bay thành vệt, tường nứt |
| S2 | Hạ mũi | Thọc ngắn | Vết đỏ mảnh |
| S3 | Cắm chân | Da phủ khói đỏ | Mỗi đòn chịu, kiếm sáng thêm |
| P | Hạ vai | Trượt một bước nặng, đao vẫn giơ | Vùng đỏ quét theo |
| S4 | 1.2s, sân tối, một đường sáng xuyên sân | Bổ dọc | Đường nứt chạy hết sân, khựng cực mạnh |

### Ngoại hình
Khung **Đồ sộ**, nữ. Màu `#ff4a4a` / `#2a2226` / `#d8d2c8` / tóc trắng dài thô `#e8e2da`.
- 🔑 **Đao đầu vuông** 2,6 đv, bản rộng 0,6 · mặt nạ sắt che nửa dưới mặt · xích đứt ở hai cổ tay 〰
- **Đồ:** áo giáp vải đen bó, một vai thép đỏ, váy giáp dài.
- **Điệu bộ:** im lặng, nâng đao rất chậm, buông rất nhanh. Vùng đỏ trên sàn sáng trước đao.

### Cách AI chơi
**🤖 Tự chơi** — Áp 2.5–3 đv. **Không bao giờ dùng S1 trần:** S2 chậm trước, hoặc chờ địch vừa dùng chiêu lướt. Đứng sao cho sau lưng địch là tường hoặc vực. S3 bật lúc bắt đầu vung S1. **P giữ lại cho lúc đang nâng đao:** địch vừa lướt hoặc vòng ra sau thì P theo, để vùng đỏ phủ lại chỗ địch và sau lưng địch là tường, vực. Chỉ dùng P để thoát khi không có S1. S4 khi địch bị khống chế, dồn góc, hoặc chạy thẳng ra xa.
**👁 Gặp Harika** — Thấy vùng đỏ: vòng ra sau lưng Harika để **nhử P** trước, còn chiêu lướt thì chờ 0.35s cuối khóa hướng mới dùng. P vừa dùng: trong 6s tới chỉ cần vòng ra sau lưng là đủ. Bị chậm bởi S2: dùng chiêu thoát ngay. S1 vừa trượt: có 5s đánh thoải mái.

---

## C4. HAKARI — Ngàn nhát chém
*Mỗi nhát rất nhẹ. Nhưng không bao giờ chỉ có một nhát.*

### Chỉ số
| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Hakari** | Đấu Sĩ VL | 1450 +165 | 56 +3.1 | 29 +3.7 | 31 +1.6 | 0.80 +3% | 3.65 | 1.7 | Không dùng | `#4ad8ff` |

### Chiêu
| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Nhịp Trảm** | — | Mỗi đòn, mỗi nhát trúng +1 Nhịp, tối đa **30**: mỗi Nhịp **+3.5% tốc đánh** (đầy +105%), trần tốc đánh của riêng Hakari là **3.5**. **Từ 10 Nhịp** mỗi đòn thường chém thêm 1 nhát phụ, **từ 20 Nhịp** thêm 2 nhát, mỗi nhát 15% SMVL. 2s không trúng thì mất hết |
| S1 | **Liên Trảm** | 8→6 | 1.5s chém nón 2.4 đv trước mặt, tự xoay theo địch, vẫn đi được: **12 nhát**, mỗi nhát 9→25 +11% SMVL |
| S2 | **Áp Sát** | 10→7 | Lướt 4 đv về địch, 40→120 +40% SMVL. Đủ 10 Nhịp: có thêm 1 lượt trong 3s |
| S3 | **Gạt Đạn** | 14→10 | 1.5s chém tan mọi đạn phía trước, mỗi viên +2 Nhịp; giảm 25% sát thương cận chiến |
| S4 | **Vô Tận Trảm** | 90/75/60 | 5s: Nhịp luôn tối đa, trần tốc đánh lên **4.0**, mỗi đòn thường thêm một nhát bóng 25/35/45% SMVL, hút máu 10% |

### Luật chạy
**Nhịp** là một số từ 0 tới 30, hiện trên thanh máu.

| Nhịp | Tốc đánh cộng thêm | Mỗi đòn thường chém |
|---|---|---|
| 0–9 | 3.5% × Nhịp | 1 nhát chính |
| 10–19 | 35% → 66.5% | 1 nhát chính + **1 nhát phụ** 15% SMVL |
| 20–30 | 70% → **105%** | 1 nhát chính + **2 nhát phụ**, mỗi nhát 15% SMVL |

1. **Cộng Nhịp:** mỗi nhát trúng tướng địch +1, gồm nhát chính, nhát phụ, từng nhát của S1, và S2. Đòn 3 nhát được +3 Nhịp.
2. Số nhát của một đòn xét theo Nhịp **lúc bắt đầu đòn đó**.
3. **Mất Nhịp:** đủ 2s không nhát nào trúng tướng thì về 0 ngay. S3 đỡ được đạn cũng tính là "còn nhịp" và đặt lại 2s.
4. **Trần tốc đánh:** tướng thường 2.5 đòn mỗi giây; **riêng Hakari 3.5**, và **4.0** trong S4. Công thức: 0.80 × (1 + 3% × (cấp − 1) + % từ đồ + % từ Nhịp).
5. **Nhát phụ:** ra sau nhát chính 0.05s và 0.10s, cùng mục tiêu, luôn trúng nếu nhát chính trúng. Không chí mạng, không kích nội tại trang bị; vẫn được hút máu.
6. **S1:** 12 nhát trong 1.5s (mỗi 0.125s), quạt 100° bán kính 2.4 đv. Vẫn đi được, tự xoay về địch gần nhất. Không đánh thường trong lúc này. Bị choáng là ngừng, không hoàn.
7. **S2:** có từ 10 Nhịp lúc dùng lượt đầu thì mở lượt hai trong 3s. Hồi chiêu tính từ lượt cuối.
8. **S3:** quạt 120° trước mặt, phá đạn bay chạm vào. Không phá được tia tức thời, vùng dưới sàn, đòn cận chiến.
9. **S4:** đặt Nhịp = 30 và khóa ở 30 trong 5s. Mỗi đòn thêm 1 nhát bóng 25/35/45% SMVL, cùng luật với nhát phụ, vậy mỗi đòn có 4 nhát. Hết S4: Nhịp còn 30 và đồng hồ 2s bắt đầu chạy.

### Nhánh
| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Kiếm Dài:** S1 và đòn thường +20% tầm | **Chém Xé:** mỗi 8 nhát gắn chảy máu 20 +4/cấp | **Nhẹ Chân:** đủ 10 Nhịp +12% tốc chạy |
| **6** | **Song Kiếm:** S1 chém cả phía sau 50% | **Giữ Nhịp:** Nhịp giữ 3.5s | **Khóa Bước:** S2 chậm 30% 1s |
| **9** | **Bão Kiếm:** S1 nhát cuối xoay 360°, 60 +50% SMVL | **Cuồng Kiếm:** mỗi nhát trúng hồi 3 +0.5/cấp máu | **Phản Đạn:** S3 dội đạn 50% |
| **12** | **Trảm Ảnh:** S4 mở bằng 3 dư ảnh lao chéo, mỗi cái 80 +50% SMVL | **Vô Tận:** S4 kéo dài 0.3s mỗi 8 nhát trúng, tối đa +3s | **Tâm Tĩnh:** từ 20 Nhịp giảm 15% sát thương nhận |

### Hoạt ảnh
| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Gần như không | Nét lam cực mảnh | 10 Nhịp: nét đôi; 20 Nhịp: nét ba, thân nhòe; 30 Nhịp: lưới vết chém trắng lam phủ quanh người |
| S1 | Tay mờ đi | Quạt nét chém liên tục | Số nhát chạy trên đầu: 1, 2, 3… |
| S2 | Nghiêng người | Vệt lam thấp | Bụi trượt |
| S3 | Kiếm vẽ vòng | Màn thép | Đạn rơi thành từng mảnh |
| S4 | 0.3s, nhắm mắt, thở ra | Nền trắng mực, vết chém khắp nơi | Âm thanh dồn thành tiếng mưa |

### Ngoại hình
Khung **Gọn**, nữ. Màu `#4ad8ff` / `#f2f6fa` / `#24324a` / tóc đen ngắn lệch, một lọn lam `#141a24`.
- 🔑 Katana mảnh rất dài 1,7 đv · tay áo cắt cụt, cánh tay quấn băng · dây chuông nhỏ ở chuôi kiếm 〰
- **Theo Nhịp:** từ 10, tay có 1 bóng mờ; từ 20, hai bóng mờ; đủ 30, mắt sáng lam và chuông rung liên tục.
- Mắt sắc, mặt điềm nhiên. **Điệu bộ:** gần như không lấy đà; khi chém, hai tay thành vệt mờ mà thân vẫn đứng yên.

### Cách AI chơi
**🤖 Tự chơi** — Dính 1–1.7 đv **không rời**. Chuỗi: S2 → S1 → đánh thường → S2 khi địch lùi. Nhịp trên 10 thì bằng mọi giá không để đứt. S3 dành cho đạn lớn hoặc khi địch xả chuỗi. S4 khi đã 10 Nhịp trở lên và địch hết chiêu thoát. Cấm: dùng cả hai lượt S2 khi địch còn chiêu đẩy.
**👁 Gặp Hakari** — Mục tiêu duy nhất: **cắt nhịp 2s** bằng đẩy, trói, lướt. Đừng đứng đổi đòn lâu: qua 20 Nhịp thì không ai đổi đòn lại, phải cắt trước đó. Không bắn đạn vào màn thép.

---

## C5. YUKI — Công Chúa của Tuyết
*"Yuki đã có mặt!" Càng nhiều tên băng trên người địch, mũi kế tiếp càng đau.*

### Chỉ số
| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Yuki** | Xạ Thủ PT | 1350 +155 | 50 +2.6 | 23 +3.6 | 30 +1.5 | 0.66 +2.5% | 3.4 | 6.2 | Mana | `#5ad8d0` |

### Chiêu
| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Tên Băng** | — | Đánh thường **gây sát thương phép**. Đòn và chiêu găm 1 Tên (tối đa 5, 4s): mỗi Tên chậm 5% và khiến đòn thường của Yuki đau hơn 5%. **Đòn Phép:** mỗi đòn thường thêm 8 +1.2/cấp +18% SMPT |
| S1 | **Thế Cung** | 10→7 · 45 | Trong 5s, 3 đòn thường kế bắn **3 mũi liên tiếp**, mỗi mũi 45→60% sát thương đòn; cả loạt găm 2 Tên, Đòn Phép tính 1 lần |
| S2 | **Băng Hóa** | 12→9 · 55 | **Trượt** 3.5 đv theo hướng chọn (dừng ở mép vực), để lại **Đường Băng** rộng 1.2 đv trong 4s: Yuki và đồng minh trên đó +30% tốc chạy; địch trên đó chậm 30%, **bị chiêu đẩy thì trượt xa thêm 1 đv**. Cuối đường trượt bắn tên 8 đv vào địch gần nhất: 80→220 +55% SMPT, choáng 0.6→0.9s, −12→24% kháng phép 4s |
| S3 | **Khiên Băng** *(chạm)* | 14→11 · 50 *(chung)* | Khiên 70→200 +40% SMPT +5% máu tối đa, trong 3s, quả cầu băng **chặn đạn**: đạn vỡ trên khiên và trừ vào khiên. Khiên hết thì cầu tan |
| S3 | **Trụ Băng** *(giữ)* | | Dán bùa xuống chân, báo 1s, vùng 2 đv. **Yuki còn trong vùng:** được đẩy lên trời 1.6s, nhào lộn, **không thể bị chọn**, tự bắn tối đa 4 mũi 50% xuống địch trong 5 đv, đáp trong 3 đv. **Địch trong vùng:** 70→190 +50% SMPT, hất tung 0.6s, **đẩy 2 đv** |
| S4 | **Băng Long Vọng Nguyệt** | 110/95/80 · 100 | Lướt lùi 3 đv rồi tụ tối đa 2.5s; quanh Yuki 4 đv là bão tuyết, địch chậm 40%. Bắn đường 16 đv, rộng dần 1.2→2.4 đv theo lúc tụ. **Trúng tâm:** 280/360/440 +90% SMPT khi chưa tụ, tới **600/800/1000 +170% SMPT** khi tụ đầy, **thêm 6% mỗi Tên Băng** trên địch (tối đa 30%). Trúng rìa: 60%. Bắn xong Yuki **Suy Yếu** 1–3s theo thời gian tụ. Bị choáng hoặc đẩy khi đang tụ: mất phát, hoàn nửa hồi |

### Luật chạy
| Thông số | Giá trị |
|---|---|
| Trượt S2 | 3.5 đv trong 0.35s, theo hướng chọn |
| Đường Băng | Dài đúng đoạn đã trượt, rộng 1.2 đv, 4s |
| Tên S2 | Bay 20 đv/giây, rộng 0.5 đv, xa 8 đv, dừng ở địch đầu tiên |
| Tên S4 | Bay 30 đv/giây, xa 16 đv, xuyên địch |
| Tụ S4 | 0 tới 2.5s |

**Sát thương S4 theo thời gian tụ** *(cấp chiêu 3, trúng tâm, địch chưa có Tên Băng)*:
| Tụ | Số gốc | Hệ số SMPT | Rộng |
|---|---|---|---|
| 0s | 440 | 90% | 1.2 đv |
| 1.25s | 720 | 130% | 1.8 đv |
| 2.5s | **1000** | **170%** | 2.4 đv |

Cuối cùng nhân với `(1 + 6% × số Tên Băng)`; đủ 5 Tên là ×1.30.

**Luật chạy:**

1. **Tên Băng:** tầng riêng trên từng địch, tối đa 5; găm thêm thì làm mới cả 4s. Chậm 5% mỗi tầng (tối đa 25%); có nguồn chậm khác thì lấy mức mạnh hơn.
2. Tăng 5% mỗi Tên áp vào **toàn bộ đòn thường** (gốc và Đòn Phép), tính theo số Tên **trước** khi đòn đó găm thêm.
3. **Thế Cung:** 3 đòn đánh, mỗi đòn 3 mũi; cả loạt +2 Tên dù trúng mấy mũi, miễn trúng ít nhất 1. Nội tại trang bị và Đòn Phép tính 1 lần mỗi loạt.
4. **S2 theo thứ tự:** trượt (dừng ở mép vực, tường) → Đường Băng hiện dọc đoạn vừa đi → tự bắn tên vào địch gần nhất trong 8 đv, không có ai thì bắn theo hướng trượt. Bị choáng giữa lúc trượt: băng chỉ có ở đoạn đã đi, không bắn tên. Đang bị trói thì không trượt, chỉ bắn tên.
5. **Đường Băng:** tối đa 1 đường. Địch bị **chiêu** đẩy từ 1 đv trở lên mà điểm xuất phát nằm trên băng thì quãng đẩy +1 đv, không tính gấp khi có hai đường. Trụ Băng cũng được hưởng.
6. **S3 có hai dạng, chung hồi chiêu.** Người chơi chạm hoặc giữ trên 0.25s; AI chọn thẳng.
7. **Khiên Băng** chặn mọi đạn bay từ địch, kể cả đạn của chiêu cuối: sát thương trừ vào khiên, **hiệu ứng kèm của đạn đó bị hủy**. Phần dư khi khiên vỡ trúng Yuki, không kèm hiệu ứng. Không chặn cận chiến, tia tức thời, vùng dưới chân.
8. **Trụ Băng:** lá bùa đặt tại chỗ Yuki lúc bấm. Sau 1s mới xét ai trong vùng 2 đv.
   - Yuki trong vùng: bay 1.6s, không thể bị chọn, không trúng gì; bắn mỗi 0.4s một mũi vào địch gần nhất trong 5 đv, 50% đòn thường, mỗi mũi +1 Tên.
   - Yuki ngoài vùng, bị choáng hay bị đẩy ra: trụ vẫn mọc và đánh địch, Yuki không bay.
   - Điểm đáp phải ở trên sàn; nếu không thì lấy điểm hợp lệ gần nhất.
   - Địch bị đẩy theo hướng từ tâm trụ ra; đúng tâm thì đẩy ra xa Yuki.
9. **S4:** lướt lùi dừng ở mép vực. Tụ tối đa 2.5s, thả lúc nào cũng được; hết 2.5s tự bắn. Hướng xoay được khi tụ, tối đa 60° mỗi giây.
   - Sát thương, hệ số, bề rộng tăng đều theo thời gian tụ. Cộng 6% mỗi Tên Băng đếm lúc mũi tên chạm.
   - **Tâm** là nửa trong của bề rộng; còn lại là rìa, 60%. Xuyên địch, không xuyên tường và cột.
   - Suy Yếu = 1s + 2s × (thời gian tụ / 2.5s), bắt đầu ngay sau khi bắn.
   - Bị choáng, đẩy, kéo, hất tung khi tụ: mất phát, hoàn nửa hồi, **không** Suy Yếu.
   - Bão tuyết 4 đv chỉ có khi đang tụ, làm chậm chứ không găm Tên.

### Nhánh
| Cấp | Nhánh 1 *(Mưa tên)* | Nhánh 2 *(Vũ điệu tuyết)* | Nhánh 3 *(Bão tuyết)* |
|---|---|---|---|
| **3** | **Tên Nhọn:** Tên găm giữ 6s | **Chân Sáo:** +10% tốc chạy khi có địch dính từ 3 Tên | **Lạnh Thấu:** mỗi Tên chậm 7% |
| **6** | **Bốn Đòn:** Thế Cung cường hóa 4 đòn | **Sân Trượt:** Đường Băng 6s; đánh thường khi đứng trên đó +20% tốc đánh | **Trụ Đứng:** Trụ Băng ở lại 3s làm vật cản |
| **9** | **Xuyên Băng:** đủ 5 Tên, đòn thường xuyên 20% kháng phép | **Lộn Thêm:** trên không bắn 6 mũi, đáp trong 5 đv | **Đóng Băng:** đủ 5 Tên thì trói 0.7s (mỗi mục tiêu 8s) |
| **12** | **Ngàn Mũi:** S1 không giới hạn số đòn trong 5s, mỗi mũi còn 40% | **Hai Lá Bùa:** S3 giữ 2 lượt, mỗi dạng 1 lượt riêng | **Rồng Quay Đầu:** mũi tên S4 tới cuối đường bay ngược lại, 50% sát thương |

### Hoạt ảnh
| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Kéo dây cung băng, tên tự tụ | Vệt lam ngọc | Mũi tên băng cắm lại trên người địch, đếm được |
| S1 | Xoay cung ngang, chân dạng | Ba vệt song song | Ba tiếng "tách" liền |
| S2 | Lấy đà, ngậm mũi tên | Trượt một chân như trượt băng, sàn đông lại phía sau; xoay người bắn tên trắng to | Địch đóng băng trong khối, nứt vỡ |
| S3 chạm | Vẫy tay | Cầu băng trong suốt quay | Đạn hóa bụi tuyết |
| S3 giữ | Dậm lá bùa từ túi hồng | Trụ băng trồi, Yuki lộn vòng | Tên rơi như mưa đá |
| S4 | Nhảy lùi, quỳ kéo cung hết cỡ | Rồng tuyết cuộn sau lưng, trăng tròn hiện; bắn: rồng bay theo tên | Khựng cực mạnh, đường băng phủ sàn 2s |

### Ngoại hình
Mười bảy tuổi, **trang phục mùa đông kín đáo ở mọi phiên bản**.
**Ba điểm 🔑:** đại cung băng cao gần bằng người · mũ len có tai gấu · áo phao trắng phồng.

| Phần | Dựng bằng |
|---|---|
| Đầu | Tròn, mắt xanh thẫm. Mũ len lam ngọc nhạt, 2 nửa cầu làm tai. Tóc đen dài tới lưng, 3 dải 〰; kẹp tóc mặt trăng khuyết bên trái |
| Thân | Áo phao: 4 vòng khối phồng xếp chồng, trắng; quần dày xám, ủng lông |
| Túi | Túi xách hồng bên hông đựng bùa, đung đưa 〰 |
| Đại cung | Cao 1,6 đv, hai cánh là tinh thể băng ghép 5–6 khối vát, trong mờ; dây cung là nét sáng. Tên tự tụ khi kéo |

**Tên Băng găm trên địch:** 0–5 mũi băng 0,35 đv cắm quanh thân địch, **đếm được bằng mắt**; địch xanh dần theo số tên.
**Khiên Băng:** cầu băng trong mờ bán kính 0,9 đv, nứt thêm khi mất khiên. **Trụ Băng:** lá bùa phát sáng dưới sàn 1s, vòng báo 2 đv, rồi trụ băng 2,2 đv trồi lên; Yuki lộn vòng ở độ cao 3 đv, có bóng dưới đất.
**Đường Băng (S2):** Yuki trượt một chân, tay dang; sau lưng là dải băng rộng 1.2 đv, mặt bóng, mép có tinh thể nhỏ, nứt rồi tan ở 0.5s cuối.
**Chiêu cuối:** quỳ một gối kéo cung. Vòng bão tuyết 4 đv; trăng tròn mờ sau lưng; **rồng tuyết** nét cọ trắng và lam ngọc dài 6 đv cuộn dần theo thời gian tụ: chưa tụ chỉ thấy đầu, tụ đầy thì đủ cả thân. Bắn ra, rồng quấn theo mũi tên. Sàn trên đường bay phủ băng 2s.
**Suy Yếu:** ngồi bệt thở khói lạnh một nhịp, rồi đi chậm.
**Điệu bộ:** chạy chân sáo, hay chỉ trỏ. Thoại: "Yuki đã có mặt!", "Đồ bốn mắt!", "Anh hai!"
**Đừng nhầm với** Elara: Elara cung gỗ sao băng màu lục; Yuki cung **pha lê to**, có tai gấu.

### Cách AI chơi
**🤖 Tự chơi** — Cự ly 5.5–6.2 đv, vừa lùi vừa bắn. S2 trượt **ngang hoặc ra xa** để giữ cự ly, rồi đánh thường trên Đường Băng; địch cận chiến đuổi theo thì trượt sao cho đường băng nằm giữa hai người. Chuỗi: S2 choáng → S1 → đánh thường tới 5 Tên. **Chọn dạng S3:** địch bắn đạn hoặc tôi đang bị xả từ xa thì Khiên Băng; địch cận chiến lao tới, hoặc địch gần vực, tường thì Trụ Băng. S4 tụ đầy chỉ khi địch đang choáng, dính 4–5 Tên, hoặc cách trên 7 đv và đã hết chiêu lướt; còn lại tụ 0.8–1.2s. Sau S4 lùi cho hết Suy Yếu. Cấm: S4 lướt lùi hoặc S2 trượt về phía vực dưới 4 đv; Trụ Băng khi địch đang có chiêu ngắt sẵn.
**🤝 Võ Đài** — Vai Sát thương. Trụ Băng để gỡ kẻ bám bạn. Xin bạn khống chế trước khi tụ S4.
**👁 Gặp Yuki** — Dính 3–4 Tên thì lùi 4s cho rơi hết. Đừng đuổi dọc Đường Băng, đi vòng bên cạnh; sát vực mà đứng trên băng thì rất dễ rớt. S2 vừa dùng: Yuki hết đường trượt. Lá bùa dưới chân Yuki: ra khỏi 2 đv trong 1s. Rồng hiện: **bước ngang** vuông góc, hoặc choáng ngay, vì Yuki đứng yên. Vừa bắn xong là lúc áp sát: Yuki đang Suy Yếu.

---

## C6. SNIPER — Xạ thủ bám tường
*Tự xây chỗ nấp, rồi bắn xuyên qua nó.*

### Chỉ số
| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Sniper** | Xạ Thủ VL | 1350 +155 | 62 +3.5 | 23 +3.6 | 30 +1.3 | 0.55 +1.5% | 3.3 | 6.8 | Mana | `#7a8a5a` |

### Chiêu
| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Bám Tường** | — | Đứng sát tường, cột hoặc Dấu Cộng 0.4s thì **bám**: +20% sát thương, +1.5 tầm, 40% Kháng Đẩy. Di chuyển là mất |
| NT | **Hòa Vào Tường** | 6 | Ở cách tường, cột, Dấu Cộng hoặc bụi cây dưới 1 đv trong 0.4s thì **tàng hình**, đi dọc theo tường vẫn giữ. Bắn, dùng chiêu, trúng đòn hoặc rời tường quá 1s thì hiện ra, bắt đầu hồi 6s. Địch cách dưới 2.5 đv thấy bóng mờ; tia ngắm vẫn thấy được |
| S1 | **Phát Xuyên** | 8→6 · 50 | Ngắm 0.8s, tia đỏ, khóa 0.3s cuối (tia hóa trắng). Đường 14 đv **xuyên mọi thứ**, kể cả tường và khiên: 100→280 +105% SMVL. Bị choáng hoặc đẩy thì mất phát, hoàn nửa hồi |
| S2 | **Dấu Cộng** | 18→14 · 60 | Dựng hai bức tường chữ thập, mỗi cánh 2 đv, 6s, tâm trong 5 đv: **tường thật**, chặn địch và đạn địch; đạn thường của Sniper xuyên qua |
| S3 | **Giật Súng** | 13→10 · 40 | Bắn sát: nón 2.5 đv 60→180 +50% SMVL, **đẩy 1.5 đv**, Sniper bật lùi 4 đv |
| S4 | **Phát Bắn Định Mệnh** | 110/95/80 · 100 | Ngắm 1.5s, sân tối: 450/650/850 +150% SMVL xuyên cả sân, **đẩy 3 đv** |
| P | **Bụi Lùm** | 16 | Ném hạt giống trong 4 đv: 0.4s sau mọc bụi cây 1.8 đv, sống 7s, tối đa 1 bụi. **Kẻ ngoài bụi không thấy người trong bụi**, đạn vẫn bay qua. Bụi tính là chỗ bám của Sniper. Bắn từ trong bụi lộ vị trí 1s. Chiêu lửa đốt cháy bụi |

### Luật chạy
| Thông số | Giá trị |
|---|---|
| "Gần tường" | Mép người cách tường, cột, Dấu Cộng hoặc bụi cây dưới 1 đv |
| Tia S1, S4 | Trúng tức thời khi bắn, rộng 0.6 đv (S1) và 1.0 đv (S4) |

**Hai nội tại chạy riêng nhau:**
| | Bám Tường | Hòa Vào Tường |
|---|---|---|
| Điều kiện | Gần tường và **đứng yên** 0.4s | Gần tường 0.4s, **được đi lại** |
| Cho | +20% sát thương, +1.5 tầm, 40% Kháng Đẩy | Tàng hình |
| Mất khi | Di chuyển | Bắn, dùng chiêu, nhận sát thương từ tướng, hoặc rời tường quá 1s |
| Hồi | Không | 6s, đếm **từ lúc hiện ra** |

1. Vừa bám vừa tàng hình được. Bắn phát đầu: vẫn hưởng +20% của Bám Tường, rồi hiện ra.
2. **Bắt đầu ngắm** S1 hoặc S4 là hiện ra ngay, không đợi tới lúc bắn. Tia ngắm luôn hiện cho địch.
3. **Địch thấy gì khi Sniper tàng hình:** từ 2.5 đv trở vào thấy bóng mờ và **đánh được bình thường**; xa hơn thì không thấy, không chọn được. Chiêu diện rộng trúng thì vẫn mất máu và hiện ra.
4. Đầu hiệp: Hòa Vào Tường sẵn sàng.
5. **AI đối thủ** chỉ được nhớ chỗ thấy Sniper lần cuối, không được lấy vị trí thật.
6. **P, Bụi Lùm:** bụi tròn bán kính 1.8 đv. Không chặn đường đi, không chặn đạn. Tạo bụi mới thì bụi cũ mất.
   - Người ở **trong** bụi: người ở ngoài không thấy, kể cả đứng sát mép. Người cùng ở trong bụi thấy nhau.
   - Sniper trong bụi được tính là "gần tường" cho cả hai nội tại.
   - Đồng đội và địch đều nấp được trong bụi.
   - Bắn hoặc dùng chiêu từ trong bụi: bị thấy 1s, dù chưa ra khỏi bụi.
   - Chiêu lửa (Cháy, thiêu) chạm bụi: bụi cháy 1s rồi mất.
7. **S2, Dấu Cộng:** là tường thật nên cũng tính là "gần tường". Dựng đè lên người: người đó bị đẩy nhẹ ra chỗ trống gần nhất, tối đa 0.5 đv, không đẩy xuống vực.

### Nhánh
| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Ngắm Nhanh:** S1 ngắm 0.5s, −12% sát thương | **Đạn Nổ:** S1 nổ thêm 1.5 đv 30% | **Chỗ Quen:** bám chỉ cần 0.15s |
| **6** | **Đạn Ghim:** S1 **đẩy 2 đv** | **Tường Gai:** chạm Dấu Cộng nhận 40 +8/cấp (mỗi 1s) | **Đổi Ổ Bắn:** S3 bật tới điểm bám gần nhất trong 6 đv |
| **9** | **Đạn Kép:** mỗi S1 thứ 3 bắn thêm viên 50% | **Tường Dày:** Dấu Cộng 9s | **Ngụy Trang:** Hòa Vào Tường hồi 4s; phát bắn đầu từ tàng hình +20% sát thương |
| **12** | **Dấu Cộng Xoay:** chữ thập quay chậm, **đẩy 1 đv** kẻ bị quét | **Săn Đầu:** S1 trúng ở trên 9 đv +25% | **Không Trượt:** S4 trượt hoàn 50% hồi |

### Hoạt ảnh
| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Bám | Tựa lưng, chân đạp tường, súng kê lên | | |
| S1 | Tia đỏ mảnh, ống ngắm lóe, tia trắng | Một vệt thẳng xuyên hết sân | Lỗ tròn trên mọi thứ nó đi qua |
| S2 | Ném hộp | Bê tông sọc vàng đen bật lên | |
| S3 | Kẹp nách | Nổ, bật lùi | Khói |
| Hòa Vào Tường | Áo lá ngả theo màu tường | Người mờ dần, chỉ còn đốm ống ngắm | Hiện ra: lá rơi lả tả |
| P | Búng hạt giống | Bụi lá rêu bung lên | Lá rung nhẹ khi có người bên trong |
| S4 | Sân tối, tiếng tim đập, chỉ còn tia ngắm | Im lặng 0.1s rồi nổ | Khựng cực mạnh, vỏ đạn rơi |

### Ngoại hình
Khung **Gọn**, nữ. Màu `#7a8a5a` / `#1a2010` / `#ff5a4a` (tia ngắm) / tóc nâu tro dưới mũ `#5a5244`.
- 🔑 Súng cực dài 2,4 đv có hai chân chống · áo ngụy trang lá vải rũ 〰 · **ống ngắm che một mắt** phát sáng
- **Đồ:** giày có đế bám, đệm gối, cuộn dây ở hông.
- **Điệu bộ:** áp lưng và gót vào tường, treo người bất động; nín thở trước phát bắn. **Tàng hình:** cả người ngả màu tường rồi mờ dần, phe mình thấy viền xanh. **Bụi Lùm:** 5–6 cầu dẹt lá rêu, bán kính 1.8 đv. **Khác Raven:** thấp, xanh rêu, súng dài hơn, không quạ, không mũ rộng vành.

### Cách AI chơi
**🤖 Tự chơi** — Luôn tìm chỗ bám **xa địch nhất nhưng còn thấy đường đạn**. **Nhịp chính:** tàng hình → đổi chỗ dọc tường → S1 → chờ 6s rồi lặp lại; không bắn hai lần liền ở một chỗ. Sàn vực hoặc giữa sân không có tường: P tạo bụi, hoặc S2 dựng tường rồi nấp. S2 đặt giữa mình và địch, hoặc trước mặt kẻ đang lao tới. S1 khi địch bị vướng tường, đang niệm, hoặc đi thẳng. S3 khi bị áp dưới 2.5 đv. S4 khi địch bị chậm hoặc kẹt góc chữ thập. Cấm: ngắm khi địch cách dưới 4 đv; bám tường sát mép vực.
**👁 Gặp Sniper** — **Cột không che được Phát Xuyên.** Mất dấu: đừng đứng yên, đi ngang và tiến về bức tường gần chỗ thấy lần cuối; vào trong 2.5 đv là thấy bóng. Bụi cây: ném chiêu diện rộng vào giữa bụi hoặc bước vào trong. Vừa bắn xong: có 6s Sniper không tàng hình được. Nhìn tia: đỏ thì cứ đi, **vừa hóa trắng thì đổi hướng**. Lao vào lúc Sniper đang ngắm; một cú choáng hoặc đẩy là mất phát.

---

## C7. LUCA — Ngôi sao cải trang
*Tạo dáng để lừa đòn, rồi mặc luôn áo của đối thủ. Cặp đôi sân khấu với Alice.*

### Chỉ số
| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Luca** | Đấu Sĩ PT | 1500 +168 | 56 +3.0 | 30 +3.8 | 32 +1.7 | 0.72 +2.5% | 3.6 | 1.7 | Mana, Náo Nhiệt 100 | `#ff4a7a` |

### Chiêu
| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Sân Khấu Náo Nhiệt** | — | Đòn trúng +5, chiêu trúng +10, lừa đòn +20. Mỗi 10 điểm: +1% tốc chạy, +2% sát thương. **Đòn Phép:** mỗi đòn thường thêm 10 +2/cấp +18% SMPT. Đang đứng trong Sân Khấu: ×1.4 |
| S1 | **Sân Khấu Mở Ra** | 16→12 · 50 | Vùng 5 đv 5s. Trong vùng, S1 thành **Bước Nhảy**: 25 mana, hồi 1.2s, lướt 2.5 đv, 35→95 +25% SMPT |
| S2 | **Rọi Vào Tôi!** | 14→10 · 45 | Tạo dáng 1.2s: đòn đầu tiên bị vô hiệu, Luca hiện sau lưng kẻ đánh, câm lặng 1s, 70→190 +50% SMPT |
| S3 | **Hoán Vị Ảnh Hồng** | 12→9 · 50 | Để đóa hồng 5s rồi lao 4.5 đv: 70→190 +50% SMPT, choáng 0.6s. Bấm lại: về đóa hồng |
| S4 | **Cải Trang Tuyệt Đỉnh** | 90/75/60 | Cần 100 Náo Nhiệt, tiêu hết. Lá bài 8 đv: 150/250/350 +60% SMPT; hóa thành nạn nhân **16/20/24s**: dùng S1–S3 của nó ở cấp S4 tương ứng (3/4/5), sát thương theo chỉ số cao hơn của Luca. **2s đầu bấm lại: đổi chỗ với nạn nhân.** Hồi chiêu S4 bắt đầu khi hết cải trang |
| P | **Đổi Bộ Chiêu** | 1 | Chỉ khi cải trang: lật giữa hai bộ chiêu |

Nạn nhân có nhiều dạng (Galo, Victoria, Chrono & Neo, Tsukiyo): lấy bộ chiêu của dạng đang dùng lúc trúng bài. Phù thủy thì lấy bộ **thiếu nữ**. Không sao chép robot, Oktava hay lính.

### Luật chạy
| Thông số | Giá trị |
|---|---|
| Lá bài S4 | Bay 26 đv/giây, rộng 0.5 đv, xa 8 đv, dừng ở **tướng** đầu tiên |
| Thời gian cải trang | 16 / 20 / 24s theo cấp chiêu cuối |

1. **Náo Nhiệt** 0–100, bắt đầu hiệp ở 0. Không tự tụt.
2. **S4, từng bước:** cần đủ 100 → ném bài và trừ về 0 → trượt: mất hết Náo Nhiệt, S4 hồi nửa thời gian → trúng: gây sát thương, màn che 0.3s, Luca mang hình nạn nhân.
3. **Khi cải trang có hai bộ chiêu:**
   - **Bộ mượn:** S1, S2, S3 của nạn nhân, ở cấp chiêu 3/4/5 theo cấp S4. Mở ra với hồi chiêu bằng 0.
   - **Bộ Luca:** S1, S2, S3 của chính Luca.
   - Vừa cải trang thì đang cầm bộ mượn. Bấm **P** để lật, hồi 1s.
   - Mỗi bộ có đồng hồ hồi chiêu riêng, **cả hai cùng chạy** dù đang cầm bộ nào.
4. Chiêu mượn dùng SMVL hoặc SMPT: lấy **chỉ số lớn hơn** trong hai chỉ số của Luca. Loại sát thương giữ như chiêu gốc. Không tốn mana.
5. **Không** mượn nội tại, chiêu phụ, chiêu cuối của nạn nhân. Chiêu mượn cần tài nguyên riêng (đạn, thương, bùa) thì coi như luôn có đủ.
6. Vẫn đánh thường kiểu Luca, tầm Luca, và vẫn có Đòn Phép.
7. **Đổi chỗ:** trong 2s đầu, bấm lại S4 **một lần**: hai người đổi vị trí tức thì. Nạn nhân đang không thể cản phá hoặc không thể bị chọn: từ chối, chưa mất lượt.
8. Đang cải trang không nhận Náo Nhiệt. Nạn nhân chết: vẫn giữ cải trang tới hết giờ. Luca chết: hết.
9. **Hết giờ:** trở lại hình Luca tại chỗ đang đứng. **Từ lúc này** S4 mới bắt đầu hồi 90/75/60s.
10. Nạn nhân có nhiều dạng: lấy bộ của dạng đang dùng lúc trúng bài.

### Nhánh
| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Cuồng Nhiệt:** đòn thường +8 | **Vạt Áo:** S2 thành công +30% tốc chạy 2s | **Gai Góc:** Bước Nhảy gây chảy máu |
| **6** | **Chói Mắt:** S2 thành công làm mù 1s | **Hồng Vĩnh Cửu:** đóa hồng 8s | **Bão Tố:** mỗi Bước Nhảy liên tiếp +10%, tối đa 3 |
| **9** | **Mở Rộng:** sân khấu 6.5 đv | **Lật Tẩy:** đổi chỗ bằng S4 thì choáng nạn nhân 0.8s | **Nổ Tung:** về đóa hồng để vụ nổ 60 +10/cấp |
| **12** | **Đạo Diễn:** được dùng **1 lần chiêu cuối** của nạn nhân, 60% sức mạnh | **Tử Thần:** Bước Nhảy miễn phí mana | **Đào Thoát:** dưới 10% máu tàng hình 1.2s, lùi 4 đv (1 lần mỗi hiệp) |

### Hoạt ảnh
| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | Vỗ tay hai cái | Sàn gỗ, đèn hồng mở ra | Bước Nhảy: cánh hoa thép |
| S2 | Hất tóc, **đèn rọi**, đứng im rất lố | Bị đánh: vỡ thành búp hoa | Hiện sau lưng, chạm vai địch |
| S3 | Hôn đóa hồng | Lao, vệt cánh hoa | Địch xoay vòng vì choáng |
| S4 | Lá bài mạ vàng có mặt địch | Màn sân khấu che 0.3s | Mở ra: hình địch nhưng **đeo nơ hồng**, để người xem phân biệt |

### Ngoại hình
Khung **Gọn**, nam. Màu `#ff4a7a` / `#1f1a26` / `#ffe08a` / tóc đỏ hồng chải lượn `#c22a50`.
- 🔑 Ba toong đầu hoa hồng · áo vest hồng đỏ, một vạt choàng vai 〰 · mũ phớt **cài lá bài tím của Alice**
- **Đầu:** ria mép mảnh vẽ, nháy mắt. **Khi cải trang:** giữ nguyên hình nạn nhân, thêm **nơ hồng** ở cổ và ria mép.
- **Điệu bộ:** đi như đang trên sân khấu, tạo dáng sau mỗi đòn trúng.

### Cách AI chơi
**🤖 Tự chơi** — Mở S1 ở giữa sân rồi đánh trong vùng. S2 bật khi địch **sắp vung đòn đơn mạnh**, không bật trước loạt đòn nhỏ. S3 lao vào, giữ lượt về để thoát. Đủ 100 thì S4 ngay nếu bộ chiêu địch hợp cận chiến; đổi chỗ khi mình sát mép còn nạn nhân ở giữa sân, hoặc nạn nhân cách trên 4 đv. Hai bộ chiêu hồi riêng: **xả hết bộ mượn rồi P về bộ Luca**, xả tiếp, lại P sang; đừng dùng một bộ suốt 16s. Khi cải trang, dùng sổ tay 🤖 của tướng đó. Cấm: S2 khi địch chỉ còn đánh thường tầm xa yếu.
**👁 Gặp Luca** — Đèn rọi: ném **đòn yếu nhất** từ xa để phá thế, hoặc chờ 1.2s. Ra khỏi sân khấu 5 đv. Thanh sắp đầy 100: giữ chiêu né cho lá bài, và đừng đứng gần mép mà để Luca ở giữa. Đã bị cải trang: 16s trở lên là quá lâu để chờ, hãy đánh như gặp **chính tướng mình** cộng thêm bộ Luca.

---

## C8. ALICE — Ảo thuật gia
*Đánh nhầm ảo ảnh thì nổ, quay lưng thì bị đâm. Bạn diễn ngầm của Luca.*

### Chỉ số
| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Alice** | Sát Thủ PT | 1400 +160 | 52 +2.8 | 24 +3.6 | 30 +1.5 | 0.66 +1.8% | 3.5 | 5.5 | Mana, Náo Nhiệt 100 | `#d070ff` |

### Chiêu
| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Náo Nhiệt** | — | Thanh 0–100. Đòn thường trúng +6 Náo Nhiệt; ảo ảnh bị phá +25 và nổ 1.8 đv: 40 +8/cấp +25% SMPT. **Đòn Phép:** mỗi đòn thường thêm 8 +1/cấp +12% SMPT. Đánh từ sau lưng: ×2.5 |
| S1 | **Phi Dao** | 7→5 · 45 | Dao 7 đv: 70→210 +55% SMPT. Có 15 Náo Nhiệt: **tỏa 360°** 8/10/12/14/16 dao, mỗi dao 60% sát thương, một địch trúng tối đa 2 dao |
| S2 | **Lướt Đâm** | 12→9 · 50 | Lướt 4 đv: 70→190 +50% SMPT, từ sau lưng ×1.4. Có 25 Náo Nhiệt: tàng hình 1.2s, để lại ảo ảnh; đâm từ sau lưng ×1.7 và **choáng 0.6s** |
| S3 | **Ảo Ảnh** | 14→10 · 55 | Tạo ảo ảnh chạy về phía địch 8s (máu 25%), Alice tàng hình 1s và lướt nhẹ 2 đv. Có 50 Náo Nhiệt: **đổi chỗ với địch** trong 7 đv, 4→7 ảo ảnh vây nó, chậm 30%, 2s sau chúng chạy loạn; Alice tàng hình 1.5s |
| S4 | **Rực Rỡ, Vui Nào!** | 100/85/70 · 100 | **Ba tiết mục, mỗi lần dùng ra một** (bảng dưới). AI tự chọn theo tình huống; người chơi chọn sẵn được một tiết mục trước hiệp |
| P | **Tẩu Thoát** | 14 | Đổi chỗ với ảo ảnh xa địch nhất |

#### S4 — Rực Rỡ, Vui Nào!: ba tiết mục
| Tiết mục | AI chọn khi | Tác dụng |
|---|---|---|
| 🎪 **Chương Trình Thoát Hiểm** | Dưới 40% máu và có địch trong 6 đv | 6/8/10 Alice chạy tán loạn 4s, Alice thật **tàng hình 3s**, +50% tốc chạy. +40 +8/cấp SMPT trong 5s |
| 🎁 **Hộp Mạo Hiểm** | Bị áp sát hoặc có địch trong 6.5 đv | Ném dao đánh dấu địch, rồi **tự chui vào hộp 1.5s**. **Địch đánh trúng hộp:** đổi chỗ, địch bị nhốt thay, nhận gấp đôi sát thương đòn đó (tối đa 250/375/500 +80% SMPT), **đẩy 2.5 đv**, choáng 1s. **Không ai đánh:** Alice hiện sau lưng kẻ bị đánh dấu, kiếm đâm 300/450/600 +90% SMPT, choáng 1.2s |
| 🃏 **Vạn Biến** | Từ 2 chiêu đang hồi và địch còn trên 50% máu | **Mọi chiêu hồi ngay**, Náo Nhiệt tràn lên **200**. Trong 5/7/9s: +40 +8/cấp SMPT; ảo ảnh nổ mạnh hơn 50%, choáng 0.5s (mỗi địch 3s); mỗi lần Alice dùng S1 hoặc S2, **mọi ảo ảnh làm theo** với 30% sát thương |

- Hộp: chỉ **đòn đơn** của tướng tính là trúng hộp; vùng cháy, độc, vật triệu hồi thì không. Alice trong hộp không nhận sát thương, không bị đẩy.
- Đổi chỗ luôn đặt cả hai lên sàn. Kẻ bị nhốt vẫn bị đẩy xuống vực được.
- Hết Vạn Biến, Náo Nhiệt trên 100 mất phần dư.

### Luật chạy
| Thông số | Giá trị |
|---|---|
| Dao S1 | Bay 20 đv/giây, rộng 0.4 đv, dừng ở địch đầu tiên |
| Dao tỏa 360° | 8/10/12/14/16 dao theo cấp chiêu, chia đều góc, xa 5.5 đv |
| "Sau lưng" | Alice ở trong góc 120° phía sau hướng mặt của địch |
| Ảo ảnh | Trông y như Alice, 25% máu, không gây sát thương, đi như người thật |

1. **Náo Nhiệt tự tiêu:** dùng S1, S2, S3 mà đủ điểm thì **tự** trừ và ra bản mạnh; không đủ thì ra bản thường. S1 tốn 15, S2 tốn 25, S3 tốn 50.
2. **S1 bản mạnh:** thay một dao bằng vòng dao. Một địch trúng tối đa 2 dao mỗi lần dùng.
3. **S2:** hệ số sau lưng xét **lúc chạm địch**. Bản mạnh: ×1.7 thay cho ×1.4 và choáng 0.6s; tàng hình bắt đầu khi lướt xong.
4. **S3 bản mạnh:** đổi chỗ hai người trước → ảo ảnh hiện thành vòng 2 đv quanh địch → 2s sau mỗi ảo ảnh chạy một hướng ngẫu nhiên. Vòng này không chặn đường đi.
5. **Ảo ảnh bị phá:** địch đánh hết máu thì nổ. Hết giờ thì tan, **không** nổ, không cộng điểm.

**S4 chọn tiết mục nào** *(xét từ trên xuống, dừng ở dòng đúng đầu tiên)*:
| Thứ tự | Điều kiện lúc bấm | Ra |
|---|---|---|
| 0 | Người chơi đã chọn sẵn một tiết mục trước hiệp | Đúng tiết mục đó *(chọn Hộp mà không có địch trong 6.5 đv thì xét tiếp bên dưới)* |
| 1 | Alice dưới 40% máu và có địch trong 6 đv | 🎪 Thoát Hiểm |
| 2 | Có địch cận chiến trong 3.2 đv | 🎁 Hộp Mạo Hiểm |
| 3 | Từ 2 trong 3 chiêu S1, S2, S3 còn hồi trên 2s, và địch trên 50% máu | 🃏 Vạn Biến |
| 4 | Có địch trong 6.5 đv | 🎁 Hộp Mạo Hiểm |
| 5 | Còn lại | 🃏 Vạn Biến |

Nút S4 phải hiện **sẵn** hình tiết mục sẽ ra, cập nhật liên tục.

**🎪 Thoát Hiểm:** ảo ảnh xuất phát từ chỗ Alice, chạy đều ra mọi hướng. Alice tấn công thì hết tàng hình sớm, vẫn giữ tốc chạy và SMPT.

**🎁 Hộp Mạo Hiểm, từng bước:**
1. Dao bay tới địch gần nhất trong 6.5 đv, luôn trúng, gắn ruy băng *(người bị đánh dấu)*. Dao không gây sát thương.
2. Alice vào hộp ngay tại chỗ, 1.5s. Trong hộp: không nhận sát thương, không bị đẩy, không làm gì được.
3. **Nếu trong 1.5s có tướng địch đánh trúng hộp** bằng đòn thường hoặc chiêu nhắm, chiêu bay:
   - Đòn đó bị hủy, Alice không mất máu.
   - Kẻ đánh và Alice **đổi chỗ**; kẻ đánh ở trong hộp.
   - Hộp mở ngay: kẻ đánh nhận sát thương phép bằng `2 × sát thương đòn đó`, không quá `250/375/500 +80% SMPT`; bị đẩy 2.5 đv ra xa Alice và choáng 1s.
   - Kẻ đánh đang không thể cản phá: chỉ nhận sát thương, không đổi chỗ, không đẩy, không choáng.
   - Chỉ kích **một lần**, rồi chiêu kết thúc.
4. **Nếu hết 1.5s không ai đánh:** Alice hiện cách lưng người bị đánh dấu 1 đv, gây `300/450/600 +90% SMPT` và choáng 1.2s. Người đó đã đi xa quá 12 đv, chết, hoặc không thể bị chọn: Alice bước ra tại chỗ hộp, không gây gì, hoàn nửa hồi.
5. Không kích hộp: vùng trên sàn, cháy, độc, sát thương theo giây, vật triệu hồi, ụ súng, ảo ảnh.

**🃏 Vạn Biến:**
1. S1, S2, S3, P hồi ngay. Náo Nhiệt đặt thành 200 và trần tạm là 200.
2. Trong 5/7/9s: Alice dùng S1 thì mỗi ảo ảnh ném 1 dao về địch gần nhất; dùng S2 thì mỗi ảo ảnh lướt 4 đv về địch gần nhất. Mỗi cái gây 30% sát thương bản thường, không choáng, không tàng hình.
3. Một lần dùng chiêu của Alice, mỗi địch nhận tối đa 3 đòn từ ảo ảnh. Ảo ảnh không tiêu và không cộng Náo Nhiệt.
4. Hết giờ: Náo Nhiệt trên 100 thì về 100.

### Nhánh
| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Khán Giả:** ảo ảnh bị phá +35 | **Sắc Lẹm:** S1 xa, nhanh hơn 25% | **Bền Bỉ:** ảo ảnh máu +50% |
| **6** | **Bẫy Hoa Lửa:** ảo ảnh nổ mạnh +40%, choáng 0.4s | **Khói Ảo Thuật:** đổi chỗ thả khói chậm 40% | **Hoán Vị:** S1 trúng, dùng lại để hiện chỗ dao |
| **9** | **Bồ Câu:** S2 thả đàn chim câm lặng 0.8s | **Phản Kích:** ảo ảnh bị phá đâm trả một nhát | **Chân Thực:** ảo ảnh đánh 30% sát thương |
| **12** | **Phân Thân:** giữ 3 ảo ảnh, P hồi 6s | **Nụ Cười:** ảo ảnh nổ trúng giảm 8s hồi S4 | **Đổi Mạng:** đòn chí tử thì đổi mạng với 1 ảo ảnh đang sống, còn 10% máu (1 lần mỗi hiệp) |

### Hoạt ảnh
| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S1 | Lá bài lật thành dao | Dao tím hồng xoay | Bụi kim tuyến |
| S2 | Nhún chào | Áo choàng quét qua | Từ sau lưng: hoa giấy đỏ |
| S3 | Mũ úp xuống sàn | Alice thứ hai bước ra | Đổi chỗ: hai người thành hai làn khói đổi màu |
| Ảo ảnh vỡ | — | Phồng như bóng bay | "Bụp", chữ "BỊ LỪA RỒI!" |
| S4 Thoát Hiểm | Búng tay, pháo khói | Mười Alice túa ra từ một chiếc mũ | Mỗi người chạy một kiểu ngốc nghếch |
| S4 Hộp | 0.3s, trống dồn, dao dính ruy băng vào địch | Hộp sọc tím sập quanh Alice, lắc lư mời gọi | Bị đánh: nắp bật, địch ở trong. Không ai đánh: hộp rỗng, kiếm cắm từ sau lưng, pháo giấy |
| S4 Vạn Biến | Tung cả bộ bài lên trời | Đèn sân khấu đủ màu, thanh Náo Nhiệt phát sáng tràn ra ngoài | Mọi ảo ảnh cùng vung tay một nhịp |

### Ngoại hình
Khung **Gọn**, nữ. Màu `#d070ff` / `#2a1a3a` / `#ffd76a` / tóc vàng nhạt xoăn ngắn `#f2dc9a`.
- 🔑 Mũ chóp cao lệch một bên · áo đuôi tôm tím hai tà dài 〰 · quạt lá bài-dao trong tay găng trắng
- **Đầu:** **hoa hồng đỏ của Luca cài trên tóc**, mắt tròn, cười tinh quái. **Đồ:** quần ống ôm sọc, nơ cổ.
- **Điệu bộ:** nhún chào, nháy mắt, xuất hiện từ sau vạt áo. Ảo ảnh có bóng dưới chân nhạt hơn. **Hộp Mạo Hiểm:** hộp đứng sọc tím vàng cao 2.2 đv, nơ to, lắc lư, có khe nhìn thấy hai mắt cười.

### Cách AI chơi
**🤖 Tự chơi** — Cự ly 5 đv, **luôn có 1 ảo ảnh** trên sân. Chuỗi: S3 → chờ địch quay sang ảo ảnh → S2 sau lưng → S1. Đủ 50 Náo Nhiệt và địch đứng ở vị trí tốt hơn mình (giữa sân) còn mình sát mép: **đổi chỗ**. **S4 theo bảng trên.** Thích nhất là Hộp ngay lúc địch cận chiến **đang vung đòn lớn**. Vạn Biến chỉ khi đã xả ít nhất 2 chiêu và có từ 1 ảo ảnh trên sân; dùng xong thì S3 → S1 → S2 liền tay. P là *Thoát*. Cấm: P khi ảo ảnh đứng gần địch hơn mình.
**👁 Gặp Alice** — Không đánh cận chiến vào ảo ảnh; phá từ xa. Đánh kẻ **đang ra chiêu**. **Thấy hộp sọc tím: đừng đánh vào**, đừng đứng quay lưng ra vực; cứ 1.5s thì lướt hoặc bật khiên vì Alice sẽ hiện sau lưng kẻ có ruy băng. Có thể ném đòn yếu nhất vào hộp để lĩnh ít sát thương trả lại. Đèn sân khấu bật (Vạn Biến): lùi và phá ảo ảnh từ xa. Thanh Náo Nhiệt trên 50: đừng đứng giữa sân trong khi Alice ở mép.

---

## C9. CHRONO & NEO — Hai thời đại, một cò súng
*Chrono chậm và nặng, Neo nhanh và nhẹ. Đổi đúng lúc là không bao giờ hết đạn.*

### Chỉ số
| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Chrono & Neo** | Xạ Thủ VL | 1400 +160 | 59 +3.2 | 26 +3.8 | 30 +1.4 | 0.68 +2.5% | 3.3 | 6.0 | Mana 320 +40 | `#6ac0ff` |

### Chiêu
**Hai băng đạn riêng**, tăng theo cấp tướng. Súng không cầm trên tay không tự nạp.

| Ô | Hồi · Mana | 🕰 Chrono *(Quá Khứ, nặng)* | 🔮 Neo *(Tương Lai, nhẹ)* |
|---|---|---|---|
| NT | — | **5→10 viên**, mỗi viên ×1.5 sát thương, −25% tốc đánh, **xuyên 20% giáp**, nạp 2.2s | **12→20 viên**, mỗi lần bóp cò bắn 2 viên liền, mỗi viên ×0.55, **+20% tốc đánh**, +8% tốc chạy, nạp 1.4s |
| S1 | 7→5 · 45 | Viên nặng 8 đv xuyên: 90→250 +80% SMVL, **đẩy 1.5 đv** | 2 viên đuổi theo địch 7 đv: tổng 75→205 +65% SMVL, chậm 30% 1s |
| S2 | 13→10 · 55 | **Liên Xạ:** quét 12 đv, đánh dấu mọi địch và vật triệu hồi, ngắm 1.2s rồi 0.5s **xả hết băng** chia đều lên các dấu, **địch chạy xa cũng trúng** (tường và cột vẫn chắn). Mỗi viên 45% SMVL +10→26. Trong lúc đó đi chậm 30%, **không thể cản phá** | **Mưa Đạn:** nón 8 đv, 7→10 viên, tổng 90→250 +80% SMVL; lên khiên gây ×1.5 |
| S3 | 12→8 · 45 | Bước tới 2.5→3.5 đv, nạp đầy băng Chrono, giảm 30% sát thương 2→3.5s | Lướt 5→6.5 đv, nạp đầy băng Neo, để lại **ảo ảnh không thể bị phá** 8s, tự bắn 25% sát thương. Trong 8s bấm lại để **đổi chỗ**, nhiều lần, cách nhau 2s; mỗi lần đổi +25% tốc chạy và tốc đánh 1.5s. Hồi chiêu chỉ bắt đầu từ giây thứ 4 |
| S4 | 105/90/75 · 100 | **Liên Hoa Quá Khứ**, bảng dưới | **Liên Hoa Tương Lai**, bảng dưới |
| P | 4 | **Sang Chrono:** sóng **đẩy 1.5 đv** quanh 2.5 đv, giảm 25% sát thương 1s | **Sang Neo:** +40% tốc chạy 1.5s |

#### S4 — Liên Hoa Thời Không
Hai người tựa lưng, **hợp nhất 5/5.5/6s**. Mỗi 0.5s xả **hai vòng đạn** cùng lúc: vòng nặng của Chrono xen vòng nhẹ của Neo, lệch nhau nửa khe. Mỗi đợt xoay thêm một chút, đạn bay thẳng, nhìn như bông sen nở. Mỗi đợt một địch trúng tối đa 1 viên nặng và 1 viên nhẹ. Vẫn đi lại và dùng được S3; không đổi thế được. **Thế đang cầm lúc bấm quyết định dạng:**

| | 🕰 Bấm khi là Chrono | 🔮 Bấm khi là Neo |
|---|---|---|
| Để làm gì | **Giữ đất, đuổi kẻ áp sát** | **Cơ động, bắn từ hai phía** |
| Số viên mỗi vòng | 8/10/12 | 8/10/12 |
| Viên nặng *(xuyên)* | To hơn: 45/65/85 +16% SMVL, **đẩy 0.5 đv** (mỗi địch 1 lần mỗi 1s) | 28/42/56 +10% SMVL |
| Viên nhẹ | 18/27/36 +7% SMVL | 25/36/47 +9% SMVL |
| Trong lúc xả | Chậm 20%, giảm 20% sát thương nhận | **+10/14/18% tốc chạy** |
| Thêm | — | **Ảnh Chiếu** không thể bị phá đứng ở chỗ bấm chiêu, cùng xả đạn 50% sát thương. **Bấm lại S4 để đổi chỗ** với nó, cách nhau 1.5s |
| Kết thúc | **Nở Rộ:** 20 viên nặng tỏa tròn 8 đv, 80/120/160 +30% SMVL (mỗi địch 1 viên), **đẩy 3 đv** kẻ trong 3 đv | **Tàn Hoa:** 10/15/20 viên nhẹ tỏa tròn 8 đv, 50/75/100 +20% SMVL (mỗi địch 1 viên), rồi tự lướt 3 đv ra xa địch gần nhất |

### Luật chạy
**Số đạn theo cấp tướng**
| Cấp | 1 | 3 | 6 | 9 | 12 | 15 | 18 |
|---|---|---|---|---|---|---|---|
| 🕰 Chrono | 5 | 5 | 6 | 7 | 8 | 9 | 10 |
| 🔮 Neo | 12 | 12 | 14 | 14 | 16 | 18 | 20 |

| Thông số | Giá trị |
|---|---|
| Đạn nặng (Chrono) | Màu cam đồng, bán kính 0.5 đv, 17 đv/giây ở S4, 26 đv/giây khi đánh thường |
| Đạn nhẹ (Neo) | Màu lam, bán kính 0.35 đv, 27 đv/giây ở S4, 34 đv/giây khi đánh thường |

**Đạn và đổi thế**
1. Đầu hiệp cầm Neo, cả hai băng đầy.
2. Mỗi đòn thường: Chrono tốn 1 viên; Neo tốn 2 viên và bắn 2 viên cách nhau 0.08s. Đòn Neo tính là **một** lần đánh, nội tại trang bị kích 1 lần.
3. Hết băng thì tự nạp **băng đang cầm**. Đang nạp mà đổi thế: ngừng nạp, lần sau cầm lại nạp từ đầu. Băng không cầm trên tay không tự đầy.
4. S1 không tốn đạn. Đổi thế không hủy hồi chiêu: S1, S2, S3 **dùng chung một đồng hồ hồi** cho cả hai thế.

**S2 Chrono — Liên Xạ, từng bước**
1. Bấm: đánh dấu cam mọi địch và vật triệu hồi của địch trong 12 đv (tối đa 6). Không có ai: không cho bấm.
2. 1.2s ngắm: vẫn đi được, chậm 30%, không thể cản phá.
3. 0.5s xả: bắn hết số viên còn trong băng, chia lần lượt cho các dấu còn sống; ưu tiên tướng khi chia lẻ. 1 địch thì trúng hết.
4. Đạn tự đuổi theo người có dấu, xa bao nhiêu cũng tới; **tường và cột chặn được**, màn chặn đạn cũng chặn được.
5. Hết xả, băng về 0 và bắt đầu nạp.

**S3 Neo — ảo ảnh, từng bước**
1. Lướt đi, ảo ảnh ở lại chỗ cũ 8s. Ảo ảnh không thể bị phá, không bị đẩy, tự bắn địch gần nhất trong 6 đv với 25% sát thương.
2. Từ 0.3s sau khi lướt: bấm lại S3 để đổi chỗ với ảo ảnh. Sau mỗi lần đổi phải chờ 2s.
3. Hồi chiêu bắt đầu đếm ở **giây thứ 4** sau lần bấm đầu. Khi ảo ảnh còn, nút S3 là nút đổi chỗ.
4. Chuyển sang Chrono thì ảo ảnh vẫn còn và vẫn đổi chỗ được.

**S4 — Liên Hoa Thời Không, từng bước**
1. Lúc bấm, ghi lại thế đang cầm: đó là **dạng** của cả chiêu. Từ đó tới hết, P bị khóa.
2. Lấy đà 0.4s, rồi cứ mỗi **0.5s** bắn một đợt, tổng **10/11/12 đợt** theo cấp chiêu.
3. **Mỗi đợt có hai vòng bắn cùng lúc từ thân người:**
   - Vòng nặng: 8/10/12 viên, chia đều 360°.
   - Vòng nhẹ: cùng số viên, lệch **nửa khe** so với vòng nặng, nên mỗi viên nhẹ nằm giữa hai viên nặng.
4. Đợt sau xoay thêm **12°** so với đợt trước, luôn cùng một chiều. Đạn bay **thẳng**, không đuổi. Nhiều đợt nối nhau nhìn như bông sen xoay.
5. Viên nặng xuyên địch, xa 9 đv. Viên nhẹ dừng ở địch đầu tiên, xa 9 đv. Tường và cột chặn cả hai.
6. Mỗi đợt, một địch nhận tối đa 1 viên nặng và 1 viên nhẹ.
7. Không tốn đạn trong băng. Không đánh thường, không dùng S1, S2; **dùng được S3**. Bị choáng: ngừng bắn trong lúc choáng, thời gian vẫn trôi.
8. **Riêng dạng Chrono:** bản thân chậm 20%, giảm 20% sát thương nhận. Viên nặng đẩy 0.5 đv theo hướng đạn, mỗi địch 1 lần mỗi 1s. Kết thúc: 20 viên nặng tỏa đều 360° xa 8 đv, đồng thời đẩy 3 đv mọi địch trong 3 đv.
9. **Riêng dạng Neo:** tại chỗ bấm chiêu hiện một **Ảnh Chiếu** không thể bị phá, đứng yên, cứ mỗi đợt cũng bắn hai vòng với 50% sát thương. Mỗi địch, mỗi đợt nhận tối đa 1 nặng 1 nhẹ **từ mỗi nguồn**. Bấm lại S4: đổi chỗ với Ảnh Chiếu, cách nhau 1.5s, không giới hạn số lần. Kết thúc: 10/15/20 viên nhẹ tỏa đều xa 8 đv, Ảnh Chiếu tan, người thật lướt 3 đv ra xa địch gần nhất, dừng ở mép vực.
10. S3 và S4 có hai cái bóng riêng: nút S3 đổi với ảo ảnh của S3, nút S4 đổi với Ảnh Chiếu.

### Nhánh
| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Cò Đôi:** Chrono +1, Neo +2 viên | **Hồi Nhịp:** nạp nhanh +25% | **Xuyên Không:** S3 xa hơn 25% |
| **6** | **Quá Khứ:** Liên Xạ gây thiêu | **Nghịch Ảnh:** đổi chỗ bằng S3 thì choáng 0.6s quanh 2 đv (mỗi địch 6s) | **Đồng Bộ:** P nạp đầy cả hai |
| **9** | **Vụ Nổ:** S3 Chrono, bấm lại trong 2.5s thì chỗ cũ nổ, **đẩy 2 đv** | **Sinh Tồn:** đổi chỗ với ảo ảnh hồi 40% máu mất trong 2s (mỗi 6s) | **Tự Do:** P hồi 2s, nạp ngay 1 viên |
| **12** | **Nghịch Lý:** mỗi phát bắn cả hai loại, đạn phụ 30% | **Vòng Lặp:** đòn chí tử tua về 3s trước với 25% máu (1 lần mỗi trận) | **Giao Thoa:** trong Liên Xạ giảm 40% sát thương, và bấm lại S2 để **kéo** địch trong 6 đv về trước nòng súng |

### Hoạt ảnh
| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đổi thế | Bánh răng đồng ↔ vòng sáng lam lật qua người | Tóc và áo đổi kiểu | |
| S1 | Lên cò nặng / nhún | Đạn đồng to / hai vệt lam | Khói / tia số |
| S2 | Mặt đồng hồ hiện dưới chân, kim quét, dấu ngắm cam trên từng địch / nhún | Loạt nổ theo tiếng tích tắc / mưa lam | Kim quay |
| S3 | Bước nặng / nhòe | Hơi nước / ảo ảnh lam ở lại, đổi chỗ thì hai vòng sáng lóe cùng lúc | |
| S4 | 0.4s, hai người lưng tựa lưng, đồng hồ quả quýt mở | **Chrono:** sen đồng cam, cánh to, mỗi đợt "thịch" · **Neo:** hai bông sen lam ở hai nơi, cánh mảnh, xoay nhanh | Chrono: nở bung, sóng đẩy · Neo: cánh hoa tan, người vụt ra xa |

### Ngoại hình
Khung **Gọn**; một thân hai dạng, đổi bằng vòng sáng quét từ chân lên.
- **Chrono:** nam trung niên, đồng cam `#d08a4a` / nâu `#4a3426`. 🔑 mũ quả dưa có kính bánh răng · áo choàng ngắn · súng ngắn đồng nòng dài. Điệu bộ nặng, ngắm kỹ.
- **Neo:** nam trẻ, lam `#6ac0ff` / trắng `#eef6ff`. 🔑 tóc lam dựng, tấm kính mắt sáng · áo khoác cổ cao viền sáng · hai súng nhỏ phát quang. Điệu bộ nhún nhảy.
- **Chiêu cuối:** hai người cùng hiện, tựa lưng. Dạng Chrono: Chrono đặc, Neo mờ, sen **cam đồng**. Dạng Neo: Neo đặc, Chrono mờ, thêm một Ảnh Chiếu lam trong suốt, hai bông sen **lam**.
- Chung: chiếc **đồng hồ quả quýt** ở cùng một vị trí thắt lưng, để biết là một người.

### Cách AI chơi
**🤖 Tự chơi** — Hết băng thế này thì **P sang thế kia**, đừng nạp tay. Xa: Neo bắn, Chrono S1 và S2. Bị dí: P đẩy → S3 Neo lướt. Giữ lượt đổi chỗ với ảo ảnh cho lúc nguy. **Chọn dạng S4:** bị áp sát, địch cận chiến, hoặc địch đứng giữa mình và vực → **Chrono**; địch bắn xa, nhiều chiêu định hướng, hoặc mình cần chạy → **Neo**, đặt Ảnh Chiếu ở một bên rồi chạy sang bên kia để địch kẹt giữa hai bông sen. Đổi chỗ khi địch vừa áp sát dưới 2.5 đv. Cấm: Liên Xạ khi còn dưới 4 viên Chrono; bấm S4 khi chưa kiểm tra đang ở thế nào.
**👁 Gặp Chrono & Neo** — Nhìn màu: đồng là đòn nặng, hãy né từng viên; lam là đòn nhẹ, hãy áp vào. Bị dấu ngắm cam: **ra sau cột** trong 1.2s. **Sen cam (Chrono):** lùi trên 7 đv và tránh đứng gần vực, đừng cố áp sát, nhất là nhịp cuối. **Hai bông sen lam (Neo):** đứng ngoài khoảng giữa hai bông; người thật là người đang đi lại.

---

## C10. LÔI MINH — Lôi Phong Thương
*Năm ngọn thương trên lưng. Ném đi là hiểm, thu về còn hiểm hơn.*

### Chỉ số
| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Lôi Minh** | Sát Thủ VL | 1450 +165 | 61 +3.4 | 28 +3.7 | 31 +1.6 | 0.68 +2.3% | 3.55 | 2.3 | Mana | `#ffe14a` |

### Chiêu
| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Lôi Phong Thương Tách** | — | Mang **5 thương** trên người. Chiêu có dấu ⚡ tốn 1 thương và cắm nó xuống sân; **hết thương thì không dùng được chiêu ⚡**. Thương cắm 12s rồi tự tan về người; chạm vào là nhặt lại ngay |
| S1 | **Lôi Tốc** *(chạm)* | **2 lượt**, mỗi lượt 8→6 · 35 | **Không tốn thương.** Đường sét hiện 0.35s, rồi hóa sét (không nhận sát thương) lao qua các thương đang cắm trong 10 đv, từ thương mới nhất về cũ nhất, tối đa 3 thương. Mỗi đoạn 70→190 +55% SMVL, mỗi địch tối đa 2 đoạn. Cần ít nhất 1 thương trên sân |
| S1 | **Phi Thương** ⚡ *(giữ)* | *(chung lượt)* | Ném 8 đv: 65→185 +60% SMVL. Trúng tướng thì cắm **ngay sau lưng** nó, trượt thì cắm ở cuối đường |
| S2 | **Lôi Bộ** ⚡ | 11→8 · 45 | **Có thương:** lướt 4 đv rồi đâm tới 2 đv: 70→200 +60% SMVL, chậm 30% 1s, thương cắm ở cuối đường. **Hết thương:** vẫn dùng được, chỉ lướt 4 đv |
| S3 | **Lôi Vũ** ⚡ | 14→10 · 55 | Chọn vùng 2 đv trong 7 đv, ném thương lên trời. 0.5s sau rơi xuống: 80→220 +65% SMVL, **choáng 0.7→1s**, thương cắm giữa vùng |
| S4 | **Thiên Lôi Giáng Thế** ⚡ | 100/85/70 · 100 | Biến mất 1.2s, vòng 2.5 đv bám địch, khóa 0.4s cuối: 400/575/750 +140% SMVL, choáng 0.9s, cắm thương tại chỗ rơi; mỗi thương đang cắm phóng sét về, +8%, tối đa +32% |
| P | **Thu Thương** | 8 | **Mọi thương trên sân** rung và hiện đường bay 0.25s, rồi bay ngược về Lôi Minh, xuyên địch: 35 +7/cấp +30% SMVL mỗi thương. Thương thứ hai trở đi lên cùng một địch còn 50%. Về tới người là dùng lại được ngay |

### Luật chạy
| Thông số | Giá trị |
|---|---|
| Số thương | 5; nhánh Lục Thương, Thất Thương, Vạn Thương mỗi nhánh +1 → tối đa 8 |
| Phi Thương | Bay 24 đv/giây, rộng 0.5 đv |
| Lôi Tốc | 30 đv/giây, đường sét rộng 1 đv |
| Thu Thương | Báo 0.25s, bay về 28 đv/giây, rộng 0.6 đv |

**Mỗi cây thương luôn ở đúng một trong bốn chỗ:** trên người → đang bay đi → cắm trên sân → đang bay về → trên người.

| Chiêu | Tốn thương | Trên người còn 0 thương thì |
|---|---|---|
| S1 chạm: Lôi Tốc | 0, nhưng cần ít nhất 1 thương **cắm trên sân** | Dùng được |
| S1 giữ: Phi Thương | 1 | Nút mờ, không dùng được |
| S2: Lôi Bộ | 1 | Dùng được, **chỉ lướt**: không đâm, không sát thương, không chậm, không cắm thương |
| S3: Lôi Vũ | 1 | Nút mờ |
| S4: Thiên Lôi | 1 | Nút mờ |
| P: Thu Thương | 0, lấy về hết | Dùng được nếu có thương trên sân |

1. **Trừ thương lúc thương rời tay**, không phải lúc bấm. Bị choáng khi đang lấy đà: thương còn nguyên, chiêu không vào hồi.
2. Đầu hiệp: đủ thương trên người, sân không có thương nào.
3. **Nhặt:** Lôi Minh tới gần thương cắm dưới 0.8 đv thì nhặt. Thương vừa cắm phải chờ 1s mới nhặt được, để S2 không tự nhặt lại ngay.
4. Thương cắm 12s thì tan và **trở về người**. Sàn dưới thương vỡ: cũng trở về người. Địch không phá được thương.
5. **S1, chạm và giữ chung 2 lượt.** Giữ trên 0.2s là Phi Thương. Dùng một lượt thì lượt đó hồi riêng, lần lượt từng cái.
6. **Phi Thương** trúng tướng: gây sát thương rồi cắm ở **1 đv sau lưng** tướng đó theo hướng bay. Chỗ đó là tường hoặc ngoài mép: cắm ngay chân tướng. Trượt: cắm ở cuối 8 đv, hoặc trước tường.
7. **Lôi Tốc, từng bước:**
   - Lấy các thương cắm trong 10 đv, chọn tối đa 3 cây cắm **mới nhất**.
   - Hiện đường sét: Lôi Minh → cây mới nhất → cây kế → cây thứ ba. Báo 0.35s, trong lúc này còn bị choáng và ngắt được.
   - Hóa sét chạy theo đường đó: không nhận sát thương, không bị khống chế, đi xuyên cột.
   - Mỗi đoạn trúng địch gây sát thương 1 lần; một địch tối đa 2 đoạn.
   - Đứng lại ở cây cuối cùng. Các thương **vẫn cắm**, không nhặt lên.
   - Không có thương cắm: bấm không có tác dụng, không tốn lượt.
8. **S2 có thương:** lướt 4 đv → đâm tới 2 đv phía trước, rộng 1 đv → thương cắm ở cuối mũi đâm. Hướng đó là vực: dừng ở mép, thương cắm ở mép.
9. **S3:** ném thương lên trời (thương rời người), vòng 2 đv hiện trên sàn, đúng 0.5s sau rơi: sát thương và choáng cả vòng, thương cắm giữa vòng. Lôi Minh bị choáng sau khi ném: thương vẫn rơi.
10. **S4:** biến mất 1.2s, không thể bị chọn. Vòng bám địch 0.8s đầu, đứng yên 0.4s cuối. Rơi xuống giữa vòng. Đếm thương đang cắm lúc rơi, **không** tính cây của chính S4: mỗi cây +8%, tối đa +32%.
11. **P, từng bước:** mọi thương cắm rung và hiện đường bay 0.25s → bay thẳng về **chỗ Lôi Minh đang đứng**, đổi hướng nếu Lôi Minh di chuyển, xuyên địch và cột → chạm người là tính vào số thương. Một địch: cây đầu trúng 100%, mỗi cây sau 50%. Bị choáng trong 0.25s báo: hủy, hoàn nửa hồi. Đã bay thì không ngắt được. Không có thương trên sân: không cho bấm.
12. Lôi Minh chết: mọi thương biến mất.

### Nhánh
| Cấp | Nhánh 1 *(Nhiều thương)* | Nhánh 2 *(Sấm sét)* | Nhánh 3 *(Đi săn)* |
|---|---|---|---|
| **3** | **Lục Thương:** mang 6 thương | **Lôi Khí:** +4% tốc chạy mỗi thương đang cắm, tối đa 12% | **Phi Nhanh:** Phi Thương 10 đv, bay nhanh hơn 25% |
| **6** | **Từ Thương:** Thu Thương kéo địch trúng 1.5 đv theo hướng bay | **Lôi Ấn:** dính 2 đoạn Lôi Tốc thì tê liệt 0.5s | **Mài Thương:** địch cách thương cắm 2 đv bị −10% giáp |
| **9** | **Thất Thương:** thêm 1 thương; nhặt thương hồi 1s cho Thu Thương | **Dư Chấn:** đường Lôi Tốc để điện 1.5s, chậm 40% | **Thu Hồi Khẩn:** dưới 30% máu, S2 dịch tới thương xa nhất |
| **12** | **Vạn Thương Quy Tông:** thêm 1 thương; Thu Thương về tới người thì phóng tiếp một vòng quanh 4 đv, 60% sát thương | **Lôi Thần:** Lôi Tốc đi qua tối đa 5 thương, mỗi địch tối đa 3 đoạn | **Trời Phạt:** S4 kết liễu thì mọi thương về người và hồi mọi chiêu |

### Hoạt ảnh
| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Số thương | 5 thương xòe quạt sau lưng, vơi từng cây | | Hết thương: lưng trống, tay không |
| S1 chạm | Đường sét mờ nối các thương 0.35s | Người thành tia gấp khúc | Khựng ở mỗi góc, vết cháy gấp khúc |
| S1 giữ | Ngả người, tay kéo ra sau | Thương vàng vút đi | Xuyên qua, cắm rung sau lưng địch |
| S2 | Nhún | Vệt điện, mũi thương đâm tới | Thương ở lại, người lướt qua |
| S3 | Ném thẳng lên trời, vòng vàng hiện | Bóng thương to dần trong vòng | Thương cắm "ẦM", sét lan theo vòng |
| P | Mở tay, mọi thương rung, đường bay sáng 0.25s | Thương nhổ khỏi đất bay ngược "vút vút" | Xòe lại thành quạt sau lưng |
| S4 | Nhảy, sân tối, mây cuộn | Một cột sét vàng | Trắng màn, sàn nứt |

### Ngoại hình
Khung **Cao**, nam. Màu `#ffe14a` / `#4a2a00` / `#ffffff` / tóc đen vệt vàng dựng ngược `#201a12`.
- 🔑 Thương mũi hình tia chớp 2,3 đv · **5 thương ngắn** đeo lưng xòe quạt (tối đa 8 khi lên nhánh), vơi từng cây khi cắm, **đếm được từ camera trận** · dải lụa trắng bay ngược sau vai 〰
- **Đồ:** giáp vai một bên hình mây cuộn, quần võ nâu, chân quấn băng. Ấn sét giữa trán.
- **Điệu bộ:** đứng một chân trên giáo cắm; dừng đột ngột, bụi tới sau.

### Cách AI chơi
**🤖 Tự chơi** — Luôn **giữ lại 1 thương** cho S3 hoặc S2, trừ khi đủ giết. Cắm thương sao cho **địch nằm giữa thương và mình**. Chuỗi chính: S3 choáng → S2 đâm → giữ S1 ném ra sau lưng địch → P thu về xuyên người địch → chạm S1 nếu còn thương cắm. Lôi Tốc trước rồi mới Thu Thương, vì thu xong thì không còn gì để lao tới. Bị dí: chạm S1 tới thương ở xa. Thương trên người còn 0–1 và P sẵn sàng: P ngay khi đường bay cắt qua địch. S4 khi địch vừa dùng chiêu lướt. Cấm: P khi không thương nào bay qua địch mà trên người còn từ 3 thương.
**👁 Gặp Lôi Minh** — **Đếm thương trên lưng.** Hết thương và P vừa dùng: 8s tới Lôi Minh chỉ còn đánh thường, lao vào. Thương cắm sau lưng bạn nghĩa là sắp bị xuyên: **đừng đứng trên đường nối giữa thương và Lôi Minh**. Thương rung 0.25s: bước ngang. Đứng cạnh thương cắm để Lôi Minh khó nhặt. Vòng S3: ra khỏi 2 đv trong 0.5s. Vòng S4: chạy đều, đổi hướng ở 0.4s cuối.

---

# PHẦN D — TƯỚNG KHÁC: MÁU GỐC, HỒI VÀ KHIÊN

Các tướng dưới đây **chỉ sửa đúng những số ghi ở đây**, phần còn lại của bộ chiêu giữ nguyên.

## D1. Máu gốc của các tướng hỗ trợ
| Tướng | Máu cấp 1 | Thêm mỗi cấp | Ở cấp 9 |
|---|---|---|---|
| Lan | 1200 | +136 | 2288 |
| Justus | 1320 | +148 | 2504 |
| Lyra | 1260 | +142 | 2396 |
| Aria | 1180 | +134 | 2252 |
| Regina | 1460 | +162 | 2756 |
| Victoria | 1400 | +152 | 2616 |
| Ariston | 1500 | +168 | 2844 |

Oktava *(người khổng lồ đi cùng Aria)*: máu = 62% máu tối đa của Aria + 300.

## D2. Lượng hồi và khiên
Mọi "% máu tối đa" là của **người nhận**, đi qua luật ở Phần B.

| Tướng | Ô | Khi nào | Lượng |
|---|---|---|---|
| **Lyra** | S3 | Dùng chiêu; Võ Đài thêm cho đồng minh thấp máu nhất | Khiên 90→260 +45% SMPT +8% máu tối đa, 2.5s |
| **Lyra** | Nhánh 3, Mạch Ngầm | Dùng S3 | Hồi thêm 4% máu tối đa + 8% máu đã mất |
| **Justus** | S2 | Dùng chiêu; đồng minh trong 5 đv nhận 60% | Khiên 100→270 +45% SMPT +9% máu tối đa, 3s |
| **Justus** | S4 | Mỗi 1.5s đứng trong trận, Justus và đồng minh | Khiên 7% máu tối đa |
| **Aria** | Hòa Âm VVV | Gõ ba nốt Vàng; Aria, Oktava, đồng minh trong 5 đv | Khiên 120 +15/cấp +8% máu tối đa |
| **Aria** | S3 | Oktava lao về Aria | Khiên 70→200 +40% SMPT +7% máu tối đa, 3s |
| **Victoria** | S2 dạng Lục | Lướt | Khiên 60→180 +6% máu tối đa |
| **Regina** | S1 | Cả hai người | Khiên 90→220 +8% máu tối đa |
| **Regina** | S2 có đồng minh | Cả hai người | Hồi 4→6% máu tối đa + 12→20% máu đã mất |
| **Regina** | S2 một mình | Regina | Hồi 5→8% máu tối đa + 18→28% máu đã mất |
| **Ariston** | S3 | Mỗi giây khi đang bật | Hồi 2→3.8% máu tối đa |
| **Lan** | S3 lên bạn hoặc mình | Ném trúng | Hồi 30→85 +22% SMPT +3% máu tối đa |
| **Lan** | Bùa Phản, T T S lên bạn | Ném trúng | Khiên X +6% máu tối đa, 4s *(X = 60 +12/cấp +45% SMPT)* |
| **Lan** | Bùa Tam Hợp, T K S lên bạn | Ném trúng | Khiên X × 0.9 +6% máu tối đa |
| **Lan** | Cổ Thụ, S S S | Đứng trong vùng cây | Khiên X × 0.6 +5% máu tối đa, 1 lần; hồi 1.8% máu tối đa mỗi giây |
| **Lan** | Cây Bắn, S S T | Viên bay về đồng minh | Hồi X × 0.25 +2% máu tối đa |
| **Lan** | S4 | Trận khép lại, phe mình trong trận | Hồi 40% sát thương chiêu gây ra +8% máu tối đa |
| **Death** | Nội tại | Trúng bằng lưỡi liềm | Hồi 8 +2/cấp +0.6% máu tối đa |
| **Dr. Vector** | S2 Radar | Dùng chiêu | Khiên 80→220 +30% SMPT +5% máu tối đa, 3s |
| **Jack "Sáu Lỗ"** | Nhánh 6, May Mắn | Mỗi phát S2 trượt | Khiên 30 +5/cấp +1.5% máu tối đa |
| **Jack "Sáu Lỗ"** | Nhánh 12, Mạng Thứ Hai | Thoát chết | Khiên 150 +5% máu tối đa |
| **Kip** | Nhánh 6, Nuốt Đạn | Mỗi viên đạn nuốt được | Hồi 20 +3/cấp +0.8% máu tối đa |
| **Thanh Phong** | P, Nghịch về Thuận | Lướt lùi | Khiên 80 +12/cấp +5% máu tối đa |
| **Bạch Diệp** | S3 Kiếm Hộ Pháp | Dùng chiêu | Khiên 50→150 +6 mỗi Kiếm +4% máu tối đa, 2.5s |
| **Galo** | P, hóa thú | Lúc hóa | Khiên 100 +15/cấp +6% máu tối đa |
| **Mira** | Nhánh 3, Chữa Lành | Mỗi tia trúng | Hồi 6 +1/cấp +0.3% máu tối đa |
| **Mochi** | Nội tại, Kẹo Rơi | Nhặt kẹo | Hồi 25 +5/cấp +1.5% máu tối đa |
| **Aurum** | S3 Muối | Dùng chiêu | Khiên 60→180 +30% SMPT +5% máu tối đa, 2s |
| **Aurum** | Bình Hồi Phục (Thủy Ngân + Muối) | Tự uống | Hồi 70 +14/cấp +40% SMPT +4% máu tối đa |
| **Gorm** | S3 Hấp Thụ | Há miệng | Khiên 80→220 +6% máu tối đa, 3s |
| **Valerius** | Nhánh 9, Bất Khuất | Dưới 25% máu, hồi 45s | Khiên 150 +20/cấp +6% máu tối đa |

## D3. Phép bổ trợ và trang bị đã có
| Tên | Lượng |
|---|---|
| Phép **Hồi Máu** | Hồi 15% máu tối đa, +30% tốc chạy 1s |
| Phép **Lá Chắn** | Khiên 150 +20/cấp +7% máu tối đa, 2.5s |
| **Lời Nguyện** | Hồi 100 +15/cấp +7% máu tối đa cho mình và đồng minh trong 5 đv |
| **Thành Lũy** | Khiên 100 +15/cấp +7% máu tối đa cho mình và đồng minh trong 5 đv, 2.5s |
| **Đai Bàn Thạch** | Bị đẩy: khiên 100 +15/cấp +3% máu tối đa |
| **Khiên Sinh Tử** | Dưới 30% máu: khiên 150 +15/cấp +5% máu tối đa, 3s (mỗi 40s) |
| **Vuốt Trăng** | Khiên 100 +12/cấp +4% máu tối đa |
| **Vòng Hộ Mệnh** | Khiên 140 +14/cấp +5% máu tối đa, 3s |
| **Huyết Kiếm** | Hút máu dư thành khiên, tối đa 200 +4% máu tối đa |

Món nào chưa có trong game thì bỏ qua.

---

# PHẦN E — 12 TRANG BỊ

## E1. Bảng món
| Món | Vàng | Hợp với | Chỉ số | Nội tại hoặc kích hoạt |
|---|---|---|---|---|
| **Nỏ Tẩm Độc** | 2800 | Xạ Thủ VL, PT | +30% tốc đánh, +15% chí mạng; +25 SMVL **hoặc** +45 SMPT tùy tướng | Đòn thường giảm 40% hồi máu 3s; trúng 4 đòn liền thì thành **55%** |
| **Răng Hút Mạch** | 2900 | Đấu Sĩ, Sát Thủ VL | +40 SMVL, +200 máu, +8% hút máu | Sát thương vật lý giảm 40% hồi máu 3s; bạn **hồi bằng 30% lượng bị chặn** |
| **Đèn Dịch Hạch** | 2800 | Pháp Sư, Sát Thủ PT | +70 SMPT, +15 tăng tốc chiêu | Chiêu trúng giảm 40% hồi máu 4s, **lây** sang địch trong 3 đv. Kẻ dính mà được hồi: nhận sát thương phép bằng 25% lượng hồi |
| **Giáp Ôn Dịch** | 2700 | SP Tank, SP Buff, Đấu Sĩ | +400 máu, +40 kháng phép | **Mọi địch trong 4 đv** bị giảm 40% hồi máu, không cần đánh trúng |
| **Búa Nghiền Giáp** | 3000 | Xạ Thủ VL, Đấu Sĩ VL, Sát Thủ VL | +40 SMVL, +15% tốc đánh | Sát thương vật lý lên tướng: −5% giáp, tối đa 5 tầng, 5s. **Phá Khiên 35%** trong 3s |
| **Quyền Trượng Xé Màn** | 3000 | Mọi vai PT | +75 SMPT, +200 máu | Chiêu và Đòn Phép: −10% **giáp và** kháng phép trong 4s. **Phá Khiên 35%** trong 3s |
| **Chuông Ban Mai** | 2700 | Tướng hỗ trợ | +50 SMPT, +250 máu | Hồi máu và khiên từ chiêu của bạn cộng thêm **3% máu tối đa** người nhận (mỗi người 1 lần mỗi 4s) |
| **Vương Miện Tràn Đầy** | 2700 | Tướng hỗ trợ | +45 SMPT, +15 tăng tốc chiêu, +150 máu | Hồi máu **dư** thành khiên 4s, tối đa 10% máu tối đa người nhận. Khiên tự hết giờ mà chưa vỡ: hồi lại 30% phần còn |
| **Áo Choàng Hộ Giới** | 2600 | Tướng hỗ trợ | +350 máu, +25 giáp, +25 kháng phép | Người nhận khiên của bạn: +15 giáp và kháng phép, kháng hiệu ứng +20% khi khiên còn |
| **Gương Trả Lễ** | 2800 | Tướng hỗ trợ | +70 SMPT, +10 tăng tốc chiêu | Tích 25% lượng hồi và khiên bạn tạo ra, tối đa 80 +14/cấp. Chiêu hoặc đòn thường kế trúng tướng xả hết thành sát thương phép (mỗi 6s) |
| 🕯 **Đồng Hồ Ân Huệ** *(kích hoạt, hồi 45s)* | 2600 | Tướng hỗ trợ | +45 SMPT, +250 máu | Chọn mình hoặc bạn trong 7 đv. 2.5s sau hồi lại **45% lượng máu người đó vừa mất** trong khoảng đó, ít nhất 7% máu tối đa. Không cứu được nếu đã chết |
| 📯 **Tù Và Dẫn Lối** *(kích hoạt, hồi 40s)* | 2600 | Tướng hỗ trợ | +300 máu, +20 tăng tốc chiêu | Mình và đồng đội trong 6 đv: xóa làm chậm và trói, +35% tốc chạy 2s, khiên 60 +10/cấp +6% máu tối đa trong 2.5s |

## E2. Luật xử lý từng món
1. **Nỏ Tẩm Độc:** đếm đòn thường trúng **cùng một địch**, không để cách quá 3s. Từ đòn thứ 4 mức giảm là 55%, giữ tới khi quá 3s không trúng thêm. Mua thì nhận SMVL nếu tướng gây vật lý, SMPT nếu gây phép.
2. **Răng Hút Mạch:** địch được hồi 100, bị chặn 40 → bạn hồi 30% × 40 = 12. Chỉ khi hiệu ứng do **chính bạn** gắn và mức của bạn đang là mức cao nhất.
3. **Đèn Dịch Hạch:** lây sang địch trong 3 đv quanh người trúng, bản lây không lây tiếp. Địch hồi được 100 máu thật → nhận 25 sát thương phép. Hồi dư không tính. Hồi nhỏ liên tục: gộp lại, gây sát thương mỗi 0.5s.
4. **Giáp Ôn Dịch:** vòng 4 đv quanh người mang, xét mỗi 0.5s, ra khỏi vòng thì hết sau 1s. Địch thấy vòng mờ màu lục.
5. **Búa Nghiền Giáp:** đòn thường và chiêu vật lý đều cộng tầng; một chiêu nhiều nhịp cộng tối đa 1 tầng mỗi 0.5s. Không mang cùng Rìu Đồ Tể.
6. **Quyền Trượng Xé Màn:** −10% là 10% của giáp và kháng phép hiện có, không cộng tầng, trúng thêm thì làm mới 4s.
7. **Chuông Ban Mai:** phần cộng 3% chỉ áp vào **chiêu**, không áp vào hồi từ trang bị, hút máu, hồi theo giây.
8. **Vương Miện Tràn Đầy:** chỉ tính hồi dư do chiêu của người mang. Với Olivia: khiên này và khiên Ân Huệ Tràn không cộng nhau, lấy cái lớn hơn.
9. **Áo Choàng Hộ Giới:** hết khiên là mất giáp cộng thêm. Nhiều khiên cùng lúc không cộng dồn.
10. **Gương Trả Lễ:** tích trong một con số hiện cạnh thanh máu. Không tính hồi và khiên từ trang bị. Xả vào tướng trúng đầu tiên, về 0, rồi 6s sau mới xả được lần nữa; trong 6s đó vẫn tích.
11. **Đồng Hồ Ân Huệ:** lúc bấm bắt đầu cộng dồn máu thật bị mất (không tính phần khiên đỡ). Sau 2.5s hồi `lớn hơn của: 45% số đó, hoặc 7% máu tối đa`. Người đó chết trong lúc chờ: mất tác dụng.
12. **Tù Và Dẫn Lối:** không xóa được choáng, hất tung, câm lặng. Người dùng đang bị choáng thì không bấm được; đang bị trói thì bấm được.

## E3. Không mang chung
| Nhóm | Món | Luật |
|---|---|---|
| Kích hoạt | Đồng Hồ Ân Huệ, Tù Và Dẫn Lối và mọi món kích hoạt khác | Chỉ 1 món |
| Giảm giáp theo tầng | Búa Nghiền Giáp, Rìu Đồ Tể | Chỉ 1 món |

## E4. AI mua khi nào
| Tình huống | Mua |
|---|---|
| Địch hồi nhiều: Olivia, Lan, Regina, Ariston, Dracula, Rinne, Boran | Từ **món thứ 2**, một món giảm hồi máu đúng vai. Võ Đài: cả đội một món là đủ |
| Địch nhiều khiên: Justus, Lyra, Aria, Regina, Lan, Yuki | Búa Nghiền Giáp hoặc Quyền Trượng Xé Màn |
| Tướng hỗ trợ, theo thứ tự | Chuông Ban Mai → Chén Thánh → Gương Trả Lễ *(1v1)* hoặc Lư Hương Nhiệt Huyết *(2v2)* → Áo Choàng Hộ Giới; món kích hoạt là Đồng Hồ Ân Huệ |
| Bấm Đồng Hồ Ân Huệ | Ngay khi chuỗi lớn của địch bắt đầu trúng và người được chọn còn trên 40% máu |
| Bấm Tù Và Dẫn Lối | Bị trói hoặc chậm, cần đuổi, cần rút, hoặc né vùng lớn |

---

# PHẦN F — BÀI THỬ
**Hồi máu và khiên**
1. Olivia S2 cấp 3, 200 SMPT, lên bạn 3000 máu đang đầy: khiên đúng 480.
2. Người có 3000 máu tối đa nhận nhiều khiên liên tiếp: tổng không quá 1500.
3. Dính giảm hồi máu 40% và 55% cùng lúc: hồi được 45%.
4. Dính Phá Khiên 35%, nhận khiên 400: còn 260. Đang có khiên 400, trúng đòn 200: khiên mất 270.
5. Từ giây 75: hồi 100 chỉ còn 40, khiên 100 chỉ còn 40.

**Tướng**
6. Olivia trói địch bằng S1 khi mình mất máu: Olivia có hồi. Đầy máu: phần hồi đó thành khiên 3s.
7. Khan S1 vào địch cách 2 đv: nhát chém 100% + kiếm khí 40%, Nộ +8. Địch cách 6 đv: chỉ kiếm khí 100%, Nộ +8.
8. Harika bấm S1, 0.4s sau bấm P: vùng đỏ dời và xoay, nhát chém vẫn ra đúng giây thứ 1. Bấm P ở giây 0.8: bị từ chối.
9. Hakari đánh liên tục từ 0 Nhịp: tới 10 thì mỗi đòn 2 nhát, tới 20 thì 3 nhát. Ngừng 2s: về 0.
10. Yuki S2 về phía vực: dừng ở mép. Địch đứng trên Đường Băng bị Trụ Băng đẩy 2 đv: đi 3 đv.
11. Yuki S4 cấp 3, tụ đầy, trúng tâm, địch 5 Tên Băng, 300 SMPT: (1000 + 510) × 1.3 = 1963 trước kháng phép.
12. Sniper tàng hình cạnh tường, bấm S1: hiện ra ngay lúc ngắm; 6s sau mới tàng hình lại.
13. Người trong bụi, địch đứng sát ngoài bụi: không thấy. Địch bước vào: thấy.
14. Luca S4 cấp 3: cải trang đủ 24s. Dùng hết S1–S3 mượn, bấm P, dùng S1–S3 của Luca, bấm P lại: chiêu mượn đã hồi thêm đúng thời gian trôi qua.
15. Alice trong hộp, chỉ có vùng lửa chạm vào: không kích hộp. Địch bắn một đòn thường: địch vào hộp, choáng 1s.
16. Alice 35% máu, có địch trong 6 đv, bấm S4: ra Thoát Hiểm.
17. Chrono & Neo bấm S4 khi cầm Chrono: không có Ảnh Chiếu, cuối chiêu đẩy 3 đv. Khi cầm Neo: có Ảnh Chiếu, bấm lại S4 đổi chỗ, cuối chiêu lướt 3 đv.
18. Chrono bấm Liên Xạ với 7 viên, 1 địch chạy ra 15 đv không có vật chắn: trúng đủ 7 viên. Địch nấp sau cột: không trúng.
19. Lôi Minh ném hết 5 thương: S1 giữ, S3, S4 mờ; S2 chỉ lướt; S1 chạm và P vẫn dùng được.
20. Ba thương cắm thẳng hàng sau lưng địch, bấm P: địch nhận 100% + 50% + 50%, trên người có lại đủ 3 cây.

**Trận đấu**
21. Olivia đấu Hakari, không ai mua đồ khắc chế: hiệp phải xong trước giây 75.
22. AI cầm mỗi tướng ở trên phải dùng được đủ mọi chiêu của tướng đó trong 5 trận liên tiếp.
23. Cho Hakari, Yuki, Lôi Minh đấu mỗi người 50 trận với các tướng khác rồi báo tỉ lệ thắng.
