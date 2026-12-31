# Phân tích và thiết kế: điện tiêu thụ theo ngày EVN

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Chọn menu | lựa chọn (chuỗi "1" đến "6") | chạy chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |
| 1. Xem chỉ số | không | từng dòng `Ngày d: x kWh`, cuối là `Có 20 ngày, tổng 246 kWh` | không có |
| 2. Tổng khoảng ngày | ngày đầu, ngày cuối (int 1 đến 20) | `Ngày 11 đến 13: 58 kWh` | `Lỗi: Ngày phải là số nguyên từ 1 đến 20`; `Lỗi: Khoảng ngày không hợp lệ: 8 - 2` |
| 3. So kỳ liền trước | như chức năng 2 | `..., kỳ trước 27 kWh, chênh +31 kWh` hoặc `..., chưa đủ dữ liệu kỳ trước` | như chức năng 2 |
| 4. Kỳ dùng nhiều nhất | số ngày k (int 1 đến 20) | `Kỳ 3 ngày dùng nhiều nhất: ngày 11 đến 13, 58 kWh` | `Lỗi: Số ngày phải là số nguyên từ 1 đến 20` |
| 5. Kỳ vượt ngưỡng | k (int 1 đến 20), ngưỡng (int 0 đến 1000000) | `Có 2 kỳ 3 ngày vượt 50 kWh, bắt đầu từ ngày: 11, 18` hoặc `Không có kỳ 3 ngày nào vượt 58 kWh` | lỗi số ngày như trên; `Lỗi: Ngưỡng phải là số nguyên từ 0 đến 1000000` |
| 6. Thoát | không | `Tạm biệt!` | không có |

## 2. Luồng chương trình

1. Lấy dữ liệu, dựng mảng cộng dồn **một lần**.
2. Lặp: in menu, đọc lựa chọn.
3. Trong `try`: nhập dữ liệu, kiểm tra bằng `check_int`, gọi hàm tính, in kết quả.
4. `ValueError` thì in `Lỗi: <thông báo>` rồi quay lại menu.
5. Chọn 6 thì thoát vòng lặp.

Hàm trong `dien_nang.py` chỉ tính toán; `main.py` lo nhập và in.

## 3. Mảng cộng dồn; công thức một kỳ và kỳ liền trước; chạy tay

`prefix[0] = 0`, `prefix[i] = prefix[i-1] + usage[i-1]`, tức là tổng của i ngày đầu.

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| prefix[i] | 0 | 8 | 15 | 24 | 36 | 51 | 65 | 74 | 82 | 90 | 101 | 119 | 140 | 159 |

- Một kỳ: `tổng(first..last) = prefix[last] - prefix[first-1]`
- Độ dài kỳ: `L = last - first + 1`
- Kỳ liền trước: từ `first - L` đến `first - 1`; chỉ đủ dữ liệu khi `first - L >= 1`.

Chạy tay kỳ 11 đến 13 (L = 3):

- Kỳ này: `prefix[13] - prefix[10] = 159 - 101 = 58`
- Kỳ trước (ngày 8 đến 10): `prefix[10] - prefix[7] = 101 - 74 = 27`
- Chênh lệch: `58 - 27 = +31`

Kỳ 3 đến 5: kỳ trước bắt đầu ở ngày 0, không tồn tại, nên báo chưa đủ dữ liệu.

## 4. Kỳ k ngày: hai ô, phạm vi của ngày bắt đầu, số kỳ

Với n ngày, kỳ bắt đầu ở ngày s (tính từ 1) kết thúc ở ngày `s + k - 1`.

- Hai ô cần lấy: `prefix[s+k-1] - prefix[s-1]`
- Điều kiện `s + k - 1 <= n`, nên `1 <= s <= n - k + 1`
- Số kỳ: `n - k + 1` (n = 20, k = 3 có 18 kỳ)
- Trong Python: `range(1, n - k + 2)`
- k không hợp lệ (k < 1 hoặc k > n): `peak_period` trả `None`, `periods_over` trả `[]`

Khi tìm kỳ lớn nhất chỉ cập nhật nếu `total > best`, nên hai kỳ bằng nhau thì giữ kỳ sớm hơn.

## 5. Cửa sổ trượt so với mảng cộng dồn; Big-O

Cửa sổ trượt: tính tổng k ngày đầu, sau đó mỗi bước cộng ngày mới và trừ ngày vừa ra khỏi cửa sổ: `total += usage[i] - usage[i-k]`.

| | Mảng cộng dồn | Cửa sổ trượt |
|---|---|---|
| Chuẩn bị | O(n), một lần | O(k) cho cửa sổ đầu |
| Tổng một khoảng bất kỳ | O(1) | O(độ dài khoảng) |
| Duyệt mọi kỳ k ngày | O(n - k + 1) | O(n) tính cả cửa sổ đầu |
| Bộ nhớ thêm | O(n) | O(1), chưa kể list kết quả |

Bài này hỏi theo khoảng nhiều lần nên dùng mảng cộng dồn; đề cũng yêu cầu mỗi kỳ tính bằng một phép trừ trên `prefix`. Cửa sổ trượt hợp khi chỉ duyệt một lần và muốn tiết kiệm bộ nhớ.

Nếu cộng lại từng kỳ bằng `sum()` thì tốn O((n-k+1) × k): với n = 300.000, k = 100.000 là khoảng 2 × 10^10 phép cộng, quá chậm.
