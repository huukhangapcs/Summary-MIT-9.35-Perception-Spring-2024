# Tóm tắt Video: Session 6: Neural Correlates of Scene Analysis and Speech Perception
**Nguồn:** Khóa học MIT 9.35: Perception (Spring 2024)
**Giảng viên:** Josh McDermott
**Video Link:** https://www.youtube.com/watch?v=A9j5TFfysoU

Bài giảng này kết nối lý thuyết phân tích cảnh âm thanh với các cơ chế thần kinh (neuroscience) và bắt đầu giới thiệu về một trong những chức năng quan trọng nhất của thính giác: Nhận thức tiếng nói (Speech Perception).

## 1. Cơ sở Thần kinh của Phân tích Cảnh Âm thanh
- **Khung suy luận Bayes (Bayesian Inference):** Vấn đề cốt lõi của nhận thức là tìm ra giả thuyết (trạng thái của thế giới) có xác suất hậu nghiệm (posterior probability) cao nhất dựa trên dữ liệu cảm giác thu được. Tuy nhiên, việc tìm kiếm (search) trong một không gian giả thuyết đa chiều, nhiều đỉnh (multi-modal) là một bài toán cực kỳ khó đối với não bộ.
- **Ảo giác (Illusions) như một chỉ dấu:** Các ảo giác âm thanh chứng tỏ não bộ đã "nội tâm hóa" (internalize) các quy luật vật lý của thế giới thành các ràng buộc (constraints) trong không gian giả thuyết (ví dụ: mặc định âm thanh tự nhiên có tính họa âm, thay đổi đột ngột là âm mới).

## 2. Các Bộ lọc Thần kinh và Tần số Điều biến (Modulation Frequency)
- **Spike-Triggered Average (STA):** Kỹ thuật tìm ra đặc trưng kích thích mà một nơ-ron phản ứng mạnh nhất bằng cách tính trung bình các kích thích xảy ra ngay trước khi nơ-ron phát xung (spike).
- **Spectro-Temporal Receptive Field (STRF):** 
  - Khác với ốc tai (cochlea) chỉ lọc **tần số âm thanh (audio frequency)**, các nơ-ron ở các chặng tiếp theo (ví dụ ở cuống não - inferior colliculus, hay vỏ não thính giác) có xu hướng phản ứng với sự biến thiên của đường bao biên độ (envelope), tức là lọc **tần số điều biến (modulation frequency)**.
  - Hệ thống thính giác được mô hình hóa như một chuỗi các bộ lọc xếp chồng lên nhau: (1) Bộ lọc tần số âm thanh -> (2) Rút trích đường bao (non-linear) -> (3) Bộ lọc tần số điều biến theo thời gian và không gian.

## 3. Bản đồ Thần kinh của sự Chú ý (The Cocktail Party Problem)
- Thông qua việc đặt điện cực trực tiếp lên vỏ não thính giác của bệnh nhân động kinh (ECoG), các nhà nghiên cứu có thể **tái tạo lại âm thanh** mà bệnh nhân đang nghe dựa trên tín hiệu thần kinh.
- Trong bài toán "Bữa tiệc Cocktail" (nghe hai người nói cùng lúc nhưng chỉ chú ý một người): Âm thanh được tái tạo từ vỏ não gần như **chỉ khớp với giọng nói của người được chú ý (attended speaker)**, bỏ qua giọng của người không được chú ý.
- Hiện tượng này biến mất khi người nghe trả lời sai (do không tập trung thành công vào đúng mục tiêu).

## 4. Mô hình Nguồn - Lọc trong Sản xuất Tiếng nói (Source-Filter Model)
Tiếng nói được tạo ra qua hai giai đoạn:
- **Nguồn (Source):** Dây thanh quản (Larynx/Vocal folds) rung động tạo ra âm thanh gốc. Đặc trưng của nguồn là có một tần số cơ bản (pitch) và các họa âm (harmonics). Nếu nói thầm (whispering), nguồn là luồng khí hỗn loạn (nhiễu) thay vì rung động có chu kỳ.
- **Lọc (Filter):** Khoang miệng, họng, mũi hoạt động như một hệ thống cộng hưởng. Sự thay đổi hình dáng khoang miệng (do lưỡi, môi...) sẽ khuếch đại một số dải tần số nhất định.
- **Formants (Các đỉnh cộng hưởng):** Phổ tần số của tiếng nói có các đỉnh gọi là Formants (F1, F2, F3...). 
  - **F1** phụ thuộc vào độ cao của lưỡi (cao/thấp).
  - **F2** phụ thuộc vào vị trí của lưỡi (trước/sau).
  - Vị trí các formants là yếu tố chính quyết định bạn đang nghe thấy nguyên âm (vowels) nào.

## 5. Phụ âm (Consonants) và Các đặc trưng cấu âm
Khác với nguyên âm (luồng khí tự do), phụ âm được tạo ra khi luồng khí bị cản trở. Các phụ âm được phân loại theo:
- **Vị trí cấu âm (Place of articulation):** Ở môi (labial), ở răng (dental), ở ngạc (velar).
- **Cách cấu âm (Manner of articulation):** Âm tắc (stop - bật hơi dứt khoát), âm xát (fricative - khe hẹp gây nhiễu), âm mũi (nasal).
- **Tính hữu thanh/vô thanh (Voicing):** Phụ thuộc vào **Voice Onset Time (VOT)** - khoảng thời gian từ lúc nhả luồng khí đến lúc dây thanh quản bắt đầu rung. Ví dụ: /b/ (hữu thanh, VOT ngắn) và /p/ (vô thanh, VOT dài).

## 6. Bài toán Tính bất biến (Constancy Problem) & Nhận thức Phạm trù (Categorical Perception)
- **Coarticulation (Đồng cấu âm):** Một âm vị (phoneme) có tín hiệu âm học hoàn toàn khác nhau tùy thuộc vào âm vị đi trước hoặc đi sau nó. Tuy nhiên, não bộ vẫn nhận diện được chúng là cùng một âm thanh.
- **Nhận thức Phạm trù (Categorical Perception):** 
  - Mặc dù âm thanh thực tế thay đổi liên tục (ví dụ: VOT tăng dần từ âm /g/ sang âm /k/), con người có xu hướng "ép" chúng vào những danh mục (categories) rời rạc.
  - **Hai đặc trưng chính:** 
    1. Hàm phân loại rất dốc (chuyển đổi đột ngột giữa việc nghe thấy /g/ và nghe thấy /k/).
    2. Khả năng phân biệt hai âm thanh là **tốt nhất ở ranh giới giữa hai danh mục** và rất kém khi hai âm thanh cùng nằm gọn trong một danh mục (mặc dù sự khác biệt vật lý của chúng là như nhau).
