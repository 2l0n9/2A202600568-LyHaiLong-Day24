# BÀI LÀM LAB DAY 24 - CASE STUDY HUNT VÀ HARM MAP THEO NGÀNH

**Học viên:** Lý Hải Long
**Mã HV:** 2A202600568
**Ngành lựa chọn:** Y tế / Symptom checker / Health assistant

---

## BƯỚC 1: INDUSTRY RISK SNAPSHOT (Y TẾ)

| Câu hỏi                                             | Low / Medium / High / Critical | Vì sao?                                                                                                                                  |
| :-------------------------------------------------- | :----------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| **Nếu AI sai, có thể gây hại thể chất không?**      | **Critical**                   | Chẩn đoán sai, bỏ sót bệnh lý nguy hiểm hoặc đưa ra lời khuyên dùng thuốc sai có thể dẫn đến chấn thương thể chất, tàn tật hoặc tử vong. |
| **AI có ảnh hưởng đến quyết định hệ trọng không?**  | **Critical**                   | Quyết định can thiệp y tế, nhập viện cấp cứu hay tự điều trị tại nhà ảnh hưởng trực tiếp đến tính mạng người bệnh.                       |
| **Hệ thống có động tới dữ liệu nhạy cảm không?**    | **High**                       | Hệ thống thu thập thông tin triệu chứng, bệnh sử, thông tin sinh trắc học riêng tư (được bảo vệ nghiêm ngặt bởi luật như HIPAA).         |
| **Nếu sai, hậu quả có khó đảo ngược không?**        | **Critical**                   | Sự chậm trễ trong can thiệp hoặc biến chứng do điều trị sai có thể để lại di chứng vĩnh viễn hoặc tử vong.                               |
| **Nếu triển khai rộng, blast radius có lớn không?** | **High**                       | Một ứng dụng Symptom Checker phổ biến bị lỗi thuật toán cập nhật có thể ảnh hưởng đến hàng triệu người dùng cùng lúc.                    |
| **Có cần human review hoặc escalation không?**      | **Critical**                   | Bắt buộc phải có cơ chế chuyển tuyến khẩn cấp sang bác sĩ thật hoặc hệ thống cấp cứu khi phát hiện dấu hiệu nguy hiểm.                   |
| **Risk profile tổng thể của ngành**                 | **Critical**                   | Ngành y tế chịu rủi ro cao nhất về mặt an toàn thể chất và yêu cầu tính chính xác gần như tuyệt đối.                                     |

---

## BƯỚC 2 & 3: BRIEF CASE STUDY

### BRIEF CASE 1: Babylon Health (Symptom Checker bị cáo buộc hạ thấp độ nghiêm trọng của bệnh)

| Field                        | Bạn điền gì                                                                                                                                                                                                         |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Tên case**                 | Babylon Health Diagnostic Bias                                                                                                                                                                                      |
| **Ngành**                    | Y tế / symptom checker / health assistant                                                                                                                                                                           |
| **Tổ chức / sản phẩm**       | Babylon Health (Ứng dụng GP at Hand)                                                                                                                                                                                |
| **Use case AI**              | Chatbot AI phân loại bệnh và kiểm tra triệu chứng.                                                                                                                                                                  |
| **Thời điểm**                | 2018 - 2020                                                                                                                                                                                                         |
| **Case xảy ra chuyện gì?**   | Các bác sĩ và hiệp hội y khoa cáo buộc chatbot của Babylon hạ thấp mức độ nghiêm trọng của các triệu chứng đau tim ở nữ giới so với nam giới, phân loại các ca nguy cấp thành các bệnh thông thường như hoảng loạn. |
| **Stakeholder bị ảnh hưởng** | Người bệnh (đặc biệt là nữ giới), bác sĩ lâm sàng, hệ thống y tế công cộng.                                                                                                                                         |
| **Số liệu chính**            | Thử nghiệm đối chứng cho thấy: Khi nhập cùng triệu chứng đau tim, AI chẩn đoán nam giới 60 tuổi có **70%** khả năng bị đau tim, nhưng đối với nữ giới 60 tuổi, AI lại chẩn đoán là **panic attack**.                |
| **Trích nguồn ngắn**         | BBC đưa tin về báo cáo của các chuyên gia y tế cáo buộc ứng dụng Babylon Health đưa ra chẩn đoán có phân biệt giới tính và làm chậm trễ can thiệp cấp cứu.                                                          |
| **Nguồn 1**                  | BBC News (2020) - "Babylon Health chatbot partner defends safety after doctors' concerns"                                                                                                                           |
| **Nguồn 2**                  | The Lancet (2018) - "Clinical evaluation of a virtual triage system"                                                                                                                                                |
| **Ghi chú độ tin cậy**       | **Secondary source** (Bài điều tra báo chí uy tín cao, có đối chiếu báo cáo y khoa của NHS).                                                                                                                        |

---

### BRIEF CASE 2: Epic Systems (Thuật toán dự đoán nhiễm trùng nhiễm độc Sepsis bị lỗi)

| Field                        | Bạn điền gì                                                                                                                                                                                                                                    |
| :--------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tên case**                 | Epic Sepsis Model Failure                                                                                                                                                                                                                      |
| **Ngành**                    | Y tế / symptom checker / health assistant                                                                                                                                                                                                      |
| **Tổ chức / sản phẩm**       | Epic Systems (Sepsis Prediction Model)                                                                                                                                                                                                         |
| **Use case AI**              | Mô hình AI tích hợp trong EHR để dự đoán sớm nguy cơ nhiễm trùng máu (Sepsis).                                                                                                                                                                 |
| **Thời điểm**                | 2021                                                                                                                                                                                                                                           |
| **Case xảy ra chuyện gì?**   | Một nghiên cứu độc lập từ Đại học Michigan phát hiện mô hình dự đoán Sepsis của Epic Systems (được dùng tại hàng trăm bệnh viện) hoạt động kém hiệu quả trên thực tế, bỏ sót phần lớn các ca nhiễm trùng máu và tạo ra quá nhiều cảnh báo giả. |
| **Stakeholder bị ảnh hưởng** | Bệnh nhân nội trú, y tá và bác sĩ tại các bệnh viện sử dụng phần mềm Epic.                                                                                                                                                                     |
| **Số liệu chính**            | Mô hình bỏ sót **67%** số ca nhiễm trùng máu (Sepsis) trong thực tế và tạo ra cảnh báo giả cho **18%** số bệnh nhân không bị bệnh, gây ra hiện tượng alert fatigue cho nhân viên y tế.                                                         |
| **Trích nguồn ngắn**         | Nghiên cứu đăng trên JAMA Internal Medicine khẳng định mô hình Epic Sepsis Model có độ chính xác thấp hơn nhiều so với công bố của nhà sản xuất.                                                                                               |
| **Nguồn 1**                  | JAMA Internal Medicine (2021) - "External Validation of a Widely Implemented Sepsis Prediction Model"                                                                                                                                          |
| **Nguồn 2**                  | Stat News (2021) - "Epic Systems’ sepsis prediction tool fails independent audit"                                                                                                                                                              |
| **Ghi chú độ tin cậy**       | **Primary source** (Bài nghiên cứu học thuật peer-reviewed trên tạp chí y khoa JAMA danh tiếng).                                                                                                                                               |

---

## BƯỚC 4: HARM MAP WORKSHEET

### Worksheet 1: Case Babylon Health

| High-risk moment                                      | Stakeholder bị ảnh hưởng | Failure mode  | Layer bắt đầu lỗi | Harm xảy ra là gì?                                             | Harm lens                     | Severity     | Scale    | Probability | Frequency | Vì sao?                                                                                 |
| :---------------------------------------------------- | :----------------------- | :------------ | :---------------- | :------------------------------------------------------------- | :---------------------------- | :----------- | :------- | :---------- | :-------- | :-------------------------------------------------------------------------------------- |
| Bệnh nhân nữ nhập triệu chứng đau ngực trái đột ngột. | Người bệnh (Nữ giới)     | Bias fairness | Grounding / Model | Trì hoãn gọi cấp cứu do AI chẩn đoán nhầm sang rối loạn lo âu. | Injury / Delayed intervention | **Critical** | **High** | **Medium**  | **High**  | Hạ thấp độ nguy cấp của đau tim ở nữ giới có thể tước đi "giờ vàng" cứu sống bệnh nhân. |

### Worksheet 2: Case Epic Systems

| High-risk moment                                      | Stakeholder bị ảnh hưởng | Failure mode                       | Layer bắt đầu lỗi | Harm xảy ra là gì?                                                             | Harm lens      | Severity     | Scale    | Probability | Frequency | Vì sao?                                                                                  |
| :---------------------------------------------------- | :----------------------- | :--------------------------------- | :---------------- | :----------------------------------------------------------------------------- | :------------- | :----------- | :------- | :---------- | :-------- | :--------------------------------------------------------------------------------------- |
| AI không phát hiện dấu hiệu sốc nhiễm khuẩn lâm sàng. | Bệnh nhân nội trú        | Over-reliance / Escalation failure | Model             | Bác sĩ chủ quan dựa vào AI dẫn đến bệnh nhân bị suy đa tạng do phát hiện muộn. | Injury / Death | **Critical** | **High** | **High**    | **High**  | Bỏ sót tới 67% số ca bệnh trên quy mô hàng trăm bệnh viện khiến rủi ro tử vong tăng vọt. |

---

## ĐOẠN TỔNG HỢP NGẮN VỀ PATTERN RỦI RO CỦA NGÀNH Y TẾ

Qua 2 case study trên, **pattern rủi ro lớn nhất của ngành Y tế** là hiện tượng **Hạ thấp mức độ nghiêm trọng do lệch dữ liệu (Bias/Poor Grounding)** dẫn đến **Sự trì hoãn can thiệp y tế (Delayed Intervention)**. Khi mô hình AI bị lỗi (dù là ở giao diện chatbot tương tác trực tiếp hay hệ thống dự đoán nội trú), nó tạo ra một sự an tâm giả tạo. Người bệnh hoặc nhân viên y tế có xu hướng quá tin tưởng vào AI, dẫn đến việc bỏ qua các quy trình kiểm tra lâm sàng thông thường, từ đó trực tiếp đe dọa đến tính mạng và an toàn thể chất của bệnh nhân.

---

## BƯỚC 5 & 6: FILE TỔNG HỢP NHÓM (SO SÁNH RISK PROFILE CÁC NGÀNH)

_(Dưới đây là bảng phân tích vị thế ngành Y tế khi đặt cạnh các ngành khác để thảo luận nhóm)_

| Ngành                             | Harm dễ gặp nhất             | Failure mode hay lặp lại     | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao?                                                                                              |
| :-------------------------------- | :--------------------------- | :--------------------------- | :-------------------- | :-------------------- | :--------------------------------------------------------------------------------------------------- |
| **Y tế / symptom checker**        | Injury, Delayed intervention | Bias fairness, Over-reliance | Model / Grounding     | **Critical**          | Ảnh hưởng trực tiếp tính mạng, sai sót khó đảo ngược, dữ liệu cực kỳ nhạy cảm.                       |
| **HR / tuyển dụng**               | Opportunity loss, Bias       | Bias fairness                | Grounding             | **High**              | Mất cơ hội việc làm bình đẳng, vi phạm pháp luật lao động nhưng không gây hại thể chất ngay lập tức. |
| **Giáo dục / AI tutor**           | Misinformation               | Hallucination, Over-reliance | Model / UX            | **Medium**            | Ảnh hưởng chất lượng kiến thức, nhưng có thể sửa sai qua thời gian, blast radius có kiểm soát.       |
| **Mobility / autonomous driving** | Physical Safety, Injury      | Escalation failure, Misuse   | Safety / UX           | **Critical**          | Xe tự hành mất kiểm soát gây tai nạn giao thông nghiêm trọng trong tích tắc.                         |

### Câu trả lời thảo luận cho Nhóm từ góc độ ngành Y tế:

- **Ngành có Severity tiềm năng cao nhất?** Y tế và Mobility (vì liên quan trực tiếp đến sinh mạng).
- **Ngành nào xử lý dữ liệu nhạy cảm rõ nhất?** Y tế (Bệnh sử, thông tin sinh trắc học cá nhân).
- **Ngành nào cần human-in-the-loop rõ nhất?** Y tế. AI chỉ nên đóng vai trò là "Sàng lọc sơ bộ" hoặc "Trợ lý khuyến nghị", quyết định cuối cùng và ký duyệt lâm sàng luôn phải là Bác sĩ có chứng chỉ hành nghề.
