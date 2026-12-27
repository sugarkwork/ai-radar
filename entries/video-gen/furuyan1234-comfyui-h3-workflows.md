---
name: "ComfyUI workflows / ComfyUIワークフロー案内"
genre: "video-gen"
url: "https://github.com/FURUYAN1234/comfyui-h3-workflows"
repo: "FURUYAN1234/comfyui-h3-workflows"
license: "unknown"
stars: 3
language: "Python"
created: "2026-09-08"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 21
size_kb: 24173
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できていません。READMEはモデル本体と入力素材が別途必要とし、ソースのライセンスがモデルや生成物の権利を追加しないと説明しています。実用性・再現性は独立確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/FURUYAN123456/status/2132267674663281104"]
fetched_at: "2026-12-27T00:31:01.545514+00:00"
---

# ComfyUI workflows / ComfyUIワークフロー案内

## 出来ること

- READMEの説明では、H3 Videoに文章から動画を作るT2V、開始画像を動かすI2V、参照画像から生成するRef2Vの3方式があります。H3 MVは完成曲・歌詞・キャラクターシートを入力し、映像に元音源、任意の字幕とフェードを合成します。KomaOrbitは一枚絵をもとに構図を動かしてPNGを保存するワークフローです。

## 目的・背景

- 動画生成、MV制作、一枚絵からの構図調整をComfyUIワークフローとして提供するリポジトリです。READMEには各ワークフローの案内、導入手順へのリンク、入力と出力の概要があります。

## 依存関係

- READMEによると、配布ZIPにはカスタムノードのソース、説明書、モデル取得先、検査ファイル、権利表示が含まれます。モデル本体と入力素材は別途必要です。H3 VideoとMVは共通ノードを共有し、KomaOrbitは専用の導入スクリプトとモデル一覧を使います。

## 実行条件

- READMEはComfyUIワークフローの導入手順とモデル要件を個別ガイドで確認するよう案内しています。README抜粋だけでは、必要なOS、ハードウェア、各モデルの詳細条件を確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、リポジトリZIPを取得して展開し、目的に合うワークフローを選びます。T2Vは場面文と任意の台詞、I2Vは開始画像1枚と動きの指示、Ref2Vは人物・衣装・物体・場所などの参照画像1～5枚を使います。導入とモデル要件は各ガイドを参照します。

## 変更履歴

- 2026-12-27: 初回登録
