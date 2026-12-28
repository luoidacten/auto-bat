# ĐỢT 18 — Số 7, Lucy, Grimm

> Tài liệu ý tưởng, **không có code**. File này có đủ: chỉ số, chiêu, luật chạy, nhánh, hoạt ảnh, ngoại hình, cách AI chơi, bài thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `200/300/400` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. "7→5s · 40" là hồi chiêu và mana. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng.
> Quãng đẩy, kéo cố định theo chiêu; đánh thường không đẩy. Rớt vực là chết ngay, không gì cứu được. Một người bị khống chế cứng tối đa 2.5s trong mỗi 6s, phần vượt đổi thành chậm 30%.
> Mọi con số là khởi điểm, chưa đấu thử. Sáu tướng cũ được làm lại: `LAM_LAI.md`.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Số 7** | Sát Thủ VL | 1460 +166 | 61 +3.4 | 28 +3.6 | 30 +1.6 | 0.76 +2.8% | 3.7 | Kéo 1.6 · Ma Đao 2.2 | Giải Phóng 100 | `#f2708a` |
| **Lucy** | Sát Thủ VL | 1430 +160 | 60 +3.3 | 26 +3.6 | 30 +1.6 | 0.74 +3% | 3.65 | **2.8** *(rất ngắn so với người bắn xa)* | Mana 310 +38 | `#c7e85a` |
| **Grimm** | Sát Thủ PT | 1430 +163 | 54 +2.9 | 26 +3.6 | 31 +1.6 | 0.70 +2.2% | 3.55 | 1.8 *(cận chiến)* | Mana 340 +42 | `#8c1c2b` |

---

## 1. SỐ 7 — Sát Thủ Lưỡi Kéo
*Ban ngày cắt tóc. Ban đêm cũng cắt, nhưng không phải tóc.*

> **Cách chơi trong ba câu:** hai vũ khí, mỗi thứ một bộ ba chiêu: **Kéo** nhanh, tầm ngắn, cắt đủ ba lần thì xóa khiên và khóa chiêu; **Ma Đao Ngàn Lưỡi** xuyên mọi giáp và rải mảnh đao khắp sân. Đổi vũ khí liên tục: Kéo găm mảnh, Ma Đao rải mảnh, rồi thu tất cả về xuyên qua người địch. Đầy thanh Giải Phóng thì mở Vạn Nhận Quy Tông.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Giải Phóng** | Thay cho mana, 0–100%, đầu hiệp 0. S1–S3 không tốn gì. Đòn hoặc chiêu Kéo trúng tướng +4% · mỗi lần **thu mảnh** trúng tướng +9% · hạ gục +25%. Đủ 100% mới dùng được S4 |
| **Song Nhận** | Đòn Kéo trúng tướng găm **1 mảnh Ma Đao** lên người đó, tối đa 5, giữ 6s |
| **Mảnh Đao** | Mỗi đòn Ma Đao để lại 1 mảnh trên sàn, giữ 6s, tối đa **30** mảnh *(tính cả mảnh găm trên người)*. Thu mảnh: mỗi mảnh gây 8 +1/cấp +4% SMVL lên kẻ trên đường bay về, đòn đánh kế ×1.5 |
| **Vết Cắt** *(Kéo)* | Đòn, chiêu Kéo trúng tướng +1 Vết Cắt, giữ 5s. Đủ **3: Cắt Đứt:** 40 +7/cấp +25% SMVL **sát thương chuẩn**, xóa sạch giáp ảo, chậm 35% 1.5s, **khóa kỹ năng 1.5s** |
| **Ma Đao xuyên giáp** | Mọi sát thương Ma Đao **bỏ qua giáp và giáp ảo**. Đổi lại đòn thường Ma Đao chỉ gây 70% SMVL |

### Đánh thường
| Vũ khí | Chuỗi |
|---|---|
| ✂️ **Kéo** | Chém → chém → **đâm** *(150% sát thương)* |
| 🗡 **Ma Đao** | Chém → chém → **đâm xa 4 đv** *(120%)* → **lướt chém 1.5 đv** *(140%)*. Mỗi đòn để lại 1 mảnh |

### Chiêu phụ — P: Đổi Vũ Khí *(hồi 1.5s)*
Đổi giữa Kéo và Ma Đao, tung **Xẻ Gió**: chém 18 +3/cấp +20% SMVL quanh phía trước 2.2 đv, chậm 25% 1s. **Cất Ma Đao thì mọi mảnh bay về thu lại.** Đầu hiệp cầm Kéo.

### Ba chiêu và chiêu cuối
| Ô | ✂️ Cầm Kéo | 🗡 Cầm Ma Đao |
|---|---|---|
| **S1** | **Phi Kéo** · 9→6.5s: hai lưỡi tách ra bay vòng cung 6 đv, ghép lại ở cuối, **xoay 1s** *(phá đạn chạm vào)*, rồi bay về. Lượt đi 35→95, mỗi 0.25s lúc xoay 12→32, lượt về 35→95, mỗi phần +20% SMVL *(phần xoay +6%)*. **Mỗi lần chạm +1 Vết Cắt**. Đánh thường để gọi về sớm | **Trảm Không Đoạn Mạch** · 8→6s: chém bổ thẳng 5 đv: 60→170 +70% SMVL. Trong 2 đv: **trói 1.2s**; ngoài 2 đv: **choáng 0.6s**. Mỗi mảnh trên sàn trong 3 đv bị hút vào nhát chém: +4% sát thương, +0.1 đv *(tối đa +40%, +1 đv)* |
| **S2** | **Nhảy Lùi** · 12→9s: bật lùi 3 đv, đòn thường kế tiếp trong 3s **tự thành Phi Kéo**, không tính hồi S1 | **Ma Đao Bộ** · 12→9s: lướt chém 4 đv: 50→140 +50% SMVL, quanh người có **lốc mảnh vỡ 2.2s**, đạn bay vào bị **phản lại** 50% sát thương, 3 đòn kế +25%. **Bấm lại** khi còn lốc: *Lướt Biến Ảnh*, lướt thêm 4 đv, để lại một phân thân 2s, có 1 máu, địch dễ đánh nhầm |
| **S3** | **Kéo Hủy Diệt** · 14→10s: giữ tối đa **2s** *(chậm 30%)*, bổ kéo khổng lồ 4→6 đv: 50→130 lên tới 110→290 +50→110% SMVL theo thời gian giữ. Giữ đủ 2s: **xuyên tường**, +2 Vết Cắt | **Vạn Đao Quy Nhất** · 11→8s: thu mọi mảnh về tay trong 0.4s *(vẫn gây sát thương thu mảnh)*, rồi phóng thành một lưỡi thẳng 9 đv: 50→140 +50% SMVL, **+5% mỗi mảnh** *(tối đa +75%)* |
| **S4** | **Vạn Nhận Quy Tông** · cần 100% Giải Phóng, hồi 30s. Đang cầm Kéo thì tự rút Ma Đao. Xem dưới | *(như bên Kéo)* |

**S4 — Vạn Nhận Quy Tông**
| Giai đoạn | Tác dụng |
|---|---|
| **1. Trận Địa** · 4s | Ngàn mảnh xoay quanh thành vòng 4.3 đv, vòng đứng yên. Mỗi 0.5s: 20/30/40 +8% SMVL. Địch vừa vào: **choáng 0.8s** *(một lần)*, sau đó **mù**: đòn thường trượt 50%, chậm 30%. **Số 7 không nhận sát thương** khi đứng trong vòng |
| **2. Thu Đao Đoạt Mệnh** | 28 mảnh bay về xuyên qua mọi thứ: tổng tối đa 180/270/360 +60% SMVL mỗi người, trúng ít mảnh thì ít hơn. Đánh thường để thu sớm |
| **3. Nhát Cuối** · trong 3s | Đánh một lần để lướt 6 đv, đâm xuyên: 120/180/240 +60% SMVL, **choáng 0.6s** |

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Khóa chiêu** | S1 Phi Kéo trúng lượt đi, xoay, về → Cắt Đứt → P Ma Đao → S1 trói |
| **Rải rồi thu** | Ma Đao đánh 4 đòn → S2 lướt qua địch → P: mảnh bay về xuyên người nó, đòn kế ×1.5 |
| **Một lưỡi** | Rải 10–15 mảnh → S1 trói → S3 Vạn Đao Quy Nhất |
| **Thoát** | Kéo S2 nhảy lùi → Phi Kéo chặn đường → P → Ma Đao S2, bấm lại để phân thân đứng chịu đòn |

### Luật chạy
1. **Hồi chiêu** của hai vũ khí đếm riêng, chạy cả khi đang cất. Đổi vũ khí không ngắt đòn đang ra, giữ lại thứ tự combo của từng bên trong 2s.
2. **Phi Kéo đang bay** thì Kéo không có trong tay: đánh thường là gọi về, S3 Kéo chưa dùng được. Đổi sang Ma Đao thì Kéo tự bay về sau khi xoay xong.
3. **Cắt Đứt** kích nhiều lần được, một Phi Kéo trọn vẹn tối đa **3 lần**. Nhưng **khóa kỹ năng** lên cùng một người cách nhau ít nhất 4s; những lần giữa chỉ gây sát thương và xóa khiên. Khóa kỹ năng không chặn đánh thường, di chuyển, và không tính vào trần khống chế cứng.
4. **Thu mảnh:** một người chịu tối đa 15 mảnh mỗi lần thu. Mảnh găm trên người địch rút ra cũng tính trúng. +9% Giải Phóng một lần mỗi lượt thu.
5. **Mảnh trên sàn** không chặn đường, không gây hại khi giẫm. Mảnh ở chỗ sàn sụp vẫn bay về được. Quá 30: mảnh cũ nhất tan.
6. **Ma Đao** bỏ qua giáp và giáp ảo, nhưng **không** bỏ qua miễn sát thương, giảm sát thương theo %, né. Không tăng theo xuyên giáp của trang bị.
7. **Lốc mảnh vỡ** phản đạn thường và đạn chiêu, không phản chiêu cuối, chiêu cận chiến, chiêu rơi từ trên xuống. Phi Kéo chỉ phá đạn thường.
8. **Kéo Hủy Diệt** bị choáng khi đang giữ thì hủy, hoàn nửa hồi.
9. **S4:** vẫn bị đẩy khỏi vòng, ra ngoài thì nhận sát thương như thường. Rớt vực vẫn chết. Trong giai đoạn 1 chỉ đi lại và đánh thường. Cả ba giai đoạn không quá 65% máu tối đa mỗi người. Dùng xong Giải Phóng về 0 và không tích cho tới khi Nhát Cuối xong.
10. Không nhặt, không ném được vũ khí khác, vũ khí không gãy, không bị tước.

| Cấp | Nhánh 1 *(Thợ Cắt Tóc: Kéo)* | Nhánh 2 *(Ma Đao: mảnh)* | Nhánh 3 *(Bản Năng: đổi qua lại)* |
|---|---|---|---|
| **3** | **Mài Kéo:** đòn thường Kéo +12% tốc đánh | **Đao Dài:** mảnh giữ 6→9s | **Tay Quen:** P hồi 1.5→1s |
| **6** | **Tỉa Gọn:** Vết Cắt giữ 5→8s | **Mưa Mảnh:** thu mảnh +30% sát thương | **Xẻ Đôi:** Xẻ Gió rộng 3 đv, trúng tướng giảm 1s hồi mọi chiêu |
| **9** | **Cạo Sạch:** Cắt Đứt hồi 6% máu tối đa | **Ngàn Lưỡi:** mỗi 5 mảnh trên sàn: +4% tốc chạy *(tối đa +20%)* | **Nhớ Ra Rồi:** dưới 35% máu, Giải Phóng tích gấp đôi |
| **12** | **Hai Cây Kéo:** Phi Kéo tung thêm một cặp thứ hai hướng ngược lại, sát thương 50% | **Đao Trận:** S3 Ma Đao xong, mảnh **không mất** mà cắm lại dọc đường bay | **Sát Thủ Số Một:** sau S4, 6s cầm **cả hai**: đòn thường vừa thêm Vết Cắt vừa rải mảnh, vừa xuyên giáp |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Kéo | Xoay kéo quanh ngón tay | Hai nét chéo, đòn ba đâm thẳng, "xoẹt" | Vài sợi tóc bay; đủ ba lần hiện chữ X hồng |
| Ma Đao | Mảnh thép tụ thành lưỡi | Vệt tím đen gãy khúc | Mảnh vỡ văng ra cắm sàn |
| Đổi vũ khí | Kéo quay thành vòng tròn | Kéo tan thành mảnh, hoặc mảnh ráp thành kéo | Mọi mảnh trên sàn rung rồi bay về |
| Phi Kéo | Tách kéo làm hai | Hai vòng cung hồng | Ghép lại xoay tít như bánh xe |
| Kéo Hủy Diệt | Kéo to dần theo thời gian giữ | Bổ xuống, tường tách làm đôi | Khựng mạnh, vết cắt thẳng trên sàn |
| Trảm Không | Lưỡi dài gấp ba | Một nhát dọc, không khí tách ra | Mạch sáng tím đứt đoạn |
| Ma Đao Bộ | Nghiêng người | Thân thành vệt mảnh thép | Phân thân đứng cười, tay cầm lược |
| S4 | Mắt đổi đỏ, sân tối | Ngàn lưỡi xoay thành vòm | Thu đao: im 0.2s, mọi mảnh về một điểm, nhát cuối chéo cả màn hình |

### Ngoại hình
**Ba điểm 🔑:** **kéo cắt tóc to bằng cẳng tay** · **tạp dề thợ cắt tóc** cài lược và bình xịt · **băng tay số 7**.

| | |
|---|---|
| Khung | Gầy, linh hoạt, 1,76 đv, vai 0,6, dáng đứng lười |
| Màu | Chủ hồng san hô `#f2708a` · phụ trắng kem `#f5ede2` · nhấn tím đen `#33203f` *(Ma Đao)* · tóc nâu hạt dẻ `#6b4433` |
| Đầu | Tóc tự cắt, lởm chởm một bên, kẹp tóc còn quên trên đầu, mắt nửa mí |
| Trang phục | Áo phông dài tay, tạp dề ngắn, quần ống rộng, dép quai |
| Ma Đao | Lưỡi dài 1,6 đv ghép từ mảnh vỡ, khe hở phát sáng tím. Giải Phóng càng đầy mảnh càng rung |
| Thấp máu hoặc S4 | Nụ cười tắt, mắt đỏ, đứng thẳng hẳn lên |

**Lưu ý hình ảnh:** lấy **cảm hứng** từ sát thủ kéo A Thất, **không vẽ giống** nhân vật gốc: khác kiểu tóc, trang phục và kiểu kéo.
**Khác với các tướng gần giống:** Kazuki song kiếm; Vesper ném dao; Euclid mảnh khối vuông. Số 7 có **kéo và tạp dề**.
**Lai lịch:** Thành phố Down, cựu sát thủ mang số 7 của **UKI**. Mất trí nhớ, mở tiệm cắt tóc, nhận việc giết thuê giá rẻ rồi hay làm hỏng việc.
**Thoại:** "Cắt tóc không? Rẻ lắm." · Cắt Đứt: "Hơi lẹm tay." · S4: *(giọng trầm hẳn)* "Vạn nhận... quy tông." · sau S4: "Ơ, sao người ta nằm hết vậy?" · Gặp Vesper: "Mình quen nhau à?" · Gặp Grimm: "Tiệm ta không tiếp ngươi."

**🤖 Tự chơi**
- **Mở đầu bằng Kéo:** S1 Phi Kéo ở 4–6 đv, để điểm xoay rơi đúng chỗ địch. Trúng thì áp sát đánh cho đủ Cắt Đứt.
- **Địch có giáp ảo:** Cắt Đứt trước. **Địch nhiều giáp:** ở lại Ma Đao lâu hơn.
- **Đổi về Kéo để thu mảnh** khi địch nằm giữa mình và ít nhất 5 mảnh. Muốn dùng S3 Ma Đao thì đừng thu trước.
- **S2 Ma Đao** khi thấy đạn bay tới; bấm lại để thoát. Giữ **một** trong hai S2 làm đường lui.
- **S3 Kéo** giữ đủ 2s chỉ khi địch đang bị khống chế hoặc nấp sau tường.
- **S4:** dùng ngay khi đủ 100% và địch trong 3 đv, hoặc để qua một chiêu cuối của địch.
- **Mua đồ:** giày Thủy Ngân → Lưỡi Hái Tàn Cuộc → Kiếm Song Sinh → Vuốt Trăng → Huyết Kiếm; kích hoạt Gươm Tàn Bạo. **Không mua xuyên giáp.**
- **Cấm:** đứng đổi đòn khi cả hai S2 đang hồi và máu dưới 40%.

**🤝 Võ Đài** — Vai Sát thương. Xóa khiên của người được Hỗ trợ bảo vệ. S4 mở giữa hai địch.
**👁 Gặp Số 7** — Đừng đứng yên trong vòng kéo xoay: bước vuông góc với đường bay. Thấy nhiều mảnh trên sàn thì **đứng cùng phía với chúng**, đừng để mảnh nằm sau lưng mình khi hắn đứng trước mặt. Khiên không giúp được gì, hãy dùng giảm sát thương, né. S4: ra khỏi vòng rồi giữ lướt cho Nhát Cuối.

---

## 2. LUCY — Bóng Tiên
*Mẹ dạy bắn cung. Lucy tự học phần còn lại.*

> **Cách chơi trong ba câu:** nấp, hiện ra đánh một đòn chí mạng rồi nhảy đi. Mỗi đòn đánh là một cú nhún, nên Lucy không bao giờ đứng yên và rất khó đánh trúng. Chiêu cuối đánh dấu một người, dồn sát thương vào dấu, rồi bật lùi bắn một mũi tên trả lại tất cả.

Vũ khí: **nỏ nhỏ đeo cổ tay** *(đánh thường tầm 2.8)* và **dao găm** *(Đòn Cường Hóa)*. Trong S4 đổi sang **cung dài của mẹ**.

### Nội tại
| Phần | Tác dụng |
|---|---|
| **Bóng Hình Tinh Linh** | Mỗi **10s** tự né hoàn toàn **1 đòn**, đòn nào cũng né được, **trừ chiêu có choáng**. Ngoài ra có chỉ số riêng **Né**: cơ hội né **đòn đánh thường** |
| **Né** | = 5% + **0.2% mỗi 1% chí mạng** + **1% mỗi 0.1 tốc chạy trên 3.65**. Tối đa **35%** |
| **Phản Ảnh** | Sau khi né *(cả hai kiểu)*: đòn kế trong 4s **bắn bằng cung dài** thay cho nỏ: **+1.5 đv tầm**, thêm 25 +5/cấp **+35% SMVL** sát thương phép, phần này **chí mạng được**. Là sát thương **phép** nhưng chỉ mạnh lên theo **SMVL**, SMPT không có tác dụng |
| **Bộ Hành Tinh Linh** | Bắn xong một đòn thường, đang đi thì **nhún một bước 1.2 đv** theo hướng đi, xa thêm theo tốc chạy *(tối đa 1.8)* |
| **Chân Gió** | Mọi nguồn **tăng tốc chạy** cho Lucy mạnh hơn **25%** |

### Ba chiêu, chiêu phụ và chiêu cuối
| Ô | Bấm | Nội tại của chiêu |
|---|---|---|
| **S1 — Tinh Linh Tiễn** · 10→7s · 40 | Mũi tên 8 đv, trúng tướng đầu tiên: 60→180 +65% SMVL, chậm 35% 1.5s, **câm lặng 1s**. Bắn khi địch **chưa thấy Lucy** trong 1s trước đó: thay câm lặng bằng **choáng 1.2s** | **Dấu Tên:** đòn thường trúng tướng +1 dấu, giữ 5s. Đủ **5**: nổ 5→9% máu tối đa của địch *(vật lý)* |
| **S2 — Ẩn Nấp** · 14→10s · 45 | Tàng hình **1.5s**. Còn đứng sát tường, cột *(1 đv)* hoặc trong bụi thì **kéo dài mãi** | **Rời Bóng:** đứng yên 1.5s, vào bụi, hoặc 4s không giao tranh thì **tự ẩn nấp**. Thoát tàng hình hoặc ra khỏi bụi: đòn kế **chắc chắn chí mạng**, +30→50% tốc đánh 3s, và thành **Đòn Cường Hóa** |
| **S3 — Kỹ Thuật** · 15→11s · 50 | Dịch chuyển tới một chỗ trong 5 đv, tàng hình 1s. Chỗ đó có tướng địch trong 3 đv: đòn kế là **Đòn Cường Hóa, bỏ qua hồi** | — |
| **P — Bước Lá** · 8s · 20 | **Lướt đâm dao** 2.5 đv theo hướng chọn, xuyên qua địch: 35 +7/cấp +50% SMVL lên mọi kẻ trên đường, +25% tốc chạy 2s | **Đâm từ trong tàng hình:** nhát này **chắc chắn chí mạng** |

**Đòn Cường Hóa** *(hồi 3s)*: lao dao tới địch trong **4 đv**: 100% SMVL +30 +6/cấp, rồi **đạp mạnh** làm địch lùi 1 đv, Lucy bật lùi 3 đv và **tàng hình thật 1s**.

**S4 — Cảm Quan Tinh Linh** *(100/85/70s · 100 mana)*
| Bước | Tác dụng |
|---|---|
| **Mở** | **Thấy cả sân** *(cả kẻ tàng hình)*, +25/35/45% tốc chạy trong **6/8/10s**. Cùng lúc lao dao cực nhanh 6 đv theo một hướng: 100/150/200 +60% SMVL, tướng đầu tiên trúng bị **Đánh Dấu** |
| **Trong lúc đó** | Đổi sang **cung dài**: tầm 2.8→**6.5**, vẫn nhún sau mỗi đòn. Mọi sát thương Lucy gây lên kẻ bị Đánh Dấu được **ghi lại** |
| **Bấm lại: Kết Tích** | Bật lùi 3 đv rồi bắn mũi tên xuyên mọi thứ, hết sân: 150/225/300 +70% SMVL, kẻ bị Đánh Dấu chịu thêm **35/45/55% sát thương đã ghi** |

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Từ trong bóng** | Ẩn sát tường → S1 *(choáng 1.2s)* → Đòn Cường Hóa chí mạng → tàng hình thật → đi |
| **Đâm từ bóng** | Đang ẩn → P đâm xuyên, chí mạng → Đòn Cường Hóa chí mạng → tàng hình thật |
| **Hai lần đạp** | Đòn Cường Hóa → S3 tới cạnh địch → Đòn Cường Hóa ngay |
| **Trả lại tất cả** | S4 trúng → bắn cung dài đủ 5 dấu tên → S1 → Kết Tích |
| **Thoát** | P → S3 ra sau cột → tự ẩn nhờ sát tường |

### Luật chạy
1. **Né 10s:** né cả sát thương lẫn hiệu ứng của đòn đó, kể cả chiêu cuối. Chiêu có choáng *(gồm hất tung, trói)* thì trúng như thường, và lượt né **không mất**. Sát thương theo thời gian không tính là đòn. Chiêu nhiều nhịp chỉ né nhịp đầu. Đếm lại 10s từ lúc né.
2. **Né theo tỉ lệ** chỉ với đòn đánh thường, xét trước lượt né 10s. Phản Ảnh không cộng dồn, bắn cung thay cho đòn thường kế, phần thêm bị kháng phép giảm, phần đòn thường vẫn bị giáp giảm. Cả hai phần chung một lần xét chí mạng. Nếu đòn kế là Đòn Cường Hóa thì dao ra trước, Phản Ảnh giữ lại cho đòn sau. Đang S4 thì cộng vào tầm cung.
3. **Nhún** không xuyên người, tường, cột; dừng ở mép vực, không thể tự nhún xuống vực. Đứng yên khi bắn thì không nhún. Bị trói, chậm từ 60% trở lên thì không nhún.
4. **Ba mức ẩn nấp:** địch trong **3.5 đv** thấy dấu "?" ở gần, không biết chỗ chính xác; trong **1.8 đv** thì thấy hẳn. **Tàng hình thật** *(sau Đòn Cường Hóa, sau S3)* thì không ai thấy, trừ chiêu soi. Đánh hoặc dùng chiêu là hiện. Bị trúng sát thương: hiện 0.5s.
5. **Địch "chưa thấy Lucy"** xét liên tục 1s trước lúc bắn: đang tàng hình, sau tường, hoặc trong bụi đều tính.
6. **Tự ẩn nấp** cần 1.5s sau lần hiện hình gần nhất. Choáng 1.2s của S1 tính vào trần khống chế chung.
7. **Đòn Cường Hóa** tính là chiêu nên được đẩy. Bật lùi dừng ở mép vực. Địch chết vì nhát dao thì không đạp, vẫn bật lùi. Hết hồi mà không có điều kiện Rời Bóng hoặc S3 thì không tự có.
8. **S3** phải tới chỗ có sàn, xuyên tường được. **P** không xuyên tường, dừng ở mép vực, mỗi địch dính một lần. Không ở trong tàng hình thì vẫn chí mạng theo tỉ lệ thường. "Đang tàng hình" xét lúc bấm, gồm cả Ẩn Nấp và tàng hình thật. Đâm trúng tướng thì hiện hình, **không làm mất** đòn Rời Bóng kế tiếp; đâm trượt thì vẫn còn ẩn. P không tính là đòn thường: không cộng Dấu Tên, không nhún, không dùng mất Phản Ảnh.
9. **S4** lao dao trượt: vẫn có tầm nhìn, tốc chạy, cung dài; người đầu tiên trúng đòn thường sẽ bị Đánh Dấu nhưng phần ghi giảm còn một nửa. Hết giờ mà chưa bấm lại: Kết Tích tự bắn về phía kẻ bị Đánh Dấu. Phần ghi **không** tính sát thương của chính Kết Tích. Trần 65% máu tối đa tính nhát lao dao cộng Kết Tích.
10. Đang cung dài: không có Đòn Cường Hóa; Rời Bóng thì đòn kế chỉ chắc chắn chí mạng.

| Cấp | Nhánh 1 *(Mẹ Dạy: cung)* | Nhánh 2 *(Bóng Đêm: ẩn nấp)* | Nhánh 3 *(Chân Nhanh: né)* |
|---|---|---|---|
| **3** | **Nỏ Căng:** tầm nỏ 2.8→3.2 | **Nhẹ Chân:** tàng hình +15% tốc chạy | **Đà Gió:** nhún xa hơn 25% |
| **6** | **Mũi Tên Bạc:** S1 trúng tính luôn 2 Dấu Tên | **Hơi Thở Lá:** địch phải vào 1.2 đv mới thấy hẳn | **Tiên Tri:** né xong hồi 4% máu tối đa |
| **9** | **Dòng Máu Cung Thủ:** Dấu Tên cần 4 thay vì 5 | **Dao Lạnh:** Đòn Cường Hóa hồi 3→2s | **Khó Bắt:** lượt né 10→7s |
| **12** | **Hai Thế Hệ:** Kết Tích bắn thêm mũi thứ hai của bóng Elara, 40% sát thương | **Không Có Ai Ở Đây:** hạ gục hoặc trúng S1 choáng thì hồi lại S3 | **Múa Trong Mưa Đạn:** trần Né 35→50%, và mỗi lần né giảm 1s hồi mọi chiêu |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Giơ cổ tay, nỏ bật cánh | Tên lá nhỏ, người nhún theo ngay | Tia lá vàng chanh |
| Né | — | Người thành vệt lá lệch sang bên, bóng cũ tan | Chữ "Né" nhỏ, tiếng chuông gió |
| Phản Ảnh | Nỏ gập lại, cung dài ánh sáng mở ra trong tay | Tên sáng xanh lam, bay nhanh, vệt dài | Nổ lá sáng; bắn xong cung tan, nỏ bật lại |
| S1 | Kẹp tên giữa hai ngón | Tên xanh uốn nhẹ | Choáng: bóng tiên nhỏ xoay quanh đầu địch |
| S2 | Ngón tay lên môi | Người trong dần từ chân | Chỉ còn hai mắt sáng rồi tắt |
| Đòn Cường Hóa | Đảo ngược dao | Lao ra từ bóng tối | Cú đạp hai chân, địch trượt, khựng vừa, lộn ngược rồi biến mất |
| S3 | Xoay một vòng | Tan thành lá | Lá tụ lại thành người |
| P | Hạ thấp người, dao ngang hông | Lao vụt, vệt dao mảnh màu chanh | Vết cắt hiện trễ sau lưng địch; từ tàng hình: vệt đậm, chớp trắng, khựng vừa |
| S4 | Mắt sáng, tai động | Vòng sóng lan khắp sân, viền mọi người hiện rõ | Cung dài mở ra từ ánh sáng |
| Kết Tích | Lộn ngược trên không | Kéo căng khi đầu chúc xuống | Mọi vết thương cũ trên địch sáng lên rồi nổ cùng lúc |

### Ngoại hình
**Ba điểm 🔑:** **nỏ nhỏ gấp được trên cổ tay trái**, có bánh răng ngọc lam `#4ae0d0` của Percy · **khăn choàng ngắn có mũ trùm hình lá** · **hai bím tóc bạch kim ngắn** giống màu tóc mẹ.

| | |
|---|---|
| Khung | Nữ trẻ trưởng thành, nhỏ nhắn, 1,64 đv, vai 0,5, luôn nhón chân |
| Màu | Chủ vàng chanh `#c7e85a` · phụ xanh rêu đậm `#2f4631` · nhấn cam lá `#f0913a` · tóc bạch kim `#e9efdc` |
| Đầu | Tai nhọn, mắt xanh lá như Elara, tàn nhang, một vệt sơn ngụy trang |
| Trang phục | Áo da kín cổ, quần ống bó, giày vải mềm, dao găm chéo sau lưng |
| Thấp máu | Mũ trùm rơi, nỏ nứt |

**Khác với các tướng gần giống:** Elara cung lớn, đứng xa; Aria sáo và Oktava; Vesper ném dao; Zafir săn đêm sa mạc. Lucy có **nỏ cổ tay, mũ lá và luôn nhún nhảy**.
**Lai lịch:** Khu Rừng Ánh Sao Navly. **Con gái Elara, chị của Aria.** Cha là **Percy**, người tặng chiếc nỏ đeo tay năm Lucy 10 tuổi *(100 năm)* rồi biến mất. Lucy rời nhà đi trinh sát, thật ra là để tìm cha. Chuyện đầy đủ và thoại: `CHUYEN_GIA_DINH_ELARA.md`.
**Thoại:** "Đoán xem ta ở đâu." · né: "Hụt." · S4: "Rừng ơi, chỉ cho ta." · Kết Tích: "Trả ngươi hết đây." · Gặp Elara: "Mẹ đừng nương tay nhé." · Gặp Percy: "Nỏ tốt lắm. Để con cho cha xem nó bắn thế nào." · Gặp Aria: "Oktava, trông em ta cẩn thận." · Gặp Sniper: "Ngươi nấp dở lắm."

**🤖 Tự chơi**
- **Trước giao tranh:** ẩn sát tường hoặc bụi, chờ địch vào 6–8 đv thì S1 choáng.
- **Đánh rồi rời:** Đòn Cường Hóa xong thì dùng 1s tàng hình thật để đổi hướng, **không** quay lại cùng phía. Vào lại khi Đòn Cường Hóa hồi.
- **Nhún** theo vòng tròn quanh địch ở 2.5 đv; máu dưới 40% thì nhún ra xa.
- **P** đang ẩn và địch trong 2.5 đv thì đâm xuyên qua để mở đầu; địch dưới 25% máu thì dùng để kết liễu. S3 đang hồi thì giữ P để thoát.
- **S3** ưu tiên nối Đòn Cường Hóa lần hai khi địch dưới 50% máu; không thì giữ để thoát.
- **S4:** lao dao khi địch vừa dùng lướt hoặc đang bị choáng. **Kết Tích** khi đủ giết, khi còn 1s, hoặc khi địch áp sát trong 2 đv.
- **Sân không có tường, bụi:** dựa vào đứng yên 1.5s và tàng hình thật.
- **Mua đồ:** giày Cuồng Nộ → Vô Cực Cung → Súng Bão → Vuốt Trăng → Khiên Sinh Tử; kích hoạt Cung Phong Thần. Chí mạng và tốc chạy đều thành Né.
- **Cấm:** đứng đổi đòn quá 3 đòn liền với đấu sĩ; đạp địch ra khỏi vùng chiêu của đồng đội.

**🤝 Võ Đài** — Vai Sát thương. S4 soi cả sân, báo chỗ tàng hình cho bạn. Có Aria cùng đội thì ẩn sau lưng Oktava.
**👁 Gặp Lucy** — Thấy "?" thì quét chiêu vùng quanh chỗ đó. Dùng **chiêu có choáng**, vì đó là thứ duy nhất không né được. Đòn nhỏ trước để lấy mất lượt né 10s, chiêu lớn sau. Bị Đánh Dấu: tránh trao đổi, nấp chờ hết giờ; Kết Tích xuyên tường nên phải bước ngang.

---

## 3. GRIMM — Đồ Tể
*"Chạy đi. Ta thích nhìn ngươi chạy."*

> **Cách chơi trong ba câu:** Grimm vô hình khi ở xa, và lần theo dấu máu của con mồi. Địch càng thấp máu, hắn càng nhanh và càng đau. Hắn lao ra từ bóng tối làm con mồi hoảng sợ, xả một chuỗi phép bằng áo choàng máu, rồi chốt bằng Đoạt Mệnh.

### Nội tại — Tử Thần Máu
| Phần | Tác dụng |
|---|---|
| **Dấu Chân Máu** | Tướng địch dưới **70% máu** để lại dấu chân máu, chỉ Grimm thấy, ở bất kỳ đâu trên sân. Máu càng thấp dấu càng đậm và càng lâu tan: 2s → 6s |
| **Khát Máu** | Theo máu đã mất của tướng địch **thấp máu nhất còn sống**: mỗi 1% máu đã mất cho Grimm **+0.3% sát thương** và **+0.25% tốc chạy** *(tối đa +25% sát thương, +20% tốc chạy)* |
| **Ngoài Tầm Mắt** | Không có tướng địch nào trong **4.5 đv** thì sau 1s **tự tàng hình**. Địch lại gần trong 4.5 đv thì **thấy hắn** |
| **Đột Kích** | Đòn thường đầu tiên khi đang tàng hình, hoặc trong 1.5s sau khi bị thấy: **lao tới địch trong 5 đv**, thêm 35 +7/cấp +50% SMPT, địch **hoảng sợ 0.8s**, chạy ra xa Grimm |
| **Lưỡi Huyết** *(Đòn Phép)* | **Mọi đòn thường gây sát thương phép:** 100% SMVL +25% SMPT, bị kháng phép giảm thay cho giáp |

### Ba chiêu, chiêu phụ và chiêu cuối
| Ô | Bấm | Nội tại của chiêu |
|---|---|---|
| **S1 — Huyết Ảnh Kích** · 8→5.5s · 45 | Áo choàng sau lưng cuộn thành **một khối máu**, phóng thẳng 7 đv rộng 1 đv, dừng ở tướng đầu tiên rồi nổ 1.5 đv: 85→245 +75% SMPT | **Hút máu phép 15%** từ mọi sát thương phép lên tướng |
| **S2 — Huyết Ảnh Sát** · 12→9s · 50 | Xoay người chém tròn 2.6 đv: 65→185 +55% SMPT, **choáng 0.8s**. Grimm +30→45% tốc chạy 2s | — |
| **S3 — Huyết Ảnh Bộ** · 1 lượt mỗi 14→10s · 40, **tích 2** | Dịch chuyển tới một chỗ trong 5 đv, **tàng hình 1.2s**. **Kết liễu tướng: hồi lại cả 2 lượt** | **Mổ Vết Thương:** +10→18% sát thương lên địch đang dính **hiệu ứng xấu** |
| **S4 — Đoạt Mệnh** · 95/80/65s · 100 | Lấy đà 0.25s rồi thành luồng máu bay cực nhanh 7 đv theo hướng chọn, **không thể bị chọn** suốt đường bay. Mọi tướng trên đường chịu **sát thương chuẩn** 150/225/300 +45% SMPT **+20/27/34% máu đã mất** | — |
| **P — Áo Choàng Bóng Tối** · 15s · 25 | Xoay áo choàng quấn kín người: **tàng hình 1.5s**, +20% tốc chạy | — |

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Từ bóng tối** | Tàng hình lại gần → Đột Kích *(hoảng sợ)* → S1 vào lưng *(+Mổ Vết Thương)* → S2 choáng → đánh thường |
| **Hai lần đột kích** | Đột Kích → S1 → P tàng hình → Đột Kích lần nữa → S2 |
| **Chốt** | S2 choáng → đánh thường → S4 khi địch dưới 40% máu |
| **Dọn cả đội** | Hạ một người → S3 hồi 2 lượt → dịch chuyển tới người kia → Đột Kích |
| **Thoát** | S3 → P → ra quá 4.5 đv thì tự tàng hình tiếp |

### Luật chạy
1. **Hai loại tàng hình.** *Ngoài Tầm Mắt*: địch trong 4.5 đv là thấy. *Tàng hình thật* từ S3 và P: đứng sát cũng không thấy, trừ chiêu soi. Hết tàng hình thật mà không có địch trong 4.5 đv thì nối liền sang Ngoài Tầm Mắt.
2. **Hiện hình** khi đánh thường, dùng S1, S2, S4, hoặc trúng sát thương. Sau đó cần **1.5s** không đánh, không trúng đòn mới tự tàng hình lại. Dùng S3, P không làm hiện hình.
3. **Đột Kích** dùng được mỗi lần vào tàng hình một lần. Lao không xuyên tường; giữa hai người có vực thì vẫn bay qua, chỗ đáp phải có sàn, không có thì không lao. **Hoảng sợ** lên cùng một người cách nhau ít nhất 6s, trong lúc đó Đột Kích vẫn gây sát thương và làm chậm 30% 1s.
4. **Hoảng sợ** là khống chế cứng, tính vào trần 2.5s trong 6s. Địch chạy ra xa và **dừng ở mép vực**, không tự nhảy xuống.
5. **Khát Máu** cập nhật liên tục, chỉ tính tướng, không tính vật triệu hồi. Người thấp máu nhất chết thì tính sang người tiếp theo.
6. **Dấu Chân Máu** thấy được cả khi địch **tàng hình**, nhưng dấu hiện trễ 0.5s sau chỗ địch đang đứng. Địch bay thì không có dấu.
7. **Lưỡi Huyết:** đòn thường vẫn chí mạng được. Hút máu phép tính trên sát thương thật gây ra; trúng nhiều người thì người đầu đủ 15%, từ người thứ hai 5%. Sát thương chuẩn của S4 cũng hút.
8. **Hiệu ứng xấu** gồm: choáng, hoảng sợ, trói, hất tung, câm lặng, mù, chậm, chảy máu, cháy, độc, giảm giáp, giảm kháng phép, giảm hồi máu. Có từ hai thứ trở lên cũng chỉ cộng một lần. Xét trước khi đòn đánh trúng.
9. **S1** bị tường và cột chặn. Trong 1s sau khi phóng, Grimm không có áo choàng: P chưa dùng được.
10. **Kết liễu hồi S3:** phải do Grimm ra đòn cuối. Nô Lệ, Tử Ảnh, ảo ảnh không tính.
11. **S4:** máu đã mất xét lúc luồng máu chạm từng người. Mỗi người trúng một lần, không quá 65% máu tối đa. Bay qua người, tường, cột, vực; chỗ dừng không có sàn thì dừng ở mép sàn gần nhất trên đường bay. Bị choáng trong 0.25s lấy đà thì hủy, hoàn nửa hồi. Khát Máu và Mổ Vết Thương **không** tăng phần % máu đã mất.

| Cấp | Nhánh 1 *(Áo Choàng Máu: sát thương)* | Nhánh 2 *(Kẻ Trong Tối: tàng hình)* | Nhánh 3 *(Đồ Tể: săn kẻ thấp máu)* |
|---|---|---|---|
| **3** | **Khối Lớn:** S1 nổ rộng 1.5→2 đv | **Bước Êm:** tàng hình thì +12% tốc chạy | **Mũi Thính:** Dấu Chân Máu từ dưới 85% máu |
| **6** | **Khát Phép:** hút máu phép 15→20% | **Áp Sát:** địch phải vào 3.5 đv mới thấy hắn | **Dao Mổ:** đòn thường lên kẻ dưới 40% máu nhanh hơn 25% |
| **9** | **Huyết Bạo:** S1 trúng kẻ đang bị khống chế: +25% sát thương, giảm 1.5s hồi | **Bóng Đè:** Hoảng sợ 0.8→1.1s, và lặp lại được sau 4s | **Lóc Xương:** S2 giảm 20% kháng phép 3s |
| **12** | **Hai Khối Máu:** S1 dùng lại được một lần trong 3s, sát thương 60% | **Tan Vào Đêm:** S3 cũng cho **Đột Kích** ngay, dù địch đang nhìn | **Đoạt Mệnh Liên Hoàn:** S4 kết liễu thì dùng lại được trong 5s, tối đa một lần |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Tàng hình | — | Người tan từ chân lên, còn hai chấm mắt đỏ rồi tắt | Lại gần: hiện từ mắt trước |
| Đột Kích | Tiếng tim đập một nhịp | Lao ra, áo choàng bung như cánh dơi | Bóng khổng lồ trùm lên địch, địch hét và chạy |
| Đánh thường | Nhấc dao nhẹ tênh | Vệt đỏ bản vuông | Giọt máu bay ngược về áo choàng |
| S1 | Áo choàng xoắn lại sau lưng | Khối máu tròn lao đi, kéo đuôi | Nổ thành gai đỏ, khựng vừa, vải bay về vai |
| S2 | Hạ thấp, một chân trụ | Xoay một vòng, dao và áo cùng quét | Vòng máu, địch cứng người |
| S3 | Vạt áo che mặt | Sụp thành vũng máu | Trồi lên từ vũng máu ở chỗ mới |
| P | Phất áo | Quấn quanh người như kén | Kén rỗng, xẹp xuống |
| S4 | 0.25s, sân tối đi, dao giơ ngang mặt | Thành một vệt đỏ thẳng, xuyên mọi thứ | Im 0.15s, mọi vết thương cũ trên địch mở ra cùng lúc, khựng rất mạnh |

### Ngoại hình
**Ba điểm 🔑:** **áo choàng máu** dài chấm đất, viền luôn nhỏ giọt và tự cử động · **dao chặt thịt** bản vuông to · **mặt nạ da khâu**, để hở nụ cười.

| | |
|---|---|
| Khung | Cao lớn, 1,98 đv, vai 0,82, di chuyển êm bất thường |
| Màu | Chủ đỏ thẫm `#8c1c2b` · phụ đen than `#1c171a` · nhấn trắng ngà `#e8dfcf` · da nhợt `#cfa893` |
| Trang phục | Sơ mi trắng xắn tay gọn gàng, cà vạt, tạp dề da dưới lớp áo choàng. Rất sạch, trừ con dao |
| Dao | Dài 1,1 đv, bản 0,45, có lỗ treo, khắc các vạch đếm |
| Khát Máu | Địch càng thấp máu, viền áo choàng càng sáng và càng nhỏ giọt nhiều |
| Thấp máu | Mặt nạ rách một nửa, vẫn cười |

**Mức độ hình ảnh:** kiểu truyện tranh, máu là mảng màu đỏ phẳng, không vẽ nội tạng, không chặt rời thân thể.
**Khác với các tướng gần giống:** Dracula áo choàng dơi, quý tộc, bám người; Cassia thương và bình máu; Zafir săn đêm bằng nanh; Death lưỡi hái. Grimm có **dao vuông, mặt nạ, áo choàng là vũ khí**.
**Lai lịch:** Thành phố Down, **Hội Sát Thủ UKI**. Người khác trong hội giết vì tiền. Với hắn giết người là sở thích, và hắn thích nhất là lúc con mồi biết sợ.
**Thoại:** "Ngươi để lại dấu chân kìa." · Đột Kích: "Suỵt..." · S2: "Đứng yên nào." · S4: "Mạng này, ta lấy." · kết liễu: "Hết vui rồi à?" · thua: "Ngươi... không sợ à?" · Gặp Vesper: "Kẻ bỏ hội. Ta tìm ngươi lâu rồi." · Gặp Số 7: "Số 7. Ngươi từng khá hơn thế này." · Gặp Dracula: "Áo đẹp. Của ta sống đấy."

**🤖 Tự chơi**
- **Mở đầu:** đi vòng ngoài 4.5 đv cho tàng hình, tiến vào từ phía địch không quay mặt tới, Đột Kích ở 4–5 đv.
- **Sau Đột Kích:** S1 ngay khi địch đang chạy *(đường thẳng, khó né)*. S2 dành cho lúc hết hoảng sợ, để hai khống chế không chồng nhau.
- **Xong một chuỗi mà địch còn trên 50% máu:** S3 rút ra, chờ tàng hình lại, đừng đứng đổi đòn.
- **S3:** luôn giữ 1 lượt để thoát, trừ khi địch dưới 35% máu.
- **P** ưu tiên để có thêm một lần Đột Kích; dưới 30% máu thì để chạy.
- **S4** khi địch dưới 40% máu và đang bị khống chế, hoặc khi sát thương đủ giết. Cũng dùng được để né chiêu cuối, vì không thể bị chọn.
- **Theo Dấu Chân Máu** khi mất dấu địch, kể cả địch tàng hình.
- **Mua đồ:** giày Pháp Sư → Kiếm Phù Phép → Dao Nguyệt Thực → Mũ Đại Pháp → Quyền Trượng Hư Không; kích hoạt Đai Tên Lửa.
- **Cấm:** dùng S4 khi địch trên 70% máu; đi thẳng vào mặt địch khi S2 đang hồi.

**🤝 Võ Đài** — Vai Sát thương. Chờ đồng đội mở và đánh địch xuống dưới 70% rồi mới vào. Hạ được một người là có ngay hai lượt S3 cho người còn lại.
**👁 Gặp Grimm** — Đứng tựa lưng vào tường để hắn chỉ tới được từ phía trước. Thấy hắn hiện ra ở 4.5 đv thì ra khống chế **ngay**, trước khi hắn lao. Giữ máu trên 70%: không có dấu chân, hắn cũng chậm và yếu. Trúng một đòn nhỏ là hắn mất tàng hình, nên quét chiêu vùng quanh mình khi nghi ngờ. Dưới 40% máu: giữ lướt ngang cho Đoạt Mệnh, vì nó bay đường thẳng. Mua kháng phép và giảm hồi máu.

---

## 4. Bài thử
**Số 7**
1. Đánh Kéo 3 đòn trúng: Cắt Đứt một lần, +12% Giải Phóng, địch bị khóa kỹ năng 1.5s, giáp ảo về 0.
2. Phi Kéo trúng trọn: tối đa 3 lần Cắt Đứt, nhưng chỉ lần đầu khóa kỹ năng.
3. Ma Đao đánh địch 200 giáp và địch 0 giáp: sát thương bằng nhau. Địch đang giảm 60% sát thương: vẫn bị giảm.
4. 20 mảnh nằm sau lưng địch, P về Kéo: địch chịu 15 mảnh, +9% Giải Phóng.
5. Đổi vũ khí 5 lần: hồi chiêu mỗi bên chạy độc lập.
6. S4: đứng trong vòng không mất máu; bị đẩy ra ngoài thì mất; bị đẩy xuống vực thì chết. Địch đứng trọn cả ba giai đoạn: không quá 65% máu tối đa.
7. Bấm lại Ma Đao Bộ: phân thân đứng 2s, AI địch phải có lúc đánh nhầm.
8. AI: đổi vũ khí ít nhất 4 lần mỗi hiệp dài hơn 20s; đo thời gian đầy Giải Phóng, mong đợi 18–28s.

**Lucy**
1. 60% chí mạng, tốc chạy 4.05: Né = 5 + 12 + 4 = 21%.
2. Lượt né 10s sẵn sàng, trúng Thiên Thạch *(có hất tung)*: chịu đủ, lượt né còn. Trúng đòn không choáng: né, đếm lại 10s.
3. Đứng sát tường, S2: tàng hình không hết. Rời tường quá 1 đv sau 1.5s: hiện.
4. Địch cách 3 đv: thấy "?", không thấy người. Cách 1.5 đv: thấy.
5. S1 từ trong bụi: choáng 1.2s. Bắn trước mặt địch: câm lặng 1s.
6. Đòn Cường Hóa → S3 cạnh địch: có ngay Đòn Cường Hóa thứ hai.
7. Trong S4 gây 1000 lên kẻ bị Đánh Dấu, cấp 3, 250 SMVL: Kết Tích = 300 + 175 + 550 = 1025 trước giáp, rồi áp trần.
8. Nhún liên tục ở mép vực: không bao giờ tự rớt.
9. P cấp tướng 9, 250 SMVL, địch 0 giáp: 98 + 125 = 223. Bấm khi đang tàng hình, hệ số chí mạng ×1.75: 390, và đòn kế vẫn là Đòn Cường Hóa chí mạng. Đâm trượt: vẫn tàng hình.
10. AI: tỉ lệ đòn đầu tiên mỗi lần giao tranh xuất phát từ tàng hình ít nhất 50%.

**Grimm**
1. Địch gần nhất cách 6 đv trong 1s: Grimm tàng hình. Địch bước vào 4.5 đv: thấy. Đang tàng hình thật nhờ P, địch cách 1 đv: không thấy.
2. Địch 75% máu: không có dấu chân. 60%: có. Địch tàng hình ở 50% máu: vẫn có dấu, trễ 0.5s.
3. Địch thấp máu nhất còn 40%: Grimm +18% sát thương, +15% tốc chạy. Còn 5%: +25% và +20% *(chạm trần)*.
4. Đột Kích hai lần trong 6s lên một người: chỉ lần đầu hoảng sợ, lần sau chậm 30%. Địch sát vực: chạy tới mép rồi dừng.
5. S1 cấp 5, 400 SMPT, địch đầy máu, 0 kháng phép, không hiệu ứng xấu: 245 + 300 = 545, hồi 82. Địch đang choáng, S3 cấp 5: 643.
6. Kết liễu khi S3 còn 0 lượt: có ngay 2 lượt. Đồng đội ra đòn cuối: không hồi.
7. S4 cấp 3, 400 SMPT, địch 3000 máu tối đa còn 1200: 300 + 180 + 612 = 1092 sát thương chuẩn. Địch đầy máu: 480.
8. S4 bay qua vực, cuối đường không có sàn: dừng ở mép gần nhất trên đường bay.
9. Đòn thường lên địch 200 giáp, 0 kháng phép: không bị giảm.
10. AI: ít nhất 70% lần vào giao tranh mở bằng Đột Kích; tỉ lệ hạ gục bằng S4 khi địch trên 60% máu phải gần bằng 0.
