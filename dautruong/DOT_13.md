# ĐỢT 13 — Cassia

> Tài liệu ý tưởng, **không có code**. File này có đủ: chỉ số, chiêu, luật chạy từng bước, nhánh, hoạt ảnh, ngoại hình, cách AI chơi, bài thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `200/300/400` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. "Hồi 7→5 · 40" là hồi chiêu giây và mana. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng. Khiên = giáp ảo.
> Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Rớt vực là chết ngay, không gì cứu được.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Cassia** | Đấu Sĩ PT | 1550 +170 | 54 +2.9 | 28 +3.8 | 31 +1.8 | 0.68 +2.5% | 3.45 | 2.2 | Bể Máu | `#b3122e` |

---

## 1. CASSIA — Ác Quỷ của Máu và Chiến Tranh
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
| S4 | Đổi hết máu thật và bể thành Máu Xám | — | Tiếng gầm trúng tướng hồi **8%**, vào máu thật |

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
**Mượn trước, trả sau.** Lúc hóa quỷ, toàn bộ **máu thật và Bể Máu** đổi thành **Máu Xám**, Morvath cho **mượn thêm 15/20/25% máu tối đa** Máu Xám nữa. Máu thật về 0. Sống bằng Máu Xám, và phải **đánh trúng để kiếm lại máu thật** trước khi Máu Xám cạn.

| | 🩸 Bể **đầy** | 💔 Bể **chưa đầy** |
|---|---|---|
| **5s đầu** | **Không nhận sát thương**, Máu Xám không giảm | Máu Xám không tự giảm, nhưng **sát thương trừ vào Máu Xám ngay** |
| **Sau 5s** | Dạng quỷ vẫn giữ. Máu Xám **tự giảm**: giây đầu 6% máu tối đa, mỗi giây sau thêm 2%. Sát thương cũng trừ vào Máu Xám | *(như bể đầy)* |
| **Hồi máu** | Mọi hồi máu trong dạng quỷ vào **máu thật**, không vào Máu Xám. Địch không chạm được phần này, tối đa **60% máu tối đa** | *(như bể đầy)* |
| **Máu Xám về 0** | **Có máu thật:** trở lại dạng người với đúng số máu đó. **Không có máu thật: chết** | *(như bể đầy)* |

**Dùng lại S4:** chỉ khi đã trở lại dạng người, tức là có máu thật, và hết hồi chiêu.

**Chung cho cả hai kiểu:**
- Hóa thân gầm lên: 280/420/560 +95% SMPT quanh 3.5 đv.
- +15/22/30% sát thương, +20/25/30% tốc chạy, tầm đánh 3 đv. S1–S3 **luôn ra bản Huyết, không mất máu, không tốn bể**, vẫn hồi máu khi trúng, hồi chiêu nhanh hơn 30%.
- Thanh máu: Máu Xám ở trên màu tro, máu thật kiếm được hiện đỏ ở lớp dưới.

### Luật chạy
1. **S1:** Cassia vẫn đi, đánh và dùng chiêu khác trong 1s chờ. Vùng quạt đi theo người; hướng khóa ở **0.3s cuối**. Cassia bị choáng hoặc hất tung lúc này: mất nhát quét. Mỗi địch dính tối đa 2 giọt, giọt thứ hai 40% sát thương.
2. Vì vậy combo chính là **bấm S1 rồi dùng S3 hoặc S2 để áp địch vào vùng quét** đúng lúc nó nổ.
3. **S2:** hồi chiêu tính từ lần bấm cuối, hoặc khi hết 3s chờ. Mỗi lần bấm trả giá và xét bản Huyết riêng. Mỗi lần bấm nạp bể một lần dù trúng mấy người.
4. **S3 chạm và giữ:** giữ quá 0.25s là vào thế ném, giữ tối đa 1.5s, đi chậm 40%. Thương dừng ở **địch đầu tiên**, cắm cạnh chân; trượt thì cắm cuối tầm, hoặc trước tường và mép vực.
5. **Bấm lại S3** không tốn giá, và là bản Huyết nếu lần ném là bản Huyết. **Không có thương trong tay:** Cassia đánh bằng vuốt máu, tầm 1.5, −15% sát thương; S2 không bấm được. S1 vẫn bấm được, nhưng nhát quét chỉ ra nếu thương **đã về tay lúc hết 1s**. Không bấm lại trong 3s thì thương bay về tay.
6. Lao tới thương: không thể cản phá, dừng ở mép vực. Hồi chiêu tính từ lúc thương về tay.
7. **P** không dùng được khi còn dưới 20% máu, nên không tự chết. Bể đầy thì phần dư mất, vẫn được thưởng. Máu mất không qua khiên, không kích phản đòn. Không dùng được trong dạng quỷ.
8. **S4 "đầy"** xét lúc bấm, bể từ 99% sức chứa trở lên. Lấy đà 0.5s không thể cản phá. Hồi chiêu đếm từ lúc **hết dạng**.
9. **Máu Xám** không hồi được, không tăng theo hút máu; chia nhịp giảm 0.25s cho mượt. Giáp ảo có trước đó chịu đòn trước Máu Xám. Đòn làm cạn Máu Xám bị dư sát thương thì **phần dư không lan** sang máu thật. Lúc trở lại dạng người: miễn sát thương 0.3s.
10. **Cạn Máu Xám mà không có máu thật** thì không hồi sinh, vì bể đã đổi hết thành Máu Xám. Trở lại dạng người thì bể bằng 0, nạp lại từ đầu; nội tại Không Cho Ngã vẫn còn nếu chưa dùng.
11. Trong dạng quỷ vẫn bị choáng, đẩy, kéo, kể cả 5s đầu của kiểu bể đầy. **Rớt vực vẫn chết ngay.** Kết liễu không tác dụng cho tới khi hết dạng.
12. **Giảm hồi máu** của địch chỉ tác động máu thật, không giảm lượng nạp bể. Mức −50% sau hồi sinh nhân riêng với giảm hồi máu của địch.
13. **Hồi sinh:** 1s được bóng quỷ ôm, không nhận sát thương, không làm gì được, không bị đẩy. Xóa hiệu ứng xấu. Đang chờ nhát quét S1 thì mất. Theo luật chung, một đòn chí tử chỉ kích một thứ cứu mạng, nội tại này trước trang bị.
14. Máu tối đa đổi giữa hiệp thì sức chứa đổi theo, giữ nguyên **số** máu đang có trong bể.
15. **Trả giá máu, theo thứ tự:** lúc đòn bắt đầu tung *(bị ngắt khi lấy đà thì không mất gì)* → bể có đủ giá "bể gánh" không? Đủ: trừ bể, ra bản Huyết. Không đủ: **không trừ lẻ bể**, trừ toàn bộ giá vào máu thật, ra bản thường.
16. Giá máu trừ thẳng vào máu, không qua khiên, không kích phản đòn, không tính là bị đánh. **Không bao giờ tự giết:** thiếu máu thì chỉ trừ tới còn 1% máu tối đa.
17. **Hồi khi trúng:** mỗi lần bấm chỉ hồi một lần, dù trúng mấy tướng. S1 hồi 5% ngay khi giọt máu **hoặc** nhát quét trúng, cái nào tới trước; nhát quét trúng thì cộng thêm 2%. Trúng lính, ảo ảnh, vật triệu hồi: không hồi.
18. **Tính lượng hồi:** % ghi ở bảng × (1 + thưởng Khế Ước) × giảm hồi máu của địch × mức sau hồi sinh → so với 110% máu thật đã mất của lần bấm đó → lấy số **lớn hơn**. Bể gánh thì máu thật mất là 0, nên không cần so.
19. Thưởng Khế Ước tính theo máu **sau khi đã trả giá**.
20. Trong dạng quỷ, thưởng Khế Ước tính theo **máu thật đang có**: mới hóa quỷ thì máu thật là 0 nên hồi mạnh nhất, +70%.

| Cấp | Nhánh 1 *(Khế Ước)* | Nhánh 2 *(Chiến Tranh)* | Nhánh 3 *(Morvath)* |
|---|---|---|---|
| **3** | **Máu Đặc:** đòn thường nạp 2.5% thay vì 1.5% | **Mưa Máu:** giọt máu S1 chậm 45% | **Vết Cắt Sâu:** P chuyển vào bể gấp 1.3 lần máu mất |
| **6** | **Uống Cạn:** lần ③ của S2 hồi thêm 4% máu tối đa mỗi tướng trúng | **Thương Dài:** S3 ném xa 10 đv, choáng 0.4s khi trúng | **Mùi Máu:** địch dưới 40% máu thì Cassia +15% tốc chạy về phía họ |
| **9** | **Yêu Thương Méo Mó:** hồi sinh thì chỉ bị giảm hồi máu 25% | **Tử Chiến:** quét S1 trúng kẻ đang bị khống chế +35% sát thương | **Quỷ Đói:** trong dạng quỷ, mỗi chiêu trúng tướng **mượn thêm 4% máu tối đa** Máu Xám |
| **12** | **Không Rời Nhau:** hồi sinh thì **không khóa P**, và còn bể sức chứa 30% | **Vũ Điệu Bất Tận:** S2 đủ ba lần trúng thì bấm được lần ④: quét tròn 3.5 đv, 90→210 +50% SMPT | **Chân Thân:** kiểu bể đầy không nhận sát thương 5→6.5s, thân to hơn 20%, S2 ③ rộng gấp rưỡi; đổi lại sau khi hết dạng bị chậm 25% 3s |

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
| Máu Xám giảm | — | Tro bay lên từ viền người, càng gần cạn càng trắng | Có máu thật: lớp quỷ nứt vỡ, Cassia quỳ một gối thở. Không có: cả người hóa tro |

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
- **S4 kiểu đầy:** khi địch trong 5 đv và Cassia dưới 60% máu, hoặc địch vừa tung chiêu cuối. 5s đầu lao vào đánh hết chiêu để gom máu thật.
- **S4 kiểu chưa đầy:** chỉ khi địch **trong tầm S1–S3 và không dễ chạy**, máu thật + bể trên 30% máu tối đa. Máu thật càng thấp thì càng lời, vì phần mượn thêm vẫn như nhau.
- **Trong dạng quỷ:** ưu tiên chiêu **chắc trúng** hơn chiêu đau. Máu thật kiếm được dưới 10% mà Máu Xám dưới 20%: bám người gần nhất, đánh mọi thứ để có máu thật. Đã có từ 40% máu thật: có thể lùi, chờ hết dạng.
- **Đã hồi sinh:** chơi như đấu sĩ thường, giữ S3 để rút.
- **Cấm:** P khi dưới 35% máu, trừ khi nó làm đầy bể; S4 khi đang đứng cách vực dưới 3 đv mà địch còn chiêu đẩy; S4 khi không có ai trong 6 đv để đánh; dùng S4 chỉ để đuổi.

**🤝 Võ Đài** — Vai Mở. Hóa quỷ rồi đứng chịu đòn thay bạn. Bạn hỗ trợ nên hồi cho Cassia lúc thấp máu, khi đó mọi hồi máu mạnh hơn tới 70%.
**👁 Gặp Cassia** — **Nhìn bình máu.** Sắp đầy thì lùi, đừng để ba nhát S2 trúng. **Né được chiêu là Cassia mất máu thật**, nên lướt và bước ngang đáng giá hơn đỡ đòn. Quạt đỏ trên sàn: có 1s để bước ra. Đánh sớm khi bể còn dưới 10%: lúc đó Cassia **không hồi sinh được**. Hóa quỷ thì **chạy, thả diều hoặc đẩy xuống vực**: không đánh trúng ai thì Cassia không có máu thật và tự chết khi Máu Xám cạn. Bình máu đầy lúc hóa quỷ: 5s đầu đừng phí chiêu. Chưa đầy: đánh được ngay. Sau hồi sinh: dồn hết, khi đó không còn đường lùi nào. Mang giảm hồi máu.

---

## 2. Bài thử
1. Bể 1%, bấm S1: bể vẫn 1%, máu thật mất 4%, ra bản thường. Bể 10%, bấm S1: bể còn 8%, máu thật không mất, ra bản Huyết.
2. Máu tối đa 3000, bể 0, đang bị giảm hồi máu 60%, đầy máu, S1 giọt trúng và nhát quét trượt: mất 120, hồi 132 *(mức sàn 110%, không phải 62)*. Trượt hết: mất 120, hồi 0.
3. Còn 2% máu, bể 0, bấm S1: còn 1% máu, không chết.
4. S4 bể đầy cấp 2, máu thật 40%, bể 100%: Máu Xám = 160% máu tối đa. 5s đầu bị đánh: không mất gì. Từ giây thứ 6 giảm 6%, 8%, 10%... Không trúng ai, không bị đánh: chết sau khoảng 15s.
5. S4 chưa đầy cấp 1, máu thật 30%, bể 0: Máu Xám 45%. Bị đánh 20% trong 5s đầu: còn 25%. Kiếm lại được 22% máu thật rồi Máu Xám cạn: về dạng người với 22%. Không kiếm được gì: chết. Đòn cuối dư 500 sát thương: không trừ vào 22% đó.
6. Chết khi bể 40%: hồi sinh với 40% máu tối đa; S4 và P khóa tới hết hiệp. Chết lần nữa: chết hẳn.
7. Chết khi bể 5%: chết hẳn. Bị đẩy xuống vực khi bể đầy hoặc khi đang hóa quỷ: chết hẳn.
8. Ném thương rồi bấm S2: bị từ chối. Bấm lại S3: lao tới, đẩy đúng 2 đv.
9. Cassia đang hóa quỷ trong Vương Quốc của Aurelion (`DOT_15.md`), máu 8%: chưa bị phán quyết. Hết dạng: bị phán quyết ngay, bể đã cạn nên không hồi sinh.
10. Đấu 50 trận với từng tướng trong 6 tướng mẫu, báo tỉ lệ thắng và thời gian trung bình mỗi hiệp.
