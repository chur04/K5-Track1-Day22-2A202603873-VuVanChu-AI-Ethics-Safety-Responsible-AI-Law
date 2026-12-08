# 4 · Case study 2 — Thuật toán phân bổ chăm sóc dùng chi phí làm đại diện nhu cầu

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | **Optum · Impact Pro**, thuật toán dự đoán chi phí trong một công cụ phân tích chăm sóc sức khỏe; một bệnh viện học thuật tại Mỹ dùng điểm để lựa chọn người vào chương trình quản lý chăm sóc. Nghiên cứu gốc không nêu tên thương mại; NYU Langone Health xác định nhà cung cấp và sản phẩm [2]. |
| 2. Thời gian, địa điểm / bối cảnh | Dữ liệu bệnh nhân chăm sóc ban đầu giai đoạn **2013–2015** tại một bệnh viện học thuật lớn ở Mỹ; nghiên cứu công bố năm 2019. Điểm rủi ro được dùng để hướng nguồn lực hỗ trợ bệnh nhân có nhu cầu chăm sóc phức tạp. [1] |
| 3. AI được dùng để làm gì | Dự đoán chi phí chăm sóc trong tương lai; điểm này được dùng làm đại diện cho nhu cầu sức khỏe để xác định bệnh nhân cần hỗ trợ bổ sung. [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Ở cùng điểm rủi ro, bệnh nhân da đen trong mẫu có tình trạng bệnh nặng hơn bệnh nhân da trắng. Nhóm tác giả tìm thấy thiên lệch khi dùng chi phí làm đại diện cho nhu cầu sức khỏe; mức chi tiêu khác nhau không đơn thuần phản ánh cùng mức nhu cầu. [1] |
| 5. Số liệu có nguồn | Mẫu chính gồm **6.079 bệnh nhân da đen và 43.539 bệnh nhân da trắng** tại một bệnh viện [1]. Tại ngưỡng **phân vị 97**, bệnh nhân da đen chiếm **17,7%** nhóm được tự động xác định; trong mô phỏng loại bỏ chênh lệch, tỷ lệ này là **46,5%**. Đây là tỷ trọng trong nhóm được chọn của mẫu nghiên cứu và con số thứ hai là mô phỏng, không phải kết quả triển khai thực tế. [1] |
| 6. Nguồn | [1] Ziad Obermeyer, Brian Powers, Christine Vogeli, Sendhil Mullainathan, “Dissecting racial bias in an algorithm used to manage the health of populations”, *Science*, 25/10/2019, https://www.ftc.gov/system/files/documents/public_events/1548288/privacycon-2020-ziad_obermeyer.pdf ; DOI https://doi.org/10.1126/science.aax2342 <br> [2] “Algorithmic Responsibility in Clinical Care”, NYU Langone Health, không ghi ngày đăng, truy cập 08/12/2026, https://med.nyu.edu/departments-institutes/population-health/divisions-sections-centers/medical-ethics/education/high-school-bioethics-project/learning-scenarios/algorithmic-responsibility-clinical-care |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** nghiên cứu quan sát chênh lệch trong mẫu và mô phỏng tỷ trọng sau khi khắc phục chênh lệch [1]; nguồn [2] nêu tên sản phẩm, còn bài gốc không nêu. **Nhận định của tôi:** việc chọn chi phí làm mục tiêu đại diện cho nhu cầu có thể khiến nhóm ít tiếp cận chăm sóc tiếp tục bị đánh giá thấp; cần kiểm tra công bằng trước và sau triển khai. **Chưa có bằng chứng:** 46,5% không phải tỷ lệ ghi nhận sau sửa hệ thống; nghiên cứu không chứng minh số bệnh nhân tử vong hoặc diễn biến bệnh do riêng thuật toán gây ra. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Hệ thống dùng điểm dự đoán chi phí để tự động xác định người vượt ngưỡng ưu tiên vào chương trình hỗ trợ chăm sóc. |
| 2. Stakeholder bị ảnh hưởng | Bệnh nhân da đen và các bệnh nhân khác trong nhóm được xét; người thân/người chăm sóc; đội chăm sóc và hệ thống y tế. |
| 3. Failure mode | **Thiên lệch (bias / fairness):** ở cùng điểm rủi ro, bệnh nhân da đen trong mẫu có gánh nặng bệnh lớn hơn bệnh nhân da trắng, dẫn đến phân bổ ưu tiên không tương ứng với nhu cầu [1]. |
| 4. Layer bắt đầu lỗi | **Model / mục tiêu dự đoán:** [1] xác định nguyên nhân gắn với việc dự đoán chi phí làm biến đại diện cho nhu cầu sức khỏe. Việc ánh xạ sang lớp Model trong system map là phân tích của tôi; đây còn là lựa chọn mục tiêu và dữ liệu ở cấp thiết kế, không chứng minh lỗi từ kiến trúc mô hình. |
| 5. Harm xảy ra là gì? | **Bệnh nhân da đen:** bị bất lợi trong việc được xác định để hỗ trợ so với nhu cầu bệnh quan sát được; bệnh nặng lên là nguy cơ, chưa được xác nhận do thuật toán. **Bệnh nhân khác:** việc phân bổ có thể không phản ánh đúng nhu cầu cá nhân. **Gia đình:** nguy cơ tăng gánh nặng chăm sóc. **Nhân viên/cơ sở:** nguy cơ phân bổ nguồn lực không công bằng và mất tin cậy [1]. |
| 6. Harm lens | Opportunity loss (mất cơ hội được ưu tiên chăm sóc) · fairness / dignity loss (bất công giữa các nhóm). |
| 7. Severity | **Cao về cơ hội chăm sóc:** [1] mô tả điểm được dùng để lựa chọn hỗ trợ cho người có bệnh mạn tính phức tạp và cho thấy nhóm bị bất lợi có tình trạng sức khỏe nặng hơn; chưa xác định được mức thương tích thực tế do thuật toán. |
| 8. Scale | Mẫu chính tại một bệnh viện gồm **6.079 bệnh nhân da đen và 43.539 bệnh nhân da trắng** [1]. Ở ngưỡng phân vị 97, tỷ trọng bệnh nhân da đen là **17,7%** nhóm tự động được chọn; mô phỏng là **46,5%** [1]. Các số này mô tả phạm vi và phân bố của mẫu, không phải tổng số người thực sự bị thiệt hại. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá. Hai tỷ lệ ở [1] là tỷ trọng trong nhóm được chọn theo ngưỡng, không phải xác suất một bệnh nhân bị từ chối hay chịu tổn hại. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá. [1] không cung cấp tần suất sự kiện bị từ chối hoặc tổn hại theo đơn vị thời gian. |
| 11. Vì sao? | [1] cho thấy bất bình đẳng trong việc ưu tiên và mô phỏng ở một ngưỡng, hỗ trợ đánh giá mức nghiêm trọng và phạm vi mẫu. Không có số bệnh nhân thực sự bị hại hay mẫu số và thời gian phù hợp để tính xác suất/tần suất tổn hại cá nhân. |
