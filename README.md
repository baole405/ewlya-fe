# ewlya-fe — DarkStar Clan Frontend

Angular 21 frontend cho DarkStar Clan Discord Community.

## Tech Stack
- **Framework**: Angular 21
- **Styling**: Tailwind CSS 4 + DaisyUI 5
- **UI Library**: SpartanUI (Helm components)
- **Package Manager**: pnpm
- **Language**: TypeScript

## Prerequisites
- Node.js >= 18
- pnpm >= 9
- [ewlya-be](https://github.com/your-org/ewlya-be) đang chạy ở port 3000

## Setup

```bash
# 1. Clone repo
git clone <ewlya-fe-remote-url>
cd ewlya-fe

# 2. Cài dependencies
pnpm install

# 3. Tạo file .env (nếu cần)
cp .env.example .env

# 4. Chạy dev server
pnpm start
```

Ứng dụng sẽ chạy tại: **http://localhost:4200**

> ⚠️ **Quan trọng**: Bạn cần chạy `ewlya-be` trước (port 3000). FE sẽ proxy tất cả `/api/*` requests sang BE thông qua `proxy.conf.json`.

## Scripts

| Command | Description |
|---------|-------------|
| `pnpm start` | Dev server (port 4200) |
| `pnpm build` | Build production bundle |
| `pnpm build:prod` | Build với production config |
| `pnpm test` | Chạy unit tests |
| `pnpm lint` | Lint code |

## Project Structure

```
ewlya-fe/
├── src/              # Angular app source
│   ├── app/          # App components, routes
│   ├── assets/       # Static assets
│   └── styles.css    # Global styles
├── libs/             # Local Angular libraries
│   ├── data-access/  # HTTP services & API calls
│   ├── feature-admin/# Admin dashboard features
│   ├── feature-auth/ # Auth flow
│   ├── feature-hof/  # Hall of Fame
│   ├── feature-home/ # Landing page
│   ├── ui-custom/    # Custom UI components
│   ├── ui-spartan/   # SpartanUI (Helm) components
│   └── shared/models/# Shared TypeScript interfaces
├── angular.json      # Angular CLI config
├── tsconfig.json     # TypeScript config
└── proxy.conf.json   # Dev proxy → BE
```

## Integration

FE giao tiếp với BE qua HTTP REST API:
- **Dev**: Proxy `/api/*` → `http://localhost:3000` (cấu hình trong `proxy.conf.json`)
- **Prod**: Set `environment.prod.ts` với URL thực của BE
