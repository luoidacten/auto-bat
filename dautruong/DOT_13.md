# ĐỢT 13 — Antony, Cassia

> Tài liệu ý tưởng, **không có code**. File này có đủ: chỉ số, chiêu, luật chạy từng bước, nhánh, hoạt ảnh, ngoại hình, cách AI chơi, bài thử.
> **Cách đọc số:** `70→210` là cấp chiêu 1 tới 5, tăng đều. `200/300/400` là chiêu cuối cấp 1/2/3. `30 +7/cấp` nhân với cấp tướng. "Hồi 7→5 · 40" là hồi chiêu giây và mana. SMVL = sát thương vật lý, SMPT = sức mạnh phép. 1 đv = bề ngang một tướng. Khiên = giáp ảo.
> Quãng đẩy cố định theo chiêu, không phụ thuộc máu; đánh thường không đẩy. Rớt vực là chết ngay, không gì cứu được.
> Mọi con số là khởi điểm, chưa đấu thử.

| Tướng | Vai trò | Máu | SMVL | Giáp | Kháng phép | Tốc đánh | Tốc chạy | Tầm | Tài nguyên | Màu |
|---|---|---|---|---|---|---|---|---|---|---|
| **Antony** | Pháp Sư Dồn Dame | 1420 +160 | 53 +2.8 | 25 +3.6 | 30 +1.5 | 0.66 +1.8% | 3.4 | 5.2 | Thủy Kim 100 | `#c4d0de` |
| **Cassia** | Đấu Sĩ PT | 1550 +170 | 54 +2.9 | 28 +3.8 | 31 +1.8 | 0.68 +2.5% | 3.45 | 2.2 | Bể Máu | `#b3122e` |

---

## 1. ANTONY — Kẻ Uốn Nắn Kim Loại
*Kim loại trên đời đều nghe lời một người. Antony không vung tay, không chạy, không nhìn lại: chỉ búng một cái, thứ đang chảy hóa thành lưỡi gươm, thứ đang đứng sừng sững tan ra và chảy về dưới chân.*

> **Cách chơi trong ba câu:** ba chiêu đều tung ra **kim loại Lỏng**, chưa đau lắm. Bấm **P (Búng Tay)** thì mọi khối **Lỏng hóa Rắn**, đó mới là đòn thật. Búng lần nữa thì khối **Rắn tan thành Lỏng chảy về** Antony, cắt qua mọi kẻ trên đường.

### Thủy Kim — tài nguyên thay cho mana
- Tối đa **100**, đầu hiệp đầy. Hiện bằng dải bạc lượn quanh người: càng nhiều càng dày.
- Tự hồi **4 mỗi giây**. Dùng chiêu thì tiêu, vì chính số kim loại đó nằm ra sân.
- **Thu về bằng Búng Tay: lấy lại 100%** số đã tiêu cho khối đó. **Để tự tan: chỉ lấy lại 50%.** Khối bị địch đập vỡ: mất hết.

### Nội tại
| Nội tại | Tác dụng |
|---|---|
| **Kim Loại Biết Cúi Đầu** | Giáp của địch nghe lời Antony: mỗi lần kim loại **hóa Rắn trúng tướng**, gây thêm sát thương phép bằng **20% giáp của địch**, tối đa 60. Mặc càng nhiều sắt càng đau |
| **Không Đáng Bận Tâm** | Mỗi **8s**, viên đạn bay đầu tiên của địch tới gần Antony **khựng lại, chảy ra và nhập vào dải bạc**: không gây sát thương, Antony nhận 10 Thủy Kim. Không chặn chiêu cuối và tia chiếu |
| **Ung Dung** | **4s không trúng chiêu nào của địch** thì vào trạng thái Ung Dung: +6% tốc chạy, và lần Búng Tay kế có phần hóa Rắn **+20% sát thương**. Trúng một chiêu là mất. Đánh thường không làm mất: thứ đó không đáng để ý |
| **Đòn Phép** | Đòn thường kế sau khi dùng chiêu (mỗi 2s): 25 +5/cấp +40% SMPT. Địch đang có kim loại bám trên người: ×1.3 |

### Chiêu phụ — Búng Tay
| Ô | Hồi | Tác dụng |
|---|---|---|
| P | 4 | Mọi khối kim loại của Antony trên sân đổi trạng thái **cùng một lúc: Lỏng → Rắn, Rắn → Lỏng rồi chảy về**. Không tốn Thủy Kim. Vừa đi vừa búng được |

Một cái búng làm được cả hai việc: khối cũ đang Rắn thì tan và chảy về, khối mới đang Lỏng thì cứng lại. Người chơi giỏi luôn để hai khối **lệch nhịp** để mỗi lần búng đều có một đòn cứng và một đòn chảy.

**Vòng đời của một khối:** Lỏng *(tối đa 5s)* → búng → Rắn *(tối đa 4s)* → búng → chảy về, hết. Không quay lại Rắn lần hai.

### Ba chiêu, mỗi chiêu ba nhịp
| Ô | Hồi | Thủy Kim | Lượt |
|---|---|---|---|
| **S1 Dòng Ngân** | 6→4.5s mỗi lượt | 20 | 2 |
| **S2 Đóa Kim** | 11→8s | 30 | 1 |
| **S3 Gót Bạc** | 13→10s | 25 | 1 |

**S1 — Dòng Ngân.** Phẩy hai ngón tay, một dòng bạc chảy sát mặt đất.
| Nhịp | Tác dụng |
|---|---|
| 💧 **Lỏng** | Chảy 7 đv, rộng 0.8 đv, tự uốn nhẹ theo địch *(bẻ tối đa 35°)*, xuyên qua người: 25→70 +25% SMPT. Để lại **vệt bạc** dọc đường đi. Địch trúng thì bị **Bám Kim** 4s: chậm 15% |
| 🗡 **Rắn** | Vệt bạc dựng thành hàng gai, kim loại bám trên người địch cũng đóng cứng: 40→105 +40% SMPT, **trói 0.5s** |
| ↩ **Chảy về** | Gai tan, chảy về Antony trong 0.6s: 15→35 +15% SMPT lên kẻ trên đường, chậm 30% 1s |

**S2 — Đóa Kim.** Buông một giọt kim loại lớn xuống chỗ chọn.
| Nhịp | Tác dụng |
|---|---|
| 💧 **Lỏng** | Rơi trong 6 đv sau 0.5s, loang thành vũng bán kính 1.8 đv: 15→40 +15% SMPT, đứng trong vũng chậm 25% |
| 🌸 **Rắn** | Cánh hoa kim loại khép từ ngoài vào giữa trong 0.25s: 60→170 +65% SMPT, kẻ ở trong 1 đv giữa vũng **choáng 0.7s**. Đóa hoa cứng đứng lại, bán kính 0.9 đv: **là một bức tường**, chặn đường và chặn đạn |
| ↩ **Chảy về** | Hoa sụp xuống thành sóng: 10→30 +10% SMPT, **kéo địch quanh hoa 1 đv** về phía Antony |

**S3 — Gót Bạc.** Không chạy. Mặt đất tự chảy đưa Antony đi.
| Nhịp | Tác dụng |
|---|---|
| 💧 **Lỏng** | Đứng trên dải bạc trượt 4 đv trong 0.5s, không bị làm chậm. Dải bạc nằm lại sau lưng. Qua được khoảng vực nếu chỗ đáp có sàn. Antony đi trên bạc Lỏng của mình: +20% tốc chạy |
| 🪞 **Rắn** | Dải bạc vút lên thành **tấm rèm kim loại** dài 4 đv, cao quá đầu: chặn đường, chặn đạn. Kẻ đang đứng trên dải: 40→110 +35% SMPT, **đẩy 1.5 đv** sang phía nó đang đứng |
| ↩ **Chảy về** | Rèm buông xuống, quấn quanh người thành **khiên**: 40→140 +35% SMPT +3% máu tối đa, 3s |

### S4 — Vạn Kim Triều Bái
| Hồi · Thủy Kim | Tác dụng |
|---|---|
| 100/85/70 · 0 | Ngửa một bàn tay lên trong 0.6s. **Biển bạc** loang từ chân Antony ra bán kính 6 đv trong 1s, đi theo Antony, kéo dài tối đa **4s**. Bấm S4 lần nữa để **đóng cứng cả biển** |

**Khi biển còn Lỏng:**
- Áo giáp và vũ khí của địch trong biển mềm ra: **giáp và kháng phép −20%**, đánh thường của chúng **−30% sát thương**, chậm 25%.
- Antony nhận **ít hơn 25%** sát thương. S1, S2, S3 không tốn Thủy Kim. P hồi chỉ còn **1.5s**.

**Khi bấm lần hai:** chọn một điểm trong biển, vòng báo hiện **0.8s**, rồi cả biển hóa Rắn trong một nhịp.
| Phần | Tác dụng |
|---|---|
| **Mặt biển cứng lại** | Mọi địch còn trong biển: 180/270/360 +58% SMPT |
| **Đỉnh Kim** | Tháp kim loại mọc lên ở điểm đã chọn, bán kính 1.6 đv: **thêm** 270/405/540 +87% SMPT, **choáng 1.2s** |

- **Đỉnh Kim trúng tướng:** biển rút về, Antony đầy 100 Thủy Kim, vào Ung Dung ngay, S1 đầy lượt.
- **Đỉnh Kim trượt:** mất mặt. Ung Dung không trở lại trong 8s, và không lấy lại được Thủy Kim.

### Chuỗi mẫu
| Chuỗi | Các bước |
|---|---|
| **Vào trận** | S1 trúng *(Bám Kim)* → đòn thường → P: gai trói → S2 thả lên người đang bị trói → chờ P → P: hoa khép, gai cũ chảy về |
| **Lệch nhịp** | S1 → P *(gai)* → S1 lượt hai và S2 → P: gai cũ chảy về, dòng mới và hoa cùng đóng cứng |
| **Thoát thân** | S3 lướt đi → P: rèm chặn kẻ đuổi → P: rèm thành khiên |
| **Đẩy xuống vực** | S3 lướt **sát qua** địch đang đứng gần mép, dải bạc nằm dưới chân nó → P: rèm hất nó 1.5 đv |
| **Kết thúc** | S4 → S1 → P *(trói)* → bấm S4 lần hai, đặt Đỉnh Kim ngay kẻ bị trói |

### Luật chạy
1. **Một khối chỉ đổi trạng thái một lần cho mỗi cái búng.** Tính trạng thái của mọi khối ngay lúc bấm, rồi đổi tất cả cùng lúc.
2. Dòng S1 đang chảy, giọt S2 đang rơi, dải S3 đang trượt mà bị búng: khối đó **ghi nhớ** và hóa Rắn ngay khi chảy xong, chạm đất hoặc trượt xong. S1, S2, S3 không cắt được bằng búng.
3. P không có khối nào để đổi: không cho bấm, không mất hồi. P bị câm lặng và choáng chặn, bị trói thì vẫn búng được.
4. **Bám Kim** thuộc về dòng S1 đã tạo ra nó. Địch đứng trên vệt bạc và cũng đang bị bám của cùng một dòng: chỉ chịu một lần sát thương Rắn. Hai dòng S1 khác nhau thì chịu cả hai.
5. **Trói của S1** lên một địch: tối đa 1 lần mỗi 3s. Trong thời gian đó dòng thứ hai chỉ gây sát thương.
6. **Hết giờ:** khối Lỏng quá 5s hoặc khối Rắn quá 4s thì tự tan, trả 50% Thủy Kim, không gây gì.
7. **Chảy về:** đi đường thẳng từ khối tới chỗ Antony **đang đứng**, cập nhật theo bước đi. Mỗi khối trúng mỗi địch một lần. Đi xuyên qua cột và khối khác. Thủy Kim, khiên của S3 nhận khi dòng **chạm tới Antony**.
8. **Khối Rắn của S2 và S3 có độ bền:** chịu **3 đòn thường** hoặc **1 chiêu** của địch thì vỡ, không trả Thủy Kim. Gai S1 không chặn đường và không đập được.
9. Khối Rắn không mọc đè lên người: kẻ đứng đúng chỗ hoa S2 bị dạt ra mép hoa, không tính là đẩy. Antony và đồng đội đi xuyên qua khối Rắn, đạn của phe mình cũng xuyên qua. Địch bị đẩy vào khối Rắn thì tính là **đập tường**.
10. Dòng S1 và dải S3 dừng ở tường. S1 dừng ở mép vực. Dải S3 trượt qua vực thì chỉ phần nằm trên sàn được giữ lại. Chỗ đáp không có sàn: lướt dừng ở mép.
11. **Rèm S3 đẩy** địch vuông góc với dải, về phía tâm người nó đang lệch; đúng chính giữa thì về phía xa Antony. Đẩy xuống vực được.
12. **Không Đáng Bận Tâm:** chỉ xét đạn **sẽ trúng Antony** khi còn cách 1.5 đv. Đạn chùm thì chặn một viên. Nếu đang có khối Rắn đỡ thay thì không tốn lượt chặn.
13. **Ung Dung** tính cả chiêu đánh vào khiên. Chiêu bị chặn, bị né thì không làm mất. Mất rồi đếm lại 4s từ đầu. Thưởng 20% áp cho toàn bộ khối hóa Rắn trong một cái búng; biển của S4 không hưởng.
14. **Biển bạc:**
    - Bị choáng trong 0.6s ngửa tay: hủy, hoàn nửa hồi. Biển đã loang rồi thì khống chế không làm mất biển.
    - Chưa bấm lần hai mà hết 4s: tự đóng cứng, Đỉnh Kim mọc ở địch gần nhất trong biển, vẫn báo 0.8s.
    - Trong 0.8s báo, biển **đứng yên**, không đi theo Antony nữa. Mép biển cứng dần từ ngoài vào để địch thấy. Kẻ ra khỏi biển trước khi hết 0.8s thì không trúng gì.
    - Các khối S1–S3 trong biển vẫn là khối riêng, vẫn cần P để đổi trạng thái.
    - Kẻ đang bay hoặc không thể chọn làm mục tiêu lúc biển đóng: không trúng.
    - Khối đặt miễn phí trong biển khi thu về không trả Thủy Kim.
    - Antony chết: biển và mọi khối tan ngay.
15. **Trần khống chế:** trói và choáng từ Antony lên một địch cộng lại tối đa **2.5s trong mỗi 6s**. Vượt thì đổi thành chậm 30%.
16. **Trang bị:** mana từ trang bị đổi sang Thủy Kim, mỗi 300 mana thành +10 tối đa. Hóa Rắn và Chảy về tính là sát thương của **chính chiêu đó**, không tính là dùng chiêu mới. Búng Tay không tính là dùng chiêu.

| Cấp | Nhánh 1 *(Dòng Chảy: đánh lâu, xoay vòng)* | Nhánh 2 *(Đông Cứng: nổ một nhịp)* | Nhánh 3 *(Khinh Mạn: đứng yên mà thắng)* |
|---|---|---|---|
| **3** | **Nước Vòng:** S1 dài 8.5 đv, tự uốn tối đa 60° | **Đúng Nhịp:** búng trong 1s sau khi khối vừa chạm đất hoặc vừa trúng: khối đó +12% sát thương Rắn | **Chẳng Buồn Né:** chặn đạn hồi 8→6s |
| **6** | **Triều Rút:** mỗi lần búng có khối chảy về tới nơi: hồi 25 +4/cấp +10% SMPT máu | **Hoa Gai:** Đóa Kim lúc hóa Rắn bắn 6 gai dài 1.5 đv quanh hoa: 25 +5/cấp +20% SMPT, mỗi địch trúng một gai | **Nhìn Xuống:** Ung Dung trở lại sau 2.5s |
| **9** | **Dòng Không Dứt:** S1 tích được 3 lượt | **Đông Sâu:** choáng của S2 thành 0.9s; địch choáng nhận thêm 8% sát thương từ Antony trong 2s | **Gương Bạc:** rèm S3 dội đạn về chỗ bắn với 60% sát thương |
| **12** | **Triều Lên Triều Xuống:** dòng chảy về trúng tướng thì **bám lại**, lần búng sau đóng cứng: 50% sát thương Rắn của S1, trói 0.3s | **Kiệt Tác:** một cái búng làm hai khối khác chiêu cùng hóa Rắn trúng một địch: nổ thêm 60 +8/cấp +40% SMPT | **Ta Đứng Đây:** trong biển bạc Antony miễn khống chế, giảm sát thương nhận 25%→40%, nhưng không dùng được S3 |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Một ngón tay gẩy nhẹ, tay kia để sau lưng | Sợi bạc mảnh vút ra rồi tự cuộn về | Vạch sáng mảnh, giọt bạc văng |
| S1 Lỏng | Hai ngón phẩy ngang như gạt bụi | Dòng bạc lượn chữ S sát đất, phản chiếu màu trời | Giọt bạc dính lên vai, tay địch |
| S1 Rắn | — | Gai mọc nối nhau từ gần ra xa trong 0.15s, mặt cắt như pha lê | Khựng vừa, "keng" thanh, trong |
| S2 Lỏng | Lật úp bàn tay, một giọt rơi khỏi đầu ngón | Giọt nở thành vũng gương, gợn ba vòng tròn | — |
| S2 Rắn | — | Tám cánh khép từ ngoài vào, sáng lạnh ở mép | Khựng mạnh, im tiếng 0.1s rồi mới vang |
| S3 | Không nhún, chỉ nghiêng người | Trượt thẳng lưng, tà áo bay sau, bóng in trên dải bạc | Rèm vút lên như lụa bị kéo, đứng sững |
| Chảy về | Ngửa lòng bàn tay | Kim loại mềm ra từ ngọn xuống gốc, chảy về nhập vào dải quanh người | Vệt nước bạc cắt ngang chân địch |
| **P Búng Tay** | Giơ tay ngang vai, 0.05s | Vòng sóng mảnh tỏa cả sân, mọi khối đổi cùng một nhịp | Tiếng búng rõ, mọi âm khác nhỏ đi 0.15s |
| S4 mở | Ngửa một bàn tay, mắt nhìn đối thủ | Biển bạc loang, soi ngược cả sân đấu; giáp địch nhỏ giọt | — |
| S4 đóng | Tay khép lại thành nắm, chậm rãi | Mép biển trắng dần vào trong; Đỉnh Kim mọc như ngọn tháp nhiều mặt | Khựng mạnh nhất, sân đứng hình 0.2s, rồi biển vỡ thành bụi bạc |

**Mọi động tác đều ngắn, tròn và không thừa.** Không gồng, không hét, không vung cả cánh tay. Đòn càng mạnh thì tay càng ít cử động.

### Ngoại hình
**Ba điểm 🔑:** **dải thủy ngân** lượn quanh người như khăn lụa không trọng lượng · áo đuôi tôm đen, dáng rất mảnh và thẳng · **găng bạc** ở một bàn tay, dài tới khuỷu.

| | |
|---|---|
| Khung | Cao 1,9 đv, vai 0,58, eo thon, chân dài; cằm hơi hất |
| Màu | Chủ bạc thủy ngân `#c4d0de` · phụ đen xanh `#171b28` · nhấn xanh thép `#5f7fa6` · tóc đen ánh lam `#20263a` |
| Mặt, tóc | Tóc dài ngang vai buộc thấp, một lọn rủ bên má; mắt xám nhạt, mí hạ nửa chừng |
| Dựng khối | Áo khoác đuôi tôm hai tà 〰, cổ dựng, cúc bạc; quần thẳng, giày gót nhọn |
| Dải thủy ngân | Ống mềm bóng như gương, dài 3 đv lúc đầy, mỏng và ngắn dần theo Thủy Kim. Đầu dải luôn nhỏ ngược lên trên |
| Dưới chân | Vũng gương nhỏ bán kính 0,4; gót giày không chạm đất, cách 0,05 đv |
| Lỏng và Rắn | Lỏng: tròn, bóng, phản chiếu, viền xanh nhạt. Rắn: phẳng, nhiều cạnh, mờ hơn, **viền trắng sáng**. Phải phân biệt được trong một cái liếc |
| Ung Dung | Dải bạc trôi chậm và rộng, mép có ánh sáng. Mất Ung Dung: dải co sát người, một lọn tóc rơi, chân mày nhíu |
| Thấp máu | Dáng vẫn thẳng, nhưng tay sau lưng nắm chặt |

**Điệu bộ:** một tay luôn ở sau lưng; đi bộ, không bao giờ chạy; quay lưng lại khi đòn vừa búng, không nhìn kết quả. Đạn bị chặn thì liếc nó một cái. Thắng: chỉnh cổ tay áo. Thua: vẫn đứng, dải bạc rơi xuống trước, rồi mới quỳ một gối.
**Thoại:** "Sắt thép cũng biết phải cúi trước ai." · "Đừng làm bẩn tay áo ta." · "Đẹp chưa? Đó là lần cuối ngươi thấy."

**🤖 Tự chơi**
- **Giữ cự ly 4–5.5 đv.** Đi bộ ngang, không lao vào. S3 không dùng để đuổi, trừ khi đủ giết hoặc để đặt dải bạc dưới chân địch gần vực.
- **Không búng khi chưa có gì đáng.** Búng khi: khối Lỏng đang chạm hoặc bám địch; hoặc khối Rắn đang nằm giữa địch và Antony; hoặc cần rèm, cần khiên gấp.
- **S1 trước, S2 sau.** Chỉ thả S2 lên địch đang trói, đang chậm, đang ra đòn, hoặc ở chỗ nó buộc phải đi qua. Thả S2 không trúng người thì giữ đó làm bẫy tối đa 5s.
- **Chen một đòn thường** sau mỗi chiêu để ăn Đòn Phép.
- **Thu về trước khi khối tự tan.** Dưới 30 Thủy Kim: ưu tiên búng thu về hơn là tung khối mới.
- **Ung Dung còn thì chờ:** để dành cho cái búng có S2 trúng, đừng phí vào mỗi gai S1.
- **S3 giữ lại** cho lúc bị áp sát dưới 2.5 đv. Đã có rèm chắn thì đứng sau rèm mà đánh.
- **S4** khi địch trong 4.5 đv và còn 35–70% máu, S1 còn ít nhất 1 lượt, P đã hồi. Phải trói hoặc choáng được địch rồi mới bấm lần hai. Địch còn lướt trong tay: ép nó dùng trước. Không trói được thì đặt Đỉnh Kim vào **đường ra** gần nhất của địch.
- S4 thủ: máu dưới 35% mà địch là tướng đánh thường, mở biển để giảm sát thương rồi dùng S3 hai nhịp lấy khiên.
- **Mua đồ:** giày Pháp Sư → Mũ Đại Pháp → Quyền Trượng Hư Không → Nhẫn Bùng Nổ → Sách Vạn Trang; kích hoạt Đồng Hồ Cát. Không cần Cầu Tích Tụ, vì Antony ra chiêu liên tục.
- **Cấm:** búng hai lần liền làm khối vừa Rắn tan ngay, trừ khi cần kéo hoặc cần khiên; đứng cách vực dưới 1.5 đv khi S3 đang hồi; mở S4 khi Thủy Kim đã đầy, chưa dùng chiêu nào và địch còn trên 80% máu.

**🤝 Võ Đài** — Vai Sát thương, phụ Mở. Đóa Kim và rèm S3 chia đôi sân, tách hai địch ra khỏi nhau. Bạn có chiêu đẩy thì đẩy địch vào khối Rắn để đập tường. Cứu bạn: đặt rèm giữa bạn và kẻ đuổi, đồng đội đi xuyên qua được. Biển bạc mở khi bạn đã giữ chân được một địch.
**👁 Gặp Antony** — **Nhìn mặt sàn chứ đừng nhìn Antony.** Vũng và vệt bạc viền xanh là chưa đau: bước ra trước khi nghe tiếng búng. Vừa búng xong là có **4s** an toàn: vào lúc đó. Khối cứng nằm sau lưng bạn sẽ chảy ngược về, nên đừng đứng trên đường thẳng giữa nó và Antony. **Đập vỡ hoa và rèm** (3 đòn thường) là Antony mất hẳn Thủy Kim. **Trúng một chiêu bất kỳ là phá Ung Dung**, nên cứ dùng chiêu nhỏ để chọc. Tướng bắn đạn: thả một viên nhỏ trước để lấy mất lượt chặn. Trong biển bạc: chạy ra mép ngay, giữ lướt cho lúc vòng báo Đỉnh Kim hiện; né được là Antony mất thế trong 8s. Tướng nhiều giáp nên mua thêm kháng phép, vì giáp chỉ làm gai đau hơn.

---

## 2. CASSIA — Ác Quỷ của Máu và Chiến Tranh
*Cô gái ký khế ước với Morvath. Con quỷ không cho phép người mình yêu gục ngã: đổ máu càng nhiều, càng khó giết.*

### Bể Máu
Thanh riêng, thay cho mana. Đầu hiệp bằng 0.

| | |
|---|---|
| **Sức chứa** | Theo cấp chiêu cuối: **50/100/150% máu tối đa**. Chưa học S4: 30% |
| **Nạp** | Đòn thường trúng tướng: 1.5% máu tối đa. S2, S3 trúng tướng: rất nhiều, ghi ở từng chiêu. P: chuyển máu thật thành Bể Máu |
| **Tự hồi** | Rời giao tranh 4s: mỗi giây chuyển 5% máu tối đa từ bể thành máu thật |
| **Gánh giá máu** | Chiêu nào cũng đòi máu. Bể đủ thì **bể trả thay, chỉ tốn một nửa**, và chiêu ra **bản Huyết** mạnh hơn. Bể không đủ thì trừ máu thật, ra bản thường |

### Giá máu và hồi máu
**Chiêu nào cũng mất máu, và chiêu nào trúng tướng cũng hồi lại nhiều hơn phần đã mất.** % đều là máu tối đa của Cassia.

| Chiêu | Giá nếu trừ **máu thật** | Giá nếu **bể gánh** | Trúng tướng thì hồi |
|---|---|---|---|
| S1 | 4% | 2% | **5%**; nhát quét trúng hồi thêm 2% |
| S2 ① | 2% | 1% | **2.5%** |
| S2 ② | 2% | 1% | **2.5%** |
| S2 ③ | 2% | 1% | **3% + 6% máu đã mất** |
| S3 chạm | 4% | 2% | **5%** |
| S3 ném | 4% | 2% | **5%** |
| S3 bấm lại | 0 | 0 | 2% |
| P | 12%, luôn là máu thật, chuyển hết vào bể | — | Trong 4s, đòn hoặc chiêu trúng tướng đầu tiên hồi **14%** |
| S4 | Cái giá là ngọn lửa đốt bể, đốt máu | — | Tiếng gầm trúng tướng hồi **8%** |

- **Luôn lời máu:** với S1, S2, S3 và P, lượng hồi thật sự **không bao giờ dưới 110% số máu thật vừa mất** cho chiêu đó, kể cả khi đang bị giảm hồi máu hoặc sau khi hồi sinh.
- Lượng hồi còn được nội tại Khế Ước nhân lên khi thấp máu.
- **Đánh trượt thì không hồi**, mất luôn phần máu đã trả. Đây là cái giá thật của Cassia.

| Ô | Chiêu | Hồi | Bản thường | 🩸 Bản Huyết thêm |
|---|---|---|---|---|
| NT | **Khế Ước Quỷ Dữ** | — | **Càng thấp máu càng hồi nhiều:** mỗi 1% máu đã mất, hồi máu từ **mọi nguồn** +1%, tối đa +70%. **Đòn Phép:** mỗi đòn thường thêm 8 +1.5/cấp +15% SMPT, hồi 15% phần này. **Không Cho Ngã:** xem bên dưới | — |
| S1 | **Huyết Trảm** | 9→7 | Vung 5 giọt máu hình quạt 5 đv: 35→95 +25% SMPT, chậm 30% 1.5s. **Cùng lúc** hiện vùng báo quạt 100°, 3.5 đv; **1s sau** quét thương: 65→185 +50% SMPT, **choáng 0.7s** | 9 giọt, vùng quét 4.5 đv, +25% sát thương |
| S2 | **Huyết Vũ** | 13→10 | Ba lần bấm, mỗi lần cách nhau tối đa 3s. ① Đâm 3 đv, nhích lên 1.5 đv: 40→110 +30% SMPT. ② Quét tròn 2.5 đv: 45→125 +35% SMPT. ③ Nhảy 3 đv, giẫm xuống 2 đv: 60→170 +45% SMPT, **hất tung 0.6s**. **Nạp bể: 4% / 5% / 8%** | Nhát đó +20% sát thương; lần ③ hồi thêm 30% |
| S3 | **Thương Morvath** | 14→11 | **Chạm:** đâm 3.5 đv: 60→160 +45% SMPT, **choáng 0.6s**, nạp 8%. **Giữ:** vào thế, ném thương 8 đv: 50→140 +40% SMPT, nạp 6%, thương cắm lại. **Bấm lại** trong 3s: lao tới thương, quét tròn 2.5 đv: 50→140 +40% SMPT, **đẩy 2 đv**, nạp 8%, +30% tốc chạy 2s | Đâm và ném xuyên mọi địch, vòng quét 3.2 đv, +20% sát thương |
| S4 | **Tiếng Gọi Chiến Tranh** | 100/85/70 | Hóa **Ác Quỷ Chiến Tranh**, hai kiểu tùy bể đầy hay chưa. Xem bên dưới | — |
| P | **Hiến Tế** | 10 | Tự đâm mình: mất 12% máu tối đa, **chuyển hết vào bể**. 4s: +12% sát thương, +20% tốc chạy, và lần trúng tướng đầu tiên **hồi 14% máu tối đa** | — |

### Không Cho Ngã: hồi sinh một lần mỗi hiệp
Nhận đòn chí tử khi bể còn từ 10% máu tối đa: Morvath đỡ Cassia dậy, **đốt hết Bể Máu** để hồi sinh với lượng máu bằng lượng bể vừa đốt, tối đa **50% máu tối đa**.

**Cái giá tới hết hiệp:** mất hẳn Bể Máu, **khóa S4 và P**, mọi hồi máu **giảm 50%**. S1–S3 chỉ còn bản thường.

### S4 — Ác Quỷ Chiến Tranh
| | 🩸 Bể **đầy** | 💔 Bể **chưa đầy** |
|---|---|---|
| Khoảng yên | **5s** không mất gì | **2s** không mất gì |
| Sau đó | Bể cháy liên tục, **càng lúc càng nhanh**: giây đầu 10% máu tối đa, mỗi giây sau thêm 4% | Tự đốt **5s**: mỗi giây 8% máu tối đa, **trừ bể trước, hết bể thì trừ máu thật** |
| Kết thúc | Khi bể cạn | Khi hết 5s đốt |
| Có chết không | **Không thể bị tiêu diệt** | Địch không giết được, nhưng **tự đốt hết máu thì chết** |
| Lâu nhất | Khoảng 8 / 10 / 12s | 7s |

**Chung cho cả hai kiểu:**
- Hóa thân gầm lên: 280/420/560 +95% SMPT quanh 3.5 đv.
- +15/22/30% sát thương, +20/25/30% tốc chạy, tầm đánh 3 đv. S1–S3 **luôn ra bản Huyết, không mất máu, không tốn bể**, vẫn hồi máu khi trúng, hồi chiêu nhanh hơn 30%.
- **Sát thương nhận vào không trừ máu** mà thành **Nợ Máu**. Khi bắt đầu cháy, mỗi giây cháy thêm 25% số Nợ Máu còn lại. Bị đánh nhiều thì bể cạn nhanh, dạng quỷ hết sớm.
- Trong dạng quỷ, bể **không nạp thêm**. Hết dạng: Nợ Máu còn lại xóa.

### Luật chạy
1. **S1:** Cassia vẫn đi, đánh và dùng chiêu khác trong 1s chờ. Vùng quạt đi theo người; hướng khóa ở **0.3s cuối**. Cassia bị choáng hoặc hất tung lúc này: mất nhát quét. Mỗi địch dính tối đa 2 giọt, giọt thứ hai 40% sát thương.
2. Vì vậy combo chính là **bấm S1 rồi dùng S3 hoặc S2 để áp địch vào vùng quét** đúng lúc nó nổ.
3. **S2:** hồi chiêu tính từ lần bấm cuối, hoặc khi hết 3s chờ. Mỗi lần bấm trả giá và xét bản Huyết riêng. Mỗi lần bấm nạp bể một lần dù trúng mấy người.
4. **S3 chạm và giữ:** giữ quá 0.25s là vào thế ném, giữ tối đa 1.5s, đi chậm 40%. Thương dừng ở **địch đầu tiên**, cắm cạnh chân; trượt thì cắm cuối tầm, hoặc trước tường và mép vực.
5. **Bấm lại S3** không tốn giá, và là bản Huyết nếu lần ném là bản Huyết. **Không có thương trong tay:** Cassia đánh bằng vuốt máu, tầm 1.5, −15% sát thương; S2 không bấm được. S1 vẫn bấm được, nhưng nhát quét chỉ ra nếu thương **đã về tay lúc hết 1s**. Không bấm lại trong 3s thì thương bay về tay.
6. Lao tới thương: không thể cản phá, dừng ở mép vực. Hồi chiêu tính từ lúc thương về tay.
7. **P** không dùng được khi còn dưới 20% máu, nên không tự chết. Bể đầy thì phần dư mất, vẫn được thưởng. Máu mất không qua khiên, không kích phản đòn. Không dùng được trong dạng quỷ.
8. **S4 "đầy"** xét lúc bấm, bể từ 99% sức chứa trở lên. Lấy đà 0.5s không thể cản phá. Hồi chiêu đếm từ lúc **hết dạng**.
9. **Thứ tự mỗi giây khi cháy:** tính lượng cháy + 25% Nợ Máu → trừ khỏi Nợ Máu phần vừa trả → trừ bể → kiểu 💔: phần bể không đủ thì trừ máu thật. Chia thành nhịp 0.25s cho mượt.
10. **Kiểu 💔 tự đốt chết** thì không hồi sinh, vì lúc đó bể đã bằng 0.
11. Trong dạng quỷ vẫn bị choáng, đẩy, kéo. **Rớt vực vẫn chết ngay.** Kết liễu không tác dụng cho tới khi hết dạng.
12. **Giảm hồi máu** của địch chỉ tác động máu thật, không giảm lượng nạp bể. Mức −50% sau hồi sinh nhân riêng với giảm hồi máu của địch.
13. **Hồi sinh:** 1s được bóng quỷ ôm, không nhận sát thương, không làm gì được, không bị đẩy. Xóa hiệu ứng xấu. Đang chờ nhát quét S1 thì mất. Theo luật chung, một đòn chí tử chỉ kích một thứ cứu mạng, nội tại này trước trang bị.
14. Máu tối đa đổi giữa hiệp thì sức chứa đổi theo, giữ nguyên **số** máu đang có trong bể.
15. **Trả giá máu, theo thứ tự:** lúc đòn bắt đầu tung *(bị ngắt khi lấy đà thì không mất gì)* → bể có đủ giá "bể gánh" không? Đủ: trừ bể, ra bản Huyết. Không đủ: **không trừ lẻ bể**, trừ toàn bộ giá vào máu thật, ra bản thường.
16. Giá máu trừ thẳng vào máu, không qua khiên, không kích phản đòn, không tính là bị đánh. **Không bao giờ tự giết:** thiếu máu thì chỉ trừ tới còn 1% máu tối đa.
17. **Hồi khi trúng:** mỗi lần bấm chỉ hồi một lần, dù trúng mấy tướng. S1 hồi 5% ngay khi giọt máu **hoặc** nhát quét trúng, cái nào tới trước; nhát quét trúng thì cộng thêm 2%. Trúng lính, ảo ảnh, vật triệu hồi: không hồi.
18. **Tính lượng hồi:** % ghi ở bảng × (1 + thưởng Khế Ước) × giảm hồi máu của địch × mức sau hồi sinh → so với 110% máu thật đã mất của lần bấm đó → lấy số **lớn hơn**. Bể gánh thì máu thật mất là 0, nên không cần so.
19. Thưởng Khế Ước tính theo máu **sau khi đã trả giá**.
20. Trong 5s tự đốt của kiểu 💔, máu hồi vẫn vào máu thật, nên đánh trúng liên tục thì bù được phần lớn ngọn lửa.

| Cấp | Nhánh 1 *(Khế Ước)* | Nhánh 2 *(Chiến Tranh)* | Nhánh 3 *(Morvath)* |
|---|---|---|---|
| **3** | **Máu Đặc:** đòn thường nạp 2.5% thay vì 1.5% | **Mưa Máu:** giọt máu S1 chậm 45% | **Vết Cắt Sâu:** P chuyển vào bể gấp 1.3 lần máu mất |
| **6** | **Uống Cạn:** lần ③ của S2 hồi thêm 4% máu tối đa mỗi tướng trúng | **Thương Dài:** S3 ném xa 10 đv, choáng 0.4s khi trúng | **Mùi Máu:** địch dưới 40% máu thì Cassia +15% tốc chạy về phía họ |
| **9** | **Yêu Thương Méo Mó:** hồi sinh thì chỉ bị giảm hồi máu 25% | **Tử Chiến:** quét S1 trúng kẻ đang bị khống chế +35% sát thương | **Quỷ Đói:** trong dạng quỷ, mỗi chiêu trúng tướng trả bớt 5% máu tối đa Nợ Máu |
| **12** | **Không Rời Nhau:** hồi sinh thì **không khóa P**, và còn bể sức chứa 30% | **Vũ Điệu Bất Tận:** S2 đủ ba lần trúng thì bấm được lần ④: quét tròn 3.5 đv, 90→210 +50% SMPT | **Chân Thân:** kiểu bể đầy yên 7s, thân to hơn 20%, S2 ③ rộng gấp rưỡi; đổi lại sau khi hết dạng bị chậm 25% 3s |

| Hoạt ảnh | Lấy đà | Tung | Trúng |
|---|---|---|---|
| Đánh thường | Xoay cán thương trên cổ tay | Đâm → quét → bổ, vệt đỏ sẫm | Giọt máu bay ngược về bình máu bên hông |
| S1 | Rạch lòng bàn tay | Hàng giọt máu bắn ra; sàn hiện quạt đỏ đầy dần trong 1s | Quét thương một nét lớn, khựng mạnh |
| S2 | Hạ thấp thương | ① nét thẳng ② vòng tròn máu ③ nhảy cao, bóng quỷ giẫm cùng | Sàn nứt, máu bắn thành vòng hoa rồi chảy về người |
| S3 chạm | Kéo thương ra sau | Đâm một nhát, đầu thương nở gai máu | Chớp đỏ |
| S3 giữ | Ngửa người, thương rung | Thương bay kéo sợi máu nối với tay; Cassia lao theo sợi máu | Vòng quét, địch văng ra |
| P | Đảo ngược thương | Tự đâm vào sườn, mặt cười | Máu cuộn thành dải vào bình |
| Hồi sinh | Gục xuống, im tiếng 0.3s | Hai cánh tay quỷ từ dưới sàn đỡ dậy: "Chưa được chết." | Bình máu vỡ tan, từ đó người nhợt nhạt |
| S4 | Tiếng tim đập, sân tối đi | Bóng Morvath sau lưng ôm trùm rồi **nhập vào** Cassia | Sóng đỏ quét sàn, gầm chồng hai giọng |
| Đang cháy | — | Viền người cháy đỏ, càng gần cạn càng trắng | Hết: lớp quỷ nứt vỡ, Cassia quỳ một gối |

### Ngoại hình
**Ba điểm 🔑:** thương dài hai ngạnh cong như sừng · **bình máu thủy tinh** lớn sau hông, mực máu dâng đúng theo Bể Máu · **bóng Morvath** một sừng, hai mắt sáng, luôn ở sau lưng.

| | |
|---|---|
| Khung | Cao 1,78 đv, vai 0,58, dáng khỏe, đứng chân trước chân sau |
| Màu | Chủ đỏ máu `#b3122e` · phụ thép đen `#1d1a22` · nhấn trắng xương `#e9e2d4` · tóc tro bạc `#b9b2bd` |
| Dựng khối | Giáp nhẹ kín thân ghép mảng vát; váy giáp 4 tấm tới gối; khăn choàng chiến rách 〰; tóc dài buộc lệch 〰; tay trái quấn băng |
| Thương | Dài 2,3 đv, cán đen, đầu bản rộng đỏ sẫm |
| Bóng Morvath | Mảng phẳng đen đỏ, cao 2,6 đv, mờ 35%. Bể càng đầy bóng càng rõ; Cassia thấp máu thì bóng cúi xuống che |
| **Dạng quỷ** | Cao 2,25 đv, giáp xương trắng mọc trên vai và tay, **một sừng**, mắt đỏ không tròng, hai cánh tay quỷ lơ lửng sau lưng làm theo mọi động tác, thương thành hai màu đỏ trắng, dấu chân máu |
| **Sau hồi sinh** | Bình vỡ, bóng Morvath biến mất, màu nhạt 25% |

**Điệu bộ:** đi thong thả, kéo lê thương; nghiêng đầu nghe con quỷ nói. Thoại: "Thêm nữa đi.", Morvath: "Chưa được chết."
**Đừng nhầm với** Khan (đại kiếm, tóc lửa dựng), Kurena (giáo xích), Dracula (áo choàng dơi): Cassia có bình máu và bóng quỷ một sừng.

**🤖 Tự chơi**
- **Chuỗi chính:** S1 → S3 chạm *(choáng giữ địch trong vùng quạt)* → quét S1 nổ → S2 ①②③. Mỗi vòng nạp vào bể khoảng 25% máu tối đa.
- **Địch ở 5–8 đv:** S3 giữ, ném thương → bấm S1 → bấm lại S3 lao tới. Phải bấm lại S3 **trước khi** hết 1s của S1, để thương về tay kịp cho nhát quét.
- **S3 bấm lại** ưu tiên đứng **phía trong**, để đẩy địch ra tường hoặc vực.
- **Chỉ dùng chiêu khi gần chắc trúng**, vì trượt là mất máu không. Bể gánh được thì thoải mái hơn. Dưới 25% máu: vẫn nên đánh chiêu chắc trúng, vì lúc đó hồi mạnh nhất; ưu tiên S3 chạm rồi S2 lên địch đang choáng.
- **P** khi trên 50% máu và bể sắp đầy, hoặc ngay trước chuỗi chính, khi địch đã trong tầm để kịp lấy lại 14% trong 4s. Bể vừa đủ đầy nhờ P thì bấm S4 ngay.
- **S4 kiểu đầy:** khi địch trong 5 đv và Cassia dưới 60% máu, hoặc địch vừa tung chiêu cuối. Không để tới lúc sắp chết mới bấm.
- **S4 kiểu chưa đầy:** chỉ khi máu thật + bể **trên 55% máu tối đa**, và địch dưới 35% máu hoặc cần chịu một chiêu cuối. Đang cháy máu thật mà còn dưới 15%: đánh mọi chiêu chắc trúng để hồi.
- **Đã hồi sinh:** chơi như đấu sĩ thường, giữ S3 để rút.
- **Cấm:** P khi dưới 35% máu, trừ khi nó làm đầy bể; S4 khi đang đứng cách vực dưới 3 đv mà địch còn chiêu đẩy; dùng S4 chỉ để đuổi.

**🤝 Võ Đài** — Vai Mở. Hóa quỷ rồi đứng chịu đòn thay bạn. Bạn hỗ trợ nên hồi cho Cassia lúc thấp máu, khi đó mọi hồi máu mạnh hơn tới 70%.
**👁 Gặp Cassia** — **Nhìn bình máu.** Sắp đầy thì lùi, đừng để ba nhát S2 trúng. **Né được chiêu là Cassia mất máu thật**, nên lướt và bước ngang đáng giá hơn đỡ đòn. Quạt đỏ trên sàn: có 1s để bước ra. Đánh sớm khi bể còn dưới 10%: lúc đó Cassia **không hồi sinh được**. Hóa quỷ thì **chạy, thả diều hoặc đẩy xuống vực**; phải đứng lại thì cứ đánh, vì Nợ Máu làm bể cạn nhanh hơn. Sau hồi sinh: dồn hết, khi đó không còn đường lùi nào. Mang giảm hồi máu.

---

## 3. Bài thử
**Antony**
1. S1 trúng địch, bấm P: gai và kim loại bám đóng cứng, địch chịu đúng **một** lần sát thương Rắn, trói 0.5s. Bấm P lần nữa: gai chảy về, Thủy Kim nhận lại 20.
2. Để dòng S1 tự tan: nhận lại 10. Đóa Kim Rắn bị đánh 3 đòn thường: vỡ, nhận lại 0.
3. S1 → P → S1 lượt hai → P: dòng cũ chảy về và dòng mới hóa Rắn **trong cùng một nhịp**.
4. Bấm P khi giọt S2 còn đang rơi: hoa khép ngay sau khi chạm đất, P chỉ mất một lần hồi.
5. S1 cấp 5, 200 SMPT, trúng đủ ba nhịp vào địch 0 giáp 0 kháng phép, không Ung Dung: 120 + 185 + 65 = 370. Địch 100 giáp, 0 kháng phép: thêm 20.
6. Hai dòng S1 cùng đóng cứng lên một địch: hai lần sát thương, một lần trói.
7. Địch bắn 2 viên cách nhau 1s: viên đầu tan và cho 10 Thủy Kim, viên sau trúng. Chiêu cuối bay tới: không chặn.
8. Bị đánh thường liên tục 4s, không trúng chiêu: vẫn vào Ung Dung. Trúng một chiêu khi đang có khiên: mất Ung Dung.
9. S3 lướt qua khoảng vực 2 đv có sàn bên kia: qua được. Bên kia không có sàn: dừng ở mép.
10. Địch đứng trên dải S3 cách vực 1 đv, búng: bị đẩy 1.5 đv và rơi. Địch bị đẩy vào Đóa Kim Rắn: tính đập tường.
11. S4 cấp 3, 200 SMPT, đứng giữa Đỉnh Kim, địch 0 kháng phép: 476 + 714 = 1190. Bước ra khỏi biển trong 0.8s: 0 sát thương.
12. S4 không bấm lần hai: sau 4s tự đóng, vẫn báo 0.8s. Đỉnh Kim trượt: 8s sau mới có thể vào lại Ung Dung.
13. Hỏi 5 người chưa đọc tài liệu: chỉ nhìn ảnh chụp sân, ít nhất 4 người nói đúng khối nào đang Lỏng, khối nào đang Rắn.

**Cassia**
14. Bể 1%, bấm S1: bể vẫn 1%, máu thật mất 4%, ra bản thường. Bể 10%, bấm S1: bể còn 8%, máu thật không mất, ra bản Huyết.
15. Máu tối đa 3000, bể 0, đang bị giảm hồi máu 60%, đầy máu, S1 giọt trúng và nhát quét trượt: mất 120, hồi 132 *(mức sàn 110%, không phải 62)*. Trượt hết: mất 120, hồi 0.
16. Còn 2% máu, bể 0, bấm S1: còn 1% máu, không chết.
17. Chưa bị ai đánh, bấm S4 với bể đầy cấp 1/2/3: hết dạng sau khoảng 8.4 / 10.3 / 11.9s. Bị đánh nhiều: hết sớm hơn.
18. S4 kiểu chưa đầy với 30% máu, bể 0, không trúng ai: chết vì tự đốt ở khoảng giây thứ 6.
19. Chết khi bể 40%: hồi sinh với 40% máu tối đa; S4 và P khóa tới hết hiệp. Chết lần nữa: chết hẳn.
20. Chết khi bể 5%: chết hẳn. Bị đẩy xuống vực khi bể đầy hoặc khi đang hóa quỷ: chết hẳn.
21. Ném thương rồi bấm S2: bị từ chối. Bấm lại S3: lao tới, đẩy đúng 2 đv.
22. Cassia đang hóa quỷ trong Vương Quốc của Aurelion (`DOT_15.md`), máu 8%: chưa bị phán quyết. Hết dạng: bị phán quyết ngay, bể đã cạn nên không hồi sinh.

**Trận đấu**
23. AI cầm Antony: trong 10 hiệp, ít nhất 70% số lần búng có một khối chạm địch hoặc một khối thu về; không lần nào búng khi sân trống.
24. Đấu mỗi tướng 50 trận với 6 tướng mẫu, báo tỉ lệ thắng và thời gian trung bình mỗi hiệp.
