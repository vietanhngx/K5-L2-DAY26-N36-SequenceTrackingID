# Báo cáo cá nhân — HuynhNgocGiaHan-2A202603128

## 1. Thông tin thành viên

- Họ tên: Huỳnh Ngọc Gia Hân
- MSSV: 2A202603128
- Email: —
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC (KIEM_CHEO.md)

## 2. Phần việc phụ trách

- Gán cuboid (Phase 1) và tracking/`gid` (Phase 2) cho khúc frame 11–16, gồm hai frame gối 11 (với người 3) và 16 (với người 5).
- QC: tổng hợp biên bản kiểm chéo của cả nhóm vào `KIEM_CHEO.md`.
- Kiểm chéo khúc 16–24 của người 5 (Nguyễn Thanh Phong).
- Phase 2: nhận `gid` của các vật ở frame 11 từ người 3, sau đó mới cấp số mới.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh ở frame 0 và 12.** Nhóm dùng hai frame này để thống nhất tiêu chí gán. Khi rà frame 12 trong khúc của mình, tôi đối chiếu ảnh RGB với point cloud để phân biệt xe thùng trắng/đỏ (`Truck`), xe xanh đi ngược chiều (`Van`) và người đang đạp xe (`Cyclist`). Với người còn thấy một phần ở mép ảnh, tôi giữ cuboid và đặt `truncated = có` nếu vật đạt ngưỡng khoảng cách và số điểm LiDAR.
- **Phase 1, cuboid ở frame 11–16.** Bản gốc có 61 cuboid gán tay. Bản sau kiểm chéo có 63 cuboid, gồm 39 `Pedestrian`, 9 `Car`, 6 `Van`, 6 `Truck` và 3 `Cyclist`. Các chỉnh sửa gồm bổ sung Truck ở frame 11–16, căn đáy Van ở frame 15–16 theo mặt đường và giữ hai người đi bộ ở xa tại frame 16 theo chốt của trưởng nhóm.
- **Kiểm chéo và sửa lỗi.** Ở frame 11, tôi đối chiếu với Phú về kích thước và hướng của bảy `Pedestrian` và khối `Truck`. Ví dụ, khối của tôi cho người ở gần (22; −9) chứa 95 điểm LiDAR, còn khối trước khi sửa của Phú chứa 4 điểm. Ở frame 16, tôi đối chiếu với Phong và thống nhất giữ `Car` cho xe đỗ gần (23,5; 6,5), đưa tâm Truck về `x = 39,31` và căn đáy Van về `z = −0,52 m`. Khi kiểm khúc 16–24 của Phong, tôi rà danh sách vật ở frame gối, khoảng cách của Truck giữa đường và độ cao đáy các khối xe. Kết quả và cách xử lý được ghi trong biên bản. Chạy `ghep.py` trên các file sau sửa cho kết quả 0 khác biệt ở cả hai frame gối 11 và 16.
- **Phase 2, tracking và `gid`.** Bản cá nhân ban đầu có 12 Track gộp với hỗ trợ công cụ. Tôi nhận các `gid` 1 và 6–16 từ Phú ở frame 11, rồi cấp `gid` 19 và 20 cho hai `Pedestrian` ở xa tại frame 16. Hai người này được giữ dạng Shape trong khúc của tôi và dùng các ID đó để nối sang phần Phong. Bản sau rà soát của nhóm có 14 Track và 2 Shape. Hai Track bổ sung là xe đỗ `gid` 17 và 18. Nhóm dùng Occluded ở các frame xe bị Van che để giữ đúng ID.

## 4. Bằng chứng

- **Phase 1.** Bản gốc có 61 cuboid gán tay. Bản sau kiểm chéo có 63 cuboid. [Bản gốc Phase 1](../../nop_bai/p1/goc/4.json), [bản sau kiểm chéo](../../nop_bai/p1/4.json).
- **Phase 2.** Bản gốc dùng để đối chiếu C4 có 12 Track và hai Shape. Bản sau rà soát có 14 Track và hai Shape. [Bản gốc Phase 2](../../nop_bai/p2/goc/4.json), [bản sau rà soát](../../nop_bai/p2/4.json).
- **Bàn giao và QC.** Sổ ID ghi người số 4 cấp `gid` 19 và 20. Biên bản lưu các ca kiểm chéo ở frame 11 và 16. [Sổ ID](../../SO_ID.csv), [biên bản kiểm chéo](../../KIEM_CHEO.md), [sổ quyết định](../../QUYET_DINH.md).

## 5. Tự đánh giá và bài học rút ra

Phần tôi làm tốt là đối chiếu ảnh RGB với point cloud khi kiểm chéo hai frame gối. Tuy vậy, bản đầu còn thiếu Truck ở frame 11–15 và đáy Van ở frame 15–16 cần chỉnh. Lần sau, tôi sẽ rà theo từng vật xuyên suốt cả khúc, dùng hình chiếu Top để kiểm tâm và hướng, rồi dùng hình chiếu Side để kiểm đáy khối trước khi xuất.

Ca hai người đi bộ ở xa tại frame 16 giúp tôi nhận ra cần phân biệt tọa độ trong point cloud với khoảng cách đến xe ghi hình. Tọa độ x gần 50 m từng khiến tôi loại hai khối này quá sớm. Khi đối chiếu lại ảnh và số điểm LiDAR cùng nhóm, tôi hiểu vì sao cần xác định mốc đo trước khi áp dụng ngưỡng 40 m.

Ở Phase 2, hai người đi sát nhau có thể bị tráo `gid` nếu chỉ ghép theo tâm gần nhất. Tôi sẽ đối chiếu vị trí tương đối, quần áo và hướng di chuyển qua các frame liền kề, rồi kiểm tra lại bảng bàn giao ở frame gối. Kết quả của `ghep.py` giúp tôi rà khác biệt giữa hai file. Ảnh RGB và point cloud vẫn cần thiết để xác nhận từng khối bám đúng vật.
