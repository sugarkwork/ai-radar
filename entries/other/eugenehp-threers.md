---
name: "threers"
genre: "other"
url: "https://github.com/eugenehp/threers"
repo: "eugenehp/threers"
license: "MIT"
stars: 81
language: "Rust"
created: "2026-07-16"
updated: "2026-12-30"
forks: 8
open_issues: 0
commits_30d: 69
commit_cadence: "daily"
commits_90d: 100
size_kb: 144579
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub API metadataのlicenseはMITだが、READMEはバージョン0.1.8について「MIT AND Apache-2.0」と記載しており、ライセンス表記が一致しない。 GitHub APIのlicense値はMITだが、READMEのバージョン0.1.8には「MIT AND Apache-2.0」と記載されている。適用されるライセンス条件は対象版のLICENSEファイルで確認が必要。README記載の機能について独立した実機検証は行っていない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2138494241479475360"]
fetched_at: "2026-12-31T14:46:38.257291+00:00"
---

# threers

## 出来ること

- READMEによると、Rustとブラウザー向けのthree.js互換レンダラーで、ネイティブ、ヘッドレス、WebAssembly上のWebGPUまたはWebGL2で動作する単一のRustコアを備える。JavaScript shimがTHREE.* APIを公開し、READMEは既存のthree.jsコードをimport変更で実行できると説明している。機能一覧にはPBR素材、ライトとシャドウ、カスタムWGSL、各種形式のローダー、OpenSCADフロントエンド、44種のラティス生成と印刷チェックがある。

## 目的・背景

- Rustとブラウザーの双方で利用できるthree.js互換の3Dレンダリング基盤を提供するプロジェクト。READMEは既存three.jsコードをimport変更で利用する設計を掲げている。

## 依存関係

- READMEにはRust利用時の`cargo add threers`、ブラウザー利用時の`npm i @threers/threers`が記載されている。機能ごとのCargo featureが必要な場合がある。その他の依存条件はREADMEの記載範囲では特定できない。

## 実行条件

- README記載の実行先はネイティブ、ヘッドレス、WebAssembly上のWebGPUまたはWebGL2。PythonとNodeのバインディングも案内されている。具体的なOSや最低環境要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rustでは`cargo add threers`を実行し、READMEのQuick start例のようにScene、Geometry、Material、Light、Cameraを作成してHeadlessRendererでRGBAを描画しPNGに保存する。ブラウザーでは`npm i @threers/threers`の後、`initThreers()`を呼び、THREE APIでシーンを作って描画する。

## 変更履歴

- 2026-12-31: 初回登録
