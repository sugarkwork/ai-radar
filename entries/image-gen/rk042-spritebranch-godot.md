---
name: "SpriteBranch"
genre: "image-gen"
url: "https://github.com/rk042/spritebranch-godot"
repo: "rk042/spritebranch-godot"
license: "MIT"
stars: 3
language: "GDScript"
created: "2026-12-14"
updated: "2026-12-16"
forks: 1
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 28551
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べるCodex連携、スプライトシート生成、8 FPSプレビューは添付READMEで確認できず、未確認。README記載の互換性確認はWindows x86_64、Godot 4.8 stable Standard、Compatibility rendererに限られ、他の構成は未検証。生成にはインターネット接続、利用者自身のOpenAI APIキー、モデルアクセス、API課金が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/BeyondTheBoxCN/status/2137005546205286465"]
fetched_at: "2026-12-27T07:42:32.801401+00:00"
---

# SpriteBranch

## 出来ること

- Godot内で2Dゲーム用アートを生成し、生成した試行を保存・比較できます。特定の画像からバリエーションを作成し、選んだPNGをGodotプロジェクト内の `res://spritebranch_art/` に適用できます。アドオンを無効にした後も適用済みテクスチャを利用できます。

## 目的・背景

- 画像生成の試行を保持し、特定の画像を基点にしたバリエーションを追跡できるようにするGodotアドオンです。READMEにはAI生成アートを使ったデモゲームが紹介されています。

## 依存関係

- 生成にはOpenAI APIを利用し、利用者自身のAPIキー、モデルアクセス、API課金とインターネット接続が必要です。RunとRetryではプロンプトの調整と画像生成の両方で料金が発生する場合があります。

## 実行条件

- READMEではWindows x86_64、Godot 4.8 stable Standard、Compatibility rendererでテスト済みとされています。他の構成は未検証です。生成時にプロンプトと画像設定が送信され、バリエーション作成時には選択した元PNGも送信されます。プロンプト、設定、画像は `.spritebranch/` に保存されます。手入力したAPIキーはエディターのセッション中メモリに保持されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アドオンZIPをプロジェクトルートに展開し、`res://addons/spritebranch/plugin.cfg` があることを確認します。Project → Project Settings → PluginsでSpriteBranchを有効にし、SpriteBranchタブでOpenAI APIキーを入力してEnterを押します。キャンバスを右クリックしてNew Assetを選ぶと生成を始められます。

## 変更履歴

- 2026-12-27: 初回登録
