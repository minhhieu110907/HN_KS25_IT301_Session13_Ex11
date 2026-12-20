# Phân tích và thiết kế: thiết bị dùng chung

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `shared_devices(logins, limit)` | `logins`: `list` cặp `(mã tài khoản, mã thiết bị)` (`str`); `limit`: `int`. | `dict` ánh xạ `thiết bị -> list tài khoản khác nhau` (giữ thứ tự xuất hiện đầu tiên), chỉ giữ thiết bị có $\ge \text{limit}$ tài khoản. | - Bẫy 1 (đăng nhập lại): chỉ tính 1 lần.<br>- Bẫy 2 (viết khác kiểu/dư khoảng trắng): chuẩn hóa `.strip().upper()` trước khi xét.<br>- Bẫy 4 (`limit < 2`): ném `ValueError("Ngưỡng phải từ 2 trở lên")`; `logins` rỗng trả `{}`.<br>- Bẫy 5 (400.000 lượt / 50.000 thiết bị): xong < 3 giây. |
| `suspicious_accounts(logins, limit)` | `logins`, `limit` (như trên). | `list` mã tài khoản đáng ngờ (không trùng, theo thứ tự xuất hiện trong `shared_devices`). | - Bẫy 3 (tài khoản ở nhiều thiết bị đáng ngờ): chỉ xuất hiện 1 lần.<br>- Bẫy 4: `limit < 2` ném `ValueError`; `logins` rỗng trả `[]`. |
| `alert_lines(logins, limit)` | `logins`, `limit` (như trên). | `list[str]` mỗi thiết bị một dòng dạng `"Thiết bị <MÃ>: <k> tài khoản (<ds>)"`. | Bẫy 4: `limit < 2` ném `ValueError`; không có thiết bị đáng ngờ hoặc `logins` rỗng trả `["Không có thiết bị đáng ngờ"]`. |

## 2. Chạy tay `shared_devices(logins, 3)`

Nhật ký mẫu: `[("KH001", "dev-a1"), ("KH002", "DEV-B7"), ("KH003", "DEV-A1"), ("KH001", "DEV-A1"), ("KH004", "DEV-A1 "), ("KH005", "DEV-C3"), ("KH002", "DEV-C3"), ("kh006", "DEV-B7"), ("KH005", "DEV-B7")]`.

| Lượt | Cặp đã gặp (`seen_pairs`) | Tài khoản theo thiết bị (`accounts_by_device`) |
|---|---|---|
| 1: `("KH001", "dev-a1")` | `{("KH001", "DEV-A1")}` | `{"DEV-A1": ["KH001"]}` |
| 2: `("KH002", "DEV-B7")` | `..., ("KH002", "DEV-B7")` | `{"DEV-A1": ["KH001"], "DEV-B7": ["KH002"]}` |
| 3: `("KH003", "DEV-A1")` | `..., ("KH003", "DEV-A1")` | `{"DEV-A1": ["KH001", "KH003"], "DEV-B7": ["KH002"]}` |
| 4: `("KH001", "DEV-A1")` | *(đã có trong `seen_pairs`, bỏ qua)* | `{"DEV-A1": ["KH001", "KH003"], "DEV-B7": ["KH002"]}` |
| 5: `("KH004", "DEV-A1 ")` | `..., ("KH004", "DEV-A1")` | `{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002"]}` |
| 6: `("KH005", "DEV-C3")` | `..., ("KH005", "DEV-C3")` | `..., "DEV-C3": ["KH005"]` |
| 7: `("KH002", "DEV-C3")` | `..., ("KH002", "DEV-C3")` | `..., "DEV-C3": ["KH005", "KH002"]` |
| 8: `("kh006", "DEV-B7")` | `..., ("KH006", "DEV-B7")` | `..., "DEV-B7": ["KH002", "KH006"]` |
| 9: `("KH005", "DEV-B7")` | `..., ("KH005", "DEV-B7")` | `..., "DEV-B7": ["KH002", "KH006", "KH005"]` |

Lọc $\ge 3$ tài khoản: `DEV-C3` chỉ có 2 tài khoản nên bị loại $\rightarrow$ `{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002", "KH006", "KH005"]}`.

## 3. Khóa `tuple` và kiểm tra đăng nhập lại

- **Cấu trúc dùng để kiểm tra $O(1)$**: Dùng một `set` (`seen_pairs`) lưu các cặp `(account, device)`. Nhờ bảng băm của `set`, phép kiểm tra `pair not in seen_pairs` tốn trung bình **$O(1)$** bất kể nhật ký dài bao nhiêu.
- **Vì sao khóa là `tuple` mà không phải `list`**: `set` trong Python yêu cầu phần tử phải **băm được (hashable)** và bất biến. `tuple` chứa các chuỗi là đối tượng bất biến nên hashable; ngược lại `list` là đối tượng khả biến (mutable), không thể băm nên sẽ gây `TypeError: unhashable type: 'list'` khi đưa vào `set`.

## 4. So sánh `list` và `set` các cặp

Giả sử một thiết bị đã ghi nhận $m$ tài khoản khác nhau:
- **Dùng `account in accounts_of[device]` (`list`)**: Phải dò tuần tự trên `list` độ dài $m$, tốn **$O(m)$** cho mỗi lần kiểm tra (nếu $m$ tài khoản đăng nhập lại nhiều lần sẽ tốn tới $O(m^2)$).
- **Dùng `set` các cặp `(account, device)`**: Bảng băm tính hàm băm của cặp khóa và tra trực tiếp, chỉ tốn **$O(1)$** trung bình cho mỗi lần kiểm tra, không phụ thuộc vào $m$.

## 5. Vị trí kiểm tra `limit`

Kiểm tra `if limit < 2:` phải đặt **ngay ở đầu hàm `shared_devices`** vì:
1. Thất bại nhanh (fail-fast): phát hiện tham số sai ngay lập tức mà không tốn công duyệt cả 400.000 lượt đăng nhập.
2. Nhất quán với trường hợp biên (Bẫy 4): ngay cả khi `logins` rỗng `[]`, nếu `limit < 2` vẫn phải báo `ValueError("Ngưỡng phải từ 2 trở lên")` thay vì trả về `{}` do đi qua vòng lặp rỗng.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `shared_devices(LOGINS, 3)` | `{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002", "KH006", "KH005"]}` | Đạt (`test_thiet_bi_dung_chung`) |
| `shared_devices([("KH1","D"),("KH1","D"),("KH1","d "),("KH2","D")], 3)` (Bẫy 1, 2) | `{}` (chỉ có 2 tài khoản khác nhau) | Đạt (`test_dang_nhap_lai_tinh_mot`) |
| `suspicious_accounts(LOGINS, 2)` và `suspicious_accounts([], 2)` (Bẫy 3, 4) | `["KH001", "KH003", "KH004", "KH002", "KH006", "KH005"]` và `[]` | Đạt (`test_tai_khoan_dang_ngo`) |
| `shared_devices(LOGINS, 1)`, `0`, `-3` (Bẫy 4) | `ValueError("Ngưỡng phải từ 2 trở lên")` | Đạt (`test_nguong_sai`) |
| `alert_lines(LOGINS, 3)` và `alert_lines(LOGINS, 9)` (Bẫy 4) | Dòng `Thiết bị DEV-A1: 3 tài khoản...` và `["Không có thiết bị đáng ngờ"]` | Đạt (`test_dong_canh_bao`) |
| 400.000 lượt trên 50.000 thiết bị, `limit = 4` (Bẫy 5) | 50.000 thiết bị trong < 3 giây | Đạt trong ~0.3s (`test_du_lieu_lon`) |

## 7. Độ phức tạp

Gọi $n$ là số lượt đăng nhập trong `logins`, $d$ là số thiết bị khác nhau, $u$ là tổng số cặp `(tài khoản, thiết bị)` khác nhau ($d \le u \le n$).

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `shared_devices` | Trung bình $O(n)$ (duyệt $n$ lượt, mỗi lượt chuẩn hóa chuỗi và tra `set`/`dict` $O(1)$, lọc cuối $O(d)$). | $O(u)$ cho `seen_pairs` và `accounts_by_device`. |
| `suspicious_accounts` | Trung bình $O(n)$ (gọi `shared_devices` $O(n)$ và duyệt tối đa $u$ tài khoản kèm tra `set` $O(1)$). | $O(u)$ cho `seen` và `result`. |
| `alert_lines` | Trung bình $O(n)$ (gọi `shared_devices` $O(n)$ và định dạng tối đa $d$ dòng). | $O(u)$ cho kết quả từ `shared_devices` và các dòng chuỗi. |
