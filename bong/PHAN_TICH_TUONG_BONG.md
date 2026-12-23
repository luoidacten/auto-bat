# PHÂN TÍCH BỘ CHIÊU 40 TƯỚNG CHO GAME ĐẤU BÓNG

> Tài liệu thiết kế, chưa có code. Dùng để mở phiên mới làm game từ đầu.
> Phần chuyển chiêu chỉ làm **mẫu 3 tướng** (mục 5). 37 tướng còn lại để AI khác làm theo luật 5.2 và khung 5.3.
> Nguồn chiêu: `NHAN_VAT.md` (40 tướng) và `unity/TUONG_DAU_TIEN.md` (8 tướng chi tiết, con số chính xác).
> Giả định: "đánh theo R" = đánh theo **Round** (vòng). Chỗ nào chưa chắc ghi ở mục 7.

---

## 1. Vòng chơi (theo mô tả của bạn)

1. **Cửa hàng** (giữa các vòng): mua bóng (tướng), mua vật phẩm, đổi hàng.
2. **Chuẩn bị**: chọn **3 bóng** mang vào trận. Mỗi bóng chọn **3 tiến hóa** từ cây tiến hóa của tướng đó.
3. **Vào vòng**: 3 bóng của bạn đấu 3 bóng đối thủ trong sân kín. Bóng nảy, va chạm, tự dùng chiêu.
4. **Hết vòng**: thắng / thua → nhận vàng → quay lại cửa hàng. Vòng sau đối thủ mạnh hơn.

### 1.1. Chọn 3 tiến hóa cho mỗi bóng
Cây tiến hóa bản cũ có 5 mốc × 3 lựa chọn = 15. Đề xuất chia thành **3 ô**, mỗi ô chọn 1:

| Ô | Lấy từ | Số lựa chọn | Vai trò |
|---|---|---|---|
| Ô 1 — Nền | Mốc 1 và mốc 3 | 6 | Chỉnh nhẹ chỉ số / một chiêu |
| Ô 2 — Biến đổi | Mốc 6 và mốc 9 | 6 | Đổi cách một chiêu hoạt động |
| Ô 3 — Phong cách | Mốc 12 | 3 | Đổi hẳn lối chơi của bóng |

- Như vậy mỗi bóng có 6 × 6 × 3 = **108 tổ hợp**. Đủ đa dạng mà người chơi vẫn chọn nhanh được.
- Tùy chọn: Ô 3 chỉ mở khi bóng lên sao 2 (xem 1.2), để có cảm giác tiến triển.

### 1.2. Cửa hàng (đề xuất, chờ bạn chốt)
- Mỗi lượt hiện 5 bóng ngẫu nhiên, giá theo độ hiếm (1–5 vàng). Đổi hàng mất 1–2 vàng.
- **Mua trùng để nâng sao**: 3 bản cùng tướng → sao 2 (chỉ số ×1.8); 3 bản sao 2 → sao 3. Đây là cách giữ chân quen thuộc của thể loại đấu tự động.
- Vật phẩm: lấy từ 47 trang bị bản cũ, đổi thành "bùa" gắn vào bóng (tối đa 2–3 bùa mỗi bóng).
- Thắng / thua liên tiếp cộng thêm vàng để trận nào cũng có cơ hội lật lại.

---

## 2. Mô hình quả bóng

| Thuộc tính | Lấy từ bản cũ | Ghi chú |
|---|---|---|
| Máu | Máu cấp chuẩn của tướng | Có thể nhân hệ số để mỗi vòng kéo dài 20–60 giây |
| Sát thương va chạm | SMVL (vật lý) hoặc SMPT (phép) | Va chạm = "đánh thường" của bóng cận chiến |
| Tốc độ bóng | Tốc chạy | Bóng không dừng, luôn nảy |
| Khối lượng | Theo vai trò: đỡ đòn nặng, xạ thủ nhẹ | Bóng nặng đẩy bóng nhẹ văng xa hơn |
| Bán kính | Bán kính va chạm bản cũ × hệ số | Đỡ đòn to, xạ thủ nhỏ |
| Giáp / Kháng phép | Giữ nguyên | Công thức `100 / (100 + giáp)` giữ nguyên |
| Đánh thường tầm xa | Xạ thủ, pháp sư: bắn đạn vào địch gần nhất theo tốc đánh | Va chạm của bóng tầm xa chỉ gây 30–50% |

### 2.1. Sự kiện kích hoạt chiêu
Bóng tự đánh, nên mỗi chiêu được gắn với **một sự kiện**:

| Sự kiện | Ví dụ dùng cho |
|---|---|
| **Hồi chiêu** (mỗi N giây) | Chiêu bắn, chiêu vùng |
| **Nảy tường** (mỗi lần, hoặc lần thứ N) | Chiêu lao, chiêu bắn theo hướng bật |
| **Va địch** | Chiêu cận chiến, choáng, kéo |
| **Bị va / trúng đòn** | Chiêu phòng thủ, phản đòn |
| **Máu dưới X%** | Chiêu thoát hiểm, bất tử |
| **Thanh năng lượng đầy** | Chiêu cuối S4 (năng lượng tích từ va chạm và trúng chiêu) |
| **Đồng đội** (đồng đội thấp máu, đồng đội chết) | Hỗ trợ, hồi máu, khiên |

**Quy ước chung cho mọi tướng:**
- **S1** → sự kiện xảy ra thường xuyên (hồi chiêu ngắn hoặc nảy tường).
- **S2** → va địch.
- **S3** → phòng thủ / thoát hiểm (bị va, máu thấp).
- **S4** → năng lượng đầy.
- **Nội tại** giữ nguyên tinh thần, đổi "đánh thường" thành "va chạm" hoặc "phát bắn".

### 2.2. Đổi trạng thái sang dạng bóng
| Bản cũ | Trong đấu bóng |
|---|---|
| Choáng / ngủ / hóa đá | Bóng **đứng hình** (tốc độ 0), không kích hoạt chiêu |
| Trói chân | Bóng dừng nhưng vẫn kích hoạt chiêu |
| Làm chậm | Giảm tốc độ bóng |
| Câm lặng | Khóa kích hoạt chiêu |
| Đẩy lùi / hất tung | Đổi vận tốc bóng (đẩy mạnh ra xa, hất = văng + đứng hình ngắn) |
| Kéo | Đổi vận tốc bóng địch về phía mình |
| Tàng hình | Đạn địch không nhắm được; vẫn va chạm được |
| Lướt / dịch chuyển | Tăng tốc tức thời / đổi vị trí |
| **Mới:** đập tường | Bóng bị đẩy vào tường nhận thêm sát thương hoặc choáng (nhiều tướng bản cũ đã có "đập tường thì choáng") |

### 2.3. Bỏ hoặc thay khi chuyển sang sân kín
Các thứ chỉ có nghĩa trên bản đồ lớn bản cũ: tầm nhìn, bụi cỏ, sương mù, bo độc, boss, thính, rương, cấp tướng, mana dài hạn, "tướng thấp máu nhất trong tầm nhìn", đi farm.
- **Mana** → bỏ, chỉ còn hồi chiêu và tài nguyên riêng của tướng (Náo Nhiệt, Nộ Khí, đạn…).
- **"Trong tầm nhìn"** → "trong sân".
- **"Hạ gục tướng"** → "hạ một bóng".

---

## 3. Phân nhóm bóng (vai trò)

| Nhóm | Cách chơi trong sân | Tướng |
|---|---|---|
| 🔴 **Bóng Húc** — đấu sĩ cận chiến | To vừa, nhanh, sát thương va cao, chiêu khi va | Borg, Boran, Kazuki, Ryoma, Koda, Kip, Florian, Wukong, Theron, Vesper, Death, Luca |
| 🟤 **Bóng Tường** — đỡ đòn | To, nặng, chậm, đẩy văng, phản đòn, giữ địch | Valerius, Ariston, Gideon, Ratok |
| 🟢 **Bóng Pháo** — xạ thủ | Nhỏ, nhẹ, bắn đạn khi bay; né va chạm | Elara, Zero, Percy, Jack, Vector, Raven, Chrono & Neo, Clint |
| 🟠 **Bóng Phép** — pháp sư vùng | Bắn cầu phép, tạo vùng trên sân | Ignatius, Lyra, Dr. Caelus, Bạch Diệp, Diệp Thanh Phong, Galo |
| 🟣 **Bóng Ảo** — ảo ảnh, tách bóng, đổi chỗ | Sinh bóng giả, tàng hình, hoán đổi | Alice, Mirage, Dahlia, Joker, Tsukiyo |
| 🔵 **Bóng Đồng Hành** — triệu hồi | Kèm bóng nhỏ hoặc vật thể trên sân | Victoria, Aria & Oktava, Roxie & T-Zero |
| ⚪ **Bóng Hỗ Trợ** — hồi máu, khiên cho đồng đội | Quan trọng vì đội có 3 bóng | Olivia, Justus |

Đội 3 bóng cân bằng gợi ý: **1 Húc hoặc Tường + 1 Pháo hoặc Phép + 1 linh hoạt**.

### 3.1. Cộng hưởng đội (tùy chọn)
Dùng quan hệ cốt truyện có sẵn làm "hệ" cộng thêm khi ra trận cùng nhau:
- **Gánh Xiếc** — Alice, Luca, Mirage, Dahlia: ảo ảnh bền hơn, Náo Nhiệt tích nhanh hơn.
- **Đức Tin** — Ariston, Justus, Olivia: giáp ảo khi đồng đội bị va mạnh.
- **Tay Súng** — Zero, Jack, Clint, Vector, Chrono & Neo, Raven: nạp đạn nhanh hơn.
- **Thú Dữ** — Koda, Galo, Boran, Borg: hút máu khi va.

---

## 4. Chia đợt làm

Thứ tự theo hai tiêu chí: **dễ chuyển sang bóng** và **mỗi đợt mở thêm hệ thống mới**.

| Đợt | Số tướng | Tướng | Hệ thống cần dựng thêm |
|---|---|---|---|
| **1 — Lõi** | 8 | Elara, Borg, Valerius, Ignatius, Death, Koda, Lyra, Zero | Vật lý bóng, va chạm, đạn tự bắn, hồi chiêu, choáng / chậm / đẩy / kéo, tầng cộng dồn, khiên, vùng, năng lượng S4 |
| **2 — Cơ chế** | 8 | Alice, Victoria, Diệp Thanh Phong, Jack, Percy, Ratok, Wukong, Theron | Bóng giả (ảo ảnh), bóng phụ quay quanh, thanh trạng thái đổi dạng, ngẫu nhiên có điều khiển, bóng "neo" đứng yên, xích kéo, đập tường |
| **3 — Mở rộng** | 12 | Boran, Gideon, Ariston, Kazuki, Ryoma, Florian, Vesper, Kip, Clint, Galo, Dr. Vector, Bạch Diệp | Combo theo chuỗi, điểm ngọt theo khoảng cách va, va theo góc, đánh từ sau lưng, 2 dạng biến hình, tia xuyên |
| **4 — Cần làm lại** | 12 | Luca, Joker, Dr. Caelus, Dahlia, Mirage, Roxie & T-Zero, Aria & Oktava, Raven, Chrono & Neo, Tsukiyo, Justus, Olivia | Sao chép chiêu, tua thời gian, phân thân đầy đủ, nhiều tài nguyên, hỗ trợ toàn đội (khó cân bằng) |

Đợt 1 có đủ mọi nhóm vai trò, nên làm xong đợt 1 là chơi thử được cả vòng: cửa hàng, chọn 3 bóng, chọn tiến hóa, đấu.
Năm tướng Elara, Borg, Valerius, Ignatius, Death đã có đặc tả chi tiết trong `unity/TUONG_DAU_TIEN.md`.

### 4.1. Ghi chú cho đợt 4 (tướng cần thiết kế lại)

| Tướng | Vướng ở đâu | Hướng làm lại |
|---|---|---|
| Luca | Sao chép **cả bộ chiêu** của địch | Sao chép **1 chiêu** của bóng bị trúng (chiêu đó dùng 1 lần) |
| Joker | Lá bài ngẫu nhiên + sao chép vật phẩm | Giữ bài ngẫu nhiên; bỏ sao chép vật phẩm, thay bằng sao chép bùa của bóng địch |
| Dr. Caelus | Tua máu / vị trí về 3.5s trước | Cần lưu lịch sử vị trí và máu; làm sau cùng |
| Dahlia | Hoán đổi với đơn vị không phải tướng | Hoán đổi với bóng giả, vật thể trên sân |
| Mirage | Phân thân đầy đủ mang theo trang bị | Phân thân 50% chỉ số, không mang bùa |
| Roxie & T-Zero | Bánh răng rơi, ụ pháo, ghép robot | Bánh răng rơi khi va; đủ thì dựng ụ hoặc gọi robot |
| Aria & Oktava | Bạn đồng hành có AI + 3 nốt bản nhạc | Oktava là bóng to nối dây với Aria; 3 nốt đổi theo sự kiện |
| Raven | Dựa vào tầm nhìn, ngắm xa, quạ trinh sát | Quạ là bóng nhỏ bay tự do, đánh dấu mục tiêu cho súng tỉa |
| Chrono & Neo | 2 thế, 2 băng đạn, ảo ảnh bắn | Đổi thế mỗi lần nảy tường thứ N |
| Tsukiyo | Mỗi chiêu 3 nhánh (81 tổ hợp) | Nhánh chọn bằng 3 ô tiến hóa, mỗi ô khóa 1 nhánh cho 1 chiêu |
| Justus | Đức Tin, laser duy trì, pháp trận | Laser tự chiếu theo hướng bay |
| Olivia | Hỗ trợ toàn đội, gần như không gây sát thương | Cần giới hạn hồi máu để đội có Olivia không bất tử |


---

## 5. Mẫu chuyển đổi tướng (3 tướng làm mẫu + khung cho AI làm tiếp)

> ⚠ **Đã thay bằng `bong/TUONG_MAU.md`** (thang Classic: 100 máu, Dame 1, tiến hóa A / B / C). Mục 5 dưới đây dùng chỉ số bản cũ, chỉ giữ để tham khảo cách đọc chiêu; khi làm tướng mới hãy theo `TUONG_MAU.md`.

> Mục này chỉ làm **mẫu**: 3 tướng hoàn chỉnh (Elara, Borg, Ignatius), cùng luật và khung trống.
> 37 tướng còn lại do AI khác làm theo đúng luật 5.2 và khung 5.3, dựa trên `NHAN_VAT.md` và `unity/TUONG_DAU_TIEN.md`.
> Mọi con số có nhãn [CHỈNH ĐƯỢC] là điểm xuất phát, sẽ cân bằng lại sau khi chơi thử.

### 5.1. Quy ước số chung [CHỈNH ĐƯỢC]
| Mục | Quy ước |
|---|---|
| Sân | Hình chữ nhật kín 20 × 20 đv, tường bật lại hoàn toàn (hệ số nảy 1.0) |
| Chỉ số bóng sao 1 | = chỉ số **cấp 9** của tướng ở bản cũ (máu **không** nhân 2.4) |
| Cấp chiêu | S1–S3 dùng **cấp 3**, S4 dùng **cấp 2**, chiêu phụ theo cấp 9 |
| Sao 2 / sao 3 | Máu và sát thương ×1.8 / ×3.2; chiêu lên cấp 5 (S4 cấp 3) ở sao 3 |
| Tốc độ bóng | = tốc chạy bản cũ × 2 (đv/giây); không bao giờ dưới 50% tốc gốc trừ khi bị khống chế |
| Khối lượng | Đỡ đòn 1.6 · Đấu sĩ 1.3 · Pháp sư 0.9 · Xạ thủ 0.8 · Hỗ trợ 1.0 |
| Bán kính | = bán kính va chạm bản cũ × 1.4 |
| Va chạm (bóng cận chiến) | 100% SMVL mỗi lần va; giữa 2 lần va cùng một cặp tối thiểu `1 / tốc đánh` giây |
| Va chạm (bóng tầm xa) | 40% SMVL; sát thương chính đến từ đạn tự bắn theo tốc đánh |
| SMPT gốc của bóng phép | 60 ở sao 1 (bản cũ là 0 vì phải mua đồ) |
| Năng lượng S4 | 0–100. +10 mỗi lần va hoặc đạn trúng, +6 mỗi lần bị trúng, +2 mỗi giây |
| Giáp / KP | Công thức `100 / (100 + giáp)` giữ nguyên; chiêu cuối ×1.4 giữ nguyên |

### 5.2. Luật chuyển một bộ chiêu (AI làm tiếp phải theo)
1. **Giữ tên, tinh thần và con số gốc** của chiêu (lấy theo cấp ở 5.1). Chỉ đổi *cách kích hoạt* và *hướng*.
2. Gán sự kiện theo quy ước: S1 = sự kiện thường xuyên (hồi chiêu ngắn hoặc nảy tường), S2 = va địch, S3 = phòng thủ (bị va, máu thấp), S4 = năng lượng đầy. Được đổi nếu chiêu rõ ràng hợp sự kiện khác, nhưng phải ghi lý do.
3. Mỗi chiêu vẫn có **hồi chiêu** (lấy theo cấp ở 5.1), kể cả khi kích hoạt theo sự kiện: sự kiện xảy ra mà chiêu đang hồi thì bỏ qua.
4. **Hướng chiêu**: chiêu nhắm điểm → điểm là bóng địch gần nhất; chiêu nhắm hướng → hướng bay hiện tại; chiêu thoát thân → hướng ra xa kẻ vừa va.
5. Đổi trạng thái theo bảng 2.2; bỏ thứ không có trong sân kín theo 2.3. Thứ nào bị bỏ thì ghi **thay bằng gì**.
6. Tầm và bán kính quá lớn so với sân 20 × 20 (trên 8 đv) → thu lại, ghi số cũ và số mới.
7. Chiêu chỉ nhắm "tướng" → nhắm mọi bóng địch.
8. Đổi **cây tiến hóa** thành 3 ô (mục 1.1): giữ nguyên tên và hiệu ứng; nhánh nào không còn ý nghĩa trong sân kín thì viết **bản thay thế** và đánh dấu ✎.
9. Viết **2 ca kiểm thử có đáp số** (một cho sát thương, một cho sự kiện kích hoạt).
10. Mô tả lệch với mã bản cũ (dấu ⚠ trong `TUONG_DAU_TIEN.md`) → **theo mã**.

### 5.3. Khung trống (chép cho mỗi tướng)
```markdown
#### <Tên tướng> — <nhóm 🔴🟤🟢🟠🟣🔵⚪> <⭐ độ khó>
Vai trò trong sân: <1 câu>

| Chỉ số sao 1 | Máu | SMVL | SMPT | Giáp | KP | Tốc đánh | Tốc bóng | Khối lượng | Bán kính |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

- **Va chạm / đánh thường:** <cận chiến hay bắn; sát thương; đạn tốc bao nhiêu, tầm bao nhiêu>
- **Nội tại — <tên>:** <quy tắc, số>
- **Năng lượng / tài nguyên riêng:** <nếu có>

| Chiêu | Sự kiện | Hồi chiêu | Hiệu ứng (số theo cấp ở 5.1) | Ghi chú chuyển đổi |
|---|---|---|---|---|
| S1 — | | | | |
| S2 — | | | | |
| S3 — | | | | |
| S4 — | [NL] | — | | |
| Phụ — | | | | |

**Tiến hóa trước trận**
| Ô | Lựa chọn | Hiệu ứng trong sân |
|---|---|---|
| Ô 1 (mốc 1, 3) | … 6 lựa chọn | |
| Ô 2 (mốc 6, 9) | … 6 lựa chọn | |
| Ô 3 (mốc 12) | … 3 lựa chọn | |

**Kiểm thử:** <2 ca có đáp số>
```

### 5.4. Mẫu 1 — Elara 🟢 Pháo ⭐
Vai trò trong sân: bóng nhỏ, nhẹ, bay ra xa và bắn liên tục; yếu khi bị bóng cận chiến dí sát.

| Chỉ số sao 1 | Máu | SMVL | SMPT | Giáp | KP | Tốc đánh | Tốc bóng | Khối lượng | Bán kính |
|---|---|---|---|---|---|---|---|---|---|
| Elara | 1264 | 82.8 | 0 | 56.4 | 40.4 | 0.81 | 6.6 | 0.8 | 0.84 |

- **Đánh thường:** bắn 1 mũi tên (tốc 22, tầm 6.2) vào bóng địch gần nhất, 0.81 phát/giây, **82.8** vật lý. Va chạm 40% = 33.1.
- **Nội tại — Linh Hoạt:**
  - Đang bay **ra xa** bóng địch gần nhất (tích vô hướng hướng bay · hướng từ địch tới Elara > 0.3) → +20% tốc bóng.
  - **Tập Trung:** 5s không bắn (đánh thường, S1, S2, phụ) → phát kế tiếp ×1.25.

| Chiêu | Sự kiện | Hồi chiêu | Hiệu ứng | Ghi chú chuyển đổi |
|---|---|---|---|---|
| S1 — Liên Xạ | **[Nảy] lần thứ 3** | 6s | 3 tên **đuổi** (tốc 24) vào bóng địch gần nhất, mỗi tên `0.5 × SMVL + 35` = **76.4** | Bản cũ nhắm mục tiêu đang chọn |
| S2 — Kéo Căng Dây | **[HC]** khi sẵn sàng thì bắt đầu tích | 10s | Tích tối đa 1.5s, trong lúc tích tốc bóng −50%. Bị va thì bắn ngay với phần đã tích. Tên **xuyên** theo hướng bay, bán kính 0.45, bay 12: `(170 + 0.9 × SMVL) × (0.5 + 0.5c)` = **122 → 245** | "Hướng ngắm" đổi thành hướng bay |
| S3 — Sao Băng Lùi | **[Bị va]** bởi bóng cận chiến | 12s | Bật ngược tốc ×2.5 trong 0.22s (≈ 3.5 đv), rồi 3 sao băng (lệch −17° / 0 / +17°, tốc 18, bay 6) về phía kẻ va: mỗi sao `70 + 0.3 × SMVL` = **94.8** + chậm 40% 1.5s | "Nhảy lùi" = bật ngược |
| S4 — Thần Tiễn Phá Không | [NL] | — | Tên khổng lồ (tốc 20, bán kính 0.8) **xuyên tường**, bay 30 đv, dừng ở bóng địch đầu tiên: `(300 + 1.0 × SMVL) × 1.4` = **536** + choáng `min(1.5, 0.5 + quãng_bay / 15)` giây; bóng khác trong 2.5 đv nhận 40% | Bay 80 → 30 vì sân nhỏ; xuyên tường nên có thể bay vòng qua bóng khác |
| Phụ — Tên Hình Nón | Bóng địch cận chiến vào trong 2.2 đv | 10s | 3 tên hình nón (±20°), tốc 26, bay 3.4: mỗi tên `30 + 6 × 9 + 0.35 × SMVL` = **113** + đẩy 1.6 | Không đổi |

**Tiến hóa trước trận**
| Ô | Lựa chọn | Hiệu ứng trong sân |
|---|---|---|
| Ô 1 | Bộ Pháp Tinh Linh | Bay ra xa địch +35% tốc (thay 20%) |
| | Ưng Nhãn | +0.6 tầm bắn; S2 bay 13.8 |
| | Liên Xạ Thần Tốc | S1 bắn 4 tên |
| | Băng Vĩnh Cửu | S3 chậm 60% trong 2s |
| | Mũi Tên Xuyên Phá ✎ | Tên S2 **nảy 1 lần** khi chạm tường (bản cũ: xuyên tường) |
| | Thuận Phong | S3 xong thì S1 hồi ngay |
| Ô 2 | Mưa Băng Rải Thảm | S3 thay sao băng bằng vùng băng bán kính 3 tại chỗ bị va, 2.5s, mỗi 0.5s 30% sát thương + chậm 50% |
| | Tiễn Trùng Khí | 2s sau S1 bắn thêm 1 tên lớn 100% SMVL, đẩy 2 |
| | Cung Pháp Du Mục | Tích S2 không bị giảm tốc bóng |
| | Tập Trung Tuyệt Đối | Tập Trung sau 3s, ×1.4 |
| | Băng Phong Toàn Vực | S4 xuyên bóng đầu tiên; mọi bóng phía sau nhận 50%, trói 1s, câm lặng 1s |
| | Cung Thủ Tối Thượng | Mọi phát bắn ×1.15 (thay Tập Trung) |
| Ô 3 | Mũi Tên Hư Không | S2 tích ≥ 90%: hút bóng địch trong 2.5 đv quanh đường bay |
| | Cung Thủ Thần Tốc | −1 tầm, +30% tốc đánh; S1 bắn 5 tên liên thanh |
| | Cảm Ứng Rừng Già ✎ | Bản cũ: lộ bóng trong bụi (sân không có bụi). Thay: lộ bóng tàng hình trong 7 đv và phát đầu tiên lên bóng vừa lộ ×1.5 |

**Kiểm thử**
- S1 lên bóng giáp 50: mỗi tên `76.4 × 100/150` = **50.9**, cả 3 tên = 152.8.
- Elara nảy tường 3 lần, S1 đang sẵn → bắn đúng 1 lần ở lần nảy thứ 3; nảy thêm 3 lần trong 6s hồi chiêu → không bắn.

### 5.5. Mẫu 2 — Borg 🔴 Húc ⭐
Vai trò trong sân: bóng nặng lao vào va liên tục, càng ít máu càng đau, giữ địch bằng võ đài.

| Chỉ số sao 1 | Máu | SMVL | SMPT | Giáp | KP | Tốc đánh | Tốc bóng | Khối lượng | Bán kính |
|---|---|---|---|---|---|---|---|---|---|
| Borg | 1440 | 93.4 | 0 | 66.6 | 47.2 | 0.80 | 7.0 | 1.3 | 1.0 |

- **Va chạm:** 100% SMVL = **93.4** vật lý, tối thiểu 1.25s giữa 2 lần va cùng một bóng.
- **Nội tại — Huyết Chiến:**
  - Mọi sát thương × `(1 + 0.35 × rage)`, `rage = clamp((1 − %máu) / 0.7, 0, 1)`.
  - **Đấm Móc:** mỗi lần va thứ 3 hất tung bóng địch 0.3s (đứng hình + văng theo hướng va).
  - Dưới 30% máu: mỗi lần va thiêu `8 + 2 × 9` = **26** phép/giây trong 2s.
- **Tài nguyên:** không dùng.

| Chiêu | Sự kiện | Hồi chiêu | Hiệu ứng | Ghi chú chuyển đổi |
|---|---|---|---|---|
| S1 — Chộp & Quật | **[Nảy]** | 11s | Ngay sau khi nảy, bẻ hướng thẳng vào bóng địch gần nhất, lao tốc 18 tối đa 4 đv. Va → `130 + 0.6 × SMVL` = **186**, ném bóng địch ra **sau lưng** Borg (đẩy ngược hướng lao), 0.25s sau choáng 1s | Bản cũ lao theo hướng ngắm |
| S2 — Trả Đòn | **[Va]** | 8s | Nón 2.6 đv, góc mở 106°, theo hướng bay: `150 + 0.9 × SMVL` = **234**. Nếu trong 3s sau Gồng Mình: cộng 40% lượng đã hấp thụ và đẩy 2 | Không đổi |
| S3 — Gồng Mình | **[Bị va]**, hoặc bóng địch đang lao tới trong 3 đv | 12s | 1.5s: giảm 50% sát thương nhận, phần giảm cộng vào "lượng hấp thụ"; **không bị văng** (khối lượng coi như vô hạn), vẫn dính choáng | Hợp bóng: va vào Borg đang gồng như va tường |
| S4 — Đấu Trường La Mã | [NL] | — | Vòng tròn bán kính 4.5 quanh Borg trong 4s. Bóng địch trong vòng lúc dựng bị nhốt: **mép vòng là tường**, chúng nảy bên trong. Borg −25% sát thương nhận | Bản cũ chỉ kéo về mép; sân bóng thì cho nảy ở mép |
| Phụ | — | — | Borg không có chiêu phụ | |

**Tiến hóa trước trận**
| Ô | Lựa chọn | Hiệu ứng trong sân |
|---|---|---|
| Ô 1 | Kích Động | Dưới 60% máu +12% tốc bóng |
| | Cơ Bắp Thép | +150 máu, +8% kháng hiệu ứng |
| | Móc Nhanh | Đấm Móc mỗi lần va thứ 2 |
| | Hấp Thụ Triệt Để | Hết Gồng: 60% lượng hấp thụ thành khiên 3s |
| | Quật Ngã Tàn Bạo | S1 choáng 1.5s |
| | Cú Đấm Nhiệt Lượng | S2 luôn thiêu |
| Ô 2 | Cú Ném Tử Thần | S1 ném bóng địch 5 đv **về phía trước**; đập tường choáng thêm 0.75s |
| | Đập Nện Mặt Sàn | Đấm Móc hất 0.6s rồi choáng thêm 0.5s |
| | Kích Nổ Adrenaline | Bị khống chế cứng mà S3 sẵn sàng: tự giải khống chế và Gồng ngay |
| | Đấu Trường Bất Bại | Trong võ đài: Borg không thể bị cản phá |
| | Cú Đấm Ngàn Cân | S2 sau Gồng cộng 80% lượng hấp thụ và choáng 0.75s |
| | Nổi Điên | Dưới 30% máu: mọi lần va hất tung 0.3s (mỗi bóng tối đa 1 lần / 2s) |
| Ô 3 | Cú Húc Xuyên Giáp | S2 khi chưa Gồng: lao thẳng 5 đv không thể cản, đẩy bóng cản đường 1.5 rồi mới đấm |
| | Đấu Sĩ Khát Máu | Càng ít máu va càng dày (tốc đánh +60% × rage); mọi lần va đều thiêu |
| | Võ Đài Vĩnh Cửu | Võ đài 5.5s; trong vòng Borg hồi 3% máu tối đa mỗi giây |

**Kiểm thử**
- Borg còn 65% máu: `rage = 0.35 / 0.7 = 0.5` → va = `93.4 × 1.175` = **109.7** trước giáp.
- Borg bị va lúc S3 sẵn sàng → Gồng kích hoạt ngay, Borg không đổi vận tốc sau cú va đó; nếu Borg va trúng địch trong 3s sau khi Gồng hết thì S2 cộng 40% lượng hấp thụ.

### 5.6. Mẫu 3 — Ignatius 🟠 Phép ⭐⭐
Vai trò trong sân: bắn cầu lửa sau mỗi lần nảy, tích tầng Hỏa Ấn để nổ dây chuyền, dịch chuyển khi bị áp sát.

| Chỉ số sao 1 | Máu | SMVL | SMPT | Giáp | KP | Tốc đánh | Tốc bóng | Khối lượng | Bán kính |
|---|---|---|---|---|---|---|---|---|---|
| Ignatius | 1212 | 76 | 60 | 50.8 | 41.2 | 0.71 | 6.7 | 0.9 | 0.87 |

- **Đánh thường:** cầu lửa nhỏ (tốc 16, tầm 5.5) vào bóng địch gần nhất, 0.71 phát/giây, **76 phép**, +1 tầng Hỏa Ấn. Va chạm 40% = 30.4.
- **Nội tại — Hỏa Ấn & Bộc Phá Vô Tận:**
  - Tầng Hỏa Ấn trên bóng địch **không giới hạn**; ấn tồn tại `5 + 0.25 × 9` = 7.25s, làm mới mỗi khi nhận tầng.
  - Thiêu 3s, nhảy mỗi 0.5s: `(7 + 2 × 9 + 0.5 × số_tầng)` = **25 + 0.5n** phép/giây (thay mới, không cộng dồn).
  - Mỗi khi số tầng vượt một bội số của 6: **Hỏa Bạo** nổ bán kính 2.5, `60 + 18 × 9 + 0.6 × SMPT` = **258** phép lên mọi bóng địch trong vùng, bóng mang ấn −25% KP 4s. Nổ không tự găm thêm tầng.

| Chiêu | Sự kiện | Hồi chiêu | Hiệu ứng | Ghi chú chuyển đổi |
|---|---|---|---|---|
| S1 — Cầu Lửa | **[Nảy]** | 4.5s | Cầu lửa tốc 22 về bóng địch gần nhất, nổ khi trúng hoặc chạm tường, bán kính 2.2: `135 + 0.6 × SMPT` = **171** + 2 tầng | Bản cũ nhắm điểm |
| S2 — Đại Hỏa Cầu | **[HC]** khi sẵn sàng thì bắt đầu tích | 9s | Tích tối đa 2s, trong lúc tích tốc bóng −50%; bị va thì bắn ngay. `c = thời_gian_tích / 2`. Cầu tốc 16 bay theo hướng bay tới khi chạm bóng hoặc tường. Bán kính nổ `1.8 + 3.2c` (tối đa 5). Sát thương `120 × (0.6 + 0.4c) + (0.8 + 0.2 × min(1, 2c) + 1.25c) × SMPT` → **120 → 255**; ×1.25 nếu bóng địch dưới 30% máu; +2 tầng. Để lại biển lửa bán kính `max(1.8, 0.7 × R)` 4s, mỗi 0.5s **26** phép | Tầm 15–35 đv bản cũ bỏ: sân kín thì bay tới tường |
| S3 — Dịch Chuyển | **[Bị va]** | 12s mỗi lượt, tích **3 lượt** | Dịch chuyển tức thời 5 đv ra xa kẻ va (chọn chỗ trống gần nhất nếu vướng tường); tại điểm đến nổ bán kính 2: `80 + 0.3 × SMPT` = **98** + đẩy 1.5 + 1 tầng; +30% tốc bóng 1s | Hướng = ra xa kẻ va |
| S4 — Thiên Thạch | [NL] | — | Rơi vào điểm có **nhiều bóng địch nhất**; cảnh báo 1s; bán kính **6**: `(220 + 1.5 × SMPT) × 1.4` = **434** + hất tung 1s + **6 tầng** (luôn kích Hỏa Bạo). Dung nham bán kính 3.6 trong 8s, mỗi 0.5s **22.5** | Bán kính 10 bản cũ → 6 vì sân 20 × 20 |
| Phụ — Vòng Lửa | Bóng địch cận chiến vào trong 2.6 đv | 12s | Vòng lửa bán kính 3: `30 + 8 × 9 + 0.3 × SMPT` = **120** + 1 tầng + đẩy văng `4 + 0.3 × 9` = 6.7 đv | Không đổi |

**Tiến hóa trước trận**
| Ô | Lựa chọn | Hiệu ứng trong sân |
|---|---|---|
| Ô 1 | Hỏa Tốc | S1 tốc 30 |
| | Thiêu Rụi | Thiêu ×1.25 |
| | Bộ Pháp Chớp Nhoáng | S3 dịch chuyển 6.5 đv |
| | Biển Lửa Giam Cầm | Vòng Lửa thêm trói 0.75s |
| | Hư Ảnh Cháy Bùng | 0.3s sau S3, chỗ cũ cũng nổ như điểm đến |
| | Đại Hỏa Cầu Phá Đạn | Cầu S2 thiêu hủy mọi đạn địch bay qua |
| Ô 2 | Tường Lửa Chắn Lối ✎ | Vòng Lửa dựng thêm tường lửa dài 6 đv trong 4s. **Trong sân bóng, tường lửa là tường thật**: bóng địch nảy vào thì bị thiêu + 1 tầng |
| | Kích Nổ Cầu Lửa ✎ | Cầu S1 tự nổ sớm khi bay sượt qua bóng địch trong 1.9 đv (bản cũ: bấm lại để nổ) |
| | Hỏa Hồn Bùng Cháy | Bóng đang bị thiêu chậm 20% |
| | Hỏa Ngục Bất Diệt | Thiêu kéo dài 6s |
| | Thiên Thạch Tận Thế | S4 rộng ×1.2; bóng trong 2 đv ở tâm bị choáng 1.5s thay vì hất |
| | Tia Lửa Ma Thuật | Dùng S3 thì S1 hồi ngay |
| Ô 3 | Hố Đen Tro Tàn | S2 tích ≥ 90%: hút bóng địch trong 4 đv vào tâm, 0.45s sau mới nổ |
| | Pháp Sư Trọng Lực | Bỏ thiêu; mỗi lần trúng +1 tầng Trọng Lực (tối đa 6, 5s), mỗi tầng +6% sát thương nhận và −5% tốc bóng |
| | Phượng Hoàng Tái Sinh ✎ | Đòn chí tử: hóa trứng 2s (đứng yên, miễn sát thương) rồi sống lại 40% máu. Bản cũ 1 lần mỗi trận → **1 lần mỗi vòng** |

**Kiểm thử**
- Bóng địch có 5 tầng, trúng S1 (+2) → 7 tầng → vượt mốc 6 → Hỏa Bạo nổ **1 lần**. Bóng có 11 tầng trúng S4 (+6) → 17 tầng → chỉ vượt mốc 12 → nổ **1 lần**, không phải 2.
- S2 tích đủ 2s (c = 1), SMPT 60: `120 × 1.0 + 2.25 × 60` = **255**; bán kính nổ 5.

---

## 6. Hệ thống phải dựng (theo đợt)

| Hệ thống | Đợt |
|---|---|
| Vật lý bóng: nảy tường, va chạm có khối lượng, giữ tốc độ tối thiểu | 1 |
| Sát thương va chạm, đạn tự bắn, đạn đuổi, đạn xuyên | 1 |
| Kích hoạt chiêu theo sự kiện (mục 2.1) | 1 |
| Trạng thái: đứng hình, chậm, câm lặng, đẩy, kéo, khiên, bất tử | 1 |
| Tầng cộng dồn (Hỏa Ấn, Chảy Máu, Thủy Triều), sát thương theo thời gian | 1 |
| Vùng trên sân (lửa, võ đài, vực xoáy), cảnh báo trước khi nổ | 1 |
| Năng lượng S4 | 1 |
| Cửa hàng, chọn 3 bóng, chọn 3 tiến hóa, vòng đấu, vàng | 1 |
| Bóng giả, bóng phụ quay quanh, bóng neo đứng yên, xích nối 2 bóng | 2 |
| Thanh trạng thái đổi bộ chiêu, ngẫu nhiên (xúc xắc) | 2 |
| Combo chuỗi, va theo góc / mép / sau lưng, biến hình 2 dạng | 3 |
| Sao chép chiêu, tua thời gian, phân thân | 4 |

---

## 7. Cần bạn chốt trước khi làm

1. **"R" có phải Round (vòng) không?** Hay R là một phím bấm trong trận?
2. Trong trận người chơi **chỉ xem** hay **bấm được** (ví dụ bấm tung S4, hoặc bấm phóng bóng ở đầu vòng)?
3. Đối thủ mỗi vòng là **máy** (độ khó tăng dần) hay **đội của người chơi khác** (bất đồng bộ như các game đấu tự động)?
4. Có **nâng sao** (mua trùng 3 bản) không?
5. Nền tảng: **Unity** hay **web**?
6. Một vòng đấu dài bao lâu (gợi ý 20–60 giây) và một lượt chơi bao nhiêu vòng (gợi ý 10–15)?
