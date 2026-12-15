# Ex06 – Plan chỉ ghi "chạy build"

---

## 1. Bảng đối chiếu hành vi spec vs task plan cũ

| Điều trong spec | Task làm việc đó | Cách kiểm hiện tại | Vấn đề |
|-----------------|------------------|--------------------|--------|
| Hành vi 1: Ở màn Phòng họp có 4 ô và nút "Tìm phòng trống" | Task 1 (gom chung) | chạy build | Không tách riêng được; "chạy build" không xác nhận ô nào hiện, label đúng không |
| Hành vi 2: Kết quả chỉ gồm phòng đủ sức chứa và không trùng lịch | Task 1 (gom chung) | chạy build | Logic lọc server không được kiểm độc lập; sai filter không phát hiện được |
| Hành vi 3: Không phòng nào đạt → hiện "Không còn phòng phù hợp" | Task 1 (gom chung) | chạy build | Không có bước kiểm trường hợp rỗng, dễ bỏ sót |
| Hành vi 4: Bấm "Đặt phòng này" → form điền sẵn phòng, ngày, giờ | Task 1 (gom chung) | chạy build | Không rõ dữ liệu nào được truyền sang form; không có cách kiểm |
| Tiêu chí: giờ kết thúc không sau giờ bắt đầu → báo lỗi | Không có task nào | — | **Bỏ sót hoàn toàn** |
| Lọc theo tầng và thiết bị | Task 2 | chạy build | **Ngoài phạm vi spec** – spec không yêu cầu |
| Làm đẹp giao diện | Task 3 | xem thấy ổn | **Ngoài phạm vi spec** – "xem thấy ổn" không đo được |

---

## 2. Bốn câu duyệt plan (Lesson 04)

**Câu 1 – Mỗi hành vi trong spec có task tương ứng không?**
Không. Cả 4 hành vi và tất cả tiêu chí nghiệm thu của spec bị dồn vào Task 1 duy nhất. Hành vi "giờ kết thúc không hợp lệ → báo lỗi" không có task nào xử lý.

**Câu 2 – Có task nào làm điều spec không yêu cầu không?**
Có hai task thừa: Task 2 (lọc theo tầng và thiết bị) và Task 3 (làm đẹp giao diện). Cả hai đều không xuất hiện trong phần "Làm" của spec. Làm thêm những việc này tiêu tốn thời gian và có thể đưa vào code chưa được duyệt.

**Câu 3 – Mỗi task có file sửa cụ thể không?**
Không. Task 1 chỉ ghi "server, src" — đó là hai thư mục lớn gồm nhiều file. Không rõ sửa file nào, thêm endpoint nào, component nào thay đổi.

**Câu 4 – Mỗi task có cách kiểm đủ rõ để người khác làm được không?**
Không. "Chạy build" chỉ xác nhận code không lỗi cú pháp, không xác nhận hành vi đúng. "Xem thấy ổn" là chủ quan và không lặp lại được. Không task nào mô tả dữ liệu đầu vào, thao tác và kết quả mong đợi cụ thể.

---

## 3. Plan mới – agent lập lại theo spec + nhận xét

**Prompt 1 câu giao agent:**
> "Dựa trên spec tìm phòng trống và nhận xét plan cũ dồn hết vào 1 task + làm thừa 2 việc ngoài spec, lập lại plan với mỗi task tương ứng 1 hành vi trong spec, ghi rõ file sửa và cách kiểm bằng thao tác cụ thể."

**Agent đã chọn cách chia như sau:**

| Task | File sẽ sửa | Kết quả mong đợi | Cách kiểm |
|------|-------------|------------------|-----------|
| 1. Thêm endpoint `GET /api/rooms/available?date&start&end&capacity` | `server/index.js` | Trả về mảng phòng đủ sức chứa, không có lịch chưa hủy trùng giờ | Gọi API với date=2026-12-14, start=09:00, end=10:00, capacity=4: không thấy Phòng Sen (đã có lịch 09:00–10:00 capacity 3) |
| 2. Thêm 4 ô tìm kiếm và nút "Tìm phòng trống" lên màn Phòng họp | `src/Rooms.jsx` | Màn Phòng họp có ô ngày, giờ bắt đầu, giờ kết thúc, số người và nút Tìm | Mở trình duyệt: thấy 4 ô và nút; không tìm thì danh sách hiện bình thường |
| 3. Hiện kết quả tìm kiếm; nếu rỗng hiện "Không còn phòng phù hợp" | `src/Rooms.jsx` | Danh sách lọc theo kết quả API; trường hợp rỗng có thông báo đúng chữ | Tìm 8 người: không thấy Phòng Sen; tìm giờ không có phòng: thấy đúng câu "Không còn phòng phù hợp" |
| 4. Validate giờ kết thúc phải sau giờ bắt đầu, báo lỗi nếu sai | `src/Rooms.jsx` | Nút Tìm không gọi API khi giờ không hợp lệ; hiện thông báo lỗi | Nhập start=10:00, end=09:00, bấm Tìm: thấy thông báo lỗi, không có kết quả |
| 5. Bấm "Đặt phòng này" → mở form với phòng, ngày, giờ điền sẵn | `src/Rooms.jsx`, `src/BookingForm.jsx`, `src/main.jsx` | Form nhận `initialRoomId`, `initialDate`, `initialStartTime`, `initialEndTime` từ kết quả tìm | Bấm Đặt phòng này ở phòng A kết quả tìm 14/12 09:00–10:00: form mở với đúng 4 trường điền sẵn |

**Nhận xét về plan mới:**
- 5 task = 5 hành vi trong spec, không thừa, không thiếu
- Mỗi task chỉ sửa 1–2 file, dễ review
- Cách kiểm dùng đúng dữ liệu từ tiêu chí nghiệm thu trong spec

---

## 4. Tự kiểm Task 2 trong plan mới (không viết code)

**Task được chọn:** Task 2 – Thêm 4 ô tìm kiếm và nút "Tìm phòng trống" lên màn Phòng họp

**Các bước kiểm:**

1. Khởi động app (`npm run dev` ở `ex03/app`), mở trình duyệt tại `http://localhost:5173`.
2. Vào tab "Phòng họp".
3. **Kiểm sự tồn tại:** Đếm số ô nhập liệu — phải thấy đúng 4 ô: Ngày, Giờ bắt đầu, Giờ kết thúc, Số người.
4. **Kiểm label:** Đọc nhãn từng ô, so với spec (không được thiếu ô nào trong 4 ô trên).
5. **Kiểm nút:** Thấy nút có chữ "Tìm phòng trống".
6. **Kiểm trạng thái mặc định:** Khi vừa vào tab, chưa bấm Tìm, danh sách phòng hiện bình thường (không bị ẩn hay thay đổi).
7. **Dữ liệu kiểm:** Không cần dữ liệu DB đặc biệt — chỉ cần app chạy được là đủ để kiểm bước 3–6.

**Kết quả mong đợi:** Thấy đủ 4 ô + nút; danh sách phòng không bị ảnh hưởng khi chưa bấm Tìm.

**Kết quả thất bại trông như thế nào:** Thiếu 1 ô, nhãn sai, nút có chữ khác, hoặc danh sách phòng biến mất khi vừa vào tab.
