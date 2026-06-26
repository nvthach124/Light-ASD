# Hướng Dẫn Đánh Giá (Evaluation) Trên Video Tuỳ Chỉnh

Tài liệu này hướng dẫn bạn cách gán nhãn và chạy đánh giá mô hình Active Speaker Detection (ASD) trên các video của riêng bạn, thay vì phụ thuộc vào tập dữ liệu Columbia mặc định.

## Bước 1: Chuẩn bị Video
- Bạn có thể đặt video của mình (ví dụ `my_video.mp4`) vào thư mục dự án (hoặc bất kỳ thư mục nào).
- Đảm bảo bạn đã cài đặt đủ các thư viện và môi trường như hướng dẫn ở `README.md` gốc.

## Bước 2: Tự động Sinh Mẫu Gán Nhãn (Generate Label Templates)
Thay vì bạn phải tự dò tìm tọa độ khuôn mặt, hệ thống đã được cập nhật thêm cờ `--generateTemplate`. Khi chạy lệnh này, mô hình sẽ tự động bắt khuôn mặt, tracking và tạo ra các file template chuẩn xác.

Chạy lệnh sau:
```bash
python Columbia_test.py --videoName my_video --videoFolder . --generateTemplate
```
*(Thay `my_video` bằng tên video của bạn, không bao gồm đuôi `.mp4`)*

**Kết quả:**
- Thư mục `my_video/label_templates/` sẽ được tạo ra.
- Trong đó có các file `.txt` (ví dụ `track_0000.txt`, `track_0001.txt`...).
- Mỗi file tương ứng với một đoạn khuôn mặt được tracking liên tục. Hệ thống cũng sinh ra các video cận mặt tương ứng lưu trong thư mục `my_video/pycrop/` (ví dụ video `00000.avi` ứng với `track_0000.txt`).

## Bước 3: Gán Nhãn (Labeling)
1. Mở video `pycrop/00000.avi` để xem đó là ai.
2. Mở file `track_0000.txt` tương ứng. Bạn sẽ thấy 5 cột: `Frame`, `X`, `Y`, `Size`, `Label`.
3. Cột cuối cùng (Label) hiện đang là `0`. Bạn xem video, nếu thấy nhân vật đang mấp máy môi, hãy đổi `0` thành `1` cho các frame tương ứng (1 giây = 25 frames).
   *Mẹo: Bạn nên dùng tính năng Column Selection trong VSCode (Alt+Shift+Chuột) hoặc dùng Excel để đổi hàng loạt dòng `0` thành `1` cho nhanh.*
4. Đổi tên file `track_0000.txt` thành tên nhân vật (ví dụ `Thach.txt`).
5. Lặp lại với các track khác. Nếu nhiều track thuộc về cùng 1 người, hãy copy toàn bộ nội dung của chúng và dán nối tiếp vào chung file `Thach.txt` đó.

## Bước 4: Chạy Đánh Giá (Evaluation)
Sau khi đã có thư mục nhãn hoàn chỉnh (ví dụ `my_video/label_templates/`), bạn chạy lệnh sau để tính toán điểm số (F1, Accuracy):

```bash
python Columbia_test.py --videoName my_video --videoFolder . --evalCustom --customLabelPath my_video/label_templates
```

**Tính năng Caching:** Quá trình `--evalCustom` sẽ tự động tải lại kết quả tracking cũ (`tracks.pckl`) để bỏ qua bước tìm khuôn mặt vốn mất rất nhiều thời gian. Mô hình sẽ chạy thẳng phần dự đoán nói (`scores.pckl`) và đối chiếu với nhãn bạn vừa làm để in ra kết quả!
