# BG — ROXIE & T-ZERO (LÀM LẠI)

> Bản hướng dẫn thiết kế, không có code. Thay mục 2 của `TUONG_DOT2.md`.
> Thang số theo bản BG đang chạy (sân 1000, bóng 40). Số của Roxie lấy từ `js/heroes.js` hiện tại; số của T-Zero là khởi điểm, chưa chạy mô phỏng.

**Đổi gì so với bản đang chạy**
- **T-Zero là một bóng riêng:** có máu, chỉ số và bộ chiêu của nó. Bản cũ chỉ phóng to Roxie và cộng 20 khiên trong 10s.
- **T-Zero là lớp giáp:** Roxie ngồi trong thì mọi sát thương trúng robot. Robot nổ thì Roxie nhảy ra, **không mất một giọt máu**.
- **Robot nằm trong nội tại,** không còn chỉ của ô C1. Hàng C giờ chọn **cách dùng robot**: C1 tự lái, C2 tự hành, C3 không lắp robot mà lắp thẳng vào người.
- **Mỗi ô A và B có hai mặt:** một cho Roxie, một cho T-Zero.

---

## 1. Roxie
| title | role | cost | hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|---|---|---|
| Thợ máy bánh răng | Dựng ụ pháo, lắp robot T-Zero | 3 | 95 | 1.0 | 1 | 1 | 0.95 | `#ffb347` / `#8a4b12` |

Máu giảm 105 → 95 vì giờ ô C nào cũng có thêm một lớp bảo vệ.

**Nội tại 1 — Bánh Răng & Ụ Pháo**
- Mỗi 1.7s rơi một bánh răng (tối đa 4 cái nằm chờ). Roxie chạm vào là nhặt; địch đi qua thì đá văng.
- Cứ **3 bánh răng** thì tiêu hết và được **cả hai**:
  - Dựng **Ụ Pháo** (20 máu, 12s, bắn đạn tự đuổi ×0.9 Dame mỗi 0.9s, tối đa 1 ụ). Đang có ụ thì sửa đầy và bắn ngay 3 viên.
  - Ghép 1 **Mảnh Cơ Giới**.
- Chạm địch: ×0.8 Dame.

**Nội tại 2 — Lắp Ráp T-Zero**
- Hiện 3 ô Mảnh Cơ Giới trên đầu Roxie: tay, thân, chân. Mảnh đến từ 3 bánh răng, hoặc **tự có thêm 1 mảnh mỗi 8s**.
- **Đủ 3 mảnh:** gọi T-Zero (0.5s lắp ráp, Roxie miễn sát thương trong lúc đó). Cách dùng tùy hàng C.
- T-Zero nổ thì gom lại 3 mảnh từ đầu.
- Trong lúc T-Zero còn sống, mỗi 3 bánh răng **sửa 8 máu cho nó** thay vì ghép mảnh.

---

## 2. T-Zero *(bóng riêng)*
| hp | spd | bounce | knock | size | màu |
|---|---|---|---|---|---|
| 45 | 0.9 | 1 | 2.0 | 1.45 | `#8a93a8` / `#ffb347` |

**Bộ chiêu của T-Zero**
- **Đấm Thép:** chạm địch ×1.6 Dame, đẩy 420.
- **Phun Lửa:** mỗi 4s, địch trong 240 thì phun nón 60° về phía nó trong 0.8s, ×0.15 Dame mỗi 0.1s, gây Cháy.
- **Tự Hủy:** hết máu thì nổ bán kính 170, ×2 Dame. Không làm đau Roxie.

**Không có đồng hồ đếm ngược:** T-Zero ở lại tới khi bị phá.

---

## 3. Bảng tiến hóa
| | 1 | 2 | 3 |
|---|---|---|---|
| **A** | **Nam Châm** — bánh răng ở gần bị hút về, Roxie tự bẻ hướng bay tới bánh răng.<br>🤖 *T-Zero:* mỗi lần Đấm trúng, 1 bánh răng văng ra từ người địch | **Pháo Kích** — mỗi lần chạm tường bắn 1 viên pháo ×0.7 Dame.<br>🤖 *T-Zero:* **Húc** — chạm tường thì lao thẳng về phía địch, tốc ×1.8 trong 0.7s, cú đấm kế ×1.4 (hồi 3s) | **Khai Tâm** — chạm địch: ụ pháo bật lò xo bay vào địch rồi nổ ×2.5 Dame, hoàn 2 bánh răng.<br>🤖 *T-Zero:* cú Đấm kèm Phun Lửa ngay lập tức (hồi 2s) |
| **B** | **Bất Ngờ Chưa** — cứ 2 lần bị chạm: lộn ra sau, chỗ cũ nổ choáng 0.6s; dùng được cả khi đang choáng.<br>🤖 *T-Zero:* cứ 3 lần bị chạm: dậm đất bán kính 150, choáng 0.5s | **Ụ Đôi** — giữ được 2 ụ.<br>🤖 *T-Zero:* các ụ **gắn lên vai robot**, đi theo và bắn từ đó; ụ không mất máu | **Gia Cố Khung Gầm** — cứ 6 bánh răng nhặt được: ụ bắn mạnh thêm 15%, tối đa 4 lần.<br>🤖 *T-Zero:* cùng lúc đó máu tối đa của T-Zero +8, áp dụng cho cả lần gọi sau |
| **C** | **Buồng Lái** — xem 3.1 | **Tự Hành** — xem 3.2 | **Cyborg** — xem 3.3 |

### 3.1. C1 — Buồng Lái *(Roxie điều khiển T-Zero)*
- Đủ 3 mảnh: Roxie **nhảy vào trong** T-Zero. Trên sân còn một bóng là T-Zero, mặt Roxie lộ sau tấm kính.
- **T-Zero là lớp giáp trọn vẹn:** mọi sát thương trừ vào máu robot, kể cả độc, sát thương chuẩn và bão cuối trận. Máu Roxie **khóa nguyên**.
- **Robot nổ:** Roxie bật ra phía xa địch, miễn sát thương 0.6s, **giữ đúng số máu lúc leo lên**. Đòn phá robot có dư bao nhiêu cũng không lan sang Roxie.
- Có người lái thì robot khéo hơn: tự bẻ hướng về phía địch, và Phun Lửa hồi 3s thay vì 4s.
- **Trận kết thúc lúc đang lái:** Roxie ra trận kế với máu của Roxie. Robot không mang theo.

### 3.2. C2 — Tự Hành *(T-Zero đánh riêng)*
- Đủ 3 mảnh: T-Zero ra sân thành **bóng thứ hai**, tự đuổi theo địch. Roxie vẫn ở ngoài, tiếp tục nhặt bánh răng và dựng ụ.
- Robot tự hành mạnh kém hơn vì địch phải đánh hai bóng: Đấm ×1.1 thay vì ×1.6, máu 38.
- **Che Chắn:** T-Zero ở trong 130 quanh Roxie thì chịu thay **toàn bộ** cú chạm trúng Roxie (mỗi 2.5s một lần). Đòn đó vượt quá máu robot thì robot nổ, Roxie vẫn không mất máu.
- Hiệu ứng khống chế trúng ai chỉ người đó chịu.
- Roxie vỡ thì T-Zero dừng lại và thua luôn.

### 3.3. C3 — Cyborg *(không gọi robot)*
- Mỗi mảnh lắp thẳng lên người Roxie, giữ tới hết trận, đúng thứ tự:

| Mảnh | Phần lắp | Tác dụng |
|---|---|---|
| 1 | **Tay máy** | Chạm địch ×1.5 Dame thay vì ×0.8 |
| 2 | **Giáp ngực** | Lớp giáp 14, vỡ thì 8s sau tự đầy lại. Đòn phá giáp không lan sang máu |
| 3 | **Chân phản lực** | +20% tốc; chạm tường thì lao về phía địch (hồi 4s) |
| 4 trở đi | **Độ thêm** | Mỗi mảnh +6% sát thương, tối đa 5 mảnh |

- Mặt 🤖 của ô A và B áp dụng cho Roxie khi đã lắp đủ 3 mảnh. "Cú Đấm" tính là cú chạm của Roxie, máu tối đa cộng thêm tính vào Giáp ngực (+3 mỗi lần).

---

## 4. Số
**P (Roxie):** `dmg:3.37, touch:.8, reach:45, gearT:1.7, gearMax:4, gearSpd:.03, need:3, turHp:20, turLife:12, turT:.9, tur:.9, mag:320, shell:.7, det:2.5, flipD:120, flipStun:.6, partN:3, partT:8, callT:.5, fixBot:8, gearN:6, turUp:.15, upMax:4`

**P (T-Zero):** `hp:45, punch:1.6, punchPush:420, fireT:4, fireR:240, fireDeg:60, fireDur:.8, fireX:.15, fireTick:.1, boomR:170, boomX:2, rushM:1.8, rushT:.7, rushX:1.4, rushCd:3, fireCd2:2, stompN:3, stompR:150, stompStun:.5, hpUp:8, pilotFire:3, ejectSafe:.6, autoHp:38, autoPunch:1.1, guardR:130, guardCd:2.5`

**P (Cyborg):** `armX:1.5, plate:14, plateT:8, legSpd:.2, legCd:4, modX:.06, modMax:5, plateUp:3`

---

## 5. Gặp các luật đặc biệt
| Tình huống | Luật |
|---|---|
| Sát thương theo % máu (Đánh Văng, Ratok) | Tính theo máu **T-Zero** khi đang lái |
| Kết liễu dưới ngưỡng máu (Death, Dahlia) | Chỉ phá robot, Roxie nhảy ra bình thường |
| Dracula, Koda bám và hút | Hút máu robot; robot nổ thì kẻ bám văng ra |
| Câm Lặng | Robot ngừng Phun Lửa và Húc, vẫn Đấm. Roxie ngừng nhặt bánh răng |
| Trang bị | Lúc đang lái, Dame cộng thêm và tốc áp dụng cho robot; hồi máu và hút máu **không** hồi robot, Roxie cũng không hồi. Chỉ bánh răng mới sửa được robot |
| Dahlia cướp | Robot có người lái: không cướp được. Robot tự hành: mượn 3s rồi trả, như Hộ Vệ của Aria |
| Aurum Hóa Vàng | T-Zero là bóng, không phải vật thể, nên chỉ mất 10 máu mỗi lần chạm |
| Luca cải trang thành Roxie | Dùng được mảnh và ụ; hết giờ mà đang lái thì robot tan, không nổ |
| Tua ngược (Seren, Caelus) | Chỉ tua vị trí của robot, không dựng lại robot đã nổ |

## 6. Dựng
- **Buồng Lái:** cùng kiểu đổi sang bóng khác như phù thủy (`js/simw.js`), nhưng phải **giữ riêng máu Roxie** và trả lại đúng số đó, không quy đổi phần trăm.
- Chỗ cần sửa chắc nhất là hàm `hurt`: đang lái thì trừ vào máu robot, về 0 thì gọi "nhảy ra" và **bỏ phần dư**. Đặt trước bước kiểm tra vỡ bóng để Roxie không bị tính là chết.
- **Tự Hành:** bóng đồng hành như Hộ Vệ của Aria, thêm Truy Đuổi.
- **Bỏ** các số cũ `zeroT, zeroGears, zeroLife, zeroSh, zeroHit, zeroBoom, fastT, fixT, fix` và tiến hóa Sản Xuất Hàng Loạt, Sửa Chữa, Dây Chuyền.
- **Thử nghiệm bắt buộc:** Roxie còn 1 máu leo lên robot, robot nhận đòn 200 sát thương. Kết quả đúng: robot nổ, Roxie còn đúng 1 máu.
- **Giao diện:** hai thanh máu chồng nhau khi đang lái, thanh robot màu thép ở ngoài, thanh Roxie mờ ở trong có hình ổ khóa.

## 7. Cân bằng
- Mục tiêu: ba ô C chênh nhau dưới 5% tỉ lệ thắng, Roxie tổng khoảng 48–52%.
- Buồng Lái dễ quá mạnh nhất vì có thể gọi robot lần hai. Nếu vượt: tăng thời gian có mảnh miễn phí (8s → 10s) trước, rồi mới giảm máu robot.
- Khắc chế: bóng áp sát nhanh trước khi đủ 3 mảnh (khoảng 12–18s đầu), bóng đá văng bánh răng nhiều, Kính Thật (×2 lên ụ và robot tự hành).
