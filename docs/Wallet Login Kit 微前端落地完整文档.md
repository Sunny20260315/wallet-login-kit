# Wallet Login Kit 微前端落地完整文档
## 版本说明
- 架构：**登录套件（子应用 + 后端）Monorepo 单仓库 + 业务主应用 独立仓库**
- 微前端框架：qiankun
- 技术栈：Next.js + Privy + Wagmi + RainbowKit + NestJS + Neon PostgreSQL + Redis
- 核心能力：多钱包登录、多社交登录、用户中心、钱包绑定、会话管理、后台用户管理
- 跨域方案：**全链路 CORS 域名白名单**（禁用通配符`*`，支持 Cookie 凭证，企业级安全规范）

---

# 目录
1. 整体架构与仓库划分
2. 环境前置准备
3. 仓库一：登录套件 Monorepo（login-kit）搭建
   3.1 根目录初始化（pnpm workspaces）
   3.2 后端服务（NestJS）开发配置
   3.3 登录子应用（Next.js + qiankun 子应用）开发配置
4. 仓库二：业务主应用（独立仓库 + qiankun 主应用）搭建
5. 微前端通信 & 登录态同步
6. 全链路跨域白名单配置（核心）
7. 本地联调测试流程
8. 线上部署方案（Vercel + Neon）
9. 企业级安全规范 & 优化方案
10. 常见问题排查

---

# 一、整体架构与仓库划分
## 1.1 架构拓扑
### 仓库拆分（最终生产架构）
> 核心设计：**登录底座内聚、业务应用解耦**，适配多业务线复用
```
# 仓库1：登录套件 Monorepo（统一维护：登录子应用 + 后端服务）【基础团队维护】
login-kit/ (Git 仓库A)
├─ apps/login-sub-app   # qiankun 登录子应用（Next.js）
└─ apps/login-backend   # 登录后端接口（NestJS + Neon + Redis）

# 仓库2：业务主应用（独立仓库，多业务线可新建多个独立主应用）【业务团队维护】
business-main-app/ (Git 仓库B)
└─ qiankun 主应用（React + Vite），通过线上/本地 URL 加载登录子应用
```

### 运行链路
```
业务主应用(独立仓库) → [qiankun 加载] → 登录子应用(Monorepo)
                          ↓ HTTP 请求
                    后端服务(Monorepo)
                          ↓ 数据存储
                Neon PostgreSQL + Redis
```

## 1.2 技术栈明细
### 公共依赖
- 运行环境：Node.js 20+
- 包管理：pnpm
- 微前端：qiankun

### 登录套件 Monorepo
1. **后端 apps/login-backend**
   - 框架：NestJS
   - ORM：Prisma
   - 数据库：Neon PostgreSQL
   - 缓存/会话：Redis（Vercel KV / Upstash）
   - 认证：SIWE 签名登录、JWT、OAuth2.0
   - 安全：Helmet、CORS 白名单、防重放、CSRF 防护

2. **登录子应用 apps/login-sub-app**
   - 框架：Next.js 14+ (App Router)
   - Web3 登录：Privy + Wagmi + RainbowKit
   - 支持钱包：MetaMask / WalletConnect / OKX Wallet / Coinbase Wallet
   - 支持社交：Google / Telegram / X
   - 状态管理：Zustand
   - 网络：Axios

### 业务主应用（独立仓库）
- 框架：React + Vite + TypeScript
- 能力：qiankun 主应用注册、全局事件监听、路由管理

## 1.3 端口规划（本地开发）
| 应用 | 本地地址 | 用途 |
| ---- | ---- | ---- |
| 后端服务 | http://localhost:3001 | 接口服务 |
| 登录子应用 | http://localhost:3000 | qiankun 子应用 |
| 业务主应用 | http://localhost:5173 | qiankun 主应用 |

---

# 二、环境前置准备
1. 本地工具：Node.js 20+、pnpm、Git
2. 云服务账号
   - Vercel：部署所有前端、后端服务
   - Neon：托管 PostgreSQL 数据库
   - Redis：Vercel KV / Upstash Redis（会话存储）
3. 第三方开发者账号
   - Privy：申请 AppID
   - Google Cloud、Telegram Bot、X Developer：配置 OAuth 授权
4. 域名规划（生产环境）
   - 主应用：`https://app.xxx.com`
   - 登录子应用：`https://login.xxx.com`
   - 后端接口：`https://api.xxx.com`

---

# 三、仓库一：登录套件 Monorepo（login-kit）搭建
## 3.1 根目录初始化
### 3.1.1 创建仓库并初始化
```bash
# 1. 创建根文件夹
mkdir login-kit && cd login-kit

# 2. 初始化 Git
git init

# 3. 初始化 package.json
pnpm init -y
```

### 3.1.2 配置 pnpm 工作区 `pnpm-workspace.yaml`
```yaml
packages:
  - "apps/*"
```

### 3.1.3 根目录 `package.json`（统一脚本）
```json
{
  "name": "login-kit-root",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev:backend": "pnpm -F login-backend start:dev",
    "dev:subapp": "pnpm -F login-subapp dev",
    "dev:all": "concurrently \"pnpm dev:backend\" \"pnpm dev:subapp\"",
    "build": "pnpm -r build",
    "lint": "pnpm -r lint"
  },
  "devDependencies": {
    "concurrently": "^9.0.1"
  }
}
```

### 3.1.4 全局 `.gitignore`
```
# 依赖
node_modules
.pnpm-store

# 环境变量（禁止提交密钥）
.env
.env.local
.env.development
.env.production

# 构建产物
.next
dist
build
out

# 日志、缓存
logs
*.log

# 系统文件
.DS_Store
```

### 3.1.5 创建应用目录
```bash
mkdir -p apps/login-backend apps/login-sub-app
```

## 3.2 模块1：后端服务 apps/login-backend
### 3.2.1 初始化 NestJS 项目
```bash
cd apps/login-backend
nest new . --strict

# 安装核心依赖
pnpm add prisma @prisma/client pg pg-hstore ioredis jsonwebtoken
pnpm add siwe axios cors helmet
pnpm add -D dotenv
```

### 3.2.2 环境变量 `.env`
```env
# Neon 数据库连接串
DATABASE_URL="postgresql://xxx:xxx@ep-xxx-pooler.us-east-2.aws.neon.tech/neondb?sslmode=verify-full"
# Redis 连接
REDIS_URL="redis://xxx:xxx@xxx.upstash.io:6379"
# JWT 配置
JWT_SECRET="your_strong_jwt_secret_key_2026"
JWT_EXPIRES_IN="7d"
# CORS 跨域白名单（本地+生产域名，按需扩展）
CORS_WHITELIST="http://localhost:5173,http://localhost:3000,https://app.xxx.com,https://login.xxx.com"
```

### 3.2.3 Prisma 数据模型 `prisma/schema.prisma`
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// 用户主表
model User {
  id        String    @id @default(cuid())
  nickname  String?
  avatar    String?
  status    Int       @default(1) // 1=正常 0=禁用
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt

  wallets UserWallet[]
  socials UserSocial[]
}

// 用户-钱包绑定表
model UserWallet {
  id             String   @id @default(cuid())
  userId         String
  walletAddress  String   @unique
  walletType     String   // metamask / okx / coinbase / walletconnect
  isDefault      Boolean  @default(false)
  createdAt      DateTime @default(now())

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
}

// 用户-社交账号绑定表
model UserSocial {
  id          String   @id @default(cuid())
  userId      String
  socialType  String   // google / telegram / x
  socialUid   String   @unique
  createdAt   DateTime @default(now())

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
}

// 会话兜底表（Redis 为主，数据表兜底）
model UserSession {
  id        String   @id @default(cuid())
  userId    String
  sessionId String   @unique
  expiresAt DateTime
  createdAt DateTime @default(now())
}
```

### 3.2.4 执行数据库迁移
```bash
npx prisma migrate dev --name init
npx prisma generate
```

### 3.2.5 全局入口 `src/main.ts`（**CORS 白名单核心配置**）
使用域名白名单，开启凭证支持（必备，用于传递 Cookie 会话）
```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import * as helmet from 'helmet';
import { ConfigService } from '@nestjs/config';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  const config = app.get(ConfigService);
  
  // 解析白名单域名数组
  const whiteList = config.get<string>('CORS_WHITELIST')?.split(',') || [];

  // CORS 白名单配置
  app.enableCors({
    origin: (origin, callback) => {
      // 本地开发空 origin 放行，线上严格匹配白名单
      if (!origin || whiteList.includes(origin)) {
        callback(null, true);
      } else {
        callback(new Error('Not allowed by CORS'));
      }
    },
    credentials: true, // 允许传递 Cookie、认证头
    methods: 'GET,HEAD,PUT,PATCH,POST,DELETE,OPTIONS',
    allowedHeaders: 'Content-Type,Authorization'
  });

  // 安全中间件
  app.use(helmet());

  await app.listen(3001);
  console.log('Backend running on http://localhost:3001');
}
bootstrap();
```

### 3.2.6 模块划分 & 核心接口
#### 目录结构
```
src/
├── main.ts
├── app.module.ts
├── common/          # 全局拦截器、异常过滤器、权限守卫
├── config/          # 环境配置模块
├── database/        # Prisma、Redis 连接封装
├── modules/
│   ├── auth/        # 认证模块：SIWE验签、OAuth回调、JWT、会话
│   ├── user/        # 用户资料、钱包绑定、社交账号绑定
│   └── admin/       # 后台用户管理接口
└── utils/           # 加密、签名、工具函数
```

#### 核心接口清单
| 接口 | 请求方式 | 功能 |
| ---- | ---- | ---- |
| `/auth/wallet-siwe` | POST | 钱包SIWE签名登录、验签、创建会话 |
| `/auth/social/callback/:type` | GET | 社交登录授权回调 |
| `/auth/session` | GET | 校验当前登录态 |
| `/auth/logout` | POST | 登出、销毁会话 |
| `/user/profile` | GET/PUT | 获取/编辑用户资料 |
| `/user/wallet/bind` | POST | 绑定新钱包 |
| `/user/wallet/unbind` | DELETE | 解绑钱包 |

### 3.2.7 后端启动
```bash
# 根目录 login-kit 执行
pnpm dev:backend
```

## 3.3 模块2：登录子应用 apps/login-sub-app（qiankun 子应用）
### 3.3.1 初始化 Next.js 项目
```bash
cd apps/login-sub-app
npx create-next-app@latest . --typescript

# 安装依赖
pnpm add @privy-io/react-auth wagmi @rainbowkit/react @rainbowkit/wallets
pnpm add viem axios zustand qiankun
pnpm add -D @types/qiankun
```

### 3.3.2 `next.config.js`（**静态资源跨域白名单 + 微前端打包**）
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  // qiankun 子应用打包配置
  webpack: (config) => {
    config.output.library = 'loginSubApp';
    config.output.libraryTarget = 'umd';
    config.output.chunkLoadingGlobal = 'loginSubAppWebpack';
    return config;
  },
  // 静态资源跨域白名单（只放行主应用域名）
  async headers() {
    const whiteList = [
      'http://localhost:5173',
      'https://app.xxx.com'
    ];
    return whiteList.map(origin => ({
      source: '/:path*',
      headers: [
        { key: 'Access-Control-Allow-Origin', value: origin },
        { key: 'Access-Control-Allow-Methods', value: 'GET,OPTIONS' },
        { key: 'Access-Control-Allow-Credentials', value: 'true' }
      ]
    }));
  }
};

module.exports = nextConfig;
```

### 3.3.3 qiankun 生命周期 `src/mf.ts`
兼容「独立运行」和「子应用挂载」双模式
```typescript
import { createRoot } from 'react-dom/client';
import App from './app/page';

let root: ReturnType<typeof createRoot> | null = null;
// 判断是否在 qiankun 环境中运行
const isQiankunEnv = (window as any).__POWERED_BY_QIANKUN__;

// 渲染函数
function render(container?: HTMLElement) {
  const dom = container || document.getElementById('root')!;
  if (!root) root = createRoot(dom);
  root.render(<App />);
}

// qiankun 生命周期钩子
export async function bootstrap() {
  console.log('[登录子应用] 初始化完成');
}

export async function mount(props: Record<string, unknown>) {
  console.log('[登录子应用] 挂载成功', props);
  render(props.container);
}

export async function unmount() {
  root?.unmount();
  root = null;
  console.log('[登录子应用] 卸载完成');
}

// 本地独立启动
if (!isQiankunEnv) {
  render();
}
```

### 3.3.4 环境变量 `.env.local`
```env
# 后端接口地址
NEXT_PUBLIC_API_URL=http://localhost:3001
# Privy 配置
NEXT_PUBLIC_PRIVY_APP_ID=你的Privy_AppID
```

### 3.3.5 全局状态 `src/store/auth-store.ts`
管理登录态、用户信息，用于微应用通信
```typescript
import { create } from 'zustand';

interface AuthState {
  isLogin: boolean;
  userInfo: Record<string, any> | null;
  setAuth: (login: boolean, user?: Record<string, any>) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  isLogin: false,
  userInfo: null,
  setAuth: (isLogin, userInfo) => set({ isLogin, userInfo }),
  logout: () => set({ isLogin: false, userInfo: null }),
}));
```

### 3.3.6 目录结构
```
src/
├── mf.ts                   # qiankun 生命周期
├── app/
│   ├── layout.tsx          # 全局包裹 Privy + Wagmi
│   ├── page.tsx            # 登录主页
│   └── profile/            # 个人中心、钱包绑定页
├── components/
│   ├── WalletLogin.tsx     # 钱包登录组件
│   ├── SocialLogin.tsx     # 社交登录组件
│   └── WalletBind.tsx      # 钱包绑定组件
├── lib/
│   ├── api.ts              # Axios 请求封装
│   └── login-config.ts     # Privy + Wagmi 全局配置
├── store/
│   └── auth-store.ts       # 登录状态管理
└── types/                  # 全局 TS 类型
```

### 3.3.7 登录子应用启动
```bash
# 根目录 login-kit 执行
pnpm dev:subapp
```

---

# 四、仓库二：业务主应用（独立仓库 qiankun 主应用）
## 4.1 初始化项目
```bash
# 新建独立文件夹
mkdir business-main-app && cd business-main-app

# 创建 Vite + React + TS 项目
npm create vite@latest . -- --template react-ts

# 安装 qiankun
pnpm add qiankun
```

## 4.2 主应用入口 `src/main.tsx`（注册微应用）
通过 **URL 地址** 加载远程登录子应用，区分开发/生产环境
```typescript
import React from 'react';
import ReactDOM from 'react-dom/client';
import { registerMicroApps, start } from 'qiankun';
import App from './App';
import './index.css';

const root = ReactDOM.createRoot(document.getElementById('root')!);

// 区分环境：开发=本地地址，生产=线上域名
const IS_DEV = import.meta.env.DEV;
const SUB_APP_ENTRY = IS_DEV 
  ? 'http://localhost:3000' 
  : 'https://login.xxx.com';

// 注册登录子应用
registerMicroApps([
  {
    name: 'login-sub-app', // 微应用唯一标识
    entry: SUB_APP_ENTRY,  // 子应用访问地址
    container: '#login-container', // 挂载DOM节点
    activeRule: '/login',  // 路由匹配规则
    props: {
      env: IS_DEV ? 'development' : 'production'
    }
  }
]);

// 启动 qiankun：开启严格样式隔离，防止样式污染
start({
  sandbox: {
    strictStyleIsolation: true
  }
});

root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## 4.3 主应用页面 `src/App.tsx`
提供导航与子应用挂载容器，监听全局登录事件
```tsx
import { useEffect } from 'react';

function App() {
  // 监听子应用触发的登录/登出事件
  useEffect(() => {
    const eventBus = (window as any).__QIANKUN_GLOBAL_EVENT__;

    // 监听登录成功
    const handleLogin = (user: any) => {
      console.log('子应用登录成功，用户信息：', user);
      // 此处更新主应用全局登录态、路由跳转等逻辑
    };

    // 监听登出
    const handleLogout = () => {
      console.log('用户已登出');
    };

    eventBus.on('login-success', handleLogin);
    eventBus.on('logout', handleLogout);

    return () => {
      eventBus.off('login-success', handleLogin);
      eventBus.off('logout', handleLogout);
    };
  }, []);

  return (
    <div style={{ padding: '20px' }}>
      <h2>业务主应用</h2>
      <a href="/login" style={{ fontSize: '16px' }}>前往登录</a>
      {/* 子应用挂载容器 */}
      <div id="login-container" style={{ marginTop: '30px' }}></div>
    </div>
  );
}

export default App;
```

## 4.4 主应用启动
```bash
pnpm dev
# 访问地址：http://localhost:5173
```

---

# 五、微前端通信 & 登录态同步
## 5.1 双向通信方案（qiankun 原生事件总线）
### 5.1.1 主应用 → 子应用
注册微应用时通过 `props` 传递全局环境、配置，子应用在 `mount` 生命周期接收。

### 5.1.2 子应用 → 主应用
1. **登录成功**（子应用内）
```typescript
// 登录验签通过后
const eventBus = (window as any).__QIANKUN_GLOBAL_EVENT__;
eventBus.emit('login-success', userInfo);
```
2. **用户登出**（子应用内）
```typescript
const eventBus = (window as any).__QIANKUN_GLOBAL_EVENT__;
eventBus.emit('logout');
```

## 5.2 会话同步规则
1. 登录成功：后端返回 **HttpOnly Cookie**，全域名共享会话；
2. 页面刷新：主应用、子应用分别调用 `/auth/session` 接口校验登录态；
3. 登出流程：子应用调用后端登出接口 → 销毁 Redis 会话 + 清空 Cookie → 触发全局登出事件 → 主应用同步状态。

---

# 六、全链路跨域白名单汇总（核心）
> 全程禁用通配符 `*`，企业级安全规范，支持 Cookie 凭证

## 6.1 后端 NestJS 白名单
- 配置位置：`src/main.ts`
- 白名单域名：主应用 + 登录子应用（本地 + 线上）
- 核心配置：`credentials: true`

## 6.2 登录子应用 Next.js 静态资源白名单
- 配置位置：`next.config.js` -> `headers`
- 白名单域名：仅放行**业务主应用**
- 核心配置：`Access-Control-Allow-Credentials: true`

## 6.3 生产环境域名清单示例
```
# 白名单全集
http://localhost:5173    # 本地主应用
http://localhost:3000    # 本地子应用
https://app.xxx.com      # 线上主应用
https://login.xxx.com    # 线上登录子应用
```

---

# 七、本地联调测试流程
## 7.1 启动顺序
1. 进入 `login-kit` 根目录，执行：`pnpm dev:all`（启动后端 + 登录子应用）
2. 进入 `business-main-app` 目录，执行：`pnpm dev`（启动业务主应用）

## 7.2 完整测试流程
1. 访问主应用 `http://localhost:5173`，点击「前往登录」；
2. qiankun 自动挂载登录子应用，展示登录页面；
3. 选择钱包/社交账号，完成授权与 SIWE 签名；
4. 后端验签通过，创建会话并返回用户信息；
5. 子应用更新登录态，触发 `login-success` 事件，主应用同步状态；
6. 进入个人中心，测试**钱包绑定、资料修改**；
7. 执行登出操作，校验两端登录态同步清空。

## 7.3 本地常见跨域排查
1. 接口跨域：检查后端 `CORS_WHITELIST` 是否包含当前前端域名；
2. 子应用资源跨域：检查 Next.js `headers` 白名单；
3. Cookie 无法携带：确认两端均开启 `credentials: true`。

---

# 八、线上部署方案（Vercel + Neon）
## 8.1 部署分工
### 仓库1：login-kit（Monorepo）
在 Vercel 创建 **2 个独立项目**，绑定同一个 Git 仓库：
| 应用 | Vercel 项目名 | Root Directory | 环境变量 |
| ---- | ------------ | ------------- | ---- |
| 后端服务 | login-backend | `apps/login-backend` | 数据库、Redis、JWT、CORS白名单 |
| 登录子应用 | login-sub-app | `apps/login-sub-app` | 后端线上地址、Privy AppID |

### 仓库2：business-main-app（独立仓库）
单独创建 Vercel 项目，绑定自身 Git 仓库，配置子应用线上 `entry` 地址。

## 8.2 部署关键配置
1. 所有环境变量**仅在 Vercel 后台配置**，禁止提交到 Git；
2. Neon 连接串固定 `sslmode=verify-full`；
3. 全链路 CORS 白名单替换为线上正式域名；
4. qiankun 子应用 `entry` 改为线上域名。

## 8.3 CI/CD 规范
- 分支规范：`dev` 测试环境、`main` 生产环境；
- 生产分支开启保护，禁止直接推送代码；
- 代码推送自动触发 Vercel 构建部署。

---

# 九、企业级安全 & 优化规范
## 9.1 安全加固
1. SIWE 签名增加 `nonce` + 过期时间，后端校验防重放攻击；
2. 社交登录增加 `state` 参数，防御 CSRF；
3. JWT 设置短有效期，搭配 Redis 会话黑名单，支持强制踢下线；
4. 后台管理接口增加管理员权限守卫；
5. 钱包地址、社交 UID 等敏感数据数据库脱敏存储。

## 9.2 体验优化
1. 登录组件支持弹窗模式，减少页面跳转；
2. 全局加载状态、网络异常、授权失败兜底提示；
3. 主应用增加路由守卫，未登录自动跳转登录页。

## 9.3 运维规范
1. Vercel 开启日志监控与报错告警；
2. Neon 监控数据库连接数、慢查询；
3. Redis 监控会话数量，预判并发压力。

---

# 十、总结
1. **仓库架构**：登录套件（子应用+后端）使用 Monorepo 保证内聚与开发效率，业务主应用独立仓库实现解耦复用，是企业多业务线标准架构；
2. **跨域方案**：全链路使用 **CORS 域名白名单**，禁用通配符，兼顾安全与 Cookie 会话能力；
3. **微前端核心**：qiankun 仅通过 URL 加载子应用，与仓库无关，跨仓库、跨域名均可正常运行；
4. **分层原则**：前端只做交互与唤起，签名、验签、数据、权限全部收敛到后端，符合 Web3 安全规范；
5. **扩展能力**：该架构支持无限新增业务主应用，一套登录底座全公司复用，迭代、运维成本极低。