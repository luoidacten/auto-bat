# ĐỢT 16 — Augustus

> Tài liệu ý tưởng, **không có code**. File này có đủ: chỉ số, chiêu, luật chạy từng bước, nhánh, hoạt ảnh, ngoại hình, cách AI chơi, bài thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `200/300/400` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. SMPT = sức mạnh phép. 1 đv = bề ngang một tướng. Khiên = giáp ảo. **Song giáp = giáp + kháng phép cộng lại.**
> Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Rớt vực là chết ngay, không gì cứu được.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Augustus** | SP Tank | 1580 +178 | 64 +3.3 | 36 +4.2 | 33 +2.0 | 0.62 +1.5% | 3.4 | 2.2 | Đức Tin 100 | `#e9edf2` |

> **Tên dễ lẫn:** Augustus *(hiệp sĩ, file này)*, Aurelion *(sáu vũ khí, `DOT_15.md`)*, Aurelia *(thiếu nữ dùng súng, `DOT_14.md`)*, Aurum *(nhà giả kim, `DOT_10.md`)*. Trong code dùng tên đầy đủ, không viết tắt.

---

## AUGUSTUS — Paladin, Thánh Thể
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

## Bài thử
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
