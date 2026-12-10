# Lời giải ngân hàng câu hỏi thi Hệ điều hành

Tài liệu giải **69 câu** trong ảnh, giữ nguyên số câu và thứ tự chương của ngân hàng. Mã đồng bộ dùng mã giả, còn hai bài FAT16 ở cuối dùng C++. Quy ước bài điều độ là không tính chi phí chuyển ngữ cảnh, dùng thứ tự đến để phá hòa, và `W = C − A − B` với C là lúc hoàn thành, A là lúc đến và B là tổng thời gian chạy CPU.

## Loại 1 điểm

### Chương 1

**1.1 · Giao diện lập trình của HĐH.** Chương trình yêu cầu dịch vụ của HĐH qua lời gọi hệ thống. Hàm thư viện thường chuẩn bị tham số và thực hiện lời gọi tương ứng. Nhân kiểm tra yêu cầu, thực hiện thao tác và trả kết quả hoặc mã lỗi. Ví dụ, mở tệp, đọc tệp và tạo tiến trình.

**1.2 · Xử lý theo mẻ.** Gom các công việc thành mẻ và chạy lần lượt. Khi một công việc kết thúc, trình giám sát tự nạp việc kế tiếp, giảm thời gian chuyển thủ công và tăng mức sử dụng máy. Hệ thống xử lý theo mẻ tự động cần phần mềm giám sát, một dạng HĐH sơ khai.

**1.3 · Đa chương trình.** Giữ nhiều chương trình trong bộ nhớ. Khi một tiến trình chờ I/O, CPU chạy tiến trình sẵn sàng khác để giảm thời gian rỗi. Phần cứng cần đủ RAM, cơ chế bảo vệ hoặc ánh xạ bộ nhớ, và hỗ trợ I/O bất đồng bộ như ngắt và DMA. Ngắt báo sự kiện cho CPU, DMA chuyển khối dữ liệu với ít can thiệp của CPU.

**1.4 · Các thành phần của hệ thống máy tính.** Phần cứng cung cấp CPU, RAM, đĩa và thiết bị. HĐH quản lý, phân phối và bảo vệ tài nguyên, cung cấp dịch vụ cho chương trình. Chương trình ứng dụng và tiện ích giải quyết công việc. Người dùng tương tác qua chương trình hoặc giao diện HĐH.

**1.5 · Chia sẻ thời gian.** HĐH luân phiên cấp CPU cho các tiến trình sẵn sàng theo những lượng tử thời gian ngắn. Ngắt đồng hồ cho phép thu hồi CPU khi hết lượt. Việc luân phiên nhanh giúp nhiều người hoặc công việc tương tác và nhận phản hồi trong thời gian ngắn.

### Chương 2

**1.6 · Tiến trình và chương trình.** Chương trình là tập lệnh và dữ liệu tĩnh. Tiến trình là một thể hiện đang thực thi, có PID, trạng thái, bộ đếm lệnh, thanh ghi, bộ nhớ và tài nguyên. Một chương trình có thể sinh nhiều tiến trình. Bốn thao tác quản lý gồm tạo, kết thúc, tạm đình chỉ và khôi phục.

**1.7 · Tạo và kết thúc tiến trình.** Cấp PID và PCB, thiết lập không gian địa chỉ, tài nguyên và ngữ cảnh ban đầu, rồi đưa tiến trình vào hàng đợi sẵn sàng sau khi được tiếp nhận. Tiến trình có thể kết thúc bình thường, tự báo lỗi, gặp lỗi nghiêm trọng, hoặc bị tiến trình khác/HĐH kết thúc theo quyền.

**1.8 · Thread.** Thread là luồng thực thi trong tiến trình, có PC, thanh ghi và stack riêng, dùng chung tài nguyên của tiến trình. Luồng mức người dùng do thư viện quản lý. Luồng mức nhân được nhân nhận biết và lập lịch trực tiếp.

**1.9 · Round Robin.** Tiến trình sẵn sàng xếp FIFO, chạy tối đa một lượng tử q rồi vào cuối hàng nếu chưa xong. Ví dụ, A và B đến lúc 0, CPU burst lần lượt 3 và 2, q = 2. Lịch A 0–2, B 2–4, A 4–5. Chờ A = 5 − 3 = 2, B = 4 − 2 = 2, trung bình **2**.

**1.10 · PCB.** Chứa PID, trạng thái, PC và thanh ghi, thông tin điều độ và mức ưu tiên, thông tin quản lý bộ nhớ, thống kê sử dụng CPU, cùng thông tin I/O như file đang mở và thiết bị đang dùng.

**1.11 · Tiêu chí điều độ.** Tăng mức sử dụng CPU và thông lượng. Giảm thời gian hoàn thành kể từ lúc đến (turnaround), tổng thời gian chờ ở hàng sẵn sàng, và thời gian phản hồi từ lúc đến đến lần đầu được phục vụ. Xét thêm tính công bằng, tránh đói và đáp ứng hạn chót khi phù hợp.

**1.12 · FCFS.** Tiến trình đến trước chạy trước, giữ CPU đến khi xong burst hoặc bị chặn. Ví dụ A, B, C đến cùng lúc theo thứ tự đó, burst 4, 2, 1. Lịch A 0–4, B 4–6, C 6–7. Chờ 0, 4, 6. Trung bình **10/3**.

### Chương 3

**1.13 · Địa chỉ logic và vật lý.** Địa chỉ logic do CPU tạo theo không gian địa chỉ của tiến trình. Địa chỉ vật lý xác định vị trí thực trong RAM. MMU thực hiện ánh xạ khi chạy.

**1.14 · Phân chương cố định.** Chia RAM thành các phân chương có kích thước cố định, có thể bằng hoặc khác nhau. Mỗi phân chương chứa tối đa một tiến trình tại một thời điểm. Dễ quản lý, nhưng số tiến trình đồng trú bị giới hạn và phần còn dư trong phân chương gây phân mảnh trong.

**1.15 · Ánh xạ khi phân chương.** Thanh ghi base chứa địa chỉ đầu vùng cấp phát, limit là kích thước vùng hợp lệ. Với offset d, nếu `0 ≤ d < limit`, địa chỉ vật lý = `base + d`. Nếu vượt giới hạn, phần cứng báo lỗi. Ví dụ base 8.000, limit 600, d = 250 cho địa chỉ 8.250.

**1.16 · Phân đoạn.** Chia chương trình thành các đoạn logic có độ dài thay đổi, như mã, dữ liệu và stack. Dễ bảo vệ, chia sẻ và tổ chức theo từng đoạn. Nhược điểm là phân mảnh ngoài, khó cấp phát và có thể phải dồn vùng trống nếu hỗ trợ di chuyển.

**1.17 · Ánh xạ khi phân đoạn.** Địa chỉ logic `(s,d)` có số đoạn và độ lệch. Kiểm tra s hợp lệ, quyền truy cập và `0 ≤ d < limit[s]`, rồi tính `base[s] + d`. Ví dụ đoạn 2 có base 5.000 và limit 300. Địa chỉ (2,100) cho 5.100, (2,300) lỗi.

### Chương 4

**1.18 · Lợi ích của file và quy tắc tên.** File cho phép gom dữ liệu có liên quan dưới một tên, lưu lâu dài, tổ chức, truy cập, bảo vệ hoặc chia sẻ mà ứng dụng không phải biết vị trí vật lý. Khi đặt tên, xét độ dài, ký tự cấm, dấu cách, phần mở rộng, phân biệt hoa thường và tên dành riêng theo hệ thống.

**1.19 · Thư mục và vị trí khoản mục.** Thư mục chứa các khoản mục ánh xạ tên tới thông tin của file/thư mục con hoặc tới nơi lưu thông tin, chẳng hạn inode. Các khoản mục không bắt buộc nằm gần nhau trên đĩa. Vị trí tùy cách lưu các khối của thư mục. Thuộc tính của một file cũng có thể lưu ngoài khoản mục.

**1.20 · HĐH có cần biết mọi cấu trúc file không?** HĐH có thể cung cấp file thường như dãy byte để ứng dụng tự diễn giải, chẳng hạn định dạng ảnh hay CSDL. Hỗ trợ riêng một định dạng có thể giúp khai thác và kiểm soát thuận tiện, nhưng làm HĐH lớn và kém linh hoạt hơn.

## Loại 2 điểm

### Chương 1

**2.1 · Các thành phần cơ bản của HĐH.** Quản lý tiến trình (tạo, lập lịch, kết thúc), bộ nhớ (cấp, thu hồi, ánh xạ), file và thư mục (lưu, tìm, bảo vệ), I/O và lưu trữ (điều khiển thiết bị), hỗ trợ mạng (giao thức và truyền thông), bảo vệ và giao diện người dùng (kiểm soát truy cập, CLI/GUI và tiện ích).

**2.2 · Nhân và chế độ thực thi.** Nhân là phần cốt lõi, quản lý tài nguyên và thực hiện dịch vụ thiết yếu. Chế độ nhân cho phép lệnh đặc quyền và điều khiển phần cứng. Chế độ người dùng giới hạn quyền ứng dụng. Lời gọi hệ thống, ngắt hoặc ngoại lệ chuyển quyền điều khiển đến trình xử lý trong nhân theo cơ chế của CPU, sau đó có thể trả về chế độ người dùng.

**2.3 · Nguyên khối và phân lớp.** Nguyên khối đặt nhiều dịch vụ trong một không gian nhân, gọi trực tiếp nhanh nhưng các phần phụ thuộc nhau và lỗi có thể lan rộng. Phân lớp chia chức năng thành tầng, tầng trên dùng dịch vụ tầng kề bên dưới trong mô hình slide. Ranh giới rõ giúp kiểm thử, bảo trì, song khó chia tầng hợp lý và có thể tăng chi phí khi lời gọi đi qua nhiều tầng.

**2.4 · Vi nhân so với nguyên khối và phân lớp.** Vi nhân giữ cơ chế thiết yếu như lập lịch, IPC và phần quản lý địa chỉ cơ bản. Dịch vụ như file có thể chạy thành tiến trình riêng. So với nguyên khối, vi nhân dễ cô lập lỗi và thay dịch vụ hơn, đổi lại tốn IPC và chuyển chế độ. Phân lớp tổ chức phụ thuộc theo tầng, có lợi cho kiểm thử, nhưng bản thân việc chia tầng không bảo đảm các dịch vụ nằm trong không gian địa chỉ riêng.

**2.5 · Đa chương trình và hiệu suất CPU.** A cần CPU 2, chờ I/O 6, rồi cần CPU 2. B cần CPU 6. Nếu chạy hết A rồi chạy B, CPU bận 10/16 = **62,5%**. Nếu cho B chạy 2–8 trong lúc A chờ, CPU chạy A 0–2, B 2–8, A 8–10, bận 10/10 = **100%** trong ví dụ, bỏ qua chi phí chuyển đổi.

**2.6 · Phân lớp so với nguyên khối và vi nhân.** Tầng trên xây trên dịch vụ tầng dưới nên dễ xác định trách nhiệm và thay đổi có kiểm soát. Khó xác định ranh giới và có thêm chi phí qua tầng. Nguyên khối ưu tiên lời gọi trực tiếp, nhưng ít cách ly lỗi nội bộ. Vi nhân định ranh giới theo đặc quyền và không gian tiến trình, tăng cách ly nhưng thêm IPC. Tổ chức phân lớp có thể kết hợp với một trong hai kiến trúc nhân.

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

**2.8 · Điều độ tiến trình và luồng.** Điều độ chọn thực thể sẵn sàng để chạy. Hệ thống đa luồng thường lập lịch luồng mức nhân. Thư viện có thể điều độ luồng người dùng trong phạm vi tiến trình, tùy mô hình ánh xạ. Điều độ có phân phối lại cho phép thu hồi CPU khi hết lượng tử hoặc có thực thể phù hợp hơn. Không phân phối lại để thực thể chạy đến khi xong, bị chặn hoặc tự nhường.

**2.9 · Triết gia ăn cơm dùng semaphore, tránh bế tắc.** Mỗi đũa có semaphore nhị phân 1. Thêm semaphore `room = N−1`. Mỗi người `wait(room); wait(left); wait(right); ăn; signal(right); signal(left); signal(room)`. Với N người và N đũa, tối đa N−1 người tranh đũa nên không thể có vòng chờ đủ N người. Công bằng còn phụ thuộc thứ tự đánh thức và điều độ.

**2.10 · Chuyển ngữ cảnh.** Khi có ngắt, lời gọi hệ thống, chờ I/O hoặc thu hồi CPU, nhân lưu PC, SP, thanh ghi và trạng thái của tiến trình hiện tại, cập nhật PCB và hàng đợi. Bộ điều độ chọn tiến trình mới. Nhân chuyển không gian địa chỉ khi cần, khôi phục ngữ cảnh rồi tiếp tục chạy. Thời gian này là chi phí điều độ.

**2.11 · Luồng mức người dùng và nhân.** Luồng người dùng do thư viện tạo và điều độ, thường rẻ để chuyển và dễ tùy biến. Trong mô hình nhiều-một, một lời gọi chặn có thể chặn toàn bộ tiến trình và các luồng không chạy song song trên nhiều lõi. Luồng nhân do HĐH lập lịch, có thể chạy song song và một luồng chặn không nhất thiết chặn luồng khác, nhưng quản lý và chuyển đổi tốn tài nguyên hơn.

**2.12 · Test-and-Set.** Lệnh nguyên tử trả giá trị cũ rồi đặt khóa thành true. Khởi tạo khóa false, lặp `while TestAndSet(lock) {}`, vào đoạn nguy hiểm khi nhận false, rồi nhả khóa bằng thao tác ghi false với ngữ nghĩa release. Đơn giản và dùng được trên đa lõi với bảo đảm thứ tự bộ nhớ phù hợp. Nhược điểm là chờ bận, tranh chấp bộ nhớ và có thể đói vì không có thứ tự FIFO.

### Chương 3

**2.13 · Tăng tốc tra bảng trang và bảng nhiều mức.** TLB giữ ánh xạ trang → khung đã dùng. Hit thì lấy khung ngay, miss thì đi qua bảng trang rồi điền TLB nếu ánh xạ hợp lệ. TLB miss không đồng nghĩa lỗi trang. Bảng nhiều mức chia số trang thành các chỉ số; chỉ cấp bảng con cho vùng địa chỉ đã dùng. Tiết kiệm bộ nhớ với không gian thưa, nhưng tăng số lần đọc bảng khi TLB miss.

**2.14 · Vì sao và cách đổi trang.** Khi có lỗi trang hợp lệ nhưng hết khung trống, chọn trang nạn nhân theo thuật toán. Nếu trang bẩn, ghi về nơi lưu thích hợp. Đánh dấu nó không hiện diện và làm mất hiệu lực mục TLB tương ứng, nạp trang cần vào khung, cập nhật bảng trang/TLB theo cơ chế, rồi khởi động lại lệnh gây lỗi.

**2.15 · OPT và FIFO.** OPT loại trang có lần dùng tiếp theo xa nhất trong tương lai, ưu tiên trang không còn dùng. Đây là mốc tối ưu để đối chiếu vì hệ thống thực không biết tương lai. FIFO loại trang đã vào bộ nhớ sớm nhất, dễ cài nhưng có thể loại trang vẫn dùng nhiều và gặp nghịch lý Belady.

**2.16 · Số khung được cấp và phạm vi cấp phát.** Xét số khung tối thiểu do kiến trúc lệnh yêu cầu, tổng RAM và số tiến trình. Có thể chia đều, chia theo kích thước hoặc ưu tiên, hoặc điều chỉnh theo working set/tần suất lỗi trang. Thay trang **cục bộ** chỉ chọn khung của tiến trình đang lỗi, ổn định hơn giữa các tiến trình. Thay trang **toàn cục** có thể lấy khung từ tiến trình khác, linh hoạt nhưng có thể làm hiệu suất của tiến trình khác giảm. Nếu hỏi số tối đa khả dụng, nó bị giới hạn bởi số khung dùng được và phần cấp phát theo chính sách.

**2.17 · Phân trang kết hợp phân đoạn.** Địa chỉ logic `(s,p,d)`: số đoạn s chọn mục bảng đoạn chứa địa chỉ bảng trang và giới hạn/quyền. Kiểm tra vị trí trong đoạn, dùng p tra trang trong bảng riêng của đoạn rồi lấy khung f. Địa chỉ vật lý = `f × kích thước trang + d`. Sơ đồ: `s → bảng đoạn → bảng trang của đoạn; p → khung f; (f,d) → RAM`.

**2.18 · Thrashing.** Khi tập trang đang dùng vượt số khung được cấp, lỗi trang liên tục, hệ thống dành phần lớn thời gian chuyển trang và thông lượng giảm. Tăng số khung cho tiến trình bị thiếu hoặc giảm mức đa chương trình. Working set và tần suất lỗi trang giúp phát hiện tình trạng này.

**2.19 · Đệm trang.** Duy trì một nhóm khung sẵn dùng và thường có danh sách trang sạch/trang bẩn. Có thể ghi trang bẩn theo lô. Trang vừa bị loại có thể giữ nội dung cho tới khi khung được dùng lại, giúp khôi phục nhanh nếu được cần lại. Nhờ đó giảm thời gian xử lý lỗi trang và số lần I/O trong trường hợp thích hợp.

### Chương 4

**2.20 · Tổ chức bên trong thư mục.** Danh sách khoản mục dễ cài nhưng duyệt tên chậm. Cây tìm kiếm tổ chức theo khóa tên, tra cứu nhanh nếu cân bằng. Bảng băm chọn vị trí theo tên, cần xử lý va chạm và kích thước. Ví dụ DOS FAT dùng khoản mục 32 byte. Ext2 dùng khoản mục độ dài thay đổi chứa tên và số inode.

**2.21 · Mật khẩu và ACL.** Mật khẩu theo tài nguyên yêu cầu trình mật khẩu khi truy cập, khó đổi và thu hồi riêng từng người khi dùng chung. ACL gắn đối tượng với các người dùng hoặc nhóm và quyền cụ thể. Sau xác thực, HĐH kiểm tra thao tác theo ACL. Ví dụ An đọc/ghi, Bình chỉ đọc.

**2.22 · Thao tác file và mở file.** Tạo, xóa, mở, đóng, đọc, ghi, có thể đổi vị trí đọc/ghi. Mở tìm file, kiểm tra quyền và lập trạng thái để các thao tác sau dùng định danh. Hệ thống có thể thiết kế API nhận đường dẫn mỗi lần, tự tra và kiểm tra quyền. Mở riêng có lợi khi truy cập lặp vì tránh tra tên lại và giữ vị trí/quyền truy cập.

**2.23 · Thư mục một mức và hai mức.** Một mức dùng một bảng tên toàn hệ thống, dễ làm nhưng tên xung đột và khó phân nhóm. Hai mức dùng thư mục chính trỏ tới UFD của từng người. Mỗi UFD có phạm vi tên riêng, giảm xung đột và tăng cô lập, song chia sẻ cần cơ chế bổ sung hoặc sao chép gây lãng phí.

**2.24 · Cấp phát liên tiếp.** Lưu khối đầu b và số khối n. Ví dụ b = 40, n = 4, file chiếm 40–43. Khối logic i ánh xạ đến b + i với `0 ≤ i < n`. Truy cập tuần tự và trực tiếp nhanh, metadata gọn. Nhược là phân mảnh ngoài, khó tăng file và có thể cần biết trước kích thước.

**2.25 · Quản lý chỗ trống.** Bảng bit dùng một bit mỗi khối, dễ tìm dải liên tục. Danh sách kết nối nối các khối trống, lấy đầu danh sách nhanh nhưng khó tìm dải liên tục. Danh sách vùng trống lưu cặp (khối đầu, độ dài), hiệu quả khi chỗ trống tập trung và có thể gộp vùng kề nhau. Ví dụ 10, 11, 12, 20 thành (10,3), (20,1).

## Loại 3 điểm

### Chương 1

**3.1 · Khái niệm và hai chức năng HĐH.** HĐH là phần mềm hệ thống cung cấp môi trường thực thi và làm trung gian giữa chương trình, người dùng và phần cứng. **Quản lý tài nguyên** gồm ghi nhận trạng thái, phân phối CPU, RAM, đĩa và I/O, bảo vệ tài nguyên đã cấp và thu hồi khi hết dùng. Ví dụ, hệ thống cấp RAM và thời gian CPU khi mở trình duyệt. **Quản lý thực thi** gồm tạo tiến trình, nạp phần mã cần thiết, lập lịch, hỗ trợ đồng bộ/truyền thông và kết thúc. Ví dụ, khi tiến trình chờ đĩa, HĐH chuyển CPU sang tiến trình sẵn sàng.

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

**3.3 · Các thành phần HĐH.**

| Thành phần | Nhiệm vụ |
|---|---|
| Quản lý tiến trình | Tạo/xóa, tạm dừng/khôi phục, điều độ, đồng bộ, IPC và xử lý bế tắc. |
| Quản lý bộ nhớ | Theo dõi vùng trống/đã cấp, cấp phát/thu hồi, bảo vệ, cung cấp bộ nhớ ảo và ánh xạ địa chỉ. |
| Quản lý I/O và lưu trữ | Điều khiển thiết bị, tổ chức đệm và đọc/ghi khối, quản lý không gian lưu trữ. |
| Quản lý file/thư mục | Tạo/xóa, đọc/ghi, quản lý tên và ánh xạ dữ liệu đến khối trên đĩa. |
| Hỗ trợ mạng/phân tán | Quản lý thiết bị, thực hiện giao thức, truyền thông và cân bằng tải khi có hỗ trợ. |
| Bảo vệ, giao diện và tiện ích | Kiểm soát quyền, nhận lệnh qua shell hoặc GUI, cung cấp tiện ích như quản lý file. |

### Chương 2

**3.4 · Thread, mô hình đa luồng và tài nguyên.** Tiến trình sở hữu không gian địa chỉ, mã, dữ liệu, heap và file mở. Mỗi luồng có PC, thanh ghi, stack, trạng thái và ngữ cảnh lập lịch riêng. Mô hình **nhiều-một** ánh xạ nhiều luồng người dùng vào một luồng nhân, rẻ nhưng hạn chế song song và dễ chặn cả nhóm. **Một-một** hỗ trợ song song và chặn độc lập, đổi lại tăng chi phí nhân. **Nhiều-nhiều** ghép nhiều luồng người dùng vào một tập luồng nhân, linh hoạt nhưng phức tạp. Đa luồng tăng khả năng đáp ứng, chia sẻ dễ và tận dụng đa lõi, nhưng cần đồng bộ dữ liệu chung.

**3.5 · Ba kiểu tiến trình đồng thời.**

| Kiểu | Vấn đề cần quản lý | Ví dụ giải pháp |
|---|---|---|
| Độc lập, cạnh tranh tài nguyên | CPU, bộ nhớ và thiết bị hữu hạn. Có thể tranh chấp, bế tắc hoặc đói. | Điều độ công bằng, cấp phát, thứ tự khóa và bảo vệ tài nguyên. |
| Hợp tác qua chia sẻ | Tranh chấp dữ liệu, sai thứ tự đọc/ghi, mất cập nhật. | Mutex, semaphore hoặc monitor. Xác định đoạn nguy hiểm và điều kiện chờ. |
| Hợp tác qua thông điệp | Định danh bên nhận, thứ tự, đồng bộ gửi/nhận, đầy bộ đệm và chờ lẫn nhau. | Kênh gửi/nhận, hàng đợi có quy tắc chặn, xác nhận hoặc giao thức tránh chờ vòng. |

**3.6 · Peterson.** Hai tiến trình i và j dùng `flag[2] = false` và `turn`. Tiến trình i thực hiện:

```text
flag[i] = true
turn = j
while flag[j] and turn == j: chờ
đoạn nguy hiểm
flag[i] = false
```

Nếu cả hai muốn vào, giá trị cuối của turn chỉ cho một bên được vượt qua, nên có **loại trừ tương hỗ**. Nếu chỉ một bên muốn vào, flag của bên kia false, nên có **tiến triển**. Khi cùng muốn, bên kia chỉ có thể vào trước một lần rồi phải nhường, nên có **chờ đợi giới hạn**. Giải pháp đơn giản nhưng chờ bận, chỉ dùng trực tiếp cho hai tiến trình, và lập luận giả định đọc/ghi nguyên tử với bộ nhớ tuần tự nhất quán. Cài trên hệ thống hiện đại cần cơ chế bộ nhớ phù hợp.

### Chương 3

**3.7 · Tải động, liên kết động và thư viện dùng chung.** Tải động trì hoãn nạp thủ tục tới lần gọi đầu, giúp tiết kiệm RAM với mã hiếm dùng, nhưng tăng độ trễ lần gọi đầu. Liên kết động trì hoãn phân giải địa chỉ hàm thư viện tới lúc nạp chương trình hoặc khi gọi, giúp giảm kích thước file thực thi và cập nhật thư viện thuận tiện, nhưng cần tương thích ABI và có chi phí phân giải. Thư viện dùng chung có thể ánh xạ cùng trang mã chỉ đọc vào nhiều tiến trình, tiết kiệm RAM. Dữ liệu thay đổi thường có bản riêng theo tiến trình.

**3.8 · Phân chương động.** Cấp một vùng liên tục vừa nhu cầu của tiến trình, tách hoặc gộp các lỗ trống. Linh hoạt hơn phân chương cố định, giảm dư thừa do kích thước phân chương đặt sẵn, nhưng có phân mảnh ngoài và quản lý lỗ phức tạp. Ví dụ lỗ 100, 500, 200, 300, 600 KB theo thứ tự, yêu cầu 212 KB. First fit chọn 500, best fit chọn 300, worst fit chọn 600. Nếu dồn bộ nhớ để di chuyển phân chương, cập nhật **base** sang vị trí mới, giữ **limit** nếu kích thước không đổi, và cập nhật metadata cấp phát.

**3.9 · Phân đoạn và phân trang.** Bảng đoạn giữ base, limit và quyền theo đoạn. Với (s,d), kiểm tra đoạn, giới hạn và quyền rồi lấy base[s] + d. Phân đoạn phản ánh đơn vị logic, nên dễ bảo vệ/chia sẻ theo mô-đun nhưng độ dài thay đổi gây phân mảnh ngoài. Phân trang chia khối bằng nhau, trang có thể ở các khung rải rác, tránh phân mảnh ngoài trong cấp phát theo khung nhưng có thể dư phần trang cuối và cần bảng trang.

**3.10 · Nạp trang theo nhu cầu.** Chỉ nạp trang khi truy cập, ví dụ lần đầu gọi hàm ở trang chưa hiện diện. Phần cứng báo lỗi trang. HĐH kiểm tra địa chỉ/quyền, tìm nơi lưu trang, lấy khung hoặc chọn nạn nhân, đọc trang, cập nhật ánh xạ rồi chạy lại lệnh. Nạp trang hoàn toàn theo nhu cầu chỉ nạp khi có truy cập; nạp trước đưa thêm trang dự đoán vào RAM, có thể giảm lỗi nhưng tốn I/O nếu đoán sai. Một lệnh có thể lỗi nhiều lần vì mã lệnh, toán hạng hoặc đích ở các trang khác nhau. Mỗi lần chạy lại có thể chạm một trang chưa nạp khác, tùy kiến trúc và tính chất lệnh.

### Chương 4

**3.11 · Cây, đồ thị không chu trình và đường dẫn.** Cây có gốc, thư mục con và mỗi nút ngoài gốc có một cha. Đồ thị không chu trình cho phép nhiều nhánh trỏ tới cùng đối tượng, giúp chia sẻ dữ liệu mà không cần nhân bản. Cần tránh tạo chu trình, duyệt trùng và giải phóng đối tượng còn tham chiếu. Đường dẫn tuyệt đối bắt đầu ở gốc, ví dụ `/home/an/a.txt`. Đường dẫn tương đối tính từ thư mục hiện hành, ví dụ `../an/a.txt` khi đang ở `/home/binh`. Dấu `.` chỉ thư mục hiện hành, `..` chỉ thư mục cha.

**3.12 · Danh sách kết nối và khối chỉ mục/I-node.** Cả hai cho phép file chiếm khối rải rác. Danh sách lưu con trỏ kế tiếp trong từng khối, ví dụ 7 → 12 → 4 → hết. Truy cập khối thứ ba phải lần từ đầu. Kiểu chỉ mục giữ mảng riêng [7,12,4], nên lấy khối thứ ba bằng tra chỉ mục. Nhiều thiết kế inode dùng con trỏ trực tiếp và con trỏ gián tiếp nhiều mức. Danh sách ít metadata tập trung nhưng tìm ngẫu nhiên chậm. Kiểu chỉ mục tăng chi phí metadata và có thể phải đọc khối chỉ mục, đổi lại truy cập trực tiếp tốt hơn.

**3.13 · Tính toàn vẹn hệ thống file.** Ghi file có thể cập nhật đồng thời tên, bảng cấp phát và danh sách trống. Mất điện có thể làm một khối bị thất lạc hoặc vừa trống vừa được cấp. Công cụ kiểm tra quét metadata và đối chiếu quyền sở hữu từng khối. Trong mô hình mỗi khối dữ liệu chỉ có một chủ, tổng số lần xuất hiện trong danh sách trống và trong file phải là 1. Giao tác và nhật ký gom thay đổi liên quan, cho phép chạy lại cập nhật đã cam kết hoặc hoàn tác cập nhật dở tùy thiết kế. Sao lưu hỗ trợ khôi phục khi dữ liệu bị mất hoặc hỏng.

**3.14 · Danh sách kết nối trong khối và trên bảng chỉ số.** Cùng cấp phát rải rác, theo dõi thứ tự bằng chuỗi và cần điểm bắt đầu. Với 7 → 12 → 4, kiểu thứ nhất ghi liên kết trong khối 7, 12, 4. FAT ghi `FAT[7]=12; FAT[12]=4; FAT[4]=EOC`, còn khoản mục file chứa cluster đầu 7. Bảng chung dễ lần trong RAM và không chiếm phần dữ liệu của các khối file, nhưng bảng lớn chiếm RAM. Cả hai vẫn phải lần chuỗi để tìm khối logic bất kỳ nếu thiếu chỉ mục phụ.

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

### Chương 3

### 4.6 · Phân trang và đổi địa chỉ

**a.** Chia không gian logic thành trang và RAM thành các khung bằng kích thước trang. Bảng trang ánh xạ từng trang tới khung, nên các trang của file thực thi hoặc vùng nhớ tiến trình không cần nằm liền nhau trong RAM.

**b.** Với địa chỉ logic A và kích thước trang S, `p = A div S`, `d = A mod S`. Tra bảng trang để lấy f nếu mục hợp lệ và hiện diện. Địa chỉ vật lý bằng `f × S + d`.

**c.** Có 4 trang nên số trang dùng 2 bit. Kích thước 2.048 = 2¹¹ byte nên offset dùng 11 bit. Địa chỉ logic dùng **13 bit**. Nếu hỏi thêm địa chỉ vật lý, 32 khung dùng 5 bit, tổng **16 bit**.

| A | Trang p | Offset d | Khung | Kết quả |
|---:|---:|---:|---:|---|
| 1.000 | 0 | 1.000 | 3 | **7.144** |
| 2.500 | 1 | 452 | 0 | **452** |
| 5.000 | 2 | 904 | ô trống | **Lỗi trang nếu trang hợp lệ nhưng chưa hiện diện**. Chưa tính được địa chỉ vật lý. Nếu mục đánh dấu địa chỉ không hợp lệ thì báo lỗi truy cập. |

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
