---
name: "Oil Motion"
genre: "3d-motion"
url: "https://github.com/oil-oil/oil-motion"
repo: "oil-oil/oil-motion"
license: "MIT"
stars: 2990
language: "Python"
created: "2026-08-07"
updated: "2026-11-25"
forks: 216
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 10
size_kb: 3125
archived: false
flags: ["unverified"]
risk_notes: "動画・画像生成はZenMuxおよび背後のモデルサービスを利用し、生成ごとに課金されるとREADMEに記載。利用料金の具体額や対応モデル・生成品質はREADMEで確認できない。API Key、参考画像、開始・終了キーフレームがZenMuxおよび背後のモデルサービスへ送信される。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Y0urDumble/status/2119793194435027220"]
fetched_at: "2026-11-25T08:23:47.943892+00:00"
---

# Oil Motion

> 出典の確認日時: 2026-11-25 08:23 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Agentに素材、表現したい内容、操作方法を伝え、キーフレームや連続動画を作成・検査・圧縮し、Webページの操作に連動するアニメーションとして組み込む。スクロール、マウス、ドラッグ、タッチ、端末の傾き、クリックや状態変化を入力にできる。入力値にアニメーション進度を対応させる方法、通常再生の転場、自動再生を使い分ける。リポジトリのREADMEは、連続性や画質、読み込み容量、モバイル表示に配慮する制作手順と品質確認項目を記載している。

## 目的・背景

- 主体そのものが変化するインタラクティブなアニメーション向け。製品の展開、キャラクターの動き、材質変化、カメラ移動、既存のグリーンバック動画やスプライトシートの活用などを想定する。CSS・JS・SVG・Lottie・リアルタイム3Dだけで実現できるUI遷移やボタン反応、独立した映像編集、単体のイラストは対象外とREADMEに記載されている。

## 依存関係

- 既存動画やフレーム列のローカル処理にはPython 3.10以上とFFmpegが必要。AIでキーフレームまたは動画を生成する場合、READMEではZenMux経由で画像・動画モデルを呼び出す構成を標準としている。

## 実行条件

- 初回生成時のローカル設定ページにはNode.js 22.18以上が必要。API KeyはmacOSキーチェーン、Windows資格情報マネージャー、Linux Secret Serviceに保存し、システムの資格情報サービスが利用できない場合は停止するとREADMEに記載。READMEによると実機検証はmacOSで実施済み。生成時にはプロンプト、参考画像、開始・終了キーフレームがZenMuxと背後のモデルサービスへ送信され、生成ごとに課金される。

対応言語: 機能の対応自然言語はREADMEに明記がなく不明。（出典: https://github.com/oil-oil/oil-motion）
日本語対応: 日本語での指示入力や生成物への対応はREADMEに明記がなく不明。（出典: https://github.com/oil-oil/oil-motion）

## 最短手順

- READMEの例では、Agentに「帮我安装 https://github.com/oil-oil/oil-motion 这个 Skill。」と依頼するか、`npx skills add oil-oil/oil-motion`を実行し、完了後にSkillを再読み込みする。素材と操作方法を伝えて制作を依頼する。AI生成を使う場合はローカル設定ページで利用者自身がAPI Keyを入力し、まず短いPilotを作成してから量産する。

## 変更履歴

- 2026-12-05: 初回登録
