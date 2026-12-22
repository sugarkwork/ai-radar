---
name: "oh-my-sprite"
genre: "image-gen"
url: "https://github.com/Lukasdias/oh-my-sprite"
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できず、利用条件は不明です。Studioにはログイン機能がなく、READMEはlocalhostでの利用を指示しています。外部公開時の安全性は確認できていません。 GitHub APIでライセンスを確認できていません。"
repo: "Lukasdias/oh-my-sprite"
stars: 2
forks: 0
open_issues: 0
size_kb: 774
language: "TypeScript"
created: "2026-12-13"
updated: "2026-12-14"
archived: false
license: "unknown"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134197048971047124"]
fetched_at: "2026-12-22T10:46:05.354354+00:00"
---

# oh-my-sprite

## 出来ること

- 64 × 96、96 × 144、128 × 192のピクセルスプライトを手動またはAIで作成できます。8方向をプレビューし、アニメーションをPNGストリップとフレーム情報を含むJSONで出力できます。ピクセル編集、レイヤー編集、アニメーション、タイルマップ機能もREADMEに記載されています。画像のインポート、編集、エクスポートはキーなしで利用できるとREADMEは説明しています。

## 目的・背景

- ローカルでスプライト、キャラクターアニメーション、タイルマップを扱うためのStudioです。AI生成は任意です。

## 依存関係

- READMEの起動手順はDocker Composeを使用します。AI生成には、OpenAIまたはGeminiのいずれかのプロバイダーと対応するAPIキーを設定します。生成リクエストは料金が発生する可能性があるとREADMEに記載されています。

## 実行条件

- リポジトリのルートで `.env` に画像生成プロバイダーとキーを設定し、`docker compose up -d --build studio` を実行します。Studioにはログイン機能がないため、READMEはlocalhostでの利用を指示しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `docker compose up -d --build studio` を実行します。
2. Studioで **New concept** を選ぶか、PNG/JPEGをドロップします。
3. **Sprite** を選び、画像をインポートするか生成します。手動編集では **Edit sprite** を開き、鉛筆、塗りつぶし、消しゴム、ミラーなどを使います。
4. アニメーションは方向を選んで **Animate** を開き、シートをインポートするか生成して確認し、速度や再生モードを設定して **Save version** を選びます。
5. タイルマップは **Tilemap** を選び、タイルセットを生成またはインポートしてマップを保存します。

## 変更履歴

- 2026-12-22: 初回登録
