# 6 · Bảng tổng hợp ngắn của cả bàn

Tổng hợp từ bài của Chu và nội dung Huy đã chia sẻ; phần B là **đề xuất của Chu để hai người rà soát và chốt**, không khẳng định đã được cả bàn thống nhất. Phạm vi hiện biết gồm hai ngành; bổ sung nếu bàn còn thành viên khác.

- Bàn số: 1
- Thành viên và ngành: Vũ Văn Chủ — Y tế / health assistant; Đào Quang Huy — Mobility / autonomous driving.

## A · Tổng hợp theo ngành

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế / health assistant (Vũ Văn Chủ) | Cao: việc phát hiện bệnh và phân bổ hỗ trợ ảnh hưởng sức khỏe, tính mạng và cơ hội chăm sóc. | Nguy cơ tổn hại sức khỏe và mất cơ hội chăm sóc; thiên lệch trong phân bổ ở case Obermeyer. Không có bằng chứng rằng các ca bỏ sót của Epic bị thương do AI. | Epic: Model là **giả thuyết**, chưa xác định nguyên nhân gốc; Obermeyer: mục tiêu dự đoán chi phí và dữ liệu, ánh xạ vào Model là phân tích của Chu. | Bác sĩ/điều dưỡng đánh giá trước quyết định, được bỏ qua AI; kiểm định tại cơ sở và theo nhóm bệnh nhân trước và sau triển khai; theo dõi và có quyền dừng hệ thống. |
| Mobility / autonomous driving (Đào Quang Huy) | Cao: hệ thống tham gia lái và phanh trong thời gian thực, hậu quả có thể không đảo ngược; người đi đường không chủ động chọn tham gia. | Injury: tử vong hoặc thương tích; rủi ro khoảng trống trách nhiệm, theo phần Huy cung cấp. | Safety system và giám sát người lái: có căn cứ trong Uber và Tesla; Model ở Uber theo phần Huy; Safety system ở Cruise là **giả thuyết**. | Kiểm định độc lập trước triển khai; theo dõi người giám sát và khả năng can thiệp; hỗ trợ vận hành từ xa phù hợp khả năng hệ thống; điều tra, báo cáo sự cố đầy đủ. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high-stakes hơn? | **Đề xuất:** cả hai đều cao; trong case có sẵn, Mobility có hậu quả tử vong đã được ghi nhận, còn hai nghiên cứu y tế của Chu cho thấy nguy cơ nghiêm trọng và bất công, chưa chứng minh tổn hại cơ thể do AI. Không đủ dữ liệu so xác suất và mức độ giữa hai ngành để xếp hạng chắc chắn. | Uber Tempe 2018 (Huy — Mobility); Epic Sepsis Model (Chu — Y tế). |
| Harm nào hay lặp lại? | **Đề xuất:** nguy cơ tổn hại sức khỏe/cơ thể xuất hiện ở cả hai ngành; ca tử vong trong Mobility đã xảy ra, còn injury do Epic là nguy cơ. Mất cơ hội chăm sóc được thấy trong nghiên cứu phân bổ y tế; chưa có đủ bằng chứng kết luận tần suất toàn ngành. | Uber Tempe 2018 (Huy — Mobility); Epic Sepsis Model và Obermeyer (Chu — Y tế). |
| Layer nào hay bắt đầu lỗi? | **Đề xuất:** không đủ case để kết luận layer phổ biến nhất. Uber có bằng chứng về thiếu an toàn và giám sát; Epic chưa xác định lớp khởi phát; Obermeyer chỉ rõ lựa chọn chi phí làm mục tiêu đại diện. Tách chứng cứ khỏi giả thuyết. | Uber Tempe 2018 (Huy — Mobility); Epic Sepsis Model và Obermeyer (Chu — Y tế). |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | **Đề xuất:** cả hai cần guardrail chặt; y tế cần kiểm định lâm sàng và quyền bỏ qua điểm AI, Mobility cần giám sát, dự phòng và thiết kế can thiệp khả thi theo thời gian thực. Chưa đủ dữ liệu để khẳng định một ngành luôn cần chặt hơn. | Uber Tempe 2018 (Huy — Mobility); Epic Sepsis Model (Chu — Y tế). |

Đối chiếu phần Mobility: NTSB, [Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian](https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1903.pdf), 19/11/2019; NHTSA, [Engineering Analysis EA22002](https://static.nhtsa.gov/odi/inv/2022/INCLA-EA22002-14498.pdf), đóng điều tra 25/04/2024. NHTSA rà soát 956 báo cáo va chạm, không nên diễn đạt rằng tất cả đều được xác nhận có Autopilot hoạt động.
