---
name: "STEP 三视图工程图工具包"
genre: "other"
url: "https://github.com/wyhqyhyyzyq/step-three-view-toolkit"
flags: ["unverified"]
risk_notes: "README自身の説明では出力は確認用ドラフトで、版、重要寸法、図面レイアウトの確認が必要。SLDPRT対応はProfessional版に限られ、README記載の公開サンプル試験でも未解決の確認項目が残る。ライセンスはGitHub APIで不明。README添付本文が途中で切れているため、末尾の依存関係・手順は確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "wyhqyhyyzyq/step-three-view-toolkit"
stars: 30
forks: 4
open_issues: 0
size_kb: 25970
language: "Python"
created: "2026-12-29"
updated: "2026-12-30"
archived: false
license: "unknown"
commits_30d: 66
commits_90d: 66
commit_cadence: "daily"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/CY160909/status/2138100510427140289"]
fetched_at: "2026-12-30T06:54:14.304277+00:00"
---

# STEP 三视图工程图工具包

## 出来ること

- READMEによると、STEP/STPのソリッドから第一角法の正面・上面・左側面図を生成し、形状に応じて断面図や詳細図を追加する。編集可能なDXF、A3 PDF、PNGプレビュー、確認レポートを出力する。Professional版は対応するSLDPRT部品も入力できる。READMEは、アセンブリや図面形式は読み込まず、SLDPRTへの書き戻しやスケッチ拘束・フィーチャ履歴の再構築もしないとしている。

## 目的・背景

- 投稿者は、STEPモデルから寸法入りの工程図を作成し、見積もり向けと専門製図向けのワークフローを用意するツールとして紹介している。READMEでは、生成図面を確認用ドラフトと位置づけ、版・重要寸法・図面レイアウトの確認を求めている。README記載のサンプル結果にも未解決項目があり、一般の部品に対する成功率は示されていない。

## 依存関係

- README冒頭では、セットアップ後はオフラインで動作し、AI、APIキー、デスクトップCADは不要としている。初回実行には64-bit Python 3.12と`py`ランチャーが必要。コマンドラインの既定構成はVTKなしで、MCP連携時はMCP依存関係を追加する。README記載では、SLDPRTから自動作図するProfessional版にはNode.jsも必要。添付READMEの末尾が欠けているため、依存パッケージの全一覧は確認できない。

## 実行条件

- READMEはWindows、PowerShell 7、64-bit Python 3.12、`py`ランチャーを案内している。依存関係はオンラインで導入するか、事前にオフライン環境を用意できる。STEP/STPは両エディションで利用でき、SLDPRTの自動作図はProfessional版のみでNode.jsを要する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の案内は、用途に応じてQuoting版またはProfessional版のZIP/tar.xzを選び、SHA-256一覧と照合して展開し、PowerShell 7と64-bit Python 3.12環境で実行する流れ。STEP/STPはどちらの版でも扱える。SLDPRTを直接入力する場合はProfessional版とNode.jsが必要。今回のREADME添付は後続の詳細手順部分が欠けているため、具体的な起動コマンドは確認できない。

## 変更履歴

- 2026-12-30: 初回登録
