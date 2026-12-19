# Python Bingo Lottery (CLI)

Chương trình mô phỏng trò chơi Bingo / xổ số 3 số (0–9) chạy trên terminal với hệ thống quản lý số dư và tiền cược.

## Thành viên nhóm
| Ngô Đình Văn  | Phân công và viết code |
| Trần Tiến Đạt  | [VD: Logic game, kiểm thử] |
| Đinh Hoàng Phong  | [VD: Báo cáo, slide, đóng gói repo] |

## Chức năng hiện có
- **1. Bingo 1 số:** Chọn 1 số từ `0–9`; nếu xuất hiện `>= 1` lần trong 3 số quay được thì nhận `cuoc * 2` (cập nhật `so_du - cuoc + nhan`).
- **2. Hai số trùng:** Chọn 1 số từ `0–9`; nếu xuất hiện đúng `2` lần trong 3 số quay được thì nhận `cuoc * 3` (cập nhật `so_du - cuoc + nhan`).
- **3. Tài / Xỉu / Hòa:** Quay 3 số, tính tổng (`<= 8`: Xỉu, `9–18`: Hòa, `19–27`: Tài); đoán đúng thưởng thêm `50%` tiền cược, sai trừ tiền cược.
- **4. Số dư:** Xem số dư hiện tại.
- **5. Thoát:** Kết thúc chương trình và in số dư cuối.

## Yêu cầu môi trường
- **Python:** 3.10+ (khuyến nghị 3.11 / 3.12)
- **Thư viện ngoài:** Không có (chỉ dùng `random`)

## Cài đặt và chạy

```bash
git clone <link-repo-cua-nhom>
cd <ten-thu-muc-repo>

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
python main.py
```

## Ví dụ luồng chạy
1. Nhập số tiền ban đầu `> 0` (ví dụ `100`).
2. Chọn `1`, `2`, hoặc `3` rồi nhập tiền cược hợp lệ (`0 < cuoc <= so_du`).
3. Xem mảng 3 số kết quả, thông báo thắng/thua và số dư mới; chọn `5` để thoát.
