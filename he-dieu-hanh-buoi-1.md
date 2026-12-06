# Hệ điều hành buổi 1 · Chương 1: Giới thiệu chung

**06/12/2026 · 5 giờ học.** Mục tiêu là tự giải thích được vai trò của hệ điều hành, phân biệt các cách tổ chức thực thi chương trình và so sánh ba cấu trúc hệ điều hành.

## 40 phút · Hệ điều hành là gì?

**Sơ đồ hệ thống máy tính (trang 9).** Phần cứng gồm CPU, RAM, ổ đĩa và thiết bị vào/ra. Phần mềm gồm chương trình hệ thống, tiện ích và ứng dụng. Nhìn từ trên xuống, người dùng sử dụng ứng dụng hoặc tiện ích, các chương trình dùng dịch vụ của HĐH, và HĐH điều phối phần cứng.

**Hệ điều hành (HĐH)** là phần mềm hệ thống làm trung gian giữa người dùng, chương trình ứng dụng và phần cứng. Hai chức năng cơ bản là **quản lý tài nguyên** và **quản lý việc thực hiện chương trình**.

| Chức năng | Hiểu đơn giản | Ví dụ khi mở trình duyệt |
|---|---|---|
| Quản lý tài nguyên | Theo dõi, cấp phát và bảo vệ CPU, RAM, ổ đĩa và thiết bị vào/ra. | HĐH cấp bộ nhớ cho trình duyệt và ngăn tiến trình truy cập trái phép vùng nhớ của tiến trình khác. |
| Quản lý việc thực hiện chương trình | Tạo môi trường để chương trình chạy, điều phối việc thực thi và thu hồi tài nguyên khi kết thúc. | HĐH tạo tiến trình, chuẩn bị không gian địa chỉ và lập lịch để tiến trình được chạy trên CPU. |

**Chương trình** là tập lệnh có thể lưu trên đĩa. **Tiến trình** là một thể hiện đang thực thi của chương trình và có trạng thái cùng tài nguyên đi kèm.

HĐH theo dõi tài nguyên đang dùng và tài nguyên còn trống. Ví dụ, khi lưu tệp, hệ thống phải tìm vùng đĩa còn trống và cập nhật thông tin cấp phát. Để chương trình dễ sử dụng tài nguyên, HĐH cung cấp các tài nguyên logic, chẳng hạn không gian địa chỉ riêng cho tiến trình. Slide trang 13 cũng giới thiệu **máy ảo** và các công cụ như VirtualBox, VMware, QEMU. Máy ảo tạo một môi trường máy tính logic dựa trên tài nguyên của máy thật.

**Câu tự luận:** Trình bày khái niệm HĐH và phân tích hai chức năng cơ bản. Tự viết theo thứ tự **định nghĩa → giải thích từng chức năng → ví dụ**.

## 35 phút · 8 dịch vụ của hệ điều hành (trang 15–21)

Dịch vụ của HĐH là những chức năng HĐH cung cấp cho người dùng và chương trình để sử dụng máy tính và thực thi chương trình. Tập dịch vụ có thể khác nhau giữa các HĐH.

| STT | Dịch vụ | Giải thích và ví dụ | Trang |
|---:|---|---|---:|
| 1 | **Tải và chạy chương trình** | Nạp phần chương trình cần thiết từ đĩa vào bộ nhớ, tổ chức cho chương trình thực thi và thu hồi tài nguyên khi kết thúc. Ví dụ, mở và đóng trình duyệt. | 16 |
| 2 | **Giao diện với người dùng** | Cho người dùng giao tiếp với hệ thống qua dòng lệnh (CLI) hoặc giao diện đồ họa (GUI). Ví dụ, gõ lệnh trong `cmd.exe` hoặc mở ứng dụng bằng biểu tượng. | 18 |
| 3 | **Thực hiện các thao tác vào/ra dữ liệu** | Xử lý yêu cầu trao đổi dữ liệu với đĩa và thiết bị ngoại vi. Ví dụ, gửi tài liệu đến máy in qua trình điều khiển. | 18 |
| 4 | **Làm việc với hệ thống file** | Tạo, đọc, ghi, chép, xóa tệp, quản lý thư mục, quyền truy cập và hỗ trợ sao lưu. Ví dụ, lưu tài liệu vào một thư mục. | 19 |
| 5 | **Phát hiện và xử lý lỗi** | Phát hiện lỗi phần cứng hoặc phần mềm và xử lý hay báo lỗi để hệ thống hoạt động ổn định. Ví dụ, báo máy in hết giấy. | 19 |
| 6 | **Truyền thông** | Cho phép các tiến trình trao đổi dữ liệu bằng thông điệp hoặc qua bộ nhớ dùng chung. Ví dụ, hai tiến trình gửi dữ liệu cho nhau qua hàng đợi thông điệp. | 19 |
| 7 | **Cấp phát tài nguyên** | Phân phối CPU, bộ nhớ và thiết bị giữa các chương trình đang chạy một cách hợp lý. Ví dụ, phân chia thời gian CPU cho nhiều tiến trình. | 20 |
| 8 | **An ninh và bảo mật** | Kiểm soát quyền truy cập để bảo vệ thông tin và tài nguyên. Ví dụ, chặn tiến trình đọc vùng nhớ của tiến trình khác khi thiếu quyền. | 20 |

**Câu tự luận ở trang 21.** Dịch vụ của hệ điều hành là gì? Trình bày các dịch vụ điển hình mà hệ điều hành cung cấp.

**Cách luyện.** Che bảng, viết một câu định nghĩa rồi đánh số **1–8**. Nêu mỗi dịch vụ và giải thích bằng một câu. Đối chiếu đủ 8 ý, đặc biệt là phát hiện và xử lý lỗi, truyền thông, cấp phát tài nguyên, an ninh và bảo mật.

## 30 phút · Giao diện lập trình và lời gọi hệ thống

Ứng dụng yêu cầu dịch vụ của hệ điều hành thông qua **lời gọi hệ thống (system call)**, thường qua hàm thư viện. Ví dụ, khi ứng dụng cần đọc tệp, nó gọi hàm đọc. Lời gọi hệ thống tương ứng chuyển yêu cầu vào nhân. Nhân kiểm tra quyền, thực hiện thao tác và trả kết quả hoặc mã lỗi.

Tự viết luồng **ứng dụng → hàm thư viện → lời gọi hệ thống → nhân → kết quả**. Nêu thêm một ví dụ với mở tệp hoặc tạo tiến trình.

## 60 phút · Xử lý theo mẻ, đa chương trình và chia sẻ thời gian

**Giai đoạn trước HĐH (trang 24).** Trong thập niên 1940–1950, người vận hành làm việc trực tiếp với phần cứng. Việc nạp chương trình và vào/ra có thể dùng bảng công tắc, mạch đấu sẵn hoặc bìa đục lỗ. Các bước thủ công làm mất thời gian giữa các công việc.

| Cách tổ chức | Cơ chế | Mục tiêu |
|---|---|---|
| Xử lý theo mẻ | Gom công việc thành mẻ. Trình giám sát tự nạp công việc kế tiếp khi công việc trước kết thúc. | Giảm thời gian chuyển công việc thủ công. |
| Đa chương trình | Giữ nhiều chương trình trong bộ nhớ. Khi một chương trình chờ vào/ra, CPU có thể chạy chương trình khác. | Giảm thời gian CPU rảnh. |
| Chia sẻ thời gian | CPU luân phiên cấp các lát thời gian ngắn cho công việc và chuyển đổi nhanh giữa chúng. | Cho người dùng tương tác và nhận phản hồi nhanh. |

**Trình giám sát (monitor).** Ở hệ thống theo mẻ thời kỳ đầu, công việc cùng loại được gom và có thể ghi lên băng từ để chạy tuần tự. Monitor tự nạp công việc kế tiếp, nên được xem là một dạng HĐH sơ khai.

**Ngắt và DMA.** Vào/ra bằng ngắt cho phép thiết bị báo CPU khi cần xử lý. DMA cho phép bộ điều khiển truyền một khối dữ liệu giữa thiết bị và bộ nhớ với ít can thiệp từ CPU. Cả hai giúp CPU có thể thực hiện việc khác trong lúc chờ vào/ra. Đa chương trình hướng tới tận dụng CPU. Chia sẻ thời gian bổ sung mục tiêu phản hồi nhanh với người dùng tương tác.

**Ví dụ.** A chờ đĩa 8 ms và B đã sẵn sàng. Đa chương trình cho phép CPU chạy B trong lúc A chờ đĩa. Với chia sẻ thời gian, HĐH còn có thể chuyển từ A sang B khi hết lát thời gian của A dù A vẫn có thể chạy.

## 85 phút · Thành phần, nhân và cấu trúc

### Thành phần của HĐH (trang 34–39)

| Thành phần | Nhiệm vụ |
|---|---|
| Quản lý tiến trình | Tạo và kết thúc, tạm dừng và khôi phục, lập lịch, cung cấp cơ chế đồng bộ và liên lạc, xử lý bế tắc. Ví dụ bế tắc khi hai tiến trình giữ tài nguyên mà bên kia cần và cùng chờ nhau. |
| Quản lý bộ nhớ | Theo dõi vùng trống và vùng đã cấp, cấp phát và thu hồi, quản lý bộ nhớ ảo và ánh xạ sang bộ nhớ vật lý. |
| Quản lý vào/ra | Điều khiển thiết bị qua trình điều khiển và cung cấp cách truyền dữ liệu cho chương trình. |
| Quản lý tệp và thư mục | Tạo, xóa, đọc, ghi và ánh xạ dữ liệu tệp vào lưu trữ ngoài. |
| Hỗ trợ mạng và xử lý phân tán | Quản lý thiết bị mạng, hỗ trợ giao thức, truyền thông và cân bằng tải khi hệ thống có chức năng đó. |
| Giao diện và tiện ích | Trình thông dịch lệnh như Bash hoặc Command Prompt nhận và xử lý lệnh. Các tiện ích giúp người dùng làm việc với hệ thống. |

### Nhân và ba cấu trúc (trang 40–47)
- **Nhân (kernel).** Phần cốt lõi của HĐH, thường được giữ trong bộ nhớ để thực hiện chức năng thiết yếu và quản lý tài nguyên. Ở chế độ người dùng, ứng dụng có quyền hạn chế. Ở chế độ nhân, hệ thống có thể thực hiện lệnh đặc quyền. Lời gọi hệ thống là một cách để ứng dụng yêu cầu nhân thực hiện thao tác được kiểm soát.
- **Nguyên khối.** Nhiều dịch vụ chạy trong không gian nhân. Gọi giữa các thành phần thường trực tiếp, nhưng lỗi trong một thành phần có thể ảnh hưởng toàn hệ thống.
- **Phân lớp.** Chia HĐH thành các lớp, lớp trên dùng dịch vụ của lớp dưới. Trong mô hình ở slide, mỗi lớp dùng dịch vụ của lớp kề ngay bên dưới. Ranh giới rõ giúp dễ kiểm tra và sửa lỗi, nhưng chia lớp hợp lý có thể khó và đi qua nhiều lớp có thể làm tăng chi phí xử lý.
- **Vi nhân.** Giữ các chức năng thiết yếu trong nhân và đưa nhiều dịch vụ ra không gian người dùng. Điều này giúp cô lập dịch vụ, đồng thời có thể phát sinh chi phí trao đổi thông điệp.
### Một số hệ điều hành trong slide (trang 48–52)

| Hệ điều hành | Ý cần nhớ |
|---|---|
| UNIX | Khởi đầu tại Bell Labs năm 1969, được viết lại phần lớn bằng C vào năm 1973. Có đa nhiệm, hệ thống tệp phân cấp và shell, ảnh hưởng lớn đến các hệ điều hành sau này. |
| MINIX | Hệ điều hành tựa UNIX do Andrew S. Tanenbaum xây dựng phục vụ giảng dạy. Kiến trúc vi nhân, hiện có mã nguồn mở. |
| Linux | Linus Torvalds bắt đầu phát triển năm 1991. MINIX là một môi trường và nguồn tham khảo ban đầu. Nhân Linux được viết độc lập và dùng kiến trúc nguyên khối có hỗ trợ mô-đun. |
| MS-DOS | Hệ điều hành dòng lệnh cho PC đời đầu, phù hợp với máy ít tài nguyên. Phiên bản cơ bản chạy một chương trình tại một thời điểm, có hệ thống thư mục phân cấp. |
| Windows NT | Phiên bản đầu phát hành năm 1993. Hỗ trợ đa nhiệm, mạng, bảo mật và giao diện đồ họa. Là nền tảng cho các dòng Windows như 2000, XP, Vista và Windows 7. |

## 50 phút · Tự kiểm tra

Viết câu trả lời từ giấy trắng rồi mở gợi ý để tự chấm.

1. Định nghĩa HĐH, nêu hai chức năng và cho ví dụ khi mở trình duyệt.
2. Mô tả quá trình ứng dụng đọc tệp thông qua lời gọi hệ thống. Vì sao cần phân biệt chế độ người dùng và chế độ nhân?
3. So sánh xử lý theo mẻ, đa chương trình và chia sẻ thời gian. Giải thích CPU có thể làm gì khi tiến trình đang chờ I/O.
4. So sánh nguyên khối, phân lớp và vi nhân. Với mỗi cấu trúc, nêu một đặc điểm và một đánh đổi.

5. Kể các thành phần của hệ thống máy tính, sau đó phân biệt chúng với các thành phần bên trong HĐH.
6. Định nghĩa dịch vụ hệ điều hành và trình bày đủ 8 dịch vụ theo câu hỏi trang 21.
7. Monitor có vai trò gì trong hệ thống theo mẻ? Ngắt và DMA giúp đa chương trình như thế nào?
8. Nêu một đặc điểm giúp nhận ra từng hệ điều hành UNIX, MINIX, Linux, MS-DOS và Windows NT.

<details>
<summary>Gợi ý tự chấm</summary>

1. Có đủ vai trò trung gian, quản lý tài nguyên và quản lý thực thi. Ví dụ nêu được việc tạo tiến trình, cấp RAM hoặc lập lịch CPU.
2. Nêu được ứng dụng gọi hàm, nhân nhận yêu cầu, kiểm tra quyền và trả kết quả. Hai chế độ giúp giới hạn quyền của ứng dụng với tài nguyên hệ thống.
3. Phân biệt tự động chạy công việc theo mẻ, chuyển CPU khi một chương trình chờ I/O và luân phiên theo lát thời gian để giảm thời gian phản hồi.
4. Phân biệt dịch vụ trong nhân, dịch vụ tách theo lớp và dịch vụ tách ra không gian người dùng. Nêu đúng đánh đổi về cách tổ chức, chi phí giao tiếp hoặc cô lập lỗi.

5. Hệ thống máy tính có phần cứng, phần mềm, người dùng và HĐH điều phối. Các thành phần bên trong HĐH gồm quản lý tiến trình, bộ nhớ, tệp, vào/ra, mạng, giao diện và tiện ích.
6. Tự chấm theo bảng 8 dịch vụ. Kiểm tra mỗi mục có tên và một câu giải thích chức năng.
7. Monitor nạp công việc tiếp theo. Thiết bị dùng ngắt để báo CPU và DMA để truyền khối dữ liệu, cho CPU thêm thời gian chạy chương trình khác.
8. Đối chiếu bảng trang 48–52, chẳng hạn UNIX có shell và hệ thống tệp phân cấp, MINIX dùng vi nhân, Linux có nhân nguyên khối hỗ trợ mô-đun, MS-DOS dùng dòng lệnh, Windows NT hỗ trợ đa nhiệm và bảo mật.

</details>

Đối chiếu với Chương 1, trang 7–53. [Slide Chương 1](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf) · [Lịch ôn tháng 12](lich-on-thi-thang-12-2026.md)

## Đáp án các câu hỏi trong slide Chương 1

Có **15 câu riêng** trên 9 trang. Hai câu đầu ở trang 17 lặp lại trang 14, nên dùng chung đáp án. Các câu bên dưới giữ đủ yêu cầu của đề và được diễn đạt gọn để luyện viết tự luận.

### Trang 5 · Vì sao cần học Hệ điều hành?

**1. Tại sao chúng ta cần học môn Hệ điều hành?**

Hệ điều hành (HĐH) quyết định cách chương trình được chạy và dùng CPU, bộ nhớ, tệp, thiết bị cùng với các chương trình khác. Hiểu các cơ chế này giúp người lập trình dùng đúng dịch vụ hệ thống và giải thích những vấn đề như chương trình chạy chậm vì chờ vào/ra, bị từ chối khi mở tệp hoặc bị lỗi do truy cập bộ nhớ sai. Đây cũng là nền tảng để học lập trình hệ thống và lập trình đồng thời.

### Trang 14 và 17 · Thành phần và vai trò

**2. Trình bày các thành phần của hệ thống máy tính và vai trò của HĐH.**

Hệ thống máy tính gồm **phần cứng**, **hệ điều hành**, **chương trình ứng dụng và tiện ích**, và **người dùng**. Phần cứng cung cấp tài nguyên như CPU, RAM, đĩa và thiết bị vào/ra. Ứng dụng và tiện ích giúp người dùng làm công việc cụ thể. HĐH nằm giữa các chương trình và phần cứng, cung cấp giao diện để sử dụng tài nguyên, đồng thời phân phối và bảo vệ tài nguyên đó. Ví dụ, khi người dùng lưu tài liệu, ứng dụng yêu cầu HĐH ghi tệp. HĐH kiểm tra quyền và điều phối thao tác ghi.

**3. Hệ điều hành là gì? Phân tích hai chức năng cơ bản.**

HĐH là phần mềm hệ thống làm trung gian giữa người dùng, chương trình và phần cứng, giúp máy tính hoạt động thuận tiện và hiệu quả. Hai chức năng cơ bản gồm:

- **Quản lý tài nguyên.** Theo dõi CPU, bộ nhớ, bộ lưu trữ và thiết bị vào/ra, cấp phát chúng cho chương trình và ngăn truy cập trái phép. Ví dụ, HĐH phân bổ thời gian CPU và vùng nhớ cho các tiến trình.
- **Quản lý việc thực hiện chương trình.** Chuẩn bị môi trường chạy, tạo và điều phối tiến trình, rồi thu hồi tài nguyên khi tiến trình kết thúc. Ví dụ, khi mở trình duyệt, HĐH chuẩn bị không gian địa chỉ và đưa tiến trình vào diện được lập lịch.

### Trang 17 · Khởi động hệ điều hành

**4. Trình bày quá trình tải và chạy HĐH khi mới khởi động.**

Máy vừa bật sẽ chạy **firmware BIOS hoặc UEFI** để khởi tạo phần cứng và chọn nguồn khởi động. Thông thường firmware chuyển quyền điều khiển cho **trình nạp khởi động**. Trình nạp đưa nhân HĐH và dữ liệu khởi động cần thiết vào RAM, rồi chuyển quyền điều khiển cho nhân. Nhân thiết lập quản lý bộ nhớ, trình điều khiển và các cơ chế lập lịch, sau đó khởi chạy tiến trình hệ thống đầu tiên. Tiến trình này khởi động các dịch vụ và chuẩn bị màn hình đăng nhập hoặc giao diện làm việc.

### Trang 21 · Dịch vụ hệ điều hành

**5. Dịch vụ của HĐH là gì? Trình bày các dịch vụ điển hình.**

Dịch vụ HĐH là chức năng HĐH cung cấp cho người dùng và chương trình để sử dụng máy tính và thực thi chương trình. Slide liệt kê **8 dịch vụ**:

1. **Tải và chạy chương trình.** Nạp phần mã cần thiết, thực thi và thu hồi tài nguyên khi kết thúc.
2. **Giao diện với người dùng.** Nhận lệnh qua dòng lệnh hoặc giao diện đồ họa.
3. **Thực hiện thao tác vào/ra dữ liệu.** Điều phối việc đọc, ghi và trao đổi dữ liệu với thiết bị.
4. **Làm việc với hệ thống file.** Tạo, đọc, ghi, sao chép, xóa tệp và quản lý thư mục.
5. **Phát hiện và xử lý lỗi.** Phát hiện lỗi phần cứng hoặc phần mềm, xử lý hoặc báo lỗi.
6. **Truyền thông.** Cho các tiến trình trao đổi dữ liệu qua thông điệp hoặc bộ nhớ dùng chung.
7. **Cấp phát tài nguyên.** Phân chia CPU, bộ nhớ và thiết bị cho các công việc.
8. **An ninh và bảo mật.** Kiểm soát quyền truy cập để bảo vệ thông tin và tài nguyên.

### Trang 26 · Giao diện lập trình và xử lý theo mẻ

**6. Trình bày giao diện lập trình của HĐH.**

HĐH cung cấp giao diện để chương trình yêu cầu dịch vụ qua **lời gọi hệ thống**. Chương trình thường dùng một hàm thư viện, hàm này thực hiện lời gọi hệ thống tương ứng khi cần. Nhân tiếp nhận và kiểm tra yêu cầu, thực hiện thao tác rồi trả kết quả hoặc mã lỗi. Ví dụ, khi ứng dụng yêu cầu mở tệp, nhân kiểm tra đường dẫn và quyền truy cập trước khi cung cấp thông tin cần thiết để chương trình dùng tệp.

**7. Xử lý theo mẻ là gì, có ưu điểm gì và hệ thống có cần HĐH không?**

Công việc có yêu cầu tương tự được gom thành mẻ và chạy lần lượt. Khi một công việc kết thúc, **trình giám sát (monitor)** tự nạp và khởi chạy công việc kế tiếp. Cách này giảm thao tác thủ công, giảm thời gian máy chờ giữa hai công việc và tăng khả năng tận dụng máy. Trong mô hình tự động của slide, hệ thống cần trình giám sát, một dạng HĐH sơ khai.

### Trang 30 · Đa chương trình

**8. Đa chương trình là gì, vì sao dùng và phần cứng cần hỗ trợ gì?**

Hệ thống giữ nhiều chương trình trong bộ nhớ. Khi một tiến trình chờ vào/ra, HĐH có thể cấp CPU cho tiến trình khác đang sẵn sàng. Nhờ vậy CPU ít bị bỏ trống và hệ thống có thể hoàn thành nhiều công việc hơn trong cùng thời gian. Phần cứng cần bộ nhớ đủ cho nhiều chương trình và cơ chế hỗ trợ vào/ra như **ngắt** và **DMA**. Ngắt cho thiết bị báo sự kiện cho CPU. DMA cho phép truyền khối dữ liệu giữa thiết bị và bộ nhớ với ít can thiệp của CPU.

**9. Cho ví dụ cho thấy đa chương trình sử dụng CPU hiệu quả hơn đơn chương trình.**

Giả sử A cần 2 ms CPU, chờ thiết bị 6 ms, rồi dùng thêm 2 ms CPU. B cần 6 ms CPU và có thể chạy ngay. Bỏ qua chi phí chuyển đổi.

- **Đơn chương trình.** Chạy hết A rồi mới chạy B. Tổng thời gian là 16 ms, CPU bận 10 ms. Mức sử dụng CPU là **10/16 = 62,5%**.
- **Đa chương trình.** CPU chạy A từ 0–2 ms, chạy B từ 2–8 ms khi A chờ thiết bị, rồi quay lại A từ 8–10 ms. CPU bận 10 trên tổng số 10 ms, đạt **100%** trong ví dụ này.

### Trang 32 · Chia sẻ thời gian

**10. Trình bày HĐH chia sẻ thời gian.**

HĐH phân CPU cho các tiến trình sẵn sàng trong những khoảng ngắn gọi là **lượng tử thời gian**. Khi tiến trình dùng hết lượt, HĐH có thể tạm dừng nó và chuyển CPU cho tiến trình khác. Việc chuyển đổi nhanh giúp nhiều người dùng hoặc chương trình tương tác với hệ thống và nhận phản hồi trong thời gian ngắn.

### Trang 39 · Thành phần của HĐH

**11. Trình bày các thành phần của HĐH.**

- **Quản lý tiến trình.** Tạo, kết thúc, tạm dừng, khôi phục và lập lịch tiến trình. Cung cấp đồng bộ, liên lạc và cơ chế xử lý bế tắc.
- **Quản lý bộ nhớ.** Theo dõi vùng nhớ trống và đã cấp, cấp phát và thu hồi, ánh xạ địa chỉ ảo sang địa chỉ vật lý.
- **Quản lý vào/ra.** Điều phối việc trao đổi dữ liệu với thiết bị qua trình điều khiển.
- **Quản lý tệp và thư mục.** Tạo, xóa, đọc, ghi và ánh xạ dữ liệu tệp vào bộ nhớ ngoài.
- **Hỗ trợ mạng và xử lý phân tán.** Quản lý thiết bị mạng, hỗ trợ giao thức, truyền thông và cân bằng tải khi hệ thống cung cấp chức năng này.
- **Giao diện với người dùng.** Nhận và xử lý chỉ thị, chẳng hạn qua trình thông dịch lệnh Bash.
- **Chương trình tiện ích và ứng dụng đi kèm.** Hỗ trợ thao tác với hệ thống, chẳng hạn công cụ kiểm tra đĩa.

### Trang 42 · Nhân và hai chế độ thực thi

**12. Nhân HĐH là gì? Thế nào là chế độ nhân và chế độ người dùng?**

**Nhân** là phần cốt lõi của HĐH, thường được giữ trong bộ nhớ để quản lý tài nguyên và thực hiện chức năng thiết yếu. **Chế độ nhân** cho phép thực hiện các lệnh đặc quyền và điều khiển phần cứng. **Chế độ người dùng** giới hạn quyền của chương trình ứng dụng. Khi cần thao tác đặc quyền, ứng dụng thường yêu cầu qua lời gọi hệ thống để nhân kiểm tra và thực hiện. Việc tách chế độ giúp bảo vệ hệ thống khỏi thao tác sai hoặc trái phép của ứng dụng.

### Trang 47 · So sánh cấu trúc HĐH

**13. Trình bày và so sánh cấu trúc nguyên khối với cấu trúc phân lớp.**

**Nguyên khối** tổ chức nhiều dịch vụ HĐH trong cùng không gian nhân. Các thành phần có thể gọi nhau trực tiếp nên chi phí giao tiếp thường thấp. Tuy nhiên, sự phụ thuộc giữa các thành phần có thể làm việc sửa đổi và tìm lỗi khó hơn, và lỗi trong một thành phần có thể ảnh hưởng toàn hệ thống. **Phân lớp** chia HĐH theo tầng. Trong mô hình của slide, một tầng sử dụng dịch vụ của tầng ngay bên dưới. Ranh giới rõ giúp kiểm thử và sửa lỗi, nhưng khó phân chia chức năng hợp lý và đi qua nhiều tầng có thể tăng chi phí.

**14. Trình bày cấu trúc vi nhân và so sánh với nguyên khối, phân lớp.**

**Vi nhân** giữ các cơ chế thiết yếu trong nhân và có thể đưa những dịch vụ như quản lý tệp hoặc mạng ra tiến trình riêng ở không gian người dùng. Ứng dụng và dịch vụ trao đổi yêu cầu qua cơ chế liên lạc do nhân hỗ trợ. So với nguyên khối, cách này thuận lợi cho việc cô lập lỗi và thay đổi dịch vụ, đổi lại có thể tốn thêm chi phí truyền thông điệp và chuyển chế độ. So với phân lớp, vi nhân tập trung vào ranh giới giữa nhân và dịch vụ. Phân lớp tập trung vào thứ tự phụ thuộc giữa các tầng. Cả hai chia nhỏ hệ thống, nhưng chi phí của vi nhân thường nằm ở giao tiếp giữa tiến trình, còn phân lớp có thể tốn chi phí qua nhiều tầng.

**15. Trình bày cấu trúc phân lớp và so sánh với nguyên khối, vi nhân.**

**Phân lớp** xếp chức năng theo các tầng, với phần gần phần cứng nằm dưới và giao diện cấp cao nằm trên. Mỗi tầng dựa vào dịch vụ của tầng kề bên dưới trong mô hình slide. Cách chia đó giúp dễ hiểu và kiểm tra từng tầng, nhưng thiết kế ranh giới khó và có thể làm đường gọi dài hơn. **Nguyên khối** cho phép nhiều thành phần gọi trực tiếp trong không gian nhân, thường nhanh hơn nhưng có ít khả năng cô lập lỗi giữa các thành phần. **Vi nhân** có thể cô lập nhiều dịch vụ thành tiến trình riêng, linh hoạt hơn khi thay hoặc khởi động lại dịch vụ, đổi lại có chi phí trao đổi thông điệp.
