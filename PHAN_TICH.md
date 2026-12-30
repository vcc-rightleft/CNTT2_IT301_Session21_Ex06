# Phân tích lỗi trung bình trượt lượt tìm kiếm

Dữ liệu mẫu là `counts = [40, 55, 70, 120, 90, 60, 30, 85]`. Chỉ số giờ bắt đầu từ 0. Với `k = 3`, có `8 - 3 + 1 = 6` cửa sổ. Mỗi lần dịch sang phải, một giờ mới đi vào và một giờ cũ đi ra.

## 1. Chạy tay mã hiện tại (k = 3)

Trước vòng lặp, hàm tính `40 + 55 + 70 = 165` cho các giờ 0–2. Đây là tổng duy nhất đúng trong sáu tổng mà mã cũ trả về.

| `i` | `counts[i]` | `total` sau vòng lặp | Các giờ cần tính | Tổng đúng khi cộng trực tiếp |
|---:|---:|---:|:---:|---:|
| 3 | 120 | 165 + 120 = 285 | 1–3 | 55 + 70 + 120 = 245 |
| 4 | 90 | 285 + 90 = 375 | 2–4 | 70 + 120 + 90 = 280 |
| 5 | 60 | 375 + 60 = 435 | 3–5 | 120 + 90 + 60 = 270 |
| 6 | 30 | 435 + 30 = 465 | 4–6 | 90 + 60 + 30 = 180 |
| 7 | 85 | 465 + 85 = 550 | 5–7 | 60 + 30 + 85 = 175 |

## 2. Lỗi làm tổng chỉ tăng

Dòng `total += counts[i]` thiếu phép trừ ở **bước B3**. Mỗi vòng cộng thêm một số dương trong dữ liệu mẫu nên tổng cứ tăng. Khi `i = 3`, giờ 0 đã ra khỏi cửa sổ. Phải trừ `counts[3 - 3] = counts[0] = 40`, nên tổng mới là `165 + 120 - 40 = 245`.

Đến giờ 7, mã cũ lấy tổng của cả 8 giờ chia cho 3, cho ra `550 / 3 ≈ 183,3` lượt/giờ. Trung bình của ba giờ luôn nằm giữa giá trị nhỏ nhất và lớn nhất của chính ba giờ đó. Kết quả vượt cả mức cao nhất trong ngày là 120 cho thấy phép tính sai.

## 3. Vì sao k = 8 vẫn đúng?

Với `k = n = 8`, chỉ có một cửa sổ. Hàm tính đúng tổng ban đầu là 550, rồi `range(8, 8)` không có phần tử nên dòng cập nhật sai chưa bao giờ chạy. Kết quả `550 / 8 = 68,75` hiển thị thành `68.8`.

Ca này chỉ kiểm tra bước khởi tạo. Cần thử thêm `k < n` để cửa sổ thực sự di chuyển, đặc biệt là đoạn có tổng giảm như khi chuyển từ các giờ 2–4 sang 3–5. Cũng cần thử các giá trị ngoài khoảng hợp lệ.

## 4. k lớn hơn số giờ

Với `k = 9`, Python trả về cả 8 phần tử khi cắt `counts[:9]`. Mã cũ ghi tổng 550 vào kết quả ngay, bỏ qua `range(9, 8)` và trả về `[550]`. Hàm vẽ biểu đồ vì thế hiển thị `550 / 9 ≈ 61,1`.

Chín giờ là độ dài hợp lệ, nhưng dữ liệu hiện có chưa đủ cho một cửa sổ. Trả về `[]` biểu thị đúng số điểm có thể vẽ. `moving_average` cũng trả về `[]` và `average_line` hiển thị `TB 9 giờ: (không đủ dữ liệu)`. Khi có thêm giờ thứ chín, cùng giá trị `k` sẽ cho một điểm.

## 5. k = 0

Mã cũ tính `sum(counts[:0]) = 0` rồi tạo `result = [0]`. Trong `moving_average`, ngay lần đầu tính `total / k` đã thực hiện `0 / 0` và gây `ZeroDivisionError`. Đoạn chạy thử chỉ bắt `ValueError` nên chương trình dừng.

Bước B1 yêu cầu kiểm tra `k <= 0` ngay đầu `window_sums`. Độ dài bằng 0 hoặc âm luôn sai, kể cả khi dãy rỗng. Lệnh `raise ValueError("k phải lớn hơn 0")` giúp mọi nơi gọi hàm nhận cùng một thông báo và cho phép đoạn chạy thử in `Lỗi: k phải lớn hơn 0`.

## 6. Chạy tay sau khi sửa (k = 3)

Khi thêm giờ `i`, hai giờ ở giữa vẫn thuộc cửa sổ mới. Chỉ cần cập nhật `total += counts[i] - counts[i - k]`.

| Các giờ | Phép tính | Tổng lượt | Trung bình hiển thị |
|:---:|---|---:|---:|
| 0–2 | 40 + 55 + 70 | 165 | 55.0 |
| 1–3 | 165 + 120 − 40 | 245 | 81.7 |
| **2–4** | **245 + 90 − 55** | **280** | **93.3** |
| 3–5 | 280 + 60 − 70 | 270 | 90.0 |
| 4–6 | 270 + 30 − 120 | 180 | 60.0 |
| 5–7 | 180 + 85 − 90 | 175 | 58.3 |

Sáu tổng là `[165, 245, 280, 270, 180, 175]`. Trung bình cao nhất thuộc **các giờ có chỉ số 2, 3 và 4** (giờ thứ ba đến thứ năm). Ba giờ này có 70, 120 và 90 lượt, trung bình `280 / 3 ≈ 93,3` lượt/giờ.

## 7. Số phép tính và độ phức tạp

Với `n = 200.000` và `k = 50.000`, có `n - k + 1 = 150.001` cửa sổ và 150.000 lần trượt. Quy ước cộng từ 0 và chỉ đếm phép cộng, trừ dùng để tính tổng lượt tìm kiếm.

| Cách tính | Số phép tính | Độ phức tạp thời gian |
|---|---|---|
| Cộng lại từ đầu | `150.001 × 50.000 = 7.500.050.000` phép cộng, khoảng 7,5 tỷ | `O((n - k + 1) × k)`, thường viết gọn là `O(nk)` |
| Cửa sổ trượt | 50.000 phép cộng ban đầu, 150.000 lần trượt, mỗi lần một cộng và một trừ. Tổng cộng **200.000 phép cộng và 150.000 phép trừ**, tức 350.000 phép tính | `O(k + (n - k)) = O(n)` |

Mỗi lần trượt chỉ cập nhật một tổng. Hàm gọi `sum(counts[:k])` đúng một lần trước vòng lặp.

## 8. Bộ dữ liệu thử

Bảng ghi kết quả gọi trực tiếp `window_sums`. Ký hiệu `counts` chỉ dãy mẫu tám giờ ở đầu bài.

| Trường hợp | Dữ liệu | Kết quả mong đợi | Kết quả chạy thật sau khi sửa |
|---|---|---|---|
| `k = 1` | `counts, 1` | `[40, 55, 70, 120, 90, 60, 30, 85]` | `[40, 55, 70, 120, 90, 60, 30, 85]` |
| `k = n` | `counts, 8` | `[550]` | `[550]` |
| `k = n + 1` | `counts, 9` | `[]` | `[]` |
| Dãy rỗng | `[], 1` | `[]` | `[]` |
| `k = 0` | `counts, 0` | `ValueError("k phải lớn hơn 0")` | `ValueError("k phải lớn hơn 0")` |

Lệnh `python luot_tim_kiem.py` in đúng năm dòng mẫu. Lệnh `pytest -q` cho kết quả `6 passed`, bao gồm 300 lần đối chiếu với `sum(a[i:i + k])` trên dữ liệu ngẫu nhiên và ca 200.000 giờ với giới hạn 2 giây.
