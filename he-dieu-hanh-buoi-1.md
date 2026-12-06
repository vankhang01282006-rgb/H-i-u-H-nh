# Hệ điều hành buổi 1 · Chương 1: Giới thiệu chung

**06/12/2026 · 5 giờ học.** Mục tiêu là tự giải thích được vai trò của hệ điều hành, phân biệt các cách tổ chức thực thi chương trình và so sánh ba cấu trúc hệ điều hành.

## 40 phút · Hệ điều hành là gì?

**Hệ điều hành (HĐH)** là phần mềm hệ thống làm trung gian giữa người dùng, chương trình ứng dụng và phần cứng. Hai chức năng cơ bản là **quản lý tài nguyên** và **quản lý việc thực hiện chương trình**.

| Chức năng | Hiểu đơn giản | Ví dụ khi mở trình duyệt |
|---|---|---|
| Quản lý tài nguyên | Theo dõi, cấp phát và bảo vệ CPU, RAM, ổ đĩa và thiết bị vào/ra. | HĐH cấp bộ nhớ cho trình duyệt và ngăn tiến trình truy cập trái phép vùng nhớ của tiến trình khác. |
| Quản lý việc thực hiện chương trình | Tạo môi trường để chương trình chạy, điều phối việc thực thi và thu hồi tài nguyên khi kết thúc. | HĐH tạo tiến trình, chuẩn bị không gian địa chỉ và lập lịch để tiến trình được chạy trên CPU. |

**Chương trình** là tập lệnh có thể lưu trên đĩa. **Tiến trình** là một thể hiện đang thực thi của chương trình và có trạng thái cùng tài nguyên đi kèm.

**Câu tự luận:** Trình bày khái niệm HĐH và phân tích hai chức năng cơ bản. Tự viết theo thứ tự **định nghĩa → giải thích từng chức năng → ví dụ**.

## 35 phút · Các dịch vụ của hệ điều hành

| Dịch vụ | Ví dụ |
|---|---|
| Tải và chạy chương trình | Mở trình duyệt. |
| Giao diện người dùng | Bấm biểu tượng hoặc nhập lệnh để chạy ứng dụng. |
| Làm việc với hệ thống file | Tạo, mở, đọc, ghi hoặc xóa tệp. |
| Thao tác vào/ra | Gửi tài liệu tới máy in. |
| Cấp phát tài nguyên | Cấp thời gian CPU và RAM cho ứng dụng. |
| Bảo vệ và kiểm soát truy cập | Kiểm tra quyền khi người dùng mở một tệp. |

Che bảng rồi kể **ba dịch vụ, mỗi dịch vụ kèm một ví dụ**.

## 30 phút · Giao diện lập trình và lời gọi hệ thống

Ứng dụng yêu cầu dịch vụ của hệ điều hành thông qua **lời gọi hệ thống (system call)**, thường qua hàm thư viện. Ví dụ, khi ứng dụng cần đọc tệp, nó gọi hàm đọc. Lời gọi hệ thống tương ứng chuyển yêu cầu vào nhân. Nhân kiểm tra quyền, thực hiện thao tác và trả kết quả hoặc mã lỗi.

Tự viết luồng **ứng dụng → hàm thư viện → lời gọi hệ thống → nhân → kết quả**. Nêu thêm một ví dụ với mở tệp hoặc tạo tiến trình.

## 60 phút · Xử lý theo mẻ, đa chương trình và chia sẻ thời gian

| Cách tổ chức | Cơ chế | Mục tiêu |
|---|---|---|
| Xử lý theo mẻ | Gom công việc thành mẻ. Trình giám sát tự nạp công việc kế tiếp khi công việc trước kết thúc. | Giảm thời gian chuyển công việc thủ công. |
| Đa chương trình | Giữ nhiều chương trình trong bộ nhớ. Khi một chương trình chờ vào/ra, CPU có thể chạy chương trình khác. | Giảm thời gian CPU rảnh. |
| Chia sẻ thời gian | CPU luân phiên cấp các lát thời gian ngắn cho công việc và chuyển đổi nhanh giữa chúng. | Cho người dùng tương tác và nhận phản hồi nhanh. |

**Ví dụ.** A chờ đĩa 8 ms và B đã sẵn sàng. Đa chương trình cho phép CPU chạy B trong lúc A chờ đĩa. Với chia sẻ thời gian, HĐH còn có thể chuyển từ A sang B khi hết lát thời gian của A dù A vẫn có thể chạy.

## 85 phút · Thành phần, nhân và cấu trúc

- **Thành phần.** Quản lý tiến trình, bộ nhớ, hệ thống tệp, thiết bị vào/ra, lưu trữ, bảo vệ và hỗ trợ mạng. Với mỗi mục, tự nêu một việc cụ thể mà HĐH thực hiện.
- **Nhân (kernel).** Phần cốt lõi của HĐH. Ở chế độ người dùng, ứng dụng có quyền hạn chế. Ở chế độ nhân, hệ thống có thể thực hiện lệnh đặc quyền. Lời gọi hệ thống là một cách để ứng dụng yêu cầu nhân thực hiện thao tác được kiểm soát.
- **Nguyên khối.** Nhiều dịch vụ chạy trong không gian nhân. Gọi giữa các thành phần thường trực tiếp, nhưng lỗi trong một thành phần có thể ảnh hưởng toàn hệ thống.
- **Phân lớp.** Chia HĐH thành các lớp, lớp trên dùng dịch vụ của lớp dưới. Ranh giới rõ giúp dễ kiểm tra, nhưng chia lớp hợp lý có thể khó.
- **Vi nhân.** Giữ các chức năng thiết yếu trong nhân và đưa nhiều dịch vụ ra không gian người dùng. Điều này giúp cô lập dịch vụ, đồng thời có thể phát sinh chi phí trao đổi thông điệp.
- **Ví dụ trong slide.** UNIX, MINIX, Linux, MS-DOS và Windows NT. Liên hệ MINIX với vi nhân và Linux với nhân nguyên khối có hỗ trợ mô-đun.

## 50 phút · Tự kiểm tra

Viết câu trả lời từ giấy trắng rồi mở gợi ý để tự chấm.

1. Định nghĩa HĐH, nêu hai chức năng và cho ví dụ khi mở trình duyệt.
2. Mô tả quá trình ứng dụng đọc tệp thông qua lời gọi hệ thống. Vì sao cần phân biệt chế độ người dùng và chế độ nhân?
3. So sánh xử lý theo mẻ, đa chương trình và chia sẻ thời gian. Giải thích CPU có thể làm gì khi tiến trình đang chờ I/O.
4. So sánh nguyên khối, phân lớp và vi nhân. Với mỗi cấu trúc, nêu một đặc điểm và một đánh đổi.

<details>
<summary>Gợi ý tự chấm</summary>

1. Có đủ vai trò trung gian, quản lý tài nguyên và quản lý thực thi. Ví dụ nêu được việc tạo tiến trình, cấp RAM hoặc lập lịch CPU.
2. Nêu được ứng dụng gọi hàm, nhân nhận yêu cầu, kiểm tra quyền và trả kết quả. Hai chế độ giúp giới hạn quyền của ứng dụng với tài nguyên hệ thống.
3. Phân biệt tự động chạy công việc theo mẻ, chuyển CPU khi một chương trình chờ I/O và luân phiên theo lát thời gian để giảm thời gian phản hồi.
4. Phân biệt dịch vụ trong nhân, dịch vụ tách theo lớp và dịch vụ tách ra không gian người dùng. Nêu đúng đánh đổi về cách tổ chức, chi phí giao tiếp hoặc cô lập lỗi.

</details>

Đối chiếu với Chương 1, trang 7–53. [Slide Chương 1](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf) · [Lịch ôn tháng 12](lich-on-thi-thang-12-2026.md)
