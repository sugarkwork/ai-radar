---
name: "Lumo Trade"
genre: "finance-quant"
url: "https://github.com/Lumonote/lumo-trade"
repo: "Lumonote/lumo-trade"
license: "MIT"
stars: 59
language: "Python"
created: "2025-10-10"
updated: "2026-12-22"
forks: 17
open_issues: 0
commits_30d: 25
commit_cadence: "daily"
commits_90d: 76
size_kb: 58887
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_zheergen/status/2137067210120269988"]
fetched_at: "2026-12-27T10:05:11.986291+00:00"
---

# Lumo Trade

## 出来ること

- 公式READMEでは、A株の市場・個別株研究、量化スクリーニング、手描きまたは読み込み形態に似た株の検索、KronosによるK線予測、戦略バックテスト、模擬取引、株式日記を案内している。バックテスト機能は、カスタム戦略・重みで過去のシグナルを再生し、手数料控除後の勝率、沪深300との比較、超過収益、ドローダウンや取引明細を表示すると説明されている。予測やスコアは調査用途で、売買判断を代替しないとREADMEに記載されている。

## 目的・背景

- 市場観察から機会発見、個別株調査、リスク確認、模擬執行、振り返りまでをローカルで追跡できるA株向け投資研究・量化実験・投資記録用ワークステーションとして説明されている。

## 依存関係

- README記載の構成は、Tauri 2のデスクトップシェル、RobynローカルAPI、JavaScript・Jinja2・Plotlyのフロントエンド、SQLiteデータ層。外部データ源としてTuShare、AKShare、東方財富、新浪などを挙げている。Kronos推論は任意。

## 実行条件

- READMEのバッジはPython 3.11以上とTauri 2を示す。macOS（Apple Silicon・Intel）とWindows x64向けのインストーラーを案内し、インストール版にはローカルバックエンドが含まれ、Python・Node.js・Rustの個別導入は不要と説明している。ソース実行でモデル推論を使う場合は完全依存関係のインストールが必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、GitHub Releasesから利用OS向けのインストーラー（macOSは.dmg、Windowsは.msiまたは.exe）を取得してインストールする。インストール後にアプリを起動し、Web UIから市場データや設定を確認して利用する。

## 変更履歴

- 2026-12-27: 初回登録
