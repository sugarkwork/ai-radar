---
name: "Beta 10: strict isolation by default, scheduled tasks, and Linux support"
genre: "article"
url: "https://kinhin.dev/blog/beta-10"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "strict設定には利用環境やランナー構成による制約があり、記事にも未実施のテストと既知の弱点が記載されています。隔離の説明は作者の資料・テスト報告に基づき、あらゆる攻撃への耐性を示すものではありません。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136006821215440908"]
fetched_at: "2026-12-24T19:29:16.427568+00:00"
---

# Beta 10: strict isolation by default, scheduled tasks, and Linux support

## テーマ

- kinhin beta 10の既定の隔離設定、定期タスク、Linux対応、CIサービス対応の追加と、beta 9からの移行時に確認する項目。

## 著者の主張

- 記事によると、isolationを未設定の場合はstrictになり、VMやコンテナ内のジョブからMacのポートやローカルネットワークへのアクセスを制限する。Tasksで定期・手動のスクリプト実行ができ、LinuxではCLIとDockerによるCIジョブ実行に対応。Azure DevOps Services、Buildkite、Bitbucket Cloudも対応対象になったと説明している。runners_per_vmが1を超える場合のsudo権限、kinhin mobile init --forceによる旧iOSレーンの証明書処理、beta 9からのアプリ内更新が未テストである点も記載されている。

## 裏取り・注意点

- 公式記事にはisolation: strictの既定値、Mac上のDocker利用制限、SoftnetやApple containerの条件、移行手順など具体的な説明と設定例がある。作者は隔離攻撃テスト90件を2026-12-21に実行して全件通過したと報告する一方、直接Mac上で実行するジョブ、ネットワーク上の他機器、物理Linux機はテスト対象外で、既知の弱点も残ると明記。Azure DevOps、Buildkite、Bitbucket Cloudの実行環境ごとの確認状況にも差がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者の公式記事: https://kinhin.dev/blog/beta-10
公式README: https://github.com/RabinApps/kinhin

## 変更履歴

- 2026-12-24: 初回登録
