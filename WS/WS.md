PHẦN IV: LẬP TRÌNH PHÂN TÁN VỚI DỊCH VỤ WEB

**4.1.**           **Data Web Service**

**Câu hỏi 1:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng số nguyên (int\[\]) từ server.

b. Thực hiện tính toán tổng của tất cả các phần tử trong mảng số nguyên nhận được.

c. Triệu gọi phương thức submitData(String studentCode, String qCode, int data) để gửi kết quả tổng đã tính được trở lại server.

Ví dụ: Nếu mảng số nguyên nhận được từ phương thức getData là \[1, 2, 3, 4, 5\], chương trình client sẽ tính tổng là 15 và gửi kết quả này trở lại server qua phương thức submitData

d. Kết thúc chương trình client.

**Câu hỏi 2:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng số nguyên (int\[\]) từ server. Phần tử đầu tiên của mảng này là giá trị K.

b. Với mảng số nguyên nhận được, sử dụng giá trị K (phần tử đầu tiên của mảng) để xác định phần tử lớn thứ K và nhỏ thứ K trong các phần tử còn lại của mảng (loại bỏ phần tử đầu tiên khi tính toán).

c. Triệu gọi phương thức submitData(String studentCode, String qCode, int\[\] data) để gửi mảng kết quả chứa: phần tử lớn thứ K, phần tử nhỏ thứ K đã tìm được trở lại server.

Ví dụ: Nếu mảng số nguyên nhận được từ phương thức getData là \[3, 5, 1, 4, 2\], giá trị K là 3\. Chương trình client sẽ tìm phần tử lớn thứ 3 và nhỏ thứ 3 trong mảng \[5, 1, 4, 2\], kết quả là mảng \[2, 4\] và gửi kết quả này trở lại server qua phương thức submitData.

d. Kết thúc chương trình client.

**Câu hỏi 3:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng số nguyên (int\[\]) từ server.

b. Với mảng số nguyên nhận được, thực hiện đếm số lần xuất hiện của từng phần tử trong mảng và lưu kết quả tần suất vào một mảng mới. Mỗi phần tử trong mảng mới này sẽ chứa hai giá trị: giá trị của phần tử và số lần xuất hiện tương ứng của nó.

c. Triệu gọi phương thức submitData(String studentCode, String qCode, int\[\]\[\] data) để gửi mảng kết quả chứa cặp giá trị \[phần tử, tần suất\] của từng phần tử đã tính được trở lại server.

Ví dụ: Nếu mảng số nguyên nhận được từ phương thức getData là \[1, 2, 2, 3, 3, 3\], kết quả tần suất sẽ là \[\[1, 1\], \[2, 2\], \[3, 3\]\], và mảng kết quả này sẽ được gửi lại server qua phương thức submitData.

d. Kết thúc chương trình client.

**Câu hỏi 4:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

Yêu cầu: Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng số nguyên (int\[\]) từ server.

b. Với mảng số nguyên nhận được, xóa tất cả các phần tử trùng lặp, giữ lại lần xuất hiện đầu tiên của mỗi phần tử. Mảng kết quả sẽ chỉ chứa các phần tử duy nhất theo thứ tự xuất hiện ban đầu.

c. Triệu gọi phương thức submitData(String studentCode, String qCode, int\[\] uniqueArray) để gửi mảng kết quả đã loại bỏ các phần tử trùng lặp trở lại server.

Ví dụ: Nếu mảng số nguyên nhận được từ phương thức getData là \[1, 2, 2, 3, 4, 3, 5\], mảng kết quả sau khi loại bỏ phần tử trùng lặp là \[1, 2, 3, 4, 5\]. Mảng này sẽ được gửi lại server qua phương thức submitData.

d. Kết thúc chương trình client.

**Câu hỏi 5:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng số nguyên (int\[\]) từ server.

b. Sắp xếp lại mảng số nguyên nhận được sao cho phần tử chẵn và lẻ xen kẽ nhau. Nếu không thể xen kẽ đều, các phần tử còn lại sẽ nối tiếp ở cuối mảng. Đảm bảo các phần tử chẵn ở vị trí đầu tiên trong mảng sắp xếp.

c. Triệu gọi phương thức submitData(String studentCode, String qCode, int\[\] alternatedArray) để gửi mảng đã sắp xếp theo thứ tự chẵn-lẻ xen kẽ trở lại server.

Ví dụ: Nếu mảng số nguyên nhận được từ phương thức getData là \[1, 2, 3, 4, 5, 6\], sau khi sắp xếp xen kẽ chẵn-lẻ, mảng kết quả sẽ là \[2, 1, 4, 3, 6, 5\]. Mảng này sẽ được gửi lại server qua phương thức submitData.

d. Kết thúc chương trình client.        	

**Câu hỏi 6:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng số nguyên (int\[\]) từ server.

b. Chuyển đổi số nguyên nhận được từ hệ thập phân sang hệ nhị phân và biểu diễn kết quả dưới dạng chuỗi nhị phân.

c. Triệu gọi phương thức submitData(String studentCode, String qCode, String\[\] data) để gửi chuỗi nhị phân đã chuyển đổi trở lại server.

Ví dụ: Nếu mỗi số nguyên nhận được từ phương thức getData, chương trình client sẽ chuyển đổi sang chuỗi nhị phân là "1010", và gửi mảng chuỗi này trở lại server qua phương thức submitData.

d. Kết thúc chương trình client.

**Câu hỏi 7:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng số nguyên (int\[\]) từ server.

b. Thực hiện phân tích số nguyên nhận được thành các thừa số nguyên tố của nó và lưu các thừa số này vào một mảng kết quả.

c. Triệu gọi phương thức submitData(String studentCode, String qCode, int\[\]\[\] data) để gửi mảng các thừa số nguyên tố đã tính được trở lại server.

Ví dụ: Nếu số nguyên nhận được từ phương thức getData là 28, chương trình client sẽ phân tích thành các thừa số nguyên tố \[2, 2, 7\] và gửi mảng hai kết quả cho từng số này trở lại server qua phương thức submitData.

d. Kết thúc chương trình client.

**Câu hỏi 8:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng số nguyên (int\[\]) từ server.

b. Chuyển đổi số nguyên nhận được từ hệ thập phân sang cả hệ cơ số 8 (bát phân) và hệ cơ số 16 (thập lục phân). Biểu diễn kết quả dưới dạng chuỗi cho mỗi hệ cơ số.

c. Triệu gọi phương thức submitData(String studentCode, String qCode, String\[\]\[\] data) để gửi mảng chuỗi kết quả, trong đó:

	Phần tử đầu tiên là chuỗi kết quả chuyển đổi sang hệ cơ số 8\.

	Phần tử thứ hai là chuỗi kết quả chuyển đổi sang hệ cơ số 16\.

Ví dụ: Nếu số nguyên nhận được từ phương thức getData là 64, chương trình client sẽ:

	Chuyển đổi sang hệ cơ số 8, tạo thành chuỗi "100".

	Chuyển đổi sang hệ cơ số 16, tạo thành chuỗi "40".

Mảng kết quả sẽ là \["100", "40"\], và chương trình sẽ gửi mảng này trở lại server qua phương thức submitData.

d. Kết thúc chương trình client.

**Câu hỏi 9:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một số thập phân (double) từ server.

b. Chuyển đổi số thập phân nhận được thành phân số đơn giản nhất, biểu diễn dưới dạng tử số và mẫu số nguyên (int\[\]) với phần tử đầu tiên là tử số và phần tử thứ hai là mẫu số.

c. Triệu gọi phương thức submitData(String studentCode, String qCode, int\[\] data) để gửi phân số đơn giản nhất đã chuyển đổi trở lại server.

Ví dụ: Nếu số thập phân nhận được từ phương thức getData là 0.75, chương trình client sẽ chuyển đổi thành phân số đơn giản nhất là \[3, 4\], và gửi mảng \[3, 4\] trở lại server qua phương thức submitData.

d. Kết thúc chương trình client.

**Câu hỏi 10:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một số thập phân (double) từ server.

b. Liệt kê tất cả các ước số của phần nguyên số thập phân  đã nhận và đếm số lượng ước số. Kết quả sẽ là một mảng (int\[\]), trong đó phần tử đầu tiên là số lượng ước số và các phần tử tiếp theo là các ước số theo thứ tự tăng dần.

c. Triệu gọi phương thức submitData(String studentCode, String qCode, int\[\] data) để gửi mảng kết quả chứa số lượng ước số và danh sách các ước trở lại server.

Ví dụ: Nếu số nguyên nhận được từ phương thức getData là 12, các ước số là \[1, 2, 3, 4, 6, 12\], tổng số lượng ước là 6, nên mảng gửi lại sẽ là \[6, 1, 2, 3, 4, 6, 12\].

d. Kết thúc chương trình client.

**Câu hỏi 11:** Một dịch vụ web được định nghĩa và mô tả trong tệp DataService?wsdl, được triển khai trên server để xử lý các bài toán với dữ liệu nguyên thủy.

Yêu cầu: Viết chương trình tại máy trạm (WS client) để giao tiếp với DataService thực hiện các công việc sau:

a. Triệu gọi phương thức getData với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng số nguyên (int\[\]) từ server. Ví dụ: 7602,9136,1090,34319,7830,6179,10584,20166,28199,30250,32179,22544,3222,10320,30590,19279

b. Thực hiện tìm số lớn nhất có thể tạo dược từ a,b,c,d...

c. Triệu gọi phương thức submitData(String studentCode, String qCode, String data) để gửi kết quả tổng đã tính được trở lại server. Ví dụ: 91367830760261793431932223217930590302502819922544201661927910901058410320

d. Kết thúc chương trình client.

**4.2.**           **Character  Web Service**

**Câu hỏi 1**: Một dịch vụ web được định nghĩa và mô tả trong tệp CharacterService?wsdl, được triển khai trên server để xử lý các bài toán về chuỗi và ký tự.

Yêu cầu: Viết chương trình tại máy trạm (WS client) để giao tiếp với CharacterService thực hiện các công việc sau:

a. Triệu gọi phương thức requestCharacter với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng ký tự (char\[\]) từ server.

b. Sắp xếp mảng ký tự nhận được theo thứ tự từ điển (alphabetical order).

c. Triệu gọi phương thức submitCharacter(String studentCode, String qCode, char\[\] data) để gửi mảng ký tự đã sắp xếp trở lại server.

Ví dụ: Nếu mảng ký tự nhận được từ phương thức requestCharacter là \['d', 'a', 'c', 'b'\], sau khi sắp xếp theo thứ tự từ điển, mảng kết quả sẽ là \['a', 'b', 'c', 'd'\]. Mảng này sẽ được gửi lại server qua phương thức submitCharacter.

d. Kết thúc chương trình client.

**Câu hỏi 2:** Một dịch vụ web được định nghĩa và mô tả trong tệp CharacterService?wsdl, được triển khai trên server để xử lý các bài toán về chuỗi và ký tự.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với CharacterService thực hiện các công việc sau:

a. Triệu gọi phương thức requestCharacter với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng ký tự (char\[\]) từ server.

b. Thực hiện xoay vòng các ký tự trong mảng theo chiều phải, số lần xoay vòng bằng đúng kích thước của mảng ký tự đã nhận được.

c. Triệu gọi phương thức submitCharacter(String studentCode, String qCode, char\[\] data) để gửi mảng ký tự đã xoay vòng trở lại server.

Ví dụ: Nếu mảng ký tự nhận được từ phương thức requestCharacter là \['a', 'b', 'c', 'd'\], kích thước mảng là 4, thực hiện xoay vòng phải 4 lần sẽ trả lại mảng \['b', 'c', 'd', 'a'\]. Mảng này sẽ được gửi lại server qua phương thức submitCharacter.

d. Kết thúc chương trình client.

**Câu hỏi 3:** Một dịch vụ web được định nghĩa và mô tả trong tệp CharacterService?wsdl, được triển khai trên server để xử lý các bài toán về chuỗi và ký tự.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với CharacterService thực hiện các công việc sau:

a. Triệu gọi phương thức requestString với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một chuỗi (String) từ server. Chuỗi có thể chứa các từ được phân tách bằng dấu cách hoặc dấu gạch dưới.

b. Chuyển đổi chuỗi đã nhận được sang ba định dạng khác nhau:

·        PascalCase: Mỗi từ bắt đầu bằng chữ in hoa, không có khoảng cách giữa các từ.

·        camelCase: Từ đầu tiên viết thường, các từ tiếp theo viết hoa chữ cái đầu và viết liền nhau.

·        snake\_case: Các từ được viết thường và nối với nhau bằng dấu gạch dưới.

c. Triệu gọi phương thức submitCharacter(String studentCode, String qCode, String\[\] data) để gửi mảng kết quả chứa ba chuỗi đã định dạng trở lại server, theo thứ tự: PascalCase, camelCase, snake\_case.

Ví dụ: Nếu chuỗi nhận được từ phương thức requestCharacter là "hello world example", các chuỗi kết quả sẽ là:

·        PascalCase: "HelloWorldExample"

·        camelCase: "helloWorldExample"

·        snake\_case: "hello\_world\_example"

Mảng kết quả sẽ là \["HelloWorldExample", "helloWorldExample", "hello\_world\_example"\], và sẽ được gửi lại server qua phương thức submitCharacter.

d. Kết thúc chương trình client.

 

**Câu hỏi 4:** Một dịch vụ web được định nghĩa và mô tả trong tệp CharacterService?wsdl, được triển khai trên server để xử lý các bài toán về chuỗi và ký tự.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với CharacterService thực hiện các công việc sau:

a. Triệu gọi phương thức requestString với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một chuỗi (String) từ server. Chuỗi có thể chứa các ký tự đặc biệt và khoảng trắng.

b. Tạo một chuỗi mới từ chuỗi nhận được bằng cách:

·        Loại bỏ tất cả các ký tự đặc biệt, số, chỉ các ký tự chữ cái.

·        Đảo ngược chuỗi kết quả sau khi đã loại bỏ các ký tự đặc biệt.

c. Triệu gọi phương thức submitCharacter(String studentCode, String qCode, String data) để gửi chuỗi đã được làm sạch và đảo ngược trở lại server.

Ví dụ: Nếu chuỗi nhận được từ phương thức requestString là "hello@ world\! 2024", sau khi loại bỏ các ký tự đặc biệt sẽ thành "helloworld", và khi đảo ngược sẽ là "dlrowolleh". Chuỗi kết quả "dlrowolleh" sẽ được gửi lại server qua phương thức submitCharacter.

d. Kết thúc chương trình client.                    	

**Câu hỏi 5:** Một dịch vụ web được định nghĩa và mô tả trong tệp CharacterService?wsdl, được triển khai trên server để xử lý các bài toán về chuỗi và ký tự.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với CharacterService thực hiện các công việc sau:

a. Triệu gọi phương thức requestString với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một chuỗi (String) từ server. Chuỗi này có thể chứa các từ và khoảng trắng.

b. Xử lý chuỗi nhận được để tìm từ có độ dài lớn nhất và từ có độ dài nhỏ nhất trong chuỗi. Nếu có nhiều từ có cùng độ dài lớn nhất hoặc nhỏ nhất, chọn từ xuất hiện đầu tiên trong chuỗi.

c. Tạo một chuỗi mới theo định dạng: "\[từ lớn nhất\]; \[từ nhỏ nhất\]".

d. Triệu gọi phương thức submitCharacter(String studentCode, String qCode, String data) để gửi chuỗi kết quả đã xử lý trở lại server.

Ví dụ: Nếu chuỗi nhận được từ phương thức requestCharacter là "this is a sample test", từ có độ dài lớn nhất là "sample" và từ có độ dài nhỏ nhất là "a". Chuỗi kết quả sẽ là "sample; a", và được gửi lại server qua phương thức submitCharacter.

e. Kết thúc chương trình client.

**Câu hỏi 6:** Một dịch vụ web được định nghĩa và mô tả trong tệp CharacterService?wsdl, được triển khai trên server để xử lý các bài toán về chuỗi và ký tự.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với CharacterService thực hiện các công việc sau:

a. Triệu gọi phương thức requestStringArray với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng chuỗi (String\[\]) từ server.

b. Xác định từ có độ dài lớn nhất và từ có độ dài nhỏ nhất trong mảng chuỗi. Nếu có nhiều từ có cùng độ dài lớn nhất hoặc nhỏ nhất, chọn từ xuất hiện đầu tiên trong mảng.

c. Tạo một chuỗi mới theo định dạng: "Longest; Shortest".

d. Triệu gọi phương thức submitCharacter(String studentCode, String qCode, String data) để gửi chuỗi kết quả đã xử lý trở lại server.

Ví dụ: Nếu mảng chuỗi nhận được từ phương thức requestCharacter là \["apple", "banana", "fig", "pineapple"\], từ có độ dài lớn nhất là "pineapple" và từ có độ dài nhỏ nhất là "fig". Chuỗi kết quả sẽ là "pineapple;fig", và được gửi lại server qua phương thức submitCharacter.

e. Kết thúc chương trình client.

**Câu hỏi 7:** Một dịch vụ web được định nghĩa và mô tả trong tệp CharacterService?wsdl, được triển khai trên server để xử lý các bài toán về chuỗi và ký tự.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với CharacterService thực hiện các công việc sau:

a. Triệu gọi phương thức requestStringArray với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng chuỗi (String\[\]) từ server.

b. Sắp xếp mảng theo độ dài của từ theo thứ tự tăng dần độ dài của từ.

c. Triệu gọi phương thức submitCharacter(String studentCode, String qCode, String\[\] data) để gửi mảng chuỗi đã sắp xếp trở lại server.

Ví dụ: Nếu mảng chuỗi nhận được từ phương thức requestCharacter là \["apple", "banana", "fig", "pineapple"\] mảng sắp xếp tăng dần theo độ dài sẽ là \["fig", "apple", "banana", "pineapple"\].

d. Kết thúc chương trình client.

**Câu hỏi 8:** Một dịch vụ web được định nghĩa và mô tả trong tệp CharacterService?wsdl, được triển khai trên server để xử lý các bài toán về chuỗi và ký tự.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với CharacterService thực hiện các công việc sau:

a. Triệu gọi phương thức requestStringArray với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng chuỗi (String\[\]) từ server.

b. Phân loại các từ trong mảng chuỗi thành các nhóm có cùng số lượng nguyên âm. Tạo một chuỗi cho mỗi nhóm, trong đó liệt kê các từ cách nhau bằng dấu phẩy, và sắp xếp các từ theo thứ tự từ điển trong mỗi nhóm.

c. Triệu gọi phương thức submitCharacter(String studentCode, String qCode, String\[\] data) để gửi mảng chuỗi kết quả trở lại server, trong đó mỗi phần tử là một nhóm từ với cùng số lượng nguyên âm.

Ví dụ: Nếu mảng chuỗi nhận được từ phương thức requestCharacter là \["apple", "banana", "pear", "grape", "kiwi"\], các nhóm có thể là:

·        Nhóm 2 nguyên âm: "apple, banana"

·        Nhóm 1 nguyên âm: "grape, kiwi, pear"

Mảng kết quả sẽ là \["apple, banana", "grape, kiwi, pear"\], và mảng này sẽ được gửi lại server qua phương thức submitCharacter.

d. Kết thúc chương trình client.

**Câu hỏi 9:** Một dịch vụ web được định nghĩa và mô tả trong tệp CharacterService?wsdl, được triển khai trên server để xử lý các bài toán về chuỗi và ký tự.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với CharacterService thực hiện các công việc sau:

a. Triệu gọi phương thức requestStringArray với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một mảng chuỗi (String\[\]) từ server.

b. Sắp xếp các chuỗi trong mảng theo số lượng nguyên âm tăng dần. Nếu hai chuỗi có cùng số lượng nguyên âm, giữ nguyên thứ tự xuất hiện ban đầu của chúng trong mảng.

c. Triệu gọi phương thức submitCharacter(String studentCode, String qCode, String\[\] data) để gửi mảng chuỗi đã sắp xếp trở lại server.

Ví dụ: Nếu mảng chuỗi nhận được từ phương thức requestCharacter là \["apple", "kiwi", "banana", "pear"\], số lượng nguyên âm trong các từ là:

·        "apple" có 2 nguyên âm

·        "kiwi" có 2 nguyên âm

·        "pear" có 2 nguyên âm

·        "banana" có 3 nguyên âm

Sau khi sắp xếp theo số lượng nguyên âm tăng dần, kết quả sẽ là \["apple", "kiwi", "pear", , "banana"\]. Mảng này sẽ được gửi lại server qua phương thức submitCharacter.

d. Kết thúc chương trình client.

**Câu hỏi 10:** Một dịch vụ web (hỗ trợ SOAP version 1.1) được định nghĩa và mô tả trong tệp CharacterService.wsdl, được triển khai trên server tại URL http://\<Exam\_IP\>:2221/CharacterService?wsdl để xử lý các bài toán về chuỗi và ký tự.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với CharacterService thực hiện các công việc sau:

a. Triệu gọi phương thức requestCharacter với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một danh sách ký tự (List\<Integer\>) từ server.

b. Thực hiện xoay vòng các ký tự trong danh sách theo chiều phải, số lần xoay vòng bằng đúng giá trị nguyên trong bảng mã ASCII của ký tự đầu tiên.

c. Triệu gọi phương thức submitCharacterCharArray(String studentCode, String qCode, List\<Integer\> data) để gửi mảng ký tự đã xoay vòng trở lại server.

Ví dụ: Nếu mảng ký tự nhận được từ phương thức requestCharacter là \['a', 'b', 'c', 'd'\], giá trị nguyên của ký tự 'a' trong bảng mã ASCII là 97, thực hiện xoay vòng phải 97 lần sẽ trả lại mảng \['d', 'a', 'b', 'c'\]. Mảng này sẽ được gửi lại server qua phương thức submitCharacterCharArray.

d. Kết thúc chương trình client.

**4.3.**           **Object Web Service**

**Câu hỏi 1:** Một dịch vụ web được định nghĩa và mô tả trong tệp ObjectService?wsdl, được triển khai trên server để xử lý các bài toán với đối tượng.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestObject với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một đối tượng WS.ProductY từ server. Đối tượng này có các thuộc tính:

·        price (giá gốc): float, đại diện cho giá của sản phẩm.

·        taxRate (thuế): float, đại diện cho phần trăm thuế áp dụng trên giá gốc.

·        discount (chiết khấu): float, đại diện cho phần trăm chiết khấu áp dụng trên giá gốc.

b. Thực hiện

·        Tính toán giá cuối cùng của sản phẩm (finalPrice) theo công thức:

    	           	finalPrice \= price \* (1 \+ taxRate / 100\) \* (1 \- discount / 100\)

·        Cập nhật thuộc tính finalPrice trong đối tượng Product với giá trị đã tính toán.

c. Triệu gọi phương thức submitObject(String studentCode, String qCode, Object object) để gửi đối tượng ProductY với giá cuối cùng đã được tính toán trở lại server.

Ví dụ: Nếu đối tượng ProductY có các thuộc tính price \= 100.0, taxRate \= 10.0, và discount \= 5.0, thì finalPrice sẽ được tính là:

	                	finalPrice \= 100 \* (1 \+ 10/100) \* (1 \- 5/100) \= 104.5

Đối tượng ProductY với giá trị finalPrice \= 104.5 sẽ được gửi lại server qua phương thức submitObject.

d. Kết thúc chương trình client.

**Câu hỏi 2:** Một dịch vụ web được định nghĩa và mô tả trong tệp ObjectService?wsdl, được triển khai trên server để xử lý các bài toán với đối tượng.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestObject với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một đối tượng WS.Employee từ server. Đối tượng này có các thuộc tính:

·        startDate: kiểu Date, đại diện cho ngày bắt đầu công việc của nhân viên.

·        endDate: kiểu Date, đại diện cho ngày kết thúc công việc của nhân viên.

b. Tính toán số ngày làm việc (workingDays) giữa startDate và endDate, loại trừ các ngày cuối tuần (thứ Bảy và Chủ Nhật). Cập nhật thuộc tính workingDays trong đối tượng Employee với giá trị đã tính toán.

c. Triệu gọi phương thức submitObject(String studentCode, String qCode, Object object) để gửi đối tượng Employee với số ngày làm việc đã được tính toán trở lại server.

Ví dụ: Nếu đối tượng Employee có startDate là 01-09-2023 (thứ Sáu) và endDate là 07-09-2023 (thứ Năm), số ngày làm việc sẽ tính từ ngày 01-09 đến 07-09, loại trừ ngày cuối tuần, kết quả là 5 ngày làm việc.

Đối tượng Employee với giá trị workingDays \= 5 sẽ được gửi lại server qua phương thức submitObject.

d. Kết thúc chương trình client.

**Câu hỏi 3:** Một dịch vụ web được định nghĩa và mô tả trong tệp ObjectService?wsdl, được triển khai trên server để xử lý các bài toán với đối tượng.

Yêu cầu: Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestObject với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một danh sách đối tượng WS.EmployeeY từ server. Mỗi đối tượng Employee có các thuộc tính:

·        name: kiểu String, đại diện cho tên của nhân viên.

·        startDate: kiểu Date, đại diện cho ngày bắt đầu làm việc của nhân viên.

b. Sắp xếp danh sách Employee theo thứ tự thâm niên từ cao đến thấp (người có ngày bắt đầu làm việc sớm nhất sẽ đứng đầu danh sách).

	Nếu hai nhân viên có cùng ngày bắt đầu làm việc, giữ nguyên thứ tự ban đầu của họ trong danh sách.

c. Triệu gọi phương thức submitObject(String studentCode, String qCode, List\<Object\> data) để gửi danh sách nhân viên đã sắp xếp trở lại server.

d. Kết thúc chương trình client.

**Câu hỏi 4:** Một dịch vụ web được định nghĩa và mô tả trong tệp ObjectService?wsdl, được triển khai trên server để xử lý các bài toán với đối tượng.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestObject với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một danh sách đối tượng WS.Student từ server. Mỗi đối tượng Student có các thuộc tính:

·        name: kiểu String, đại diện cho tên của sinh viên.

·        score: kiểu float, đại diện cho điểm trung bình của sinh viên.

b. Thực hiện tạo danh sách phân nhóm các sinh viên dựa trên điểm trung bình theo các mức sau:  A: điểm từ 8.0 trở lên; B: điểm từ 6.5 đến dưới 8.0; C: điểm từ 5.0 đến dưới 6.5; D: điểm dưới 5.0

c. Triệu gọi phương thức submitObject(String studentCode, String qCode, List\<String\[\]\> data) để gửi danh sách nhóm sinh viên đã phân loại trở lại server.

d. Kết thúc chương trình client.

**Câu hỏi 5:** Một dịch vụ web được định nghĩa và mô tả trong tệp ObjectService?wsdl, được triển khai trên server để xử lý các bài toán với đối tượng.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestObject với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về danh sách đối tượng WS.Order từ server. Mỗi đối tượng Order có các thuộc tính:

·        customerId: kiểu String, đại diện cho mã khách hàng.

·        amount: kiểu float, đại diện cho giá trị của đơn hàng.

·        status: kiểu String, đại diện cho trạng thái của đơn hàng, với các trạng thái có thể là "completed", "pending", hoặc "canceled".

b. Thực hiện lọc và chỉ giữ lại các hóa đơn của khách hàng có tổng giá trị đơn hàng cao nhất

c. Triệu gọi phương thức submitObject(String studentCode, String qCode, List\<Object\> data) để gửi danh sách hóa đơn của khách hàng có tổng giá trị đơn hàng cao nhất.

d. Kết thúc chương trình client.

**Câu hỏi 6:** Một dịch vụ web được định nghĩa và mô tả trong tệp ObjectService?wsdl, được triển khai trên server để xử lý các bài toán với đối tượng.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestObject với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về danh sách đối tượng WS.OrderY từ server. Mỗi đối tượng Order có các thuộc tính:

·        orderId: kiểu String, đại diện cho mã đơn hàng.

·        orderDate: kiểu Date, đại diện cho ngày đặt hàng.

·        status: kiểu String, đại diện cho trạng thái đơn hàng, với các trạng thái có thể là "pending", "processing", hoặc "completed".

·        customerId: kiểu String, đại diện cho mã khách hàng.

b. Lọc ra các đơn hàng có trạng thái là "pending" hoặc "processing" và có ngày đặt hàng (orderDate) trong vòng 30 ngày trở lại từ ngày hiện tại \-\> để tạo danh sách các đơn hàng cần được ưu tiên xử lý.

c. Triệu gọi phương thức submitObject(String studentCode, String qCode, List\<Object\> data) để gửi danh sách đơn hàng đã được lọc trở lại server.

d. Kết thúc chương trình client.

**Câu hỏi 7**: Một dịch vụ web được định nghĩa và mô tả trong tệp ObjectService?wsdl, được triển khai trên server để xử lý các bài toán với đối tượng.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestObject với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về danh sách đối tượng WS.StudentY từ server. Mỗi đối tượng Student có các thuộc tính:

·        studentId: kiểu String, đại diện cho mã sinh viên.

·        name: kiểu String, đại diện cho tên sinh viên.

·        subject: kiểu String, đại diện cho tên môn học.

·        score: kiểu float, đại diện cho điểm số của sinh viên trong môn học.

b. Thực hiện: Lọc và giữ lại sinh viên có điểm số cao nhất theo từng môn học

c. Triệu gọi phương thức submitObject(String studentCode, String qCode, List\< StudentY\> data) để gửi danh sách sinh viên đạt điểm cao nhất theo từng môn học trở lại server.

d. Kết thúc chương trình client.

**Câu hỏi 8:** Một dịch vụ web được định nghĩa và mô tả trong tệp ObjectService?wsdl, được triển khai trên server để xử lý các bài toán với đối tượng.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestObject với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về danh sách đối tượng WS.Project từ server. Mỗi đối tượng Project có các thuộc tính:

·        projectId: kiểu String, đại diện cho mã dự án.

·        projectName: kiểu String, đại diện cho tên dự án.

·        completionPercentage: kiểu float, đại diện cho tỷ lệ hoàn thành của dự án (tính theo %).

·        dueDate: kiểu Date, đại diện cho hạn hoàn thành của dự án.

b. Lọc và giữ lại các dự án có completionPercentage từ 80% trở lên và có hạn hoàn thành (dueDate) trong vòng 15 ngày tới (tính từ ngày hiện tại).

c. Triệu gọi phương thức submitObject(String studentCode, String qCode, List\<Object\> data) để gửi danh sách các dự án gần hoàn thành và cần ưu tiên trở lại server.

d. Kết thúc chương trình client.  	

**Câu hỏi 9:** Một dịch vụ web được định nghĩa và mô tả trong tệp ObjectService?wsdl, được triển khai trên server để xử lý các bài toán với đối tượng.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestObject với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về danh sách đối tượng WS.Customer từ server. Mỗi đối tượng Customer có các thuộc tính:

·        customerId: kiểu String, đại diện cho mã khách hàng.

·        location: kiểu String, đại diện cho địa điểm của khách hàng.

·        purchaseCount: kiểu int, đại diện cho số lần mua hàng của khách hàng.

·        totalSpent: kiểu float, đại diện cho tổng số tiền đã chi tiêu của khách hàng.

b. Lọc và giữ lại các khách hàng tại từng địa điểm (location) có totalSpent lớn hơn 5000 và có purchaseCount từ 5 trở lên.

c. Triệu gọi phương thức submitObject(String studentCode, String qCode, List\<Customer\> data) để gửi danh sách các khách hàng tiềm năng theo từng địa điểm trở lại server.

d. Kết thúc chương trình client.

**Câu hỏi 10:** Một dịch vụ web được định nghĩa và mô tả trong tệp ObjectService?wsdl, được triển khai trên server để xử lý các bài toán với đối tượng.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestObject với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về danh sách đối tượng WS.CustomerY từ server. Mỗi đối tượng CustomerY có các thuộc tính:

	customerId: kiểu String, đại diện cho mã khách hàng.

    lastTransactionDate: kiểu Date, đại diện cho ngày giao dịch gần nhất của khách hàng.

b. Lọc và giữ lại các khách hàng chưa có giao dịch nào trong vòng 6 tháng qua (so với ngày hiện tại).

c. Triệu gọi phương thức submitObject(String studentCode, String qCode, List\< CustomerY\> data) để gửi danh sách các khách hàng không hoạt động trong 6 tháng trở lại server.

d. Kết thúc chương trình client.

**Câu hỏi 11:** \[Mã câu hỏi (qCode): 4vSY5zKb\]. Một dịch vụ web (hỗ trợ SOAP version 1.1) được định nghĩa và mô tả trong tệp ObjectService.wsdl, được triển khai trên server tại URL http://\<Exam\_IP\>:8080/JNPWS/ObjectService?wsdl để xử lý các bài toán với đối tượng.

**Yêu cầu:** Viết chương trình tại máy trạm (WS client) để giao tiếp với ObjectService thực hiện các công việc sau:

a. Triệu gọi phương thức requestListStudent với tham số đầu vào là mã sinh viên (studentCode) và mã câu hỏi (qCode) để nhận về một danh sách đối tượng Student từ server. Mỗi đối tượng Student có các thuộc tính:

·        name: kiểu String, đại diện cho tên của sinh viên.

·        score: kiểu float, đại diện cho điểm trung bình của sinh viên.

b. Thực hiện lọc và giữ lại các sinh viên có điểm thuộc nhóm A, D. Biết rằng điểm các mức sau:

·        A: điểm từ 8.0 trở lên

·        B: điểm từ 6.5 đến dưới 8.0

·        C: điểm từ 5.0 đến dưới 6.5

·        D: điểm dưới 5.0

c. Triệu gọi phương thức submitListStudent(String studentCode, String qCode, List\<Student\> students) để gửi danh sách sinh viên thuộc nhóm A và D.

d. Kết thúc chương trình client.

