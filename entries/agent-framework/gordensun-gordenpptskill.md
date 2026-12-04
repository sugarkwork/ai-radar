---
name: "Gorden PPT Skill"
genre: "agent-framework"
url: "https://github.com/GordenSun/GordenPPTSkill"
repo: "GordenSun/GordenPPTSkill"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEは個人学習・研究のみ、商用利用および二次配布を禁止と記載。APIで取得したライセンス情報はunknownで、利用許諾の詳細は確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 4256
forks: 416
open_issues: 1
size_kb: 108560
language: "Python"
created: "2026-05-27"
updated: "2026-06-22"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/TigerTide1024/status/2119581853988598047"]
fetched_at: "2026-11-28T13:22:14.131435+00:00"
---

# Gorden PPT Skill

## 出来ること

- READMEによると、Skillと付属テンプレートを使って情報密度の高い複雑なPPTや、簡約・ビジネス風のPPTを生成できる。テンプレートを選び、edits.jsonを使ってPPTXをビルドし、必要に応じてプレビューをレンダリングする手順が案内されている。生成品質や複数モデルでの動作はREADMEに記載された作者の説明であり、独立検証ではない。

## 目的・背景

- AIアシスタントにPPT作成機能を追加するためのSkill。READMEでは、社内テンプレートに合わせたカスタマイズの案内もある。

## 依存関係

- PPTXのビルドにはPython 3環境とpython-pptx 1.0以上が必要。プレビューのレンダリングにはLibreOfficeとPoppler（pdftoppm）が必要とREADMEに記載されている。テンプレートは微软雅黑を多く使用し、未導入環境向けのフォント代替設定も説明されている。

## 実行条件

- README記載のコマンドライン手順では、テンプレートのPPTX、編集内容を記したedits.json、出力先PPTXを指定してscripts/build_pptx.pyを実行する。プレビュー生成は任意で、scripts/render_slides.pyを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従ってSkillをAgentにインストールし、PPT作成を依頼する。コマンドラインで使う場合は、依存関係を確認し、テンプレートとedits.jsonを指定してscripts/build_pptx.pyを実行する。

## 変更履歴

- 2026-12-04: 初回登録
