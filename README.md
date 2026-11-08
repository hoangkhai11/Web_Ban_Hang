# GICUNGCO — Website bán máy tính, laptop & linh kiện

Website thương mại điện tử B2C gồm hai phần dùng chung một REST API: **cửa hàng** cho khách mua hàng và **trang quản trị** cho Admin quản lý hàng hóa, kho, đơn hàng.

| Thành phần | Công nghệ | Địa chỉ khi chạy |
|---|---|---|
| [Front-end](Front-end/) | React 19, TypeScript, Vite, Tailwind CSS, React Router | http://localhost:5173 |
| [Back-end](Back-end/) | NestJS, Prisma ORM, JWT | http://localhost:3000/api |
| Cơ sở dữ liệu | MySQL 8, 12 bảng | localhost:3306 |

## Chạy dự án lần đầu

**Cần cài sẵn:** Node.js 20 trở lên và MySQL 8.

**Bước 1. Tạo database** (chỉ làm một lần). Chạy lệnh dưới, hoặc tạo database `gicungco` bằng MySQL Workbench nếu máy không có lệnh `mysql`:

```bash
mysql -uroot -p -e "CREATE DATABASE gicungco CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"
```

**Bước 2. Cấu hình Back-end:** sao chép file mẫu rồi sửa 2 dòng bắt buộc.

```bash
cd Back-end
cp .env.example .env
```

Trong `Back-end/.env`:
- `DATABASE_URL`: thay `YOUR_PASSWORD` bằng mật khẩu MySQL. Ký tự đặc biệt phải mã hóa, ví dụ `@` viết thành `%40`.
- `JWT_SECRET`: một chuỗi ngẫu nhiên dài. Thiếu biến này thì API không khởi động.

**Bước 3. Chạy Back-end** (cửa sổ terminal thứ nhất):

```bash
cd Back-end
npm install
npm run db:migrate     # tạo bảng
npm run db:seed        # nạp dữ liệu mẫu (xóa dữ liệu cũ trong các bảng)
npm run start:dev      # API chạy tại http://localhost:3000/api
```

**Bước 4. Chạy Front-end** (cửa sổ terminal thứ hai):

```bash
cd Front-end
npm install
npm run dev            # mở http://localhost:5173
```

Khi chạy dev, Vite tự chuyển các request `/api` sang Back-end nên không cần cấu hình thêm.

### Tài khoản và địa chỉ để thử

| Mục đích | Địa chỉ | Tài khoản |
|---|---|---|
| Cửa hàng | http://localhost:5173 | `khachhang@gicungco.vn` / `Khach@123` |
| Trang quản trị | http://localhost:5173/admin | `admin@gicungco.vn` / `Admin@123` |
| Tài liệu API (Swagger) | http://localhost:3000/api/docs | Bấm **Authorize**, dán `accessToken` lấy từ API đăng nhập |
| Kiểm tra API và MySQL | http://localhost:3000/api/health | Không cần |

Tài khoản trên chỉ có sau khi chạy `npm run db:seed`. Trang đăng nhập chỉ gợi ý tài khoản demo khi chạy dev, bản build production không chứa thông tin này.

## Khi lấy code mới về

Mỗi lần pull code, chạy lại trong `Back-end`:

```bash
npm install
npm run db:migrate     # thêm bảng / cột mới, KHÔNG xóa dữ liệu
```

Bỏ qua bước này thì API có thể báo lỗi thiếu cột, ví dụ đăng nhập lỗi 500.

## Cấu hình `Back-end/.env`

| Biến | Bắt buộc | Ý nghĩa |
|---|---|---|
| `DATABASE_URL` | Có | Chuỗi kết nối MySQL |
| `JWT_SECRET` | Có | Khóa ký token đăng nhập |
| `JWT_EXPIRES_IN` | Không | Hạn token khách hàng, mặc định `7d`. Token Admin luôn hạn 8 giờ |
| `PORT` | Không | Cổng API, mặc định `3000` |
| `CORS_ORIGIN` | Không | Domain Front-end được gọi API, phân tách bằng dấu phẩy |
| `UPLOAD_DIR` | Không | Thư mục lưu ảnh sản phẩm tải lên, mặc định `uploads` |
| `OTP_DEMO_MODE` | Không | `true` thì hiện mã OTP ngay trên trang khi chưa cấu hình email/SMS. Chỉ dùng khi demo |
| `SMTP_*`, `MAIL_FROM` | Không | Gửi mã quên mật khẩu qua email |
| `TWILIO_*` | Không | Gửi mã quên mật khẩu qua SMS |

Nếu không cấu hình email hoặc SMS, mã OTP chỉ được ghi ra log của Back-end. Mã có hiệu lực 10 phút, sai tối đa 5 lần, mỗi lần gửi mã mới cách nhau ít nhất 60 giây.

Khi deploy Front-end và Back-end ở hai địa chỉ khác nhau: đặt `VITE_API_URL` cho Front-end (ví dụ `https://api.example.com/api`) và thêm domain Front-end vào `CORS_ORIGIN`.

## Kiểm thử

| Lệnh | Thư mục | Kiểm tra gì | Cần Back-end chạy |
|---|---|---|---|
| `npm test` | Front-end | 35 test component và logic | Không |
| `npm run test:api` | Back-end | 103 kiểm tra API end-to-end | Có, kèm `OTP_DEMO_MODE=true` |
| `npm run test:e2e` | Front-end | 20 kiểm tra trên Chrome với bản build | Có, kèm `npm run build` và `npm run preview` |
| `npm run build` | Cả hai | Kiểm tra TypeScript và build | Không |

`test:api` và `test:e2e` tạo đơn hàng, tài khoản thật trong database. Nên chạy trên một database riêng, xem cách làm trong [docs/kiem-thu.md](docs/kiem-thu.md).

## Tính năng

**Khách hàng**
- Duyệt sản phẩm theo danh mục 2 cấp; tìm theo tên, mã hoặc thông số.
- Lọc theo thương hiệu, khoảng giá, cấu hình, còn hàng, khuyến mãi; sắp xếp và phân trang.
- Giỏ hàng, gợi ý phụ kiện mua kèm, đặt hàng thanh toán khi nhận hàng (COD).
- Đăng ký, đăng nhập, đăng xuất; quên mật khẩu bằng mã OTP 6 số qua email hoặc SMS.
- Sửa thông tin cá nhân, xem lịch sử và trạng thái đơn, hủy đơn khi còn chờ xác nhận.

**Quản trị viên**
- Dashboard theo kỳ 7, 30, 90 ngày: doanh thu, số đơn, tỷ lệ hủy, top 5 bán chạy, giá trị tồn kho, hàng sắp hết.
- Hàng hóa: thêm, sửa, xóa, nhân bản sản phẩm, tải ảnh; quản lý danh mục.
- Kho hàng: nhập, xuất, kiểm kê; lịch sử kho kèm người thực hiện; xuất báo cáo CSV.
- Đơn hàng: xử lý theo quy trình Chờ xác nhận → Đã xác nhận → Đang chuẩn bị → Đang giao → Hoàn thành (hoặc Hủy); đối soát thanh toán; in hóa đơn; xuất CSV.
- Khách hàng, chương trình khuyến mãi và phí vận chuyển.

## Bảo mật

- Mật khẩu và mã OTP chỉ lưu bản băm bcrypt.
- Đăng nhập bằng JWT gửi qua header `Authorization`. Đăng xuất hoặc đổi mật khẩu làm mọi token cũ của tài khoản mất hiệu lực.
- Quyền Admin được kiểm tra ở Back-end cho từng API, không chỉ ẩn nút trên giao diện.
- Giá, khuyến mãi, tổng tiền luôn tính lại ở server; trường lạ client gửi lên bị loại bỏ.
- Giới hạn số lần gọi đăng nhập, đăng ký, quên mật khẩu; Helmet, CORS whitelist, CSP ở bản build.
- File `.env` không được đưa lên Git, chỉ commit `.env.example`.

Các lỗi còn tồn đọng được ghi trong [docs/qa/03-bug-report.md](docs/qa/03-bug-report.md).

## Cấu trúc thư mục

```
├── Back-end/
│   ├── prisma/        schema.prisma, migrations/, seed.ts và dữ liệu mẫu
│   ├── src/           auth, products, categories, promotions, orders, admin, common, prisma
│   └── test/          api-test.mjs: kiểm thử API end-to-end
├── Front-end/
│   ├── src/           pages, components, context, services (gọi API), lib, hooks
│   └── test/          test component, test/e2e/ kịch bản Chrome
├── docs/              phân tích, sơ đồ UML, kiểm thử, báo cáo QA
└── LICENSE
```

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| Back-end báo không kết nối được MySQL | Kiểm tra dịch vụ MySQL đang chạy và mật khẩu trong `DATABASE_URL`; ký tự đặc biệt phải mã hóa URL |
| Đăng nhập lỗi 500, log báo thiếu cột | Chạy `npm run db:migrate` trong `Back-end` |
| Giao diện báo "Không kết nối được máy chủ" | Back-end chưa chạy hoặc không chạy ở cổng 3000 |
| Đăng nhập trả lỗi 429 | Thao tác quá nhiều lần, chờ 1 phút |
| Không nhận được mã OTP | Chưa cấu hình `SMTP_*` / `TWILIO_*`: xem mã trong log Back-end, hoặc bật `OTP_DEMO_MODE="true"` khi demo |
| Cổng 3000 hoặc 5173 đang bận | Tắt chương trình đang dùng cổng, hoặc đổi `PORT` trong `.env` |

## Tài liệu chi tiết

| Tài liệu | Nội dung |
|---|---|
| [Back-end/README.md](Back-end/README.md) | ERD, danh sách API, quy tắc lỗi và nghiệp vụ |
| [Front-end/README.md](Front-end/README.md) | Cấu trúc thư mục và quy tắc nghiệp vụ phía giao diện |
| [docs/phan-tich-he-thong.md](docs/phan-tich-he-thong.md) | Yêu cầu, đối tượng, quan hệ, luồng xử lý chính |
| [docs/bo-cuc-va-usability.md](docs/bo-cuc-va-usability.md) | Bố cục giao diện và số thao tác của luồng chính |
| [docs/so-do/](docs/so-do/) | Sơ đồ lớp UML, lưu đồ thuật toán, file MySQL Workbench và SQL tạo CSDL |
| [docs/kiem-thu.md](docs/kiem-thu.md) | Cách chạy kiểm thử, kết quả, phân tích ca lỗi và thành công |
| [docs/qa/](docs/qa/) | Test plan, 474 test case, bug report, báo cáo tổng hợp, bộ Postman |

## Giấy phép

Phát hành theo giấy phép MIT, xem [LICENSE](LICENSE).
