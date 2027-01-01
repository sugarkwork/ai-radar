---
name: "py_gearworks"
genre: "other"
url: "https://github.com/GarryBGoode/py_gearworks"
repo: "GarryBGoode/py_gearworks"
license: "Apache-2.0"
stars: 85
language: "Python"
created: "2024-10-06"
updated: "2026-12-19"
forks: 14
open_issues: 7
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 7
size_kb: 10454
archived: false
flags: ["unverified"]
risk_notes: "READMEではバックラッシュ制御と接触率計算を開発中／部分対応と説明しています。ビルダー形式ではinsert()の使用が必要で、ビルダーコンテキストの対応改善は将来予定です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138442010910474241"]
fetched_at: "2027-01-01T02:37:27.611771+00:00"
---

# py_gearworks

## 出来ること

- Pythonのbuild123d向けに歯車形状と歯車ペアを生成します。READMEには平歯車、はすば歯車、かさ歯車、サイクロイド歯車、内歯車の対応が記載されています。歯形変更としてアンダーカット、転位、歯元／歯先フィレット、クラウニングなどを挙げています。例では平歯車2個を配置し、穴加工後にSTEPとDXFへ出力しています。

## 目的・背景

- READMEによると、正確な歯車形状と歯車ペアの幾何表現に焦点を当てたPython歯車生成器です。強度、ピッチング、効率に関する設計計算は現時点で未対応とされています。

## 依存関係

- READMEに記載されたCADモデル生成の依存パッケージはbuild123dです。例の可視化にはocp_vscodeを使用しています。READMEはPython CAD GUIの利用を推奨していますが、必須ではないとしています。

## 実行条件

- READMEのインストール例はpip install py-gearworks、GitHub URLからのpip install、またはリポジトリルートでのpip install . です。ビルダー形式のbuild123dコンテキストで使う場合は、READMEの互換性注記に従いinsert(gear.build_part())を使用します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README例では、py_gearworksからSpurGearを作成し、mesh_to()で歯車を配置、build_part()でbuild123dのPartを生成します。build123dの穴加工とexport_step()でSTEPを書き出し、build_boundary_wire()とExportDXFでDXFを書き出します。例の可視化にはocp_vscode.show()を使用しています。

## 変更履歴

- 2027-01-01: 初回登録
