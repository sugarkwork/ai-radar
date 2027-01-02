---
name: "Expression Studio"
genre: "3d-motion"
url: "https://github.com/burconsult/expression-studio"
repo: "burconsult/expression-studio"
license: "unknown"
stars: 1
language: "HTML"
created: "2026-12-29"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 2848
archived: false
flags: ["unverified"]
risk_notes: "英語テキスト読み上げにはKokoro-82MをHeadTTS経由で使用するとREADMEに記載。ライセンスはGitHub API上でunknown。ブラウザー別の対応形式・機能差、および実用時の再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2139197236840219010"]
fetched_at: "2027-01-02T03:31:48.258232+00:00"
---

# Expression Studio

## 出来ること

- 1枚の正面向き写真に対し、表情プリセット、目や頭の操作、マイク入力による口のアニメーション、Webカメラによる表情・頭部動作の反映を行う。音声ファイルの口形推定、テキスト読み上げ、最大10秒（Talk有効時は最大30秒）の録画、ブラウザー対応時のMP4/WebM書き出しにも対応するとREADMEに記載されている。単一写真では隠れた頭部部分を推定するため、眼鏡や複雑な背景で歪みが見える場合がある。

## 目的・背景

- Burconsultによる実験。Google MediaPipeとWebGLを使い、1枚のポートレートからどの程度の表情表現ができるかを試すもの。

## 依存関係

- READMEによると、MediaPipe Face Landmarker、Image Segmenter、WebGLを利用する。テキスト読み上げは任意ダウンロードのKokoro-82MをHeadTTS経由で使用し、マイク口形認識にはHeadAudioを使う。MediaPipeと有効化する任意モデルの取得にはインターネット接続が必要。

## 実行条件

- Python 3の簡易HTTPサーバー等でフォルダーを配信し、WebGL対応ブラウザーで開く。カメラとマイクの利用にはlocalhostまたはHTTPSが必要。ビルド工程とAPIキーは不要とREADMEに記載。アップロード音声形式はブラウザーに依存する。独立した実行確認は未実施。

対応言語: Speak機能は英語テキストから音声を生成するとREADMEに記載。ほかの入力機能・UIの自然言語対応範囲は不明。（出典: https://github.com/burconsult/expression-studio）
日本語対応: テキスト読み上げは英語と明記。日本語テキストの読み上げ対応はREADMEでは確認できない。（出典: https://github.com/burconsult/expression-studio）

## 最短手順

- READMEの手順: `python3 -m http.server 8000 --bind 127.0.0.1` でフォルダーを配信し、WebGL対応ブラウザーでlocalhostを開く。デモ写真を選ぶか、正面向きで表情を緩めた写真を開く。操作はプリセットやスライダーで試せる。マイクを使う場合はTalkを有効にし、必要に応じて静かな場所でGateを調整・室内校正する。Webカメラ連動はLiveを有効にして正面を向いて校正する。

## 変更履歴

- 2027-01-02: 初回登録
