# Tóm tắt Video: Session 5: Auditory Scene Analysis
**Nguồn:** Khóa học MIT 9.35: Perception (Spring 2024)
**Giảng viên:** Josh McDermott
**Video Link:** https://www.youtube.com/watch?v=_Pdlr0jOhbQ

Bài giảng này tiếp tục sâu hơn về bài toán Phân tích Cảnh Âm thanh (Auditory Scene Analysis), giải thích cách bộ não phân tách và gom nhóm các nguồn âm thanh trong môi trường, cùng với các hiện tượng tâm lý âm học (psychoacoustics) chứng minh điều đó.

## 1. Đường đẳng âm lượng (Equal Loudness Contours / Fletcher-Munson Curves)
- Đây là đồ thị thể hiện cường độ vật lý cần thiết ở các tần số khác nhau để con người cảm nhận chúng to bằng nhau.
- Ở mức âm lượng tổng thể thấp, đường cong có dạng chữ U sâu (tai người ít nhạy cảm với tần số quá thấp và quá cao, do đó âm trung - mids sẽ nghe rõ nhất).
- Khi âm lượng tổng thể tăng lên, đường cong trở nên phẳng hơn.
- **Ứng dụng:** Giải thích lý do tại sao một bản nhạc khi nghe nhỏ sẽ có cảm giác thiếu bass/treble so với khi nghe to.

## 2. Các Man mối Nhóm Âm thanh (Grouping Cues)
Bộ não gom nhóm các tần số thành một "nguồn" (source) dựa trên các quy luật thống kê của âm thanh tự nhiên:
- **Nguyên tắc Cũ-và-Mới (Old-plus-new heuristic) / Onset:** 
  - Một sự thay đổi biên độ đột ngột (abrupt) thường được não giải thích là sự xuất hiện của một âm thanh mới.
  - Sự thay đổi từ từ (gradual) được giải thích là cùng một âm thanh đang thay đổi cường độ.
- **Điều biến đồng thời (Comodulation / CMR):** 
  - Nếu nhiều dải tần số có cùng một đường bao biên độ (cùng to lên và nhỏ đi cùng lúc), não bộ sẽ gom chúng lại.
  - **Comodulation Masking Release (CMR):** Việc phát hiện một âm báo (tone) bị che lấp bởi nhiễu (noise) sẽ trở nên **dễ dàng hơn nhiều** (giảm ngưỡng nghe khoảng 10 dB) nếu các dải nhiễu xung quanh được điều biến (biến thiên biên độ) cùng nhịp với nhau.
- **Tính họa âm (Harmonicity) & Hiện tượng lệch tông (Mistuning):** 
  - Tần số có quan hệ họa âm sẽ được gom thành một âm. 
  - Nếu cố tình làm lệch (mistune) một họa âm đi một chút (khoảng 1-2%), nó sẽ tự động tách ra khỏi nhóm và nghe như một âm thanh độc lập (một tiếng bíp hoặc tiếng huýt sáo riêng biệt). Lúc này, nó cũng không còn đóng góp vào việc hình thành Cao độ (Pitch) của âm tổng thể nữa. Hiện tượng này áp dụng cả với giọng nói.
- **Sự lặp lại (Repetition):** Một âm thanh ẩn giấu trong nhiễu sẽ tự động tách biệt ra (pop out) nếu nó được lặp lại nhiều lần.
- **Man mối Không gian (Spatial Cues) - BMLD:** 
  - Sự khác biệt về không gian giúp phân tách âm thanh. Ví dụ (Binaural Masking-Level Difference): Khi cho nhiễu giống hệt nhau vào cả hai tai (cảm giác nhiễu nằm ở giữa đầu) và cho âm báo vào một tai (cảm giác ở bên cạnh), âm báo trở nên cực kỳ dễ phát hiện so với khi cả nhiễu và âm báo nằm ở một bên tai.

## 3. Hiệu ứng Ưu tiên (The Precedence Effect) và Tiếng vang
- Trong môi trường tự nhiên, tiếng vang (reverberation) tạo ra các bản sao trễ của âm thanh truyền đến từ các hướng sai lệch.
- **Precedence Effect:** Khi hai âm thanh giống hệt nhau phát ra từ hai vị trí khác nhau với một độ trễ cực ngắn (1-5 ms), con người chỉ nghe thấy **một âm thanh duy nhất** và vị trí của nó được quyết định hoàn toàn bởi **âm thanh đến trước (Leading click)**. Thông tin không gian của âm thanh đến sau (Lagging click) bị bộ não chủ động triệt tiêu.
- Hiệu ứng này sẽ **mạnh dần lên (build-up)** nếu kích thích lặp lại nhiều lần, cho thấy não bộ đang liên tục xây dựng một "mô hình" về các bề mặt phản xạ trong phòng.
- Các mạng nơ-ron nhân tạo (ANN) nếu được huấn luyện trong môi trường mô phỏng có tiếng vang cũng tự hình thành Precedence Effect. Nếu huấn luyện trong phòng tiêu âm (anechoic), chúng không có hiệu ứng này.

## 4. Phân luồng (Streaming) và Hiệu ứng Liên tục (Continuity Effect)
- **Streaming (Gom nhóm theo thời gian):** Khi nghe chuỗi âm thanh luân phiên cao/thấp tăng tốc, não bộ ban đầu gộp chúng thành một giai điệu (nhịp phi ngựa). Khi quá nhanh, nó tách thành hai "luồng" (streams) độc lập. Khi đã tách luồng, người nghe cực kỳ khó nhận biết được khoảng thời gian tương đối giữa âm cao và âm thấp.
- **Hiệu ứng Liên tục (Continuity Effect / Phonemic Restoration):** 
  - Khả năng điền vào chỗ trống (filling-in) của não.
  - Khi một âm báo kéo dài (hoặc một câu nói) bị ngắt quãng bởi những khoảng lặng, nó nghe rất rời rạc. 
  - Nhưng nếu lấp đầy các khoảng lặng đó bằng những **tiếng ồn lớn** (noise bursts), bộ não lập tức nhận thức rằng âm báo/câu nói vẫn đang tiếp diễn liên tục đằng sau tiếng ồn. Tiếng nói bị ngắt quãng bằng tiếng ồn sẽ dễ nghe hiểu hơn tiếng nói bị ngắt quãng bằng khoảng lặng.
  - Hiệu ứng này hoạt động tốt nhất với các âm thanh có tính ổn định cao, có khả năng kéo dài liên tục (ví dụ: tiếng vỗ tay, kết cấu âm thanh - textures). 

Tóm lại, thính giác con người không chỉ thụ động ghi nhận âm thanh mà chủ động đưa ra các "suy luận vô thức" (unconscious inference) để xây dựng một bức tranh có ý nghĩa về môi trường xung quanh, loại bỏ tiếng vang, và điền vào các âm thanh bị che khuất.
