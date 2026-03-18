**Time Tracker Pro**

Claude Code 開発仕様書

Next.js × Supabase × Drizzle ORM / v2.0 / 2026-03-12

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>📌 このドキュメントの使い方</strong></p>
<p>このドキュメントは Claude Code でアプリを構築するための実装仕様書です。</p>
<p>Phase 0 から順に各プロンプトをコピペして実行してください。</p>
<p>• CLAUDE.md をプロジェクトルートに配置した状態で使用してください</p>
<p>• 【】で囲まれた箇所のみ実際の値に置き換えてください</p>
<p>• Phase 1 のみ TDD サイクル（RED→GREEN→Refactor）を厳守してください</p></td>
</tr>
</tbody>
</table>

|           |                                |                  |
|-----------|--------------------------------|------------------|
| **Phase** | **内容**                       | **プロンプト数** |
| Phase 0   | プロジェクト初期セットアップ   | 5                |
| Phase 1   | 型定義 & ドメインロジック TDD  | 10               |
| Phase 2   | Drizzle スキーマ & DB クエリ層 | 4                |
| Phase 3   | Supabase Auth & 認証フロー     | 4                |
| Phase 4   | API Routes 実装                | 6                |
| Phase 5   | UI コンポーネント & ページ     | 8                |
| Phase 6   | レポート & グラフ              | 3                |
| Phase 7   | 仕上げ・品質チェック           | 4                |

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 86%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>0</strong></p></td>
<td><p><strong>プロジェクト初期セットアップ</strong></p>
<p>Next.js プロジェクト作成・依存関係・設定ファイル</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>⚡ Phase 0 は Claude Code を開く前にターミナルで手動実行</strong></p>
<p>プロジェクト作成とパッケージインストールはターミナルで行ってください。</p></td>
</tr>
</tbody>
</table>

**P0-1｜プロジェクト作成**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 ターミナルで実行（Claude Code への指示ではありません）</strong></td>
</tr>
<tr class="even">
<td><p># Next.js プロジェクト作成</p>
<p>pnpm create next-app@latest time-tracker-pro \</p>
<p>--typescript --tailwind --app --src-dir --import-alias '@/*'</p>
<p>cd time-tracker-pro</p>
<p># 本番依存</p>
<p>pnpm add @supabase/supabase-js @supabase/ssr \</p>
<p>drizzle-orm postgres \</p>
<p>@tanstack/react-query \</p>
<p>react-hook-form @hookform/resolvers zod \</p>
<p>recharts date-fns lucide-react \</p>
<p>class-variance-authority clsx tailwind-merge</p>
<p># 開発依存</p>
<p>pnpm add -D drizzle-kit \</p>
<p>vitest @vitejs/plugin-react \</p>
<p>@testing-library/react @testing-library/jest-dom \</p>
<p>@testing-library/user-event jsdom @vitest/coverage-v8 \</p>
<p>@playwright/test</p>
<p># shadcn/ui 初期化</p>
<p>pnpm dlx shadcn@latest init</p></td>
</tr>
</tbody>
</table>

**P0-2｜設定ファイル一式**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>以下の設定ファイルを作成してください。</p>
<p>① vitest.config.ts</p>
<p>・environment: jsdom</p>
<p>・setupFiles: ['@testing-library/jest-dom/vitest']</p>
<p>・include: ['src/**/*.test.ts', 'src/**/*.test.tsx']</p>
<p>・coverage.provider: 'v8'</p>
<p>② drizzle.config.ts</p>
<p>・dialect: 'postgresql'</p>
<p>・schema: './src/lib/db/schema.ts'</p>
<p>・out: './drizzle/migrations'</p>
<p>・dbCredentials.url: process.env.DATABASE_URL</p>
<p>③ .env.local.example（説明コメント付き）</p>
<p>NEXT_PUBLIC_SUPABASE_URL=</p>
<p>NEXT_PUBLIC_SUPABASE_ANON_KEY=</p>
<p>SUPABASE_SERVICE_ROLE_KEY= # サーバーサイド専用</p>
<p>DATABASE_URL= # Drizzle 用 Transaction mode URL</p>
<p>④ package.json の scripts に追加</p>
<p>test / test:watch / test:coverage / test:e2e</p>
<p>db:generate / db:migrate / db:studio</p>
<p>⑤ .gitignore に .env.local が含まれているか確認・追記</p></td>
</tr>
</tbody>
</table>

**P0-3｜Supabase クライアント**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>Supabase クライアントのユーティリティを作成してください。</p>
<p>① src/lib/supabase/client.ts — ブラウザ用</p>
<p>import { createBrowserClient } from '@supabase/ssr'</p>
<p>NEXT_PUBLIC_SUPABASE_URL / NEXT_PUBLIC_SUPABASE_ANON_KEY を使用</p>
<p>② src/lib/supabase/server.ts — サーバー用</p>
<p>import { createServerClient } from '@supabase/ssr'</p>
<p>import { cookies } from 'next/headers'</p>
<p>cookieStore.getAll() / setAll() で cookie を受け渡す</p>
<p>※ server.ts は Server Components・API Routes で使用します</p>
<p>※ client.ts は 'use client' コンポーネントで使用します</p></td>
</tr>
</tbody>
</table>

**P0-4｜Drizzle DB クライアント**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>Drizzle ORM のクライアントを作成してください。</p>
<p>src/lib/db/index.ts</p>
<p>import { drizzle } from 'drizzle-orm/postgres-js'</p>
<p>import postgres from 'postgres'</p>
<p>import * as schema from './schema'</p>
<p>const client = postgres(process.env.DATABASE_URL!)</p>
<p>export const db = drizzle(client, { schema })</p>
<p>※ このファイルはサーバーサイド（API Routes・Server Components）のみで使用します</p>
<p>※ 'use client' コンポーネントから import しないでください</p></td>
</tr>
</tbody>
</table>

**P0-5｜shadcn/ui 基本コンポーネント追加**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 ターミナルで実行</strong></td>
</tr>
<tr class="even">
<td><p>pnpm dlx shadcn@latest add button</p>
<p>pnpm dlx shadcn@latest add input</p>
<p>pnpm dlx shadcn@latest add label</p>
<p>pnpm dlx shadcn@latest add select</p>
<p>pnpm dlx shadcn@latest add textarea</p>
<p>pnpm dlx shadcn@latest add dialog</p>
<p>pnpm dlx shadcn@latest add card</p>
<p>pnpm dlx shadcn@latest add badge</p>
<p>pnpm dlx shadcn@latest add progress</p>
<p>pnpm dlx shadcn@latest add skeleton</p>
<p>pnpm dlx shadcn@latest add toast</p>
<p>pnpm dlx shadcn@latest add dropdown-menu</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 86%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>1</strong></p></td>
<td><p><strong>型定義 &amp; ドメインロジック TDD</strong></p>
<p>純粋関数を RED → GREEN → Refactor で実装</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🔄 TDD サイクルを必ず守ってください</strong></p>
<p>① テスト生成プロンプトを実行</p>
<p>② pnpm test で RED（FAIL）を確認</p>
<p>③ 実装プロンプトを実行</p>
<p>④ pnpm test で GREEN（PASS）を確認</p>
<p>この順番を守ることが AI 駆動 TDD の肝です。飛ばさないでください。</p></td>
</tr>
</tbody>
</table>

**P1-1｜型定義ファイルの作成**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/types/index.ts を作成してください。</p>
<p>以下の型をすべて export してください：</p>
<p>type TaskStatus = 'idle' | 'running' | 'paused' | 'done'</p>
<p>interface Task {</p>
<p>id: string</p>
<p>userId: string</p>
<p>categoryId: string</p>
<p>title: string // 1〜100文字</p>
<p>estimatedMinutes: number // 1〜1440</p>
<p>actualMinutes: number | null</p>
<p>startedAt: Date | null</p>
<p>endedAt: Date | null</p>
<p>status: TaskStatus</p>
<p>alertFiredAt: Date | null</p>
<p>note: string | null</p>
<p>createdAt: Date</p>
<p>}</p>
<p>interface Category { id, userId, name, color, createdAt }</p>
<p>interface TaskStats {</p>
<p>totalTasks: number</p>
<p>totalActual: number</p>
<p>totalEstimated: number</p>
<p>accuracyScore: number</p>
<p>avgOverrunMinutes: number</p>
<p>}</p></td>
</tr>
</tbody>
</table>

**P1-2｜calcElapsedMinutes — テスト（RED）**

**🔴 RED テストを先に書く**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>以下の 2 ファイルを作成してください。</p>
<p>① src/lib/domain/calcElapsedMinutes.ts</p>
<p>中身は空のエクスポートのみ：</p>
<p>export function calcElapsedMinutes(startedAt: Date, now: Date): number {</p>
<p>throw new Error('not implemented')</p>
<p>}</p>
<p>② src/lib/domain/__tests__/calcElapsedMinutes.test.ts</p>
<p>以下のテストケースをすべて網羅してください：</p>
<p>・0秒経過 → 0</p>
<p>・30秒経過 → 0（切り捨て）</p>
<p>・59秒経過 → 0（切り捨て）</p>
<p>・60秒経過 → 1</p>
<p>・90分経過 → 90</p>
<p>・startedAt &gt; now → Error をスロー</p>
<p>作成後 pnpm test を実行し、全テスト FAIL（RED）を確認してください。</p></td>
</tr>
</tbody>
</table>

**P1-3｜calcElapsedMinutes — 実装（GREEN）**

**🟢 GREEN テストを通す最小実装**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/lib/domain/calcElapsedMinutes.ts を実装してください。</p>
<p>src/lib/domain/__tests__/calcElapsedMinutes.test.ts の</p>
<p>全テストが通るように最小限の実装を書いてください。</p>
<p>実装後 pnpm test で全テスト PASS（GREEN）を確認してください。</p></td>
</tr>
</tbody>
</table>

**P1-4｜shouldFireAlert — テスト（RED）& 実装（GREEN）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>shouldFireAlert を TDD で実装してください。</p>
<p>シグネチャ：</p>
<p>shouldFireAlert(task: Task, now: Date): boolean</p>
<p>仕様：</p>
<p>発火条件：elapsedMinutes &gt;= estimatedMinutes</p>
<p>かつ alertFiredAt === null</p>
<p>かつ status === 'running'</p>
<p>上記すべてを満たす場合のみ true</p>
<p>startedAt === null の場合は false</p>
<p>テストケース（すべて網羅）：</p>
<p>・経過60分・estimated60・alertFiredAt=null・running → true</p>
<p>・経過61分・estimated60・alertFiredAt=null・running → true</p>
<p>・経過59分・estimated60・alertFiredAt=null・running → false</p>
<p>・経過61分・alertFiredAt に日時あり → false</p>
<p>・status='paused' → false</p>
<p>・status='done' → false</p>
<p>・startedAt=null → false</p>
<p>手順：①テスト生成 → ② RED確認 → ③実装 → ④ GREEN確認</p></td>
</tr>
</tbody>
</table>

**P1-5｜calcActualMinutes — テスト & 実装**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>calcActualMinutes を TDD で実装してください。</p>
<p>シグネチャ：</p>
<p>calcActualMinutes(startedAt: Date, endedAt: Date): number</p>
<p>仕様：</p>
<p>Math.round((endedAt - startedAt) / 1000 / 60)</p>
<p>最小値は 1（0分完了は 1 に補正）</p>
<p>endedAt &lt; startedAt → Error をスロー</p>
<p>テストケース：</p>
<p>・30秒 → 1（最小値補正）</p>
<p>・29分30秒 → 30（四捨五入）</p>
<p>・30分 → 30</p>
<p>・90分 → 90</p>
<p>・endedAt &lt; startedAt → Error</p>
<p>手順：①テスト → ② RED → ③実装 → ④ GREEN</p></td>
</tr>
</tbody>
</table>

**P1-6｜calcAccuracyScore — テスト & 実装**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>calcAccuracyScore を TDD で実装してください。</p>
<p>シグネチャ：</p>
<p>calcAccuracyScore(estimated: number, actual: number): number</p>
<p>仕様：</p>
<p>Number((actual / estimated).toFixed(2))</p>
<p>estimated &lt;= 0 → Error</p>
<p>actual &lt; 0 → Error</p>
<p>テストケース：</p>
<p>・(60, 60) → 1.00</p>
<p>・(60, 30) → 0.50</p>
<p>・(60, 90) → 1.50</p>
<p>・(480, 600) → 1.25</p>
<p>・estimated=0 → Error</p>
<p>・estimated=-1 → Error</p>
<p>・actual=-1 → Error</p>
<p>手順：①テスト → ② RED → ③実装 → ④ GREEN</p></td>
</tr>
</tbody>
</table>

**P1-7｜calcTaskStats — テスト & 実装**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>calcTaskStats を TDD で実装してください。</p>
<p>シグネチャ：</p>
<p>calcTaskStats(tasks: Task[]): TaskStats</p>
<p>仕様：</p>
<p>対象：status==='done' かつ actualMinutes !== null のみ</p>
<p>accuracyScore = 合計actual ÷ 合計estimated（toFixed(2)）</p>
<p>avgOverrunMinutes = (actual-estimated) の平均（Math.round）</p>
<p>空配列 → { totalTasks:0, totalActual:0, totalEstimated:0, accuracyScore:0, avgOverrunMinutes:0 }</p>
<p>テストケース：</p>
<p>・done 1件（60→60）→ accuracyScore:1.00, avgOverrun:0</p>
<p>・done 1件（60→90）→ accuracyScore:1.50, avgOverrun:+30</p>
<p>・done 3件混在 → 合計で計算</p>
<p>・running を含む → done のみで計算</p>
<p>・空配列 → 全0</p>
<p>手順：①テスト → ② RED → ③実装 → ④ GREEN</p></td>
</tr>
</tbody>
</table>

**P1-8｜validateTransition — テスト & 実装**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>validateTransition を TDD で実装してください。</p>
<p>シグネチャ：</p>
<p>validateTransition(</p>
<p>current: TaskStatus,</p>
<p>action: 'start' | 'pause' | 'resume' | 'complete'</p>
<p>): void // 無効な遷移は Error をスロー</p>
<p>許可する遷移：</p>
<p>idle + start → OK</p>
<p>running + pause → OK</p>
<p>running + complete → OK</p>
<p>paused + resume → OK</p>
<p>paused + complete → OK</p>
<p>禁止する遷移（すべて Error）：</p>
<p>done + any → Error</p>
<p>idle + pause → Error</p>
<p>idle + complete → Error</p>
<p>running + start → Error</p>
<p>paused + start → Error</p>
<p>手順：①テスト → ② RED → ③実装 → ④ GREEN</p></td>
</tr>
</tbody>
</table>

**P1-9｜Zod バリデーションスキーマ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/lib/validations.ts を作成してください。</p>
<p>① createTaskSchema</p>
<p>title: 1〜100文字・必須</p>
<p>categoryId: UUID 形式・必須</p>
<p>estimatedMinutes: 整数・1〜1440</p>
<p>note: 1000文字以内・任意</p>
<p>② updateTaskSchema（すべて optional）</p>
<p>title / estimatedMinutes / note</p>
<p>③ createCategorySchema</p>
<p>name: 1〜30文字・必須</p>
<p>color: #RRGGBB 形式（正規表現で検証）</p>
<p>④ updateCategorySchema（すべて optional）</p>
<p>name / color</p>
<p>各スキーマの型も export してください：</p>
<p>export type CreateTaskInput = z.infer&lt;typeof createTaskSchema&gt;</p></td>
</tr>
</tbody>
</table>

**P1-10｜ドメインロジック リファクタ & カバレッジ確認**

**🔵 REFACTOR 品質を上げる**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/lib/domain/ 配下の全ファイルをリファクタしてください。</p>
<p>確認・改善項目：</p>
<p>① any 型が使われていないか確認・修正</p>
<p>② エラーメッセージの文言を統一</p>
<p>③ 各関数に JSDoc コメントを追加（@param・@returns・@throws）</p>
<p>④ 重複しているロジックがあれば共通関数に抽出</p>
<p>リファクタ後に pnpm test:coverage を実行し、</p>
<p>src/lib/domain/ のカバレッジが 90% 以上であることを確認。</p>
<p>不足している場合はテストを追加してください。</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 86%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>2</strong></p></td>
<td><p><strong>Drizzle スキーマ &amp; DB クエリ層</strong></p>
<p>スキーマ定義・マイグレーション・クエリ関数</p></td>
</tr>
</tbody>
</table>

**P2-1｜Drizzle スキーマ定義**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/lib/db/schema.ts を作成してください。</p>
<p>CLAUDE.md の「Drizzle スキーマ」セクションに記載の</p>
<p>完全なスキーマをそのまま実装してください。</p>
<p>含めるテーブル：</p>
<p>① users（Supabase Auth の UUID と合わせる）</p>
<p>② categories（uniqueIndex: userId + name）</p>
<p>③ tasks（taskStatusEnum + 3つのインデックス）</p>
<p>pgEnum・uniqueIndex・index をすべて正しく設定してください。</p>
<p>実装後に npx tsc --noEmit でコンパイルエラーがないか確認してください。</p></td>
</tr>
</tbody>
</table>

**P2-2｜マイグレーション & Supabase RLS 設定**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>以下を順番に実行してください。</p>
<p>① pnpm db:generate</p>
<p>drizzle/migrations/ にマイグレーションファイルが生成されることを確認</p>
<p>② pnpm db:migrate</p>
<p>Supabase DB にテーブルが作成されることを確認</p>
<p>③ Supabase ダッシュボードの SQL Editor で以下の RLS ポリシーを設定するための</p>
<p>SQL ファイルを supabase/rls.sql として作成してください：</p>
<p>全テーブルで RLS を有効化し、</p>
<p>SELECT / INSERT / UPDATE / DELETE すべてに</p>
<p>auth.uid() = user_id の条件を設定する</p>
<p>（users テーブルは auth.uid() = id）</p></td>
</tr>
</tbody>
</table>

**P2-3｜タスク DB クエリ関数**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/lib/db/queries/tasks.ts を作成してください。</p>
<p>以下の非同期関数をすべて実装してください：</p>
<p>createTask(userId: string, data: CreateTaskInput): Promise&lt;Task&gt;</p>
<p>getTaskById(id: string, userId: string): Promise&lt;Task | null&gt;</p>
<p>updateTask(id: string, userId: string, data: Partial&lt;Task&gt;): Promise&lt;Task&gt;</p>
<p>getUserTasks(userId: string, filters?: {</p>
<p>status?: TaskStatus</p>
<p>categoryId?: string</p>
<p>from?: Date</p>
<p>to?: Date</p>
<p>limit?: number</p>
<p>offset?: number</p>
<p>}): Promise&lt;{ tasks: Task[]; total: number }&gt;</p>
<p>deleteTask(id: string, userId: string): Promise&lt;void&gt;</p>
<p>すべての関数で userId による where 条件を必須にしてください。</p>
<p>他ユーザーのデータには絶対にアクセスしないこと。</p></td>
</tr>
</tbody>
</table>

**P2-4｜カテゴリ DB クエリ関数**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/lib/db/queries/categories.ts を作成してください。</p>
<p>getUserCategories(userId: string): Promise&lt;Category[]&gt;</p>
<p>createCategory(userId: string, data: CreateCategoryInput): Promise&lt;Category&gt;</p>
<p>・name の重複チェック（userId + name のユニーク制約）</p>
<p>・重複時は Error をスロー</p>
<p>updateCategory(id: string, userId: string, data: UpdateCategoryInput): Promise&lt;Category&gt;</p>
<p>deleteCategory(id: string, userId: string): Promise&lt;void&gt;</p>
<p>・紐づくタスクが存在する場合は Error をスロー</p>
<p>・Error に taskCount を含めること</p>
<p>・例：throw new Error(`このカテゴリには ${count} 件のタスクがあります`)</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 86%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>3</strong></p></td>
<td><p><strong>Supabase Auth &amp; 認証フロー</strong></p>
<p>Google OAuth・セッション管理・ルート保護</p></td>
</tr>
</tbody>
</table>

**P3-1｜Supabase Auth 設定（ダッシュボード側）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🔧 Supabase ダッシュボードで手動設定が必要</strong></p>
<p>① Supabase ダッシュボード &gt; Authentication &gt; Providers &gt; Google を有効化</p>
<p>② Google Cloud Console で OAuth 2.0 クライアントを作成</p>
<p>承認済みリダイレクト URI：https://[project].supabase.co/auth/v1/callback</p>
<p>③ Google の Client ID / Secret を Supabase に登録</p>
<p>④ .env.local に環境変数を記入</p></td>
</tr>
</tbody>
</table>

**P3-2｜認証コールバック & サインインページ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>以下のファイルを作成してください。</p>
<p>① src/app/(auth)/signin/page.tsx</p>
<p>Server Component</p>
<p>・「Time Tracker Pro」のロゴ・タイトル</p>
<p>・「Google でログイン」ボタン（クリックで Supabase Google OAuth を起動）</p>
<p>・ボタンの onClick: supabase.auth.signInWithOAuth({</p>
<p>provider: 'google',</p>
<p>options: { redirectTo: `${origin}/auth/callback` }</p>
<p>})</p>
<p>・シンプルで清潔なデザイン（shadcn/ui の Card + Button を使用）</p>
<p>② src/app/auth/callback/route.ts</p>
<p>・URL の code パラメータを取得</p>
<p>・supabase.auth.exchangeCodeForSession(code) を実行</p>
<p>・成功: /dashboard にリダイレクト</p>
<p>・失敗: /signin?error=auth_error にリダイレクト</p>
<p>・users テーブルに upsert（新規ユーザーの初回登録）</p></td>
</tr>
</tbody>
</table>

**P3-3｜middleware.ts（ルート保護）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/middleware.ts を作成してください。</p>
<p>保護対象：/ 以下のすべてのルート</p>
<p>例外（認証不要）：</p>
<p>・/signin</p>
<p>・/auth/callback</p>
<p>・/_next/static / /_next/image / /favicon.ico</p>
<p>ロジック：</p>
<p>supabase.auth.getUser() でセッション確認</p>
<p>未認証 → /signin にリダイレクト</p>
<p>認証済み → そのまま通す</p>
<p>Supabase SSR の updateSession を使ってセッションを更新すること</p>
<p>（@supabase/ssr のドキュメントに従う）</p>
<p>export const config = {</p>
<p>matcher: ['/((?!_next/static|_next/image|favicon.ico).*)']</p>
<p>}</p></td>
</tr>
</tbody>
</table>

**P3-4｜認証ユーティリティ & サインアウト**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>認証まわりのユーティリティを作成してください。</p>
<p>① src/lib/auth.ts</p>
<p>getCurrentUser(): Promise&lt;User | null&gt;</p>
<p>server.ts の Supabase クライアントで getUser() を実行</p>
<p>未認証なら null を返す</p>
<p>requireAuth(): Promise&lt;User&gt;</p>
<p>getCurrentUser() を呼び、null なら Error をスロー</p>
<p>API Routes で使用する</p>
<p>② src/components/layout/SignOutButton.tsx</p>
<p>'use client' コンポーネント</p>
<p>・クリック → supabase.auth.signOut() → /signin にリダイレクト</p>
<p>・shadcn/ui の Button（variant='ghost'）を使用</p>
<p>・「ログアウト」テキスト + LogOut アイコン（lucide-react）</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 86%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>4</strong></p></td>
<td><p><strong>API Routes 実装</strong></p>
<p>全エンドポイントの実装</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🔐 全 API Route 共通の認証チェック</strong></p>
<p>全エンドポイントの最初に以下を実行してください：</p>
<p>const user = await requireAuth()</p>
<p>const userId = user.id</p>
<p>userId はセッションから取得すること。</p>
<p>クエリパラメータや body から取得しないこと（なりすまし防止）。</p></td>
</tr>
</tbody>
</table>

**P4-1｜タスク CRUD API**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>タスクの CRUD API Routes を実装してください。</p>
<p>① src/app/api/tasks/route.ts</p>
<p>GET ?status=&amp;categoryId=&amp;from=&amp;to=&amp;page=&amp;limit=</p>
<p>POST { title, categoryId, estimatedMinutes, note? }</p>
<p>バリデーション：createTaskSchema を使用</p>
<p>201 で作成した TaskResponse を返す</p>
<p>② src/app/api/tasks/[id]/route.ts</p>
<p>GET → TaskResponse 返却（自分のタスクのみ）</p>
<p>PATCH { title?, estimatedMinutes?, note? }</p>
<p>done ステータスは更新不可 → 400</p>
<p>DELETE → done ステータスは削除不可 → 400</p>
<p>レスポンス型：</p>
<p>成功: { data: TaskResponse | TaskResponse[] }</p>
<p>エラー: { error: string }</p>
<p>TaskResponse には category { id, name, color } を含めること</p></td>
</tr>
</tbody>
</table>

**P4-2｜タイマー操作 API**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>タイマー操作の API Routes を実装してください。</p>
<p>各ファイルで validateTransition を使ってステート遷移を検証してください。</p>
<p>① POST /api/tasks/[id]/start</p>
<p>validateTransition(task.status, 'start')</p>
<p>status → running / startedAt → 現在時刻</p>
<p>② POST /api/tasks/[id]/pause</p>
<p>validateTransition(task.status, 'pause')</p>
<p>status → paused</p>
<p>③ POST /api/tasks/[id]/resume</p>
<p>validateTransition(task.status, 'resume')</p>
<p>status → running</p>
<p>④ POST /api/tasks/[id]/complete</p>
<p>validateTransition(task.status, 'complete')</p>
<p>status → done</p>
<p>endedAt → 現在時刻</p>
<p>actualMinutes → calcActualMinutes(startedAt, endedAt)</p>
<p>⑤ POST /api/tasks/[id]/alert</p>
<p>alertFiredAt が既にある → 400（{ error: '既にアラートが発火済みです' }）</p>
<p>alertFiredAt → 現在時刻をセット</p>
<p>全エンドポイントで 200: { data: TaskResponse } を返す</p></td>
</tr>
</tbody>
</table>

**P4-3｜カテゴリ API**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>カテゴリの API Routes を実装してください。</p>
<p>① src/app/api/categories/route.ts</p>
<p>GET → ユーザーのカテゴリ一覧（タスク件数付き）</p>
<p>POST { name, color }</p>
<p>createCategorySchema でバリデーション</p>
<p>名前重複 → 409 Conflict</p>
<p>② src/app/api/categories/[id]/route.ts</p>
<p>PATCH { name?, color? }</p>
<p>DELETE → タスクが紐づいている場合 409</p>
<p>{ error: 'このカテゴリには X 件のタスクがあります', taskCount: X }</p></td>
</tr>
</tbody>
</table>

**P4-4｜週次レポート API**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/app/api/reports/weekly/route.ts を実装してください。</p>
<p>GET /api/reports/weekly?date=2026-03-12</p>
<p>処理：</p>
<p>① date を含む週（月〜日）の期間を date-fns で計算</p>
<p>② 期間内の完了タスクを取得</p>
<p>③ calcTaskStats で全体集計</p>
<p>④ カテゴリ別に集計</p>
<p>⑤ 曜日別に集計（7件）</p>
<p>レスポンス { data: {</p>
<p>period: { from: string, to: string },</p>
<p>stats: TaskStats,</p>
<p>byCategory: { id, name, color, totalActualMinutes, accuracyScore }[],</p>
<p>dailySummary: { date, totalActualMinutes, taskCount }[] // 7件</p>
<p>}}</p></td>
</tr>
</tbody>
</table>

**P4-5｜月次レポート API**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/app/api/reports/monthly/route.ts を実装してください。</p>
<p>GET /api/reports/monthly?year=2026&amp;month=3</p>
<p>レスポンス { data: {</p>
<p>period: { from: string, to: string },</p>
<p>stats: TaskStats,</p>
<p>byCategory: 週次と同形式,</p>
<p>weeklySummary: {</p>
<p>weekNumber: number,</p>
<p>from: string,</p>
<p>to: string,</p>
<p>totalActualMinutes: number,</p>
<p>accuracyScore: number</p>
<p>}[]</p>
<p>}}</p></td>
</tr>
</tbody>
</table>

**P4-6｜TanStack Query フック**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/hooks/ に TanStack Query の カスタムフックを作成してください。</p>
<p>① useTasks(filters?) — タスク一覧</p>
<p>② useTask(id) — タスク詳細（タイマー画面で使用）</p>
<p>refetchInterval: 1000（1秒ごとに再フェッチ）</p>
<p>staleTime: 0</p>
<p>③ useCategories() — カテゴリ一覧</p>
<p>④ useWeeklyReport(date) — 週次レポート</p>
<p>⑤ useMonthlyReport(year, month) — 月次レポート</p>
<p>ミューテーション系：</p>
<p>⑥ useStartTask() — タイマー開始</p>
<p>⑦ usePauseTask() — 一時停止</p>
<p>⑧ useResumeTask() — 再開</p>
<p>⑨ useCompleteTask() — 完了</p>
<p>⑩ useFireAlert() — アラート記録</p>
<p>成功後 useTask のキャッシュを invalidate すること</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 86%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>5</strong></p></td>
<td><p><strong>UI コンポーネント &amp; ページ</strong></p>
<p>レイアウト・フォーム・タイマー・各ページ</p></td>
</tr>
</tbody>
</table>

**P5-1｜レイアウト（ナビゲーション）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>アプリのレイアウトを実装してください。</p>
<p>① src/components/layout/SideNav.tsx</p>
<p>・デスクトップ（md 以上）：固定左サイドバー（幅 240px）</p>
<p>・ナビ項目：ダッシュボード / タスク開始 / 履歴 / レポート / 設定</p>
<p>・アクティブなリンクをハイライト（usePathname で判定）</p>
<p>・下部に SignOutButton</p>
<p>・lucide-react のアイコンを各項目に使用</p>
<p>② src/components/layout/BottomNav.tsx</p>
<p>・モバイル（md 未満）：画面下部固定ナビ</p>
<p>・同じ 5 項目をアイコン + テキストで表示</p>
<p>③ src/app/(app)/layout.tsx</p>
<p>・getCurrentUser() でセッション取得</p>
<p>・SideNav + BottomNav + &lt;main&gt; を含む</p>
<p>・TanStack Query の QueryClientProvider をここで設定</p></td>
</tr>
</tbody>
</table>

**P5-2｜タスク作成フォーム**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/components/timer/TaskForm.tsx と</p>
<p>src/app/(app)/tasks/new/page.tsx を実装してください。</p>
<p>フォーム入力項目：</p>
<p>① タスク名（Input・必須・100文字制限・文字カウンタ付き）</p>
<p>② カテゴリ（Select・useCategories() で取得）</p>
<p>・「+ 新規カテゴリ」オプションでインラインダイアログを開く</p>
<p>③ 見積もり時間</p>
<p>プリセットボタン：15分 / 30分 / 45分 / 1時間 / 1.5時間 / 2時間</p>
<p>「カスタム」選択時は数値入力 Input を表示</p>
<p>④ メモ（Textarea・任意・1000文字制限）</p>
<p>バリデーション：createTaskSchema + zodResolver</p>
<p>送信処理：</p>
<p>POST /api/tasks → POST /api/tasks/[id]/start</p>
<p>→ /tasks/[id]/timer にリダイレクト</p></td>
</tr>
</tbody>
</table>

**P5-3｜タイマー表示コンポーネント**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>'use client' で src/components/timer/TimerDisplay.tsx を実装してください。</p>
<p>Props: { taskId: string }</p>
<p>表示要素：</p>
<p>① タスク名・カテゴリバッジ（色付き）</p>
<p>② 経過時間：HH:MM:SS（useTask で1秒ごとに更新）</p>
<p>calcElapsedMinutes でカウントアップ</p>
<p>③ プログレスバー（shadcn/ui の Progress）</p>
<p>value = Math.min((elapsed / estimated) * 100, 100)</p>
<p>100% 超過時: バーを赤（bg-red-500）に変更</p>
<p>④ 見積もり時間 / 残り時間（超過時は「超過 +X分」赤文字）</p>
<p>操作ボタン（useStartTask / usePauseTask 等を使用）：</p>
<p>・running → 「一時停止」「完了」</p>
<p>・paused → 「再開」「完了」</p>
<p>・done → 「完了しました」表示 → /history にリンク</p>
<p>アラートロジック：</p>
<p>useEffect で 1 秒ごとに shouldFireAlert を評価</p>
<p>true になったら AlertModal を表示 + useFireAlert() を呼ぶ</p></td>
</tr>
</tbody>
</table>

**P5-4｜アラートモーダル**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/components/timer/AlertModal.tsx を実装してください。</p>
<p>shadcn/ui の Dialog を使用してください。</p>
<p>Props: { isOpen: boolean; onClose: () =&gt; void; task: TaskResponse }</p>
<p>表示内容：</p>
<p>・⏰ アイコン（大）</p>
<p>・「見積もり時間に達しました」（タイトル）</p>
<p>・タスク名</p>
<p>・「見積もり：X分 ／ 経過：Y分」</p>
<p>・「まだ作業中ですか？」</p>
<p>・「了解・続ける」ボタン（1つのみ）</p>
<p>重要な制約：</p>
<p>・ESC キーで閉じない（onEscapeKeyDown: e =&gt; e.preventDefault()）</p>
<p>・backdrop クリックで閉じない（onInteractOutside: e =&gt; e.preventDefault()）</p>
<p>・オレンジ系のカラーリング</p></td>
</tr>
</tbody>
</table>

**P5-5｜ダッシュボードページ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/app/(app)/dashboard/page.tsx を実装してください。</p>
<p>Server Component として実装し、データはクライアントコンポーネントで取得。</p>
<p>表示セクション（上から）：</p>
<p>① 今日のサマリカード（3枚横並び）</p>
<p>・合計作業時間 / 完了タスク数 / 今週の精度スコア</p>
<p>・useWeeklyReport(today) から算出</p>
<p>② 実行中のタスクカード（running タスクがある場合のみ表示）</p>
<p>・タスク名・カテゴリ・経過時間</p>
<p>・「タイマーに戻る →」リンク</p>
<p>・useTasks({ status: 'running' }) で取得</p>
<p>③ 最近のタスク一覧（直近 5 件・done のみ）</p>
<p>・タスク名 / カテゴリ / 所要時間 / 精度スコア（色付きバッジ）</p>
<p>④ 「新しいタスクを開始する」ボタン → /tasks/new</p></td>
</tr>
</tbody>
</table>

**P5-6｜タスク履歴ページ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/app/(app)/history/page.tsx を実装してください。</p>
<p>機能：</p>
<p>① フィルタバー</p>
<p>・カテゴリ（Select）</p>
<p>・期間：今週 / 今月 / 全期間 / カスタム（DatePicker）</p>
<p>・フィルタ値は URL クエリに反映（useSearchParams）</p>
<p>② タスク一覧テーブル</p>
<p>列：日付 / タスク名 / カテゴリ / 見積もり / 実績 / 精度スコア</p>
<p>精度スコアのバッジ色分け：</p>
<p>0.8未満 → blue（余裕あり）</p>
<p>0.8〜1.2 → green（良好）</p>
<p>1.2〜1.5 → yellow（やや超過）</p>
<p>1.5以上 → red（大幅超過）</p>
<p>③ ページネーション（20件ずつ・shadcn/ui で実装）</p>
<p>④ CSV エクスポートボタン</p>
<p>現在表示中のデータをダウンロード</p>
<p>ファイル名：time-tracker_YYYY-MM-DD.csv</p></td>
</tr>
</tbody>
</table>

**P5-7｜設定ページ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/app/(app)/settings/page.tsx を実装してください。</p>
<p>① カテゴリ管理セクション</p>
<p>・カテゴリ一覧（色スウォッチ + 名前 + タスク件数）</p>
<p>・追加ボタン → Dialog でフォーム表示</p>
<p>・編集ボタン → 同 Dialog（name / color を編集）</p>
<p>・削除ボタン → 確認ダイアログ</p>
<p>タスクが紐づいている場合は「X件のタスクが紐づいています」と警告</p>
<p>② カラーピッカー（カテゴリ作成・編集フォーム内）</p>
<p>・プリセット 10 色のボタン</p>
<p>・HEX 直接入力フィールド</p>
<p>・リアルタイムプレビュー</p>
<p>③ アカウントセクション</p>
<p>・Google アカウントの avatar / name / email 表示</p>
<p>・SignOutButton</p></td>
</tr>
</tbody>
</table>

**P5-8｜エラー・ローディング UI**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>以下のファイルを作成してください。</p>
<p>① src/app/error.tsx（グローバルエラーバウンダリ）</p>
<p>・「エラーが発生しました」メッセージ</p>
<p>・「再試行」ボタン（reset() を呼ぶ）</p>
<p>・「ダッシュボードに戻る」リンク</p>
<p>② src/app/(app)/dashboard/loading.tsx</p>
<p>・shadcn/ui の Skeleton でカードのスケルトン</p>
<p>③ src/app/(app)/history/loading.tsx</p>
<p>・テーブル行のスケルトン（5行分）</p>
<p>④ src/app/(app)/reports/loading.tsx</p>
<p>・グラフエリアのスケルトン</p>
<p>⑤ src/components/ui/EmptyState.tsx</p>
<p>・タスクなし等の空状態コンポーネント</p>
<p>Props: { icon, title, description, action? }</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 86%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>6</strong></p></td>
<td><p><strong>レポート &amp; グラフ</strong></p>
<p>Recharts によるデータ可視化</p></td>
</tr>
</tbody>
</table>

**P6-1｜週次レポートページ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/app/(app)/reports/page.tsx と</p>
<p>グラフコンポーネントを実装してください。</p>
<p>① src/components/reports/WeeklyBarChart.tsx（'use client'）</p>
<p>Recharts BarChart</p>
<p>X軸：曜日（月〜日）</p>
<p>Y軸：作業時間（時間表示）</p>
<p>Bar 2本：見積もり（薄いブルー）/ 実績（ブルー）を並列</p>
<p>Tooltip に「見積もり：X分 / 実績：Y分」表示</p>
<p>② src/components/reports/CategoryPieChart.tsx（'use client'）</p>
<p>Recharts PieChart</p>
<p>カテゴリの color プロパティをスライス色に使用</p>
<p>Legend + Tooltip 付き</p>
<p>③ src/components/reports/StatsSummaryCards.tsx</p>
<p>3枚のカード：合計時間 / 精度スコア / 平均超過時間</p>
<p>④ src/app/(app)/reports/page.tsx</p>
<p>週次 ↔︎ 月次 タブ切り替え（shadcn/ui Tabs）</p>
<p>週の前後ナビゲーションボタン</p>
<p>上記コンポーネントを組み合わせる</p></td>
</tr>
</tbody>
</table>

**P6-2｜月次レポート & 精度推移グラフ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>月次レポートに以下を追加してください。</p>
<p>① src/components/reports/AccuracyLineChart.tsx（'use client'）</p>
<p>Recharts LineChart</p>
<p>X軸：週番号</p>
<p>Y軸：精度スコア（0〜2.0）</p>
<p>1.0 の位置に点線の ReferenceLine（「目標」ラベル付き）</p>
<p>データポイントの色：1.0 以下=green / 1.0超=red</p>
<p>② カテゴリ別精度テーブル</p>
<p>カテゴリ名 / 合計実績 / 精度スコア / 先月比（↑↓矢印）</p>
<p>③ 月ナビゲーション（前月・次月ボタン）</p>
<p>URL クエリ ?year=&amp;month= に反映</p></td>
</tr>
</tbody>
</table>

**P6-3｜CSV エクスポート関数（TDD）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>CSV エクスポート機能を TDD で実装してください。</p>
<p>① src/lib/export/tasksToCsv.ts</p>
<p>tasksToCsv(tasks: TaskResponse[]): string</p>
<p>ヘッダー行：日付,タスク名,カテゴリ,見積もり(分),実績(分),精度スコア</p>
<p>カンマ・改行を含む値はダブルクォートでエスケープ</p>
<p>② テスト（TDD で）</p>
<p>・通常データ → 正しい CSV 文字列</p>
<p>・空配列 → ヘッダーのみ</p>
<p>・タスク名にカンマを含む → ダブルクォートでエスケープ</p>
<p>・タスク名に改行を含む → エスケープ</p>
<p>手順：①テスト → ② RED → ③実装 → ④ GREEN</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 86%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>7</strong></p></td>
<td><p><strong>仕上げ・品質チェック</strong></p>
<p>レスポンシブ・テスト・README・デプロイ</p></td>
</tr>
</tbody>
</table>

**P7-1｜レスポンシブ対応チェック**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>全ページのレスポンシブ対応を確認・修正してください。</p>
<p>確認ブレークポイント：375px（iPhone SE）/ 768px（タブレット）/ 1280px（デスクトップ）</p>
<p>重点確認箇所：</p>
<p>① タイマー画面：スマホで大きく見やすいか（メイン機能）</p>
<p>② グラフ：横スクロールまたは折り返しで見切れないか</p>
<p>③ テーブル（履歴）：スマホでカード表示に切り替えるか</p>
<p>④ フォーム：プリセットボタンが折り返さずに表示されるか</p>
<p>⑤ ナビ：SideNav（md+）/ BottomNav（md未満）の切り替え</p>
<p>問題があれば Tailwind のレスポンシブプレフィックスで修正してください。</p></td>
</tr>
</tbody>
</table>

**P7-2｜E2E テスト（Playwright）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>Playwright で主要ユーザーフローの E2E テストを作成してください。</p>
<p>tests/ ディレクトリに以下のテストファイルを作成：</p>
<p>① tests/auth.spec.ts</p>
<p>・未認証で /dashboard にアクセス → /signin にリダイレクト</p>
<p>② tests/task-flow.spec.ts（認証済み状態を前提）</p>
<p>・/tasks/new でフォームに入力して送信</p>
<p>・タイマー画面に遷移することを確認</p>
<p>・「完了」ボタンをクリック</p>
<p>・/history に完了タスクが表示されることを確認</p>
<p>③ tests/report.spec.ts</p>
<p>・/reports にアクセス</p>
<p>・週次グラフが表示されることを確認</p>
<p>・月次タブに切り替えて表示を確認</p>
<p>認証のモックは Playwright の storageState を使用してください。</p></td>
</tr>
</tbody>
</table>

**P7-3｜最終品質チェック**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>リリース前の品質チェックを実施してください。</p>
<p>① pnpm test:coverage を実行</p>
<p>src/lib/domain/ のカバレッジが 90% 以上であることを確認</p>
<p>不足している場合はテストを追加</p>
<p>② pnpm build を実行</p>
<p>TypeScript エラー・ビルドエラーがないことを確認</p>
<p>警告も可能な限り解消</p>
<p>③ pnpm lint を実行</p>
<p>ESLint エラーをすべて修正（警告も対応推奨）</p>
<p>④ any 型の使用箇所を検索・修正</p>
<p>grep -r 'any' src/ --include='*.ts' --include='*.tsx'</p>
<p>発見した場合は適切な型に修正</p></td>
</tr>
</tbody>
</table>

**P7-4｜README 作成**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>README.md を作成してください。</p>
<p>構成：</p>
<p>## Time Tracker Pro</p>
<p>概要（差別化ポイントを含む 2〜3 文）</p>
<p>デモURL / スクリーンショット（プレースホルダー）</p>
<p>## 主な機能</p>
<p>・見積もり時間の事前登録</p>
<p>・超過アラート（100% 到達時・1 回のみ）</p>
<p>・予実比較と精度スコア</p>
<p>・週次・月次レポート（グラフ）</p>
<p>## 技術スタック</p>
<p>表形式で整理</p>
<p>## 開発手法</p>
<p>AI 駆動 TDD（Claude Code）の説明</p>
<p>テストカバレッジバッジ</p>
<p>## セットアップ手順</p>
<p>1. リポジトリ clone</p>
<p>2. .env.local の設定（.env.local.example を参照）</p>
<p>3. Supabase プロジェクト作成・Google OAuth 設定</p>
<p>4. pnpm install</p>
<p>5. pnpm db:migrate</p>
<p>6. supabase/rls.sql を Supabase で実行</p>
<p>7. pnpm dev</p>
<p>## テスト実行</p>
<p>pnpm test / pnpm test:coverage / pnpm test:e2e</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>✅ 開発完了チェックリスト</strong></p>
<p>□ pnpm test:coverage — ドメイン層 90% 以上</p>
<p>□ pnpm build — エラーなし</p>
<p>□ pnpm lint — エラーなし</p>
<p>□ Supabase RLS — 全テーブルに設定済み</p>
<p>□ Vercel にデプロイして本番動作確認</p>
<p>□ README にスクリーンショットを追加</p>
<p>□ GitHub リポジトリを public に設定</p></td>
</tr>
</tbody>
</table>

Time Tracker Pro — Claude Code 開発仕様書 v2.0 / 2026-03-12
