---
name: "FlowHMR-Windows"
genre: "3d-motion"
url: "https://github.com/xiaoerofficial021-collab/FlowHMR-Windows"
repo: "xiaoerofficial021-collab/FlowHMR-Windows"
license: "Apache-2.0"
stars: 1303
language: "Python"
created: "2026-11-09"
updated: "2026-12-15"
forks: 121
open_issues: 6
commits_30d: 28
commit_cadence: "daily"
commits_90d: 100
size_kb: 47562
archived: false
flags: ["unverified"]
risk_notes: "投稿文ではVRM、PMX、Mixamo/MetaHuman FBXへの対応が説明されているが、READMEで確認できるのはPMX、VRM 0.x/1.0、スキニング済みMixamo/MetaHuman FBX。投稿文の対応内容はREADME記載に合わせて扱う。付属の旧版BlenderプラグインはBlender 3.6以降対応とREADMEにあるが、現行アプリの必須機能ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131758662876057690"]
fetched_at: "2026-12-27T08:40:17.480378+00:00"
---

# FlowHMR-Windows

## 出来ること

- 普通の動画から1人以上の人物を選んで3D人体動作を再構成し、元動画と同期してプレビューできる。時間軸の再生・スクラブ・ループ、原音再生、スキン表示と骨格表示の切り替え、動作フィルター、足接地補正、床の高さ調整に対応するとREADMEに記載。PMX、VRM 0.x/1.0、スキニング済みMixamo/MetaHuman FBXのキャラクターを人物ごとに割り当て、関節マッピングやプリセットを使ってリターゲティングできる。FBX、MMD VMD、VRM Animation（VRMA）、NPZなどへ出力可能。

## 目的・背景

- FlowHMR上流モデルを使い、Windows上で動画からの動作再構成、キャラクターへのリターゲティング、プレビュー、書き出しを行うポータブルアプリとして、リポジトリが独立して配布・保守する。動作再構成は上流FlowHMRに基づくとREADMEに記載。

## 依存関係

- 配布版の基本パッケージにはPython、UIコンポーネント、FBX出力コンポーネントが含まれる。推論環境とモデルは必要に応じてインストールする。CUDA、ROCm、Intel XPUまたはCPUの実行環境を選択できる。HaMeRの手指精修にはHaMeR公開モデルとMANOファイルが必要。第三者コンポーネントとモデルは各自のライセンスに従うとREADMEに記載。

## 実行条件

- 最低条件は64-bit Windows 10/11、メモリ16 GB。CPUのみではIntel/AMD x64に対応し、READMEは32 GB以上のメモリを推奨。CUDA/ROCmでは最低6 GBの専用GPUメモリを記載。GPU別の対応状況はREADME上で「検証済み」または「実験中」と区別されている。HaMeR手指精修はCPUのみとIntel XPUでは非対応。

対応言語: READMEの記載ではアプリUIは简体中文、繁體中文、English、日本語、한국어、Русский、Françaisに対応。（出典: https://github.com/xiaoerofficial021-collab/FlowHMR-Windows）
日本語対応: アプリUIの日本語表示に対応するとREADMEが明記。動画入力や出力の自然言語対応についての記載ではない。（出典: https://github.com/xiaoerofficial021-collab/FlowHMR-Windows）

## 最短手順

- 1. Windows 10/11用ポータブルZIPを展開し、`FlowHMR`フォルダー内の`FlowHMR.exe`を起動する。2. 「実行環境」で対応するCUDA、ROCm、Intel XPUまたはCPUを選び、必要なGPUドライバーを準備する。3. 「モデル」から公開モデルをダウンロードし、基礎動作キャプチャ用にMANO公式配布物の指定パッケージのいずれかを取得して読み込む。4. 動画を読み込み、人物とフレーム範囲を選択して生成し、プレビュー後にFBX、VMD、VRMAまたはNPZへ出力する。

## 変更履歴

- 2026-12-27: 初回登録
