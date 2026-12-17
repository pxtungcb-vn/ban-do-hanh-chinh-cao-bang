# Bản đồ hành chính số tỉnh Cao Bằng — Hướng dẫn triển khai

Ứng dụng gồm 2 trang, dùng chung 1 cơ sở dữ liệu Firebase (Firestore + Authentication),
theo đúng mô hình đã dùng cho "Lịch công tác online":

- `index.html` — **Trang hiển thị** (công khai): bản đồ toàn màn hình, 56 chấm đỏ ứng với
  56 xã/phường. Bấm vào 1 chấm để xem Diện tích, Dân số, Mật độ dân số, Mã hành chính,
  Hình thành từ và 4 vị trí lãnh đạo kèm số điện thoại (bấm gọi trực tiếp trên điện thoại).
- `admin.html` — **Trang nhập liệu** (đăng nhập bằng Google): chỉnh sửa thông tin từng xã,
  kéo chấm đỏ trên bản đồ nhỏ để sửa vị trí, và (chỉ tài khoản quản trị) quản lý người
  dùng + phân quyền theo từng xã/phường.

## 1. Tạo Firebase project

1. Vào https://console.firebase.google.com, đăng nhập bằng **phamxuantung.myown@gmail.com**.
2. "Add project" → đặt tên, ví dụ `ban-do-hanh-chinh-cao-bang`.
3. Vào **Build → Firestore Database** → "Create database" → chọn chế độ **Production**,
   vùng gần nhất (ví dụ `asia-southeast1`).
4. Vào **Build → Authentication → Sign-in method** → bật **Google**.
5. Vào **Project settings → General → Your apps** → bấm biểu tượng Web `</>` → đặt tên app
   → Firebase sẽ cho một đoạn cấu hình `firebaseConfig = {...}`.
6. Mở file `firebase-config.js` trong bộ mã nguồn, thay các giá trị `REPLACE_ME` bằng
   đúng giá trị Firebase vừa cấp.

## 2. Thiết lập quy tắc bảo mật (Firestore Rules)

Vào **Firestore Database → Rules**, dán nội dung file `firestore.rules` rồi **Publish**.
Quy tắc này đảm bảo:
- Ai cũng xem được dữ liệu (trang hiển thị công khai).
- Chỉ **quản trị viên** hoặc **người được phân công đúng xã đó** mới sửa được xã đó.
- Chỉ quản trị viên được thêm/xoá người dùng.

## 3. Tạo tài khoản quản trị đầu tiên

Vì chưa có ai trong `bdhc_phan_quyen`, cần tạo thủ công 1 bản ghi admin đầu tiên:

1. Vào **Firestore Database → Data → Start collection** → đặt tên collection: `bdhc_phan_quyen`.
2. Document ID: nhập đúng email Google sẽ dùng để đăng nhập (viết thường), ví dụ
   `phamxuantung.myown@gmail.com`.
3. Thêm các trường:
   - `vai_tro` (string) = `admin`
   - `ten` (string) = tên hiển thị, ví dụ `Phạm Xuân Tùng`
   - `xa_id` (string) = để trống hoặc không thêm trường này

Sau đó đăng nhập `admin.html` bằng đúng tài khoản này sẽ có toàn quyền, kể cả nhập dữ liệu
mẫu ban đầu và cấp quyền cho các xã/phường khác.

## 4. Nhập dữ liệu mẫu ban đầu

Sau khi đăng nhập admin.html lần đầu:
- Vào mục **"Nhập dữ liệu mẫu ban đầu"** ở thanh bên → bấm **"Nhập / ghi đè dữ liệu mẫu"**.
- Thao tác này ghi đủ 56 bản ghi vào collection `bdhc_don_vi` (dữ liệu đã có sẵn trong code,
  file `seed-data.js`), lấy từ:
  - Diện tích, dân số, danh sách đơn vị cũ hợp thành: Nghị quyết số 22/NQ-HĐND ngày
    28/4/2025 của HĐND tỉnh Cao Bằng.
  - Mã hành chính: Phụ lục II, Quyết định số 19/2025/QĐ-TTg ngày 30/6/2025.
  - Danh sách lãnh đạo: file "ThongTin_LanhDaoDayDu.xlsx" anh cung cấp.

**Lưu ý quan trọng về toạ độ:** tài liệu anh cung cấp không có toạ độ GPS của từng xã, nên
hệ thống đã tự tra cứu tọa độ ước lượng (ưu tiên lấy theo trụ sở UBND/thị trấn cũ nay là
trung tâm xã mới). Khoảng 15/56 đơn vị có toạ độ xác nhận đáng tin cậy (qua Wikipedia),
còn lại là ước lượng theo vị trí tương đối trong huyện cũ — **có thể lệch vài km**.
Trước khi dùng chính thức, nên vào từng xã trong `admin.html`, kéo chấm đỏ trên bản đồ nhỏ
về đúng vị trí trụ sở UBND xã/phường thực tế.

## 5. Phân quyền cho từng xã/phường

Trong `admin.html`, mục **"Quản lý người dùng"** (chỉ admin thấy), nhập:
- Email Google của người được giao phụ trách xã đó
- Họ tên hiển thị
- Vai trò: **Biên tập** (chỉ sửa được 1 xã) hoặc **Quản trị viên** (toàn quyền)
- Nếu là Biên tập: chọn đúng xã/phường được phân công

Người này đăng nhập `admin.html` bằng tài khoản Google đó sẽ chỉ thấy và sửa được đúng xã
của mình.

## 6. Đưa lên GitHub Pages

```
git init
git add .
git commit -m "Khởi tạo Bản đồ hành chính số Cao Bằng"
git remote add origin https://github.com/pxtungcb-vn/ban-do-hanh-chinh-cao-bang.git
git push -u origin main
```

Vào **Settings → Pages** của repo trên GitHub, chọn nguồn là nhánh `main`, thư mục `/ (root)`.
Sau vài phút trang sẽ chạy tại:
`https://pxtungcb-vn.github.io/ban-do-hanh-chinh-cao-bang/`

## 7. Cấu trúc file

```
index.html            Trang hiển thị công khai (bản đồ)
admin.html             Trang nhập liệu + phân quyền
firebase-config.js      Cấu hình kết nối Firebase (cần điền sau khi tạo project)
seed-data.js            Dữ liệu gốc 56 xã/phường (dùng để nhập lần đầu + làm dữ liệu dự phòng)
firestore.rules         Quy tắc bảo mật Firestore
```
