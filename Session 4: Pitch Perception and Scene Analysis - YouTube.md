# Tóm tắt Video: Session 4: Pitch Perception and Scene Analysis
**Nguồn:** Khóa học MIT 9.35: Perception (Spring 2024)
**Giảng viên:** Josh McDermott
**Video Link:** https://www.youtube.com/watch?v=aCZi_b68GLw

Bài giảng này thảo luận về ba thuộc tính quan trọng của âm thanh: Cao độ (Pitch), Âm sắc (Timbre), Âm lượng (Loudness), đồng thời giới thiệu về bài toán Phân tích Cảnh Âm thanh (Auditory Scene Analysis).

## 1. Cảm nhận Cao độ (Pitch Perception)
- **Tần số cơ bản (Fundamental Frequency - $f_0$) và Họa âm (Harmonics):** Hầu hết các âm thanh tự nhiên (như giọng nói, nhạc cụ) đều chứa nhiều tần số là bội số nguyên của một tần số cơ bản. Cao độ (Pitch) chính là cảm nhận của con người tương ứng với $f_0$.
- **Hiện tượng "Thiếu tần số cơ bản" (Missing Fundamental):** Ngay cả khi tần số cơ bản $f_0$ bị cắt bỏ khỏi âm thanh, não bộ vẫn nhận thức được đúng cao độ đó dựa trên khoảng cách giữa các họa âm còn lại (vì chu kỳ lặp lại của sóng âm không đổi).
- **Tầm quan trọng của Pitch:** Giúp nhận diện giọng nói quen thuộc (nếu bị dịch tông - pitch shift, ta sẽ khó nhận ra) và nhận biết cảm xúc, sự nhấn mạnh trong giọng điệu (Prosody).
- **Họa âm phân giải được (Resolved) và Không phân giải được (Unresolved):**
  - **Resolved Harmonics:** Các họa âm bậc thấp (tần số thấp) có khoảng cách đủ xa để rơi vào các bộ lọc hẹp riêng biệt trên ốc tai, tạo ra các đỉnh (peaks) rõ ràng.
  - **Unresolved Harmonics:** Các họa âm bậc cao rơi chung vào một bộ lọc rộng, không thể tách biệt mà tạo ra hiện tượng sụt trồi (beating) theo thời gian.
  - **Khả năng phân biệt cao độ của con người tốt hơn rất nhiều** khi âm thanh chứa các họa âm phân giải được (bậc thấp).
- **Mô hình học máy (Machine Learning Models):** Việc huấn luyện AI ước tính $f_0$ trên các âm thanh tự nhiên (vốn có nhiều năng lượng ở tần số thấp - low-pass) tạo ra mô hình có hành vi y hệt con người. Điều này cho thấy hệ thống thính giác của chúng ta đã tiến hóa để tối ưu hóa cho cấu trúc thống kê của âm thanh trong thế giới thực.
- **Tonotopy trong vỏ não thính giác:** Vỏ não có bản đồ tần số (cao-thấp-cao). Vùng não phản ứng mạnh nhất với "Pitch" nằm chồng lấp lên vùng xử lý tần số thấp và phản ứng mạnh nhất với các họa âm phân giải được.

## 2. Âm sắc (Timbre)
- Âm sắc là đặc tính giúp phân biệt các âm thanh (ví dụ: các nhạc cụ khác nhau) dù chúng có cùng cao độ và âm lượng.
- **Các yếu tố quyết định âm sắc:**
  - **Phổ biên độ (Spectrum / Relative Amplitude of Overtones):** Sự phân bố năng lượng giữa các họa âm. Các nhạc cụ thường có cấu trúc cộng hưởng cố định (formant/filter), nên nếu lấy một nốt thấp và dịch toàn bộ phổ lên cao (transposition), nó sẽ nghe mất tự nhiên và không giống nhạc cụ đó nữa.
  - **Đường bao biên độ (Amplitude Envelope):** Cách âm thanh bắt đầu (attack) và kết thúc (decay). Ví dụ: nốt piano chơi ngược (reverse) nghe hoàn toàn không giống piano do envelope bị đảo ngược, dù phổ tần số không đổi.
  - **Điều biến tần số (Vibrato/FM):** Giúp âm thanh trở nên giống giọng người (voice-like) hơn.

## 3. Âm lượng và Cường độ (Loudness & Intensity)
- **Định luật lũy thừa Stevens (Stevens' Power Law):** Độ lớn cảm nhận (Loudness) tỷ lệ với cường độ vật lý mũ 0.3. Hệ quả: Tăng cường độ âm thanh lên **10 dB** sẽ khiến người nghe cảm thấy âm lượng **tăng gấp đôi**.
- **Vấn đề Dải Động (The Dynamic Range Problem):** Con người có thể phân biệt cường độ âm thanh trong một dải rất rộng (khoảng 120 dB). Tuy nhiên, mỗi sợi thần kinh thính giác chỉ có dải động hẹp (khoảng 30 dB rồi bão hòa). Cách não bộ giải quyết mâu thuẫn này vẫn còn tranh cãi (có thể nhờ các sợi thần kinh có tỷ lệ tự kích hoạt thấp, nhờ đồng bộ pha, hoặc lắng nghe các bộ lọc lân cận chưa bị bão hòa).

## 4. Phân tích Cảnh Âm thanh (Auditory Scene Analysis)
- **Vấn đề Cocktail Party:** Làm sao để nghe hiểu một người nói giữa một môi trường ồn ào có nhiều tiếng nói và âm thanh khác chồng chéo?
- Đây là một bài toán **Ill-posed (Thiếu điều kiện / Sai quy cách):** Một sóng âm truyền vào tai là tổng của rất nhiều sóng âm trong môi trường. Về mặt toán học, có vô số đáp án cho việc phân tách chúng.
- **Suy luận xác suất (Probabilistic Inference / Bayes' Rule):** Não bộ giải bài toán này bằng cách đưa ra dự đoán xác suất tốt nhất, dựa trên **Likelihood** (Dữ liệu âm thanh khớp với giả thuyết) và **Prior** (Xác suất tiên nghiệm dựa trên hiểu biết về thế giới). Âm thanh thực tế không phải là nhiễu ngẫu nhiên (random noise) mà tuân theo các quy luật chặt chẽ.
- **Man mối Nhóm (Grouping Cues):** Bộ não sử dụng các quy luật thống kê của âm thanh tự nhiên để gom nhóm các tần số thuộc về cùng một nguồn phát. 
  - Ví dụ: Cùng bắt đầu/kết thúc (Common onset/offset) hoặc có tính họa âm (Harmonicity).
- Bài giảng nhấn mạnh rằng nhận thức là quá trình suy luận vô thức (Unconscious inference), nơi não bộ liên tục phân tích và gán ghép các tín hiệu dựa trên các nguyên tắc vật lý của nguồn phát thanh.
