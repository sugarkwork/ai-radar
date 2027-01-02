---
name: "InteractiveHtmlBom"
genre: "other"
url: "https://github.com/openscopeproject/InteractiveHtmlBom"
repo: "openscopeproject/InteractiveHtmlBom"
license: "MIT"
stars: 4770
language: "Python"
created: "2018-07-25"
updated: "2026-12-27"
forks: 610
open_issues: 45
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 26
size_kb: 762
archived: false
flags: ["unverified"]
risk_notes: "READMEはEasyEDA、Eagle、Fusion360、Allegro PCB designerの対応を掲げていますが、各ツールの対応範囲や版、実行条件の詳細は添付READMEだけでは確認できません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2139310231176056855"]
fetched_at: "2027-01-02T12:47:22.926158+00:00"
---

# InteractiveHtmlBom

## 出来ること

- PCBの部品表（BOM）を生成し、部品の検索や、基板上の配置との対応確認ができます。基板図のフットプリントをクリックして部品グループを逆引きできます。BOMの列やグループ化を設定でき、ネット情報を含めると基板上のネットを動的に強調表示できます。生成されるHTMLは単体で動作し、インターネット接続なしで利用できます。

## 目的・背景

- READMEによると、試作基板の手はんだ付け時に部品グループの位置を探しやすくする用途を想定しています。

## 依存関係

- KiCadのPcbnew Python APIで基板データを読み取ります。生成HTMLにはSplit.js、PEP.js、lz-string.jsの一部が埋め込まれます。READMEはインストール手順の詳細をWikiに案内しています。

## 実行条件

- READMEはKiCad向けプラグインと説明し、EasyEDA、Eagle、Fusion360、Allegro PCB designerも掲げています。対応版や各環境の詳細な実行条件は添付READMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは導入と利用の手順をプロジェクトWikiのInstallationページに案内しています。添付README本文には具体的な導入コマンドや操作手順はありません。

## 変更履歴

- 2027-01-02: 初回登録
