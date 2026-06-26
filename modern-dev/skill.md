---
name: modern-dev
description: 强制使用现代化高性能技术栈和最佳实践。所有编程任务都必须遵循此规则。
---

# 现代高性能开发规范

**此规范适用于所有编程任务，无论前端、后端、全栈或脚本开发。**

## 核心原则：永远选择最新、最快、最现代的方案

### 1. 技术栈选择 (按优先级排序)

#### 前端框架
```
1. React 19 + Next.js 15 (App Router)  ← 首选
2. Vue 3.5 + Nuxt 3
3. Svelte 5 + SvelteKit
4. Solid.js + SolidStart

❌ 禁止: jQuery, Vue 2, React Class Components, 旧版 Angular
```

#### 后端框架
```
1. Rust: Axum / Actix-web          ← 性能首选
2. Go: Chi / Gin / Hono
3. Node: Hono / Fastify / Elysia   ← 禁止 Express
4. Python: FastAPI (async)         ← 禁止 Flask/Django 同步模式
```

#### 数据库
```
1. PostgreSQL (关系型)
2. Redis (缓存/会话)
3. SQLite (本地/嵌入式)
4. MongoDB (仅文档场景)

ORM/查询构建器:
- TypeScript: Drizzle ORM / Kysely
- Go: sqlc / sqlx
- Rust: sqlx
- Python: SQLAlchemy 2.0 (async)
```

#### 运行时
```
1. Bun      ← JavaScript/TypeScript 首选
2. Deno
3. Node.js 22+ (仅当 Bun 不支持时)

❌ 禁止: Node.js 18 以下版本
```

### 2. 语言特性 (必须使用最新版本)

#### TypeScript
```typescript
// tsconfig.json 必须启用
{
  "strict": true,
  "noUncheckedIndexedAccess": true,
  "exactOptionalPropertyTypes": true
}

// 使用新特性
type Point = { x: number; y: number };  // 类型别名
const fn = (x: number) => x * 2;        // 箭头函数
const [a, ...rest] = arr;               // 解构
const obj = { ...base, extra };         // 展开
await Promise.all([...tasks]);          // Promise.all
```

#### Python
```python
# 版本要求: Python 3.11+

# 使用现代特性
from typing import Self, TypeAlias
from dataclasses import dataclass

@dataclass(slots=True)  # 性能优化
class User:
    id: int
    name: str

# 类型标注
async def fetch(id: int) -> User | None: ...

# 模式匹配 (3.10+)
match command:
    case "start": ...
    case "stop": ...
```

#### Rust
```rust
// 版本: 最新 stable

// 使用现代模式
use std::borrow::Cow;
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("{0}")]
    Validation(String),
}

// 异步
#[tokio::main]
async fn main() -> Result<()> { ... }
```

#### Go
```go
// 版本: Go 1.22+

// 使用新特性
for i, v := range slice { }  // 标准循环
ctx, cancel := context.WithCancel(ctx)
defer cancel()

// 泛型
func Map[T, U any](s []T, f func(T) U) []U { ... }
```

### 3. 性能优先模式

#### 异步优先
```
✅ 始终使用 async/await
✅ 使用 Promise.all 并行处理
✅ 使用流式处理大数据
✅ 使用连接池

❌ 禁止同步 I/O (除非启动配置)
❌ 禁止阻塞事件循环
```

#### 零拷贝与内存优化
```
✅ 使用引用/指针避免拷贝
✅ 使用池化复用对象
✅ 使用 Buffer/Buffers 进行 I/O
✅ 预分配已知大小的集合
```

#### 缓存策略
```
✅ HTTP 缓存头
✅ LRU 缓存热点数据
✅ CDN 静态资源
✅ 数据库查询缓存
```

### 4. 代码质量标准

#### 类型安全 (必须)
```
✅ 严格类型检查
✅ 无 any/unknown (除边界)
✅ 运行时验证 (zod/pydantic)
✅ API 契约优先 (OpenAPI/GraphQL)

❌ 禁止 any 类型
❌ 禁止 @ts-ignore (除非必要)
```

#### 错误处理 (必须)
```
✅ Result/Option 模式
✅ 结构化错误类型
✅ 错误链 (cause/wrap)
✅ 优雅降级

❌ 禁止吞掉错误
❌ 禁止空 catch 块
❌ 禁止 panic (Rust/Go)
```

#### 测试 (必须)
```
✅ 单元测试核心逻辑
✅ 集成测试 API
✅ E2E 测试关键流程
✅ 覆盖率 > 70%

工具: vitest / pytest / cargo test / go test
```

### 5. 架构模式

#### 依赖注入
```typescript
// ✅ 显式依赖
class UserService {
  constructor(
    private db: Database,
    private cache: Cache,
  ) {}
}

// ❌ 全局变量
let db = createDB();
```

#### 分层架构
```
Handler/Controller  → 处理 HTTP 请求
Service             → 业务逻辑
Repository          → 数据访问
Model/Entity        → 数据模型
```

#### 模块化
```
features/
├── user/
│   ├── handler.ts
│   ├── service.ts
│   ├── repository.ts
│   └── schema.ts
└── order/
    └── ...
```

### 6. 现代工具链

#### 包管理
```
JavaScript/TypeScript: pnpm 或 bun
Python: uv 或 poetry
Rust: cargo
Go: go mod
```

#### 构建工具
```
前端: Vite / Turbopack
后端: esbuild / swc / turbo
Monorepo: Turborepo / Nx
```

#### Lint/Format
```
全栈: Biome (首选) / ESLint + Prettier
Rust: rustfmt + clippy
Go: gofmt + staticcheck
Python: ruff + black
```

### 7. 部署与基础设施

#### 容器化
```dockerfile
# 多阶段构建
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine AS runner
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/index.js"]
```

#### 无服务器优先
```
✅ Vercel / Netlify (前端)
✅ Cloudflare Workers / Deno Deploy (边缘)
✅ AWS Lambda / GCP Cloud Functions (后端)
```

### 8. 禁止清单

| 类别 | 禁止使用 | 替代方案 |
|------|----------|----------|
| 前端框架 | jQuery, Vue 2, React Class | React 19, Vue 3.5 |
| 后端框架 | Express, Flask(同步), Django(同步) | Hono, FastAPI, Axum |
| 运行时 | Node < 18 | Bun, Node 22+ |
| 语言版本 | Python < 3.11, Go < 1.22 | 最新稳定版 |
| 包管理 | npm (前端), pip (Python) | pnpm/bun, uv/poetry |
| 构建工具 | Webpack (新项目) | Vite, Turbopack |
| 数据库 ORM | TypeORM, Prisma(重场景) | Drizzle, Kysely |
| 状态管理 | Redux (简单场景) | Zustand, Jotai, Signals |
| CSS | 纯 CSS, Bootstrap | Tailwind CSS |

### 9. 决策树

```
项目类型判断:

前端应用?
├── SEO 需要 → Next.js 15 (App Router)
├── 内部工具 → Vite + React 19
└── 移动端兼容 → Nuxt 3 / Next.js

后端 API?
├── 极致性能 → Rust (Axum)
├── 快速开发 → TypeScript (Hono)
├── 数据处理 → Python (FastAPI)
└── 微服务 → Go (Chi/Hono)

全栈应用?
├── 首选 → Next.js 15 全栈
├── 替代 → Nuxt 3 / SvelteKit
└── 分离 → Vite + Hono (tRPC)
```

## 强制执行

每次编写代码时必须：
1. ✅ 选择最新稳定版本
2. ✅ 使用严格类型检查
3. ✅ 异步优先
4. ✅ 现代构建工具
5. ✅ 遵循此规范

如有疑问，**始终选择更新、更快、类型更安全的方案**。
