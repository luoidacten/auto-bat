# AUTO BATTLE — HƯỚNG DẪN AI ĐÁNH KHÔNG NGU

> Tài liệu ý tưởng, **không có code**. Đọc cùng `THIET_KE_TONG.md`. Phối hợp hai người trong Võ Đài: `AI_VO_DAI.md`.
> Mục 1–8 là luật chung cho mọi tướng. Mục 9 là sổ tay của 6 tướng đợt 1. Các đợt sau (`DOT_2.md` … `DOT_12.md`) ghi sổ tay ngay dưới từng tướng, gồm 2 phần:
> - **🤖 Tự chơi:** AI cầm tướng này đánh thế nào.
> - **👁 Gặp tướng này:** AI ở phía đối diện phải làm gì.

## 1. AI nghĩ theo thứ tự nào
Mỗi 0.1s AI đi từ trên xuống, gặp tầng nào đúng thì làm và **bỏ qua các tầng dưới**.

| Tầng | Câu hỏi | Ví dụ |
|---|---|---|
| **1. Sống còn** | Tôi sắp chết, sắp rớt, sắp ăn đòn lớn không? | Bị đẩy ra mép thì Tốc Biến vào; thiên thạch rơi thì chạy ra |
| **2. Luật cấm** | Địch đang ở trạng thái không nên đánh không? (mục 3) | Địch bất tử thì chạy |
| **3. Kết liễu** | Tổng sát thương sẵn có đủ giết không? | Đủ thì xả hết, kể cả Thiêu Đốt |
| **4. Cơ hội** | Địch vừa hở không? (mục 4) | Địch vừa trượt chiêu thoát thì lao vào |
| **5. Chuỗi chiêu** | Chuỗi của tướng tôi có đủ điều kiện mở không? | Theo sổ tay từng tướng |
| **6. Cự ly** | Tôi đứng đúng khoảng cách của mình chưa? | Tầm xa giữ mép tầm, cận chiến đi vòng áp vào |

Người chơi ra mệnh lệnh thì lệnh nằm giữa tầng 1 và 2. Riêng "Tất tay!" bỏ qua tầng 2.

## 2. Năm câu hỏi trước khi bấm bất kỳ chiêu nào
1. **Có tới không?** Trong tầm, không có cột hay tường chắn, địch không ở trạng thái không thể bị chọn.
2. **Có trúng không?** Ngắm vào **chỗ địch sẽ đứng** lúc chiêu tới, không phải chỗ đang đứng. Ước lượng dưới 45% thì chưa bấm, trừ khi để ép địch lùi.
3. **Có phí không?** Địch đang choáng 1s thì không ném thêm choáng; nối khi choáng còn 0.2s. Khiên đang đầy thì không bật khiên.
4. **Có cần giữ lại không?** Chiêu gắn nhãn *Thoát* hoặc *Ngắt* chỉ dùng tấn công khi giết được địch hoặc địch đã hết mối đe dọa cần nó.
5. **Bấm xong tôi đứng ở đâu?** Chiêu lướt không được kết thúc cách mép vực dưới 2 đv, trong vùng nguy hiểm, hay ngay trước mặt địch đang tụ chiêu.

### Nhãn chiêu
| Nhãn | AI hiểu là |
|---|---|
| **Mở** | Bắt đầu giao tranh, thường là khống chế hoặc áp sát |
| **Nối** | Chỉ dùng khi mục tiêu đang bị khống chế hoặc làm chậm |
| **Kết** | Để dành khi mục tiêu dưới ngưỡng máu |
| **Ép** | Dùng thường xuyên để bào máu, trượt cũng không sao |
| **Đẩy** | Chỉ dùng khi hướng đẩy có lợi: tới tường, tới vực, hoặc ra xa khi bị dí |
| **Thủ** | Bấm **theo đòn địch**, không bấm theo hồi chiêu |
| **Thoát** | Giữ lại tới khi thật cần |
| **Ngắt** | Giữ để phá chiêu tụ của địch |

## 3. Thấy địch đang thế nào thì làm gì

### 3.1. Đừng đánh, hãy tránh
| Địch đang… | AI làm | Ngoại lệ |
|---|---|---|
| **Bất tử** (không nhận sát thương: Valerius S4, Số 7 S4; máu không xuống dưới 1: Boran nhánh 12) | **Chạy ngay**, đi vòng quanh cột, giữ chiêu mạnh. Dùng làm chậm và trói để kéo dài khoảng cách. Quay lại đánh **ngay khi hết**. Đánh Valerius lúc này chỉ làm Phản Phán mạnh hơn. Số 7: chỉ cần ra khỏi vòng | Sàn vực và địch đứng gần mép: **đẩy xuống**. Bất tử không cứu được rớt đài |
| **Không nhận sát thương** (Đồng Hồ Cát, trứng, sương mù) | Ngừng mọi chiêu. Đứng vào vị trí đẹp, tụ sẵn chiêu lớn để nổ đúng lúc hết | Đặt bẫy, đặt trụ, nhặt đồ, hồi máu trong lúc chờ |
| **Thế phản đòn** (Florian S3, Kazuki chiêu phụ, Luca S2) | **Ngừng đánh trong thời gian thế**, lùi 1 bước. Chỉ dùng thứ không kích hoạt phản: vùng trên sàn, vật triệu hồi, độc đang có sẵn | Cố ý ném một đòn yếu nhất từ xa nếu phản đòn chỉ choáng kẻ đứng gần |
| **Giơ khiên phía trước** (Valerius S3, Caelus S2) | Vòng ra sau, hoặc chờ hết | Chiêu đánh từ trên xuống hoặc nổ sau lưng vẫn dùng |
| **Gồng hút sát thương** (Borg S2/S3, Gideon S1/S3, Batter) | Ngừng đánh, ra khỏi tầm đòn trả | Đòn khống chế nếu địch vẫn bị choáng được |
| **Cường hóa có giờ hạn** (dạng thú, cuồng nộ, biến hình) | **Thả diều cho hết giờ**: giữ xa, dùng chiêu làm chậm, đổi Lá Chắn hoặc Kiệt Sức | Địch dưới 20% máu và tôi đủ sát thương |
| **Không thể cản phá** | Không ném khống chế. Vẫn được gây sát thương | — |
| **Không thể bị chọn** | Không bấm chiêu nhắm mục tiêu; đi khỏi chỗ địch sắp hiện ra | Đặt vùng sát thương vào điểm hiện ra nếu đã báo trước |
| **Tàng hình** | Không đứng yên. Tựa lưng vào cột hoặc tường, bật chiêu quanh thân, quét chiêu diện rộng vào hướng thấy cuối | Sàn vực: đi vào giữa sân |

### 3.1b. Tình huống riêng của các đợt sau
| Tình huống | Ai có | AI làm |
|---|---|---|
| **Địch hóa phù thủy** | 6 thiếu nữ (`DOT_14.md`) | Chạy và thủ, vì phù thủy tự mất máu. Chỉ đánh khi nó dưới 25%, hoặc khi mình bị dồn góc |
| **Mira, Seren ở dạng không phù thủy** | Mira, Seren chọn nhánh ⭐ | Dạng chỉ kéo 14s và không tự mất máu: nấp cột, giữ xa, thủ hết giờ rồi phản công. Gặp Seren thì đứng ngoài 5 đv |
| **Phù thủy ra đánh cùng chủ** | Rinne nhánh Song Tấu | Đừng để bị kẹp giữa hai người. Đẩy hiệp sĩ xuống vực hoặc giết trước, sàn trống thì chạy đủ 16s |
| **Ngọc Ô Uế trên 70** | 6 thiếu nữ (`DOT_14.md`) | Không đánh lẻ. Đủ sát thương thì giết hẳn, không đủ thì lùi. Giẫm Hạt Thanh Tẩy khi tiện đường |
| **Bị bám vào người** | Dracula | Dùng chiêu đẩy hoặc hất tung; không có thì lướt vào tường gần nhất |
| **Sắp bị ngưng thời** | Seren | Rời khỏi vòng bom **trước**; lướt ra ngoài 6 đv trong 0.5s báo |
| **Đủ tầng thì nổ** (độc, sóng, Điện, vạch cào) | Koda, Lyra, Galo, Tesla, Dahlia | Còn thiếu 1 tầng thì lùi hết thời gian của tầng. Riêng Dahlia: dùng chiêu quan trọng trước khi đủ 5 |
| **Thanh đầy thì có đòn chí tử** | Ariston, Luca, Batter | Ngừng đòn lắt nhắt nuôi thanh. Dồn một lượt, hoặc rời đi cho thanh tụt |
| **Vật của mình sắp bị cướp** | Dahlia S2 | Cho vật tự nổ hoặc thu về nếu làm được. Rối mang hình mình chỉ có 10% chỉ số: phá nó từ xa, tránh vùng độc nó để lại |
| **Đạn xuyên cột** | Sniper S1/S4, Raven cầm súng ngắm khi mình có Dấu Quạ | Không nấp cột. Đổi hướng lúc tia ngắm khóa |
| **Địch đổi vũ khí** | Raven, Chrono & Neo | Đọc vũ khí đang cầm rồi đổi cự ly: súng tầm xa thì áp sát, súng tầm gần thì lùi ra ngoài tầm. Lượt đổi vừa dùng là lúc vào |
| **Hồi sinh có hạn giờ** | Regina S4 (6s) | Sàn vực: đẩy xuống. Không đẩy được thì dừng đánh, chạy đủ 6s. Võ Đài: chuyển sang người không được bảo vệ |
| **Địch còn món giữ mạng** (🌿 🩸 cạnh thanh máu) | Ai cũng mua được | Đừng đổ chiêu cuối chỉ để giết lần đầu; dùng đòn nhỏ ép món vỡ, giữ chiêu mạnh cho mạng thứ hai. Sàn vực: đẩy xuống |
| **Địch đang hóa kén** | Giáp Sinh Mệnh | 2s: ngừng đánh, chờ chiêu hồi, đặt bẫy và vùng quanh kén, tụ chiêu nổ đúng lúc kén vỡ. Mình dưới 25% máu và hết chiêu thì lùi xa |
| **Địch vừa vỡ Huyết Giáp** | Huyết Giáp | Lùi 2.5s cho khiên tan rồi vào kết thúc; đừng đứng gần cho địch hút máu |
| **Mình vừa thoát chết nhờ trang bị** | — | Huyết Giáp: đủ sát thương thì đánh trả, không thì rút. Giáp Sinh Mệnh: sống lại là lướt ra hoặc bật khiên trước, rồi mới đánh |
| **Địch mất kiểm soát** | Khan 100 Nộ | Lùi và thả diều 4s. Đây là lúc tốt nhất để khống chế, đẩy xuống vực |
| **Võ đài có dây bật** | Borg S4 | Đứng gần giữa, giữ Borg không có tường dây sau lưng. Võ Đài: người bị đẩy ra ngoài bắn đạn vào Borg |
| **Hồn bị kéo ra khỏi xác** | Death S4 | Máu trên 65%: thủ hết 6s cho Death tự trả giá. Dưới mức đó: lướt tới chạm hồn đủ 0.8s |
| **Nhiều bản giống hệt nhau, có bản đánh thật** | Mirage S4, Dahlia S3 và P | Mirage: dồn bản mỏng máu hơn. Dahlia: tìm bản có cánh hoa rơi theo bước chân; không chắc thì lùi, không đứng gần rối nào |
| **Tia chiếu liên tục** | Justus S3 | Nấp cột, ngắt bằng khống chế, hoặc chạy vòng sát người Justus trước nhịp nổ mỗi 1s |
| **Địch sửa địa hình** | Mira ⭐, Seren ⭐ | Tính lại đường đi mỗi khi vườn, cầu, bệ đất hoặc mảnh sân thay đổi. Mira: kéo giao tranh ra xa vườn. Seren: đừng tung chiêu đường thẳng khi Xoay Trang còn; bị nghiêng sân thì chạy ngược dốc |
| **Càng thấp máu càng hồi nhiều** | Galo dạng thú | Đừng đổi đòn khi nó dưới 40% máu. Thả diều cho hết dạng, hoặc dồn chết trong một lượt khống chế |
| **Vòng luyện kim đang thắp góc** | Aurum S4 | Đẩy Aurum ra khỏi vòng, hoặc ra ngoài 7 đv trước khi thắp góc thứ ba |
| **Bị nhốt vào đấu trường riêng** | Vương Quốc của Aurelion | Không chạy ra được: dồn sát thương vào Aurelion (chết ở 5% máu). Mình dưới 20% máu thì giữ mọi chiêu thủ, khiên, hồi để không chạm 10% |
| **Chuỗi đạn tăng gấp đôi** | Antony S1 | Mỗi lượt ném chỉ cần trúng dưới một nửa là chuỗi đứt: bước ngang, giữ lướt cho lúc giáo quay mũi. Chuỗi vừa đứt thì lao vào, S1 phải hồi 5–7s |
| **Vàng lỏng dưới chân** | Antony S2, P | Ra ngay trong 1s cảnh báo, vì có thể bị trói tại chỗ |
| **Đạn cắm trên sàn sẽ bay ngược về** | Antony S2 | Không đứng giữa Antony và đám giáo dưới đất. Antony vừa bấm S2 thì bước ngang khỏi đường đó trong 1s |
| **Có lớp chặn chiêu** | Augustus, Khiên Phù Thủy, Áo Choàng Đêm | Dùng chiêu nhỏ phá lớp chặn trước, rồi mới dùng chiêu lớn |
| **Tụ lực miễn khống chế** | Antony S4 | Đừng phí khống chế. Chạy ngang đường bay, lướt ra trong 0.4s cuối khi hướng đã khóa. Ném xong có 0.8s để đánh trả |
| **Vùng miễn khống chế** | Augustus S4 | Ra ngoài chờ 7–9s, hoặc đẩy khỏi vùng, đẩy xuống vực. Không dùng choáng, trói vào người trong vùng |
| **Địch tự chảy máu, sống nhờ gây sát thương** | Livor | Thả diều, đừng đổi đòn. Chưa bật giáp ảo khi S2 của nó còn. Đủ 6 tầng Ăn Mòn thì rời ra 4s. Hóa rắn khổng lồ thì chạy và đẩy |
| **Địch tra kiếm đứng yên giữa một vòng đỏ** | Yamada S3, S4 | Đứng ngoài 7 đv. Lỡ ở trong: chỉ đi bộ và đánh thường, không lướt, không dùng chiêu. Có khống chế tầm xa thì phá từ ngoài vùng |
| **Bị cho vay** | Pactum S2 | Đang sát Pactum: đánh đủ 5 đòn hoặc 3 chiêu để trả nợ. Không tới được: lùi quá 9 đv trước khi hết 5s |
| **Đồng đội của địch được chia vận may** (sợi chỉ vàng) | Pactum | Tách hai người quá 8 đv hoặc giết Pactum trước. Người có dấu vàng trên vai: lùi hoặc khống chế đủ 5s |
| **Đòn kế sẽ kẹt** (xúc xắc nứt trên đầu) | Pactum S3 | Xả bằng một đòn thường, hoặc chờ hết 3s. Không dùng chiêu lướt, chiêu quan trọng để thử |
| **Đĩa ấn trăng và mặt trời trên đầu mình** | Cresia | Đủ 4–5 cánh một bên: lùi quá 9 đv hoặc khống chế trước khi Cresia đổi dạng. Vừa đổi dạng xong: S3 đang hồi, dồn ngay. Mang từ 2 ấn: S2 của Cresia dùng lại được, né cả lần hai. Bị Vô Hạn: nấp cột 2s |
| **Địch bắn sát thương chuẩn** (mắt sáng hổ phách) | Kestrel Dune | Nấp cột hoặc ra khỏi tầm 5s, bật giáp ảo thay vì trông vào giáp. Mắt tắt thì vào ngay |
| **Địch rời giao tranh để tàng hình và hồi máu** | Zafir | Áp lưng vào tường, dùng chiêu vùng, để cháy hoặc độc bám trên người nó. Giữ máu trên 45%. Bị dấu Con Mồi: giữ lướt hoặc choáng cho lúc sắp bị cắn |
| **Xác tướng sẽ bị gọi dậy** | Lazarus S4 | Sắp chết thì chạy xa quá 8 đv. Hạ đồng đội của Lazarus xong thì dồn Lazarus ngay. Dọn linh trước khi kết liễu hắn, hoặc đẩy xuống vực |
| **Địch sắp rút thần kiếm** (viền giáp sáng tới vai) | Arthur | Lùi ra, đừng đánh lắt nhắt nuôi thanh. Đã rút Excalibur: thả diều 8s, rồi dồn một lượt ngay khi tra kiếm. Mua giảm hồi máu |
| **Địch càng đứng yên càng mạnh** | Belphegor | Ép hắn di chuyển bằng vùng cháy, độc hoặc đứng ngoài 8.5 đv. Hết hai lượt dịch chuyển thì lao vào |
| **Hố hút, hố đẩy** | Belphegor S4 | Đen: ra trong 1s báo, đã ở giữa thì lướt. Trắng: lùi 1s đầu rồi vào, ra khỏi 4.5 đv trước khi nổ, không để lưng về phía vực |
| **Sàn bị chia ô** | Euclid | Ra khỏi vùng. Phải ở trong: tránh ô đỏ, giẫm vỡ khối vũ khí, ô viền sáng thì bước sang ô khác trong 0.35s. Bị vách giam: đứng ô góc chờ Sụp Đổ |
| **Địch sống bằng máu mượn** (Máu Xám) | Cassia hóa quỷ | Thả diều hoặc đẩy xuống vực, đừng để trúng chiêu: không kiếm được máu thật thì Cassia tự chết. Hóa quỷ lúc bình đầy: 5s đầu không đánh. Không phí chiêu kết liễu |
| **Địch tự né một đòn mỗi 10s** | Elara, Lucy | Đánh một đòn nhỏ trước để lấy mất lượt né, rồi mới ra chiêu lớn. Hoặc dùng chiêu có choáng, thứ đó không né được |
| **Mảnh đao nằm khắp sàn** | Số 7 | Đứng cùng phía với mảnh, đừng để mảnh nằm sau lưng mình khi hắn ở trước mặt. Khiên và giáp vô dụng với Ma Đao |
| **Thanh Nỗi Sợ đang lên** | Grimm | Lùi mà **mặt vẫn nhìn hắn**, không quay lưng chạy. Hoặc ra quá 8 đv cho thanh tụt. Thanh trên 85: giữ miễn khống chế |
| **Sân tối, chỉ thấy 2.5 đv** | Grimm S4 | Tựa lưng vào tường, giữ lướt. AI **không** được biết vị trí thật của Grimm; đoán theo tiếng bước chân |
| **Địch mạnh lên theo mốc cả trận** | Roxie *(Hợp Kim)*, Lazarus, Pactum | Ép ngay từ hiệp 1–2, giẫm bánh răng, phá ụ. Hiệp 4–5 thì đánh nhanh, không kéo dài |
| **Địch bị xích một chỗ** | Khan Viêm Hình | Ra ngoài 6 đv quanh đại kiếm, để máu nó tự cháy. Quá 10s thì không ở trong 4 đv. Khan vừa về dạng thường thì phản công ngay: Suy Yếu 5s, sau Ràng Buộc còn choáng 1s tại đại kiếm |
| **Địch hết đạn dược riêng** | Lan hết bùa, Minh hết lượt lướt | Vào ngay; nhìn số lá và số lượt hiện trên người |
| **Bẫy vô hình** | Minh S2 | Đi lại trên đường đã an toàn, tránh cột và lối hẹp. Thấy nháy đỏ thì lướt ra trong 0.5s |
| **Lớp chắn chỉ chặn một loại** | Minh từ mốc 50% | Cam: dùng chiêu phép. Tím: dùng đòn vật lý. Không có loại kia thì lùi 4s, đừng đổ chiêu lớn vào |
| **Đòn bắn vào chỗ sắp tới** | Minh S4 | Đổi hướng mỗi 0.5–0.8s, thỉnh thoảng khựng lại |
| **Địch tụ chiêu rồi suy yếu** | Yuki S4 | Choáng hoặc đẩy lúc tụ. Không kịp thì bước ngang, rồi áp sát ngay sau phát bắn |
| **Bị khiêu khích** | Regina S3 | Chạy ra quá 6 đv; tầm xa thì vừa lùi vừa bắn. Không đứng yên đổi đòn |
| **Sắp bị nuốt** | Gorm S3 | Thấy há miệng thì bước ngang, ngừng bắn đạn. Đã bị nuốt: chuẩn bị Tốc Biến hoặc Neo Trọng Lực cho lúc bị phun |
| **Đang mang dấu cộng dồn** | Helsa S1 | Lùi và thủ 5s; dùng khiên trong lúc này, không đổi đòn |
| **Địch có kết liễu** | Helsa, Gorm S4, Galo S4, Death S4, Dahlia S4 | Coi ngưỡng kết liễu là 0 máu: tính lui sớm hơn đúng bằng ngưỡng đó |
| **Bị đổi chỗ** | Mirage, Alice, Joker | Địch sát mép mà mình ở giữa sân: dịch sang để chỗ địch đứng không còn là chỗ chết. Giữ chiêu lướt |
| **Bị trả về chỗ cũ** | Dr. Caelus | Trước khi lao vào, không xuất phát từ sát mép |
| **Tài nguyên hiện ra ngoài** (đạn, xúc xắc, lá bài, quạt, kiếm, giáo, bình) | Zero, Clint, Jack, Joker, Thanh Phong, Bạch Diệp, Lôi Minh, Aurum | AI được đọc, vì người chơi cũng thấy. Vào lúc địch cạn, lùi lúc địch đầy |

| **Địch hồi và khiên rất lớn** | Olivia, Lan, Justus, Lyra, Aria, Regina | Máu gốc của họ thấp. **Đừng rỉa đều**, rỉa thì họ hồi lại hết. Giữ chiêu, chờ họ vừa dùng chiêu hồi lớn rồi dồn trong 2–3s. Phủ giảm hồi máu **trước** khi dồn |
| **Đường trơn trên sàn** | Yuki S2 | Đi vòng cạnh, không đi dọc. Không đứng trên băng khi sau lưng là vực và địch còn chiêu đẩy |
| **Thương cắm sau lưng mình** | Lôi Minh | Rời khỏi đường nối thương và Lôi Minh. Hết thương trên lưng mà Thu Thương vừa dùng: lao vào |
| **Mời mình đánh vào** | Alice S4 (hộp sọc tím) | Ngừng đánh 1.5s, xoay mặt vào giữa sân, giữ chiêu né cho lúc hộp mở |
| **Địch tàng hình cạnh tường, trong bụi** | Sniper | Tiến về chỗ thấy lần cuối theo đường chéo, quét chiêu diện rộng. AI **không** được biết vị trí thật |

### 3.2. Phá đi
| Địch đang… | AI làm |
|---|---|
| **Tụ chiêu, niệm, nhắm bắn** | Có chiêu *Ngắt* thì ngắt ở **nửa sau** thời gian tụ. Không có thì chạy ngang (không chạy lùi theo đường đạn), hoặc nấp sau cột |
| **Đứng yên hồi máu** | Bắn chiêu tầm xa bất kỳ để ngắt; ưu tiên hơn việc giữ cự ly |
| **Có vật triệu hồi, ụ, cột, lính** | Phá nếu cần **dưới 3 đòn** và vật đó gây hại nhiều; không thì kéo giao tranh ra khỏi tầm của nó |
| **Có ảo ảnh** | Tìm bản thật: thứ đang ra chiêu, mất máu thật, có thanh hồi chiêu dùng. Chưa rõ thì dùng chiêu diện rộng, **không dùng chiêu cuối** |
| **Có khiên** | Khiên ngắn dưới 3s: lùi chờ hết. Khiên lâu: bào bằng đòn thường, giữ chiêu lớn cho sau khi khiên vỡ |
| **Đứng trong vùng của nó** (sân khấu, pháp trận, vòng lửa) | Ra khỏi vùng, đánh từ ngoài. Bị nhốt trong vùng: đứng sát rìa đối diện địch |

### 3.3. Tận dụng
| Địch vừa… | AI làm |
|---|---|
| Dùng hụt chiêu thoát hoặc chiêu thủ | Ghi nhớ giờ hồi. Đây là lúc mở chuỗi chính |
| Bị choáng, trói, hất tung | Tung chiêu *Nối* và chiêu tụ lâu nhất vừa đủ thời gian khống chế |
| Đứng cách tường hoặc vực **ít hơn quãng đẩy của tôi** | Đi vòng để đứng **đối diện** mép rồi mới dùng chiêu *Đẩy* |
| Hết mana, hết đạn, hết năng lượng | Ép liên tục, không cho nghỉ |
| Đang thu chiêu lớn | Đánh vào nhịp đó, đừng lùi |
| Dưới 25% máu | Chuyển sang chiêu chắc trúng. Không đuổi vào góc có bẫy |

## 4. Đọc bài của địch
- **Chỉ biết thứ nhìn thấy:** AI thấy địch dùng chiêu thì tự bấm giờ hồi trong đầu, sai số ±10%. AI không được đọc hồi chiêu, mana hay lệnh của địch. Ngoại lệ duy nhất: Minh từ mốc 50% Dữ Liệu.
- **Bảng nguy hiểm:** mỗi tướng địch có 1–2 chiêu "phải sợ" (ghi ở phần 👁). Chiêu đó **chưa dùng** thì AI giữ chiêu né; **vừa dùng** thì AI mạnh dạn.
- **Nhớ thói quen trong trận:** ghi 3 lần gần nhất. Địch lướt sang trái cả 3 lần thì ngắm lệch trái. Địch luôn mở khiên khi thấy tôi tụ chiêu thì tụ giả rồi hủy.
- **So sức mỗi 1s:** tính "tôi cần bao lâu để giết nó" và "nó cần bao lâu để giết tôi", có kể chiêu sẵn sàng. Lợi hơn 20% thì đánh; thua hơn 20% thì kéo dài, chờ hồi chiêu.

## 5. Né đòn
| Kiểu đòn | Cách né |
|---|---|
| Đạn bay thẳng | Bước **ngang**, không bước lùi. Đạn to thì nấp cột |
| Vòng báo dưới chân | Chạy ra bằng **đường ngắn nhất**, không chạy qua người địch. Không kịp thì dùng chiêu *Thoát* ở 0.2s cuối |
| Nón trước mặt | Bước ra sau lưng địch nếu đang sát, lùi nếu đang ở nửa ngoài |
| Quét quanh thân | Lùi ngay, quay lại khi đòn xong |
| Lao tới | Bước ngang, để địch lao trúng tường |
| Laser, đường dài | Đi vuông góc với đường, vòng qua cột |
| Chiêu nhắm chắc trúng | Không né được: bật khiên, giảm sát thương hoặc phép bổ trợ đúng lúc đạn chạm |

Phản xạ 0.2–0.35s theo độ khó. Mức Dễ bỏ lỡ khoảng 50% đòn, Vừa 30%, Khó 15%. AI **không được** né hoàn hảo.

## 6. Mép vực và tường
- Luôn biết hai số: khoảng cách của tôi tới mép, và **quãng đẩy lớn nhất** trong các chiêu địch đang có sẵn (mỗi chiêu một quãng cố định, máu thấp không làm bị đẩy xa hơn).
- Khoảng cách nhỏ hơn quãng đó thì đi vào trong, trừ khi địch vừa dùng chiêu đẩy.
- Muốn đẩy địch: đứng ở phía trong, đi chéo ép địch ra mép, chờ địch dùng chiêu thoát rồi mới đẩy.
- **Địch không có chiêu đẩy, hoặc chiêu đẩy đang hồi:** được đứng sát mép tự do, kể cả khi thấp máu.
- Trên sàn tường: không đứng cách tường dưới 1.5 đv, trừ tướng dùng tường (Koda, Lôi Minh, Sniper, Tesla).

## 7. Dùng phép bổ trợ và trang bị kích hoạt
| Món | Bấm khi | Đừng bấm khi |
|---|---|---|
| Tốc Biến | Sắp rớt; né đòn đủ giết; nối tầm để giết chắc | Chỉ để chạy nhanh hơn |
| Neo Trọng Lực | Thấy chiêu đẩy, kéo của địch vừa tung | Đang ở giữa sân |
| Hồi Máu | Dưới 35% và **không** có Thiêu Đốt | Trên 60% |
| Lá Chắn | Địch vừa tung chuỗi chính | Trước khi giao tranh |
| Thiêu Đốt | Địch còn dưới 25%, hoặc địch bắt đầu hồi máu | Địch đang bất tử |
| Kiệt Sức | Địch mở cường hóa hoặc sát thủ vừa áp sát | Địch hết chiêu |
| Thanh Tẩy | Bị khống chế trên 0.8s **và** còn đòn theo sau | Bị làm chậm nhẹ |
| Sóng Xung Lực | Đẩy vào tường, vực, hoặc tầm xa bị dí | Địch có Neo |
| Đồng Hồ Cát | Đòn lớn sắp tới, hoặc chờ chiêu hồi trong 2s | Đứng trong vùng sẽ còn cháy sau khi hết |
| Gươm Tàn Bạo | Địch đang chạy, máu địch còn nhiều | Để kết liễu |
| Đai Tên Lửa | Nối tầm vào chuỗi | Hướng lao ra mép |
| Rìu Lốc | Tôi dưới 60% và địch trong 2 đv | Đầy máu |
| Găng Từ Trường | Kéo địch vào chuỗi, hoặc kéo khỏi vùng có lợi | Địch là cận chiến mạnh hơn tôi |
| Lời Nguyện | Dưới 50%, hoặc đồng đội sắp gục | Đầy máu |
| Khăn Thủy Ngân | Bị choáng hoặc áp chế giữa chuỗi địch | Bị làm chậm |
| Cung Phong Thần | Đổi góc bắn hoặc né ngang | Lướt về phía địch cận chiến |
| Súng Ma Thuật | Địch đang chạy, hoặc nối tầm cho xạ thủ phép | Địch đang có khiên dày |
| Thành Lũy | Địch vừa tung chuỗi chính, hoặc đồng đội sắp gục | Trước khi giao tranh |
| Đồng Hồ Ân Huệ | **Ngay khi** chuỗi lớn của địch bắt đầu chạm người, lúc còn trên 40% máu | Dưới 15% máu (chết trước khi hồi), hoặc địch đã xả xong |
| Tù Và Dẫn Lối | Bị trói hoặc chậm, cần đuổi, cần rút, hoặc né vùng lớn | Không ai bị gì |

**Chen đòn thường:** tướng có Đòn Phép đánh một đòn thường giữa hai chiêu khi địch trong tầm. Bỏ qua khi địch sắp thoát, khi đủ giết, hoặc khi phải né.

## 8. Những lỗi "ngu" phải chặn
| Lỗi | Cách chặn |
|---|---|
| Chạy tới chạy lui liên tục | Đã chọn hướng thì giữ ít nhất 0.4s, trừ khi có nguy hiểm mới |
| Đứng im nhìn nhau | Quá 4s không ai trúng ai: cộng dần ham muốn tấn công cho cả hai |
| Xả chiêu ngay khi hồi | Mỗi chiêu phải qua 5 câu hỏi ở mục 2 |
| Dùng chiêu thoát để lao vào | Nhãn *Thoát* chỉ mở khóa khi tính ra giết được |
| Đánh vào kẻ bất tử | Bảng 3.1 nằm trên mọi chuỗi chiêu |
| Tự đi vào góc | Điểm tới gần góc bị trừ điểm; tầm xa thả diều theo **vòng tròn**, không theo đường thẳng |
| Hủy chiêu tụ giữa chừng | Chỉ hủy khi địch ra khỏi vùng trúng hoặc có đòn đủ giết tôi |
| Chết mà chiêu cuối còn nguyên | Dưới 35% máu, ngưỡng dùng chiêu cuối hạ dần; dưới 15% thì dùng ngay khi có thể trúng |
| Đuổi vô vọng | Đuổi 3s không gần thêm thì dừng, quay về chỗ có lợi |
| Hai tướng cùng đội trùng khống chế | Võ Đài: chờ khống chế của đồng đội còn 0.2s mới nối |

### Bài thử cho AI *(phải đạt trước khi thêm tướng mới)*
1. Valerius bật bất tử: địch **bỏ chạy trong 0.5s**, và mất dưới 15% máu tối đa trong thời gian đó.
2. Florian vào Thế Thủ: địch ngừng đòn, tối thiểu 7/10 lần.
3. Đồng Hồ Cát: không chiêu lớn nào bị ném vào tượng vàng.
4. Sàn vực, 100 trận: không tướng nào tự lướt ra mép.
5. Elara gặp Valerius ở góc sân: Elara thoát góc trong 3s.
6. Không tướng nào gục mà còn cả chiêu cuối lẫn phép bổ trợ quá 25% số hiệp.
7. Đối thủ của phù thủy: trong 5s đầu sau khi nó hóa, giữ khoảng cách trên 4 đv ít nhất 70% thời gian.
8. Bị Dracula bám mà còn chiêu đẩy: dùng nó trong 0.6s.
9. Mỗi chiêu của mỗi tướng đều được dùng ít nhất 1 lần trong 80% số hiệp dài hơn 20s.

---

## 9. Sổ tay 6 tướng đợt 1

### VALERIUS
**🤖 Tự chơi**
- **Cự ly:** 1.5–2.5 đv, luôn quay mặt về địch.
- **Chuỗi chính:** chiêu phụ áp sát → S1 làm chậm → đánh thường → S2.
- **S3 là chiêu *Thủ*:** bật khi địch vung chiêu lớn; cú húc cuối phải hướng về tường hoặc vực. Đi vòng cho đúng góc trước.
- **S4:** bật khi dưới 35% máu và địch còn trong 5 đv, hoặc **ngay trước** một chiêu cuối của địch: chặn được nhiều thì Phản Phán càng đau. Bật xong **chỉ đuổi, không lùi**.
- **Cấm:** giơ khiên khi địch không đánh; đứng cách mép dưới 3 đv lúc bất tử.

**👁 Gặp Valerius**
- Khiên đang giơ: vòng ra sau hoặc ngừng 1s. Không ném chiêu lớn vào khiên.
- S4 sáng vàng: chạy theo vòng quanh cột 3–4s, giữ chiêu mạnh tới lúc hết. Có chiêu đẩy và gần vực thì đẩy.

### RYOMA
**🤖 Tự chơi**
- **Cự ly:** ra vào quanh 2–4 đv.
- **Chọn cặp combo theo tình huống:** địch xa thì S3+S2; địch sát thì S1+S1; cần khống chế thì S2+S2; cần thoát thì S3+S3.
- Luôn giữ **1 lượt S3** để thoát. Không để 2 lượt S1 cùng đầy quá 2s.
- **Chiêu phụ:** dùng ngay khi thấy đạn bay tới, khi đủ 3 Kiếm Khí, hoặc **để hồi máu** khi dưới 60% máu và địch nằm trên đường bay. Dưới 35% máu: giữ lại 1 Kiếm Khí cho lúc chắc trúng.
- **S4:** khi địch dưới 45% máu, hoặc để né một chiêu lớn vì không thể bị chọn 1.2s.
- **Cấm:** đánh lẻ một chiêu rồi để quá 2s; dùng S4 vào địch đang có khiên dày.

**👁 Gặp Ryoma**
- Đếm lượt: Ryoma vừa dùng cả hai S3 thì không còn đường lui, hãy vào.
- Khăn sáng đủ 3 dải thì đừng ném đạn, sẽ bị chém.
- Khống chế giữa hai chiêu để cắt combo.

### VESPER
**🤖 Tự chơi**
- **Cự ly:** ngoài 6 đv khi chờ, áp sát khi vào.
- **Chuỗi chính:** S3 vòng ra sau → đánh thường từ sau lưng → S2 xuyên → S1 ném, giữ lượt dịch chuyển để đuổi hoặc thoát.
- Chưa ở sau lưng thì chưa đánh, trừ khi địch dưới 20% máu.
- **S4:** khi địch dưới 50%, hoặc để tàng ra sau lưng né đòn.
- Xong chuỗi mà địch còn trên 40% thì **rút ra**, chờ S3.
- **Cấm:** đứng đổi đòn trước mặt; dùng S3 khi địch đang quét diện rộng.

**👁 Gặp Vesper**
- Tựa lưng vào cột hoặc tường để mất góc sau lưng.
- Vesper vừa tàng hình: quét chiêu quanh thân sau khoảng 1–1.5s.
- Dính dao S1: quay mặt về phía sau, chuẩn bị khống chế ngay điểm hiện ra.

### IGNATIUS
**🤖 Tự chơi**
- **Cự ly:** 5–7 đv.
- **Chuỗi chính:** S1 → S1 khi hồi → S2 tụ đầy lúc địch bị chậm hoặc đang bận → đánh thường cho đủ 6 tầng.
- Ưu tiên giữ Hỏa Ấn không tắt: còn 0.7s mà chưa có chiêu thì đánh thường.
- **Chiêu phụ và S3 là *Thoát*.** Bị áp sát: chiêu phụ trước, S3 sau.
- **S4:** khi địch bị khống chế, bị dồn góc, hoặc đang có 4–5 tầng.
- **Cấm:** tụ S2 khi địch cận chiến trong 3 đv; dịch chuyển về phía địch khi trên 30% máu.

**👁 Gặp Ignatius**
- Đi ngang liên tục; đang có 5 tầng thì lùi ra cho tắt.
- Thấy quả cầu chuyển trắng: nấp cột.
- Ignatius vừa dùng cả chiêu phụ và S3: đây là lúc lao vào.

### ELARA
**🤖 Tự chơi**
- **Cự ly:** 5.5–6.2 đv, bắn một phát lùi một bước, lùi theo **vòng tròn** quanh sân.
- **Chuỗi chính:** chạm một đòn để gắn Nhắm Chuẩn → S1 → vừa lùi vừa đánh thường ở **bất kỳ khoảng cách nào** trong 4s. S2 khi địch bị chậm, bị choáng hoặc cách trên 5 đv.
- **Chiêu phụ trước, S3 sau** khi bị áp sát. S3 không nhảy ra mép.
- **S4:** xa trên 8 đv thì choáng lâu hơn; dùng để kết liễu hoặc ngắt chiêu tụ.
- **Cấm:** tụ S2 khi địch trong 3 đv; đứng yên bắn khi địch đang lao tới.

**👁 Gặp Elara**
- Bị Nhắm Chuẩn *(vòng ngắm lá trên đầu)*: chạy xa không thoát, phải **nấp cột** 4s.
- Đòn nhỏ trước để lấy lượt né, hoặc dùng chiêu có choáng.
- Cận chiến: đi zích zắc, giữ chiêu lao cho tới khi S3 và chiêu phụ đã dùng.
- Thấy quỳ gối kéo cung: bước ngang hoặc nấp cột.
- Ép vào góc, đừng đuổi thẳng.

### ROXIE & T-ZERO
**🤖 Tự chơi**
- **Luôn nhặt bánh răng**, kể cả khi đã giữ đủ 10, vì còn tính vào Hợp Kim. P khi có từ 4 cái trong 6 đv.
- **Dành bánh răng:** S4 sắp hồi trong 8s thì giữ lại 3 cái, không đặt thêm ụ.
- **Đặt ụ** thành tam giác, cách nhau 2–3 đv, Roxie đứng sau. Boom sau cùng, khi địch đã trong tầm từ 2 ụ.
- **S3 là *Thoát*,** dùng cả khi đang bị choáng.
- **Gọi robot** khi máu Roxie **từ 60% trở xuống** hoặc địch vừa mở chuỗi: giá tính theo máu lúc lên, nên lên lúc máu thấp thì mất ít, nhưng **không** lên khi địch vẫn còn chiêu cuối và Roxie dưới 20%. Khi lái chưa có Gatling thì lao tới; có Gatling thì giữ 4–6 đv.
- **Robot sắp nổ:** quay lưng về phía có ụ hoặc đồng đội, để bật ra chỗ an toàn. S3 phải sẵn sàng. Tự Hủy khi robot dưới 15% máu và địch trong 3 đv.
- **Vừa rơi khỏi robot:** S3 ngay, tránh giao tranh 3s.
- **Siêu Chiến Cơ:** bay trên vực để cận chiến không với tới, Pháo Vệ Tinh khi địch đang choáng.
- **Nhánh:** cần chọn nhánh cấp 12 mới mở mốc 35 và 40.
- **Cấm:** đi nhặt bánh răng sát mép vực hoặc sát chân địch.

**👁 Gặp Roxie**
- Ép ngay từ đầu trận, giẫm bánh răng khi tiện đường. Càng về hiệp cuối càng khó thắng.
- Phá ụ nếu dưới 3 đòn; từ 3 Hợp Kim ụ chết thì nổ, đánh từ ngoài 2 đv. Bị Khóa Mục Tiêu: chạy ra khỏi tầm ụ trong 4s.
- Robot: giữ chiêu mạnh cho **sau khi Roxie bật ra**, lúc đó Roxie chỉ còn 20% máu, chậm và yếu 3s.
