# Phân tích lỗi: đối soát hai khoản đặt cọc

Sổ dùng để chạy tay: `[900, 350, 1250, 600, 350, 800]` (vị trí 0 đến 5).

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | [900] | -200 | Không |
| 1 | 350 | [900, 350] | 350 | Có, `seen.index(350)` = 1, trả `((1, 1), 2)` |

Hàm dừng sau 2 khoản và ghép đơn 1 với chính nó. Đơn 350 ở vị trí 4 chưa hề được xét.

## 2. Lỗi ghép một đơn với chính nó

**Dòng gây lỗi:** `seen.append(amounts[j])` đứng **trước** `if need in seen`.

**Trái với đặc tả:** B4 (tra `need`) phải làm trước B5 (ghi khoản đang xét). Mã hiện tại ghi trước rồi mới tra, nên lúc tra, `seen` đã chứa chính đơn `j`. Khi `need == amounts[j]`, tức `transfer == 2 * amounts[j]`, đơn đó khớp với chính nó.

**Vì sao 1500 và 1600 không lộ lỗi:** lỗi chỉ xảy ra khi có đơn bằng đúng một nửa khoản chuyển. Một nửa của 1500 là 750, của 1600 là 800.

- Với 1500, sổ không có đơn nào 750, nên không đơn nào tự ghép được.
- Với 1600, sổ có đơn 800 ở vị trí 5, nhưng hàm đã tìm được cặp (1, 2) và dừng ở j = 2, chưa đi tới đơn 800.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

`seen` là list, nên `need in seen` phải dò lần lượt từng phần tử. Phép này tự nó là một vòng lặp ẩn bên trong vòng `for`.

Mã hiện tại ghi trước rồi tra, nên ở vòng `j` list có `j + 1` phần tử. Khi không khớp, phải so hết cả list. Với n = 60.000:

1 + 2 + ... + n = n(n + 1) / 2 = 60.000 × 60.001 / 2 = **1.800.030.000**, khoảng 1,8 tỷ phép so.

Một vòng `for` chạy n lần, mỗi lần tốn O(n), nên tổng là O(n²), bằng vét cạn. Số phép so này không thể xong trong 2 giây.

## 4. Ghi gì vào từ điển

Ghi `seen[amounts[j]] = j`, tức khóa là số tiền, giá trị là vị trí.

- Khóa là số tiền vì ta tra theo `need`, mà `need` là một số tiền. Tra trong từ điển trung bình O(1).
- Giá trị là vị trí vì kết quả phải trả `(i, j)` để kế toán đánh dấu đúng đơn. Nếu chỉ ghi số tiền (như một `set`), ta biết đã gặp `need` nhưng không biết nó ở đơn nào, phải dò lại cả sổ để tìm.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Kết quả tra | seen sau vòng |
|---|---|---|---|---|---|
| 0 | 900 | {} | -200 | Không có | {900: 0} |
| 1 | 350 | {900: 0} | 350 | Không có | {900: 0, 350: 1} |
| 2 | 1250 | {900: 0, 350: 1} | -550 | Không có | {900: 0, 350: 1, 1250: 2} |
| 3 | 600 | {900: 0, 350: 1, 1250: 2} | 100 | Không có | {900: 0, 350: 1, 1250: 2, 600: 3} |
| 4 | 350 | {900: 0, 350: 1, 1250: 2, 600: 3} | 350 | **Có, seen[350] = 1** | (đã trả kết quả) |

Hàm dừng ở **j = 4**, trả về **`((1, 4), 5)`**: đơn 1 và 4, đã xét 5 khoản.

## 6. Sổ có nhiều đơn cùng số tiền

Khi j = 4, lúc tra `seen[350]` đang là **1**. Đơn 4 chưa được ghi vào, vì tra trước, ghi sau.

Nếu sổ có ba đơn 350 (ví dụ ở vị trí 1, 4 và 6), hàm trả cặp **(1, 4)**: cặp hoàn thành sớm nhất khi duyệt từ đầu sổ. Đơn 6 không được xét tới.

Khi khoản chuyển khác 700, đơn 350 ở vị trí sau ghi đè vị trí cũ (`seen[350]` từ 1 thành 4). Việc này không làm mất cặp nào, vì chỉ cần một đơn 350 đứng trước là đủ để ghép.

## 7. Độ phức tạp, so với hai con trỏ

**Sau khi sửa:**

- Thời gian: **O(n)** trung bình (n vòng, mỗi vòng tra và ghi từ điển O(1)). Trường hợp xấu nhất về lý thuyết là O(n²) nếu các khóa va chạm băm liên tục.
- Bộ nhớ phụ: **O(n)** cho từ điển.

**So với hai con trỏ:** hai con trỏ cần sổ đã xếp. Xếp mất O(n log n), sau đó duyệt O(n).

Ở đây không xếp sổ vì:

- Xếp `amounts` làm mất vị trí gốc, trong khi kế toán cần đúng vị trí trong sổ, và đề yêu cầu không xếp lại `amounts`.
- Muốn giữ vị trí thì phải tạo bản sao gồm các cặp (số tiền, vị trí). Như vậy vẫn tốn O(n) bộ nhớ, thời gian O(n log n) chậm hơn, mã dài hơn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sổ rỗng: `[]`, chuyển 1500 | `(None, 0)` | `(None, 0)` |
| Một đơn: `[900]`, chuyển 1800 | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng số tiền: `[350, 350]`, chuyển 700 | `((0, 1), 2)` | `((0, 1), 2)` |
| Chuyển bằng hai lần một đơn duy nhất: `[900, 350, 600]`, chuyển 1800 | `(None, 3)` | `(None, 3)` |
| Không có cặp: `[900, 350, 1250]`, chuyển 5000 | `(None, 3)` | `(None, 3)` |
