<div align="center">
  <img src="public/assets/img/ong-vang-hoang-mai.png" width="108" alt="Ong vàng Hoàng Mai">
  <h1>Vườn Toán Lớp 3</h1>
  <p>Trường Tiểu học Hoàng Mai · KTPMUD · BKT-2 · Track B · Nhóm 01</p>
  <p>
    <a href="#chạy-nhanh">Chạy nhanh</a> ·
    <a href="#bài-tập-ước-lượng">Bài tập ước lượng</a> ·
    <a href="#cách-tính-điểm">Cách tính điểm</a> ·
    <a href="#kiểm-thử">Kiểm thử</a> ·
    <a href="#tài-liệu">Tài liệu</a>
  </p>
</div>

**39 × 6 gần bằng bao nhiêu?** Nếu làm tròn 39 thành 40, em có thể nhẩm ngay 40 × 6 = 240. Sau đó, em tính được kết quả chính xác là 234. Hai con số gần nhau đến mức nào?

Đó là cách học sinh luyện **ước lượng trước khi tính đúng** trong Track B. Sau khi nộp bài, các em biết mình đã ước lượng sát đến đâu và tính đúng hay sai ở từng câu.

> [!NOTE]
> Đây là bản thực hành phát triển từ bản sao đóng băng của Vườn Toán cho Hackathon môn Kỹ thuật Phần mềm Ứng dụng. Dự án dùng dữ liệu giả lập, đã thay tên và ảnh thật, không kết nối với cơ sở dữ liệu đang vận hành. Sinh viên làm trên bản fork của nhóm và nộp qua `ktpmud-project` theo `nop_bai.md`. Không gửi pull request vào ứng dụng Vườn Toán thật.

## Chạy nhanh

Dự án yêu cầu Node.js từ phiên bản 18. Để dùng cùng phiên bản với GitHub Actions, hãy chọn **Node.js 22**. Chạy hai lệnh sau trong thư mục gốc của dự án.

```bash
npm ci
npm start
```

Mở [localhost:3000](http://localhost:3000) và đăng nhập bằng một tài khoản mẫu. Lần đầu khởi động, máy chủ tự tạo tệp SQLite `data/vuon-toan.db` và nạp dữ liệu.

| Vai trò | Tên đăng nhập | Mật khẩu | Có thể làm gì? |
|---|---|---|---|
| Học sinh lớp 3A2 | `hocsinh01` đến `hocsinh99` | `123456` | Học bài, luyện tập, làm bài kiểm tra, chơi trò chơi và xem bảng xếp hạng |
| Giáo viên | `giaovien01` | `123456` | Quản lý tài khoản, bài học và bộ đề, theo dõi tiến độ lớp và xuất báo cáo CSV |

**Trò chơi.** Học sinh có thể luyện nhân và chia qua Bắn Bóng, Đua Xe, Lật Thẻ Trí Nhớ và Câu Cá. Máy chủ lưu điểm và chỉ cộng sao cho phần vượt kỷ lục cũ của từng trò.

> [!IMPORTANT]
> Các tài khoản trên chỉ dùng để thử nghiệm. Trước khi đưa ứng dụng lên Internet, hãy đổi mật khẩu mẫu và đặt `SESSION_SECRET` thành một chuỗi bí mật dài. Xem [hướng dẫn triển khai](DEPLOY.md).

## Bài tập ước lượng

Đăng nhập bằng tài khoản học sinh, mở **Luyện Tập & Kiểm Tra** → **Vào bài ước lượng** → **Bắt đầu lượt mới**. Phiếu gồm **6 phép nhân và 6 phép chia hết**. Mỗi câu dùng một số có nhiều chữ số nhân hoặc chia cho một số có một chữ số.

**Chưa thấy nút vào bài?** Phiếu thuộc Bài 10. Với dữ liệu mẫu, học sinh cần hoàn thành Bài 9 để mở khóa. Các phiếu luyện tập cũ vẫn có trên cùng trang.

| Bước | Thao tác | Điều cần nhớ |
|---|---|---|
| 1. Ước lượng | Nhập số gần đúng rồi chọn **Xác nhận ước lượng**. | Máy chủ khóa giá trị này trước khi mở ô tính chính xác. |
| 2. Tính chính xác | Nhập kết quả rồi chọn **Câu tiếp theo**. | Máy chủ lưu kết quả. Ở câu 12, chọn **Lưu và xem lại**. |
| 3. Xem lại | Chọn câu cần sửa, nhập lại kết quả và chọn **Lưu thay đổi**. | Chỉ sửa được phần tính chính xác. Ước lượng vẫn giữ nguyên. |
| 4. Nộp bài | Chọn **Nộp bài** khi đã lưu đủ 12 câu. | Lúc này máy chủ mới trả đáp án, điểm và hai nhận xét cho từng câu. |

Khi tải lại trang, ứng dụng mở bước đầu tiên chưa hoàn thành, màn hình xem lại hoặc kết quả đã nộp. **Nội dung đang gõ nhưng chưa lưu có thể mất.** Chọn **Làm lượt mới** để thử cách ước lượng khác mà vẫn giữ lịch sử lượt cũ.

## Cách tính điểm

Mỗi câu có tối đa **10 điểm**. Phần ước lượng và phần tính chính xác có trọng số bằng nhau. Để tính sai số tương đối, lấy độ chênh lệch giữa ước lượng và đáp án đúng chia cho đáp án đúng, rồi nhân với 100%.

| Sai số tương đối | Điểm ước lượng | Nhận xét |
|---|---:|---|
| Từ 0% đến 10% | 10 | Ước lượng tốt |
| Trên 10% đến 20% | 7 | Ước lượng khá gần |
| Trên 20% đến 30% | 3 | Ước lượng còn lệch |
| Trên 30% | 0 | Ước lượng chưa hợp lý |

Phần tính chính xác được **10 điểm nếu đúng** và **0 điểm nếu sai**. Điểm của câu là trung bình cộng của hai phần.

> **Ví dụ với 39 × 6 = 234**
>
> - Nếu ước lượng **240**, em lệch 6 đơn vị, tương đương khoảng **2,56%**. Em được 10 điểm ước lượng. Nếu tính đúng **234**, em được **10/10** cho câu này.
> - Nếu ước lượng **200** rồi vẫn tính đúng **234**, sai số khoảng **14,53%**. Điểm của câu là **(7 + 10) / 2 = 8,5/10**.

Máy chủ quy đổi tổng điểm của 12 câu sang phần trăm và làm tròn đến số nguyên gần nhất. Từ **50%**, bài học được ghi nhận hoàn thành. Học sinh chỉ nhận thêm sao khi vượt điểm cao nhất trước đó của bài học. Gửi lại cùng một bài đã nộp không cộng sao lần nữa.

## Kiểm thử

Sau khi chạy `npm ci`, dùng các lệnh sau trong thư mục gốc. Hai bộ kiểm thử tự tạo cơ sở dữ liệu SQLite tạm và tự khởi động máy chủ khi cần.

```bash
npm test
npx playwright install chromium
npm run test:ui
```

| Lệnh | Phạm vi | Kết quả ghi nhận trong [báo cáo V1](TEST_REPORT.md) |
|---|---|---:|
| `npm test` | Quy tắc chấm điểm, dữ liệu đầu vào, API, lưu lượt làm và nâng cấp SQLite | 16/16 nhóm đạt |
| `npm run test:ui` | Thao tác bàn phím, xem lại, tải lại, lỗi mạng và các phiếu cũ | 3/3 nhóm đạt |

Có thể đặt `UI_ARTIFACT_DIR` để lưu ảnh kiểm thử giao diện. [GitHub Actions](.github/workflows/test.yml) chạy cả hai bộ khi có pull request hoặc khi đẩy thay đổi lên `main`.

## Mã nguồn và dữ liệu

Giao diện dùng HTML, JavaScript và Tailwind CSS. Máy chủ Node.js dùng Express để phục vụ giao diện và API, chấm bài và lưu tiến độ vào SQLite.

| Muốn tìm hiểu | Bắt đầu từ |
|---|---|
| Khởi động ứng dụng và nạp dữ liệu | [server/index.js](server/index.js) · [server/db.js](server/db.js) |
| Đăng nhập, bài học, trò chơi và quản lý lớp | [server/auth.js](server/auth.js) · [server/api.js](server/api.js) |
| Mở phiếu và làm bài ước lượng | [estimation-entry.js](public/assets/js/pages/estimation-entry.js) · [estimation-player.js](public/assets/js/pages/estimation-player.js) · [estimation.css](public/assets/css/estimation.css) |
| Kiểm tra bộ câu hỏi và tính điểm | [estimation-data.js](server/estimation-data.js) · [estimation-scoring.js](server/estimation-scoring.js) |
| Khóa ước lượng, lưu kết quả và nộp bài | [estimation-api.js](server/estimation-api.js) · [estimation-service.js](server/estimation-service.js) |
| Các tình huống kiểm thử | [tests/](tests/) |

<details>
<summary><strong>Tra cứu API chính</strong></summary>

Các đường dẫn dưới đây đã bao gồm tiền tố `/api`. Bộ bài ước lượng có mã `phieu-uoc-luong-v1`.

| Phương thức | Đường dẫn | Chức năng |
|---|---|---|
| GET | `/api/health` | Kiểm tra máy chủ |
| POST | `/api/auth/login`, `/api/auth/logout` | Đăng nhập hoặc đăng xuất |
| GET | `/api/auth/me` | Xem tài khoản đang đăng nhập |
| GET | `/api/lessons`, `/api/me/progress` | Xem bài học, trạng thái mở khóa và tiến độ |
| GET | `/api/question-sets/:setId/questions` | Lấy câu hỏi, không kèm đáp án |
| POST | `/api/estimation-runs` | Tạo lượt làm mới |
| GET | `/api/estimation-runs/:runId` | Khôi phục lượt làm |
| POST | `/api/estimation-runs/:runId/estimates/:questionId` | Xác nhận và khóa ước lượng |
| PUT | `/api/estimation-runs/:runId/answers/:questionId` | Lưu hoặc sửa kết quả tính trước khi nộp |
| POST | `/api/submissions` | Nộp bài và nhận kết quả |
| GET | `/api/leaderboard` | Xem bảng xếp hạng |
| GET, POST | `/api/teacher/students` | Xem danh sách hoặc tạo tài khoản học sinh |
| POST | `/api/teacher/students/:id/reset-password` | Đặt lại mật khẩu học sinh |
| GET | `/api/teacher/analytics` | Xem thống kê lớp |

</details>

<details>
<summary><strong>Nạp dữ liệu và xử lý lỗi khi nâng cấp SQLite</strong></summary>

- **Dữ liệu ban đầu.** [seed.json](data/seed.json) chứa tài khoản, bài học và bộ đề mẫu. Riêng 12 câu ước lượng lấy từ [estimation-fixtures.json](data/estimation-fixtures.json). Không chép thêm các câu này vào `seed.json`.
- **Cơ sở dữ liệu đã có.** Khi khởi động, máy chủ tạo bảng `estimation_runs` nếu cần, bổ sung câu còn thiếu và đối chiếu dữ liệu trong cùng một giao dịch. Chạy lại không tạo bản ghi trùng. Tài khoản, câu hỏi và lịch sử cũ được giữ lại.
- **Dữ liệu không khớp.** Nếu thiếu bài học, cấu trúc bảng không phù hợp hoặc nội dung khác phiên bản đã phát hành, máy chủ dừng khởi động. Hãy kiểm tra mã câu, trường dữ liệu được báo và bản sao lưu. Không xóa hoặc ghi đè cơ sở dữ liệu để bỏ qua lỗi.
- **Lượt đang làm.** Mỗi lượt giữ một bản sao bộ câu hỏi tại thời điểm bắt đầu. Nếu dữ liệu bị sửa sau khi máy chủ khởi động, hệ thống kiểm tra lại khi đọc đề hoặc tạo lượt mới. Muốn thay đổi bộ đã phát hành, hãy dùng mã hoặc phiên bản mới và rà soát quy trình chuyển đổi dữ liệu.

Có thể đặt `DB_PATH` để chọn vị trí lưu SQLite và `PORT` để đổi cổng mặc định. Khi thay đổi giao diện, chạy `npm run build:css` để tạo lại CSS tĩnh.

</details>

## Tài liệu

| Chủ đề | Tài liệu liên quan |
|---|---|
| Phạm vi Track B | [Yêu cầu và tiêu chí nghiệm thu](REQUIREMENTS.md) · [Quyết định thiết kế](DECISIONS.md) |
| Kiến trúc | [Kiến trúc bản gốc](docs/architecture-reference.md) · [Giải thích mã nguồn](GIAI-THICH-SOURCE-CODE.md) |
| Kiểm chứng | [Kế hoạch kiểm thử](TEST_PLAN.md) · [Kết quả và giới hạn kiểm thử](TEST_REPORT.md) |
| Vận hành | [Thêm bài học và câu hỏi](HUONG-DAN-THEM-BAI.md) · [Triển khai](DEPLOY.md) |
| Quá trình thực hiện | [Khai báo sử dụng AI](AI_USE.md) |
