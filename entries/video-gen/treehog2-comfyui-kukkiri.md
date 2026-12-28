---
name: "ComfyUI-kukkiri"
genre: "video-gen"
url: "https://github.com/treehog2/ComfyUI-kukkiri"
repo: "treehog2/ComfyUI-kukkiri"
license: "GPL-3.0"
stars: 81
language: "Python"
created: "2026-11-22"
updated: "2026-12-27"
forks: 13
open_issues: 0
commits_30d: 37
commit_cadence: "daily"
commits_90d: 52
size_kb: 44
archived: false
flags: ["unverified"]
risk_notes: "README記載の処理内容・性能・GPU要件・検出の限界は作者による説明で、独立した実機検証は未確認。kiyo-ltx重みの利用条件はLTX-2.x Community Licenseとされるが、本READMEだけでは詳細条件を確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/aiaicreate/status/2125387929728208971"]
fetched_at: "2026-12-28T07:59:39.662460+00:00"
---

# ComfyUI-kukkiri

## 出来ること

- READMEによると、動画のモザイクを検出して復元するComfyUIノード、動画にブロック状のモザイクを追加するノードを提供する。復元にはkiyo-v4またはkiyo-ltx系モデルを選択できる。別テンプレートではkukkiriを導入せず、ComfyUI標準ノードでLTX-2.5にkiyo-ltx LoRAを適用する手順も示されている。

## 目的・背景

- モザイク復元処理をComfyUIの動画ワークフローから利用し、また検出領域へのモザイク追加を行うためのノード集。READMEは復元パイプラインを検出・切り出し・復元・合成として説明している。

## 依存関係

- 通常の復元・追加ノードは別途インストールするkukkiriを起動する。Windowsはインストーラー、Linuxはソースからpipで導入する手順が記載されている。kiyo-ltxには追加パッケージが必要とされる。LoRAテンプレートは最近のLTX-2.5対応ComfyUIと、README記載のLTX-2.5モデル群およびkiyo-ltx LoRAを使う。

## 実行条件

- README記載ではkiyo-ltx-v1.2は初回に約17 GBの重みをダウンロードし、8 GB GPUを想定、32 GB未満では低速。VR処理はkiyo-ltx使用時に32 GB GPUが必要とされる。全画面再描画は高VRAMを要し、モザイクのない領域や顔も描き直す場合がある。LoRAテンプレートは短い動画向けで、全動画にはクリップ単位で処理するKukkiri Mosaic Restoreを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick start: ComfyUIのBrowse Templatesからkukkiri_v2v_restoreを開き、Load Video、Kukkiri Mosaic Restore、Save Videoを接続したテンプレートで動画を選び、modelを指定してQueueする。初回復元時にモデル重みを取得し、出力はoutput/kukkiri/に保存される。

## 変更履歴

- 2026-12-28: 初回登録
