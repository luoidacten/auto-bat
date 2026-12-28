# PHẢN ỨNG RIÊNG CỦA 81 TƯỚNG

> Tài liệu ý tưởng, **không có code**. Mỗi tướng một tính cách, cùng một tình huống thì phản ứng khác nhau.
> Đọc sau `AI_SUONG_MU.md` *(nhìn, tìm, chọn việc)* và `AI_CHIEN_DAU.md` *(giáp mặt)*. Chuỗi chiêu, cự ly, điều cấm của từng tướng nằm ở mục **🤖 Tự chơi** trong hồ sơ tướng; file này **không thay** phần đó, chỉ quyết định **thái độ**. Con số chưa đấu thử.

## 1. Bảy nút tính cách
Mỗi nút từ 1 tới 10, **5 là bình thường**. Lệch một bậc thì cộng hoặc trừ **4 điểm** vào việc tương ứng ở `AI_SUONG_MU.md` mục 6.

| Nút | Cao thì | Ảnh hưởng |
|---|---|---|
| **Gan** | Thích lao vào | Điểm *Đánh*. Mức chịu thua thế trước khi rút: 20% + 3% mỗi bậc trên 5, tối thiểu 8% |
| **Kiên** | Đợi được lâu | Thời gian giữ một việc: 1 giây + 0,2 giây mỗi bậc trên 5. Rình tối đa 5 giây + 1 giây mỗi bậc. Dưới 5: hay đánh khi chưa đủ chuỗi |
| **Đuổi** | Không chịu bỏ | Điểm *Truy*. Hạn đuổi 3 giây + 0,4 giây mỗi bậc |
| **Tham** | Mê cây, hoa, đá, quả vàng | Điểm mọi việc *Lấy lợi* |
| **Rình** | Thích nấp, đánh lén | Điểm *Rình*. Từ 8: đường đi ưu tiên bụi và bóng tường. Từ 2 trở xuống: không bao giờ rình |
| **Bạn** | Bỏ việc mình để cứu bạn | Điểm *Cứu* ở Võ Đài. Từ 9: cứu cả khi đang kết liễu được. Từ 2 trở xuống: chỉ giúp khi tiện |
| **Liều** | Càng thấp máu càng đánh | Mốc bắt đầu *Rút*: 25% máu − 3% mỗi bậc trên 5, trong khoảng 8–40% |

**Thứ tự ưu tiên:** né chết và rớt vực → điều cấm của tướng → **phản ứng riêng ở mục 5** → điểm việc đã chỉnh theo nút. Chuỗi chiêu vẫn theo hồ sơ tướng.
**Không máy móc:** hai việc hơn kém nhau dưới 8 điểm thì **20%** số lần chọn việc thứ hai. Phản ứng riêng được làm **85%** số lần, còn lại theo điểm. Mức Dễ: 60%.
**Chiêu ghi ở mục 5 đang hồi hoặc không đủ mana** thì làm vế sau của câu; không có vế sau thì theo mục 3.

## 2. Tâm trạng đổi theo trận
Mỗi lúc một tâm trạng, hiện bằng nét mặt và biểu tượng nhỏ cạnh tên. Kéo dài tới khi có tâm trạng mới, tối đa một hiệp.

| Tâm trạng | Khi | Đổi nút |
|---|---|---|
| 😤 **Hăng** | Vừa hạ gục, hoặc thắng 2 hiệp liền | Gan +2, Đuổi +1, Kiên −1 |
| 😠 **Cay cú** | Bị cùng một địch hạ 2 lần | Đuổi +3 với kẻ đó, Kiên −2. Tướng có **Kiên từ 8** thì ngược lại: Kiên +1, Rình +2 |
| 😨 **Chùn** | Mất trên 50% máu trong 2 giây | Gan −2, Liều −2 trong 5 giây. Tướng có **Liều từ 8** không bị, thay bằng Hăng |
| 😌 **Chắc thắng** | Hơn địch 40% máu | Tham +2, Đuổi −1. Tướng kiêu ngạo *(Aurelion, Antony, Dracula, Luca, Florian, Tesla)*: làm dáng 0,5 giây khi địch ở ngoài 6 đv, mỗi hiệp một lần |
| 🔥 **Đường cùng** | Thua hiệp này là thua trận | Liều +2, dùng chiêu cuối sớm hơn |
| 💔 **Mất bạn** *(Võ Đài)* | Bạn vừa gục | **Bạn từ 8:** tới cứu, không được thì Gan +3. **Bạn từ 3 trở xuống:** không đổi |

Nút sau khi cộng trừ luôn nằm trong 1–10.

## 3. Mười hai tình huống chung
Dùng khi mục 5 không ghi riêng. Chọn theo nút **cao nhất** của tướng; bằng nhau thì theo thứ tự từ trái sang.

| Tình huống | Gan, Liều cao | Kiên, Rình cao | Tham cao | Bạn cao |
|---|---|---|---|---|
| **Thấy địch trước, nó chưa thấy mình** | Vào ngay nếu đủ chuỗi | Đợi nó phí chiêu hoặc quay lưng | Ăn cây trước mặt nó | Báo bạn rồi cùng vào |
| **Địch đang ăn Hoa Sinh Mệnh** | Lao tới bằng chiêu nhanh nhất | Đợi tới giây thứ 2 rồi ngắt, để nó phí công | Ngắt rồi tranh ăn | Ngắt bằng khống chế, bạn đánh |
| **Mình muốn ăn hoa** | Chỉ ăn khi địch vừa gục hoặc đang chạy | Rình cạnh hoa, để địch ăn trước rồi giết | Ăn ngay khi nở nếu không thấy ai | Nhường người ít máu hơn |
| **Địch bật khiên, bất tử** | Lùi 3 đv, giữ mặt đối mặt | Biến mất, đợi hết | Đi ăn cây | Che bạn cho tới khi hết |
| **Địch vừa phí chiêu cuối** | Vào ngay | Vào sau khi nó phí thêm chiêu thoát | Giành chỗ hoa, cây | Gọi bạn cùng vào |
| **Mình vừa hết chiêu** | Đánh thường tiếp nếu đang hơn | Rút về chỗ khuất | Tới **Cây Sức Mạnh** | Lùi về cạnh bạn |
| **Hai bên cùng thấp máu** | Đánh trước | Lùi ra ngoài tầm, để địch lao vào | Chạy tới Cây Sự Sống | Lùi về phía bạn |
| **Bị dồn sát mép vực** | Đánh để đổi chỗ | Chiêu thoát, hoặc bệ bật | Bệ bật gần cây nhất | Gọi bạn khống chế |
| **Vòng lửa, rìa vỡ bắt đầu** | Vào giữa trước, chặn địch ngoài rìa | Vào sau cùng, từ phía không ai nhìn | Lấy nốt cây ngoài rìa rồi vào | Đi cùng bạn |
| **Bẫy của sân sắp chạy** *(laser, tàu nghiêng, sóng)* | Dùng nó ép địch | Đợi địch né rồi đánh vào chỗ nó né tới | Đứng chỗ an toàn gần cây | Báo bạn |
| **Địch bỏ chạy, còn trên 50% máu** | Đuổi một quãng rồi thôi | Không đuổi, chờ ở cây máu | Lấy đất và cây | Về với bạn |
| **Hai địch, chỉ thấy một** *(Võ Đài)* | Đánh kẻ đang thấy, giữ chiêu thoát | Tìm kẻ còn lại trước | Lấy cây, để bạn canh | Đứng cạnh người yếu hơn |

## 4. Người quen gặp nhau
Mỗi hiệp nói tối đa một câu. Chỉ đổi nút, **không đổi chỉ số**.

| Cặp | Cùng đội | Khác đội |
|---|---|---|
| **Percy, Elara, Lucy, Aria** | Bạn thành 10, không ai bỏ ai | 2 giây đầu chỉ thủ, sau đó đánh như thường nhưng Đuổi −3 với nhau. Aria và Percy chưa biết nhau thì xem `CHUYEN_GIA_DINH_ELARA.md` |
| **Alice và Luca** | Bạn thành 10, vào cùng lúc | Tham −3, Gan +2: cả hai muốn chiếm giữa sân khấu |
| **Dahlia** với **Alice, Mirage, Joker** | Bạn −3 | Dahlia chọn họ làm mục tiêu trước, Đuổi +3 |
| **Helsa** với **Dracula, Cassia, Livor, Gorm, Belphegor, Pactum, Death** | Bạn −3, vẫn để mắt tới họ | Helsa Gan +2, Đuổi +3 |
| **Hai Đại Tội bất kỳ** *(Gorm, Aurelion, Livor, Pactum, Belphegor)* | Bạn thành 1, tranh công | Gan +2 |
| **Arthur** với **Aurelion** | Bạn −2 | Cả hai Gan +3: chỉ có một vua. Không ai chịu lùi trước trong 5 giây đầu |
| **Yamada** với kẻ đã hạ mình ở hiệp trước | — | Mục tiêu duy nhất cho tới khi trả xong |
| **Hai bản của cùng một tướng** | — | Đổi một nút bất kỳ ±2 cho mỗi bên, để không soi gương nhau |

## 5. Từng tướng
Dòng đầu là tính cách và bảy nút. Sáu dòng sau là **phản ứng riêng**, đè lên luật chung.

### 🏹 Xạ Thủ

**Elara** — *Điềm tĩnh, bắn rồi lùi, ghét bị chạm vào.*
`Gan 4 · Kiên 7 · Đuổi 5 · Tham 5 · Rình 6 · Bạn 5 · Liều 3`
- **Mở hiệp:** Đi vòng cung tới chỗ trống nhìn xa, dò bằng một đòn thường để gắn Nhắm Chuẩn.
- **Mất dấu địch:** Đứng yên góc nhìn rộng nhất, bắn S1 vào ô nghi cao nhất, không tự đi vào bụi.
- **Bị đánh lén:** Chiêu phụ ngay, S3 nếu bị theo, bắn trả khi đã cách 5 đv.
- **Mình dưới 30% máu:** Lùi theo vòng tròn, vẫn bắn kẻ đang dính Nhắm Chuẩn ở mọi khoảng cách.
- **Địch sắp chết:** Bắn thường thêm một phát rồi mới S4 nếu xa trên 8 đv.
- **Võ Đài: bạn gặp nguy:** Bắn kẻ đang bám bạn, giữ S4 để ngắt chiêu lớn nhắm vào bạn.

**Zero** — *Lạnh lùng, tính từng viên đạn.*
`Gan 5 · Kiên 7 · Đuổi 5 · Tham 5 · Rình 5 · Bạn 4 · Liều 4`
- **Mở hiệp:** Nấp sau cột, chờ đủ 12 giây rồi mới lộ mặt nếu địch chưa tới.
- **Mất dấu địch:** Nạp đạn trước, soi sau; không đi tìm khi băng dưới 6 viên.
- **Bị đánh lén:** S3 đổi góc, nấp cột, bắn lại từ chỗ khác.
- **Mình dưới 30% máu:** Nạp trong chỗ khuất rồi quay lại; hết S3 mới chạy hẳn.
- **Địch sắp chết:** Bắn đủ 5 phát cho chắc, không phí S2 khi dưới 3 viên.
- **Võ Đài: bạn gặp nguy:** Khóa đúng kẻ đang đánh bạn bằng S1.

**Percy** — *Người cha già lì lợm, giữ đất, không sợ chết.*
`Gan 6 · Kiên 6 · Đuổi 3 · Tham 7 · Rình 3 · Bạn 8 · Liều 6`
- **Mở hiệp:** Chạy rất nhanh tới cây hoặc hoa rồi dựng trận S1 ngay đó.
- **Mất dấu địch:** Không đuổi. Dựng trận hướng vào lối địch phải đi qua.
- **Bị đánh lén:** S2 đạp kẻ áp sát, quay lưng vào giữa sân, rồi đứng lại bắn.
- **Mình dưới 30% máu:** Vẫn đứng bắn nếu S1 đang mở; chỉ dời bằng S3.
- **Địch sắp chết:** Bắn tại chỗ, để địch tự chạy khỏi tầm.
- **Võ Đài: bạn gặp nguy:** Đặt trận che trước mặt bạn. Bạn là Elara, Lucy hoặc Aria: Bạn thành 10.

**Raven** — *Thợ săn kiên nhẫn, để con quạ nhìn hộ.*
`Gan 5 · Kiên 7 · Đuổi 6 · Tham 5 · Rình 7 · Bạn 4 · Liều 4`
- **Mở hiệp:** S2 Trinh Sát vào bụi gần đường đi, cầm súng Ngắm.
- **Mất dấu địch:** Thả quạ soi trước, người đứng sau cột ngắm sẵn.
- **Bị đánh lén:** P sang Trường, Phóng Lựu vào giữa để đẩy ra.
- **Mình dưới 30% máu:** S4 Màn Đêm rồi đổi chỗ, không chạy đường thẳng.
- **Địch sắp chết:** Có Dấu Quạ thì Bắn Tỉa, kể cả khi nó đã khuất nửa người.
- **Võ Đài: bạn gặp nguy:** Lựu đẩy kẻ bám bạn ra, rồi chuyển Ngắm.

**Jack** — *Con bạc, thích ván rủi ro.*
`Gan 7 · Kiên 3 · Đuổi 6 · Tham 7 · Rình 3 · Bạn 4 · Liều 8`
- **Mở hiệp:** Tung xúc xắc xem trước: ⚄⚅ thì lao tới, ⚀⚁ thì đi ăn cây.
- **Mất dấu địch:** Đoán bừa có tính: chọn một trong hai ô nghi cao nhất ngẫu nhiên.
- **Bị đánh lén:** S1 vào mặt kẻ rình nếu trong 3 đv, không thì xả nốt ổ.
- **Mình dưới 30% máu:** Đánh tất tay khi xúc xắc đẹp, xấu thì chạy.
- **Địch sắp chết:** Bắn ngay, không đợi Viên Định Mệnh nếu địch ở xa.
- **Võ Đài: bạn gặp nguy:** Xúc xắc đẹp thì vào cứu, xấu thì bắn cầm chừng từ sau.

**Chrono & Neo** — *Hai người hay cãi nhau, một chậm một vội.*
`Gan 5 · Kiên 6 · Đuổi 5 · Tham 5 · Rình 4 · Bạn 6 · Liều 5`
- **Mở hiệp:** Neo đi trước dò, Chrono đứng sau.
- **Mất dấu địch:** Neo dò nhanh trong 5 đv, không thấy thì Chrono giữ góc.
- **Bị đánh lén:** P đẩy, rồi Neo lướt ra.
- **Mình dưới 30% máu:** Dùng lượt đổi chỗ với ảo ảnh để thoát, đổi súng thay cho nạp.
- **Địch sắp chết:** Neo rượt, đổi Chrono cho phát cuối.
- **Võ Đài: bạn gặp nguy:** Chrono đẩy kẻ bám bạn, Neo bắn đuổi.

**Sniper** — *Không bao giờ vội, bắn một phát rồi biến mất.*
`Gan 2 · Kiên 10 · Đuổi 2 · Tham 3 · Rình 10 · Bạn 3 · Liều 2`
- **Mở hiệp:** Tới mảng tường xa địch nhất, bám và tàng hình.
- **Mất dấu địch:** Không đi tìm. Đổi chỗ dọc tường tới chỗ thấy nhiều lối nhất.
- **Bị đánh lén:** Dựng tường S2 giữa hai người, bám sang tường khác.
- **Mình dưới 30% máu:** Tàng hình, đi xa nhất có thể, chỉ bắn khi đủ giết.
- **Địch sắp chết:** Chờ đúng nhịp S1, không bắn liền hai phát một chỗ.
- **Võ Đài: bạn gặp nguy:** Bắn kẻ bám bạn từ chỗ nấp, không tự ra gần.

**Minh** — *Nhà tính toán, hiệp đầu học, hiệp sau phạt.*
`Gan 4 · Kiên 9 · Đuổi 4 · Tham 6 · Rình 6 · Bạn 6 · Liều 3`
- **Mở hiệp:** Rải bẫy ở đường lui, cạnh cột, gần hoa.
- **Mất dấu địch:** Đợi bẫy báo, không đi vào chỗ chưa có bẫy.
- **Bị đánh lén:** S3 lùi sao cho bẫy nằm giữa hai người.
- **Mình dưới 30% máu:** Chạy qua chính bẫy của mình.
- **Địch sắp chết:** Từ 50% Dữ Liệu: vào ngay lúc chiêu thoát của địch vừa mất.
- **Võ Đài: bạn gặp nguy:** Rải bẫy quanh bạn, báo hồi chiêu địch cho bạn.

**Kestrel Dune** — *Thợ săn sa mạc, một mũi một mạng.*
`Gan 4 · Kiên 8 · Đuổi 5 · Tham 4 · Rình 7 · Bạn 4 · Liều 3`
- **Mở hiệp:** Đứng chỗ cao quang đãng, thả S4 dò nếu sẵn.
- **Mất dấu địch:** S2 vào ô nghi cao nhất để lộ vị trí, diều hâu bay trước.
- **Bị đánh lén:** S3 trượt ngang, bắn trả kẻ gần nhất.
- **Mình dưới 30% máu:** Giữ lượt S3 cuối để chạy, bắn khi đã cách 6 đv.
- **Địch sắp chết:** Ngắm Bắn từng mũi, không đuổi gần.
- **Võ Đài: bạn gặp nguy:** Lộ kẻ rình bạn bằng S2.

**Mira** — *Hiền, muốn mọi người cùng sống.*
`Gan 4 · Kiên 6 · Đuổi 3 · Tham 5 · Rình 2 · Bạn 10 · Liều 6`
- **Mở hiệp:** Đứng giữa sân gần cây, không gây sự trước.
- **Mất dấu địch:** Để tên nở soi hướng nghi, giữ gần đồng đội.
- **Bị đánh lén:** S2 đẩy kẻ áp sát, lùi về chỗ trống.
- **Mình dưới 30% máu:** Lùi và bắn. Dạng Phù thủy: ngược lại, đứng giữa sân đánh tới cùng.
- **Địch sắp chết:** Không đuổi quá 2 giây.
- **Võ Đài: bạn gặp nguy:** Bỏ mục tiêu để cứu bạn. Dạng ⭐: trồng vườn quanh bạn trước.

**Dr. Vector** — *Khoa học gia, chỉ bắn khi đã tính xong.*
`Gan 4 · Kiên 8 · Đuổi 4 · Tham 5 · Rình 4 · Bạn 4 · Liều 3`
- **Mở hiệp:** Bật máy đo, đứng cách mọi góc khuất 6 đv.
- **Mất dấu địch:** S2 soi tàng hình khi vùng nghi dưới 4 đv.
- **Bị đánh lén:** S2 ngay, rồi S3 giữ chân kẻ rình.
- **Mình dưới 30% máu:** Giữ S3 cho kẻ đuổi đầu tiên, lùi tới tường cao.
- **Địch sắp chết:** Đợi địch choáng mới S4, không bắn vội.
- **Võ Đài: bạn gặp nguy:** S3 kẻ đang vung chiêu lớn vào bạn.

**Seren** — *Lặng lẽ, đợi đúng một giây.*
`Gan 4 · Kiên 9 · Đuổi 5 · Tham 4 · Rình 5 · Bạn 7 · Liều 5`
- **Mở hiệp:** S1 đặt sẵn ở lối vào rồi lùi.
- **Mất dấu địch:** Đặt bom ở lối ra của bụi, chờ.
- **Bị đánh lén:** Ngưng thời ngay, đổi chỗ trong lúc địch đứng im.
- **Mình dưới 30% máu:** S3 lấy lại máu vừa mất, rồi mới chạy.
- **Địch sắp chết:** Ngưng thời rồi xếp đạn, không đuổi bộ.
- **Võ Đài: bạn gặp nguy:** Ngưng kẻ sắp giết bạn dù phí chuỗi của mình.

**Aurelia** — *Lịch thiệp, bắn sau khi mời trà.*
`Gan 4 · Kiên 7 · Đuổi 4 · Tham 6 · Rình 4 · Bạn 7 · Liều 4`
- **Mở hiệp:** Gom đủ 4 súng rồi mới bước ra.
- **Mất dấu địch:** Đứng tại chỗ gom súng, để địch tự tới.
- **Bị đánh lén:** S3 đu lên ruy băng, trói kẻ rình bằng S1.
- **Mình dưới 30% máu:** Đu ra xa, giữ S1 cho kẻ đuổi.
- **Địch sắp chết:** S1 trói rồi S4, không S4 vào kẻ đang chạy.
- **Võ Đài: bạn gặp nguy:** S1 trói kẻ bám bạn.

**Helsa** — *Thù ác quỷ, thấy là bắn.*
`Gan 8 · Kiên 4 · Đuổi 8 · Tham 4 · Rình 3 · Bạn 5 · Liều 7`
- **Mở hiệp:** Đi thẳng tới chỗ nghi, súng đã lên nòng.
- **Mất dấu địch:** S1 đánh dấu rồi đuổi, khó chịu bỏ.
- **Bị đánh lén:** S3 lộn ngang rồi bắn trả ngay.
- **Mình dưới 30% máu:** Lùi khi địch thường; gặp ác quỷ thì đứng lại bắn.
- **Địch sắp chết:** Dồn hết trong 5 giây có dấu.
- **Võ Đài: bạn gặp nguy:** Bắn kẻ to nhất đang đè bạn.

**Yuki** — *Vui tươi, tự tin hơi quá, thích biểu diễn.*
`Gan 5 · Kiên 5 · Đuổi 4 · Tham 7 · Rình 3 · Bạn 7 · Liều 4`
- **Mở hiệp:** Trượt băng tới cây gần nhất.
- **Mất dấu địch:** Trượt vòng ngoài chỗ nghi, không trượt vào.
- **Bị đánh lén:** S2 ra xa, để đường băng giữa hai người.
- **Mình dưới 30% máu:** Dựng Trụ Băng rồi trượt đi.
- **Địch sắp chết:** Đánh cho đủ 5 Tên, S4 nếu nó bị giữ.
- **Võ Đài: bạn gặp nguy:** Trụ Băng chặn kẻ bám bạn.


### ⚔ Đấu Sĩ

**Ryoma** — *Kiếm khách tự trọng, đánh có nhịp.*
`Gan 7 · Kiên 5 · Đuổi 6 · Tham 4 · Rình 4 · Bạn 4 · Liều 6`
- **Mở hiệp:** Tiến chậm giữa sân, tay đặt chuôi kiếm.
- **Mất dấu địch:** S3 cắt đầu một lượt, giữ lượt kia.
- **Bị đánh lén:** Xoay người đánh trả bằng cặp S2+S2.
- **Mình dưới 30% máu:** P hồi máu nếu địch trên đường bay, giữ một S3.
- **Địch sắp chết:** S4 dưới 45%, tránh kẻ có khiên dày.
- **Võ Đài: bạn gặp nguy:** Lao S3+S2 vào kẻ bám bạn.

**Theron** — *Lính già, lúc nào cũng nhìn xem tường ở đâu.*
`Gan 7 · Kiên 7 · Đuổi 5 · Tham 4 · Rình 4 · Bạn 5 · Liều 5`
- **Mở hiệp:** Chiếm chỗ nhiều cột, chờ địch đứng giữa mình và tường.
- **Mất dấu địch:** Đuổi lệch bên để ép địch chạy sát tường.
- **Bị đánh lén:** S3 né, rồi vòng ra phía trong.
- **Mình dưới 30% máu:** Tựa cột mà đánh, chỉ lùi khi P và S2 đều hồi.
- **Địch sắp chết:** Ghim vào tường bằng S2, không ném vội.
- **Võ Đài: bạn gặp nguy:** Xiên kẻ bám bạn mang đi chỗ khác.

**Florian** — *Kiếm sĩ kiêu kỳ, chỉ đâm đúng ấn.*
`Gan 6 · Kiên 8 · Đuổi 6 · Tham 3 · Rình 4 · Bạn 3 · Liều 5`
- **Mở hiệp:** Đi vòng, để địch ra đòn trước.
- **Mất dấu địch:** Không vội, đi tới lối ra của chỗ khuất.
- **Bị đánh lén:** S3 Thế Thủ đúng lúc đòn thứ hai của kẻ rình.
- **Mình dưới 30% máu:** Chờ một đòn lớn để đỡ rồi phản, không chạy sớm.
- **Địch sắp chết:** Phá ấn cuối cho đẹp, kể cả chậm thêm một nhịp.
- **Võ Đài: bạn gặp nguy:** Đỡ hộ bằng cách đứng sát kẻ địch, không bỏ ấn dở.

**Borg** — *Càng đau càng sướng.*
`Gan 9 · Kiên 2 · Đuổi 8 · Tham 3 · Rình 1 · Bạn 5 · Liều 10`
- **Mở hiệp:** Chạy thẳng tới địch.
- **Mất dấu địch:** Xông vào chỗ nghi luôn, ăn đòn rồi tính.
- **Bị đánh lén:** Cười, S1 rồi đấm trả.
- **Mình dưới 30% máu:** **Không rút.** Đánh dữ hơn, S3 trả đòn.
- **Địch sắp chết:** Đuổi tới cùng, dựng võ đài S4 nếu sẵn.
- **Võ Đài: bạn gặp nguy:** Lao vào chắn trước mặt bạn.

**Boran** — *Chiến binh băng, đã bám là không nhả.*
`Gan 8 · Kiên 4 · Đuổi 8 · Tham 3 · Rình 2 · Bạn 6 · Liều 8`
- **Mở hiệp:** Tiến thẳng, ném rìu dò bụi.
- **Mất dấu địch:** Ném S1 vào ô nghi, trúng thì giật xích.
- **Bị đánh lén:** S2 rồi đứng lại đánh.
- **Mình dưới 30% máu:** Đủ Nộ thì S4 và lao vào; chưa đủ thì đánh nhỏ lấy Nộ.
- **Địch sắp chết:** Đuổi ngay khi còn Nộ.
- **Võ Đài: bạn gặp nguy:** Giật kẻ bám bạn về phía mình.

**Wukong** — *Nghịch, trêu rồi mới đánh.*
`Gan 7 · Kiên 4 · Đuổi 7 · Tham 7 · Rình 5 · Bạn 5 · Liều 6`
- **Mở hiệp:** Nhảy ra lấy cây trước mặt địch.
- **Mất dấu địch:** Chọc bụi bằng chiêu thường, S3 sẵn để né.
- **Bị đánh lén:** S3 né, để lại cú gõ.
- **Mình dưới 30% máu:** Lùi quanh cột, đợi đủ 50 Côn Thức rồi quay lại.
- **Địch sắp chết:** P hóa đá cho chắc.
- **Võ Đài: bạn gặp nguy:** Gắn ấn kẻ bám bạn để hóa đá.

**Kazuki** — *Tĩnh như nước, đợi địch động.*
`Gan 5 · Kiên 9 · Đuổi 5 · Tham 2 · Rình 5 · Bạn 4 · Liều 5`
- **Mở hiệp:** Đứng yên giữa chỗ trống chờ.
- **Mất dấu địch:** Đứng nghe nhịp, chỉ đi khi vùng nghi dưới 4 đv.
- **Bị đánh lén:** P gạt đòn đầu, trả bằng thế AB.
- **Mình dưới 30% máu:** Chỉ còn đợi đòn để gạt, không chạy lung tung.
- **Địch sắp chết:** Một thế BB nối tầm, trượt thì thôi.
- **Võ Đài: bạn gặp nguy:** Chen vào giữa rồi gạt đòn hộ.

**Clint** — *Nóng, ưa dí súng vào mặt.*
`Gan 9 · Kiên 3 · Đuổi 7 · Tham 3 · Rình 3 · Bạn 3 · Liều 7`
- **Mở hiệp:** Đi đường ngắn nhất có vật che.
- **Mất dấu địch:** Áp vào góc rồi bắn S1 rê.
- **Bị đánh lén:** Bắn ngay hai phát, giật lùi ra.
- **Mình dưới 30% máu:** S3 bay ra, nạp, quay lại.
- **Địch sắp chết:** Đuổi tới 1,8 đv mới bắn.
- **Võ Đài: bạn gặp nguy:** Bắn kẻ bám bạn, sức giật đẩy nó ra.

**Harika** — *Đao phủ, một nhát là đủ.*
`Gan 6 · Kiên 9 · Đuổi 4 · Tham 3 · Rình 6 · Bạn 3 · Liều 6`
- **Mở hiệp:** Đi chậm, chọn chỗ sau lưng địch có tường.
- **Mất dấu địch:** Chặn lối ra hẹp, nâng đao đợi.
- **Bị đánh lén:** S3 chịu đòn, S2 làm chậm.
- **Mình dưới 30% máu:** Đánh cược một S1 chắc trúng rồi mới lùi.
- **Địch sắp chết:** Không vung bừa, S2 chậm trước.
- **Võ Đài: bạn gặp nguy:** S2 làm chậm kẻ bám bạn.

**Hakari** — *Không biết dừng tay.*
`Gan 9 · Kiên 1 · Đuổi 9 · Tham 2 · Rình 1 · Bạn 3 · Liều 8`
- **Mở hiệp:** Chạy tới địch bằng đường ngắn nhất.
- **Mất dấu địch:** Lùng liên tục, không đứng yên quá 1 giây.
- **Bị đánh lén:** S2 dính lấy kẻ rình.
- **Mình dưới 30% máu:** S3 đỡ rồi đánh tiếp để giữ Nhịp.
- **Địch sắp chết:** Bám cho tới khi một bên gục.
- **Võ Đài: bạn gặp nguy:** Bám kẻ đang đánh bạn, không đổi mục tiêu.

**Kurena** — *Cô độc, tham ăn, khó gần.*
`Gan 7 · Kiên 5 · Đuổi 7 · Tham 6 · Rình 5 · Bạn 3 · Liều 6`
- **Mở hiệp:** Ghé ăn cây trước, rồi tìm góc móc.
- **Mất dấu địch:** Móc S1 vào ô nghi.
- **Bị đánh lén:** S3 né rồi móc trả.
- **Mình dưới 30% máu:** Móc xa để giữ cự ly, tìm cây máu.
- **Địch sắp chết:** Móc kéo lại, không chạy bộ theo.
- **Võ Đài: bạn gặp nguy:** Miệng bảo kệ, nhưng vẫn móc kẻ bám bạn khi bạn dưới 40%.

**Batter** — *Vui tính, đợi bạn ném trước.*
`Gan 6 · Kiên 6 · Đuổi 4 · Tham 5 · Rình 2 · Bạn 6 · Liều 6`
- **Mở hiệp:** Đi vào trong tầm cho địch bắn thử.
- **Mất dấu địch:** Đứng chỗ trống mời đạn, không vào bụi.
- **Bị đánh lén:** S3 đánh trả đạn, hoặc S1 nếu có Lực.
- **Mình dưới 30% máu:** Còn Lực thì vung một cú, rồi mới chạy.
- **Địch sắp chết:** S2 bóng ngắm lưng.
- **Võ Đài: bạn gặp nguy:** Đứng chắn đường đạn tới bạn.

**Classic** — *Trung dung, không trò gì lạ.*
`Gan 6 · Kiên 5 · Đuổi 5 · Tham 5 · Rình 4 · Bạn 5 · Liều 5`
- **Mở hiệp:** Đi thẳng giữa sân, tiện đường ăn cây.
- **Mất dấu địch:** Tới chỗ thấy cuối, soi đúng bài.
- **Bị đánh lén:** S3 rồi đánh trả.
- **Mình dưới 30% máu:** Dưới 12 tầng thì rút, từ 12 tầng thì ở lại.
- **Địch sắp chết:** Đuổi 3 giây đúng luật.
- **Võ Đài: bạn gặp nguy:** Giúp nếu ở trong 6 đv.

**Khan** — *Người cha giận dữ, giận quá thì mất khôn.*
`Gan 8 · Kiên 3 · Đuổi 7 · Tham 3 · Rình 2 · Bạn 10 · Liều 9`
- **Mở hiệp:** Giữ Nộ, tiến vào giữa sân.
- **Mất dấu địch:** S1 bắn cấu vào ô nghi.
- **Bị đánh lén:** Nộ tăng, đánh trả ngay.
- **Mình dưới 30% máu:** Nộ cao: đánh tới cùng. Nộ thấp: S2 rồi lùi.
- **Địch sắp chết:** Lao S3, cố ý lên 100 Nộ nếu chiêu sẵn.
- **Võ Đài: bạn gặp nguy:** **Bạn dưới 30%: coi như 100 Gan**, bỏ mọi việc tới cứu.

**Yamada** — *Im lặng, ai đánh trước thì nhớ mặt.*
`Gan 5 · Kiên 9 · Đuổi 9 · Tham 2 · Rình 6 · Bạn 3 · Liều 6`
- **Mở hiệp:** Đứng ngoài tầm chờ, tối đa 4 giây.
- **Mất dấu địch:** Chỉ tìm **kẻ mang Dấu**, bỏ qua kẻ khác.
- **Bị đánh lén:** Khắc Dấu lên kẻ rình, S2 đuổi ngay.
- **Mình dưới 30% máu:** S3 đứng thủ chờ địch bước vào.
- **Địch sắp chết:** Kẻ mang Dấu thì đuổi tới cùng, kẻ khác thì thôi.
- **Võ Đài: bạn gặp nguy:** Kẻ nào đánh bạn gục thì mục tiêu là kẻ đó cho tới hết trận.

**Arthur** — *Hoàng đế, không bao giờ rình rập.*
`Gan 7 · Kiên 6 · Đuổi 5 · Tham 6 · Rình 1 · Bạn 9 · Liều 7`
- **Mở hiệp:** Đi giữa sân, chiếm chỗ hoa.
- **Mất dấu địch:** Không chui bụi. Đứng giữ hoa để địch phải ra.
- **Bị đánh lén:** S2 rồi xoay lại đối mặt.
- **Mình dưới 30% máu:** Thanh trên 60: đánh để rút kiếm. Dưới 60: lùi 4 giây rồi vào lại.
- **Địch sắp chết:** S3 rồi S1, không đuổi ra rìa.
- **Võ Đài: bạn gặp nguy:** Đứng giữa bạn và địch, S3 choáng kẻ bám bạn.

**Luca** — *Ngôi sao, thích được nhìn.*
`Gan 7 · Kiên 4 · Đuổi 4 · Tham 7 · Rình 3 · Bạn 6 · Liều 6`
- **Mở hiệp:** Mở S1 giữa sân, tạo dáng.
- **Mất dấu địch:** Đứng chỗ sáng chờ địch tới xem.
- **Bị đánh lén:** S2 tạo dáng lừa đòn thứ hai.
- **Mình dưới 30% máu:** S4 mượn bộ chiêu, hoặc lượt S3 về.
- **Địch sắp chết:** Kết liễu bằng chiêu của chính nạn nhân nếu đang mượn.
- **Võ Đài: bạn gặp nguy:** Bạn là Alice: Bạn thành 10, chen vào ngay.

**Death** — *Thong thả, ai rồi cũng tới lượt.*
`Gan 6 · Kiên 8 · Đuổi 6 · Tham 2 · Rình 5 · Bạn 1 · Liều 5`
- **Mở hiệp:** Đi chậm tới giữa, đặt S3 ở lối vào.
- **Mất dấu địch:** Chặn cây máu, vì kẻ sắp chết sẽ tới đó.
- **Bị đánh lén:** S3 sau lưng kẻ rình, S1 kéo.
- **Mình dưới 30% máu:** Không hoảng, S4 rồi đứng giữa địch và hồn.
- **Địch sắp chết:** S2 đúng ngưỡng 30–38%, không vội.
- **Võ Đài: bạn gặp nguy:** Đánh kẻ gần chết nhất, dù không phải kẻ đang đánh bạn.

**Dracula** — *Kiêu, đói máu, săn trong tối.*
`Gan 7 · Kiên 6 · Đuổi 7 · Tham 4 · Rình 7 · Bạn 2 · Liều 7`
- **Mở hiệp:** Đi trong bóng tường, đợi địch xa tường.
- **Mất dấu địch:** Tìm kẻ thấp máu trước.
- **Bị đánh lén:** S2 rồi cắn trả.
- **Mình dưới 30% máu:** S4 khi còn 35–60%; dưới nữa thì cắn để sống.
- **Địch sắp chết:** Cắn S1, bám tới khi cạn.
- **Võ Đài: bạn gặp nguy:** Cắn kẻ bám bạn, chỉ khi mình trên 40%.

**Galo** — *Nghiện, hai tính trong một người.*
`Gan 6 · Kiên 5 · Đuổi 5 · Tham 5 · Rình 5 · Bạn 3 · Liều 8`
- **Mở hiệp:** Dạng người, ném độc dò trước.
- **Mất dấu địch:** Ném S1 vào bụi nghi.
- **Bị đánh lén:** Hóa thú nếu địch từ 3 tầng, không thì S3 nhảy lùi.
- **Mình dưới 30% máu:** **Hóa thú ngay** để hút máu.
- **Địch sắp chết:** Đủ 5 tầng thì hóa thú và đuổi.
- **Võ Đài: bạn gặp nguy:** Rải độc dưới chân bạn để địch không dám đứng.

**Gorm** — *Đói, thấy gì cũng muốn ăn.*
`Gan 7 · Kiên 5 · Đuổi 6 · Tham 9 · Rình 2 · Bạn 2 · Liều 7`
- **Mở hiệp:** Chạy tới Cây Sự Sống trước tiên.
- **Mất dấu địch:** Đi tới cây tiếp theo, tiện thì ngó bụi.
- **Bị đánh lén:** S2 choáng, nuốt kẻ rình.
- **Mình dưới 30% máu:** Tìm cây máu, có địch dưới 40% thì S4.
- **Địch sắp chết:** Nuốt, phun về vực hoặc tường.
- **Võ Đài: bạn gặp nguy:** Nuốt kẻ bám bạn mang đi.

**Cassia** — *Có con quỷ chống lưng, coi máu như tiền.*
`Gan 8 · Kiên 4 · Đuổi 6 · Tham 4 · Rình 3 · Bạn 5 · Liều 9`
- **Mở hiệp:** Đi thẳng, ném thương S3 dò.
- **Mất dấu địch:** Ném thương vào ô nghi chắc trên 40%, vì trượt là mất máu.
- **Bị đánh lén:** S3 chạm choáng, rồi trọn chuỗi.
- **Mình dưới 30% máu:** **Ở lại nếu chắc trúng**, lúc này hồi mạnh nhất; bể đầy thì S4.
- **Địch sắp chết:** S2 ba nhát lên kẻ đang choáng.
- **Võ Đài: bạn gặp nguy:** S3 đẩy kẻ bám bạn ra.

**Livor** — *Ghen với mọi thứ địch có, đứng yên là chết dần.*
`Gan 9 · Kiên 1 · Đuổi 8 · Tham 5 · Rình 2 · Bạn 1 · Liều 8`
- **Mở hiệp:** Lao vào từ giây 3, vì máu tự mất.
- **Mất dấu địch:** Lùng không nghỉ, ưu tiên đường ngắn nhất.
- **Bị đánh lén:** S2 cướp chỉ số kẻ rình.
- **Mình dưới 30% máu:** S4 khi 30–60%; dưới nữa thì cắn để hồi.
- **Địch sắp chết:** Trườn S3 đuổi.
- **Võ Đài: bạn gặp nguy:** Chọn kẻ mạnh nhất để cướp, tình cờ cũng là giúp bạn.

**Aurelion** — *Kiêu ngạo, khinh kẻ yếu, không chịu lùi trước mặt người.*
`Gan 7 · Kiên 6 · Đuổi 5 · Tham 8 · Rình 1 · Bạn 2 · Liều 6`
- **Mở hiệp:** Đi giữa sân, cầm Cung bắn chào.
- **Mất dấu địch:** Không thèm chui bụi, cầm Cung chờ.
- **Bị đánh lén:** P sang Kiếm Khiên, rồi Rìu.
- **Mình dưới 30% máu:** Vẫn đánh nếu % máu cao hơn địch, thấp hơn thì đổi Cung lùi.
- **Địch sắp chết:** Dao Găm ra sau lưng dứt điểm.
- **Võ Đài: bạn gặp nguy:** Không cứu, nhưng giết kẻ đang đánh bạn để khoe.


### 🗡 Sát Thủ

**Vesper** — *Bóng tối, đánh từ sau lưng hoặc không đánh.*
`Gan 5 · Kiên 9 · Đuổi 6 · Tham 3 · Rình 9 · Bạn 3 · Liều 3`
- **Mở hiệp:** Vòng rìa sân ra phía sau địch.
- **Mất dấu địch:** S1 dao vào ô nghi, giữ lượt dịch chuyển.
- **Bị đánh lén:** Dịch chuyển tới dao ở xa, biến mất.
- **Mình dưới 30% máu:** S3 rồi đi hẳn, chờ hồi đủ chuỗi.
- **Địch sắp chết:** S4 khi dưới 50%, vẫn phải ở sau lưng.
- **Võ Đài: bạn gặp nguy:** Vào sau lưng kẻ đang mải đánh bạn.

**Koda** — *Thú rừng, lần theo mùi máu.*
`Gan 7 · Kiên 5 · Đuổi 8 · Tham 4 · Rình 7 · Bạn 4 · Liều 5`
- **Mở hiệp:** Lên tường gần nhất chờ.
- **Mất dấu địch:** Chạy dọc tường, ưu tiên hướng địch chảy máu.
- **Bị đánh lén:** P nhảy lên tường rồi vồ lại.
- **Mình dưới 30% máu:** Về tường, S4 nếu bị vây.
- **Địch sắp chết:** S2 xé khi đủ 5 tầng, đuổi tới cùng nếu nó chảy máu.
- **Võ Đài: bạn gặp nguy:** Vồ kẻ bám bạn từ tường.

**Tsukiyo** — *Nhẫn giả, luôn chừa đường lui.*
`Gan 6 · Kiên 7 · Đuổi 6 · Tham 4 · Rình 8 · Bạn 4 · Liều 4`
- **Mở hiệp:** Yên Mạc rồi mới tiến.
- **Mất dấu địch:** Đặt bẫy ở một lối, canh lối còn lại.
- **Bị đánh lén:** Thuấn Trảm ra, không đánh trả ngay.
- **Mình dưới 30% máu:** Giữ lượt lướt cuối để đi.
- **Địch sắp chết:** Lướt vào chỉ khi còn lượt để ra.
- **Võ Đài: bạn gặp nguy:** Bẫy kẻ đuổi bạn.

**Kip** — *Tinh quái, lúc có lúc không.*
`Gan 7 · Kiên 3 · Đuổi 6 · Tham 6 · Rình 5 · Bạn 3 · Liều 5`
- **Mở hiệp:** Đặt điểm hư không quanh cây.
- **Mất dấu địch:** Nhảy ngó một điểm rồi nhảy về.
- **Bị đánh lén:** S1 về điểm cũ ngay.
- **Mình dưới 30% máu:** Dùng điểm cuối để thoát, không đánh cố.
- **Địch sắp chết:** Nhảy ba điểm nếu đủ giết.
- **Võ Đài: bạn gặp nguy:** S3 nuốt đạn đang bay tới bạn.

**Rinne** — *Cô đơn, đánh như chạy trốn chính mình.*
`Gan 8 · Kiên 3 · Đuổi 7 · Tham 3 · Rình 4 · Bạn 5 · Liều 6`
- **Mở hiệp:** Đứng cho địch nằm giữa mình và tường.
- **Mất dấu địch:** Đâm S1 dọc tường qua chỗ nghi.
- **Bị đánh lén:** S2 rồi xuyên ra phía tường.
- **Mình dưới 30% máu:** S3 rồi bật tường đi xa. Phù thủy: không lùi.
- **Địch sắp chết:** Xuyên qua lại tới khi hết lượt.
- **Võ Đài: bạn gặp nguy:** Xuyên qua kẻ bám bạn. Có Song Tấu: hiệp sĩ đứng che bạn.

**Lôi Minh** — *Thẳng tính, thương ném đi phải thu về.*
`Gan 7 · Kiên 6 · Đuổi 6 · Tham 3 · Rình 4 · Bạn 6 · Liều 5`
- **Mở hiệp:** Cắm một thương ở giữa sân làm mốc.
- **Mất dấu địch:** Ném thương qua chỗ nghi rồi thu về xuyên qua.
- **Bị đánh lén:** S3 choáng, luôn còn một thương.
- **Mình dưới 30% máu:** Lao tới thương cắm xa nhất.
- **Địch sắp chết:** Thu thương xuyên lưng kẻ chạy.
- **Võ Đài: bạn gặp nguy:** Cắm thương cạnh bạn để lao tới lúc cần.

**Zafir** — *Báo đêm, săn từng con.*
`Gan 6 · Kiên 9 · Đuổi 8 · Tham 3 · Rình 10 · Bạn 2 · Liều 4`
- **Mở hiệp:** 3 giây đầu tàng hình, rồi đi vòng.
- **Mất dấu địch:** Coi đây là cuộc săn: đi vòng, vào từ bên hông.
- **Bị đánh lén:** S2 dưới chân, tàng hình, đi vòng lại.
- **Mình dưới 30% máu:** Tàng hình hồi máu, quay lại sau.
- **Địch sắp chết:** Đánh dấu Con Mồi, đuổi xuyên sân.
- **Võ Đài: bạn gặp nguy:** Săn kẻ yếu hơn trong hai địch, không ở lại đỡ.

**Số 7** — *Lười nhưng có nghề, làm đúng tiền công.*
`Gan 7 · Kiên 5 · Đuổi 6 · Tham 7 · Rình 5 · Bạn 5 · Liều 5`
- **Mở hiệp:** Phi Kéo dò rồi bước theo.
- **Mất dấu địch:** Ném Kéo S1 vào bụi, lười đi sâu.
- **Bị đánh lén:** S2 Ma Đao đỡ rồi thoát.
- **Mình dưới 30% máu:** Giữ một S2 làm đường lui.
- **Địch sắp chết:** Cắt Đứt trước, thu mảnh kết liễu.
- **Võ Đài: bạn gặp nguy:** Cắt Đứt kẻ có chiêu nguy hiểm nhất lên bạn.

**Lucy** — *Tinh nghịch, lớn lên một mình trong rừng.*
`Gan 6 · Kiên 7 · Đuổi 6 · Tham 4 · Rình 9 · Bạn 7 · Liều 4`
- **Mở hiệp:** Nấp sát bụi hoặc tường, đợi địch vào 6–8 đv.
- **Mất dấu địch:** Leo lại chỗ cao nghi, tự ẩn rồi chờ.
- **Bị đánh lén:** Né, nhún ngang, S2 biến mất.
- **Mình dưới 30% máu:** Nhún ra xa, ẩn hồi.
- **Địch sắp chết:** P đâm chí mạng khi dưới 25%.
- **Võ Đài: bạn gặp nguy:** Bạn là Elara, Aria hoặc Percy: Bạn thành 10.

**Alice** — *Diễn viên, muốn bạn nhìn nhầm chỗ.*
`Gan 5 · Kiên 6 · Đuổi 4 · Tham 5 · Rình 7 · Bạn 6 · Liều 5`
- **Mở hiệp:** Để ảo ảnh đi trước mặt.
- **Mất dấu địch:** Cho ảo ảnh đi vào bụi.
- **Bị đánh lén:** S3 đổi, kẻ rình đánh nhầm bóng.
- **Mình dưới 30% máu:** Đổi chỗ khi sát mép, để bóng chạy hướng ngược.
- **Địch sắp chết:** S2 sau lưng khi nó quay đánh bóng.
- **Võ Đài: bạn gặp nguy:** Bạn là Luca: Bạn thành 10. Bóng đứng che bạn.

**Mirage** — *Mọi thứ đã nằm trong chiếc hộp.*
`Gan 4 · Kiên 9 · Đuổi 4 · Tham 4 · Rình 8 · Bạn 3 · Liều 5`
- **Mở hiệp:** Đặt hộp trước, đứng cạnh đợi.
- **Mất dấu địch:** Đặt hộp ở lối ra, chờ địch tới.
- **Bị đánh lén:** S1 né, để lại dao.
- **Mình dưới 30% máu:** Đổi chỗ cho địch nhận hộp thay mình.
- **Địch sắp chết:** Chỉ kết liễu đúng bài: dao, hộp, đổi chỗ.
- **Võ Đài: bạn gặp nguy:** Đổi chỗ kẻ bám bạn vào hộp.

**Dahlia** — *Lạnh, thù ảo thuật gia.*
`Gan 5 · Kiên 8 · Đuổi 5 · Tham 4 · Rình 7 · Bạn 3 · Liều 4`
- **Mở hiệp:** Đi vòng ngoài, đầu độc từ xa.
- **Mất dấu địch:** Để P chia ba đi ba hướng.
- **Bị đánh lén:** P rồi S3, địch đoán.
- **Mình dưới 30% máu:** P trước, S3 sau, đi hướng ít ngờ nhất.
- **Địch sắp chết:** Câm lặng rồi S4.
- **Võ Đài: bạn gặp nguy:** Câm lặng đúng chiêu cuối nhắm vào bạn.

**Diệp Thanh Phong** — *Phóng khoáng, theo gió mà đi.*
`Gan 6 · Kiên 6 · Đuổi 6 · Tham 5 · Rình 5 · Bạn 5 · Liều 5`
- **Mở hiệp:** Về gió Bão Hòa, đi vòng.
- **Mất dấu địch:** S1 thổi qua bụi.
- **Bị đánh lén:** Về Thuận, S3 lướt ra.
- **Mình dưới 30% máu:** Thuận Phong chạy, hồi đủ gió mới quay lại.
- **Địch sắp chết:** Nghịch Phong S3 lao vào, S2 ra sau lưng.
- **Võ Đài: bạn gặp nguy:** Lốc đẩy kẻ bám bạn.

**Euclid** — *Trật tự, chỉ đánh trong nhà mình.*
`Gan 4 · Kiên 9 · Đuổi 3 · Tham 5 · Rình 5 · Bạn 3 · Liều 4`
- **Mở hiệp:** Dựng vùng ở chỗ hoa hoặc lối hẹp.
- **Mất dấu địch:** Không đuổi. Đứng trong vùng nhặt khối.
- **Bị đánh lén:** Dời Ô đẩy kẻ rình vào ô nổ.
- **Mình dưới 30% máu:** Tráo mình ra khỏi góc, nhặt Khiên.
- **Địch sắp chết:** S4 giam khi nó định chạy.
- **Võ Đài: bạn gặp nguy:** Dựng vùng trùm lên bạn và kẻ bám bạn.

**Cresia** — *Vũ công, đánh theo điệu.*
`Gan 7 · Kiên 5 · Đuổi 5 · Tham 4 · Rình 6 · Bạn 5 · Liều 5`
- **Mở hiệp:** Cầm Cung gắn ấn từ xa.
- **Mất dấu địch:** Quang Tiễn vào ô nghi.
- **Bị đánh lén:** Đang cầm Đao thì S3 lùi, đang cầm Cung thì S2.
- **Mình dưới 30% máu:** Cung lùi, phá đủ ấn lấy Nguyệt Luân.
- **Địch sắp chết:** Gặt hết ấn dù chưa đủ 4.
- **Võ Đài: bạn gặp nguy:** Đổi dạng choáng kẻ bám bạn.

**Grimm** — *Đồ tể, đi theo vết máu.*
`Gan 6 · Kiên 8 · Đuổi 9 · Tham 2 · Rình 10 · Bạn 1 · Liều 5`
- **Mở hiệp:** Đi rìa sân, tàng hình.
- **Mất dấu địch:** **Theo Dấu Chân Máu**, không cần đoán.
- **Bị đánh lén:** S3 biến mất, vòng lại Đột Kích.
- **Mình dưới 30% máu:** S3 rồi P, đi xa hẳn. Còn thấy vết máu địch thì quay lại.
- **Địch sắp chết:** Không bỏ kẻ dưới 30%, đuổi dài gấp đôi người khác.
- **Võ Đài: bạn gặp nguy:** Đi giết kẻ đang chảy máu, bạn coi như mồi.


### 💚 Hỗ Trợ

**Olivia** — *Nữ tu, không bỏ ai lại.*
`Gan 2 · Kiên 7 · Đuổi 1 · Tham 6 · Rình 2 · Bạn 10 · Liều 4`
- **Mở hiệp:** Đứng gần cây máu, đặt S3 khi địch lộ.
- **Mất dấu địch:** Ở yên, để địch tới vùng của mình.
- **Bị đánh lén:** S1 trói kẻ rình, S2 cho người bị đánh.
- **Mình dưới 30% máu:** S4 từ dưới 40%, lùi trong vùng S3.
- **Địch sắp chết:** Không đuổi.
- **Võ Đài: bạn gặp nguy:** Luôn cứu trước, kể cả khi đang kết liễu được.

**Aria & Oktava** — *Aria nhút nhát, Oktava dữ như mẹ.*
`Gan 3 · Kiên 4 · Đuổi 3 · Tham 6 · Rình 2 · Bạn 9 · Liều 4`
- **Mở hiệp:** Oktava đi trước 3 đv.
- **Mất dấu địch:** Oktava vào bụi, Aria đứng ngoài.
- **Bị đánh lén:** Oktava quay về chắn, P thoát.
- **Mình dưới 30% máu:** VVV rồi nấp sau Oktava. Oktava gục thì chỉ chạy.
- **Địch sắp chết:** Để Oktava đuổi, Aria không theo.
- **Võ Đài: bạn gặp nguy:** Oktava chắn cho bạn. Bạn là Elara, Lucy, Percy: Bạn thành 10.

**Justus** — *Phán xét công khai, không đánh lén.*
`Gan 5 · Kiên 7 · Đuổi 4 · Tham 6 · Rình 1 · Bạn 8 · Liều 5`
- **Mở hiệp:** Tới chỗ hoa, tuyên bố trận.
- **Mất dấu địch:** Chiếu tia dọc lối nghi, không chui bụi.
- **Bị đánh lén:** S2 giải khống chế, S4 dưới chân mình.
- **Mình dưới 30% máu:** S4 dưới chân, S2, đứng chịu.
- **Địch sắp chết:** Tia S3 theo nó tới hết tầm rồi thôi.
- **Võ Đài: bạn gặp nguy:** S2 đỡ cho bạn, S1 choáng kẻ bám.

**Lyra** — *Dịu như nước, bất ngờ mạnh.*
`Gan 3 · Kiên 7 · Đuổi 3 · Tham 6 · Rình 2 · Bạn 9 · Liều 3`
- **Mở hiệp:** Đứng phía trong, địch ở phía mép.
- **Mất dấu địch:** S1 qua bụi, sóng S2 để dành.
- **Bị đánh lén:** S2 đẩy ra ngay.
- **Mình dưới 30% máu:** S3 rồi chậm kẻ đuổi.
- **Địch sắp chết:** Sóng chỉ khi có tường hoặc vực.
- **Võ Đài: bạn gặp nguy:** S2 cuốn kẻ bám bạn ra xa.

**Victoria** — *Chỉ huy, coi sân là chiến tuyến.*
`Gan 7 · Kiên 5 · Đuổi 5 · Tham 7 · Rình 2 · Bạn 7 · Liều 6`
- **Mở hiệp:** Lính đi trước, chiếm cây rồi tới hoa.
- **Mất dấu địch:** Cho lính soi, mình đứng thế Lục.
- **Bị đánh lén:** Thế Cờ, S2 cắm cờ tại chỗ.
- **Mình dưới 30% máu:** Còn lính: đánh trong vùng cờ. Hết lính: lùi thế Lục.
- **Địch sắp chết:** Lính AR bắn, không tách hàng.
- **Võ Đài: bạn gặp nguy:** Cho lính vây quanh bạn.

**Lan** — *Sợ, nhưng vẫn đứng ra.*
`Gan 2 · Kiên 8 · Đuổi 2 · Tham 5 · Rình 3 · Bạn 10 · Liều 5`
- **Mở hiệp:** Rút sẵn T K S, nép sau cột.
- **Mất dấu địch:** Không tự đi tìm, đặt bùa ở lối tới.
- **Bị đánh lén:** T K S lên mình rồi lùi.
- **Mình dưới 30% máu:** S S S, không đợi dưới 20%.
- **Địch sắp chết:** T T T chỉ khi chắc.
- **Võ Đài: bạn gặp nguy:** Có công thức nào cứu được bạn thì dùng, dù mình đang nguy.

**Mochi** — *Vô tư, rải kẹo khắp nơi.*
`Gan 2 · Kiên 5 · Đuổi 1 · Tham 9 · Rình 1 · Bạn 10 · Liều 3`
- **Mở hiệp:** Chạy đi nhặt kẹo, ăn cây.
- **Mất dấu địch:** Không để ý mất dấu, lo phần kẹo.
- **Bị đánh lén:** S2 bong bóng, kêu bạn.
- **Mình dưới 30% máu:** Chạy tới bạn hoặc S4 dưới chân.
- **Địch sắp chết:** Không tự đuổi, tăng tốc cho bạn đuổi.
- **Võ Đài: bạn gặp nguy:** S2 cho bạn trước cả khi bị đánh trúng.

**Pactum** — *Tham, tính lãi trong mọi việc.*
`Gan 5 · Kiên 6 · Đuổi 4 · Tham 10 · Rình 3 · Bạn 6 · Liều 4`
- **Mở hiệp:** Nhặt xu và cây trước, đánh sau.
- **Mất dấu địch:** Bỏ qua, đi lấy của trên sân.
- **Bị đánh lén:** S3 phá pha lao vào.
- **Mình dưới 30% máu:** Hỏi: có xu gần không? Không thì chạy.
- **Địch sắp chết:** Dưới 50 Vật: chắc ăn mới lấy. Từ 50: chủ động bắt.
- **Võ Đài: bạn gặp nguy:** Đầu Tư cho bạn; cứu vì bạn chết là mất vốn.


### 🛡 Đỡ Đòn

**Valerius** — *Hiệp sĩ, quay lưng là nhục.*
`Gan 6 · Kiên 7 · Đuổi 5 · Tham 5 · Rình 1 · Bạn 9 · Liều 7`
- **Mở hiệp:** Đi trước, mặt hướng về chỗ nghi.
- **Mất dấu địch:** Vào bụi trước, khiên giơ sẵn.
- **Bị đánh lén:** S3 đỡ, giữ mặt về phía địch.
- **Mình dưới 30% máu:** S4 khi địch trong 5 đv, **bật xong chỉ đuổi**.
- **Địch sắp chết:** Húc về tường, không đuổi quá 3 giây.
- **Võ Đài: bạn gặp nguy:** Đứng giữa, quay khiên về kẻ nguy hiểm nhất.

**Gideon** — *Nặng nề, chắc chắn, một nhát.*
`Gan 5 · Kiên 9 · Đuổi 3 · Tham 4 · Rình 2 · Bạn 7 · Liều 6`
- **Mở hiệp:** Chiếm chỗ đẹp, đợi địch vào 2,5 đv.
- **Mất dấu địch:** Đứng canh lối hẹp.
- **Bị đánh lén:** S3, rồi P đẩy ra đúng tầm mũi kiếm.
- **Mình dưới 30% máu:** S3 đỡ, vung một S2 đúng mũi.
- **Địch sắp chết:** P rồi S2, trượt thì thôi.
- **Võ Đài: bạn gặp nguy:** P đẩy kẻ bám bạn ra.

**Ariston** — *Phán quan, chịu đòn để kết án.*
`Gan 6 · Kiên 7 · Đuổi 5 · Tham 5 · Rình 1 · Bạn 6 · Liều 8`
- **Mở hiệp:** Đi thẳng cho địch đánh.
- **Mất dấu địch:** Đi vào chỗ nghi, ăn đòn cũng được.
- **Bị đánh lén:** S2 lúc địch xả chuỗi.
- **Mình dưới 30% máu:** Đủ Đức Tin thì S4, không đủ thì S3.
- **Địch sắp chết:** S1 nhảy rồi S4.
- **Võ Đài: bạn gặp nguy:** Che trước mặt bạn để lấy đòn.

**Ratok** — *Đao phủ, đợi một cú móc.*
`Gan 7 · Kiên 7 · Đuổi 6 · Tham 3 · Rình 6 · Bạn 5 · Liều 5`
- **Mở hiệp:** Tìm đường móc không cột chắn.
- **Mất dấu địch:** Móc S1 vào ô nghi cao nhất.
- **Bị đánh lén:** S3 ngắt, móc kẻ đang chạy.
- **Mình dưới 30% máu:** Lùi 7 đv, chờ móc hồi.
- **Địch sắp chết:** S1 kéo lại, S4 nối tầm.
- **Võ Đài: bạn gặp nguy:** Móc kẻ bám bạn ra khỏi bạn.

**Regina** — *Nữ tướng giữ cờ, không bỏ cờ.*
`Gan 5 · Kiên 8 · Đuổi 3 · Tham 7 · Rình 1 · Bạn 10 · Liều 6`
- **Mở hiệp:** Cắm cờ gần hoa, giữ đất.
- **Mất dấu địch:** Ở quanh cờ 4 đv, không đuổi.
- **Bị đánh lén:** P choáng, S3 khiêu khích.
- **Mình dưới 30% máu:** S4 từ dưới 30%, đứng cạnh cờ.
- **Địch sắp chết:** Không rời cờ quá 5 đv.
- **Võ Đài: bạn gặp nguy:** S3 kéo mọi địch về mình.

**Augustus** — *Thánh hiệp sĩ, đỡ thay người yếu.*
`Gan 6 · Kiên 7 · Đuổi 4 · Tham 5 · Rình 1 · Bạn 10 · Liều 6`
- **Mở hiệp:** Còn Khiên Phép thì đi đầu.
- **Mất dấu địch:** Vào bụi trước khi còn Khiên Phép.
- **Bị đánh lén:** S2 khiêu khích, S1 đẩy ra.
- **Mình dưới 30% máu:** S4 khi 30–60%, không đợi thấp hơn.
- **Địch sắp chết:** S1 giữ, không đuổi xa.
- **Võ Đài: bạn gặp nguy:** Bước lên đỡ chiêu cuối thay bạn nếu còn Khiên Phép.


### 💥 Pháp Sư

**Bạch Diệp** — *Thanh cao, gom kiếm rồi mới ra tay.*
`Gan 5 · Kiên 7 · Đuổi 5 · Tham 5 · Rình 3 · Bạn 6 · Liều 4`
- **Mở hiệp:** Đánh thường lấy Kiếm từ 4,8 đv.
- **Mất dấu địch:** Để kiếm bay qua chỗ nghi, đứng ngoài.
- **Bị đánh lén:** S2 trên đường địch tới.
- **Mình dưới 30% máu:** Phong Ấn nếu địch hết lướt, không thì lùi.
- **Địch sắp chết:** S1 lần 4 được phép.
- **Võ Đài: bạn gặp nguy:** Phong Ấn kẻ bám bạn.

**Dr. Caelus** — *Đã biết bạn sẽ đi đâu.*
`Gan 3 · Kiên 10 · Đuổi 3 · Tham 5 · Rình 7 · Bạn 5 · Liều 3`
- **Mở hiệp:** Đặt S1 ở chỗ địch sẽ qua.
- **Mất dấu địch:** Đặt bẫy ở **ô địch sẽ tới**, không phải ô đang nghi.
- **Bị đánh lén:** S4 trả kẻ rình về chỗ cũ.
- **Mình dưới 30% máu:** S4 lên mình khi vừa mất trên 30%.
- **Địch sắp chết:** Chặn đường lùi rồi S3.
- **Võ Đài: bạn gặp nguy:** S4 lên bạn vừa mất nhiều máu.

**Joker** — *Hỗn loạn, càng thua càng vui.*
`Gan 6 · Kiên 4 · Đuổi 4 · Tham 6 · Rình 5 · Bạn 3 · Liều 9`
- **Mở hiệp:** Ném lá đang cầm vào chỗ nghi.
- **Mất dấu địch:** Ném đại lá không hợp vào bụi.
- **Bị đánh lén:** Ném lá, cười, rồi S3 tráo.
- **Mình dưới 30% máu:** **S4 khi dưới 45% và địch cao máu hơn**.
- **Địch sắp chết:** ♠, không có thì S3 tráo tìm.
- **Võ Đài: bạn gặp nguy:** Có lá ♣ thì giữ chân kẻ bám bạn, không thì thôi.

**Rannata** — *Thợ ray, kiên nhẫn đặt từng đoạn.*
`Gan 4 · Kiên 9 · Đuổi 2 · Tham 6 · Rình 7 · Bạn 4 · Liều 4`
- **Mở hiệp:** Đặt ray dọc mép hoặc chỗ hoa.
- **Mất dấu địch:** Cho tàu chạy qua bụi nằm trên tuyến.
- **Bị đánh lén:** P thoát, S3 cờ lê.
- **Mình dưới 30% máu:** Chạy cắt qua ray của mình để kẻ đuổi đứng lên ray.
- **Địch sắp chết:** S3 trói trên ray rồi S2.
- **Võ Đài: bạn gặp nguy:** S3 trói kẻ bám bạn.

**Antony** — *Vua vàng, coi ai cũng là thần dân.*
`Gan 7 · Kiên 6 · Đuổi 5 · Tham 6 · Rình 3 · Bạn 4 · Liều 6`
- **Mở hiệp:** Gọi giáo, bước chậm tới 5 đv.
- **Mất dấu địch:** S2 phủ vàng lên bụi nghi.
- **Bị đánh lén:** S3 lùi, để bóng, rồi S2 và P trói.
- **Mình dưới 30% máu:** S3 lùi, S2 thu giáo lấy mana, đánh tiếp nếu đủ giáo.
- **Địch sắp chết:** Ném hết giáo.
- **Võ Đài: bạn gặp nguy:** S2 và P trói kẻ bám bạn, không tự chắn.

**Belphegor** — *Lười, để địch tự tới.*
`Gan 3 · Kiên 10 · Đuổi 1 · Tham 2 · Rình 6 · Bạn 3 · Liều 3`
- **Mở hiệp:** Nằm yên tích Ì.
- **Mất dấu địch:** **Không đi tìm.** Đợi địch vào 8 đv.
- **Bị đánh lén:** S2 Trắng đẩy ra, S3 dời ghế.
- **Mình dưới 30% máu:** S4 Trắng nếu địch trong 3 đv, S3 dời chỗ nằm.
- **Địch sắp chết:** S2 Đen hút lại, không đứng dậy đuổi.
- **Võ Đài: bạn gặp nguy:** Hút kẻ bám bạn về phía mình, nếu không phải đi.

**Ignatius** — *Pháp sư lửa nóng tính.*
`Gan 6 · Kiên 4 · Đuổi 5 · Tham 4 · Rình 3 · Bạn 4 · Liều 5`
- **Mở hiệp:** S1 mở đường, lửa đi trước người.
- **Mất dấu địch:** S1 vào bụi nghi.
- **Bị đánh lén:** P dịch, đốt chỗ vừa đứng.
- **Mình dưới 30% máu:** P rồi S3, không S2 tụ.
- **Địch sắp chết:** S1 giữ Hỏa Ấn cháy, S4 từ 4 tầng.
- **Võ Đài: bạn gặp nguy:** S1 chậm kẻ bám bạn.

**Roxie** — *Thợ máy, thương robot hơn thương mình.*
`Gan 5 · Kiên 6 · Đuổi 3 · Tham 8 · Rình 4 · Bạn 7 · Liều 6`
- **Mở hiệp:** Nhặt bánh răng, dựng ụ gần hoa.
- **Mất dấu địch:** Dựng ụ nhìn vào bụi, để ụ canh.
- **Bị đánh lén:** S3 hộp quà, dùng cả khi bị choáng.
- **Mình dưới 30% máu:** Đủ bánh răng thì gọi T-Zero từ 60% trở xuống.
- **Địch sắp chết:** Boom khóa mục tiêu, để ụ bắn.
- **Võ Đài: bạn gặp nguy:** Dựng ụ cạnh bạn, robot đứng chắn.

**Tesla** — *Tự cao, tin vào mạch điện.*
`Gan 4 · Kiên 8 · Đuổi 3 · Tham 5 · Rình 4 · Bạn 5 · Liều 4`
- **Mở hiệp:** Dựng tam giác quanh giữa sân.
- **Mất dấu địch:** Kéo dài cột tới bụi nghi.
- **Bị đánh lén:** S3 tới cột xa nhất.
- **Mình dưới 30% máu:** S3 sang cột xa, để đường nối cản.
- **Địch sắp chết:** S2 khi nó đi qua giữa hai cột.
- **Võ Đài: bạn gặp nguy:** Dựng cột sau lưng kẻ bám bạn.

**July** — *Hoang dã, gọi đàn thay mình.*
`Gan 5 · Kiên 6 · Đuổi 5 · Tham 6 · Rình 2 · Bạn 7 · Liều 5`
- **Mở hiệp:** Chờ địch lộ, S2 gọi đàn chạy.
- **Mất dấu địch:** Cho đàn chạy qua dãy bụi.
- **Bị đánh lén:** S3 đẩy kẻ áp sát.
- **Mình dưới 30% máu:** S3 rồi lùi, S4 nếu hướng đẩy ra mép.
- **Địch sắp chết:** S2 cắt đường chạy.
- **Võ Đài: bạn gặp nguy:** Đàn chạy ngang giữa bạn và địch.

**Aurum** — *Giả kim, chọn công thức trước.*
`Gan 4 · Kiên 9 · Đuổi 3 · Tham 7 · Rình 4 · Bạn 6 · Liều 4`
- **Mở hiệp:** Pha sẵn viên đầu, đứng 5 đv.
- **Mất dấu địch:** Lửa vào bụi nghi.
- **Bị đánh lén:** Thủy Ngân hoặc Hóa Đá.
- **Mình dưới 30% máu:** Hồi Phục từ dưới 45%.
- **Địch sắp chết:** Lửa, có tường thì Thuốc Nổ.
- **Võ Đài: bạn gặp nguy:** Hồi Phục cho bạn, hoặc Hóa Đá kẻ bám.

**Lazarus** — *Đã chết một lần, không sợ lần nữa.*
`Gan 5 · Kiên 7 · Đuổi 4 · Tham 5 · Rình 4 · Bạn 4 · Liều 7`
- **Mở hiệp:** Gọi linh đi trước.
- **Mất dấu địch:** **Cho linh vào bụi**, tự đứng sau.
- **Bị đánh lén:** S3 đổi sang linh xa địch.
- **Mình dưới 30% máu:** Còn linh và chưa hiến: ở lại. Đã hiến: chạy.
- **Địch sắp chết:** Lao linh vào nổ, giữ lại một con.
- **Võ Đài: bạn gặp nguy:** Linh vây kẻ bám bạn. Bạn chết thì cân nhắc gọi dậy bằng S4.

## 6. Người xem phải thấy được
- **Thể hiện trước khi làm 0,2–0,3 giây:** tướng nhát thì ngoái lại nhìn, tướng máu chiến thì cúi người lấy đà, tướng rình thì khom xuống. Không làm chậm đòn.
- Bị đánh lén có ba kiểu giật mình: *hoảng* (Gan từ 3 trở xuống), *quay phắt lại* (Gan 4–7), *cười* (Gan từ 8).
- **Màn chọn tướng** hiện hai nút cao nhất và một nút thấp nhất, ví dụ Borg: "Liều 10 · Gan 9 · Rình 1".
- **Người chơi làm huấn luyện viên** chỉnh được mỗi tướng **±2 trên hai nút** trước trận. Mệnh lệnh trong trận vẫn đứng trên tính cách.

## 7. Bài thử
1. **Cùng một cảnh, khác người:** máu còn 25%, địch 60% cách 4 đv, chiêu sẵn. Borg và Livor đánh tiếp; Vesper và Sniper biến mất; Mochi chạy về phía bạn. Đúng ít nhất 8/10 lần mỗi tướng.
2. Mất dấu địch: Lazarus cho linh vào bụi, Belphegor nằm yên, Grimm đi theo vết máu, Arthur đứng giữ hoa.
3. Võ Đài, bạn còn 25%: Khan, Olivia, Regina bỏ việc đang làm tới cứu trong 1 giây. Death, Livor thì không.
4. **Đo khác biệt:** mỗi tướng 50 hiệp, ghi khoảng cách trung bình tới địch, thời gian đuổi, số lần rình, số cây ăn, % máu lúc rút. Hai tướng cùng vai trò phải lệch nhau rõ ở ít nhất **2 trong 5** số.
5. Tướng Rình từ 2 trở xuống không vào trạng thái Rình lần nào.
6. Không tướng nào vì tính cách mà tự rớt vực, tự đứng trong vùng báo, hoặc làm điều cấm trong hồ sơ.
7. **Công bằng:** bật tính cách riêng so với đặt mọi nút là 5: tỉ lệ thắng của từng tướng lệch không quá **±5%**. Lệch hơn thì kéo nút xa nhất về gần 5 một bậc rồi thử lại.
8. Belphegor gặp Sniper: không đứng nhìn nhau quá 15 giây. Quá thì cả hai Tham +4 cho tới khi gặp nhau.

**Thứ tự làm:** bảy nút và bài thử 4 → tâm trạng → mục 3 → mục 5, mỗi lần một vai trò → mục 4 → mục 6.
