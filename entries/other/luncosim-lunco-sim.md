---
name: "LunCoSim"
genre: "other"
url: "https://github.com/LunCoSim/lunco-sim"
repo: "LunCoSim/lunco-sim"
license: "Apache-2.0"
stars: 120
language: "Rust"
created: "2022-05-20"
updated: "2027-01-01"
forks: 23
open_issues: 18
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 206544
archived: false
flags: ["unverified"]
risk_notes: "モデルの対応範囲と成熟度には差があり、工学的な結論は用途に応じた検証が必要とREADMEに記載。READMEだけでは対応OSの一覧や個別モデルの妥当性は確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126300020840214749"]
fetched_at: "2027-01-01T13:13:49.926708+00:00"
---

# LunCoSim

## 出来ること

- 車両と環境を組み立て、ローバーのサスペンション・コントローラー・地形の相互作用を調べられる。Modelicaのコントローラーを着陸機の剛体物理に接続してフィードバックを確認する例、電気・熱・機械モデルの編集、パラメータスタディとプロット比較、ミッションフェーズやウェイポイントのスクリプト化がREADMEに記載されている。

## 目的・背景

- 宇宙ミッションの構成要素を一つのシーンで組み合わせ、運用中のシステム挙動を調べるオープンソースのシミュレーション作業環境。プロジェクトフォルダー「Twin」にはシーン、モデル、スクリプト、設定が含まれ、OpenUSDで組み立てと接続、Modelicaで連続的な挙動、Rhaiで運用を記述するとREADMEが説明している。モデルの対応範囲と成熟度は一様でなく、工学的な結論には用途に応じた検証が必要。

## 依存関係

- READMEではTwin内の記述形式・技術としてOpenUSD、Modelica、Rhaiを挙げている。

## 実行条件

- READMEは対象プラットフォーム向けの最新nightly buildをダウンロードする手順を案内している。対応プラットフォームの一覧や具体的なハードウェア条件は、提供されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内は、対象プラットフォーム向けの最新nightly buildをダウンロードし、アプリのTutorialsメニューから「Choose a Perspective」、続いて「First Drive」を開く流れ。

## 変更履歴

- 2027-01-01: 初回登録
