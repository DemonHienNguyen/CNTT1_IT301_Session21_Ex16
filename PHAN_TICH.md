# Phân tích và thiết kế: đối soát hóa đơn gộp với hai sổ

## 1. Input / Output

### 1.1. `match_brute(rooms, extras, invoice)`

- **Input**
  - `rooms`: list các khoản tiền phòng, có thể rỗng hoặc chưa xếp.
  - `extras`: list các khoản phụ thu, có thể rỗng hoặc chưa xếp.
  - `invoice`: hóa đơn cần đối soát.
- **Output hợp lệ**
  - Trả `(i, j)` đầu tiên theo thứ tự hai vòng lặp:
    - `i` tăng từ 0 đến `len(rooms)-1`
    - `j` tăng từ 0 đến `len(extras)-1`
    - `rooms[i] + extras[j] == invoice`
  - Cặp này là cặp đầu tiên mà vét cạn gặp.
- **Bẫy**
  - Một sổ rỗng: `None`.
  - Hai sổ cùng số tiền: `[400]`, `[400]`, invoice 800 -> `(0,0)`.
  - Hai khoản 400 cùng trong sổ rooms: không được ghép với nhau; brute
    chỉ ghép `rooms[i]` với `extras[j]`.
  - Không khớp: `None`.
  - Nhiều cặp đúng: trả cặp đầu tiên theo hai vòng lặp.

### 1.2. `match_two_pointers(rooms, extras, invoice)`

- **Input**
  - `rooms`: sổ tiền phòng đã xếp tăng dần.
  - `extras`: sổ phụ thu đã xếp tăng dần.
  - `invoice`: hóa đơn cần đối soát.
- **Output hợp lệ**
  - Trả `((i,j), steps)` nếu:
    - `0 <= i < len(rooms)`
    - `0 <= j < len(extras)`
    - `rooms[i] + extras[j] == invoice`
  - `steps` là số lần tính tổng.
- **Không khớp**
  - Trả `(None, steps)`.
  - `steps` không vượt quá `len(rooms) + len(extras)`.
- **Bẫy**
  - `rooms` rỗng hoặc `extras` rỗng: `(None,0)`.
  - Hai sổ cùng số tiền: `[400]`, `[400]`, invoice 800 -> `((0,0),1)`.
  - `i == j` vẫn hợp lệ vì hai index thuộc hai sổ khác nhau.
  - Hai sổ dài khác nhau: điều kiện dừng phải xét riêng `i` và `j`.
  - Không khớp lớn hơn mọi tổng hoặc nhỏ hơn mọi tổng: trả `None` với số
    bước phù hợp.

### 1.3. `match_hash(rooms, extras, invoice)`

- **Input**
  - `rooms`: sổ tiền phòng, không cần xếp.
  - `extras`: sổ phụ thu, không cần xếp.
  - `invoice`: hóa đơn.
- **Output hợp lệ**
  - Trả `(i,j)` với:
    - `0 <= i < len(rooms)`
    - `0 <= j < len(extras)`
    - `rooms[i] + extras[j] == invoice`
  - `i` là index trong `rooms`, `j` là index trong `extras`.
- **Vị trí trùng giá**
  - Từ điển lưu `giá -> vị trí đầu tiên`.
  - Nếu extras có nhiều khoản cùng giá, dùng vị trí đầu tiên.
- **Bẫy**
  - Một sổ rỗng: `None`.
  - Hai sổ chưa xếp: vẫn phải tìm đúng.
  - Cùng số tiền ở hai sổ: `[400]`, `[400]`, invoice 800 -> `(0,0)`.
  - Hai khoản cùng giá trong extras: dùng index đầu tiên.
  - Không khớp: `None`.

### 1.4. `match_line(rooms, extras, invoice)`

- **Input**
  - `rooms`, `extras`, `invoice` như trên.
- **Output hợp lệ**
  - Dùng kết quả của `match_two_pointers`.
  - Có cặp:
    `"Hóa đơn <invoice>: tiền phòng <rooms[i]> + phụ thu <extras[j]>, <steps> bước"`
  - Ví dụ:
    `"Hóa đơn 1080: tiền phòng 700 + phụ thu 380, 5 bước"`
- **Không khớp**
  - `"Hóa đơn <invoice>: không khớp, <steps> bước"`
  - Ví dụ:
    `"Hóa đơn 2000: không khớp, 6 bước"`
- **Bẫy**
  - Sổ rỗng: dòng không khớp, 0 bước.
  - Cặp tại `i == j`: vẫn in đúng tiền phòng và phụ thu.
  - Số bước phải lấy từ `count`, không được hardcode.

## 2. Ba giải pháp

### 2.1. Giải pháp 1: Vét cạn

#### Ý tưởng

Thử tất cả cặp `(i,j)`:

```text
rooms[i] + extras[j]
```

Trả cặp đầu tiên đúng hóa đơn.

#### Các bước

**B1.** Duyệt `i` từ 0 đến `len(rooms)-1`.

**B2.** Với mỗi `i`, duyệt `j` từ 0 đến `len(extras)-1`.

**B3.** Tính `rooms[i] + extras[j]`.

**B4.** Nếu bằng `invoice`, trả `(i,j)`.

**B5.** Nếu hết hai vòng lặp mà không tìm thấy, trả `None`.

#### Ưu điểm

- Đơn giản.
- Không cần sổ đã xếp.
- Trả cặp đầu tiên đúng theo thứ tự hai vòng lặp.
- Là bản đối chiếu đáng tin cậy.

#### Nhược điểm

- Thời gian `O(nm)`.
- Với 200.000 khoản mỗi sổ, số cặp phải xét xấu nhất là:

```text
200000 * 200000 = 40.000.000.000 cặp
```

Không phù hợp chạy thật.

### 2.2. Giải pháp 2: Hai con trỏ trên hai list

#### Ý tưởng

- `i` đi từ đầu sổ tiền phòng.
- `j` đi từ cuối sổ phụ thu.
- Hai sổ đã xếp tăng dần.
- Tính tổng `rooms[i] + extras[j]`.

#### Các bước

**B1.** Khởi tạo:

```text
i = 0
j = len(extras) - 1
steps = 0
```

**B2.** Khi `i < len(rooms)` và `j >= 0`, lặp.

**B3.** Tăng `steps` mỗi lần tính tổng.

**B4.** Tính:

```text
total = rooms[i] + extras[j]
```

**B5.** Nếu `total == invoice`, trả `((i,j), steps)`.

**B6.** Nếu `total < invoice`, tăng `i`.

**B7.** Nếu `total > invoice`, giảm `j`.

**B8.** Khi một con trỏ đi hết sổ, trả `(None, steps)`.

#### Điều kiện dừng đúng

```python
while i < len(rooms) and j >= 0:
```

Không dùng:

```python
while i < j:
```

vì `i` và `j` thuộc hai sổ khác nhau. So sánh `i < j` không có nghĩa với độ
dài khác nhau hoặc khi `i == j`.

### 2.3. Giải pháp 3: Bảng băm

#### Ý tưởng

- Ghi mọi khoản phụ thu vào từ điển:

```text
giá phụ thu -> vị trí đầu tiên
```

- Duyệt sổ tiền phòng một lần.
- Với `rooms[i]`, tính:

```text
need = invoice - rooms[i]
```

- Nếu `need` có trong từ điển, cặp `(i, seen[need])` hợp lệ.

#### Các bước

**B1.** Khởi tạo `seen = {}`.

**B2.** Duyệt `extras` từ trái sang phải.

**B3.** Với mỗi `extra` tại index `j`:

```python
if extra not in seen:
    seen[extra] = j
```

Như vậy giá trùng nhau giữ vị trí đầu tiên.

**B4.** Duyệt `rooms` từ trái sang phải.

**B5.** Tính:

```text
need = invoice - rooms[i]
```

**B6.** Nếu `need in seen`, trả:

```text
(i, seen[need])
```

**B7.** Nếu hết rooms mà không tìm thấy, trả `None`.

#### Vì sao không cần xếp

Từ điển tra trực tiếp giá còn thiếu, nên không phụ thuộc vào thứ tự.
List `rooms` và `extras` có thể chưa xếp, nhưng index trả về vẫn đúng với list
gốc.

## 3. Lưu đồ hai con trỏ

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[i = 0, j = len(extras)-1, steps = 0]
    B --> C{i < len(rooms) và j >= 0?}
    C -- Không --> Z([Trả None, steps])
    C -- Có --> D[steps = steps + 1]
    D --> E[total = rooms[i] + extras[j]]
    E --> F{total == invoice?}
    F -- Có --> G[Trả ((i,j), steps)]
    F -- Không --> H{total < invoice?}
    H -- Có --> I[i = i + 1]
    H -- Không --> J[j = j - 1]
    I --> C
    J --> C
    G --> K([Kết thúc])
    Z --> K
```

## 4. Chạy tay hai con trỏ

Danh sách kịch bản:

```text
rooms  = [300, 450, 450, 700, 900, 1200]
extras = [50, 120, 200, 380, 500]
```

### 4.1. Hóa đơn 1080

| Bước | i | j | rooms[i] | extras[j] | Tổng | So với 1080 | Dịch |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 4 | 300 | 500 | 800 | 800 < 1080 | `i++` |
| 2 | 1 | 4 | 450 | 500 | 950 | 950 < 1080 | `i++` |
| 3 | 2 | 4 | 450 | 500 | 950 | 950 < 1080 | `i++` |
| 4 | 3 | 4 | 700 | 500 | 1200 | 1200 > 1080 | `j--` |
| 5 | 3 | 3 | 700 | 380 | 1080 | bằng | trả `(3,3)` |

Output:

```text
Hóa đơn 1080: tiền phòng 700 + phụ thu 380, 5 bước
```

### 4.2. Hóa đơn 900

| Bước | i | j | rooms[i] | extras[j] | Tổng | So với 900 | Dịch |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 4 | 300 | 500 | 800 | 800 < 900 | `i++` |
| 2 | 1 | 4 | 450 | 500 | 950 | 950 > 900 | `j--` |
| 3 | 1 | 3 | 450 | 380 | 830 | 830 < 900 | `i++` |
| 4 | 2 | 3 | 450 | 380 | 830 | 830 < 900 | `i++` |
| 5 | 3 | 3 | 700 | 380 | 1080 | 1080 > 900 | `j--` |
| 6 | 3 | 2 | 700 | 200 | 900 | bằng | trả `(3,2)` |

Output:

```text
Hóa đơn 900: tiền phòng 700 + phụ thu 200, 6 bước
```

## 5. Vì sao bỏ được một khoản

### Khi tổng nhỏ hơn hóa đơn

```text
rooms[i] + extras[j] < invoice
```

Trong `extras` đã xếp tăng dần:

- `extras[j]` là khoản phụ thu lớn nhất còn lại.
- Nếu `rooms[i] + extras[j]` đã nhỏ hơn hóa đơn, thì mọi khoản phụ thu
  `extras[k]` với `k < j` còn nhỏ hơn hoặc bằng `extras[j]`.
- Với cùng `rooms[i]`, mọi tổng:

```text
rooms[i] + extras[k] <= rooms[i] + extras[j] < invoice
```

Nên không thể ghép `rooms[i]` với bất kỳ khoản phụ thu còn lại ở bên trái
`j`. Có thể bỏ `rooms[i]`, tăng `i`.

### Khi tổng lớn hơn hóa đơn

```text
rooms[i] + extras[j] > invoice
```

Trong `rooms` đã xếp tăng dần:

- `rooms[i]` là khoản tiền phòng nhỏ nhất còn lại.
- Nếu `rooms[i] + extras[j]` đã lớn hơn hóa đơn, thì mọi khoản tiền phòng
  `rooms[k]` với `k > i` còn lớn hơn hoặc bằng `rooms[i]`.
- Với cùng `extras[j]`, mọi tổng:

```text
rooms[k] + extras[j] >= rooms[i] + extras[j] > invoice
```

Nên không thể ghép `extras[j]` với bất kỳ khoản tiền phòng còn lại ở bên phải
`i`. Có thể bỏ `extras[j]`, giảm `j`.

## 6. Vì sao `j` phải bắt đầu từ cuối

`j` bắt đầu từ cuối `extras` để thử khoản phụ thu lớn nhất trước.

Nếu `i` và `j` cùng đi từ đầu:

```text
i = 0, j = 0
```

Hóa đơn 1080:

```text
rooms[0] + extras[0] = 300 + 50 = 350
```

Tổng nhỏ hơn 1080, nên thuật toán tăng `i`:

```text
rooms[1] + extras[0] = 450 + 50 = 500
```

Tiếp tục tăng `i`:

```text
rooms[2] + extras[0] = 450 + 50 = 500
rooms[3] + extras[0] = 700 + 50 = 750
rooms[4] + extras[0] = 900 + 50 = 950
rooms[5] + extras[0] = 1200 + 50 = 1250
```

Khi tổng lớn hơn, nếu thuật toán giảm `j`, `j` đã là 0 nên không thể giảm.
Nếu tăng `j`, sẽ thử lại các khoản phụ thu nhưng `i` đang ở cuối rooms.

Điều hỏng:

- Không thể dùng một quy tắc “tổng nhỏ thì tăng i, tổng lớn thì giảm j”
  khi cả hai con trỏ cùng đi từ đầu.
- Khi tổng lớn, `j` không thể giảm từ 0.
- Khi tổng nhỏ, `i` có thể đi hết rooms nhưng chưa thử đủ khoản extras.
- Có thể bỏ nhầm khoản hoặc không thể đi đến cặp `(3,3)`.

Vì vậy `j` phải bắt đầu từ cuối để có thể:

- thử khoản phụ thu lớn nhất;
- giảm `j` khi tổng quá lớn;
- tăng `i` khi tổng quá nhỏ.

## 7. Bảng so sánh ba giải pháp

| Tiêu chí | Vét cạn | Hai con trỏ | Bảng băm |
|---|---|---|---|
| Thời gian | `O(nm)` | `O(n+m)` trong trường hợp xấu | `O(n+m)` trung bình |
| Bộ nhớ phụ | `O(1)` | `O(1)` | `O(m)` cho dict extras |
| Điều kiện dữ liệu | Không cần xếp | Cả hai sổ phải xếp tăng dần | Không cần xếp |
| Số bước trên kịch bản | Không đếm bước; xét nhiều cặp | 1080: 5; 900: 6 | Không đếm bước |
| Phù hợp 200.000 khoản | Không phù hợp | Rất phù hợp | Rất phù hợp |

### Số bước thực tế trên kịch bản

- Hóa đơn 1080: 5 bước.
- Hóa đơn 500: 3 bước.
- Hóa đơn 900: 6 bước.
- Hóa đơn 2000: 6 bước.
- Hóa đơn 100: 5 bước.

### Lựa chọn

#### Khi hai sổ đã xếp sẵn

Dùng **hai con trỏ**.

Lý do:

- Chỉ cần `O(n+m)` thời gian.
- Bộ nhớ phụ `O(1)`.
- Không tạo dict hoặc list phụ.
- Không thay đổi thứ tự sổ.
- Số bước thực tế nhỏ.

#### Khi sổ chưa xếp

Dùng **bảng băm**.

Lý do:

- Không cần sắp xếp.
- Duyệt extras một lượt để ghi dict.
- Duyệt rooms một lượt để tra giá còn thiếu.
- Thời gian trung bình `O(n+m)`.
- Giữ index gốc nên trả đúng `(i,j)`.

#### Vì sao vẫn giữ vét cạn

Vét cạn được giữ làm bản đối chiếu:

- Dễ hiểu.
- Không phụ thuộc vào thứ tự.
- Trả cặp đầu tiên theo hai vòng lặp.
- Giúp kiểm tra hai con trỏ và hash có cùng kết luận.
- Với dữ liệu nhỏ, có thể dùng để xác minh kết quả.

## 8. Bộ dữ liệu thử

### 8.1. Dữ liệu mong đợi tính tay

| STT | Input | Mong đợi brute | Mong đợi hai con trỏ | Mong đợi hash |
|---|---|---|---|---|
| 1 | `rooms=[]`, `extras=[50,120,200]`, invoice 500 | `None` | `(None,0)` | `None` |
| 2 | `rooms=[300,450]`, `extras=[]`, invoice 500 | `None` | `(None,0)` | `None` |
| 3 | `rooms=[400]`, `extras=[400]`, invoice 800 | `(0,0)` | `((0,0),1)` | `(0,0)` |
| 4 | `rooms=[400,400]`, `extras=[100]`, invoice 800 | `None` | `(None,2)` | `None` |
| 5 | `rooms=[300,450,450,700,900,1200]`, `extras=[50,120,200,380,500]`, invoice 1080 | `(3,3)` | `((3,3),5)` | `(3,3)` |
| 6 | `rooms=[300,450,450,700,900,1200]`, `extras=[50,120,200,380,500]`, invoice 900 | `(3,2)` | `((3,2),6)` | `(3,2)` |
| 7 | `rooms=[900,300,700]`, `extras=[500,50,380]`, invoice 1080 | `(2,2)` | Không áp dụng; list chưa xếp | `(2,2)` |
| 8 | `rooms=[900,300,700]`, `extras=[200,50,200]`, invoice 500 | `(1,0)` | Không áp dụng; list chưa xếp | `(1,0)` |
| 9 | `rooms=[100]`, `extras=[1,2,3,4,5,6,7,8,9]`, invoice 105 | `(0,4)` | `((0,4),5)` | `(0,4)` |
| 10 | `rooms=[300,450,450,700,900,1200]`, `extras=[50,120,200,380,500]`, invoice 2000 | `None` | `(None,6)` | `None` |

### 8.2. Kết quả code hiện tại trước khi sửa

Các kết quả dưới đây là kết quả của code hiện tại:

| STT | Vét cạn hiện tại | Hai con trỏ hiện tại | Hash hiện tại |
|---|---|---|---|
| 1 | `None` | `IndexError` | `None` |
| 2 | `None` | `(None,0)` | `None` |
| 3 | `(0,0)` | `(None,0)` | `(0,0)` |
| 4 | `None` | `(None,0)` | `None` |
| 5 | `(3,3)` | `((3,3),5)` | `(3,3)` |
| 6 | `(3,2)` | `((3,2),6)` | `(3,2)` |
| 7 | `(2,2)` | Không áp dụng | `(2,2)` |
| 8 | `(1,0)` | Không áp dụng | `(2,1)` |
| 9 | `(0,4)` | `((0,4),5)` | `(0,4)` |
| 10 | `None` | `(None,6)` | `None` |

Các sai hiện tại:

- STT 1: `while i < j` làm rooms rỗng nhưng `i < j` vẫn đúng, nên cố truy cập
  `rooms[0]` và gây `IndexError`.
- STT 2: extras rỗng làm `j=-1`, nên `i < j` sai và current trả None0.
  Đây là trường hợp may mắn đúng kết quả, nhưng điều kiện dừng vẫn không
  biểu diễn đúng “từng con trỏ với sổ của nó”.
- STT 3: `i == j` không vào vòng lặp, nên hai con trỏ trả None0.
- STT 4: `i < j` không vào vòng lặp, nên trả None0 thay vì duyệt 2 bước.
- STT 8: hash trả `(2,1)` vì:
  - dict ghi đè vị trí 200 thành index 2;
  - hash trả `(seen[need], idx)` nên thứ tự `(j,i)` bị đảo.
- STT 7: hash hiện tại đúng trong trường hợp này nhưng chưa chứng minh
  duplicate giữ vị trí đầu.

### 8.3. Kết quả sau khi sửa

Sau khi sửa:

```python
while i < len(rooms) and j >= 0:
```

```python
seen = {}
for idx, extra in enumerate(extras):
    if extra not in seen:
        seen[extra] = idx
```

```python
return idx, seen[need]
```

```python
return f"... {count} bước"
```

cần chạy lại:

```powershell
python -m pytest -q
```

Sau đó cập nhật bảng “Kết quả code hiện tại” thành kết quả thực tế sau sửa.
Kết quả mong đợi trong bảng 8.1 là kết quả phải đạt.

## 9. Dữ liệu lớn

### 9.1. 200.000 khoản mỗi sổ

Test:

```python
a = list(range(0, 400000, 2))
b = list(range(1, 400001, 2))
```

Hai sổ có 200.000 phần tử:

- `a`: số chẵn từ 0 đến 399998.
- `b`: số lẻ từ 1 đến 399999.

### 9.2. Invoice 10

Hai con trỏ:

```text
0 + 399999 > 10
```

Giảm j từng bước.
Sau 200.005 bước, j đi hết và trả:

```python
(None, 200005)
```

Hash:

```text
need = 10 - room
```

Không có `need` trong extras, duyệt rooms một lượt và trả `None`.

### 9.3. Invoice 799997

```text
399998 + 399999 = 799997
```

Cặp đúng:

```python
(199999, 199999)
```

Hai con trỏ phải tìm cặp này trong giới hạn 2 giây.

### 9.4. Lý do 2 giây

- Hai con trỏ: `O(n+m)` bước.
- Hash: `O(n+m)` trung bình.
- Vét cạn: `O(nm)`, không dùng trong test dữ liệu lớn.
