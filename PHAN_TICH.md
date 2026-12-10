# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem tin nhắn | Số `1` (chuỗi) | `Tin nhắn: Chào anh Hùng` (trống thì `Tin nhắn: (trống)`) | Không có bẫy riêng |
| 2. Gõ một từ | Số `2`, sau đó `Từ:` nhập một chuỗi `str` | `Tin nhắn: <nội dung mới>` | Từ rỗng, toàn khoảng trắng, có khoảng trắng bên trong, dài hơn 20 ký tự: `Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự` |
| 3. Xóa từ cuối | Số `3` | `Đã xóa "<từ>". Tin nhắn: <nội dung mới>` | Tin nhắn trống: `Lỗi: Tin nhắn đang trống` |
| 4. Hoàn tác | Số `4` | `Đã hoàn tác (gõ "<từ>"). Tin nhắn: ...` hoặc `Đã hoàn tác (xóa "<từ>"). Tin nhắn: ...` | Không còn thao tác: `Lỗi: Không có thao tác để hoàn tác` |
| 5. Làm lại | Số `5` | `Đã làm lại (gõ/xóa "<từ>"). Tin nhắn: ...` | Ngăn xếp làm lại rỗng (kể cả sau khi gõ/xóa mới): `Lỗi: Không có thao tác để làm lại` |
| 6. Thoát | Số `6` | `Đã lưu bản nháp. Tạm biệt!` | Không có bẫy riêng |
| Lựa chọn khác | Bất kỳ chuỗi nào ngoài `1`-`6` | Không có | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

Ngăn xếp rỗng: `pop`, `peek` báo `IndexError("ngăn xếp rỗng")`; `peek` không lấy phần tử ra nên `size` không đổi.

## 2. Luồng chương trình

```
tạo Draft; gõ lần lượt "Chào", "anh", "Hùng" bằng type_word (để hoàn tác được)
lặp mãi:
    in menu; đọc lựa chọn
    thử:
        "1": in tin nhắn
        "2": đọc từ -> type_word(draft, từ)   (ghi ("gõ", từ) vào undo_stack, xóa sạch redo_stack)
        "3": delete_word(draft)               (ghi ("xóa", từ) vào undo_stack, xóa sạch redo_stack)
        "4": undo(draft):
                 thao tác = undo_stack.pop()
                 nếu là "gõ": words.pop()   nếu là "xóa": words.append(từ)
                 redo_stack.push(thao tác)
        "5": redo(draft):
                 thao tác = redo_stack.pop()
                 nếu là "gõ": words.append(từ)   nếu là "xóa": words.pop()
                 undo_stack.push(thao tác)
        "6": in lời tạm biệt, thoát vòng lặp
        khác: in "Lựa chọn không hợp lệ, ..."
    bắt ValueError: in "Lỗi: <thông báo>" rồi quay lại menu (chương trình không dừng)
```

## 3. Hai ngăn xếp sau từng thao tác

Ký hiệu: `gõ X` là ("gõ", "X"), `xóa X` là ("xóa", "X"). Ngăn xếp viết từ đáy đến đỉnh.

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Bắt đầu | Chào anh Hùng | gõ Chào, gõ anh, gõ Hùng | (rỗng) |
| 1. Xem tin nhắn | Chào anh Hùng | gõ Chào, gõ anh, gõ Hùng | (rỗng) |
| 3. Xóa từ cuối | Chào anh | gõ Chào, gõ anh, gõ Hùng, xóa Hùng | (rỗng) |
| 2. Gõ "Lan" | Chào anh Lan | gõ Chào, gõ anh, gõ Hùng, xóa Hùng, gõ Lan | (rỗng) |
| 4. Hoàn tác | Chào anh | gõ Chào, gõ anh, gõ Hùng, xóa Hùng | gõ Lan |
| 4. Hoàn tác (bẫy 1) | Chào anh Hùng | gõ Chào, gõ anh, gõ Hùng | gõ Lan, xóa Hùng |
| 5. Làm lại | Chào anh | gõ Chào, gõ anh, gõ Hùng, xóa Hùng | gõ Lan |
| 2. Gõ "ơi" (bẫy 2) | Chào anh ơi | gõ Chào, gõ anh, gõ Hùng, xóa Hùng, gõ ơi | (rỗng, bị xóa sạch) |
| 5. Làm lại | Chào anh ơi | không đổi | (rỗng) -> `Lỗi: Không có thao tác để làm lại` |
| 2. Gõ "hai từ" | Chào anh ơi | không đổi | không đổi -> `Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự` |
| 4. Hoàn tác | Chào anh | gõ Chào, gõ anh, gõ Hùng, xóa Hùng | gõ ơi |
| 4. Hoàn tác | Chào anh Hùng | gõ Chào, gõ anh, gõ Hùng | gõ ơi, xóa Hùng |
| 4. Hoàn tác | Chào anh | gõ Chào, gõ anh | gõ ơi, xóa Hùng, gõ Hùng |
| 4. Hoàn tác | Chào | gõ Chào | gõ ơi, xóa Hùng, gõ Hùng, gõ anh |
| 4. Hoàn tác (bẫy 3) | (trống) | (rỗng) | gõ ơi, xóa Hùng, gõ Hùng, gõ anh, gõ Chào |
| 4. Hoàn tác | (trống) | (rỗng) | không đổi -> `Lỗi: Không có thao tác để hoàn tác` |
| 5. Làm lại | Chào | gõ Chào | gõ ơi, xóa Hùng, gõ Hùng, gõ anh |
| Nhập "x" | Chào | không đổi | không đổi -> `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |
| 6. Thoát | Chào | không đổi | không đổi -> `Đã lưu bản nháp. Tạm biệt!` |

## 4. Đỉnh ở cuối hay ở đầu list

Nên đặt đỉnh ở **cuối** list.

| Cách đặt đỉnh | `push` | `pop` |
|---|---|---|
| Đỉnh ở cuối: `append(x)` / `pop()` | O(1) (khấu hao) | O(1) |
| Đỉnh ở đầu: `insert(0, x)` / `pop(0)` | O(n) | O(n) |

Lý do: list của Python là mảng liên tiếp trong bộ nhớ. Thêm hoặc lấy ở cuối không phải dời phần tử nào, còn thêm hoặc lấy ở đầu bắt buộc dời toàn bộ n phần tử còn lại sang phải hoặc sang trái. Với bản nháp có hàng nghìn thao tác, mỗi lần gõ, xóa, hoàn tác, làm lại ở cách đặt đỉnh ở đầu đều tốn O(n), còn đặt đỉnh ở cuối luôn gần như tức thì. `push` đôi khi O(n) khi list phải cấp phát lại bộ nhớ, nhưng trung bình trên nhiều lần thêm vẫn là O(1) khấu hao.
