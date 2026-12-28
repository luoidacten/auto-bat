# AI VÕ ĐÀI — HAI NGƯỜI ĐÁNH NHƯ MỘT ĐỘI

> Tài liệu ý tưởng, **không có code**. Đọc sau `AI_CHIEN_DAU.md`: mọi luật cá nhân ở đó vẫn đúng, file này thêm phần **phối hợp**.
> Phối hợp trong sương mù *(chung mắt, bắt lẻ, mồi và rình, chặn đầu)*: `AI_SUONG_MU.md` mục 8. Địch khuất thì dùng số máu nhớ từ lần thấy cuối.
> Dùng cho Võ Đài 2v2 (`THIET_KE_TONG.md` mục 9). Mọi con số là khởi điểm, chưa đấu thử.
> **Nguồn ý tưởng:** nguyên tắc giao tranh quen thuộc của game MOBA (bảo kê, mở giao tranh, dồn mục tiêu, nối khống chế, dụ hồi sinh), điều chỉnh cho sân có tường, vực và chỉ có 2 người mỗi bên.

**Năm câu cốt lõi**
1. **Cùng vào, cùng ra.** Một người lao vào mà người kia đứng nhìn là thua.
2. **Cùng đánh một người.** Địch còn 1 người thì sát thương địch mất một nửa.
3. **Người gây sát thương còn sống là đội còn thắng.** Cứu bạn thường lời hơn đánh thêm một đòn.
4. **Khống chế nối đuôi, không chồng lên nhau.**
5. **Đừng để chết cả hai vì cứu một.**

---

## 1. Bảng chung của đội
Hai AI cùng đội dùng chung một bảng, cập nhật mỗi 0.2s. Được biết hồi chiêu, mana, trang bị **của nhau**; vẫn không được đọc của địch.

| Dòng | Ghi gì |
|---|---|
| **Mục tiêu chung** | Cả đội đang đánh ai (mục 4) |
| **Thế** | Chờ / Vào / Giữ / Rút / Cứu |
| **Ai làm gì** | Vai Mở, vai Sát thương, vai Bảo kê (mục 2) |
| **Đặt chỗ khống chế** | "Tôi choáng ở giây 0, bạn nối ở giây 0.6" |
| **Đặt chỗ kết liễu** | Ai lo cú cuối, để không cùng ném chiêu cuối vào kẻ sắp chết |
| **Kêu cứu** | Ai đang nguy, mức mấy (mục 5) |
| **Chiêu địch đã dùng** | Gộp những gì cả hai cùng nhìn thấy |

Mỗi khi AI đổi **Thế**, trên đầu tướng hiện biểu tượng nhỏ (⚔ 🛡 🏃 💚) để người xem hiểu hai tướng đang bàn gì.

### Thứ tự suy nghĩ trong Võ Đài
Chèn thêm hai tầng vào bảng ở mục 1 của `AI_CHIEN_DAU.md`:

| Tầng | |
|---|---|
| 1. Sống còn | Giống Solo |
| *Mệnh lệnh của người chơi* | Giống Solo |
| 2. Luật cấm | Giống Solo |
| **2b. Cứu đồng đội** | Có kêu cứu mức 2–3 và tôi cứu được không? |
| 3. Kết liễu | Giống Solo, nhưng xem đã có ai đặt chỗ chưa |
| **3b. Việc của đội** | Thế và chiến thuật đang chọn bảo tôi làm gì? |
| 4–6 | Cơ hội, chuỗi chiêu, cự ly |

**Ngoại lệ:** kết liễu chắc chắn trong 0.5s được đứng trước Cứu, vì giết kẻ đang đánh bạn mình cũng là cứu.

---

## 2. Chia vai trong cặp
Đầu mỗi vòng, đội tự chia **ba việc** cho hai người. Một người có thể ôm hai việc.

| Vai trò tướng | Hợp nhất | Việc thứ hai |
|---|---|---|
| Xạ Thủ VL, PT | Sát thương | — |
| Pháp Sư Dồn Dame | Sát thương | Nối khống chế |
| Pháp Sư Cấu Rỉa | Sát thương từ xa | Chia sân |
| Sát Thủ VL, PT | Mở từ sau lưng | Sát thương |
| Đấu Sĩ VL, PT | Mở, hoặc Bảo kê | Sát thương |
| SP Tank | Mở **và** Bảo kê | — |
| SP Buff | Bảo kê | Nối khống chế |

- **Người Mở** quyết định lúc vào. **Người Sát thương** đứng sau, vào chậm hơn 0.3–0.8s. **Người Bảo kê** luôn giữ lại **một** chiêu khống chế hoặc đẩy để gỡ địch khỏi bạn.
- Cặp **không có người Mở** (hai xạ thủ, xạ thủ và pháp sư): dùng *Rỉa Rồi Vào* hoặc *Dụ Rồi Phạt*.
- Cặp **không có người Bảo kê** (hai sát thủ, sát thủ và đấu sĩ): dùng *Dồn Một*, giết nhanh trước khi cần cứu.
- **Đổi vai giữa trận:** người Bảo kê hết chiêu thì báo "hết bảo kê", người Sát thương lùi thêm 1.5 đv cho tới khi chiêu hồi.

### Đứng ở đâu
- Hai đồng đội cách nhau **3–6 đv**: đủ gần để cứu, đủ xa để không cùng ăn một chiêu diện rộng.
- Địch có chiêu vùng lớn (Lyra, Dr. Caelus, July, Tesla…): giãn ra 5–6 đv. Địch có sát thủ: co lại 2.5–3.5 đv.
- Người Bảo kê đứng **giữa bạn mình và địch nguy hiểm nhất**, lệch một bên để không chắn đường đạn của bạn.
- Không đứng thẳng hàng với bạn trước địch có chiêu xuyên (Sniper, Harika, Rannata).
- Sàn vực: người yếu hơn luôn đứng **phía trong**.

---

## 3. Sáu chiến thuật đội *(chọn trước mỗi vòng, hoặc để AI tự chọn)*

| Chiến thuật | AI làm gì | Hợp với | Bị khắc bởi |
|---|---|---|---|
| 🎯 **Dồn Một** | Cả hai xả vào mục tiêu chung, bỏ mặc người kia 3–4s. Giết không được trong 4s thì cùng rút | Hai Sát Thủ, Sát Thủ + Đấu Sĩ, Pháp Sư Dồn | Bảo Kê, khiên, hồi sinh |
| 🛡 **Bảo Kê** | Đánh **kẻ gần nhất**, không đuổi. Người Sát thương bắn liên tục, người kia gỡ mọi kẻ áp sát | Xạ Thủ + SP Tank hoặc SP Buff | Rỉa Rồi Vào |
| 🪤 **Kẹp Hai Phía** | Tản ra hai bên mục tiêu, góc trên 90°, rồi cùng vào. Địch né người này là quay lưng cho người kia | Hai tướng cơ động, tướng đánh sau lưng, tướng đẩy | Địch dồn một người trước khi kẹp xong |
| 🏹 **Rỉa Rồi Vào** | Giữ tối đa tầm. Khi mục tiêu dưới 55% máu hoặc địch mất chiêu thoát thì chuyển sang Dồn Một | Pháp Sư Cấu Rỉa, hai người đánh xa | Kẹp Hai Phía, sát thủ |
| ✂ **Chia Cắt** | Một người giữ chân kẻ **khó giết** bằng khống chế, tường, khiêu khích; người kia đánh tay đôi với kẻ yếu | SP Tank, tướng dựng tường, tướng trận địa | Địch cơ động cao |
| 🎣 **Dụ Rồi Phạt** | Người trâu hơn giả vờ hớ: đứng lệch, lùi chậm. Địch xả chiêu vào đó thì người kia vào | SP Tank, tướng phản đòn, Regina, tướng có món giữ mạng | Địch kiên nhẫn, Rỉa Rồi Vào |

**AI tự chọn:** chấm điểm theo vai trò hai bên. **Thua một vòng với chiến thuật nào thì trừ điểm nó** khi gặp lại đúng đội đó.
**Đổi giữa vòng:** chỉ khi có người gục, mục tiêu chung đổi, hoặc bạn ra lệnh. Tối thiểu 4s mới đổi một lần để không lúng túng.

### Khi nào "Vào"
Đội bấm Vào khi đủ **3 trong 5**:
- Người Mở có chiêu mở, và mục tiêu trong tầm.
- Người Sát thương cách không quá 6 đv, có ít nhất 2 chiêu sẵn.
- Địch vừa dùng chiêu thoát, chiêu thủ hoặc chiêu cuối.
- Một địch đang lẻ, cách bạn nó trên 6 đv.
- Tổng máu đội mình hơn đội địch từ 15%.

Người Mở **không được lao vào một mình**: bạn cách trên 7 đv, đang bị khống chế hoặc hết mana thì chờ.

### Khi nào "Rút"
- Dồn 4s mà mục tiêu còn trên 50% máu và chiêu đội đã hết.
- Người Sát thương dưới 30% máu và chưa có chiêu cứu.
- Địch bật bất tử, Bất Diệt, hoặc cường hóa có giờ hạn.

Rút là **cùng rút**: người trâu đi sau, giữ một chiêu làm chậm cho kẻ đuổi đầu tiên.

---

## 4. Chọn mục tiêu chung
Mỗi 0.5s chấm điểm từng địch, ai cao hơn là mục tiêu.

| Yếu tố | Điểm |
|---|---|
| Đủ sát thương hai người để giết trong 2s | +40 |
| Đang bị khống chế | +20 |
| Vừa hết chiêu thoát | +15 |
| Cả hai chúng ta đều với tới | +15 |
| Đứng gần tường hoặc vực, và đội mình có chiêu đẩy sẵn | +15 |
| Là người gây sát thương chính của địch | +10 |
| Đang đánh bạn tôi | +10 |
| Đang cứu người ngã | +20 |
| Mỗi 10% máu đã mất | +3 |
| Đang có khiên lớn hoặc giảm sát thương | −20 |
| Đang bất tử, hóa vàng, hóa kén, trong bụng Gorm | **loại** |
| Là kẻ gần nhất mà đánh được an toàn | +20 |
| Muốn tới phải đi xuyên qua người kia | −25 |

- Mục tiêu mới phải **hơn 15 điểm** mới đổi, để hai người không đổi qua đổi lại.
- Xạ thủ không cố với tới người phía sau: **bắn kẻ gần nhất an toàn** vẫn tốt hơn là đi vào giữa địch.
- Hai người chỉ được tách mục tiêu khi đang *Chia Cắt*, hoặc khi mỗi người tự đủ sát thương giết một địch.

---

## 5. Cứu nhau

### Mức kêu cứu
| Mức | Khi | Bạn mình làm |
|---|---|---|
| 🟡 **1. Để ý** | Dưới 50% máu, hoặc có 1 địch áp sát người đánh xa | Bước lại gần còn 4 đv, sẵn chiêu gỡ |
| 🟠 **2. Cứu** | Dưới 35%, bị cả hai địch đánh, hoặc dính khống chế trên 0.8s | Dùng chiêu gỡ hoặc khiên **ngay** |
| 🔴 **3. Cứu bằng mọi giá** | Địch đủ sát thương giết trong 1.5s, hoặc sắp bị đẩy xuống vực | Dùng cả chiêu cuối, phép bổ trợ, trang bị |

### Cứu bằng gì, theo thứ tự
1. **Chặn nguồn:** choáng, đẩy, khiêu khích kẻ đang đánh. Đẩy địch **ra xa bạn**, không đẩy theo hướng bạn đang chạy.
2. **Che đường đạn:** tướng có khiên trước mặt hoặc tường đứng vào giữa.
3. **Khiên, giảm sát thương:** bấm **trước** khi đòn lớn chạm.
4. **Hồi máu:** chỉ khi địch chưa đủ sát thương giết xuyên qua lượng hồi.
5. **Kéo bạn đi:** Olivia S1, Tù Và Dẫn Lối, hoặc làm chậm kẻ đuổi.
6. **Phản công:** đánh người gây sát thương của địch để nó phải quay về.

**Phép và trang bị dành cho bạn:** Kiệt Sức lên kẻ đang xả vào bạn · Lời Nguyện, Thành Lũy khi cả hai trong 5 đv · Sóng Xung Lực đẩy kẻ bám · Găng Từ Trường kéo kẻ đang đuổi bạn về phía mình.

### Người được cứu phải làm gì
- Chạy **về phía** người Bảo kê, không chạy ra góc.
- Chạy vòng qua bạn để kẻ đuổi phải đi ngang tầm khống chế.
- Vẫn bắn khi đang lùi nếu không làm chậm bước chân.

### Khi nào KHÔNG cứu
- Bạn chắc chắn chết trước khi chiêu tới: dồn sức **giết đổi** một địch, rồi mới tính cứu dậy.
- Cứu xong thì chính mình đứng cách mép dưới 2 đv, trong khi địch còn chiêu đẩy.
- Mình dưới 25% máu và không có chiêu tầm xa để cứu.
- Bạn còn món giữ mạng 🌿 🩸 hoặc bất tử: để món đó làm việc, giữ chiêu cho giây sau.

---

## 6. Người ngã và vòng hồn

**Luật vòng hồn:** ngã xuống để lại vòng hồn 10s, bán kính 1.5 đv. Đồng đội đứng trong đủ 3s thì cứu dậy với 30% máu, mỗi tướng 1 lần mỗi vòng. Thêm hai luật:
- Tiến độ **tạm dừng** khi người cứu bị choáng, và **tụt dần** khi bị đẩy ra khỏi vòng.
- Địch đứng trong vòng thì tiến độ **dừng hẳn**.

| Tình huống | AI làm |
|---|---|
| Bạn ngã, địch cả hai còn khỏe | Kéo địch ra xa vòng hồn 4–5s, rồi vòng lại. Đừng đứng ngay vào vòng |
| Bạn ngã, địch chỉ còn 1 | Đẩy hoặc choáng địch ra xa trên 5 đv, đứng vào vòng ngay |
| Có khiên, tàng hình, tường, khói | Dùng **trong lúc đứng vòng** |
| Vòng hồn còn dưới 3.5s | Bỏ, tập trung sống |
| Tôi dưới 25% máu, địch với tới được | Bỏ, trừ khi không cứu thì chắc chắn thua |
| Vừa được cứu dậy | Lùi ra sau bạn, không đánh trước khi đứng cách địch 5 đv |

**Chặn địch cứu nhau:**
- Để dành **một** chiêu đẩy hoặc choáng, dùng khi tiến độ của địch đã qua **nửa** (khoảng 1.5–2s).
- Đặt vùng, bẫy, ụ súng lên vòng hồn. Tầm xa: đứng ngoài bắn kẻ đang cứu, vì lúc đó nó gần như đứng yên.
- Hạ được một người thì đừng cả hai cùng đuổi người còn lại: **một người canh vòng**, một người ép.

**Dụ bằng vòng hồn:** địch cố vào chặn cứu thì hay hớ. Đội có chiêu mạnh sẵn: đứng vòng 1s làm mồi, địch lao vào thì bước ra và phạt.

---

## 7. Nối chiêu hai người

### Khống chế
- Người thứ hai tung chiêu sao cho **chạm lúc khống chế trước còn 0.1–0.2s**, có trừ thời gian bay của chiêu.
- Chiêu khó trúng dùng **sau** chiêu chắc trúng.
- Khống chế **lâu nhất** dành cho lúc chiêu lớn nhất của bạn sắp nổ.
- Còn chiêu thoát thì ép địch dùng bằng chiêu nhỏ trước, rồi mới bắt đầu chuỗi.
- **Luật chống khóa cứng** *(chỉ Võ Đài)*: một người bị choáng, trói, ngủ, hất tung cộng lại **3s** trong 5s thì 2s kế miễn những thứ đó. Làm chậm và đẩy vẫn có tác dụng.

### Đẩy
- **Đẩy về phía bạn mình** khi bạn sẵn chiêu nối; đẩy ra tường, ra vực khi mục tiêu đang gần mép.
- **Không** đẩy địch ra khỏi vùng, sân khấu, pháp trận mà bạn mình vừa đặt.
- Hai chiêu đẩy: nhớ luật Trụ Vững, cú thứ hai trong 2s chỉ còn nửa quãng. Dùng cú **xa** trước nếu muốn rớt đài.
- Địch dưới 20% máu và sắp chết thì đừng đẩy ra khỏi tầm bạn.

### Bộ nối mẫu
| Loại | Người 1 | Người 2 |
|---|---|---|
| **Giữ rồi nổ** | Olivia S1 trói, Theron S2 ghim tường | Raven Bắn Tỉa, Dr. Caelus, Bạch Diệp |
| **Kéo rồi chém** | Percy S2 móc rồi **đạp về phía bạn**, Gorm S3 phun về phía bạn | Harika S1, Clint, Kurena |
| **Gom rồi đẩy** | Regina S3 khiêu khích trong 3 đv | July S4, Rannata S4, Batter S4 |
| **Tăng lực rồi xả** | Lan T T S lên bạn, hoặc S S T cạnh bạn | Bạn tung chuỗi chính trong 4s có Trợ Lực |
| **Giảm giáp rồi bắn** | Raven Oca Chiến Đấu, Helsa S2, Gorm S1 | Mọi Xạ Thủ và Sát Thủ |
| **Chắn rồi rỉa** | Sniper S2 dựng tường, Kurena S3 rào xích | Ignatius, Tesla, Aurum |
| **Khóa miệng rồi vào** | Dahlia đủ 5 tầng độc | Vesper, Koda, Rinne |

**Riêng Gorm:** địch trong bụng không nhận sát thương, nên bạn của Gorm **ngừng xả**, đứng sẵn ở **điểm địch sẽ rơi xuống** theo mũi tên hướng phun.

---

## 8. Lệnh đội
Bạn mang **4 lệnh** vào Võ Đài: ít nhất 2 lệnh đội, còn lại lấy từ bảng lệnh cá nhân. Mỗi vòng **5 lượt**, cách nhau 5s.

| Lệnh | Tác dụng |
|---|---|
| 🎯 **Đánh nó!** | Chạm vào một địch: thành mục tiêu chung 5s, bất kể điểm |
| ⚔ **Cùng vào!** | Người Mở vào ngay nếu có chiêu; người kia vào sau 0.3–0.8s. 4s không né chiêu nhỏ |
| 🏃 **Cùng rút!** | Cả hai lùi về phía nhau 3s, người trâu đi sau |
| 🛡 **Bảo vệ!** | Chạm vào một tướng mình: người kia bám trong 3.5 đv và để dành mọi chiêu gỡ cho người đó 6s |
| 💚 **Cứu dậy!** | Ưu tiên vòng hồn trên mọi thứ, trừ khi sắp chết. Tự dùng khiên, khói, phép để đứng đủ 3s |
| 🚫 **Bỏ, giữ mạng!** | Không cứu nữa, người còn lại thả diều và chờ hồi chiêu |
| ⛔ **Chặn cứu!** | Một người canh vòng hồn của địch, giữ sẵn chiêu đẩy |
| 🪤 **Kẹp nó!** | Hai người tách ra hai bên mục tiêu rồi cùng vào |
| ✂ **Tách chúng ra!** | Người Mở hoặc Tank giữ chân địch xa, người kia đánh địch gần |
| 🎣 **Làm mồi!** | Tướng được chạm bước lên trước 3s; người kia nấp ngoài tầm, địch xả chiêu thì vào |
| 🔗 **Nối chiêu cuối!** | Hai chiêu cuối dùng nối nhau: khống chế hoặc gom trước, sát thương sau |
| 🌸 **Lấy hoa!** | Người ít máu hơn đi lấy hoa gần nhất, người kia chắn đường |

**Luật nghe lệnh**
- Không lệnh nào bắt AI tự rơi xuống vực, tự đi vào đòn chắc chết, hay đánh kẻ bất tử.
- Lệnh **không làm được** (không có chiêu Mở, hết chiêu cuối): biểu tượng lắc đầu, **không tốn lượt**.
- Lệnh cũ còn hiệu lực mà có lệnh mới thì lấy lệnh mới.
- **Chơi online**, mỗi người quản 1 tướng: mỗi người mang 3 lệnh và có 3 lượt. Lệnh đội gửi sang tướng của bạn dưới dạng **lời đề nghị**: AI bên đó làm theo, trừ khi chủ của nó vừa ra lệnh ngược lại trong 4s.
- Hợp nhau: *Bảo Kê* đi với *Bảo vệ!* và *Cùng rút!*; *Dồn Một* đi với *Đánh nó!* và *Nối chiêu cuối!*; *Dụ Rồi Phạt* đi với *Làm mồi!*.

---

## 9. Đánh theo từng thời điểm
| Lúc | AI đội làm |
|---|---|
| **0–5s**, mép còn rào | Vào đội hình, thăm dò, bào nhẹ. Không dùng chiêu cuối, trừ khi cả hai địch đứng chụm |
| **5–15s** | Ép ra chiêu thoát, chờ thời điểm Vào đầu tiên |
| **15s, hoa mọc** | Ai dưới 80% máu lấy trước. Bên hơn máu thì **chặn hoa** của địch |
| **Trước 40s** | Giành giữa sân, đẩy địch ra vòng ngoài |
| **Từ 40s, sàn thu hẹp** | Người Bảo kê đứng phía mép, người Sát thương đứng trong. Chiêu đẩy giá trị gấp đôi |

### Hơn người, kém người
- **2 đấu 1:** một người ép, một người canh vòng hồn. Không đứng thẳng hàng, không cùng vào một chiêu diện rộng. Đừng vội: thời gian đứng về phía mình.
- **1 đấu 2:** không đánh thẳng. Chạy vòng quanh cột để hai địch **tách nhau**, đánh kẻ tới trước. Còn vòng hồn thì tìm cơ hội; sàn vực thì tìm cú đẩy. Có món giữ mạng thì đây là lúc nó đáng nhất.
- **Hai bên mỗi bên còn 1:** ai cứu được bạn mình trước thì thắng. Khống chế địch **rồi** mới đứng vòng.

### Nhớ qua các vòng
Đội sẽ gặp lại cùng đối thủ. AI ghi: địch hay dồn ai, ai cứu ai, chiêu cuối hay mở lúc nào; lần sau chọn chiến thuật và đồ theo đó.

---

## 10. Lỗi phối hợp phải chặn
| Lỗi | Cách chặn |
|---|---|
| Người vào, người đứng nhìn | Không có tín hiệu Vào thì chiêu Mở bị khóa, trừ khi tự giết được |
| Mỗi người đánh một địch | Lệch mục tiêu quá 1.5s mà không ở Chia Cắt thì về mục tiêu chung |
| Hai chiêu cuối vào kẻ còn 5% máu | Phải đặt chỗ kết liễu |
| Hai người cùng khiên, cùng hồi một lúc | Đặt chỗ; người thứ hai chờ 1s |
| Đẩy địch ra khỏi chiêu của bạn | Kiểm tra vùng đang có của đội trước khi đẩy |
| Bảo kê bỏ đi đuổi giết | Cách người Sát thương quá 6 đv thì phải quay lại |
| Chết đôi vì cứu | Mục "Khi nào KHÔNG cứu" xét trước mọi lần cứu |
| Cả hai chạy lấy một bông hoa | Hoa thuộc về người ít máu hơn |
| Cùng nấp một chỗ | Cách nhau dưới 1.5 đv quá 1s thì người cơ động hơn bước ra |

### Bài thử cho AI đội
1. Xạ Thủ + SP Tank gặp hai Sát Thủ: trong 1s sau khi xạ thủ bị áp sát, Tank dùng chiêu gỡ ít nhất 8/10 lần (nếu còn chiêu).
2. Hai người cùng đánh một mục tiêu ít nhất **70%** thời gian giao tranh, trừ khi Chia Cắt.
3. Khống chế chồng nhau quá 0.3s ở dưới 15% số lần nối.
4. Có người ngã, địch cách vòng trên 6 đv: bắt đầu cứu trong 2s, ít nhất 9/10 lần.
5. Địch cứu nhau trong tầm mà đội còn chiêu đẩy hoặc choáng: chặn được ít nhất 7/10.
6. Số vòng cả hai cùng gục trong lúc cố cứu: dưới 15%.
7. Người Mở lao vào khi bạn cách trên 7 đv: dưới 5% số lần.
8. Mỗi lệnh đội: tướng bắt đầu làm trong 0.4s, hoặc lắc đầu trả lại lượt.
9. Cùng hai đội tướng, đội có phối hợp phải thắng đội tắt phối hợp ít nhất **65/100** trận. Không đạt nghĩa là phối hợp chưa có ích.
