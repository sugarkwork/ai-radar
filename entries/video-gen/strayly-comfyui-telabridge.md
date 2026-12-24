---
name: "ComfyUI-TelaBridge"
genre: "video-gen"
url: "https://github.com/strayly/ComfyUI-TelaBridge"
repo: "strayly/ComfyUI-TelaBridge"
license: "MIT"
stars: 4
language: "Python"
created: "2026-12-18"
updated: "2026-12-23"
forks: 2
open_issues: 0
commits_30d: 25
commit_cadence: "daily"
commits_90d: 25
size_kb: 850
archived: false
flags: ["unverified"]
risk_notes: "処理時間、画質・動作の比較、対応条件に関する実測記述はREADME作者による報告で、独立した再現確認はありません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/aiaicreate/status/2133843806751744198"]
fetched_at: "2026-12-24T05:58:23.050997+00:00"
---

# ComfyUI-TelaBridge

## 出来ること

- TelaのRef2VA向けに、動画の間を生成して接続するComfyUIノードを提供します。前後の動画から指定枚数のフレームをFrame Pinsとして設定し、生成後に重複フレームを除いて結合する構成です。長動画の区間を切り出して再生成する用途、2本の動画の接続、後段を指定しない動画延長に対応するノード構成がREADMEに記載されています。

## 目的・背景

- READMEでは、先頭と末尾の1フレームだけを指定する方法では長い動作の途中が崩れる場合があるとして、複数のFrame Pinsを利用する方法を説明しています。作者はピン数別の比較結果も掲載していますが、これはREADME内の報告です。

## 依存関係

- README記載の前提は、比較的新しいComfyUI、ComfyUI-Mie-Tela、ffmpegおよびffprobe、TelaエンジンとMiniMax H3のモデル重みです。作者は実測に使った重みの名前と、使用できない重みの組み合わせについても記載しています。

## 実行条件

- ComfyUIのcustom_nodesディレクトリでリポジトリをcloneし、ComfyUIを再起動します。動画は独立したLoadVideoノードから接続します。README記載の手順はComfyUIと必要な依存物の導入を前提とし、モデル重みの準備方法はComfyUI-Mie-Telaの説明を参照する構成です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `ComfyUI/custom_nodes`で`git clone https://github.com/strayly/ComfyUI-TelaBridge.git`を実行します。2. ComfyUIを再起動し、ワークフローパネルを更新します。3. `LoadVideo`から素材を接続し、`TelaBridge Long Segment`または`TelaBridge Two Clip`を使います。4. 長動画では再生成区間と長さを、2本接続では生成時間と各側のガイドフレーム数を設定し、生成後にブリッジ出力を拼接ノードへ接続します。

## 変更履歴

- 2026-12-24: 初回登録
