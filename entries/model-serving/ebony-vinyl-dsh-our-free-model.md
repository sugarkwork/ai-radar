---
name: "Our Free Model (OFM)"
genre: "model-serving"
url: "https://github.com/Ebony-Vinyl/dsh-our-free-model"
flags: ["unverified"]
risk_notes: "無料枠の上限と継続提供は上流サービス次第。Kilo無料池ではプロンプトが記録される可能性があり、EACのリクエスト保存・学習・削除方針は未確認。READMEはMITバッジを表示するが、GitHubのライセンス判定はunknown。ライセンス本文は今回未確認。 GitHub APIでライセンスを確認できていません。"
repo: "Ebony-Vinyl/dsh-our-free-model"
stars: 101596
forks: 2980
open_issues: 93
size_kb: 379607
language: "JavaScript"
created: "2026-09-24"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123379259209048177"]
fetched_at: "2026-12-25T01:46:12.454150+00:00"
---

# Our Free Model (OFM)

## 出来ること

- OpenAI Chat Completions、Responses、Anthropic Messages向けのローカル共通インターフェースを提供するとREADMEに記載。無料車道、既存アカウント、自分のAPI Keyやローカル端点を接続できる。自動降級の設定や、管理画面での使用量・速度・初回応答遅延の表示を案内している。

## 目的・背景

- 複数の開発ツールでモデル接続設定を共有するためのゲートウェイ。READMEによればOFMはクライアントであり、上流モデルの出力をホスト・変更・フィルタリングしない。無料車道とKilo無料池はアカウントやKeyを不要とする一方、EACには別途認証条件がある。

## 依存関係

- DSHプラグイン版には既存のDSHが必要。デスクトップ版と独立ローカルサービスはDSH不要と記載。その他の依存パッケージや必要バージョンは添付READMEでは確認できない。

## 実行条件

- Windows x64向けはランタイム同梱。macOSのコミュニティビルドはApple Silicon限定で未署名。独立サービスはリポジトリ全体のルートから起動し、既定ポートは18900、データ保存先は ~/.our-free-model。EACは対応ホスト、GitHub認可、対象リポジトリへのStarが必要とされ、中国本土以外では利用できない可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのReleasesリンクから環境に合うデスクトップ版を選ぶか、既存DSHでプラグインを導入する。2. DSHでは `dsh plugin --profile web add @ebony-vinyl/dsh-our-free-model` の `web` を利用中のプロファイルに合わせ、導入後に再起動する。裸名の同名パッケージは第三者版としてREADMEが警告している。3. 独立サービスの場合はリポジトリのルートで `npm run start:standalone` を実行し、端末に表示される一回限りのリンクから管理画面を開く。

## 変更履歴

- 2026-12-25: 初回登録
