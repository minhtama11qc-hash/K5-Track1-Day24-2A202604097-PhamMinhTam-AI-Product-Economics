# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất Dừng triển khai trợ lý đặt lịch khám cho toàn viện ở mức phí nội bộ 5 triệu/khoa/tháng không giới hạn, vì NPV 24 tháng âm 1.185,4 triệu ngay ở kịch bản cơ sở.

- Từng khoa có lãi (biên gộp 71,6%, LTV ÷ CAC 11,9), nhưng một bệnh viện chỉ có ~25 khoa, không đủ bù chi phí cố định 60 triệu/tháng.
- Sheet 6 (hiệu quả nội bộ): giờ lễ tân tiết kiệm được chỉ đáng 22,16 triệu/tháng, thấp hơn chi phí vận hành 30 triệu → không hoàn vốn.
- Chỉ giữ 1 khoa chạy 2 tháng, chi phí dưới 20 triệu/tháng, để đo giờ tiết kiệm thật.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.212 đồng / lượt đặt lịch | Sheet 1, B24 |
| Biên lợi nhuận gộp | 71,6% | Sheet 4, C7 |
| LTV ÷ CAC | 11,9 | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 3,2 | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 4,2 | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 9,8 | Sheet 4, D12 |
| NPV 24 tháng | -1.185,4 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -1.644,4 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 18 | Sheet 5, D47 |

Chi phí mỗi việc: gọi AI 412 đ, điều dưỡng xác nhận 400 đ, tin nhắn và hạ tầng 400 đ. LTV tính trên lợi nhuận gộp 3,58 triệu/khoa/tháng, không tính trên doanh thu 5 triệu.

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất: chi phí cố định tăng.** Tăng 20% làm NPV giảm thêm 247,5 triệu và hết tiền tháng 21. Dễ xảy ra vì tích hợp HIS và cập nhật lịch bác sĩ hay phát sinh.
- **Luật xử lý:** NẾU lợi ích ròng đo được dưới 0 đồng/tháng (dưới 6 giờ tiết kiệm/người/tuần) TRONG 2 tháng chạy ở 1 khoa với ít nhất 1.000 lượt đặt lịch, THÌ tắt trợ lý và trả 2 kỹ sư về dự án khác; KHÔNG THÌ không xin thêm ngân sách để mở rộng sang khoa khác.
- **Mức để hoà vốn:** doanh thu bình quân 10,58 triệu/khoa; khách mới tháng đầu 3,6 khoa. Nghĩa là chỉ đáng làm nếu bán cho nhiều bệnh viện, không chỉ dùng nội bộ một bệnh viện.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
