---
type: reference
title: 'Anthropic の Ralph プラグインがだめな理由（bash のループを使え）'
description: "AI Hero の記事「Why the Anthropic Ralph plugin sucks (use a bash loop instead)」の日本語訳で、1 つのセッションの中でループする公式プラグインはコンテキストを埋めて LLM を「dumb zone」に追いやるため、反復ごとに新しいコンテキストで始まる bash のループを使うべきだと説明する。"
tags: [ai, agents, claude-code, ralph, context-window, automation]
status: stable
verified: { by: claude-code/claude-opus-5-5, at: 2026-12-03T00:00:00Z }
stale_after: 2027-12-03T00:00:00Z
---

# Anthropic の Ralph プラグインがだめな理由（bash のループを使え）

AI Hero の記事「Why the Anthropic Ralph plugin sucks (use a bash loop instead)」の日本語訳。

- 出典: ユーザーが貼り付けた本文から訳した。記事の URL と著者名は本文に無く、確認できていない。
- 本文書は記事の見出し順に沿った訳である。記事中の 2 枚の画像は本文書では確認しておらず、画像の下にあった説明文だけを訳した。
- 「40% で dumb zone に入る」という境界は著者の経験則であり、本文でも正確な位置には議論があると述べている。

Ralph は、AI エージェントを途切れなくループさせる開発手法である。単純な bash スクリプトがプロンプトのファイルを何度も Claude に渡し、完成するまで作業を少しずつ良くさせる。

Ralph の実装の手順をひととおり知りたい場合は [Ralph の始め方](/references/ai/aihero-getting-started-with-ralph.md) を読むこと。

## Anthropic のプラグインとは何か

Anthropic は、このループを自動化するための Ralph の公式プラグインを Claude Code 向けに出した。

スクリプトを何度も手で実行する代わりに、次のようなコマンドでプラグインを 1 回実行する。

```bash
/ralph-loop "Build a REST API for todos. Requirements: CRUD operations, input validation, tests. Output <promise>COMPLETE</promise> when done." --completion-promise "COMPLETE" --max-iterations 50
```

あとはプラグインが自動でループを回す。bash スクリプトを書く必要も、コマンドを何度も実行する必要もない。プラグインは Claude Code の中にいて、Claude が終了しようとするのを横取りし、同じプロンプトを自動でセッションに戻す。

表向きは完璧に聞こえる。Ralph を自動化してくれるので、何も考えなくてよい。

しかし、作りに根本的な問題がある。

## Anthropic の Ralph プラグインの問題

プラグインがなぜうまくいかないかを理解するには、負荷がかかったときに LLM が実際にどう動くかを理解する必要がある。

LLM に渡すトークンが増えると、トークン同士の関係は 2 乗で増える。つまり、トークンを渡すほど LLM は急激に過負荷になる。トークンが 1 つ増えるごとに、モデルは情報を処理して良い判断を下すのが難しくなる。

実際のところ、どの LLM にも「smart zone（賢い領域）」と「dumb zone（愚かな領域）」がある。

| 領域       | 位置                      | 振る舞い                           |
| :--------- | :------------------------ | :--------------------------------- |
| Smart Zone | コンテキストの最初の 40%  | 鋭く、有能で、良い判断を下す       |
| Dumb Zone  | コンテキストの残りの 60%  | 混乱し、間違え、性能が落ちる       |

コンテキストが 40% 前後に達すると、LLM は dumb zone に入り始める。この境界が正確にどこにあるかは多くの人が議論しているが、境界があること自体には誰もが同意している。

## bash のループがうまくいく理由

Ralph は AI を smart zone に留める。方法は、Ralph の反復ごとに新しいコンテキストウィンドウを使うことである。

bash のループを実行すると、Claude は空のコンテキストから始まる。PRD と進捗ファイルが入る。Claude は 1 つのタスクに取り組む。そしてスクリプトが終了する。

もう一度実行すると、Claude はまた新しいコンテキストウィンドウを得る。PRD と進捗ファイルがまた入る。Claude は以前に何をしたかを（git の履歴とファイルの変更から）読み取り、次のタスクを選んで実装する。

コンテキストウィンドウが不要なもので埋まることはない。AI は常に smart zone で動き、性能が落ちることはない。

（画像「The Bash Loop」の説明）各段階でコンテキストがリセットされ、LLM は最も良い仕事ができる smart zone で働き続ける。

## プラグインがこれをどう壊すか

Anthropic のプラグインは、すべてを 1 つの Claude Code のセッションの中で行う。

終了して起動し直す代わりに、プラグインは「stop フック」を使い、Claude の終了を横取りして同じプロンプトをセッションに戻す。ループは丸ごと 1 つのセッションの中で起きる。

つまり次のようになる。

1. 反復 1: Claude は PRD を読み、タスク 1 を実装する。コンテキストは約 20% 埋まる。
1. 反復 2: Claude は前の作業を見て、タスク 2 を実装する。コンテキストは約 35% 埋まる。
1. 反復 3: Claude は前の作業と前回の反復を見て、タスク 3 を実装する。コンテキストは約 50% 埋まる。ここで dumb zone に入る。

反復のたびに、コンテキストウィンドウは埋まっていく。プラグインは、セッションの履歴、以前の試み、溜まった文脈を積み上げていく。3〜4 回反復すると、AI は完全に dumb zone で働くことになる。

言い換えると、プラグインは smart zone を使い切って dumb zone に入ることを確実にする。そもそも Ralph がうまくいく理由を根本から損なっている。

（画像「Anthropic's Ralph Plugin」の説明）プラグインはすべての反復を 1 つのセッションに保つので、コンテキストが埋まり、時間とともに性能が落ちる。

## 解決策: bash のループを使い続ける

Ralph を本当に機能させたいなら、プラグインではなく bash のループを使う。参考になる資料は次のとおり。

1. 実装の詳しい助言は [Ralph の始め方](/references/ai/aihero-getting-started-with-ralph.md) を読む。
1. さらに学ぶには [Ralph で AI コーディングをするための 11 のヒント](/references/ai/aihero-tips-for-ai-coding-with-ralph.md) を読む。
1. Claude Code で AFK の結果をストリーミングする方法は [AFK Ralph で Claude Code の出力をストリーミングする方法](/references/ai/aihero-stream-claude-code-with-afk-ralph.md) で学ぶ。

Ralph がうまくいくのは、徹底して単純だからである。単純なままにしておくこと。

## See also

- [Ralph の始め方](/references/ai/aihero-getting-started-with-ralph.md)
- [Ralph で AI コーディングをするための 11 のヒント](/references/ai/aihero-tips-for-ai-coding-with-ralph.md)
- [AFK Ralph で Claude Code の出力をストリーミングする方法](/references/ai/aihero-stream-claude-code-with-afk-ralph.md)
- [コンテキストエンジニアリング: メモリ・コンパクション・ツール結果のクリア](/references/ai/claude-cookbook-context-engineering-tools.md)
