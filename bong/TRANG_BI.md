# BG — TRANG BỊ: CHỈ SỐ + NỘI TẠI

> Bản thiết kế, không có code. Dựa trên `js/heroes.js` bản mới nhất (25 tướng, 12 trang bị, đeo tối đa 3 món, bắt đầu 6 vàng, mỗi vòng +7 đến +8 vàng).
> **Mỗi trang bị = chỉ số cộng thêm + 1 nội tại** có tên riêng, như trang bị trong game MOBA. 12 món đang có cũng được thêm nội tại, và chỉ số của chúng được hạ nhẹ để tổng sức mạnh không tăng vọt.
> Giá và con số là điểm xuất phát; chạy `bal()` để chỉnh.

---

## 1. Luật chung

### 1.1. Dạng một trang bị
| Phần | Ví dụ (Nhẫn Băng) |
|---|---|
| **Chỉ số** — số cộng thẳng vào bóng | +10% tốc |
| **Nội tại** — tên + hiệu ứng khi có sự kiện | **Hàn Khí:** chạm địch làm chậm 35% trong 1s. Chạm lần thứ 3 vào địch đang bị chậm → Đóng Băng 0.6s (mỗi 6s 1 lần) |

**Gợi ý dạng dữ liệu cho `ITEMS`:**
```js
ice:{name:'Nhẫn Băng',cost:2,ico:'❄',
  st:{spd:.10},                                   // chỉ số
  p:['Hàn Khí','Chạm địch: chậm 35% trong 1s. Lần chạm thứ 3 vào địch đang chậm: Đóng Băng 0.6s (hồi 6s).'],
  P:{slow:.35,slowT:1,n:3,freeze:.6,cd:6}}        // số của nội tại, dùng cho cả luật lẫn mô tả
```
Giao diện thẻ trang bị: dòng chỉ số (chữ trắng) ở trên, tên nội tại (chữ vàng) và hiệu ứng ở dưới.

### 1.2. Bảng chỉ số dùng chung
| Chỉ số | Ký hiệu | Ghi chú |
|---|---|---|
| Dame cộng thêm | `+D` | Cộng vào Dame và mọi công thức "+ Dame cộng thêm" |
| Máu tối đa | `+Máu` | |
| Tốc độ | `+%Tốc` | |
| Độ bật | `+%Bật` | Đẩy bóng địch văng xa hơn khi va |
| Hút máu | `+%Hút` | Hồi bằng % sát thương gây ra |
| % sát thương | `+%ST` | Chỉ dùng ở món huyền thoại |

### 1.3. Luật nội tại
- Mỗi nội tại là **duy nhất**: không đeo hai món cùng tên (game đã cấm mua trùng).
- Hiệu ứng cùng loại từ nhiều nguồn **dùng chung tầng**: Cháy từ Đá Lửa và Cháy từ tướng khác cộng vào cùng 4 tầng tối đa.
- Nội tại thuộc hệ (vũ khí quay, Nộ, Nội Năng, combo, đạn) chỉ chạy với tướng có hệ đó. Bóng không hợp vẫn nhận **chỉ số**, phần nội tại hiện chữ mờ "Không có tác dụng với bóng này".

---

## 2. Hiệu ứng mới (nội tại trang bị dùng tới)
| Hiệu ứng | Luật | Cộng dồn | Hình ảnh |
|---|---|---|---|
| **Cháy** | Mất 0.5 máu mỗi giây mỗi tầng, trong 3s; dính lại thì làm mới | Tối đa 4 tầng | Lửa nhỏ quanh bóng |
| **Tê Liệt** | 0.4s không kích hoạt nội tại, tiến hóa, vũ khí, nhưng **vẫn trôi theo quán tính** (khác Choáng là đứng hình) | Không | Tia điện chạy quanh |
| **Đóng Băng** | Đứng hình. Bị chạm khi đang đóng băng thì vỡ băng: cú chạm đó ×1.5, hết đóng băng | Không; miễn 2s sau khi tan | Khối băng bọc bóng |
| **Vết Nứt** | Nhận thêm 15% sát thương trong 3s | Không (làm mới) | Vết nứt trên mặt bóng |
| **Từ Hóa** | Bị hút nhẹ về phía nguồn (lực 250) | Không | Đường sức từ mờ |
| **Nặng Nề** | Mỗi lần chạm tường mất 15% tốc trong 2s | Tối đa 3 lần | Bóng sẫm màu, rơi bụi |
| **Mù** | Đạn tự ngắm lệch ngẫu nhiên tới ±25° trong 1.5s | Không | Mắt sương mờ |
| **Đập Tường** (đã có ở Lyra, Borg) | Bị đẩy rồi chạm tường trong 0.6s thì nhận thêm sát thương | — | Tia bụi ở chỗ đập |

Tê Liệt và Đóng Băng tuân theo miễn khống chế sau Choáng đang có (`stunCD`).

---

## 3. 12 trang bị đang có — thêm nội tại

| id | Tên | Giá | Chỉ số (cũ → mới) | Nội tại mới |
|---|---|---|---|---|
| `edge` | ⚔ Lưỡi Mài | 4 → **5** | +1 D (giữ) | **Mài Sắc:** cứ lần chạm địch thứ 3 gây thêm sát thương bằng 2 × Dame cộng thêm |
| `armor` | ⛨ Giáp Thép | 2 | +25 → **+20 Máu** | **Vững Chãi:** mỗi cú va chạm vào bạn giảm 2 sát thương (tối thiểu còn 1) |
| `boots` | ➹ Giày Gió | 2 | +22% → **+15% Tốc** | **Đà Lao:** sau mỗi lần chạm tường, +15% tốc trong 1s |
| `fang` | ❥ Nanh Dơi | 3 | "hồi 15% sát thương" → **+10% Hút** | **Khát Máu:** dưới 50% máu, hút máu gấp đôi |
| `spring` | ❂ Lò Xo | 2 | +60% → **+40% Bật** | **Bật Ngược:** địch bị bạn đẩy mà **Đập Tường** trong 0.6s mất 3% máu tối đa |
| `hourglass` | ⧗ Đồng Hồ Cát | 2 | (không có) → **+10 Máu** | **Thời Gian Nén:** tiến hóa hàng C đến nhanh hơn 30% *(hiệu ứng cũ thành nội tại)* |
| `ward` | ✦ Bùa Chắn | 2 | (không có) → **+10 Máu** | **Lá Bùa:** chặn 20 sát thương đầu tiên; bùa vỡ thì nổ đẩy bóng địch gần đó văng 300 |
| `glove` | ✊ Găng Nặng | 3 | (không có) → **+0.5 D** | **Cú Đấm Chí Mạng:** 25% cú va chạm gây gấp đôi *(hiệu ứng cũ thành nội tại)* |
| `thorn` | ✹ Giáp Gai | 3 | (không có) → **+25 Máu** | **Gai Nhọn:** kẻ húc vào nhận lại 30% sát thương và bị **Vết Nứt** 2s |
| `potion` | ✚ Bình Máu | 3 | (không có) → **+15 Máu** | **Hồi Phục:** mỗi 2s hồi 1.5 máu; dưới 30% máu hồi gấp đôi |
| `ice` | ❄ Nhẫn Băng | 2 | (không có) → **+10% Tốc** | **Hàn Khí:** chạm địch làm chậm 35% 1s; lần chạm thứ 3 vào địch đang chậm → **Đóng Băng** 0.6s (hồi 6s) |
| `rage` | ♆ Mặt Nạ Nộ → **Mặt Nạ Cuồng** | 3 | (không có) → **+0.5 D** | **Cuồng Huyết:** dưới 40% máu, sát thương +35% |

Đổi tên Mặt Nạ Nộ thành Mặt Nạ Cuồng để không trùng chữ "Nộ" với hệ Nộ của Boran, Wukong, Ariston. Trong code `id` vẫn giữ là `rage`.

---

## 4. Trang bị mới (32 món)

Ký hiệu: 🅰 hợp tiến hóa hàng A (mỗi lần chạm) · 🅱 hàng B (đếm chạm) · 🅲 hàng C (thời gian) · ⚙ hệ riêng · 🛡 khắc chế · 👑 huyền thoại.

### 4.1. Theo hàng tiến hóa (mọi tướng dùng được)
| id | Tên | Giá | Chỉ số | Nội tại | Nhóm |
|---|---|---|---|---|---|
| `flint` | 🔥 Đá Lửa | 3 | +0.5 D | **Bén Lửa:** chạm địch gắn 1 tầng **Cháy** | 🅰 |
| `stud` | ⬢ Đinh Tán | 2 | +10 Máu | **Tích Lũy:** mỗi lần chạm tường, Dame +0.1 cả vòng (tối đa +1.5) | 🅰 |
| `crack` | ⚒ Búa Nứt | 3 | +0.5 D | **Đập Nứt:** chạm địch gắn **Vết Nứt** 3s | 🅰 |
| `tar` | ⬣ Hũ Nhựa Đường | 2 | +20 Máu | **Nhựa Dính:** chạm địch gắn **Nặng Nề** 3s | 🅰 |
| `metro` | ♩ Máy Đếm Nhịp | 2 | +10% Tốc | **Đúng Nhịp:** mọi tiến hóa hàng B cần ít hơn 1 lần đếm (tối thiểu 2) | 🅱 |
| `coil` | ϟ Lõi Sét | 3 | +0.5 D | **Tích Điện:** cứ 3 lần chạm địch, phóng sét ×1 Dame và **Tê Liệt** 0.4s | 🅱 |
| `drum` | ◉ Trống Trận | 3 | +15 Máu, +5% Tốc | **Hồi Trống:** cứ 4 lần chạm tường, +30% tốc 2s và lần chạm địch kế ×1.5 | 🅱 |
| `frost` | ✲ Lõi Băng Vĩnh Cửu | 4 | +25 Máu | **Băng Giá:** chạm cùng một địch 3 lần trong 3s → **Đóng Băng** 0.8s | 🅱 |
| `sun` | ☀ Đồng Hồ Mặt Trời | 3 | +15 Máu | **Chính Ngọ:** sau 10s trong vòng, +20% sát thương và +10% tốc | 🅲 |
| `seed` | ❦ Hạt Giống | 2 | +10 Máu | **Nảy Mầm:** mỗi 5s, +3 máu tối đa và hồi 3 (tối đa 8 lần) | 🅲 |

Cùng với Đồng Hồ Cát (hàng C), mỗi hàng tiến hóa giờ có món riêng: người chơi mua đồ khớp với tiến hóa đã chọn.

### 4.2. Theo hệ riêng (nội tại chỉ chạy với tướng có hệ đó)
| id | Tên | Giá | Chỉ số | Nội tại | Hợp với |
|---|---|---|---|---|---|
| `oil` | ⚙ Dầu Bôi Trục | 2 | +10% Tốc | **Trơn Tru:** vũ khí quay quanh quay nhanh hơn 30% | Elara, Valerius, Boran, Wukong, Ariston, Tsukiyo, Kazuki, Phong, Mirage |
| `chainx` | ⛓ Xích Nối Dài | 3 | +0.5 D | **Vươn Xa:** vũ khí quay quanh dài thêm 35% | như trên |
| `guard` | ⛉ Chuôi Gạt | 2 | +15 Máu | **Gạt Phăng:** gạt trúng vũ khí địch thì vũ khí địch ngừng quay 1s và bóng địch chậm 30% | như trên |
| `horn` | 📯 Tù Và Chiến | 3 | +20 Máu | **Hiệu Lệnh:** Nộ tích nhanh hơn 40% và không tụt trong 4s đầu | Boran, Wukong, Ariston |
| `jade` | ◈ Ngọc Tĩnh Tâm | 3 | +15 Máu | **Tĩnh Tâm:** Nội Năng hồi nhanh hơn 35%; Kip thêm 1 điểm tối đa | Tsukiyo, Kazuki, Kip |
| `scroll` | 📜 Bí Kíp Liên Hoàn | 3 | +0.5 D | **Liên Hoàn:** chuỗi combo giữ thêm 1.5s; đòn combo +20% sát thương | Ryoma, Phong, Mirage, Kazuki |
| `quiver` | ➶ Ống Tên Kép | 3 | +0.5 D | **Song Tiễn:** mỗi đạn bắn ra kèm 1 viên lệch 15°, 50% sát thương | Elara, Zero, Ignatius, Lyra, Roxie, Tsukiyo |
| `ricochet` | ↯ Đạn Nảy | 3 | +10% Tốc | **Phản Xạ:** đạn của bạn nảy tường 1 lần | như trên |
| `shard` | ✥ Mảnh Gương Vỡ | 4 | +15 Máu | **Ảo Ảnh:** mỗi 10s sinh 1 bóng giả 15 máu trong 4s | mọi tướng (mạnh nhất với Alice, Mirage) |
| `bell` | 🔔 Chuông Gọi Hồn | 3 | +15 Máu | **Chỉ Huy:** ụ pháo, bóng đồng hành, bóng giả, khỉ con của bạn có thêm 50% máu | Roxie, Aria, Alice, Mirage, Wukong B3 |

### 4.3. Khắc chế cơ chế
| id | Tên | Giá | Chỉ số | Nội tại | Chống |
|---|---|---|---|---|---|
| `anchor` | ⚓ Neo Sắt | 3 | +30 Máu, −10% Tốc | **Neo Chặt:** không bị **Đánh Văng** (thay bằng bị đẩy 300); bị đẩy yếu đi 40% | Harika, Batter, Lyra, Borg |
| `grease` | ◌ Mỡ Trơn | 2 | +10% Tốc | **Trơn Tuột:** không thể bị **bám**; kẻ chạm vào bị trượt văng 200 | Dracula, Koda (Cắn Giữ) |
| `lens` | ◎ Kính Thật | 2 | +0.5 D | **Nhìn Thấu:** đạn tự ngắm và lực hút của bạn bỏ qua bóng giả; đánh bóng giả, ụ pháo, bóng đồng hành ×2 | Alice, Mirage, Roxie, Aria, Kip |
| `cape` | ⌇ Áo Choàng Gió | 3 | +20 Máu | **Gió Chắn:** nhận ít hơn 35% sát thương từ đạn | Elara, Zero, Ignatius, Lyra |
| `clear` | ♫ Chuông Thanh Tẩy | 3 | +15 Máu | **Thanh Tẩy:** mỗi 8s tự xóa khống chế đang dính, miễn khống chế 0.5s | Lyra, Phong, Wukong, Harika |
| `calm` | ✿ Bùa Tỉnh Táo | 2 | +15 Máu | **Tỉnh Táo:** choáng, ngủ, hóa đá, trói, đóng băng ngắn hơn 40% | mọi tướng khống chế |
| `magnet` | ⊙ Nam Châm | 2 | +10% Tốc | **Từ Trường:** bóng địch trong 200 bị **Từ Hóa** (hút về bạn) | bóng thả diều (Elara, Zero); hợp bóng húc |
| `smoke` | ☁ Bom Khói | 2 | +15 Máu | **Màn Khói:** cứ 2 lần bị chạm, kẻ chạm bị **Mù** 1.5s | bóng bắn tự ngắm |

### 4.4. Huyền thoại (giá cao, mỗi bóng đeo tối đa 1, chỉ xuất hiện từ vòng 3)
| id | Tên | Giá | Chỉ số | Nội tại |
|---|---|---|---|---|
| `crown` | ♛ Vương Miện Bóng | 7 | +1 D, +20 Máu | **Vương Quyền:** mỗi lần chạm (tường hoặc địch) +1% sát thương cả vòng (tối đa +40%) |
| `heart` | ❤ Tim Rồng | 6 | +40 Máu | **Tái Sinh:** lần đầu vỡ, hóa trứng 1.5s (miễn sát thương) rồi sống lại 30% máu. Không cộng với Phượng Hoàng (Ignatius) hay Bất Tử (Dracula): lấy cái mạnh hơn |
| `void` | ◍ Ngọc Hố Đen | 7 | +0.5 D, +20 Máu | **Hố Đen:** mỗi 9s, hố đen 2s giữa sân hút mọi bóng địch và nuốt đạn địch |
| `storm` | ✶ Bão Đao | 6 | +0.5 D, +10% Tốc | **Bão Đao:** thêm 1 dao quay quanh (dài 40, 1 vòng mỗi giây, ×0.5 Dame) |

---

## 5. Kinh tế & cửa hàng
| Mục | Đề xuất |
|---|---|
| Kho trang bị | 12 + 32 = **44 món** |
| Mỗi lượt shop | 5 món, ít nhất **1 món hợp** với một trong 3 bóng gacha (hiện nhãn xanh "Hợp") |
| Huyền thoại | Từ vòng 3, mỗi lượt shop có 10% hiện 1 món huyền thoại |
| Bán lại | Nửa giá (làm tròn xuống), để đổi build giữa trận |

Tổng vàng một trận 5 vòng ≈ 6 + 4 × 8 = 38, đủ khoảng 10–12 món thường. Nhưng chỉ đeo được 3 món, nên điểm quyết định là **chọn 3 nội tại nào cho bóng nào** trong mỗi vòng.

---

## 6. Thứ tự đưa vào game
| Đợt | Việc | Lý do |
|---|---|---|
| **1** | Thêm nội tại cho **12 món đang có** (mục 3) và đổi dạng dữ liệu `ITEMS` sang chỉ số + nội tại | Ít việc nhất mà shop thay đổi ngay; 10/12 nội tại không cần hiệu ứng mới |
| **2** | 10 món theo hàng A / B / C + 3 món khắc chế Đánh Văng, bám, bóng giả (Neo Sắt, Mỡ Trơn, Kính Thật) | Lấp chỗ thiếu lớn nhất |
| **3** | Hiệu ứng mới (Cháy, Tê Liệt, Đóng Băng, Vết Nứt, Nặng Nề, Mù, Từ Hóa) + các món khắc chế còn lại | Cần dựng hiệu ứng trước |
| **4** | 10 món theo hệ riêng + nhãn "Hợp" trong shop | Chỉ hợp một số tướng |
| **5** | 4 món huyền thoại + bán lại | Thay đổi kinh tế, làm sau cùng |

Mỗi món xong: thêm vào `ITEMS` ở `js/heroes.js` **và** ở `server.py` (cùng giá), rồi chạy `bal()`.
