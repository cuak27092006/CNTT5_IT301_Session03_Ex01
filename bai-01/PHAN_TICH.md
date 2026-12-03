# Phân tích lỗi: Điểm thưởng chuỗi ngày điểm danh

## 1. Ba câu hỏi kiểm tra streak_points

- **Trường hợp cơ sở:** Sai ở `if n == 1: return 0` vì 1 ngày phải được 100 điểm và bỏ sót n = 0.
- **Phần ghép:** Sai vì chỉ cộng n thay vì cộng `100 * n`.
- **Tiến về cơ sở:** Đúng với n >= 1, nhưng sai với n = 0 vì tiếp tục giảm xuống số âm, không bao giờ gặp điều kiện dừng.

## 2. Chạy tay streak_points(3)

- `streak_points(3)` gọi `streak_points(2)`, cộng 3.
- `streak_points(2)` gọi `streak_points(1)`, cộng 2.
- `streak_points(1)` trả về 0.

Khi quay lên:
- `streak_points(2) = 0 + 2 = 2`.
- `streak_points(3) = 2 + 3 = 5`.

Kết quả sai vì chỉ cộng n thay vì `100 * n`.

## 3. Lỗi với streak_points(0)

Hàm gọi lần lượt với -1, -2, -3... nên không gặp điều kiện dừng và gây RecursionError.

Cách sửa: `if n <= 0: return 0`.

## 4. Sửa phần ghép

Mỗi ngày thứ n được 100 × n điểm.

Phần ghép đúng:

`return streak_points(n - 1) + 100 * n`

## 5. Ba câu hỏi kiểm tra count_digits

- **Trường hợp cơ sở:** Sai vì số có một chữ số phải trả về 1, không phải 0.
- **Phần ghép:** Đúng vì `n // 10` bỏ chữ số cuối, cần cộng thêm 1.
- **Tiến về cơ sở:** Đúng vì chia nguyên cho 10 liên tục sẽ đưa số về nhỏ hơn 10.

## 6. Số lần gọi và Big-O

Với n ngày, hàm thực hiện n + 1 lần gọi (tính cả lần gọi ban đầu và cơ sở).

Độ phức tạp thời gian: O(n).

## 7. Bộ dữ liệu kiểm thử

**streak_points:**
- n = 0 → 0 điểm.
- n = 1 → 100 điểm.
- n = 7 → 2800 điểm.

**count_digits:**
- n = 1 → 1 chữ số.
- n = 7 → 1 chữ số.
- n = 45000 → 5 chữ số.