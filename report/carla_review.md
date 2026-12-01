# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, trời xám; mặt đường chỉ hơi ẩm, không thấy vệt mưa hay vũng nước dù kịch bản mưa 42. Xe buýt nằm ngang đường, người chính (đồ kaki) đi trước giữa thân xe, cách camera khoảng 6–7 m (ước theo chiều cao box 128 px), gần hơn 10–12 m của S-01. Đường 4 làn hoàn toàn trống, không có xe con phía trước như kịch bản yêu cầu.
- Nhận xét nhãn: Box bus [224,73,579,242] ôm cả gương chiếu hậu bên phải nên rộng hơn thân xe ~30 px, vẫn chấp nhận được; mask bus và person sát. 14/16 đối tượng trong danh sách có bbox null (ngoài khung) — không phải thiếu nhãn. Không thấy vật nào bị bỏ sót.
- Cần cải thiện kịch bản: Thêm ít nhất 1 xe con ở làn phía trước/đối diện trong khung hình; tăng mưa thực tế (precipitation 42→70, precipitation_deposits ≥50, wetness ≥60) để thấy vệt mưa và vũng phản chiếu.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm, đèn đường sáng, mặt đường có phản chiếu ướt rõ hơn ảnh 01 nhưng vẫn không thấy hạt mưa. Tán cây thông phía trước che góc trái-trên xe buýt; tường đá bên phải. Người chính ở đầu xe buýt (bên phải), sắp bước ra khỏi vùng xe che — đúng tinh thần S-01. Có một vệt tối dưới gầm xe sau bánh sau (~245,310), trông như chân người phía sau xe nhưng không có nhãn.
- Nhận xét nhãn: Bus vis 0,94 do cây che, mask đã trừ phần lá — tốt. Box person sát. Danh sách có 41 đối tượng nhưng 39 null: mật độ có tồn tại nhưng không vào khung. Cần kiểm tra vệt tối dưới gầm: nếu là người khuất sau xe thì nên có box occluded.
- Cần cải thiện kịch bản: Giữ ảnh làm ca 'người sắp ló ra từ đầu xe buýt'. Đặt thêm người thứ hai khuất sau xe (đúng mô tả 'ở một số frame') và cho chân lộ dưới gầm để có nhãn visibility thấp có kiểm soát.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ có đèn tín hiệu và cột đèn đường, trời tối xám, đường khô sáng, không mưa. Xe buýt chắn ngang giữa giao lộ, người đi giữa thân xe cách ~7 m. Không có xe nào khác dù đây là giao lộ lớn — trái với 'tối đa 40 xe'.
- Nhận xét nhãn: Box bus và person sát vật; danh sách chỉ 7 đối tượng, 5 null. Không thiếu nhãn. Person 40×120 px, đủ lớn để giữ.
- Cần cải thiện kịch bản: Ở giao lộ nên cho xe chờ đèn đỏ ở các hướng (tăng số xe spawn quanh ego, ví dụ bán kính 50 m) và cho người đi đúng vạch qua đường để cảnh hợp lý hơn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, ánh đèn đường, mặt đường hơi ướt. Thân cây lớn bên trái (vỉa hè) đứng trước đuôi xe buýt; người chính đứng sát mép trái, gần lề — trông như đang đứng chờ chứ không băng ngang. Có 1 xe con bên phải đang bật đèn (car #16) — ảnh hiếm hoi có xe khác.
- Nhận xét nhãn: Car #16 box [774,227,129,39] sát, vis 1,0, giữ. Bus vis 0,93 do thân cây và tán lá che, mask đã trừ đúng. Nhãn chữ 'person #3' bị đè lên vùng xe buýt nhưng box đúng. 34/37 đối tượng null.
- Cần cải thiện kịch bản: Người chính nên ở giữa làn xe chứ không sát lề; thêm vài frame người ở vị trí khác nhau trên quỹ đạo băng ngang (lề trái → giữa → lề phải).

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Phố có bồn hoa, nhà cao tầng, trời tối. Xe buýt rất gần (~5 m, box rộng 713 px, gần tràn khung), người đi giữa đường trước xe. Bên phải đầu xe buýt (~700,220) có một vật màu đỏ trông như thân xe khác phía sau. Không mưa, mặt đường khô.
- Nhận xét nhãn: Car #4 chỉ là dải 77×5 px dưới gầm xe, vis 0,012 (55 px) — nên lọc bỏ. Vật màu đỏ sau đầu xe buýt không có box: cần kiểm tra, nếu là xe thì thiếu nhãn. Box bus và person sát.
- Cần cải thiện kịch bản: Khoảng cách xe buýt quá gần so với 10–12 m; đặt bus_distance theo khoảng 10–12 m và kiểm tra lại sau khi spawn (đo khoảng cách thực, loại frame lệch).

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu dân cư, nhà trắng mái đỏ bên phải, đèn đường bên trái, trời tối, đường khô, không thấy mưa hay sương. Người chính gần đầu xe buýt. Không có xe hay người nào khác.
- Nhận xét nhãn: Box bus [180,69,628,255] rộng thêm do gương chiếu hậu; person sát. 10/12 null, không thiếu nhãn nhìn thấy.
- Cần cải thiện kịch bản: Cảnh quá trống, nên tăng mật độ người đi bộ trên vỉa hè (20 người nhưng spawn quanh ego) và bật mưa đủ mạnh để có vũng nước.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, toà nhà gạch đỏ bên phải, cây và đèn giao thông bên trái. Có xe con trắng (car #12) ở đường nhánh bên trái. Ánh đèn hậu đỏ phản chiếu trên mặt đường dưới gầm xe buýt — có xe phía sau xe buýt. Mặt đường hơi ướt.
- Nhận xét nhãn: Car #12 vis 0,94 box sát, giữ. Car #7 [428,283,82,18] vis 0,18 chỉ thấy qua gầm xe — nên giữ với cờ occluded hoặc lọc khi train detector vì box chỉ là một dải mỏng. Person sát.
- Cần cải thiện kịch bản: Ca hay: xe ẩn sau xe buýt lộ qua gầm. Nên sinh thêm frame xe/người phía sau lộ ra một nửa ở đầu hoặc đuôi xe buýt để có visibility 0,3–0,6.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm/đường ngầm (đèn trần, tường gạch trắng) — trời mưa không có tác dụng trong hầm, nhưng mặt đường có vũng phản chiếu mạnh, không hợp lý. Cột bê tông bên trái, ánh đèn đỏ sau đuôi xe buýt (xe ẩn). Người đứng sát đuôi xe, cạnh cột.
- Nhận xét nhãn: Car #2 [240,286,38,9] vis 0,03 (185 px) — quá nhỏ, lọc. Bus vis 0,99, person vis 1,0, box sát. Mask person có chồng lên vùng tối gần cột nhưng vẫn đúng.
- Cần cải thiện kịch bản: Loại vị trí spawn trong hầm khỏi kịch bản 'đêm mưa' (hoặc tách thành kịch bản riêng); nếu giữ thì tắt wetness trong hầm.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố có nhà trắng nhiều cục điều hoà bên phải, trời tối, đường khô sáng. Xe buýt hơi chéo chứ không ngang hẳn. Người ở gần đầu xe. Không có xe nào khác.
- Nhận xét nhãn: Box bus và person sát. 6/8 null. Không thấy vật thiếu nhãn.
- Cần cải thiện kịch bản: Đa dạng góc xe buýt tốt (chéo 10–20°), giữ. Bổ sung xe con phía trước theo đúng kịch bản và mưa thấy được.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu dân cư có bãi cỏ, nhà gỗ, cây lớn, trời tối. Xe buýt đậu ngang chỗ cua, người đi qua bánh trước. Mặt đường xám đều, không ướt. Danh sách nhãn chỉ có 5 đối tượng — mật độ rất thấp.
- Nhận xét nhãn: Box sát; person vis 1,0 dù đứng ngay trước bánh xe (người ở phía camera). 3/5 null.
- Cần cải thiện kịch bản: Mật độ thực tế quá thấp so với 40 xe/20 người; kiểm tra lệnh spawn traffic (Traffic Manager có thực sự chạy) và spawn gần ego.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường có tường gạch và cây lá vàng bên phải, đèn đường bên trái, trời tối. Đường trống, khô; không có xe hay người khác. Chỉ 3 đối tượng trong danh sách — gần như chỉ có xe buýt và người chính.
- Nhận xét nhãn: Box bus, person sát; 1 xe null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Frame này gần như trùng bố cục với nhiều ảnh khác (xe buýt giữa khung, người giữa); nên random vị trí ngang của người và hướng đi (trái→phải và phải→trái).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố nhà cao tầng ban công cong bên phải, trời tối. Xe buýt rất gần (~5 m), chiếm gần 3/4 chiều rộng ảnh. Người đi ngang bánh sau. Đường khô, không thấy mưa.
- Nhận xét nhãn: Box bus [46,32,680,302] sát; person [242,204,52,146] sát, vis 1,0. Danh sách 36 đối tượng, 34 null.
- Cần cải thiện kịch bản: Xe buýt quá gần; đưa về 10–12 m để người cao ~70–80 px (khó hơn, đúng ca thực tế khi xe phát hiện sớm).

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, đèn đường, dãy nhà bên trái, tường đá bên phải bị đèn pha của xe ẩn phía sau đầu xe buýt chiếu sáng. Mặt đường có mảng ướt. Có xe xa bên trái (car #17) bị che một phần.
- Nhận xét nhãn: Car #17 [222,235,23,29] vis 0,27 — sát ngưỡng 20 px và bị che nhiều, nên lọc hoặc gắn ignore. Car #2 [256,284,80,6] vis 0,03 chỉ là dải dưới gầm — lọc. Bus, person sát.
- Cần cải thiện kịch bản: Ca có đèn pha xe ẩn rất hữu ích; giữ. Nên thêm frame mà xe phía sau ló đầu ra khỏi xe buýt (vis 0,3–0,6) thay vì chỉ thấy ánh đèn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cùng đoạn đường tường đá + cột đèn như ảnh 04, 15, 30 (nền lặp). Có xe con bên phải (car #14) bật đèn. Người giữa thân xe. Mặt đường khô, tối.
- Nhận xét nhãn: Car #14 [779,227,181,59] vis 0,97 box sát, giữ. Bus, person sát. 30/33 null.
- Cần cải thiện kịch bản: Giảm số frame từ cùng một vị trí spawn (≤3 frame/vị trí) để tránh mô hình học thuộc nền.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Cùng nền tường đá + cây thông như ảnh 02, 04. Đêm, mặt đường ướt có phản chiếu. Người ở đầu xe buýt, sắp đi ra. Vệt tối dưới gầm cạnh bánh sau (~290,290) giống ảnh 02 — có thể là chân người phía sau xe.
- Nhận xét nhãn: Box bus [175,86,564,230] sát; person sát. 41/43 null. Vệt tối dưới gầm không có nhãn — cần đối chiếu instance mask.
- Cần cải thiện kịch bản: Lặp nền với 02/04/14/30; đổi vị trí spawn. Nếu thật có người sau xe thì giữ làm ca che khuất, ghi rõ visibility.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Công viên/khu dân cư: ghế đá, thùng rác, bụi cây, cột đèn. Ngoài người chính ở đầu xe buýt còn có người thứ hai (nữ áo ba lỗ) đứng trên vỉa hè bên phải — ảnh hiếm có 2 người. Mặt đường khô, đêm.
- Nhận xét nhãn: Person #7 [759,187,53,187] vis 1,0 box sát — đúng. Person #3 sát. Bus sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đây là kiểu frame nên có nhiều hơn: nhiều người với ngoại hình khác nhau. Tăng số người đi bộ trong khung (≥3 người/frame ở một phần lô).

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Tường gạch bên phải, cầu cạn bên trái phía xa, trời tối, đường khô. Xe buýt gần (~5 m), người đi qua bánh sau. Chỉ có xe buýt và một người, không xe khác.
- Nhận xét nhãn: Box bus [139,39,656,298] sát; person sát. 1 đối tượng null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe con trước mặt; kéo xe buýt ra xa hơn và đặt hướng xe buýt quay đầu sang trái ở một nửa lô (hiện mọi ảnh đầu xe đều quay phải).

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Hàng rào gỗ, cây, mũi tên rẽ phải trên đường; mặt đường ướt phản chiếu nhẹ ánh đèn. Xe buýt rất gần (~5 m) và to. Người đi trước bánh trước.
- Nhận xét nhãn: Box bus [102,46,726,292] sát; person [530,205,52,163] sát. 26/28 null.
- Cần cải thiện kịch bản: Ánh sáng/độ ướt ổn hơn trung bình; giữ. Nhưng cần thêm hạt mưa và giảm độ sáng tổng (ảnh trông như đêm có sương, không như mưa).

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ có 3 cụm đèn đỏ, nhà phố gạch đỏ, có lớp sương nhẹ trên mặt đường. Xe buýt dừng giữa giao lộ, người đi giữa thân. Không có xe nào chờ đèn — không thật.
- Nhận xét nhãn: Box person hẹp [501,210,27,126] vì người nghiêng/đi ngang, mask vẫn sát. Bus sát. 4/6 null.
- Cần cải thiện kịch bản: Ở giao lộ nên có xe chờ đèn và người qua vạch; cân nhắc tạo người đi trên vạch qua đường thay vì giữa giao lộ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới đường trên cao/cầu cạn, nhà nhiều tầng, tối. Mặt đường xám, có sương nhẹ. Người ở đầu xe buýt. Không xe khác.
- Nhận xét nhãn: Box bus sát (nhãn chữ bị cắt ở mép trên nhưng box đúng). Person sát. 14/16 null.
- Cần cải thiện kịch bản: Dưới cầu cạn mưa ít rơi vào; vẫn ổn nhưng nên có thêm vị trí đường mở để thấy mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Phía sau là cầu cạn và nhà, cột đèn bên phải. Có xe con (car #4) bên trái bị xe buýt che một nửa, đèn pha bật. Người đi qua đuôi xe buýt. Mặt đường có vết ướt.
- Nhận xét nhãn: Car #4 [49,234,129,77] vis 0,58 — giữ, đánh dấu occluded. Car #2 [307,294,6,2] vis 0,001 (9 px) — lọc. Bus, person sát.
- Cần cải thiện kịch bản: Ca che khuất xe con tốt; giữ. Thêm biến thể người khuất một phần sau đuôi xe tương tự.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm/đường ngầm, đèn huỳnh quang trên trần, tường bê tông bên trái che đuôi xe buýt (bus vis 0,86). Tối, ánh sáng không đều. Không có mưa (trong hầm) — không đúng 'đêm mưa'.
- Nhận xét nhãn: Bus mask đã trừ phần tường che — tốt; person sát. 19/21 null.
- Cần cải thiện kịch bản: Như ảnh 08: loại vị trí trong hầm khỏi S-01 hoặc gán nhãn kịch bản riêng 'hầm tối'.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới đường ray trên cao, ghế đá và bụi cây bên trái, mặt kính cửa hàng bên phải. Mặt đường ướt phản chiếu rõ. Sáng nhất lô (độ sáng TB ~114), trông như hoàng hôn hơn là đêm mưa.
- Nhận xét nhãn: Box bus [159,51,683,282] sát; person sát. 1 xe null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ánh sáng không đúng mặt trời −8°; kiểm tra sun_altitude thật sự được áp dụng. Thêm người đi bộ trên vỉa hè có ghế đá.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ/hầm ngầm nhiều cột. Cột bê tông lớn che giữa thân xe buýt (bus vis 0,66). Người đứng trước cột, áo kaki tối trên nền cột tối — rất khó thấy (độ sáng TB ~51). Không mưa.
- Nhận xét nhãn: Box bus [109,59,628,274] bao cả hai phần nhìn thấy hai bên cột — đúng quy tắc 1 vật 1 box nhưng box chứa nhiều pixel cột. Person sát, vis 1,0. Đây là ca khó nên giữ.
- Cần cải thiện kịch bản: Giữ làm ca che khuất/tương phản thấp. Nhưng lại là trong nhà; đề xuất tạo ca tương tự ngoài trời (cột cầu, cây che) trong mưa.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối nhất nhóm ngoài trời (TB ~40): có vạch qua đường (zebra) ngay trước xe buýt, người đi trên vạch — hợp lý nhất lô. Xe con bên phải (car #6) bật đèn, bị đầu xe buýt che một nửa. Bùng binh bên phải. Đúng không khí đêm, nhưng vẫn không thấy mưa.
- Nhận xét nhãn: Car #6 [664,235,57,36] vis 0,46 — giữ, occluded. Car #2 [294,283,3,3] vis 0,002 — lọc. Bus vis 0,99, person sát.
- Cần cải thiện kịch bản: Ảnh tốt nhất về bối cảnh; nên sinh nhiều frame quanh các vạch qua đường như thế này thay vì đặt xe buýt ngẫu nhiên giữa đường.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường ray trên cao, nhà đá bên phải, mặt đường ướt có phản chiếu. Có xe rất xa phía trái (car #4) chỉ vài pixel. Người đi qua giữa thân xe.
- Nhận xét nhãn: Car #4 [113,230,9,4] vis 1,0 nhưng chỉ 27 px — dưới ngưỡng 20×20, lọc. Bus, person sát.
- Cần cải thiện kịch bản: Nền dưới đường ray lặp với 20, 23; giảm số frame tại cùng khu vực.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối (TB ~31), tường đen bên trái che đuôi xe buýt (bus vis 0,80). Người áo kaki gần như hoà vào xe buýt, chỉ chân được đèn pha chiếu sáng. Mặt đường ướt có phản chiếu. Gần với 'đêm' nhất nhưng thiếu mưa.
- Nhận xét nhãn: Person [383,209,29,131] box sát, vis 1,0 dù mắt khó thấy — nên giữ làm ca khó (tương phản thấp). Bus mask đã trừ tường.
- Cần cải thiện kịch bản: Giữ làm ca khó. Thêm quần áo sẫm/sáng khác nhau và áo phản quang để có dải tương phản đa dạng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố nhà cao tầng. Người chính đã ra khỏi đầu xe buýt; có người thứ hai (person #29, áo đỏ caro) trên vỉa hè bên phải. Đường khô, đêm, không mưa.
- Nhận xét nhãn: Person #29 [904,207,40,92] vis 1,0 — đủ lớn, giữ. Person #3, bus sát. 35/38 null.
- Cần cải thiện kịch bản: Frame có 2 người như thế này nên tăng tỉ lệ; thêm xe chạy trên làn đối diện.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ, đèn tín hiệu và cây bên trái, cột đèn trắng bên phải đứng trước đầu xe buýt. Người đi qua bánh sau. Đường khô, đêm.
- Nhận xét nhãn: Bus vis 0,98, mask trừ cột trắng — đúng. Person sát. 10/12 null.
- Cần cải thiện kịch bản: Như các ảnh giao lộ khác: cần xe chờ đèn và người trên vạch; đa dạng hướng đi người.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lại nền tường đá + cột đèn (lặp với 04, 14, 15). Tường đá bên phải bị đèn pha xe ẩn chiếu loá. Người ở gần đầu xe buýt. Mặt đường có sương nhẹ.
- Nhận xét nhãn: Car #2 [295,278,81,11] vis 0,09 dải dưới gầm — lọc. Bus, person sát. 34/37 null.
- Cần cải thiện kịch bản: Nền lặp nhiều nhất lô; giới hạn số frame/vị trí, đổi spawn point.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Không có mưa thấy được.** Cả 30 ảnh không có vệt mưa; chỉ ~10 ảnh có mặt đường ướt/phản chiếu (02, 07, 08, 13, 18, 21, 23, 26, 27…), số còn lại khô. 3 ảnh nằm trong hầm/bãi ngầm (08, 22, 24) nơi mưa không có ý nghĩa. Độ sáng TB phần lớn 70–115/255, trông như chạng vạng sáng chứ không phải đêm mưa (chỉ 24, 25, 27 thật sự tối).
  2. **Thiếu đa dạng đối tượng.** Cả 30 ảnh dùng **cùng một mẫu người đi bộ** (bộ đồ kaki, tóc đen) và cùng một xe buýt Fuso Rosa luôn quay đầu sang phải; người luôn đi giữa khung trước thân xe. Chỉ 2/30 ảnh có người thứ hai trong khung (16, 28), không ảnh nào có trẻ em.
  3. **Mật độ và khoảng cách sai kịch bản.** Danh sách nhãn có tới 40+ đối tượng nhưng hầu hết bbox null; chỉ 6/30 ảnh thấy rõ xe con trong khung (04, 07, 13, 14, 21, 25), không ảnh nào có "xe con phía trước" như S-01. Xe buýt chỉ cách khoảng 5–8 m (ước từ chiều cao người 113–163 px, f = 480 px) thay vì 10–12 m. Nền lặp lại: đoạn tường đá + cây thông xuất hiện ở 02, 04, 14, 15, 30; dưới đường ray trên cao ở 20, 23, 26.
- Nhận xét nhãn chung: box/mask bus và person sát vật, mask đã trừ đúng phần bị cây/cột/tường che. Cần **lọc** các car có visibility < 0,1 hoặc box < 20 px (05 car#4, 08 car#2, 13 car#2, 21 car#2, 25 car#2, 26 car#4, 30 car#2) và cân nhắc car#7 ở 07, car#17 ở 13. Box bus luôn rộng thêm do gương chiếu hậu. Cần kiểm tra các vệt tối dưới gầm xe ở 02, 15 và vật đỏ ở 05 có phải đối tượng thiếu nhãn.
- Tình huống còn thiếu: người khuất sau xe buýt rồi ló ra một phần (visibility 0,2–0,6) — đây là mục tiêu chính của S-01 nhưng gần như không có; trẻ em; nhiều người cùng băng qua; người đi từ phải sang trái; người mặc áo sáng/áo mưa/cầm ô; xe con phía trước và xe làn đối diện có đèn pha gây loá; mưa thật với vũng nước, giọt nước trên kính; xe buýt đậu dọc lề (không chỉ nằm ngang đường); ban ngày mưa để đối chiếu.
- Đề xuất kịch bản cho lần chạy sau:
  - Thời tiết: `precipitation` 42 → 70–90, `precipitation_deposits` ≥ 60, `wetness` ≥ 70, `sun_altitude_angle` −8 → −15 cho một nửa lô; loại spawn point trong hầm/dưới cầu cạn khỏi S-01.
  - Xe buýt: giữ khoảng cách 10–12 m và kiểm tra sau spawn (loại frame lệch); random hướng đầu xe trái/phải và góc 0–30°; thêm biến thể xe buýt đậu dọc lề.
  - Người đi bộ: random blueprint `walker.pedestrian.*` (≥ 10 mẫu, gồm trẻ em), random hướng đi; 50% frame có 1–2 người khuất sau xe buýt ở các pha ló ra (0 %, 30 %, 60 %, 100 %).
  - Giao thông: bật Traffic Manager, spawn 40 xe / 20 người trong bán kính ~80 m quanh ego, bắt buộc 1 xe con phía trước 15–25 m; ở giao lộ cho xe chờ đèn.
  - Đa dạng nền: ≤ 3 frame / spawn point, ≥ 15 spawn point khác nhau, ưu tiên gần vạch qua đường như ảnh 25.
  - Nhãn: tự động lọc đối tượng visibility < 0,1 hoặc box < 20 px, đánh dấu `occluded` khi visibility < 0,7.
