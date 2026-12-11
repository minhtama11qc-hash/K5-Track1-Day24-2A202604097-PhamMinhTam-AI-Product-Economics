# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phần A · ba báo cáo | Claude Code (Opus 5.5) đọc 11 giao dịch, đề xuất số cho báo cáo kết quả, bảng cân đối, lưu chuyển tiền và nháp câu 1–4 | Giao việc cho AI, đọc lại từng giao dịch và câu trả lời | Ô tự kiểm cột G dòng 23–72 đều "Đạt"; F31 = −174, tiền cuối kỳ 921 khớp bảng cân đối |
| Chọn sản phẩm | Ban đầu AI làm theo Đề bài 1 · SổSạch | Đổi sang sản phẩm của nhóm: trợ lý đặt lịch khám dùng nội bộ bệnh viện; chọn "1 việc", cách tính tiền theo tháng không giới hạn | Làm lại sheet 0–3, 6, 7, slide theo sản phẩm của nhóm |
| NV1–NV3 · giả định | AI đề xuất giả định (token, tỷ lệ điều dưỡng xác nhận, phí 5 triệu/khoa, đội 2 người…) kèm lý do và cách đo | Duyệt để AI dùng các giả định đó | Mọi ô ghi "Giả định: … vì … · sẽ đo bằng …", không gắn nhãn tự đo; cần thay số token bằng số thật từ demo của nhóm |
| NV4–NV5 · quyết định và slide | AI đọc kết quả sheet 4–6, nháp 5 câu quyết định (Dừng) và 3 slide | Đọc lại kết luận Dừng | Chạy `kiem_nop_bai.py`; số trên Slide 2 khớp file; giữ NPV âm, không sửa giả định cho đẹp |
