---
name: "NanoLive2D Studio"
genre: "3d-motion"
url: "https://github.com/Return7-T/nano-live2d-studio"
flags: ["unverified"]
risk_notes: "Geminiのモデル名とAPI識別子はREADMEの記載。対象モデルの提供状況、料金、利用条件は添付資料だけでは確認できない。"
repo: "Return7-T/nano-live2d-studio"
stars: 126
forks: 21
open_issues: 2
size_kb: 17426
language: "JavaScript"
created: "2026-12-09"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133426968519475562"]
fetched_at: "2026-12-25T06:49:48.934275+00:00"
---

# NanoLive2D Studio

## 出来ること

- 作者によると、イラストをGeminiで38のRGBA部品に分割し、隠れた領域を補完できる。WebGL2の変形機構、レイヤー表示、髪の位置調整、表情操作、PSD・ZIPの入出力を備える。MediaPipeによるブラウザー内の顔追跡、マイクやMP3・WAVによる口パク、Electronの透明デスクトップ表示、OBSの透明ブラウザーソースへの連携を説明している。

## 目的・背景

- 作者はLive2D Cubismを使わず、1枚の立ち絵からアバターを制作し、ブラウザーやデスクトップ、配信画面で駆動する用途を想定している。顔追跡の映像はローカルで処理し、動画ストリームをサーバーへ送信しないとしている。

## 依存関係

- READMEではNode.js 20以上、npm 10以上を指定し、Node.js 22 LTSを推奨している。顔追跡にMediaPipe Face Landmarker、デスクトップ表示にElectronを使用すると説明している。自作キャラクターのAI分割にはGoogle Gemini APIキーが必要とされる。

## 実行条件

- 作者はWeb版のローカル起動をWindows・macOS・Linux向け、透明デスクトップ表示をWindows・macOS向けとしている。内蔵キャラクター、ローカルPSD・ZIPの読み込み、顔追跡、口パクにはAPIキー不要と記載。独自キャラクターの生成・分割にはBYOK方式を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsとnpmを用意し、リポジトリをcloneしてディレクトリ内で `npm install`、`npm run dev` を実行する。READMEの手順では、顔追跡を開始後、主播浮窗から透明桌宠を起動する。自作キャラクターの分割時はAPI欄にGeminiキーを設定し、拆件から正面・左右対称・単色背景の立ち絵を指定する。完了後は导入导出からPSDまたはZIPを出力する。

## 変更履歴

- 2026-12-25: 初回登録
