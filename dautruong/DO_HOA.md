# AUTO BATTLE — HƯỚNG DẪN ĐỒ HỌA

> Tài liệu cho người làm hình, **không có code**. Đã chốt: **web trước, nhân vật 3D tô kiểu truyện tranh, hiệu ứng chiêu 2D, chạy bằng Three.js**.
> Tạo hình từng tướng: `TAO_HINH_VALERIUS_ELARA.md`. Diễn biến từng chiêu: bảng Hoạt ảnh trong `6_TUONG_MAU.md` và `DOT_2.md` … `DOT_10.md`.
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
| **Màu bề mặt** | Màu phẳng, chỉ thêm vài nét cọ vẽ tay ở nếp áo và vết xước. Không vẽ sẵn bóng đổ |
| **Ánh sáng** | 2 tông sáng và tối, ranh giới gọn. Vùng tối ngả tím xanh, **không** ngả đen |
| **Viền ngoài** | Mực xanh đen `#14121f`, dày khoảng 2–3 điểm ảnh, đều nhau ở mọi tướng |
| **Nét trong** | Vẽ thẳng lên bề mặt ở mắt, khe giáp, nếp áo lớn |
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
| Bước | Việc | Công cụ | Xong khi |
|---|---|---|---|
| **1. Dáng đen** | Vẽ 3–6 dáng chỉ bằng bóng đen | AI ảnh hoặc Krita | Thu nhỏ 100 điểm ảnh vẫn nhận ra |
| **2. Ảnh tạo hình** | Một ảnh chính diện, dáng chữ A, nền trơn; thêm ảnh bên và sau | AI ảnh, sửa bằng Krita | Ba góc khớp nhau về đồ và màu |
| **3. Mẫu 3D** | Đưa ảnh vào, lấy mẫu **không cầm vũ khí** | Meshy hoặc Tripo; VRoid Studio cho tướng kiểu anime | Không thủng, tay chân tách rời thân |
| **4. Vũ khí** | Làm mẫu riêng: kiếm, khiên, cung | Meshy, Tripo hoặc Blender | Tay cầm nằm đúng gốc mẫu |
| **5. Dọn mẫu** | Giảm lưới, sửa mặt và tay, gom bề mặt, tô lại màu phẳng | Blender | Đạt mức ở mục 5 |
| **6. Gắn xương** | Xương người chuẩn | Mixamo, chỉnh thêm trong Blender | Giơ tay, ngồi, xoay hông không rách |
| **7. Động tác chung** | Lấy bộ ở mục 6 | Mixamo | Chân không trượt sàn |
| **8. Động tác chiêu** | Làm riêng theo bảng Hoạt ảnh | Blender | Tắt hiệu ứng vẫn đoán được là chiêu nào |
| **9. Xuất** | Một file `.glb` cho người, một file cho mỗi vũ khí | Blender | Mở được, đúng hướng, đúng cỡ |
| **10. Kiểm tra** | Xem trong sân thật, cỡ thật | Game | Đạt mục 9 |

**Lưu ý:** mẫu do AI tạo hiếm khi dùng được ngay; bàn tay, mặt và chỗ áo dính vào chân thường phải sửa ở bước 5. Đọc điều khoản từng công cụ trước khi bán game, và lưu lại ảnh gốc cùng ngày tạo.

## 5. Mức kỹ thuật cho file
| Thứ | Mục tiêu |
|---|---|
| Lưới tướng | 8.000–15.000 tam giác, gồm vũ khí |
| Lưới bản Võ Đài | Khoảng một nửa, vì có tới 8 tướng cùng sân |
| Ảnh bề mặt | 1 tấm 1024 × 1024 cho người, 512 × 512 cho vũ khí |
| Xương | Tối đa 60, gồm cả áo choàng và tóc |
| Dung lượng một tướng | Dưới 3 MB sau khi nén, đã có động tác riêng |
| Hướng | Gốc ở giữa hai bàn chân, mặt nhìn về phía trước theo trục Z dương |
| Tốc độ | 60 hình/giây trên máy tính, ít nhất 30 trên điện thoại tầm trung |

**Điểm gắn trên xương:** `tay_phai`, `tay_trai`, `lung`, `nguc`, `dau`, `chan`. Vũ khí và hiệu ứng bám vào đây.
**Đặt tên:** `valerius.glb`, `valerius_kiem.glb`, `valerius_khien.glb`. Động tác: `dung`, `chay`, `danh_1`, `danh_2`, `s1`, `s2`, `s3`, `s4`, `phu`, `trung_don`, `bay_lui`, `choang`, `hat_tung`, `guc`, `thang`.
**Mỗi động tác đánh có 3 mốc:** `tung`, `trung`, `thu`. Game dựa vào mốc `trung` để tính sát thương, nên hình và đòn luôn khớp.

## 6. Bộ động tác
| Loại | Động tác | Nguồn | Từ khóa tìm trên Mixamo |
|---|---|---|---|
| **Dùng chung** | Trúng đòn, bay lùi, choáng, hất tung, gục | Mixamo | hit reaction, knocked back, dizzy, falling, death |
| **Chung theo vũ khí** | Đứng, chạy, đánh thường 1 và 2 | Mixamo, chỉnh lại | sword and shield, longbow, great sword, rifle, casting |
| **Riêng từng tướng** | S1–S4, chiêu phụ, dáng thắng | Blender | — |

**Biến động tác thường thành động tác truyện tranh:**
- Giữ dáng lấy đà lâu, vung thật nhanh, rồi giữ dáng cuối.
- Lấy đà phải thấy từ bóng đen: vũ khí tách khỏi người.
- Khi vung, kéo dài vũ khí hoặc cánh tay 10–20% trong 1–2 hình.
- Khựng hình: cả hai tướng dừng, hiệu ứng vẫn chạy.
- Tướng nặng chuyển trọng tâm trước khi đánh; tướng nhẹ thì bật ngay.
- Áo choàng, tóc, khăn không làm tay từng khung; cho game tự đung đưa theo chuyển động.

**Tướng không dùng được xương người:** T-Zero, Oktava, Galo dạng thú, quạ của Raven, tàu của Rannata, sơn dương của July và cả 6 phù thủy. Nhóm này làm sau, mỗi thứ một bộ xương riêng.

## 7. Hiệu ứng chiêu
Vẽ bằng nét cọ 2D trong Krita, đặt vào cảnh 3D. Mỗi chiêu ghép từ 5 lớp:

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
- Thanh máu có vạch chia, khiên màu trắng nối sau máu.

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
| **5** | 4 tướng còn lại của đợt 1, thêm Đảo Thiên Không | Mỗi tướng mất bao lâu để tính cho cả 57 |

**Không làm sang tướng thứ ba khi mốc 4 chưa ưng.** Sửa phong cách ở 2 tướng thì nhẹ, ở 57 tướng thì phải làm lại hết.
