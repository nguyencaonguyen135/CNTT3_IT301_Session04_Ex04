# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---|---|---|
| 1 | 1.000.000 | 1.800.000 | TypeError truyền ngược từ tầng sâu hơn |
| 2 | 1.800.000 | 2.600.000 | TypeError truyền ngược từ tầng sâu hơn |
| 3 | 2.600.000 | 3.400.000 | TypeError truyền ngược từ tầng sâu hơn |
| 4 | 3.400.000 | 4.200.000 | TypeError khi thực hiện None + 1 |
| 5 | 4.200.000 | 5.000.000 | None: tính 0 + 1 nhưng không return |
| 6 | 5.000.000 | Không gọi tiếp | 0: điều kiện balance == goal đúng |

Tầng có balance 4.200.000 nhận 0 từ tầng 5.000.000 và tính 0 + 1, nhưng thiếu return nên kết thúc ngầm với None. Tầng 3.400.000 sau đó cố tính None + 1, gây TypeError vì không thể cộng None với số nguyên.

## 2. Điều kiện balance == goal và cơ sở đúng

Với balance = 0, goal = 1.000.000 và monthly = 300.000, số dư lần lượt là 0, 300.000, 600.000, 900.000, 1.200.000. Điều kiện balance == goal không bao giờ đúng, nên đệ quy cũ không chạm cơ sở và cuối cùng gây RecursionError. Dùng điều kiện balance >= goal để bao gồm trường hợp vừa đạt hoặc vượt mục tiêu.

## 3. Góp 0đ: kiểm tra cần thêm

Khi monthly = 0, số dư không đổi nên mỗi lời gọi không tiến về cơ sở; mức góp âm còn làm số dư giảm. Cần kiểm tra monthly <= 0 và trả về None trước vòng lặp để hàm dừng ngay, đúng với quy ước đề bài

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

100.000.000 / 50.000 = 2.000 tháng. Cách đệ quy cần 2.001 tầng nếu tính cả lời gọi ban đầu và lời gọi cơ sở tại số dư 100 triệu. Đây vượt giới hạn đệ quy mặc định khoảng 1.000 tầng của Python, nên vẫn có thể gây RecursionError dù các điều kiện và giá trị trả về đã đúng. Vòng lặp không làm tăng call stack theo số tháng.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | O(n), có n khung lời gọi trên call stack |
| Vòng lặp | O(1), chỉ cần lưu số dư và bộ đếm tháng |

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

Tăng giới hạn đệ quy chỉ trì hoãn lỗi, không sửa nguyên nhân hoặc giảm bộ nhớ O(n). Nó cho phép call stack phát triển quá lớn, có thể làm cạn bộ nhớ hoặc khiến tiến trình Python lỗi nghiêm trọng. Vòng lặp giải quyết trực tiếp bài toán với bộ nhớ O(1).

