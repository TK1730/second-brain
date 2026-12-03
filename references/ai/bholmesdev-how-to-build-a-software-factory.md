---
type: reference
title: 'チームが実際に使うソフトウェアファクトリーの作り方'
description: "Ben Holmes（@BHolmesDev）の X 記事「How to build a software factory you'll actually use」の要約で、ブループリント化・トリアージとスペック・検証・マージリスク評価の 4 段階で、信頼できるエージェントの開発ラインを作る方法を説明する。"
tags: [ai, agents, software-factory, workflow, verification, code-review]
status: stable
verified: { by: claude-code/claude-opus-5-5, at: 2026-12-03T00:00:00Z }
stale_after: 2027-12-03T00:00:00Z
---

# チームが実際に使うソフトウェアファクトリーの作り方

Ben Holmes（@BHolmesDev）が X に投稿した記事「How to build a software factory you'll actually use」の要約。ソフトウェアファクトリーをチームが信頼して使えるものにするには、構造化されたワークフロー・人間の判断・検証の 3 本柱が要る、と記事は主張する。

- 著者: Ben Holmes（X: @BHolmesDev。プロフィールでは Warp の「The Whiteboard Guy and Factory Foreman」と名乗っている）
- 出典: [Ben Holmes の X の投稿](https://x.com/BHolmesDev/status/2125351601431089418)（本文は [X の記事本体](https://x.com/i/article/2125313266192887808)）
- 投稿日時: 2026-11-24T22:11:23Z
- 本文書は全訳ではなく、記事の流れに沿った要約である。記事中の画像と動画は本文書では確認しておらず、要約の対象外である。

## ソフトウェアファクトリーの定義

著者のチームは、ソフトウェアファクトリーを「クラウド上で、エージェントが時間とともにより良いソフトウェアを作っていく自動化ループ」と定義する。記事が重視するのは次の 2 点である。

- クラウド上: エージェントが良いコードを書くための知識を 1 か所に集める。
- 時間とともに良くなる: その知識を、繰り返せて測れるワークフローに変える。

バックログをエージェントに流すだけのチームは、中身の見えないブラックボックスか、誰も読まない PR を量産する「slop cannon」を作ってしまう、と記事は指摘する。

## 手順 1: パイプラインをブループリントとしてコード化する

工程を YAML で書く。記述する項目は、worker、stages、各ステージの inputs と outputs、プロンプトファイル、ステージ間の遷移である。記事では [Warp Factories](https://www.warp.dev/factories) を使う。

- 入力に名前が付き、出力が構造化される。
- 形式が決まっているので、パイプラインを図として可視化できる。

## 手順 2: トリアージとスペックで人間の判断を挟む

トリアージのステージが、各リクエストを次の 3 方向に振り分ける。

1. そのまま実装する。
1. スペックのステージに回し、人と共同で詰める。
1. 回答だけを返す。

スペックのステージでは、エージェントが人に質問しながらスペックを書く。質問の例は、機能をどこに置くか、範囲はどこまでか、開いているファイルはどうなるか、である。書いたスペックは実装の指針になり、その検証セクションは検証チェックリストになる。この質問攻めのやり方は、Matt Pocock の [/grill-me スキル](https://www.aihero.dev/skills-grill-me) に倣ったものだという。

## 手順 3: エージェント自身に検証させる

エージェントに [computer-use のスキル](https://docs.warp.dev/agents/capabilities/computer-use/) を持たせ、アプリを起動して操作し、動画とスクリーンショットを記録させる。記録は PR の「Visual proof」セクションに載せる。

- 動画は無操作の部分を削り、クリック位置を強調する。
- 記事は、スキルを使い続けて分かった注意点（gotchas）も挙げている。

## 手順 4: マージリスクを評価する

[merge-risk スキル](https://www.warp.dev/merge-risk) で、各 PR を次の 5 観点から採点し、low・medium・high の 3 段階で判定する。

| 観点                 | 見ること                       |
| :------------------- | :----------------------------- |
| 整合性（alignment）  | 依頼やスペックに沿っているか   |
| 影響（impact）       | 変更が及ぶ範囲                 |
| 検証（verification） | どこまで確かめられているか     |
| ロールバックコスト   | 問題が出たときに戻す手間       |
| エラー検知           | 問題が起きたときに気づけるか   |

実装を担うエージェントが PR を開く前にこのスキルを実行し、結果を PR の説明に載せる。各観点の「見ること」の列は観点名から補った説明であり、記事の定義そのままではない。

## まとめと今後の課題

記事は 3 本柱（構造化されたワークフロー・人間の判断・検証）で締めくくる。小さな修正 1 件は、オープンウェイトのモデルで 1 ドル未満で済んだという。今後の課題として次の 3 つを挙げる。

- PR を開く前のコードレビューのベンチマーク
- 独自のコンテキストウィンドウを持つリサーチエージェント
- ネイティブ iOS をテストするための macOS ランナー

## See also

- [Ben Holmes の X の投稿](https://x.com/BHolmesDev/status/2125351601431089418)
- [Warp Learn のソフトウェアファクトリー講座](https://www.warp.dev/learn)
- [講座のサンプルリポジトリ](https://github.com/warpdotdev-demos/warp-learn-markdown-app)
- [エージェントの各ステップを見張らずに済ませるループとグラフ](/references/ai/hanakoxbt-loops-and-graphs.md)
- [PR の 60% を自動承認・自動マージするにはどうすればよいか](/references/ai/swizec-auto-approve-and-merge-60p-of-prs.md)
