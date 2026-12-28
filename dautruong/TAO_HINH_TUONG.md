# TẠO HÌNH ĐỦ 64 TƯỚNG — DỰNG THẲNG TRONG GAME

> Bản mô tả để AI làm code dựng nhân vật **trực tiếp bằng khối 3D trong Three.js**. Không cần Tripo, Meshy hay Blender. Tài liệu này không có code.
> Phong cách, camera, hiệu ứng: `DO_HOA.md`. Diễn biến từng chiêu: bảng Hoạt ảnh trong `6_TUONG_MAU.md` và `DOT_2.md` … `DOT_12.md`.

# PHẦN A — QUY TẮC DỰNG CHUNG

## A1. Nguyên tắc
1. **Mỗi tướng là một con rối ghép khối:** khối tròn, trụ, hộp vát cạnh, nón, tấm mỏng uốn cong. Ghép quanh một bộ khớp chung.
2. **Dáng trước, chi tiết sau.** Mỗi tướng có đúng **3 điểm nhận dạng** (ghi 🔑). Làm to và rõ 3 thứ đó, mọi thứ khác giữ đơn giản.
3. **Khoảng 25–45 khối mỗi tướng**, tính cả vũ khí. Quá 60 khối là đang làm chi tiết không ai thấy.
4. Màu phẳng, 2 tông sáng tối, viền mực `#14121f`. Không dùng ảnh bề mặt, trừ **khuôn mặt** vẽ 2D dán lên đầu.
5. Vải, tóc, khăn là dải 3–6 đốt, tự đung đưa theo chuyển động (ghi 〰).

## A2. Năm khung thân
| Khung | Cao | Rộng vai | Dáng | Nhịp đi |
|---|---|---|---|---|
| **Nhỏ** | 1,65 đv | 0,55 | Đầu to, chân ngắn | Nhanh, nảy |
| **Gọn** | 1,85 đv | 0,65 | Cân đối, eo rõ | Nhẹ, linh hoạt |
| **Cao** | 1,98 đv | 0,65 | Mảnh, chân dài | Dài bước, lướt |
| **Vạm vỡ** | 2,00 đv | 0,95 | Vai rộng, tay to | Chắc, dồn trọng tâm |
| **Đồ sộ** | 2,25 đv | 1,20 | Thân hình khối, đầu nhỏ | Nặng, sàn rung nhẹ |

Đầu cao khoảng 0,55 đv ở mọi khung; bàn tay và bàn chân to hơn thật 1,3 lần.
**Khớp:** hông, bụng, ngực, cổ, đầu; mỗi tay có vai, khuỷu, cổ tay; mỗi chân có háng, gối, cổ chân. Điểm gắn: `tay_phai`, `tay_trai`, `lung`, `nguc`, `dau`, `hong`.

## A3. Khuôn mặt
Một ảnh 2D vẽ bằng nét cọ dán lên nửa trước của đầu: lông mày, mắt, miệng. Mỗi tướng 4 mặt: **thường, gầm, đau, thắng**. Từ camera trận đấu chỉ đọc được lông mày và mắt, nên vẽ hai thứ đó thật đậm. Mũi chỉ là một nét.

**Kiểu mắt:** *sắc* (xếch, hẹp), *tròn* (to, sáng), *nặng* (mí sụp, bình thản), *phát sáng* (không tròng), *che* (kính, mặt nạ, bóng mũ).

## A4. Động tác dựng bằng khớp
- Mỗi động tác là 3–5 **dáng chính** nối nhau, theo nhịp: giữ dáng lấy đà → vung rất nhanh → giữ dáng cuối → về chỗ.
- Bộ chung cho mọi tướng dáng người: đứng, chạy, chạy lùi, trúng đòn, bay lùi, choáng, hất tung, gục.
- Bộ theo vũ khí (dùng lại được): một tay, hai tay nặng, đâm dài, song đao, tay không, cung nỏ, súng ngắn, súng dài, phép.
- Riêng từng tướng: S1–S4, chiêu phụ, dáng thắng.
- Mục **Điệu bộ** ở mỗi tướng là thứ khiến hai tướng cùng bộ động tác vẫn khác nhau. Không được bỏ.

## A5. Làm một tướng theo thứ tự
1. Khung thân và khối chính, tô toàn đen. Xem ở cỡ 100 điểm ảnh: nhận ra chưa?
2. Thêm 3 điểm 🔑, rồi màu.
3. Mặt, viền mực, vệt sáng sau lưng.
4. Đứng, chạy. 5. Đánh thường. 6. Bốn chiêu. 7. Hiệu ứng.

**Tổng 4 màu mỗi tướng:** chủ / phụ / nhấn / tóc. Da mặc định `#e3b08c` nếu không ghi khác.

---

# PHẦN B — 64 TƯỚNG

## ĐỢT 1

### Valerius — Kỵ sĩ khiên
Khung **Vạm vỡ**, thấp trọng tâm. Màu `#5aa9ff` / `#24406e` / `#ffcf5a` / `#3b2a24`.
- 🔑 Khiên cánh diều cao từ cằm tới ống chân, đầu sư tử giữa khiên · giáp vai trái to gấp đôi · khăn choàng xanh đậm tới hông 〰
- **Đầu:** tóc nâu vuốt sau, râu ngắn, sẹo lông mày trái, mắt nặng. **Đồ:** giáp tấm vát góc, vạt vải trước đùi.
- **Vũ khí:** kiếm bản rộng 1,1 đv, mũi vuông.
- **Điệu bộ:** khiên đi trước, người theo sau; không bao giờ nhảy.

### Ryoma — Kiếm khách gió
Khung **Gọn**. Màu `#ff5a7a` / `#2b2f45` / `#f4efe6` / `#1f1a24`.
- 🔑 Khăn đỏ hồng quấn cổ dài gần tới đất, chia 3 dải 〰 · nón rơm đeo sau lưng · katana cán trắng
- **Đầu:** tóc đen búi vội, mai lòa xòa, cọng cỏ ở miệng, mắt sắc. **Đồ:** áo vạt chéo xanh than hở vai phải có quấn băng, quần ống rộng, dép cỏ.
- **Vũ khí:** katana 1,3 đv, vỏ kiếm bên hông trái.
- **Điệu bộ:** đứng nghiêng, tay luôn hờ trên cán; chém xong tra kiếm mới tính là hết đòn. Ba dải khăn sáng dần theo Kiếm Khí.

### Vesper — Sát thủ bóng tối
Khung **Gọn**, luôn cúi thấp. Màu `#8a5cff` / `#201a30` / `#c8f06a` (độc) / tóc trắng `#e8e4f2`.
- 🔑 Mũ trùm nhọn như mỏ chim · áo choàng rách đuôi én 〰 · hai mắt tím sáng trong bóng mũ
- **Đồ:** áo bó tối, đai chéo ngực gài 4 dao nhỏ, khăn che nửa mặt.
- **Vũ khí:** hai dao găm cong 0,5 đv, một cầm ngược.
- **Điệu bộ:** đi bằng mũi chân, không bao giờ đứng thẳng; đứng yên thì xoay dao.

### Ignatius — Pháp sư hỏa ấn
Khung **Cao**. Màu `#ff7a3a` / `#3a1f28` / `#ffd76a` / tóc đỏ sẫm dựng `#a8321e`.
- 🔑 Cổ áo lớn dựng sau đầu như ngọn lửa · trượng cháy sém cao hơn người · tóc như lửa, ngọn tóc sáng cam 〰
- **Đầu:** nam trẻ, cười nhếch, mắt sắc, vết than trên má. **Đồ:** áo dài đỏ nâu xẻ tà, găng một tay cháy cụt ngón.
- **Vũ khí:** trượng gỗ đen 2,2 đv, đầu xoắn kẹp cục than hồng.
- **Điệu bộ:** ngạo nghễ, tay trái nghịch đốm lửa.

### Elara — Cung thủ sao băng
Khung **Cao**, nữ, tai nhọn. Màu `#7ad67a` / `#2c5a45` / `#ffe08a` / `#dfeee0`.
- 🔑 Đuôi ngựa bạch kim cao và dài tới hông 〰 · cung như đôi cánh chim cao gần bằng người · hai tà áo dài sau hông 〰
- **Đầu:** kẹp tóc hình sao, mắt tròn xanh lá. **Đồ:** áo da cổ cao, giáp vai phải, ống tên ngang lưng dưới.
- **Điệu bộ:** chạy lùi mà mặt vẫn nhìn địch; bắn xong hất tóc.

### Roxie & T-Zero — Thợ máy và thiết vệ
**Roxie:** khung **Nhỏ**, nữ. Màu `#ffb030` / `#4a5a6a` / `#e0563a` / tóc cam đất `#c8643a`.
- 🔑 Kính bảo hộ to đẩy lên trán · cờ lê dài gần bằng người · hai búi tóc rối
- **Đồ:** quần yếm lấm dầu, găng cao su to, túi đồ nghề hông leng keng, ba lô chứa thỏi Hợp Kim xanh lam, càng nhiều càng cao. **Điệu bộ:** lóng ngóng mà nhanh, lau mũi bằng găng.

**T-Zero:** cao 2,8 đv, thân hình trứng, đầu là vòm kính (Roxie ngồi bên trong khi lái), hai tay trụ to kết thúc bằng nắm đấm, chân ngắn ba khớp, ống khói sau lưng. Vàng cam, sọc cảnh báo đen, đèn mắt đổi màu: xanh yên, đỏ giận. **Từ 10 Hợp Kim** tay phải thành súng Gatling, 25 thì thêm giàn tên lửa trên vai, 30 thì viền giáp phát sáng lam. **Siêu Chiến Cơ (40):** thân gập ngang, sải cánh 3,6 đv, hai Gatling dưới cánh, ba ống phản lực xanh, vòm kính vẫn thấy Roxie. Khi bị thương hiện các mảng giáp rơi dần.

---

## ĐỢT 2

### Theron — Thương binh ủi tường
Khung **Vạm vỡ**. Màu `#e0c070` / `#8c2f2f` / `#f5e6b8` / tóc nâu `#5a3a24`.
- 🔑 Mũ trụ đồng có mào đỏ dọc đầu · trường thương 2,6 đv · khiên tròn nhỏ buộc cẳng tay trái
- **Đồ:** giáp ngực đồng tạc múi, váy da sọc, khăn vai đỏ ngắn 〰, ống chân đồng. Mắt ẩn dưới mũ, cằm bạnh.
- **Điệu bộ:** kỷ luật, bước đều, mọi cú đâm là một đường thẳng tuyệt đối.

### Florian — Kiếm sĩ tứ ấn
Khung **Cao**, nam. Màu `#e0e0ff` / `#4a4f8c` / `#ff8fae` / tóc bạc xoăn nhẹ `#cfd3ea`.
- 🔑 Tóc bạc buộc nơ sau gáy 〰 · áo đuôi tôm trắng bạc 〰 · kiếm liễu mảnh có chụp tay hình hoa
- **Đầu:** mắt nặng kiêu kỳ, nốt ruồi dưới mắt. **Đồ:** cổ ren chỉ là 2 tấm khối, găng trắng, ủng cao, hoa hồng nhạt cài ngực.
- **Vũ khí:** kiếm 1,3 đv. **Điệu bộ:** tay trái luôn vắt sau lưng; cúi chào trước đòn lớn.

### Gideon — Điểm ngọt mũi kiếm
Khung **Đồ sộ**. Màu `#ffd24a` / `#5c5f6e` / `#ffffff` / đầu trọc, râu xám `#8b8b93`.
- 🔑 Đại kiếm 2,6 đv có **mũi sáng vàng** (30% cuối lưỡi) · hai giáp vai như tảng đá · râu quai nón tết
- **Đồ:** giáp xám nặng nứt mạ vàng, dây xích quấn tay phải. Mắt nặng.
- **Điệu bộ:** kéo lê kiếm tóe lửa; mỗi nhát là cả người vặn theo; thở dốc sau đòn.

### Koda — Thú săn bám tường
Khung **Gọn**, lưng gù. Màu `#c0563a` / `#3a2620` / `#ffd24a` (mắt) / bờm nâu đỏ `#7a3020`.
- 🔑 Bờm lông dựng dọc gáy tới lưng · vuốt dài 0,5 đv cả hai tay · đuôi dày 〰
- **Đầu:** người lai thú, mõm ngắn, nanh dưới, tai rách một bên, mắt sáng vàng. **Đồ:** quần da rách, dây xương cổ.
- **Điệu bộ:** đứng thì chống một tay xuống sàn, chạy bằng **bốn chi**; bám tường quay đầu xuống.

### Borg — Nắm đấm huyết chiến
Khung **Đồ sộ**, thân tam giác ngược. Màu `#ff7a4a` / `#4a2f28` / `#f2e6d0` / đầu cạo hai bên, mào đen ngắn.
- 🔑 Nắm đấm to bằng đầu quấn băng trắng · đốt tay cháy than hồng · thắt lưng võ sĩ bản rất to
- **Đầu:** mũi gãy, mắt nhỏ sắc, cười lệch. Ngực đầy sẹo. **Đồ:** quần võ dài, chân quấn băng.
- **Điệu bộ:** đấm hai nắm vào nhau; **máu càng thấp da càng đỏ, nét viền càng rung**.

### Death — Người gặt hồn
Khung **Cao**, vai rộng, không thấy bàn chân. Màu `#8a7aa8` / `#17131f` / `#d9c8ff` / mặt sọ ngà `#e6dfcc`.
- 🔑 Liềm lưỡi trăng rộng 1,4 đv trên cán 2,3 đv · mũ trùm rộng, mặt sọ hai đốm tím · đồng hồ cát đeo hông
- **Đồ:** áo choàng dài rách mép 〰 tan thành khói ở dưới; tay xương to.
- **Điệu bộ:** lướt chứ không bước; chậm rãi, nghiêng đầu nhìn con mồi thấp máu.

---

## ĐỢT 3

### Boran — Chiến binh băng cổ
Khung **Vạm vỡ**. Màu `#8ad8ff` / `#4a3a34` / `#ffffff` / tóc râu vàng nhạt `#e6cf9a`.
- 🔑 Hai rìu lưỡi băng nối xích vào cổ tay · áo lông trắng trùm vai · râu tết hai bím 〰
- **Đầu:** mũ sừng ngắn gãy một bên, hình xăm xanh qua mắt. **Đồ:** ngực trần nửa bên, váy da thú.
- **Băng Ma (S4):** to ×1,3, sừng băng dài, lưng mọc gai băng, tay chạm đầu gối, mắt trắng xanh.
- **Điệu bộ:** Nộ thấp thì gằm gừ, Nộ đầy thì run vai, không đứng yên được.

### Wukong — Hầu vương
Khung **Gọn**. Màu `#e0a030` / `#a8302a` / `#ffe9a0` / lông nâu vàng `#9a6a3a`.
- 🔑 Côn đỏ hai đầu vàng 2,2 đv · đuôi dài cong chữ S 〰 · vòng kim cô với một túm lông dựng
- **Đầu:** mặt khỉ hình tim, mắt tròn tinh quái. **Đồ:** giáp vai nhỏ vàng, khăn đỏ ngang hông 〰, quần võ, chân trần.
- **Điệu bộ:** ngồi xổm trên côn, gãi đầu, nghiêng cổ; không giữ một dáng quá 1 giây.

### Ariston — Phán quan đại đao
Khung **Đồ sộ**. Màu `#e8c060` / `#f2eee4` / `#7a1f2b` / râu trắng dài `#e9e6df`.
- 🔑 Đại bản đao hình cánh cửa 2,3 đv · vòng hào quang kim loại sau đầu cắm **5 ngọn nến** · râu trắng tới ngực 〰
- **Đồ:** giáp trắng viền vàng, khăn choàng quan tòa đỏ rượu buông hai dải trước 〰. Mắt nặng, lông mày bạc rậm.
- **Điệu bộ:** đứng thẳng như tượng, mỗi 20 Đức Tin sáng một ngọn nến.

### Ratok — Đao phủ móc sắt
Khung **Đồ sộ**, bụng tròn. Màu `#a0582a` / `#3d3a38` / `#d9b24a` / đầu trùm.
- 🔑 Móc câu sắt gỉ to bằng ngực, nối xích quấn quanh vai · mặt nạ bao vải có hai lỗ mắt và đường khâu · tạp dề da dày
- **Đồ:** tay phải to hơn tay trái, ủng đinh, mỏ neo nhỏ treo sau lưng.
- **Điệu bộ:** quay móc chậm bên hông; đi lạch bạch; cười rung bụng khi móc trúng.

### Kazuki — Song kiếm vô niệm
Khung **Gọn**. Màu `#9ad0ff` / `#22304a` / `#ffffff` / tóc xanh đen dài buộc thấp `#1c2740`.
- 🔑 Hai katana dài ngắn khác nhau · băng trắng **bịt mắt**, hai đuôi băng bay 〰 · tay áo phải rộng 〰, tay trái trần
- **Đồ:** áo vạt chéo xanh nhạt, quần ống rộng xanh đậm. Mặt không biểu cảm; mở mắt sáng xanh khi dùng S4.
- **Điệu bộ:** đứng im hoàn toàn rồi bùng nổ; kiếm trái cầm ngược.

### Tsukiyo — Nhẫn giả ba nhánh
Khung **Gọn**, nữ. Màu `#6b6bd6` / `#1d1d33` / đổi theo nhẫn đạo của **chiêu vừa dùng** (tím `#b07aff`, đỏ `#ff5a5a`, xanh `#5affc0`) / tóc đen cắt ngang `#15131f`.
- 🔑 Khăn che mặt dài hai đuôi, **đổi màu theo nhẫn đạo** 〰 · trâm hình trăng khuyết · hai đoản đao đeo chéo lưng
- **Đồ:** áo giáp vải bó, lưới ở cẳng tay vẽ bằng 2 nét, tất tách ngón.
- **Điệu bộ:** kết ấn hai tay trước ngực; dừng ở tư thế ba điểm chạm đất.

---

## ĐỢT 4

### Zero — Điệp viên băng đạn
Khung **Gọn**, nam. Màu `#9aa0a8` / `#23272e` / `#4fd0ff` / tóc đen vuốt `#16181c`.
- 🔑 Áo khoác dài xám xẻ sau 〰 · kính một mắt phát sáng lam · dãy 3 băng đạn sáng ở đùi
- **Đồ:** áo cổ lọ đen, găng đen, cà vạt mảnh. **Vũ khí:** súng ngắn vuông có giảm thanh 0,6 đv.
- **Điệu bộ:** hai tay cầm súng sát ngực, mọi cử động gọn; thay đạn không nhìn.

### Percy — Trận địa nỏ
Khung **Nhỏ**, nam trưởng thành, luôn trông khoảng 25 tuổi vì bất tử. Màu `#4ae0d0` / `#5a4634` / `#ffb84a` / tóc nâu rối `#7a5230`.
- 🔑 Nỏ máy to bằng thân gắn tay phải · ba lô giá ba chân gấp · giày bánh răng
- **Đầu:** mũ phi công có tai, mắt tròn. **Đồ:** áo ghi lê, khăn ngọc lam 〰.
- **Điệu bộ:** chạy lon ton nhanh; khi cắm nỏ thì nằm rạp sau báng, lưỡi thè ra tập trung.

### Raven — Tay súng và con quạ
Khung **Cao**, nam. Màu `#6a7a9a` / `#15181f` / `#ff4a4a` (tia ngắm) / tóc đen dài `#1a1c24`.
- 🔑 **Hai súng:** súng ngắm mảnh 2 đv và súng trường thô 1,1 đv có ống phóng lựu dưới nòng, khẩu không dùng đeo chéo lưng · áo choàng lông vũ một vai 〰 · **quạ máy Oca** đậu vai
- **Đầu:** mũ rộng vành sụp, khăn che miệng, chỉ thấy một mắt.
- **Oca Trinh Sát** *(cầm súng ngắm)*: sải cánh 0,8 đv, thân thon, cánh khép, một mắt đỏ lớn chiếu vòng quét.
- **Oca Chiến Đấu** *(cầm súng trường)*: sải cánh 1,1 đv, lông cánh xòe thành lưỡi dao, mắt và khớp cánh rực cam `#ff8a3a`, vuốt chìa ra. Hai hình dùng chung khối, chỉ xoay và kéo cánh nên biến hình được trong 0,4s.
- **Điệu bộ:** kiệm lời; cầm súng ngắm thì quỳ, gần như không động; cầm súng trường thì khom người, bước ngang liên tục; quạ nghiêng đầu thay chủ.

### Dr. Vector — Kỹ sư laser
Khung **Cao**, nam gầy. Màu `#40e0ff` / `#f0f3f6` / `#2a3340` / tóc trắng dựng `#eef2f5`.
- 🔑 Áo blouse trắng dài 〰 · kính bảo hộ lam to che nửa mặt · súng laser với 3 vòng kính xoay
- **Đồ:** áo cổ cao đen, găng cao su, dây cáp nối súng với hộp pin sau lưng.
- **Vũ khí:** súng 1,3 đv. **Điệu bộ:** đẩy kính, ngón tay viết phương trình vào không khí.

### Jack "Sáu Lỗ" — Tay chơi xúc xắc
Khung **Gọn**, nam. Màu `#c0a080` / `#6b2f2a` / `#ffd24a` / tóc nâu, ria cong `#5b3a22`.
- 🔑 Mũ cao bồi vành cong cài lá bài · súng lục nòng dài ổ xoay to quá cỡ · **xúc xắc nổi trên đầu**
- **Đồ:** áo khoác da lửng, ghi lê đỏ sọc, khăn cổ, bốt có đinh thúc ngựa.
- **Điệu bộ:** xoay súng quanh ngón, tung đồng xu, chân nhịp nhịp.

### Clint — Súng ghém giật bay
Khung **Vạm vỡ**, nam trung niên. Màu `#d0a060` / `#4a4238` / `#ff7a2a` / râu tóc muối tiêu `#8a8378`.
- 🔑 Súng ghém hai nòng cưa ngắn, nòng to như ống khói · áo choàng vải thô một bên vai 〰 · dây đạn đỏ chéo ngực
- **Đầu:** mũ rộng vành rách, xì gà tắt, sẹo miệng. Dùng S4: hai mắt rồng trên nòng sáng lên.
- **Điệu bộ:** đi khệnh khạng; lực giật làm lùi thật nửa bước mỗi phát.

---

## ĐỢT 5

### Alice — Ảo thuật gia
Khung **Gọn**, nữ. Màu `#d070ff` / `#2a1a3a` / `#ffd76a` / tóc vàng nhạt xoăn ngắn `#f2dc9a`.
- 🔑 Mũ chóp cao lệch một bên · áo đuôi tôm tím hai tà dài 〰 · quạt lá bài-dao trong tay găng trắng
- **Đầu:** **hoa hồng đỏ của Luca cài trên tóc**, mắt tròn, cười tinh quái. **Đồ:** quần ống ôm sọc, nơ cổ.
- **Điệu bộ:** nhún chào, nháy mắt, xuất hiện từ sau vạt áo. Ảo ảnh có bóng dưới chân nhạt hơn. **Hộp Mạo Hiểm:** hộp đứng sọc tím vàng cao 2.2 đv, nơ to, lắc lư, có khe nhìn thấy hai mắt cười.

### Mirage — Bậc thầy hoán vị
Khung **Cao**, phi giới tính. Màu `#c9a0ff` / `#e8e8f4` / `#5ad0ff` / tóc bạc dài thẳng `#e4e0f2`.
- 🔑 Mặt nạ **gương trơn** không có nét mặt · áo choàng ghép mảnh kính tam giác 〰 · đũa phép pha lê
- **Đồ:** áo dài tới đất một nửa trắng, một nửa tím, đối xứng tuyệt đối.
- **Điệu bộ:** mọi cử động chậm và đối xứng; búng tay. Hộp Tử Thần: hộp đen nơ bạc.

### Luca — Ngôi sao cải trang
Khung **Gọn**, nam. Màu `#ff4a7a` / `#1f1a26` / `#ffe08a` / tóc đỏ hồng chải lượn `#c22a50`.
- 🔑 Ba toong đầu hoa hồng · áo vest hồng đỏ, một vạt choàng vai 〰 · mũ phớt **cài lá bài tím của Alice**
- **Đầu:** ria mép mảnh vẽ, nháy mắt. **Khi cải trang:** giữ nguyên hình nạn nhân, thêm **nơ hồng** ở cổ và ria mép.
- **Điệu bộ:** đi như đang trên sân khấu, tạo dáng sau mỗi đòn trúng.

### Dahlia — Thược dược đen
Khung **Cao**, nữ. Màu `#c040ff` / `#1c0a16` / `#7a1030` / tóc đen bóng búi thấp `#120a14`.
- 🔑 Bông **thược dược đen** to bên thái dương · mạng che nửa mặt · váy dài xòe nhiều lớp như cánh hoa 〰
- **Đầu:** môi đỏ rượu, mắt nặng lạnh. **Vũ khí:** gậy đen đầu hoa 1,2 đv; tay kia thả **5 sợi dây rối**.
- **Điệu bộ:** chậm, thanh lịch, tàn nhẫn; chỉ cử động ngón tay. **Không** dùng nét vui nhộn của Alice và Luca. Khi chạy có cánh hoa đen rơi sau bước chân; **Rối Bản Thân** giống hệt nhưng không có cánh hoa đó. Rối bị cướp nhuộm đen tím, có hoa trên đầu, dây nối về tay.

### Joker — Nữ quái bài bịp
Khung **Gọn**, nữ. Màu `#ffd24a` / `#2f7a5a` / `#e0405a` / tóc nửa xanh lá nửa vàng `#3aa070`.
- 🔑 Mũ hề ba chóp có chuông 〰 · áo ghép quả trám vàng–xanh · **lá bài to nổi trên tay trái** (cho mọi người thấy chất bài)
- **Đầu:** vẽ hình thoi quanh một mắt, cười rộng. **Đồ:** cổ xếp nếp là một đĩa khối, giày mũi cong.
- **Điệu bộ:** đi lắc lư, tung bài, trêu; lá xấu thì nhăn mặt.

### Kip — Kẻ trượt không gian
Khung **Nhỏ**, nam. Màu `#7a6aff` / `#1a1830` / `#7affea` / tóc tím than dựng nhọn `#3a2f6a`.
- 🔑 Khăn quàng ngắn **tan thành ô vuông** ở đuôi 〰 · dao hư không đen viền tím, lưỡi không liền chuôi · 3 mảnh pha lê bay quanh (Điểm Hư Không)
- **Đầu:** kính lướt sóng che mắt, cười nửa miệng. **Đồ:** áo khoác ngắn cổ cao, quần túi hộp, giày to.
- **Điệu bộ:** bồn chồn, thỉnh thoảng nhòe hình; hiện ra ở tư thế ngược đầu.

---

## ĐỢT 6

### Lyra — Thủy triều
Khung **Cao**, nữ. Màu `#4ab8e8` / `#17456e` / `#f2fbff` / tóc xanh nước dài gợn sóng `#7ad8f0`.
- 🔑 Tóc dài tới gối trôi như dưới nước 〰 · trượng bạc có **vòng nước xoay** quanh ngọc · vây tai như rẻ quạt
- **Đồ:** váy dài xanh chuyển đậm, tà như vây cá 〰, vòng ngọc trai lớn. Mắt tròn dịu.
- **Điệu bộ:** lơ lửng cách sàn 0,1 đv, tay vẽ đường cong liền mạch.

### Diệp Thanh Phong — Người điều gió
Khung **Cao**, nam. Màu `#7ad0b0` / `#f4f7f2` / `#2f5a4c` / tóc đen dài buộc hờ `#1f2a28`.
- 🔑 **Quạt sắt** 1 đv, mở, nửa khép hoặc khép theo hướng gió · tay áo rất rộng 〰 · ba lá trúc bay vòng quanh, đổi màu theo Thước Gió
- **Đồ:** áo dài trắng ngọc nhiều lớp, đai xanh, bội ngọc. Mắt nặng nhàn nhã.
- **Điệu bộ:** ung dung, che nửa mặt bằng quạt; Nghịch thì tà áo thổi ngược, mắt sắc lại.

### Bạch Diệp — Vạn kiếm triệu
Khung **Gọn**, nữ. Màu `#bfe8ff` / `#ffffff` / `#5a86c8` / tóc trắng búi cao có trâm kiếm `#f0f4f8`.
- 🔑 **Quạt kiếm bay sau lưng**, số kiếm bằng số tầng (20 kiếm thành đôi cánh) · áo trắng tay hẹp, tà sau xẻ đôi 〰 · một thanh kiếm băng dựng cạnh người
- **Đầu:** ấn xanh giữa trán, mắt sắc lạnh. **Điệu bộ:** hai tay không chạm kiếm, điều khiển bằng hai ngón; đứng chắp tay.

### Dr. Caelus — Nhà tính toán thời không
Khung **Cao**, nam lớn tuổi. Màu `#4ad0ff` / `#28324a` / `#f4d58a` / tóc bạc rẽ ngôi `#c8d0da`.
- 🔑 **Quả cầu xác suất** lơ lửng trong vòng khung xoay · áo choàng cổ cao in mặt đồng hồ trên lưng 〰 · kính một tròng có số chạy
- **Đồ:** áo ghi lê, đồng hồ quả quýt, găng có khối lập phương sáng.
- **Điệu bộ:** nhìn chỗ địch **sắp** tới chứ không nhìn địch; tay sau lưng, tay kia lật ô không khí.

### Justus — Kiếm phán xét
Khung **Vạm vỡ**, nam. Màu `#f0d27a` / `#f7f3e6` / `#3a4a7a` / tóc nâu vàng ngắn `#a8824a`.
- 🔑 **Quyển thánh thư khổng lồ** mở, bay trước ngực · chùy vàng đeo hông · hai tấm vai như cửa kính màu
- **Đồ:** áo tu sĩ trắng dài phủ giáp ngực, khăn choàng xanh dương 〰. Mắt nặng nghiêm.
- **Điệu bộ:** lật trang bằng cái nhìn; giơ tay phán. **Khác Ariston:** Ariston già, đồ sộ, cầm đao; Justus trẻ, cầm sách.

### Olivia — Nữ tu ban phước
Khung **Gọn**, nữ. Màu `#ffe9a0` / `#ffffff` / `#6a8ac0` / tóc nâu mật bím một bên `#b98a52`.
- 🔑 Khăn trùm trắng viền vàng 〰 · trượng trắng có vành hào quang và **chuông** · chuỗi hạt to quấn tay trái 〰
- **Đồ:** áo dòng trắng dài xòe chuông, tạp dề xanh nhạt. Mắt tròn ấm.
- **Điệu bộ:** bước nhỏ, hai tay ôm trượng; đánh thì nhắm mắt lắc chuông.

---

## ĐỢT 7

### Aria & Oktava — Cô bé và người khổng lồ
**Aria:** khung **Nhỏ**, cao 1,45 đv. Màu `#7ae0a0` / `#fff3d8` / `#ff8fae` / tóc xanh bạc hà xoăn bồng `#8fd8b0`.
- 🔑 Cây **sáo** dài bằng tay · áo choàng xanh có khóa hình nốt nhạc 〰 · khuông nhạc 3 ô nổi trên đầu. Kín đáo, trẻ con, quần dài và giày to. **Điệu bộ:** nhảy chân sáo, trốn sau chân Oktava.

**Oktava:** cao 3 đv, thân bầu tròn như chuông lớn bằng gỗ và đồng, ngực có **5 phím đàn** to, hai tay dài chạm đất, đầu nhỏ không cổ với hai mắt vàng tròn, rêu trên vai. Đi bằng cả nắm tay. Ấm áp, nhìn Aria trước mỗi hành động.

### Victoria — Nữ chỉ huy ba lính
Khung **Cao**, nữ. Màu `#e04a4a` / `#2a2f3a` / `#ffd76a` / tóc vàng tro búi gọn `#cbb27a`.
- 🔑 **Cờ chiến đỏ** cán 2,4 đv 〰 · áo khoác quân phục đỏ dài khoác hờ hai vai 〰 · mũ kê-pi
- **Vũ khí theo thế:** cờ · súng trường ngắn · súng lục bạc; hai thứ còn lại đeo lưng và hông.
- **Lính (2):** khung Gọn, giáp xám, mũ trùm kín, một vạch đỏ, không có mặt. S4: phủ giáp thép, to ×1,25.
- **Điệu bộ:** không cúi người bao giờ; chỉ tay là lính chạy.

### Chrono & Neo — Hai thời đại, một cò súng
Khung **Gọn**; một thân hai dạng, đổi bằng vòng sáng quét từ chân lên.
- **Chrono:** nam trung niên, đồng cam `#d08a4a` / nâu `#4a3426`. 🔑 mũ quả dưa có kính bánh răng · áo choàng ngắn · súng ngắn đồng nòng dài. Điệu bộ nặng, ngắm kỹ.
- **Neo:** nam trẻ, lam `#6ac0ff` / trắng `#eef6ff`. 🔑 tóc lam dựng, tấm kính mắt sáng · áo khoác cổ cao viền sáng · hai súng nhỏ phát quang. Điệu bộ nhún nhảy.
- **Chiêu cuối:** hai người cùng hiện, tựa lưng. Dạng Chrono: Chrono đặc, Neo mờ, sen **cam đồng**. Dạng Neo: Neo đặc, Chrono mờ, thêm một Ảnh Chiếu lam trong suốt, hai bông sen **lam**.
- Chung: chiếc **đồng hồ quả quýt** ở cùng một vị trí thắt lưng, để biết là một người.

### Galo — Kẻ nghiện độc dược
**Dạng người:** khung **Gọn**, gầy, còng. Màu `#7ae04a` / `#3a3f34` / `#c25aff` / tóc đen bết `#22261f`.
- 🔑 Ba bình độc lục cắm sau lưng có ống nối vào cổ · áo blouse bẩn rách 〰 · một tay to hơn và có vảy
- Quầng mắt sâu, cười co giật. **Điệu bộ:** run, gãi cổ, lắc lọ.

**Dạng thú:** cao 2,3 đv, lưng cong. 🔑 **hàm dưới to quá cỡ** · gai xương dọc sống lưng rò dịch lục · tay dài chạm đất. Mảnh áo blouse vẫn dính trên vai. Hai mắt lục không tròng.

### Harika — Đao phủ
Khung **Đồ sộ**, nữ. Màu `#ff4a4a` / `#2a2226` / `#d8d2c8` / tóc trắng dài thô `#e8e2da`.
- 🔑 **Đao đầu vuông** 2,6 đv, bản rộng 0,6 · mặt nạ sắt che nửa dưới mặt · xích đứt ở hai cổ tay 〰
- **Đồ:** áo giáp vải đen bó, một vai thép đỏ, váy giáp dài.
- **Điệu bộ:** im lặng, nâng đao rất chậm, buông rất nhanh. Vùng đỏ trên sàn sáng trước đao.

### Hakari — Ngàn nhát chém
Khung **Gọn**, nữ. Màu `#4ad8ff` / `#f2f6fa` / `#24324a` / tóc đen ngắn lệch, một lọn lam `#141a24`.
- 🔑 Katana mảnh rất dài 1,7 đv · tay áo cắt cụt, cánh tay quấn băng · dây chuông nhỏ ở chuôi kiếm 〰
- **Theo Nhịp:** từ 10, tay có 1 bóng mờ; từ 20, hai bóng mờ; đủ 30, mắt sáng lam và chuông rung liên tục.
- Mắt sắc, mặt điềm nhiên. **Điệu bộ:** gần như không lấy đà; khi chém, hai tay thành vệt mờ mà thân vẫn đứng yên.

---

## ĐỢT 14 — Thiếu nữ và phù thủy
> Sáu người dùng chung một chất: đồ **kín đáo, có áo khoác hoặc váy dài qua gối**, một **viên ngọc** đeo rõ sẫm dần theo Ô Uế. Không dùng lại thiết kế của phim hay truyện nào. Phù thủy trông như **cắt giấy và vải ghép**, nét viền run, để khác hẳn thế giới còn lại.

### Mira — Cung hy vọng
Khung **Gọn**. Màu `#ffd6f0` / `#fff8ec` / `#c9446e` / tóc màu đào nhạt cắt ngang vai `#f5b8a8`.
- 🔑 Cung làm từ **cành cây nở hoa ánh sáng** · mũ trùm trắng ngắn viền hồng 〰 · ngọc hình sao ở ngực. **Điệu bộ:** dịu, nhắm mắt trước khi bắn.
- **Thiên Đường Đen:** cao 5 đv. Thân là chiếc váy vải đen như cây rễ xòe, không chân; hai tay dài trắng mảnh; mặt là đĩa trắng trơn có một giọt lệ hồng; sau đầu là vòng cành khô nở sao.
- **⭐ Ánh Sáng Vĩnh Cửu:** cao 1,9 đv, áo choàng dài kín chân nhiều lớp trắng ngà viền hồng, **sáu dải lụa làm cánh** 〰, vòng nhành hoa sau đầu thay vương miện, mắt vàng nhạt, chân không chạm sàn. Không dùng thiết kế nữ thần của bất kỳ phim nào.

### Seren — Người dừng đồng hồ
Khung **Gọn**. Màu `#a7a3c9` / `#1b1836` / `#ffd98a` / tóc bạc tím ngắn trước dài sau `#c4bfe0`.
- 🔑 **Khiên tròn mặt đồng hồ** ở tay trái · áo khoác sĩ quan dài tím than 〰 · súng lục cổ. Ngọc là mặt khóa thắt lưng. **Điệu bộ:** không thừa động tác, liếc đồng hồ.
- **Đoàn Rước Đêm:** cao 3 đv. Mũ phù thủy vành rộng thủng lỗ, thân là đồng hồ quả lắc đi bằng 4 chân gỗ, hai kim dài làm tay; phía sau 6 búp bê gỗ áo đen, mỗi con một nhạc cụ khác.
- **⭐ Kẻ Cắp Bình Minh:** cao 1,75 đv, áo khoác dài đen tím kín cổ tới gót, lót trong là **bầu trời rạng đông** chuyển màu, hai cánh ghép từ 7 kim đồng hồ mỗi bên, găng tay đen, khiên vỡ thành vòng số bay quanh cổ tay. Không dùng thiết kế ác quỷ của bất kỳ phim nào.

### Rinne — Kiếm lượt xuyên tường
Khung **Gọn**. Màu `#6fb8ff` / `#10305e` / `#f2f6ff` / tóc xanh biển ngắn, một bím dài 〰 `#3f7fc8`.
- 🔑 Áo choàng trắng một vai 〰 · kiếm lưỡi cong như con sóng · giáp ngực nhỏ hình vỏ sò. Ngọc ở mu bàn tay. **Điệu bộ:** thẳng lưng, chào kiếm; càng đánh càng liều.
- **Nhà Hát Tiên Cá:** cao 3,6 đv. Mũ sắt hiệp sĩ ba khe mắt, thân giáp đen, đuôi cá vải nhung đỏ; một tay cầm đũa nhạc trưởng, tay kia kéo đại kiếm; bốn nhạc công là bóng cắt giấy.
- **⭐ Hiệp Sĩ Nhạc Trưởng** *(Song Tấu)*: bản nhỏ của Nhà Hát Tiên Cá, cao 2,4 đv, giáp đen viền lam thay vì đỏ, không nhạc công, tay trái đặt sau lưng như đang mời nhảy. Ngọc của Rinne nằm ở ngực hiệp sĩ.

### Aurelia — Ruy băng hỏa mai
Khung **Cao**. Màu `#ffcf5a` / `#7a4a10` / `#fffaf0` / tóc vàng mật tết vòng quanh đầu `#e8b84a`.
- 🔑 **Ruy băng vàng** từ hai cổ tay luôn uốn lượn 〰 · mũ nồi có lông chim · váy dài nâu phồng như chuông (rút súng từ đây). Ngọc trên mũ. **Vũ khí:** hỏa mai trắng khảm vàng 1,4 đv. **Điệu bộ:** quý phái, luôn có một tách trà.
- **Tiệc Trà Cô Đơn:** chỉ cao 0,9 đv. Búp bê vải đầu là **ấm trà** úp ngược, hai mắt cúc áo, thân cuộn từ ruy băng, một sợi dây vàng nối tới địch; thị nữ là tách trà có chân.

### Kurena — Thương xích đỏ
Khung **Gọn**. Màu `#e8443a` / `#4a0f0c` / `#ffd08a` / tóc đỏ gạch ngắn dựng `#b8362a`.
- 🔑 **Giáo tách đốt** nối xích 2,3 đv · áo khoác da đỏ dài xẻ sau 〰 · que bánh ngậm miệng. Ngọc ở cổ. **Điệu bộ:** vác giáo ngang vai, ngáp, rồi bùng nổ.
- **Kỵ Sĩ Đèn Lồng:** cao 3,2 đv kể cả ngựa. Ngựa bằng giấy dán đỏ, khung tre lộ ra, bụng có lửa; người cưỡi áo choàng rộng, **đầu là đèn lồng**; giáo dài 3 đv.

### Mochi — Kèn kẹo ngọt
Khung **Nhỏ**. Màu `#ff9ec8` / `#5a1e3e` / `#fff0b8` / tóc nâu sô-cô-la hai búi `#6a3a2a`.
- 🔑 **Kèn** loa hoa hình kẹo ốc quế · áo choàng như vỏ kẹo thắt nút 〰 · mũ bánh kem có anh đào (ngọc). Quần phồng, giày to. **Điệu bộ:** nhón chân, phồng má.
- **Rắn Bánh Ngọt:** dài 5 đv, thân bánh cuộn tím chấm bi, cổ áo diềm, mặt búp bê trắng hai má đỏ; mở miệng mới thấy răng kẹo vỡ.

---

## ĐỢT 9

### Dracula — Ma cà rồng
Khung **Cao**, nam. Màu `#b0102a` / `#1a0610` / `#f0e0d8` / tóc đen chải ngược chữ V `#0f0a10`. Da `#d8cfd2`.
- 🔑 Cổ áo dựng cao quá tai · áo choàng đen lót đỏ, mép như cánh dơi 〰 · móng tay dài đỏ
- Nanh trắng rõ, mắt đỏ. **Đồ:** áo ghi lê quý tộc, dây chuyền ngọc máu.
- **Điệu bộ:** quấn áo quanh người khi đứng, xòe ra khi đánh; lướt êm.

### Batter — Cầu thủ đánh bóng
Khung **Vạm vỡ**, nam. Màu `#1f3fa8` / `#f2f2f2` / `#ff5a3a` / tóc nâu dưới mũ `#4a3022`.
- 🔑 Gậy gỗ to quá cỡ 1,5 đv · mũ bảo hộ một bên tai · áo đấu trắng sọc xanh, **số 9** to sau lưng
- **Đồ:** găng da ở hông, bôi vạch đen dưới mắt, giày đinh. Gậy sáng 1–5 vạch theo Lực.
- **Điệu bộ:** gõ gậy vào đế giày, nhún gối chờ bóng, chỉ tay lên khán đài.

### Tesla — Cột thu lôi
Khung **Cao**, nam. Màu `#7fd4ff` / `#0d2f5a` / `#d08a4a` (đồng) / tóc bạc dựng vì điện `#dbe6f0`.
- 🔑 **Hai cuộn đồng** xoay sau vai · găng cao su to có điện cực · áo khoác dài xanh đậm hai hàng khuy 〰
- Râu mép gọn, một mắt kính tròn. **Cột:** cao 1,6 đv, đế ba chân, cuộn đồng, quả cầu trên đỉnh sáng theo mức điện.
- **Điệu bộ:** tóc dựng cao dần khi có nhiều cột; gạt cần tưởng tượng.

### Lôi Minh — Lôi Phong Thương
Khung **Cao**, nam. Màu `#ffe14a` / `#4a2a00` / `#ffffff` / tóc đen vệt vàng dựng ngược `#201a12`.
- 🔑 Thương mũi hình tia chớp 2,3 đv · **5 thương ngắn** đeo lưng xòe quạt (tối đa 8 khi lên nhánh), vơi từng cây khi cắm, **đếm được từ camera trận** · dải lụa trắng bay ngược sau vai 〰
- **Đồ:** giáp vai một bên hình mây cuộn, quần võ nâu, chân quấn băng. Ấn sét giữa trán.
- **Điệu bộ:** đứng một chân trên giáo cắm; dừng đột ngột, bụi tới sau.

### Rannata — Thợ đặt ray
Khung **Vạm vỡ**, nữ. Màu `#c8a060` / `#3a2a14` / `#ff7a2a` / tóc nâu đỏ bím dày 〰 `#8a4426`.
- 🔑 **Búa đinh ray** cán dài 1,7 đv · mũ trưởng tàu · một thanh ray ngắn vác lưng
- **Đồ:** yếm da, tay áo xắn, còi đồng trên cổ, găng dày. Mặt lấm than, cười tươi.
- **Tàu:** đầu máy hơi nước thấp rộng 1,2 đv, đèn pha to như mắt, lưỡi gạt phía trước. S4: to gấp đôi.
- **Điệu bộ:** khỏe khoắn, nện búa theo nhịp, xem đồng hồ.

### July — Người gọi đàn
Khung **Gọn**, nữ. Màu `#e0c27a` / `#4a3216` / `#c0503a` / tóc nâu tết hai bím dài 〰 `#6a4a2c`.
- 🔑 **Tù và sừng** cong lớn đeo chéo người · áo choàng len thổ cẩm 3 sọc 〰 · băng đầu có hai sừng nhỏ
- **Đồ:** gậy chăn đầu móc 1,8 đv, ủng lông. **Sơn dương:** cao 1 đv, thân khối, sừng xoắn to quá cỡ, mắt chữ nhật; **đầu đàn** to ×1,6, sừng quấn vải đỏ.
- **Điệu bộ:** huýt sáo, áp tai xuống đất nghe đàn; nhún theo nhịp chạy.

---

## ĐỢT 10

### Sniper — Xạ thủ bám tường
Khung **Gọn**, nữ. Màu `#7a8a5a` / `#1a2010` / `#ff5a4a` (tia ngắm) / tóc nâu tro dưới mũ `#5a5244`.
- 🔑 Súng cực dài 2,4 đv có hai chân chống · áo ngụy trang lá vải rũ 〰 · **ống ngắm che một mắt** phát sáng
- **Đồ:** giày có đế bám, đệm gối, cuộn dây ở hông.
- **Điệu bộ:** áp lưng và gót vào tường, treo người bất động; nín thở trước phát bắn. **Tàng hình:** cả người ngả màu tường rồi mờ dần, phe mình thấy viền xanh. **Bụi Lùm:** 5–6 cầu dẹt lá rêu, bán kính 1.8 đv. **Khác Raven:** thấp, xanh rêu, súng dài hơn, không quạ, không mũ rộng vành.

### Aurum — Giả kim sư
Khung **Gọn**, nam. Màu `#e6b84a` / `#3a2410` / `#d8dce4` (thủy ngân) / tóc nâu xoăn dài ngang vai `#6a4628`.
- 🔑 **Hai viên nguyên chất** quay trên vai (cam, bạc, trắng) · tay phải **đã hóa vàng** tới khuỷu · đai chéo đầy bình màu
- **Đầu:** kính kẹp mũi, râu dê. **Đồ:** áo choàng nâu viền ký hiệu tròn–tam giác, bên hông có chưng cất nhỏ nhả khói.
- **Điệu bộ:** tò mò, lắc bình soi sáng, giật mình khi nó sôi.

### Classic — Quả bóng đầu tiên
Khung **Gọn**, tay chân tròn. Màu `#f0f0f0` / `#3a3a44` / `#ff5a4a` (khi nhiều tầng) / không tóc.
- 🔑 **Đầu là quả cầu trắng trơn** có hai chấm mắt · đồ võ trắng đai đen 〰 · găng tròn như bóng
- Không miệng; cảm xúc chỉ bằng hình hai mắt. Từ 15 tầng viền chuyển đỏ.
- **Điệu bộ:** nảy nhẹ khi đứng, mọi cú va đều bẹp rồi phồng lại.

---

---

## ĐỢT 11

### Helsa — Thợ săn ác ma
Khung **Cao**, nữ. Màu `#a0305a` / `#1c1420` / `#dfe4f0` (bạc) / tóc trắng bạc buộc đuôi dài 〰 `#e4e0ec`.
- 🔑 **Súng lục bạc nòng dài 0,9 đv** khắc chữ thập · áo khoác dài xẻ tà đỏ rượu, xòe tròn khi lộn 〰 · **chuỗi ấn giấy đỏ** quấn quanh hông
- **Đầu:** mũ chóp thấp nghiêng, khăn che nửa mặt, mắt sắc hóa đỏ khi có S4. **Đồ:** giày cao cổ, đai lựu đạn bạc.
- **Điệu bộ:** đi chậm, lên đạn dứt khoát; không nhìn lại kẻ vừa ngã.

### Gorm — Kẻ phàm ăn
Khung **Đồ sộ**, không phải người: thân quả lê, tay ngắn, chân ngắn, **đuôi dài 2 đv**. Cần bộ khớp riêng cho hàm và đuôi. Màu `#8a3f7a` / `#3a1a3a` / `#b8e04a` (nhầy) / không tóc, gai lưng `#d8c8a0`.
- 🔑 **Miệng ngang bụng** mở được tới 1,2 đv, hai hàng răng hộp · **chót đuôi là cái miệng thứ hai** · bụng căng, sọc sáng dần khi ăn
- **Đầu:** thấp, liền vai, bốn mắt tròn nhỏ. Cả người phóng to dần tới ×1.25; người bị nuốt hiện thành khối lồi đạp trên bụng.
- **Điệu bộ:** liếm mép, xoa bụng, nghiêng đầu ngửi đối thủ; thắng thì ợ.

### Regina — Nữ tướng giữ cờ
Khung **Vạm vỡ**, nữ. Màu `#c83c50` / `#f2ead8` (ngà) / `#2a2226` (ô đen) / tóc đen búi cao `#241a1e`.
- 🔑 **Giáo cờ 2,6 đv** với lá cờ đỏ rách mép 〰 · giáp vai hình **quân Xe**, vạt giáp caro ngà đen · vương miện nhỏ kiểu quân Hậu
- **Đồ:** áo choàng ngắn, sợi chỉ đỏ quấn cổ tay trái. **Cờ Hiệu:** cột 1,8 đv cắm trên đế quân cờ, càng mất máu lá cờ càng rách.
- **Điệu bộ:** đứng thẳng, chống cờ; gục thì quỳ một gối, không bao giờ buông cán cờ.

---

## ĐỢT 12 — TỪ TRUYỆN
Khan, Lan, Yuki, Minh nằm ở file riêng: `TAO_HINH_DOT_12.md`. Cassia: mục Ngoại hình trong `LAM_LAI.md`. Aurelion: mục Ngoại hình trong `DOT_15.md`. Antony, Augustus, Livor, Yamada, Pactum, Euclid, Cresia, Kestrel Dune, Zafir: `DOT_16.md`. Lazarus, Arthur, Belphegor: `DOT_17.md`. Số 7, Lucy, Grimm: `DOT_18.md`.

---

# PHẦN C — TRÁNH NHẦM NHAU
| Cặp dễ lẫn | Phân biệt bằng |
|---|---|
| Ryoma, Kazuki, Hakari | Khăn đỏ và nón · bịt mắt, hai kiếm · kiếm cực dài, áo trắng |
| Valerius, Theron, Ariston | Khiên to xanh · mào đỏ và thương · hào quang nến và râu trắng |
| Ariston, Justus, Olivia (đều vàng) | Đồ sộ cầm đao · sách bay · khăn trùm và chuông |
| Regina, Valerius (kỵ sĩ) | Giáo cờ đỏ, giáp caro ngà đen · khiên to xanh |
| Helsa, Kurena (đỏ, dùng vũ khí dài) | Mũ nghiêng, súng bạc, áo đỏ rượu · áo đỏ tươi, giáo xích |
| Gorm, Galo dạng thú | Bụng tròn tím, đuôi có miệng · gù, vuốt, xanh axit |
| Khan, Kurena, Dracula, Borg | Tóc lửa dựng, đại kiếm xích, áo đen · giáo xích, áo đỏ · xem dáng và vũ khí |
| Lan, Bạch Diệp, Aurum | Người nhỏ, bùa giấy, gương tròn · xem đồ nghề bay quanh người |
| Yuki, Elara (cung), Boran (băng) | Mũ tai gấu, áo phao trắng · cung thủ sao băng · hai rìu |
| Minh, Sniper, Zero | Kính bạc, áo lục đậm, máy tính bảng · áo lá rêu · áo khoác xám |
| Gideon, Harika | Trọc, mũi kiếm vàng · tóc trắng, đao đầu vuông |
| Alice, Mirage, Luca, Dahlia (ảo thuật) | Mũ chóp tím · mặt gương · vest hồng · váy hoa đen |
| Raven, Sniper, Zero | Mũ rộng và quạ · áo lá rêu · áo khoác xám, súng ngắn |
| Dr. Vector, Dr. Caelus, Galo, Tesla (khoa học) | Blouse trắng, kính lam · áo đồng hồ, quả cầu · bình độc, gù · cuộn đồng sau vai |
| Jack, Clint | Xúc xắc và ria cong · súng ghém và áo choàng một vai |
| Antony, Aurelion (vàng, dùng giáo) | Áo đuôi tôm **đen**, dáng mảnh, dải vàng lỏng, giáo giống hệt nhau · giáp và áo choàng **trắng** lót tím, vòng năm vũ khí khác nhau |
| Augustus, Valerius (hiệp sĩ cầm khiên) | Trắng và xanh ngọc, chùy xích, hào quang thép · khiên to xanh dương |
| Aurelion, Ariston, Aurum (vàng) | Vòng năm vũ khí, áo choàng trắng lót tím · hào quang nến, râu trắng · bình bay quanh người |
| Vesper, Tsukiyo, Kip (tím) | Mũ mỏ chim, dao cong · khăn đổi màu · tóc nhọn, khăn ô vuông |

Màu chủ gần nhau thì **dáng** phải khác hẳn. Khi hai tướng cùng màu gặp nhau trong trận, vòng xanh và đỏ dưới chân vẫn cho biết phe.

# PHẦN D — THỨ TỰ DỰNG
1. Khung thân, bộ khớp, mặt, viền mực và bộ động tác chung.
2. **Valerius** và **Elara**, đánh trọn một hiệp. Dừng lại xem phong cách.
3. Bốn tướng còn lại của đợt 1. T-Zero là thử nghiệm đầu tiên cho thân không phải người.
4. Đợt 2 tới 7, mỗi đợt xem lại bằng bảng nhầm lẫn ở phần C.
5. Đợt 9, 10, 11, 12, rồi **đợt 14 sau cùng** vì mỗi người có tới hai, ba hình.
