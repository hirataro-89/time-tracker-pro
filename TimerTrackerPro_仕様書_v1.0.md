**Time Tracker Pro**

ビジネスロジック仕様書

TDD 開発用 / v1.0 / 2026-03-12

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>📌 このドキュメントの目的</strong></p>
<p>Claude Code による AI 駆動 TDD の基盤となる仕様書です。ここに定義された関数シグネチャ・入出力・エッジケースをもとにテストコードを生成し、RED → GREEN → Refactor のサイクルで実装を進めます。</p></td>
</tr>
</tbody>
</table>

**1. ドメインモデル**

アプリ全体で使用する型定義です。TypeScript の型として実装します。

**1-1. Task（タスク）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>type TaskStatus = 'idle' | 'running' | 'paused' | 'done'</p>
<p>interface Task {</p>
<p>id: string // UUID</p>
<p>userId: string // ユーザーID</p>
<p>categoryId: string // カテゴリID</p>
<p>title: string // タスク名（1〜100文字）</p>
<p>estimatedMinutes: number // 見積もり時間（分）必須・1以上</p>
<p>actualMinutes: number | null // 実績時間（分）完了後にセット</p>
<p>startedAt: Date | null // タイマー開始日時</p>
<p>endedAt: Date | null // タイマー終了日時</p>
<p>status: TaskStatus</p>
<p>alertFiredAt: Date | null // アラート発火日時（重複防止用）</p>
<p>note: string | null // 振り返りメモ</p>
<p>createdAt: Date</p>
<p>}</p></td>
</tr>
</tbody>
</table>

**1-2. Category（カテゴリ）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>interface Category {</p>
<p>id: string // UUID</p>
<p>userId: string</p>
<p>name: string // 例：「開発」「デザイン」「ミーティング」</p>
<p>color: string // HEX カラーコード（例：#3B82F6）</p>
<p>}</p></td>
</tr>
</tbody>
</table>

**1-3. TaskStats（集計結果）**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>interface TaskStats {</p>
<p>totalTasks: number // 対象タスク数</p>
<p>totalActual: number // 合計実績時間（分）</p>
<p>totalEstimated: number // 合計見積もり時間（分）</p>
<p>accuracyScore: number // 精度スコア（0〜∞、1.0 が完璧）</p>
<p>avgOverrunMinutes: number // 平均超過時間（分、マイナスは余裕）</p>
<p>}</p></td>
</tr>
</tbody>
</table>

**2. ビジネスロジック関数仕様**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>⚠️ TDD の起点</strong></p>
<p>以下の各関数が、テストを最初に書く対象です。Claude Code には「テストコードのみ生成・実装ファイルは空のまま」という指示で渡します。</p></td>
</tr>
</tbody>
</table>

**2-1. calcAccuracyScore**

タスクの見積もり精度スコアを計算します。

|                |                                                              |
|----------------|--------------------------------------------------------------|
| **項目**       | **内容**                                                     |
| 関数シグネチャ | calcAccuracyScore(estimated: number, actual: number): number |
| 計算式         | actual ÷ estimated                                           |
| 返却値         | 小数点2桁に丸めた数値                                        |
| 1.0 の意味     | 完璧（実績 = 見積もり）                                      |
| 1.0 未満       | 見積もり超過なし（余裕あり）                                 |
| 1.0 超過       | 見積もりを超えた（超過）                                     |

**テストケース**

|                    |               |            |             |                       |
|--------------------|---------------|------------|-------------|-----------------------|
| **ケース**         | **estimated** | **actual** | **期待値**  | **説明**              |
| 正常：ピッタリ     | 60            | 60         | 1.00        | 完璧な見積もり        |
| 正常：余裕あり     | 60            | 30         | 0.50        | 半分で終わった        |
| 正常：超過         | 60            | 90         | 1.50        | 1.5倍かかった         |
| エッジ：1分作業    | 1             | 1          | 1.00        | 最小値                |
| エッジ：大きい数   | 480           | 600        | 1.25        | 8時間見積もりで10時間 |
| 異常：estimated=0  | \-            | \-         | throw Error | 0除算は例外           |
| 異常：estimated\<0 | \-            | \-         | throw Error | 負の値は無効          |
| 異常：actual\<0    | \-            | \-         | throw Error | 負の値は無効          |

**2-2. shouldFireAlert**

アラートを発火すべきかどうかを判定します。

|                |                                                 |
|----------------|-------------------------------------------------|
| **項目**       | **内容**                                        |
| 関数シグネチャ | shouldFireAlert(task: Task, now: Date): boolean |
| 発火条件①      | elapsedMinutes \>= estimatedMinutes             |
| 発火条件②      | task.alertFiredAt が null（まだ発火していない） |
| 発火条件③      | task.status が 'running'                        |
| 返却値         | true = 今すぐアラート発火すべき                 |
| 再通知         | なし（1回のみ）                                 |

**elapsedMinutes の計算**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>// タイマー開始からの経過時間（分）</p>
<p>elapsedMinutes = Math.floor((now - task.startedAt) / 1000 / 60)</p></td>
</tr>
</tbody>
</table>

**テストケース**

|                  |              |                  |            |            |
|------------------|--------------|------------------|------------|------------|
| **ケース**       | **経過時間** | **alertFiredAt** | **status** | **期待値** |
| 未発火・超過     | 61分         | null             | running    | true       |
| 未発火・ちょうど | 60分         | null             | running    | true       |
| 未発火・未超過   | 59分         | null             | running    | false      |
| 発火済み         | 61分         | 設定済み         | running    | false      |
| 停止中           | 61分         | null             | paused     | false      |
| 完了済み         | 61分         | null             | done       | false      |
| startedAt=null   | \-           | null             | idle       | false      |

**2-3. calcElapsedMinutes**

現在の経過時間（分）を計算します。タイマー表示とアラート判定の両方で使います。

|                        |                                                        |
|------------------------|--------------------------------------------------------|
| **項目**               | **内容**                                               |
| 関数シグネチャ         | calcElapsedMinutes(startedAt: Date, now: Date): number |
| 計算式                 | Math.floor((now - startedAt) / 1000 / 60)              |
| 返却値                 | 0以上の整数（分）                                      |
| 異常：startedAt \> now | throw Error                                            |

**テストケース**

|                |                          |               |
|----------------|--------------------------|---------------|
| **ケース**     | **startedAt → now の差** | **期待値**    |
| 0秒経過        | 0秒                      | 0             |
| 30秒経過       | 30秒                     | 0（切り捨て） |
| 59秒経過       | 59秒                     | 0（切り捨て） |
| 60秒経過       | 60秒                     | 1             |
| 90分経過       | 90分                     | 90            |
| 未来 startedAt | startedAt \> now         | throw Error   |

**2-4. calcTaskStats**

複数タスクの集計結果を計算します。週次・月次レポートで使用します。

|                   |                                                               |
|-------------------|---------------------------------------------------------------|
| **項目**          | **内容**                                                      |
| 関数シグネチャ    | calcTaskStats(tasks: Task\[\]): TaskStats                     |
| 対象              | status が 'done' かつ actualMinutes が null でないタスクのみ  |
| accuracyScore     | 全タスクの (actualMinutes の合計) ÷ (estimatedMinutes の合計) |
| avgOverrunMinutes | 全タスクの (actual - estimated) の平均。マイナスは余裕        |
| 空配列の場合      | totalTasks: 0, accuracyScore: 0, avgOverrunMinutes: 0 を返す  |

**テストケース**

|                 |                              |                   |                |
|-----------------|------------------------------|-------------------|----------------|
| **ケース**      | **入力（estimated→actual）** | **accuracyScore** | **avgOverrun** |
| 1件：ピッタリ   | 60→60                        | 1.00              | 0分            |
| 1件：超過       | 60→90                        | 1.50              | +30分          |
| 1件：余裕       | 60→30                        | 0.50              | -30分          |
| 3件：混在       | 60→90, 30→30, 120→60         | 1.00              | 0分            |
| done 以外は除外 | running タスクを含む         | done のみで計算   | \-             |
| 空配列          | \[\]                         | 0                 | 0分            |

**2-5. calcActualMinutes**

タスク完了時に実績時間（分）を確定します。

|                            |                                                           |
|----------------------------|-----------------------------------------------------------|
| **項目**                   | **内容**                                                  |
| 関数シグネチャ             | calcActualMinutes(startedAt: Date, endedAt: Date): number |
| 計算式                     | Math.round((endedAt - startedAt) / 1000 / 60)             |
| 丸め方                     | 四捨五入（切り捨てと区別するため）                        |
| 最小値                     | 1（0分完了はあり得ないため1を返す）                       |
| 異常：endedAt \< startedAt | throw Error                                               |

**テストケース**

|                      |              |             |
|----------------------|--------------|-------------|
| **ケース**           | **経過時間** | **期待値**  |
| 30秒（最小値補正）   | 30秒         | 1（最小値） |
| 29分30秒（四捨五入） | 29分30秒     | 30          |
| 30分ちょうど         | 30分         | 30          |
| 90分ちょうど         | 90分         | 90          |
| 終了 \< 開始         | 不正な入力   | throw Error |

**3. タスクのステート遷移**

Task.status の遷移ルールです。この仕様外の遷移は例外を投げます。

|                      |              |                     |                                 |
|----------------------|--------------|---------------------|---------------------------------|
| **現在のステータス** | **操作**     | **次のステータス**  | **備考**                        |
| idle                 | start()      | running             | startedAt をセット              |
| running              | pause()      | paused              | \-                              |
| running              | complete()   | done                | endedAt・actualMinutes をセット |
| running              | アラート発火 | running（変化なし） | alertFiredAt のみ更新           |
| paused               | resume()     | running             | \-                              |
| paused               | complete()   | done                | endedAt・actualMinutes をセット |
| done                 | （操作不可） | \-                  | 完了後は変更不可                |
| idle                 | complete()   | エラー              | 未開始の完了は無効              |

**4. バリデーション仕様**

API への入力値のバリデーションルールです。

|                  |                        |                                            |
|------------------|------------------------|--------------------------------------------|
| **フィールド**   | **ルール**             | **エラーメッセージ**                       |
| title            | 1〜100文字、空文字不可 | タスク名は1〜100文字で入力してください     |
| estimatedMinutes | 1以上の整数            | 見積もり時間は1分以上で設定してください    |
| estimatedMinutes | 上限 1440分（24時間）  | 見積もり時間は24時間以内で設定してください |
| categoryId       | 存在するカテゴリの ID  | カテゴリが見つかりません                   |
| category.name    | 1〜30文字、空文字不可  | カテゴリ名は1〜30文字で入力してください    |
| category.color   | \#RRGGBB 形式          | カラーコードが不正です                     |

**5. CLAUDE.md 設計**

Claude Code がプロジェクトを理解するための CLAUDE.md の内容です。リポジトリルートに配置します。

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p># Time Tracker Pro — CLAUDE.md</p>
<p>## プロジェクト概要</p>
<p>Next.js 14（App Router）製の時間管理アプリ。</p>
<p>見積もり時間の事前登録と予実比較が差別化ポイント。</p>
<p>## 技術スタック</p>
<p>- Next.js 14 / TypeScript / Tailwind CSS</p>
<p>- PostgreSQL + Prisma</p>
<p>- Vitest（テストフレームワーク）</p>
<p>- NextAuth.js（認証）</p>
<p>## ディレクトリ構成</p>
<p>src/</p>
<p>lib/domain/ ← ビジネスロジック（純粋関数）</p>
<p>lib/domain/__tests__/ ← ドメインのテストファイル</p>
<p>app/api/ ← API Routes</p>
<p>components/ ← UIコンポーネント</p>
<p>types/ ← 型定義（Task, Category 等）</p>
<p>## TDD ルール（必ず守ること）</p>
<p>1. ビジネスロジックは src/lib/domain/ に純粋関数として実装する</p>
<p>2. テストファイルを先に生成し、実装ファイルは空で作成する</p>
<p>3. RED（テスト失敗）を確認してから実装を書く</p>
<p>4. 1関数 = 1テストファイルとする</p>
<p>5. エッジケース（0, null, 負の数, 空配列）は必ずテストする</p>
<p>## コーディングルール</p>
<p>- any 型の使用禁止</p>
<p>- 関数は必ず型注釈をつける</p>
<p>- ビジネスロジックに副作用を持ち込まない（DB アクセス禁止）</p>
<p>- エラーは Error をスローする（undefined / null 返却禁止）</p>
<p>## テスト実行</p>
<p>pnpm test # 全テスト</p>
<p>pnpm test:watch # ウォッチモード</p>
<p>pnpm test:coverage # カバレッジ確認</p></td>
</tr>
</tbody>
</table>

**6. Claude Code による TDD 開発フロー**

実際の開発時に Claude Code へ渡すプロンプトの流れです。

**Step 1 — テストコードの生成**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Claude Code へのプロンプト例</strong></p>
<p>src/lib/domain/__tests__/calcAccuracyScore.test.ts を作成してください。 仕様書の「2-1. calcAccuracyScore」のテストケースをすべて網羅したテストコードを書いてください。 実装ファイル（calcAccuracyScore.ts）は空のまま作成するだけにしてください。</p></td>
</tr>
</tbody>
</table>

**Step 2 — RED の確認**

|                                               |
|-----------------------------------------------|
| pnpm test \# → 全テスト FAIL であることを確認 |

**Step 3 — 実装の生成**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Claude Code へのプロンプト例</strong></p>
<p>src/lib/domain/calcAccuracyScore.ts を実装してください。 src/lib/domain/__tests__/calcAccuracyScore.test.ts のテストがすべて通るように書いてください。 実装は最小限にとどめてください。</p></td>
</tr>
</tbody>
</table>

**Step 4 — GREEN の確認**

|                                               |
|-----------------------------------------------|
| pnpm test \# → 全テスト PASS であることを確認 |

**Step 5 — リファクタ**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Claude Code へのプロンプト例</strong></p>
<p>src/lib/domain/calcAccuracyScore.ts をリファクタしてください。 テストは壊さないでください。可読性・型安全性を改善することを目的とします。</p></td>
</tr>
</tbody>
</table>

**実装優先順位**

|            |                    |                                  |
|------------|--------------------|----------------------------------|
| **優先度** | **関数名**         | **理由**                         |
| 1          | calcElapsedMinutes | タイマー表示・アラート両方の基盤 |
| 2          | shouldFireAlert    | コア差別化機能                   |
| 3          | calcActualMinutes  | タスク完了に必須                 |
| 4          | calcAccuracyScore  | 精度スコア表示                   |
| 5          | calcTaskStats      | レポート機能                     |

Time Tracker Pro 仕様書 v1.0 — 2026-03-12
