# Lời giải ngân hàng câu hỏi thi Hệ điều hành

Bài giải trình bày đủ **69 câu** theo thứ tự ngân hàng. Mỗi câu có yêu cầu đề, bài làm và phần trích slide để đối chiếu. Câu 1.1–1.12 được viết lại theo PDF đáp án mẫu do người học cung cấp. Các câu còn lại dựa trên câu hỏi trong ngân hàng và các slide tương ứng.

Trong ngân hàng, **Chương 2 là Quản lý tiến trình** và **Chương 4 là Hệ thống file**. Thứ tự của hai chương này trong bộ slide khác thứ tự trong ngân hàng.

Ở các bài điều độ, bỏ qua chi phí chuyển ngữ cảnh, dùng thứ tự đến để phá hòa nếu đề không quy định, và tính `W = C − A − B` với C là lúc hoàn thành, A là lúc đến và B là tổng thời gian CPU.

## Loại 1 điểm

### Chương 1

#### 1.1 · Giao diện lập trình của HĐH

**Yêu cầu của đề.** Trình bày giao diện lập trình của hệ điều hành.

**Bài làm tự luận.**

Câu 1.1 (Chương 1). Giao diện lập trình của hệ điều 

**Để chương trình dùng được các dịch vụ của HĐH, HĐH cung cấp giao diện lập trình,
gồm các lời gọi hệ thống (system call

Lời gọi hệ thống là các lệnh đặc biệt mà chương trình ứng dụng gọi khi cần HĐH làm
một việc: tạo hoặc xóa file, cấp phát bộ nhớ, tạo tiến trình, vào/ra... Khi gọi, CPU
chuyển từ chế độ người dùng sang chế độ nhân, HĐH thực hiện xong thì quay về chế
độ người dùng

Lời gọi hệ thống được thực hiện qua các hàm của thư viện hệ thống. Các hàm này
giúp lập trình viên gọi đúng lời gọi hệ thống mà không phải làm việc trực tiếp với phần
cứng

Ví dụ: lệnh printf("Greetings") trong chương trình C gọi thư viện C chuẩn, thư viện gọi
lời gọi hệ thống write(), nhân thực hiện việc ghi ra màn hình rồi trả quyền điều khiển
về chương trình.
<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 22](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=22)

- **Trang 22**
  - Để các chương trình có thể sử dụng được những dịch vụ, HDH cung cấp giao diện lập trình.
  - Giao diện này bao gồm các lời gọi hệ thống (system call) mà chương trình sử dụng yêu cầu một dịch vụ nào đó từ phía HDH.
  - Lời gọi hệ thống: các lệnh đặc biệt mà CTUD gọi khi cần yêu cầu HDH thực hiện một việc gì đó
  - Lời gọi hệ thống được thực hiện qua những thư viện hàm gọi là thư viện hệ thống. Các hàm này sẽ giúp người lập trình gọi lời gọi hệ thống tương ứng của hệ điều hành.

</details>

#### 1.2 · Xử lý theo mẻ

**Yêu cầu của đề.** Trình bày xử lý theo mẻ và ưu điểm. Hệ thống xử lý theo mẻ có cần HĐH không?

**Bài làm tự luận.**

**Kỹ thuật.** Gom các chương trình có yêu cầu tương tự thành một mẻ. Trong hệ thống cổ điển, cả mẻ được ghi lên băng từ và nạp vào máy để thực hiện lần lượt. Một chương trình giám sát (monitor) thường trực trong bộ nhớ. Khi một công việc hoàn thành, monitor tự động nạp và khởi động công việc kế tiếp.

**Ưu điểm.** Giảm thời gian đổi việc thủ công, giảm khoảng máy chờ giữa hai công việc và tăng khả năng tận dụng máy. Ví dụ, người vận hành nộp cả loạt bài tính một lần, thay vì phải nạp lại từng bài sau khi bài trước kết thúc.

**Hệ thống có cần HĐH không?** Có trong mô hình xử lý theo mẻ tự động. Monitor là dạng HĐH sơ khai vì nó đảm nhiệm việc nạp, khởi động và quản lý thực thi thay cho người vận hành.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 25](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=25)

- **Trang 25**
  - Chương trình được phân thành các mẻ: gồm những chương trình có yêu cầu giống nhau
  - Toàn bộ mẻ được nạp vào băng từ và được tải vào máy để thực hiện lần lượt
  - Chương trình giám sát (monitor):        mỗi khi một chương trình của mẻ kết thúc, chương trình giám sát tự động nạp chương trình tiếp theo vào máy và cho phép nó chạy =&gt; Giảm đáng kể thời gian chuyển đổi giữa hai chương trình trong cùng một mẻ
  - Trình giám sát là dạng đơn giản nhất của HDH
  - Ưu điểm: tăng và tận dụng hết công suất máy, giảm thời gian chờ đợi càng nhiều càng tốt.

</details>

#### 1.3 · Đa chương trình

**Yêu cầu của đề.** Định nghĩa đa chương trình, giải thích lý do sử dụng và nêu yêu cầu phần cứng.

**Bài làm tự luận.**

**Khái niệm.** Đa chương trình giữ nhiều chương trình trong bộ nhớ cùng lúc. Nếu chương trình đang chạy phải chờ vào/ra, HĐH chuyển CPU cho một chương trình khác đã sẵn sàng.

**Lý do sử dụng.** CPU thường nhanh hơn thiết bị vào/ra. Nếu chỉ có một chương trình trong bộ nhớ, CPU dễ rỗi trong lúc thiết bị xử lý. Đa chương trình dùng khoảng chờ đó để thực hiện công việc khác. Ví dụ, A chờ đĩa, CPU chạy B. Khi đĩa báo hoàn tất, A trở về hàng sẵn sàng.

**Phần cứng cần có.** RAM đủ cho nhiều chương trình, cơ chế bảo vệ để chương trình không xâm phạm vùng nhớ của nhau, và hỗ trợ I/O bằng **ngắt** và **DMA**. Ngắt báo sự kiện cho CPU. DMA chuyển khối dữ liệu giữa thiết bị và RAM với ít can thiệp CPU. HĐH đa chương trình phức tạp hơn vì phải điều phối các chương trình và tài nguyên đồng thời.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 27–29](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=27)

- **Trang 27**
  - Hệ thống chứa đồng thời nhiều chương trình trong bộ nhớ
  - Khi một chương trình phải dừng lại để thực hiện vào ra, HDH sẽ chuyển CPU sang thực hiện một chương trình khác
  - =&gt; Giảm thời gian chạy không tải của CPU
- **Trang 28**
  - Thời gian chờ đợi của CPU trong chế độ đa chương trình giảm đáng kể so với trong trường hợp đơn chương trình
  - HDH phức tạp hơn rất nhiều so với HDH đơn chương trình
  - Đòi hỏi hỗ trợ từ phần cứng, đặc biệt khả năng vào/ra bằng ngắt và cơ chế DMA
- **Trang 29**
  - Đa chương trình (Hạn chế)
  - Mặc dù đa chương trình cho phép sử dụng hiệu quả CPU và các tài nguyên khác của hệ thống song kỹ thuật này không cho người dùng tương tác với hệ thống.
  - Các máy tính thế hệ sau cho phép máy tính và người dùng làm việc trực tiếp thông quan màn hình và bàn phím.

</details>

#### 1.4 · Các thành phần của hệ thống máy tính

**Yêu cầu của đề.** Trình bày các thành phần của hệ thống máy tính và vai trò của HĐH.

**Bài làm tự luận.**

**Các thành phần từ dưới lên.**

1. **Phần cứng** cung cấp CPU, bộ nhớ và thiết bị vào/ra cho việc tính toán và xử lý dữ liệu.
2. **Hệ điều hành** điều phối và bảo vệ tài nguyên phần cứng, cung cấp dịch vụ cho phần mềm.
3. **Chương trình ứng dụng, chương trình hệ thống và tiện ích** dùng các dịch vụ đó để thực hiện công việc.
4. **Người dùng** làm việc với hệ thống qua ứng dụng hoặc giao diện HĐH.

**Vai trò của HĐH.** Làm trung gian giúp sử dụng máy thuận tiện và hiệu quả bằng cách quản lý tài nguyên và quản lý thực thi. Ví dụ khi lưu bài, ứng dụng yêu cầu ghi, HĐH kiểm tra quyền, tổ chức vùng lưu trữ và điều khiển I/O.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 9–10](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=9)

- **Trang 9**
  - Phần cứng: cung cấp các tài nguyên cần thiết cho việc tính toán, xử lý dữ liệu
  - Phần mềm: các chương trình cụ thể. (phần mềm hệ thống và phần mềm ứng dụng),
  - HDH: phần mềm đóng vai trò trung gian giữa phần cứng và người sử dụng chương trình ứng dụng, làm cho việc sử dụng hệ thống máy tính được tiện lợi và hiệu quả
- **Trang 10**
  - Được định nghĩa thông qua mục đích, vai trò, và chức năng trong hệ thống máy tính
  - Quản lý việc thực hiện các chương trình

</details>

#### 1.5 · Chia sẻ thời gian

**Yêu cầu của đề.** Trình bày HĐH chia sẻ thời gian.

**Bài làm tự luận.**

**Khái niệm.** Chia sẻ thời gian phát triển từ đa chương trình để nhiều người dùng có thể tương tác trực tiếp với hệ thống.

**Cơ chế.** CPU luân phiên cấp cho các công việc những khoảng ngắn gọi là lượng tử thời gian. Khi hết lượt, ngắt đồng hồ cho phép HĐH thu hồi CPU và chuyển sang công việc khác. Vì chuyển đổi nhanh, người dùng có cảm giác công việc của mình được phục vụ liên tục.

**Tác dụng.** Giảm thời gian từ lúc nhập lệnh đến khi thấy hệ thống phản hồi. Ví dụ, ba phiên A, B, C có thể nhận CPU luân phiên, rồi quay lại A nếu A chưa xong.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 31](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=31)

- **Trang 31**
  - Chia sẻ thời gian có thể coi như đa chương trình cải tiến
  - CPU lần lượt thực hiện các công việc khác nhau trong những khoảng thời gian ngắn gọi là lượng tử thời gian
  - Chuyển đổi giữa các công việc diễn ra với tần số cao và tốc độ CPU lớn
  - =&gt; Tất cả người dùng đều có cảm giác máy tính chỉ thực hiện chương trình của mình
  - =&gt; CPU được chia sẻ giữa những người dùng khác nhau tương tác trực tiếp với hệ thống

</details>

### Chương 2

#### 1.6 · Tiến trình và chương trình

**Yêu cầu của đề.** Định nghĩa tiến trình, phân biệt với chương trình và kể tên ít nhất bốn thao tác quản lý.

**Bài làm tự luận.**

**Khái niệm.** Tiến trình là một chương trình đang trong quá trình thực hiện. Có tiến trình người dùng và tiến trình hệ thống.

| Chương trình | Tiến trình |
|---|---|
| Thực thể tĩnh, gồm lệnh và dữ liệu, có thể lưu thành các byte trên đĩa. | Thực thể động, có PID, trạng thái và ngữ cảnh thực thi. |
| Có thể được dùng để khởi chạy nhiều lần. | Mỗi lần chạy có thể tạo một tiến trình riêng, được cấp RAM, thời gian CPU và tài nguyên khác. |

**Các thao tác quản lý.** Tạo mới, kết thúc, chuyển đổi giữa các tiến trình, điều độ, tạm đình chỉ và khôi phục, đồng bộ hóa và liên lạc, xử lý bế tắc. Đề chỉ yêu cầu nêu tên ít nhất bốn thao tác.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 4, 10

- **Trang 4**
  - Tiến trình là một chương trình đang trong quá trình thực hiện Chương trình Thực thể tĩnh Không sở hữu tài nguyên cụ thể hiện lệnh
  - Tiến trình được sinh ra khi chương trình được tải vào bộ nhớ để thực hiện
  - Tiến trình người dùng
- **Trang 10**
  - Gán số định danh cho tiến trình được tạo mới và tạo một ô trong bảng tiến trình
  - Tạo không gian nhớ cho tiến trình và PCB
  - Liên kết PCB của tiến trình vào các danh sách quản lý

</details>

#### 1.7 · Tạo và kết thúc tiến trình

**Yêu cầu của đề.** Trình bày thao tác tạo mới và các trường hợp tiến trình có thể kết thúc.

**Bài làm tự luận.**

**Các bước tạo tiến trình mới.**

1. Cấp PID và tạo mục quản lý trong bảng tiến trình.
2. Chuẩn bị không gian địa chỉ và vùng lưu PCB.
3. Khởi tạo PCB, gồm trạng thái, thanh ghi, thông tin điều độ và tài nguyên ban đầu.
4. Liên kết PCB vào danh sách quản lý thích hợp. Khi được tiếp nhận, đưa vào hàng sẵn sàng.

**Các trường hợp kết thúc.** Tiến trình có thể tự kết thúc bình thường qua `exit()`, tự báo lỗi hoặc bị chấm dứt vì lỗi nghiêm trọng, không được cấp đủ bộ nhớ, vượt giới hạn thời gian, bị cha kết thúc theo cơ chế hệ thống, hoặc bị HĐH/quản trị viên chấm dứt. HĐH thu hồi tài nguyên và có thể chuyển trạng thái thoát cho tiến trình cha.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 10–11

- **Trang 10**
  - Gán số định danh cho tiến trình được tạo mới và tạo một ô trong bảng tiến trình
  - Tạo không gian nhớ cho tiến trình và PCB
  - Liên kết PCB của tiến trình vào các danh sách quản lý
- **Trang 11**
  - Kết thúc bình thường: yêu cầu HDH kết thúc mình bằng cách gọi lời gọi hệ thống exit()
  - Bị tiến trình cha kết thúc
  - Yêu cầu nhiều bộ nhớ hơn so với số lương hệ thống có thể cung cấp
  - Thực hiện lâu hơn thời gian giới hạn
  - Do quản trị hệ thống hoặc hệ điều hành kết thúc

</details>

#### 1.8 · Thread

**Yêu cầu của đề.** Định nghĩa luồng thực thi, luồng mức người dùng và luồng mức nhân.

**Bài làm tự luận.**

**Dòng (luồng) thực hiện: một chuỗi lệnh của tiến trình được cấp phát CPU để thực
hiện độc lập. Tiến trình vừa là đơn vị sở hữu tài nguyên, vừa là đơn vị thực hiện tính
toán; HĐH hiện đại tách vai trò thứ hai ra cho dòng, cho phép một tiến trình có nhiều
dòng (đa luồng).

**Dòng mức người dùng: do ứng dụng tự tạo và quản lý bằng thư viện của ngôn ngữ lập
trình, HĐH không biết đến chúng và vẫn coi tiến trình là một đơn vị duy nhất với một
trạng thái.

**Dòng mức nhân: do HĐH tạo và quản lý, thông qua các lời gọi hệ thống để tạo, xóa
dòng và thay đổi tham số. HĐH cấp CPU trực tiếp cho từng dòng (Windows và Linux
hỗ trợ).
<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 15–17, 23, 26

- **Trang 15**
  - Tiến trình là 1 đơn vị sở hữu tài nguyên
  - Tiến trình là 1 đơn vị thực hiện công việc tính toán xử lý
  - Các HDH trước đây: mỗi tiến trình chỉ tương ứng với 1 đơn vị xử lý duy nhất
- **Trang 16**
  - HDH hiện đại: cho phép tách riêng vai trò thực hiện lệnh của tiến trình
  - Mỗi đơn vị thực hiện lệnh của tiến trình, tức là 1 chuỗi lệnh được cấp phát CPU để thực hiện độc lập được gọi là một luồng thực hiện
  - HDH hiện nay thường hỗ trợ đa luồng (multithreading) =&gt; cho phép nhiều chuỗi lệnh được thực hiện cùng một lúc
- **Trang 17**
  - Trong hệ thống cho phép đa luồng, tiến trình vẫn là
  - Không gian nhớ của tiến trình (logic): chứa chương trình (các lệnh), phần dữ liệu cuả tiến trình.
  - Các tài nguyên khác: các file đang mở, thiết bị hoặc cổng vào/ra
- **Trang 23**
  - Do trình ứng dụng tự tạo ra và quản lý
  - HĐH không biết về sự tồn tại của những dòng như vậy
  - Sử dụng thư viện do ngôn ngữ lập trình cung cấp
- **Trang 26**
  - Luồng mức nhân được HĐH tạo ra và quản lý
  - HĐH cung cấp giao diện lập trình: gồm các lời gọi hệ thống mà trình ứng dụng có thể yêu cầu tạo/ xóa luồng và thay đổi tham số liên quan quản lý dòng
  - Tăng tính đáp ứng và khả năng thực hiện đồng thời của các luồng trong cùng tiến trình

</details>

#### 1.9 · Round Robin

**Yêu cầu của đề.** Trình bày RR và cho ví dụ tính thời gian chờ trung bình.

**Bài làm tự luận.**

**Cơ chế.** Round Robin là điều độ FIFO có phân phối lại, thường dùng trong hệ chia sẻ thời gian. Khi CPU rảnh, lấy tiến trình đầu hàng và đặt đồng hồ theo lượng tử q. Nếu tiến trình kết thúc hoặc chờ I/O trước khi hết q, CPU được cấp lại. Nếu hết q mà chưa xong, ngắt đồng hồ đưa tiến trình về cuối hàng sẵn sàng. q quá lớn khiến RR gần FCFS, q quá nhỏ làm tăng chuyển ngữ cảnh.

**Ví dụ.** P1, P2, P3 cùng đến lúc 0 theo thứ tự đó, burst lần lượt 24, 3, 3 và q = 4.

```text
0 ─ P1 ─ 4 ─ P2 ─ 7 ─ P3 ─ 10 ─ P1 ─ 14 ─ P1 ─ 18 ─ P1 ─ 22 ─ P1 ─ 26 ─ P1 ─ 30
```

Sau 0–4, P1 còn 20 và quay về cuối hàng. P2 và P3 lần lượt hoàn thành ở 7 và 10. P1 chạy hết phần còn lại tới 30. Dùng W = C − A − B, ta có W₁ = 30 − 0 − 24 = 6, W₂ = 7 − 0 − 3 = 4, W₃ = 10 − 0 − 3 = 7. Chờ trung bình là **17/3 ≈ 5,67**. Câu 1.12 dùng cùng dữ liệu để so sánh.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 38–39

- **Trang 38**
  - Sửa đổi FCFS dùng cho các hệ chia sẻ thời gian
  - Có thêm cơ chế phân phối lại bằng cách sử dụng ngắt của đồng hồ
  - Hệ thống xác định những khoảng thời gian nhỏ gọi là lượng tử/ lát cắt thời gian t
  - Khi CPU được giải phóng, HDH đặt thời gian của đồng hồ bằng độ dài lượng tử, lấy tiến trình ở đầu hàng đợi và cấp CPU cho nó
  - Tiến trình kết thúc trước khi hết thời gian t: trả quyền điều khiển cho HDH
- **Trang 39**
  - Tiến trình đang thực hiện bị dừng lại
  - Quyền điều khiển chuyển cho hàm xử lý ngắt của HDH
  - HDH chuyển tiến trình về cuối hàng đợi, lấy tiến trình ở đầu và tiếp tục
  - Cải thiện thời gian đáp ứng so với FCFS
  - Thời gian chờ đợi trung bình vẫn dài
  - Lựa chọn độ dài lượng tử thời gian?

</details>

#### 1.10 · PCB

**Yêu cầu của đề.** Nêu các thông tin lưu trong PCB.

**Bài làm tự luận.**

**PCB** (Process Control Block) là khối thông tin HĐH dùng để quản lý một tiến trình. Các nhóm thông tin chính gồm:

1. **PID và trạng thái** để nhận diện, theo dõi tiến trình.
2. **Ngữ cảnh CPU** gồm PC, con trỏ stack, thanh ghi trạng thái và thanh ghi đa năng. Khi tiến trình được chạy trở lại, HĐH khôi phục các giá trị này để tiếp tục đúng chỗ.
3. **Thông tin điều độ** như mức ưu tiên và liên kết hàng đợi.
4. **Thông tin quản lý bộ nhớ** như thông tin vùng địa chỉ hoặc bảng trang.
5. **Tài nguyên I/O** như file đang mở và thiết bị đang dùng.
6. **Thông tin thống kê** như thời gian CPU đã dùng, hạn mức và thông tin kế toán.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 7–8

- **Trang 7**
  - Để có thể quản lý tiến trình, HĐH cần có các thông tin về tiến trình đó.
  - Thông tin của tiến trình được lưu trong một cấu trúc dữ liệu gọi là khối quản lý tiến trình - PCB (Process Control Block)
  - Số định danh của tiến trình (PID) Trạng thái tiến trình: một trong năm trạng thái
  - Thanh ghi con trỏ lệnh: trỏ tới lệnh tiếp theo
  - Thanh ghi con trỏ ngăn xếp: lưu tham số/tình trạng hàm khi thực hiện lời gọi hàm/thủ tục của chương trình
  - Các thanh ghi điều kiện và trạng thái: chứa trạng thái sau khi thực hiện phép toán logic/số học
  - Các thanh ghi đa năng
- **Trang 8**
  - Lý do phải lưu lại các thanh ghi này trong PCB là do tiến trình có thể bị chuyển khỏi trạng thái chạy để nhường chỗ cho tiến trình khác. Khi tiến trình quay trời lại, HĐH sẽ dùng thông tin từ PCB để khôi phục lại nội dung các thanh ghi, cho phép tiến trình thực hiện lại từ trạng tháitrước lúc dừng.
  - Thông tin phục vụ điều độ tiến trình: mức độ ưu tiên của tiến trình, vị trí trong hàng đợi, …
  - Thông tin về bộ nhớ của tiến trình
  - Danh sách các tài nguyên khác: các file đang mở, thiết bị vào ra mà tiến trình sử dụng
  - Thông tin thống kê phục vụ quản lý: thời gian sử dụng CPU, giới hạn thời gian

</details>

#### 1.11 · Tiêu chí điều độ

**Yêu cầu của đề.** Trình bày tiêu chí đánh giá thuật toán điều độ tiến trình.

**Bài làm tự luận.**

1. **Thông lượng** là số tiến trình hoàn thành trong một đơn vị thời gian. Càng cao càng tốt.
2. **Mức sử dụng CPU** là tỷ lệ thời gian CPU bận. Mục tiêu là giảm thời gian chạy không tải.
3. **Thời gian vòng đời (quay vòng)** tính từ lúc tiến trình đến đến lúc hoàn thành, bằng C − A.
4. **Thời gian chờ** là tổng thời gian nằm ở hàng sẵn sàng chờ CPU. Trong bài mỗi tiến trình có một burst, W = C − A − B.
5. **Thời gian đáp ứng** là khoảng thời gian từ khi có yêu cầu đến khi nhận phản hồi đầu tiên. Trong bài điều độ CPU đơn giản thường tính bằng thời điểm chạy lần đầu trừ lúc đến.
6. **Tính dự đoán được** yêu cầu vòng đời, chờ và đáp ứng tương đối ổn định khi tải thay đổi.
7. **Tính công bằng** yêu cầu các tiến trình cùng mức ưu tiên được đối xử theo quy tắc nhất quán.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 34–35

- **Trang 34**
  - Số lượng tiến trình thực hiện xong trong 1 đơn vị thời gian
  - Hiệu suất sử dụng CPU
  - Thời gian từ lúc có yêu cầu tạo tiến trình đến khi kết thúc 
  - Thời gian chờ đợi: tổng thời gian tiến trình nằm trong trạng thái sẵn sàng chờ cấp CPU
  - Ảnh hưởng trực tiếp của thuật toán điều độ tiến trình
- **Trang 35**
  - Thời gian đáp ứng: Đây là tiêu chí hướng tới người dùng và thường được sử dụng trong hệ thống tương tác trực tiếp.
  - Tính dự đoán được: Vòng đời, thời gian chờ đợi, thời gian đáp ứng phải ổn định, không phụ thuộc vào tải của hệ thống
  - Tính công bằng: Các tiến trình cùng độ ưu tiên phải được đối xử như nhau

</details>

#### 1.12 · FCFS: Điều độ đến trước phục vụ trước

**Yêu cầu của đề.** Trình bày FCFS và cho ví dụ tính thời gian chờ trung bình.

**Bài làm tự luận.**

**Cơ chế.** FCFS cấp CPU cho tiến trình yêu cầu trước. HĐH xếp tiến trình sẵn sàng vào hàng FIFO. Tiến trình mới vào cuối hàng. Tiến trình đang chạy giữ CPU đến hết burst hoặc khi bị chặn. Thuật toán đơn giản, nhưng một burst dài đứng đầu có thể làm hàng loạt tiến trình ngắn chờ lâu.

**Ví dụ.** P1, P2, P3 cùng đến lúc 0, burst lần lượt 24, 3, 3 và xếp đúng thứ tự này.

```text
0 ───────── P1 ───────── 24 ─ P2 ─ 27 ─ P3 ─ 30
```

P1 chạy ngay nên chờ 0. P2 chờ P1 nên chờ 24. P3 chờ cả P1 và P2 nên chờ 27. Trung bình là **(0 + 24 + 27)/3 = 17**. Nếu thứ tự đến tại mốc 0 là P2, P3, P1, các thời gian chờ theo thứ tự mới là 0, 3, 6, trung bình **3**. Ví dụ cho thấy FCFS nhạy với thứ tự vào hàng.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 36–37

- **Trang 36**
  - Tiến trình yêu cầu CPU trước sẽ được cấp trước
  - HDH xếp các tiến trình sẵn sàng vào hàng đợi FIFO
  - Tiến trình mới được xếp vào cuối hàng đợi
  - Đơn giản, đảm bảo tính công bằng
  - Thời gian chờ đợi trung bình lớn
  - =&gt; Ảnh hưởng lớn tới hiệu suất chung của toàn hệ thống
  - Thường là thuật toán điều độ không phân phối lại, sau khi tiến trình được cấp CPU, tiến trình đó sẽ sử dụng CPU đến khi kết thúc hoặc phải dừng lại để chờ kết quả vào ra.

</details>

### Chương 3

#### 1.13 · Địa chỉ logic và vật lý

**Yêu cầu của đề.** Định nghĩa địa chỉ logic và địa chỉ vật lý.

**Bài làm tự luận.**

Địa chỉ logic là địa chỉ tương đối mà chương trình ứng dụng làm việc với. Mỗi lệnh và dữ liệu được gán một địa chỉ tính từ một vị trí nào đó, không phụ thuộc tiến trình nằm đâu trong bộ nhớ.
Địa chỉ vật lý là địa chỉ thật, chính xác trong bộ nhớ máy tính, dùng để các mạch nhớ truy cập chương trình và dữ liệu. Địa chỉ này do HĐH quản lý, chương trình ứng dụng không quan tâm.
Địa chỉ logic được chuyển thành địa chỉ vật lý nhờ khối ánh xạ địa chỉ MMU(Memory Mapping Unit), do phần cứng thực hiện và hoàn toàn trong suốt với chương trình.

Ví dụ, hai tiến trình đều có thể tạo địa chỉ logic 100, nhưng bảng ánh xạ của chúng có thể đưa hai địa chỉ ấy tới hai vị trí khác nhau trong RAM. HĐH thiết lập ánh xạ và MMU áp dụng nó.

**Vai trò của ánh xạ.** Bộ nạp và HĐH có thể chọn nơi đặt tiến trình sau khi chương trình đã được biên dịch. Nhờ ánh xạ lúc thực thi, lệnh vẫn dùng địa chỉ logic cũ khi nơi đặt trong RAM thay đổi. Phần cứng cũng có thể từ chối địa chỉ không thuộc tiến trình.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 6–7](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=6)

- **Trang 6**
  - Phân biệt với địa chỉ vật lý, CTUD chỉ quan tâm tới địa chỉ địa chỉ logic còn địa chỉ vật lý là do HDH.
  - Gán cho các lệnh và dữ liệu không phụ thuộc vào vị trí cụ thể tiến trình trong bộ nhớ
  - Chương trình ứng dụng chỉ nhìn thấy và làm việc với địa chỉ logic này
  - Là địa chỉ tương đối tức là mỗi phần tử của chương trình được gán một địa chỉ tương đối đối với một vị trí nào đó
- **Trang 7**
  - Là địa chỉ chính xác trong bộ nhớ máy tính
  - Các mạch nhớ sử dụng để truy nhập tới chương trình và dữ liệu
  - Địa chỉ logic được chuyển thành địa chỉ vật lý nhờ khối ánh xạ địa chỉ. (MMU=Memory Mapping Unit)

</details>

#### 1.14 · Phân chương cố định

**Yêu cầu của đề.** Trình bày phân chương cố định.

**Bài làm tự luận.**

Chia RAM thành các phân chương có kích thước cố định, có thể bằng hoặc khác nhau. Mỗi phân chương chứa tối đa một tiến trình tại một thời điểm. Dễ quản lý, nhưng số tiến trình đồng trú bị giới hạn và phần còn dư trong phân chương gây phân mảnh trong.

Ví dụ, tiến trình cần 70 KB được cấp phân chương 100 KB thì 30 KB dư nằm trong phần đã cấp. Tiến trình lớn hơn mọi phân chương không thể được nạp dù tổng chỗ trống có thể đủ.

**Cách chọn phân chương.** Với các chương bằng nhau, tiến trình có thể vào bất kỳ chương trống nào đủ lớn. Với kích thước khác nhau, có thể dùng hàng riêng theo cỡ hoặc một hàng chung và chọn chương trống phù hợp. Nếu dùng hàng riêng, một chương lớn có thể rỗi trong khi hàng của chương nhỏ đang ùn.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 17–19](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=17)

- **Trang 17**
  - Chia MEM thành các chương với kích thước cố định ở những vị trí cố định
  - Mỗi chương chứa được đúng một tiến trình =&gt; số tiến trình tối đa có thể chứa đồng thời bị giới hạn bởi số lượng chương.
  - Khi được tải vào, tiến trình được cấp phát một chương. Sau khi tiến trình kết thúc, HDH giải phóng chương và chương có thể được cấp phát cho tiến trình mới.
- **Trang 18**
  - Kích thước các chương khác nhau: Có hai cách lựa chọn chương nhớ để cấp cho tiến trình đang chờ đợi
  - Chọn chương có kích thước nhỏ nhất: cần có hàng đợi lệnh cho mỗi chương.
  - Mỗi chương có một hàng đợi riêng, tiến trình có kích thước phù hợp với chương nào sẽ nằm trong hàng đợi của chương đó
- **Trang 19**
  - Mỗi khi có một chương trống, tiến trình nằm gần đầu hàng đợi nhất và có kích thước phù hợp với chương nhất sẽ được tải và thực hiện
  - Khi 1 chương được giải phóng: chọn tiến trình gần đầu hàng đợi nhất và có kích thước phù hợp nhất

</details>

#### 1.15 · Ánh xạ khi phân chương

**Yêu cầu của đề.** Trình bày ánh xạ địa chỉ khi phân chương.

**Bài làm tự luận.**

Thanh ghi base chứa địa chỉ đầu vùng cấp phát, limit là kích thước vùng hợp lệ. Với offset d, nếu `0 ≤ d < limit`, địa chỉ vật lý = `base + d`. Nếu vượt giới hạn, phần cứng báo lỗi. Ví dụ base 8.000, limit 600, d = 250 cho địa chỉ 8.250.

Trong ví dụ, 250 nhỏ hơn limit 600 nên hợp lệ và MMU cộng 8.000 + 250. Nếu d = 600, truy cập đã vượt byte cuối của vùng vì các độ lệch hợp lệ chỉ từ 0 đến 599.

**Các bước.** Khi nạp tiến trình, HĐH ghi vị trí bắt đầu vào thanh ghi cơ sở và độ dài cho phép vào thanh ghi giới hạn. Với từng truy cập, phần cứng kiểm tra độ lệch trước khi cộng địa chỉ cơ sở. Khi chuyển tiến trình, phải nạp lại hai giá trị của tiến trình mới. Nếu di chuyển tiến trình mà độ dài giữ nguyên, đổi base và giữ limit.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 26–27](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=26)

- **Trang 26**
  - Vị trí các chương thường không biết trước và có thể thay đổi
  - Cấm truy cập trái phép: tiến trình này truy cập tới phần MEM của tiến trình khác
  - Ánh xạ địa chỉ do phần cứng đảm nhiệm
- **Trang 27**
  - Thanh ghi cơ sở: chứa địa chỉ bắt đầu của tiến trình
  - Thanh ghi giới hạn: chứa độ dài chương
  - Địa chỉ logic được so sánh với nội dung của thanh ghi giới hạn
  - Nếu lớn hơn: lỗi truy cập
  - Nhỏ hơn: được đưa tới bộ cộng với thanh ghi cơ sở để thành địa chỉ vật lý
  - Nếu chương bị di chuyển thì nội dung của thanh ghi cơ sở bị thay đổi chứa địa chỉ vị trí mới

</details>

#### 1.16 · Phân đoạn

**Yêu cầu của đề.** Trình bày khái niệm phân đoạn và ưu, nhược điểm.

**Bài làm tự luận.**

Chia chương trình thành các đoạn logic có độ dài thay đổi, như mã, dữ liệu và stack. Dễ bảo vệ, chia sẻ và tổ chức theo từng đoạn. Nhược điểm là phân mảnh ngoài, khó cấp phát và có thể phải dồn vùng trống nếu hỗ trợ di chuyển.

Mỗi đoạn được mô tả bằng địa chỉ đầu và độ dài. Hai tiến trình có thể dùng chung một đoạn mã chỉ đọc và giữ các đoạn dữ liệu riêng. Các lỗ trống rải rác có thể làm một yêu cầu đoạn lớn không tìm được vùng liên tục.

**Thông tin mỗi đoạn.** Mỗi đoạn có base, độ dài và có thể có quyền đọc/ghi/thực thi. Đoạn mã có thể đọc và thực thi nhưng không ghi; đoạn dữ liệu có thể ghi. Đoạn và chương là hai đơn vị khác nhau: chương là vùng cấp cho cả tiến trình trong kỹ thuật phân chương, còn đoạn phản ánh phần logic của tiến trình.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 42–43](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=42)

- **Trang 42**
  - Chương trình thường được chia thành nhiều phần: dữ liệu, lệnh, ngăn xếp
  - Chia chương trình thành các đoạn theo cấu trúc logic
  - Mỗi đoạn được phân vào 1 vùng nhớ, có kích thước không bằng nhau
  - Mỗi đoạn tương ứng với không gian địa chỉ riêng, được phân biệt bởi tên (STT) và độ dài của mình
  - Các vùng nhớ thuộc các đoạn khác nhau có thể nằm ở vị trí khác nhau
- **Trang 43**
  - Giống phân chương động: bộ nhớ được cấp phát theo từng vùng kích thước thay đổi
  - Khác phân chương động: chương trình có thể chiếm nhiều hơn 1 đoạn và không cần liên tiếp nhau trong MEM
  - Tránh hiện tượng phân mảnh trong
  - Dễ chia sẻ các đoạn giữa các tiến trình khác nhau
  - Kích thước mỗi đoạn có thể thay đổi mà không ảnh hưởng tới các đoạn khác

</details>

#### 1.17 · Ánh xạ khi phân đoạn

**Yêu cầu của đề.** Trình bày ánh xạ địa chỉ khi phân đoạn.

**Bài làm tự luận.**

Địa chỉ logic `(s,d)` có số đoạn và độ lệch. Kiểm tra s hợp lệ, quyền truy cập và `0 ≤ d < limit[s]`, rồi tính `base[s] + d`. Ví dụ đoạn 2 có base 5.000 và limit 300. Địa chỉ (2,100) cho 5.100, (2,300) lỗi.

MMU dùng s để chọn đúng mục bảng đoạn. Với (2,100), kiểm tra 100 < 300 rồi cộng 5.000 + 100. Với (2,300), phép kiểm tra giới hạn không đạt nên không sinh địa chỉ vật lý cho lần truy cập.

**Mô hình tra cứu.** CPU tạo cặp (s,d). Số s tra bảng đoạn để lấy base và limit; d được so với limit trước khi cộng. Với bảng có ba phần tử, s = 3 đã sai ngay từ bước tra bảng nếu đánh số từ 0, dù d nhỏ.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 44–45](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=44)

- **Trang 44**
  - Sử dụng bảng đoạn cho mỗi tiến trình. Mỗi ô tương ứng với
  - Địa chỉ cơ sở: vị trí bắt đầu của đoạn trong bộ nhớ
  - Địa chỉ giới hạn: độ dài đoạn, sử dụng để chống truy cập trái phép ra ngoài đoạn
  - S: số thứ tự/ tên đoạn
  - O: độ dịch trong đoạn
- **Trang 45**
  - Từ chỉ số đoạn s, vào bảng đoạn, tìm địa chỉ vật lý bắt đầu của đoạn
  - So sánh độ dịch o với chiều dài đoạn, nếu lớn hơn =&gt; địa chỉ sai
  - Địa chỉ vật lý mong muốn là tổng của địa chỉ vật lý bắt đầu đoạn và địa chỉ lệch

</details>

### Chương 4

#### 1.18 · Lợi ích của file và quy tắc tên

**Yêu cầu của đề.** Nêu lợi ích của khái niệm file và quy định cần chú ý khi đặt tên.

**Bài làm tự luận.**

File cho phép gom dữ liệu có liên quan dưới một tên, lưu lâu dài, tổ chức, truy cập, bảo vệ hoặc chia sẻ mà ứng dụng không phải biết vị trí vật lý. Khi đặt tên, xét độ dài, ký tự cấm, dấu cách, phần mở rộng, phân biệt hoa thường và tên dành riêng theo hệ thống.

Ví dụ, DOS cổ dùng tên 8.3. Hệ thống phân biệt hoa thường có thể coi BaoCao và baocao là hai tên riêng. Phải tuân thủ quy định của hệ thống đang sử dụng và phạm vi tên của thư mục.

**Ví dụ đặt tên.** Trong cùng thư mục, tên phải phân biệt được theo quy tắc hệ thống. Trong hai thư mục khác nhau, tên giống nhau vẫn có thể hợp lệ vì đường dẫn phân biệt được chúng. Khi đưa file qua nhiều hệ thống, phải xét cả quy tắc của nơi nhận, như ký tự dành riêng hoặc cách so sánh hoa thường.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 4–5](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=4)

- **Trang 4**
  - File được định nghĩa như tập hợp các thông tin liên quan đến nhau được đặt tên và được lưu trữ trên bộ nhớ ngoài
  - Người tạo file, người sở hữu
  - Thời gian tạo file, sửa file, truy cập lần cuối
- **Trang 5**
  - Cho phép xác định file
  - Là thông tin người dùng thường sử dụng nhất khi làm việc với file

</details>

#### 1.19 · Thư mục và vị trí khoản mục

**Yêu cầu của đề.** Định nghĩa thư mục. Các khoản mục có nhất thiết phải lưu gần nhau không?

**Bài làm tự luận.**

Thư mục chứa các khoản mục ánh xạ tên tới thông tin của file/thư mục con hoặc tới nơi lưu thông tin, chẳng hạn inode. Các khoản mục không bắt buộc nằm gần nhau trên đĩa. Vị trí tùy cách lưu các khối của thư mục. Thuộc tính của một file cũng có thể lưu ngoài khoản mục.

Khi tra tên, HĐH đọc cấu trúc thư mục rồi theo thông tin của khoản mục đến dữ liệu hoặc metadata. Ví dụ, khoản mục Ext2 lưu tên và số inode, còn inode lưu thuộc tính và tham chiếu đến các khối dữ liệu.

**Phân biệt hai loại gần nhau.** Khoản mục có thể được bố trí liên tiếp ở mức logic để đọc như một bảng, trong khi các khối chứa bảng được cấp rải rác trên đĩa. Ví dụ ROOT FAT12/16 có vùng cố định và các mục 32 byte, còn tổ chức đó không phải yêu cầu chung cho mọi thư mục.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 17–18, 34](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=17)

- **Trang 17**
  - Số lượng file lưu trữ trên đĩa rất lớn =&gt; phải tổ chức để dễ dàng quản lý, truy cập files
  - Không gian trên đĩa được chia thành các phần (partition/ volume) gọi là đĩa logic
  - Ví dụ: trên máy tính PC có 1 ổ cứng và có thể chia thành các ổ C,D,E =&gt; đĩa logic
- **Trang 18**
  - Toàn bộ thuộc tính của file được lưu trong thư mục, file chỉ chứa data =&gt; kích thước khoản mục, thư mục lớn
  - Một phần thuộc tính được lưu trữ luôn cùng với dữ liệu của file. Thư mục chỉ lưu thông tin tối thiểu cần thiết cho việc tìm kiếm vị trí file trên đĩa =&gt; kích thước giảm thuộc tính
- **Trang 34**
  - Thư mục hệ thống file Ext2 của Linux có cách tổ chức đơn giản
  - Khoản mục chứa tên file và địa chỉ I-node
  - Thông tin còn lại về các thuộc tính file và vị trí các khối dữ liệu được lưu trên I-node chứ không phải thư mục

</details>

#### 1.20 · HĐH có cần biết mọi cấu trúc file không?

**Yêu cầu của đề.** HĐH có cần biết và hỗ trợ cấu trúc file không? Giải thích.

**Bài làm tự luận.**

HĐH có thể cung cấp file thường như dãy byte để ứng dụng tự diễn giải, chẳng hạn định dạng ảnh hay CSDL. Hỗ trợ riêng một định dạng có thể giúp khai thác và kiểm soát thuận tiện, nhưng làm HĐH lớn và kém linh hoạt hơn.

Ví dụ, một trình đọc ảnh hiểu cấu trúc của PNG, còn HĐH thực hiện mở, đọc byte và kiểm tra quyền. Một số loại đặc biệt như định dạng thực thi cần cơ chế hỗ trợ riêng khi HĐH nạp chương trình.

**Đánh đổi.** Nếu HĐH hiểu bản ghi, ứng dụng có thể gọi thao tác theo bản ghi ngay và HĐH kiểm tra được cấu trúc. Nếu bổ sung cơ chế riêng cho mỗi định dạng, khi xuất hiện định dạng mới phải mở rộng HĐH. Cung cấp dãy byte và để thư viện giải mã giúp cùng một hệ thống phục vụ các định dạng khác nhau.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 6, 8](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=6)

- **Trang 6**
  - Các thông tin trong file có thể rất khác nhau
  - Có những file chứa nhiều thông tin không có cấu trúc: file văn bản. File có cấu trúc như: file CSDL, file excel.
  - =&gt; Cấu trúc của file cũng rất khác nhau và phụ thuộc vào thông tin chứa trong file
  - HDH có cần biết và hỗ trợ các kiểu cấu trúc file?
  - Các thao tác với file sẽ dễ dàng hơn đối với người lập trình ứng dụng
  - HDH có thể kiểm soát được các thao tác với file
  - Tăng kích thước hệ thống
- **Trang 8**
  - Đa số HDH không hỗ trợ và quản lý kiểu cấu trúc file
  - Cấu trúc file do chương trình ứng dụng và người dùng tự quản lý
  - Trong HDH UNIX, DOS, WINDOWS, file được xem như tập hợp các byte.
  - Các chương trình ứng dụng khác nhau sẽ tự tạo ra và quản lý cấu trúc file riêng mình.
  - Ví dụ: chương trình đồ họa lưu file dưới dạng mã nhị phân đã được giải nén, chương trình hệ thống quản lý dữ liệu sẽ tạo ra file bao gồm các bản ghi.

</details>

## Loại 2 điểm

### Chương 1

#### 2.1 · Các thành phần cơ bản của HĐH

**Yêu cầu của đề.** Trình bày ngắn gọn các thành phần cơ bản của hệ điều hành.

**Bài làm tự luận.**

Hệ điều hành gồm các thành phần sau:

1. **Quản lý tiến trình.** Tạo và kết thúc tiến trình, tạm treo và khôi phục khi cần. Thành phần này còn lập lịch cấp CPU, cung cấp cơ chế đồng bộ và liên lạc giữa các tiến trình, đồng thời xử lý bế tắc.
2. **Quản lý bộ nhớ.** Theo dõi những vùng nhớ đang dùng và còn trống, cấp phát và thu hồi bộ nhớ cho tiến trình. HĐH cũng quản lý bộ nhớ ảo và ánh xạ địa chỉ ảo sang địa chỉ vật lý.
3. **Quản lý hệ thống vào/ra.** Điều khiển thiết bị thông qua trình điều khiển và tổ chức trao đổi dữ liệu giữa tiến trình với thiết bị, chẳng hạn đọc dữ liệu từ đĩa hoặc gửi tài liệu tới máy in.
4. **Quản lý file và thư mục.** Tạo, xóa file và thư mục, thực hiện đọc và ghi file, đồng thời xác định các khối trên bộ nhớ ngoài dùng để lưu chúng.
5. **Hỗ trợ mạng và xử lý phân tán.** Quản lý thiết bị mạng, hỗ trợ các giao thức và điều phối truyền thông. Trong hệ thống phân tán, thành phần này còn có thể hỗ trợ cân bằng tải.
6. **Giao diện với người dùng.** Tiếp nhận yêu cầu của người dùng và chuyển thành thao tác hệ thống. Ví dụ, trình thông dịch lệnh Bash đọc lệnh người dùng nhập và yêu cầu hệ thống thực hiện lệnh.
7. **Các chương trình tiện ích và ứng dụng.** Cung cấp công cụ để người dùng thực hiện các công việc thông thường trên máy, chẳng hạn quản lý file hoặc kiểm tra đĩa.

[Đối chiếu slide Giới thiệu chung, trang 34–39](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=34)

#### 2.2 · Nhân và chế độ thực thi

**Yêu cầu của đề.** Trình bày nhân, chế độ nhân và chế độ người dùng.

**Bài làm tự luận.**

Nhân là phần cốt lõi, quản lý tài nguyên và thực hiện dịch vụ thiết yếu. Chế độ nhân cho phép lệnh đặc quyền và điều khiển phần cứng. Chế độ người dùng giới hạn quyền ứng dụng. Lời gọi hệ thống, ngắt hoặc ngoại lệ chuyển quyền điều khiển đến trình xử lý trong nhân theo cơ chế của CPU, sau đó có thể trả về chế độ người dùng.

Ví dụ, ứng dụng gọi đọc tệp ở chế độ người dùng. CPU chuyển đến thủ tục hệ thống ở chế độ nhân để kiểm tra và thực hiện yêu cầu rồi trả kết quả. Việc giới hạn quyền ứng dụng giúp ngăn nó tự điều khiển thiết bị hoặc can thiệp vùng nhớ được bảo vệ.

**Ý nghĩa bảo vệ.** Khi ứng dụng chạy ở chế độ người dùng, một lệnh bị hạn chế có thể gây ngoại lệ thay vì tự thay đổi cấu hình máy. Khi gọi hệ thống hợp lệ, CPU chỉ chuyển vào điểm vào đã quy định của nhân. Ứng dụng nhận kết quả sau khi quyền thực thi trở lại chế độ người dùng.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 40–41](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=40)

- **Trang 40**
  - HDH gồm rất nhiều thành phần, tuy nhiên độ quan trọng của các tp khác nhau, có những tp không thể thiếu là cơ sở cho toàn hệ thống hoạt động, một số tp của HDH cung cấp chức năng kém quan trọng hơn.
  - =&gt; chỉ tải những thành phần quan trọng không thể thiếu được vào bộ nhớ gọi là nhân.
  - Nhân (kernel) là phần cốt lõi, thực hiện các chức năng cơ bản nhất, quan trọng nhất của HDH và thường xuyên được giữ trong bộ nhớ
  - Kernel có nhiệm vụ quản lý tài nguyên hệ thống (liên lạc giữa các thành phần phần cứng và phần mềm)
- **Trang 41**
  - Máy tính hiện đại thường được thiết kế với hai chế độ thực hiện chương trình.
  - Nhân chạy trong chế độ đặc quyền – chế độ nhân: là chế độ mà chương trình thực hiện trong đó có đầy đủ quyền truy cập và điều khiển phần cứng máy tính.
  - Chế độ người dùng: chương trình thực hiện trong chế độ người dùng bị hạn chế rất nhiều quyền truy cập và sử dụng phần cứng.
  - Việc phân biệt chế độ nhân và chế độ người dùng nhằm mục đích ngăn không cho CTUD vô tình hoặc cố ý thực hiện những thao tác làm ảnh hưởng tới hệ thống.

</details>

#### 2.3 · Nguyên khối và phân lớp

**Yêu cầu của đề.** Trình bày nguyên khối và phân lớp, so sánh ưu và nhược điểm.

**Bài làm tự luận.**

Nguyên khối đặt nhiều dịch vụ trong một không gian nhân, gọi trực tiếp nhanh nhưng các phần phụ thuộc nhau và lỗi có thể lan rộng. Phân lớp chia chức năng thành tầng, tầng trên dùng dịch vụ tầng kề bên dưới trong mô hình slide. Ranh giới rõ giúp kiểm thử, bảo trì, song khó chia tầng hợp lý và có thể tăng chi phí khi lời gọi đi qua nhiều tầng.

So sánh theo cùng tiêu chí, nguyên khối thường có đường gọi ngắn hơn, còn phân lớp thuận lợi hơn khi xác định tầng gây lỗi. Một dịch vụ phân lớp có thể cần đi qua vài tầng trước khi đến trình điều khiển, nên chi phí thực tế phụ thuộc thiết kế.

**Ví dụ đường gọi.** Với nguyên khối, thành phần file gọi trực tiếp hàm lưu trữ trong nhân. Với phân lớp, lời gọi đi qua giao diện tầng file rồi tầng lưu trữ và thiết bị. Lớp giúp thay triển khai dưới một giao diện ổn định, nhưng lỗi thiết kế ranh giới có thể buộc đổi nhiều tầng.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 43, 45](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=43)

- **Trang 43**
  - Cấu trúc nguyên khối
  - Toàn bộ chương trình và dữ liệu của HĐH có chung 1 không gian nhớ. Do vậy, có thể coi là một khối duy nhất.
  - HĐH trở thành một tập hợp các thủ tục hay các chương trình con
  - Ưu điểm: nhanh, không mất thời gian giữa các không gian nhớ
  - Nhược điểm: Không an toàn: khi bất kỳ thành phần nào có sự cố thì toàn bộ hệ thống sẽ không hoạt động đc; Ko mềm dẻo và khó sửa đổi, thêm bớt tp nào sẽ ảnh hưởng tới toàn bộ hệ thống, khi có lỗi khó xác định lỗi do tp nào gây ra.
- **Trang 45**
  - Các thành phần được chia thành các lớp nằm chồng lên nhau
  - Mỗi lớp chỉ có thể liên lạc với lớp nằm kề bên trên và kề bên dưới
  - Mỗi lớp chỉ có thể sử dụng dịch vụ do lớp nằm ngay bên dưới cung cấp
  - Ưu điểm: chia nhỏ chức năng, dễ sử dụng, dễ sửa lỗi
  - Nhược điểm: khó thiết kế (xác định số lớp, phân chia thành phần các chức năng của mỗi lớp), tốc độ chậm hơn cấu trúc nguyên khối

</details>

#### 2.4 · Vi nhân so với nguyên khối và phân lớp

**Yêu cầu của đề.** Trình bày vi nhân và so sánh với nguyên khối, phân lớp.

**Bài làm tự luận.**

Vi nhân giữ cơ chế thiết yếu như lập lịch, IPC và phần quản lý địa chỉ cơ bản. Dịch vụ như file có thể chạy thành tiến trình riêng. So với nguyên khối, vi nhân dễ cô lập lỗi và thay dịch vụ hơn, đổi lại tốn IPC và chuyển chế độ. Phân lớp tổ chức phụ thuộc theo tầng, có lợi cho kiểm thử, nhưng bản thân việc chia tầng không bảo đảm các dịch vụ nằm trong không gian địa chỉ riêng.

Ví dụ, yêu cầu đọc tệp có thể được chuyển tới tiến trình dịch vụ file rồi nhận kết quả qua IPC. Nếu dịch vụ lỗi, hệ thống có thể cô lập hoặc khởi động lại dịch vụ tùy thiết kế. Đổi lại, đường gọi có thể dài hơn lời gọi nội bộ trong nhân nguyên khối.

**So sánh theo tiêu chí.** Về hiệu năng, lời gọi trực tiếp của nguyên khối thường ít chi phí hơn giao tiếp vi nhân. Về cách ly, dịch vụ người dùng của vi nhân có thể lỗi trong không gian riêng. Về tổ chức, phân lớp kiểm soát hướng phụ thuộc giữa tầng, nên một thiết kế vi nhân vẫn có thể tổ chức dịch vụ theo lớp.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 43, 45–46](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=43)

- **Trang 43**
  - Cấu trúc nguyên khối
  - Toàn bộ chương trình và dữ liệu của HĐH có chung 1 không gian nhớ. Do vậy, có thể coi là một khối duy nhất.
  - HĐH trở thành một tập hợp các thủ tục hay các chương trình con
- **Trang 45**
  - Các thành phần được chia thành các lớp nằm chồng lên nhau
  - Mỗi lớp chỉ có thể liên lạc với lớp nằm kề bên trên và kề bên dưới
  - Mỗi lớp chỉ có thể sử dụng dịch vụ do lớp nằm ngay bên dưới cung cấp
- **Trang 46**
  - Cấu trúc vi nhân (micro kernel)
  - Nhân có kích thước nhỏ, chỉ chứa các chức năng quan trọng nhất
  - Các chức năng còn lại được đặt vào các modul riêng: chạy trong chế độ đặc quyền hoặc người dùng. Khi có yêu cầu từ ứng dụng, nhân sẽ chuyển cho module tương ứng để xử lý và nhận lại kết quả, nhân chủ yếu đóng vai trò trung gian liên lạc.

</details>

#### 2.5 · Đa chương trình và hiệu suất CPU

**Yêu cầu của đề.** Trình bày đa chương trình, cho ví dụ tính hiệu suất CPU so với đơn chương trình.

**Bài làm tự luận.**

A cần CPU 2, chờ I/O 6, rồi cần CPU 2. B cần CPU 6. Nếu chạy hết A rồi chạy B, CPU bận 10/16 = **62,5%**. Nếu cho B chạy 2–8 trong lúc A chờ, CPU chạy A 0–2, B 2–8, A 8–10, bận 10/10 = **100%** trong ví dụ, bỏ qua chi phí chuyển đổi.

Tổng CPU hữu ích không đổi: A cần 4 và B cần 6. Khác biệt nằm ở việc khoảng chờ I/O 6 đơn vị được tận dụng để chạy B. Bởi vậy thời gian xong cả hai giảm từ 16 xuống 10 đơn vị trong ví dụ.

**Diễn giải biểu đồ.** Đơn chương trình: 0–2 A, 2–8 CPU rỗi, 8–10 A, 10–16 B. Đa chương trình: 0–2 A, 2–8 B, 8–10 A. Tổng việc CPU làm vẫn bằng 10; tử số giữ nguyên, còn mẫu số giảm vì chồng được công việc của B với thời gian A chờ I/O.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 27–29](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=27)

- **Trang 27**
  - Hệ thống chứa đồng thời nhiều chương trình trong bộ nhớ
  - Khi một chương trình phải dừng lại để thực hiện vào ra, HDH sẽ chuyển CPU sang thực hiện một chương trình khác
  - =&gt; Giảm thời gian chạy không tải của CPU
- **Trang 28**
  - Thời gian chờ đợi của CPU trong chế độ đa chương trình giảm đáng kể so với trong trường hợp đơn chương trình
  - HDH phức tạp hơn rất nhiều so với HDH đơn chương trình
  - Đòi hỏi hỗ trợ từ phần cứng, đặc biệt khả năng vào/ra bằng ngắt và cơ chế DMA
- **Trang 29**
  - Đa chương trình (Hạn chế)
  - Mặc dù đa chương trình cho phép sử dụng hiệu quả CPU và các tài nguyên khác của hệ thống song kỹ thuật này không cho người dùng tương tác với hệ thống.
  - Các máy tính thế hệ sau cho phép máy tính và người dùng làm việc trực tiếp thông quan màn hình và bàn phím.

</details>

#### 2.6 · Phân lớp so với nguyên khối và vi nhân

**Yêu cầu của đề.** Trình bày phân lớp và so sánh ưu, nhược điểm với nguyên khối và vi nhân.

**Bài làm tự luận.**

Tầng trên xây trên dịch vụ tầng dưới nên dễ xác định trách nhiệm và thay đổi có kiểm soát. Khó xác định ranh giới và có thêm chi phí qua tầng. Nguyên khối ưu tiên lời gọi trực tiếp, nhưng ít cách ly lỗi nội bộ. Vi nhân định ranh giới theo đặc quyền và không gian tiến trình, tăng cách ly nhưng thêm IPC. Tổ chức phân lớp có thể kết hợp với một trong hai kiến trúc nhân.

Chẳng hạn trong phân lớp, lớp file gọi dịch vụ lưu trữ ở tầng dưới. Nếu lớp dưới thay đổi triển khai nhưng giữ giao diện, lớp trên dễ được giữ lại. Vi nhân có thể đặt dịch vụ file ở tiến trình riêng, nên ưu điểm của nó còn nằm ở khả năng cách ly lỗi.

**Kết luận.** Phân lớp có lợi khi cần kiểm tra giao diện và bảo trì từng tầng. Nguyên khối thường thuận lợi cho giao tiếp nhanh trong nhân. Vi nhân thuận lợi khi cần tách dịch vụ và cô lập sự cố. So sánh cần xét cả giá phải trả là đường gọi dài, phụ thuộc nội bộ hoặc IPC tương ứng.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 43, 45–46](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=43)

- **Trang 43**
  - Cấu trúc nguyên khối
  - Toàn bộ chương trình và dữ liệu của HĐH có chung 1 không gian nhớ. Do vậy, có thể coi là một khối duy nhất.
  - HĐH trở thành một tập hợp các thủ tục hay các chương trình con
- **Trang 45**
  - Các thành phần được chia thành các lớp nằm chồng lên nhau
  - Mỗi lớp chỉ có thể liên lạc với lớp nằm kề bên trên và kề bên dưới
  - Mỗi lớp chỉ có thể sử dụng dịch vụ do lớp nằm ngay bên dưới cung cấp
- **Trang 46**
  - Cấu trúc vi nhân (micro kernel)
  - Nhân có kích thước nhỏ, chỉ chứa các chức năng quan trọng nhất
  - Các chức năng còn lại được đặt vào các modul riêng: chạy trong chế độ đặc quyền hoặc người dùng. Khi có yêu cầu từ ứng dụng, nhân sẽ chuyển cho module tương ứng để xử lý và nhận lại kết quả, nhân chủ yếu đóng vai trò trung gian liên lạc.

</details>

### Chương 2

#### 2.7 · Năm trạng thái tiến trình

**Yêu cầu của đề.** Nêu năm trạng thái, vẽ sơ đồ và giải thích các chuyển trạng thái.

**Bài làm tự luận.**

```text
Mới ──► Sẵn sàng ──► Đang chạy ──► Kết thúc
         ▲           │      │
         ├───────────┘      │
         │                  ▼
         └──────────────── Chờ
```

Mới → Sẵn sàng khi được tiếp nhận. Sẵn sàng → Chạy khi được cấp CPU. Chạy → Sẵn sàng khi hết lượng tử hoặc bị thu hồi CPU. Chạy → Chờ khi đợi I/O hoặc sự kiện. Chờ → Sẵn sàng khi sự kiện xảy ra. Chạy → Kết thúc khi thoát hoặc bị chấm dứt.

Sẵn sàng và chờ đều chưa chạy, nhưng tiến trình sẵn sàng chỉ đợi CPU còn tiến trình chờ phải đợi sự kiện. Khi I/O xong, tiến trình trở về sẵn sàng để được bộ điều độ chọn, thay vì được cấp CPU ngay một cách bắt buộc.

**Ví dụ đi đủ năm trạng thái.** Tiến trình vừa tạo ở Mới, được nhận thì Sẵn sàng, được cấp CPU thì Đang chạy. Khi gọi đọc đĩa và chưa có dữ liệu, nó chuyển Chờ. Khi đĩa báo xong, nó trở lại Sẵn sàng. Được cấp CPU lần nữa, nó chạy đến hết rồi Kết thúc.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 5–6

- **Trang 5**
  - Phân biệt theo 2 trạng thái: chạy và không chạy
  - =&gt; Không phản ánh đầy đủ thông tin về trạng thái tiến trình
  - =&gt; Mô hình 5 trạng thái: mới khởi tạo, sẵn sàng, chạy, chờ đợi, kết thúc
  - Mới khởi tạo: tiến trình đang được tạo ra CPU
  - Sẵn sàng: tiến trình chờ được cấp           Mới khởi Sẵn sàng Chạy thúc CPU để thực hiện lệnh của mình Ngắt
  - Chạy: lệnh của tiến trình được CPU vào/ra Vào/ra hoặc chờ sự kiện thực hiện đợi
  - Chờ đợi: tiến trình chờ đợi một sự kiện gì đó xảy ra (blocked)
- **Trang 6**
  - Khởi tạo -&gt; sẵn sàng: tiến trình khởi tạo xong và đã được tải vào bộ nhớ, chỉ chờ được cấp Cpu để chạy.
  - Sẵn sàng -&gt; chạy: do kết quả điều độ CPU CPU của hđh, tiến trình được HDH Mới
  - Chạy -&gt; sẵn sàng: HĐH cấp phát CPU vào/ra Chờ cho tiến trình khác, do kết quả điều độ/do ngắt xảy ra, tiến trình hiện thời chuyển sang trạng thái sẵn sàng và chờ Sơ đồ chuyển đổi trạng thái của tiến trình được cấp CPU để chạy tiếp.
  - Chạy -&gt; chờ đợi: Khi tiến trình đó chỉ chạy khi có 1 sự kiện nào đó xảy ra, chuyển sang tt chờ được phân phối Cpu để chạy tiếp.
  - Chạy -&gt; end: khi TT đã thực hiện xong.

</details>

#### 2.8 · Điều độ tiến trình và luồng

**Yêu cầu của đề.** Định nghĩa điều độ tiến trình, phân biệt với điều độ luồng, trình bày có và không có phân phối lại.

**Bài làm tự luận.**

Điều độ chọn thực thể sẵn sàng để chạy. Hệ thống đa luồng thường lập lịch luồng mức nhân. Thư viện có thể điều độ luồng người dùng trong phạm vi tiến trình, tùy mô hình ánh xạ. Điều độ có phân phối lại cho phép thu hồi CPU khi hết lượng tử hoặc có thực thể phù hợp hơn. Không phân phối lại để thực thể chạy đến khi xong, bị chặn hoặc tự nhường.

Ví dụ, FCFS là không phân phối lại. Round Robin dùng ngắt đồng hồ để thu hồi CPU khi hết lượng tử. Khi một tiến trình có nhiều luồng nhân, các luồng có thể được chọn riêng và chạy trên các lõi khác nhau.

**Điểm phân biệt.** Với hai luồng của cùng một tiến trình, có thể có một luồng chờ I/O và một luồng sẵn sàng. Bộ điều độ luồng có thể chọn luồng sẵn sàng đó mà vẫn dùng cùng không gian địa chỉ. Điều độ không phân phối lại vẫn có thể đổi thực thể khi nó tự nhường hoặc bị chặn.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 29–33

- **Trang 29**
  - Trong hệ thống cho phép đa chương trình, nhiều tiến trình có thể tồn tại và thực hiện cùng lúc.
  - Kỹ thuật đa chương trình có nhiều ưu điểm do cho cho phép sử dụng CPU hiệu quả, đáp ứng nhu cầu tính toán của người dùng
  - Tuy nhiên, đặt ra nhiều vấn đề phức tạp hơn đối với HĐH
- **Trang 30**
  - Điều độ (scheduling) hay lập lịch là quyết định tiến trình nào được sử dụng tài nguyên phần cứng khi nào, trong thời gian bao lâu
  - Tập trung vào vấn đề điều độ đối với CPU
  - =&gt; Quyết định thứ tự và thời gian sử dụng CPU
- **Trang 31**
  - Thực hiện khi mới tạo ra tiến trình
  - HDH quyết định tiến trình có được thêm vào danh sách đang hoạt động?
  - Nếu được chấp nhận, hệ thống sẽ có thêm tiến trình mới. Ngược lại, chờ tới thời điểm khác để tạo và thực hiện
- **Trang 32**
  - HDH có thể sử dụng cơ chế ngắt để thu hồi CPU của một tiến trình đang trong trạng thái chạy
  - Tiến trình phải chuyển sang trạng thái chờ đợi do thực hiện I/O
  - =&gt; Điều độ hợp tác: chỉ thực hiện được khi tiến trình hợp tác và nhường CPU
- **Trang 33**
  - So với điều độ không phân phối lại, điều độ có phân phối lại có nhiều ưu điểm hơn.
  - HDH chủ động hơn, không phụ thuộc vào hoạt động của tiến trình
  - Đảm bảo chia sẻ thời gian thực sự

</details>

#### 2.9 · Triết gia ăn cơm dùng semaphore, tránh bế tắc

**Yêu cầu của đề.** Dùng semaphore trình bày một giải pháp tránh bế tắc cho triết gia.

**Bài làm tự luận.**

Mỗi đũa có semaphore nhị phân 1. Thêm semaphore `room = N−1`. Mỗi người `wait(room); wait(left); wait(right); ăn; signal(right); signal(left); signal(room)`. Với N người và N đũa, tối đa N−1 người tranh đũa nên không thể có vòng chờ đủ N người. Công bằng còn phụ thuộc thứ tự đánh thức và điều độ.

Với 5 triết gia, room = 4 bảo đảm luôn có ít nhất một người chưa cầm đũa. Trong tình huống mỗi người được phép đều đang giữ đũa trái, có ít nhất một người trong nhóm lấy được đũa phải. Người đó ăn, trả đũa rồi cho người khác tiếp tục.

**Thứ tự thao tác.** Phải lấy quyền vào bàn trước khi lấy bất kỳ đũa nào. Trả cả hai đũa trước khi trả quyền vào bàn. Nếu để người đứng ngoài bàn giữ một đũa thì giới hạn N−1 không còn bảo đảm phá vòng chờ như đã lập luận.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 97–98

- **Trang 97**
  - Đặt hai thao tác lấy đũa của mỗi triết gia vào đoạn nguy hiểm để đảm bảo triết gia lấy được hai đũa cùng một lúc
  - Quy ước bất đối xứng về thứ tự lấy đũa: ví dụ người có số thứ tự chẵn lấy đũa trái trước đũa phải, người có số thứ tự lẻ lấy đũa phải trước đũa trái
  - Sử dụng thêm một cờ hiệu table có giá trị khởi tạo bằng 4
  - Triết gia phải gọi thao tác wait(table) trước khi ngồi vào bàn và lấy đũa

</details>

#### 2.10 · Chuyển ngữ cảnh

**Yêu cầu của đề.** Trình bày thao tác và quá trình chuyển đổi giữa các tiến trình.

**Bài làm tự luận.**

Khi có ngắt, lời gọi hệ thống, chờ I/O hoặc thu hồi CPU, nhân lưu PC, SP, thanh ghi và trạng thái của tiến trình hiện tại, cập nhật PCB và hàng đợi. Bộ điều độ chọn tiến trình mới. Nhân chuyển không gian địa chỉ khi cần, khôi phục ngữ cảnh rồi tiếp tục chạy. Thời gian này là chi phí điều độ.

Ví dụ khi A hết lượng tử, nhân lưu thanh ghi và PC của A, đưa A về hàng sẵn sàng rồi lấy ngữ cảnh B. Khi A được chọn lại, nó tiếp tục từ vị trí đã lưu. Nếu B thuộc không gian địa chỉ khác, nhân còn phải đổi ánh xạ tương ứng.

**Hai trường hợp.** Nếu ngắt kết thúc và quay về A, chỉ cần bảo toàn phần ngữ cảnh có thể bị trình xử lý ngắt thay đổi. Nếu chuyển từ A sang B, phải đổi trạng thái A, cập nhật PCB và hàng đợi, chọn B, khôi phục thanh ghi/trạng thái CPU và đổi thông tin bộ nhớ nếu cần.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 12–14

- **Trang 12**
  - Trong quá trình thực hiện, CPU có thể được chuyển tử tiến trình hiện thời sang thực hiện tiến trình khác.
  - Thông tin về tiến trình hiện thời (chứa trong PCB) được gọi là ngữ cảnh (context) của tiến trình. Việc chuyển giữa tiến trình còn được gọi là chuyển đổi ngữ cảnh
  - Có ngắt: ngắt do đồng hồ/ngắt vào/ra
- **Trang 13**
  - Ngữ cảnh gồm thông tin có thể bị hàm xử lý ngắt thay đổi
  - =&gt; nội dung thanh ghi, trạng thái CPU
- **Trang 14**
  - TH phức tạp: Sau khi thực hiện ngắt, hệ thống thực hiện tiến trình khác
  - Thay đổi trạng thái tiến trình
  - Cập nhật thông tin thống kê trong PCB

</details>

#### 2.11 · Luồng mức người dùng và nhân

**Yêu cầu của đề.** Trình bày luồng mức nhân và mức người dùng, phân tích ưu và nhược điểm của từng loại.

**Bài làm tự luận.**

Luồng người dùng do thư viện tạo và điều độ, thường rẻ để chuyển và dễ tùy biến. Trong mô hình nhiều-một, một lời gọi chặn có thể chặn toàn bộ tiến trình và các luồng không chạy song song trên nhiều lõi. Luồng nhân do HĐH lập lịch, có thể chạy song song và một luồng chặn không nhất thiết chặn luồng khác, nhưng quản lý và chuyển đổi tốn tài nguyên hơn.

Ví dụ, khi một luồng đọc đĩa bị chặn, mô hình nhiều-một có thể khiến các luồng khác trong cùng tiến trình không chạy được. Nếu chúng ánh xạ vào các luồng nhân riêng, nhân vẫn có thể chọn luồng sẵn sàng khác.

**Ưu, nhược theo từng loại.** Luồng người dùng có thể điều độ nhanh mà ít vào nhân, nhưng thư viện phải xử lý việc chặn và lựa chọn luồng. Luồng nhân có thể dùng nhiều lõi và được điều độ độc lập, nhưng mỗi luồng cần tài nguyên nhân và việc quản lý thường có thêm chi phí.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 23–27

- **Trang 23**
  - Do trình ứng dụng tự tạo ra và quản lý
  - HĐH không biết về sự tồn tại của những dòng như vậy
  - Sử dụng thư viện do ngôn ngữ lập trình cung cấp
- **Trang 24**
  - Việc chuyển đổi luồng không đòi hỏi chuyển sang chế độ nhân =&gt; tiết kiệm thời gian
  - Trình ứng dụng có thể điều độ theo đặc điểm riêng của mình, không phụ thuộc vào cách điều độ của HDH
  - Có thể sử dụng trên cả những HDH không hỗ trợ đa luồng
- **Trang 25**
  - Khi một luồng gọi lời gọi hệ thống và bị phong tỏa thì toàn bộ tiến trình bị phong tỏa
  - =&gt; không cho phép tận dụng ưu điểm về tính đáp ứng của mô hình đa luồng
  - Không cho phép tận dụng kiến trúc nhiều CPU do HĐH phân phối CPU cho cả tiến trình chứ không phải từng dòng cụ thể
- **Trang 26**
  - Luồng mức nhân được HĐH tạo ra và quản lý
  - HĐH cung cấp giao diện lập trình: gồm các lời gọi hệ thống mà trình ứng dụng có thể yêu cầu tạo/ xóa luồng và thay đổi tham số liên quan quản lý dòng
  - Tăng tính đáp ứng và khả năng thực hiện đồng thời của các luồng trong cùng tiến trình
- **Trang 27**
  - Có thể sử dụng dòng mức người dùng và dòng mức nhân
  - Luồng mức người dùng được tạo ra trong chế độ người dùng nhờ thư viện cuả trình ứng dụng
  - Luồng mức người dùng được ánh xạ lên số lượng tương ứng hoặc ít hơn các luồng mức nhân

</details>

#### 2.12 · Test-and-Set

**Yêu cầu của đề.** Dùng Test_and_Set giải quyết đoạn nguy hiểm và phân tích ưu, nhược điểm.

**Bài làm tự luận.**

Lệnh nguyên tử trả giá trị cũ rồi đặt khóa thành true. Khởi tạo khóa false, lặp `while TestAndSet(lock) {}`, vào đoạn nguy hiểm khi nhận false, rồi nhả khóa bằng thao tác ghi false với ngữ nghĩa release. Đơn giản và dùng được trên đa lõi với bảo đảm thứ tự bộ nhớ phù hợp. Nhược điểm là chờ bận, tranh chấp bộ nhớ và có thể đói vì không có thứ tự FIFO.

Hai tiến trình gọi đồng thời chỉ có một bên đọc được giá trị cũ false vì thao tác là nguyên tử. Bên kia tiếp tục thử. Khi khóa được nhả, một tiến trình đến sau vẫn có thể giành khóa trước người đã chờ lâu, nên giải pháp không bảo đảm chờ hữu hạn.

**Ví dụ tranh khóa.** Khóa ban đầu false. A đọc giá trị cũ false và đổi khóa thành true trong một lệnh. B đến sau đọc true nên quay chờ. Khi A nhả khóa, B và những người khác lại có thể tranh. Tính nguyên tử bảo đảm loại trừ; thứ tự giành khóa không bảo đảm giới hạn chờ.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 59–62

- **Trang 59**
  - Phần cứng được thiết kế có một số lệnh máy đặc biệt
  - 2 thao tác kiểm tra và thay đổi giá trị cho một biến, hoặc các thao tác so sánh và hoán đổi giá trị hai biến, được thực hiện trong cùng một lệnh máy
  - =&gt; Đảm bảo được thực hiện cùng nhau mà không bị xen vào giữa – thao tác nguyên tử (atomic)
- **Trang 60**
  - Logic của lệnh Test_and_Set: Bool Test_and_Set(bool & val)
- **Trang 62**
  - Việc sử dụng tương đối đơn giản và trực quan
  - Có thể dùng để đồng bộ nhiều tiến trình
  - Có thể sử dụng cho trường hợp đa xử lý với nhiều CPU nhưng có bộ nhớ chung

</details>

### Chương 3

#### 2.13 · Tăng tốc tra bảng trang và bảng nhiều mức

**Yêu cầu của đề.** Trình bày tăng tốc truy cập bảng trang và bảng trang nhiều mức.

**Bài làm tự luận.**

TLB giữ ánh xạ trang → khung đã dùng. Hit thì lấy khung ngay, miss thì đi qua bảng trang rồi điền TLB nếu ánh xạ hợp lệ. TLB miss không đồng nghĩa lỗi trang. Bảng nhiều mức chia số trang thành các chỉ số; chỉ cấp bảng con cho vùng địa chỉ đã dùng. Tiết kiệm bộ nhớ với không gian thưa, nhưng tăng số lần đọc bảng khi TLB miss.

Ví dụ với hai mức, chỉ số mức một chọn bảng con và chỉ số mức hai chọn mục trang. Nếu cả một vùng địa chỉ chưa dùng thì không cần cấp bảng con của vùng đó. TLB hit bỏ qua các lượt tra mức một và mức hai.

**Giữ bảng trang và tăng tốc.** Thanh ghi PTBR trỏ tới bảng trang trong RAM. Nếu mỗi tham chiếu phải đọc cả mục bảng và dữ liệu, chi phí tăng. TLB là bộ nhớ tra nhanh cho ánh xạ thường gặp. Khi hit, lấy khung trực tiếp; khi miss, tra bảng nhiều mức rồi nạp TLB nếu mục hợp lệ.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 39–41](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=39)

- **Trang 39**
  - Mỗi thao tác truy cập bộ nhớ đều đòi hỏi truy cập bảng phân trang
  - =&gt; tổ chức bảng phân trang sao cho tốc độ truy cập là cao nhất
  - Tốc độ truy cập rất cao
- **Trang 40**
  - Không gian địa chỉ logic lớn (232 -&gt; 264) =&gt; kích thước bảng trang tăng
  - =&gt; cần chia bảng trang thành những phần nhỏ hơn
  - Tổ chức bảng trang nhiều mức: Khoản mục của bảng mức trên chỉ tới bảng trang khác
- **Trang 41**
  - Ví dụ bảng 2 mức: địa chỉ 32 bit chia thành 3 phần
  - P1: 10 bit cho phép định vị khoản mục trong bảng mức trên =&gt; tìm được bảng mức dưới tương ứng
  - P2: định vị khoản mục trong bảng mức dưới (chứa địa chỉ khung tương ứng)

</details>

#### 2.14 · Vì sao và cách đổi trang

**Yêu cầu của đề.** Trình bày lý do phải đổi trang và các bước đổi trang.

**Bài làm tự luận.**

Khi có lỗi trang hợp lệ nhưng hết khung trống, chọn trang nạn nhân theo thuật toán. Nếu trang bẩn, ghi về nơi lưu thích hợp. Đánh dấu nó không hiện diện và làm mất hiệu lực mục TLB tương ứng, nạp trang cần vào khung, cập nhật bảng trang/TLB theo cơ chế, rồi khởi động lại lệnh gây lỗi.

Thứ tự cần nêu khi làm bài là kiểm tra địa chỉ, chọn khung, ghi trang cũ nếu bẩn, nạp trang mới, sửa thông tin ánh xạ và chạy lại lệnh. Nếu có khung trống thì bỏ bước chọn nạn nhân. Truy cập ngoài vùng hợp lệ được xử lý như lỗi truy cập.

**Ví dụ đổi trang.** P cần trang 6, RAM hết chỗ và chọn khung đang giữ trang 2. Nếu trang 2 đã sửa, phải ghi lại trước khi ghi đè khung. Sau khi nạp trang 6, đánh dấu trang 2 vắng, trang 6 hiện diện với số khung vừa dùng, rồi tiếp tục lệnh gây lỗi.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 52–54](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=52)

- **Trang 52**
  - Bộ nhớ ảo &gt; bộ nhớ thực và chế độ đa chương trình -&gt; có lúc không còn khung nào trống để nạp trang mới
  - Trao đổi tiến trình ra đĩa và chờ thời điểm thuận lợi hơn
- **Trang 53**
  - Nếu không còn khung nào trống, HDH chọn 1 khung đã cấp phát nhưng hiện không dùng tới và giải phóng nó
  - B1: Xác định trang trên đia cần nạp vào MEM
  - B2: Nếu có khung trống trên MEM thì chuyển sang B4
- **Trang 54**
  - Việc ghi trang bị đổi ra đĩa làm tăng đáng kể thời gian nạp trang
  - =&gt; nhận biết các trang không thay đổi từ lúc nạp và không ghi ngược ra đĩa
  - Sử dụng thêm bit sửa đổi M trong khoản mục trang để đánh dấu trang đã bị sửa đổi (1) hay chưa (0)

</details>

#### 2.15 · OPT và FIFO

**Yêu cầu của đề.** Trình bày OPT và FIFO.

**Bài làm tự luận.**

OPT loại trang có lần dùng tiếp theo xa nhất trong tương lai, ưu tiên trang không còn dùng. Đây là mốc tối ưu để đối chiếu vì hệ thống thực không biết tương lai. FIFO loại trang đã vào bộ nhớ sớm nhất, dễ cài nhưng có thể loại trang vẫn dùng nhiều và gặp nghịch lý Belady.

Ví dụ có hai khung đang giữ A và B, A vào trước, trong chuỗi sắp tới A được dùng ngay còn B được dùng muộn. FIFO loại A theo thứ tự nạp. OPT loại B vì dùng lại xa hơn, nên tránh được lỗi ngay ở truy cập tiếp theo.

**Ví dụ phân biệt.** Hai khung giữ A và B, A vào trước. Sắp đến lượt A rồi mới đến B. FIFO loại A vì vào sớm, còn OPT loại B vì được dùng muộn hơn. OPT vì thế là chuẩn so sánh số lỗi trang, trong khi FIFO chỉ cần giữ hàng đợi thứ tự nạp.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 55–56](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=55)

- **Trang 55**
  - Chọn trang sẽ không được dùng tới trong khoảng thời gian lâu nhất để đổi
  - Cho phép giảm tối thiểu sự kiện thiếu trang và do đó là tối ưu theo tiêu chuẩn này
  - HDH không đoán trước được nhu cầu sử dụng các trang trong tương lai
  - =&gt; không áp dụng trong thực tế mà chỉ để so sánh với các chiến lược khác
- **Trang 56**
  - Trang nào được nạp vào trước thì bị đổi ra trước
  - Trang bị trao đổi là trang nằm lâu nhất trong bộ nhớ

</details>

#### 2.16 · Số khung được cấp và phạm vi cấp phát

**Yêu cầu của đề.** Trình bày cách xác định số khung tối đa cho từng tiến trình và phạm vi cấp phát.

**Bài làm tự luận.**

Theo slide, có hai cách xác định số khung tối đa. **Cấp số lượng cố định** xác định lúc tạo tiến trình và giữ nguyên, có thể chia bằng nhau, theo tỷ lệ kích thước hoặc theo mức ưu tiên. **Cấp số lượng thay đổi** điều chỉnh trong khi tiến trình thực hiện dựa trên việc sử dụng bộ nhớ. Cần bảo đảm số khung tối thiểu để tránh thiếu trang thường xuyên. Khi đã đủ cho tập trang đang dùng, tăng thêm khung có thể ít cải thiện tần suất thiếu trang.

**Cấp phát toàn thể** có thể đổi vào khung không khóa của tiến trình khác; **cục bộ** chỉ chọn khung đang cấp cho chính tiến trình. Slide ghép cấp cố định với phạm vi cục bộ và cấp thay đổi với phạm vi toàn thể.

**Ví dụ chia khung.** Với 60 khung cho ba tiến trình, cấp bằng nhau được 20 mỗi tiến trình. Nếu kích thước theo tỷ lệ 1:2:3 thì có thể cấp 10, 20, 30, với điều kiện đạt mức tối thiểu. Ở phương án thay đổi, khi tiến trình liên tục thiếu trang, hệ thống có thể cấp thêm nếu còn khung hợp lệ.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 68–71](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=68)

- **Trang 68**
  - HDH cấp phát bao nhiêu khung cho mỗi tiến trình?
  - Khi số lượng khung tối đa cấp cho tiến trình giảm tới mức nào đó, lỗi thiếu trang diễn ra thường xuyên
  - Khi số lượng khung cấp cho tiến trình tăng tới mức nào đó thì việc tăng thêm khung cho tiến trình không làm giảm đáng kể tần suất thiếu trang nữa
- **Trang 69**
  - Cấp cho tiến trình một số lượng cố định khung để chứa các trang nhớ
  - Số lượng được xác định vào thời điểm tạo mới tiến trình và không thay đổi trong quá trình tiến trình tồn tại
  - Các tiến trình được cấp số khung tối đa bằng nhau
- **Trang 70**
  - Số lượng khung tối đa cấp cho mỗi tiến trình có thể thay đổi trong quá trình thực hiện
  - Việc thay đổi phụ thuộc vào tình hình thực hiện của tiến trình
  - Cho phép sử dụng bộ nhớ hiệu quả hơn phương pháp cố định
- **Trang 71**
  - Cho phép tiến trình đổi trang mới vào bất cứ khung nào (không bị khóa), kể cả khung đã được cấp phát cho tiến trình khác
  - Trang chỉ được đổi vào khung đang được cấp cho chính tiến trình đó
  - Số lượng khung cố định tương ứng với phạm vi cấp phát cục bộ

</details>

#### 2.17 · Phân trang kết hợp phân đoạn

**Yêu cầu của đề.** Vẽ sơ đồ và giải thích ánh xạ khi kết hợp phân trang với phân đoạn.

**Bài làm tự luận.**

Địa chỉ logic `(s,p,d)`: số đoạn s chọn mục bảng đoạn chứa địa chỉ bảng trang và giới hạn/quyền. Kiểm tra vị trí trong đoạn, dùng p tra trang trong bảng riêng của đoạn rồi lấy khung f. Địa chỉ vật lý = `f × kích thước trang + d`. Sơ đồ: `s → bảng đoạn → bảng trang của đoạn; p → khung f; (f,d) → RAM`.

Ví dụ trang 1.024 byte, bảng của đoạn 2 ánh xạ trang 3 vào khung 7, độ lệch 100. Nếu đoạn cho phép vị trí đó, địa chỉ vật lý là 7 × 1.024 + 100 = 7.268.

**Sơ đồ ánh xạ.**

```text
Địa chỉ logic (s, p, d)
         s ──► bảng đoạn ──► địa chỉ bảng trang của đoạn s
         p ────────────────► mục p của bảng trang ──► số khung f
         d ───────────────────────────────────────► độ lệch trong khung
                                                           │
                              Địa chỉ vật lý = f × kích thước trang + d
```

Trước khi tra trang, kiểm tra đoạn và quyền, rồi kiểm tra vị trí `p × kích thước trang + d` nằm trong giới hạn đoạn. Nếu mục trang hợp lệ nhưng vắng trong RAM thì phát sinh lỗi trang.

**Ví dụ kiểm tra giới hạn.** Đoạn dài 3.500 byte và trang dài 1.024 byte. Trang logic 3 có thể tồn tại, nhưng chỉ độ lệch 0–427 trong trang cuối còn nằm trong đoạn. Vì vậy phải kiểm tra cả vị trí trong đoạn, kể cả khi mục bảng trang đã có số khung.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 46](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=46)

- **Trang 46**
  - Phân đoạn chương trình, mỗi đoạn sẽ tiến hành phân trang
  - Địa chỉ gồm: số thứ tự đoạn, số thự tự trang, độ dịch trong trang
  - Tiến trình có 1 bảng phân đoạn, mỗi đoạn có 1 bảng phân trang

</details>

#### 2.18 · Thrashing

**Yêu cầu của đề.** Trình bày tình trạng trì trệ (thrashing).

**Bài làm tự luận.**

Khi tập trang đang dùng vượt số khung được cấp, lỗi trang liên tục, hệ thống dành phần lớn thời gian chuyển trang và thông lượng giảm. Tăng số khung cho tiến trình bị thiếu hoặc giảm mức đa chương trình. Working set và tần suất lỗi trang giúp phát hiện tình trạng này.

Khi số khung quá ít, trang mới nạp có thể đẩy trang sắp dùng ra ngoài. CPU thường xuyên phải chờ đĩa, khiến mức dùng CPU giảm. Nếu tiếp tục đưa thêm tiến trình vào vì tưởng CPU đang rảnh, việc tranh khung có thể trầm trọng hơn.

**Dấu hiệu và cách xử lý.** Tần suất thiếu trang tăng cao và mức dùng CPU có thể giảm vì liên tục chờ đĩa. Có thể theo dõi tần suất thiếu trang với ngưỡng trên và dưới. Nếu vượt ngưỡng, cấp thêm khung hoặc tạm ngừng bớt tiến trình khi tổng nhu cầu vượt RAM.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 72–73](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=72)

- **Trang 72**
  - Là tình trạng đổi trang liên tục do không đủ bộ nhớ
  - Thời gian đổi trang của tiến trình lớn hơn thời gian thực hiện
  - Kích thước bộ nhớ hạn chế
  - Tiến trình đòi hỏi truy cập đồng thời nhiều trang nhớ
  - Hệ thống có mức độ đa chương trình cao
- **Trang 73**
  - Khi tiến trình rơi vào tình trạng trì trệ, tần suất thiếu trang tăng đáng kể
  - =&gt; sử dụng để phát hiện và giải quyết vấn đề trì trệ
  - Theo dõi và ghi lại tần suất thiếu trang
  - Có thể đặt ra giới hạn trên và giới hạn dưới cho tần suất thiếu trang của tiến trình
  - Cấp thêm cho tiến trình khung mới
  - Nếu không thể tìm khung để cấp thêm, tiến trình sẽ bị treo hoặc bị kết thúc
  - Tần suất thiếu trang thấp hơn giới hạn dưới: thu hồi một số khung của tiến trình

</details>

#### 2.19 · Đệm trang

**Yêu cầu của đề.** Trình bày kỹ thuật đệm trang và các ưu điểm.

**Bài làm tự luận.**

Duy trì một nhóm khung sẵn dùng và thường có danh sách trang sạch/trang bẩn. Có thể ghi trang bẩn theo lô. Trang vừa bị loại có thể giữ nội dung cho tới khi khung được dùng lại, giúp khôi phục nhanh nếu được cần lại. Nhờ đó giảm thời gian xử lý lỗi trang và số lần I/O trong trường hợp thích hợp.

Ví dụ, một trang sạch vừa bị tách khỏi tiến trình vẫn còn trong khung đệm. Nếu được tham chiếu lại trước khi khung bị ghi đè, HĐH có thể gắn nó trở lại mà không cần đọc đĩa. Giữ sẵn khung sạch cũng giúp nạp trang mới ít phải chờ ghi trang cũ.

**Trình tự khi có lỗi trang.** Lấy khung từ nhóm khung sẵn sàng để nạp trang cần ngay. Trang cũ có thể được giữ tạm trong danh sách đệm; nếu bẩn thì chờ ghi theo lô. Nếu truy cập lại trang cũ trước khi khung bị dùng lại, có thể gắn lại khung và tránh một lần đọc đĩa.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 66–67](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=66)

- **Trang 66**
  - HDH dành ra một số khung trống được kết nối thành danh sách liên kết gọi là các trang đệm
  - Trang bị đổi như bình thường nhưng nội dung trang này không bị xóa ngay khỏi bộ nhớ
  - Khung chứa trang được đánh dấu là khung trống và thêm vào cuối danh sách trang đệm
  - Trang mới sẽ được nạp vào khung đứng đầu trong danh sách trang đệm
  - Tới thời điểm thích hợp, hệ thống sẽ ghi nội dung các trang trong danh sách đệm ra đĩa
- **Trang 67**
  - Nếu trang bị đổi có nội dung cần ghi ra đĩa, HDH vẫn có thể nạp trang mới vào ngay
  - Việc ghi ra đĩa sẽ được lùi lại tới một thời điểm sau
  - Thao tác ghi ra đĩa có thể thực hiện đồng thời với nhiều trang nằm trong danh sách được đánh dấu trống.
  - Nếu có yêu cầu truy cập trong thời gian này, trang sẽ được lấy ra từ danh sách đệm và sử dụng ngay mà không cần nạp lại từ đĩa
  - =&gt; Vùng đệm đóng vai trò giống như bộ nhớ cache

</details>

### Chương 4

#### 2.20 · Tổ chức bên trong thư mục

**Yêu cầu của đề.** Trình bày các cấu trúc dữ liệu tổ chức bên trong thư mục.

**Bài làm tự luận.**

Danh sách khoản mục dễ cài nhưng duyệt tên chậm. Cây tìm kiếm tổ chức theo khóa tên, tra cứu nhanh nếu cân bằng. Bảng băm chọn vị trí theo tên, cần xử lý va chạm và kích thước. Ví dụ DOS FAT dùng khoản mục 32 byte. Ext2 dùng khoản mục độ dài thay đổi chứa tên và số inode.

Cần phân biệt cấu trúc dùng để tìm mục **bên trong một thư mục** với cách bố trí **toàn bộ cây thư mục**. Một thư mục trong hệ thống dạng cây vẫn có thể dùng danh sách, chỉ mục cây hoặc bảng băm để quản lý tên.

**Ví dụ với cùng một tên.** Tìm báo_cáo trong danh sách phải so lần lượt. Cây tìm kiếm chọn nhánh theo thứ tự tên. Bảng băm tính vị trí từ tên rồi chỉ so với mục hoặc nhóm va chạm. Ba cách này mô tả tra cứu bên trong một thư mục.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 31–34](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=31)

- **Trang 31**
  - Tổ chức thư mục dưới dạng danh sách các khoản mục
  - Tìm kiếm khoản mục được thực hiện bằng cách duyệt lần lượt danh sách
  - Duyệt cả thư mục để kiểm tra xem khoản mục với tên file như vậy đã có chưa
- **Trang 32**
  - Tăng tốc độ tìm kiếm nhờ CTDL có hỗ trợ sắp xếp
  - Hệ thống file NTFS của WinNT
  - Dùng hàm băm để tính vị trí của khoản mục trong thư mục theo tên file
- **Trang 33**
  - Mỗi đĩa logic có cây thư mục riêng, bắt đầu từ thư mục gốc ROOT
  - Thư mục gốc được đặt ở phần đầu của đĩa, ngay sau sector khởi động BOOT và bảng FAT
  - Thư mục gốc chứa files và các thư mục con
- **Trang 34**
  - Thư mục hệ thống file Ext2 của Linux có cách tổ chức đơn giản
  - Khoản mục chứa tên file và địa chỉ I-node
  - Thông tin còn lại về các thuộc tính file và vị trí các khối dữ liệu được lưu trên I-node chứ không phải thư mục

</details>

#### 2.21 · Mật khẩu và ACL

**Yêu cầu của đề.** Trình bày kiểm soát truy cập bằng mật khẩu và danh sách ACL.

**Bài làm tự luận.**

Mật khẩu theo tài nguyên yêu cầu trình mật khẩu khi truy cập, khó đổi và thu hồi riêng từng người khi dùng chung. ACL gắn đối tượng với các người dùng hoặc nhóm và quyền cụ thể. Sau xác thực, HĐH kiểm tra thao tác theo ACL. Ví dụ An đọc/ghi, Bình chỉ đọc.

Khi Bình yêu cầu ghi, hệ thống đã biết định danh của Bình và kiểm tra mục ACL tương ứng. Nếu ACL chỉ cấp quyền đọc thì thao tác ghi bị từ chối. Quyền của Bình có thể thu hồi riêng mà không cần đổi mật khẩu tài nguyên cho An.

**Ví dụ đối chiếu.** Hai người biết cùng mật khẩu file thường dùng chung bí mật, nên thu hồi một người có thể phải đổi mật khẩu. ACL lưu quyền theo định danh hoặc nhóm, nên có thể bỏ quyền ghi của riêng Bình mà vẫn giữ quyền đọc và quyền của An.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 75–76](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=75)

- **Trang 75**
  - Ngăn cản việc truy cập trái phép các thông tin lưu trữ trong file và thư mục
  - Đối với hệ thống nhỏ dành cho một người dùng vấn đề bảo mật tương đối đơn giản, có thể thực hiện bằng các biện pháp vật lý =&gt; Không cho người khác tiếp cận tới hệ thống,
  - Kiểm soát các thao tác truy cập tới file hoặc thư mục
  - Dùng mật khẩu =&gt; Người dùng phải nhớ nhiều mật khẩu =&gt; Mỗi khi thao tác với tài nguyên lại gõ mật khẩu
- **Trang 76**
  - Sử dụng danh sách quản lý truy cập ACL (Access Control List)
  - Mỗi file được gán danh sách đi kèm, chứa thông tin định danh người dùng và các quyền người đó được thực hiện với file
  - ACL thường được lưu trữ như thuộc tính của file/ thư mục
  - Thường được sử dụng cùng với cơ chế đăng nhập
  - Quyền đọc (r): người có quyền này được phép đọc nội dung file
  - Quyền ghi, thay đổi (w): được phép ghi vào file, tức là thay đổi nội dung file
  - Quyền xóa: được phép xóa file, quyền này tương đương với quyền thay đổi file

</details>

#### 2.22 · Thao tác file và mở file

**Yêu cầu của đề.** Nêu thao tác file và phân tích có bắt buộc phải có thao tác mở không.

**Bài làm tự luận.**

Tạo, xóa, mở, đóng, đọc, ghi, có thể đổi vị trí đọc/ghi. Mở tìm file, kiểm tra quyền và lập trạng thái để các thao tác sau dùng định danh. Hệ thống có thể thiết kế API nhận đường dẫn mỗi lần, tự tra và kiểm tra quyền. Mở riêng có lợi khi truy cập lặp vì tránh tra tên lại và giữ vị trí/quyền truy cập.

Ví dụ với tệp cần đọc nhiều lần, mở một lần sẽ trả định danh. Các lệnh đọc kế tiếp dùng định danh và vị trí hiện tại thay cho tra lại đường dẫn. Khi đọc xong, đóng để giải phóng định danh và trạng thái đi kèm.

**Lập luận.** Mở là cách tách tra tên và kiểm tra quyền ra khỏi thao tác đọc/ghi lặp lại. Nếu thiết kế API đọc theo đường dẫn, hệ thống vẫn có thể tra và kiểm tra ngầm mỗi lần. Với API dựa vào định danh file mở, chương trình dùng open để có định danh và close để thu hồi.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 13–14](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=13)

- **Trang 13**
  - Tạo file trống chưa có data; được dành 1 chỗ trong thư mục kèm theo một số thuộc tính như thời gian tạo file, tên file, người tạo file,...
  - Giải phóng không gian mà dữ liệu của file chiếm trên đĩa
  - Giải phóng chỗ của file trong thư mục
  - Việc giải phóng không gian có thể đơn thuần là đánh dấu không gian như không gian tự do.
  - Thực hiện trước khi ghi và đọc file
  - Đọc các thuộc tính của file trên đĩa vào bộ nhớ để tăng tốc độ cho thao tác đọc ghi tiếp theo.
- **Trang 14**
  - Xóa các thông tin về file ra khỏi bảng trong bộ nhớ để nhường chỗ cho các file sắp mở.
  - Rất nhiều hệ điều hành hạn chế số lượng file được mởcùng một lúc nên việc đóng các file đã truy cập xong là rất quan trọng.

</details>

#### 2.23 · Thư mục một mức và hai mức

**Yêu cầu của đề.** Trình bày thư mục một mức và hai mức.

**Bài làm tự luận.**

Một mức dùng một bảng tên toàn hệ thống, dễ làm nhưng tên xung đột và khó phân nhóm. Hai mức dùng thư mục chính trỏ tới UFD của từng người. Mỗi UFD có phạm vi tên riêng, giảm xung đột và tăng cô lập, song chia sẻ cần cơ chế bổ sung hoặc sao chép gây lãng phí.

Ví dụ, trong mô hình một mức chỉ một người có thể đặt tên report.txt. Trong mô hình hai mức, An và Bình có thể đặt tên đó trong hai UFD độc lập. Nếu họ cần sửa chung một bản, sao chép đơn thuần sẽ tạo hai bản cần đồng bộ.

**Minh họa.** Mô hình một mức: ROOT → a.txt, b.txt. Mô hình hai mức: thư mục chính → UFD của An → a.txt, và thư mục chính → UFD của Bình → a.txt. Hai bản a.txt ở hai UFD có thể độc lập dù cùng tên.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 22–23](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=22)

- **Trang 22**
  - Chỉ có 1 thư mục duy nhất và tất cả các file được giữ trong thư mục này
  - Khó chọn tên cho file
  - Tìm kiếm file khó Thư mục
- **Trang 23**
  - Phân cho mỗi người dùng 1 thư mục riêng (UFD: User File Directory), chứa các file của mình
  - Khi người dùng truy cập file, file sẽ được tìm kiếm trong thư mục ứng với tên người đó
  - =&gt; các người dùng khác nhau có thể đặt tên file trùng nhau
  - Các file mà nhiều người dùng truy cập tới =&gt; chép vào từng thư mục của từng người dùng =&gt; lãng phí

</details>

#### 2.24 · Cấp phát liên tiếp

**Yêu cầu của đề.** Trình bày cấp phát liên tiếp, ví dụ và ưu, nhược điểm.

**Bài làm tự luận.**

Lưu khối đầu b và số khối n. Ví dụ b = 40, n = 4, file chiếm 40–43. Khối logic i ánh xạ đến b + i với `0 ≤ i < n`. Truy cập tuần tự và trực tiếp nhanh, metadata gọn. Nhược là phân mảnh ngoài, khó tăng file và có thể cần biết trước kích thước.

Để tìm khối logic 2 của file trong ví dụ, tính 40 + 2 = 42. Nếu file cần thêm một khối nhưng khối 44 đã bận, hệ thống phải chuyển file sang dải đủ lớn hoặc áp dụng cách cấp phát khác.

**Khi phù hợp.** Cấp phát liên tiếp thuận tiện với file có kích thước biết trước và ít thay đổi, chẳng hạn ảnh đĩa chỉ đọc. Với dải 40–43, truy cập khối logic 3 đến thẳng 43. Nếu file phải tăng mà khối 44 bận, không thể nối tiếp dải tại chỗ.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 39–41](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=39)

- **Trang 39**
  - Mỗi file được cấp phát 1 khoảng không gian gồm các khối liên tiếp trên đĩa
  - Vị trí file trên đĩa được xác định bởi vị trí khối đầu tiên và độ dài (số khối) mà file đó chiếm
  - Khi có yêu cầu cấp phát, HDH sẽ chọn 1 vùng trống có số lượng khối đủ cấp cho file đó
- **Trang 41**
  - Ưu điểm:    1. Cấp phát các khối liên tiếp (tt)
  - Cho phép truy cập trực tiếp và tuần tự
  - Đơn giản, tốc độ cao do tiết kiệm thời gian di chuyển đầu từ khi đọc các khối của file

</details>

#### 2.25 · Quản lý chỗ trống

**Yêu cầu của đề.** Trình bày bảng bit, danh sách kết nối và danh sách vùng trống.

**Bài làm tự luận.**

Bảng bit dùng một bit mỗi khối, dễ tìm dải liên tục. Danh sách kết nối nối các khối trống, lấy đầu danh sách nhanh nhưng khó tìm dải liên tục. Danh sách vùng trống lưu cặp (khối đầu, độ dài), hiệu quả khi chỗ trống tập trung và có thể gộp vùng kề nhau. Ví dụ 10, 11, 12, 20 thành (10,3), (20,1).

Khi cấp ba khối liên tiếp, bảng bit tìm ba bit trống kề nhau, danh sách vùng trống tìm mục có độ dài ít nhất 3. Danh sách kết nối các khối rời phải duyệt thêm để biết các khối có nằm liên tiếp hay không.

**Ví dụ cấp phát.** Với các khối trống 10, 11, 12, 20, bảng bit ghi trạng thái trống ở bốn vị trí, danh sách nối 10 → 11 → 12 → 20, danh sách vùng ghi (10,3) và (20,1). Để cấp hai khối liên tiếp, cách vùng trống có thể lấy 10–11 rồi sửa mục thành (12,1).

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 59–62](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=59)

- **Trang 59**
  - Để có thể cấp phát khối nhớ trên đĩa cho file, HDH cần biết khối nào hiện đang trống. Các khối trống bao gồm những khối chưa được cấp phát lần nào hoặc cấp phát rồi nhưng đã được giải phóng.
  - Vector bit là mảng 1 chiều
  - Mỗi ô có kích thước 1 bit tương ứng với một khối trên đĩa
- **Trang 61**
  - Các khối trống được liên kết với nhau thành danh sách
  - Mỗi khối trống chứa con trỏ chỉ tới khối trống tiếp theo
  - Địa chỉ khối trống đầu tiên được lưu ở vị trí đặc biệt trên đĩa và được HDH giữ trong MEM khi cần làm việc với các file
- **Trang 62**
  - Các khối nằm liền nhau thường được cấp phát và giải phóng đồng thời
  - Lưu vị trí khối trống đầu tiên của vùng các khối trống liên tiếp và số lượng các khối trống nằm liền sau đó
  - Thông tin trên được lưu vào danh sách riêng

</details>

## Loại 3 điểm

### Chương 1

#### 3.1 · Khái niệm và hai chức năng HĐH

**Yêu cầu của đề.** Nêu khái niệm HĐH, phân tích hai chức năng cơ bản.

**Bài làm tự luận.**

HĐH là phần mềm hệ thống cung cấp môi trường thực thi và làm trung gian giữa chương trình, người dùng và phần cứng. **Quản lý tài nguyên** gồm ghi nhận trạng thái, phân phối CPU, RAM, đĩa và I/O, bảo vệ tài nguyên đã cấp và thu hồi khi hết dùng. Ví dụ, hệ thống cấp RAM và thời gian CPU khi mở trình duyệt. **Quản lý thực thi** gồm tạo tiến trình, nạp phần mã cần thiết, lập lịch, hỗ trợ đồng bộ/truyền thông và kết thúc. Ví dụ, khi tiến trình chờ đĩa, HĐH chuyển CPU sang tiến trình sẵn sàng.

Hai chức năng phối hợp trong cùng một thao tác. Chẳng hạn khi chạy trình duyệt, quản lý thực thi quyết định lúc tiến trình được chạy, trong khi quản lý tài nguyên bảo đảm nó được cấp CPU và RAM theo chính sách và không xâm phạm tài nguyên của chương trình khác.

**Kết luận.** Quản lý tài nguyên trả lời tiến trình có quyền dùng gì và được cấp bao nhiêu. Quản lý thực thi trả lời tiến trình được tạo, chạy, chờ và kết thúc như thế nào. Khi tiến trình chờ đĩa, quyết định chuyển CPU vừa liên quan cấp tài nguyên CPU, vừa thay đổi trạng thái thực thi.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 10–12](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=10)

- **Trang 10**
  - Được định nghĩa thông qua mục đích, vai trò, và chức năng trong hệ thống máy tính
  - Quản lý việc thực hiện các chương trình
- **Trang 11**
  - Đảm bảo cho tài nguyên hệ thống được sử dụng một cách có ích và hiệu quả
  - Các tài nguyên: bộ xử lý (CPU), bộ nhớ chính, bộ nhớ ngoài (các đĩa), các thiết bị vào ra
  - Yêu cầu tài nguyên được HDH thu nhận và đáp ứng bằng cách cấp cho chương trình các tài nguyên tương ứng
- **Trang 12**
  - Nhiệm vụ quan trọng nhất của máy tính là thực hiện các chương trình, 1 chương trình đang trong quá trình chạy gọi là tiến trình (process).
  - Chương trình cần được quản lý để thực hiện thuận lợi, tránh lỗi, đồng thời đảm bảo môi trường để việc xây dựng và thực hiện chương trình được thuận lợi.
  - Để chạy chương trình cần thực hiện một số thao tác nhất định =&gt;HĐH giúp việc chạy chương trình dễ dàng hơn, người dùng không cần phải thực hiện thao tác

</details>

#### 3.2 · Dịch vụ và khởi động

**Yêu cầu của đề.** Định nghĩa dịch vụ HĐH, trình bày các dịch vụ điển hình và giải thích quá trình khởi động.

**Bài làm tự luận.**

Dịch vụ là chức năng cung cấp cho người dùng và ứng dụng. Đủ tám dịch vụ theo slide:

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

**Ví dụ khởi động theo thứ tự.** Firmware bật đủ phần cứng cần dùng và tìm mục khởi động. Phần nạp khởi động đặt nhân vào RAM. Sau khi nhận quyền, nhân khởi tạo bộ nhớ, lịch, thiết bị và gắn hệ thống file; cuối cùng tiến trình hệ thống đầu tiên khởi chạy dịch vụ. Phân biệt bước này với dịch vụ tải một ứng dụng khi HĐH đã chạy.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 15–16, 18–20](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=15)

- **Trang 15**
  - Một trong những nhiệm vụ chủ yếu của HDH là tạo ra môi trường thuận lợi cho các chương trình khác thực hiện và giúp người sử dụng hệ thống dễ dàng.
  - Các dịch vụ có thể thay đổi theo từng HDH. Một số HDH có thể cung cấp nhiều dịch vụ khi hệ điều hành khác có thể cung cấp ít dịch vụ hơn.
  - Ví dụ như MS-DOS không cung cấp dịch vụ về bảo mật trong khi Windows NT lại rất chú trọng tới dịch vụ này.
- **Trang 16**
  - Để thực hiện, chương trình được tải từ đĩa vào bộ nhớ, sau đó được trao quyền thực hiện các lệnh. Khi thực hiện xong, cần giải phóng bộ nhớ và các tài nguyên
  - Toàn bộ quá trình này tương đối phức tạp song lại diễn ra thường xuyên.
  - =&gt; HDH sẽ thực hiện công việc phức tạp và lặp đi lặp lại này
- **Trang 18**
  - Dưới dạng dòng lệnh (command-line): cho phép người dùng chỉ thị cho HĐH bằng cách gõ lệnh dưới dạng văn bản. Ví dụ: chtr cmd.exe của Wìndows.
  - Giao diện đồ họa (Graphic User Interface-GUI): sử dựng hệ thống cửa sổ, thực đơn và thiết bị trỏ chuột, kết hợp với bàn phím để giao tiếp với hệ thống.
  - Người dùng và chương trình trong khi thực hiện có thể có nhu cầu I/O dữ liệu với các đĩa và thiết bị ngoại vi. Để tránh cho chương trình không phải làm việc với phần cứng, yêu cầu I/O sẽ được giao cho hệ điều hành thực hiện.
- **Trang 19**
  - Làm việc với hệ thống file: nhu cầu đọc, ghi, tạo, xóa, chép file hoặc làm việc với thư mục; quản lý quyền truy cập, sao lưu.
  - Phát hiện và xử lý kịp thời các lỗi xuất hiện trong phần cứng cũng như phần mềm
  - =&gt; Đảm bảo cho hệ thống hoạt động ổn định, an toàn
- **Trang 20**
  - Trong các hệ thống cho phép nhiều chương trình thực hiện đồng thời cần có cơ chế cấp phát và phân phối tài nguyên hợp lý =&gt; nhờ có HĐH, người dùng và trình ứng dụng không phải tự thực hiện việc cấp phát tài nguyên mà vẫn đảm bảo cấp phát công bằng và hiệu quả.
  - Đối với hệ thống nhiều người dùng thường xuất hiện yêu cầu bảo mật thông tin, tức là người dùng này không tiếp cận được thông tin của người khác nếu không được cho phép.
  - Cần đảm bảo để tiến trình không truy cập trái phép tài nguyên (như vùng nhớ, file mở) của tiến trình khác hay chính HDH sẽ thực hiện bằng cách kiểm soát truy cấp tới tài nguyên.

</details>

#### 3.3 · Các thành phần HĐH

**Yêu cầu của đề.** Trình bày chi tiết các thành phần của HĐH.

**Bài làm tự luận.**

| Thành phần | Nhiệm vụ |
|---|---|
| Quản lý tiến trình | Tạo/xóa, tạm dừng/khôi phục, điều độ, đồng bộ, IPC và xử lý bế tắc. |
| Quản lý bộ nhớ | Theo dõi vùng trống/đã cấp, cấp phát/thu hồi, bảo vệ, cung cấp bộ nhớ ảo và ánh xạ địa chỉ. |
| Quản lý I/O và lưu trữ | Điều khiển thiết bị, tổ chức đệm và đọc/ghi khối, quản lý không gian lưu trữ. |
| Quản lý file/thư mục | Tạo/xóa, đọc/ghi, quản lý tên và ánh xạ dữ liệu đến khối trên đĩa. |
| Hỗ trợ mạng/phân tán | Quản lý thiết bị, thực hiện giao thức, truyền thông và cân bằng tải khi có hỗ trợ. |
| Bảo vệ, giao diện và tiện ích | Kiểm soát quyền, nhận lệnh qua shell hoặc GUI, cung cấp tiện ích như quản lý file. |

Ví dụ, để lưu tệp, phần quản lý file quyết định khoản mục và khối, quản lý lưu trữ cấp chỗ, điều khiển I/O chuyển yêu cầu xuống thiết bị, còn bảo vệ kiểm tra quyền. Quản lý tiến trình có thể đưa tiến trình ghi vào chờ rồi đánh thức khi I/O hoàn tất.

**Quan hệ giữa các thành phần.** Khi ứng dụng lưu file, quản lý file tìm hoặc tạo khoản mục, quản lý lưu trữ xác định khối, trình điều khiển gửi lệnh ghi và bảo vệ kiểm tra quyền. Nếu yêu cầu chặn, quản lý tiến trình có thể đưa ứng dụng vào Chờ rồi chuyển nó về Sẵn sàng khi thiết bị báo xong.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Giới thiệu chung, trang 34–38](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf#page=34)

- **Trang 34**
  - Một chương trình đang trong quá trình thực hiện được gọi là tiến trình. Chương trình
- **Trang 35**
  - Tạo và xoá tiến trình (bao gồm cả tiến trình người dùng và tiến trình hệ thống)
  - Tạm treo và khôi phục các tiến trình bị treo
  - Đồng bộ hoá các tiến trình (lập lịch cho các tiến trình
- **Trang 36**
  - Quản lý, cung cấp và giải phóng
  - Cung cấp và giải phóng bộ nhớ theo yêu cầu của các tiến trình
  - Quản lý không gian nhớ đã được cấp và không gian còn trống
- **Trang 37**
  - Quản lý thông qua các chương trình điều khiển
  - Đơn giản hoá và tăng hiệu quả quá trình trao đổi thông tin giữa các tiến trình với thiết bị vào ra
  - Tạo, xóa file và thư mục
- **Trang 38**
  - Hỗ trợ mạng và xử lý phân tán
  - Quản lý thiết bị mạng
  - Hỗ trợ các giao thức truyền thông

</details>

### Chương 2

#### 3.4 · Thread, mô hình đa luồng và tài nguyên

**Yêu cầu của đề.** Trình bày luồng, mô hình đa luồng, quyền sở hữu tài nguyên và ưu điểm của đa luồng.

**Bài làm tự luận.**

Tiến trình sở hữu không gian địa chỉ, mã, dữ liệu, heap và file mở. Mỗi luồng có PC, thanh ghi, stack, trạng thái và ngữ cảnh lập lịch riêng. Mô hình **nhiều-một** ánh xạ nhiều luồng người dùng vào một luồng nhân, rẻ nhưng hạn chế song song và dễ chặn cả nhóm. **Một-một** hỗ trợ song song và chặn độc lập, đổi lại tăng chi phí nhân. **Nhiều-nhiều** ghép nhiều luồng người dùng vào một tập luồng nhân, linh hoạt nhưng phức tạp. Đa luồng tăng khả năng đáp ứng, chia sẻ dễ và tận dụng đa lõi, nhưng cần đồng bộ dữ liệu chung.

Ví dụ, ứng dụng có thể giữ một luồng xử lý giao diện và một luồng tải dữ liệu. Nếu cả hai cùng sửa danh sách kết quả, phải quy định ai được sửa và khi nào để tránh mất cập nhật. Đa luồng cải thiện phản hồi khi công việc được tách hợp lý, kèm chi phí quản lý và đồng bộ.

**Phân tích ưu điểm.** Đáp ứng tốt hơn vì luồng giao diện có thể tiếp tục khi luồng tải chờ I/O. Chia sẻ thuận tiện vì cùng không gian địa chỉ. Tạo và chuyển luồng thường ít chi phí hơn tạo tiến trình riêng. Luồng nhân cho phép thực sự chạy song song khi có nhiều lõi. Dữ liệu dùng chung cần bảo vệ chống tranh chấp.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 15–28

- **Trang 15**
  - Tiến trình là 1 đơn vị sở hữu tài nguyên
  - Tiến trình là 1 đơn vị thực hiện công việc tính toán xử lý
  - Các HDH trước đây: mỗi tiến trình chỉ tương ứng với 1 đơn vị xử lý duy nhất
- **Trang 16**
  - HDH hiện đại: cho phép tách riêng vai trò thực hiện lệnh của tiến trình
  - Mỗi đơn vị thực hiện lệnh của tiến trình, tức là 1 chuỗi lệnh được cấp phát CPU để thực hiện độc lập được gọi là một luồng thực hiện
  - HDH hiện nay thường hỗ trợ đa luồng (multithreading) =&gt; cho phép nhiều chuỗi lệnh được thực hiện cùng một lúc
- **Trang 17**
  - Trong hệ thống cho phép đa luồng, tiến trình vẫn là
  - Không gian nhớ của tiến trình (logic): chứa chương trình (các lệnh), phần dữ liệu cuả tiến trình.
  - Các tài nguyên khác: các file đang mở, thiết bị hoặc cổng vào/ra
- **Trang 18**
  - Đến đây, có sự khác biệt giữa tiến trình đơn luồng và tiến trình đa luồng.
  - Tiến trình có khối quản lý PCB chứa đầy đủ thông tin trạng thái tiến trình, giá trị thanh ghi
  - Ngăn xếp chứa tham số, trạng thái hàm/ thủ tục/ chương trình con
- **Trang 19**
  - Mỗi luồng cần có khả năng quản lý con trỏ lệnh, nội dung thanh ghi
  - Luồng cũng có trạng thái riêng
  - =&gt; chứa trong khối quản lý luồng
- **Trang 21**
  - Tăng hiệu năng và tiết kiệm thời gian
  - Dễ dàng chia sẻ tài nguyên và thông tin
  - Tận dụng được kiến trúc xử lý với nhiều CPU
- **Trang 22**
  - Luồng mức người dùng: được tạo ra và quản lý không có sự hỗ trợ của HDH
  - Luồng mức nhân: được tạo ra và quản lý bởi HDH
- **Trang 23**
  - Do trình ứng dụng tự tạo ra và quản lý
  - HĐH không biết về sự tồn tại của những dòng như vậy
  - Sử dụng thư viện do ngôn ngữ lập trình cung cấp
- **Trang 24**
  - Việc chuyển đổi luồng không đòi hỏi chuyển sang chế độ nhân =&gt; tiết kiệm thời gian
  - Trình ứng dụng có thể điều độ theo đặc điểm riêng của mình, không phụ thuộc vào cách điều độ của HDH
  - Có thể sử dụng trên cả những HDH không hỗ trợ đa luồng
- **Trang 25**
  - Khi một luồng gọi lời gọi hệ thống và bị phong tỏa thì toàn bộ tiến trình bị phong tỏa
  - =&gt; không cho phép tận dụng ưu điểm về tính đáp ứng của mô hình đa luồng
  - Không cho phép tận dụng kiến trúc nhiều CPU do HĐH phân phối CPU cho cả tiến trình chứ không phải từng dòng cụ thể
- **Trang 26**
  - Luồng mức nhân được HĐH tạo ra và quản lý
  - HĐH cung cấp giao diện lập trình: gồm các lời gọi hệ thống mà trình ứng dụng có thể yêu cầu tạo/ xóa luồng và thay đổi tham số liên quan quản lý dòng
  - Tăng tính đáp ứng và khả năng thực hiện đồng thời của các luồng trong cùng tiến trình
- **Trang 27**
  - Có thể sử dụng dòng mức người dùng và dòng mức nhân
  - Luồng mức người dùng được tạo ra trong chế độ người dùng nhờ thư viện cuả trình ứng dụng
  - Luồng mức người dùng được ánh xạ lên số lượng tương ứng hoặc ít hơn các luồng mức nhân

</details>

#### 3.5 · Ba kiểu tiến trình đồng thời

**Yêu cầu của đề.** Phân tích vấn đề quản lý ba dạng tiến trình đồng thời: cạnh tranh, chia sẻ và trao đổi thông điệp.

**Bài làm tự luận.**

| Kiểu | Vấn đề cần quản lý | Ví dụ giải pháp |
|---|---|---|
| Độc lập, cạnh tranh tài nguyên | CPU, bộ nhớ và thiết bị hữu hạn. Có thể tranh chấp, bế tắc hoặc đói. | Điều độ công bằng, cấp phát, thứ tự khóa và bảo vệ tài nguyên. |
| Hợp tác qua chia sẻ | Tranh chấp dữ liệu, sai thứ tự đọc/ghi, mất cập nhật. | Mutex, semaphore hoặc monitor. Xác định đoạn nguy hiểm và điều kiện chờ. |
| Hợp tác qua thông điệp | Định danh bên nhận, thứ tự, đồng bộ gửi/nhận, đầy bộ đệm và chờ lẫn nhau. | Kênh gửi/nhận, hàng đợi có quy tắc chặn, xác nhận hoặc giao thức tránh chờ vòng. |

Ví dụ hai chương trình độc lập cùng cần máy in thì hệ thống xếp hàng. Hai luồng cùng tăng biến đếm thì thao tác đọc–sửa–ghi phải được bảo vệ. Bên gửi và nhận dùng đệm giới hạn thì cần quy định hành vi khi đầy hoặc rỗng để tránh mất thông điệp và chờ vô hạn.

**Phân biệt lỗi.** Hai tiến trình cùng chờ tài nguyên do nhau giữ có thể bế tắc. Một tiến trình liên tục bị bỏ qua dù những tiến trình khác vẫn làm việc là đói. Với trao đổi thông điệp, hai bên cùng đợi nhận trước khi gửi cũng có thể bế tắc dù không có dữ liệu ứng dụng dùng chung.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 48–51

- **Trang 48**
  - Khi các tiến trình cùng truy nhập tài nguyên mà khả năng chia sẻ của tài nguyên đó là có hạn
  - =&gt; phải đảm bảo tiến trình này đang truy cập tài nguyên thì tiến trình khác không được truy cập
  - Tài nguyên đó gọi là tài nguyên nguy hiểm. Đoạn chương trình có yêu cầu sử dụng tài nguyên nguy hiểm gọi là đoạn nguy hiểm (critical section)
- **Trang 49**
  - Bế tắc: tình trạng hai hoặc nhiều tiến trình không thể thực hiện tiếp do chờ đợi lẫn nhau
  - Tình trạng chờ đợi quá lâu mà không đến lượt sử dụng tài nguyên
- **Trang 50**
  - Có thể trao đổi thông tin bằng cách chia sẻ vùng nhớ dùng chung (biến toàn thể)
  - Đòi hỏi đảm bảo loại trừ tương hỗ
  - Xuất hiện tình trạng bế tắc và đói
- **Trang 51**
  - Có thể trao đổi thông tin trực tiếp với nhau bằng cách gửi thông điệp (message passing)
  - Không có yêu cầu loại trừ tương hỗ
  - Có thể xuất hiện bế tắc và đói

</details>

#### 3.6 · Peterson

**Yêu cầu của đề.** Trình bày Peterson, phân tích ưu và nhược điểm cùng ba yêu cầu của đoạn nguy hiểm.

**Bài làm tự luận.**

Hai tiến trình i và j dùng `flag[2] = false` và `turn`. Tiến trình i thực hiện:

```text
flag[i] = true
turn = j
while flag[j] and turn == j: chờ
đoạn nguy hiểm
flag[i] = false
```

Nếu cả hai muốn vào, giá trị cuối của turn chỉ cho một bên được vượt qua, nên có **loại trừ tương hỗ**. Nếu chỉ một bên muốn vào, flag của bên kia false, nên có **tiến triển**. Khi cùng muốn, bên kia chỉ có thể vào trước một lần rồi phải nhường, nên có **chờ đợi giới hạn**. Giải pháp đơn giản nhưng chờ bận, chỉ dùng trực tiếp cho hai tiến trình, và lập luận giả định đọc/ghi nguyên tử với bộ nhớ tuần tự nhất quán. Cài trên hệ thống hiện đại cần cơ chế bộ nhớ phù hợp.

Để thấy tính loại trừ, giả sử cả hai flag đều true. Khi ấy i chỉ vượt vòng chờ nếu turn là i, còn j chỉ vượt nếu turn là j. Một giá trị turn không thể đồng thời thỏa cả hai. Khi i đã giơ cờ, nếu j hoàn tất rồi xin vào lại, j đặt turn = i, cho i cơ hội vào trước.

**Vì sao có tiến triển và chờ giới hạn?** Nếu chỉ i muốn vào, cờ của j bằng false nên i đi tiếp. Nếu cả hai cùng muốn vào, turn cho một bên tiến vào. Nếu j đã được vào trước i và tiếp tục muốn vào lần nữa, j phải gán turn = i trong giao thức vào. Trong khi i vẫn giơ cờ, j không thể vượt i lần thứ hai. Vì thế số lượt vượt bị chặn ở một, dưới giả thiết các tiến trình vẫn được thực thi và đoạn nguy hiểm sẽ kết thúc.

**Điều kiện và hạn chế.** Chờ có giới hạn tính số lượt đối thủ đi vào khi tiến trình đã yêu cầu, không cam kết một số giây cố định nếu điều độ không cho tiến trình chạy. Mã Peterson cần bảo đảm thứ tự truy cập bộ nhớ. Triển khai đơn giản dùng được cho hai tiến trình nhưng tiêu tốn CPU khi chờ.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 54–57

- **Trang 54**
  - Giải pháp thuộc nhóm phần mềm
  - Đề xuất ban đầu cho đồng bộ 2 tiến trình
  - P0 và P1 thực hiện đồng thời với một tài nguyên chung và một đoạn nguy hiểm chung
- **Trang 56**
  - Điều kiện loại trừ tương hỗ
  - P0 chỉ có thể bị P1 ngăn cản vào đoạn nguy hiểm nếu flag[1] = true và turn =1 luôn đúng
  - P1 chưa sẵn sàng vào đoạn nguy hiểm =&gt; flag[1] = false, P0 có thể vào ngay đoạn nguy hiểm
- **Trang 57**
  - Sử dụng trên thực tế tương đối phức tạp
  - Đòi hỏi tiến trình đang yêu cầu vào đoạn nguy hiểm phải nằm trong trạng thái chờ đợi tích cực
  - Chờ đợi tích cực: tiến trình vẫn phải sử dụng CPU để kiểm tra xem có thể vào đoạn nguy hiểm?

</details>

### Chương 3

#### 3.7 · Tải động, liên kết động và thư viện dùng chung

**Yêu cầu của đề.** Trình bày tải động, liên kết động và thư viện dùng chung, phân tích ưu điểm từng phương pháp.

**Bài làm tự luận.**

Tải động trì hoãn nạp thủ tục tới lần gọi đầu, giúp tiết kiệm RAM với mã hiếm dùng, nhưng tăng độ trễ lần gọi đầu. Liên kết động trì hoãn phân giải địa chỉ hàm thư viện tới lúc nạp chương trình hoặc khi gọi, giúp giảm kích thước file thực thi và cập nhật thư viện thuận tiện, nhưng cần tương thích ABI và có chi phí phân giải. Thư viện dùng chung có thể ánh xạ cùng trang mã chỉ đọc vào nhiều tiến trình, tiết kiệm RAM. Dữ liệu thay đổi thường có bản riêng theo tiến trình.

Ba khái niệm giải quyết ba việc khác nhau: tải động quyết định lúc đưa mã vào bộ nhớ, liên kết động quyết định lúc gắn lời gọi với địa chỉ thư viện, thư viện dùng chung quyết định cách tái sử dụng cùng bản mã. Một thư viện có thể được liên kết động và chia sẻ trang mã giữa nhiều tiến trình.

**Ví dụ.** Chương trình có chức năng in ít dùng, nên hoãn nạp mã in tới lúc gọi. Nếu chức năng dùng một thư viện, trình liên kết động phân giải địa chỉ hàm tại lúc nạp hoặc lần dùng đầu. Khi nhiều tiến trình dùng cùng thư viện, các trang mã chỉ đọc có thể chung khung vật lý, còn dữ liệu ghi giữ riêng.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 8–10](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=8)

- **Trang 8**
  - Hàm chưa bị gọi thì chưa tải vào bộ nhớ
  - Chương trình chính được load vào bộ nhớ và chạy
  - Chương trình sẽ kiểm tra hàm đó được tải vào chưa.
- **Trang 9**
  - Liên kết tĩnh: các hàm và thư viện được
  - Kích thước chương trình khi đó sẽ bằng Chương trình
  - =&gt; các hàm sẽ có mặt lặp đi lặp lại trong các chương trình =&gt; lãng phí Thư viện hóa liên kết không gian cả trên đĩa và bộ nhớ trong
- **Trang 10**
  - Không giữ bản sao các modul thư viện mà tiến trình giữ đoạn mã nhỏ chứa thông tin về modul thư viện
  - Khi đoạn mã nhỏ được gọi, nó kiểm tra modul tương ứng đã có trong bộ nhớ chưa. Nếu chưa, thì tải phần còn lại và dùng.
  - Lần tiếp theo cần sử dụng, modul thư viện sẽ được chạy trực tiếp

</details>

#### 3.8 · Phân chương động

**Yêu cầu của đề.** Trình bày phân chương động, đối chiếu với cố định, minh họa first fit, best fit, worst fit và nêu thông tin phải đổi khi di chuyển chương.

**Bài làm tự luận.**

Cấp một vùng liên tục vừa nhu cầu của tiến trình, tách hoặc gộp các lỗ trống. Linh hoạt hơn phân chương cố định, giảm dư thừa do kích thước phân chương đặt sẵn, nhưng có phân mảnh ngoài và quản lý lỗ phức tạp. Ví dụ lỗ 100, 500, 200, 300, 600 KB theo thứ tự, yêu cầu 212 KB. First fit chọn 500, best fit chọn 300, worst fit chọn 600. Nếu dồn bộ nhớ để di chuyển phân chương, cập nhật **base** sang vị trí mới, giữ **limit** nếu kích thước không đổi, và cập nhật metadata cấp phát.

Best fit để dư 88 KB trong lỗ đã chọn, first fit để dư 288 KB và worst fit để dư 388 KB. Kết quả này chỉ minh họa một yêu cầu. Mức phân mảnh lâu dài còn phụ thuộc các lần cấp, giải phóng và gộp vùng sau đó.

**Cách trình bày cấp phát.** Chọn lỗ theo chiến lược, đặt tiến trình ở một đầu và ghi nhận phần lỗ còn lại. Khi thu hồi, gộp lỗ kề. Khi dồn phân chương, lưu base mới vào thông tin ánh xạ để cùng địa chỉ logic sau đó đi tới vị trí vật lý mới. Phân chương cố định có thể dư ở trong chương; phân chương động dễ để lỗ nhỏ ở giữa.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 21–22, 26–27](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=21)

- **Trang 21**
  - Kích thước, số lượng và vị trí chương đều có thể thay đổi
  - Khi có yêu cầu, HDH cấp cho tiến trình 1 chương có kích thước đúng bằng tiến trình đó đang cần.
  - Khi tiến trình kết thúc sẽ tạo vùng trống trong MEM
- **Trang 22**
  - Tránh phân mảnh trong
  - Gây phân mảnh ngoài: dồn những vùng trống nhỏ thành lớn (nén)
  - Sử dụng các chiến lược cấp chương
- **Trang 26**
  - Vị trí các chương thường không biết trước và có thể thay đổi
  - Cấm truy cập trái phép: tiến trình này truy cập tới phần MEM của tiến trình khác
  - Ánh xạ địa chỉ do phần cứng đảm nhiệm
- **Trang 27**
  - Thanh ghi cơ sở: chứa địa chỉ bắt đầu của tiến trình
  - Thanh ghi giới hạn: chứa độ dài chương
  - Địa chỉ logic được so sánh với nội dung của thanh ghi giới hạn

</details>

#### 3.9 · Phân đoạn và phân trang

**Yêu cầu của đề.** Trình bày cấu trúc và ánh xạ của phân đoạn, so sánh ưu và nhược điểm với phân trang.

**Bài làm tự luận.**

Bảng đoạn giữ base, limit và quyền theo đoạn. Với (s,d), kiểm tra đoạn, giới hạn và quyền rồi lấy base[s] + d. Phân đoạn phản ánh đơn vị logic, nên dễ bảo vệ/chia sẻ theo mô-đun nhưng độ dài thay đổi gây phân mảnh ngoài. Phân trang chia khối bằng nhau, trang có thể ở các khung rải rác, tránh phân mảnh ngoài trong cấp phát theo khung nhưng có thể dư phần trang cuối và cần bảng trang.

Ví dụ, chương trình có thể dùng một đoạn mã chỉ đọc chia sẻ với tiến trình khác và đoạn stack riêng có quyền ghi. Với phân trang, đơn vị ánh xạ có kích thước cố định nên việc tìm khung dễ hơn. Hai kỹ thuật cũng có thể kết hợp để lấy đơn vị bảo vệ theo đoạn và cấp RAM theo trang.

**Ví dụ ánh xạ.** Với đoạn 1 có base 10.000, limit 600, địa chỉ (1,250) là 10.250 sau kiểm tra. Với (1,600), vượt giới hạn. Nếu dùng phân trang, phần cứng tra bảng theo số trang và giữ nguyên độ lệch trong trang. Phân đoạn thuận tiện cho quyền theo mô-đun; phân trang thuận tiện cho cấp phát khung.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 30–33, 42–45](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=30)

- **Trang 30**
  - Bộ nhớ vật lý được chia thành các khối nhỏ, kích thước cố định và bằng nhau gọi là khung trang (page frame)
  - Không gian địa chỉ logic của tiến trình được chia thành những khối gọi là trang (page), có kích thước bằng khung
- **Trang 31**
  - Tiến trình được cấp các khung để chứa các trang của mình.
  - Các trang có thể chứa trong các khung nằm rải rác trong bộ nhớ
- **Trang 32**
  - HDH quản lý việc cấp phát khung cho mỗi tiến trình bằng bảng trang (bảng phân trang): mỗi ô tương ứng với 1 trang và chứa số khung cấp cho trang đó
  - Mỗi tiến trình có bảng trang riêng
  - Duy trì danh sách các khung trống trong MEM
- **Trang 33**
  - Tương tự như phân chương cố định: khung tương tự chương, kích thước và vị trí không thay đổi
  - Tuy nhiên kích thước các phần tương đối nhỏ và các phần cho 1 tiến trình không cần liên tục nhau
  - Không có phân mảnh ngoài
- **Trang 42**
  - Chương trình thường được chia thành nhiều phần: dữ liệu, lệnh, ngăn xếp
  - Chia chương trình thành các đoạn theo cấu trúc logic
  - Mỗi đoạn được phân vào 1 vùng nhớ, có kích thước không bằng nhau
- **Trang 43**
  - Giống phân chương động: bộ nhớ được cấp phát theo từng vùng kích thước thay đổi
  - Khác phân chương động: chương trình có thể chiếm nhiều hơn 1 đoạn và không cần liên tiếp nhau trong MEM
  - Tránh hiện tượng phân mảnh trong
- **Trang 44**
  - Sử dụng bảng đoạn cho mỗi tiến trình. Mỗi ô tương ứng với
  - Địa chỉ cơ sở: vị trí bắt đầu của đoạn trong bộ nhớ
  - Địa chỉ giới hạn: độ dài đoạn, sử dụng để chống truy cập trái phép ra ngoài đoạn
- **Trang 45**
  - Từ chỉ số đoạn s, vào bảng đoạn, tìm địa chỉ vật lý bắt đầu của đoạn
  - So sánh độ dịch o với chiều dài đoạn, nếu lớn hơn =&gt; địa chỉ sai
  - Địa chỉ vật lý mong muốn là tổng của địa chỉ vật lý bắt đầu đoạn và địa chỉ lệch

</details>

#### 3.10 · Nạp trang theo nhu cầu

**Yêu cầu của đề.** Trình bày khái niệm, ví dụ và xử lý lỗi trang khi nạp theo nhu cầu, so sánh nạp trước và giải thích khả năng một lệnh lỗi nhiều lần.

**Bài làm tự luận.**

Chỉ nạp trang khi truy cập, ví dụ lần đầu gọi hàm ở trang chưa hiện diện. Phần cứng báo lỗi trang. HĐH kiểm tra địa chỉ/quyền, tìm nơi lưu trang, lấy khung hoặc chọn nạn nhân, đọc trang, cập nhật ánh xạ rồi chạy lại lệnh. Nạp trang hoàn toàn theo nhu cầu chỉ nạp khi có truy cập; nạp trước đưa thêm trang dự đoán vào RAM, có thể giảm lỗi nhưng tốn I/O nếu đoán sai. Một lệnh có thể lỗi nhiều lần vì mã lệnh, toán hạng hoặc đích ở các trang khác nhau. Mỗi lần chạy lại có thể chạm một trang chưa nạp khác, tùy kiến trúc và tính chất lệnh.

Ví dụ, giải mã lệnh đã xong nhưng phần cứng phát hiện trang chứa toán hạng chưa có trong RAM. Sau khi hệ thống nạp trang ấy và chạy lại, lệnh có thể tiếp tục lỗi ở trang chứa vùng đích. Cơ chế khởi động lại phải duy trì đúng ngữ nghĩa của lệnh.

**Trình tự xử lý.** Khi bit hiện diện báo vắng, CPU chuyển vào nhân. Nhân phân biệt truy cập hợp lệ với truy cập sai; nếu hợp lệ, lấy khung, ghi trang nạn nhân nếu bẩn, đọc trang cần, sửa bảng trang và khôi phục ngữ cảnh. Một lệnh có thể gặp lỗi lần lượt ở trang lệnh, trang nguồn và trang đích tùy kiến trúc.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 49–51](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=49)

- **Trang 49**
  - Tiến trình được phân trang và chứa trên đĩa
  - Khi cần thực hiện, nạp tiến trình vào MEM: chỉ nạp những trang cần dùng
  - Tiến trình gồm các trang trên đĩa và trong MEM: thêm bit P trong khoản mục bảng trang để phân biệt (P=1: đã nạp vào MEM)
- **Trang 50**
  - Tiến trình truy cập tới 1 trang, kiểm tra bit P. Nếu P=1, truy cập diễn ra bình thường. Nếu P=0, xảy ra sự kiện thiếu trang
  - HDH tìm 1 khung trống
  - Đọc trang bị thiếu vào         1        B
- **Trang 51**
  - Bắt đầu một tiến trình mà không nạp bất kỳ trang nào vào bộ nhớ
  - Khi con trỏ lệnh được HDH chuyển tới lệnh đầu tiên của tiến trình để thực hiện, sự kiện thiếu trang sẽ sinh ra và trang tương ứng được nạp vào
  - Tiến trình sau đó thực hiện bình thường cho tới lần thiếu trang tiếp theo

</details>

### Chương 4

#### 3.11 · Cây, đồ thị không chu trình và đường dẫn

**Yêu cầu của đề.** Trình bày dạng cây, đồ thị không chu trình, lợi ích chia sẻ và hai loại đường dẫn.

**Bài làm tự luận.**

Cây có gốc, thư mục con và mỗi nút ngoài gốc có một cha. Đồ thị không chu trình cho phép nhiều nhánh trỏ tới cùng đối tượng, giúp chia sẻ dữ liệu mà không cần nhân bản. Cần tránh tạo chu trình, duyệt trùng và giải phóng đối tượng còn tham chiếu. Đường dẫn tuyệt đối bắt đầu ở gốc, ví dụ `/home/an/a.txt`. Đường dẫn tương đối tính từ thư mục hiện hành, ví dụ `../an/a.txt` khi đang ở `/home/binh`. Dấu `.` chỉ thư mục hiện hành, `..` chỉ thư mục cha.

Ví dụ /an/doan và /binh/doan có thể dẫn đến cùng tài liệu. Khi sửa qua một đường dẫn, người kia thấy thay đổi ở cùng đối tượng. Nếu xóa một tên, hệ thống chỉ nên thu hồi dữ liệu khi cơ chế tham chiếu cho phép.

**Ví dụ đường dẫn.** Từ thư mục hiện hành /home/binh, đường dẫn ../an/bai.txt đi lên /home rồi đi xuống an và mở bai.txt. Đường tuyệt đối /home/an/bai.txt cho cùng đối tượng dù thư mục hiện hành đổi. Trong đồ thị, hai tên có thể cùng ánh xạ một file, nên cần quản lý tham chiếu khi xóa.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 24–27](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=24)

- **Trang 24**
  - Thư mục cấu trúc cây: gốc
  - Thư mục con có thể chứa các thư mục con khác và các files
  - Hệ thống thư mục được biểu diễn phân cấp như 1 cây: cành là thư mục, lá là file
- **Trang 25**
  - Phân biệt khoản mục file và khoản mục của thư mục con: thêm bit đặc biệt trong khoản mục
  - 1: khoản mục của thư mục mức dưới
  - 0: khoản mục của file
- **Trang 26**
  - Chia sẻ files và thư mục để có thể xuất hiện ở nhiều thư mục riêng khác nhau
  - Đây là một cấu trúc đồ thị không chứa chu trình, là mở rộng của cấu trúc cây
  - cây: lá và cành có thể đồng thời thuộc về những cành khác nhau
- **Trang 27**
  - Mô tả vị trí của file trong thư mục
  - Đường dẫn từ gốc của cây thư mục, đi qua các thư mục trung gian, dẫn tới file
  - Tính từ thư mục hiện thời

</details>

#### 3.12 · Danh sách kết nối và khối chỉ mục/I-node

**Yêu cầu của đề.** Trình bày danh sách kết nối và khối chỉ mục, có ví dụ và so sánh.

**Bài làm tự luận.**

Cả hai cho phép file chiếm khối rải rác. Danh sách lưu con trỏ kế tiếp trong từng khối, ví dụ 7 → 12 → 4 → hết. Truy cập khối thứ ba phải lần từ đầu. Kiểu chỉ mục giữ mảng riêng [7,12,4], nên lấy khối thứ ba bằng tra chỉ mục. Nhiều thiết kế inode dùng con trỏ trực tiếp và con trỏ gián tiếp nhiều mức. Danh sách ít metadata tập trung nhưng tìm ngẫu nhiên chậm. Kiểu chỉ mục tăng chi phí metadata và có thể phải đọc khối chỉ mục, đổi lại truy cập trực tiếp tốt hơn.

Với khối logic được đánh số từ 0, muốn đọc khối logic 2, danh sách phải đọc thông tin chỉ tới 12 rồi tới 4. Chỉ mục lấy địa chỉ 4 từ mục số 2. Nếu chỉ mục chưa ở RAM, lần đọc chỉ mục vẫn là một chi phí cần tính.

**Bảng đối chiếu.** Danh sách dùng địa chỉ khối đầu và mỗi khối chỉ ra khối sau. Kiểu chỉ mục dùng một cấu trúc riêng lưu địa chỉ theo vị trí logic. Có thể truy cập tuần tự bằng cả hai. Khi truy cập ngẫu nhiên, chỉ mục lấy địa chỉ theo thứ tự trực tiếp hoặc qua vài mức, còn danh sách phải lần từ đầu nếu chưa có vị trí đã lưu.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 43–46, 51, 53, 55](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=43)

- **Trang 43**
  - Các khối thuộc về mỗi file được kết nối với nhau thành danh sách kết nối; phần đầu mỗi khối chứa con trỏ trỏ tới khối tiếp theo
  - Các khối thuộc về 1 file có thể nằm ở vị trí bất kì trên đĩa
  - Khoản mục của thư mục chứa con trỏ tới khối đầu tiên của file
- **Trang 45**
  - Do các khối thuộc về một file có thể nằm bất cứ chỗ nào trên đĩa, không nhất thiét phải nằm cạnh nhau
  - Không yêu cầu biết trước kích thước file lúc tạo
  - Dễ tìm vị trí cho file, khoản mục đơn giản
- **Trang 46**
  - Để đọc một khối nào đó ta phải theo tất cả các con trỏ từ khối đầu tiên cho tới khối cần đọc =&gt; Không hỗ trợ truy cập trực tiếp.
  - Con trỏ nằm ngay trong khối và khối là đơn vị nhỏ nhất có thể tiến hành đọc nên để xác định con trỏ, ta phải đọc cả khối =&gt; để đọc một khối ta phải đọc từ khối đầu tiên cho tới khối cần đọc.
  - Trong trường hợp giá trị của con trỏ thay đổi =&gt; xác định khối nào thuộc file nào sẽ không chính xác =&gt; giảm độ tin cậy và tính toàn vẹn của hệ thống file
- **Trang 51**
  - Tất cả con trỏ tới các khối thuộc về 1 file được tập trung 1 chỗ
  - Mỗi file có một mảng riêng của mình chứa trong một khối gọi là khối chỉ mục (I-node)
  - Mảng chứa thuộc tính của file và vị trí các khối của file trên đĩa
- **Trang 53**
  - Nhỏ: tiết kiệm không gian nhưng không đủ con trỏ tới các khối nếu file lớn
  - Lớn: với file nhỏ chỉ chiếm 1 vài ô thì lãng phí
  - Thay đổi kích thước i-node = sử dụng danh sách kết nối
- **Trang 55**
  - Cho phép truy cập trực tiếp
  - Các khối thuộc 1 file không cần nằm liên tiếp nhau
  - Tốc độ truy cập file chậm

</details>

#### 3.13 · Tính toàn vẹn hệ thống file

**Yêu cầu của đề.** Trình bày vì sao phải bảo đảm tính toàn vẹn hệ thống file và các phương pháp bảo đảm.

**Bài làm tự luận.**

Ghi file có thể cập nhật đồng thời tên, bảng cấp phát và danh sách trống. Mất điện có thể làm một khối bị thất lạc hoặc vừa trống vừa được cấp. Công cụ kiểm tra quét metadata và đối chiếu quyền sở hữu từng khối. Trong mô hình mỗi khối dữ liệu chỉ có một chủ, tổng số lần xuất hiện trong danh sách trống và trong file phải là 1. Giao tác và nhật ký gom thay đổi liên quan, cho phép chạy lại cập nhật đã cam kết hoặc hoàn tác cập nhật dở tùy thiết kế. Sao lưu hỗ trợ khôi phục khi dữ liệu bị mất hoặc hỏng.

Ví dụ, khi thêm khối vào file, hệ thống phải bỏ khối khỏi danh sách trống và thêm nó vào metadata file. Nếu chỉ thao tác đầu thành công rồi máy tắt, khối có thể bị đánh dấu đã cấp mà không thuộc file nào. Nhật ký và công cụ kiểm tra giúp xử lý các sai lệch kiểu này.

**Đọc kết quả kiểm tra.** Một khối hợp lệ có hai số đếm: số lần có mặt trong danh sách trống và số lần được file tham chiếu. Tổng 0 gợi ý khối bị thất lạc. Có mặt ở cả hai gợi ý cấp phát mâu thuẫn. Nhật ký giảm nguy cơ bỏ dở một chuỗi cập nhật; sao lưu hữu ích khi metadata nhất quán nhưng nội dung vẫn mất.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 69–73](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=69)

- **Trang 69**
  - Hệ thống file chứa nhiều CTDL có mối liên kết =&gt; thông tin về liên kết bị hư hại, tính toàn vẹn của hệ thống bị phá vỡ =&gt; đứt đoạn, không biết lưu ở khối nào tiếp theo
  - Các khối không có mặt trong danh sách các khối trống, đồng thời cũng không có mặt trong một file nào
  - Một khối có thể vừa thuộc về một file nào đó vừa có mặt trong danh sách khối trống
- **Trang 70**
  - Số đếm thứ nhất: số lần khối đó xuất hiện trong danh sách khối trống.
  - Số đếm thứ hai: số lần khối xuất hiện trong file
  - Tất cả số đếm được khởi tạo bằng 0
- **Trang 72**
  - Mặc dù có thể kiểm tra tính toàn vẹn của các liên kết trong hệ thống file. Tuy nhiên, kiểm tra toàn bộ hệ thống file đòi hỏi nhiều thời gian. Việc kiểm tra chỉ cho phép phát hiện lỗi sau khi đã xảy ra và không đảm bảo khôi phục dữ liệu đối với một số lỗi.
  - Giao tác (transaction) là một tập hợp các thao tác cần phải được thực hiện trọn vẹn cùng với nhau
  - Với hệ thống file: mỗi giao tác sẽ bao gồm những thao tác thay đổi liên kết cần thực hiện cùng nhau (Ví dụ các thao tác cập nhật liên kết liên quan với một khối trên đĩa)
- **Trang 73**
  - Toàn bộ trạng thái hệ thống file được ghi lại trong file log
  - Mỗi khi thực hiện giao tác, hệ thống kiểm tra xem giao tác có được thực hiện trọn vẹn không.
  - Nếu giao tác không được thực hiện trọn vẹn, HDH sử dụng thông tin từ log để khôi phục hệ thống file về trạng thái không lỗi trước khi thực hiện giao tác

</details>

#### 3.14 · Danh sách kết nối trong khối và trên bảng chỉ số

**Yêu cầu của đề.** Trình bày danh sách kết nối và danh sách kết nối trên bảng chỉ số, có ví dụ và so sánh.

**Bài làm tự luận.**

Cùng cấp phát rải rác, theo dõi thứ tự bằng chuỗi và cần điểm bắt đầu. Với 7 → 12 → 4, kiểu thứ nhất ghi liên kết trong khối 7, 12, 4. FAT ghi `FAT[7]=12; FAT[12]=4; FAT[4]=EOC`, còn khoản mục file chứa cluster đầu 7. Bảng chung dễ lần trong RAM và không chiếm phần dữ liệu của các khối file, nhưng bảng lớn chiếm RAM. Cả hai vẫn phải lần chuỗi để tìm khối logic bất kỳ nếu thiếu chỉ mục phụ.

Với FAT, để tìm khối thứ ba, hệ thống tra FAT[7] để ra 12 rồi tra FAT[12] để ra 4. Nếu bảng ở RAM, hai lần tra không cần đọc nội dung khối 7 và 12 trên đĩa. Cách này giảm thao tác I/O so với đặt liên kết trong các khối dữ liệu.

**Kết luận theo yêu cầu so sánh.** Hai cách giống nhau ở chuỗi và khả năng dùng khối rời, khác nhau ở nơi đặt liên kết. Danh sách trong khối phải đọc nội dung các khối để lần tiếp. Bảng FAT cho phép đọc liên kết qua bảng chung, đổi lại cần lưu và duy trì bảng có kích thước theo số cluster.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 43–46, 48–49](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=43)

- **Trang 43**
  - Các khối thuộc về mỗi file được kết nối với nhau thành danh sách kết nối; phần đầu mỗi khối chứa con trỏ trỏ tới khối tiếp theo
  - Các khối thuộc về 1 file có thể nằm ở vị trí bất kì trên đĩa
  - Khoản mục của thư mục chứa con trỏ tới khối đầu tiên của file
- **Trang 45**
  - Do các khối thuộc về một file có thể nằm bất cứ chỗ nào trên đĩa, không nhất thiét phải nằm cạnh nhau
  - Không yêu cầu biết trước kích thước file lúc tạo
  - Dễ tìm vị trí cho file, khoản mục đơn giản
- **Trang 46**
  - Để đọc một khối nào đó ta phải theo tất cả các con trỏ từ khối đầu tiên cho tới khối cần đọc =&gt; Không hỗ trợ truy cập trực tiếp.
  - Con trỏ nằm ngay trong khối và khối là đơn vị nhỏ nhất có thể tiến hành đọc nên để xác định con trỏ, ta phải đọc cả khối =&gt; để đọc một khối ta phải đọc từ khối đầu tiên cho tới khối cần đọc.
  - Trong trường hợp giá trị của con trỏ thay đổi =&gt; xác định khối nào thuộc file nào sẽ không chính xác =&gt; giảm độ tin cậy và tính toàn vẹn của hệ thống file
- **Trang 48**
  - Bảng chỉ số: mỗi ô của bảng ứng với 1 khối của đĩa
  - Con trỏ tới khối tiếp theo của file được chứa trong ô tương ứng của bảng
  - Mỗi đĩa logic có 1 bảng chỉ số được lưu ở vị trí xác định

</details>

## Loại 4 điểm

### Chương 2

#### 4.1 · Tiêu chí, FCFS, ưu tiên và bài tính

**Yêu cầu của đề.** a) Nêu tiêu chí điều độ. b) Trình bày FCFS và điều độ ưu tiên. c) Vẽ và tính chờ trung bình cho RR q = 1 hoặc q = 2 và ưu tiên không phân phối lại.

**Bài làm tự luận.**

**Bảng dữ kiện để trình bày bài làm.**

| Tiến trình | Đến | CPU burst | Ưu tiên |
|---|---:|---:|---:|
| P1 | 0 | 8 | 3 |
| P2 | 0 | 2 | 1 |
| P3 | 0 | 1 | 2 |
| P4 | 0 | 4 | 1 |

Ở RR, khi P1 chạy xong lát đầu nó còn 7 đơn vị và về cuối hàng sau P4. P3 chạy một lát là hoàn thành. Đến mốc 11, ba tiến trình kia đều xong nên bốn lượt cuối liên tiếp thuộc P1. Với ưu tiên không phân phối lại, P2 và P4 cùng mức 1, nên dùng thứ tự đến đã cho. Cả hai lịch dài 15 đơn vị, bằng tổng burst vì CPU chưa từng rỗi.

**a.** Mức sử dụng CPU và thông lượng cần cao. Turnaround `C−A`, thời gian đợi và thời gian phản hồi cần thấp. Xét thêm tính dự đoán được của các thời gian trên và tính công bằng giữa các tiến trình cùng độ ưu tiên.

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

**Câu 4.1c · Round Robin với lượng tử q = 2**

```text
0 ─ P1 ─ 2 ─ P2 ─ 4 ─ P3 ─ 5 ─ P4 ─ 7 ─ P1 ─ 9 ─ P4 ─ 11 ─ P1 ─ 13 ─ P1 ─ 15
```

P3 chỉ cần 1 đơn vị, nên kết thúc lúc 5 và P4 chạy ngay. Từ mốc 11 chỉ còn P1, chạy hai lượt liên tiếp đến 15.

| Tiến trình | Hoàn thành | Chờ = Hoàn thành − Burst |
|---|---:|---:|
| P1 | 15 | 15 − 8 = 7 |
| P2 | 4 | 4 − 2 = 2 |
| P3 | 5 | 5 − 1 = 4 |
| P4 | 11 | 11 − 4 = 7 |

Thời gian chờ trung bình là **(7 + 2 + 4 + 7)/4 = 5 đơn vị thời gian**.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 34–37, 38, 45

- **Trang 34**
  - Số lượng tiến trình thực hiện xong trong 1 đơn vị thời gian
  - Đo tính hiệu quả của hệ thống
  - Cố gắng để CPU càng ít phải nghỉ càng tốt
- **Trang 35**
  - Đây là tiêu chí hướng tới người dùng và thường được sử dụng trong hệ thống tương tác trực tiếp.
  - Vòng đời, thời gian chờ đợi, thời gian đáp ứng phải ổn định, không phụ thuộc vào tải của hệ thống
  - Các tiến trình cùng độ ưu tiên phải được đối xử như nhau
- **Trang 36**
  - Tiến trình yêu cầu CPU trước sẽ được cấp trước
  - HDH xếp các tiến trình sẵn sàng vào hàng đợi FIFO
  - Tiến trình mới được xếp vào cuối hàng đợi
- **Trang 38**
  - Sửa đổi FCFS dùng cho các hệ chia sẻ thời gian
  - Có thêm cơ chế phân phối lại bằng cách sử dụng ngắt của đồng hồ
  - Hệ thống xác định những khoảng thời gian nhỏ gọi là lượng tử/ lát cắt thời gian t
- **Trang 45**
  - Mỗi tiến trình có 1 mức ưu tiên
  - Tiến trình có mức ưu tiên cao hơn sẽ được cấp CPU trước
  - Các tiến trình có mức ưu tiên bằng nhau được điều độ theo FCFS

</details>

#### 4.2 · SJF, SRTF và bài tính

**Yêu cầu của đề.** a) Trình bày SJF và SRTF. b) So sánh điều độ ưu tiên có và không phân phối lại. c) Vẽ và tính chờ trung bình cho SJF và SRTF.

**Bài làm tự luận.**

**Bảng dữ kiện để trình bày bài làm.**

| Tiến trình | Đến | CPU burst |
|---|---:|---:|
| P1 | 0 | 8 |
| P2 | 2 | 4 |
| P3 | 3 | 2 |
| P4 | 4 | 5 |

Ở SRTF, khi P3 hoàn thành lúc 5, các thời gian còn lại của P1, P2 và P4 lần lượt là 6, 3, 5 nên chọn P2. Lúc 8, chọn P4 trước P1 vì 5 < 6. Mọi khoảng P1 nằm trong hàng sẵn sàng cộng lại được 11, khớp phép tính bằng thời điểm hoàn thành.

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

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 41, 43, 45

- **Trang 41**
  - Chọn trong hàng đợi tiến trình có chu kỳ sử dụng CPU tiếp theo ngắn nhất để phân phối CPU
  - Nếu có nhiều tiến trình với chu kỳ CPU tiếp theo bằng nhau, chọn tiến trình đứng trước
  - Thời gian chờ đợi trung bình nhỏ hơn nhiều so với FCFS
- **Trang 43**
  - SPF có thêm cơ chế phân phối lại (SRTF)
  - Khi 1 tiến trình mới xuất hiện trong hàng đợi, HDH so sánh thời gian còn lại của tiến trình đang chạy với thời gian còn lại của tiến trình mới xuất hiện
  - Nếu tiến trình mới xuất hiện có thời gian còn lại ngắn hơn, HDH thu hồi CPU của tiến trình đang chạy, phân phối cho tiến trình mới
- **Trang 45**
  - Mỗi tiến trình có 1 mức ưu tiên
  - Tiến trình có mức ưu tiên cao hơn sẽ được cấp CPU trước
  - Các tiến trình có mức ưu tiên bằng nhau được điều độ theo FCFS

</details>

#### 4.3 · Giải pháp phần cứng và triết gia với Test-and-Set

**Yêu cầu của đề.** a) Trình bày cấm ngắt và lệnh máy đặc biệt. b) Giải triết gia bằng Test_and_Set. c) Phân tích bế tắc và đói.

**Bài làm tự luận.**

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

**Ý nghĩa của khóa chung.** Phải dùng cùng một khóa cho cả năm triết gia, và phần lấy đũa, ăn, trả đũa nằm trong phạm vi giữ khóa. Một người đứng chờ không được giữ đũa. Nếu tách thành khóa riêng từng đũa và ai cũng lấy đũa trái trước, có thể tạo vòng chờ gồm cả năm người. Khóa chung phá tình huống đó nhưng cho tối đa một người ăn mỗi lần.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 58–62, 97

- **Trang 58**
  - Tiến trình đang có CPU: thực hiện cho đến khi tiến trình đó gọi dịch vụ hệ điều hành hoặc bị ngắt
  - =&gt; cấm không để xẩy ra ngắt trong thời gian tiến trình đang ở trong đoạn nguy hiểm để truy cập tài nguyên
  - Đảm bảo tiến trình được thực hiện trọn vẹn đoạn nguy hiểm và không bị tiến trình khác chen vào
- **Trang 59**
  - Phần cứng được thiết kế có một số lệnh máy đặc biệt
  - 2 thao tác kiểm tra và thay đổi giá trị cho một biến, hoặc các thao tác so sánh và hoán đổi giá trị hai biến, được thực hiện trong cùng một lệnh máy
  - =&gt; Đảm bảo được thực hiện cùng nhau mà không bị xen vào giữa – thao tác nguyên tử (atomic)
- **Trang 60**
  - Logic của lệnh Test_and_Set: Bool Test_and_Set(bool & val)
- **Trang 62**
  - Việc sử dụng tương đối đơn giản và trực quan
  - Có thể dùng để đồng bộ nhiều tiến trình
  - Có thể sử dụng cho trường hợp đa xử lý với nhiều CPU nhưng có bộ nhớ chung
- **Trang 97**
  - Đặt hai thao tác lấy đũa của mỗi triết gia vào đoạn nguy hiểm để đảm bảo triết gia lấy được hai đũa cùng một lúc
  - Quy ước bất đối xứng về thứ tự lấy đũa: ví dụ người có số thứ tự chẵn lấy đũa trái trước đũa phải, người có số thứ tự lẻ lấy đũa phải trước đũa trái
  - Sử dụng thêm một cờ hiệu table có giá trị khởi tạo bằng 4

</details>

#### 4.4 · Semaphore và bộ đệm hữu hạn

**Yêu cầu của đề.** a) Trình bày loại trừ tương hỗ bằng semaphore. b) Giải sản xuất–tiêu dùng với đệm hữu hạn.

**Bài làm tự luận.**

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

**Phân biệt vai trò ba semaphore.** mutex bảo vệ bộ đệm và các chỉ số, empty theo dõi chỗ có thể ghi, full theo dõi mục có thể lấy. Với N = 2, sau hai lần sản xuất mà chưa tiêu dùng, không còn giấy phép empty. Lần sản xuất thứ ba chờ. Khi bên tiêu dùng lấy một mục và signal(empty), bên sản xuất mới có thể tiếp tục.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 63–66, 70–72

- **Trang 63**
  - Cờ hiệu S là 1biến nguyên được khởi tạo bằng khả năng phục vụ đồng thời của tài nguyên
  - Giá trị của S chỉ có thể thay đổi nhờ gọi 2 thao tác là Wait và Signal
  - Nếu giá trị của S&lt;0 thì tiến trình gọi wait(S) sẽ bị phong tỏa
- **Trang 64**
  - Wait và Signal là những thao tác nguyên tử
  - Nếu tiến trình thực hiện thao tác wait, giá trị cờ hiệu âm thì thay vì chờ đợi tích cực nó sẽ bị phong tỏa ( bởi thao tác block) và thêm vào hàng đợi của cờ hiệu
  - Khi có 1 tiến trình thực hiện thao tác signal thì 1 trong các tiến trình bị khóa sẽ được chuyển sang trạng thái sẵn sàng nhờ thao tác đánh thức (wakeup) chứa trong signal
- **Trang 66**
  - Cờ hiệu được tiến trình sử dụng để gửi tín hiệu trước khi vào và sau khi ra khỏi đoạn nguy hiểm
  - Khi tiến trình cần truy cập tài nguyên, thực hiện thao tác Wait của cờ hiệu tương ứng
  - Tài nguyên được sử dụng hết khả năng
- **Trang 70**
  - Người sản xuất: tạo ra sản phẩm, xếp nó vào 1 chỗ gọi là bộ đệm, mỗi lần 1 sản phẩm
  - Người tiêu dùng: lấy sản phẩm từ bộ đệm, mỗi lần 1 sản phẩm, để sử dụng
  - Dung lượng bộ đệm hạn chế, chứa tối đa N sản phẩm

</details>

#### 4.5 · Monitor và bộ đệm hữu hạn

**Yêu cầu của đề.** a) Trình bày monitor và loại trừ tương hỗ. b) Dùng monitor giải sản xuất–tiêu dùng với đệm hữu hạn.

**Bài làm tự luận.**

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

**Ví dụ luồng thức dậy.** Khi đệm rỗng, get vào monitor, thấy count = 0 và wait(notEmpty). Nó nhả khóa cho put. Put thêm mục, tăng count rồi signal(notEmpty). Sau khi lấy lại khóa, get kiểm tra count và lấy mục nếu còn. Dùng while vì một consumer khác có thể lấy mục trước khi luồng vừa được đánh thức chạy tiếp.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** Quản lý tiến trình, trang 73–78

- **Trang 73**
  - Được định nghĩa dưới dạng một kiểu dữ liệu trừu tượng của ngôn ngữ lập trình bậc cao
  - Tiến trình/dòng chỉ có thể truy cập dữ liệu của monitor thông qua các hàm hoặc phương thức của monitor
  - Chỉ một tiến trình được thực hiện trong monitor
- **Trang 74**
  - Tiến trình đang thực hiện trong monitor và bị dừng lại để đợi sự kiện =&gt; trả lại monitor để tiến trình khác dùng
  - Tiến trình chờ đợi sẽ được khôi phục lại từ điểm dừng sau khi điều kiện đang chờ đợi được thỏa mãn
  - =&gt; Sử dụng các biến điều kiện
- **Trang 75**
  - Tiến trình đang ở trong monitor và gọi cwait bị phong tỏa cho tới khi điều kiện x xẩy ra
  - Tiến trình bị xếp vào hàng đợi của biến điều kiện x
  - Monitor được giải phóng và một tiến trình khác sẽ được vào

</details>

### Chương 3

#### 4.6 · Phân trang và đổi địa chỉ

**Yêu cầu của đề.** a) Trình bày phân trang. b) Giải thích ánh xạ. c) Tính số bit địa chỉ logic và đổi 1.000, 2.500, 5.000.

**Bài làm tự luận.**

**a.** Chia không gian logic thành trang và RAM thành các khung bằng kích thước trang. Bảng trang ánh xạ từng trang tới khung, nên các trang của tiến trình không cần nằm liền nhau trong RAM.

**b.** Với địa chỉ logic A và kích thước trang S, `p = A div S`, `d = A mod S`. Tra bảng trang để lấy f nếu mục hợp lệ và hiện diện. Địa chỉ vật lý bằng `f × S + d`.

**c.** Có 4 trang nên số trang dùng 2 bit. Kích thước 2.048 = 2¹¹ byte nên offset dùng 11 bit. Địa chỉ logic dùng **13 bit**. Nếu hỏi thêm địa chỉ vật lý, 32 khung dùng 5 bit, tổng **16 bit**.

| A | Trang p | Offset d | Khung | Kết quả |
|---:|---:|---:|---:|---|
| 1.000 | 0 | 1.000 | 3 | **7.144** |
| 2.500 | 1 | 452 | 0 | **452** |
| 5.000 | 2 | 904 | ô trống | **Lỗi trang nếu trang hợp lệ nhưng chưa hiện diện**. Chưa tính được địa chỉ vật lý. Nếu mục đánh dấu địa chỉ không hợp lệ thì báo lỗi truy cập. |

**Thay số.** Địa chỉ 1.000 = 0 × 2.048 + 1.000. Tra trang 0 được khung 3, nên kết quả là 3 × 2.048 + 1.000 = **7.144**. Địa chỉ 2.500 = 1 × 2.048 + 452, trang 1 ở khung 0 nên kết quả là 0 × 2.048 + 452 = **452**. Địa chỉ 5.000 = 2 × 2.048 + 904. Bảng không cung cấp khung cho trang 2. Nếu đó là trang hợp lệ đang vắng, hệ thống phải xử lý lỗi trang trước khi ánh xạ tiếp.

**Bố trí bit và khung.** Địa chỉ logic gồm hai bit số trang và 11 bit độ lệch. Địa chỉ vật lý thay hai bit số trang bằng năm bit số khung và giữ nguyên 11 bit độ lệch.

| Trang | 0 | 1 | 2 | 3 |
|---|---:|---:|---|---:|
| Khung theo đề | 3 | 0 | ô trống | 5 |

Khung 0 là một khung hợp lệ, vì vậy địa chỉ 2.500 vẫn dịch được thành 452. Ô trống của trang 2 khác với giá trị khung 0.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 30–35](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=30)

- **Trang 30**
  - Bộ nhớ vật lý được chia thành các khối nhỏ, kích thước cố định và bằng nhau gọi là khung trang (page frame)
  - Không gian địa chỉ logic của tiến trình được chia thành những khối gọi là trang (page), có kích thước bằng khung
- **Trang 31**
  - Tiến trình được cấp các khung để chứa các trang của mình.
  - Các trang có thể chứa trong các khung nằm rải rác trong bộ nhớ
- **Trang 32**
  - HDH quản lý việc cấp phát khung cho mỗi tiến trình bằng bảng trang (bảng phân trang): mỗi ô tương ứng với 1 trang và chứa số khung cấp cho trang đó
  - Mỗi tiến trình có bảng trang riêng
  - Duy trì danh sách các khung trống trong MEM
- **Trang 33**
  - Tương tự như phân chương cố định: khung tương tự chương, kích thước và vị trí không thay đổi
  - Tuy nhiên kích thước các phần tương đối nhỏ và các phần cho 1 tiến trình không cần liên tục nhau
  - Không có phân mảnh ngoài
- **Trang 34**
  - Để tính toán địa chỉ hiệu quả, kích thước khung được chọn là lũy thừa của 2
  - Độ dịch (địa chỉ lệch) của địa chỉ so với đầu trang (o)
  - Nếu kích thước trang là 2n. Biểu diễn địa chỉ logic dưới dạng địa chỉ có độ dài (m + n) bit
- **Trang 35**
  - Lấy m bit cao của địa chỉ =&gt; được số thứ tự trang
  - Dựa vào bảng trang, tìm được số thứ tự khung vật lý (k)
  - Địa chỉ vật lý bắt đầu của khung là k*2n

</details>

#### 4.7 · LRU và đồng hồ

**Yêu cầu của đề.** a) Trình bày LRU. b) Trình bày đồng hồ. c) Xác định thứ tự nạp và thay trang bằng cả hai thuật toán.

**Bài làm tự luận.**

**a.** LRU loại trang có lần dùng gần nhất xa nhất trong quá khứ. Mỗi lần truy cập, kể cả hit, cập nhật độ gần đây.

**b.** Đồng hồ dùng bit sử dụng U và con trỏ. Khi truy cập hoặc nạp trang đặt U = 1. Khi cần thay, nếu U = 1 thì đặt 0 và tiến con trỏ. Gặp U = 0 thì thay và tiến con trỏ sang khung sau. Quy ước nạp các khung trống 1–5 theo thứ tự, con trỏ ban đầu ở khung 1. Hit không dịch con trỏ.

**c.** Chuỗi `1,2,3,4,5,3,4,1,6,7,8,7,8,9,7,8,9,5`. Bảng ghi trang bị loại. Vị trí con trỏ là sau bước hiện tại.

| Bước | Trang | LRU | Đồng hồ | Khung đồng hồ 1–5 | Bit U | Con trỏ | Khung LRU 1–5 |
|---:|---:|---|---|---|---|---:|---|
| 1 | 1 | Nạp vào khung trống | Nạp vào khung trống | 1 | 1–––– | 2 | 1 – – – – |
| 2 | 2 | Nạp vào khung trống | Nạp vào khung trống | 1 2 | 11––– | 3 | 1 2 – – – |
| 3 | 3 | Nạp vào khung trống | Nạp vào khung trống | 1 2 3 | 111–– | 4 | 1 2 3 – – |
| 4 | 4 | Nạp vào khung trống | Nạp vào khung trống | 1 2 3 4 | 1111– | 5 | 1 2 3 4 – |
| 5 | 5 | Nạp vào khung trống | Nạp vào khung trống | 1 2 3 4 5 | 11111 | 1 | 1 2 3 4 5 |
| 6 | 3 | Hit | Hit | 1 2 3 4 5 | 11111 | 1 | 1 2 3 4 5 |
| 7 | 4 | Hit | Hit | 1 2 3 4 5 | 11111 | 1 | 1 2 3 4 5 |
| 8 | 1 | Hit | Hit | 1 2 3 4 5 | 11111 | 1 | 1 2 3 4 5 |
| 9 | 6 | 2 | 1 | 6 2 3 4 5 | 10000 | 2 | 1 6 3 4 5 |
| 10 | 7 | 5 | 2 | 6 7 3 4 5 | 11000 | 3 | 1 6 3 4 7 |
| 11 | 8 | 3 | 3 | 6 7 8 4 5 | 11100 | 4 | 1 6 8 4 7 |
| 12 | 7 | Hit | Hit | 6 7 8 4 5 | 11100 | 4 | 1 6 8 4 7 |
| 13 | 8 | Hit | Hit | 6 7 8 4 5 | 11100 | 4 | 1 6 8 4 7 |
| 14 | 9 | 4 | 4 | 6 7 8 9 5 | 11110 | 5 | 1 6 8 9 7 |
| 15 | 7 | Hit | Hit | 6 7 8 9 5 | 11110 | 5 | 1 6 8 9 7 |
| 16 | 8 | Hit | Hit | 6 7 8 9 5 | 11110 | 5 | 1 6 8 9 7 |
| 17 | 9 | Hit | Hit | 6 7 8 9 5 | 11110 | 5 | 1 6 8 9 7 |
| 18 | 5 | 1 | Hit | 6 7 8 9 5 | 11111 | 5 | 5 6 8 9 7 |

**Kết quả.** LRU nạp 1,2,3,4,5 rồi thay **2→6, 5→7, 3→8, 4→9, 1→5**, tổng **10 lỗi trang**. Đồng hồ nạp 1,2,3,4,5 rồi thay **1→6, 2→7, 3→8, 4→9**, tổng **9 lỗi trang**. Lần truy cập 5 cuối cùng là hit với đồng hồ.

**Minh họa quyết định thay trang.** Ngay trước lần nạp 6, thứ tự cũ đến mới theo LRU là 2, 5, 3, 4, 1, nên loại 2. Đồng hồ lúc đó trỏ khung 1 và cả năm bit sử dụng U đều bằng 1. Nó quét một vòng để xóa bit rồi quay lại khung 1, thay trang 1 bằng 6. Sau lần nạp 9, khung 5 vẫn giữ trang 5 trong đồng hồ. LRU đã loại 5 ở lần nạp 7, nên khi tham chiếu 5 lần cuối phải nạp lại.

**Cách đọc bảng.** Mỗi hàng thể hiện trạng thái sau một tham chiếu. Năm lần nạp ban đầu đều tính là lỗi trang dù chưa có trang bị loại. Nếu trạng thái là Hit thì số lỗi không đổi. Vì thế LRU có 5 lần nạp vào khung trống cộng 5 lần thay, còn đồng hồ có 5 lần nạp vào khung trống cộng 4 lần thay.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 57–61, 63](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=57)

- **Trang 57**
  - Trang bị đổi là trang mà thời gian từ lần truy cập cuối cùng đến thời điểm hiện tại là lâu nhất
  - Theo nguyên tắc cục bộ về thời gian, đó chính là trang ít có khả năng sử dụng tới nhất trong tương lai
  - Thực tế LRU cho kết quả tốt gần như phương pháp đổi trang tối ưu
- **Trang 58**
  - Xác định được trang có lần truy cập cuối diễn ra cách thời điểm hiện tại lâu nhất?
  - Mỗi khoản mục của bảng phân trang sẽ có thêm một trường chứa thời gian truy cập trang lần cuối - Là thời gian logic
  - CPU cũng được thêm một bộ đếm thời gian lôgic này
- **Trang 59**
  - Ngăn xếp đặc biệt được sử dụng để chứa các số trang
  - Mỗi khi một trang nhớ được truy cập, số trang sẽ được chuyển lên đỉnh ngăn xếp
  - Đỉnh ngăn xếp sẽ chứa trang được truy cập gần đây nhất
- **Trang 60**
  - Cải tiến FIFO nhằm tránh thay những trang mặc dù đã được nạp vào lâu nhưng vẫn có khả năng sử dụng
  - Mỗi trang được gắn thêm 1 bit sử dụng U
  - Khi trang được truy cập đọc/ ghi: U = 1
- **Trang 61**
  - Khi có nhu cầu đổi trang, HDH kiểm tra trang đang bị trỏ tới
  - Nếu U=0: trang sẽ bị đổi ngay
  - Nếu U=1: đặt U=0 và trỏ sang trang tiếp theo, lặp lại quá trình
- **Trang 63**
  - Thời gian trang được tải vào, thể hiện qua vị trí trang trong danh sách giống như FIFO
  - Gần đây trang có được sử dụng hay không, thể hiện qua bit U
  - Việc kiểm tra thêm bit U tương tự việc cho trang thêm khả năng được giữ trong bộ nhớ

</details>

#### 4.8 · Buddy

**Yêu cầu của đề.** a) Trình bày Buddy. b) So sánh ưu, nhược, điểm giống và khác với phân chương cố định và động. c) Cấp bộ nhớ 1 MB cho A, B, C, D theo thứ tự.

**Bài làm tự luận.**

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

**Điểm giống và khác khi so sánh.** Cả ba cách đều cấp cho tiến trình một vùng liên tục. Buddy giống phân chương cố định ở chỗ dùng các kích thước định trước và có thể dư bên trong, nhưng ranh giới các khối Buddy được tạo hoặc bỏ khi tách và gộp. Buddy giống phân chương động ở chỗ bố cục thay đổi theo yêu cầu, nhưng chỉ gộp hai khối cùng cỡ có chung cha. Phân chương động thông thường có thể gộp hai lỗ trống kề nhau mà không cần chúng cùng cỡ hoặc là buddy.

```text
[0,1024)
├─ [0,512)
│  ├─ [0,256)
│  │  ├─ [0,128)      A
│  │  └─ [128,256)
│  │     ├─ [128,192) D
│  │     └─ [192,256) trống
│  └─ [256,512)      B
└─ [512,1024)
   ├─ [512,768)      C
   └─ [768,1024)     trống
```

**Vì sao chọn khối cho D?** D cần 40 KB nên khối nhỏ nhất hợp lệ là 64 KB. Danh sách trống lúc đó có khối 128 KB ở [128,256) và khối 256 KB ở [768,1024). Chọn khối nhỏ hơn rồi tách đôi. Phần dư của D trong khối cấp là 64 − 40 = 24 KB. Khối [192,256) là buddy của D, có thể gộp nếu D được giải phóng.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Quản lý bộ nhớ, trang 21–25](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf#page=21)

- **Trang 21**
  - Kích thước, số lượng và vị trí chương đều có thể thay đổi
  - Khi có yêu cầu, HDH cấp cho tiến trình 1 chương có kích thước đúng bằng tiến trình đó đang cần.
  - Khi tiến trình kết thúc sẽ tạo vùng trống trong MEM
- **Trang 22**
  - Tránh phân mảnh trong
  - Gây phân mảnh ngoài: dồn những vùng trống nhỏ thành lớn (nén)
  - Sử dụng các chiến lược cấp chương
- **Trang 23**
  - Các chương và khối trống có kích thước là lũy thừa của 2 k (L≤k≤H): 2L: kích thước nhỏ nhất của chương; 2H : kích thước MEM
  - Đầu tiên, toàn bộ không gian nhớ là 2H , yêu cầu cấp vùng nhớ S
  - 2H-1 &lt;S≤ 2H : cấp cả 2H
- **Trang 24**
  - Sau một thời gian xuất hiện các khối trống có kích thước 2k
  - Tạo danh sách móc nối các vùng có cùng kích thước
  - Nếu có 2 khối trống cùng kích thước và kề nhau thì ghép lại thành 1

</details>

### Chương 4

#### 4.9 · Cấp phát liên tiếp và bảng FAT

**Yêu cầu của đề.** a) Trình bày cấp phát liên tiếp và trường hợp nên dùng. b) Mô tả bằng lời cách đọc FAT từ USB. c) Viết C/C++ liệt kê cluster trống và chuỗi cluster của file.

**Bài làm tự luận.**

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

**Nếu đề không cho loại FAT.** Phần b dùng BPB để xác định bố cục và số cluster của vùng dữ liệu. Phần c ở trên có thể dùng nguyên cách duyệt cho FAT12 hoặc FAT32 nếu đổi hàm đọc ô và mốc kết thúc. Đây là đoạn C++ đọc ô theo cả ba định dạng, dùng hàm `le16` phía trên.

```cpp
bool readFatEntry(const void* fat, std::size_t bytes, std::uint32_t cluster,
                  unsigned bits, std::uint32_t& value) {
    const auto p = static_cast<const std::uint8_t*>(fat);
    if (!p) return false;
    const std::uint64_t c = cluster;
    if (bits == 12) {
        const auto i = c + c / 2;
        if (i + 2 > bytes) return false;
        const auto pair = le16(p + i);
        value = (cluster & 1) ? pair >> 4 : pair & 0x0FFF;
        return true;
    }
    if (bits == 16) {
        const auto i = c * 2;
        if (i + 2 > bytes) return false;
        value = le16(p + i);
        return true;
    }
    if (bits == 32) {
        const auto i = c * 4;
        if (i + 4 > bytes) return false;
        value = (std::uint32_t(le16(p + i)) |
                 (std::uint32_t(le16(p + i + 2)) << 16)) & 0x0FFFFFFF;
        return true;
    }
    return false;
}
```

Thay mỗi lần đọc ô trực tiếp bằng `readFatEntry`. Với FAT12, FAT16, FAT32, mốc EOC lần lượt là `0xFF8`, `0xFFF8`, `0x0FFFFFF8`. Giới hạn trên của số cluster dữ liệu phải lấy từ volume và không được đi vào khoảng mã dành riêng tương ứng. Ô trống có giá trị 0 ở cả ba loại.

**Ví dụ vị trí FAT trên USB.** Nếu volume bắt đầu tại sector 2.048 và BPB ghi 1 sector dự phòng, FAT đầu bắt đầu ở sector 2.049 của toàn đĩa. Nếu một bảng FAT dài 9 sector, đọc 9 sector từ vị trí đó. Khi đầu vào là ảnh riêng của volume, cùng bảng đó bắt đầu ở sector tương đối 1. Hai cách chỉ khác gốc của phép tính.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 39–41, 81–87](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=39)

- **Trang 39**
  - Mỗi file được cấp phát 1 khoảng không gian gồm các khối liên tiếp trên đĩa
  - Vị trí file trên đĩa được xác định bởi vị trí khối đầu tiên và độ dài (số khối) mà file đó chiếm
  - Khi có yêu cầu cấp phát, HDH sẽ chọn 1 vùng trống có số lượng khối đủ cấp cho file đó
- **Trang 41**
  - Ưu điểm:    1. Cấp phát các khối liên tiếp (tt)
  - Cho phép truy cập trực tiếp và tuần tự
  - Đơn giản, tốc độ cao do tiết kiệm thời gian di chuyển đầu từ khi đọc các khối của file
- **Trang 81**
  - Đơn vị tổ chức trong hệ thống file FAT là khối logic.
  - Đơn vị cấp phát không gian trên đĩa (khối logic) là các cluster. Mà mỗi cluster chứa một số lượng sector bằng lũy thừa của 2.
- **Trang 82**
  - FAT: bảng chỉ số quản lý cấp phát khối cho file. Do thông tin vùng này rất quan trọng nên HDH thường duy trì hai bảng FAT, trong đó một bảng là bản sao của bảng kia. Số lượng FAT có thể thay đổi và được ghi ở Boot sector.
  - Thư mục gốc ROOT: vùng này chứa các thư mục gốc, tức là thư mục trên cùng của đĩa. Kích thước vùng này bằng số lượng tối đa khoản mục trong thư mục gốc và được ghi trong boot sector. FAT32 không dùng vùng này mà lưu trữ thư mục gốc như các file trong thư mục thông thường.
- **Trang 86**
  - Các khối thuộc cùng 1 file được liên kết thành 1 danh sách
  - Con trỏ được chứa trong ô tương ứng của bảng FAT
- **Trang 87**
  - Cluster đầu tiên của vùng dữ liệu được đánh STT là 2
  - 2 ô đầu tiên của bảng FAT không dùng để quản lý cluster

</details>

#### 4.10 · FAT, ROOT và đọc khoản mục FAT16

**Yêu cầu của đề.** a) Trình bày cấp phát theo danh sách trên bảng chỉ số. b) Mô tả bằng lời cách đọc ROOT FAT16 từ USB. c) Viết C/C++ in tên, độ dài file và tìm cluster đầu theo tên.

**Bài làm tự luận.**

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

**Giải thích trình tự xử lý từng mục.** Trước tiên kiểm tra dấu hết và mục đã xóa để tránh đọc tên rác. Sau đó kiểm tra thuộc tính để lọc danh sách file thông thường. Đọc tên và phần mở rộng trước khi so khớp, lấy độ dài file ở offset 28, còn offset 26 dùng riêng cho cluster đầu. Tìm một file theo tên và liệt kê tất cả file là hai yêu cầu, nên hàm tiếp tục duyệt ngay cả sau khi tìm thấy tên.

<details>
<summary>Đối chiếu slide</summary>

**Ý trích từ slide.** [Hệ thống file, trang 48–49, 81–83, 88–89](1058153484-Slide-2-He-Thong-File%20%281%29.pdf#page=48)

- **Trang 48**
  - Bảng chỉ số: mỗi ô của bảng ứng với 1 khối của đĩa
  - Con trỏ tới khối tiếp theo của file được chứa trong ô tương ứng của bảng
  - Mỗi đĩa logic có 1 bảng chỉ số được lưu ở vị trí xác định
- **Trang 81**
  - Đơn vị tổ chức trong hệ thống file FAT là khối logic.
  - Đơn vị cấp phát không gian trên đĩa (khối logic) là các cluster. Mà mỗi cluster chứa một số lượng sector bằng lũy thừa của 2.
- **Trang 82**
  - FAT: bảng chỉ số quản lý cấp phát khối cho file. Do thông tin vùng này rất quan trọng nên HDH thường duy trì hai bảng FAT, trong đó một bảng là bản sao của bảng kia. Số lượng FAT có thể thay đổi và được ghi ở Boot sector.
  - Thư mục gốc ROOT: vùng này chứa các thư mục gốc, tức là thư mục trên cùng của đĩa. Kích thước vùng này bằng số lượng tối đa khoản mục trong thư mục gốc và được ghi trong boot sector. FAT32 không dùng vùng này mà lưu trữ thư mục gốc như các file trong thư mục thông thường.
- **Trang 88**
  - Mỗi thư mục được lưu trong bảng thư mục, thực chất là 1 file đặc biệt chứa các khoản mục của thư mục
  - Mỗi khoản mục chứa thông tin về một file hoặc thư mục con của thư mục đang xét

</details>

