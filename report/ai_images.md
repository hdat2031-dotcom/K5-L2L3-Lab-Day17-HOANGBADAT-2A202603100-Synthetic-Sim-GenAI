# Ảnh sinh bằng AI

- **Model / công cụ:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (chạy bằng `diffusers` trên Google Colab T4 GPU, kích thước ảnh `768×432`, tuân thủ giấy phép CreativeML OpenRAIL-M của model).
- **Prompt (ghi các prompt đã dùng):**
  - **G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ):** `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - **G2 (Đêm mưa, người băng qua đường):** `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
  - **G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ):** `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - **G4 (Sương mù hoặc ngược sáng):** `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - **G5 (Giờ tan tầm đông đúc):** `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- **Số ảnh sinh ra:** `30` (6 ảnh mỗi nhóm G1–G5) · **Số ảnh giữ lại:** `24` (G1: 5, G2: 4, G3: 6, G4: 5, G5: 4; loại bỏ 6 ảnh không đạt: `g1_06.png` không có xe buýt, `g2_02.png` và `g2_06.png` nhòe bokeh quá nặng không nhận rõ đối tượng, `g4_01.png` đường trống không có xe/người, `g5_03.png` nhòe chuyển động nặng, `g5_06.png` góc quá cao vật thể nhỏ li ti khó gán nhãn).
- **Lỗi thường gặp ở ảnh AI:**
  - **Sai góc nhìn camera hành trình (dashcam):** Ở nhóm G5 (giờ tan tầm), model có xu hướng sinh góc nhìn cao từ cầu vượt/camera giao thông thay vì ngang tầm kính lái ô tô.
  - **Mờ nhòe bokeh / motion blur nặng ở cảnh đêm mưa (G2):** Khi có từ khóa `night, heavy rain, reflections`, Stable Diffusion 1.5 thường làm nhòe mạnh toàn bộ tiền cảnh và đối tượng, khiến ranh giới người đi bộ và ô tô kém sắc nét.
  - **Biến dạng chi tiết giải phẫu và phương tiện:** Khuôn mặt, bàn tay/chân trẻ em (G1), biển số xe, chữ trên biển hiệu, bánh xe và thân ô tô (G1, G5) hay bị méo hoặc hợp nhất bất thường; một số xe lai giữa xe van/xe buýt nhỏ/xe ba gác.
  - **Không tuân thủ đủ mọi đối tượng trong prompt:** Ví dụ ở nhóm G4 có prompt yêu cầu cả `bus`, `cars`, `person` nhưng phần lớn ảnh chỉ sinh 1–2 ô tô con (có tấm trống trơn `g4_01.png`), ít khi sinh đủ cả xe buýt và người đi bộ cùng lúc.
- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn CARLA:** Bối cảnh đường phố Việt Nam tự nhiên và đa dạng hơn rất nhiều (ngõ hẹp, dây điện, nhà ống, biển hiệu, cây cối); hiệu ứng thời tiết (mưa đêm phản chiếu đèn ở G2, sương mù dày ở G4) chân thực hơn hẳn lô CARLA S-01; dễ tạo đa dạng trang phục, độ tuổi (trẻ em), chủng loại xe và mật độ giao thông đông đúc mà không cần dựng lại bản đồ 3D.
  - **Kém CARLA:** Không có nhãn tự động (bounding box, instance/semantic mask, `visibility`) nên tốn công gán nhãn và kiểm duyệt thủ công (`ai_images/boxes.xml`); dễ phát sinh lỗi vật lý/giải phẫu (méo người, méo xe, sai góc dashcam); không kiểm soát chính xác được vị trí 3D, khoảng cách camera hay tạo chuỗi frame liên tiếp nhất quán theo thời gian như mô phỏng CARLA.
