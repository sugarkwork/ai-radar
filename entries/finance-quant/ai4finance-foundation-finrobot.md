---
name: "FinRobot"
genre: "finance-quant"
url: "https://github.com/AI4Finance-Foundation/FinRobot"
repo: "AI4Finance-Foundation/FinRobot"
license: "Apache-2.0"
stars: 8644
language: "Python"
created: "2024-02-27"
updated: "2026-12-15"
forks: 1466
open_issues: 91
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 36
size_kb: 38351
archived: false
flags: ["unverified"]
risk_notes: "READMEはV2を「Production」と説明しているが、実運用の有効性や投資成果は確認していない。バックテスト成績や取引実績の根拠は提示されたREADME範囲では確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135867295469629848"]
fetched_at: "2026-12-24T05:17:58.657033+00:00"
---

# FinRobot

## 出来ること

- READMEでは、金融リサーチ、株式分析、リスク管理などの用途を掲げている。構成はV0の教育・参照用AutoGenプロジェクト、V1のセルフホスト型レポート生成Webアプリ、V2のPydanticAIベースのデスクトップ株式リサーチ環境に分かれる。V2のワークフローとして市場データや企業資料から評価、分析、統合、レポート作成までを説明している。これらはREADMEに記載された機能説明で、独立した性能検証ではない。

## 目的・背景

- READMEは、LLMによる推論・説明と、コードによる決定的な金融計算を分ける設計方針を説明している。DCF、DDM、LBO、WACC、類似企業分析、モンテカルロ・シミュレーションをコードで計算し、LLMは推論・統合・説明・レポート作成を担うとしている。

## 依存関係

- READMEに記載された世代別の構成は、V0がAutoGen、V1がOpenAI Agents SDK、V2がPydanticAI。V2はFastAPIとReact/Tauriを用いるデスクトップ環境として説明されている。個別の依存バージョンは提示されたREADME範囲では確認できない。

## 実行条件

- READMEのPythonバッジにはPython 3.10と3.11が記載されている。FinRobot Desktop v0.1.0についてはmacOS Apple Silicon（M1/M2/M3以降）向けDMGを案内し、同リリースにIntel Macビルドはないとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 用途に応じてREADMEの案内するディレクトリを選ぶ。学習・論文再現にはfinrobot_autogen、セルフホスト型の株式リサーチレポート生成にはfinrobot_equity、デスクトップでの株式リサーチにはfinrobot_desktopを参照する。READMEではpip install finrobotはV0パッケージを導入すると説明している。Desktop v0.1.0の案内では、対応するApple Silicon MacでDMGをダウンロードし、FinRobotをApplicationsへ移す手順を示している。

## 変更履歴

- 2026-12-24: 初回登録
