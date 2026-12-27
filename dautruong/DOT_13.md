# ĐỢT 13 — Antony, Cassia

> Tài liệu ý tưởng, **không có code**. File này có đủ: chỉ số, chiêu, luật chạy từng bước, nhánh, hoạt ảnh, ngoại hình, cách AI chơi, bài thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `200/300/400` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. "Hồi 7→5 · 40" là hồi chiêu giây và mana. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng. Khiên = giáp ảo.
> Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Rớt vực là chết ngay, không gì cứu được.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Antony** | **Đấu Sĩ Hỗn Hợp** | 1520 +172 | 62 +3.5 | 30 +3.9 | 31 +1.8 | 0.68 +2.5% | 3.45 | theo vũ khí | Mana 330 +40 | `#d9a21b` |
| **Cassia** | Đấu Sĩ PT | 1550 +170 | 54 +2.9 | 28 +3.8 | 31 +1.8 | 0.68 +2.5% | 3.45 | 2.2 | Bể Máu | `#b3122e` |

---

## 1. ANTONY — Quân Vương Hoàng Kim
> **Đấu Sĩ Hỗn Hợp** là vai trò đặc biệt, hiện chỉ Antony có: **ba vũ khí vật lý** (⚔ Trường Kiếm, 🪓 Rìu, 🛡 Kiếm Khiên) và **ba vũ khí phép** (🏹 Cung, 🔱 Thương, 🗡 Dao Găm).

*Sáu vũ khí, một người cầm. Không biết món nào sẽ ra, nhưng món nào ra cũng giết được. Dùng chiêu, đổi vũ khí, dùng chiêu tiếp: chuỗi không đứt thì địch không kịp thở.*

### Nội tại 1 — Đại Tội: Kiêu Ngạo
- **Càng đánh càng cứng:** mỗi 3s giao tranh nhận 1 tầng, tối đa 10. Mỗi tầng: +2 +0.2/cấp **giáp và kháng phép**. Rời giao tranh 5s thì mất 1 tầng mỗi giây.
- **Khinh kẻ yếu:** so **% máu hiện tại**. Địch có % máu thấp hơn Antony: nhận **thêm 10%** sát thương từ Antony, và gây **ít hơn 10%** lên Antony.
- **Điểm yếu:** Antony thấp % máu hơn địch thì phần thứ hai tắt hẳn.

### Nội tại 2 — Đạo Của Quân Vương: sáu vũ khí
Đang cầm vũ khí nào thì có thưởng của vũ khí đó.

| Vũ khí | Tầm | Sát thương mỗi đòn | Tốc đánh | Chuỗi đánh thường | Thưởng khi cầm |
|---|---|---|---|---|---|
| ⚔ **Trường Kiếm** | 2.0 | 100% SMVL | ×1.0 | Chém → đâm → chém | +8% sát thương, giảm 8% sát thương nhận |
| 🏹 **Cung** | 5.5 | 45% SMPT *(phép)* | ×1.2 | Bắn tên | Cứ 3s cầm cung: +0.5 tầm, tối đa **7.0**. +5% sát thương |
| 🔱 **Thương** | 2.8 | 57% SMPT *(phép)* | ×1.0 | Đâm → xoay → quét | +10% tốc chạy, +12% sát thương **chiêu** |
| 🪓 **Rìu** | 2.0 | 125% SMVL | ×0.8 | Bổ → bổ → vung ngang | Cứ 3s: đòn kế **lao tới** địch trong 4 đv. Hút máu 10%, giảm 10% sát thương nhận |
| 🛡 **Kiếm Khiên** | 1.8 | 85% SMVL | ×1.0 | Chém → ủi → quét | +15 +1.5/cấp giáp và kháng phép, giảm 20% sát thương từ kẻ ở xa hơn 4 đv |
| 🗡 **Dao Găm** | 1.5 | 42% SMPT *(phép)* | ×1.3 | Đâm liên tục | Cứ 3s: đòn kế **dịch chuyển ra sau lưng** địch trong 4 đv. +12% tốc chạy; mỗi đòn thêm 6 +1/cấp +5% SMPT sát thương **chuẩn** |

Đòn thứ ba của Thương (quét) và Kiếm Khiên (quét) trúng mọi địch trong tầm. Đòn ủi làm chậm 20% trong 0.5s, **không** đẩy.

### Nội tại 3 — Thân Theo Binh Khí: chỉ số tự chuyển
Cầm vũ khí nào, cơ thể Antony **tự dồn chỉ số** sang thứ vũ khí đó cần. Đánh thường, Đòn Xuất Trận và cả bộ chiêu đều dùng chỉ số **sau khi chuyển**.

| Vũ khí | Loại sát thương | Mất | Nhận |
|---|---|---|---|
| ⚔ **Trường Kiếm** | Vật lý | 25% giáp, **toàn bộ SMPT** | SMPT thành SMVL. Mỗi 1 giáp mất: **+0.5 SMVL** |
| 🏹 **Cung** | **Phép**, kể cả đánh thường | 35% giáp, **toàn bộ SMVL** | SMVL thành SMPT. Mỗi 10 giáp mất: **+2% tốc chạy**, tối đa 15% |
| 🔱 **Thương** | **Phép**, kể cả đánh thường | 25% giáp, **toàn bộ SMVL** | SMVL thành SMPT. Mỗi 1 giáp mất: **+0.5 tăng tốc chiêu** |
| 🪓 **Rìu** | Vật lý | 30% kháng phép, toàn bộ SMPT | SMPT thành SMVL. Mỗi 10 kháng phép mất: **+1.5% hút máu**, tối đa 8% |
| 🛡 **Kiếm Khiên** | Vật lý | Toàn bộ SMPT, rồi 25% SMVL | SMPT thành SMVL trước. Sau đó mỗi 1 SMVL mất: **+0.5 giáp và +0.5 kháng phép** |
| 🗡 **Dao Găm** | **Phép**, kể cả đánh thường; kèm chuẩn | 40% giáp, **toàn bộ SMVL** | SMVL thành SMPT. Mỗi 1 giáp mất: **+0.5% tốc đánh**, tối đa 25% |

**Tỉ lệ đổi:** 1 SMPT = **0.6 SMVL** · 1 SMVL = **1.6 SMPT**. Mua đồ vật lý hay phép đều không phí.
**Cầm vũ khí phép** (🏹 🔱 🗡) thì hút máu thành hút máu phép, xuyên giáp thành xuyên phép. **Cầm vũ khí vật lý** (⚔ 🪓 🛡) thì ngược lại.

**Ví dụ** *(cấp 9, đồ cho +75 SMVL, +70 SMPT, +40 giáp; làm tròn)*:
| | SMVL | SMPT | Giáp | Kháng phép | Nhận thêm |
|---|---|---|---|---|---|
| Chỉ số gốc | 165 | 70 | 101 | 45 | — |
| ⚔ Trường Kiếm | **220** | 0 | 76 | 45 | — |
| 🏹 Cung | 0 | **334** | 66 | 45 | +7% tốc chạy |
| 🔱 Thương | 0 | **334** | 76 | 45 | +13 tăng tốc chiêu |
| 🗡 Dao Găm | 0 | **334** | 61 | 45 | +20% tốc đánh |
| 🛡 Kiếm Khiên | 155 | 0 | **127** | **71** | — |

*(Bảng chưa cộng tầng Kiêu Ngạo và thưởng khi cầm.)*

### Chiêu phụ — Biến Chuyển
| Ô | Hồi | Tác dụng |
|---|---|---|
| P | 2 | Đổi sang vũ khí **kế tiếp**, tung ngay **Đòn Xuất Trận** của vũ khí đó. **Dùng S1, S2 hoặc S3 thì P hồi ngay** |

- **Vũ khí kế tiếp là ngẫu nhiên**, bốc ngay khi vũ khí trước vừa ra. Không bao giờ ra lại món đang cầm hoặc món vừa cất. Món nào vắng mặt 8 lần đổi liên tiếp thì lần sau chắc chắn ra.
- **Muốn chọn thì dùng S2:** nhấn giữ để chọn vũ khí ra trận kế tiếp.
- Trên màn hình luôn hiện vũ khí **đang cầm** và vũ khí **kế tiếp**, cả hai bên đều thấy.

**Vết Vàng — thứ nối các vũ khí với nhau.** S1, S2, S3 trúng địch thì để lại **Vết Vàng** 3s. Đòn Xuất Trận trúng kẻ có Vết Vàng thì **Nối Đòn**: có thêm hiệu ứng ở cột cuối và xóa vết.

Mọi Đòn Xuất Trận gây 30 +6/cấp +35% SMVL. Vũ khí phép (🏹 🔱 🗡): 30 +6/cấp **+21% SMPT**, sát thương phép.

| Rút ra | Đòn Xuất Trận | ✨ Nối Đòn thêm |
|---|---|---|
| ⚔ Trường Kiếm | Lướt chém 2.5 đv | +50% sát thương đòn này, S1 đang hồi giảm 1s |
| 🏹 Cung | Nhảy lùi 2.5 đv, bắn một tên 7 đv | Trói 0.6s |
| 🔱 Thương | Đâm dài 4 đv | Kéo địch lại 1.5 đv |
| 🪓 Rìu | Nhảy bổ xuống trong 3 đv, trúng vùng 1.5 đv | Hất tung 0.4s |
| 🛡 Kiếm Khiên | Ủi khiên 2 đv; khiên 40 +8/cấp +3% máu tối đa, 2s | **Đẩy 1.5 đv** |
| 🗡 Dao Găm | Hiện ra sau lưng địch trong 4 đv, đâm một nhát | Câm lặng 0.5s |

### Ba chiêu, mỗi chiêu sáu bản
**Sáu vũ khí dùng chung lượt và hồi chiêu** của từng ô: dùng S1 bằng Cung là mất một lượt S1 của cả bộ.

| Ô | Lượt tích trữ *(theo cấp chiêu 1→5)* | Hồi mỗi lượt | Mana |
|---|---|---|---|
| **S1** | **3 / 3 / 4 / 4 / 5** | 6→4.5s | 25. Riêng Thương: **40, tăng dần** |
| **S2** | **1 / 1 / 2 / 2 / 2** | 11→8s | 40 |
| **S3** | 1 | 13→10s | 40 |

**S1 — Vương Lệnh:** đòn chính của vũ khí. Đầu hiệp đầy lượt, hai lần dùng cách nhau ít nhất 0.4s. **Dùng lại cùng một vũ khí** lên cùng một địch trong 3s: chỉ còn 75% sát thương *(trừ Thương)*, nên xen kẽ vũ khí luôn đau hơn.
| Vũ khí | Tác dụng |
|---|---|
| ⚔ | **Trảm Vương:** chém thẳng dài 4 đv, rộng 1.2 đv: 50→135 +48% SMVL. Trúng ở 1 đv cuối: +25% |
| 🏹 | **Xuyên Vân:** kéo cung 0.4s, tên xuyên 9 đv: 45→130 **+25% SMPT**, sát thương phép, càng xa càng đau, tối đa +25% ở 7 đv |
| 🔱 | **Kim Thương:** ném giáo 7 đv: cây đầu 42→112 **+21% SMPT**, mỗi cây thêm gây 25% cây đầu, sát thương phép. **Trúng từ một nửa số giáo trở lên:** trả lại ngay lượt vừa dùng, và lần sau ném thêm 1 cây, tối đa 4. **Rất hao mana:** 40, mỗi lần ném tiếp trong 4s tốn thêm 20 |
| 🪓 | **Bổ Núi:** báo 0.4s, bổ vùng 2 đv trước mặt: 60→150 +52% SMVL, hất tung 0.5s |
| 🛡 | **Khiên Xung:** lao 3 đv, dừng ở địch đầu tiên: 38→100 +32% SMVL, **đẩy 2 đv** |
| 🗡 | **Bão Dao:** ném 5 dao hình quạt 4.5 đv: tổng 42→120 **+23% SMPT**, sát thương phép. Từ sau lưng địch: +30% |

**S2 — Ấn Vũ Khí:** một chiêu làm hai việc.
1. **Chạm hoặc giữ đều cường hóa 3 đòn đánh thường kế** trong 5s, theo vũ khí **đang cầm**. **Đổi vũ khí thì ấn vẫn giữ**, nên lấy được sức của vũ khí này đánh bằng vũ khí kia.
2. **Nhấn giữ để chọn vũ khí kế tiếp:** năm vũ khí không cầm lần lượt sáng lên, **mỗi món sáng 0.75s**. **Buông ra lúc món nào đang sáng thì món đó ra trận kế tiếp**, rồi bấm P để rút. Chạm nhanh thì giữ nguyên món ngẫu nhiên.

Hệ số ghi theo SMVL; đánh ra bằng vũ khí phép (🏹 🔱 🗡) thì **nhân 0.6 và tính theo SMPT**, là sát thương phép. Ví dụ +20% SMVL thành +12% SMPT.
| Bấm khi cầm | Mỗi đòn trong 3 đòn kế |
|---|---|
| ⚔ | Thêm 25→65 +20% SMVL, chậm 25% 1s |
| 🏹 | Một mũi tên vàng tự bay theo vào địch trong 7 đv: 20→60 +18% SMVL |
| 🔱 | Quét thêm vòng 2.5 đv quanh người: 20→60 +20% SMVL; đòn thứ ba kéo địch trúng lại 1 đv |
| 🪓 | Hút máu thêm 15%, gây thêm 4% máu đã mất của địch |
| 🛡 | Khiên 25→65 +2% máu tối đa, 3s. Đòn thứ ba choáng 0.4s |
| 🗡 | +40% tốc đánh, thêm 12→36 +8% SMVL sát thương chuẩn |

**S3 — Vương Bộ** *(hồi 13→10 · 40 mana)*: sống sót, di chuyển, giành thế.
| Vũ khí | Tác dụng |
|---|---|
| ⚔ | **Thế Thủ:** giơ kiếm 0.8s, giảm 60% sát thương nhận. Bị đánh trúng thì chém trả ngay 2.5 đv: 60→160 +50% SMVL, choáng 0.5s |
| 🏹 | **Bật Lùi:** nhảy lùi 4 đv, rải tên xuống chỗ cũ vùng 2 đv: 45→125 **+21% SMPT**, sát thương phép, chậm 35% 1.5s |
| 🔱 | **Chống Thương:** chống giáo nhảy qua đầu địch 4.5 đv, trong lúc nhảy không thể cản phá; đáp xuống 1.5 đv: 45→125 **+21% SMPT**, sát thương phép |
| 🪓 | **Gầm Vang:** miễn khống chế 1.2s, hồi 4% máu tối đa + 12% máu đã mất; địch trong 3 đv chậm 30% 1.5s |
| 🛡 | **Khiên Vàng:** giơ khiên 1.5s, chặn mọi đạn bay từ 120° trước mặt, giảm 50% sát thương cận chiến từ phía đó. Đi được, chậm 30%. Kết thúc: đập khiên 2 đv, 45→125 +35% SMVL |
| 🗡 | **Bóng Vàng:** biến mất 0.4s, hiện ra trong 4 đv, tàng hình 1s. Đòn đầu từ tàng hình để lại Vết Vàng |

### S4 — Khai Mở Giới Luật: Vương Quốc Hoàng Kim
| Hồi · Mana | Tác dụng |
|---|---|
| 110/95/80 · 100 | Báo 0.7s, kéo mọi tướng trong 5 đv vào **Vương Quốc**: đấu trường tròn bán kính 6 đv, tồn tại **12/14/16s**. Lúc mở: 320/480/640 +115% SMVL lên địch *(bấm khi cầm vũ khí phép: +69% SMPT, sát thương phép)* |

**Luật của Vương Quốc:**
- **Phán quyết:** địch còn **10% máu trở xuống** thì bị áp chế, quỳ xuống và **chết**. **Antony cũng chịu luật này, ở mức 5%.**
- Mọi thứ của Antony mạnh lên:

| Thứ | Bình thường | Trong Vương Quốc |
|---|---|---|
| Tầng Kiêu Ngạo | 3s một tầng, tối đa 10 | 1.5s một tầng, tối đa 15 |
| Khinh kẻ yếu | 10% / 10% | 18% / 18% |
| Thưởng vũ khí | ×1 | **×1.5** *(tầm, sát thương mỗi đòn và nhịp 3s giữ nguyên)* |
| Phần chỉ số bị mất khi chuyển | Mất đủ | **Chỉ mất một nửa**, phần nhận giữ nguyên *(SMVL, SMPT vẫn đổi hết)* |
| P Biến Chuyển | 2s | 1s |
| S1, S2, S3 | — | +10/15/20% sát thương, hồi nhanh hơn 25% |

### Nối đòn: món nào ra cũng dùng được
Vũ khí kế ngẫu nhiên, nên **mỗi Đòn Xuất Trận tự đưa Antony về đúng cự ly của vũ khí đó**. Không cần đúng thứ tự.

| Món ra | Tự đưa về cự ly | Đánh tiếp bằng |
|---|---|---|
| ⚔ Trường Kiếm | Lướt vào sát | S1 Trảm Vương |
| 🏹 Cung | Nhảy ra xa, trói địch | S1 Xuyên Vân vào kẻ đang bị trói |
| 🔱 Thương | Kéo địch vào tầm trung | S1 Kim Thương, khó trượt vì địch vừa bị kéo |
| 🪓 Rìu | Nhảy vào, hất tung | S1 Bổ Núi ngay khi địch rơi xuống |
| 🛡 Kiếm Khiên | Ủi vào, đẩy địch ra | S1 Khiên Xung nếu sau lưng địch là tường hoặc vực |
| 🗡 Dao Găm | Ra sau lưng địch | S1 Bão Dao, +30% vì từ sau lưng |

**Khi có thời gian chọn bằng S2, đây là các cặp mạnh nhất:**
| Chuỗi | Các bước |
|---|---|
| **Vào trận** | 🏹 S1 Xuyên Vân → S2 giữ, chọn 🔱 → P *(kéo)* → S1 Kim Thương, trúng thì ném tiếp |
| **Dứt điểm** | 🪓 S1 Bổ Núi → S2 giữ, chọn 🗡 → P ra sau lưng → 3 đòn dao nhanh mang ấn Rìu → S1 Bão Dao |
| **Đẩy xuống vực** | S1 bất kỳ để lại vết → S2 giữ, chọn 🛡 → P đẩy 1.5 đv → S1 Khiên Xung đẩy thêm |
| **Thoát thân** | S2 giữ, chọn 🏹 → S1 để lại vết → P nhảy lùi trói → S3 Bật Lùi |

### Luật chạy
1. **P cắt đoạn thu chiêu:** S1–S3 đã ra đòn thì bấm P được ngay, bỏ phần thu tay về. Không cắt được đoạn lấy đà. Đây là chỗ làm chuỗi mượt, phải làm đúng.
2. Đổi vũ khí mất 0.15s, Đòn Xuất Trận ra trong 0.1s sau đó. Không có địch trong tầm: vẫn đổi, vẫn di chuyển theo hướng đang quay.
3. **P hồi ngay** khi S1, S3 **bắt đầu tung** hoặc S2 **buông ra**, không cần trúng. Bị ngắt lúc lấy đà thì không được hồi.
4. Đòn Xuất Trận không tính là S1–S3: không tạo Vết Vàng, không làm P hồi. Mana 0.
5. **Vết Vàng:** một địch chỉ có một vết, trúng thêm thì làm mới 3s. S2 để lại vết ở **mỗi đòn cường hóa**. S3 Gầm Vang không gây sát thương nên không để lại vết.
6. Đòn Xuất Trận trúng nhiều người: ai có vết thì người đó chịu Nối Đòn.
7. **S2 nhấn giữ:**
    - Giữ quá 0.2s là vào chế độ chọn. Vẫn đi và đánh thường được; không dùng S1, S3, S4, P cho tới khi buông.
    - Thứ tự sáng luôn cố định để dễ nhớ: ⚔ → 🪓 → 🛡 → 🏹 → 🔱 → 🗡, bỏ qua món đang cầm, bắt đầu từ ⚔. Mỗi món đổi có một tiếng "tách".
    - Hết một lượt năm món (3.75s) mà chưa buông thì tự chọn món đang sáng cuối cùng.
    - Mana, lượt, ấn và việc làm P hồi đều tính **lúc buông**. Bị choáng, hất tung, câm lặng khi đang giữ: hủy, không mất gì, món kế vẫn như cũ.
    - Món đã chọn thay cho món ngẫu nhiên, và **không bị luật "không ra lại món vừa cất"**. Rút xong thì món sau lại ngẫu nhiên.
    - Địch thấy vòng vũ khí đang chạy và thấy món được chọn.
    - **Ấn:** chỉ có một ấn cùng lúc, bấm lại là thay ấn cũ. Đòn trượt không mất lượt. Ấn không tính là chiêu với trang bị.
8. **Nhịp 3s** của Rìu và Dao: đếm khi đang cầm, đầy thì chờ tới đòn kế; đổi đi rồi đổi lại thì đếm tiếp chỗ cũ. Tầm cộng thêm của Cung mất khi cất cung.
9. **Kim Thương:**
    - "Từ một nửa" làm tròn lên: 1 cây cần trúng 1, 2 cần 1, 3 cần 2, 4 cần 2. Chỉ tính trúng **tướng**; vật triệu hồi, ảo ảnh không tính.
    - Trúng ít nhất 1 nhưng chưa đủ nửa: không trả lượt, số giáo giữ nguyên. Trượt hết: không trả lượt, về 1 cây.
    - Trả lượt ngay khi cây quyết định vừa trúng. Các cây ném cách nhau 0.12s, xòe nhẹ 6° để không tự động trúng hết.
    - Mana: 40 → 60 → 80 → 100… không có trần. Sau 4s không ném thì về 40. **Không đủ mana thì không ném được**, đây là thứ duy nhất chặn chuỗi ném.
    - Số giáo nhớ khi đổi vũ khí, hiện bằng giáo nhỏ sau lưng. 15s không ném thì về 1 cây.
    - **Khống chế và đẩy của S1:** mỗi địch chỉ bị hất tung bởi Bổ Núi và bị đẩy bởi Khiên Xung **1 lần mỗi 4s** cho mỗi loại; những lần sau chỉ có sát thương. Nhờ vậy không thể dùng 5 lượt đẩy liền ra vực.
10. Chiêu đang bay (tên, giáo, dao) giữ bản đã bắn, dù Antony đã đổi vũ khí.
11. **Trần khống chế:** choáng, trói, hất tung, câm lặng từ Antony lên một địch cộng lại tối đa **2s trong mỗi 5s**. Vượt thì đổi thành chậm 30% cùng thời lượng. Kéo và đẩy vẫn chạy.
12. **Chuyển chỉ số:**
    - Luôn tính lại từ **chỉ số gốc** = tướng + cấp + trang bị *(đã nhân các món tăng theo %)*. **Không** tính từ kết quả của vũ khí trước, nếu không đổi vài vòng là số phình ra.
    - Tầng Kiêu Ngạo, giáp thưởng của Kiếm Khiên, tăng giảm tạm thời cộng **sau** khi chuyển, không bị lấy đi.
    - Đổi ngay lúc vũ khí mới vào tay, **trước** Đòn Xuất Trận. Máu tối đa và mana không bao giờ bị chuyển.
    - Tên, giáo, dao đang bay giữ chỉ số và loại sát thương lúc bắn ra. Nhát phụ của ấn 🏹 tính theo vũ khí **đang cầm** lúc đánh.
    - Hồi chiêu chốt theo tăng tốc chiêu **lúc bấm**. Bấm chiêu bằng Thương thì hồi nhanh hơn, đổi vũ khí sau đó không làm đổi.
    - Phần sát thương chuẩn của Dao Găm và của ấn 🗡 luôn là chuẩn, dù cầm vũ khí nào.
    - Đòn thường bằng 🏹 🔱 🗡 là phép nhưng **vẫn chí mạng được** và vẫn kích nội tại đánh trúng của trang bị. Đây **không** phải Đòn Phép cộng thêm; cả đòn là phép.
    - **Trang bị ghi theo % SMVL hoặc % SMPT** mà chỉ số đó đang bằng 0: đổi ngược theo tỉ lệ ở trên để tính, giữ nguyên loại sát thương ghi trên món. Ví dụ Kiếm Song Sinh "+60% SMVL" khi cầm Cung thì tính bằng +36% SMPT.
    - Bảng chỉ số trên màn hình phải đổi theo vũ khí, số tăng màu xanh, số giảm màu đỏ.
13. Mọi lần lướt, nhảy, kéo đều dừng ở mép vực và tường. Riêng **đẩy** thì đưa địch xuống vực được.
14. **Vương Quốc:**
    - Viền là tường vàng: không ai ra vào, đạn không xuyên qua. Va vào viền tính là **đập tường**. Bên trong **không có vực**; cột và vật cản của sàn biến mất tạm thời.
    - Bị choáng trong 0.7s báo: hủy, hoàn nửa hồi. Không có địch nào trong 5 đv: không cho bấm.
    - Phán quyết xét **máu thật**, không tính khiên, mỗi 0.1s. Áp chế lúc này không xóa được bằng thanh tẩy. Quỳ 0.8s rồi chết.
    - Kẻ đang **bất tử** thì không bị phán quyết cho tới khi hết bất tử. Kẻ có **hồi sinh** thì vẫn hồi sinh.
    - Antony và địch cùng chạm mức trong một nhịp: cả hai chết, tính hòa.
    - Hết địch, hết giờ, hoặc Antony chết thì đóng lại. Ai đang đứng ở chỗ sàn đã vỡ thì được đặt về mặt sàn gần nhất. Vòng lửa thu hẹp sân không gây sát thương bên trong.
    - Võ Đài: đồng đội trong 5 đv cũng bị kéo vào, nhưng không chịu và không hưởng luật nào.

| Cấp | Nhánh 1 *(Kho Báu)* | Nhánh 2 *(Võ Thần)* | Nhánh 3 *(Ngạo Mạn)* |
|---|---|---|---|
| **3** | **Rút Gươm Nhanh:** sau khi đổi vũ khí +20% tốc chạy 1s | **Vết Sâu:** Vết Vàng kéo dài 4.5s | **Ngạo Khí:** vào hiệp với 3 tầng Kiêu Ngạo |
| **6** | **Tay Quen:** thưởng của vũ khí vừa cất còn 2s | **Đòn Nặng:** Nối Đòn gây thêm 40% sát thương | **Không Thèm Né:** đủ tầng tối đa thì giảm 8% sát thương nhận |
| **9** | **Giáo Vô Tận:** Kim Thương bắt đầu từ 2 cây, tối đa 5; mỗi lần ném tiếp chỉ tốn thêm 12 mana | **Ấn Kép:** Ấn Vũ Khí cường hóa 5 đòn | **Vua Không Lùi:** thấp máu hơn địch thì vẫn còn một nửa Khinh Kẻ Yếu |
| **12** | **Mở Kho:** một lần giữ S2 chọn được **hai món**: buông chọn món kế, giữ lại trong 1s để chọn món sau nữa | **Song Vũ:** Đòn Xuất Trận kèm bóng vàng của vũ khí kế, 40% sát thương, không có Nối Đòn | **Ngai Vàng:** trong Vương Quốc Antony không chịu mức 5%; đổi lại mức của địch còn 7% |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đổi vũ khí | Buông tay, vũ khí cũ hóa bụi vàng | Tay chộp vũ khí mới từ vòng sau lưng, xoay người theo đà | Tiếng kim loại khác nhau cho mỗi loại |
| Đánh thường | Mỗi vũ khí một dáng đứng: kiếm thẳng lưng, rìu hạ thấp, dao khom | Vệt vàng mảnh theo lưỡi | Tia vàng nhỏ |
| S1 | Vũ khí sáng viền vàng | ⚔ một nét dọc · 🏹 vệt thẳng xuyên sân · 🔱 hàng giáo nối đuôi · 🪓 nét cong bổ xuống · 🛡 vòng cung khiên · 🗡 quạt dao | Khựng vừa, ký hiệu Vết Vàng hiện trên người địch |
| S2 giữ | Vòng vũ khí sau lưng xoay, từng món sáng 0.75s | Buông: món được chọn bật lên đỉnh, chớp vàng hoặc tím | — |
| S2 | Vuốt tay dọc vũ khí | Hình vũ khí nhỏ hiện trên vai, đếm 3 | Đòn cường hóa có vệt dày gấp đôi |
| S3 | Mắt liếc địch | Động tác riêng từng vũ khí | Thế Thủ đỡ trúng: chớp vàng, khựng mạnh |
| Nối Đòn | — | Vết Vàng vỡ thành mảnh kính vàng | Tiếng "keng" cao dần theo số lần nối liên tiếp |
| S4 | Giơ tay: "Quỳ xuống." | Sàn hóa gạch vàng loang từ chân, cột đền mọc quanh, sáu vũ khí khổng lồ cắm thành vòng | Kẻ bị phán quyết quỳ, bóng ngai vàng đè xuống, tan thành bụi vàng |

### Ngoại hình
**Ba điểm 🔑:** vòng **năm vũ khí** xòe như hào quang sau lưng · vương miện gãy một bên · áo choàng trắng một vai, lót tím.

| | |
|---|---|
| Khung | Cao 1,95 đv, vai rộng 0,75, dáng thẳng, cằm hơi hất |
| Màu | Chủ vàng `#d9a21b` · phụ trắng ngà `#f3ead6` · nhấn tím sẫm `#4a2a6e` · tóc bạch kim `#e8dcb0` |
| Dựng khối | Giáp ngực hộp vát, vai trái một mảng tròn; áo choàng 〰 vai phải tới gót; găng sắt to |
| Vũ khí | Sáu món khác hẳn nhau khi tô đen: kiếm thẳng dài 1,3 · cung cong 1,4 · thương 2,2 · rìu lưỡi rộng 0,7 · khiên tròn 0,9 kèm kiếm ngắn · hai dao 0,4 |
| Vòng sau lưng | Năm vũ khí không cầm, cỡ 60%, xòe quạt nửa vòng. **Món kế tiếp ở trên cùng và sáng hơn** |
| Chuyển chỉ số | Nét sáng trên giáp chảy về nơi được dồn: ⚔ hai cánh tay · 🏹 mắt và đầu tên, 🔱 chân trụ và bàn tay · 🪓 ngực · 🛡 toàn thân giáp dày thêm · 🗡 hai chân. Phần giáp bị lấy bớt thì mờ đi. **Vũ khí vật lý ánh vàng, vũ khí phép (🏹 🔱 🗡) ánh tím**, để địch nhìn màu là biết cần chống loại nào |
| Tầng Kiêu Ngạo | Nét vàng lan dần trên giáp; đủ 10 tầng thì cả bộ giáp sáng |
| Thấp máu hơn địch | Nét vàng tắt, mặt cau lại |

**Điệu bộ:** đứng khoanh tay, vũ khí tự nổi bên cạnh; đi chứ không chạy khi địch thấp máu hơn. Thoại: "Quỳ xuống.", "Ngươi được phép thua."

**🤖 Tự chơi**
- **Chọn vũ khí theo cự ly.** Trên 5 đv: Cung. 3–5 đv: Thương, Rìu. Dưới 3 đv: Trường Kiếm, Dao Găm. Địch sắp xả chiêu hoặc bắn xa dày: Kiếm Khiên.
- **Chọn theo giáp của địch.** Địch nhiều giáp, ít kháng phép: ưu tiên S1 và ấn ở **Cung, Thương, Dao Găm**. Địch nhiều kháng phép: ưu tiên **Trường Kiếm, Rìu, Kiếm Khiên**. Hai bên đều dày: Dao Găm, vì có sát thương chuẩn. **Đừng cầm Dao Găm hoặc Cung lúc địch sắp xả chiêu vật lý lớn**, vì đang mất nhiều giáp nhất; P sang Kiếm Khiên.
- **Mua đồ:** trộn cả SMVL và SMPT đều được. Gợi ý theo thứ tự: giày Thép hoặc Thủy Ngân → Ma Vực Chùy → Kiếm Song Sinh → Giáp Phù Văn → Giáp Cuồng Chiến; kích hoạt Rìu Lốc.
- **Nhịp chính:** S1 → P → S1 → P, chen 1 đòn thường ở giữa. Mỗi chiêu làm P hồi, nên **đừng dùng hai S1 liền ở cùng vũ khí**, trừ Thương.
- **Giữ 1 lượt S1** làm dự phòng khi địch còn trên 40% máu; dưới mức đó thì xả hết.
- **Chạm S2** khi món ngẫu nhiên đã hợp với cự ly và giáp địch. **Giữ S2** khi không hợp, hoặc khi cần đúng một món: 🛡 lúc địch sát vực hoặc sắp xả chiêu, 🗡 để dứt điểm, 🏹 để thoát.
- Giữ S2 khi đang ở ngoài tầm địch hoặc địch đang bị khống chế. AI cũng phải **chờ món sáng lên rồi mới buông**, có độ trễ phản xạ như mọi hành động khác, không được chọn tức thì.
- Món ngẫu nhiên không hợp mà S2 đang hồi: vẫn P để lấy Đòn Xuất Trận, rồi P tiếp.
- Ấn Rìu khi địch dưới 50% máu hoặc mình dưới 50%.
- **S3 giữ lại** cho lúc bị dồn: Trường Kiếm chống cận chiến, Khiên chống đạn, Rìu chống khống chế, Dao và Cung để thoát.
- **Kim Thương:** ném tiếp khi vừa được trả lượt và còn mana. **Luôn chừa 100 mana cho S4** nếu S4 sắp hồi, và 40 cho S3. Từ 3 cây trở lên thì ném lúc địch bị kéo, trói hoặc hất tung. Trượt hai lần liền thì đổi vũ khí.
- **S4** khi địch còn **25–55% máu** và Antony có % máu cao hơn; hoặc sàn có vực mà mình đang sát mép; hoặc cần chặn địch chạy.
- **Cấm:** S4 khi Antony dưới 25% máu, trừ khi địch dưới 15%; nhảy lùi bằng Cung khi sau lưng là góc tường; dùng cả ba chiêu ở cùng một vũ khí.

**🤝 Võ Đài** — Vai Sát thương, phụ Mở. Nhốt **một** tướng chủ lực địch vào Vương Quốc để tách khỏi đồng đội. Cứu bạn bằng Khiên Xung.
**👁 Gặp Antony** — Nhìn món trên cùng sau lưng để biết đòn sắp tới. **Giữ % máu cao hơn Antony** là tắt nửa nội tại: cấu trước, đừng đổi đòn khi đang thấp. Antony cầm **Cung hoặc Dao Găm là lúc mềm nhất**, dồn sát thương vật lý vào đó; cầm Khiên thì đợi. Nửa kho vũ khí gây phép (ánh tím), nửa gây vật lý (ánh vàng), nên **mua chống cả hai**, mua lệch một bên là bị đánh vào bên kia. Có Vết Vàng trên người thì lùi 3s. **Thương là lúc phải né nhất:** bước ngang để Antony trúng dưới một nửa số giáo là chuỗi ném đứt; ném càng lâu Antony càng cạn mana. Vòng vũ khí đang chạy nghĩa là Antony không dùng được chiêu: lao vào lúc đó. Hết lượt S1 thì P chậm lại còn 2s, đó là lúc phản công. Trong Vương Quốc: dồn sát thương lớn, vì Antony chết ở 5% máu; dưới 20% máu thì giữ chiêu thủ và khiên hồi để không chạm 10%.

---

## 2. CASSIA — Ác Quỷ của Máu và Chiến Tranh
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
| S4 | Cái giá là ngọn lửa đốt bể, đốt máu | — | Tiếng gầm trúng tướng hồi **8%** |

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
| | 🩸 Bể **đầy** | 💔 Bể **chưa đầy** |
|---|---|---|
| Khoảng yên | **5s** không mất gì | **2s** không mất gì |
| Sau đó | Bể cháy liên tục, **càng lúc càng nhanh**: giây đầu 10% máu tối đa, mỗi giây sau thêm 4% | Tự đốt **5s**: mỗi giây 8% máu tối đa, **trừ bể trước, hết bể thì trừ máu thật** |
| Kết thúc | Khi bể cạn | Khi hết 5s đốt |
| Có chết không | **Không thể bị tiêu diệt** | Địch không giết được, nhưng **tự đốt hết máu thì chết** |
| Lâu nhất | Khoảng 8 / 10 / 12s | 7s |

**Chung cho cả hai kiểu:**
- Hóa thân gầm lên: 280/420/560 +95% SMPT quanh 3.5 đv.
- +15/22/30% sát thương, +20/25/30% tốc chạy, tầm đánh 3 đv. S1–S3 **luôn ra bản Huyết, không mất máu, không tốn bể**, vẫn hồi máu khi trúng, hồi chiêu nhanh hơn 30%.
- **Sát thương nhận vào không trừ máu** mà thành **Nợ Máu**. Khi bắt đầu cháy, mỗi giây cháy thêm 25% số Nợ Máu còn lại. Bị đánh nhiều thì bể cạn nhanh, dạng quỷ hết sớm.
- Trong dạng quỷ, bể **không nạp thêm**. Hết dạng: Nợ Máu còn lại xóa.

### Luật chạy
1. **S1:** Cassia vẫn đi, đánh và dùng chiêu khác trong 1s chờ. Vùng quạt đi theo người; hướng khóa ở **0.3s cuối**. Cassia bị choáng hoặc hất tung lúc này: mất nhát quét. Mỗi địch dính tối đa 2 giọt, giọt thứ hai 40% sát thương.
2. Vì vậy combo chính là **bấm S1 rồi dùng S3 hoặc S2 để áp địch vào vùng quét** đúng lúc nó nổ.
3. **S2:** hồi chiêu tính từ lần bấm cuối, hoặc khi hết 3s chờ. Mỗi lần bấm trả giá và xét bản Huyết riêng. Mỗi lần bấm nạp bể một lần dù trúng mấy người.
4. **S3 chạm và giữ:** giữ quá 0.25s là vào thế ném, giữ tối đa 1.5s, đi chậm 40%. Thương dừng ở **địch đầu tiên**, cắm cạnh chân; trượt thì cắm cuối tầm, hoặc trước tường và mép vực.
5. **Bấm lại S3** không tốn giá, và là bản Huyết nếu lần ném là bản Huyết. **Không có thương trong tay:** Cassia đánh bằng vuốt máu, tầm 1.5, −15% sát thương; S2 không bấm được. S1 vẫn bấm được, nhưng nhát quét chỉ ra nếu thương **đã về tay lúc hết 1s**. Không bấm lại trong 3s thì thương bay về tay.
6. Lao tới thương: không thể cản phá, dừng ở mép vực. Hồi chiêu tính từ lúc thương về tay.
7. **P** không dùng được khi còn dưới 20% máu, nên không tự chết. Bể đầy thì phần dư mất, vẫn được thưởng. Máu mất không qua khiên, không kích phản đòn. Không dùng được trong dạng quỷ.
8. **S4 "đầy"** xét lúc bấm, bể từ 99% sức chứa trở lên. Lấy đà 0.5s không thể cản phá. Hồi chiêu đếm từ lúc **hết dạng**.
9. **Thứ tự mỗi giây khi cháy:** tính lượng cháy + 25% Nợ Máu → trừ khỏi Nợ Máu phần vừa trả → trừ bể → kiểu 💔: phần bể không đủ thì trừ máu thật. Chia thành nhịp 0.25s cho mượt.
10. **Kiểu 💔 tự đốt chết** thì không hồi sinh, vì lúc đó bể đã bằng 0.
11. Trong dạng quỷ vẫn bị choáng, đẩy, kéo. **Rớt vực vẫn chết ngay.** Kết liễu không tác dụng cho tới khi hết dạng.
12. **Giảm hồi máu** của địch chỉ tác động máu thật, không giảm lượng nạp bể. Mức −50% sau hồi sinh nhân riêng với giảm hồi máu của địch.
13. **Hồi sinh:** 1s được bóng quỷ ôm, không nhận sát thương, không làm gì được, không bị đẩy. Xóa hiệu ứng xấu. Đang chờ nhát quét S1 thì mất. Theo luật chung, một đòn chí tử chỉ kích một thứ cứu mạng, nội tại này trước trang bị.
14. Máu tối đa đổi giữa hiệp thì sức chứa đổi theo, giữ nguyên **số** máu đang có trong bể.
15. **Trả giá máu, theo thứ tự:** lúc đòn bắt đầu tung *(bị ngắt khi lấy đà thì không mất gì)* → bể có đủ giá "bể gánh" không? Đủ: trừ bể, ra bản Huyết. Không đủ: **không trừ lẻ bể**, trừ toàn bộ giá vào máu thật, ra bản thường.
16. Giá máu trừ thẳng vào máu, không qua khiên, không kích phản đòn, không tính là bị đánh. **Không bao giờ tự giết:** thiếu máu thì chỉ trừ tới còn 1% máu tối đa.
17. **Hồi khi trúng:** mỗi lần bấm chỉ hồi một lần, dù trúng mấy tướng. S1 hồi 5% ngay khi giọt máu **hoặc** nhát quét trúng, cái nào tới trước; nhát quét trúng thì cộng thêm 2%. Trúng lính, ảo ảnh, vật triệu hồi: không hồi.
18. **Tính lượng hồi:** % ghi ở bảng × (1 + thưởng Khế Ước) × giảm hồi máu của địch × mức sau hồi sinh → so với 110% máu thật đã mất của lần bấm đó → lấy số **lớn hơn**. Bể gánh thì máu thật mất là 0, nên không cần so.
19. Thưởng Khế Ước tính theo máu **sau khi đã trả giá**.
20. Trong 5s tự đốt của kiểu 💔, máu hồi vẫn vào máu thật, nên đánh trúng liên tục thì bù được phần lớn ngọn lửa.

| Cấp | Nhánh 1 *(Khế Ước)* | Nhánh 2 *(Chiến Tranh)* | Nhánh 3 *(Morvath)* |
|---|---|---|---|
| **3** | **Máu Đặc:** đòn thường nạp 2.5% thay vì 1.5% | **Mưa Máu:** giọt máu S1 chậm 45% | **Vết Cắt Sâu:** P chuyển vào bể gấp 1.3 lần máu mất |
| **6** | **Uống Cạn:** lần ③ của S2 hồi thêm 4% máu tối đa mỗi tướng trúng | **Thương Dài:** S3 ném xa 10 đv, choáng 0.4s khi trúng | **Mùi Máu:** địch dưới 40% máu thì Cassia +15% tốc chạy về phía họ |
| **9** | **Yêu Thương Méo Mó:** hồi sinh thì chỉ bị giảm hồi máu 25% | **Tử Chiến:** quét S1 trúng kẻ đang bị khống chế +35% sát thương | **Quỷ Đói:** trong dạng quỷ, mỗi chiêu trúng tướng trả bớt 5% máu tối đa Nợ Máu |
| **12** | **Không Rời Nhau:** hồi sinh thì **không khóa P**, và còn bể sức chứa 30% | **Vũ Điệu Bất Tận:** S2 đủ ba lần trúng thì bấm được lần ④: quét tròn 3.5 đv, 90→210 +50% SMPT | **Chân Thân:** kiểu bể đầy yên 7s, thân to hơn 20%, S2 ③ rộng gấp rưỡi; đổi lại sau khi hết dạng bị chậm 25% 3s |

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
| Đang cháy | — | Viền người cháy đỏ, càng gần cạn càng trắng | Hết: lớp quỷ nứt vỡ, Cassia quỳ một gối |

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
- **S4 kiểu đầy:** khi địch trong 5 đv và Cassia dưới 60% máu, hoặc địch vừa tung chiêu cuối. Không để tới lúc sắp chết mới bấm.
- **S4 kiểu chưa đầy:** chỉ khi máu thật + bể **trên 55% máu tối đa**, và địch dưới 35% máu hoặc cần chịu một chiêu cuối. Đang cháy máu thật mà còn dưới 15%: đánh mọi chiêu chắc trúng để hồi.
- **Đã hồi sinh:** chơi như đấu sĩ thường, giữ S3 để rút.
- **Cấm:** P khi dưới 35% máu, trừ khi nó làm đầy bể; S4 khi đang đứng cách vực dưới 3 đv mà địch còn chiêu đẩy; dùng S4 chỉ để đuổi.

**🤝 Võ Đài** — Vai Mở. Hóa quỷ rồi đứng chịu đòn thay bạn. Bạn hỗ trợ nên hồi cho Cassia lúc thấp máu, khi đó mọi hồi máu mạnh hơn tới 70%.
**👁 Gặp Cassia** — **Nhìn bình máu.** Sắp đầy thì lùi, đừng để ba nhát S2 trúng. **Né được chiêu là Cassia mất máu thật**, nên lướt và bước ngang đáng giá hơn đỡ đòn. Quạt đỏ trên sàn: có 1s để bước ra. Đánh sớm khi bể còn dưới 10%: lúc đó Cassia **không hồi sinh được**. Hóa quỷ thì **chạy, thả diều hoặc đẩy xuống vực**; phải đứng lại thì cứ đánh, vì Nợ Máu làm bể cạn nhanh hơn. Sau hồi sinh: dồn hết, khi đó không còn đường lùi nào. Mang giảm hồi máu.

---

## 3. Bài thử
**Antony**
1. Bấm S1 rồi P ngay khi đòn vừa ra: không có đoạn đứng khựng, P hồi lại ngay.
2. Bấm P 60 lần: không lần nào ra lại món đang cầm hoặc vừa cất, món nào cũng xuất hiện, không món nào vắng quá 8 lần.
3. S1 cấp 5 có 5 lượt. Dùng 1 lượt bằng Cung rồi đổi sang Rìu: còn 4 lượt.
4. S2 bằng Rìu, đổi sang Dao Găm: 3 đòn dao có hút máu và sát thương theo máu đã mất.
5. Kim Thương trúng 3 lần liên tiếp: số lượt S1 không giảm, lần thứ tư ném 4 cây, mana đã tốn 40 + 60 + 80. Ném 4 trúng 1: mất lượt, lần sau vẫn 4 cây. Trượt hết: lần sau 1 cây.
6. Đang cầm Cung, giữ S2: sáng ⚔ 0.75s → 🪓 0.75s → 🛡… Buông ở giây thứ 1: món kế là Rìu, P rút ra Rìu. Bị choáng lúc đang giữ: không mất lượt, không mất mana.
7. Dùng Khiên Xung 3 lần liên tiếp vào một địch trong 4s: chỉ lần đầu đẩy 2 đv.
8. Antony 60% máu, địch 70%: không có thưởng Khinh Kẻ Yếu. Địch xuống 59%: có ngay.
9. Trong Vương Quốc, địch 11% máu nhận 2% sát thương: quỳ rồi chết. Antony còn 5%: Antony chết.
10. Nối Đòn liên tục 5s: tổng thời gian địch bị khống chế không quá 2s.
11. Đúng số trong bảng ví dụ ở Nội tại 3. Đổi vũ khí 20 lần rồi về Trường Kiếm: SMVL vẫn 220, giáp vẫn 76.
12. Địch 200 giáp, 30 kháng phép: đánh thường và S1 của Cung, Thương, Dao Găm giảm theo kháng phép; của Trường Kiếm, Rìu, Kiếm Khiên giảm theo giáp.
13. Bắn Xuyên Vân rồi đổi sang Kiếm Khiên lúc tên đang bay: tên vẫn gây sát thương phép với số lúc bắn.

**Cassia**
14. Bể 1%, bấm S1: bể vẫn 1%, máu thật mất 4%, ra bản thường. Bể 10%, bấm S1: bể còn 8%, máu thật không mất, ra bản Huyết.
15. Máu tối đa 3000, bể 0, đang bị giảm hồi máu 60%, đầy máu, S1 giọt trúng và nhát quét trượt: mất 120, hồi 132 *(mức sàn 110%, không phải 62)*. Trượt hết: mất 120, hồi 0.
16. Còn 2% máu, bể 0, bấm S1: còn 1% máu, không chết.
17. Chưa bị ai đánh, bấm S4 với bể đầy cấp 1/2/3: hết dạng sau khoảng 8.4 / 10.3 / 11.9s. Bị đánh nhiều: hết sớm hơn.
18. S4 kiểu chưa đầy với 30% máu, bể 0, không trúng ai: chết vì tự đốt ở khoảng giây thứ 6.
19. Chết khi bể 40%: hồi sinh với 40% máu tối đa; S4 và P khóa tới hết hiệp. Chết lần nữa: chết hẳn.
20. Chết khi bể 5%: chết hẳn. Bị đẩy xuống vực khi bể đầy hoặc khi đang hóa quỷ: chết hẳn.
21. Ném thương rồi bấm S2: bị từ chối. Bấm lại S3: lao tới, đẩy đúng 2 đv.
22. Cassia đang hóa quỷ trong Vương Quốc của Antony, máu 8%: chưa bị phán quyết. Hết dạng: bị phán quyết ngay, bể đã cạn nên không hồi sinh.

**Trận đấu**
23. AI cầm Antony dùng ít nhất 5 vũ khí khác nhau, cả chạm lẫn giữ S2, trong mỗi hiệp dài trên 20s.
24. Đấu mỗi tướng 50 trận với 6 tướng mẫu, báo tỉ lệ thắng và thời gian trung bình mỗi hiệp.
