Hãy đóng vai trò là một Giảng viên Java giàu kinh nghiệm, chuyên giảng dạy bằng phương pháp trực quan hóa dữ liệu. Tôi là một thực tập sinh Java đang tìm hiểu về cơ chế hoạt động của Garbage Collection (GC).   
Dựa vào đoạn tài liệu đầu vào dưới đây, hãy giúp tôi hệ thống hóa lại kiến thức để dễ hiểu và dễ nhớ nhất bằng cách thực hiện 2 yêu cầu sau:  
1\. Tóm tắt thông tin thành một Bảng so sánh phân biệt rõ 2 vùng bộ nhớ là "Young Generation" và "Old Generation" theo đúng 4 tiêu chí: Các vùng con bên trong, Loại đối tượng lưu trữ, Điều kiện kích hoạt GC, và Tốc độ thực thi của GC.  
2\. Cung cấp một sơ đồ ASCII đơn giản và dễ nhìn để mô tả đường đi của một đối tượng từ lúc được khởi tạo bằng từ khóa \`new\` cho tới khi được thăng cấp (promoted) lên vùng Old Generation.  
\[Tài liệu đầu vào\]  
"Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1).Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world)."   
Chào em, một thực tập sinh Java đầy tiềm năng\! Việc chủ động tìm hiểu về cơ chế quản lý bộ nhớ và Garbage Collection (GC) là một bước đi rất đúng đắn để tiến sâu hơn trên con đường trở thành một Backend Engineer chuyên nghiệp.  
Để giúp em dễ dàng hệ thống hóa, ghi nhớ lâu và có cái nhìn trực quan nhất về cấu trúc bộ nhớ Heap cũng như cách thức vận hành của GC dựa trên tài liệu cung cấp, thầy đã tổng hợp lại kiến thức dưới dạng bảng so sánh và sơ đồ dòng chảy (workflow) dưới đây.

### **1\. Bảng so sánh phân biệt bộ nhớ Young Generation và Old Generation**

Dưới đây là bảng phân tích chi tiết dựa trên đúng 4 tiêu chí em yêu cầu để nhận diện rõ ràng sự khác biệt giữa hai vùng bộ nhớ này:

| Tiêu chí | Vùng Young Generation (Thế hệ trẻ) | Vùng Old Generation (Thế hệ già) |
| ----- | ----- | ----- |
| **Các vùng con bên trong** | Được chia thành 3 vùng không gian nhỏ: **Eden Space**, **Survivor S0**, và **Survivor S1**. | Không chia thành các vùng con cụ thể (lưu trữ tập trung). |
| **Loại đối tượng lưu trữ** | Lưu trữ các đối tượng mới được tạo ra hoặc các đối tượng có thời gian sống ngắn, vừa mới sống sót qua các đợt Minor GC nhưng chưa đạt ngưỡng tuổi để thăng cấp. | Lưu trữ các đối tượng có thời gian sống dài (các đối tượng đã vượt qua nhiều đợt Minor GC và đạt đến một ngưỡng tuổi nhất định). |
| **Điều kiện kích hoạt GC** | Kích hoạt **Minor GC** khi vùng không gian **Eden Space bị đầy**. | Kích hoạt **Major GC (hoặc Full GC)** khi vùng **Old Generation bị đầy**. |
| **Tốc độ thực thi của GC** | **Rất nhanh chóng**, tối ưu thời gian xử lý do chỉ quét một phân vùng nhỏ chứa các đối tượng ngắn hạn. | **Tốn thời gian hơn rất nhiều** vì phải duyệt qua toàn bộ bộ nhớ Heap, có thể làm dừng toàn bộ ứng dụng (**Stop-the-world**). |

### **2\. Sơ đồ ASCII mô tả đường đi và sự thăng cấp của đối tượng**

Sơ đồ dưới đây mô phỏng lại toàn bộ hành trình của một đối tượng từ khoảnh khắc được sinh ra cho đến khi được chuyển lên vùng bộ nhớ dài hạn:

Plaintext

* \[Từ khóa 'new'\]   
*         │  
*         │ (1) Khởi tạo đối tượng mới  
*         ▼  
* ┌────────────────────────────────────────────────────────────────────────┐  
* │                        VÙNG YOUNG GENERATION                           │  
* │                                                                        │  
* │   ┌──────────────────┐                                                 │  
* │   │    Eden Space    │                                                 │  
* │   └────────┬─────────┘                                                 │  
* │            │ (2) Khi Eden Space đầy \-\> Kích hoạt Minor GC              │  
* │            ▼                                                           │  
* │   ┌──────────────────┐                                                 │  
* │   │ Survivor Spaces  │ \<─── Đối tượng tiếp tục sống sót qua nhiều đợt   │  
* │   │     (S0 / S1)    │      Minor GC khác và tăng dần tuổi (vòng lặp)  │  
* │   └────────┬─────────┘                                                 │  
* │            │                                                           │  
* └────────────┼───────────────────────────────────────────────────────────┘  
*              │   
*              │ (3) Sống sót đạt ngưỡng tuổi nhất định (Thăng cấp \- Promoted)  
*              ▼  
* ┌────────────────────────────────────────────────────────────────────────┐  
* │                         VÙNG OLD GENERATION                            │  
* │                                                                        │  
* │   ┌────────────────────────────────────────────────────────────────┐   │  
* │   │ Lưu trữ lâu dài (Khi đầy sẽ kích hoạt Major/Full GC \- STW)      │   │  
* │   └────────────────────────────────────────────────────────────────┘   │  
* └────────────────────────────────────────────────────────────────────────┘

**Tóm tắt các bước theo sơ đồ:**

* **Bước 1:** Đối tượng được khai báo và cấp phát ban đầu tại **Eden Space** thông qua từ khóa new.  
* **Bước 2:** Khi Eden Space đầy, hệ thống chạy **Minor GC**. Những đối tượng nào không còn sử dụng sẽ bị xóa, còn đối tượng còn sống sót sẽ được chuyển sang vùng **Survivor (S0 hoặc S1)**.  
* **Bước 3:** Tại vùng Survivor, qua mỗi đợt Minor GC tiếp theo, nếu đối tượng vẫn tiếp tục sống sót, nó sẽ được tăng số tuổi. Khi số tuổi này đạt tới một **ngưỡng nhất định**, đối tượng sẽ chính thức được **thăng cấp (promoted)** sang vùng **Old Generation** để lưu trữ lâu dài.

Hy vọng cách trực quan hóa này sẽ giúp em nắm trọn vẹn bản chất cốt lõi của Java GC. Hãy tiếp tục đào sâu nhé, nếu có phần nào trong mã nguồn cần tối ưu hoặc muốn làm rõ thêm về các khái niệm khác, thầy luôn sẵn sàng hỗ trợ em\!

* 

