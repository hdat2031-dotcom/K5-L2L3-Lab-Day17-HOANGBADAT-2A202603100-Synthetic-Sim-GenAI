# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh phố chập tối, mặt đường hơi bóng nhưng không thấy hạt mưa, vũng nước hay sương mù như yêu cầu S-01 (mưa 42, sương 12). Xe buýt Mitsubishi Fuso Rosa chắn ngang cả hai làn vạch vàng đôi, người đi bộ (`person #3`) bước ngang ngay phía trước thân xe buýt, không bị che khuất. Đường hoàn toàn vắng, không thấy xe con nào khác dù kịch bản ghi tối đa 40 xe và 20 người.
- Nhận xét nhãn: Box và mask của `bus #1` (`579×242 px`, `vis=0.99`) và `person #3` (`42×128 px`, `vis=1.00`) ôm sát vật thể, không sót đối tượng nào nhìn thấy. 14 đối tượng khác trong `objects.json` bị che hoàn toàn (`vis=0.0`, `bbox=null`) nên không vẽ box là hợp lý.
- Cần cải thiện kịch bản: Tăng hiệu ứng mưa nhìn thấy được (`precipitation` lên 60–75, thêm `wetness`/`puddles` trên mặt đường), bổ sung xe con chạy cùng/ngược chiều trong tầm nhìn và thay đổi vị trí để có các frame người đi bộ mới ló ra từ sau đầu/đuôi xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường hẹp kẹp tường gạch cao bên phải, ánh sáng tối hơn ảnh 01, mặt đường bóng nhẹ nhưng vẫn không thấy mưa rơi. Lỗi vật lý nghiêm trọng: một cây xanh bên lề trái mọc xuyên thẳng qua phần thân giữa–đuôi của xe buýt, đồng thời bánh sau xe buýt chèn sát lên vỉa hè. `person #3` (cùng mẫu nhân vật kaki) đi trước gần đầu xe, không có xe khác hiện diện dù `objects.json` có 39 vật thể bị khuất/ngoài khung.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.94`) bị khoét đúng phần thân cây và tán lá xuyên qua, box vẫn bao toàn bộ xe; `person #3` (`vis=1.00`) sát vật. Do lỗi xuyên vật thể phi thực tế, frame này không nên đưa vào tập huấn luyện.
- Cần cải thiện kịch bản: Thêm bước kiểm tra va chạm (collision check) và bề rộng lòng đường trước khi spawn xe buýt nằm ngang; loại bỏ các đoạn đường quá hẹp có cây/tường sát mép đường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Khu vực gần ngã tư rộng có đèn tín hiệu ở xa bên phải. Xe buýt nằm chắn ngang vạch vàng đôi, vị trí đỡ gượng hơn đường hẹp nhưng vẫn vắng tanh không có ô tô hay người đi bộ nào khác. Mặt đường chỉ hơi phản chiếu ánh đèn, không thấy mưa rơi rõ như S-01. `person #3` lặp lại cùng trang phục và góc đi ngang trước giữa xe.
- Nhận xét nhãn: `bus #1` (`569×240 px`, `vis=0.99`, bao cả gương chiếu hậu phải) và `person #3` (`40×120 px`, `vis=1.00`) có mask và box rất chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa ngoại hình người đi bộ (quần áo tối/sáng, mang ô/áo mưa, trẻ em/người lớn) và cho xe con lưu thông ở các làn giao cắt để đúng mật độ S-01.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường tối có cây lớn bên trái và tường gạch bên phải; đuôi xe buýt cắm lên vỉa hè gần sát thân cây. `person #3` đứng sát lề trái ngay trước bánh sau trong vùng bóng tối nên độ tương phản thấp. Điểm tích cực là có thêm một xe con tối màu (`car #16`) ở làn bên phải. Không thấy hạt mưa hay sương mù rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.93`, góc trên trái bị tán lá che nhẹ), `person #3` (`vis=1.00`) và `car #16` (`129×39 px`, `vis=1.00`) đều bám sát vật thể, không bị sót nhãn.
- Cần cải thiện kịch bản: Giới hạn vị trí spawn xe buýt trong phạm vi lòng đường (tránh leo vỉa hè sát cây), tăng ánh sáng đèn pha xe gắn camera để người đứng vùng tối vẫn có chi tiết thực tế hơn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt nằm quá gần camera (`713×316 px`), chắn gần kín khung hình; đầu xe buýt áp sát và chạm vào chậu hoa trên vỉa hè bên phải. `person #3` đi ngay trước giữa xe (`vis=1.00`). Mặt đường gần như khô/bóng nhẹ, không thấy mưa. Ở nền xa bên phải sau đầu xe buýt có một xe đỏ nhỏ lấp ló.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. Tuy nhiên `car #4` (`77×5 px`, `vis=0.01`) chỉ là một vệt mỏng 5 px dưới gầm xe buýt — mắt thường không thể nhận ra là ô tô, cần lọc bỏ để tránh nhiễu. Vật giống xe đỏ ở xa bên phải không có nhãn (có thể là prop tĩnh hoặc nằm ngoài danh sách actor).
- Cần cải thiện kịch bản: Giữ khoảng cách camera–xe buýt linh hoạt hơn (10–18 m thay vì quá sát), kiểm tra khoảng trống hai bên lề để đầu xe không đâm vào chậu hoa, và áp dụng bộ lọc nhãn `min_visible >= 0.15` (hoặc `min_area`) khi xuất dữ liệu.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường hai chiều khá vắng, có tường cao bên trái và nhà dân bên phải. Xe buýt chắn ngang gần như vuông góc với đường, `person #3` bước ngang gần bánh trước (`vis=1.00`). Bố cục lặp lại rất giống ảnh 01 và 03; mặt đường không có vũng nước hay hiệu ứng mưa rõ rệt, không có ô tô con nào.
- Nhận xét nhãn: `bus #1` (`628×255 px`, `vis=0.98`) và `person #3` (`44×138 px`, `vis=1.00`) có box và mask sát vật, sạch, không có nhãn thừa hay thiếu.
- Cần cải thiện kịch bản: Thay đổi góc lệch của xe buýt (không luôn vuông góc 90°, ví dụ đỗ xéo 20°–60° hoặc đang rẽ) và thêm 2–4 xe con chạy ở làn bên cạnh/ngược chiều.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường có dải phân cách xám bên trái; phần đuôi xe buýt đè gác ngang qua dải phân cách trông rất thiếu tự nhiên. Có thêm một xe con tối màu (`car #12`) ở làn bên trái và ánh đèn phanh đỏ của một xe bị che gần hết sau gầm xe buýt (`car #7`). `person #3` vẫn đi trước thân xe (`vis=1.00`). Vẫn thiếu hiệu ứng mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`207×71 px`, `vis=0.94`, cắt nhẹ mép trái) đều sát vật. Riêng `car #7` (`82×18 px`, `vis=0.18`) chỉ lộ gầm/bánh xe dưới thân xe buýt — mức che khuất quá cao, nên lọc bỏ hoặc đánh dấu `ignore` để tránh làm mô hình học nhầm vệt gầm xe.
- Cần cải thiện kịch bản: Không đặt xe buýt đè lên dải phân cách cứng; lọc bỏ các box có `visibility < 0.20` hoặc chiều cao dưới 20 px, đồng thời đặt xe con phía sau ở vị trí lộ rõ một phần đầu/đuôi thay vì chỉ lộ gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Khung cảnh nằm hẳn bên trong đường hầm bê tông, trần thấp, tường gạch trắng bên phải và cột trụ bên trái. Xe buýt nằm chắn ngang kín lối đi trong hầm, đuôi xe áp sát cột trụ — tình huống cực kỳ phi thực tế và sai bối cảnh "đêm mưa ngoài trời" của S-01 (trong hầm không có trời mưa). `person #3` đứng sát mép trái gần bánh sau.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. Tuy nhiên có nhãn nhiễu `car #2` (`38×9 px`, `vis=0.03`) chỉ là vệt nhỏ xíu dưới gầm đuôi xe buýt bên trái chân người — không thể nhận diện bằng mắt thường, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Loại các waypoint trong đường hầm khỏi danh sách điểm spawn cho kịch bản mưa đêm; bổ sung quy tắc lọc box có `visibility < 0.15` hoặc `min(w, h) < 15 px`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố hơi cong trước tòa nhà trắng sáng đèn bên phải, ánh sáng môi trường khá đều. Xe buýt chắn ngang đường, đầu xe sát vỉa hè phải; `person #3` (cùng mẫu nhân vật) đi gần bánh trước (`vis=1.00`). Đường không có xe con khác, không thấy hạt mưa hay vũng nước.
- Nhận xét nhãn: `bus #1` (`614×275 px`, `vis=0.99`) và `person #3` (`43×133 px`, `vis=1.00`) bám sát mask, sạch, không sót đối tượng.
- Cần cải thiện kịch bản: Thêm xe đang di chuyển ở làn kế bên và tạo đa dạng trạng thái người đi bộ (đang chạy, đi theo nhóm 2–3 người, hoặc ló ra từ sau mũi xe buýt).

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư rất tối, ít đèn đường; đầu xe buýt cắm sâu lên vỉa hè/bãi cỏ bên phải trông bất hợp lý. `person #3` đứng bên trái trước bánh sau, trang phục tối hòa lẫn nhẹ vào bóng tối thân xe. Không thấy mưa rơi và không có phương tiện nào khác.
- Nhận xét nhãn: `bus #1` (`604×255 px`, `vis=0.98`) và `person #3` (`45×129 px`, `vis=1.00`) có box và mask chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra ranh giới làn đường để đầu/đuôi xe buýt không tràn lên cỏ/vỉa hè; bật đèn pha xe gắn camera chiếu sáng mặt đường và người đi bộ giống điều kiện lái xe đêm thực tế.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường hơi cong có tường gạch nâu và cây lá vàng bên phải. Xe buýt chắn ngang đường, `person #3` đi ngang trước giữa thân xe (`vis=1.00`). Cảnh quá vắng (chỉ có 1 xe buýt và 1 người), mặt đường chỉ bóng nhẹ chứ không thấy mưa hay sương mù như S-01.
- Nhận xét nhãn: `bus #1` (`544×239 px`, `vis=0.99`) và `person #3` (`38×115 px`, `vis=1.00`) sát vật, không có nhãn rác hay thiếu nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm mật độ phương tiện và người đi bộ trên vỉa hè, tăng cường hiệu ứng mưa rơi (`precipitation`, vệt nước) để khớp thông số thời tiết.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố có khu chung cư sáng đèn bên phải, xe buýt đặt rất gần camera (`680×302 px`) chiếm gần hết chiều ngang ảnh. `person #3` đứng ngay trước bánh sau bên trái (`vis=1.00`). Dù có tới 34 vật thể trong `objects.json` nhưng tất cả đều bị che khuất/ngoài tầm nên khung hình vẫn trống trải; không thấy mưa rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`52×146 px`, `vis=1.00`) có box và mask rất sát, sạch.
- Cần cải thiện kịch bản: Mở rộng khoảng cách camera–xe buýt (12–20 m) ở một phần frame để thấy thêm bối cảnh giao thông xung quanh thay vì để xe buýt choán gần kín khung hình.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường kẹp tường gạch bên phải (giống ảnh 02); đầu xe buýt chĩa thẳng vào tường gạch ở cự ly rất gần với đèn pha rọi chói lên tường, trông như sắp đâm tường. `person #3` ở giữa đường (`vis=1.00`). Phía sau đuôi xe buýt bên trái ló ra một góc đầu xe con bật đèn (`car #17`). Vẫn không thấy mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. `car #17` (`23×29 px`, `vis=0.27`) lộ rõ đèn pha và góc đầu xe nên có thể giữ làm ca che khuất khó. Riêng `car #2` (`80×6 px`, `vis=0.03`) chỉ là vệt mỏng dưới gầm đuôi xe buýt — nên lọc bỏ.
- Cần cải thiện kịch bản: Không đặt xe buýt vuông góc hướng thẳng vào tường chắn sát lề; lọc bỏ các nhãn `car` có `visibility < 0.15` hoặc chiều cao dưới 15 px.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Khu vực gần tường gạch tương tự ảnh 04; xe buýt chắn ngang đường, `person #3` đi ngang trước nửa sau thân xe (`vis=1.00`). Có một xe con màu đỏ tối (`car #14`) ở làn bên phải giúp khung cảnh có thêm phương tiện đúng tinh thần S-01. Tuy nhiên vẫn thiếu hiệu ứng mưa rơi và sự đa dạng của người đi bộ.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`181×59 px`, `vis=0.97`, cắt nhẹ mép phải) đều có box và mask sát vật, không sót hay thừa nhãn.
- Cần cải thiện kịch bản: Giữ tỷ lệ khung hình có nhiều phương tiện tương tác như ảnh này nhưng đổi góc xe buýt (đang đỗ hoặc rẽ) và thêm hiệu ứng mưa/phản chiếu ướt rõ hơn.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lặp lại bối cảnh đường kẹp tường gạch cao bên phải và tường thấp bên trái (rất giống ảnh 02 và 13). Mặt đường có vệt phản chiếu ánh đèn khá rõ nhưng vẫn không thấy hạt mưa. `person #3` đứng sát đầu xe buýt bên phải (`vis=1.00`). Dù có 41 vật thể bị khuất (`hid=41`), ảnh vẫn chỉ thấy xe buýt và 1 người.
- Nhận xét nhãn: `bus #1` (`564×230 px`, `vis=0.98`) và `person #3` (`38×122 px`, `vis=1.00`) có nhãn bám sát vật thể, không thiếu nhãn.
- Cần cải thiện kịch bản: Phân bố điểm spawn đồng đều hơn trên nhiều tuyến phố khác nhau của bản đồ (hoặc dùng thêm Town05/Town10HD) để tránh lặp lại liên tục đoạn đường tường gạch.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Một trong chỉ 2 ảnh hiếm hoi trong lô có thêm người đi bộ thứ hai (`person #7`, nữ áo xanh đứng trên vỉa hè bên phải gần ghế đá), bên cạnh `person #3` đi gần bánh trước xe buýt. Đầu xe buýt nằm sát vỉa hè phải. Tuy nhiên vẫn không có ô tô con nào khác và không thấy hạt mưa rơi.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`53×187 px`, `vis=1.00`) đều bám rất sát đường viền vật thể, phân tách instance tốt, không sót đối tượng.
- Cần cải thiện kịch bản: Nhân rộng mật độ người đi bộ trên vỉa hè và băng qua đường như ảnh này (2–5 người/frame) nhưng thêm tình huống người bị xe buýt che một phần thân thay vì đều lộ 100%.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường hai chiều có tường gạch đỏ bên phải, cầu vượt xa bên trái. Xe buýt đặt gần (`656×298 px`) chắn ngang làn, `person #3` đi ngay trước bánh sau bên trái (`vis=1.00`). Đường gần như vắng hoàn toàn (chỉ 1 vật bị khuất), mặt đường bóng nhẹ, không thấy mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`53×148 px`, `vis=1.00`) có box và mask chính xác, sát vật.
- Cần cải thiện kịch bản: Tăng số lượng xe lưu thông xung quanh vị trí ego-vehicle (spawn có kiểm soát quanh bán kính 30–50 m) thay vì thả ngẫu nhiên toàn bản đồ khiến cảnh bị trống.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có hàng rào gỗ trắng và cây xanh bên phải. Xe buýt ở rất gần (`726×292 px`), choán gần hết khung hình, đầu xe sát vỉa hè phải. `person #3` bước ngang gần bánh trước (`vis=1.00`). Vẫn lặp lại đúng mẫu xe buýt, đúng nhân vật, vắng xe con và không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`52×163 px`, `vis=1.00`) bám sát mask, sạch sẽ.
- Cần cải thiện kịch bản: Đa dạng hóa chủng loại/màu sắc xe buýt (không chỉ 1 mẫu Fuso Rosa trắng–xanh) và cho xe buýt ở nhiều khoảng cách khác nhau (8–25 m).

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giữa giao lộ rộng có đèn tín hiệu màu đỏ hai bên và nhà gạch nâu. Vị trí xe buýt nằm ngang giữa ngã tư hợp lý hơn các đoạn đường hẹp. `person #3` xoay ngang thân (`27×126 px`) trước giữa xe (`vis=1.00`). Mặt đường có phản chiếu ánh đèn nhẹ nhưng vẫn thiếu hạt mưa và hoàn toàn không có xe khác tại giao lộ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không sót hay thừa nhãn.
- Cần cải thiện kịch bản: Ưu tiên các giao lộ rộng như ảnh này cho kịch bản xe buýt cắt ngang, đồng thời thêm xe dừng chờ đèn đỏ ở các nhánh đường giao cắt và tăng mưa/phản chiếu.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Khu vực dưới gầm cầu vượt có các trụ bê tông lớn. Đầu xe buýt nằm áp sát ngay trụ cầu bê tông bên phải, gương chiếu hậu phải gần như chạm/khuất vào trụ cầu trông phi thực tế. `person #3` đi gần bánh trước (`vis=1.00`). Dưới gầm cầu ánh sáng khá sáng nhưng không có mưa và không có xe con khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật; đáng chú ý phần gương chiếu hậu phải của xe buýt tách nhẹ phía sau trụ cầu vẫn được gộp đúng vào box `bus #1`.
- Cần cải thiện kịch bản: Giữ khoảng cách an toàn tối thiểu (ví dụ >= 1,5 m) từ đầu/đuôi xe buýt tới trụ cầu và vật cản cố định; tránh spawn quá nhiều ở dưới gầm cầu nơi che mất hiệu ứng mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư rộng có đèn giao thông phía sau, có 1 xe con tối màu (`car #4`) bật đèn pha ở làn bên trái, bị đuôi xe buýt che một phần bên phải — tạo tình huống che khuất tự nhiên hơn. `person #3` đi trước đuôi xe buýt (`vis=1.00`). Vẫn thiếu hiệu ứng mưa rơi rõ rệt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`129×77 px`, `vis=0.58`) bám sát và nên giữ (kể cả `car #4` bị che gần một nửa). Tuy nhiên có nhãn rác `car #2` (`6×2 px`, `vis=0.00`) nằm dưới gầm xe buýt cạnh chân người — hoàn toàn vô hình bằng mắt thường, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng lọc hậu kỳ loại toàn bộ nhãn có `visibility < 0.10` hoặc diện tích dưới `400 px²`; đồng thời giữ các kịch bản giao lộ có xe con tương tác như ảnh này và thêm mưa.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lặp lại bối cảnh trong đường hầm (giống ảnh 08), xe buýt chắn ngang hầm và phần đuôi bị cột bê tông lớn bên trái che mất một mảng (`vis=0.86`). Tình huống xe buýt xoay ngang trong hầm là phi thực tế và không có mưa đêm ngoài trời theo S-01. `person #3` đi gần bánh trước (`vis=1.00`).
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.86`) cắt rất chuẩn theo cạnh xiên của cột bê tông, `person #3` (`vis=1.00`) sát vật, không thiếu nhãn. Tuy nhiên toàn bộ frame kém thực tế về mặt ngữ cảnh.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm khỏi tập điểm lấy mẫu cho kịch bản S-01; nếu muốn tạo ca che khuất cho xe buýt, nên dùng xe tải/biển báo/cây ngoài trời ở vị trí hợp lý.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn phố dưới gầm cầu có ghế đá bên trái và cửa kính bên phải (gần giống khu vực ảnh 20). Xe buýt chắn ngang đường, đầu xe sát vỉa hè phải, `person #3` đi trước giữa thân xe (`vis=1.00`). Không có xe con khác và không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`683×282 px`, `vis=0.98`) và `person #3` (`49×153 px`, `vis=1.00`) có box và mask chính xác, sạch.
- Cần cải thiện kịch bản: Giảm tần suất các góc chụp lặp lại dưới gầm cầu, bổ sung thêm người đi bộ sang đường theo nhiều hướng (trái sang phải, phải sang trái, đi chéo) và thêm xe cộ xung quanh.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi sinh dữ liệu nghiêm trọng nhất trong cả lô: bên trong đường hầm, một trụ bê tông lớn đâm xuyên thẳng qua giữa thân xe buýt, tách xe thành hai phần rời nhau. Đồng thời `person #3` đứng sát trước mặt tối của trụ bê tông nên gần như chìm hẳn vào bóng đen, cực kỳ khó nhìn bằng mắt thường. Sai cả về vật lý lẫn bối cảnh mưa ngoài trời.
- Nhận xét nhãn: `bus #1` (`vis=0.66`) có mask bị tách đôi bởi cột và box bao trùm cả phần cột ở giữa; `person #3` (`vis=1.00`) bám sát người nhưng ảnh gốc quá tối. Frame này bị lỗi xuyên vật thể nặng, cần loại bỏ hoàn toàn khỏi tập dữ liệu.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm 3D (bounding volume overlap) giữa xe buýt với toàn bộ vật thể tĩnh (cột, tường, cây) trước khi ghi frame, và loại trừ đường hầm khỏi kịch bản S-01.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ có vạch kẻ người đi bộ (zebra crossing) — bối cảnh hợp lý nhất trong lô cho hành vi sang đường, có thêm xe con đỏ (`car #6`) ló ra phía sau đầu xe buýt bên phải. Tuy nhiên khung hình rất tối (thiếu đèn đường), `person #3` gần như tối đen trên nền bánh xe buýt, độ tương phản kém; không thấy hạt mưa rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`57×36 px`, `vis=0.46`) đều sát vật và nên giữ. Tuy nhiên có nhãn rác `car #2` (`3×3 px`, `vis=0.00`) cạnh bánh sau xe buýt hoàn toàn không nhìn thấy — bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Ưu tiên spawn tại các vị trí có vạch qua đường như ảnh này, bật đèn pha/đèn đường vừa đủ để người đi bộ không bị mất chi tiết trong bóng tối, và lọc bỏ mọi box diện tích siêu nhỏ (`< 400 px²`) hoặc `vis < 0.10`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lặp lại bối cảnh dưới gầm cầu vượt (rất giống ảnh 20 và 23). Xe buýt chắn ngang đường, `person #3` bước trước giữa thân xe (`vis=1.00`). Ở rất xa bên trái dưới gầm cầu có một chấm siêu nhỏ (`car #4`). Vẫn không thấy mưa rơi rõ rệt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. Riêng `car #4` (`9×4 px`, `vis=1.00`) chỉ rộng 9 px, cao 4 px (36 px²) — quá nhỏ để nhận diện là ô tô, cần lọc bỏ theo ngưỡng kích thước tối thiểu (ví dụ 20×20 px).
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `min_area_px2` cho các đối tượng ở quá xa, đồng thời giảm trùng lặp góc máy dưới gầm cầu và thêm xe ở cự ly gần–trung bình (15–35 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn đường cực kỳ tối kẹp giữa tường cao hai bên (cửa hầm); đuôi xe buýt bị tường bên trái cắt/che mất khoảng 20% (hoặc đâm sát vào tường) và đầu xe áp sát tường bên phải. `person #3` đứng sát góc tối bên trái ngay cạnh tường và bánh sau, gần như hòa lẫn vào bóng đen. Không thấy mưa và không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) và `person #3` (`29×131 px`, `vis=1.00`) có box và mask sát vật. Tuy `person #3` có `vis=1.00` nhưng độ sáng quá thấp khiến người gần như tàng hình trong ảnh RGB — nếu giữ sẽ là ca cực khó về ánh sáng.
- Cần cải thiện kịch bản: Loại bỏ các đoạn đường kẹp tường quá hẹp khiến xe buýt bị kẹt/cắt hai đầu; tăng nguồn sáng đèn pha xe ego và đèn đường trong điều kiện mặt trời `-8°`.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Khu phố có tòa nhà chung cư sáng đèn bên phải (lặp lại khu vực ảnh 12). Điểm cộng hiếm hoi: có thêm người đi bộ thứ hai (`person #29`, nam mặc áo sơ mi ca-rô đứng trên vỉa hè bên phải) bên cạnh `person #3` bước sát đầu xe buýt. Tuy nhiên vẫn không có xe con nào hiện diện dù `hid=35`, và không thấy mưa rơi.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.98`), `person #3` (`53×152 px`, `vis=1.00`) và `person #29` (`40×92 px`, `vis=1.00`) đều có box và mask bám rất sát, không sót hay thừa nhãn.
- Cần cải thiện kịch bản: Duy trì nhiều người đi bộ với ngoại hình khác nhau như ảnh này, bổ sung người đi bộ bị xe buýt che khuất một phần và thêm xe con chạy trong khung hình.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có đèn tín hiệu ở xa và dải phân cách bên trái; xe buýt chắn ngang đường, đầu xe sát cột đèn tín hiệu bên phải. `person #3` đi ngang ngay trước bánh sau (`vis=1.00`). Đường vắng tanh không có xe khác, mặt đường chỉ hơi bóng mờ, không thấy hạt mưa hay sương mù.
- Nhận xét nhãn: `bus #1` (`598×245 px`, `vis=0.98`) và `person #3` (`40×131 px`, `vis=1.00`) có box và mask sát vật, sạch sẽ.
- Cần cải thiện kịch bản: Giữ khoảng trống giữa đầu xe buýt với cột đèn, thêm xe con dừng/chạy ở làn giao cắt và tăng cường hiệu ứng thời tiết mưa + sương mù.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đoạn đường kẹp tường gạch cao bên phải (giống ảnh 02, 13, 15); đầu xe buýt chĩa sát vào tường gạch với đèn pha rọi chói lên mặt tường. `person #3` đi ngang gần bánh trước (`vis=1.00`). Dưới gầm đuôi xe buýt ló ra một vệt mảnh của xe con phía sau (`car #2`). Không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật. Riêng `car #2` (`81×11 px`, `vis=0.09`) chỉ lộ 9% dưới gầm xe buýt — mắt thường gần như không nhận diện được là ô tô, cần lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ đoạn đường tường gạch hẹp làm lặp nền và gây lỗi đầu xe đâm tường; áp dụng bộ lọc loại nhãn `visibility < 0.15` hoặc chiều cao dưới 15 px.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Thiếu đa dạng nghiêm trọng về bố cục, phương tiện và người đi bộ (lệch với S-01):** Toàn bộ 30/30 ảnh đều chỉ dùng đúng 1 mẫu xe buýt (Mitsubishi Fuso Rosa trắng–xanh chữ CARLA) nằm gần như vuông góc 90° ở cự ly gần, và 30/30 ảnh có đúng 1 mẫu nhân vật chính `person #3` mặc bộ đồ kaki giống hệt nhau, luôn đứng trước xe buýt với `visibility = 1.00` (không có ảnh nào người bị xe buýt che một phần hoặc ló ra từ sau xe). Mật độ thực tế rất thưa (chỉ 2/30 ảnh có thêm người đi bộ thứ 2; phần lớn ảnh không thấy ô tô con nào dù `objects.json` ghi nhiều actor bị khuất ngoài tầm nhìn), đồng thời bối cảnh Town03 lặp đi lặp lại (đường tường gạch: 02, 13, 15, 30; đường hầm: 08, 22, 24, 27; gầm cầu vượt: 20, 23, 26).
  2. **Lỗi vật lý khi spawn xe buýt chắn ngang đường:** Không có kiểm tra va chạm và bề rộng đường nên nhiều ảnh bị lỗi xuyên vật thể nghiêm trọng — cột bê tông đâm xuyên giữa thân xe buýt (`ba18d40f.png`), cây xanh mọc xuyên thân xe (`097fbf54.png`), xe buýt chắn ngang trong đường hầm (`40394169`, `aa16401a`, `ba18d40f`, `dc597ecd`), đầu xe chĩa sát tường gạch (`659549ba`, `f49a4e3a`) hoặc leo lên vỉa hè/dải phân cách/chậu hoa (`2b359456`, `3c3a5540`, `506e3c94`).
  3. **Thời tiết chưa đạt "đêm mưa" và tồn tại nhiều nhãn nhiễu từ vật thể bị che nặng/quá nhỏ:** Dù kịch bản đặt mưa 42, sương 12, ảnh thực tế không thấy giọt mưa, vũng nước rõ hay nước đọng kính lái (4 ảnh thậm chí ở trong hầm kín); một số ảnh lại quá tối (`ba18d40f`, `cac46a37`, `dc597ecd`) khiến người đi bộ chìm vào bóng tối. Về nhãn, 8/30 ảnh chứa box `car` bị che tới 82%–100% dưới gầm xe buýt hoặc quá bé (`2b359456` 77×5 `v=0.01`, `3c3a5540` 82×18 `v=0.18`, `40394169` 38×9 `v=0.03`, `659549ba` 80×6 `v=0.03`, `a3cc7d29` 6×2 `v=0.00`, `cac46a37` 3×3 `v=0.00`, `d5f2d73a` 9×4 `v=1.00`, `f49a4e3a` 81×11 `v=0.09`), gây nhiễu nếu đưa thẳng vào huấn luyện.

- Tình huống còn thiếu:
  - **Người đi bộ bị che khuất một phần / bất ngờ ló ra từ sau xe buýt đang đỗ** (đặc biệt là trẻ em, người mặc áo mưa hoặc cầm ô) — đây mới là ca nguy hiểm thực sự cần huấn luyện, còn lô hiện tại 100% người đều lộ rõ phía trước xe buýt.
  - **Mưa lớn thực sự vào ban đêm** với hạt mưa, mặt đường ướt phản chiếu mạnh ánh đèn pha/đèn hậu/đèn đường, nước đọng kính lái hoặc ngược sáng/sương mù dày làm giảm tầm nhìn.
  - **Bối cảnh đường phố Việt Nam và giao thông hỗn hợp đông đúc:** ngõ hẹp có ô tô đỗ hai bên và người đi bộ, giờ tan tầm đông nhiều xe buýt–ô tô–xe máy–người đi bộ chen chúc, đa dạng loại xe buýt/ô tô/trang phục.
  - **Đa dạng góc tiếp cận và khoảng cách:** xe buýt đỗ song song sát lề, đang rẽ ở ngã tư, hoặc ở cự ly xa hơn (15–30 m) thay vì luôn chắn vuông góc ở ~10 m.

- Đề xuất kịch bản cho lần chạy sau:
  - **Sửa logic spawn và chọn bản đồ:** Thêm kiểm tra va chạm 3D (bounding box clearance >= 1,5 m) với tường, cột, cây và vỉa hè; loại bỏ waypoint trong đường hầm/đường quá hẹp; chạy trên nhiều bản đồ (`Town03`, `Town05`, `Town10HD`) và ưu tiên các giao lộ có vạch qua đường.
  - **Tăng tính thực tế của kịch bản xe buýt – người đi bộ:** Đa dạng góc đặt xe buýt (đỗ sát lề 0°–15°, rẽ 30°–60°, cắt ngang 75°–90°) ở khoảng cách 8–22 m; thay đổi nhiều blueprint người đi bộ (kể cả trẻ em, đa dạng trang phục) và tạo chuỗi frame từ lúc người bị xe buýt che 50%–70% đến khi bước hẳn ra ngoài.
  - **Cải thiện thời tiết, ánh sáng và mật độ giao thông:** Tăng `precipitation` lên 65–85, `precipitation_deposits` (vũng nước) 50–80, `fog_density` 20–40; bật đèn pha xe ego và đèn xe buýt/ô tô; spawn có chủ đích 3–6 xe con và 3–8 người đi bộ trong bán kính 40 m quanh camera.
  - **Hậu xử lý lọc nhãn tự động:** Áp dụng lọc trước khi huấn luyện với ngưỡng `min_area_px2 >= 400` (tương đương ~20×20 px ở 960×540) và `min_visible >= 0.15` cho lớp `car`/`bus` (và giữ ngưỡng thấp hơn một chút hoặc kiểm duyệt tay cho `person` bị che khuất có chủ đích), đồng thời loại tự động các frame phát hiện va chạm actor–static.
