# Orb Sync Engine

> **Tác giả:** Phạm Lê Ngọc Sơn  
> **Giấy phép:** Apache License 2.0

Orb Sync Engine là hệ thống đồng bộ hóa dữ liệu thanh toán (billing) theo thời gian thực từ [Orb](https://www.withorb.com/) sang cơ sở dữ liệu PostgreSQL. Được phát triển bởi **Phạm Lê Ngọc Sơn**, sản phẩm giúp doanh nghiệp dễ dàng phân tích dữ liệu thanh toán bằng SQL và kết hợp với dữ liệu sản phẩm/kinh doanh hiện có.

<p align="center">
<img src="./docs/orb-sync-engine-overview--light.svg#gh-light-mode-only" alt="Orb Sync Engine Overview - Light Mode">
<img src="./docs/orb-sync-engine-overview.svg#gh-dark-mode-only" alt="Orb Sync Engine Overview - Dark Mode">
</p>

---

## Mục lục

- [Tổng quan](#tổng-quan)
- [Tại sao cần Orb Sync Engine?](#tại-sao-cần-orb-sync-engine)
- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
- [Cách hoạt động](#cách-hoạt-động)
- [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Cấu trúc dự án](#cấu-trúc-dự-án)
- [Cơ sở dữ liệu](#cơ-sở-dữ-liệu)
- [Webhook được hỗ trợ](#webhook-được-hỗ-trợ)
- [API Endpoints](#api-endpoints)
- [Hướng dẫn cài đặt](#hướng-dẫn-cài-đặt)
- [Hướng dẫn phát triển](#hướng-dẫn-phát-triển)
- [Triển khai với Docker](#triển-khai-với-docker)
- [Cấu hình biến môi trường](#cấu-hình-biến-môi-trường)
- [CI/CD Pipeline](#cicd-pipeline)
- [Hạn chế hiện tại](#hạn-chế-hiện-tại)
- [Giấy phép](#giấy-phép)
- [Tác giả](#tác-giả)

---

## Tổng quan

Orb Sync Engine là giải pháp mã nguồn mở giúp đồng bộ hóa liên tục dữ liệu từ nền tảng thanh toán [Orb](https://www.withorb.com/) vào cơ sở dữ liệu PostgreSQL. Hệ thống được thiết kế theo kiến trúc monorepo, sử dụng Turborepo để quản lý nhiều package, đảm bảo khả năng mở rộng và bảo trì dễ dàng.

### Tính năng chính

- **Đồng bộ thời gian thực** - Nhận và xử lý webhook từ Orb để cập nhật dữ liệu ngay lập tức
- **Đồng bộ thủ công** - API endpoints cho phép kích hoạt đồng bộ thủ công cho từng loại thực thể
- **Schema riêng biệt** - Tạo schema `orb` riêng trong PostgreSQL, không ảnh hưởng đến dữ liệu hiện có
- **Hỗ trợ 30+ loại webhook** - Bao phủ toàn bộ các sự kiện quan trọng từ Orb
- **Xác thực bảo mật** - Xác minh chữ ký webhook và API key cho các endpoint đồng bộ
- **Giám sát lỗi** - Tích hợp Sentry để theo dõi và cảnh báo lỗi
- **Hỗ trợ Docker** - Sẵn sàng triển khai với Docker và Docker Compose
- **CI/CD tự động** - GitHub Actions cho kiểm thử, build và phát hành tự động

---

## Tại sao cần Orb Sync Engine?

Khi sử dụng nền tảng thanh toán Orb, dữ liệu billing nằm riêng biệt trên hệ thống của Orb. Điều này gây khó khăn khi bạn muốn:

1. **Phân tích dữ liệu thanh toán bằng SQL** - Thực hiện các truy vấn phức tạp trên dữ liệu billing
2. **Kết hợp dữ liệu** - JOIN dữ liệu thanh toán với dữ liệu sản phẩm/người dùng trong cùng một cơ sở dữ liệu
3. **Tạo báo cáo** - Xây dựng dashboard và báo cáo tùy chỉnh từ dữ liệu billing
4. **Giảm phụ thuộc API** - Truy vấn dữ liệu trực tiếp từ database thay vì gọi API Orb liên tục

Orb Sync Engine giải quyết tất cả các vấn đề trên bằng cách duy trì một bản sao đồng bộ của dữ liệu Orb trong PostgreSQL.

---

## Kiến trúc hệ thống

Dự án được tổ chức theo kiến trúc **monorepo** với hai package chính:

```
┌─────────────────────────────────────────────────────────┐
│                    Orb Sync Engine                       │
│                                                         │
│  ┌──────────────────────┐  ┌─────────────────────────┐  │
│  │  apps/node-fastify   │  │  packages/orb-sync-lib  │  │
│  │                      │  │                         │  │
│  │  - HTTP Server       │──│  - Core sync logic      │  │
│  │  - Routes/Endpoints  │  │  - Database operations  │  │
│  │  - Webhook handler   │  │  - Schema definitions   │  │
│  │  - API auth          │  │  - Orb API integration  │  │
│  └──────────────────────┘  └─────────────────────────┘  │
│              │                          │                │
│              ▼                          ▼                │
│     ┌──────────────┐          ┌──────────────────┐      │
│     │   Orb API    │          │   PostgreSQL DB   │      │
│     │  (Webhooks)  │          │   (Schema: orb)   │      │
│     └──────────────┘          └──────────────────┘      │
└─────────────────────────────────────────────────────────┘
```

- **`apps/node-fastify`** - Ứng dụng HTTP server sử dụng Fastify framework, chịu trách nhiệm nhận webhook, xác thực request và cung cấp API endpoints
- **`packages/orb-sync-lib`** - Thư viện core chứa toàn bộ logic đồng bộ, xử lý database, định nghĩa schema và tương tác với Orb API

---

## Cách hoạt động

1. **Tạo schema** - Hệ thống tạo schema `orb` trong PostgreSQL với các bảng tương ứng với các thực thể trên Orb
2. **Nhận webhook** - Endpoint `/webhooks` lắng nghe và xử lý các sự kiện từ Orb
3. **Đồng bộ dữ liệu** - Khi nhận được webhook, hệ thống tự động INSERT/UPDATE/DELETE dữ liệu tương ứng trong database
4. **Đồng bộ thủ công** - Các endpoint `/sync/*` cho phép kích hoạt đồng bộ thủ công khi cần

### Luồng xử lý webhook

```
Orb Platform ──webhook──▶ /webhooks endpoint
                              │
                              ▼
                     Xác minh chữ ký webhook
                              │
                              ▼
                     Phân loại loại sự kiện
                              │
                     ┌────────┼────────┐
                     ▼        ▼        ▼
                 Customer  Invoice  Subscription ...
                   sync      sync      sync
                     │        │        │
                     └────────┼────────┘
                              ▼
                     PostgreSQL Database
                      (Schema: orb)
```

---

## Công nghệ sử dụng

| Công nghệ | Phiên bản | Mục đích |
|---|---|---|
| **Node.js** | 24 | Runtime JavaScript |
| **TypeScript** | 5.8.3 | Ngôn ngữ lập trình chính |
| **Fastify** | 5.7.3 | HTTP framework hiệu suất cao |
| **PostgreSQL** | 15+ | Cơ sở dữ liệu |
| **Turborepo** | 2.5.3 | Quản lý monorepo |
| **orb-billing** | 5.0.0 | SDK chính thức của Orb |
| **pg** | 8.15.5 | PostgreSQL client cho Node.js |
| **Vitest** | 3.2.4 | Framework kiểm thử |
| **Pino** | 10.0.0 | Logging hiệu suất cao |
| **Sentry** | 10.0.0 | Giám sát và theo dõi lỗi |
| **Docker** | - | Containerization |
| **GitHub Actions** | - | CI/CD pipeline |
| **Semantic Release** | 19 | Tự động phát hành phiên bản |
| **ESLint** | 9.26.0 | Linting code |
| **Prettier** | 4.0.0-alpha.10 | Định dạng code |

---

## Cấu trúc dự án

```
orb-sync-engine/
├── .github/
│   └── workflows/
│       ├── ci.yml                    # CI pipeline (test, lint, build)
│       └── release.yml               # Release & Docker pipeline
├── apps/
│   └── node-fastify/                 # Ứng dụng HTTP server
│       ├── .env.sample               # Mẫu biến môi trường
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           ├── app.ts                # Khởi tạo Fastify app
│           ├── instrument.ts         # Cấu hình Sentry
│           ├── server.ts             # Entry point của server
│           ├── routes/
│           │   ├── health.ts         # Health check endpoint
│           │   ├── sync.ts           # Manual sync endpoints
│           │   └── webhooks.ts       # Webhook handler
│           ├── test/                 # Unit tests
│           ├── types/
│           │   └── fastify.d.ts      # Type declarations
│           └── utils/
│               ├── config.ts         # Cấu hình ứng dụng
│               └── verifyApiKey.ts   # Xác thực API key
├── packages/
│   └── orb-sync-lib/                 # Thư viện core
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           ├── index.ts              # Public API exports
│           ├── orb-sync.ts           # Class chính xử lý đồng bộ
│           ├── invoice-utils.ts      # Tiện ích xử lý hóa đơn
│           ├── types.ts              # Type definitions
│           ├── database/
│           │   └── postgres.ts       # PostgreSQL operations
│           ├── schemas/              # Định nghĩa schema cho từng thực thể
│           │   ├── types.ts
│           │   ├── billable_metric.ts
│           │   ├── credit_note.ts
│           │   ├── customer.ts
│           │   ├── invoice.ts
│           │   ├── plan.ts
│           │   ├── subscription.ts
│           │   ├── subscription_cost_exceeded.ts
│           │   └── subscription_usage_exceeded.ts
│           └── sync/                 # Logic đồng bộ cho từng thực thể
│               ├── billable_metrics.ts
│               ├── credit_notes.ts
│               ├── customers.ts
│               ├── invoices.ts
│               ├── plans.ts
│               ├── subscriptions.ts
│               ├── subscription_cost_exceeded.ts
│               └── subscription_usage_exceeded.ts
├── db/
│   └── migrations/                   # Database migration files
│       ├── 0001_initial.sql
│       ├── 0002_discounts_nullable.sql
│       ├── 0003_updated_at.sql
│       ├── 0004_plans.sql
│       ├── 0005_subscription_adjustment_intervals.sql
│       ├── 0006_subscription_exceeded_events.sql
│       ├── 0007_billable_metrics.sql
│       ├── 0008_credit_notes_invoice_id_idx.sql
│       ├── 0009_add_last_synced_at_columns.sql
│       └── 0010_customer_props.sql
├── docker/
│   ├── compose.yml                   # Docker Compose cho development
│   └── Dockerfile.node-fastify       # Dockerfile cho production
├── docs/                             # Tài liệu và hình ảnh minh họa
├── .eslintrc.js                      # Cấu hình ESLint
├── .prettierrc                       # Cấu hình Prettier
├── .releaserc.json                   # Cấu hình Semantic Release
├── LICENSE                           # Giấy phép Apache 2.0
├── package.json                      # Root package.json
├── renovate.json                     # Cấu hình Renovate (auto-update deps)
├── tsconfig.json                     # TypeScript config gốc
└── turbo.json                        # Cấu hình Turborepo
```

---

## Cơ sở dữ liệu

### Schema

Hệ thống tạo schema `orb` (có thể tùy chỉnh) trong PostgreSQL với các bảng sau:

| Bảng | Mô tả |
|---|---|
| `orb.customers` | Thông tin khách hàng |
| `orb.subscriptions` | Dữ liệu đăng ký dịch vụ |
| `orb.invoices` | Hóa đơn thanh toán |
| `orb.credit_notes` | Phiếu ghi có |
| `orb.plans` | Các gói dịch vụ |
| `orb.billable_metrics` | Chỉ số tính phí |
| `orb.subscription_usage_exceeded` | Sự kiện vượt mức sử dụng |
| `orb.subscription_cost_exceeded` | Sự kiện vượt mức chi phí |

### Migrations

Database migrations nằm trong thư mục `db/migrations/` và cần được chạy thủ công theo thứ tự:

```bash
# Kết nối đến PostgreSQL và chạy migrations
psql $DATABASE_URL -f db/migrations/0001_initial.sql
psql $DATABASE_URL -f db/migrations/0002_discounts_nullable.sql
psql $DATABASE_URL -f db/migrations/0003_updated_at.sql
psql $DATABASE_URL -f db/migrations/0004_plans.sql
psql $DATABASE_URL -f db/migrations/0005_subscription_adjustment_intervals.sql
psql $DATABASE_URL -f db/migrations/0006_subscription_exceeded_events.sql
psql $DATABASE_URL -f db/migrations/0007_billable_metrics.sql
psql $DATABASE_URL -f db/migrations/0008_credit_notes_invoice_id_idx.sql
psql $DATABASE_URL -f db/migrations/0009_add_last_synced_at_columns.sql
psql $DATABASE_URL -f db/migrations/0010_customer_props.sql
```

---

## Webhook được hỗ trợ

Hệ thống hỗ trợ xử lý các webhook sau từ Orb:

### Customer Events (Sự kiện khách hàng)

- [x] `customer.created` - Khách hàng mới được tạo
- [x] `customer.edited` - Thông tin khách hàng được cập nhật
- [x] `customer.balance_transaction_created` - Giao dịch số dư mới
- [x] `customer.credit_balance_depleted` - Số dư tín dụng đã hết
- [x] `customer.credit_balance_dropped` - Số dư tín dụng giảm

### Subscription Events (Sự kiện đăng ký)

- [x] `subscription.created` - Đăng ký mới được tạo
- [x] `subscription.started` - Đăng ký bắt đầu hoạt động
- [x] `subscription.edited` - Thông tin đăng ký được cập nhật
- [x] `subscription.ended` - Đăng ký kết thúc
- [x] `subscription.plan_changed` - Thay đổi gói dịch vụ
- [x] `subscription.fixed_fee_quantity_updated` - Cập nhật số lượng phí cố định
- [x] `subscription.usage_exceeded` - Vượt mức sử dụng
- [x] `subscription.cost_exceeded` - Vượt mức chi phí
- [x] `subscription.plan_version_change_scheduled` - Lên lịch thay đổi phiên bản gói
- [x] `subscription.plan_version_changed` - Phiên bản gói đã thay đổi

### Invoice Events (Sự kiện hóa đơn)

- [x] `invoice.issued` - Hóa đơn được phát hành
- [x] `invoice.issue_failed` - Phát hành hóa đơn thất bại
- [x] `invoice.edited` - Hóa đơn được chỉnh sửa
- [x] `invoice.payment_processing` - Đang xử lý thanh toán
- [x] `invoice.payment_succeeded` - Thanh toán thành công
- [x] `invoice.payment_failed` - Thanh toán thất bại
- [x] `invoice.manually_marked_as_void` - Hóa đơn được đánh dấu void thủ công
- [x] `invoice.manually_marked_as_paid` - Hóa đơn được đánh dấu đã thanh toán thủ công
- [x] `invoice.undo_mark_as_paid` - Hoàn tác đánh dấu đã thanh toán
- [x] `invoice.sync_succeded` - Đồng bộ hóa đơn thành công
- [x] `invoice.sync_failed` - Đồng bộ hóa đơn thất bại

### Credit Note Events (Sự kiện phiếu ghi có)

- [x] `credit_note.issued` - Phiếu ghi có được phát hành
- [x] `credit_note.marked_as_void` - Phiếu ghi có bị hủy

### Other Events (Sự kiện khác)

- [x] `billable_metric.edited` - Chỉ số tính phí được chỉnh sửa
- [x] `data_exports.transfer_success` - Xuất dữ liệu thành công (bỏ qua)
- [x] `data_exports.transfer_error` - Xuất dữ liệu lỗi (bỏ qua)
- [x] `resource_event.test` - Sự kiện test

---

## API Endpoints

### Health Check

```
GET /health
```

Kiểm tra trạng thái hoạt động của server.

### Webhooks

```
POST /webhooks
```

Endpoint nhận webhook từ Orb. Tự động xác minh chữ ký webhook (có thể tắt qua biến môi trường).

### Manual Sync

Các endpoint đồng bộ thủ công yêu cầu xác thực qua header `Authorization` với API key.

```
POST /sync/customers         # Đồng bộ toàn bộ khách hàng
POST /sync/subscriptions     # Đồng bộ toàn bộ đăng ký
POST /sync/invoices          # Đồng bộ toàn bộ hóa đơn
POST /sync/credit-notes      # Đồng bộ toàn bộ phiếu ghi có
POST /sync/plans             # Đồng bộ toàn bộ gói dịch vụ
POST /sync/billable-metrics  # Đồng bộ toàn bộ chỉ số tính phí
```

---

## Hướng dẫn cài đặt

### Yêu cầu hệ thống

- **Node.js** >= 24
- **npm** >= 11
- **PostgreSQL** >= 15
- **Docker** & **Docker Compose** (cho development)

### Bước 1: Clone repository

```bash
git clone https://github.com/phamlengocson/orb-sync-engine.git
cd orb-sync-engine
```

### Bước 2: Cài đặt dependencies

```bash
npm install
```

### Bước 3: Cấu hình môi trường

```bash
cp apps/node-fastify/.env.sample apps/node-fastify/.env
```

Chỉnh sửa file `.env` với các giá trị phù hợp (xem phần [Cấu hình biến môi trường](#cấu-hình-biến-môi-trường)).

### Bước 4: Khởi động PostgreSQL

```bash
cd docker && docker compose up -d
```

### Bước 5: Chạy migrations

```bash
# Chạy từng file migration theo thứ tự
psql $DATABASE_URL -f db/migrations/0001_initial.sql
# ... tiếp tục với các file còn lại
```

### Bước 6: Khởi động server

```bash
npm run dev:node-fastify
```

Server sẽ chạy tại `http://localhost:8080`.

---

## Hướng dẫn phát triển

### Các lệnh npm có sẵn

| Lệnh | Mô tả |
|---|---|
| `npm run dev:node-fastify` | Khởi động dev server với hot-reload |
| `npm run build` | Build toàn bộ project |
| `npm run test` | Chạy tất cả test |
| `npm run lint` | Kiểm tra và sửa lỗi lint |
| `npm run lint:check` | Chỉ kiểm tra lỗi lint |
| `npm run format` | Định dạng code |
| `npm run format:check` | Kiểm tra định dạng code |
| `npm run typecheck` | Kiểm tra type TypeScript |

### Chạy tests

```bash
# Khởi động database cho test
cd docker && docker compose up -d

# Chạy tests
npm run test
```

### Cấu trúc code

- **Routes** (`apps/node-fastify/src/routes/`) - Định nghĩa HTTP endpoints
- **Schemas** (`packages/orb-sync-lib/src/schemas/`) - Ánh xạ dữ liệu Orb sang cấu trúc database
- **Sync** (`packages/orb-sync-lib/src/sync/`) - Logic đồng bộ cho từng loại thực thể
- **Database** (`packages/orb-sync-lib/src/database/`) - Thao tác PostgreSQL

---

## Triển khai với Docker

### Build Docker image

```bash
docker build -f docker/Dockerfile.node-fastify -t orb-sync-engine .
```

### Chạy container

```bash
docker run -p 8080:8080 \
  -e DATABASE_URL="postgres://user:pass@host:5432/db?sslmode=disable&search_path=orb" \
  -e ORB_WEBHOOK_SECRET="whsec_your_secret" \
  -e ORB_API_KEY="your_api_key" \
  orb-sync-engine
```

### Docker Compose (Development)

```bash
cd docker
docker compose up -d
```

Lệnh trên sẽ khởi động PostgreSQL instance tại port `55431` với dữ liệu migration được tự động apply.

---

## Cấu hình biến môi trường

| Biến | Bắt buộc | Mô tả | Mặc định |
|---|---|---|---|
| `DATABASE_URL` | Co | URL kết nối PostgreSQL (bao gồm auth và search_path) | - |
| `ORB_WEBHOOK_SECRET` | Co | Secret để xác minh chữ ký webhook từ Orb | - |
| `ORB_API_KEY` | Co | API key để truy cập Orb API | - |
| `SCHEMA` | Khong | Tên schema trong PostgreSQL | `orb` |
| `PORT` | Khong | Port cho HTTP server | `8080` |
| `API_KEY_SYNC` | Khong | API key xác thực cho sync endpoints | - |
| `API_KEY_SYNC_ALT` | Khong | API key thay thế (hỗ trợ key rotation) | - |
| `VERIFY_WEBHOOK_SIGNATURE` | Khong | Bật/tắt xác minh chữ ký webhook | `true` |
| `SENTRY_DSN` | Khong | Sentry DSN để giám sát lỗi | - |
| `SENTRY_ENVIRONMENT` | Khong | Sentry environment tag | `development` |

---

## CI/CD Pipeline

### Continuous Integration (CI)

Kích hoạt khi có Pull Request vào nhánh `main`:

1. **Prettier checks** - Kiểm tra định dạng code
2. **ESLint checks** - Kiểm tra chất lượng code
3. **Build** - Đảm bảo project build thành công
4. **Tests** - Chạy toàn bộ test suite với PostgreSQL

### Release Pipeline

Kích hoạt khi push vào nhánh `main`:

1. **Semantic Release** - Tự động tạo phiên bản mới dựa trên commit messages
2. **Docker Build** - Build multi-architecture Docker image (amd64, arm64)
3. **Docker Push** - Đẩy image lên Docker Hub

---

## Hạn chế hiện tại

- Không hỗ trợ tải dữ liệu ban đầu (initial load) từ Orb - cần sử dụng CSV import
- Không hỗ trợ backfill dữ liệu lịch sử
- Plans và billable metrics chưa được hỗ trợ đầy đủ qua webhooks
- `orb-sync-lib` chưa được publish như standalone npm package
- Database migrations cần chạy thủ công

---

## Giấy phép

Dự án này được phát hành theo giấy phép **Apache License 2.0**. Xem file [LICENSE](./LICENSE) để biết chi tiết.

```
Copyright 2026 Phạm Lê Ngọc Sơn

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0
```

---

## Tác giả

**Phạm Lê Ngọc Sơn**

- GitHub: [github.com/phamlengocson](https://github.com/phamlengocson)

---

<p align="center">
  <i>Orb Sync Engine - Developed by Phạm Lê Ngọc Sơn</i>
</p>
