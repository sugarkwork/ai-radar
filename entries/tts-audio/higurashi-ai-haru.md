---
name: "Haru"
genre: "tts-audio"
url: "https://github.com/higurashi-ai/Haru"
flags: ["unverified"]
risk_notes: "全二重動作の品質・低遅延性や、記載手順の実用性・再現性は独立検証していない。"
repo: "higurashi-ai/Haru"
stars: 1310
forks: 121
open_issues: 17
size_kb: 1083
language: "Python"
created: "2026-11-12"
updated: "2026-12-08"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/HigurashiAI/status/2121052314773717386"]
fetched_at: "2026-12-09T03:59:38.627860+00:00"
---

# Haru

## 出来ること

- 公式READMEでは、Haru-4Bを低遅延の多言語全二重音声対話モデルと説明している。ユーザーの音声を聞きながら音声とテキストを生成し、133 msごとのフレームで処理する。キャラクターカードで性格を設定し、音声リファレンスで声を指定できる。

## 目的・背景

- READMEは、会話相手のように聞くことと話すことを同時に行う全二重音声対話を目的として説明している。

## 依存関係

- READMEのクイックスタートでは、リポジトリ内の `haru` を編集可能モードでインストールして起動する。チェックポイントは `higurashi-ai/Haru-4B` を指定する。

## 実行条件

- READMEではHaru-4Bの実行に約12 GBのNVIDIA GPUを案内している。ブラウザーからマイクを使う場合、localhostまたはHTTPSが必要。Apple silicon向けには別途MLX実装とmacOSアプリの手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：`pip install -e ./haru`、続いて `python -m haru.server --hf-repo higurashi-ai/Haru-4B` を実行する。起動後、ブラウザーでデモを開く。音声リファレンスには利用権のある音声を使うようREADMEに記載がある。

## 変更履歴

- 2026-12-09: 初回登録
