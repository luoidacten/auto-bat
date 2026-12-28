# ĐỢT 16 — Antony, Augustus, Livor, Yamada, Pactum, Euclid, Cresia, Kestrel Dune, Zafir

> Tài liệu ý tưởng, **không có code**. File này có đủ: chỉ số, chiêu, luật chạy từng bước, nhánh, hoạt ảnh, ngoại hình, cách AI chơi, bài thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `200/300/400` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. "Hồi 7→5 · 40" là hồi chiêu giây và mana. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng. Khiên = giáp ảo. **Song giáp = giáp + kháng phép cộng lại.**
> Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Rớt vực là chết ngay, không gì cứu được.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Antony** | Pháp Sư Dồn Dame | 1400 +160 | 53 +2.8 | 25 +3.6 | 30 +1.5 | 0.70 +1.8% | 3.4 | 5.5 | Mana 480 +55 | `#ffc53a` |
| **Augustus** | SP Tank | 1580 +178 | 64 +3.3 | 36 +4.2 | 33 +2.0 | 0.62 +1.5% | 3.4 | 2.2 | Đức Tin 100 | `#e9edf2` |
| **Livor** | Đấu Sĩ PT | 1480 +168 | 54 +2.9 | 29 +3.8 | 32 +1.8 | 0.70 +2.5% | 3.5 | 1.8 | Không có *(tự mất máu)* | `#8bd13a` |
| **Yamada** | Đấu Sĩ VL | 1500 +168 | 64 +3.5 | 30 +3.9 | 31 +1.8 | 0.68 +2.5% | 3.5 | 2.0 | Mana 320 +40 | `#b3202c` |
| **Pactum** | SP DPS | 1350 +155 | 54 +2.8 | 23 +3.7 | 30 +1.4 | 0.66 +2.5% | 3.35 | 5.8 | Mana 340 +42 | `#1fa37a` |
| **Euclid** | Sát Thủ PT | 1400 +160 | 53 +2.8 | 25 +3.6 | 31 +1.6 | 0.68 +2% | 3.45 | 5.0 *(trong vùng 2.4)* | Mana 400 +45 | `#2fd6d0` |
| **Cresia** | Sát Thủ PT | 1400 +160 | 54 +2.8 | 26 +3.6 | 31 +1.6 | 0.72 +2% | 3.5 | 5.5 *(Song Đao 1.7)* | Mana 360 +42 | `#ec6f8e` |
| **Kestrel Dune** | Xạ Thủ VL | 1360 +157 | 58 +3.2 | 24 +3.7 | 30 +1.4 | 0.68 +2.5% | 3.4 | 6.0 *(khi ngắm 8→9)* | Mana 320 +40 | `#c9793f` |
| **Zafir** | Sát Thủ VL | 1460 +166 | 62 +3.4 | 28 +3.6 | 30 +1.6 | 0.74 +2.8% | 3.65 | 1.7 | Mana 300 +36 | `#4f79c4` |

> **Tên dễ lẫn:** Augustus *(hiệp sĩ, file này)*, Aurelion *(sáu vũ khí, `DOT_15.md`)*, Aurelia *(thiếu nữ dùng súng, `DOT_14.md`)*, Aurum *(nhà giả kim, `DOT_10.md`)*. Trong code dùng tên đầy đủ, không viết tắt.

> **Luật chung của các Đại Tội:** tướng Đại Tội nào cũng có một nội tại mang tên **Đại Tội: [tên tội]** và một **Dấu Đại Tội** trên người. Hiện có: Gorm *(Phàm Ăn, `DOT_11.md`)*, Aurelion *(Kiêu Ngạo, `DOT_15.md`)*, Livor *(Đố Kỵ)*, Pactum *(Lòng Tham)*, Belphegor *(Lười Biếng, `DOT_17.md`)*. Dấu của Gorm: **cái miệng đầy răng nhọn** giữa bụng, há rộng dần theo số lần ăn.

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

## 3. LIVOR (LEVIATHAN) — Đại Tội Đố Kỵ
*"Ăn mòn hết. Chỉ có mỗi ta." Thứ gì ngươi có mà ta không có, ta lấy. Không lấy được thì ta làm nó mục nát.*

> **Cách chơi trong ba câu:** máu Livor luôn chảy ra, chỉ gây sát thương mới sống được. Bám sát địch, phủ Ăn Mòn cho giáp nó tan. Địch hơn mình ở chỗ nào thì cướp đúng chỗ đó, rồi hiện nguyên hình kết thúc.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Đại Tội: Đố Kỵ** | Đánh thường gây **toàn bộ sát thương phép**, thêm Đòn Phép 8 +1.5/cấp +15% SMPT. Livor luôn so mình với địch gần nhất ở năm thứ: **giáp, kháng phép, tốc đánh, tốc chạy, giáp ảo**. Thứ nào địch **hơn** thì biểu tượng thứ đó sáng xanh trên đầu địch, và S2 cướp thứ đó mạnh **×1.5** *(riêng giáp ảo: thêm 15 điểm %, luật 6)* |
| **Ăn Mòn** | Mỗi đòn thường và mỗi chiêu trúng đặt 1 tầng, kéo dài 4s, tối đa **6 tầng**. Mỗi tầng: **giảm 3% giáp và kháng phép**, đốt **0.2% máu tối đa mỗi giây** (+0.02% mỗi 100 SMPT), sát thương phép |
| **Khế Ước Ác Quỷ** | Không có mana. Từ giây thứ 3 của hiệp, Livor **mất 3% máu tối đa mỗi giây**. Bù lại, hồi máu bằng **100% sát thương gây ra**, kể cả sát thương đốt |

### Ba chiêu và chiêu cuối
| Ô | Tên | Hồi | Tác dụng |
|---|---|---|---|
| **S1** | **Vùng Acid** | 9→6s | Tiết acid thành vùng bán kính 2.8 đv, **đi theo người** trong 3s. Mỗi 0.5s gây 10→30 +10% SMPT *(tổng 60→180 +60%)*, chậm 25%. Mỗi 1s đặt 1 tầng Ăn Mòn |
| **S2** *(lần 1)* | **Của Ta** | 14→10s | Hít vào 0.35s rồi hấp thụ mọi địch trong 3.5 đv: 70→190 +50% SMPT, 1 tầng Ăn Mòn. **Cướp trong 5s:** 10→18% giáp và kháng phép, 10→20% tốc đánh, 8→14% tốc chạy. **Cướp giáp ảo:** 40→70% giáp ảo địch đang có chuyển thành của Livor trong 4s. Địch đủ 6 tầng Ăn Mòn thì cướp kéo dài thêm 2s |
| **S2** *(lần 2)* | **Giờ Là Của Ta** | trong 4s | Nhảy lùi 4 đv, để lại vũng acid 1.5 đv trong 2s: chậm 25%, 1 tầng Ăn Mòn |
| **S3** | **Trườn** | 15→11s | Hóa rắn 1.5→2.5s: **+40→60% tốc chạy, giảm 40→60% sát thương nhận**, đi xuyên người, không bị làm chậm. Trườn qua ai thì cắt 30→90 +25% SMPT và 1 tầng, mỗi người một lần. Đánh thường để kết thúc sớm: chồm tới 1.5 đv **cắn**, đòn đó thêm 40→120 +30% SMPT và 2 tầng |
| **S4** | **Hiện Nguyên Hình: Leviathan** | 110/95/80s | Lột xác 0.6s, gầm trong 4 đv: 150/225/300 +50% SMPT và 3 tầng. Thành **rắn quái khổng lồ 8/9/10s**: +20/25/30% sát thương gây ra, +30/40/50% tốc đánh, +20% tốc chạy, tầm đánh 1.8→3 đv, đòn thường quét hình quạt 90°. Ăn Mòn tối đa **10 tầng**. Đổi lại Khế Ước đòi **5% máu mỗi giây** thay vì 3% |

**Chiêu liên kết với nhau:**
| Đang có | Làm thêm | Thành ra |
|---|---|---|
| S1 đang bật | S3 | Acid chảy theo đường trườn, để lại **vệt acid** rộng 1.2 đv trong 2s, sát thương và tầng như S1 |
| S1 đang bật | S2 lần 1 | Vùng acid bị hút ngược vào: S2 rộng **4.5 đv**, S1 kết thúc ngay và gây nốt phần sát thương còn lại lên người trúng S2 |
| S3 | Cắn trúng | S2 giảm 2s hồi |
| Đang là Leviathan | S1 | Vùng rộng 4 đv |
| Đang là Leviathan | S2 | Đồ cướp được **không trả** cho tới khi hết dạng. Dùng lại S2 thì cộng thêm, tối đa 2 lần cướp mỗi người |

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Vào trận** | S1 → S3 trườn vào *(vệt acid)* → cắn → đánh thường tới đủ 6 tầng |
| **Cướp khiên** | Chờ địch bật giáp ảo → S2 lần 1 → đánh → S2 lần 2 khi địch phản công |
| **Rút** | S2 lần 2 nhảy lùi → S3 trườn vòng qua cột |
| **Lật kèo** | Máu 30–50%: S4 → S1 → S2 → đánh thường. Đủ 10 tầng, giáp địch mất 30%, mỗi nhát hồi gấp mấy lần máu đang chảy |

### Luật chạy
1. **Mất máu của Khế Ước** không phải sát thương: không giảm được, không kích món đồ nào, **không kéo xuống dưới 10% máu tối đa**. Tạm ngưng khi hai bên chưa vào hiệp hoặc Livor đang hóa vàng.
2. **Hồi máu** tính trên máu và giáp ảo địch **thật sự mất**, sau giáp và kháng phép. Phần vượt quá máu còn lại của địch không tính. Trúng vật triệu hồi, ảo ảnh: hồi 30%. Một chiêu trúng hai tướng: người thứ hai hồi 50%.
3. Hiệu ứng **giảm hồi máu** có tác dụng đầy đủ lên Khế Ước. Hút máu từ trang bị **không cộng thêm** cho Livor.
4. **Ăn Mòn** dùng một đồng hồ chung cho mọi tầng, tầng mới làm mới 4s. Một lần dùng chiêu chỉ đặt đúng số tầng đã ghi. Địch rời khỏi, đồng hồ hết thì mất mọi tầng.
5. **So kè của Đố Kỵ** dùng chỉ số hiện tại của hai bên, trước khi cướp. Giáp ảo: địch đang có nhiều hơn Livor là hơn.
6. **Cướp** tính % trên chỉ số của địch **chưa trừ Ăn Mòn**. Địch mất bao nhiêu, Livor được bấy nhiêu. Giáp ảo cướp được không nhân 1.5 mà cướp thêm **15 điểm %** nếu địch hơn. Trúng hai địch: cướp cả hai, mỗi chỉ số Livor nhận tối đa bằng 150% người bị cướp nhiều nhất.
7. **Nhảy lùi** hướng ra xa địch gần nhất, bay qua được người và vực. Chỗ đáp không có sàn thì đáp ở điểm có sàn gần nhất trên đường bay. Không có lần 1 trúng ai thì vẫn nhảy được.
8. **Trườn:** không dùng được chiêu khác, trừ S2. Choáng, hất tung thì ngắt. Vẫn bị đẩy, vẫn rớt vực. Khế Ước vẫn chảy.
9. **S4:** trong 0.6s lột xác miễn khống chế nhưng vẫn bị đẩy. Hồi chiêu S4 đếm từ lúc hết dạng. Leviathan to gấp 1.6 nên dễ trúng đòn hơn. Tiếng gầm tính vào trần 65% máu của chiêu cuối. Hết dạng: trả hết đồ cướp, về người trong 0.3s.
10. Hai Livor đánh nhau: cả hai cướp được của nhau, đồ đang cướp không bị cướp lại.

| Cấp | Nhánh 1 *(Acid: làm mục nát)* | Nhánh 2 *(Kẻ Cướp: lấy của người)* | Nhánh 3 *(Rắn Quỷ: bám và sống)* |
|---|---|---|---|
| **3** | **Acid Đặc:** S1 chậm 25→35% | **Tay Dài:** S2 rộng 3.5→4.2 đv | **Da Trơn:** S3 thêm 0.5s |
| **6** | **Ăn Tới Xương:** tầng Ăn Mòn kéo dài 6s | **Thèm Muốn:** địch hơn mình từ 3 thứ trở lên: Livor +10% sát thương lên nó | **Nọc:** cú cắn S3 giảm 40% hồi máu của địch trong 3s |
| **9** | **Vỡ Vụn:** đủ 6 tầng: gây thêm 6% máu tối đa một lần, mỗi địch cách nhau 8s | **Không Trả:** S2 hồi nhanh hơn 1s cho **mỗi thứ** cướp được với hệ số 1.5 | **Lột Da:** dùng S3 thì xóa làm chậm, trói và hồi 6% máu đã mất |
| **12** | **Chỉ Còn Mỗi Ta:** khi là Leviathan, mỗi tầng Ăn Mòn giảm 4% giáp và kháng phép thay vì 3% | **Ta Hơn Ngươi:** hiện ra Leviathan thì cướp ngay một lần như S2, miễn phí | **Khế Ước Mới:** là Leviathan mà máu chạm 0 thì còn 1 máu và **sống tiếp 2.5s**; không hồi lên quá 15% lúc hết giờ thì chết. Mỗi hiệp một lần |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Tay rụt về, móng ướt acid | Vả ngang, vệt xanh nhớt | Giáp địch xèo khói, bong một mảng |
| Khế Ước | — | Máu đen nhỏ giọt sau mỗi bước, dây xích mờ thắt ở cổ | Gây sát thương thì sợi máu xanh bay về miệng |
| S1 | Khom người, lưng phồng | Acid tràn ra quanh chân, bong bóng nổ lách tách | Mép áo, vũ khí địch rỗ lỗ |
| S2 lần 1 | Há miệng quá cỡ, hít sâu | Biểu tượng chỉ số bị giật khỏi người địch, bay vào ngực | Địch xám màu đi, Livor hiện một mảnh giáp giống của địch |
| S2 lần 2 | Cười, lùi vai | Bật ngược ra sau, tay ôm chặt thứ vừa cướp | Vũng acid nổ nhỏ |
| S3 | Thân đổ sấp, chân dính lại | Rắn dài trườn sát đất hình chữ S | Cắn: ngoi lên phập hàm, khựng vừa |
| S4 | Ôm mặt, da rách từ sống lưng | Leviathan chui ra khỏi lớp da người, vươn cao | Gầm rung màn hình, sàn ướt acid, khựng mạnh |

### Ngoại hình
**Ba điểm 🔑:** **thân trên người gầy, cổ dài bất thường** · **áo choàng chắp vá từ giáp của kẻ khác**, mỗi mảnh một màu · **đôi mắt xanh lè lệch cỡ**, mắt trái to hơn.

| | |
|---|---|
| Khung | Gầy, cao 1,85 đv, vai 0,6, lưng gù, tay dài quá gối. Leviathan: thân rắn dài 4,5 đv, phần dựng lên cao 2,9 đv |
| Màu | Chủ xanh acid `#8bd13a` · phụ rêu đen `#24301f` · nhấn tím bầm `#6d4a7c` · da xám ngà `#b9b79f` |
| Đầu | Tóc đen ướt bết, miệng rách tới mang tai, lưỡi chẻ. Leviathan: đầu rắn có sáu mắt lệch, vây cổ xòe |
| Dấu Đại Tội | **Con mắt bị rắn quấn**, trên cổ phải. Mỗi thứ địch hơn mình thì một vòng quấn sáng lên, đủ năm vòng thì mắt mở trừng |
| Đồ cướp được | Trong lúc giữ: vai hoặc tay mọc một mảnh giáp mang **màu chủ của địch** |
| Thấp máu | Xích ở cổ thắt chặt, da nứt lộ vảy |

**Khác với các quái vật khác:** Gorm béo tròn, bụng phệ; Galo là thú bốn chân; Dracula thanh lịch, đỏ. Livor **gầy, dài, xanh acid, mặc đồ chắp vá**.
**Điệu bộ:** nghiêng đầu nhìn trang bị của địch, bắt chước nửa chừng tư thế của địch trước hiệp. Thắng thì ôm đồ cướp được, không nhìn ai.
**Thoại:** "Đẹp đấy. Của ta." · "Sao ngươi lại có, còn ta thì không?" · S4: "Ăn mòn hết... chỉ có mỗi ta!" · Gặp Aurelion: "Đứng cao thế... ngã xuống đi." · Gặp Gorm: "Ngươi ăn. Ta thèm." · Gặp Pactum: "Kho của ngươi, ta muốn hết."

**🤖 Tự chơi**
- **Không bao giờ đứng ngoài.** Quá 4s không gây sát thương thì phải vào, trừ khi địch đang ở dạng chỉ có vài giây.
- **Vào** bằng S1 rồi S3. Không trườn thẳng vào khi địch còn chiêu đẩy và mình đứng gần mép.
- **S2 lần 1** ưu tiên: địch vừa bật giáp ảo → địch hơn mình từ 3 thứ → địch đủ 6 tầng. Không có điều nào thì giữ tối đa 4s rồi dùng.
- **S2 lần 2** giữ lại, chỉ nhảy khi địch bắt đầu chiêu lớn hoặc mình dưới 35% máu.
- **S3** để né chiêu lớn hoặc để đuổi. Đủ gần 1.5 đv và địch hết chiêu lướt thì cắn.
- **S4** khi máu 30–60%, địch trong 3.5 đv, và S1 hoặc S2 sẵn sàng. Không mở khi địch đang chạy và còn 2 chiêu lướt.
- **Mua đồ:** giày Thủy Ngân → Ma Vực Chùy → Giáp Phù Văn → Quyền Trượng Hư Không → Trái Tim Núi; kích hoạt Đai Tên Lửa. Không mua món hút máu.
- **Cấm:** dùng S4 khi máu dưới 15% và không có địch trong 3 đv; nhảy lùi về phía vực.

**🤝 Võ Đài** — Vai Sát thương. Bám **người nhiều giáp nhất**, vì ở đó cướp được nhiều nhất và làm mềm cho đồng đội. Bạn dồn ai thì phủ tầng lên người đó.
**👁 Gặp Livor** — **Thả diều.** Không chạm được ai thì nó tự chảy hết máu. Mua giảm hồi máu từ món 2. Đừng bật khiên khi S2 của nó còn; chờ nó hít xong rồi mới bật. Đủ 6 tầng thì rời ra 4s. Leviathan hiện hình: chạy, dùng đẩy và choáng, vì nó mất 5% máu mỗi giây.

---

## 4. YAMADA — Lưỡi Gươm Báo Thù
*Kẻ nào chạm vào ta, tên kẻ đó được khắc lên lưỡi kiếm.*

> **Cách chơi trong ba câu:** để địch ra tay trước, nó sẽ mang Dấu Báo Thù. Lùi lại, tra kiếm, mở Vùng Cấm Kiếm rồi ép địch phải bước vào hoặc dùng chiêu trong đó. Máu càng thấp kiếm càng sắc, và kiếm trận S4 biến cả khoảng sân thành cái bẫy.

### Nội tại — Oán Niệm Trỗi Dậy
| Phần | Tác dụng |
|---|---|
| **Dấu Báo Thù** | Kẻ địch **đầu tiên** gây sát thương lên Yamada, hoặc bị S2 trúng, bị khắc Dấu 6s: nhận thêm **10% sát thương** từ Yamada. Hạ gục kẻ mang Dấu: hồi **15% máu tối đa** và giảm **50% hồi** các chiêu thường |
| **Trả Đủ** | Trong 6s của một Dấu, Yamada gây được từ **15% máu tối đa** của kẻ đó: hồi 5% máu tối đa, giảm 20% hồi các chiêu thường. Mỗi Dấu một lần. *(Phần này để Dấu có ích ở Solo, nơi hạ gục là hết hiệp)* |
| **Kiếm Ý Bất Khuất** | Máu càng thấp càng sắc: tăng đều tới **+15% sát thương và +18% hút máu** khi còn 35% máu trở xuống |

### Ba chiêu và chiêu cuối
| Ô | Tên | Hồi · Mana | Tác dụng |
|---|---|---|---|
| **S1** | **Đoạn Nghĩa Trảm** | 6.5→5s · 30 | Kiếm khí đen đỏ dài 5.5 đv, rộng 1 đv: 55→155 +65% SMVL, **kéo địch về phía mình 1.2 đv**. Dùng được khi đang đứng trong S3 mà không hủy vùng, khi đó dài **7 đv** |
| **S2** | **Truy Hồn Bộ** | 10→8s · 40 | Lướt xuyên địch 4 đv: 70→190 +65% SMVL, khắc Dấu Báo Thù. Trúng kẻ vừa ăn nhát chém của S3 hoặc S4 trong 3s qua: **giảm ngay 50% hồi S2** và thêm 6→10% máu đã mất của nó |
| **S3** | **Vùng Cấm Kiếm** | 13→10s · 45 | Lùi nhanh 2.5 đv, tra kiếm, **đứng yên tối đa 2.5s**, mở vùng bán kính **4.2 đv**. Địch bước vào, lướt, hoặc dùng chiêu trong vùng: bị rút kiếm chém ngay 30→70 +40% SMVL, **ngắt lướt**, chậm 35% trong 1s. Tối đa **3 nhát**. Trong lúc đứng yên: giảm 25% sát thương từ kẻ ở trong vùng |
| **S3** *(nhát cuối)* | **Đoạn Tội** | — | Nhát thứ 3, nếu trúng kẻ mang Dấu: thêm 20→60 +3% máu tối đa, **sát thương chuẩn**, và **đẩy lùi 1.5 đv** |
| **S4** | **Kiếm Trủng Trỗi Dậy** | 100/85/70s · 100 | Cắm kiếm 0.5s, tàn kiếm trồi lên thành Vùng Cấm Kiếm bán kính **6 đv trong 5s**, Yamada **tự do di chuyển**. Địch lướt, dùng chiêu, hoặc đánh trúng Yamada trong vùng: tàn ảnh chém 50/75/100 +20% SMVL. Địch ở rìa ngoài 1 đv bị chậm 30% |
| **S4** *(bấm lại hoặc hết 5s)* | **Trảm Báo Thù** | — | Kiếm trận khép vào tâm trong 0.6s: 250/375/500 +90% SMVL **+12/16/20% máu đã mất**. Cả chiêu tối đa 65% máu tối đa mỗi người |

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Kéo vào vùng** | S3 lùi, mở vùng → địch đứng ngoài rìa → S1 kéo 1.2 đv → bị kéo qua rìa là tính bước vào, chém |
| **Đòi nợ** | S3 chém trúng → bấm lại S3 để hủy sớm → S2 lướt theo *(giảm 50% hồi)* → đánh thường → S2 lần nữa |
| **Rớt vực** | S2 lướt ra phía trong của địch *(có Dấu)* → S3, lùi về phía giữa sân → nhát thứ 3 đẩy 1.5 đv ra mép |
| **Đại chiến** | S4 → S2 vào → đánh thường, S1 → địch phải chọn đứng im hoặc bị chém → bấm lại khi máu địch thấp nhất |

### Luật chạy
1. **Dấu:** một lúc chỉ một kẻ mang. Dấu mất thì 3s sau mới khắc được kẻ đánh trước tiên; S2 thì khắc ngay và chuyển Dấu sang người mới. Cháy, độc, vật triệu hồi đánh trúng thì khắc lên **chủ** của chúng.
2. **Trả Đủ và hạ gục** cùng xảy ra: nhận phần hạ gục, không cộng.
3. **Kiếm Ý** tăng đều từ 100% xuống 35% máu, ví dụ ở 67.5% máu được một nửa.
4. **Kéo và đẩy** lấy hướng từ Yamada. Kéo dừng khi cách Yamada 1 đv. Giữa hai người là vực thì địch bị kéo rơi thật.
5. **S3 kích khi nào:**
    - **Bước vào:** chân đi từ ngoài vào trong, gồm cả bị kéo, bị đẩy vào, dịch chuyển vào. Kẻ đứng sẵn trong vùng lúc mở **không** bị chém cho tới khi làm một trong ba việc.
    - **Lướt:** chém ngay lúc bắt đầu, địch dừng tại chỗ. Lướt từ ngoài vào: dừng ở 0.5 đv bên trong rìa.
    - **Dùng chiêu:** nhát chém tới khi chiêu vừa bắt đầu, **không hủy** chiêu đó.
    - Đánh thường, phép bổ trợ và trang bị không dịch chuyển thì **không** kích.
    - Cùng một người cách nhau ít nhất 0.4s. Hết 3 nhát thì vùng đóng.
6. **Phá thế S3:** bị choáng, hất tung, đẩy **từ kẻ ngoài vùng** thì vùng tắt, hồi còn 60%. Kẻ **trong vùng** dùng khống chế: bị chém trước, rồi khống chế vẫn có tác dụng và vùng tắt.
7. **Lùi 2.5 đv** ra xa địch gần nhất. Sau lưng là vực thì dừng ở mép, cách 0.5 đv. Tự đi, đánh thường, S2 hoặc bấm lại đều hủy đứng yên.
8. **Nhát rút kiếm** tính là chiêu, không chí mạng, không đánh trượt, không bị tường chặn. Vùng Cấm Kiếm hiện rõ dưới sàn cho cả hai bên.
9. **S4:** choáng trong 0.5s cắm kiếm thì hủy, hoàn nửa hồi. Mở xong thì choáng Yamada không tắt vùng, Yamada **chết thì tắt**, không có Trảm Báo Thù. Mỗi người bị tàn ảnh chém tối đa **4 lần**, cách nhau 0.6s. Tàn ảnh không ngắt lướt.
10. **S3 trong lúc S4:** được dùng. Một hành động của địch chỉ bị **một** nhát, lấy nhát của S3.
11. **Trảm Báo Thù** trúng mọi địch còn trong vùng lúc khép xong; kiếm đang khép nhìn thấy được 0.6s, ra khỏi vùng là thoát. Đòn này tính "máu đã mất" lúc trúng.

| Cấp | Nhánh 1 *(Rút Kiếm: canh vùng)* | Nhánh 2 *(Truy Sát: đuổi theo)* | Nhánh 3 *(Oan Hồn: càng gần chết càng mạnh)* |
|---|---|---|---|
| **3** | **Vùng Rộng:** S3 bán kính 4.2→4.7 đv | **Dai Dẳng:** Dấu 6→8s | **Máu Nóng:** Kiếm Ý đạt tối đa từ 45% máu |
| **6** | **Tĩnh Tâm:** đứng yên trong S3 giảm sát thương 25→35% | **Bước Theo:** nhát chém S3 cho +30% tốc chạy 1.5s về phía kẻ bị chém | **Uống Hận:** S1 trúng kẻ mang Dấu hồi 4% máu đã mất |
| **9** | **Bốn Nhát:** S3 tối đa 4 nhát, nhát thứ 4 mới là Đoạn Tội | **Song Hồn:** S2 có 2 lượt, hồi riêng +2s | **Không Buông:** dưới 35% máu, S3 không bị phá bởi khống chế từ ngoài vùng |
| **12** | **Kiếm Trủng Bất Động:** S4 kéo dài 7s, tàn ảnh chém tối đa 6 lần | **Truy Hồn Trảm:** bấm lại S4 thì Yamada dịch tới kẻ mang Dấu trong vùng, vùng khép quanh kẻ đó | **Chết Cũng Đòi:** nhận đòn chí tử khi S4 đang mở: Yamada thành oan hồn tới lúc Trảm Báo Thù chém xong. Hạ được kẻ mang Dấu bằng đòn đó thì **sống lại với 20% máu**, không thì chết. Mỗi hiệp một lần |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Kiếm hạ sau hông | Chém chéo, vệt đen viền đỏ | Tia máu mảnh như nét mực |
| Dấu Báo Thù | — | Chữ 仇 đỏ hiện trên ngực địch | Lưỡi kiếm khắc thêm một vạch |
| S1 | Xoay cổ tay, lưỡi kiếm tối đi | Kiếm khí dài, giữa đen rìa đỏ | Địch bị giật về phía trước, áo bay ngược |
| S2 | Hạ người, một gối gần đất | Người thành vệt đen, hiện ra sau lưng địch | Vết chém hiện trễ 0.1s, khựng vừa |
| S3 mở | Trượt lùi, tra kiếm, tiếng "cạch" | Vòng đỏ mảnh lan ra, xung quanh lặng tiếng | Yamada nhắm mắt, áo ngừng bay |
| S3 chém | Không thấy lấy đà | Một đường trắng cắt ngang, kiếm đã về vỏ | Khựng 0.08s, màu quanh nhát chém đảo đen trắng |
| Đoạn Tội | Mở mắt, mắt đỏ | Rút kiếm cả vòng | Địch bật lùi, chữ 仇 vỡ, khựng mạnh |
| S4 mở | Cắm kiếm xuống sàn | Hàng chục kiếm gãy trồi lên theo vòng, tro đen bay | Sàn nứt đỏ |
| Trảm Báo Thù | Rút kiếm khỏi sàn | Mọi kiếm bay vào tâm thành một nét chém khổng lồ | Khựng mạnh, tàn kiếm rơi leng keng |

### Ngoại hình
**Ba điểm 🔑:** **vỏ kiếm dài đỏ son** luôn ở tay trái · **áo tang trắng rách vạt, nhuộm đen từ gấu lên** · **mảnh kiếm gãy cài sau lưng xòe như cánh**.

| | |
|---|---|
| Khung | Thon, cao 1,85 đv, vai 0,68, đứng nghiêng người, trọng tâm thấp |
| Màu | Chủ đỏ son `#b3202c` · phụ đen tro `#1d1b20` · nhấn trắng tang `#e6e1d8` · tóc bạc xám `#8e8c93` |
| Đầu | Tóc dài buộc thấp, một lọn che mắt trái, sẹo ngang sống mũi |
| Vũ khí | Kiếm dài 1,25 đv, lưỡi đen có các vạch khắc; vỏ 1,3 đv |
| Dấu | Có kẻ mang Dấu thì các vạch trên lưỡi kiếm phát đỏ |
| Thấp máu | Màu đen lan lên hết áo, mắt đỏ, tàn kiếm sau lưng lơ lửng |

**Khác với các kiếm khách khác:** Ryoma đeo khăn đỏ; Kazuki bịt mắt, hai kiếm; Hakari áo trắng, kiếm cực dài. Yamada **áo trắng loang đen, vỏ đỏ son, tàn kiếm sau lưng**, và kiếm gần như lúc nào cũng nằm trong vỏ.
**Điệu bộ:** đứng im hơn mọi tướng khác, chỉ ngón cái đẩy nhẹ chuôi kiếm. Thắng thì lau kiếm, xóa một vạch.
**Thoại:** "Ngươi ra tay trước. Nhớ lấy." · S3: "Một bước nữa thôi." · S4: "Tất cả những kẻ đã ngã xuống... đứng dậy."

**🤖 Tự chơi**
- **Đầu hiệp chờ** ở ngoài tầm tới khi địch đánh trước, tối đa 4s, sau đó tự vào bằng S2.
- **S3** khi: địch cận chiến đang lao tới · địch còn chiêu lướt và cách 3–6 đv · mình vừa dùng S2 và cần chờ hồi. Đã mở thì dùng **S1 kéo** kẻ đứng ngoài rìa trong 0.5–1.3 đv.
- **Hủy S3 sớm** khi đã chém 1–2 nhát và S2 sẵn sàng, hoặc khi địch tầm xa đứng ngoài 7 đv bắn vào.
- **S2** ưu tiên trong 3s sau nhát rút kiếm. Để dành khi địch sắp có Dấu nhờ đánh mình.
- **S4** khi địch trong 4 đv và: máu địch dưới 60%, hoặc mình dưới 50%. **Bấm lại** ngay khi đủ giết, hoặc khi địch sắp ra tới rìa; không thì để hết 5s.
- **Mua đồ:** giày Thép hoặc Thủy Ngân → Rìu Đồ Tể → Huyết Kiếm → Giáp Cuồng Chiến → Lưỡi Hái Tàn Cuộc; kích hoạt Rìu Lốc.
- **Cấm:** S3 khi hai địch tầm xa đang nhìn thấy mình từ ngoài vùng; S3 với lưng cách vực dưới 1 đv khi địch còn chiêu đẩy.

**🤝 Võ Đài** — Vai Sát thương, canh chỗ. Mở S3 **chắn giữa địch và bạn** để cắt pha lao vào. Bạn có chiêu đẩy, kéo: đẩy địch vào vùng là một nhát chém.
**👁 Gặp Yamada** — **Đứng ngoài 7 đv** khi Yamada tra kiếm. Lỡ ở trong thì **đi bộ và đánh thường**, đừng lướt, đừng dùng chiêu. Khống chế từ ngoài phá được thế. Trong S4 cũng vậy: bớt bấm chiêu, đi thẳng ra rìa trước giây thứ 5. Đánh Yamada từ 50% xuống 0 trong một lượt, đừng rỉa.

---

## 5. PACTUM (MAMMON) — Đại Tội Lòng Tham
*"Chào. Lần này ngươi muốn trao đổi gì nào?"*

> **Cách chơi trong ba câu:** gom **Vật Sở Hữu** suốt trận, không bao giờ mất, không bao giờ đầy; càng nhiều của càng may. **Chia vận may đó cho đồng đội** để cả hai cùng gây Chí Mạng Kép. Cho địch vay rồi hai người cùng đòi nợ.

**Vai trò SP DPS:** Pactum vẫn gây sát thương thật, nhưng phần mạnh nhất nằm ở chỗ biến đồng đội thành người gây sát thương lớn nhất sân. Đi Solo thì tự hưởng phần buff, có ghi ở từng chiêu.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Đại Tội: Lòng Tham** | **Vật Sở Hữu** giữ qua các hiệp tới hết trận. **Tích vô hạn, không giới hạn mỗi hiệp, chết cũng không mất.** Mỗi Vật: **+0.3 SMVL, +0.3% tỉ lệ chí mạng, +0.15% Vận May** |
| **Vận May** | Gốc 10%. Mỗi đòn chí mạng có [Vận May] % thành **Chí Mạng Kép** |
| **Không gì là thừa** | Chí mạng vượt 100%: phần dư đổi thành Vận May. Vận May vượt 100%: mỗi 1% dư cho **+1% sát thương Chí Mạng Kép**. Vì vậy Vật Sở Hữu thứ 500 vẫn có ích |
| **Chí Mạng Kép** | Sát thương bằng chí mạng thường **×1.5** *(×1.75 thành ×2.6; có Vô Cực Cung thì ×2.0 thành ×3.0)*. Đồng xu trúng hai lần, chữ "KÉP" hiện vàng |
| **Chia Lãi** *(buff đồng đội, luôn bật)* | Đồng đội trong **8 đv**: **+8% tỉ lệ chí mạng**, thêm 0.1% mỗi Vật Sở Hữu, và đòn chí mạng của họ **thành Chí Mạng Kép theo Vận May của Pactum**. Đồng đội chí mạng thì Đòn Phép kèm theo đòn đó cũng ×1.3 |
| **Đồng Xu Mammon** | Vật phẩm **chỉ Pactum có**: có sẵn từ đầu, không chiếm ô đồ, không bán được. Mỗi 8s đồng xu tung một lần, **mặt nào hiện trên mũ cho cả hai bên thấy**. **NGỬA** *(tỉ lệ 50% + nửa Vận May)*: đòn thường kế của **Pactum và đồng đội trong 8 đv** chắc chắn chí mạng. **SẤP:** đòn thường kế của Pactum không chí mạng được, nhưng trúng tướng thì +1 Vật Sở Hữu |

**Đồng Xu Mammon lớn dần theo của cải:**
| Vật Sở Hữu | Tên | Thêm |
|---|---|---|
| 0 | Xu Đồng | — |
| 20 | Xu Bạc | Tung mỗi 6.5s |
| 50 | Xu Vàng | NGỬA cho luôn **Chí Mạng Kép**, cả Pactum lẫn đồng đội |
| 90 | Xu Đen | Tung mỗi 5s, SẤP vẫn chí mạng được |

**Cách kiếm Vật Sở Hữu:**
| Việc | Được |
|---|---|
| Pactum chí mạng trúng tướng | +1, cách nhau ít nhất 2s |
| **Đồng đội** đang hưởng Chia Lãi chí mạng trúng tướng *(tiền hoa hồng)* | +1, cách nhau ít nhất 2s, đếm riêng |
| Đồng xu S1 được Pactum hoặc đồng đội nhặt | +1 |
| Giao Kèo hoặc Đầu Tư kết thúc | +1 |
| Hạ gục hoặc hỗ trợ hạ gục | +3 |

### Ba chiêu và chiêu cuối
| Ô | Tên | Hồi · Mana | Tác dụng |
|---|---|---|---|
| **S1** | **Đồng Xu Lăn** | 6.5→4.5s · 35 | Bật xu bằng đầu gậy, bay 7 đv, dừng ở tướng đầu tiên: 50→140 +60% SMVL. Trúng rồi xu **văng ra rơi cách địch 1.5 đv**, nằm 4s. Pactum chạm vào: S1 giảm 2s hồi. **Đồng đội chạm vào:** đòn thường kế của họ chắc chắn chí mạng. Ai nhặt cũng +1 Vật Sở Hữu. Địch giẫm lên thì xu mất |
| **S2** *(lên địch)* | **Giao Kèo** | 14→10s · 50 | Ném khế ước khóa một địch trong 6 đv. **Cho vay 5s:** địch +15% tốc chạy và tốc đánh. **Cái giá:** **Pactum và đồng đội trong 8 đv** được +20→35% tỉ lệ chí mạng lên nó. **Hết 5s, siết nợ:** 70→190 +60% SMVL, địch bị lấy lại gấp đôi: −30% tốc chạy và tốc đánh trong 2.5s |
| **S2** *(lên đồng đội)* | **Đầu Tư** | như trên | Một đồng đội trong 7 đv, trong 5s: +15% tốc chạy, **+20→35% tốc đánh, +20→35% tỉ lệ chí mạng**, và **chiêu của họ cũng chí mạng được** *(×1.4, Kép ×1.8)*. Đòn chí mạng đầu tiên **chắc chắn là Kép**. Không phải trả. Solo hoặc bấm lên chính mình: nhận 60% các con số, vẫn có đòn Kép đầu tiên |
| **S3** | **Hết Vận Rồi** | 17→13s · 45 | Biến mất, hiện ra **sau lưng** một địch trong 5 đv, **cạnh một đồng đội trong 7 đv**, hoặc tới một điểm trong 4 đv. Địch trong 2 đv quanh chỗ Pactum **rời đi và chỗ hiện ra** dính **Vận Rủi** 3s: đòn thường hoặc chiêu thường kế tiếp của nó **kẹt**, không ra. Hiện ra cạnh đồng đội: người đó được **chuyển vận**, +25% tốc chạy 1.5s và giáp ảo 60→160 +40% SMVL trong 3s |
| **S4** | **Tất Tay** | 110/95/80s · 100 | Tung xu khổng lồ xuống vùng bán kính 2.5 đv trong 8 đv, báo **0.9s**; mặt xu hiện từ giây 0.4. **THẮNG** *(tỉ lệ 50% + Vận May)*: 300/450/600 +100% SMVL, choáng 0.7s, +3 Vật Sở Hữu, mở **Giờ Vàng 6s cho Pactum và mọi đồng đội trên sân**: +30/40/50% tốc đánh, +15/20/25% tỉ lệ chí mạng, mọi đòn chí mạng đều là **Chí Mạng Kép**. **THUA:** 70% sát thương, không choáng, **Giờ Vàng chỉ dành cho đồng đội và chỉ 3s**, Vận May của Pactum về 0 trong 4s; bù lại S4 chỉ hồi một nửa |

**Chiêu của Pactum cũng chí mạng được:** S1 và siết nợ của S2 dùng chung tỉ lệ chí mạng, nhưng chỉ ×1.4, Kép ×1.8. S4 không chí mạng.

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Kiếm ăn** | S1 trúng → đánh thường → bước chéo nhặt xu → lùi |
| **Cho vay nặng lãi** | S2 → đánh thường dồn trong 5s vì chí mạng cao → S1 → nợ siết đúng lúc địch bỏ chạy |
| **"Cô không may mắn rồi"** | Địch lao tới, sắp dùng chiêu → S3 ra sau lưng → chiêu của nó kẹt → S1 và đánh thường vào lưng |
| **Nuôi đồng đội** *(Võ Đài)* | S2 Đầu Tư lên bạn lúc bạn vào trận → đứng trong 8 đv bắn S1, để xu rơi cho bạn nhặt → mặt NGỬA thì cả hai cùng bắn |
| **Cứu bạn** *(Võ Đài)* | S3 hiện ra cạnh bạn → kẻ đang đánh bạn kẹt đòn → S1 |
| **Tất tay** | S2 lấy lại tốc chạy *(địch bị chậm 30%)* → S4 → THẮNG thì đứng bắn hết Giờ Vàng |

### Luật chạy
1. **Kết quả luôn hiện trước.** Trước mỗi đòn thường, đồng xu trên tay Pactum đã có màu: xám là thường, vàng là chí mạng, vàng viền đen là Kép. Kết quả đòn kế quay ngay sau đòn trước, dùng tỉ lệ lúc đó.
2. **Giao Kèo làm đổi tỉ lệ** thì đòn đang chờ được quay lại một lần khi khế ước dính. Đòn nhắm người không vay dùng tỉ lệ không cộng.
3. **Đồng đội** cũng thấy đòn kế của mình là thường, chí mạng hay Kép qua một đồng xu nhỏ cạnh thanh máu. **NGỬA và SẤP** đè lên kết quả đòn kế, giữ tới khi đánh. Chưa đánh mà tới lượt tung mới thì tung lại, không cộng dồn.
4. **Vật Sở Hữu** đổi thành chỉ số ngay, không có trần nào, không việc gì của địch làm mất được. Chỉ mất khi Pactum **tự chọn tiêu** ở nhánh Mua Mạng. Trúng ảo ảnh, vật triệu hồi không được Vật nào. Trên 999 vẫn đếm tiếp.
5. **Địch trả nợ sớm:** đánh trúng Pactum bằng **5 đòn thường hoặc 3 chiêu** trong lúc vay, đếm chung: một chiêu bằng 5/3 đòn. Trả đủ thì khế ước cháy: **không bị siết nợ**, giữ phần tăng tốc tới hết 5s. Số còn nợ hiện trên khế ước.
6. **Xù nợ:** ở xa Pactum quá 9 đv lúc hết 5s thì chỉ chịu 50% sát thương siết nợ, vẫn bị chậm. Lớp chặn chiêu chặn được lúc dán khế ước, không chặn được siết nợ. Pactum chết thì nợ xóa.
7. **Vận Rủi:**
    - **Đòn thường kẹt:** mất đòn đó, 0.6s sau mới đánh lại được.
    - **Chiêu thường kẹt:** chiêu không ra, **mana trả lại, chiêu hồi 3s**. Chiêu lướt kẹt thì đứng yên tại chỗ.
    - **Chiêu cuối không kẹt**, nhưng làm mất Vận Rủi.
    - Phép bổ trợ và trang bị không bị ảnh hưởng, không làm mất Vận Rủi.
    - Biểu tượng xúc xắc nứt hiện trên đầu suốt 3s. Mỗi người dính lại sau ít nhất 6s.
8. **S3** không tới được chỗ không có sàn. Sau lưng địch là vực hoặc tường thì hiện ra bên cạnh. Bị choáng thì không dùng được. Đòn đang bay về phía Pactum lúc biến mất thì trượt.
9. **S4:** tỉ lệ thắng tối đa **90%**, dù Vận May cao tới đâu. Kết quả quay lúc bấm. Choáng Pactum không làm xu dừng.
10. **Giờ Vàng** tính với đồng đội ở bất kỳ đâu trên sân, kể cả ngoài 8 đv. Vận May về 0 vì THUA không làm mất Vật; Chia Lãi trong 4s đó không cho Kép, trừ khi đồng đội đang ở Giờ Vàng hoặc có đòn Kép chắc chắn.
11. **Chia Lãi:** đồng đội ra khỏi 8 đv thì mất sau 2s. Pactum chết thì mất ngay; Đầu Tư và Giờ Vàng đang có trên đồng đội vẫn chạy tới hết. Chí mạng của đồng đội vượt 100% **cũng đổi thành Vận May** cho riêng họ. Đồng đội dùng hệ số chí mạng của chính mình. Hai Pactum cùng đội *(nếu chế độ cho phép)*: lấy Vận May cao hơn, không cộng.
12. Chỉ số từ Vật Sở Hữu của Pactum không bị cướp, không bị sao chép. Luca chép được chiêu nhưng coi như có 0 Vật.

| Cấp | Nhánh 1 *(Chủ Nợ: Giao Kèo)* | Nhánh 2 *(Nhà Đầu Tư: nuôi đồng đội)* | Nhánh 3 *(Kẻ Tích Trữ: Vật Sở Hữu)* |
|---|---|---|---|
| **3** | **Lãi Cao:** siết nợ −30→−40% tốc chạy | **Cổ Phần:** Chia Lãi cho +8→14% chí mạng. Solo: Pactum +5% chí mạng | **Nhặt Nhạnh:** nhặt được xu từ xa hơn 1.2 đv |
| **6** | **Điều Khoản Nhỏ:** địch cần 7 đòn hoặc 4 chiêu mới trả đủ | **Cổ Tức:** đồng đội gây Kép thì hồi 3% máu tối đa cho cả hai, mỗi 2s. Solo: Kép của Pactum hồi 2% | **Gỡ Gạc:** SẤP thì lần tung kế chắc chắn NGỬA |
| **9** | **Tịch Thu:** siết nợ xóa mọi giáp ảo của địch trước khi gây sát thương | **Hai Hợp Đồng:** Đầu Tư và Giao Kèo **hồi riêng**. Solo: Đầu Tư lên mình nhận 85% thay vì 60% | **Hai Xu:** S1 bật 2 xu, xu thứ hai 40% sát thương, rơi ra hai chỗ |
| **12** | **Khế Ước Vĩnh Viễn:** Giao Kèo không tự hết, kéo dài tới khi địch trả đủ hoặc 12s. Càng lâu siết càng đau, tối đa +60% | **Nhà Cái:** S4 THUA thì đồng đội vẫn được **đủ 6s** Giờ Vàng, và xu tung lại miễn phí một lần sau 2s | **Mua Mạng:** Pactum **hoặc đồng đội trong 8 đv** nhận đòn chí tử: tự trả 15 Vật Sở Hữu để người đó còn 15% máu và miễn sát thương 0.75s. Mỗi hiệp một lần, không cứu được rớt vực |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Xu hiện trên đốt ngón tay | Búng ngón cái, xu kéo vệt vàng | Tiếng "keng" |
| Chí mạng · Kép | Xu vàng · vàng viền đen | Vệt dày hơn | Mưa xu nhỏ · hai nhát nối nhau, chữ KÉP, khựng mạnh |
| Tung xu | Xu nảy khỏi vành mũ | Xoay trên mũ 0.5s | Đáp ngửa hoặc sấp, sáng vàng hoặc tối |
| S1 | Đặt xu xuống, gậy kéo ra sau | Gạt gậy như đánh gôn | Xu bật vòng cung rồi rơi, còn xoay |
| S2 | Mở áo khoác lấy khế ước và bút lông | Tờ giấy bay, tự ký tên địch | Xích giấy quấn cổ tay; siết nợ: con dấu đỏ đóng xuống đầu |
| S3 | Nghiêng mũ chào | Người gập lại như tờ giấy, biến mất; mở ra sau lưng địch | Xúc xắc trên đầu địch nứt; lúc kẹt có tiếng "cạch" khô |
| Chia Lãi | — | Sợi chỉ vàng mảnh nối Pactum với đồng đội, xu nhỏ xoay cạnh thanh máu bạn | Bạn gây Kép: xu bay theo sợi chỉ về túi Pactum |
| S2 Đầu Tư | Búng tờ giao kèo viền vàng | Con dấu vàng đóng lên vai bạn | Vũ khí bạn bọc ánh kim 5s |
| S4 | Gõ gậy hai lần, dang tay | Xu to bằng căn nhà rơi, mặt đang xoay chậm dần | Thắng: mưa vàng, sân ánh kim. Thua: xu vỡ thành than, Pactum nhún vai |

### Ngoại hình
**Ba điểm 🔑:** **mũ chóp rất cao**, đồng xu xoay trên vành · **gậy chống đen đầu bàn tay vàng nắm chặt** · **áo khoác dài, lót trong đầy tờ khế ước**.

| | |
|---|---|
| Khung | Cao gầy, 1,9 đv chưa tính mũ, mũ thêm 0,45; vai 0,62; lưng thẳng, luôn ung dung |
| Màu | Chủ lục ngọc sẫm `#1fa37a` · phụ đen than `#17181c` · nhấn vàng cũ `#d9a93a` · da tái `#d8c9b4` |
| Đầu | Tóc đen chải ngược, ria mảnh, một mắt kính tròn; tròng kính hiện mặt xu. Nụ cười không đổi |
| Dấu Đại Tội | **Bàn tay nắm đồng xu**, trên mu bàn tay phải. Càng nhiều Vật Sở Hữu ngón tay càng nắm chặt; Xu Đen thì chảy vàng |
| Vật Sở Hữu | 20: thêm nhẫn. 50: dây xích vàng và đồng hồ. 90: bóng dưới chân hiện sừng và một đống của, là bóng của **Mammon** |
| Thấp máu | Mũ lệch, khế ước rơi lả tả, nụ cười vẫn vậy nhưng mắt đỏ |

**Khác với các tướng gần giống:** Joker là hề, dùng bài, màu sặc sỡ; Clint, Jack là tay súng. Pactum **cao, tối, mũ chóp, không bao giờ vội**: chỉ đi bộ, không có dáng chạy.
**Điệu bộ:** đếm xu trong lúc đứng yên. Địch dính Vận Rủi thì lắc đầu tặc lưỡi. Thắng thì ghi vào sổ.
**Thoại:** S2: "Ký vào đây." · siết nợ: "Tới hạn rồi." · S3: "Có vẻ ngươi không may mắn rồi." · S4: "Tất tay."
**Gặp Helsa:**
| Lúc | Pactum | Helsa |
|---|---|---|
| Vào trận | "Chào Helsa. Lần này người muốn trao đổi gì nào?" | "Pactum. Hay ta nên gọi là Mammon?" |
| Helsa đánh trước | "Thôi nào, cô vẫn nóng tính nhỉ. Giống hệt hắn." | — |
| Súng Helsa kẹt vì Vận Rủi | "Ô, có vẻ cô không MAY MẮN rồi." | "Kẹt đạn...? Súng này bắn bằng ma lực cơ mà!" |
| Pactum hạ Helsa | "Đến đây thôi. Tạm biệt, cô bé." | — |
| Helsa hạ Pactum | "Khoản này... ta ghi nợ." | "Hết giờ trao đổi." |

**🤖 Tự chơi**
- Cự ly **5–5.8 đv** với địch, và **không quá 7 đv** với đồng đội để giữ Chia Lãi. Dưới 50 Vật Sở Hữu: chơi an toàn, ưu tiên nhặt xu. Từ 50: chủ động bắt.
- **Nhặt xu** khi xu cách mình dưới 3 đv, địch vừa dùng chiêu khống chế, và đường tới xu không sát mép vực. Dưới 40% máu thì bỏ.
- **S2 trong Võ Đài:** mặc định **Đầu Tư** lên đồng đội khi bạn có địch trong tầm đánh. Đổi thành Giao Kèo khi cả hai cùng dồn được một địch đã hết chiêu.
- **S2 lên địch** ngay trước khi định đánh dài, khi địch hết hoặc sắp hết chiêu. Không cho **đấu sĩ đang đứng sát mình** vay, vì nó sẽ trả đủ trong 5s.
- **S3** giữ để phá pha lao vào: dùng khi địch trong 3 đv và chiêu nguy hiểm nhất của nó sẵn sàng. Đồng đội bị dồn và dưới 50% máu: ưu tiên hiện ra cạnh bạn. Không dùng để vào trước.
- **S4** khi địch đang chậm, choáng, hoặc vừa dùng lướt. Võ Đài: phải có đồng đội đang đánh được, để không phí Giờ Vàng.
- Mặt xu NGỬA: để dành cho địch đang vay. SẤP: bắn ngay vào bất kỳ tướng nào.
- **Mua đồ Solo:** giày Cuồng Nộ → Vô Cực Cung → Súng Bão → Tên Xuyên Tâm → Khiên Sinh Tử; kích hoạt Cung Phong Thần.
- **Mua đồ Võ Đài:** giày Tĩnh Tâm → Vô Cực Cung → Dây Đồng Tâm → Súng Bão → Khiên Sinh Tử; kích hoạt Tù Và Dẫn Lối.
- Tỉ lệ chí mạng quá 80%: đổi món chí mạng chưa mua thành Cung Diệt Khổng Lồ.
- **Cấm:** Đầu Tư vào đồng đội đang bị khống chế hoặc đang chạy; mở S4 khi mình sắp chết và không có đồng đội; đi nhặt xu mà bỏ bạn ngoài 8 đv.

**🤝 Võ Đài** — **SP DPS**, vai Sát thương phụ. Đi cùng xạ thủ, đấu sĩ, sát thủ đánh thường nhiều là hợp nhất; đi cùng pháp sư thì dùng Đầu Tư để **chiêu** của bạn chí mạng. Xu S1 cố bắn sao cho rơi về phía bạn. Trận càng dài, cả đội càng mạnh.
**👁 Gặp Pactum** — **Thắng sớm**, vì của cải chỉ tăng chứ không mất. Võ Đài: **tách hai người ra quá 8 đv** hoặc giết Pactum trước, đồng đội của hắn mất hẳn Chí Mạng Kép. Bạn của hắn được đóng dấu vàng thì lùi 5s. Giẫm lên xu khi tiện đường. Bị cho vay thì có hai cách: **lao vào trả nợ** đủ 5 đòn, tận dụng tốc độ được cho, hoặc lùi quá 9 đv. Dính Vận Rủi: đánh **một đòn thường** để xả, đừng đem chiêu quan trọng ra thử. Xu trên mũ NGỬA thì bật khiên hoặc lùi. Giáp, Giày Thép là món nên mua.

---

## 6. EUCLID — Kẻ Bẻ Gãy Không Gian
*Với người khác, đây là sàn đấu. Với Euclid, đây là một khối lập phương có thể xoay, gấp và đập vỡ.*

> **Cách chơi trong ba câu:** ném khối ra, nở thành **Không Gian Lập Thể**, rồi bước vào đánh trong đó. Trong vùng thì mạnh, hồi nhanh, dời được cả ô sàn lẫn người đứng trên. Ngoài vùng thì yếu, nên trận đấu xoay quanh việc **ai đứng trong khối**.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Không Gian Lập Thể** | Vùng vuông **6 × 6 đv**, chia **3 × 3 ô**, mỗi ô 2 đv. Mỗi lúc chỉ có một vùng. **Euclid ở trong vùng:** +12% sát thương gây ra, −12% sát thương nhận, chiêu hồi nhanh hơn 20%. Euclid ở ngoài: vùng tan nhanh gấp đôi |
| **Khối và Kiếm** | **Ngoài vùng:** ném khối, tầm **5 đv**. **Trong vùng:** đổi sang **Không Gian Kiếm**, tầm **2.4 đv**, tốc đánh +20%; đòn thứ ba chém **cả hàng 3 ô** trước mặt. Đòn Phép: 6 +1/cấp +12% SMPT; đòn thứ ba thay bằng 25 +5/cấp +40% SMPT |
| **Khối Vũ Khí** | Trong vùng, mỗi 3s một khối rơi xuống một ô *(ô sáng trước 1s)*, tối đa 2 khối. Euclid chạm vào thì **một đòn thường kế** đổi thành vũ khí đó. Thứ tự cố định: **Khiên → Súng → Ngắm → Pháo**, khối kế tiếp là gì hiện cạnh thanh máu |

**Bốn khối vũ khí** *(mỗi khối dùng đúng một đòn, giữ 6s, chạm khối mới thì thay)*
| Khối | Đòn đó thành |
|---|---|
| 🛡 **Khiên** | Húc tới 2 đv: 30 +5/cấp +30% SMPT, nhận giáp ảo 50 +10/cấp +30% SMPT trong 3s |
| 🔫 **Súng** | 3 viên, mỗi viên 14 +3/cấp +15% SMPT, nảy tường vùng một lần, tầm 6 đv |
| 🎯 **Ngắm** | Một tia xuyên người, 8 đv: 45 +8/cấp +45% SMPT, trói 0.5s người đầu tiên |
| 📡 **Pháo** | Báo 0.6s, ba quả rơi vào ba ô của địch và ô kề: 25 +4/cấp +25% SMPT mỗi quả, một người chịu tối đa 2 quả |

**Hai ô đặc biệt** mỗi lần mở vùng *(hiện ngay khi vùng nở)*: **Ô Nổ** 💣 màu đỏ, chờ S3 kích · **Ô Cột** 🧊 có khối cao chặn địch và đạn của địch, Euclid và đồng đội đi xuyên qua.

### Ba chiêu, chiêu phụ và chiêu cuối
Mỗi chiêu có hai mặt, tùy Euclid đứng đâu. **Hai mặt dùng chung hồi chiêu.**

| Ô | Euclid ở **ngoài** vùng | Euclid ở **trong** vùng |
|---|---|---|
| **S1** · 9→7s · 45 | **Gieo Khối:** ném 6 đv, bay 0.35s, trúng địch 50→150 +50% SMPT. Chỗ rơi **nở ra vùng** trong 8s. Đang có vùng cũ thì vùng cũ thu về | **Tam Trảm:** dịch chuyển chém qua tối đa 3 ô có địch, mỗi nhát 40→110 +35% SMPT, trúng cùng người thì nhát sau 50%. Dừng ở ô cuối. Vùng thêm 2s |
| **S2** · 13→9s · 50 | **Hoán Đổi:** đổi chỗ với địch gần nhất trong 5 đv, 70→190 +50% SMPT, choáng 0.5s. *Đang có vùng mà không ai trong tầm:* **Xuyên Không**, nhảy vào ô giữa, choáng 0.5s địch trong ô đó | **Dời Ô:** chọn hai ô, báo 0.35s, **tráo mọi thứ** trên hai ô: người, khối, Ô Nổ, Ô Cột. Địch bị dời: 70→190 +50% SMPT, choáng 0.6s |
| **S3** · 14→10s · 50 | **Bước Gãy:** dịch chuyển 3.5 đv, để lại một khối vỡ gây 40→120 +30% SMPT trong 1.5 đv sau 0.5s | **Kích Nổ:** chọn tối đa 2 ô, báo 0.5s rồi nổ 60→180 +50% SMPT. **Ô Nổ** được tính miễn phí thành ô thứ ba, đau thêm 50% và choáng 0.5s. Ô vừa nổ bị **Khóa** 2s: địch đứng trong bị câm lặng, tối đa 1s mỗi người |
| **P** · 16s · 0 | **Tiếp Tế:** nhận ngay khối vũ khí kế tiếp | **Tiếp Tế:** khối kế tiếp rơi ngay xuống ô kề Euclid, không chờ 3s |

**S4 — Thiên Lao Lập Thể** *(120/105/90s · 100 mana)*
| Bước | Tác dụng |
|---|---|
| **1. Giam** | Chọn điểm trong 8 đv, báo **0.8s**, mở vùng **10 × 10 đv, 5 × 5 ô** trong 8s: 150/225/300 +50% SMPT. **Bốn vách khép lại: không ai ra được, kể cả Euclid.** Có 4 Ô Nổ, 3 Ô Cột, khối vũ khí rơi mỗi 2s |
| **2. Sụp Đổ** *(bấm lại sau 3s, hoặc hết giờ)* | Báo 0.8s, cả vùng gấp về tâm: kéo địch vào giữa, nổ 300/450/600 +100% SMPT, **choáng 0.9s**. Đứng ở **bốn ô góc** lúc gấp thì chỉ chịu 50%, không bị kéo, không choáng |

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Mở trận** | S1 ném trúng, vùng nở → bước vào → nhặt khối → ba đòn kiếm |
| **Đặt lên bom** | *(trong vùng)* S2 tráo ô của địch với **Ô Nổ** → S3 kích nổ → S1 Tam Trảm |
| **Kéo bom tới** | Địch đứng yên: S2 tráo Ô Nổ sang ô kề địch → S3 chọn ô của địch, Ô Nổ nổ cùng |
| **Lật thế** | Địch áp sát ngoài vùng: S2 đổi chỗ, choáng → S1 gieo khối vào nó → bước vào |
| **Đại chiến** | S4 giam → S3 → S2 dời địch khỏi ô góc về giữa → bấm lại S4 |

### Luật chạy
1. **Vùng** nằm theo trục sân, không xoay. Tâm là chỗ khối chạm địch, chạm tường hoặc hết tầm. Vùng tràn ra ngoài tường hay ngoài mép vẫn được, nhưng **ô có hơn nửa diện tích không có sàn là ô chết**: không chọn được bằng S1, S2, S3, không có khối rơi.
2. **Ở trong** tính theo tâm người. Euclid ra vào không giới hạn. S1 không trúng ai vẫn nở vùng.
3. **Thời gian vùng** tối đa 12s sau mọi lần cộng thêm. Vùng thường **không** nhốt ai. Euclid chết thì mọi vùng tan ngay, S4 cũng vậy.
4. **Ô Nổ và Ô Cột** không bao giờ hiện dưới chân ai, không trùng nhau. Vị trí ngẫu nhiên nhưng **thấy ngay** khi vùng nở. Cột có 25% máu tối đa của Euclid, địch phá được.
5. **Địch chạm khối vũ khí** thì khối vỡ, không ai được gì.
6. **Hoán Đổi** không dùng được nếu chỗ đứng của một trong hai không có sàn. Đang giữa không trung thì không bị đổi. Không tính là đẩy.
7. **Dời Ô:** người giữ nguyên vị trí tương đối trong ô. Trong 0.35s báo, ai ra khỏi ô thì thoát. Dời xa tối đa **2 ô** *(4 đv)*. Không dời được sang ô chết, nên **chiêu này không tự làm địch rớt vực**. Euclid và đồng đội dời được, không bị choáng. Địch bị dời chồng vào cột thì bị đặt sát cạnh cột.
8. **Kích Nổ:** một người đứng giữa hai ô chỉ chịu ô có tâm người. Ô Nổ nổ xong thì thành ô thường. Địch ra khỏi Ô Khóa là hết câm lặng ngay.
9. **Tam Trảm** ưu tiên ô có tướng, rồi ô gần nhất. Không có địch trong vùng: dịch chuyển tới ô chọn, hồi còn một nửa. Bị choáng giữa chừng thì dừng.
10. **Vách của S4** chặn đi bộ, lướt, dịch chuyển của **người bên trong**, cả hai phe. Bị đẩy vào vách tính là đập tường. Người ngoài không vào được, nhưng **đạn và chiêu đường thẳng từ ngoài vẫn bay xuyên qua**. Mép vực nằm trong vùng thì vẫn là vực.
11. **S4** thay vùng đang có. Choáng Euclid trong 0.8s báo đầu thì hủy, hoàn nửa hồi. Mọi chiêu mặt trong đều dùng được với lưới 5 × 5. Cả hai bước cộng lại không quá 65% máu tối đa.
12. **Khống chế** từ Euclid lên một người: tối đa **2.5s trong mỗi 6s**, vượt thì đổi thành chậm 30%.
13. Vào ra khỏi vùng: đang chém dở thì đòn đó vẫn tính là kiếm. Đếm đòn thứ ba giữ 3s sau khi ra ngoài.

| Cấp | Nhánh 1 *(Kiếm Sĩ: đánh trong vùng)* | Nhánh 2 *(Kiến Trúc Sư: chơi với ô)* | Nhánh 3 *(Kho Vũ Khí: khối rơi)* |
|---|---|---|---|
| **3** | **Lưỡi Mỏng:** đòn thứ ba thêm 15% SMPT | **Thêm Bom:** vùng thường có 2 Ô Nổ | **Đúng Hẹn:** khối rơi mỗi 2.2s |
| **6** | **Nhà Của Ta:** trong vùng, đòn kiếm hồi 12% sát thương gây ra | **Nền Lún:** ô vừa dời làm chậm 30% trong 1.5s | **Hộp Đôi:** mỗi khối dùng được 2 đòn, đòn sau 60% |
| **9** | **Tứ Trảm:** Tam Trảm thêm 1 nhát, trúng cùng người thì 60% thay vì 50% | **Dời Từ Xa:** đứng ngoài vùng trong 6 đv vẫn dùng được Dời Ô và Kích Nổ *(giữ nút, bấm thường thì ra mặt ngoài)* | **Chọn Món:** bấm P lần hai trong 1s để bỏ qua khối đó, lấy khối sau |
| **12** | **Khối Mang Theo:** vùng thường **đi theo Euclid**, nhưng chỉ dài 5s | **Khóa Cả Lưới:** Sụp Đổ không còn ô góc an toàn, chỉ giảm còn 75% sát thương ở góc | **Cùng Sụp Đổ:** đang trong Thiên Lao, giữ nút S4 1s: Euclid **trả 25% máu hiện có**, vùng gấp ngay không báo lại, sát thương Sụp Đổ +35%, bốn khối vũ khí bắn cùng lúc |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh ngoài vùng | Khối xoay trên lòng bàn tay | Đẩy tay, khối bay thẳng, không có vòng cung | Khối vỡ thành mặt phẳng rồi ráp lại |
| Đánh trong vùng | Rút một cạnh sáng ra khỏi không khí làm kiếm | Chém ngang, dọc, rồi cả hàng ô | Vết cắt lệch: nửa hình của địch trượt đi 0.1s rồi khớp lại |
| Nở vùng | Khối cắm xuống, cát bắn tròn | Phiến đá đền trồi lên từng ô, khe ngọc sáng dần | Tiếng đá trượt trầm, bụi cát lơ lửng đứng yên |
| S1 trong | Người gãy thành mảnh | Ba vệt chém ở ba ô gần như cùng lúc | Ráp lại ở ô cuối |
| S2 ngoài | Xoay cổ tay nửa vòng | Hai bóng người đổi chỗ như lật thẻ | Khựng nhẹ, địch loạng choạng |
| S2 trong | Hai ô sáng viền | Hai ô nhấc lên, tráo nhau như trò xếp hình | Sập xuống, bụi vuông bay |
| S3 ngoài | Bước vào một khe nứt | Hiện ra ở khe khác | Khe cũ vỡ như gương |
| S3 trong | Chỉ tay, ô đỏ dần | Cột sáng vuông bắn lên | Ô nứt, hiện ổ khóa 2s |
| S4 giam | Khối to dần trên đầu, mặt trời bị che | Bốn vách đền chạm khắc trồi khỏi cát, trần là lưới sao | Rung mạnh, tiếng gió ngoài tắt hẳn |
| Sụp Đổ | Nắm bàn tay lại | Ngôi đền gấp từng lớp vào tâm, cát bị hút theo | Lặng 0.15s rồi nổ trắng, mưa cát vàng, khựng mạnh |

### Ngoại hình
**Ba điểm 🔑:** **bảo vật lập phương bằng sa thạch và ngọc lam** xoay lơ lửng trên vai phải · **cánh tay trái bị cắt rời thành từng khúc đá vuông**, cát chảy giữa các khúc · **mặt nạ vàng của người gác đền**, nửa trái bị cắt phẳng.

| | |
|---|---|
| Khung | Cao mảnh, 1,85 đv, vai 0,66. Áo choàng gác đền nhiều lớp vải lanh, vạt cắt vuông góc, đai lưng bản rộng khắc chữ cổ |
| Màu | Chủ lam ngọc `#2fd6d0` · phụ sa thạch `#c2a477` · nhấn vàng đền `#e0b64a` · chàm sâu bên trong các vết cắt `#3a2a66` |
| Đầu | Khăn trùm sọc rủ hai bên vai. Nửa mặt nạ còn lại kẻ mắt đen, nửa bị cắt lộ ra khoảng không có bầu trời sao sa mạc |
| Vũ khí | Khối 0,45 đv, sáu mặt khắc sáu dấu: mặt trời, trăng, mắt, gió, cát, cửa. Không Gian Kiếm dài 1,3 đv là một cạnh ngọc lam, nhìn ngang gần như không thấy |
| Trong vùng | Sàn thành nền đền lát đá có khe ngọc sáng; cát rơi ngược lên trời ở bốn cạnh. Ô Cột là trụ đền khắc chữ, Ô Nổ là phiến đá nung đỏ |
| Thấp máu | Các khúc tay trôi xa nhau, cát chảy ra khỏi người không ngừng, mặt nạ nứt |

**Khác với các tướng gần giống:** Aurelion đổi sáu vũ khí thật và kéo địch sang đấu trường riêng, màu vàng; Mirage đổi chỗ bằng ảo ảnh; Dr. Caelus trả người về chỗ cũ. Euclid **không rời sàn đấu, mà cắt sàn đấu ra ô**; khối vũ khí chỉ dùng một đòn.
**Lai lịch:** Hoang Mạc Lorrane. Khối lập phương là **bảo vật** của hoang mạc, được giữ trong một ngôi đền chôn dưới cát. Ngày khối vỡ, ngôi đền bị gấp lại và biến mất, chỉ còn người gác. Euclid đi khắp sàn đấu để mở lại ngôi đền đó, mỗi lần một góc nhỏ. Vì vậy lúc đứng yên vẫn đứng nghiêm như canh cửa.
**Điệu bộ:** chỉ nói và cử động bằng góc vuông, xoay khối bằng một ngón tay. Thắng thì gấp hình địch thành khối nhỏ, cất vào tay áo.
**Thoại:** "Ngươi đang đứng sai ô." · S2: "Đổi." · S4: "Cửa đền khép lại." · Sụp Đổ: "Trở về với cát."

**🤖 Tự chơi**
- **Không có vùng:** giữ 5–6 đv, S1 vào **địch hoặc chỗ địch sắp đứng**, ưu tiên chỗ vùng nằm trọn trên sàn. S2, S3 để dành tự vệ.
- **Có vùng, địch trong hoặc cách rìa dưới 2 đv:** bước vào đánh kiếm. **Địch đã chạy ra xa:** không đuổi ra ngoài; đứng trong nhặt khối, dùng Ngắm hoặc Pháo bắn theo.
- **Dời Ô** theo thứ tự: địch vào Ô Nổ khi S3 sẵn sàng → địch từ rìa vào ô giữa → tự tráo mình ra khi bị dồn góc.
- **Kích Nổ** ngay sau khi địch bị choáng, trói, hoặc vừa bị dời. Địch đang tự do thì chọn ô đang đứng và ô nó sắp chạy qua.
- **Khối vũ khí:** Khiên khi dưới 50% máu; Ngắm khi địch chạy; Súng, Pháo thì nhặt ngay. Không băng qua địch chỉ để nhặt.
- **S4** khi: địch hết chiêu lướt hoặc sắp chạy với máu 40–70% · mình trên 35% máu, vì mình cũng bị nhốt. Bấm lại khi địch ở ngoài ô góc và đang choáng hoặc bị câm lặng; giữ tối đa tới hết 8s.
- **Mua đồ:** giày Pháp Sư → Kiếm Phù Phép → Mũ Đại Pháp → Quyền Trượng Hư Không → Dao Nguyệt Thực; kích hoạt Đồng Hồ Cát.
- **Cấm:** Hoán Đổi khi chỗ địch đứng gần mép vực hơn mình và địch còn chiêu đẩy; S4 một mình với hai đấu sĩ đầy máu.

**🤝 Võ Đài** — Vai Mở và Sát thương. S4 nhốt **một** địch và để đồng đội tầm xa bắn xuyên vách từ ngoài. Đồng đội sắp chết trong vùng: Dời Ô tráo họ ra ô xa địch.
**👁 Gặp Euclid** — **Đánh ở ngoài khối.** Vùng nở thì bước ra, Euclid ở ngoài vùng yếu hẳn. Buộc phải ở trong: tránh Ô Nổ, giẫm vỡ khối vũ khí, thấy hai ô sáng viền thì bước sang ô khác trong 0.35s. Bị giam bởi S4: **đứng ở ô góc**, giữ chiêu lướt cho lúc bị dời ra giữa; nhớ là Euclid cũng không chạy được.

---

## 7. CRESIA — Vũ Công Nhật Nguyệt
*Một bước là trăng, một bước là mặt trời. Đứng lại là hết điệu múa.*

> **Cách chơi trong ba câu:** cầm **Nhật Cung** bắn xa để gắn Ấn Nguyệt, rồi lướt vào đổi sang **Nguyệt Song Đao** cho ấn nổ thành Mưa Tên. Cầm Song Đao chém để gắn Ấn Nhật, rồi nhảy lùi đổi về Cung cho ấn nổ thành choáng. **Dạng này gieo, dạng kia gặt**, nên phải đổi liên tục. S2 là nhịp chen giữa: phá lẻ 2 ấn thì được múa thêm một lần nữa.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Vũ khí hai dạng** | ☀️ **Nhật Cung:** tầm 5.5 đv, mỗi đòn gắn 1 **Ấn Nguyệt**. 🌙 **Nguyệt Song Đao:** tầm 1.7 đv, +35% tốc đánh, mỗi đòn 75% sát thương, gắn 1 **Ấn Nhật**. Đầu hiệp cầm Cung |
| **Ấn Nhật Nguyệt** | Tối đa **5 ấn mỗi loại** trên một địch, kéo dài 6s, thêm ấn thì làm mới loại đó. Đổi dạng bằng S3 là **gặt ấn** trên mọi địch trong 9 đv |
| **Gặt Ấn Nguyệt** *(khi đổi sang Đao)* | 🌙 **Mưa Tên:** mỗi ấn gọi 3 mũi tên trăng rơi xuống, tổng mỗi ấn 8 +1.5/cấp +7% SMPT |
| **Gặt Ấn Nhật** *(khi đổi sang Cung)* | ☀️ **Lóe Nắng:** mỗi ấn 6 +1.2/cấp +6% SMPT, **choáng 0.2s + 0.1s mỗi ấn** *(5 ấn: 0.7s)*. Cresia +25% tốc chạy 1.5s |
| **Nhật Thực** *(địch có cả hai loại)* | 🌗 Đổi sang dạng nào cũng **gặt cả hai loại một lượt**, nổ thêm **sát thương chuẩn** 15 +3/cấp +0.5% máu tối đa mỗi ấn. Mỗi địch cách nhau ít nhất 5s |
| **Bước Đổi Điệu** *(Đòn Phép)* | Đòn thường kế trong 4s sau mỗi lần đổi dạng thêm **30 +6/cấp +45% SMPT**. Các đòn khác thêm 5 +1/cấp +10% SMPT |
| **Nguyệt Luân Hộ Thể** | Có sẵn đầu hiệp, sau đó cứ **phá đủ 8 ấn** *(gặt bằng S3 hay phá bằng S2 đều tính)* thì **tái tạo**: giáp ảo 50 +9/cấp +30% SMPT trong 4s, và **3 lưỡi trăng** xoay quanh người ở 1.6 đv trong 6s, giữ nguyên khi đổi dạng. Mỗi lưỡi chặn được 1 viên đạn thường. Chạm địch: 12 +2/cấp +10% SMPT, chậm 20% trong 1s, gắn 1 ấn **trái với dạng đang cầm**; mỗi địch một lần mỗi 1s |

### Ba chiêu và chiêu cuối
Mọi chiêu có hai mặt theo dạng đang cầm, dùng chung hồi.

| Ô | ☀️ Cầm **Nhật Cung** | 🌙 Cầm **Nguyệt Song Đao** |
|---|---|---|
| **S1** · 8→6s · 40 | **Nguyệt Quang Tiễn:** 5 mũi tỏa quạt 50°, bay 6.5 đv, xuyên người. Mỗi mũi 25→75 +25% SMPT, cùng một người thì mũi sau 40%, tối đa 3 mũi, gắn **2 Ấn Nguyệt**. **3 đòn thường kế** thành liên thanh 3 mũi: +40% sát thương và mỗi đòn gắn 2 ấn | **Vòng Múa:** xoay hai vòng trong 0.6s, vẫn đi được, chém trong 2.4 đv: 2 lần × (30→85 +28% SMPT), mỗi vòng gắn **1 Ấn Nhật** và chậm 25% trong 1s. **3 đòn thường kế** chém cả địch quanh 2 đv và gắn 2 ấn |
| **S2** · 12→8s · 50 *(phá ấn)* | **Quang Tiễn:** báo 0.5s, một luồng sáng dài 8 đv rộng 1.4 đv phóng ra làm **mù 0.8→1.2s**. Sau đó 0.25s bắn theo đúng đường đó một **mũi tên xuyên phá**: 70→190 +50% SMPT lên mọi người trên đường. **Đòn thường kế** xuyên mục tiêu, tầm +2 đv, +30→50% sát thương | **Ám Lưu:** lấy đà 0.25s rồi lướt 4.5 đv theo hướng đã chọn, **xuyên mục tiêu**, 70→190 +50% SMPT lên mọi người trên đường bay. **Đòn thường kế** lướt tới 2 đv *(xuyên được mục tiêu)* và chém rộng trong 2.6 đv, +30→50% sát thương |
| **S3** · 7→4.5s · 20 | **Bước Trăng** → thành Song Đao: lướt 3 đv, xuyên người và cột, đang lướt thì **né mọi đạn**, chém 20→80 +20% SMPT người lướt qua. Trong 1.1s được **lướt tiếp lần hai** 3 đv, không chém lại cùng người | **Bước Nắng** → thành Cung: nhảy lùi 3 đv, giữa không trung bắn **Nguyệt Tiễn** 7 đv xuyên người: 40→140 +35% SMPT, **mù 1→1.5s** |

**S2 phá ấn và dùng lại**
- S2 trúng tướng thì **phá tối đa 2 ấn** trên mỗi người trúng. Ấn bị phá nổ ngay, gây sát thương như lúc gặt *(không choáng)*.
- Phá đủ **2 ấn trên một tướng**: S2 **được dùng lại trong 3s**, không tốn mana. Lần dùng lại phá đủ 2 ấn nữa thì lại được dùng tiếp, tối đa **3 lần** một chuỗi. Lần hai và ba gây 60% sát thương.
- Giữa chừng đổi dạng bằng S3 thì lần dùng lại đổi mặt theo: Quang Tiễn → S3 → Ám Lưu, hoặc ngược lại.

**S4 — Nhật Nguyệt Đồng Vũ** *(110/95/80s · 100 mana)*
| Nửa | Tác dụng |
|---|---|
| ☀️ **Nguyệt Thực Tiễn** *(đang cầm Cung)* | Báo 0.6s, bắn một mũi tên dài 12 đv, xuyên người và cột: 250/375/500 +80% SMPT, mù 1s. Người trúng vào trạng thái **Vô Hạn Nguyệt** |
| 🌙 **Nhật Diệu Trảm** *(đang cầm Đao)* | Báo 0.5s, lướt chém 5 đv, rộng 1.6 đv: 250/375/500 +80% SMPT, chậm 40% 1.5s; địch **đang bị chậm sẵn** thì choáng 0.8s. Người trúng vào trạng thái **Vô Hạn Nhật** |
| 🌗 **Nửa còn lại** | Nửa đầu trúng một tướng **đang có ấn**: ăn 1 ấn và **mở nửa còn lại** trong 7s, miễn phí. Phải đổi dạng bằng S3 mới dùng được |

**Vô Hạn:** loại ấn đó trên người trúng **không còn trần 5**, muốn gắn bao nhiêu cũng được. Hết khi **2s không có ấn mới** hoặc khi Cresia gặt. Hết mà chưa gặt thì tự nổ 60%. Trong lúc Vô Hạn, Cresia +30% tốc đánh. Ấn thứ 6 trở đi mạnh 70% ấn thường.

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Gieo trăng gặt trăng** | *(Cung)* bắn 2 đòn → S1 → 1 đòn liên thanh, đủ 5 ấn → S3 lướt vào, Mưa Tên → đòn Bước Đổi Điệu |
| **Gieo nắng gặt nắng** | *(Đao)* S1 → 2 đòn, đủ 5 ấn → S3 nhảy lùi, choáng 0.7s và mù → bắn Cung |
| **Phá nhịp** | *(Cung)* S1 → bắn 1 đòn → S2 Quang Tiễn phá 2 ấn → đòn cường hóa → S3 lướt vào, gặt phần còn lại → S2 Ám Lưu |
| **Nhật Thực** | *(Cung)* đang có lưỡi trăng, đứng gần cho lưỡi gắn Ấn Nhật, bắn gắn Ấn Nguyệt → S3 gặt cả hai |
| **Đồng Vũ** | *(Cung)* bắn vài đòn → S4 trúng → bắn liên thanh khi Vô Hạn → S3 lướt vào, Mưa Tên lớn → S4 nửa kia → chém → S2 Ám Lưu dùng lại liên tục nhờ ấn vô hạn → S3 lùi, gặt lần nữa |
| **Thoát** | *(Đao)* S3 nhảy lùi, mù kẻ đuổi. *(Cung)* S3 lướt hai lần ra xa, rồi đánh Đao tiếp hoặc chờ hồi |

### Luật chạy
1. **Đổi dạng chỉ bằng S3**, xảy ra ngay lúc bắt đầu lướt hoặc nhảy. S3 không trúng ai vẫn đổi. Không có độ bền, không hết đạn.
2. **Gặt** đúng lúc đổi dạng, địch phải trong 9 đv quanh Cresia. Đổi sang Đao chỉ gặt Nguyệt, sang Cung chỉ gặt Nhật; có cả hai loại thì Nhật Thực gặt hết, gồm cả choáng. Nhật Thực còn trong 5s chờ: gặt như bình thường, loại kia giữ lại.
3. **Mưa Tên** tự rơi theo địch, trong 0.4s, không né được bằng đi bộ; hóa vàng hoặc đang lướt thì tránh được phần rơi lúc đó. Tính là chiêu.
4. **Lướt lần hai** không bấm trong 1.1s thì mất. Lần hai không gặt lại, không cho thêm Bước Đổi Điệu. S3 bắt đầu hồi từ lần lướt đầu.
5. **Lướt và nhảy** bay qua được vực, nhưng chỗ đáp phải có sàn, không thì dừng ở mép gần nhất. Không xuyên tường biên sân.
6. **Mù:** đánh thường của kẻ bị mù **trượt**, chiêu vẫn dùng được. Kháng Hiệu Ứng rút ngắn. Tối đa 1.5s, không áp lại lên cùng người trong 4s.
7. **Nửa còn lại của S4** không kích lại S4 lần nữa. Nửa đầu trượt, hoặc trúng người không có ấn: S4 kết thúc, hoàn 30% hồi. Người trúng vẫn vào Vô Hạn.
8. **Trần 65% máu tối đa** tính gồm: hai nửa S4 và phần ấn thứ 6 trở đi gặt được nhờ Vô Hạn, kể cả tự nổ. Đòn thường, 5 ấn đầu và chiêu khác không tính vào.
9. **Choáng của Lóe Nắng** tối đa 0.7s, trong Vô Hạn Nhật tối đa 1.1s. Mọi choáng từ Cresia lên một người tối đa **2.2s trong mỗi 6s**, vượt thì đổi thành chậm 30%.
10. **Lưỡi trăng** không chặn chiêu, tia, vùng. Lưỡi đã chặn đạn thì vỡ. "Trái với dạng đang cầm": cầm Cung gắn Nhật, cầm Đao gắn Nguyệt.
11. Đòn cường hóa sau S1 giữ 5s, đổi dạng thì **mất**. Ấn trên địch thì không mất khi đổi dạng ngoài phần vừa gặt.
12. **S2 phá ấn nào trước:** loại **trái với loại dạng đang cầm gieo ra**, thiếu mới lấy sang loại kia. Nhờ vậy ấn đang gom để gặt bằng S3 được giữ lại nếu có thể. Một ấn mỗi loại cũng tính là đủ 2. Phá bằng S2 không kích Nhật Thực.
13. **S2 dùng lại:** 3s tính từ lúc phá đủ. Hồi chiêu S2 đếm từ lần dùng **đầu tiên**. Trên người đang **Vô Hạn**, chuỗi không bị giới hạn 3 lần, miễn là mỗi lần vẫn phá đủ 2 ấn; từ lần thứ tư, sát thương tính vào trần 65% của S4. Chỉ lần đầu của chuỗi gây mù.
14. **Quang Tiễn:** hướng khóa lúc bắt đầu báo, Cresia đứng yên 0.75s. Bị choáng thì hủy, hồi còn một nửa. Luồng sáng và mũi tên bị cột chặn. **Ám Lưu:** bị choáng lúc lấy đà thì hủy tương tự; bay qua được vực nhưng dừng ở mép nếu chỗ đáp không có sàn.
15. **Đòn cường hóa của S2** giữ 4s, mất khi đổi dạng. Có cả đòn cường hóa của S1 thì dùng đòn của S2 trước, không cộng. Đòn này vẫn gắn ấn cho mọi người trúng.
16. **Nguyệt Luân tái tạo** cách nhau ít nhất 8s. Phá dư thì ấn dư tính cho lần sau, tối đa giữ 8. Phá ấn trên ảo ảnh, vật triệu hồi không tính. Vầng trăng nhỏ bên hông đầy dần theo số ấn đã phá.
17. Ảo ảnh và vật triệu hồi vẫn nhận ấn, nhưng gặt chỉ gây sát thương, không kích Nhật Thực, không mở nửa còn lại.
18. Đĩa ấn hiện trên đầu địch: nửa trái là trăng, nửa phải là mặt trời, mỗi nửa 5 cánh. Cả hai bên đều thấy.

| Cấp | Nhánh 1 *(Vũ Điệu Trăng: Mưa Tên)* | Nhánh 2 *(Vũ Điệu Nắng: áp sát, khống chế)* | Nhánh 3 *(Đổi Điệu: xoay vòng)* |
|---|---|---|---|
| **3** | **Dây Cung Bạc:** tầm Cung 5.5→6 đv | **Mũi Chân:** cầm Đao +8% tốc chạy | **Ngân Dư:** ấn kéo dài 6→8s |
| **6** | **Trăng Lan:** Mưa Tên trúng địch khác trong 1.5 đv quanh mục tiêu, 50% | **Máu Nóng:** Đao hồi máu 12% sát thương gây ra | **Nối Nhịp:** gặt từ 5 ấn trở lên giảm 1.5s hồi S3 |
| **9** | **Dây Không Dứt:** S1 Cung cường hóa 5 đòn thay vì 3 | **Chói Lòa:** Lóe Nắng từ 4 ấn trở lên giảm 20% giáp và kháng phép 3s | **Thông Thạo:** đòn cường hóa của S1 và S2 **giữ lại** khi đổi dạng |
| **12** | **Mưa Trăng Tròn:** Mưa Tên để lại 1 Ấn Nguyệt mỗi 2 ấn đã gặt | **Vũ Điệu Cuối:** cầm Đao, dưới 35% máu: đòn thường gắn 2 Ấn Nhật và mỗi đòn hồi 2% máu đã mất | **Nhật Nguyệt Hợp Nhất:** Nhật Thực chờ 5→2.5s; mỗi lần Nhật Thực giảm 3s hồi S1, S2 |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh Cung | Một chân nhón, cung vòng tròn vàng | Dây cung là tia sáng, tên bạc | Cánh hoa trăng mở ra trên địch |
| Đánh Đao | Hai tay bắt chéo | Chém trái phải theo nhịp, đòn thứ tư xoay cả người | Cánh hoa nắng mở ra trên địch |
| S1 Cung | Xoay nửa vòng, năm ngón tay kẹp năm tên | Quạt tên bạc xòe ra | Vệt sáng mảnh như dải lụa |
| S1 Đao | Hạ thấp, một chân quét cát | Hai vòng xoay, khăn voan và lưỡi đao thành vòng tròn | Lốc cát nhỏ cuốn theo |
| Nguyệt Luân | Vầng trăng bên hông đầy, tách làm ba | Ba vầng trăng khuyết bay quanh người | Chặn đạn: tiếng "keng", lưỡi vỡ thành hạt bạc |
| S2 Quang Tiễn | Cung giương ngang, mặt trời giữa trưa tụ ở đầu tên, không khí rung như ảo ảnh nóng | Luồng nắng quét thẳng, 0.25s sau mũi tên xé giữa luồng sáng | Mắt địch có vòng tối, vệt cát trên sàn hóa thủy tinh, ấn vỡ, khựng vừa |
| S2 Ám Lưu | Hạ người, hai đao kéo sau lưng, bóng dưới chân sẫm lại | Người tan thành dòng cát đen viền bạc, chảy xuyên qua địch như sông ngầm dưới sa mạc | Vết chém hiện sau khi Cresia đã qua, ấn vỡ, khựng vừa |
| Dùng lại S2 | Chuông chân kêu một tiếng | Dải lụa sáng rực, động tác nhanh hơn | Mỗi lần dùng lại, tiếng nhạc cao thêm một nốt |
| S3 Bước Trăng | Nhún mũi chân | Người thành dải lụa bạc, cung tách đôi thành hai đao | Mưa Tên rơi theo nhịp trống |
| S3 Bước Nắng | Lộn ngược ra sau | Hai đao ghép lại thành cung, bắn khi đầu chúc xuống | Chớp nắng trắng, mắt địch có vòng tối |
| Nhật Thực | — | Trăng và mặt trời trên đĩa ấn trượt chồng lên nhau | Vành sáng đen viền vàng nổ ra, khựng mạnh |
| S4 Nguyệt Thực Tiễn | Quỳ một gối, kéo cung dài, sân tối dần | Mũi tên để lại đường trăng khuyết | Đĩa ấn trên địch vỡ khung, cánh hoa mọc tràn |
| S4 Nhật Diệu Trảm | Hai đao chéo trước ngực, sàn sáng | Lướt như tia nắng qua khe cửa | Vết chém cháy vàng, khựng mạnh |

### Ngoại hình
**Ba điểm 🔑:** **vòng cung vàng chạm khắc mặt trời, tách ra thành hai đao trăng khuyết** · **hai dải lụa mỏng dài** ở cổ tay, một vàng một bạc, luôn bay sau động tác · **mạng che nửa mặt đính xu vàng** và trâm hình nhật thực.

| | |
|---|---|
| Khung | Dáng vũ công trưởng thành, 1,72 đv, vai 0,54, chân dài, đi chân trần trên cát, luôn đứng trên mũi chân |
| Màu | Chủ hồng hoàng hôn `#ec6f8e` · nhấn vàng nắng `#ffc861` · nhấn bạc trăng `#bcd0f2` · da nâu mật `#b57a4f` · tóc đen ánh đỏ `#3d1f24` |
| Trang phục | Áo múa cổ kín tay lửng thêu chỉ vàng, đai hông đính xu, quần lụa rộng bó ở cổ chân, khăn voan dài từ tóc xuống lưng. Vòng chân có chuông nhỏ |
| Theo dạng | Cung: dải lụa vàng sáng, cát quanh chân nóng rực như giữa trưa. Đao: dải lụa bạc sáng, cát dưới chân lạnh, ánh bạc như đêm sa mạc |
| Lưỡi trăng | Ba lưỡi khuyết 0,35 đv xoay ngang hông |
| Thấp máu | Khăn voan tuột, một dải lụa rách, chuông không còn kêu |

**Khác với các tướng gần giống:** Tsukiyo là nhẫn giả tím, chọn sẵn chiêu trước hiệp; Raven, Chrono & Neo đổi súng để đổi cự ly. Cresia **hồng hoàng hôn, có dải lụa và mạng che mặt**, và việc **đổi dạng chính là đòn đánh**.
**Lai lịch:** Hoang Mạc Lorrane. Vũ công của Đế Đô, múa điệu Nhật Nguyệt đón lúc ngày và đêm gặp nhau trên cồn cát. Người ta tới xem múa, và có kẻ không về.
**Tên dễ lẫn:** Cassia *(quỷ máu, `LAM_LAI.md`)*. Trong code dùng tên đầy đủ.
**Điệu bộ:** không bao giờ đứng yên, nghỉ thì đung đưa theo nhịp. Đổi dạng 3 lần liền không bị trúng đòn thì có tiếng nhạc nhỏ. Thắng thì cúi chào khán giả.
**Thoại:** "Theo kịp nhịp của ta không?" · đổi dạng: "Đổi điệu." · Quang Tiễn: "Nắng trưa đấy, đừng nhìn." · Ám Lưu: "Đêm xuống." · Nhật Thực: "Trăng che mặt trời rồi." · S4: "Điệu cuối, xem cho kỹ nhé." · Gặp Euclid: "Ngôi đền của ngươi có chỗ để múa không?"

**🤖 Tự chơi**
- **Vòng lặp chính:** gắn **từ 4 ấn** rồi mới đổi dạng. Đổi sớm hơn chỉ khi cần né, đuổi, hoặc đủ giết.
- **Cầm Cung:** cự ly 4.5–5.5 đv. Đủ ấn và địch đã dùng chiêu khống chế: S3 lướt vào. Lướt lần hai dùng để ra sau lưng địch hoặc né, không lướt theo thói quen.
- **Cầm Đao:** ở sát tối đa khoảng 3s. Đủ 4–5 Ấn Nhật thì S3 lùi. Địch bắt đầu chiêu lớn thì lùi ngay dù ít ấn.
- **Giữ S3** khi đang cầm Đao cạnh đấu sĩ: đó là đường thoát duy nhất.
- **S2** dùng khi địch có **từ 2 ấn** để chắc chắn được dùng lại. Quang Tiễn khi địch đang chậm, đứng đánh thường, hoặc đi thẳng về phía mình. Ám Lưu để bám theo địch bỏ chạy, hoặc xuyên qua địch để né.
- **Đừng phá hết ấn bằng S2** khi đang có 4–5 ấn và S3 sẵn sàng: gặt bằng S3 lợi hơn. S2 hợp lúc S3 đang hồi.
- Nguyệt Luân còn thiếu 1–2 ấn và sắp phải chịu đòn: phá ngay để có giáp ảo.
- **S4** chỉ khi mục tiêu **đang có ít nhất 1 ấn** và S3 sẵn sàng hoặc còn dưới 2s hồi. Trúng Cung: bắn tới khi sắp mất nhịp 2s hoặc đủ giết rồi mới S3.
- **Mua đồ:** giày Pháp Sư → Kiếm Phù Phép → Dao Nguyệt Thực → Mũ Đại Pháp → Quyền Trượng Hư Không; kích hoạt Đai Tên Lửa.
- **Cấm:** Ám Lưu vào giữa hai địch khi S3 đang hồi; nhảy lùi khi sau lưng 3 đv là vực và địch còn chiêu đẩy; đổi dạng khi không có ấn nào chỉ để lấy Bước Đổi Điệu, trừ lúc kết thúc.

**🤝 Võ Đài** — Vai Sát thương. Gắn ấn lên **cả hai** địch bằng S1 rồi mới gặt, vì gặt trúng mọi người trong 9 đv. Mù là món cứu bạn: nhảy lùi bắn Nguyệt Tiễn vào kẻ đang đánh thường bạn mình.
**👁 Gặp Cresia** — **Nhìn đĩa ấn.** Đủ 4–5 cánh trăng thì sắp bị lướt vào, đủ cánh nắng thì sắp bị choáng: lùi quá 9 đv hoặc khống chế trước lúc đó. Vừa thấy đổi sang Đao mà lướt hai lần rồi: S3 đang hồi, **đây là lúc dồn**. Quang Tiễn báo 0.5s: bước ngang ra khỏi luồng sáng. Mang 2 ấn trở lên thì chiêu đó còn quay lại, đừng phản công ngay sau lần đầu. Bị Vô Hạn: nấp cột 2s cho đứt nhịp. Bị mù thì dùng chiêu, đừng đánh thường.

---

## 8. KESTREL DUNE — Cung Thủ Diều Hâu
*Trên cao có một đôi mắt, dưới cát có một mũi tên. Không ai trốn được cả hai.*

> **Cách chơi trong ba câu:** bắn đủ 5 lần để mở **Mắt Săn**, từ đó mũi tên bỏ qua mọi giáp. Địch ở gần thì bắn nhanh ba mũi, địch ở xa thì vào **Ngắm Bắn** từng mũi thật nặng. Mùi Cát tìm ra kẻ trốn, Cát Lưu giữ khoảng cách, còn con diều hâu lo phần kết thúc.

### Nội tại — Tinh Tường
| Phần | Tác dụng |
|---|---|
| **Mắt Diều Hâu** | Kẻ địch **tàng hình trong 5 đv** bị lộ 2s. Hồi 5s, tự kích hoạt, chỉ tính hồi khi thật sự bắt được ai |
| **Tập Trung** | Mỗi lần bắn thường trúng tướng: +1 tầng, mỗi tầng **+3% sát thương đánh thường**, tối đa 5 tầng *(+15%)*. 4s không trúng thì mất hết |
| **Mắt Săn** *(đủ 5 tầng)* | Trong **5s**, toàn bộ sát thương vật lý của đánh thường **chuyển thành sát thương chuẩn**, vẫn chí mạng được *(hệ số ×1.5 thay cho ×1.75)*. Mỗi lần bắn trúng: **+6% tốc đánh**, tối đa +30%. Hết 5s, Tập Trung về 0 và tích lại |

### Ba chiêu và chiêu cuối
| Ô | Tên | Hồi · Mana | Tác dụng |
|---|---|---|---|
| **S1** *(bị động)* | **Ba Mũi Liền Tay** | — | Ở kiểu bắn thường, mỗi lần đánh thường bắn **3 mũi liên tiếp**, mỗi mũi 36→40% SMVL, trúng cùng mục tiêu |
| **S1** *(bật)* | **Ngắm Bắn** | 8→5s · 30 | Nhảy lùi 2.5 đv, vào thế ngắm: tầm **6 → 8→9 đv**, mỗi lần chỉ **1 mũi**, gây **150→190% SMVL**. Tốc đánh **cố định 0.6 lần/giây**; mỗi 1% tốc đánh cộng thêm đổi thành **+0.6% SMVL** cho mũi tên. **Đứng yên 0.5s mỗi lần ngắm**, giữa hai lần được đi lại |
| **S1** *(bấm lại)* | **Buông Thế** | 1s · 0 | Về kiểu bắn thường, không nhảy |
| **S2** | **Mùi Cát** | 12→9s · 45 | Thả nắm cát xuống vùng bán kính 3 đv trong 9 đv, báo 0.4s: 60→180 +60% SMVL lên mọi địch, chậm 25→40% trong 1.5s. **Một** tướng gần tâm nhất bị **lộ vị trí 4s**: thấy qua cột, bụi và tàng hình; Kestrel bắn kẻ đó xa thêm 1 đv |
| **S3** | **Cát Lưu** | 12→8s mỗi lượt · 35 | Trượt 2.5 đv theo hướng chọn. **Dùng được khi đang ngắm** mà không mất thế. Đòn đánh thường kế trong 4s **chắc chắn chí mạng**. Tích 1 lượt, từ cấp 3 tích **2 lượt** |
| **S4** | **Thiên Nhãn: Bão Cát Diều Hâu** | 110/95/80s · 100 | Huýt sáo 0.4s, gọi **diều hâu cát khổng lồ** lượn trên sân **8s**: mọi địch bị lộ, **Mắt Săn mở ngay và giữ suốt 8s**. Mỗi lần Kestrel bắn trúng, diều hâu mổ xuống người đó 25/40/55 +15% SMVL |
| **S4** *(bấm lại, hoặc hết 8s)* | **Bổ Nhào** | — | Diều hâu lao dọc một đường 12 đv rộng 2 đv, báo **0.8s**: 250/375/500 +90% SMVL, **đẩy 2.5 đv** theo đường bay |

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Mở Mắt Săn** | S2 làm chậm → bắn thường 5 lần → Mắt Săn → S3, đòn chí mạng chuẩn → bắn tiếp |
| **Tỉa từ xa** | S1 nhảy lùi → S2 lộ vị trí → ngắm → S3 né *(vẫn giữ thế)* → mũi tên chí mạng |
| **Bị áp sát** | S3 trượt ngang → S1 nhảy lùi → ngắm một mũi → bấm lại, bắn ba mũi |
| **Đại chiến** | S4 → bắn liên tục trong 8s → địch lùi về phía vực → Bổ Nhào đẩy xuống |

### Luật chạy
1. **Một lần bắn** ba mũi tính là một đòn thường: một tầng, một lần kích hiệu ứng trúng đòn, chí mạng quay **một lần** cho cả ba. Ba mũi cách nhau 0.08s, mục tiêu khuất cột thì mũi còn lại trúng cột.
2. **Mắt Săn** chỉ đổi phần sát thương **vật lý** của đánh thường. Sát thương phép từ trang bị giữ nguyên. Sát thương chuẩn bỏ qua giáp, **không** bỏ qua giáp ảo và giảm sát thương. Chiêu không được đổi.
3. Đang Mắt Săn thì không tích tầng. +15% của Tập Trung vẫn giữ trong lúc đó. Vô Cực Cung làm chí mạng của Mắt Săn thành ×1.75.
4. **Ngắm Bắn:** đứng yên tính từ lúc giương cung; tự đi thì hủy mũi đó, không mất thế. Choáng thì mất mũi đang ngắm, vẫn giữ thế. Vẫn được bắn vào kẻ ở sát. Tốc đánh cộng thêm gồm cả của Mắt Săn.
5. **S1** hồi từ lúc bật. Bấm lại không tốn gì, nhưng muốn vào thế lần nữa phải chờ hồi. Nhảy lùi ngược hướng địch gần nhất; sau lưng là vực thì dừng ở mép.
6. **Tầm khi ngắm** không vượt **10 đv** dù cộng từ mọi nguồn. Tên không xuyên cột.
7. **S2** không trúng ai thì không lộ ai. Kẻ tàng hình trong vùng vẫn trúng.
8. **S3** không xuyên người, không xuyên tường, không bay qua vực. Đòn chắc chắn chí mạng không cộng dồn từ hai lượt.
9. **S4:** diều hâu không bị nhắm, không bị bắn hạ. Kestrel bị choáng thì Mắt Săn vẫn chạy; Kestrel chết thì diều hâu bay đi, không có Bổ Nhào. Hết 8s tự Bổ Nhào vào địch gần nhất. Hết S4, Tập Trung về 0.
10. Sát thương mổ và Bổ Nhào tính vào trần 65% máu tối đa; đánh thường trong lúc đó thì không.

| Cấp | Nhánh 1 *(Thần Tiễn: Ngắm Bắn)* | Nhánh 2 *(Mưa Tên: bắn nhanh)* | Nhánh 3 *(Lữ Khách Cát: cơ động)* |
|---|---|---|---|
| **3** | **Nín Thở:** ngắm nhanh hơn, đứng yên 0.5→0.35s | **Dây Cung Nóng:** Tập Trung mỗi tầng 3→4% | **Giày Cát:** S3 trượt xa 2.5→3.2 đv |
| **6** | **Vừa Đi Vừa Ngắm:** ngắm **không cần đứng yên**, chỉ bị giảm 40% tốc chạy | **Bốn Mũi:** kiểu bắn thường bắn 4 mũi, mỗi mũi 30→33% SMVL | **Dấu Vết:** địch bị Mùi Cát lộ: Kestrel chạy về phía hoặc ra xa nó nhanh hơn 15% |
| **9** | **Xuyên Tim:** mũi Ngắm Bắn xuyên người, kẻ phía sau chịu 60% | **Mắt Không Chớp:** Mắt Săn 5→6.5s | **Bão Trong Tay:** S3 thêm 1 lượt tích |
| **12** | **Một Mũi Là Đủ:** trong thế ngắm, cứ mũi thứ 4 trúng tướng gây thêm 10% máu đã mất, sát thương chuẩn | **Săn Không Nghỉ:** hết Mắt Săn thì giữ lại 3 tầng thay vì về 0 | **Đôi Cánh:** trong S4, S3 hồi còn 2s và trượt được qua vực *(chỗ đáp phải có sàn)* |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Bắn thường | Ba tên kẹp giữa các ngón | Tạch-tạch-tạch, dây cung rung ba lần | Ba bụi cát nhỏ |
| Mắt Săn | Mắt sáng hổ phách, bóng diều hâu lướt qua sàn | Tên thành vệt trắng mảnh | Xuyên giáp không tóe lửa, chỉ có lỗ sáng |
| S1 | Bật lùi, một gối chạm cát | Kéo cung quá tai, đường ngắm mảnh hiện ra | Khựng vừa, mục tiêu bị giật vai *(không đẩy)* |
| S2 | Bốc cát ở túi hông, thổi | Cát bay thành dải, xoáy xuống vùng | Hình mắt chim hiện trên đầu kẻ bị lộ |
| S3 | Nghiêng người, chân lún cát | Trượt trên sóng cát, áo choàng phủ sàn | Đầu tên kế tiếp đỏ rực |
| S4 | Hai ngón đưa lên miệng huýt sáo | Cát cuộn thành diều hâu sải cánh 5 đv, sân ngả màu hoàng hôn | Mổ: vệt cát chéo. Bổ Nhào: cả đường cát nổ tung, khựng mạnh |

### Ngoại hình
**Ba điểm 🔑:** **cung dài hơn người, hai đầu là cánh diều hâu** · **khăn trùm và áo choàng cát phủ một bên vai** · **mặt nạ mỏ chim kéo lên trán**, chỉ hạ xuống khi ngắm.

| | |
|---|---|
| Khung | Cao, săn chắc, 1,85 đv, vai 0,66. Áo lữ khách sa mạc nhiều lớp, bắp chân quấn vải chống cát, ủng mềm |
| Màu | Chủ đất nung `#c9793f` · phụ cát nhạt `#e4cfa3` · nhấn lam ngọc cổ `#2b9c9a` · da nâu `#8f5f3f` |
| Đầu | Khăn turban đất nung quấn cả cổ, đuôi khăn bay ngược gió; mắt hổ phách, dải than đen ngang mắt chống chói |
| Vũ khí | Cung sừng cao 1,9 đv bọc da, buộc lông chim; ống tên đan bằng cói đeo sau hông; găng da của người nuôi chim ở tay trái |
| Diều hâu nhỏ | Một con diều hâu thật đậu trên vai, bay quanh khi Mắt Săn mở |
| Thấp máu | Áo choàng rách, diều hâu kêu gọi trên đầu |

**Khác với các tướng gần giống:** Elara là cung thủ rừng; Sniper bám tường bằng súng; Cresia múa với cung vòng tròn. Kestrel **nâu cam, áo choàng cát, cung cánh chim**.
**Lai lịch:** Hoang Mạc Lorrane. Trinh sát dẫn đường cho các đoàn thương buôn qua cồn cát. Diều hâu tên là Dune, nuôi từ lúc mới nở.
**Điệu bộ:** hay ngẩng nhìn trời, thử hướng gió bằng nắm cát. Thắng thì giơ tay cho diều hâu đậu.
**Thoại:** "Thấy ngươi rồi." · S1: "Đứng yên nào." · S4: "Dune, xuống!" · Gặp Zafir: "Cát không giấu được ngươi đâu, báo con."

**🤖 Tự chơi**
- **Chọn kiểu bắn:** địch trong 6 đv và chưa có cách áp sát thì bắn ba mũi. Địch ngoài 6 đv, đang chạy, hoặc là đấu sĩ chưa lao vào thì **Ngắm Bắn**.
- **Ưu tiên giữ nhịp** để đủ 5 tầng, không đổi mục tiêu vô cớ. Mắt Săn mở thì dùng S3 ngay cho đòn chí mạng chuẩn, bắn người nhiều giáp nhất trong tầm.
- **S2** để giữ chân trước khi bắn, khi địch vừa tàng hình, hoặc vào người đang đuổi mình.
- **S3** giữ ít nhất một lượt để né khi địch còn chiêu lao tới.
- **S4** khi địch trong 8 đv và máu 40–80%. **Bổ Nhào** ngay khi đường bay hướng ra vực hoặc tường, hoặc khi đủ giết; không thì để hết 8s.
- **Mua đồ:** giày Cuồng Nộ → Vô Cực Cung → Súng Bão → Cung Diệt Khổng Lồ → Khiên Sinh Tử; kích hoạt Cung Phong Thần. **Không cần món xuyên giáp.**
- **Cấm:** vào thế ngắm khi địch cận chiến trong 3 đv và S3 đã hết lượt; trượt về phía địch, trừ khi đủ giết.

**🤝 Võ Đài** — Vai Sát thương. Dọn tank cho đội nhờ sát thương chuẩn. S2 và S4 lộ địch cho cả đội thấy.
**👁 Gặp Kestrel** — Mắt sáng hổ phách là **5s nguy hiểm**: nấp cột hoặc rời tầm bắn, giáp lúc đó vô dụng nên hãy dùng giáp ảo. Mắt vừa tắt là lúc vào. Đang quỳ ngắm thì bước ngang ra sau cột. Hết hai lượt trượt là không còn đường chạy.

---

## 9. ZAFIR — Thợ Săn Quỷ Quyệt
*Tàng hình giữa hoang mạc. Mạnh mẽ như báo. Lạnh lẽo như màn đêm.*

> **Cách chơi trong ba câu:** rời khỏi giao tranh để tan vào cát, vừa hồi máu vừa vòng ra sau lưng con mồi. Vồ một lượt thật đau rồi lại biến mất. Mỗi chiến tích thêm một chiếc **Nanh** vĩnh viễn, còn con mồi yếu máu thì không bao giờ thoát được cú cắn cuối.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Tan Vào Cát** | **3s** không gây và không nhận sát thương: **tàng hình**, +15% tốc chạy, mỗi giây hồi 1.5% máu tối đa +3% máu đã mất. Đánh thường, dùng S1, S3 hoặc trúng đòn thì hiện ra. Địch trong **1.5 đv** thấy bóng mờ |
| **Vồ Mồi** | Đòn đánh thường đầu tiên từ tàng hình: thêm **40 +8/cấp +35% SMVL**, làm chậm 30% trong 1s. Từ sau lưng địch thì thêm 25% nữa |
| **Nanh Chiến Lợi** *(vĩnh viễn)* | Mỗi Nanh **+1 SMVL**, giữ tới hết trận, **không có trần**. Vồ Mồi trúng tướng: +1 *(cách nhau ít nhất 8s)*. Hạ gục hoặc hỗ trợ: +3. Kết liễu bằng S4: thêm +3 |

### Ba chiêu và chiêu cuối
| Ô | Tên | Hồi · Mana | Tác dụng |
|---|---|---|---|
| **S1** | **Vuốt Báo** | 6→4s · 25 | Cào hai nhát trong hình quạt 2.5 đv: mỗi nhát 30→80 +38% SMVL. Địch dưới 50% máu chịu thêm 20%. Trúng cả hai nhát thì đòn thường kế nhanh gấp đôi |
| **S2** | **Màn Đêm Lạnh** | 14→10s · 45 | Ném túi bóng đêm vào vùng bán kính 2.5 đv trong 6 đv, bay 0.3s: 60→180 +55% SMVL, chậm 35→45% trong 1.5s. **Vùng tối nằm lại 4s**: Zafir bước vào thì **tàng hình ngay** *(mỗi vùng một lần, tối đa 1.5s sau khi rời vùng)*. Địch trong vùng chỉ thấy trong 2.5 đv |
| **S3** | **Báo Vồ** | 13→9s · 40 | Nhảy tới một địch hoặc một điểm trong 5 đv: 50→150 +50% SMVL trong 1.2 đv. **Nhảy từ tàng hình:** choáng 0.6s. Trúng tướng **dưới 40% máu**: hoàn 50% hồi chiêu |
| **S4** | **Cuộc Săn Đêm** | 110/95/80s · 100 | Đánh dấu một tướng trong 9 đv làm **Con Mồi**. Zafir **tàng hình 3.5s**, +40% tốc chạy hướng về Con Mồi, thấy Con Mồi ở bất cứ đâu |
| **S4** *(bấm lại trong 3.5 đv)* | **Cắn Cổ** | — | Báo 0.4s, vồ lên cắn: 300/450/600 +130% SMVL, tăng theo máu đã mất của Con Mồi, tối đa **+50%** khi nó còn 25% máu trở xuống. Sau cú cắn, còn dưới **12/15/18% máu tối đa** thì bị **kết liễu**. Kết liễu xong: hồi 20% máu tối đa, hoàn 40% hồi S4, **tàng hình lại ngay 2s** |

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Săn cơ bản** | Tàng hình → vòng ra sau lưng → S3 choáng → đòn thường → S1 → đòn thường nhanh → rút |
| **Đêm lạnh** | S2 vào chỗ địch → bước vào vùng tối, tàng hình → **Vồ Mồi** → S1 |
| **Rút** | S2 dưới chân mình → tàng hình → đi ngang → 3s sau tự hồi máu |
| **Kết liễu** | Địch dưới 45% máu → S4 → áp sát → Cắn Cổ → tàng hình lại, tìm người thứ hai |

### Luật chạy
1. **Tàng hình:** địch và AI không thấy vị trí thật ngoài 1.5 đv, chiêu nhắm mục tiêu không khóa được; chiêu theo vùng vẫn trúng và làm lộ. Mỗi 2s có một vệt cát nhỏ dưới chân Zafir mà ai cũng thấy.
2. **Tan Vào Cát** tính lại 3s sau mỗi lần gây hoặc nhận sát thương, kể cả cháy, độc. **Hồi máu** chỉ chạy khi đang ở trạng thái này, không chạy khi tàng hình nhờ S2 hoặc S4.
3. **Chống trốn cả hiệp:** Tan Vào Cát kéo dài tối đa **8s** mỗi lần. Hết 8s thì hiện ra, phải gây sát thương lên tướng rồi mới tàng hình lại được.
4. **Dùng S2 không làm lộ** khi đang tàng hình. Trúng đòn trong lúc tàng hình thì hiện ra 1s; còn trong vùng tối cũng không tàng hình lại nhờ vùng đó.
5. **Vồ Mồi** dùng được với mọi loại tàng hình. Rời tàng hình bằng S3 thì đòn thường kế trong 1.5s **vẫn** được tính là Vồ Mồi. Sau lưng: góc 120° phía sau địch.
6. **S3** bay qua người và cột, qua được vực nếu chỗ đáp có sàn. Choáng giữa đường: rơi tại chỗ, trên vực thì chết.
7. **S4:** Con Mồi **biết** mình bị đánh dấu *(dấu vuốt trên đầu, tiếng gầm)*. Trong S4, trúng đòn chỉ làm lộ 0.5s. Hết 3.5s mà chưa cắn: chiêu kết thúc, hoàn 40% hồi. Đánh thường và S1 kết thúc tàng hình nhưng vẫn cắn được cho tới hết 3.5s.
8. **Cắn Cổ:** Zafir bị choáng trong 0.4s báo thì hủy, hoàn nửa hồi. Con Mồi lướt ra xa quá 5 đv thì hụt. Sát thương cắn không quá 65% máu tối đa; kết liễu xét **sau** đó và không tính vào trần.
9. **Kết liễu** xuyên giáp ảo. Không kết liễu được kẻ đang hóa vàng hoặc đang không thể chết.
10. **Nanh** từ ảo ảnh, vật triệu hồi: không có. Chết không mất Nanh. Số Nanh hiện cạnh ảnh tướng, cả hai bên thấy.

| Cấp | Nhánh 1 *(Báo Đen: xả một lượt)* | Nhánh 2 *(Bóng Đêm: ẩn và rút)* | Nhánh 3 *(Bộ Sưu Tập: Nanh)* |
|---|---|---|---|
| **3** | **Vuốt Dài:** S1 tầm 2.5→3 đv | **Bước Êm:** địch chỉ thấy bóng mờ trong 1 đv thay vì 1.5 | **Thèm Săn:** Vồ Mồi cho Nanh cách nhau 6s thay vì 8s |
| **6** | **Gặm Giáp:** Vồ Mồi giảm 20% giáp trong 3s | **Đêm Dài:** vùng tối S2 kéo dài 6s, tàng hình được 2 lần | **Vòng Nanh:** mỗi 10 Nanh: +2% hút máu, tối đa +10% |
| **9** | **Vồ Kép:** S3 trúng tướng thì trong 2s nhảy được lần nữa 3 đv, 50% sát thương | **Máu Lạnh:** Tan Vào Cát sau 2.2s thay vì 3s | **Đánh Hơi:** địch dưới 40% máu hiện vị trí cho Zafir ở mọi nơi; +12% tốc chạy về phía nó |
| **12** | **Chúa Sơn Lâm:** Cắn Cổ kết liễu xong thì **đánh dấu ngay** kẻ khác trong 9 đv, cắn lần hai 60% sát thương. Solo: thay bằng +25% tốc đánh 5s sau khi cắn trúng | **Ảo Ảnh Hoang Mạc:** vào tàng hình thì để lại một bóng giả đi tiếp hướng cũ 2s | **Nanh Cuối:** mỗi Nanh thêm 0.1% ngưỡng kết liễu, tối đa +5 điểm %. *(tổng cao nhất 20%, theo trần chung)* |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Hạ thấp người, vai trước vai sau | Dao cong và vuốt sắt luân phiên | Ba vệt cào mảnh |
| Tan Vào Cát | Kéo khăn che mặt | Người rã thành cát từ chân lên | Chỉ còn hai đốm mắt lam, rồi tắt |
| Vồ Mồi | — | Cát tụ lại thành người ngay sau lưng địch | Khựng vừa, bóng báo hiện chớp mắt |
| S1 | Hai tay mở rộng | Chéo trái, chéo phải | Năm vệt cào lam |
| S2 | Rút túi vải đen ở thắt lưng | Túi vỡ, đêm tràn ra như mực, có sao li ti | Hơi lạnh bám lên địch, bước chân có sương |
| S3 | Bốn chi chạm cát, cát lún xuống | Bóng báo đen trùm lên người khi nhảy, kéo theo đuôi cát | Đè địch xuống, cát bắn thành vòng |
| S4 | Gầm khẽ, cả sân thành đêm sa mạc, trăng lưỡi liềm trên cồn cát | Dấu vuốt sáng trên đầu Con Mồi, nhịp tim vang dần | Báo đen khổng lồ ngoạm, màn hình đen 0.1s, khựng mạnh |
| Kết liễu | — | Một chiếc nanh mới xâu vào dây chuyền | Địch tan thành cát |

### Ngoại hình
**Ba điểm 🔑:** **áo da báo đen có đầu báo làm mũ trùm** · **dây chuyền nanh** dài dần theo chiến tích · **găng vuốt sắt tay trái, dao cong tay phải**.

| | |
|---|---|
| Khung | Dẻo, săn, 1,78 đv, vai 0,62, đứng khom, trọng tâm rất thấp. Tay và ngực quấn vải lanh sờn, khăn choàng ngắn màu cát lộn mặt trong là màu đêm |
| Màu | Chủ lam đêm sa mạc `#4f79c4` · phụ đen báo `#15161d` · phụ cát nguội `#a8977a` · nhấn trắng nanh `#ece4d2` · da nâu sẫm `#6d4630` |
| Đầu | Mũ đầu báo che tới mũi, khăn che miệng, chỉ thấy hai mắt lam sáng |
| Nanh | 5, 15, 30, 50 Nanh: dây chuyền thêm một vòng. Từ 30: vai áo mọc gai nanh |
| Thấp máu | Mũ trùm rơi ra sau, vải quấn tay bung ra, thở ra hơi lạnh |

**Khác với các sát thủ khác:** Vesper mặt nạ quạ, tím; Kip nhỏ, tóc nhọn; Tsukiyo nhẫn giả; Galo hóa thú thật. Zafir **vẫn là người**, chỉ có **bóng** là báo.
**Lai lịch:** Hoang Mạc Lorrane. Ngày ngủ dưới cát, đêm mới đi săn, lúc hoang mạc lạnh nhất. Kestrel Dune là đối thủ tự nhiên, vì mắt diều hâu nhìn ra kẻ tàng hình.
**Điệu bộ:** không phát tiếng bước chân, nghiêng đầu ngửi gió. Thắng thì ngồi xổm lau dao, thêm nanh vào dây.
**Thoại:** "Ngươi nghe thấy gì không? Không à? Tốt." · S2: "Đêm xuống rồi." · S4: "Chạy đi. Ta thích lúc nó chạy." · Gặp Kestrel: "Bảo con chim của ngươi nhắm mắt lại."

**🤖 Tự chơi**
- **Đầu hiệp** chờ Tan Vào Cát *(3s)* rồi đi vòng, vào từ sau lưng hoặc bên hông.
- **Một lượt săn:** S3 → đòn thường → S1 → đòn thường, khoảng 2s. Không giết được thì S2 dưới chân để rút, đi vòng, chờ hồi máu.
- **Ở lại đánh tiếp** chỉ khi địch dưới 40% máu hoặc đã hết chiêu khống chế.
- **S2** giữ cho lúc rút khi máu dưới 60%; trên mức đó thì dùng để vào.
- **S4** khi Con Mồi dưới 45% máu, hoặc dưới 60% nếu S1 và S3 đều sẵn. Cắn khi ước tính máu còn lại dưới ngưỡng kết liễu; giây thứ 3 mà chưa đủ thì vẫn cắn.
- **Gặp kẻ lộ được tàng hình** *(Kestrel)*: đứng ngoài 5 đv chờ Mắt Diều Hâu vừa bắt xong rồi mới vào.
- **Mua đồ:** giày Thủy Ngân → Dao Găm Bóng Đêm → Lưỡi Hái Tàn Cuộc → Vuốt Trăng → Kiếm Song Sinh; kích hoạt Gươm Tàn Bạo.
- **Cấm:** đứng tàng hình hết 8s mà không vào; S3 qua vực khi địch còn chiêu choáng; đổi đòn lâu với đấu sĩ đầy máu.

**🤝 Võ Đài** — Vai Sát thương. Để đồng đội mở trước, vào sau 1–2s nhắm người ít máu nhất. Kết liễu xong được tàng hình lại nên có thể săn tiếp người thứ hai.
**👁 Gặp Zafir** — Biến mất thì **lưng áp tường hoặc cột**, tung chiêu vùng quanh mình, nhìn vệt cát mỗi 2s. **Giữ máu trên 45%**, dưới mức đó là vào tầm săn. Đánh dính cháy, độc để nó không tàng hình được. Bị dấu Con Mồi: giữ chiêu lướt hoặc choáng cho lúc 0.4s trước cú cắn.

---

## 10. Bài thử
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

**Livor**
1. 2800 máu tối đa, từ giây 3: mất 84 máu mỗi giây. Không đánh ai: dừng ở 280 máu, không chết.
2. Gây 150 sau kháng phép lên địch còn 100 máu: hồi 100. Địch có hiệu ứng giảm 40% hồi máu lên Livor: hồi 60.
3. 6 tầng, 300 SMPT, địch 3000 máu, 0 kháng phép: đốt 1.56% là 46.8 mỗi giây; giáp và kháng phép của địch giảm 18%.
4. S2 cấp 5, địch 100 giáp và 50 kháng phép, Livor 60 giáp và 62 kháng phép: cướp 27 giáp *(địch hơn, ×1.5)* và 9 kháng phép. Hết 5s trả lại đúng.
5. Địch có 300 giáp ảo, Livor không có, S2 cấp 5: cướp 85%, Livor được 255.
6. Bật S1 rồi S2 sau 1s: S2 rộng 4.5 đv, gây nốt 4 nhịp acid còn lại lên người trúng.
7. Trườn khi S1 bật: có vệt acid 2s. Bị đẩy khỏi mép lúc trườn: rơi và chết.
8. Nhảy lùi khi sau lưng là vực: đáp ở chỗ có sàn, không rơi.
9. Leviathan dùng S2 hai lần lên một địch: giữ cả hai lần cướp tới hết dạng, lần ba không cướp thêm.
10. Đấu 50 trận với từng tướng trong 6 tướng mẫu. Thắng quá 55% hoặc hiệp dài quá 45s: tăng mất máu 3→3.5% trước, **không** đụng con số 100%. Dưới 45%: giảm còn 2.5%.

**Yamada**
1. Địch đánh trước: mang Dấu ngay. Người thứ hai đánh trong lúc đó: không có Dấu.
2. Yamada 35% máu: +15% sát thương, +18% hút máu. 67.5% máu: +7.5% và +9%.
3. S3 cấp 5, 250 SMVL, địch 0 giáp mang Dấu, Yamada đầy máu, đủ 3 nhát: 3 × 170 × 1.1 = 561, cộng thêm phần chuẩn của Đoạn Tội (60 +3% máu tối đa) × 1.1, rồi bị đẩy 1.5 đv.
4. Địch đứng sẵn trong vùng, chỉ đi bộ và đánh thường: không bị chém nhát nào.
5. Địch đứng cách 5 đv, S1 kéo 1.2 đv: vào vùng ở 3.8 đv, bị chém.
6. Địch lướt 5 đv qua vùng: dừng 0.5 đv bên trong rìa.
7. Choáng từ ngoài vùng: vùng tắt, S3 hồi còn 60%. Choáng từ trong vùng: kẻ đó bị chém rồi vùng mới tắt.
8. S2 trúng sau nhát S3 1s: hồi S2 giảm nửa. Trúng sau 3.5s: không giảm.
9. S4: địch dùng 6 chiêu trong 5s: bị chém 4 lần. Đứng im và ra khỏi vùng trước lúc khép: không bị nhát nào.
10. S4 cấp 3 lên địch còn 20% máu: mọi nhát cộng lại không quá 65% máu tối đa.
11. Solo, gây 15% máu tối đa trong thời gian Dấu: hồi 5% máu, chiêu giảm 20% hồi, chỉ một lần mỗi Dấu.
12. AI: trong 20 hiệp, ít nhất 60% số lần S3 chém được từ 1 nhát; ít nhất một nửa số lần S2 dùng trong 3s sau nhát chém.

**Pactum**
1. 60 Vật Sở Hữu: +18 SMVL, +18% chí mạng, Vận May 19%. 300 Vật: +90 SMVL, +90% chí mạng, Vận May 55%.
2. Chí mạng 130%, Vận May 80%: tính là 100% và 110%, tức mọi chí mạng đều Kép và Kép đau thêm 10%.
3. 250 SMVL, địch 0 giáp: thường 250, chí mạng 437.5, Kép 656. Có Vô Cực Cung: Kép 750.
4. Màu xu hiện trước khớp với kết quả đòn trong 1000 đòn thử, của cả Pactum lẫn đồng đội.
5. Pactum chết hoặc rớt vực khi có 100 Vật: hiệp sau vẫn 100. Kiếm 40 Vật trong một hiệp: được đủ 40.
6. Pactum 100 Vật, đồng đội 20% chí mạng đứng cách 6 đv: đồng đội có 38% chí mạng, 25% trong số đó thành Kép. Ra 9 đv: hết sau 2s.
7. Đầu Tư lên một pháp sư: chiêu của người đó chí mạng được ×1.4, lần chí mạng đầu là Kép ×1.8. Hết 5s: chiêu không chí mạng nữa.
8. Đồng đội nhặt xu S1: đòn thường kế chắc chắn chí mạng, Pactum +1 Vật.
9. Địch đang vay, đánh trúng 2 đòn thường và 2 chiêu: đủ (2 + 3.33 ≥ 5), không bị siết. Pactum vẫn +1 Vật.
10. Địch cách 10 đv lúc hết 5s: chịu 50% sát thương siết nợ.
11. Vận Rủi: địch dùng chiêu lướt: đứng yên, mana trả lại, chiêu hồi 3s. Dùng chiêu cuối: chiêu ra bình thường, Vận Rủi mất. Helsa bắn: đòn không ra, có thoại kẹt súng.
12. S4 với Vận May 45%: tỉ lệ thắng 90%, không hơn. THẮNG: đồng đội ở góc sân xa vẫn có Giờ Vàng 6s. THUA: đồng đội có 3s, Pactum không có, số Vật không đổi.
13. Đo riêng trong Võ Đài: đồng đội có Pactum phải gây nhiều hơn 25–40% so với đi cùng người không buff. Quá 40%: giảm chí mạng của Đầu Tư trước.
14. Đo số Vật mỗi hiệp: mong đợi 12–18. Trận dài mà quá mạnh thì **giảm chỉ số mỗi Vật**, không đặt trần.

**Euclid**
1. S1 ném xa hết tầm không trúng ai: vùng vẫn nở, 9 ô, 1 Ô Nổ, 1 Ô Cột, không ô nào dưới chân người.
2. Đứng ngoài vùng: vùng 8s tan sau 4s. Vào trong: đếm lại bình thường.
3. Tam Trảm cấp 5, 400 SMPT, một địch 0 kháng phép: 250 + 125 + 125 = 500, nhân 1.12 vì đang trong vùng = 560.
4. Dời Ô: địch bước khỏi ô trong 0.35s thì không bị dời. Chọn ô không có sàn: không cho.
5. Tráo địch vào Ô Nổ rồi Kích Nổ chọn ô khác: Ô Nổ nổ cùng, sát thương ×1.5, choáng 0.5s.
6. Đứng trong Ô Khóa 2s: câm lặng đúng 1s. Bước ra: hết ngay.
7. Khối rơi theo đúng thứ tự Khiên, Súng, Ngắm, Pháo, kể cả khi dùng P.
8. Hoán Đổi với địch đang đứng trên sàn: đổi. Địch đang bay: không đổi.
9. S4: địch Tốc Biến ra ngoài: bị vách chặn, đứng sát vách. Euclid cũng vậy. Đạn đồng đội từ ngoài bay vào trúng.
10. Sụp Đổ, địch ở ô góc: 50% sát thương, không kéo, không choáng.
11. S4 hai bước cộng lại lên một địch: không quá 65% máu tối đa.
12. Chuỗi S2, S3, S4: tổng khống chế không quá 2.5s trong 6s.
13. AI: ít nhất 60% thời gian có vùng thì Euclid đứng trong đó; ít nhất một phần ba số lần Kích Nổ có dùng Ô Nổ trúng người.

**Cresia**
1. Cấp 9, 300 SMPT, địch 0 kháng phép có 5 Ấn Nguyệt, đổi sang Đao: Mưa Tên 5 × 42.5 = 212.5. Ấn Nhật trên địch khác không bị gặt.
2. 5 Ấn Nhật, đổi sang Cung: choáng 0.7s. 2 ấn: 0.4s.
3. Địch 3000 máu có 5 ấn mỗi loại, cấp 9: Nhật Thực thêm 42 + 150 = 192 sát thương chuẩn, mọi ấn mất. 3s sau lại có đủ hai loại: chỉ gặt một loại, không nổ chuẩn.
4. Địch cách 10 đv lúc đổi dạng: ấn không bị gặt, vẫn còn.
5. S1 Cung trúng cả 5 mũi vào một người ở sát: chỉ tính 3 mũi, gắn 2 ấn. Cấp 5, 400 SMPT: 175 + 70 + 70 = 315.
6. Lướt 1 lần rồi chờ 1.2s: không lướt lần hai được, vẫn là Song Đao.
7. Đang lướt thì viên đạn bay qua: không trúng. Vùng cháy đang nằm sẵn: vẫn trúng.
8. Nhảy lùi khi sau lưng là vực: đáp ở mép, không rơi. Bị đẩy trong lúc lùi: bình thường.
9. Nguyệt Luân lúc cầm Cung: lưỡi gắn Ấn Nhật. Đổi sang Đao: lưỡi vẫn quay, gắn Ấn Nguyệt.
10. S4 Cung trúng địch không có ấn: vào Vô Hạn, không mở nửa còn lại, hoàn 30% hồi.
11. Vô Hạn Nguyệt, gắn 12 ấn rồi đổi dạng: 5 ấn đủ + 7 ấn × 70%. Dừng 2s không gắn: tự nổ 60%.
12. Hai nửa S4 cộng ấn thứ 6 trở đi: không quá 65% máu tối đa của mỗi người.
13. Bị mù: đòn thường trượt, chiêu vẫn trúng.
14. AI: trung bình ít nhất 3.5 ấn mỗi lần gặt; mỗi hiệp đổi dạng ít nhất 4 lần; không quá 10% số lần đổi mà không có ấn nào.
15. Quang Tiễn trúng địch có 3 Ấn Nguyệt: phá 2, còn 1, dùng lại được trong 3s. Trúng địch có 1 ấn: phá 1, không dùng lại được.
16. Cầm Cung, địch có 4 Ấn Nguyệt và 2 Ấn Nhật, dùng S2: mất 2 Ấn Nhật, còn đủ 4 Ấn Nguyệt. Nhật Thực không nổ.
17. Địch có 10 ấn, S2 dùng liên tiếp: dừng sau lần thứ 3. Địch đang Vô Hạn có 10 ấn: dùng được tới khi hết ấn, tổng tính theo trần 65%.
18. Quang Tiễn, S3, dùng lại S2: ra Ám Lưu, 60% sát thương, không gây mù, không tốn mana.
19. Gặt 5 ấn rồi S2 phá 2, rồi phá thêm 2: Nguyệt Luân tái tạo, bộ đếm còn 1. Tái tạo lần trước mới 5s: chờ đủ 8s rồi mới hiện.

**Kestrel Dune**
1. Bắn trúng 5 lần: Mắt Săn mở, 5s. Hết giờ: 0 tầng. Ba mũi của một lần bắn chỉ tính 1 tầng.
2. S1 cấp 5, 250 SMVL, Mắt Săn, địch 100 giáp: 3 × 40% × 250 × 1.15 = 345 sát thương chuẩn. Chí mạng: 517.5.
3. Cùng số đó, chưa có Mắt Săn, 4 tầng: 300 × 1.12 = 336, qua 100 giáp còn 168.
4. Ngắm Bắn cấp 5, 250 SMVL, +50% tốc đánh từ đồ: mỗi mũi 190% + 30% = 220% SMVL là 550. Tốc đánh vẫn 0.6.
5. Đi trong lúc giương cung: mũi đó hủy, vẫn còn trong thế ngắm. Có nhánh Vừa Đi Vừa Ngắm: không hủy.
6. S3 khi đang ngắm: vẫn trong thế, mũi kế chắc chắn chí mạng. Dùng 2 lượt liền: chỉ một mũi chí mạng.
7. Zafir tàng hình đi vào 5 đv: lộ 2s. Ra rồi vào lại sau 3s: chưa lộ, phải đủ 5s.
8. Mùi Cát trúng hai địch: cả hai chịu sát thương và chậm, chỉ một người bị lộ.
9. S4: Mắt Săn đủ 8s dù trước đó có 0 tầng. Bổ Nhào đẩy đúng 2.5 đv, rớt vực thì chết.
10. Mổ và Bổ Nhào cộng lại không quá 65% máu tối đa.
11. So sát thương mỗi giây của bắn thường và Ngắm Bắn ở cấp 9 với 3 món: chênh nhau không quá 15%. Lệch nhiều hơn thì chỉnh hệ số đổi tốc đánh 0.6 trước.

**Zafir**
1. 3s không đánh: tàng hình, hồi máu. Dính cháy: không tàng hình.
2. Tàng hình đủ 8s: hiện ra, đứng yên thêm 10s cũng không tàng hình lại. Đánh trúng tướng rồi rời 3s: được.
3. S3 từ tàng hình: choáng 0.6s, đòn thường trong 1.5s sau vẫn có Vồ Mồi. S3 lúc đang hiện hình: không choáng.
4. Vồ Mồi hai lần cách nhau 5s: chỉ được 1 Nanh. Chết: giữ nguyên Nanh.
5. Bước vào vùng tối, tàng hình, đánh, bước ra rồi vào lại: không tàng hình lần nữa.
6. S4 cấp 3, 300 SMVL, Con Mồi 3000 máu tối đa còn 750 *(25%)*, 0 giáp: (600 + 390) × 1.5 = 1485, chết. Con Mồi đầy máu: 990.
7. Con Mồi còn 17% máu tối đa sau cú cắn cấp 3: kết liễu. Còn 19%: không.
8. Con Mồi có Giáp Sinh Mệnh: kết liễu làm vỡ món đó, Con Mồi hóa kén như thường.
9. Choáng Zafir trong 0.4s báo: hủy cắn, hoàn nửa hồi.
10. AI: mỗi hiệp ít nhất 2 lần vào từ tàng hình; ít nhất 50% số lần S4 kết thúc bằng kết liễu hoặc hạ gục trong 3s sau đó.
11. Đấu 50 trận: hiệp trung bình không quá 45s. Dài hơn thì giảm hồi máu của Tan Vào Cát trước.
