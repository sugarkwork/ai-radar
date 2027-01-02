---
name: "pi-vscode"
genre: "coding-agent"
url: "https://github.com/pithings/pi-vscode"
repo: "pithings/pi-vscode"
license: "MIT"
language: "TypeScript"
created: "2026-02-26"
updated: "2026-04-24"
forks: 50
open_issues: 25
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 181
archived: false
flags: ["unverified"]
risk_notes: "README添付本文が途中で切れており、記載範囲外の仕様は未確認。"
stars: 196
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2138893061803364619"]
fetched_at: "2027-01-02T07:37:50.719706+00:00"
---

# pi-vscode

## 出来ること

- 公式READMEによると、PiをVS Codeの統合ターミナルで起動し、Pi側のブリッジからアクティブなエディター、現在または直近の選択範囲、開いているエディター、ワークスペース、VS Codeの診断情報を参照できる。ファイルと行範囲またはカーソル位置をPiに渡す機能、選択テキストをPiターミナルへ送る機能、VS Code Chatの`@pi`参加者も記載されている。README記載の説明であり、独立した動作検証はしていない。

## 目的・背景

- エディターの状態やコード選択をPi coding agentと共有し、VS Code内でPiを使うための拡張。READMEでは、通常のPiセッションはターミナルで扱い、`@pi`はVS Code ChatからRPC経由で応答を利用する構成として説明されている。

## 依存関係

- 公式READMEに記載された要件はPi CLIのインストールと、少なくとも1つのプロバイダー用APIキーの設定。Pi CLIの導入例としてnpmまたはbunによるグローバルインストールが示されている。

## 実行条件

- READMEはVS Code MarketplaceおよびOpen VSXからの導入を案内し、VSCodiumなどではOpen VSXを例示している。OS別の対応範囲や追加の実行条件は、提供されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例では、VS CodeまたはCursorで`ext install pi0.pi-vscode`、Open VSX系では`ovsx get pi0.pi-vscode`を実行して拡張を導入する。別途Pi CLIを導入し、少なくとも1つのプロバイダー用APIキーを設定する。README記載の手順であり、実行確認はしていない。

## 変更履歴

- 2027-01-02: 初回登録
