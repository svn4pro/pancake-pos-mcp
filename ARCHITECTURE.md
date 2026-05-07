# Pancake POS MCP - Kiến Trúc & Cấu Trúc Dự Án

## 🏗️ Tổng Quan Cấu Trúc

```
pancake-pos-mcp/
├── src/                          # Mã nguồn chính
│   ├── index.ts                  # Entry point - khởi động server
│   ├── config.ts                 # Tải & validate biến môi trường
│   ├── server.ts                 # Tạo MCP server + đăng ký tools/resources
│   ├── worker.ts                 # Cloudflare Workers entry point
│   │
│   ├── api-client/               # HTTP client cho Pancake POS API
│   │   ├── pancake-http-client.ts    # Main client (retry, rate limiting)
│   │   ├── request-builder.ts        # Xây dựng URL + headers
│   │   └── response-parser.ts        # Parse & validate API responses
│   │
│   ├── tools/                    # 23 MCP tools (các hành động)
│   │   ├── tool-registry.ts      # Đăng ký tất cả tools với MCP server
│   │   ├── orders-tool.ts        # Quản lý đơn hàng
│   │   ├── products-tool.ts      # Quản lý sản phẩm
│   │   ├── customers-tool.ts     # Quản lý khách hàng
│   │   ├── inventory-tool.ts     # Quản lý tồn kho
│   │   ├── shop-info-tool.ts     # Lấy/cập nhật thông tin cửa hàng ⚠️
│   │   ├── warehouses-tool.ts    # Quản lý kho hàng
│   │   ├── suppliers-tool.ts     # Quản lý nhà cung cấp
│   │   ├── purchases-tool.ts     # Quản lý đơn nhập hàng
│   │   ├── transfers-tool.ts     # Quản lý chuyển hàng
│   │   ├── stocktaking-tool.ts   # Kiểm kho
│   │   ├── returns-tool.ts       # Quản lý hoàn hàng
│   │   ├── combos-tool.ts        # Quản lý combo sản phẩm
│   │   ├── promotions-tool.ts    # Quản lý khuyến mãi
│   │   ├── vouchers-tool.ts      # Quản lý voucher
│   │   ├── crm-contacts-tool.ts  # CRM liên hệ
│   │   ├── crm-deals-tool.ts     # CRM cơ hội bán
│   │   ├── crm-activities-tool.ts# CRM hoạt động
│   │   ├── ecommerce-tool.ts     # Quản lý Shopee/Lazada/TikTok
│   │   ├── livestream-tool.ts    # Quản lý livestream
│   │   ├── employees-tool.ts     # Quản lý nhân viên
│   │   ├── webhooks-tool.ts      # Quản lý webhooks
│   │   ├── statistics-tool.ts    # Thống kê & báo cáo
│   │   └── address-lookup-tool.ts# Tra cứu địa chỉ
│   │
│   ├── resources/                # MCP Resources (dữ liệu tham chiếu)
│   │   ├── resource-registry.ts  # Đăng ký tất cả resources
│   │   └── reference-data-resources.ts  # Dữ liệu tĩnh (order statuses, sources, etc.)
│   │
│   └── shared/                   # Utilities & schemas chung
│       ├── error-handler.ts      # Xử lý lỗi chuẩn hóa
│       ├── schemas.ts            # Zod schemas cho API responses
│       └── pagination-helpers.ts # Hỗ trợ phân trang
│
├── tests/                        # Unit & E2E tests
│   ├── setup.test.ts
│   ├── http-client.test.ts       # Test HTTP client + retries
│   ├── orders-tool.test.ts
│   ├── e2e-mcp.test.ts          # End-to-end test
│   ├── worker.test.ts
│   └── shared-schemas.test.ts
│
├── docs/                         # Tài liệu
│   ├── api-quick-reference.md
│   ├── code-standards.md
│   ├── codebase-summary.md
│   ├── deployment-guide.md
│   ├── pancake-api-complete-taxonomy.md
│   ├── pancake-openapi-spec.json
│   └── ...
│
├── .env.example                  # Template biến môi trường
├── package.json                  # Dependencies & scripts
├── tsconfig.json                 # TypeScript config
├── vitest.config.ts             # Vitest (unit test framework)
├── wrangler.toml                # Cloudflare Workers config
└── README.md
```

---

## 🔄 Luồng Dữ Liệu

```
Claude AI / User Request
         ↓
    MCP Server (index.ts)
         ↓
    Tool Handler (e.g., shop-info-tool.ts)
         ↓
    PancakeHttpClient (pancake-http-client.ts)
         ↓
    Request Builder (buildRequestUrl, auth injection)
         ↓
    HTTP Request → Pancake POS API (pos.pages.fm/api/v1)
         ↓
    Response Parser (parseResponse, parseListResponse)
         ↓
    Error Handler (formatToolError if needed)
         ↓
    Return to Claude AI
```

---

## 📦 Module Chính

### 1. **Entry Point** (`src/index.ts`)
- Khởi động MCP server theo transport mode:
  - **Stdio** (mặc định): kết nối Claude Desktop
  - **HTTP**: endpoint remote (stateless, per-request)
- Load config từ `.env`
- Tạo `PancakeHttpClient` instance
- Tạo & kết nối server

### 2. **Configuration** (`src/config.ts`)
- **Bắt buộc:**
  - `PANCAKE_POS_API_KEY` - Token API
  - `PANCAKE_POS_SHOP_ID` - Shop ID
- **Tùy chọn:**
  - `PANCAKE_POS_BASE_URL` - API endpoint (default: `https://pos.pages.fm/api/v1`)
  - `PORT` - HTTP port (default: 3000)
  - `MCP_AUTH_TOKEN` - Bearer token cho HTTP transport

### 3. **HTTP Client** (`src/api-client/pancake-http-client.ts`)

**Tính năng chính:**
- ✅ Token injection tự động (shop_id + api_key)
- ✅ Token-bucket rate limiting (1000 req/min, 10000 req/hour)
- ✅ Exponential backoff retry (up to 3 lần)
- ✅ Timeout: 30s (Bun) / 8s (Workers)
- ✅ Zod schema validation

**Phương thức chính:**
```typescript
get<T>(path, params?) → PancakeResponse<T>
getList<T>(path, params?) → PancakeListResponse<T>
post<T>(path, body) → PancakeResponse<T>
put<T>(path, body) → PancakeResponse<T>
delete<T>(path, body) → PancakeResponse<T>
```

### 4. **Tools Registry** (`src/tools/tool-registry.ts`)

Đăng ký 23 tools với MCP server:
- Mỗi tool = một discriminated union Zod schema
- Handler validate input + gọi API client
- Trả về JSON string hoặc error

**Ví dụ: Shop Info Tool**
```typescript
// Input schema
{
  action: "get" | "update",
  // Nếu update:
  name?: string,
  phone_number?: string,
  address?: string,
  province_id?: string,
  district_id?: string,
  commune_id?: string,
  email?: string,
  website?: string,
  logo_url?: string
}

// Handler
case "get": await client.get("shop")
case "update": await client.post("shop/update", body)
```

### 5. **Resources Registry** (`src/resources/resource-registry.ts`)

7 reference resources (dữ liệu tĩnh):
- `order-statuses` - Mã trạng thái đơn hàng
- `order-sources` - Nguồn đơn (Facebook, Shopee, Lazada, etc.)
- `sort-options` - Tùy chọn sắp xếp
- `webhook-events` - Sự kiện webhook
- `error-codes` - Mã lỗi API
- `rate-limits` - Giới hạn rate
- `shipping-partners` - Đối tác vận chuyển

### 6. **Error Handler** (`src/shared/error-handler.ts`)

```typescript
class PancakeApiError {
  code: string          // e.g., "INVALID_SHOP_ID", "RATE_LIMITED"
  message: string
  httpStatus: number
}

function formatToolError(error) → MCP error response
```

---

## 🔑 Transport Modes

### Stdio (Default - Claude Desktop)
```bash
bun run src/index.ts
```
- One-way communication (stdin/stdout)
- Không cần network
- Tệp config: `~/.config/Claude/claude_desktop_config.json`

### HTTP (Remote Access)
```bash
bun run src/index.ts --http
# Server chạy trên http://localhost:3000/mcp
```
- Per-request transport (stateless)
- Optional auth: `MCP_AUTH_TOKEN` header
- `/health` endpoint để health check

### Cloudflare Workers
- Entry point: `src/worker.ts`
- Deploy: `wrangler deploy`
- Stateless per-request (token bucket vô dụng)

---

## 🛠️ Tools & Actions

### Core POS
- **Orders** - list, get, create, update, delete, print, ship, call_later
- **Products** - list, get, create, update, delete, list_variations, create_variation
- **Customers** - list, get, create, update, delete, reward_history, add_note
- **Inventory** - list, get

### Supply Chain
- **Warehouses** - CRUD, list_items
- **Suppliers** - CRUD
- **Purchases** - CRUD, list
- **Transfers** - CRUD, list
- **Stocktaking** - CRUD, items, confirm

### Sales
- **Returns** - CRUD
- **Combos** - CRUD
- **Promotions** - CRUD
- **Vouchers** - CRUD

### CRM
- **Contacts** - CRUD
- **Deals** - CRUD, stage, activities
- **Activities** - CRUD

### Multi-Channel
- **eCommerce** - Shopee, Lazada, TikTok Shop
- **Livestream** - Quản lý livestream channels

### Operations
- **Employees** - list, get, create, update, delete
- **Shop Info** - get, update (⚠️ lỗi của bạn ở đây)
- **Statistics** - revenue, orders, products
- **Webhooks** - register, list, update
- **Address Lookup** - tra cứu tỉnh, quận, phường

---

## ⚠️ Vấn Đề: Shop Info Tool Báo Lỗi

### Các nguyên nhân có thể:

1. **`.env` không được load đúng**
   ```
   PANCAKE_POS_API_KEY=xxx
   PANCAKE_POS_SHOP_ID=123
   ```

2. **Credentials sai/hết hạn**
   - API key không đúng → 401/403
   - Shop ID không tồn tại → 404

3. **API endpoint sai**
   - Default: `https://pos.pages.fm/api/v1`
   - Kiểm tra: `PANCAKE_POS_BASE_URL` trong `.env`

4. **Network issue / Rate limit**
   - Đã vượt 1000 req/min?
   - Đã vượt 10000 req/hour?

5. **Request format sai**
   - Method: GET `/shops/{id}/shop?api_key=...`
   - Response parse error

### 🔍 Cách kiểm tra:

```bash
# 1. Kiểm tra .env tồn tại
ls -la .env

# 2. Kiểm tra credentials
grep PANCAKE_POS .env

# 3. Test API trực tiếp (thay xxx, 123)
curl "https://pos.pages.fm/api/v1/shops/123/shop?api_key=xxx"

# 4. Chạy unit test
bun test orders-tool.test.ts

# 5. Xem logs chi tiết
bun run src/index.ts 2>&1 | head -100
```

---

## 📝 Development Workflow

### Setup
```bash
bun install
cp .env.example .env
# Edit .env với API key + shop ID
```

### Development
```bash
# Typecheck
bun run typecheck

# Run tests
bun run test

# Watch mode
bun run test:watch

# Start server
bun run start
```

### Deployment
```bash
# Workers
bun run deploy

# Manual
wrangler deploy
```

---

## 🧪 Testing

- **Framework:** Vitest
- **Location:** `tests/`
- **Coverage:** http-client, tools, schemas, worker

---

## 📚 Tài Liệu Thêm

- [API Quick Reference](docs/api-quick-reference.md)
- [Code Standards](docs/code-standards.md)
- [Deployment Guide](docs/deployment-guide.md)
- [OpenAPI Spec](docs/pancake-openapi-spec.json)

---

**Cần giúp gì khác về cấu trúc hoặc lỗi shop-info-tool?**
