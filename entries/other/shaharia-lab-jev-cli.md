---
name: "jev-cli"
genre: "other"
url: "https://github.com/shaharia-lab/jev-cli"
repo: "shaharia-lab/jev-cli"
license: "Apache-2.0"
stars: 49
language: "Rust"
created: "2026-09-19"
updated: "2026-12-12"
forks: 6
open_issues: 8
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 33
size_kb: 2047
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのライセンス値はApache-2.0だが、READMEのライセンスバッジはMIT OR Apache-2.0と表示している。 READMEの確率校正、精度、料金、速度に関する説明は作者側の記述で、独立検証していません。APIのライセンス情報はApache-2.0ですが、READMEのバッジはMIT OR Apache-2.0と記載しており不一致です。適用ライセンスは確定できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131381185901203889"]
fetched_at: "2026-12-27T18:04:45.030716+00:00"
---

# jev-cli

## 出来ること

- READMEによると、jev-cliはテキストと利用者が定義した質問をJevモデルへ送り、noul（はい／いいえの確率）、choice（選択肢と確率）、score（定義した尺度上のスコア）を得るコマンドラインツールです。結果をシェルスクリプト、CIジョブ、AIエージェントで条件分岐に利用する例が掲載されています。確率の校正やコストに関する説明はREADME上の主張です。

## 目的・背景

- READMEでは、キーワード規則の脆さや、文章回答を後処理する際の不確実さに対し、質問と回答形式を先に定義して数値を返す仕組みとして紹介されています。作者はこれを端末向けの「semantic if statement」と説明しています。

## 依存関係

- READMEにはTypeSafe AIのJevモデルを使うコミュニティ製プロジェクトとあり、利用にはTypeSafe APIキーが必要と記載されています。

## 実行条件

- README記載の導入方法は、Linux/macOS向けスクリプト、Windows向けスクリプト、macOS/Linux向けHomebrew、Cargoのバイナリ導入またはソース導入です。実行にはTypeSafe APIキーが必要です。READMEは非公式プロジェクトと明記しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、TypeSafeコンソールでAPIキーを作成し、TYPESAFE_API_KEY環境変数に設定してから `jev noul "Is this message angry?" --state "You charged me twice. Fix it now."` を実行します。複数質問をYAMLで定義して `jev validate` で検査し、`jev eval` で評価する例もあります。

## 変更履歴

- 2026-12-27: 初回登録
