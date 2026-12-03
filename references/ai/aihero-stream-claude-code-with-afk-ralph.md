---
type: reference
title: 'AFK Ralph で Claude Code の出力をストリーミングする方法'
description: "AI Hero の記事「Here's How To Stream Claude Code With AFK Ralph」の日本語訳で、--print で無人実行すると画面が空になる問題を、stream-json と jq で途中経過を表示しつつ完了判定の結果も受け取るスクリプトで解決する。"
tags: [ai, agents, claude-code, ralph, shell, jq, streaming]
status: stable
verified: { by: claude-code/claude-opus-5-5, at: 2026-12-03T00:00:00Z }
stale_after: 2027-12-03T00:00:00Z
---

# AFK Ralph で Claude Code の出力をストリーミングする方法

AI Hero の記事 [Here's How To Stream Claude Code With AFK Ralph](https://www.aihero.dev/heres-how-to-stream-claude-code-with-afk-ralph) の日本語訳。Ralph を Claude Code で無人実行（AFK: away from keyboard）すると画面が空のまま何も見えない、という問題を解決するスクリプトを紹介する。

- 出典: ユーザーが貼り付けた本文から訳した。URL は同じサイトの別記事のリンクから補った。著者名は本文に無く、確認できていない。
- 本文書は記事の見出し順に沿った訳である。スクリプトは原文のまま載せる。

Ralph を知らない場合は、先に次の記事を読むとよい。

- [Getting Started With Ralph](https://www.aihero.dev/getting-started-with-ralph/)
- [11 Tips For AI Coding With Ralph](https://www.aihero.dev/tips-for-ai-coding-with-ralph-wiggum)

## 問題: 画面が空になる

キーボードから離れている間に Ralph を動かすには、次のようなスクリプトを使うことがある。

```bash
#!/bin/bash
set -e

if [ -z "$1" ]; then
  echo "Usage: $0 <iterations>"
  exit 1
fi

for ((i=1; i<=$1; i++)); do
  result=$(docker sandbox run --credentials host claude \
    --print \
    "<your prompt here>")

  if [[ "$result" == *"<promise>COMPLETE</promise>"* ]]; then
    echo "Ralph complete after $i iterations."
    exit 0
  fi
done
```

困るのは、Claude を `--print` フラグ付きで動かすと、ストリーミング出力がまったく出ないことである。ターミナルは空のままになる。

席を離れても、何が起きているのか全く分からない。Claude は動いているのか、止まっているのか、何か壊れたのか。終わるまで知る手段がない。

AFK Ralph で理想なのは両方を手に入れることである。Claude が何をしているかをリアルタイムで見たい。一方で、席を離れている間も動かし続けたい。

## 解決策: jq でストリーミングする

Claude は `stream-json` 形式で出力でき、すべてのメッセージを発生した時点で受け取れる。ただしその出力は非常に冗長で、そのままでは読めない。

`stream-json` と `jq` のフィルターを組み合わせると、役に立つ情報だけを取り出してリアルタイムでターミナルに流せる。同時に最終結果も保存し、`<promise>COMPLETE</promise>` の印があるかを確かめられる。

完成したスクリプトは次のとおりである。

```bash
#!/bin/bash
set -e

if [ -z "$1" ]; then
  echo "Usage: $0 <iterations>"
  exit 1
fi

# jq filter to extract streaming text from assistant messages
stream_text='select(.type == "assistant").message.content[]? | select(.type == "text").text // empty | gsub("\n"; "\r\n") | . + "\r\n\n"'

# jq filter to extract final result
final_result='select(.type == "result").result // empty'

for ((i=1; i<=$1; i++)); do
  tmpfile=$(mktemp)
  trap "rm -f $tmpfile" EXIT

  docker sandbox run --credentials host claude \
    --verbose \
    --print \
    --output-format stream-json \
    "<your prompt here>" \
  | grep --line-buffered '^{' \
  | tee "$tmpfile" \
  | jq --unbuffered -rj "$stream_text"

  result=$(jq -r "$final_result" "$tmpfile")

  if [[ "$result" == *"<promise>COMPLETE</promise>"* ]]; then
    echo "Ralph complete after $i iterations."
    exit 0
  fi
done
```

このスクリプトは引数を 1 つ受け取る。実行する反復回数である。

## スクリプトの構造

### ストリーム用フィルターの中身

ストリーム用のフィルターは、次の 4 つのことをする。

1. アシスタントのメッセージを選ぶ: `select(.type == "assistant")` で Claude の応答だけを取り出す。
1. テキストを取り出す: `.message.content[]? | select(.type == "text").text` でテキストの部分だけを抜く。
1. 改行を直す: `gsub("\n"; "\r\n")` で改行を「復帰 + 改行」に置き換える。
1. 間を空ける: `. + "\r\n\n"` でメッセージの間に余白を入れる。

復帰（`\r`）への置き換えは、カーソルが行の先頭に正しく戻らない不具合を直すためのものである。

### データの流れ

スクリプトの中でデータは次のように流れる。

1. Docker が `stream-json` 形式のデータを出力する。ただし JSON ではない雑多な行も混ざる。`grep --line-buffered '^{'` で、正しい JSON の行だけを通す。
1. `tee "$tmpfile"` が、流れを止めずにすべてを一時ファイルに書き出す。このファイルは、後で Claude が完了したかを確かめるのに使う。
1. 最後に `jq --unbuffered -rj "$stream_text"` がストリーム用のフィルターを適用し、テキストをリアルタイムでターミナルに表示する。

## おわりに

著者は、近いうちに Claude Code が「応答をストリーミングしつつ最終出力も受け取れる」機能を出し、この記事を消せるようになることを望んでいる。

OpenCode にはすでにこの機能があるので、OpenCode 向けにこうした記事を書く必要はない。それまでの間、AFK Ralph を動かしながら Claude の出力をリアルタイムで見るには、この方法で十分に実用になる。

## See also

- [Ralph で AI コーディングをするための 11 のヒント](/references/ai/aihero-tips-for-ai-coding-with-ralph.md)
- [Anthropic の Ralph プラグインがだめな理由（bash のループを使え）](/references/ai/aihero-why-the-anthropic-ralph-plugin-sucks.md)
- [Ralph の始め方](/references/ai/aihero-getting-started-with-ralph.md)
- [Getting Started With Ralph](https://www.aihero.dev/getting-started-with-ralph/)
- [11 Tips For AI Coding With Ralph](https://www.aihero.dev/tips-for-ai-coding-with-ralph-wiggum)
- [autonomous-coding の要約](/references/ai/claude-quickstarts-autonomous-coding.md)
- [長時間動くエージェントのための効果的なハーネス](/references/ai/claude-engineering-effective-harnesses-for-long-running-agents.md)
