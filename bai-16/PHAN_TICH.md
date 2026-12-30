# Đối soát hóa đơn gộp với hai sổ iVIVU

## 1. Đầu vào và đầu ra

Cả bốn hàm nhận `rooms` và `extras` kiểu list[int], `invoice` kiểu int. Đơn vị là nghìn đồng. Trong cặp (i, j), i là chỉ số tiền phòng và j là chỉ số phụ thu, đều tính từ 0. Hai sổ giữ nguyên sau mọi lời gọi.

| Hàm | Điều kiện đầu vào | Kết quả khi khớp | Trường hợp đặc biệt |
|---|---|---|---|
| `match_brute` | Không cần xếp | (i, j) đầu tiên khi duyệt i rồi j | Trả None nếu một sổ rỗng hoặc không có tổng đúng. |
| `match_two_pointers` | Hai sổ tăng dần, có thể trùng tiền | ((i, j), số lần tính tổng) | Một sổ rỗng trả (None, 0). Nếu không khớp, trả (None, số bước đã xét). Cho phép i = j vì hai sổ riêng biệt. |
| `match_hash` | Hai sổ có thể chưa xếp | (i, j) với vị trí phụ thu đầu tiên cho giá trị cần tìm | Trả None nếu thiếu một trong hai khoản. Không ghép hai khoản cùng sổ. |
| `match_line` | Hai sổ tăng dần | Chuỗi như `Hóa đơn 1080: tiền phòng 700 + phụ thu 380, 5 bước` | Nếu không khớp, in số bước thực tế, ví dụ `Hóa đơn 500: không khớp, 0 bước` khi sổ rỗng. |

## 2. Ba giải pháp

### Vét cạn

Xét mọi cách chọn một khoản ở mỗi sổ theo thứ tự chỉ số.

1. **B1.** Duyệt tiền phòng theo i từ đầu sổ.
2. **B2.** Với mỗi i, duyệt j từ đầu sổ phụ thu. Nếu tổng đúng hóa đơn, trả (i, j).
3. **B3.** Nếu xét hết các cặp mà chưa khớp, trả None.

### Hai con trỏ

Kết hợp khoản phòng nhỏ nhất còn xét với phụ thu lớn nhất còn xét. Mỗi lần tổng chưa đúng, loại được ít nhất một khoản.

1. **B1.** Gán i = 0, j = len(extras) − 1 và steps = 0.
2. **B2.** Nếu i đã hết sổ phòng hoặc j < 0, trả (None, steps).
3. **B3.** Tính tổng hai khoản và tăng steps đúng một lần. Nếu bằng hóa đơn, trả ((i, j), steps).
4. **B4.** Nếu tổng nhỏ hơn hóa đơn thì tăng i, nếu lớn hơn thì giảm j. Quay lại B2.

### Bảng băm

Lưu vị trí phụ thu để mỗi lượt đọc tiền phòng có thể tra ngay khoản còn thiếu.

1. **B1.** Tạo từ điển rỗng rồi duyệt extras, dùng `setdefault` giữ vị trí đầu tiên của mỗi số tiền.
2. **B2.** Với từng khoản phòng, tính `need = invoice - rooms[i]`. Nếu có need trong từ điển, trả (i, vị trí đã lưu).
3. **B3.** Trả None nếu hết sổ phòng mà không thấy khoản bù.

## 3. Lưu đồ và chạy tay hai con trỏ

```mermaid
flowchart TD
    A[Đặt i ở đầu rooms, j ở cuối extras, steps bằng 0] --> B{Cả hai chỉ số còn hợp lệ?}
    B -- Không --> C[Trả None và số bước]
    B -- Có --> D[Tính tổng và tăng steps]
    D --> E{Tổng bằng hóa đơn?}
    E -- Có --> F[Trả cặp chỉ số và số bước]
    E -- Không --> G{Tổng nhỏ hơn hóa đơn?}
    G -- Có --> H[Tăng i một đơn vị]
    G -- Không --> I[Giảm j một đơn vị]
    H --> B
    I --> B
```

Sổ mẫu R = [300, 450, 450, 700, 900, 1200] và E = [50, 120, 200, 380, 500].

| Hóa đơn | Bước | i | j | Tổng | Quyết định |
|---:|---:|---:|---:|---|---|
| 1080 | 1 | 0 | 4 | 300 + 500 = 800 | Nhỏ hơn, tăng i |
| 1080 | 2 | 1 | 4 | 450 + 500 = 950 | Nhỏ hơn, tăng i |
| 1080 | 3 | 2 | 4 | 450 + 500 = 950 | Nhỏ hơn, tăng i |
| 1080 | 4 | 3 | 4 | 700 + 500 = 1200 | Lớn hơn, giảm j |
| 1080 | 5 | 3 | 3 | 700 + 380 = 1080 | Trả ((3, 3), 5) |
| 900 | 1 | 0 | 4 | 300 + 500 = 800 | Nhỏ hơn, tăng i |
| 900 | 2 | 1 | 4 | 450 + 500 = 950 | Lớn hơn, giảm j |
| 900 | 3 | 1 | 3 | 450 + 380 = 830 | Nhỏ hơn, tăng i |
| 900 | 4 | 2 | 3 | 450 + 380 = 830 | Nhỏ hơn, tăng i |
| 900 | 5 | 3 | 3 | 700 + 380 = 1080 | Lớn hơn, giảm j |
| 900 | 6 | 3 | 2 | 700 + 200 = 900 | Trả ((3, 2), 6) |

## 4. Vì sao loại được một khoản

Ở đầu mỗi vòng, nếu còn nghiệm thì có một nghiệm trong các hàng phòng từ i trở đi và các cột phụ thu từ 0 đến j.

- Khi tổng quá nhỏ, extras[j] đã là phụ thu lớn nhất còn xét. Dùng bất kỳ phụ thu nhỏ hơn nào với rooms[i] cũng không đủ, nên có thể bỏ rooms[i].
- Khi tổng quá lớn, rooms[i] đã là tiền phòng nhỏ nhất còn xét. Dùng bất kỳ khoản phòng lớn hơn nào với extras[j] cũng vượt hóa đơn, nên có thể bỏ extras[j].

Nếu cả hai bắt đầu ở đầu sổ, 300 + 50 = 350 nhỏ hơn 1080 nhưng chưa đủ căn cứ để bỏ tiền phòng. Nếu vẫn tăng i mỗi khi thiếu, các tổng lần lượt là 350, 500, 500, 750, 950, 1250. Khi tổng vượt 1080 thì j đã ở 0, giảm tiếp sẽ ra khỏi sổ. Cách này bỏ lỡ 700 + 380 vì đã bỏ 700 sau khi chỉ thử với phụ thu nhỏ nhất.

## 5. So sánh và lựa chọn

Gọi n là số khoản phòng, m là số khoản phụ thu. Với hai sổ không rỗng, hai con trỏ tính tối đa n + m − 1 tổng vì sau mỗi lần chưa khớp có một con trỏ tiến thêm một vị trí.

| Tiêu chí | Vét cạn | Hai con trỏ | Bảng băm |
|---|---|---|---|
| Thời gian | O(nm) | O(n + m) | O(n + m) trung bình |
| Bộ nhớ phụ | O(1) | O(1) | O(m) |
| Điều kiện dữ liệu | Bất kỳ | Cả hai sổ tăng dần | Bất kỳ |
| Số bước cho 1080 và 900 | 19 và 18 lần cộng | 5 và 6 lần cộng | Mỗi hóa đơn duyệt 5 phụ thu và tra 4 khoản phòng |
| Hai sổ 200.000 khoản | Tối đa 40 tỷ cặp | Tối đa 399.999 lần cộng | Tối đa 200.000 lượt ghi và 200.000 lượt tra |

Số bước của bảng băm tính theo dòng dữ liệu đã xử lý. Chỉ hàm hai con trỏ trả trực tiếp số lần tính tổng. Trên năm hóa đơn mẫu theo thứ tự 1080, 500, 900, 2000, 100, hàm này lần lượt dùng 5, 3, 6, 6, 5 bước.

Chọn hai con trỏ cho sổ đã xếp vì thời gian tuyến tính và bộ nhớ phụ hằng số. Nếu sổ chưa xếp, dùng bảng băm để giữ nguyên chỉ số ban đầu. Giữ vét cạn làm phương án đối chiếu cho dữ liệu nhỏ. Trên 500 bộ ngẫu nhiên, ba cách cùng kết luận có hoặc không có cặp. Khi có nhiều đáp án, cần kiểm tra chỉ số thuộc đúng sổ và tổng đúng hóa đơn.

## 6. Bộ dữ liệu thử

Mỗi đầu vào ghi theo thứ tự (phòng, phụ thu, hóa đơn). Cột hai con trỏ ghi cả số bước.

| Đầu vào | Mong đợi | Vét cạn | Hai con trỏ | Bảng băm |
|---|---|---|---|---|
| [], [100], 500 | Không khớp, 0 bước | None | (None, 0) | None |
| [100], [], 500 | Không khớp, 0 bước | None | (None, 0) | None |
| [400], [400], 800 | (0, 0) | (0, 0) | ((0, 0), 1) | (0, 0) |
| [400, 400], [100], 800 | Không khớp | None | (None, 2) | None |
| [100], [1 đến 9], 105 | (0, 4) | (0, 4) | ((0, 4), 5) | (0, 4) |
| R, E, 2000 | Lớn hơn mọi tổng | None | (None, 6) | None |
| R, E, 100 | Nhỏ hơn mọi tổng | None | (None, 5) | None |
| [100, 200], [100, 200, 200], 300 | (0, 1), (0, 2) hoặc (1, 0) | (0, 1) | ((0, 2), 1) | (0, 1) |
| Sổ chẵn A, sổ lẻ B, 399999 | Có cặp 0 + 399999 | (0, 199999) | ((0, 199999), 1) | (0, 199999) |

A gồm 200.000 số chẵn từ 0 đến 399.998, B gồm 200.000 số lẻ từ 1 đến 399.999. Ở hàng cuối, vét cạn tìm được cặp ngay trong lần duyệt sổ phụ thu đầu tiên. Với hóa đơn 10, tổng chẵn cộng lẻ luôn lẻ nên không có nghiệm. Bộ thử lớn xác nhận hai con trỏ trả (None, 200005), bảng băm trả None và cả hai đạt giới hạn 2 giây mỗi cách.
