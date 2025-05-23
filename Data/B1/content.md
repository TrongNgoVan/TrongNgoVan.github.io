# Xây dựng hệ CSDL lưu trữ và tìm kiếm ảnh đồ vật nhà bếp.

# Mở đầu: Tổng quan về quy trình làm việc của nhóm.

Nhiệm vụ cụ thể của các thành viên được phân công như sau:

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfKujetVKlr1IbboHpupgGJdb9p-GUQ5x_qKqv5OcTLoazgeAsrIOhA0myq1rAl_MxGPsg13c2zgQgEKn73cq7WJ4TFITdS9AvDXvKe1u8WYEr3Z2eczIuq_odcA55dv7nA4Lid?key=OJYEnXY3SH9fS2Z0t0J8ww)

# Phần 1: Thu thập dữ liệu

## I. Đặc điểm chi tiết dữ liệu cần thu thập.

1. Dữ liệu là đồ dùng nhà bếp bao gồm các loại sau: Bếp ( bếp gas ) ; Thớt ( Thớt gỗ ) ; Nồi ( nồi kho, nồi canh ) ; Dao ( Dao gọt hoa quả ) ; Bát (bát ăn cơm ) ; Đĩa ; Thìa ; Đũa gỗ ; Chảo.
2. Mỗi ảnh là 1 vật.
3. Kích thước hình ảnh là tỉ lệ 1:1 ( 300.300 pixel ) ( thực ra sau này khi xử lý, trích xuất đặc trưng vẫn phải đưa về kích thước 300.300 pixel nên chỉ cần tỉ lệ 1:1 là được )
4. Tỉ lệ các vật trong khung hình là như nhau
5. Góc chụp các vật là từ trên xuống ( 45 đến 90 độ )
6. Nền của các ảnh đều là đơn sắc ( màu trắng ).
7. Số lượng: hơn 100 ảnh.
8. Nguồn: Các ảnh được thu thập trên các trang web thông qua Google Search.

## II. Triển khai thu thập dữ liệu.

Trực quan 1 phần các bức ảnh thu thập được.

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXefjYfJkUGdSIw1kzPgKmjFWo3SFqpMbdXGpDeBRyMFdjSkKGQLe79ZZRh8Rw1GI-9Vihyw-1iFBf_zE7m8jsPeBWRrNHqiWPJYMeQDXS4PPOsL218fR03_o8tt2hlTCq6KYF0z?key=OJYEnXY3SH9fS2Z0t0J8ww)

Các bức ảnh thu thập được bao gồm các loại:  Bếp ( bếp gas ) ; Thớt ( Thớt gỗ ) ; Nồi ( nồi kho, nồi canh ) ; Dao ( Dao gọt hoa quả ) ; Bát (bát ăn cơm ) ; Đĩa ; Thìa ; Đũa gỗ ; Chảo.

Dữ liệu đầy đủ nằm ở thư mục sau: [Data chuẩn hóa](https://drive.google.com/drive/folders/17YLlLYAuosEk8L7hhfBzOCTdl7Xcr7fq?usp=sharing)

# Phần 2 : Trích xuất đặc trưng.

## I. Tìm hiểu các loại đặc trưng cơ bản của dữ liệu ảnh nói chung và ảnh đồ bếp nói riêng.

### 1. Các đặc trưng cơ bản của dữ liệu ảnh.

Nhóm em gom các đặc trưng ảnh về hai nhóm cơ bản:

### a. Đặc trưng về màu sắc (ví dụ Phân bố màu sắc)

- Giá trị thông tin: ****Tần suất xuất hiện của các mức màu khác nhau trong ảnh. Thể hiện tông màu chủ đạo, mức độ phân bổ đều hay không giữa các tông màu.
- Lý do lựa chọn**:** Các dụng cụ bếp thường có màu sắc đặc trưng riêng (kim loại, gỗ, nhựa, inox…). Tần suất và sự phân bố màu có thể giúp phân biệt các loại dụng cụ ngay cả khi hình dạng tương đồng.

### b. Đặc trưng về hình dạng

### b.1. Đặc trưng biên, cạnh (ví dụ: thuật toán HOG)

- Giá trị thông tin: Mô tả hướng gradient, độ tương phản tại các vùng có cạnh, từ đó phác họa được cấu trúc chính của vật thể như thân, vành, quai, tay cầm, chân đế…
- Lý do lựa chọn: Giúp nhận diện hình dạng tổng thể, ít bị ảnh hưởng bởi thay đổi nhỏ về ánh sáng, giúp làm nổi bật rìa vật thể.

### b.2. Đặc trưng điểm cục bộ (ví dụ: thuật toán SIFT)

- Giá trị thông tin: Các điểm nổi bật cục bộ (keypoints) mô tả chi tiết hình dạng ở cấp độ nhỏ như chốt, lỗ, mấu nối... không bị ảnh hưởng bởi góc xoay, tỉ lệ.
- Lý do lựa chọn: Giúp nhận diện vật thể trong các tình huống thay đổi góc nhìn( xoay ) , thay đổi độ sáng, hoặc bị che khuất một phần, đảm bảo tính ổn định và chính xác cao.

### 2. Đề xuất các đặc trưng quan trọng với dữ liệu ảnh đồ bếp:

1. Đặc điểm ảnh và nhu cầu truy vấn thực tế:
- Ảnh đồ bếp thường khác nhau chủ yếu ở hình dạng và khi người dùng tìm kiếm, thường ưu tiên theo hình dạng bởi các đồ vật có công năng khác nhau thường khác nhau ở hình dạng.
- Các ảnh đồ bếp khác nhau về màu sắc ( như phân bố màu sắc, kết cấu hoa văn đường nét) như màu sắc bát đũa, bếp, dao kéo thì không đem lại quá nhiều thông tin, hay sự khác biệt về công năng, về nhu cầu cần tìm kiếm đồ dùng nhà bếp của người tiêu dùng, đương nhiên một số thứ như chất liệu nồi ( inox, sứ, gang thép…) khác nhau có thể tạo nên màu sắc khác nhau, tuy nhiên cũng không quá nhiều và quan trọng bằng hình dạng.
1. Kết luận các đặc trưng quan trọng:
- Thông qua phân tích trên, nhóm quyết định tập trung và đánh trọng số cao cho đặc trưng quan trọng là hình dạng ( bao gồm biên cạnh và điểm cục bộ ), đặc trưng về màu sắc ( phân bố ) vẫn cần tuy nhiên trọng số thấp trong việc ảnh hưởng đến kết quả truy vấn.

## II. Đề xuất các phương pháp trích xuất đặc trưng. ( ứng với các thuộc tính lưu trong CSDL)

### 1. Với đặc trưng quan trọng chủ yếu là hình dạng.

1. Thuật toán HOG ( Biên, cạnh ):

Tư tưởng của thuật toán: HOG trích xuất đặc trưng dựa trên sự phân bố hướng gradient( đạo hàm theo không gian) tại các vùng nhỏ trong ảnh (các ô lưới). Mỗi pixel được tính gradient (hướng và độ lớn), sau đó gom lại thành histogram theo hướng, từ đó biểu diễn cấu trúc biên, cạnh, hình khối trong ảnh.

Ưu điểm: Mô tả tốt hình dạng tổng thể, biên và cạnh. Tương đối ổn định với thay đổi ánh sáng nhỏ. Đơn giản, nhanh và hiệu quả với các đối tượng có hình dạng đặc trưng rõ ràng.

Nhược điểm: Nhạy cảm với phép biến đổi xoay ảnh, phóng to, thu nhỏ (scale). Không trích xuất được hoặc hay bị nhiễu bởi các chi tiết cục bộ nhỏ hoặc không rõ ràng về hướng cạnh.

1. Thuật toán SIFT ( Điểm cục bộ ): ( Đề xuất cải tiến nhược điểm của HOG )

Tư tưởng của thuật toán: Để giải quyết nhược điểm của HOG, SIFT phát hiện các keypoints cục bộ ổn định tại các điểm đặc trưng của ảnh (ví dụ: góc cạnh, điểm thay đổi mạnh về độ sáng), rồi mô tả chúng bằng histogram gradient theo hướng trong vùng lân cận. Các keypoint và descriptor đều bất biến với scale, xoay, và ánh sáng.

Ưu điểm: Bất biến với xoay, scale, ánh sáng. Hiệu quả cao trong việc so khớp ảnh dù bị biến đổi (ví dụ ảnh xoay, ảnh thu nhỏ).

Nhược điểm: Tính toán ( trích xuất đặc trưng) tương đối tốn thời gian hơn so với các thuật toán đơn giản như HOG ( Tuy nhiên vector đặc trưng lại ngắn hơn HOG nên so sánh nhanh hơn)

### 2. Với đặc trưng thứ yếu là màu sắc. ( Thuật toán phân bố tần suất màu sắc )

Tư tưởng của thuật toán: Phân tích tần suất xuất hiện của các mức màu (ví dụ như trong không gian màu RGB) trên toàn bộ ảnh. Mỗi ảnh được biểu diễn bằng một vector gồm các giá trị histogram -  ví dụ, histogram 256 mức màu sẽ cho ra vector 256 chiều với mỗi phần tử là số lần xuất hiện của mức màu tương ứng.

Ưu điểm: Dễ tính toán, nhanh. Ổn định với biến dạng hình học: vật thể bị xoay, co giãn vẫn giữ tông màu. Biểu diễn tốt sắc thái màu tổng thể của ảnh (tông màu chủ đạo, vùng màu đậm nhạt).

Nhược điểm: Kém hiệu quả với ảnh có màu sắc gần giống nhau nhưng hình dạng khác nhau. Dễ bị ảnh hưởng bởi ánh sáng môi trường nếu dùng không gian màu RGB.

Đề xuất cải tiến nhược điểm:

### a. Biểu đồ tần suất tích lũy (Cumulative Histogram – CH):

Thay vì chỉ tính số lần xuất hiện của từng mức màu, nhóm em dùng tích lũy:

  **CHi=j ≤ i ∑ hj**

Tác dụng: Làm mượt histogram, tăng độ ổn định với nhiễu hoặc thay đổi ánh sáng nhỏ.

### b. Biểu đồ tần suất theo trọng số (Pixel-wise Weighted Histogram – PWH):

Chọn N màu đại diện (ví dụ bằng K-means). Với mỗi pixel, tính khoảng cách đến các màu đại diện => dùng nghịch đảo khoảng cách làm trọng số. Tích lũy trọng số vào từng ô histogram, thay vì chỉ đếm pixel.

Kết quả: Biểu đồ màu phản ánh chính xác hơn độ gần gũi màu sắc giữa ảnh truy vấn và ảnh trong cơ sở dữ liệu, kể cả khi màu không hoàn toàn trùng khớp.

### c. Sử dụng hệ màu HSV cũng giảm phần nào sự ảnh hưởng của thay đổi ánh sáng

### 3. Kết luận các đặc trưng, thuộc tính:

- Trong các thuật toán trích xuất đặc trưng về hình dạng , thuật toán HOG trích xuất tốt về biên, cạnh , tuy nhiên nhạy cảm với các biến đổi như xoay, thuật toán SIFT sinh ra là để chống lại những biến đổi đó, giúp tìm ra những điểm cục bộ chi tiết hơn HOG.
- Trong thuật toán trích xuất đặc trưng phân bố màu sắc, việc áp dụng các kỹ thuật biểu đồ tần suất theo trung bình tích lũy, trọng số, hệ màu HSV sẽ giải quyết được nhược điểm của biểu đồ Histogram thông thường. Tuy nhiên màu sắc lại không phải yếu tố chủ đạo trong bài toán.
- Thông qua các phân tích ở trên. Vì vậy nhóm kết luận các thuộc tính liên quan đến các thuật toán sẽ tổ chức trong CSDL của ảnh đồ bếp như sau ( theo thứ tự ưu tiên trọng số):
- SIFT ( Hình dạng cục bộ): quan trọng nhất.
- HOG( Hình dạng biên cạnh): trung bình.
- CH ( Cumulative Histogram ): kém quan trọng nhất.

## III. Triển khai và đánh giá các thuật toán Trích xuất các đặc trưng.

### 1. Triển khai và đánh giá thuật toán SIFT( chỉ xét mỗi hình dạng, điểm cục bộ ) .

Sau đây là mã giả thuật toán SIFT.

Input:  ảnh RGB kích thước 300.300.

Các bước thực hiện:

1. Chuyển ảnh RGB sang ảnh xám.

2. Áp dụng bộ lọc DoG (Difference of Gaussians) trên nhiều tầng.

3. Phát hiện các keypoints dựa trên sự khác biệt cục bộ.

4. Loại bỏ các keypoint yếu:

- Lọc theo độ tương phản (ngưỡng tương phản)

- Lọc theo đặc trưng cạnh (ngưỡng về cạnh)

5. Với mỗi keypoint còn lại:

- Tính descriptor (vector 128 chiều) mô tả hướng gradient quanh keypoint

6. Tính trung bình các descriptor thu được → vector SIFT

7. Chuẩn hóa vector SIFT (chuẩn hóa L2) để ổn định với ánh sáng.

Output: vector đặc trưng SIFT 128 chiều đại diện toàn ảnh.

Kết quả kiểm nghiệm thuật toán.

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXddR1VlpRqc2mM4SIpSdwdplkAg__ag4XBirI7f6x9VKB1a9km17ADdDZcfaQpLOrGJ_iaAiYEIfyWVOKsju_2xwfKn1TSt3Z5bmDPFpwb6SQ3QgvdL6tJjPp-n1R1_Sg7FvcQjrQ?key=OJYEnXY3SH9fS2Z0t0J8ww)

Đánh giá: Kết quả cho thấy bức ảnh về bếp ga mặc dù đã được xoay theo 3 hướng khác nhau, với mỗi hướng lại thay đổi độ sáng tối, nhưng khi sử dụng thuật toán SIFT để trích xuất vector đặc trưng, sử dụng khoảng cách Cosin để tính toán độ tương đồng thì cho thấy độ tương đồng rất cao, lần lượt là: 0.9986 ; 0.9980 ; 0.9968. Chứng tỏ thuật toán đang hoạt động rất tốt dù ảnh có biến đổi thế nào.

Đây là thuật toán, đặc trưng quan trọng nhất trong bộ thuộc tính của CSDL nên kết quả này là kết quả tốt và quan trọng.

### 2. Triển khai và đánh giá thuật toán HOG ( chỉ xét mỗi hình dạng biên cạnh) .

Sau đây là mã giả thuật toán HOG.

Input: ảnh RGB: ảnh màu (đầu vào cần trích xuất đặc trưng)

Các bước thực hiện:

1. Chuyển ảnh RGB sang ảnh xám.

2. Chia ảnh thành các ô nhỏ (cells) (10×10 pixel)

3. Trong mỗi ô, tính hướng gradient tại từng pixel

4. Lập histogram của hướng gradient (số bins = số hướng = 9)

5. Gộp các ô thành khối (block) (2×2 ô )

6. Chuẩn hóa các histogram trong từng block (block normalization là L2 - HyS)

7. Nối tất cả các block đã chuẩn hóa lại thành một vector đặc trưng tổng thể: vector HOG

Output: vector đặc trưng HOG 30276 chiều.

Kết quả kiểm nghiệm thuật toán.

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcOqXQN2iG8YGFxhkyRc7AQ2wfb6_ZIaLKLTNZaVrMTOGuVM0jJwQxCITvPgpj96r8Ls2xAaL4q27IXCAbmaIchQNdfXyxl8KohM_FrWiRFbLVG-Yf5wn3GKmCvjc9l5LCvQUPW8A?key=OJYEnXY3SH9fS2Z0t0J8ww)

Với hình ảnh đĩa cho thấy kết quả trả về rất chính xác về hình dạng.

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfCfrLhJM4BarUfXw1iRSgDCaJalIZc0SuI27vIyihzTTYC4_gzlU_fbyJ7EYhG4dS3fy-PoB2chuevIzahHrqGtnEMQb3F-Qzb3mY-3rApARtunNp0xpXa8fLwczUFaItdLNgskA?key=OJYEnXY3SH9fS2Z0t0J8ww)

Đánh giá thuật toán: Kết quả cho thấy khi nhập bức ảnh thớt nghiêng như thế thì cho ra được các bức ảnh khá tương tự về hình dạng và góc nghiêng, tức là nếu chỉ thuần xét đến góc cạnh biên, thì HOG đang làm rất tốt. Tuy nhiên đúng như nhược điểm của nó là nhạy cảm với góc xoay biến đổi cho nên độ tương đồng vẫn đang thấp vì góc nghiêng và hình dạng các thớt có khác nhau. Với thuật toán có độ quan trọng ở mức trung bình như thế này thì nhóm đánh giá đây vẫn là kết quả tốt

### 3. Triển khai và đánh giá thuật toán CH ( chỉ xét mỗi màu sắc ).

Mã giả thuật toán

Input: ảnh RGB kích thước 300.300

Các bước thực hiện:

1. Chuyển ảnh RGB sang không gian màu phù hợp là HSV

2. Với từng kênh màu (H, S, V):

- Chia phổ giá trị thành 8 bin

- Đếm số lượng pixel rơi vào mỗi bin → tạo histogram

- Chuẩn hóa histogram để ổn định với kích thước ảnh

3. Ghép histogram của các kênh lại thành một vector chung

4. Tính biểu đồ tần suất lũy tích cho mỗi histogram:

Với mỗi histogram h trong vector CH:

- Khởi tạo CH (Cumulative Histogram) cùng kích thước với h

- Với mỗi bin i từ 0 đến N-1:

CH[i] = Tổng(h[j] với j từ 0 đến i)

5. Ghép các histogram tích lũy lại để tạo thành vector đặc trưng hoàn chỉnh: vector_CH_Cum = Nối(CH_H, CH_S, CH_V)

Output: vector histogram màu có độ dài 24

Kết quả kiểm nghiệm thuật toán.

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfIavRkxyTBEIRatULZ_lHBjp_Lh6vTh4kssgna8exdoSMwGS2k7uDE8TMSt8sNqMy5z_S79QxybJHVtmJkjn73ZftFCGjiYD19Dxhv_Ab0nsKB6dtRIJ4o5uoehDcCU8oHIWGMgA?key=OJYEnXY3SH9fS2Z0t0J8ww)

Nhóm sẽ tiến hành sử dụng ảnh truy vấn với nhiều họa tiết như thớt gỗ ( không dùng những ảnh có màu sắc đơn giản vì nó sẽ không kiểm nghiệm được tính chính xác )

Đánh giá: Khi cho hình ảnh thớt có vàng nhạt vào thì cho ra được hình ảnh các thớt gỗ cũng có màu sắc được phối giữa vàng và nhạt, và ảnh thứ hai dù nhìn thì hơi khác nhưng tương tự như ảnh đầu nhưng đậm màu hơn chút ( đúng với ưu điểm của thuật toán CH ) mà không quá phụ thuộc vào đặc trưng chi tiết của màu sắc. Vì vậy thuật toán này với độ quan trọng ( không quá quan trọng ) thì kết quả như thế này là khả quan.

### 4. Triển khai tổng hợp các đặc trưng.

Nhóm quyết định chọn kết hợp các đặc trưng như sau:

SIFT chiếm trọng số 0.7

HOG chiếm trọng số 0.2

HSV chiếm trọng số 0.1

Các thuộc tính được trích xuất và so sánh cosin tách biệt với nhau, sau đó các kết quả sau khi cosin được nhân với trọng số tương ứng.

Luồng truy xuất như sau:

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcIdryJ9j1aPip-grGEPE9qkXSVHFtqkSZoJEmSYYJdNiV6ecZk61VZsrB9zpIFJgoYJ1DQ_gYzHS8RhqwWuOFSnVkhR3G-ds8PnR6RKW_KxR2xHFIA5WZpJbrue3PRdKI8idQnxQ?key=OJYEnXY3SH9fS2Z0t0J8ww)

Kết quả trả về như sau:

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfHYUhZGR0sFXo0wNoLHmgyclVyFl9Hyt-R4D_GaUSLJWQ4B_7RG9E4UpzZjuow9tLLE0M2qSW04GrE1ar6nCrVtp0YZZ-MTqwkqmdx6CsPTAS2QQx1XxfnX1FHHrfn5BkspJLzjw?key=OJYEnXY3SH9fS2Z0t0J8ww)

Băng mắt thường ta có thể thấy kết quả trả về các nồi inox rất tốt với hình dạng góc cạnh và màu sắc khá phức tạp như thế này.

# Phần 3 : Tổ chức quản lý CSDL và truy xuất dữ liệu.

## I. Tổ chức quản lý CSDL.

Để đảm bảo hệ thống được mở rộng hơn với dữ liệu lớn và với đặc trưng ảnh phức tạp hơn, nhóm quyết định tổ chức mô hình dữ liệu theo kiểu:

Kết hợp giữa mô hình cấu trúc dạng bảng và mô hình hướng đối tượng, cụ thể như sau:

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeXriUzY3Yju1ZN56J2VsxKh0FULH16yMbS4-QQoxMPf_JNLS1NSed4-ZFlsWaNGlFSNoAjGOTI8d6rnuk442uSWPVo3JvC0zAUVj2GjU5sD5rRF_v7eju4o6KbeGVtTRzHFDf6?key=OJYEnXY3SH9fS2Z0t0J8ww)

Cấu trúc dạng bảng: CSDL ảnh được lưu trong bảng Image gồm 2 trường cố định là ID và Metadata ( dạng Json ) , vì ảnh nào dù phức tạp đến mấy thì cũng chỉ có hai trường cơ bản thế này nên đảm bảo được bảng này không bị mở rộng thêm.

Mô hình hướng đối tượng: Thuộc tính Metadata được lưu dưới dạng Json ( hướng đối tượng ) với các thuộc tính con là URL_IMAGE ( đường dẫn tới ảnh), Feature ( thuộc tính con đóng vai trò làm đối tượng chứa các thuộc tính là đường dẫn tới các file đặc trưng ) . Vấn đề  mở rộng thuộc tính ( độ phức tạp của bức ảnh) sẽ được giải quyết bằng cách thêm các thuộc tính con Features khác vào metadata mà vẫn không thay đổi cấu trúc bảng ( coi như là chỉ thay đổi giá trị của trường metadata).

Hệ CSDL được lưu trữ và quản lý bằng công cụ MySQL ( PHPAdmin)

## II. Thiết kế luồng truy xuất ảnh tương đồng.

Từ hệ csdl được thiết kế như trên, luồng truy xuất dữ liệu  được thiết kế như sau.

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdcL8WY0OumbdUljAwXC22W2yRRmbOqn6nG5ZglO6oBJq8e6Sk0PFg3gKd5sBX8DdgapBAVMJG5W_hPsvASgeryPTgejO4zNqZPQAeWLG9uaykLK7LAvrVQsVX9JPot8snZjsL-Qg?key=OJYEnXY3SH9fS2Z0t0J8ww)

Sơ đồ khối hệ thống truy xuất ảnh tương đồng.

# Phần 4 : Xây dựng, triển khai hệ thống cho người dùng cuối.

## I. Thiết kế sơ đồ hệ thống.

Sơ đồ khối hệ thống hoàn chỉnh cho người dùng cuối được triển khai như sau:

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdGqNgnB3C1bAqGoxBRH0icbEX4wfR9T-xfU2g4ayY5zAXPDC3q6ggzJag9mWEHCuEgsideMrm4a1gttx6ud35X6RDUBRKYO0UI2qJp5lbtyyQk-6Ns5eUAU0LbaK5A9upbx4MX?key=OJYEnXY3SH9fS2Z0t0J8ww)

Hệ thống cho người dùng truy vấn tìm kiếm.

Sơ đồ khối hệ thống gồm các thành phần như sau:

1. Client: Máy người dùng để gửi request ảnh truy vấn qua Restful API

2. Python Flask Server: Nơi tiếp nhận yêu cầu của máy Client và xử lý logic trích xuất, truy vấn vào DBMS , lấy URL đặc trưng, ảnh , so sánh, sắp xếp và trả về response qua Restful API cho Client.

3. DBMS - MySQL: Hệ quản trị CSDL được thiết kế như trên.

4. Data Server: Nơi chứa thư mục ảnh, các file đặc trưng.

## II. Demo hệ thống cho người dùng cuối.

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdi8ZthoJS8uPGAqds1XtbiwJ6ex70mdBhPW3PnD23EC703oRGnekhx19-UAEg0PmVfDlw-TYTrEv2BLQ1eU_WpyAXel27_dWP6GvOg11464lw4gzL6I7NUjTyOfN9zEwSwSFVOow?key=OJYEnXY3SH9fS2Z0t0J8ww)

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXflJ74ErMznmJkQp1ttP6EwJ-MXj55n_JkUP76PIZoX6H2WKjEcu6PZFeTfP6RfEalEEs9NCpp-O8CHNlkZiVMVePe1RZfoVgnPg69SyxZp7auxiISwNflh1PCkBsPjuUHsRUjTWg?key=OJYEnXY3SH9fS2Z0t0J8ww)

Giao diện dành cho người dùng tìm kiếm.

# Phần 5 : Kết luận và hướng phát triển.

## I. Kết luận:

Nhóm đã thực hiện thành công các công việc như tìm hiểu, trích rút đặc trưng khá chính xác;  xây dựng hệ CSDL chuẩn chỉ, đảm bảo khả năng mở rộng cho độ phức tạp của ảnh; xây dựng hệ thống truy xuất tìm kiếm ảnh tương đồng trực quan cho người dùng cuối.

## II. Hướng phát triển:

Nhóm dự định sẽ phát triển đề tài thêm để phù hợp với việc mở rộng sự phức tạp của ảnh bao gồm:

1. Tìm hiểu thêm các cách trích xuất nâng cao để trích xuất được nhiều đặc trưng phức tạp hơn, bóc tách được nhiều đối tượng cụ thể hơn trong bức ảnh. Đáp ứng được ảnh phong phú hơn.
2. Tổ chức các đối tượng khác nhau với các đặc trưng khác nhau trong Metadata.
3. Tìm hiểu cách chuẩn hóa, giảm chiều dữ liệu để tăng tốc truy xuất.