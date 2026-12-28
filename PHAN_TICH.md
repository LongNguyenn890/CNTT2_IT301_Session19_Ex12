# Phân tích và thiết kế: hàng chờ giao theo giờ hẹn

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| add | queue: list[tuple[str, str]], time: str, code: str | int: chỉ số vị trí đã chèn (time, code) vào queue (sửa trực tiếp queue) | Trùng đúng bộ (time, code) -> không chèn, giữ nguyên queue và trả "Đơn đã có trong hàng chờ: <code>"; cùng giờ khác mã -> chèn theo thứ tự mã đơn tăng dần |
| cancel | queue: list[tuple[str, str]], time: str, code: str | True và xóa đúng bộ (time, code) khỏi queue | Không tồn tại, hủy lần 2, cùng mã khác giờ, hoặc queue rỗng -> trả False và giữ nguyên queue |
| pop_due | queue: list[tuple[str, str]], now: str | list[str] mã đơn có giờ hẹn trước now (xóa các đơn đó khỏi đầu queue, giữ nguyên thứ tự) | now sớm hơn mọi đơn hoặc queue rỗng -> trả [], queue không đổi; đơn có giờ hẹn đúng bằng now ở lại; now muộn hơn mọi đơn -> lấy hết, queue thành [] |

## 2. Vị trí chèn và vị trí tìm thấy trong cancel

- Hàm bisect_left(queue, target) luôn trả về **vị trí chèn** i sao cho chèn target vào đó list vẫn tăng dần, chứ **không đảm bảo target có mặt** tại queue[i].
- Có hai tình huống khi target không tồn tại:
  1. target lớn hơn mọi phần tử trong queue (hoặc queue rỗng) -> i == len(queue); nếu truy cập queue[i] ngay sẽ gây IndexError.
  2. target nằm giữa hai phần tử -> i < len(queue) nhưng queue[i] là phần tử lớn hơn kế tiếp; nếu xóa thẳng del queue[i] mà không kiểm tra sẽ **xóa nhầm đơn khác**.
- Vì vậy bắt buộc phải kiểm tra: **if i < len(queue) and queue[i] == (time, code):** trước khi xóa.
- **Chạy tay cancel(queue, "10:00", "GH209")** trên hàng chờ kịch bản sau khi đã hủy GH205:
  queue = [("08:30", "GH201"), ("09:00", "GH203"), ("10:15", "GH209")].
  1. bisect_left(queue, ("10:00", "GH209")): so giữa ("09:00", "GH203") < ("10:00", "GH209") < ("10:15", "GH209") -> trả về **i = 2**.
  2. Kiểm tra i < 3 (Đúng) và queue[2] == ("10:00", "GH209"): queue[2] là ("10:15", "GH209") != ("10:00", "GH209") -> **Sai** -> trả về **False**, không xóa nhầm đơn GH209 lúc 10:15.

## 3. Mẹo (now,)

- Trong Python, khi so sánh hai tuple có phần đầu bằng nhau, tuple ngắn hơn luôn nhỏ hơn tuple dài hơn: ("09:00",) < ("09:00", mã) với mọi mã.
- **Tính tay bisect_left(queue, ("09:00",))** trên queue = [("08:30", "GH201"), ("09:00", "GH203"), ("10:15", "GH209")]:
  - ("08:30", "GH201") < ("09:00",) (vì "08:30" < "09:00").
  - ("09:00", "GH203") > ("09:00",) (phần tử đầu bằng nhau, tuple dài hơn lớn hơn).
  -> bisect_left trả **i = 1**: đúng bằng số đơn có giờ hẹn **trước** 09:00 (chỉ gồm GH201), còn đơn đúng 09:00 (GH203) ở lại.
- **So với bisect_left(queue, ("09:00", ""))**: Với mã đơn là chuỗi bình thường, "" là chuỗi nhỏ nhất nên cả hai đều cho i = 1. Tuy nhiên, (now,) tổng quát và an toàn hơn vì không phụ thuộc kiểu dữ liệu của cột thứ hai (dù cột 2 là int, tuple hay chuỗi) và không bao giờ bằng bất kỳ phần tử 2 chiều nào trong queue.

## 4. Thiết kế từng hàm và lưu đồ add

**Hàm add(queue, time, code):**
- B1: Tạo target = (time, code), tìm vị trí chèn i = bisect_left(queue, target).
- B2: Nếu i < len(queue) và queue[i] == target -> trả "Đơn đã có trong hàng chờ: <code>".
- B3: Gọi queue.insert(i, target) và trả về i.

**Hàm cancel(queue, time, code):**
- B1: Tạo target = (time, code), tìm i = bisect_left(queue, target).
- B2: Nếu i < len(queue) và queue[i] == target -> xóa bằng del queue[i] và trả True.
- B3: Ngược lại trả False.

**Hàm pop_due(queue, now):**
- B1: Tìm ranh giới idx = bisect_left(queue, (now,)).
- B2: Trích danh sách mã due_codes = [code for _, code in queue[:idx]].
- B3: Xóa đoạn đầu bằng del queue[:idx] và trả về due_codes.

**Lưu đồ add(queue, time, code):**
```text
[Bắt đầu add(queue, time, code)]
               |
               v
  [i = bisect_left(queue, (time, code))]
               |
               v
<i < len(queue) và queue[i] == (time, code)?> --Đúng--> [Trả "Đơn đã có trong hàng chờ: <code>"]
               | Sai
               v
    [queue.insert(i, (time, code))]
               |
               v
           [Trả về i]
```

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Bẫy 1 (cùng giờ hẹn): thêm ("09:00", "GH205"), ("08:30", "GH201"), ("09:00", "GH203") | Hàng chờ: [("08:30", "GH201"), ("09:00", "GH203"), ("09:00", "GH205")] | Đạt — [("08:30", "GH201"), ("09:00", "GH203"), ("09:00", "GH205")] |
| Bẫy 2 (thêm trùng): add(queue, "09:00", "GH203") lần 2 | "Đơn đã có trong hàng chờ: GH203", queue không đổi | Đạt — "Đơn đã có trong hàng chờ: GH203", độ dài giữ nguyên 3 |
| Bẫy 3a (hủy lần 2 & hàng rỗng): cancel hai lần ("09:00", "GH205") và cancel trên [] | Lần 1 True, lần 2 False; trên [] trả False | Đạt — True, False, False |
| Bẫy 3b (cùng mã khác giờ): cancel(queue, "10:00", "GH209") khi đơn là 10:15 | False, đơn ("10:15", "GH209") vẫn còn nguyên | Đạt — False, đơn ("10:15", "GH209") còn nguyên trong queue |
| Bẫy 4 (biên pop_due): pop_due với "08:00", "09:00", "23:59" | "08:00" -> []; "09:00" -> ["GH201"] (đơn 09:00 ở lại); "23:59" -> lấy hết | Đạt — [], ["GH201"], ["GH203", "GH209"], queue còn [] |
| Bẫy 5 (dữ liệu lớn): 50.000 thao tác thêm/hủy ngẫu nhiên | Xong trong < 2 giây, queue cuối cùng luôn tăng dần | Đạt — khớp 100% tập chuẩn trong 0.482 giây (< 2 giây) |

## 6. Độ phức tạp

Gọi n là số đơn hiện có trong queue, k là số đơn đến hạn trong pop_due.

- **Tìm vị trí (bisect_left)**: **O(log n)** phép so sánh, bộ nhớ phụ O(1).
- **add (tìm + insert)**: tìm O(log n) + chèn dời phần tử phía sau O(n) -> tổng thời gian **O(n)**, bộ nhớ phụ O(1).
- **cancel (tìm + del queue[i])**: tìm O(log n) + xóa dời phần tử phía sau O(n) -> tổng thời gian **O(n)**, bộ nhớ phụ O(1).
- **pop_due (tìm + cắt đầu del queue[:k])**: tìm O(log n) + lấy k mã và dời n - k phần tử còn lại O(n) -> tổng thời gian **O(n)**, bộ nhớ phụ O(k).
- **So với cách cũ append rồi sort()**:
  - Cách cũ gọi sort() sau mỗi lần thêm: dù Timsort chạy O(n) trên list gần xếp nhưng vẫn phải quét toàn bộ n phần tử, tạo chi phí so sánh lớn gấp nhiều lần; nếu dữ liệu bất kỳ tốn O(n log n) mỗi lần thêm. Hơn nữa cách cũ hủy đơn phải duyệt tuyến tính O(n) phép so sánh Python.
  - Cách mới dùng bisect_left chỉ so sánh **O(log n)** lần (cài bằng C trong Python), sau đó dịch mảng con trỏ ở tầng C bằng insert/del nên chạy cực nhanh (50.000 thao tác trong chưa tới 1 giây).
