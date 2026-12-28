---
name: "platelet"
genre: "other"
url: "https://github.com/corasan/platelet"
repo: "corasan/platelet"
license: "MIT"
stars: 52
language: "Shell"
created: "2026-12-25"
updated: "2026-12-27"
forks: 3
open_issues: 0
commits_30d: 63
commit_cadence: "daily"
commits_90d: 63
size_kb: 8595
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明およびベンチマークは作者による記載で、独立した動作確認は未実施。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137473631164760086"]
fetched_at: "2026-12-28T10:45:10.584428+00:00"
---

# platelet

## 出来ること

- テキストファイルで形状・ポーズ・スタイルを指定し、複数方向のピクセルアートを生成する。READMEによると、`platelet look`で各ビューや欠陥メモを含むシートを作成でき、`platelet gif`でGIF、`platelet export --to godot`でGodot向けスプライトを書き出せる。CLIのほかMCPサーバーとしても利用可能。

## 目的・背景

- AIエージェントが小さなテキストファイルからゲーム用ピクセルアートを作り、同じ入力から再現可能な画像を得ることを目的としている。READMEでは、形状を符号付き距離関数で表し、ピクセルごとのsphere tracingと段階的な色ランプで描画すると説明している。

## 依存関係

- READMEでは配布バイナリは依存関係なしと説明されている。ソースからビルドする場合はclangとBlood 0.0.22が必要。

## 実行条件

- README記載のインストール対象はLinux（Intel/AMD/ARM）とmacOS 15以降のApple Silicon、Windows 10/11。GPU不要。メモリ使用量は画像サイズ等に依存し、READMEには4 GBを超える要求を拒否し、MCPでは`--max-memory`で上限設定できるとある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README例では、Linux/macOSは公式リポジトリの`install.sh`、Windowsは`install.ps1`で導入する。`platelet look examples/tent.platelet`で確認シート、`platelet export examples/tent.platelet --to godot --out sprites/tent`でGodot用出力を作成できる。MCP利用時はサーバー設定に`platelet`コマンドと`mcp`引数を指定する。

## 変更履歴

- 2026-12-28: 初回登録
