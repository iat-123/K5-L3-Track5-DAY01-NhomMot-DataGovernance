# Báo cáo nhóm · Mổ xẻ một sự cố

- **Nhóm:** NhomMot (làm cá nhân, đã được lab coach đồng ý)
- **Thành viên:** Trần Văn Tài (2A202603506)
- **Ca được giao:** Mars Climate Orbiter

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** Tàu MCO bị mất vì chưa ai quyết định rằng file của nhà thầu phải được đối chiếu với đặc tả giao tiếp trước khi dùng. Đặc tả yêu cầu hệ mét nhưng file xuất theo đơn vị Anh, và bất thường thấy từ 4/1999 chỉ nằm trong email.
- **Con số đáng chú ý nhất:** mất tàu khoảng 125 triệu USD. Lỗi có từ 12/1998, 4 tháng sau mới có người thấy, rồi thêm 5 tháng không ai xử lý.
- **Đề nghị:** Quản lý dự án MCO phê duyệt Thẻ 1 (kiểm tra file theo đặc tả) trước lần nhận file tiếp theo, chậm nhất trước khi MPL hạ cánh 3/12/1999.

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| Từ 11/12/1998 (ngày phóng) | Lỗi bắt đầu: dữ liệu không đồng nhất đơn vị. Phần mềm mặt đất xuất theo đơn vị Anh, trong khi đặc tả giao tiếp yêu cầu hệ mét (SI) | Nhà thầu làm phần mềm mặt đất | Chính: [thông cáo JPL 30/9/1999](https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/) ("one team used English units ... while the other used metric units"). Phụ: mars-climate-orbiter.md, dòng 3; báo cáo NASA tr. 6 và tr. 18 |
| 4/1999 | Được phát hiện: có người thấy bất thường, trao đổi với nhau qua email | Nhóm điều hướng vận hành (operations navigation team), trao đổi email với nhà thầu | mars-climate-orbiter.md, dòng 3; báo cáo NASA tr. 18 |
| Không có | Không được xử lý: chỉ trao đổi qua email, không tính là xử lý. Vấn đề không vào quy trình xử lý bất thường chính thức | Không ai | Chính: [thông cáo NASA 99-134, 10/11/1999](https://nssdc.gsfc.nasa.gov/planetary/text/mco_pr_19991110.txt) (yếu tố góp phần: "the process of filing formal anomaly reports"). Phụ: mars-climate-orbiter.md, dòng 3 |
| 23/9/1999 | Tàu bị mất | Đội điều khiển bay ở JPL và Lockheed Martin không bắt lại được tín hiệu khi tàu ra khỏi phía sau sao Hỏa lúc vào quỹ đạo | Chính: [tin NSSDC/NASA 23/9/1999](https://nssdc.gsfc.nasa.gov/planetary/news/mco_19990923.html). Phụ: mars-climate-orbiter.md, dòng 3; báo cáo NASA tr. 6 |
| 10/11/1999 | Ban điều tra công bố kết luận | Ban điều tra sự cố (Mishap Investigation Board) | Chính: [thông cáo NASA 99-134, 10/11/1999](https://nssdc.gsfc.nasa.gov/planetary/text/mco_pr_19991110.txt). Phụ: mars-climate-orbiter.md, dòng 5 |

**Thời gian phát hiện:** khoảng 4 tháng, từ lúc lỗi bắt đầu (11/12/1998) đến lúc thấy bất thường (4/1999).

**Thời gian không xử lý:** khoảng 5 tháng, từ lúc thấy bất thường (4/1999) đến lúc tàu mất (23/9/1999).

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Dữ liệu dùng đơn vị không thống nhất; lỗi đã được phát hiện nhưng kéo dài 5 tháng mà không ai xử lý, khiến tàu bị mất ngày 23/9/1999 | Chính: [thông cáo JPL 30/9/1999](https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/); [tin NSSDC/NASA 23/9/1999](https://nssdc.gsfc.nasa.gov/planetary/news/mco_19990923.html). Phụ: mars-climate-orbiter.md, dòng 3; báo cáo NASA tr. 6 và tr. 18 |
| 2 | Lỗi gì tồn tại? | Dữ liệu không đồng nhất đơn vị: phần mềm mặt đất của nhà thầu xuất theo đơn vị Anh (lbf·s), trong khi đặc tả giao tiếp yêu cầu hệ mét (N·s). Lỗi có từ 11/12/1998 | Chính: [thông cáo JPL 30/9/1999](https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/). Phụ: mars-climate-orbiter.md, dòng 3; báo cáo NASA tr. 6 và tr. 18 |
| 3 | Ai đã thấy, khi nào? | Nhóm điều hướng vận hành thấy dữ liệu bất thường từ 4/1999, trong vòng một tuần sau khi bắt đầu dùng file. Họ chỉ trao đổi email với nhà thầu, vấn đề không vào quy trình xử lý bất thường chính thức | mars-climate-orbiter.md, dòng 3; báo cáo NASA tr. 18 |
| 4 | Quyết định nào đã không được ra? | Chưa ai quyết định rằng file nhà thầu gửi phải được xem xét, đối chiếu với đặc tả giao tiếp (đơn vị, định dạng) trước khi đưa vào dùng. Đặc tả có yêu cầu hệ mét nhưng không ai kiểm tra việc tuân thủ | mars-climate-orbiter.md, dòng 3; báo cáo NASA tr. 16 ("The SIS, which was not followed, defines both the format and units...") |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | Owner: Quản lý dự án MCO (Project Manager for MCO and MPL) của JPL. Lý do: JPL giữ trách nhiệm quản lý chung toàn dự án, đứng trên cả nhà thầu (bên làm ra file) lẫn nhóm điều hướng (bên dùng file), nên người đứng đầu dự án là người có quyền bắt buộc file phải được kiểm tra theo đặc tả trước khi dùng. Chức danh này phụ trách từ giai đoạn phát triển đến lúc phóng; phần mềm mặt đất được làm trong giai đoạn đó, nên quy định kiểm tra file lẽ ra phải được đặt ra từ trước khi phóng chứ không đợi đến lúc vận hành | báo cáo NASA tr. 9 ("JPL retained responsibilities for overall project management..."), tr. 47 ("Project Manager for MCO and MPL (development through launch)") |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Kiểu 2 · Chính sách không ai thực thi: đặc tả giao tiếp có yêu cầu hệ mét nhưng không ai buộc làm theo. Dấu hiệu lẽ ra đo được: độ lệch giữa quỹ đạo tính theo dữ liệu và quỹ đạo thực tế của tàu, thấy được từ 4/1999 | Chính: [tin NSSDC/NASA 23/9/1999](https://nssdc.gsfc.nasa.gov/planetary/news/mco_19990923.html) (dữ liệu 6–8 giờ cuối cho thấy độ cao thấp hơn dự kiến); [thông cáo JPL 30/9/1999](https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/) (một bên dùng đơn vị Anh, bên kia hệ mét). Phụ: mars-climate-orbiter.md, dòng 3; báo cáo NASA tr. 16, tr. 18 |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **Trực tiếp (có nguồn):** mất cả tàu MCO, gồm tiền chế tạo, phóng và vận hành đến lúc mất, khoảng 125 triệu USD. Không dùng con số 327,6 triệu vì đó là tổng của cả tàu quỹ đạo lẫn tàu đổ bộ (193,1 triệu phát triển, 91,7 triệu phóng, 42,8 triệu vận hành).<br>**Làm lại (ước đoán):** lập hai ủy ban xem xét (nhóm đồng cấp nội bộ JPL và hội đồng đặc biệt có chuyên gia bên ngoài), một red team độc lập, và rà soát lại tàu MPL đang bay (thêm lãnh đạo cấp cao, thêm giờ Deep Space Network, duyệt lại quy trình vận hành). Khoảng 2–10 triệu USD. Giả định: 50–100 người làm thêm trong 3–6 tháng, 150–200 nghìn USD mỗi người mỗi năm (mức 1999). Cận dưới 50 × 0,25 năm × 150 nghìn ≈ 1,9 triệu; cận trên 100 × 0,5 năm × 200 nghìn = 10 triệu.<br>**Cơ hội bị lỡ:** Mất 687 ngày dữ liệu khí hậu và trạm chuyển tiếp cho MPL (đã giảm nhờ Mars Global Surveyor chuyển tiếp thay). Muốn có lại phải chờ nhiệm vụ mới, ít nhất 1 cửa sổ phóng (khoảng 26 tháng). Không quy ra tiền để tránh đếm trùng với giá trị con tàu ở ô Trực tiếp. | Trực tiếp: 125 triệu, lời một quan chức JPL trên [IEEE Spectrum](https://spectrum.ieee.org/why-the-mars-probe-went-off-course) ("A single error should not bring down a $125 million mission"); thêm CNN, 30/9/1999, "NASA's metric confusion caused Mars Orbiter loss", in lại tại [NCES Forum Guide to Metadata, Exhibit 1.1](https://nces.ed.gov/pubs2009/metadata/exhibit1_1.asp); tách 327,6 triệu: [NSTA case study, phần III "Project Cost"](https://static.nsta.org/case_study_docs/case_studies/lost_space.pdf) (nguồn thứ cấp).<br>Làm lại: [thông cáo JPL 30/9/1999](https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/); [thông cáo NASA 99-134, 10/11/1999](https://nssdc.gsfc.nasa.gov/planetary/text/mco_pr_19991110.txt).<br>Cơ hội bị lỡ: [tin NSSDC/NASA 23/9/1999](https://nssdc.gsfc.nasa.gov/planetary/news/mco_19990923.html); mục tiêu nhiệm vụ: báo cáo NASA tr. 6 |

## Phần B · Thẻ kiểm soát

**Nguồn chính cho cả 3 thẻ:** [thông cáo NASA 99-134, 10/11/1999](https://nssdc.gsfc.nasa.gov/planetary/text/mco_pr_19991110.txt). Ban điều tra nêu các yếu tố góp phần gồm "the process to verify and validate certain engineering requirements and technical interfaces" chưa đủ (Thẻ 1), "the process of filing formal anomaly reports" (Thẻ 2), và "lack of complete end-to-end verification of navigation software" (Thẻ 3). Sau vụ MCO, NASA đã thêm kiểm soát cho MPL: lãnh đạo cấp cao mới, red team độc lập duyệt việc đóng mọi hành động khắc phục, thêm giờ Deep Space Network, duyệt độc lập mọi quy trình vận hành và dự phòng. Điều này cho thấy 3 thẻ là biện pháp thực tế.

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm tra file của nhà thầu theo đặc tả giao tiếp trước khi dùng |
| Đặt ở đâu | Bước nhận dữ liệu: ngay khi nhận file từ nhà thầu, trước khi đưa vào tính quỹ đạo |
| Ngưỡng hoặc điều kiện | File có đơn vị khác N·s, hoặc sai định dạng so với đặc tả giao tiếp, thì bị chặn, không được đưa vào tính quỹ đạo |
| Người ký (một chức danh) | Quản lý dự án MCO (Project Manager for MCO and MPL) |
| Tự động thế nào | Script tự chạy mỗi lần nhận file từ nhà thầu, so đơn vị và định dạng với đặc tả |
| Bằng chứng để lại | Log mỗi lần kiểm: tên file, thời gian, kết quả đạt hay bị chặn, lý do chặn |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | Đáng làm. Giả định: viết script mất khoảng 2 tuần công kỹ sư (5–10 nghìn USD, mức 1999), chạy gần như miễn phí mỗi lần nhận file. Chỉ cần xác suất sự cố lớn hơn 0,01% là đã đáng làm (0,01% × 125 triệu = 12,5 nghìn USD) |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Bắt buộc đưa bất thường về dữ liệu điều hướng vào quy trình chính thức |
| Đặt ở đâu | Bước vận hành: khi dữ liệu điều hướng đang được dùng để tính quỹ đạo |
| Ngưỡng hoặc điều kiện | Bất thường nào về dữ liệu điều hướng chưa được giải thích sau 7 ngày thì phải mở phiếu bất thường chính thức. Không được chỉ trao đổi qua email |
| Người ký (một chức danh) | Quản lý dự án MCO (Project Manager for MCO and MPL). Bất thường đi qua cả nhóm điều hướng ở JPL lẫn nhóm tàu ở Lockheed; trưởng nhóm điều hướng chỉ có quyền trong nhóm mình, còn người ký cần có quyền yêu cầu cả hai bên xử lý |
| Tự động thế nào | Hệ thống theo dõi phiếu: phiếu mở quá 7 ngày chưa đóng thì tự báo lên người ký |
| Bằng chứng để lại | Phiếu bất thường có ngày mở, người mở, trạng thái, ngày đóng và cách xử lý. Thread email không kiểm tra tự động được và không để lại bằng chứng như vậy |
| Đáng làm không | Đáng làm. Giả định: mỗi phiếu tốn 1–2 giờ công kỹ sư để mở và đóng, khoảng 50 phiếu mỗi năm, tổng 50–100 giờ công, chỉ vài nghìn USD (mức 1999). Chỉ cần quy trình này bắt được một lỗi kiểu MCO (125 triệu USD) với xác suất lớn hơn khoảng 0,005% là đã có lời |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Báo động khi độ lệch quỹ đạo vượt ngưỡng |
| Đặt ở đâu | Bước vận hành: mỗi lần cập nhật quỹ đạo trong phần mềm điều hướng |
| Ngưỡng hoặc điều kiện | Độ lệch giữa quỹ đạo dự đoán và quỹ đạo đo vượt 10 km ở điểm gần sao Hỏa nhất thì báo động và dừng điều chỉnh quỹ đạo cho đến khi giải thích được. Trưởng nhóm điều hướng chốt và ký ngưỡng này. |
| Người ký (một chức danh) | Trưởng nhóm điều hướng vận hành. Đây là kiểm tra kỹ thuật chạy hằng ngày; nhóm điều hướng là người hiểu độ lệch bao nhiêu là thật, bao nhiêu là nhiễu. Không chọn nhà thầu vì bên tạo ra dữ liệu tự kiểm dữ liệu của mình thì mất tính độc lập. Phần báo lên cấp trên do Thẻ 2 lo: cảnh báo chưa giải thích được thì mở phiếu bất thường, quá 7 ngày chưa đóng thì tự báo lên Quản lý dự án |
| Tự động thế nào | Phần mềm điều hướng tự so quỹ đạo dự đoán với số đo sau mỗi lần cập nhật, vượt ngưỡng thì gửi cảnh báo |
| Bằng chứng để lại | Log mỗi lần so: thời gian, độ lệch, ngưỡng, cảnh báo đã gửi cho ai |
| Đáng làm không | Đáng làm. Giả định: phần mềm đã tính sẵn quỹ đạo dự đoán và quỹ đạo đo, chỉ cần thêm phần so với ngưỡng và gửi cảnh báo, khoảng 1 tuần công kỹ sư (2–5 nghìn USD, mức 1999), cộng vài giờ công mỗi lần báo động nhầm. Chỉ cần xác suất bắt được một lỗi kiểu MCO lớn hơn 0,004% là đã có lời (0,004% × 125 triệu = 5.000 USD, bằng cận trên của chi phí) |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

Thẻ 1 (kiểm tra file của nhà thầu theo đặc tả trước khi dùng). Thẻ này chặn lỗi ngay từ gốc nên sự cố không xảy ra, và chỉ đắt hơn Thẻ 3 vài nghìn USD. Thẻ 1 và Thẻ 3 bổ sung cho nhau: Thẻ 1 chặn lỗi trước khi file được dùng, Thẻ 3 là lớp dự phòng nếu Thẻ 1 bỏ sót. MPL đang bay, dùng cùng đội điều hướng và cùng quy trình nhận file, nên hai thẻ kỹ thuật phải xong trước ngày MPL hạ cánh. Thẻ 2 là thay đổi quy trình và thói quen làm việc, cần thời gian triển khai và không chặn trực tiếp rủi ro trước mắt cho MPL, nên để ưu tiên vừa.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Thẻ 1: kiểm tra file theo đặc tả | Quản lý dự án MCO | Trước lần nhận file tiếp theo, chậm nhất trước khi MPL hạ cánh 3/12/1999 | Cao |
| Thẻ 3: báo động độ lệch quỹ đạo | Trưởng nhóm điều hướng vận hành | Trước khi MPL hạ cánh 3/12/1999 | Cao |
| Thẻ 2: phiếu bất thường bắt buộc | Quản lý dự án MCO | Trong 30 ngày | Vừa |
