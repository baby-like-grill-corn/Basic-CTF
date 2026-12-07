# Bố cục quy trình

Khi một chương trình chạy trên máy tính, máy tính sẽ chạy chương trình đó như một tiến trình. Kiến trúc máy tính hiện nay cho phép nhiều tiến trình chạy đồng thời (cùng một lúc bởi một máy tính). Mặc dù các tiến trình này có vẻ như đang chạy cùng một lúc, nhưng trên thực tế, máy tính chuyển đổi giữa các tiến trình rất nhanh và khiến cho chúng trông như đang chạy đồng thời. Việc chuyển đổi giữa các tiến trình được gọi là chuyển đổi ngữ cảnh. Vì mỗi tiến trình có thể cần thông tin khác nhau để chạy (ví dụ: lệnh hiện tại cần thực thi), hệ điều hành phải theo dõi tất cả thông tin trong một tiến trình. Bộ nhớ trong tiến trình được tổ chức theo trình tự và có bố cục như sau:

<img width="305" height="319" alt="KmWsaIs" src="https://github.com/user-attachments/assets/7c1d1763-bfa0-43f2-aadd-1309e2267055" />

1. Ngăn xếp người dùng chứa thông tin cần thiết để chạy chương trình. Thông tin này bao gồm con trỏ chương trình hiện tại, các thanh ghi đã lưu và nhiều thông tin khác (chúng ta sẽ đi vào chi tiết ở phần tiếp theo). Phần sau ngăn xếp người dùng là bộ nhớ không được sử dụng và được dùng trong trường hợp ngăn xếp mở rộng (hướng xuống).
2. Các vùng thư viện dùng chung được sử dụng để liên kết tĩnh hoặc động các thư viện mà chương trình sử dụng.
3. Vùng nhớ heap tăng và giảm một cách linh hoạt tùy thuộc vào việc chương trình có cấp phát bộ nhớ động hay không. Lưu ý rằng có một vùng nhớ chưa được cấp phát nằm phía trên vùng nhớ heap, vùng nhớ này sẽ được sử dụng trong trường hợp kích thước của vùng nhớ heap tăng lên.
4. Mã chương trình và dữ liệu lưu trữ các biến có thể thực thi và khởi tạo của chương trình.

# Quy trình x86-64

<img width="299" height="492" alt="YITSp30" src="https://github.com/user-attachments/assets/e9b5e5da-38a5-4af4-997c-1a570b363f56" />

Một chương trình thường bao gồm nhiều hàm và cần có cách để theo dõi hàm nào đã được gọi và dữ liệu nào được truyền từ hàm này sang hàm khác. Ngăn xếp là một vùng bộ nhớ có địa chỉ liên tục và được sử dụng để dễ dàng truyền điều khiển và dữ liệu giữa các hàm. Đỉnh của ngăn xếp nằm ở địa chỉ bộ nhớ thấp nhất và ngăn xếp phát triển về phía các địa chỉ bộ nhớ thấp hơn. Các thao tác phổ biến nhất của ngăn xếp là:

Đẩy (Push) : được sử dụng để thêm dữ liệu vào ngăn xếp.

Popping : dùng để loại bỏ dữ liệu khỏi ngăn xếp.

## push var
Đây là câu lệnh hợp ngữ để đẩy một giá trị vào ngăn xếp. Nó thực hiện các bước sau:

1. Sử dụng biến hoặc giá trị được lưu trữ trong vị trí bộ nhớ của biến.

<img width="341" height="193" alt="TFH7KDf" src="https://github.com/user-attachments/assets/936c4210-a886-41be-bc9c-e22391fe9c24" />

2. Giảm con trỏ ngăn xếp (còn gọi là rsp) đi 8.
3. Ghi giá trị trên vào vị trí mới của biến rsp, hiện là đỉnh của ngăn xếp.
<img width="337" height="255" alt="fLz86wR" src="https://github.com/user-attachments/assets/d195174a-1f00-46cc-b453-55c3410b2e88" />

## pop var

Đây là một lệnh hợp ngữ để đọc một giá trị và lấy nó ra khỏi ngăn xếp. Nó thực hiện các bước sau:

1. Đọc giá trị tại địa chỉ được chỉ định bởi con trỏ ngăn xếp.

Stack Bottom()

<img width="237" height="215" alt="tuH0By9" src="https://github.com/user-attachments/assets/d1b6116b-d713-4f40-84a1-6c0dc58730f6" />

Đỉnh ngăn xếp (vị trí bộ nhớ 0x0) ( rsptrỏ vào đây)

2. Lưu giá trị đã đọc vào rspbiến var
3. Tăng con trỏ ngăn xếp lên 8.

Điều quan trọng cần lưu ý là bộ nhớ không thay đổi khi lấy giá trị từ ngăn xếp - chỉ có giá trị của con trỏ ngăn xếp thay đổi!

Mỗi chương trình đã biên dịch có thể bao gồm nhiều hàm, trong đó mỗi hàm cần lưu trữ các biến cục bộ, các đối số được truyền cho hàm và nhiều thứ khác. Để dễ quản lý, mỗi hàm có một khung ngăn xếp riêng biệt, trong đó mỗi khung ngăn xếp mới được cấp phát khi hàm được gọi và được giải phóng khi hàm kết thúc.

<img width="242" height="152" alt="0OsNBwQ" src="https://github.com/user-attachments/assets/ff337fe0-e3d9-4a75-a925-dc6636ddd885" />

Điều này rất dễ giải thích bằng một ví dụ. Hãy xem xét hai hàm số sau:
```
int add(int a, int b){
   int new = a + b;
   return new;
}

int calc(int a, int b){
   int final = add(a, b);
   return final;
}

calc(4, 5)
```
# Các thủ tục tiếp tục

Phần giải thích này giả định rằng điểm thực thi hiện tại nằm bên trong hàm calc. Trong trường hợp này, calc được gọi là hàm gọi và add được gọi là hàm được gọi. Sau đây là mã hợp ngữ bên trong hàm calc.

<img width="685" height="388" alt="unnamed" src="https://github.com/user-attachments/assets/53cf4685-56de-4e8a-a462-8961600d54f5" /> </br>

<img width="264" height="126" alt="14sqeAZ" src="https://github.com/user-attachments/assets/5b000455-f9da-4ebd-8578-6db6978227aa" /></br>

Hàm add được gọi bằng toán hạng call trong ngôn ngữ assembly, trong trường hợp này là callq sym.add. Toán hạng call có thể nhận một nhãn làm đối số (ví dụ: tên hàm), hoặc nó có thể nhận một địa chỉ bộ nhớ làm độ lệch đến vị trí bắt đầu của hàm dưới dạng call *value. Sau khi hàm add được gọi (và sau khi nó hoàn thành), chương trình cần biết điểm nào để tiếp tục trong chương trình. Để làm điều này, máy tính đẩy địa chỉ của lệnh tiếp theo lên ngăn xếp, trong trường hợp này là địa chỉ của lệnh trên dòng chứa movl %eax, local_4h. Sau đó, chương trình sẽ cấp phát một khung ngăn xếp cho hàm mới, thay đổi con trỏ lệnh hiện tại thành lệnh đầu tiên trong hàm, thay đổi con trỏ ngăn xếp (rsp) thành đỉnh của ngăn xếp, và thay đổi con trỏ khung (rbp) để trỏ đến điểm bắt đầu của khung mới.</br>

<img width="644" height="328" alt="unnamed" src="https://github.com/user-attachments/assets/51bc2275-8125-407a-b116-c0dd86026065" /></br>

<img width="203" height="196" alt="BZMUlMe" src="https://github.com/user-attachments/assets/f1c6d670-19ed-4675-b9f8-4c177bf1b535" /></br>
Sau khi hàm hoàn thành việc thực thi, nó sẽ gọi lệnh trả về (retq). Lệnh này sẽ lấy giá trị của địa chỉ trả về từ ngăn xếp, giải phóng khung ngăn xếp cho hàm add, thay đổi con trỏ lệnh thành giá trị của địa chỉ trả về, thay đổi con trỏ ngăn xếp (rsp) thành đỉnh của ngăn xếp và thay đổi con trỏ khung (rbp) thành khung ngăn xếp của hàm calc.</br>

<img width="201" height="125" alt="VF6LfjU" src="https://github.com/user-attachments/assets/071c7c73-832a-4205-a424-e8fb7536f401" /></br>
<img width="650" height="358" alt="unnamed" src="https://github.com/user-attachments/assets/11530a4e-7ae9-43f2-9a88-c0ad0a56372f" /></br>

Giờ chúng ta đã hiểu cách thức chuyển giao quyền điều khiển thông qua các hàm, hãy cùng xem xét cách thức chuyển giao dữ liệu.

Trong ví dụ trên, chúng ta thấy rằng các hàm nhận tham số. Hàm calc nhận 2 tham số (a và b). Tối đa 6 tham số cho một hàm có thể được lưu trữ trong các thanh ghi sau:
1. rdi
2. rsi
3. rdx
4. rcx
5. r8
6. r9

Lưu ý: rax là một thanh ghi đặc biệt dùng để lưu trữ giá trị trả về của các hàm (nếu có).

Nếu một hàm có thêm tham số, các tham số này sẽ được lưu trữ trên khung ngăn xếp của hàm.

Giờ đây chúng ta có thể thấy rằng một hàm gọi có thể lưu trữ các giá trị trong các thanh ghi của nó, nhưng điều gì xảy ra nếu một hàm được gọi cũng muốn lưu trữ các giá trị trong các thanh ghi? Để đảm bảo các giá trị không bị ghi đè, hàm được gọi trước tiên sẽ lưu trữ các giá trị của các thanh ghi trên khung ngăn xếp của nó, sử dụng các thanh ghi và sau đó tải các giá trị trở lại vào các thanh ghi. Hàm gọi cũng có thể lưu trữ các giá trị trên khung hàm gọi để ngăn các giá trị bị ghi đè. Dưới đây là một số quy tắc về việc thanh ghi nào được lưu bởi hàm gọi và hàm được gọi:

1. rax là thanh ghi được gọi (caller-saved), nghĩa là người gọi hàm phải tự lưu trữ giá trị của nó trước khi gọi hàm.
2. rdi, rsi, rdx, rcx, r8, r9 cũng là thanh ghi caller-saved, thường được sử dụng làm tham số cho hàm.
3. r10, r11 cũng là thanh ghi caller-saved.
4. rbx, r12, r13, r14 là thanh ghi callee-saved, nghĩa là hàm được gọi phải tự lưu trữ giá trị của chúng.
5. rbp cũng là thanh ghi callee-saved, thường được sử dụng như con trỏ khung (frame pointer).
6. rsp là thanh ghi được gọi (caller-saved), nhưng trong một số trường hợp, nó có thể được sử dụng như một thanh ghi callee-saved tùy theo cách triển khai.
#### caller-saved là thanh ghi do hàm gọi (caller) chịu trách nhiệm lưu
#### callee-saved là thanh ghi do hàm được gọi (callee) chịu trách nhiệm lưu (thường được gọi là volatile và non-volatile registers).
Cho đến nay, đây là một ví dụ chi tiết hơn về ngăn xếp thời gian chạy:

<img width="652" height="372" alt="vA0ug3J" src="https://github.com/user-attachments/assets/3528ae5d-931b-435f-bccf-0387e05222f7" />

# Endianess

Trong các chương trình trên, bạn có thể thấy rằng thông tin nhị phân được biểu diễn ở định dạng thập lục phân. Các kiến ​​trúc khác nhau thực tế biểu diễn cùng một số thập lục phân theo những cách khác nhau, và điều này được gọi là Endianess. Hãy lấy giá trị 0x12345678 làm ví dụ. Ở đây, giá trị có trọng số thấp nhất là giá trị bên phải nhất (78) trong khi giá trị có trọng số cao nhất là giá trị bên trái nhất (12).

Little Endian là cách sắp xếp giá trị từ byte có trọng số thấp nhất đến byte có trọng số cao nhất:

<img width="649" height="76" alt="tSYo8AS" src="https://github.com/user-attachments/assets/576388b2-dfed-4874-a6b3-dd619502b012" />

Big Endian là cách sắp xếp giá trị từ byte quan trọng nhất đến byte ít quan trọng nhất.

<img width="657" height="77" alt="ltUjHQ7" src="https://github.com/user-attachments/assets/364cf885-09ab-477b-b787-5b7981416a6a" />

Ở đây, mỗi "giá trị" yêu cầu ít nhất một byte để biểu diễn, như một phần của đối tượng nhiều byte.

# Ghi đè biến

Giờ chúng ta đã xem xét tất cả thông tin cơ bản, hãy cùng tìm hiểu cách thức hoạt động của hiện tượng tràn số. Nếu bạn xem thư mục overflow-1, bạn sẽ thấy một số mã C với một chương trình nhị phân. Mục tiêu của bạn là thay đổi giá trị của biến số nguyên.

<img width="580" height="255" alt="unnamed" src="https://github.com/user-attachments/assets/37e2a82c-e5a6-4b86-908a-a2263760d553" />

Từ đoạn mã C, bạn có thể thấy rằng biến số nguyên và bộ đệm ký tự được cấp phát liền kề nhau - vì bộ nhớ được cấp phát theo từng byte liền kề, bạn có thể giả định rằng biến số nguyên và bộ đệm ký tự được cấp phát cạnh nhau.

Lưu ý: điều này không phải lúc nào cũng đúng. Với cách cấu hình trình biên dịch và ngăn xếp, khi các biến được cấp phát, chúng cần được căn chỉnh theo các giới hạn kích thước cụ thể (ví dụ: 8 byte, 16 byte) để dễ dàng hơn cho việc cấp phát/giải phóng bộ nhớ. Vì vậy, nếu một mảng 12 byte được cấp phát trong trường hợp ngăn xếp được căn chỉnh theo 16 byte, thì cấu trúc bộ nhớ sẽ trông như thế này:

<img width="430" height="74" alt="kjxX8SC" src="https://github.com/user-attachments/assets/9f49e330-8dab-4a7a-81f9-db58c10909b0" />

Trình biên dịch sẽ tự động cộng thêm 4 byte để đảm bảo kích thước của biến phù hợp với kích thước ngăn xếp. Từ hình ảnh ngăn xếp ở trên, ta có thể giả định rằng khung ngăn xếp cho hàm chính trông như thế này:

<img width="311" height="296" alt="lqE6o0S" src="https://github.com/user-attachments/assets/3ff320e0-b887-4b2e-9935-5a367d134cf9" />

Mặc dù ngăn xếp phát triển theo chiều xuống dưới, khi dữ liệu được sao chép/ghi vào bộ đệm, nó được sao chép từ địa chỉ thấp hơn lên địa chỉ cao hơn. Tùy thuộc vào cách dữ liệu được nhập vào bộ đệm, điều đó có nghĩa là có thể ghi đè lên biến số nguyên. Từ mã C, bạn có thể thấy rằng hàm `gets` được sử dụng để nhập dữ liệu vào bộ đệm từ đầu vào chuẩn. Hàm `gets` rất nguy hiểm vì nó không thực sự kiểm tra độ dài - Điều này có nghĩa là bạn có thể nhập nhiều hơn 14 byte dữ liệu, điều này sau đó sẽ ghi đè lên biến số nguyên.

Hãy thử chạy chương trình C trong thư mục này để ghi đè lên biến ở trên!










