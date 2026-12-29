# Chatbot hỗ trợ hệ thống SCP (Supply Chain Planning)

Trợ lý AI giúp người dùng hệ thống hoạch định chuỗi cung ứng hỏi bằng tiếng Việt tự nhiên để tra cách thao tác, hiểu ý nghĩa thông tin và xem số liệu thực tế.

> **Lưu ý về mã nguồn:** Đây là dự án của nhóm thực tập tại **Công ty Smartlog** (2026). Mã nguồn, dữ liệu và tài liệu nội bộ thuộc về công ty nên không được công khai. Repository này chỉ mô tả bài toán, giải pháp và kết quả ở mức tổng quan.

## Tài liệu trong repository

| Tài liệu | Nội dung |
|---|---|
| README (trang này) | Toàn cảnh dự án |
| [User story và tiêu chí chấp nhận](docs/user-stories.md) | Người dùng cần gì, thế nào là đạt |
| [Ví dụ hỏi đáp](docs/vi-du-hoi-dap.md) | Chatbot phản hồi ra sao trong từng tình huống |
| [Luồng xử lý chi tiết](docs/luong-xu-ly.md) | Các bước từ câu hỏi đến câu trả lời |
| [Thuật ngữ](docs/thuat-ngu.md) | Giải thích từ nghiệp vụ và kỹ thuật |

## 1. Tóm tắt

- **Vấn đề:** người dùng SCP mất thời gian tìm cách thao tác, khó hiểu thuật ngữ và phải tự lọc dữ liệu để có số tổng hợp.
- **Giải pháp:** một chatbot theo hướng RAG (tìm nguồn trước, trả lời sau) gồm ba luồng riêng cho ba loại câu hỏi: *làm thế nào*, *nghĩa là gì* và *bao nhiêu*.
- **Điểm chính:** LLM chỉ làm phần hiểu và diễn đạt ngôn ngữ. Việc chọn nguồn, kiểm tra căn cứ và cấp quyền truy cập dữ liệu do các bước kiểm tra cố định đảm nhận.
- **Kết quả sơ bộ:** luồng hướng dẫn thao tác tìm được đúng bước trong 5 kết quả đầu ở cả 111 mẫu đã đo, trên tổng số 228 mẫu.

## 2. Bối cảnh và bài toán

Hệ thống hoạch định chuỗi cung ứng xử lý nhiều nghiệp vụ đan xen như đồng bộ dữ liệu, đặt hàng, kéo hàng và bán buôn. Mỗi màn hình có nhiều trạng thái, bộ lọc và cột số liệu. Khảo sát hiện trạng cho thấy ba khó khăn chính:

| Khó khăn | Biểu hiện | Ví dụ câu hỏi |
|---|---|---|
| **Quy trình phân mảnh** | Người mới khó biết cần vào màn hình nào và làm theo thứ tự nào | "Làm sao tạo đơn kéo hàng?" |
| **Khoảng cách ngữ nghĩa** | Ý nghĩa của nhãn, trạng thái và công thức không hiện trên giao diện | "Chờ duyệt nghĩa là gì?" |
| **Tổng hợp thủ công** | Dữ liệu nằm theo từng dòng, muốn có số tổng phải lọc nhiều lần hoặc xuất file | "Tháng này có bao nhiêu đơn kéo hàng?" |

### Vì sao không để một LLM trả lời tất cả?

Mô hình ngôn ngữ có thể tự tin đưa ra thông tin sai. Trong hệ thống nghiệp vụ, một hướng dẫn sai dẫn đến thao tác sai, còn một con số sai có thể dẫn đến quyết định sai. Vì vậy, yêu cầu quan trọng nhất không phải là trả lời được mọi câu hỏi, mà là **trả lời có căn cứ và biết dừng khi không đủ căn cứ**.

## 3. Yêu cầu và phạm vi

### User story

| Mã | Là người dùng SCP, tôi muốn | Để |
|---|---|---|
| **US01** | hỏi cách thực hiện một thao tác | tự làm được việc mà không phải đọc hết tài liệu |
| **US02** | hỏi ý nghĩa của nhãn, trạng thái, công thức | hiểu đúng thông tin đang thấy trên màn hình |
| **US03** | hỏi số liệu bằng câu nói thông thường | có con số cần dùng mà không phải lọc thủ công |

### Ranh giới giữa ba luồng

Câu hỏi được phân loại theo **điều người dùng muốn biết**, không theo chủ đề. Cùng nói về "giá bán buôn" nhưng có ba cách xử lý:

| Câu hỏi | Người dùng cần | Luồng |
|---|---|---|
| "Làm sao tạo giá bán buôn?" | Các bước thao tác | US01 |
| "Giá bán buôn được tính như thế nào?" | Công thức và quy tắc | US02 |
| "Giá bán buôn của đơn này là bao nhiêu?" | Giá trị thực tế | US03 |

### Ngoài phạm vi

Chatbot không tạo, sửa, duyệt hay xóa đơn thay người dùng, và không tự đặt ra công thức mới khi công thức đó chưa được định nghĩa.

## 4. Kiến trúc tổng thể

Chatbot chạy tách biệt với giao diện và phần xử lý của SCP. Mọi câu hỏi đi qua một bộ điều phối trung tâm trước khi tới luồng phù hợp.

```mermaid
flowchart TD
    A["Người dùng đặt câu hỏi"] --> B["Bộ điều phối: nhận diện ý định"]
    B --> C["US01: Hướng dẫn thao tác"]
    B --> D["US02: Giải thích hệ thống"]
    B --> E["US03: Truy vấn số liệu"]
    C --> F["Tài liệu hướng dẫn"]
    D --> G["Tri thức nghiệp vụ đã duyệt"]
    E --> H["Lớp dữ liệu chỉ đọc"]
    F --> I["Kiểm tra căn cứ"]
    G --> I
    H --> I
    I --> J["Câu trả lời"]
```

### Bộ điều phối

- **Phân loại ý định:** một mô hình nhẹ đọc câu hỏi và chọn luồng. Mô hình này không trả lời người dùng.
- **Kiểm tra bằng luật:** kết quả phân loại được kiểm tra thêm, vì mô hình có thể nhầm. Ví dụ, các dấu hiệu như "bao nhiêu", "tổng", "liệt kê" cho biết câu hỏi cần số liệu.
- **Xét ngữ cảnh màn hình:** một nhãn như "Trạng thái" có thể xuất hiện ở nhiều nơi với nghĩa khác nhau. Hệ thống đối chiếu màn hình đang mở với danh mục đã duyệt để tránh giải thích nhầm.
- **Xử lý câu hỏi nhiều ý:** các luồng có thể chạy song song rồi gộp kết quả.

Ví dụ, câu *"Tháng này có bao nhiêu đơn chờ duyệt và Chờ duyệt nghĩa là gì?"* được tách thành hai phần: US03 đếm số đơn, US02 giải thích trạng thái.

## 5. US01 – Hướng dẫn thao tác

### Quy trình xử lý

```mermaid
flowchart LR
    A["Câu hỏi"] --> B["Chuẩn hóa"]
    B --> C["Tìm kiếm lai"]
    C --> D["Lọc kết quả"]
    D -->|"Một bước là đủ"| E["Hiển thị hướng dẫn gốc"]
    D -->|"Cần nhiều bước"| F["LLM tổng hợp"]
    F --> G["Đối chiếu nguồn"]
    D -->|"Không đủ căn cứ"| H["Báo không tìm thấy"]
```

### Tổ chức tài liệu

Tài liệu được chia theo **từng bước thao tác hoàn chỉnh**, không cắt theo số ký tự. Nếu cắt cơ học, điều kiện áp dụng và nút cần bấm có thể nằm ở hai đoạn khác nhau, khiến hướng dẫn thiếu ngữ cảnh. Mỗi bước gồm:

| Thành phần | Ví dụ |
|---|---|
| Màn hình | Đơn kéo hàng |
| Tên bước | Gửi đơn duyệt |
| Điều kiện áp dụng | Đơn đã có đủ thông tin bắt buộc |
| Thao tác | Bấm **Gửi duyệt** |
| Kết quả | Đơn chuyển sang trạng thái *Chờ duyệt* |
| Mẹo hoặc cảnh báo | Hiển thị kèm, nhưng không dùng để tìm kiếm |

Khi một thao tác thay đổi, chỉ cần cập nhật bước tương ứng thay vì sửa lại toàn bộ tài liệu.

### Tìm kiếm lai

Hai cách tìm bù trừ cho nhau:

- **Theo từ khóa (BM25):** mạnh khi người dùng nhắc đúng tên màn hình, nút hoặc trạng thái.
- **Theo ngữ nghĩa (BGE-M3):** nhận ra "cách lập đơn kéo" và "tạo đơn kéo mới" cùng nói về một việc.

Điểm số của hai cách không so sánh trực tiếp được, nên hệ thống gộp theo **thứ hạng** (phương pháp Reciprocal Rank Fusion). Bước được xếp cao ở cả hai danh sách sẽ được ưu tiên.

Để xử lý câu không dấu như "lam sao tao don keo", mỗi bước được lưu cả dạng có dấu và không dấu.

### Tạo câu trả lời

| Tình huống | Cách xử lý | Lý do |
|---|---|---|
| Một bước đã đủ trả lời | Hiển thị thẳng nội dung gốc, không gọi LLM để viết lại | Nhanh hơn và giữ đúng tên nút, màn hình |
| Cần ghép nhiều bước | LLM sắp xếp và nối các bước đã tìm được | Tạo thành quy trình liền mạch |
| Không có bước phù hợp | Báo không tìm thấy | Tránh hướng dẫn sai |

Khi LLM tham gia, câu trả lời được đối chiếu lại với các bước đã cung cấp. Thao tác không có trong tài liệu sẽ không được chấp nhận.

## 6. US02 – Giải thích hệ thống

### Nguồn tri thức

Thay vì tìm trong tài liệu dài, tri thức được tách thành các **bằng chứng** nhỏ, mỗi bằng chứng mô tả một sự thật nghiệp vụ:

| Loại | Nội dung |
|---|---|
| Công thức | Cách tính một đại lượng, đơn vị và trường hợp đặc biệt |
| Quy tắc nghiệp vụ | Điều kiện hoặc chính sách đã duyệt |
| Quan hệ | Liên hệ giữa các đối tượng dữ liệu |
| Ý nghĩa giao diện | Nhãn, trạng thái, bộ lọc, nút bấm |
| Logic hệ thống | Cách phần xử lý phía sau kiểm tra hoặc chuyển trạng thái |

Các bằng chứng liên quan được liên kết với nhau. Từ một nhãn trên màn hình, hệ thống có thể tìm tới công thức và quy tắc đứng sau nhãn đó.

### Quy trình

1. Lập kế hoạch: xác định cần tìm khái niệm nào, thuộc phân hệ nào, loại bằng chứng gì.
2. Tìm theo ba cách: khớp chính xác, từ khóa và ngữ nghĩa. Kết quả khớp chính xác được ưu tiên.
3. Chọn một số bằng chứng phù hợp nhất để gửi cho LLM.
4. LLM viết câu trả lời, mỗi ý kèm trích dẫn.
5. Hệ thống kiểm tra độc lập từng trích dẫn. Trích dẫn nằm ngoài nguồn đã cung cấp bị từ chối.

### Kiểm soát độ phủ

Các nhãn trên giao diện được quét và so với kho tri thức để phát hiện nhãn chưa có giải thích. Độ phủ chỉ cho biết nội dung **đã có hay chưa**, không chứng minh nội dung **còn đúng**.

## 7. US03 – Truy vấn số liệu thực tế

### Thách thức

Một câu SQL chạy được chưa chắc trả lời đúng câu hỏi. "Tổng tiền" có thể là trước VAT, sau VAT hoặc giá trị trong một báo cáo cụ thể. "Số lượng" có thể là số đơn, số pallet, khối lượng hoặc diện tích. Nếu để LLM tự chọn cột có tên gần giống, kết quả có thể sai mà không có lỗi nào hiện ra.

### Định nghĩa chỉ số thống nhất

Mỗi chỉ số được mô tả như một thỏa thuận nghiệp vụ:

| Thành phần | Trả lời câu hỏi |
|---|---|
| Tên và cách gọi khác | Người dùng thường gọi chỉ số này là gì? |
| Nguồn dữ liệu | Lấy từ đâu mới đúng? |
| Mức chi tiết | Một dòng dữ liệu đại diện cho đơn hàng hay từng dòng hàng? |
| Công thức | Tính như thế nào? |
| Đơn vị | VND, kg, pallet hay m²? |

LLM không được tự tạo chỉ số mới, dù về kỹ thuật có thể viết được câu SQL.

### Quy trình

```mermaid
flowchart LR
    A["Nhận diện chỉ số"] --> B["Chọn nguồn dữ liệu"]
    B --> C["LLM đề xuất SQL"]
    C --> D["Kiểm tra nghiệp vụ"]
    D --> E["Kiểm tra an toàn và chi phí"]
    E --> F["Chạy ở chế độ chỉ đọc"]
    F --> G["Diễn giải kết quả"]
    D -->|"Lỗi sửa được"| C
```

### Các lớp kiểm tra

| Lớp | Ngăn lỗi gì |
|---|---|
| **Nghiệp vụ** | Sai chỉ số, sai công thức, tự thêm điều kiện thời gian mà người dùng không hỏi |
| **Cấu trúc SQL** | Lệnh thay đổi dữ liệu, truy cập ngoài phạm vi cho phép |
| **Phép tổng hợp** | Cộng trùng do ghép bảng |
| **Chi phí** | Truy vấn quá rộng làm chậm hệ thống |
| **Quyền truy cập** | Lớp bảo vệ cuối: tài khoản chỉ có quyền đọc phần dữ liệu đã duyệt |

**Ví dụ về cộng trùng:** đơn A có diện tích 100 m² và ba dòng chi tiết. Nếu ghép hai bảng rồi cộng, giá trị 100 xuất hiện ba lần và cho kết quả 300 m². Câu SQL vẫn chạy bình thường, nên lỗi này phải được phát hiện bằng quy tắc về mức chi tiết của dữ liệu.

### Khi không trả lời được

- Câu hỏi mơ hồ hoặc quá rộng: đề nghị người dùng làm rõ hoặc thu hẹp phạm vi.
- Ngoài phạm vi dữ liệu: thông báo rõ ràng.
- LLM tạo truy vấn chưa đạt: được sửa lại với số lần giới hạn, sau đó báo không thực hiện được.

Hệ thống **không trả về số 0 để thay cho lỗi**, vì "không có dữ liệu" và "không lấy được dữ liệu" là hai kết luận khác nhau.

## 8. An toàn và vận hành

- **Phân chia trách nhiệm:** LLM đề xuất, hệ thống kiểm tra, cơ sở dữ liệu giới hạn quyền. Không lớp nào chịu trách nhiệm một mình.
- **Bảo vệ nội dung khi tìm kiếm:** mô hình BGE-M3 chạy trên hạ tầng nội bộ.
- **Hoạt động khi có sự cố:** nếu tìm kiếm ngữ nghĩa bị lỗi, US01 và US02 vẫn dùng được các cách tìm còn lại. Trạng thái này được ghi nhận để không nhầm với trường hợp thiếu tài liệu.
- **Nhật ký:** lưu câu hỏi, luồng đã chọn, nguồn đã dùng và trạng thái xử lý; thông tin nhạy cảm được che.
- **Phản hồi của người dùng:** gồm *đúng*, *sai* và *hướng dẫn lỗi thời*. Loại thứ ba giúp phân biệt lỗi của chatbot với tài liệu cần cập nhật.

## 9. Đánh giá

### Chất lượng

| Luồng | Chỉ số | Kết quả | Mục tiêu |
|---|---|---|---|
| US01 | Recall@5: bước đúng nằm trong 5 kết quả đầu | 100% trên 111 mẫu | 90% |
| US01 | Hiển thị trực tiếp làm sai thông tin giao diện | 0 trường hợp | – |
| US02 | Xác định đúng trường dữ liệu hoặc khái niệm | 94% | 90% |
| US02 | Trả lời đoán khi không đủ căn cứ | 2/104 trường hợp | Cần giảm |
| US03 | Chọn đúng nguồn dữ liệu | 98% trên 59 mẫu | 95% |
| US03 | Kết quả truy vấn khớp đáp án | 51/60 trường hợp | Chưa kết luận |

### Thời gian phản hồi

Đo từ lúc gửi câu hỏi tới lúc nhận kết quả, trên các lượt gọi thực tế trong tháng 8/2026. Mục tiêu p95 là mức mà 95% số lượt phản hồi không vượt quá.

| Luồng | Đo được | Mục tiêu p95 | Nhận xét |
|---|---|---|---|
| US01 | 2,7–3,7 giây | không quá 6 giây | Đạt mục tiêu sơ bộ |
| US02 | 1,8–2,3 giây | không quá 2 giây | Sát ngưỡng, cần đo thêm |
| US03 | 4,1–5,7 giây khi có cache | không quá 12 giây | Một lượt không có cache mất khoảng 32 giây |

US03 chậm hơn vì cần nhiều bước và nhiều lần gọi mô hình. Phần lớn chênh lệch đến từ thời gian phản hồi của mô hình ngôn ngữ, không phải từ cơ sở dữ liệu.

### Cách đọc các số liệu

Đây là kết quả **sơ bộ**, chưa phải kết luận cuối cùng:

- US01 mới đo trên 111 trong tổng số 228 mẫu.
- Recall@5 đo khả năng tìm đúng tài liệu, không phải độ chính xác của toàn bộ câu trả lời.
- Tập kiểm thử của US03 đã thay đổi sau lần đo, nên 51/60 chưa phản ánh độ chính xác hiện tại.
- Số lượt đo thời gian còn ít và chưa có thử nghiệm dưới tải lớn.

## 10. Hạn chế và hướng phát triển

| Hạn chế hiện tại | Hướng xử lý |
|---|---|
| Chưa đo hết bộ kiểm thử | Chạy lại đủ 228 mẫu của US01 và đồng bộ bộ kiểm thử của US03 |
| Đôi khi vẫn trả lời khi căn cứ yếu | Cải thiện khả năng từ chối và hỏi lại, bổ sung câu hỏi mơ hồ vào bộ kiểm thử |
| Tài liệu có thể lỗi thời khi hệ thống thay đổi | Phát hiện nội dung cần cập nhật từ nhật ký và phản hồi |
| US03 chậm khi chưa có cache | Giảm lượng thông tin gửi cho mô hình và số lần gọi |
| US03 chỉ trả lời trong phạm vi chỉ số đã duyệt | Bổ sung dần chỉ số mới, có định nghĩa rõ ràng |
| Chưa biết khả năng chịu tải | Thử nghiệm nhiều yêu cầu đồng thời, theo dõi độ trễ và tỷ lệ lỗi |

## 11. Công nghệ chính

LLM · RAG · BGE-M3 · BM25 · Reciprocal Rank Fusion · PostgreSQL · pgvector

## Liên hệ

**Lê Xuân Lộc** – Sinh viên Khoa học Dữ liệu, Trường Đại học Khoa học Tự nhiên, Đại học Quốc gia Hà Nội
Email: Xuanloc05le@gmail.com
