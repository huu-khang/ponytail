# Nhật kí AI: tư liệu thật từ phiên làm việc nâng cấp mô hình (Bảng chấm 1)

Đây là ghi chép sự việc đã xảy ra trong phiên làm việc với Claude (Anthropic). Nhóm hãy đọc, kiểm chứng bằng cách tự mở mô hình, rồi chép lại bằng lời của nhóm vào mục "Nhật kí AI" trong trang. Chỉ ghi những gì nhóm đã làm hoặc đã tự thấy.

## Lần 1: nâng cấp mô hình
- **Công cụ AI:** Claude (Anthropic), chạy trong Claude Code.
- **Câu lệnh thực tế (tóm tắt đúng ý):** nâng cấp tăng tiến mô hình dựa vào bộ khung ban đầu (đồ hoạ, tương tác, góc nhìn); dựa vào bảng chấm xem thông tin nào có rồi hay chưa có thì thêm, thông tin có rồi thì kiểm tra logic và so sánh với Bài 13 Sóng dừng (Kết nối tri thức); bước cuối đóng giả giáo viên Vật lí khó tính chấm dự án, bắt lỗi, sửa và kiểm tra logic.
- **Kết quả (bản v2):** 4 góc nhìn có chuyển động mượt và tự xoay; sóng tới + sóng phản xạ; thanh đo d trên thước; bảng số liệu; đường cộng hưởng; tính tay có đổi chiều; thí nghiệm L → 2L; thanh trình tự 4 bước; nhật kí và phân công.

## Lần 2: giáo viên khó tính (do AI đóng vai) chấm bản v2
- **Công cụ AI:** một tác nhân Claude độc lập, chỉ đọc mã và chạy thử, không được sửa file.
- **Điểm dự kiến:** khoảng 8,0 / 10.
- **Lỗi tìm được và đã tái hiện:**
  1. Dung sai ±4% quá rộng: trang báo "có sóng dừng" ở f = 20,35 Hz trong khi λ đo (1,97 m) lệch so với 2d (2,00 m).
  2. Có thể bật kí hiệu để lộ đáp án rồi mới "dự đoán"; bấm Kiểm tra nhiều lần làm điểm "đúng x/y" bị thổi phồng.
  3. Bước 1, 2, 3 trả lời được mà chưa cần đo trên mô hình; bước 3 làm được trước bước 2.
  4. Bài tính tay lấy số từ ô số đo nên chép được đáp án.
  5. Banner "làm chậm 16 lần" sai khi bật nút "Chậm" (thực tế ≈ 63 lần).
  6. Lời giải thích "không có nút" khi chưa cộng hưởng mâu thuẫn với hình (dây vẫn có điểm đứng yên nhưng biên độ rất nhỏ).
  7. Nhật kí AI điền sẵn "(mẫu)" làm giáo viên không phân biệt được minh chứng thật.

## Lần 3: kiểm thử QA (AI chạy trình duyệt tự động)
- **Lỗi tìm được và đã tái hiện:**
  1. Đổi f, L hoặc v sau khi đã hiện kí hiệu thì đáp án của cấu hình mới vẫn lộ.
  2. Mỗi khung hình tạo 2 buffer đồ hoạ mới, không giải phóng (rò rỉ bộ nhớ).
  3. Nút "Đặt lại" không thu nhỏ khung dây đã phóng to.
  4. Nhập "3.9" bị làm tròn thành 3 và báo đúng; "20abc" được nhận là 20.
  5. Dữ liệu `localStorage` hỏng làm trang không chạy.
  6. Khi n lớn (ví dụ 60 bó) hình bị răng cưa và thông báo lộ số bó.

## Yêu cầu sửa và kiểm tra lại
- **Yêu cầu sửa:** sửa toàn bộ lỗi ở Lần 2 và Lần 3.
- **Cách sửa chính:** dung sai ±2%; chỉ tính điểm dự đoán khi đáp án đang ẩn, đổi thông số thì ẩn lại; bắt đo d và λ trước bước 1, ép đúng thứ tự bước; bài tính tay dùng số riêng; bỏ nét đứt gây rò rỉ; chặn dữ liệu lưu hỏng.
- **Kiểm tra lại (đã chạy):** 30 kiểm thử tự động bằng Playwright (kịch bản dự đoán, đo, mở khoá, bảng số liệu, tính tay 800 đề ngẫu nhiên, L → 2L, đặt lại, `localStorage` hỏng, đếm buffer đồ hoạ theo khung hình). Có 1 mục "FAIL" là do kịch bản kiểm thử đặt kì vọng sai đúng ở biên (f = 20,2 Hz lệch đúng 2% so với f₁ = 10 Hz, bị làm tròn số thực), không phải lỗi của mô hình.

## Nhóm cần tự làm (AI không làm thay được)
- Tự thao tác lại một lỗi (ví dụ lỗi 2 của Lần 2) trên bản v1 và v2 để có minh chứng của chính nhóm.
- Điền tên thành viên và phần việc thật ở mục "Phân công".
- Đối chiếu công thức và định nghĩa với trang sách Bài 13 (AI chỉ xác nhận được qua kết quả tìm kiếm, chưa đọc được toàn bộ trang sách).
