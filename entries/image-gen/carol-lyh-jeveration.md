---
name: "Jeveration"
genre: "image-gen"
url: "https://github.com/Carol-lyh/Jeveration"
flags: ["unverified"]
risk_notes: "投稿が言及するllama-server統合、エンドポイント、アセット取得スクリプトの詳細は添付READMEでは確認できない。H200で78 msという速度は作者の報告で、測定条件の詳細はREADMEにない。"
repo: "Carol-lyh/Jeveration"
stars: 371
forks: 30
open_issues: 5
size_kb: 4430
language: "Python"
created: "2026-11-18"
updated: "2026-11-23"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135728135337296109"]
fetched_at: "2026-12-23T22:04:25.096490+00:00"
---

# Jeveration

## 出来ること

- 単一チェックポイントで512×512画像のテキスト生成、構造条件付き生成、白黒画像の着色、スタイル変換を行う。セグメンテーション、深度、表面法線の推定にも対応するとREADMEは説明している。

## 目的・背景

- 作者は、画像全体を単一の順伝播で生成する推論モデルとして紹介している。H200でテキストからの画像生成に78 msという報告がある。密な予測は屋内シーンのNYUv2で学習したと記載されている。

## 依存関係

- Python 3.12、CUDA対応GPU、requirements.txtの依存パッケージ、配布重みが必要。初回利用時にQwen3.5-4B、TA-TiTok tokenizer、CLIPのテキストタワーをHugging Face Hubから取得する。WebデモではGradioも使用する。コードとJeverationの重みはApache-2.0で、第三者コードと実行時取得モデルにはそれぞれのライセンスが適用される。

## 実行条件

- READMEのセットアップでは重みの取得量は6.5 GB。各スクリプトは --help でオプションを表示できる。同じハードウェアとソフトウェアでは同じseedで同じ画像を得られると作者は説明している。OSの対応範囲と最低VRAMはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのディレクトリで以下を実行する。
```bash
pip install -r requirements.txt
hf download linlinlinlinsdada/Jeveration --local-dir weights
python generate.py --weights weights/jeveration.pt --decoder weights/decoder512.pt --prompt "A stone cottage with a thatched roof and a flower garden in the countryside." --seed 0 --out samples/
```
画像変換は image_to_image.py、密な予測は dense_predict.py を使用する。

## 変更履歴

- 2026-12-23: 初回登録
