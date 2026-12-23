# TƯỚNG MẪU — GAME ĐẤU BÓNG (online)

> Ý tưởng thiết kế, chưa có code. Thay cho thang số ở `PHAN_TICH_TUONG_BONG.md` mục 5 (bản đó dùng chỉ số bản cũ, quá lớn). Từ giờ mọi tướng dùng **thang Classic** dưới đây.
> Gồm: luật chung, bóng Classic (mẫu gốc của bạn), và 5 tướng mẫu: **Elara, Valerius, Koda, Ignatius, Florian**. Các tướng còn lại để AI khác làm theo đúng khuôn này.

---

## 1. Vòng chơi
1. **Cửa hàng** (giữa các vòng): mua bóng, mua vật phẩm, đổi hàng.
2. **Vào trận**: quay **gacha nhận 3 bóng ngẫu nhiên** từ kho bóng đã có.
3. **Trước trận**: mỗi bóng chọn **3 tiến hóa** — 1 ở hàng A, 1 ở hàng B, 1 ở hàng C.
4. **Đánh theo vòng (Round)**: đội 3 bóng đấu đội 3 bóng của người chơi khác. Bóng tự nảy, tự va, tự dùng chiêu.
5. Hết vòng: thắng / thua → nhận vàng → quay lại cửa hàng.

## 2. Thang số chung

| Chỉ số | Classic | Nghĩa |
|---|---|---|
| **Máu** | 100 | Hết máu là bóng vỡ |
| **Dame** | 1 | Sát thương mỗi lần bóng chạm bóng địch |
| **Dame cộng thêm** (+D) | 0 | Từ vật phẩm, sao, tiến hóa. Nhiều công thức cộng thêm phần này |
| **Tốc độ** | Thường (1.0) | Tốc độ bay |
| **Độ nảy** | Thường (1.0) | Lượng tốc độ giữ lại sau khi chạm tường. Cao hơn 1 = nảy mạnh dần |
| **Độ bật** | Thường (1.0) | Lực đẩy bóng địch văng ra khi va |
| **Kích thước** | Thường (1.0) | Bóng to dễ trúng, dễ bị trúng |

- **Chạm** = chạm tường **hoặc** chạm bóng địch. **Chạm địch** = chỉ chạm bóng địch.
- **Choáng**: bóng đứng hình (tốc 0), không kích hoạt gì. **Câm lặng**: vẫn bay nhưng không kích hoạt chiêu / tiến hóa. **Làm chậm**: giảm tốc độ.

## 3. Luật thiết kế tướng

### 3.1. Khuôn tiến hóa A / B / C (theo bóng Classic)
| Hàng | Kiểu kích hoạt | Ví dụ ở Classic |
|---|---|---|
| **A** | **Mỗi lần chạm** — đổi chỉ số hoặc hiệu ứng của từng cú chạm | +5 mỗi lần chạm / nảy mạnh và hồi máu / chạm nổ và choáng |
| **B** | **Đếm số lần chạm** — cứ lần thứ N thì có hiệu ứng | Lần thứ 3 ×2 / 3 lần chạm tường thì siêu tốc / 2 lần chạm địch thì choáng |
| **C** | **Theo thời gian** — sau X giây, hoặc mỗi X giây | Sau 5s ×1.5 / sau 5s tăng tốc / mỗi 2s hồi máu |

### 3.2. Chuyển bộ chiêu bản cũ
- Quy ước gốc: **S1** → sự kiện thường xuyên, **S2** → va địch, **S3** → phòng thủ / thoát hiểm, **S4** → năng lượng đầy.
- **Không bắt buộc.** Chiêu nào hợp hơn thì đưa thẳng vào A / B / C làm lựa chọn tiến hóa. Tướng mẫu dưới đây đều làm vậy: nội tại là bản sắc luôn có, còn chiêu là thứ người chơi **chọn**.
- Nội tại giữ tinh thần bản cũ, đổi "đánh thường" thành **chạm** hoặc **phát bắn**.
- Mỗi tướng ghi rõ chiêu nào bản cũ biến thành lựa chọn nào (dòng "Nguồn").
- Số trong tướng mẫu là **điểm xuất phát**, cân bằng lại sau khi chơi thử.

### 3.3. Bóng Classic (mẫu gốc)
- Classic: 100 máu, Dame 1, độ nảy thường, độ bật thường.
- **Nội tại — Giá Trị Tăng:** mỗi lần chạm, Dame tăng **+2 + Dame cộng thêm** (cộng dồn trong vòng).

| Hàng | 1 | 2 | 3 |
|---|---|---|---|
| A | **Giá Trị Tăng**: mỗi lần chạm +5 + Dame cộng thêm | **Đàn Hồi**: nảy mạnh hơn và hồi máu khi nảy | **Va Chạm**: chạm thì nổ và choáng |
| B | **Giá Trị Tăng Cường**: mỗi lần chạm thứ 3 nhận gấp đôi giá trị Dame | **Sao 3**: 3 lần chạm tường thì phóng siêu tốc 3s | **Sao 2**: 2 lần chạm địch thì kẻ đó choáng 2s và nhận sát thương theo % máu |
| C | **Cấp Số Nhân**: sau 5s, giá trị sát thương ×1.5 | **Tăng Tốc**: sau 5s tăng tốc | **Hồi Phục**: sau 2s hồi 2 + Dame cộng thêm / 2 máu |

---

## 4. ELARA — Cung xoay quanh

**Bản sắc:** một cây cung bay vòng quanh bóng; cứ 3 giây bắn một mũi tên theo hướng cung đang chỉ. **Không tự ngắm** — muốn tự ngắm phải chọn tiến hóa (A1).

| Máu | Dame | Tốc độ | Độ nảy | Độ bật | Kích thước |
|---|---|---|---|---|---|
| 80 | 1 | Nhanh (1.15) | Thường | Yếu (0.7) | Nhỏ (0.8) |

**Vật thể quay quanh — Cung:** quay quanh bóng 1 vòng / 1.5s, bán kính gấp 1.6 bóng. Mỗi 3s bắn 1 mũi tên ra ngoài theo hướng cung đang chỉ (bay thẳng, xuyên không, dừng ở bóng địch đầu tiên hoặc tường). Mũi tên gây **Dame**.

**Nội tại — Linh Hoạt:**
- Đang bay ra xa bóng địch gần nhất: +20% tốc độ.
- **Tập Trung:** 5s không chạm địch (kể cả tên) → mũi tên kế tiếp ×1.5.
- Mỗi mũi tên trúng: Dame +1 (cộng dồn trong vòng). Elara không cần va để mạnh lên.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** (mỗi lần bắn / chạm) | **Ưng Nhãn** — cung **tự ngắm** bóng địch gần nhất khi bắn | **Liên Xạ** — mỗi lần bắn ra 3 mũi tỏa hình quạt, mỗi mũi 60% Dame | **Kéo Căng Dây** — mũi tên **xuyên** mọi bóng, ×2 Dame, nhưng bắn mỗi 4.5s |
| **B** (đếm chạm) | **Sao Băng Lùi** — mỗi lần **bị chạm**: bật ngược mạnh và bắn 3 sao băng về phía kẻ chạm, làm chậm 40% 1.5s (hồi 4s) | **Thuận Phong** — cứ 3 lần chạm tường: bắn ngay 1 mũi, không chờ 3s | **Tên Hình Nón** — cứ 2 lần bóng địch chạm Elara: 3 tên ngắn đẩy kẻ đó văng ra |
| **C** (thời gian) | **Tập Trung Tuyệt Đối** — Tập Trung sau 3s thay vì 5s, ×2 thay vì ×1.5 | **Cung Thủ Thần Tốc** — sau 5s đầu trận: bắn mỗi 1.5s thay vì 3s | **Thần Tiễn Phá Không** — mỗi 10s: tên khổng lồ tự ngắm, **xuyên tường**, ×5 Dame, choáng 0.5–1.5s theo quãng bay |

- **Nguồn:** A2 ← S1 Liên Xạ · A3 ← S2 Kéo Căng Dây · B1 ← S3 Sao Băng Lùi · B3 ← chiêu phụ Tên Hình Nón · C3 ← S4 Thần Tiễn · A1, B2, C1, C2 ← cây tiến hóa (Ưng Nhãn, Thuận Phong, Tập Trung Tuyệt Đối, Cung Thủ Thần Tốc).
- **Ghi chú cân bằng:** không chọn A1 thì tên bắn theo vòng quay, trúng nhờ may. Đây là điểm cố ý: A1 là lựa chọn "an toàn", A2 / A3 mạnh hơn nhưng phụ thuộc may mắn.

---

## 5. VALERIUS — Khiên và kiếm xoay quanh

**Bản sắc:** bóng to, nặng. Một khiên và một kiếm quay quanh, đối diện nhau: khiên chặn, kiếm chém.

| Máu | Dame | Tốc độ | Độ nảy | Độ bật | Kích thước |
|---|---|---|---|---|---|
| 140 | 1 | Chậm (0.85) | Thấp (0.9) | Mạnh (1.5) | To (1.3) |

**Vật thể quay quanh:**
- **Khiên:** chặn mọi đạn bay vào phía khiên, và đỡ một nửa sát thương nếu bóng địch chạm đúng phía khiên.
- **Kiếm:** quay cùng vòng, phía đối diện khiên. Bóng địch chạm vào kiếm nhận **Dame** (mỗi bóng tối đa 1 lần / 0.5s).
- Quay 1 vòng / 2s.

**Nội tại — Công Thủ:**
- Giảm 20% mọi sát thương nhận.
- Mỗi lần bị bóng địch chạm: +1 Phản Kích (tối đa 3). Lần chạm địch kế tiếp gây thêm **Phản Kích × (1 + Dame cộng thêm)**, rồi về 0.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** (mỗi lần chạm) | **Trụ Vững** — không bị đẩy văng; độ bật +50% | **Khiên Gai** — đạn bị khiên chặn bay ngược lại kẻ bắn | **Kiếm Dài** — kiếm quay xa hơn 50%, chém +1 Dame và làm chậm 20% 1s |
| **B** (đếm chạm) | **Khiên Chắn** — cứ 3 lần bị chạm: giơ khiên 1s (giảm 60% sát thương), rồi húc kẻ gần nhất: **choáng 1s + câm lặng 1s** | **Đâm Thẳng** — cứ 2 lần chạm tường: lao thẳng theo hướng bay, gây Dame + 8% máu đã mất của kẻ trúng | **Phản Xạ Binh Nghiệp** — mỗi lần khiên chặn được đạn: kiếm quay nhanh gấp đôi 2s |
| **C** (thời gian) | **Chiến Thần Bất Tử** — lần đầu máu dưới 25%: 4s không thể chết, +20% sát thương | **Cuồng Phong** — mỗi 6s: +45% tốc độ 1.5s và chém một vòng quanh người, làm chậm 30% | **Hộ Vệ Bất Bại** — sau 3s không bị chạm: mọc thêm khiên thứ hai đối diện (thay chỗ kiếm) tới khi bị chạm lần nữa |

- **Nguồn:** B1 ← S3 Khiên Chắn · B2 ← S2 Đâm Thẳng · A3 ← S1 Chém Vòng Cung · C1 ← S4 Chiến Thần Bất Tử · C2 ← chiêu phụ Cuồng Phong · A1, A2, B3, C3 ← cây tiến hóa (Trụ Vững, Khiên Gai, Phản Xạ Binh Nghiệp, Hộ Vệ Bất Bại).

---

## 6. KODA — Bám tường và lao

**Bản sắc:** sát thủ. Mỗi lần chạm tường thì **bám lại**, rồi phóng thẳng vào kẻ địch. Gây chảy máu cộng dồn.

| Máu | Dame | Tốc độ | Độ nảy | Độ bật | Kích thước |
|---|---|---|---|---|---|
| 100 | 1 | Nhanh (1.15) | Thường | Yếu (0.8) | Vừa (0.95) |

**Nội tại — Bám Tường:** mỗi lần chạm tường, Koda **dính vào tường 0.5s** (không bị chạm, không bị đạn trúng), rồi **phóng thẳng vào bóng địch gần nhất** với tốc ×2. Đây là cách Koda di chuyển: không nảy bình thường mà nhảy từ tường vào mồi.

**Nội tại — Chảy Máu:** mỗi lần chạm địch gắn 1 tầng (tối đa 5). Mỗi tầng gây 1 sát thương / giây trong 4s; chạm lại thì làm mới 4s.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** (mỗi lần chạm) | **Cào Loạn Xạ** — mỗi lần chạm địch cào 2 nhát: 2 × Dame, gắn 2 tầng | **Vồ Mồi** — cú phóng từ tường gây ×1.5 Dame và trói kẻ trúng 0.5s | **Móng Độc** — Chảy Máu tối đa 8 tầng |
| **B** (đếm chạm) | **Xé Toạc** — chạm địch đang đủ tầng tối đa: kích nổ toàn bộ Chảy Máu thành sát thương ngay, làm chậm 60% 1.5s, cộng 10% máu đã mất | **Bám Lâu** — cứ 3 lần bám tường: lần bám kế 1.5s, rồi lao với tốc ×3 | **Săn Mồi** — cứ 2 lần chạm địch: hồi 3 + Dame cộng thêm / 2 máu |
| **C** (thời gian) | **Thú Tính** — mỗi 10s: 3s hóa bóng đen, **đi xuyên** bóng địch; mỗi lần xuyên qua gắn 1 tầng | **Mùi Máu Tươi** — sau 5s: cú phóng luôn nhắm bóng địch **thấp máu nhất** thay vì gần nhất | **Đói Khát** — sau 5s không chạm địch: lần chạm kế ×2 Dame |

- **Nguồn:** Bám Tường ← chiêu phụ + S3 Vồ Mồi · A1 ← S1 Cào Loạn Xạ · A2 ← S3 · B1 ← S2 Xé Toạc · C1 ← S4 Thú Tính · A3, B2, B3, C2, C3 ← cây tiến hóa (mở rộng tinh thần "săn mồi").
- **Ghi chú:** đối thủ khắc chế Koda bằng bóng to đứng gần tường (Valerius A1), vì cú phóng bị chặn ngay.

---

## 7. IGNATIUS — Pháo lửa cộng dồn

**Bản sắc:** mỗi lần chạm tường bắn một cầu lửa. Tích tầng Hỏa Ấn trên kẻ địch để nổ dây chuyền.

| Máu | Dame | Tốc độ | Độ nảy | Độ bật | Kích thước |
|---|---|---|---|---|---|
| 90 | 1 | Thường (0.95) | Thường | Thường | Vừa (0.95) |

**Nội tại — Hỏa Ấn & Bộc Phá:**
- Mỗi lần chạm tường: bắn 1 cầu lửa nhỏ về bóng địch gần nhất, gây **Dame** và gắn 1 tầng Hỏa Ấn.
- Bóng địch mang ấn bị thiêu **1 + 0.2 × số tầng** sát thương / giây (tầng không giới hạn; mất hết sau 5s không nhận tầng mới).
- Cứ đủ mỗi 6 tầng: **Hỏa Bạo** nổ quanh kẻ đó, gây **3 × Dame** lên mọi bóng địch gần, kẻ mang ấn nhận thêm 25% sát thương 4s.
- Chạm địch trực tiếp chỉ gây 50% Dame (Ignatius là pháo, không phải bóng húc).

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** (mỗi phát / chạm) | **Cầu Lửa** — cầu lửa nổ lan, gắn 2 tầng lên mọi bóng trong vùng nổ | **Hỏa Tốc** — cầu lửa bay nhanh gấp rưỡi và tự đuổi mục tiêu | **Biển Lửa** — chỗ cầu lửa nổ để lại lửa 3s, bóng đi qua bị gắn 1 tầng / giây |
| **B** (đếm chạm) | **Đại Hỏa Cầu** — cứ 3 lần chạm tường: bắn cầu lửa lớn, càng bay càng to, ×3 Dame, gắn 2 tầng | **Dịch Chuyển** — cứ 2 lần bị chạm: dịch chuyển ra xa kẻ chạm, chỗ đến nổ đẩy lùi | **Tường Lửa** — cứ 4 lần chạm tường: dựng một **tường lửa thật** 4s ngang sân; bóng nảy vào tường lửa bị thiêu và gắn tầng |
| **C** (thời gian) | **Thiên Thạch** — mỗi 12s: cảnh báo 1s rồi thiên thạch rơi vào chỗ đông bóng địch nhất, ×5 Dame, gắn **6 tầng** (luôn gây Hỏa Bạo) | **Hỏa Ngục Bất Diệt** — thiêu kéo dài gấp đôi; sau 6s trận, thiêu mạnh thêm 50% | **Phượng Hoàng Tái Sinh** — lần đầu vỡ trong vòng: hóa trứng 2s (bất động, miễn sát thương) rồi sống lại 40% máu |

- **Nguồn:** nội tại ← nội tại Hỏa Ấn + đánh thường · A1 ← S1 Cầu Lửa · B1 ← S2 Đại Hỏa Cầu · B2 ← S3 Dịch Chuyển · C1 ← S4 Thiên Thạch · B3 ← chiêu phụ + nhánh Tường Lửa · A2, A3, C2, C3 ← cây tiến hóa.

---

## 8. FLORIAN — Thưởng Hoa (làm lại)

**Bản sắc:** kiếm sĩ đuổi theo hoa. Hoa mọc trên sân; Florian dừng lại, tụ lực, rồi **lao thẳng về phía hoa**, đâm xuyên mọi thứ trên đường.

| Máu | Dame | Tốc độ | Độ nảy | Độ bật | Kích thước |
|---|---|---|---|---|---|
| 100 | 1 | Thường (1.0) | Thường | Thường | Vừa (0.95) |

**Nội tại — Thưởng Hoa:**
- Mỗi 4s một **Hoa** mọc ở chỗ ngẫu nhiên trên sân (tối đa 3 hoa cùng lúc). Bóng địch không nhặt được hoa.
- Khi có hoa trên sân, mỗi lần Florian **chạm** (tường hoặc địch): Florian **dừng lại, tụ lực 0.5s**, rồi **lao thẳng tới hoa gần nhất** với tốc ×2.5 (**Đâm Lao**).
  - Bóng địch nằm trên đường lao nhận **2 × Dame**.
  - Tới nơi thì **hái hoa**: Dame +1 trong cả vòng, hoa nở 4 cánh theo 4 hướng Đông–Tây–Nam–Bắc, mỗi cánh gây Dame lên bóng địch nó chạm.
- Trong 0.5s tụ lực Florian đứng yên, đây là lúc dễ bị đánh. Đánh đổi cho cú lao mạnh.
- *Cách hiểu khác (nếu bạn muốn):* chính **bóng địch** chạm hoa thì Florian lập tức tụ lực và lao về phía hoa đó, biến hoa thành bẫy. Đổi bằng một dòng trong luật, phần còn lại giữ nguyên.

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** (mỗi lần chạm) | **Ném Hoa** — mỗi lần chạm địch, ném 1 hoa **cắm lên bóng địch**. Hoa đi theo kẻ đó, nên cú Đâm Lao kế tiếp lao thẳng vào nó | **Vườn Hoa** — hoa mọc mỗi 2s, tối đa 5 hoa | **Đâm Lao Xuyên Tim** — Đâm Lao gây 3 × Dame thay vì 2 và đẩy bóng địch văng ngang |
| **B** (đếm chạm) | **Tứ Ấn** — cứ 3 hoa hái được: bóng địch gần nhất bị gắn 4 ấn Đông–Tây–Nam–Bắc 5s. Florian chạm nó **từ đúng hướng** một ấn thì phá ấn đó (2 × Dame); phá đủ 4 ấn: **choáng 1.5s** | **Phân Ảnh** — cứ 2 cú Đâm Lao: một phân ảnh lao ngược từ phía bên kia hoa, gây Dame lên mọi bóng trên đường | **Thế Thủ** — cứ 3 lần bị chạm: 1s đỡ mọi sát thương; ai chạm vào lúc đó bị **choáng 1s** |
| **C** (thời gian) | **Kiếm Thế Tứ Ấn** — mỗi 12s: trong 4s, mọi bóng địch đều mang 4 ấn; mỗi lần phá đủ 4 ấn, Florian đâm một nhát **xuyên cả sân** (×4 Dame) | **Vũ Bước** — sau 2s không lao: cú Đâm Lao kế **không cần tụ lực** | **Lướt Hoa** — sau mỗi cú Đâm Lao: 1.5s miễn sát thương và khống chế, hồi 2 + Dame cộng thêm / 2 máu |

- **Nguồn:** nội tại Đâm Lao ← nội tại Đâm Lao cũ · hoa ← "ấn" của Tứ Ấn bản cũ đổi thành vật thể trên sân · B1 ← S1 Tứ Ấn · B2 ← S2 Phân Ảnh · B3 ← S3 Thế Thủ · C1 ← S4 Kiếm Thế Tứ Ấn · C3 ← chiêu phụ Lướt · A1, A2, A3, C2 ← mới, xoay quanh việc ném và trồng hoa.
- **Ghi chú:** Florian là tướng đầu tiên có **vật thể sinh trên sân** (hoa). Hệ thống này dùng lại được cho tướng khác (bánh răng của Roxie, bóng giả của Alice).

---

## 9. Tóm tắt 5 tướng mẫu

| Tướng | Kiểu bóng | Cách gây sát thương chính | Hệ thống mới cần dựng |
|---|---|---|---|
| Classic | Bóng thuần | Dame tăng theo số lần chạm | Đếm chạm, Dame cộng dồn |
| Elara | Nhỏ, nhanh, giòn | Tên bắn từ cung xoay quanh | Vật thể quay quanh, đạn |
| Valerius | To, nặng, trâu | Kiếm xoay + phản kích | Khiên chặn đạn theo hướng, giảm sát thương |
| Koda | Vừa, sát thủ | Phóng từ tường + chảy máu | Bám tường, đi xuyên, tầng cộng dồn |
| Ignatius | Pháo | Cầu lửa mỗi lần chạm tường + nổ tầng | Vùng trên sân, tường lửa (tường tạm thời) |
| Florian | Kiếm sĩ | Đâm Lao về phía hoa | Vật thể sinh trên sân, chạm theo hướng (ấn) |

## 10. Khung trống cho AI làm tiếp các tướng khác
```markdown
## <TÊN> — <bản sắc 3–5 chữ>
**Bản sắc:** <1–2 câu: bóng này di chuyển và gây sát thương thế nào>

| Máu | Dame | Tốc độ | Độ nảy | Độ bật | Kích thước |
|---|---|---|---|---|---|
| | 1 | | | | |

**Vật thể quay quanh / vật thể trên sân:** <nếu có>
**Nội tại — <tên>:** <luôn có; giữ tinh thần nội tại bản cũ>

| | 1 | 2 | 3 |
|---|---|---|---|
| **A** (mỗi lần chạm) | | | |
| **B** (đếm chạm) | | | |
| **C** (thời gian) | | | |

- **Nguồn:** <chiêu bản cũ nào thành lựa chọn nào>
- **Ghi chú:** <khắc chế, cân bằng, hệ thống mới>
```
Luật: Máu quanh 80–140, Dame gốc luôn 1; hàng A = mỗi lần chạm, B = đếm chạm, C = theo thời gian; mỗi lựa chọn một câu, có số cụ thể; ghi "Nguồn" cho từng lựa chọn lấy từ bản cũ.
