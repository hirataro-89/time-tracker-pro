**Time Tracker Pro**

技術スタック選定書

Next.js × Supabase 構成 / v2.0 / 2026-03-12

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🔄 前回（v1.0）からの主な変更点</strong></p>
<p>• サーバーサイド：Neon（PostgreSQL）+ Prisma → Supabase（PostgreSQL + Auth）</p>
<p>• 認証：Auth.js（NextAuth v5）→ Supabase Auth</p>
<p>• ORM：Prisma → Drizzle ORM（Supabase との相性を優先して選定）</p>
<p>• その他のフロント系ライブラリは前回のまま継続</p></td>
</tr>
</tbody>
</table>

|                        |                                      |
|------------------------|--------------------------------------|
| **項目**               | **内容**                             |
| プロジェクト           | Time Tracker Pro                     |
| フロントエンド         | Next.js 14（App Router）/ TypeScript |
| バックエンド           | Supabase（PostgreSQL + Auth）        |
| ドキュメントバージョン | v2.0（v1.0 からの改訂）              |
| 作成日                 | 2026-03-12                           |

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 87%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>01</strong></td>
<td><p><strong>技術スタック全体像</strong></p>
<p>構成の概要と前回からの変更サマリ</p></td>
</tr>
</tbody>
</table>

**1-1. アーキテクチャ概要**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🏗️ 構成の考え方</strong></p>
<p>Next.js がフロントエンド + API Routes を担い、Supabase がデータ永続化・認証・Row Level Security をすべて担う。</p>
<p>シンプルな 2 レイヤー構成のため、ポートフォリオとして説明しやすく、Vercel + Supabase の無料枠でデプロイまで完結できる。</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>┌──────────────────────────────────────────────┐</p>
<p>│ ブラウザ（Next.js / React） │</p>
<p>│ shadcn/ui · TanStack Query · Recharts │</p>
<p>└─────────────────────┬────────────────────────┘</p>
<p>│ HTTPS</p>
<p>┌─────────────────────▼────────────────────────┐</p>
<p>│ Next.js（App Router） │</p>
<p>│ Server Components · API Routes（Route Handler）│</p>
<p>│ middleware（認証チェック） │</p>
<p>└──────┬────────────────────────┬──────────────┘</p>
<p>│ Drizzle ORM │ supabase-js</p>
<p>┌──────▼───────┐ ┌────────▼──────────────┐</p>
<p>│ Supabase DB │ │ Supabase Auth │</p>
<p>│ （PostgreSQL） │ │ （Google OAuth 等） │</p>
<p>└──────────────┘ └───────────────────────┘</p></td>
</tr>
</tbody>
</table>

**1-2. 前回との差分サマリ**

|                   |                        |                                     |                                   |
|-------------------|------------------------|-------------------------------------|-----------------------------------|
| **カテゴリ**      | **v1.0（前回）**       | **v2.0（今回）**                    | **変更理由**                      |
| 認証              | Auth.js（NextAuth v5） | Supabase Auth                       | Supabase に認証も統合しシンプル化 |
| DB ホスティング   | Neon（PostgreSQL）     | Supabase（PostgreSQL）              | DB と Auth を同サービスに統一     |
| ORM               | Prisma                 | Drizzle ORM                         | Supabase との相性・軽量さ（後述） |
| DB クライアント   | Prisma Client のみ     | Drizzle ORM + supabase-js（Auth用） | 役割分担で整理                    |
| フレームワーク    | Next.js 14             | Next.js 14                          | 変更なし                          |
| UI コンポーネント | shadcn/ui              | shadcn/ui                           | 変更なし                          |
| グラフ            | Recharts               | Recharts                            | 変更なし                          |
| フォーム          | React Hook Form + Zod  | React Hook Form + Zod               | 変更なし                          |
| 状態管理          | TanStack Query         | TanStack Query                      | 変更なし                          |
| テスト            | Vitest + Playwright    | Vitest + Playwright                 | 変更なし                          |
| ホスティング      | Vercel                 | Vercel                              | 変更なし                          |

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 87%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>02</strong></td>
<td><p><strong>Supabase の選定根拠</strong></p>
<p>Auth + PostgreSQL を Supabase に統合する理由</p></td>
</tr>
</tbody>
</table>

**2-1. Supabase vs 他のバックエンドサービス**

|                       |             |                      |                |                    |             |
|-----------------------|-------------|----------------------|----------------|--------------------|-------------|
| **サービス**          | **認証**    | **DB**               | **無料枠**     | **Next.js 親和性** | **採用**    |
| Supabase              | ◎ Auth 内蔵 | ◎ PostgreSQL         | 2 プロジェクト | ◎ 公式 SSR 対応    | **✅ 採用** |
| Firebase              | ◎           | △ NoSQL（Firestore） | 余裕あり       | ○                  | ❌          |
| PlanetScale + Auth.js | ❌ 別途必要 | ○ MySQL 互換         | △ 無料終了     | ○                  | ❌          |
| Neon + Auth.js        | ❌ 別途必要 | ◎ PostgreSQL         | 1 プロジェクト | ○                  | ❌          |
| Railway               | ❌ 別途必要 | ◎ PostgreSQL         | △ 使用制限     | ○                  | ❌          |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>✅ Supabase を採用する根拠</strong></p>
<p>① 認証と DB が一体：NextAuth + Neon という 2 サービス構成が Supabase 1 つにまとまり、設定・環境変数・コードがシンプルになる</p>
<p>② PostgreSQL：リレーショナルデータに最適。前回の Neon から移行コストが低い</p>
<p>③ Row Level Security（RLS）：DB レベルで「自分のデータしか見えない」制約を設定でき、セキュリティの根拠を面接で説明しやすい</p>
<p>④ ポートフォリオ適性：無料枠が十分・Vercel との組み合わせが定番・採用現場での使用例が増加中</p></td>
</tr>
</tbody>
</table>

**2-2. Supabase で使う機能と使わない機能**

|                       |                     |                                                           |
|-----------------------|---------------------|-----------------------------------------------------------|
| **機能**              | **使う / 使わない** | **理由**                                                  |
| PostgreSQL（DB）      | ✅ 使う             | メインのデータストア                                      |
| Supabase Auth         | ✅ 使う             | Google OAuth の設定が最もシンプル                         |
| Row Level Security    | ✅ 使う             | 「自分のデータのみ参照可」をDB層で担保                    |
| Realtime（WebSocket） | ❌ 使わない         | タイマーは 1 秒ポーリングで十分。RLS 設定の複雑化を避ける |
| Storage               | ❌ 使わない         | 画像アップロード機能はスコープ外                          |
| Edge Functions        | ❌ 使わない         | API Routes（Next.js）で代替                               |

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 87%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>03</strong></td>
<td><p><strong>ORM 選定：Drizzle ORM を採用</strong></p>
<p>Prisma vs Drizzle vs Supabase Client の比較</p></td>
</tr>
</tbody>
</table>

**3-1. 選択肢の整理**

Supabase + Next.js で DB アクセスする方法は主に 3 択あります。それぞれのトレードオフを整理します。

|                      |                      |                           |                      |                |             |
|----------------------|----------------------|---------------------------|----------------------|----------------|-------------|
| **方法**             | **型安全性**         | **Supabase RLS との相性** | **マイグレーション** | **学習コスト** | **採用**    |
| Drizzle ORM          | ◎ 自動生成           | ◎ RLS を活かせる          | ◎ SQL ライクで直感的 | 低〜中         | **✅ 採用** |
| Prisma               | ◎ 自動生成           | △ RLS をバイパスしやすい  | ◎ 成熟している       | 低             | △           |
| Supabase Client のみ | ○ 型生成コマンドあり | ◎ ネイティブ              | △ 手動 SQL           | 低             | △           |

**3-2. Prisma を採用しない理由**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>⚠️ Prisma + Supabase の注意点</strong></p>
<p>Prisma はデフォルトで service_role キー（RLS をバイパスする管理者キー）を使うケースが多く、Supabase の RLS の恩恵が受けにくい。</p>
<p>また Supabase の接続プーリング（PgBouncer）との設定が煩雑になる場合がある。</p>
<p>Prisma 自体の品質は高いが、Supabase との組み合わせではひと手間かかる。</p></td>
</tr>
</tbody>
</table>

**3-3. Drizzle ORM を採用する根拠**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>✅ Drizzle ORM を採用する理由</strong></p>
<p>① Supabase との相性が良い：Supabase の PostgreSQL に直接接続し、RLS を自然に活かせる</p>
<p>② 軽量・高速：Prisma に比べてバンドルサイズが小さく、Edge Runtime にも対応</p>
<p>③ TypeScript ネイティブ：スキーマを TypeScript で書くため型が自動的に一致する</p>
<p>④ SQL ライク：ORM の抽象度が低く、書いたコードが SQL に近い。動作の予測がしやすい</p>
<p>⑤ ポートフォリオとして差別化：Prisma は多くの人が使っており、Drizzle の採用は「新しい技術選定ができる」アピールになる</p></td>
</tr>
</tbody>
</table>

**3-4. Drizzle スキーマ例（イメージ）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// src/db/schema.ts</p>
<p>import { pgTable, uuid, varchar, integer, timestamp, pgEnum } from 'drizzle-orm/pg-core'</p>
<p>export const taskStatusEnum = pgEnum('task_status', ['idle','running','paused','done'])</p>
<p>export const tasks = pgTable('tasks', {</p>
<p>id: uuid('id').primaryKey().defaultRandom(),</p>
<p>userId: uuid('user_id').notNull(),</p>
<p>categoryId: uuid('category_id').notNull(),</p>
<p>title: varchar('title', { length: 100 }).notNull(),</p>
<p>estimatedMinutes: integer('estimated_minutes').notNull(),</p>
<p>actualMinutes: integer('actual_minutes'),</p>
<p>startedAt: timestamp('started_at', { withTimezone: true }),</p>
<p>endedAt: timestamp('ended_at', { withTimezone: true }),</p>
<p>status: taskStatusEnum('status').default('idle').notNull(),</p>
<p>alertFiredAt: timestamp('alert_fired_at', { withTimezone: true }),</p>
<p>note: varchar('note'),</p>
<p>createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),</p>
<p>})</p>
<p>// ↑ TypeScript の型が自動推論される（Prisma の generate 不要）</p>
<p>// type Task = typeof tasks.$inferSelect</p></td>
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
<td><strong>04</strong></td>
<td><p><strong>ライブラリ最終一覧</strong></p>
<p>採用ライブラリの全カタログ（v2.0）</p></td>
</tr>
</tbody>
</table>

**4-1. 本番依存（dependencies）**

|                    |                          |                |                                  |                            |
|--------------------|--------------------------|----------------|----------------------------------|----------------------------|
| **カテゴリ**       | **ライブラリ**           | **バージョン** | **用途**                         | **前回比**                 |
| フレームワーク     | next                     | 14.x           | App Router・API Routes・SSR      | 継続                       |
| フレームワーク     | react / react-dom        | 18.x           | UI ランタイム                    | 継続                       |
| BaaS               | @supabase/supabase-js    | ^2.0.0         | Supabase Auth クライアント       | 🆕 新規                    |
| BaaS               | @supabase/ssr            | ^0.x           | Next.js App Router 対応 Auth     | 🆕 新規                    |
| ORM                | drizzle-orm              | ^0.30.0        | 型安全な DB クエリビルダー       | 🆕 新規（Prisma から変更） |
| DB ドライバ        | postgres                 | ^3.0.0         | Drizzle 用 PostgreSQL ドライバ   | 🆕 新規                    |
| 状態管理           | @tanstack/react-query    | ^5.0.0         | API キャッシュ・同期・再フェッチ | 継続                       |
| フォーム           | react-hook-form          | ^7.0.0         | 非制御フォーム                   | 継続                       |
| バリデーション     | zod                      | ^3.0.0         | スキーマ定義・型生成             | 継続                       |
| フォーム連携       | @hookform/resolvers      | ^3.0.0         | Zod と RHF の橋渡し              | 継続                       |
| グラフ             | recharts                 | ^2.0.0         | 棒・円・折れ線グラフ             | 継続                       |
| UI コンポーネント  | shadcn/ui（コピペ型）    | latest         | Button・Modal 等の汎用 UI        | 継続                       |
| CSS ユーティリティ | class-variance-authority | ^0.7.0         | shadcn/ui の variant 管理        | 継続                       |
| CSS ユーティリティ | clsx + tailwind-merge    | ^2.0.0         | クラス名の結合・マージ           | 継続                       |
| 日付操作           | date-fns                 | ^3.0.0         | 日付フォーマット・週計算         | 継続                       |
| アイコン           | lucide-react             | latest         | アイコンセット（shadcn/ui 標準） | 継続                       |

**4-2. 開発依存（devDependencies）**

|                |                                        |                |                              |                                |
|----------------|----------------------------------------|----------------|------------------------------|--------------------------------|
| **カテゴリ**   | **ライブラリ**                         | **バージョン** | **用途**                     | **前回比**                     |
| 言語           | typescript                             | ^5.0.0         | 型チェック（strict mode）    | 継続                           |
| 型定義         | @types/node / @types/react             | latest         | Node / React の型            | 継続                           |
| CSS            | tailwindcss / postcss / autoprefixer   | ^3.0.0         | スタイリング                 | 継続                           |
| ORM（Dev）     | drizzle-kit                            | ^0.20.0        | DB マイグレーション CLI      | 🆕 新規（prisma CLI から変更） |
| ユニットテスト | vitest                                 | ^1.0.0         | 高速テストランナー           | 継続                           |
| ユニットテスト | @vitejs/plugin-react                   | ^4.0.0         | Vitest の React 設定         | 継続                           |
| UIテスト       | @testing-library/react                 | ^14.0.0        | コンポーネントテスト         | 継続                           |
| UIテスト       | @testing-library/jest-dom              | ^6.0.0         | DOM マッチャー               | 継続                           |
| UIテスト       | @testing-library/user-event            | ^14.0.0        | ユーザー操作シミュレート     | 継続                           |
| テスト環境     | jsdom                                  | ^24.0.0        | ブラウザ環境エミュレーション | 継続                           |
| カバレッジ     | @vitest/coverage-v8                    | ^1.0.0         | コードカバレッジ             | 継続                           |
| E2E テスト     | @playwright/test                       | ^1.0.0         | ユーザーフロー E2E 検証      | 継続                           |
| Lint           | eslint + eslint-config-next            | ^8.0.0         | コード品質チェック           | 継続                           |
| フォーマット   | prettier + prettier-plugin-tailwindcss | ^3.0.0         | コードフォーマット           | 継続                           |

**4-3. 削除したライブラリ（v1.0 → v2.0）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🗑️ 削除・置き換えの理由</strong></p>
<p>以下は v1.0 で採用したが、Supabase への移行に伴い不要になったライブラリです。</p></td>
</tr>
</tbody>
</table>

|                           |                        |                                       |
|---------------------------|------------------------|---------------------------------------|
| **削除ライブラリ**        | **削除理由**           | **代替**                              |
| next-auth / @auth/\*      | Supabase Auth に統合   | @supabase/supabase-js + @supabase/ssr |
| @prisma/client            | Drizzle ORM に置き換え | drizzle-orm + postgres                |
| prisma（devDependencies） | Drizzle Kit に置き換え | drizzle-kit                           |

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 87%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>05</strong></td>
<td><p><strong>package.json（v2.0）</strong></p>
<p>そのまま使えるベース構成</p></td>
</tr>
</tbody>
</table>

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
<p>"db:generate": "drizzle-kit generate",</p>
<p>"db:migrate": "drizzle-kit migrate",</p>
<p>"db:studio": "drizzle-kit studio"</p>
<p>},</p>
<p>"dependencies": {</p>
<p>"next": "14.x",</p>
<p>"react": "18.x",</p>
<p>"react-dom": "18.x",</p>
<p>"@supabase/supabase-js": "^2.0.0",</p>
<p>"@supabase/ssr": "^0.3.0",</p>
<p>"drizzle-orm": "^0.30.0",</p>
<p>"postgres": "^3.0.0",</p>
<p>"@tanstack/react-query": "^5.0.0",</p>
<p>"react-hook-form": "^7.0.0",</p>
<p>"@hookform/resolvers": "^3.0.0",</p>
<p>"zod": "^3.0.0",</p>
<p>"recharts": "^2.0.0",</p>
<p>"date-fns": "^3.0.0",</p>
<p>"lucide-react": "latest",</p>
<p>"class-variance-authority": "^0.7.0",</p>
<p>"clsx": "^2.0.0",</p>
<p>"tailwind-merge": "^2.0.0"</p>
<p>},</p>
<p>"devDependencies": {</p>
<p>"typescript": "^5.0.0",</p>
<p>"@types/node": "^20.0.0",</p>
<p>"@types/react": "^18.0.0",</p>
<p>"@types/react-dom": "^18.0.0",</p>
<p>"tailwindcss": "^3.0.0",</p>
<p>"autoprefixer": "^10.0.0",</p>
<p>"postcss": "^8.0.0",</p>
<p>"drizzle-kit": "^0.20.0",</p>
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
<td><strong>06</strong></td>
<td><p><strong>環境変数と初期セットアップ</strong></p>
<p>Supabase プロジェクト作成から開発開始まで</p></td>
</tr>
</tbody>
</table>

**6-1. 必要な環境変数**

|                               |                                                 |                                                    |
|-------------------------------|-------------------------------------------------|----------------------------------------------------|
| **変数名**                    | **取得場所**                                    | **用途**                                           |
| NEXT_PUBLIC_SUPABASE_URL      | Supabase ダッシュボード \> Settings \> API      | Supabase プロジェクト URL（公開可）                |
| NEXT_PUBLIC_SUPABASE_ANON_KEY | Supabase ダッシュボード \> Settings \> API      | 匿名キー（公開可・RLS で保護）                     |
| SUPABASE_SERVICE_ROLE_KEY     | Supabase ダッシュボード \> Settings \> API      | 管理者キー（サーバーサイドのみ・絶対に公開しない） |
| DATABASE_URL                  | Supabase ダッシュボード \> Settings \> Database | Drizzle 用の接続文字列（Transaction mode）         |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>⚠️ SUPABASE_SERVICE_ROLE_KEY の取り扱い</strong></p>
<p>service_role キーは RLS をバイパスするため、サーバーサイド（API Routes・Server Components）のみで使用してください。</p>
<p>クライアントサイドの fetch や NEXT_PUBLIC_ プレフィックスを絶対につけないこと。</p></td>
</tr>
</tbody>
</table>

**6-2. .env.local テンプレート**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p># .env.local</p>
<p># ── Supabase（公開可・フロントでも使用）────────────────</p>
<p>NEXT_PUBLIC_SUPABASE_URL=https://xxxxxxxxxxxx.supabase.co</p>
<p>NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...</p>
<p># ── Supabase（サーバーサイド専用・絶対に公開しない）──────</p>
<p>SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...</p>
<p># ── Drizzle ORM 用 DB 接続（Transaction mode を使用）──</p>
<p>DATABASE_URL=postgresql://postgres.[ref]:[password]@aws-0-ap-northeast-1.pooler.supabase.com:6543/postgres?pgbouncer=true</p></td>
</tr>
</tbody>
</table>

**6-3. Supabase セットアップ手順**

|              |                                                             |                          |
|--------------|-------------------------------------------------------------|--------------------------|
| **ステップ** | **作業内容**                                                | **場所**                 |
| ①            | Supabase プロジェクト新規作成（リージョン：Northeast Asia） | supabase.com             |
| ②            | Authentication \> Providers \> Google を有効化              | Supabase ダッシュボード  |
| ③            | Google Cloud Console で OAuth クライアント ID 作成          | console.cloud.google.com |
| ④            | Google の Client ID / Secret を Supabase に登録             | Supabase Auth 設定       |
| ⑤            | 環境変数を .env.local に記述                                | ローカル                 |
| ⑥            | drizzle-kit migrate でテーブル作成                          | ターミナル               |
| ⑦            | Supabase SQL Editor で RLS ポリシーを設定                   | Supabase ダッシュボード  |

**6-4. Supabase クライアントの使い分け**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// ① ブラウザ用（'use client' コンポーネント内）</p>
<p>// src/lib/supabase/client.ts</p>
<p>import { createBrowserClient } from '@supabase/ssr'</p>
<p>export const createClient = () =&gt;</p>
<p>createBrowserClient(</p>
<p>process.env.NEXT_PUBLIC_SUPABASE_URL!,</p>
<p>process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!</p>
<p>)</p>
<p>// ② サーバー用（Server Components・API Routes 内）</p>
<p>// src/lib/supabase/server.ts</p>
<p>import { createServerClient } from '@supabase/ssr'</p>
<p>import { cookies } from 'next/headers'</p>
<p>export const createClient = () =&gt; {</p>
<p>const cookieStore = cookies()</p>
<p>return createServerClient(</p>
<p>process.env.NEXT_PUBLIC_SUPABASE_URL!,</p>
<p>process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,</p>
<p>{ cookies: { getAll: () =&gt; cookieStore.getAll(),</p>
<p>setAll: (c) =&gt; c.forEach(({name,value,options}) =&gt;</p>
<p>cookieStore.set(name,value,options)) } }</p>
<p>)</p>
<p>}</p>
<p>// ③ Drizzle（DB アクセス専用・サーバーサイドのみ）</p>
<p>// src/lib/db/index.ts</p>
<p>import { drizzle } from 'drizzle-orm/postgres-js'</p>
<p>import postgres from 'postgres'</p>
<p>import * as schema from './schema'</p>
<p>const client = postgres(process.env.DATABASE_URL!)</p>
<p>export const db = drizzle(client, { schema })</p></td>
</tr>
</tbody>
</table>

Time Tracker Pro 技術スタック選定書 v2.0 — 2026-03-12
