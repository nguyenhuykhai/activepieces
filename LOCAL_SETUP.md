# Local Development Setup

Hướng dẫn setup Activepieces chạy local trên **Fedora / WSL2 (Fedora)**.

---

## Yêu cầu hệ thống

| Tool | Phiên bản yêu cầu | Ghi chú |
|------|-------------------|---------|
| Node.js | v22.x (LTS) | **Không dùng v24** — sqlite3 chưa có pre-built binary |
| Bun | >= 1.3.x | Package manager chính |
| Build tools | `make`, `gcc`, `g++` | Cần để compile native addons |

---

## Bước 1 — Cài build tools (Fedora)

sqlite3, jemalloc và một số native addon cần compile từ source. Thiếu `make`/`gcc` sẽ crash khi khởi động API.

```bash
sudo dnf install -y make gcc gcc-c++
# Hoặc cài toàn bộ group
sudo dnf groupinstall -y "Development Tools"
```

---

## Bước 2 — Cài đúng Node.js version

```bash
nvm install 22
nvm use 22
node --version  # phải là v22.x
```

---

## Bước 3 — Cho phép sqlite3 chạy install script

Bun mặc định bỏ qua `postinstall` scripts vì lý do bảo mật. sqlite3 cần script này để download native binary.

File `package.json` (root) đã được thêm:
```json
"trustedDependencies": [
  "sqlite3"
]
```

Sau đó chạy:
```bash
bun install
```

Nếu binary vẫn chưa có, chạy thủ công:
```bash
cd node_modules/.bun/sqlite3@5.1.7/node_modules/sqlite3
npx prebuild-install -r napi
```

---

## Bước 4 — Cấu hình `.env.dev`

Copy từ `.env.example` nếu chưa có, sau đó điền các giá trị sau:

### Bắt buộc

```env
# Encryption key — 32 ký tự hex (16 bytes)
# Generate: node -e "console.log(require('crypto').randomBytes(16).toString('hex'))"
AP_ENCRYPTION_KEY=<32-char-hex>

# JWT secret
AP_JWT_SECRET=<random-string>
```

> **Quan trọng:** Sau khi đã tạo connections, không được thay đổi `AP_ENCRYPTION_KEY` —
> mọi credentials đã encrypt sẽ không decrypt được nữa.

### Cho webhook triggers (Google Sheets, Google Drive, v.v.)

Google API yêu cầu webhook callback phải là **HTTPS public URL**. Cần tunnel local server ra internet.

```env
# Đặt thành ngrok URL (xem Bước 5)
AP_FRONTEND_URL=https://<your-ngrok-subdomain>.ngrok-free.app
```

---

## Bước 5 — Setup ngrok (cho webhook triggers)

Chỉ cần khi dùng trigger yêu cầu Google push notification (Google Sheets, Drive, v.v.).

### Cài ngrok

```bash
curl -Lo /tmp/ngrok.zip https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-amd64.zip
cd /tmp && unzip ngrok.zip
sudo mv ngrok /usr/local/bin/ngrok
sudo chmod +x /usr/local/bin/ngrok
```

### Cấu hình authtoken

1. Tạo account tại [ngrok.com](https://ngrok.com)
2. Lấy authtoken tại [dashboard.ngrok.com/get-started/your-authtoken](https://dashboard.ngrok.com/get-started/your-authtoken)
3. Chạy:
```bash
ngrok config add-authtoken <YOUR_NGROK_TOKEN>
```

### Chạy tunnel (port 4200 — Vite frontend)

```bash
ngrok http 4200
```

> Tunnel phải là **port 4200** (không phải 3000) vì:
> - Webhook: `ngrok_url/api/...` → Vite proxy → port 3000 ✓
> - OAuth redirect: `ngrok_url/redirect` → React app ✓

Lấy HTTPS URL từ output (ví dụ: `https://abc123.ngrok-free.app`) và set vào `AP_FRONTEND_URL`.

---

## Bước 6 — Khởi động

```bash
bun run start
```

Chờ đến khi thấy:
```
INFO: Server listening at http://[::]:3000
```

Truy cập tại `http://localhost:4200`.

Dev account mặc định:
- Email: `dev@ap.com`
- Password: xem trong `.env.dev` (biến `AP_DEV_USER_PASSWORD` hoặc tương tự)

---

## Troubleshooting

| Lỗi | Nguyên nhân | Fix |
|-----|-------------|-----|
| `Could not locate bindings file` (sqlite3) | Binary chưa được download | Xem Bước 3 |
| `make: command not found` (jemalloc) | Build tools chưa cài | Xem Bước 1 |
| `AP_ENCRYPTION_KEY is missing or invalid` | Chưa set key | Xem Bước 4 |
| `WebHook callback must be HTTPS` | localhost không phải HTTPS | Xem Bước 5 |
| `ECONNREFUSED 127.0.0.1:3000` | API chưa khởi động xong | Đợi thêm 5-10 giây |
| Popup Google OAuth blank | Edge block popup | Dùng Chrome thay thế |
