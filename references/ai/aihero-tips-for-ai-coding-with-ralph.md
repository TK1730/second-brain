---
type: reference
title: 'Ralph で AI コーディングをするための 11 のヒント'
description: "AI Hero の記事「11 Tips For AI Coding With Ralph Wiggum」の日本語訳で、AI コーディング CLI をループで自律的に動かす Ralph について、範囲の決め方・進捗の記録・フィードバックループ・タスクの大きさと優先順位・品質の伝え方・サンドボックス・費用・応用の 11 項目を説明する。"
tags: [ai, agents, claude-code, ralph, automation, feedback-loops, prd]
status: stable
verified: { by: claude-code/claude-opus-5-5, at: 2026-12-03T00:00:00Z }
stale_after: 2027-12-03T00:00:00Z
---

# Ralph で AI コーディングをするための 11 のヒント

AI Hero の記事 [11 Tips For AI Coding With Ralph Wiggum](https://www.aihero.dev/tips-for-ai-coding-with-ralph-wiggum) の日本語訳。

- 出典: ユーザーが貼り付けた本文から訳した。著者名の明記は無いが、本文で `github.com/mattpocock` のリポジトリを「自分の」と呼んでいるので、Matt Pocock の記事と判断した。
- 本文書は記事の見出し順に沿った訳である。スクリプト、JSON、プロンプトの例は原文のまま載せる。記事中の宣伝用の枠（スキルやニュースレターの案内）は省いた。

[Claude Code](https://code.claude.com/docs/en/overview)、[Copilot CLI](https://github.com/features/copilot/cli)、[OpenCode](https://opencode.ai/)、[Codex](https://openai.com/codex/) のような AI コーディング CLI を使っている人に向けた記事である。

ほとんどの開発者は、これらの道具を対話的に使う。タスクを渡し、作業を見守り、道を外れたら口を挟む。これが「人が付き添う（human-in-the-loop、HITL）」コーディングである。

一方で、[Ralph Wiggum](https://ghuntley.com/ralph/) という新しいやり方がある。Ralph は AI コーディング CLI をループで動かし、タスクの一覧に自律的に取り組ませる。人は何をすべきかを決める。Ralph はどうやるかを考え、終わるまで続ける。言い換えると、長時間・自律・無監視で席を離れたまま（AFK: away from keyboard）コードを書かせる手法である。

これは手早く始めるための手引きではない。すぐに動かしたい場合は [Ralph の始め方](/references/ai/aihero-getting-started-with-ralph.md) を読むこと。

## 11 のヒントの一覧

| #   | ヒント                       | 要約                                         |
| :-- | :--------------------------- | :------------------------------------------- |
| 1   | Ralph はループである         | Ralph とは何か、なぜうまくいくのか           |
| 2   | HITL から始めて AFK に移る   | Ralph の 2 つの動かし方                      |
| 3   | 範囲を決める                 | 「完了」の姿をどう指定するか                 |
| 4   | Ralph の進捗を記録する       | 反復の間で進捗ファイルを使う                 |
| 5   | フィードバックループを使う   | 型・テスト・Lint をガードレールにする        |
| 6   | 小さく進める                 | 小さなタスクほど良いコードになる理由         |
| 7   | 危ないタスクを先にやる       | 難しい問題から片付ける                       |
| 8   | ソフトウェアの品質を明示する | Ralph に手を抜かせない                       |
| 9   | Docker Sandbox を使う        | 安全のために AFK の Ralph を隔離する         |
| 10  | お金を払って遊ぶ             | 費用の考え方とトレードオフ                   |
| 11  | 自分用に作り変える           | ループの別の種類と作り変え方                 |

## 1. Ralph はループである

AI コーディングはここ 1 年ほどで、いくつかの段階を経てきた。簡単に定義しておく。

- バイブコーディング（Vibe coding）: AI にコードを書かせ、ほとんど確かめない。AI の提案を吟味せずに受け入れる。速いが、コードの品質は落ちる。
- 計画（Planning）: コードを書く前に AI に計画を立てさせる。[Claude Code](https://code.claude.com/docs/en/overview) では [plan mode](https://code.claude.com/docs/en/common-workflows#use-plan-mode-for-safe-code-analysis) に入ると、AI がコードベースを調べて計画を作ってからコードを書く。品質は上がるが、1 つのコンテキストウィンドウに収まる範囲に限られる。
- 多段階の計画（Multi-phase plans）: 大きな機能を段階に分け、段階ごとに別のコンテキストウィンドウで扱う。段階ごとに違うプロンプトを書く。「データベースのスキーマを実装して」「API のエンドポイントを足して」「UI を作って」という具合である。規模は広げやすいが、プロンプトを書くために人が常に関わる必要がある。
- Ralph: すべてを単純にする。段階ごとに新しいプロンプトを書く代わりに、同じプロンプトをループで実行する。

```bash
# ralph.sh
# Usage: ./ralph.sh <iterations>

set -e

if [ -z "$1" ]; then
  echo "Usage: $0 <iterations>"
  exit 1
fi

# For each iteration, run Claude Code with the following prompt.
# This prompt is basic, we'll expand it later.
for ((i=1; i<=$1; i++)); do
  result=$(docker sandbox run claude -p \
"@some-plan-file.md @progress.txt \
1. Decide which task to work on next. \
This should be the one YOU decide has the highest priority, \
- not necessarily the first in the list. \
2. Check any feedback loops, such as types and tests. \
3. Append your progress to the progress.txt file. \
4. Make a git commit of that feature. \
ONLY WORK ON A SINGLE FEATURE. \
If, while implementing the feature, you notice that all work \
is complete, output <promise>COMPLETE</promise>. \
")

  echo "$result"

  if [[ "$result" == *"<promise>COMPLETE</promise>"* ]]; then
    echo "PRD complete, exiting."
    exit 0
  fi
done
```

各反復では次のことをする。

1. 計画ファイルを見て、何をすべきかを確かめる。
1. 進捗ファイルを見て、何がすでに終わったかを確かめる。
1. 次に何をするかを決める。
1. コードベースを調べる。
1. 機能を実装する。
1. フィードバックループ（型、Lint、テスト）を回す。
1. コードをコミットする。

ここでの大きな改善は、タスクを選ぶのが人ではなくエージェントだという点である。

多段階の計画では、段階の始めに人が新しいプロンプトを書く。Ralph では、エージェントが PRD から次に取り組むものを選ぶ。人は最終的な到達点を決め、Ralph がそこへたどり着く。

著者は Ralph を使って、自分の [AI Hero CLI](https://github.com/mattpocock/ai-hero-cli) にテストを足し、[講座動画の管理ツール](https://github.com/mattpocock/course-video-manager) の機能を作った。Ralph で [プログラミング言語を丸ごと作った人](https://github.com/ghuntley/ralph-lang) もいる。

## 2. HITL から始めて AFK に移る

Ralph の動かし方は 2 通りある。

| モード                     | 動かし方                       | 向いていること               | スクリプト      |
| :------------------------- | :----------------------------- | :--------------------------- | :-------------- |
| HITL（人が付き添う）       | 1 回動かし、見守り、口を挟む   | 学ぶこと、プロンプトの改良   | `ralph-once.sh` |
| AFK（席を離れる）          | 上限回数を決めてループで動かす | まとまった作業、危険の低い作業 | `afk-ralph.sh`  |

HITL の Ralph には、1 回だけ反復する `ralph-once.sh` を用意しておく。何をするかをすべて見守り、必要なら口を挟む。

AFK の Ralph では、反復回数に必ず上限を設ける。確率的に動くシステムで無限ループは危ない。著者は普段、小さなタスクで 5〜10 回、大きなタスクで 30〜50 回にしている。

HITL の Ralph はペアプログラミングに似ている。人と AI が一緒に作業し、書かれたそばからコードをレビューする。その場で舵を取り、手を貸し、プロジェクトの理解を共有できる。

Ralph を学ぶにも一番よい方法である。何をするのかが分かり、プロンプトを磨き、手を離す前に自信をつけられる。

プロンプトが固まれば、AFK の Ralph で本当のてこが効く。動かしておいて別のことをし、終わったら戻ってくればよい。

著者は、Ralph が終わると WhatsApp で知らせてくれる小さな CLI を作った。おかげで頭の切り替えがずっと減り、別の作業に没頭できる。ループは普段 30〜45 分で終わるが、何時間も動くこともある。

進め方は単純である。

1. HITL で始めて、学び、磨く。
1. プロンプトを信頼できたら AFK に移る。
1. 戻ってきたらコミットをレビューする。

## 3. 範囲を決める

Ralph を走らせる前に、「完了」がどういう姿かを決めておく必要がある。これは計画から要求の収集への転換である。各手順を指定する代わりに、望む最終状態を記述し、どうたどり着くかはエージェントに考えさせる。

### 範囲を決める形式

Ralph に範囲を伝える方法はいろいろある。

- ユーザーストーリーの Markdown の一覧
- GitHub Issues や [Linear のタスク](https://linear.app)（後述）
- [beads](https://github.com/steveyegge/beads) を使う

著者が気に入っているやり方は、[長時間動くエージェントについての Anthropic の研究](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) から来ている。PRD の項目を、`passes` という欄を持つ JSON で書く。

```json
{
  "category": "functional",
  "description": "New chat button creates a fresh conversation",
  "steps": [
    "Click the 'New Chat' button",
    "Verify a new conversation is created",
    "Check that chat area shows welcome state"
  ],
  "passes": false
}
```

Ralph は終わった項目の `passes` を `true` にする。PRD は範囲の定義であると同時に進捗の記録にもなる。ウォーターフォールの文書ではなく、生きた TODO リストになる。

### 範囲が大事な理由

構造化された TODO リストが必須なわけではない。「このコードベースを良くして」のような漠然としたタスクを渡し、進捗も Ralph に管理させることもできる。

ただし、タスクが漠然としているほど危険は増す。Ralph は終わりのない改善を見つけ続けて、永遠にループするかもしれない。あるいは手を抜いて、人が終わったと思う前に勝利を宣言するかもしれない。

著者は、自分の [AI Hero CLI](https://github.com/mattpocock/ai-hero-cli) のテストカバレッジを上げるために Ralph を動かした。リポジトリには internal と印を付けたコマンドがあった。印は internal でも、実際にはユーザーが使うもの（著者自身が使っている）である。著者はすべてにテストを付けたかった。

3 回反復した後、Ralph は「ユーザーが使うコマンドはすべて終わりました」と報告した。しかし internal のコマンドはまるごと飛ばしていた。それらはユーザー向けではないと判断し、カバレッジの対象外に設定していたのである。

直し方は、何をカバーしてほしいかを正確に決めることである。

| 指定すること     | 手抜きを防げる理由                                       |
| :--------------- | :------------------------------------------------------- |
| 対象のファイル   | Ralph が「例外的な」ファイルを無視しなくなる             |
| 終了条件         | 「完了」が本当に完了を意味するときを Ralph が分かる      |
| 境界のケース     | Ralph が特定のものを数に入れないと決めつけなくなる       |

### 走っている途中で PRD を直す

このやり方の利点の 1 つは、Ralph が走っている間にも調整できることである。

- 実装済みだが間違っている: `passes` を `false` に戻し、メモを足して、もう一度走らせる。
- 機能が足りない: ループの途中でも、PRD に新しい項目を足せる。

直線的な多段階の計画を書き換えているのではない。別の最終状態を記述しているのであり、Ralph はそこへたどり着く。

範囲と終了条件がはっきりしていれば、Ralph は `<promise>COMPLETE</promise>` を出すべきときを分かる。

### 試してみる

plan mode を使い、次の機能のための `prd.json` を作る。構造化された PRD の項目を作るには、次のプロンプトを使う。

```txt
Convert my feature requirements into structured PRD items.
Each item should have: category, description, steps to verify, and passes: false.
Format as JSON. Be specific about acceptance criteria.
```

## 4. Ralph の進捗を記録する

著者が走らせる Ralph のループはどれも `progress.txt` を出力し、それをリポジトリに直接コミットする。これは Anthropic の [長時間動くエージェントのハーネス](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) の記事から着想を得た。

これは根本的な課題に応えるものである。AI エージェントは、タスクの間ですべてを忘れてしまう超優秀な専門家のようなものである。新しいコンテキストウィンドウは毎回まっさらから始まる。進捗ファイルが無いと、Ralph は今の状態を理解するためにリポジトリ全体を調べなければならない。

進捗ファイルはその調査を省く近道になる。Ralph はそれを読んで何が終わったかを知り、すぐに次のタスクに取りかかる。

### 進捗ファイルに書くこと

単純かつ簡潔にする。

- このセッションで終えたタスク
- 下した判断とその理由
- ぶつかった障害
- 変更したファイル

いま終えた PRD の項目、アーキテクチャ上の判断、次の反復へのメモを含めてもよい。

### コミットが大事な理由

Ralph は機能ごとにコミットすべきである。そうすると、後の反復は次のものを得られる。

- 何が変わったかが分かる、きれいな `git log`
- 以前の作業との `git diff`
- 何かが壊れたときに戻れる地点

進捗ファイルと git の履歴を組み合わせると、調査にトークンを使わずに、Ralph は文脈をすべてつかめる。

### 後片付け

`progress.txt` をずっと残しておかないこと。スプリントが終わったら消す。これはセッション固有のものであり、恒久的な文書ではない。

### 試してみる

Ralph のプロンプトに進捗の記録を足す。

```txt
After completing each task, append to progress.txt:
- Task completed and PRD item reference
- Key decisions made and reasoning
- Files changed
- Any blockers or notes for next iteration
Keep entries concise. Sacrifice grammar for the sake of concision. This file helps future iterations skip exploration.
```

## 5. フィードバックループを使う

Ralph がうまくいくかは、フィードバックループにかかっている。ループを多く与えるほど、品質の高いコードを書く。

### フィードバックループの種類

| フィードバックループ                                                                | 捕まえるもの                   |
| :---------------------------------------------------------------------------------- | :----------------------------- |
| [TypeScript](https://www.typescriptlang.org) の型                                   | 型の不一致、足りない props     |
| ユニットテスト                                                                      | 壊れたロジック、デグレ         |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) サーバー              | UI の不具合、壊れた操作        |
| [ESLint](https://eslint.org) などの Lint                                            | コードのスタイル、潜在的な不具合 |
| [pre-commit フック](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)      | 悪いコミットそのものを止める   |

一番よい構成は、すべてが通らない限りコミットできないようにすることである。テストが赤のままでは、Ralph は勝利を宣言できない。

### フィードバックループが大事な理由

優れたプログラマーは自分のコードを信用しない。外部のライブラリも信用しない。同僚のことはなおさら信用しない。その代わりに、出すものを確かめる自動化とチェックを組む。

この謙虚さが、より良いソフトウェアを生む。AI エージェントでも同じである。

この記事のヒントはどれも、人間の開発者にも当てはまる。フィードバックループ、小さな歩幅、明示的な範囲は、AI に特有の技法ではない。ただの良いエンジニアリングである。Ralph はそれを譲れないものにするだけである。

### 試してみる

Ralph のプロンプトに、フィードバックループの要件をはっきり書き足す。

```txt
Before committing, run ALL feedback loops:
1. TypeScript: npm run typecheck (must pass with no errors)
2. Tests: npm run test (must pass)
3. Lint: npm run lint (must pass)
Do NOT commit if any feedback loop fails. Fix issues first.
```

## 6. 小さく進める

フィードバックを得られる速さが、進める速さの上限である。ヘッドライトが照らす先より速く走ってはいけない。

人が大きなリファクタリングをするときは、大きな塊にかぶりついて一気に進めることがある。テスト、型、Lint は何時間も赤のままになる。作業を小さな塊に分けると、フィードバックループが短くなる。フィードバックを受け取るまでの作業量が減るからである。

Ralph にも同じことが当てはまるが、制約がもう 1 つある。コンテキストウィンドウには限りがあり、LLM は埋まるほど悪くなる。これを [context rot](https://research.trychroma.com/context-rot) と呼ぶ。長く続けるほど、出力は愚かになる。

### トレードオフ

Ralph の反復には毎回、立ち上がりのコストがかかる。タスクを選び、リポジトリを調べ、文脈を集めなければならない。このトークンはループごとに使われる。

大きなリファクタリングで、1 回の反復に変数 1 つの名前を変えるだけ、というのは避けたい。とはいえ次のことが言える。

- タスクが大きいほど、フィードバックは少なくなる。
- 文脈が多いほど、コードの品質は下がる。
- タスクが小さいほど品質は上がるが、進みは遅くなる。

### PRD の項目の大きさ

AFK の Ralph では、PRD の項目を小さく保つ。見ていないときこそ、エージェントには最高の状態でいてほしい。

HITL の Ralph では、進みを早く見るために項目を少し大きくしてもよい。それでも小さめに寄せる。

リファクタリングの項目なら、「関数 1 つの引数を変える。テストと型が通ることを確かめる」くらい単純でよい。

プロンプトで、歩幅について Ralph を導く。著者の傾向は小さな歩幅である。速さよりコードの品質を取る。特に AFK のときは、どのみち速さはあまり重要ではない。

### 試してみる

Ralph のプロンプトに、歩幅についての指示を足す。

```txt
Keep changes small and focused:
- One logical change per commit
- If a task feels too large, break it into subtasks
- Prefer multiple small commits over one large commit
- Run feedback loops after each change, not at the end
Quality over speed. Small steps compound into big progress.
```

## 7. 危ないタスクを先にやる

Ralph は自分でタスクを選ぶ。はっきりした指示が無いと、一覧の最初の項目か、一番簡単そうなものを選ぶことが多い。

これは人の振る舞いと同じである。開発者はすぐに片付く仕事が好きだ。しかし経験を積んだエンジニアは、簡単な仕事に埋もれて技術的負債を抱える前に、難しいことを先に固めるべきだと知っている。

### スパイクと結合

スパイク（どう転ぶか分からないもの）に集中する。機能を層ごとではなく端から端まで作る。早めに結合する。

一緒に動く必要のあるモジュールがあるなら、先に結合するよう Ralph に伝える。スプリントの終わりまで待ってから、噛み合わないと気づくのは避ける。

| タスクの種類           | 優先度 | 理由                                         |
| :--------------------- | :----- | :------------------------------------------- |
| アーキテクチャの作業   | 高     | 判断がコードベース全体に波及する             |
| 結合点                 | 高     | 互換性の問題が早く見つかる                   |
| 未知の未知             | 高     | 遅く失敗するより早く失敗する方がよい         |
| UI の仕上げ            | 低     | 後から並行して進められる                     |
| すぐ片付く仕事         | 低     | いつでも差し込める                           |

### 危ないタスクには HITL

危ないタスクほど、人が深く関わる必要がある。初期のアーキテクチャの判断には HITL の Ralph を使う。こうしたタスクのコードはずっと残り、ここでの手抜きはプロジェクト全体に波及する。

AFK の Ralph は、土台が固まってからに取っておく。アーキテクチャが確かめられ、危ない結合が動くようになったら、危険の低いタスクを Ralph に無監視で任せられる。

### 試してみる

Ralph のプロンプトに、優先順位の指示を足す。

```txt
When choosing the next task, prioritize in this order:
1. Architectural decisions and core abstractions
2. Integration points between modules
3. Unknown unknowns and spike work
4. Standard features and implementation
5. Polish, cleanup, and quick wins
Fail fast on risky work. Save easy wins for later.
```

## 8. ソフトウェアの品質を明示する

リポジトリはどれも同じではない。世の中のコードの多くはプロトタイプのコードである。デモ、短命の実験、顧客への提案などだ。リポジトリごとに、求める品質の水準は違う。

エージェントは、自分がどんなリポジトリにいるのかを知らない。使い捨てのプロトタイプなのか、何年も保守される本番のコードなのかを知らない。はっきり伝える必要がある。

### 伝えること

| リポジトリの種類 | 伝える言葉                                        | 期待される振る舞い                     |
| :--------------- | :------------------------------------------------ | :------------------------------------- |
| プロトタイプ     | 「プロトタイプです。完璧さより速さを優先して」    | 手を抜き、境界のケースを飛ばす         |
| 本番             | 「本番のコードです。保守しやすくして」            | ベストプラクティスに従い、テストを足す |
| ライブラリ       | 「公開 API です。後方互換性が大事です」           | 互換性を壊す変更に慎重になる           |

これは [AGENTS.md](https://agents.md)、スキル、またはプロンプトに直接書く。

### 勝つのはリポジトリ

人の指示はコードベースと競い合う。Ralph がリポジトリを調べると、2 つの正解が目に入る。人がやれと言ったことと、人が実際にやったことである。片方は数行の指示、もう片方は何千行もの証拠である。

プロンプトに「`any` 型は決して使わないこと」と書いても、既存のコードのあちこちに `any` があれば、Ralph は指示ではなくコードベースに従う。

エージェントは見たものを増幅する。悪いコードはもっと悪いコードを生む。品質の低いテストは、当てにならないフィードバックループを生む。

これがソフトウェアのエントロピー、つまりコードベースが時間とともに劣化していく傾向である。Ralph はこれを加速させる。人は 1 日に 1〜2 回コミットする程度だが、Ralph は数時間で何十ものコミットをリポジトリに積み上げられる。そのコミットの品質が低ければ、エントロピーは急速に積み重なる。

そのため次のことが必要になる。

- Ralph を放つ前に、コードベースをきれいにしておく。
- フィードバックループ（Lint、型、テスト）で基準を強制する。
- 品質への期待を、はっきり目に見える形にする。

### 試してみる

`AGENTS.md` や Ralph のプロンプトに、品質への期待を書き足す。

```txt
This codebase will outlive you. Every shortcut you take becomes
someone else's burden. Every hack compounds into technical debt
that slows the whole team down.

You are not just writing code. You are shaping the future of this
project. The patterns you establish will be copied. The corners
you cut will be cut again.

Fight entropy. Leave the codebase better than you found it.
```

## 9. Docker Sandbox を使う

AFK の Ralph には、ファイルの編集、コマンドの実行、コードのコミットの権限が要る。では、`rm -rf ~` を実行するのを何が止めるのか。人は席を離れているので、割って入れない。

一番簡単な解決策は [Docker Sandbox](https://docs.docker.com/ai/sandboxes/) である。

```bash
docker sandbox run claude
```

これは [Claude Code](https://code.claude.com/docs/en/overview) をコンテナの中で動かす。今のディレクトリはマウントされるが、それ以外は何もマウントされない。Ralph はプロジェクトのファイルを編集してコミットできるが、ホームディレクトリ、SSH の鍵、システムのファイルには触れられない。

トレードオフとして、グローバルな [AGENTS.md](https://agents.md) とユーザーのスキルは読み込まれない。ほとんどの Ralph のループでは、これで問題ない。

HITL の Ralph では、人が見ているのでサンドボックスは任意である。AFK の Ralph、特に夜通しのループでは、暴走するエージェントに対する欠かせない保険になる。

## 10. お金を払って遊ぶ

よく聞かれる質問が「いくらかかるの？」である。AFK の Ralph を夜通し動かしたら、とんでもない請求が来るのではないか、と。

著者は金銭面の助言をするのが苦手で、所得の低い国の人に対してはなおさらだという。ただ、Ralph はいくら使いたいかに合わせて完全に調整できる。

### HITL でも十分に価値がある

AFK の Ralph を一度も動かさなくても、HITL の Ralph には多段階の計画より大きな利点がある。段階ごとに違うプロンプトを書くより、同じプロンプトを何度も実行する方が快適である。

| やり方         | 段階ごとの手間           | 向いていること             |
| :------------- | :----------------------- | :------------------------- |
| 多段階の計画   | 新しいプロンプトを書く   | 一度きりの大きなタスク     |
| HITL の Ralph  | 同じプロンプトを再実行   | 学ぶこと、改良             |
| AFK の Ralph   | 動かして放っておく       | まとまった作業、自動化     |

著者は Anthropic の 5x Max プラン（月約 90 ポンド）を使っている。AFK の Ralph も何度か動かしたが、使い方のほとんどは HITL である。

### ローカルのモデルではだめな理由

ノートパソコンで動かせるオープンソースのモデルは、まだ Ralph に使えるほど良くない、と著者は考えている。強力な GPU が要るうえ、出力の品質が足りない。AI コーディングでは、お金を払わないと遊べない。

### 黄金期

ただし、これは文脈の中で見る必要がある。これからの数年は、AI で人より速く魔法のようなことができるのに、市場はまだ人間の賃金を払う黄金期である。誰もが非常に強力な AI コーディングの道具を使えるという事実に、市場はまだ追いついていない。

確かにお金は払う必要がある。しかし、それを取りに行く気があるなら、見返りはそこにある。

## 11. 自分用に作り変える

Ralph はただのループである。単純だからこそ、いくらでも設定を変えられる。自分用に作り変える方法をいくつか挙げる。

### タスクの出どころを差し替える

この記事の例では手元の `prd.json` を使ったが、Ralph はどこからでもタスクを取ってこられる。

| タスクの出どころ                             | 仕組み                              |
| :------------------------------------------- | :---------------------------------- |
| GitHub Issues                                | Ralph が Issue を選んで実装する     |
| [Linear](https://linear.app)                 | Ralph がスプリントからタスクを取る  |
| [Beads](https://github.com/steveyegge/beads) | Ralph が beadfile を順にこなす      |

肝心な点は変わらない。タスクを選ぶのは人ではなくエージェントである。変えるのは一覧の置き場所だけである。

### 出力を変える

main に直接コミットする代わりに、Ralph の各反復で次のことをしてもよい。

- ブランチを作って PR を開く
- 既存の Issue にコメントを足す
- 変更履歴やリリースノートを更新する

PR にすべき Issue が溜まっているときに役立つ。Ralph が仕分け、実装し、PR を開く。人は都合のよいときにレビューする。

### ループの別の種類

Ralph は、機能のバックログをこなすだけのものではない。著者が試しているループをいくつか挙げる。

- テストカバレッジのループ: Ralph にカバレッジの数値を見せる。テストされていない行を見つけてテストを書き、目標に届くまで繰り返す。著者はこれで [AI Hero CLI](https://github.com/mattpocock/ai-hero-cli) のカバレッジを 16% から 100% にした。
- 重複のループ: Ralph を [`jscpd`](https://github.com/kucherenko/jscpd) とつなぎ、重複したコードを探させる。Ralph は複製を見つけて共通のユーティリティにまとめ、何を変えたかを報告する。
- Lint のループ: Ralph に Lint のエラーを渡す。1 つずつ直し、反復の間に Lint を実行して各修正を確かめる。
- エントロピーのループ: Ralph がコードの悪い兆候（使われていない export、デッドコード、一貫しないパターン）を探して片付ける。ソフトウェアのエントロピーを逆回しにする。

「リポジトリを見て、何かを良くして、見つけたことを報告する」と言える作業なら、何でも Ralph の型に当てはまる。ループは同じで、変わるのはプロンプトだけである。

### 試してみる

ループの別の種類のプロンプトを試してみる。

```txt
# Test Coverage Loop
@coverage-report.txt
Find uncovered lines in the coverage report.
Write tests for the most critical uncovered code paths.
Run coverage again and update coverage-report.txt.
Target: 80% coverage minimum.
```

```txt
# Linting Loop
Run: npm run lint
Fix ONE linting error at a time.
Run lint again to verify the fix.
Repeat until no errors remain.
```

```txt
# Entropy Loop
Scan for code smells: unused exports, dead code, inconsistent patterns.
Fix ONE issue per iteration.
Document what you changed in progress.txt.
```

## おわりに

著者は、読者それぞれの Ralph Wiggum を見るのを楽しみにしているという。鼻に指を突っ込み、窓から飛び出し、糊を食べ、そしてコードを出荷する Ralph たちを。

## See also

- [Anthropic の Ralph プラグインがだめな理由（bash のループを使え）](/references/ai/aihero-why-the-anthropic-ralph-plugin-sucks.md)
- [Ralph の始め方](/references/ai/aihero-getting-started-with-ralph.md)
- [AFK Ralph で Claude Code の出力をストリーミングする方法](/references/ai/aihero-stream-claude-code-with-afk-ralph.md)
- [長時間動くエージェントのための効果的なハーネス](/references/ai/claude-engineering-effective-harnesses-for-long-running-agents.md)
- [AI エージェントに好かれるコードベースの作り方](/references/ai/aihero-codebases-ai-agents-love.md)
- [Ralph（Geoffrey Huntley）](https://ghuntley.com/ralph/)
