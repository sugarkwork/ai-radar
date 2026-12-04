---
name: "oh-my-hermes"
genre: "agent-framework"
url: "https://github.com/rlaope/oh-my-hermes"
repo: "rlaope/oh-my-hermes"
license: "MIT"
stars: 6124
language: "Python"
created: "2026-06-03"
updated: "2026-11-28"
forks: 493
open_issues: 47
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 450525
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120079022659117137"]
fetched_at: "2026-11-28T02:15:25.363957+00:00"
---

# oh-my-hermes

## 出来ること

- Hermes Agent上で動作する独立した運用レイヤー。READMEによると、/dag-ulwで目標を小さなノードのグラフにし、各ノードをカテゴリ別のモデルと推論設定で並列実行する。並行ノードには共有の書き込み範囲を設けず、別ノードで目標を確認し、失敗ノードを修復してから報告する。ほかに専門スキルの呼び出し、言語サーバーを使った定義・参照・名前変更、タスクに応じた長期記憶の読み出し、実行段階と検証状態の表示を説明している。これらはREADME記載の機能説明であり、独立した動作確認ではない。

## 目的・背景

- Hermesとの対話を維持しながら、レーンごとにスキルとモデルを持つAI共同作業者を並列に動かすことを目的とする。READMEではHermesをパッチ・置換せず、その上に載る独立・非公式のレイヤーと説明している。

## 依存関係

- READMEではHermes Agentを実行基盤として挙げている。

## 実行条件

- READMEの導入例は `curl -fsSL https://omher.app/install | sh` の後に `omh setup` を実行する手順。Windowsおよび他の導入方法は `docs/INSTALLATION.md` に案内されている。LSP機能は既定で無効で、OMHプラグイン設定の `lsp_tools` で有効化すると説明されている。

対応言語: READMEは10言語版を案内しているが、これはREADMEの翻訳言語であり、機能が対応する利用者の入力・出力言語は確認できない。（出典: https://github.com/rlaope/oh-my-hermes）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `curl -fsSL https://omher.app/install | sh` を実行し、続けて `omh setup`。セットアップ後、Hermesとの対話で `/dag-ulw` を入力してグラフ実行を開始する。

## 変更履歴

- 2026-12-04: 初回登録
