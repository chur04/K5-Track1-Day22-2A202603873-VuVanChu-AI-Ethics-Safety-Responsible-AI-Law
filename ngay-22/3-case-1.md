# 3 · Case study 1 — Epic Sepsis Model tại Michigan Medicine

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Epic Systems · **Epic Sepsis Model (ESM)**, mô hình dự đoán nhiễm trùng huyết hỗ trợ cảnh báo lâm sàng; nhóm nghiên cứu đánh giá tại Michigan Medicine. [1] |
| 2. Thời gian, địa điểm / bối cảnh | Dữ liệu lượt nhập viện của người lớn tại Michigan Medicine, Ann Arbor, Mỹ, từ 06/12/2018 đến 20/10/2019; nghiên cứu hồi cứu công bố năm 2021. Những lượt đủ điều kiện nhận cảnh báo trong thời kỳ nghiên cứu bị loại khỏi đánh giá. [1] |
| 3. AI được dùng để làm gì | Tính điểm dự đoán nguy cơ nhiễm trùng huyết từ hồ sơ điện tử để hỗ trợ nhận biết sớm và cảnh báo; nghiên cứu đánh giá hiệu năng với ngưỡng điểm từ 6 trở lên. [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đánh giá độc lập cho thấy mô hình phân biệt kém và bỏ sót nhiều trường hợp nhiễm trùng huyết trong mẫu. Đây là kết quả nghiên cứu hồi cứu về dự đoán, không phải kết luận rằng các ca bỏ sót đã bị tổn hại do mô hình. [1] |
| 5. Số liệu có nguồn | Nghiên cứu gồm **27.697 bệnh nhân, 38.455 lượt nhập viện**; trong đó **2.552 lượt** đáp ứng định nghĩa nhiễm trùng huyết. Với ngưỡng điểm 6, mô hình không nhận diện **1.709/2.552 ca (67%)**; có điểm vượt ngưỡng ở **6.971/38.455 lượt (18%)**. Hiệu năng đo ở mức lượt nhập viện tại cơ sở nghiên cứu. [1] |
| 6. Nguồn | [1] Andrew Wong và cộng sự, “External Validation of a Widely Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients”, *JAMA Internal Medicine*, đăng trực tuyến 21/06/2021, https://doi.org/10.1001/jamainternmed.2021.2626 ; bản toàn văn tác giả: https://eotles.com/assets/papers/external_validation_of_a_widely_implemented_proprietary_sepsis_prediction_model_in_hospitalized_patients.pdf |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** nghiên cứu hồi cứu báo cáo tỷ lệ bỏ sót và vượt ngưỡng trong mẫu, theo ngưỡng được chọn [1]. **Nhận định của tôi:** nếu nhân viên dùng việc không có cảnh báo như căn cứ loại trừ bệnh, có nguy cơ chậm đánh giá; cần quy trình lâm sàng độc lập. **Chưa có bằng chứng:** nghiên cứu không chứng minh các ca trên tử vong hoặc chậm điều trị do ESM, không chứng minh nhân viên đã tin AI quá mức, và không xác lập tỷ lệ này ở mọi bệnh viện hay phiên bản khác. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Bệnh nhân đang có hoặc sắp có nhiễm trùng huyết nhưng điểm ESM không đạt ngưỡng cảnh báo, trước khi nhân viên y tế đánh giá và quyết định xử trí. |
| 2. Stakeholder bị ảnh hưởng | Bệnh nhân; gia đình/người chăm sóc không dùng công cụ; bác sĩ, điều dưỡng và cơ sở điều trị. |
| 3. Failure mode | **Dự đoán bỏ sót / âm tính giả:** nghiên cứu cho thấy hệ thống không nhận diện 1.709 ca trong tập nghiên cứu [1]. Chưa đủ chứng cứ quy thành over reliance hoặc escalation failure theo tám kiểu của slide, vì nghiên cứu không chứng minh nhân viên bỏ kiểm tra hay không chuyển bệnh nhân. |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu xác định nguyên nhân gốc. Giả thuyết: Model**, do hiệu năng dự đoán của ESM trong dữ liệu tại cơ sở được đánh giá thấp [1]; thiết kế, dữ liệu đầu vào, ngưỡng và quy trình sử dụng cũng có thể góp phần, nhưng nghiên cứu không chứng minh lớp nào khởi phát. |
| 5. Harm xảy ra là gì? | **Bệnh nhân:** mô hình bỏ sót ca trong mẫu đã được ghi nhận; chậm điều trị hoặc tổn hại cơ thể là nguy cơ, không phải hậu quả do AI được xác nhận. **Gia đình:** nguy cơ chịu gánh nặng nếu bệnh nặng hơn. **Nhân viên/cơ sở:** nguy cơ bỏ qua bệnh nhân hoặc tăng tải rà soát do cảnh báo; chưa có bằng chứng định lượng tổn hại của từng bên từ mô hình [1]. |
| 6. Harm lens | Injury (nguy cơ tổn hại sức khỏe) · opportunity loss (nguy cơ mất cơ hội được phát hiện kịp thời). |
| 7. Severity | **Cao về hậu quả tiềm năng:** nghiên cứu xem nhiễm trùng huyết là tình trạng đe dọa tính mạng và cần nhận diện, điều trị kịp thời [1]; nguồn không xác định mức tổn hại thực tế do lỗi ESM. |
| 8. Scale | Trong **một cơ sở**, 1.709 ca nhiễm trùng huyết trong mẫu không được mô hình nhận diện ở ngưỡng nghiên cứu [1]; đây là số ca bỏ sót, không phải số người đã bị hại. |
| 9. Probability | Trong mẫu nghiên cứu và ngưỡng từ 6, tỷ lệ không được nhận diện trong nhóm có nhiễm trùng huyết là **67% (1.709/2.552)** [1]; không phải xác suất bị thương và không suy rộng ngoài bối cảnh này. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá. Nghiên cứu cho số tích lũy trong thời kỳ lấy mẫu nhưng không công bố tần suất ca bỏ sót theo đơn vị thời gian ở điều kiện vận hành thực tế. |
| 11. Vì sao? | [1] mô tả mức nguy hiểm của nhiễm trùng huyết và số ca, mẫu số của kiểm định hồi cứu; kết quả phụ thuộc bệnh viện, định nghĩa, ngưỡng và mẫu được chọn. Chưa có dữ liệu về tổn hại do mô hình gây ra hay tần suất theo thời gian khi triển khai. |
