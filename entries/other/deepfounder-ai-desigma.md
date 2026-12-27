---
name: "Desigma"
genre: "other"
url: "https://github.com/deepfounder-ai/desigma"
repo: "deepfounder-ai/desigma"
license: "Apache-2.0"
stars: 1398
language: "Rust"
created: "2026-10-11"
updated: "2026-12-27"
forks: 150
open_issues: 10
commits_30d: 60
commit_cadence: "daily"
commits_90d: 100
size_kb: 21699
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEのバッジは「MIT OR Apache-2.0」と示す一方、冒頭説明は「Apache-2.0」と記載しており、ライセンス表現が一致しない。 「5,000レイヤーでも1フレーム未満」などの速度表現はREADMEのプロジェクト側の主張で、独立した実測として確認していない。README内ではライセンスバッジがMIT OR Apache-2.0、本文冒頭がApache-2.0と異なるため、適用ライセンスはリポジトリのライセンスファイルで要確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2124615403515121921"]
fetched_at: "2026-12-27T04:48:32.171409+00:00"
---

# Desigma

## 出来ること

- READMEによると、Desigmaはフレーム、オートレイアウト、コンポーネントとバリアント、プロトタイピング、ベクター編集に対応するローカル優先のデスクトップ向けデザインツール。Figma REST API JSONまたは.figファイルを読み込めると記載されています。Dev modeでは寸法やボックスモデルを表示し、CSS、Tailwind、SwiftUI、Jetpack Compose、React、Flutter、Vue向けコードを生成すると説明されています。また、READMEにはライブコラボレーション、キーフレームモーション、デッキ機能も記載されています。

## 目的・背景

- READMEは、Rust製の独立したローカル優先デザインツールとして紹介し、オフライン利用と編集可能なオープンソースであることを掲げています。性能に関する記述はプロジェクト側の説明で、独立計測による確認はありません。

## 依存関係

- READMEの抜粋から、依存関係の全体は確認できません。

## 実行条件

- READMEではmacOS、Windows、Linux向けのネイティブアプリとして案内されています。無料・オフライン利用とも説明されていますが、提供されたREADMEの範囲だけでは個別の配布物や必要なOSバージョンを確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある開発実行例は `cargo run -p desigma-app -- --fixture deck`（デッキのサンプルを起動）です。ソースからビルドする際の前提条件や依存関係の全一覧は、提供されたREADMEの範囲では確認できません。

## 変更履歴

- 2026-12-27: 初回登録
