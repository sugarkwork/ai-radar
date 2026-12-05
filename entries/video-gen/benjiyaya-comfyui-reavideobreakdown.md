---
name: "ComfyUI-ReaVideoBreakdown"
genre: "video-gen"
url: "https://github.com/benjiyaya/ComfyUI-ReaVideoBreakdown"
repo: "benjiyaya/ComfyUI-ReaVideoBreakdown"
license: "MIT"
stars: 73
language: "Python"
created: "2026-11-22"
updated: "2026-11-22"
forks: 4
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 1842
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/SD_Tutorial/status/2124771859325702557"]
fetched_at: "2026-11-23T12:27:14.984697+00:00"
---

# ComfyUI-ReaVideoBreakdown

> 出典の確認日時: 2026-11-23 12:26 UTC ～ 2026-11-23 12:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 動画をショットに分割し、各ショットについて内容・映像制作方法・カメラワークをVLMで記述し、VIDEO.md形式のレポート、構造化JSON、ショット別の動画生成プロンプト、要約、キーフレームを出力します。READMEによれば、カメラのパンやズーム等はOpenCVのオプティカルフローで計測します。記述の品質は使用するVLMに依存します。

## 目的・背景

- rea-videoのショット単位の動画リバースエンジニアリングの考え方を、ComfyUIの単一カスタムノードとして利用するプロジェクトです。

## 依存関係

- README記載のインストール手順はrequirements.txtからnumpyとopencv-python-headlessを導入します。ComfyUIに含まれるtorchを利用し、解析にはCLIPLoaderで読み込むVLMテキストエンコーダーが必要です。サンプルワークフローの表示用ノードパック2種は任意です。

## 実行条件

- ComfyUIのcustom_nodesに配置して再起動します。入力動画のフレーム画像とfps、および画像を扱えるVLMテキストエンコーダーを接続します。READMEのバッジにはPython 3.10以上とあります。レポートとプロンプトのlanguage設定はenまたはzhです。日本語対応はREADMEから確認できません。

対応言語: レポートとプロンプトの設定言語として英語（en）と中国語（zh）がREADMEに記載されています。これは出力設定の記載であり、VLMが処理できる全自然言語の範囲はREADMEから確認できません。（出典: https://github.com/benjiyaya/ComfyUI-ReaVideoBreakdown）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesでリポジトリをcloneし、リポジトリ内でpip install -r requirements.txtを実行します。ComfyUIを再起動し、LoadVideoから得た画像とfps、およびCLIPLoaderで読み込んだVLMを「Video Breakdown (Rea · native VLM)」へ接続します。出力のpromptsを動画生成ノードへ接続するか、video_mdやbreakdown_jsonを利用します。

## 変更履歴

- 2026-12-05: 初回登録
