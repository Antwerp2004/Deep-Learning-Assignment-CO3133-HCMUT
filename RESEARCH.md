Phát hiện bất thường trên ảnh X-quang phổi sử dụng Deep Learning



Sử dụng bộ dữ liệu VinDr-CXR: https://arxiv.org/pdf/2012.15029



Mô tả:

Bài báo trình bày về VinDr-CXR, một cơ sở dữ liệu X-quang ngực (CXR) quy mô lớn được công bố mở, đi kèm với các nhãn dán thủ công chất lượng cao từ các bác sĩ chẩn đoán hình ảnh. Trái ngược với bộ dữ liệu ChestX-ray8 (sử dụng AI và NLP để gán nhãn tự động từ báo cáo), VinDr-CXR tập trung vào độ chính xác thông qua việc gán nhãn hoàn toàn bởi con người.

Dưới đây là tóm tắt các điểm chính của bài báo:

1\. Động lực và Vấn đề giải quyết Hầu hết các bộ dữ liệu X-quang ngực lớn hiện nay (như ChestX-ray14, CheXpert, MIMIC-CXR) đều sử dụng công cụ Xử lý Ngôn ngữ Tự nhiên (NLP) để trích xuất nhãn từ báo cáo y tế dạng văn bản. Phương pháp này có thể tạo ra dữ liệu lớn nhưng lại đi kèm tỷ lệ nhiễu, lỗi và thiếu tính nhất quán cao. Hơn nữa, chúng thường chỉ cung cấp nhãn phân loại cho toàn bộ bức ảnh mà không xác định chính xác vị trí tổn thương, làm hạn chế khả năng phát triển các hệ thống chẩn đoán hỗ trợ bằng máy tính (CAD) trong thực tế

2\. Đặc điểm nổi bật của bộ dữ liệu VinDr-CXR

\- Quy mô và nguồn gốc: Dữ liệu thô bao gồm hơn 100.000 ảnh chụp X-quang (định dạng **DICOM**) được thu thập từ hai bệnh viện lớn tại Việt Nam là Bệnh viện Trung ương Quân đội 108 và Bệnh viện Đại học Y Hà Nội.

\- Gán nhãn chuyên gia: Nhóm nghiên cứu đã phát hành 18.000 hình ảnh được gán nhãn thủ công bởi 17 bác sĩ X-quang giàu kinh nghiệm (có chứng chỉ hành nghề và ít nhất 8 năm kinh nghiệm)

\- Độ chi tiết cao: Mỗi ảnh được gán nhãn với 22 loại nhãn cục bộ (khoanh vùng vị trí bất thường/tổn thương bằng các hộp giới hạn - bounding boxes) và 6 loại nhãn toàn cục (chẩn đoán các bệnh lý lồng ngực)

3\. Quy trình thực hiện và Phân chia dữ liệu Dữ liệu trải qua ba bước chính: Thu thập, Lọc dữ liệu và Gán nhãn. Ảnh được xóa bỏ các thông tin cá nhân để bảo vệ quyền riêng tư và được lọc bỏ các ảnh lỗi (như ảnh trẻ em, ảnh chụp ngang, ảnh kém chất lượng) bằng một mô hình học sâu CNN. 18.000 ảnh hợp lệ được chia làm hai tập và gán nhãn thông qua nền tảng web tự phát triển mang tên VinDr Lab:

\- Tập huấn luyện (Training set - 15.000 ảnh): Mỗi ảnh được 3 bác sĩ khác nhau gán nhãn độc lập để tránh thiên kiến

\- Tập kiểm thử (Test set - 3.000 ảnh): Được thực hiện khắt khe hơn qua hai giai đoạn. Đầu tiên, 3 bác sĩ gán nhãn độc lập. Sau đó, 2 bác sĩ cấp cao hơn sẽ đánh giá lại, thảo luận để giải quyết các điểm bất đồng và đưa ra quyết định đồng thuận cuối cùng của cả 5 bác sĩ

4\. Đóng góp và Ý nghĩa Theo nhóm tác giả, tính đến thời điểm ra mắt, VinDr-CXR là bộ dữ liệu X-quang ngực công cộng lớn nhất có các chú thích do trực tiếp bác sĩ tạo ra trên cả tập huấn luyện và tập kiểm thử. Bộ dữ liệu này cung cấp nguồn tài nguyên chất lượng cao, giúp cộng đồng nghiên cứu phát triển và đánh giá chính xác các mô hình học máy trong cả hai nhiệm vụ: phân loại bệnh và xác định chính xác vị trí không gian của các tổn thương lồng ngực



Sử dụng 22 nhãn cục bộ thay vì 8 như trong bộ dữ liệu nguyên sơ ChestX-ray8(https://arxiv.org/pdf/1705.02315, 2017):

. Aortic enlargement: Giãn động mạch chủ

. Atelectasis: Xẹp phổi

. Cardiomegaly: Bóng tim to

. Calcification: Vôi hóa 

. Clavicle fracture: Gãy xương đòn *

. Consolidation: Đông đặc phổi

. Edema: Phù nề * 

. Emphysema: Khí phế thũng * 

. Enlarged PA: Giãn động mạch phổi * 

. Interstitial lung disease (ILD): Bệnh phổi mô kẽ 

. Infiltration: Thâm nhiễm

. Lung cavity: Hang phổi *

. Lung cyst: Nang phổi * 

. Lung opacity: Đám mờ ở phổi (bao gồm nhiều loại như đông đặc, hang, xơ hóa, nốt, v.v.)

. Mediastinal shift: Lệch trung thất *

. Nodule/Mass: Nốt sần hoặc Khối u (bất kỳ tổn thương chiếm chỗ nào, đơn lẻ hoặc nhiều)

. Pulmonary fibrosis: Xơ phổi 

. Pneumothorax: Tràn khí màng phổi

. Pleural thickening: Dày màng phổi

. Pleural effusion: Tràn dịch màng phổi

. Rib fracture: Gãy xương sườn *

. Other lesion: Các tổn thương khác (không nằm trong danh sách các dấu hiệu bất thường đã nêu trên)



Method sử dụng VinDr-CXR datasets để apply vào bài toán

* BarlowTwins-CXR: Đây là một trong những pipeline hiện đại nhất (2024-2025) nhằm giải quyết vấn đề thiếu hụt dữ liệu gán nhãn chi tiết và sự khác biệt giữa các nguồn dữ liệu (domain shift).

&#x09;- Giai đoạn 1 (Tiền huấn luyện tự giám sát): Sử dụng thuật toán Barlow Twins trên các tập dữ liệu lớn không nhãn (như NIH ChestX-ray14) để học các đặc trưng hình ảnh cơ bản của phổi.

&#x09;- Giai đoạn 2 (Tinh chỉnh có giám sát): Thực hiện Transfer Learning trên tập VinDr-CXR bằng kiến trúc Faster R-CNN với Feature Pyramid Network (FPN) để thực hiện nhiệm vụ định vị bất thường.

&#x09;- Hiệu quả: Cải thiện 3% độ chính xác mAP50 so với việc chỉ sử dụng trọng số tiền huấn luyện từ ImageNet, đồng thời tăng khả năng định vị chính xác thông qua phương pháp nhiệt đồ Ablation CAM.

&#x09;- https://arxiv.org/pdf/2402.06499

* YOLO-CXR: Vì VinDr-CXR cung cấp nhãn bao (bounding boxes), các pipeline dựa trên họ mô hình YOLO được tinh chỉnh để tối ưu hóa việc phát hiện các tổn thương nhỏ.

&#x09;- Kiến trúc: Tăng cường backbone của YOLOv8 bằng các lớp RefConv để cải thiện khả năng trích xuất đặc trưng cho các loại bệnh lý khác nhau.

&#x09;- Cơ chế đặc thù: Tích hợp đầu dò (detection head) chuyên biệt cho các tổn thương nhỏ và kỹ thuật Selective Feature Fusion (SFF) để giảm thiểu mất mát thông tin qua các tầng mạng.

&#x09;- Kết quả: Đạt mAP@0.5 là 0.338, vượt trội hơn các phiên bản YOLOv8, v9, v10 tiêu chuẩn và các bộ dò dựa trên Transformer như RT-DETR trên tập VinDr-CXR.

&#x09;- https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=\&arnumber=10720017

* Xu hướng mới nhất (2025-2026) là xây dựng pipeline kết hợp hình ảnh với ngôn ngữ để giải thích kết quả chẩn đoán.

&#x09;- ChestGPT: Tích hợp EVA ViT (để trích xuất đặc trưng hình ảnh) với LLaMA 2 (để xử lý ngôn ngữ). Pipeline này thực hiện đồng thời cả phân loại bệnh và định vị vùng tổn thương thông qua kỹ thuật Prompt Engineering. https://arxiv.org/pdf/2507.03739

&#x09;- MedGemma-4B-it: Được tinh chỉnh trên biến thể VinDr-CXR-VQA, sử dụng kỹ thuật LoRA (Low-Rank Adaptation) để huấn luyện tiết kiệm tham số. Pipeline này cho phép trả lời các câu hỏi về vị trí, số lượng và loại tổn thương với điểm F1 đạt 0.624. https://arxiv.org/pdf/2511.00504

