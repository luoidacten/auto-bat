# ĐỢT 14 — MA PHÁP THIẾU NỮ VÀ PHÙ THỦY: Mira, Seren, Rinne, Aurelia, Kurena, Mochi

> **File này thay hoàn toàn `DOT_8.md`.** Có đủ chỉ số, chiêu, luật chạy, tiến hóa, hoạt ảnh, ngoại hình, cách AI chơi, bài thử. Code đang khác chỗ nào thì sửa theo file này.
> Tài liệu ý tưởng, **không có code**. Mọi con số là khởi điểm, chưa đấu thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `300/450/600` là chiêu cuối cấp 1/2/3. `60 +10/cấp` nhân với cấp tướng. "Hồi 7→5 · 40" là hồi chiêu giây và mana. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng. Khiên = giáp ảo. "% máu tối đa" ở hồi máu và khiên là của **người nhận**.
> Quãng đẩy cố định theo chiêu. Đánh thường không đẩy. Rớt vực là chết ngay ở **mọi** dạng.

**Có gì trong đợt này**

| Tướng | Thay đổi chính |
|---|---|
| Cả sáu | Cây tiến hóa thiếu nữ làm mới. Phù thủy có **4 chiêu + chiêu phụ** và **cây tiến hóa riêng** |
| **Mira** | Cấp 3 chọn được dạng khác, không hóa phù thủy: **Ánh Sáng Vĩnh Cửu** |
| **Seren** | Cấp 3 chọn được dạng khác, không hóa phù thủy: **Kẻ Cắp Bình Minh** |
| **Rinne** | Cấp 3 chọn được **Song Tấu**: phù thủy ra đánh cùng. **Kiếm Sắc** làm lại để lướt được ở mọi chỗ |
| **Mochi** | Làm lại toàn bộ thành **tướng hỗ trợ**: yếu sát thương, mạnh buff |

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Mira** | Xạ Thủ PT | 1380 +158 | 52 +2.8 | 24 +3.6 | 30 +1.5 | 0.68 +2.2% | 3.35 | 6.2 | Mana 320 +40 | `#ffd6f0` |
| **Seren** | Xạ Thủ PT | 1350 +155 | 50 +2.6 | 24 +3.6 | 30 +1.4 | 0.68 +2.5% | 3.45 | 5.8 | Mana 320 +40 | `#a7a3c9` |
| **Rinne** | Sát Thủ VL | 1450 +165 | 60 +3.3 | 28 +3.7 | 31 +1.6 | 0.74 +2.8% | 3.65 | 1.6 | Không dùng | `#6fb8ff` |
| **Aurelia** | Xạ Thủ PT | 1400 +160 | 54 +2.9 | 25 +3.6 | 31 +1.5 | 0.66 +2.3% | 3.35 | 5.5 | Mana 320 +40 | `#ffcf5a` |
| **Kurena** | Đấu Sĩ VL | 1500 +170 | 61 +3.4 | 30 +3.8 | 31 +1.7 | 0.70 +2.5% | 3.55 | 2.4 | Mana 320 +40 | `#e8443a` |
| **Mochi** | **SP Buff** | 1240 +140 | 50 +2.6 | 24 +3.7 | 31 +1.8 | 0.63 +1.5% | 3.35 | 5.2 | Mana 400 +48 | `#ff9ec8` |

---

# LUẬT CHUNG

## Thanh Ngọc 0–100
Mỗi thiếu nữ đeo một viên ngọc. Đầu hiệp bằng 0. Mặc định thanh này là **Ô Uế**.
- **Tăng:** +0.6 cho mỗi 1% máu tối đa bị mất; S4 cộng số ghi ở từng tướng; vài chiêu khác có ghi riêng.
- **Giảm:** mỗi 10s một **Hạt Thanh Tẩy** mọc cách tướng 4 đv, tồn tại 6s. Thiếu nữ nhặt: −20. **Địch giẫm lên thì vỡ.**

## Đầy 100 thì hóa phù thủy
1. 1.2s biến hình, miễn sát thương. Kết giới phủ lên sàn; chỉ đổi hình nền, cột, tường và vực vẫn thấy rõ.
2. Hồi 25% máu tối đa, xóa mọi khống chế.
3. Đổi sang bộ chiêu phù thủy: **NT + W1 + W2 + W3 + W4 + WP**.
4. **Không quay lại trong hiệp đó.** Tự mất **2% máu tối đa mỗi giây**, dừng ở 1 máu, nên phù thủy chỉ gục khi bị đánh trúng.
5. Hiệp sau trở lại thiếu nữ, thanh về 0.

| Ô phù thủy | Cấp | Ghi chú |
|---|---|---|
| W1, W2, W3 | Bằng cấp S1, S2, S3 | Không tốn mana. Lúc vừa hóa đều sẵn sàng |
| **W4** *(chiêu cuối)* | Bằng cấp S4; chưa học S4 thì bị khóa | Hồi 30s. Lúc vừa hóa phải chờ 4s |
| **WP** *(chiêu phụ)* | Theo cấp tướng | Lúc vừa hóa sẵn sàng |

## Tiến hóa: hai cây

| Cấp | Cây thiếu nữ | Cây phù thủy |
|---|---|---|
| **3** | Chọn 1 trong 3 | — |
| **6, 9, 12** | Chọn 1 trong 3 | Chọn **thêm** 1 trong 3 |

- Hai cây chọn độc lập. Người chơi chọn trong pha chuẩn bị, AI chọn theo mục Tự chơi.
- Nhánh có dấu **⭐** ở cấp 3 của Mira, Seren, Rinne **thay luôn cây phù thủy** bằng cây của dạng mới.

## Dạng khác của Mira và Seren
Chọn nhánh ⭐ thì cả trận **không bao giờ hóa phù thủy**. Thanh Ngọc đổi tên và đổi cách tăng.

| | Phù thủy | Dạng ⭐ |
|---|---|---|
| Nhặt hạt | −20 | **+15**, nên muốn nhặt chứ không muốn tránh |
| Mất máu | +0.6 mỗi 1% | +0.4 mỗi 1% |
| Khi đầy 100 | Tự hóa ngay | Tự hóa ngay: 0.8s, miễn sát thương, hồi 10% máu, xóa khống chế |
| Kéo dài | Tới hết hiệp | **14s**, rồi trở lại thiếu nữ, thanh về 0 và 5s sau mới tăng lại |
| Tự mất máu | 2% mỗi giây | **Không** |
| Số lần mỗi hiệp | 1 | Không giới hạn |
| Bộ chiêu | W1–W4 + WP | 4 chiêu riêng + chiêu phụ riêng, cấp tính như phù thủy. Chiêu cuối của dạng dùng **một lần mỗi lần hóa** |

## Trường hợp dễ sai
1. Đầy thanh lúc đang tung chiêu: tung xong mới hóa. Đang bị choáng hoặc hất tung: hóa ngay, khống chế bị xóa. Đang rơi ngoài mép vực: không hóa, chết.
2. Đòn chí tử tới đúng lúc thanh đầy: **chết**, trừ khi có nhánh cứu mạng. Sát thương làm thanh lên 100 mà còn sống thì hóa.
3. Hồi chiêu thiếu nữ đóng băng trong lúc ở dạng ⭐, chạy tiếp khi trở lại. Mana giữ nguyên.
4. Trang bị, phép bổ trợ, hiệu ứng có lợi giữ nguyên qua mọi lần đổi dạng. % máu giữ nguyên rồi mới cộng phần hồi.
5. Tự mất máu của phù thủy trừ thẳng vào máu thật, không qua khiên, không kích phản đòn, không làm thanh tăng.
6. Luca hóa thành các tướng này: luôn lấy bộ **thiếu nữ**. Dahlia không cướp được búp bê, nhạc công, thị nữ, hiệp sĩ của Rinne.
7. Vật triệu hồi của phù thủy biến mất khi phù thủy gục.
8. Đã chọn dạng ⭐ của Mira hoặc Seren: mọi số Ô Uế ghi ở bảng chiêu thiếu nữ (cộng, trừ, tăng chậm) **bị bỏ**, chỉ dùng số ghi ở dòng "Thanh thành…" của dạng đó và bảng trên.
9. Tường, đạn, rễ, búp bê không bao giờ làm tướng kẹt: vật mới dựng đè lên ai thì đẩy người đó ra mép gần nhất **còn sàn**, không tính là đòn đẩy.

**🤖 AI quản thanh Ô Uế:** đang thắng máu trên 15% thì đi nhặt hạt, giữ dưới 80. Đang thua, dưới 35% máu, S4 đã hồi: **chủ động dùng S4 để hóa**. Không để chết với Ô Uế từ 85 trở lên mà chưa hóa. Sau khi hóa: không lùi, không câu giờ. **Dạng ⭐:** luôn tranh hạt; hóa rồi thì đánh hết 14s, chiêu cuối dùng trong 4s cuối.
**👁 Gặp thiếu nữ:** ngọc sáng thì **giẫm hạt**. Ngọc trên 70: dồn chết hẳn trong một lượt, hoặc ngừng đánh lẻ. Đã hóa phù thủy: chạy và thủ, phù thủy tự mất máu; chỉ đánh khi nó dưới 25%. Gặp dạng ⭐: chỉ cần **thủ đủ 14s**, rồi phản công lúc trở lại thiếu nữ.

---

## 1. MIRA — Cung hy vọng
*Mũi tên nở thành sao. Người ít sa ngã nhất, và đáng sợ nhất khi sa ngã.*

### Thiếu nữ

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Mũi Tên Hy Vọng** | — | **Đòn Phép:** mỗi đòn thường thêm 10 +2/cấp +22% SMPT. Đòn thứ 3 tách 4 tia quanh địch, tổng 20 +4/cấp +25% SMPT. Ô Uế tăng chậm hơn 25% |
| S1 | **Tên Xuyên Sáng** | 7→5 · 45 | Đường 9 đv xuyên: 70→210 +55% SMPT, tới cuối đường tách 4 tia, mỗi tia 25% |
| S2 | **Vòng Tên** | 11→8 · 50 | 12 tên quanh mình, 3.5 đv: 60→180 +40% SMPT, **đẩy 1.5 đv** |
| S3 | **Bước Sáng** | 13→10 · 45 | Lướt 3.5 đv, 3 đòn kế +20% tốc đánh và chậm 20% |
| S4 | **Nguyện Ước Cuối Cùng** | 90/75/60 · 100 · **+40 Ô Uế** | Mưa tên bám theo địch 2.5s: tổng 480/720/960 +155% SMPT, chậm 25%. Mưa bám chậm hơn tốc chạy thường một chút, chạy thẳng thì né được phần sau |

### Phù thủy: Thiên Đường Đen
Khổng lồ, tốc chạy còn 2.4, +60% Kháng Đẩy, đòn thường thành sóng 3 đv.

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Cứu Rỗi** | — | Hút nhẹ địch về mình, mạnh dần mỗi giây; đạn nhỏ trong 2 đv bị nuốt |
| W1 | **Bàn Tay Trắng** | 6s | Đường 8 đv, 100→260 +60% SMPT, kéo về 3 đv |
| W2 | **Vòng Ôm** | 9s | Báo 0.7s quanh 3.5 đv, 120→320 +70% SMPT, trói 1s |
| W3 | **Mưa Ngược** | 12s | 6 cột tối trồi từ sàn, mỗi cột 60→160 +30% SMPT |
| **W4** | **Cứu Rỗi Tất Cả** | 30s | Báo 1s quanh 5 đv, rồi 1.5s hút mọi địch về cách mình 1.5 đv: 450/675/900 +150% SMPT. Kết thúc: địch còn dưới **8/11/14% máu** bị kết liễu |
| **WP** | **Rễ Trồi** | 8s | Dựng tường rễ rộng 4 đv trong 6 đv, sống 3s. Là tường thật, chặn đường chạy của địch |

### ⭐ Dạng khác: Ánh Sáng Vĩnh Cửu
*Không cứu bằng cách ôm lấy thế giới. Cứu bằng cách ở lại với từng người.*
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

### Tiến hóa
**Cây thiếu nữ**

| Cấp | Nhánh 1 *(Mưa Sao)* | Nhánh 2 *(Bền Bỉ)* | Nhánh 3 *(Một Mũi Tên)* |
|---|---|---|---|
| **3** | **Liên Tiễn:** cứ 2 đòn là tách tia thay vì 3 | **Nụ Sa Ngã:** hóa phù thủy từ 85 Ô Uế, hồi 35% thay vì 25% | ⭐ **Ánh Sáng Vĩnh Cửu:** không bao giờ hóa phù thủy, đổi sang dạng khác |
| **6** | **Tên Dẫn Lối:** tia tách tự đuổi địch trong 4 đv | **Hoa Chữa Lành:** mỗi tia tách trúng hồi 8 +1/cấp +0.4% máu tối đa | **Ghim Sao:** S1 trúng địch đứng trong 1.5 đv trước tường: trói 0.7s |
| **9** | **Vòng Kép:** S2 bắn hai vòng, vòng sau 50% và không đẩy | **Hộ Mệnh:** dưới 25% máu nhận khiên 20% máu tối đa 3s (mỗi hiệp 1 lần) | **Kéo Căng:** S1 giữ được tới 1s: tối đa +50% sát thương, +3 đv |
| **12** | **Trời Đầy Sao:** S4 dài 4s, mỗi tia tách trúng trong lúc đó giảm 1s hồi S4 | **Bước Không Dừng:** S3 có 2 lượt, mỗi lần lướt hồi 3% máu | **Nguyện Ước Đơn Độc:** S4 thành **một** mũi tên xuyên cả sân: báo 0.8s, 600/900/1200 +200% SMPT |

**Cây phù thủy — Thiên Đường Đen**

| Cấp | Nhánh 1 *(Kéo)* | Nhánh 2 *(Giam)* | Nhánh 3 *(Nuốt)* |
|---|---|---|---|
| **6** | **Tay Dài:** W1 xa 10 đv | **Rễ Gai:** ai chạm tường WP nhận 40 +8/cấp và chậm 35% | **Hạt Đói:** mỗi đạn bị nuốt hồi 1% máu |
| **9** | **Hai Bàn Tay:** W1 có 2 lượt | **Vườn Kín:** WP dựng hình chữ U quanh điểm chọn | **Đất Mẹ:** tự mất máu còn 1.3% mỗi giây |
| **12** | **Sức Hút Vô Tận:** lực hút của nội tại mạnh gấp rưỡi | **Ôm Trọn:** W2 rộng 4.5 đv, kẻ bị trói nhận +15% sát thương | **Thiên Đường Đủ Chỗ:** W4 kết liễu thêm 3% ngưỡng; kết liễu được thì hồi 25% máu |

**⭐ Cây Ánh Sáng Vĩnh Cửu** *(thay cây phù thủy)*

| Cấp | Nhánh 1 *(Xạ thủ)* | Nhánh 2 *(Che chở)* | Nhánh 3 *(Hy vọng)* |
|---|---|---|---|
| **6** | **Vườn Rậm:** tối đa 5 vườn | **Đất Lành:** vườn hồi 1.8% mỗi giây, rộng 3 đv | **Khởi Đầu Sớm:** vào hiệp với 30 Hy Vọng |
| **9** | **Vườn Gai:** địch đứng trong vườn chậm 25%, mỗi giây 20 +4/cấp | **Hai Lối Về:** L3 có 2 lượt | **Giữ Lửa:** hết dạng còn lại 25 Hy Vọng |
| **12** | **Mũi Tên Cuối:** L4 không rút ngắn dạng nữa, mũi tên thứ 10 to gấp đôi | **Không Ai Bị Bỏ Lại:** một lần mỗi hiệp, khi đang ở dạng này, Mira hoặc đồng minh trong 6 đv chịu đòn chí tử thì còn 1 máu và hồi 20% | **Vĩnh Cửu:** dạng kéo dài 20s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S1 | Cung sáng nở như cành hoa | Vệt hồng trắng, đuôi bụi sao | Sao nở 4 cánh |
| S2 | Xoay váy | Vòng tên như pháo hoa | Vòng đẩy |
| S3 | Nhón chân | Cầu ánh sáng ngắn | |
| S4 | Bắn một tên lên trời | Trời mở vòng ma trận hồng | Mưa sáng |
| Hóa | Ngọc nứt, hồng thành đen | Rễ và váy khổng lồ trồi, sân thành trời hoàng hôn | Im lặng 0.3s |
| WP, W4 | Hai tay trắng nâng lên | Rễ đen đâm khỏi sàn / cả sân nghiêng về phía Mira | Vụn giấy đen bay vào thân |
| ⭐ Hóa | Ngọc tan thành bụi sáng, không vỡ | Sáu dải lụa trắng mở ra sau lưng thành cánh, tóc dài tới gót | Hoa mọc dưới chỗ bay qua |
| L1 – L3, LP | Tay kéo cung, cung là một nhành hoa lớn gấp đôi | Hạt sáng rơi, vườn nở loang thành vòng / dải cầu vồng vắt qua sân / người tan thành cánh hoa, hiện ở vườn kia / đất trồi lên phủ rêu sáng | Mỗi đòn thường: các vườn cùng nhả một tia |
| L4 | Chỉ một ngón tay lên trời | Đồng hoa lan từ chân Mira tới kín sân, vực khép lại, trời rạng | Từng mũi tên sáng rơi như mưa sao |

### Ngoại hình
Khung **Gọn**. Màu `#ffd6f0` / `#fff8ec` / `#c9446e` / tóc màu đào nhạt cắt ngang vai `#f5b8a8`.
- 🔑 Cung làm từ **cành cây nở hoa ánh sáng** · mũ trùm trắng ngắn viền hồng 〰 · ngọc hình sao ở ngực. **Điệu bộ:** dịu, nhắm mắt trước khi bắn.
- **Thiên Đường Đen:** cao 5 đv. Thân là chiếc váy vải đen như cây rễ xòe, không chân; hai tay dài trắng mảnh; mặt là đĩa trắng trơn có một giọt lệ hồng; sau đầu là vòng cành khô nở sao.
- **⭐ Ánh Sáng Vĩnh Cửu:** cao 1,9 đv, áo choàng dài kín chân nhiều lớp trắng ngà viền hồng, **sáu dải lụa làm cánh** 〰, vòng nhành hoa sau đầu thay vương miện, mắt vàng nhạt, chân không chạm sàn. Không dùng thiết kế nữ thần của bất kỳ phim nào.

**🤖 Tự chơi** — Cự ly 5.5–6 đv. S1 bắn khi địch đứng trước tường. S2 chỉ để đẩy kẻ áp sát. S4 khi địch bị chậm.
- **Phù thủy:** đứng giữa sân. WP chặn đường lui → W1 kéo → W2 trói → W3. W4 khi địch dưới 35% máu.
- **⭐:** **trồng 3 vườn trước**, quanh chỗ địch hay đứng, rồi mới đánh thường. L2 dựng giữa mình và kẻ lao vào. L3 để thoát hoặc cứu bạn. LP chặn đường lui, hoặc dựng sau lưng địch rồi đẩy vào. L4 lúc còn 5–6s hoặc khi mình dưới 40% máu.
- **Chọn nhánh:** Solo gặp tướng áp sát thì Nụ Sa Ngã; Võ Đài thì ⭐; còn lại Liên Tiễn.
- **Cấm:** L4 vào địch còn chiêu lướt mà không bị chậm; WP dựng tường chặn chính đường kéo của W1.

**👁 Gặp Mira** — Áp sát sau khi S2 vừa dùng. Phù thủy: chạy **vòng ở rìa**, giữ chiêu lướt cho W4 (báo 1s). ⭐: đừng đánh ở nơi có nhiều vườn; kéo giao tranh **ra xa cụm vườn trên 7 đv**. Đồng hoa phủ sân: liên tục đổi hướng, mỗi mũi tên rơi vào chỗ vừa đứng.

---

## 2. SEREN — Người dừng đồng hồ
*Trong lúc bạn đứng im, sáu viên đạn đã xếp hàng trước mặt.*

### Thiếu nữ

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Khiên Đồng Hồ** | — | Mỗi 8 đòn thường trúng: đòn kế **ngưng thời** địch 0.6s. Kẻ vừa bị ngưng miễn ngưng 5s (tính cả S4). **Đòn Phép:** mỗi đòn thường thêm 12 +2/cấp +28% SMPT. Địch đang bị ngưng thời: ×1.5 |
| S1 | **Bom Hẹn Giờ** | 8→6 · 45 | Ném 6 đv, nổ sau 1.5s hoặc ngay khi ngưng thời kết thúc: 2 đv, 80→240 +50% SMPT |
| S2 | **Súng Ba Nòng** | 9→7 · 50 | Quạt 5 đv 3 viên, mỗi viên 40→110 +26% SMPT, viên sau cùng mục tiêu 60% |
| S3 | **Tua Lại** | 16→12 · 55 · **+8 Ô Uế** | Về vị trí 2s trước, hồi 40→60% máu vừa mất trong 2s |
| S4 | **Mưa Đạn Thời Gian** | 100/85/70 · 100 · **+30 Ô Uế** | Báo 0.5s quanh 6 đv: ngưng thời 1.2/1.4/1.6s; Seren xếp 12 viên quanh địch, hết giờ cùng bay: tổng 450/675/900 +140% SMPT |

### Phù thủy: Đoàn Rước Đêm
+20 giáp và kháng phép, 6 búp bê nối đuôi theo đúng đường vừa đi.

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Thế Thân** | — | Búp bê cuối chịu thay 40% mỗi đòn (mỗi con 120 +20/cấp máu); chạm búp bê: 30 +5/cấp, chậm 30% |
| W1 | **Kim Đồng Hồ** | 6s | Quét 360° 3 đv, 90→250 +55% SMPT |
| W2 | **Diễu Hành** | 10s | Lao 7 đv, cả đoàn đi theo, ai bị đâm choáng 0.8s |
| W3 | **Giờ Chết** | 14s | Ngưng thời 0.8s kẻ đang trong vòng búp bê |
| **W4** | **Đêm Hành Hình** | 30s | Báo 0.8s: búp bê bày vòng 4 đv quanh địch trong 7 đv, 1.5s bước dần vào. Hết giờ, hai kim khổng lồ khép lại: 500/750/1000 +155% SMPT, choáng 0.8s. Ra khỏi vòng được bằng cách phá 1 búp bê hoặc lướt qua |
| **WP** | **Điểm Danh** | 10s | Gọi lại 2 búp bê đã gãy, rồi **đổi chỗ với búp bê cuối hàng** |

### ⭐ Dạng khác: Kẻ Cắp Bình Minh
*Nếu thế giới không cho người ấy hạnh phúc, thì viết lại thế giới.*
Thanh thành **Chấp Niệm**: mỗi lần ngưng thời trúng +10, S3 +10, S4 +25. Khi hóa: +15 giáp và kháng phép, tốc chạy +10%, hút máu phép 10%. **Seren viết lại thế giới:** chiêu không chỉ gây sát thương mà xoay, gấp, nghiêng cả mảnh sân.

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Thế Giới Của Riêng Tôi** | — | Vòng 5 đv quanh Seren: **hồi chiêu của địch chạy chậm 30%**, Hạt Thanh Tẩy trong vòng tự bay về Seren. Mỗi đòn thường thứ 3 phóng thêm 5 lông kim giờ hình quạt 6 đv, mỗi lông 12 +2/cấp +9% SMPT. Đòn Phép ×1.3 lên địch trong vòng |
| B1 | **Xoay Trang** | 6s | Chọn một vòng sân 2.5 đv trong 7 đv, báo 0.4s, **xoay nửa vòng**: mọi địch, đạn, vật triệu hồi trong đó sang đúng phía đối diện qua tâm, quay lưng lại. 80→220 +50% SMPT. Địch đang lướt hoặc tụ chiêu thì hướng chiêu cũng bị xoay |
| B2 | **Viết Lại** | 10s | Đánh dấu chỗ một địch trong 7 đv đang đứng. 2s sau địch bị **kéo về đúng chỗ đó**: 80→220 +50% SMPT, choáng 0.5s. Có vòng báo trên sàn suốt 2s |
| B3 | **Gấp Sân** | 8s | Chọn một địch hoặc một điểm trong 8 đv, mảnh sân ở giữa **gấp lại**. **Bấm:** Seren tới đó ngay. **Giữ 0.3s:** địch trên đường gấp bị kéo tới cách Seren 2 đv, tối đa 4 đv. Cả hai: 60→170 +40% SMPT |
| B4 | **Đêm Không Sáng** | 1 lần | Báo 0.8s, **cắt rời** mảnh sân 6.5 đv quanh Seren trong 5s, không ai ra vào. Seren cầm trọng lực: **chọn một hướng, đổi được mỗi 1s**, mọi địch bị trượt về đó 1.4 đv mỗi giây; chạm rìa mảnh sân nhận 60/90/120 +18% SMPT, choáng 0.3s, mỗi 1s. Đạn địch đứng khựng giữa không. Hết giờ, 14 lông vũ và số đạn bắt được cùng lao vào: 420/630/840 +130% SMPT, mỗi đạn +5%, tối đa +25% |
| BP | **Búng Tay** | 12s | Địch trong 6 đv **đang lấy đà hoặc đang tụ chiêu** thì bị ngắt và câm lặng 0.7s. Không đang tung chiêu: chỉ chậm 20% 1s |

- Xoay Trang, Gấp Sân, Viết Lại **không bao giờ đặt người lên vực**: chỗ tới không có sàn thì dừng ở mép an toàn. Trọng lực của B4 cũng dừng ở rìa mảnh sân, vì rìa là vách.
- Địch đang không thể cản phá thì không bị xoay, gấp, kéo; vẫn nhận sát thương. Kháng Đẩy giảm quãng Gấp Sân và trọng lực.
- Địch **chống lại trọng lực** được bằng cách chạy ngược hướng: tốc chạy trừ đi 1.4 đv mỗi giây.
- Cột trong vòng Xoay Trang đứng yên. Địch rơi trúng chỗ cột thì đứng cạnh cột.

### Tiến hóa
**Cây thiếu nữ**

| Cấp | Nhánh 1 *(Kim Giây)* | Nhánh 2 *(Thuốc Nổ)* | Nhánh 3 *(Quay Lại)* |
|---|---|---|---|
| **3** | **Nhịp Nhanh:** nội tại cần 6 đòn thay vì 8 | **Bom Đôi:** S1 có 2 lượt | ⭐ **Kẻ Cắp Bình Minh:** không bao giờ hóa phù thủy, đổi sang dạng khác |
| **6** | **Khoảnh Khắc:** đánh kẻ đang bị ngưng +35% sát thương | **Bom Dính:** S1 trúng thì bám người | **Tua Sâu:** S3 về 3s trước và xóa khống chế |
| **9** | **Kẹt Kim:** hết ngưng thời, địch chậm 40% 1.5s | **Đạn Hoa Cải:** S2 bắn 5 viên | **Lướt Giữa Giờ:** sau khi ngưng thời hoặc dùng S3: +30% tốc chạy và tốc đánh 2.5s |
| **12** | **Một Giây Dài:** S4 ngưng thêm 0.3s; đánh thường trong lúc đó xếp thêm đạn, mỗi đòn 1 viên, tối đa 5 viên | **Kho Vũ Khí:** S4 kèm 3 Bom Hẹn Giờ nổ cùng loạt đạn | **Vòng Lặp:** đòn chí tử thì tua về 3s trước, còn ít nhất 20% máu, thanh +50 (dạng ⭐: +25) (1 lần mỗi hiệp) |

**Cây phù thủy — Đoàn Rước Đêm**

| Cấp | Nhánh 1 *(Đoàn Đông)* | Nhánh 2 *(Hành Quyết)* | Nhánh 3 *(Giờ Khắc)* |
|---|---|---|---|
| **6** | **Tùy Tùng Mới:** 8 búp bê | **Kim Sắc:** W1 rộng 3.8 đv | **Trống Dồn:** tốc chạy +15%, W2 choáng 1s |
| **9** | **Gỗ Cứng:** búp bê +60% máu | **Đuổi Cùng:** W2 trúng thì W1 hồi ngay | **Lên Dây Cót:** W3 ngưng 1.1s |
| **12** | **Đám Tang Lớn:** mỗi búp bê gãy nổ 1.5 đv: 50 +8/cấp, chậm 40% | **Lưỡi Rơi Hai Lần:** W4 khép thêm lần nữa sau 0.6s, 50% sát thương | **Đồng Hồ Đứng:** 8s đầu sau khi hóa không tự mất máu |

**⭐ Cây Kẻ Cắp Bình Minh** *(thay cây phù thủy)*

| Cấp | Nhánh 1 *(Chiếm Giữ)* | Nhánh 2 *(Viết Lại)* | Nhánh 3 *(Tội Lỗi)* |
|---|---|---|---|
| **6** | **Lãnh Địa Rộng:** vòng nội tại 6.5 đv | **Nét Bút Nhanh:** B2 chỉ chờ 1.4s | **Trang Rộng:** B1 vòng 3.5 đv |
| **9** | **Bình Minh Trễ:** địch trong vòng còn chậm hồi chiêu 40% | **Viết Hai Dòng:** B2 có 2 lượt | **Gấp Đôi:** B3 có 2 lượt |
| **12** | **Thế Giới Mới:** dạng kéo dài 20s | **Kết Cục Khác:** B2 kéo về còn tua **hồi chiêu vừa dùng** của địch thêm 3s | **Chuộc Tội:** hết dạng ⭐: hồi 15% máu và S3 hồi ngay |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S2 | Súng rút từ khiên đồng hồ | Tia tím xám | Kim số nhỏ |
| S1 | Vặn dây cót | Bom kêu tích tắc, vòng đỏ khép | Nổ tím, bánh răng văng |
| S3 | Khiên quay ngược | Bóng mờ kéo người lùi | |
| S4 | Khiên khép "cạch" | **Cả sân xám**, chỉ Seren có màu; đạn treo giữa không | Màu trở lại, 12 vệt cùng đâm |
| Hóa | Đồng hồ cát cạn | Đoàn búp bê đen bước ra theo nhịp trống | |
| WP, W4 | Gõ gậy trống ba tiếng | Búp bê điểm danh từng con / hai kim khổng lồ xoay về số 12 | Tiếng "tích" cuối, lưỡi khép |
| ⭐ Hóa | Khiên đồng hồ nứt, Seren mỉm cười lần đầu | **Hai cánh ghép từ kim đồng hồ đen** bung ra, trời sân thành lúc rạng đông đứng yên | Kim giây rơi như lông vũ |
| B1 – B3 | Hai ngón tay xoay như vặn kim đồng hồ | Mảng sàn tách ra xoay nửa vòng / nét bút tím vẽ vòng dưới chân địch / sàn gấp lại như trang giấy rồi mở ra | Địch loạng choạng, quay lưng lại |
| B4, BP | Nghiêng bàn tay / búng tay | Mảnh sân tách khỏi thế giới, lơ lửng trong trời đêm, **nghiêng theo hướng tay Seren** / chớp một khung hình âm bản | Mọi thứ cùng rơi / chiêu của địch vỡ vụn |

### Ngoại hình
Khung **Gọn**. Màu `#a7a3c9` / `#1b1836` / `#ffd98a` / tóc bạc tím ngắn trước dài sau `#c4bfe0`.
- 🔑 **Khiên tròn mặt đồng hồ** ở tay trái · áo khoác sĩ quan dài tím than 〰 · súng lục cổ. Ngọc là mặt khóa thắt lưng. **Điệu bộ:** không thừa động tác, liếc đồng hồ.
- **Đoàn Rước Đêm:** cao 3 đv. Mũ phù thủy vành rộng thủng lỗ, thân là đồng hồ quả lắc đi bằng 4 chân gỗ, hai kim dài làm tay; phía sau 6 búp bê gỗ áo đen, mỗi con một nhạc cụ khác.
- **⭐ Kẻ Cắp Bình Minh:** cao 1,75 đv, áo khoác dài đen tím kín cổ tới gót, lót trong là **bầu trời rạng đông** chuyển màu, hai cánh ghép từ 7 kim đồng hồ mỗi bên, găng tay đen, khiên vỡ thành vòng số bay quanh cổ tay. Không dùng thiết kế ác quỷ của bất kỳ phim nào.

**🤖 Tự chơi** — Cự ly 5–5.5 đv. **S1 trước, rồi mới ngưng thời**, để bom nổ đúng lúc hết ngưng. Đếm đòn nội tại để ngắt chiêu tụ của địch. S3 khi vừa mất trên 20% máu trong 2s. S4 khi địch vừa hết chiêu lướt.
- **Phù thủy:** đi vòng quanh địch cho búp bê khép vòng → W3 → W1 → W2. W4 khi địch vừa dùng lướt. WP khi mất từ 2 búp bê hoặc cần thoát.
- **⭐:** luôn giữ địch **trong vòng 5 đv**. B2 lúc địch đang đứng cạnh mép vực hoặc sát tường, rồi đánh cho địch chạy; nó vẫn bị kéo về. B1 khi địch vừa tung chiêu theo hướng, để chiêu bay ngược, hoặc để đổi chỗ địch với góc tường. B3 kéo địch lại khi nó sắp ra khỏi vòng 5 đv, tự tới khi cần bám. Trong B4 đổi hướng trọng lực mỗi khi địch vừa chạy ngược quen hướng. BP giữ cho chiêu tụ hoặc chiêu cuối. B4 khi địch bắn nhiều đạn.
- **Chọn nhánh:** địch có nhiều chiêu tụ, chiêu cuối mạnh thì ⭐; còn lại Nhịp Nhanh.
- **Cấm:** BP khi địch không lấy đà; W3 khi vòng búp bê chưa khép.

**👁 Gặp Seren** — Bom dưới chân thì ra khỏi vòng trước đòn nội tại. S4 báo 0.5s: lướt ra ngoài 6 đv. Phù thủy: phá búp bê. ⭐: đứng **ngoài 5 đv** để hồi chiêu chạy bình thường; thấy vòng tím dưới chân thì dùng chiêu thủ đúng giây thứ 2; đừng tung chiêu theo đường thẳng khi Xoay Trang còn; trong mảnh sân nghiêng thì chạy ngược hướng dốc; đừng tụ chiêu khi Búng Tay còn.

---

## 3. RINNE — Kiếm lượt xuyên tường
*Đâm vào tường, bật ra, xuyên qua người. Rồi lại đâm vào tường phía bên kia.*

### Thiếu nữ

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Hồi Phục** | — | Chiêu trúng hồi 2% máu tối đa, và **+2 Ô Uế** mỗi lần hồi |
| S1 | **Kiếm Lượt** | 7→5 | Lao xuyên 5 đv: 60→180 +60% SMVL. **Chạm tường, cột hoặc Tường Kiếm:** khựng 0.15s rồi được lao ngay lượt nữa, tối đa 3 lượt; lượt sau 65% |
| S2 | **Tường Kiếm** | 12→9 | Cắm tường kiếm rộng 2 đv **sau lưng địch**, 2.5s: tường thật, địch bị đẩy vào vẫn choáng. Ai chạm nhận 40→120 +30% SMVL |
| S3 | **Gạt Nước** | 13→10 | 0.8s né mọi đòn thường, giảm 40% sát thương chiêu; chém trả 60→180 +50% SMVL |
| S4 | **Kiếm Vũ Chiều Tà** | 90/75/60 · **+30 Ô Uế** | 6 lượt chém từ 6 hướng quanh địch trong 5 đv, không thể bị chọn 1.5s: tổng 450/675/900 +170% SMVL |

### Phù thủy: Nhà Hát Tiên Cá
Chậm lại (tốc chạy 3.0), tầm 2.6, +25% sát thương đòn thường.

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Dàn Nhạc** | — | 4 nhạc công ở 4 góc (200 +25/cấp máu), mỗi 2.5s một sóng âm 2 đv: 30 +5/cấp |
| W1 | **Bánh Xe** | 5s | Lăn 9 đv, bật tường 1 lần, 90→250 +60% SMVL, **đẩy 2 đv** |
| W2 | **Đại Kiếm** | 8s | Bổ 4 đv, 120→320 +90% SMVL |
| W3 | **Khúc Cao Trào** | 14s | Mọi nhạc công cùng nổ sóng 4 đv, 80→220, choáng 0.7s |
| **W4** | **Màn Cuối Không Khán Giả** | 30s | Báo 0.6s, 3 vòng sóng âm lan ra 6 đv, cách nhau 0.6s. Mỗi vòng 160/240/320 +55% SMVL, chậm 30%; vòng thứ ba choáng 0.8s. Mỗi vòng có **một khe hở 60°** để né |
| **WP** | **Vung Đũa** | 8s | Gọi lại 1 nhạc công đã gục, và dời mọi nhạc công thành vòng 4 đv quanh địch gần nhất |

### ⭐ Song Tấu: phù thủy ra đánh cùng
*Không còn sợ phần tối của mình nữa. Rinne gọi tên nó, và nó bước ra cầm kiếm.*
Chọn nhánh này thì **Rinne không hóa**. Đầy 100 Ô Uế: gọi **Hiệp Sĩ Nhạc Trưởng** ra bên cạnh, thanh về 0 và ngừng tăng khi hiệp sĩ còn trên sân.

| Hiệp Sĩ Nhạc Trưởng | |
|---|---|
| Máu, thủ | 45% máu tối đa của Rinne, giáp và kháng phép bằng Rinne |
| Ở lại | **16s**, hoặc tới khi gục. Không tự mất máu |
| Tự đánh | Đi theo Rinne trong 4 đv, tầm 2.6, mỗi 1.4s một nhát 45% SMVL |
| Bị đẩy xuống vực | Mất hiệp sĩ, Rinne không sao |
| Lúc xuất hiện | Chém quanh 3 đv: 80 +15/cấp +40% SMVL, choáng 0.5s |

**Mỗi chiêu của Rinne gọi một động tác của hiệp sĩ:**

| Rinne dùng | Hiệp sĩ làm cùng |
|---|---|
| **S1 Kiếm Lượt** | Mỗi lượt lao trúng địch: hiệp sĩ phi tới chém bồi 25→65 +25% SMVL. **Thân hiệp sĩ tính là tường** cho Kiếm Lượt: đâm vào là được lao tiếp |
| **S2 Tường Kiếm** | Hiệp sĩ cắm đại kiếm thành bức tường thứ hai phía đối diện, kẹp địch ở giữa |
| **S3 Gạt Nước** | Hiệp sĩ bước ra chắn: chịu thay 50% sát thương Rinne nhận trong 0.8s |
| **S4 Kiếm Vũ Chiều Tà** | Hiệp sĩ chém xen giữa sáu nhát: tổng thêm 40% sát thương, nhát cuối hất tung 0.6s |
| **P Hoán Vị** *(chỉ có khi hiệp sĩ trên sân, hồi 6s)* | Rinne và hiệp sĩ **đổi chỗ**, cả hai cùng chém 2 đv ở chỗ mới: 40 +8/cấp +30% SMVL |

### Tiến hóa
**Cây thiếu nữ**

| Cấp | Nhánh 1 *(Sóng Dồn)* | Nhánh 2 *(Kiếm Sắc)* | Nhánh 3 *(Song Tấu)* |
|---|---|---|---|
| **3** | **Lượt Kép:** mỗi lượt lao chém 2 nhát, nhát sau 40% | **Kiếm Sắc:** mỗi lượt S1 **trúng tướng** cắm một thanh kiếm ở 1.5 đv sau lưng địch, theo hướng lao. **Kiếm Lượt chạm thanh kiếm là bật tiếp như chạm tường.** Xem luật bên dưới | ⭐ **Song Tấu:** phù thủy ra đánh cùng thay vì hóa |
| **6** | **Vô Ảnh Bộ:** đang lao giảm 50% sát thương nhận | **Bậc Thang Kiếm:** S1 tối đa 4 lượt; lượt sau gây 75% thay vì 65% | **Thủy Lực:** S3 chém trả choáng 0.5s và làm S1 hồi ngay 1 lượt |
| **9** | **Thân Bất Hoại:** nội tại hồi 3.5% | **Rút Kiếm:** hết chuỗi lao, mọi thanh kiếm bay về Rinne, xuyên địch: mỗi thanh 25→65 +15% SMVL | **Đổi Nhịp:** đổi hướng lao giữa hai lượt hơn 90° thì +20% sát thương lượt đó |
| **12** | **Không Hối Tiếc:** dưới 30% máu, S1 không có thời gian khựng và hút máu 15% | **Biển Kiếm:** S2 cắm luôn 3 thanh quanh địch; mỗi lần bật từ kiếm giảm 1s hồi S4 | **Khúc Dạo Đầu:** S4 kết thúc thì S1 và S2 hồi ngay |

**Luật Kiếm Sắc**
- Kiếm sống 4s, tối đa 3 thanh. Địch và đạn đi xuyên qua được; **chỉ Rinne bật được từ kiếm**. Mỗi thanh bật một lần rồi vỡ.
- Kiếm rơi ra ngoài vực hoặc vào tường: cắm ở mép trong, cách mép 0.5 đv.
- Nhờ vậy ở **giữa sân hoặc sàn vực** vẫn lao đủ chuỗi: lượt đầu trúng địch → kiếm mọc sau lưng → chạm kiếm → lao ngược lại xuyên địch → cắm thanh thứ hai ở phía kia.
- Nhánh Rút Kiếm và Biển Kiếm khi **không** có Kiếm Sắc: Biển Kiếm vẫn cho Rinne bật từ 3 thanh của nó; Rút Kiếm thì S1 cắm 1 thanh ở chỗ trúng cuối cùng rồi rút về.
- Lượt đầu trượt thì không có kiếm, chuỗi dừng. Đây là chỗ địch cần né.

**Cây phù thủy — Nhà Hát Tiên Cá**

| Cấp | Nhánh 1 *(Dàn Nhạc)* | Nhánh 2 *(Đại Kiếm)* | Nhánh 3 *(Bánh Xe)* |
|---|---|---|---|
| **6** | **Thêm Ghế:** 5 nhạc công | **Lưỡi Nặng:** W2 dưới 40% máu địch +25% sát thương | **Bật Nhiều Lần:** W1 bật tường 2 lần |
| **9** | **Nhịp Nhanh:** sóng âm mỗi 1.8s | **Vực Sâu:** W2 trúng hồi 8% máu | **Lăn Đôi:** W1 có 2 lượt |
| **12** | **Giao Hưởng:** W3 kéo địch 1.5 đv về giữa trước khi nổ | **Chấp Nhận Bóng Tối:** tự mất máu còn 1% mỗi giây | **Đường Ray Nước:** W1 để vệt nước 3s, phù thủy trên đó +40% tốc chạy |

**⭐ Cây Song Tấu** *(thay cây phù thủy)*

| Cấp | Nhánh 1 *(Hiệp Sĩ)* | Nhánh 2 *(Hòa Nhịp)* | Nhánh 3 *(Một Người)* |
|---|---|---|---|
| **6** | **Giáp Trụ:** hiệp sĩ +50% máu | **Vào Nhịp Sớm:** vào hiệp với 40 Ô Uế | **Chung Hơi Thở:** hiệp sĩ gây sát thương hồi cho Rinne 20% |
| **9** | **Bánh Xe Đồng Hành:** S1 lượt đầu, hiệp sĩ lăn bánh xe cùng hướng: 60→160 +40% SMVL, đẩy 1.5 đv | **Hoán Vị Liên Tục:** P có 2 lượt | **Đỡ Thay:** Rinne chịu đòn chí tử khi hiệp sĩ còn: hiệp sĩ tan, Rinne còn 15% máu (1 lần mỗi hiệp) |
| **12** | **Dàn Nhạc Theo Cùng:** hiệp sĩ kéo theo 2 nhạc công | **Song Kiếm Hợp Bích:** Rinne và hiệp sĩ cùng trúng một địch trong 0.5s: thêm 5% máu tối đa của địch (mỗi 3s) | **Không Rời:** hiệp sĩ ở lại 24s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | Kiếm chĩa thẳng, chân đạp tường | Vệt xanh thẳng tắp, áo choàng thành dải | Vết cắt nước, nốt nhạc văng |
| S2 | Phất áo, kiếm tuôn ra | Hàng kiếm cắm "cheng cheng" | Tường ánh lam |
| S3 | Nghiêng mình | Nước tạt | Tia trả đòn |
| S4 | Trời hoàng hôn, mây cam | 6 vệt đan thành sao | Vết sao nổ trễ |
| Hóa | Một giọt nước mắt rơi | Màn nhung đỏ mở, hiệp sĩ mang đuôi cá | Dàn nhạc nổi lên |
| WP, W4 | Đũa nhạc giơ cao | Nhạc công trượt vào chỗ mới / ba vòng nốt nhạc lan ra | Màn nhung sập xuống |
| Kiếm Sắc | — | Kiếm mọc sau lưng địch "cheng", chân Rinne đạp chuôi | Tia nước hình cung mỗi lần bật |
| ⭐ Gọi hiệp sĩ | Rinne gõ chuôi kiếm vào ngọc | Bóng dưới chân đứng dậy thành hiệp sĩ, hai người chào kiếm nhau | Hai màu lam và đỏ nhung xen nhau |
| P Hoán Vị | Liếc nhau | Hai vệt chéo thành chữ X | Hai nhát nổ cùng lúc |

### Ngoại hình
Khung **Gọn**. Màu `#6fb8ff` / `#10305e` / `#f2f6ff` / tóc xanh biển ngắn, một bím dài 〰 `#3f7fc8`.
- 🔑 Áo choàng trắng một vai 〰 · kiếm lưỡi cong như con sóng · giáp ngực nhỏ hình vỏ sò. Ngọc ở mu bàn tay. **Điệu bộ:** thẳng lưng, chào kiếm; càng đánh càng liều.
- **Nhà Hát Tiên Cá:** cao 3,6 đv. Mũ sắt hiệp sĩ ba khe mắt, thân giáp đen, đuôi cá vải nhung đỏ; một tay cầm đũa nhạc trưởng, tay kia kéo đại kiếm; bốn nhạc công là bóng cắt giấy.
- **⭐ Hiệp Sĩ Nhạc Trưởng** *(Song Tấu)*: bản nhỏ của Nhà Hát Tiên Cá, cao 2,4 đv, giáp đen viền lam thay vì đỏ, không nhạc công, tay trái đặt sau lưng như đang mời nhảy. Ngọc của Rinne nằm ở ngực hiệp sĩ.

**🤖 Tự chơi** — Đứng sao cho **địch nằm giữa mình và tường gần nhất**, cách tường dưới 5 đv. Không có tường thì S2 trước, S1 sau. Chuỗi: S2 → S1 → S1 ngược → S1 → S3 khi địch đánh trả.
- **Có Kiếm Sắc:** không cần tường. Mở bằng S1 thẳng vào địch ở 3–4 đv, trúng thì lao ngược ngay về phía thanh kiếm. S2 để dành cho lúc lượt đầu dễ trượt.
- **Có Song Tấu:** để Ô Uế đầy **trước khi** vào chuỗi. Hiệp sĩ ra thì S2 kẹp → S1 → P đổi chỗ khi địch quay sang đánh Rinne → S4.
- **Phù thủy:** WP dời nhạc công quanh địch → W1 → W2 → W3. W4 khi địch bị nhạc công vây.
- **Chọn nhánh:** sàn vực hoặc ít cột: Kiếm Sắc. Địch đơn mục tiêu mạnh: Song Tấu. Sàn nhiều tường: Lượt Kép.
- **Cấm:** S1 về phía vực khi không có tường, kiếm hoặc hiệp sĩ ở phía đó.

**👁 Gặp Rinne** — Tường Kiếm hiện sau lưng: bước ngang. **Né lượt lao đầu tiên** là phá được Kiếm Sắc. Song Tấu: giết hiệp sĩ hoặc đẩy nó xuống vực, rồi đánh Rinne trong lúc thanh nạp lại. Phù thủy: giết 1–2 nhạc công rồi chạy; W4 thì tìm khe hở.

---

## 4. AURELIA — Ruy băng hỏa mai
*Rót trà, buộc nơ, và một trăm khẩu súng.*

### Thiếu nữ

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Hàng Súng** | — | Mỗi chiêu đặt 1 súng hỏa mai cạnh mình (tối đa 5, 12s, 1 đòn là vỡ). Khi Aurelia đánh thường trúng, súng gần nhất bắn theo: 25 +5/cấp +20% SMPT rồi biến mất. **Đòn Phép:** mỗi đòn thường thêm 8 +1.5/cấp +15% SMPT, có súng hay không cũng được |
| S1 | **Ruy Băng Trói** | 11→8 · 50 | 7 đv: 70→190 +50% SMPT, trói 0.9→1.2s |
| S2 | **Loạt Đạn** | 9→7 · 50 | Mọi súng bắn cùng lúc 8 đv: mỗi súng 45→125 +25% SMPT, viên sau cùng mục tiêu 60%. Không có súng thì gọi 2 khẩu |
| S3 | **Đu Ruy Băng** | 13→10 · 45 | Đu tới tường, cột hoặc điểm trong 5 đv; ruy băng chắn 60→180 +30% SMPT 2s |
| S4 | **Đại Pháo Ruy Băng** | 100/85/70 · 100 · **+35 Ô Uế** | Báo 0.8s, đường 14 đv rộng 2: 550/825/1100 +170% SMPT, **đẩy 3 đv** |

### Phù thủy: Tiệc Trà Cô Đơn
Nhỏ xíu, khó trúng, +25% tốc chạy; tự thân gây ít sát thương.

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Khách Không Được Về** | — | Dây nối với địch 6 đv; đi xa hơn bị kéo lại 1.5 đv (mỗi 2s). Dây chịu 5 đòn thường thì đứt, 4s sau nối lại |
| W1 | **Mời Trà** | 5s | Tách trà nóng 6 đv, 80→220 +55% SMPT, thiêu 3s |
| W2 | **Thị Nữ** | 10s | 3 thị nữ (150 máu) bám địch, chậm 30%, mỗi con nổ 40→110 |
| W3 | **Thắt Nơ** | 13s | Siết dây, kéo thẳng địch vào 2 đv, trói 1.2s, 100→280 +60% SMPT |
| **W4** | **Không Ai Được Về** | 30s | Báo 0.7s, bàn tiệc 4 đv trong 7 đv, 3s. Địch trong đó bị buộc dây vào giữa bàn, ra tới mép thì bị kéo vào 2 đv; mỗi giây 90/135/180 +28% SMPT. Hết giờ, ấm trà khổng lồ úp xuống 2 đv giữa bàn: 260/390/520 +80% SMPT, choáng 0.8s |
| **WP** | **Trốn Vào Ấm** | 10s | 1.2s chui vào ấm trà: không thể bị chọn, trượt được 3 đv, ra ngoài hồi 5% máu tối đa |

### Tiến hóa
**Cây thiếu nữ**

| Cấp | Nhánh 1 *(Đội Súng)* | Nhánh 2 *(Dây Buộc)* | Nhánh 3 *(Đại Pháo)* |
|---|---|---|---|
| **3** | **Hàng Dài:** vào hiệp với 2 súng, súng sống 20s | **Nơ Kéo:** S1 trúng kéo địch lại 2 đv | **Trà Chiều:** mỗi 8s hồi 3% máu và −8 Ô Uế |
| **6** | **Bắn Bồi:** đòn thường gọi 2 súng cùng bắn | **Lưới Ruy Băng:** 2 súng cách dưới 5 đv có dây giăng: chạm vào chậm 40% | **Súng Nặng:** S2 trúng đủ 5 viên choáng 0.6s |
| **9** | **Thao Diễn:** tối đa 8 súng | **Đu Hai Nhịp:** S3 dùng 2 lần, mỗi lần đặt 1 súng ở chỗ cũ | **Kén Ruy Băng:** dưới 25% máu vào kén 1.2s, hồi 12% (1 lần mỗi hiệp) |
| **12** | **Trăm Khẩu:** S2 bắn hai loạt cách 0.4s, loạt sau 45% | **Buộc Chung:** S1 trói luôn mọi địch trong 2 đv quanh kẻ trúng; kẻ bị trói nhận +15% sát thương từ súng | **Đại Pháo Đôi:** S4 bắn phát hai sau 0.6s, 45% sát thương |

**Cây phù thủy — Tiệc Trà Cô Đơn**

| Cấp | Nhánh 1 *(Chủ Tiệc)* | Nhánh 2 *(Dây)* | Nhánh 3 *(Trà Nóng)* |
|---|---|---|---|
| **6** | **Thêm Thị Nữ:** 4 thị nữ | **Dây Bền:** dây chịu 8 đòn | **Trà Sôi:** W1 thiêu 5s |
| **9** | **Bưng Bánh:** thị nữ còn sống hồi cho Aurelia 1% máu mỗi giây mỗi con | **Dây Ngắn:** nội tại nối ở 5 đv, kéo 2 đv | **Đổ Tràn:** W1 để vũng trà 2 đv 3s, chậm 30% |
| **12** | **Tiệc Đông:** W2 có 2 lượt | **Thắt Chết:** W3 kéo rồi đâm vào ấm: thêm 8% máu tối đa của địch | **Mời Mãi:** WP xong thì W1 kế tiếp ném 3 tách |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Bắn một khẩu rồi vứt đi, rút khẩu khác từ váy | Khói trắng | Súng cạnh bắn theo |
| S1 | Cởi nơ cổ | Ruy băng vàng xoắn | Buộc thành nơ trên người địch |
| S2 | Giơ tay "chuẩn bị" | Hàng súng nổ từ trái qua phải | Khói dày |
| S4 | Ruy băng cuộn thành đại pháo, tách trà trên tay | Một cột vàng | Địch bay, Aurelia nhấp trà |
| Hóa | Tách trà rơi vỡ | Người thu lại thành búp bê nhỏ | Bàn tiệc hiện khắp sàn |
| WP, W4 | Nắp ấm mở | Búp bê nhảy vào ấm, ấm trượt lạch cạch / khăn trải bàn phủ ra sàn | Ấm khổng lồ úp "ầm", hơi trà bốc |

### Ngoại hình
Khung **Cao**. Màu `#ffcf5a` / `#7a4a10` / `#fffaf0` / tóc vàng mật tết vòng quanh đầu `#e8b84a`.
- 🔑 **Ruy băng vàng** từ hai cổ tay luôn uốn lượn 〰 · mũ nồi có lông chim · váy dài nâu phồng như chuông (rút súng từ đây). Ngọc trên mũ. **Vũ khí:** hỏa mai trắng khảm vàng 1,4 đv. **Điệu bộ:** quý phái, luôn có một tách trà.
- **Tiệc Trà Cô Đơn:** chỉ cao 0,9 đv. Búp bê vải đầu là **ấm trà** úp ngược, hai mắt cúc áo, thân cuộn từ ruy băng, một sợi dây vàng nối tới địch; thị nữ là tách trà có chân.

**🤖 Tự chơi** — Cự ly 5 đv. Gom 4 súng → S1 trói → S2 → S4. **S4 chỉ bắn vào địch đang bị trói**, ưu tiên khi sau lưng nó là vực hoặc tường. S3 đu khi bị áp sát.
- **Phù thủy:** chạy vòng ngoài, để dây và thị nữ làm việc. W4 khi dây đang nối, rồi W3 ngay khi địch bị kéo vào giữa bàn. WP để né chiêu lớn, không dùng để chạy suông.
- **Chọn nhánh:** Hàng Dài mặc định; địch cơ động thì Nơ Kéo; địch áp sát mạnh thì Trà Chiều.

**👁 Gặp Aurelia** — Đánh vỡ súng mỗi khi tiện. Dưới 2 súng là lúc lao vào. Phù thủy: đánh **đứt dây trước**, rồi đi xa. Trong bàn tiệc: đứng ở **rìa** để không dính ấm úp giữa bàn.

---

## 5. KURENA — Thương xích đỏ
*Ăn vặt, ném móc, lao vào. Chiến đấu một mình cũng chẳng sao.*

### Thiếu nữ

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Ăn Vặt** | — | Mỗi 8s cắn một miếng, hồi 2% máu. Đòn thứ 3 thành roi xích 3.5 đv, chậm 25% |
| S1 | **Móc Xích** | 11→8 · 45 | Ném móc 7 đv. Trúng địch: bay tới, 70→190 +60% SMVL, choáng 0.4s. Trúng tường hoặc cột: đu tới đó |
| S2 | **Thương Trận** | 9→7 · 50 | Báo 0.5s, 5 ngọn giáo trồi trong 2.5 đv quanh điểm 6 đv: 80→220 +65% SMVL, chậm 35% |
| S3 | **Rào Xích** | 15→11 · 55 | Rào quanh mình 2.5 đv trong 2s: chặn đạn; địch chạm rào nhận 50→150, **đẩy 2 đv** theo phía nó đứng |
| S4 | **Đại Thương Hồng Liên** | 90/75/60 · 100 · **+30 Ô Uế** | Báo 0.8s, 2.5 đv dưới chân địch: 530/780/1030 +180% SMVL, hất tung 0.9s |

### Phù thủy: Kỵ Sĩ Đèn Lồng
Cưỡi ngựa, tốc chạy 4.4, tầm 2.8.

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Vệt Lửa** | — | Đường phi để lửa 2s, 20 +4/cấp mỗi giây |
| W1 | **Xung Phong** | 6s | Phi 8 đv, giáo đâm 110→290 +90% SMVL, **đẩy 3 đv** |
| W2 | **Phân Ảnh Kỵ** | 11s | 2 bóng kỵ sĩ phi chéo qua địch, mỗi cái 60→160 |
| W3 | **Đèn Lồng Đỏ** | 13s | Ném đèn, 3 đv cháy 4s, tổng 120→320, địch trong đó giảm 40% hồi máu |
| **W4** | **Đoàn Kỵ Binh Đỏ** | 30s | Báo 0.9s một dải rộng 5 đv, dài 14 đv. Năm kỵ sĩ lửa phi qua: 500/740/980 +175% SMVL, **đẩy 3 đv** theo hướng phi, để lửa 3s |
| **WP** | **Dựng Vó** | 8s | Ngựa dựng lên, đổi hướng ngay lập tức: giẫm 2 đv, 50 +10/cấp +30% SMVL, choáng 0.5s. W1 kế tiếp trong 3s +25% sát thương |

### Tiến hóa
**Cây thiếu nữ**

| Cấp | Nhánh 1 *(Thợ Săn)* | Nhánh 2 *(Rừng Giáo)* | Nhánh 3 *(Độc Hành)* |
|---|---|---|---|
| **3** | **Móc Nhanh:** móc bay nhanh hơn 35%, xa 8 đv | **Roi Dài:** roi xích 4.5 đv, mỗi 2 đòn thay vì 3 | **Ăn No:** ăn vặt hồi 3.5% |
| **6** | **Móc Giật:** giữ S1 để **kéo địch về** thay vì bay tới | **Mười Ngọn:** S2 rộng 3.5 đv | **Gai Rào:** rào kéo dài 3s, giảm 20% sát thương nhận khi đứng trong |
| **9** | **Thương Liên Hoàn:** S1 trúng thì S2 hồi ngay | **Giáo Còn Đó:** giáo của S2 đứng lại 2s thành vật cản; đẩy địch vào thì tính đập tường | **Một Mình Cũng Được:** không có đồng minh trong 6 đv: +10% sát thương, giảm 10% sát thương nhận |
| **12** | **Dây Xích Sinh Tử:** S1 trúng nối xích 4s, địch không đi xa quá 5 đv khỏi Kurena | **Vườn Sen Đỏ:** S4 nở thêm 4 hoa quanh, mỗi hoa 35% sát thương | **Hy Sinh Cuối:** đòn chí tử thì **hóa phù thủy ngay**, bất kể Ô Uế, hồi 30% (1 lần mỗi hiệp) |

**Cây phù thủy — Kỵ Sĩ Đèn Lồng**

| Cấp | Nhánh 1 *(Kỵ Binh)* | Nhánh 2 *(Lửa)* | Nhánh 3 *(Bóng)* |
|---|---|---|---|
| **6** | **Đường Dài:** W1 phi 10 đv | **Vệt Đậm:** vệt lửa sống 3.5s | **Ba Bóng:** W2 có 3 bóng kỵ sĩ |
| **9** | **Hai Vòng:** W1 có 2 lượt | **Lửa Bám:** đứng trong lửa giảm 50% hồi máu | **Đổi Ngựa:** bấm lại W2 trong 2s để đổi chỗ với một bóng |
| **12** | **Càng Phi Càng Mạnh:** mỗi 5 đv đã chạy, W1 kế +8% sát thương, tối đa +40% | **Đèn Trời:** W3 ném 3 đèn | **Đêm Hội Tàn:** tự mất máu còn 1.2% mỗi giây |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Que bánh trên miệng | Giáo hai nhịp, nhịp ba tách đốt thành roi | Tia đỏ |
| S1 | Xoay xích | Xích bay "xoảng" | Người lướt theo xích |
| S2 | Cắm giáo xuống | Giáo mọc từ sàn | Hoa sen đỏ nhỏ |
| S3 | Vung tròn | Lưới xích hình thoi | Tia lửa |
| S4 | Chắp tay | Giáo khổng lồ trồi | Sen lửa nở |
| Hóa | Cắn nốt miếng cuối | Ngựa lửa, đầu là ngọn đèn | Tiếng vó |
| WP, W4 | Dây cương giật | Ngựa giấy dựng hai chân / năm bóng đèn lồng xếp hàng ở rìa sân | Tàn lửa hình cánh sen |

### Ngoại hình
Khung **Gọn**. Màu `#e8443a` / `#4a0f0c` / `#ffd08a` / tóc đỏ gạch ngắn dựng `#b8362a`.
- 🔑 **Giáo tách đốt** nối xích 2,3 đv · áo khoác da đỏ dài xẻ sau 〰 · que bánh ngậm miệng. Ngọc ở cổ. **Điệu bộ:** vác giáo ngang vai, ngáp, rồi bùng nổ.
- **Kỵ Sĩ Đèn Lồng:** cao 3,2 đv kể cả ngựa. Ngựa bằng giấy dán đỏ, khung tre lộ ra, bụng có lửa; người cưỡi áo choàng rộng, **đầu là đèn lồng**; giáo dài 3 đv.

**🤖 Tự chơi** — Tìm góc móc 5–7 đv không bị cột chắn. Chuỗi: S1 → đánh thường ×3 → S2 dưới chân → S4 khi địch bị chậm. S3 lúc địch bắn đạn lớn, hoặc khi địch đứng giữa mình và vực.
- **Phù thủy:** phi ngang qua, không đứng lại; W1 theo hướng ra tường hoặc vực. W1 trượt thì WP quay đầu rồi W1 lượt sau. W4 chọn hướng có vực phía sau địch.
- **Chọn nhánh:** Solo mặc định cột Độc Hành; địch bắn xa thì cột Thợ Săn; Võ Đài thì cột Rừng Giáo.

**👁 Gặp Kurena** — Cột chặn được móc. Đang có rào: đứng ngoài. Kỵ sĩ phi thẳng: bước ngang phút chót, nhưng **chờ Dựng Vó dùng rồi** mới phản công. W4: chạy ngang ra khỏi dải 5 đv.

---

## 6. MOCHI — Kèn kẹo ngọt
*Không đánh giỏi, nhưng ai đứng cạnh Mochi cũng đánh giỏi hơn. Làm lại toàn bộ thành tướng hỗ trợ.*

### Thiếu nữ

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Kẹo Chia Phần** | — | Mỗi 4s, và mỗi khi dùng chiêu, rơi 1 viên kẹo cạnh Mochi (tối đa 5, sống 8s). Mochi hoặc đồng minh nhặt: hồi 25 +5/cấp +2.5% máu tối đa, **+12% tốc đánh và +8% tốc chạy 4s**; Mochi nhặt thì thêm −4 Ô Uế. Địch giẫm lên thì vỡ. **Đòn Phép:** mỗi đòn thường thêm 5 +1/cấp +10% SMPT |
| S1 | **Khúc Kèn Vui** | 9→7 · 45 | Thổi kèn, bầy kẹo chạy theo dải 7 đv rộng 1.5. Phe mình được chạm: **+12→24% sát thương** 4s. Địch: 45→125 +30% SMPT, chậm 25% 1.2s. Mochi luôn tự nhận nửa phần buff |
| S2 | **Bong Bóng Ôm** | 14→10 · 55 | Bọc mình hoặc đồng minh trong 7 đv: khiên 90→230 +45% SMPT +8% máu tối đa 3s, **không bị đẩy, kéo** khi khiên còn. Bong bóng vỡ hoặc hết giờ: đẩy địch trong 2 đv ra 1 đv |
| S3 | **Kẹo Dẻo Nhún** | 13→10 · 45 | Nhún 3.5 đv, chỗ cũ để đệm dẻo 2 đv 4s. Phe mình bước lên được **bật nhảy 3 đv** theo hướng đang đi (mỗi người 1 lần mỗi đệm). Địch: chậm 35% |
| S4 | **Đại Tiệc Bánh Ngọt** | 100/85/70 · 100 · **+20 Ô Uế** | Đặt bánh kem 4 đv, 5s. Phe mình trong vùng: hồi 5/6/7% máu tối đa mỗi giây, +20/30/40% tốc đánh và sát thương. Địch: chậm 25%. Hết tiệc bánh nổ 220/330/440 +75% SMPT |

**Yếu ở đâu:** không choáng, không trói, sát thương thấp nhất nhóm thiếu nữ, máu mỏng.

### Phù thủy: Rắn Bánh Ngọt
Dài 5 đv, tốc chạy 3.7. Đánh vào **thân** nhận 50%, đánh vào **đầu** nhận đủ. **Tự mất máu 1.5% mỗi giây** thay vì 2%.

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Vụn Bánh** | — | Mỗi 3s rơi một miếng bánh từ thân: phe mình nhặt hồi 3% máu tối đa và +10% sát thương 4s. Bản thân cắn trúng tướng thì rơi thêm 1 miếng |
| W1 | **Cắn** | 5s | Lao đầu 4 đv: 85→230 +50% SMPT. Địch đang bị chậm: ×1.25 |
| W2 | **Cuộn Tròn** | 12s | Thân khép vòng 3 đv trong 2.5s. Phe mình trong vòng **giảm 30% sát thương nhận**, đạn địch bị thân chặn. Địch chạm thân: chậm 45%. Solo: đầu rắn nằm trong vòng, hưởng mức giảm |
| W3 | **Phun Kem** | 9s | Nón 5 đv. Địch: 55→150 +35% SMPT, giảm tầm nhìn 1s. Phe mình: khiên 60→160 +30% SMPT +5% máu tối đa 3s |
| **W4** | **Bụng Bánh Ấm** | 30s | Nuốt một đồng minh trong 3 đv, 2s: người đó không thể bị chọn, hồi 25/32/40% máu tối đa, rồi được phun ra 5 đv theo hướng chọn với +30% tốc chạy 3s. **Solo:** rắn tự cuộn kín 2s, không thể bị chọn, hồi 18/25/32%, rồi bung ra 220/330/440 +70% SMPT, đẩy địch trong 3 đv ra 2 đv |
| **WP** | **Lột Xác** | 12s | Miễn sát thương 0.5s, xóa khống chế, trườn tới 3 đv, để lại vỏ rắn 5 đv làm vật cản 2s |

### Tiến hóa
**Cây thiếu nữ**

| Cấp | Nhánh 1 *(Nhạc Trưởng)* | Nhánh 2 *(Vú Em)* | Nhánh 3 *(Một Mình Vẫn Ngọt)* |
|---|---|---|---|
| **3** | **Kèn To:** S1 rộng 2.5 đv, buff kéo dài 5.5s | **Kẹo Sữa:** kẹo hồi thêm 1.5% máu tối đa | **Phần Của Mình:** Mochi tự nhận **đủ** buff S1 |
| **6** | **Nhịp Dồn:** người đang có buff S1 còn +15% tốc đánh | **Bong Bóng Kép:** S2 bọc thêm một người nữa trong 4 đv, 60%. Solo: khiên +25% | **Kẹo Cay:** địch giẫm kẹo: 35 +7/cấp +15% SMPT, chậm 30% |
| **9** | **Bật Cao:** đệm S3 bật xa 4.5 đv, đáp xuống +15% sát thương 2s | **Vỏ Kẹo:** S2 còn nguyên lúc hết giờ thì phần khiên còn lại thành 50% máu hồi | **Ăn Vụng:** cứ nhặt 5 kẹo: đòn thường kế +100% Đòn Phép, choáng 0.5s |
| **12** | **Dạ Tiệc Âm Nhạc:** S4 di chuyển theo Mochi | **Tiệc Không Tàn:** S4 dài 7s; ai trong vùng dưới 25% máu được hồi gấp rưỡi | **Bánh Khổng Lồ:** S4 có thể **lăn đi** 8 đv khi hết giờ: 200/300/400 +70% SMPT, đẩy 2 đv |

**Cây phù thủy — Rắn Bánh Ngọt**

| Cấp | Nhánh 1 *(Che Chở)* | Nhánh 2 *(Cho Ăn)* | Nhánh 3 *(Đói)* |
|---|---|---|---|
| **6** | **Vảy Đường:** thân chỉ nhận 40% sát thương | **Bánh Nhiều Lớp:** miếng bánh hồi 4.5% | **Răng Kẹo:** W1 +20% sát thương |
| **9** | **Cuộn Rộng:** W2 vòng 4 đv | **Kem Đầy:** W3 khiên +30% | **Cắn Hai Lần:** W1 có 2 lượt |
| **12** | **Ở Trong Này An Toàn:** W4 hồi 20s | **Chia Hết Cho Bạn:** máu rắn tự mất được hồi lại cho đồng minh trong 6 đv. Solo: tự mất máu còn 0.8% | **Hàm Đói:** W1 kết liễu kẻ dưới 6% máu, hồi 10% máu |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Phồng má | Một nốt nhạc kẹo bay | Dính siro hồng |
| S1 | Nhón chân thổi kèn dài | Bầy kẹo có chân chạy thành hàng | Phe mình: hào quang nốt nhạc; địch: dính siro |
| S2 | Thổi bong bóng | Bong bóng ôm lấy người | Vỡ "bốp", tung kim tuyến |
| S3 | Kẹo dẻo dưới chân | Nảy vút | Đệm rung, ai bước lên cũng nảy |
| S4 | Rung chuông bàn tiệc | Bánh kem mọc ba tầng, nến thắp | Hết tiệc: kem bắn tung |
| Hóa | Nuốt cả viên ngọc | Miệng búp bê mở, rắn chui ra | Cười, răng nhọn |
| W1 – W3 | Cổ rụt lại | Vồ / thân khép vòng / phồng má phun | Vụn bánh văng, phe mình có viền kem |
| W4, WP | Há to / vỏ nứt dọc lưng | Bụng phồng sáng ấm, người bên trong ló mặt / trườn khỏi vỏ | Phun ra kèm kim tuyến |

### Ngoại hình
Khung **Nhỏ**. Màu `#ff9ec8` / `#5a1e3e` / `#fff0b8` / tóc nâu sô-cô-la hai búi `#6a3a2a`.
- 🔑 **Kèn** loa hoa hình kẹo ốc quế · áo choàng như vỏ kẹo thắt nút 〰 · mũ bánh kem có anh đào (ngọc). Quần phồng, giày to. **Điệu bộ:** nhón chân, phồng má.
- **Rắn Bánh Ngọt:** dài 5 đv, thân bánh cuộn tím chấm bi, cổ áo diềm, mặt búp bê trắng hai má đỏ; mở miệng mới thấy răng kẹo vỡ.
- Đang được Mochi buff: nốt nhạc hồng bay quanh vũ khí người đó, địch nhìn là biết.

**🤖 Tự chơi**
- **Solo:** S1 rồi đánh thường, nhặt kẹo đều để giữ tốc đánh, S2 khi địch xả chiêu, S4 đặt dưới chân mình khi địch **buộc phải vào** hoặc khi mình dưới 60% máu. Chọn cột **Một Mình Vẫn Ngọt**.
- **Võ Đài:** đứng sau đồng minh 2–3 đv. S1 trước khi bạn vào chuỗi, S2 cho người sắp bị đẩy hoặc bị dồn, thả S3 trên đường bạn đuổi hoặc rút. Chọn cột Nhạc Trưởng khi bạn là người gây sát thương, Vú Em khi bạn đỡ đòn.
- **Phù thủy:** W2 ôm đồng minh → W3 → W4 cứu người dưới 35% máu. Solo: W3 làm chậm → W1, WP để thoát, W4 khi dưới 30% máu.
- **Cấm:** S4 lúc đang bị đuổi ra khỏi vùng; S2 lên người không bị đe dọa.

**🤝 Võ Đài** — Vai Bảo kê. Hợp nhất với Đấu Sĩ và Xạ Thủ đánh thường nhiều.
**👁 Gặp Mochi** — Giẫm kẹo. **Đẩy hoặc ép Mochi ra khỏi bánh kem**, vì ngoài vùng thì buff mất. 2v2: đánh Mochi trước, vì mỏng nhất. Phù thủy: đánh vào đầu, đừng tốn chiêu vào thân.

---

# TƯƠNG TÁC GIỮA CÁC THIẾU NỮ
Chỉ là lời thoại và hình, **không cộng chỉ số**.

| Cặp | Khi gặp |
|---|---|
| Mira ⭐ và Seren ⭐ | Nửa sân nhuộm rạng đông trắng, nửa sân tím. "Cậu ở đây." – "Tớ sẽ không để cậu đi nữa." |
| Rinne và Kurena | Kurena ném cho Rinne một que bánh. Hạ nhau thì để lại que bánh trên sàn |
| Aurelia và Mochi | Aurelia rót hai tách trà, Mochi đặt bánh lên bàn |

---

# BÀI THỬ
**Luật chung**
1. Thanh lên 100 khi đang choáng: hóa ngay, hết choáng.
2. Hóa phù thủy trước cấp 6: W4 bị khóa. Từ cấp 6: W4 dùng được sau 4s.
3. Phù thủy không bị ai đánh: máu tụt 2% mỗi giây rồi dừng ở 1, không tự chết.
4. Cấp 12: người chơi có 4 nhánh thiếu nữ và 3 nhánh phù thủy.
5. Bị đẩy xuống vực ở mọi dạng: chết.

**Mira, Seren**
6. Chọn ⭐, thanh đầy: ra dạng mới, sau 14s trở lại thiếu nữ với thanh 0, không mất máu theo thời gian. Đầy lần nữa: hóa lần nữa.
7. Mira dùng L4 ở giây thứ 3 của dạng: báo 1s, đồng hoa 5s, dạng kết thúc khoảng giây 11. Không có Mũi Tên Cuối mà dạng dài hơn 11s là lỗi.
8. Seren B2 đánh dấu địch, địch lướt đi 6 đv: đúng 2s sau bị kéo về chỗ cũ. Chỗ cũ đã sập thành vực: kéo tới mép an toàn gần nhất.
9. Địch đang tụ chiêu, Seren bấm BP: chiêu bị ngắt. Địch chỉ đang đi bộ: không câm lặng.
   - Seren B1 lên địch đang lao thẳng về phía mình: địch sang phía đối diện và lao ra xa.
   - Mira trồng vườn trên ô vực: đi qua được 8s; hết 8s ai đang đứng trên đó về mép an toàn, không chết.

**Rinne**
10. Kiếm Sắc, giữa sân trống: S1 trúng địch → kiếm mọc sau lưng → lao chạm kiếm → lao ngược lại. Đủ 3 lượt mà không cần tường.
11. Lượt đầu trượt, không có tường: chuỗi dừng ở 1 lượt.
12. Song Tấu, thanh đầy: Rinne vẫn là thiếu nữ, hiệp sĩ hiện ra và ở lại 16s. S1 đâm vào hiệp sĩ thì được lao tiếp.
13. Hiệp sĩ gục: thanh bắt đầu tăng lại từ 0.

**Aurelia, Kurena, Mochi**
14. Aurelia W4: địch đi ra tới mép bàn bị kéo vào 2 đv; đứng ở mép lúc hết giờ thì không trúng ấm.
15. Kurena có Hy Sinh Cuối, chết ở 10 Ô Uế: hóa phù thủy với 30% máu. Chết lần nữa: chết hẳn.
16. Mochi S1 cấp 5 chạm đồng minh: đồng minh +24% sát thương, Mochi +12%.
17. Mochi phù thủy đấu 1v1 bấm W4: tự cuộn kín, hồi máu, không báo lỗi thiếu mục tiêu.

**Trận đấu**
18. Mỗi tướng đấu 50 trận với 6 tướng mẫu, tính riêng từng nhánh cấp 3, báo tỉ lệ thắng. Mochi đấu 1v1 được phép thấp hơn, khoảng 42–48%, vì mạnh ở 2v2.
