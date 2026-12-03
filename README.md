# Khai Tiên Lộ — vòng 1

Bản slice HTML5 thuần client-side. **Code viết mới**, không chép logic/HTML game gốc. Tên là working title. Chơi: https://wiisaymem.github.io/khai-tien-lo/

## Chạy
Phục vụ thư mục này bằng một static HTTP server (ES modules + fetch JSON cần HTTP); không mở bằng file://. GitHub Pages: nhánh main, thư mục gốc. Không build, không thư viện CDN, không backend. Save riêng trong localStorage, khóa khai-tien-lo-v1. Nhân vật không được gửi lên GitHub.

## Cấu trúc
- index.html: DOM tạo nhân vật, HUD và menu.
- style.css: bố cục desktop/điện thoại 390 px, màu nâu-vàng.
- data.js: tám hệ/vũ khí, tám món, tám quest, ngưỡng và recipe.
- game.js: loop requestAnimationFrame, input, combat, tự đi, UI, lưu/khôi phục, luyện đan.
- assets/atlas.json: dữ liệu frame nguyên bản của hai atlas, không chứa logic.
- assets/: ảnh tải từ nguồn được chủ chat xác nhận có quyền sử dụng. Quyền này không có nghĩa người khác được tái phân phối tài sản ảnh dưới một giấy phép nguồn mở chung.

## Điều khiển
WASD / mũi tên / joystick / chạm đất để đi. Space đánh, F tương tác, B túi, K công pháp, U tu luyện, M/Tab bản đồ, X tọa thiền, Z auto, 1–5 chiêu, H dùng đan, Esc đóng. Chạm tracker để tự đi tới mục tiêu/NPC. Khi mục tiêu đã đủ, chạm tracker để quay về nhận thưởng. Trong bản đồ toàn cảnh, chạm một điểm để đi, nút Truyền tống chuyển map. Mẻ đan vẫn chạy khi đóng menu; các menu khác tạm dừng di chuyển/chiến đấu nhưng không dừng hồi phục/tọa thiền.

## Phần khớp đặc tả v2
- Khách: tên 2–12 ký tự, Nam/Nữ, 8 hệ; không đăng ký.
- Hub, NPC, Truyền Tống Trận, shop, hai loại bụi thuốc có thể hái lại (2 giây/lần — thiết kế mới).
- Tọa thiền: 10 tu vi/phút, 2 XP tâm pháp/phút; đi/đánh/chiêu/bị đánh sẽ ngắt.
- Mộc Yêu thường LK1 83 HP; tinh anh LK1 416 HP, ít hơn quái thường.
- Đủ 8 món ở LK1 + tâm pháp: HP 513, MP 193, công 72, thủ 31, tốc chạy 242, crit 13%, tốc đánh 19%, lực chiến 813. Crit 150%.
- 70 ô túi, 10 ô trang bị, nhãn Hạ/Trung/Thượng/Cực phẩm, so sánh khi mặc/tháo. Vòng này chỉ phát đồ Hạ phẩm, chưa có sinh đồ ngẫu nhiên hoặc giao dịch.
- Ba bộ, mỗi bộ tâm pháp + 5 ô độc lập; ngưng giao chiến 10 giây mới chỉnh/đổi. Phi Kiếm 3 kiếm truy đuổi, 6 MP ở LK1/7 LK2, CD 4s, +5% sát thương mỗi Kiếm ý; kiếm tăng 5% tốc đánh/lớp, tối đa 3, mất sau 3 giây không trúng. Cuồng Xung từ Bí Kíp Huyền, 8/9 MP, CD 6s, choáng 0,3 giây và đẩy; không phải Thể hiệu lực 85%.
- Ngưỡng tu vi 3.600 rồi 4.680, tự lên và giữ dư. Các tầng sau dùng ×1,3 là thiết kế mới.
- Mẻ 40s: Huyết ×3 (0–7), Trung hỏa (7,5–14,3), Thanh ×2 (14,7–23,1), Văn hỏa (23,4–31,8), Ngưng đan (32,2–40). Chính xác + thuần thục >60% thành công 5 viên; >90% 10 viên; thành công +1%.
- Shop 5 linh thạch/viên, mốc mua 1/10/50. Đan hồi 30% HP tối đa trong 5s, CD 3s, nhiều mẻ hồi có thể chồng — quy tắc chồng là thiết kế mới.
- Xuất/nhập JSON và tải file save trong Thiết lập là **tính năng mới**. Nhập có kiểm tra schema/cận số; lưu local không mã hóa và không chống sửa save. Không dùng cho dữ liệu riêng tư.

## Tám nhiệm vụ chính
| Nhiệm vụ | Mục tiêu | Thưởng |
|---|---|---|
| Thiếu niên phàm nhân | Gặp Lão nông | 50 tu vi +20 linh thạch |
| Chọn đạo | Xác nhận hệ đã tạo | 150 tu vi |
| Khoác áo lên người | Mặc 8 món | 100 tu vi +30 linh thạch |
| Tọa thiền dẫn khí | Ngồi 10 giây | 100 tu vi |
| Mộc Yêu quấy phá | Hạ 10 Mộc Yêu | 250 tu vi +50 linh thạch + Bí Kíp Huyền |
| Việc vặt trong thôn | Gặp Dược sư Thanh | 150 tu vi |
| Phá tầng thứ nhất | Đạt LK2 | 200 tu vi +50 linh thạch |
| Thảo dược trong vườn | Huyết ×3, Thanh ×2 | 200 tu vi |

Việc ngày riêng: 20 Mộc Yêu → 300 tu vi +5 linh thạch +1 Tu Hành +3 đan. Vòng 1 tính ngày theo UTC (khác ngày máy chủ gốc, chưa xác minh). Thoại và mục tiêu cụ thể của các mốc không được PDF mô tả là nội dung mới, không chép thoại gốc.

## Phân bổ trang bị — công khai phần thiết kế mới
PDF chỉ cho chi tiết riêng Thanh Phong Kiếm và tổng sau 8 món; **7 món Thanh Khê bên dưới, tên gọi và phân bổ là tự thiết kế**.
| Món | Chỉ số |
|---|---|
| Thanh Phong Kiếm (đã có bằng chứng) | Công +26, tốc đánh +14%, crit +8%, HP +8%, thủ +6% |
| Mũ Thanh Khê (mới) | HP +15, MP +8 |
| Áo Thanh Khê (mới) | HP +30, thủ +4 |
| Giày Thanh Khê (mới) | HP +10, thủ +1 |
| Đai Thanh Khê (mới) | HP +20, thủ +2 |
| Nhẫn Thanh Khê (mới) | MP +10 |
| Ngọc Thanh Khê (mới) | MP +15 |
| Phù Thanh Khê (mới) | MP +10, thủ +2 |

Nền hiệu chỉnh mới: HP400, MP150, công38,2857143, thủ20, crit5%, tốc chạy228,3. Cộng phẳng rồi nhân phần trăm kiếm, công ×1,12/tốc chạy ×1,06/tốc đánh +5% từ tâm pháp; làm tròn khi hiển thị. Lực chiến =500+round(313×số món/8)+65×(tầng−1): công thức **mới**, không suy ra từ game gốc. Mỗi tầng tăng HP26/MP13/công8/thủ1 là cân bằng mới; PDF có thay ngọc giữa LK1 và LK2 nên không chứng minh được tăng cấp riêng lẻ như vậy. 7 hệ khác dùng cùng ngân sách chỉ số, chỉ đổi tên vũ khí.

## Cân bằng và bảy hệ tự thiết kế
Mọi sát thương, tầm, tốc độ quái, respawn, XP/drop dưới đây là thiết kế mới vì PDF không công bố công thức.
- Đòn thường: round(công×0,46); crit xác suất theo chỉ số, sát thương ×1,5.
- Quái: 120 tu vi +2 linh thạch/con, hồi sau 4s, mỗi 7 con thêm 1 đan (thưởng slice mới). Thường có 6 Mộc Yêu, 1 tinh anh hiếm hơn; 3 con ở mỗi bãi cao cấp. Hồ Ly LK5 **237 HP** = round(83×1,3^4); Hồn Đăng LK9 **677 HP** = round(83×1,3^8). Không phải HP đã đo từ bản gốc.
- Chiêu mới: chiêu 1 giá8 MP/CD4s/hệ số105% công; chiêu 2 giá12 MP/CD6s/hệ số130%, tầm360. Tâm pháp mới của 7 hệ dùng cùng +12%/+5%/+6% để đối chiếu cân bằng.
| Hệ | Vũ khí | Hai chiêu mới | Cơ chế |
|---|---|---|---|
| Thể | găng | Thiết Thân Phản Kích / Hồi Nguyên Quyền | phản25% ST nhận trong5s; hồi4% HP khi dùng với mục tiêu |
| Hỏa | quạt | Tam Điệp Hỏa / Hỏa Vũ | cháy6% công/s trong5s, cộng dồn |
| Thủy | đàn | Hàn Âm / Băng Tâm | chậm50% trong4s; chiêu2 đóng băng1s |
| Lôi | trượng | Liên Lôi / Lôi Chấn | choáng0,7s; lan2 mục tiêu gần với55% công |
| Ma | quỷ la phiên | Huyết Ẩm / Ma Triều | hồi30% công khi tung chiêu có mục tiêu |
| Mộc | phi tiêu | Độc Đằng / Căn Phược | độc5% công/s trong6s; chiêu2 trói1,5s |
| Phật | tích trượng | Kim Quang / Liên Hoa | chiêu đánh xa360; chiêu2 hệ số130% |

Cách chấm luyện đan mới: mỗi phần Huyết/Thanh và Ngưng đan 1 điểm; mỗi giai đoạn giữ lửa tối đa1 điểm theo thời gian đúng/độ dài cửa sổ; tổng8 điểm →100%, bấm nguyên liệu/ngưng sai cửa sổ −3%/lần. Cần ngưỡng nghiêm ngặt >60 và >90, không phải ≥. Không có bốc thăm RNG sau khi đạt ngưỡng. Reload bỏ mẻ đã tiêu nguyên liệu, không chạy offline.

## Art đã dùng và nguồn
Quyền sử dụng ảnh do chủ chat xác nhận từ chủ game, theo yêu cầu cập nhật. Không tải/trích ảnh từ PDF hay ảnh màn hình đính kèm. Bundle chỉ được dò chuỗi đường dẫn tài sản, không lấy code triển khai.
- https://xuyenkhong2d.com/play/assets/atlas/thon.json?v=mwj41kl0 và thon-0/1/2.webp?v=mwj41kl0: nhà, cây, cổng, trận pháp, lò, bảng tên.
- https://xuyenkhong2d.com/play/assets/atlas/rung.json và rung-0.webp?v=mwj42a9o: cây phong, cầu, đá, miếu, nhãn cổng.
- https://xuyenkhong2d.com/play/assets/maps/thon/minimap.webp?v=mwj41kl0 và /play/assets/maps/rung/minimap.webp: nền map/minimap.
- https://xuyenkhong2d.com/play/costumes/ma-ton/front.png và seated.png: nhân vật/tọa thiền, hiện dùng chung cho các hệ/giới tính.

Atlas được cắt lúc vẽ canvas đúng frame x/y/w/h và anchor trong JSON. Tên file .webp.png phản ánh file PNG do công cụ tải trả về; không làm thay đổi tọa độ frame. Không hotlink ảnh trong bản deploy; mọi ảnh đã commit trong assets/.

**Thiếu/tạm:** sprite quái (Mộc Yêu/Hồ Ly/Hồn Đăng), icon đồ/đan, ảnh UI HUD/menu/nút và hiệu ứng chiêu dùng canvas/CSS tạm; chưa tìm được bộ ảnh phù hợp để tích hợp. Các hướng/chuỗi animation đi/đánh, nhân vật riêng 8 hệ, Nam/Nữ chưa tích hợp: một ảnh front + bob và vòng chém mới. Ground dùng minimap phóng lớn + atlas, chưa ráp đầy đủ tile g_*; vì vậy nền mờ hơn bản gốc và bố trí nhà không phải bản sao tọa độ gốc. Chưa có va chạm/cản cây, tự đi theo đường thẳng. 10 ô trang bị gồm 8 đồ +cánh/linh thú chưa dùng.

## Giới hạn vòng 1 và vòng sau
Chưa làm boss Xích Diễm Lang Vương, Vân Vụ Sơn, PvP, tông môn, PvP Thiên Kiêu; không tự bịa HP/pha boss. Chưa làm mạng nhiều người, chat, kinh tế server, pháp bảo, thú cưỡi, khảm/cường hóa, chế tạo phù, loadout đổi trang bị, rebinding phím. AUTO cơ bản tự tìm/đánh/chiêu/hồi máu, tạm ngắt tay3s, tắt khi hồi sinh; chưa đủ bộ lọc/range/né đòn của UI gốc. Mastery có đếm và thanh, mốc thêm kiếm tầng5; xuyên tầng10 và đầy đủ tiến hóa mastery/tâm pháp tầng cao để vòng sau. Không hứa đây là bản sao chính xác các công thức ẩn.

Xem TESTING.md để biết kết quả kiểm thử thực tế, không coi mục mô tả chức năng này là chứng cứ đã chơi qua.
