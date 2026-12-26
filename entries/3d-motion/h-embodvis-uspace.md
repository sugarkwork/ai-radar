---
name: "Uspace"
genre: "3d-motion"
url: "https://github.com/H-EmbodVis/Uspace"
flags: ["unverified"]
risk_notes: "READMEでは同梱VGGTコンポーネントとG²VLM評価用コードに別個の非商用ライセンスがあると記載されています。該当部分の利用条件は第三者通知で確認してください。README記載の性能値・レイテンシは独立実測ではありません。"
repo: "H-EmbodVis/Uspace"
stars: 10
forks: 0
open_issues: 0
size_kb: 25923
language: "Python"
created: "2026-12-17"
updated: "2026-12-25"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tokufxug/status/2136650982406910347"]
fetched_at: "2026-12-26T10:29:03.488886+00:00"
---

# Uspace

## 出来ること

- Uspaceは動画フレームを順に処理し、各フレームの深度とカメラ姿勢を推定しながら、空間に関する質問へ回答するモデルとしてREADMEで説明されています。READMEの記載では、深度・姿勢の出力を蓄積して3D再構成にも利用できます。

## 目的・背景

- READMEは、従来の3D再構成モデルは幾何を復元しても推論を行わず、MLLMは幾何出力がないか部分的で、別の3Dモジュールに依存する場合があるという課題を挙げています。UspaceではMLLMの隠れ状態から深度・カメラ姿勢を直接予測するヘッドを加え、同じ状態を空間質問への回答にも使う構成だと説明しています。

## 依存関係

- README記載の基本導入はリポジトリのrequirements.txtとflash-linear-attention==0.4.2です。後者はQwen3.5のGated-DeltaNetカーネル用でGPU向けとされています。学習、評価、Webデモにはそれぞれ追加のrequirementsファイルがあります。

## 実行条件

- READMEではPython 3.10以降を要件とし、論文実験環境はPython 3.12、PyTorch 2.6.0、CUDA 12.4と記載しています。Quick StartはCatalan258/Uspace-4Bの重みを読み込む例です。GPUを使わない推論APIの合成エンジンによる自己テスト手順も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneしてrequirements.txtとGPU向けflash-linear-attentionを導入し、`UspacePipeline.from_pretrained("Catalan258/Uspace-4B")`でモデルを読み込みます。`pipe.session()`でセッションを作り、`sess.add_frame(frame, t=...)`でフレームを追加します。質問は` sess.ask(...)`で次のフレームに添付し、`sess.finish()`で終了します。動画CLIの例は`python demo/run_video.py --video clip.mp4 --fps 1 --max_frames 64 --out outputs/clip`です。

## 変更履歴

- 2026-12-26: 初回登録
