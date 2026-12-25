# LOGIC ĐỢT 12 — Khan, Lan, Yuki, Minh

> Dành cho AI viết code. Mô tả **luật chạy**, không có code. Số liệu gốc nằm trong `DOT_12.md`; file này nói thứ tự xử lý, trạng thái và trường hợp dễ sai. Hai file khác nhau thì **số theo `DOT_12.md`**, **cách xử lý theo file này**.

## 0. Luật chung mà 4 tướng này cần
Nếu bản đang làm chưa có các luật dưới đây thì thêm trước.

| Luật | Nội dung |
|---|---|
| **Suy Yếu** *(mới)* | Gây ít hơn 25% sát thương, chậm 15%. Không cộng dồn, lấy thời gian dài hơn. Xóa được bằng thanh tẩy, **trừ** Suy Yếu do chính tướng tự chịu (Khan, Yuki) |
| **Làm chậm** *(ghi rõ thêm)* | Nhiều nguồn chậm không cộng nhau, lấy mức mạnh nhất |
| **Đòn Phép** | Sát thương phép kèm đánh thường. Không chí mạng, mỗi lần đánh chỉ tính 1 lần trên mỗi mục tiêu, không tính là chiêu |
| **Đánh thường toàn phép** | Lan, Yuki: cả phần SMVL gốc cũng là sát thương phép, giảm theo kháng phép |
| **Đẩy** | Chỉ từ chiêu, quãng cố định, không theo máu |
| **Rớt vực** | Chết ngay. Bất tử, hồi sinh, khiên đều không cứu, trừ nhánh Xích Níu của Khan |
| **Một đòn chí tử** | Chỉ kích một thứ cứu mạng: chiêu đang bật → nhánh, nội tại → trang bị → Lõi |
| **Kết liễu** | Không giết được kẻ đang bất tử |
| **AI không đọc lén** | AI không biết hồi chiêu, mana địch. Ngoại lệ duy nhất: Minh từ mốc 50% Dữ Liệu |
| **Chí mạng** | Tổng tỉ lệ tối đa 100% |

**Thứ tự tính một đòn:** sát thương gốc → chí mạng → tăng theo % (Nộ, Trợ Lực, Tên Băng, Dữ Liệu; cộng với nhau rồi nhân một lần) → giảm vì Suy Yếu → giáp hoặc kháng phép sau xuyên → giảm sát thương nhận → khiên một loại (Giáp Thích Ứng) → khiên thường → máu.

**Đầu mỗi hiệp:** Nộ, Viêm Hình, chữ T K S, cây, Tên Băng, bẫy đều xóa. Bùa đầy. Chỉ **Dữ Liệu của Minh** giữ lại một nửa.

---

## 1. KHAN

### Trạng thái
| Trạng thái | Vào khi | Ra khi |
|---|---|---|
| **Phong** | Nộ dưới 50 | Nộ đạt 50 |
| **Hỏa** | Nộ từ 50 | Nộ xuống dưới 50, hoặc đạt 100 |
| **Mất Kiểm Soát** | Nộ chạm 100 | Nộ về 40, chuyển thẳng sang Phong |
| **Viêm Hình** | S4 cắm kiếm xong | Hết 15s, máu dưới 10%, hoặc dùng Ràng Buộc |
| **Suy Yếu** | Rời Viêm Hình bằng cách nào cũng vậy | Sau 5s |

### Luật chạy
1. **Bản chiêu chốt lúc bấm.** Bấm S2 lúc 49 Nộ thì cả hai giai đoạn là Phong, dù giữa chừng lên 50.
2. Chiêu diện rộng trúng nhiều người chỉ cộng 8 Nộ **một lần mỗi lần dùng**. S1: nhát chém và kiếm khí tính là một lần. Kiếm khí xuất phát từ mép nhát chém ngay khi chém, xuyên địch, bị tường và cột chặn, bị màn chặn đạn phá; bản Phong hay Hỏa chốt lúc bấm. S2 tính cả hai giai đoạn là một lần.
3. **Chạm 100 giữa lúc đang ra chiêu:** làm xong chiêu rồi mới Mất Kiểm Soát.
4. **Mất Kiểm Soát:** mục tiêu là địch gần nhất nhìn thấy được, xét lại mỗi 0.5s. Không có mục tiêu thì đứng gầm. Không nhận thêm Nộ. Di chuyển tự động dừng ở mép vực. Vẫn bị choáng, đẩy; Nộ vẫn tụt trong lúc bị khống chế. Lệnh người chơi bị từ chối, **không tốn lượt**.
5. **S4** cần từ 30 Nộ và không ở trạng thái Mất Kiểm Soát. Bị choáng trong 0.5s báo: hủy, hoàn nửa hồi.
6. Vào Viêm Hình: hồi chiêu của **bộ chiêu mới** bắt đầu ở 0. Hồi chiêu bộ cũ vẫn chạy ngầm.
7. **Tự đốt máu:** 2.5% máu tối đa mỗi giây, trừ thẳng vào máu, không qua khiên, không kích phản đòn, không tính là "bị đánh", không bao giờ tự giết.
8. **Dây xích:** đo từ Khan tới đại kiếm.
   - Tự đi hoặc lướt: dừng ở mốc 6 đv, không bị giật.
   - Bị địch đẩy, kéo vượt 6 đv: sau khi quãng đẩy kết thúc, xích kéo lại tới cách kiếm 3 đv trong 0.4s. Bị đẩy ra **ngoài mép** thì rớt trước khi xích kịp kéo.
   - Dịch chuyển bằng Tốc Biến cũng không vượt được 6 đv.
   - Đại kiếm không bị phá, không bị đẩy, không chặn đường.
9. **Phi Dao:** còn dao trên không thì đánh thường là đấm. Đổi về dạng thường lúc dao đang bay: dao biến mất. Một địch trúng cả hai dao thì chịu cả hai, nhưng chỉ choáng 1 lần.
10. **Liên Thích:** mỗi lần dùng lại phải trúng lần trước, trong 2s. Trượt là kết thúc và vào hồi.
11. **Ràng Buộc**, theo thứ tự: lao tới → 1.2s loạn trảm, địch bị giữ chân → tắt Viêm Hình → xích kéo **Khan** về đại kiếm trong 0.4s (không thể bị đẩy) → Khan choáng 1s **đồng thời** Suy Yếu 5s → đại kiếm về tay. Địch chết giữa chừng: vẫn làm đủ các bước sau. Khan bị choáng lúc đang chém: ngừng chém, vẫn trả đủ giá. Mục tiêu bất tử: vẫn chém, không giết.
12. Choáng 1s này **không** rút ngắn, không xóa được.
13. Rời dạng: Nộ đặt về 30, tức là trở lại bản Phong.

---

## 2. LAN

### Bùa và chữ
1. Số lá tối đa: 3 ở cấp 1, +1 ở cấp 3, 6, 9, 12, 15, 18. Lên cấp được lá mới thì lá đó đầy sẵn.
2. Hồi từng lá: 2.2s × 100 / (100 + tăng tốc chiêu). Đầy thì ngừng đếm.
3. **Chữ được cộng khi ném ra**, không cần trúng. Đủ 3 chữ mà ném thêm: **vẫn ném được**, chữ cũ nhất bị đẩy ra.
4. Chữ giữ tối đa 12s không ném gì thì mất hết. So công thức theo **số lượng mỗi loại**, không theo thứ tự.
5. Ứng Biến: chọn địch, bạn hoặc điểm trên sàn → tiêu 3 chữ → bay tới. Công thức ghi "—" ở cột bạn thì không chọn được bạn.
6. **Ứng Biến không tính là S1–S3:** không tốn lá, không sinh chữ mới.
7. **Khóa chống choáng liên tục:** mỗi địch có một đồng hồ 4s riêng, chung cho S2, mọi Ứng Biến và mọi cây. Đang khóa thì choáng hoặc trói của Lan đổi thành chậm 30% cùng thời lượng. Đẩy, câm lặng, giảm tầm nhìn không bị khóa. Bùa Phong Ấn trúng kẻ đang khóa: chậm rồi vẫn câm lặng.

### Trợ Lực
| Công thức | Ai nhận | Bao lâu |
|---|---|---|
| **T T S** +12% | Người được ném vào (bạn hoặc Lan) | 4s |
| **T K S** +6% | Người được ném vào | 4s |
| **S S T** +6% | Bạn và Lan trong 6 đv quanh cây | Khi cây còn, rời vùng là mất |

Ném T T S, T K S vào địch: **không ai** nhận. Không cộng dồn, lấy mức cao nhất; mức thấp chờ, hết mức cao mà còn giờ thì có lại.

### Cây, khiên và chiêu cuối
8. Tối đa 2 cây; dựng cây thứ ba thì cây cũ nhất biến mất. Cây không bị đẩy, có 300 +40/cấp máu. Hai rễ của Song Rễ tính là một cây, mỗi rễ có một nửa máu.
9. Song Rễ: mỗi rễ tìm địch gần nhất chưa bị rễ kia chọn; Solo thì cả hai cùng một địch, rễ sau chịu luật khóa 4s.
10. Khiên của T T S, T K S nổ khi **vỡ hoặc hết giờ**, tính từ chỗ người mang đang đứng. Người mang chết: không nổ.
11. "Không nhận được khiên và hồi máu": chặn khiên mới, giữ khiên cũ. Hồi sinh vẫn bình thường.
12. **S4:** đặt tại chỗ Lan đứng, không đi theo Lan. Miễn khống chế 3s tính từ lúc **từng người** vào lần đầu, mỗi người 1 lần. Lan chết: trận tắt ngay, không nổ, không hồi.
13. **Linh Cảm:** kẻ tàng hình trong 5 đv vẫn được tính là tàng hình với mọi thứ khác; chỉ cho phép ném bùa vào và thấy bóng mờ.

---

## 3. YUKI
1. **Tên Băng:** tầng riêng trên từng địch, tối đa 5; găm thêm thì làm mới cả 4s. Chậm 5% mỗi tầng (tối đa 25%); có nguồn chậm khác thì lấy mức mạnh hơn.
2. Tăng 5% mỗi Tên áp vào **toàn bộ đòn thường** (gốc và Đòn Phép), tính theo số Tên **trước** khi đòn đó găm thêm.
3. **Thế Cung:** 3 đòn đánh, mỗi đòn 3 mũi; cả loạt +2 Tên dù trúng mấy mũi, miễn trúng ít nhất 1. Nội tại trang bị và Đòn Phép tính 1 lần mỗi loạt.
   **S2 theo thứ tự:** trượt (dừng ở mép vực, tường) → Đường Băng hiện dọc đoạn vừa đi → tự bắn tên vào địch gần nhất trong 8 đv, không có ai thì bắn theo hướng trượt. Bị choáng giữa lúc trượt: băng chỉ có ở đoạn đã đi, không bắn tên. Đang bị trói thì không trượt, chỉ bắn tên.
   **Đường Băng:** tối đa 1 đường. Địch bị **chiêu** đẩy từ 1 đv trở lên mà điểm xuất phát nằm trên băng thì quãng đẩy +1 đv, không tính gấp khi có hai đường. Trụ Băng cũng được hưởng.
4. **S3 có hai dạng, chung hồi chiêu.** Người chơi chạm hoặc giữ trên 0.25s; AI chọn thẳng.
5. **Khiên Băng** chặn mọi đạn bay từ địch, kể cả đạn của chiêu cuối: sát thương trừ vào khiên, **hiệu ứng kèm của đạn đó bị hủy**. Phần dư khi khiên vỡ trúng Yuki, không kèm hiệu ứng. Không chặn cận chiến, tia tức thời, vùng dưới chân.
6. **Trụ Băng:** lá bùa đặt tại chỗ Yuki lúc bấm. Sau 1s mới xét ai trong vùng 2 đv.
   - Yuki trong vùng: bay 1.6s, không thể bị chọn, không trúng gì; bắn mỗi 0.4s một mũi vào địch gần nhất trong 5 đv, 50% đòn thường, mỗi mũi +1 Tên.
   - Yuki ngoài vùng, bị choáng hay bị đẩy ra: trụ vẫn mọc và đánh địch, Yuki không bay.
   - Điểm đáp phải ở trên sàn; nếu không thì lấy điểm hợp lệ gần nhất.
   - Địch bị đẩy theo hướng từ tâm trụ ra; đúng tâm thì đẩy ra xa Yuki.
7. **S4:** lướt lùi dừng ở mép vực. Tụ tối đa 2.5s, thả lúc nào cũng được; hết 2.5s tự bắn. Hướng xoay được khi tụ, tối đa 60° mỗi giây.
   - Sát thương, hệ số, bề rộng tăng đều theo thời gian tụ. Cộng 6% mỗi Tên Băng đếm lúc mũi tên chạm.
   - **Tâm** là nửa trong của bề rộng; còn lại là rìa, 60%. Xuyên địch, không xuyên tường và cột.
   - Suy Yếu = 1s + 2s × (thời gian tụ / 2.5s), bắt đầu ngay sau khi bắn.
   - Bị choáng, đẩy, kéo, hất tung khi tụ: mất phát, hoàn nửa hồi, **không** Suy Yếu.
   - Bão tuyết 4 đv chỉ có khi đang tụ, làm chậm chứ không găm Tên.

---

## 4. MINH

### Dữ Liệu
1. Mỗi địch một thanh 0–100%. Địch dùng chiêu trong 10 đv và Minh nhìn thấy: +5%. Đòn thường trúng +1.5%, chiêu trúng +4%, bẫy trúng +10% (thay cho 4%).
2. Một chiêu trúng nhiều lần chỉ cộng một lần cho mỗi lần dùng. S4 cộng 25% khi chọn mục tiêu, các phát sau không cộng.
3. Mốc đạt rồi thì giữ tới hết hiệp. Hiệp sau: lấy một nửa số cuối (nhánh Hồ Sơ Cũ: 75%), rồi mới xét lại mốc.
4. Mốc 100%: "chiêu đầu tiên mỗi 12s" là đồng hồ riêng cho từng địch.

### Giáp Thích Ứng
5. Mở khi có ít nhất một địch từ 50%. Mức giáp theo mốc của địch **đang đánh Minh nhiều nhất** trong 10s qua; địch đó chưa đạt 50% thì không có giáp.
6. Mỗi 5s chọn lại loại: cộng sát thương nhận 10s qua, bên nào nhiều hơn thì chọn. Bằng nhau hoặc dưới 100 sát thương: theo loại chính của tướng địch.
7. **Chỉ số cộng luôn** (+12/20/30) đổi ngay khi loại đổi. **Lớp chắn** đang bật thì giữ loại cũ tới khi vỡ hoặc hết.
8. Lớp chắn hồi 20s, đếm từ lúc **bật**. Mỗi đòn thường trúng tướng giảm 1s, đánh ảo ảnh và vật triệu hồi không tính. Trong 4s đang bật vẫn đếm và vẫn được giảm.
9. Hồi xong: chờ. Bật tự động ngay **trước** khi đòn đúng loại đầu tiên chạm, và chặn luôn đòn đó.
10. Đòn lẫn hai loại: chỉ phần đúng loại bị chặn. Sát thương chuẩn đi xuyên.

### Bẫy, lướt, chiêu cuối
11. Bẫy kích hoạt khi địch vào 0.6 đv. Báo 0.5s rồi mới xét ai trong 1.5 đv, nên lướt ra kịp là thoát. Đặt quá giới hạn: bẫy cũ nhất mất.
12. "5s mới dính trói lại": trong 5s đó bẫy sau vẫn gây sát thương, câm lặng, lộ diện, Suy Yếu nhưng không trói.
13. Địch không phá được bẫy bằng đòn thường; chiêu diện rộng quét qua thì kích nổ sớm. Bẫy còn trên sân khi Minh gục (Võ Đài) thì vẫn hoạt động tới hết giờ.
14. S3 cường hóa 3 đòn; dùng tiếp khi còn đòn cường hóa thì đặt lại về 3, không cộng thành 6.
15. **S4 dự đoán:** mỗi phát lấy **hướng và tốc độ hiện tại** của địch, đặt vòng ở chỗ địch sẽ tới sau 0.7s, rồi khóa. Không dùng thông tin về lệnh hay ý định của địch. Địch đứng yên: vòng ngay dưới chân. Ra ngoài 12 đv sau khi đã chọn: vẫn bắn.
16. Hệ số chí mạng của Minh: 1.4 + 0.02 × cấp, cộng thêm từ S3 và trang bị. Trang bị ghi "Chí mạng ×2.0" với Minh là +0.25.

---

## 5. Thứ phải hiện cho người chơi và đối thủ
| Tướng | Phải thấy |
|---|---|
| Khan | Thanh Nộ có vạch 50 và 100; đồng hồ Viêm Hình có vạch 10s; vòng 6 đv; dấu Suy Yếu |
| Lan | Số bùa, 3 chữ, loại cây và máu cây, dấu "khóa choáng 4s" trên địch |
| Yuki | Số Tên trên địch, thời gian tụ, dạng S3 đang dùng |
| Minh | Con mắt Dữ Liệu, màu giáp, số lượt bẫy và lướt; vị trí bẫy chỉ phe Minh thấy |

AI được đọc **đúng những gì hiện ra ở đây**, không hơn.

## 6. AI
Lối chơi từng tướng: phần **🤖 Tự chơi**, **🤝 Võ Đài**, **👁 Gặp** trong `DOT_12.md`. Luật nền: `AI_CHIEN_DAU.md` và `AI_VO_DAI.md`. Điểm dễ sai nhất:
- **Khan:** AI phải tính Nộ **trước** khi ra chiêu, tránh vô tình chạm 100 lúc còn đủ chiêu.
- **Lan:** chọn công thức trước, rồi mới ném 3 lá. Không ném theo kiểu hồi xong là bấm.
- **Yuki:** chọn dạng S3 theo mối đe dọa: đạn bay thì Khiên, cận chiến lao tới thì Trụ.
- **Minh:** lướt sao cho bẫy nằm giữa hai người.

## 7. Bài thử
1. Khan bị đẩy 3 đv khi đứng cách kiếm 5 đv, trên sàn: bị xích kéo lại còn 3 đv.
2. Khan dùng Ràng Buộc: **Khan** về đại kiếm và choáng 1s; địch **không** bị kéo.
3. Khan hết 15s Viêm Hình: Suy Yếu 5s, không choáng.
4. Khan ở Viêm Hình không đánh ai: không bao giờ chết vì tự đốt máu.
5. Lan ném T, S, T theo thứ tự bất kỳ: đều ra T T S.
6. Lan ném T T S vào địch: không ai có Trợ Lực. Ném T T T: không ai có Trợ Lực.
7. Lan ném liên tục S2 vào một địch 10s: địch bị trói tối đa 3 lần.
8. Yuki bật Khiên Băng, trúng đạn có choáng: khiên giảm, Yuki không choáng.
9. Yuki bị đẩy khỏi vùng trước khi trụ mọc: trụ vẫn mọc, Yuki không bay.
10. Minh giáp cam trúng chiêu phép: mất máu như không có lớp chắn.
11. Minh bắn trúng 8 phát sau khi lớp chắn bật: hồi còn lại giảm đúng 8s.
12. Minh kết thúc hiệp với 80% Dữ Liệu: hiệp sau bắt đầu 40%, có mốc 25%, chưa có Giáp Thích Ứng.
13. Yuki trượt S2 về phía vực: dừng ở mép, không rớt. Địch đứng trên Đường Băng bị Trụ Băng đẩy 2 đv: đi 3 đv.
14. Khan S1 vào địch sát người: nhận nhát chém đủ và kiếm khí 40%, Nộ chỉ +8.
15. AI đối thủ đổi hướng khi thấy vòng đỏ S4 của Minh: trúng không quá 2/4 phát ở mức Khó.
