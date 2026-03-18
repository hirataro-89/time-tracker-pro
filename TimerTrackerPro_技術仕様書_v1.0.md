**Time Tracker Pro**

技術仕様書

Technical Specification Document / v1.0 / 2026-03-12

|                |                                         |
|----------------|-----------------------------------------|
| **項目**       | **内容**                                |
| プロジェクト名 | Time Tracker Pro                        |
| 目的           | Next.js ポートフォリオ / 開発会社提出用 |
| バージョン     | v1.0                                    |
| 作成日         | 2026-03-12                              |
| 対象読者       | 開発者・レビュアー・採用担当            |
| フレームワーク | Next.js 14（App Router）/ TypeScript    |
| 開発手法       | AI 駆動 TDD（Claude Code）              |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>📋 目次</strong></p>
<p>01 ライブラリ選定・比較根拠 02 package.json 構成 03 データベーススキーマ 04 API 仕様（エンドポイント・入出力型） 05 認証・認可設計 06 画面ごとの UI 仕様</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 87%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>01</strong></td>
<td><p><strong>ライブラリ選定・比較根拠</strong></p>
<p>採用技術の最終決定と選定理由のドキュメント化</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>💡 ポートフォリオとしての意図</strong></p>
<p>ライブラリを「なんとなく採用」ではなく、比較検討の根拠を明示することで、技術選定能力をアピールします。</p></td>
</tr>
</tbody>
</table>

**1-1. フロントエンド**

**UIフレームワーク**

|                    |           |                |                |             |
|--------------------|-----------|----------------|----------------|-------------|
| **ライブラリ**     | **Stars** | **型安全**     | **学習コスト** | **採用**    |
| shadcn/ui          | 60k+      | ◎ Radix ベース | 低             | **✅ 採用** |
| Mantine            | 26k+      | ○              | 中             | △           |
| Chakra UI          | 37k+      | ○              | 低             | △           |
| 独自 Tailwind のみ | \-        | ◎              | 低             | △           |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>✅ shadcn/ui を採用する理由</strong></p>
<p>• コピペ型のため依存が最小限でバンドルサイズに影響しない • Radix UI（アクセシブルなヘッドレス UI）ベースで品質が高い • Tailwind CSS との相性が最高で、カスタマイズが容易 • 2024年以降のモダンな Next.js プロジェクトで事実上の標準になりつつある</p></td>
</tr>
</tbody>
</table>

**グラフ・データ可視化**

|                            |                 |                  |                    |             |
|----------------------------|-----------------|------------------|--------------------|-------------|
| **ライブラリ**             | **React親和性** | **カスタマイズ** | **バンドルサイズ** | **採用**    |
| Recharts                   | ◎ React専用     | ○                | 中（約200kb）      | **✅ 採用** |
| Chart.js + react-chartjs-2 | ○ ラッパー      | ○                | 大（約300kb）      | △           |
| Victory                    | ◎               | ◎                | 中                 | △           |
| D3.js                      | △ 命令型        | ◎◎               | 小（コア）         | △           |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>✅ Recharts を採用する理由</strong></p>
<p>• React コンポーネントとして書けるため Next.js との相性が良い • BarChart・LineChart・PieChart をすべてカバー • TypeScript の型定義が充実している • D3 に比べ学習コストが低く実装速度が速い</p></td>
</tr>
</tbody>
</table>

**フォーム・バリデーション**

|                       |                      |             |                 |
|-----------------------|----------------------|-------------|-----------------|
| **ライブラリ**        | **パフォーマンス**   | **Zod連携** | **採用**        |
| React Hook Form + Zod | ◎ 非制御             | ◎           | **✅ 採用**     |
| Formik                | ○ 制御コンポーネント | △           | △               |
| TanStack Form         | ◎                    | ○           | △（新しすぎる） |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>✅ React Hook Form + Zod を採用する理由</strong></p>
<p>• 非制御コンポーネントのためレンダリングが最小限 • Zod スキーマを API バリデーションと共有できる（Single Source of Truth） • zodResolver により型安全なフォームバリデーションが実現</p></td>
</tr>
</tbody>
</table>

**サーバーステート管理**

|                               |                |                |                   |             |
|-------------------------------|----------------|----------------|-------------------|-------------|
| **ライブラリ**                | **キャッシュ** | **楽観的更新** | **Next.js親和性** | **採用**    |
| TanStack Query（React Query） | ◎              | ◎              | ◎                 | **✅ 採用** |
| SWR                           | ○              | ○              | ◎                 | △           |
| Redux Toolkit Query           | ◎              | ◎              | △（過剰）         | ❌          |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>✅ TanStack Query を採用する理由</strong></p>
<p>• タイマーのリアルタイム更新に refetchInterval が活用できる • 楽観的更新（タイマー操作のUI即時反映）が簡潔に書ける • キャッシュ管理が自動化されレポートページのパフォーマンスが向上</p></td>
</tr>
</tbody>
</table>

**1-2. バックエンド・インフラ**

**ORM**

|                |            |                      |                |             |
|----------------|------------|----------------------|----------------|-------------|
| **ライブラリ** | **型安全** | **マイグレーション** | **学習コスト** | **採用**    |
| Prisma         | ◎ 自動生成 | ◎                    | 低             | **✅ 採用** |
| Drizzle ORM    | ◎          | ○                    | 中             | △           |
| TypeORM        | ○          | ◎                    | 高             | △           |
| Knex.js        | △          | △                    | 中             | ❌          |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>✅ Prisma を採用する理由</strong></p>
<p>• スキーマから TypeScript 型が自動生成され型安全性が最高 • Prisma Studio で DB の中身をGUI で確認できるため開発効率が高い • Vercel + PostgreSQL（Neon）との組み合わせが定番化している</p></td>
</tr>
</tbody>
</table>

**認証**

|                        |                |                |                    |                     |
|------------------------|----------------|----------------|--------------------|---------------------|
| **ライブラリ**         | **設定難易度** | **Prisma連携** | **App Router対応** | **採用**            |
| Auth.js（NextAuth v5） | 中             | ◎ 公式Adapter  | ◎                  | **✅ 採用**         |
| Clerk                  | 低             | ○              | ◎                  | △（有料プランあり） |
| Supabase Auth          | 低             | △              | ○                  | △（Supabase依存）   |
| 自前JWT                | 高             | ◎              | ◎                  | ❌（工数過多）      |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>✅ Auth.js（NextAuth v5）を採用する理由</strong></p>
<p>• Next.js App Router に完全対応した最新バージョン • Prisma Adapter で User / Session テーブルが自動管理される • Google OAuth の設定が最も簡潔</p></td>
</tr>
</tbody>
</table>

**テスト**

|                |             |                  |                   |                     |
|----------------|-------------|------------------|-------------------|---------------------|
| **ライブラリ** | **ESM対応** | **速度**         | **Next.js親和性** | **採用**            |
| Vitest         | ◎           | ◎（Vite ベース） | ○                 | ✅ 採用（ユニット） |
| Jest           | ○（設定要） | ○                | △（変換設定煩雑） | △                   |
| Playwright     | ◎           | ○                | ◎                 | ✅ 採用（E2E）      |
| Cypress        | ○           | △                | ○                 | △                   |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>✅ Vitest + Playwright を採用する理由</strong></p>
<p>• Vitest：設定ゼロに近い・ESM ネイティブ・Watch モードが高速 • Playwright：Next.js 公式推奨の E2E テストツール • 役割の明確な分離：ドメインロジック（Vitest）/ ユーザーフロー（Playwright）</p></td>
</tr>
</tbody>
</table>

**1-3. 採用ライブラリ 最終一覧**

|                   |                        |                |                              |
|-------------------|------------------------|----------------|------------------------------|
| **カテゴリ**      | **ライブラリ**         | **バージョン** | **用途**                     |
| フレームワーク    | Next.js                | 14.x           | App Router・API Routes       |
| 言語              | TypeScript             | 5.x            | 全体                         |
| スタイル          | Tailwind CSS           | 3.x            | スタイリング                 |
| UI コンポーネント | shadcn/ui              | latest         | 汎用UIパーツ                 |
| グラフ            | Recharts               | 2.x            | 棒・円・折れ線グラフ         |
| フォーム          | React Hook Form        | 7.x            | フォーム制御                 |
| バリデーション    | Zod                    | 3.x            | スキーマ定義・型生成         |
| サーバー状態      | TanStack Query         | 5.x            | API キャッシュ・同期         |
| ORM               | Prisma                 | 5.x            | DB アクセス・型生成          |
| 認証              | Auth.js（NextAuth v5） | 5.x            | Google OAuth・セッション管理 |
| ユニットテスト    | Vitest                 | 1.x            | ドメインロジックのテスト     |
| UIテスト          | @testing-library/react | 14.x           | コンポーネントテスト         |
| E2Eテスト         | Playwright             | 1.x            | ユーザーフロー検証           |
| 日付操作          | date-fns               | 3.x            | 日付フォーマット・計算       |
| アイコン          | lucide-react           | latest         | アイコンセット               |
| パッケージ管理    | pnpm                   | 8.x            | 高速・省スペース             |
| ホスティング      | Vercel                 | latest         | デプロイ・Preview環境        |
| DB                | PostgreSQL（Neon）     | 16.x           | サーバーレス PostgreSQL      |

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 87%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>02</strong></td>
<td><p><strong>package.json 構成</strong></p>
<p>ベースとなる依存関係と開発ツール設定</p></td>
</tr>
</tbody>
</table>

**2-1. package.json**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>{</p>
<p>"name": "time-tracker-pro",</p>
<p>"version": "0.1.0",</p>
<p>"private": true,</p>
<p>"scripts": {</p>
<p>"dev": "next dev",</p>
<p>"build": "next build",</p>
<p>"start": "next start",</p>
<p>"lint": "next lint",</p>
<p>"format": "prettier --write .",</p>
<p>"format:check": "prettier --check .",</p>
<p>"test": "vitest",</p>
<p>"test:watch": "vitest --watch",</p>
<p>"test:coverage": "vitest --coverage",</p>
<p>"test:e2e": "playwright test",</p>
<p>"test:e2e:ui": "playwright test --ui",</p>
<p>"db:generate": "prisma generate",</p>
<p>"db:migrate": "prisma migrate dev",</p>
<p>"db:seed": "prisma db seed",</p>
<p>"db:studio": "prisma studio"</p>
<p>},</p>
<p>"dependencies": {</p>
<p>"next": "14.x",</p>
<p>"react": "18.x",</p>
<p>"react-dom": "18.x",</p>
<p>"@prisma/client": "^5.0.0",</p>
<p>"next-auth": "^5.0.0-beta",</p>
<p>"@auth/prisma-adapter": "^1.0.0",</p>
<p>"@tanstack/react-query": "^5.0.0",</p>
<p>"react-hook-form": "^7.0.0",</p>
<p>"@hookform/resolvers": "^3.0.0",</p>
<p>"zod": "^3.0.0",</p>
<p>"recharts": "^2.0.0",</p>
<p>"date-fns": "^3.0.0",</p>
<p>"lucide-react": "latest",</p>
<p>"class-variance-authority":"^0.7.0",</p>
<p>"clsx": "^2.0.0",</p>
<p>"tailwind-merge": "^2.0.0"</p>
<p>},</p>
<p>"devDependencies": {</p>
<p>"typescript": "^5.0.0",</p>
<p>"@types/node": "^20.0.0",</p>
<p>"@types/react": "^18.0.0",</p>
<p>"tailwindcss": "^3.0.0",</p>
<p>"autoprefixer": "^10.0.0",</p>
<p>"postcss": "^8.0.0",</p>
<p>"prisma": "^5.0.0",</p>
<p>"vitest": "^1.0.0",</p>
<p>"@vitejs/plugin-react": "^4.0.0",</p>
<p>"@testing-library/react": "^14.0.0",</p>
<p>"@testing-library/jest-dom": "^6.0.0",</p>
<p>"@testing-library/user-event": "^14.0.0",</p>
<p>"jsdom": "^24.0.0",</p>
<p>"@vitest/coverage-v8": "^1.0.0",</p>
<p>"@playwright/test": "^1.0.0",</p>
<p>"eslint": "^8.0.0",</p>
<p>"eslint-config-next": "14.x",</p>
<p>"prettier": "^3.0.0",</p>
<p>"prettier-plugin-tailwindcss": "^0.5.0"</p>
<p>},</p>
<p>"prisma": {</p>
<p>"seed": "tsx prisma/seed.ts"</p>
<p>}</p>
<p>}</p></td>
</tr>
</tbody>
</table>

**2-2. 設定ファイル一覧**

|                      |                                                                    |
|----------------------|--------------------------------------------------------------------|
| **ファイル**         | **内容**                                                           |
| .eslintrc.json       | eslint-config-next + no-unused-vars / no-explicit-any を error     |
| .prettierrc          | singleQuote: true / semi: false / tabWidth: 2 / trailingComma: all |
| vitest.config.ts     | environment: jsdom / setupFiles / coverage: v8                     |
| playwright.config.ts | baseURL: localhost:3000 / ブラウザ: chromium                       |
| tailwind.config.ts   | shadcn/ui 用の content パスと CSS 変数設定                         |
| tsconfig.json        | strict: true / paths: @/\*                                         |

**2-3. ESLint 設定**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// .eslintrc.json</p>
<p>{</p>
<p>"extends": ["next/core-web-vitals"],</p>
<p>"rules": {</p>
<p>"@typescript-eslint/no-explicit-any": "error",</p>
<p>"@typescript-eslint/no-unused-vars": "error",</p>
<p>"@typescript-eslint/consistent-type-imports": "error",</p>
<p>"import/order": ["error", {</p>
<p>"groups": ["builtin","external","internal","parent","sibling"],</p>
<p>"newlines-between": "always"</p>
<p>}]</p>
<p>}</p>
<p>}</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 87%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>03</strong></td>
<td><p><strong>データベーススキーマ</strong></p>
<p>Prisma スキーマの詳細定義</p></td>
</tr>
</tbody>
</table>

**3-1. ER 図（概念）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>📊 リレーション概要</strong></p>
<p>User 1 ─── N Category User 1 ─── N Task Category 1 ─── N Task （Auth.js 用の Account / Session は User と 1:N）</p></td>
</tr>
</tbody>
</table>

**3-2. schema.prisma 全文**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>generator client {</p>
<p>provider = "prisma-client-js"</p>
<p>}</p>
<p>datasource db {</p>
<p>provider = "postgresql"</p>
<p>url = env("DATABASE_URL")</p>
<p>}</p>
<p>// ─── Auth.js 必須モデル ───────────────────────</p>
<p>model Account {</p>
<p>id String @id @default(uuid())</p>
<p>userId String</p>
<p>type String</p>
<p>provider String</p>
<p>providerAccountId String</p>
<p>refresh_token String? @db.Text</p>
<p>access_token String? @db.Text</p>
<p>expires_at Int?</p>
<p>token_type String?</p>
<p>scope String?</p>
<p>id_token String? @db.Text</p>
<p>session_state String?</p>
<p>user User @relation(fields: [userId], references: [id], onDelete: Cascade)</p>
<p>@@unique([provider, providerAccountId])</p>
<p>}</p>
<p>model Session {</p>
<p>id String @id @default(uuid())</p>
<p>sessionToken String @unique</p>
<p>userId String</p>
<p>expires DateTime</p>
<p>user User @relation(fields: [userId], references: [id], onDelete: Cascade)</p>
<p>}</p>
<p>model VerificationToken {</p>
<p>identifier String</p>
<p>token String @unique</p>
<p>expires DateTime</p>
<p>@@unique([identifier, token])</p>
<p>}</p>
<p>// ─── アプリ独自モデル ──────────────────────────</p>
<p>model User {</p>
<p>id String @id @default(uuid())</p>
<p>name String?</p>
<p>email String @unique</p>
<p>emailVerified DateTime?</p>
<p>image String?</p>
<p>createdAt DateTime @default(now())</p>
<p>accounts Account[]</p>
<p>sessions Session[]</p>
<p>categories Category[]</p>
<p>tasks Task[]</p>
<p>}</p>
<p>model Category {</p>
<p>id String @id @default(uuid())</p>
<p>userId String</p>
<p>name String</p>
<p>color String // #RRGGBB 形式</p>
<p>createdAt DateTime @default(now())</p>
<p>user User @relation(fields: [userId], references: [id], onDelete: Cascade)</p>
<p>tasks Task[]</p>
<p>@@unique([userId, name]) // 同ユーザー内でカテゴリ名は重複不可</p>
<p>}</p>
<p>enum TaskStatus {</p>
<p>IDLE</p>
<p>RUNNING</p>
<p>PAUSED</p>
<p>DONE</p>
<p>}</p>
<p>model Task {</p>
<p>id String @id @default(uuid())</p>
<p>userId String</p>
<p>categoryId String</p>
<p>title String @db.VarChar(100)</p>
<p>estimatedMinutes Int // 1 〜 1440</p>
<p>actualMinutes Int? // 完了後にセット</p>
<p>startedAt DateTime?</p>
<p>endedAt DateTime?</p>
<p>status TaskStatus @default(IDLE)</p>
<p>alertFiredAt DateTime? // アラート発火日時</p>
<p>note String? @db.Text</p>
<p>createdAt DateTime @default(now())</p>
<p>user User @relation(fields: [userId], references: [id], onDelete: Cascade)</p>
<p>category Category @relation(fields: [categoryId], references: [id])</p>
<p>@@index([userId, status])</p>
<p>@@index([userId, createdAt])</p>
<p>@@index([userId, categoryId])</p>
<p>}</p></td>
</tr>
</tbody>
</table>

**3-3. インデックス設計の根拠**

|                      |                                  |                            |
|----------------------|----------------------------------|----------------------------|
| **インデックス**     | **使用クエリ**                   | **根拠**                   |
| (userId, status)     | 実行中タスクの取得・履歴フィルタ | ダッシュボードで頻繁に実行 |
| (userId, createdAt)  | 時系列でのタスク一覧取得         | 履歴ページの並び替え       |
| (userId, categoryId) | カテゴリ別フィルタ・集計         | レポートページの集計クエリ |

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 87%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>04</strong></td>
<td><p><strong>API 仕様</strong></p>
<p>全エンドポイントの入出力型定義</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>📌 共通仕様</strong></p>
<p>• すべてのエンドポイントで認証必須（未認証は 401） • レスポンス形式：成功時 { data: T } / エラー時 { error: string, code?: string } • 他ユーザーのリソースへのアクセスは 403 • 存在しないリソースは 404</p></td>
</tr>
</tbody>
</table>

**4-1. 共通型定義**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// src/types/api.ts</p>
<p>// 共通レスポンス型</p>
<p>type ApiResponse&lt;T&gt; = { data: T }</p>
<p>type ApiError = { error: string; code?: string }</p>
<p>// タスクの API レスポンス型（DB モデルを変換）</p>
<p>interface TaskResponse {</p>
<p>id: string</p>
<p>title: string</p>
<p>categoryId: string</p>
<p>category: { id: string; name: string; color: string }</p>
<p>estimatedMinutes: number</p>
<p>actualMinutes: number | null</p>
<p>startedAt: string | null // ISO 8601</p>
<p>endedAt: string | null // ISO 8601</p>
<p>status: "idle" | "running" | "paused" | "done"</p>
<p>alertFiredAt: string | null // ISO 8601</p>
<p>note: string | null</p>
<p>createdAt: string // ISO 8601</p>
<p>// 計算済みフィールド（サーバーで計算して付与）</p>
<p>elapsedMinutes: number | null // running/paused 時のみ</p>
<p>accuracyScore: number | null // done のみ</p>
<p>}</p>
<p>interface CategoryResponse {</p>
<p>id: string</p>
<p>name: string</p>
<p>color: string</p>
<p>taskCount: number // 紐づくタスク数</p>
<p>}</p></td>
</tr>
</tbody>
</table>

**4-2. タスク API**

**GET /api/tasks**

|                  |                                                                    |
|------------------|--------------------------------------------------------------------|
| **項目**         | **内容**                                                           |
| 説明             | ユーザーのタスク一覧取得                                           |
| クエリパラメータ | status?: idle\|running\|paused\|done                               |
|                  | categoryId?: string                                                |
|                  | from?: string（ISO 8601 日付）                                     |
|                  | to?: string（ISO 8601 日付）                                       |
|                  | page?: number（デフォルト 1）                                      |
|                  | limit?: number（デフォルト 20・最大 100）                          |
| レスポンス 200   | { data: { tasks: TaskResponse\[\]; total: number; page: number } } |

**POST /api/tasks**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// リクエストボディ</p>
<p>interface CreateTaskRequest {</p>
<p>title: string // 1〜100文字</p>
<p>categoryId: string // 存在するカテゴリのID</p>
<p>estimatedMinutes: number // 1〜1440の整数</p>
<p>note?: string</p>
<p>}</p>
<p>// レスポンス 201</p>
<p>type CreateTaskResponse = ApiResponse&lt;TaskResponse&gt;</p>
<p>// エラーケース</p>
<p>// 400: バリデーションエラー { error: "タスク名は1〜100文字で入力してください" }</p>
<p>// 404: カテゴリが存在しない { error: "カテゴリが見つかりません" }</p></td>
</tr>
</tbody>
</table>

**PATCH /api/tasks/\[id\]**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// リクエストボディ（すべて optional）</p>
<p>interface UpdateTaskRequest {</p>
<p>title?: string</p>
<p>estimatedMinutes?: number</p>
<p>note?: string</p>
<p>}</p>
<p>// done ステータスのタスクは更新不可 → 400</p>
<p>// レスポンス 200: ApiResponse&lt;TaskResponse&gt;</p></td>
</tr>
</tbody>
</table>

**タイマー操作 API（共通）**

|                                 |              |              |                   |                          |
|---------------------------------|--------------|--------------|-------------------|--------------------------|
| **エンドポイント**              | **メソッド** | **説明**     | **成功**          | **エラー**               |
| POST /api/tasks/\[id\]/start    | POST         | タイマー開始 | 200: TaskResponse | 400: idle以外から操作    |
| POST /api/tasks/\[id\]/pause    | POST         | 一時停止     | 200: TaskResponse | 400: running以外から操作 |
| POST /api/tasks/\[id\]/resume   | POST         | 再開         | 200: TaskResponse | 400: paused以外から操作  |
| POST /api/tasks/\[id\]/complete | POST         | 完了         | 200: TaskResponse | 400: idle から操作       |
| POST /api/tasks/\[id\]/alert    | POST         | アラート記録 | 200: TaskResponse | 400: 発火済み            |

**4-3. カテゴリ API**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// POST /api/categories リクエスト</p>
<p>interface CreateCategoryRequest {</p>
<p>name: string // 1〜30文字・同ユーザー内で一意</p>
<p>color: string // /^#[0-9A-Fa-f]{6}$/ に一致</p>
<p>}</p>
<p>// PATCH /api/categories/[id] リクエスト（すべて optional）</p>
<p>interface UpdateCategoryRequest {</p>
<p>name?: string</p>
<p>color?: string</p>
<p>}</p>
<p>// DELETE /api/categories/[id]</p>
<p>// → タスクが紐づいている場合は 409 Conflict</p>
<p>// { error: "このカテゴリには X 件のタスクがあります", code: "CATEGORY_HAS_TASKS" }</p></td>
</tr>
</tbody>
</table>

**4-4. レポート API**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// GET /api/reports/weekly?date=2026-03-12</p>
<p>interface WeeklyReportResponse {</p>
<p>period: { from: string; to: string } // 月〜日</p>
<p>stats: {</p>
<p>totalTasks: number</p>
<p>totalActualMinutes: number</p>
<p>accuracyScore: number // 合計actual ÷ 合計estimated</p>
<p>avgOverrunMinutes: number</p>
<p>}</p>
<p>byCategory: {</p>
<p>categoryId: string</p>
<p>name: string</p>
<p>color: string</p>
<p>totalActualMinutes: number</p>
<p>accuracyScore: number</p>
<p>}[]</p>
<p>dailySummary: {</p>
<p>date: string // YYYY-MM-DD</p>
<p>totalActualMinutes: number</p>
<p>taskCount: number</p>
<p>}[] // 7件（月〜日）</p>
<p>}</p>
<p>// GET /api/reports/monthly?year=2026&amp;month=3</p>
<p>interface MonthlyReportResponse {</p>
<p>period: { from: string; to: string }</p>
<p>stats: WeeklyReportResponse["stats"]</p>
<p>byCategory: WeeklyReportResponse["byCategory"]</p>
<p>weeklySummary: {</p>
<p>weekNumber: number</p>
<p>from: string</p>
<p>to: string</p>
<p>totalActualMinutes: number</p>
<p>accuracyScore: number</p>
<p>}[]</p>
<p>}</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 87%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>05</strong></td>
<td><p><strong>認証・認可設計</strong></p>
<p>Auth.js（NextAuth v5）による認証フローと権限管理</p></td>
</tr>
</tbody>
</table>

**5-1. 認証フロー**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🔐 採用方式</strong></p>
<p>Google OAuth 2.0 のみ（メール/パスワード認証は実装しない） 理由：ポートフォリオの範囲として OAuth 一本に絞り、実装品質を高める</p></td>
</tr>
</tbody>
</table>

|              |                                             |                                       |
|--------------|---------------------------------------------|---------------------------------------|
| **ステップ** | **処理**                                    | **実装箇所**                          |
| ①            | 未認証ユーザーが /dashboard にアクセス      | middleware.ts でリダイレクト          |
| ②            | 「Google でログイン」ボタンをクリック       | app/(auth)/signin/page.tsx            |
| ③            | Google の同意画面に遷移                     | -（Google 側）                        |
| ④            | コールバックで Auth.js がセッション生成     | app/api/auth/\[...nextauth\]/route.ts |
| ⑤            | DB に User / Account / Session レコード作成 | Auth.js + Prisma Adapter 自動処理     |
| ⑥            | /dashboard にリダイレクト                   | Auth.js callback.redirect             |

**5-2. middleware.ts（ルート保護）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// src/middleware.ts</p>
<p>import { auth } from "@/lib/auth"</p>
<p>export default auth((req) =&gt; {</p>
<p>const isLoggedIn = !!req.auth</p>
<p>const isAuthRoute = req.nextUrl.pathname.startsWith("/api/auth")</p>
<p>const isPublic = ["/", "/signin"].includes(req.nextUrl.pathname)</p>
<p>if (isAuthRoute) return // Auth.js のルートは常に通す</p>
<p>if (isPublic) return // 公開ページは通す</p>
<p>if (!isLoggedIn) { // 未認証は signin にリダイレクト</p>
<p>return Response.redirect(new URL("/signin", req.nextUrl))</p>
<p>}</p>
<p>})</p>
<p>export const config = {</p>
<p>matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],</p>
<p>}</p></td>
</tr>
</tbody>
</table>

**5-3. API Route での認可チェック**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// すべての API Route でこのパターンを使う</p>
<p>import { auth } from "@/lib/auth"</p>
<p>export async function GET(req: Request) {</p>
<p>const session = await auth()</p>
<p>if (!session?.user?.id) {</p>
<p>return Response.json({ error: "認証が必要です" }, { status: 401 })</p>
<p>}</p>
<p>const userId = session.user.id // 必ずセッションの userId を使う</p>
<p>// ↑ クエリパラメータの userId は絶対に使わない（なりすまし防止）</p>
<p>// DB クエリには必ず userId を条件に含める</p>
<p>const tasks = await prisma.task.findMany({</p>
<p>where: { userId } // ← これがないと他ユーザーのデータが見える</p>
<p>})</p>
<p>}</p></td>
</tr>
</tbody>
</table>

**5-4. 権限マトリクス**

|                  |                     |                        |            |
|------------------|---------------------|------------------------|------------|
| **リソース**     | **自分のデータ**    | **他ユーザーのデータ** | **未認証** |
| Task（CRUD）     | ✅ 全操作可         | ❌ 403                 | ❌ 401     |
| Category（CRUD） | ✅ 全操作可         | ❌ 403                 | ❌ 401     |
| Report（閲覧）   | ✅ 自分のデータのみ | ❌ 403                 | ❌ 401     |
| User 情報        | ✅ 自分のみ閲覧     | ❌ 403                 | ❌ 401     |

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 87%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>06</strong></td>
<td><p><strong>画面ごとの UI 仕様</strong></p>
<p>コンポーネント構成・データフロー・インタラクション</p></td>
</tr>
</tbody>
</table>

**6-1. 共通レイアウト**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// src/app/layout.tsx（ルートレイアウト）</p>
<p>// 構成：</p>
<p>// &lt;html&gt;</p>
<p>// &lt;body&gt;</p>
<p>// &lt;QueryProvider&gt; ← TanStack Query プロバイダ</p>
<p>// &lt;AuthProvider&gt; ← Auth.js セッションプロバイダ</p>
<p>// &lt;SideNav /&gt; ← デスクトップ：固定左サイドバー</p>
<p>// &lt;BottomNav /&gt; ← モバイル：固定下部ナビ</p>
<p>// &lt;main&gt;{children}&lt;/main&gt;</p>
<p>// &lt;/AuthProvider&gt;</p>
<p>// &lt;/QueryProvider&gt;</p>
<p>// &lt;/body&gt;</p>
<p>// &lt;/html&gt;</p>
<p>// ナビゲーション項目</p>
<p>const navItems = [</p>
<p>{ href: "/dashboard", icon: "LayoutDashboard", label: "ダッシュボード" },</p>
<p>{ href: "/tasks/new", icon: "PlusCircle", label: "タスク開始" },</p>
<p>{ href: "/history", icon: "History", label: "履歴" },</p>
<p>{ href: "/reports", icon: "BarChart2", label: "レポート" },</p>
<p>{ href: "/settings", icon: "Settings", label: "設定" },</p>
<p>]</p></td>
</tr>
</tbody>
</table>

**6-2. ダッシュボード（/dashboard）**

|                    |                                 |                                              |
|--------------------|---------------------------------|----------------------------------------------|
| **コンポーネント** | **データソース**                | **表示内容**                                 |
| TodaySummaryCard   | GET /api/reports/weekly（本日） | 合計時間・完了数・精度スコア                 |
| ActiveTaskCard     | GET /api/tasks?status=running   | 実行中タスク名・経過時間・タイマーへのリンク |
| AccuracyScoreBadge | GET /api/reports/weekly         | 今週の精度スコア・先週比（±%）               |
| RecentTaskList     | GET /api/tasks?limit=5          | 直近5件：タスク名・カテゴリ・所要時間・精度  |
| QuickStartButton   | \-                              | 「新しいタスクを開始」→ /tasks/new           |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🔄 リアルタイム更新</strong></p>
<p>ActiveTaskCard は useQuery の refetchInterval: 10000 で10秒ごとに自動更新</p></td>
</tr>
</tbody>
</table>

**6-3. タスク作成（/tasks/new）**

|                    |                                                                                             |
|--------------------|---------------------------------------------------------------------------------------------|
| **コンポーネント** | **機能・仕様**                                                                              |
| TaskForm           | React Hook Form + Zod で制御                                                                |
| TitleInput         | 文字カウンタ付き（例：12 / 100）                                                            |
| CategorySelect     | GET /api/categories でカテゴリ一覧取得。「+ 新規カテゴリ」でインライン追加モーダル          |
| EstimateButtons    | プリセット：15分 / 30分 / 45分 / 1h / 1.5h / 2h / カスタム。カスタム選択時は数値 input 表示 |
| NoteTextarea       | 任意。プレースホルダー：「振り返りメモや関連リンクなど」                                    |
| StartButton        | 送信 → POST /api/tasks → POST /api/tasks/\[id\]/start → /tasks/\[id\]/timer にリダイレクト  |

**Zod スキーマ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>const createTaskSchema = z.object({</p>
<p>title: z.string().min(1,"タスク名は必須です").max(100,"100文字以内で入力してください"),</p>
<p>categoryId: z.string().uuid("カテゴリを選択してください"),</p>
<p>estimatedMinutes: z.number().int().min(1,"1分以上").max(1440,"1440分以内"),</p>
<p>note: z.string().max(1000).optional(),</p>
<p>})</p></td>
</tr>
</tbody>
</table>

**6-4. タイマー画面（/tasks/\[id\]/timer）**

|                              |                                                                                                       |
|------------------------------|-------------------------------------------------------------------------------------------------------|
| **コンポーネント**           | **仕様**                                                                                              |
| TimerDisplay（'use client'） | useQuery で1秒ごとに再レンダリング。経過時間を HH:MM:SS で表示                                        |
| ProgressBar                  | 経過分 ÷ 見積もり分。100% を超えると赤に変化。最大 150% まで表示                                      |
| EstimateInfo                 | 「見積もり：60分」「残り：12分」を並列表示。超過時は「超過：+8分」と赤文字                            |
| ControlButtons               | 一時停止 / 再開 / 完了。API 操作後に楽観的更新                                                        |
| AlertModal                   | shouldFireAlert が true → モーダル表示 → POST /api/tasks/\[id\]/alert。「了解」のみ。ESC では閉じない |

**アラート判定ロジック（クライアント）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// useEffect で1秒ごとに評価</p>
<p>useEffect(() =&gt; {</p>
<p>if (!task || task.status !== 'running') return</p>
<p>const timer = setInterval(() =&gt; {</p>
<p>const now = new Date()</p>
<p>const should = shouldFireAlert(task, now)</p>
<p>if (should) {</p>
<p>setShowAlert(true)</p>
<p>fireAlert(task.id) // POST /api/tasks/[id]/alert</p>
<p>}</p>
<p>}, 1000)</p>
<p>return () =&gt; clearInterval(timer)</p>
<p>}, [task])</p></td>
</tr>
</tbody>
</table>

**6-5. 履歴ページ（/history）**

|                    |                                                                               |
|--------------------|-------------------------------------------------------------------------------|
| **コンポーネント** | **仕様**                                                                      |
| TaskHistoryTable   | 完了タスク一覧。ページネーション 20件ずつ                                     |
| FilterBar          | カテゴリ・期間（今週 / 今月 / 全期間 / カスタム）で絞り込み。URL クエリに反映 |
| AccuracyBadge      | スコア色分け：0.8未満=青 / 0.8〜1.2=緑 / 1.2〜1.5=黄 / 1.5超=赤               |
| SortHeader         | 日付・タスク名・カテゴリ・精度スコアでソート切り替え                          |
| ExportButton       | 表示中のデータを CSV ダウンロード                                             |

**6-6. レポートページ（/reports）**

|                    |                                                                             |
|--------------------|-----------------------------------------------------------------------------|
| **コンポーネント** | **仕様**                                                                    |
| WeeklyBarChart     | Recharts BarChart。X=曜日 / Y=時間(h)。見積もり（薄）と実績（濃）を並列表示 |
| CategoryPieChart   | Recharts PieChart。カテゴリの color プロパティをスライス色に使用            |
| AccuracyLineChart  | Recharts LineChart。X=週 / Y=精度スコア。1.0 の位置に点線の基準線           |
| PeriodNav          | 週次 ↔ 月次 切り替え + 前後ナビゲーション                                   |
| StatsSummaryCards  | 合計時間・精度スコア・平均超過時間を 3カードで表示                          |
| ExportButton       | CSV ダウンロード（期間分のタスクデータ）                                    |

**6-7. 設定ページ（/settings）**

|                |                    |                                                    |
|----------------|--------------------|----------------------------------------------------|
| **セクション** | **コンポーネント** | **仕様**                                           |
| カテゴリ管理   | CategoryList       | 追加・編集・削除。削除時にタスク件数を表示して確認 |
| カテゴリ管理   | ColorPicker        | HEX カラーコード入力 + プリセット 10色             |
| アカウント     | ProfileCard        | Google アカウント情報の表示（読み取り専用）        |
| アカウント     | SignOutButton      | サインアウト（確認ダイアログあり）                 |
| 通知           | AlertToggle        | アラート通知のオン/オフ（localStorage 保存）       |

|                             |                |            |
|-----------------------------|----------------|------------|
| **ドキュメント**            | **バージョン** | **更新日** |
| Time Tracker Pro 技術仕様書 | v1.0           | 2026-03-12 |
