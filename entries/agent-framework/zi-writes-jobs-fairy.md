---
name: "Jobs Fairy"
genre: "agent-framework"
url: "https://github.com/zi-writes/jobs-fairy"
repo: "zi-writes/jobs-fairy"
license: "unknown"
stars: 0
language: "JavaScript"
created: "2026-12-04"
updated: "2026-12-09"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 226
archived: false
flags: ["unverified"]
risk_notes: "READMEによると公開デモは2026-12-04時点の読み取り専用スナップショットで、ライブのJev呼び出しは無効。再実行にはTYPESAFE_API_KEYが必要だが、APIの料金・利用条件と依存するJevの提供条件はREADMEに記載がない。README記載の816回の呼び出し、10.1M入力トークン、総額$0.42は作者の報告で、独立検証されていない。リポジトリのライセンスはGitHub測定値でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130293911742480675"]
fetched_at: "2027-01-02T02:03:53.008949+00:00"
---

# Jobs Fairy

## 出来ること

- 求人票の各行について、要件か職務か、必須条件か、候補者が明確に満たすか、不足分を習得するのにどれくらいかかるかをJevに評価させる。職務の内容や過去の仕事との近さ、候補者の根拠となる経験、応募準備のヒント、企業の事業面も評価対象。コードが回答をスコア化し、Strong fit／Worth a shot／Weak fitに分類する。

## 目的・背景

- 個人の求職活動で、Lenny 100とNext 50の各社およびウォッチリストの求人を候補者の経歴に照らして評価するデモ。READMEによれば、公開デモは2026-12-04時点の実求人取得結果を使った読み取り専用スナップショットで、ライブのJev呼び出しは無効。

## 依存関係

- READMEにはsource/配下が依存関係のない小規模なNodeサーバーとプレーンJavaScriptのフロントエンドとある。実行時にはTYPESAFE_API_KEYが必要。JevはTypeSafeのSystem Oneモデルとして記載されている。

## 実行条件

- source/内で.envにTYPESAFE_API_KEYを設定し、npm startを実行する。Nodeの必要バージョンやAPIの利用条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、source/内に.envを用意してTYPESAFE_API_KEYを設定し、同じディレクトリでnpm startを実行すること。公開デモではライブAPI呼び出しが無効で、APIキーも保持しない。

## 変更履歴

- 2027-01-02: 初回登録
