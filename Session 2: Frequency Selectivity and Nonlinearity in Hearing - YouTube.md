# Tóm tắt Video: 2: Frequency Selectivity and Nonlinearity in Hearing
**Nguồn:** Khóa học MIT 9.35: Perception (Spring 2024)
**Giảng viên:** Josh McDermott
**Video Link:** https://www.youtube.com/watch?v=qzNJi4AO_Aw

Bài giảng đi sâu vào hai đặc tính quan trọng nhất của hệ thống thính giác (cụ thể là ốc tai - cochlea): tính chọn lọc tần số (Frequency Selectivity) và tính phi tuyến tính (Nonlinearity), đồng thời giới thiệu về các nguyên nhân gây suy giảm thính lực (Hearing Loss).

## 1. Đặc điểm cấu tạo tế bào lông (Hair Cells) và Dây thần kinh
- Trong mỗi tai có khoảng 3.500 tế bào lông trong (inner hair cells - làm nhiệm vụ truyền tín hiệu điện) và 12.000 tế bào lông ngoài (outer hair cells - nhận tín hiệu để thay đổi hình dạng, đóng vai trò khuếch đại).
- Tỷ lệ dây thần kinh thính giác là khoảng 30.000 dây/tai (khoảng 10 dây cho mỗi tế bào lông trong). Điểm thú vị là ở mắt, số lượng tế bào cảm quang lớn hơn rất nhiều so với dây thần kinh thị giác (nén thông tin), còn ở tai thì ngược lại (mở rộng thông tin).

## 2. Tính chọn lọc tần số (Frequency Selectivity)
- **Cochlea như một hệ thống bộ lọc (Filter Bank):** Mỗi sợi thần kinh thính giác có một tần số đặc trưng (characteristic frequency) mà nó phản ứng tốt nhất với ngưỡng âm thanh thấp nhất. Các đường cong điều chỉnh (tuning curves) cho thấy ốc tai hoạt động giống như một dải các bộ lọc băng thông (bandpass filters).
- **Hiện tượng phách (Beating) và sự thô ráp (Roughness):** Khi hai âm thanh có tần số gần nhau phát cùng lúc, chúng tạo ra hiện tượng sụt trồi âm lượng (beating). Tuy nhiên, con người chỉ nghe thấy sự biến thiên này (cảm giác thô ráp) khi hai tần số đó lọt vào **cùng một bộ lọc thính giác** và phải **trong cùng một tai**. Nếu khoảng cách tần số đủ xa, não sẽ nghe thành hai âm riêng biệt.
- **Che lấp âm thanh (Masking):** Do không thể đo trực tiếp trên người, các nhà khoa học dùng hiện tượng "masking" để suy luận hình dáng bộ lọc của tai. Masking là khi một tiếng ồn (masker) làm tăng ngưỡng nghe của một âm thanh mục tiêu (target). 
  - **Băng tần tới hạn (Critical Band):** Khi tăng dần dải tần số của tiếng ồn che lấp, ngưỡng nghe tín hiệu cũng khó dần lên. Nhưng đến một điểm gọi là "Critical Band" (giới hạn của bộ lọc), việc tăng thêm tần số tiếng ồn sẽ không làm tín hiệu khó nghe hơn nữa.
  - Tần số cao có bộ lọc rộng hơn (về mặt tuyệt đối) so với tần số thấp. Tuy nhiên, tính trên thang đo logarit, tỷ lệ bộ lọc tương đối đồng đều trên toàn bộ phổ âm. (Các mô hình AI nhận dạng giọng nói cũng tự học ra các bộ lọc có đặc tính tương tự tai người).

## 3. Tính phi tuyến tính và Sự khuếch đại (Nonlinearity & Amplification)
- Tai không phải là một hệ thống tuyến tính. Độ rộng của bộ lọc thay đổi theo cường độ âm thanh:
  - **Âm thanh nhỏ:** Bộ lọc rất hẹp, độ khuếch đại (gain) cực kỳ cao.
  - **Âm thanh lớn:** Bộ lọc rộng ra, độ khuếch đại giảm đi nhiều.
- **Phản ứng nén (Compressive response):** Tại màng đáy (basilar membrane), các âm thanh cường độ thấp được khuếch đại cực mạnh nhờ các tế bào lông ngoài (outer hair cells). Khi cường độ âm thanh đầu vào tăng lên, mức độ khuếch đại giảm dần. Điều này giúp tai người nghe được cả tiếng lá rơi rất khẽ lẫn tiếng động cơ máy bay mà không bị hỏng.
- **Sản phẩm biến dạng (Distortion Products):** Vì hệ thống tai là phi tuyến tính, nó tự tạo ra các tần số "ảo" không hề có trong âm thanh gốc (ví dụ: phát tần số f1 và f2, tai sẽ tự tạo ra tần số $2f_1 - f_2$).

## 4. Suy giảm thính lực (Hearing Loss)
- Cảm nhận thính giác của người bình thường có hình chữ U (nhạy nhất ở vùng 2-3 kHz).
- **Presbycusis (Suy giảm thính lực do tuổi tác):** Càng lớn tuổi, ngưỡng nghe càng bị nâng lên (đặc biệt là ở tần số cao). Hầu hết người trên 50 tuổi không nghe được âm thanh trên 12 kHz.
- **Nguyên nhân:** Có thể do di truyền, nhưng môi trường đóng vai trò rất lớn. 
  - **Mất tế bào lông (Otopathology):** Giải phẫu cho thấy người già bị rụng rất nhiều tế bào lông, nhất là ở vùng đáy ốc tai (tương ứng với tần số cao). Ở người, tỷ lệ rụng tế bào lông ngoài cao hơn hẳn so với các động vật phòng thí nghiệm.
  - **Tiếng ồn công nghiệp:** Các nghiên cứu trên những bộ lạc tách biệt (như người Mabaans ở châu Phi hay cư dân đảo Phục Sinh ngày xưa) cho thấy họ hầu như không bị suy giảm thính lực do tuổi tác. Điều này củng cố giả thuyết rằng tiếng ồn trong xã hội hiện đại là thủ phạm chính phá hủy tế bào thính giác.
  - **Lời khuyên:** Luôn đeo nút bịt tai (earplugs) khi tham gia các sự kiện âm nhạc lớn hoặc môi trường ồn ào. Ngay cả khi thính lực hồi phục sau một đêm đi bar (Temporary Threshold Shift), hệ thống thần kinh thính giác vẫn có thể đã bị tổn thương vĩnh viễn (sẽ học ở bài sau).
