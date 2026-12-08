# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)

| Tầng (years) | Giá trị trả về | Lãi được tính trên |
|---|---|---|
| 1 | `10600000` (`10000000 + 600000`) | Tiền gốc ban đầu `principal = 10.000.000` |
| 2 | `11200000` (`10600000 + 600000`) | Tiền gốc ban đầu `principal = 10.000.000` (sai, lẽ ra phải tính trên `10.600.000`) |
| 3 | `11800000` (`11200000 + 600000`) | Tiền gốc ban đầu `principal = 10.000.000` (sai, lẽ ra phải tính trên `11.236.000`) |

- **Lãi mỗi năm đang được tính trên số tiền nào:** Mã cũ luôn cộng `principal * rate // 100` (`600.000đ`) ở mọi tầng, tức là **lãi đơn** trên tiền gốc ban đầu `principal`, không phải lãi kép trên số dư đầu năm (kết quả trả về ở năm `years - 1`).
- **Vì sao năm 1 vẫn đúng:** Ở năm 1 (`years == 1`), số dư đầu năm chính là `principal`, nên `principal + principal * rate // 100 = 10.600.000` trùng khớp với quy định lãi kép. Từ năm 2 trở đi mới bị lệch (sau 3 năm ra `11.800.000`, thiếu `110.160đ` so với `11.910.160`).

## 2. Phần ghép đúng

Gọi `prev_balance = balance_after(principal, rate, years - 1)` là số dư đầu năm thứ `years` (tức số dư cuối năm `years - 1`). Phần ghép đúng theo quy định lãi kép là:

```python
prev_balance = balance_after(principal, rate, years - 1)
return prev_balance + prev_balance * rate // 100
```

Kiểm tra lại với `(10000000, 6, 3)`:
- `years = 0` -> `10000000`
- `years = 1` -> `10000000 + 10000000 * 6 // 100 = 10600000`
- `years = 2` -> `10600000 + 10600000 * 6 // 100 = 10600000 + 636000 = 11236000`
- `years = 3` -> `11236000 + 11236000 * 6 // 100 = 11236000 + 674160 = 11910160` (khớp ngân hàng).

## 3. years = 0 và cơ sở đúng

- **Với `years = 0`, lời gọi tiếp theo của mã hiện tại là gì:** Mã cũ chỉ kiểm tra `if years == 1:`, nên khi `years = 0`, điều kiện sai và hàm đi xuống nhánh đệ quy gọi `balance_after(10000000, 6, -1)`, rồi `-2`, `-3`, ... đi mãi về phía số âm cho tới khi vượt giới hạn ngăn xếp và ném `RecursionError`.
- **Sửa trường hợp cơ sở:** Đầu vào hợp lệ nhỏ nhất là `years == 0` (rút ngay trong năm đầu, không hưởng lãi -> trả về `principal`):

```python
if years == 0:
    return principal
```

## 4. Chạy tay history(10000000, 6, 2)

Quá trình gọi của mã hiện tại `return history(principal, rate, years - 1).append(...)`:
1. `history(10000000, 6, 2)` gọi `history(10000000, 6, 1)`.
2. `history(10000000, 6, 1)` gọi `history(10000000, 6, 0)`.
3. **Tầng `years = 0`** chạm cơ sở `if years == 0: return [10000000]` -> trả về `[10000000]` (kiểu `list`).
4. **Tầng `years = 1`** nhận `[10000000]`, thực hiện `[10000000].append(10600000)` -> sửa list tại chỗ thành `[10000000, 10600000]`, nhưng phương thức `list.append()` **trả về `None`**, nên tầng `years = 1` **`return None`** lên cho tầng `years = 2`.
5. **Tầng `years = 2`** nhận được `None` từ `history(10000000, 6, 1)` rồi gọi `None.append(...)` -> **gây ra `AttributeError: 'NoneType' object has no attribute 'append'` tại tầng `years = 2`**.

## 5. history sau khi sửa; số lời gọi

- **Nếu sửa kiểu gọi lại `balance_after` ở mỗi tầng:**
  ```python
  prev = history(principal, rate, years - 1)
  prev.append(balance_after(principal, rate, years))
  return prev
  ```
  Khi đó với `years = n`, ngoài $n$ lần đệ quy của `history` (tổng $n + 1$ lần gọi `history` tính cả lần gọi đầu), mỗi tầng $k = 1 \dots n$ lại gọi `balance_after(..., k)` mất $k$ bước đệ quy ($k + 1$ lần gọi `balance_after` tới tầng `0`). Tổng số lần gọi hàm `balance_after` là $\sum_{k=1}^{n}(k + 1) = \frac{n(n + 3)}{2}$ (độ phức tạp $O(n^2)$).
- **Cách tối ưu chỉ cần $n$ lời gọi đệ quy ($O(n)$) — bản sửa đã dùng trong `tiet_kiem_online.py`:**
  Vì phần tử cuối cùng `prev_history[-1]` chính là số dư cuối năm `years - 1` (tức số dư đầu năm `years`), ta tính trực tiếp số dư năm mới từ `prev_history[-1]` mà **không gọi lại `balance_after`**:
  ```python
  if years == 0:
      return [principal]
  prev_history = history(principal, rate, years - 1)
  last_balance = prev_history[-1]
  prev_history.append(last_balance + last_balance * rate // 100)
  return prev_history
  ```
  Với `years = n`, hàm chỉ thực hiện đúng **$n$ lời gọi đệ quy** (`n -> n-1 -> ... -> 0`, tổng $n + 1$ lần gọi hàm `history`) và không gọi `balance_after` lần nào.

## 6. Làm tròn từng năm và làm tròn ở cuối

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---|---|---|---|---|
| `999` | `7%` | `2` | `1142` | `1143` |

Chi tiết tính với bộ `(999, 7, 2)`:
- **Làm tròn xuống từng năm:**
  - Năm 1: `999 + (999 * 7) // 100 = 999 + 69 = 1068` (phần lẻ `0,93đ` bị làm tròn xuống ngay cuối năm 1).
  - Năm 2: `1068 + (1068 * 7) // 100 = 1068 + 74 = 1142`.
- **Tính một lần ở cuối rồi làm tròn xuống:**
  - $999 \times (1 + 0.07)^2 = 999 \times 1.1449 = 1143.7551 \xrightarrow{\text{làm tròn xuống}} 1143$ (lệch `1đ`).

**Vì sao phải làm tròn xuống từng năm:** Theo quy định hạch toán của ngân hàng, cuối mỗi kỳ hạn 1 năm tiền lãi ghi có vào tài khoản được làm tròn xuống tới đồng; phần lẻ dưới 1 đồng không được cộng vào gốc nên **không sinh lãi ở các năm kế tiếp**. Nếu dồn lại tính và làm tròn một lần ở cuối kỳ, phần lãi lẻ chưa từng tồn tại đó vẫn tiếp tục sinh lãi kép, làm số dư dự kiến sai lệch so với số ngân hàng tất toán.
