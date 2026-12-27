# Cấu hình của MeoMeo Desktop

Tệp [config.json](config.json) là cấu hình gốc mới nhất của app. App tải tệp này từ GitHub Pages:

    https://nvc1406.github.io/meomeo-config/config.json

Phần người dùng tự chỉnh trong app luôn được ưu tiên hơn tệp này.

## Ra bản mới

1. Sửa `config.json`.
2. Tăng `version`, ví dụ từ `1.1.0` lên `1.1.1`. App chỉ nhận bản có số lớn hơn bản đang dùng.
3. Ghi `notes` thật ngắn. App hiện dòng này trước khi người dùng cập nhật.
4. Commit lên nhánh `main`. Trang web đổi theo sau khoảng một đến mười phút.

Tệp này chỉ cần chứa những mục muốn thay đổi so với bản đi kèm app. Để `null` để bỏ một mục. Giữ `schema` là 1. App từ chối cả tệp nếu có mục sai, và tiếp tục dùng bản cũ.

## Thêm một nhân vật

Thêm loài vào `species`, rồi thêm ít nhất một mẫu vào `coats` có `species` là tên loài đó. Mẫu mới hiện trong **Studio → Ngoại hình**. Để đổi đàn gốc, ghi tên mẫu vào `cats` → `look`.

| Mục trong species | Ý nghĩa |
|---|---|
| label, cry | tên loài, chữ hiện khi kêu |
| voice | `true` dùng tiếng mèo, `false` thì im |
| head | bán kính đầu: ngang, cao, sâu |
| legs | độ dày của chân |
| ears | `kind`: point, flop, long, round, none. `x`, `y` là vị trí, `width`, `length` là kích thước |
| snout | mõm: `size` 0 là không có, `forward`, `down`, `color` |
| eyes, nose | khoảng cách và cỡ mắt, cỡ mũi (0 là không có) |
| tail | `kind`: line, puff, none, cùng `width`, `length` |
| upright | `true` để đứng hai chân |
| dress | màu áo quần: body, arms, hands, legs, feet |
| parts | bộ phận thêm: `on` (head, chest, hips), `shape` (ball, line, cone), `at`, `to`, `size`, `color`, `mirror` |

Màu là `#RRGGBB` hoặc một trong các tên `fur`, `accent`, `eye`, `nose` để lấy theo mẫu ngoại hình. Chó, thỏ và người trong tệp là ví dụ để chép lại.

Mọi loài dùng chung bộ xương và động tác có sẵn trong app. Bộ xương hoặc dáng đi khác hẳn cần bản app mới.

Repo này công khai, nên đừng đưa vào đây dữ liệu riêng tư hoặc dữ liệu của người khác khi chưa được phép.
