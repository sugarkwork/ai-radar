---
name: "tinybrain"
genre: "other"
url: "https://github.com/logitcai/tinybrain"
repo: "logitcai/tinybrain"
license: "MIT"
stars: 649
language: "Python"
created: "2026-11-13"
updated: "2026-12-06"
forks: 34
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 44
size_kb: 2470
archived: false
flags: ["unverified"]
risk_notes: "学習時間・速度・メモリ使用量とモデル評価値はREADMEに記載された作者側の報告で、独立実測ではありません。READMEでは独立した最終評価は未完了とされています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2124051699811729596"]
fetched_at: "2026-12-26T10:21:06.921848+00:00"
---

# tinybrain

## 出来ること

- READMEによると、データ準備、分詞器の学習、事前学習、退火、SFT、複数教師のオンライン蒸留、GRPOによる強化学習、評価、推論用のチャットCLIとOpenAI互換サービスまでを扱います。データは26の公開ソース由来で、1B・5B・20B・60B tokenの4段階と説明されています。

## 目的・背景

- モデル学習の各工程をコードと手順で追えるようにする、中国語中心の小型モデル研究プロジェクトです。READMEは古文・詩詞向けのデータや設定も挙げています。README掲載の評価ではSmallが13/180、Mediumが29/180の回答を「可用」と判定したとされ、作者は研究用重みとして位置付けています。

## 依存関係

- READMEのクイックスタートではPython 3.11以上、PyTorch 2.5以上を案内しています。PyTorch付属のMuonを使う場合は2.9以上と記載。NVIDIA GPU向けの任意の高速化にはLiger、切詞高速化にはgigatokenを案内しています。

## 実行条件

- READMEの例では、RTX 5070 Ti 16GBでSmallをnanoデータ（10億token）で事前学習する場合は約4時間、mini（50億token）では約20時間と作者が報告しています。Smallのbaseデータ（202億token）は約3.4日との記載です。後学習のGPU所要時間は未計測とREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の基本手順は、リポジトリをcloneして `pip install -e ".[data]"` を実行し、ModelScopeから `pretrain_nano.parquet` と `posttrain/sft_small.parquet` を取得、`mv data/posttrain/* data/` で配置した後、`tinybrain pretrain`、`tinybrain sft` の順に実行します。学習後は `tinybrain generate` または `tinybrain chat --demo` で確認できます。

## 変更履歴

- 2026-12-26: 初回登録
