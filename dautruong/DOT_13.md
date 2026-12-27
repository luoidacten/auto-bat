# ĐỢT 13 — Antony, Cassia

> Tài liệu ý tưởng, **không có code**. File này có đủ: chỉ số, chiêu, luật chạy từng bước, nhánh, hoạt ảnh, ngoại hình, cách AI chơi, bài thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `200/300/400` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. "Hồi 7→5 · 40" là hồi chiêu giây và mana. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng. Khiên = giáp ảo.
> Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Rớt vực là chết ngay, không gì cứu được.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Antony** | Pháp Sư Dồn Dame | 1400 +160 | 53 +2.8 | 25 +3.6 | 30 +1.5 | 0.70 +1.8% | 3.4 | 5.5 | Mana 480 +55 | `#ffc53a` |
| **Cassia** | Đấu Sĩ PT | 1550 +170 | 54 +2.9 | 28 +3.8 | 31 +1.8 | 0.68 +2.5% | 3.45 | 2.2 | Bể Máu | `#b3122e` |

---

## 1. ANTONY — Hunter 2, Ngọn Giáo Hoàng Kim
*Vàng lỏng chảy dưới chân, giáo vàng mọc lên theo ý muốn. Bốn cây trúng thì tám cây mọc, tám cây trúng thì mười sáu. Antony không hỏi có giết được không, chỉ hỏi cần bao nhiêu cây.*

> **Cách chơi trong ba câu:** gọi giáo, ném trúng từ **một nửa** trở lên thì được gọi tiếp ngay với **số giáo gấp đôi số cây vừa trúng**, không có giới hạn. Mỗi cây tốn mana, nên **mana chính là sức mạnh**. Giáo đang đứng và vũng vàng trên sàn là nhiên liệu cho chiêu cuối.

### Nội tại
| Nội tại | Tác dụng |
|---|---|
| **Linh Lực Cuồn Trào** | Tự hồi **2% mana tối đa mỗi giây** *(tướng khác: 1%)*. Mana nhận từ **mọi nguồn được nhân 1.5**: mana tối đa trên trang bị, mana hoàn lại, mana đồng đội cho |
| **Đồng Phân Kiêu Ngạo** | Mỗi 100 **mana cộng thêm** *(phần trang bị cho, sau khi đã nhân 1.5)*: **+5 SMPT**. Đánh thường là **sát thương phép**: 100% SMVL +15% SMPT, vẫn chí mạng được |
| **Kiêu Ngạo** *(bị động của S1)* | Mọi sát thương của Antony đau hơn lên kẻ thấp máu: tăng đều theo máu đã mất, **tối đa +25%** khi địch còn 30% máu. **Kẻ bị giáo S1 giết trả lại 60% mana** đã tốn cho cả chuỗi giáo đang chạy *(vật triệu hồi: 20 mana)* |

### Ba chiêu, chiêu phụ và chiêu cuối
| Ô | Tên | Hồi · Mana | Tác dụng |
|---|---|---|---|
| **S1** | **Ngọn Giáo Hoàng Kim** | 7→5s · **10 mỗi cây** | Gọi **3/3/4/4/5** cây giáo từ mặt đất lên quanh mình, đứng chờ 6s. **Đánh thường:** ném một cây, tầm 6.5 đv. **Bấm lại:** chọn hướng, ném **toàn bộ** giáo còn lại, bay 8 đv. Mỗi cây: 18→40 +10% SMPT |
| **S2** | **Trồi Lên** | 14→11s · 70 | Phủ vàng lỏng lên vùng bán kính 2.2 đv trong tầm 7 đv, chậm 25%. **Sau 1s**, hàng ngàn ngọn giáo vàng trồi lên: 80→210 +75% SMPT. Để lại **vũng vàng 2s**: chậm 30%, 15→30 +6% SMPT mỗi giây. **Mỗi cây giáo S1 trúng tướng giảm hồi S2 0.25/0.4/0.6/0.8/1s** |
| **S3** | **Bộ Ảnh Pháp** | 14→10s · 40 | Lướt lùi 3.5 đv, để lại bóng vàng ở chỗ cũ. Nhận khiên 60→180 +40% SMPT trong 2.5s. **Cứ 10 cây giáo S1 trúng tướng thì S3 hồi ngay** |
| **P** | **Ràng Buộc** | 10s · 30 | Mọi vùng vàng lỏng trên sàn **hóa cứng 0.9s**, **trói chân** kẻ đang đứng trong đó. Các vùng đó được kéo dài thành còn **3s** |
| **S4** | **Ngọn Giáo Bình Minh — TUYỆT DIỆT** | 110/95/80s · 120 | Lướt lùi 3 đv rồi tụ lực 1–2.5s: **miễn khống chế, miễn đẩy, giảm 50% sát thương nhận**. Hút hết giáo và vũng vàng trên sân vào một ngọn giáo, rồi ném xuyên 14 đv: 320/470/620 +90% SMPT |

### S1 — Chuỗi giáo không giới hạn
**x là số giáo gọi lên.** Chốt sổ khi cây cuối cùng đã trúng, trượt hoặc hết giờ:
| Kết quả | Chuyện gì xảy ra |
|---|---|
| Trúng **từ một nửa** số giáo trở lên | S1 **hồi ngay**. Lần gọi kế: **x = số cây vừa trúng × 2**, không có trần, không thấp hơn số gốc |
| Trúng dưới một nửa | S1 vào hồi chiêu. Lần gọi kế về số gốc |

*Ví dụ:* gọi 4, trúng 4 → gọi 8, trúng 6 → gọi 12, trúng 5 → đứt chuỗi, lần sau về 4.

**Mana:** 10 mỗi cây. 4 cây tốn 40, 8 cây 80, 16 cây 160, 32 cây 320, 64 cây 640. **Không đủ mana thì gọi được bao nhiêu cây hay bấy nhiêu**, và số đó thành x. Dưới số gốc thì không gọi được.

**Sát thương khi nhiều cây trúng cùng một người trong một lượt gọi:**
| Cây thứ | 1–4 | 5–8 | 9–16 | 17–32 | 33–64 | Từ đó trở đi |
|---|---|---|---|---|---|---|
| Mỗi cây gây | 100% | 50% | 25% | 12% | 6% | Mỗi lần gấp đôi số cây lại giảm một nửa |

Số giáo tăng gấp đôi thì sát thương tăng thêm một nấc đều nhau. Giáo nhiều vô hạn vẫn được, mà không có lượt nào bốc hơi địch từ đầy máu. **Mọi cây vẫn được đếm đủ** để tính x, hồi S2, S3 và nạp S4.

### S4 — nạp bằng gì
| Hút vào | Sát thương | Kích cỡ |
|---|---|---|
| Mỗi cây giáo S1 **đang đứng** *(gọi rồi chưa ném)* | +5% | +4% |
| Mỗi cây giáo S1 **ném trượt**, còn cắm trên sàn 3s | +5% | +4% |
| Mỗi vùng vàng lỏng | +15% | +12% |

- Ngọn giáo gốc rộng 1.4 đv. Tối đa **+100% sát thương**, tức 640/940/1240 +180% SMPT, và **rộng 3.5 đv**.
- Xuyên mọi tướng, tường, cột và vật triệu hồi. Phá luôn công trình của địch trên đường bay.
- **Cái giá:** ném xong Antony đứng yên 0.8s, không còn miễn nhiễm. Giáo đã hút là mất, chuỗi S1 về số gốc.

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Mở chuỗi** | S2 lên người địch → P trong lúc còn cảnh báo: địch bị trói, chắc chắn ăn giáo trồi lên → S1, ném hết khi địch còn bị trói → S1 gấp đôi |
| **Giữ chuỗi** | S1 → ném hết ở cự ly 3–4 đv → S1 → … Mỗi lượt lại rút ngắn S2 và S3 |
| **Bắn dè** | S1 → đánh thường từng cây khi địch còn chiêu lướt, đủ một nửa rồi mới ném hết |
| **Bị áp sát** | S3 lùi → S2 xuống chỗ địch đuổi tới → P trói |
| **Tuyệt Diệt** | S2 → S1 gọi thật nhiều, **không ném** → P trói → S4 hút tất cả, ném thẳng |

### Luật chạy
1. **Một lượt gọi** là từ lúc bấm S1 tới khi cây cuối cùng xong việc. Cây ném bằng đánh thường và cây ném đồng loạt tính chung một lượt.
2. "Một nửa" làm tròn lên: 3 cây cần 2, 5 cây cần 3. Chỉ trúng **tướng** mới đếm. Vật triệu hồi, ảo ảnh chặn giáo nhưng không đếm. Trúng khiên hoặc bị giảm sát thương vẫn đếm; bị chặn hẳn hoặc né thì không.
3. Mỗi cây dừng ở tướng đầu tiên trúng. Võ Đài: trúng ai cũng đếm, và bậc giảm sát thương tính riêng từng người.
4. **Ném đồng loạt:** mỗi đợt tối đa 8 cây bay song song thành hàng rộng 1.6 đv, các đợt cách nhau 0.06s. Từ 33 cây trở lên thì gộp đợt sao cho cả lượt ném không quá 0.5s. Hướng chốt lúc bấm. Bay 16 đv/giây, dừng ở tường, bay qua được vực.
5. **Đánh thường ném giáo:** gây đủ sát thương đánh thường **cộng** sát thương cây giáo. Hết giáo thì đánh thường bằng tia vàng, tầm 5.5.
6. Còn giáo mà hết 6s: giáo rơi xuống, tính là trượt. Đang bị choáng thì đồng hồ 6s dừng lại. Cây ném trượt nằm trên sàn 3s, không chặn đường, chỉ để S4 hút.
7. **Chuỗi nhớ 8s.** Quá 8s không gọi giáo thì x về số gốc. Hồi ngay của S1 không tính lại trang bị theo kiểu "dùng chiêu mới"; mỗi lượt gọi tính là một lần dùng chiêu.
8. **Trâm Sao** *(hoàn 60% mana khi chiêu trúng)*: với S1 chỉ tính trên **số cây gốc**, rồi nhân 1.5. Không có luật này thì chuỗi giáo gần như miễn phí.
9. **Giảm hồi S2:** đếm mọi cây S1 trúng tướng. Hai lần dùng S2 vẫn phải cách nhau ít nhất **3s**. Giáo trồi lên của S2 không phải giáo S1, không đếm vào đâu cả.
10. **Bộ đếm 10 cây của S3:** đếm dồn qua nhiều lượt, dư thì giữ lại. S3 đang sẵn sàng thì bộ đếm dừng ở 10 và dùng ngay khi S3 vừa vào hồi. Lướt lùi là lùi **ra xa địch gần nhất**; tự điều khiển thì theo hướng chọn. Dừng ở mép vực và tường.
11. **Ràng Buộc:**
    - Dùng được cả lúc S2 đang trong 1s cảnh báo lẫn lúc đã thành vũng. Không có vùng vàng nào thì không bấm được.
    - Mỗi lần bấm trói mỗi địch một lần, dù đứng trong nhiều vùng. Kẻ đi vào sau khi vùng đã cứng thì không bị trói.
    - Bấm lúc cảnh báo: giáo vẫn trồi lên đúng giờ, vũng sau đó kéo dài 3s.
    - Vùng cứng rồi mềm lại sau 0.9s. Mỗi vùng chỉ cứng được một lần.
12. **S4:**
    - Tụ tối thiểu 1s, tối đa 2.5s, bấm lại để ném. Hút xong mọi thứ trong 1s đầu. Tới 2.5s thì tự ném.
    - Trong lúc tụ xoay hướng được; **0.4s cuối hướng khóa lại**, đường bay hiện trên sàn cho cả hai bên thấy.
    - Mọi địch trên đường trúng một lần. Một lần ném không lấy quá 65% máu tối đa của một tướng, đã tính cả Kiêu Ngạo.
    - S4 không phải S1: không tạo chuỗi, không giảm hồi S2, S3.
    - Vùng S2 đang trong 1s cảnh báo cũng bị hút, và lúc đó giáo của nó không trồi lên.
13. **Mana cộng thêm** chỉ tính mana tối đa từ trang bị và hiệu ứng, không tính mana gốc theo cấp. SMPT tính lại khi mana tối đa đổi, không phụ thuộc mana hiện có.
14. **Trả 60% mana khi giết:** tính trên tổng mana S1 đã tốn từ đầu chuỗi tới lúc đó, rồi nhân 1.5. Không vượt mana tối đa.

| Cấp | Nhánh 1 *(Vô Tận: kéo dài chuỗi giáo)* | Nhánh 2 *(Vàng Lỏng: giữ sân)* | Nhánh 3 *(Bình Minh: kiêu ngạo, một đòn)* |
|---|---|---|---|
| **3** | **Sẵn Trong Đất:** số giáo gốc +1 | **Loang Rộng:** S2 bán kính 2.2→2.7 đv | **Vượt Trội:** mỗi 100 mana cộng thêm cho 7 SMPT thay vì 5 |
| **6** | **Của Rẻ:** từ lượt thứ hai của chuỗi, mỗi cây tốn 8 mana | **Vàng Nung:** vũng vàng gây thêm 50% sát thương, giảm 30% hồi máu của kẻ đứng trong | **Bóng Vàng:** S3 để lại một vũng vàng nhỏ 1.5 đv tại chỗ cũ, 2s |
| **9** | **Bấy Nhiêu Là Đủ:** chỉ cần trúng 40% số giáo | **Hai Tầng Xiềng:** Ràng Buộc tích được 2 lượt | **Nhìn Xuống:** thưởng lên kẻ thấp máu tối đa 25%→35% |
| **12** | **Thiên Giáo:** một địch trúng 8 cây trong một lượt: giảm 20% kháng phép 3s | **Biển Vàng:** S2 phủ thêm một vùng thứ hai cách 2.5 đv theo hướng chọn, 60% sát thương | **Bình Minh Thứ Hai:** S4 hút từ 12 cây giáo trở lên: hoàn 40% hồi chiêu và nhận khiên 15% máu tối đa 3s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Hai ngón tay gẩy nhẹ, tay kia để sau lưng | Không giáo: tia vàng mảnh. Có giáo: cây gần nhất tự xoay mũi rồi lao đi | Vạch sáng thẳng, giọt vàng văng |
| S1 gọi | Lật ngửa bàn tay | Mặt đất gợn như nước, giáo vàng trồi lên thành vòng quanh người, mũi hướng trời | — |
| S1 ném hết | Tay phẩy ngang một đường | Mọi mũi giáo quay đồng loạt trong 0.1s rồi bay thành hàng, vệt vàng song song | Tiếng "keng" nối nhau, cao dần theo số cây |
| Chuỗi tăng | — | 8 cây một vòng, 16 cây hai vòng, 32 cây kín nền sau lưng. Từ 64 cây: cả một bức tường giáo | Số cây trúng hiện to cạnh địch |
| S2 | Úp bàn tay xuống | Vàng loang thành gương, gợn sóng 1s, rồi giáo đâm lên kín vùng như sóng thần | Khựng vừa, địch bị nâng nhẹ khỏi sàn |
| P | Khép các ngón tay | Vàng đổi từ bóng sang phẳng, có cạnh, bò lên cổ chân địch | Tiếng kim loại siết |
| S3 | Không nhún, nghiêng người | Trượt lùi thẳng lưng; bóng vàng đứng lại chỗ cũ, chảy tan sau 0.5s | Khiên là lớp vàng mỏng ôm người |
| S4 tụ | Lùi, giơ một tay lên trời | Giáo và vàng lỏng khắp sân bay về, xoắn thành một ngọn giáo lớn dần; trời tối đi, chân trời hửng vàng | — |
| S4 ném | Mắt mở hẳn, một ngón tay chỉ thẳng | Ngọn giáo lao đi, sau lưng là vầng mặt trời mọc | Trắng màn hình 0.1s, khựng mạnh nhất, sàn nứt vàng dọc đường bay |

**Động tác ngắn, tròn, không thừa.** Đòn càng lớn tay càng ít cử động. Chỉ S4 mới được phép giơ cả cánh tay.

### Ngoại hình
**Ba điểm 🔑:** **dải vàng lỏng** lượn quanh người như khăn lụa · áo đuôi tôm đen, dáng rất mảnh và thẳng · **vòng giáo vàng** dựng quanh người khi S1 đang chờ.

| | |
|---|---|
| Khung | Cao 1,9 đv, vai 0,58, eo thon, chân dài; cằm hơi hất |
| Màu | Chủ vàng nóng chảy `#ffc53a` · phụ đen `#17151c` · nhấn cam than hồng `#e8772e` · tóc đen `#231f2b`, ngọn tóc ánh vàng |
| Mặt, tóc | Tóc dài ngang vai buộc thấp, một lọn rủ bên má; mắt vàng, mí hạ nửa chừng |
| Dựng khối | Áo khoác đuôi tôm hai tà 〰, cổ dựng, cúc vàng; một găng vàng dài tới khuỷu ở tay ra chiêu |
| Dải vàng | Dài theo mana hiện có: đầy thì 3 đv, cạn thì chỉ còn một vòng ở cổ tay |
| Giáo | Dài 1,8 đv, thân trơn, mũi lá hẹp, không hoa văn. Mọi cây giống hệt nhau |
| Vàng lỏng và vàng cứng | Lỏng: bóng, tròn, phản chiếu. Cứng: phẳng, nhiều cạnh, viền trắng sáng |
| Thấp máu | Dáng vẫn thẳng, tay sau lưng nắm chặt |

**Điệu bộ:** một tay luôn sau lưng; đi bộ, không chạy; quay mặt đi khi giáo còn đang bay. Thắng: chỉnh cổ tay áo. Thua: dải vàng rơi xuống trước, rồi mới quỳ một gối.
**Thoại:** "Bốn cây là đã nể mặt ngươi." · "Lại gấp đôi." · S4: "Tuyệt diệt."

**🤖 Tự chơi**
- **Giữ cự ly 3.5–5.5 đv.** Gần quá thì bị áp sát, xa quá thì giáo dễ trượt.
- **Trước khi ném hết, tự hỏi có trúng được một nửa không.** Địch đang trói, choáng, chậm, đang ra đòn hoặc cách dưới 4 đv: ném hết. Địch còn chiêu lướt: đánh thường từng cây để ép nó lướt, rồi mới ném.
- **Tính mana trước khi gọi.** Luôn chừa 120 cho S4 khi S4 sắp hồi, và 40 cho S3. Chuỗi đang ở 16 cây trở lên và địch dưới 40% máu thì bỏ luật này, dồn hết.
- Còn dưới 2s là hết giờ mà chưa có thời cơ: ném hết, đừng để giáo rơi.
- **S2 rồi P ngay trong 0.3s đầu** là cách mở chuỗi chắc nhất. Không phí P khi trong vùng không có ai.
- **S3** khi địch vào dưới 2 đv hoặc sắp trúng chiêu lớn. S3 đang hồi mà đã đếm 7 cây trở lên: ném nốt để lấy lại S3 trước khi lùi.
- **S4** khi có ít nhất 8 cây giáo hoặc 1 vũng vàng kèm 4 cây, và địch đang bị trói, đứng ở hành lang hẹp, hoặc đang lao thẳng vào. Hoặc khi sắp ăn một chuỗi khống chế: miễn nhiễm và giảm 50% là lá chắn tốt nhất.
- Địch lướt giỏi: ném S4 ở giây 1–1.3. Địch chậm: tụ đủ để nhắm cho chắc.
- **Mua đồ:** giày Pháp Sư → Lõi Linh Hải → Sách Vạn Trang → Mũ Đại Pháp → Quyền Trượng Hư Không; kích hoạt Đồng Hồ Cát. Bị áp sát nhiều: thay một món bằng Giáp Suối Nguồn.
- **Cấm:** S4 khi trên sân không có giáo, không có vũng, trừ lúc cần miễn khống chế để sống; gọi giáo khi địch ngoài 9 đv; lướt lùi khi sau lưng là góc tường.

**🤝 Võ Đài** — Vai Sát thương. Bạn khống chế thì Antony ném hết. Đứng sau đồng đội một khoảng 3 đv. Hạ được một người bằng giáo là lấy lại 60% mana, dùng ngay cho người thứ hai. S4 nhắm đường thẳng xuyên cả hai địch.
**👁 Gặp Antony** — **Đếm giáo.** Mỗi lần Antony ném hết, chỉ cần **bước ngang để trúng dưới một nửa** là chuỗi đứt và S1 phải hồi 5–7s: lao vào lúc đó. Giữ chiêu lướt cho lúc giáo quay mũi, đừng lướt sớm. Trốn sau cột chặn được S1 nhưng không chặn được S4. Thấy vàng loang dưới chân thì ra ngay, vì Ràng Buộc có thể tới trong 1s đó. **Nhìn dải vàng quanh người:** ngắn là gần cạn mana. Giữ máu cao, dưới 30% là mọi cây đau hơn 25%. S4: đừng phí khống chế, hãy chạy ngang; 0.4s cuối hướng đã khóa thì lướt ra. Vừa ném xong Antony đứng yên 0.8s.

---

## 2. CASSIA — Ác Quỷ của Máu và Chiến Tranh
*Cô gái ký khế ước với Morvath. Con quỷ không cho phép người mình yêu gục ngã: đổ máu càng nhiều, càng khó giết.*

### Bể Máu
Thanh riêng, thay cho mana. Đầu hiệp bằng 0.

| | |
|---|---|
| **Sức chứa** | Theo cấp chiêu cuối: **50/100/150% máu tối đa**. Chưa học S4: 30% |
| **Nạp** | Đòn thường trúng tướng: 1.5% máu tối đa. S2, S3 trúng tướng: rất nhiều, ghi ở từng chiêu. P: chuyển máu thật thành Bể Máu |
| **Tự hồi** | Rời giao tranh 4s: mỗi giây chuyển 5% máu tối đa từ bể thành máu thật |
| **Gánh giá máu** | Chiêu nào cũng đòi máu. Bể đủ thì **bể trả thay, chỉ tốn một nửa**, và chiêu ra **bản Huyết** mạnh hơn. Bể không đủ thì trừ máu thật, ra bản thường |

### Giá máu và hồi máu
**Chiêu nào cũng mất máu, và chiêu nào trúng tướng cũng hồi lại nhiều hơn phần đã mất.** % đều là máu tối đa của Cassia.

| Chiêu | Giá nếu trừ **máu thật** | Giá nếu **bể gánh** | Trúng tướng thì hồi |
|---|---|---|---|
| S1 | 4% | 2% | **5%**; nhát quét trúng hồi thêm 2% |
| S2 ① | 2% | 1% | **2.5%** |
| S2 ② | 2% | 1% | **2.5%** |
| S2 ③ | 2% | 1% | **3% + 6% máu đã mất** |
| S3 chạm | 4% | 2% | **5%** |
| S3 ném | 4% | 2% | **5%** |
| S3 bấm lại | 0 | 0 | 2% |
| P | 12%, luôn là máu thật, chuyển hết vào bể | — | Trong 4s, đòn hoặc chiêu trúng tướng đầu tiên hồi **14%** |
| S4 | Cái giá là ngọn lửa đốt bể, đốt máu | — | Tiếng gầm trúng tướng hồi **8%** |

- **Luôn lời máu:** với S1, S2, S3 và P, lượng hồi thật sự **không bao giờ dưới 110% số máu thật vừa mất** cho chiêu đó, kể cả khi đang bị giảm hồi máu hoặc sau khi hồi sinh.
- Lượng hồi còn được nội tại Khế Ước nhân lên khi thấp máu.
- **Đánh trượt thì không hồi**, mất luôn phần máu đã trả. Đây là cái giá thật của Cassia.

| Ô | Chiêu | Hồi | Bản thường | 🩸 Bản Huyết thêm |
|---|---|---|---|---|
| NT | **Khế Ước Quỷ Dữ** | — | **Càng thấp máu càng hồi nhiều:** mỗi 1% máu đã mất, hồi máu từ **mọi nguồn** +1%, tối đa +70%. **Đòn Phép:** mỗi đòn thường thêm 8 +1.5/cấp +15% SMPT, hồi 15% phần này. **Không Cho Ngã:** xem bên dưới | — |
| S1 | **Huyết Trảm** | 9→7 | Vung 5 giọt máu hình quạt 5 đv: 35→95 +25% SMPT, chậm 30% 1.5s. **Cùng lúc** hiện vùng báo quạt 100°, 3.5 đv; **1s sau** quét thương: 65→185 +50% SMPT, **choáng 0.7s** | 9 giọt, vùng quét 4.5 đv, +25% sát thương |
| S2 | **Huyết Vũ** | 13→10 | Ba lần bấm, mỗi lần cách nhau tối đa 3s. ① Đâm 3 đv, nhích lên 1.5 đv: 40→110 +30% SMPT. ② Quét tròn 2.5 đv: 45→125 +35% SMPT. ③ Nhảy 3 đv, giẫm xuống 2 đv: 60→170 +45% SMPT, **hất tung 0.6s**. **Nạp bể: 4% / 5% / 8%** | Nhát đó +20% sát thương; lần ③ hồi thêm 30% |
| S3 | **Thương Morvath** | 14→11 | **Chạm:** đâm 3.5 đv: 60→160 +45% SMPT, **choáng 0.6s**, nạp 8%. **Giữ:** vào thế, ném thương 8 đv: 50→140 +40% SMPT, nạp 6%, thương cắm lại. **Bấm lại** trong 3s: lao tới thương, quét tròn 2.5 đv: 50→140 +40% SMPT, **đẩy 2 đv**, nạp 8%, +30% tốc chạy 2s | Đâm và ném xuyên mọi địch, vòng quét 3.2 đv, +20% sát thương |
| S4 | **Tiếng Gọi Chiến Tranh** | 100/85/70 | Hóa **Ác Quỷ Chiến Tranh**, hai kiểu tùy bể đầy hay chưa. Xem bên dưới | — |
| P | **Hiến Tế** | 10 | Tự đâm mình: mất 12% máu tối đa, **chuyển hết vào bể**. 4s: +12% sát thương, +20% tốc chạy, và lần trúng tướng đầu tiên **hồi 14% máu tối đa** | — |

### Không Cho Ngã: hồi sinh một lần mỗi hiệp
Nhận đòn chí tử khi bể còn từ 10% máu tối đa: Morvath đỡ Cassia dậy, **đốt hết Bể Máu** để hồi sinh với lượng máu bằng lượng bể vừa đốt, tối đa **50% máu tối đa**.

**Cái giá tới hết hiệp:** mất hẳn Bể Máu, **khóa S4 và P**, mọi hồi máu **giảm 50%**. S1–S3 chỉ còn bản thường.

### S4 — Ác Quỷ Chiến Tranh
| | 🩸 Bể **đầy** | 💔 Bể **chưa đầy** |
|---|---|---|
| Khoảng yên | **5s** không mất gì | **2s** không mất gì |
| Sau đó | Bể cháy liên tục, **càng lúc càng nhanh**: giây đầu 10% máu tối đa, mỗi giây sau thêm 4% | Tự đốt **5s**: mỗi giây 8% máu tối đa, **trừ bể trước, hết bể thì trừ máu thật** |
| Kết thúc | Khi bể cạn | Khi hết 5s đốt |
| Có chết không | **Không thể bị tiêu diệt** | Địch không giết được, nhưng **tự đốt hết máu thì chết** |
| Lâu nhất | Khoảng 8 / 10 / 12s | 7s |

**Chung cho cả hai kiểu:**
- Hóa thân gầm lên: 280/420/560 +95% SMPT quanh 3.5 đv.
- +15/22/30% sát thương, +20/25/30% tốc chạy, tầm đánh 3 đv. S1–S3 **luôn ra bản Huyết, không mất máu, không tốn bể**, vẫn hồi máu khi trúng, hồi chiêu nhanh hơn 30%.
- **Sát thương nhận vào không trừ máu** mà thành **Nợ Máu**. Khi bắt đầu cháy, mỗi giây cháy thêm 25% số Nợ Máu còn lại. Bị đánh nhiều thì bể cạn nhanh, dạng quỷ hết sớm.
- Trong dạng quỷ, bể **không nạp thêm**. Hết dạng: Nợ Máu còn lại xóa.

### Luật chạy
1. **S1:** Cassia vẫn đi, đánh và dùng chiêu khác trong 1s chờ. Vùng quạt đi theo người; hướng khóa ở **0.3s cuối**. Cassia bị choáng hoặc hất tung lúc này: mất nhát quét. Mỗi địch dính tối đa 2 giọt, giọt thứ hai 40% sát thương.
2. Vì vậy combo chính là **bấm S1 rồi dùng S3 hoặc S2 để áp địch vào vùng quét** đúng lúc nó nổ.
3. **S2:** hồi chiêu tính từ lần bấm cuối, hoặc khi hết 3s chờ. Mỗi lần bấm trả giá và xét bản Huyết riêng. Mỗi lần bấm nạp bể một lần dù trúng mấy người.
4. **S3 chạm và giữ:** giữ quá 0.25s là vào thế ném, giữ tối đa 1.5s, đi chậm 40%. Thương dừng ở **địch đầu tiên**, cắm cạnh chân; trượt thì cắm cuối tầm, hoặc trước tường và mép vực.
5. **Bấm lại S3** không tốn giá, và là bản Huyết nếu lần ném là bản Huyết. **Không có thương trong tay:** Cassia đánh bằng vuốt máu, tầm 1.5, −15% sát thương; S2 không bấm được. S1 vẫn bấm được, nhưng nhát quét chỉ ra nếu thương **đã về tay lúc hết 1s**. Không bấm lại trong 3s thì thương bay về tay.
6. Lao tới thương: không thể cản phá, dừng ở mép vực. Hồi chiêu tính từ lúc thương về tay.
7. **P** không dùng được khi còn dưới 20% máu, nên không tự chết. Bể đầy thì phần dư mất, vẫn được thưởng. Máu mất không qua khiên, không kích phản đòn. Không dùng được trong dạng quỷ.
8. **S4 "đầy"** xét lúc bấm, bể từ 99% sức chứa trở lên. Lấy đà 0.5s không thể cản phá. Hồi chiêu đếm từ lúc **hết dạng**.
9. **Thứ tự mỗi giây khi cháy:** tính lượng cháy + 25% Nợ Máu → trừ khỏi Nợ Máu phần vừa trả → trừ bể → kiểu 💔: phần bể không đủ thì trừ máu thật. Chia thành nhịp 0.25s cho mượt.
10. **Kiểu 💔 tự đốt chết** thì không hồi sinh, vì lúc đó bể đã bằng 0.
11. Trong dạng quỷ vẫn bị choáng, đẩy, kéo. **Rớt vực vẫn chết ngay.** Kết liễu không tác dụng cho tới khi hết dạng.
12. **Giảm hồi máu** của địch chỉ tác động máu thật, không giảm lượng nạp bể. Mức −50% sau hồi sinh nhân riêng với giảm hồi máu của địch.
13. **Hồi sinh:** 1s được bóng quỷ ôm, không nhận sát thương, không làm gì được, không bị đẩy. Xóa hiệu ứng xấu. Đang chờ nhát quét S1 thì mất. Theo luật chung, một đòn chí tử chỉ kích một thứ cứu mạng, nội tại này trước trang bị.
14. Máu tối đa đổi giữa hiệp thì sức chứa đổi theo, giữ nguyên **số** máu đang có trong bể.
15. **Trả giá máu, theo thứ tự:** lúc đòn bắt đầu tung *(bị ngắt khi lấy đà thì không mất gì)* → bể có đủ giá "bể gánh" không? Đủ: trừ bể, ra bản Huyết. Không đủ: **không trừ lẻ bể**, trừ toàn bộ giá vào máu thật, ra bản thường.
16. Giá máu trừ thẳng vào máu, không qua khiên, không kích phản đòn, không tính là bị đánh. **Không bao giờ tự giết:** thiếu máu thì chỉ trừ tới còn 1% máu tối đa.
17. **Hồi khi trúng:** mỗi lần bấm chỉ hồi một lần, dù trúng mấy tướng. S1 hồi 5% ngay khi giọt máu **hoặc** nhát quét trúng, cái nào tới trước; nhát quét trúng thì cộng thêm 2%. Trúng lính, ảo ảnh, vật triệu hồi: không hồi.
18. **Tính lượng hồi:** % ghi ở bảng × (1 + thưởng Khế Ước) × giảm hồi máu của địch × mức sau hồi sinh → so với 110% máu thật đã mất của lần bấm đó → lấy số **lớn hơn**. Bể gánh thì máu thật mất là 0, nên không cần so.
19. Thưởng Khế Ước tính theo máu **sau khi đã trả giá**.
20. Trong 5s tự đốt của kiểu 💔, máu hồi vẫn vào máu thật, nên đánh trúng liên tục thì bù được phần lớn ngọn lửa.

| Cấp | Nhánh 1 *(Khế Ước)* | Nhánh 2 *(Chiến Tranh)* | Nhánh 3 *(Morvath)* |
|---|---|---|---|
| **3** | **Máu Đặc:** đòn thường nạp 2.5% thay vì 1.5% | **Mưa Máu:** giọt máu S1 chậm 45% | **Vết Cắt Sâu:** P chuyển vào bể gấp 1.3 lần máu mất |
| **6** | **Uống Cạn:** lần ③ của S2 hồi thêm 4% máu tối đa mỗi tướng trúng | **Thương Dài:** S3 ném xa 10 đv, choáng 0.4s khi trúng | **Mùi Máu:** địch dưới 40% máu thì Cassia +15% tốc chạy về phía họ |
| **9** | **Yêu Thương Méo Mó:** hồi sinh thì chỉ bị giảm hồi máu 25% | **Tử Chiến:** quét S1 trúng kẻ đang bị khống chế +35% sát thương | **Quỷ Đói:** trong dạng quỷ, mỗi chiêu trúng tướng trả bớt 5% máu tối đa Nợ Máu |
| **12** | **Không Rời Nhau:** hồi sinh thì **không khóa P**, và còn bể sức chứa 30% | **Vũ Điệu Bất Tận:** S2 đủ ba lần trúng thì bấm được lần ④: quét tròn 3.5 đv, 90→210 +50% SMPT | **Chân Thân:** kiểu bể đầy yên 7s, thân to hơn 20%, S2 ③ rộng gấp rưỡi; đổi lại sau khi hết dạng bị chậm 25% 3s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Xoay cán thương trên cổ tay | Đâm → quét → bổ, vệt đỏ sẫm | Giọt máu bay ngược về bình máu bên hông |
| S1 | Rạch lòng bàn tay | Hàng giọt máu bắn ra; sàn hiện quạt đỏ đầy dần trong 1s | Quét thương một nét lớn, khựng mạnh |
| S2 | Hạ thấp thương | ① nét thẳng ② vòng tròn máu ③ nhảy cao, bóng quỷ giẫm cùng | Sàn nứt, máu bắn thành vòng hoa rồi chảy về người |
| S3 chạm | Kéo thương ra sau | Đâm một nhát, đầu thương nở gai máu | Chớp đỏ |
| S3 giữ | Ngửa người, thương rung | Thương bay kéo sợi máu nối với tay; Cassia lao theo sợi máu | Vòng quét, địch văng ra |
| P | Đảo ngược thương | Tự đâm vào sườn, mặt cười | Máu cuộn thành dải vào bình |
| Hồi sinh | Gục xuống, im tiếng 0.3s | Hai cánh tay quỷ từ dưới sàn đỡ dậy: "Chưa được chết." | Bình máu vỡ tan, từ đó người nhợt nhạt |
| S4 | Tiếng tim đập, sân tối đi | Bóng Morvath sau lưng ôm trùm rồi **nhập vào** Cassia | Sóng đỏ quét sàn, gầm chồng hai giọng |
| Đang cháy | — | Viền người cháy đỏ, càng gần cạn càng trắng | Hết: lớp quỷ nứt vỡ, Cassia quỳ một gối |

### Ngoại hình
**Ba điểm 🔑:** thương dài hai ngạnh cong như sừng · **bình máu thủy tinh** lớn sau hông, mực máu dâng đúng theo Bể Máu · **bóng Morvath** một sừng, hai mắt sáng, luôn ở sau lưng.

| | |
|---|---|
| Khung | Cao 1,78 đv, vai 0,58, dáng khỏe, đứng chân trước chân sau |
| Màu | Chủ đỏ máu `#b3122e` · phụ thép đen `#1d1a22` · nhấn trắng xương `#e9e2d4` · tóc tro bạc `#b9b2bd` |
| Dựng khối | Giáp nhẹ kín thân ghép mảng vát; váy giáp 4 tấm tới gối; khăn choàng chiến rách 〰; tóc dài buộc lệch 〰; tay trái quấn băng |
| Thương | Dài 2,3 đv, cán đen, đầu bản rộng đỏ sẫm |
| Bóng Morvath | Mảng phẳng đen đỏ, cao 2,6 đv, mờ 35%. Bể càng đầy bóng càng rõ; Cassia thấp máu thì bóng cúi xuống che |
| **Dạng quỷ** | Cao 2,25 đv, giáp xương trắng mọc trên vai và tay, **một sừng**, mắt đỏ không tròng, hai cánh tay quỷ lơ lửng sau lưng làm theo mọi động tác, thương thành hai màu đỏ trắng, dấu chân máu |
| **Sau hồi sinh** | Bình vỡ, bóng Morvath biến mất, màu nhạt 25% |

**Điệu bộ:** đi thong thả, kéo lê thương; nghiêng đầu nghe con quỷ nói. Thoại: "Thêm nữa đi.", Morvath: "Chưa được chết."
**Đừng nhầm với** Khan (đại kiếm, tóc lửa dựng), Kurena (giáo xích), Dracula (áo choàng dơi): Cassia có bình máu và bóng quỷ một sừng.

**🤖 Tự chơi**
- **Chuỗi chính:** S1 → S3 chạm *(choáng giữ địch trong vùng quạt)* → quét S1 nổ → S2 ①②③. Mỗi vòng nạp vào bể khoảng 25% máu tối đa.
- **Địch ở 5–8 đv:** S3 giữ, ném thương → bấm S1 → bấm lại S3 lao tới. Phải bấm lại S3 **trước khi** hết 1s của S1, để thương về tay kịp cho nhát quét.
- **S3 bấm lại** ưu tiên đứng **phía trong**, để đẩy địch ra tường hoặc vực.
- **Chỉ dùng chiêu khi gần chắc trúng**, vì trượt là mất máu không. Bể gánh được thì thoải mái hơn. Dưới 25% máu: vẫn nên đánh chiêu chắc trúng, vì lúc đó hồi mạnh nhất; ưu tiên S3 chạm rồi S2 lên địch đang choáng.
- **P** khi trên 50% máu và bể sắp đầy, hoặc ngay trước chuỗi chính, khi địch đã trong tầm để kịp lấy lại 14% trong 4s. Bể vừa đủ đầy nhờ P thì bấm S4 ngay.
- **S4 kiểu đầy:** khi địch trong 5 đv và Cassia dưới 60% máu, hoặc địch vừa tung chiêu cuối. Không để tới lúc sắp chết mới bấm.
- **S4 kiểu chưa đầy:** chỉ khi máu thật + bể **trên 55% máu tối đa**, và địch dưới 35% máu hoặc cần chịu một chiêu cuối. Đang cháy máu thật mà còn dưới 15%: đánh mọi chiêu chắc trúng để hồi.
- **Đã hồi sinh:** chơi như đấu sĩ thường, giữ S3 để rút.
- **Cấm:** P khi dưới 35% máu, trừ khi nó làm đầy bể; S4 khi đang đứng cách vực dưới 3 đv mà địch còn chiêu đẩy; dùng S4 chỉ để đuổi.

**🤝 Võ Đài** — Vai Mở. Hóa quỷ rồi đứng chịu đòn thay bạn. Bạn hỗ trợ nên hồi cho Cassia lúc thấp máu, khi đó mọi hồi máu mạnh hơn tới 70%.
**👁 Gặp Cassia** — **Nhìn bình máu.** Sắp đầy thì lùi, đừng để ba nhát S2 trúng. **Né được chiêu là Cassia mất máu thật**, nên lướt và bước ngang đáng giá hơn đỡ đòn. Quạt đỏ trên sàn: có 1s để bước ra. Đánh sớm khi bể còn dưới 10%: lúc đó Cassia **không hồi sinh được**. Hóa quỷ thì **chạy, thả diều hoặc đẩy xuống vực**; phải đứng lại thì cứ đánh, vì Nợ Máu làm bể cạn nhanh hơn. Sau hồi sinh: dồn hết, khi đó không còn đường lùi nào. Mang giảm hồi máu.

---

## 3. Bài thử
**Antony**
1. S1 cấp 3 gọi 4 cây, trúng 4: S1 hồi ngay, lần sau 8 cây, tốn 80 mana. Trúng 6: lần sau 12 cây, tốn 120. Trúng 5: vào hồi chiêu, lần sau 4 cây.
2. Gọi 4 cây, đánh thường trúng 1, ném hết 3 cây trúng 1: tổng 2, đủ một nửa, lần sau 4 cây.
3. Cần gọi 32 cây mà còn 200 mana: gọi 20 cây, mana về 0. Trúng 10: được tính là đủ một nửa.
4. S1 cấp 5, 400 SMPT, 16 cây trúng một địch đầy máu, 0 kháng phép: (4 × 80) + (4 × 40) + (8 × 20) = 640.
5. Gọi 128 cây trên máy yếu: không giật, cả lượt ném xong trong 0.5s, đếm đúng số cây trúng.
6. Mang Sách Vạn Trang (+300 mana): mana tối đa tăng 450, SMPT tăng thêm 22.5 ngoài chỉ số của món.
7. S2 cấp 5 còn 9s hồi, 6 cây S1 trúng: còn 3s. Bấm S2 hai lần trong 3s: lần hai không cho.
8. 13 cây trúng khi S3 đang hồi: S3 hồi ngay, bộ đếm còn 3.
9. Bấm P trong lúc S2 cảnh báo: địch bị trói 0.9s, giáo vẫn trồi lên đúng 1s, vũng sau đó tồn tại 3s.
10. S4 cấp 3, 400 SMPT, hút 14 cây đứng và 2 vùng vàng: 70% + 30% = +100%, tức 1960 lên địch đầy máu 0 kháng phép, rồi mới áp trần 65% máu tối đa.
11. Bị choáng, bị đẩy lúc đang tụ S4: không có tác dụng. Bị choáng trong 0.8s sau khi ném: dính bình thường.
12. Võ Đài: chuỗi đã tốn 280 mana, giáo hạ một tướng: nhận 280 × 60% × 1.5 = 252 mana.
13. Trâm Sao, ném trúng 32 cây, số gốc 5: hoàn 5 × 10 × 60% × 1.5 = 45 mana.

**Cassia**
14. Bể 1%, bấm S1: bể vẫn 1%, máu thật mất 4%, ra bản thường. Bể 10%, bấm S1: bể còn 8%, máu thật không mất, ra bản Huyết.
15. Máu tối đa 3000, bể 0, đang bị giảm hồi máu 60%, đầy máu, S1 giọt trúng và nhát quét trượt: mất 120, hồi 132 *(mức sàn 110%, không phải 62)*. Trượt hết: mất 120, hồi 0.
16. Còn 2% máu, bể 0, bấm S1: còn 1% máu, không chết.
17. Chưa bị ai đánh, bấm S4 với bể đầy cấp 1/2/3: hết dạng sau khoảng 8.4 / 10.3 / 11.9s. Bị đánh nhiều: hết sớm hơn.
18. S4 kiểu chưa đầy với 30% máu, bể 0, không trúng ai: chết vì tự đốt ở khoảng giây thứ 6.
19. Chết khi bể 40%: hồi sinh với 40% máu tối đa; S4 và P khóa tới hết hiệp. Chết lần nữa: chết hẳn.
20. Chết khi bể 5%: chết hẳn. Bị đẩy xuống vực khi bể đầy hoặc khi đang hóa quỷ: chết hẳn.
21. Ném thương rồi bấm S2: bị từ chối. Bấm lại S3: lao tới, đẩy đúng 2 đv.
22. Cassia đang hóa quỷ trong Vương Quốc của Aurelion (`DOT_15.md`), máu 8%: chưa bị phán quyết. Hết dạng: bị phán quyết ngay, bể đã cạn nên không hồi sinh.

**Trận đấu**
23. AI cầm Antony: trong 20 hiệp, ít nhất 60% lượt ném hết trúng từ một nửa trở lên; ít nhất một hiệp lên tới 16 cây.
24. Đấu mỗi tướng 50 trận với 6 tướng mẫu, báo tỉ lệ thắng và thời gian trung bình mỗi hiệp.
