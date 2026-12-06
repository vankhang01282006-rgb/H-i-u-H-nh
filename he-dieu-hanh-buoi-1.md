# Hệ điều hành buổi 1 · 6/12/2026

Sau buổi này, bạn cần tự viết được câu trả lời về hai chức năng của hệ điều hành và tự đổi được một địa chỉ logic sang địa chỉ vật lý. Tài liệu dưới đây có đủ lý thuyết và bài tập để học ngay trên GitHub.

## 25 phút · Hệ điều hành là gì?

**Hệ điều hành (HĐH)** là phần mềm hệ thống làm trung gian giữa người dùng, chương trình ứng dụng và phần cứng. Hai chức năng cơ bản là **quản lý tài nguyên** và **quản lý việc thực hiện chương trình**.

| Chức năng | Hiểu đơn giản | Ví dụ khi mở trình duyệt |
|---|---|---|
| Quản lý tài nguyên | Theo dõi, cấp phát và bảo vệ CPU, RAM, ổ đĩa và thiết bị vào/ra. | HĐH cấp bộ nhớ cho trình duyệt và kiểm soát quyền truy cập vùng nhớ của các chương trình khác. |
| Quản lý việc thực hiện chương trình | Tạo môi trường để chương trình chạy, điều phối việc thực thi và thu hồi tài nguyên khi kết thúc. | HĐH tạo tiến trình, chuẩn bị không gian địa chỉ và lập lịch để tiến trình được chạy trên CPU. |

**Chương trình** là tập lệnh có thể lưu trên đĩa. **Tiến trình** là một thể hiện đang thực thi của chương trình và có trạng thái cùng tài nguyên đi kèm.

**Câu tự luận:** Trình bày khái niệm HĐH và phân tích hai chức năng cơ bản. Tự viết theo thứ tự **định nghĩa → giải thích từng chức năng → ví dụ**.

## 20 phút · Các dịch vụ của hệ điều hành

| Dịch vụ | Ví dụ |
|---|---|
| Tải và chạy chương trình | Mở trình duyệt. |
| Giao diện người dùng | Bấm biểu tượng hoặc nhập lệnh để chạy ứng dụng. |
| Làm việc với hệ thống file | Tạo, mở, đọc, ghi hoặc xóa tệp. |
| Thao tác vào/ra | Gửi tài liệu tới máy in. |
| Cấp phát tài nguyên | Cấp thời gian CPU và RAM cho ứng dụng. |
| Bảo vệ và kiểm soát truy cập | Kiểm tra quyền khi người dùng mở một tệp. |

Che bảng rồi kể **ba dịch vụ, mỗi dịch vụ kèm một ví dụ**.

## 55 phút · Phân trang bộ nhớ

- **Trang (page)** là một khối trong không gian địa chỉ logic của tiến trình.
- **Khung trang (frame)** là một khối trong bộ nhớ vật lý. Kích thước khung bằng kích thước trang.
- **Bảng trang** cho biết mỗi trang đang nằm ở khung nào. Các trang liên tiếp có thể nằm ở những khung rải rác trong RAM.
- **Độ lệch** là vị trí của byte tính từ đầu trang hoặc đầu khung. Nó giữ nguyên khi đổi địa chỉ.

### Cách giải bài đổi địa chỉ

Gọi `A` là địa chỉ logic và `S` là kích thước trang tính theo byte. Bài này dùng số trang và số khung bắt đầu từ 0.

1. Chia `A` cho `S`. **Thương nguyên** là số trang `p`, **số dư** là độ lệch `d`.
2. Tra bảng trang tại `p` để lấy số khung `f`.
3. Tính **địa chỉ vật lý** bằng `f × S + d`.

Nếu đề cho kích thước trang là `2^n` byte, **n bit thấp** của địa chỉ là độ lệch. Các bit còn lại biểu diễn số trang trong địa chỉ logic hoặc số khung trong địa chỉ vật lý.

**Ví dụ.** Trang có kích thước 1.024 byte. Địa chỉ logic là 1.502. Bảng trang cho biết trang 1 nằm ở khung 3.

- `1502 = 1 × 1024 + 478` nên số trang là **1** và độ lệch là **478**.
- Tra bảng, trang **1** nằm ở khung **3**.
- Địa chỉ vật lý là `3 × 1024 + 478 = 3550`.

**Ý lý thuyết dễ gặp.** Phân trang tránh phân mảnh ngoài khi cấp phát theo khung, nhưng có thể có phân mảnh trong. Ví dụ, tiến trình dùng 2.500 byte cần 3 trang kích thước 1.024 byte. Trang cuối dùng 452 byte, còn thừa **572 byte**. Trang nhỏ có thể giảm phần thừa, đồng thời làm tăng số mục trong bảng trang.

## 20 phút · Tự kiểm tra

1. HĐH làm gì khi bạn mở một ứng dụng? Viết 3–5 dòng và nêu cả hai chức năng.
2. Với trang 1.024 byte, địa chỉ logic 2.500 và bảng trang ghi trang 2 nằm ở khung 5, tìm số trang, độ lệch và địa chỉ vật lý.

<details>
<summary>Đáp án tự kiểm tra</summary>

1. HĐH tạo tiến trình và sắp lịch để tiến trình được chạy. Nó cấp phát và bảo vệ tài nguyên như RAM, CPU và thiết bị vào/ra, đồng thời thu hồi tài nguyên khi tiến trình kết thúc.
2. `2500 = 2 × 1024 + 452`. Số trang **2**, độ lệch **452**, số khung **5**. Địa chỉ vật lý `5 × 1024 + 452 = 5572`.

</details>

## 3 giờ còn lại · Luyện để thi tự luận

| Thời lượng | Việc cần làm |
|---|---|
| 1 giờ | Tự giải hai bài dưới đây. Mỗi bài viết riêng bước chia, tra bảng trang và tính địa chỉ vật lý. |
| 1 giờ | So đáp án, tìm bước sai rồi giải lại từ đầu. Thử đổi địa chỉ logic thành đúng bội số của kích thước trang để kiểm tra trường hợp độ lệch bằng 0. |
| 1 giờ | Viết lại câu tự luận về hai chức năng của HĐH và câu so sánh trang với khung. Tự chấm theo định nghĩa, ý giải thích và ví dụ. Ghi lại những lỗi cần xem vào buổi sau. |

- **Bài A.** Trang 512 byte, địa chỉ logic 1.380, trang 2 nằm ở khung 7. Tìm địa chỉ vật lý.
- **Bài B.** Trang 2.048 byte, địa chỉ logic 4.096, trang 2 nằm ở khung 4. Tìm địa chỉ vật lý.

<details>
<summary>Đáp án bài A và B</summary>

- **A.** Trang 2, độ lệch 356. Địa chỉ vật lý `7 × 512 + 356 = 3940`.
- **B.** Trang 2, độ lệch 0. Địa chỉ vật lý `4 × 2048 + 0 = 8192`.

</details>

Nguồn đối chiếu gồm Chương 1 trang 9–20 và Chương 3 trang 30–38. [Slide Chương 1](807712513-H%E1%BB%87-%C4%91i%E1%BB%81u-hanh%20%281%29.pdf) · [Slide Chương 3](3.%20Quan%20ly%20bo%20nho%20%281%29.pdf) · [Lịch ôn tháng 12](lich-on-thi-thang-12-2026.md)
