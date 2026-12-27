# ĐỢT 5 — ẢO THUẬT VÀ LỪA LỌC: Alice, Mirage, Luca, Dahlia, Joker, Kip

> Tài liệu ý tưởng, **không có code**. Luật chung: `THIET_KE_TONG.md`. Luật AI chung: `AI_CHIEN_DAU.md`.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều (chiêu cuối là cấp 1 tới 3). "Hồi 7→5 · 40" là hồi chiêu giây và mana. Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Khiên và hồi máu ghi "+5% máu tối đa" là máu tối đa của **người nhận**.
> Cột Tài nguyên chỉ ghi "Mana" mà không có số: xạ thủ, sát thủ, đấu sĩ dùng 320 +40; pháp sư dùng 400 +48.
> Mọi con số là khởi điểm, chưa đấu thử.
> **Luật ảo ảnh chung:** ảo ảnh trông giống hệt bản thật với phe địch; phe mình thấy mờ 60%. Ảo ảnh không bao giờ có thanh hồi chiêu, và **bóng dưới chân nhạt hơn**: đó là dấu để người xem tinh mắt và AI Khó nhận ra. AI Dễ và Vừa bị lừa theo tỉ lệ 70% và 45%.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Alice** | Sát Thủ PT | 1400 +160 | 52 +2.8 | 24 +3.6 | 30 +1.5 | 0.66 +1.8% | 3.5 | 5.5 | Mana, Náo Nhiệt 100 | `#d070ff` |
| **Mirage** | Sát Thủ PT | 1380 +160 | 52 +2.8 | 24 +3.6 | 30 +1.5 | 0.65 +1.6% | 3.45 | 5.2 | Náo Nhiệt 100 | `#c9a0ff` |
| **Luca** | Đấu Sĩ PT | 1500 +168 | 56 +3.0 | 30 +3.8 | 32 +1.7 | 0.72 +2.5% | 3.6 | 1.7 | Mana, Náo Nhiệt 100 | `#ff4a7a` |
| **Dahlia** | Sát Thủ PT | 1400 +160 | 54 +2.9 | 26 +3.6 | 31 +1.6 | 0.72 +2.5% | 3.5 | 5.0 | Mana | `#c040ff` |
| **Joker** | Pháp Sư Dồn Dame | 1380 +160 | 52 +2.8 | 24 +3.6 | 30 +1.5 | 0.66 +1.8% | 3.4 | 5.2 | Mana | `#ffd24a` |
| **Kip** | Sát Thủ VL | 1450 +165 | 60 +3.4 | 28 +3.6 | 31 +1.5 | 0.75 +3% | 3.7 | 1.4 | 3 Điểm Hư Không | `#7a6aff` |

---

## 1. ALICE — Ảo thuật gia
*Đánh nhầm ảo ảnh thì nổ, quay lưng thì bị đâm. Bạn diễn ngầm của Luca.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Náo Nhiệt** | — | Thanh 0–100. Đòn thường trúng +6 Náo Nhiệt, ảo ảnh bị phá +25. **Pháo Giấy:** ảo ảnh chết vì **bất cứ lý do gì** (bị phá, hết giờ, bị thay) thì nổ 1.8 đv: 40 +8/cấp +25% SMPT, chậm 35% 1.5s. **Bắt Chước:** mỗi 3s một ảo ảnh tự dùng **S1 hoặc S2 bản thường** lên địch trong tầm, 15% sát thương, không có thưởng Náo Nhiệt. **Đòn Phép:** mỗi đòn thường thêm 8 +1/cấp +12% SMPT. Đánh từ sau lưng: ×2.5 |
| S1 | **Phi Dao** | 7→5 · 45 | Dao 7 đv: 70→210 +55% SMPT. Có 15 Náo Nhiệt: **tỏa 360°** 8/10/12/14/16 dao, mỗi dao 60% sát thương, một địch trúng tối đa 2 dao |
| S2 | **Lướt Đâm** | 12→9 · 50 | Lướt 4 đv: 70→190 +50% SMPT, từ sau lưng ×1.4. Có 25 Náo Nhiệt: tàng hình 1.2s, để lại ảo ảnh; đâm từ sau lưng ×1.7 và **choáng 0.6s** |
| S3 | **Ảo Ảnh** | 14→10 · 55 | Tạo ảo ảnh chạy về phía địch 8s (máu 25%), Alice tàng hình 1s và lướt nhẹ 2 đv. Có 50 Náo Nhiệt: **đổi chỗ với địch** trong 7 đv, 4→7 ảo ảnh vây nó, chậm 30%, 2s sau chúng chạy loạn; Alice tàng hình 1.5s |
| S4 | **Rực Rỡ, Vui Nào!** | 100/85/70 · 100 | **Ba tiết mục, mỗi lần dùng ra một** (bảng dưới). AI tự chọn theo tình huống; người chơi chọn sẵn được một tiết mục trước hiệp |
| P | **Tẩu Thoát** | 14 | Đổi chỗ với ảo ảnh xa địch nhất |

**Luật ảo ảnh của Alice**
- Ảo ảnh dùng S2 thì lướt thật tới địch, nên không phân biệt được bằng cách nhìn ai đứng yên. Chiêu bắt chước không choáng, không tàng hình.
- Một địch nhận tối đa **3** chiêu bắt chước mỗi giây. Nhiều vụ nổ cùng trúng trong 1s: vụ thứ hai trở đi 40%. Chậm không cộng dồn.
- Trong Vạn Biến, ảo ảnh vẫn làm theo Alice với 30% và vẫn tự bắt chước như trên.

### S4 — Rực Rỡ, Vui Nào!: ba tiết mục
| Tiết mục | AI chọn khi | Tác dụng |
|---|---|---|
| 🎪 **Chương Trình Thoát Hiểm** | Dưới 40% máu và có địch trong 6 đv | 6/8/10 Alice chạy tán loạn 4s, Alice thật **tàng hình 3s**, +50% tốc chạy, hồi 12/16/20% máu tối đa. +40 +8/cấp SMPT trong 5s. Hết 4s mọi ảo ảnh cùng nổ |
| 🎁 **Hộp Mạo Hiểm** | Bị áp sát hoặc có địch trong 6.5 đv | Ném dao đánh dấu địch, rồi **tự chui vào hộp 1.5s**. **Địch đánh trúng hộp:** đổi chỗ, địch bị nhốt thay, nhận gấp đôi sát thương đòn đó (ít nhất 300/450/600 +100%, tối đa 600/900/1200 +150% SMPT), **đẩy 2.5 đv**, choáng 1s. **Không ai đánh:** Alice hiện sau lưng kẻ bị đánh dấu, kiếm đâm 420/630/840 +130% SMPT, choáng 1.2s |
| 🃏 **Vạn Biến** | Từ 2 chiêu đang hồi và địch còn trên 50% máu | **Mọi chiêu hồi ngay**, Náo Nhiệt tràn lên **200**. Trong 6/8/10s: +60 +10/cấp SMPT; ảo ảnh nổ mạnh hơn 50%, choáng 0.5s (mỗi địch 3s); mỗi lần Alice dùng S1 hoặc S2, **mọi ảo ảnh làm theo** với 30% sát thương |

- Hộp: chỉ **đòn đơn** của tướng tính là trúng hộp; vùng cháy, độc, vật triệu hồi thì không. Alice trong hộp không nhận sát thương, không bị đẩy.
- Đổi chỗ luôn đặt cả hai lên sàn. Kẻ bị nhốt vẫn bị đẩy xuống vực được.
- Hết Vạn Biến, Náo Nhiệt trên 100 mất phần dư.

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Khán Giả:** ảo ảnh bị phá +35 | **Sắc Lẹm:** S1 xa, nhanh hơn 25% | **Bền Bỉ:** ảo ảnh máu +50% |
| **6** | **Bẫy Hoa Lửa:** ảo ảnh nổ mạnh +40%, choáng 0.4s | **Khói Ảo Thuật:** đổi chỗ thả khói chậm 40% | **Hoán Vị:** S1 trúng, dùng lại để hiện chỗ dao |
| **9** | **Bồ Câu:** S2 thả đàn chim câm lặng 0.8s | **Phản Kích:** ảo ảnh bị phá đâm trả một nhát | **Chân Thực:** ảo ảnh đánh thường 30% sát thương, chiêu bắt chước 25% |
| **12** | **Phân Thân:** giữ 3 ảo ảnh, P hồi 6s | **Nụ Cười:** ảo ảnh nổ trúng giảm 8s hồi S4 | **Đổi Mạng:** đòn chí tử thì đổi mạng với 1 ảo ảnh đang sống, còn 10% máu (1 lần mỗi hiệp) |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S1 | Lá bài lật thành dao | Dao tím hồng xoay | Bụi kim tuyến |
| S2 | Nhún chào | Áo choàng quét qua | Từ sau lưng: hoa giấy đỏ |
| S3 | Mũ úp xuống sàn | Alice thứ hai bước ra | Đổi chỗ: hai người thành hai làn khói đổi màu |
| Ảo ảnh vỡ | — | Phồng như bóng bay | "Bụp", chữ "BỊ LỪA RỒI!" |
| S4 Thoát Hiểm | Búng tay, pháo khói | Mười Alice túa ra từ một chiếc mũ | Mỗi người chạy một kiểu ngốc nghếch |
| S4 Hộp | 0.3s, trống dồn, dao dính ruy băng vào địch | Hộp sọc tím sập quanh Alice, lắc lư mời gọi | Bị đánh: nắp bật, địch ở trong. Không ai đánh: hộp rỗng, kiếm cắm từ sau lưng, pháo giấy |
| S4 Vạn Biến | Tung cả bộ bài lên trời | Đèn sân khấu đủ màu, thanh Náo Nhiệt phát sáng tràn ra ngoài | Mọi ảo ảnh cùng vung tay một nhịp |

**🤖 Tự chơi** — Cự ly 5 đv, **luôn có 1 ảo ảnh** trên sân. Chuỗi: S3 → chờ địch quay sang ảo ảnh → S2 sau lưng → S1. Đủ 50 Náo Nhiệt và địch đứng ở vị trí tốt hơn mình (giữa sân) còn mình sát mép: **đổi chỗ**. **S4 theo bảng trên.** Thích nhất là Hộp ngay lúc địch cận chiến **đang vung đòn lớn**. Vạn Biến chỉ khi đã xả ít nhất 2 chiêu và có từ 1 ảo ảnh trên sân; dùng xong thì S3 → S1 → S2 liền tay. P là *Thoát*. Cấm: P khi ảo ảnh đứng gần địch hơn mình.
**👁 Gặp Alice** — Không đánh cận chiến vào ảo ảnh; phá từ xa. Đánh kẻ **đang ra chiêu**. **Thấy hộp sọc tím: đừng đánh vào**, đừng đứng quay lưng ra vực; cứ 1.5s thì lướt hoặc bật khiên vì Alice sẽ hiện sau lưng kẻ có ruy băng. Có thể ném đòn yếu nhất vào hộp để lĩnh ít sát thương trả lại. Đèn sân khấu bật (Vạn Biến): lùi và phá ảo ảnh từ xa. Thanh Náo Nhiệt trên 50: đừng đứng giữa sân trong khi Alice ở mép.

---

## 2. MIRAGE — Bậc thầy hoán vị
*Đặt hộp, găm dao, đổi chỗ. Ba bước đúng thứ tự là một đòn kết liễu.*

| Ô | Chiêu | Hồi · Náo Nhiệt | Tác dụng |
|---|---|---|---|
| NT | **Hiện Diện** | — | Tự hồi 5 Náo Nhiệt mỗi giây. Đòn thường găm Ảo Ấn 5s; chiêu trúng kẻ có ấn nổ 25 +5/cấp +20% SMPT. **Đòn Phép:** mỗi đòn thường thêm 5 +1/cấp +10% SMPT. Đòn kế sau khi lướt hoặc đổi chỗ: 40 +7/cấp +55% SMPT |
| S1 | **Tàn Ảnh** | 13→10 · 20 | 1.2s không thể bị chọn, lướt 3 đv, để ảo ảnh chỗ cũ. Lướt xuyên địch: găm dấu, 2s sau nổ 60→180 +40% SMPT |
| S2 | **Phi Dao Hoán Vị** | 11→8 · 25 | Dao 8 đv: 60→180 +45% SMPT, cắm 3s. Bấm lại: **đổi vị trí** với nạn nhân, choáng 0.6s |
| S3 | **Hộp Tử Thần** | 14→10 · 30 | Đặt vùng 3 đv trong 7 đv, sau 2s nổ: 110→310 +85% SMPT, choáng 0.9s |
| S4 | **Phân Thân Hoàn Hảo** | 110/95/80 · 50 | Tạo một Mirage thứ hai **tự chiến đấu độc lập** trong 10/12/14s, **85% hiệu quả**, dùng được đánh thường, S1, S2, S3 với hồi chiêu riêng, không tốn Náo Nhiệt. Máu 60/70/80% máu tối đa của Mirage. Bấm lại (mỗi 3s): đổi chỗ với nó. Luật bên dưới |
| P | **Biến Ảnh** | 12 | Tạo ảo ảnh đứng yên 6s; đã có thì đổi chỗ với ảo ảnh an toàn nhất |

**Luật Phân Thân Hoàn Hảo**
- 85% tính cho sát thương, choáng và quãng đẩy; Đòn Phép và Ảo Ấn cũng 85%. Nó có AI đầy đủ của Mirage, tự đặt hộp và đổi chỗ. Mới hiện ra: mọi chiêu của nó sẵn sàng.
- **Hai người chung một mưu:** phân thân ưu tiên đứng phía bên kia địch. Dao của người này đổi chỗ được vào **hộp của người kia**.
- Vừa bị choáng bởi một người thì choáng của người kia trong 2s chỉ còn nửa thời gian.
- Phân thân nhận thêm 15% sát thương. Mirage gục thì nó vỡ. Hiệu ứng trang bị khi đánh trúng tính 50%, trang bị kích hoạt và phép bổ trợ thì nó không dùng.

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Thăng Hoa:** hồi 7 mỗi giây | **Tầm Xa:** dao 10 đv | **Rắn Rỏi:** ảo ảnh +50% máu |
| **6** | **Câm Lặng:** đổi chỗ câm lặng 0.8s | **Nổ Kép:** S3 để khói chậm 40% 2.5s | **Rộng Mở:** S1 lướt 4.5 đv |
| **9** | **Gương Phản Đạn:** trong S1 phản đạn nhỏ | **Vụ Nổ:** phân thân hết giờ nổ 3 đv, 150 +50% SMPT | **Ảo Ấn:** nổ ấn giảm 1s hồi S1, S2 |
| **12** | **Song Phân Thân:** S4 tạo 2, mỗi con 50% hiệu quả | **Thoát Hiểm:** dưới 25% máu tàng hình 1.5s, lùi 4 đv (1 lần mỗi hiệp) | **Vĩnh Hằng:** +15 tăng tốc chiêu |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | Người tách thành 3 lớp gương | Trượt như phản chiếu | Mảnh gương cắm trên địch |
| S2 | Dao soi mặt địch | Dao gương bay | Bấm lại: **búng tay**, hai người đổi chỗ qua khung gương |
| S3 | Hộp quà đen hiện, kim đồng hồ quay | Nơ siết dần 2s | Nổ mảnh kính tím, khựng mạnh |
| S4 | Bước ra khỏi gương | Hai Mirage làm động tác đối xứng | Phân thân vỡ như kính |

**🤖 Tự chơi** — Cự ly 5 đv. **Chuỗi bắt buộc: S2 trúng → S3 đặt dưới chân mình → lùi nhẹ, bấm lại S2 lúc hộp còn 0.4s** → địch đứng đúng tâm hộp. Ở sàn vực: đứng sát mép rồi đổi chỗ, sau đó dùng Sóng Xung Lực. S1 để né. S4 khi S2 và S3 vừa dùng xong, để phân thân tung tiếp một chuỗi nữa; đứng hai phía của địch, đổi chỗ khi địch quay sang đánh mình. Cấm: đổi chỗ khi địch đang đứng trong hộp.
**👁 Gặp Mirage** — Dính dao thì **đi ngay về phía không có hộp**, và chuẩn bị lướt lúc bị đổi. Hộp hiện dưới chân Mirage nghĩa là nó dành cho bạn. Hai Mirage: cả hai đều đau thật, nên lùi hoặc dồn chết **phân thân** trước vì nó mỏng hơn. Hộp có thể của người này, dao của người kia.

---

## 3. LUCA — Ngôi sao cải trang
*Tạo dáng để lừa đòn, rồi mặc luôn áo của đối thủ. Cặp đôi sân khấu với Alice.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Sân Khấu Náo Nhiệt** | — | Đòn trúng +5, chiêu trúng +10, lừa đòn +20. Mỗi 10 điểm: +1% tốc chạy, +2% sát thương. **Đòn Phép:** mỗi đòn thường thêm 10 +2/cấp +18% SMPT. Đang đứng trong Sân Khấu: ×1.4 |
| S1 | **Sân Khấu Mở Ra** | 16→12 · 50 | Vùng 5 đv 5s. Trong vùng, S1 thành **Bước Nhảy**: 25 mana, hồi 1.2s, lướt 2.5 đv, 35→95 +25% SMPT |
| S2 | **Rọi Vào Tôi!** | 14→10 · 45 | Tạo dáng 1.2s: đòn đầu tiên bị vô hiệu, Luca hiện sau lưng kẻ đánh, câm lặng 1s, 70→190 +50% SMPT |
| S3 | **Hoán Vị Ảnh Hồng** | 12→9 · 50 | Để đóa hồng 5s rồi lao 4.5 đv: 70→190 +50% SMPT, choáng 0.6s. Bấm lại: về đóa hồng |
| S4 | **Cải Trang Tuyệt Đỉnh** | 90/75/60 | Cần 100 Náo Nhiệt, tiêu hết. Lá bài 8 đv: 300/450/600 +100% SMPT; hóa thành nạn nhân **16/20/24s** và **hồi 15/20/25% máu tối đa**: dùng S1–S3 của nó ở cấp S4 tương ứng (3/4/5), sát thương theo chỉ số cao hơn của Luca. **2s đầu bấm lại: đổi chỗ với nạn nhân.** Hồi chiêu S4 bắt đầu khi hết cải trang |
| P | **Đổi Bộ Chiêu** | 1 | Chỉ khi cải trang: lật giữa hai bộ chiêu |

Nạn nhân có nhiều dạng (Galo, Victoria, Chrono & Neo, Tsukiyo): lấy bộ chiêu của dạng đang dùng lúc trúng bài. Phù thủy thì lấy bộ **thiếu nữ**. Không sao chép robot, Oktava hay lính.

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Cuồng Nhiệt:** đòn thường +8 | **Vạt Áo:** S2 thành công +30% tốc chạy 2s | **Gai Góc:** Bước Nhảy gây chảy máu |
| **6** | **Chói Mắt:** S2 thành công làm mù 1s | **Hồng Vĩnh Cửu:** đóa hồng 8s | **Bão Tố:** mỗi Bước Nhảy liên tiếp +10%, tối đa 3 |
| **9** | **Mở Rộng:** sân khấu 6.5 đv | **Lật Tẩy:** đổi chỗ bằng S4 thì choáng nạn nhân 0.8s | **Nổ Tung:** về đóa hồng để vụ nổ 60 +10/cấp |
| **12** | **Đạo Diễn:** được dùng **1 lần chiêu cuối** của nạn nhân, 60% sức mạnh | **Tử Thần:** Bước Nhảy miễn phí mana | **Đào Thoát:** dưới 10% máu tàng hình 1.2s, lùi 4 đv (1 lần mỗi hiệp) |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | Vỗ tay hai cái | Sàn gỗ, đèn hồng mở ra | Bước Nhảy: cánh hoa thép |
| S2 | Hất tóc, **đèn rọi**, đứng im rất lố | Bị đánh: vỡ thành búp hoa | Hiện sau lưng, chạm vai địch |
| S3 | Hôn đóa hồng | Lao, vệt cánh hoa | Địch xoay vòng vì choáng |
| S4 | Lá bài mạ vàng có mặt địch | Màn sân khấu che 0.3s | Mở ra: hình địch nhưng **đeo nơ hồng**, để người xem phân biệt |

**🤖 Tự chơi** — Mở S1 ở giữa sân rồi đánh trong vùng. S2 bật khi địch **sắp vung đòn đơn mạnh**, không bật trước loạt đòn nhỏ. S3 lao vào, giữ lượt về để thoát. Đủ 100 thì S4 ngay nếu bộ chiêu địch hợp cận chiến; đổi chỗ khi mình sát mép còn nạn nhân ở giữa sân, hoặc nạn nhân cách trên 4 đv. Hai bộ chiêu hồi riêng: **xả hết bộ mượn rồi P về bộ Luca**, xả tiếp, lại P sang; đừng dùng một bộ suốt 16s. Khi cải trang, dùng sổ tay 🤖 của tướng đó. Cấm: S2 khi địch chỉ còn đánh thường tầm xa yếu.
**👁 Gặp Luca** — Đèn rọi: ném **đòn yếu nhất** từ xa để phá thế, hoặc chờ 1.2s. Ra khỏi sân khấu 5 đv. Thanh sắp đầy 100: giữ chiêu né cho lá bài, và đừng đứng gần mép mà để Luca ở giữa. Đã bị cải trang: 16s trở lên là quá lâu để chờ, hãy đánh như gặp **chính tướng mình** cộng thêm bộ Luca.

---

## 4. DAHLIA — Thược dược đen
*Kẻ săn ảo thuật gia: câm lặng, đầu độc, và lấy luôn quân của bạn.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Phấn Đen** | — | Đòn và chiêu gắn 1 tầng Độc (tối đa 5, 5s): mỗi tầng 4 +0.8/cấp +2% SMPT mỗi giây. **Đủ 5 tầng: Câm Lặng 1s** (mỗi mục tiêu 8s). **Xác Rối:** rối nào của Dahlia chết, dù bị phá, hết giờ hay tự nổ, đều nổ 1.8 đv: 40 +8/cấp +25% SMPT và để lại **vùng độc** 1.8 đv 3s, mỗi giây 1 tầng, chậm 15%. **Đòn Phép:** mỗi đòn thường thêm 8 +1/cấp +12% SMPT. Địch đang câm lặng: ×2 |
| S1 | **Cánh Hoa Độc** | 7→5 · 45 | 3 cánh quạt 7 đv, mỗi cánh 35→95 +25% SMPT và 1 tầng; cánh thứ hai trở đi trên cùng mục tiêu 50% |
| S2 | **Đoạt Rối** | 14→10 · 50 | Chọn một **ảo ảnh, lính, ụ, thú** của địch trong 7 đv: cướp thành **Rối Đen** 8s, giữ chỉ số của nó. Vật lớn như T-Zero tự hành, Oktava, phân thân S4 của Mirage: chỉ 3s, rồi trở lại chủ cũ. **Chọn tướng địch:** kéo ra một rối mang hình nó, 8s, có **10% mọi chỉ số** của nó. Tối đa 2 Rối Đen |
| S3 | **Bước Màn Nhung** | 13→10 · 50 | Lướt 4 đv, để lại **Rối Bản Thân** ở chỗ cũ 5s, Dahlia tàng hình 0.5s. **Bấm lại:** đổi vị trí với rối. Đòn kế +60→140 +30% SMPT và 2 tầng |
| S4 | **Hạ Màn** | 90/75/60 · 100 | Rèm đen quanh địch trong 7 đv, sau 0.6s: 400/600/800 +125% SMPT, câm lặng 1/1.1/1.2s; mọi rối lao vào nổ, mỗi con thêm 15%, tối đa 4 con. Sau đó địch còn **dưới 15% máu bị kết liễu**. Kết liễu được thì S1, S2, S3, P hồi ngay |
| P | **Rối Truy Vết** | 14 | Thả **2 Rối Bản Thân** chạy thẳng về trước, thấy địch trong 5 đv thì lao vào, tối đa 3.5s. Chạm địch là nổ như Xác Rối |

**Luật rối**
- **Rối Đen từ tướng** biết **giữ khoảng cách**: đứng cách địch 3–4.5 đv, lùi khi địch tới gần, đánh thường tầm 5 đv. Đòn của nó gắn 1 tầng Độc mỗi 2s.
- **Rối Bản Thân** giống hệt Dahlia, **không theo luật "bóng nhạt hơn"** ở đầu file: cùng máu hiển thị, cùng bóng chân, dáng chạy và cả động tác giả vung quạt. Dấu duy nhất: **không có cánh hoa rơi sau bước chân**. Máu thật 1, chạm đòn nào cũng vỡ. AI bị lừa: Dễ 85%, Vừa 65%, Khó 35%.
- **Mẹo của S3:** tàng hình 0.5s che khoảnh khắc đổi chỗ. Bấm lại trong 0.5s đó thì không có hiệu ứng gì để địch thấy: địch tưởng Dahlia đã lướt đi, thật ra Dahlia đang đứng ở chỗ cũ. Đổi chỗ không làm lộ tàng hình.
- Đổi chỗ không được khi rối đã vỡ. Đổi về chỗ đã sập thành vực: ra mép an toàn gần nhất.
- Một địch chỉ nhận 1 tầng mỗi giây từ mọi vùng độc. Nhiều Xác Rối cùng trúng trong 1s: vụ thứ hai trở đi 50%.

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Phấn Dày:** độc +30% | **Cánh Dài:** S1 xa 8.5 đv | **Nhung Êm:** S3 +25% tốc chạy 2s |
| **6** | **Khóa Môi:** câm lặng kéo dài 1.4s | **Truy Vết Đông:** P thả 3 rối | **Gương Vỡ:** ảo ảnh địch gần 3 đv tự nhận 2 tầng độc và lộ là giả |
| **9** | **Rút Nhựa:** địch 5 tầng, Dahlia hồi 1% máu mỗi giây | **Màn Kịch Dài:** Rối Bản Thân của S3 đổi chỗ được 2 lần | **Héo Úa:** kẻ trúng độc giảm 30% hồi máu |
| **12** | **Vườn Đen:** S4 để vườn hoa 3 đv 4s, mỗi giây 1 tầng | **Chủ Rạp:** Rối từ tướng có 18% chỉ số, tối đa 3 Rối Đen | **Tàn Nhẫn:** kẻ đang câm lặng nhận +15% sát thương |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường, S1 | Quạt nhung mở | Cánh thược dược đen viền tím | Cánh hoa mọc trên người địch, đủ 5 thành một bông nở trước miệng: câm lặng |
| S2 | Ngón tay móc dây | Dây rối tím cắm vào vật | Vật đổi màu đen tím, đầu gục rồi ngẩng |
| S3 | Kéo rèm ngang người | Rèm khép, mở ở chỗ khác; ở chỗ cũ một Dahlia vẫn phe phẩy quạt | Đổi chỗ trong lúc tàng hình: **không có hiệu ứng** |
| P | Hất hai cánh quạt | Hai Dahlia bước ra từ hai bên, chạy thẳng | Vỡ thành phấn đen, vũng độc tím nở trên sàn |
| S4 | 0.6s, nhạc ngừng, đèn tắt | Rèm đen sập bốn phía | Khựng cực mạnh, một bông hoa đen nở giữa màn hình |

**🤖 Tự chơi** — Cự ly 4.5–5 đv. Chuỗi: S1 → đánh thường tới 4 tầng → **S3 đúng lúc địch định dùng chiêu lớn** để ra tầng 5, câm lặng nó → S4. Gặp phe triệu hồi hoặc ảo ảnh: S2 cướp ngay vật nguy hiểm nhất; không có thì S2 lên tướng. **P trước, S3 sau**: ba Dahlia cùng chạy, địch phải đoán. Đổi chỗ ngay trong 0.5s khoảng một nửa số lần, để địch không bắt bài. S4 khi địch dưới 45% máu và có từ 2 rối. Cấm: để tầng 5 nổ khi địch vừa dùng hết chiêu.
**👁 Gặp Dahlia** — Có 4 cánh hoa: **dùng chiêu ngay** hoặc lùi 5s cho tan. Tướng triệu hồi: tự hủy vật sắp bị cướp. Nhiều Dahlia: tìm người **có cánh hoa rơi theo bước chân**. Phá rối từ xa, đừng đứng trong vũng tím. Dưới 35% máu mà đèn tắt: lướt ra khỏi rèm ngay.

---

## 5. JOKER — Nữ quái bài bịp
*Trong tay luôn có một lá. Lá gì thì cả hai cùng thấy, nhưng bao giờ ném thì chỉ Joker biết.*

| Ô | Chiêu | Hồi · Mana | Tác dụng |
|---|---|---|---|
| NT | **Bịp Bợm** | — | Luôn giữ 1 lá (hiện trên tay). 15% chiêu nhân đôi. Gắn đủ 2 lá đỏ và 2 lá đen lên cùng địch trong 8s: choáng 1.1s. **Đòn Phép:** Đòn kế sau khi ném bài (mỗi 2s): 25 +5/cấp +40% SMPT |
| S1 | **Phi Bài** | 6→4 · 45 | Ném lá đang giữ 7 đv: 65→185 +50% SMPT và hiệu ứng: ♠ +40% sát thương · ♣ trói 0.7s · ♦ nổ 2 đv · ♥ hồi 40→120 · 🃏 đổi chỗ với mục tiêu. Rút lá mới |
| S2 | **Rút Bài** | 9→7 · 40 | Rút 2 lá, dùng lá tốt hơn ngay lên địch trong 6 đv (70% sức mạnh), giữ lá kia |
| S3 | **Tráo Bài** | 11→8 · 40 | Lướt 3 đv, đổi lá đang giữ |
| S4 | **Ván Cờ Đổi Chiều** | 90/75/60 · 100 | Tung hộp bài lên trời, 0.5s sau lật **một trong năm lá** lên địch trong 7 đv. Bảng bên dưới |
| P | **Mượn Tý Nha!** | 25 | Dùng bản sao phép bổ trợ địch vừa dùng trong 8s qua, 70% hiệu lực |

### S4 — Ván Cờ Đổi Chiều: năm lá
| Tỉ lệ | Lá | Tác dụng |
|---|---|---|
| **45%** | 🌟 **Toàn Năng** | Mọi chất cùng lúc: 420/630/840 +130% SMPT, trói 1s, nổ lan 2.5 đv một nửa sát thương, Joker hồi 10/13/16% máu tối đa |
| **30%** | 💣 **Đại Bác Bài** | Đường 10 đv rộng 2 theo hướng ngắm: 550/800/1050 +160% SMPT, **đẩy 3 đv**. Bước ngang né được |
| **20%** | ♻️ **Tráo Sinh Mệnh** | Đổi **% máu** với địch, mỗi bên thay đổi tối đa 30 điểm %. Joker đang cao máu hơn thì lá này tự đổi thành Toàn Năng |
| **4.8%** | 😱 **Cơn Ác Mộng** | Choáng 2.5s, kẻ trong 3 đv quanh nó 1.5s, và 300/450/600 +90% SMPT |
| **0.2%** | 💀 **Thần Chết Bịp Bợm** | **Kết liễu ngay**, bất kể máu và khiên. Món đồ và chiêu cứu mạng vẫn cứu được |

- Lá lật ra giữa sân trong 0.4s cho cả hai cùng thấy, rồi mới có tác dụng. Địch lướt ra ngoài 9 đv trong lúc đó thì thoát, trừ Tráo Sinh Mệnh và Thần Chết.
- Tráo Sinh Mệnh không giết ai và không tính là hồi máu, nên giảm hồi máu không ảnh hưởng.

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Nhanh Tay:** S1 nhanh, xa hơn 25% | **Trộm Vặt:** mỗi hiệp +150 vàng | **Bích Độc:** ♠ +30% lên kẻ dưới 40% máu |
| **6** | **Tép Ngạt:** ♣ thêm 0.3s | **Phi Ba Lá:** S1 thành 3 lá quạt, lá phụ 30% | **Bài Ảo:** S3 để hình nhân 3s, vỡ thì chậm 40% |
| **9** | **Vô Tận:** nhân đôi 25% | **Điêu Luyện:** S2 chọn trong 3 lá | **Đạo Tặc:** dùng P xong +20% sát thương 3s |
| **12** | **Gian Lận:** S4 không còn ngẫu nhiên: trên 35% máu ra Toàn Năng, dưới ra Tráo Sinh Mệnh | **Thần Bài:** 🃏 xuất hiện gấp ba | **Sinh Tử:** dưới 35% máu, S4 có **25%** ra Cơn Ác Mộng và **1%** ra Thần Chết, lấy bớt từ Toàn Năng |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | Lá bài xoay trên ngón, mặt lá thấy rõ | Lá bay để vệt chất bài | Mỗi chất một hình: gươm, dây leo, pháo, tim, hai mặt nạ |
| S2 | Xòe quạt bài | Rút, ném một lá | Lá kia nhét vào tay áo |
| S3 | Gấp bài | Người thành đống bài bay | Ghép lại |
| S4 | Tung bộ bài lên trời, đứng hình 0.4s | Một lá khổng lồ rơi, lật mặt | Đúng hình kết quả, khựng cực mạnh |

**🤖 Tự chơi** — Cự ly 5 đv. Lá tốt cho lúc này thì ném: ♣ khi địch định chạy hoặc tụ chiêu, ♠ để kết liễu, ♥ khi dưới 60%, 🃏 **khi mình sát mép và địch ở giữa sân**. Lá không hợp thì S3 tráo hoặc ném đại nếu không nguy hiểm. S4 khi mình dưới 45% máu mà địch cao hơn (Tráo và Ác Mộng đều lật kèo), hoặc địch dưới 40%. Xoay mặt để đường Đại Bác hướng ra tường hoặc vực. Cấm: ném 🃏 khi mình đang ở vị trí tốt.
**👁 Gặp Joker** — **Nhìn lá trên tay.** ♣ thì giữ khoảng cách trên 7 đv, 🃏 thì đừng đứng ở giữa sân lúc nó sát mép. Đừng dùng phép bổ trợ khi P của nó sẵn sàng mà không gấp.

---

## 6. KIP — Kẻ trượt không gian
*Ba điểm hư không, ba lần biến mất.*

| Ô | Chiêu | Hồi | Tác dụng |
|---|---|---|---|
| NT | **Gia Tốc** | — | 3 Điểm Hư Không, hồi 1 điểm mỗi 6s. Sau dịch chuyển: +15% tốc chạy 2s, đòn kế +25% sát thương |
| S1 | **Vết Nứt** | 1.5, tốn 1 điểm | Dịch chuyển 5 đv, để vết nứt 3s. Bấm lại: về vết nứt, choáng 0.3s quanh đó (1 lần) |
| S2 | **Phi Đao Tọa Độ** | 10→7 | Dao 9 đv: 70→190 +60% SMVL. Trúng địch, bấm lại trong 3s: hiện sau lưng, 40→100 +40% SMVL, chậm 40% 1s. Trúng tường hoặc cột: thành điểm neo 5s |
| S3 | **Vòm Xoáy** | 14→10, tốn 1 điểm | 1.8s nuốt mọi đạn trong 2.5 đv; hết giờ nổ 70→190 +50% SMVL, **đẩy 2.5 đv** |
| S4 | **Trốn Tìm** | 100/85/70 | Kết giới 7 đv trong 6s: S1 miễn phí, hồi 1s; mỗi lần dịch để tàn ảnh nổ 85/125/165 +35% SMVL. **Hết giờ còn trong kết giới:** chém kẻ gần nhất 200/300/400 +80% SMVL. Ra khỏi kết giới thì tắt |

| Cấp | Nhánh 1 | Nhánh 2 | Nhánh 3 |
|---|---|---|---|
| **3** | **Hư Ảo:** tối đa 4 điểm | **Tốc Hành:** +8% tốc chạy | **Xuyên Dày:** S1 7 đv, qua mọi vật cản |
| **6** | **Điểm Mù:** hiện sau lưng luôn chí mạng | **Nuốt Đạn:** mỗi viên hồi 20 +3/cấp +0.8% máu tối đa | **Nổ Chậm:** vết nứt tan nổ 60 +8/cấp |
| **9** | **Khe Nứt Bất Tận:** điểm hồi 4.5s | **Vết Cắt:** đòn sau dịch xuyên 40% giáp | **Đổi Pha:** dịch chuyển xóa làm chậm |
| **12** | **Vô Ảnh:** kết giới 9s | **Nghịch Trọng Trường:** mở S4 hất tung địch trong 4 đv 0.7s | **Phản Xạ:** đòn đầu tiên mỗi hiệp nhận vào bị vô hiệu |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| S1 | 0.05s, người vỡ ô vuông | Khe tím mở, bước qua | Khe cũ còn rung |
| S2 | Dao xoay ngược | Vệt lưới tọa độ | Hiện sau lưng, vệt chém tím |
| S3 | Hai tay ép lại | Cầu đen bẻ cong hình nền | Đạn xoắn vào, rồi bung ra |
| S4 | Vẽ khung trên không | Sàn thành ô bàn cờ lệch pha | Tàn ảnh đếm "1, 2, 3" |

**🤖 Tự chơi** — Vào bằng S2, đánh 2–3 đòn, **ra bằng S1**; không bao giờ tiêu điểm cuối để tấn công, trừ khi giết được. S3 khi có đạn lớn hoặc khi địch đứng giữa mình và vực. S4 mở lúc địch đứng giữa sân. Cấm: dịch chuyển tới điểm cách mép dưới 1.5 đv.
**👁 Gặp Kip** — Đếm điểm: 0 điểm là lúc đánh. Dính dao thì **xoay người ra sau**. Không bắn đạn vào vòm. Trong kết giới: chạy thẳng ra rìa, đừng đuổi tàn ảnh.
