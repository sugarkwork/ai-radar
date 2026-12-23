---
name: "MovieRoll"
genre: "video-gen"
url: "https://github.com/Tencent-Hunyuan/MovieRoll"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はコンシューマーGPU対応を今後の予定とするが、READMEはDistilledで対応済みと記載。 投稿の「Consumer GPU support is still to come」はREADMEの2026年12月14日・18日の対応発表と食い違う。ライセンスはREADMEにTencent Hunyuan Communityと表示されるが、利用条件の詳細は添付資料では未確認。 GitHub APIでライセンスを確認できていません。"
repo: "Tencent-Hunyuan/MovieRoll"
stars: 976
forks: 70
open_issues: 49
size_kb: 515567
language: "Python"
created: "2026-11-11"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 25
commits_90d: 35
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Machinedelusion/status/2122859080427475137"]
fetched_at: "2026-12-23T10:12:58.028952+00:00"
---

# MovieRoll

## 出来ること

- テキストからの動画生成（T2V）、画像からの動画生成（I2V）、単一プロンプトまたは順序付きイベントプロンプトによる生成を提供する。Baseは50ステップ、Distilledは5ステップ。DistilledにはINT8推論用モデルもある。

## 目的・背景

- 長時間生成に伴う画質や内容の劣化を抑えることを目指す。READMEでは窓単位の学習、階層的KVキャッシュ、キャッシュ再計算などを説明している。

## 依存関係

- READMEのコマンドはPython 3.12、CUDA対応PyTorch 2.10以上、torchvision 0.25以上、FlashAttentionカーネルを使用する。FlashAttention-3のビルドにはHopper（sm90）GPUが必要。

## 実行条件

- 単一GPUまたは複数GPUで推論する。DistilledのコンシューマーGPU向け設定は8 GB以上を対象とし、`--vram-mode auto`で自動選択できる。GPU数と16個のattention headを割り切るように`--sp-size`を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの指定環境を用意する。2. Model ZooからT2VまたはI2Vのモデルを選ぶ。3. インストール後、リポジトリ直下で単一GPUなら`--sp-size 1`、Distilledなら`--vram-mode auto`を指定する。添付READMEは環境説明の途中までのため、完全な起動コマンドは確認できない。

## 変更履歴

- 2026-12-23: 初回登録
