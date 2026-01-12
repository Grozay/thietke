# THIẾT KẾ CHI TIẾT – TAB DANH SÁCH → VỊ THẾ

## 0. Phạm vi tài liệu
Tài liệu này mô tả **đầy đủ nghiệp vụ, hiển thị, tính toán, realtime, ACK và luồng xử lý**
cho tab **Danh sách → Vị thế** trong hệ thống H124.

Áp dụng cho:
- UI
- Backend API
- Worker
- QA test case

---

## 1. Mục tiêu nghiệp vụ

Tab **Danh sách → Vị thế** dùng để:
- Hiển thị các **vị thế đang MỞ**
- Giám sát **lãi/lỗ, rủi ro**
- Quản lý **TP / SL**
- **Đóng vị thế thủ công** khi cần

KHÔNG dùng để:
- Đặt lệnh mới
- Tự suy đoán trạng thái
- Tự sinh TP/SL

---

## 2. Cấu trúc tổng thể (Tree)

Danh sách → Vị thế
├─ 1. Overview (Tổng quan)
├─ 2. Chọn tài khoản (Account Scope)
├─ 3. Bảng danh sách vị thế
│ ├─ 3.1 Các cột hiển thị
│ ├─ 3.2 Tính toán realtime
│ ├─ 3.3 Trạng thái TP/SL
│ └─ 3.4 Action (Sửa / Đóng)
└─ 4. Hành động hàng loạt (All TP/SL)

---

## KIẾN TRÚC TỔNG THỂ (FRONTEND – MASTER – WORKER)

### 1) Thành phần
- **Frontend UI**: giao diện người dùng, gửi request nội bộ tới Master, nhận realtime từ Master.
- **Master Backend**: điều phối, state store (cache), authentication/authorization, idempotency, masterRequestId/trace, audit log, routing đến Worker, phát broadcast cho UI.
- **Worker (VPS execute)**: agent chạy trên VPS, nhận lệnh từ Master qua socket RPC, thực thi trực tiếp lên Binance (REST call), **giữ API key/secret** và push ACK/events về Master.
- **Binance**: REST API + UserData Websocket + Market streams.

### 2) Nguyên tắc luồng
- **UI không gọi Binance trực tiếp**, cũng không gọi Worker trực tiếp.
- Mọi action đặt/sửa/hủy/đóng: **UI → Master (Internal API)** → **Master → Worker (socket RPC)** → **Worker → Binance (REST/WS)**.
- **Worker** là nơi ký request; Master chỉ điều phối/route theo `accountId`.
- **Master** chịu trách nhiệm idempotency, retry strategy, trace, và phát ACK/event cho UI.

### 3) Kênh realtime
- Worker duy trì UserData WS / Market stream với Binance và/hoặc thực hiện REST sync định kỳ.
- Worker gửi event realtime về Master qua socket (POSITION_UPDATED, OPEN_ORDERS_UPDATED, ORDER_TRADE_UPDATE, ...).
- Master broadcast các event này tới Frontend (frontend WS).

### 4) Idempotency & requestId
- UI gửi **clientRequestId (UUID)** trên mọi request.
- Master sinh **masterRequestId/traceId** để trace qua hệ thống (log, audit).
- Worker xử lý idempotent theo key: (accountId + symbol + action + clientRequestId).
- ACK/Events luôn kèm **clientRequestId** để UI đối chiếu và cho phép retry an toàn.

---

### Decision: Credentials location
- Default decision: **credentials (API key/secret) nằm ở Worker** theo từng account.
- Master **không** gọi Binance trực tiếp; Master chỉ điều phối/route theo `accountId` đến Worker.
- Lý do: giảm rủi ro leak credentials, giảm coupling, gần mô hình H124_v2, và thuận tiện cho việc phân tán thực thi.

### MULTI-EXCHANGE LOCK RULE
- **Nguyên tắc chung**: UI và Master **chỉ** làm việc với **Normalized models** (`NormalizedPosition`, `NormalizedOpenOrder`, `NormalizedTrade`). Mọi khác biệt theo exchange được xử lý trong **Worker Adapter**.
- **Không** chấp nhận `if/else` theo exchange trong UI hoặc Master; mọi exchange-specific logic nằm ở Worker.
- **Mọi request/event** bắt buộc có trường `exchange` (`"BINANCE"|"BYBIT"|"OKX"|...`).
- **Capabilities Matrix (ví dụ)** — tối thiểu cần support hoặc document ở Worker Adapter:

| Capability | Binance | Bybit | OKX |
| :--- | :---: | :---: | :---: |
| TP/SL types supported | ✅ | ✅ | ✅ |
| Hedge / One-way mode | ✅ | ✅ | ✅ |
| reduceOnly / closePosition flags | ✅ | ✅ | ✅ |
| batch cancel support | ✅ | ✅ | ❌ |
| countdownCancelAll support | ✅ | ❌ | ❌ |

- Ghi chú: bảng chỉ là ví dụ; khi onboard exchange mới, Worker Adapter phải cung cấp mapping vào models và document capabilities.

# MULTI-EXCHANGE FOUNDATION (LOCKED)

## 1.1 Nguyên tắc
- Mọi request / event / log **bắt buộc** phải có: `exchangeId`.
- UI **luôn** dùng các model chuẩn hoá (Normalized*). UI không dùng raw exchange fields.
- Worker cung cấp **Adapter** cho từng exchange (mapping, filters, capabilities).
- Master chỉ **route / ack / broadcast / persist metadata**, **KHÔNG** giữ credential hoặc logic exchange-specific.
- Nếu feature không được hỗ trợ bởi exchange, Master trả lỗi chuẩn `CAPABILITY_NOT_SUPPORTED`.

## 1.2 Field bắt buộc toàn hệ thống
- `exchangeId`: "BINANCE" | "BYBIT" | "OKX" | ...
- `marketType`: "USDT_PERP" | "SPOT" | "COIN_PERP" (phase 1: USDT_PERP)
- `accountId`: internal id
- `vpsId`, `workerId` (nếu có)
- `clientRequestId` (UUID, UI gửi)
- `traceId` (UUID, Master generate): nối UI → Master → Worker → Exchange (log/audit)

## 1.3 Capabilities Matrix (phase-based)
- Bảng capabilities per exchange (phase-based): `supportsHedgeMode`, `supportsTP_SL_Separate`, `supportsBatchCancel`, `supportsPositionRiskEquivalent`, `supportsUserTrades`, ...
- Phase 1: BINANCE (full) + BYBIT (partial) — OKX later.
- Nếu Worker Adapter báo feature không support: Master trả `errorCode=CAPABILITY_NOT_SUPPORTED` và message ngắn gọn.

# NORMALIZED MODELS (SOURCE OF TRUTH FOR UI)

UI và mọi layer trên Master **chỉ** tiêu thụ các Normalized* models sau (Worker chịu trách nhiệm mapping):

## NormalizedPosition
Fields tối thiểu:
- `exchangeId`, `marketType`, `accountId`
- `symbol`
- `positionMode`: `ONE_WAY` | `HEDGE`
- `positionSide`: `LONG` | `SHORT` (UI không dùng BOTH)
- `qty` (số dương) + `positionSide` hoặc `signedQty`
- `entryPrice`, `markPrice`
- `unrealizedPnl`, `realizedPnl` (nếu có)
- `leverage`, `marginType` (CROSS|ISOLATED)
- `liquidationPrice` (optional)
- `updateTs`, `version`

## NormalizedOpenOrder
- `exchangeId`, `accountId`, `symbol`
- `orderId` (exchange), `clientOrderId` (internal)
- `type`: `LIMIT` | `MARKET` | `STOP` | `TAKE_PROFIT` | ...
- `side`: `BUY` | `SELL` + `positionSide` (`LONG`|`SHORT`, nếu hedge)
- `price`, `stopPrice`, `qty`
- `status`: `NEW|PARTIALLY_FILLED|FILLED|CANCELED|REJECTED`
- `reduceOnly`, `closePosition`
- `isTp`, `isSl` (boolean derived by adapter)
- `updateTs`, `version`

## NormalizedTrade (Fill)
- `exchangeId`, `accountId`, `symbol`
- `orderId`, `tradeId`
- `side`, `positionSide`
- `price`, `qty`
- `realizedPnl`, `commission`, `commissionAsset`
- `ts`

## NormalizedBalance (Account Status)
- `exchangeId`, `accountId`
- `asset` (USDT)
- `walletBalance` | `availableBalance` | `marginBalance` (choose 1 canonical, document choice)
- `ts`, `status` (`ONLINE`|`OFFLINE`), `reason`

**RULE:** UI chỉ làm việc với `Normalized*` — không map hay hiển thị raw Binance/Bybit fields trực tiếp.

# EXCHANGE ADAPTER MAPPING (WORKER-ONLY)

## Binance → Normalized mapping (phase 1)
- Position source: `positionRisk` (Binance USDT-M futures)
- TP/SL source: `openOrders` (type `STOP` / `TAKE_PROFIT`)
- Mapping rules:
  - `positionAmt` sign -> `positionSide` (positive = LONG, negative = SHORT)
  - `positionSide == BOTH` -> adapter derive `positionSide` per `positionAmt` sign and emit two normalized positions if needed.
  - Convert exchange order types into canonical `type` and set `isTp` / `isSl` flags.
- Adapter MUST attach `version` fields (`positionVersion`, `ordersVersion`) on snapshots.

## Bybit / OKX mapping (phase 2 – placeholder)
- Source endpoints: TBD
- Field mapping notes: TBD
- Known differences: positionMode naming, order type names, support for batch cancel, etc.
- NOTE: Keep placeholders and a small mapping table for future onboarding.

# I/O CONTRACTS (END-TO-END)

## 4.1 UI → Master (Internal API)
Mọi request BẮT BUỘC có: `exchangeId`, `accountId`, `clientRequestId`, `action`, `payload`.

Ví dụ SET_TP_SL request:
```json
{
  "exchangeId": "BINANCE",
  "accountId": "H124",
  "symbol": "BTCUSDT",
  "positionSide": "LONG",
  "tp": { "type": "ROI|PRICE", "value": 100 },
  "sl": { "type": "ROI|PRICE", "value": -50 },
  "clientRequestId": "uuid"
}
```

Response (ACK only):
```json
{ "ack": "RECEIVED|APPLIED|FAILED", "clientRequestId": "uuid", "traceId": "uuid", "errorCode": "..." }
```

## 4.2 Master → Worker (RPC/Command)
Command envelope chuẩn:
```json
{
  "traceId": "uuid",
  "exchangeId": "BINANCE",
  "accountId": "H124",
  "symbol": "BTCUSDT",
  "action": "SET_TP_SL",
  "payload": {...},
  "clientRequestId": "uuid"
}
```
Worker ACK:
```json
{ "traceId":"...","clientRequestId":"...","ack":"RECEIVED|APPLIED|FAILED","errorCode":"...","exchangeCode":"raw_code" }
```

## 4.3 Worker → Exchange (REST/WS)
- Worker adapter documents minimal input (price/qty/side/type) and normalizes price/qty to exchange filters.
- Worker maps exchange errors to canonical `errorCode` + `exchangeCode` + sanitized `message` for UI logs.
- Example mapped error: `{ errorCode: "MIN_NOTIONAL", exchangeCode: "-1013", message: "minNotional failed" }`.

## 4.4 Worker → Master → UI (WS Events = SOURCE OF TRUTH)
Event envelope:
```json
{ "eventType":"OPEN_ORDERS_UPDATED","exchangeId":"BINANCE","accountId":"H124","traceId":"uuid?","ts":1672531200000,"data":{...Normalized*...} }
```
BẮT BUỘC: mọi event có `exchangeId` + `accountId`.

# PRICE/QTY NORMALIZATION (WORKER RESPONSIBILITY)

RULE LOCKED:
- `tickSize` / `stepSize` / `minNotional` / `minQty` xử lý tại Worker adapter — **KHÔNG** ở UI hoặc Master.
- Worker phải fetch & cache exchange filters per symbol and apply rounding/truncation according to exchange rules.
- If normalized price/qty fails `minNotional` or `minQty`, Worker must return `errorCode=MIN_NOTIONAL` or `MIN_QTY` and not attempt malformed requests.
- Exchange errors must be mapped to internal `errorCode` and include `exchangeCode` and sanitized `message`.

# POSITION MODE STANDARDIZATION

- `positionMode` canonical: `ONE_WAY` | `HEDGE`.
- UI shows `positionSide` as `LONG` or `SHORT` only (no BOTH). Adapter maps exchange-specific semantics:
  - Binance ``BOTH`` + `positionAmt` sign -> split/derive LONG/SHORT position records.
  - Bybit/OKX mapping to be documented in adapter placeholders.
- All UI logic (TP/SL application, close actions) must operate on `positionSide` + `positionMode` canonical values.

## NOTE (NON-DESTRUCTIVE)
- Không xóa các ví dụ Binance hiện có — chỉ đóng khung chúng dưới Adapter Mapping và nhấn mạnh rằng mọi phần khác phải dùng Normalized models.


## 3. OVERVIEW – TỔNG QUAN

### 3.1 Tổng vị thế
- Số lượng vị thế đang mở (count các row có `abs(positionAmt)` > 0).
- Hiển thị coverage:
  - TP: x / tổng (x = số position có lệnh TP tương ứng).
  - SL: y / tổng (y = số position có lệnh SL tương ứng).

Mục đích:
- Phát hiện nhanh vị thế **chưa được bảo vệ**.

---

### 3.2 Tổng PnL (USDT)
- Tổng lãi/lỗ **chưa chốt** của tất cả vị thế.
- Ưu tiên dùng `unRealizedProfit` trực tiếp từ sàn.
- Chỉ tự tính (fallback) khi thiếu dữ liệu.

Realtime:
- Có – cập nhật theo sàn hoặc tick giá (`markPrice`).

---

### 3.3 Long / Short
- Số vị thế LONG: `count(side == LONG)`.
- Số vị thế SHORT: `count(side == SHORT)`.

Mục đích:
- Phát hiện lệch chiều rủi ro.

---

### 3.4 Tổng ROI (%)
Công thức:
`Tổng ROI (%) = [Sum(PnL) / Sum(margin)] * 100`
- Ghi chú “ƯỚC TÍNH” nếu có sử dụng margin ước tính (Cross).

Realtime:
- Có – cập nhật theo PnL.

---

### 3.5 Lệnh TP / SL
- Tổng số lệnh TP (loại TAKE_PROFIT, TAKE_PROFIT_MARKET).
- Tổng số lệnh SL (loại STOP, STOP_MARKET).
- Đếm từ danh sách Open Orders.

---

### 3.6 Quy tắc cập nhật Overview

| Thành phần | Realtime theo tick | Theo event / Sync |
| :--- | :---: | :---: |
| Tổng PnL | Có | |
| Tổng ROI | Có | |
| Counts (Vị thế, Long/Short) | | Có |
| Lệnh TP/SL | | Có |
| TP/SL coverage | | Có |

---

## 4. CHỌN TÀI KHOẢN (ACCOUNT SCOPE)

- Dropdown hoặc tab
- Ví dụ: `H124`

Quy tắc:
- Mỗi account = 1 scope dữ liệu
- Đổi account → reload toàn bộ overview + bảng
- Không trộn dữ liệu nhiều account

### ACCOUNT SCOPE – PHẠM VI ÁP DỤNG

- **Account scope CHỈ áp dụng cho:**
  - **Vị thế**
  - **Lệnh chờ**
  - **Thống kê**

1) UI Account Scope
- UI hiển thị danh sách tài khoản (ví dụ: `H124`, `H125`, ...).
- Mỗi account là một **scope dữ liệu độc lập**; UI chỉ hiển thị dữ liệu của account đang được chọn.

2) Hành vi khi đổi tài khoản
- Khi user đổi account: **clear toàn bộ state UI** (filters, selection, modals, cached lists).
- Thực hiện **refetch** theo thứ tự bắt buộc: **Vị thế** → **Lệnh chờ** → **Thống kê**.
- TUYỆT ĐỐI **KHÔNG reuse** dữ liệu cũ giữa các account.

3) Request UI → Backend
- Mọi request thuộc Vị thế / Lệnh chờ / Thống kê **bắt buộc** kèm `accountId`.
- `accountId` chỉ là tham số nội bộ để Master/Worker chọn credentials, **KHÔNG** gửi lên Binance.

4) Backend & Credentials (quy tắc chặt chẽ)
- **Master KHÔNG gọi Binance trực tiếp**; Master chỉ **route** request theo `accountId` tới Worker thích hợp.
- **Worker** giữ **API key/secret** và quản lý REST + WebSocket context cho mỗi account.
- Mỗi account tương ứng đúng **1 Worker context** (REST + WS + credentials).

5) Nguyên tắc quan trọng
- TUYỆT ĐỐI KHÔNG trộn dữ liệu giữa các account.
- WebSocket event **chỉ** update UI khi `accountId` của event khớp với scope hiện tại.
- Khi switch account: **unsubscribe** WS cũ và **subscribe** WS mới theo account được chọn.

6) Các tab KHÔNG có Account Scope
- **Altcoin** và **Log** không thuộc scope dữ liệu theo account:
  - Altcoin: dữ liệu global theo market, không phụ thuộc API key/account.
  - Log: log hệ thống / bot / hành động; nếu filter theo account chỉ là filter hiển thị, không ảnh hưởng dữ liệu gốc.

---

## ALTCOIN (CHƯA TRIỂN KHAI – ĐỂ TRỐNG)
- Trạng thái: NOT IMPLEMENTED
- UI: placeholder text, **KHÔNG gọi API**, **KHÔNG có tính năng**
- Ghi chú: triển khai sau (v1.x), không ảnh hưởng Vị thế/Lệnh chờ/Thống kê
- **Không thuộc account scope dữ liệu** (nếu filter account chỉ là filter hiển thị)

---

## 5. BẢNG DANH SÁCH VỊ THẾ

### 5.1 Dữ liệu đầu vào (Source of Truth)
Mỗi dòng trong bảng được map từ object **PositionRisk** (Binance USDT-M) với các trường dữ liệu chuẩn:

- `symbol`: string (Tên cặp tiền, ví dụ: BTCUSDT).
- `positionAmt`: string (Số lượng coin; dương = LONG, âm = SHORT).
- `entryPrice`: string (Giá vào trung bình).
- `markPrice`: string (Giá đánh dấu hiện tại).
- `unRealizedProfit`: string (Lãi/lỗ chưa chốt tính bằng USDT).
- `liquidationPrice`: string (Giá thanh lý).
- `leverage`: string (Đòn bẩy đang sử dụng).
- `maxNotionalValue`: string (Giá trị danh nghĩa tối đa cho mức leverage).
- `marginType`: string ("cross" | "isolated").
- `isolatedMargin`: string (Ký quỹ cô lập - nếu có).
- `isAutoAddMargin`: string ("true" | "false").
- `positionSide`: string ("LONG" | "SHORT" | "BOTH" - Chế độ Hedge/One-way).
- `notional`: string (Giá trị danh nghĩa hiện tại của vị thế).
- `isolatedWallet`: string (Số dư ví ký quỹ cô lập).
- `updateTime`: number (Thời gian cập nhật cuối cùng tính bằng ms).

---

### 5.2 Mapping dữ liệu sàn → Cột hiển thị

#### 5.2.1 Coin / Lev
- **Symbol**: `symbol`.
- **Side**: 
  - Nếu `positionSide` là **LONG** hoặc **SHORT** -> Dùng trực tiếp.
  - Nếu `positionSide` là **BOTH**:
    - `positionAmt > 0` -> **LONG**.
    - `positionAmt < 0` -> **SHORT**.
    - `positionAmt = 0` -> **Ẩn dòng này** (Vị thế đã đóng).
- **Leverage**: `leverage` + "x".
- **Margin Mode**: Hiển thị `marginType` (cross/isolated).

#### 5.2.2 Entry
- `entryPrice`: Giá vào trung bình (Không realtime).

#### 5.2.3 TP / SL
- **Nguồn**: Lấy từ **Open Orders**.
- **Quy ước loại lệnh**:
  - **TP**: `TAKE_PROFIT`, `TAKE_PROFIT_MARKET`.
  - **SL**: `STOP`, `STOP_MARKET`.
- **Đảo chiều (Side)**:
  - Vị thế **LONG** -> Lệnh TP/SL là **SELL**.
  - Vị thế **SHORT** -> Lệnh TP/SL là **BUY**.
- **Ưu tiên**: Lệnh có `reduceOnly=true` hoặc `closePosition=true`.
- **Trạng thái**:
  - Chưa có: `—`
  - Đang xử lý: `PENDING`
  - Thất bại: `FAILED`

#### 5.2.4 Lãi / Lỗ
- **PnL (USDT)**: Ưu tiên dùng `unRealizedProfit` trực tiếp từ sàn. Tự tính (Fallback) khi thiếu dữ liệu.
- **Công thức tính (ƯỚC TÍNH)**:
  - **LONG**: `PnL = (markPrice - entryPrice) * abs(positionAmt)`
  - **SHORT**: `PnL = (entryPrice - markPrice) * abs(positionAmt)`
- **ROI (%)**: `ROI% = (PnL / margin) * 100`.
  - Hiển thị “ƯỚC TÍNH” nếu dùng margin ước tính cho Cross.

#### 5.2.5 Action
- **Sửa**: Mở modal TP/SL.
- **Đóng**: Market close.

---

## 6. TÍNH TOÁN & REALTIME

### 6.1 Công thức tính toán (Fallback / Ước tính)

1. **PnL (USDT)**: 
   `PnL = dir * (markPrice - entryPrice) * abs(positionAmt)`
   *(dir = 1 cho LONG, -1 cho SHORT)*.

2. **Notional (USDT)**:
   `notional = abs(positionAmt) * markPrice`.

3. **Margin (dùng để tính ROI)**:
   - Nếu `marginType == "isolated"`: 
     - Ưu tiên dùng `isolatedMargin`.
     - Fallback: `isolatedWallet`.
   - Nếu `marginType == "cross"`: 
     - UI ước tính: `margin_est = notional / leverage`.
     - Hiển thị nhãn **“ƯỚC TÍNH”**.

4. **ROI (%)**:
   `ROI% = (PnL / margin) * 100`.

---

### 6.2 Quy tắc Realtime

| Cột | Realtime | Ghi chú |
| :--- | :---: | :--- |
| **markPrice** | ✅ | Theo đúng symbol của dòng đó |
| **PnL (USDT)** | ✅ | Ưu tiên unRealizedProfit sàn |
| **ROI (%)** | ✅ | Hiển thị “ƯỚC TÍNH” nếu là Cross |
| entryPrice | ❌ | Chỉ cập nhật khi sync |
| leverage | ❌ | Chỉ cập nhật khi sync |
| TP / SL | ❌ | Chỉ cập nhật khi sync/ACK |

---

## 7. TP / SL – NGUYÊN TẮC HIỂN THỊ

### 7.1 Trạng thái mặc định
- Khi mở vị thế:
  - TP = ❌
  - SL = ❌

---

### 7.2 TP / SL chỉ xuất hiện khi
- Người dùng sửa TP/SL
- Backend xác nhận thành công

---

### 7.3 TP / SL KHÔNG realtime
- Không nhảy theo giá
- Chỉ đổi khi:
  - ACK thành công
  - Đồng bộ từ sàn

---

## 8. ACTION: SỬA TP/SL

### 8.1 Request UI gửi (Tối thiểu)
- `accountId`
- `symbol`
- `side` (LONG/SHORT)
- `tpSpec`: Giá hoặc ROI% mong muốn.
- `slSpec`: Giá hoặc ROI% mong muốn.
- `requestId`: Idempotency key.

### 8.2 ACK – XÁC NHẬN XỬ LÝ

| ACK | UI xử lý |
| :--- | :--- |
| **RECEIVED** | Đã nhận request -> Disable các nút input trong modal. |
| **APPLIED** | Thành công -> Tự động đóng modal -> Cập nhật bảng (Refetch open orders). |
| **FAILED** | Thất bại -> Giữ modal -> Show thông báo lỗi -> Cho phép sửa/retry. |

*Lưu ý: Nếu Timeout chờ ACK -> Show "Đang đồng bộ..." + nút retry/close thủ công.*

---

### Flow Sửa TP/SL (Master → Worker → Binance)
1) **UI → Master (Internal API)**
- Request schema (ví dụ):
```json
{
  "accountId":"...",
  "symbol":"ETHUSDT",
  "positionSide":"LONG|SHORT|BOTH",
  "tpSpec":{"mode":"ROI|PRICE","value":100},
  "slSpec":{"mode":"ROI|PRICE","value":-100},
  "clientRequestId":"uuid"
}
```
- Master nhận request, tạo `masterRequestId`, kiểm tra idempotency và enqueue dispatch.

2) **Master → Worker (Socket RPC)**
- Master chọn worker theo `accountId` (routing table) và gửi message: `{clientRequestId, masterRequestId, accountId, action:"SET_TP_SL", payload}`.
- Worker xác nhận nhận message và gửi ACK `RECEIVED` về Master.

3) **Worker → Binance**
- Worker validate params, chuyển thành REST calls lên Binance (DELETE/POST/ORDER) tuỳ trường hợp, hoặc đặt lệnh TP/SL.
- Worker chờ REST response và/hoặc theo dõi UserData WS để xác nhận lệnh tạo thành công trên sàn.

4) **Worker → Master (ACK & Events)**
- ACK state machine (ACK payload gồm `clientRequestId`, `accountId`, `symbol`, `status`, `errorCode`, `errorMsg` nếu có):
  - `RECEIVED`: worker đã nhận & validate.
  - `APPLIED`: worker gọi Binance thành công (REST 200) hoặc đã tạo order.
  - `FAILED`: worker validate lỗi hoặc Binance trả lỗi.
- Sau khi REST thành công, worker tiếp tục chờ WS/UserData hoặc sync để gửi event `OPEN_ORDERS_UPDATED` / `TP_SL_UPDATED` / `ORDER_TRADE_UPDATE` tới Master.

5) **Master → UI**
- Master broadcast ACK ngay khi nhận (RECEIVED/APPLIED/FAILED) để UI cập nhật modal state.
- Master broadcast realtime event khi nhận event từ worker (OPEN_ORDERS_UPDATED / TP_SL_UPDATED) để UI cập nhật bảng & Overview.

**Quy tắc**:
- Áp dụng theo **QUY TẮC WS vs ACK (SOURCE OF TRUTH)** ở trên.


## 8A. MODAL “SỬA TP/SL” (UI + VALIDATION + STATE)

### 8A.1 Mục tiêu
Cung cấp giao diện chỉnh sửa lệnh chốt lời/dừng lỗ chính xác cho từng vị thế.

### 8A.2 Dữ liệu hiển thị (Readonly)
- **Thông tin vị thế**: Symbol, Side, Leverage, Margin Mode, Entry Price.
- **Realtime**: Mark Price, PnL hiện tại.
- **Tooltip**: Liquidation Price (Giá thanh lý).

### 8A.3 Input editable
- **TP**: Chọn chế độ nhập (Theo Giá HOẶC Theo ROI%).
  - Tỷ lệ đóng: Mặc định 100%.
- **SL**: Chọn chế độ nhập (Theo Giá HOẶC Theo ROI%).
  - Tỷ lệ dừng: Mặc định 100%.

### 8A.4 Preview “Giá dự kiến” (Chỉ để xem)
- Khi nhập ROI%, UI hiển thị giá dự kiến (Dùng Entry + Leverage).
- Ghi nhãn **“ƯỚC TÍNH”** nếu marginType=cross.

### 8A.5 Validation bắt buộc theo side
- **LONG**: TP > entry, SL < entry.
- **SHORT**: TP < entry, SL > entry.
- Không cho TP = SL.
- Không cho mở modal nếu `abs(positionAmt) = 0`.

### 8A.6 State Machine & ACK
- `IDLE` → `EDITING` → `SUBMITTING (PENDING)` → `APPLIED/CLOSED` hoặc `FAILED/EDITING`.
- Áp dụng theo **QUY TẮC WS vs ACK (SOURCE OF TRUTH)** ở trên.
- **FAILED**: Giữ modal + show lỗi + cho retry.
- **Timeout**: Hiển thị “đang đồng bộ” + nút gửi lại (requestId mới).

### 8A.7 Sau khi APPLIED
- Refetch open orders hoặc chờ event `openOrdersUpdated`.
- Cập nhật cột TP/SL trên bảng và Coverage ở Overview.
- Áp dụng theo **QUY TẮC WS vs ACK (SOURCE OF TRUTH)** ở trên.

---

## 9. ACTION: ĐÓNG VỊ THẾ

### 9.1 Luồng xử lý
- Click Đóng -> Confirm -> Gửi Market Close request.
- UI giữ dòng đó ở trạng thái "Closing..." (optional) hoặc disable row.

### 9.2 Điểm kết thúc (Xóa dòng)
Chỉ thực sự remove dòng khỏi bảng khi:
1. Nhận event `POSITION_CLOSED`.
2. HOẶC kết quả sync từ sàn trả về `positionAmt == 0`.

---

## 10. HÀNH ĐỘNG HÀNG LOẠT – ALL TP/SL

- Gắn TP/SL cho nhiều vị thế
- Theo rule định sẵn

Bắt buộc:
- Confirm
- ACK
- Log

---

## 10A. CÁC VẤN ĐỀ CỐT LÕI (ROOT CAUSES) & NGUY CƠ SAI TRẠNG THÁI

1. **Lệch Position vs Open Orders**: Mapping TP/SL sai do symbol hoặc side đảo chiều không khớp.
2. **ACK trước/Event sau (Out-of-order)**: ACK trả về trước nhưng dữ liệu Open Orders chưa kịp cập nhật qua websocket gây nháy UI.
3. **Idempotency**: Double-click hoặc retry tạo nhiều lệnh TP/SL thừa nếu thiếu `requestId`.
4. **Precision/tickSize/stepSize**: Giá hoặc số lượng không khớp quy định của sàn dẫn đến lệnh bị reject.
5. **Hedge mode**: Xử lý sai logic khi `positionSide = BOTH` (phải dựa vào dấu của `positionAmt`).
6. **ROI Cross ước tính**: Thiếu dữ liệu margin thật nên ROI chỉ mang tính tham khảo (cần dán nhãn “ƯỚC TÍNH”).
7. **Realtime giới hạn**: Chỉ cập nhật PnL/ROI/MarkPrice; tránh cập nhật Entry/Leverage/TP/SL liên tục để ổn định UI.

---

## 11. NGUYÊN TẮC VÀNG (QA CHECKLIST)

1. **Dấu vs Side**: `positionAmt` phải khớp với Side hiển thị. `positionAmt = 0` phải ẩn vị thế.
2. **PnL Logic**: Ưu tiên dùng `unRealizedProfit`. Kiểm tra PnL tăng/giảm đúng chiều với `markPrice`.
3. **Notional**: Phải khớp công thức `abs(positionAmt) * markPrice`.
4. **TP/SL Static**: Áp dụng theo **QUY TẮC WS vs ACK (SOURCE OF TRUTH)** ở trên.
5. **Data Source TP/SL**: Phải ánh xạ đúng từ Open Orders (Side đảo chiều so với position).
6. **ROI Ước tính**: `marginType = cross` thì ROI phải hiển thị kèm nhãn “ƯỚC TÍNH”.
7. **Modal Logic**: Chỉ tự đóng khi nhận ACK `APPLIED`.
8. **Realtime Price**: `markPrice` phải theo đúng symbol của từng vị thế.

---

## 12. KẾT LUẬN
Bản thiết kế này chuẩn hóa theo dữ liệu thực tế từ Binance USDT-M, đảm bảo tính chính xác, khả năng giám sát realtime và an toàn trong thao tác lệnh.

--------------------------------------------------------------------------------------------

# THIẾT KẾ CHI TIẾT – TAB DANH SÁCH → LỆNH CHỜ (OPEN ORDERS)

## Cây chức năng (Tree) – Lệnh chờ
- Lệnh chờ (Open Orders)
  - Overview + Filters (symbol / status / type / exchangeId)
  - Bảng lệnh (NormalizedOpenOrder fields)
    - Cột dữ liệu: `exchangeId`, `accountId`, `symbol`, `orderId`, `clientOrderId`, `type`, `side`, `positionSide`, `price`, `stopPrice`, `qty`, `status`, `reduceOnly`, `updateTs`
    - Realtime update (order add / update / cancel via `OPEN_ORDERS_UPDATED` / `ORDER_TRADE_UPDATE`)
  - Actions:
    - Cancel 1
    - Cancel TP/SL (group by symbol, chunk <= 10, per-symbol batch)
    - Cancel all (loop per symbol)
    - Countdown auto-cancel
  - ACK vs WS rule (KHÔNG xóa row chỉ dựa vào ACK — WS/event là SOURCE OF TRUTH)
  - Empty / Loading / Worker STALE states
  - WS & Sync
  - Vấn đề cốt lõi / rủi ro
  - QA checklist

## 1. PHẠM VI & MỤC TIÊU NGHIỆP VỤ
- **Lệnh chờ là gì**: Là các lệnh đã được gửi lên sàn thành công nhưng chưa được khớp hoàn toàn (FILLED) hoặc chưa bị hủy (CANCELED/EXPIRED).
- **Dùng để làm gì**: 
  - Giám sát các lệnh Limit đang chờ khớp.
  - Giám sát các lệnh bảo vệ (TP/SL) đang active.
  - Thực hiện hủy lệnh đơn lẻ hoặc hủy hàng loạt.
- **KHÔNG dùng để làm gì**: 
  - Chỉnh sửa lệnh trực tiếp (nghiệp vụ: Hủy và Đặt lại).
  - Xem lịch sử lệnh đã đóng.
- **Source of Truth**: Danh sách Open Orders lấy trực tiếp từ sàn qua API và Websocket.

---

## 2. DỮ LIỆU SÀN TRẢ VỀ (SCHEMA OPEN ORDER)

### 2.1 Ví dụ JSON (Binance USDT-M Futures)
```json
{
  "orderId": 123456789,
  "symbol": "BTCUSDT",
  "status": "NEW",
  "clientOrderId": "h124_order_001",
  "price": "50000.00",
  "origQty": "0.100",
  "executedQty": "0.000",
  "avgPrice": "0.00",
  "type": "LIMIT",
  "side": "BUY",
  "stopPrice": "0.00",
  "workingType": "CONTRACT_PRICE",
  "priceProtect": false,
  "origType": "LIMIT",
  "time": 1673510000000,
  "updateTime": 1673510000000,
  "positionSide": "LONG",
  "closePosition": false,
  "reduceOnly": true
}
```

### 2.2 Các trường dữ liệu chính
- **orderId**: ID duy nhất của lệnh trên sàn.
- **symbol**: Cặp tiền (BTCUSDT, ETHUSDT...).
- **status**: Trạng thái lệnh (NEW, PARTIALLY_FILLED).
- **price**: Giá đặt (cho lệnh LIMIT).
- **origQty**: Số lượng đặt ban đầu.
- **executedQty**: Số lượng đã khớp.
- **type**: Loại lệnh (LIMIT, MARKET, STOP, TAKE_PROFIT...).
- **side**: Chiều lệnh (BUY / SELL).
- **stopPrice**: Giá kích hoạt (cho lệnh TP/SL).
- **reduceOnly / closePosition**: Đánh dấu lệnh chỉ giảm/đóng vị thế.
- **positionSide**: Chiều vị thế ảnh hưởng (LONG / SHORT / BOTH).
- **updateTime**: Thời gian cập nhật cuối cùng (ms).

---

## 3. QUY TẮC HIỂN THỊ LỆNH CHỜ
- **Status lọc**: Chỉ hiển thị các lệnh có status là `NEW` hoặc `PARTIALLY_FILLED`.
- **Ẩn lệnh**: Các lệnh có status `FILLED`, `CANCELED`, `EXPIRED`, `REJECTED` phải được loại bỏ khỏi bảng ngay lập tức (EXPIRED/REJECTED được coi là kết thúc tương tự CANCELED).
- **Khớp một phần**: Lệnh `PARTIALLY_FILLED` vẫn giữ lại bảng và cập nhật cột "ĐÃ KHỚP".

---

## Vấn đề cốt lõi – Lệnh chờ
1. Out-of-order ACK vs WS (ACK đến trước WS hoặc ngược lại).
2. Partial fill → order vẫn active và phải cập nhật executedQty đúng.
3. Cancel fail do order already filled (REST trả lỗi -2013).
4. Duplicate click / retry → cần idempotency (clientRequestId).
5. BatchOrders limit 10 → phải chunk và xử lý partial failures.
6. allOpenOrders theo symbol → cần loop per symbol và xử lý rate limit.
7. Rate limit / backoff khi thực hiện bulk operations.
8. Hedge mode / positionSide ảnh hưởng tới filter và cancel.
9. EXPIRED/REJECTED là trạng thái kết thúc nhưng không phải cancel → xử lý giống CANCELED.
10. WS disconnect → cần fallback sync định kỳ hoặc refetch.

---

## 4. MAPPING OPEN ORDER → BẢNG UI

| Cột UI | Dữ liệu từ sàn | Ghi chú |
| :--- | :--- | :--- |
| **ORDER ID** | `orderId` | |
| **SYMBOL** | `symbol` | |
| **LOẠI** | Logic phân loại mục 5 | Hiển thị: THƯỜNG / TP/SL |
| **TYPE** | `type` (hiển thị từ `type`; `origType` chỉ dùng debug/fallback) | LIMIT, STOP_MARKET... |
| **SIDE** | `side` | BUY (Xanh) / SELL (Đỏ) |
| **PRICE** | `price` | Hiện "—" nếu là lệnh MARKET |
| **STOP** | `stopPrice` | Hiện "—" nếu không phải lệnh Trigger |
| **AMOUNT** | `origQty` | |
| **FILLED** | `executedQty` | |
| **TIME** | `updateTime` | epoch milliseconds (UTC). UI convert sang timezone local (Asia/Ho_Chi_Minh) và hiển thị dạng HH:mm:ss dd/MM |
| **CANCEL** | (Nút bấm) | Gửi request hủy lệnh |

---

## 5. QUY TẮC PHÂN LOẠI TP / SL (CỰC QUAN TRỌNG)
Hệ thống xác định một lệnh là TP/SL dựa trên loại lệnh, KHÔNG dựa trên so sánh giá.

- **TP (Take Profit)**: 
  - `type` là `TAKE_PROFIT` hoặc `TAKE_PROFIT_MARKET`.
- **SL (Stop Loss)**: 
  - `type` là `STOP` hoặc `STOP_MARKET`.
- **Ưu tiên nhận diện**: Các lệnh có `reduceOnly = true` hoặc `closePosition = true` thường là lệnh bảo vệ.
- **Chốt rule**: Xác định TP/SL dựa trên field `type` trước tiên (`TAKE_PROFIT`, `STOP`, ...). `origType` chỉ dùng làm fallback/debug nếu cần.
- **Lưu ý**: Tuyệt đối không suy đoán TP/SL bằng cách so sánh giá đặt với giá vào lệnh (Entry) trên UI.

---

## 6. HỦY LỆNH – LUỒNG NGHIỆP VỤ & DỮ LIỆU

### 6.1 Hủy một lệnh đơn lẻ
- Người dùng click nút "Hủy".

- Flow Master–Worker (3 lớp mở rộng):
  1. **UI → Master (Internal API)**
     - Request bắt buộc: `accountId`, `symbol`, (`orderId` hoặc `origClientOrderId`), `clientRequestId`.
     - Master kiểm tra idempotency, tạo `masterRequestId` và dispatch đến Worker.
  2. **Master → Worker (Socket RPC)**
     - Master chọn worker theo `accountId` và gửi RPC: `{clientRequestId, masterRequestId, accountId, action:"CANCEL_ORDER", payload}`.
     - Worker trả ACK `RECEIVED` khi nhận và validate.
  3. **Worker → Binance (REST)**
     - Worker gọi `DELETE /fapi/v1/order` với params chính xác, signed và header `X-MBX-APIKEY` (credential worker/mapped).
     - Worker đợi REST response; sau đó theo dõi UserData WS để xác nhận trạng thái cuối.
  4. **Worker → Master (ACK & Events)**
     - Worker gửi `APPLIED` khi REST thành công (200), hoặc `FAILED` nếu lỗi.
     - Worker gửi event `OPEN_ORDERS_UPDATED` / `ORDER_TRADE_UPDATE` khi nhận WS hoặc sync xác nhận trạng thái.
  5. **Master → UI**
     - Master broadcast ACK ngay (RECEIVED/APPLIED/FAILED) và broadcast event realtime khi nhận từ worker.

- **Bulk cancel / Hủy TP/SL**:
  - UI → Master: gửi danh sách orders (clientRequestId).
  - Master → Worker: dispatch per `accountId`, worker **group theo symbol và chunk 10** rồi gọi `DELETE /fapi/v1/batchOrders` cho mỗi chunk.
  - Worker gửi ACK cho từng chunk và gửi `OPEN_ORDERS_UPDATED` khi WS/sync xác nhận.

- **Hủy tất cả (All)**:
  - Master instructs worker to fetch open orders, extract symbols, loop call `DELETE /fapi/v1/allOpenOrders?symbol=<symbol>` per symbol with rate-limit/backoff.
  - Worker sends ACKs and broadcasts updates back to Master then UI.

**ACK vs WS rule**:
- `APPLIED` = REST success; nhưng **WS/UserData** event từ Worker là nguồn xác nhận cuối cùng để remove row (CANCELED/FILLED/EXPIRED/REJECTED).
- Ví dụ REST Response (thành công):
```json
{"orderId":12345,"symbol":"BTCUSDT","status":"CANCELED","clientOrderId":"abc123"}
```
- Ví dụ REST Response (thất bại):
```json
{"code":-2013,"msg":"Order does not exist."}
```
- Ví dụ WebSocket Event (ORDER_TRADE_UPDATE):
```json
{"e":"ORDER_TRADE_UPDATE","o":{"s":"BTCUSDT","i":12345,"X":"CANCELED"}}
```

### 6.2 Backend gửi lệnh lên Sàn (Binance chuẩn)
- **Method**: `DELETE`
- **Endpoint**: `/fapi/v1/order`
- **Query Params**:
  - `symbol`: string
  - `orderId`: long (hoặc `origClientOrderId`)
  - `timestamp`: long
  - `signature`: HMAC-SHA256
  - Optional: `recvWindow` (khuyến nghị `5000`)
- **Header**: `X-MBX-APIKEY`
- **Ví dụ Request**:
  `DELETE https://fapi.binance.com/fapi/v1/order?symbol=BTCUSDT&orderId=123456&timestamp=1673510000000&recvWindow=5000&signature=...`

### 6.3 Trạng thái ACK & Xử lý UI
- **REST Response từ Binance**:
  - **Success (200)**: Body JSON trả thông tin order (orderId, status, clientOrderId...)
  - **Error**: JSON `{code, msg}` (ví dụ: `-2013: Order does not exist`).

- **ACK nội bộ (Backend → UI)**:
  - **RECEIVED**: Backend đã nhận request từ UI và đang xử lý.
  - **APPLIED**: Backend nhận được REST success (200) từ Binance (chú ý: chưa phải là trạng thái cuối cùng nếu chưa có WS event).
  - **FAILED**: Backend gặp lỗi khi gọi Binance hoặc validate request -> gửi FAILED + lỗi cho UI.

- Áp dụng theo **QUY TẮC WS vs ACK (SOURCE OF TRUTH)** ở trên.

### Mapping 3 nút UI → REST API
- **Cancel (hủy từng dòng)**
  - REST: **DELETE /fapi/v1/order**
  - Method: DELETE
  - Endpoint: `/fapi/v1/order`
  - Query params BẮT BUỘC: `symbol`, (`orderId` hoặc `origClientOrderId`), `timestamp`
  - Query params OPTIONAL: `recvWindow` (khuyến nghị `5000`)
  - Header bắt buộc: `X-MBX-APIKEY`
  - Signature: `signature` (HMAC-SHA256) trên toàn bộ query string -> endpoint **SIGNED**.

- **Hủy TP/SL (nút “Hủy TP/SL”)**
  - REST: **DELETE /fapi/v1/batchOrders**
  - Method: DELETE
  - Endpoint: `/fapi/v1/batchOrders`
  - Query params BẮT BUỘC: `symbol`, (`orderIdList` (CSV) hoặc `origClientOrderIdList` (CSV)), `timestamp`
  - Query params OPTIONAL: `recvWindow` (khuyến nghị `5000`)
  - Header bắt buộc: `X-MBX-APIKEY`
  - Signature: `signature` (SIGNED)
  - Giới hạn: **tối đa 10 IDs / 1 request** → **PHẢI CHUNK theo 10**.
  - Vì endpoint yêu cầu `symbol`, backend **phải GROUP theo symbol**.

- **Hủy tất cả (nút “Hủy tất cả”)**
  - REST: **DELETE /fapi/v1/allOpenOrders**
  - Method: DELETE
  - Endpoint: `/fapi/v1/allOpenOrders`
  - Query params BẮT BUỘC: `symbol`, `timestamp`
  - Query params OPTIONAL: `recvWindow` (khuyến nghị `5000`)
  - Header bắt buộc: `X-MBX-APIKEY`
  - Signature: `signature` (SIGNED)
  - Ghi chú: `allOpenOrders` hủy **mọi open orders của 1 symbol**; backend cần loop per symbol.

- **Auto-cancel (Countdown)**
  - REST: **POST /fapi/v1/countdownCancelAll**
  - Method: POST
  - Endpoint: `/fapi/v1/countdownCancelAll`
  - Body/query params: `symbol`, `countdownTime`, `timestamp`, Optional `recvWindow`
  - Header: `X-MBX-APIKEY`
  - Signature: `signature` (SIGNED)

### Batch cancel theo symbol & chunk 10
- Khi thực hiện hủy nhiều TP/SL, backend phải:
  1. Lọc các order thuộc nhóm TP/SL (dựa trên field `type`; `origType` chỉ làm fallback/debug).
  2. Nhóm theo `symbol` (do endpoint yêu cầu `symbol`).
  3. Với mỗi group, chia nhỏ thành chunks tối đa 10 `orderId` và gọi `DELETE /fapi/v1/batchOrders` cho từng chunk.
  4. Ghi log và xử lý retry/backoff khi gặp lỗi rate limit.

### All open orders theo symbol → loop
- Để thực hiện “Hủy tất cả” cho toàn account:
  1. Backend **fetch** danh sách open orders hiện tại.
  2. Lấy danh sách distinct `symbol` có open orders.
  3. Với mỗi `symbol`, gọi `DELETE /fapi/v1/allOpenOrders?symbol=<symbol>&timestamp=...`.
  4. Xử lý rate limit, backoff và ghi nhận kết quả cho từng symbol.

### Auto Cancel All Open Orders (Countdown)
- REST: **POST /fapi/v1/countdownCancelAll**
- Params: `symbol`, `countdownTime`, `timestamp` (+ `recvWindow` optional)
- Ý nghĩa: cơ chế an toàn (fail-safe) để hủy toàn bộ open orders của 1 symbol sau một khoảng thời gian; **không** gắn trực tiếp vào 3 nút hủy, nên đặt mô tả ở mục Cài đặt/Risk.
- `countdownTime = 0` để hủy timer (hủy cơ chế countdown).

### Request schema (UI → Backend)
- **Cancel 1 (Cancel từng dòng)**:
  ```json
  {"exchangeId": "BINANCE", "accountId": "...", "symbol": "BTCUSDT", "orderId": 12345, "clientRequestId": "..."}
  ```
- **Cancel TP/SL**:
  ```json
  {"exchangeId": "BINANCE", "accountId": "...", "scope": "TP_SL_ONLY", "orders": [{"symbol":"BTCUSDT","orderId":123}, ...], "clientRequestId": "..."}
  ```
- **Cancel ALL**:
  ```json
  {"exchangeId": "BINANCE", "accountId": "...", "scope": "ALL", "clientRequestId": "..."}
  ```
- Ghi chú: `accountId` là tham số nội bộ để backend chọn API key/secret; Binance API không chấp nhận `accountId`.

Áp dụng theo **QUY TẮC WS vs ACK (SOURCE OF TRUTH)** ở trên.


---

## 7. HỦY HÀNG LOẠT (BULK CANCEL)
- **Hủy tất cả TP/SL**: Chỉ gửi lệnh hủy cho các orderId được phân loại là TP/SL.
- **Hủy tất cả lệnh**: Gửi lệnh hủy cho toàn bộ danh sách lệnh chờ của symbol/account đó.
- **Dữ liệu**: Gửi mảng danh sách `orderId` (sử dụng `DELETE /fapi/v1/batchOrders` tối đa 10 IDs theo `symbol`). Đối với hủy tất cả theo `symbol` dùng `DELETE /fapi/v1/allOpenOrders`. 

---

## 8. REALTIME & SYNC

**NGUỒN DỮ LIỆU (SOURCE OF TRUTH) - UPDATED:**
- **Cũ:** Fetch REST API định kỳ.
- **Mới:** **Binance User Data Stream** (WebSocket).
  - Worker phải duy trì kết nối: `wss://fstream.binance.com/ws/{listenKey}`.
  - ListenKey phải được gia hạn (keep-alive) mỗi 50 phút (`PUT /listenKey`).

**XỬ LÝ SỰ KIỆN:**
- Lắng nghe event: **`ORDER_TRADE_UPDATE`**.
- Khi nhận event có trạng thái `FILLED`, `CANCELED`, `NEW`:
  - Worker bắn ngay lập tức về Master -> UI.
  - **Không chờ** REST API trả kết quả đặt lệnh.
  - UI cập nhật bảng lệnh chờ và số dư dựa trên event này (Tốc độ < 100ms).
- **Partial Fill**: Khi nhận event khớp một phần, cập nhật trường `executedQty` tại chỗ, không remove dòng.

---

## CHUẨN HÓA EVENT MODEL (Worker → Master → UI)
Mô tả các event chuẩn (normalized):

- **POSITION_SNAPSHOT**: current positions snapshot
  - fields: `eventType`, `accountId`, `ts`, `payload:{positions}`, `traceId`
- **POSITION_UPDATED**: incremental position change
  - fields: `eventType`, `accountId`, `symbol`, `ts`, `payload`, `traceId`
- **OPEN_ORDERS_SNAPSHOT**: full open orders
  - fields: `eventType`, `accountId`, `ts`, `payload:{orders}`, `traceId`
- **OPEN_ORDERS_UPDATED**: incremental order add/update/cancel
  - fields: `eventType`, `accountId`, `symbol`, `ts`, `payload`, `traceId`
- **ORDER_TRADE_UPDATE** (normalized)
  - fields: `eventType`, `accountId`, `symbol`, `orderId`, `ts`, `payload`, `traceId`
- **TP_SL_ACK**
  - fields: `eventType:"TP_SL_ACK"`, `accountId`, `symbol`, `clientRequestId`, `status:RECEIVED|APPLIED|FAILED`, `ts`, `payload:{errorCode,errorMsg}`
- **CANCEL_ACK**
  - fields: `eventType:"CANCEL_ACK"`, `accountId`, `symbol`, `clientRequestId`, `status`, `ts`, `payload`

**Nguyên tắc**: mọi event luôn kèm `accountId`, `ts`, và `clientRequestId`/`traceId` nếu liên quan đến hành động để đảm bảo trace và idempotency.

### Schema tối thiểu cho mọi event
- `eventId` (uuid)
- `eventType`
- `exchangeId` ("BINANCE"|"BYBIT"|...)
- `accountId`
- `symbol` (optional)
- `ts` (ms)
- `sourceWorkerId`
- `clientRequestId` (optional)
- `payload`

### Dedupe & ordering rules
- **Master dedupe**: dedupe theo `(accountId, eventType, eventId)` khi ingest từ workers.
- **UI dedupe**: dedupe theo `eventId` khi hiển thị.
- **Out-of-order handling**: xử lý theo `ts`; không overwrite state mới bằng state cũ (compare timestamps before applying).

### Versioning cho Position/OpenOrders
- Thêm hai trường `positionVersion` và `ordersVersion` (số nguyên, monotonic tăng) do **Worker** quản lý và tăng khi phát **full snapshot** hoặc **incremental update**.
- Quy tắc so sánh: **so sánh numeric**, không dùng timestamp hay string; Master **chỉ apply** update khi version > current_version; nếu bằng thì bỏ qua để tránh replay.
- UI chỉ **render** khi event/snapshot kèm `version >= current_version` (đảm bảo WS trễ không overwrite state mới).
- Snapshot/Update phải kèm cả version và `sourceWorkerId` để trace.
- Khi Worker recover: gửi full snapshot kèm version hiện tại (ví dụ `{positions, openOrders, positionVersion, ordersVersion}`) để Master resync, cập nhật version và broadcast tới UI.
- Ghi chú triển khai: bắt buộc có unit test kiểm tra case version thấp/nhãn duplicate và logging khi phát hiện version mismatch.

### PATCH OPTIONAL – ENTERPRISE HARDENING (LOCK KÉT SẮT)

## A) CONFIG VERSIONING TOÀN HỆ THỐNG (RECOMMENDED)

### A.1 Mục tiêu
- Tránh Worker dùng config cũ khi reconnect / restart.
- Đảm bảo mọi Worker chạy cùng version cấu hình và hành vi nhất quán.

### A.2 Định nghĩa Version
- `platformConfigVersion` (global)
- `btcSettingsVersion`
- `accountConfigVersion` (optional, per-account config schema)

### A.3 Quy tắc
- Mọi thay đổi cấu hình (config change) **phải** tăng version (+1) và persist atomically.
- Sau khi persist, Master **emit** event `*_CONFIG_UPDATED` (ví dụ `BTC_SETTINGS_UPDATED`) kèm `version` và `ts`.
- Worker lưu `localVersion` và **chỉ** reload khi `incomingVersion > localVersion`.
- Khi Worker reconnect hoặc restart: Worker fetch full config snapshot (or request from Master) và đồng bộ version trước khi nhận job hoặc xử lý hành động.
- Implementation notes: persist versions cùng với `updatedBy`, `updatedAt` và `settingsVersion` để audit và rollback.

### A.4 Event mẫu
```json
{
  "eventType": "BTC_SETTINGS_UPDATED",
  "version": 12,
  "ts": 1672531200000
}
```

### Ghi chú vận hành
- Event `*_CONFIG_UPDATED` nên có durability (persisted/streamed) để Worker mới join có thể replay.
- Master/Worker phải log khi phát hiện `incomingVersion <= localVersion` để dễ debug (version mismatch).

### Ứng dụng (ví dụ)
- Khi UI lưu BTC Settings: Master persist settingsVersion (n+1) → emit `BTC_SETTINGS_UPDATED(version=n+1)` → Worker nhận event, nếu `version > localVersion` thì reload config và ack receipt.

### Lưu ý bảo mật
- Không embed credentials trong config snapshots; chỉ include refs (e.g. `vaultKeyRef`) nếu cần.

## B) SYSTEM READ-ONLY / MAINTENANCE MODE (OPTIONAL)

### B.1 Mục tiêu
- Cho phép Admin bật chế độ bảo trì để:
  - chặn mọi hành động giao dịch (trade actions)
  - vẫn cho phép xem dữ liệu (read-only)

### B.2 Định nghĩa
- Global flag do Master quản lý:
  - `systemReadOnly: boolean`
- Optional: `readOnlyReason: string`
- Optional: `readOnlySince: ts`

### B.3 Quy tắc cưỡng chế (LOCKED)
Khi `systemReadOnly = true`:
- Master reject tất cả action giao dịch:
  - PLACE_ORDER
  - SET_TP_SL
  - CANCEL_ORDER / CANCEL_ALL / CANCEL_BATCH / COUNTDOWN_CANCEL
  - CLOSE_POSITION
  - AUTO_BET / MODEL_EXECUTE (nếu có)
- Response chuẩn:
  - HTTP 409
  - `{ errorCode: "SYSTEM_READ_ONLY", message: "System in maintenance mode" }`

Khi `systemReadOnly = true`:
- WS/events vẫn chạy bình thường (positions/openOrders/balance…)
- UI hiển thị banner “Maintenance mode” và disable các nút giao dịch

### B.4 Event realtime (Master → UI)
```json
{
  "eventType": "SYSTEM_MODE_UPDATED",
  "systemReadOnly": true,
  "reason": "maintenance",
  "ts": 1672531200000
}
```


### BOOT & RESYNC SEQUENCE
- Khi UI mới connect WS hoặc refresh (cold connect):
  1. **Worker/Master gửi** `POSITIONS_SNAPSHOT` (kèm `positionVersion`).
  2. **Worker/Master gửi** `OPEN_ORDERS_SNAPSHOT` (kèm `ordersVersion`).
  3. Sau khi nhận đủ **snapshots**, mới apply incremental events (`POSITION_UPDATED`, `OPEN_ORDERS_UPDATED`, `ORDER_TRADE_UPDATE`) theo thứ tự nhận được.
- Quy tắc UI: **không render trạng thái cuối cùng** nếu chưa nhận đủ cả hai snapshot; cho phép render skeleton/loading cho tới khi có snapshots.
- Ví dụ snapshot (rút gọn):
```json
{"eventType":"POSITIONS_SNAPSHOT","accountId":"H124","positionVersion":123,"ts":1672531200000,"payload":{"positions":[...]}}
```
```json
{"eventType":"OPEN_ORDERS_SNAPSHOT","accountId":"H124","ordersVersion":77,"ts":1672531200000,"payload":{"orders":[...]}}
```
- Khi **switch account**: clear toàn bộ state UI, **unsubscribe** WS cũ, **subscribe** WS mới; refetch theo thứ tự **Vị thế → Lệnh chờ → Thống kê**; chỉ apply event nếu `accountId` khớp scope hiện tại.
- Khi **WS disconnect**: UI show banner “Mất realtime – đang đồng bộ…”, Master/Worker thực hiện resync bằng snapshots theo policy Retry/Backoff (xem mục TIMEOUT / RETRY / BACKOFF).

### QUY TẮC WS vs ACK (SOURCE OF TRUTH)
- **ACK** (`RECEIVED` / `APPLIED` / `FAILED`): chỉ xác nhận hành động kỹ thuật (trace, retry, hiển thị trạng thái xử lý).
- **WebSocket / Event**: là **trạng thái CUỐI CÙNG** để cập nhật UI (CANCELED / FILLED / PARTIAL / POSITION_UPDATED, ...).
- **UI KHÔNG được cập nhật trạng thái cuối chỉ dựa vào ACK**; chỉ thay đổi trạng thái hiển thị cuối khi nhận event phù hợp hoặc sync xác nhận.
- **Out-of-order**: xử lý bằng `ts`/`eventId`/`traceId` (không overwrite trạng thái mới bởi event cũ). Áp dụng cho Vị thế, Lệnh chờ và Thống kê.

### TRACE / DEDUPE / ORDERING RULES
- **Trace IDs**:
  - UI luôn gửi `clientRequestId` (UUID) trên mọi yêu cầu có tương tác.
  - Master sinh `masterRequestId` / `traceId` và propagate xuống Worker trong payload.
  - Worker trả ACK/Event kèm `clientRequestId` + `traceId` để đảm bảo trace xuyên suốt.
- **Event schema (tối thiểu)**:
```json
{"eventId":"uuid","eventType":"ORDER_TRADE_UPDATE","accountId":"H124","symbol":"BTCUSDT","orderId":12345,"ts":1672531200000,"traceId":"uuid","payload":{...}}
```
- **Dedupe rules**:
  - **Master dedupe**: theo `(accountId, eventType, eventId)` khi ingest từ workers.
  - **UI dedupe**: theo `eventId` khi hiển thị để tránh double render.
- **Out-of-order protection**:
  - Ưu tiên `positionVersion` / `ordersVersion` khi có: Master/UI **chỉ apply** nếu `version > current_version` (bằng thì bỏ qua).
  - Nếu chỉ có `ts`: so `ts` và không overwrite state mới bởi event cũ (compare timestamps before applying).
  - Luôn log khi phát hiện version mismatch hoặc duplicate/replay.

# ACCOUNT OWNERSHIP & ROUTING (MASTER SOURCE)

- Master lưu mapping canonical: `accountId` -> `{ exchangeId, vpsId, workerId }`.
- Mọi request từ UI phải include `accountId` và `exchangeId`; Master kiểm tra mapping và route tới worker chủ sở hữu.
- Worker **chỉ** xử lý request nếu `accountId` thuộc ownership của nó; nếu không -> trả lỗi `ACCOUNT_OWNERSHIP_MISMATCH`.
- Migrate account (phase 2): disable on old worker -> audit trail -> transfer -> enable on new worker; mọi migration phải ghi `updatedBy`, `updatedAt`, `traceId`.
- Master phải expose admin/API để xem ownership map and audit trail.

# VẤN ĐỀ CỐT LÕI (SYSTEM ROOT CAUSES – LOCK)

Liệt kê (tối thiểu):
- WS / ACK out-of-order (ACK trước, event sau)
- Thiếu idempotency (clientRequestId missing)
- Ownership drift (route nhầm worker / account moved without audit)
- Snapshot thiếu / incremental sai (versioning mismatch)
- Hedge mapping sai (positionSide/positionMode mismatch)
- Precision / filter fail (tickSize / stepSize / minNotional)
- Rate limit / backoff mistakes
- Security leakage (Master lưu credential / log secrets)
- Statistics sai do dùng `markPrice` thay vì realized fills

## LOG (DỮ LIỆU QUAN TRỌNG)

### B1) Mục tiêu
- Debug sai TP/SL, sai cancel, sai trạng thái (ACK/WS), sai thống kê.
- Trace đầy đủ UI → Master → Worker → Binance → event về UI.
- Audit hành động quan trọng.

### B2) Các loại log PHẢI có (chỉ log “quan trọng”, không spam)
1) **ACTION_LOG (bắt buộc)**: mọi hành động giao dịch
- `SET_TP_SL`
- `CANCEL_ORDER` / `CANCEL_BATCH` / `CANCEL_ALL` / `COUNTDOWN_CANCEL`
- `CLOSE_POSITION`
- `STATS_FETCH` (thống kê)

2) **ACK_LOG (bắt buộc)**: `RECEIVED` / `APPLIED` / `FAILED`
- kèm `errorCode`/`errorMsg` nếu `FAILED`

3) **WS_EVENT_LOG (bắt buộc, dạng summary)**: `ORDER_TRADE_UPDATE` / `OPEN_ORDERS_UPDATED` / `POSITION_UPDATED`
- chỉ log event “thay đổi trạng thái” (`CANCELED` / `FILLED` / `PARTIAL` / `POSITION_AMT_CHANGED`)
- không log từng tick giá

4) **ERROR_LOG (bắt buộc)**: lỗi sàn / lỗi ký / rate limit / timeout / worker stale

### B3) Nguồn log
- **Worker**: log REST request/response summary + WS event summary + ACK
- **Master**: log dispatch/routing + dedupe + broadcast + timeout
- **Frontend**: KHÔNG bắt buộc (nếu có thì chỉ log timeout/ retry UI)
- **Lưu ý**: Log **KHÔNG** thuộc account scope dữ liệu; nếu filter account chỉ là filter hiển thị.

### B4) Schema log tối thiểu (JSON line) — chỉ giữ field quan trọng
```json
{
  "ts": 1672531200000,
  "level": "INFO|WARN|ERROR",
  "component": "MASTER|WORKER",
  "workerId": "VPS_190|VPS_191|...",
  "action": "SET_TP_SL|CANCEL_ORDER|CANCEL_ALL|CLOSE_POSITION|STATS_FETCH",
  "accountId": "H124|...",
  "symbol": "BTCUSDT",
  "clientRequestId": "uuid",
  "traceId": "uuid",
  "orderId": 123456789,
  "status": "RECEIVED|APPLIED|FAILED",
  "durationMs": 120,
  "message": "string ngắn",
  "error": {"code":"...", "msg":"..."}
}
```
- Tuyệt đối **KHÔNG log**: `apiKey`, `secret`, `signature`, `raw headers`.

### B5) UI hiển thị Log (tối giản)
- Realtime list (Master → UI socket)
- Filter tối thiểu:
  - `level`
  - `action`
  - `symbol`
  - search theo `orderId` / `clientRequestId` / `traceId`
- Mặc định: chỉ show `INFO|WARN|ERROR` (ẩn `DEBUG`)

### Quy tắc log quan trọng
- Log phải là **JSON-lines** (newline-delimited JSON) để dễ ingest và query.
- Mọi action / ACK / event quan trọng **phải** log tối thiểu: `ts`, `clientRequestId`, `traceId`, `durationMs`, `result` (success/fail), `component` (MASTER|WORKER), `action`.
- Log chỉ ghi **summary** state change hoặc event (ví dụ: ORDER_CANCELED -> CANCELED); tránh log tick/market data spam.
- Tuyệt đối **KHÔNG log**: `apiKey`, `secret`, `signature`, `raw headers` hoặc bất kỳ credential nào.
- Trace propagation: mọi log phải có `traceId` để nối luồng UI→Master→Worker→Binance; Master/Worker cần log `workerId` khi relevant.
- Ghi chú triển khai: cấu trúc log phải dễ filter theo `accountId`, `action`, `level` và hỗ trợ fast lookup theo `clientRequestId` / `traceId` / `orderId`.


## 9. ROOT CAUSES & RỦI RO

1. **Out-of-order ACK/Event**: Nhận tin nhắn hủy thành công sau khi Websocket đã báo lệnh biến mất, có thể gây lỗi logic hiển thị nếu không xử lý tốt.
2. **Partial Fill Race Condition**: Lệnh đang khớp dở dang thì người dùng nhấn Hủy; cần xử lý đúng số lượng thực tế còn lại.
3. **Double Click**: Gửi nhiều yêu cầu hủy cho cùng một `orderId`.
4. **Idempotency**: Thiếu `clientRequestId` dẫn đến không phân biệt được các lượt retry.
5. **Sai phân loại TP/SL**: Mapping sai logic `side` hoặc `type` dẫn đến hiển thị nhầm mục đích lệnh.
6. **Race condition Bulk Cancel**: Sàn xử lý chưa xong lệnh này đã nhận lệnh kia, dẫn đến trạng thái lửng lơ.
7. **Hedge Mode**: Nhầm lẫn `positionSide` dẫn đến gửi lệnh hủy cho nhầm chiều vị thế.

---

## QUY TẮC LỖI & RETRY
- **Worker mất kết nối**: master đánh dấu worker `STALE`; master có thể reassign task hoặc báo lỗi cho UI.
- **Out-of-order event / ACK**: dùng `clientRequestId` + `ts` + `traceId` để reorder và dedupe.
- **Duplicate click / retry**: idempotency dựa trên `clientRequestId` (master + worker kiểm tra trước khi thực hiện).
- **Timeout ACK**: nếu worker không trả ACK trong timeout → master gửi `timeout` cho UI ("đang đồng bộ"), cho phép user retry.

### Worker Health (Heartbeat) & Stale Mode
- Worker gửi **HEARTBEAT** định kỳ (configurable, gợi ý **10s**) kèm `workerId` và `ts`; Master coi heartbeat quá `timeout` (gợi ý **30s**) là không nhận được.
- Nếu Master không nhận heartbeat trong `timeout` → mark worker/account = `STALE` và emit event `WORKER_STALE` (có `workerId`, `accountId`).
- Khi `STALE`:
  - Master **chặn** các action giao dịch mới (SET_TP_SL, CANCEL, CLOSE) cho account đó; API trả lỗi sớm kèm mã lỗi chuẩn (ví dụ `409` + `errorCode: WORKER_STALE`).
  - UI hiển thị banner: **"Worker mất kết nối – chỉ xem dữ liệu cũ"** và disable action buttons liên quan; đề xuất show thời gian last heartbeat.
- Khi worker recover: Worker gửi **full snapshot** (positions + openOrders + positionVersion/ordersVersion + ts); Master resync, clear `STALE`, broadcast `WORKER_RECOVERED` và push resync event tới UI.
- Monitoring: Master phải export metrics (heartbeat_latency, stale_count, recovery_count) và cảnh báo nếu nhiều worker chuyển sang STALE liên tục.
- QA: có tests cho heartbeat timeout, blocking actions, và resync flow.

---

### TIMEOUT / RETRY / BACKOFF (KHÓA CHẶT CHUẨN)
- Các giá trị khuyến nghị (có thể override bằng config):
  - **ACK timeout**: 8s → UI hiển thị “đang đồng bộ…” + cho retry.
  - **Snapshot/Resync timeout**: 15s → nếu quá, show lỗi sync + nút Retry.
  - **Heartbeat interval**: 10s (Worker gửi heartbeat mỗi 10s).
  - **Worker stale threshold**: 30s không có heartbeat → mark `STALE`.
  - **Resync retry schedule**: mỗi 10s trong 60s đầu (10s x6), sau đó exponential backoff 30s, 60s, 120s... (max configurable).
  - **Bulk cancel rate limit/backoff**: khi gặp rate limit → retry exponential backoff 1s, 2s, 4s, 8s, ... max 30s; log và báo cáo per-chunk failure.
- Quy tắc UI/server: timeouts phải configurable per-deployment; mọi retry phải kèm `clientRequestId` để bảo đảm idempotency.

---

## 10. QA CHECKLIST
- [ ] Lệnh vừa đặt xuất hiện tức thì trên bảng (Websocket).
- [ ] Lệnh khớp một phần cập nhật đúng số lượng đã khớp.
- [ ] Nút Hủy bị disable ngay sau khi click và biến mất sau khi có xác nhận.
- [ ] Phân loại đúng lệnh LIMIT (Thường) và lệnh Trigger (TP/SL).
- [ ] Hủy hàng loại TP/SL không làm ảnh hưởng đến các lệnh Limit thông thường.
- [ ] Thời gian `updateTime` hiển thị đúng múi giờ địa phương.

### Empty/Loading/Disconnected states
- **Empty state**: khi không có vị thế / không có lệnh chờ → hiển thị empty state rõ ràng (icon + thông điệp) và cung cấp nút "Refresh"; tránh hiển thị loading vô thời hạn.
- **Loading/Sync**: khi đang sync data → show loading skeleton cho bảng (không block toàn bộ UI); có timeout hiển thị lỗi sync nếu quá lâu (gợi ý 15s).
- **WS disconnect / Worker STALE**: show banner cảnh báo và cung cấp nút "Retry resync"; UI tự thực hiện resync theo chu kỳ cấu hình (gợi ý mỗi 10s trong 1 phút, sau đó backoff).
- Ghi chú QA: kiểm tra empty state, loading skeleton, và hành vi resync khi recover.

----------------------------------------------------------------------------------------------------------------------

# THIẾT KẾ CHI TIẾT – TAB DANH SÁCH → THỐNG KÊ (STATISTICS)

## Cây chức năng (Tree) – Thống kê
- Thống kê
  - Filters: time range (from/to), symbol, side, exchangeId, accountId
  - Summary cards: totalTrades, realizedPnl, fees, netPnl, winRate, tpCount, slCount, manualCount
  - Trades table (trade sessions)
    - Rows: `{symbol, positionSide, openTs, closeTs, entryAvg, exitAvg, qty, realizedPnl, fee, closeReason}`
  - Nguồn dữ liệu
    - `userTrades` (fills)
    - `allOrders` (for close reason / classification)
  - Thuật toán: runningQty về 0 => close trade session (group by symbol + positionSide)
  - Cache / incremental update / idempotent recompute
  - Output contract (GET /stats response)
  - Vấn đề cốt lõi / rủi ro
  - QA checklist

## 1. Mục đích
- Thống kê hiệu suất giao dịch theo **account** được chọn.
- Chỉ thống kê các giao dịch **ĐÃ ĐÓNG** (realized trades).

---

## 2. Nguồn dữ liệu chính (bắt buộc)
- **Không dùng**: `positionRisk`, `markPrice`, `open orders`.
- **Dùng**:
  1. **GET /fapi/v1/userTrades** — nguồn chính để tính các chỉ số:
     - Tổng giao dịch
     - Tổng PNL (realized)
     - Win / Lose / Win rate
  2. **GET /fapi/v1/allOrders** — dùng để phân loại đóng do TP / SL / Manual (dựa trên `type`, `reduceOnly`, `closePosition`).

---

## 3. JSON response mẫu (rút gọn)
- **userTrades (ví dụ)**
```json
[{"symbol":"BTCUSDT","orderId":12345,"time":1673510000000,"realizedPnl":"12.5","commission":"0.02"}]
```
- **allOrders (ví dụ)**
```json
[{"symbol":"BTCUSDT","orderId":12345,"type":"TAKE_PROFIT","reduceOnly":true,"closePosition":true,"time":1673510000000}]
```
(Chỉ giữ các field cần cho thống kê: `realizedPnl`, `commission`, `time`, `symbol`, `orderId`, `type`, `reduceOnly`, `closePosition`)

---

## Thuật toán gom `userTrades` thành 1 giao dịch (1 vị thế đóng)
- **Input**: danh sách fills từ `GET /fapi/v1/userTrades` (dạng list of fills). Mỗi fill có: `symbol`, `time`, `qty`, `side`, `realizedPnl`, `commission`, `positionSide` (nếu hedge).
- **Bước 1 (signedQty)**: tính signedQty cho mỗi fill: `signedQty = +qty` nếu `side == BUY`, `signedQty = -qty` nếu `side == SELL`. Nếu hedge mode, dùng `positionSide` để tách nhóm.
- **Bước 2 (track runningQty)**: nhóm các fills theo `(symbol, positionSide)` và sắp xếp theo `time`. Duyệt các fills, cộng `runningQty += signedQty`.
- **Bước 3 (kết thúc trade)**: khi `runningQty` **quay về 0**, coi đó là **kết thúc 1 trade**:
  - `realizedPnl_trade = SUM(realizedPnl)` của các fills trong trade
  - `commission_trade = SUM(commission)` của các fills trong trade
  - `openTime = min(time)`, `closeTime = max(time)` trong nhóm fills
- **Bước 4 (phân loại TP/SL/Manual)**: join với `allOrders` theo orderId liên quan đến các fills / close events để lấy `type`:
  - TP nếu `type` bắt đầu bằng `TAKE_PROFIT`
  - SL nếu `type` bắt đầu bằng `STOP`
  - Manual nếu `type` in (`MARKET`,`LIMIT`) và `reduceOnly = true`
- **Output**: record trade summary: `{symbol, positionSide, openTime, closeTime, realizedPnl_trade, commission_trade, tradeQty, tradeType(TP/SL/Manual/Other), constituentOrderIds}`.
- **Ghi chú**: algorithm cần xử lý partial fills, pagination, và đảm bảo idempotency khi recompute.

---

## 4. Định nghĩa & Công thức các chỉ số
1. **Tổng giao dịch**
   - Định nghĩa: 1 giao dịch = 1 vị thế được **ĐÓNG**.
   - Điều kiện xác định: có `realizedPnl` và tổng quantity của vị thế về 0 (xác nhận bằng `userTrades`/`allOrders`).

---

## Vấn đề cốt lõi – Thống kê
1. `userTrades` là các fills, không phải trade đóng hoàn chỉnh → cần gom.
2. Partial fill tạo nhiều record → phải gom để tránh sai số.
3. Commission có thể nằm trên nhiều fills → phải tổng hợp đúng.
4. Join `allOrders` để phân loại có thể thiếu nếu timeRange mismatch.
5. Timezone (UTC vs local) gây nhầm lẫn hiển thị.
6. Pagination/limit của `userTrades` (need paging/streaming).
7. Lịch sử dài hạn cần batch/async download (throttling).
8. Dữ liệu thiếu khi WS/REST lag → cần sync/retry.
9. Idempotent recompute khi refetch hoặc retry.
10. Multi-account isolation: không trộn dữ liệu giữa account.

---

2. **Tổng PNL**
   - Công thức: `SUM(realizedPnl) - SUM(commission)` trên tập giao dịch đã đóng.

3. **Win / Lose**
   - Win: `realizedPnl > 0`.
   - Lose: `realizedPnl < 0`.

4. **Win rate**
   - `winRate = (number_of_win_trades / total_trades) * 100`.

5. **Thắng / Thua (đếm)**
   - Đếm theo số giao dịch đã đóng (win / lose).

6. **Phân loại TP / SL / Manual**
   - **TP**: `order.type` = `TAKE_PROFIT` (hoặc `TAKE_PROFIT_MARKET`).
   - **SL**: `order.type` = `STOP` (hoặc `STOP_MARKET`).
   - **Manual**: `order.type` = `MARKET` hoặc `LIMIT` **và** `reduceOnly = true`.
   - **Không phân loại** bằng cách so sánh giá đặt với entry price.

---

## 5. Request / Response Flow (tóm tắt)
- **UI → Master**: `accountId`, `timeRange` (`from`, `to`) — required.
- **Master → Worker**: Master dispatch fetch request tới Worker chịu trách nhiệm cho `accountId` (Worker có credential liên quan):
  - `GET /fapi/v1/userTrades?symbol=&startTime=&endTime=&limit=`
  - `GET /fapi/v1/allOrders?symbol=&startTime=&endTime=&limit=`
- **Worker → Master**: trả raw data hoặc partial aggregation + events.
- **Master → UI**: Master trả **aggregated** thống kê cho UI (Master có thể cache/merge nhiều worker responses).

*Quyết định: lấy dữ liệu thực thi ở Worker (credential per account). Master chịu trách nhiệm aggregation và trả kết quả cho UI.*

## 5A. OUTPUT CONTRACT (GET /stats response)

GET /stats response (canonical):
```json
{
  "exchangeId": "BINANCE",
  "accountId": "H124",
  "fromTs": 1672531200000,
  "toTs": 1672617600000,
  "summary": {
    "totalTrades": 123,
    "wins": 70,
    "losses": 53,
    "winRate": 56.9,
    "realizedPnl": 12345.67,
    "fees": 12.34,
    "netPnl": 12333.33,
    "tpCount": 30,
    "slCount": 20,
    "manualCount": 73
  },
  "rows": [
    { "symbol":"BTCUSDT","positionSide":"LONG","openTs":1672531210000,"closeTs":1672534810000,"entryAvg":30000.1,"exitAvg":31000.5,"qty":0.1,"realizedPnl":100.4,"fee":0.02,"closeReason":"TP" }
  ],
  "cache": { "key":"stats:H124:1672531200000:1672617600000","ttlSec":3600,"lastUpdateTs":1672620000000 }
}
```

RULES (BẮT BUỘC):
- Không dùng `markPrice` / `position` để tính thống kê — chỉ dùng realized values từ fills (`userTrades`) và `allOrders` để phân loại closeReason.
- Response **phải** include `exchangeId` và `accountId`.
- `rows` là các trade sessions (grouped by symbol + positionSide) — algorithm: runningQty → 0 => close session.
- `cache` giúp client know caching status and TTL.

---

## 6. Lưu ý quan trọng
- Thống kê **chỉ cập nhật khi có giao dịch mới** (event hoặc refetch theo lịch).
- Dữ liệu cũ **không thay đổi** theo `markPrice` (chỉ dùng realized fields từ `userTrades`).
- `time` trong API là **epoch milliseconds UTC** — UI convert sang timezone local (Asia/Ho_Chi_Minh) khi hiển thị.
- Kết quả thống kê phải **idempotent**: cùng input (accountId + timeRange) luôn trả về cùng kết quả.
- Mọi chỉ số phải có nguồn truy ngược (trace) về `userTrades` / `allOrders` (ghi log query params để tra cứu).

---

End of Thống kê section.
------------------------------------------------------------------------------------------------------------------------

# THIẾT KẾ CHI TIẾT – TAB CÀI ĐẶT → VPS MANAGEMENT

## 1. MỤC TIÊU
Tab VPS Management dùng để:
- Quản lý hạ tầng VPS (infra layer) nơi chạy Worker
- Thêm / theo dõi / deploy Worker lên VPS
- Đảm bảo Worker được đồng bộ với Master và sẵn sàng xử lý trading

KHÔNG dùng để:
- Quản lý account trading
- Lưu API key/secret sàn
- Gọi sàn trực tiếp

Ghi chú:
- VPS Management **KHÔNG thuộc account scope**
- Chỉ dành cho Admin / Operator

---

## 2. CÂY CHỨC NĂNG (TREE)

Cài đặt → VPS Management
├─ 1. Overview
├─ 2. Thêm VPS mới
│ ├─ Thông tin kết nối (SSH)
│ ├─ Tuỳ chọn Auto Deploy (Free / Manual)
│ └─ Validate & Create
├─ 3. Danh sách VPS
│ ├─ Trạng thái VPS
│ ├─ Trạng thái Worker
│ └─ Thao tác (Retry / Remove / View log)
├─ 4. Deploy Pipeline (Backend)
├─ 5. Đồng bộ Worker ↔ Master
├─ 6. Trạng thái & Retry
├─ 7. Vấn đề cốt lõi (Root Causes)
└─ 8. QA Checklist

---

## 3. OVERVIEW
- Hiển thị tổng số VPS
- Số VPS đang READY / DEPLOYING / FAILED
- Số Worker RUNNING / STALE

Mục đích:
- Giám sát tình trạng hạ tầng
- Phát hiện sớm VPS/Worker lỗi

---

## 4. THÊM VPS MỚI

### 4.1 Dữ liệu nhập
- name: Tên VPS (logic)
- ipAddress
- sshPort
- sshUser
- sshPassword (chỉ dùng nếu Auto Deploy = true)
- maxWorkers
- autoDeploy: boolean (checkbox)

### 4.2 Chế độ FREE vs AUTO DEPLOY

#### A) FREE MODE (autoDeploy = false)
- Hệ thống:
  - Chỉ tạo record VPS
  - status = CREATED
  - KHÔNG chạy SSH
  - KHÔNG deploy worker
- Người dùng:
  - Tự cài Worker thủ công
  - Sau đó dùng chức năng “Register Worker” hoặc Worker tự handshake về Master

Mục đích:
- Dùng cho VPS đã setup sẵn
- Dùng cho môi trường test / hạn chế quyền SSH

---

#### B) AUTO_DEPLOY MODE (autoDeploy = true)
- Hệ thống:
  - Tạo record VPS
  - status = DEPLOYING
  - Chạy pipeline deploy worker qua SSH (async job)
- sshPassword:
  - Chỉ dùng **1 lần** cho deploy
  - KHÔNG log
  - KHÔNG lưu DB
  - KHÔNG trả về UI

---

## 5. DEPLOY PIPELINE (QUAN TRỌNG – BẮT BUỘC)

### 5.1 Nguyên tắc
- Deploy qua SSH **PHẢI tách từng lệnh**
- Mỗi lệnh:
  - chạy độc lập
  - kiểm tra exitCode
  - FAIL là dừng pipeline ngay
- KHÔNG dùng:
  - heredoc
  - chuỗi lệnh dài `&&`
  - wildcard không kiểm soát
- Mục tiêu: tránh lỗi “deploy báo OK nhưng thực tế không chạy”

### 5.2 Các bước deploy (tham chiếu)
1. SSH precheck (ping, whoami)
2. Cài package nền (curl, git)
3. Cài Node.js (idempotent)
4. Cài PM2 (idempotent)
5. Tạo thư mục worker
6. Copy code worker
7. npm install / npm ci
8. Tạo file config/env (không log secret)
9. Start worker bằng PM2
10. Health check local

Nếu bước nào FAIL:
- status = FAILED
- ghi lastError
- cho phép retry

---

## 6. ĐỒNG BỘ WORKER ↔ MASTER (AUTO SYNC)

### 6.1 Sau khi worker start thành công
- Worker **tự động register** về Master:
  - workerId
  - vpsId
  - capabilities
  - ts, version

### 6.2 Master xử lý
- Ghi nhận worker
- Đưa worker vào READY pool
- Cập nhật routing table
- Broadcast event:
  - VPS_STATUS_UPDATED
  - WORKER_STATUS_UPDATED

### 6.3 Retry & Recover
- Nếu register fail:
  - retry với backoff (1s,2s,4s,8s… max 30s)
  - quá timeout → status = FAILED
- Khi recover:
  - worker gửi full handshake
  - master clear FAILED/STALE

---

## 7. TRẠNG THÁI (STATE MODEL)

### VPS Status
- CREATED
- DEPLOYING
- READY
- FAILED
- OFFLINE

### Worker Status
- RUNNING
- STALE
- STOPPED
- ERROR

Quy tắc:
- VPS READY ≠ Worker RUNNING (cần check riêng)
- Worker STALE → Master chặn giao dịch

---

## 8. VẤN ĐỀ CỐT LÕI (ROOT CAUSES & RISKS)

1. Deploy gộp nhiều lệnh → fail ngầm
2. SSH timeout / network chập chờn
3. Deploy chạy 2 lần → duplicate worker
4. Worker chạy nhưng không register về Master
5. Master chưa READY nhưng worker đã nhận job
6. Lộ password SSH qua log / response
7. Worker chết nhưng VPS vẫn “READY”
8. Không idempotent khi bấm “Thêm VPS” nhiều lần

---

## 9. NGUYÊN TẮC AN TOÀN
- Không log: sshPassword, apiKey, secret
- Mọi deploy có deployRequestId
- Mọi thao tác có log step-level
- Worker chỉ gọi sàn, Master không giữ key

---

## 10. QA CHECKLIST

- [ ] Tạo VPS autoDeploy=false → không SSH
- [ ] Tạo VPS autoDeploy=true → deploy từng step
- [ ] Fail giữa chừng → status=FAILED
- [ ] Retry deploy không tạo VPS duplicate
- [ ] Worker start → auto register → READY
- [ ] Worker STALE → UI disable trade
- [ ] Không có log chứa password SSH

---

## KẾT LUẬN
VPS Management là tầng hạ tầng, độc lập account trading, hỗ trợ cả FREE và AUTO DEPLOY, đảm bảo scale và an toàn cho hệ thống H124.

--------------------------------------------------------------------------------

# DANH SÁCH VPS & TRẠNG THÁI KẾT NỐI

## PATCH CHỐT 100% – TRẠNG THÁI VPS ONLINE / OFFLINE (LOCKED)

### ĐỊNH NGHĨA DUY NHẤT (SOURCE OF TRUTH)

**VPS ONLINE**
- CHỈ khi thỏa mãn ĐỒNG THỜI:
  1. Worker trên VPS đã **REGISTER thành công** về Master
  2. Master nhận được **HEARTBEAT hợp lệ** từ Worker
  3. `now - lastHeartbeatAt <= workerStaleThreshold` (ví dụ 30s)

👉 Deploy thành công nhưng **chưa register / chưa heartbeat**  
👉 Worker chạy nhưng **chưa handshake**  
👉 **KHÔNG được coi là ONLINE**

---

**VPS OFFLINE**
- Xảy ra khi MỘT trong các điều kiện sau:
  - VPS mới tạo (`CREATED`) và chưa deploy
  - Deploy đang chạy (`DEPLOYING`) nhưng **chưa có register + heartbeat**
  - Deploy FAILED
  - Worker mất heartbeat quá `workerStaleThreshold`
  - Worker stop/crash/restart nhưng chưa heartbeat lại

👉 Mặc định: **chưa thấy heartbeat = OFFLINE**

---

### QUY TẮC CẤM HIỂU SAI (NON-NEGOTIABLE)

- ❌ KHÔNG dùng trạng thái deploy (CREATED / DEPLOYING / READY) để suy ra ONLINE
- ❌ KHÔNG coi “deploy thành công” là ONLINE
- ✅ ONLINE **chỉ dựa vào kết nối thực tế Worker ↔ Master**

---

### BACKEND LOGIC (KHÓA)

- Master lưu:
  - `lastHeartbeatAt` theo `workerId / vpsId`
- Monitor job:
  - Nếu `now - lastHeartbeatAt > threshold` → emit `VPS_STATUS_UPDATED = OFFLINE`
- Khi nhận heartbeat mới:
  - Update `lastHeartbeatAt`
  - Nếu đang OFFLINE → flip sang ONLINE và emit event

---

### EVENT REALTIME (MASTER → UI)

```json
{
  "eventType": "VPS_STATUS_UPDATED",
  "vpsId": "vps_123",
  "status": "ONLINE | OFFLINE",
  "ts": 1672531200000
}
```

-------------------------------------------------------------------------------------------------------------------------

# THIẾT KẾ CHI TIẾT – TAB CÀI ĐẶT → BTC SETTINGS

## 1. MỤC TIÊU
BTC Settings dùng để:
- Cấu hình **TP / SL mặc định (default rule)** cho các vị thế **BTCUSDT**
- Áp dụng cho **BOT / AUTO BET / MODEL** khi mở vị thế BTC mới
- Giúp người dùng thay đổi chiến lược TP/SL toàn cục cho BTC nhanh chóng

KHÔNG dùng để:
- Đặt lệnh trực tiếp
- Sửa TP/SL cho vị thế BTC đang mở
- Ghi đè TP/SL thủ công của từng vị thế

---

## 2. PHẠM VI ÁP DỤNG (LOCKED)

- Chỉ áp dụng cho **BTCUSDT**
- Chỉ áp dụng cho **vị thế BTC được MỞ SAU KHI lưu cài đặt**
- KHÔNG hồi tố (không ảnh hưởng vị thế đang mở)
- KHÔNG override TP/SL thủ công

---

## 3. VỊ TRÍ TRONG KIẾN TRÚC H124

BTC Settings (Config)
   ↓
Master lưu rule
   ↓
Worker sử dụng rule khi MỞ vị thế BTC mới
   ↓
Worker đặt TP/SL thực tế lên sàn
   ↓
UI cập nhật trạng thái qua WS (SOURCE OF TRUTH)

Ghi chú:
- BTC Settings là **cấu hình**, không phải hành động giao dịch
- TP/SL thực tế vẫn tuân thủ **WS vs ACK**

---

## 4. CÂY CHỨC NĂNG (TREE)

Cài đặt
└─ BTC Settings
   ├─ 1. Take Profit (TP)
   │  ├─ Chế độ TP (ROI % | PRICE – future)
   │  └─ Giá trị TP
   ├─ 2. Stop Loss (SL)
   │  ├─ Chế độ SL (ROI % | PRICE – future)
   │  └─ Giá trị SL
   ├─ 3. Preset nhanh
   │  ├─ Conservative (100 / -50)
   │  ├─ Balanced (200 / -75)
   │  └─ Aggressive (500 / -100)
   └─ 4. Lưu cài đặt BTC

---

## 5. ĐỊNH NGHĨA THAM SỐ

### 5.1 Take Profit (TP)
- mode:
  - ROI (%) – chốt theo % lợi nhuận trên margin
- value:
  - Số dương (ví dụ: 100 = +100% ROI)

Ý nghĩa:
- Khi ROI của vị thế BTC đạt value → Worker đặt lệnh TP

---

### 5.2 Stop Loss (SL)
- mode:
  - ROI (%) – cắt lỗ theo % âm trên margin
- value:
  - Số âm (ví dụ: -50 = -50% ROI)

Ý nghĩa:
- Khi ROI của vị thế BTC đạt value → Worker đặt lệnh SL

---

## 6. HÀNH VI KHI LƯU CÀI ĐẶT

### 6.1 UI → Master
- Gửi request lưu config BTC:
```json
{
  "symbol": "BTCUSDT",
  "tp": { "mode": "ROI", "value": 100 },
  "sl": { "mode": "ROI", "value": -50 }
}
```

### 6.2 Master xử lý (tối thiểu)
- Validate payload: `symbol==BTCUSDT`, `tp.value > 0`, `sl.value < 0`, modes supported.
- Persist config to DB (table `btc_settings` or `platform_settings`) with `updatedBy`, `updatedAt` and `settingsVersion`.
- Emit event `BTC_SETTINGS_UPDATED {symbol, version, ts}` for Workers / UI to consume.
- Respond 200 OK to UI.

### 6.3 Idempotency + ACK (BẮT BUỘC)
- UI gửi `clientRequestId` (UUID) khi bấm “Lưu cài đặt BTC”.
- Master xử lý idempotent theo key: `(symbol=BTCUSDT, action=BTC_SETTINGS_UPDATE, clientRequestId)`.

ACK state machine:
- `RECEIVED`: Master nhận request + validate OK
- `APPLIED`: Persist DB OK + emit `BTC_SETTINGS_UPDATED` OK
- `FAILED`: validate/db error

> Lưu ý: WS/event vẫn là **source of truth**; ACK chỉ để UI disable button/spinner và hiển thị toast thành công/thất bại.

---

## 7. GHI CHÚ & RÀNG BUỘC KỸ THUẬT
- **Không** áp dụng retroactively cho vị thế đã mở.
- Worker **chỉ** dùng rule khi **mở vị thế mới** (create position flow).
- Audit log phải ghi `updatedBy`, `clientRequestId` (nếu có), `settingsVersion`.
- UI nên show current active preset + lastUpdated info.

---------------------------------------------------------------------------------------------------------------

# THIẾT KẾ CHI TIẾT – TAB TÀI KHOẢN → CÀI ĐẶT (ACCOUNT API)

## 1. MỤC TIÊU
Tab Tài khoản → Cài đặt dùng để:
- Tạo và lưu **Account giao dịch (API key)** trên **Worker**
- Gắn account với **VPS/Worker cụ thể**
- Chuẩn bị cho bot / auto / model sử dụng account này để giao dịch

KHÔNG dùng để:
- Giao dịch trực tiếp
- Lưu API key trên Master
- Chia sẻ API key giữa nhiều Worker

---

## 2. PHẠM VI & NGUYÊN TẮC (LOCKED)

- Account **thuộc Worker**, không thuộc Master
- Master **KHÔNG lưu apiKey / secret**
- Master chỉ:
  - route request
  - quản lý metadata (accountId, vpsId, exchange, status)
- API key chỉ tồn tại và được mã hóa tại Worker

---

## 3. CÂY CHỨC NĂNG (TREE)

Tài khoản
└─ Cài đặt
   ├─ 1. Chọn VPS (Worker host)
   ├─ 2. Chọn Sàn giao dịch
   ├─ 3. Thông tin Account
   │  ├─ Tên tài khoản (label)
   │  ├─ API Key
   │  ├─ Secret Key
   │  └─ Số vốn khởi tạo (USDT)
   └─ 4. Lưu tài khoản

---

## 4. CHỌN VPS (BẮT BUỘC)

- Người dùng phải chọn **VPS đã ONLINE**
- Dropdown chỉ hiển thị VPS:
  - status = ONLINE
- Khi chọn VPS:
  - Account sẽ được tạo và lưu **trên Worker thuộc VPS đó**
- Nếu VPS OFFLINE:
  - Không cho lưu account

---

## 5. CHỌN SÀN GIAO DỊCH (EXCHANGE)

### 5.1 Giai đoạn hiện tại (LOCK)
- Chỉ cho phép:
  - `BINANCE`
  - `BYBIT`
- Các sàn khác:
  - disable / ẩn
  - sẽ mở sau

### 5.2 Quy tắc
- Exchange là field **bắt buộc**
- Exchange được lưu cùng account và **không thay đổi sau khi tạo**
- Mỗi exchange dùng **adapter riêng trên Worker**

---

## 6. THÔNG TIN ACCOUNT

### 6.1 Tên tài khoản (label)
- Chỉ dùng để hiển thị
- Ví dụ: `ACC1 Binance`
- Không ảnh hưởng logic giao dịch

### 6.2 API Key / Secret Key
- Nhập từ người dùng
- UI CHỈ gửi lên Master (Internal API). Master relay/routing xuống Worker theo vpsId/workerId. CẤM UI gọi Worker trực tiếp.
- KHÔNG:
  - log
  - cache
  - trả ngược về UI
- Worker:
  - mã hóa và lưu secure storage

### 6.3 Số vốn khởi tạo (USDT)
- Chỉ dùng làm:
  - reference
  - thống kê
  - quản lý risk / allocation
- KHÔNG dùng để:
  - kiểm tra số dư thật
  - sync balance sàn

---

## 7. LUỒNG LƯU ACCOUNT (END-TO-END)

UI
↓
POST /account/create (Master – relay only)

Request (example):
```json
{
  "exchangeId": "BINANCE",
  "vpsId": "vps_01",
  "label": "ACC1 Binance",
  "apiKey": "xxxxx", 
  "secret": "xxxxx",
  "initCapital": 1000,
  "clientRequestId": "uuid"
}
```

↓
Route đến Worker theo vpsId
↓
Worker:
  - validate key
  - test kết nối sàn
  - lưu credential (encrypt-at-rest)
  - trả result
↓
Master:
  - nhận ACK
  - broadcast event cho UI

---

## 8. TRẠNG THÁI ACCOUNT

### Account Status
- `CREATED`
- `ACTIVE`
- `FAILED`
- `DISABLED`

Quy tắc:
- Test API thành công → ACTIVE
- Test fail → FAILED
- Worker OFFLINE → account tạm coi DISABLED

---

## 9. VẤN ĐỀ CỐT LÕI (ROOT CAUSES)

1. Lưu API key ở Master → VI PHẠM
2. VPS OFFLINE nhưng vẫn cho tạo account
3. Log lộ secret
4. Nhầm exchange adapter
5. Dùng chung account cho nhiều Worker
6. Worker chết → account mất kết nối
7. Không test key trước khi lưu

---

## 10. BẢO MẬT (BẮT BUỘC)

- Không log apiKey / secret
- Không expose qua WS
- Worker encrypt key at rest
- Master chỉ biết accountId + status

---

## 11. QA CHECKLIST

- [ ] Không chọn VPS → không lưu được
- [ ] VPS OFFLINE → không lưu được
- [ ] Chọn Binance / Bybit → OK
- [ ] Nhập key sai → FAILED
- [ ] Key đúng → ACTIVE
- [ ] Restart Worker → account vẫn tồn tại
- [ ] Master không có apiKey/secret

---

### PATCH – ACCOUNT API (LOCK 100%)

A) RULE: UI KHÔNG BAO GIỜ GỌI WORKER
- UI **CHỈ** gọi Master Internal API.
- Master đóng vai trò relay / routing đến Worker theo `vpsId / workerId`.
- Cấm mọi kết nối trực tiếp UI → Worker.

B) IDEMPOTENCY + ACK (BẮT BUỘC)
- UI gửi `clientRequestId` (UUID) khi tạo account.
- Master/Worker xử lý idempotent theo key: `(exchange, vpsId, label, clientRequestId)`.

ACK state machine cho CREATE_ACCOUNT:
- `RECEIVED`: Worker nhận request + validate schema.
- `APPLIED`: Worker test key OK + lưu credential thành công.
- `FAILED`: Lỗi validate/test/lưu.

Event (WS – SOURCE OF TRUTH):
- `ACCOUNT_UPDATED {accountId, vpsId, exchange, status, ts}`

C) STORAGE + ENCRYPTION (LOCK RULE)
- Credential **chỉ** lưu ở Worker.
- Worker encrypt-at-rest:
  - `encryptionKey` lấy từ ENV/secret (KHÔNG commit repo).
  - Dữ liệu lưu dạng **encrypted blob** (apiKey/secret không ở dạng plaintext).
- Master tuyệt đối **không** nhận/lưu/ghi log credential.

D) STATUS MAPPING (VPS/WORKER/ACCOUNT)
- VPS OFFLINE: không cho create/update account.
- Worker STALE: account status tạm = `DISABLED`; Master block các action trade cho account đó (HTTP `409` + `errorCode: WORKER_STALE`).
- Worker RECOVER: Worker handshake + verify credential; nếu OK → account `ACTIVE`, nếu lỗi → `FAILED`.

E) SECURITY & LOGGING
- Tuyệt đối **không log** apiKey/secret/signature.
- Log tối thiểu (JSON-lines): `ACTION=CREATE_ACCOUNT`, `ACK=RECEIVED|APPLIED|FAILED`, `errorCode`/`errorMsg` (nếu có).

---------------------------------------------------------------------------------------------------

# THIẾT KẾ CHI TIẾT – TAB TÀI KHOẢN → DANH SÁCH (LIST ACCOUNTS)

## 1. MỤC TIÊU
Tab “Tài khoản → Danh sách” dùng để:
- Hiển thị danh sách các account đã được lưu (credential nằm trên Worker)
- Cho phép thao tác quản trị: XÓA account (xóa trên Worker – source of truth)

KHÔNG dùng để:
- Hiển thị apiKey/secret
- Sửa credential tại Master
- UI gọi Worker trực tiếp

---

## 2. NGUYÊN TẮC KIẾN TRÚC (LOCKED)
- UI → Master → Worker → (Exchange nếu cần)
- Master KHÔNG giữ apiKey/secret
- Worker là nơi lưu credential và là **source of truth** khi xóa account
- WS/Event là source of truth cho UI; ACK chỉ để UX (đóng modal/toast)

---

## 3. CÂY CHỨC NĂNG (TREE)

Tài khoản
└─ Danh sách
   ├─ 1. Load danh sách account đã lưu
   ├─ 2. Hiển thị bảng account
   ├─ 3. Action: Xóa account (trên Worker)
   └─ 4. Empty/Error state (thiết kế UI)

---

## 4. DỮ LIỆU HIỂN THỊ (FIELDS)

Danh sách account phải hiển thị đúng các field theo code hiện hành (không tự chế):
- accountName / name (label hiển thị)
- exchange (BINANCE / BYBIT)
- vpsId / vpsName / vpsIp (nếu có trong model)
- workerId / workerStatus
- status (CREATED/ACTIVE/FAILED/DISABLED)
- initCapital hoặc btcAmount (theo field đang dùng trong code)
- lastUpdate / updatedAt (nếu có)

QUY TẮC:
- Không bao giờ trả về hoặc hiển thị: apiKey, secret, signature
- Nếu field thiếu thì hiển thị “—” (không crash UI)

---

## 5. LUỒNG LOAD LIST (READ)

UI
↓
GET /accounts (Master)
↓
Master route/aggregate metadata (không chứa secret)
↓
Trả danh sách account (sanitized model) — mỗi item phải có: `accountId`, `exchangeId`, `accountName`, `vpsId`, `workerId`, `status`, `initCapital`/`btcAmount`, `lastUpdate`; **KHÔNG** bao gồm `apiKey`/`secret`.

Ghi chú:
- Master có thể lấy list từ:
  (a) registry/cache đồng bộ từ Worker
  (b) hoặc query Worker theo vpsId/workerId (tuỳ implementation)
- Nhưng OUTPUT cho UI luôn là model chuẩn hóa, không có secret.

---

## 6. ACTION: XÓA ACCOUNT (DELETE – SOURCE OF TRUTH Ở WORKER)

### 6.1 UI behavior
- Mỗi row có nút “Xóa”
- Click → confirm dialog:
  “Xóa account <name>? Hành động này xóa credential trên Worker.”
- UI gửi DELETE request lên Master kèm `exchangeId`, `accountId` và `clientRequestId` (UUID). Ví dụ:
```json
{ "exchangeId":"BINANCE", "accountId":"acc_123", "clientRequestId":"uuid" }
```
- Endpoint ví dụ: `DELETE /accounts/{accountId}` hoặc `DELETE /accounts` với body; Master validate `exchangeId`+`accountId` trước khi route đến Worker.

### 6.2 Master behavior
- Master chỉ đóng vai trò:
  - route đến đúng Worker đang giữ account
  - theo dõi ACK (RECEIVED/APPLIED/FAILED)
  - broadcast WS event cho UI

### 6.3 Worker behavior (source of truth)
- Worker nhận lệnh DELETE_ACCOUNT:
  - ACK RECEIVED ngay
  - Xóa account trong storage của worker
  - Verify đã xóa
  - ACK APPLIED nếu OK, FAILED nếu lỗi

### 6.4 WS/Event
- Sau khi APPLIED:
  - emit event: ACCOUNT_DELETED / ACCOUNTS_UPDATED
- UI remove row theo event hoặc refresh list

---

## 7. IDEMPOTENCY (BẮT BUỘC)
- UI luôn gửi `clientRequestId`
- Dedupe key:
  (exchange, accountName, action=DELETE_ACCOUNT, clientRequestId)
- Retry an toàn: không xóa 2 lần, không tạo trạng thái loạn

---

## 8. ERROR/EDGE CASE (CHỈ DESIGN)
- Worker OFFLINE/STALE → delete fail (errorCode=WORKER_OFFLINE)
- Account không tồn tại → 404 (errorCode=ACCOUNT_NOT_FOUND)
- Permission/IO fail khi xóa storage → FAILED (errorCode=STORAGE_ERROR)

UI hiển thị:
- toast lỗi ngắn gọn, không lộ chi tiết nhạy cảm

---

## 9. LOGGING (AN TOÀN)
- Log action: LIST_ACCOUNTS, DELETE_ACCOUNT
- Log ACK: RECEIVED/APPLIED/FAILED
- Không log secret/apiKey/signature

---

## 10. QA CHECKLIST (DESIGN-LEVEL)
- [ ] List hiển thị đúng field theo model code
- [ ] Không lộ credential
- [ ] Delete luôn xóa ở Worker (không xóa giả ở Master)
- [ ] Idempotency đảm bảo retry/double click an toàn
- [ ] WS/Event cập nhật UI đúng chuẩn


---------------------------------------------------------------------------------------------------

# THIẾT KẾ CHI TIẾT – TAB TÀI KHOẢN → TRẠNG THÁI (ACCOUNT STATUS)

## 1. MỤC TIÊU
Tab Tài khoản → Trạng thái dùng để:
- Hiển thị trạng thái ONLINE/OFFLINE của từng account (theo kết nối thực tế Worker ↔ Exchange)
- Hiển thị **số tiền thật (real balance)** trên sàn cho account
- Cảnh báo nhanh bằng **chấm màu nhỏ** ngay trên tab Tài khoản:
  - 🟢 xanh = có thể load balance thành công
  - 🔴 đỏ = không load được balance / worker offline / lỗi credential

Nguyên tắc:
- Đây là màn hình quan sát (monitor), KHÔNG đặt lệnh.
- Không hiển thị apiKey/secret.

---

## 2. UI HIỂN THỊ (LOCKED)

### 2.1 Dot indicator trên tab “Tài khoản”
- Tab “Tài khoản” có 1 chấm nhỏ:
  - 🟢 Green dot nếu ít nhất 1 account đang ONLINE
  - 🔴 Red dot nếu tất cả account OFFLINE hoặc không load được balance
- Chấm chỉ là indicator nhanh, kích thước nhỏ (không chiếm layout).

### 2.2 Nội dung trong tab “Trạng thái”
Hiển thị tối thiểu:
- Tổng số tài khoản
- Last update
- Danh sách account (hoặc summary) gồm:
  - Label
  - Exchange (BINANCE/BYBIT)
  - VPS/Worker (optional hiển thị)
  - Status: ONLINE/OFFLINE
  - Balance (real): ví dụ USDT balance

---

## 3. ĐỊNH NGHĨA ONLINE/OFFLINE (ACCOUNT LEVEL)

### ONLINE (Account)
- Chỉ khi Worker fetch balance từ sàn thành công trong chu kỳ gần nhất:
  - fetch OK
  - parse OK
  - timestamp hợp lệ
=> Status = ONLINE
=> Dot xanh

### OFFLINE (Account)
- Bất kỳ trường hợp nào không fetch được balance:
  - worker offline / stale
  - timeout
  - rate limit
  - invalid api key/permission
  - exchange lỗi
=> Status = OFFLINE
=> Balance hiển thị = 0 (fallback)
=> Dot đỏ

RULE LOCKED:
- Không có balance hợp lệ => OFFLINE + balance=0
- Không “đoán” balance từ dữ liệu cũ nếu đã quá TTL

---

## 4. SOURCE OF TRUTH & LUỒNG DỮ LIỆU

UI
↓ (request/subscribe)
Master (route)
↓
Worker (giữ credential, gọi sàn)
↓
Exchange (balance endpoint)

Master KHÔNG gọi sàn.
Master KHÔNG giữ apiKey/secret.
Worker là nơi duy nhất gọi balance.

---

## 5. CƠ CHẾ FETCH BALANCE

### 5.1 Polling / Schedule (Worker)
- Worker fetch balance định kỳ:
  - interval mặc định: 10s–30s (config)
- Có TTL:
  - balanceTTL = 60s (quá TTL coi như OFFLINE)

### 5.2 Rate limit protection
- Worker phải throttle theo exchange
- Khi rate limit:
  - đánh dấu OFFLINE tạm thời
  - retry backoff (1s,2s,4s… max 30s)

---

## 6. EVENT / WS UPDATE (MASTER → UI)

Worker → Master: ACCOUNT_BALANCE_SNAPSHOT / ACCOUNT_STATUS_UPDATED
Master → UI (WS): ACCOUNT_STATUS_UPDATED

Payload chuẩn hóa:
```json
{
  "eventType": "ACCOUNT_STATUS_UPDATED",
  "accountId": "acc_123",
  "label": "ACC1 Binance",
  "exchange": "BINANCE",
  "vpsId": "vps_01",
  "status": "ONLINE | OFFLINE",
  "balance": { "asset": "USDT", "value": 1234.56 },
  "ts": 1672531200000,
  "reason": "OK | TIMEOUT | WORKER_OFFLINE | INVALID_KEY | RATE_LIMIT | EXCHANGE_ERROR"
}
```

---

## KẾT LUẬN
Tab Tài khoản → Trạng thái là màn hình giám sát, giúp Admin/Operator nắm nhanh tình trạng kết nối và số dư thực cho mỗi account, dựa hoàn toàn vào kết nối thực tế Worker ↔ Exchange và event `ACCOUNT_STATUS_UPDATED`.

--------------------------------------------------------------------------------------------------

# THIẾT KẾ CHI TIẾT – TAB ĐẶT LỆNH (MANUAL TRADE)

## 1. MỤC TIÊU NGHIỆP VỤ
Tab Đặt Lệnh dùng để:
- Mở vị thế (Long/Short) tức thì theo **cấu hình vốn có sẵn** (One-click) hoặc **số tiền Ký quỹ nhập tay**.
- Gắn kèm các lệnh bảo vệ (TP/SL) ngay lúc đặt.
- Thiết lập chế độ Margin (Cross/Isolated) và Đòn bẩy (Leverage) chính xác.

**KHÔNG dùng để:** Sửa lệnh đã đặt (dùng tab Lệnh chờ), Đóng vị thế (dùng tab Vị thế).

## 2. CẤU TRÚC GIAO DIỆN (TREE)
Đặt lệnh
├─ 1. Header (Cấu hình vị thế)
│  ├─ Margin Mode Selector (Cross/Isolated) - *Bắt buộc*
│  └─ Leverage Selector (1x - 150x) - *Bắt buộc*
├─ 2. Thông tin cơ bản
│  ├─ Symbol (Input Text)
│  ├─ Account Scope (Dropdown: Single / All)
│  └─ Altcoin Follow (Checkbox - Phase 2)
├─ 3. Loại lệnh & Giá
│  ├─ Tabs: Market | Limit | Stop Limit
│  ├─ Price (cho Limit)
│  └─ Stop Price (cho Stop)
├─ 4. Khối lượng (CORE LOGIC)
│  ├─ Input "Ký quỹ (USDT)"
│  └─ Logic quy đổi ngầm (USDT → Coin Quantity)
├─ 5. Bảo vệ (TP / SL)
│  ├─ TP Price (Giá chốt lời)
│  └─ SL Price (Giá cắt lỗ)
└─ 6. Action Buttons (Long/Short)

## 3. LOGIC NGHIỆP VỤ & TÍNH TOÁN (LOCKED RULE)

### 3.1 Quy tắc Khối lượng (Quantity Logic)
Backend yêu cầu đầu vào là **Quantity (Số coin)**. UI chịu trách nhiệm xử lý đầu vào từ người dùng (USDT):
- **Trường hợp A (Nhập tiền):** User nhập Ký quỹ (VD: 100 USDT).
  - UI tính: `Quantity = (Input_Margin * Leverage) / MarkPrice`.
  - Payload gửi đi: `{ "quantity": 0.xxx }`.
- **Trường hợp B (Mặc định):** User nhập 0 hoặc để trống.
  - Payload gửi đi: `{ "quantity": 0 }`.
  - Backend (`orderExecutor.js`) tự động lấy `btcAmount` từ DB để tính.

### 3.2 Quy tắc TP / SL
- **Định dạng:** Bắt buộc là **GIÁ (Price)**. Không dùng ROI% hay PnL.
- **Validation:**
  - Lệnh LONG: `SL < Entry < TP`.
  - Lệnh SHORT: `TP < Entry < SL`.

### 3.3 Quy tắc Account Scope
- **Single Account:** Tính toán Quantity dựa trên giá MarkPrice hiện tại.
- **All Accounts:** - Nếu nhập Ký quỹ cụ thể -> Áp dụng cùng khối lượng Coin cho tất cả (Rủi ro lệch vốn).
  - Khuyến nghị dùng chế độ nhập 0 (Mặc định) để mỗi account tự đánh theo vốn riêng.

## 4. API CONTRACT (UI → MASTER)
**Endpoint:** `POST /api/orders`

**Payload chuẩn:**
```json
{
  "idempotencyKey": "uuid",          // Bắt buộc
  "accounts": ["ACC1", "ACC2"],
  "symbol": "BTC/USDT",
  "side": "BUY|SELL",
  "orderType": "MARKET|LIMIT|STOP",
  
  // Cấu hình Vị thế (Bắt buộc)
  "margin_mode": "CROSS|ISOLATED",
  "leverage": 150,                   // Int (1-150)

  // Khối lượng (Core)
  "quantity": 0.05,                  // Float (Số Coin). Gửi 0 nếu dùng config Server.

  // Giá (Tuỳ loại lệnh)
  "price": 50000,                    // Bắt buộc nếu Limit
  "stopPrice": 49000,                // Bắt buộc nếu Stop

  // Bảo vệ (Optional - Giá)
  "tp": 55000,
  "sl": 48000
}
```

## 5. QA CHECKLIST (MANUAL ORDER)
- [ ] Test Case 1 (Default): Để trống Ký quỹ (0) -> Check log Backend xem có lấy đúng btcAmount không.
- [ ] Test Case 2 (Custom): Nhập Ký quỹ 100$, Lev 20x -> Check Payload gửi đi quantity có khớp công thức không.
- [ ] Test Case 3 (TP/SL): Nhập TP/SL dạng Giá -> Lệnh trên sàn có kèm TP/SL không.
- [ ] Test Case 4 (Mode): Chọn Isolated -> Lệnh trên sàn có set Isolated không.
- [ ] Test Case 5 (Min Notional): Nhập 10$ -> UI có chặn gửi lệnh không (Yêu cầu Min 100$)?

## 6. CÁC RÀNG BUỘC KỸ THUẬT (TECHNICAL CONSTRAINTS) - BỔ SUNG

### 6.1 Xử lý số lẻ (Precision Handling)
- **UI:** Tính toán ra số thực (Float), không tự ý làm tròn quá sớm.
  - Ví dụ: `(100 * 150) / 90000 = 0.1666666...`
- **Worker:** Bắt buộc phải áp dụng `stepSize` (bước giá) và `tickSize` của cặp coin để làm tròn xuống (TRUNCATE) trước khi gửi lên sàn.
  - Ví dụ: BTC stepSize là 0.001 -> Worker cắt thành 0.166.

### 6.2 Đồng bộ Min Notional
- Backend `orderExecutor.js` đang chặn cứng `MIN_NOTIONAL = 100 USDT`.
- **UI Validation:** Phải chặn nút gửi nếu `(Margin * Leverage) < 100 USDT`. Hiển thị lỗi: "Giá trị lệnh tối thiểu là 100 USDT".

### 6.3 Fail-safe cho chế độ "All Accounts"
- Khi chọn Scope: "All Accounts" VÀ nhập Ký quỹ cụ thể (Case A):
- UI phải hiện Modal cảnh báo: *"Cảnh báo: Bạn đang áp dụng khối lượng cố định cho TOÀN BỘ tài khoản. Tài khoản vốn nhỏ có thể bị lỗi Margin."*

# CHIẾN LƯỢC ĐẶT LỆNH & CHỐNG BAN (HIGH PERFORMANCE & ANTI-BAN) - LOCKED

## A. KIẾN TRÚC THỰC THI (BROADCAST & PARALLEL)
Để xử lý hàng trăm tài khoản với độ trễ thấp nhất:
1. **Master:** Dùng `io.emit('ORDER_BROADCAST')` để phát lệnh cho toàn bộ Worker cùng lúc (Không loop từng worker).
2. **Worker:** Nhận lệnh và thực thi **Song song (Parallel)** cho danh sách account nó quản lý.
   - Sử dụng: `Promise.allSettled([order1, order2, ...])`.
   - Tuyệt đối **KHÔNG** dùng vòng lặp tuần tự (`for...of` await) gây trễ lệnh.

## B. TỐI ƯU KẾT NỐI (CONNECTION POOLING)
- **Vấn đề:** Mở connection mới cho mỗi lệnh tốn thời gian handshake (TCP/TLS).
- **Giải pháp:** Sử dụng **HTTP Keep-Alive**.
- **Implementation (Worker Adapter):**
  - Cấu hình `https.Agent({ keepAlive: true })` trong `exchangeAdapter.js`.
  - Giữ kết nối nóng tới Binance để request đi ngay lập tức.

## C. CƠ CHẾ "JITTER" (CHỐNG BAN IP)
- **Vấn đề:** Gửi đồng loạt 10-20 lệnh tại đúng mili-giây thứ 0 (`t=0ms`) dễ bị tường lửa Binance nhận diện là Bot/DDOS -> **Ban IP**.
- **Giải pháp:** Thêm độ trễ ngẫu nhiên (Random Delay) trước mỗi request.
- **Implementation (Order Executor):**
  ```javascript
  // Trước khi gọi adapter.placeOrder
  const jitter = Math.floor(Math.random() * 50); // 0ms - 50ms
  await new Promise(r => setTimeout(r, jitter));
  ```

---------------------------------------------------------------------------------------

# THIẾT KẾ CHI TIẾT – TAB MODEL (QUẢN LÝ CHIẾN LƯỢC)

## 1. MỤC TIÊU
Tab Model dùng để:
- Quản lý thư viện các chiến lược giao dịch (Strategy Library).
- Upload file code/config thuật toán từ máy tính.
- Thiết lập tham số vốn và risk mặc định cho từng Model.

**KHÔNG dùng để:** Kích hoạt chạy model (Việc kích hoạt thực hiện ở Tab Auto Bet).

## 2. CẤU TRÚC GIAO DIỆN (TREE)
Tab Model
├─ **Sub-tab 1: Danh sách Model** (View Mode - Default)
│  ├─ Grid/List hiển thị các Model đã lưu.
│  ├─ Thông tin Card: ID, Name, Tên file, Ngày tạo.
│  └─ Actions: Xóa.
│
└─ **Sub-tab 2: Thêm Model** (Create Mode)
   ├─ Form nhập liệu (Full page layout).
   ├─ 1. Thông tin cơ bản: ID, Name.
   ├─ 2. Core Logic: **File Upload** (Input File từ máy tính) - *Bắt buộc*.
   ├─ 3. Cấu hình Risk (Mặc định):
   │  ├─ Leverage Cap (Default: **150**).
   │  └─ Position Size (Default: **100** USDT).
   ├─ 4. Cấu hình Bảo vệ (TP/SL):
   │  ├─ TP Mode & Value.
   │  └─ SL Mode & Value.
   └─ Action: Button "Lưu Model".

## 3. UI SPECS & LOGIC (LOCKED)

### 3.1 Cấu trúc Tabs
- Sử dụng Navigation Tabs để chuyển đổi giữa "Danh sách" và "Thêm mới".
- Không dùng Modal popup cho việc thêm mới.

### 3.2 Sub-tab "Danh sách Model"
- Hiển thị danh sách model lấy từ API.
- Có nút Refresh để tải lại.
- Action "Xóa": Hiển thị confirm dialog trước khi gọi API xóa.

### 3.3 Sub-tab "Thêm Model"
- **File Upload:**
  - Input type=`file`.
  - Chỉ chấp nhận đuôi file `.js`, `.json`, `.py` (tùy backend).
  - Hiển thị tên file sau khi chọn.
- **Giá trị Mặc định (Default Values):**
  - Leverage: Tự động điền **150** (tối đa).
  - Position Size: Tự động điền **100**.
  - TP/SL: Tự động điền ROI 100 / -100.
- **Trường bị loại bỏ:**
  - Timeframe (Đã xóa).
  - Enabled Checkbox (Đã xóa).
- **UX Flow:**
  - Sau khi bấm Lưu thành công -> Hệ thống tự động chuyển Active Tab về "Danh sách Model" và reload lại dữ liệu.

## 4. API CONTRACT (MULTIPART FORM)

**Endpoint:** `POST /api/models`
**Header:** `Content-Type: multipart/form-data`

**Form Data Fields:**
| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `modelId` | String | - | ID định danh |
| `name` | String | - | Tên hiển thị |
| `file` | Binary | - | File chiến lược (Bắt buộc) |
| `leverage` | Int | **150** | Đòn bẩy mặc định |
| `amount` | Float | **100** | Vốn đi lệnh (USDT) |
| `tp` | JSON | - | `{ mode: 'ROI', value: 100 }` |
| `sl` | JSON | - | `{ mode: 'ROI', value: -100 }` |

## 5. QA CHECKLIST
- [ ] Tab Model chia làm 2 sub-tab rõ ràng.
- [ ] Tab "Thêm Model" có nút chọn file từ máy tính.
- [ ] Leverage tự động điền 150, Size tự động điền 100.
- [ ] Không còn trường Timeframe và Enabled.
- [ ] Lưu thành công thì tự động chuyển về danh sách.


--------------------------------------------------------------------------------

# THIẾT KẾ CHI TIẾT – TAB AUTO BET (TỰ ĐỘNG GIAO DỊCH)

## 1. MỤC TIÊU
Tab Auto Bet dùng để:
- Kích hoạt/Vô hiệu hóa toàn bộ hệ thống bot (Master Switch).
- Cấu hình Account/Model/Risk.
- **Dry Run (Chạy Giả Lập):** Kiểm tra logic bot với dữ liệu thị trường thực tế nhưng **KHÔNG** đặt lệnh thật.

## 2. CẤU TRÚC GIAO DIỆN (SPLIT LAYOUT)
Giao diện chia làm 2 cột:

### Cột Trái: Cấu hình (Configuration)
├─ 1. Global Switch (Auto Bet Enabled).
├─ 2. Multi-Select Settings:
│  ├─ **Accounts** (Chọn nhiều, hiển thị Tags).
│  └─ **Models** (Chọn nhiều, hiển thị Tags).
└─ 3. Risk Settings:
   ├─ Max Trades/Day (Default: 10).
   ├─ Cooldown (Default: 5 min).
   └─ Max Positions (Default: 3).

### Cột Phải: Hành động & Logs (Actions & Logs)
├─ 1. Action Buttons (Nằm góc phải):
│  ├─ Button **"Save Config"**.
│  └─ Button **"Dry Run"** (Nút kiểm tra).
│
└─ 2. **Simulation Console (Log Giả Lập)**
   ├─ Một khung hiển thị text (như màn hình Terminal).
   └─ Dùng để xuất log chi tiết khi chạy Dry Run.

## 3. LOGIC NGHIỆP VỤ (LOCKED)

### 3.1 Logic Dry Run (Simulation)
Dry Run là chế độ "Test Fire" an toàn:
1.  **Real Data:** Worker vẫn kết nối sàn để lấy dữ liệu thật (Giá, Balance, Open Orders).
2.  **Real Logic:** Worker vẫn chạy qua Model để lấy tín hiệu và check bộ lọc Risk (Max trade, cooldown...).
3.  **Mock Execution:** Đến bước cuối cùng (Đặt lệnh), thay vì gọi API `createOrder`, hệ thống sẽ **CHẶN LẠI** và chỉ ghi Log: *"Simulation: Order would be placed..."*.
4.  **Kết quả:** Trả về UI danh sách các bước đã kiểm tra để người dùng biết bot có hoạt động đúng logic không.

### 3.2 Logic Multi-Select & Risk
- **Multi-Select:** Accounts và Models sử dụng UI dạng Chips/Tags, cho phép chọn nhiều items.
  > **Quy tắc M x N (Many-to-Many):**
  > Nếu người dùng chọn **M** Tài khoản và **N** Model.
  > Hệ thống sẽ tạo ra **M x N** luồng xử lý song song.
  > *Ví dụ: Chọn 2 Acc (A, B) và 2 Model (Trend, RSI) -> Hệ thống chạy 4 luồng: (A-Trend), (A-RSI), (B-Trend), (B-RSI).*
- **Risk Settings:** Các giá trị (10 lệnh/ngày, 5 phút cooldown, 3 vị thế) là điều kiện bắt buộc (Hard constraints). Bot sẽ check các điều kiện này cả trong lúc chạy thật (Real) và chạy thử (Dry Run).

## 4. API CONTRACT
- **Config:** `POST /api/autobet/config` (Lưu cấu hình).

- **Dry Run:** `POST /api/autobet/dry-run`
  - **Logic:** Server chạy thử logic, không đặt lệnh thật.
  - **Response Payload (Array of Logs):**
    ```json
    {
      "success": true,
      "logs": [
        { "ts": 1700000001, "level": "INFO", "msg": "Starting Dry Run for 2 Accounts..." },
        { "ts": 1700000002, "level": "CHECK", "msg": "[Acc_1] Balance: 1050 USDT (OK)" },
        { "ts": 1700000003, "level": "RISK", "msg": "[Acc_1] Cooldown active (4 mins left). SKIP.", "color": "yellow" },
        { "ts": 1700000003, "level": "SUCCESS", "msg": "[Acc_2] Signal BUY generated. Would place order.", "color": "green" }
      ]
    }
    ```
  - **Quy tắc UI Console:**
    - `level="INFO/CHECK"`: Màu trắng/xám.
    - `level="RISK/WARN"`: Màu vàng.
    - `level="ERROR"`: Màu đỏ.
    - `level="SUCCESS"`: Màu xanh lá.

## 5. QA CHECKLIST
- [ ] Bấm Dry Run -> Log hiển thị thông tin giá/balance thật.
- [ ] Bấm Dry Run -> Tuyệt đối KHÔNG có lệnh thật nào được tạo trên sàn.
- [ ] Layout hiển thị rõ ràng: Config bên trái, Log bên phải.
- [ ] Multi-select hiển thị đúng dạng Tags.



