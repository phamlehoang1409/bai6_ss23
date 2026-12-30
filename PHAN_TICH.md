1. Chạy tay mã cũ với k = 3

- Ban đầu: tổng 3 giờ đầu là 40 + 55 + 70 = 165, đúng là 165.
- i = 3, counts[3] = 120: total cũ là 285, tổng đúng là 245.
- i = 4, counts[4] = 90: total cũ là 375, tổng đúng là 280.
- i = 5, counts[5] = 60: total cũ là 435, tổng đúng là 270.
- i = 6, counts[6] = 30: total cũ là 465, tổng đúng là 180.
- i = 7, counts[7] = 85: total cũ là 550, tổng đúng là 175.

2. Dòng làm tổng chỉ tăng và giờ đáng lẽ phải trừ

- Dòng sai là total += counts[i]; thiếu trừ phần tử vừa rời cửa sổ là counts[i - k].
- Lỗi trái với B3 của giải thuật: cộng giờ mới và trừ giờ vừa ra khỏi cửa sổ.
- Ở vòng i = 3, giờ đáng lẽ phải trừ là giờ 0 có giá trị counts[0] = 40.

3. Vì sao k = 8 vẫn ra đúng 68.8

- Khi k = 8 bằng đúng độ dài dãy, range từ 8 đến 8 rỗng nên vòng for không chạy lần nào.
- Do đó lỗi không trừ counts[i - k] không bị kích hoạt, hàm chỉ trả tổng đầu là 550 chia 8 bằng 68.75 làm tròn 68.8.
- Điều này cho thấy phải thử các trường hợp cửa sổ thực sự trượt như k = 1, k = 3, chứ không chỉ thử k = n.

4. Với k = 9 mã cũ trả về gì và vì sao nên trả []

- Mã cũ không kiểm tra k > len nên sum trên counts[:9] lấy cả 8 giờ được 550, vòng for không chạy, trả về [550] rồi chia 9 thành 61.1.
- Theo đặc tả phải trả về [].
- Trả về [] hợp lý hơn báo lỗi vì dữ liệu chưa đủ dài cho một cửa sổ k giờ là tình huống bình thường trên biểu đồ, giao diện chỉ cần hiện không đủ dữ liệu mà không làm gián đoạn.

5. Với k = 0 lỗi phát sinh ở đâu và vì sao báo ValueError trong window_sums

- Lỗi ZeroDivisionError phát sinh ở hàm moving_average tại phép chia total / k.
- Nên kiểm tra và báo ValueError ngay trong window_sums vì nếu gọi trực tiếp window_sums với k <= 0 cũng sẽ bị chặn sớm với thông báo rõ ràng là k phải lớn hơn 0, thay vì chạy tiếp gây lỗi chia cho 0 khó hiểu.

6. Chạy tay lại k = 3 sau khi sửa

- Cửa sổ giờ 0, 1, 2: tổng 165, trung bình 55.0.
- i = 3 cộng 120 trừ 40: tổng 245, trung bình 81.7 tại giờ 1, 2, 3.
- i = 4 cộng 90 trừ 55: tổng 280, trung bình 93.3 tại giờ 2, 3, 4.
- i = 5 cộng 60 trừ 70: tổng 270, trung bình 90.0 tại giờ 3, 4, 5.
- i = 6 cộng 30 trừ 120: tổng 180, trung bình 60.0 tại giờ 4, 5, 6.
- i = 7 cộng 85 trừ 90: tổng 175, trung bình 58.3 tại giờ 5, 6, 7.
Trung bình cao nhất là 93.3 tại 3 giờ là giờ 2, giờ 3 và giờ 4.

7. So sánh 200.000 giờ và k = 50.000

- Số cửa sổ là 200.000 - 50.000 + 1 = 150.001 cửa sổ.
- Tính lại từ đầu mỗi cửa sổ: cần khoảng 150.001 nhân 49.999 xấp xỉ 7,5 tỷ phép cộng; độ phức tạp thời gian là O của n nhân k.
- Cửa sổ trượt: tính tổng đầu hết 49.999 phép cộng, sau đó 150.000 vòng mỗi vòng 1 phép cộng và 1 phép trừ nên tổng khoảng 350.000 phép toán; độ phức tạp thời gian là O của n.

8. Năm bộ dữ liệu thử và kết quả thật

1. k = 1 trên 8 giờ mẫu: mong đợi [40, 55, 70, 120, 90, 60, 30, 85]; kết quả thật khớp đúng.
2. k = 8 trên 8 giờ mẫu: mong đợi [550]; kết quả thật [550].
3. k = 9 trên 8 giờ mẫu: mong đợi []; kết quả thật [].
4. Dãy rỗng [] với k = 3: mong đợi []; kết quả thật [].
5. k = 0 trên 8 giờ mẫu: mong đợi báo ValueError k phải lớn hơn 0; kết quả thật báo đúng thông báo.
