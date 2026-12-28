---
name: "Hermes Personal Assistant Plugin"
genre: "agent-framework"
url: "https://github.com/100yenadmin/hermes-personal-assistant"
repo: "100yenadmin/hermes-personal-assistant"
license: "Apache-2.0"
stars: 402
language: "Python"
created: "2026-10-19"
updated: "2026-12-27"
forks: 3
open_issues: 72
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 15405
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、実サイト上で予約等を最終確定した実績はなく、オフィス業務も実アカウントではなくラボ用シナリオでの確認に限られる。電話機能はシミュレーターで、実際の発信はしない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2137398217482306000"]
fetched_at: "2026-12-28T05:52:22.448188+00:00"
---

# Hermes Personal Assistant Plugin

## 出来ること

- READMEでは、会話をまたいだコンテキストや作業状態の保持、アクションの準備・確認・照合、カレンダー・会議・受信箱・家庭管理・買い物・旅行などの業務フローを説明している。サイト上の操作では入力後に最終ボタンの手前で停止し、場所・時刻・価格・キャンセル条件などを含む承認内容を提示するとしている。

## 目的・背景

- Hermesのプロバイダー連携、認証情報、スケジューラー、ポリシー、会話実行環境を置き換えず、永続的な個人業務の記録とフォローアップを加えるプラグイン。READMEは、記録や認証情報の保有だけでは送信・購入・予約・外部システム更新の権限を与えないと説明している。

## 依存関係

- README記載の導入コマンドは `hermes plugins install 100yenadmin/hermes-personal-assistant --ref 57f701e83ebb807be4d1429d7e35f02bdf5dd5d8 --enable --yes-deps`。READMEのバッジと説明ではHermes 0.21.1以上が対象。固定されたv0.11.0はPython依存関係削除前の版で、Hermes 0.22以降では `--yes-deps` を使い、0.21では省略して依存関係の案内を確認するとしている。クラウドブラウザー（Browserbase）と任意の電話・Daily Ops機能には別途キーが必要。

## 実行条件

- 導入後、新しいチャットで `/pa setup` を実行し、用件を依頼する。ゲートウェイ再起動と新しいチャットの開始がREADMEに案内されている。インストール開始にAPIキーは不要と記載。ただし任意機能やクラウドブラウザーには個別のキーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の固定ref付きコマンドでプラグインをインストールして有効化する。2. ゲートウェイを再起動し、新しいチャットで `/pa setup` を実行する。3. 用件を依頼し、提示された承認内容と根拠を確認する。プラグインのスキルは最終操作の承認待ちで停止するとREADMEに記載されている。実アカウントで最終操作まで完了したことはREADME上で未実証とされている。

## 変更履歴

- 2026-12-28: 初回登録
