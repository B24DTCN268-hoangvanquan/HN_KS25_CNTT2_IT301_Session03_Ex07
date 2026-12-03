# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)

| Tầng (years) | Giá trị trả về | Lãi được tính trên |
|---|---|---|
| 1 | `10600000` | `10000000` (tiền gốc ban đầu) |
| 2 | `11200000` | `10000000` (lẽ ra phải trên `10600000`) |
| 3 | `11800000` | `10000000` (lẽ ra phải trên `11236000`) |

Vì sao năm 1 vẫn đúng: vì năm 1 là năm đầu tiên nên số dư đầu năm chính là `principal` (`10000000`), trùng với cách tính `principal * rate // 100` ở bản cũ[cite: 30, 31].

## 2. Phần ghép đúng

Gọi `prev = balance_after(principal, rate, years - 1)` là số dư đầu năm `years`, thì phần ghép đúng là:
`prev + prev * rate // 100`.
Kiểm tra với `10000000`, lãi `6%`, `3` năm: năm 1 ra `10600000`, năm 2 ra `11236000`, năm 3 ra `11910160`[cite: 30].

## 3. years = 0 và cơ sở đúng

Với `years = 0`, mã cũ không khớp `years == 1` nên gọi tiếp `balance_after(principal, rate, -1)`, rồi `-2`, `-3`... mãi tới khi gặp `RecursionError`[cite: 30, 31].
Sửa cơ sở thành `if years <= 0: return principal` để `years = 0` trả về ngay tiền gốc ban đầu[cite: 30, 31].

## 4. Chạy tay history(10000000, 6, 2)

- `history(10000000, 6, 0)` trả về `[10000000]`.
- Ở tầng `years = 1`, `prev_list.append(...)` sửa list tại chỗ và trả về `None` nên tầng 1 trả về `None`.
- Ở tầng `years = 2`, kết quả gọi `history(..., 1)` là `None`, nên gọi `.append(...)` trên `None` gây ra `AttributeError: 'NoneType' object has no attribute 'append'`[cite: 30, 31].

## 5. history sau khi sửa; số lời gọi

Mình sửa `history` lấy phần tử cuối của danh sách năm trước (`prev_list[-1]`) để cộng lãi rồi nối thêm `[new_balance]`, không gọi lại `balance_after` nên với `years = n` chỉ cần `n + 1` lời gọi `history` (từ `n` về `0`) thay vì gọi chồng thêm `balance_after` ở mỗi tầng[cite: 30, 31].

## 6. Làm tròn từng năm và làm tròn ở cuối

Phải làm tròn xuống từng năm vì mỗi năm ngân hàng chốt lãi rồi cộng vào số dư để tái tục năm sau; làm tròn ở cuối bỏ qua phần lẻ bị cắt ở từng kỳ nên sẽ lệch[cite: 30].

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---|---|---|---|---|
| `999` | `7` | `2` | `1142` (`999 -> 1068 -> 1142`) | `1143` (`999 * 1.07^2` làm tròn xuống `1143`) |