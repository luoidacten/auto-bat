# AUTO BATTLE — HƯỚNG DẪN ĐỒ HỌA

> Tài liệu cho người làm hình, **không có code**. Đã chốt: **web trước, nhân vật 3D tô kiểu truyện tranh, hiệu ứng chiêu 2D, chạy bằng Three.js**.
> **Cách làm chính:** dựng tướng thẳng trong game bằng khối 3D đơn giản, theo `TAO_HINH_TUONG.md`. Không cần Tripo hay Blender.
> `TAO_HINH_VALERIUS_ELARA.md` là bản kỹ hơn cho 2 tướng đầu, kèm lời nhắc nếu muốn tạo ảnh. Diễn biến từng chiêu: bảng Hoạt ảnh trong `6_TUONG_MAU.md` và `DOT_2.md` … `DOT_12.md`.
> Các mức dung lượng và kích thước là mục tiêu khởi điểm, sẽ chỉnh lại sau khi thử trên điện thoại thật.

## 1. Năm luật hình
1. **Nhìn từ xa phải ra ai.** Camera cao, tướng chỉ cao cỡ 90–120 điểm ảnh trên điện thoại. Dáng và vũ khí quan trọng hơn hoa văn.
2. **Một tướng, một màu chủ.** Màu chủ chiếm khoảng 60%, màu phụ 30%, màu nhấn 10%.
3. **Đối tượng nổi theo thứ tự:** vùng nguy hiểm → chiêu → tướng → sàn. Sàn không bao giờ rực hơn tướng.
4. **Mọi đòn đều có 4 nhịp:** lấy đà, tung, trúng, thu chiêu.
5. **Hình không nói dối.** Vệt chém rộng bao nhiêu thì vùng trúng đúng bấy nhiêu.

## 2. Phong cách "Truyện tranh mực và ánh màu" bản 3D
| Phần | Làm thế nào |
|---|---|
| **Tỉ lệ người** | Khoảng 3,5 đầu. Đầu, bàn tay, vũ khí to hơn thật; chân ngắn, chắc |
| **Khối** | Mảng lớn, cạnh vát rõ. Không ren, không xích li ti, không họa tiết nhỏ |
| **Màu bề mặt** | Màu phẳng. Không vẽ sẵn bóng đổ |
| **Ánh sáng** | 2 tông sáng và tối, ranh giới gọn. Vùng tối ngả tím xanh, **không** ngả đen |
| **Viền ngoài** | Mực xanh đen `#14121f`, dày khoảng 2–3 điểm ảnh, đều nhau ở mọi tướng |
| **Nét trong** | Mắt vẽ 2D dán lên đầu; khe giáp và nếp áo làm bằng khe hở giữa các khối |
| **Viền sáng** | Một vệt sáng mảnh màu chủ ở phía lưng để tách tướng khỏi sàn |
| **Kim loại** | Vẽ mảng sáng tối như truyện tranh, không phản chiếu như gương |
| **Mặt** | Mắt to, lông mày đậm, miệng đơn giản. Có 4 mặt: thường, gầm, đau, thắng |

**Phe:** vòng tròn dưới chân và viền vùng chiêu, bạn xanh `#3fa7ff`, địch đỏ `#ff4d4d`. Không đổi màu áo tướng.

**Tránh:** da bóng như nhựa, màu xám đều, chi tiết giống ảnh chụp, ánh sáng rực cả màn, hoa văn dày.

## 3. Camera và sân
- Nhìn xiên khoảng **50°** từ trên xuống, góc ống kính hẹp để hình ít méo.
- 1 đv = 1 đơn vị trong cảnh 3D. Tướng thường cao khoảng **1,9 đv**.
- Solo: thấy cả hai tướng, tự kéo gần khi họ sát nhau, xa ra khi tách nhau. Không xoay camera trong trận.
- Chiêu cuối: chỉ kéo gần nhẹ 8–10%, không cắt cảnh, vì người đang tự điều khiển vẫn phải thấy sân.
- Sàn dựng từ mảnh ghép: ô sàn, tường, góc, cột, mép vực, đồ trang trí. Tường **tối viền trên sáng**; mép vực có **dải sáng đá vụn** để phân biệt trong một cái nhìn.
- Cột và tường che khuất tướng thì mờ đi, vẫn thấy dáng tướng phía sau.

**Sàn đầu tiên, Đấu Trường Đá:** đá xám xanh `#5b6472`, khe mạch `#3d4452`, viền tường sáng `#8d97a8`, cờ vải đỏ rượu trầm `#6e3040`, 4 cột đá tròn. Nắng chiều xiên từ góc trên trái.

## 4. Quy trình làm một tướng
Dựng trực tiếp trong game, không qua công cụ 3D nào khác. Quy tắc ghép khối, 5 khung thân và mặt: phần A của `TAO_HINH_TUONG.md`.

| Bước | Việc | Xong khi |
|---|---|---|
| **1. Bóng đen** | Khung thân và khối chính, tô toàn đen | Còn 100 điểm ảnh vẫn nhận ra |
| **2. Ba điểm nhận dạng** | Làm to 3 thứ có dấu 🔑, tô màu | Nhìn một giây biết là ai |
| **3. Hoàn thiện** | Mặt, viền mực, vệt sáng lưng | Đứng trên sàn không chìm |
| **4. Đứng, chạy** | Đúng mục Điệu bộ | Chân không trượt |
| **5. Đánh thường, 4 chiêu** | Theo bảng Hoạt ảnh | Tắt hiệu ứng vẫn phân biệt được chiêu |
| **6. Hiệu ứng** | Theo mục 7 | Khớp với tầm trong bảng chiêu |
| **7. Kiểm tra** | Mục 9 | Đạt hết |

**Khi nào mới cần mẫu 3D ngoài:** chỉ khi dựng xong Valerius và Elara mà thấy khối ghép vẫn quá thô. Lúc đó thay phần thân, còn khớp, động tác và hiệu ứng giữ nguyên.

## 5. Mức kỹ thuật
| Thứ | Mục tiêu |
|---|---|
| Số khối mỗi tướng | 25–45, tối đa 60, gồm vũ khí |
| Lưới mỗi tướng | Dưới 8.000 tam giác; bản Võ Đài khoảng một nửa vì có tới 8 tướng |
| Gộp khối | Các khối cùng một khớp gộp lại thành một để chạy nhẹ |
| Ảnh | Chỉ 4 khuôn mặt mỗi tướng và bộ nét cọ dùng chung |
| Hướng | Gốc ở giữa hai bàn chân, mặt nhìn theo trục Z dương |
| Tốc độ | 60 hình/giây trên máy tính, ít nhất 30 trên điện thoại tầm trung |

**Tên động tác:** `dung`, `chay`, `danh_1`, `danh_2`, `s1`, `s2`, `s3`, `s4`, `phu`, `trung_don`, `bay_lui`, `choang`, `hat_tung`, `guc`, `thang`.
**Mỗi động tác đánh có 3 mốc:** `tung`, `trung`, `thu`. Game tính sát thương ở mốc `trung`, nên hình và đòn luôn khớp.

## 6. Bộ động tác
| Loại | Động tác |
|---|---|
| **Dùng chung mọi tướng dáng người** | Trúng đòn, bay lùi, choáng, hất tung, gục |
| **Chung theo vũ khí** | Đứng, chạy, đánh thường: một tay, hai tay nặng, đâm dài, song đao, tay không, cung nỏ, súng ngắn, súng dài, phép |
| **Riêng từng tướng** | S1–S4, chiêu phụ, dáng thắng, Điệu bộ |

**Để động tác ra chất truyện tranh:**
- Giữ dáng lấy đà lâu, vung thật nhanh, rồi giữ dáng cuối.
- Lấy đà phải thấy từ bóng đen: vũ khí tách khỏi người.
- Khi vung, kéo dài vũ khí hoặc cánh tay 10–20% trong thoáng chốc.
- Khựng hình: cả hai tướng dừng, hiệu ứng vẫn chạy.
- Tướng nặng chuyển trọng tâm trước khi đánh; tướng nhẹ bật ngay.
- Áo choàng, tóc, khăn tự đung đưa theo chuyển động.

**Thân không phải người, cần bộ khớp riêng:** T-Zero, Oktava, Galo dạng thú, quạ Oca, tàu của Rannata, sơn dương của July, Gorm và 6 phù thủy.

## 7. Hiệu ứng chiêu
Nét cọ 2D đặt vào cảnh 3D, vẽ thẳng bằng code. Mỗi chiêu ghép từ 5 lớp:

| Lớp | Là gì | Lưu ý |
|---|---|---|
| **1. Vùng báo** | Hình trên sàn, viền xanh hoặc đỏ, đầy dần theo thời gian | Luôn hiện, kể cả khi giảm hiệu ứng |
| **2. Vệt chính** | Nét chém, đường tên, sóng | Đầu nhọn, đuôi xơ, lõi trắng rồi tới màu chủ |
| **3. Điểm trúng** | Chớp trắng 1–2 hình, tia nhọn 4–8 cánh | Chỉ hiện khi trúng thật |
| **4. Mảnh vụn** | Đá, lá, lông, tia thép | Tối đa khoảng 20 mảnh mỗi chiêu nhỏ |
| **5. Dấu còn lại** | Vết nứt, vết cháy | Tan trong 0,5 giây, trừ vùng còn gây sát thương |

**Bộ nét cọ dùng chung cần vẽ trước (nền trong suốt, vẽ trắng để game tự đổi màu):** cung chém dày, cung chém mảnh, vệt đâm, vệt bay, vòng xung kích, chớp trúng, khói tròn, bụi chân, vết nứt sàn, mạng nhện nứt tường, mảnh khiên vỡ, sao choáng, xích trói, ánh hồi máu.

**Chữ truyện tranh** chỉ dùng cho: đập tường **"RẦM!"**, rớt đài, đòn kết liễu. Đòn thường không có chữ.

**Tùy chọn bắt buộc có:** tắt rung, giảm chớp, giảm hiệu ứng.

## 8. Giao diện
- Ảnh chân dung: chụp từ chính mẫu 3D, nền màu chủ, viền mực. Không vẽ riêng để khỏi lệch.
- Biểu tượng chiêu: một hình khối trắng trên nền màu chủ, đọc được ở cỡ 40 điểm ảnh.
- Màu loại sát thương: vật lý cam `#ff9a3d`, phép tím xanh `#8f7bff`, chuẩn trắng, hồi máu xanh `#58d68d`.
- Thanh trên đầu tướng: mục 8.1.

### 8.1. Thanh trên đầu tướng
Người dùng chọn kiểu gọn quen thuộc của MOBA điện thoại, thêm một **hàng nội tại ở dưới cùng**. Vẽ theo nét của game mình *(viền mực, góc vát)*, không chép khung của game khác.

```
              TÊN NGƯỜI CHƠI
   /--\ +----------------------------+
  | 15 || máu ▮▮▮|▮▮▮|▮▮▮|▮▮▮ ░khiên░ |   cao 10
   \--/ | mana ━━━━━━━━━━━━━━━━━━━━━  |   cao 4
        +----------------------------+
          ◆ ◆ ◆ ◇ ◇      hoặc  ▬▬▬▬   cao 7   ← NỘI TẠI
```

| Phần | Cách vẽ *(điểm ảnh trên màn 1080 dọc; điện thoại nhân 1,2)* |
|---|---|
| **Tên** | Chữ trắng viền đen, giữa, phía trên thanh |
| **Ô cấp** | Bát giác xanh đen `#1c2333`, viền vàng `#d9a62e`, chồng lên đầu trái thanh. Số trắng đậm. Viền vàng chạy vòng theo kinh nghiệm nếu chế độ có |
| **Khung** | Rộng 120, viền đen 2, nền `#15181f`. Mình đang điều khiển thì thêm quầng sáng vàng mảnh quanh khung |
| **Máu** | Mình và đồng đội: xanh lá `#5fe03a`. Vạch mảnh mỗi **250 máu**, vạch đậm mỗi **1000**, nhìn vạch là biết trâu hay mỏng. Vừa mất máu: phần mất hiện trắng 0,4 giây rồi rút |
| **Khiên, giáp ảo** | Xám trắng `#d6d9e0`, nối ngay sau phần máu. Tràn khung thì co tỉ lệ cả thanh |
| **Mana** | Xanh dương `#2f8df5`, sát dưới máu, không có vạch, không có số |
| **Hàng nội tại** | Ngay dưới khung, thụt vào bằng mép trái thanh máu. Chỉ hiện khi tướng có thứ cần đếm, **không có thì bỏ hẳn hàng**, không để ô trống |
| **Trạng thái** | Choáng, chậm, câm lặng: biểu tượng nhỏ phía trên tên, tối đa 3 |

**Sáu kiểu hàng nội tại.** Mỗi tướng chọn **một** kiểu, nhiều nhất hai *(kiểu 5 và 6 được ghép với kiểu khác)*.
| Kiểu | Dùng cho | Hình |
|---|---|---|
| **1. Hạt** | Tầng tối đa **10** trở xuống | Hạt thoi, sáng màu chủ khi có, rỗng khi chưa. Đủ hạt thì cả hàng nhấp nháy |
| **2. Thanh** | Thứ tính phần trăm hoặc tới 100 | Thanh mảnh màu chủ. Đầy thì sáng rực |
| **3. Số** | Tích không trần, hoặc trần trên 10 | Biểu tượng nhỏ kèm số. Mỗi lần tăng số nảy lên |
| **4. Đồng hồ** | Nội tại tự hồi theo giây | Chấm tròn, viền chạy vòng; sẵn thì đặc và sáng |
| **5. Dạng** | Đang ở dạng, vũ khí nào | Biểu tượng dạng đang cầm, đổi dạng thì lật như đồng xu |
| **6. Đang bật** | Hiệu ứng có giờ hạn | Thanh cũ đổi màu và rút dần theo thời gian còn lại |

**Tướng đã biết nên dùng kiểu nào**
| Tướng | Hàng nội tại | Thanh mana |
|---|---|---|
| **Arthur** | Đang cầm Excalibur: thanh vàng rút 8 giây *(6)* | Thay bằng **Vương Nộ**, vàng đỏ |
| **Aurelion** | Hạt 10 tầng *(1)* + vũ khí đang cầm *(5)* | Bình thường |
| **Augustus** | Khiên Phép 15 giây *(4)* | Thay bằng **Đức Tin**, vàng nhạt |
| **Belphegor** | Hạt 5 tầng Ì *(1)* + mặt Đen hoặc Trắng *(5)* | Bình thường |
| **Cassia** | Lúc S4: thanh máu đổi thành Máu Xám | Thay bằng **Bể Máu**, đỏ sẫm |
| **Cresia** | Hạt 8 ấn tới Nguyệt Luân *(1)* + Cung hoặc Đao *(5)* | Bình thường |
| **Euclid** | Khối vũ khí đang giữ *(5)*, rút 6 giây *(6)* | Bình thường |
| **Grimm** | Biểu tượng mặt nạ: sáng khi **Đột Kích** dùng được *(4)* | Bình thường |
| **Kestrel Dune** | Hạt 5 tầng Tập Trung *(1)*; Mắt Săn thì thành thanh rút 5 giây *(6)* | Bình thường |
| **Lazarus** | Số Vong Linh *(3)* | Bình thường |
| **Livor** | Bỏ hàng này; Ăn Mòn là dấu trên người địch | **Không có**: khung chỉ còn máu |
| **Lucy** | Né 10 giây *(4)* | Bình thường |
| **Pactum** | Số Vật Sở Hữu *(3)* + mặt đồng xu *(5)* | Bình thường |
| **Roxie** | Hạt 10 bánh răng *(1)* + số Hợp Kim *(3, ngoại lệ được ghép)* | **Không có**: khung chỉ còn máu |
| **Số 7** | Kéo hoặc Ma Đao *(5)* + số mảnh trên sàn *(3, ngoại lệ được ghép)* | Thay bằng **Giải Phóng**, bạc; đủ 100% thì chớp |
| **Yamada** | Đang có Dấu trên ai đó: thanh đỏ rút 6 giây *(6)* | Bình thường |
| **Zafir** | Số Nanh *(3)* | Bình thường |

**Tướng khác:** đọc nội tại trong hồ sơ rồi chọn theo cột "Dùng cho". Có thanh riêng **thay cho mana** thì vẽ vào chỗ mana. Thanh riêng **không** thay mana thì xuống hàng nội tại. Chỉ cộng chỉ số ngầm, không có gì để đếm thì không vẽ.

**Ai thấy gì**
| | Mình | Đồng đội | Địch |
|---|---|---|---|
| Tên, ô cấp | ✅ | ✅ | ✅ *(viền ô cấp màu đỏ)* |
| Máu, mana, khiên | ✅ | ✅ | ✅ khi thấy; khuất thì chỉ còn ảnh đại diện |
| Hàng nội tại | ✅ | ✅ | Như trên |

Địch dùng cùng một khung, máu màu đỏ `#e0201b`. **Khuất tầm nhìn:** cả khung biến mất, chỉ còn **ảnh đại diện** tròn 44 điểm ảnh, viền đỏ, nằm ở chỗ thấy lần cuối và trên bản đồ nhỏ, mờ dần trong 6 giây. Không vẽ thanh mờ hay thanh xám. Luật đầy đủ: `BAN_DO_MOI.md` mục 3.

**Bài thử:** chụp màn hình điện thoại 6 inch, hai tướng đứng cạnh nhau: đọc được cấp, đếm được hạt, hai thanh không đè nhau *(cách dưới 1,5 đv thì tự đẩy lên xuống)*. Kestrel bắn trúng 5 lần: đủ 5 hạt rồi đổi sang thanh rút. Livor, Roxie, Ryoma không có vạch xanh dương.

## 9. Kiểm tra trước khi nhận một tướng
- [ ] Thu nhỏ còn 100 điểm ảnh, tô đen: vẫn nhận ra ai.
- [ ] Đứng trên cả 7 sàn không bị chìm màu.
- [ ] Đứng cạnh tướng cùng vai trò không bị nhầm.
- [ ] Vũ khí không xuyên người lúc đứng, chạy, đánh.
- [ ] Chân không trượt khi chạy đúng tốc độ của tướng.
- [ ] Tắt hiệu ứng: người khác xem vẫn phân biệt được S1, S2, S3, S4.
- [ ] Vệt chiêu khớp với tầm ghi trong bảng chiêu.
- [ ] Bay lùi và đập tường đúng hướng, không lún vào tường.
- [ ] Chạy đủ mượt trên điện thoại tầm trung.

## 10. Thứ tự làm
| Mốc | Nội dung | Dừng lại xem |
|---|---|---|
| **1** | Valerius đứng yên trên một ô Đấu Trường Đá, đủ viền mực và 2 tông | Phong cách đã đúng ý chưa? |
| **2** | Valerius chạy, đánh thường, S3 húc vào tường | Đòn có nặng tay không? |
| **3** | Elara chạy, bắn, S2 kéo căng dây | Hai tướng đặt cạnh nhau có hợp không? |
| **4** | Đủ 4 chiêu và chiêu phụ của cả hai, đánh trọn một hiệp | Nhìn có rối không? Điện thoại có mượt không? |
| **5** | 4 tướng còn lại của đợt 1, thêm Đảo Thiên Không | Mỗi tướng mất bao lâu để tính cho cả 64 |

**Không làm sang tướng thứ ba khi mốc 4 chưa ưng.** Sửa phong cách ở 2 tướng thì nhẹ, ở 64 tướng thì phải làm lại hết.
