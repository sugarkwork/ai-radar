---
name: "拍片哥女装 · AI服装参考图集"
genre: "image-gen"
url: "https://github.com/paipiange/nvzhuang"
repo: "paipiange/nvzhuang"
license: "MIT"
stars: 3081
language: "Go"
created: "2026-10-29"
updated: "2026-11-25"
forks: 735
open_issues: 0
commits_30d: 31
commit_cadence: "daily"
commits_90d: 54
size_kb: 221964
archived: false
flags: ["unverified"]
risk_notes: "AI試着の品質やモデル別の効果は独立検証されていない。READMEが述べる商用利用可能の範囲は、コードと画像・各素材で異なる可能性があり、個別素材の権利条件は添付READMEだけでは確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/shenxiankk/status/2126512152139952473"]
fetched_at: "2026-11-28T23:40:10.153654+00:00"
---

# 拍片哥女装 · AI服装参考图集

## 出来ること

- READMEによると、写実服装・アニメ服装・AIモデルの画像ギャラリーを切り替え、分類やキーワードで検索し、画像を拡大表示・ダウンロードできます。任意機能として、画像生成モデルを接続したAI試着、またはComfyUIを使ったローカル生成の設定例があります。効果の説明はREADME記載の範囲で、独立した動作検証はありません。

## 目的・背景

- 作者は、服装参考画像を集めたギャラリーとAI試着機能を提供する目的で制作したとREADMEで説明しています。

## 依存関係

- 通常のギャラリー閲覧は純フロントエンドの静的サイトとして利用できるとREADMEに記載されています。AI試着には`backend/`のGoFrameサービスと、設定する画像生成モデルが必要です。ローカル生成の例はComfyUIとQwen-Image-Edit-2511またはMiniMax H3を挙げています。

## 実行条件

- ギャラリーはオンラインで開いて利用でき、READMEはデプロイやAPIキーが不要と説明しています。AI試着は自前のバックエンドとモデル設定が必要で、クラウドモデル利用時はプロバイダーのAPIキーと利用枠が必要です。ComfyUIを使う場合はローカルまたはLAN上のComfyUI環境が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のオンラインプレビューを開き、カテゴリやキーワードで画像を検索します。AI試着を使う場合はバックエンドを用意し、`backend/manifest/config/config.yaml`でプロバイダー、Base URL、モデル名、APIキーまたは環境変数を設定します。

## 変更履歴

- 2026-12-04: 初回登録
