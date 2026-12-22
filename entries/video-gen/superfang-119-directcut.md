---
name: "DirectCut"
genre: "video-gen"
url: "https://github.com/superfang-119/DirectCut"
repo: "superfang-119/DirectCut"
license: "GPL-3.0"
stars: 18
language: "C++"
created: "2026-12-05"
updated: "2026-12-19"
forks: 5
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 38607
archived: false
flags: ["unverified"]
risk_notes: "投稿記載のWindowsインストーラー／ポータブル版の容量（165.7 MB／149.3 MB）は添付READMEで確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/superfang119/status/2134328083075539020"]
fetched_at: "2026-12-21T17:50:45.499672+00:00"
---

# DirectCut

## 出来ること

- 公式READMEによると、DirectCutはAI制作と4K60動画編集をまとめたデスクトップアプリで、Start、Assets、Compose、Produce、Edit、Deliverの6段階を備える。編集用プロジェクトとAI制作データを単一の.dcut v2ファイルに格納し、.roomおよび旧.dst​​udio形式との互換性をうたっている。READMEにはMCP 135ツール、WebGPUプレビュー、NVENC／AV1／ProRes出力なども記載されている。これらの性能・互換性はREADME上の説明であり、独立実測としては確認していない。

## 目的・背景

- READMEは、AI動画制作とタイムライン編集が別々のツールやクラウドサービスに分かれる問題に対し、ローカル中心の単一アプリとしてDirectStudioとDirectCutを統合すると説明している。投稿者も、複数ソフト間の移動や月額サービスへの依存を減らす更新として紹介している。

## 依存関係

- READMEによると、AI制作機能は外部のTelaエンジンを利用し、DirectCutのインストーラーにはTela本体や生成モデルの重みを同梱しない。編集のみの利用ではAIエンジンの追加設定なしで使えると説明されている。

## 実行条件

- READMEにはWindows x64向けv2.0.0の配布案内がある。AI制作を使う場合はTelaエンジンとモデルが別途必要で、READMEは設定画面から既存のTelaを指定するか、エンジンやモデルを取得する手順を案内している。投稿者が述べる配布物サイズはREADMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AI制作を有効にする手順として、READMEはSettings › AI Engine (Tela)を開き、Tela Versionで既存のローカル実行ファイルを指定するか推奨版を導入し、Model Libraryでモデルプロファイルを選び、Downloads & Storageで保存先を設定する流れを示している。初回ウィザードはTela Engine、Storage Path、Model Profile、License Review & Startの順。モデルの取得前にはライセンス確認が案内されている。

## 変更履歴

- 2026-12-22: 初回登録
