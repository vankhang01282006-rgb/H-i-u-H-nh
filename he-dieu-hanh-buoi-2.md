# Hệ điều hành buổi 2 · Chương 2 — Hệ thống file

**07/12/2026 · 5 giờ.** Học theo chín mục của slide. Các câu tự luận được đặt ngay sau phần kiến thức liên quan, kèm số trang để đối chiếu.

| Thời lượng | Việc cần làm |
|---|---|
| 70 phút | Mục I–IV. Học file, truy cập, thao tác và thư mục. Vẽ bốn cấu trúc thư mục rồi tự trả lời các câu trang 7–35. |
| 65 phút | Mục V. Vẽ đủ bốn kiểu cấp phát và chỉ ra nơi lưu con trỏ trong từng kiểu. |
| 55 phút | Mục VI–VIII. Luyện bảng bit, tính toàn vẹn, giao tác và ACL. |
| 90 phút | Mục IX. Tính vị trí ROOT, duyệt chuỗi cluster và làm các bài FAT16. |
| 20 phút | Gấp tài liệu, viết một câu so sánh cấp phát và làm lại một bài FAT16. |

## I. Các khái niệm · Trang 4–8

**File** là tập hợp thông tin liên quan, được đặt tên và lưu trên bộ nhớ ngoài. Các thuộc tính thường gồm tên, kiểu, kích thước, người tạo hoặc chủ sở hữu, quyền, thời điểm tạo/sửa/truy cập và vị trí lưu dữ liệu. Hệ thống file quản lý cả nội dung lẫn thông tin mô tả.

**Trang 7, câu 1. Khái niệm file có lợi gì? Khi đặt tên cần chú ý gì?** File cho phép dùng tên để tìm, tổ chức, chia sẻ và bảo vệ thông tin. Ứng dụng có thể đọc/ghi qua giao diện chung mà không cần tự tìm khối vật lý. Quy tắc tên phụ thuộc HĐH và hệ thống file. Cần xét độ dài, phần mở rộng, phân biệt hoa thường, dấu cách, ký tự và tên dành riêng. Ví dụ, DOS cổ dùng dạng 8.3. Linux thường phân biệt hoa thường. Nếu dùng dấu cách trong shell, đặt tên trong dấu ngoặc kép hoặc thoát ký tự khi gõ lệnh.

**Trang 7, câu 2. HĐH có cần hỗ trợ cấu trúc file không? Vì sao?** Hỗ trợ riêng từng cấu trúc có thể giúp ứng dụng thao tác dễ hơn và cho HĐH kiểm soát định dạng, nhưng tăng kích thước và giảm tính linh hoạt. Nhiều hệ thống phổ biến cung cấp file thường dưới dạng dãy byte. Ứng dụng tự giải mã cấu trúc của ảnh, bảng tính hoặc bản ghi CSDL.

## II. Các phương pháp truy cập file · Trang 9–12

**Trang 12. Trình bày các phương pháp truy cập file.**

| Phương pháp | Cơ chế | Ví dụ |
|---|---|---|
| Tuần tự | Đọc theo thứ tự từ vị trí hiện tại. Muốn đến phần sau thường phải đi qua phần trước. | Đọc log từng dòng. |
| Trực tiếp | Chọn vị trí byte, khối hoặc số thứ tự bản ghi rồi truy cập tại đó. | Nhảy đến bản ghi thứ 20 khi bản ghi có kích thước cố định. |
| Dựa trên chỉ số | Tra khóa trong chỉ mục để lấy con trỏ hoặc vị trí, rồi truy cập bản ghi. | Tra mã sinh viên để lấy bản ghi. |

## III. Các thao tác với file · Trang 13–15

**Trang 15. Nêu thao tác cơ bản. Hệ thống file có nhất thiết phải có thao tác mở file không?**

- **Tạo** khoản mục thư mục và khởi tạo thuộc tính. **Xóa** bỏ khoản mục, giải phóng khối khi không còn tham chiếu cần giữ.
- **Mở** xác định file từ tên, kiểm tra quyền, chuẩn bị thông tin trong bảng file mở và trả định danh cho các thao tác sau. **Đóng** giải phóng định danh và trạng thái liên quan khi không dùng nữa.
- **Đọc** lấy dữ liệu, **ghi** thêm hoặc sửa dữ liệu. Cách truy cập trực tiếp có thể dùng thao tác đổi vị trí đọc/ghi.

Về thiết kế, hệ thống có thể cung cấp lệnh đọc/ghi nhận đường dẫn mỗi lần và tự thực hiện các bước tìm kiếm, kiểm tra quyền bên trong. Thao tác mở riêng giúp tái sử dụng kết quả tra cứu, lưu quyền và vị trí hiện tại. Với giao diện dùng định danh file, ứng dụng phải mở trước khi dùng định danh đó.

## IV. Thư mục · Trang 17–35

### 1. Khái niệm và hai cách lưu thuộc tính · Trang 17–18

Một đĩa vật lý có thể được chia thành nhiều **đĩa logic** để quản lý. Ví dụ, một ổ cứng PC có thể chứa các volume `C:`, `D:` và `E:`. Mỗi hệ thống file dùng thư mục để tổ chức và tìm các file trên volume.

Có thể hình dung **thư mục** là bảng các **khoản mục**. Mỗi khoản mục liên kết một tên với một file hoặc thư mục con. Khoản mục có thể chứa kích thước, kiểu, vị trí và thuộc tính khác, hoặc trỏ đến nơi lưu thông tin đó.

| Cách tổ chức trên slide | Khoản mục thư mục chứa gì? | Hệ quả |
|---|---|---|
| Lưu toàn bộ thuộc tính trong khoản mục | Tên, kiểu, kích thước, vị trí và các thuộc tính khác. Phần lưu nội dung file chứa dữ liệu. | Tra được thuộc tính ngay từ khoản mục, nhưng khoản mục và thư mục lớn hơn. |
| Lưu thông tin tối thiểu trong khoản mục | Tên và thông tin đủ để tìm đối tượng. Phần thuộc tính còn lại được lưu bên ngoài thư mục. | Khoản mục gọn hơn. Có thể phải đọc thêm vị trí được tham chiếu để lấy đủ thuộc tính. |

Sơ đồ trang 18 minh họa cách thứ hai bằng việc đặt thuộc tính cùng dữ liệu. Ví dụ Ext2 ở trang 34 dùng một cách triển khai khác của cùng ý tưởng tách thông tin: khoản mục chứa tên và số inode, còn inode chứa thuộc tính và tham chiếu tới các khối dữ liệu.

### 2. Sáu thao tác với thư mục · Trang 19–21

| Thao tác | HĐH làm gì? |
|---|---|
| **Mở file** | Tra tên trong thư mục để lấy khoản mục. Đọc thuộc tính và vị trí dữ liệu, theo con trỏ đến cấu trúc metadata nếu cần, rồi chuẩn bị thông tin trong bảng file đang mở. |
| **Tìm kiếm file** | Tra tên trong thư mục và trả về khoản mục tương ứng nếu có. |
| **Tạo file** | Kiểm tra tên chưa tồn tại trong thư mục đích, tạo khoản mục và gắn thuộc tính ban đầu. |
| **Xóa file** | Bỏ khoản mục tương ứng khỏi thư mục. Hệ thống thu hồi dữ liệu khi không còn liên kết hoặc tiến trình giữ file, tùy cơ chế hệ thống file. |
| **Duyệt thư mục** | Liệt kê file, thư mục con và các thông tin có thể lấy từ khoản mục. |
| **Đổi tên file** | Cập nhật tên trong thư mục. Với đổi tên trong cùng thư mục, các khối dữ liệu thường giữ nguyên vị trí. |

**Đáp án trang 21. Trình bày khái niệm thư mục và các thao tác với thư mục.** Thư mục là cấu trúc gồm các khoản mục liên kết tên với thông tin của file hoặc thư mục con. Khoản mục có thể chứa thuộc tính trực tiếp hoặc tham chiếu đến nơi lưu thuộc tính. Sáu thao tác là mở file, tìm kiếm, tạo, xóa, duyệt và đổi tên. Khi mở file, HĐH tra khoản mục, lấy thuộc tính và vị trí dữ liệu rồi chuẩn bị trạng thái cho các lần đọc/ghi sau.

### 3. Bốn cấu trúc hệ thống thư mục · Trang 22–26

| Cấu trúc | Cách tổ chức và tra cứu | Ưu điểm và hạn chế |
|---|---|---|
| **Một mức** | Một thư mục duy nhất chứa toàn bộ file. Mọi tên nằm trong cùng phạm vi. | Đơn giản. Tên phải duy nhất và việc tìm, phân nhóm khó dần khi số file tăng. |
| **Hai mức** | Thư mục chính dẫn đến **UFD (User File Directory)** của mỗi người dùng. Khi truy cập file riêng, hệ thống tìm trong UFD tương ứng. | Hai người dùng có thể đặt cùng tên. Cô lập file theo người dùng. Chia sẻ khó hơn và nếu chép file vào từng UFD thì tốn dung lượng. |
| **Dạng cây** | Có thư mục gốc. Thư mục con có thể chứa file và thư mục cấp dưới. Đây là cấu trúc phân cấp, mỗi nút ngoài gốc có một cha trong mô hình cây. | Tổ chức được nhiều cấp, tên chỉ cần duy nhất trong cùng thư mục. Mô hình cây thuần có một vị trí cho mỗi đối tượng. |
| **Đồ thị không chu trình** | Một file hoặc thư mục có thể được tham chiếu từ nhiều nhánh bằng liên kết. Đường đi không quay lại được nút đã qua. | Chia sẻ cùng đối tượng mà không cần nhân bản dữ liệu. Cần xử lý liên kết, xóa đối tượng và tránh duyệt hoặc sao lưu trùng. |

**Ví dụ.** Với một mức, An và Bình phải chọn hai tên khác nhau nếu cùng muốn dùng `BAOCAO.TXT`. Với hai mức, mỗi người có thể để tên đó trong UFD của mình. Với dạng cây, An có thể có thêm các cấp như `/an/hoc/BAOCAO.TXT`. Với đồ thị không chu trình, hai nhánh `/an/doan` và `/binh/doan` có thể cùng tham chiếu một file chung. Khi hai tên trỏ cùng file, cập nhật qua một tên sẽ thấy qua tên còn lại.

**Chi tiết trang 25–26.** Khoản mục có thể dùng trường loại để phân biệt file với thư mục con. Trong mô hình của slide, bit 1 chỉ thư mục con, bit 0 chỉ file. Khi thao tác, người dùng có một **thư mục hiện hành**. DOS/FAT trình bày mỗi ổ logic như một cây có ROOT riêng. Linux có một cây tên thống nhất từ `/`, với các volume được gắn vào cây. Slide cũng nêu cách chép file vào nhiều thư mục để cung cấp bản sao. Cách này cần đồng bộ giữa các bản và có thể gây sao lưu hoặc thống kê trùng.

### 4. Đường dẫn · Trang 27–28

- **Đường dẫn tuyệt đối** đi từ gốc qua các thư mục trung gian tới đối tượng. Ví dụ trong DOS/Windows là `C:\bc\bin\bc.exe`.
- **Đường dẫn tương đối** được giải từ thư mục hiện hành. Dấu `.` chỉ thư mục hiện hành và `..` chỉ thư mục cha. Nếu đang ở `C:\bc`, đường dẫn `bin\bc.exe` hoặc `.\bin\bc.exe` dẫn đến `C:\bc\bin\bc.exe`. Nếu đang ở `C:\bc\src`, dùng `..\bin\bc.exe` tới cùng file.

**Đáp án trang 28, câu 1.** Thư mục một mức dùng một bảng tên cho toàn hệ thống, dễ triển khai nhưng khó đặt tên và tìm file khi số lượng tăng. Thư mục hai mức chia một UFD cho mỗi người dùng. HĐH tìm file trong UFD của người đó, nên người dùng khác có thể đặt trùng tên. Sự cô lập làm việc chia sẻ khó hơn và sao chép file chung vào nhiều UFD gây lãng phí.

**Đáp án trang 28, câu 2.** Dạng cây tổ chức từ gốc thành nhiều cấp, mỗi nút ngoài gốc có một cha. Đồ thị không chu trình cho phép nhiều nhánh cùng tham chiếu một đối tượng. Ưu điểm là chia sẻ cùng dữ liệu qua nhiều đường dẫn. Đường dẫn tuyệt đối tính từ gốc. Đường dẫn tương đối tính từ thư mục hiện hành và có thể dùng `.` hoặc `..`.

### 5. Tổ chức bên trong của một thư mục · Trang 31–35

Bốn cấu trúc ở phần 3 mô tả cách **các thư mục liên hệ với nhau**. Ba cấu trúc dưới đây mô tả cách **một thư mục lưu và tìm khoản mục**.

| Cấu trúc dữ liệu | Tra cứu và cập nhật | Đánh đổi |
|---|---|---|
| **Danh sách khoản mục** | Duyệt lần lượt để tìm tên khi mở hoặc xóa. Khi thêm, kiểm tra trùng rồi chèn vào cuối danh sách hoặc dùng ô trống. | Dễ tổ chức, nhưng tìm tuyến tính chậm khi nhiều mục. Có thể giữ thông tin thư mục đang dùng trong bộ nhớ để giảm đọc đĩa. |
| **Cây tìm kiếm** | Sắp xếp khoản mục theo khóa tên để bỏ qua các nhánh không liên quan. Slide mô tả cây nhị phân và lấy NTFS làm ví dụ về tổ chức chỉ mục dạng cây. | Tìm nhanh hơn khi cây được tổ chức tốt. Việc thêm hoặc xóa phải duy trì cấu trúc. |
| **Bảng băm** | Dùng hàm băm trên tên để chọn vị trí tra. Nếu nhiều tên vào cùng vị trí, áp dụng cơ chế xử lý va chạm. | Tìm nhanh khi phân bố tốt. Trong mô hình bảng cố định của slide, vị trí băm phụ thuộc kích thước bảng. |

**Hai ví dụ triển khai.**

- **DOS FAT12/16 (trang 33).** Mỗi đĩa logic có cây bắt đầu từ ROOT. ROOT nằm trong vùng riêng sau vùng dự phòng và các bảng FAT. ROOT và thư mục con chứa các khoản mục 32 byte. Các thư mục con có thể chứa file hoặc thư mục cấp dưới.
- **Linux Ext2 (trang 34).** Khoản mục chứa tên và số inode. Độ dài khoản mục thay đổi theo tên, và trường độ dài cho hệ thống biết vị trí khoản mục kế tiếp. Inode giữ các thuộc tính như kích thước, quyền và thông tin định vị các khối dữ liệu.

**Đáp án trang 35.** Có ba cách chính. Danh sách duyệt từng khoản mục để tìm tên. Cây tìm kiếm dựa vào thứ tự khóa để chọn nhánh. Bảng băm tính vị trí tra từ tên và xử lý va chạm nếu có. Danh sách dễ cài nhưng chậm ở thư mục lớn. Cây hỗ trợ tìm có thứ tự. Bảng băm thường tra nhanh theo tên nhưng phụ thuộc kích thước bảng và cách xử lý va chạm.

## V. Cấp phát không gian cho file · Trang 36–56

HĐH ánh xạ các khối logic của file tới các khối vật lý, đồng thời theo dõi không gian trống. Mục này có **bốn phương pháp**:

| Phương pháp | Nơi lưu thông tin | Đặc điểm |
|---|---|---|
| Các khối liên tiếp | Số khối đầu và độ dài. | Đọc tuần tự và truy cập trực tiếp nhanh. Khó mở rộng và có phân mảnh ngoài. |
| Danh sách kết nối | Mỗi khối dữ liệu chứa con trỏ tới khối kế. | Tăng file dễ, tốn chỗ con trỏ và phải lần chuỗi. |
| Danh sách kết nối trên bảng chỉ số | Con trỏ kế tiếp tập trung trong bảng chung như FAT. | Dữ liệu dùng trọn khối. Có thể lần chuỗi trong RAM nếu bảng đã được nạp, nhưng bảng lớn chiếm bộ nhớ. |
| Khối chỉ mục hoặc inode | Mảng địa chỉ khối theo thứ tự logic nằm trong cấu trúc chỉ mục riêng của file. | Hỗ trợ truy cập trực tiếp, có chi phí chỉ mục và có thể cần đọc thêm khối chỉ mục. |

**Trang 42. Giải thích cấp phát liên tiếp, cho ví dụ và nêu ưu nhược điểm.** File có khối đầu 40 và độ dài 4 chiếm các khối 40–43. Khối logic `i` đánh số từ 0 ánh xạ tới `40 + i`. Cách này dễ quản lý và giảm di chuyển đầu đọc trên đĩa cơ, nhưng cần vùng liên tục đủ lớn. Nếu khối ngay sau đã bận, để tăng file có thể phải di chuyển dữ liệu hoặc chọn cách cấp phát khác.

**Trang 50. So sánh danh sách kết nối và danh sách kết nối trên bảng chỉ số.** Cả hai có thể cấp các khối rải rác và lưu thứ tự bằng chuỗi. Với file `7 → 12 → 4 → hết`, kiểu thứ nhất đặt liên kết trong các khối dữ liệu. Kiểu thứ hai đặt `FAT[7] = 12`, `FAT[12] = 4`, `FAT[4] = EOC`. FAT giảm việc đọc các khối dữ liệu chỉ để tìm con trỏ. Để tìm khối thứ k, cả hai vẫn phải lần chuỗi trừ khi có thông tin tra cứu bổ sung.

**Trang 56. So sánh danh sách kết nối và khối chỉ mục.** Cả hai cho phép các khối nằm rải rác. Danh sách giữ từng liên kết kế tiếp. Khối chỉ mục của file trên có thể chứa `[7, 12, 4]`, nên đọc khối logic 2 bằng cách tra ô 2 để ra khối 4. File nhỏ có thể lãng phí phần chỉ mục chưa dùng. File lớn có thể cần các con trỏ gián tiếp nhiều mức. Bảng FAT giữ **khối kế tiếp**, còn chỉ mục file ánh xạ **vị trí logic sang khối dữ liệu**.

## VI. Quản lý không gian trống · Trang 57–63

**Trang 63. Trình bày ba cách quản lý các khối trống.**

1. **Bảng bit.** Mỗi khối có một bit đánh dấu. Có thể quy ước 1 là trống và 0 là bận, hoặc ngược lại. Dễ tìm vùng các bit trống liên tiếp. Với N khối cần làm tròn lên N/8 byte.
2. **Danh sách kết nối.** Mỗi khối trống trỏ tới khối trống kế tiếp. Có thể cấp nhanh ở đầu danh sách, nhưng tìm một dải liên tục khó hơn.
3. **Danh sách vùng trống.** Mỗi mục lưu `(khối đầu, số khối liên tiếp)`. Ví dụ các khối 10, 11, 12, 20 được lưu thành `(10,3)` và `(20,1)`. Khi giải phóng, gộp các vùng kề nhau nếu có.

## VII. Độ tin cậy của hệ thống file · Trang 65–74

**Khối hỏng và sao dự phòng.** Có thể thay khối lỗi bằng khối dự trữ qua ánh xạ địa chỉ hoặc đánh dấu khối lỗi để hệ thống không cấp phát. Sao lưu toàn bộ chép mọi dữ liệu cần giữ. Sao lưu tăng dần ghi các thay đổi kể từ lần sao lưu gần nhất. Khi phục hồi theo chuỗi tăng dần, dùng bản đầy đủ và các bản tăng dần cần thiết theo thứ tự.

**Trang 74. Vì sao cần tính toàn vẹn và bảo đảm bằng cách nào?** Một thao tác ghi có thể cập nhật nhiều cấu trúc. Mất điện giữa chừng có thể khiến một khối vừa được đánh dấu trống vừa thuộc file hoặc không xuất hiện ở đâu. Mất liên kết cũng có thể làm đứt chuỗi khối của file.

- **Kiểm tra sau sự cố.** Quét metadata, danh sách khối trống và tham chiếu từ file. Trong mô hình đơn giản của slide, với mỗi khối dữ liệu hợp lệ và không dùng chung, tổng số lần có mặt ở danh sách trống và ở file phải bằng 1. Tổng bằng 0 gợi ý khối bị thất lạc. Tổng lớn hơn 1 gợi ý ghi nhận trùng hoặc mâu thuẫn.
- **Giao tác và log.** Gom các thay đổi liên quan thành một giao tác và ghi thông tin phục hồi. Sau sự cố, hệ thống dùng log để đưa metadata về trạng thái nhất quán, chẳng hạn áp dụng lại giao tác đã cam kết hoặc hoàn tác giao tác dở dang tùy thiết kế. Sao lưu hỗ trợ phục hồi dữ liệu khi kiểm tra hoặc log không thể khôi phục nội dung.

## VIII. Bảo mật hệ thống file · Trang 75–78

**Trang 78. Kiểm soát truy cập bằng mật khẩu và ACL như thế nào?** Với mật khẩu theo tài nguyên, hệ thống yêu cầu cung cấp mật khẩu phù hợp khi truy cập. Cách này khó quản lý khi có nhiều tài nguyên và nhiều người chia sẻ. Với **ACL**, mỗi file hoặc thư mục có danh sách gắn định danh người dùng hoặc nhóm với các quyền. HĐH xác thực người dùng rồi đối chiếu quyền theo đối tượng và thao tác. Ví dụ, An được đọc và ghi, Bình chỉ được đọc. Quyền có thể gồm đọc, ghi, xóa hoặc đổi chủ tùy hệ thống. Quyền xóa trên hệ thống cụ thể có thể phụ thuộc thư mục cha.

## IX. Hệ thống file FAT · Trang 80–99

### Bố cục và cách đọc

**Sector** là đơn vị đọc đĩa dùng trong bài. **Cluster** là đơn vị cấp phát gồm một số sector, thường là lũy thừa của 2. Các cluster dữ liệu bắt đầu từ số **2**.

- **Vùng dự phòng** chứa boot sector. BPB trong boot sector mô tả kích thước sector, sector/cluster, số FAT và các thông tin để tính bố cục.
- **Bảng FAT** có thể có nhiều bản, thường là hai theo slide. Mỗi ô cho biết cluster trống, số cluster kế tiếp, mã dự phòng, cluster hỏng hoặc kết thúc chuỗi.
- **ROOT cố định** có ở FAT12/16 sau tất cả bảng FAT. FAT32 lưu ROOT trong vùng dữ liệu như chuỗi cluster, với cluster đầu lấy từ BPB.
- **Vùng dữ liệu** chứa file và thư mục. Mỗi khoản mục thư mục dài 32 byte. Với tên ngắn, byte 0–7 là tên, 8–10 là phần mở rộng, 11 là thuộc tính, 26–27 là cluster đầu FAT16, 28–31 là kích thước. FAT32 dùng thêm hai byte cao ở offset 20. Thuộc tính `0x0F` là mục tên dài. Slide trang 89 còn liệt kê ngày tạo, truy cập và sửa đổi.

**BPB để làm bài.** Đọc số nhiều byte theo little-endian. Offset lần lượt là 11 (byte/sector, 2 byte), 13 (sector/cluster, 1), 14 (sector dự phòng, 2), 16 (số bảng FAT, 1), 17 (số mục ROOT, 2), 19 (tổng sector 16 bit, 2), 22 (sector/FAT12–16, 2), 32 (tổng sector 32 bit, 4), 36 (sector/FAT32, 4) và 44 (cluster ROOT FAT32, 4). Trang 83–85 còn có mã mồi, thông tin hình học đĩa, số sê-ri, nhãn và chữ ký `55 AA` ở offset 510–511.

| Trạng thái | FAT12 | FAT16 | FAT32 sau khi lấy 28 bit thấp |
|---|---|---|---|
| Trống | 0x000 | 0x0000 | 0x00000000 |
| Hỏng | 0xFF7 | 0xFFF7 | 0x0FFFFFF7 |
| Cuối chuỗi (EOC) | 0xFF8–0xFFF | 0xFFF8–0xFFFF | 0x0FFFFFF8–0x0FFFFFFF |

Ô 0 và 1 dành riêng. Các giá trị dành riêng khác ở vùng `FF0–FF6` (FAT12), `FFF0–FFF6` (FAT16) hoặc `0FFFFFF0–0FFFFFF6` (FAT32). Một liên kết phải nằm trong phạm vi cluster dữ liệu thực của volume.

**Công thức FAT12/16** tính theo sector tương đối với đầu volume:

- `fat_start = reserved`
- `root_start = reserved + fat_count × sectors_per_fat`
- `root_sectors = ceil(root_entries × 32 / bytes_per_sector)`
- `data_start = root_start + root_sectors`
- `cluster_sector(n) = data_start + (n − 2) × sectors_per_cluster`

**Ví dụ.** Có 512 byte/sector, 1 sector dự phòng, 2 FAT, mỗi FAT 9 sector, 224 mục ROOT và 2 sector/cluster. ROOT bắt đầu ở sector **19**, dài **14** sector, dữ liệu bắt đầu ở sector **33**. Cluster 5 bắt đầu ở sector **39**. Nếu chuỗi FAT16 là `5 → 8 → 9 → 0xFFFF`, các cluster của file là **5, 8, 9**.

### Lời giải bài tập FAT trong slide

**Trang 91–93, phần b. Đọc ROOT của USB FAT16.** Đọc sector đầu volume và giải mã BPB. Tính `root_start` và `root_sectors` theo công thức. Cấp đệm đủ `root_sectors × bytes_per_sector` byte và đọc đúng vùng đó. Duyệt tối đa `root_entries` mục 32 byte. Slide dùng API DOS `absread(drive, nsects, lsect, buffer)`. Khi làm trên ảnh đĩa, đọc sector tương đối từ đầu volume. Nếu ảnh chứa cả bảng phân vùng, cộng vị trí bắt đầu phân vùng khi đọc từ đầu ảnh.

**Trang 91–93, phần c. Liệt kê cluster trống trong N cluster đầu và in tên file bắt đầu ở n.** Kiểm tra các cluster hợp lệ từ 2 đến `N + 1`, giới hạn theo kích thước vùng dữ liệu. In chỉ số có ô FAT bằng 0. Duyệt ROOT, dừng ở mục có byte đầu `0x00`. Bỏ mục đã xóa (`0xE5`), mục tên dài (`0x0F`), nhãn đĩa và thư mục nếu đề yêu cầu file thường. Đọc cluster đầu ở offset 26. Nếu bằng `n`, in 8 byte tên và 3 byte đuôi sau khi bỏ dấu cách đệm. Chỉ thêm dấu chấm khi có đuôi.

**Trang 94 và 96–98. Đọc BOOT, in FAT, đọc ROOT như DIR, tìm cluster của file và đếm cluster trống.**

1. **BOOT.** Đọc sector 0 của volume, in các trường BPB cùng đơn vị. Tính vị trí FAT, ROOT và vùng dữ liệu.
2. **FAT.** Đọc FAT đầu từ `fat_start`. Với FAT16, ô i là số 16 bit little-endian tại byte `2 × i` tính từ đầu bảng. In các ô theo số lượng đề yêu cầu. FAT12 đóng gói hai ô trong ba byte. FAT32 đọc bốn byte và lấy 28 bit thấp.
3. **DIR.** Duyệt ROOT như phần c, hiển thị tên, kích thước, ngày sửa và dấu thư mục. Bỏ mục xóa, tên dài và nhãn đĩa khi chỉ cài đặt chế độ hiển thị tên ngắn.
4. **Tìm file và đọc cluster.** Đổi tên nhập sang dạng 8.3 để đối chiếu mục ROOT. Lấy cluster đầu, lần chuỗi FAT rồi đọc từng cluster theo `cluster_sector(n)`. Khi in nội dung file, dùng kích thước để bỏ phần đệm ở cluster cuối. File rỗng thông thường dùng cluster đầu bằng 0.
5. **Đếm cluster trống.** Đếm các ô bằng 0 trong phạm vi cần xét. Nếu đếm toàn ổ, giới hạn theo số cluster vùng dữ liệu. Nếu đếm 100 cluster đầu, chỉ xét các cluster 2–101 có thật.

**Trang 99. Ba đoạn giải FAT16.** Mã giả sau dùng bảng FAT16 đã được giải mã và `last` là số cluster dữ liệu lớn nhất của volume.

```text
# Bài 1: 100 cluster dữ liệu đầu của D
fat, last = read_fat16("D:")
count = 0
for c from 2 through min(101, last):
    if fat[c] == 0:
        count += 1
print(count)

# Bài 2: 50 ô FAT đầu của C, tính cả ô dự phòng 0 và 1
fat, last = read_fat16("C:")
for i from 0 through min(49, length(fat) - 1):
    print(i, fat[i])

# Bài 3: liệt kê cluster của file bắt đầu ở n
if n == 0: return
c = n
seen = set()
loop:
    if c < 2 or c >= 0xFFF0 or c > last or c >= length(fat) or c in seen:
        report_invalid_chain()
        break
    print(c)
    seen.add(c)
    next = fat[c]
    if next >= 0xFFF8: break
    c = next
```

Trong bài 3, ô FAT bằng 0, mã dự phòng, mã hỏng và vòng lặp báo chuỗi lỗi. Khi hiện thực C/C++, dùng `uint16_t` cho giá trị FAT16 sau khi giải mã thay vì giả định `int` luôn rộng 16 bit. Với ví dụ `5 → 8 → 9 → 0xFFFF`, mã kết thúc dừng việc duyệt sau khi in 9.

**Chốt buổi.** Tự viết câu so sánh ở trang 50 hoặc 56, sau đó tính lại ROOT và duyệt một chuỗi FAT16 với số liệu khác.

[Slide Chương 2](1058153484-Slide-2-He-Thong-File%20%281%29.pdf) · [Buổi 1](he-dieu-hanh-buoi-1.md) · [Lịch ôn](lich-on-thi-thang-12-2026.md)
