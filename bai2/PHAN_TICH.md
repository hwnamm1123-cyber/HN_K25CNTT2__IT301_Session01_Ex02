phân tích lỗi: phát hiện đơn đặt trùng
1. các cặp (i, j) cho kết quả "trùng" với 5 đơn mẫu
bảng liệt kê các cặp:

- i = 0, j = 0: DH3001 - DH3001 - lý do sai: so với chính nó

- i = 0, j = 2: DH3001 - DH3003 - lý do: đúng

- i = 1, j = 1: DH3002 - DH3002 - lý do sai: so với chính nó

- i = 2, j = 0: DH3003 - DH3001 - lý do sai: đếm hai lần (trùng cặp 0-2)

- i = 2, j = 2: DH3003 - DH3003 - lý do sai: so với chính nó

- i = 3, j = 3: DH3004 - DH3004 - lý do sai: so với chính nó

- i = 4, j = 1: DH3005 - DH3002 - lý do sai: đếm hai lần (nếu DH3005 và DH3002 trùng nhau)

(trong mã cũ với 5 đơn mẫu, có 5 cặp tự so sánh + 2 cặp đảo thứ tự đếm lại = 7 cặp)
2. giá trị j bị bỏ sót và ví dụ
biến j dùng range(n - 1) nên chỉ chạy từ 0 đến n - 2, hoàn toàn bỏ sót j = n - 1 (đơn cuối cùng)
ví dụ: giả sử sửa đơn 1 thành DH3001 và đơn 5 thành DH3005 (trùng với DH3001). khi i = 0, j chỉ chạy đến 3 nên không bao giờ so sánh đơn 1 (i=0) với đơn 5 (j=4), làm bỏ sót cặp trùng này
3. phạm vi đúng của vòng trong

cho vòng j chạy từ i + 1 đến n: for j in range(i + 1, n). cách này giúp j luôn lớn hơn i nên không so sánh một đơn với chính nó, mỗi cặp chỉ so đúng một lần và không bỏ sót đơn cuối

4. số lượt vòng trong khi n = 5

số lượt tương ứng với từng giá trị của i:

- i = 0: các giá trị j là 1, 2, 3, 4 -> số lượt: 4

- i = 1: các giá trị j là 2, 3, 4 -> số lượt: 3

- i = 2: các giá trị j là 3, 4 -> số lượt: 2

- i = 3: các giá trị j là 4 -> số lượt: 1

- i = 4: không có giá trị j nào -> số lượt: 0

tổng: 4 + 3 + 2 + 1 + 0 = 10 lượt; công thức n(n - 1)/2 cho: 5 x 4 / 2 = 10 lượt

5. vì sao là O(n^2)

hàm có hai vòng lặp lồng nhau dependent: tổng số lượt thực hiện là n(n-1)/2 = 0.5n^2 - 0.5n. khi lấy Big-O, ta bỏ hằng số 0.5 và bỏ số hạng bậc thấp -0.5n, chỉ giữ lại thành phần bậc cao nhất nên độ phức tạp thời gian vẫn là O(n^2)


6. tỉ lệ tăng khi n tăng 10 lần

- n = 100 -> 4.950 lần so sánh

- n = 1.000 -> 499.500 lần so sánh

- khi n tăng 10 lần, số lần so sánh tăng khoảng 100 lần (10^2). kết quả này hoàn toàn khớp với phản ánh của nhóm hạ tầng


7. số lần so sánh với 100.000 đơn

số lần so sánh ước tính: 100.000 x 99.999 / 2 = 4.999.950.000 lần