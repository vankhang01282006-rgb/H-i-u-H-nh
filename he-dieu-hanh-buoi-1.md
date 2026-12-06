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
