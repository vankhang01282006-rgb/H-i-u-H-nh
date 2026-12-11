# Tóm tắt Chương 4 · Quản lý tiến trình

Theo PDF **4. Quan ly tien trinh_2.pdf**, trang 4–101. Trong ngân hàng đề, chủ đề này nằm ở **Chương 2**. Số trang dưới đây theo PDF.

## I. Tiến trình và quản lý tiến trình · Trang 4–14

- **Chương trình** là mã và dữ liệu tĩnh. **Tiến trình** là một thể hiện của chương trình đang thực thi, có trạng thái, ngữ cảnh CPU và tài nguyên được cấp. Hai tiến trình có thể dùng cùng mã mà có PID và trạng thái riêng.
- **Năm trạng thái.** Mới → sẵn sàng khi được tiếp nhận. Sẵn sàng → chạy khi bộ điều độ cấp CPU. Chạy → sẵn sàng khi bị thu hồi CPU. Chạy → chờ khi đợi I/O hoặc sự kiện. Chờ → sẵn sàng khi sự kiện hoàn tất. Chạy → kết thúc khi thoát hoặc bị chấm dứt.
- **PCB** lưu PID, trạng thái, PC, thanh ghi, thông tin điều độ, quản lý bộ nhớ, thống kê và tài nguyên I/O. HĐH dùng bảng tiến trình để quản lý PCB và dùng các hàng đợi hoặc danh sách để theo dõi tiến trình sẵn sàng, tiến trình chờ.
- **Thao tác.** Tạo mới, kết thúc, tạm đình chỉ, khôi phục và chuyển đổi. Khi tạo, cấp PID, PCB, thiết lập không gian địa chỉ, tài nguyên và ngữ cảnh ban đầu. Tiến trình kết thúc khi hoàn thành, tự báo lỗi, gặp lỗi nghiêm trọng hoặc bị chấm dứt theo quyền.
- **Chuyển ngữ cảnh.** Lưu thông tin CPU của tiến trình cũ, cập nhật trạng thái/PCB và hàng đợi, chọn tiến trình mới, khôi phục ngữ cảnh và chuyển ánh xạ địa chỉ khi cần. Nếu xử lý ngắt xong rồi quay lại cùng tiến trình, chỉ cần bảo toàn phần ngữ cảnh mà trình xử lý có thể đổi. Chuyển tiến trình có chi phí thời gian.

## II. Luồng thực hiện · Trang 15–28

**Thread** là luồng thực thi có PC, thanh ghi, stack và trạng thái riêng. Các luồng cùng tiến trình chia sẻ mã, dữ liệu, heap, không gian địa chỉ và tài nguyên như file đang mở. Ví dụ, một luồng xử lý giao diện trong khi luồng khác tải dữ liệu. Ưu điểm là tăng khả năng đáp ứng, chia sẻ tài nguyên thuận tiện, tạo/chuyển luồng thường rẻ hơn tiến trình và có thể tận dụng đa lõi. Dữ liệu chung cần đồng bộ.

| Mô hình | Cách quản lý | Đánh đổi |
|---|---|---|
| Nhiều–một | Thư viện quản lý nhiều luồng người dùng trên một luồng nhân. | Chuyển luồng nhẹ. Một lời gọi chặn có thể chặn cả nhóm và không chạy song song trên nhiều lõi. |
| Một–một | Mỗi luồng người dùng tương ứng một luồng nhân. | Nhân lập lịch độc lập và hỗ trợ song song, nhưng tăng chi phí quản lý. |
| Nhiều–nhiều | Thư viện ánh xạ nhiều luồng người dùng lên một tập luồng nhân. | Cân bằng khả năng song song và số luồng nhân, triển khai phức tạp hơn. |

## III. Điều độ tiến trình · Trang 29–46

**Điều độ dài hạn** quyết định công việc nào được nhận vào hệ thống. **Điều độ ngắn hạn** chọn tiến trình hoặc luồng sẵn sàng để cấp CPU. Điều độ **có phân phối lại** có thể thu hồi CPU, ví dụ khi hết lượng tử. Loại **không phân phối lại** chờ thực thể kết thúc burst, bị chặn hoặc tự nhường.

Tiêu chí gồm mức sử dụng CPU, thông lượng, thời gian quay vòng, chờ và phản hồi. Gọi A là thời điểm đến, B là thời lượng CPU, S là lúc bắt đầu chạy lần đầu, C là lúc hoàn thành. Với mỗi tiến trình chỉ có một CPU burst trong bài:

- Quay vòng = C − A.
- Chờ = C − A − B.
- Phản hồi = S − A.
- Chờ trung bình = tổng thời gian chờ chia số tiến trình.

| Thuật toán | Chọn ai? | Điểm cần nhớ |
|---|---|---|
| FCFS | Ai đến trước chạy trước. | Đơn giản. Tiến trình ngắn có thể mắc sau tiến trình dài. |
| RR | Hàng FIFO, mỗi lượt tối đa q. Hết q mà chưa xong thì về cuối hàng. | q quá nhỏ làm tăng chi phí chuyển. q đủ lớn khiến RR gần FCFS. |
| SPF/SJF | Trong nhóm đã đến, chọn burst ngắn nhất. | Không thu hồi CPU. Cần biết hoặc dự đoán burst. |
| SRTF | Chọn thời gian CPU còn lại ngắn nhất. | Tính lại khi tiến trình mới đến. Có thể thu hồi CPU. |
| Mức ưu tiên | Chọn ưu tiên cao nhất, dùng FCFS khi bằng nhau theo slide. | Có thể có hoặc không phân phối lại. Aging giúp giảm đói. |

**Cách làm bài.** Ghi A, B và ưu tiên theo đề. Vẽ Gantt, ghi C từng tiến trình rồi lập bảng W. Với SRTF, chỉ so các tiến trình đã đến và so **thời gian còn lại**. Ghi rõ quy ước phá hòa nếu đề không cho.

## IV. Đồng bộ các tiến trình đồng thời · Trang 47–79

- **Ba dạng tương tác.** Tiến trình độc lập cạnh tranh thiết bị hoặc CPU. Tiến trình hợp tác qua tài nguyên chung có thể mất cập nhật nếu truy cập đồng thời. Tiến trình hợp tác qua thông điệp phải xử lý thứ tự gửi/nhận, bộ đệm và chờ.
- **Đoạn nguy hiểm** là phần mã truy cập trạng thái chung cần bảo vệ. Ba yêu cầu là **loại trừ tương hỗ**, **tiến triển** và **chờ đợi có giới hạn**.
- **Peterson cho hai tiến trình.** Với i và j, đặt `flag[i] = true; turn = j`, chờ khi `flag[j] && turn == j`, vào đoạn nguy hiểm rồi đặt `flag[i] = false`. Nếu tranh nhau, turn chọn bên được vào. Giải pháp dùng chờ bận, và chứng minh dựa trên đọc/ghi nguyên tử theo thứ tự bộ nhớ phù hợp.
- **Phần cứng.** Cấm ngắt trên một lõi có thể bảo vệ đoạn nhân rất ngắn. Nó không ngăn lõi khác. Với Test-and-Set, thao tác nguyên tử đặt khóa và trả giá trị cũ. Chỉ bên đọc được giá trị cũ false lấy được khóa. Khi ra phải nhả khóa. Khóa quay có chờ bận và có thể gây đói.
- **Semaphore.** `wait` và `signal` nguyên tử. Dùng semaphore nhị phân để bảo vệ đoạn nguy hiểm và semaphore đếm để theo dõi số đơn vị tài nguyên. Với đệm N ô, khởi tạo `empty=N, full=0, mutex=1`.
- **Sản xuất–tiêu dùng.** Bên sản xuất thực hiện `wait(empty) → wait(mutex) → thêm → signal(mutex) → signal(full)`. Bên tiêu dùng thực hiện `wait(full) → wait(mutex) → lấy → signal(mutex) → signal(empty)`. Chờ ô trống hoặc mục có sẵn trước khi giữ mutex để bên kia vẫn có thể đổi trạng thái đệm.
- **Monitor.** Đóng gói dữ liệu và thủ tục, mỗi lúc một luồng thực thi trong monitor. `wait` nhả khóa khi ngủ và lấy lại trước khi tiếp tục. Với đệm hữu hạn, dùng `notFull` và `notEmpty`, kiểm tra điều kiện đệm bằng `while` sau khi thức dậy.
- **Triết gia ăn cơm.** Nếu ai cũng giữ một đũa rồi chờ đũa kế tiếp thì có thể bế tắc. Cách tránh gồm cấp cả hai đũa như một thao tác được bảo vệ, lấy theo thứ tự bất đối xứng hoặc dùng semaphore `table=4` cho 5 người. Tránh bế tắc chưa bảo đảm tránh đói.

## V. Bế tắc · Trang 80–98

Bế tắc xảy ra khi các tiến trình trong nhóm chờ tài nguyên hoặc sự kiện mà chỉ tiến trình khác trong nhóm có thể giải phóng hoặc gây ra. Bốn điều kiện cần xuất hiện đồng thời là **loại trừ tương hỗ, giữ và chờ, không thu hồi cưỡng bức, chờ vòng**. Với một thể hiện mỗi loại tài nguyên, chu trình trong đồ thị cấp phát cho thấy bế tắc. Với nhiều thể hiện, chu trình riêng lẻ chưa đủ để kết luận.

| Cách xử lý | Nội dung |
|---|---|
| Ngăn ngừa | Phá ít nhất một điều kiện. Ví dụ áp thứ tự tài nguyên và buộc các tiến trình lấy theo thứ tự tăng dần để loại chờ vòng. |
| Phòng tránh | Cấp nếu sau khi thử cấp hệ thống vẫn ở trạng thái an toàn. Trạng thái không an toàn có nguy cơ dẫn đến bế tắc. |
| Phát hiện | Cho cấp phát, rồi kiểm tra vòng chờ hoặc kiểm tra tiến trình nào có thể hoàn tất với tài nguyên hiện có. |
| Phục hồi | Chấm dứt tiến trình, hoặc thu hồi tài nguyên và quay lui khi khả thi. Khi chọn nạn nhân, cân nhắc công việc đã làm, chi phí hoàn tác và tránh chọn lặp một tiến trình. |

**Thuật toán người cho vay (Banker).** Tính `Need = Max − Allocation`. Kiểm tra yêu cầu không vượt Need và Available. Cấp thử, lấy `Work = Available` sau khi cấp. Tìm tiến trình chưa đánh dấu có `Need ≤ Work` theo từng thành phần, giả sử nó hoàn thành rồi cộng `Allocation` của nó vào Work. Nếu đánh dấu được tất cả, có chuỗi an toàn và có thể chấp nhận yêu cầu. Nếu không, hủy cấp thử và cho chờ. Kiểm tra phát hiện bế tắc dùng nhu cầu **đang yêu cầu** để tìm tiến trình có thể tiếp tục, thay cho nhu cầu tối đa còn lại của Banker.

## Bài kiểm tra cuối slide · Trang 99–101

### Trang 99 · Ưu tiên, SPF và SRTF

P1–P4 có thời điểm đến **0, 2, 4, 5**, burst **10, 8, 5, 3**, ưu tiên **1, 3, 2, 2**. Số nhỏ ưu tiên cao. Giữ tiến trình đang chạy nếu SRTF hòa, không tính chi phí chuyển.

| Thuật toán | Biểu đồ Gantt | Chờ P1, P2, P3, P4 | Chờ trung bình |
|---|---|---|---:|
| Ưu tiên không phân phối lại | 0–10 P1, 10–15 P3, 15–18 P4, 18–26 P2 | 0, 16, 6, 10 | 32/4 = **8** |
| SPF/SJF | 0–10 P1, 10–13 P4, 13–18 P3, 18–26 P2 | 0, 16, 9, 5 | 30/4 = **7,5** |
| SRTF | 0–4 P1, 4–5 P3, 5–8 P4, 8–12 P3, 12–18 P1, 18–26 P2 | 8, 16, 3, 0 | 27/4 = **6,75** |

Với SRTF, lúc 2 P1 còn 8, bằng P2 nên giữ P1. Lúc 4 P1 còn 6 còn P3 cần 5 nên đổi sang P3. Lúc 5 P3 còn 4 còn P4 cần 3 nên đổi sang P4. Ví dụ, P1 hoàn thành lúc 18, nên chờ (18 − 0 − 10 = 8).

### Trang 100 · Ôn lại bộ nhớ

Có 5 khung. Chuỗi tham chiếu **1, 2, 3, 4, 2, 1, 5, 6, 2, 1, 2, 3, 7, 6, 3, 2, 1, 2, 3, 6**. Đồng hồ bắt đầu ở khung đầu, nạp hoặc truy cập đặt R = 1, hit giữ con trỏ, thay xong chuyển sang khung sau. Số trong cột kết quả là trang bị thay.

| Bước | Trang | LRU | Đồng hồ |
|---:|---:|---|---|
| 1 | 1 | nạp | nạp |
| 2 | 2 | nạp | nạp |
| 3 | 3 | nạp | nạp |
| 4 | 4 | nạp | nạp |
| 5 | 2 | hit | hit |
| 6 | 1 | hit | hit |
| 7 | 5 | nạp | nạp |
| 8 | 6 | 3 | 1 |
| 9 | 2 | hit | hit |
| 10 | 1 | hit | 3 |
| 11 | 2 | hit | hit |
| 12 | 3 | 4 | 4 |
| 13 | 7 | 5 | 5 |
| 14 | 6 | hit | hit |
| 15 | 3 | hit | hit |
| 16 | 2 | hit | hit |
| 17 | 1 | hit | hit |
| 18 | 2 | hit | hit |
| 19 | 3 | hit | hit |
| 20 | 6 | hit | hit |

LRU có **8 lỗi trang**, đồng hồ có **9 lỗi trang** theo quy ước trên. Khi nạp trang 6, LRU bỏ trang 3 vì lâu nhất chưa dùng. Đồng hồ xóa bit cả vòng rồi bỏ trang 1 ở khung đầu.

**Đổi địa chỉ.** 3.500 = 1 × 2.048 + 1.452. Trang 1 ở khung 5, nên địa chỉ vật lý = 5 × 2.048 + 1.452 = **11.692**. Với 5.060 = 2 × 2.048 + 964, mục trang 2 để trống. Nếu trang hợp lệ nhưng chưa hiện diện thì phát sinh lỗi trang và chưa tính được địa chỉ vật lý.

### Trang 101 · Test-and-Set và Banker

**Triết gia.** Dùng một khóa Test-and-Set chung, giữ từ trước khi lấy hai đũa tới sau khi trả cả hai. Hai người không thể cùng giữ khóa. Người giữ đã có quyền lấy cả hai đũa nên không phải chờ một khóa đũa khác. Theo giả thiết người giữ được chạy tiếp và nhả khóa, không tạo chờ vòng. Vẫn có thể đói vì khóa không bảo đảm thứ tự giành lượt. Cách này giảm song song vì chỉ một người ăn mỗi lúc.

**Banker.** P2 xin `(0,1,2)`, không vượt Need của P2 `(1,2,2)` hoặc Available `(3,3,4)`. Sau khi cấp thử, Work = `(3,2,2)`, Need mới của P2 = `(1,1,0)` và Allocation mới = `(2,1,2)`. Có thể cho hoàn thành theo thứ tự sau:

| Tiến trình hoàn thành | Need trước khi chạy | Work sau khi trả tài nguyên |
|---|---|---|
| P2 | (1,1,0) | (5,3,4) |
| P4 | (0,1,1) | (7,4,5) |
| P1 | (7,4,3) | (7,5,5) |
| P3 | (6,0,0) | (10,5,7) |

Tại từng bước, Need không vượt Work trước khi chạy. Chuỗi **P2 → P4 → P1 → P3** an toàn, nên **chấp nhận yêu cầu P2**.

[Lời giải ngân hàng đề · xem Chương 2 của ngân hàng](loi-giai-ngan-hang-he-dieu-hanh.md)
