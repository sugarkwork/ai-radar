---
name: "Muse-chat-relay"
genre: "agent-framework"
url: "https://github.com/inuro/muse-chat-relay"
repo: "inuro/muse-chat-relay"
license: "MIT"
stars: 24
language: "HTML"
created: "2026-11-13"
updated: "2026-11-14"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 953
archived: false
flags: ["unverified"]
risk_notes: "README記載の動作や手順は独立検証していません。Muse以外で使う場合は、チャット作成・送信部分を各プラットフォームに合わせる必要があります。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/yttySs/status/2137009735773893088"]
fetched_at: "2026-12-27T09:06:57.641339+00:00"
---

# Muse-chat-relay

## 出来ること

- Museの作業を専用サイドチャットへ引き継ぐため、一次資料の確認、9項目構成の引き継ぎメモ作成、新しいチャットへの送信、受信側での全文確認、移行記録までの手順を定義しています。既存のサイドチャットが作業を担当している場合に、新しい依頼や診断を短い差分として渡す add-on relay も説明されています。これらはREADMEの説明であり、独立した動作検証結果ではありません。

## 目的・背景

- Museのサイドチャットには会話履歴が引き継がれず、作業中に決まったことや進捗が自動では移らないため、引き継ぎ手順を定型化するskillです。

## 依存関係

- READMEでは、Museとサイドチャット機能、およびMuseの chat.create、chat.send_message、chat.read_messages、chat.list ツールを要件として挙げています。他のエージェント環境では、チャット作成・送信を各環境のスレッドまたはセッション機構に合わせると説明されています。

## 実行条件

- Museのカスタムskillsディレクトリにskillを配置して利用します。README記載の推奨方法はMuseにリポジトリからインストールするよう依頼する方法です。決定的に配置する方法として、`git clone https://github.com/inuro/muse-chat-relay.git ~/workspace/custom-skills/relay` も示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Museに「Relay this to a side chat.」などと依頼します。skillの手順では、作業範囲と一次資料を定め、一次資料から現在の状態を確認し、目的・背景・決定事項・現状・成果物と正本・未解決点・次の手順・制約と注意・由来の9項目でメモを作成します。続いてサイドチャットを作り、メモを送り、受信側で全文を読み返して到着を確認し、正本に移行を記録します。メモにパスワード、認証コード、APIキーなどの秘密情報を含めないようREADMEが注意しています。

## 変更履歴

- 2026-12-27: 初回登録
