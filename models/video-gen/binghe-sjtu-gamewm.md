---
name: "GameWM"
genre: "video-gen"
url: "https://huggingface.co/binghe-sjtu/GameWM"
model: "binghe-sjtu/GameWM"
license: "other"
downloads: 0
likes: 2
created: "2026-11-20"
updated: "2026-11-20"
flags: ["unverified"]
risk_notes: "H3-33B版の重みはMiniMax H3 Community Licenseに従い、米国・英国・EU・韓国では利用等が許可されない旨が記載されている。Wan2.2版はApache-2.0。因果AR版とDMD student、学習データは未公開。実機での動作は独立検証していない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2125326088205488283"]
fetched_at: "2026-12-28T07:45:22Z"
---

# GameWM

## 出来ること

- ゲームエンジン由来のproxy video、最初のフレーム、任意のキャラクターシート、キャプションを入力として、ワールドの外観やインタラクションの映像表現を生成するモデル群。公式説明では、エンジンがルール・状態・カメラ・配置・大まかな動きを保持し、映像モデルが見た目とインタラクションの細部を生成する。

## 目的・背景

- ゲームのルールやイベント結果をエンジン側で扱いながら、同じ仕組みを異なる視覚表現にできる設計を目指す。公式READMEは、同じproxyに複数の視覚的な教師出力を対応づけるinteraction-centricな学習方針を説明している。

## 収録ファイル

- Hugging Face配布物にはGameWM-H3-33B、GameWM-Wan2.2-14B、GameWM-Wan2.2-5BのBDおよびBD-Sheet重みがある。各variantフォルダには重みの出所・step・SHA-256を記したrelease.jsonがある。因果AR版とDMD student、学習データは未公開。各モデルの基盤重みは別途取得が必要。

## 実行条件

- 公式手順はGameWM-VMをGitHubから導入し、該当する基盤モデルを別途用意して、事前エンコード済みproxy cacheとmanifestを指定して推論する。モデルカードの例では8プロセス指定が使われているが、必要GPU構成や最低メモリは確認できない。H3-33B版には地域制限付きのMiniMax H3 Community Licenseが適用される。Wan2.2版はApache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの手順に従い、Hugging Face CLIで対象variantを取得し、GitHubのGameWM-VM推論設定に基盤モデル、データmanifest、variantフォルダ、出力先を指定する。BD-Sheetではキャラクターシート用の設定が必要で、Wan2.2のBDでは参照画像設定を無効にする指定が案内されている。詳しい設定例とcache形式はモデルカードおよび公式GameWM-VM READMEを参照。これらは公開された手順の記載であり、独立した実行確認を示すものではない。

## 変更履歴

- 2026-12-28: 初回登録
