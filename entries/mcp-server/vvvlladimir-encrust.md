---
name: "Encrust"
genre: "mcp-server"
url: "https://github.com/vvvlladimir/Encrust"
repo: "vvvlladimir/Encrust"
license: "AGPL-3.0"
stars: 31
language: "Rust"
created: "2026-10-02"
updated: "2026-12-27"
forks: 2
open_issues: 15
commits_30d: 90
commit_cadence: "daily"
commits_90d: 100
size_kb: 77646
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明に基づく登録。印刷品質や検出・自動修正の実用性は独立検証していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2136979031786676617"]
fetched_at: "2026-12-27T12:39:04.032252+00:00"
---

# Encrust

## 出来ること

- MSLA/SLA樹脂プリンター用にモデルをスライスし、出力ファイルを読み戻して各層を検査する。READMEでは、島状部、吸盤状部、薄い部分、弱いネックとその層・測定値の確認、島状部へのサポート追加・除去、吸盤状部への穴あけ、造形時間・樹脂量などの算出を説明している。STL・OBJ・3MFの読み込み、モデル修復、中空化、排液穴、サポート設定、複数のプリンターファイル形式への出力にも対応すると記載。

## 目的・背景

- 造形前に、サポートや中空化を反映した実際の硬化対象レイヤーを検査する樹脂プリンター用スライサーとして説明されている。

## 依存関係

- READMEには、ソースからビルドする場合のRust/Cargoコマンドが記載されている。配布済みデスクトップ版・ブラウザー版の個別依存関係はREADMEに記載なし。

## 実行条件

- README記載では、Windows 10/11（x86-64・ARM64）、macOS 12以降（Apple silicon・Intel）、Linux（x86-64・ARM64）、およびブラウザーで利用可能。ブラウザー版はWebAssembly/WebGPUを使い、オフライン動作・データ非アップロードと説明されている。未署名の配布ビルドは初回起動時にOSの警告への対応が必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のCLI例：`encrust slice model.stl --printer elegoo-saturn-4-ultra --resin my-grey --center -o model.goo`。GUIやブラウザー版はREADMEのDownload / Try it in a browserから利用できる。

## 変更履歴

- 2026-12-27: 初回登録
