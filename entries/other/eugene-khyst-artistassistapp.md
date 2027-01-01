---
name: "ArtistAssistApp"
genre: "other"
url: "https://github.com/eugene-khyst/artistassistapp"
repo: "eugene-khyst/artistassistapp"
license: "AGPL-3.0"
stars: 128
language: "TypeScript"
created: "2023-07-16"
updated: "2026-12-28"
forks: 21
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 8
size_kb: 15129
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126329950882185270"]
fetched_at: "2027-01-01T18:21:54.626781+00:00"
---

# ArtistAssistApp

## 出来ること

- 手持ちの画材セットから、参照写真で選んだ色に近い色や混色を探し、マッチ率を表示する。異なるブランドの色を任意の比率で混ぜた結果をプレビューし、パレットや混色チャートを保存・印刷できる。写真からトレース用の輪郭線やグリッドを作成し、選んだ焦点から離れるほど細部を強く簡略化した絵画用参照画像も作れる。色調確認、写真編集、スタイル適用などの機能もREADMEに記載されている。

## 目的・背景

- 参照写真に合わせて、利用者が所有する画材の色を選び、実際に絵の具を使う前に混色を計画するためのPWA。写真の輪郭化や簡略化など、絵画用の参照画像を準備する機能も備える。

## 依存関係

- READMEによると、画像処理はWebGLとCPUのパイプラインでブラウザー内実行される。背景除去、線画化、スタイル変換、インペインティング、カラー化、ノイズ除去、ブレ補正、超解像などのニューラルモデルはONNX Runtime Webを使い、WebGPUまたはWebAssembly上でローカル実行される。モデルは必要時にダウンロード・キャッシュされ、各モデルは個別のライセンスを持つ。

## 実行条件

- ブラウザーで利用するPWA。READMEでは、画像処理はブラウザー内で行われ、クラウド同期を選んだ場合を除き写真は端末上に残ると説明されている。アプリを端末にインストールしてオフライン利用できる。同期機能は利用者自身のGoogle Drive、OneDrive、Dropboxを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ArtistAssistApp.comを開き、参照写真を用意する。色合わせでは写真上の色を選び、手持ちの色セットから候補を確認する。混色チャートは対象色を選んで生成・保存・印刷できる。写真の輪郭化や簡略化は該当する画像機能を選ぶ。READMEにはチュートリアルへの案内もある。

## 変更履歴

- 2027-01-01: 初回登録
