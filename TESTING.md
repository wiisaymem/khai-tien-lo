# Biên bản kiểm thử vòng 1

Ngày 03/12/2026, múi giờ Asia/Ho_Chi_Minh. Chạy trên GitHub Pages bằng trình duyệt của task. Nhân vật thử nghiệm do task tạo: **KiemThuV1**, khách, Nam, Kiếm. Không nhập/sửa save để vượt nhiệm vụ; toàn bộ vòng chính dùng nút, tracker, di chuyển, AUTO và tương tác UI thật.

## Vòng bắt buộc: ĐẠT
| Bước | Chứng cứ quan sát |
|---|---|
| Tạo Kiếm tu | Tên KiemThuV1, hệ Kiếm, LK1 trên HUD |
| Mặc 8 món | Bảng nhân vật hiển thị lực chiến813, công72, thủ31, HP513, MP193, crit13%, tốc đánh19%, tốc chạy242, ST bạo kích150%; hút máu/CDR/kháng0 |
| Nhiệm vụ1–4 | Đã nhận thưởng Thiếu niên phàm nhân, Chọn đạo, Khoác áo lên người, Tọa thiền dẫn khí; tracker tọa thiền đạt10/10 giây |
| Đánh Mộc Yêu | Tracker Mộc Yêu quấy phá10/10; chiến đấu thực, HP/MP thay đổi, AUTO bật ở Hồng Diệp Lâm |
| Nhiệm vụ5–6 | Đã nhận thưởng Mộc Yêu quấy phá và Việc vặt trong thôn; Cuồng Xung mở từ Bí Kíp Huyền |
| Lên LK2 | HUD LK2, ngưỡng4.680; một lần đọc còn801 tu vi sau phá tầng, chứng minh giữ dư |
| Nhiệm vụ7–8 | Nhận thưởng Phá tầng thứ nhất; hái Huyết3/Thanh2 qua tracker, mục tiêu lần lượt1/5 tới5/5; nhận thưởng Thảo dược trong vườn |
| Luyện một mẻ | Mẻ đầy đủ40 giây, chính xác99,7%, kết quả99,7%, thành công10 viên; thuần thục1%, số mẻ1 |
| Mua đan | Mua1: linh thạch210→205, đan13→14; UI giá5/viên, mốc1/10/50 |
| Save/reload | Snapshot trước/sau reload bằng nhau chính xác trên tất cả trường liệt kê dưới |

Tổng số quái trong snapshot cuối:30. Việc ngày20 Mộc Yêu đã đủ mục tiêu nhưng **chưa nhận thưởng ngày** trong lượt kiểm thử này.

## Mẻ luyện đan: thao tác có thời gian thật
- Huyết×3 tại0,0s.
- Trung hỏa tại7,6s, giữ qua cửa sổ7,5–14,3.
- Thanh×2 tại15,0s.
- Văn hỏa tại23,5s, giữ qua cửa sổ23,4–31,8.
- Ngưng đan tại32,3s.
- Sau40s, UI: “Mẻ đan: chính xác99.7% · kết quả99.7% · thành công10 viên.” (Chuỗi thực tế có khoảng trắng.) Đan3→13, nguyên liệu3/2→0/0.

Có **một lần thử trước bị gián đoạn**: công cụ evaluate đợi quá20 giây nên tự reload trang. Lần này đã tiêu nguyên liệu, chưa ra đan, số mẻ vẫn0, đúng quy tắc không khôi phục mẻ sau reload của slice. Sau đó hái lại nguyên liệu thật, dùng lịch bấm nút UI không chặn lời gọi công cụ và hoàn thành mẻ nêu trên. Không tính lần gián đoạn là một mẻ thành công.

## Save, xuất và nhập
- Xuất JSON từ Thiết lập thành công.
- Nhập JSON không hợp lệ với version0: UI báo **Save không hợp lệ**.
- Nhập lại nguyên bản JSON vừa xuất: UI báo đã nhập save của KiemThuV1.
- Bấm Lưu ngay lúc07:16:11; reload URL Pages thật; HUD và snapshot khôi phục.

Snapshot so sánh trước/sau (đẳng thức JSON từng trường = true):

~~~json
{"name":"KiemThuV1","school":0,"level":2,"xp":1201.6943833333416,"q":8,"equipped":[true,true,true,true,true,true,true,true,false,false],"gold":205,"potions":14,"herbs":{"red":0,"green":0},"alchemy":1,"crafted":1,"bought":1,"totalKills":30,"loadout":0,"mastery":[12,2,0]}
~~~

HUD sau reload HP539/539, linh lực206/206. Tăng chỉ số sau tầng là phần cân bằng mới, không suy ra riêng tăng cấp từ PDF.

## Kiểm tra bổ sung
- Syntax game.js và data.js qua kiểm tra cú pháp JavaScript.
- Kiểm thử hàm (stubbed, **không phải7 lượt chơi trọn**): lấy trực tiếp hàm cast và bước xử lý projectile từ mã mới, chạy cho8 hệ. Chiêu1 Kiếm tốn6MP/CD4s;7 hệ còn lại8MP/CD4s; cả8 có sát thương và+1 mastery khi trúng.
- Bản sửa cuối: Thể và Ma chỉ hồi ở impact. Unit test HP200: trước impact không hồi; sau impact Thể+20,52 (4% của513), Ma+21,6 (30% của72 công). Hai nhánh này không thay đổi vòng Kiếm đã chơi.
- Chưa kiểm thử end-to-end riêng cho7 hệ khác, tất cả trạng thái khống chế, chết/hồi sinh, các mốc mastery cao hoặc độ cân bằng lâu dài. Không coi mô tả tính năng trong README là chứng cứ đã kiểm thử hết.

## Giao diện và môi trường kiểm thử
Preview riêng trên màn hình điện thoại390×844 đã tạo Kiếm, mặc8 món, di chuyển bằng phím và nhận thưởng hai nhiệm vụ đầu, không có lỗi script ở lượt thành công. Ảnh gốc/atlas hiển thị trong preview. Đã sửa thanh linh lực trên HUD nhỏ bị menu che; ảnh preview sau sửa thấy rõ193/193 linh lực. Preview giữ localStorage giữa các lượt nên một kịch bản sau bấm nút Bắt đầu bị ẩn khi nhân vật đã tồn tại; đây là lỗi kịch bản kiểm thử, không phải game.

Một số lượt preview dùng GitHub API để đọc source bị403 do giới hạn API; bản Pages thật không dùng API hoặc hotlink asset khi chạy. Ảnh screenshot từ browser live có lần đen toàn bộ dù DOM/game vẫn chạy; không dùng ảnh đen đó làm bằng chứng art hoặc giao file ảnh đen. Chưa thử thiết bị Android/iOS thật, Safari, gamepad hay điều kiện mạng chậm dài hạn.

## Phạm vi chưa nghiệm thu
Boss Xích Diễm Lang Vương, Vân Vụ Sơn, PvP, tông môn, Thiên Kiêu và các hệ thống nâng cao nằm ngoài slice vòng1. Sprite quái/UI/icon/FX cùng hướng và animation nhân vật còn tạm; nền map phóng minimap, chưa ráp ground tiles. Danh sách cụ thể, nguồn ảnh và bảng cân bằng mới nằm trong README.
