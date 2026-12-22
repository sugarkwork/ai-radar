---
name: "Pi Atelier"
genre: "coding-agent"
url: "https://github.com/michaelmjhhhh/pi-atelier"
repo: "michaelmjhhhh/pi-atelier"
license: "MIT"
stars: 391
language: "TypeScript"
created: "2026-07-15"
updated: "2026-12-12"
forks: 36
open_issues: 6
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 75
size_kb: 12847
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2122585580005441725"]
fetched_at: "2026-12-22T16:16:52.442728+00:00"
---

# Pi Atelier

## 出来ること

- Pi向けのレスポンシブなステータスレールとライブアクティビティサイドバー。モデル、コンテキスト、トークン使用量、費用、Gitの変更状況、エージェントやツールの活動などを表示する。READMEでは設定画面からモデルやツールを操作できること、他の拡張機能がサイドバーパネルを追加できることも説明されている。

## 目的・背景

- 作業中にモデル、コンテキスト、Gitの状態、使用量、ツールの活動を見られるようにするPi拡張機能。

## 依存関係

- READMEによると、実行中のPiホストのコアパッケージを使い、Piの別コピーをインストールしない。Piパッケージはシステム権限で動作するため、READMEは第三者ソースの確認を勧めている。

## 実行条件

- README記載の要件はPi 0.84.0以上、Node.js 22.19.0以上、対話型TUI。標準のプレーンテキスト表示には等幅フォントが必要。アイコン表示にはNerd Fontが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンド `pi install npm:pi-atelier` で導入し、Piを起動する。制御画面は `/atelier` またはF6（メディアキー付きキーボードではFn+F6）で開く。

## 変更履歴

- 2026-12-22: 初回登録
