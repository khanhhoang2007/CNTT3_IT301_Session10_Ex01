# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác     | \_items sau thao tác | Trả về                              |
| ------------ | -------------------- | ----------------------------------- |
| push("TH01") | [TH01]               | None                                |
| push("TH02") | [TH01, TH02]         | None                                |
| push("TH03") | [TH01, TH02, TH03]   | None                                |
| peek()       | [TH01, TH02, TH03]   | TH01                                |
| pop()        | [TH02, TH03]         | TH01                                |
| size()       | [TH02, TH03]         | 2                                   |
| peek()       | [TH02, TH03]         | TH02                                |
| pop()        | [TH03]               | TH02                                |
| pop()        | []                   | TH03                                |
| is_empty()   | []                   | True                                |
| peek()       | []                   | IndexError: list index out of range |

Mã hiện tại coi **TH01** (thùng đặt đầu tiên, nằm ở đáy) là thùng trên cùng.

## 2. Đỉnh ở đầu hay cuối list; push và pop

- `pop(0)` và `_items[0]` coi đỉnh ở **đầu** list, còn `append` lại thêm vào **cuối** list.
- Vậy push và pop làm việc ở hai đầu khác nhau. Kết quả là "vào trước, ra trước" (giống hàng đợi).
- Muốn "vào sau, ra trước" thì thùng vừa đặt vào phải được lấy ra đầu tiên, nên push và pop phải cùng một đầu.
- Cách sửa: đặt đỉnh ở cuối list, dùng `append`, `pop()`, `_items[-1]`.

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

- Chồng n thùng: `pop(0)` phải dịch **n - 1** tham chiếu lên trước một ô.
- Lấy hết chồng: (n-1) + (n-2) + ... + 0 = **n(n-1)/2** lần dịch. Với n = 100.000 là gần 5 tỉ lần.

|               | Một lần pop | Lấy hết n thùng |
| ------------- | ----------- | --------------- |
| Trước khi sửa | O(n)        | O(n²)           |
| Sau khi sửa   | O(1)        | O(n)            |

## 4. peek trên chồng rỗng

`peek` không kiểm tra rỗng mà đọc thẳng `_items[0]`. List rỗng không có phần tử nào nên Python tự báo `list index out of range`.
Cách sửa: kiểm tra `is_empty()` trước, nếu rỗng thì `raise IndexError("ngăn xếp rỗng")`.

## 5. Các thứ tự lấy ra có thể với 3 thùng

Xếp theo thứ tự TH01, TH02, TH03, được lấy xen kẽ:

| Thao tác                              | Thứ tự lấy ra    |
| ------------------------------------- | ---------------- |
| push 1, pop, push 2, pop, push 3, pop | TH01, TH02, TH03 |
| push 1, pop, push 2, push 3, pop, pop | TH01, TH03, TH02 |
| push 1, push 2, pop, pop, push 3, pop | TH02, TH01, TH03 |
| push 1, push 2, pop, push 3, pop, pop | TH02, TH03, TH01 |
| push 1, push 2, push 3, pop, pop, pop | TH03, TH02, TH01 |

Có 5 thứ tự. Thứ tự **TH01, TH02, TH03 xảy ra được** nếu mỗi thùng được lấy ra ngay sau khi đặt.
Chỉ có TH03, TH01, TH02 là không thể: khi lấy TH03 trước thì TH02 đang nằm trên TH01.

## 6. Bộ dữ liệu thử

| Dữ liệu                                                           | Kết quả mong đợi                       | Sau khi sửa |
| ----------------------------------------------------------------- | -------------------------------------- | ----------- |
| Chồng rỗng: pop(), peek()                                         | Cả hai báo IndexError("ngăn xếp rỗng") | Đúng        |
| 1 thùng: push TH01, peek, size, pop, is_empty                     | TH01, 1, TH01, True                    | Đúng        |
| Push sau khi pop: push TH01, TH02; pop; push TH03; peek, pop, pop | TH03, TH03, TH01                       | Đúng        |
| Peek hai lần: push TH01, TH02; peek, peek, size                   | TH02, TH02, 2                          | Đúng        |

## 7. Nếu cài bằng chuỗi nút

- Nên đặt đỉnh ở **head**: thêm và bỏ nút ở head đều là O(1).
- Nếu đặt ở tail (danh sách liên kết đơn): thêm thì O(1) khi có con trỏ tail, nhưng bỏ nút cuối phải đi từ đầu để tìm nút đứng trước, tốn O(n).
- Máy quét **không phải sửa**, vì tên phương thức, giá trị trả về và thông báo lỗi giữ nguyên. Chỉ phần cài đặt bên trong lớp thay đổi.
