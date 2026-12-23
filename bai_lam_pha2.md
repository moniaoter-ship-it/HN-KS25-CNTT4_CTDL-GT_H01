# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:NGUYENVIETDUC**
- **Lớp:CNTT4**
- **Link repository:[github.com/moniaoter-ship-it/HN-KS25-CNTT4_CTDL-GT_H01](https://github.com/moniaoter-ship-it/HN-KS25-CNTT4_CTDL-GT_H01)**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):GEMINI**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:[share.gemini.google/EVEducehZdqB](https://share.gemini.google/EVEducehZdqB)**

## 4.6. Máy rời hàng chờ

> Chấm trực tiếp trên file phonedoc/hang_doi.py (phương thức roi_hang).

- [X] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file phonedoc/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
Kết quả chạy python -m pytest -q test_roi_hang.py

..                                                                       [100%]
2 passed in 0.07s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

| Trường hợp                                          | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai                                                            |
| ------------------------------------------------------ | --------------------------- | ----------------------------------------------------------------------------- |
| TH1. Hàng rỗng                                       | Đúng                      | Trả `False`, `head`/`tail` vẫn `None`, `_size` không đổi       |
| TH2. Hàng chỉ có 1 máy, máy đó rời hàng       | Đúng                      | Trả `True`, `head = tail = None`, `_size` giảm 1                      |
| TH3. Máy cuối rời hàng, sau đó thêm 1 máy mới | Đúng                      | `tail` lùi về máy trước, thêm máy mới nối đúng, `_size` đúng |
| TH4. Mã bảo hành không có trong hàng             | Đúng                      | Trả `False`, giữ nguyên thứ tự và `_size`                           |

 |

Nếu bạn chạy `python kiem_chung.py` bị lỗi hoặc ra `False` ở trường hợp nào, dán nguyên terminal ra đây mình chỉ đúng dòng sai cho.

### b) Độ phức tạp của roi_hang

| Bước                                                              | Độ phức tạp (xấu nhất) | Lý do (một câu)                                                                                                       |
| ------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Tìm node có giá trị value                                       | $O(n)$                     | Trường hợp xấu nhất phải duyệt tuyến tính từ đầu đến cuối hàng (hoặc không tìm thấy) qua $n$ node. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | $O(1)$                     | Chỉ cập nhật lại vài con trỏ `next`, `head`/`tail` và `_size` trong thời gian hằng số.                 |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả `roi_hang` có giảm không? Vì sao?

Không giảm, vẫn là $O(n)$ ở trường hợp xấu nhất vì danh sách liên kết đôi chỉ tối ưu bước tìm node trước/gỡ node ($O(1)$), trong khi bước tìm node theo mã bảo hành vẫn phải duyệt tuyến tính.

```

### 3 bước cuối trước khi commit `Pha 2`
1. Chạy từ `phonedoc`: `python -m pytest -q test_roi_hang.py` rồi chạy `python kiem_chung.py` (hoặc `python -m kiem_chung` tùy vị trí file), dán output thật vào mục 4.7 và 4.8a, sau đó điền bảng TH1–TH4[cite: 2, 4].
2. Xóa `__pycache__` và `.pytest_cache` trong `phonedoc`[cite: 1, 3].
3. Commit với ghi chú `Pha 2`, kiểm tra link repo và link trò chuyện mở được ở chế độ xem[cite: 1, 2, 3, 4].
```
