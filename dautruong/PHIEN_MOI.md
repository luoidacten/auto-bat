# PHIÊN MỚI — ĐỌC FILE NÀY TRƯỚC

> Dành cho AI **thiết kế**. Chỉ đọc file này là đủ để bắt đầu. **Đừng mở file tướng cũ** (`6_TUONG_MAU.md`, `DOT_2` … `DOT_14`, `THAY_DOI_*`) trừ khi người dùng nhắc đúng tướng đó.

## 1. Cách làm việc
- Trả lời **tiếng Việt**, ngắn. Chỉ **thiết kế, viết tài liệu, không viết code**. Một AI khác đọc tài liệu rồi code và vẽ.
- AI kia không biết các bản trước: tài liệu không viết "như cũ", "bản cũ", mà ghi đủ và rõ.
- Ít file: các tướng mới cùng đợt viết chung **một file** (chỉ số, chiêu, luật chạy, nhánh, hoạt ảnh, ngoại hình, AI chơi, bài thử).
- Giữ đúng mô tả của người dùng. Phần tự thêm và chỗ đoán nghĩa thì nói rõ trong chat.
- Người dùng gõ nhanh, hay sai dấu: đoán theo ngữ cảnh, hỏi lại chỗ đổi nghĩa.
- Làm xong: commit, push nhánh `claude/esports-manager-moba-game-q1u4nf`, gửi file đã đổi. Không tạo PR, không force-push, không tự thêm agent phụ.

## 2. Game trong vài dòng
Auto-battler 1v1 có chỉ số kiểu MOBA, thêm Võ Đài 2v2 (4 đội) và chế độ tự điều khiển. Web, 3D tô kiểu truyện tranh bằng Three.js, hiệu ứng chiêu 2D.
- Mỗi tướng: nội tại, S1–S3 (5 cấp), S4 (3 cấp, mở ở cấp 6), chiêu phụ P nếu có, 1 phép bổ trợ, 1 trang bị kích hoạt. Nhánh ở cấp 3/6/9/12, mỗi mốc 3 cột, mỗi cột một lối chơi.
- 1 đv = bề ngang một tướng. Sát thương nhận = 100/(100 + giáp hoặc kháng phép). Hiệp 50–85s trên sân mới. Có sương mù, địch khuất thì mất thanh máu, chỉ còn ảnh đại diện ở chỗ thấy cuối; 15 sân và vật thể: `BAN_DO_MOI.md`; máy chơi: `AI_SUONG_MU.md`; tính cách từng tướng: `PHAN_UNG_TUONG.md`.
- Chỉ **chiêu** mới đẩy, quãng đẩy cố định. **Rớt vực là chết**, không gì cứu.
- Tướng dùng mana tự hồi 1% mana tối đa mỗi giây.

## 3. Khung số khi tạo tướng
| Ô | Khoảng |
|---|---|
| S1 | 50–70 → 130–210, +50–80% |
| S2 | 70–100 → 200–280, +50–100% |
| S3 | 0–70 → 0–210 |
| S4 chắc trúng / phải ngắm / rất khó trúng | 350/525/700 +115% · 450/675/900 +140–155% · 600/900/1200 +165–220% |
| S4 cứu mạng / cường hóa | 30–45% máu tối đa · kéo dài 6–10s |
| Choáng | Thường 0.5–0.8s, tối đa 1.2s; chiêu cuối tối đa 1.8s; cả chuỗi tối đa 2.5s |
| Đẩy | Thường tối đa 3.5 đv; chiêu cuối 4.5 đv, phải báo trước 0.8s |
| Trần | Một S4 lấy tối đa 65% máu tối đa. Mỗi tướng tối đa một thanh riêng |

S4 phải thể hiện chất tướng và tạo cảm giác lật kèo: càng khó trúng, càng đánh đổi thì càng mạnh.
Đủ quy tắc: `HUONG_DAN_TAO_TUONG.md`. Khung chỉ số theo vai trò, trang bị: `VAI_TRO_VA_TRANG_BI.md` mục 1 và 4. **Chỉ mở đúng mục cần.**

## 4. Đang làm: đợt 18 (`DOT_18.md`)
Dùng `DOT_18.md` làm **mẫu trình bày**, tướng mới viết tiếp vào đó. **Làm lại tướng cũ thì viết vào `LAM_LAI.md`** *(người dùng yêu cầu)*: chuyển hẳn tướng đó sang, file cũ chỉ để một dòng chỉ đường, và **không gửi lại file cũ** cho người dùng.

| Tướng | Trạng thái |
|---|---|
| **Antony** | Xong. S1 giáo gấp đôi không trần, tốn mana; S2 mọi vùng vàng trồi giáo và thu giáo dưới đất về, gây sát thương, hồi mana; P trói; S4 hút giáo và vũng vàng |
| **Augustus** | Xong. Paladin, Đức Tin, mọi chiêu tính theo giáp cộng kháng phép |
| **Livor (Leviathan)** — Đại Tội Đố Kỵ | Xong. Không mana, mất 3% máu mỗi giây, hồi 100% sát thương gây ra; tầng Ăn Mòn; S2 cướp thứ địch hơn mình; S4 hóa rắn |
| **Yamada** — Lưỡi Gươm Báo Thù | Xong. Bộ chiêu do người dùng viết, đã thêm số, luật, nhánh; S3 Vùng Cấm Kiếm |
| **Pactum (Mammon)** — Đại Tội Lòng Tham | Xong. **SP DPS**. Vật Sở Hữu tích vô hạn, chết không mất *(người dùng chốt)*; chia Vận May cho đồng đội để họ gây Chí Mạng Kép; Chí Mạng Kép, Đồng Xu Mammon, cho vay siết nợ |
| **Euclid** — Kẻ Bẻ Gãy Không Gian *(bí danh cũ: Người Gác Đền)* | Xong. Vùng chia ô, chiêu hai mặt trong và ngoài vùng, khối vũ khí, S4 giam |
| **Cresia** — Vũ Công | Xong. Nhật Cung và Nguyệt Song Đao; dạng này gắn ấn, đổi dạng bằng S3 thì gặt; S2 phá 2 ấn thì được dùng lại; Nguyệt Luân là nội tại; Nhật Thực; S4 hai nửa, ấn vô hạn |
| **Kestrel Dune** — Cung Thủ Diều Hâu | Xong. Đủ 5 lần bắn thì đánh thường thành sát thương chuẩn; S1 đổi kiểu bắn; S4 do AI thiết kế |
| **Zafir** — Thợ Săn Quỷ Quyệt | Xong. Tên do AI đặt, chưa duyệt. Tàng hình, Nanh vĩnh viễn, S4 kết liễu |
| **Lazarus** — Trỗi Dậy *(`DOT_17.md`)* | Xong. Tên do AI đặt, chưa duyệt. Vong Linh đổi dạng chiêu, S4 gọi xác địch, bạn đứng dậy; vùng đất chưa chốt |
| **Arthur** — Vị Vua Được Chọn *(`DOT_17.md`)* | Xong. Hoàng đế Đế Quốc Lorrane, đấu sĩ cận chiến trụ tốt. Thanh Vương Nộ đầy thì rút Excalibur 8s. **Người dùng không muốn** kiếm cắm đá hay vật đặt trên sân |
| **Belphegor** — Đại Tội Lười Biếng *(`DOT_17.md`)* | Xong. Đảo Đen Trắng; nội tại và tên S4 do AI làm |
| **Số 7** *(`DOT_18.md`)* | Xong. Nấu từ bộ thẻ game cũ của người dùng: Kéo và Ma Đao Ngàn Lưỡi. Cảm hứng A Thất, không vẽ giống |
| **Lucy** *(`DOT_18.md`)* | Xong. Con Elara, chị Aria. Né, nhún, ẩn nấp, S4 ghi sát thương |
| **Grimm** — Đồ Tể UKI *(`DOT_18.md`)* | Xong. Bộ chiêu **do người dùng viết** *(bản Nỗi Sợ của AI đã bỏ)*: Tử Thần Máu, áo choàng máu, sát thương phép. Tên do AI đặt |
| **Elara, Roxie, Valerius, Ryoma, Boran, Cassia** | Đã làm lại theo ý người dùng, trong `LAM_LAI.md` |
| **Aurelion** *(file riêng `DOT_15.md`)* | Xong. Đại Tội Kiêu Ngạo, sáu vũ khí, Vương Quốc Hoàng Kim |

**Không còn bí danh nào chờ mô tả.** *(Augustus được đoán là Thánh Hiệp Sĩ, chưa xác nhận.)* Không tự thiết kế khi chưa có mô tả.

**Chưa được xác nhận:**
1. Tên S1 của Antony: "Hòa Kim" đang hiểu là **Hoàng Kim**.
2. S3 của Antony: cứ 10 giáo trúng thì hồi **ngay lập tức**.
3. Giáp "vĩnh viễn" của Augustus: giữ tới **hết trận**.
4. Tên **Livor** và **Euclid** do AI đặt, người dùng chưa duyệt.
5. Yamada: phần **Trả Đủ** (để Dấu có ích ở Solo) và vai trò Đấu Sĩ VL là tự thêm.
6. Boran S4 "miễn thương" đang hiểu là **giảm 30/40/50% sát thương**, không phải miễn hoàn toàn. Cassia hết Máu Xám mà không có máu thật thì chết. Roxie: mốc 35, 40 cần nhánh cấp 12.
7. Bản đồ mới: vùng đất của Gvant, Latter, Đồi Gió, Con Tàu Lucas và Lucas là ai chưa chốt; nhịp nguy hiểm, Hành Quân là AI tự thêm. Người dùng **không muốn** Tiếng động và Tiếng Vang.
8. Mọi con số chưa đấu thử. Nên thử trước: mana hồi khi thu giáo, mức mất máu 3% của Livor, tốc độ tích Vật Sở Hữu của Pactum.

**Luật Đại Tội (người dùng yêu cầu):** tướng Đại Tội nào cũng phải có nội tại tên **Đại Tội: [tên tội]**, kèm Dấu Đại Tội trên người.

## 5. Tránh trùng
Vùng đất và phe của từng tướng: `THE_GIOI.md`. Chuyện gia đình Percy, Elara, Lucy, Aria: `CHUYEN_GIA_DINH_ELARA.md`. Thêm tướng thì thêm vào đó.
**81 tướng đã có tên:** xem `DANH_SACH_TUONG.md`. Cơ chế đã có người giữ: `HUONG_DAN_TAO_TUONG.md` mục 6.1.
Tên dễ lẫn: Aurelion, Aurelia, Aurum, Augustus; Cresia, Cassia. Đại Tội đã có: Phàm Ăn (Gorm), Kiêu Ngạo (Aurelion), Đố Kỵ (Livor), Lòng Tham (Pactum), Lười Biếng (Belphegor).

## 6. Thêm một tướng thì cập nhật
`DOT_18.md` · `THE_GIOI.md` · `DANH_SACH_TUONG.md` · `VAI_TRO_VA_TRANG_BI.md` mục 3 (và bảng Đòn Phép nếu là tướng phép) · `HUONG_DAN_TAO_TUONG.md` mục 6.1 · `PHAN_UNG_TUONG.md` mục 5 · `AI_CHIEN_DAU.md` nếu có cơ chế lạ · số tổng tướng trong `THIET_KE_TONG.md` · lời nhắn ở đầu `BAN_GIAO.md` · mục 4 của file này.
Kiểm bảng lệch cột (không in gì là đạt):
`awk -F'|' 'FNR==1{p=0}/^\|/{if(p&&NF!=p)print FILENAME,FNR;p=NF;next}{p=0}' *.md`
