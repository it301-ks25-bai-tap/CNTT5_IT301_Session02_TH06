# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | `choice` (`str`: `1` hoặc `2`); nếu chọn `2` nhập thêm `k` (`str` số nguyên dương) | `1`: in từng dòng `<MÃ> \| <LOẠI> \| <tiền> \| số dư <tiền>`; `2`: in tối đa `k` giao dịch gần nhất (mới nhất trước) | `k` không phải số nguyên dương (`0`, `-1`, `abc`, rỗng): `Lỗi: Số giao dịch phải là số nguyên dương` |
| 2 | `kind_text` (`str`: `THU`/`CHI`, không phân biệt hoa thường), `amount_text` (`str` số nguyên dương) | Tự sinh mã `GDxxx`, thêm vào cuối sổ và in `Đã ghi <MÃ>. Số dư: <tiền>` | Sai loại: `Lỗi: Loại giao dịch phải là THU hoặc CHI`; Sai tiền (`0`, `-5`, `1.5`, chữ): `Lỗi: Số tiền phải là số nguyên dương`; Chi vượt số dư: `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>` (chi đúng bằng số dư đưa số dư về `0đ` vẫn hợp lệ; sổ giữ nguyên khi lỗi) |
| 3 (2 báo cáo) | `choice` (`str`: `1` hoặc `2`) | `1`: `Tổng thu: <tiền> \| Tổng chi: <tiền> \| Số dư: <tiền>`; `2`: đánh số `1..3` top 3 khoản chi lớn nhất (bằng tiền giữ thứ tự trong sổ) | Chưa có khoản chi nào ở báo cáo `2`: `Chưa có khoản chi nào.` |
| 4 | Không cần nhập thêm | Bảng các dòng `n \| tính số dư (ms) \| getsizeof list sổ (byte)` cho `n = 20.000, 40.000, 80.000` | Không có (dùng `make_big_book(n)` cố định) |
| Menu chính, menu phụ | `choice` (`str`) | Chạy chức năng tương ứng; chọn `5` in `Chốt ca với số dư <tiền>. Tạm biệt!` và thoát | Menu phụ sai: `Lựa chọn không hợp lệ.`; Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
Khởi tạo book = make_book() (6 giao dịch mẫu, quỹ đầu ca OPENING = 2.000.000đ)
Lặp vô hạn:
    In menu chính (1..5) và đọc lựa chọn
    Nếu chọn 1 (Xem sổ quỹ):
        Đọc cách xem (1: toàn bộ kèm số dư, 2: k giao dịch gần nhất)
        Nếu chọn 1: chạy running_balances(book) một lượt và in từng dòng
        Nếu chọn 2: kiểm tra k nguyên dương; nếu hợp lệ in đảo ngược k phần tử cuối
        Nếu khác: in "Lựa chọn không hợp lệ."
    Nếu chọn 2 (Ghi giao dịch):
        Đọc loại (THU/CHI) và số tiền
        Kiểm tra loại -> kiểm tra số tiền > 0 -> nếu CHI kiểm tra số tiền <= balance(book)
        Hợp lệ thì thêm vào cuối sổ và in mã mới + số dư mới; sai thì in "Lỗi: <thông báo>"
    Nếu chọn 3 (Báo cáo):
        Đọc loại báo cáo (1: tổng thu/chi/số dư, 2: top 3 khoản chi)
        Nếu khác 1 và 2: in "Lựa chọn không hợp lệ."
    Nếu chọn 4 (Đo hiệu năng):
        Gọi benchmark((20000, 40000, 80000)) và in bảng ms cùng kích thước byte
    Nếu chọn 5 (Thoát):
        In lời chào kèm số dư cuối và dừng chương trình
    Khác:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---:|---|---:|
| Cộng lại từ đầu cho mỗi dòng | $1 + 2 + \dots + n = \frac{n(n+1)}{2}$ | $O(n^2)$ | $\approx 800.020.000$ phép cộng (khoảng vài chục giây, dễ treo giao diện) |
| Một lượt duyệt | $n$ | $O(n)$ | $40.000$ phép cộng (vài mili-giây, dưới 1 giây) |

Với cách **một lượt duyệt** (`running_balances`), ta giữ biến tích lũy `current = OPENING`, mỗi bước chỉ cộng hoặc trừ giao dịch hiện tại rồi ghi vào list kết quả nên chi phí giảm từ bậc hai $O(n^2)$ xuống tuyến tính $O(n)$.

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Python 3.12.10, Windows AMD64 (`benchmark((20000, 40000, 80000), number=10)`).

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---:|---:|---:|
| 20.000 | 1.04 | 173016 |
| 40.000 | 2.21 (x2.1) | 351064 |
| 80.000 | 4.42 (x2.0) | 711960 |

Nhận xét:
- **Khi `n` tăng gấp đôi:** Thời gian tính `balance` tăng khoảng **2,0–2,1 lần** ($1,04 \rightarrow 2,21 \rightarrow 4,42\text{ ms}$) và `sys.getsizeof(book)` cũng tăng khoảng **2,03 lần** ($173.016 \rightarrow 351.064 \rightarrow 711.960\text{ byte}$), khớp với độ phức tạp tuyến tính $O(n)$ về thời gian và bộ nhớ mảng tham chiếu.
- **`sys.getsizeof` của list sổ có tính các list con không?** **Không.** Trong Python, `sys.getsizeof(book)` chỉ đo kích thước vỏ đối tượng `list` ngoài cùng và mảng con trỏ 8 byte (trên hệ 64-bit) trỏ tới từng phần tử (cộng thêm phần bộ nhớ cấp phát dư của mảng động), không cộng kích thước của từng list con `[mã, loại, số tiền]` hay các chuỗi/số nguyên bên trong.
