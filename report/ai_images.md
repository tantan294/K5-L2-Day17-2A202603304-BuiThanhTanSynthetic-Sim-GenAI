# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, fp16, giấy phép CreativeML OpenRAIL-M) qua `diffusers` 0.43, chạy trên máy cá nhân (GPU RTX 3050 Laptop 4 GB). Cấu hình: 768×432, 30 bước, guidance 7.5, scheduler mặc định (PNDM), seed cố định `1729000 + 100·nhóm + i`. Prompt, seed và tên file gốc của từng ảnh nằm trong `ai_images/provenance.json`.
  - Gán nhãn gồm 2 bước:
    1. **Tiền gán tự động:** Faster R-CNN ResNet50-FPN v2 (torchvision, COCO) đề xuất box `person`, `car` (gộp cả `truck`) và `bus`, ngưỡng điểm 0,5, bỏ box nhỏ hơn 20 px. Sau đó lọc sơ bộ: xoá 12 box sai hoặc trùng (VD: tài xế trong kính xe buýt ở g1_04, hai box trùng một xe ở g1_05, g4_01 vừa `bus` vừa `car`), đổi lớp 2 box, thêm 1 xe bị sót, khử trùng box có IoU > 0,6. Kết quả được 167 box.
    2. **Rà và sửa tay từng ảnh** bằng công cụ `scripts/label_ai.py` (`out/label_ai.html`), qua nhiều vòng export và kiểm tra lại:
       - Sửa lớp sai: xe buýt vàng ở g1_02; người cầm ô ở g2_06.
       - Thêm người bị sót: người đeo ba lô ở g3_01; 5 người đi xe máy ở xa trong g3_02; người cầm ô ở g2_05.
       - Xoá box `bus` vẽ nhầm lên đèn neon nhoè ở g2_05; xoá box xe máy/xe nhoè không rõ ở G2.
       - Ở G5, xe 3 bánh và xe buýt mini được gán `car`; người lái xe máy được gán `person`.
  - Bản cuối `ai_images/boxes.xml` (CVAT for images 1.1, task `Day17-ai-images`) có **160 box: 83 `person`, 68 `car`, 9 `bus`**. Trong đó 16 box `occluded`, 12 box bị cắt ở mép ảnh (`truncated`). Đã kiểm tra file mở lại được bằng `scripts/label_ai.py --resume ai_images/boxes.xml`.
- Prompt (ghi các prompt đã dùng):
  - Negative chung: `cartoon, illustration, painting, drawing, 3d render, deformed, distorted limbs, extra limbs, warped wheels, melted car, blurry, low quality, watermark, text, aerial view, top-down view`
  - **Vòng 1 (8 ảnh/nhóm)**, prompt gợi ý trong SCENARIO.md có thêm chi tiết về góc nhìn:
    - G1: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, eye-level view from car windshield, realistic, daytime`
    - G2: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing the road in front of the car, wet road reflections, street lights, realistic`
    - G3: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime, eye-level view, realistic`
    - G4: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside, realistic`
    - G5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians, eye-level view, realistic`
  - **Vòng 2 (6 ảnh/nhóm, chỉ G1, G2, G4)**, sửa prompt vì vòng 1 thiếu đối tượng chính:
    - G1: `dashcam photo through windshield, a large white bus parked at the curb of a Vietnamese residential street, a small child walking out from in front of the bus into the road, eye-level view, realistic photo, daytime`
    - G2: `dashcam photo through windshield, Hanoi street at night in heavy rain, a pedestrian with an umbrella crossing the street in front of the car, cars ahead, wet asphalt reflections, street lights, realistic photo`
    - G4: `dashcam photo, Vietnamese road in dense fog, a bus and several cars ahead on the road with headlights on, a person walking on the roadside, eye-level view, realistic photo`
- Số ảnh sinh ra: 58 (vòng 1: 40, vòng 2: 18)            Số ảnh giữ lại: 26 (loại 32)

  | Nhóm | Sinh | Giữ | File | Box (person / car / bus) | Lý do loại chính |
  |---|---:|---:|---|---|---|
  | G1 trẻ em sau xe buýt | 14 | 6 | g1_01–06 | 3 / 11 / 5 | Không có xe buýt hoặc không có trẻ (vòng 1); người lái xe máy thay cho trẻ em; xe buýt bị cắt nửa |
  | G2 đêm mưa, người qua đường | 14 | 6 | g2_01–06 | 3 / 14 / 1 | 4 ảnh chỉ có phản chiếu đèn neon, không có xe/người; ảnh nhoè chuyển động không nhận ra vật |
  | G3 ngõ hẹp ban ngày | 8 | 5 | g3_01–05 | 20 / 0 / 0 | Ngõ vắng, người quá nhỏ (< 20 px) |
  | G4 sương mù | 14 | 5 | g4_01–05 | 0 / 2 / 3 | 8 ảnh là đường trống hoàn toàn; 1 ảnh xe bị nhoè thành vệt sáng |
  | G5 giờ tan tầm | 8 | 4 | g5_01–04 | 57 / 41 / 0 | 4 ảnh nhìn từ trên cao (không phải dashcam), hàng trăm người cực nhỏ |
  | **Tổng** | **58** | **26** | | **83 / 68 / 9 = 160 box** | |

- Lỗi thường gặp ở ảnh AI:
  - **Không theo prompt về quan hệ không gian:** SD 1.5 gần như không vẽ được "trẻ em bước ra *từ sau* xe buýt". Trẻ thường đứng giữa đường quay lưng về camera (g1_01, g1_06) hoặc đứng *trước* xe buýt (g1_02). Không ảnh nào có trẻ bị xe buýt che một phần, tức là đúng ca khó cần bù cho CARLA lại không sinh được.
  - **Thiếu đối tượng:** G4 sương mù cho ra đường trống ở 8/14 ảnh. Không ảnh G4 nào có "người bên lề" dù prompt có ghi. G2 hay ra cảnh phố neon chỉ có phản chiếu, không có người qua đường (chỉ g2_03, g2_05, g2_06 có người rõ).
  - **Biến dạng:** chữ trên thân xe buýt là ký tự vô nghĩa (g1_03, g1_04, g1_05), biển số méo, bánh xe/thân xe máy bị dính vào người ở G5, đèn xe nhoè thành vệt (g2_02, g2_04). Người ở xa trong G5 có tay chân lẫn lộn, khó tách từng người để gán box.
  - **Lệch bối cảnh Việt Nam:** nhiều xe buýt kiểu nước ngoài; G5 xuất hiện xe tuk-tuk và nhà kiểu Nam Á; G2 có nhiều biển hiệu neon kiểu Trung Quốc/Nhật.
  - **Góc nhìn:** G5 dễ trượt sang góc nhìn từ trên cao. Đã thêm `aerial view, top-down view` vào negative nhưng vẫn phải loại 4/8 ảnh.
  - **Gán nhãn khó:**
    - Nhiều người đi xe máy chồng lên nhau ở G5, khó tách đúng từng người. Ở G5 có thể vẫn còn sót vài người nhỏ ở xa.
    - Ranh giới lớp mơ hồ: xe 3 bánh, xe buýt mini, xe van được xếp vào `car` hay `bus` tuỳ cách nhìn.
    - Đèn neon nhoè trong ảnh đêm mưa (G2) trông giống xe buýt. Cả detector lẫn lần gán đầu đều nhầm, phải xoá khi rà lại.
    - Detector tự động nhầm tài xế trong kính xe thành `person` riêng và có lúc gán sai lớp. Gán bán tự động vẫn bắt buộc phải duyệt tay từng ảnh.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** đa dạng hơn hẳn. Có trẻ em, nhiều kiểu quần áo, áo mưa, ô, xe máy, xe buýt nhiều màu. Bối cảnh gần Việt Nam (dây điện, nhà ống, ngõ hẹp, giờ tan tầm đông đúc). Mưa và mặt đường ướt nhìn rõ (G2) và có sương mù thật (G4), những điều lô CARLA không có (CARLA dùng 1 mẫu người và không thấy vệt mưa). Cảnh đông người/xe (G5) mà CARLA chưa tái hiện được.
  - **Kém:** không có nhãn tự động. Phải gán tay nên tốn công, box không chính xác tới pixel và không có mask/visibility như CARLA. Không điều khiển được bố cục: khoảng cách, vị trí xe buýt, mức che khuất người, nên ca "người khuất sau xe buýt ló ra một phần" vẫn thiếu. Không lặp lại chuỗi frame theo thời gian. Có lỗi vật lý (chữ vô nghĩa, xe méo) có thể dạy sai cho mô hình. Chất lượng không đồng đều: giữ được 26/58 ảnh (45 %).
  - **Kết luận:** dùng ảnh AI để tăng đa dạng ngoại hình và thời tiết, dùng CARLA (sau khi sửa kịch bản như trong `carla_review.md`) cho ca che khuất có kiểm soát và nhãn chính xác. Nếu sinh lại nên thử inpainting/ControlNet trên nền ảnh CARLA để đặt trẻ em đúng vị trí sau xe buýt.
