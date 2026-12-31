---
name: "Clank"
genre: "agent-framework"
url: "https://github.com/jon-lange/clank-bot"
repo: "jon-lange/clank-bot"
license: "Apache-2.0"
stars: 92
language: "Rust"
created: "2026-12-28"
updated: "2026-12-31"
forks: 8
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 150554
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は機能を実装済みのロボットとして紹介しているが、READMEはデモ映像が実物設計のアニメーションであり、最初の実機を製作中と説明している。 READMEでは、デモ映像は実物の設計を実物の画面でアニメーション表示したもので、最初の実機を製作中と説明しています。投稿の「failed prints」などの機能説明はREADMEの説明として掲載し、実機での動作確認済みとは扱っていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2138460243562823718"]
fetched_at: "2026-12-31T14:47:27.426055+00:00"
---

# Clank

## 出来ること

- READMEでは、「Hey Clank」で起動する会話、カメラによる机上の物体確認、3Dプリントの監視、顔の特徴量を使った利用者の記憶、コーディングエージェントへの機能要望の引き渡しなどを説明しています。また、Raspberry Pi 5向けの自作ロボットと3Dプリント用ボディ、製作ガイドを案内しています。これらはREADME上の機能説明であり、実機での独立検証を示すものではありません。

## 目的・背景

- 自分で組み立てるAIデスクロボットとして紹介されています。READMEには、電子部品の目安が約340ドル、3Dプリンターとはんだごてが必要、製作手順は22段階と記載されています。デモ映像については実物の設計と画面をアニメーションで示したもので、最初の実機を製作中と説明しています。

## 依存関係

- Mac上で顔表示とマイク入力を試す手順ではRustが必要です。READMEはGrok、ChatGPT、ClaudeまたはローカルのAIを利用できると説明し、Macでの応答には各サービスのキーを設定する手順を示しています。キーなしではデモモードとなり、応答できない旨の記載があります。

## 実行条件

- READMEのMac向け手順はRustを必要条件として記載しています。ロボットの最小構成はRaspberry Pi 5（2 GB）、推奨構成はRaspberry Pi 5（4 GB）で、どちらもActive Cooler、27 W電源、HyperPixel 4.0 Square Touchを挙げています。メモリーカードは最小32 GB、推奨64 GBです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Macで試す場合、READMEの手順はリポジトリをcloneし、`.env.example`を`.env`へコピーしてAIサービスのキーを設定し、`cargo run --release`を実行する流れです。スペースキーまたは「Hey Clank」で話しかけます。製作する場合はREADMEが案内する部品購入、テーブル上での事前確認、小部品からの印刷、製作ガイドに沿った組み立てへ進みます。

## 変更履歴

- 2026-12-31: 初回登録
