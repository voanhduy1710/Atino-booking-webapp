# Atino Booking Webapp

> 🇬🇧 English version: [README.md](README.md)

[![Node.js](https://img.shields.io/badge/Node.js-22-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-18-blue.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-38B2AC.svg)](https://tailwindcss.com/)
[![Express](https://img.shields.io/badge/Express-5-black.svg)](https://expressjs.com/)
[![Supabase](https://img.shields.io/badge/Database-Supabase%20Postgres-3ECF8E.svg)](https://supabase.com/)
[![Google Cloud](https://img.shields.io/badge/Storage-Google%20Cloud%20Storage-4285F4.svg)](https://cloud.google.com/storage)
[![Tests](https://img.shields.io/badge/Tests-Vitest-6E9F18.svg)](https://vitest.dev/)

Nền tảng web quản lý đặt lịch giao hàng và tiếp nhận hàng hóa kho vận quy mô doanh nghiệp, được xây dựng cho hoạt động logistics phân phối của Atino, điều phối giữa nhà cung cấp (NCC), người duyệt kho, thủ kho tại cổng và bộ phận quản lý vận hành.

*Bản demo (dữ liệu mẫu):* [demo-booking-vad.vercel.app](https://demo-booking-vad.vercel.app)

---

## Tính năng

- **Đặt lịch giao hàng cho nhà cung cấp** (dòng hàng PO, ma trận size và theo dõi từng đợt giao)
- **Bộ máy kiểm soát công suất kho thông minh** (trần 20.000 sản phẩm/ngày và logic chốt giờ 17:30)
- **Tiếp nhận tại cổng & quét mã QR** (check-in bằng camera và đối soát số lượng thực tế)
- **Xác minh nhập kho** (quy trình duyệt chi tiết theo từng dòng hàng)
- **Lưu trữ chứng từ số** (tải hóa đơn VAT và phiếu giao hàng lên GCS)
- **Phân quyền theo vai trò (RBAC)** (Nhà cung cấp, Người duyệt, Thủ kho, Quản trị viên)
- **Tích hợp ERP & nền tảng** (tra cứu Nhanh.vn, đồng bộ danh mục từ Lark Base và Supabase RLS)
- **Vận hành & báo cáo** (phân tích sản lượng và kết xuất Excel chỉ với một cú nhấp)

---

## Xem trước giao diện

Mọi tên và số liệu trong ảnh đều là dữ liệu mẫu.

![Cổng chào](public/Preview_1.png)

![Đăng ký giao hàng](public/Preview_2.png)

![Hướng dẫn nhà cung cấp](public/Preview_3.png)

![Duyệt hàng tại kho](public/Preview_4.png)

---

## Bắt đầu nhanh

### 1. Yêu cầu hệ thống
- [Node.js](https://nodejs.org/) (v22, cùng phiên bản với Docker image)
- `npm` hoặc `pnpm`
- Thông tin xác thực dự án Supabase
- Service account của Google Cloud Storage (để tải chứng từ lên)

### 2. Clone và cài đặt thư viện
```bash
git clone https://github.com/voanhduy1710/Atino-booking-webapp.git
cd Atino-booking-webapp
npm install
```

### 3. Cấu hình biến môi trường
Sao chép tệp môi trường mẫu và điền thông tin xác thực của dự án:
```bash
cp .env.example .env
```

| Biến | Dùng cho |
|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Kết nối Supabase của frontend |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Kết nối Supabase của backend (service role key chỉ nằm trên máy chủ) |
| `AUTH_JWT_SECRET` | Ký phiên đăng nhập, ít nhất 32 ký tự ngẫu nhiên |
| `AUTH_SUPERADMIN_USERNAME`, `STAFF_USERS` | Tài khoản quản trị đầu tiên, xem bên dưới |
| `GCS_BUCKET`, `GCS_SERVICE_ACCOUNT_JSON` | Lưu trữ hóa đơn VAT và phiếu giao hàng |
| `LARK_*` | Danh mục sản phẩm từ Lark Base (tùy chọn) |
| `NHANH_*` | Tra cứu phiếu nháp trên Nhanh.vn (tùy chọn) |

Không có tài khoản hay mật khẩu mặc định. Tạo mã băm cho mật khẩu quản trị của riêng bạn rồi đưa vào `STAFF_USERS`:
```bash
npx tsx -e "import('./server/lib/password.ts').then(m => m.hashPassword(process.argv[1])).then(console.log)" "your-own-password"
```

Các tài khoản khác do quản trị viên này tạo trong ứng dụng.

Cơ sở dữ liệu nằm trong `supabase/migrations`. Các migration này mở rộng những bảng gốc (`warehouses`, `suppliers`, `supplier_accounts`, `bookings`, `booking_items`...), các cột được liệt kê trong `src/shared/types/database.ts`.

### 4. Chạy trên máy cục bộ
Khởi động các máy chủ phát triển:
```bash
# Start Vite frontend dev server (http://localhost:5173)
npm run dev

# Start Express backend API (http://localhost:3001)
npm run server:dev
```
Mở [http://localhost:5173](http://localhost:5173) trên trình duyệt.

---

## Docker

`Dockerfile` build frontend và phục vụ cùng API trong một container, ví dụ trên Google Cloud Run. Máy chủ lắng nghe ở cổng `PORT` (3001 nếu không đặt). Các biến còn lại được đọc khi container khởi động.

Các biến `VITE_*` được đưa vào frontend lúc build. `Dockerfile` chưa nhận các biến này: hãy thêm chúng dưới dạng build argument (`ARG` và `ENV`) ở giai đoạn đầu trước khi tự build image.

```bash
docker build -t booking-webapp .
```

---

## Kiểm thử & Chất lượng mã nguồn

```bash
# Run unit tests via Vitest
npm test

# Run tests in interactive watch mode
npm run test:watch

# Run Playwright end-to-end tests
npm run test:e2e

# Run fast linter checks
npm run lint

# Check TypeScript types of the frontend, then of the backend
npx tsc -b
npm run server:typecheck

# Build production bundle
npm run build
```

---

## Cấu trúc dự án

```text
Atino-booking-webapp/
├── public/                     # Static brand assets and preview images
├── server/                     # Express backend source code
│   ├── config/                 # Capabilities & storage configuration
│   ├── etl/                    # Nhanh product data mapping
│   ├── lib/                    # GCS, JWT, Supabase, and resilient fetch helpers
│   ├── routes/                 # Express API routes (auth, booking, receiver, etc.)
│   └── index.ts                # Server entry point
├── src/                        # React frontend source code
│   ├── app/                    # Routing, providers, and main application entry
│   ├── features/               # Feature-based domain modules
│   │   ├── accounts/           # User management
│   │   ├── admin/              # Admin dashboard & reports
│   │   ├── auth/               # Login, role guards
│   │   ├── booking/            # Supplier booking form & confirmation
│   │   ├── home/               # Public landing & user guides
│   │   ├── notifications/      # Notification panels
│   │   ├── productProcess/     # Product process catalog
│   │   ├── supplier/           # Supplier management views
│   │   └── warehouse/          # Reviewer & receiver workflows
│   └── shared/                 # Shared UI components, hooks, utilities, and types
├── supabase/                   # Supabase migrations and database functions
├── tests/                      # Playwright end-to-end tests
├── Dockerfile                  # Production container definition
├── .env.example                # Names of all settings
└── package.json                # Project metadata and dependencies
```
