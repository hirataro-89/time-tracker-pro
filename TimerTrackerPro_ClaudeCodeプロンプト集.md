**Time Tracker Pro**

Claude Code 開発プロンプト集

AI 駆動 TDD 開発用 / v1.0 / 2026-03-12

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>📌 このドキュメントの使い方</strong></p>
<p>各プロンプトをそのまま Claude Code にコピペして使います。プロンプト内の【】で囲まれた箇所のみ実際の値に置き換えてください。CLAUDE.md をプロジェクトルートに配置した状態で使用してください。</p></td>
</tr>
</tbody>
</table>

|              |                               |                  |
|--------------|-------------------------------|------------------|
| **フェーズ** | **内容**                      | **プロンプト数** |
| Phase 0      | プロジェクト初期セットアップ  | 4                |
| Phase 1      | 型定義 & ドメインロジック TDD | 10               |
| Phase 2      | Prisma スキーマ & DB 層       | 3                |
| Phase 3      | API Routes 実装               | 5                |
| Phase 4      | UI コンポーネント & ページ    | 6                |
| Phase 5      | レポート & グラフ             | 3                |
| Phase 6      | 仕上げ・品質チェック          | 3                |

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 85%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>0</strong></p></td>
<td><p><strong>プロジェクト初期セットアップ</strong></p>
<p>Next.js プロジェクトの作成・依存関係インストール・環境設定</p></td>
</tr>
</tbody>
</table>

**P0-1｜プロジェクト作成 & 依存関係インストール**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>⚡ 実行タイミング</strong></p>
<p>Claude Code を開く前にターミナルで手動実行してください。</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 ターミナルで実行するコマンド</strong></td>
</tr>
<tr class="even">
<td><p># プロジェクト作成</p>
<p>pnpm create next-app@latest time-tracker-pro \</p>
<p>--typescript --tailwind --app --src-dir --import-alias '@/*'</p>
<p>cd time-tracker-pro</p>
<p># 依存関係追加</p>
<p>pnpm add @prisma/client next-auth recharts date-fns</p>
<p>pnpm add -D prisma vitest @vitejs/plugin-react</p>
<p>@testing-library/react @testing-library/jest-dom</p>
<p>@testing-library/user-event jsdom</p>
<p># Prisma 初期化</p>
<p>pnpm prisma init</p>
<p># CLAUDE.md をルートに配置（別途提供のファイルをコピー）</p></td>
</tr>
</tbody>
</table>

**P0-2｜Vitest 設定**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>vitest.config.ts を作成してください。</p>
<p>要件：</p>
<p>- environment は jsdom</p>
<p>- setupFiles に '@testing-library/jest-dom/vitest' を設定</p>
<p>- include パターン：src/**/*.test.ts と src/**/*.test.tsx</p>
<p>- coverage provider は v8</p>
<p>あわせて package.json の scripts に以下を追加してください：</p>
<p>test: vitest</p>
<p>test:watch: vitest --watch</p>
<p>test:coverage: vitest --coverage</p></td>
</tr>
</tbody>
</table>

**P0-3｜TypeScript パス設定確認**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>tsconfig.json を確認し、以下の設定になっているか確認・修正してください。</p>
<p>- strict: true</p>
<p>- paths: { '@/*': ['./src/*'] }</p>
<p>- 問題があれば修正して、修正箇所を説明してください。</p></td>
</tr>
</tbody>
</table>

**P0-4｜.env.local テンプレート作成**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>.env.local.example を作成してください。</p>
<p>必要な環境変数：</p>
<p>DATABASE_URL # PostgreSQL 接続文字列</p>
<p>NEXTAUTH_SECRET # openssl rand -base64 32 で生成</p>
<p>NEXTAUTH_URL # http://localhost:3000</p>
<p>GOOGLE_CLIENT_ID</p>
<p>GOOGLE_CLIENT_SECRET</p>
<p>各変数にコメントで説明を付けてください。</p>
<p>.gitignore に .env.local が含まれているか確認してください。</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 85%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>1</strong></p></td>
<td><p><strong>型定義 &amp; ドメインロジック TDD</strong></p>
<p>純粋関数を RED→GREEN→Refactor サイクルで実装</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🔄 TDD サイクルの徹底</strong></p>
<p>このフェーズのプロンプトは必ず「①テスト生成 → ② RED確認（pnpm test） → ③実装 → ④ GREEN確認」の順で使ってください。順番を飛ばさないことが重要です。</p></td>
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
<p>以下の型を定義してください：</p>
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
<p>interface Category { id, userId, name, color }</p>
<p>interface TaskStats {</p>
<p>totalTasks, totalActual, totalEstimated,</p>
<p>accuracyScore, avgOverrunMinutes</p>
<p>}</p>
<p>すべての型を export してください。</p></td>
</tr>
</tbody>
</table>

**P1-2｜calcElapsedMinutes — テスト生成（RED）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🔴 RED フェーズ</strong></p>
<p>実装ファイルは空のエクスポートのみ作成。テストが必ず FAIL することを確認してください。</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>以下の2ファイルを作成してください。</p>
<p>① src/lib/domain/calcElapsedMinutes.ts</p>
<p>中身は空のエクスポートのみ：</p>
<p>export function calcElapsedMinutes(</p>
<p>startedAt: Date, now: Date</p>
<p>): number { throw new Error('not implemented') }</p>
<p>② src/lib/domain/__tests__/calcElapsedMinutes.test.ts</p>
<p>以下のテストケースを全て網羅してください：</p>
<p>- 0秒経過 → 0</p>
<p>- 30秒経過 → 0（切り捨て）</p>
<p>- 59秒経過 → 0（切り捨て）</p>
<p>- 60秒経過 → 1</p>
<p>- 90分経過 → 90</p>
<p>- startedAt &gt; now → Error をスロー</p>
<p>テスト生成後に pnpm test を実行して、</p>
<p>全テストが FAIL（RED）であることを確認してください。</p></td>
</tr>
</tbody>
</table>

**P1-3｜calcElapsedMinutes — 実装（GREEN）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🟢 GREEN フェーズ</strong></p>
<p>テストを全て通す最小限の実装のみ書いてください。過剰な実装は不要です。</p></td>
</tr>
</tbody>
</table>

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
<p>全テストが通るように実装してください。</p>
<p>実装は最小限にとどめてください。</p>
<p>pnpm test で全テスト GREEN を確認してください。</p></td>
</tr>
</tbody>
</table>

**P1-4｜shouldFireAlert — テスト生成（RED）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>以下の2ファイルを作成してください。</p>
<p>① src/lib/domain/shouldFireAlert.ts（空のエクスポートのみ）</p>
<p>② src/lib/domain/__tests__/shouldFireAlert.test.ts</p>
<p>以下のテストケースを全て網羅してください：</p>
<p>- 経過60分・estimatedMinutes=60・alertFiredAt=null・running → true</p>
<p>- 経過61分・estimatedMinutes=60・alertFiredAt=null・running → true</p>
<p>- 経過59分・estimatedMinutes=60・alertFiredAt=null・running → false</p>
<p>- 経過61分・alertFiredAt に日時あり → false（発火済み）</p>
<p>- 経過61分・status='paused' → false</p>
<p>- 経過61分・status='done' → false</p>
<p>- startedAt=null → false</p>
<p>pnpm test で RED を確認してください。</p></td>
</tr>
</tbody>
</table>

**P1-5｜shouldFireAlert — 実装（GREEN）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/lib/domain/shouldFireAlert.ts を実装してください。</p>
<p>依存関係：</p>
<p>- calcElapsedMinutes を import して使ってください。</p>
<p>pnpm test で全テスト GREEN を確認してください。</p></td>
</tr>
</tbody>
</table>

**P1-6｜calcActualMinutes — テスト & 実装**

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
<p>仕様：</p>
<p>calcActualMinutes(startedAt: Date, endedAt: Date): number</p>
<p>- Math.round((endedAt - startedAt) / 1000 / 60)</p>
<p>- 最小値は 1（0分完了は 1 に補正）</p>
<p>- endedAt &lt; startedAt → Error をスロー</p>
<p>テストケース：</p>
<p>- 30秒 → 1（最小値補正）</p>
<p>- 29分30秒 → 30（四捨五入）</p>
<p>- 30分 → 30</p>
<p>- 90分 → 90</p>
<p>- endedAt &lt; startedAt → Error</p>
<p>手順：①テストファイル生成 → ② RED確認 → ③実装 → ④ GREEN確認</p></td>
</tr>
</tbody>
</table>

**P1-7｜calcAccuracyScore — テスト & 実装**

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
<p>仕様：</p>
<p>calcAccuracyScore(estimated: number, actual: number): number</p>
<p>- actual ÷ estimated（小数点2桁に丸め）</p>
<p>- estimated &lt;= 0 → Error</p>
<p>- actual &lt; 0 → Error</p>
<p>テストケース：</p>
<p>- (60, 60) → 1.00</p>
<p>- (60, 30) → 0.50</p>
<p>- (60, 90) → 1.50</p>
<p>- (480, 600) → 1.25</p>
<p>- estimated=0 → Error</p>
<p>- estimated=-1 → Error</p>
<p>- actual=-1 → Error</p>
<p>手順：①テスト → ② RED → ③実装 → ④ GREEN</p></td>
</tr>
</tbody>
</table>

**P1-8｜calcTaskStats — テスト & 実装**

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
<p>仕様：</p>
<p>calcTaskStats(tasks: Task[]): TaskStats</p>
<p>- status === 'done' かつ actualMinutes !== null のタスクのみ対象</p>
<p>- accuracyScore = 合計actual ÷ 合計estimated</p>
<p>- avgOverrunMinutes = (actual - estimated) の平均</p>
<p>- 空配列 → { totalTasks:0, totalActual:0, totalEstimated:0,</p>
<p>accuracyScore:0, avgOverrunMinutes:0 }</p>
<p>テストケース：</p>
<p>- done タスク1件（60→60）→ accuracyScore: 1.00</p>
<p>- done タスク1件（60→90）→ accuracyScore: 1.50, avgOverrun: +30</p>
<p>- done タスク3件混在 → 合計で計算</p>
<p>- running タスクを含む → done のみで計算</p>
<p>- 空配列 → 全0</p>
<p>手順：①テスト → ② RED → ③実装 → ④ GREEN</p></td>
</tr>
</tbody>
</table>

**P1-9｜ステート遷移バリデーション — テスト & 実装**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>タスクのステート遷移を検証する関数を TDD で実装してください。</p>
<p>仕様：</p>
<p>validateTransition(</p>
<p>currentStatus: TaskStatus,</p>
<p>action: 'start' | 'pause' | 'resume' | 'complete'</p>
<p>): void // 不正な遷移は Error をスロー</p>
<p>許可する遷移：</p>
<p>idle + start → OK</p>
<p>running + pause → OK</p>
<p>running + complete → OK</p>
<p>paused + resume → OK</p>
<p>paused + complete → OK</p>
<p>禁止する遷移（Error をスロー）：</p>
<p>done + any → Error</p>
<p>idle + complete → Error</p>
<p>idle + pause → Error</p>
<p>running + start → Error</p>
<p>手順：①テスト → ② RED → ③実装 → ④ GREEN</p></td>
</tr>
</tbody>
</table>

**P1-10｜ドメインロジック リファクタ & カバレッジ確認**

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
<p>観点：</p>
<p>1. 型安全性（any がないか確認）</p>
<p>2. エラーメッセージの一貫性</p>
<p>3. 重複コードの共通化</p>
<p>4. JSDoc コメントの追加（各関数に @param と @returns）</p>
<p>リファクタ後に pnpm test:coverage を実行し、</p>
<p>src/lib/domain/ のカバレッジが 90% 以上であることを確認してください。</p>
<p>カバレッジが低い場合はテストを追加してください。</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 85%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>2</strong></p></td>
<td><p><strong>Prisma スキーマ &amp; DB 層</strong></p>
<p>データベース設計と DB アクセス関数の実装</p></td>
</tr>
</tbody>
</table>

**P2-1｜Prisma スキーマ定義**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>prisma/schema.prisma を作成してください。</p>
<p>モデル：</p>
<p>User: id, email, name, image, createdAt</p>
<p>Account, Session（NextAuth 用・公式テンプレートに従う）</p>
<p>Category: id, userId, name, color, createdAt</p>
<p>- User との多対1リレーション</p>
<p>- name は userId 内でユニーク</p>
<p>Task: id, userId, categoryId, title,</p>
<p>estimatedMinutes, actualMinutes?,</p>
<p>startedAt?, endedAt?, status, alertFiredAt?,</p>
<p>note?, createdAt</p>
<p>- status は Enum（IDLE/RUNNING/PAUSED/DONE）</p>
<p>- User・Category との多対1リレーション</p>
<p>設定：</p>
<p>- provider: postgresql</p>
<p>- createdAt はすべて @default(now())</p>
<p>- id はすべて @default(uuid())</p>
<p>スキーマ作成後に pnpm prisma generate を実行してください。</p></td>
</tr>
</tbody>
</table>

**P2-2｜DB アクセス関数の実装**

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
<p>① src/lib/db/client.ts</p>
<p>PrismaClient のシングルトンパターン（開発環境用）</p>
<p>② src/lib/db/tasks.ts</p>
<p>以下の関数を実装してください（すべて非同期）：</p>
<p>- createTask(userId, data): Promise&lt;Task&gt;</p>
<p>- getTaskById(id, userId): Promise&lt;Task | null&gt;</p>
<p>- updateTask(id, userId, data): Promise&lt;Task&gt;</p>
<p>- getUserTasks(userId, filters?): Promise&lt;Task[]&gt;</p>
<p>filters: { categoryId?, status?, from?, to? }</p>
<p>- deleteTask(id, userId): Promise&lt;void&gt;</p>
<p>③ src/lib/db/categories.ts</p>
<p>- createCategory(userId, data): Promise&lt;Category&gt;</p>
<p>- getUserCategories(userId): Promise&lt;Category[]&gt;</p>
<p>- updateCategory(id, userId, data): Promise&lt;Category&gt;</p>
<p>- deleteCategory(id, userId): Promise&lt;void&gt;</p>
<p>すべての関数で userId による認可チェックを行い、</p>
<p>他ユーザーのデータにアクセスできないようにしてください。</p></td>
</tr>
</tbody>
</table>

**P2-3｜マイグレーション & シードデータ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>以下を実行・作成してください。</p>
<p>① pnpm prisma migrate dev --name init を実行</p>
<p>② prisma/seed.ts を作成してください。</p>
<p>テスト用のシードデータ：</p>
<p>- ダミーユーザー 1人</p>
<p>- カテゴリ 4つ（開発・デザイン・ミーティング・その他）</p>
<p>- 完了済みタスク 10件（各カテゴリに散らばるように）</p>
<p>- estimatedMinutes と actualMinutes を設定</p>
<p>- accuracyScore が 0.5〜1.5 になるよう分散させる</p>
<p>③ package.json に prisma.seed の設定を追加</p>
<p>④ pnpm prisma db seed を実行して動作確認</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 85%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>3</strong></p></td>
<td><p><strong>API Routes 実装</strong></p>
<p>Next.js Route Handlers の実装</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>🔐 認証の確認</strong></p>
<p>全 API Route で NextAuth の getServerSession を使いセッションを確認してください。未認証の場合は 401 を返します。</p></td>
</tr>
</tbody>
</table>

**P3-1｜NextAuth 設定**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>NextAuth.js を設定してください。</p>
<p>① src/app/api/auth/[...nextauth]/route.ts を作成</p>
<p>- Google Provider を使用</p>
<p>- Prisma Adapter を設定</p>
<p>- session strategy は database</p>
<p>- callbacks で session に userId を追加</p>
<p>② src/lib/auth.ts に authOptions をエクスポート</p>
<p>（Route Handler と他のファイルから再利用できるように）</p></td>
</tr>
</tbody>
</table>

**P3-2｜タスク CRUD API**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>以下の API Routes を実装してください。</p>
<p>① src/app/api/tasks/route.ts</p>
<p>GET /api/tasks - ユーザーのタスク一覧（クエリ: status, categoryId, from, to）</p>
<p>POST /api/tasks - タスク作成</p>
<p>body: { title, estimatedMinutes, categoryId, note? }</p>
<p>バリデーション：CLAUDE.md の仕様に従う</p>
<p>② src/app/api/tasks/[id]/route.ts</p>
<p>GET /api/tasks/:id - タスク詳細</p>
<p>PATCH /api/tasks/:id - タスク更新（title, note, estimatedMinutes）</p>
<p>DELETE /api/tasks/:id - タスク削除（done 以外のみ）</p>
<p>レスポンス形式：{ data: T } または { error: string }</p>
<p>エラー時は適切なステータスコード（400/401/403/404）を返す</p></td>
</tr>
</tbody>
</table>

**P3-3｜タイマー操作 API**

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
<p>① POST /api/tasks/[id]/start</p>
<p>- status を running に変更・startedAt をセット</p>
<p>- idle 以外からは 400 エラー</p>
<p>② POST /api/tasks/[id]/pause</p>
<p>- status を paused に変更</p>
<p>- running 以外からは 400 エラー</p>
<p>③ POST /api/tasks/[id]/resume</p>
<p>- status を running に変更</p>
<p>- paused 以外からは 400 エラー</p>
<p>④ POST /api/tasks/[id]/complete</p>
<p>- status を done に変更</p>
<p>- endedAt・actualMinutes をセット（calcActualMinutes を使用）</p>
<p>- idle からは 400 エラー</p>
<p>⑤ POST /api/tasks/[id]/alert</p>
<p>- alertFiredAt に現在時刻をセット</p>
<p>- 既に alertFiredAt がある場合は 400 エラー</p>
<p>すべてのステート遷移で validateTransition を使用してください。</p></td>
</tr>
</tbody>
</table>

**P3-4｜カテゴリ API**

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
<p>GET /api/categories - カテゴリ一覧</p>
<p>POST /api/categories - カテゴリ作成 { name, color }</p>
<p>PATCH /api/categories/[id] - カテゴリ更新</p>
<p>DELETE /api/categories/[id] - カテゴリ削除</p>
<p>削除時：紐づくタスクがある場合は 409 Conflict を返す</p>
<p>color のバリデーション：/^#[0-9A-Fa-f]{6}$/ に一致すること</p></td>
</tr>
</tbody>
</table>

**P3-5｜レポート API**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>レポート用の API Routes を実装してください。</p>
<p>① GET /api/reports/weekly?date=YYYY-MM-DD</p>
<p>指定日を含む週のデータを返す</p>
<p>レスポンス：{</p>
<p>period: { from, to },</p>
<p>stats: TaskStats,</p>
<p>byCategory: { categoryId, name, color, totalActual, accuracyScore }[]</p>
<p>dailySummary: { date, totalActual }[] // 7日分</p>
<p>}</p>
<p>② GET /api/reports/monthly?year=YYYY&amp;month=MM</p>
<p>指定月のデータを返す</p>
<p>レスポンス：{</p>
<p>period: { from, to },</p>
<p>stats: TaskStats,</p>
<p>byCategory: [...],</p>
<p>weeklySummary: { week, totalActual, accuracyScore }[]</p>
<p>}</p>
<p>集計には calcTaskStats を使用してください。</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 85%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>4</strong></p></td>
<td><p><strong>UI コンポーネント &amp; ページ</strong></p>
<p>React コンポーネントとページの実装</p></td>
</tr>
</tbody>
</table>

**P4-1｜共通 UI コンポーネント**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/components/ui/ に以下の汎用コンポーネントを作成してください。</p>
<p>Tailwind CSS のみ使用（外部 UI ライブラリは使わない）。</p>
<p>① Button.tsx</p>
<p>variant: 'primary' | 'secondary' | 'danger' | 'ghost'</p>
<p>size: 'sm' | 'md' | 'lg'</p>
<p>loading 状態（スピナー表示）</p>
<p>② Badge.tsx</p>
<p>TaskStatus に対応した色付きバッジ</p>
<p>idle:灰 / running:緑 / paused:黄 / done:青</p>
<p>③ Modal.tsx</p>
<p>isOpen, onClose, title, children を props に持つ</p>
<p>ESC キーと backdrop クリックで閉じる</p>
<p>④ LoadingSpinner.tsx</p>
<p>size: 'sm' | 'md' | 'lg'</p></td>
</tr>
</tbody>
</table>

**P4-2｜タスク作成フォーム**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/app/tasks/new/page.tsx と</p>
<p>src/components/timer/TaskForm.tsx を実装してください。</p>
<p>フォームの入力項目：</p>
<p>- タスク名（テキスト・必須・100文字制限）</p>
<p>- カテゴリ（セレクトボックス・API から取得）</p>
<p>- 見積もり時間（数値 or プリセットボタン）</p>
<p>プリセット：15分 / 30分 / 45分 / 1時間 / 1.5時間 / 2時間 / カスタム</p>
<p>- メモ（テキストエリア・任意）</p>
<p>バリデーション：クライアントサイドで CLAUDE.md の仕様に従う</p>
<p>送信後：/tasks/[id]/timer にリダイレクト</p></td>
</tr>
</tbody>
</table>

**P4-3｜タイマー画面**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>'use client' コンポーネントとして</p>
<p>src/components/timer/TimerDisplay.tsx を実装してください。</p>
<p>表示内容：</p>
<p>- タスク名・カテゴリ</p>
<p>- 経過時間（HH:MM:SS 形式でリアルタイム更新）</p>
<p>- 見積もり時間と残り時間</p>
<p>- プログレスバー（経過 ÷ 見積もり・100%で赤くなる）</p>
<p>操作ボタン：</p>
<p>- 一時停止 / 再開</p>
<p>- 完了</p>
<p>アラートロジック：</p>
<p>- shouldFireAlert を1秒ごとに評価</p>
<p>- true になったら AlertModal を表示</p>
<p>- /api/tasks/[id]/alert を POST して alertFiredAt を記録</p>
<p>- モーダルは「了解」で閉じるだけ（再通知なし）</p>
<p>src/app/tasks/[id]/timer/page.tsx も合わせて作成</p></td>
</tr>
</tbody>
</table>

**P4-4｜アラートモーダル**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/components/alert/AlertModal.tsx を実装してください。</p>
<p>表示内容：</p>
<p>「⏰ 見積もり時間に達しました」</p>
<p>タスク名</p>
<p>見積もり時間・経過時間</p>
<p>「まだ作業中ですか？」</p>
<p>ボタン：「了解・続ける」のみ（1ボタン構成）</p>
<p>スタイル：オレンジ系のアラート配色</p>
<p>アニメーション：フェードイン</p>
<p>閉じたら onClose コールバックを呼ぶ。</p>
<p>ESC キーでは閉じないようにする（意図しない却下を防ぐ）。</p></td>
</tr>
</tbody>
</table>

**P4-5｜ダッシュボード**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/app/dashboard/page.tsx を実装してください。</p>
<p>表示内容（上から順に）：</p>
<p>① 今日の作業サマリカード</p>
<p>- 今日の合計時間・完了タスク数・見積もり精度スコア</p>
<p>② 実行中のタスクカード（あれば）</p>
<p>- タスク名・経過時間・タイマーページへのリンク</p>
<p>③ 今週の見積もり精度スコア</p>
<p>- 数値 + 「先週比」の差分表示</p>
<p>④ 最近のタスク一覧（直近5件）</p>
<p>- タスク名・カテゴリ・所要時間・精度</p>
<p>データは /api/reports/weekly と /api/tasks から取得</p></td>
</tr>
</tbody>
</table>

**P4-6｜タスク履歴ページ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/app/history/page.tsx を実装してください。</p>
<p>機能：</p>
<p>- 完了済みタスクの一覧表示</p>
<p>- フィルタ：カテゴリ・期間（今週/今月/全期間）</p>
<p>- 各タスク行に：タスク名・カテゴリ・見積もり・実績・精度スコア</p>
<p>- 精度スコアの色分け：</p>
<p>0.8〜1.2 → 緑（良好）</p>
<p>1.2〜1.5 → 黄（やや超過）</p>
<p>1.5以上 → 赤（大幅超過）</p>
<p>0.8未満 → 青（大幅余裕）</p>
<p>- ページネーション（20件ずつ）</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 85%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>5</strong></p></td>
<td><p><strong>レポート &amp; グラフ</strong></p>
<p>Recharts を使ったデータ可視化</p></td>
</tr>
</tbody>
</table>

**P5-1｜週次レポートページ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>src/app/reports/page.tsx と</p>
<p>src/components/reports/ 配下のグラフコンポーネントを実装してください。</p>
<p>週次レポートの表示：</p>
<p>① 棒グラフ（Recharts BarChart）</p>
<p>- X軸：曜日（月〜日）</p>
<p>- Y軸：作業時間（時間）</p>
<p>- 系列：見積もり時間（薄色）と実績時間（濃色）を並列</p>
<p>② 円グラフ（Recharts PieChart）</p>
<p>- カテゴリ別の実績時間の割合</p>
<p>- カテゴリの color を使用</p>
<p>③ サマリカード</p>
<p>- 合計時間・見積もり精度スコア・平均超過時間</p>
<p>週の切り替えボタン（前週・次週）を実装</p>
<p>グラフは 'use client' コンポーネントとして実装</p></td>
</tr>
</tbody>
</table>

**P5-2｜月次レポート & 精度推移グラフ**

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
<p>① 折れ線グラフ（Recharts LineChart）</p>
<p>- X軸：週</p>
<p>- Y軸：見積もり精度スコア</p>
<p>- 基準線（1.0）を点線で表示</p>
<p>- スコアが改善している週はポイントを緑、悪化は赤</p>
<p>② カテゴリ別の精度テーブル</p>
<p>- カテゴリ名・合計実績・精度スコア・傾向（↑↓）</p>
<p>月の切り替えナビゲーションも実装</p></td>
</tr>
</tbody>
</table>

**P5-3｜CSV エクスポート機能**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>レポートページに CSV エクスポート機能を追加してください。</p>
<p>① src/lib/export/tasksToCsv.ts</p>
<p>Task[] を CSV 文字列に変換する純粋関数</p>
<p>列：日付・タスク名・カテゴリ・見積もり(分)・実績(分)・精度スコア</p>
<p>② この関数のユニットテストを作成（TDD で）</p>
<p>テストケース：通常データ・空配列・特殊文字（カンマ・改行を含むタスク名）</p>
<p>③ レポートページにエクスポートボタンを追加</p>
<p>クリックで CSV ファイルをダウンロード</p>
<p>ファイル名：time-tracker_YYYY-MM-DD.csv</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 85%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Phase</p>
<p><strong>6</strong></p></td>
<td><p><strong>仕上げ・品質チェック</strong></p>
<p>最終調整とポートフォリオとしての品質担保</p></td>
</tr>
</tbody>
</table>

**P6-1｜レスポンシブ対応**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>モバイル対応のレスポンシブ修正を行ってください。</p>
<p>確認・修正対象：</p>
<p>- ダッシュボード：スマホでカードが縦並びになること</p>
<p>- タイマー画面：スマホで大きく見やすいこと（メイン機能）</p>
<p>- グラフ：横スクロールまたはサイズ調整で見切れないこと</p>
<p>- ナビゲーション：モバイルではハンバーガーメニューにすること</p>
<p>Tailwind の sm: / md: / lg: ブレークポイントを活用</p></td>
</tr>
</tbody>
</table>

**P6-2｜エラーハンドリング & ローディング UI**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>💬 Claude Code へのプロンプト</strong></td>
</tr>
<tr class="even">
<td><p>以下のファイルを作成・改善してください。</p>
<p>① src/app/error.tsx（グローバルエラーバウンダリ）</p>
<p>② src/app/loading.tsx（グローバルローディング）</p>
<p>③ 各ページの loading.tsx（スケルトン UI）</p>
<p>- dashboard/loading.tsx</p>
<p>- reports/loading.tsx</p>
<p>- history/loading.tsx</p>
<p>API エラー時の表示：</p>
<p>- 「データの取得に失敗しました。再試行してください。」</p>
<p>- 再試行ボタン付き</p>
<p>スケルトンは実際のレイアウトと同じ構造にすること</p></td>
</tr>
</tbody>
</table>

**P6-3｜README 作成**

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
<p>アプリの概要（差別化ポイントを含む2〜3文）</p>
<p>## 機能</p>
<p>- 主要機能をリストで（スクリーンショット用プレースホルダーあり）</p>
<p>## 技術スタック</p>
<p>- 一覧表</p>
<p>## 開発手法</p>
<p>- AI 駆動 TDD の説明</p>
<p>- テストカバレッジのバッジ（シールドアイオ形式）</p>
<p>## セットアップ</p>
<p>- 環境変数の設定</p>
<p>- pnpm install / prisma migrate / prisma db seed</p>
<p>- pnpm dev での起動方法</p>
<p>## テスト実行</p>
<p>pnpm test / pnpm test:coverage</p>
<p>Vercel へのデプロイ手順も簡潔に記載</p></td>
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
<p>□ pnpm test:coverage でドメイン層のカバレッジ 90% 以上 □ pnpm build がエラーなく通る □ Vercel にデプロイして本番動作確認 □ README にスクリーンショットを追加 □ GitHub リポジトリを公開設定にする</p></td>
</tr>
</tbody>
</table>

Time Tracker Pro — Claude Code プロンプト集 v1.0 / 2026-03-12
