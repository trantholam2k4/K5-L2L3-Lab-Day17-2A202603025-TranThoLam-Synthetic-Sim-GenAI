# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh buổi tối dưới ánh đèn đường, mặt đường nhựa ẩm có phản xạ nhẹ nhưng không thấy rõ hạt mưa rơi theo mức mưa 42 của S-01. Xe buýt vàng đỗ chắn ngang làn đường (`579×242 px`), người đi bộ áo đỏ (`id=3`) băng ngang phía trước thân xe. Đường vắng, 15 instance `car`/`person` khác đều bị khuất (`visibility=0.0`).
- Nhận xét nhãn: Box và mask cho `bus` (`id=1`, `visibility=0.986`) và `person` (`id=3`, `visibility=1.0`) ôm sát vật thể, không bị lem nền. Không có box nhiễu hay sót nhãn trong vùng nhìn thấy.
- Cần cải thiện kịch bản: Tăng hiệu ứng hạt mưa (`precipitation`) và độ đọng nước mặt đường để thể hiện rõ thời tiết mưa; bổ sung thêm xe cộ lưu thông ở làn đối diện để đạt mật độ 40 xe như kịch bản.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Bối cảnh đêm có đèn đường chiếu sáng khá rõ, mặt đường có vệt phản chiếu nhưng thiếu hiệu ứng mưa rơi. Xe buýt tiến gần hơn (`659×271 px`), người đi bộ áo đỏ (`id=3`) đang bước qua phần đầu xe buýt bên phải. Toàn bộ 30 instance `car` và 10 instance `person` phụ đều bị che khuất hoàn toàn.
- Nhận xét nhãn: Nhãn `bus` (`id=1`, `visibility=0.938`) và `person` (`id=3`, `visibility=1.0`) chính xác, mask tách bạch rõ giữa người và nền xe buýt phía sau.
- Cần cải thiện kịch bản: Giảm độ sáng tổng thể xuống mức chập tối `-8°` thực tế hơn, thêm xe con chạy phía trước hoặc bên cạnh xe buýt thay vì để tất cả xe phụ bị khuất sau thân xe buýt.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Khung cảnh ngã tư đêm tối, ánh đèn đường vàng chiếu lên mặt đường ẩm phản xạ mạnh; không thấy hạt mưa. Xe buýt vàng nằm ngang giữa đường (`569×240 px`), người đi bộ (`id=3`) băng ngang ngay chính giữa thân xe. Năm xe con khác trong scene đều không lọt vào tầm nhìn.
- Nhận xét nhãn: Box và mask của `bus` (`id=1`, `visibility=0.987`) và `person` (`id=3`, `visibility=0.999`) khớp chuẩn xác, không bị lẹm vào phần gầm xe.
- Cần cải thiện kịch bản: Đa dạng hóa màu sắc và trang phục người đi bộ (hiện lặp lại đúng mẫu áo đỏ quần tối màu), thêm sương mù (`fog_density` > 12) để tăng độ chân thực ban đêm.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm tối, mặt đường ướt phản chiếu ánh đèn, không thấy rõ mưa rơi. Xe buýt (`533×230 px`) chắn ngang đường, người đi bộ (`id=3`) đi ngang phía đuôi xe bên trái; ngoài ra có thêm một xe con màu xanh (`id=16`) xuất hiện ở rìa phải phía sau xe buýt, đúng hơn với mô tả S-01.
- Nhận xét nhãn: Cả 3 đối tượng nhìn thấy đều được gán nhãn chuẩn: `bus` (`id=1`, `visibility=0.926`), `person` (`id=3`, `visibility=1.0`), và `car` (`id=16`, `129×39 px`, `visibility=1.0`).
- Cần cải thiện kịch bản: Cho xe con `id=16` di chuyển lại gần khu vực giao cắt hơn và tăng số lượng người đi bộ trên vỉa hè để cảnh đỡ trống trải.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt ở cự ly rất gần chiếm gần trọn khung hình (`713×316 px`), người đi bộ (`id=3`) đi ngang chính giữa trước thân xe. Trời tối nhưng mặt đường hơi khô hơn các frame trước, thiếu hạt mưa.
- Nhận xét nhãn: Nhãn `bus` (`visibility=0.987`) và `person` (`visibility=0.999`) chuẩn, nhưng xuất hiện lỗi nhãn nhiễu nghiêm trọng: `car` (`id=4`) có kích thước `77×5 px` với `visibility=0.012`, chỉ là một khe sáng nhỏ nhìn xuyên qua gầm xe buýt.
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc tự động loại bỏ các box có `visibility < 0.15` hoặc chiều cao dưới `15 px` để tránh sinh nhãn rác xuyên gầm xe; lùi vị trí xe buýt ra đúng khoảng cách 10–12 m.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Cảnh đêm dưới đèn đường, mặt đường nhựa ẩm phản xạ nhẹ. Xe buýt vàng chắn ngang (`628×255 px`), người đi bộ áo đỏ (`id=3`) tiến gần về phía đầu xe buýt bên phải. Toàn bộ 9 xe con và 2 người đi bộ khác trong màn chơi đều bị khuất.
- Nhận xét nhãn: Box và mask của `bus` (`id=1`, `visibility=0.985`) và `person` (`id=3`, `visibility=1.0`) rất sát, không phát sinh box nhiễu dưới gầm xe.
- Cần cải thiện kịch bản: Thêm tình huống người đi bộ thứ hai ló ra từ phía đầu hoặc đuôi xe buýt (thay vì luôn đứng trọn vẹn phía trước xe với `visibility=1.0`) để luyện bài toán che khuất.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm tối, mặt đường phản chiếu ánh đèn, chưa thấy rõ mưa rơi. Xe buýt chắn giữa đường (`554×228 px`), người đi bộ (`id=3`) đi ngang phía trước; bên lề trái có một xe con màu xanh (`id=12`) ló đầu ra từ sau đuôi xe buýt.
- Nhận xét nhãn: Nhãn `bus` (`id=1`, `visibility=0.986`), `person` (`id=3`, `visibility=1.0`) và `car` (`id=12`, `207×71 px`, `visibility=0.935`) rất tốt; tuy nhiên `car` (`id=7`, `82×18 px`, `visibility=0.183`) chỉ là vệt bánh xe lấp ló dưới gầm xe buýt, gây nhiễu nếu giữ lại.
- Cần cải thiện kịch bản: Lọc bỏ các box `car` bị che khuất dưới gầm xe buýt (`visibility < 0.2`), đồng thời tăng mật độ xe lưu thông trên đường.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe ego đang đi trong đoạn hầm chui/dưới gầm cầu vượt tối hơn hẳn các frame ngoài trời, tạo sự đa dạng tốt về điều kiện ánh sáng. Xe buýt chắn ngang (`606×260 px`), người đi bộ (`id=3`) ở phía đuôi xe bên trái.
- Nhận xét nhãn: Nhãn `bus` (`id=1`, `visibility=0.986`) và `person` (`id=3`, `visibility=1.0`) chuẩn xác, nhưng tiếp tục dính lỗi gán nhãn `car` (`id=2`, `38×9 px`, `visibility=0.031`) cho khe hở nhỏ dưới gầm xe buýt.
- Cần cải thiện kịch bản: Bật đèn pha của xe ego và đèn chiếu sáng của xe buýt rõ nét hơn trong môi trường hầm tối; loại bỏ các box `visibility < 0.1` trong pipeline xuất nhãn.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Cảnh phố đêm có tòa nhà sáng đèn phía bên phải, mặt đường ẩm có phản chiếu ánh sáng; không thấy hạt mưa rơi. Xe buýt vàng nằm ngang đường (`614×275 px`), người đi bộ (`id=3`) băng ngang phía trước thân xe.
- Nhận xét nhãn: Box và mask của `bus` (`id=1`, `visibility=0.988`) và `person` (`id=3`, `visibility=1.0`) khít hoàn toàn với đối tượng, không có lỗi sót hay thừa nhãn.
- Cần cải thiện kịch bản: Giảm độ sáng của các tòa nhà nền hoặc điều chỉnh góc mặt trời/đèn đường để ánh sáng sát với bối cảnh chập tối mưa phùn của S-01.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khung cảnh đường phố đêm vắng vẻ, mặt đường phản chiếu ánh đèn đường, thiếu hiệu ứng mưa rơi. Xe buýt chắn ngang (`604×255 px`), người đi bộ áo đỏ (`id=3`) đang bước qua khoảng giữa và đuôi xe buýt.
- Nhận xét nhãn: Nhãn `bus` (`id=1`, `visibility=0.98`) và `person` (`id=3`, `visibility=1.0`) chính xác về cả bounding box lẫn semantic mask.
- Cần cải thiện kịch bản: Thay đổi vị trí spawn ngẫu nhiên trên nhiều tuyến đường khác nhau của Town03 và thêm các phương tiện khác di chuyển cùng chiều/ngược chiều.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Cảnh đêm tối, mặt đường hơi ẩm phản chiếu ánh đèn vàng, không thấy rõ hạt mưa. Xe buýt chắn ngang (`544×239 px`), người đi bộ (`id=3`) băng ngang phía trước; toàn bộ scene chỉ có đúng 3 actor (1 bus, 1 person, 1 car bị khuất), thấp hơn nhiều so với mức tối đa 40 xe, 20 người của S-01.
- Nhận xét nhãn: Box và mask cho `bus` (`id=1`, `visibility=0.989`) và `person` (`id=3`, `visibility=1.0`) chuẩn xác, sạch nhiễu.
- Cần cải thiện kịch bản: Tăng số lượng xe và người đi bộ tối thiểu (thay vì chỉ đặt giới hạn tối đa 40 xe, 20 người khiến nhiều frame gần như trống trơn).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt ở cự ly rất gần (`680×302 px`) chắn gần hết tầm nhìn phía trước, người đi bộ (`id=3`) đang bước ngang gần đuôi xe buýt bên trái. Ánh sáng đèn đường vàng rõ, mặt đường có phản xạ nhẹ nhưng không thấy mưa rơi.
- Nhận xét nhãn: Nhãn `bus` (`id=1`, `visibility=0.978`) và `person` (`id=3`, `visibility=1.0`) khớp sát, không có box nhiễu xuyên gầm dù có tới 34 instance khác bị khuất phía sau.
- Cần cải thiện kịch bản: Điều chỉnh khoảng cách spawn xe buýt ổn định trong khoảng 10–12 m theo đúng S-01 và thêm hiệu ứng mưa rơi trên kính/không gian.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Cảnh đêm tối có ánh đèn pha xe chiếu sáng mạnh từ phía sau xe buýt, tạo hiệu ứng chói sáng thực tế. Xe buýt nằm ngang đường (`533×216 px`), người đi bộ (`id=3`) ở bên phải, và có một xe con (`id=17`) ở phía xa bên trái.
- Nhận xét nhãn: Nhãn `bus` (`visibility=0.989`), `person` (`visibility=1.0`) và `car` (`id=17`, `23×29 px`, `visibility=0.265`) hợp lý; riêng `car` (`id=2`, `80×6 px`, `visibility=0.028`) là box nhiễu dưới gầm xe buýt cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các box có `visibility < 0.15` (như `id=2`), đồng thời giữ các tình huống ánh đèn pha ngược chiều/chiếu xiên như frame này vì rất giá trị cho huấn luyện.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm tối dưới ánh đèn đường, mặt đường phản chiếu nhẹ, không thấy mưa. Xe buýt vàng chắn ngang (`615×263 px`), người đi bộ (`id=3`) băng ngang phía trước; ngoài ra có một xe con màu xanh (`id=14`) ló phần đầu ở sát mép phải khung hình.
- Nhận xét nhãn: Cả 3 nhãn `bus` (`id=1`, `visibility=0.987`), `person` (`id=3`, `visibility=1.0`) và `car` (`id=14`, `181×59 px`, `visibility=0.968`) đều chính xác, ôm sát phần nhìn thấy của xe ở biên ảnh.
- Cần cải thiện kịch bản: Bổ sung thêm cờ `truncated` cho các đối tượng bị cắt bởi mép khung hình như xe con `id=14` để mô hình học tốt các vật thể ở rìa FOV.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Bối cảnh đường phố đêm, ánh sáng đèn đường chiếu rõ thân xe buýt (`564×230 px`), người đi bộ áo đỏ (`id=3`) đang bước tới sát mũi xe buýt bên phải. Mặc dù scene có tới 43 instance nhưng 41 instance đều bị khuất hoàn toàn.
- Nhận xét nhãn: Box và mask cho `bus` (`id=1`, `visibility=0.981`) và `person` (`id=3`, `visibility=0.999`) chuẩn xác, không bị lỗi nhiễu gầm xe.
- Cần cải thiện kịch bản: Rải đều vị trí spawn của 40 xe và 20 người ra các làn đường lân cận và vỉa hè hai bên thay vì dồn toàn bộ vào vùng khuất sau xe buýt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đêm tối, mặt đường có độ bóng phản chiếu ánh đèn, chưa thấy rõ hạt mưa. Xe buýt chắn ngang (`629×271 px`), có tới 2 người đi bộ xuất hiện rõ: người chính (`id=3`) đi ngang đầu xe buýt và người thứ hai (`id=7`) đứng gần vỉa hè bên phải.
- Nhận xét nhãn: Cả `bus` (`id=1`, `visibility=0.978`), `person` (`id=3`, `visibility=0.999`) và `person` (`id=7`, `53×187 px`, `visibility=1.0`) đều được gán box và mask chính xác, tách biệt rõ hai người đứng gần nhau.
- Cần cải thiện kịch bản: Tăng tỷ lệ các frame có từ 2–3 người đi bộ cùng xuất hiện (như frame này) và cho một người đi khuất một nửa sau đầu/đuôi xe buýt để đúng mục tiêu ca khó của S-01.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt ở cự ly gần (`656×298 px`) chắn ngang mặt đường đêm vắng, người đi bộ (`id=3`) đang bước qua phía đuôi xe bên trái. Toàn bộ scene chỉ có 3 đối tượng, không có xe cộ xung quanh và không thấy mưa rơi.
- Nhận xét nhãn: Nhãn `bus` (`id=1`, `visibility=0.984`) và `person` (`id=3`, `visibility=1.0`) rất sát, không bị lem mask.
- Cần cải thiện kịch bản: Tăng số lượng phương tiện nền, thêm vạch kẻ đường dành cho người đi bộ tại điểm cắt ngang và tăng thông số mưa `precipitation` lên 65–75.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt nằm rất gần camera (`726×292 px`) chiếm phần lớn khung hình, người đi bộ áo đỏ (`id=3`) đi ngang ở phần đầu xe bên phải. Bối cảnh đêm tối có ánh đèn vàng từ dãy nhà bên phải, thiếu hạt mưa rơi.
- Nhận xét nhãn: Box và mask cho `bus` (`id=1`, `visibility=0.986`) và `person` (`id=3`, `visibility=1.0`) chuẩn xác, không phát sinh nhãn rác dưới gầm xe.
- Cần cải thiện kịch bản: Giữ khoảng cách camera tới xe buýt ở mức 10–12 m theo S-01 thay vì để xe buýt tiến quá sát gây che mất toàn bộ bối cảnh phía sau.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh đêm trên đoạn đường thẳng, ánh đèn đường chiếu sáng mặt đường ẩm phản xạ nhẹ, không thấy mưa rơi. Xe buýt vàng chắn ngang (`582×237 px`), người đi bộ (`id=3`) đứng ngang chính giữa thân xe. Đường vắng, 4 xe con khác đều bị khuất.
- Nhận xét nhãn: Nhãn `bus` (`id=1`, `visibility=0.988`) và `person` (`id=3`, `visibility=1.0`) chính xác, box người đi bộ gọn (`27×126 px`) ôm sát tư thế đứng nghiêng.
- Cần cải thiện kịch bản: Đa dạng hóa tư thế di chuyển và tốc độ của người đi bộ (chạy bộ, đi nhanh, cúi người) thay vì chỉ một dáng đi bộ thẳng đứng lặp lại.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh đêm trước khu vực nhà ga/công trình có ánh đèn hắt mạnh bên phải, mặt đường ẩm phản xạ ánh sáng. Xe buýt chắn ngang (`594×258 px`), người đi bộ (`id=3`) bước ngang phía đầu xe bên phải.
- Nhận xét nhãn: Box và mask cho `bus` (`id=1`, `visibility=0.986`) và `person` (`id=3`, `visibility=1.0`) rất chuẩn, không có nhãn thừa hay sót nhãn trong vùng nhìn thấy.
- Cần cải thiện kịch bản: Thêm hiệu ứng mưa rơi và vệt nước bắn từ bánh xe; bổ sung người đi bộ trên vỉa hè bên phải trước khu vực công trình.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Bối cảnh đoạn đường hầm/gầm cầu tối, xe buýt chắn ngang (`687×271 px`), người đi bộ (`id=3`) băng qua phía đuôi xe bên trái và có một xe con màu xanh (`id=4`) đang tiến tới ở làn bên trái sau đuôi xe buýt.
- Nhận xét nhãn: Nhãn `bus` (`visibility=0.985`), `person` (`visibility=1.0`) và `car` (`id=4`, `129×77 px`, `visibility=0.58`) đều rất tốt; tuy nhiên hệ thống lại gắn nhầm một box `car` siêu nhỏ (`id=2`, `6×2 px`, `visibility=0.001`) ở gầm xe buýt.
- Cần cải thiện kịch bản: Bắt buộc thêm bộ lọc diện tích tối thiểu (`w >= 15` và `h >= 15 px`) và `visibility >= 0.15` để loại bỏ các nhãn lỗi `6×2 px` như `id=2`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Xe buýt vàng chắn ngang ngay cửa hầm chui (`552×249 px`), góc tường hầm bên trái che khuất một phần đuôi xe buýt (`visibility=0.862`), người đi bộ (`id=3`) băng ngang phía đầu xe bên phải. Bối cảnh ánh sáng chuyển tiếp hầm chui rất thực tế.
- Nhận xét nhãn: Box và mask cho `bus` (`id=1`, `visibility=0.862`) và `person` (`id=3`, `visibility=1.0`) ôm sát phần nhìn thấy, không lẹm sang bức tường hầm che khuất.
- Cần cải thiện kịch bản: Giữ lại các góc đặt tại cửa hầm như frame này nhưng thêm xe cộ đi ngược chiều và bật rõ hạt mưa ở phần không gian ngoài hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đêm tối dưới ánh đèn đường, mặt đường nhựa ẩm phản xạ nhẹ, không thấy mưa rơi. Xe buýt ở cự ly gần (`683×282 px`) chắn ngang đường, người đi bộ áo đỏ (`id=3`) băng ngang chính giữa thân xe; scene chỉ có đúng 3 actor.
- Nhận xét nhãn: Box và mask cho `bus` (`id=1`, `visibility=0.984`) và `person` (`id=3`, `visibility=1.0`) chính xác tuyệt đối, sạch nhiễu.
- Cần cải thiện kịch bản: Tăng mật độ xe con và người đi bộ xuất hiện thực tế trong khung hình thay vì để tổng số actor toàn map quá ít.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Khung hình nằm trong hầm ngầm có các cột trụ chống giữa đường; một cột trụ che thẳng ngang phần thân sau của xe buýt (`visibility=0.66`), người đi bộ (`id=3`) đi ngang ngay cạnh cột trụ này. Đây là ca che khuất tự nhiên rất giá trị.
- Nhận xét nhãn: Semantic mask của `bus` (`id=1`, `visibility=0.66`) tách chính xác hai phần thân xe bị cột trụ chia cắt, bounding box bao trọn phần nhìn thấy; nhãn `person` (`id=3`, `visibility=1.0`) chuẩn xác.
- Cần cải thiện kịch bản: Nên giữ frame này làm mẫu chuẩn cho bài toán che khuất bởi vật cản tĩnh và bổ sung thêm vài frame người đi bộ cũng bị cột trụ che khuất một nửa.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm tối tại khu vực có vạch kẻ đường sang đường (zebra crossing) rõ nét — rất đúng tinh thần kịch bản S-01. Xe buýt chắn ngang (`547×248 px`), người đi bộ (`id=3`) đi ngang đầu xe buýt và có một xe con (`id=6`) ló đầu phía sau đầu xe buýt bên phải.
- Nhận xét nhãn: Nhãn `bus` (`visibility=0.987`), `person` (`visibility=1.0`) và `car` (`id=6`, `57×36 px`, `visibility=0.457`) rất tốt; riêng `car` (`id=2`, `3×3 px`, `visibility=0.002`) là điểm ảnh nhiễu dưới gầm xe buýt cần phải loại bỏ.
- Cần cải thiện kịch bản: Lọc bỏ box `3×3 px` (`id=2`); tăng tần suất sinh kịch bản tại các nút giao có vạch kẻ người đi bộ như frame này.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đêm tối dưới ánh đèn đường, xe buýt tiến gần (`654×279 px`) chắn ngang làn đường, người đi bộ (`id=3`) băng ngang ở khoảng giữa thân xe. Phía xa bên trái trên vỉa hè/lề đường có một chấm xe con rất nhỏ.
- Nhận xét nhãn: Box và mask cho `bus` (`id=1`, `visibility=0.987`) và `person` (`id=3`, `visibility=1.0`) chuẩn xác; tuy nhiên hệ thống gán nhãn `car` (`id=4`) cho vật thể chỉ rộng `9×4 px` (`27 pixels`) ở quá xa, không đủ đặc trưng nhận diện.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc kích thước tối thiểu (`>= 15×15 px` hoặc `20×20 px`) đối với các xe ở quá xa để tránh tạo nhãn nhiễu khi huấn luyện detector.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Camera đặt sát góc tường tối bên trái khi vừa rẽ/ra khỏi hầm, vách tường che khuất hoàn toàn phần đuôi xe buýt (`visibility=0.797`), người đi bộ (`id=3`) đứng ngay sát mép tường tối phía trước thân xe buýt. Ánh sáng tối và tương phản mạnh.
- Nhận xét nhãn: Box và mask của `bus` (`id=1`, `visibility=0.797`) cắt gọn theo mép tường che khuất; nhãn `person` (`id=3`, `29×131 px`, `visibility=1.0`) ôm sát người đi bộ trong vùng tối.
- Cần cải thiện kịch bản: Bổ sung thêm các frame góc khuất chữ L tương tự nhưng cho người đi bộ mới chỉ ló nửa người ra khỏi mép tường để tăng độ khó nhận diện.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Cảnh đêm dưới đèn đường, xe buýt chắn ngang (`670×274 px`), có 2 người đi bộ cùng xuất hiện: người chính (`id=3`) đi ngang ngay trước đầu xe buýt và người thứ hai (`id=29`) đi bộ sát mép phải khung hình.
- Nhận xét nhãn: Cả `bus` (`id=1`, `visibility=0.98`), `person` (`id=3`, `visibility=1.0`) và `person` (`id=29`, `40×92 px`, `visibility=0.999`) đều được gán box và mask chính xác, không sót người ở rìa ảnh.
- Cần cải thiện kịch bản: Gắn cờ `truncated` cho người đi bộ sát mép ảnh (`id=29`) và bổ sung thêm hiệu ứng mưa rơi để đúng với điều kiện thời tiết S-01.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đêm tối trên đoạn đường thẳng, mặt đường ẩm phản chiếu ánh đèn vàng, không thấy rõ mưa rơi. Xe buýt chắn ngang (`598×245 px`), người đi bộ áo đỏ (`id=3`) băng qua phía đuôi xe buýt bên trái.
- Nhận xét nhãn: Box và mask của `bus` (`id=1`, `visibility=0.982`) và `person` (`id=3`, `visibility=1.0`) khớp sát, không phát sinh nhãn nhiễu.
- Cần cải thiện kịch bản: Thay đổi góc nghiêng của xe buýt (chéo 30–45° hoặc đang rẽ) ở một số frame thay vì luôn nằm vuông góc 90° ngang đường lặp đi lặp lại.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Bối cảnh đoạn đường hầm tối có luồng sáng mạnh hắt từ phía trước xe buýt, xe buýt nằm ngang đường (`539×226 px`), người đi bộ (`id=3`) đi ngang phía đầu xe bên phải.
- Nhận xét nhãn: Nhãn `bus` (`id=1`, `visibility=0.985`) và `person` (`id=3`, `visibility=1.0`) chuẩn xác, nhưng tiếp tục mắc lỗi gán nhãn `car` (`id=2`, `81×11 px`, `visibility=0.094`) cho vệt sáng gầm xe con lọt qua khoảng hở dưới gầm xe buýt.
- Cần cải thiện kịch bản: Lọc bỏ toàn bộ các box có `visibility < 0.15` trong bộ sinh nhãn tự động và tăng cường hiệu ứng mưa/sương mù ngoài trời.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
  1. **Gán nhãn nhiễu cho các vật thể bị che gần hết dưới gầm xe buýt hoặc ở quá xa:** Xuất hiện ở nhiều frame (`2b359456`, `3c3a5540`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `d5f2d73a`, `f49a4e3a`), trong đó mô phỏng vẫn xuất box `car` siêu dẹt/nhỏ (`3×3 px`, `6×2 px`, `77×5 px`) với `visibility` chỉ từ `0.001` đến `0.183` cho các xe nằm sau xe buýt và chỉ ló một khe nhỏ qua gầm xe.
  2. **Thời tiết chưa thể hiện rõ mưa rơi theo kịch bản S-01:** Dù thông số S-01 đặt `mưa 42, mây 66, sương 12`, cả 30 ảnh chỉ thấy mặt đường nhựa hơi ẩm phản chiếu ánh đèn đường mà hầu như không thấy hạt mưa rơi trong không gian hay sương mù, một số frame ngoài trời còn khá sáng do đèn đường và đèn tòa nhà.
  3. **Bố cục và đối tượng bị lặp lại đơn điệu:** Gần như toàn bộ 30 frame đều lặp lại cùng một kịch bản hình học: 1 chiếc xe buýt vàng nằm vuông góc chắn ngang đường và 1 người đi bộ mặc áo đỏ bước ngang phía trước với `visibility = 1.0`. Dù cấu hình cho phép tối đa 40 xe và 20 người, đa số actor phụ đều bị spawn khuất hoàn toàn sau xe buýt (`visibility = 0.0`) hoặc scene chỉ có đúng 3 actor.
- Tình huống còn thiếu: 
  - **Các ca người đi bộ bị che khuất một phần (`partial occlusion`):** Trong cả 30 ảnh, người đi bộ chính đều đứng trọn vẹn phía trước xe buýt (`visibility ≈ 1.0`), hoàn toàn thiếu tình huống người đi bộ (đặc biệt là trẻ em) bất ngờ bước ra từ phía sau hoặc góc khuất đầu/đuôi xe buýt với `visibility` khoảng `0.3–0.7` (trong khi S-01 có nêu *"ở một số frame có thêm người khuất sau xe buýt"*).
  - **Bối cảnh giao thông hỗn hợp đặc thù như đường phố Việt Nam:** Thiếu mật độ giao thông đông đúc giờ tan tầm, thiếu xe hai bánh (xe máy/xe đạp) lưu thông xen kẽ, thiếu các ngõ hẹp có nhiều xe đỗ hai bên đường và điều kiện sương mù dày/mưa lớn làm giảm mạnh tầm nhìn.
- Đề xuất kịch bản cho lần chạy sau: 
  1. **Thêm bộ lọc hậu xử lý nhãn tự động:** Loại bỏ khỏi nhãn huấn luyện tất cả các box có `visibility < 0.15` hoặc kích thước `width < 15 px` / `height < 15 px` để triệt tiêu hoàn toàn các box rác xuyên gầm xe buýt (`3×3 px`, `77×5 px`), đồng thời bổ sung thuộc tính `occluded` (`0.15 <= visibility < 0.85`) và `truncated` cho vật chạm biên ảnh.
  2. **Điều chỉnh thông số thời tiết và ánh sáng:** Tăng `precipitation` lên `70–85`, `precipitation_deposits` lên `80`, tăng `fog_density` lên `30–40` và hạ góc mặt trời xuống `-12°` kết hợp bật đèn pha xe ego và đèn xe buýt để tạo đúng điều kiện đêm mưa tầm nhìn hạn chế.
  3. **Đa dạng hóa quỹ đạo và mật độ actor:** Thay đổi blueprint người đi bộ (thêm trẻ em, nhiều màu trang phục khác nhau), thiết lập quỹ đạo để người đi bộ xuất hiện từ phía sau đầu/đuôi xe buýt bước cắt ngang làn đường, và phân bổ ngẫu nhiên 15–25 xe lưu thông ở các làn đường nhìn thấy được trên nhiều ngã tư khác nhau của bản đồ.