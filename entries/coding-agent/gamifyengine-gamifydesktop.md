---
name: "GenieEngine (GamifyDesktop)"
genre: "coding-agent"
url: "https://github.com/GamifyEngine/GamifyDesktop"
repo: "GamifyEngine/GamifyDesktop"
license: "GPL-3.0"
stars: 30
language: "TypeScript"
created: "2026-07-07"
updated: "2026-10-28"
forks: 6
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 11688
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載ではWindows版とLinux版は作者未テストです。APIキーが必要で、推奨モデルや画像入力要件はREADME記載時点の情報です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135359700698882235"]
fetched_at: "2026-12-22T16:45:02.039809+00:00"
---

# GenieEngine (GamifyDesktop)

## 出来ること

- チャットでゲーム内容を伝えると、アシスタントがGodot 4プロジェクトのコードを作成します。アプリ内でゲームを実行でき、内蔵テスト用MCPハーネスからゲーム実行、入力送信、スクリーンショット取得、ゲーム状態の照会ができるとREADMEに記載されています。2D・3Dアセット生成と、Godotの6プラットフォーム向けエクスポート機能も説明されています。

## 目的・背景

- READMEは、ゲーム制作に必要な開発環境やアセット作成、エクスポート設定をまとめ、ゲーム制作向けのAIエージェントをアプリに組み込む目的を説明しています。「商用品質」などの品質評価は作者の主張であり、独立した評価結果としては確認していません。

## 依存関係

- モデル接続にはOpenAI Responses API互換のエンドポイント、モデル、APIキーが必要です。初期設定のエンドポイントはOpenRouterと記載されています。画像入力に対応したモデルが両スロットで必要です。任意機能の2Dアセット生成にはOpenAI APIキー、3Dアセット生成にはTencent SecretIdとSecretKeyが必要です。

## 実行条件

- README記載の配布対象はmacOS（Apple Silicon・Intel）、Windows、Linuxです。Windows版とLinux版は作者未テストとの注記があります。ゲームのエクスポート先はWindows、macOS、Linux、Web、Android、iOSで、初回エクスポート時にGodotのエクスポートテンプレートを自動ダウンロードすると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. アプリをインストールして起動し、Welcome画面の「New Game」を選択します。
2. AI接続画面でOpenAI Responses API互換のエンドポイント、モデル、APIキーを設定します。画像入力対応モデルが必要です。
3. チャットで作りたいゲームを説明し、「Run」で実行します。たとえば投稿では、3つの収集物を取ると開くドアのある部屋を作り、再起動後もカウンターを保持するよう変更する例を挙げています。

上記はREADMEと投稿に記載された手順・作例です。この環境での実用性や再現性は独立検証していません。

## 変更履歴

- 2026-12-22: 初回登録
