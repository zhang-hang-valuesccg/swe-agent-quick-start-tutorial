---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  :root {
    --bg: #f6f1e8;
    --bg-2: #ebe4d7;
    --ink: #172033;
    --muted: #5f6b83;
    --panel: rgba(255, 255, 255, 0.82);
    --panel-strong: rgba(255, 255, 255, 0.96);
    --line: rgba(23, 32, 51, 0.12);
    --teal: #0ea5a4;
    --cyan: #2fc7d5;
    --rose: #ff607d;
    --blue: #73a4ff;
    --gold: #f5c15b;
    --deep: #1f2d4a;
    --deep-2: #10192c;
  }

  section {
    font-family: "Aptos", "Hiragino Sans", "Yu Gothic UI", sans-serif;
    color: var(--ink);
    background:
      radial-gradient(circle at top right, rgba(47, 199, 213, 0.18), transparent 28%),
      radial-gradient(circle at bottom left, rgba(255, 96, 125, 0.14), transparent 24%),
      linear-gradient(140deg, var(--bg) 0%, #f8f5ef 46%, var(--bg-2) 100%);
    padding: 52px 64px 46px;
    line-height: 1.35;
  }

  section.lead,
  section.section,
  section.appendix {
    color: #f5f7fb;
  }

  section.lead {
    background:
      radial-gradient(circle at top left, rgba(47, 199, 213, 0.34), transparent 28%),
      radial-gradient(circle at bottom right, rgba(255, 96, 125, 0.28), transparent 26%),
      linear-gradient(135deg, #14203a 0%, #16264a 42%, #0d172a 100%);
  }

  section.section,
  section.appendix {
    background:
      radial-gradient(circle at top right, rgba(47, 199, 213, 0.24), transparent 28%),
      linear-gradient(135deg, #132340 0%, #1a2c55 50%, #162138 100%);
  }

  h1, h2, h3 {
    font-family: "Aptos Display", "Hiragino Sans", "Yu Gothic UI", sans-serif;
    margin: 0 0 18px;
    letter-spacing: -0.03em;
  }

  h1 {
    font-size: 2.12em;
    color: #0f1930;
  }

  section.lead h1,
  section.section h1,
  section.appendix h1 {
    color: #f8fbff;
  }

  h2 {
    font-size: 1.54em;
  }

  p, li {
    font-size: 0.95em;
  }

  ul {
    margin: 0.35em 0 0;
    padding-left: 1.1em;
  }

  strong {
    color: #0b5a68;
  }

  section.lead strong,
  section.section strong,
  section.appendix strong {
    color: #9ff5ff;
  }

  code {
    font-family: "Cascadia Code", "Consolas", monospace;
    background: rgba(15, 23, 42, 0.08);
    padding: 0.1em 0.3em;
    border-radius: 0.3em;
    font-size: 0.9em;
  }

  section.lead code,
  section.section code,
  section.appendix code {
    background: rgba(255, 255, 255, 0.12);
  }

  pre {
    margin: 0.5em 0 0;
    background: linear-gradient(135deg, #0a1530 0%, #0e1d40 100%);
    color: #f7fbff;
    border-radius: 16px;
    padding: 16px 18px;
    border: 1px solid rgba(159, 245, 255, 0.14);
    box-shadow: 0 12px 30px rgba(17, 24, 39, 0.18);
  }

  pre code {
    background: transparent;
    padding: 0;
    font-size: 0.8em;
    line-height: 1.35;
    color: #f7fbff;
  }

  pre code .token.keyword,
  pre code .hljs-keyword {
    color: #ff9b54 !important;
    font-weight: 700;
  }

  pre code .token.string,
  pre code .token.attr-value,
  pre code .hljs-string {
    color: #9ae6ff !important;
  }

  pre code .token.punctuation,
  pre code .token.operator,
  pre code .hljs-punctuation,
  pre code .hljs-operator {
    color: #dbe7ff !important;
  }

  pre code .token.variable,
  pre code .token.function,
  pre code .hljs-variable,
  pre code .hljs-title {
    color: #f7fbff !important;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 12px;
    font-size: 0.87em;
    background: var(--panel-strong);
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 10px 24px rgba(23, 32, 51, 0.08);
  }

  th, td {
    border: 1px solid rgba(23, 32, 51, 0.08);
    padding: 12px 14px;
    text-align: left;
    vertical-align: top;
  }

  th {
    background: rgba(14, 165, 164, 0.12);
  }

  .eyebrow {
    display: inline-block;
    margin-bottom: 12px;
    padding: 6px 10px;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.14);
    color: #b9f8ff;
    font-size: 0.42em;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }

  .lead-copy {
    max-width: 920px;
    font-size: 1.05em;
    color: rgba(245, 247, 251, 0.92);
  }

  .cards,
  .two-cards,
  .three-cards,
  .triad,
  .split,
  .metrics {
    display: grid;
    gap: 16px;
    margin-top: 18px;
  }

  .cards,
  .three-cards,
  .triad,
  .metrics {
    grid-template-columns: repeat(3, 1fr);
  }

  .two-cards,
  .split {
    grid-template-columns: repeat(2, 1fr);
  }

  .card,
  .mini-card,
  .panel,
  .kpi {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: 20px;
    padding: 18px 20px;
    box-shadow: 0 12px 28px rgba(23, 32, 51, 0.08);
  }

  .card h3,
  .mini-card h3,
  .panel h3,
  .kpi h3 {
    margin: 0 0 10px;
    font-size: 0.88em;
    color: #14213b;
  }

  .card p,
  .mini-card p,
  .panel p,
  .kpi p {
    margin: 0;
    font-size: 0.78em;
    color: var(--muted);
  }

  .loop-step {
    position: relative;
    overflow: hidden;
  }

  .loop-step::before {
    content: "";
    position: absolute;
    inset: 0 auto 0 0;
    width: 6px;
    border-radius: 20px 0 0 20px;
    background: linear-gradient(180deg, var(--teal), var(--cyan));
  }

  .loop-step:nth-child(2)::before {
    background: linear-gradient(180deg, var(--blue), #9cc0ff);
  }

  .loop-step:nth-child(3)::before {
    background: linear-gradient(180deg, var(--rose), #ff8ca2);
  }

  .loop-step:nth-child(4)::before {
    background: linear-gradient(180deg, var(--gold), #ffd98c);
  }

  .loop-step:nth-child(5)::before {
    background: linear-gradient(180deg, var(--deep), #4f648f);
  }

  .loop-step:nth-child(6)::before {
    background: linear-gradient(180deg, #8b5cf6, #c084fc);
  }

  .label {
    display: inline-block;
    margin-bottom: 8px;
    padding: 4px 8px;
    border-radius: 999px;
    background: rgba(14, 165, 164, 0.12);
    font-size: 0.56em;
    font-weight: 700;
    letter-spacing: 0.05em;
    color: #0b5a68;
    text-transform: uppercase;
  }

  .big-line {
    margin: 8px 0 0;
    font-size: 1.2em;
    font-weight: 700;
    color: #0f1930;
  }

  .muted {
    color: var(--muted);
  }

  .checklist li {
    margin-bottom: 8px;
  }

  .stack-wrap {
    display: grid;
    grid-template-columns: 1.2fr 0.8fr;
    gap: 20px;
    align-items: start;
    margin-top: 12px;
  }

  .stack-box,
  .stack-box-wide {
    background: var(--panel-strong);
    border: 1px solid var(--line);
    border-radius: 24px;
    padding: 18px;
    box-shadow: 0 14px 30px rgba(23, 32, 51, 0.08);
  }

  .stack-title {
    margin-bottom: 12px;
    font-size: 0.74em;
    font-weight: 700;
    color: #14213b;
    letter-spacing: 0.04em;
    text-transform: uppercase;
  }

  .stack-divider {
    margin: 10px 0 8px;
    padding: 4px 10px;
    border-radius: 999px;
    font-size: 0.55em;
    font-weight: 800;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  .stack-divider.always {
    background: rgba(14, 165, 164, 0.12);
    color: #0b5a68;
  }

  .stack-divider.optional {
    background: rgba(115, 164, 255, 0.16);
    color: #274c8d;
  }

  .stack-divider.work {
    background: rgba(201, 122, 167, 0.14);
    color: #7b3a63;
  }

  .layer {
    border-radius: 12px;
    padding: 10px 12px;
    margin-bottom: 10px;
    font-size: 0.72em;
    font-weight: 700;
    color: #162138;
  }

  .system { background: #f2ede3; }
  .tools { background: #dfe4ea; }
  .mcp { background: #ff7a96; color: #fff; }
  .inst { background: #d5e8ff; }
  .skill-meta { background: #d8d9ff; }
  .skill-body { background: #e8d8ff; }
  .msg { background: #4cd1df; color: #fff; }
  .free { background: #c97aa7; color: #fff; min-height: 118px; }
  .free.big { min-height: 168px; }
  .compact { background: #34435f; color: #fff; font-size: 0.66em; line-height: 1.15; }

  section.context-window {
    padding-bottom: 18px;
  }

  section.context-window .stack-wrap {
    margin-top: 6px;
    gap: 12px;
  }

  section.context-window .stack-title {
    margin-bottom: 8px;
    font-size: 0.64em;
  }

  section.context-window .stack-divider {
    margin: 6px 0 5px;
    padding: 3px 8px;
    font-size: 0.46em;
  }

  section.context-window .layer {
    margin-bottom: 6px;
    padding: 6px 10px;
    font-size: 0.63em;
  }

  section.context-window .free.big {
    min-height: 72px;
  }

  section.context-window .stack-box {
    padding: 14px;
  }

  section.context-window .checklist {
    margin-top: 0;
    padding-left: 0.95em;
  }

  section.context-window .checklist li {
    margin-bottom: 6px;
    font-size: 0.82em;
  }

  .context-lanes {
    display: grid;
    grid-template-columns: 1.05fr 1.05fr 0.9fr;
    gap: 14px;
    margin-top: 10px;
  }

  .context-lane {
    background: var(--panel-strong);
    border: 1px solid var(--line);
    border-radius: 22px;
    padding: 14px;
    box-shadow: 0 14px 30px rgba(23, 32, 51, 0.08);
    min-height: 332px;
    display: flex;
    flex-direction: column;
  }

  .context-lane-title {
    margin-bottom: 10px;
    font-size: 0.68em;
    font-weight: 800;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  .context-lane-title.always {
    color: #0b5a68;
  }

  .context-lane-title.optional {
    color: #274c8d;
  }

  .context-lane-title.work {
    color: #7b3a63;
  }

  .context-lane .layer {
    margin-bottom: 8px;
    padding: 8px 10px;
    font-size: 0.66em;
  }

  .context-lane.optional-lane .layer {
    min-height: 44px;
  }

  .context-lane.optional-lane .msg {
    min-height: 64px;
  }

  .context-lane.optional-lane .mcp {
    min-height: 40px;
  }

  .context-lane.optional-lane .skill-body {
    min-height: 40px;
  }

  .context-lane .free.fill {
    flex: 1;
    min-height: 148px;
  }

  .context-takeaways {
    display: grid;
    grid-template-columns: 1.05fr 1.05fr 0.9fr;
    gap: 14px;
    margin-top: 12px;
  }

  .context-takeaways .mini-card {
    padding: 14px 16px;
  }

  .context-takeaways .mini-card h3 {
    margin-bottom: 8px;
    font-size: 0.72em;
  }

  .context-takeaways .mini-card p {
    font-size: 0.7em;
  }

  .context-compare {
    display: grid;
    grid-template-columns: 1fr 120px 1fr;
    gap: 12px;
    margin-top: 14px;
    align-items: stretch;
  }

  .context-compare .stack-box-wide {
    display: flex;
    flex-direction: column;
    min-height: 430px;
  }

  .handoff-arrows {
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 18px;
  }

  .handoff-arrow {
    padding: 10px 8px;
    border-radius: 18px;
    background: rgba(255, 255, 255, 0.72);
    border: 1px solid var(--line);
    text-align: center;
    box-shadow: 0 10px 24px rgba(23, 32, 51, 0.06);
  }

  .handoff-arrow strong {
    display: block;
    margin-bottom: 4px;
    font-size: 1.1em;
    color: #274c8d;
  }

  .handoff-arrow span {
    display: block;
    font-size: 0.62em;
    font-weight: 700;
    color: var(--muted);
  }

  .context-compare .layer {
    display: flex;
    align-items: center;
  }

  .context-compare .layer:last-child {
    margin-bottom: 0;
  }

  .context-compare .compare-h-sm {
    min-height: 34px;
  }

  .context-compare .compare-h-md {
    min-height: 46px;
  }

  .context-compare .compare-h-lg {
    min-height: 82px;
  }

  .context-compare .compare-h-xl {
    min-height: 156px;
  }

  .context-compare .compare-fill-1 {
    flex: 1 1 0;
  }

  .context-compare .compare-fill-2 {
    flex: 2 1 0;
  }

  .context-compare .compare-fill-3 {
    flex: 3 1 0;
  }

  .compare-head {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    margin-bottom: 10px;
  }

  .compare-head strong {
    color: #132340;
    font-size: 1.02em;
  }

  .compare-head span {
    color: var(--muted);
    font-size: 0.7em;
  }

  .pill-line {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
  }

  .pill {
    padding: 6px 10px;
    border-radius: 999px;
    background: rgba(14, 165, 164, 0.12);
    color: #0b5a68;
    font-size: 0.62em;
    font-weight: 700;
  }

  .decision {
    display: grid;
    grid-template-columns: 0.8fr 1.2fr 1.1fr;
    gap: 14px;
    margin-top: 16px;
  }

  .decision .mini-card {
    padding: 16px 18px;
  }

  .prompt-box {
    border-radius: 18px;
    padding: 18px 20px;
    background: var(--panel-strong);
    border: 1px solid var(--line);
    box-shadow: 0 12px 28px rgba(23, 32, 51, 0.08);
    margin-top: 14px;
    font-size: 0.82em;
  }

  .flow {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 12px;
    margin-top: 16px;
  }

  .flow.flow-4 {
    grid-template-columns: repeat(4, 1fr);
  }

  .flow .mini-card {
    min-height: 122px;
  }

  .flow .mini-card h3 {
    font-size: 0.76em;
  }

  .prework-grid {
    display: grid;
    grid-template-columns: 0.8fr 1.25fr 0.95fr;
    gap: 18px;
    margin-top: 18px;
  }

  .prework-grid .panel {
    background: rgba(255, 255, 255, 0.1);
    border-color: rgba(255, 255, 255, 0.14);
    color: #f5f7fb;
    box-shadow: none;
  }

  .prework-grid .panel h3 {
    color: #f5fbff;
  }

  .prework-grid .panel p,
  .prework-grid .panel li {
    color: rgba(245, 247, 251, 0.88);
  }

  .prework-grid pre {
    background: rgba(8, 12, 24, 0.82);
    box-shadow: none;
  }

  .footnote {
    margin-top: 12px;
    font-size: 0.54em;
    color: rgba(23, 32, 51, 0.6);
  }

  section.appendix .footnote {
    color: rgba(245, 247, 251, 0.7);
  }

  .small {
    font-size: 0.76em;
  }
---

<!-- _class: lead -->

<div class="eyebrow">Shared Session / Claude Code</div>

# 一緒にコーディングエージェントを始めようの会

<div class="lead-copy">
<strong>原理とコンテキスト設計</strong>を押さえてから、
<strong>Claude Code を動かし</strong>、<strong>実装フロー</strong>まで
</div>

---

## 今日のゴールと流れ

<div class="big-line">
最重要目的: <strong>理解しきってから始める</strong>ではなく、<strong>まずはやってみよう</strong>
</div>

<div class="metrics">
  <div class="kpi">
    <h3>1. コーディングエージェントとは</h3>
    <p>Agentic Loop/Tool Call/Handoff</p>
  </div>
  <div class="kpi">
    <h3>2. コンテキスト設計</h3>
    <p>コーディングエージェント利用の要点とその本質</p>
  </div>
  <div class="kpi">
    <h3>3. とにかく動かす</h3>
    <p>Bedrockを通じてClaude Codeを立ち上げる</p>
  </div>
</div>

<div class="two-cards">
  <div class="card">
    <h3>本編</h3>
    <p>原理 → コンテキスト設計 → セットアップ → デモ</p>
  </div>
  <div class="card">
    <h3>付録</h3>
    <p>コマンド、手順など</p>
  </div>
</div>

---

## コーディングエージェントの中核は `Agentic Loop`

<div class="big-line">
返答して終わるのではなく
<strong>観測 → 判断 → 実行 → 検証</strong>を回し続ける
</div>

<div class="cards">
  <div class="card loop-step">
    <div class="label">Observe</div>
    <h3>いま何が起きているかを見る</h3>
    <p>repo、テスト、ログ、差分を見る</p>
  </div>
  <div class="card loop-step">
    <div class="label">Plan</div>
    <h3>次の一手を決める</h3>
    <p>方針と done 条件を決め、必要なら <code>plan.md</code> などに固定する</p>
  </div>
  <div class="card loop-step">
    <div class="label">Act</div>
    <h3>ツールを使って進める</h3>
    <p>読む、検索する、テストする、編集する</p>
  </div>
  <div class="card loop-step">
    <div class="label">Verify</div>
    <h3>結果でループを閉じる</h3>
    <p>結果で判断し、必要なら次のループへ戻る</p>
  </div>
  <div class="card loop-step">
    <div class="label">Done</div>
    <h3>どこで止まるかを決める</h3>
    <p>テストが通る、対象範囲だけ変わる、完了条件を満たす</p>
  </div>
  <div class="card loop-step">
    <div class="label">Stop</div>
    <h3>中止条件も先に決める</h3>
    <p>反復上限、タイムアウト、連続失敗、確認待ちで止める</p>
  </div>
</div>



---

## チャットボットとの違い

<div class="two-cards">
  <div class="card">
    <h3>（少し前までの）チャットボット</h3>
    <p>質問に答える</p>
    <div class="pill-line">
      <span class="pill">1往復で終わりやすい</span>
      <span class="pill">自分では見に行けない</span>
    </div>
  </div>
  <div class="card">
    <h3>コーディングエージェント</h3>
    <p>理想状態を宣言し、現実との差分を埋める</p>
    <div class="pill-line">
      <span class="pill">何周も回る</span>
      <span class="pill">観測して更新する</span>
    </div>
  </div>
</div>

<div class="prompt-box">
  チャットボット：1往復の応答<br>
  コーディングエージェント：理想状態を宣言的に定義し現実をそこへ近づける <strong>Reconciliation Loop（再調整ループ）</strong>
</div>


---

## `Tool Call`：ツール呼び出し

<div class="big-line">
コーディングエージェントが外部機能を呼び出す仕組み
</div>

<div class="two-cards">
  <div class="card">
    <h3>位置づけ</h3>
    <p>Agentic Loop の <strong>Act</strong> で実際に手を動かす部分</p>
  </div>
  <div class="card">
    <h3>例えば</h3>
    <p>ファイル操作、パターン検索、Web検索、正規表現検索など</p>
  </div>
</div>

<div class="prompt-box">
  <strong>Bash</strong> = テスト、ビルド、git操作<br>
  <strong>Read / Write / Edit</strong> = ファイルの読み書き<br>
  <strong>Glob</strong> = ファイルパスのパターン探索<br>
  <strong>Grep</strong> = コードベース内の正規表現検索<br>
  <strong>WebSearch</strong> = リアルタイム情報取得
</div>

---

## `Handoff`： エージェント間の委譲

<div class="big-line">
<strong>重い探索などを別コンテキストに逃がし、要約だけやり取りする</strong>
</div>

<div class="two-cards">
  <div class="card">
    <h3>なぜ</h3>
    <p>探索中のノイズでメインの文脈を汚さないため</p>
  </div>
  <div class="card">
    <h3>どう動くか</h3>
    <p>Main Agent が委譲し、Sub-Agent が探索し、要点だけ戻す</p>
  </div>
</div>

<div class="prompt-box">
  一例：Main Agent → Sub-Agent に探索を委譲 → <strong>要約だけ返す</strong> → Main Agent が次を決める
</div>

---

## コーディングエージェントの要点：`コンテキスト設計`

<div class="big-line">
モデルの頭の良さだけではなく、<strong>今コンテキストウィンドウに何を載せているか</strong>で結果が変わる
</div>

<div class="three-cards">
  <div class="card">
    <h3>載せる</h3>
    <p>必要な仕様と done 条件を先に置く</p>
  </div>
  <div class="card">
    <h3>分ける</h3>
    <p>本線と別作業を同じ窓に混ぜない</p>
  </div>
  <div class="card">
    <h3>捨てる</h3>
    <p>会話履歴をクリア・圧縮し、余白を確保する</p>
  </div>
</div>

<div class="prompt-box">
  <strong>「今のコンテキストに何が入っているのか」</strong>を（曖昧のままでも）意識しましょう
</div>

---

## `コンテキスト`：コーディングエージェントに文脈を与えるもの

<div class="two-cards">
  <div class="card">
    <h3>System prompt</h3>
    <p>プロダクト側が渡す土台、役割、制約、ツールメタデータなど</p>
    <code>あなたは凄腕のシニアエンジニアだ！</code>
  </div>
  <div class="card">
    <h3>インストラクションファイル</h3>
    <p><code>CLAUDE.md</code>：repo 側で足す文脈、コーディング規約、進め方、チームの約束</p>
  </div>
</div>

<div class="prompt-box">
  <code>CLAUDE.md</code> 例

```md
# デモアプリ
これはTypeScrptのデモアプリだ

## TypeScript Convention
- any はぜｔｔｔったい使うな
- アロー関数を使え
```
</div>

---



<!-- _class: context-window -->

## コンテキストウィンドウの中身（イメージ・諸説あり）

<div class="context-lanes">
  <div class="context-lane">
    <div class="context-lane-title always">Always loaded</div>
    <div class="layer system">System prompt</div>
    <div class="layer tools">System tools</div>
    <div class="layer inst">CLAUDE.md</div>
    <div class="layer skill-meta">Skill meta</div>
    <div class="layer mcp">MCP meta</div>
  </div>
  <div class="context-lane optional-lane">
    <div class="context-lane-title optional">Selective</div>
    <div class="layer mcp">MCP tools</div>
    <div class="layer skill-body">Skill body / refs</div>
    <div class="layer msg">Messages</div>
  </div>
  <div class="context-lane">
    <div class="context-lane-title work">Work budget</div>
    <div class="layer free fill">Free space</div>
    <div class="layer compact">Compact buffer</div>
  </div>
</div>

<div class="context-takeaways">
  <div class="mini-card">
    <h3>固定費</h3>
    <p><strong>CLAUDE.md</strong> や Skill meta、MCP meta は最初から読み込む</p>
  </div>
  <div class="mini-card">
    <h3>セッション利用</h3>
    <p>MCP tools や Skill本文 は使う時だけ読み込む</p>
  </div>
  <div class="mini-card">
    <h3>余剰スペース</h3>
    <p>固定費が重いほど、作業に使える余白は減る</p>
  </div>
</div>

---

## メインセッションとサブエージェントの関係

<div class="context-compare">
  <div class="stack-box-wide">
    <div class="compare-head">
      <strong>メイン</strong>
      <span>会話につれて膨れ上がる</span>
    </div>
    <div class="layer system compare-h-sm">System prompt</div>
    <div class="layer tools compare-h-md">Shared tools</div>
    <div class="layer inst compare-h-sm">Instructions</div>
    <div class="layer msg compare-h-lg compare-fill-3">Long history</div>
    <div class="layer free compare-h-md compare-fill-1">Free space</div>
  </div>
  <div class="handoff-arrows">
    <div class="handoff-arrow">
      <strong>→</strong>
      <span>タスク / 制約</span>
    </div>
    <div class="handoff-arrow">
      <strong>←</strong>
      <span>結果サマリー</span>
    </div>
  </div>
  <div class="stack-box-wide">
    <div class="compare-head">
      <strong>サブエージェント</strong>
      <span>独立した別窓</span>
    </div>
    <div class="layer system compare-h-sm">Role</div>
    <div class="layer tools compare-h-sm">Restricted tools</div>
    <div class="layer inst compare-h-sm">Task rules</div>
    <div class="layer msg compare-h-md compare-fill-1">Task brief</div>
    <div class="layer free compare-h-xl compare-fill-3">More free space</div>
  </div>
</div>

---

## インストラクションファイル / サブエージェント / スキル

<div class="big-line">
どれもコンテキストを「いつ入れる・どこに入れる・なにを入れる」の手段
</div>

<div class="three-cards">
  <div class="card">
    <h3>インストラクションファイル</h3>
    <p><strong>CLAUDE.md </strong>常時ロードする前提</p>
  </div>
  <div class="card">
    <h3>サブエージェント</h3>
    <p><strong>別窓に分離</strong>して本線を軽くする</p>
  </div>
  <div class="card">
    <h3>スキル</h3>
    <p><strong>再利用できる文脈パッケージ</strong></p>
  </div>
</div>

<div class="prompt-box">
  違うのは載せる場所だけ
  <strong>常時載せる / 別窓に逃がす / 必要時だけ読む</strong>
</div>

---

## `MCP` と `スキル` の使い分け

<div class="decision">
  <div class="mini-card">
    <h3>MCP</h3>
    <p>外部ツールなどに<strong>接続する</strong></p>
  </div>
  <div class="mini-card">
    <h3>Skill</h3>
    <p>進め方・参考情報・前例を<strong>教える</strong></p>
  </div>
  <div class="mini-card">
    <h3>MCP + Skill</h3>
    <p><strong>接続</strong>と<strong>手順</strong>をセットにする</p>
  </div>
</div>

<div class="prompt-box">
  Skill の <strong>Progressive disclosure（段階的開示）</strong>:
  固定費はメタデータだけで、
  <code>SKILL.md</code> の本文や追加の参照ファイルは、関連した時だけ読む。つまり Skill は、長い手順、参照や知識を<strong>畳んでおき、必要になった時だけ展開する</strong>ための仕組み
  <br>
  <br>
  （あくまで持論）プログラムの<strong>カプセル化（Encapsulation）</strong>のように、<strong>プロンプトをモジュール</strong>として扱う思想だ
</div>

<div class="prompt-box">
  迷ったら：
  <strong>外部接続は MCP / 手順の再利用・階層化は Skill</strong>
  <br>
  コンテキスト管理観点から、ツール系はコンテキストを圧迫しやすいので<strong>「MCPは重くなりがち」</strong>という観点を常に意識してください
</div>

---

## CLAUDE.md、MCP、SKIIL.md、etc.

<div class="big-line">
これらを入れないとコーディングエージェント使えないの？
</div>
<div class="prompt-box">
  <strong>否。</strong>まったく設定しない<strong>バニラ</strong>状態でも十分使えるので、なにも考えずに始めちゃってください
  <br>
  <br>
  大事な前提：<strong><code>Claude is already very smart. Only add context Claude doesn't already have. </code></strong>
  <br>
  　　　　　　ーー Claude はそのままでも賢い。「知り得ない文脈」だけ教えましょう。
</div>

---

## 質問コーナー

---

## Claude Code セットアップ全体像

<div class="cards">
  <div class="card">
    <h3>Step 1</h3>
    <p><code>Claude Code</code>をインストール</p>
  </div>
  <div class="card">
    <h3>Step 2</h3>
    <p>環境変数 ＋ Bedrock で起動する</p>
  </div>
  <div class="card">
    <h3>Step 3</h3>
    <p><code>~/.claude/settings.json</code> で設定を永続化させる</p>
  </div>
</div>

<div class="two-cards">
  <div class="card">
    <h3>この本編で扱う範囲</h3>
    <p>Claude Code 側の設定だけ、AWS の <code>profile</code> と <code>login</code> は事前準備で</p>
  </div>
  <div class="card">
    <h3>前提</h3>
    <p>有効な AWS 認証情報があり、<code>AWS_PROFILE</code> で Bedrock に到達できる状態</p>
  </div>
</div>

---

## Claude Code のインストール

```bash
# bash
curl -fsSL https://claude.ai/install.sh | bash
claude --version # 確認
```

```powershell
# powershell
irm https://claude.ai/install.ps1 | iex 
claude --version # 確認
```

https://code.claude.com/docs/ja/setup#native-install-recommended

---

## Claude Code on Bedrock: まずはコマンドラインだけで起動

```bash
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=us-east-1
export AWS_PROFILE=my-sandbox
export ANTHROPIC_MODEL='global.anthropic.claude-sonnet-4-5-20250929-v1:0' # デフォルト
export ANTHROPIC_SMALL_FAST_MODEL='us.anthropic.claude-haiku-4-5-20251001-v1:0' # デフォルト
aws sso login --profile my-sandbox # AWS側認証
claude # 起動コマンド
```

```powershell
$env:CLAUDE_CODE_USE_BEDROCK="1"
$env:AWS_REGION="us-east-1"
$env:AWS_PROFILE="my-sandbox"
aws sso login --profile my-sandbox # AWS側認証
claude # 起動コマンド
```

https://code.claude.com/docs/ja/amazon-bedrock

<div class="footnote">チーム契約は <code>/login</code>で</div>

---

## Claude Code on Bedrock: 設定ファイルで永続化

```bash
# bash
mkdir -p ~/.claude
echo '{"env":{"CLAUDE_CODE_USE_BEDROCK":"1","AWS_REGION":"us-east-1","AWS_PROFILE":"my-sandbox"}}' > ~/.claude/settings.json
```

```powershell
# powershell
New-Item -ItemType Directory -Force "$HOME/.claude" | Out-Null
'{"env":{"CLAUDE_CODE_USE_BEDROCK":"1","AWS_REGION":"us-east-1","AWS_PROFILE":"my-sandbox"}}' | Set-Content "$HOME/.claude/settings.json"
```

<div class="footnote"><code>~/.claude/settings.json</code>はプロジェクト内の<code>./claude/settings.json</code>、<code>~/.bashrc</code>やコマンド引数などにオーバーライトされるので要注意</div>

---

## サブスク/Bedrock 権限がない人向け: 提供 API で設定

<div class="big-line">
運営から <code>ANTHROPIC_BASE_URL</code> と <code>ANTHROPIC_AUTH_TOKEN</code> を配布
</div>

```bash
# bash
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=ap-northeast-1
export AWS_BEARER_TOKEN_BEDROCK='dummy'
claude
```

```powershell
# powershell
$env:CLAUDE_CODE_USE_BEDROCK="1"
$env:AWS_REGION="ap-northeast-1"
$env:AWS_BEARER_TOKEN_BEDROCK="dummy"
claude
```

<div class="footnote">この方法では Bedrock 用の環境変数は不要</div>

---

## 最初の起動とハマりどころ

<div class="two-cards">
  <div class="card">
    <h3>起動できない</h3>
    <p><code>claude --version</code> でインストールを確認する</p>
  </div>
  <div class="card">
    <h3>Bedrock エラー</h3>
    <p>環境変数や設定ファイル（<code>~/.claude</code>など）を確認</p>
  </div>
</div>

<div class="two-cards">

  <div class="card">
    <h3>付録</h3>
    <p>AWS まわり事前準備やコピペ用コマンド集は付録を確認</p>
  </div>
</div>

---

## ライブデモ: `plan → review → implement → revise`

<div class="flow flow-4">
  <div class="mini-card">
    <h3>1. Plan</h3>
    <p>要件を定義し、<code>plan.md</code> 生成</p>
  </div>
  <div class="mini-card">
    <h3>2. Review</h3>
    <p>プランを修正</p>
  </div>
  <div class="mini-card">
    <h3>3. Implement</h3>
    <p><code>plan.md</code> 通り実装する</p>
  </div>
  <div class="mini-card">
    <h3>4. Revise</h3>
    <p>要件追加、プログラム改修</p>
  </div>
</div>

<div class="two-cards">
  <div class="card">
    <h3>題材</h3>
    <p>購買承認プロセス</p>
  </div>
  <div class="card">
    <h3>見せたいこと</h3>
    <p>コード生成だけでなく、plan を先に作り、追加要件で もう 1 周する</p>
  </div>
</div>


---

## `plan.md` と `プランモード`

<div class="two-cards">
  <div class="card">
    <h3><code>plan.md</code></h3>
    <p>記録にドキュメントとして残す、<strong>人間もAIも読める</strong></p>
  </div>
  <div class="card">
    <h3>プランモード</h3>
    <p>コーディングエージェント内部でプランを作成し、プランに沿って実行する</p>
  </div>
</div>

<div class="prompt-box">
  使い分け：
  人（と別コーディングエージェント）と共有したいなら <code>plan.md</code>、改修が重く影響範囲が大きい場合はプランモード
</div>

---

## 実務の最低限ガードレール

<div class="card">
    <h3>最低限ガードレール</h3>
    <ul class="checklist">
      <li>本番影響や <code>secrets</code> は要注意</li>
      <li><code>YOLO</code>（権限全任せ）の前に、やっていよい/ダメの境界線を作る</li>
      <li>Gitを活用しましょう</li>
      <li>プランモード、<code>plan.md</code>、テスト</li>
    </ul>
  </div>

<div class="prompt-box">
  今日のメッセージ:
  <strong>まず始める、まず動かす、そこから積み上げる</strong>
</div>

---

## 最後の一言

<div class="card">
  <h3>AI活用に対する懸念：AIが書いたコードって、ホントに大丈夫？</h3>
  <ul class="checklist">
    <li>ちゃんと使えこなせば、人間より遥かに<strong>「賢い」</strong>コードを書ける</li>
    <li>本当な懸念点は、AIが<strong>「バカ」</strong>じゃなく<strong>「賢すぎる」</strong>のだ</li>
    <li>AIと賢さで競うの、やめよう</li>
  </ul>
</div>

---

## 質問コーナー

---

<!-- _class: appendix -->

<div class="eyebrow">Appendix A / Prework</div>

# 事前準備 1/2 AWS profile を作る

<div class="prework-grid">
  <div class="panel">
    <h3>やること</h3>
    <p>Claude Code 用の profile を 1 つ作る</p>
  </div>
  <div class="panel">
    <h3>コマンド</h3>
    <pre><code class="language-bash">aws configure sso --profile my-sandbox</code></pre>
    <p class="small">start URL / account / role は各自の組織前提を使う<code>my-sandbox</code> は例</p>
  </div>
  <div class="panel">
    <h3>成功判定</h3>
    <p><code>~/.aws/config</code> に profile が作られ、以後 <code>--profile my-sandbox</code> が使える</p>
  </div>
</div>

---

<!-- _class: appendix -->

<div class="eyebrow">Appendix A / Prework</div>

# 事前準備 2/2 login と確認

<div class="prework-grid">
  <div class="panel">
    <h3>やること</h3>
    <p>login を済ませて CLI で本人確認できるようにする</p>
  </div>
  <div class="panel">
    <h3>コマンド</h3>
    <pre><code class="language-bash">aws sso login --profile my-sandbox
aws sts get-caller-identity --profile my-sandbox</code></pre>
  </div>
  <div class="panel">
    <h3>成功判定</h3>
    <ul class="checklist">
      <li><code>aws sso login</code> が成功する</li>
      <li><code>get-caller-identity</code> で account / arn が返る</li>
    </ul>
  </div>
</div>

---

<!-- _class: appendix -->

<div class="eyebrow">Appendix B</div>

# コピペ用コマンド集 `Bash`

```bash
# install
curl -fsSL https://claude.ai/install.sh | bash
claude --version

# Bedrock one-shot
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=us-east-1
export AWS_PROFILE=my-sandbox
claude

# Bedrock persist
mkdir -p ~/.claude
echo '{"env":{"CLAUDE_CODE_USE_BEDROCK":"1","AWS_REGION":"us-east-1","AWS_PROFILE":"my-sandbox"}}' > ~/.claude/settings.json

# provided API
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=ap-northeast-1
export AWS_BEARER_TOKEN_BEDROCK='dummy'
```

---

<!-- _class: appendix -->

<div class="eyebrow">Appendix C</div>

# コピペ用コマンド集 `PowerShell`

```powershell
# install
irm https://claude.ai/install.ps1 | iex
claude --version

# Bedrock one-shot
$env:CLAUDE_CODE_USE_BEDROCK="1"
$env:AWS_REGION="us-east-1"
$env:AWS_PROFILE="my-sandbox"
claude

# Bedrock persist
New-Item -ItemType Directory -Force "$HOME/.claude" | Out-Null
'{"env":{"CLAUDE_CODE_USE_BEDROCK":"1","AWS_REGION":"us-east-1","AWS_PROFILE":"my-sandbox"}}' | Set-Content "$HOME/.claude/settings.json"

# provided API
$env:CLAUDE_CODE_USE_BEDROCK="1"
$env:AWS_REGION="ap-northeast-1"
$env:AWS_BEARER_TOKEN_BEDROCK="dummy"
```
