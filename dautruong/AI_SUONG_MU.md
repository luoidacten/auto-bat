# AI SƯƠNG MÙ — THẤY, NHỚ, TRUY VẾT, PHỤC KÍCH

> Tài liệu ý tưởng, **không có code**. Sân, vật thể, luật sương mù: `BAN_DO_MOI.md`. Lúc đã giáp mặt: `AI_CHIEN_DAU.md`. Hai người phối hợp: `AI_VO_DAI.md`.
> File này quyết định **đi đâu, tìm ai, khi nào đánh, khi nào bỏ**. Nếu ba file nói khác nhau về việc tìm, đuổi, rút hay chọn việc lớn thì **theo file này**. Con số là khởi điểm, chưa đấu thử.

**Bảy câu cốt lõi**
1. Chỉ dùng thứ mình **thấy** hoặc **suy ra được**. Địch trong tầm nhìn thì đọc được máu, mana; khuất thì chỉ còn số lần cuối. Không bao giờ đọc hồi chiêu, hay chỗ đứng khi khuất.
2. Mất dấu thì **đoán chỗ nó sẽ tới**, không chạy tới chỗ nó đã đứng.
3. Không thò mặt vào bụi hay góc khuất khi chưa thử bằng thứ rẻ hơn.
4. Địch vừa phí chiêu quan trọng là **lúc đánh**. Mình vừa phí thì là lúc lùi.
5. Giành cây, đá, hoa **trước** khi cần tới.
6. Đuổi phải có hạn. Hết hạn là quay về lấy lợi trên sân.
7. Hai người cùng thấy, cùng vào, cùng ra.

## 1. Vòng suy nghĩ
| Bước | Nhịp | Làm gì |
|---|---|---|
| **A. Nhìn** | 0,1 giây | Ghi mọi thứ đang trong tầm nhìn của phe mình |
| **B. Nhớ** | 0,1 giây | Cập nhật hồ sơ địch *(mục 2)* và bản đồ nghi ngờ *(mục 3)* |
| **C. Trạng thái** | 0,25 giây | Đang ở trạng thái nào *(mục 4)* |
| **D. Việc lớn** | 0,5 giây | Chấm điểm, chọn một việc *(mục 6)* |
| **E. Tay** | 0,1 giây | Đi, đánh, bấm chiêu. Đang giáp mặt thì dùng sáu tầng của `AI_CHIEN_DAU.md` |

- **Sống còn luôn đi trước:** sắp chết, sắp rớt, đứng trong vùng báo thì né ngay, không đợi nhịp.
- Đổi việc lớn chỉ khi việc mới hơn **15 điểm**, hoặc việc cũ không làm được nữa. Giữ một việc ít nhất 1 giây.

## 2. Hồ sơ từng địch
| Ghi | Lấy từ đâu |
|---|---|
| Chỗ, hướng chạy, tốc chạy lần cuối, thấy lúc nào | Mắt mình và đồng đội |
| **Máu đoán** | Đang thấy: **đúng bằng thanh máu**. Khuất: thanh biến mất, máy dùng số nó **nhớ** từ lần thấy cuối, **cộng 1% mỗi giây** vì nó có thể đang hồi; nghi nó vừa ăn Cây Sự Sống thì cộng thêm 12%. Thấy lại thì lấy số thật |
| **Chiêu đã dùng** | Thấy dùng là bấm giờ, sai số ±10%. Khuất gần Cây Sức Mạnh đã chín: coi như chiêu về **sớm hơn 40%** |
| **Phép và món đã dùng** | Như trên |
| **Quả vàng, Hồi Sinh** | Thấy ăn, hoặc cây trụi mà mình không ăn |
| **Thói quen** *(giữ qua các hiệp)* | Lúc bị dồn hay chạy hướng nào; hay nấp bụi nào; đầu hiệp đi đâu; ba lần gần nhất dùng chiêu thoát lúc nào |

Hiệp mới: xóa chỗ đứng và máu, **giữ thói quen**.

## 3. Truy vết: bản đồ nghi ngờ
Chia sân thành ô 1 đv. Mỗi địch khuất mắt có một bản đồ riêng, mỗi ô là **khả năng nó đang ở đó**, cộng lại bằng 100%.

1. **Vừa mất dấu:** 100% ở chỗ thấy cuối.
2. **Mỗi 0,25 giây lan ra** các ô kề đi được, không vượt tốc chạy của nó. Tường, hố chặn lan. Biết nó có chiêu lướt đã hồi thì cho thêm một vệt dài bằng quãng lướt.
3. **Lan lệch, không lan đều.** Nhân thêm:

| Hướng | Nhân |
|---|---|
| Đúng hướng nó đang chạy | ×2 |
| Khuất sau tường, vào bụi *(khi máu đoán dưới 40% hoặc bị đuổi)* | ×2,5 |
| Cây Sự Sống đang chín *(khi nó thấp máu)*, Cây Sức Mạnh *(khi nó vừa xả chiêu)* | ×2 |
| Hoa Sinh Mệnh, từ giây 25 | ×2 |
| Bụi, lối nó đã đi ở các hiệp trước | ×1,5 |
| Ra gần phe mình khi nó đang yếu | ×0,3 |

4. **Ô nào mình đang nhìn mà trống thì về 0**, phần đó chia cho các ô còn lại. Bụi chỉ về 0 khi vào cùng bụi, tới gần 2,2 đv hoặc Đá Tỏa Sáng soi.
5. **Dấu vết đẩy khả năng dồn về một chỗ:**

| Dấu vết | Suy ra |
|---|---|
| Đạn, chiêu bay ra từ sương | Nó ở trên đường ngược lại của đạn, trong tầm chiêu đó |
| Cây trụi, quả bị nhặt, đá sáng màu địch | Vừa có mặt trong 2 đv, đúng lúc đổi |
| Thùng nổ, tường nứt sập, gương xoay, cần gạt, băng đảo chiều | Vừa đứng gần đó. Gương và tường nứt thì trong tầm đánh của nó |
| Hoa Nuốt ngoạm, mảng mây rung | Đang ở đúng chỗ đó |
| Lộ 1 giây | Đặt lại 100% tại chỗ đó |
| Hết 12 giây không dấu vết | Bớt tin: trộn 30% đều khắp sân |

Máy **chỉ được suy từ dấu vết mà người chơi cũng thấy** trên màn hình. Vật thể đổi trạng thái ở ngoài tầm nhìn thì tới lúc nhìn lại mới biết.

**Đi tìm ở đâu:** chấm mỗi vùng 3 × 3 ô = khả năng trong vùng × 100 − quãng đường × 2 − nguy hiểm khi tới × 1. Đi tới vùng cao nhất, tới nơi trống thì chấm lại. Địch **còn chạy** thì nhắm chỗ nó sẽ tới sau 1 giây, đi **đường cắt đầu**, không bám đuôi.

## 4. Sáu trạng thái
| Trạng thái | Vào khi | Làm gì | Ra khi |
|---|---|---|---|
| 🔍 **Dò** | Không thấy ai, vùng nghi rộng trên 6 đv | Đi theo đường có chỗ nấp, ghé Đá, Cây trên đường | Thấy địch, hoặc vùng nghi dưới 6 đv |
| 👣 **Truy** | Vừa mất dấu, hoặc vùng nghi dưới 6 đv | Cắt đầu, soi bụi *(mục 5)*, dồn về góc | Thấy lại; hết hạn đuổi |
| ⚔ **Đánh** | Thấy địch và thế không thua quá 20% | `AI_CHIEN_DAU.md` | Khuất mắt; thế xấu |
| 🌫 **Rình** | Không bị thấy, địch sắp đi qua, chuỗi chính đã sẵn | Đứng yên trong bụi, sau góc tường, không đánh cây | Địch vào tầm; quá 5 giây; bị soi |
| 🏃 **Rút** | Máu đoán hai bên và chiêu còn lại cho thấy thua quá 20% | **Cắt tầm nhìn trước**, rồi mới hồi | Về lại thế cân; hoặc bị dồn hết đường thì Đánh |
| 🌳 **Lấy lợi** | Việc lớn đang chọn là cây, đá, hoa, cần gạt | Đi lấy, vẫn nhìn quanh | Xong; bị quấy |

**So thế:** thời gian mình cần để giết nó, chia cho thời gian nó cần để giết mình, **tính cả chiêu đã hồi**. Dùng máu đoán.

### 4.1. Đuổi
- **Đuổi tiếp nếu** ít nhất hai điều đúng: nó thấp máu dưới 40% · mình nhanh hơn hoặc còn chiêu lướt · nó đã hết chiêu thoát · phía trước là góc, vực, tường.
- **Bỏ đuổi khi:** 3 giây không gần thêm · nó chạy vào chỗ có thùng nổ, máy dập, Hoa Nuốt mà mình phải đi qua · mình tụt dưới 30% · nó dẫn về phía đồng đội nó mà bạn mình cách trên 7 đv.
- **Dồn:** không chạy thẳng sau lưng. Chạy lệch về phía **lối thoát** của nó để nó chỉ còn hướng ra góc hoặc mép.
- Nó rẽ khuất góc tường: **vòng rộng cách góc 2 đv**, không ôm sát góc.
- Giữ một chiêu đẩy, trói hoặc chậm cho lúc nó hết chiêu thoát, đừng ném ngay lúc bắt đầu đuổi.

### 4.2. Chạy trốn
Chạy tới chỗ che mắt gần nhất → vừa khuất thì **đổi hướng một lần** → tới bụi thứ hai, Cây Sự Sống hoặc cổng dịch chuyển. Không nấp ở bụi đầu tiên nếu địch thấy mình chạy về đó. Hiệp trước đã trốn chỗ nào thì hiệp này chọn chỗ khác.

### 4.3. Rình
- Chỉ rình trên **đường địch sẽ đi**: giữa chỗ thấy cuối và món nó đang cần.
- Chuỗi mở bằng chiêu **khó né nhất** hoặc khống chế. Địch đi qua một nửa người rồi mới đánh, để nó không lùi được.
- Chưa đủ chiêu thì không rình. Nếu địch bắn mò trúng bụi thì vào luôn hoặc rời ngay, không đứng chịu.

## 5. Soi bụi và góc khuất
**Chỗ khuất** là mọi bụi, góc tường, sau cột hay cây mà mình không nhìn thấy bên trong. Lúc tải sân, máy lập sẵn danh sách chỗ khuất, mỗi chỗ ghi: tâm, các **lối ra vào**, và chỗ đứng nào bên ngoài nhìn vào được.

### 5.1. Khi nào phải soi
Mỗi 0,25 giây, xem các chỗ khuất **trong 4 đv quanh đường mình sắp đi** trong 1,5 giây tới.

| Khả năng địch ở đó | Địch còn chuỗi chính | Địch vừa phí chiêu |
|---|---|---|
| Dưới 10% | Đi bình thường | Đi bình thường |
| 10–25% | **Đi lệch ra**, cách mép trên 2,5 đv | Đi bình thường |
| Trên 25% | **Phải soi** | Soi nhanh hoặc đi lệch |
| Trên 60% | Coi như **địch đang ở đó**: đánh trước vào chỗ đó, hoặc không đi qua | Vào bắt |

Máu mình dưới 40% thì hạ mọi mốc xuống một nửa. **Luôn soi**, dù khả năng thấp: trước khi ăn Hoa, trước khi cứu người ngã, trước khi đứng yên bấm cần gạt.

### 5.2. Soi bụi bằng gì
Chọn cách rẻ nhất đang có:
1. **Đá Tỏa Sáng, Cây Vọng** gần đó.
2. **Vật triệu hồi**, chim, robot, linh đi vào.
3. **Bước chạm mép:** áp tới cách mép bụi **2,2 đv** để thấy, rồi lùi ngay 1 đv. Chỉ khi chiêu thoát sẵn và máu trên 50%.
4. **Chiêu hồi dưới 6 giây**, ném vào nửa bụi **xa mình hơn**, nơi người rình hay đứng. Không dùng chiêu cuối, chiêu thoát.
5. **Đòn thường vào chum lửa, thùng nổ** cạnh bụi.
6. Không có gì: **đi vòng**. Không có đường vòng thì đợi, không nhắm mắt đi vào.

- Soi **từ phía lối thoát của địch vào**, để nó chạy ra thì chạy về phía mình.
- Soi xong trống thì nhớ **3 giây**. Có người kịp chạy vào đó trong lúc mình quay đi thì phải tính lại.
- Hai bụi sát nhau: soi bụi **gần đường rút của mình** trước.

### 5.3. Góc khuất
- **Mở góc từng chút:** đi vòng cung cách góc **2–2,5 đv**, để tầm nhìn quét dần ra sau tường. Không bao giờ rẽ ôm sát góc.
- Trước khi rẽ: đã chọn sẵn một chiêu và hướng ngắm vào **chỗ khuất cuối cùng** còn lại sau góc.
- Đấu sĩ, sát thủ địch chưa thấy đâu: giữ khoảng cách tới góc bằng **quãng lướt của nó cộng 1 đv**.
- Đang đuổi mà địch khuất góc: vòng rộng, nhìn trước rồi mới tăng tốc. Nó vừa hết chiêu thì được ôm góc đuổi luôn.
- Không **dừng lại đánh** ở chỗ có hai góc khuất hai bên chưa soi.

### 5.4. Trúng phục kích thì làm gì
1. Trong 0,3 giây đầu: né hoặc dùng chiêu thoát **ngang**, không lùi thẳng.
2. Thua thế: chạy về phía chỗ **đã soi**, không chui vào bụi chưa soi.
3. Thế ngang hoặc hơn: đánh trả ngay, vì địch đã dùng chiêu mở.
4. Ghi vào thói quen: nó hay rình chỗ này. Hiệp sau chỗ đó nhân thêm 1,5.

### 5.5. Đừng soi quá đà
- Tối đa **2 giây** cho một chỗ, tối đa **3 chỗ** liên tiếp. Quá thì quay sang lấy cây, đá hoặc hoa để địch phải tự ra.
- Không ném quá **một chiêu** vào cùng một bụi trong 6 giây.
- Đang thấy đủ mọi địch thì **không soi gì cả**.

### 5.6. Võ Đài
Một người soi, người kia **đứng cách 3–4 đv, sẵn chiêu**, nhìn vào lối ra còn lại. Người trâu hoặc có chiêu thoát đi soi. Không cả hai cùng thò vào một bụi.

### 5.7. Riêng Đồng Cỏ Gvant
Có 13 bụi nên không soi hết. Đi theo **đường trống** giữa các bụi, giữ Đá và Cây Vọng, chờ hoa. Khả năng dồn vào một dãy bụi liền nhau trên 50% thì **đốt chum lửa** rồi đứng ở đầu kia đợi nó chạy ra. Tự mình nấp thì tránh bụi trong 4 đv quanh chum.

## 6. Chọn việc lớn
Bắt đầu bằng điểm gốc, cộng trừ, việc cao nhất thắng.

| Việc | Gốc | Cộng | Trừ |
|---|---|---|---|
| Phá địch ăn hoa | 90 | | −40 nếu tới không kịp |
| Đánh | 50 | +20 thế hơn 20% · +15 đủ chuỗi chính · +20 địch vừa phí chiêu thoát hoặc thủ | −30 địch đang bất tử · −15 mình còn dưới 2 chiêu |
| Truy | 45 | +25 máu đoán dưới 35% · +10 địch hết chiêu thoát | −20 mình dưới 40% · −8 mỗi giây sau giây thứ 3 |
| Hoa Sinh Mệnh | 40 | +30 không thấy địch từ 5 giây · +20 đang thua máu · +25 địch vừa gục hoặc đang bị khống chế từ 1,5 giây | −50 địch đang thấy mình |
| Dò | 35 | +5 mỗi giây không thấy ai | −20 máu dưới 40% |
| Cây Sự Sống | 30 | +25 máu hoặc mana dưới 50% · +10 còn quả vàng | −3 mỗi đv đường đi |
| Cây Sức Mạnh | 25 | +12 mỗi chiêu đang hồi trên 4 giây *(chiêu cuối +20)* · +10 máu dưới 60% | −3 mỗi đv đường đi · −25 địch trong 5 đv và mình đang yếu hơn |
| Đá Tỏa Sáng | 20 | +25 vùng nghi có bụi trong 8 đv quanh đá · +15 sắp ăn hoa | −3 mỗi đv đường đi |
| Rình | 20 | +25 địch sắp tới món nó cần · +15 đủ chuỗi chính | −30 mình đang bị thấy |
| Dùng bẫy trên sân | 20 | +50 địch đang hoặc sắp vào vùng trúng trong 1 giây | loại nếu mình cũng đứng trong vùng |
| Rút | 20 | +40 máu dưới 25% · +20 hết chiêu | −20 địch cũng dưới 25% |

**Mốc giờ:** giây 10–15 đi ngang cây gần mình · giây 25 biết chỗ hoa thì đánh Đá quanh đó · **giây 30 phải đứng trong 8 đv quanh hoa** · giây 45 hoa còn thì hoa là chỗ giao tranh chính · giây 55 rời góc sân.

- **Ăn hoa:** soi quanh trước. Thấy đường đạn tới hoặc địch vào tầm thì bỏ ngay, đánh trước rồi ăn sau. Đang hơn hẳn thì đừng ăn vội, **dùng hoa làm mồi**: rình cách hoa 4–5 đv.
- **Cây Sức Mạnh:** xả chiêu xong mới tới. Đang đánh gần cây thì chen đòn vào cây lúc địch bị choáng. Địch đang ăn: chen vào cướp lượt cuối. Bị đuổi: một đòn lấy tốc chạy rồi chạy tiếp.
- **Quả vàng:** cách dưới 8 đv và máu trên 40% thì lấy.
- **Món phải bấm:** mỗi sân khai báo bốn thông tin: vùng trúng, lúc trúng, ai kích, lợi gì. Máy đọc chung một cách. Riêng Học Viện: thử tính đường tia nếu xoay từng gương một nấc, có nấc trúng địch mà không trúng mình thì đánh gương đó.
- **Mép vực, hố:** cách 2,5 đv khi địch còn chiêu đẩy. Đồi Gió: 4 đv phía cuối gió.

## 7. Cách trao đổi đòn
- **Vào sau chiêu hụt:** địch hụt hoặc phí chiêu chính → tiến vào, đánh **1,5–2,5 giây**, rồi lùi trước khi chiêu đó về.
- **Không đổi đòn đều** khi mình thua về máu hoặc tầm. Đánh lúc nó bận: đang ăn cây, đang né laser, đang vướng tường.
- **Dụ chiêu:** bước vào mép tầm chiêu chính của địch rồi lùi. Tối đa 2 lần liên tiếp, bị đọc bài thì thôi.
- **Ngắm:** địch chạy thẳng thì ngắm trước mặt. Địch đang né qua lại thì chờ nó ra đòn, bị chậm hoặc bị chặn một phía mới bắn chiêu lớn.
- **Địch vừa khuất:** được bắn một chiêu mò nếu vùng nghi dưới 3 đv và chiêu đó đủ giết hoặc hồi dưới 8 giây. Chiêu cuối chỉ bắn mò khi máu đoán đủ giết **và** một ô nắm từ 60%.
- **Địch còn sống nhờ Hồi Sinh:** giết lần một bằng đòn nhỏ, giữ chiêu mạnh và đứng sẵn chỗ nó đứng dậy.

### 7.1. Tám luật rút từ cách người giỏi chơi
| Luật | Máy làm thế nào | Nguồn |
|---|---|---|
| **Mục tiêu gần nhất mà an toàn** | Đánh kẻ gần nhất đánh được mà không phải bước vào tầm khống chế của địch. Chỉ đổi khi mục tiêu mới **an toàn bằng hoặc hơn**. "Nó thấp máu" không đủ lý do để đi xuyên qua kẻ khác | A |
| **Tạo chỗ trống** | Mỗi giây so: phe mình đang đánh được ai, phe nó đang đánh được ai. Lợi thì **giữ nguyên thế**, không làm gì thêm. Địch lao vào một mình thì cả hai đánh kẻ đó, không ai nhảy sang phía bạn nó | B |
| **Hỏi hai câu trước chiêu lớn** | Bạn mình làm được gì sau chiêu này? Địch làm được gì? Bạn không nối được trong 1 giây thì chưa tung khống chế lớn, dù trúng cả hai | B |
| **Giết kẻ che chắn cũng được** | Không với tới người gây sát thương thì giết người bảo vệ. Còn lại một mình thì nó phải lùi | B |
| **Oẳn tù tì ba kiểu đội** | *Lao vào* thắng *cấu rỉa*; *cấu rỉa* thắng *giữ thế*; *giữ thế* thắng *lao vào*. Tính lúc bắt đầu vòng, cộng 20 điểm cho chiến thuật đúng kèo trong sáu chiến thuật đội | B |
| **Đánh, lùi, hồi, đánh lại** | Không đủ sức giết trong một lần thì chia nhiều lần: đổi đòn → lùi về cây → vào lại. Được dùng **chiêu cuối sớm để giành Cây Sức Mạnh** nếu chắc chiếm được cả ba lượt | C |
| **Giữ đất, không ham đuổi** | Đang hơn thì giữ vùng giữa sân, chỗ cây và hoa, nơi vòng lửa sẽ khép về. Đuổi ra rìa chỉ khi chắc giết | C |
| **Đếm chiêu lướt** | Đếm đủ số lần lướt của từng tướng. Hết lượt cuối thì vào ngay, trong 1 giây | D |

**Ba chặng của một giao tranh** *(A)*: *chuẩn bị* (tới chỗ trước, soi trước, đủ chiêu) → *3 giây đầu* (mất chiêu quan trọng hay mất người là quyết định đi tiếp hay rút) → *dọn dẹp* (thắng xong thì lấy hoa, cây, cứu người, **không đuổi theo quán tính**).

**Cách thắng của đội** *(A)*: đầu vòng chọn đúng một câu và ghi lên bảng chung: "giữ người bắn sống", "giết nhanh một người", "rỉa rồi vào", "sống lâu hơn, để vòng lửa làm việc". Mỗi 5 giây kiểm: việc đang làm có phục vụ câu đó không.

Nguồn: **A** BoostRoom, *Teamfighting Basics* · **B** Skill Capped, *How to Teamfight in League of Legends* · **C** Skill Capped, *Guide to League's Arena Mode* · **D** STRONGZ TV, *Bush Checking + Picking Off* (Liên Quân), gồm cả cách soi bụi từ phía lối thoát ở mục 5. Con số trong cột "Máy làm thế nào" là đặt thêm cho game này, không phải của nguồn.

## 8. Hai người trong Võ Đài
Mọi luật chia vai, Vào, Rút, Cứu ở `AI_VO_DAI.md` giữ nguyên. Thêm phần sương mù:

| Việc | Luật |
|---|---|
| **Chung bản đồ nghi ngờ** | Hai máy dùng một bản. Người này soi ô nào thì người kia khỏi soi |
| **Đi tìm** | Người trâu đi trước 3 đv, người gây sát thương đi sau, lệch bên. **Không tách quá 7 đv** khi chưa thấy đủ hai địch |
| **Thiếu một địch** | Chỉ thấy một địch: coi như kẻ kia **đang rình** ở ô khả năng cao nhất. Người Bảo kê đứng chắn phía đó, chưa ai xả chiêu thoát |
| **Bắt lẻ** | Hai địch cách nhau trên 6 đv hoặc một kẻ đang ăn cây: Vào ngay, giết trong 4 giây |
| **Búa và Đe** | Một người đuổi, người kia **chặn lối thoát**, không cùng chạy sau lưng |
| **Mồi và Rình** | Người trâu đứng chỗ sáng cạnh hoa hoặc cây, người kia rình cách 4–5 đv. Địch xả chiêu vào mồi thì vào |
| **Ăn hoa** | Người yếu máu hoặc người gây sát thương chính ăn, người kia quay **lưng về hoa**, giữ chiêu khống chế |
| **Chia cây** | Cây Sức Mạnh cho người có chiêu cuối đang hồi lâu hơn; Cây Sự Sống cho người ít máu hơn |
| **Nối khống chế** | Người sau bấm khi khống chế trước còn 0,2 giây |
| **Đuổi** | Chỉ một người đuổi quá 3 giây. Người kia lo kẻ còn lại hoặc lấy hoa |
| **Cứu người ngã** | Soi hoặc đánh Đá quanh vòng hồn trước. Không biết kẻ địch thứ hai ở đâu thì đợi tối đa 3 giây rồi mới vào |

**Lời báo** *(biểu tượng trên đầu và trên bản đồ nhỏ, người chơi cũng thấy)*: ❓ mất dấu ở đây · ❗ thấy ở đây · 🎯 đánh kẻ này · 🌫 tôi rình · 🏃 rút · 🌺 ăn hoa.

## 9. Kiểu người và độ khó
| | Dễ | Vừa | Khó |
|---|---|---|---|
| Đoán máu lúc khuất | Giữ nguyên số cuối | Cộng hồi mỗi giây | Cộng hồi, và cả quả cây nghi đã ăn |
| Giữ bản đồ nghi ngờ | 3 giây | 6 giây | 12 giây |
| Đọc dấu vết | Chỉ đạn | Đạn, cây, đá | Tất cả |
| Soi bụi, mở góc | Hay quên *(50%)* | 80% | 95% |
| Nhớ chỗ đã soi | 1 giây | 2 giây | 3 giây |
| Nhớ thói quen | Không | 1 hiệp | Cả trận |
| Phản xạ | 0,35 giây | 0,27 giây | 0,2 giây |

Quá thời gian giữ thì bản đồ trộn đều dần, không xóa một phát. Độ khó chỉ đổi **trí nhớ và phản xạ**, không cho thêm máu hay sát thương, không cho nhìn xuyên sương.

**Theo vai trò:** Sát Thủ +15 Rình, +10 Truy · Xạ Thủ, Pháp Sư +15 Đá Tỏa Sáng, không vào bụi trước · Đấu Sĩ +10 Hoa · Đỡ Đòn đi trước, soi bụi · Hỗ Trợ −20 Truy một mình.

## 10. Màn hình xem máy nghĩ gì *(chỉ khi làm và thử)*
Bật tắt được: bản đồ nghi ngờ tô nóng lạnh, trạng thái, ba việc điểm cao nhất kèm điểm, máu máy đang tin cạnh máu thật, đường định đi. **Làm phần này trước**, không có nó thì không biết máy ngu ở đâu.

## 11. Bài thử
1. **Không gian lận:** dời địch đang khuất sang góc khác mà không để dấu vết: máy vẫn đi tới chỗ cũ. Đi thẳng tới góc mới là hỏng.
2. Địch chạy sang phải rồi khuất tường: trong 1 giây máy đi **đường cắt đầu bên phải**, không tới chỗ mất dấu rồi mới tính.
3. Địch nấp trong bụi, khả năng trên 25%: máy soi hoặc đi vòng ít nhất 8/10 lần. Rẽ góc tường chưa soi: đường đi luôn cách góc từ 2 đv, ít nhất 8/10 lần. Trên Đồng Cỏ Gvant, 50 hiệp: không đứng soi quá 3 chỗ liền, bị phục kích ở bụi khả năng trên 25% dưới 20% số hiệp.
4. Một mũi tên bay ra từ sương: máy né, rồi quay về đúng hướng ngược đường bay trong 0,5 giây.
5. Địch thấp máu chạy: máy tìm quanh Cây Sự Sống và bụi trước, ít nhất 7/10 lần.
6. Đuổi 3 giây không gần thêm: bỏ, và chọn việc khác, không đứng khựng quá 0,5 giây.
7. Địch thoát cùng một hướng hai hiệp liền: hiệp ba máy Khó chặn hướng đó ít nhất 6/10 lần.
8. Giây 30: máy ở trong 8 đv quanh hoa ít nhất 80% số hiệp, trừ khi đang Đánh hoặc Rút.
9. Xả hết chiêu cạnh Cây Sức Mạnh chín, địch không ở gần: tới ăn trong 2 giây.
10. Võ Đài, chỉ thấy một địch: Người Bảo kê đứng về phía ô nghi của kẻ còn lại.
11. Võ Đài, địch chạy: một người đuổi, một người chặn đầu, ít nhất 7/10 lần.
12. Địch A lao vào một mình, địch B đứng xa: cả hai máy đánh A, không ai chạy qua A để tới B, ít nhất 8/10 lần.
13. Máy có khống chế lớn nhưng bạn cách trên 7 đv: không tung, trừ khi để tự cứu.
14. Địch dùng hết lượt lướt trong tầm nhìn: máy đủ chiêu vào trong 1 giây, ít nhất 7/10 lần.
15. Máy Khó thắng máy Vừa 60–70%, thắng máy Dễ trên 80%, cùng tướng.
16. Từ lúc bắt đầu tới lần chạm đầu tiên: trung bình dưới 12 giây trên mọi sân. Tổng thời gian không thấy nhau dưới 35% hiệp.

**Thứ tự làm:** 10 → 2 → 3 → 4 → 5 → 6 → 7 → 9 → 8. Xong mỗi mục chạy bài thử liên quan.
