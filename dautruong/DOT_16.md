# ĐỢT 16 — Antony, Augustus

> Tài liệu ý tưởng, **không có code**. File này có đủ: chỉ số, chiêu, luật chạy từng bước, nhánh, hoạt ảnh, ngoại hình, cách AI chơi, bài thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `200/300/400` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. "Hồi 7→5 · 40" là hồi chiêu giây và mana. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng. Khiên = giáp ảo. **Song giáp = giáp + kháng phép cộng lại.**
> Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Rớt vực là chết ngay, không gì cứu được.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Antony** | Pháp Sư Dồn Dame | 1400 +160 | 53 +2.8 | 25 +3.6 | 30 +1.5 | 0.70 +1.8% | 3.4 | 5.5 | Mana 480 +55 | `#ffc53a` |
| **Augustus** | SP Tank | 1580 +178 | 64 +3.3 | 36 +4.2 | 33 +2.0 | 0.62 +1.5% | 3.4 | 2.2 | Đức Tin 100 | `#e9edf2` |

> **Tên dễ lẫn:** Augustus *(hiệp sĩ, file này)*, Aurelion *(sáu vũ khí, `DOT_15.md`)*, Aurelia *(thiếu nữ dùng súng, `DOT_14.md`)*, Aurum *(nhà giả kim, `DOT_10.md`)*. Trong code dùng tên đầy đủ, không viết tắt.

---

## 1. ANTONY — Hunter 2, Ngọn Giáo Hoàng Kim
*Vàng lỏng chảy dưới chân, giáo vàng mọc lên theo ý muốn. Bốn cây trúng thì tám cây mọc, tám cây trúng thì mười sáu. Antony không hỏi có giết được không, chỉ hỏi cần bao nhiêu cây.*

> **Cách chơi trong ba câu:** gọi giáo, ném trúng từ **một nửa** trở lên thì được gọi tiếp ngay với **số giáo gấp đôi số cây vừa trúng**, không có giới hạn. Mỗi cây tốn mana, nên **mana chính là sức mạnh**. Giáo đã ném cắm lại trên sàn: **S2 thu chúng về để lấy lại mana**, S4 hút chúng để ném một đòn tuyệt diệt.

### Nội tại
| Nội tại | Tác dụng |
|---|---|
| **Linh Lực Cuồn Trào** | Tự hồi **2% mana tối đa mỗi giây** *(tướng khác: 1%)*. Mana nhận từ **mọi nguồn được nhân 1.5**: mana tối đa trên trang bị, mana hoàn lại, mana đồng đội cho |
| **Đồng Phân Kiêu Ngạo** | Mỗi 100 **mana cộng thêm** *(phần trang bị cho, sau khi đã nhân 1.5)*: **+5 SMPT**. Đánh thường là **sát thương phép**: 100% SMVL +15% SMPT, vẫn chí mạng được |
| **Kiêu Ngạo** *(bị động của S1)* | Mọi sát thương của Antony đau hơn lên kẻ thấp máu: tăng đều theo máu đã mất, **tối đa +25%** khi địch còn 30% máu. **Kẻ bị giáo S1 giết trả lại 60% mana** đã tốn cho cả chuỗi giáo đang chạy *(vật triệu hồi: 20 mana)* |

### Ba chiêu, chiêu phụ và chiêu cuối
| Ô | Tên | Hồi · Mana | Tác dụng |
|---|---|---|---|
| **S1** | **Ngọn Giáo Hoàng Kim** | 7→5s · **10 mỗi cây** | Gọi **3/3/4/4/5** cây giáo từ mặt đất lên quanh mình, đứng chờ 6s. **Đánh thường:** ném một cây, tầm 6.5 đv. **Bấm lại:** chọn hướng, ném **toàn bộ** giáo còn lại, bay 8 đv. Mỗi cây: 18→40 +10% SMPT. Ném xong, trúng hay trượt, giáo đều **cắm lại trên sàn 5s** |
| **S2** | **Trồi Lên** | 14→11s · 70 | Phủ vàng lỏng lên vùng bán kính 2.2 đv trong tầm 7 đv, chậm 25%. **Sau 1s**, hai việc xảy ra cùng lúc:<br>**① Trồi lên:** **mọi vùng vàng lỏng trên sân**, cả vùng mới lẫn vùng cũ, đều đâm lên hàng ngàn ngọn giáo vàng: 80→210 +75% SMPT<br>**② Thu về:** **mọi cây giáo đang cắm dưới đất** bay về Antony, xuyên và gây sát thương lên kẻ trên đường: mỗi cây 30% sát thương một cây S1. Mỗi cây về tới nơi hồi **2 mana** *(thành 3 nhờ Linh Lực Cuồn Trào)*<br>Vùng mới để lại **vũng vàng 2s**: chậm 30%, 15→30 +6% SMPT mỗi giây. **Mỗi cây giáo S1 trúng tướng giảm hồi S2 0.25/0.4/0.6/0.8/1s** |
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
| Mỗi cây giáo S1 **đã ném, đang cắm dưới đất** | +2% | +2% |
| Mỗi vùng vàng lỏng | +15% | +12% |

- Ngọn giáo gốc rộng 1.4 đv. Tối đa **+100% sát thương**, tức 640/940/1240 +180% SMPT, và **rộng 3.5 đv**.
- Xuyên mọi tướng, tường, cột và vật triệu hồi. Phá luôn công trình của địch trên đường bay.
- **Cái giá:** ném xong Antony đứng yên 0.8s, không còn miễn nhiễm. Giáo đã hút là mất, chuỗi S1 về số gốc.

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Mở chuỗi** | S2 lên người địch → P trong lúc còn cảnh báo: địch bị trói, chắc chắn ăn giáo trồi lên → S1, ném hết khi địch còn bị trói → S1 gấp đôi |
| **Thu giáo** | Ném nhiều giáo xuyên qua chỗ địch → S2: vùng vàng trồi lên trước mặt, giáo cắm sau lưng địch bay ngược về, địch bị kẹp hai phía, mana đầy lại |
| **Biển giáo** | S2 → P *(vùng cũ còn 3s)* → S1 trúng nhiều, S2 hồi lại → S2 chỗ khác: cả hai vùng cùng trồi lên |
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
6. **Giáo đang đứng và giáo cắm dưới đất là hai thứ khác nhau:**
    - *Đang đứng:* gọi rồi chưa ném, xoay quanh Antony. S2 không thu. Hết 6s chưa ném: tự cắm xuống đất, tính là trượt. Đang bị choáng thì đồng hồ 6s dừng lại.
    - *Cắm dưới đất:* đã ném. Cây trúng thì cắm ngay sau lưng mục tiêu 1 đv, cây trượt thì cắm ở cuối đường bay. Ở lại 5s, không chặn đường, không ai phá được. Rơi ngoài sàn, xuống vực là mất.
7. **Chuỗi nhớ 8s.** Quá 8s không gọi giáo thì x về số gốc. Hồi ngay của S1 không tính lại trang bị theo kiểu "dùng chiêu mới"; mỗi lượt gọi tính là một lần dùng chiêu.
8. **Trâm Sao** *(hoàn 60% mana khi chiêu trúng)*: với S1 chỉ tính trên **số cây gốc**, rồi nhân 1.5. Không có luật này thì chuỗi giáo gần như miễn phí.
9. **Giảm hồi S2:** đếm mọi cây S1 trúng tướng. Hai lần dùng S2 vẫn phải cách nhau ít nhất **1.5s**. Giáo trồi lên của S2 không phải giáo S1, không đếm vào đâu cả.
10. **Trồi lên và Thu về:**
    - Lúc bấm S2, đánh dấu ngay mọi vùng vàng và mọi cây giáo cắm dưới đất, **ở khắp sân, không giới hạn tầm**. Thứ đã đánh dấu không hết giờ trong 1s chờ. Vùng cũ cũng hiện vòng cảnh báo như vùng mới.
    - Một địch đứng trong nhiều vùng: chịu giáo trồi lên **một lần**. Vùng cũ trồi xong thì tan, chỉ vùng mới để lại vũng.
    - Giáo thu về bay thẳng 18 đv/giây tới chỗ Antony đang đứng, xuyên mọi thứ, mỗi cây trúng mỗi địch một lần. Nhiều cây trúng một người: dùng đúng bảng giảm dần của S1.
    - Giáo thu về **không** tính vào x, không giảm hồi S2, không đếm cho S3. Nếu nó giết được tướng thì vẫn trả 60% mana như giáo S1.
    - Mana hồi khi từng cây chạm Antony. Antony chết giữa chừng: giáo rơi, không gây gì.
    - Không có cây nào dưới đất thì S2 chỉ làm phần Trồi lên.
11. **Bộ đếm 10 cây của S3:** đếm dồn qua nhiều lượt, dư thì giữ lại. S3 đang sẵn sàng thì bộ đếm dừng ở 10 và dùng ngay khi S3 vừa vào hồi. Lướt lùi là lùi **ra xa địch gần nhất**; tự điều khiển thì theo hướng chọn. Dừng ở mép vực và tường.
12. **Ràng Buộc:**
    - Dùng được cả lúc S2 đang trong 1s cảnh báo lẫn lúc đã thành vũng. Không có vùng vàng nào thì không bấm được.
    - Mỗi lần bấm trói mỗi địch một lần, dù đứng trong nhiều vùng. Kẻ đi vào sau khi vùng đã cứng thì không bị trói.
    - Bấm lúc cảnh báo: giáo vẫn trồi lên đúng giờ, vũng sau đó kéo dài 3s.
    - Vùng cứng rồi mềm lại sau 0.9s. Mỗi vùng chỉ cứng được một lần.
13. **S4:**
    - Tụ tối thiểu 1s, tối đa 2.5s, bấm lại để ném. Hút xong mọi thứ trong 1s đầu. Tới 2.5s thì tự ném.
    - Trong lúc tụ xoay hướng được; **0.4s cuối hướng khóa lại**, đường bay hiện trên sàn cho cả hai bên thấy.
    - Mọi địch trên đường trúng một lần. Một lần ném không lấy quá 65% máu tối đa của một tướng, đã tính cả Kiêu Ngạo.
    - S4 không phải S1: không tạo chuỗi, không giảm hồi S2, S3.
    - Vùng S2 đang trong 1s cảnh báo cũng bị hút, và lúc đó giáo của nó không trồi lên, giáo cắm dưới đất cũng bị S4 lấy chứ không bay về.
14. **Mana cộng thêm** chỉ tính mana tối đa từ trang bị và hiệu ứng, không tính mana gốc theo cấp. SMPT tính lại khi mana tối đa đổi, không phụ thuộc mana hiện có.
15. **Trả 60% mana khi giết:** tính trên tổng mana S1 đã tốn từ đầu chuỗi tới lúc đó, rồi nhân 1.5. Không vượt mana tối đa.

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
| S2 thu giáo | Ngửa tay, các ngón cong lại | Giáo cắm khắp sân rung lên, quay ngược mũi rồi vút về, hóa thành vàng lỏng nhập vào dải quanh người | Vệt vàng xuyên từ sau lưng địch, chuỗi tiếng "keng" gấp |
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
- **S2 để thu giáo** khi có từ 6 cây cắm dưới đất và mana dưới 60%, hoặc khi địch đang đứng giữa Antony và đám giáo. Nên đứng sao cho địch nằm trên đường giáo bay về. Giáo sắp hết 5s thì thu, đừng để phí.
- **Chọn S2 hay S4 cho đám giáo:** S4 sẵn sàng và địch dưới 60% máu thì để dành cho S4; còn lại thì thu về lấy mana.
- **S3** khi địch vào dưới 2 đv hoặc sắp trúng chiêu lớn. S3 đang hồi mà đã đếm 7 cây trở lên: ném nốt để lấy lại S3 trước khi lùi.
- **S4** khi có ít nhất 8 cây giáo hoặc 1 vũng vàng kèm 4 cây, và địch đang bị trói, đứng ở hành lang hẹp, hoặc đang lao thẳng vào. Hoặc khi sắp ăn một chuỗi khống chế: miễn nhiễm và giảm 50% là lá chắn tốt nhất.
- Địch lướt giỏi: ném S4 ở giây 1–1.3. Địch chậm: tụ đủ để nhắm cho chắc.
- **Mua đồ:** giày Pháp Sư → Lõi Linh Hải → Sách Vạn Trang → Mũ Đại Pháp → Quyền Trượng Hư Không; kích hoạt Đồng Hồ Cát. Bị áp sát nhiều: thay một món bằng Giáp Suối Nguồn.
- **Cấm:** S4 khi trên sân không có giáo, không có vũng, trừ lúc cần miễn khống chế để sống; gọi giáo khi địch ngoài 9 đv; lướt lùi khi sau lưng là góc tường.

**🤝 Võ Đài** — Vai Sát thương. Bạn khống chế thì Antony ném hết. Đứng sau đồng đội một khoảng 3 đv. Hạ được một người bằng giáo là lấy lại 60% mana, dùng ngay cho người thứ hai. S4 nhắm đường thẳng xuyên cả hai địch.
**👁 Gặp Antony** — **Đếm giáo.** Mỗi lần Antony ném hết, chỉ cần **bước ngang để trúng dưới một nửa** là chuỗi đứt và S1 phải hồi 5–7s: lao vào lúc đó. Giữ chiêu lướt cho lúc giáo quay mũi, đừng lướt sớm. Trốn sau cột chặn được S1 nhưng không chặn được S4. **Đừng đứng giữa Antony và đám giáo cắm dưới đất**, vì S2 kéo chúng về xuyên qua lưng. Khi S2 bấm, vũng vàng cũ cũng đâm giáo lên. Thấy vàng loang dưới chân thì ra ngay, vì Ràng Buộc có thể tới trong 1s đó. **Nhìn dải vàng quanh người:** ngắn là gần cạn mana. Giữ máu cao, dưới 30% là mọi cây đau hơn 25%. S4: đừng phí khống chế, hãy chạy ngang; 0.4s cuối hướng đã khóa thì lướt ra. Vừa ném xong Antony đứng yên 0.8s.

---

## 2. AUGUSTUS — Paladin, Thánh Thể
*Càng bị đánh, đức tin càng dày. Càng nhiều đức tin, giáp càng cứng. Giáp càng cứng thì chùy càng nặng.*

> **Cách chơi trong ba câu:** đứng trước, chịu đòn để đầy Đức Tin. Mọi thứ của Augustus đều tính theo **song giáp**: chùy, khiên, hồi máu. Ngoài giao tranh, Đức Tin thừa biến thành máu cho mình và một người bạn.

### Nội tại — Thánh Thể
| Phần | Tác dụng |
|---|---|
| **Đức Tin** | Thay cho mana, tối đa **100**, đầu hiệp có 40. Bị đánh thường trúng: +3. Bị chiêu trúng: +8. Tối đa +20 mỗi giây. Tự hồi 2 mỗi giây trong giao tranh |
| **Giáp Của Niềm Tin** | Mỗi 10 Đức Tin **đang có**: +1.5 +0.15/cấp giáp và chừng đó kháng phép. Dùng chiêu là tiêu Đức Tin, tức là mềm đi một chút |
| **Hồi Phục** | 4s không gây và không nhận sát thương: tiêu **10 Đức Tin mỗi giây**, hồi máu cho mình **và một đồng đội** ít máu nhất trong 5 đv: 20 +2/cấp +12% song giáp mỗi giây |
| **Khiên Phép** | Cứ **15s** nhận một Khiên Phép: chặn trọn **một chiêu kế tiếp** của địch, cả sát thương lẫn khống chế |
| **Chùy Thánh** | Cứ **5s**, đòn thường kế được cường hóa: thêm 20 +4/cấp +20% song giáp, sát thương phép |

### Ba chiêu và chiêu cuối
| Ô | Tên | Hồi · Đức Tin | Tác dụng |
|---|---|---|---|
| **S1** *(chạm)* | **Chùy Xích: Quét** | 7→5s · 15 | Quay chùy một vòng 2.6 đv quanh người: 45→115 +25% SMPT +15% song giáp, **đẩy 1.5 đv** |
| **S1** *(giữ)* | **Chùy Xích: Giáng** | chung hồi · 25 | Quay chùy mạnh dần tối đa 1.2s, đi chậm 20%, mỗi 0.4s quét địch trong 2.6 đv: 12→30 +5% song giáp. **Buông ra** thì ném chùy xuống một vùng trong 7 đv, bán kính 1.5 đv: 70→190 +45% SMPT +25% song giáp, chậm 40% 1s |
| **S2** | **Đứng Trước Ta** | 14→10s · 25 | Nhận khiên 60→160 +40% song giáp trong 4s. **Khiêu khích** địch trong 3 đv: 1→1.5s |
| **S3** | **Khiên Dẫn Lối** | 16→12s · 30 | Ném khiên 7 đv theo một hướng: 50→130 +20% SMPT lên địch trên đường. Khiên bay qua **đồng đội**: ban cho họ một Khiên Phép 4s. Rồi Augustus **lao tới chỗ khiên**, đáp xuống 2 đv: **choáng 0.8s**, tự nhận một Khiên Phép 4s |
| **S4** | **Ban Phước Thần Thánh** | 120/105/90s · 0 | Giơ chùy 0.4s, cột sáng giáng xuống: địch trong 4 đv chịu 180/280/380 +50% song giáp và **choáng 1.2s**. Mở **Thánh Địa** bán kính 5 đv trong 7/8/9s |

**Bị động của S1 — Tôi Luyện:** mỗi lần dùng S1 trúng tướng, nhận **+0.6 giáp và +0.6 kháng phép vĩnh viễn**, giữ qua các hiệp tới hết trận. Tối đa 6 lần mỗi hiệp, cả trận không có trần.

**Khi có Thánh Địa:**
- **Augustus** nhận +50/75/100 giáp và kháng phép, Đức Tin đầy ngay và **chiêu không tốn Đức Tin**.
- **Augustus và đồng đội đứng trong vùng: miễn khống chế.** Khống chế đang chịu cũng được xóa lúc vùng mở.
- **Mọi đồng đội trên sân**, dù ở đâu, nhận **Ban Phước**: +20/30/40 giáp và kháng phép, +20% tốc chạy, cùng thời gian với Thánh Địa.
- **Solo:** không có đồng đội nên Augustus tự hưởng luôn Ban Phước.

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Vào trận** | S3 lao tới, choáng → đòn Chùy Thánh → S1 chạm |
| **Giữ chân** | S2 khiêu khích → S1 giữ, quay chùy lên những kẻ buộc phải đánh mình → buông |
| **Đẩy xuống vực** | S3 đáp xuống **phía trong** của địch đang đứng gần mép → S1 chạm đẩy 1.5 đv |
| **Cứu bạn** | S3 ném qua người bạn *(bạn có Khiên Phép)* → đáp xuống giữa bạn và địch → S2 khiêu khích |
| **Đại chiến** | S4 → S1, S2, S3 liên tục vì không tốn Đức Tin, giáp cao nhất nên chùy nặng nhất |

### Luật chạy
1. **Song giáp** trong mọi công thức lấy giá trị **lúc chiêu trúng**, đã gồm trang bị, Đức Tin, Tôi Luyện, Thánh Địa. Sát thương từ song giáp là sát thương phép.
2. **Trừ Đức Tin** sau khi chiêu tung ra, nên chính chiêu đó vẫn được tính với giáp trước khi trừ. Riêng S1 giữ trừ lúc buông. Thiếu Đức Tin thì không dùng được chiêu.
3. **Bị đánh** tính cả khi đòn trúng vào khiên hoặc bị Khiên Phép chặn. Chiêu nhiều nhát: mỗi chiêu chỉ cho 8 Đức Tin mỗi 0.5s. Cháy, độc không cho Đức Tin.
4. **Khiên Phép:**
    - Chặn trọn chiêu đầu tiên trúng. Chiêu nhiều nhát: chặn mọi nhát của lần dùng đó trong 0.5s.
    - Với **chiêu cuối**: chặn hết khống chế và đẩy, nhưng chỉ giảm **50% sát thương**.
    - Không chặn đánh thường, vùng cháy đang nằm sẵn, phép bổ trợ và trang bị.
    - Có tối đa **2 lớp**: một của nội tại (giữ tới khi vỡ), một của S3 (4s). Mỗi chiêu chỉ phá một lớp, lớp của S3 vỡ trước.
    - Đồng hồ 15s bắt đầu đếm khi lớp của nội tại **vỡ**. Đầu hiệp có sẵn một lớp.
5. **Hồi Phục** dừng ngay khi có ai trong hai người chịu hoặc gây sát thương. Hai người đều đầy máu thì không tiêu Đức Tin. Võ Đài: người bạn được chọn lại mỗi giây.
6. **S1 chạm và giữ:** giữ quá 0.25s là vào kiểu Giáng. Buông trước 0.4s vẫn ném được nhưng chỉ 70% sát thương; từ 0.8s là đủ 100%. Hết 1.2s tự ném. Bị choáng, hất tung khi đang quay: hủy, hồi còn một nửa, không mất Đức Tin. Quay chùy không đẩy, chỉ kiểu Quét mới đẩy.
7. **Đẩy của S1** lên một địch: tối đa 1 lần mỗi 4s, lần khác chỉ gây sát thương. Hướng đẩy từ tâm Augustus ra ngoài.
8. **Tôi Luyện** cộng một lần cho mỗi lần dùng S1, dù trúng mấy người, mấy nhát. Chỉ tính trúng tướng thật.
9. **Khiêu khích:** địch quay sang đánh thường vào Augustus, không dùng được chiêu; vẫn tự đi lại, vẫn dùng được phép bổ trợ và trang bị kích hoạt. Ra xa quá 5 đv thì hết. Kháng Hiệu Ứng rút ngắn. Không áp lại lên cùng một người trong 6s.
10. **S3:** khiên bay 14 đv/giây, xuyên qua người, dừng ở tường, bay qua được vực nhưng không đáp xuống vực: khi đó dừng ở mép gần nhất trên đường bay. Augustus lao tới sau 0.15s, bay qua đầu người khác, không bị cản nhưng choáng thì rơi xuống tại chỗ. Trong lúc khiên rời tay, S2 không dùng được. Mỗi đồng đội nhận Khiên Phép một lần cho mỗi lần ném.
11. **S4:** bị choáng trong 0.4s giơ chùy thì hủy, hoàn nửa hồi. Thánh Địa nằm yên tại chỗ. Augustus ra khỏi vùng: vẫn giữ giáp và chiêu miễn phí, chỉ mất miễn khống chế. Miễn khống chế **không gồm bị đẩy**: vẫn rớt vực được. Augustus chết thì Thánh Địa tắt, Ban Phước của đồng đội còn tối đa 2s.
12. **Trần khống chế:** choáng và khiêu khích từ Augustus lên một địch cộng lại tối đa **2.5s trong mỗi 6s**. Vượt thì đổi thành chậm 30%.
13. Giáp từ Tôi Luyện hiện bằng con số nhỏ cạnh biểu tượng giáp, cả hai bên đều thấy.

| Cấp | Nhánh 1 *(Chùy Thép: gây sát thương)* | Nhánh 2 *(Người Bảo Hộ: che chở)* | Nhánh 3 *(Bất Hoại: càng lâu càng cứng)* |
|---|---|---|---|
| **3** | **Xích Dài:** tầm quay 2.6→3.1 đv, tầm ném 7→8 đv | **Bàn Tay Ấm:** Hồi Phục mạnh hơn 30%, bắt đầu sau 3s | **Vững Tâm:** đầu hiệp có 80 Đức Tin |
| **6** | **Nhịp Chùy:** Chùy Thánh mỗi 3.5s thay vì 5s | **Lời Thề:** khiên S2 trao cho đồng đội gần nhất trong 5 đv 50% giá trị. Solo: khiên S2 +20% | **Tôi Hai Lửa:** Tôi Luyện cho +0.9 thay vì +0.6 |
| **9** | **Giáng Tội:** S1 giữ đủ 0.8s thì chùy rơi xuống **choáng 0.5s** kẻ ở giữa 0.7 đv | **Khiên Vọng:** Khiên Phép vỡ thì hồi 5% máu tối đa cho người đang mang nó | **Gai Thánh:** đang có khiên S2, kẻ đánh thường mình chịu lại 10% song giáp sát thương phép |
| **12** | **Phán Truyền:** trong Thánh Địa, Chùy Thánh ở **mọi** đòn thường, 60% phần cộng thêm | **Cùng Một Đức Tin:** một lần mỗi hiệp, đồng đội trong Thánh Địa nhận đòn chí tử thì còn 1 máu và miễn sát thương 1s. Solo: áp cho chính mình | **Thành Lũy Sống:** Thánh Địa đi theo Augustus |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Kéo chùy ra sau hông | Chùy vung vòng cung ngang, khiên giữ trước ngực | Nặng, bụi sáng văng |
| Chùy Thánh | Đầu chùy sáng trắng, có vòng chữ | Vung dọc từ trên xuống | Dấu mặt trời in trên sàn, khựng vừa |
| S1 Quét | Xoay hông, dây xích căng | Một vòng tròn trọn, vệt sáng xanh ngọc | Địch bật ra, tiếng chuông trầm |
| S1 Giáng | Chùy quay trên đầu, mỗi vòng nhanh và sáng hơn | Buông tay, xích kéo dài, chùy rơi như sao băng nhỏ | Sàn lõm, sóng bụi, khựng mạnh |
| S2 | Cắm khiên xuống đất | Vòng sáng tỏa 3 đv, mắt địch hiện dấu khiên nhỏ | Tiếng đập khiên ba nhịp |
| S3 | Xoay người ném như ném đĩa | Khiên xoay tít, để lại đường sáng; Augustus nhảy theo, bắt khiên giữa không trung | Đáp một gối, khiên đập sàn, vòng sáng nứt ra |
| Khiên Phép | — | Vỏ sáng mỏng hình lục giác quanh người | Vỡ như kính, chữ "CHẶN" |
| Hồi Phục | Quỳ một gối, chống chùy | Sợi sáng nối sang người bạn | Hạt sáng bay lên |
| S4 | Giơ chùy, ngẩng mặt | Cột sáng rơi thẳng xuống, sàn hiện vòng thánh, cờ sáng mọc bốn phía | Địch bị ép khuỵu gối, khựng mạnh |

### Ngoại hình
**Ba điểm 🔑:** **chùy xích đầu tròn to** có gai tù, phát sáng · **khiên hình giọt nước** cao tới vai, khắc mặt trời mọc · **vòng hào quang bằng thép** gắn sau mũ.

| | |
|---|---|
| Khung | Đồ sộ, cao 2,0 đv, vai 0,95; dáng vững, trọng tâm thấp |
| Màu | Chủ thép trắng `#e9edf2` · phụ xanh ngọc lục `#2f8a6d` · nhấn đồng ấm `#c98f4a` · tóc và râu nâu hạt dẻ `#6b4630` |
| Đầu | Mũ sắt hở mặt, râu quai nón tỉa gọn, sẹo nhỏ ở chân mày; mắt hiền |
| Dựng khối | Giáp tấm lớn vát cạnh, vạt vải xanh ngọc 〰 trước và sau, sách nhỏ có khóa treo ở hông |
| Vũ khí | Chùy đường kính 0,5, xích 1,2 đv dài ra được khi ném. Khiên cao 1,3 rộng 0,8 |
| Đức Tin | Các rãnh trên giáp sáng xanh ngọc dần từ ngực ra tay chân. Đầy: vòng hào quang quay chậm |
| Tôi Luyện | Cứ thêm 5 giáp vĩnh viễn thì giáp có thêm một nẹp đồng, tối đa 6 nẹp |
| Thấp máu | Giáp nứt, ánh sáng lọt qua vết nứt mạnh hơn |

**Khác với các tank khác:** Valerius khiên to xanh dương, cầm vũ khí ngắn; Ariston vàng, râu trắng, cầm đao; Regina đỏ, giáo cờ. Augustus **trắng và xanh ngọc, chùy xích**.
**Điệu bộ:** đi chậm, nặng; gật đầu chào đối thủ trước hiệp; thắng thì chống chùy cầu nguyện, không ăn mừng.
**Thoại:** "Đánh nữa đi. Ta vẫn đứng đây." · "Đứng sau ta." · S4: "Ánh sáng ở cùng chúng ta."

**🤖 Tự chơi**
- **Vào trận bằng S3** khi địch trong 5–7 đv và vừa dùng chiêu lướt. Không ném S3 qua vực nếu chỗ đáp không chắc.
- **Giữ Đức Tin trên 40.** Dưới 40 thì mềm và không đủ cho S3 rồi S2; đánh thường và đứng chịu đòn nhẹ để đầy lại.
- **S1 chạm** khi địch ở sát, khi cần tách địch ra, hoặc sau lưng địch là tường hay vực. **S1 giữ** khi địch đang choáng, bị khiêu khích, hoặc đứng ngoài 3 đv.
- Mỗi hiệp cố trúng đủ **6 lần S1** để lấy hết Tôi Luyện, nhưng không đuổi theo địch chỉ vì việc đó.
- **S2** khi địch sắp xả chuỗi: khiêu khích làm nó không dùng được chiêu. Không dùng S2 lúc địch đã hết chiêu.
- **Còn Khiên Phép thì đứng lên đỡ chiêu lớn**, hết Khiên Phép thì lùi nửa bước chờ.
- **S4** khi có từ một địch trong 3.5 đv và: máu mình 30–60%, hoặc địch sắp dùng chuỗi khống chế, hoặc bạn đang bị khống chế. Đánh trong Thánh Địa tới hết giờ, dùng hết chiêu vì đang miễn phí.
- Hai bên tách ra mà Đức Tin trên 50 và máu dưới 80%: lùi khuất tầm 4s để Hồi Phục.
- **Mua đồ:** giày Thép hoặc Thủy Ngân → Tường Thành → Đai Bàn Thạch → Chuông Phán Xử → Xích Kìm Hãm; kích hoạt Găng Từ Trường. Ưu tiên món có cả giáp lẫn kháng phép, vì chùy ăn cả hai.
- **Cấm:** đẩy địch ra xa khi bạn đang dồn sát thương vào nó; dùng S4 khi không có địch nào trong 4 đv, trừ để xóa khống chế cho bạn.

**🤝 Võ Đài** — Vai Mở và Bảo kê. Đứng cách bạn không quá 5 đv. S3 nên bay **qua người bạn** rồi mới tới địch. S4 mở ở chỗ bạn đang đánh, không phải chỗ mình đang đứng xa. Giữa hai đợt giao tranh, đứng cạnh bạn 4s để hồi máu cho cả hai.
**👁 Gặp Augustus** — **Thả một chiêu nhỏ trước** để phá Khiên Phép rồi mới dùng chiêu lớn. Đừng bắn rải đều: đòn lắt nhắt chỉ nuôi Đức Tin. Sát thương chuẩn, xuyên giáp, xuyên phép là khắc tinh. **Đừng để rảnh tay 4s**, vì Augustus hồi được rất nhiều. Chùy quay trên đầu thì tiến sát vào hoặc ra ngoài 7 đv. Thánh Địa mở: chạy ra và chờ 7–9s, hoặc **đẩy xuống vực**, vì miễn khống chế không chống được đẩy. Trận càng dài Augustus càng cứng, nên thắng sớm.

---

## 3. Bài thử
**Antony**
1. S1 cấp 3 gọi 4 cây, trúng 4: S1 hồi ngay, lần sau 8 cây, tốn 80 mana. Trúng 6: lần sau 12 cây, tốn 120. Trúng 5: vào hồi chiêu, lần sau 4 cây.
2. Gọi 4 cây, đánh thường trúng 1, ném hết 3 cây trúng 1: tổng 2, đủ một nửa, lần sau 4 cây.
3. Cần gọi 32 cây mà còn 200 mana: gọi 20 cây, mana về 0. Trúng 10: được tính là đủ một nửa.
4. S1 cấp 5, 400 SMPT, 16 cây trúng một địch đầy máu, 0 kháng phép: (4 × 80) + (4 × 40) + (8 × 20) = 640.
5. Gọi 128 cây trên máy yếu: không giật, cả lượt ném xong trong 0.5s, đếm đúng số cây trúng.
6. Mang Sách Vạn Trang (+300 mana): mana tối đa tăng 450, SMPT tăng thêm 22.5 ngoài chỉ số của món.
7. S2 cấp 5 còn 9s hồi, 6 cây S1 trúng: còn 3s. Bấm S2 lần hai trong vòng 1.5s: không cho.
8. 13 cây trúng khi S3 đang hồi: S3 hồi ngay, bộ đếm còn 3.
9. Bấm P trong lúc S2 cảnh báo: địch bị trói 0.9s, giáo vẫn trồi lên đúng 1s, vũng sau đó tồn tại 3s.
10. S4 cấp 3, 400 SMPT, hút 14 cây đang đứng và 2 vùng vàng: 70% + 30% = +100%, tức 1960 lên địch đầy máu 0 kháng phép, rồi mới áp trần 65% máu tối đa. Thay 14 cây đứng bằng 14 cây cắm dưới đất: 28% + 30% = +58%.
11. Bị choáng, bị đẩy lúc đang tụ S4: không có tác dụng. Bị choáng trong 0.8s sau khi ném: dính bình thường.
12. Võ Đài: chuỗi đã tốn 280 mana, giáo hạ một tướng: nhận 280 × 60% × 1.5 = 252 mana.
13. Trâm Sao, ném trúng 32 cây, số gốc 5: hoàn 5 × 10 × 60% × 1.5 = 45 mana.
14. Có 10 cây cắm dưới đất và 1 vũng cũ, bấm S2 ở chỗ khác: sau 1s cả hai vùng cùng trồi giáo, 10 cây bay về, hồi 30 mana.
15. S1 cấp 5, 400 SMPT, 8 cây thu về trúng một địch 0 kháng phép đầy máu: (4 × 24) + (4 × 12) = 144. Chuỗi x và hồi S2, S3 không đổi.
16. S1 đang có 4 cây đứng chờ, bấm S2: 4 cây đó vẫn đứng yên.
17. AI cầm Antony: trong 20 hiệp, ít nhất 60% lượt ném hết trúng từ một nửa trở lên; ít nhất một hiệp lên tới 16 cây; ít nhất một nửa số lần S2 có thu giáo.

**Augustus**
1. Cấp 9, Đức Tin 100: +28.5 giáp và +28.5 kháng phép. Dùng S3: Đức Tin còn 70, chỉ số giảm theo ngay.
2. Bị 10 đòn thường trong 1s: chỉ nhận 20 Đức Tin.
3. Khiên Phép gặp chiêu 5 nhát trong 0.4s: chặn cả 5. Gặp chiêu cuối có choáng: không choáng, chịu 50% sát thương.
4. Có 2 lớp Khiên Phép, trúng 1 chiêu: vỡ lớp của S3, còn lớp của nội tại.
5. S1 trúng 7 lần trong một hiệp: giáp và kháng phép vĩnh viễn tăng 3.6. Hiệp sau vẫn còn.
6. Giữ S1 0.3s rồi buông: chùy ném ra với 70% sát thương. Bị choáng khi đang quay: không mất Đức Tin.
7. S1 cấp 5 giữ đủ, 0 SMPT, song giáp 300, địch 0 kháng phép: chùy rơi gây 190 + 75 = 265.
8. S3 ném qua khoảng vực, chỗ đáp không có sàn: dừng ở mép, không rơi.
9. S3 bay qua đồng đội: người đó có Khiên Phép 4s. Bay qua vật triệu hồi: không có gì.
10. S2 rồi S3 rồi S4 lên cùng một địch: tổng khiêu khích và choáng không quá 2.5s trong 6s.
11. Trong Thánh Địa bị choáng: không có tác dụng. Bị đẩy khỏi mép: rơi và chết.
12. Ngoài giao tranh 4s, cấp 9, song giáp 250, Đức Tin 100: mỗi giây hồi 68, hết Đức Tin sau 10s. Bị trúng một đòn: dừng ngay.
13. Võ Đài: đồng đội ở góc sân xa vẫn nhận Ban Phước khi S4 mở, nhưng không được miễn khống chế.
14. Đấu 50 trận với từng tướng trong 6 tướng mẫu. Nếu hiệp trung bình dài quá 45s thì giảm khiên S2 và Hồi Phục trước.
