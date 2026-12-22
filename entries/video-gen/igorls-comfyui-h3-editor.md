---
name: "H3 Editor"
genre: "video-gen"
url: "https://github.com/igorls/comfyui-h3-editor"
repo: "igorls/comfyui-h3-editor"
flags: ["unverified"]
risk_notes: "元投稿の「最大12個の編集可能なショット」は添付READMEに上限の記載がなく、確認できない。"
stars: 146
forks: 31
open_issues: 3
size_kb: 26524
language: "Python"
created: "2026-11-06"
updated: "2026-12-19"
archived: false
license: "GPL-3.0"
commits_30d: 41
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ahab_developer/status/2134533803297390652"]
fetched_at: "2026-12-21T08:02:00.388286+00:00"
---

# H3 Editor

## 出来ること

- ComfyUI内でショットを記述し、映像と同期音声を生成してタイムラインで編集する。READMEによると、トリミング、分割、速度変更、画角調整、テイク比較、MP4・透過WebM出力に対応する。人物の参照画像や音声を登録し、@Nameで関連付ける機能もある。

## 目的・背景

- MiniMax H3の動画生成から編集までをタイムラインで扱い、ノードグラフの手動配線を減らすことを目的とする。

## 依存関係

- ComfyUIと必要なH3モデルが必要。GitHubから導入する場合はrequirements.txtをインストールする。標準構成に追加のカスタムノードパックは不要とREADMEは説明している。

## 実行条件

- MiniMax H3組み込み対応のComfyUI 0.43以上。READMEでは0.44でテストしたと記載。スターターモデルは約55 GB。Windows portableでは同梱Pythonで依存関係をインストールする。ライセンスはGPL-3.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI-Managerで導入するか、custom_nodes内で公式リポジトリをcloneし、requirements.txtをインストールする。
2. ComfyUIを再起動し、サイドバーからH3 Editorを開く。
3. Get the modelsでスターターモデルを取得する。
4. Projectで縦横比を選び、New clipからWhat happensに場面を入力してRender draftを実行する。
5. Spaceで再生し、必要に応じて修正する。Finish draft後にExportする。

## 変更履歴

- 2026-12-22: 初回登録
