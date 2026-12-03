---
type: reference
title: 'Ralph の始め方'
description: "AI Hero の記事「Getting Started With Ralph」の日本語訳で、同じプロンプトをループで繰り返し実行し、AI に PRD からタスクを選ばせて 1 機能ずつコミットさせる Ralph を、Claude Code と Docker Sandbox で組む手順を説明する。"
tags: [ai, agents, claude-code, ralph, docker, automation]
status: stable
verified: { by: claude-code/claude-opus-5-5, at: 2026-12-03T00:00:00Z }
stale_after: 2027-12-03T00:00:00Z
---

# Ralph の始め方

AI Hero の記事 [Getting Started With Ralph](https://www.aihero.dev/getting-started-with-ralph/) の日本語訳。[Ralph](https://ghuntley.com/ralph/) は、AI コーディングエージェントをループで動かす手法である。同じプロンプトを繰り返し実行し、AI が PRD から自分でタスクを選び、機能ごとにコミットする。後で戻ってくると、動くコードができている。

- 出典: ユーザーが貼り付けた本文から訳した。本文の末尾に「Matt」とあるが、著者名の明記は無い。
- 本文書は記事の見出し順に沿った訳である。コマンドとスクリプトは原文のまま載せる。記事中の宣伝用の枠（スキルやニュースレターの案内）は省いた。

この記事では、最初の Ralph ループを組む手順を説明する。[Claude Code](https://docs.anthropic.com/en/docs/claude-code) と [Docker Desktop](https://docs.docker.com/desktop/) を使う。

Linux を前提にしているが、この記事を AI に渡せば、自分の OS や AI コーディング CLI 向けに読み替えてもらえる。

Ralph をうまく使うためのヒントは、著者の [11 tips for AI coding with Ralph](https://www.aihero.dev/tips-for-ai-coding-with-ralph-wiggum) も参照のこと。

## 1. Claude Code を入れる

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) は、Anthropic のエージェント型コーディング用 CLI である。ネイティブバイナリで入れる。

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

入れた後に「command not found: claude」と出る場合は、インストール先を PATH に加える。

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

[npm](https://www.npmjs.com/package/@anthropic-ai/claude-code) で入れることもできる。

```bash
npm i -g @anthropic-ai/claude-code
```

`claude` を実行して、Anthropic のアカウントで認証する。

## 2. Docker Desktop を入れる

[Docker Desktop](https://docs.docker.com/desktop/) を使うと、Claude Code を隔離されたサンドボックスで動かせる。AI はコマンドの実行、パッケージの導入、ファイルの変更を、手元のマシンに触れずに行える。

[Docker Desktop 4.50 以降](https://docs.docker.com/desktop/install) を入れてから、次を実行する。

```bash
docker sandbox run claude
```

初回の実行時に Anthropic で認証する。認証情報は Docker のボリュームに保存される。

サンドボックスの主な利点は次のとおり。

- 作業ディレクトリが、コンテナの中でも同じパスにマウントされる。
- Git の設定が自動で注入され、コミットの作者が正しく記録される。
- ワークスペースごとに 1 つのサンドボックスがあり、状態は実行をまたいで残る。

詳しくは [Docker Sandboxes のドキュメント](https://docs.docker.com/ai/sandboxes/) を参照のこと。

## 3. 計画ファイルを作る

Ralph には、タスクを選ぶ元になる PRD（製品要求仕様書）が要る。手で書いてもよいが、Claude の [plan mode](https://docs.anthropic.com/en/docs/claude-code/plan-mode) を使う方が速い。

Claude を起動する。

```bash
claude
```

`shift-tab` を押して plan mode に入る。納得できるまで計画を練り直せる。

計画に納得したら、Claude に `PRD.md` へ保存するよう伝える。

空の進捗ファイルも作っておく。

```bash
touch progress.txt
```

PRD は最終的な到達点を決める。進捗ファイルは何が終わったかを記録する。Claude はループの各回で両方を読み、まだチェックの付いていない次の項目を見つけて実装し、進捗を更新する。

PRD の形式は何でもよい。Markdown のチェックリスト、JSON、普通の文章のどれでも構わない。大事なのは、範囲がはっきりしていて、エージェントが個々のタスクを取り出せることである。良い PRD の書き方は [11 tips for AI coding with Ralph](https://www.aihero.dev/tips-for-ai-coding-with-ralph-wiggum) を参照のこと。

## 4. `ralph-once.sh` を作る

完全に席を離れる前に、人が付き添う形（human-in-the-loop）の Ralph から始める。スクリプトを実行し、何をするかを見てから、もう一度実行する。これでループの動き方の勘がつかめる。

`ralph-once.sh` を作る。

```bash
#!/bin/bash

claude --permission-mode acceptEdits "@PRD.md @progress.txt \
1. Read the PRD and progress file. \
2. Find the next incomplete task and implement it. \
3. Commit your changes. \
4. Update progress.txt with what you did. \
ONLY DO ONE TASK AT A TIME."
```

主な要素は次のとおり。

| 要素                            | 目的                                                         |
| :------------------------------ | :----------------------------------------------------------- |
| `--permission-mode acceptEdits` | ファイルの編集を自動で受け入れ、ループが止まらないようにする |
| `@PRD.md`                       | Claude に要求仕様書を読ませる                                |
| `@progress.txt`                 | 実行をまたいで、終わった作業を記録する                       |
| `ONLY DO ONE TASK`              | 小さく少しずつコミットさせる                                 |

実行できるようにする。

```bash
chmod +x ralph-once.sh
```

`./ralph-once.sh` で実行する。Claude が何をするかを見て、コミットを確かめ、もう一度実行する。

## 5. `afk-ralph.sh` を作る

人が付き添う Ralph に慣れたら、ループで包む。

```bash
#!/bin/bash
set -e

if [ -z "$1" ]; then
  echo "Usage: $0 <iterations>"
  exit 1
fi

for ((i=1; i<=$1; i++)); do
  result=$(docker sandbox run claude --permission-mode acceptEdits -p "@PRD.md @progress.txt \
  1. Find the highest-priority task and implement it. \
  2. Run your tests and type checks. \
  3. Update the PRD with what was done. \
  4. Append your progress to progress.txt. \
  5. Commit your changes. \
  ONLY WORK ON A SINGLE TASK. \
  If the PRD is complete, output <promise>COMPLETE</promise>.")

  echo "$result"

  if [[ "$result" == *"<promise>COMPLETE</promise>"* ]]; then
    echo "PRD complete after $i iterations."
    exit 0
  fi
done
```

`-p` フラグは、Claude を print モード（対話せず、標準出力に書き出す）で動かす。これで結果を受け取り、完了の印があるかを確かめられる。

```bash
./afk-ralph.sh 20
```

コーヒーを淹れに行き、戻るとコミットができている。

| 要素                          | 目的                                       |
| :---------------------------- | :----------------------------------------- |
| `set -e`                      | エラーが起きたら終了する                   |
| `$1`（反復回数）              | ループの回数に上限を設け、費用の暴走を防ぐ |
| `-p`                          | print モード。対話せずに出力する           |
| `<promise>COMPLETE</promise>` | 作業が終わったときに Claude が出す完了の印 |

このスクリプトは途中経過を表示しない。席を離れている間の出力をリアルタイムで見る方法は [AFK Ralph で Claude Code の出力をストリーミングする方法](/references/ai/aihero-stream-claude-code-with-afk-ralph.md) にある。

## 6. 自分用に作り変える

Ralph はただのループである。単純だからこそ、いくらでも作り変えられる。

タスクの出どころを差し替えられる。手元の PRD の代わりに、GitHub Issues、[Linear](https://linear.app)、[beads](https://github.com/steveyegge/beads) からタスクを取ってもよい。何に取り組むかはエージェントが選ぶまま、一覧の置き場所だけを変える。

出力の形も変えられる。main にコミットする代わりに、反復ごとにブランチを作って PR を開いてもよい。溜まった Issue を仕分けるのに役立つ。

ループの種類そのものを変えることもできる。

| ループの種類   | 何をするか                                                                                              |
| :------------- | :------------------------------------------------------------------------------------------------------ |
| テストカバレッジ | テストされていない行を見つけ、目標のカバレッジに届くまでテストを書く                                    |
| Lint           | Lint のエラーを 1 つずつ直す                                                                            |
| 重複           | [jscpd](https://github.com/kucherenko/jscpd) と連携し、重複したコードを共通のユーティリティにまとめる |
| エントロピー   | コードの悪い兆候（code smell）を探して片付ける                                                          |

「リポジトリを見て、何かを良くして、コミットする」に当てはまる作業なら、何でも Ralph で回せる。

フィードバックループ、タスクの大きさ、優先順位などをさらに深く知るには、[11 tips for AI coding with Ralph](https://www.aihero.dev/tips-for-ai-coding-with-ralph-wiggum) を読むとよい。

## See also

- [Ralph で AI コーディングをするための 11 のヒント](/references/ai/aihero-tips-for-ai-coding-with-ralph.md)
- [Anthropic の Ralph プラグインがだめな理由（bash のループを使え）](/references/ai/aihero-why-the-anthropic-ralph-plugin-sucks.md)
- [Ralph（Geoffrey Huntley）](https://ghuntley.com/ralph/)
- [11 Tips For AI Coding With Ralph](https://www.aihero.dev/tips-for-ai-coding-with-ralph-wiggum)
- [AFK Ralph で Claude Code の出力をストリーミングする方法](/references/ai/aihero-stream-claude-code-with-afk-ralph.md)
- [autonomous-coding の要約](/references/ai/claude-quickstarts-autonomous-coding.md)
