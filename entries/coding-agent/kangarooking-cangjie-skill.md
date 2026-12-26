---
name: "Cangjie Skill"
genre: "coding-agent"
url: "https://github.com/kangarooking/cangjie-skill"
repo: "kangarooking/cangjie-skill"
license: "MIT"
stars: 13958
language: "Python"
created: "2026-04-16"
updated: "2026-12-20"
forks: 1637
open_issues: 22
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 75034
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順の独立した実用検証は確認していない。README上の説明として掲載する。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2123938694327398909"]
fetched_at: "2026-12-26T05:50:13.991998+00:00"
---

# Cangjie Skill

## 出来ること

- 公式READMEは、書籍、動画の字幕・文字起こし、ポッドキャスト、インタビュー、講演、コース、長文記事、文書集などから方法論を抽出し、再利用可能なCapability Bundleを経て、インストール可能なSkillへコンパイルする構成を説明している。READMEには単一のルーター型Skillまたはルーターと個別Skillのパックを出力するモードも記載されている。

## 目的・背景

- 読書・視聴・聴取の内容を要約やメモに留めず、エージェントが実際のタスクで呼び出せる方法論として再利用することを目的に掲げている。これはREADMEに記載されたプロジェクトの目的であり、効果の独立検証ではない。

## 依存関係

- READMEによると、scripts/以下の決定的なスクリプトにはPython 3.10以上とPyYAMLが必要。tiktokenとjsonschemaは任意。PyYAMLがなくても doctor のセルフチェックは動作すると記載されている。

## 実行条件

- READMEはClaude Code、OpenClaw、DeepSeek Harness向けの対応を掲げている。DeepSeek Harness用パッケージについては、同Harnessのインストール後にリリースパッケージを取得・検証してローカルtarballから追加する手順を掲載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の処理は、全体理解、複数観点からの候補抽出、候補の検証と採用判定、Capability Cardの構成、関連付け、Skillへのコンパイルという流れ。動画では先に字幕や音声文字起こし等の資料を用意し、テキストを渡す手順が案内されている。スクリプトを使う場合はPython 3.10以上とPyYAMLを用意する。

## 変更履歴

- 2026-12-26: 初回登録
