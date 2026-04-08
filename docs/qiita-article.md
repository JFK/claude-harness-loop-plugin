# Claude Codeでissue → PRを自律化する:Planner / Evaluator / Generator ハーネスを作って6つの教訓を得た話

## TL;DR

- **何を作ったか**: GitHub issueを1つ投げると、コントラクト化 → gate1レビュー → 実装 → テスト → gate2レビュー → PR作成まで一気通貫で回る Claude Code 向けプラグイン [`claude-harness-loop-plugin`](https://github.com/JFK/claude-harness-loop-plugin) を作りました(v0.1.0)。
- **中核となる仕組み**: Planner / Evaluator / Generator の3エージェント + 段階ゲート方式。Walking skeleton の順序は **Planner → Evaluator → Generator**(Evaluator が先)という、一見逆説的だが load-bearing な設計。
- **依存スタック**: [kagura-ai/memory-cloud](https://github.com/kagura-ai/memory-cloud) をメモリバックエンド、[claude-c-suite-plugin](https://github.com/JFK/claude-c-suite-plugin) と [claude-phd-panel-plugin](https://github.com/JFK/claude-phd-panel-plugin) を gate1 / gate2 のレビュアーとして利用。
- **得られた教訓**: path drift、field name drift、walking skeleton order、session lifecycle(start → loop → summary → clear → start)、contract customization、issue template の重要性。それぞれが1つずつ review round を消費した、けっこう痛い学びです。

本記事では、実際に6本の PR を積み上げて(#251, #253, #257, #259, #261, #263)ハーネスループをゼロから構築し、それを再利用可能なマーケットプレイス・プラグインとしてパッケージ化した記録を共有します。

---

## 背景:なぜハーネスが必要だったか

Claude Code を日常的に使って開発していると、やがてある壁にぶつかります。

> **「毎回、issueを読む → ブランチ切る → 実装 → テスト → self-review → PR 作成というワークフローを手で回すのが、どうにもしんどい」**

特に辛いのは次のような場面です。

1. **受け入れ条件の取りこぼし** — issue にはチェックボックスで書いてあるのに、実装中に忘れて1つだけ漏らす
2. **レビュアーの分配ミス** — 認証周りの変更なのに CTO 視点だけで見てしまって、CSO 視点を忘れる
3. **レビューで path drift を指摘されて差し戻し** — `backend/src/mcp/` と書いたつもりが実際は `backend/src/mcp_server/`、みたいな
4. **長時間作業で context がパンクして、作業状態が行方不明になる** — 5時間制限にぶつかるたびにやり直し

これらの課題は、私たちが日々運用している [memory-cloud](https://github.com/kagura-ai/memory-cloud)(Universal AI Memory Platform)プロジェクトの開発でも頻繁に起きていました。特に 1 つのセッションで **22 個の Copilot レビューコメントのうち 14 個が path drift** だった、というのは流石にワークフロー側で何とかすべきだと思い立ったのがきっかけです。

そこで、「もう issue を投げれば、あとは勝手に PR まで出てくるようにしよう」と決めて作ったのが今回のハーネスです。

---

## 設計:Planner / Evaluator / Generator の3エージェント構成

ハーネスの中核は、3 つの役割に分かれたサブエージェントと、それらの入出力を縛るための **frozen contract**(凍結された JSON 契約)です。

```
┌───────────┐    contract.json      ┌──────────────┐     verdict.json    ┌───────────┐
│  Planner  │ ──────────────────→  │  Generator   │  ←────────────────  │ Evaluator │
└───────────┘                       └──────────────┘                     └───────────┘
      │                                     ▲                                   │
      │                                     │                                   │
      └─── issue を読んで ─────────────────┘                                   │
           受け入れ条件から                                                      │
           contract を作成                         exit_code に               │
                                                  バインドされた              │
                                                  verdict を出力 ───────────┘
```

### 3 つのエージェントの役割

| エージェント | 入力 | 出力 | 主な責務 |
|---|---|---|---|
| **Planner** | GitHub issue | `contract.json` | issue の受け入れ条件を shell 検証可能な契約項目に変換 |
| **Evaluator** | `contract.json` | `verdict-N.json` | 各契約の channel を実行し、**exit_code** に基づいて pass/fail 判定 |
| **Generator** | `contract.json` + `verdict-N-1.json` | 実装コード | 契約を満たすコードを書く(Phase 4 — v0.2.0 で実装予定) |

### Walking skeleton の順序:なぜ Evaluator が Generator より先なのか

実装するフェーズの順序は、一見すると「Planner → Generator → Evaluator」が自然に見えます。しかし、私は意図的に **Planner → Evaluator → Generator** の順で出荷しました。

なぜか?それは **anti-softening rule**(アンチ軟化ルール)がハーネス全体で最も load-bearing な性質だからです。

> Evaluator の pass/fail 判定が甘いと、下流のすべての run が silently degrades する。もし「テストは落ちてるけど、たぶん flaky だから pass にしよう」と Evaluator が自分で判断できてしまうと、Generator は「どうせ落ちても pass にしてくれる」という前提で雑な実装をするようになる。これが、Anthropic 公式のハーネス設計記事でも警鐘を鳴らしている現象。

対策として、Evaluator の `status` フィールドは **shell exit code にハードバインド**されています。

```python
# Evaluator の Forbidden patterns(エージェントプロンプトより抜粋)
- **`status` is bound to `exit_code`.** Exit 0 → `pass`. Anything else → `fail`.
  The Evaluator is not allowed to argue that a non-zero exit was
  "not really a failure". This prevents the Anthropic-team problem where
  Evaluators talk themselves into passing broken contracts.
```

この「Evaluator を先に作って、anti-softening rule が本当に強固かを、既知の壊れた実装で smoke test する」というのが、walking skeleton を逆順にした理由です。Generator を先に作ると、この検証ができない。

---

## ゲート設計:段階境界でレビューを回す

コントラクトには `gates` セクションがあり、3 つのゲートで段階的にレビューを挟めます。

```json
"gates": {
  "gate1_planner_review": {
    "enabled": true,
    "reviewers": ["claude-c-suite:cto", "claude-phd-panel:db"]
  },
  "gate2_pre_pr_review": {
    "enabled": true,
    "reviewers": ["claude-c-suite:cso"]
  },
  "gate3_release_audit": {
    "enabled": false,
    "reviewers": []
  }
}
```

### ゲートの位置はどこか

もう1つの設計上の決定として重要なのが、**ゲートは inner loop の中ではなく、phase boundary に置く** という点です。

```
┌─ phase A ─┐  gate1  ┌─ phase C (inner loop) ─┐  gate2  ┌─ phase F ─┐
│  Planner  │ ──────→ │ Generator ↔ Evaluator  │ ──────→ │  PR create │
└───────────┘         └────────────────────────┘         └────────────┘
                                ↑
                        gate はここには入らない
```

Generator ↔ Evaluator の反復ループの中にゲートを挟むと、レビュアーのコストが爆発します(5 iterations × 2 gates = 10 回のレビュー)。代わりに phase 境界にだけ配置し、`[C]` クリティカル findings があったら対応する phase に戻す、という構造にしました。

- **max 2 reviewers per gate**: コスト制御
- **`[C]` だけがループバックをトリガー**: `[W]` warning と `[I]` info は記録されるが、ループバックはしない

### claude-c-suite / claude-phd-panel をレビュアーとして活用

gate1 / gate2 の reviewers には、別途マーケットプレイスで公開している2つのプラグインを利用しています。

- **[claude-c-suite-plugin](https://github.com/JFK/claude-c-suite-plugin)** — CEO / CTO / CSO / CDO / CAIO / CFO / CMO / CIO / COO / CLO / PM / QA Lead / DX Lead の経営幹部レビュー
- **[claude-phd-panel-plugin](https://github.com/JFK/claude-phd-panel-plugin)** — Database Theory / Distributed Systems / Programming Languages / Computer Science / Statistics / Data Science の PhD レベル技術レビュー

ハーネスの gate dispatch テーブルは、これらの slug をそのまま参照します。

```
| Area                         | gate1 reviewer           | gate2 reviewer              |
|------------------------------|--------------------------|------------------------------|
| 新機能、スコープ不明         | `claude-c-suite:pm`      | (skip)                       |
| アーキテクチャ変更           | `claude-c-suite:cto`     | (skip)                       |
| 認証、RBAC、秘密鍵           | `claude-c-suite:cso`     | `claude-c-suite:cso`         |
| スキーマ変更、マイグレーション | `claude-phd-panel:db`    | `claude-phd-panel:db`        |
| ニューラル、埋め込み         | `claude-c-suite:caio`    | `claude-phd-panel:ds`        |
| 非同期、並行処理             | (skip)                   | `claude-phd-panel:dist-sys`  |
```

これにより、「PM 的視点がないまま CTO だけが見た」みたいな盲点が減ります。

---

## memory-cloud をメモリバックエンドに使う意味

ハーネスの価値は、1 回の run ではなく **連続する多数の run の間で累積する** 学習効果にあります。

1. **Planner が過去の類似 issue の contract を recall する** → 同じような受け入れ条件パターンを再利用できる
2. **Evaluator が promotion test で過去の troubleshooting memory を検索する** → 過去に発生したバグの再発を検知すれば、regression テストとして昇格させる
3. **完了ごとに run record を remember する** → 次回の Planner がそれを見て、何が壊れやすいかを学習する

この「run が互いに学び合う」構造には、次の特性を持つメモリバックエンドが必須です。

- **型付きメモリ**: `harness-contract`, `harness-run`, `harness-test-result`, `harness-decision` の namespace で、recall が 1 ステップでフィルタできる
- **意味検索**: context-scoped なクエリ + タグフィルタ
- **永続ワークスペース**: Claude Code セッション、context reset、マシン再起動を跨いで保持される

これらを満たすのが、私自身が開発している [kagura-ai/memory-cloud](https://github.com/kagura-ai/memory-cloud)(FastAPI + Postgres + pgvector + Claude Code MCP 統合) です。セルフホスト可能で、Docker Compose 1 コマンドで立ち上がります。

### メモリ型の名前空間

ハーネス専用に、`harness-*` prefix の型を切りました。既存の `pattern` / `troubleshooting` / `decision` などと衝突しないようにするためです。

| Type | 書き込み元 | importance |
|---|---|---|
| `harness-contract` | `/harness-loop` 完了時 | 0.8 |
| `harness-run` | `/harness-loop` 完了時(全 outcome) | 0.7 |
| `harness-test-result` | Evaluator(参照価値ありの verdict) | 0.5 |
| `harness-decision` | Generator(`[W]` dismissed) | 0.7 |

`type=troubleshooting`(importance 0.9)は **新設ではなく再利用**です。これにより、Planner の過去バグ検索がハーネス発見バグと人間発見バグの両方を自然に拾ってくれます。

---

## 長時間セッションを可能にする「メモリ・サイクル」

5 時間制限や context window 溢れに対処するため、ハーネスは次のサイクルで動くことを前提に設計されています。

```
    session-start → loop → session-summary → /clear → session-start
        ↑                                                │
        └────────────────────────────────────────────────┘
```

1. **`/kagura-memory:session-start`** — 新しい Claude Code セッション開始時に、前回の summary を recall して context を復元
2. **`/harness-loop <issue>`**(や他の作業)— 実作業
3. **`/kagura-memory:session-summary`** — **`/clear` の前に**、今回のセッションで学んだこと、決めたこと、次に引き継ぐことを保存
4. **`/clear`** — context window をフラッシュして 5 時間予算の圧力をリセット
5. 新しい context で **`/kagura-memory:session-start`** に戻る

**load-bearing なルール**: `summary` の前に `clear` してはいけません。`/clear` は破壊的操作で、セッション内の学びがすべて失われます。

ハーネスの park-and-resume 機能(`/harness-loop --resume <run_id>`)はこのサイクルに結びついています。`run_id` は `~/.cache/claude-harness-loop/runs/` に永続化されるので、`/clear` で context を飛ばしても、同じ `run_id` で iteration カウンターと verdict 履歴を引き継いで再開できます。

---

## 6 つの教訓:実際に review round を消費した path drift たち

6 本の PR を連続で出していく過程で、Copilot レビュアーに何度も指摘されて学んだことを共有します。

### 教訓 1: Path drift は「覚えてる layout」で書いてはいけない

PR #251(コントラクト・スキーマ)では、私は `backend/src/api/`, `backend/alembic/`, `backend/src/mcp_server/` といったパスを **memory-cloud の layout の記憶**から書きました。結果、**3 ラウンド分の review コメント** が path drift でした。

- `backend/src/mcp/` と書いたが、実際は `backend/src/mcp_server/`
- `backend/migrations/` と書いたが、実際は `backend/alembic/`
- `backend/src/api/auth/` と書いたが、実際は `backend/src/auth/`

**対策**: パスをファイルに書く前に **必ず `ls <path>` で実在を確認する**。これは memory に保存した durable rule として残しています。

```markdown
# feedback_verify_paths_with_ls.md
When writing repo paths into docs/agents/templates, verify each one
with ls or tree first — never trust memory or guesswork
```

### 教訓 2: Field name drift は copy-paste で 3 ファイルに伝播する

PR #257(Evaluator)で Copilot が指摘したのが、`five_hour.used_percentage` という field name です。正しくは `five_hour_pct`(コントラクトの Forbidden patterns セクションに定義)。私は **同じ間違いを 3 つの sibling ファイルに copy-paste していました**:

- `harness-planner.md`
- `harness-evaluator.md`
- `harness-loop.md`

Copilot は #257 でしか指摘しなかったので、他 2 つは発見されず残っていました。自分で気づいて #253 と #259 にも同じ fix を入れる羽目に。

**対策**: これを機械的に検出するため、Phase 7 で `harness_audit.py` という meta-consistency audit を追加しました(後述)。

### 教訓 3: Walking skeleton の順序は load-bearing

「Evaluator を Generator より先に作る」という決定は、何度も揺らぎそうになりました。Generator のほうが「実作業っぽい」ので、先に作りたくなります。でも anti-softening rule を先に smoke test できなくなるので、この順序は必須でした。

### 教訓 4: Session cycle(start → loop → summary → clear → start)は 1 つでも省略できない

特に summary → clear の順序は load-bearing。summary を省略して clear すると、そのセッションの学びが全部失われます。ハーネスの park-and-resume は、このサイクルが正しく回っていることを前提に設計されています。

### 教訓 5: Contract customization は non-negotiable

ハーネスプラグインは memory-cloud の layout を reference example として同梱していますが、**他のプロジェクトで使うには必ず customization が必要** です。

- `Source areas`: 自分のプロジェクトのトップレベル・コードディレクトリ
- `Channel enum → Makefile target`: 自分の `Makefile` の実在するターゲットに置き換え
- `Area detection rules`: 自分の repo layout の path → area map
- `Memory context name`: 自分の project の context 名

customization を忘れると、「Evaluator が存在しない `make test-integration` を実行しようとして失敗」みたいな、silently wrong な verdict が出ます。README に prominent な customization section を設けて、Quick start の前にその注意喚起を置いています。

### 教訓 6: Issue template がないと Planner が escalate しまくる

ハーネスは「shell で検証可能な受け入れ条件」しか契約に変換できません。自由文の issue を投げると、Planner が「extractable な criteria がありません」と escalate して終わります。

対策として、[memory-cloud の PR #255](https://github.com/kagura-ai/memory-cloud/pulls) で作成した `harness-ready.yml` という GitHub issue form テンプレートを、プラグイン側にも同梱しました。

```yaml
# .github/ISSUE_TEMPLATE/harness-ready.yml(抜粋)
body:
  - type: textarea
    id: acceptance_criteria
    attributes:
      label: Acceptance criteria (verifiable)
      description: |
        Each `- [ ]` becomes one contract entry. Must be answerable
        by running a shell command and checking exit code.
      placeholder: |
        - [ ] POST /contexts returns 403 for cross-workspace access
        - [ ] `make test-integration` exits 0 after the change
    validations:
      required: true
```

---

## 実装フェーズ一覧:6 つの sibling PR

最終的に 6 本の PR を `250-docs/harness-contract` ブランチ上に stacked で積みました。

| Phase | PR | 内容 |
|---|---|---|
| 1 | #251 | `rules/harness-contract.md` — 契約スキーマ(authoritative) |
| 2 | #253 | `agents/harness-planner.md` — Planner subagent |
| 3 | #257 | `agents/harness-evaluator.md` — Evaluator subagent |
| **4** | **(deferred)** | **`agents/harness-generator.md` — Generator subagent(v0.2.0)** |
| 5 | #259 | `commands/harness-loop.md` — トップレベル orchestrator slash command |
| 6 | #261 | `scripts/harness_contract_lint.py` + Makefile + CI — 静的 lint |
| 7 | #263 | `scripts/harness_audit.py` + `/harness-audit` — meta-consistency 監査 |

**Phase 4 Generator は意図的に deferred** しています。先に Phase 5, 6, 7 を出荷して、`/harness-loop --dry-run` で上流パイプラインを smoke test できる状態にしました。Generator が揃うのは v0.2.0 です。

### Phase 6 の lint と Phase 7 の audit の違い

- **Phase 6 `harness-lint`**: 1 ファイル単位の検証(JSON ブロックがパースできるか、per-run contract がスキーマ準拠か)
- **Phase 7 `harness-audit`**: cross-file meta-consistency(path drift, field name drift, Channel enum vs Makefile, recall API shape)

| バグクラス | Phase 6 | Phase 7 |
|---|---|---|
| JSON ブロックがパースしない | ✓ | |
| per-run contract が required field 欠落 | ✓ | |
| **Path drift** | | ✓ |
| **Field-name drift across files** | | ✓ |
| **Channel enum vs Makefile 不一致** | | ✓ |
| **`recall()` API shape 違反** | | ✓ |

Phase 7 の `harness_audit.py` は、実際に教訓 1 と 2 で説明したバグクラスを自動検出します。`[C]/[W]/[I]` 形式で出力し、`[C]` があれば exit 1 を返すので、CI ゲートに組み込めます。

---

## プラグイン化:[claude-harness-loop-plugin](https://github.com/JFK/claude-harness-loop-plugin)

ここまでの成果物を、他プロジェクトでも使えるよう Claude Code マーケットプレイス・プラグインとしてパッケージ化しました。

### プラグイン構成

```
claude-harness-loop-plugin/
├── .claude-plugin/
│   ├── plugin.json          # commands: / agents: / rules: すべて宣言
│   └── marketplace.json
├── .mcp.json.example         # kagura-memory 接続のテンプレート
├── commands/
│   ├── harness-loop.md
│   └── harness-audit.md
├── agents/
│   ├── harness-planner.md
│   └── harness-evaluator.md
├── rules/
│   └── harness-contract.md   # customization 必須(reference は memory-cloud layout)
├── scripts/
│   ├── harness_audit.py       # Phase 7
│   └── harness_contract_lint.py  # Phase 6
├── templates/
│   └── harness-ready.yml      # GitHub issue form
├── .github/workflows/
│   └── lint.yml               # CI で 2 つのスクリプトを回す
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
└── LICENSE
```

Claude Code のプラグイン・マニフェスト・スキーマは、`plugin.json` で `commands:`, `agents:`, `rules:` の 3 つのコンポーネント・ディレクトリを公式にサポートしています([Plugin manifest schema](https://code.claude.com/docs/en/plugins-reference.md#plugin-manifest-schema)参照)。これにより、subagent や rule ファイルもプラグイン経由で auto-load されます。

### インストール手順

```bash
# 1. メモリバックエンド(必須)
#    memory-cloud をセルフホスト → .mcp.json を設定
#    https://github.com/kagura-ai/memory-cloud

# 2. レビュアー・プラグイン(gate1/gate2 用)
/plugin marketplace add JFK/claude-c-suite-plugin
/plugin install claude-c-suite
/plugin marketplace add JFK/claude-phd-panel-plugin
/plugin install claude-phd-panel

# 3. ハーネス本体
/plugin marketplace add JFK/claude-harness-loop-plugin
/plugin install claude-harness-loop
```

依存関係は README に完全なグラフを載せてあります。

```
claude-harness-loop (this plugin)
├── requires: kagura-memory MCP server   (for recall/remember)
├── requires: kagura-memory plugin        (for /kagura-memory:remember)
├── requires: claude-c-suite-plugin      (for gate1/gate2 CxO reviewers)
└── requires: claude-phd-panel-plugin    (for gate1/gate2 PhD reviewers)
```

### プラグイン化で実装した追加の工夫

1. **Dual-mode audit script** — `harness_audit.py` と `harness_contract_lint.py` は、plugin source repo(`rules/...`)と consumer project(`.claude/rules/...`)の両方の layout を自動検出します。plugin 自身の CI では reference path の検証をスキップ(customization 前だから全部欠落するのは意図通り)、consumer では実パスを厳密に検証、という切り分けです。

2. **Contract customization banner** — `rules/harness-contract.md` の先頭に、`⚠ Customize before first use` の大きな警告を付けました。5 項目のチェックリスト + `python3 scripts/harness_audit.py` での verification 手順を同梱。

3. **README の section 順序** — 「やらないと silently 壊れる」セクション(Writing harness-ready issues, Customizing the contract)を Quick start の**前**に配置。新規ユーザーが誤って未設定のまま `/harness-loop` を叩けない構造にしました。

---

## 使い方のワークフロー:issue → PR の1サイクル

プラグインを入れたあとの典型的な流れは次の通りです。

### ステップ 1: upstream triage で issue を選ぶ

```bash
# milestone triage:どの issue にハーネスを投入する価値があるか
/claude-c-suite:pm
```

ハーネスは重量級のツールです(subagent を複数 spawn し、ゲートでレビューを回し、persistent な run record を書く)。「どの issue にハーネスを使うか」を決めるのは `pm` の役割。

### ステップ 2: harness-ready issue を書く

`templates/harness-ready.yml` を自分のプロジェクトに複製して、shell 検証可能な acceptance criteria を書く。

### ステップ 3: ハーネスを回す

```
/harness-loop 234
```

以下が自動的に進行します。

1. 事前チェック(5h rate limit, issue state, branch hygiene, cache 書き込み可)
2. **Phase A**: Planner → `contract.json` 作成
3. **Phase B**: gate1(planner review)— `[C]` あれば Phase A に戻る
4. **Phase C**: (Generator → Evaluator)\* — `summary.iteration_complete` まで反復、全 budget breaker を監視
5. **Phase D**: `/quality` + `/self-review` — `[C]` あれば Phase C に戻る
6. **Phase E**: gate2(pre-PR review)
7. **Phase F**: `gh pr create`
8. **Phase G**: gate3(release audit、release ラベルがある場合のみ)
9. **Persist**: `/kagura-memory:remember` で run record を保存

### ステップ 4: 長時間作業なら session cycle を回す

```bash
# セッション開始
/kagura-memory:session-start

# 作業(ハーネス含む)
/harness-loop 234
/harness-loop 235

# セッション終了前に保存してから clear
/kagura-memory:session-summary
/clear

# 次セッション
/kagura-memory:session-start
/harness-loop 234 --resume hr-20260408-001  # 前のセッションの続き
```

---

## まとめと今後の展開

### 今回作ったものの総括

- **Claude Code プラグイン** として、issue → PR を自律化する Planner / Evaluator / Generator ハーネスを構築
- 6 本の PR を stacked で積んで、Phase 1, 2, 3, 5, 6, 7 を出荷(Phase 4 Generator は v0.2.0)
- 6 つの具体的な教訓(path drift, field name drift, walking skeleton order, session cycle, contract customization, issue template)を durable rule として memory と README に残した
- 依存スタック: memory-cloud(メモリ)+ claude-c-suite-plugin / claude-phd-panel-plugin(ゲートレビュアー)

### リポジトリ

- 🔗 [JFK/claude-harness-loop-plugin](https://github.com/JFK/claude-harness-loop-plugin) — 本記事のハーネス本体
- 🔗 [kagura-ai/memory-cloud](https://github.com/kagura-ai/memory-cloud) — メモリバックエンド(セルフホスト)
- 🔗 [JFK/claude-c-suite-plugin](https://github.com/JFK/claude-c-suite-plugin) — gate1/gate2 CxO レビュアー
- 🔗 [JFK/claude-phd-panel-plugin](https://github.com/JFK/claude-phd-panel-plugin) — gate1/gate2 PhD レビュアー

### 次の一手(v0.2.0 で入る予定)

1. **Phase 4 Generator の実装** — 現状は `--dry-run` でしか回せない
2. **harness_audit.py の拡張** — reviewer slug 検証、slash command 名 drift 検出、memory type 衝突検知
3. **USAGE.md と日本語版 README** — より詳しいレシピを分離
4. **CI の強化** — plugin install test を throwaway project で実施

### もし試してみたい人へ

本プラグインは現在 v0.1.0 の pilot フェーズです。「issue を投げて PR が出てくる」最短ワークフローを実感できますが、以下の点に注意してください。

- **Phase 4 Generator は未実装** のため、`--dry-run` までしか動きません。完全な自律サイクルは v0.2.0 で
- **contract customization は必須** です。reference は memory-cloud 向けに hardcoded されているので、自分のプロジェクトの layout に合わせて編集してから使ってください
- **メモリバックエンドのセルフホスト** が必要です。Docker Compose 1 コマンドで立ち上がります

フィードバックや改善提案、Phase 4 Generator への PR は大歓迎です。

---

## おまけ:個人的に面白かった設計上の気づき

最後に、実装していて「これは面白いな」と思った点を3つだけ。

1. **Anti-softening rule は LLM ハーネスの "hard boundary"** — exit code という不可逆な signal に `status` をバインドするだけで、Evaluator が自分自身を甘く判定できなくなる。この"硬さ"がシステム全体の信頼性の土台になっている。

2. **Memory を持つハーネスは run が増えるほど賢くなる** — 1 回目の run は何も知らないが、10 回目の Planner は過去の troubleshooting を recall できる。compounding effect のために、メモリバックエンドが「あれば良い」ではなく「必須」になる。

3. **Path drift は LLM 時代の最大の敵** — 人間は「うろ覚え」でも大体動くが、LLM が生成した path reference は、1 文字違いでも silent failure になる。`ls` で事前検証する discipline と、`harness_audit.py` のような機械的検出の組み合わせでしか防げない。

最後まで読んでいただきありがとうございました。Claude Code で開発を自律化したい方の参考になれば嬉しいです。

---

**タグ**: `Claude`, `ClaudeCode`, `自動化`, `プラグイン`, `開発環境`, `AI`, `MCP`, `LLMエージェント`
