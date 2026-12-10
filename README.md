# SmartHomework · Học qua gõ câu

Trang luyện gõ câu tiếng Anh theo lộ trình CEFR A1 → C2, mỗi câu kèm công thức, giải thích ngữ pháp, lưu ý khi viết và nguồn tham khảo.

| Cấp | Chương | Bài chính | Bài nhỏ | Câu |
|---|---|---|---|---|
| A1 | 14 | 32 | 127 | 2.500 |
| A2 | 19 | 54 | 155 | 3.106 |
| B1 | 13 | 59 | 177 | 3.380 |
| B2 | 13 | 27 | 58 | 1.106 |
| C1 | 9 | 18 | 37 | 684 |
| C2 | 5 | 10 | 20 | 366 |
| **Tổng** | **73** | **200** | **574** | **11.142** |

Ngoài lộ trình còn có 27 chuyên đề ngữ pháp (5 chương, theo sách *Giải thích ngữ pháp tiếng Anh*), dùng chung mã bài và tiến độ với lộ trình.

## Tính năng
- 3 chế độ: **Nhìn & gõ**, **Nghe & gõ** (đọc bằng giọng trình duyệt), **Dịch sang Anh**
- Chấm từng từ khi gõ, không phân biệt hoa thường và dấu câu
- Giải thích ngữ pháp mở sau khi gõ xong mỗi câu
- Gợi ý từng từ (`Tab`), danh sách **Câu hay sai** để ôn lại
- **Shadowing**: nghe giọng mẫu (chữ chạy theo từng từ), ghi âm tối đa 30 giây, nghe lại giọng mình,
  chấm điểm phát âm từng từ bằng nhận dạng giọng nói (Chrome / Edge), tự động phát cả bài, lặp câu, tốc độ 0,8x–1,2x
- **Đường về đích** (mini game pixel dưới ô gõ): mỗi câu đúng nhân vật đi thêm 1 chặng, đúng ngay lần đầu được +1 xu, về đích có pháo giấy
- Bấm vào bài nhỏ để chọn cách học: **Gõ câu** hoặc **Shadowing**
- Tiến độ lưu trên trình duyệt (localStorage)

## Cấu trúc
- `index.html` (~90 KB): giao diện + mục lục tất cả bài (nhúng sẵn), mở trang gần như tức thì.
- `data/A1.json.gz` … `data/C2.json.gz`: câu và giải thích của từng cấp, chỉ tải khi học viên vào cấp đó.

Trang tĩnh, không cần backend. Phải mở qua web (GitHub Pages / máy chủ), không mở trực tiếp file trên máy.
Muốn cập nhật dữ liệu: đọc lại các file Word nguồn, dựng lại `index.html` + `data/` rồi push.
