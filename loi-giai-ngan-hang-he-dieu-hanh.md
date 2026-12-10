# Lời giải ngân hàng câu hỏi thi Hệ điều hành

Tài liệu gồm **69 bài giải tự luận**, giữ nguyên số câu và thứ tự chương của ngân hàng. Mã đồng bộ dùng mã giả, còn hai bài FAT16 ở cuối dùng C++. Quy ước bài điều độ là không tính chi phí chuyển ngữ cảnh, dùng thứ tự đến để phá hòa, và `W = C − A − B` với C là lúc hoàn thành, A là lúc đến và B là tổng thời gian chạy CPU.

## Loại 1 điểm

### Chương 1

**1.1 · Giao diện lập trình của HĐH.** Chương trình yêu cầu dịch vụ của HĐH qua lời gọi hệ thống. Hàm thư viện thường chuẩn bị tham số và thực hiện lời gọi tương ứng. Nhân kiểm tra yêu cầu, thực hiện thao tác và trả kết quả hoặc mã lỗi. Ví dụ, mở tệp, đọc tệp và tạo tiến trình.

Ví dụ, khi gọi hàm đọc tệp, chương trình truyền định danh tệp, địa chỉ bộ đệm và số byte cần đọc. Nhân kiểm tra định danh và quyền rồi trả số byte đọc được. Giao diện này cho phép chương trình dùng thiết bị và tệp qua dịch vụ thống nhất.

**1.2 · Xử lý theo mẻ.** Gom các công việc thành mẻ và chạy lần lượt. Khi một công việc kết thúc, trình giám sát tự nạp việc kế tiếp, giảm thời gian chuyển thủ công và tăng mức sử dụng máy. Hệ thống xử lý theo mẻ tự động cần phần mềm giám sát, một dạng HĐH sơ khai.

Ví dụ, gom một loạt bài tính có cùng yêu cầu thiết bị thành một mẻ. Người vận hành nộp cả mẻ một lần. Sau mỗi bài, monitor nhận lại quyền điều khiển và chạy bài tiếp, nên máy bớt chờ thao tác của người vận hành.

**1.3 · Đa chương trình.** Giữ nhiều chương trình trong bộ nhớ. Khi một tiến trình chờ I/O, CPU chạy tiến trình sẵn sàng khác để giảm thời gian rỗi. Phần cứng cần đủ RAM, cơ chế bảo vệ hoặc ánh xạ bộ nhớ, và hỗ trợ I/O bất đồng bộ như ngắt và DMA. Ngắt báo sự kiện cho CPU, DMA chuyển khối dữ liệu với ít can thiệp của CPU.

Chẳng hạn khi A phát yêu cầu đọc đĩa, hệ thống cho B chạy. Khi đĩa báo hoàn tất bằng ngắt, A có thể trở về hàng đợi sẵn sàng. Trên một lõi, tại một thời điểm CPU vẫn chỉ chạy một luồng.

**1.4 · Các thành phần của hệ thống máy tính.** Phần cứng cung cấp CPU, RAM, đĩa và thiết bị. HĐH quản lý, phân phối và bảo vệ tài nguyên, cung cấp dịch vụ cho chương trình. Chương trình ứng dụng và tiện ích giải quyết công việc. Người dùng tương tác qua chương trình hoặc giao diện HĐH.

Ví dụ khi lưu bài, người dùng thao tác trong trình soạn thảo. Ứng dụng gửi yêu cầu ghi cho HĐH. HĐH kiểm tra quyền, cấp vùng lưu trữ và điều khiển thiết bị để thực hiện yêu cầu.

**1.5 · Chia sẻ thời gian.** HĐH luân phiên cấp CPU cho các tiến trình sẵn sàng theo những lượng tử thời gian ngắn. Ngắt đồng hồ cho phép thu hồi CPU khi hết lượt. Việc luân phiên nhanh giúp nhiều người hoặc công việc tương tác và nhận phản hồi trong thời gian ngắn.

Nếu A, B và C đều sẵn sàng, hệ thống có thể cho A chạy một lượng tử, rồi đến B, C, sau đó quay lại A nếu A chưa xong. Mục tiêu là bảo đảm thời gian phản hồi phù hợp cho công việc tương tác.

### Chương 2

**1.6 · Tiến trình và chương trình.** Chương trình là tập lệnh và dữ liệu tĩnh. Tiến trình là một thể hiện đang thực thi, có PID, trạng thái, bộ đếm lệnh, thanh ghi, bộ nhớ và tài nguyên. Một chương trình có thể sinh nhiều tiến trình. Bốn thao tác quản lý gồm tạo, kết thúc, tạm đình chỉ và khôi phục.

Ví dụ, mở hai thể hiện của cùng một trình soạn thảo có thể tạo hai tiến trình với PID và ngữ cảnh khác nhau. Mã chương trình có thể giống nhau, trong khi mỗi tiến trình đang ở một vị trí thực thi và có trạng thái riêng.

**1.7 · Tạo và kết thúc tiến trình.** Cấp PID và PCB, thiết lập không gian địa chỉ, tài nguyên và ngữ cảnh ban đầu, rồi đưa tiến trình vào hàng đợi sẵn sàng sau khi được tiếp nhận. Tiến trình có thể kết thúc bình thường, tự báo lỗi, gặp lỗi nghiêm trọng, hoặc bị tiến trình khác/HĐH kết thúc theo quyền.

Khi kết thúc, HĐH ghi nhận mã thoát, đóng hoặc giải phóng các tài nguyên được giữ và thu hồi phần thông tin quản lý khi quy trình kết thúc đã hoàn tất. Trong mô hình có tiến trình cha, cha có thể nhận trạng thái kết thúc của con.

**1.8 · Thread.** Thread là luồng thực thi trong tiến trình, có PC, thanh ghi và stack riêng, dùng chung tài nguyên của tiến trình. Luồng mức người dùng do thư viện quản lý. Luồng mức nhân được nhân nhận biết và lập lịch trực tiếp.

Ví dụ, một luồng của trình soạn thảo nhận thao tác bàn phím, luồng khác lưu tệp. Hai luồng đọc được dữ liệu chung của tiến trình, nhưng mỗi luồng có stack và vị trí thực thi riêng.

**1.9 · Round Robin.** Tiến trình sẵn sàng xếp FIFO, chạy tối đa một lượng tử q rồi vào cuối hàng nếu chưa xong. Ví dụ, A và B đến lúc 0, CPU burst lần lượt 3 và 2, q = 2. Lịch A 0–2, B 2–4, A 4–5. Chờ A = 5 − 3 = 2, B = 4 − 2 = 2, trung bình **2**.

Giải thích thứ tự: A chạy 2 đơn vị, còn 1 nên quay về cuối hàng. B chạy 2 đơn vị và hoàn thành, sau đó A chạy nốt. A đợi từ 2 đến 4, B đợi từ 0 đến 2. Vậy thời gian chờ trung bình là (2 + 2)/2 = **2 đơn vị thời gian**.

**1.10 · PCB.** Chứa PID, trạng thái, PC và thanh ghi, thông tin điều độ và mức ưu tiên, thông tin quản lý bộ nhớ, thống kê sử dụng CPU, cùng thông tin I/O như file đang mở và thiết bị đang dùng.

PC và thanh ghi cho phép tiếp tục đúng chỗ sau chuyển ngữ cảnh. Thông tin điều độ giúp hệ thống đưa tiến trình vào hàng phù hợp. Thông tin bộ nhớ và I/O cho biết tiến trình đang dùng không gian địa chỉ và tài nguyên nào.

**1.11 · Tiêu chí điều độ.** Tăng mức sử dụng CPU và thông lượng. Giảm thời gian hoàn thành kể từ lúc đến (turnaround), tổng thời gian chờ ở hàng sẵn sàng, và thời gian phản hồi từ lúc đến đến lần đầu được phục vụ. Xét thêm tính công bằng, tránh đói và đáp ứng hạn chót khi phù hợp.

Với một tiến trình đến lúc A, chạy lần đầu lúc S và kết thúc lúc C, phản hồi = S − A, turnaround = C − A. Thông lượng là số tiến trình hoàn tất trên một đơn vị thời gian. Mức sử dụng CPU là tỷ lệ thời gian CPU bận.

**1.12 · FCFS.** Tiến trình đến trước chạy trước, giữ CPU đến khi xong burst hoặc bị chặn. Ví dụ A, B, C đến cùng lúc theo thứ tự đó, burst 4, 2, 1. Lịch A 0–4, B 4–6, C 6–7. Chờ 0, 4, 6. Trung bình **10/3**.

A lấy CPU ngay nên chờ 0. B đợi A chạy 4 đơn vị. C đợi cả A và B, tức 4 + 2 = 6. Vậy trung bình là (0 + 4 + 6)/3 = **10/3 đơn vị thời gian**. Một tiến trình dài ở đầu hàng có thể làm nhiều tiến trình ngắn chờ.

### Chương 3

**1.13 · Địa chỉ logic và vật lý.** Địa chỉ logic do CPU tạo theo không gian địa chỉ của tiến trình. Địa chỉ vật lý xác định vị trí thực trong RAM. MMU thực hiện ánh xạ khi chạy.

Ví dụ, hai tiến trình đều có thể tạo địa chỉ logic 100, nhưng bảng ánh xạ của chúng có thể đưa hai địa chỉ ấy tới hai vị trí khác nhau trong RAM. HĐH thiết lập ánh xạ và MMU áp dụng nó.

**1.14 · Phân chương cố định.** Chia RAM thành các phân chương có kích thước cố định, có thể bằng hoặc khác nhau. Mỗi phân chương chứa tối đa một tiến trình tại một thời điểm. Dễ quản lý, nhưng số tiến trình đồng trú bị giới hạn và phần còn dư trong phân chương gây phân mảnh trong.

Ví dụ, tiến trình cần 70 KB được cấp phân chương 100 KB thì 30 KB dư nằm trong phần đã cấp. Tiến trình lớn hơn mọi phân chương không thể được nạp dù tổng chỗ trống có thể đủ.

**1.15 · Ánh xạ khi phân chương.** Thanh ghi base chứa địa chỉ đầu vùng cấp phát, limit là kích thước vùng hợp lệ. Với offset d, nếu `0 ≤ d < limit`, địa chỉ vật lý = `base + d`. Nếu vượt giới hạn, phần cứng báo lỗi. Ví dụ base 8.000, limit 600, d = 250 cho địa chỉ 8.250.

Trong ví dụ, 250 nhỏ hơn limit 600 nên hợp lệ và MMU cộng 8.000 + 250. Nếu d = 600, truy cập đã vượt byte cuối của vùng vì các độ lệch hợp lệ chỉ từ 0 đến 599.

**1.16 · Phân đoạn.** Chia chương trình thành các đoạn logic có độ dài thay đổi, như mã, dữ liệu và stack. Dễ bảo vệ, chia sẻ và tổ chức theo từng đoạn. Nhược điểm là phân mảnh ngoài, khó cấp phát và có thể phải dồn vùng trống nếu hỗ trợ di chuyển.

Mỗi đoạn được mô tả bằng địa chỉ đầu và độ dài. Hai tiến trình có thể dùng chung một đoạn mã chỉ đọc và giữ các đoạn dữ liệu riêng. Các lỗ trống rải rác có thể làm một yêu cầu đoạn lớn không tìm được vùng liên tục.

**1.17 · Ánh xạ khi phân đoạn.** Địa chỉ logic `(s,d)` có số đoạn và độ lệch. Kiểm tra s hợp lệ, quyền truy cập và `0 ≤ d < limit[s]`, rồi tính `base[s] + d`. Ví dụ đoạn 2 có base 5.000 và limit 300. Địa chỉ (2,100) cho 5.100, (2,300) lỗi.

MMU dùng s để chọn đúng mục bảng đoạn. Với (2,100), kiểm tra 100 < 300 rồi cộng 5.000 + 100. Với (2,300), phép kiểm tra giới hạn không đạt nên không sinh địa chỉ vật lý cho lần truy cập.

### Chương 4

**1.18 · Lợi ích của file và quy tắc tên.** File cho phép gom dữ liệu có liên quan dưới một tên, lưu lâu dài, tổ chức, truy cập, bảo vệ hoặc chia sẻ mà ứng dụng không phải biết vị trí vật lý. Khi đặt tên, xét độ dài, ký tự cấm, dấu cách, phần mở rộng, phân biệt hoa thường và tên dành riêng theo hệ thống.

Ví dụ, DOS cổ dùng tên 8.3. Hệ thống phân biệt hoa thường có thể coi BaoCao và baocao là hai tên riêng. Phải tuân thủ quy định của hệ thống đang sử dụng và phạm vi tên của thư mục.

**1.19 · Thư mục và vị trí khoản mục.** Thư mục chứa các khoản mục ánh xạ tên tới thông tin của file/thư mục con hoặc tới nơi lưu thông tin, chẳng hạn inode. Các khoản mục không bắt buộc nằm gần nhau trên đĩa. Vị trí tùy cách lưu các khối của thư mục. Thuộc tính của một file cũng có thể lưu ngoài khoản mục.

Khi tra tên, HĐH đọc cấu trúc thư mục rồi theo thông tin của khoản mục đến dữ liệu hoặc metadata. Ví dụ, khoản mục Ext2 lưu tên và số inode, còn inode lưu thuộc tính và tham chiếu đến các khối dữ liệu.

**1.20 · HĐH có cần biết mọi cấu trúc file không?** HĐH có thể cung cấp file thường như dãy byte để ứng dụng tự diễn giải, chẳng hạn định dạng ảnh hay CSDL. Hỗ trợ riêng một định dạng có thể giúp khai thác và kiểm soát thuận tiện, nhưng làm HĐH lớn và kém linh hoạt hơn.

Ví dụ, một trình đọc ảnh hiểu cấu trúc của PNG, còn HĐH thực hiện mở, đọc byte và kiểm tra quyền. Một số loại đặc biệt như định dạng thực thi cần cơ chế hỗ trợ riêng khi HĐH nạp chương trình.

## Loại 2 điểm

### Chương 1

**2.1 · Các thành phần cơ bản của HĐH.** Quản lý tiến trình (tạo, lập lịch, kết thúc), bộ nhớ (cấp, thu hồi, ánh xạ), file và thư mục (lưu, tìm, bảo vệ), I/O và lưu trữ (điều khiển thiết bị), hỗ trợ mạng (giao thức và truyền thông), bảo vệ và giao diện người dùng (kiểm soát truy cập, CLI/GUI và tiện ích).

Khi người dùng mở một chương trình, các thành phần phối hợp: hệ thống file tìm mã, bộ nhớ cấp không gian, quản lý tiến trình tạo và lập lịch, còn trình điều khiển phụ trách yêu cầu I/O. Bảo vệ kiểm soát việc chương trình truy cập tài nguyên.

**2.2 · Nhân và chế độ thực thi.** Nhân là phần cốt lõi, quản lý tài nguyên và thực hiện dịch vụ thiết yếu. Chế độ nhân cho phép lệnh đặc quyền và điều khiển phần cứng. Chế độ người dùng giới hạn quyền ứng dụng. Lời gọi hệ thống, ngắt hoặc ngoại lệ chuyển quyền điều khiển đến trình xử lý trong nhân theo cơ chế của CPU, sau đó có thể trả về chế độ người dùng.

Ví dụ, ứng dụng gọi đọc tệp ở chế độ người dùng. CPU chuyển đến thủ tục hệ thống ở chế độ nhân để kiểm tra và thực hiện yêu cầu rồi trả kết quả. Việc giới hạn quyền ứng dụng giúp ngăn nó tự điều khiển thiết bị hoặc can thiệp vùng nhớ được bảo vệ.

**2.3 · Nguyên khối và phân lớp.** Nguyên khối đặt nhiều dịch vụ trong một không gian nhân, gọi trực tiếp nhanh nhưng các phần phụ thuộc nhau và lỗi có thể lan rộng. Phân lớp chia chức năng thành tầng, tầng trên dùng dịch vụ tầng kề bên dưới trong mô hình slide. Ranh giới rõ giúp kiểm thử, bảo trì, song khó chia tầng hợp lý và có thể tăng chi phí khi lời gọi đi qua nhiều tầng.

So sánh theo cùng tiêu chí, nguyên khối thường có đường gọi ngắn hơn, còn phân lớp thuận lợi hơn khi xác định tầng gây lỗi. Một dịch vụ phân lớp có thể cần đi qua vài tầng trước khi đến trình điều khiển, nên chi phí thực tế phụ thuộc thiết kế.

**2.4 · Vi nhân so với nguyên khối và phân lớp.** Vi nhân giữ cơ chế thiết yếu như lập lịch, IPC và phần quản lý địa chỉ cơ bản. Dịch vụ như file có thể chạy thành tiến trình riêng. So với nguyên khối, vi nhân dễ cô lập lỗi và thay dịch vụ hơn, đổi lại tốn IPC và chuyển chế độ. Phân lớp tổ chức phụ thuộc theo tầng, có lợi cho kiểm thử, nhưng bản thân việc chia tầng không bảo đảm các dịch vụ nằm trong không gian địa chỉ riêng.

Ví dụ, yêu cầu đọc tệp có thể được chuyển tới tiến trình dịch vụ file rồi nhận kết quả qua IPC. Nếu dịch vụ lỗi, hệ thống có thể cô lập hoặc khởi động lại dịch vụ tùy thiết kế. Đổi lại, đường gọi có thể dài hơn lời gọi nội bộ trong nhân nguyên khối.

**2.5 · Đa chương trình và hiệu suất CPU.** A cần CPU 2, chờ I/O 6, rồi cần CPU 2. B cần CPU 6. Nếu chạy hết A rồi chạy B, CPU bận 10/16 = **62,5%**. Nếu cho B chạy 2–8 trong lúc A chờ, CPU chạy A 0–2, B 2–8, A 8–10, bận 10/10 = **100%** trong ví dụ, bỏ qua chi phí chuyển đổi.

Tổng CPU hữu ích không đổi: A cần 4 và B cần 6. Khác biệt nằm ở việc khoảng chờ I/O 6 đơn vị được tận dụng để chạy B. Bởi vậy thời gian xong cả hai giảm từ 16 xuống 10 đơn vị trong ví dụ.

**2.6 · Phân lớp so với nguyên khối và vi nhân.** Tầng trên xây trên dịch vụ tầng dưới nên dễ xác định trách nhiệm và thay đổi có kiểm soát. Khó xác định ranh giới và có thêm chi phí qua tầng. Nguyên khối ưu tiên lời gọi trực tiếp, nhưng ít cách ly lỗi nội bộ. Vi nhân định ranh giới theo đặc quyền và không gian tiến trình, tăng cách ly nhưng thêm IPC. Tổ chức phân lớp có thể kết hợp với một trong hai kiến trúc nhân.

Chẳng hạn trong phân lớp, lớp file gọi dịch vụ lưu trữ ở tầng dưới. Nếu lớp dưới thay đổi triển khai nhưng giữ giao diện, lớp trên dễ được giữ lại. Vi nhân có thể đặt dịch vụ file ở tiến trình riêng, nên ưu điểm của nó còn nằm ở khả năng cách ly lỗi.

### Chương 2

**2.7 · Năm trạng thái tiến trình.**

```text
Mới → Sẵn sàng → Đang chạy → Kết thúc
         ↑          │  │
         │          │  └→ Chờ
         └──────────┘      │
         ↑                 │
         └─────────────────┘
```

Mới → Sẵn sàng khi được tiếp nhận. Sẵn sàng → Chạy khi được cấp CPU. Chạy → Sẵn sàng khi hết lượng tử hoặc bị thu hồi CPU. Chạy → Chờ khi đợi I/O hoặc sự kiện. Chờ → Sẵn sàng khi sự kiện xảy ra. Chạy → Kết thúc khi thoát hoặc bị chấm dứt.

Sẵn sàng và chờ đều chưa chạy, nhưng tiến trình sẵn sàng chỉ đợi CPU còn tiến trình chờ phải đợi sự kiện. Khi I/O xong, tiến trình trở về sẵn sàng để được bộ điều độ chọn, thay vì được cấp CPU ngay một cách bắt buộc.

**2.8 · Điều độ tiến trình và luồng.** Điều độ chọn thực thể sẵn sàng để chạy. Hệ thống đa luồng thường lập lịch luồng mức nhân. Thư viện có thể điều độ luồng người dùng trong phạm vi tiến trình, tùy mô hình ánh xạ. Điều độ có phân phối lại cho phép thu hồi CPU khi hết lượng tử hoặc có thực thể phù hợp hơn. Không phân phối lại để thực thể chạy đến khi xong, bị chặn hoặc tự nhường.

Ví dụ, FCFS là không phân phối lại. Round Robin dùng ngắt đồng hồ để thu hồi CPU khi hết lượng tử. Khi một tiến trình có nhiều luồng nhân, các luồng có thể được chọn riêng và chạy trên các lõi khác nhau.

**2.9 · Triết gia ăn cơm dùng semaphore, tránh bế tắc.** Mỗi đũa có semaphore nhị phân 1. Thêm semaphore `room = N−1`. Mỗi người `wait(room); wait(left); wait(right); ăn; signal(right); signal(left); signal(room)`. Với N người và N đũa, tối đa N−1 người tranh đũa nên không thể có vòng chờ đủ N người. Công bằng còn phụ thuộc thứ tự đánh thức và điều độ.

Với 5 triết gia, room = 4 bảo đảm luôn có ít nhất một người chưa cầm đũa. Trong tình huống mỗi người được phép đều đang giữ đũa trái, có ít nhất một người trong nhóm lấy được đũa phải. Người đó ăn, trả đũa rồi cho người khác tiếp tục.

**2.10 · Chuyển ngữ cảnh.** Khi có ngắt, lời gọi hệ thống, chờ I/O hoặc thu hồi CPU, nhân lưu PC, SP, thanh ghi và trạng thái của tiến trình hiện tại, cập nhật PCB và hàng đợi. Bộ điều độ chọn tiến trình mới. Nhân chuyển không gian địa chỉ khi cần, khôi phục ngữ cảnh rồi tiếp tục chạy. Thời gian này là chi phí điều độ.

Ví dụ khi A hết lượng tử, nhân lưu thanh ghi và PC của A, đưa A về hàng sẵn sàng rồi lấy ngữ cảnh B. Khi A được chọn lại, nó tiếp tục từ vị trí đã lưu. Nếu B thuộc không gian địa chỉ khác, nhân còn phải đổi ánh xạ tương ứng.

**2.11 · Luồng mức người dùng và nhân.** Luồng người dùng do thư viện tạo và điều độ, thường rẻ để chuyển và dễ tùy biến. Trong mô hình nhiều-một, một lời gọi chặn có thể chặn toàn bộ tiến trình và các luồng không chạy song song trên nhiều lõi. Luồng nhân do HĐH lập lịch, có thể chạy song song và một luồng chặn không nhất thiết chặn luồng khác, nhưng quản lý và chuyển đổi tốn tài nguyên hơn.

Ví dụ, khi một luồng đọc đĩa bị chặn, mô hình nhiều-một có thể khiến các luồng khác trong cùng tiến trình không chạy được. Nếu chúng ánh xạ vào các luồng nhân riêng, nhân vẫn có thể chọn luồng sẵn sàng khác.

**2.12 · Test-and-Set.** Lệnh nguyên tử trả giá trị cũ rồi đặt khóa thành true. Khởi tạo khóa false, lặp `while TestAndSet(lock) {}`, vào đoạn nguy hiểm khi nhận false, rồi nhả khóa bằng thao tác ghi false với ngữ nghĩa release. Đơn giản và dùng được trên đa lõi với bảo đảm thứ tự bộ nhớ phù hợp. Nhược điểm là chờ bận, tranh chấp bộ nhớ và có thể đói vì không có thứ tự FIFO.

Hai tiến trình gọi đồng thời chỉ có một bên đọc được giá trị cũ false vì thao tác là nguyên tử. Bên kia tiếp tục thử. Khi khóa được nhả, một tiến trình đến sau vẫn có thể giành khóa trước người đã chờ lâu, nên giải pháp không bảo đảm chờ hữu hạn.

### Chương 3

**2.13 · Tăng tốc tra bảng trang và bảng nhiều mức.** TLB giữ ánh xạ trang → khung đã dùng. Hit thì lấy khung ngay, miss thì đi qua bảng trang rồi điền TLB nếu ánh xạ hợp lệ. TLB miss không đồng nghĩa lỗi trang. Bảng nhiều mức chia số trang thành các chỉ số; chỉ cấp bảng con cho vùng địa chỉ đã dùng. Tiết kiệm bộ nhớ với không gian thưa, nhưng tăng số lần đọc bảng khi TLB miss.

Ví dụ với hai mức, chỉ số mức một chọn bảng con và chỉ số mức hai chọn mục trang. Nếu cả một vùng địa chỉ chưa dùng thì không cần cấp bảng con của vùng đó. TLB hit bỏ qua các lượt tra mức một và mức hai.

**2.14 · Vì sao và cách đổi trang.** Khi có lỗi trang hợp lệ nhưng hết khung trống, chọn trang nạn nhân theo thuật toán. Nếu trang bẩn, ghi về nơi lưu thích hợp. Đánh dấu nó không hiện diện và làm mất hiệu lực mục TLB tương ứng, nạp trang cần vào khung, cập nhật bảng trang/TLB theo cơ chế, rồi khởi động lại lệnh gây lỗi.

Thứ tự cần nêu khi làm bài là kiểm tra địa chỉ, chọn khung, ghi trang cũ nếu bẩn, nạp trang mới, sửa thông tin ánh xạ và chạy lại lệnh. Nếu có khung trống thì bỏ bước chọn nạn nhân. Truy cập ngoài vùng hợp lệ được xử lý như lỗi truy cập.

**2.15 · OPT và FIFO.** OPT loại trang có lần dùng tiếp theo xa nhất trong tương lai, ưu tiên trang không còn dùng. Đây là mốc tối ưu để đối chiếu vì hệ thống thực không biết tương lai. FIFO loại trang đã vào bộ nhớ sớm nhất, dễ cài nhưng có thể loại trang vẫn dùng nhiều và gặp nghịch lý Belady.

Ví dụ có hai khung đang giữ A và B, A vào trước, trong chuỗi sắp tới A được dùng ngay còn B được dùng muộn. FIFO loại A theo thứ tự nạp. OPT loại B vì dùng lại xa hơn, nên tránh được lỗi ngay ở truy cập tiếp theo.

**2.16 · Số khung được cấp và phạm vi cấp phát.** Xét số khung tối thiểu do kiến trúc lệnh yêu cầu, tổng RAM và số tiến trình. Có thể chia đều, chia theo kích thước hoặc ưu tiên, hoặc điều chỉnh theo working set/tần suất lỗi trang. Thay trang **cục bộ** chỉ chọn khung của tiến trình đang lỗi, ổn định hơn giữa các tiến trình. Thay trang **toàn cục** có thể lấy khung từ tiến trình khác, linh hoạt nhưng có thể làm hiệu suất của tiến trình khác giảm. Nếu hỏi số tối đa khả dụng, nó bị giới hạn bởi số khung dùng được và phần cấp phát theo chính sách.

Ví dụ nếu có 60 khung phân cho ba tiến trình, chia đều cho mỗi tiến trình 20 khung. Chia theo tỷ lệ kích thước 1:2:3 cho lần lượt 10, 20, 30 khung, với điều kiện đều đạt mức tối thiểu. Phạm vi thay trang là quyết định riêng với cách chia số khung.

**2.17 · Phân trang kết hợp phân đoạn.** Địa chỉ logic `(s,p,d)`: số đoạn s chọn mục bảng đoạn chứa địa chỉ bảng trang và giới hạn/quyền. Kiểm tra vị trí trong đoạn, dùng p tra trang trong bảng riêng của đoạn rồi lấy khung f. Địa chỉ vật lý = `f × kích thước trang + d`. Sơ đồ: `s → bảng đoạn → bảng trang của đoạn; p → khung f; (f,d) → RAM`.

Ví dụ trang 1.024 byte, bảng của đoạn 2 ánh xạ trang 3 vào khung 7, độ lệch 100. Nếu đoạn cho phép vị trí đó, địa chỉ vật lý là 7 × 1.024 + 100 = 7.268.

**2.18 · Thrashing.** Khi tập trang đang dùng vượt số khung được cấp, lỗi trang liên tục, hệ thống dành phần lớn thời gian chuyển trang và thông lượng giảm. Tăng số khung cho tiến trình bị thiếu hoặc giảm mức đa chương trình. Working set và tần suất lỗi trang giúp phát hiện tình trạng này.

Khi số khung quá ít, trang mới nạp có thể đẩy trang sắp dùng ra ngoài. CPU thường xuyên phải chờ đĩa, khiến mức dùng CPU giảm. Nếu tiếp tục đưa thêm tiến trình vào vì tưởng CPU đang rảnh, việc tranh khung có thể trầm trọng hơn.

**2.19 · Đệm trang.** Duy trì một nhóm khung sẵn dùng và thường có danh sách trang sạch/trang bẩn. Có thể ghi trang bẩn theo lô. Trang vừa bị loại có thể giữ nội dung cho tới khi khung được dùng lại, giúp khôi phục nhanh nếu được cần lại. Nhờ đó giảm thời gian xử lý lỗi trang và số lần I/O trong trường hợp thích hợp.

Ví dụ, một trang sạch vừa bị tách khỏi tiến trình vẫn còn trong khung đệm. Nếu được tham chiếu lại trước khi khung bị ghi đè, HĐH có thể gắn nó trở lại mà không cần đọc đĩa. Giữ sẵn khung sạch cũng giúp nạp trang mới ít phải chờ ghi trang cũ.

### Chương 4

**2.20 · Tổ chức bên trong thư mục.** Danh sách khoản mục dễ cài nhưng duyệt tên chậm. Cây tìm kiếm tổ chức theo khóa tên, tra cứu nhanh nếu cân bằng. Bảng băm chọn vị trí theo tên, cần xử lý va chạm và kích thước. Ví dụ DOS FAT dùng khoản mục 32 byte. Ext2 dùng khoản mục độ dài thay đổi chứa tên và số inode.

Cần phân biệt cấu trúc dùng để tìm mục **bên trong một thư mục** với cách bố trí **toàn bộ cây thư mục**. Một thư mục trong hệ thống dạng cây vẫn có thể dùng danh sách, chỉ mục cây hoặc bảng băm để quản lý tên.

**2.21 · Mật khẩu và ACL.** Mật khẩu theo tài nguyên yêu cầu trình mật khẩu khi truy cập, khó đổi và thu hồi riêng từng người khi dùng chung. ACL gắn đối tượng với các người dùng hoặc nhóm và quyền cụ thể. Sau xác thực, HĐH kiểm tra thao tác theo ACL. Ví dụ An đọc/ghi, Bình chỉ đọc.

Khi Bình yêu cầu ghi, hệ thống đã biết định danh của Bình và kiểm tra mục ACL tương ứng. Nếu ACL chỉ cấp quyền đọc thì thao tác ghi bị từ chối. Quyền của Bình có thể thu hồi riêng mà không cần đổi mật khẩu tài nguyên cho An.

**2.22 · Thao tác file và mở file.** Tạo, xóa, mở, đóng, đọc, ghi, có thể đổi vị trí đọc/ghi. Mở tìm file, kiểm tra quyền và lập trạng thái để các thao tác sau dùng định danh. Hệ thống có thể thiết kế API nhận đường dẫn mỗi lần, tự tra và kiểm tra quyền. Mở riêng có lợi khi truy cập lặp vì tránh tra tên lại và giữ vị trí/quyền truy cập.

Ví dụ với tệp cần đọc nhiều lần, mở một lần sẽ trả định danh. Các lệnh đọc kế tiếp dùng định danh và vị trí hiện tại thay cho tra lại đường dẫn. Khi đọc xong, đóng để giải phóng định danh và trạng thái đi kèm.

**2.23 · Thư mục một mức và hai mức.** Một mức dùng một bảng tên toàn hệ thống, dễ làm nhưng tên xung đột và khó phân nhóm. Hai mức dùng thư mục chính trỏ tới UFD của từng người. Mỗi UFD có phạm vi tên riêng, giảm xung đột và tăng cô lập, song chia sẻ cần cơ chế bổ sung hoặc sao chép gây lãng phí.

Ví dụ, trong mô hình một mức chỉ một người có thể đặt tên report.txt. Trong mô hình hai mức, An và Bình có thể đặt tên đó trong hai UFD độc lập. Nếu họ cần sửa chung một bản, sao chép đơn thuần sẽ tạo hai bản cần đồng bộ.

**2.24 · Cấp phát liên tiếp.** Lưu khối đầu b và số khối n. Ví dụ b = 40, n = 4, file chiếm 40–43. Khối logic i ánh xạ đến b + i với `0 ≤ i < n`. Truy cập tuần tự và trực tiếp nhanh, metadata gọn. Nhược là phân mảnh ngoài, khó tăng file và có thể cần biết trước kích thước.

Để tìm khối logic 2 của file trong ví dụ, tính 40 + 2 = 42. Nếu file cần thêm một khối nhưng khối 44 đã bận, hệ thống phải chuyển file sang dải đủ lớn hoặc áp dụng cách cấp phát khác.

**2.25 · Quản lý chỗ trống.** Bảng bit dùng một bit mỗi khối, dễ tìm dải liên tục. Danh sách kết nối nối các khối trống, lấy đầu danh sách nhanh nhưng khó tìm dải liên tục. Danh sách vùng trống lưu cặp (khối đầu, độ dài), hiệu quả khi chỗ trống tập trung và có thể gộp vùng kề nhau. Ví dụ 10, 11, 12, 20 thành (10,3), (20,1).

Khi cấp ba khối liên tiếp, bảng bit tìm ba bit trống kề nhau, danh sách vùng trống tìm mục có độ dài ít nhất 3. Danh sách kết nối các khối rời phải duyệt thêm để biết các khối có nằm liên tiếp hay không.

## Loại 3 điểm

### Chương 1

**3.1 · Khái niệm và hai chức năng HĐH.** HĐH là phần mềm hệ thống cung cấp môi trường thực thi và làm trung gian giữa chương trình, người dùng và phần cứng. **Quản lý tài nguyên** gồm ghi nhận trạng thái, phân phối CPU, RAM, đĩa và I/O, bảo vệ tài nguyên đã cấp và thu hồi khi hết dùng. Ví dụ, hệ thống cấp RAM và thời gian CPU khi mở trình duyệt. **Quản lý thực thi** gồm tạo tiến trình, nạp phần mã cần thiết, lập lịch, hỗ trợ đồng bộ/truyền thông và kết thúc. Ví dụ, khi tiến trình chờ đĩa, HĐH chuyển CPU sang tiến trình sẵn sàng.

Hai chức năng phối hợp trong cùng một thao tác. Chẳng hạn khi chạy trình duyệt, quản lý thực thi quyết định lúc tiến trình được chạy, trong khi quản lý tài nguyên bảo đảm nó được cấp CPU và RAM theo chính sách và không xâm phạm tài nguyên của chương trình khác.

**3.2 · Dịch vụ và khởi động.** Dịch vụ là chức năng cung cấp cho người dùng và ứng dụng. Đủ tám dịch vụ theo slide:

1. Tải và chạy chương trình, chuẩn bị thực thi và thu hồi tài nguyên.
2. Giao diện với người dùng qua dòng lệnh hoặc đồ họa.
3. Thao tác vào/ra dữ liệu với đĩa và thiết bị.
4. Làm việc với hệ thống file, như tạo, đọc, ghi, xóa tệp và quản lý thư mục.
5. Phát hiện và xử lý lỗi phần cứng hoặc phần mềm.
6. Truyền thông bằng thông điệp hoặc bộ nhớ dùng chung.
7. Cấp phát tài nguyên như CPU, RAM và thiết bị.
8. An ninh và bảo mật qua việc kiểm soát quyền.

Khi bật máy, firmware BIOS/UEFI khởi tạo phần cứng và chọn nguồn khởi động. Trình nạp đặt nhân và dữ liệu khởi động cần thiết vào RAM rồi trao quyền điều khiển. Nhân khởi tạo quản lý bộ nhớ, điều độ, thiết bị và gắn hệ thống file cần thiết, rồi khởi chạy tiến trình hệ thống đầu để mở các dịch vụ và giao diện đăng nhập.

Có thể minh họa bằng việc mở và lưu tài liệu. HĐH tải chương trình, cung cấp giao diện, thực hiện I/O và ghi file, kiểm tra quyền, phân bổ RAM, xử lý lỗi ghi và có thể chuyển dữ liệu giữa các tiến trình. Khi khởi động, trình nạp và nhân chạy trước khi các dịch vụ người dùng sẵn sàng.

**3.3 · Các thành phần HĐH.**

| Thành phần | Nhiệm vụ |
|---|---|
| Quản lý tiến trình | Tạo/xóa, tạm dừng/khôi phục, điều độ, đồng bộ, IPC và xử lý bế tắc. |
| Quản lý bộ nhớ | Theo dõi vùng trống/đã cấp, cấp phát/thu hồi, bảo vệ, cung cấp bộ nhớ ảo và ánh xạ địa chỉ. |
| Quản lý I/O và lưu trữ | Điều khiển thiết bị, tổ chức đệm và đọc/ghi khối, quản lý không gian lưu trữ. |
| Quản lý file/thư mục | Tạo/xóa, đọc/ghi, quản lý tên và ánh xạ dữ liệu đến khối trên đĩa. |
| Hỗ trợ mạng/phân tán | Quản lý thiết bị, thực hiện giao thức, truyền thông và cân bằng tải khi có hỗ trợ. |
| Bảo vệ, giao diện và tiện ích | Kiểm soát quyền, nhận lệnh qua shell hoặc GUI, cung cấp tiện ích như quản lý file. |

Ví dụ, để lưu tệp, phần quản lý file quyết định khoản mục và khối, quản lý lưu trữ cấp chỗ, điều khiển I/O chuyển yêu cầu xuống thiết bị, còn bảo vệ kiểm tra quyền. Quản lý tiến trình có thể đưa tiến trình ghi vào chờ rồi đánh thức khi I/O hoàn tất.

### Chương 2

**3.4 · Thread, mô hình đa luồng và tài nguyên.** Tiến trình sở hữu không gian địa chỉ, mã, dữ liệu, heap và file mở. Mỗi luồng có PC, thanh ghi, stack, trạng thái và ngữ cảnh lập lịch riêng. Mô hình **nhiều-một** ánh xạ nhiều luồng người dùng vào một luồng nhân, rẻ nhưng hạn chế song song và dễ chặn cả nhóm. **Một-một** hỗ trợ song song và chặn độc lập, đổi lại tăng chi phí nhân. **Nhiều-nhiều** ghép nhiều luồng người dùng vào một tập luồng nhân, linh hoạt nhưng phức tạp. Đa luồng tăng khả năng đáp ứng, chia sẻ dễ và tận dụng đa lõi, nhưng cần đồng bộ dữ liệu chung.

Ví dụ, ứng dụng có thể giữ một luồng xử lý giao diện và một luồng tải dữ liệu. Nếu cả hai cùng sửa danh sách kết quả, phải quy định ai được sửa và khi nào để tránh mất cập nhật. Đa luồng cải thiện phản hồi khi công việc được tách hợp lý, kèm chi phí quản lý và đồng bộ.

**3.5 · Ba kiểu tiến trình đồng thời.**

| Kiểu | Vấn đề cần quản lý | Ví dụ giải pháp |
|---|---|---|
| Độc lập, cạnh tranh tài nguyên | CPU, bộ nhớ và thiết bị hữu hạn. Có thể tranh chấp, bế tắc hoặc đói. | Điều độ công bằng, cấp phát, thứ tự khóa và bảo vệ tài nguyên. |
| Hợp tác qua chia sẻ | Tranh chấp dữ liệu, sai thứ tự đọc/ghi, mất cập nhật. | Mutex, semaphore hoặc monitor. Xác định đoạn nguy hiểm và điều kiện chờ. |
| Hợp tác qua thông điệp | Định danh bên nhận, thứ tự, đồng bộ gửi/nhận, đầy bộ đệm và chờ lẫn nhau. | Kênh gửi/nhận, hàng đợi có quy tắc chặn, xác nhận hoặc giao thức tránh chờ vòng. |

Ví dụ hai chương trình độc lập cùng cần máy in thì hệ thống xếp hàng. Hai luồng cùng tăng biến đếm thì thao tác đọc–sửa–ghi phải được bảo vệ. Bên gửi và nhận dùng đệm giới hạn thì cần quy định hành vi khi đầy hoặc rỗng để tránh mất thông điệp và chờ vô hạn.

**3.6 · Peterson.** Hai tiến trình i và j dùng `flag[2] = false` và `turn`. Tiến trình i thực hiện:

```text
flag[i] = true
turn = j
while flag[j] and turn == j: chờ
đoạn nguy hiểm
flag[i] = false
```

Nếu cả hai muốn vào, giá trị cuối của turn chỉ cho một bên được vượt qua, nên có **loại trừ tương hỗ**. Nếu chỉ một bên muốn vào, flag của bên kia false, nên có **tiến triển**. Khi cùng muốn, bên kia chỉ có thể vào trước một lần rồi phải nhường, nên có **chờ đợi giới hạn**. Giải pháp đơn giản nhưng chờ bận, chỉ dùng trực tiếp cho hai tiến trình, và lập luận giả định đọc/ghi nguyên tử với bộ nhớ tuần tự nhất quán. Cài trên hệ thống hiện đại cần cơ chế bộ nhớ phù hợp.

Để thấy tính loại trừ, giả sử cả hai flag đều true. Khi ấy i chỉ vượt vòng chờ nếu turn là i, còn j chỉ vượt nếu turn là j. Một giá trị turn không thể đồng thời thỏa cả hai. Khi i đã giơ cờ, nếu j hoàn tất rồi xin vào lại, j đặt turn = i, cho i cơ hội vào trước.

### Chương 3

**3.7 · Tải động, liên kết động và thư viện dùng chung.** Tải động trì hoãn nạp thủ tục tới lần gọi đầu, giúp tiết kiệm RAM với mã hiếm dùng, nhưng tăng độ trễ lần gọi đầu. Liên kết động trì hoãn phân giải địa chỉ hàm thư viện tới lúc nạp chương trình hoặc khi gọi, giúp giảm kích thước file thực thi và cập nhật thư viện thuận tiện, nhưng cần tương thích ABI và có chi phí phân giải. Thư viện dùng chung có thể ánh xạ cùng trang mã chỉ đọc vào nhiều tiến trình, tiết kiệm RAM. Dữ liệu thay đổi thường có bản riêng theo tiến trình.

Ba khái niệm giải quyết ba việc khác nhau: tải động quyết định lúc đưa mã vào bộ nhớ, liên kết động quyết định lúc gắn lời gọi với địa chỉ thư viện, thư viện dùng chung quyết định cách tái sử dụng cùng bản mã. Một thư viện có thể được liên kết động và chia sẻ trang mã giữa nhiều tiến trình.

**3.8 · Phân chương động.** Cấp một vùng liên tục vừa nhu cầu của tiến trình, tách hoặc gộp các lỗ trống. Linh hoạt hơn phân chương cố định, giảm dư thừa do kích thước phân chương đặt sẵn, nhưng có phân mảnh ngoài và quản lý lỗ phức tạp. Ví dụ lỗ 100, 500, 200, 300, 600 KB theo thứ tự, yêu cầu 212 KB. First fit chọn 500, best fit chọn 300, worst fit chọn 600. Nếu dồn bộ nhớ để di chuyển phân chương, cập nhật **base** sang vị trí mới, giữ **limit** nếu kích thước không đổi, và cập nhật metadata cấp phát.

Best fit để dư 88 KB trong lỗ đã chọn, first fit để dư 288 KB và worst fit để dư 388 KB. Kết quả này chỉ minh họa một yêu cầu. Mức phân mảnh lâu dài còn phụ thuộc các lần cấp, giải phóng và gộp vùng sau đó.

**3.9 · Phân đoạn và phân trang.** Bảng đoạn giữ base, limit và quyền theo đoạn. Với (s,d), kiểm tra đoạn, giới hạn và quyền rồi lấy base[s] + d. Phân đoạn phản ánh đơn vị logic, nên dễ bảo vệ/chia sẻ theo mô-đun nhưng độ dài thay đổi gây phân mảnh ngoài. Phân trang chia khối bằng nhau, trang có thể ở các khung rải rác, tránh phân mảnh ngoài trong cấp phát theo khung nhưng có thể dư phần trang cuối và cần bảng trang.

Ví dụ, chương trình có thể dùng một đoạn mã chỉ đọc chia sẻ với tiến trình khác và đoạn stack riêng có quyền ghi. Với phân trang, đơn vị ánh xạ có kích thước cố định nên việc tìm khung dễ hơn. Hai kỹ thuật cũng có thể kết hợp để lấy đơn vị bảo vệ theo đoạn và cấp RAM theo trang.

**3.10 · Nạp trang theo nhu cầu.** Chỉ nạp trang khi truy cập, ví dụ lần đầu gọi hàm ở trang chưa hiện diện. Phần cứng báo lỗi trang. HĐH kiểm tra địa chỉ/quyền, tìm nơi lưu trang, lấy khung hoặc chọn nạn nhân, đọc trang, cập nhật ánh xạ rồi chạy lại lệnh. Nạp trang hoàn toàn theo nhu cầu chỉ nạp khi có truy cập; nạp trước đưa thêm trang dự đoán vào RAM, có thể giảm lỗi nhưng tốn I/O nếu đoán sai. Một lệnh có thể lỗi nhiều lần vì mã lệnh, toán hạng hoặc đích ở các trang khác nhau. Mỗi lần chạy lại có thể chạm một trang chưa nạp khác, tùy kiến trúc và tính chất lệnh.

Ví dụ, giải mã lệnh đã xong nhưng phần cứng phát hiện trang chứa toán hạng chưa có trong RAM. Sau khi hệ thống nạp trang ấy và chạy lại, lệnh có thể tiếp tục lỗi ở trang chứa vùng đích. Cơ chế khởi động lại phải duy trì đúng ngữ nghĩa của lệnh.

### Chương 4

**3.11 · Cây, đồ thị không chu trình và đường dẫn.** Cây có gốc, thư mục con và mỗi nút ngoài gốc có một cha. Đồ thị không chu trình cho phép nhiều nhánh trỏ tới cùng đối tượng, giúp chia sẻ dữ liệu mà không cần nhân bản. Cần tránh tạo chu trình, duyệt trùng và giải phóng đối tượng còn tham chiếu. Đường dẫn tuyệt đối bắt đầu ở gốc, ví dụ `/home/an/a.txt`. Đường dẫn tương đối tính từ thư mục hiện hành, ví dụ `../an/a.txt` khi đang ở `/home/binh`. Dấu `.` chỉ thư mục hiện hành, `..` chỉ thư mục cha.

Ví dụ /an/doan và /binh/doan có thể dẫn đến cùng tài liệu. Khi sửa qua một đường dẫn, người kia thấy thay đổi ở cùng đối tượng. Nếu xóa một tên, hệ thống chỉ nên thu hồi dữ liệu khi cơ chế tham chiếu cho phép.

**3.12 · Danh sách kết nối và khối chỉ mục/I-node.** Cả hai cho phép file chiếm khối rải rác. Danh sách lưu con trỏ kế tiếp trong từng khối, ví dụ 7 → 12 → 4 → hết. Truy cập khối thứ ba phải lần từ đầu. Kiểu chỉ mục giữ mảng riêng [7,12,4], nên lấy khối thứ ba bằng tra chỉ mục. Nhiều thiết kế inode dùng con trỏ trực tiếp và con trỏ gián tiếp nhiều mức. Danh sách ít metadata tập trung nhưng tìm ngẫu nhiên chậm. Kiểu chỉ mục tăng chi phí metadata và có thể phải đọc khối chỉ mục, đổi lại truy cập trực tiếp tốt hơn.

Với khối logic được đánh số từ 0, muốn đọc khối logic 2, danh sách phải đọc thông tin chỉ tới 12 rồi tới 4. Chỉ mục lấy địa chỉ 4 từ mục số 2. Nếu chỉ mục chưa ở RAM, lần đọc chỉ mục vẫn là một chi phí cần tính.

**3.13 · Tính toàn vẹn hệ thống file.** Ghi file có thể cập nhật đồng thời tên, bảng cấp phát và danh sách trống. Mất điện có thể làm một khối bị thất lạc hoặc vừa trống vừa được cấp. Công cụ kiểm tra quét metadata và đối chiếu quyền sở hữu từng khối. Trong mô hình mỗi khối dữ liệu chỉ có một chủ, tổng số lần xuất hiện trong danh sách trống và trong file phải là 1. Giao tác và nhật ký gom thay đổi liên quan, cho phép chạy lại cập nhật đã cam kết hoặc hoàn tác cập nhật dở tùy thiết kế. Sao lưu hỗ trợ khôi phục khi dữ liệu bị mất hoặc hỏng.

Ví dụ, khi thêm khối vào file, hệ thống phải bỏ khối khỏi danh sách trống và thêm nó vào metadata file. Nếu chỉ thao tác đầu thành công rồi máy tắt, khối có thể bị đánh dấu đã cấp mà không thuộc file nào. Nhật ký và công cụ kiểm tra giúp xử lý các sai lệch kiểu này.

**3.14 · Danh sách kết nối trong khối và trên bảng chỉ số.** Cùng cấp phát rải rác, theo dõi thứ tự bằng chuỗi và cần điểm bắt đầu. Với 7 → 12 → 4, kiểu thứ nhất ghi liên kết trong khối 7, 12, 4. FAT ghi `FAT[7]=12; FAT[12]=4; FAT[4]=EOC`, còn khoản mục file chứa cluster đầu 7. Bảng chung dễ lần trong RAM và không chiếm phần dữ liệu của các khối file, nhưng bảng lớn chiếm RAM. Cả hai vẫn phải lần chuỗi để tìm khối logic bất kỳ nếu thiếu chỉ mục phụ.

Với FAT, để tìm khối thứ ba, hệ thống tra FAT[7] để ra 12 rồi tra FAT[12] để ra 4. Nếu bảng ở RAM, hai lần tra không cần đọc nội dung khối 7 và 12 trên đĩa. Cách này giảm thao tác I/O so với đặt liên kết trong các khối dữ liệu.

## Loại 4 điểm

### Chương 2

### 4.1 · Tiêu chí, FCFS, ưu tiên và bài tính

**a.** Mức sử dụng CPU và thông lượng cần cao. Turnaround `C−A`, thời gian đợi và thời gian phản hồi cần thấp. Xét thêm công bằng và tránh đói.

**b.** FCFS chạy theo thứ tự đến và không thu hồi CPU. Điều độ ưu tiên chọn tiến trình có độ ưu tiên cao nhất trong hàng sẵn sàng. Phiên bản không phân phối lại giữ tiến trình hiện tại tới khi xong burst hoặc bị chặn. Phiên bản có phân phối lại có thể thu hồi CPU khi tiến trình ưu tiên cao hơn đến. Aging có thể giảm đói.

**c.** P1–P4 cùng đến 0. Burst = (8, 2, 1, 4), ưu tiên = (3, 1, 2, 1), số nhỏ ưu tiên cao. Hai tiến trình ưu tiên 1 chạy theo thứ tự P2 trước P4.

- **RR q = 1.** `0 P1 1 P2 2 P3 3 P4 4 P1 5 P2 6 P4 7 P1 8 P4 9 P1 10 P4 11 P1 15`. Đoạn P1 từ 11–15 gộp các lát liên tiếp vì chỉ còn P1.
- **Ưu tiên không phân phối lại.** `0 P2 2 P4 6 P3 7 P1 15`.

| Thuật toán | C theo thứ tự P1–P4 | W theo thứ tự P1–P4 | W trung bình |
|---|---|---|---:|
| RR | 15, 6, 3, 11 | 7, 4, 2, 7 | **5** |
| Ưu tiên | 15, 2, 7, 6 | 7, 0, 6, 2 | **3,75** |

**Trình bày phép tính.** Với RR, sau bốn lượt đầu hàng đợi còn P1, P2 và P4 vì P3 đã xong ở t = 3. P2 chạy lượt thứ hai ở 5–6 và kết thúc. P4 chạy lượt cuối ở 10–11. Sau đó P1 dùng tiếp CPU đến t = 15. Vì mọi tiến trình đến ở t = 0, trừ độ dài chạy CPU khỏi thời điểm kết thúc, được `((15−8) + (6−2) + (3−1) + (11−4))/4 = 20/4 = 5`.

Với ưu tiên không phân phối lại, P2 và P4 cùng mức 1 nên chọn P2 trước theo thứ tự đề. P4 chạy tiếp, rồi P3 mức 2 và P1 mức 3. Thời gian chờ trung bình là `((15−8) + (2−2) + (7−1) + (6−4))/4 = 15/4 = 3,75`.

### 4.2 · SJF, SRTF và bài tính

**a.** SJF không phân phối lại chọn burst ngắn nhất trong số tiến trình đã đến, rồi để chạy hết burst. SRTF là dạng có phân phối lại, luôn chọn tiến trình có thời gian còn lại ngắn nhất.

**b.** Ưu tiên có phân phối lại thu hồi CPU khi xuất hiện tiến trình ưu tiên cao hơn. Không phân phối lại chỉ chọn lại khi tiến trình đang chạy kết thúc burst, bị chặn hoặc tự nhường CPU.

**c.** P1–P4 có thời điểm đến (0,2,3,4) và burst (8,4,2,5).

- **SJF.** `0 P1 8 P3 10 P2 14 P4 19`.
- **SRTF.** `0 P1 2 P2 3 P3 5 P2 8 P4 13 P1 19`. Lúc 8, P4 còn 5 còn P1 còn 6.

| Thuật toán | C theo thứ tự P1–P4 | W = C−A−B | W trung bình |
|---|---|---|---:|
| SJF | 8, 14, 10, 19 | 0, 8, 5, 10 | **5,75** |
| SRTF | 19, 8, 5, 13 | 11, 2, 0, 4 | **4,25** |

**Giải thích các lần chọn.** Với SJF, t = 0 chỉ có P1. Nó chạy đến t = 8 dù P2, P3, P4 đến trong lúc đó. Tại t = 8, cả ba đã sẵn sàng, lần lượt chọn burst 2, 4 và 5. Trung bình là `((8−0−8) + (14−2−4) + (10−3−2) + (19−4−5))/4 = 23/4 = 5,75`.

Với SRTF, lúc 2, P1 còn 6 còn P2 cần 4 nên chuyển sang P2. Lúc 3, P2 còn 3 còn P3 cần 2 nên chuyển sang P3. Lúc 4, P3 chỉ còn 1 nên tiếp tục dù P4 đến. Lúc 5, P2 còn 3 và được chạy đến 8, sau đó P4 chạy đến 13 rồi đến lượt P1. Trung bình là `((19−0−8) + (8−2−4) + (5−3−2) + (13−4−5))/4 = 17/4 = 4,25`.

### 4.3 · Giải pháp phần cứng và triết gia với Test-and-Set

**a.** Cấm ngắt trong đoạn rất ngắn có thể tránh bị chuyển CPU trên một lõi, chỉ thích hợp cho mã nhân. Nó không ngăn lõi khác truy cập và kéo dài độ trễ ngắt. Lệnh nguyên tử như Test-and-Set hoặc Compare-and-Swap giúp giành khóa trên đa lõi. Test-and-Set đặt khóa và trả giá trị cũ trong cùng một thao tác.

**b.** Dùng một khóa chung để chỉ một người lấy cả hai đũa và ăn tại một thời điểm. Khởi tạo khóa false:

```text
mỗi triết gia:
    lặp:
        suy_nghĩ()
        while TestAndSet(lock): chờ_bận()
        lấy_cả_hai_đũa()
        ăn()
        đặt_cả_hai_đũa()
        nhả_khóa(lock)  # ghi false với release
```

**c.** Giải pháp trên không tạo chờ vòng vì người giữ khóa không chờ khóa khác và sở hữu độc quyền hai đũa. Giả sử người giữ luôn được chạy tiếp và sẽ nhả khóa. Có thể đói vì Test-and-Set không công bằng. Nếu dùng mỗi đũa một khóa và mọi người giữ đũa trái trong lúc đợi đũa phải, vẫn có thể bế tắc. Một cách tăng song song là lấy các khóa đũa theo một thứ tự toàn cục.

**Lập luận về đoạn nguy hiểm.** Đoạn từ lấy đũa đến trả đũa nằm trong cùng vùng khóa. Test-and-Set cho tối đa một người nhận giá trị cũ false, nên hai người không thể cùng lấy đũa. Vì một khóa bảo vệ cả vùng, không có trạng thái A giữ đũa trái và chờ đũa phải trong lúc B đang giữ đũa phải. Tuy vậy, một người có thể liên tục thua khi tranh khóa, nên thiếu bảo đảm chờ hữu hạn.

### 4.4 · Semaphore và bộ đệm hữu hạn

**a.** Semaphore hỗ trợ `wait` và `signal` nguyên tử. Semaphore nhị phân `mutex = 1` bảo vệ đoạn nguy hiểm với `wait(mutex)` trước và `signal(mutex)` sau.

**b.** Với đệm N ô, đặt `empty = N, full = 0, mutex = 1`.

```text
producer:
    lặp:
        x = tạo()
        wait(empty)
        wait(mutex)
        đưa x vào đệm
        signal(mutex)
        signal(full)

consumer:
    lặp:
        wait(full)
        wait(mutex)
        x = lấy từ đệm
        signal(mutex)
        signal(empty)
        dùng(x)
```

`empty` ngăn ghi vào đệm đầy, `full` ngăn đọc đệm rỗng và `mutex` bảo vệ dữ liệu/chỉ số đệm. Chờ empty hoặc full trước khi lấy mutex để bên kia vẫn có thể thay đổi đệm.

**Kiểm tra tính đúng.** Ban đầu đệm rỗng nên người tiêu dùng chờ ở full. Khi người sản xuất ghi xong, nó báo full để cho phép lấy một mục. Mỗi lần lấy xong báo empty để trả lại một chỗ trống. Nếu người sản xuất giữ mutex rồi mới chờ empty trong lúc đệm đầy, người tiêu dùng không lấy được mutex để làm trống đệm. Thứ tự trong lời giải tránh tình huống đó.

### 4.5 · Monitor và bộ đệm hữu hạn

**a.** Monitor đóng gói dữ liệu và thủ tục, tại một thời điểm chỉ một luồng thực thi trong monitor. `wait(condition)` nhả khóa và ngủ, rồi lấy lại khóa trước khi chạy tiếp. `signal` đánh thức luồng phù hợp.

**b.** Dùng hai biến điều kiện và kiểm tra bằng while để bảo đảm điều kiện đúng khi lấy lại khóa.

```text
monitor Buffer:
    đệm vòng N ô, count = 0, in = 0, out = 0
    condition notFull, notEmpty

    put(x):
        while count == N:
            wait(notFull)
        data[in] = x
        in = (in + 1) mod N
        count += 1
        signal(notEmpty)

    get():
        while count == 0:
            wait(notEmpty)
        x = data[out]
        out = (out + 1) mod N
        count -= 1
        signal(notFull)
        return x
```

**Kiểm tra tính đúng.** Nếu đệm đầy, put chờ ở notFull và nhả khóa monitor, cho get chạy. Nếu đệm rỗng, get chờ ở notEmpty và nhả khóa cho put. Khi được đánh thức, luồng lấy lại khóa và kiểm tra lại count. Chỉ thủ tục đang giữ khóa mới sửa count hoặc hai chỉ số, vì vậy mỗi lần thêm hoặc lấy đều cập nhật đệm nhất quán.

### Chương 3

### 4.6 · Phân trang và đổi địa chỉ

**a.** Chia không gian logic thành trang và RAM thành các khung bằng kích thước trang. Bảng trang ánh xạ từng trang tới khung, nên các trang của tiến trình không cần nằm liền nhau trong RAM.

**b.** Với địa chỉ logic A và kích thước trang S, `p = A div S`, `d = A mod S`. Tra bảng trang để lấy f nếu mục hợp lệ và hiện diện. Địa chỉ vật lý bằng `f × S + d`.

**c.** Có 4 trang nên số trang dùng 2 bit. Kích thước 2.048 = 2¹¹ byte nên offset dùng 11 bit. Địa chỉ logic dùng **13 bit**. Nếu hỏi thêm địa chỉ vật lý, 32 khung dùng 5 bit, tổng **16 bit**.

| A | Trang p | Offset d | Khung | Kết quả |
|---:|---:|---:|---:|---|
| 1.000 | 0 | 1.000 | 3 | **7.144** |
| 2.500 | 1 | 452 | 0 | **452** |
| 5.000 | 2 | 904 | ô trống | **Lỗi trang nếu trang hợp lệ nhưng chưa hiện diện**. Chưa tính được địa chỉ vật lý. Nếu mục đánh dấu địa chỉ không hợp lệ thì báo lỗi truy cập. |

**Thay số.** Địa chỉ 1.000 = 0 × 2.048 + 1.000. Tra trang 0 được khung 3, nên kết quả là 3 × 2.048 + 1.000 = **7.144**. Địa chỉ 2.500 = 1 × 2.048 + 452, trang 1 ở khung 0 nên kết quả là 0 × 2.048 + 452 = **452**. Địa chỉ 5.000 = 2 × 2.048 + 904. Bảng không cung cấp khung cho trang 2. Nếu đó là trang hợp lệ đang vắng, hệ thống phải xử lý lỗi trang trước khi ánh xạ tiếp.

### 4.7 · LRU và đồng hồ

**a.** LRU loại trang có lần dùng gần nhất xa nhất trong quá khứ. Mỗi lần truy cập, kể cả hit, cập nhật độ gần đây.

**b.** Đồng hồ dùng bit R và con trỏ. Khi truy cập hoặc nạp trang đặt R = 1. Khi cần thay, nếu R = 1 thì đặt 0 và tiến con trỏ. Gặp R = 0 thì thay và tiến con trỏ sang khung sau. Quy ước nạp các khung trống 1–5 theo thứ tự, con trỏ ban đầu ở khung 1. Hit không dịch con trỏ.

**c.** Chuỗi `1,2,3,4,5,3,4,1,6,7,8,7,8,9,7,8,9,5`. Bảng ghi trang bị loại. Vị trí con trỏ là sau bước hiện tại.

| Bước | Trang | LRU | Đồng hồ | Khung đồng hồ 1–5 | Bit R | Con trỏ |
|---:|---:|---|---|---|---|---:|
| 1 | 1 | Nạp vào khung trống | Nạp vào khung trống | 1 | 1–––– | 2 |
| 2 | 2 | Nạp vào khung trống | Nạp vào khung trống | 1 2 | 11––– | 3 |
| 3 | 3 | Nạp vào khung trống | Nạp vào khung trống | 1 2 3 | 111–– | 4 |
| 4 | 4 | Nạp vào khung trống | Nạp vào khung trống | 1 2 3 4 | 1111– | 5 |
| 5 | 5 | Nạp vào khung trống | Nạp vào khung trống | 1 2 3 4 5 | 11111 | 1 |
| 6 | 3 | Hit | Hit | 1 2 3 4 5 | 11111 | 1 |
| 7 | 4 | Hit | Hit | 1 2 3 4 5 | 11111 | 1 |
| 8 | 1 | Hit | Hit | 1 2 3 4 5 | 11111 | 1 |
| 9 | 6 | 2 | 1 | 6 2 3 4 5 | 10000 | 2 |
| 10 | 7 | 5 | 2 | 6 7 3 4 5 | 11000 | 3 |
| 11 | 8 | 3 | 3 | 6 7 8 4 5 | 11100 | 4 |
| 12 | 7 | Hit | Hit | 6 7 8 4 5 | 11100 | 4 |
| 13 | 8 | Hit | Hit | 6 7 8 4 5 | 11100 | 4 |
| 14 | 9 | 4 | 4 | 6 7 8 9 5 | 11110 | 5 |
| 15 | 7 | Hit | Hit | 6 7 8 9 5 | 11110 | 5 |
| 16 | 8 | Hit | Hit | 6 7 8 9 5 | 11110 | 5 |
| 17 | 9 | Hit | Hit | 6 7 8 9 5 | 11110 | 5 |
| 18 | 5 | 1 | Hit | 6 7 8 9 5 | 11111 | 5 |

**Kết quả.** LRU nạp 1,2,3,4,5 rồi thay **2→6, 5→7, 3→8, 4→9, 1→5**, tổng **10 lỗi trang**. Đồng hồ nạp 1,2,3,4,5 rồi thay **1→6, 2→7, 3→8, 4→9**, tổng **9 lỗi trang**. Lần truy cập 5 cuối cùng là hit với đồng hồ.

**Minh họa quyết định thay trang.** Ngay trước lần nạp 6, thứ tự cũ đến mới theo LRU là 2, 5, 3, 4, 1, nên loại 2. Đồng hồ lúc đó trỏ khung 1 và cả năm bit R đều bằng 1. Nó quét một vòng để xóa bit rồi quay lại khung 1, thay trang 1 bằng 6. Sau lần nạp 9, khung 5 vẫn giữ trang 5 trong đồng hồ. LRU đã loại 5 ở lần nạp 7, nên khi tham chiếu 5 lần cuối phải nạp lại.

### 4.8 · Buddy

**a.** Làm tròn yêu cầu lên lũy thừa 2. Nếu chưa có khối đúng cỡ, lấy khối lớn hơn và tách đôi nhiều lần. Khi giải phóng, chỉ gộp hai khối cùng cỡ có chung khối cha và đều trống. Khối buddy có thể tìm bằng XOR giữa địa chỉ đầu tương đối và kích thước khối.

**b.** So với phân chương cố định, buddy linh hoạt về cỡ và số khối đang cấp, nhưng có thêm chi phí tách/gộp. So với phân chương động cấp sát nhu cầu, buddy dễ tìm khối và gộp an toàn hơn, nhưng có phân mảnh trong do làm tròn và vẫn có thể thiếu một khối lớn liền nhau dù tổng chỗ trống đủ.

**c.** 1 MB = 1.024 KB. Chọn khối thấp địa chỉ nhất trong các khối có cỡ phù hợp nhỏ nhất, hoặc tách khối trống lớn hơn khi cần. Khoảng nửa mở tính theo KB.

| Tiến trình | Yêu cầu | Khối cấp | Khoảng | Dư trong khối |
|---|---:|---:|---|---:|
| A | 120 | 128 | [0,128) | 8 |
| B | 210 | 256 | [256,512) | 46 |
| C | 150 | 256 | [512,768) | 106 |
| D | 40 | 64 | [128,192) | 24 |

Còn trống [192,256) và [768,1024), tổng **320 KB**. Tổng phân mảnh trong **184 KB**. Có thể vẽ cây bằng cách tách 1.024 → hai khối 512, tách khối trái đến 128 cho A, lấy [256,512) cho B, tách khối phải cho C, rồi tách [128,256) cho D.

**Diễn giải từng lần cấp.** A cần 120 KB nên tách khối trái 512 thành hai khối 256, rồi tách [0,256) thành hai khối 128 và cấp [0,128). B cần 210 KB nên lấy khối 256 còn trống [256,512). C cần 150 KB nên tách [512,1024) thành hai khối 256 và lấy [512,768). D cần 40 KB nên tách [128,256) thành hai khối 64 và lấy [128,192). Kiểm tra: tổng yêu cầu **520 KB**, tổng đã cấp **704 KB**, tổng trống **320 KB**, nên 520 + 184 + 320 = **1.024 KB**.

### Chương 4

### 4.9 · Cấp phát liên tiếp và bảng FAT

**a.** Cấp một dải khối liên tiếp, lưu khối đầu b và độ dài, khối logic i nằm ở b+i. Nên dùng cho file có kích thước biết trước, ít tăng trưởng, hoặc cần truy cập tuần tự/ trực tiếp nhanh. Hạn chế là phân mảnh ngoài và khó mở rộng nếu vùng kế tiếp đã bận.

**b.** Xác định sector bắt đầu volume USB, đọc boot sector và giải mã BPB theo little-endian. Lấy byte/sector, số sector dự phòng, số bảng FAT và số sector mỗi FAT. FAT đầu bắt đầu tại sector tương đối bằng số sector dự phòng. Đọc đúng số sector của một bảng vào đệm đủ lớn. Chọn bản FAT đang hoạt động nếu định dạng/cờ BPB yêu cầu. Giải mã từng ô theo FAT12/16/32. Mã ở phần c giả định **FAT16** và bảng đã có trong RAM. Với ảnh toàn đĩa, cộng offset volume vào địa chỉ đọc.

**c.** Mã dưới đây đọc trực tiếp bytes FAT16 little-endian. `lastCluster` là cluster lớn nhất của vùng dữ liệu, lấy từ BPB và kích thước volume. Hai ô 0–1 dành riêng. Tách bài liệt kê trống và bài lần chuỗi để có thể gọi độc lập.

```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <iostream>
#include <vector>

std::uint16_t le16(const std::uint8_t* p) {
    return std::uint16_t(p[0] | (unsigned(p[1]) << 8));
}

void printFreeFat16(const void* fat, std::size_t bytes,
                    std::size_t lastCluster, std::size_t n) {
    auto p = static_cast<const std::uint8_t*>(fat);
    if (!p || bytes / 2 <= 2 || lastCluster < 2) return;
    auto end = std::min({lastCluster, bytes / 2 - 1,
                         std::size_t(0xFFEF)});
    for (std::size_t c = 2; c <= end && c - 2 < n; ++c) {
        if (le16(p + 2 * c) == 0) std::cout << c << ' ';
    }
    std::cout << '\n';
}

bool printChainFat16(const void* fat, std::size_t bytes,
                     std::size_t lastCluster, std::uint16_t first) {
    if (first == 0) return true;  // File rỗng
    auto p = static_cast<const std::uint8_t*>(fat);
    if (!p || bytes / 2 <= 2) return false;
    auto end = std::min({lastCluster, bytes / 2 - 1,
                         std::size_t(0xFFEF)});
    std::vector<bool> seen(end + 1);
    std::size_t c = first;
    for (;;) {
        if (c < 2 || c > end || seen[c]) return false;
        seen[c] = true;
        std::cout << c << ' ';
        c = le16(p + 2 * c);
        if (c >= 0xFFF8) {
            std::cout << '\n';
            return true;
        }
    }
}
```

Ví dụ FAT[5] = 8, FAT[8] = 9, FAT[9] = 0xFFFF thì in **5 8 9**. Hàm trả false với chuỗi có vòng, khối hỏng 0xFFF7, mục dành riêng hoặc liên kết ra ngoài vùng dữ liệu.

**Giải thích giới hạn duyệt.** N cluster dữ liệu đầu tiên bắt đầu từ số 2, do đó chỉ xét 2 đến N+1 nếu volume còn đủ. Khi lần chuỗi từ n, mỗi vòng in cluster hiện tại rồi tra mục cùng chỉ số để biết cluster kế tiếp. Dừng ở EOC và báo lỗi nếu liên kết không hợp lệ. Ví dụ nếu FAT[2..6] lần lượt là 0, 0xFFFF, 0, 7, 0, thì trong năm cluster dữ liệu đầu phải in **2, 4 và 6**.

### 4.10 · FAT, ROOT và đọc khoản mục FAT16

**a.** Danh sách kết nối trên bảng chỉ số dùng một bảng chung, mỗi ô ứng với một cluster. Khoản mục thư mục giữ cluster đầu. Ví dụ file bắt đầu ở 5, FAT[5] = 8 và FAT[8] = EOC, file dùng cluster 5 và 8. Cách này dùng trọn khối dữ liệu và cho phép lần chuỗi trong RAM, nhưng bảng chiếm bộ nhớ và truy cập ngẫu nhiên vẫn phải lần chuỗi.

**b.** Với FAT16, đọc boot sector và lấy byte/sector B, số sector dự phòng R, số bảng FAT F, số sector mỗi FAT S và số mục ROOT E. Tính `rootStart = R + F×S`, `rootSectors = ceil(E×32/B)`. Đọc rootSectors sector từ rootStart tương đối đầu volume. Duyệt tối đa E khoản mục, mỗi mục 32 byte.

**c.** In tên và độ dài file, đồng thời tìm cluster đầu theo tên. Mã xử lý tên ngắn, chấp nhận tên có phần mở rộng nếu có và so sánh không phân biệt hoa thường ASCII. Dùng `le16` ở câu 4.9 và thêm các header sau:

```cpp
#include <cctype>
#include <string>

std::uint32_t le32(const std::uint8_t* p) {
    return std::uint32_t(le16(p)) | (std::uint32_t(le16(p + 2)) << 16);
}

std::string trimSpaces(std::string s) {
    while (!s.empty() && s.back() == ' ') s.pop_back();
    return s;
}

std::string upperAscii(std::string s) {
    for (char& c : s) {
        if (c >= 'a' && c <= 'z') c = char(c - 'a' + 'A');
    }
    return s;
}

void listRootFat16(const void* root, std::size_t bytes,
                   std::size_t rootEntries, const std::string& wanted) {
    auto base = static_cast<const std::uint8_t*>(root);
    if (!base) return;
    auto count = std::min(rootEntries, bytes / 32);
    bool found = false;
    for (std::size_t i = 0; i < count; ++i) {
        auto p = base + 32 * i;
        if (p[0] == 0) break;
        auto attr = p[11];
        if (p[0] == 0xE5 || attr == 0x0F || (attr & 0x18)) continue;
        auto name = trimSpaces(std::string(reinterpret_cast<const char*>(p), 8));
        if (!name.empty() && p[0] == 0x05) name[0] = char(0xE5);
        auto ext = trimSpaces(std::string(reinterpret_cast<const char*>(p + 8), 3));
        if (!ext.empty()) name += "." + ext;
        std::cout << name << ' ' << le32(p + 28) << " byte\n";
        if (upperAscii(name) == upperAscii(wanted)) {
            std::cout << "  Cluster đầu: " << le16(p + 26) << '\n';
            found = true;
        }
    }
    if (!found) std::cout << "Không tìm thấy file\n";
}
```

Byte đầu 0x00 đánh dấu hết mục đang dùng. Byte 0xE5 đánh dấu mục xóa. Mặt nạ 0x18 bỏ nhãn volume và thư mục. Kích thước file lấy tại byte 28–31, cluster đầu FAT16 tại byte 26–27.

**Ví dụ đọc ROOT.** Với R = 1, F = 2, S = 9, B = 512, E = 224, ROOT bắt đầu ở sector 1 + 2 × 9 = **19**. Kích thước là 224 × 32 = 7.168 byte, tức **14 sector**, nên đọc các sector 19–32. Nếu một khoản mục hợp lệ mang tên REPORT.TXT, cluster đầu là 5 và độ dài là 1.500 byte, chương trình in tên và 1.500 byte khi liệt kê. Khi tìm REPORT.TXT, nó in thêm cluster đầu 5.

