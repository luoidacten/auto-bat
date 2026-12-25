# TẠO HÌNH — VALERIUS VÀ ELARA

> **Cách làm chính hiện nay là dựng thẳng trong game** theo `TAO_HINH_57_TUONG.md`; các lời nhắc và phần Meshy, Tripo, Mixamo, file `.glb` dưới đây chỉ là phương án dự phòng. Phần tạo hình, màu, dáng và hiệu ứng vẫn dùng.
> Dùng cùng `DO_HOA.md`. Chiêu và số liệu: `6_TUONG_MAU.md`. Lời nhắc viết bằng tiếng Anh vì đa số công cụ AI hiểu tốt hơn; mỗi khối chép nguyên vào công cụ.

## Cách dùng lời nhắc
1. Tạo **ảnh chính diện** trước, chọn 1 ảnh ưng nhất.
2. Dùng ảnh đó làm ảnh tham chiếu để tạo **ảnh bên và sau**.
3. Đưa ảnh vào Meshy hoặc Tripo để ra mẫu 3D. Ảnh phải **tay không, dáng chữ A, nền trơn**.
4. Vũ khí tạo riêng bằng khối lời nhắc riêng.
5. Ảnh ra sai thì sửa **một ý mỗi lần**.

---

## 1. VALERIUS — Kỵ sĩ khiên

### Tạo hình
**Một câu:** một bức tường biết đi, bình tĩnh, đã che cho người khác cả đời.

| Phần | Mô tả |
|---|---|
| **Người** | Nam, khoảng 35 tuổi, vai rất rộng, thân hình chữ nhật, đứng thấp trọng tâm |
| **Đầu** | Tóc nâu sẫm ngắn vuốt sau, râu ngắn, một vết sẹo ngang lông mày trái. **Không đội mũ** để thấy mặt |
| **Giáp** | Tấm lớn vát góc. Vai trái có miếng giáp to gấp đôi vai phải, cùng bên với khiên |
| **Vải** | Khăn choàng xanh đậm ngắn tới hông, sau lưng; vạt vải trước đùi |
| **Khiên** | Hình cánh diều, cao từ cằm tới ống chân, **to gần bằng người**. Giữa khiên có ký hiệu hình đầu sư tử đơn giản, phát sáng 3 nấc |
| **Kiếm** | Kiếm một tay bản rộng, mũi vuông vát, chuôi to |
| **Dáng bóng đen** | Khối chữ nhật lệch trái vì chiếc khiên, kiếm chìa ra bên phải |

| Màu | Mã | Chỗ dùng |
|---|---|---|
| Xanh thép (chủ) | `#5aa9ff` | Mảng giáp chính, ký hiệu khiên |
| Xanh đậm | `#24406e` | Khăn choàng, vải |
| Thép sáng | `#d5dde8` | Mép giáp, lưỡi kiếm |
| Vàng (nhấn) | `#ffcf5a` | Viền khiên, khóa lưng. Khi dùng S4, vàng phủ lên giáp |
| Da / tóc | `#d9a27e` / `#3b2a24` | |

### Lời nhắc: ảnh chính diện
```
Full-body character design of an original fantasy shield knight, adult man about 35,
very broad shoulders, blocky rectangular silhouette, low center of gravity.
Short dark brown swept-back hair, short beard, small scar across the left eyebrow,
no helmet, calm determined face. Large simple bevelled plate armor in steel blue (#5aa9ff)
with light steel edges, left pauldron twice as large as the right one, short dark navy cape
to the hips, navy cloth front panel, small gold buckles.
Stylized proportions, about 3.5 heads tall, big hands and boots, thick sturdy legs.
Comic book style: bold dark ink outlines, flat colors, two-tone cel shading, clean large shapes,
no tiny ornaments. A-pose, empty hands, fingers visible, arms away from the body,
legs apart, front view, neutral light grey background, even lighting, no cast shadow.
```

### Lời nhắc: ảnh bên và sau
```
Same character as the reference image, identical outfit, colors and proportions.
Character turnaround sheet: exact side view and exact back view, same A-pose, empty hands,
same height and scale, comic ink outlines, flat two-tone cel shading,
neutral light grey background, no text.
```

### Lời nhắc: vũ khí
```
Single game prop, original design: a huge kite shield, tall enough to cover a man from chin
to shin, thick bevelled steel-blue plate, wide gold rim, one simple geometric lion head emblem
in the center, a few hand-painted scratches. Comic style, bold ink outline, flat two-tone colors,
front view, centered, neutral light grey background, no character.
```
```
Single game prop, original design: a one-handed broadsword with a wide thick blade and a squared
bevelled tip, light steel blade, steel-blue guard, navy wrapped grip, gold round pommel.
Comic style, bold ink outline, flat two-tone colors, side view, centered,
neutral light grey background, no character.
```

**Từ nên loại bỏ** (nếu công cụ có ô này): `photorealistic, glossy plastic, tiny details, filigree, chainmail, helmet, holding weapon, crossed arms, long floor-length cape, dramatic lighting, text, watermark`

### Dáng và động tác
**Tính cách chuyển động:** nặng, chắc. Trọng tâm đi trước, giáp tới sau. Không nhảy nhót. Khiên luôn ở giữa mình và địch.

| Động tác | Dáng chính cần làm | Từ khóa Mixamo để lấy nền |
|---|---|---|
| Đứng | Chân mở rộng, khiên nghiêng trước ngực, kiếm thấp; thở chậm | `sword and shield idle` |
| Chạy | Người đổ về trước sau khiên, bước ngắn nặng | `sword and shield run` |
| Đánh 1, 2 | Chém chéo xuống, rồi chém ngược lên | `sword and shield slash` |
| **S1** Chém Vòng Cung | Xoay hông kéo kiếm ra sau lưng, quét ngang 130° | Làm riêng từ `slash` |
| **S2** Đâm Thẳng | Hạ thấp, kiếm kéo sát hông; bước dài, tay duỗi hết thành một đường thẳng | Làm riêng |
| **S3** Khiên Chắn | Cắm khiên, gối khuỵu, chỉ thấy mắt trên mép khiên; hết giờ đạp đất húc cả vai | Nền `shield block`, cú húc làm riêng |
| **S4** Bất Tử | Đập kiếm vào khiên hai nhịp, ưỡn ngực gầm | Làm riêng |
| **Phụ** Cuồng Phong | Xoay gót một vòng, kiếm duỗi, khăn choàng quét theo | Làm riêng từ `spin attack` |
| Thắng | Cắm kiếm xuống sàn, hai tay tựa lên khiên, gật đầu | Làm riêng |

### Hiệu ứng
| Chiêu | Hình | Màu |
|---|---|---|
| S1 | Cung dày, hai đầu cắt vuông như thép gọt | Lõi trắng, thân `#5aa9ff` |
| S2 | Một tia thẳng 5 đv, đầu nhọn | Như trên; máu địch thấp thì mép tia ngả đỏ |
| S3 | Lưới lục giác trước khiên; cú húc nổ vòng xung kích **hình chiếc khiên** | Xanh; mỗi nấc ký hiệu sáng thêm |
| S4 | Vàng loang từ ngực ra giáp; bóng kỵ sĩ khổng lồ mờ 35% sau lưng | `#ffcf5a` |
| Phụ | Vòng gió cuốn bụi 2,4 đv | Trắng xanh, bụi xám |

**Khi chọn nhánh cấp 12 "Đấu Sĩ Trảm Sát":** bỏ khiên khỏi tay, đeo khiên vỡ sau lưng, cầm kiếm hai tay. Cần thêm một bộ đứng, chạy, đánh thường; để làm sau mốc 4.

---

## 2. ELARA — Cung thủ sao băng

### Tạo hình
**Một câu:** luôn lùi một bước, luôn bắn trước một nhịp.

| Phần | Mô tả |
|---|---|
| **Người** | Nữ trưởng thành, khoảng 25 tuổi, cao, mảnh mà khỏe, chân dài, dáng chữ S nhẹ |
| **Đầu** | Tóc bạch kim ánh xanh buộc đuôi ngựa **rất cao và dài tới hông**, tai hơi nhọn, mắt xanh lá, một kẹp tóc hình sao |
| **Đồ** | Áo da thợ săn xanh lá cổ cao, quần dài ôm, giáp vai nhỏ một bên phải, găng bắn cung tay phải, giày cao cổ mềm |
| **Vải** | Hai dải tà áo dài sau hông, bay theo lúc lùi |
| **Cung** | Cung dài **cao gần bằng người**, hai cánh uốn như cánh chim, viên đá hình sao ở giữa; dây cung là một sợi sáng |
| **Ống tên** | Đeo ngang thắt lưng sau, ngắn, 4–5 tên lông trắng to |
| **Dáng bóng đen** | Đường cong cao mảnh, đuôi tóc vút sau, vòng cung lớn trước người |

| Màu | Mã | Chỗ dùng |
|---|---|---|
| Xanh lá (chủ) | `#7ad67a` | Áo, tà áo, dây cung sáng |
| Xanh rừng | `#2c5a45` | Quần, găng, giày |
| Kem | `#f1ead2` | Viền áo, lông tên |
| Vàng nhạt (nhấn) | `#ffe08a` | Sao, đá trên cung |
| Da / tóc | `#f0c3a0` / `#dfeee0` | |

### Lời nhắc: ảnh chính diện
```
Full-body character design of an original fantasy archer, adult woman about 25,
tall, slim and athletic, long legs, light and agile silhouette. Very long pale platinum hair
with a faint green tint, tied in a high ponytail reaching the hips, slightly pointed ears,
green eyes, one star-shaped hair clip, focused confident face.
Fresh green (#7ad67a) high-collar leather hunter tunic, long fitted forest-green trousers,
soft knee-high boots, one small shoulder guard on the right side, archery glove on the right hand,
two long cloth tails behind the hips, cream trim, pale gold star accents,
short quiver worn horizontally at the back of the belt with large white-feathered arrows.
Stylized proportions, about 3.5 heads tall, slightly large head and hands.
Comic book style: bold dark ink outlines, flat colors, two-tone cel shading, clean large shapes,
no tiny ornaments. A-pose, empty hands, fingers visible, arms away from the body,
legs apart, front view, neutral light grey background, even lighting, no cast shadow.
```

### Lời nhắc: ảnh bên và sau
```
Same character as the reference image, identical outfit, hair, colors and proportions.
Character turnaround sheet: exact side view and exact back view, same A-pose, empty hands,
ponytail hanging straight and clearly separated from the back, same height and scale,
comic ink outlines, flat two-tone cel shading, neutral light grey background, no text.
```

### Lời nhắc: vũ khí
```
Single game prop, original design: an elegant longbow almost as tall as a person, two thick limbs
curved like bird wings, pale cream wood with fresh green inlays, one glowing pale gold star gem
above the grip. No bowstring, no arrow. Comic style, bold ink outline, flat two-tone colors,
side view, centered, neutral light grey background, no character.
```
```
Single game prop, original design: one arrow, thick simple shaft, star-shaped pale gold arrowhead,
large white feathers with green tips. Comic style, bold ink outline, flat two-tone colors,
side view, centered, neutral light grey background.
```
Dây cung **không** nằm trong mẫu 3D: game vẽ dây riêng để nó cong được khi kéo.

**Từ nên loại bỏ:** `photorealistic, glossy plastic, tiny details, holding bow, loose hair, hair covering face, revealing outfit, high heels, crossed legs, dramatic lighting, text, watermark`

### Dáng và động tác
**Tính cách chuyển động:** nhẹ, nhanh, mũi chân chạm đất trước. Mỗi phát bắn có nhịp hất tóc. Mắt luôn nhìn địch, kể cả khi chạy lùi.

| Động tác | Dáng chính cần làm | Từ khóa Mixamo để lấy nền |
|---|---|---|
| Đứng | Đứng nghiêng, cung hạ, trọng tâm trên một chân | `standing idle` bộ longbow |
| Chạy tới, **chạy lùi** | Tới: thấp người. Lùi: mặt và cung vẫn hướng địch | `standing run forward`, `standing run back` bộ longbow |
| Đánh thường | Kéo nửa dây, thả, tay phải hất ra sau | `standing aim recoil` |
| **S1** Liên Xạ | Kẹp 3 tên giữa ngón; bắn 3 nhịp, mỗi nhịp lùi nửa bàn chân | Làm riêng |
| **S2** Kéo Căng Dây | Quỳ một gối, lưng cong ngược với cung; **giữ dáng được tới 1,5 giây** rồi thả bật dậy | Làm riêng, tách 3 đoạn: kéo, giữ, thả |
| **S3** Sao Băng Lùi | Lộn ngược ra sau, bắn khi đầu chúc xuống, đáp một gối | Nền `backflip`, bắn làm riêng |
| **S4** Thần Tiễn | Đứng thẳng, kéo cung chếch lên rồi hạ xuống ngắm, gió thổi tung tóc | Làm riêng |
| **Phụ** Tên Hình Nón | Xoay cung nằm ngang, bắn sát người, bước lùi | Làm riêng |
| Thắng | Khoác cung lên vai, hất tóc, ngước nhìn sao | Làm riêng |

### Hiệu ứng
| Chiêu | Hình | Màu |
|---|---|---|
| Đánh thường, S1 | Vệt mảnh, đuôi là vài chiếc lá nhọn | Lõi trắng, thân `#7ad67a` |
| S2 | Gió xoắn dồn về đầu tên theo mức tụ; đầy thì **lóe sao 4 cánh** và "ting" | Trắng xanh, sao `#ffe08a` |
| S3 | 3 sao băng rơi chéo, vỡ thành băng ở chân địch | Vàng nhạt đuôi xanh; băng `#bfeaff` |
| S4 | Cánh chim sáng mở sau lưng; mũi tên to bằng người, vệt sao kéo dài suốt sân | Lõi trắng, viền xanh lá, bụi sao vàng |
| Phụ | 3 vệt xòe quạt, một luồng gió trắng | Trắng xanh |

---

## 3. Đặt hai tướng cạnh nhau
| | Valerius | Elara |
|---|---|---|
| Khối | Chữ nhật, thấp, rộng | Đường cong, cao, mảnh |
| Cao trong game | 1,9 đv, tính cả khiên rộng khoảng 1,3 đv | 1,95 đv, chưa tính đuôi tóc |
| Nhịp đánh | Lấy đà lâu, đòn nặng | Lấy đà ngắn, nhiều nhịp |
| Mép hiệu ứng | Vuông, dày | Nhọn, mảnh |
| Tiếng | Thép, đá | Dây cung, gió, chuông nhỏ |

**Đạt khi:** hai bóng đen thu nhỏ đặt cạnh nhau, người chưa biết game chỉ ra được ngay ai đỡ đòn, ai bắn xa.

## 4. Những file cần có sau khi làm xong
`valerius.glb`, `valerius_kiem.glb`, `valerius_khien.glb`, `elara.glb`, `elara_cung.glb`, `elara_ten.glb`, và ảnh tạo hình 3 góc của mỗi người.
