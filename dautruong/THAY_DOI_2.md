# THAY ĐỔI LẦN 2

> Chỉ ghi **những gì thay đổi**. Chiêu, nhánh nào không nhắc ở đây thì xem file `DOT` của tướng đó. Các file `DOT` gửi kèm đã có số mới, kèm hoạt ảnh và cách AI chơi đã sửa.
> `80→220` là cấp chiêu 1 tới 5, tăng đều. `300/450/600` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng. Khiên = giáp ảo. NT = nội tại, P = chiêu phụ.
> Mọi con số là khởi điểm, chưa đấu thử.

| Phần | Nội dung |
|---|---|
| A | Luật mới cho mọi chiêu cuối |
| B | 15 tướng đổi lớn, giải thích đủ |
| C | Chiêu cuối mới của các tướng còn lại |
| D | Bài thử |

---

# A. CHIÊU CUỐI PHẢI LẬT ĐƯỢC KÈO
Càng khó trúng càng mạnh, càng đánh đổi càng mạnh.

| Kiểu | Là gì |
|---|---|
| **Chắc trúng** | Khóa mục tiêu, địch khó né. Sát thương lớn vừa |
| **Phải ngắm** | Báo trước 0.5–0.8s, né được. Sát thương lớn |
| **Rất khó trúng** | Báo từ 0.9s, đường hẹp hoặc phải tụ. Sát thương cực lớn |
| **Đánh đổi** | Mất máu, đứng yên, suy yếu hoặc tự nhốt mình. Mạnh ngang kiểu trên |
| **Cứu mạng** | Hồi rất nhiều máu hoặc hồi sinh |
| **Cường hóa** | Đổi dạng hoặc tăng sức vài giây |
| **Lật kèo** | Càng đang thua càng có lợi |

- **Trần an toàn:** một lần dùng chiêu cuối (kể cả mọi nhát, mọi quả của nó) không lấy quá **65% máu tối đa** của một tướng. Kết liễu và lá Thần Chết của Joker không tính vào trần này. Kiểu cường hóa chỉ tính phần sát thương của chính chiêu, không tính đánh thường trong lúc đó.
- **Kết liễu** ở chiêu cuối tối đa 20% máu.
- Rớt vực vẫn là chết, dù đang dùng chiêu cuối nào.

---

# B. 15 TƯỚNG ĐỔI LỚN

## 1. DEATH
*Địch thấp máu thì hồi máu kém. S4 mới.* Đầy đủ: `DOT_2.md`.

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Lưỡi Hái** | — | Đánh thường quét cung. Trúng bằng lưỡi (nửa ngoài tầm): +15% sát thương, hồi 8 +2/cấp +0.6% máu tối đa. **Héo Hồn:** đòn thường và chiêu trúng địch dưới 50% máu thì giảm 30% hồi máu của nó trong 3s; dưới 30% máu thì giảm 50%. **Đòn Phép:** mỗi đòn thường thêm 12 +2/cấp +20% SMPT. Trúng bằng lưỡi liềm: ×1.3 |
| S4 | **Giờ Đã Điểm** | 90/75/60 · 100 | Báo 0.6s, móc trúng địch trong 6 đv thì **giật hồn nó ra khỏi xác**, 6s. Hết giờ, Death bổ nhát **Gặt**: 350/525/700 +120% SMPT, cộng 30% sát thương đã gây lên xác và hồn trong 6s đó; địch còn dưới 12/16/20% máu thì bị **kết liễu**. Luật bên dưới |

**Luật Giờ Đã Điểm**
- **Hồn** đứng yên, cách xác 3 đv về phía Death, không bị đẩy. Đánh trúng hồn thì xác nhận 60% sát thương đó. Một chiêu trúng cả hai thì chỉ tính lên xác và cộng thêm 30%.
- **Địch thoát bằng cách** đứng chạm vào hồn mình đủ 0.8s: hồn nhập lại, chiêu kết thúc, không có nhát Gặt. Muốn vậy phải đi về phía Death.
- **Cái giá:** nhát Gặt trúng mà địch vẫn trên 50% máu thì Death mất 12% máu tối đa (không tự chết).
- Gặt mà hạ gục: Death hồi 25% máu tối đa, S4 hoàn 40% hồi chiêu. Nhát Gặt chém tới xác ở bất cứ đâu trong 10 đv; xa hơn thì hụt.

**Nhánh sửa theo**
- **Cấp 9** · **Hồn Mỏng:** đánh trúng hồn truyền 85% sát thương thay vì 60%

---

## 2. ALICE
*Ảo ảnh biết dùng S1 và S2. Mọi ảo ảnh chết đều nổ và làm chậm. S4 mạnh hơn.* Đầy đủ: `DOT_5.md`.

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Náo Nhiệt** | — | Thanh 0–100. Đòn thường trúng +6 Náo Nhiệt, ảo ảnh bị phá +25. **Pháo Giấy:** ảo ảnh chết vì **bất cứ lý do gì** (bị phá, hết giờ, bị thay) thì nổ 1.8 đv: 40 +8/cấp +25% SMPT, chậm 35% 1.5s. **Bắt Chước:** mỗi 3s một ảo ảnh tự dùng **S1 hoặc S2 bản thường** lên địch trong tầm, 15% sát thương, không có thưởng Náo Nhiệt. **Đòn Phép:** mỗi đòn thường thêm 8 +1/cấp +12% SMPT. Đánh từ sau lưng: ×2.5 |

**Luật ảo ảnh của Alice**
- Ảo ảnh dùng S2 thì lướt thật tới địch, nên không phân biệt được bằng cách nhìn ai đứng yên. Chiêu bắt chước không choáng, không tàng hình.
- Một địch nhận tối đa **3** chiêu bắt chước mỗi giây. Nhiều vụ nổ cùng trúng trong 1s: vụ thứ hai trở đi 40%. Chậm không cộng dồn.
- Trong Vạn Biến, ảo ảnh vẫn làm theo Alice với 30% và vẫn tự bắt chước như trên.

**Nhánh sửa theo**
- **Cấp 9** · **Chân Thực:** ảo ảnh đánh thường 30% sát thương, chiêu bắt chước 25%

---

## 3. MIRAGE
*S4 tạo một Mirage thứ hai tự chiến đấu.* Đầy đủ: `DOT_5.md`.

| Ô | Chiêu | Hồi · Náo Nhiệt | Tác dụng |
|---|---|---|---|
| S4 | **Phân Thân Hoàn Hảo** | 110/95/80 · 50 | Tạo một Mirage thứ hai **tự chiến đấu độc lập** trong 10/12/14s, **85% hiệu quả**, dùng được đánh thường, S1, S2, S3 với hồi chiêu riêng, không tốn Náo Nhiệt. Máu 60/70/80% máu tối đa của Mirage. Bấm lại (mỗi 3s): đổi chỗ với nó. Luật bên dưới |

**Luật Phân Thân Hoàn Hảo**
- 85% tính cho sát thương, choáng và quãng đẩy; Đòn Phép và Ảo Ấn cũng 85%. Nó có AI đầy đủ của Mirage, tự đặt hộp và đổi chỗ. Mới hiện ra: mọi chiêu của nó sẵn sàng.
- **Hai người chung một mưu:** phân thân ưu tiên đứng phía bên kia địch. Dao của người này đổi chỗ được vào **hộp của người kia**.
- Vừa bị choáng bởi một người thì choáng của người kia trong 2s chỉ còn nửa thời gian.
- Phân thân nhận thêm 15% sát thương. Mirage gục thì nó vỡ. Hiệu ứng trang bị khi đánh trúng tính 50%, trang bị kích hoạt và phép bổ trợ thì nó không dùng.

**Nhánh sửa theo**
- **Cấp 12** · **Song Phân Thân:** S4 tạo 2, mỗi con 50% hiệu quả

---

## 4. DAHLIA
*Rối mới, rối bản thân, chiêu phụ mới, rối chết để lại vùng độc, S4 kết liễu.* Đầy đủ: `DOT_5.md`.

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Phấn Đen** | — | Đòn và chiêu gắn 1 tầng Độc (tối đa 5, 5s): mỗi tầng 4 +0.8/cấp +2% SMPT mỗi giây. **Đủ 5 tầng: Câm Lặng 1s** (mỗi mục tiêu 8s). **Xác Rối:** rối nào của Dahlia chết, dù bị phá, hết giờ hay tự nổ, đều nổ 1.8 đv: 40 +8/cấp +25% SMPT và để lại **vùng độc** 1.8 đv 3s, mỗi giây 1 tầng, chậm 15%. **Đòn Phép:** mỗi đòn thường thêm 8 +1/cấp +12% SMPT. Địch đang câm lặng: ×2 |
| S2 | **Đoạt Rối** | 14→10 · 50 | Chọn một **ảo ảnh, lính, ụ, thú** của địch trong 7 đv: cướp thành **Rối Đen** 8s, giữ chỉ số của nó. Vật lớn như T-Zero tự hành, Oktava, phân thân S4 của Mirage: chỉ 3s, rồi trở lại chủ cũ. **Chọn tướng địch:** kéo ra một rối mang hình nó, 8s, có **10% mọi chỉ số** của nó. Tối đa 2 Rối Đen |
| S3 | **Bước Màn Nhung** | 13→10 · 50 | Lướt 4 đv, để lại **Rối Bản Thân** ở chỗ cũ 5s, Dahlia tàng hình 0.5s. **Bấm lại:** đổi vị trí với rối. Đòn kế +60→140 +30% SMPT và 2 tầng |
| S4 | **Hạ Màn** | 90/75/60 · 100 | Rèm đen quanh địch trong 7 đv, sau 0.6s: 400/600/800 +125% SMPT, câm lặng 1/1.1/1.2s; mọi rối lao vào nổ, mỗi con thêm 15%, tối đa 4 con. Sau đó địch còn **dưới 15% máu bị kết liễu**. Kết liễu được thì S1, S2, S3, P hồi ngay |
| P | **Rối Truy Vết** | 14 | Thả **2 Rối Bản Thân** chạy thẳng về trước, thấy địch trong 5 đv thì lao vào, tối đa 3.5s. Chạm địch là nổ như Xác Rối |

**Luật rối**
- **Rối Đen từ tướng** biết **giữ khoảng cách**: đứng cách địch 3–4.5 đv, lùi khi địch tới gần, đánh thường tầm 5 đv. Đòn của nó gắn 1 tầng Độc mỗi 2s.
- **Rối Bản Thân** giống hệt Dahlia, **không theo luật "ảo ảnh có bóng nhạt hơn"**: cùng máu hiển thị, cùng bóng chân, dáng chạy và cả động tác giả vung quạt. Dấu duy nhất: **không có cánh hoa rơi sau bước chân**. Máu thật 1, chạm đòn nào cũng vỡ. AI bị lừa: Dễ 85%, Vừa 65%, Khó 35%.
- **Mẹo của S3:** tàng hình 0.5s che khoảnh khắc đổi chỗ. Bấm lại trong 0.5s đó thì không có hiệu ứng gì để địch thấy: địch tưởng Dahlia đã lướt đi, thật ra Dahlia đang đứng ở chỗ cũ. Đổi chỗ không làm lộ tàng hình.
- Đổi chỗ không được khi rối đã vỡ. Đổi về chỗ đã sập thành vực: ra mép an toàn gần nhất.
- Một địch chỉ nhận 1 tầng mỗi giây từ mọi vùng độc. Nhiều Xác Rối cùng trúng trong 1s: vụ thứ hai trở đi 50%.

**Nhánh sửa theo**
- **Cấp 6** · **Truy Vết Đông:** P thả 3 rối
- **Cấp 9** · **Màn Kịch Dài:** Rối Bản Thân của S3 đổi chỗ được 2 lần
- **Cấp 12** · **Chủ Rạp:** Rối từ tướng có 18% chỉ số, tối đa 3 Rối Đen

---

## 5. JOKER
*S4 thành ván bài năm kết quả.* Đầy đủ: `DOT_5.md`.

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| S4 | **Ván Cờ Đổi Chiều** | 90/75/60 · 100 | Tung hộp bài lên trời, 0.5s sau lật **một trong năm lá** lên địch trong 7 đv. Bảng bên dưới |

#### S4 — Ván Cờ Đổi Chiều: năm lá
| Tỉ lệ | Lá | Tác dụng |
|---|---|---|
| **45%** | 🌟 **Toàn Năng** | Mọi chất cùng lúc: 420/630/840 +130% SMPT, trói 1s, nổ lan 2.5 đv một nửa sát thương, Joker hồi 10/13/16% máu tối đa |
| **30%** | 💣 **Đại Bác Bài** | Đường 10 đv rộng 2 theo hướng ngắm: 550/800/1050 +160% SMPT, **đẩy 3 đv**. Bước ngang né được |
| **20%** | ♻️ **Tráo Sinh Mệnh** | Đổi **% máu** với địch, mỗi bên thay đổi tối đa 30 điểm %. Joker đang cao máu hơn thì lá này tự đổi thành Toàn Năng |
| **4.8%** | 😱 **Cơn Ác Mộng** | Choáng 2.5s, kẻ trong 3 đv quanh nó 1.5s, và 300/450/600 +90% SMPT |
| **0.2%** | 💀 **Thần Chết Bịp Bợm** | **Kết liễu ngay**, bất kể máu và khiên. Món đồ và chiêu cứu mạng vẫn cứu được |

- Lá lật ra giữa sân trong 0.4s cho cả hai cùng thấy, rồi mới có tác dụng. Địch lướt ra ngoài 9 đv trong lúc đó thì thoát, trừ Tráo Sinh Mệnh và Thần Chết.
- Tráo Sinh Mệnh không giết ai và không tính là hồi máu, nên giảm hồi máu không ảnh hưởng.

**Nhánh sửa theo**
- **Cấp 12** · **Sinh Tử:** dưới 35% máu, S4 có **25%** ra Cơn Ác Mộng và **1%** ra Thần Chết, lấy bớt từ Toàn Năng

---

## 6. DIỆP THANH PHONG
*Nội Năng thay mana, hồi chiêu ngắn để nối gió, S1 Nghịch cưỡi lốc, S4 khác nhau theo gió.* Đầy đủ: `DOT_6.md`.

**Thước Gió 0–100**, bắt đầu 50. Dưới 35 là **Thuận** (thủ, kiểm soát); 35–65 là **Bão Hòa** (ru ngủ); trên 65 là **Nghịch** (đánh gần, đau). Chiêu dùng theo gió **lúc bấm**, sau đó gió mới đổi.

**Nội Năng 100**, không dùng mana. Tự hồi 6/giây, đòn thường trúng +4.

| Bấm chiêu | Tốn |
|---|---|
| Giá gốc S1 / S2 / S3 | 18 / 20 / 24 |
| **Khác** chiêu vừa dùng, cùng gió | ×0.7 |
| **Lặp lại** đúng chiêu vừa dùng, cùng gió | ×1.6, lần nữa ×2.5, rồi ×3.5 |
| Gió vừa đổi | Về giá gốc, và **hồi 30 Nội Năng** nếu 4s qua chưa vào gió đó; nếu vừa rời nó thì chỉ hồi 8 |

Thiếu Nội Năng thì không bấm được. Vì vậy cách đánh đúng là **đi qua cả ba gió** và xen kẽ chiêu; đứng một gió bấm mãi một chiêu là cạn.

| Ô | Hồi | 🌿 Thuận | 🌫 Bão Hòa | 🌪 Nghịch |
|---|---|---|---|---|
| NT | — | +12% tốc chạy; mỗi 12s chặn 1 đòn thường. **Đòn Phép:** 6 +1/cấp +12% SMPT | Đòn trúng gắn Gió Mê, 4 tầng ngủ 0.9s (mỗi 10s). **Đòn Phép:** 6 +1/cấp +12% SMPT | Tầm đánh còn 2.5 đv, +15% sát thương; **địch trong 2.5 đv thì +30%**. **Đòn Phép:** 12 +2/cấp +28% SMPT |
| S1 **Toàn Phong Quy** *(gió −18)* | 3.5→2.5 | Lốc 7 đv, cuối đường giữ chân 0.6s (mỗi địch 5s) | Lốc nhanh, hất tung 0.4s (mỗi địch 5s) | **Cưỡi Lốc**, xem luật dưới |
| | | 40→110 +32% SMPT | như bên | 50→140 +42% SMPT |
| S2 **Bát Diện Phong Trận** *(gió +18)* | 4.5→3.5 | **Đẩy 2 đv** (mỗi địch 4s), màn gió chặn đạn 1.2s | **Đẩy 1 đv**, chậm 40% | Hiện sau lưng địch trong 5 đv, đâm ×1.3 |
| | | 40→115 +32% SMPT, quanh 3 đv | như bên | như bên |
| S3 **Mê Tung** *(gió không đổi)* | 7→5 | Vùng 3.5 đv 2.5s, chậm 35%, địch trong vùng giảm tầm nhìn | Lướt 4 đv, tàng hình 0.8s | Lướt 5 đv, sét gió 55→150 +42% SMPT |
| S4 **Tam Phong Quy Nhất** | 100/85/70 | **Phong Thành** | **Gió Đưa Giấc** | **Cuồng Phong Thập Trảm** |
| P **Nghịch Chuyển** | 9 | Nhảy sang Nghịch, lướt tới 3 đv | Xóa khống chế, **đẩy 1.5 đv** | Về Thuận, lướt lùi 3 đv, khiên 80 +12/cấp +5% máu tối đa |

#### S1 Nghịch — Cưỡi Lốc
1. Một cơn lốc lao thẳng 7 đv trong 0.7s, Thanh Phong **bay theo trong lốc**: giảm 35% sát thương nhận, đi xuyên địch và gây sát thương dọc đường. Để yên thì đi hết đường, thường là ra sau lưng địch.
2. **Bấm lại:** nhảy xuống ngay tại đó. Lốc **bay tiếp phần đường còn lại** thêm 3.5 đv; chạm địch đầu tiên thì **cuốn nó theo** tới cuối đường, tối đa 3.5 đv, tính là **đẩy**.
3. Tới mép vực hoặc tường: Thanh Phong tự rơi ra ở chỗ an toàn. Lốc không người vẫn bay qua mép, nên cuốn được địch xuống vực.
4. Bấm lại không tốn Nội Năng. Mỗi lốc gây sát thương mỗi địch một lần.

#### S4 — Tam Phong Quy Nhất: mỗi gió một chiêu
| Gió | Chiêu | Tác dụng |
|---|---|---|
| 🌿 Thuận | **Phong Thành** *(sống sót)* | 5s, vòm gió 4.5 đv **đi theo** Thanh Phong: nuốt mọi đạn từ ngoài vào, hồi 5/6/7% máu tối đa mỗi giây, địch trong vòm chậm 35%. Hết giờ hoặc bấm lại: vòm nổ, 200/300/400 +70% SMPT, **đẩy 3.5 đv** |
| 🌫 Bão Hòa | **Gió Đưa Giấc** *(giăng bẫy)* | Vùng 5 đv trong 7 đv, 5s, chậm 40%, tổng 300/450/600 +90% SMPT. Ở trong đủ 1.5s thì **ngủ 1.8s**; đòn đánh thức thêm 60/80/100% sát thương |
| 🌪 Nghịch | **Cuồng Phong Thập Trảm** *(dứt điểm)* | Lao thẳng 6 đv. **Phải trúng** cú lao: hóa thành bão, không thể bị chọn 1.6s, chém 10 nhát tổng 550/825/1100 +165% SMPT, nhát cuối **đẩy 3 đv**. Trượt: chỉ mất nửa hồi chiêu, đứng khựng 0.5s |

Dùng xong: Thước Gió về 50, Nội Năng đầy.

**Nhánh sửa theo**
- **Cấp 9** · **Vô Hạn:** S1 Nghịch trúng hồi ngay và hoàn Nội Năng (mỗi 6s)
- **Cấp 9** · **Hơi Thở:** P hồi 6% máu và 30 Nội Năng
- **Cấp 12** · **Lời Ru:** mọi giấc ngủ dài thêm 0.5s
- **Cấp 12** · **Tuyệt Ảnh:** khóa gió ở Nghịch; chiêu tốn ít hơn 40% và tính như gió vừa đổi mỗi 5s
- **Cấp 12** · **Long Quyển:** S4 ở mọi gió mở đầu bằng vòi rồng 2.5 đv, hất tung 0.8s

---

## 7. BẠCH DIỆP
*Đánh trúng thì hồi mana. S4 có ba thế.* Đầy đủ: `DOT_6.md`.

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Vạn Kiếm** | — | Mỗi 4 đòn thường trúng hoặc mỗi chiêu trúng: +1 Kiếm (tối đa 20 trong hiệp). Mỗi Kiếm +1.5% sát thương phép. Ngoài giao tranh 5s mất 1 mỗi giây. **Hồi Lưu:** đòn thường trúng hồi **12 mana**; mỗi thanh kiếm ném ra trúng địch hồi **5 mana**, tối đa 20 mỗi lần bấm. **Đòn Phép:** Đòn kế sau chiêu (mỗi 2s): 25 +5/cấp +40% SMPT |
| S4 | **Thiên Kiếm Trận** | 100/85/70 · 100 | **Ba thế.** Bấm nhanh: tự chọn thế hợp nhất. Giữ 0.3s: hiện ba biểu tượng, vuốt tới thế muốn dùng. Bảng bên dưới |

#### S4 — Thiên Kiếm Trận: ba thế
| Thế | Tự chọn khi | Tác dụng |
|---|---|---|
| ✡ **Lục Tinh Kiếm Trận** | Từ 12 Kiếm hoặc từ 2 địch | Báo 0.8s, vùng 5 đv trong 7 đv: mọi Kiếm rơi, 420/630/840 +130% SMPT, **+2.5% mỗi Kiếm**, choáng 1s. Trận còn 6s: Bạch Diệp đứng trong thì chiêu rẻ hơn 30% mana, giảm 25% sát thương nhận, +20% SMPT. **Mất nửa số Kiếm** |
| 🔒 **Phong Ấn Kiếm Vực** | Một địch trong 6 đv | Báo 0.5s, giam **cả hai** trong kiếm giới 4 đv, 4s, không ai ra được. Mỗi 0.5s hai kiếm đâm xuống chỗ địch đang đứng sau 0.35s báo: mỗi kiếm 40/60/80 +13% SMPT. Bạch Diệp hồi 35 mana mỗi giây, mỗi nhịp trúng +1 Kiếm. **Đánh đổi:** nhốt chính mình với địch |
| 🕊 **Thiên Vũ Thăng Hoa** | Dưới 40% mana | Ngay lập tức +10 Kiếm, hồi 40% mana. 8s: +70% tốc đánh, mỗi đòn bắn thêm 2 tia kiếm, mỗi tia 18/28/38 +14% SMPT, sát thương lên khiên +30% |

---

## 8. JUSTUS
*Đánh trúng thì hồi Đức Tin. S3 thành tia chiếu liên tục. S4 mạnh hơn.* Đầy đủ: `DOT_6.md`.

| Ô | Chiêu | Hồi · Đức Tin | Tác dụng |
|---|---|---|---|
| NT | **Ý Chí Kiên Định** | 25 | Đức Tin tự hồi 4/giây. **Chứng Nghiệm:** đòn thường trúng +5, S1 trúng +15, S4 mỗi giây có địch trong trận +4. Chặn chiêu đầu tiên trúng mình, rồi chậm 35% quanh 3.5 đv 1.5s. **Đòn Phép:** mỗi đòn thường thêm 6 +1/cấp +12% SMPT. Địch đứng trong S4: ×1.5 |
| S1 | **Kiếm Trừng Phạt** | 8→6 · 20 | Đánh dấu địch trong 7 đv, 0.5s sau kiếm rơi 1.5 đv: 75→215 +55% SMPT, choáng 0.6s. **Trúng: +15 Đức Tin** |
| S3 | **Hơi Thở Thánh Quang** | 5→3 · 12/giây | **Giữ để chiếu**, tối đa 4s. Tia sáng 8 đv dừng ở địch đầu tiên, vẫn đi được, chậm 20%. Mỗi 0.25s: 7→18 +5% SMPT. **Chiếu liền một địch đủ mỗi 1s: nổ** 30→90 +25% SMPT +1.5% máu tối đa của nó. Luật bên dưới |
| S4 | **Trận Địa Thanh Tẩy** | 100/85/70 · 40 | Pháp trận 5 đv 6s: mỗi giây 60/90/120 +18% SMPT, −20% kháng phép; mỗi 1.5s Justus và đồng minh nhận khiên 8% máu tối đa. **Trong trận S3 không tốn Đức Tin và không giới hạn 4s.** Giây cuối, đại kiếm rơi giữa trận 2.5 đv, báo 0.8s: 350/500/650 +90% SMPT |

**Luật Hơi Thở Thánh Quang**
- Tia đuổi theo hướng ngắm, xoay tối đa 120° mỗi giây, nên địch chạy vòng thật nhanh thì tuột được. Tuột quá 0.25s thì đếm lại từ đầu.
- Kẻ đứng trong 1.5 đv quanh mục tiêu nhận 40% sát thương thường, không nhận vụ nổ.
- Buông tay, hết Đức Tin, bị choáng, câm lặng hoặc hất tung thì tia tắt. Hồi chiêu đếm từ lúc tắt; chiếu dưới 1s thì hồi còn nửa.
- Trong lúc chiếu không đánh thường được, nhưng dùng S1, S2, S4 được mà tia không tắt. Cột và tường chặn tia.

**Nhánh sửa theo**
- **Cấp 6** · **Xuyên Thấu:** S3 bỏ qua 25% kháng phép, vụ nổ mỗi giây còn 0.8s

---

## 9. VICTORIA
*Ba lính, hào quang theo thế, vùng quân lệnh, S4 lính thép và tên lửa.* Đầy đủ: `DOT_7.md`.

**Lính Tinh Nhuệ (3 người):** máu 240 +30/cấp, đánh 10 +1.6/cấp +10% SMVL mỗi giây, luôn đánh cùng mục tiêu với Victoria; gục thì 14s sau trở lại. Vào hiệp ở thế **Cờ**. Lính cầm vũ khí theo thế: kiếm, súng trường, súng lục.

| Ô | Hồi · Mana | 🚩 Cờ *(cận chiến)* | 🔥 AR *(tầm trung)* | 🔫 Lục *(tầm xa)* |
|---|---|---|---|---|
| NT | — | **Hào quang 6 đv** cho Victoria, lính, đồng minh: +12% tốc chạy, khống chế ngắn đi 25%. Lính +25% tốc chạy | **Hào quang:** +10% sát thương. Lính bắn xa 5 đv | **Hào quang:** +12 +1/cấp giáp và kháng phép. Victoria tầm 5 đv |
| S1 | 6→4 · 40 | **Quét Cờ:** vành 1.5–3.5 đv: 65→185 +55% SMVL, chậm 30% | **Loạt AR:** 5 viên nón 5.5 đv, tổng 75→210 +65% SMVL | **Phát Chỉ Huy:** 1 phát 7 đv: 80→220 +70% SMVL |
| S2 | 12→9 · 50 | **Cắm Cờ** trong 6 đv: 50→150 +40% SMVL, choáng 0.7s, **đẩy 1.5 đv**. Để lại **Vùng Đất Quân Lệnh** 3 đv 5s: phe mình trong đó +15% tốc đánh | **Lựu Đạn:** 6 đv, nổ 2 đv, 70→190 +50% SMVL, **đẩy 2 đv** | **Bọc Lót:** lướt 3 đv, khiên 60→180 +6% máu tối đa |
| S3 | 14→10 · 60 | **Xung Phong:** lính lao 7 đv, mỗi lính 40→110 +15% SMVL; choáng 0.4s mỗi lính, tổng tối đa 1s | **Bão Lửa:** 3 đv trong 3s, tổng 100→280 +70% SMVL | **Pháo Điện Từ:** rơi sau 1.5s, 3 đv: 130→360 +95% SMVL, choáng 0.9s |
| S4 | 100/85/70 · 100 | **Mệnh Lệnh Tuyệt Đối:** hồi sinh và hồi đầy toàn bộ lính; 8s lính hóa **Thiết Binh**: gấp đôi máu và sát thương, không bị khống chế. Mỗi 1.6s **tên lửa** rơi xuống địch thấp máu nhất trong 12 đv, báo 0.5s, 1.5 đv: 110/160/210 +45% SMVL, tổng 5 quả | như bên | như bên |
| P | 4 | **Chuyển Đổi Quân Lệnh** Cờ → AR → Lục → Cờ. **Sang Cờ:** pháo hiệu nổ 2 đv quanh mình, 30 +6/cấp, chậm 30% 1s, lính +20% tốc chạy 1.5s | **Sang AR:** ném chớp sáng, mù 0.8s trong 3 đv phía trước | **Sang Lục:** lướt 2.5 đv, khiên 40 +8/cấp +3% máu tối đa 2s |

**Luật lính**
- Đổi thế thì lính đổi vũ khí ngay, không mất máu. Lính đứng trước Victoria ở thế Cờ, hai bên ở AR, phía sau ở Lục.
- Lính chặn được đạn thường. Lính bị đẩy xuống vực thì mất, tính như gục.
- Mục tiêu đang bị choáng thì mọi lính dồn vào nó trong 1s, +20% sát thương.
- Solo: hào quang tính cho Victoria và lính.

**Nhánh sửa theo**
- **Cấp 9** · **Quân Đội Thép:** thêm 1 lính (4 người)
- **Cấp 12** · **Bậc Thầy:** lính +50% sát thương, hồi sinh sau 9s; Victoria −25% sát thương

---

## 10. GALO
*Dạng người chống hồi máu. Dạng thú hút máu mạnh, càng thấp càng nhiều. S4 mạnh hơn.* Đầy đủ: `DOT_7.md`.

| Ô | 🧪 Dạng Người *(chiêu tốn máu hiện tại)* | 🐺 Dạng Thú *(không tốn gì)* |
|---|---|---|
| NT | Đòn trúng gắn **Tiêu Xương** (tối đa 6, 5s): mỗi tầng −3% giáp và kháng phép, 3 +0.6/cấp mỗi giây, và **−8% hồi máu**, tối đa −48%. **Đòn Phép:** 8 +1.5/cấp +12% SMPT | Cận chiến, +15 giáp và kháng phép, +8% tốc chạy. **Khát Tủy:** hút máu từ mọi sát thương 12%, **thêm 0.4% cho mỗi 1% máu đã mất**, tối đa 45%. **Đòn Phép:** 14 +2.5/cấp +25% SMPT |
| S4 | **Đại Dịch** (100/85/70): Galo **tự đập vỡ mọi bình**, mất 10% máu hiện tại; sương 4.5 đv 5s, vào là đủ 6 tầng, tổng 420/630/840 +130% SMPT, hồi máu của địch −60% | **Thợ Săn Tối Thượng** (chung hồi): 8s +35% tốc chạy, Khát Tủy gấp rưỡi (tối đa 60%), S2 +40% sát thương và **kết liễu** kẻ dưới 8/11/14% máu; S2 trúng thì hồi còn 2s |

**Hút máu của dạng thú** tính trên sát thương thật gây ra, kể cả Đòn Phép. Đánh ảo ảnh, lính, vật triệu hồi chỉ hồi một phần ba. Vẫn chịu giảm hồi máu và luật giây 75. Còn 10% máu thì hút 45%: đây là lúc lật kèo, nên ở dạng thú **càng sắp chết càng phải cắn**.

---

## 11. MIRA *(dạng ⭐, S4, W4)*
*Dạng ⭐ làm lại: Mira dựng lại thế giới bằng những khu vườn ánh sáng. S4 và W4 mạnh hơn.* Đầy đủ: `DOT_14.md`.

#### Thiếu nữ và phù thủy

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| S4 | **Nguyện Ước Cuối Cùng** | 90/75/60 · 100 · **+40 Ô Uế** | Mưa tên bám theo địch 2.5s: tổng 480/720/960 +155% SMPT, chậm 25%. Mưa bám chậm hơn tốc chạy thường một chút, chạy thẳng thì né được phần sau |

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| **W4** | **Cứu Rỗi Tất Cả** | 30s | Báo 1s quanh 5 đv, rồi 1.5s hút mọi địch về cách mình 1.5 đv: 450/675/900 +150% SMPT. Kết thúc: địch còn dưới **8/11/14% máu** bị kết liễu |

#### Dạng ⭐
Thanh thành **Hy Vọng**: mỗi tia tách trúng +1, S4 +25. Khi hóa: bay là là trên sàn, đi xuyên cột, tầm +1, tốc chạy +10%. **Mira xây thế giới:** chiêu trồng ra **Vườn Sáng**, và Mira chiến đấu bằng các khu vườn đó.

**Vườn Sáng:** vòng 2.5 đv, sống 8s, tối đa 4 vườn. Phe mình đứng trong hồi 1% máu tối đa mỗi giây. Đạn địch bay qua chậm đi 40%. **Vườn lấp vực:** ô vực nằm trong vườn thành sàn ánh sáng đi được. Vườn tan thì người đang đứng trên đó được đưa về mép an toàn gần nhất.

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Vườn Đáp Lời** | — | Mỗi đòn thường trúng, **mỗi khu vườn** trong 7 đv quanh mục tiêu bắn thêm một tia vào nó: 25% sát thương đòn đó. Phù thủy địch bị trúng: tự mất máu gấp đôi trong 2s |
| L1 | **Gieo Hy Vọng** | 3.5s | Tên 9 đv: 85→230 +52% SMPT. Dừng ở địch đầu tiên hoặc cuối đường, **trồng một Vườn Sáng** ở đó. Đang đủ 4 vườn: vườn cũ nhất nở tung, 40→120 +25% SMPT |
| L2 | **Cầu Vồng** | 9s | Chọn hai điểm cách nhau tối đa 8 đv, dựng dải cầu vồng 4s. Phe mình đi trên đó +40% tốc chạy và **đi qua vực được**. Với địch là **bức màn**: chặn đạn, chạm vào bị **đẩy 1.5 đv** ra và nhận 60→170 +35% SMPT |
| L3 | **Hoa Nở Nơi Người Đến** | 7s | Bay tới một Vườn Sáng bất kỳ trong 12 đv, không thể bị chọn 0.4s. Vườn đó nở rộ: xóa khống chế và khiên 60→170 +35% SMPT +5% máu tối đa cho phe mình trong vườn, **đẩy địch 2 đv** ra ngoài. Không có vườn nào: lướt 4 đv và trồng một vườn |
| L4 | **Thế Giới Không Ai Phải Khóc** | 1 lần | Báo 1s, **cả sân thành đồng hoa** trong 5s: mọi vực được lấp, mọi vườn không tắt. Mỗi 0.5s một mũi tên sáng rơi xuống chỗ từng địch đang đứng, báo 0.4s, 1.2 đv: 70/105/140 +22% SMPT, 10 mũi. Phe mình hồi tổng 20/25/30% máu tối đa. **Dùng xong thì dạng còn tối đa 2s** |
| LP | **Nâng Đất** | 9s | Nâng một bệ đất sáng 1.5 đv trong 7 đv, 4s: thành **cột thật**, chắn đạn và đập tường được. Địch đang đứng trên đó bị hất tung 0.5s |

- Vườn, cầu và bệ **sửa địa hình thật**: AI và người chơi hai phe đều tính đường đi theo địa hình mới. Hết hiệu lực thì sân trở lại như cũ.
- Sàn đã sập vĩnh viễn thì vườn chỉ lấp tạm. Bệ đất không mọc được trên vực.
- Nhiều vườn cùng bắn một mục tiêu: đủ 4 tia, không giảm.

**Nhánh sửa theo**
- **Cấp 6** · **Vườn Rậm:** tối đa 5 vườn
- **Cấp 6** · **Đất Lành:** vườn hồi 1.8% mỗi giây, rộng 3 đv
- **Cấp 9** · **Vườn Gai:** địch đứng trong vườn chậm 25%, mỗi giây 20 +4/cấp
- **Cấp 9** · **Hai Lối Về:** L3 có 2 lượt
- **Cấp 12** · **Mũi Tên Cuối:** L4 không rút ngắn dạng nữa, mũi tên thứ 10 to gấp đôi
- **Cấp 12** · **Nguyện Ước Đơn Độc:** S4 thành **một** mũi tên xuyên cả sân: báo 0.8s, 600/900/1200 +200% SMPT

---

## 12. SEREN *(dạng ⭐, S4, W4)*
*Dạng ⭐ làm lại: Seren bẻ cong sân đấu. S4 và W4 mạnh hơn.* Đầy đủ: `DOT_14.md`.

#### Thiếu nữ và phù thủy

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| S4 | **Mưa Đạn Thời Gian** | 100/85/70 · 100 · **+30 Ô Uế** | Báo 0.5s quanh 6 đv: ngưng thời 1.2/1.4/1.6s; Seren xếp 12 viên quanh địch, hết giờ cùng bay: tổng 450/675/900 +140% SMPT |

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| **W4** | **Đêm Hành Hình** | 30s | Báo 0.8s: búp bê bày vòng 4 đv quanh địch trong 7 đv, 1.5s bước dần vào. Hết giờ, hai kim khổng lồ khép lại: 500/750/1000 +155% SMPT, choáng 0.8s. Ra khỏi vòng được bằng cách phá 1 búp bê hoặc lướt qua |

#### Dạng ⭐
Thanh thành **Chấp Niệm**: mỗi lần ngưng thời trúng +10, S3 +10, S4 +25. Khi hóa: +15 giáp và kháng phép, tốc chạy +10%, hút máu phép 10%. **Seren viết lại thế giới:** chiêu không chỉ gây sát thương mà xoay, gấp, nghiêng cả mảnh sân.

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Thế Giới Của Riêng Tôi** | — | Vòng 5 đv quanh Seren: **hồi chiêu của địch chạy chậm 30%**, Hạt Thanh Tẩy trong vòng tự bay về Seren. Mỗi đòn thường thứ 3 phóng thêm 5 lông kim giờ hình quạt 6 đv, mỗi lông 12 +2/cấp +9% SMPT. Đòn Phép ×1.3 lên địch trong vòng |
| B1 | **Xoay Trang** | 6s | Chọn một vòng sân 2.5 đv trong 7 đv, báo 0.4s, **xoay nửa vòng**: mọi địch, đạn, vật triệu hồi trong đó sang đúng phía đối diện qua tâm, quay lưng lại. 80→220 +50% SMPT. Địch đang lướt hoặc tụ chiêu thì hướng chiêu cũng bị xoay |
| B2 | **Viết Lại** | 10s | Đánh dấu chỗ một địch trong 7 đv đang đứng. 2s sau địch bị **kéo về đúng chỗ đó**: 80→220 +50% SMPT, choáng 0.5s. Có vòng báo trên sàn suốt 2s |
| B3 | **Gấp Sân** | 8s | Chọn một địch hoặc một điểm trong 8 đv, mảnh sân ở giữa **gấp lại**. **Bấm:** Seren tới đó ngay. **Giữ 0.3s:** địch trên đường gấp bị kéo tới cách Seren 2 đv, tối đa 4 đv. Cả hai: 60→170 +40% SMPT |
| B4 | **Đêm Không Sáng** | 1 lần | Báo 0.8s, **cắt rời** mảnh sân 6.5 đv quanh Seren trong 5s, không ai ra vào. Seren cầm trọng lực: **chọn một hướng, đổi được mỗi 1s**, mọi địch bị trượt về đó 1.4 đv mỗi giây; chạm rìa mảnh sân nhận 60/90/120 +18% SMPT, choáng 0.3s, mỗi 1s. Đạn địch đứng khựng giữa không. Hết giờ, 14 lông vũ và số đạn bắt được cùng lao vào: 420/630/840 +130% SMPT, mỗi đạn +5%, tối đa +25% |

- Xoay Trang, Gấp Sân, Viết Lại **không bao giờ đặt người lên vực**: chỗ tới không có sàn thì dừng ở mép an toàn. Trọng lực của B4 cũng dừng ở rìa mảnh sân, vì rìa là vách.
- Địch đang không thể cản phá thì không bị xoay, gấp, kéo; vẫn nhận sát thương. Kháng Đẩy giảm quãng Gấp Sân và trọng lực.
- Địch **chống lại trọng lực** được bằng cách chạy ngược hướng: tốc chạy trừ đi 1.4 đv mỗi giây.
- Cột trong vòng Xoay Trang đứng yên. Địch rơi trúng chỗ cột thì đứng cạnh cột.

**Nhánh sửa theo**
- **Cấp 6** · **Trang Rộng:** B1 vòng 3.5 đv
- **Cấp 9** · **Gấp Đôi:** B3 có 2 lượt

---

## 13. BORG
*S2 có nội tại tích giận. Mọi chiêu đẩy lùi. S4 mới. Các chiêu nối nhau mượt hơn.* Đầy đủ: `DOT_2.md`.

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| S1 | **Chộp & Quật** | 11→8 | Lao 4.5 đv, chộp và quật ra sau lưng: 80→220 +60% SMVL, choáng 0.7s, **đẩy 1.5 đv**. Đổi hướng được một lần giữa đường lao |
| S2 | **Trả Đòn** | 8→6 | **Nội tại – Máu Nóng:** 60% sát thương nhận vào được giữ lại, tối đa 30% máu tối đa; không bị đánh 4s thì tụt dần. **Kích hoạt:** tiêu hết Máu Nóng, nhận khiên bằng 60% số đó trong 2.5s; 0.45s sau đấm nón 4 đv: 80→220 +70% SMVL +35% Máu Nóng, **đẩy 1.5 đv**. **Đường giữa nón** rộng 1 đv: toàn bộ thành sát thương chuẩn |
| S3 | **Gồng Mình** | 13→9 | 1.5s giảm 50% sát thương, không bị đẩy, vẫn đi được. Sát thương nhận trong lúc Gồng vào Máu Nóng **gấp đôi**. Hết giờ hoặc bấm lại: bung sức quanh 2.5 đv, 40→120 +30% SMVL, **đẩy 1 đv** |
| S4 | **Đấu Trường La Mã** | 90/75/60 | Nhảy lên, báo 0.7s, **đạp xuống** điểm chọn trong 7 đv: 3 đv, 450/650/850 +140% SMVL, choáng 0.6s. Võ đài 4.5 đv mọc lên **6/6.5/7s**, nhốt Borg và **một** địch. Luật bên dưới |

**Luật Đấu Trường**
- Nhốt địch gần tâm nhất trong 3 đv. **Những kẻ khác bị đẩy ra ngoài** cách mép võ đài 1 đv, không vào được; đạn của họ bay vào được. Không trúng ai: không có võ đài, hoàn 40% hồi chiêu.
- **Địch chạm dây:** 80/120/160 +25% SMVL, bật vào trong 1.5 đv; mỗi 0.6s một lần. Không lướt, không Tốc Biến ra ngoài được.
- **Borg chạm dây:** bật thẳng về phía địch tới 9 đv, tông trúng 100/150/200 +40% SMVL, **đẩy 2 đv**; mỗi 1.2s một lần. Cố ý lùi vào dây là một cách tấn công.
- Trong võ đài mọi quãng đẩy của Borg **+1 đv**, Borg giảm 20% sát thương nhận. Dây thừng tính là tường: đập vào có choáng đập tường.
- Đấu trường che vực bên trong. Võ đài tan thì đẩy người đang đứng trên vực về mép an toàn. Một trong hai gục thì võ đài tan ngay.

**Cho mượt:** dùng chiêu xong đánh thường được ngay. Bấm S2 trong lúc lao S1 hoặc trong lúc Gồng đều được, chiêu nối luôn không khựng. Quay mặt được trong 0.45s lấy đà của S2.

**Nhánh sửa theo**
- **Cấp 6** · **Hấp Thụ:** khiên S2 bằng 90% Máu Nóng thay vì 60%
- **Cấp 6** · **Ném Tử Thần:** S1 thành ném về trước, **đẩy 3.5 đv** *(không cộng thêm trong võ đài)*
- **Cấp 9** · **Ngàn Cân:** S2 từ nửa thanh Máu Nóng choáng 0.6s
- **Cấp 12** · **Xe Bọc Thép:** S2 lao tới 3 đv trước khi đấm
- **Cấp 12** · **Vĩnh Cửu:** võ đài thêm 2s, trong đó Borg hồi 2% máu mỗi giây

---

## 14. TSUKIYO
*Chọn nhẫn đạo riêng cho từng chiêu, 81 cách ghép.* Đầy đủ: `DOT_3.md`.

**Cách chọn:** trong pha chuẩn bị, chọn nhẫn đạo **riêng cho từng chiêu** S1, S2, S3, S4. Đổi lại được mỗi hiệp. Nút chiêu mang màu nhẫn đạo đang lắp: tím, đỏ, xanh. **Nội Năng:** 100, không dùng mana.

| Ô | Hồi · Nội Năng | 🔮 Kỹ Thuật *(phép)* | ⚔ Tất Sát *(vật lý)* | 🌪 Ẩn Thân *(cơ động)* |
|---|---|---|---|---|
| NT | — | **Thích Ứng:** địch xa ném phi tiêu, gần 2 đv song đao +20%. Nội Năng hồi 10/giây, đòn trúng +8, S1 và S2 trúng tướng +12. **Nhẫn Đạo:** xem bảng dưới | như bên | như bên |
| S1 | 8→6 · 35 | **Hỏa Cầu:** 7.5 đv, nổ 2.5 đv, 80→220 +60% SMPT, thiêu 3s | **Loạn Vũ Phi Tiêu:** 5s +60% tốc đánh, mỗi đòn thêm 2 phi tiêu 20→44 +8% SMVL; hết giờ xả một loạt phi tiêu tự tìm địch, 1 cây cho mỗi 2 cây đã ném, tối đa 8 | **Thuấn Trảm:** lướt 4.5 đv, 60→180 +60% SMVL, +35% tốc chạy 1.5s. Tích 3 lượt, mỗi lượt hồi 8→6s, tốn 25 |
| S2 | 11→8 · 40 | **Bẫy Trói:** lùi 3.5 đv, bẫy ở chỗ cũ trói 1.2s, 60→180 +50% SMPT | **Tam Trọng Trảm:** 3 đòn kế trong 5s: nhát 1 chậm 40%, nhát 2 xóa 150 +10/cấp khiên, nhát 3 chí mạng ×2 | **Song Nhận:** chữ X nón 3 đv, 50→150 +45% SMVL, **toàn bộ là chuẩn** |
| S3 | 15→11 · 40 | **Thế Thân:** trong 2s trúng đòn thì dời 6 đv tới chỗ an toàn, khúc gỗ ở lại nổ khói mù 1s | **Yên Mạc:** khói 3.5 đv 4s, địch trong khói bị mù, đứng trong thì tàng hình | **Phản Pháo:** thủ thế tối đa 1.5s. Đòn cận chiến đầu tiên: choáng kẻ đánh 0.8s. Đạn: chém ngược về kẻ bắn, giảm 60→80% sát thương |
| S4 | 90/75/60 | **Hắc Nguyệt:** báo 1.2s, vùng 5 đv trong 7 đv: 550/825/1100 +165% SMPT, choáng 1.2s, mù 2s | **Huyền Ảnh:** 6/7/8s +40% tốc chạy, mỗi đòn có hư ảnh chém thêm **60%** và chậm 30%; hạ gục thì dài thêm 4s | **Song Ảnh:** gọi 1/1/2 phân thân lao lên trước, 12s, **50% chỉ số**, tự dùng S1 đang lắp |

**Nhẫn Đạo: thưởng theo cách ghép**

| Ghép | Thưởng |
|---|---|
| **2 chiêu cùng 🔮** | Phi tiêu và nhát chém thêm 10 +2/cấp +20% SMPT |
| **2 chiêu cùng ⚔** | Mỗi 4s một đòn ném 3 phi tiêu hoặc chém 2 nhát, phần thêm 50% |
| **2 chiêu cùng 🌪** | Mỗi 12s né một đòn thường |
| **4 chiêu cùng màu** | Thưởng ở trên mạnh gấp đôi (🌪: còn 6s) |
| **Đủ 3 màu – Toàn Giác** | Dùng chiêu khác màu với chiêu ngay trước đó trong 3s: hoàn 15 Nội Năng, chiêu đó +12% sát thương |

Ghép 2-2 thì nhận cả hai thưởng. Đủ 3 màu thì có một cặp cùng màu, nhận cả thưởng cặp lẫn Toàn Giác.
**Mẫu ghép cho AI:** địch chậm: 🔮 S1, S2, S4 và 🌪 S3. Địch giòn: cả bốn ⚔. Địch bắn đạn: 🌪 S1, S3 và ⚔ S2, S4. Địch lao vào: 🔮 S2, S3, S4 và 🌪 S1.

**Nhánh sửa theo**
- **Cấp 12** · **Vô Song:** có chiêu phụ (hồi 8s): đổi **một chiêu** chọn trước sang nhẫn đạo kế tiếp ngay giữa hiệp

---

## 15. AURUM
*Ba nguyên chất mỗi thứ tích 3 lượt. S4 mới.* Đầy đủ: `DOT_10.md`.

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| S1 | **Lưu Huỳnh** 🔥 | **3 lượt**, mỗi lượt 5→3.5 · 25 | Tia lửa 6 đv: 45→130 +34% SMPT |
| S2 | **Thủy Ngân** 💧 | **3 lượt**, mỗi lượt 9→7 · 28 | Lướt 2.5 đv, để vệt bạc 2s chậm 30%, 40→115 +24% SMPT. Hai lần lướt cách nhau 0.6s |
| S3 | **Muối** 🧂 | **3 lượt**, mỗi lượt 10→8 · 28 | Vỏ muối: khiên 50→150 +26% SMPT +4% máu tối đa, 2s. Bấm tiếp thì thay khiên cũ, không cộng |
| S4 | **Đại Công Trình** | 100/85/70 · 100 | Báo 0.6s, vẽ **vòng luyện kim** 4.5 đv dưới chân mình, 7s, **đứng yên một chỗ**. Trong vòng: S1–S3 không tốn lượt và mana, bình ném ra ngay khi đủ 2 ô và mạnh ×1.3. Mỗi **công thức khác nhau** ném trúng địch thắp một góc vòng. **Hoàn thành:** địch trong 7 đv hóa tượng vàng rồi nổ. Bảng bên dưới |

#### S4 — Đại Công Trình
| Góc đã thắp | Khi kết thúc |
|---|---|
| 0 | Không có gì |
| 1 | 180/270/360 +60% SMPT, chậm 40% 1.5s |
| 2 | 380/570/760 +110% SMPT, hóa vàng 0.8s |
| **3: Đá Triết Gia** | **Nổ ngay lúc thắp góc thứ ba:** hóa vàng 1.2/1.4/1.6s, rồi 650/950/1250 +190% SMPT; Aurum hồi 20% máu tối đa |

- Bình **Hồi Phục** thắp góc khi tự uống trên 50% khả năng hồi (đang mất đủ máu), không cần trúng địch.
- Hóa vàng: đứng yên, nhận thêm 25% sát thương. Kết thúc cần địch trong 7 đv quanh Aurum; ra ngoài thì thoát.
- Aurum bước ra khỏi vòng hoặc bị đẩy ra quá 1s: vòng tắt, tính theo số góc đã có. **Đẩy Aurum ra ngoài là cách phá chiêu.**
- Bấm S1–S3 trong vòng cách nhau ít nhất 0.35s.

**Nhánh sửa theo**
- **Cấp 6** · **Xúc Tác:** tối đa 4 lượt mỗi chiêu

---

# C. CHIÊU CUỐI CỦA CÁC TƯỚNG CÒN LẠI
Chiêu khác, nhánh, hồi chiêu, mana của các tướng này **không đổi**. W4 là chiêu cuối của dạng phù thủy.

**`6_TUONG_MAU.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Valerius** | Chiến Thần Bất Tử | Lật kèo | **Không nhận bất kỳ sát thương nào** trong 4/4.5/5s, +30% tốc chạy, +25/35/45% sát thương. Ghi lại sát thương đã chặn. **Hết giờ: Phản Phán** nổ 3.5 đv, gây bằng 60% số đã ghi (tối đa 25/30/35% máu tối đa của Valerius) và hồi máu bằng nửa số vừa gây. Vẫn bị khống chế, bị đẩy. **Vẫn chết nếu rớt vực** |
| **Ryoma** | Vô Ảnh Trảm | Phải ngắm | Vào mục tiêu trong 5 đv, không thể bị chọn 1.2s: 5 nhát, mỗi nhát 40/60/80 +18% SMVL, rồi nhát cuối 250/375/500 +90% SMVL +15% máu đã mất, **đẩy 3 đv** |
| **Vesper** | Bão Phi Đao | Đánh đổi | Phóng dao mọi hướng, bán kính 6 đv: 400/600/800 +130% SMVL; địch **trong 2.5 đv ×1.3**. Trong 3s dùng lại để hiện sau lưng kẻ thấp máu nhất bị trúng, đâm thêm 100/150/200 +50% SMVL |
| **Ignatius** | Thiên Thạch | Rất khó trúng | Báo trước 1s rồi rơi, bán kính 3.5 đv: 500/750/1000 +155% SMPT, **tâm 1.5 đv ×1.25**, hất tung 0.75s, găm 6 tầng. Để dung nham 5s, mỗi giây 35/50/65 +10% SMPT |
| **Elara** | Thần Tiễn | Rất khó trúng | Mũi tên lớn bay hết sân, trúng tướng đầu tiên: 450/675/900 +160% SMVL, **thêm 4% mỗi 1 đv đã bay**, tối đa +40%; choáng 0.5–1.25s theo quãng bay |
| **Roxie & T-Zero** | Thiết Vệ T-Zero | Lật kèo | Tốn 3 bánh răng, Roxie vào lái. **Lúc rơi xuống:** 3 đv, 200/300/400 +70% SMPT, đẩy 2 đv. Robot nổ: Roxie mất 80% số máu lúc lên. Mốc Hợp Kim và Siêu Chiến Cơ: `6_TUONG_MAU.md` mục 6 |

**`DOT_2.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Theron** | Mưa Thương | Phải ngắm | Vùng 4 đv trong 3s: tổng 480/720/960 +155% SMVL; trúng lần đầu trói 0.75s. Địch đứng sát tường trong vùng nhận ×1.2 |
| **Florian** | Kiếm Thế Tứ Ấn | Rất khó trúng | 6s: đặt ngay 4 ấn, phá hết thì đặt lại; phá trọn bộ tung nhát đâm 8 đv 170/255/340 +90% SMVL chuẩn và hồi 8/10/12% máu tối đa |
| **Gideon** | Khai Thiên Lập Địa | Rất khó trúng | Nhảy tới điểm trong 9 đv sau 0.9s báo: tâm 3 đv 600/850/1100 +180% SMVL, hất tung 1s; rìa 6 đv 45%, chậm 50% |
| **Koda** | Thú Tính | Phải ngắm | 6s hóa bóng đen: +40% tốc chạy, đi xuyên người, hút máu 20%; mỗi lần lướt qua địch 85/125/165 +40% SMVL và 1 tầng (mỗi 0.7s) |

**`DOT_3.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Boran** | Băng Ma | Lật kèo | Cần 50 Nộ, tiêu hết. Gầm 3.5 đv 200/300/400 +80% SMVL, rồi **12s** hóa thú băng: **miễn mọi khống chế**, **miễn thương 30/40/50%** *(giảm từng đó sát thương nhận)*, **+20/25/30% tốc chạy**, **hút máu 100%** từ đánh thường và chiêu, hơi lạnh **chậm 30%** mọi địch trong 3.5 đv, +25/35/45% xuyên giáp, +300/550/800 máu, đánh thường quét cung và thêm 3% máu tối đa của địch |
| **Wukong** | Đại Thánh Hàng Thế | Phải ngắm | Sóng 3.5 đv: 350/500/650 +120% SMVL, **đẩy 2.5 đv**. Rồi 7s không thể cản phá, +25% tốc chạy, +20% sát thương, mọi chiêu tự cường hóa |
| **Ariston** | Đại Phán Quyết | Đánh đổi | **Cần 100 Đức Tin**, tiêu hết. Khóa mục tiêu 5 đv, báo 0.6s, chém: 420/600/780 +140% SMVL, cộng chuẩn bằng **40/50/60%** sát thương nó đã gây lên Ariston trong 5s, phần cộng tối đa 25% máu tối đa của Ariston. Ariston hồi bằng phần cộng đó |
| **Ratok** | Tàn Phá Thế Giới | Phải ngắm | Cắm neo vào điểm 9 đv, báo 0.75s, bay tới: vùng 3.5 đv 500/725/950 +140% SMVL, hất tung 1s |
| **Kazuki** | Vạn Cảnh Trảm Vực | Phải ngắm | Lướt 6 đv, để vùng 3 đv trong 4s: tổng 300/450/600 +110% SMVL, cấm lướt trong vùng. **Tra kiếm:** hết 4s mọi vết chém nổ cùng lúc, 250/375/500 +80% SMVL |

**`DOT_4.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Zero** | Băng Đạn Nổ | Cường hóa | Nạp ngay; 8s +40% tốc đánh, đạn +35/50/65% và nổ lan 1.5 đv. **Viên cuối mỗi băng** thêm 100/150/200 +45% SMVL |
| **Percy** | Liên Châu | Cường hóa | 5s: đánh thường và trận địa bắn 3 tên, tên phụ 55/70/85%. Percy đứng yên thì +20% tốc đánh |
| **Dr. Vector** | Pháo Hư Không | Đánh đổi | Đứng yên tụ 0.7s, tia dài 14 đv rộng 1.5 đv: 500/725/950 +145% SMPT, bỏ qua 30% kháng phép. **Giữ tụ thêm** tối đa 0.8s: tới +35% sát thương |
| **Jack "Sáu Lỗ"** | Nhà Cái Trả Thưởng | Đánh đổi | Nạp ngay ổ ⚅; 7s mọi ổ đều là ⚅, thêm 30/45/60% sát thương. **Cược mạng:** bấm khi dưới 35% máu thì thêm 20% nữa và hút máu 15% |
| **Clint** | Dragon's Breath | Đánh đổi | 2 viên đạn rồng trong 8s: mỗi phát nón 6 đv, 270/400/530 +100% SMVL, **trong 2.5 đv ×1.3**, thiêu 3s, **đẩy 2.5 đv** |

**`DOT_5.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Luca** | Cải Trang Tuyệt Đỉnh | Lật kèo | Cần 100 Náo Nhiệt, tiêu hết. Lá bài 8 đv: 300/450/600 +100% SMPT; hóa thành nạn nhân **16/20/24s** và **hồi 15/20/25% máu tối đa**: dùng S1–S3 của nó ở cấp S4 tương ứng (3/4/5), sát thương theo chỉ số cao hơn của Luca. **2s đầu bấm lại: đổi chỗ với nạn nhân.** Hồi chiêu S4 bắt đầu khi hết cải trang |
| **Kip** | Trốn Tìm | Phải ngắm | Kết giới 7 đv trong 6s: S1 miễn phí, hồi 1s; mỗi lần dịch để tàn ảnh nổ 85/125/165 +35% SMVL. **Hết giờ còn trong kết giới:** chém kẻ gần nhất 200/300/400 +80% SMVL. Ra khỏi kết giới thì tắt |

**`DOT_6.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Lyra** | Đại Hồng Thủy | Phải ngắm | Báo 0.8s, điểm trong 9 đv, 3.5 đv: 430/640/850 +135% SMPT, hất tung 0.8s; vực xoáy 4s chậm 35%, hút nhẹ, mỗi giây 1 tầng; phe mình trong đó hồi 3/4/5% máu tối đa mỗi giây |
| **Dr. Caelus** | Nghịch Đảo | Lật kèo | Chọn địch trong 8 đv: sau 0.5s kéo nó về **vị trí 3s trước**, 420/630/840 +130% SMPT, chậm 40%. Hoặc chọn mình: về vị trí và lấy lại **70/85/100% số máu đã mất** trong 3s |
| **Olivia** | Ban Phước | Cứu mạng | Hồi 300/450/600 +85% SMPT +16/19/22% máu tối đa (tổng +30% nếu dưới 40% máu), +30% tốc chạy 3s, không thể cản phá 1.5s. Võ Đài: cả đội |

**`DOT_7.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Aria & Oktava** | Giao Hưởng | Phải ngắm | Cần đã xong 2 Bản Nhạc trong hiệp. Sóng 8 đv: 350/525/700 +115% SMPT, mê hoặc 1.4s. Oktava **đứng dậy đầy máu**, 8s +80% sát thương, +50% tốc đánh |
| **Harika** | Phán Quyết Định Mệnh | Rất khó trúng | Báo 1.2s đường 14 đv rộng 2 đv: 650/950/1250 +220% SMVL, **đẩy 5 đv** |
| **Hakari** | Vô Tận Trảm | Cường hóa | 6s: Nhịp luôn tối đa, trần tốc đánh lên **4.0**, mỗi đòn thường thêm một nhát bóng 40/55/70% SMVL, hút máu 15% |

**`DOT_9.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Dracula** | Đêm Trăng Đỏ | Lật kèo | 8s trăng đỏ: hút máu gấp đôi, S1 hồi còn 3s, +25% tốc chạy; máu hồi dư thành khiên, tối đa 20% máu tối đa. Mở đầu: 320/480/640 +105% SMPT quanh 3.5 đv, hồi bằng nửa số đó |
| **Batter** | Home Run | Rất khó trúng | Chỉ tay lên khán đài 0.8s (giảm 40% sát thương), vung 3.5 đv: 520/760/1000 +190% SMVL, **đẩy 6 đv**; đập tường mất thêm 12% máu tối đa |
| **Tesla** | Bão Điện Từ | Phải ngắm | 4s mọi cột đầy điện, nối kín thành lưới, thêm 1 cột quanh địch: tổng 450/675/900 +150% SMPT, chậm 30% trong lưới. **Hết giờ:** mỗi cột còn sống giáng sét vào địch trong lưới, 60/90/120 +15% SMPT |
| **Lôi Minh** | Thiên Lôi Giáng Thế | Phải ngắm | Biến mất 1.2s, vòng 2.5 đv bám địch, khóa 0.4s cuối: 550/800/1050 +185% SMVL, choáng 0.9s, cắm thương tại chỗ rơi; mỗi thương đang cắm phóng sét về, +8%, tối đa +32% |
| **Rannata** | Tàu Siêu Tốc | Rất khó trúng | Báo 0.9s, tàu rộng 2.5 đv xuyên sân: 550/825/1100 +165% SMPT, **đẩy 4.5 đv** |
| **July** | Đại Di Cư | Phải ngắm | Chọn một hướng, báo 1.2s: cả đàn quét dải rộng 6 đv qua toàn sân 2s: tổng 480/720/960 +155% SMPT, **đẩy 3.5 đv** theo hướng chạy |

**`DOT_10.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Sniper** | Phát Bắn Định Mệnh | Rất khó trúng | Ngắm 1.5s, sân tối: 700/1000/1300 +220% SMVL xuyên cả sân, **đẩy 3 đv** |
| **Classic** | Cú Chạm Cuối | Phải ngắm | Lao 6 đv: 430/630/830 +150% SMVL, +3% mỗi tầng, choáng 0.7s |

**`DOT_11.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Helsa** | Không Khoan Nhượng | Cường hóa | 8s: +30/40/50% tốc đánh. **S1** ném 3 ấn hình quạt, mỗi địch dính 1, dấu nổ mạnh thêm 15 điểm %. **S2** nổ rộng 2.6 đv, ngưỡng kết liễu +4/6/8%. **S3** hồi còn 3s, hướng nào cũng tàng hình |
| **Gorm** | Ăn! | Lật kèo | Báo 0.5s, phóng đuôi 7 đv (cột chặn được). Trúng: kéo sát miệng rồi ngoạm 450/650/850 +125% SMPT +6% máu tối đa của Gorm. Sau cú ngoạm, địch dưới 12/16/20% máu bị **kết liễu**. Hạ gục thì hồi 25% máu tối đa và hoàn 50% hồi |

**`DOT_14.md`**

| Tướng | Chiêu cuối | Kiểu | Tác dụng |
|---|---|---|---|
| **Rinne** | Kiếm Vũ Chiều Tà | Phải ngắm | 6 lượt chém từ 6 hướng quanh địch trong 5 đv, không thể bị chọn 1.5s: tổng 450/675/900 +170% SMVL |
| **Aurelia** | Đại Pháo Ruy Băng | Rất khó trúng | Báo 0.8s, đường 14 đv rộng 2: 550/825/1100 +170% SMPT, **đẩy 3 đv** |
| **Kurena** | Đại Thương Hồng Liên | Rất khó trúng | Báo 0.8s, 2.5 đv dưới chân địch: 530/780/1030 +180% SMVL, hất tung 0.9s |
| **Mochi** | Đại Tiệc Bánh Ngọt | Cứu mạng | Đặt bánh kem 4 đv, 5s. Phe mình trong vùng: hồi 5/6/7% máu tối đa mỗi giây, +20/30/40% tốc đánh và sát thương. Địch: chậm 25%. Hết tiệc bánh nổ 220/330/440 +75% SMPT |

**Chỉ đổi số bên trong chiêu, phần còn lại giữ nguyên**

| Tướng | Kiểu | Số mới |
|---|---|---|
| **Raven (`DOT_4`)** | Cường hóa | Bầy Quạ: hai quạ phụ, mỗi loạt trúng gây 35/50/65 +16% SMVL<br>Màn Đêm: sát thương +30/40/50%, Bắn Tỉa hồi ngay 1 lần; hạ gục trong Màn Đêm thì kéo dài thêm 3s |
| **Chrono & Neo (`DOT_7`)** | Phải ngắm | Kết thúc dạng Chrono, Nở Rộ: 180/270/360 +65% SMVL (mỗi địch 1 viên)<br>Kết thúc dạng Neo, Tàn Hoa: 130/195/260 +50% SMVL (mỗi địch 1 viên) |
| **Regina (`DOT_11`)** | Cứu mạng | +30/45/60 giáp và kháng phép. Máu về 0 thì **hồi sinh ngay** với 40/50/60% máu tối đa<br>Hết 6s mà chưa ai phải hồi sinh: cả hai hồi 35/40/45% máu tối đa |
| **Khan (`DOT_12`)** | Đánh đổi | Cắm đại kiếm: 220/330/440 +85% SMVL trong 3 đv, rồi vào **Viêm Hình**<br>Ràng Buộc: 550/800/1050 +200% SMVL. Chém xong |
| **Lan (`DOT_12`)** | Cứu mạng | Trận khép lại: địch bên trong nhận 300/450/600 +110% SMPT, phe mình hồi bằng 50% số đó +14/17/20% máu tối đa |
| **Yuki (`DOT_12`)** | Đánh đổi | Trúng tâm: 300/400/500 +100% SMPT khi chưa tụ, tới **700/1000/1300 +210% SMPT** khi tụ đầy |
| **Minh (`DOT_12`)** | Rất khó trúng | 130/195/260 +55% SMVL mỗi phát. Phát thứ tư luôn chí mạng. **Trúng đủ cả 4 phát:** nổ thêm 150/225/300 +50% SMVL |
| **Aurelion (`DOT_15`)** | Đánh đổi | Lúc mở Vương Quốc: 320/480/640 +115% SMVL lên địch *(bấm khi cầm vũ khí phép: +69% SMPT, sát thương phép)* |
| **Cassia (`DOT_13`)** | Lật kèo | Tiếng gầm lúc hóa quỷ: 280/420/560 +95% SMPT quanh 3.5 đv |
| **Rinne W4 (`DOT_14`)** | Rất khó trúng | Mỗi vòng 160/240/320 +55% SMVL |
| **Aurelia W4 (`DOT_14`)** | Phải ngắm | mỗi giây 90/135/180 +28% SMPT. Hết giờ, ấm trà khổng lồ úp xuống 2 đv giữa bàn: 260/390/520 +80% SMPT |
| **Kurena W4 (`DOT_14`)** | Rất khó trúng | 500/740/980 +175% SMVL, **đẩy 3 đv** |
| **Mochi W4 (`DOT_14`)** | Cứu mạng | Nuốt đồng minh: hồi 25/32/40% máu tối đa, rồi được phun<br>Solo: hồi 18/25/32%, rồi bung ra 220/330/440 +70% SMPT, đẩy địch trong 3 đv ra 2 đv |

**Nhánh sửa theo:** Dracula *Huyết Tộc*: khiên từ máu hồi dư trong S4 tối đa 35%. Dracula *Dạ Tiệc*: S4 dài 11s. Florian *Cao Trào*: S4 dài 8s. Mira *Nguyện Ước Đơn Độc*: 600/900/1200 +200% SMPT.

---

# D. BÀI THỬ
**Chiêu cuối**
1. Mỗi chiêu cuối cấp 3, trúng đủ, vào tướng cùng cấp đang đầy máu: không lấy quá 65% máu tối đa.
2. Tướng đang dưới 30% máu, địch 70% máu, còn chiêu cuối: thắng ngược ít nhất 25% số trận. Tướng nào không tới thì báo lại.

**Death, Alice, Mirage, Dahlia, Joker**
3. Death giật hồn, địch đứng chạm hồn 0.8s: chiêu kết thúc, không có nhát Gặt. Gặt trúng địch còn 60% máu: Death mất 12% máu tối đa.
4. Hai nguồn giảm hồi máu 50% và 60%: chỉ tính 60%.
5. Alice có 8 ảo ảnh cùng bắt chước: địch chỉ nhận 3 chiêu trong 1s. Ảo ảnh hết giờ: vẫn nổ và làm chậm.
6. Phân thân của Mirage bị Dahlia chọn bằng S2: bị cướp 3s như vật lớn, rồi trở lại phe Mirage.
7. Dahlia S3 rồi bấm lại trong 0.5s: không có hiệu ứng nào hiện ra, Dahlia đứng ở chỗ cũ, rối đứng ở chỗ mới.
8. S2 của Dahlia lên tướng: rối có 10% chỉ số, lùi ra khi địch tới gần 3 đv.
9. Joker 1000 lần S4: tỉ lệ năm lá lệch không quá 3 điểm %. Tráo Sinh Mệnh khi 20% và 90% máu: Joker lên 50%, địch xuống 60%.

**Thanh Phong, Bạch Diệp, Justus**
10. Thanh Phong bấm một chiêu bốn lần liền trong một gió: lần bốn tốn gấp 3.5. Sang gió mới: về giá gốc, hồi Nội Năng.
11. Cưỡi lốc tới mép vực: Thanh Phong dừng lại trên sàn, lốc bay tiếp và cuốn được địch xuống.
12. Phong Ấn Kiếm Vực: cả hai không ra được trong 4s. Địch chạy liên tục thì né được phần lớn kiếm.
13. Justus chiếu trúng liền 3s: 12 nhịp nhỏ và 3 lần nổ. Trong S4: không trừ Đức Tin.

**Victoria, Galo, Mira, Seren**
14. Victoria S4 khi cả 3 lính đã gục: 3 lính đứng dậy đầy máu, gấp đôi máu và sát thương trong 8s.
15. Galo dạng thú còn 10% máu: hút 45% sát thương gây ra. Dính giảm hồi máu 60%: còn 18%.
16. Mira ⭐ trồng vườn trên vực: đi qua được. Vườn tan khi đang có người đứng: về mép an toàn, không chết.
17. Seren ⭐ xoay địch sang phía là vực: địch dừng ở mép. Nghiêng sân: địch chạy ngược dốc thì gần như đứng yên tại chỗ hoặc tiến chậm.

**Borg, Tsukiyo, Aurum**
18. Võ Đài, Borg S4 trúng hai địch: nhốt người gần tâm, người kia bị đẩy ra ngoài và không vào lại được.
19. Borg lùi vào dây: bật về phía địch. Địch chạm dây: mất máu, bật vào trong.
20. Tsukiyo lắp bốn chiêu bốn kiểu bất kỳ: đủ 81 cách đều chạy, thưởng tính đúng bảng.
21. Aurum S4 thắp đủ 3 góc: nổ ngay. Bị đẩy khỏi vòng 1s khi mới 2 góc: nổ theo mức 2 góc.

**Cân bằng**
22. Mỗi tướng ở phần B đấu 50 trận với 6 tướng mẫu. Ngoài khoảng 45–55% thắng thì báo lại số trận và lý do thua thường gặp.
