# BG — TRANG BỊ & HIỆU ỨNG MỚI

> Bản thiết kế, không có code. Dựa trên `js/heroes.js` bản mới nhất (25 tướng, 12 trang bị, đeo tối đa 3 món, bắt đầu 6 vàng, mỗi vòng +7 đến +8 vàng).
> Viết theo đúng dạng `ITEMS` trong code: `id`, tên, giá, biểu tượng, mô tả `d`. Có thêm cột **nhóm** và **chỗ gắn luật** để người code biết đặt vào đâu trong `sim.js`.
> Giá và con số là điểm xuất phát; chạy `bal()` để chỉnh.

---

## 1. 12 trang bị đang có

| id | Tên | Giá | Hiệu ứng | Nhóm | Nhận xét của người thiết kế |
|---|---|---|---|---|---|
| `edge` | ⚔ Lưỡi Mài | 4 | Dame cộng thêm +1 | Tấn công | Mạnh nhất theo giá: +1 Dame là +30–60% với Dame gốc 1.6–3.4. Lại còn nhân vào mọi công thức "+ Dame cộng thêm". Giữ 4 vàng hoặc tăng lên 5 |
| `armor` | ⛨ Giáp Thép | 2 | Máu tối đa +25 | Phòng thủ | Ổn |
| `boots` | ➹ Giày Gió | 2 | Tốc độ +22% | Di chuyển | Ổn. Bóng húc nhanh hơn nghĩa là va nhiều hơn, nên mạnh với Classic |
| `fang` | ❥ Nanh Dơi | 3 | Hồi máu bằng 15% sát thương gây ra | Hồi phục | Ổn |
| `spring` | ❂ Lò Xo | 2 | Độ bật +60%, nảy tường mạnh hơn | Di chuyển | Ổn |
| `hourglass` | ⧗ Đồng Hồ Cát | 2 | Tiến hóa hàng C đến nhanh hơn 30% | Tiến hóa | Món duy nhất chạm tới A/B/C. Nên có món tương ứng cho hàng B (mục 3) |
| `ward` | ✦ Bùa Chắn | 2 | Chặn 20 sát thương đầu tiên | Phòng thủ | Ổn |
| `glove` | ✊ Găng Nặng | 3 | 25% cú va chạm gây gấp đôi sát thương | Tấn công | Ổn |
| `thorn` | ✹ Giáp Gai | 3 | Kẻ húc vào nhận lại 30% sát thương | Phòng thủ | Khắc chế bóng húc, tốt |
| `potion` | ✚ Bình Máu | 3 | Mỗi 2s hồi 1.5 máu | Hồi phục | Ổn |
| `ice` | ❄ Nhẫn Băng | 2 | Chạm địch: làm chậm 35% trong 1s | Khống chế | Ổn |
| `rage` | ♆ Mặt Nạ Nộ | 3 | Dưới 40% máu: sát thương +35% | Tấn công | Trùng tên "Nộ" với hệ Nộ mới. Đề xuất đổi tên thành **Mặt Nạ Cuồng** |

**Còn thiếu:**
- Không có món nào cho hàng **B**.
- Không có món nào dùng các hệ mới: vũ khí quay, Nộ, Nội Năng, combo, Đánh Văng, bám, bóng giả.
- Không có món **khắc chế cơ chế** (chống bị bám, chống Đánh Văng, chống bóng giả, chống đạn), nên một số tướng chưa có cách đối phó bằng đồ.

---

## 2. Hiệu ứng mới (dùng cho trang bị, sau này dùng được cho tướng)

| Hiệu ứng | Luật | Cộng dồn | Hình ảnh | Đã có tướng dùng gần giống |
|---|---|---|---|---|
| **Cháy** | Mất 0.5 máu mỗi giây mỗi tầng, trong 3s; dính lại thì làm mới 3s | Tối đa 4 tầng | Lửa nhỏ quanh bóng | Hỏa Ấn của Ignatius (riêng, không cộng chung) |
| **Tê Liệt** | 0.4s không kích hoạt nội tại / tiến hóa / vũ khí, nhưng **vẫn trôi theo quán tính** (khác Choáng là đứng hình) | Không | Tia điện nhỏ chạy quanh | — |
| **Đóng Băng** | Đứng hình 0.8s. Bị chạm trong lúc đóng băng thì **vỡ băng**: cú chạm đó ×1.5, hết đóng băng | Không; miễn 2s sau khi tan | Khối băng bọc bóng | Nhẫn Băng (chỉ làm chậm) |
| **Vết Nứt** | Nhận thêm 15% sát thương trong 3s | Không (làm mới) | Vết nứt trên mặt bóng | Hỏa Bạo của Ignatius (+25%) |
| **Từ Hóa** | Bị hút nhẹ về phía nguồn (lực 250) trong lúc còn hiệu lực | Không | Đường sức từ mờ nối hai bóng | Lực hút về địch có sẵn |
| **Nặng Nề** | Mỗi lần chạm tường mất 15% tốc trong 2s (nảy yếu đi) | Tối đa 3 lần | Bóng sẫm màu, rơi bụi | — |
| **Mù** | Đạn tự ngắm của bóng bị mù lệch ngẫu nhiên tới ±25° trong 1.5s | Không | Mắt sương mờ trên bóng | Tsukiyo C1 |

Quy ước chung:
- Mọi hiệu ứng khống chế (Tê Liệt, Đóng Băng) tuân theo miễn khống chế sau Choáng đang có (`stunCD`).
- Hiệu ứng nào cũng hiện biểu tượng nhỏ cạnh thanh máu, có đếm ngược.

---

## 3. Trang bị mới (28 món)

Ký hiệu nhóm: 🅰 hàng A (mỗi lần chạm) · 🅱 hàng B (đếm chạm) · 🅲 hàng C (theo thời gian) · ⚙ hệ thống riêng · 🛡 khắc chế · 👑 huyền thoại.

### 3.1. Theo hàng tiến hóa (cho mọi tướng)
| id | Tên | Giá | `d` (mô tả trong game) | Nhóm | Chỗ gắn luật |
|---|---|---|---|---|---|
| `flint` | 🔥 Đá Lửa | 3 | Chạm địch: gắn 1 tầng **Cháy** (tối đa 4) | 🅰 | `onFoe` |
| `stud` | ⬢ Đinh Tán | 2 | Mỗi lần chạm tường: Dame +0.1 cả vòng (tối đa +1.5) | 🅰 | `onWall` |
| `crack` | ⚒ Búa Nứt | 3 | Chạm địch: gắn **Vết Nứt** 3s | 🅰 | `onFoe` |
| `tar` | ⬣ Hũ Nhựa Đường | 2 | Chạm địch: gắn **Nặng Nề** 3s | 🅰 | `onFoe` |
| `metro` | ♩ Máy Đếm Nhịp | 2 | Mọi tiến hóa hàng B cần ít hơn 1 lần đếm (tối thiểu 2) | 🅱 | chỗ đọc `%N` trong `onWall` / `onFoe` / `onBy` |
| `coil` | ϟ Lõi Sét | 3 | Cứ 3 lần chạm địch: phóng sét ×1 Dame và **Tê Liệt** 0.4s | 🅱 | `onFoe`, đếm riêng |
| `drum` | ◉ Trống Trận | 3 | Cứ 4 lần chạm tường: +30% tốc 2s, lần chạm địch kế ×1.5 | 🅱 | `onWall` |
| `frost` | ✲ Lõi Băng Vĩnh Cửu | 4 | Chạm cùng một địch 3 lần trong 3s: **Đóng Băng** nó 0.8s | 🅱 | `onFoe` |
| `sun` | ☀ Đồng Hồ Mặt Trời | 3 | Sau 10s: +20% sát thương, +10% tốc | 🅲 | `tick`, đọc `b.T` |
| `seed` | ❦ Hạt Giống | 2 | Mỗi 5s: +3 máu tối đa và hồi 3 (tối đa 8 lần) | 🅲 | `tick` |

Cùng với Đồng Hồ Cát đang có, mỗi hàng giờ có món riêng. Người chơi mua đồ theo tiến hóa đã chọn, đó là build thật sự.

### 3.2. Theo hệ thống (chỉ có tác dụng với tướng dùng hệ đó)
| id | Tên | Giá | `d` | Hợp với | Chỗ gắn luật |
|---|---|---|---|---|---|
| `oil` | ⚙ Dầu Bôi Trục | 2 | Vũ khí quay quanh quay nhanh hơn 30% | Elara, Valerius, Boran, Wukong, Ariston, Tsukiyo, Kazuki, Phong, Mirage | `weapons()` |
| `chainx` | ⛓ Xích Nối Dài | 3 | Vũ khí quay quanh dài thêm 35% | như trên | `weapons()` |
| `guard` | ⛉ Chuôi Gạt | 2 | Gạt vũ khí địch: vũ khí địch ngừng quay 1s, bóng địch chậm 30% | như trên | chỗ xử lý vũ khí chạm vũ khí |
| `horn` | 📯 Tù Và Chiến | 3 | Nộ tích nhanh hơn 40% và không tụt trong 4s đầu | Boran, Wukong, Ariston | `addNu()` |
| `jade` | ◈ Ngọc Tĩnh Tâm | 3 | Nội Năng hồi nhanh hơn 35%. Kip: thêm 1 điểm tối đa | Tsukiyo, Kazuki, Kip | chỗ hồi Nội Năng |
| `scroll` | 📜 Bí Kíp Liên Hoàn | 3 | Chuỗi combo giữ thêm 1.5s; đòn combo +20% sát thương | Ryoma, Phong, Mirage (+ Kazuki B1) | chỗ xóa chuỗi / ra đòn combo |
| `quiver` | ➶ Ống Tên Kép | 3 | Mỗi đạn bắn ra kèm 1 viên lệch 15°, 50% sát thương | Elara, Zero, Ignatius, Lyra, Roxie, Tsukiyo | `shoot()` |
| `bounce` | ↯ Đạn Nảy | 3 | Đạn của bạn nảy tường 1 lần | như trên | `projs()` chỗ ra khỏi sân |
| `bat` | ✥ Mảnh Gương Vỡ | 4 | Mỗi 10s sinh 1 bóng giả 15 máu trong 4s | mọi tướng (mạnh nhất với Alice, Mirage) | `decoy()` |

**Giao diện shop:** món hệ thống chỉ hiện nhãn xanh **"Hợp với bóng của bạn"** khi hợp với ít nhất 1 trong 3 bóng gacha. Bóng không hợp mà vẫn đeo thì món không có tác dụng; nên hiện chữ mờ "Không có tác dụng với bóng này" ở màn đeo đồ.

### 3.3. Khắc chế cơ chế
| id | Tên | Giá | `d` | Chống | Chỗ gắn luật |
|---|---|---|---|---|---|
| `anchor` | ⚓ Neo Sắt | 3 | Không bị **Đánh Văng** (thay bằng bị đẩy 300); bị đẩy giảm 40% | Harika, Batter, Lyra, Borg | `push()` + chỗ Đánh Văng |
| `grease` | ◌ Mỡ Trơn | 2 | Không thể bị **bám**; kẻ chạm vào bị trượt văng 200 | Dracula, Koda (Cắn Giữ) | `latches()` |
| `lens` | ◎ Kính Thật | 2 | Đạn tự ngắm và lực hút của bạn bỏ qua bóng giả; đánh bóng giả, ụ pháo, bóng đồng hành ×2 | Alice, Mirage, Roxie, Aria, Kip | `near()` + `hurt()` |
| `cape` | ⌇ Áo Choàng Gió | 3 | Nhận ít hơn 35% sát thương từ đạn | Elara, Zero, Ignatius, Lyra | `hurt()` khi `type==='proj'` |
| `clear` | ♫ Chuông Thanh Tẩy | 3 | Mỗi 8s tự xóa khống chế đang dính và miễn khống chế 0.5s | Lyra, Phong, Wukong, Harika | `tick` |
| `calm` | ✿ Bùa Tỉnh Táo | 2 | Choáng, ngủ, hóa đá, trói, đóng băng ngắn hơn 40% | mọi tướng khống chế | `stun()`, `root` |
| `magnet` | ⊙ Nam Châm | 2 | Bóng địch trong 200 bị **Từ Hóa** (hút nhẹ về bạn) | khắc chế bóng thả diều; hợp bóng húc | `move()` |
| `smoke` | ☁ Bom Khói | 2 | Cứ 2 lần bị chạm: kẻ chạm bị **Mù** 1.5s | bóng bắn tự ngắm | `onBy` |

### 3.4. Huyền thoại (giá cao, mỗi bóng đeo tối đa 1, chỉ xuất hiện từ vòng 3)
| id | Tên | Giá | `d` | Ghi chú |
|---|---|---|---|---|
| `crown` | ♛ Vương Miện Bóng | 7 | Mỗi lần chạm (tường hoặc địch): +1% sát thương cả vòng (tối đa +40%) | Biến mọi bóng thành "càng chạm càng đau" như Classic |
| `heart` | ❤ Tim Rồng | 6 | Lần đầu vỡ: hóa trứng 1.5s (miễn sát thương), sống lại với 30% máu | Không cộng với Phượng Hoàng (Ignatius) hay Bất Tử (Dracula): lấy cái mạnh hơn |
| `void` | ◍ Ngọc Hố Đen | 7 | Mỗi 9s: hố đen 2s giữa sân hút mọi bóng địch và nuốt đạn địch | Khoảnh khắc lớn, dễ quay clip |
| `storm` | ✶ Bão Đao | 6 | Thêm 1 dao quay quanh (dài 40, quay 1 vòng / 1s, ×0.5 Dame) | Cho bóng không có vũ khí quay một vũ khí; dùng hệ vũ khí quay quanh |

---

## 4. Kinh tế & cửa hàng

| Mục | Hiện tại | Đề xuất |
|---|---|---|
| Số món trong kho | 12 | 12 + 28 = **40** |
| Số món mỗi lượt shop | (theo code) | 5 món. Ít nhất **1 món hợp** với một bóng gacha của bạn |
| Huyền thoại | — | Từ vòng 3, mỗi lượt shop có 10% hiện 1 món huyền thoại |
| Đổi hàng | 1 vàng | Giữ nguyên |
| Bán lại | — | Thêm: bán lại được một nửa giá (làm tròn xuống), để đổi build giữa trận |
| Mua trùng (tùy chọn) | — | Mua trùng một món đang có → món đó lên **★2**: hiệu ứng ×1.5, vẫn chiếm 1 ô |

Tổng vàng một trận 5 vòng ≈ 6 + 4 × 8 = 38. Đủ mua khoảng 10–12 món thường, hoặc 1 huyền thoại cộng 7–8 món thường. Như vậy món huyền thoại là một quyết định thật, không phải mua cho có.

---

## 5. Thứ tự đưa vào game

| Đợt | Món | Lý do |
|---|---|---|
| **1** (12 món, gần như không cần hệ thống mới) | Đá Lửa, Đinh Tán, Búa Nứt, Máy Đếm Nhịp, Trống Trận, Đồng Hồ Mặt Trời, Hạt Giống, Dầu Bôi Trục, Xích Nối Dài, Neo Sắt, Mỡ Trơn, Kính Thật | Lấp chỗ thiếu: món hàng A / B / C, vũ khí quay, và 3 món khắc chế cơ chế đang "không có lời giải" (Đánh Văng, bám, bóng giả) |
| **2** (cần thêm hiệu ứng mới) | Lõi Sét, Lõi Băng Vĩnh Cửu, Hũ Nhựa Đường, Bom Khói, Nam Châm, Chuông Thanh Tẩy, Bùa Tỉnh Táo, Áo Choàng Gió | Cần các hiệu ứng mới ở mục 2: Tê Liệt, Đóng Băng, Nặng Nề, Mù, Từ Hóa |
| **3** (hệ tài nguyên và đạn) | Tù Và Chiến, Ngọc Tĩnh Tâm, Bí Kíp Liên Hoàn, Ống Tên Kép, Đạn Nảy, Chuôi Gạt, Mảnh Gương Vỡ | Chỉ hợp một số tướng; cần nhãn "Hợp" trong shop trước |
| **4** | 4 món huyền thoại + bán lại + mua trùng ★2 | Thay đổi kinh tế, nên làm sau khi đã cân bằng xong đợt 1–3 |

Mỗi món xong: thêm vào `ITEMS` ở `js/heroes.js` **và** ở `server.py` (cùng giá), rồi chạy `bal()`.
