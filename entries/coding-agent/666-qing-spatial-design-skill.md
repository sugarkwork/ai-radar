---
name: "spatial-design-skill"
genre: "coding-agent"
url: "https://github.com/666-qing/spatial-design-skill"
repo: "666-qing/spatial-design-skill"
license: "unknown"
stars: 12
language: "Python"
created: "2026-12-14"
updated: "2026-12-14"
forks: 1
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 68610
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上でunknown。READMEに明示がなく、利用条件は確認できない。READMEに記載された手順や機能は独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CY160909/status/2132961397340549134"]
fetched_at: "2026-12-26T07:26:40.047427+00:00"
---

# spatial-design-skill

## 出来ること

- READMEでは、間取り図や要望から空間配置を検討し、編集可能なDXFと3Dモデルを作成する用途を説明している。室内・庭・景観に対応すると記載。投稿では同一の案データからBlenderまたはSketchUp向けの基礎モデルを出力できると紹介している。

## 目的・背景

- 空間案の検討、比較、動線確認からCAD・3Dモデル作成、レンダリング画像の調整までをCodex Skillで扱うリポジトリ。READMEは、寸法や位置の確認にはCADとネイティブモデルを使い、AI画像は空間表現に使うよう案内している。

## 依存関係

- DXF・カラープラン・オフライン確認ページの生成にはPython 3.10以上、ezdxf、Shapelyが必要。画像の洗图対照ページにはPython 3.10以上とPillow、PDFからの画像抽出にはPillowと別途pypdfium2が必要とREADMEに記載。

## 実行条件

- Skillを読み込めるAgentが必要で、画像入力には視覚機能が必要。Blenderのネイティブモデルとレンダリングには実行可能なBlenderが必要で、READMEでは4.5.3でテストしたと記載。SketchUpのネイティブモデルはWindowsのローカルSketchUp API、またはSketchUp内で付属Rubyスクリプトを実行する条件。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをクローンするかZIPを展開し、READMEを含むディレクトリをCodexで開く。Skillは`.agents/skills/floorplan-furnishing/`にあり、Codexで`$`から`floorplan-furnishing`を選んで呼び出す。READMEの例では、依存関係をrequirements.txtから導入し、`design.py --doctor`で環境を確認後、`design.py --example courtyard work/garden --sheet --model-data`を実行している。

## 変更履歴

- 2026-12-26: 初回登録
