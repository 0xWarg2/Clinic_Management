# TÀI LIỆU ĐẶC TẢ YÊU CẦU SẢN PHẨM (PRD)
## DENTAL CLINIC MANAGEMENT SYSTEM (DCMS)

---

## 1. THÔNG TIN CHUNG (OVERVIEW)

* **Tên dự án:** Hệ thống Quản lý Phòng Khám Nha Khoa - Dental Clinic Management System (DCMS)
* **Mục tiêu cốt lõi:** Số hóa và tự động hóa toàn bộ quy trình vận hành và quản lý của phòng khám nha khoa. Từ khâu khách hàng đặt lịch trực tuyến, lễ tân tiếp đón, bác sĩ khám bệnh, đến quản lý đơn thuốc, dịch vụ và xuất hóa đơn.
* **Công nghệ sử dụng (Tech Stack):**
  * **Frontend:** ReactJS khởi tạo bằng Vite, kết hợp Tailwind CSS để tối ưu style ứng dụng và Shadcn/UI cho các component giao diện hiện đại, tái sử dụng cao.
  * **Backend:** NestJS (Node.js framework) với kiến trúc Module hóa chặt chẽ.
  * **Database:** PostgreSQL (Lưu trữ và Hosting trên nền tảng **Supabase**).
  * **ORM:** Prisma (lựa chọn ưu tiên vì khả năng generate type an toàn) hoặc TypeORM.

---

## 2. KIẾN TRÚC HỆ THỐNG (ARCHITECTURE)

Hệ thống được thiết kế theo mô hình Client-Server hiện đại, tách biệt hoàn toàn giữa Frontend và Backend, giúp dễ dàng bảo trì và mở rộng:

1. **Client (Frontend):** Ứng dụng Single Page Application (SPA) xây dựng bằng ReactJS, giao tiếp với Backend thông qua các API chuẩn RESTful. Xử lý hiển thị giao diện động và mượt mà.
2. **Server (Backend):** NestJS đảm nhận xử lý Business Logic (logic nghiệp vụ), chịu trách nhiệm bảo mật (Authentication) và phân quyền chi tiết (Authorization) người dùng qua JWT.
3. **Database:** Supabase cung cấp cơ sở dữ liệu PostgreSQL tập trung, an toàn, hỗ trợ backup tự động.

---

## 3. ĐỐI TƯỢNG NGƯỜI DÙNG & TÍNH NĂNG CHI TIẾT (FEATURES)

Hệ thống phân chia rõ ràng thành 4 phân hệ chính tương ứng với quyền hạn của từng nhóm người dùng:

### 3.1. Phân hệ Khách hàng (Guest & Customer)
Khách hàng truy cập hệ thống để tra cứu thông tin và sử dụng dịch vụ trực tuyến.
* **Trang chủ công khai (Landing Page):** 
  * Xem thông tin giới thiệu chung về phòng khám.
  * Xem thời gian hoạt động làm việc.
  * Xem danh sách các dịch vụ đang cung cấp và bảng giá tham khảo công khai.
* **Đặt lịch hẹn trực tuyến (Booking):**
  * Tra cứu thông tin và lựa chọn bác sĩ khám bệnh mong muốn.
  * Lựa chọn dịch vụ nha khoa cụ thể hoặc chọn gói khám tổng quát.
  * Xem lịch trống thực tế của bác sĩ và đặt lịch theo khung giờ phù hợp.
* **Cổng thông tin khách hàng (Customer Portal):** 
  * Khách hàng đăng nhập để quản lý tài khoản cá nhân.
  * Xem lại lịch sử các cuộc hẹn đã đặt (sắp xếp theo thời gian).
  * Tra cứu đơn thuốc đã được bác sĩ kê sau mỗi lần khám.

### 3.2. Phân hệ Lễ tân / Quản lý quầy (Staff / Receptionist)
Nhân viên lễ tân trực tại phòng khám để điều phối luồng bệnh nhân.
* **Bảng điều khiển (Dashboard):** Xem nhanh các số liệu thống kê trong ngày, danh sách khách hàng đã đặt lịch khám hôm nay.
* **Quản lý check-in:** 
  * Xác nhận bệnh nhân đã tới phòng khám (chuyển trạng thái lịch hẹn).
  * Điều phối sắp xếp bệnh nhân vào phòng khám/phòng chờ của bác sĩ.
* **Đặt lịch hẹn trực tiếp (Walk-in & Call Booking):** 
  * Tạo lịch hẹn mới ngay trên hệ thống cho khách vãng lai hoặc khách hàng gọi điện thoại tới phòng khám.

### 3.3. Phân hệ Bác sĩ (Doctor)
Dành riêng cho y bác sĩ để thực hiện công tác chuyên môn.
* **Quản lý ca khám:** Xem danh sách chờ những bệnh nhân đã được lễ tân điều phối vào ca của mình.
* **Hồ sơ bệnh án điện tử:** 
  * Truy cập lịch sử khám bệnh trước đây của bệnh nhân.
  * Nhập liệu tình trạng, nội dung chẩn đoán sau quá trình thăm khám.
  * Lên phác đồ điều trị (Treatment Plan).
* **Chỉ định dịch vụ & Kê đơn:** 
  * Chọn nhanh các dịch vụ lâm sàng cần làm thêm (Chụp X-quang, cạo vôi răng, v.v.).
  * Kê đơn thuốc điện tử cho bệnh nhân từ danh mục thuốc có sẵn của phòng khám.

### 3.4. Phân hệ Quản trị viên (Admin)
Quản trị tối cao của hệ thống, thiết lập dữ liệu nền tảng.
* **Quản lý danh mục cốt lõi:** 
  * Quản lý Dịch vụ (Thêm/Sửa/Xóa tên dịch vụ, mô tả, đơn giá).
  * Quản lý Danh mục Thuốc (Tên thuốc, số lượng, đơn vị tính, đơn giá).
* **Quản lý nhân sự & Phân quyền:** 
  * Cấp phát tài khoản mới cho Bác sĩ, Nhân viên Lễ tân.
  * Thu hồi quyền truy cập hoặc thiết lập vai trò cụ thể cho nhân sự.
* **Báo cáo thống kê:** Theo dõi số lượng lịch hẹn, doanh thu (tùy chọn mở rộng).

---

## 4. THIẾT KẾ CƠ SỞ DỮ LIỆU (DATABASE SCHEMA)

Sử dụng PostgreSQL (Supabase) với các bản đồ quan hệ (ERD) cơ bản dự kiến như sau:

```sql
-- 1. Profiles (Dùng chung cho mục đích Authentication & Authorization)
Table profiles {
  id uuid primary_key           -- Liên kết với Auth.Users của Supabase
  full_name text
  role enum('admin', 'doctor', 'staff', 'customer')
  phone text
  created_at timestamp
}

-- 2. Services (Danh mục dịch vụ nha khoa)
Table services {
  id serial primary_key
  name text
  description text
  price numeric
  is_active boolean             -- Cho phép ẩn/hiện dịch vụ
}

-- 3. Appointments (Quản lý Lịch hẹn)
Table appointments {
  id serial primary_key
  customer_id uuid              -- Liên kết tới Profiles
  doctor_id uuid                -- Liên kết tới Profiles (role = doctor)
  service_id int                -- Liên kết tới Services
  appointment_date timestamp
  status enum('pending', 'confirmed', 'completed', 'cancelled')
  notes text                    -- Ghi chú thêm từ khách / lễ tân
}

-- 4. MedicalRecords (Bệnh án điện tử)
Table medical_records {
  id serial primary_key
  appointment_id int            -- Liên kết tới Appointments
  diagnosis text                -- Chẩn đoán y khoa
  treatment_plan text           -- Phác đồ điều trị dự kiến
  created_at timestamp
  updated_at timestamp
}

-- 5. Prescriptions (Đơn thuốc)
Table prescriptions {
  id serial primary_key
  record_id int                 -- Liên kết tới MedicalRecords
  medicine_name text
  quantity int
  unit_price numeric
  is_paid boolean default false
}
```

---

## 5. CẤU TRÚC THƯ MỤC DỰ KIẾN (PROJECT STRUCTURE)

Dự án áp dụng mô hình monorepo hoặc chia thành 2 thư mục độc lập để quản lý mã nguồn dễ dàng.

### 5.1. Backend (NestJS)
Áp dụng Domain-driven Design cơ bản thông qua cấu trúc Modules của NestJS:
```text
backend-src/
├── src/
│   ├── modules/
│   │   ├── auth/          # Logic Đăng ký, Đăng nhập (JWT), Guards phân quyền bảo vệ Route
│   │   ├── users/         # Quản lý hồ sơ User/Profile
│   │   ├── appointments/  # Core logic Đặt lịch, kiểm tra xung đột thời gian (Time slots)
│   │   ├── services/      # CRUD danh mục dịch vụ khoa khám
│   │   ├── medical/       # Logic tạo và truy xuất Hồ sơ bệnh án & Đơn thuốc
│   ├── prisma/
│   │   └── schema.prisma  # Tệp định nghĩa schema chuẩn của Prisma ORM
│   ├── common/            # Chứa các utilities định nghĩa chung, Error Filters, Interceptors
│   └── main.ts            # Entry point của ứng dụng
└── package.json
```

### 5.2. Frontend (React + Vite)
Sử dụng cấu trúc phân tách rõ ràng giữa UI, Logic và Data Fetching:
```text
frontend-src/
├── src/
│   ├── api/               # Axios instances & Repository pattern cho các functions gọi API
│   ├── components/        # Thư mục chứa UI Components tái sử dụng (Button, Modal, Table...)
│   ├── layouts/           # Các Layout bao ngoài (MainLayout, DashboardLayout)
│   ├── pages/
│   │   ├── Home/          # Trang Landing page cho Khách vãng lai
│   │   ├── Booking/       # Flow giao diện Đặt lịch
│   │   ├── Dashboard/     # Giao diện cho Admin/Staff/Doctor (được phân quyền hiển thị)
│   ├── store/             # Global State Management (Zustand hoặc Redux)
│   ├── utils/             # Helper functions (Format ngày giờ, format tiền tệ)
│   └── App.tsx            # Setup Routing chính của ứng dụng
└── package.json
```

---

## 6. LỘ TRÌNH TRIỂN KHAI (ROADMAP)

Dự án được cắt nhỏ thành từng Sprint cụ thể để dễ dạng theo dõi và nghiệm thu:

* **Mốc 1 (Milestone 1): Nền tảng (Foundation)**
  * Khởi tạo dự án Frontend & Backend.
  * Thiết lập DB Schema trên Supabase.
  * Kết nối Prisma ORM.
  * Xây dựng luồng Xác thực (Authentication) & Phân quyền cơ bản.

* **Mốc 2 (Milestone 2): Tính năng cốt lõi Front-office**
  * Xây dựng trang đích (Landing Page) & Quản lý danh mục Dịch vụ.
  * Xây dựng luồng Đặt lịch hẹn (Booking Flow) cho Customer: Chọn dịch vụ -> Chọn bác sĩ -> Xem giờ rảnh -> Chốt lịch.

* **Mốc 3 (Milestone 3): Tính năng Back-office (Lễ tân & Bác sĩ)**
  * Dashboards quản lý ca làm việc.
  * Luồng check-in của lễ tân.
  * Bác sĩ khám bệnh: Nhập liệu hồ sơ khám, kê đơn thuốc và trích xuất toa.

* **Mốc 4 (Milestone 4): Hoàn thiện (Polishing & Launch)**
  * Phần quản trị tối cao của Admin (Quản lý user nhân sự).
  * Kiểm duyệt hiệu năng, rà soát bảo mật.
  * Fix bugs, điều chỉnh UI/UX Responsive cho mọi thiết bị.
  * Triển khai lên môi trường Production (Vercel cho Frontend, Render/Railway cho Backend).

---

> **Ghi chú/Hành động tiếp theo:** PRD này làm căn cứ chính thức để thiết kế hệ thống. Bước tiếp theo thuận lợi nhất là dựa trên thiết kế DB ở trên để tạo file cấu hình cơ sở dữ liệu `schema.prisma` từ đó tiến hành khởi tạo DB trên Supabase. Bạn có muốn tạo luôn model Prisma không?
