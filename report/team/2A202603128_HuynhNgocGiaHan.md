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

- **Hiệu chỉnh (frame 0 và 12):** ...
- **Phase 1 (cuboid):**
  - Bản gốc `goc/4.json`: 61 cuboid trên frame 11–16 (43 Pedestrian, 9 Car, 6 Van, 3 Cyclist).
  - Sau tự rà và kiểm chéo, bản `4.json` có 63 cuboid: thêm Truck ở frame 11–16 (theo `QUYET_DINH.md` #1), hạ đáy Van ở frame 15–16 cho chạm mặt đường, giữ hai Pedestrian ở xa frame 16 theo chốt của trưởng nhóm.
  - Thống nhất frame gối 11 với người 3 (7 Pedestrian, Truck) và frame gối 16 với người 5 (lớp Car/Van, Truck, các Pedestrian); hai frame gối đã khớp lớp, kích thước và hướng.
- **Kiểm chéo & sửa lỗi:**
  - Kiểm khúc 16–24 của người 5, ghi 4 lỗi vào `KIEM_CHEO.md`: lệch lớp Car/Van ở frame gối 16, lệch danh sách vật ở frame 16, Truck ở frame 18–24 nghi vượt 40 m, đáy Van frame 19–22 nghi lơ lửng. Người 5 đã sửa và phản hồi cả 4 dòng.
  - Với vai QC: theo dõi và cập nhật trạng thái các dòng kiểm chéo liên quan khúc 11–16 (3 → 4, 4 → 3, 4 → 5) trong `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):**
  - Gộp 12 Track cho các vật xuất hiện từ 2 frame trở lên trong khúc 11–16; đặt Outside ở frame vật rời vùng gán.
  - Nhận `gid` từ người 3 tại frame gối 11 cho cả 12 Track (`gid` 1, 6–16), đối chiếu theo vị trí khối.
  - Cấp `gid` mới 19 và 20 cho hai Pedestrian ở xa chỉ xuất hiện ở frame 16 (giữ dạng Shape), ghi vào `SO_ID.csv`.
  - Gửi người 5 bảng lớp, vị trí và `gid` của 10 vật ở frame gối 16 để nhận ID nối tiếp.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

...
