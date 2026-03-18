# Time Tracker Pro — CLAUDE.md v2.0

## プロジェクト概要

Next.js 14（App Router）+ Supabase 製の時間管理 Web アプリ。
**差別化：タスク開始前に見積もり時間を登録 → 超過アラート + 予実比較で「止め忘れ防止」と「見積もり精度の向上」を実現。**
AI 駆動 TDD（Claude Code）で構築するポートフォリオ作品。

---

## 技術スタック

| レイヤー | 技術 | 備考 |
|---|---|---|
| フレームワーク | Next.js 14（App Router） | Server Components デフォルト |
| 言語 | TypeScript 5.x（strict） | any 禁止 |
| スタイリング | Tailwind CSS + shadcn/ui | コピペ型UIライブラリ |
| BaaS | Supabase | Auth + PostgreSQL |
| ORM | Drizzle ORM | Supabase PostgreSQL に直接接続 |
| 状態管理 | TanStack Query v5 | サーバー状態のみ |
| フォーム | React Hook Form + Zod | zodResolver で連携 |
| グラフ | Recharts | BarChart / PieChart / LineChart |
| 日付 | date-fns v3 | フォーマット・週計算 |
| テスト（Unit） | Vitest + @testing-library/react | ドメインロジック中心 |
| テスト（E2E） | Playwright | ユーザーフロー検証 |
| パッケージ管理 | pnpm | |
| ホスティング | Vercel | Supabase と組み合わせ |

---

## ディレクトリ構成（必ず守ること）

```
src/
  types/
    index.ts             # Task / Category / TaskStats 等の型定義
    api.ts               # API リクエスト/レスポンス型
  lib/
    domain/              # ビジネスロジック（純粋関数・副作用なし）
      calcElapsedMinutes.ts
      shouldFireAlert.ts
      calcActualMinutes.ts
      calcAccuracyScore.ts
      calcTaskStats.ts
      validateTransition.ts
      __tests__/         # ドメインのユニットテスト
    db/
      index.ts           # Drizzle クライアント
      schema.ts          # Drizzle スキーマ定義
      queries/           # DB クエリ関数
        tasks.ts
        categories.ts
    supabase/
      client.ts          # ブラウザ用クライアント
      server.ts          # サーバー用クライアント
  app/
    api/
      tasks/
        route.ts                    # GET / POST
        [id]/
          route.ts                  # GET / PATCH / DELETE
          start/route.ts
          pause/route.ts
          resume/route.ts
          complete/route.ts
          alert/route.ts
      categories/
        route.ts
        [id]/route.ts
      reports/
        weekly/route.ts
        monthly/route.ts
    (auth)/
      signin/page.tsx
      auth/callback/route.ts        # Supabase OAuth コールバック
    (app)/
      layout.tsx                    # 認証済みレイアウト（サイドナビ等）
      dashboard/page.tsx
      tasks/new/page.tsx
      tasks/[id]/timer/page.tsx
      history/page.tsx
      reports/page.tsx
      settings/page.tsx
    layout.tsx                      # ルートレイアウト
    page.tsx                        # ランディング / リダイレクト
  components/
    ui/                             # shadcn/ui コンポーネント
    timer/
      TaskForm.tsx
      TimerDisplay.tsx
      AlertModal.tsx
    reports/
      WeeklyBarChart.tsx
      CategoryPieChart.tsx
      AccuracyLineChart.tsx
    layout/
      SideNav.tsx
      BottomNav.tsx
  middleware.ts                     # 認証チェック
drizzle/
  migrations/                       # 自動生成マイグレーションファイル
drizzle.config.ts
```

---

## ドメインモデル（型定義）

```typescript
// src/types/index.ts

export type TaskStatus = 'idle' | 'running' | 'paused' | 'done'

export interface Task {
  id: string
  userId: string
  categoryId: string
  title: string                  // 1〜100文字
  estimatedMinutes: number       // 1〜1440（分）
  actualMinutes: number | null   // 完了後にセット
  startedAt: Date | null
  endedAt: Date | null
  status: TaskStatus
  alertFiredAt: Date | null
  note: string | null
  createdAt: Date
}

export interface Category {
  id: string
  userId: string
  name: string    // 1〜30文字、userId 内でユニーク
  color: string   // #RRGGBB 形式
}

export interface TaskStats {
  totalTasks: number
  totalActual: number
  totalEstimated: number
  accuracyScore: number          // 合計actual ÷ 合計estimated（1.0 が完璧）
  avgOverrunMinutes: number      // 平均超過分（マイナスは余裕）
}
```

---

## ビジネスロジック仕様（テストの起点）

### calcElapsedMinutes(startedAt: Date, now: Date): number
- `Math.floor((now.getTime() - startedAt.getTime()) / 1000 / 60)`
- `startedAt > now` → `throw new Error('startedAt は now より過去である必要があります')`

### shouldFireAlert(task: Task, now: Date): boolean
- 発火条件：`elapsedMinutes >= estimatedMinutes` **かつ** `alertFiredAt === null` **かつ** `status === 'running'`
- 再通知なし（1回限り）
- `startedAt === null` → `false`

### calcActualMinutes(startedAt: Date, endedAt: Date): number
- `Math.round((endedAt.getTime() - startedAt.getTime()) / 1000 / 60)`
- 最小値 1（0分完了は 1 に補正）
- `endedAt < startedAt` → `throw new Error('endedAt は startedAt より後である必要があります')`

### calcAccuracyScore(estimated: number, actual: number): number
- `Number((actual / estimated).toFixed(2))`
- `estimated <= 0` → `throw new Error('estimated は 1 以上である必要があります')`
- `actual < 0` → `throw new Error('actual は 0 以上である必要があります')`

### calcTaskStats(tasks: Task[]): TaskStats
- 対象：`status === 'done'` かつ `actualMinutes !== null` のみ
- `accuracyScore` = 合計 actual ÷ 合計 estimated（小数点2桁）
- `avgOverrunMinutes` = `(actual - estimated)` の平均（整数に丸め）
- 空配列 → `{ totalTasks:0, totalActual:0, totalEstimated:0, accuracyScore:0, avgOverrunMinutes:0 }`

### validateTransition(current: TaskStatus, action: 'start'|'pause'|'resume'|'complete'): void
許可する遷移：`idle+start` / `running+pause` / `running+complete` / `paused+resume` / `paused+complete`
その他は `throw new Error('無効なステート遷移: ...')`

---

## Drizzle スキーマ

```typescript
// src/lib/db/schema.ts
import { pgTable, uuid, varchar, integer, timestamp, pgEnum, uniqueIndex, index } from 'drizzle-orm/pg-core'

export const taskStatusEnum = pgEnum('task_status', ['idle', 'running', 'paused', 'done'])

export const users = pgTable('users', {
  id:        uuid('id').primaryKey(),           // Supabase Auth の UUID と一致させる
  email:     varchar('email', { length: 255 }).notNull().unique(),
  name:      varchar('name', { length: 100 }),
  avatarUrl: varchar('avatar_url', { length: 500 }),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
})

export const categories = pgTable('categories', {
  id:        uuid('id').primaryKey().defaultRandom(),
  userId:    uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  name:      varchar('name', { length: 30 }).notNull(),
  color:     varchar('color', { length: 7 }).notNull(),   // #RRGGBB
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
}, (t) => ({
  uniqueUserName: uniqueIndex('categories_user_id_name_key').on(t.userId, t.name),
}))

export const tasks = pgTable('tasks', {
  id:               uuid('id').primaryKey().defaultRandom(),
  userId:           uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  categoryId:       uuid('category_id').notNull().references(() => categories.id),
  title:            varchar('title', { length: 100 }).notNull(),
  estimatedMinutes: integer('estimated_minutes').notNull(),
  actualMinutes:    integer('actual_minutes'),
  startedAt:        timestamp('started_at',     { withTimezone: true }),
  endedAt:          timestamp('ended_at',       { withTimezone: true }),
  status:           taskStatusEnum('status').default('idle').notNull(),
  alertFiredAt:     timestamp('alert_fired_at', { withTimezone: true }),
  note:             varchar('note', { length: 1000 }),
  createdAt:        timestamp('created_at',     { withTimezone: true }).defaultNow().notNull(),
}, (t) => ({
  idxUserStatus:    index('tasks_user_id_status_idx').on(t.userId, t.status),
  idxUserCreated:   index('tasks_user_id_created_at_idx').on(t.userId, t.createdAt),
  idxUserCategory:  index('tasks_user_id_category_id_idx').on(t.userId, t.categoryId),
}))
```

---

## バリデーション（Zod スキーマ）

```typescript
// src/lib/validations.ts
import { z } from 'zod'

export const createTaskSchema = z.object({
  title:            z.string().min(1, 'タスク名は必須です').max(100, '100文字以内で入力してください'),
  categoryId:       z.string().uuid('カテゴリを選択してください'),
  estimatedMinutes: z.number().int().min(1, '1分以上で設定してください').max(1440, '1440分以内で設定してください'),
  note:             z.string().max(1000).optional(),
})

export const createCategorySchema = z.object({
  name:  z.string().min(1, 'カテゴリ名は必須です').max(30, '30文字以内で入力してください'),
  color: z.string().regex(/^#[0-9A-Fa-f]{6}$/, 'カラーコードが不正です（例：#3B82F6）'),
})
```

---

## 認証フロー（Supabase Auth）

```
ユーザー → /signin → 「Google でログイン」
→ Supabase OAuth → Google 同意画面
→ /app/auth/callback（コールバック）
→ セッション確立 → /dashboard
```

**middleware.ts** で `/signin` と `/app/auth/callback` 以外の全ページを保護する。
API Routes では `supabase.auth.getUser()` で認証チェックし、`userId` はセッションから取得（クエリパラメータから取得しない）。

---

## API 共通仕様

- レスポンス形式：成功 `{ data: T }` / エラー `{ error: string }`
- ステータスコード：200 成功 / 201 作成 / 400 バリデーション / 401 未認証 / 403 権限なし / 404 未発見 / 409 競合
- 全エンドポイントで認証必須

---

## TDD ルール（必ず守ること）

1. **ビジネスロジックは `src/lib/domain/` に純粋関数として実装する**
2. **テストファイルを先に生成し、実装は `throw new Error('not implemented')` で空にする**
3. **`pnpm test` で RED を確認してから実装を書く**
4. **1関数 = 1テストファイル**
5. **エッジケース（0・null・負の数・空配列）を必ずテストする**
6. **リファクタ時はテストを壊さないこと**

---

## コーディングルール

- `any` 型の使用禁止（`unknown` を使う）
- 関数には必ず引数と返り値の型注釈をつける
- `src/lib/domain/` に副作用を持ち込まない（DB・fetch・Date.now() 直接呼び出し禁止）
- エラーは `throw new Error('メッセージ')` でスロー（null/undefined 返却禁止）
- Server Component をデフォルトとし、インタラクションがある箇所のみ `'use client'`
- DB クエリには必ず `userId` を条件に含め、他ユーザーのデータにアクセスしない

---

## 環境変数

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=      # サーバーサイド専用・公開禁止
DATABASE_URL=                   # Drizzle 用（Transaction mode）
```

---

## テストコマンド

```bash
pnpm test              # 全ユニットテスト
pnpm test:watch        # ウォッチモード
pnpm test:coverage     # カバレッジ（目標 90%+）
pnpm test:e2e          # E2E テスト
```
